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
Total number of items: 12
#   File         Line  Time                 Notes                        From                  
--  -----------  ----  -------------------  ---------------------------  ----------------------
1   </test.php>  31    2016-11-01 20:11:18  This is a note for item one  ::ffff:127.0.0.1:64752
2   </test.php>  35    2016-11-01 20:11:18                               ::ffff:127.0.0.1:64753
3   </test.php>  31    2016-11-01 20:12:56                               ::ffff:127.0.0.1:64774
4   </test.php>  35    2016-11-01 20:12:56                               ::ffff:127.0.0.1:64775
5   </test.php>  31    2016-11-01 20:12:56                               ::ffff:127.0.0.1:64778
6   </test.php>  35    2016-11-01 20:12:56                               ::ffff:127.0.0.1:64779
7   </test.php>  31    2016-11-01 20:12:57                               ::ffff:127.0.0.1:64781
8   </test.php>  35    2016-11-01 20:12:57                               ::ffff:127.0.0.1:64782
9   </test.php>  31    2016-11-01 20:12:57                               ::ffff:127.0.0.1:64785
10  </test.php>  35    2016-11-01 20:12:57                               ::ffff:127.0.0.1:64786
11  </test.php>  31    2016-11-01 20:12:58                               ::ffff:127.0.0.1:64788
12  </test.php>  35    2016-11-01 20:12:58                               ::ffff:127.0.0.1:64789
```

### Skip first 8 messages

```
list 8
```

Possible output:

```
Total number of items: 12
#   File         Line  Time                 Notes                        From                  
--  -----------  ----  -------------------  ---------------------------  ----------------------
9   </test.php>  31    2016-11-01 20:12:57                               ::ffff:127.0.0.1:64785
10  </test.php>  35    2016-11-01 20:12:57                               ::ffff:127.0.0.1:64786
11  </test.php>  31    2016-11-01 20:12:58                               ::ffff:127.0.0.1:64788
12  </test.php>  35    2016-11-01 20:12:58                               ::ffff:127.0.0.1:64789
```

### Display messages 3 to 7

Skip the first 2 messages and display 5 elements:

```
list 2 5
```

Possible output:

```
Total number of items: 12
#   File         Line  Time                 Notes                        From                  
--  -----------  ----  -------------------  ---------------------------  ----------------------
3   </test.php>  31    2016-11-01 20:12:56                               ::ffff:127.0.0.1:64774
4   </test.php>  35    2016-11-01 20:12:56                               ::ffff:127.0.0.1:64775
5   </test.php>  31    2016-11-01 20:12:56                               ::ffff:127.0.0.1:64778
6   </test.php>  35    2016-11-01 20:12:56                               ::ffff:127.0.0.1:64779
7   </test.php>  31    2016-11-01 20:12:57                               ::ffff:127.0.0.1:64781
```
