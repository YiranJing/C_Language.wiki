### Content:
1. Structure
2. Unions


***
## Structure
A structure is a `user-defined data type` in C. A structure creates a data type that can be used to _group items_ of possibly different types into a single type. That is, Structures provide a method for packing together data of different types.

You can think structures are like arrays except they can **hold items of different types**. Note that structs are **stored in piece of contiguous memory** just like arrays!

`struct` keyword is used to create a structure. 
```c
// A variable declaration like basic data types 
struct Point 
{ 
   int x, y; 
};  
  
int main() 
{ 
   // Declare a variable
   struct Point p1 = {0, 1};  
   // or
   struct Point p1;
   p1.x = 0;
   p1.y = 1;

   // Accessing members of point p1
   printf ("x = %d, y = %d", p1.x, p1.y);   
}
```
### array of structures
```c
int main() 
{ 
   // Create an array of structures 
   struct Point arr[10]; 
  
   // Access array members 
   arr[0].x = 10; 
   arr[0].y = 20; 
  
   printf("%d %d", arr[0].x, arr[0].y); 
   return 0; 
} 
```


### structure pointer
We can have pointer to a structure. If we have a pointer to structure, members are accessed using arrow `->` operator.
```c
int main() 
{ 
   struct Point p1 = {1, 2}; 
  
   // p2 is a pointer to structure p1 
   struct Point *p2 = &p1; 
    
   // Accessing structure members using structure pointer 
   printf("%d %d", p2->x, p2->y); 
   
   // Accesses the element of the struct that the pointer is pointing to and changes it.
   p2->y = 5; 
   return 0; 
}
```
Let's say we want to create a function which moves a point forward in both x and y directions, called move. Instead of sending two pointers, we can now send only one pointer to the function of the point structure:
```c
void move(Point * p) {
    p->x++;
    p->y++;
}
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
## Unions
A union is a special data type available in C that allows to store different data types in the same memory location. You can define a union with many members, but **only one member can contain a value at any given time**. Unions provide an efficient way of using the **same memory location(( for multiple-purpose.

The memory occupied by a union will be large enough to hold the largest member of the union. For example, in the above example, Data type will occupy 20 bytes of memory space because this is the maximum space which can be occupied by a character string. To access any member of a union, we use the _member access operator (.)_
```c
#include <stdio.h>
#include <string.h>
 
union Data {
   int i;
   float f;
   char str[20];
};
 
int main( ) {
   union Data data;        
   printf( "Memory size occupied by data : %d\n", sizeof(data)); //20 
   
   /* Accessing Union Members */
   // version 1
   data.i = 10;
   data.f = 220.5;
   strcpy( data.str, "C Programming");

   printf( "data.i : %d\n", data.i); // data.i : 1917853763
   printf( "data.f : %f\n", data.f); // data.f : 4122360580327794860452759994368.000000
   printf( "data.str : %s\n", data.str); // data.str : C Programming

   // version 2
   data.i = 10;
   printf( "data.i : %d\n", data.i); // data.i : 10
   data.f = 220.5;
   printf( "data.f : %f\n", data.f);  // data.f : 220.500000
   strcpy( data.str, "C Programming");
   printf( "data.str : %s\n", data.str); // data.str : C Programming
}
```
