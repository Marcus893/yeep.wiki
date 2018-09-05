# Database Schema 

## users
column name             data type                    details
***

   id                    integer                    not null, primary key
 username                string                     not null, indexed
 email                   string                     not null, indexed, unique
img_url                  string                     not null
password_digest          string                     not null
session_token            string                     not null, indexed, unique

* index on username, unique: true
* index on session_token, unique: true

## reviews
column name            data type                      details
   id                   integer                     not null, primary key
  body                  text                        not null
author_id               integer                     not null, indexed, foreign key

* author_id references users
* index on author_id

## business pages
column name           data type                        details
  id                   integer                      not null, primary key
user_id                integer                      not null, indexed, foreign key
review_id              integer                      not null, indexed, foreign key

* user_id references users
* review_id references reviews
* index on [:review_id, :user_id], unique: true
* index on :user_id, unique: true
  
  
