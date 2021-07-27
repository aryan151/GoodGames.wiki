# Database Schema

## Users
 | Column Name | Data type | Details          |
|-------------|-----------|------------------|
| id          | integer   | not null, pk     |
| name        | string    | not null         |
| email       | string    | not null, unique |
| hashedPassword    | string    | not null         |
| created_at  | datetime  | not null         |
| updated_at  | datetime  | not null         |

## Games 
 | Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| name        | string    | not null     |
| description | text      | not null     |
| imageURL    | string    | not null     |
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |

## UsersShelves
 | Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| name        | string    | not null     |
| userId      | integer   | not null, fk    |
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |
 * `userId` references `users` table

## GamesToShelves
  | Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| gameId      | integer    | not null, fk|
| userShelfId | integer   | not null, fk |
| created_at  | datetime  | not null     |
| updated_at  | datetime  | not null     |
 * `userShelfId` references `UsersShelves` table
 * `gameId` references `games` table
## Reviews
   | Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| userId      | integer    | not null, fk|
| gameId      | integer   | not null, fk |
| rating      | integer   | not null     |
  * `userId` references `users` table
  * `gameId` references `games` table
## Visualization
 ![Schema Visualization](https://github.com/aryan151/GoodGames/blob/main/planning/visualization/database-schema.png)