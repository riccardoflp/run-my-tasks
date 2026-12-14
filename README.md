# Run My Tasks

A VS Code extension that gives you fast access to all workspace tasks and launch configurations via a status bar button, a keyboard shortcut, and a dedicated side panel with virtual groups.

## Features

**Status bar button** — a `▶ Tasks` button appears in the status bar. Click it to open a searchable picker with all tasks defined in the workspace (including tasks from extensions like npm, gulp, etc.) and the launch configurations of `launch.json`.

**Keyboard shortcut** — press `Ctrl+Shift+T` (or `Cmd+Shift+T` on macOS) to open the same picker from anywhere.

**Side panel** — a "Run My Tasks" view in the Activity Bar is split into four sections:

- **Running** — the tasks running, whoever started them, then the launch configurations being debugged, with their folder in a multi-root workspace. Each has its stop button, and **Stop All** in the title stops them all. It lists those of every project, also the ones the other sections hide, and its badge, on the Run My Tasks icon of the Activity Bar too, counts them.
- **Groups** — virtual groups you create to organize and batch-run tasks and launch configurations. Each group has inline **Run Group** and **Stop Group** buttons; right-click it to rename or delete it. Tasks within a group can be reordered with **Move Up** / **Move Down** (right-click menu) or by dragging. Groups themselves can also be reordered the same way. Groups belong to the git repository: every window opened on it, worktrees included, shows the same groups, while a folder outside git keeps its own; a multi-root workspace lists them by project (see below).
- **Tasks** — all workspace tasks listed by source (by folder first, in a multi-root workspace). Tasks show a green spinning indicator while running and have inline **Run Task** / **Stop Task** buttons. Right-click a task to add it to a group.
- **Launch Configurations** — the configurations and compounds of `launch.json`. They show the same indicator while a debug session is running and have inline **Start Debugging** / **Stop** buttons; right-click one to **Run Without Debugging** or to add it to a group.

Click a running task to focus the terminal it is running in, or a running launch configuration to show the Debug Console.

**Terminals in the editor** — the terminals of the tasks started from Run My Tasks can open in the editor area instead of the panel (`runMyTasks.terminalLocation`): each in its own split after the files you are working on, all together as tabs of one group next to the files, or as full tabs of the current group (`runMyTasks.editorTerminalLayout`); the splits and the group go to the right of the files or below them (`runMyTasks.editorTerminalPosition`). Right-click a task to **Run in Editor** or **Run in Panel**, whichever is not the default.

**Launch configurations in groups** — a group lists its tasks first, then its launch configurations, and **Run Group** starts them in that order: handy to start the servers and then attach the debugger. A compound counts as running while all its configurations are.

**Search** — the search button in the title of each section filters all the sections as you type; every word must appear in the name of the item or of its group (or source, or folder in a multi-root workspace). The **Clear Search** button shows everything again.

**Drag and drop** — drag a task from the **Tasks** view, or a launch configuration from the **Launch Configurations** view, onto a group header in the **Groups** view to add it to that group. Drag a task within the **Groups** view onto another task to reorder, or onto a different group header to move it; the same goes for launch configurations. Drag a group header onto another one to reorder the groups.

**Multi-root workspaces** — in a workspace opened from a `.code-workspace` file, or with several folders, every task and group tells where it comes from:

- The **Tasks** view lists the tasks by folder, then by source; the tasks of the `.code-workspace` file and the user tasks come last, under the name of the workspace file (e.g. `shop.code-workspace`) and **User**. The picker does the same in its separators (`api · npm`), and the search matches the folder names too. The **Launch Configurations** and **Running** views tell the folder next to each name.
- The **Groups** view shows one node per project, with the groups of that project: the same groups you see opening the project's repository on its own (the folders of one checkout of a repository make one project). A group of a project runs the tasks and launch configurations of that project, even when another folder has some with the same name. A worktree is a project of its own, with the groups of its repository: they run the tasks of the worktree. The **+** button on a project creates a group in it.
- The groups mixing the projects live under **Workspace**: their tasks keep the folder they come from, shown next to their name. Drag a task onto one of them, or pick it with **Add to Group**; a project's group takes only the tasks of that project (and those of no folder: the user tasks and the tasks of the `.code-workspace` file).
- The filter button in the title of the **Groups** and **Tasks** views, **Choose Projects...**, lists the repositories, their worktrees and the folders outside git: tick the ones to show (all of them, or none, to show every project). They stay shown, also the next time you open the workspace, until you choose again; the projects shown are named next to the title of the views. The **Workspace** groups are always shown.
- Until you choose, the **Groups** and **Tasks** views follow the **Repositories** view of Source Control: click a repository or a worktree there and only its project is shown, with the folders outside git. VS Code tells extensions only the repository clicked last, not the rows added with Ctrl+click: to see several, select them and pick **Show in Run My Tasks** on their context menu, which chooses their projects. The Source Control button of **Choose Projects...** goes back to following Source Control; turn `runMyTasks.followScmSelection` off to see every project until you choose.
- **Open tasks.json** / **Open launch.json** ask which folder's file to open.

