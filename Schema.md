# Schema

## `users`
| `column_name`   |`data_type`| `details`               |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null, indexed, unique |
| session_token   | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* index on username, email, password_digest unique: true 
* index on session_token, unique: true 

## `shows`
| `column_name`| `data_type` |          `details`          |
|:-----------:|:---------:|:-------------------------:|
| id          | integer   | not null, primary key     |
| title       | string    | not null, indexed, unique |
| description | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on title, unique: true 
* is connected to episodes through video_id

 

## `episodes`
| `column name` | `data_type` |          `details`              |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| title       | string    | not null, indexed, unique      |
| description | string    | not null                       |
| `video_id`  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on title, unique: true 
* index on video_id 
* video_id references shows and is connected to them


## `queue`
| `column_name` | `data_type` |             `details`      |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| `user_id`   | integer   | not null, indexed, foreign key |
| `show_id`   | integer   | not null, indexed, foreign key |
| `episode_id`| integer   | indexed, foreign key           |
| queued      | boolean   | not null, default false        |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* user_id references Users
* show_id references Shows
* episode_id references Episodes, but does not include 'not null' because shows can be in the queue and not have queued episodes
* queued is a boolean referencing if the user added the show or episode to their queue
* index on [:user_id, :episode_id, show_id]

## `comments`
| `column_name` | `data_type` | `details`                   |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| `author_id` | integer   | not null, indexed, foreign key |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* author_id references users
* author id is indexed
