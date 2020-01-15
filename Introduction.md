#### Reading:
[This section](https://github.com/angrave/SystemProgramming/wiki/C-Programming%2C-Part-1%3A-Introduction) <br />
[P6-P10](https://github.com/chrishyland/uni-notes/blob/master/COMP2017/COMP2017FinalNotes.pdf)

### Data types
4 Types:
- int 
- char
- float (single percision)
- double (double percision)
#### `void` data type
- no data
- used when allocating memory 
- used for some function defination

#### `Enums`
Map names to integers from 0. See example below, `Mon = 0`, `Tue = 1` etc.
```c
#include<stdio.h> 
  
enum week{Mon, Tue, Wed, Thur, Fri, Sat, Sun}; 
  
int main() 
{ 
    enum week day;  // "day" is defined as the variable of type week. 
    day = Wed; 
    printf("%d\n",day);
    day ++;
    printf("%d\n",day);
    return 0; 
}  
```
```
2
3
```
#### `Typedef` define new types
```c
#include <stdio.h>
#include <string.h>
 
typedef struct Books {
   char *title;
   int book_id;
} Book;
 
int main( ) {

   Book book;
   book.title = "Conversation with God";
   book.book_id = 234;
    
   printf( "Book title : %s\n", book.title);
   printf( "Book book_id : %d\n", book.book_id);

   return 0;
}
```

***


### Use commend line for C language
### `cat`
We can use `cat` to send standard input to a file. We will use '>' to redirect its output to a file:
```
`$ cat > myprog.c`<br/>
`#include <stdio.h>`<br/>
`int main() {printf("Hi!");return 0;}`
```
Press `CTRL-D` when finished.

### `perl`
`perl` makes this very easy to edit files in place. Just remember 'perl pie'<br/>
```
$ perl -pi -e '<some replacement regular expression>' <file or files>
```
The pattern above is used for running an inline replacement using regular expressions. Given the -pi -e flags, this pattern is sometimes called "perl pie".

_**Example 1**_ <br/>
Replaces MY_NAME with Matt in any files in the current directory that end with the txt extension:
```
$ perl -pi -e 's/MY_NAME/Matt/g' ./*.txt
```
Here's one of the text files before the above command is executed:
```
Hello, my name is MY_NAME. Have a nice day.
```
After running the Perl command, the above file looks like this:
```
Hello, my name is Matt. Have a nice day.
```
_**Example 2**_ <br/>
Suppose we want to change the sequence "Hi" to "Bye" in all .c files in the current directory. Then we can write a simple substitution pattern that will be executed on each line at time in all files:
```
$ perl -p -i -e 's/Hi/Bye/' *.c
```
### `!!`
To re-run the last command just type `!!` and press `return`

### `gcc` and `&&`
- `GCC` stands for GNU Compiler Collections which is used to compile mainly C and C++ language.
- `&&` runs the second command on the line when the first command comes back successfully
```
$ gcc program.c && ./a.out
```
### standard out be saved to a file
```
$ gcc program.c > output.txt

#To read the contents of the file,
cat output.txt
```
***

#### Represent String in C
They are represented as characters in memory. The end of the string includes a NULL (0) byte. So "ABC" requires 4 bytes `['A','B','C','\0']` <br />
The only way to find out the length of a C string is to keep reading memory until you find the NULL byte. **C characters are always exactly one byte each**. When you write a string literal "ABC" in an expression the string literal evaluates to a char pointer `(char *)`, which points to the _**first byte/char** of the string_. <br />
Common ways to initialize a string:
```c
char *str = "ABC"; 
char str[] = "ABC";
char str[]={'A','B','C','\0'};
```


### Variable types
- **auto**: auto variables are local and private to function. (the default) 
- **extern**: Globally exist outside of any function. Their values are retained and available to all functions
- **static**: local to a specific function, but retain their values after a function quit. 

While static variables have scope over the file containing them making them accessible only inside a given file, global variables can be accessed outside the file too.

```c
#include<stdio.h>
int runner()
{
    static int count = 0; 
    count++;
    return count;
}

int main()
{
    printf("%d ", runner());
    printf("%d ", runner());
    return 0;
}
```
```
1 2
```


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

#### [Fork System Call in C](https://linuxhint.com/fork_linux_system_call_c/)
The `fork()` system function is defined in the headers `sys/types.h` and `unistd.h`. The `wait()` function is defined in the header `sys/wait.h` and the exit() function is defined in the header `stdlib.h`.
```
pid_t fork(void);
```
The fork() system function does not accept any argument. It returns an integer of the type `pid_t`. Simple example of fork system call in C:

```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>

void childTask() {
  printf("Hello World\n");
}
 
void parentTask() {
  printf("Main task.\n");
}
 
int main(void) {
  pid_t pid = fork();
 
  if(pid == 0) {
    printf("Child => PPID: %d PID: %d\n", getppid(), getpid());
	childTask();
    exit(EXIT_SUCCESS);
  }
  else if(pid > 0) {
    printf("Parent => PID: %d\n", getpid());
	parentTask();
    printf("Waiting for child process to finish.\n");
    wait(NULL); /*only wait until the child process is completed */
    printf("Child process finished.\n");
  }
  else {
    printf("Unable to create child process.\n");
  }
 
  return EXIT_SUCCESS;
}
```
If the program never signals failure, you can use either `0` or `EXIT_SUCCESS` Run it in terminal:
```
$ gcc basic.c && ./a.out
Parent => PID: 37
Main task.
Waiting for child process to finish.
Child => PPID: 37 PID: 38
Hello World
Child process finished.
```
`pid`: the id of `fock`, return `0` in child process, return `child id` in parent process <br />
`getid()`: the own id of the current process

### `printf`
print the “character, string, float, integer, octal and hexadecimal values” onto the output screen.
- `%d` format specifier to display the value of an integer variable.
- `%c` is used to display character
- `%f` for float variable
- `%s` for string variable
- `%lf` for double 
- `%x` for hexadecimal variable
Example:
```c
#include <stdio.h>
#include <stdlib.h>

