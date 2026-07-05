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

**How I reproduced it:** Ran the existing `test_streak_increments_on_sunday` test in `tests/test_streaks.py`, which calls `update_listening_streak` directly with a Saturday timestamp followed by a Sunday timestamp. Expected the streak to increment from 1 to 2 (a valid 1-day gap), but it reset to 1 instead. Confirmed with `pytest tests/test_streaks.py -v` — test failed with `assert 1 == 2`.

**Root cause:** In `update_listening_streak` (`services/streak_service.py`), the increment condition is:
```python
elif days_since_last == 1 and today.weekday() != 6:
```
This adds an undocumented exception — the streak only increments on a 1-day gap if today is not Sunday (`weekday() == 6`). The function's own docstring lists no such exception; it only defines behavior based on day-gap (0, 1, or more than 1). Any time a user listens on a Sunday, this condition fails and execution falls to the `else` branch, resetting the streak to 1 regardless of how long the actual streak was.

**Fix:** Removed the `and today.weekday() != 6` clause, so the streak increments on any valid 1-day gap:
```python
elif days_since_last == 1:
    user.listening_streak += 1
```

**Verification:** Re-ran `pytest tests/test_streaks.py -v` — all 5 tests pass, including `test_streak_increments_on_sunday`.

---

## Bug #2: Last song in a playlist never shows up

**Issue:** The last song in a playlist never shows up.

**How I reproduced it:** Ran `test_playlist_returns_all_songs` and `test_playlist_returns_songs_in_order` in `tests/test_playlists.py`. Both failed: the first showed only 4 of 5 songs returned (`assert 4 == 5`); the second showed "Track 5" specifically missing from the ordered list.

**Root cause:** In `get_playlist_songs` (`services/playlist_service.py`), the final line is:
```python
return [song.to_dict() for song in songs[:-1]]
```
The slice `songs[:-1]` excludes the last item of any list, regardless of its length. Since `songs` is already correctly ordered by `position` ascending, this consistently drops the last song in the playlist — the docstring's own note ("This function returns all songs in the playlist") directly contradicts what the code does.

**Fix:** Removed the slice so the full ordered list is returned:
```python
return [song.to_dict() for song in songs]
```

**Verification:** Re-ran `pytest tests/test_playlists.py -v` — all tests pass, all 5 songs returned in correct order.

---

## Bug #3: Missing notification when a song is rated

**Issue:** I got notified when a friend added my song to a playlist but not when they rated it.

**How I reproduced it:** Called `rate_song(user_id, song_id, score)` with a `user_id` different from the song's `shared_by` user, then checked `get_notifications(song.shared_by)` — the notification list was empty, confirming no notification was ever created for a rating event.

**Root cause:** In `notification_service.py`, `add_to_playlist()` calls `create_notification(...)` after adding a song to a playlist, notifying the song's original sharer. `rate_song()` performs the equivalent save-and-commit logic for ratings but never calls `create_notification(...)` at all — the notification step was simply never implemented for this code path. This is an architectural gap (a missing call), not a logic error in existing code.

**Fix:** Added a `create_notification` call at the end of `rate_song`, mirroring the pattern used in `add_to_playlist`:
```python
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score}/5.",
    )
```

**Verification:** Manually called `rate_song` with a non-owner user, then confirmed `get_notifications(song.shared_by)` returned a new notification with `notification_type="song_rated"`.

---

## Bug #4 (Search duplicates) — Attempted, not resolved

I investigated Issue #3 ("the same song keeps showing up twice in search") extensively but could not reproduce it. I traced `search_songs` in `search_service.py`, confirmed via testing that SQLAlchemy's `db.session.query(Song)` deduplicates identical `Song` objects even when a `.outerjoin(song_tags, ...)` produces multiple matching rows (verified via the existing `test_search_no_duplicates_multi_tag_song` test, which passes). I also tested against the live app with real seeded data (`curl "http://127.0.0.1:5000/songs/search?q=Crown"`) and got `count: 1`, no duplicate. I was unable to identify the specific condition that triggers the reported duplicate and moved on to a different bug given time constraints.