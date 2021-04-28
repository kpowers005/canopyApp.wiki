# **Database Schema**

## `users`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| firstName      | string    | not null              |
| lastName       | string    | not null              |
| email          | string    | not null              |
| hashedPassword | string    | not null              |



## `treehouses`


| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| title       | string    | not null              |
| description | text      | not null              |
| rate        | integer   | not null              |
| image1      | string    | not null              |
| image2      | string    | not null              |
| image3      | string    | not null              |
| image4      | string    | not null              |
| image5      | string    | not null              |
| city        | string    | not null              |
| state       | string    | not null              |
| latitude    | decimal   | not null              |
| longitude   | decimal   | not null              |
| electricity | boolean   | not null              |
| wifi        | boolean   |                       |
| tv          | boolean   |                       |
| heating     | boolean   |                       |
| a/c         | boolean   |                       |
| plumbing    | boolean   |                       |
| kitchen     | boolean   |                       |

## `reservations`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| total       | integer   | not null              |
| checkIn     | string    | not null              |
| checkOut    | string    | not null              |
| userId      | integer   | not null              |
| treehouseId | integer   | not null              |
* userId references Users table
* treehouseId references Treehouses table


## `reviews`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| userId      | integer   | foreign key, not null |
| treehouseId | integer   | foreign key, not null |
| rating      | decimal   | not null              |
| body        | text      |                       |
* userId references Users table
* treehouseId references Treehouses table

