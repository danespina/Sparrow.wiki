## Users

|column name | data type | details|
|:---|:---|:---|
|id | integer | not null, primary key|
|username | string | not null, indexed|
|email | string | not null, indexed, unique|
|password_digest | string | not null|
|session_token | string | not null, indexed, unique|
|net worth | float | not null|
|buying power | float | not null|
|created_at | datetime | not null|
|updated_at | datetime | not null|

* index on username, unique: true
* index on session_token, unique: true

## Securities

|column name | data type | details|
|:---|:---|:---|
|id | integer | not null, primary key|
|symbol | string | not null, indexed|
|current_price | float | not null|
|prev_close | float | not null|
|created_at | datetime | not null|
|updated_at | datetime | not null|

* index on symbol

## Watches

|column name | data type | details|
|:---|:---|:---|
|id | integer | not null, primary key|
|user_id | integer | not null, indexed, foreign key|
|security_id | integer | not null, indexed, foreign key|
|created_at | datetime | not null|
|updated_at | datetime | not null|

* user_id references users
* stock_id references stocks
* index on [:security_id, :user_id], unique: true
* index on :user_id, unique: true

## Trades

|column name | data type | details|
|:---|:---|:---|
|id | integer | not null, primary key|
|user_id | integer | not null, indexed, foreign key|
|security_id | integer | not null, indexed, foreign key|
|position | integer | not null|
|price | float | not null|
|created_at | datetime | not null|
|updated_at | datetime | not null|

* user_id references users
* securities_id references securities
* index on [:securities_id, :user_id], unique: true
* index on :user_id, unique: true
