#### Reading:
[Before pointer](https://github.com/angrave/SystemProgramming/wiki/C-Programming%2C-Part-1%3A-Introduction) <br />
[P6-P10](https://github.com/chrishyland/uni-notes/blob/master/COMP2017/COMP2017FinalNotes.pdf)

### Data types

### Variable types



### Basic commands
```c
int getchar(void) /* reads standard input next character in and return -1 (EOF symbol) if we reach the end of input */

void putchar(int c) /* writes a character (which is represented as an integer) to standard output */
```
##### Example
```c
#include <stdio.h>

int main () {
   char c;
 
   printf("Enter character: ");
   c = getchar();
 
   printf("Character entered: ");
   putchar(c);

   return(0);
}
```
Result 
```
$ gcc basic.c && ./a.out
Enter character: b
Character entered: b
```
```c
int scanf(const char *format, ...); /* reads from standard input */
```
#### Example
```c
#include <stdio.h>

int
main(void)
{
    int n;
    while (scanf("%d", & n))
        printf("%d\n", n);
    return 0;
}
```
result
```
$ gcc basic.c && ./a.out
4234 234234 321312 43534
4234
234234
321312
43534
```
