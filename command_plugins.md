[[Home]] >> [[Commands|Home#commands]] >> plugins

## Syntax

```
plugins
```

## Description

Lists all loaded plugins.

## Example

```
plugins
```

Possible output:

```
#  Name  File     Version  Features*  Commands  License  Homepage                                       
-  ----  -------  -------  ---------  --------  -------  -----------------------------------------------
1  GZip  gzip.js  1.0.0    RM, TM               MIT      https://github.com/mkloubert/vs-remote-debugger
2  test  test.js  n/a      E          "test"    n/a      n/a                                            


*
Feature  Description                           
-------  --------------------------------------
E        Can execute commands                  
FE       Filters incoming entries              
PE       Processes incoming entries            
RM       Restores transformed JSON messages    
TM       Transforms JSON messages into new data
```

