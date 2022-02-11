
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


## Listings

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| userId         | integer   | foreign key, not null |
| name           | string    | not null              |
| city           | string    |  not null             |
| state            | string    |  not null             |
| zipcode            | string    |  not null             |
| description    | string    | not null              |
| pricePerNight  | integer  | not null              |
| url          | string   |  not null             |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* `userId` references `Users` table


## Bookings

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | primary key, not null |
| userId          | integer   | foreign key, not null |
| listId          | integer   | foreign key, not null |
| name            | string    | not null              |
| city            | string    |  not null             |
| state           | string    |  not null             |
| zipcode         | string    |  not null             |
| pricePerNight   | integer   | not null              |
| url             | string    |  not null             |
| start_date      | datetime  |  not null             |
| end_date        | datetime  | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* `userId` references `Users` table
* `listId` references `Listings` table