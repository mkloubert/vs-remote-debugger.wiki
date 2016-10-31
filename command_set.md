[[Home]] >> [[Commands|Home#commands]] >> set

## Syntax

```
set $MESSAGE
```

## Description

Sets additional information like a "note" value for the current message.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1+ | $MESSAGE | the message to store |

## Remarks

You should always select the message you want to write a note to with commands like [[goto|command_goto]] before you use it.

## Example

```
set This is a test note
```

Output:

```
Set information for 1: This is a test note
```

### Remarks

The string now will be displayed when you use commands like [[list|command_favs]] or [[list|command_favs]], e.g.
