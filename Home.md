Welcome to the fishrpc wiki!  
一个开源的rpc框架。

fishrpc目前实现的功能点：

1.0.0_realse 版本
* 基于netty和fastjson实现rpc功能
* rpc服务、传入传出参数的自定义
* RpcServer,RpcClient的解耦，RpcClient调用RpcServer只需要传服务名称即可，并不需要其引用。
* 性能技术器
* 基于zookeeper的负载均衡
* 性能：单机(cpu 4，memery 8G)简单压测能达到 3W+/秒
* 使用，运行RpcServerTest启动Server，运行RpcClientTest使用客户端。

后续：
1.1.0
* RpcPackage 网络包
* RpcDuplex
* ProtoBuffer实现RpcRequest和RpcResponse


author 小雷
QQ：43086506
mail：43086506@qq.com