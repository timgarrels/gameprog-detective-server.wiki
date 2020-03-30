The API provided by the server used by the bot.

### Registration

#### Register telegram account for a user
- [x] Implemented in Server
- [x] Implemented in Bot

Creates the association between userId and a Telegram account. Last part of the register handshake

Methods: `PATCH`, URL: `/users/register`

Param: `handle: string`  
Param: `token: string`  
Param: `firstname: string`

Response: `Status(200)` if successful, `Status(400)` otherwise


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