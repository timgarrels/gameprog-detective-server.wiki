The story of our game is organized in storypoints.
Each user is exactly at one storypoint at a time.
A storypoint consists of
1. `name: string (unique)`
2. `description: [string]`
3. `paths: {string: storypoint_name}`
4. `tasks: [task_name] (can be empty)`
5. `actions: [action_name] (can be empty)`

The description is a list of messages send by the bot to the user to tell the story. The paths map certain replies the user can give to storypoint the user will be taken by answering said reply. For example see this snippet of `story.json`:
``` json
"observe_or_arrest": {
    "description": [
        "Das sind wunderbare Neuigkeiten, ich bin stolz auf Sie!",
        "Was denken Sie, sollten wir die Verdächtige Person zunächst beobachten, oder direkt verhaften?"
    ],
    "paths": {
        "Sofort verhaften, der Fall ist klar wir sollten keine Zeit verlieren": "arrest_suspect",
        "Wir sollten nicht voreilig handeln, ich würde sie gerne noch etwas beobachten": "observe_suspect"
    }
},
```

A initial storypoint is assigned on user creation.

If a storypoint's `tasks` list contains incomplete tasks, the bot will reply a `incomplete_message` stored in such a task object on each reply the user gives (the loop). See [Task](https://github.com/EatingBacon/gameprog-detective-server/wiki/Task)

Note: Dynamic Storypoint linking is not possible with this specification