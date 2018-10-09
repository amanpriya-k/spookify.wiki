# Database Schema

## `users`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`username`        | string    | not null, unique
`email`           | string    | not null, unique
`img_url`         | string    | not null
`password_digest` | string    | not null
`session_token`   | string    | not null

- indexing on `username, unique: true`
- indexing on `email, unique: true`
- indexing on `session_token`

---

## `songs`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null
`album_id`        | integer   | not null, foreign key

- `album_id` references the `albums` table
- indexing on `album_id`
- indexing on `artist_id`

---
## `albums`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`title`           | string    | not null
`artist_id`       | integer   | not null, foreign key
`img_url`         | string    | not null

- `artist_id` references the `artists` table
- indexing on `artist_id`

---

## `artists`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null
`img_url`         | string    | not null

---

## `playlists`

column name | data type | details
------------|-----------|---------------
`id`        | integer   | not null, primary key
`name`      | string    | not null
`img_url`   | string    | not null

 ---

## `songs_in_playlists` (joins table)

 column name  | data type  | details
 -------------|------------|---------------
 `id`         | integer    | not null, primary key
 `song_id`    | integer    | not null, foreign_key
 `playlist_id`| integer    | not null, foreign_key

 - `song_id` references the `songs` table
 - `playlist_id` references the `playlists` table
 - indexing on `[:song_id, :playlist_id], unique: true`
 - indexing on `playlist_id, unique: true`

---

## `user_follows` (joins table)

 column name  | data type  | details
 -------------|------------|---------------
 `id`         | integer    | not null, primary key
 `follower_id`| integer    | not null, foreign_key
 `followee_id`| integer    | not null, foreign_key

 - both `follower_id` and `follower_id` reference the `users` table
 - indexing on `[:follower_id, :followee_id], unique: true`
 - indexing on `followee_id`


---

## `follows` (polymorphic joins table)

column name    | data type  | details
---------------|------------|---------------
`id`           | integer    | not null, primary key
`user_id`      | integer    | not null, foreign_key
`followable_id`  | integer    | not null, foreign_key
`followable_type`| integer    | not null

- `user_id` references the `users` table
- `followable_id` will reference either the `playlists` or `artists` tables
- indexing on `[:user_id, :followable_id], unique: true`
- polymorphic association for followed artists and playlists

---

## `saves` (polymorphic joins table)

column name    | data type  | details
---------------|------------|---------------
`id`           | integer    | not null, primary key
`user_id`      | integer    | not null, foreign_key
`saveable_id`  | integer    | not null, foreign_key
`saveable_type`| integer    | not null

- `user_id` references the `users` table
- `saveable_id` will reference either the `playlists` or `artists` tables
- indexing on `[:user_id, :saveable_id], unique: true`
- polymorphic association for saved songs and albums
