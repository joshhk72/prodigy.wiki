```javascript
{
  entities: {
    tracks: {
      1: { 
        id: 1,
        album_id: 1,
        name: "Song Name",
        lyrics: "These are lyrics",
        length: 16
      },
      2: {
        id: 2,
        album_id: 1,
        name: "Second Song Name",
        lyrics: "These are more lyrics",
        length: 21
      }
    },
    artists: {
      1: {
        id: 1,
        name: "Artist 1",
        ord: 1
      },
      2: {
        id: 2,
        name: "Artist 2",
        ord: 1
      }
    },
    annotations: {
      1: {
        start: 0,
        end: 5,
        body: "The word 'These' is significant in some way",
        upvotes: 6
      },
      2: {
        start: 6,
        end: 9,
        body: "Are are are"
        upvotes: 2
      }
    },
    bios: {
      1: {
        id: 1,
        type: "About",
        body: "This song is about something.",
        upvotes: 4
      }
    }
    comments: {
      1: {
        id: 1,
        author_id: 2,
        body: "This song is good.",
        upvotes: 3
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    form: ["Form cannot be blank"]
  }
  session: { currentUserId: 111 }
}

```

* This is expected to be the sample state of the annotation page for a track.
* JBuilder is used to select certain attributes from entities in the database.