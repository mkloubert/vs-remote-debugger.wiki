[[Home]] >> [[Commands|Home#commands]] >> add

## Syntax

```
add [$INDEXES]
```

## Description

Adds the current or specific messages as favorites.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1+ | $INDEXES | (Optional) A list of one or more message indexes to add |

## Examples

### Add current

```
add
```

Possible output:

```
The following 1 favorites were added: 1
```

### add 59th

```
add 59
```

Possible utput:

```
The following 1 favorites were added: 59
```

### add 1 to 12

```
add 1-12
```

Possible output:

```
The following 12 favorites were added: 1,2,3,4,5,6,7,8,9,10,11,12
```

### add all from 3

```
add 3-
```

Possible output:

```
The following 4 favorites were added: 3,4,5,6
```

### add 9, 18-20 and 23979

```
add 9, 18-20 and 23979
```

Possible output:

```
The following 5 favorites were added: 9,18,20,23979
```
