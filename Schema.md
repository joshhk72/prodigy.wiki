# Database Schema

## `users`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `description` | string | |
| `image_url` | string | |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## tracks

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `album_id` | integer | foreign key, indexed |
| `artist_id` | integer | foreign key, indexed |
| `image_url` | string | |
| `youtube_url` | string | |
| `name` | string | not null |
| `lyrics` | text | not null |
| `length` | integer | not null |
| `date` | date | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `album_id` references `albums`
* `artist_id` references `artists`
* `length` refers to the length of the lyrics, rather than the duration of the track.
* There are `tracks` without `albums`.

## albums

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `title` | string | not null |
| `artist_id` | integer | not null, indexed |
| `image_url` | string | |
| `banner_image_url` | string | |
| `date` | date | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `artist_id` references `artists`

## artists

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `name` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## track_features
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `track_id` | integer | not null, foreign key, indexed |
| `artist_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `track_id` references `tracks`.
* `artist_id` references `artists`.

## track_producers
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `track_id` | integer | not null, foreign key, indexed |
| `artist_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `track_id` references `tracks`.
* `artist_id` references `artists`.

## track_writers
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `track_id` | integer | not null, foreign key, indexed |
| `artist_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `track_id` references `tracks`.
* `artist_id` references `artists`.

## annotations
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `track_id` | integer | not null, foreign key, indexed |
| `start_idx` | integer | not null |
| `end_idx` | integer | not null |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `track_id` references `tracks`.

## questions
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `questionable_type` | string | not null |
| `questionable_id` | integer | not null, foreign key, indexed |
| `title` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `questions` has a polymorphic association.
* `questionable_id` references `artists`, `albums`, or `tracks`.

##answers
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `question_id` | integer | not null, foreign key |
| `body` | text | not null |

* `question_id` references `questions`.

## comments

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `body` | text | not null |
| `author_id` | integer | not null, foreign key, indexed |
| `track_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `author_id` references `users`.
* `track_id` references `tracks`.

## upvotes

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `upvotable_type` | string | not null |
| `upvotable_id` | integer | not null, foreign key, indexed |
| `user_id` | integer | not null, foreign key, indexed |
| `value` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `upvotes` has a polymorphic association.
* ``upvotable_id` references `comments` or `contributions`.
* `user_id` references `users`.
* `value` determines whether the vote is an upvote or downvote.
