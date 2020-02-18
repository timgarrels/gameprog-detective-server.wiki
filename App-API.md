### User

#### Reset user
Resets all game progress of a user (but not collected data)
URL: `/user/<user_id>/reset`  
Response:
``` json
User was reset
```

#### Create user
- [x] Implemented in Server
- [x] Implemented in App

Creates a new unique user in the DB and returns the userId

URL: `/user/create`    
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

URL: `/user/<userId>`  
Param: `userId: int`    
Response:
```json
{
    "registerURL": string,
    "userId": int
}
```

#### Register telegram handle for user
- [x] Implemented in Server
- [x] Implemented in Bot

Creates the association between userId and a Telegram account. Last part of the register handshake

URL: `/user/register?telegramHandle=<telegramHandle>&telegramStartToken=<telegramStartToken>`  
Param: `telegramHandle: string`  
Param: `telegramStartToken: string`  
Response: `Status(200)` if successful, `Status(400)` else-wise

#### List all existing userIds
- [x] Implemented in Server

URL: `/user/all`  
Response:
```json
{
    "userIds": [int]
}
```

### Spied User Data

#### Post spied User Data
- [x] Implemented in Server

Post json data about a user
URL: `user/<userId>/data/<datatype>` 
Param: `userId: int`  
Param: `datatype: string`  

Expects an array of datatypes as json.  
Response:  
`Added {} new entries to db".format(amount of added data)), 200`


#### Get spied User Data
- [x] Implemented in Server

Get json data about a user
URL: `user/<userId>/data/<datatype>`  
Param: `userId: int`  
Param: `datatype: string`  
Response: 
```json
[{Dict representing the datatype}]
```
if successful,  
`Status(400)` else-wise

### List Clues
- [ ] Implemented in Server
- [ ] Implemented in App

Returns discovered clues for the given userId

URL: `/user/<userId>/clues`  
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
- [ ] Implemented in Server
- [X] Implemented in App

URL: `/user/<userId>/tasks`   
Param: `userId: int`  
Response:
```json
[Task]
```

#### Is Task finished
- [ ] Implemented in Server
- [X] Implemented in App

URL: `/user/<userId>/task/<taskId>/finished`   
Param: `userId: int`  
Param: `taskId: int`   
Response:
```json
"true" | "false"
```

### Firebase

#### Update Firebase Token
- [ ] Implemented in Server
- [X] Implemented in App

URL: `/user/<userId>/fbtoken/<fbtoken>`   
Param: `userId: int`  
Param: `fbtoken: string`  

