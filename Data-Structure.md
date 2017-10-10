### Introduction
The purpose of this wiki is to explain the different types of data structure

### What is a Data structure ?
 A data structure is a container that holds and manages data.

### What are the different types of Data Structure?
 Data Structure is basically divided in two types: Linear Data Structure and Non-linear Data Structure

#### Linear Data Structure

    * Array
    * Linked-list
    * Queue
    * Stack
#### Non-linear Data Structure

    * Tree
    * Graph

### Array
  An array is a container which can be use to store a fix number of data of same type.
  The data are stored on a contiguous[each memory is adjacent to each other] block of memory.
  
  The example below defines and initialized array with 5 elements

```cpp
#include <iostream>

int main()
{
    /*
    *  The 5 between square bracket tells the compiler
    *  to create an array which can store five elements of type int
    */
    int myArray[5] = {1,2,3,4,5};

    std::cout << myArray[0] << std::endl;
    std::cout << myArray[1] << std::endl;
    std::cout << myArray[2] << std::endl;
    std::cout << myArray[3] << std::endl;
    std::cout << myArray[4] << std::endl;
 
    return 0;
}
```

  Array consist of an index which is basically the location of the element.

  Important Note:
  * Array has a fixed size
  * We can access an element by using index
  * Index starts with 0
 