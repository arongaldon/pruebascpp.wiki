This is a list of briefly described concepts from C++ language.

Each of them has a short description, the standard version since the concept exists and some links to more detailed and accurate information.

# Table of contents
- [Table of contents](#table-of-contents)
- [Ignore unused variable warning](#ignore-unused-variable-warning)
- [Standard predefined macros](#standard-predefined-macros)
- [explicit](#explicit)
- [mutable](#mutable)
- [const member functions](#const-member-functions)
- [constexpr specifier](#constexpr-specifier)
- [std::map](#stdmap)
- [Type alias, alias template](#type-alias-alias-template)
- [asserts](#asserts)
  - [assert](#assert)
  - [static_assert](#staticassert)
- [Casting](#casting)
  - [Integral promotion (widen)](#integral-promotion-widen)
  - [Floating-point promotion](#floating-point-promotion)
  - [Numeric conversion](#numeric-conversion)
  - [Arithmetic operations](#arithmetic-operations)
  - [C style casting](#c-style-casting)
  - [static_cast and static_pointer_cast](#staticcast-and-staticpointercast)
  - [dynamic_cast](#dynamiccast)
  - [reinterpret_cast](#reinterpretcast)
- [Inheritance](#inheritance)
  - [Access modifiers](#access-modifiers)
  - [Kinds of inheritance](#kinds-of-inheritance)
    - [Virtual inheritance and the diamond case](#virtual-inheritance-and-the-diamond-case)
  - [Hierarchy navigation](#hierarchy-navigation)
- [Virtual functions and runtime polymorphism](#virtual-functions-and-runtime-polymorphism)
  - [override](#override)
- [namespace](#namespace)
- [Free functions](#free-functions)
- [Forward declaration](#forward-declaration)
- [Abstract classes and virtual methods](#abstract-classes-and-virtual-methods)
- [Interface (pure abstract class)](#interface-pure-abstract-class)
- [Code patterns design](#code-patterns-design)
  - [Singleton](#singleton)
  - [Adapter or wrapper](#adapter-or-wrapper)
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
  - [std::unordered_map and std::map](#stdunorderedmap-and-stdmap)
- [Nested classes](#nested-classes)
- [Placement new](#placement-new)
- [union](#union)
- [Warnings and errors](#warnings-and-errors)
- [std::variant](#stdvariant)
- [Good practices](#good-practices)
  - [Don't do nested if when there is a unique aim](#dont-do-nested-if-when-there-is-a-unique-aim)
  - [Use std::chrono to measure time](#use-stdchrono-to-measure-time)

# Ignore unused variable warning

```cpp
(void)variable;
```

# Standard predefined macros

`__file__`: current source file.

`__func__`: current function name.

`__line__`: current line in source file.

There are other non-standard macros like `__FUNCTION__`and `__PRETTY_FUNCTION__`.

# explicit

Avoids **implicit conversions** of arguments in a constructor or conversion function.

_Keyword since C++11_

[explicit in cppreference](https://en.cppreference.com/w/cpp/language/explicit)

[explicit en geeksforgeeks](https://www.geeksforgeeks.org/g-fact-93)

[explicit in learncpp](https://www.learncpp.com/cpp-tutorial/9-13-converting-constructors-explicit-and-delete)

# mutable

Attribute that can be modified inside a **constant** method or object.

_Keyword_

[mutable in cppreference](https://en.cppreference.com/w/cpp/language/cv)

[mutable in geeksforgeeks](https://www.geeksforgeeks.org/c-mutable-keyword)

[mutable by Arne Mertz](https://arne-mertz.de/2017/10/mutable)

# const member functions

Any attribute will allow its modification, except `mutable` ones.

```cpp
type method(arguments, ...) const;
```

[const member functions in cppreference](https://en.cppreference.com/w/cpp/language/member_functions#const-.2C_volatile-.2C_and_ref-qualified_member_functions)

[const member functions in geeksforgeeks](https://www.geeksforgeeks.org/const-member-functions-c)

[const member functions in learncpp](https://www.learncpp.com/cpp-tutorial/810-const-class-objects-and-member-functions)

# constexpr specifier

Compile-time constants.

[constexpr specifier in cppreference](https://en.cppreference.com/w/cpp/language/constexpr)

# std::map

Hash table. The member first returns the key, and second returns the value.
With an iterator variable we can access to each of the elements:
std::map<std::string, tipo>::iterator
For example, maps can be used to store the content read from a XML file.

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

assert(<cond> && “<obs>”);

#endif
```
When this is false and we are in debug mode, we will obtain:
Assertion failed: <cond> && “<obs>”, <fich>.cpp, line <lin>

## static_assert

Compilation time check.

_Keyword since C++11_

```cpp
static_assert(<condition>, “<error message>”);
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

## static_cast and static_pointer_cast

Explicit casting checked at build time.

_Keyword since C++11_

```cpp
static_cast<<type>>(<value>)
```
For example, we can use the assignment during a pointers declaration:
```cpp
<type> *<name> = static_pointer_cast<<type>>(<value>);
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

Si dos clases base heredan de una misma clase, se crearán dos instancias de dicha clase.
Si queremos que sólo se cree una compartida por ambas, indicar virtual en la herencia de las clases intermedias. La derivada más específica será la encargada de llamar al constructor de la base común a sus bases. La llamada al constructor base desde las intermedias será ignorada cuando se use la derivada más específica.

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

Si redefinimos una función heredada, pero se referencia el objeto con un puntero del padre, se usará el método más general, el de la base, aunque la tengamos redefinida en las derivadas.

Al declarar la función como virtual, se consigue que tanto con puntero de la base como con punteo de la derivada se use la versión más específica del método.

Esto es el polimorfismo: podemos trabajar con punteros de clase base, pero gracias a virtual  la respuesta a una llamada (método con mismos parámetros) será diferente según la clase derivada efectiva del objeto.

## override

Las funciones virtuales deben coincidir totalmente para hacerse efectivas. Para recibir un error cuando una función virtual no está redefiniendo a otra por este motivo, añadir en la declaración la palabra override.
override final
Si no queremos que nuestras derivadas redefinan más veces el método, añadir final.

# namespace

[cplusplus - namespaces](http://www.cplusplus.com/doc/tutorial/namespaces)

Sometimes the code looks cleaner thanks to using:

```cpp
using namespace name;
```

Don't use `using` in `.h` header files to avoid problems.

[cplusplus - avoiding "using namespace std" in header file](http://www.cplusplus.com/forum/beginner/25538)

# Free functions

Los métodos públicos que podrían funcionar igual de bien aprovechando otros métodos públicos podemos declararlos como funciones libres, fuera de la declaración de la clase. El namespace será quien nos acote las funciones en el ámbito de la clase. Aunque gracias a la característica ADL de C++ no necesitaremos indicarlo:
 namespace::función(objeto);

[fluentcpp - The Interface Principle in C++](https://www.fluentcpp.com/2017/06/20/interface-principle-cpp)

# Forward declaration

Se usa para poder referenciar una función o clase desde otra que se declara antes que la misma. Es una declaración (como en el .h).

# Abstract classes and virtual methods

Tienen algún método virtual puro. En ese momento, es imposible crear instancias de la clase directamente.
Un método virtual normal obliga a las clases derivadas por herencia a reimplementarla, pero sigue existiendo una implementación en la clase base.
Un método virtual puro (abstract function) no tiene implementación en la clase base. Sólo se puede usar en las derivadas. Se declara así:
virtual tipo función() = 0;

# Interface (pure abstract class)

An interface is a class without attributes (variable members) and with every method pure virtual (abstract method). There is a virtual destructor, but using {} instead of = 0 just in the case that a delete is applied on the interface, so the derived class destructor will be called.
Derivated classes from the interface must declare every method. If a derivated class declares one of the methods as abstract again, the whole class will become abstract again.

# Code patterns design

## Singleton

A pointer declared as a `private` `static` attribute is initialized once with `new`.

A `public` `static` method returns the pointer to the unique object.

All constructors are `private` to avoid the creation of additional instances.

## Adapter or wrapper

Se usa una clase Adapter que hereda de un interfaz genérico. Dicha clase requiere en su constructor un puntero al objeto adaptee, de modo que modificamos y combinamos su comportamiento con la interfaz sin afectar a la clase de dicho objeto.
De este modo, nuestras clases pueden funcionar con la consola TCL.
 
## Observer

When the subject object changes its state, it notifies to its observers.
 
## Factory and Product Method, Virtual Constructor

A static method in a singleton class returns an object of a chosen type. The class of that object inherits from the factory class.
 
# Smart pointers

Mediante una clase de composición se puede encapsular un puntero de modo que al finalizar el ámbito del objeto se llama al destructor automáticamente, donde se realizar el delete del puntero.

## std::auto_ptr

Es la forma más simple de smart pointer, pero está en desuso por sus riesgos.

## std:unique_ptr

Para gestionar un objeto que no será compartido con otras clases. Sólo se usa desde la clase que lo creó.

## std:shared_ptr

Para gestionar un único objeto apuntado por diversos shared_ptr. Se mantiene un contador de dichos Smart pointers que apuntan al objeto en un momento dado.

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

## std::unordered_map and std::map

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

Before trying to improve the efficiency of a code, it's a good idea to do time measurements to confirm that everything works better after the change.

```cpp
auto tStart = std::chrono::high_resolution_clock::now();
// code
auto tFinish = std::chrono::high_resolution_clock::now();
std::cout<<duration_cast<milliseconds>(tFinish - tStart).count()<<" ms."<<std::endl;
```
