# `String`
* defined in header `"String/String.h"`

The class `String` provides support for strings in the engine. `String` is used to store characters dynamically as `std::string`.

|Type |Definition  |
|-----|------------|
|`String`|`String`|

# Member functions

|Name|Description|
|---|---|
|[(constructor)](#user-content-constructor)|constructs a `String`<br>(public member function)|
|[(destructor)](#user-content-destructor)|destroys the string, deallocating internal storage if used<br>(public member function)|
|[`operator=`](#user-content-operator)|assigns values to the string<br>(public member function)|

* Element access

|Name|Description|
|---|---|
|[`GetCString`](#user-content-getcstring)|returns a non-modifiable standard C character array version of the string<br>(public member function)|

* Capacity

|Name|Description|
|---|---|
|[`GetLength`](#user-content-getlength)|returns the number of characters<br>(public member function)|

* Operations

|Name|Description|
|---|---|
|[`RemoveAt`](#user-content-removeat)|removes characters<br>(public member function)|
|[`Append`](#user-content-append)|appends characters to the end<br>(public member function)|
|[`operator+=`](#user-content-operator)|appends characters to the end<br>(public member function)|
|[`operator+`](#user-content-operator)|concatenates two strings<br>(public member function)|

* Search

|Name|Description|
|---|---|
|[`IndexOf`](#user-content-indexof)|find characters in the string<br>(public member function)|
|[`LastIndexOf`](#user-content-lastindexof)|find the last occurrence of a substring<br>(public member function)|

* Non-member functions
	* Input / output

|Name|Description|
|---|---|
|[`operator<<`](#user-content-operator)|performs stream output on strings<br>(function)|

### Constructor
```cpp
String();						// (1)
String(const char* s);			// (2)
String(const String& other);	// (3)
```

Constructs new string from a variety of data sources
1. Default constructor. Constructs empty string (zero size and capacity). If no allocator is supplied, allocator is obtained from the Core Memory Pool.
2. Constructs the string with the contents initialized with a copy of the null-terminated character string pointer to by `s`. The length of the string is determined by the first null character.
3. Copy constructor. Constructs the string with a copy of the contents of other.

#### Paramters
|Parameters|Description|
|---|---|
|`s`|pointer to an array of characters to use as source to initialize the string with
|`other`|another string to use as source to initialize the string with

#### Complexity
1. Constant
2. Linear in length of `s`
3. Linear in size of `other`

#### Example
```cpp
#include "String/String.h"

int main()
{
	{
		cave::String string;
		assert(string.GetLength() == 0ul);
	}

	{
		cave::String string("C-style\0string");
		std::cout << string << '\n';	// "C-style"
	}

	{
		cave::String const other("Hello");
		cave::String string(other);
		std::cout << string << '\n';	// "Hello"
	}

	return 0;
}
```

Output:
```
C-style
Hello
```

### `operator=`
```cpp
String& operator=(const String& str);	// (1)
String& operator=(const char* s);		// (2)
```

Replaces the contents of the string
1. Replaces the contents with a copy of `str`
2. Replaces the contents with those of null-terminated character string pointed to by `s`

#### Parameters

|Parameters|Description|
|---|---|
|`str`|string to be used as source to initialize the string with|
|`s`|pointer to a null-terminated character string to use as source to initialize the string with|

#### Return value
```cpp
*this
```

#### Complexity
1. Linear in size of `str`
2. Linear in size of `s`

#### Example
```cpp
#include "String/String.h"

int main()
{
	cave::String str1;
	cave::String str2("alpha");

	// (1) operator=(const String&);
	str1 = str2;
	std::cout << str1 << ' '	// "alpha"
			  << str2 << '\n';	// "alpha"

	// (2) operator=(const char*);
	str1 = "beta";
	std::cout << str1 << '\n';	// "beta"

	return 0;
}
```

Possible output:
```
alpha alpha
beta
```

## Element Access
const char* GetCString() const;
int IndexOf(const char* s);
		int LastIndexOf(const char* s);
## Iterators
## Capacity
### `GetLength()`
```cpp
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
void Append(const char* s);
String operator+(const String& other) const;
bool RemoveAt(size_t i);
bool operator==(const String& rhs) const;
String& operator+=(const String& rhs);
String& operator+=(const char* rhs);
void ToLower();
void ToUpper();
### Search
### Non-member functions