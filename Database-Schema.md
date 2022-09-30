# Database Schema

Users
column name | data type | details
-- | -- | --
id | integer | not null, primary key
username | string | not null, indexed, unique
email | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many owned_games
* has_many reviewed_games

Games
column name | data type | details
-- | -- | --
id | integer | not null, primary key
title | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

Reviews
column name | data type | details
-- | -- | --
id | integer | not null, primary key
user_id | integer | not null, indexed, foreign key
game_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null
* user_id references users
* game_id references games
* index on [:user_id, :game_id], unique: true
* belongs_to user
* belongs_to game
