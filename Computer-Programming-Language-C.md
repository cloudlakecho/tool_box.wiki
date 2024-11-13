# 1.

# 2.

# 3.

# 4.

# 5. Variable Specifier

`extern`

```
test.c

#include<stdio.h>

extern int var;
extern int foo();

void main() {
  printf("value of var from foo: %d\n", foo());
  printf("accessing var directly:%d\n ", var);
}
```
```
test1.c

int var; /*global to this file and can be extern-ed by another file*/

int foo(void) {
   return ++var; 
}
```
  <ul> 

  Compiling:   
  `gcc -o test test.c test1.c`  
  Output:   
  `~/test $ ./test`   
  value of var from foo: 1  
  accessing var directly:1  
  
   from [UnderTaker example](https://cplusplus.com/forum/general/21368/#msg114884) 
  
   </ul> 