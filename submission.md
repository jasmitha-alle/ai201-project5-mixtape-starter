screenshot: https://drive.google.com/file/d/1beG8nOGWOWKiye7-5pQ6xkT98dTKHTlD/view?usp=sharing
AI Usage 


I used Claude early on to help structure the formatting of this submission.md — organizing sections. 

For Issue #1 (the Sunday streak bug), I'd been stuck for a while, so I asked Claude directly: "why does this reset on Sundays?" It pointed me to the today.weekday() != 6 check nested inside the elif days_since_last == 1 branch as the reason the condition fails specifically on Sundays. I didn't just take that — I verified it independently in flask shell: set a user's last_listened_at to a Saturday with listening_streak = 12, called update_listening_streak() on a Sunday, and confirmed it dropped to 1 instead of 13, matching what Claude had explained. That's the same reproduction documented in the Issue #1 entry above.

For Issues #4 and #5, I found both root causes myself by reading notification_service.py and playlist_service.py directly. I used it afterward as a second pass on my fixes:  "asked whether removing the songs[:-1] slice could break pagination or ordering elsewhere" / "asked whether the create_notification() guard needed to exclude self-ratings". That check is reflected in the side-effect verification for those two entries (the single-song edge case for #5, and the self-rating guard for #4).

Codebase Map

app.py is the Flask app factory: it sets up SQLAlchemy against sqlite:///mixtape.db and registers four blueprints — songs, playlists, users, feed. models.py defines the schema: User, Tag, Song, ListeningEvent, Rating, Playlist, Notification, plus three association tables (friendships, song_tags, and playlist_entries, which adds position/added_by/added_at so playlist order is explicit rather than insertion-based). User keeps listening_streak and last_listened_at as columns rather than deriving them from ListeningEvent history.

routes/ has one blueprint per resource (songs.py, playlists.py, users.py, feed.py). Every route just parses the request, calls one function in services/, and turns the result into JSON, converting a ValueError into a 404/400. All real logic lives in services/: search_service (search_songs, get_song), streak_service (record_listening_event, update_listening_streak), feed_service (get_friends_listening_now, get_activity_feed), playlist_service (create_playlist, get_playlist_songs, etc.), and notification_service (create_notification, add_to_playlist, rate_song, get_notifications).

Data flow example — adding a song to a playlist: POST /playlists/<id>/songs is handled by routes/playlists.py, which parses the request and calls notification_service.add_to_playlist(playlist_id, song_id, user_id). That function creates a new playlist_entries row (storing position, added_by, and added_at), then calls create_notification() so the friend who originally shared the song is notified that it was added to a playlist. The route takes the returned dict and serializes it as the JSON response.

Patterns: routes never touch the db directly, only services do. User/Song existence checks are repeated inline in almost every service function instead of being a shared helper. Notification creation is centralized in one function, but nothing forces each interaction type to call it — it's opt-in per service. Date/time logic (24-hour feed cutoff, day-over-day streak comparison) is hand-rolled separately in each service rather than shared.

Root Cause Analysis

Issue #1 — streak resets on Sunday

How reproduced: in flask shell, set a user's last_listened_at to a Saturday and listening_streak to 12, then called update_listening_streak(user, <Sunday>). Streak dropped to 1 instead of 13.

How I found it: traced routes/songs.py listen() -> streak_service.record_listening_event() -> update_listening_streak(). The increment branch reads elif days_since_last == 1 and today.weekday() != 6 — a weekday check inside what should be a plain "one day passed" comparison was the giveaway.

Root cause: weekday() returns 6 for Sunday, so on Sundays that condition is always False, the elif fails, and it falls through to the else branch that resets the streak to 1 — even though only one day passed.

Fix and side-effect check: removed and today.weekday() != 6, leaving elif days_since_last == 1:. Verified live: Sat(12) -> Sun listen now gives 13, not 1. Same-day and multi-day-skip cases still behave correctly, and test_streaks.py still passes (5/5).

Issue #4 — no notification when a song is rated

How reproduced: had a user add a friend's shared song to a playlist (notification arrived), then rate a different song from the same friend. Notifications showed the playlist add but nothing for the rating.

How I found it: compared notification_service.add_to_playlist() and rate_song() side by side. add_to_playlist() ends with a create_notification() call; rate_song() saves the Rating and returns — no such call anywhere in it.

Root cause: rate_song() never calls create_notification(). The rating itself saves fine; the notification step that every other "interacted with your shared song" path has just doesn't exist here.

Fix and side-effect check: added a create_notification() call before the return, guarded by if song.shared_by != user_id (same guard as add_to_playlist(), so self-ratings don't self-notify). Verified live: darius rating nova's song produced a song_rated notification without affecting the existing playlist-add notification. No test coverage exists for notifications, so this was checked manually.

Issue #5 — last playlist song never shows up

How reproduced: added 3 songs to a playlist, then fetched it — only 2 came back, missing the newest. Adding a 4th revealed the 3rd and hid the 4th instead.

How I found it: started at the route — GET /playlists/<id> in routes/playlists.py just calls playlist_service.get_playlist_songs(playlist_id) and returns the result with no filtering of its own, so the bug had to be inside that service function. I opened playlist_service.py and read get_playlist_songs() top to bottom: it queries PlaylistEntry ordered by position and builds the list correctly — right up until the return statement, where songs[:-1] slices off the last element. That line was the moment I was confident I'd found it, since dropping the highest-position entry matches exactly the symptom (the most recently added song always missing).

Root cause: get_playlist_songs() builds the correct ordered list, then truncates it with songs[:-1] before returning — always dropping whichever song has the highest position, i.e. the most recently added.

Fix and side-effect check: removed the [:-1] slice. Verified live: all 3 seeded playlists now return the full entry count (7/7, previously 6/7). Also confirmed the 1-song edge case, which previously returned nothing at all. test_playlists.py still passes (3/3).