# planned features 
1 CRUD songs 
2 CRUD playlists
3 R Search
4 crd likes 
5 store songs to be played in the cloud 
6 following users and listen to their playlists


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
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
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

* As a logged in user, I want to be able to delete myplaylists by clicking a Delete button associated with the playlist
  
    * I can click "Delete" to permanently delete a playlist I have created.
      * So that when I realize I no longer like the collection I can delete it


#Likes

### create likes 
* as a logged in user i would like to be able to click a like button on a song that adds the song to my liked songs playlist
* additionally i would eventually like to be able to like an album and add all the songs associated with it to my liked playlist
* if i have marked a song as like some sort of icon should be displayed along with the song when it appears to show that it's liked

### delete likes 
* as a logged in user i would like to be able to click the like button again to unlike the song and remove it from my liked songs playlist

### read likes 
* as a logged in user i would like to have an automatically populated playlist of all the songs I have liked



