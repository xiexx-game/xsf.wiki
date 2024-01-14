### 服务器开启流程
- Init状态：服务器从模块ID小的开始，顺序调用所有模块的Init函数，所以一般我们会在Module的Init函数里做一些基础的初始化，然后再调用所有模块的DoRegist，进行必要的事件和消息注册，最后会调用所有NoWaitStart为true的模块的Start函数，进行开服操作。然后服务器是会进入到WaitStart状态。
- WaitStart状态：等待开始状态，当逻辑层主动调用XSFServer::DoStart后，服务器会进入Start状态，会从模块ID小的模块开始，顺序调用所有未调用Start的模块的Start函数。然后服务器进入到RunningCheck状态。
- RunningCheck状态：服务器会从头开始不停调用模块的OnStartCheck来检测模块是否启动完毕，当一个模块启动完毕之后，才会检测下一个模块，所以我们一般会把开服步骤放在OnStartCheck中。这样可以保证服务器的模块是顺序开启的。当所有的模块都启动完毕后，会调用所有模块的OnOK。然后服务器进入到Running状态。
- Running状态：该状态会调用所有模块的OnUpdate函数，进行定帧执行逻辑计算。

### 服务器关服流程
- StopCheck0状态：当XSFServer::Stop被调用后，服务器进入到StopCheck0状态，首先服务器会调用所有模块的OnClose函数，然后服务器转入StopCheck状态。
- StopCheck状态：服务器会从尾到头，不停调用每一个模块的OnCloseCheck，只有上一个模块的OnCloseCheck返回OK后，才会检测下一个模块，所以我们一般会把关服步骤放在OnCloseCheck中，这样可以保证服务器模块顺序关闭。
- Stop状态：在该状态，服务器会调用所有模块的Release函数，释放所有模块。

### IModule模块基类
- 初始化参数
    - ID 模块的ID，是全局唯一
    - Name 模块的名字
    - NoWaitStart，这个参数是用来标记这个模块是否直接调用Start函数，如果这个参数为false，则模块初始化完之后，会一直等待，知道服务器调用XSFServer::DoStart后，模块的Start函数才会被调用。

