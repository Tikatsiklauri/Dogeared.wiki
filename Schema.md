# Database Schema

## <code> users </code>
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|email      | string  | not null, indexed, unique|
|password_digest| string| not null|
|session_token|string|not null, indexed, unique|
|bookshelf_ids         | array| not null|
|name      | string  | not null|
|created_at      | datetime  | not null|
|updated_at      | datetime  | not null|

* index on email, uniqueness: true
* index on session_token, uniqueness: true

## <code> Books </code>
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|title   | string  | not null, indexed, unique|
|author      | string  | not null, indexed, unique|
|genre   | string  | not null, indexed, unique|
|date      | integer  | not null|
|overview      | text  | not null|
|created_at      | datetime  | not null|
|updated_at      | datetime  | not null|


* index on title, uniqueness: true
* index on author
* index on genre

## <code> Bookshelves </code>
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|shelf_name   | string  | not null, unique|
|user_id      | integer  | not null, indexed, unique, foreign key|
|created_at      | datetime  | not null|
|updated_at      | datetime  | not null|


* index on user_id, unique: true


## <code> Reviews </code>
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|reviewer_id   | integer  | not null, indexed, unique, foreign key|
|book_id   | integer  | not null, indexed, unique, foreign key|
|description     | text  | not null|
|rating     | float  | 
|date      | integer  | not null|
|created_at      | datetime  | not null|
|updated_at      | datetime  | not null|


* reviewer_id references to users

## <code> Books on Shelves </code>
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|book_id         | integer | not null, indexed, unique, foreign key|
|reviewer_id   | integer  | not null, indexed, unique, foreign key|

* book_id references books
* reviewer_id references users


