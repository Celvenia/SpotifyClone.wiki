# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Follows

* A logged in user may add or block/remove one of the User's Follows, removing it from the list of visible User's Follows without causing a refresh/redirect.

  * `POST /api/users/:user_id/followed`
  * `DELETE /api/users/:user_id/followed`
  * `POST /api/users/:user_id/following`
  * `DELETE /api/users/:user_id/following`

## Liked

* A logged in user can like or unlike a Song, Album, or Playlist with visible confirmation without causing a refresh/redirect. If Song is liked, adds Song to Liked Songs Playlist, unliked will remove Song from Liked Songs Playlist. If Album is liked, adds Album to list of Playlists to left nav bar/library, unliked removes from library. If Playlist is liked, adds Playlist to left nav bar/library, unliked removes from library.
  
  * `POST /api/songs/:song_id/likes`
  * `POST /api/songs/:song_id/likes`
  * `DELETE /api/songs/:song_id/likes`
  * `DELETE /api/songs/:song_id/likes`

  * `POST /api/playlist/:playlist_id/likes`
  * `POST /api/playlist/:playlist_id/likes`
  * `DELETE /api/playlist/:playlist_id/likes`
  * `DELETE /api/playlist/:playlist_id/likes`

  * `POST /api/albums/:album_id/likes`
  * `POST /api/albums/:album_id/likes`
  * `DELETE /api/albums/:album_id/likes`
  * `DELETE /api/albums/:album_id/likes`