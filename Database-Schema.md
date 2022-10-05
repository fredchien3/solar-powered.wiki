# Database Schema

## Users
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many game_ownerships` (joins table)
+ `has_many owned_games through game_ownerships`
+ `has_many reviews`
+ `has_many reviewed_games through reviews`

## Games
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `title`
+ `has_many game_ownerships`
+ `has_many owners`

## GameOwnerships
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `game_id`            | integer   | not null, indexed, foreign key |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`  
+ `game_id` references `games`
+ index on `[:user_id, :game_id], unique: true`
+ `belongs_to user_id`
+ `belongs_to game_id`

## Reviews
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `game_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `author_id` references `users`
+ `game_id` references `games`
+ index on `[:author_id, :game_id], unique: true`
+ `belongs_to author`
+ `belongs_to game`