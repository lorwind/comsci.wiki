### Singleton
Is a design pattern that limits the class to have **One and only one** instance/object.


#### Basic implementation of Singleton:
```cpp
#include <iostream>

class Singleton
{
public:
    ~Singleton();
    static Singleton* getInstance();
    void instanceAddress();

private:
    Singleton(); //Default constructor
    Singleton(const Singleton&) = delete; //Copy-constructor
    Singleton& operator=(const Singleton&) = delete; //Assignment Operator
};

Singleton::Singleton()
{
    std::cout << "Singleton created" << std::endl;
}

Singleton::~Singleton()
{
    std::cout << "Singleton destroyed" << std::endl;
}

Singleton* Singleton::getInstance()
{
    static Singleton* instance = new Singleton();
    std::cout << "My Singleton instance address: " << instance << std::endl;
    return instance;
}


int main()
{
    Singleton* singleton = Singleton::getInstance();
    Singleton* singleton_copy = Singleton::getInstance();
    Singleton* singleton_assignment;
    singleton_assignment = singleton;  // It's fine because the pointer and not the object was assigned

    return 0;
}


```