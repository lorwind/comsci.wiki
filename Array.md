## Array
  **Array** is a container which can be use to store a **fix** number of data of **same type**.
  The data are stored on a contiguous block of memory, this means that each elements is on after another.
  
### Properties of an Array
 * Has a fix size.
 * Stores element in a contiguous memory location.
 * Accessing next element to the last results overflow.
 * We can access an element by using its index.
 * Index is the location on the element on array, it always starts with 0.

This is how we define an Array with size 5 in C++. We initialize all elements of the array to 0.
```cpp
#include <iostream>

int main()
{
    int myArray[5] = {0};
    return 0;
}
```

### Basic Operation
 * Accessing
 * Insertion
 * Deletion

#### Accessing an element of array
We will be using index to access the the first element of array.
```cpp
 std::cout << myArray[0] << std::endl;
```

#### Inserting an element
When inserting an element, we first need to access the element and use ***assignment operator*** to insert.
Here we insert int 5 to the last element.
```cpp
 myArray[4] = 5;
```


