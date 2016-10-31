[[Home]] >> [[Commands|Home#commands]] >> share

## Syntax

```
share [$FRIENDS]*
```

## Description

Sends the current list of favorites to one or more friend with running debugger instance.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1+ | $FRIENDS | (Optional) The list of friend names as defined in the `launch.json` file, separated by spaces |

## Remarks

**ATTENTION:** The remote machines MUST NOT be in "pause mode" otherwise all messages will be dropped there!

## launch.json

```json
{
    ///

    "configurations": [
        {
            "name": "Generic Remote Debugger",
            "type": "vs-remote-debugger",
            "request": "launch",
            
            ///

            "friends": [
                "192.168.0.100:23979=marcel",
                "192.168.0.102:1781=yvonne",
                "192.168.0.101:5979=tanja"
           ],
            
            ///
        }
    ]
}
```

Each entry in the `friends` property has the following format:

```
$REMOTE_ADRESS:$REMOTE_PORT[=$NAME]
```

| Argument | Description |
| ---- | --------- |
| $REMOTE_ADRESS | The address of the friend's _VS Code_ debugger instance |
| $REMOTE_PORT | The TCP port of the friend's _VS Code_ debugger instance |
| $NAME | (Optional) The self defined name of the friend |

## Examples

### Send to all friends

```
share
```

Possible output:

```
Send favorites to 'marcel' (192.168.0.100:23979)
Send favorites to 'yvonne' (192.168.0.102:1781)
Send favorites to 'tanja' (192.168.0.101:5979)
```

### Send to 'marcel'

```
share marcel
```

Possible output:

```
Send favorites to 'marcel' (192.168.0.100:23979)
```

### Send to 'yvonne' and 'tanja'

```
share yvonne tanja
```

Possible output:

```
Send favorites to 'yvonne' (192.168.0.102:1781)
Send favorites to 'tanja' (192.168.0.101:5979)
```