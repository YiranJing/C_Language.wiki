### Content:
1. Structure
2. Unions
3. Linked List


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
