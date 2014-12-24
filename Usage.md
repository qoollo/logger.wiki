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


## Usage samples

Commonly used methods:
```C#
public class SampleClass
{
    public void SampleMethod()
    {
        try
        {
            // One can check is required log level enabled
            if (LoggerDefault.Instance.IsTraceEnabled)
            {
                // Simple trace message
                LoggerDefault.Instance.Trace("Trace message"); 
            }
            // Formatted message at Trace level (formatting supported for any LogLevel)
            LoggerDefault.Instance.TraceFormat("Trace message. Some value = {0}", -1);
            // Message with context 
            LoggerDefault.Instance.Debug("Debug message", "context");
            LoggerDefault.Instance.Info("Info message");
            LoggerDefault.Instance.Warn("Warn message");
            LoggerDefault.Instance.Error("Error message");
            // Passing LogLevel as parameter
            LoggerDefault.Instance.Log(LogLevel.Info, "Log message");
        }
        catch (Exception ex)
        {
            // Message with attached exception (exception can be attached at any LogLevel)
            LoggerDefault.Instance.Fatal(ex, "Unhandled exception");
            throw;
        }
    }
}
```


Per class logger creation (Class, Namespace and Assembly parameters added to log messages):
```C#
public class SampleClass
{
    private static readonly Logger _logger = LoggerDefault.Instance.GetThisClassLogger();

    public void SampleMethod()
    {
         // ..........
    }
}
```


## Stacking loggers and automatic initialization


