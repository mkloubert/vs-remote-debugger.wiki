[[Home]] >> [[Commands|Home#commands]] >> history

## Syntax

```
history [$INDEXES]
```

## Description

Lists the logs of one or more message.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1+ | $INDEXES | (Optional) A list of one or more message indexes to display |

## Examples

### List current

```
history
```

Possible output:

```
[1] /test.php (31)
    #1 [2016-10-30 15:00:56] - mkloubert
       This is a log message for entry nr. 1
    #2 [2016-10-30 15:01:00] - mkloubert
       This is a 2nd log message for entry one
```

### List 1000th

```
history 1000
```

Possible output:

```
[1000] /test.php (31)
       #1 [2016-10-30 15:00:56] - mkloubert
          This is a log message for entry nr. 1000
```

### List 1 to 2

```
history 1-2
```

Possible output:

```
[1] /test.php (31)
    #1 [2016-10-30 15:00:56] - mkloubert
       This is a log message for entry nr. 1
    #2 [2016-10-30 15:01:00] - mkloubert
       This is a 2nd log message for entry one
[2] /test.php (35)
    #1 [2016-10-30 16:01:00] - mkloubert
       This is a log message for entry two
```

### List from 10 to end

```
history 10-
```

Possible output:

```
[10] /test.php (31)
     #1 [2016-10-30 15:00:56] - mkloubert
        This is a log message for entry nr. 10
     #2 [2016-10-30 15:01:00] - mkloubert
        This is a 2nd log message for entry ten
[11] /test.php (35)
     #1 [2016-10-30 16:01:00] - mkloubert
        This is a log message for entry eleven
```

### List 12, 6 to 8 and 2

```
history 12,6-8,2
```

Possible output:

```
[12] /test.php (31)
[6] /test.php (35)
    #1 [2016-10-30 16:01:00] - mkloubert
       This is a log message for entry six
[7] /test.php (31)
[8] /test.php (35)
[2] /test.php (36)
    #1 [2016-10-30 17:01:00] - mkloubert
       This is a log message for entry number two
```
