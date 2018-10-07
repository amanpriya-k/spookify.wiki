# Database Schema

## `1. users`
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

## `2. songs`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null
`album_id`        | integer   | not null, foreign key has an album

- indexing on `album_id`
- indexing on `artist_id`

---
## `3. albums`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`title`           | string    | not null
`artist_id`       | integer   | not null, foreign key
`img_url`         | string    | not null

- indexing on `artist_id`

---

## `4. artists`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null
`img_url`         | string    | not null

---

## `5. playlists`

column name | data type | details
------------|-----------|---------------
`id`        | integer   | not null, primary key
`name`      | string    | not null
`img_url`   | string    | not null

 ---

## `6. songs_in_playlists` (joins table)

 column name  | data type  | details
 -------------|------------|---------------
 `id`         | integer    | not null, primary key
 `song_id`    | integer    | not null
 `playlist_id`| integer    | not null

 - indexing on `[:song_id, :playlist_id], unique: true`
 - indexing on `playlist_id, unique: true`

---

## `7. user_follows` (joins table)

 column name  | data type  | details
 -------------|------------|---------------
 `id`         | integer    | not null, primary key
 `follower_id`| integer    | not null
 `followee_id`| integer    | not null

 - indexing on `[:follower_id, :followee_id], unique: true`
 - indexing on `followee_id`


---

## `8. follows` (polymorphic joins table)

column name    | data type  | details
---------------|------------|---------------
`id`           | integer    | not null, primary key
`user_id`      | integer    | not null
`followable_id`  | integer    | not null
`followable_type`| integer    | not null


- indexing on `[:user_id, :followable_id], unique: true`
- polymorphic association for followed artists and playlists

---

## `9. saves` (polymorphic joins table)

column name    | data type  | details
---------------|------------|---------------
`id`           | integer    | not null, primary key
`user_id`      | integer    | not null
`saveable_id`  | integer    | not null
`saveable_type`| integer    | not null


- indexing on `[:user_id, :saveable_id], unique: true`
- polymorphic association for saved songs and albums