**Import and export groups** — **Export Groups...** in the `...` menu of the **Groups** view saves the groups you pick (of one project at a time, in a multi-root workspace) to a JSON file; **Import Groups...** adds the groups of such a file to the ones you have, in another workspace or on another machine. For a group named as an existing one you choose whether to merge the two (adding the tasks and launch configurations it lacks), replace it or skip it. Groups refer to tasks and launch configurations by name: the import tells you which ones the workspace lacks.

The picker groups tasks by source (by folder first in a multi-root workspace; Workspace tasks first, then extension-contributed tasks in alphabetical order), lists the launch configurations last, and optionally shows the underlying shell command, npm script or debugger type as a detail line.

## Requirements

- VS Code 1.90.0 or later
- At least one task defined in `.vscode/tasks.json` or contributed by an installed extension, or a launch configuration in `.vscode/launch.json`

## Configuration

All settings are under the `runMyTasks` namespace and can be changed in **Settings** (`Ctrl+,`) by searching for "Run My Tasks".

| Setting | Type | Default | Description |
|---|---|---|---|
| `runMyTasks.statusBarAlignment` | `"left"` \| `"right"` | `"left"` | Side of the status bar where the Tasks button appears. Applied when the window is reloaded. |
| `runMyTasks.statusBarPriority` | `number` | `100` | Position priority within the chosen side. Higher numbers place the button further left on the Left side (VS Code default behavior). Applied when the window is reloaded. |
| `runMyTasks.followScmSelection` | `boolean` | `true` | In a multi-root workspace, show in the **Groups** and **Tasks** views only the project of the git repository or worktree clicked in the **Repositories** view of Source Control, until projects are chosen with **Choose Projects...** or **Show in Run My Tasks**. Projects outside a git repository and the **Workspace** groups are always shown, and so is everything when no repository is selected. |
| `runMyTasks.showTaskType` | `boolean` | `true` | Show the shell command or npm script (the debugger type for launch configurations) as a detail line below each name in the picker. Disable if you prefer a cleaner list. |
| `runMyTasks.terminalLocation` | `"panel"` \| `"editor"` | `"panel"` | Where the terminals of the tasks started from Run My Tasks (side panel, picker, **Run Group**) open. Tasks whose `presentation.reveal` is not `always` keep their terminal in the panel. |
| `runMyTasks.editorTerminalLayout` | `"split"` \| `"group"` \| `"tab"` | `"split"` | When the terminals open in the editor: `split` opens each one in its own editor group, after the files you are working on and the other terminals; `group` opens them all as tabs of one group next to the files; `tab` opens them as full tabs of the current group, without creating a new group, and so do the others when no file is open. |
| `runMyTasks.editorTerminalPosition` | `"right"` \| `"below"` | `"right"` | With the `split` and `group` layouts, whether the terminals open to the right of the files or below them. With `split` every terminal is split in this direction: `right` puts them all side by side, `below` stacks them all one under the other. |

### Example `settings.json`

```json
{
  "runMyTasks.statusBarAlignment": "right",
  "runMyTasks.statusBarPriority": 200,
  "runMyTasks.showTaskType": false,
  "runMyTasks.terminalLocation": "editor",
  "runMyTasks.editorTerminalLayout": "split",
  "runMyTasks.editorTerminalPosition": "below"
}
```

## Commands

| Command | Default keybinding | Description |
|---|---|---|
| `Run My Tasks: Run Task...` | `Ctrl+Shift+T` / `Cmd+Shift+T` | Open the task picker |
| `Run My Tasks: Search...` | — | Filter the side panel as you type |
| `Run My Tasks: Clear Search` | — | Remove the side panel filter |
| `Run My Tasks: Refresh` | — | Refresh the side panel task list |
| `Run My Tasks: Choose Projects...` | — | Pick the projects the **Groups** and **Tasks** views show, in a multi-root workspace |
| `Run My Tasks: Stop All` | — | Stop every task and debug session running |
| `Run My Tasks: Collapse All Groups` / `Expand All Groups` | — | Collapse or expand every group in the **Groups** view |
| `Run My Tasks: Collapse All Tasks` / `Expand All Tasks` | — | Collapse or expand every task source in the **Tasks** view |
| `Run My Tasks: Create Group` | — | Create a new virtual group (in the project you pick, in a multi-root workspace) |
| `Run My Tasks: Rename Group` | `F2` (when group focused) | Rename the selected group |
| `Run My Tasks: Delete Group` | — | Delete the selected group |
| `Run My Tasks: Add to Group` | — | Add a task or launch configuration to a group |
| `Run My Tasks: Remove from Group` | — | Remove a task or launch configuration from a group |
| `Run My Tasks: Run Group` | — | Run all tasks and launch configurations in the selected group |
| `Run My Tasks: Stop Group` | — | Stop all running tasks and debug sessions in the selected group |
| `Run My Tasks: Export Groups...` | — | Save the picked groups (of one project, in a multi-root workspace) to a JSON file |
| `Run My Tasks: Import Groups...` | — | Add the groups of an exported JSON file to the existing ones (of the project you pick, in a multi-root workspace) |
| `Run My Tasks: Open tasks.json` | — | Open the workspace `tasks.json` file (of the folder you pick, in a multi-root workspace) |
| `Run My Tasks: Open launch.json` | — | Open the workspace `launch.json` file (of the folder you pick, in a multi-root workspace) |

## License

MIT
