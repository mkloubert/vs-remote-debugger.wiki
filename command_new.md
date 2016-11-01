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
Total number of items: 12
#   File         Line  Time                 Notes        From                  
--  -----------  ----  -------------------  -----------  ----------------------
12  </test.php>  35    2016-11-01 20:20:15               ::ffff:127.0.0.1:64941
11  </test.php>  31    2016-11-01 20:20:15               ::ffff:127.0.0.1:64940
10  </test.php>  35    2016-11-01 20:20:15  Item nr. 10  ::ffff:127.0.0.1:64938
9   </test.php>  31    2016-11-01 20:20:15               ::ffff:127.0.0.1:64937
8   </test.php>  35    2016-11-01 20:20:14               ::ffff:127.0.0.1:64935
7   </test.php>  31    2016-11-01 20:20:14               ::ffff:127.0.0.1:64934
6   </test.php>  35    2016-11-01 20:20:14               ::ffff:127.0.0.1:64932
5   </test.php>  31    2016-11-01 20:20:14               ::ffff:127.0.0.1:64931
4   </test.php>  35    2016-11-01 20:20:13               ::ffff:127.0.0.1:64929
3   </test.php>  31    2016-11-01 20:20:13               ::ffff:127.0.0.1:64928
2   </test.php>  35    2016-11-01 20:20:11               ::ffff:127.0.0.1:64925
1   </test.php>  31    2016-11-01 20:20:11               ::ffff:127.0.0.1:64924
```

### Skip last 8 messages

```
new 8
```

Possible output:

```
Total number of items: 12
#  File         Line  Time                 Notes  From                  
-  -----------  ----  -------------------  -----  ----------------------
4  </test.php>  35    2016-11-01 20:20:13         ::ffff:127.0.0.1:64929
3  </test.php>  31    2016-11-01 20:20:13         ::ffff:127.0.0.1:64928
2  </test.php>  35    2016-11-01 20:20:11         ::ffff:127.0.0.1:64925
1  </test.php>  31    2016-11-01 20:20:11         ::ffff:127.0.0.1:64924
```

### Display messages 10 to 6

Skip the last 2 messages and display 5 elements:

```
new 2 5
```

Possible output:

```
#   File         Line  Time                 Notes        From                  
--  -----------  ----  -------------------  -----------  ----------------------
10  </test.php>  35    2016-11-01 20:20:15  Item nr. 10  ::ffff:127.0.0.1:64938
9   </test.php>  31    2016-11-01 20:20:15               ::ffff:127.0.0.1:64937
8   </test.php>  35    2016-11-01 20:20:14               ::ffff:127.0.0.1:64935
7   </test.php>  31    2016-11-01 20:20:14               ::ffff:127.0.0.1:64934
6   </test.php>  35    2016-11-01 20:20:14               ::ffff:127.0.0.1:64932
```
