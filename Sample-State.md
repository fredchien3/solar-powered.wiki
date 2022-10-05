```js
{
  entities: {
    games: {
      1: {
        id: 1,
        body: "Skyrim"
      },
      2: {
        id: 2,
        body: "Fallout 4"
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
    gameOwnerships: {
        1: {
           userId: 11,
           gameId: 1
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