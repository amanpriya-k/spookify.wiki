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
        artistId: 1
      },
      2: {
        id: 2,
        title: 'Life',
        artistId: 2
      }
    },
    artists: {
      1: {
        id: 1,
        name: 'COIN'
      },
      2: {
        id: 2,
        name: 'Knower'
      }
    },
    playlists: {
      1: {
        id: 1,
        name: 'chill music'
      },
      2: {
        id: 2,
        name: 'indie stuff'
      },
      3: {
        id: 3,
        name: 'my favs playlist'
      }
    },
    songsInPlaylists: {
      1: {
        id: 1,
        songId: 3,
        playlistId: 1
      }
      2: {
        id: 2,
        songId: 4,
        playlistId: 1
      }
      3: {
        id: 3,
        songId: 1,
        playlistId: 3
      }
      4: {
        id: 4,
        songId: 1,
        playlistId: 2
      }
      5: {
        id: 5,
        songId: 2,
        playlistId: 2
      }
    },
    userFollows: {
      1: {
        id: 1,
        followerId: 1,
        followeeId: 2,
      }
      2: {
        id: 2,
        followerId: 2,
        followeeId: 1,
      }
    },
    followedArtists: {
      1: {
        id: 1,
        userId: 1,
        artistId: 2
      },
      2: {
        id: 2,
        userId: 1,
        artistId: 1
      }
      3: {
        id: 3,
        userId: 3,
        artistId: 2
      }
    },
    savedAlbums: {
      1: {
        id: 1,
        userId: 2,
        albumId: 1
      }
    },
    savedSongs: {
      1: {
        id: 1,
        userId: 2,
        songId: 1
      },
      2: {
        id: 2,
        userId: 2,
        songId: 2
      },
      3: {
        id: 3,
        userId: 2,
        songId: 3
      },
      4: {
        id: 4,
        userId: 2,
        songId: 4
      },
      5: {
        id: 5,
        userId: 1,
        songId: 2
      }
    },
    followedPlaylists: {
      1: {
        id: 1,
        userId: 1,
        playlistId: 2
      },
      2: {
        id: 2,
        userId: 2,
        playlistId: 1
      },
      3: {
        id: 3,
        userId: 2,
        playlistId: 2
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
