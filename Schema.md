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

---

## `Listings`


|     Column Name    |  Data Type  |          Details         |
|:------------------:|:-----------:|:------------------------:|
| `id`               | integer     | not null                 |
| `listing_agent_id` | bigint      | not null, ref: users.id  |
| `status`           | string      | not null                 |
| `street_address`   | string      | not null, unique: true   |
| `city`             | string      | not null                 |
| `state_id`         | integer     | not null, ref: states.id |
| `zip`              | integer     | not null                 |
| `type`             | string      | not null                 |
| `price`            | integer     | not null                 |
| `bed`              | integer     | not null                 |
| `bath`             | float       | not null                 |
| `sqft`             | integer     | not null                 |
| `lot`              | integer     | not null                 |
| `listing_date`     | datetime    | not null                 |
| `description`      | text(2000)  |                          |
| `face_img_url`     | string      | not null                 |
| `garage`           | integer     | not null                 |
| `built_year`       | integer     | not null                 |

+ t.references on listing_agent_id 
+ index on stress_address, unique: true
+ index on city
+ index on state
+ has_many favorits


---

## Searches


| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `user id`        | bigint    | not null, foreign key |
| `street address` | string    |                       |
| `city`           | string    |                       |
| `state`          | string    |                       |
| `post code`      | integer   |                       |
| `status`         | string    |                       |
| `price`          | integer   |                       |
| `type`           | string    |                       |
| `sqft`           | integer   |                       |
| `lot size`       | integer   |                       |
| `year built`     | integer   |                       |
| `created at`     | datetime  |                       |
| `updated at`     | datetime  |                       |

+ index on street address, unique: true
+ index on city
+ index on state
+ index on post_code

---

## Listings Imgaes

| Column Name | Data Type |         Details         |
|:-----------:|:---------:|:-----------------------:|
| `id`        | integer   | not null                |
| `listing_id`| bigint    | not null, ref: feeds.id |
| `img_url`   | text      | not null                |

+ t.references listing_id, unique: true, null: false

---

## Appointments

|  Column Name  | Data Type |         Details        |
|:-------------:|:---------:|:----------------------:|
| `id`          | integer   | pk, not null           |
| `agent_id`    | bigint    | not null, ref: user.id |
| `user_id`     | bigint    | not null, ref: user.id |
| `listing_id`  | bigint    | not null, ref: feed.id |
| `appointment` | datetime  | not null               |
| `message`     | text      |                        |
| `canceled`    | boolean   | not null               |

---

## Agent

| Column Name | Data Type |         Details        |
|:-----------:|:---------:|:----------------------:|
| `id`        | integer   | pk, not null           |
| `agent_id`  | bigint    | not null, ref: user.id |

+ t.reference agent_id, unique: true, null: false






