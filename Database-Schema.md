# Database
## `users`

| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| name  | string(50)    | not null    |
| email    | string(100)     | not null, unique   |
| hashedPassword | string.binary | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `questions`
| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| content | text | not null |
| userId | int | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `userId `references `users` table

## `answers`
| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| content | text | not null |
| userId | int | not null, foreign key |
| questionId | int | not null, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `userId` references `users` table
* `questionId` references `questions` table

## `questionVotes`

| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| userId | int | not null, foreign key |
| questionId | int | not null, foreign key|
| upvote | boolean | not null |

* `userId` references `users` table
* `questionId` references `questions` table

## `answerVotes`

| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| userId | int | not null, foreign key |
| answerId | int | not null, foreign key| 
| upvote | boolean | not null |

* `userId` references `users` table
* `answerId` references `answer` table

# Schema Image
![schema img](https://i.imgur.com/6OrvhFf.png)

