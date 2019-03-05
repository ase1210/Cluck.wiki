# Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

* index on `username`, `unique: true`
* index on `session_token`, `unique: true`

## `messages`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `chatroom_id` | integer   | not null, indexed, foreign key |

* `author_id` references `users`
* index on `author_id`
* `chatroom_id` references `chatrooms`
* index on `chatroom_id`

## `chatrooms`

| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null, indexed, unique |
| `channel`     | boolean   | not null, indexed         |
| `admin_id`    | integer   | not null, indexed         |

* index on `name`, `unique: true`
* `admin_id` references `users`
* index on `channel`
* index on `admin_id`

## `chatroom_users`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `chatroom_id` | integer   | not null, foreign key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `active`      | boolean   | not null, indexed              |

* `chatroom_id` references `chatrooms`
* `user_id` references `users`
* index on `user_id`
* index on `active`
* index on `[:chatroom_id, :user_id]`, `unique: true`

### all tables will have timestamps