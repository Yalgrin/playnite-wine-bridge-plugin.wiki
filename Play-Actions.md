## Overview

You can add custom play actions to be able to technically launch any game/application from Playnite.

<details>
<summary><b>Example - context menu</b></summary>

![Context menu](assets/playActionsContextMenu.png "Context menu")

</details>

## Play actions for supported launchers

The easiest way to add play actions for the supported launchers is to use **Add &lt;launcher&gt; installed game action**
which will display a search window with all installed games from the selected launcher. Steam game list will also
include Non-Steam games.

<details>
<summary><b>Example - Steam search view</b></summary>

![Search view](assets/playActionsSelectMenu.png "Search view")

</details>

Alternatively, you can use **Add &lt;launcher&gt; custom game action** which requires you to manually put in the game ID
of the
selected launcher. You can usually find the game ID by creating a desktop shortcut for the desired game and looking at
its properties.

## Custom play actions

If you want to run any other game, you can use custom play actions. Firstly, you need to find a terminal command that
will launch the game. Run the command in the
terminal and determine whether it waits for the game to close or not.

If the command doesn't immediately close and waits for the game to shutdown, follow the **Synchronous commands**
section. Otherwise, go to the **Asynchronous commands** section.

### Synchronous commands

Use **Add custom Linux action** option and enter your command. The game should now launch with the command you provided.

### Asynchronous commands

You additionally need to find a **Tracking expression** that will be used to determine whether the game is running or
not. The script uses `pgrep` to find the exact
process(es) it needs to track, so you want to use the same format. One way to do it is to run the following commands:

```shell
ps -aux
```

and manually search for the process name. Use `grep` to narrow down the results.

```shell
ps -aux | grep "<search term>"
```

Make sure the search term finds only the game and not any other processes. It's worth mentioning that `pgrep` is case
sensitive, so pay attention when choosing the proper search term. Once you're done, write down the final expression.

Use **Add custom async Linux action** option then enter you command and the tracking expression. The game should now
launch with the command you provided.