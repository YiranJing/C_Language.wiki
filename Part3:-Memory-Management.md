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


### havenot done: !!!
https://github.com/angrave/SystemProgramming/wiki/Memory%2C-Part-1%3A-Heap-Memory-Introduction