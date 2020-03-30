# Firebase API

[Firebase Code](https://gist.github.com/Paulpanther/b1c5c69e4f769be6fb5794ca6481657b)

### New Tasks
Deletes all old Tasks, sets these as the new Tasks.
The App will show a Notification immediately.   
URL: `https://us-central1-detectivegame-1053a.cloudfunctions.net/newTasks?token=<token>`     
Param: `token` (string)   
Body (`application/json`):
``` json
[Task]
```

### Get Telegram Access Code
Tells the App to fetch the Telegram Access Code from its most recent SMS.
The App will Response at the `telegramCode` Endpoint.   
URL: `https://us-central1-detectivegame-1053a.cloudfunctions.net/getTelegramCode?token=<token>`  
Body: Empty