### `members`

| column            | data type     | details                   |
|:----------------- |:------------- |:------------------------- |
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `img_url`         | string        | not null                  |
| `location`        | string        | not null                  |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on `email`, `session_token`, unique: true
* a `member` (owner) has many `guinea_pig`s and `bookings`
* a `member` (sitter) has many `bookings`

### `guinea_pigs`
| column    | data type | details                        |
|:--------- |:--------- |:------------------------------ |
| `id`      | integer   | not null, primary key          |
| `name`    | string    | not null, indexed              |
| `age`     | string    | not null                       |
| `sex`     | string    | not null                       |
| `img_url` | string    | not null                       |
| `owner_id | integer   | not null, indexed, foreign key |
* a `guinea_pig` belongs to one `member` (owner)
* a `guinea_pig` has many `booking`s 

### `bookings`
| column       | data type | details                        |
|:------------ |:--------  |:------------------------------ |
| `id`         | integer   | not null, primary key          |
| `start_date` | datetime  | not null                       |
| `end_date`   | datetime  | not null                       |
| `sitter_id`  | integer   | not null, indexed, foreign key |
| `owner_id`   | integer   | not null, indexed, foreign key |
| `gpig_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* a booking belongs_to a sitter (`member`), owner (`member`), and a guinea pig (`guinea_pig`)