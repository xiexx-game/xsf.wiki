框架中封装了日志`XSFLog`，实现的原理很简单，就是启动了一个线程，通过无锁队列，把文本日志写入到一个文件中。没有特别高级的功能，基本满足日常使用。

The framework encapsulates the log `XSFLog`, the principle of implementation is very simple, is to start a thread, through the lockless queue, the text log is written to a file. There is no particularly advanced function, basically meet the daily use.

`XSFLog`主要是接管了unity的`Debug.Logs`，这样可以方便我们查看移动平台运行时的日志，在Init函数中注册了`UnityEngine.Application.logMessageReceived`，当然你也可以直接调用`Push`函数来写入一条日志。

`XSFLog` mainly took charge of the unity of the `Debug.Logs`, this allows us to view the logs of the mobile platform when it is running. In the Init function registered unity log event `UnityEngine.Application.logMessageReceived`, of course you can also directly call `Push` function to write a log.

```
public void Init()
{
    ...
    ...

    UnityEngine.Application.logMessageReceived += HandleLog;
}

void HandleLog(string logString, string stackTrace, LogType type)
{
    if (type == LogType.Log || type == LogType.Warning)
    {
        Push(type, logString);
    }
    else
    {
        Push(type, $"{logString}, trace={stackTrace}");
    }
        
}

```

同时，我也实现了一个`XSFLogHelper`，用来在运行时方便查看日志（主要是使用Unity GUI来显示运行时日志，也是非常轻量简单的实现）。你可以在你的任意代码中设置`ShowInfo`为`true`来显示帧率和RTT信息以及打开日志的按钮，或者可以直接调用接口`OpenLog`来打开UI日志。

I also implemented an `XSFLogHelper` to view logs at runtime (mainly using the Unity GUI to display runtime logs, which is also a very lightweight implementation). You can set `ShowInfo` to `true` in any of your code to display frame rate and RTT information and the open log button, or you can call the `OpenLog` directly to open the UI log.

在主类`XSF`中，我还封装了三个调试版本日志函数：`DebugLog`、`DebugWarning`、`DebugError`，他们是依赖宏`XSF_DEBUG`，我们可以在Editor下开启这个宏，而在发布中关闭这个宏即可屏蔽一些不想要在发布版本中的日志。

In the main `XSF` class, I also encapsulate three debug version log functions: `DebugLog`, `DebugWarning`, `DebugError`, they are dependent on the macro `XSF_DEBUG`, we can open this macro in the Editor, and close this macro in the release to shield some of the logs that do not want to be in the release version.

- Assets/XSF/XSF.cs
- Assets/XSF/XSFLog.cs
- Assets/Scripts/XSFLogHelper.cs

