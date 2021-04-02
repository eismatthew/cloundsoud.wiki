```javascript

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "MSTRE",
      },
      2: {
        id: 2,
        username: "Eastghost",
      },
      3: {
        id: 3,
        username: "Feed Me",
      }
    },
    tracks: {
      9: {
        id: 9,
        title: "Orbital",
        artistId: 1,
        commentIds: [26],
        likeIds: [5],
      },
      20: {
        id: 20,
        title: "Eyes In The Back Of My Head",   
        artistId: 2,
        commentIds: [],
        likeIds: [],
      },
      39: {
        id: 39,
        title: "Crazy Maybe",   
        artistId: 3,  
        commentIds: [9],
        likeIds: [2],
      },
    },
    comments: {
      9: {
        id: 9,
        body: "Love it, added this to my playlist!",
        userId: 1,
        trackId: 39,
        artistId: 3,
      },
      26: {
        id: 26,
        body: "this song hits harder than my grandma",
        userId: 3,
        trackId: 9,
        artistId: 1,
      },
    },
    likes: {
      2: {
        id: 2,    
        userId: 1,
        trackId: 39,
      },
      5: {
        id: 5,
        userId: 3,
        trackId: 9,
      },
    },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    trackForm: ["Track must be in the correct file format and size"],

  },
  session: { currentUserId: 1 }
}
