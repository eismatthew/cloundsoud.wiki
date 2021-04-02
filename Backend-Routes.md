# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed tracks, likes, and for the User Search feature
* `POST /api/users` - sign up
* `POST /api/users/likes` - returns an index of another user's likes


### `session`
* `POST /api/session`  - log in
* `DELETE /api/session` - log out


### `tracks`
* `GET /api/tracks` - returns relevant tracks (filtered by data / params) 
* `GET /api/tracks/:id` - returns a track 
* `POST /api/tracks` - creates a track 
* `PATCH /api/tracks/:id` - edit a track
* `DELETE /api/tracks/:id` - remove a track

### `likes`
* `POST /api/likes` - like a track
* `DELETE /api/likes/:id` - unlike a track

### `comments`
* `POST /api/comments` - create a comment
* `DELETE /api/comments/:id` - remove a comment