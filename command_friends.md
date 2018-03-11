[[Home]] >> [[Commands|Home#commands]] >> friends

## Syntax

```
friends
```

## Description

Displays a list of all friends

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

## Example

```
friends
```

Possible output:

```
#  Name    Address        
-  ------  -------------------
1  marcel  192.168.0.100:23979
2  yvonne  192.168.0.102:1781
3  tanja   192.168.0.101:5979
```