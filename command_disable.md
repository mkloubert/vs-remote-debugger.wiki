[[Home]] >> [[Commands|Home#commands]] >> disable

## Syntax

```
disable [pause]
```

## Description

Disables the counter and disables "pause mode" by default.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1 | `pause` | (Optional) If defined, the debugger will switch to "pause mode" after the counter as been resetted, otherwise the debugger continues debugging |

## Examples

### Disable and continue

```
disable
```

Output:

```
Disabled counter and continued debugging
```

### Disable and go to "pause mode"

```
disable pause
```

Output:

```
Disabled counter and switch to 'pause' mode
```
