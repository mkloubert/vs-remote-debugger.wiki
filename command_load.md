[[Home]] >> [[Commands|Home#commands]] >> load

## Syntax

```
load [$FILE]
```

## Description

Loads messages from a JSON file and appends them to the current list.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1 | $FILE | (Optional) The name of the target file. Otherwise the last saved file is tried to be loaded. |

## Examples

### Load from last file with automatically created filename

```
load
```

Possible output:

```
Loaded 2 entries from 'm:\VS Code\proj\vs-remote-debugger\sdk\php\vsrd_favs_1477956239813.json'
```

### Load using a relative path

```
load favs/my_last_dump.json
```

#### Remarks

The debugger uses the path from the `localSourceRoot` property of the `launch.json` file as base/root directory:

```json
{
    ///
    
    "configurations": [
        {
            "name": "Generic Remote Debugger",
            "type": "vs-remote-debugger",
            "request": "launch",
            
            ///
            
            "localSourceRoot": "${workspaceRoot}",
            
            ///
        }
    ]
}
```

Possible output:

```
Loaded 2 entries from 'm:\VS Code\proj\vs-remote-debugger\sdk\php\favs\my_last_dump.json'
```

### Load using an absolute path

```
load E:\\my_last_dump.json
```

Possible output:

```
Loaded 2 entries from 'e:\my_last_dump.json'
```
