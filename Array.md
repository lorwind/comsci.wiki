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
 * Accessing/Updating
 * Insertion
 * Deletion

#### Accessing/Updating an element of array
We will be using index to access the the first element of array.
```cpp
 std::cout << myArray[0] << std::endl;
 myArray[0] = 5;  //Updating
```

#### Inserting an element
When inserting an element to a given index on an array, we first need to shift the elements to the right starting in the given index .

Basic Insertion algorithm for Array:
```cpp
void insertElement(int* arr, int arrSize, int element, int pos)
{
    for (int it = arrSize - 2; it >= pos; --it)
    {
        *(arr+it+1) = *(arr+it);
    }

    *(arr+pos) = element;
}
```

#### Deletion of element
Basically we will shift to the left the elements after the deleted element.

```cpp
void deleteElement(int* arr, int arrSize, int pos)
{
    for (int it = pos; it < arrSize; ++it)
    {
        *(arr + it) = *(arr + it + 1);
    }
    *(arr + (arrSize-1)) = 0;
}
```

#### Insertion and Deletion in ACTION
```cpp
#include <iostream>

void insertElement(int* arr, int arrSize, int element, int pos);
void deleteElement(int* arr, int arrSize, int pos);
void printArray(int* arr, int arrSize);

int main()
{
    int myArray[5] = {1,2,3,4,5};
    std::cout << "My Array" << std::endl;
    printArray(myArray,5);

    std::cout << "Delete 3rd element" << std::endl;
    deleteElement(myArray,5, 2);
    printArray(myArray,5);

    std::cout << "Insert 3 on 3rd element" << std::endl;
    insertElement(myArray,5, 3, 2);
    printArray(myArray,5);

    return 0;
}

void insertElement(int* arr, int arrSize, int element, int pos)
{
    for (int it = arrSize - 2; it >= pos; --it)
    {
        *(arr+it+1) = *(arr+it);
    }
    *(arr+pos) = element;
}

void deleteElement(int* arr, int arrSize, int pos)
{
    for (int it = pos; it < arrSize; ++it)
    {
        *(arr + it) = *(arr + it + 1);
    }
    *(arr + (arrSize-1)) = 0;
}

void printArray(int* arr, int arrSize)
{
    std::cout << "{ ";
    for (int it = 0; it < arrSize; ++it)
    {
        std::cout << *(arr+it) << (it ==  (arrSize-1) ? " " : ", ");
    }
    std::cout << "}" << "\n\n";
}
```

