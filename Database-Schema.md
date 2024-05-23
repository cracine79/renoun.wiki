## `users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`            | bigint   | not null, primary key     |
| `email`      | string    | not null, indexed, unique |
| `first_name`| string| |
| `last_name`| string| |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `star_rating`    | float   | | 
| `created_at`      | datetime  | not null                    |
| `updated_at`      | datetime  | not null                    |


+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many :watches`
+ `has_many :reviews`
+ `has_many :instruments_for_sale class_name: "Instrument"`
+ `has_one :cart`


## `instruments`

| Column Name   | Data Type   | Details                              |
|---------------|-------------|--------------------------------------|
| `id`          | bigint      | not null, primary key                |
| `item_name`   | string      | not null, indexed                    |
| `condition`   | string      | not null, inclusion in options array |
| `price`       | float     | not null                             |
| `description` | text        | not null                             |
| `brand`       | string      | not null                             |
| `model`       | string      |                                      |
| `seller_id`   | integer     | not null, indexed, foreign key       |
| `category`    | string      | not null                             |
| `created_at`      | datetime  | not null                             |
| `updated_at`      | datetime  | not null                             |


+ index on `item_name`
+ `belongs_to :seller, class_name: "User"`
+ `belongs_to :cart`
+ `has_many :watchers, class_name: "User"`


## `cart`
| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| `id`            | bigint    | not null, primary key          |
| `buyer_id`      | bigint    | not null, indexed, foreign key |
| `instruments`.  | array     | not null |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

+ `belongs_to :buyer, class+name: "User"`
+ `has_many :instruments` 

## `watches`

| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| `id`            | bigint    | not null, primary key          |
| `watcher_id`    | integer   | not null, indexed, foreign key |
| `instrument_id` | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `watcher_id` references `users`
+ index on `watcher_id`
+ `belongs_to :watcher, class_name: "User"`
+ `belongs_to :instrument`


## `seller_reviews`

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `body`        | text      | not null                       |
| `reviewer_id` | integer   | not null, indexed, foreign key |
| `seller_id`   | integer   | not null, indexed, foreign key |
| `stars` | integer | not null |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

+ `reviewer_id` references `users`
+  index on `reviewer_id`
+ `seller_id` references `users`
+ index on `seller_id`
+ `belongs_to :reviewer, class_name :User`
+ `belongs_to :seller, class_name :User`



## `instrument_reviews`

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `body`        | text      | not null                       |
| `reviewer_id` | integer   | not null, indexed, foreign key |
| `instrument_id`   | integer   | not null, indexed, foreign key |
| `stars` | integer | not null |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

+ `reviewer_id` references `users`
+  index on `reviewer_id`
+ `instrument_id` references `instruments`
+ index on `instrument_id`
+ `belongs_to :reviewer, class_name :User`
+ `belongs_to :instrument`

