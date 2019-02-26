# Frontend Routes

## The components are organized as follows:
* Root
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

### The following routes, defined in `App`, will render components between `NavBar` and `Footer`:
* `/`
  * `Home`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

(This route requires a user to be logged in)
* `/messages/:chatroomId`
  * `ChatroomIndex`
  * `ChatroomShow`
    * `MessageItem`
    * `MessageForm`



