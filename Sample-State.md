```js
{
   entities: {
     users: {
       1: {
           id: 1,
           username: "demouser",
           email: "demouser@gmail.com",
           pins: [1],
           boards: [1],
           followers: [2, 3],
           followings: [2, 3]
       },
       2: {
           id: 2,
           username: "elisa",
           email: "elisa@gmail.com",
           pins: [2,3], 
           boards: [2],
           followers: [1, 3],
           followings: [1]
       },
       3: {
           id: 3,
           username: "bonnie",
           email: "bonnie@gmail.com",
           pins: [3], 
           boards: [],
           followers: [1, 3],
           followings: []
       }
    },
     pins: {
       1: {
           id: 1,
           title: "CuteCats",
           description: "Ragdoll Cats", 
           uploaderId: 1,
           boardId: 1, 
       },
       2: {
           id: 2,
           title: "GoodFood",
           description: "KKQ is good", 
           uploaderId: 2,
           boardId: 2, 
       },
       3: {
           id: 3,
           title: "BubbleTea",
           description: "XingFuTang Brown Sugar", 
           uploaderId: 3,
           boardId: null, 
       }
     },
     boards: {
        1: {
           id: 1,
           name: "Food",
           description: "Places I wanna eat",
           public: true, 
           onwerId: 2,
           pinId: [3]
        },
        2: {
           id: 2,
           name: "Cute Photos",
           description: "Cute Animal photots",
           public: true, 
           ownerId: 3,
           pinId: [3]
        },
     },
     comments: {
        1: {
           id: 1,
           body: "So Cute!"
           commenterId: 2,
           pinId: 1
        },
        2: {
           id: 2
           body: "I want bubble tea!"
           commenterId: 1,
           pinId: 3
        },
     },
     follows: {
        1: {
           id: 1,
           followerId: 1,
           followeeId: 2
        },
        2: {
           id: 2
           followerId: 2,
           followeeId: 1
        },
        3: {
           id: 3
           followerId: 1,
           followeeId: 
        },
        4: {
           id: 4
           followerId: 2,
           followeeId: 3
        }
     }
   },
  ui: {
    loading: true/false,
    modalOpen: true/false
  },
  errors: {
    userErrors: ["Username or Password can't be blank"],
    sessionErrors: ["Invalid Username or Password Combination"],
    pinErrors: ["Title can't be blank"],
    boardErrors: ["Name can't be blank"]
  },
  session: { currentUserId: 1 }
  
}
```