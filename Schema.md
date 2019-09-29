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
| album_id | integer | not null, indexed, foreign key |
| lyrics | text | not null |
| length | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Annotation

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| track_id | integer | not null, indexed |
| start_idx | integer | not null |
| end_idx | integer | not null |
| body | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Contribution

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| user_id | integer | not null, indexed |
| annotation_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Comment

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| body | text | not null |
| author_id | integer | not null, indexed |
| track_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Upvote

| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key|
| upvotable_type | string | not null |
| upvotable_id | integer | not null, indexed |
| user_id | integer | not null, indexed |






