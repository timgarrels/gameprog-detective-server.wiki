### API
A task is a gameobject which can be assigned to a user, dependent on a storypoint.
A task consists of 5 attributes (plus some internal ones):

```json
{
    "name": string,
    "description": string,
    "datatype": string,
    "fulfillButtonText": string,
    "permissionExplanation": string
}
```

The purpose of tasks is to get the user to give us persmissions in the app.
Wenn a user enters a story point with a task, it will be added to the database and sent to the app.
As long as the task isn't completed, the user cannot progress the story. To complete the task, the user has to do the required action (e.g. go to a location) and then press the complete button, which will lead to the app asking for persmission to access e.g. gps, sending the requested datatype and then asking the server if the task is finished.

### internal
A task internally has two additional fields:
- The `incomplete_message` is used by the bot to loop the user at the current `storypoint` until the task is complete.
- `validation_method` is used to check if the task is finished and should be a method in `story.py` and said implementaion should return a bool on call