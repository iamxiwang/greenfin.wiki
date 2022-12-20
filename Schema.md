## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on username, unique: true
+ index on email, unique: true
+ index on session_token, unique: true
+ has_many likes
+ has_many saves

## `Listings`


| column name      | data type | details               |
|:----------------:|:---------:|:---------------------:|
| `id`             | integer   | not null, primary key |
| `uploader id`    | integer   | not null, foreign key |
| `street address` | string    | not null              |
| `city`           | string    | not null              |
| `state`          | string    | not null              |
| `postal code`    | integer   | not null              |
| `description`    | string    | not null              |
| `status`         | string    | not null              |
| `price`          | integer   | not null              |
| `type`           | string    | not null              |
| `sq ft`          | integer   | not null              |
| `lot size`       | integer   |                       |
| `year built`     | integer   |                       |
| `created_at`     | datetime  |                       |
| `updated_at`     | datetime  |                       |



## Searches


| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `user id`        | integer   | not null, foreign key |
| `street address` | string    |                       |
| `city`           | string    |                       |
| `state`          | string    |                       |
| `postal code`    | integer   |                       |
| `status`         | string    |                       |
| `price`          | integer   |                       |
| `type`           | string    |                       |
| `sq ft`          | integer   |                       |
| `lot size`       | integer   |                       |
| `year built`     | integer   |                       |
| `created at`     | datetime  |                       |
| `updated at`     | datetime  |                       |

