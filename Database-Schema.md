# Database Schema

## Users

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| username       | string    | not null, unique      |
| email          | string    | not null, unique      |
| hashedPassword | string    | not null              |
| firstName      | string    | not null              |
| lastName       | string    | not null              |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |
