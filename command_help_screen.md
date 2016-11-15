[[Home]] >> [[Commands|Home#commands]] >> ?

## Syntax

```
?
```

## Description

Shows the help screen in debugger console.

## Example

```
?
```

Output:

```
 Command                                        | Description
------------------------------------------------|-----------------------------------------------------------------------------------
 ?                                              | Shows that help screen
 +                                              | Goes to next entry
 -                                              | Goes to previous entry
 about                                          | Displays information about the plugin and the author
 add [$INDEXES]                                 | Adds the current or specific entries as favorites
 body [ascii|base64|hex|json|raw|string|utf16]  | Displays the body of the request
 all                                            | Adds all entries as favorites
 clear                                          | Removes all loaded entries and favorites
 continue                                       | Continues debugging
 counter [$VALUE] [pause]                       | Sets the counter value and disables "pause mode" by default
 current                                        | Displays current index
 debug                                          | Runs debugger itself in "debug mode"
 disable [pause]                                | Disables the counter and disables "pause mode" by default
 donate                                         | If you like that extension, you can send me a donation via PayPal :-)
 exec $COMMAND [$ARGS]                          | Executes a command of a plugin
 favs                                           | Lists all favorites
 find [$EXPR]                                   | Starts a search for an expression inside the "Debugger" variables
 first                                          | Jumps to first item
 friends                                        | Displays the list of friends
 github                                         | Opens the project page on GitHub
 goto $INDEX                                    | Goes to a specific entry (beginning at 1)
 help [$COMMANDS]                               | Opens the wiki page of one or more command with details information
 history [$INDEXES]                             | Lists the logs of one or more entry
 issues                                         | Opens the "issues" page of the project on GitHub
 last                                           | Jumps to last entry
 list [$ITEMS_TO_SKIP] [$ITEMS_TO_DISPLAY]      | Lists a number of entries
 load [$FILE]                                   | Loads entries from a local JSON file
 log $MESSAGE                                   | Adds a log message to the current entry
 me                                             | Lists all network interfaces of that machine
 new [$ITEMS_TO_SKIP] [$ITEMS_TO_DISPLAY]       | Lists a number of entries (backward)
 next                                           | Continues a "Debugger" variable search
 nodebug                                        | Stops running debugger itself in "debug mode"
 none                                           | Clears all favorites
 pause                                          | Pauses debugging (skips incoming messages)
 plugins                                        | Lists all loaded plugins
 refresh                                        | Refreshes the view
 regex $PATTERN                                 | Starts a search inside the "Debugger" variables by using a regular expression
 remove [$INDEXES]                              | Removes one or more entry from the list of favorites
 request                                        | Shows information about the underlying request
 reset [pause]                                  | Resets the counter with the start value from the debugger config
                                                | and disables "pause mode" by default
 save [$FILE]                                   | Saves the favorites to a local JSON file
 search [$EXPR]                                 | Alias for "find" command
 send $ADDR [$PORT]                             | Sends your favorites to a remote machine
 set $TEXT                                      | Sets additional information like a "note" value for the current entry
 share [$FRIENDS]*                              | Sends your favorites to one or more friend
 sort                                           | Sorts all entries by timestamp
 state                                          | Displays the current debugger state
 toggle                                         | Toggles "paused" state
 trim                                           | Removes all entries that are NOT marked as "favorites"
 twitter                                        | Opens my twitter page
 unset [$INDEXES]                               | Removes the additional information that is stored in one or more entry
```
