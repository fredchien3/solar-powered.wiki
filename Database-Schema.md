# Database Schema

## `users`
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
+ `has_many cart_items` (joins table)
+ `has_many games_in_cart` through `cart_items`
+ `has_many owned_games` through `game_ownerships`
+ `has_many game_ownerships` (joins table)
+ `has_many owned_games` through `game_ownerships`
+ `has_many reviews`

## `games`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null, indexed              |
| `image_url`          | string    |                                |
| `price`              | float     | not null                       |
| `release_date`       | date      | not null                       |
| `short_description`  | text      | not null                       |
| `long_description`   | text      | not null                       |
| `developer`          | string    | not null                       |
| `publisher`          | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
| `main_image_url`     | string    | not null                       |
| `banner_image_url`   | string    | not null                       |
| `image_urls`         | text      | not null, is an Array          |

+ index on `title`
+ index on `developer`
+ index on `publisher`
+ `has_many game_ownerships`
+ `has_many owners`

## `cart_items`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `game_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`  
+ `game_id` references `games`
+ index on `[:user_id, :game_id], unique: true`
+ `belongs_to user_id`
+ `belongs_to game_id`

## `library_items`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `game_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`  
+ `game_id` references `games`
+ index on `[:user_id, :game_id], unique: true`
+ `belongs_to user_id`
+ `belongs_to game_id`

## `wishlist_items`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `game_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`  
+ `game_id` references `games`
+ index on `[:user_id, :game_id], unique: true`
+ `belongs_to user_id`
+ `belongs_to game_id`

## `reviews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `recommended`        | boolean   | not null, indexed              |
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

## `review_votes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `review_id`       | integer   | not null, indexed, foreign key |             
| `value`           | string    | not null, indexed              |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `review_id` references `reviews`
+  index on `[:review_id, :user_id], unique: true`
+ `belongs_to review`
+ `belongs_to user`
+ `value` must be either "yes", "no", or "funny"