# `LogManager`
* defined in header `"Debug/LogManager.h"`

The class `LogManager` provides support for logging messages in the engine. `LogManager` is used to print log messages to console output

## Global objects

|Type |Definition  |
|-----|------------|
|`Log`|`LogManager`|

## Member functions
### `SetVerbosity`
```cpp
static void SetVerbosity(eLogVerbosity verbosity);
```

Sets the current verbosity level.

#### Parameters
`verbosity` - verbosity level to set

#### Example
```cpp
#include "Core.h"

int main()
{
    Log::SetVerbosity(eLogVerbosity::DEBUG);

    return 0;
}
```


### `Verbose` / `LOGV`
```cpp
static void Verbose(
	eLogChannel channel,
	const char* fileName,
	const char* functionName,
	int32_t lineNumber,
	const char* message,
	std::ostream& os = std::cout
);
#define LOGV(channel, message, os) cave::LogManager::Verbose(channel, __FILE__, __func__, __LINE__, message, os)
```

Prints verbose log message in white color to corresponding channel's `stdout`.

#### Example
* Samples/Main.cpp
```cpp
#include "Debug/LogManager.h"

int main()
{
    LOGV(eLogChannel::CORE, "Hello, World!", std::cout);

    return 0;
}
```

Output:
```
Core/V/../../../Samples/Main.cpp/main/line:5 :    Hello, World!
```

### `Debug` / `LOGD`
```cpp
static void Debug(
	eLogChannel channel,
	const char* fileName, 
	const char* functionName, 
	int32_t lineNumber, 
	const char* message, 
	std::ostream& os = std::cout
);
#define LOGD(channel, message, os) cave::LogManager::Debug(channel, __FILE__, __func__, __LINE__, message, os)
```

Prints debug log message in green color to corresponding channel's `stdout`.

#### Example
* Samples/Main.cpp
```cpp
#include "Debug/LogManager.h"

int main()
{
    LOGD(eLogChannel::CORE, "Hello, World!", std::cout);

    return 0;
}
```

Output:
```
Core/D/../../../Samples/Main.cpp/main/line:5 :    Hello, World!
```

### `Info` / `LOGI`
```
static void Info(
	eLogChannel channel, 
	const char* fileName, 
	const char* functionName, 
	int32_t lineNumber, 
	const char* message, 
	std::ostream& os = std::cout
);
#define LOGI(channel, message, os) cave::LogManager::Info(channel, __FILE__, __func__, __LINE__, message, os)
```

Prints informational log message in yellow color to corresponding channel's `stdout`.

#### Example
* Samples/Main.cpp
```cpp
#include "Debug/LogManager.h"

int main()
{
    LOGI(eLogChannel::CORE, "Hello, World!", std::cout);

    return 0;
}
```

Output:
```
Core/I/../../../Samples/Main.cpp/main/line:5 :    Hello, World!
```

### `Warn` / `LOGW`
```cpp
static void Warn(
	eLogChannel channel, 
	const char* fileName, 
	const char* functionName, 
	int32_t lineNumber, 
	const char* message, 
	std::ostream& os = std::cout
);
#define LOGW(channel, message, os) cave::LogManager::Warn(channel, __FILE__,__func__,  __LINE__, message, os)
```

Prints warning log message in magenta color to corresponding channel's `stdout`.

#### Example
* Samples/Main.cpp
```cpp
#include "Debug/LogManager.h"

int main()
{
    LOGW(eLogChannel::CORE, "Hello, World!", std::cout);

    return 0;
}
```

Output:
```
Core/W/../../../Samples/Main.cpp/main/line:5 :    Hello, World!
```

### `Error` / `LOGE`
```cpp
static void Error(
	eLogChannel channel, 
	const char* fileName, 
	const char* functionName, 
	int32_t lineNumber, 
	const char* message, 
	std::ostream& os = std::cout
);
#define LOGE(channel, message, os) cave::LogManager::Error(channel, __FILE__, __func__, __LINE__, message, os)
```
Prints error log message in magenta color to corresponding channel's `stdout`.

#### Example
* Samples/Main.cpp
```cpp
#include "Debug/LogManager.h"

int main()
{
    LOGE(eLogChannel::CORE, "Hello, World!", std::cout);

    return 0;
}
```

Output:
```
Core/E/../../../Samples/Main.cpp/main/line:5 :    Hello, World!
```

### `Assert` / `LOGA`
```cpp
static void Assert(
	eLogChannel channel, 
	const char* fileName, 
	const char* functionName, 
	int32_t lineNumber, 
	const char* message, 
	std::ostream& os = std::cout
);
#define LOGA(channel, message, os) cave::LogManager::Assert(channel, __FILE__, __func__, __LINE__, message, os)
```

Prints assert log message in magenta color to corresponding channel's `stdout`.

#### Example
* Samples/Main.cpp
```cpp
#include "Debug/LogManager.h"

int main()
{
    LOGA(eLogChannel::CORE, "Hello, World!", std::cout);

    return 0;
}
```

Output:
```
Core/A/../../../Samples/Main.cpp/main/line:5 :    Hello, World!
```