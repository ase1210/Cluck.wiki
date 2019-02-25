# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `chatroom`
* `GET /api/chatrooms/` - returns a list of all chatrooms
* `GET /api/chatrooms/:chatroom_id` - returns the chatroom information as well as the messages it contains


