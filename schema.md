# Database Schema

### minimum viable product:
  - Song/Playlist CRUD
  - Search
  - Continuous play while navigating site
  - Following playlists/Friending users
  - Bonus: Radio (shuffle play)
  - Bonus: Explore Page


## `1. users`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`username`        | string    | not null, unique
`email`           | string    | not null, unique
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
`album_id`        | integer   | not null, foreign key has an album)

- indexing on `album_id`
- indexing on `artist_id`

---
## `3. albums`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`title`           | string    | not null
`artist_id`       | integer   | not null, foreign key

- indexing on `artist_id`

---

## `4. artists`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`name`            | string    | not null

---

## `5. playlists`

column name | data type | details
------------|-----------|---------------
`id`        | integer   | not null, primary key
`name`      | string    | not null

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
 `followee_id`| integer    | not null
 `follower_id`| integer    | not null

 - indexing on `[:followee_id, :follower_id], unique: true`
 - indexing on `follower_id`

---

## `8. followed_artists` (joins table)

column name  | data type  | details
-------------|------------|---------------
`id`         | integer    | not null, primary key
`user_id`    | integer    | not null
`artist_id`  | integer    | not null

- indexing on `[:user_id, :artist_id], unique: true`
- indexing on `artist_id`

---

## `9. saved_albums` (joins table)

column name  | data type  | details
-------------|------------|---------------
`id`         | integer    | not null, primary key
`user_id`    | integer    | not null
`album_id`   | integer    | not null

- indexing on `[:user_id, :album_id], unique: true`
- indexing on `album_id`


---

## `10. saved_songs` (joins table)

column name  | data type  | details
-------------|------------|---------------
`id`         | integer    | not null, primary key
`user_id`    | integer    | not null
`song_id`   | integer    | not null


- indexing on `[:user_id, :song_id], unique: true`
- indexing on `song_id`

---

## `11. followed_playlists` (joins table)

column name  | data type  | details
-------------|------------|---------------
`id`         | integer    | not null, primary key
`user_id`    | integer    | not null
`playlist_id`   | integer    | not null


- indexing on `[:user_id, :playlist_id], unique: true`
- indexing on `playlist_id`
