#### Pre-reading:
- [The basic memory knowledge](https://github.com/YiranJing/SoftwareEngineering-IndustryApplications-for-Data-Science/wiki/Part2:-Memory)
- [Recource 1](https://www.freecodecamp.org/news/understand-your-programs-memory-92431fa8c6b/)
- [Resource 2](https://www.geeksforgeeks.org/memory-layout-of-c-program/)

You’re placing things on the `heap` every time you use `malloc` to allocate memory for something. Any other call that goes like `int i`; is `stack` memory. And static variables are not on the heap or the stack

### Contents:
1. Dynamic allocation
1. Memory Alignment

***

## Dynamic allocation
Dynamic allocation of memory allows building complex data structures such as linked lists. Allocating memory dynamically helps us to store data without initially knowing the size of the data in the time we wrote the program.

To allocate a chunk of memory dynamically, we have to have a pointer ready to store the location of the newly allocated memory. We can access memory that was allocated to us using that same pointer, and we can use that pointer to free the memory again, once we have finished using it.

Let's assume we want to dynamically allocate a person structure. 
```c
typedef struct {
    char * name;
    int age;
} person

/* To allocate a new person in the myperson argument */
/* This tells the compiler that we want to dynamically allocate just enough to hold a person struct in memory, 
and then return a pointer to the newly allocated data. */
person * myperson = (person *) malloc(sizeof(person));

myperson->name = "John";
myperson->age = 27;

/* After we are done using the dynamically allocated struct, we can release it using free:*/
free(myperson);
```
Note that the `free` does not delete the myperson variable itself, it simply releases the data that it points to. The myperson variable will still point to somewhere in the memory - but after calling myperson we are not allowed to access that area anymore. 

#### Dynamic allocation for array 

```c
// Allocated five contiguous bytes of memory to store five characters
int n = 5;
char *pvowels = (char *) malloc(n * sizeof(char));
int i;

pvowels[0] = 'A';
pvowels[1] = 'E';
*(pvowels + 2) = 'I';
pvowels[3] = 'O';
*(pvowels + 4) = 'U';

// Use array notations to traverse the blocks of memory as pvowels as if it is an array
for (i = 0; i < n; i++) {
    printf("%c \n", pvowels[i]);
}

free(pvowels);
```
We used array notations to traverse the blocks of memory as if pvowels is an array. However, remember that pvowels actually is a pointer. **Pointers and arrays, in general, are not the same thing.**

So when is this useful? Remember that while declaring an array, the number of elements that it would contain must be known beforehand. Therefore, in some scenarios it might happen that the space allocated for an array is either too less than the desired space or too much more. However, by using dynamic memory allocation, one can allocate just as much memory as required by a program. Moreover, unused memory can be freed as soon as it is no longer required by invoking the free() function. On the downside, with dynamic memory allocation, one must responsibly call free() wherever relevant. Otherwise, memory leaks would occur.

#### `realloc` Re-allocates memory
when you are not in need of memory anymore then you should release that memory by calling the function `free`. Alternatively, you can increase or decrease the size of an allocated memory block by calling the function `realloc`:
```c
Live Demo
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main() {

   char name[100];
   char *description;

   strcpy(name, "Yiran Jing");

   /* allocate memory dynamically */
   description = malloc( 30 * sizeof(char) );
   strcpy( description, "I'm a 4-th year students. ");
	
   /* suppose you want to store bigger description */
   description = realloc( description, 100 * sizeof(char) );
   strcat( description, "And I love crossfit!");
	
   printf("Name = %s\n", name );
   printf("Description: %s\n", description );

   /* release memory using free() function */
   free(description);
}
```
```
Name = Yiran Jing
Description: I'm a 4-th year students. And I love crossfit!
```


***
## Memory Alignment

#### Alignment requirements
on modern processors, the way your compiler lays out basic datatypes in memory is constrained in order to make memory accesses faster.
- each type except char has an `alignment requirement`; 
- `chars` can start on any byte address
- 2-byte `shorts` must start on an even address
- 4-byte `ints` or `floats` must start on an address divisible by 4
- 8-byte `longs` or `doubles` must start on an address divisible by 8
- Signed or unsigned makes no difference.
### padding 
Padding is a technique for `reducing the memory` footprint of programs in compiled languages with C-like structures - manually `repacking` these declarations for reduced size.

#### Example
```c
struct student
{
       int id1;
       int id2;
       char a;
       char b;
       float percentage;
};
```
As per C concepts, int and float datatypes occupy 4 bytes each and char datatype occupies 1 byte for 32 bit processor. So, only `14` bytes (4+4+1+1+4) should be allocated for above structure.
But, this is wrong.

Reason: Architecture of a computer processor is such a way that it can read 1 word (_4 bytes for 32 bit processor and 8 bytes for 64 bit processor_) from memory at a time. To make use of this advantage, memory is arranged as a group of 4 bytes in 32 bit processor and 8 bytes in 64 bit processor. Suppose we use 32-bit machine: then
```c
#include <stdio.h>
#include <string.h>
 
/*  Below structure1 and structure2 are same. 
    They differ only in member's allignment */
 
struct structure1 
{
       int id1;
       int id2;
       char name;
       char c;
       float percentage;
};
 
struct structure2 
{
       int id1;
       char name;
       int id2;
       char c;
       float percentage;                      
};
 
int main() 
{
    struct structure1 a;
    struct structure2 b;
 
    printf("size of structure1 in bytes : %d\n", 
            sizeof(a));
 
    printf("   \n\nsize of structure2 in bytes : %d\n",
                   sizeof(b));
    
    return 0;
}
```
output
```
size of structure1 in bytes : 16
size of structure2 in bytes : 20
```
Another example (On 32-bit machine)
```c
struct picture{
    int height;
    pixel** data;
    int width;
    char* enconding;
}
           height   slop1       data        width   slop2  encoding
           ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
picture = |       |       |               |       |       |               |
           ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾
slop has 4 char
```
we can use `#pragma pack ( 1 )`
```c
struct __attribute__((packed, aligned(4))) picture{
    int height;
    pixel** data;
    int width;
    char* enconding;
}
// Will look like this
           height       data        width     encoding
           ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
picture = |       |               |       |               |
           ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾
```

***


### havenot done: !!!
https://github.com/angrave/SystemProgramming/wiki/Memory%2C-Part-1%3A-Heap-Memory-Introduction