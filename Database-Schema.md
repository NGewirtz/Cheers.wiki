
# users

| Column Name  | Data Type | Details |
| ------------- | ------------- |--------- |
| id  | integer  | not null, primary key |
| username  | string  | not null, unique |
| password_digest | string  | not null |
| session_token  | string  | not null |
| img_url  | string  | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |


# beers

| Column Name  | Data Type | Details |
| ------------- | ------------- |--------- |
| id  | integer  | not null, primary key |
| brewery_id  | integer  | not null, indexed, foreign key |
| name  | string  | not null |
| abv  | integer  |  |
| ibu  | integer  |  |
| type | string | not null |
| description | text | not null |
| img_url  | string  | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* brewery_id references breweries
* index on [:brewery_id, :name], unique: true

# breweries

| Column Name  | Data Type | Details |
| ------------- | ------------- |--------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, unique |
| location  | string  | not null |
| img_url  | string  | not null |
| description | text | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

# checkins

| Column Name  | Data Type | Details |
| ------------- | ------------- |--------- |
| id  | integer  | not null, primary key |
| beer_id  | integer  | not null, indexed, foreign key |
| user_id  | integer  | not null, indexed, foreign key |
| body | text | not null |
| rating | integer | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* user_id references users
* beer_id references beers

# comments

| Column Name  | Data Type | Details |
| ------------- | ------------- |--------- |
| id  | integer  | not null, primary key |
| checkin_id  | integer  | not null, indexed, foreign key |
| user_id  | integer  | not null, indexed, foreign key |
| body | text | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* user_id references users
* checkin_id references checkins

# wishlist_items

| Column Name  | Data Type | Details |
| ------------- | ------------- |--------- |
| id  | integer  | not null, primary key |
| beer_id  | integer  | not null, indexed, foreign key |
| user_id  | integer  | not null, indexed, foreign key |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* user_id references users
* beer_id references beers

# cheers

| Column Name  | Data Type | Details |
| ------------- | ------------- |--------- |
| id  | integer  | not null, primary key |
| checkin_id  | integer  | not null, indexed, foreign key |
| user_id  | integer  | not null, indexed, foreign key |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* user_id references users
* checkin_id references checkins




