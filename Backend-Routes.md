## HTML 
* `GET /` - `static_pages#root`

## API Endpoints 
### `users`
* `GET /api/users/:id` - fetches the user's profile page, which contains the user's education and experience. 
* `PATCH /api/users/:id` - updates the user's profile page
* `POST /api/users` - sign up new user 

### `sessions`
* `POST /api/session` - logs user in 
* `DELETE /api/session` - logs user out 

### `posts`
* `POST /api/posts` - create new post 
* `PATCH /api/posts/:id` - edit a post 
* `DELETE /api/posts/:id` - delete a post 

### `likes`
* `POST /api/likes` - like a post or comment
* `DELETE /api/likes/:id` - remove a like 

### `comments`
* `POST /api/comments` - create new comment
* `PATCH /api/comments/:id` - edit comment 
* `DELETE /api/comments/:id` - delete comment 

### `connections`
* `GET /api/connections` - fetches all connections that belong to current user 
* `POST /api/connections` - create new connection 
* `DELETE /api/connections/:id` - delete existing connection 