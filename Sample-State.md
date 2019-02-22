# Sample State

```js
{
  entities: {
    users: {
      1: {
       id: 1,
       fullName: "Drew Damaskin",
       displayName: "Drew", 
      },
      2: {
       id: 2,
       fullName: "Steve Jones",
       displayName: "Steve"     
      },
      3: {
       id: 3,
       fullName: "Rebecca Stephens",
       displayName: "Becca"     
      }
    },
    messages: {
      1: {
       id: 1,
       body: "Welcome to Cluck",
       authorId: 1,
       chatroomId: 1
      },
      2: {
       id: 2,
       body: "Thanks!  So I just type stuff here I guess?",
       authorId: 2,
       chatroomId: 1
      },
      3: {
       id: 3,
       body: "Hey Drew",
       authorId: 3,
       chatroomId: 2
      },
      4: {
       id: 4,
       body: "Hey Becca",
       authorId: 1,
       chatroomId: 2
      }
    },
    chatrooms: {
      channels: {
        1: {
         id: 1,
         name: "general",
         roomType: "channel",
         adminId: 1,
         messageIds: [1, 2]
        },
      }
      directMessages: {
        2: {
         id: 2,
         name: "general",
         roomType: "DM",
         adminId: 3,
         messageIds: [3, 4]
        }
    },
    chatroomUsers: {
      1: {
       id: 1,
       chatroomId: 1,
       userId: 1
      },
      2: {
       id: 2,
       chatroomId: 1,
       userId: 2
      },
      3: {
       id: 3,
       chatroomId: 1,
       userId: 3
      },
      4: {
       id: 4,
       chatroomId: 2,
       userId: 3
      },
      5: {
       id: 5,
       chatroomId: 2,
       userId: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    userErrors: ["Incorrect username/password combination"],
    messageErrors: ["Message cannot be empty"],
    chatroomErrors: ["A chatroom with that name already exists"],
    chatroomUserErrors: ["That user is already in the chatroom"]
  },
  session: { currentUser: 1 }
}
```