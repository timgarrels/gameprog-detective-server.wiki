The API provided by the server for debugging purposes

### User information

#### List all existing users

Methods: `GET`, URL: `/users`

Response:
```json
[user]
```

#### show user

Methods: `GET`, URL: `/users/<user_id>`

Response:
```json
{
  "currentStoryPoint": string,
  "firebaseToken": string,
  "firstname": string,
  "handle": string,
  "phonenumber": string,
  "token": string,
  "userId": int
}
```

#### reset user
- [x] Implemented in Server

Methods: `PATCH`, URL: `/users/<user_id>/reset`

#### get current story point
Methods: `GET`, URL: `/users/<user_id>/story/current-story-point`

#### set current story point
Methods: `PUT`, URL: `/users/<user_id>/story/current-story-point`

param `set: string`

#### reset story
Methods: `PUT`, URL: `/users/<user_id>/story/reset`
shortcut for setting the story point to start

#### show datatypes for stolen data
Methods: `GET`, URL: `/datatypes`

#### Get spied User Data

Get spied data about a user

Methods: `GET`, URL: `users/<userId>/data/<datatype>` 
 
Param: `userId: int`  
Param: `datatype: string`  
Response: 
```json
[{Dict representing the datatype}]
```

#### List Tasks
- [x] Implemented in Server
- [X] Implemented in App

Methods: `GET`, URL: `/users/<userId>/tasks`

Param: `userId: int`

Response:
```json
[Task]
```