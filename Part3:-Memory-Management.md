#### Pre-reading:
- [The basic memory knowledge](https://github.com/YiranJing/SoftwareEngineering-IndustryApplications-for-Data-Science/wiki/Part2:-Memory)
- [Recource 1](https://www.freecodecamp.org/news/understand-your-programs-memory-92431fa8c6b/)
- [Resource 2](https://www.geeksforgeeks.org/memory-layout-of-c-program/)

You’re placing things on the `heap` every time you use `malloc` to allocate memory for something. Any other call that goes like `int i`; is `stack` memory. And static variables are not on the heap or the stack


### Dynamic allocation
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


### havenot done: !!!
https://github.com/angrave/SystemProgramming/wiki/Memory%2C-Part-1%3A-Heap-Memory-Introduction