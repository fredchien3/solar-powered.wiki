```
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
        username: ""
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 2,
           chirpId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```