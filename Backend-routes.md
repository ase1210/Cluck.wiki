# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up
* `GET /api/users` - returns a list of all users with their avatar images and username

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `chatrooms`
* `GET /api/chatrooms/` - returns a list of all chatrooms
* `GET /api/chatrooms/:chatroom_id` - returns the chatroom information as well as the messages it contains
* `POST /api/chatrooms` - create a new chatroom

### `messages`
* `POST /api/messages` - create a new message
* `DELETE /api/messages/:message_id` - delete a message (only message author can do this)

### `chatroom_users`
* `POST /api/chatroom_users` - allows users to join a chatroom
* `PATCH /api/chatroom_users/:chatroom_users_id` - update chatroom membership status