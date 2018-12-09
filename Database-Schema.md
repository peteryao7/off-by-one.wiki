# Database Schema

## users

| column name | data type | details
| ----------- | --------- | -------
| id | integer | not null, primary key
| username | string | not null, indexed, unique
| email | string | not null, indexed, unique
| password_digest | string | not null
| session_token | string | not null, indexed, unique
| created_at | datetime | not null
| updated_at | datetime | not null

* index on <code> username, unique: true </code>
* index on <code> session_token, unique: true </code>

## questions

| column name | data type | details
| ----------- | --------- | -------
| id | integer | not null, primary key
| title | string | not null
| body | text | not null
| author_id | integer | not null, foreign key
| created_at | datetime | not null
| updated_at | datetime | not null

* author_id references <code> users </code>

## answers

| column name | data type | details
| ----------- | --------- | -------
| id | integer | not null, primary key
| author_id | integer | not null, foreign key
| question_id | integer | not null, foreign key
| body | text | not null
| created_at | datetime | not null
| updated_at | datetime | not null

* joins table with <code> users, questions </code>
* author_id references <code> users </code>
* question_id references <code> questions </code>

## votes
| column name | data type | details
| ----------- | --------- | -------
| id | integer | not null, primary key
| value | integer | not null
| total_score | integer | not null
| answer_id | integer | not null, foreign key
| author_id | integer | not null, foreign key
| created_at | datetime | not null
| updated_at | datetime | not null

* joins table with <code> users, answers </code>
* value represents the vote given to the answer
* total_score represents the net score of upvotes and downvotes
* author_id references <code> users </code>
* answer_id references <code> answers </code>