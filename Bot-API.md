The API provided by the server used by the bot.

### Registration

#### register telegram handle for a user
- [x] implemented in Server
- [x] implemented in Bot
Post token provided to the app along with telegram handle to connect user id and handle

Methods: `PATCH`, URL: `/users/register`

Response: Status(`200`) on success, Status(`400`) otherwise

### Story

#### get current story point description
- [x] implemented in Server
- [x] implemented in Bot
Get the bot messages for the current Story point

Methods: `GET`, URL: `/users/<user_id>/story/current-story-point/description`

Response:
``` json
["<message_1>", "<message_2>", ...]
```

#### get current user replies
- [x] implemented in Server
- [x] implemented in Bot
Get the possible replies for the user

Methods: `GET`, URL: `/users/<user_id>/story/current-story-point/user-replies`

Response:
``` json
["<reply_1>", "<reply_2>", ...]
```

#### proceed the story
- [x] implemented in Server
- [x] implemented in Bot

Send a user reply and (maybe) proceed the story, get new bot messsages

Methods: `POST`, URL: `/users/<user_id>/story/proceed?reply=<user_reply>`

Response:
``` json
{"validReply": true | false, "newMessages": ["<message_1>", "<message_2>", ...]}
```