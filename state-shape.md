  # State Shape
``` javascript
{
  entities {
    users {
      1: {
        id: 1,
        username: 'riya',
        email: 'riya@gmail.com',
      },
      2: {
        id: 2,
        username: 'emma',
        email: 'emma@gmail.com',
      },
      3: {
        id: 3,
        username: 'dan',
        email: 'dan@gmail.com',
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
      },
      2: {
        id: 2,
        title: 'Life',
        artistId: 2,
      }
    },
    artists: {
      1: {
        id: 1,
        name: 'COIN',
      },
      2: {
        id: 2,
        name: 'Knower',
      }
    },
    playlists: {
      1: {
        id: 1,
        name: 'chill music',
      },
      2: {
        id: 2,
        name: 'indie stuff',
      },
      3: {
        id: 3,
        name: 'my favs playlist',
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
