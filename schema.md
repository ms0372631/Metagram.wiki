# Postgres Database Schema

## `users`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
## `posts`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `create_at` | datetime | not null |
| `update_time` | datetime | not null |
* index on `user_id`
## `comments`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `post_id` | integer | not null, indexed |
| `create_at` | datetime | not null |
| `update_at` | datetime | not null  |
* indexed on `user_id`
* indexed on `post_id`
## `likes`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `comment_id` | integer | not null, indexed |
| `create_at` | integer | not null, index |
* indexed on `user_id`
## `stories`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `create_at` | integer | not null, indexed |
* indexed on `user_id`
## `messages`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `create_at` | integer | not null, indexed |
* indexed on `user_id`
