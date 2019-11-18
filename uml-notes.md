# Association

ClassA ---→ ClassB

A pointer to ClassB object is declared as attribute in ClassA, but the object is created outside ClassA.

```cpp

Class B
{
};

Class A
{
public:
    A(B *b) : b_(b)
    {
    }

private:
    B *b_;
};

```

# Aggregation

ClassA ◊--- ClassB

A pointer to ClassB object is declared as attribute in ClassA, and it is created inside ClassA.

```cpp

Class B
{
};

Class A
{
public:
    A()
    {
        b_ = new B();
    }

    ~A()
    {
        delete b_;
    }

private:
    B *b_;
};

```

# Composition

ClassA ♦--- ClassB

ClassB object is declared as attribute in ClassA.

```cpp

Class B
{
};

Class A
{
public:
    A()
    {
    }

private:
    B b_;
};

```
