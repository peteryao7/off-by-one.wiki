# Database Schema

## users

| column name | data type | details
| ----------- | --------- | -------
| <code>id | integer | not null, primary key
| <code>username | string | not null, indexed, unique
| <code>email | string | not null, indexed, unique
| <code>password_digest | string | not null
| <code>session_token | string | not null, indexed, unique
| <code>created_at | datetime | not null
| <code>updated_at | datetime | not null

* index on <code> username, unique: true </code>
* index on <code> session_token, unique: true </code>

## questions

| column name | data type | details
| ----------- | --------- | -------
| <code>id | integer | not null, primary key
| <code>title | string | not null
| <code>body | text | not null
| <code>author_id | integer | not null, foreign key
| <code>created_at | datetime | not null
| <code>updated_at | datetime | not null

* author_id references <code> users </code>

## answers

| column name | data type | details
| ----------- | --------- | -------
| <code>id | integer | not null, primary key
| <code>author_id | integer | not null, foreign key
| <code>question_id | integer | not null, foreign key
| <code>body | text | not null
| <code>created_at | datetime | not null
| <code>updated_at | datetime | not null

* joins table with <code> users, questions </code>
* author_id references <code> users </code>
* question_id references <code> questions </code>

## votes
| column name | data type | details
| ----------- | --------- | -------
| <code>id | integer | not null, primary key
| <code>value | integer | not null
| <code>author_id | integer | not null, foreign key
| <code>q&a_id | integer | not null, foreign key
| <code>is_question? | boolean | not null, flag for <code>q&a_id</code>
| <code>created_at | datetime | not null
| <code>updated_at | datetime | not null

* joins table with <code> users, answers </code>
* value represents the vote given to the answer
* author_id references <code> users </code>
* answer_id references <code> answers </code>
* if <code>is_question? == true</code>, the vote is sent to a question
* if <code>is_question? == false</code>, the vote is sent to an answer