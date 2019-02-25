# Frontend Routes

The components are organized as follows:
* Root
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`:
* `/`
  * `Home`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/messages/:chatroomId`
  * `ChatroomIndex`
  * `ChatroomShow`
    * `MessageItem`
    * `MessageForm`



