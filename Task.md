A task is a gameobject which can be assigned to a user, dependent on a storypoint.
## Server-side definition
It's definition in `story.json` looks like this:
``` json
"taskname": {
    "description": string,
    "datatype": datatype_name,
    "permission_explanation": string,
    "incomplete_message": [string],
    "validation_method": method_name
}
```
- The `incomplete_message` is used by the bot to loop the user at the current `storypoint` until the task is complete.
- `validation_method` is used to check if the task is finished and should be a method in `story.py` and said implementation should return a bool on call

## App-side API
The app-side task API consists of 4 attributes (plus some internal ones):

```json
{
    "name": string,
    "description": string,
    "datatype": string,
    "permissionExplanation": string,
    "finished": boolean
}
```

The purpose of tasks is to get the user to give us permissions in the app.
When a user reaches a story point with a task, the task will be added to the database and sent to the app.
As long as the task isn't completed, the user cannot progress the story. To complete the task, the user has to do the required action (e.g. go to a location) and then press the task, which will lead to the app asking for permission to access e.g. gps, sending the requested datatype and then asking the server if the task is finished.