[[Home]] >> [[Commands|Home#commands]] >> remove

## Syntax

```
remove [$INDEXES]
```

## Description

Removes one or more entry from the list of favorites.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1+ | $INDEXES | (Optional) A list of one or more message indexes to remove |

## Examples

### Add current

```
remove
```

Possible output:

```
The following 1 favorites were remove: 1
```

### Remove 9th

```
remove 9
```

Possible output:

```
The following 1 favorites were removed: 9
```

### Remove 1 to 12

```
remove 1-12
```

Possible output:

```
The following 12 favorites were remove: 1,2,3,4,5,6,7,8,9,10,11,12
```

### Remove all from 3

```
remove 3-
```

Possible output:

```
The following 4 favorites were remove: 3,4,5,6
```

### Remove 9, 18-20 and 23979

```
remove 9,18-20,23979
```

Possible output:

```
The following 5 favorites were removed: 9,18,19,20,23979
```
