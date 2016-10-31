[[Home]] >> [[Commands|Home#commands]] >> help

## Syntax

```
help [$COMMANDS]*
```

## Description

Opens the wiki pages of one or more commands with details information.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1+ | [$COMMANDS]* | (Optional) The name of one or more command separated by spaces. |

## Example

### Show home page of wiki

```
help
```

Output:

```
Opening wiki page with all commands: https://github.com/mkloubert/vs-remote-debugger/wiki#commands
```

### Open wiki page for 'share'

```
help share
```

Output:

```
Opening wiki page of command 'share': https://github.com/mkloubert/vs-remote-debugger/wiki/command_share
```

### Open wiki pages for 'find', 'regex' and 'next'

```
help find regex next
```

Output:

```
Opening wiki page of command 'find ': https://github.com/mkloubert/vs-remote-debugger/wiki/command_find 
Opening wiki page of command 'regex': https://github.com/mkloubert/vs-remote-debugger/wiki/command_regex
Opening wiki page of command 'next': https://github.com/mkloubert/vs-remote-debugger/wiki/command_next
```
