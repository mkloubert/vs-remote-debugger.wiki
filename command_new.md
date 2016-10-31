[[Home]] >> [[Commands|Home#commands]] >> new

## Syntax

```
new [$ITEMS_TO_SKIP] [$ITEMS_TO_DISPLAY]
```

## Description

Lists a number of messages in descending order.

## Arguments

| # | Name | Description |
| ---- | ---- | --------- |
| 1 | $ITEMS_TO_SKIP | (Optional) Number of items to skip (default: `0`) |
| 2 | $ITEMS_TO_DISPLAY | (Optional) Number of items to display (default: `50`) |

## Examples

### List last 50 messages

```
new
```

Possible output:

```
Total number of entries: 12
[12] /test.php (35)
     From:  '::ffff:127.0.0.1:56860' (2016-10-30 14:29:44)
[11] /test.php (31)
     From:  '::ffff:127.0.0.1:56859' (2016-10-30 14:29:44)
[10] /test.php (35)
     From:  '::ffff:127.0.0.1:56857' (2016-10-30 14:29:43)
[9] /test.php (31)
    From:  '::ffff:127.0.0.1:56856' (2016-10-30 14:29:43)
[8] /test.php (35)
    From:  '::ffff:127.0.0.1:56854' (2016-10-30 14:29:43)
[7] /test.php (31)
    From:  '::ffff:127.0.0.1:56853' (2016-10-30 14:29:43)
[6] /test.php (35)
    From:  '::ffff:127.0.0.1:56851' (2016-10-30 14:29:42)
[5] /test.php (31)
    From:  '::ffff:127.0.0.1:56850' (2016-10-30 14:29:42)
[4] /test.php (35)
    From:  '::ffff:127.0.0.1:56848' (2016-10-30 14:29:41)
[3] /test.php (31)
    From:  '::ffff:127.0.0.1:56847' (2016-10-30 14:29:41)
[2] /test.php (35)
    From:  '::ffff:127.0.0.1:56844' (2016-10-30 14:29:40)
[1] /test.php (31)
    From:  '::ffff:127.0.0.1:56843' (2016-10-30 14:29:40)
```

### Skip last 8 messages

```
new 8
```

Possible output:

```
Total number of entries: 12
[4] /test.php (35)
    From:  '::ffff:127.0.0.1:56848' (2016-10-30 14:29:41)
[3] /test.php (31)
    From:  '::ffff:127.0.0.1:56847' (2016-10-30 14:29:41)
[2] /test.php (35)
    From:  '::ffff:127.0.0.1:56844' (2016-10-30 14:29:40)
[1] /test.php (31)
    From:  '::ffff:127.0.0.1:56843' (2016-10-30 14:29:40)
```

### Display messages 10 to 6

Skip the last 2 messages and display 5 elements:

```
new 2 5
```

Possible output:

```
Total number of entries: 12
[10] /test.php (35)
     From:  '::ffff:127.0.0.1:56857' (2016-10-30 14:29:43)
[9] /test.php (31)
    From:  '::ffff:127.0.0.1:56856' (2016-10-30 14:29:43)
[8] /test.php (35)
    From:  '::ffff:127.0.0.1:56854' (2016-10-30 14:29:43)
[7] /test.php (31)
    From:  '::ffff:127.0.0.1:56853' (2016-10-30 14:29:43)
[6] /test.php (35)
    From:  '::ffff:127.0.0.1:56851' (2016-10-30 14:29:42)
```
