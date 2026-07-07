# Codebase Map — Mixtape

## Main Files

`models.py` defines the data model for the app, with 6 main entity classes — `User`, `Song`, `Tag`, `Playlist`, `Rating`, `Notification` — plus `ListeningEvent`, which acts as an event log (not a join table) recording each time a user listens to a song, with fields `id`, `user_id`, `song_id`, `listened_at`. `User` also stores `listening_streak` and `last_listened_at` directly as fields, meaning the streak is updated incrementally rather than recalculated from scratch each time it's requested.

There are also three many-to-many association tables:

- **`friendships`** — self-referential (both `user_id` and `friend_id` point back to `User`), with no extra columns beyond the two foreign keys. It can only represent that a connection exists, not when it was formed or whether it's pending vs. accepted.
- **`song_tags`** — connects `Song` and `Tag`, also with no extra columns — a bare join table.
- **`playlist_entries`** — connects `Playlist`, `Song`, and `User`. Unlike the other two, it has extra columns: `position` (an integer, giving songs an explicit order within a playlist), `added_by` (who added the song), and `added_at` (when). Only `playlist_id` and `song_id` are part of the composite primary key.

`routes/` and `services/` follow a consistent pattern: routes handle URL matching, request parsing, and JSON response formatting, while all business logic lives in `services/`. Some routes are read-only (e.g., `GET /users/<id>/streak` just looks up the already-stored `listening_streak` value), while the actual computation is triggered elsewhere (e.g., `POST /songs/<id>/listen`).

## Data Flow — A User Listens to a Song

`POST /songs/<song_id>/listen` in `routes/songs.py` calls `record_listening_event(user_id, song_id)` in `services/streak_service.py`. That function creates a `ListeningEvent` record, then calls `update_listening_streak(user, now)`, which compares `user.last_listened_at` to today's date to decide whether to increment the streak, leave it unchanged, or reset it to 1.

**Bug found during tracing:** `update_listening_streak` contains an undocumented condition — `elif days_since_last == 1 and today.weekday() != 6` — that isn't mentioned anywhere in the function's own docstring (which only lists 4 rules based on day-gap, with no day-of-week exception). This causes the streak to incorrectly reset to 1 whenever a user listens on a Sunday, even if they listened on consecutive days (e.g., Saturday → Sunday).

## Patterns Noticed

1. Routes delegate all logic to services; routes only parse requests and format responses.
2. Some routes are pure reads of stored state (`/streak`), while the logic that actually computes that state is triggered by a completely different, less obvious route (`/listen`) — worth remembering when tracing any bug, since the bug may not live near the route that "displays" the symptom.
3. Some join tables are bare (`friendships`, `song_tags`), while others carry meaningful metadata (`playlist_entries`), which affects what each relationship can represent.

## Hypothesis for Bug #5

*"Last song in playlist never shows up"* — given that songs are ordered via `position`, this looks like a possible off-by-one error — a loop or slice that excludes the final index when building the ordered song list. Not yet confirmed; needs to be traced in `playlist_service.py`.




# Root Cause Analyses

## Bug #1: Listening streak resets on Sundays

**Issue:** My listening streak keeps resetting.

**How I reproduced it:** Ran the existing `test_streak_increments_on_sunday` test in `tests/test_streaks.py`, which calls `update_listening_streak` directly with a Saturday timestamp followed by a Sunday timestamp. Expected the streak to increment from 1 to 2 (a valid 1-day gap), but it reset to 1 instead. Confirmed with `python -m pytest tests/test_streaks.py -v` — test failed with `assert 1 == 2`.

**How I found the root cause:** Traced the call chain starting from `POST /songs/<song_id>/listen` in `routes/songs.py`, which calls `record_listening_event()` in `services/streak_service.py`. That function creates a `ListeningEvent` and calls `update_listening_streak(user, now)`. Reading that function's docstring against its actual code line-by-line, I found the `elif` condition included an extra clause not mentioned anywhere in the docstring's four listed rules.

