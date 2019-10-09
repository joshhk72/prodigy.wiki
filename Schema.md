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
| `name` | string | not null |
| `lyrics` | text | not null |
| `length` | integer | not null |
| `date` | date | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `album_id` references `albums`
* `length` refers to the length of the lyrics, rather than the duration of the track.
* There are `tracks` without `albums`.

## albums

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `title` | string | not null |
| `artist_id` | integer | not null, indexed |
| `date` | date | not null |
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

## track_artists
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `track_id` | integer | not null, foreign key, indexed |
| `artist_id` | integer | not null, foreign key, indexed |
| `ord` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `track_id` references `tracks`.
* `artist_id` references `artists`.
* `ord` can be used to differentiate between primary artists, featured artists, producers, writers.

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

## bios
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `bioable_type` | string | not null |
| `bioable_id` | integer | not null, foreign key, indexed |
| `type` | string | not null |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `bios` has a polymorphic association.
* `bioable_id` references `artists`, `albums`, or `tracks`.
* `type` of bios for tracks on Genius: "About", "Song Translation", "What have the artists said about the song?".

## contributions
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `author_id` | integer | not null, foreign key, indexed |
| `contributable_id` | integer | not null, foreign key, indexed |
| `contributable_type` | string | not null |
| `body` | text | not null |
| `approved` | boolean | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `author_id` references `users`.
* `contributions` has a polymorphic association.
* `contributable_id` references `bios` or `annotations`.
* Each contribution is a proposed edit by one user. `bios` & `annotations` may have multiple contributions from different users.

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
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `upvotes` has a polymorphic association.
* ``upvotable_id` references `comments` or `contributions`.
* `user_id` references `users`.

## tags (Bonus)
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `title` | string | not null |
| `primary` | boolean | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## taggings (Bonus)
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `track_id` | integer | not null, foreign_key, indexed |
| `tag_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `track_id` references `tracks`.
* `tag_id` references `tags`.
