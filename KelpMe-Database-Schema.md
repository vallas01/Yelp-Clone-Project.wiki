# Database Schema

![yelp_proj](https://user-images.githubusercontent.com/95183136/180042739-9a829564-362c-4eea-a08b-c433e663ff89.PNG)

## `users`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| username | string | not null, unique |
| email | string | not null, unique |
| password | string | not null |
| avatar | text | nullable |
| address | string | not null |
| city | string | not null |
| state | string | not null |
| zip | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## `restaurants`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| user_id | integer | not null, foreign key|
| name | string | not null, unique |
| address | string | not null, unique |
| city | string | not null |
| state | string | not null |
| zip | integer | not null |
| description | text | not null |
| price | integer | not null |
| lat | integer | not null |
| lng | integer | not null |
| logo | text | nullable |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table

## `reviews`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| user_id | integer | not null, foreign key|
| restaurant_id | integer | not null, foreign key|
| text | text | not null |
| rating | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table
* `restaurant_id` references `restaurants` table

## `images`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| user_id | integer | not null, foreign key|
| restaurant_id | integer | nullable, foreign key|
| review_id | integer | nullable, foreign key|
| title | string | not null |
| img_url | text | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `user_id` references `users` table
* `restaurant_id` references `restaurants` table
* `review_id` references `reviews` table



