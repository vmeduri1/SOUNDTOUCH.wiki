# Database Schema
<img width="296" alt="Screen Shot 2021-04-26 at 2 58 41 PM" src="https://user-images.githubusercontent.com/71046664/116142860-07286c80-a6a0-11eb-9d64-92746e22abde.png">

## `users`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | int       | not null, primary key     |
| user_name     | string    | not null, unique          |
| hashedPassword| string    | not null                  |
| session_token | string    | not null, indexed, unique |
| created_at    | timestamp | not null                  |
| updated_at    | timestamp | not null                  |

## `songs`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | int       | not null, primary key          |
| name        | string    | not null                       |
| artist      | string    | not null                       |
| image_url   | string    |                                |
| audio_url   | string    | not null                       |
| created_at  | timestamp | not null                       |
| updated_at  | timestamp | not null                       |
* `upload_id` references `users` table
