## `users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
+ `has_many :watches`
+ `has_many :reviews`


## instruments

| Column Name   | Data Type   | Details                              |
|---------------|-------------|--------------------------------------|
| `id`          | integer     | not null, primary key                |
| `item_name`   | string      | not null, indexed                    |
| `condition`   | string      | not null, inclusion in options array |
| `price`       | integer     | not null                             |
| `description` | text        | not null                             |
| `brand`       | string      | not null                             |
| `model`       | string      |                                      |
| `seller_id`   | integer     | not null, indexed, foreign key       |
| `category`    | string      | not null                             |
| `list_time`   | datetime    | not null                             |

+ index on `item_name`
+ `belongs_to :seller`
+ `has_many: watchers`