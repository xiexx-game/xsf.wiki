框架中封装了日志`XSFLog`，实现的原理很简单，就是启动了一个线程，通过无锁队列，把文本日志写入到一个文件中。没有特别高级的功能，基本满足日常使用。

The framework encapsulates the log `XSFLog`, the principle of implementation is very simple, is to start a thread, through the lockless queue, the text log is written to a file. There is no particularly advanced function, basically meet the daily use.

为了方便`xcode`和`adb`抓取日志，你只需要在`Player Settings`的`Scripting Define Symbols`中添加宏`UNITY_LOG`即可同步输出Unity的日志。你可以在你的自动化构建流程根据不同版本来添加这个宏。

In order for `xcode` and `adb` to capture logs, you only need to add the macro `UNITY_LOG` to the `Player Settings` `Scripting Define Symbols` to synchronize the output of Unity logs. You can add this macro in your automated build process depending on the version.

同时，我也实现了一个`XSFLogHelper`，用来在运行时方便查看日志（主要是使用Unity GUI来显示运行时日志，也是非常轻量简单的实现）。你可以在你的任意代码中设置`ShowInfo`为`true`来显示帧率和RTT信息以及打开日志的按钮，或者可以直接调用接口`OpenLog`来打开UI日志。

I also implemented an `XSFLogHelper` to view logs at runtime (mainly using the Unity GUI to display runtime logs, which is also a very lightweight implementation). You can set `ShowInfo` to `true` in any of your code to display frame rate and RTT information and the open log button, or you can call the `OpenLog` directly to open the UI log.

- Assets/Scripts/XSFLogHelper.cs
- Assets/XSF/XSFLog.cs
