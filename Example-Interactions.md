#### Assumptions

- App is always online
- Storypoints with Tasks are only advanced, if Tasks are completed
- Tasks StoryPoint Associations are always hardcoded in `story.json`

### First Interaction

1. App install and open
2. FB Token generated and stored
3. User clicks "Register" Button
4. Toast: Request Contact, SMS Permission
6. Actual Permission Request
   1. If not granted: Goto 4
   2. Else: Api.Register(fbtoken)
      1. Store userid, telegramlink
      2. Get phonenumber from android, store and send it
      3. Open telegram link

### User reaches Storypoint with Tasks

1. Server sets User.Tasks = StoryPoint.Tasks
2. Server sends `executeTasks` via Firebase to App with Tasks
4. Notification is shown: "Rex send you new Tasks, open App pls"
5. App.UI.DisplayNewTasks -> ListView of Tasks
6. Server sends Bot looping messages

### User completes Task

1. App checks which DataType is needed
2. If Permissions for DataType is needed:
   1. Toast: Request Permission with given Excuse
   2. Request Permission
   3. If Denied, Task failed (Show Toast), show it as open again
3. Data gets fetched
4. Data is send to the Server and answer if Data is valid is requested
5. User gets an success message or how to improve in bot or app