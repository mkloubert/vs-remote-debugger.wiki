[[Home]] >> [[Commands|Home#commands]] >> regex

## Syntax

```
regex $PATTERN
```

## Description

Starts a search inside the "Debugger" variables by using a regular expression.

| # | Name | Description |
| ---- | ---- | --------- |
| 1 | $PATTERN | The pattern to use |

## Remarks

To display the next matching message, use [[next|command_next]] command.

## Example

```
regex (2016\-01\-)
```

Possible output:

```
Found 1 variables in entry 2: $A
```
