# Database Schema
<img width="269" alt="Screen Shot 2021-04-25 at 5 47 08 PM" src="https://user-images.githubusercontent.com/71046664/116012166-907f6680-a5ee-11eb-824f-1e31407e54f1.png">

## `users`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | int       | not null, primary key     |
| user_name     | string    | not null, unique          |
| password      | string    | not null                  |
| session_token | string    | not null, indexed, unique |
| created_at    | timestamp | not null                  |
| updated_at    | timestamp | not null                  |

## `songs`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | int       | not null, primary key          |
| name        | string    | not null                       |
| artist      | string    | not null                       |
| upload_id   | int       | not null, indexed, foreign key |
| image_url   | string    |                                |
| audio_url   | string    | not null                       |
| created_at  | timestamp | not null                       |
| updated_at  | timestamp | not null                       |
* `upload_id` references `users` table
