# Database Schema

## `users`

| column name     | data type      | details                   |
| :-------------- | :------------- | :------------------------ |
| `id`              | integer        | not null, primary key     |
| `username`        | string         | not null, indexed, unique |
| `email`           | string         | not null, indexed, unique |
| `password_digest` | string         | not null                  |
| `session_token`   | string         | not null, indexed, unique |
| `img_url`         | string         |                           |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |
----------------------------------------------------------------

## `servers`

| column name     | data type      | details                        |
| :-------------- | :------------- | :------------------------      |
| `id`              | integer        | not null, primary key          |
| `name`            | string         | not null, indexed, unique      |
| `description`     | textarea       | not null                       |
| `user_id`         | integer        | not null, indexed, foreign key |
| `img_url`         | string         |                                |
| `created_at`      | datetime       | not null                       |
| `updated_at`      | datetime       | not null                       |
----------------------------------------------------------------

## `channels`

| column name     | data type      | details                        |
| :-------------- | :------------- | :------------------------      |
| `id`              | integer        | not null, primary key          |
| `name`            | string         | not null, indexed, unique      |
| `description`     | textarea       | not null                       |
| `server_id`       | integer        | indexed, foreign key           |
| `user_id`         | integer        | indexed, foreign key           |
| `created_at`      | datetime       | not null                       |
| `updated_at`      | datetime       | not null                       |
----------------------------------------------------------------

## `messages`

| column name     | data type      | details                        |
| :-------------- | :------------- | :------------------------      |
| `id`              | integer        | not null, primary key          |
| `body`            | textarea       | not null                       |
| `channel_id`      | integer        | not null, indexed, foreign key |
| `user_id`         | integer        | not null, indexed, foreign key |
| `created_at`      | datetime       | not null                       |
----------------------------------------------------------------

