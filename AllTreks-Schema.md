## **`Users`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | date      | not null                  |
| `updated_at`      | date      | not null                  |
* index on `name, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## **`Hikes`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `description`     | string    |                           |
| `length`          | integer   | not null                  |
| `difficulty`      | string    | not null                  |
| `elevation_gain`  | integer   | not null                  |
| `route_type`      | string    | not null                  |
| `national_park_id`| integer   | indexed, foreign key      |
| `created_at`      | date      | not null                  |
| `updated_at`      | date      | not null                  |
* index on `name`
* index on `national_park_id, unique: true`
* `national_park_id` refers to `National Parks` table


## **`National Parks`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `size`            | integer   | not null                  |
| `description`     | string    |                           |
| `state`           | string    | not null                  |
| `country`         | string    | not null                  |
| `lat`             | float     | not null                  |
| `long`            | float     | not null                  |
| `created_at`      | date      | not null                  |
| `updated_at`      | date      | not null                  |


## **`Reviews`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `description`     | string    | not null                  |
| `rating`          | integer   | not null                  |
| `hikes_id`        | integer   | not null, indexed, foreign key|                  
| `users_id`        | integer   | not null, indexed, foreign Key|
| `created_at`      | date      | not null                  |
| `updated_at`      | date      | not null                  |
* index on `hikes_id`
* index on `national_parks_id`
* `hikes_id` refers to `Hikes` table
* `national_parks_id` refers to `National Parks` table


## **`Locations`**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `lat`           | float     | not null                  |
| `long`          | float     | not null                  |
| `hikes_id`      | integer   | not null, indexed, foreign key |
* index on `hikes_id`
* `hikes_id` refers to the `Hikes` table



## **`Photos`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `caption`         | string    |                           |
| `users_id`        | integer   | not null, indexed, foreign key|
| `hikes_id`        | integer   | not null, indexed, foreign key|
| `created_at`      | date      | not null                  |
| `updated_at`      | date      | not null                  |
* index on `users_id`
* index on `hikes_id`
* `users_id` refers to `Users` table
* `hikes_id` refers to `Hikes` table


## **`Tags`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `tag`             | string    | not null                  |
| `created_at`      | date      | not null                  |
| `updated_at`      | date      | not null                  |
