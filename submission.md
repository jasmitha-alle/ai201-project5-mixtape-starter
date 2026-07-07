Codebase Map

app.py is the Flask app factory: it sets up SQLAlchemy against sqlite:///mixtape.db and registers four blueprints — songs, playlists, users, feed. models.py defines the schema: User, Tag, Song, ListeningEvent, Rating, Playlist, Notification, plus three association tables (friendships, song_tags, and playlist_entries, which adds position/added_by/added_at so playlist order is explicit rather than insertion-based). User keeps listening_streak and last_listened_at as columns rather than deriving them from ListeningEvent history.

routes/ has one blueprint per resource (songs.py, playlists.py, users.py, feed.py). Every route just parses the request, calls one function in services/, and turns the result into JSON, converting a ValueError into a 404/400. All real logic lives in services/: search_service (search_songs, get_song), streak_service (record_listening_event, update_listening_streak), feed_service (get_friends_listening_now, get_activity_feed), playlist_service (create_playlist, get_playlist_songs, etc.), and notification_service (create_notification, add_to_playlist, rate_song, get_notifications).

Data flow example — adding a song to a playlist vs. rating a song: POST /playlists/<id>/songs calls notification_service.add_to_playlist(), which appends the song to the playlist and then calls create_notification() so the original sharer gets notified. POST /songs/<id>/rate calls notification_service.rate_song(), which saves the Rating but never calls create_notification(). Same file, same "someone interacted with your shared song" shape, but only one path actually creates a notification.

Patterns: routes never touch the db directly, only services do. User/Song existence checks are repeated inline in almost every service function instead of being a shared helper. Notification creation is centralized in one function, but nothing forces each interaction type to call it — it's opt-in per service. Date/time logic (24-hour feed cutoff, day-over-day streak comparison) is hand-rolled separately in each service rather than shared.

How you reproduced it 

Issue #1 (streak resets on Sunday).
 How I reproduced it: in flask shell, loaded a user, set last_listened_at to a Saturday datetime and listening_streak to 12, then called update_listening_streak(user, <Sunday datetime>). Streak dropped to 1 instead of incrementing to 13. Listening again the next day (Monday) bumped it to 2, matching the report.

Issue #4 (no notification on rating).
 How I reproduced it: had one user add a friend's shared song to a playlist (notification arrived), then had the same user POST /songs/<song_id>/rate on a different song shared by that friend. GET /users/<friend_id>/notifications showed the playlist notification but nothing for the rating.

Issue #5 (last playlist song missing).
 How I reproduced it: added 3 songs to a playlist via POST /playlists/<id>/songs, then GET /playlists/<id>/songs — only 2 came back, missing the most recently added. Adding a 4th song revealed the 3rd and hid the 4th instead.