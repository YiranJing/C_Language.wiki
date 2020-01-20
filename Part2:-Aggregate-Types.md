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
A union is a special data type available in C that allows to store different data types in the same memory location. You can define a union with many members, but **only one member can contain a value at any given time**. Unions provide an efficient way of using the **same memory location**.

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
Combining this with a structure allows you to create a "tagged" union which can be used to store multiple different types, one at a time. For example, you might have a "number" struct, the size of the struct is just the size of the int type + the size of the largest type in the union (the double):
```c
struct operator {
    int type;
    union {
      int intNum;
      float floatNum;
      double doubleNum;
    } types;
};
// Use
operator op;
op.type = 0; // int, probably better as an enum or macro constant
op.types.intNum = 352;
```


***

## Linked List 
Linked lists is a kind of _dynamic data structure_ that uses pointers for its implementation. Essentially, linked lists function as an array that can grow and shrink as needed, from any point in the array.

Linked lists have a few advantages over arrays:
- Items can be added or removed from the middle of the list
- There is no need to define an initial size

Linked lists also have a few disadvantages:
- There is no "random" access - it is impossible to reach the nth item in the array without first iterating over all items up until that item. This means we have to start from the beginning of the list and count how many times we advance in the list until we get to the desired item.
- Dynamic memory allocation and pointers are required.
- Linked lists have a much larger overhead over arrays, since linked list items are dynamically allocated and each item in the list also must store an additional pointer.

Linked list is **a set of dynamically allocated nodes, each node contains one value and one pointer.** The pointer always points to the next member of the list. If the pointer is NULL, then it is the last node in the list. `HEAD` is the first variable in the list.
```
           ------------------------------       ------------------------------
           |              |             |      \ |              |             |
 HEAD ---->|     DATA     |     NEXT    |------- |     DATA     |     NEXT    |----> NULL
           |              |             |      / |              |             |
           ------------------------------       ------------------------------
```
### Create a linked list in C
```c
/* Define a linked list node */
typedef struct node {
    int val; //Information stored within the node. This is a pointer to where the actual
    data is stored.
    struct node * next; // Pointer to point to next node. This is just an address of the next
    node struct.
} node_t;

/* define the head */
node_t * head = NULL;
head = (node_t *) malloc(sizeof(node_t));
if (head == NULL) {
    return 1;
}
head->val = 1;
head->next = NULL;

/* Add a variable to the end of the list */
head->next = (node_t *) malloc(sizeof(node_t));
head->next->val = 2;
head->next->next = NULL;
```

### Iterating over a list
We need to use a current pointer that will keep track of the node we are currently printing. After iterate the value of the current node, we set the current pointer to the next node, until we've reached the end of the list (the next node is NULL):
```c
void print_list(node_t * head) {
    node_t * current = head;
    while (current != NULL) {
        printf("%d\n", current->val);
        current = current->next;
    }
}
```
### Add node to the list
#### Adding an item to the end of the list
```c
void push(node_t * head, int val) {
    node_t * current = head;
    
    /* Iterate over all the members of the linked list */
    while (current->next != NULL) {
        current = current->next;
    } 

    /* now we can add a new variable */
    current->next = (node_t *) malloc(sizeof(node_t));
    current->next->val = val;
    current->next->next = NULL;
}
```
#### Adding an item to the beginning of the list 
```c
void push(node_t ** head, int val) {
    // 1. Create a new item and set its value
    node_t * new_node;
    new_node = (node_t *) malloc(sizeof(node_t));
    new_node->val = val;
    // 2. Link the new item to point to the head of the list
    new_node->next = *head;
    // 3. Set the head of the list to be our new item
    *head = new_node;
}
```
### Remove items
#### Removing the first item
```c
int pop(node_t ** head) {
    // 1. Take the next item that the head points to and save it
    int retval = -1;
    node_t * next_node = NULL;
    if (*head == NULL) { // empty list 
        return -1;
    }
    next_node = (*head)->next;
    // 2. Free the head item
    retval = (*head)->val;
    free(*head);
    // 3. Set the head to be the next item that we've stored on the side
    *head = next_node;
    return retval;
}
```
#### Removing the last item of the list
Removing the last item from a list is very similar to adding it to the end of the list, but with one big exception - since we have to change one item before the last item, we actually have to **look two items** ahead and see if the next item is the last one in the list:
```c
int remove_last(node_t * head) {
    int retval = 0;
    /* if there is only one item in the list, remove it */
    if (head->next == NULL) {
        retval = head->val;
        free(head);
        return retval;
    }

    /* get to the second to last node in the list */
    node_t * current = head;
    while (current->next->next != NULL) {
        current = current->next;
    }

    /* now current points to the second to last item of the list, so let's remove current->next */
    retval = current->next->val;
    free(current->next);
    current->next = NULL;
    return retval;
}
```
#### Removing a specific item
To remove a specific item from the list, either by its index from the beginning of the list or by its value, we will need to go over all the items, continuously looking. Here is the algorithm:
1. Iterate to the node before the node we wish to delete
2. Save the node we wish to delete in a temporary pointer
3. Set the previous node's next pointer to point to the node after the node we wish to delete
4. Delete the node using the temporary pointer
```c
int remove_by_index(node_t ** head, int n) {
    int i = 0;
    int retval = -1;
    node_t * current = *head;
    node_t * temp_node = NULL;

    if (n == 0) {
        return pop(head);
    }
    // 1. Iterate to the node before the node we wish to delete
    for (i = 0; i < n-1; i++) {
        if (current->next == NULL) {
            return -1;
        }
        current = current->next;
    }
    // 2. Save the node we wish to delete in a temporary pointer
    temp_node = current->next;
    retval = temp_node->val;
    // 3. Set the previous node's next pointer to point to the node after the node we wish to delete
    current->next = temp_node->next;
    // 4. Delete the node using the temporary pointer
    free(temp_node);

    return retval;
}
```