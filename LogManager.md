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

## Examples
```cpp
LOGV(eLogChannel::CORE, "Hello, World!", std::cout);    // prints verbose log message "Hello, World!" to Core channel stdout
LOGD(eLogChannel::CORE, "Hello, World!", std::cout);    // prints debug log message "Hello, World!" to Core channel stdout
LOGI(eLogChannel::CORE, "Hello, World!", std::cout);    // prints informational log message "Hello, World!" to Core channel stdout
LOGW(eLogChannel::CORE, "Hello, World!", std::cout);    // prints warning log message "Hello, World!" to Core channel stdout
LOGE(eLogChannel::CORE, "Hello, World!", std::cout);    // prints error log message "Hello, World!" to Core channel stdout
LOGA(eLogChannel::CORE, "Hello, World!", std::cout);    // prints assert log message "Hello, World!" to Core channel stdout
```