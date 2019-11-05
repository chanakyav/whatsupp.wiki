# Database Schema

## `users `

|  column name   |  data type  | details |
| -------------- | ----------- | ------- |
| `id`             |    integer  | not null, primary key |
| `first_name      |    string   | not null |
| `last_name       |    string   | not null |
| `phone_number`   |    string   | not null, indexed, unique |
| `password_digest`|    string   | not null |
| `session_token`  |    string   | not null, indexed, unique |
| `created_at`     |   datetime  | not null |
| `updated_at`     |   datetime  | not null |

* index on `phone_number, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## contacts

|  column name   |  data type  | details |
| -------------- | ----------- | ------- |
| `id`             |   integer   | not null, primary key |
| `user_id`        |   integer   | not null, indexed, foreign key |
| `contact_id`     |   integer   | not null, indexed, foreign key |
| `created_at`     |   datetime  | not null |
| `updated_at`     |   datetime  | not null |

* `user_id` references users
* `contact_id` references users
* index on `[:user_id, :contact_id], unique: true`

## rooms
|  column name   |  data type  | details |
| -------------- | ----------- | ------- |
| `id`             |   integer   | not null, primary key |
| `name`           |   string    | not null |
| `created_at`     |   datetime  | not null |
| `updated_at`     |   datetime  | not null |

## messages

|  column name   |  data type  | details |
| -------------- | ----------- | ------- |
| `id`             |   integer   | not null, primary key |
| `room_id`        |   integer   | not null, indexed, foreign key |
| `message`        |   text      | not null |
| `created_at`     |   datetime  | not null |
| `updated_at`     |   datetime  | not null |

* `room_id` references rooms
* index on `room_id`

## chats
|  column name   |  data type  | details |
| -------------- | ----------- | ------- |
| `id`             |   integer   | not null, primary key |
| `room_id`        |   integer   | not null, indexed, foreign key |
| `user_id`        |   integer   | not null, indexed, foreign key |
| `created_at`     |   datetime  | not null |
| `updated_at`     |   datetime  | not null |

* `room_id` references rooms
* `user_id` references users