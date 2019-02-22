# Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `full_name`       | string    | not null                  |
| `display_name`    | string    |                           |

* index on `email`, `unique: true`
* index on `session_token`, `unique: true`

## `messages`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `chatroom_id` | integer   | not null, indexed, foreign key |

* `author_id` references `users`
* index on `author_id`
* `chatroom_id` references `chatrooms`
* index on `parent_id`

## `chatrooms`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, unique      |
| `room_type`   | string    | not null, unique      |
| `admin_id`    | integer   | not null, unique      |

* index on `name`, `unique: true`
* index on `room_type`, `unique: true`
* `admin_id` references `users`
* index on `admin_id`, `unique: true`

## `chatroomUsers`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `chatroom_id` | integer   | not null, foreign key |
| `user_id`     | integer   | not null, foreign key |

* `chatroom_id` references `chatrooms`
* `user_id` references `users`
* index on `[:chatroom_id, :user_id]`, `unique: true`