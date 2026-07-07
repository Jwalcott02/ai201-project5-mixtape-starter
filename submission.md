# AI Usage

I used AI assistance throughout this project primarily for codebase navigation and explaining unfamiliar patterns, not for finding bugs outright.

- **Tracing call chains:** Asked AI to help trace the path from HTTP routes to service functions (e.g., `POST /songs/<id>/listen` → `record_listening_event` → `update_listening_streak`), and to explain what Flask Blueprints are and how they connect to `app.py` via `register_blueprint`.
- **Explaining unfamiliar Python/SQLAlchemy behavior:** Asked for explanations of `datetime.weekday()` semantics (confirming Sunday = 6), Python slicing (`songs[:-1]`), and how SQLAlchemy's `db.session.query(Model)` deduplicates identical objects even when a `.outerjoin()` produces multiple matching rows.
- **Where AI's suggestions were wrong or incomplete:** While investigating Issue #3 (duplicate search results), AI initially suggested the bug was likely a straightforward join fan-out issue in `search_service.py`. I tested this directly with the existing test suite and live seeded data and found the code did NOT reproduce the reported behavior — SQLAlchemy's ORM-level deduplication actually prevented the duplication that would occur in raw SQL. AI also speculated about a "second code path" possibly involving tag-based search or duplicate tag rows in seed data; I checked `routes/songs.py`, `search_service.py` in full, and `seed_data.py` directly and confirmed none of those theories held up. I was ultimately unable to reproduce this bug and moved on to a different issue rather than accept an unverified guess.
- **Verification discipline:** For every hypothesis (the Sunday weekday check, the playlist slice, the missing notification call), I verified by running the actual test suite and/or reproducing the behavior with real code and real data before accepting any explanation as the root cause.

---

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

## Patterns Noticed

1. Routes delegate all logic to services; routes only parse requests and format responses.
2. Some routes are pure reads of stored state (`/streak`), while the logic that actually computes that state is triggered by a completely different, less obvious route (`/listen`) — worth remembering when tracing any bug, since the bug may not live near the route that "displays" the symptom.
3. Some join tables are bare (`friendships`, `song_tags`), while others carry meaningful metadata (`playlist_entries`), which affects what each relationship can represent.

---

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

I investigated this extensively but could not reproduce it. I traced `search_songs` in `search_service.py` and confirmed via the existing `test_search_no_duplicates_multi_tag_song` test (which passes) that SQLAlchemy's `db.session.query(Song)` deduplicates identical `Song` objects even when `.outerjoin(song_tags, ...)` produces multiple matching rows for a multi-tag song. I also tested against the live app with real seeded data (`curl "http://127.0.0.1:5000/songs/search?q=Crown"`) and got `count: 1`, no duplicate. I was unable to identify the specific condition that triggers the reported behavior and moved on to Bug #3 given time constraints.