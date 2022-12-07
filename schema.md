# Postgres Database Schema

## `users`

| column name| data type  | details   |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `email`  | string  |   not null, indexed, unique |
| `user`  | string  |   not null, indexed, unique |
| `age`  | integer  |   not null |
| `password_digest`  | string  |  not null |
| `session_token`  | string  |  not null, indexed, unique |
| `created_at`  | datetime |  not null |
| `updated_at`  | datetime |  not null |
+ index on `email, unique: true`  
+ index on `session_token, unique: true` 
+ `has_many pins`
+ `has_many boards`
+ `has_many followers`
+ `has_many followings`

## `pins`
| column name| data type  | details   |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `title`  | string| not null |
| `description` |  text |   |
| `uploader_id` |  integer|  not null, indexed, foreign key |
| `board_id` |  integer|  indexed, foreign key |
| `created_at`  | datetime |  not null |
| `updated_at`  | datetime |  not null |
+ `uploader_id` references `users`  
+ `board_id`  references `boards`
+ `belongs_to user`
+ `belongs_to board`

## `boards`
| column name| data type  | details   |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `name`  | string| not null |
| `description` |  text |   |
| `owner_id` |  integer|  not null, indexed, foreign key |
| `created_at`  | datetime |  not null |
| `updated_at`  | datetime |  not null |
+ `owner_id` references `users`
+ `belongs_to user`
+ `has_many pins`

## `comments`
| column name| data type  | details   |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `commenter_id` |  integer |  not null, indexed, foreign key |
| `pin_id` |  integer |  not null, indexed, foreign key |
| `body` |  text | not null  |
| `created_at`  | datetime |  not null |
| `updated_at`  | datetime |  not null |
+ `commenter_id` references `users`
+ `pin_id` references `pins`
+ `belongs_to user`
+ `belongs_to pin`

## `follows`
| column name| data type  | details   |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `follower_id` |  integer |  not null, indexed, foreign key |
| `following_id` |  integer |  not null, indexed, foreign key |
| `created_at`  | datetime |  not null |
| `updated_at`  | datetime |  not null |
+ `follower_id` references `users` 
+ `following_id` references `users`
+ index on `[:follower_id, :following_id], unqiue:true`    
+ `belongs_to user`
