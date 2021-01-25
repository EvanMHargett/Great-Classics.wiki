Database Schema
===============

[](#users)`Users`
-----------------

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `hashedPassword` | string | not null |
| `createdAt` | datetime | not null |
| `updatedAt` | datetime | not null |

*   unique index on `username`
*   unique index on `email`
*   Sequelize `hasMany` `Bookshelves` association
*   Sequelize `hasMany` `Ratings` association


[](#Books)`Books`
-------------------

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `author` | string | not null |
| `description` | text | not null |
| `createdAt` | datetime | not null |
| `updatedAt` | datetime | not null |

*   Sequelize `hasMany` `Ratings` association
*   Sequelize `belongsToMany` `Bookshelves` through `BookshelveBooks`


[](#Bookshelves)`Bookshelves`
-----------------

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `userId` | integer | not null, indexed, foreign key |
| `name` | string | not null |
| `createdAt` | datetime | not null |
| `updatedAt` | datetime | not null |

*   Sequelize `belongsTo` `Users` association
*   Sequelize `belongsToMany` `Books` through `BookshelveBooks`


[](#BookshelfBooks)`BookshelfBooks (Join Table)`
-------------------

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `bookshelfId` | integer | not null, foreign key |
| `bookId` | integer | not null , foreign key  |
| `readStatus` | string | not null, default 'unread' |
| `createdAt` | datetime | not null |
| `updatedAt` | datetime | not null |

*   `bookshelfId` references `Bookshelves` table
*   `bookId` references `Books` table


[](#Reviews)`Reviews`
-------------------

| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `bookId` | integer | not null, foreign key |
| `userId` | integer | not null , foreign key  |
| `score` | integer | not null, min 1, max 10 |
| `content` | text |  |
| `createdAt` | datetime | not null |
| `updatedAt` | datetime | not null |

*   `content` is an optional written review
*   `userId` references `Users` table
*   `bookId` references `Books` table
*   Sequelize `belongsTo` `Users` association
*   Sequelize `belongsTo` `Books` association