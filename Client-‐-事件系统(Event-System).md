在框架中封装了一个事件系统`XSFEvent`，这可以方便解耦你的代码，只需要在代码中注册关心的事件，便可以跨系统，跨层级获得相关事件驱动。

In the framework encapsulates an event system `XSFEvent`, which can easily decouple your code, only need to register the events in the code, you can get related event drivers across the system, across levels.

注册一个事件 

Register an event
```
XSFEvent.Instance.Subscribe(this, (uint)EventID.NetError, 0);
```

反注册一个事件，这很重要。当不再关心这个事件时，请反注册这个事件，你也可以直接在事件的回调`OnEvent`中调用`Unsubscribe`来进行反注册。

Unregister an event, this is very important. When you no longer care about the event, Unsubscribe the event. You can also unsubscribe the event directly by calling unsubscribe in the event callback OnEvent.

```
XSFEvent.Instance.Unsubscribe(this, (uint)EventID.NetError, 0);
```
需要注意的是，事件系统是异步回调，当你熟悉本框架时，你会发现，异步处理是本框架的一个很大的特点。

It should be noted that the event system is asynchronous callback, as you become familiar with the framework, you will find that asynchronous processing is a big feature of the framework.

- Assets\XSF\XSFEvent.cs
