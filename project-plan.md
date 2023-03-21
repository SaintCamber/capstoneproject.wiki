
# User Stories
## ADMIN User Stories
## Songs
    * Create
      * As an admin user, I want to be able to add a new song to the database via a form.
      * When I'm on the /new-song page:
      * I can enter the song's title, artist, album, genre, and release year.
      * So that the song can be added to the database and made available for users to listen to.
    * Read
      * As an admin user, I want to be able to view all songs in the database on a /songs page.
      * When I'm on the /songs page:
      * I can see a list of all songs in the database, including their title, artist, album, genre, and release year.
      * So that I can review the existing songs in the database.
    * Update
        * As an admin user, I want to be able to edit an existing song in the database.
        * When I'm on the /edit-song/:id page for a specific song:
        * I can modify the song's title, artist, album, genre, and release year.
        * So that I can update the song's information if it is incorrect or outdated.
    * Delete
        * As an admin user, I want to be able to delete an existing song from the database.
        * When I'm on the /delete-song/:id page for a specific song:
        * I can click a "Delete" button to permanently remove the song from the database.
        * So that I can remove songs that are no longer needed or that have incorrect information.
## Albums
    * Create
        * As an admin user, I want to be able to add a new album to the database via a form.
        * When I'm on the /new-album page:
        * I can enter the album's title, artist, genre, release year, and album art image URL.
        * So that the album can be added to the database and made available for users to listen to.
    * Read
        * As an admin user, I want to be able to view all albums in the database on an /albums page.
        * When I'm on the /albums page:
        * I can see a list of all albums in the database, including their title, artist, genre, release year, and album art image.
        * So that I can review the existing albums in the database.
    * Update
       * As an admin user, I want to be able to edit an existing album in the database.
       * When I'm on the /edit-album/:id page for a specific album:
       * I can modify the album's title, artist, genre, release year, and album art image URL.
       * So that I can update the album's information if it is incorrect or outdated.
    * Delete
       * As an admin user, I want to be able to delete an existing album from the database.
       * When I'm on the /delete-album/:id page for a specific album:
       * I can click a "Delete" button to permanently remove the album from the database.
       * So that I can remove albums that are no longer needed or that have incorrect information.
## Artists
    * Create
       * As an admin user, I want to be able to add a new artist to the database via a form.
       * When I'm on the /new-artist page:
       * I can enter the artist's name, genre, and artist image URL.
       * So that artists can be added to the database and made available for users to discover
    * Read
        * As an admin user, I want to be able to view all artists in the database on an /artists page.
        * When I'm on the /artists page:
        * I can see a list of all artists in the database, including their bio and available discography.
        * So that I can review the existing artists in the database.
    * Update
       * As an admin user, I want to be able to edit an existing artist in the database.
       * When I'm on the /edit-artist/:id page for a specific artist:
       * I can modify the artists bio info
       * So that I can update the artists information if it is incorrect or outdated.
    * Delete
       * As an admin user, I want to be able to delete an existing artist from the database.
       * When I'm on the /delete-artist/:id page for a specific artist:
       * I can click a "Delete" button to permanently remove the artist from the database.
       * So that I can remove artist that are no longer needed or that have incorrect information.

## Standard Users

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

* As a registered user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
       *these pages will more than likely be changed to modals as i prefer those for this functionality


### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page
      * So that I can easily log out to keep my information secure.

## Playlists

### Create playlist

* As a logged in user, I want to be able to create new playlists
  * When I'm on the `/new-playlist page:
    * I can give a title and description to a new playlist
      * So that I can listen to my favorite songs

### Viewing Playlists

* As a logged in _or_ logged out user, I want to be able to listen to my playlists and see the songs in order they will play in a list 
  * When I'm on the `/playlists page:
    * I can view the playlists i have created
      * So that I can read and or update/delete my playlists


### Updating playlists

* As a logged in user, I want to be able to edit my playlists by clicking an Edit button associated with the playlist anywhere that playlist appears.
  * When I'm on the `/playlists` page i should be able to edit the playlists via an edit button
  * anywhere a song is listed i should be able to add it to a playlist


### Deleting playlists

* As a logged in user, I want to be able to delete my playlists by clicking a Delete button associated with the playlist
  
    * I can click "Delete" to permanently delete a playlist I have created.
      * So that when I realize I no longer like the collection I can delete it

