# Frontend Routes & Components

Components:
- `Root`
  -  `App`
    - `MainNavBar` (on side)
    - (main components)
    - `MusicPlayer`


The following routes, defined in App, will render the main components.

## general

- `/`
  - `FrontPage` (what's this called? splash? the page before you login!)
- `/login`
  - `SessionForm`
- `/signup`
  - `NewUserForm`
- `/home`
  - `HomePage`
    - `HomePageNav` (search / home / library)
    -  `ArtistIndex`
    -  `AlbumIndex`
    -  `PlaylistIndex`
    -  `SongIndex`
---
##  `users`
(user's profile)

- `/users/:userId`
  - `UserShow`


- `users/:userId/following`
  - `UserIndex`


- `users/:userId/followedby`
  - `UserIndex`

---
## `home`
(all items in 'spotify's database)


- `/home/songs/`
  - `SongIndex`
    - `SongIndexItem`


- `home/artists`
  - `ArtistIndex`


- `/home/artists/:artistId`
  - `ArtistIndex`
    - `ArtistIndexItem` (this is a list of albums - I think I would use `AlbumIndex` to display albums by this artist? )


- `/home/albums/`
  -  `AlbumIndex`


- `/home/albums/:albumId`
  - `AlbumIndex`
    - `AlbumIndexItem` (this is a list of songs - I think I would use `SongIndex` to display songs in the album? )


- `/home/playlists/`
  -  `PlaylistIndex`


- `/home/playlists/:playlistId`
  - `PlaylistIndex`
    -  `PlaylistIndexItem` (this is also a list of songs - I think I would use `SongIndex` to display songs in the playlist? )


---
## `library`
(user's saved/followed items)

- `/library/songs/`
  - `SongIndex`
    - `SongIndexItem`


- `home/artists`
  - `ArtistIndex`


- `/home/artists/:artistId`
  - `ArtistIndex`
    - `ArtistIndexItem` (this is a list of albums - I think I would use `AlbumIndex`? )



- `/library/albums/`
  -  `AlbumIndex`


- `/library/albums/:albumId`
  - `AlbumIndex`
    - `AlbumIndexItem` (this is a list of songs - I think I would use `SongIndex`? )


- `/library/playlists/`
  -  `PlaylistIndex`


- `/library/playlists/:playlistId`
  - `PlaylistIndex`
    -  `PlaylistIndexItem` (this is also a list of songs - I think I would use `SongIndex`? )


- `/library/playlist/new`
  -  `NewPlaylistForm`


---

## `search`

- `/search/`
  - `SearchComponent`


- `search/:input`
  -  `SongIndex`
  -  `AlbumIndex`
  -  `ArtistIndex`
  -  `PlaylistIndex`
  -  `UserIndex`
