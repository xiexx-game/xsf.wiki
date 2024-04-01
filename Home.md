## 前言
终于把游戏开发框架最后一部分服务器代码push到仓库里。整个代码部分就此告一段落，也没想到自己会这么快的完成自己的第一个开源框架代码开源。当然，后续还要再慢慢补上wiki文档。争取可以一步一步做到尽善尽美。

说说打算做这件事的初衷吧，其实在最开始，是因为自己每到一家新的公司（虽然我换工作频率不高，hhh），都需要把之前的框架再梳理一下，再优化一下流程和代码。后来有一天就想，是否可以系统的梳理一遍，把所有的部分都统一整理一下。再想到是不是可以开源出来，如果其他人有需要，可以直接拿来用，就可以做游戏的原型开发了，不需要再从底层框架再去搭建一遍。

当然，使用开源框架和自己搭建的框架哪一个更有优势，不在此讨论，仁者见仁，智者见智吧。反正对于我个人来说，是有益的，并且如果可以帮到有需要的人，那就更加开心了。

对于初创团队，如果自己本身没有成熟和完整的框架，前期肯定是要花上不少时间去着手这件事。也是特别花时间和精力的事情，我期望可以提供一个非常简洁，又高效的框架来帮助需要的人可以迅速进入到游戏原型开发中去。而不需要把时间浪费在各种轮子上，而对于个人开发者，以及初学者都是很有帮助的。

虽然开发框架我自认为很简单，但其实是自己从业游戏行业十几年的积累和思考，我自身是前后端都做（唯一的短板是渲染吧），也做过双端主程，经历过大大小小的项目，虽然至今还没有成功项目，但开发经验确实是很丰富了，所以对于框架质量有担心的同学，可以尝试了解看看。

说回框架本身，对unity客户端来说，重要的模块就那么几块：

- UI，以及UI工具，本地化
- 资源管理和加载，热更（代码热更可以选用HybridCLR）
- 配置，自动代码工具
- 网络，协议，自动代码工具
- 以及其他常规基础功能代码
这些部分，我都会慢慢把相关wiki文档都补全。

而对于服务器，我在最开始是想出一个c++版本，然后再提供一个go版本，到最后又仔细思考了一下，也是基于自己从业这么久时间的考虑，以及项目碰到过的问题，我最后提供了一个C#版本的服务器，因为我觉得，特别是对于小团队来说，C#服务器的开发成本更低，而在效率和稳定性上，C#也是一个非常不错的选择。而且C#服务器也是可以热更代码，当然这需要你对代码结构和设计有一定的理解和经验才能做到。同时开发C#服务器，相比其他语言，人力成本也是会降低，特别适合前后端一起开发，比如帧同步类型的游戏可以前后端共用逻辑代码，但归根结底，对人的要求会很高，这很符合创业小公司和个人的需求：人少，能力强。
当然最后我还是把之前的C++服务器代码按照C#的版服务器框架思路重新梳理整理提上来了。再做一遍的时候，发现C++确实是难写，而且找问题也不是很好找，比较费精力。

服务器我提供了一个基本的服务器框架代码，包含了网关，以及中心服的服务器发现基础功能，对于框架的使用和结构做了一个比较全面的示范，但不是标准。

不管如何，这都需要你对框架的代码足够熟悉，如果能把它们变成你自己的东西就更完美了，你只有了解每一个细节，你才能做出更好的东西。

在现在的时代，做一个好的游戏，不是简单的事，更加不是程序所能决定的事，一个能做到60分的程序和一个能做到90分的程序，对一款游戏是否成功来说没区别，但是如果你连60分都达不到，那游戏成功的概率就更低了。

再需要强调的是，开源的框架并不是全面的框架，除了游戏开发常用模块以及基础功能，不包含各种特定类型游戏功能实现代码，我希望可以把框架做的足够简洁而容易理解 

下面一份比较详细的说明文档列表。我会尽量把相关内容介绍的通俗易懂一些。

Here is a more detailed documentation. I will try to explain the relevant content in a simple and understandable way.

