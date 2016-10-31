[[Home]] >> [[Commands|Home#commands]] >> unset

## Syntax

```
unset [$INDEXES]
```

## Description

Removes the additional information that is stored in one or more message.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1+ | $INDEXES | (Optional) A list of one or more message indexes to unset |

## Examples

### Unset current

```
unset
```

Possible output:

```
The following 1 entries were unset: 1
```

### Unset 5979th

```
unset 5979
```

Possible output:

```
The following 1 entries were unset: 5979
```

### Unset 1 to 2

```
unset 1-2
```

Possible output:

```
The following 2 entries were unset: 1,2
```

### Unset all from 10

```
unset 10-
```

Possible output:

```
The following 3 entries were unset: 10,11,12
```

### Unset 12, 6 to 8 and 2

```
unset 12,6-8,2
```

Possible output:

```
The following 5 entries were unset: 12,6,7,8,2
```
