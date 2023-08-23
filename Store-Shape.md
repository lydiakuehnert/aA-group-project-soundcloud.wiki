```js
store = {
  session: {},
  songs: {
    // Notice there are two slices of state within songs. This is to handle your two different routes for getting a spot.
    // *All songs normalized. Hydrate store with the song data (data rendered on Home Page)
    allSongs: {
      [songId]: {
        songData,
      }
    },
    // *Hydrate store with the song data loaded with User and Likes data (data rendered on Song Details Page)
    singleSong: {
      songData,
      Likes: {
        likesData,
      },
      User: {
        userData,
      },
    },
  },
  // Again the idea here is two have separate slices for the different data responses you receive from your routes.
  // For example, you could use each of these slices specifically for the component you are dealing with on the frontend.
  comments: {
    // When on a single song, use the song slice.
    // (data rendered on Song Details Page)
    song: {
      [commentId]: {
        commentData,
        User: {
          userData,
        }
      },
      optionalOrderedList: [],
    },
    // When on the user's reviews, use the user slice.
    // *Need to get all user's reviews to check against in 
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
      optionalOrderedList: [],
    },
  },
};
```
