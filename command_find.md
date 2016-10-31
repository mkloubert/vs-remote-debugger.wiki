[[Home]] >> [[Commands|Home#commands]] >> find

## Syntax

```
find $EXPR
```

## Description

Starts a search for an expression inside the "Debugger" variables.

| # | Name | Description |
| ---- | ---- | --------- |
| 1+ | $EXPR | One or more string to search for, separated by spaces |

## Remarks

To display the next matching message, use [[next|command_next]] command.

## Example

```
find tanja kloubert
```

Possible output:

```
Found 2 variables in entry 2: $MK,$TM
```
