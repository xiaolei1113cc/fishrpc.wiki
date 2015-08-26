Welcome to the fishrpc wiki!

fishrpc目前实现的功能点：
1.基于netty和fastjson实现rpc功能
2.rpc服务、传入传出参数的自定义
3.RpcServer,RpcClient的解耦，RpcClient调用RpcServer只需要传服务名称即可，并不需要其引用。
4.性能技术器
5.基于zookeeper的负载均衡
6.性能：单机简单压测能达到 3W/秒
