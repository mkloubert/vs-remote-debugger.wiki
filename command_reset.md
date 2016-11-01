[[Home]] >> [[Commands|Home#commands]] >> reset

## Syntax

```
reset [pause]
```

## Description

Resets the counter with the start value from the config and disables "pause mode" by default.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1 | `pause` | (Optional) If defined, the debugger will switch to "pause mode" after the counter as been resetted, otherwise the debugger continues debugging |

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
            
            "counter": 300,
            
            ///
        }
    ]
}
```

**ATTENTION:** If defined, the counter will be started automatically when the debugger starts!

## Examples

### Reset and continue

```
reset
```

Possible output:

```
Reset counter to 300 and continued debugging
```

### Reset and go to "pause mode"

```
reset pause
```

Possible output:

```
Reset counter to 300 and switch to 'pause' mode
```
