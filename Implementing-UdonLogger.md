### 1) Create your class for implementing [UdonLogger](https://github.com/Varneon/VUdon-Logger/blob/main/Packages/com.varneon.vudon.logger/Runtime/Udon%20Programs/Abstract/UdonLogger.cs)

```csharp
namespace Examples
{
    // Inherit the abstract logger class
    public class MyCustomLogger : Varneon.VUdon.Logger.Abstract.UdonLogger
    {

    }
}
```

### 2) Implement the generic underlying log handler methods

```csharp
protected override void Log(LogType logType, object message)
{
    // Add your own handling for the incoming logs here
}

protected override void Log(LogType logType, object message, Object context)
{
    // Add your own handling for the incoming logs with context here
}

protected override void LogFormat(LogType logType, string format, params object[] args)
{
    // Add your own handling for the incoming formatted logs here
}

protected override void LogFormat(LogType logType, Object context, string format, params object[] args)
{
    // Add your own handling for the incoming formatted logs with context here
}
```