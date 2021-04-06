# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the user information of displayed tracks, likes, and for the User Search feature
* `POST /api/users` - sign up


### `session`
* `POST /api/session`  - log in
* `DELETE /api/session` - log out


### `tracks`
* `GET /api/tracks` - returns relevant tracks (filtered by data / params) 
* `GET /api/tracks/:id` - returns a track 
* `POST /api/tracks` - creates a track 
* `PATCH /api/tracks/:id` - update track info
* `DELETE /api/tracks/:id` - remove a track

### `likes`
* `POST /api/likes` - like a track
* `DELETE /api/likes/:id` - unlike a track

### `comments`
* `POST /api/tracks/:id/comments` - create a comment
* `DELETE /api/tracks/:id/:commentId` - remove a comment