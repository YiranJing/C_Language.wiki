### Content:
1. Structure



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

***

## Memory Alignment

