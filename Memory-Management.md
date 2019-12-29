#### Pre-reading:
- [The basic memory knowledge](https://github.com/YiranJing/SoftwareEngineering-IndustryApplications-for-Data-Science/wiki/Part2:-Memory)
- [Recource 1](https://www.freecodecamp.org/news/understand-your-programs-memory-92431fa8c6b/)
- [Resource 2](https://www.geeksforgeeks.org/memory-layout-of-c-program/)


You’re placing things on the heap every time you use `malloc` to allocate memory for something. Any other call that goes like `int i`; is stack memory. Knowing this is really important so that you can easily find errors in your program and further improve your Segfault error search.

static variables are not on the heap or the stack

### havenot done: !!!
https://github.com/angrave/SystemProgramming/wiki/Memory%2C-Part-1%3A-Heap-Memory-Introduction