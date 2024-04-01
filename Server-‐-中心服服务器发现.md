### 说在前面的话
中心服的服务器发现，我只是用很少的代码来实现了对应的功能，它很简单，当然会有局限性，如果你想追求更好的效果，可以使用etcd或者其他成熟方案。在我看来，没有更好的，只有更合适的设计。

### 服务器节点配置
对于一个服务器集群需要的服务器节点和数量，是在config.xml中配置的，配置中并没有指定一个节点需要监听哪些端口，或者需要连入哪个服务器。
```
    <server>
        <item name="网关服" ep="gate" count="2" />
        <item name="网关服" ep="game" count="2" />
    </server>
```
在我看来，服务器之间的连接是比较固定的，只要代码写死即可。
至于端口。目前框架是通过Center服务器来进行动态分配的。如果你需要扩展的话，需要修改文件server/Center/Node/NodeManager.cs中GetPort函数即可。

  ![image](https://github.com/xiexx-game/xsf/assets/6269569/d5415ac8-d304-4359-9e8a-cdc7630eec9a)

对于集群，一个集群里只能有一个中心服，集群里里所有的服务器都会连入中心服，所以你的服务器必须要创建一个中心服连接器。连入中心服之后，框架已经实现了所有的服务器信息同步。
需要注意的是，所有通知都是异步的。所以你在处理开服的逻辑时，需要注意到这点。

### IServerInfoHandler
IServerInfoHandler是中心服连接器相关事件处理，你可以再对应的接口中去处理相关逻辑。比如说当一个服务器断开，或者当一个服务器连入集群，这对服务器动态扩容是非常有帮助的。
```
namespace CC
{
    public interface IServerInfoHandler
    {
        void OnServerLost(uint nID);
        void OnServerNew(ServerInfo info);
        void OnServerOk(ServerInfo info);
    }
}
```

### 服务器内部数据交换
对于集群内部各节点间的数据交换，推荐使用nats或者其他类似的第三方服务器来支持。如果使用各个节点相互连接的方式来处理，随着业务逻辑越来越复杂，整个拓扑网络会越来约难维护。当然你也可以自己写一个简单的hub服务器来进行数据交换。

