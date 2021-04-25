# Database Schema
<img width="270" alt="Screen Shot 2021-04-25 at 3 00 19 PM" src="https://user-images.githubusercontent.com/71046664/116007794-18597680-a5d7-11eb-9c7a-874549224470.png">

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


