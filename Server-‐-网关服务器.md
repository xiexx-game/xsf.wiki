### 说在前面的话
理论上来说，为了服务器更安全，我们一般都会在服务器集群上增加一层网关，客户端只能连入到网关上，通往内部服务器的协议都必须通过网关来转发。一个是分担服务器压力，另一个也是一种简单隔离。而且也方便扩容操作。

### 基础介绍
- 每一个网关的连接数是可以再config.xml中进行配置。
- 网关上的Client对象是重复利用的，这样做会更高效。
- 网关对于每一个Client连接都会分配一个独一无二的Client id，它的内容如下:
```
namespace XSF
{
    public struct ClientID
    {
        public ushort ID;   // 序号
        public byte Gate;   // 网关号
        public byte Key;    // 唯一key

        public static ClientID GetCID(uint id);
        public static uint GetID(ClientID cid);
    }
}
```
从ClientID的结构可以看出，它是一种简单的雪花算法的运用。占32位，所以很容易转成一个uint整形。而内部服务器需要发送消息给客户端时，可以通过这个整形转成struct，就知道玩家在哪个网关上了。
- 对于GateAcceptor和Gate，都是使用的数组，这样查询和访问会更高效。GateAcceptor封装了一系列接口，可以方便内部服务器操作网关上的Client对象，比如发送消息，断开连接等。具体请参看server/GateAcceptor/IGateAcceptor.cs
- 需要注意的是，目前网关上的实现是网关并没有拆包，而是直接把客户端的协议二进制数据转给了内部服务器，这样做的目的是更高效。还有就是你也可以根据需要进行解包器的扩展，比如增加协议数据加解密。具体可以参考：server/XSF/Net/ClientPakcer.cs