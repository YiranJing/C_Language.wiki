#### Reference:
1. [P11-P20](https://github.com/chrishyland/uni-notes/blob/master/COMP2017/COMP2017FinalNotes.pdf)
2. [This section](https://github.com/angrave/SystemProgramming/wiki/C-Programming,-Part-1:-Introduction)

### What is pointer? 
**Pointers are just memory addresses**. **which themselves are just numeric values**.<br /> 
The type of pointer indicates what type of object they point to.<br />
The type of the pointer is useful - **_it tells the compiler how many bytes need to be read/written_**

[What is memory](https://github.com/YiranJing/Software-Engineering-for-Data-Science/wiki/Virtual-Memory)

[Hexadecimal Notation](https://medium.com/coderscorner/hexadecimal-notation-c696eb32328a)
####  Declare a pointer in C
```c
int *ptr1;
char *ptr2;
int *ptr3, *ptr4;
void *ptr_two; /* Generic point and can point to anything by casting it. */
```
Pointers that do not point anywhere are assigned the special NULL (0) value.  <br />
We note that pointers are `unsigned numbers`. This is because we can't have negative memory addresses.

#### `void pointer`
A pointer without a type. You can think of this as a `raw pointer`, or just a memory address. Void pointers are used when 
1. a datatype you're dealing with is unknown 
2. or when you're interfacing C code with other programming languages. 
You cannot directly read or write to it because the void type does not have a size.

#### Use a pointer to read/write some memory
Suppose `ptr` points to memory address `0x1000`, to write to this pointer:
```c
*ptr = 0; // Writes some memory.
```
What C will do is take the type of the pointer which is an int and writes `sizeof(int)` bytes from the start of the pointer, meaning that bytes `0x1000`, `0x1001`, `0x1002`, `0x1003` will all be zero (since int is 4 bytes, and 0 in binary value is 0000). The number of bytes written depends on the pointer type. It is the same for all primitive types. Using `sizeof(int)` is the best way to get the size of an integer for the specific system the program is executed on.
```c
#include <stdio.h> 
int main() 
{ 
    printf("%lu\n", sizeof(char));  // 1
    printf("%lu\n", sizeof(int));    // 4
    printf("%lu\n", sizeof(float));   // 4
    printf("%lu", sizeof(double));   // 8
    return 0;    
} 
```
A `printf` format specifier follows the form `%[flags][width][.precision][length]` specifier.
- `u` is a specifier meaning "unsigned decimal integer".
- `l` is a length modifier meaning "long".


***

### Pointer arithmetic
- Since pointers in C are just addresses, which themselves are just numeric values. Hence, we can do arithmetic operations just as if they were values like 5, 32, or 1999932. 
- The only arithmetic operations we can perform on pointers are `++`, `--`, `+`, and `-`
- **the pointer type is used to tell us how much to increment the pointer by**

1. Example of `char pointer`: 
```c
#include <stdio.h>

int main () {
	char *ptr = "Hello"; // ptr holds the memory location of 'H'
	ptr = ptr+2; // ptr now points to the first'l', since char is only one byte
	printf("%s\n", ptr);  //llo is printed 
}
```
2. Example of `int pointer`:
```c
int *ptr; // suppose pointing at address `0x1000` 
ptr++;  // ncrement the pointer 
```
what happens is that we increment the value of pointer to `0x1004`, or in other words, we increment it by 4 bytes or size of an int. 
Again, **Casting pointers changes its type but not value**
```c
// Example
char *ptr; // Recall that if we did ptr++ will increment by 1 byte.
// If we did
(int *)ptr+7; // This changes it to ptr+28 since casting has higher precedence than addition.
// However, we can negate this by going:
(int *)(ptr+7);
```
Tricky example:
```c
#include <stdio.h>

int main () {
	char *ptr = "ABCDEFGH";
	int *bna = (int *) ptr;
	bna +=1; // Would cause iterate by one integer space
	ptr = (char *) bna;
	printf("%s\n", ptr); // 'EFGH' is printed
	return 0;
}
```
The reason why `EFGH` is printed:
when performing 'bna+=1' we are increasing the **integer** pointer by 1, which is equivalent to 4 characters (each character is only 1 byte)

Present the hidden logic by code:
```c
int *ptr1 = ...;
int *offset = ptr1 + 4;
```
is doing the same thing as:
```c
int *ptr1 = ...;
char *temp_ptr1 = (char*) ptr1;
int *offset = (int*)(temp_ptr1 + sizeof(int)*4);
```
Another Example:
```c
#include <stdio.h>

const int MAX = 3;
int main () {
    int  var[] = {10, 100, 200};
    int  i, *ptr;
    /* let us have array address in pointer */
    ptr = var; 
    for ( i = 0; i < MAX; i++) {
        printf("Address of var[%d] = %x\n", i, ptr);  // %x means print hexdecimal
        printf("Value of var[%d] = %d\n", i, *ptr); // prints the integer content of ptr
        /* move to the next location */
		ptr++;   // address increase by 4 each time
	}
	return 0; 
}	
```
Terminal Result:
```
Address of var[0] = 41e6c7bc
Value of var[0] = 10
Address of var[1] = 41e6c7c0
Value of var[1] = 100
Address of var[2] = 41e6c7c4
Value of var[2] = 200
```

***
### Function Pointers
Pointers can also point to functions. The syntax for declaring function pointers is
```c
// Suppose int my_function(int x);
int (*f)(int);
/*
f is a pointer, int is argument
*/
```
The parentheses around `*f` are required, because otherwise the declaration `int *f(int*);`would be read as `(int *) f(int*);`. 

Following is a simple example that shows declaration and function call using function pointer:
```c
void fun(int a) 
{ 
    printf("Value of a is %d\n", a); 
} 
  
int main() 
{ 
    // fun_ptr is a pointer to function fun() 
    /* This is equivalent of following two 
       void (*fun_ptr)(int); 
       fun_ptr = &fun;  
    */ 
    void (*fun_ptr)(int) = &fun;
  
    // Invoking fun() using fun_ptr 
    (*fun_ptr)(10); 
  
    return 0; 
} 
```
```
Value of a is 10
```
which is same as 
```c
#include <stdio.h> 
// A normal function with an int parameter 
// and void return type 
void fun(int a) 
{ 
    printf("Value of a is %d\n", a); 
} 
  
int main() 
{  
    void (*fun_ptr)(int) = fun;  // & removed 
  
    fun_ptr(10);  // * removed 
  
    return 0; 
}
```
Since a function’s name can also be used to get functions’ address. see example above, we have removed address operator `&` in assignment. We have also changed function call by removing `*`

#### `malloc` allocate memory on the heap
There's also `realloc` and `calloc`. Typically used with `sizeof`. e.g. enough space to hold 10 integers
```c
int *space = malloc(sizeof(int) * 10);
```

***
### Arrays