int main () {
    int *ptr = (int *) malloc(sizeof(int)); // `malloc` stands for memory allocation:
    *ptr = 10;
    printf("%p\n", ptr); // prints the address pointed to by the pointer
    printf("%p\n", &ptr); // prints the address of pointer -- extremely useful when dealing with double pointers*/
    printf("%d\n", *ptr); // prints the integer content of ptr
    return 0; 
}	
```
terminal result:
```
0x558492a6b2a0
0x7ffdfc535180
10
```
Another Example:
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main () {
    char *str = (char *) malloc(256 * sizeof(char));
    /* Note that if we wanted to copy a string into a variable destination, must include the `\0`. */
    /* Since string is just a char array with a null terminating character at the end */
    strcpy(str, "Hello there!\0");  // string copy
    printf("%p\n", str); // print the address in the heap
    printf("%s\n", str);
    return 0;
}	
```
```
0x55d06e2cd2a0
Hello there!
```

### `Strcat`
It takes two arguments, i.e, two strings or character arrays, and stores the resultant concatenated string in the _first_ string specified in the argument":
```c
#include <stdio.h>
#include <string.h>

int main () {
   char str[] = "hello"; 
   char str2[] = "world";
   strcat(str, str2);
   printf("Final destination string : |%s|\n", str);
   
   return(0);
}
```
### `Strlen`
`strlen(const char *s)` 
```c
char my_string[] = "cat";
strlen(my_string); // Gives us back 3! Sometimes we may need 4 for the \0 byte.
```
### `Strcmp`
compares the string _pointed to_, by str1 to the string pointed to by str2.: `int strcmp(const char *s1, const char *s2)`
```c
strcmp(string_one, string_two);
// 0: They are equal.
// <0: string_one comes before string_two in lexicographic ordering.
// >0: string_two comes before string_one in lexicographic ordering.
```
### `Strtok`
takes a string and tokenizes it:
```c
#include <string.h>
#include <stdio.h>
int main () {
   char str[] = "This-is-some-cool-stuff";
   const char s[2] = "-"; // This is the delimiter we will split the string up by.
   char *token;
   /* get the "first" token */
   token = strtok(str, s);
   /* walk through other tokens */
   while( token != NULL ) {
         printf( " %s\n", token );
         // This gets us the next token.
         token = strtok(NULL, s);
      }
      return(0);
}
```
```
This
is
some
cool
stuff
```
### `strcpy`
```c
char *strcpy(char *dest, const char *src)
```
- `dest` − This is the pointer to the destination array where the content is to be copied.
- `src` − This is the string to be copied.

### Memory Mismanagement
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
  char* hello_string = malloc(14); // allocated space for 14 bytes
                      ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
  // hello_string ----> | g | a | r | b | a | g | e | g | a | r | b | a | g | e |
                       ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾
  hello_string = "Hello Bhuvan!";
  // (constant string in the text segment)
  // hello_string ----> [ "H" , "e" , "l" , "l" , "o" , " " , "B" , "h" , "u" , "v" , "a" , "n" , "!" , "\0" ]
                       ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
  // memory_leak -----> | g | a | r | b | a | g | e | g | a | r | b | a | g | e |
                       ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾
  hello_string[9] = 't'; //Segmentation fault
  return 0;
}
```
We allocated space for 14 bytes, reassigned the pointer and successfully segfaulted! Remember to keep track of what your pointers are doing. What you probably wanted to do was use a function `strcpy`:
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
  char* hello_string = malloc(14); // allocate memory on heap
  
  //hello_string = "Hello Bhuvan!";
  strcpy(hello_string, "Hello Bhuvan!"); // copies the string pointed to

  hello_string[9] = 't'; // No error now
  return 0;
}
```

