# API

### User API

Creates a new unique user

URL: `/user/create`  
Response: `userID (ObjectId)`

Lists all data available for a user

URL: `/user/<userId>`  
Response: `jsonArray containing {_id: {$oid: <actual_id>}} values`

List all existing users

URL: `/user/all`  
Response: `Json Dict`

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