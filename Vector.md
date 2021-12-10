# Overview
Vectors are an abstract data structure which represent arrays of dynamic length. They allow you to add elements to the end of the array, are indexed and support getting/setting elements via index, and dynamically resize themselves when their capacity is full.

# Quick Start
To begin, type `#include "vector.h"` at the top of the file where the vector will be necessary. 


This example creates a new vector which will store integers with an initial capacity of 8 elements. When the program is complete, the vector should be destroyed. 
```C
vector *int_vec = vector_create(8, sizeof(int));
// Code involving vectors 
vector_destroy(int_vec); 
```

Here is how you add, get, and set elements in the vector: 
```C
vector_add(int_vec, int, 5); // Adds the number '5' to the end of our previously-created vector. 
printf("Value: %d\n", vector_get(int_vec, int, 0)); // Gets the value at index 0, which displays 'Value: 5'
vector_set(int_vec, int, 8, 0); // Sets the value at index 0 to 8.
printf("Value: %d\n", vector_get(int_vec, int, 0)); // Now displays 'Value: 8'
```

Vectors dynamically resize themselves. This program creates a vector with elements between 0 and 100:
```C
vector *v = vector_create(8, sizeof(int)); 

// Add elements to list
for (int i = 0; i <= 100; i++)
      vector_add(v, int, i); 

// Displays contents of vector. In this case, "[0, 1, 2, 3, 4, ..., 100]", without the ellipses. 
char vstr[512]; 
vector_string(v, "%d", vstr); 
printf("Vector: %s\n", vstr); 

vector_destroy(v); 
```

# Example 
An example program which demonstrates the capabilities of this vector is given in the file `tests/vector_test.c`. If you want to test it out, you can download the project, navigate to the `tests` folder, run the "make vector" command or compile the project manually, and view the output.