### [框架结构说明](https://github.com/xiexx-game/xsf/wiki/%E6%A1%86%E6%9E%B6%E7%BB%93%E6%9E%84%E8%AF%B4%E6%98%8E)

### [配置以及配置工具](https://github.com/xiexx-game/xsf/wiki/%E9%85%8D%E7%BD%AE%E4%BB%A5%E5%8F%8A%E9%85%8D%E7%BD%AE%E5%B7%A5%E5%85%B7)
### [proto协议相关](https://github.com/xiexx-game/xsf/wiki/proto%E5%8D%8F%E8%AE%AE%E7%9B%B8%E5%85%B3)
### [跨平台自动化代码工具](https://github.com/xiexx-game/xsf/wiki/%E8%B7%A8%E5%B9%B3%E5%8F%B0%E8%87%AA%E5%8A%A8%E5%8C%96%E4%BB%A3%E7%A0%81%E5%B7%A5%E5%85%B7)

### 客户端文档 Client Docs
- [单例的封装(Singletons)](https://github.com/xiexx-game/xsf/wiki/Client-%E2%80%90-%E5%8D%95%E4%BE%8B%E7%9A%84%E5%B0%81%E8%A3%85(Singletons))
- [无锁队列(Lockless queue)](https://github.com/xiexx-game/xsf/wiki/Client-%E2%80%90-%E6%97%A0%E9%94%81%E9%98%9F%E5%88%97(Lockless-queue))
- [日志(Log)](https://github.com/xiexx-game/xsf/wiki/Client-%E2%80%90-%E6%97%A5%E5%BF%97(Log))
- [Unity3D协程(Coroutine)](https://github.com/xiexx-game/xsf/wiki/Client-%E2%80%90-Unity3D%E5%8D%8F%E7%A8%8B(Coroutine))
- [事件系统(Event System)](https://github.com/xiexx-game/xsf/wiki/Client-%E2%80%90-%E4%BA%8B%E4%BB%B6%E7%B3%BB%E7%BB%9F(Event-System))
- [资源管理(Assets Management)](https://github.com/xiexx-game/xsf/wiki/Client-%E2%80%90-%E8%B5%84%E6%BA%90%E7%AE%A1%E7%90%86(Assets-Management))
- [UI工具以及UI相关要点](https://github.com/xiexx-game/xsf/wiki/Client-%E2%80%90-UI%E5%B7%A5%E5%85%B7%E4%BB%A5%E5%8F%8AUI%E7%9B%B8%E5%85%B3%E8%A6%81%E7%82%B9)
- [本地化](https://github.com/xiexx-game/xsf/wiki/Client-%E2%80%90-%E6%9C%AC%E5%9C%B0%E5%8C%96)
- [常用组件说明](https://github.com/xiexx-game/xsf/wiki/Client-%E2%80%90-%E5%B8%B8%E7%94%A8%E7%BB%84%E4%BB%B6%E8%AF%B4%E6%98%8E)

### 服务端文档 Server Docs
- [服务器基础概述](https://github.com/xiexx-game/xsf/wiki/Server-%E2%80%90-%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%9F%BA%E7%A1%80%E6%A6%82%E8%BF%B0)
- [单个服务器节点开关服流程](https://github.com/xiexx-game/xsf/wiki/Server-%E2%80%90-%E5%8D%95%E4%B8%AA%E6%9C%8D%E5%8A%A1%E5%99%A8%E8%8A%82%E7%82%B9%E5%BC%80%E5%85%B3%E6%9C%8D%E6%B5%81%E7%A8%8B)
- [中心服服务器发现](https://github.com/xiexx-game/xsf/wiki/Server-%E2%80%90-%E4%B8%AD%E5%BF%83%E6%9C%8D%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%8F%91%E7%8E%B0)
- [网关服务器](https://github.com/xiexx-game/xsf/wiki/Server-%E2%80%90-%E7%BD%91%E5%85%B3%E6%9C%8D%E5%8A%A1%E5%99%A8)
