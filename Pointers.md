#### Reference:
1. [P11-P20](https://github.com/chrishyland/uni-notes/blob/master/COMP2017/COMP2017FinalNotes.pdf)
2. [This section](https://github.com/angrave/SystemProgramming/wiki/C-Programming,-Part-1:-Introduction)
3. Info1112

### What is pointer? 
**Pointers are just memory addresses**. The type of pointer indicates what type of object they point to.<br />
The type of the pointer is useful - it tells the compiler how many bytes need to be read/written
###  Declare a pointer in C
**Pointers are 8 bytes (i.e. 64 bits) in size on a x86_64 machine.**
```c
int *ptr1;
char *ptr2;
int *ptr3, *ptr4;
void *ptr_two; /* Generic point and can point to anything by casting it. */
```
Pointers that do not point anywhere are assigned the special NULL (0) value.  <br />
We note that pointers are unsigned numbers. This is because we can't have negative memory addresses.

