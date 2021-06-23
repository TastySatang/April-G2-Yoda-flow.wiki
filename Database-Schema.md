# Database
## `users`

| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| name  | string    | not null    |
| email    | string     | not null, unique   |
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
| questionId | int | foreign key|
| upvote | boolean | not null |

* `userId` references `users` table
* `questionId` references `questions` table

## `answerVotes`

| column name | data type | details |
| ------------- | ------------- |------------- |
| id         |     integer      |    not null, primary key    |
| userId | int | not null, foreign key |
| answersId | int | foreign key| 
| upvote | boolean | not null |

* `userId` references `users` table
* `answersId` references `answer` table

# Schema Image
![schema img](https://i.imgur.com/DEPcNC5.png)

