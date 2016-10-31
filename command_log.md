[[Home]] >> [[Commands|Home#commands]] >> log

## Syntax

```
log $MESSAGE
```

## Description

Adds a log message to the current message.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1 | $MESSAGE | The new log message to add |

## Remarks

You should always select the message you want to write a log for with commands like [[goto|command_goto]], before you use it.

## Example

```
log This is a test log
```

Possible output:

```
Add log for 1
```

### Remarks

The log message now will be displayed when you use commands the [[history|command_history]] command.
