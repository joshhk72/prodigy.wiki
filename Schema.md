# Database Schema

## User

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| description | string | |
| password_digest| string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Track

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| album_id | integer | not null, foreign key, indexed |
| lyrics | text | not null |
| length | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Album

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| Title | string | not null |
| Date | datetime | |


## Annotation

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| track_id | integer | not null, foreign key, indexed |
| start_idx | integer | not null |
| end_idx | integer | not null |
| body | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Contribution

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| user_id | integer | not null, foreign key, indexed |
| annotation_id | integer | not null, foreign key, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Comment

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| body | text | not null |
| author_id | integer | not null, foreign key, indexed |
| track_id | integer | not null, foreign key, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Upvote

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| upvotable_type | string | not null |
| upvotable_id | integer | not null, foreign key, indexed |
| user_id | integer | not null, foreign key, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Tag (Bonus)

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| title | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Tagging (Bonus)

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| track_id | integer | not null, foreign_key, indexed |
| tag_id | integer | not null, foreign key, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |








