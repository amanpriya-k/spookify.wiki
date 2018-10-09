# Frontend Routes & Components

Components:
- `Root`
  -  `App`
    - `MainNavBar` (on side)
    - (main components)
    - `MusicPlayer`


The following routes, defined in App, will render the main components.

## `general`

- `/`
  - `FrontPage` (what's this called? splash? the page before you login!)
- `/login`
  - `SessionForm`
- `/signup`
  - `NewUserForm`
- `/browse`
  - `BrowsePage`
    - `BrowsePageNav` (search / browse / library)
    -  `ArtistIndex`
    -  `AlbumIndex`
    -  `PlaylistIndex`
    -  `SongIndex`
---
##  `users`
(user's profile)

- `/users/:userId`
  - `UserShow`
    - `UserIndex` for the users following and followed users

---
## `browse`
(all items in 'spotify's database)


- `/browse/songs/`
  - `SongIndex`
    - `SongIndexItem`


- `/browse/artists`
  - `ArtistIndex`
    - `ArtistIndexItem`


- `/browse/albums/`
  -  `AlbumIndex`
      - `AlbumIndexItem`

- `/browse/playlists/`
  -  `PlaylistIndex`
      - `PlaylistIndexItem`


---
## `library`
(user's saved/followed items)

- `/library/songs/`
  - `SongIndex`
    - `SongIndexItem`


- `/library/artists`
  - `ArtistIndex`
    - `ArtistIndexItem`


- `/library/albums/`
  -  `AlbumIndex`
      - `AlbumIndexItem`

- `/library/playlists/`
  -  `PlaylistIndex`
      - `PlaylistIndexItem`


---

## `albums`

- `/albums/:albumId`
    - `AlbumShowContainer` (this is a list of songs - I think I would use `SongIndex`? )

---

## `artists`

- `/artists/:artistId`
    - `ArtistShowContainer` (this is a list of albums - I think I would use `AlbumIndex`? )


---

## `playlists`

- `/playlists/:playlistId`
    -  `PlaylistShowContainer` (this is also a list of songs - I think I would use `SongIndex`? )

- `/playlists/new`
  -  `NewPlaylistForm`

---

## `search`

- `/search/`
  - `SearchComponent`


- `/search/:input`
  -  `SearchDisplayComponent`
      -  `SongIndex`
      -  `AlbumIndex`
      -  `ArtistIndex`
      -  `PlaylistIndex`
      -  `UserIndex`
