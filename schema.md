# Database Schema

## users

| column name  | datatype  | details  |
| :------------- |:-------------:| :-----|
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| username | string |   not null, indexed |
| password_digest | string |  not null  |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## pins

| column name  | datatype  | details  |
| :------------- |:-------------:| :-----|
| id | integer | not null, primary key |
| image_url | string | not null |
| website | string | optional |
| title | string | optional |
| description | string | optional |
| author_id | integer |  not null, indexed |
| board_id | integer |  not null, indexed  |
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


## follows (BONUS)

| column name  | datatype  | details  |
| :------------- |:-------------:| :-----|
| id | integer | not null, primary key |
| user_follower_id | integer |  not null, indexed  |
| followed_user_id | integer |  not null, indexed  |
| board_follower_id | integer |  not null, indexed  |
| followed_board_id | integer |  not null, indexed  |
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