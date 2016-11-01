[[Home]] >> [[Commands|Home#commands]] >> counter

## Syntax

```
counter [$VALUE] [pause]
```

## Description

Sets the counter value and disables "pause mode" by default.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1 | $VALUE | (Optional) The value to set. If not defined the value from `counter` property of `launch.json` file will be used. |
| 2 | `pause` | (Optional) If defined, the debugger will switch to "pause mode" after the counter as been activated, otherwise the debugger continues debugging |

## launch.json

You can define an initial counter value in the `counter` property of `launch.json` file:

```json
{
    ///
    
    "configurations": [
        {
            "name": "Generic Remote Debugger",
            "type": "vs-remote-debugger",
            "request": "launch",
            
            ///
            
            "counter": 100,
            
            ///
        }
    ]
}
```

**ATTENTION:** If defined, the counter will be started automatically when the debugger starts!

## Examples

### Set from launch.json and continue

```
counter
```

Possible output:

```
Enabled counter with 1000 and continued debugging
```

### Set and continue

```
counter 100
```

Output:

```
Enabled counter with 100 and continued debugging
```

### Set from launch.json and go to "pause mode"

```
counter pause
```

Possible output:

```
Enabled counter with 1234 and switch to 'pause' mode
```

### Set and go to "pause mode"

```
counter 20 pause
```

Output:

```
Enabled counter with 20 and switch to 'pause' mode
```

