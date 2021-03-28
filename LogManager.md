# What is `LogManager`?
LogManager is used to print log messages to console output

# How to use `LogManager`?
```cpp
LOGV(eLogChannel::CORE, "Hello, World!", std::cout);    // prints verbose log message "Hello, World!" to Core channel stdout
LOGD(eLogChannel::CORE, "Hello, World!", std::cout);    // prints debug log message "Hello, World!" to Core channel stdout
LOGI(eLogChannel::CORE, "Hello, World!", std::cout);    // prints informational log message "Hello, World!" to Core channel stdout
LOGW(eLogChannel::CORE, "Hello, World!", std::cout);    // prints warning log message "Hello, World!" to Core channel stdout
LOGE(eLogChannel::CORE, "Hello, World!", std::cout);    // prints error log message "Hello, World!" to Core channel stdout
LOGA(eLogChannel::CORE, "Hello, World!", std::cout);    // prints assert log message "Hello, World!" to Core channel stdout
```

# `LogManager`
* defined in header `"Debug/LogManager.h"`

The class `LogManager` provides support for logging messages in the engine.

## Global objects

|Type |Definition  |
|-----|------------|
|`Log`|`LogManager`|

## Member functions
### `SetVerbosity`
### `Verbose` / `LOGV`
### `Debug` / `LOGD`
### `Info` / `LOGI`
### `Warn` / `LOGW`
### `Error` / `LOGE`
### `Assert` / `LOGA`