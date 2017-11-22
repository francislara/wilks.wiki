# Database Schema

## `users`

| column name     | data type      | details                   |
| :-------------- | :------------- | :------------------------ |
| `id`              | integer        | not null, primary key     |
| `username`     | string         | not null, indexed         |
| `email`           | string         | not null, indexed, unique |
| `password_digest` | string         | not null                  |
| `session_token`   | string         | not null, indexed, unique |
| `img_url`         | string         |                           |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |

+ `username` will be displayed, `email` will be used to login

----------------------------------------------------------------

## `servers`

| column name     | data type      | details                        |
| :-------------- | :------------- | :------------------------      |
| `id`              | integer        | not null, primary key          |
| `name`            | string         | not null                       |
| `owner_id`        | integer        | not null, indexed, foreign key |
| `img_url`         | string         |                                |
| `created_at`      | datetime       | not null                       |
| `updated_at`      | datetime       | not null                       |

 + `owner_id` references `users`
----------------------------------------------------------------

## `channels`

| column name     | data type      | details                        |
| :-------------- | :------------- | :------------------------      |
| `id`              | integer        | not null, primary key          |
| `name`            | string         | not null                       |
| `server_id`       | integer        | not null, indexed, foreign key |
| `created_at`      | datetime       | not null                       |
| `updated_at`      | datetime       | not null                       |
----------------------------------------------------------------

## `messages`

| column name     | data type      | details                        |
| :-------------- | :------------- | :------------------------      |
| `id`              | integer        | not null, primary key          |
| `body`            | textarea       | not null                       |
| `channel_id`      | integer        | not null, indexed, foreign key |
| `author_id`         | integer        | not null, indexed, foreign key |
| `created_at`      | datetime       | not null                       |
| `updated_at`      | datetime       | not null                       |

 + `author_id` references `users`
----------------------------------------------------------------

## `members`

| column name     | data type      | details                        |
| :-------------- | :------------- | :------------------------      |
| `id`              | integer        | not null, primary key          |
| `server_id`      | integer        | not null, indexed, foreign key |
| `user_id`         | integer        | not null, indexed, foreign key |
| `created_at`      | datetime       | not null                       |
| `updated_at`      | datetime       | not null                       |

-------------------------------------------------------------

## `direct_messages`


| column name     | data type      | details                        |
| :-------------- | :------------- | :------------------------      |
| `id`              | integer        | not null, primary key          |
| `body`            | text           | not null                     |
| `author_id`       | integer        | not null, indexed, foreign key |
| `recipient_id`    | integer        | not null, indexed, foreign key |
| `created_at`      | datetime       | not null                       |
| `updated_at`      | datetime       | not null                       |

+ `author_id` and `recipient_id` both reference `users`
-------------------------------------------------

## `friends`

| column name       | data type      | details                        |
| :--------------   | :------------- | :------------------------      |
| `id`              | integer        | not null, primary key          |
| `user_id`         | integer        | not null, indexed, foreign key |
| `friend_id`       | integer        | not null, indexed, foreign key |
| `pending`         | boolean        | not null                       |
| `created_at`      | datetime       | not null                       |
| `updated_at`      | datetime       | not null                       |

+ `friend_id` references `users`

