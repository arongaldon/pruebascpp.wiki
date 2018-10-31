This is a brief manual where I am collecting my knowledge about unit testing with Google Test.

# GTest in Visual Studio Code

1. Install Visual Studio Code with these extensions:

* C/C++
* CMake
* GoogleTest Adapter

2. Open the folder of the project to test.

3. Create a folder gtest in the same path level as the source to test.

4. Add configuration to debug the tests, setting the path of the GTest executable in the property "program".

# GTest CMake configuration

It is possible to configure the CMake project to automatically download the Google Test libraries.

I did an example: [baseball example CMakeLists.txt](https://github.com/arongaldon/pruebascpp/blob/master/baseball/CMakeLists.txt)

More info in [Building GoogleTest and GoogleMock directly in a CMake project](https://crascit.com/2015/07/25/cmake-gtest/)

# GTest case

A case in Google Test is a set of tests.

A test case is normally testing a single class in a single file.

1. Create a file `gtest/ClassGtest.cpp` where *Class* is the one being tested. 

2. At least, we have to include:

```cpp
#include "gtest/gtest.h"
```

3. One or more *fixtures* class are usually present to have sample data prepared for some tests:

```cpp
class FixtureGtest: public ::testing::Test
{
    protected:

    virtual void SetUp() override
    {

    }

    virtual void TearDown() override
    {

    }
}
```

4. One or more tests, than can use a fixture, must be defined in way:

```cpp
TEST_F(FixtureGtest, WhenAction_ThenResult)
{

}
```
