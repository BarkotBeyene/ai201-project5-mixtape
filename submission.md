# Mixtape Bug Hunt — Submission

## AI Usage

I used Claude (via Claude Code) throughout this project as a pair for reading code and verifying hypotheses, not for guessing fixes blind. Specific uses:

- **Codebase orientation**: Before opening any issue, I had Claude read `app.py`, `models.py`, all of `routes/`, and all of `services/` and summarize each module's responsibility, then trace the call chain for one feature end-to-end (song rating → notification). This produced the codebase map below, which I verified myself by re-reading each file rather than taking the summary at face value.
- **SQLAlchemy `Query` vs. 2.0-style `select()` uniquing behavior (Issue #3)**: While investigating the search-duplicates bug, I suspected the `outerjoin` on `song_tags` was the cause, but the existing test (`test_search_no_duplicates_multi_tag_song`) and the live `/songs/search` endpoint both returned the *correct* count — no duplicates — which contradicted my read of the code. I asked Claude to explain the difference between legacy `Session.query(Model).all()` and `session.execute(select(Model))` in SQLAlchemy 2.0. It explained that the legacy `Query` API auto-deduplicates full-entity results by primary key. **I didn't take this on faith** — I verified it myself by running the exact same join as a raw Core `text()` query against the same in-memory database and counting rows directly (3 rows for a 3-tag song), then re-running the ORM version (1 row) to confirm the two disagreed. That raw-SQL check is what let me confirm the join was genuinely wrong at the SQL level even though it wasn't observable through the app in this environment.
- **Sunday boundary logic (Issue #1)**: I asked Claude to explain what `datetime.weekday()` returns for each day of the week, to double check my reading of `today.weekday() != 6` as "true for every day except Sunday" before touching the code. I verified this independently against the already-failing test `test_streak_increments_on_sunday`, which used explicit `datetime(2024, 6, 16, ...)` values with weekday comments, so I could cross-check Claude's explanation against a concrete date rather than trusting it in the abstract.
- **Where AI was *not* reliable**: I did not ask AI to "find the bug" up front for any issue — for all five, I located the specific function via the route → service call chain first, read it myself, formed a hypothesis, and only then used AI to sanity-check a specific mechanism (a datetime method, an ORM behavior) I wasn't 100% sure of. In every case I verified the explanation against actual code execution (a failing test, a raw SQL query, or a manual `flask shell`/script reproduction) rather than accepting it directly.

---

## Codebase Map

**`app.py`** — Flask application factory (`create_app()`). Initializes the `db` (Flask-SQLAlchemy) object, registers the four blueprints with their URL prefixes (`/songs`, `/playlists`, `/users`, `/feed`), and calls `db.create_all()`. This is the only place blueprints are wired up.

**`models.py`** — SQLAlchemy models for all entities: `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`. Three association tables handle many-to-many relationships: `friendships` (symmetric, self-referential on `User`), `song_tags` (Song↔Tag), and `playlist_entries` (Playlist↔Song, with extra columns `position`, `added_by`, `added_at` — songs in a playlist have an explicit order, not just insertion order). Every model has a `to_dict()` used directly by routes for JSON serialization — there's no separate serializer layer.

**`routes/`** — one blueprint per resource area. Each route function does request parsing (query args / JSON body), calls exactly one service function, and formats the response (`jsonify`, with a `try/except ValueError` → 400/404 pattern). No business logic lives here.
- `songs.py` — search, get-by-id, rate, record-a-listen.
- `playlists.py` — create, get metadata, get songs, add a song.
- `users.py` — get user, get streak, get/mark-read notifications.
- `feed.py` — friends-listening-now, activity feed.

**`services/`** — all business logic lives here; routes never touch the DB directly (except `routes/users.py`'s simple `get_user`, which just does a direct lookup).
- `streak_service.py` — `record_listening_event()` creates a `ListeningEvent` and calls `update_listening_streak()`, which compares the calendar date of `last_listened_at` to today and increments/resets/no-ops the streak.
- `feed_service.py` — `get_friends_listening_now()` finds each friend's most recent `ListeningEvent` within a recency window; `get_activity_feed()` is a separate, simpler function that just returns the N most recent events from friends with no recency filter at all.
- `search_service.py` — `search_songs()` does a case-insensitive `ilike` match on title/artist.
- `notification_service.py` — `create_notification()` is the single primitive that inserts a `Notification` row; `add_to_playlist()` and `rate_song()` are both supposed to call it after mutating state, plus `get_notifications()`/`mark_as_read()` for retrieval.
- `playlist_service.py` — `create_playlist()`, `get_playlist_songs()` (ordered by the `position` column on `playlist_entries`), `get_playlist()`, `get_user_playlists()`.

**Data flow — a friend rates your shared song → notification** (the feature I traced first to build this map):
1. Client sends `POST /songs/<song_id>/rate` with `{user_id, score}`.
2. `routes/songs.py::rate()` parses the body and calls `notification_service.rate_song(user_id, song_id, score)`.
3. `rate_song()` looks up the `Song` and the rating `User`, checks for an existing `Rating` row for that (user, song) pair (there's a `UniqueConstraint` on `(user_id, song_id)` in `models.py`) — updates it if present, else inserts a new one — and commits.
4. It should then call `notification_service.create_notification(user_id=song.shared_by, ...)` to notify the original sharer, mirroring exactly what `add_to_playlist()` does a few lines above it in the same file. This is the step that was missing (see Issue #4 below).
5. `create_notification()` inserts a `Notification` row for `song.shared_by`.
6. The sharer later calls `GET /users/<id>/notifications` → `routes/users.py::notifications()` → `notification_service.get_notifications()`, which queries `Notification` filtered by `user_id`, ordered by `created_at` descending.

**Patterns noticed**:
- Routes are thin: parse → call one service function → jsonify. All decision logic is in `services/`.
- Services raise `ValueError` for not-found/invalid-input cases; routes uniformly catch `ValueError` and convert to a 400/404 JSON response. There's no other exception type used for control flow.
- Every model exposes its own `to_dict()`; nothing external formats the JSON shape.
- The notification pattern is: mutate state, commit, then conditionally notify (skip if the actor is the same as the recipient) — this same shape appears in `add_to_playlist()` and (after my fix) `rate_song()`.

---

## Root Cause Analysis

### Issue #1 — My listening streak keeps resetting (Sundays)

**How I reproduced it**: Before touching any code, I ran the existing test suite (`pytest tests/`) and found `tests/test_streaks.py::test_streak_increments_on_sunday` already failing: it sets a user's `last_listened_at` to a Saturday, calls `update_listening_streak()` again with a Sunday timestamp one day later, and asserts the streak goes from 1 to 2. It asserted `1 == 2`, i.e., the streak reset to 1 instead of incrementing — exactly kenji's report (12 → 1, not 12 → 13, specifically on a Sunday).

**How I found the root cause**: The route chain is `POST /songs/<id>/listen` → `routes/songs.py::listen()` → `streak_service.record_listening_event()` → `update_listening_streak()`. I read `update_listening_streak()` (`services/streak_service.py`) line by line: it computes `days_since_last = (today - last_date).days` and branches on that value. The branch for `days_since_last == 1` read `elif days_since_last == 1 and today.weekday() != 6:` — the extra `and` clause was the tell. I confirmed `weekday()` semantics (Monday=0 … Sunday=6) against the test's own inline comments (`# weekday() == 6`), so `today.weekday() != 6` is `False` precisely when today is Sunday, which is exactly the day the bug reproduces on.

**The root cause**: On any day where exactly one day has passed since the last listen (the correct condition for incrementing), the code additionally required that today not be a Sunday. When today *is* Sunday, that added condition makes the `elif` false, so control falls through to the `else` branch (`user.listening_streak = 1`) even though only one calendar day had elapsed — the same branch used for "more than one day passed." The streak logic conflated "a new week started" with "a day was skipped," when those aren't the same thing.

**My fix and side-effect check**: I removed the `and today.weekday() != 6` clause, leaving `elif days_since_last == 1: user.listening_streak += 1`. This makes Sunday behave identically to every other day for the purposes of one-day-gap detection. Side-effect check: I re-ran the full `test_streaks.py` suite (all 5 tests), which also covers same-day no-op, first-ever listen, and multi-day-gap reset — all passed, confirming the fix didn't loosen the reset condition for real gaps (e.g., Monday → Wednesday still resets to 1).

---

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it**: Ran `pytest tests/test_playlists.py` before any changes. `test_playlist_returns_all_songs` failed with `assert 4 == 5` — a 5-song playlist seeded via `get_playlist_songs()` returned only 4. `test_playlist_returns_songs_in_order` failed showing `Track 5` (the last-added song) missing from the output, matching darius's report precisely: "Friday Energy" claims 7 songs but shows 6, and the missing one is always the most recent.

**How I found the root cause**: Traced `GET /playlists/<id>/songs` → `routes/playlists.py::get_songs()` → `playlist_service.get_playlist_songs()`. The function builds `songs` via a query joined on `playlist_entries` and explicitly `order_by(asc(playlist_entries.c.position))` — so the list is correctly ordered ascending by position, meaning the last element of `songs` is the most-recently-added song. The very next line was `return [song.to_dict() for song in songs[:-1]]`. Seeing the correctly-ordered query immediately followed by a `[:-1]` slice was the moment I was confident this was the root cause, not just a symptom — the query does exactly what the docstring above it claims ("returns all songs in the playlist"), but the return statement silently contradicts that promise by dropping the last item of an already-correctly-ordered list.

**The root cause**: `songs[:-1]` is a Python slice that drops the last element of the list. Because the list is ordered ascending by `position`, the last element is always the song with the highest position — i.e., the most recently added one. This explains darius's exact observation: adding a new song shifts what the highest position is, so it "frees" the previously-hidden song (now no longer last) and hides the new one instead.

**My fix and side-effect check**: Removed the `[:-1]` slice so the function returns `[song.to_dict() for song in songs]`, matching what the query and docstring already promised. Side-effect check: ran the full `test_playlists.py` suite — `test_empty_playlist_returns_empty_list` still passes (an empty list sliced or not is still empty, so this wasn't a case the bug happened to protect), and `test_playlist_returns_songs_in_order` now asserts all 5 titles in the correct order, confirming ordering logic itself was never the problem — only the final truncation was.

---

### Issue #4 — No notification when a friend rates your song

**How I reproduced it**: Used a Python script against the app context (`flask shell`-equivalent) with the seeded database: picked a song shared by `nova`, called `notification_service.rate_song(kenji.id, song.id, 5)` (kenji and nova are friends per `seed_data.py`), then called `get_notifications(nova.id)` before and after. Notification count was unchanged (before == after), while the rating itself was saved correctly (visible via the song's ratings) — matching aaliya's report exactly: "rating is saved... but no notification is ever created."

**How I found the root cause**: Traced `POST /songs/<id>/rate` → `routes/songs.py::rate()` → `notification_service.rate_song()`. I read `rate_song()` top to bottom: it validates the score, looks up the song and rater, upserts a `Rating` row, and commits — then returns. Per the hint that this bug is architectural, I compared it line-by-line against `add_to_playlist()` (same file, defined just above it), which follows the shape: mutate state → commit → `if <actor> != <original owner>: create_notification(...)`. `rate_song()` had the "mutate state → commit" part but the notify step was entirely absent — not a typo in a condition, but a missing block of code that exists in the sibling function and doesn't exist here at all.

**The root cause**: `rate_song()` never calls `notification_service.create_notification()`. The notification-creation step that `add_to_playlist()` implements (notify `song.shared_by` when the actor isn't the sharer) was simply never written for the ratings path — the two actions (add-to-playlist, rate) are meant to follow the same notify-the-sharer pattern, but only one of them actually does.

**My fix and side-effect check**: Added, immediately after the existing commit in `rate_song()`, a call to `create_notification(user_id=song.shared_by, notification_type="song_rated", body=f"{rater.username} rated your song '{song.title}' {score} stars.")`, guarded by `if song.shared_by != user_id` — the exact same actor-check `add_to_playlist()` uses to avoid self-notifications. Side-effect check: I re-ran the reproduction script and confirmed (a) a friend's rating now produces exactly one new notification with the expected body/type, and (b) the song's own sharer rating their own song does *not* produce a notification (before/after count unchanged), matching the existing self-notify guard convention. I also ran the full `pytest tests/` suite to confirm `add_to_playlist()`'s notification path — untouched — still behaves correctly.

---

### Issue #2 — Friends Listening Now shows people from yesterday evening

**How I reproduced it**: Wrote a script that inserts a `ListeningEvent` for a friend timestamped at 11pm "the previous night," then calls `get_friends_listening_now()` with a fixed "now" of 9am the following morning (mocking `datetime.now`). The friend appeared in the result — despite the gap being roughly 10 hours and crossing a calendar day boundary — exactly matching nova's report about darius.

**How I found the root cause**: Traced `GET /feed/<id>/listening-now` → `routes/feed.py::listening_now()` → `feed_service.get_friends_listening_now()`. At the top of the file: `RECENT_THRESHOLD = timedelta(hours=24)`, and inside the function: `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD`, then a filter `ListeningEvent.listened_at >= cutoff`. This is a sliding 24-hour lookback window anchored to the current instant, not to the start of the current calendar day. I confirmed this was the actual cause (not just suspicious) by checking that an event exactly 23 hours old passes the filter while nova's report says it should not, since the event happened "yesterday" in calendar terms.

**The root cause**: The feed's definition of "recent" is "within the last 24 hours" (a rolling window), but the product intent per the issue ("what they've played today") is "since the start of today" (a calendar-day boundary). An event at 11pm one night is under 24 hours old for the entire next day, up until 11pm the following night — so it stays visible for nearly a full extra day beyond the calendar day it happened on, which is exactly the "hangs around until the same time next day" behavior reported.

**My fix and side-effect check**: Replaced the rolling cutoff with `datetime.combine(now.date(), time.min, tzinfo=timezone.utc)` — midnight UTC of the current day — and removed the now-unused `RECENT_THRESHOLD` constant. Side-effect check: I re-ran my reproduction script with two scenarios — an event at 11pm the prior day (now correctly excluded) and an event at 7am the same day (still correctly included) — and confirmed `get_activity_feed()`, the *other* function in the same file, is untouched and doesn't reference the cutoff at all (by design, per its own docstring: "not filtered by recency"), so its unrelated behavior couldn't have been affected. Full `pytest tests/` suite still passes.

---

### Issue #3 — The same song shows up twice (or three times) in search

**How I reproduced it**: This one required going past the HTTP layer. I first tried the obvious reproduction — `GET /songs/search?q=Anthem` against the seeded app, and running the existing `tests/test_search.py` — and **both showed the correct result (1 match, not 3)**, even for "Crown Heights Anthem" which the seed data comments explicitly say has 3 tags "to expose Issue #3." Rather than concluding there was no bug, I reproduced the query at the raw-SQL level: I ran the exact same `Song` + `song_tags` `outerjoin` as a compiled Core `text()` query against the same data and counted the raw rows returned by the database engine — it came back with 3 identical rows for the one song. So the join *does* fan out at the SQL level; it just wasn't observable through `search_songs()`'s return value.

**How I found the root cause**: Traced `GET /songs/search?q=...` → `routes/songs.py::search()` → `search_service.search_songs()`. The query is `db.session.query(Song).outerjoin(song_tags, Song.id == song_tags.c.song_id).filter(<title/artist match>).all()`. The join brings in one `song_tags` row per tag the song has, and since nothing in the `WHERE`/`SELECT` constrains or collapses on tags, a song with 3 tags produces 3 SQL rows for the same song. The reason this didn't show up as 3 duplicate dicts in `.all()`'s Python return value is that `db.session.query(...)` is SQLAlchemy's legacy `Query` API, which auto-deduplicates full-entity results by primary key when hydrating ORM objects from raw rows — a behavior I confirmed by comparing the raw-SQL row count (3) against the ORM `.all()` result (1) on identical data. The join was never actually needed in the first place: `Song.tags` (used by `to_dict()`) is a separate relationship that re-queries tags independently, and nothing in `search_songs()` filters or selects using `song_tags` columns.

**The root cause**: `search_songs()` joins `Song` to `song_tags` for no functional reason — no tag-based filtering or selection happens — and that join multiplies each matching song's row once per associated tag. The results happened to render correctly in this specific SQLAlchemy/Flask-SQLAlchemy version because of the legacy Query API's entity-deduplication behavior, but the underlying query is still objectively wrong: it depends on incidental ORM behavior to hide a real SQL-level duplication bug, and would visibly break under a different query API (e.g., `session.execute(select(Song)...)`, the SQLAlchemy 2.0-style call) or a different SQLAlchemy version.

**My fix and side-effect check**: Removed the `outerjoin(song_tags, ...)` (and the now-unused `Tag`/`song_tags` imports) entirely, since it served no purpose — `search_songs()` now just filters `Song` directly on title/artist. Side-effect check: I re-ran the raw-SQL-style check and confirmed the query no longer references `song_tags` at all, eliminating the fanout at its source rather than papering over it with `.distinct()`. I also confirmed songs still report their tags correctly in the response (`results[0]['tags']` returned `['rap', 'hip-hop', 'boom bap']` for the 3-tag song), since `to_dict()` gets tags from the separate `Song.tags` relationship, not from the removed join. Full `pytest tests/` suite (13 tests, including all of `test_search.py`) still passes.

---

## Summary

All 5 issues were fixed, each as its own commit on `bugfix/mixtape`:

1. `fix: increment listening streak on Sundays instead of resetting it`
2. `fix: stop dropping the most recently added playlist song`
3. `fix: create a notification when a friend rates your shared song`
4. `fix: use calendar-day boundary instead of rolling 24h window for listening-now feed`
5. `fix: remove unnecessary tag join causing duplicate rows in song search`

Final verification: full `pytest tests/` suite (13 tests) passes with no regressions.
