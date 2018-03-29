# Database Schema
## users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
username        | string    | not null, indexed, unique
password_digest | string    | not null
session_token   | string    | not null, indexed, unique
created_at      | datetime  | not null
updated_at      | datetime  | not null
+ user has_many notebooks
+ user has_many notes through notebooks

## notes
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
title           | string    | not null, indexed, unique
body            | string    | not null
notebook_id     | integer   | not null, indexed, foreign key
created_at      | datetime  | not null
updated_at      | datetime  | not null
+ note belongs_to notebook
+ note has_many tags

## notebooks
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
title           | string    | not null, indexed, unique
user_id         | integer   | not null, indexed, foreign key
created_at      | datetime  | not null
updated_at      | datetime  | not null
+ notebook belongs_to user
+ notebook has_many notes

## tags
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
title           | string    | not null
note_id         | integer   | not null, indexed, foreign key
created_at      | datetime  | not null
updated_at      | datetime  | not null
+ tag belongs_to note