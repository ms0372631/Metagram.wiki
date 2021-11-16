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
* `user_id` references `users`
* index on `[:username, :email, :session_token], unique: true`
## `posts`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed |
| `photo_url`| string | not null |
| `body` | text | not null |
| `create_at` | datetime | not null |
| `update_time` | datetime | not null |
* `author_id` references `users`
* index on `:author_id, unique: true`
## `comments`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed |
| `post_id` | integer | not null, indexed |
| `body` | text | not null |
| `create_at` | datetime | not null |
| `update_at` | datetime | not null  |
* `author_id` references `users`
* `post_id` references `posts`
* index on `[:author_id, :post_id], unique: true`
## `likes`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed |
| `post_id` | integer | not null, indexed |
| `comment_id` | integer | not null, indexed |
| `create_at` | integer | not null, indexed |
* `user_id` references `users`
* `post_id` references `posts`
* index on `[:author_id, :post_id], unique: true`
## `stories`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed |
| `create_at` | integer | not null, indexed |
* `author_id` references `users`
* index on `author_id, unique: true`
## `messages`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed |
| `receiver_id` | integer | not null, index |
| `create_at` | integer | not null, indexed |
* `author_id` references `users`
* `receiver_id` references `users`
* index on `[:author_id, :receiver_id], unique: true`
