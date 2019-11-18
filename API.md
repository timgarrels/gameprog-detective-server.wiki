# API

### User

#### Create user
- [x] Implemented in Server
- [x] Implemented in App

Creates a new unique user in the DB and returns the userId

URL: `/user/create`  
Response:
```json
{
    "userId": int
}
```

#### List user data
- [x] Implemented in Server

Lists all data available for a user (currently only the userId)

URL: `/user/<userId>`  
Response:
```json
{
    "telegramHandle": string,
    "userId": int
}
```

#### Register telegram handle for user
- [x] Implemented in Server
- [x] Implemented in Bot

Creates the association between userId and a Telegram account. Last part of the register handshake

URL: `/user/<user_id>/register/<telegram_handle>`  
Response: `Status(200)` if successful, `Status(400)` else-wise

#### List all existing userIds
- [ ] Implemented in Server

URL: `/user/all`  
Response:
```json
{
    "userIds": [int]
}
```

### Spied User Data

#### Post spied User Data
Post json data about a user
URL: `POST`: `user/<user_id>/data'
Body:
```json
{
    "origin": "app" || "bot",
    "data": {
        "contacts"?: [{
            "firstname": string,
            "lastname": string}]
    }
}
Response: `Status(200)` is successful, `Status(400)` else-wise

#### Get spied User Data

Get json data about a user
URL: `user/<user_id>/data/<datatype>'
Response: 
```json
[{Dict representing the datatype}]
``` if successful,  
`Status(400)` else-wise

### List Clues

Returns the discovered clues (with only the key) for the user with the given id

URL: `/user/{userid}/list-clues`  
Param `userid (Base64String)`: The user to fetch for  
Response: `clues (Clue[])`

### List Personalized Clues

Returns the discovered personalized clues (key + display text) for the user with the given id

URL: `user/{userid}/list-personalized-clues`  
Param `userid (Base64String)`: The user to fetch for  
Response: `clues (PersonalizedClue[])`

### Get Personalization for a Clue

Return the personialized clue from a key

URL: `user/{userid}/personalized-clue/{clue}`  
Param `userid (Base64String)`: The user to fetch for  
Param `clue (Clue)`: The clue to fetch the personalization for  
Response: `clue (PersonalizedClue)`

# Datatypes

Datatypes are encoded as JSON

### Clue

- `key (Base64String)`

### PersonalizedClue

- `key (Base64String)`
- `text (Base64String)`