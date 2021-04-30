# `String`
* defined in header `"String/String.h"`

The class `String` provides support for strings in the engine. `String` is used to store characters dynamically as `std::string`.

|Type |Definition  |
|-----|------------|
|`String`|`String`|

# Member functions
## Constructor

## Destructor

## `operator=`

## Element Access
## Iterators
## Capacity
### `GetLength()`
```
size_t GetLength() const;
```

* Returns the number of characters in the string

#### Parameters
(none)

#### Return value
The number of characters in the string

#### Complexity
Constant

#### Notes
The elements are bytes (objets of type `char`), which are not the same as characters if a multibye encoding such as UTF-8 is used.

#### Example
* Samples/Main.cpp
```cpp
#include "Debug/Log.h"

int main()
{
    cave::String string("Hello, World!");
	assert(string.GetLength() == 13);

    return 0;
}
```

### Operations
### Search
### Non-member functions