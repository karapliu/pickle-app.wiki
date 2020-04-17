### `members`
| column            | data type     | details                   |
|:----------------- |:------------- |:------------------------- |
| `id`              | integer       | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `email`           | string        | not null, indexed, unique |
| `zipcode`         | integer       | not null                  |
| `headline`        | string        |                           |
| `about_me`        | text          |                           |
| `hosting_max`     | integer       |                           |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `email`, `session_token`, unique: true
* a `member` (owner) has many `guinea_pig`s and `bookings`
* a `member` (sitter) has many `bookings`
* a `member` (sitter) has many `service`s

### `services` 
| column       | data type | details                        |
|:------------ |:--------- |:------------------------------ |
| `id`         | integer   | not null, primary key          |
| `type`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* a `service` has many `member`s

### `members_services`
| column       | data type | details                        |
|:------------ |:--------- |:------------------------------ |
| `id`         | integer   | not null, primary key          |
| `price`      | integer   | not null                       |
| `member_id`  | integer   | not null, indexed, foreign_key |
| `service_id` | integer   | not null, indexed, foreign_key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `member_id`, `service_id`
* a `members_service` belongs to one `member`
* a `members_service` belongs to one `service`

### `guinea_pigs`
| column       | data type | details                        |
|:------------ |:--------- |:------------------------------ |
| `id`         | integer   | not null, primary key          |
| `name`       | string    | not null, indexed              |
| `age`        | string    | not null                       |
| `sex`        | string    | not null                       |
| `owner_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `name`, `owner_id`
* a `guinea_pig` belongs to one `member` (owner)

### `bookings`
| column               | data type | details                        |
|:-------------------- |:--------  |:------------------------------ |
| `id`                 | integer   | not null, primary key          |
| `start_date`         | datetime  | not null                       |
| `end_date`           | datetime  | not null                       |
| `message`            | text      |                                |
| `sitter_id`          | integer   | not null, indexed, foreign key |
| `owner_id`           | integer   | not null, indexed, foreign key |
| `members_service_id` | integer.  | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
* index on `sitter_id`, `owner_id`, `members_service_id`
* a booking belongs_to a sitter (`member`) and an owner (`member`)