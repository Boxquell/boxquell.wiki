# Tasks

Give an installed agent a task to work through in the background, without a terminal.

```sh
boxquell task mybox "add tests for the parser and make them pass" --snapshot
boxquell task mybox                      # the tasks of the sandbox
boxquell task mybox --log t1795464465    # what a task printed
```

A task runs an installed agent in the project folder until it is done. You get a notification when it is over. In the app, each sandbox has a **Tasks** tab with the log of each task.

## Options

| Option | Meaning |
|---|---|
| `--agent <AGENT>` | The agent, when more than one that can take tasks is installed |
| `--snapshot` | Take a snapshot of the sandbox first, to go back to |
| `--log <ID>` | Print the log of this task instead |
| `--stop <ID>` | Stop this running task instead |
| `--wait` | Wait for the task to end and print its log |

Without a prompt, `boxquell task mybox` lists the tasks of the sandbox.

## What holds the agent

> [!WARNING]
> The agent is not asked before it changes files or runs commands. The sandbox, its network rules and its data limits are what hold it. See [[Network]].

The snapshot saves the sandbox's disk. The project folder is not part of a snapshot, so keep it under version control. Or use [[Review Mode]], where the agent works on a copy. See [[Snapshots and Templates]].

## Which agents can take tasks

An agent recipe names the command that works through a task with `task`. See [[Writing Recipes]].

Next: [[Review Mode]] | [[Snapshots and Templates]] | [[Software]]
