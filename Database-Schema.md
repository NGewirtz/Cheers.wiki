
# users

| Column Name  | Data Type | Details |
| ------------- | ------------- |--------- |
| id  | integer  | not null, primary key |
| username  | string  | not null |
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
| abv  | integer  |  |
| ibu  | integer  |  |
| type | string | not null |
| description | text | not null |
| beer_url  | string  | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* brewery_id references breweries





