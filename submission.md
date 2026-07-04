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