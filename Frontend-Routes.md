# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page displays up to five Albums(Mixes - various songs from an Artist or group of Artists) with a brief summary of no more than 4 of the Artists involved. Also included is a navigation bar with login/signup buttons that will respectively navigate to a login or signup page. Each Album/Mix will show and navigate to recommended Albums based on various criteria such as liked Songs, previously listened to Songs, similar genre's of Songs that meet aforementioned criteria of the logged in user_. Logged in users can utilize seperate navigation bar on the left hand of this page to access their library which includes User created Playlists and profile_picture/public_name of followed Users.


## `/users/:user_id`

This page displays a user's profile with the option to read their info and depending on if you're the user, you can update and delete. This includes their profile_image, username, their amount of public playlists, amount following that links to page that displays a grid of User's followed that includes their profile_image and username.


* `GET /users/:user_id` (read details of user)
* `GET /users/:user_id/followers` (read followers info of user)
* `GET /users/:user_id/following` (read following info of user)
* `PUT /users/:user_id` (update user)
* `DELETE /users/:user_id` (delete user)

## `/artists/create`

If User is logged in, this page displays a form to add option for User to become an Artist. Otherwise will redirect to login.

* `POST /artists/create` (allows user to become a new artist)

## `/artists/:artist_id`

This page will show information about an individual Artist. If logged in User is authenticated as the Artist, option to update details and delete Artist. After deletion will redirect to User profile. 

* `GET /artists/:artist_id` (read details of artist)
* `PUT /artists/:artist_id` (update artist)
* `DELETE /artists/:artist_id` (deletes artist)


## `/albums/create`

This page will display form to create an Album for authenticated Artists. Otherwise will show authentication error.

* `POST /albums/create` (create album)

## `/albums/:album_id`

This page will show information about an individual Album. If logged in User is authenticated as the Album creator, option to add Songs and delete Album. After deletion will redirect to User profile.

* `GET /albums/:album_id` (read details of album)
* `PUT /albums/:album_id` (updates album)
* `DELETE /albums/:album_id` (deletes album)


## `/songs/create`

This page will display a form to create a song for an authenticated Artist. 

* `POST /songs/create` (creates song)


## `/songs/:song_id`

This page will show information about an individual Song. If logged in User is authenticated as the Song creator, option to add Songs and delete Song. After deletion will redirect to User profile.

* `GET /songs/:song_id` (read details of song)
* `PUT /songs/:song_id` (updates song)
* `DELETE /songs/:song_id` (deletes song)


## `/playlists/create`

This page will show form to create a Playlist. After creation will redirect you to created Playlist.

* `POST /playlists/create` (create playlist)


## `/playlists/playlist_id`

This page will show information about an individual Song. If logged in User is authenticated as the Song creator, option to add Songs and delete Song. After deletion will redirect to User profile.

* `GET /playlists/:playlist_id` (read info of playlist)
* `PUT /playlists/:playlist_id` (updates a playlist)
* `DELETE /songs/:playlist_id` (deletes a playlist)


## `/genres`

This page will show a list of all available genres. Clicking one of the genres will redirect User. 

* `GET /genres` (read/list available genres)


## `/genres/:genre_name`

This page will show a horizontal limit of up to 4 Songs, Artists, Albums, and Playlists that are associated with the genre_name. Most interacted with Playlist that includes genre_name will also be showcased.

* `GET /genres/:genre_name` (read/list artists,songs,albums for genre_name)