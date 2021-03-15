# Backend Routes

## HTML
* `GET` `StaticPagesController#root`

## API Endpoints

### users
* `GET` to `/api/users/:user_id` returns user information for a specified user.
* `POST` to `/api/users` - sign up.
### session
* `POST` to /api/session - log in.
* `DELETE` to /api/session - log out.
### posts
* `GET` to `/api/posts` returns post information that corresponds to the passed `data/params`.
* `GET` to `/api/posts/:post_id` returns specific post.
* `POST` to `/api/posts` creates a new post.
* `PATCH` to `/api/posts/:post_id` edits a specific post.
* `DELETE` to `/api/posts/:post_id` removes a specific post.
### comments
* `POST` to `/api/comments` - creates a comment
* `PATCH` to `/api/comments/:id` - edits a comment
* `DELETE` to `/api/comments/:id` - removes a comment
### friends
* `GET` to `/api/users/:user_id/friends` returns all friends of a specific user
* `DELETE` to `/api/users/:user_id/friends/:friend_id` removes a friendship connection between two users
### friend_request
* `POST` to `/api/requests` send a friend request.
* `DELETE` to `/api/requests/:id` - delete a friend request
## Bonus
### photos
* `GET` to `/api/users/:user_id/photos` returns all photos for the specified user
* `DELETE` to `/api/users/:user_id/photos/:id` removes a specific picture only if it belongs to the current user