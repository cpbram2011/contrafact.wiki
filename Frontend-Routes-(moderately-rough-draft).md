### Components

* Root
  * App
    * NavBar
    * MainContent?
    * Footer


***

### Routes

* /
  * splash
* /login
  * SessionForm
* /signup
  * SessionForm

* /feed
  * SongIndex
    * SongItem

* /users/:userId
  * ProfileComponent
  * (playlistIndex?)
  * SongIndex
    * SongItem

* /playlist/:playlistId
  * SongIndex
    * dSongItem
