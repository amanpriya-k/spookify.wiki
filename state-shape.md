  # State Shape
``` javascript
{
  entities {
    users {
      1: {
        id: 1,
        username: 'riya',
        email: 'riya@gmail.com',
        imgUrl: 'image.jpg'
      },
      2: {
        id: 2,
        username: 'emma',
        email: 'emma@gmail.com',
        imgUrl: 'image.jpg'
      },
      3: {
        id: 3,
        username: 'dan',
        email: 'dan@gmail.com',
        imgUrl: 'image.jpg'
      }
    },
    songs {
      1: {
        id: 1,
        name: 'Malibu 1998',
        albumId: 1,
      },
      2: {
        id: 2,
        name: 'I Dont Wanna Dance',
        albumId: 1
      },
      3: {
        id: 3,
        name: 'Hanging On',
        albumId: 2
      }
      4: {
        id: 4,
        name: 'Overtime',
        albumId: 2
      }
    },
    albums: {
      1: {
        id: 1,
        title: 'How Will You Ynow If You Never Try?',
        artistId: 1,
        imgUrl: 'albumImg.jpg'
      },
      2: {
        id: 2,
        title: 'Life',
        artistId: 2,
        imgUrl: 'albumImg.jpg'
      }
    },
    artists: {
      1: {
        id: 1,
        name: 'COIN',
        imgUrl: 'artist.jpg'
      },
      2: {
        id: 2,
        name: 'Knower',
        imgUrl: 'artist.jpg'
      }
    },
    playlists: {
      1: {
        id: 1,
        name: 'chill music',
        imgUrl: 'playlist.jpg'
      },
      2: {
        id: 2,
        name: 'indie stuff',
        imgUrl: 'playlist.jpg'
      },
      3: {
        id: 3,
        name: 'my favs playlist',
        imgUrl: 'playlist.jpg'
      }
    },
    follows: {
      1: {
        id: 1,
        user_id: 1,
        followable_id: 1,
        followable_type: 'Artist'
      },
      2: {
        id: 2,
        user_id: 1,
        followable_id: 2,
        followable_type: 'Artist'
      },
      3: {
        id: 3,
        user_id: 1,
        followable_id: 1,
        followable_type: 'Playlist'
      },
      4: {
        id: 4,
        user_id: 1,
        followable_id: 2,
        followable_type: 'Playlist'
      }
    },
    saves: {
      1: {
        id: 1,
        user_id: 2,
        saveable_id: 1,
        saveable_type: 'Song'
      },
      2: {
        id: 2,
        user_id: 2,
        saveable_id: 2,
        saveable_type: 'Song'
      },
      3: {
        id: 3,
        user_id: 2,
        saveable_id: 1,
        saveable_type: 'Album'
      },
      4: {
        id: 4,
        user_id: 2,
        saveable_id: 2,
        saveable_type: 'Album'
      }
    }
  },

  ui {
    currentlyPlayingSong: 3
    *not really sure what more goes here yet*
  },

  errors {
    login: ['Incorrect username or password. Please try again.'],
    playlists: ['You\'ve already added this song to this playlist']
  },

  session: {
    currentUser: 1
  }
}
```
