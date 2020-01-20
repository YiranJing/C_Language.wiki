#### Reference:
1. [P11-P20](https://github.com/chrishyland/uni-notes/blob/master/COMP2017/COMP2017FinalNotes.pdf)
2. [This section](https://github.com/angrave/SystemProgramming/wiki/C-Programming,-Part-1:-Introduction)
3. [Pointers](https://www.learn-c.org/en/Pointers)

### Contents:
1. Pointer
2. Pointer Arithmetics
3. Function Pointers
4. Arrays

***

## Pointers
### Why pointers:
They are used for several reasons, such as:
- Strings
- Dynamic memory allocation
- Sending function arguments by reference
- Building complicated data structures
- Pointing to functions
- Building special data structures (i.e. Tree, Tries, etc...)

### What is pointer? 
**Pointers are just memory addresses** that points to a value, instead of holding the actual value itself. **which themselves are just numeric values**.<br /> 
The type of pointer indicates what type of object they point to.<br />
The type of the pointer is useful - **_it tells the compiler how many bytes need to be read/written_**

[Memory Introduction](https://github.com/YiranJing/Skills-Applications-for-Data-Science/wiki/Part2:-Memory)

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

```c
char * name = "John";
```
This line above does three things:
- It allocates a local (stack) variable called `name`, which is a pointer to a single character.
- It causes the string "John" to appear somewhere in the program memory (after it is compiled and executed, of course).
- It initializes the name argument to point to where the J character resides at (which is followed by the rest of the string in the memory). If we try to access the name variable as an array, it will work, and will return the ordinal value of the character J, since the name variable actually points exactly to the beginning of the string. 
```c
assert(*name == 'J');  // The first character at address name will be 'a'
assert(name[1] == 'h'); // name[1] actually dereferences a pointer c
assert(*(name + 1) == 'h');  // Another notation for name[1]
```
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

#### Dereferencing
Dereferencing is the act of referring to **where the pointer points**, instead of the memory address. That is, Dereferencing is used to access or manipulate data contained in memory location pointed to by a pointer `*`.

Example:
```c
/* define a local variable a */
int a = 1;
/* define a pointer variable, and point it to a using the & operator */
/* used the & operator to point at the variable a */
int * pointer_to_a = &a;

/* both of them will print 1*/
printf("The value a is %d\n", a);
printf("The value of a is also %d\n", *pointer_to_a);
```
The following two examples can get same output: 
```c
void addone(int n) {
    n++;
}

int n;
printf("Before: %d\n", n);  # 0
addone(n);
printf("After: %d\n", n);  # 0
```
```c
void addone(int * n) {
    (*n)++;
}

int n;
printf("Before: %d\n", n); # 0
addone(&n);
printf("After: %d\n", n);  # 1
``` 
The difference is that the second version of addone receives a pointer to the variable n as an argument, and then it can manipulate it, because it knows where it is in the memory.

***

## Pointer arithmetic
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
Another example
```c
#include <stdio.h>
int main()
{
    int intarray[5] = {10,20,30,40,50};

    int i;
    for(i = 0; i < 5; i++)
        printf("intarray[%d] has value %d - and address @ %x\n", i, intarray[i], &intarray[i]);

    int *intpointer = &intarray[4]; //point to the 5th element in the array
    printf("address: %x - has value %d\n", intpointer, *intpointer); //print the address of the 5th element

    intpointer--; //now decrease the point's address so it points to the 4th element in the array
    printf("address: %x - has value %d\n", intpointer, *intpointer); //print the address of the 4th element

    intpointer -= 2; //now shift by two the point's address so it points to the 42th element in the array
    printf("address: %x - has value %d\n", intpointer, *intpointer); //print the addres of the 2th element
    
    return 0;
}
```
```
intarray[0] has value 10 - and address @ c23ec2d0
intarray[1] has value 20 - and address @ c23ec2d4
intarray[2] has value 30 - and address @ c23ec2d8
intarray[3] has value 40 - and address @ c23ec2dc
intarray[4] has value 50 - and address @ c23ec2e0
address: c23ec2e0 - has value 50
address: c23ec2dc - has value 40
address: c23ec2d4 - has value 20
```

***
## Function Pointers
Pointers can also point to functions. It points to code (rather than data like what we are normally used to) and stores the start of executable code. The syntax for declaring function pointers is
```c
// Suppose int my_function(int x);
int (*f)(int);
/*
f is a pointer, int is argument
*/

char* (*pf)(int*)
/* `pf` is the function pointer; `char*` is the return type of that function; `int*` is the type of the argument.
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

#### Tricky examples
```c
int* f1(int *p) {
    *p = 42;
    return p;
} // This code is correct;
```
```c
char* f2() {
    char p[] = "Hello";
    return p;
} // Incorrect!
/* An array p is created on the stack for the correct size to hold H,e,l,l,o, and a null byte i.e. (6) bytes. 
This array is stored on the stack and is invalid after we return from f2./*
```
```c
char* f4() {
    static char p[] = "Hello";
    return p;
} // OK
/*
The array is static meaning it exists for the lifetime of the process (static variables are not on the heap or the stack
*/
```
```c
char* f3() {
    char *p = "Hello";
    return p;
} // OK
/* p is a pointer. It holds the address of the string constant. The string constant is unchanged and valid even after f3 returns. */
```





#### `malloc` allocate memory on the heap
There's also `realloc` and `calloc`. Typically used with `sizeof`. e.g. enough space to hold 10 integers
```c
int *space = malloc(sizeof(int) * 10);
```

***
## Arrays

Arrays are _indexed collections of the **same** type_. Since strings are just char arrays, we can initialize strings using array-like notation.
```
char ary[] = "Hello";
```
There is a strong relationship between pointers and arrays. Any operation that is done with accessing indexes of
arrays can also be done with pointers.
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main () {
    int a[ 6 ] = { 1, 2, 3, 4, 5, 6 };
    printf("%d\n", a[0]); // print the first element value in the array
    
    // This gets us the memory address of the first index in the array.
    int *method1 = &a[0]; 
    printf("%p\n", 
           method1); # print address
    printf("%d\n", *method1); # print value 
    
    // Another alternative since a is an array is to simply go
    // Gets the address of the first element in array since an array itself is just a pointer to the first element in its array.
    int *method2 = a;
    printf("%p\n", method2);
    
    // access the 2nd element of the array using pointer arithmetic
    int *pb = method2+1;
    printf("%d\n", *pb); // print the value 
    printf("%p\n", pb); // print address of the second index
    
    return 0;
}	
```
```
1
0x7ffdddff5ba0
1
0x7ffdddff5ba0
2
0x7ffdddff5ba4
```
### Difference between a pointer and an array
The array is **mutable**, so we can change its contents, the char pointer ptr points to some `read-only memory`, so we cannot change those contents. See example below:
```c
int main () {
    char ary[] = "Hello";
    char *ptr = "Hello";
    // Print out address and contents
    printf("%p : %s\n", ary, ary);
    printf("%p : %s\n", ptr, ptr);
    
    strcpy(ary, "World"); // OK
    strcpy(ptr, "World"); // NOT OK - Segmentation fault (crashes)
    
    return 0;
}	
```
```
0x7ffd52f03e82 : Hello
0x55d77ff9d004 : Hello
Segmentation fault
```
Another example 
```c
char vowels[] = {'A', 'E', 'I', 'O', 'U'};
char *pvowels = &vowels;
int i;

// Print the addresses
/* the following three methods are same */
printf("&vowels[%d]: %u",  2, &vowels[2]);
printf("pvowels + %d: %u", 2, pvowels + 2);
printf("vowels + %d: %u",  2, vowels + 2);

// Print the values
/* the following three methods are same */
printf("vowels[%d]: %c", 2, vowels[2]);
printf("*(pvowels + %d): %c", 2, *(pvowels + 2));
printf("*(vowels + %d): %c", 2, *(vowels + 2));
```
- `&vowels[i]` gives the memory location of the ith element of the array vowels. Moreover, since this is a character array, each element occupies one byte so that the consecutive memory addresses are separated by a single byte. 
- We also created a pointer, `pvowels`, and assigned the address of the array vowels to it. `pvowels + i` is Pointer Arithmetics. 
- The output shown above indicates that **`&vowels[i]` and `pvowels + i` are equivalent**.
- `pvowels + i` and `vowels + i` returns the same thing — address of the ith element of the array vowels. And `*(pvowels + i)` and `*(vowels + i)` both return the ith element of the array vowels. _**This is because the name of an array itself is a (constant) pointer to the first element of the array**_. In other words, the notations vowels, &vowels[0], and vowels + 0 all point to the same location.






### Pass arrays into function
When we want to pass arrays into functions, we are in fact just passing a pointer to the location of the memory of the first element. See example below, **`s` is just a pointer so incrementing it by ++** is perfectly fine! 
```c
int strlength(char *s){
      // Gets the length of a char array passed into it.
      int n;
      for(n = 0; *s != '\0'; s++)
        n++; 
      return n;
}

int main () {
    char *ary = "Hello";
    int (*func)(char *) = &strlength;
    int n = func(ary);
    printf("the string length is %d\n", n);
    return 0;
}	
```
```
the string length is 5
```
We have to be careful of pre and post operations: both `++x` and x++ are used to increment variable x by 1. the prime difference is that,
- `++x` i.e. pre-increment operator uses the principle `change-then-use` 
- `x++` i.e. post-increment operator uses the principle `use-then-change`.
```c
char array[] = {'a', 'b', 'c'};
char *ptr;
ptr = array;
printf("%c\n", *(ptr++)); // a
printf("%c\n", *--ptr); // a
printf("%c\n", *(ptr++)); // a
printf("%c\n", *ptr--); // b
```
***
### `sizeof`
The sizeof operator returns the size of the operands in bytes, it depends on what kind of machine you are runing on. See example below:
```c
int main () {
    char ary[] = "Hello";
    char *ptr = "Hello";
    
    printf("%d\n", sizeof(ary)); // 6: the number of bytes required for the entire array (5 chars + zero byte = 6 bytes)
    printf("%d\n", sizeof(ptr)); // 8: the number bytes required for a pointer (4 or 8 for a 32 bit or 64-bit machine)
}	
```