**Root cause:** In `update_listening_streak`, the increment condition was:
```python
elif days_since_last == 1 and today.weekday() != 6:
```
This adds an undocumented exception — the streak only increments on a 1-day gap if today is not Sunday (`weekday() == 6` in Python). The docstring defines streak behavior purely by day-gap (0, 1, or more than 1), with no day-of-week exception. Any time a user listened on a Sunday, this condition evaluated to `False`, so execution fell to the `else` branch and reset the streak to 1, regardless of how long the actual streak was.

**Fix and side-effect check:** Removed the `and today.weekday() != 6` clause:
```python
elif days_since_last == 1:
    user.listening_streak += 1
```
Ran the full test suite (`python -m pytest tests/ -v`) afterward — all 13 tests across streaks, playlists, and search passed, confirming the fix resolved the Sunday case without affecting the same-day, skipped-day, or new-user streak logic.

---

## Bug #2: Last song in a playlist never shows up

**Issue:** The last song in a playlist never shows up.

**How I reproduced it:** Ran `test_playlist_returns_all_songs` and `test_playlist_returns_songs_in_order` in `tests/test_playlists.py`. Both failed: the first showed only 4 of 5 songs returned (`assert 4 == 5`); the second showed "Track 5" specifically missing from the ordered list.

**How I found the root cause:** Opened `get_playlist_songs` in `services/playlist_service.py` and read it against its own docstring, which explicitly states "This function returns all songs in the playlist." The query itself correctly orders songs by `position` ascending, but the return statement applies a slice to the result before returning it.

**Root cause:** The final line was:
```python
return [song.to_dict() for song in songs[:-1]]
```
The slice `songs[:-1]` means "every item except the last," regardless of list length. Since `songs` is already correctly ordered, this consistently drops the last song in the playlist every time — directly contradicting the function's own docstring.

**Fix and side-effect check:** Removed the slice:
```python
return [song.to_dict() for song in songs]
```
Ran the full test suite afterward — all 13 tests passed, confirming all songs (including the last one) are now returned in correct order, with no impact on search or streak tests.

---

## Bug #3: Missing notification when a song is rated

**Issue:** I got notified when a friend added my song to a playlist but not when they rated it.

**How I reproduced it:** Called `rate_song(user_id, song_id, score)` with a `user_id` different from the song's `shared_by` user, then checked `get_notifications(song.shared_by)` — the notification list was empty, confirming no notification was created for a rating event.

**How I found the root cause:** Compared `add_to_playlist()` and `rate_song()` in `services/notification_service.py` line-by-line, since both functions represent a "friend interacts with my shared song" event. `add_to_playlist()` calls `create_notification(...)` after its main action; `rate_song()` performs the equivalent save-and-commit logic but has no equivalent call anywhere in the function.

**Root cause:** `rate_song()` never calls `create_notification(...)`. This isn't a logic error in existing code — it's a missing step. The notification pattern used elsewhere in the file was simply never implemented for the rating code path.

**Fix and side-effect check:** Added a `create_notification` call at the end of `rate_song`, mirroring the existing pattern in `add_to_playlist`:
```python
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score}/5.",
    )
```
Ran the full test suite afterward — all 13 existing tests still passed (no test currently covers notification creation on rating, so this was also manually verified by calling `rate_song` and confirming `get_notifications` returned the new notification).

---

## Attempted, Not Resolved: Duplicate search results (Issue #3)

I investigated this extensively but could not reproduce it. I traced `search_songs` in `search_service.py` and confirmed via the existing `test_search_no_duplicates_multi_tag_song` test (which passes) that SQLAlchemy's `db.session.query(Song)` deduplicates identical `Song` objects even when `.outerjoin(song_tags, ...)` produces multiple matching rows for a multi-tag song. I also tested against the live app with real seeded data (`curl "http://127.0.0.1:5000/songs/search?q=Crown"`) and got `count: 1`, no duplicate. I was unable to identify the specific condition that triggers the reported behavior and moved on to Bug #3 (missing rating notification) given time constraints.

---

## AI Usage

Used AI assistance to help trace call chains from routes to services (e.g., following `/listen` → `record_listening_event` → `update_listening_streak`), to explain Python's `datetime.weekday()` semantics, and to explain SQLAlchemy's ORM-level deduplication behavior during the search bug investigation. All root causes were verified independently by reading the actual source code and running tests before accepting any explanation.