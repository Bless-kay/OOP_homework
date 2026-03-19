Q2. Describe in details the relationship between the code and memory
 This code show the relationship between C++ and the memory

Global memory:
A global variable is a variable that is declared outside all functions and can  be accessedfrom anywhere in the code.

int g_num1 = 10 is the a global variable in the code an which is store in the Globsl memory. These global variables have a fixed
 memory.

Stack Memory:
Local variable are in the main() (a,b,c,ptr1,ptr2) are allocated on the stack
Integer variables uses 4 bytes of the stack memory.
The stack memory is automatically allocates variables and call them  where 
their  in  the scope.
   int *ptr1 = new int;

    int *ptr1=(int *)malloc(sizeof(int)*1);
    *ptr1=5;
    int a=3, b=5, c=100;
Heap Memory:
malloc() allocates  the memory on the heap for  dynamic storage
The ptr are stack variables that to the  heap memory.
The  heap memory must be manually managed with malloc() and  free().

Q3:Investigate the STACK, HEAP, CODE, and DATA segmentation areas of memory and explain their relationships to the code in detail.

Stack:
Contains: Local variables (a, b, c, ptr1, ptr2), function parameters (num1, num2), local variables in functions (temp)
 Size: Each integer = 4 bytes, each pointer = 4 bytes (on 32-bit systems)
 Management: Automatic LIFO (Last In, First Out) management
 Relationship: Used for all local variables and function call management
 
Heap:
Contains: Dynamically allocated memory via malloc() function.
Size: 5 bytes allocated for each of the two pointers
Management: Manual management required (malloc/free)
Relationship: Used when the program needs memory that come from far beyond function scope or when size isn't known at the time of
 compilation

Code:
Contains: The actual compiled machine  code for main() and adder() functions
Management:It`s read-only and  loaded when program starts
Relationship: Contains all executable instructions including function definitions

Data segment:
Contains global variables (g_num1 = 10)
Management: Fixed for program lifetime
Relationship: Stores global and static variables that exist within program execution.

