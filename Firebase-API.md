# Firebase API

### New Clue
Shows a Notification for the new Clue. Will not store it, since `getClues` will be called by the App on start anyway.   
URL: `https://us-central1-detectivegame-1053a.cloudfunctions.net/newClue?token=<token>`    
Param: `token` (string)    
Body (`application/json`):
``` json
Clue
```

### New Tasks
Deletes all old Tasks, sets these as the new Tasks.
The App will show a Notification immediately.   
URL: `https://us-central1-detectivegame-1053a.cloudfunctions.net/newTasks?token=<token>`     
Param: `token` (string)   
Body (`application/json`):
``` json
[Task]
```