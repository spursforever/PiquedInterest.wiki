![PiquedInterest](https://user-images.githubusercontent.com/94093737/177605484-e9618ad9-a80f-4147-8d1e-075057f7ebe3.png)



## `users`
| column name | column type | constraints|
|-------------|-------------|------------|
| id | integer | not null, primary key |
| first_name | varchar | not null |
| last_name | varchar | not null |
| email | varchar | not null, unique |
| password | varchar | not null, unique |
| profile_pic | varchar | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |


## `pins`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| title| string | not null |
| description | text | not null |
| img_url | varchar(2000) | not null |
| link | varchar(2000)| |
| user_id | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table


## `comments`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| content | varchar(2000) | not null |
| user_id | integer | not null |
| pin_id | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table
* `pin_id` references `pins` table

# Later Feature
## `boards`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| name | varchar | not null |
| user_id | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table

## `pin_boards`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| pin_id | integer | not null |
| board_id | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `pin_id` references `pins` table
* `board_id` references `boards` table

# Bonus Feature
## `follows`
| column name | column type | constraints |
|-------------|-------------|-------------|
| id | integer | not null, primary key |
| follow_id | integer | not null |
| beingfollowed_ID | integer | not null |
* `follow_id` references `users` table
* `beingfollowed_id` references `users` table


