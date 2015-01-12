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

### Per class logger
In this mode 'Class', 'Namespace' and 'Assembly' parameters added to log messages from current type:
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
It is a good practice to create separate logger singleton in every assembly. This reduces the level of coupling. With our logger you can stack that singletons (each logger will wrap the higher level logger).


Here is the sample of Logger singleton:
```C#
/// <summary>
/// Local assembly logger
/// </summary>
internal class Logger : Qoollo.Logger.Logger
{
    private static Logger _instance = new Logger(Qoollo.Logger.LogLevel.FullLog, GetEmptyLogger());
    /// <summary>
    /// Singleton instance
    /// </summary>
    public static Logger Instance
    {
        get { return _instance; }
    }

    /// <summary>
    /// Logger initialization method
    /// </summary>
    /// <param name="innerLogger">Parent logger</param>
    [Qoollo.Logger.LoggerWrapperInitializationMethod]
    public static void Init(Qoollo.Logger.ILogger innerLogger)
    {
        _instance = new Logger(innerLogger.Level, innerLogger);

        //InitializeLoggerInAssembly(_instance, typeof(<any type in dependent assembly>).Assembly);
    }

    private Logger(Qoollo.Logger.LogLevel logLevel, Qoollo.Logger.ILogger innerLogger)
        : base(logLevel, "Module name", innerLogger)
    {
    }
}
```

To simplify the initialization of stacked loggers you can use the 'Qoollo.Logger.Initialization.Initializer' class:
```C#
Qoollo.Logger.Initialization.Initializer.InitializeLoggerInAssembly(logger, typeof(<any public type in dependent assembly>).Assembly);
```
It scans the supplied assembly for classes inherited from 'Qoollo.Logger.Logger' and call their initialization method (method tagged with 'Qoollo.Logger.LoggerWrapperInitializationMethod' attribute).
