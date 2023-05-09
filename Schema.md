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

+ index on `username`, unique: true
+ index on `email`, unique: true
+ index on `session_token`, unique: true
+ has_many likes
+ has_many saves

---

## `listings`


| column Name        |  data type |         details        |
|--------------------|:----------:|:----------------------:|
| `id`               |   bigint   |  not null, primary key |
| `agent_id`         |   bigint   |        not null        |
| `status`           |   string   |        not null        |
| `street_address`   |   string   | not null, unique: true |
| `city`             |   string   |        not null        |
| `state`            |   string   |        not null        |
| `zip`              |   integer  |        not null        |
| `property_type`    |   string   |        not null        |
| `list_price`       |   integer  |        not null        |
| `beds`             |   integer  |        not null        |
| `baths`            |   integer  |        not null        |
| `sqft`             |   integer  |        not null        |
| `lot`              |   integer  |        not null        |
| `listing_date`     |  datetime  |        not null        |
| `description`      | text(2000) |                        |
| `img_url`          |   string   |        not null        |
| `garage`           |   integer  |        not null        |
| `year_built`       |   integer  |        not null        |
| `lat`              |    float   |        not null        |
| `lng`              |    float   |        not null        |
| `time_on_greenfin` |   integer  |        not null        |
| `est_mo_payment`   |   integer  |        not null        |
| `greenfin_estimate`|   integer  |        not null        |
| `price_per_sqft`   |   integer  |        not null        |

+ foreign key on `listing_agent_id` reference to `users` table primary key
+ index on `stress_address`, unique: true
+ index on city
+ index on state
+ has_many favorites

---

## tours

| column name   | data type |         details        |
|---------------|:---------:|:----------------------:|
| `id`          |   bigint  | not null, primary key  |
| `agent_id`    |   bigint  | not null, foreign key  |
| `author_id`   |   bigint  | not null, foreign key  |
| `listing_id`  |   bigint  | not null, foreign key  |
| `tour_time`   |  datetime |        not null        |
| `message`     |    text   |                        |
| `cancelled`   |  boolean  |        not null        |

+ foreign key on `agent_id`  point to `users` table primary key, unique: true, indexed
+ foreign key on `author_id` point to `users` table primary key, unique: true, indexed
+ foreign key on `listing_id` point to `listings` table primary key, unique: true, indexed

---

## agents

| column name | data type |         details        |
|-------------|:---------:|:----------------------:|
| `id`        |  integer  | not null, primary key  |
| `agent_id`  |   bigint  |      not null          |

+ foreign key on `agent_id`, point to `users` table primary key, unique: true, null: false, indexed

---

## likes

| column name  | data type |        details        |
|--------------|:---------:|:---------------------:|
| `id`         |   bigint  | not null, primary key |
| `user_id`    |   bigint  |        not null       |
| `listing_id` |   bigint  |        not null       |

+ foreign key on `user_id` reference to users table primary key
+ foreign key on `listing_id` reference to listings table primary key




