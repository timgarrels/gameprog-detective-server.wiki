A task is a gameobject which can be assigned to a user, dependent on a storypoint.
A task consists of 4 attributes:

1. `name: string (unique)`
2. `description: string`
3. `datatype: string`
4. `incomplete_message: [string]`
5. `validation_method: string`

All tasks (completed and pending ones) will be provided by the server on an endpoint. The app will fetch tasks and display them.  
The user than has to complete the tasks to proceed in the story (cause any uncompleted task will make him get stuck in a story loop).  
The purpose of a task is therefore to get the user to create real data about him. For example a task "Go to the school" would make the user create real location data of his smartphone at the school in order to complete the task.
This also has the affect of the user granting the app data access permission, as we need the permission to check task completion.  
Thus the task also is a way for us to widen privileges and steal background data.

The `incomplete_message` is used by the bot to loop the user at the current `storypoint` until the task is complete.

`validation_method` should be a field in `story.py task_validation_lookup` and implemented as a method in `story.py` and said implementaion should return a bool on call