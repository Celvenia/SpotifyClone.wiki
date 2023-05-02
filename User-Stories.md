# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the Home Page `/`.
      * So that I can easily log out to keep my information secure.

## PLAYLIST

### Create Playlist

* As a logged in user, I want to be able to create a new Playlist.
  * When I'm on my playlist page `/playlists`:
    * I can customize my playlist settings.
      * So that I can give it a name.

### Adding a Song to Playlist

* As a logged in user, I want to be able to add a new song to my Playlist.
  * When I'm on the `/playlists/:playlistId` page:
    * I can click "Add Song" to add a song from a Playlist someone created.
      * So that when I realize I like this song anymore I can add it and jam out.

### Viewing a Playlist

* As a logged in user, I want to be able to view my playlist.
  * When I'm on the `/playlists/` page:
    * I can view my playlist.
      * So that I can listen to my own music.

* As a logged in _or_ logged out user, I want to be able to view a specific Playlist and its associated artist and artist followers.
  * When I'm on the `/playlists/:playlistId` page:
    * I can view the artist playlist, as well as the associated artist followers.
      * So that I can add their music to my playlist.

### Updating Playlist

* As a logged in user, I want to be able to add to my Playlist by clicking an Add to my playlist button any time you are viewing another playlist.
  * When I'm on the `/playlists/:playlistId` Page:
    * I can click "Add to Playlist" to make permanent changes to my playlist I created.
      * So that I can build my playlist with music.

### Deleting Playlist

* As a logged in user, I want to be able to delete my Playlist by clicking a Delete button.
  * When I'm on the `/playlists` page:
    * I can click "Delete" to permanently delete a Playlist I created.
      * So that when I realize I don't like this playlist anymore I can delete it and make a new one.

### Removing Song from Playlist

* As a logged in user, I want to be able to delete a song off my playlist by clicking a Delete button.
  * When I'm on the `/playlists/:playlistId` page:
    * I can click "Remove Song" to remove a song from a Playlist I created.
      * So that when I realize I don't like this song anymore I can remove it and add a new one.