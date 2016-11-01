# vs-remote-debugger wiki

## Commands

### Display messages

| Name | Description |
| ---- | --------- |
| [[current|command_current]] | Displays index of current message. |
| [[list|command_list]] | Lists a number of messages. |
| [[new|command_new]] | Lists a number of messages beginning with the newest. |
| [[refresh|command_refresh]] | Refreshes the view. |

### Favorites

| Name | Description |
| ---- | --------- |
| [[add|command_add]] | Adds the current or specific messages as favorites. |
| [[all|command_all]] | Adds all messages as favorites. |
| [[favs|command_favs]] | Lists all favorites. |
| [[load|command_load]] | Loads messages from a JSON file and appends them to the current list. |
| [[none|command_none]] | Clears all favorites. |
| [[remove|command_remove]] | Removes one or more entry from the list of favorites. |
| [[save|command_save]] | Saves the favorites to a JSON file. |

### Help

| Name | Description |
| ---- | --------- |
| [[?|command_help_screen]] | Shows the help screen in debugger console. |
| [[help|command_help]] | Shows the wiki page of a command with detailed information. |

### Logging / notes

| Name | Description |
| ---- | --------- |
| [[history|command_history]] | Lists the logs of one or more message. |
| [[log|command_log]] | Adds a log message to the current message. |
| [[set|command_set]] |  Sets additional information like a "note" value for the current message. |
| [[unset|command_unset]] | Removes the additional information that is stored in one or more message. |

### "Pause mode"

| Name | Description |
| ---- | --------- |
| [[continue|command_continue]] | Continues debugging (leaves "pause mode"). |
| [[counter|command_counter]] | Sets the counter value and disables "pause mode" by default. |
| [[disable|command_disable]] | Disables the counter and disables "pause mode" by default. |
| [[pause|command_pause]] | Pauses debugging (drops incoming messages). |
| [[reset|command_reset]] | Resets the counter with the start value from the config and disables "pause mode" by default. |
| [[state|command_state]] | Displays the current "paused" state. |
| [[toggle|command_toggle]] | Toggles "paused" state. |

### Plugins

| Name | Description |
| ---- | --------- |
| [[exec|command_exec]] | Executes a command of a plugin. |
| [[plugins|command_plugins]] | Lists all loaded plugins. |

### Search

| Name | Description |
| ---- | --------- |
| [[find|command_find]] | Starts a search for an expression inside the "Debugger" variables. |
| [[next|command_next]] | Continues a "Debugger" variable search. |
| [[regex|command_regex]] | Starts a search inside the "Debugger" variables by using a regular expression. |
| [[search|command_search]] | Alias for "find" command. |

### Select messages

| Name | Description |
| ---- | --------- |
| [[+|command_next_message]] | Jumps to next message. |
| [[-|command_prev_message]] | Jumps to previous message. |
| [[first|command_first]] | Jumps to first message. |
| [[goto|command_goto]] | Goes to a specific message. |
| [[last|command_last]] | Jumps to last message. |

### Share / send messages

| Name | Description |
| ---- | --------- |
| [[friends|command_friends]] | Displays the list of friends from the config. |
| [[send|command_send]] | Sends the current favorites to a remote machine. |
| [[share|command_share]] | Sends the current favorites to one or more friend. |

### Update message list

| Name | Description |
| ---- | --------- |
| [[clear|command_clear]] | Removes all messages and favorites. |
| [[sort|command_sort]] | Sorts all messages by timestamp. |
| [[trim|command_trim]] | Removes all messages that are NOT marked as "favorites". |

### Others

| Name | Description |
| ---- | --------- |
| [[debug|command_debug]] | Runs debugger itself in "debug mode". |
| [[donate|command_donate]] | If you like that extension, you can send me a donation via PayPal :-) |
| [[github|command_github]] | Opens the project page on GitHub. |
| [[issues|command_issues]] | Opens the "issues" page of the project on GitHub. |
| [[me|command_me]] | Lists all network interfaces of running local machine. |
| [[nodebug|command_nodebug]] | Stops running debugger itself in "debug mode". |
| [[twitter|command_twitter]] | Opens my twitter page. |
| [[wait|command_wait]] | Starts waiting for new incoming message(s). |
