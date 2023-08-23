本框架中直接使用了Addressable来作为游戏中资源的加载，打包，以及热更新方案。Addressable提供了极大的便利来处理游戏资产管理。如果游戏不需要热更新，仅仅是加载和打包，那基本没有太大的学习和使用成本。

Addressable is directly used in this framework as a solution for loading, packaging, and hot updating in-game resources. Addressable provides great convenience to handle game asset management. If the game doesn't need to be hot updated, just loaded and packaged, there is not much cost to learn and use.

如果对Addressable还不太熟悉的同学，可以仔细通读Addressable的官方文档来了解Addressable的特性。

However, if you are not familiar with Addressable, you can read the official documentation of Addressable to understand the features of Addressable.

在本框架中，已经配置好了基本的Addressable热更方案，在启动步骤`StartupStepAASUpdate`中，也是实现了最基本的更新步骤。不过并不是一个可以商业化的版本。因为Addressable热更是异步处理，所以你需要关心在更新过程中玩家关闭游戏，或者网络出错等异常处理。

In this framework, the basic Addressable hot change scheme has been configured, and the most basic update step is implemented in the startup step `StartupStepAASUpdate`. But it's not a commercially viable version. Because Addressable heat is handled asynchronously, you need to be concerned about exceptions such as players shutting down the game in the middle of an update, or network errors.

最好的解决方案就是不断在真机上进行调试，找到一个团队能做到最好的解决办法。

The best solution is to keep debugging on the devices and find the best solution can be handler by your team.

为了方便Addressable的资源组自动刷新，我在框架中做了一个资源组管理配置，可以做到点击菜单即可刷新所有的资源组。你也可以根据项目具体需求，修改工具代码。

In order to facilitate the automatic refreshing of Addressable resource groups, I made a resource group management configuration in the framework, which can refresh all resource groups by clicking the menu. You can also modify the tool code according to the specific needs of the project.

- Assets/Editor/AAS/GroupConfig.xml
- Assets/Editor/AAS/AASTools.cs
- Assets/Scripts/Startup/Steps/StartupStepAASUpdate.cs