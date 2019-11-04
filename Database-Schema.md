# Database Schema

## `users `

|  column name   |  data type  | details |
| -------------- | ----------- | ------- |
| id             |    integer  | not null, primary key |
| phone_number   |    string   | not null, indexed, unique |
| email          |    string   | not null, indexed, unique |
| password_digest|    string   | not null |
| session_token  |    string   | not null, indexed, unique |
| created_at     |   datetime  | not null |
| updated_at     |   datetime  | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## contacts

|  column name   |  data type  | details |
| -------------- | ----------- | ------- |
| id             |   integer   | not null, primary key |
| user_id        |   integer   | not null, indexed, foreign key |
| contact_id     |   integer   | not null, indexed, foreign key |
| created_at     |   datetime  | not null |
| updated_at     |   datetime  | not null |

* `user_id` references users
* `contact_id` references users
* index on `[:user_id, :contact_id], unique: true`

## chats
|  column name   |  data type  | details |
| -------------- | ----------- | ------- |
| id             |   integer   | not null, primary key |
| sender_id      |   integer   | not null, indexed, foreign key |
| receiver_id    |   integer   | not null, indexed, foreign key |
| created_at     |   datetime  | not null |
| updated_at     |   datetime  | not null |

* `sender_id` references users
* `receiver_id` references users

## rooms
|  column name   |  data type  | details |
| -------------- | ----------- | ------- |
| id             |   integer   | not null, primary key |
| chat_id        |   integer   | not null, indexed, foreign key |
| created_at     |   datetime  | not null |
| updated_at     |   datetime  | not null |

* `chat_id` references chats
* index on `chat_id`

## room_messages

|  column name   |  data type  | details |
| -------------- | ----------- | ------- |
| id             |   integer   | not null, primary key |
| room_id        |   integer   | not null, indexed, foreign key |
| message        |   text      | not null |
| created_at     |   datetime  | not null |
| updated_at     |   datetime  | not null |

* `room_id` references rooms
* index on `room_id`