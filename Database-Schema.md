
## `users`

|column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| avatar_url | string | optional |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on `username, unique: true`
* index on `session_token, unique: true`
* user may choose to submit an optional photo for avatar


## `articles`

|column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null |
| description | string | not null |
| body | text | not null |
| latitude | float | not null |
| longitude | float | not null |
| author_id | integer | not null, foreign key, indexed |
| city_id | integer | not null, foreign key, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `author_id` points to `users` table
* index on `author_id`
* index on `city_id`


## `cities`

|column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| country_id | integer | not null, foreign key, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `country_id` points to `countries` table
* index on `country_id`


## `countries`

|column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## `images`

|column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| article_id | integer | not null, foreign key, indexed |
| image_url | string | not null |
| primary_image | boolean | not null, indexed with article_id|
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on `article_id`
* `article_id` points to `articles` table
* index on `[:article_id, :primary_image]`

## `article_edits`

|column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| article_id | integer | not null, foreign key, indexed |
| user_id | integer | not null, foreign key, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on `[:article_id, :user_id]`
* index on `user_id`
* `article_id` points to `articles` table
* `user_id` points to `users` table
