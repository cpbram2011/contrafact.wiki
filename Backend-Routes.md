## HTML

* `GET / StaticPagesController#root`

## API Endpoints
### users
* `POST /api/users` - sign up
* `GET /api/users/:id` - user profile

### session
* `POST /api/session` - log in
* `DELETE /api/sesssion` - log out

### songs

* `GET /api/songs/:id` -get single song
* `POST /api/songs` -create song
* `PATCH /api/songs/:id` -update song(/info)
* `DELETE /api/songs/:id` - delete song

### playlists

* `GET /api/playlists/:id` -get single playlist
* `POST /api/playlists` -create playlist
* `PATCH /api/playlists/:id` -update playlist(/info)
* `DELETE /api/laylist/:id` - delete playlist

## BONUS

### Likes

* `POST /api/songs/likes` -create like
* `DELETE /api/songs/likes/:id` - delete like


### comments

* `POST /api/songs/:songId/comments` -create comment
* `DELETE /api/comments/:id` - delete comment








