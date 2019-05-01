# Database Schema

## users

| column name  | datatype  | details  |
| :------------- |:-------------:| :-----|
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| username | string |   not null, indexed |
| password_digest | string |  not null  |
| session_token | string | not null, indexed, unique |
| firstname | string |  not null  |
| lastname | string |  not null  |
| location | string | optional |
| about_me | string | optional |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## boards

| column name  | datatype  | details  |
| :------------- |:-------------:| :-----|
| id | integer | not null, primary key |
| title | string |  not null  |
| description | string |  optional  |
| creator_id | integer |  not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## pins

| column name  | datatype  | details  |
| :------------- |:-------------:| :-----|
| id | integer | not null, primary key |
| image_url | string | not null |
| website | string | optional |
| title | string | optional |
| author_id | integer |  not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## pins_boards (join table)

| column name  | datatype  | details  |
| :------------- |:-------------:| :-----|
| id | integer | not null, primary key |
| pin_id | integer | not null, foreign key, indexed |
| board_id | integer |  not null, foreign key, indexed  |
| description | string | optional |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## user_follows

| column name  | datatype  | details  |
| :------------- |:-------------:| :-----|
| id | integer | not null, primary key |
| user_id | integer |  not null, indexed  |
| following_id | integer |  not null, indexed  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## board_follows

| column name  | datatype  | details  |
| :------------- |:-------------:| :-----|
| id | integer | not null, primary key |
| user_id | integer |  not null, indexed  |
| following_id | integer |  not null, indexed  |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## comments (BONUS)

| column name  | datatype  | details  |
| :------------- |:-------------:| :-----|
| id | integer | not null, primary key |
| body | string |  not null  |
| pin_id | integer |  not null, indexed  |
| author_id | integer |  not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |