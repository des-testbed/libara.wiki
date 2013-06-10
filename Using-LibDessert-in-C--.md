Best practices:
1) Include statements for the libraries must be externed, as follows:
```C++
extern "C"{
 #include <dessert.h>
 #include <libcli.h>
 }
```

2) You must also be sure to use include shields (infdef, ifdef) to prevent multiple pass compiler causing errors that doesn't exist in single pass compiles of c code.