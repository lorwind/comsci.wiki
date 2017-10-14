### Abstract Factory

#### Basic implementation:
```cpp
#include <iostream>
#include <string>

class Animal
{
public:
    virtual void getName() = 0;
    virtual ~Animal(){};
};

class Cat : public Animal
{
public:
    virtual void getName();
};

class Dog : public Animal
{
public:
    virtual void getName();
};

void Cat::getName()
{
    std::cout << "Cat: Meoooowww Meoowww!" << std::endl;
}

void Dog::getName()
{
    std::cout << "Dog: Arrfff Arfff!" <<std::endl;
}


class AbstractFactory
{
   public:
       static Animal* newInstance(const std::string& animal);
};

Animal* AbstractFactory::newInstance(const std::string& animal)
{
    if ("dog" == animal)
        return new Dog();
    if ("cat" == animal)
        return new Cat();
}


int main()
{
    Animal* myDog = AbstractFactory::newInstance("dog");
    myDog->getName();

    Animal* myCat = AbstractFactory::newInstance("cat");
    myCat->getName();

    return 0;
}
```