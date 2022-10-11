```js
{
  entities: {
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
      11: {
        id: 11,
        username: "ford",       
      },
      25: {
        id: 25,
        username: "dazdarren"
      }
    },
    cartItems: {
        1: {
           userId: 25,
           gameId: 1
        }
    },
    gameOwnerships: {
        1: {
           userId: 11,
           gameId: 1
        }
    },
    gameWishlistings: {
        1: {
           userId: 11,
           gameId: 3
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}
```