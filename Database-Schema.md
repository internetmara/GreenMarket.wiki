## `users`
| **column name**     | **data type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `address`           | string    | not null |
| `products`           | array    | |
| `services`           | array    | |
| `reviews`           | array    | |
| `passwordDigest` | string    | not null                  |
| `createdAt`     | datetime  | not null                  |
| `updatedAt`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* has many `orders`

## `orders`
| **column name** | **data type** | **details**                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `userId`     | integer   | not null, unique, foreign key |
| `itemId`     | integer   | not null, unique, foreign key |
| `purchaseNum`     | string   | not null, unique|
| `quantity`     | integer   | not null |
| `createdAt`  | datetime  | not null                  |
| `updatedAt`  | datetime  | not null                  |

* `userId` references `users`
* `itemId` references `products`
* belongs to `user`

## `products`
| **column name** | **data type** | **details**               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed             |
| `price`       | float   | not null              |
| `category`    | string    | not null              |
| `size`    | string    | not null              |
| `createdAt`  | datetime  | not null              |
| `updatedAt`  | datetime  | not null              |

* index on `name`
* index on `brand`