# Commenting on Playlists
## Add a Comment
  * As a logged in user, I want to be able to add comments to other users' playlists.
  * When I'm viewing another user's playlist:
  * I can click on a "Add Comment" button to open a form to submit a comment.
  * I can write my comment in the form and submit it.
  * So that I can share my thoughts and feedback on other users' playlists.
##View Comments
  * As a logged in or logged out user, I want to be able to view comments on other users' playlists.
  * When I'm viewing another user's playlist:
  * I can see a list of comments that other users have added to the playlist.
  * So that I can read what other users think about the playlist and discover new music.

## Updating comments
  * As a logged in user, I want to be able to edit my comments on playlists by clicking an Edit button associated with the comment.
  * When I'm on a playlist page and I have previously commented on the playlist:
  * I can click the "Edit" button associated with my comment to modify it.
  * So that I can correct any errors or update my thoughts on the playlist.

## Delete a Comment
  * As a logged in user, I want to be able to delete my own comments on other users' playlists.
  * When I'm viewing a comment that I've added to another user's playlist:
  * I can click on a "Delete" button to remove my comment from the playlist.
  * So that I can delete any comments that I no longer want to be associated with the playlist.



#Likes

### create likes 
* as a logged in user i would like to be able to click a like button on a song that adds the song to my liked songs playlist
* additionally i would eventually like to be able to like an album and add all the songs associated with it to my liked playlist
* if i have marked a song as like some sort of icon should be displayed along with the song when it appears to show that it's liked

### delete likes 
* as a logged in user i would like to be able to click the like button again to unlike the song and remove it from my liked songs playlist

### read likes 
* as a logged in user i would like to have an automatically populated playlist of all the songs I have liked



# Searching
* Search for songs or artists
  *As a user, I want to be able to search for songs or artists by typing keywords into a search bar.
  *When I'm on the /search page:
    * I can type in a keyword or phrase that matches the song or artist I'm looking for.
    * I can see a list of search results that match my query, with relevant information such as song title, artist, album, and length.
    * I can click on a result to be taken to a page with more information about the song or artist.
      *So that I can find the music I want to listen to quickly and easily.
# Playing Music
### Playing songs
* As a user, I want to be able to play songs directly from the website.
* When I'm on the /play page:
* I can see a visual representation of the song's waveform.
* I can click a Play button to start playing the song.
* I can click a Pause button to pause the song.
* I can drag a progress bar to skip to a specific part of the song.
* So that I can enjoy my favorite music without needing to use another app or program.
### Creating and playing playlists
* As a user, I want to be able to create playlists of songs and play them in order.
* When I'm on the /playlists page:
* I can click a button to create a new playlist.
* I can give the playlist a name and add songs to it.
* I can see a list of all my playlists, with the ability to play them in order.
* So that I can listen to my favorite songs in a specific order without needing to manually select each one.

# prospective feature stories for later refactoring and polishing
## Sharing
* Sharing songs or playlists
* As a user, I want to be able to share songs or playlists with my friends.
* When I'm on the /share page:
* I can click a button to share a song or playlist on social media or via email.
* I can see a list of sharing options, such as Facebook, Twitter, or email.
* I can select one or more options and share the song or playlist with my friends.
* So that I can share my favorite music with others and discover new music from my friends.

# Following
## Follow Other Users
  * As a logged in user, I want to be able to follow other users on the site.
  * When I'm on the /users page:
  * I can search for other users by username and see a list of users matching my search criteria.
  * When I'm on a user's profile page:
  * I can click a Follow button to start following that user.
  * So that I can keep up to date with the music preferences of users whose taste I appreciate.
## Unfollow Other Users
  * As a logged in user, I want to be able to unfollow other users on the site.
  * When I'm on a user's profile page that I am following:
  * I can click an Unfollow button to stop following that user.
  * So that I can control the users whose music preferences I am keeping track of.
## View Followed Users' Playlists
* As a logged in user, I want to be able to view playlists created by users that I am following.
  * When I'm on the /playlists page:
    * I can click a Followed Users' Playlists button to view a list of all the playlists created by users I am following.
    * So that I can easily access the playlists of users whose music preferences I am interested in.

