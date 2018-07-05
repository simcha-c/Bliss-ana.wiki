# Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| role            | string    |                           |
| department      | string    |                           |
| about_me        | text      |                           |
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
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `projects`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary_key |
| name        | string    | not null, default?    |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `team_projects`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| team_id     | integer   | not null, foreign_key, indexed |
| project_id  | integer   | not null, foreign_key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `columns`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| name        | string    | not null/default?              |

## `project_columns`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| column_id   | integer   | not null, foreign_key, indexed |
| project_id  | integer   | not null, foreign_key, indexed |
- each record is unique

## `tasks`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary_key          |
| name           | string    | not null                       |
| description    | text      |                                |
| due_date       | date      |                                |
| assignee_id    | integer   | foreign_key, indexed           |
| creator_id     | integer   | not null, foreign_key, indexed |
| completed      | boolean   | not null, default: false       |
| completed_by_id| integer   |                                |
| attachment     | string    | not null                       |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |

## `column_tasks`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| task_id     | integer   | foreign_key, indexed           |
| column_id   | integer   | not null, foreign_key, indexed |
- each record is unique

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