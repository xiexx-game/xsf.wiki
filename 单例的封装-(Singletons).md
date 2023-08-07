框架中封装了两种单例，一种是纯C#的单例`class Singleton<T>`，一种是基于Unity mono的单例`MonoSingleton<T>`，可以根据实际需求进行继承使用。

The framework encapsulates two singletons, one is a pure C# Singleton `class Singleton<T>`, and the other is a Unity Mono-based singleton `MonoSingleton<T>`, which can be inherited according to actual needs.

在本游戏框架中，有不少的类都继承了这两个类。比如说`XSFMain`、`XSFLog`等。

In this game framework, there are quite a few classes that inherit both of these classes. Such as `XSFMain`, `XSFLog` and so on.



* Assets\XSF\Base\MonoSingleton.cs
* Assets\XSF\Base\Singleton.cs