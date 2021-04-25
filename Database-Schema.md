# Database Schema
<img width="312" alt="Screen Shot 2021-04-25 at 5 30 55 PM" src="https://user-images.githubusercontent.com/71046664/116011761-4eedbc00-a5ec-11eb-8c00-61aa3783afcd.png">

##`users`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | int       | not null, primary key     |
| user_name     | string    | not null, indexed, unique |
| email         | string    | not null                  |
| password      | string    | not null                  |
| session_token | string    | not null, indexed, unique |
| created_at    | timestamp | not null                  |
| updated_at    | timestamp | not null                  |

##`songs`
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

