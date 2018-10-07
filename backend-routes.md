# Backend Routes

## HTML
- `GET/ StaticPagesController#root`

---

## API Endpoints

### `session`

- `POST /api/session` - logs in a user
- `DELETE /api/session` - logs out a user

### `users`

- `GET  /api/users/:id` - returns user information (profile & saved/followed items, followers & followed)
- `POST /api/users` - creates user profile
###### following/unfollowing other users
- `POST /api/user_follows` - follow a user (followee_id, follower_id)
- `DELETE /api/user_follows/:followId` - unfollow a user (followee_id, follower_id)

### `songs`

- `GET /api/songs` - returns all songs in database
- `GET /api/songs/:songId` - returns information on specific song (name, album)

### `albums`

- `GET /api/albums` - returns all albums
- `GET /api/albums/:albumId` - returns specific albums information (title, all songs through association)

### `artists`

- `GET /api/artists` - returns all artists
- `GET /api/artists/:artistId` - returns specific artists information (name, albums through association)

### `playlists`

- `GET /api/playlists` - returns all playlists
- `GET /api/playlists/:playlistId` - returns specific playlists information (name, img, songs)
- `POST /api/playlists` - add new playlist (input name, img_url)
- `DELETE /api/playlists` - delete a playlist
###### adding/deleting songs in playlist
- `POST /api/songs_in_playlists` - add song to playlist (input song & playlist)
- `DELETE /api/songs_in_playlists/:entryId` - delete song from playlist

### `follows` (artists/playlists)

- `POST /api/follows` - add a follow (user_id, followable_id, followable_type)
- `DELETE /api/follows` - remove a follow (user_id, followable_id, followable_type)

### `saves` (songs/albums)

- `POST /api/saves` - save something (user_id, saveable_id, saveable_type)
- `DELETE /api/saves` - unsave something (user_id,  saveable_id, saveable_type)
