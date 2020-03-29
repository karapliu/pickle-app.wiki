### `users`

| column            | data type     | details                   |
|:----------------- |:------------- |:------------------------- |
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `email`, `session_token`, unique: true

### `guinea_pig`
| column | data type | details |
|:------ |:--------- |:------- |
| `id`   | integer | not null, primary key|

### `bookings`
| column       | data type | details               |
|:------------ |:--------  |:--------------------- |
|`id`          | integer   | not null, primary key |
| `sitter_id`  | integer   | not null              |
| `owner_id`   | integer   | not null              |
| `start_date` | datetime  | not null              |
| `end_date`   | datetime  | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |