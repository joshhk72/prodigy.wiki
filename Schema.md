# Database Schema

## `users`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `description` | string | |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## tracks

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `album_id` | integer | not null, foreign key, indexed |
| `lyrics` | text | not null |
| `length` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `album_id` references `albums`

## albums

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `title` | string | not null |
| `date` | datetime | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## artists

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `name` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## track_artists (primary artists, featured artists, producers, writers)

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `track_id` | integer | not null, foreign key, indexed |
| `artist_id` | integer | not null, foreign key, indexed |
| `ord` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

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

## bios (Polymorphic, for Artist, Album, Song)
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `bioable_type` | string | not null |
| `bioable_id` | integer | not null, foreign key, indexed |
| `type` | string | not null |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## contributions (Polymorphic, for Bio or Annotation)
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `user_id` | integer | not null, foreign key, indexed |
| `contributable_id` | integer | not null, foreign key, indexed |
| `contributable_type` | string | not null |
| `body` | text | not null |
| `approved` | boolean | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## comments

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `body` | text | not null |
| `author_id` | integer | not null, foreign key, indexed |
| `track_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## upvotes (Polymorphic, for Comment or Contribution)

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key|
| `upvotable_type` | string | not null |
| `upvotable_id` | integer | not null, foreign key, indexed |
| `user_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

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
