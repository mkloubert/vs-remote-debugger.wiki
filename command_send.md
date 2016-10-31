[[Home]] >> [[Commands|Home#commands]] >> send

## Syntax

```
send $ADDRESS [$PORT]
```

## Description

Sends the current list of favorites to one or more other debugger instance.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1 | $ADDRESS | The address of the remote debugger instance |
| 2 | $PORT | (Optional) The TCP port of the remote debugger instance. Default: `5979` |

## Remarks

**ATTENTION:** The remote machines MUST NOT be in "pause mode" otherwise all messages will be dropped there!

## Examples

### Send to 192.168.0.101:5979

```
send 192.168.0.101
```

Output:

```
Send favorites to '192.168.0.101:5979'
```

### Send to 192.168.0.102:1781

```
send 192.168.0.102 1781
```

Output:

```
Send favorites to '192.168.0.102:1781'
```