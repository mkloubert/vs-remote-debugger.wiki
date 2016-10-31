[[Home]] >> [[Commands|Home#commands]] >> save

## Syntax

```
save [$FILE]
```

## Description

Saves the favorites to a JSON file.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1 | $FILE | (Optional) The name of the target file. Otherwise a file path is generated automatically. |

## Remarks

The format of auto generated file names can be defined in the `filenameFormat` property of the `launch.json` file:

```json
{
    ///
    
    "configurations": [
        {
            "name": "Generic Remote Debugger",
            "type": "vs-remote-debugger",
            "request": "launch",
            
            ///
            
            "filenameFormat": "favs_${year}${month}${day}${hours}${minutes}${seconds}${timezone}_${rand}",
            
            ///
        }
    ]
}
```

The following placeholders are supported:


| Placeholder | Description |
| ---- | --------- |
| `$day` | The day between `01` and `31`. |
| `$hours` | The hours between `00` and `23`. |
| `$minutes` | The minutes between `00` and `59`. |
| `$month` | The month between `01` and `12`. |
| `$rand` | The random number between `0` and `597923979`. |
| `$seconds` | The seconds between `00` and `59`. |
| `$timestamp` | The UNIX timestamp. |
| `$timezone` | The timezone offset in minutes. |
| `$year` | The year like `2016`. |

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
