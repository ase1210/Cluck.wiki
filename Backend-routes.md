# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `chatrooms`
* `GET /api/chatrooms/` - returns a list of all chatrooms
* `GET /api/chatrooms/:chatroom_id` - returns the chatroom information as well as the messages it contains
* `POST /api/chatrooms` - create a new chatroom
* `PATCH /api/chatrooms/:chatroom_id` - update a chatroom (only chatroom admin can do this)
* `DELETE /api/chatrooms/:chatroom_id` - delete a chatroom (only chatroom admin can do this)

### `messages`
* `POST /api/messages` - create a new message
* `PATCH /api/messages/:message_id` - update a message (only message author can do this)
* `DELETE /api/messages/:message_id` - delete a chatroom (only message author can do this)

### `chatroom_users`
* `POST /api/chatroom_users` - allows users to join a chatroom
* `DELETE /api/chatroom_users/:chatroom_users_id` - delete chatroom membership