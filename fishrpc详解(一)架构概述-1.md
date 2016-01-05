fishrpc旨在提供轻量级的rpc框架，高性能、稳定、易用是追求的目标。

架构分层可以分为网络层－传输层－表示层－业务层。
* 网络层：通过长度分隔网络包。
* 传输层：通过RpcPackage自定义信息传输包。
* 表示层：通过RpcRequest 和 RpcResponse来dispatch到RpcService。
* 业务层：通过InputArgs和OutputArgs自定义信息通过Json序列化成String之后传输。

