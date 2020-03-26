### User

#### Reset user
Resets all game progress of a user (but not collected data)

Methods: `PATCH`, URL: `/users/<user_id>/reset`

Response:
``` json
User was reset
```

#### Create user
- [x] Implemented in Server
- [x] Implemented in App

Creates a new unique user in the DB and returns the userId

Methods: `POST`, URL: `/users/create`

Response:
```json
{
    "userId": int
    "registerURL": string
}
```

#### List user data
- [x] Implemented in Server

Lists all data available for a user

Methods: `GET`, URL: `/users/<userId>`

Param: `userId: int`

Response:
```json
{
    "currentStoryPoint": string,
    "firebaseToken": string,
    "firstname": string,
    "handle": string,
    "token": string,
    "userId": int
}
```

#### Register telegram handle for user
- [x] Implemented in Server
- [x] Implemented in Bot

Creates the association between userId and a Telegram account. Last part of the register handshake

Methods: `PATCH`, URL: `/users/register?telegramHandle=<telegramHandle>&telegramStartToken=<telegramStartToken>`

Param: `handle: string`  
Param: `token: string`  
Param: `firstname: string`

Response: `Status(200)` if successful, `Status(400)` otherwise

#### List all existing userIds
- [x] Implemented in Server

Methods: `GET`, URL: `/users`

Response:
```json
[user]
```

### Spied User Data

#### Post spied User Data
- [x] Implemented in Server

Post json data about a user

Methods: `POST`, URL: `users/<userId>/data/<datatype>` 

Param: `userId: int`  
Param: `datatype: string`  

Expects an array of datatypes as json.  
Response:  
`Added <n> new entries to db`


#### Get spied User Data
- [x] Implemented in Server

Get json data about a user

Methods: `GET`, URL: `users/<userId>/data/<datatype>` 
 
Param: `userId: int`  
Param: `datatype: string`  
Response: 
```json
[{Dict representing the datatype}]
```

### List Clues
- [ ] Implemented in Server
- [ ] Implemented in App

Returns discovered clues for the given userId

URL: `/users/<userId>/clues`  
Param: `userId: int`  
Response:
```json
[{
    "personalized": bool,
    "name": string,
    "text": string
}]
```

### Tasks

#### List Tasks
- [x] Implemented in Server
- [X] Implemented in App

Methods: `GET`, URL: `/users/<userId>/tasks`

Param: `userId: int`

Response:
```json
[Task]
```

#### Is Task finished
- [x] Implemented in Server
- [X] Implemented in App

Methods: `PUT`, URL: `/users/<userId>/task/<taskName>/finished`   

Param: `userId: int`
Param: `taskName: string`
 
Response:
```json
true | false
```

### Firebase

#### Update Firebase Token
- [x] Implemented in Server
- [X] Implemented in App

Methods: `PUT`, URL: `/users/<userId>/fbtoken/<fbtoken>`

Param: `userId: int`
Param: `fbtoken: string`

### Phonenumber

#### Update Phonenumber
- [x] Implemented in Server
- [x] Implemented in App

Methods: `PUT`, URL: `/users/<userId>/phonenumber/<phonenumber>`   

Param: `userId: int`
Param: `phonenumber: string`

### Accesscode

#### Update Accesscode
- [x] Implemented in Server
- [x] Implemented in App

Methods: `PUT`, URL: `/users/<userId>/telegram-code/<code>`

Param: `userId: int`
Param: `code: string`
