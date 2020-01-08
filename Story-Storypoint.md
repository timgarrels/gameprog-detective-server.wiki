The story of our game is organized in storypoints.
Each user is exactly at one storypoint at a time.
A storypoint consists of
1. `storypoint_id: int`
2. `description: [string]`
3. `paths: {string: storypoint_id}`
4. `tasks: [task_id] (can be empty)`
5. `loop_message: string (optional, necessary if tasks is not empty)`

The description is a list of messages send by the bot to the user to tell the story. The paths map certain replies the user can give to storypoint the user will be taken by answering said reply. For example:
```
storypoint(1, "Start point", {"left": 2, "right": 3}, [])
storypoint(2, "Left point", {"back": 1}, [])
storypoint(3, "Right point", {"back": 1}, [])
```

A initial storypoint is assigned on user creation.

If a storypoints `tasks` list is not empty, the bot will reply the loop_message on all replies the user gives until the task is completed (the loop).

Note: Dynamic Storypoint linking is not possible with this specification