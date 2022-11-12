```js
{
  session: {
    user: {
      id: 1,
      username: 'ford'
    }
  },
  games: {
    1: {
      id: 1,
      title: "Skyrim"
    },
    2: {
      id: 2,
      title: "Fallout 4"
    },
    3: {
      id: 3,
      title: "Stardew Valley"
    }
  },
  users: {
    25: {
      id: 25,
      username: "dazdarren"
    }
  },
  cartItems: {
      1: {
          userId: 1,
          gameId: 1
      }
  },
  libraryItems: {
    currentUser: {
      1: {
          userId: 1,
          gameId: 1
      }
    },
    otherUser: {
      2: {
          userId: 25,
          gameId: 3
      }
    }
  },
  wishlistItems: {
    currentUser: {
      1: {
          userId: 1,
          gameId: 2
      }
    },
    otherUser: {
      2: {
          userId: 25,
          gameId: 1
      }
    }
  },
  reviews: {
    1: {
      authorId: 1,
      gameId: 1,
      body: "This is a great game!",
      recommended: true
    }
  },
  reviewVotes: {
    1: {
      reviewId: 1,
      userId: 25,
      value: "yes"
    }
  }
}

```