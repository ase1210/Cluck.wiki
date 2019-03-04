# Sample State

```js
{
  entities: {
    users: {
      1: {
       id: 1,
       username: "Drew",
       avatarURL: "http://someimageurl.com", 
      },
      2: {
       id: 2,
       username: "Steve",
       avatarURL: "http://someimageurl.com", 
      },
      3: {
       id: 3,
       username: "Becca",
       avatarURL: "http://someimageurl.com", 
      }
    },
    messages: {
      1: {
       id: 1,
       body: "Welcome to Cluck",
       authorId: 1,
       chatroomId: 1,
       createdAt: "2019-01-31 12:45:30"
      },
      2: {
       id: 2,
       body: "Thanks!  So I just type stuff here I guess?",
       authorId: 2,
       chatroomId: 1,
       createdAt: "2019-02-01 10:45:30"
      },
      3: {
       id: 3,
       body: "Hey Drew",
       authorId: 3,
       chatroomId: 2,
       createdAt: "2019-02-01 10:55:30"
      },
      4: {
       id: 4,
       body: "Hey Becca",
       authorId: 1,
       chatroomId: 2,
       createdAt: "2019-02-01 10:56:30"
      }
    },
    chatrooms: {
      1: {
       id: 1,
       name: "general",
       channel: true,
       adminId: 1,
       admin: "Drew",
       createdAt: "2019-01-01 10:56:30"
      },
      2: {
       id: 2,
       name: "general",
       channel: false,
       adminId: 3,
       admin: "Drew",
       createdAt: "2019-01-01 10:56:30"
      }
    },
    chatroomUsers: {
      1: {
       id: 1,
       chatroomId: 1,
       userId: 1,
       status: 'active'
      },
      2: {
       id: 2,
       chatroomId: 1,
       userId: 2
       status: 'inactive'
      },
      3: {
       id: 3,
       chatroomId: 1,
       userId: 3
       status: 'viewing'
      },
      4: {
       id: 4,
       chatroomId: 2,
       userId: 3
       status: 'invited'
      },
      5: {
       id: 5,
       chatroomId: 2,
       userId: 1
       status: 'pending'
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    sessionErrors: ["Incorrect username/password combination"],
    messageErrors: ["Message cannot be empty"],
    chatroomErrors: ["A chatroom with that name already exists"],
    chatroomUserErrors: ["That user is already in the chatroom"]
  },
  session: { currentUser: 1 }
}
```