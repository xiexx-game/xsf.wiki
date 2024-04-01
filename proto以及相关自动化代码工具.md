### proto定义规则
在message id的proto中定义的消息id，必须要有相对应的消息结构体与之对应，例如：
```
// 客户端消息ID
enum CMSGID {
    CMSGID_None = 0;
    //MESSAGE_ID_START

    Gt_Clt_Disconnect = 5;        // gate --> client 服务器断开连接

    //MESSAGE_ID_END
    CMSGID_Max = 100;
}

// gate --> client 服务器断开连接
message Gt_Clt_Disconnect {
	int32 reason = 1;    // 断开原因
}
```
其他的只要遵循proto3的标准即可。

### 自动化工具
- 协议相关代码是通过工具来生成的，生成的协议依据分别是proto/CMessageID.proto和proto/server/SMessageID.proto两个文件。对应的就是客户端协议和服务器协议
- 自动化代码工具会根据所有的消息id来生成对应协议处理对象。
- 对于协议的模板文件MSGTemplate.cs，可以根据需要进行修改。
