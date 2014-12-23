Logger usage
======

## Creating logger

* To create logger instance from App.config just call:
```C#
var logger = Qoollo.Logger.LoggerFactory.CreateLoggerFromAppConfig("your name", "LoggerConfigurationSection");
```
* To create logger instance from configuration classes in source code use this method:
```C#
var logger =  Qoollo.Logger.LoggerFactory.CreateLogger("your name", configuration);
```
* To initialize global logger singleton (LoggerDefault) you can use this code:
```C#
Qoollo.Logger.LoggerDefault.LoadInstanceFromAppConfig();
// or
Qoollo.Logger.LoggerDefault.SetInstance(<already created logger>);
```

## Stacking loggers and automatic initialization



## Usage samples



