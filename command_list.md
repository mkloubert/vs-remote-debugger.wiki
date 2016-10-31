[[Home]] >> [[Commands|Home#commands]] >> list

## Syntax

```
list [$ITEMS_TO_SKIP] [$ITEMS_TO_DISPLAY]
```

## Description

Lists a number of messages.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1 | $ITEMS_TO_SKIP | (Optional) Number of items to skip (default: `0`) |
| 2 | $ITEMS_TO_DISPLAY | (Optional) Number of items to display (default: `50`) |

## Examples

### List first 50 messages

```
list
```

Possible output:

```
Total number of entries: 12
[1] /test.php (31)
    From:  '::ffff:127.0.0.1:56843' (2016-10-30 14:29:40)
[2] /test.php (35)
    From:  '::ffff:127.0.0.1:56844' (2016-10-30 14:29:40)
[3] /test.php (31)
    From:  '::ffff:127.0.0.1:56847' (2016-10-30 14:29:41)
[4] /test.php (35)
    From:  '::ffff:127.0.0.1:56848' (2016-10-30 14:29:41)
[5] /test.php (31)
    From:  '::ffff:127.0.0.1:56850' (2016-10-30 14:29:42)
[6] /test.php (35)
    From:  '::ffff:127.0.0.1:56851' (2016-10-30 14:29:42)
[7] /test.php (31)
    From:  '::ffff:127.0.0.1:56853' (2016-10-30 14:29:43)
[8] /test.php (35)
    From:  '::ffff:127.0.0.1:56854' (2016-10-30 14:29:43)
[9] /test.php (31)
    From:  '::ffff:127.0.0.1:56856' (2016-10-30 14:29:43)
[10] /test.php (35)
     From:  '::ffff:127.0.0.1:56857' (2016-10-30 14:29:43)
[11] /test.php (31)
     From:  '::ffff:127.0.0.1:56859' (2016-10-30 14:29:44)
[12] /test.php (35)
     From:  '::ffff:127.0.0.1:56860' (2016-10-30 14:29:44)
```

### Skip first 8 messages

```
list 8
```

Possible output:

```
Total number of entries: 12
[9] /test.php (31)
    From:  '::ffff:127.0.0.1:56856' (2016-10-30 14:29:43)
[10] /test.php (35)
     From:  '::ffff:127.0.0.1:56857' (2016-10-30 14:29:43)
[11] /test.php (31)
     From:  '::ffff:127.0.0.1:56859' (2016-10-30 14:29:44)
[12] /test.php (35)
     From:  '::ffff:127.0.0.1:56860' (2016-10-30 14:29:44)
```

### Display messages 3 to 7

Skip the first 2 messages and display 5 elements:

```
list 2 5
```

Possible output:

```
Total number of entries: 12
[3] /test.php (31)
    From:  '::ffff:127.0.0.1:56847' (2016-10-30 14:29:41)
[4] /test.php (35)
    From:  '::ffff:127.0.0.1:56848' (2016-10-30 14:29:41)
[5] /test.php (31)
    From:  '::ffff:127.0.0.1:56850' (2016-10-30 14:29:42)
[6] /test.php (35)
    From:  '::ffff:127.0.0.1:56851' (2016-10-30 14:29:42)
[7] /test.php (31)
    From:  '::ffff:127.0.0.1:56853' (2016-10-30 14:29:43)
```
