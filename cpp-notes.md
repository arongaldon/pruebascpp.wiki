These are my brief notes about C++.

# Table of contents
- [void](#void)
- [Standard predefined macros](#standard-predefined-macros)
- [explicit](#explicit)
- [mutable](#mutable)
- [const member functions](#const-member-functions)
- [constexpr specifier](#constexpr-specifier)
- [Type alias, alias template](#type-alias-alias-template)
- [asserts](#asserts)
  - [assert](#assert)
  - [static_assert](#static_assert)
- [Casting](#casting)
  - [Integral promotion (widen)](#integral-promotion-widen)
  - [Floating-point promotion](#floating-point-promotion)
  - [Numeric conversion](#numeric-conversion)
  - [Arithmetic operations](#arithmetic-operations)
  - [C style casting](#c-style-casting)
  - [static_cast and static_pointer_cast](#static_cast-and-static_pointer_cast)
  - [dynamic_cast](#dynamic_cast)
  - [reinterpret_cast](#reinterpret_cast)
- [Inheritance](#inheritance)
  - [Access modifiers](#access-modifiers)
  - [Kinds of inheritance](#kinds-of-inheritance)
    - [Virtual inheritance and the diamond case](#virtual-inheritance-and-the-diamond-case)
  - [Hierarchy navigation](#hierarchy-navigation)
- [Virtual functions and runtime polymorphism](#virtual-functions-and-runtime-polymorphism)
  - [override](#override)
  - [override final](#override-final)
- [namespace](#namespace)
- [Free functions](#free-functions)
- [Forward declaration](#forward-declaration)
- [Abstract classes and virtual methods](#abstract-classes-and-virtual-methods)
- [Interface](#interface)
- [Code patterns design](#code-patterns-design)
  - [Singleton](#singleton)
  - [Adapter or legacy wrapper](#adapter-or-legacy-wrapper)
  - [Observer](#observer)
  - [Factory and Product Method, Virtual Constructor](#factory-and-product-method-virtual-constructor)
- [Smart pointers](#smart-pointers)
  - [std::auto_ptr](#stdautoptr)
  - [std:unique_ptr](#stduniqueptr)
  - [std:shared_ptr](#stdsharedptr)
- [Containers](#containers)
  - [Built-in array](#built-in-array)
  - [std::array](#stdarray)
  - [std::vector](#stdvector)
  - [std::unordered_set and std::set](#stdunorderedset-and-stdset)
  - [std::map](#stdmap)
  - [std::unordered_map](#stdunordered-map)
- [Nested classes](#nested-classes)
- [Placement new](#placement-new)
- [union](#union)
- [Warnings and errors](#warnings-and-errors)
- [std::variant](#stdvariant)
- [Good practices](#good-practices)
  - [Don't do nested if when there is a unique aim](#dont-do-nested-if-when-there-is-a-unique-aim)
  - [Use std::chrono to measure time](#use-stdchrono-to-measure-time)
  - [Don't use const with by-value arguments](#dont-use-const-with-by-value-arguments)
  - [When by-value and when by-reference](#when-by-value-and-when-by-reference)

# void

Can be used to ignore unused variable warning:

```cpp
(void)variable;
```

[void in learncpp](https://www.learncpp.com/cpp-tutorial/void/)

# Standard predefined macros

Predefined function-local variables:

* `__file__`: current source file (based on macro `__FILE__`).
* `__func__`: current function name (based on macro `__FUNC__`).
* `__line__`: current line in source file (based on macro `__LINE__`).

There are other non-standard macros like `__FUNCTION__`and `__PRETTY_FUNCTION__`.

[Predefined macros in cppreference](https://en.cppreference.com/w/cpp/preprocessor/replace#Predefined_macros)

[Predefined macros in Microsoft](https://docs.microsoft.com/en-us/cpp/preprocessor/predefined-macros?view=vs-2019)

[Predefined macros in riptutorial](https://riptutorial.com/cplusplus/example/4867/predefined-macros)

# explicit

```cpp
explicit Constructor(type1 arg1 [, args with default values])
{
}
```

Constructors and named conversion functions work like **implicit conversors** when having a single argument. Then the object variable can be initialized directly with the argument value.

With `explicit`, the conversion must be solved in the call.

_Keyword since C++11_

[explicit in cppreference](https://en.cppreference.com/w/cpp/language/explicit)

[explicit en geeksforgeeks](https://www.geeksforgeeks.org/g-fact-93)

[explicit in learncpp](https://www.learncpp.com/cpp-tutorial/9-13-converting-constructors-explicit-and-delete)

# mutable

```cpp
mutable type name;
```

Attribute that can be modified inside a **constant** method or object.

_Keyword_

[mutable in cppreference](https://en.cppreference.com/w/cpp/language/cv)

[mutable in geeksforgeeks](https://www.geeksforgeeks.org/c-mutable-keyword)

[mutable by Arne Mertz](https://arne-mertz.de/2017/10/mutable)

# const member functions

Any attribute won't allow its modification, except `mutable` ones.

```cpp
type method(arguments, ...) const;
```

[const member functions in cppreference](https://en.cppreference.com/w/cpp/language/member_functions#const-.2C_volatile-.2C_and_ref-qualified_member_functions)

[const member functions in geeksforgeeks](https://www.geeksforgeeks.org/const-member-functions-c)

[const member functions in learncpp](https://www.learncpp.com/cpp-tutorial/810-const-class-objects-and-member-functions)

# constexpr specifier

Compile-time constants.

[constexpr specifier in cppreference](https://en.cppreference.com/w/cpp/language/constexpr)

# Type alias, alias template

As always, typedef is available to create types.
From C++11, alias exists. It allows templates and in some cases, simplifies the code.

[type alias in cppreference](https://en.cppreference.com/w/cpp/language/type_alias)

[type alias in learncpp](https://www.learncpp.com/cpp-tutorial/46-typedefs-and-type-aliases)

# asserts

Preprocessing macros that verify a condition. When it is false, a descriptive message is shown and the execution is finished.
This is useful for debugging and detecting errors in execution time.

## assert

```cpp
#include <cassert>

#ifndef NDEBUG

assert(<cond> && "<obs>");

#endif
```
When this is false and we are in debug mode, we will obtain:
Assertion failed: <cond> && "<obs>", <fich>.cpp, line <lin>

## static_assert

Compilation time check.

_Keyword since C++11_

```cpp
static_assert(condition, "error message");
```

[static_assert in cppreference](https://en.cppreference.com/w/cpp/language/static_assert)

[static_assert in geeksforgeeks](https://www.geeksforgeeks.org/understanding-static_assert-c-11)

[static_assert in learncpp](https://www.learncpp.com/cpp-tutorial/7-12a-assert-and-static_assert)

# Casting

## Integral promotion (widen)

Conversion from int to long. No information is lost.

## Floating-point promotion

Conversion from float to double. No information is lost.

## Numeric conversion

From a numeric type to another one.

There would be overflows and decimals precision loss.

## Arithmetic operations

The result of an operation of `int` with a lower type (`char`, `short`...) is of `int` type.

In other cases, to avoid loss of precision, this is the priority order:
1. 	`long double`
2.	`double`
3.	`float`
4.	`unsigned long long`
5.	`long long`
6.	`unsigned long`
7.	`long`
8.	`unsigned int`
9.	`int`

`typeid()` tells us which type will prevail in any case.

Because integer values are not the same depending on the architecture, there is a library `cstdint` that offers fixed width integer types.

Using unsigned is rarely recommended.

[typeid in geeksforgeeks](https://www.geeksforgeeks.org/type-inference-in-c-auto-and-decltype)

## C style casting

Explicit casting using parentheses `(` `)`.

This is not checked at compile time, so it is better not to use it.

## const_cast

Remove `const` from a variable.

[const_cast in geeksforgeeks](https://www.geeksforgeeks.org/const_cast-in-c-type-casting-operators)

## static_cast and static_pointer_cast

Explicit casting checked at build time.

_Keyword since C++11_

```cpp
static_cast<type>(value)
```

For example, we can use the assignment during a pointers declaration:
```cpp
type *name = static_pointer_cast<type>(value);
```

[static_cast in learncpp](https://www.learncpp.com/cpp-tutorial/4-4a-explicit-type-conversion-casting)

[static_cast in cppreference](https://en.cppreference.com/w/cpp/language/static_cast)

[static_cast in geeksforgeeks](https://www.geeksforgeeks.org/static_cast-in-c-type-casting-operators)

## dynamic_cast

Used for **downcasting**: convert a pointer from a base class to a derived class explicitly and securely. If the base pointer was not pointing to a derived object, this will return a NULL value.
```cpp
Derived *pDeri = dynamic_cast<Derived*>(pBase);

If ( pDeri ) // != nullptr
{
    ...
}
```
[dynamic_cast in cppreference](https://en.cppreference.com/w/cpp/language/dynamic_cast)

[dynamic_cast in learncpp](https://www.learncpp.com/cpp-tutorial/12-9-dynamic-casting)

## reinterpret_cast

Only changes the type of the pointer.

[reinterpret_cast in cppreference](https://en.cppreference.com/w/cpp/language/reinterpret_cast)

[reinterpret_cast in geeksforgeeks](https://www.geeksforgeeks.org/reinterpret_cast-in-c-type-casting-operators)

# Inheritance

## Access modifiers

Used in the class declaration to configure the encapsulation of the members.
```cpp
public:
private:
protected:
```
In a class, the members without access modifier are treated as private.

## Kinds of inheritance

The `public` inheritance, which is the most used, only gives access to the `public` and `protected` members of the base class.

### Virtual inheritance and the diamond case

If one class inherits from other two that inherit from the same base class, two instances of that top class are created. If we need to share an only one for both paths to the top, declare the inheritance as **virtual**.

The most specific derived will be responsible of calling the most generic constructor. The intermediate will not call it again.

[Multiple inheritance in geeksforgeeks](https://www.geeksforgeeks.org/multiple-inheritance-in-c/)

## Hierarchy navigation

*Is Base a kind of a concrete Derived?*

We can use `dynamic_cast` to answer this question because it returns `nullptr` when the type is not expected.

```cpp
if (Derived1 *derivedPtr = std::dynamic_cast<Derived *>(basePtr))
{
    // basePtr is a pointer to a Derived1 object
}
else
{
    // basePtr is not a pointer to a Derived1 object
}
```

# Virtual functions and runtime polymorphism

Having a pointer of the base class to point to a derived class object, even if methods are redefined, the ones defined in the base class are called instead. To call the redefined methods, we must declare them as virtual.

This is **polymorphism**: with a generic pointer, we can call the defined method in the derived class of the referenced object.

## override

A virtual method is supposed to match exactly with the base method. If somethings is different, then the redefinition is silently not done. With `override` we explicitely expect the function to be redefined from base class.

## override final

With final, we avoid more redefinitions of the redefined function in derived methods from here.

# namespace

[cplusplus - namespaces](http://www.cplusplus.com/doc/tutorial/namespaces)

Sometimes the code looks cleaner thanks to using:

```cpp
using namespace name;
```

Don't use `using` in `.h` header files to avoid problems.

[cplusplus - avoiding "using namespace std" in header file](http://www.cplusplus.com/forum/beginner/25538)

# Free functions

A free Function is declared outside its class, but in the same namespace and with an object of the class as argument. Take into account that thanks to the ADL characteristic, the namespace can be ommited when calling the free function.

[fluentcpp - The Interface Principle in C++](https://www.fluentcpp.com/2017/06/20/interface-principle-cpp)

# Forward declaration

Declare a class or function before its real declaration. This solves cyclic dependencies.

# Virtual methods

```cpp
virtual type method()
{
    ...
};
```

Method that can be optionally reimplemented in derived classes. That's why it has a default implementation in the base class.

## Pure virtual methods

```cpp
virtual type method() = 0;
```

Virtual method with no direct implementation. Non-abstract derived classes must implement it.

# Abstract classes

```cpp
class Name()
{
    ...
    virtual method() = 0;
    ...
};
```

A class having at least one pure virtual method. It's not possible to create objects of abstract classes.

# Interface

An interface is an abstract class without attributes (variable members) and with all methods pure virtual (abstract methods). There is a virtual destructor, but using "{};" instead of " = 0;" just in the case that a delete is applied on the interface, so the derived class destructor will be called.
Derived non-abstract classes must declare every method, or they would become abstract because don't implementing an inherited abstract method. If a derived class declares one of the methods as abstract, the whole class will become abstract again.

# Code patterns design

## Singleton

A pointer declared as a `private` `static` attribute is initialized once with `new`.

A `public` `static` method returns the pointer to the unique object.

All constructors are `private` to avoid the creation of additional instances.

## Adapter or legacy wrapper

This allows modify the implementation of an interface to provide with a different behavior.

```cpp
class TheAdapter: public TheInterface, private TheLegacy
{
}
```

[adapter in geeksforgeeks](https://www.geeksforgeeks.org/adapter-pattern)

[adapter in source making](https://sourcemaking.com/design_patterns/adapter)

## Observer

When the subject object changes its state, it notifies to its observers.
 
## Factory and Product Method, Virtual Constructor

A static method in a singleton class returns an object of a chosen type. The class of that object inherits from the factory class.
 
# Smart pointers

Encapsulated pointer that is automatically deleted in the end of its scope.

## std::auto_ptr

Simplest smart pointer. Deprecated and riskful.

## std:unique_ptr

Object not shared with other classes.

## std:shared_ptr

Manage an object pointed by several `shared_ptr`. Internally, there is a counter to know when is time to delete the object.

# Containers

## Built-in array

Fixed size, stored in the stack.

```cpp
type name[size];
```

## std::array

Fixed size, stored in the stack. It can be directly copied and avoids pointer problems that can occur with a built-in array.

```cpp
std::array<type, size> name;
```
## std::vector

Dynamic size, stored in the heap.

## std::unordered_set and std::set

# std::map

Hash table. The member first returns the key, and second returns the value.
With an iterator variable we can access to each of the elements:
std::map<std::string, tipo>::iterator
For example, maps can be used to store the content read from a XML file.

## std::unordered_map

# Nested classes

A class declaration located inside the declaration of other class. In this way, we could hide a class that is not going to be used outside de container class. This is usually used with `struct`, `union` or `enum`.
if the nested class has public access, we could use it from outside with a double accesor: ClaseA::ClaseB.

# Placement new

```cpp
new(pointer to the preallocated memory) Class;
```

Create an object in a preallocated memory. We must call explicitly the destructor.

[new in cppreference](https://en.cppreference.com/w/cpp/language/new)

[Placement new in geeksforgeeks](https://www.geeksforgeeks.org/placement-new-operator-cpp/)

# union

```cpp
union N
{
    variables declarations;
}
```

Memory saving having several possible types using the same memory location. The biggest type size is reserved.

This is more used in C, because in C++ we have OO alternatives.

[union in cppreference](https://en.cppreference.com/w/cpp/language/union)

[union in c at geeksforgeeks](https://www.geeksforgeeks.org/union-c/)

# Warnings and errors

* _member_ will be initialized after: the initialization in the constructor should follow the same order as the declaration of members in the class.

# std::variant

class template to make a type safe union.

_In the std library since C++17_

[variant in cppreference](https://en.cppreference.com/w/cpp/utility/variant)

[variant in Bartek's coding blog](https://www.bfilipek.com/2018/06/variant.html)

# Good practices

## Don't do nested if when there is a unique aim

For example, in this exercise:

[arongaldongines's solution to Leap in the C++ Track](https://exercism.io/tracks/cpp/exercises/leap/solutions/69dcc000506444398f5e90faac5498d2)

Because there is only one interesting path to reach or not, avoid having purposeless paths in this way:

```cpp
if (year % 4 == 0 &&
   (year % 100 != 0 || year % 400 == 0))
```
## Use std::chrono to measure time

Before trying to improve the efficiency of a code, it's a good idea to measure the duration to confirm the improvement.

```cpp
auto tStart = std::chrono::high_resolution_clock::now();
// code
auto tFinish = std::chrono::high_resolution_clock::now();
std::cout<<std::chrono::duration_cast<std::chrono::milliseconds>(tFinish - tStart).count()<<" ms."<<std::endl;
```
## Don't use const with by-value arguments

This improves the abstraction: to hide implementation details.

## When by-value and when by-reference

Try to use by-value when the object size is less than or equal to the size of an `int`.
