# Sample State

```js
{
  entities: {
    users: {
      1: {
       id: 1,
       full_name: "Drew Damaskin",
       display_name: "Drew", 
      },
      2: {
       id: 2,
       full_name: "Steve Jones",
       display_name: "Steve"     
      },
      3: {
       id: 3,
       full_name: "Rebecca Stephens",
       display_name: "Becca"     
      }
    },
    messages: {
      1: {
       id: 1,
       body: "Welcome to Cluck",
       author_id: 1,
       chatroom_id: 1
      },
      2: {
       id: 2,
       body: "Thanks!  So I just type stuff here I guess?",
       author_id: 2,
       chatroom_id: 1
      },
      3: {
       id: 3,
       body: "Hey Drew",
       author_id: 3,
       chatroom_id: 2
      },
      4: {
       id: 4,
       body: "Hey Becca",
       author_id: 1,
       chatroom_id: 2
      }
    },
    chatrooms: {
      1: {
       id: 1,
       name: "general",
       room_type: "channel",
       admin_id: 1,
       messageIds: [1, 2]
      },
      2: {
       id: 2,
       name: "general",
       room_type: "DM",
       admin_id: 3,
       messageIds: [3, 4]
      }
    },
    chatroomUsers: {
      1: {
       id: 1,
       chatroom_id: 1,
       user_id: 1
      },
      2: {
       id: 2,
       chatroom_id: 1,
       user_id: 2
      },
      3: {
       id: 3,
       chatroom_id: 1,
       user_id: 3
      },
      4: {
       id: 4,
       chatroom_id: 2,
       user_id: 3
      },
      5: {
       id: 5,
       chatroom_id: 2,
       user_id: 1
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