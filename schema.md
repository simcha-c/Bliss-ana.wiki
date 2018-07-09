# Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| img_url         | string    | default image?            |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `teams`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null/default?     |
| lead_id     | integer   | not null, foreign_key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `team_memberships`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| user_id     | integer   | not null, foreign_key, indexed |
| team_id     | integer   | not null, foreign_key, indexed |
| role        | string    |                                |
| department  | string    |                                |
| about_me    | text      |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `projects`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary_key |
| name        | string    | not null, default?    |
| team_id     | integer   | not null, foreign_key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `columns`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| name        | string    | not null/default?              |
| project_id  | integer   | not null, foreign_key          |

## `tasks`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary_key          |
| name           | string    | not null                       |
| column_id      | integer   | not null, foreign_key          |
| description    | text      |                                |
| due_date       | date      |                                |
| assignee_id    | integer   | foreign_key, indexed           |
| creator_id     | integer   | not null, foreign_key, indexed |
| completed_date | datetime  |                                | if have date, task is complete.
| completer_id   | integer   |                                | if have completer, task is complete.
| image_url      | string    | not null                       |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |

## `tags`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary_key |
| name        | string    | not null              |
| color       | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `task_tags`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| tag_id      | integer   | not null, foreign_key, indexed |
| task_id     | integer   | not null, foreign_key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- each record is unique