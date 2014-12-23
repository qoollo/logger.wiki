Logger configuration
======

## Configuration technics

There's 2 way to configure logger:
- from App.config,
- from source code.

### App.config

First of all you should put the logger configuration section to your App.config (or Web.config). Standard name for this section is 'LoggerConfigurationSection'.
The section can also be placed inside any section group you want.
To enable IntelliSense you can add XSD schema to you project (as file or from NuGet packet).

Sample App.config:

```XML
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="LoggerConfigurationSection" type="Qoollo.Logger.Configuration.LoggerConfigurationSectionConfigClass, Qoollo.Logger" allowExeDefinition="MachineToApplication" requirePermission="false" />
  </configSections>
  
  <LoggerConfigurationSection xmlns="Qoollo.Logger.Configuration.LoggerConfigurationSection_NS">
    <logger logLevel="TRACE">
      <asyncQueueWrapper maxQueueSize="4096">
        <groupWrapper>
          <emptyWriter />
          
          <consoleWriter logLevel="INFO"
            template="{DateTime}. {Level}. \n At {StackSource}.{Class}::{Method}.\n Message: {Message}. {Exception, prefix = '\n Exception: ', valueOnNull=''}\n\n"/>
          
          <fileWriter logLevel="DEBUG" fileNameTemplate="logs/{DateTime, format = yyyy-MM-dd}.log"
            template="{DateTime}. {Level}. \n At {StackSource}.{Class}::{Method}.\n Message: {Message}. {Exception, prefix = '\n Exception: ', valueOnNull=''}\n\n"/>
          
          <databaseWriter logLevel="INFO" connectionString="Data Source = (local); Database = LogsDb; Integrated Security=SSPI;" storedProcedureName="[dbo].[LogInsert]" />
          
          <asyncReliableQueueWrapper folderForTemporaryStore="net_rel">
            <networkWriter logLevel="DEBUG" serverAddress="127.0.0.1" />
          </asyncReliableQueueWrapper>
          
          <asyncReliableQueueWrapper folderForTemporaryStore="pipe_rel">
            <pipeWriter logLevel="DEBUG" pipeName="LogPipe" />
          </asyncReliableQueueWrapper>

          <patternMatchingWrapper pattern="{Level}">
            <match value="WARN">
              <fileWriter fileNameTemplate="logs/WarnOnly_{DateTime, format = yyyy-MM-dd}.log"/>
            </match>
            <default>
              <fileWriter fileNameTemplate="logs/PatternDefault_{DateTime, format = yyyy-MM-dd}.log"/>
            </default>
          </patternMatchingWrapper>
          
        </groupWrapper>
      </asyncQueueWrapper>
    </logger>
  </LoggerConfigurationSection>
  
</configuration>
```

To create logger from App.config you simply call 'Qoollo.Logger.CreateLoggerFromAppConfig(...)'.

### Source code

To configurate logger from source you can use configuration classes from namespace 'Qoollo.Logger.Configuration'. The root configuration class is 'LoggerConfiguration'. You can add any child writers and wrappers to this main configuration object.


To create logger from source code you simply call 'Qoollo.Logger.CreateLogger(...)'.


## Configuration parameters

Let's look at all configuration items and there parameters:
- **Root logger configuration** (LoggerConfiguration):
    - Level - minimal logging level for messages (supported levels: TRACE, DEBUG, INFO, WARN, ERROR, FATAL);
    - IsEnabled - is writing logs to targets enabled;
    - IsStackTraceEnabled - allow to extract additional information (Assembly and Type) from StackTrace;
    - Writer - single child writer (any real writer or wrapper);
- **Wrappers**:
    - Async queue wrapper - async logs writing:
       - MaxQueueSize - maximum size of queue;
       - IsDiscardExcess - if queue is overflowed the new messages will be dropped (true) or main thread will be blocked (false);
       - InnerWriter - single child writer (any real writer or wrapper);
    - Async reliable queue wrapper - async logs writing with temporary storage of logs on disk to prevent losses:
        - MaxQueueSize - maximum size of queue;
        - IsDiscardExcess - if queue is overflowed the new messages will be dropped (true) or main thread will be blocked (false);
        - FolderForTemporaryStore - folder for files on disk;
        - MaxFileSize - maximum size of single temporary file;
        - InnerWriter - single child writer (any real writer or wrapper);
    - Group wrapper - allow to group writers:
        - InnerWriters - any number of child writers and wrappers;
- **Writers**:
    - Empty writer - fake writer (not write to any logger storage);
    - Console writer - write logs messages to standard Console:
        - Level - minimal level of logs writed by this writer;
        - Template - log message pattern string;
    - File writer - write logs to text files:
        - Level - minimal level of logs writed by this writer;
        - Template - log message pattern string;
        - FileNameTemplate - pattern string for file names (each log message can be written to separate log file according to fileNameTemplate);
        - IsNeedFileRotate - enable file rotation;
        - Encoding - encoding of text file;
    - Pipe writer - send logs to Pipe server:
        - Level - minimal level of logs writed by this writer;
        - ServerName - address of server;
        - PipeName - unique name of pipe channel;
    - Network writer - send logs to network WCF service:
        - Level - minimal level of logs writed by this writer;
        - ServerAddress - address of server (ip or host name);
        - Port - service TCP port;
    - Database writer - write logs to MS SQL Server database:
        - Level - minimal level of logs writed by this writer;
        - ConnectionString - connection string to your database;
        - StoredProcedureName - name of stored procedure that adds log to your tables.





## Log message pattern string format



