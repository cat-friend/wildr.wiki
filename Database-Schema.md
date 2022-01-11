# **Database Schema**
DB diagram link: [here]

## `users`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| username      | string(30)| not null, unique               |
| hashedPassword| string    | not null                       |
| email         | string    | not null, unique               |
| imageId       | integer   |                                |
| createdAt     | datetime  | not null                       |
| updatedAt     | datetime  | not null                       |

* imageId references `images` table


## `profiles`
| column name   | data type | details                        |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, primary key          |
| userId        | integer     | not null, unique               |
| imageId       | integer     | not null, random default       |
| description   | string(350) | not null, standard default     |
| createdAt     | datetime    | not null                       |
| updatedAt     | datetime    | not null                       |

* userId references `users` table
* imageId references `images` table


## `images`
| column name | data type | details               |
|-------------|-------------|-----------------------|
| id          | integer     | not null, primary key |
| title       | string(100) | not null, primary key |
| url         | string      | not null              |
| description | string(350) |                       |
| userId      | integer     | not null              |
| albumId     | integer     | unique                |
| createdAt   | datetime    | not null              |
| updatedAt   | datetime    | not null              |

* userId references `users` table
* albumId references `albums` table


## `tags`
| column name   | data type   | details                        |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, primary key          |
| name          | string(100) | not null, unique               |
| createdAt     | datetime    | not null                       |
| updatedAt     | datetime    | not null                       |


## `imagestags`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| imageId       | integer   | not null                       |
| tagId         | integer   | not null                       |
| createdAt     | datetime  | not null                       |
| updatedAt     | datetime  | not null                       |

* imageId references `images` table
* tagId references `tags` table

## `albums`
| column name   | data type   | details                        |
|---------------|-------------|--------------------------------|
| id            | integer     | not null, primary key          |
| title         | string(100) | not null                       |
| userId        | integer     | not null                       |
| createdAt     | datetime    | not null                       |
| updatedAt     | datetime    | not null                       |

* userId references `users` table

[here]: https://dbdiagram.io/d/61dc4803f8370f0a2eed67a6
