# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`
## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed a gallery of his/her posts and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `Post /api/session` - log in
* `DELETE / api/session` - log out
## `posts`
* `GET /api/posts` - returns relevant posts (filtered by `data`/`params)
* `GET /api/posts/:id` - return post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post
## `comments`
* `GET /api/comments/:id` - returns comment
* `POST /api/comments` - creates a post
* `PATCH /api/comments/:id` - edit a post
* `DELETE /api/comments/:id` - remove a post
* `GET
## `likes`
* `POST /api/likes` - creates a like
* `DELETE /api/likes/:id` - remove a like
## `stories`
* `POST /api/comments` - creates a story
* `DELETE /api/comments` - remove a story
## `messages`
* `GET /api/messages` - returns relevant messages (filtered by `data`/`params)
* `GET /api/messages/:id` - returns message
* `POST /api/messages` - creates a message
* `PATCH /api/messages/:id` - edit a message
* `DELETE /api/messages/:id` - remove a message

Note: likes does do not include a GET route because we will have these routes render the api/posts/show.json.jbuilder view. See [Sample State](https://github.com/ms0372631/Metagram/wiki/sample-state).
