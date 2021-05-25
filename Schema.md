# Schema

## Users
| Column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null, indexed, unique |
| session_token   | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Animes
| column name | data type |          details          |
|:-----------:|:---------:|:-------------------------:|
| id          | integer   | not null, primary key     |
| title       | string    | not null, indexed, unique |
| description | string    | not null                  |
| genre       | string    | not null, indexed         |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## Episodes
| column name | data type |          details          |
|:-----------:|:---------:|:-------------------------:|
| id          | integer   | not null, primary key     |
| title       | string    | not null, indexed, unique |
| description | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## Queue
| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| anime_id    | integer   | not null, indexed, foreign key |
| episode_id  | integer   | not null, indexed, foreign key |
| favorited   | boolean   | not null, default false        |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |