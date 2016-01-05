### 传输层  
传输层自定义了消息格式RpcPackage，格式如下：  
byte version;  
byte msgType;  
byte[] pack;   

其中msgType的定义如下：  
`       Unknown(0,"Unknown"),
	
	KeepAlive(1,"KeepAlive"),
	Ack(2,"Ack"),
	
	//Register(2,"Register"),
	RpcRequest(3,"RpcRequest"),
	RpcResponse(4,"RpcResponse");


pack的内容是根据msgType的不同存储不同内容。  
其中如果是RpcRequest或者RpcResponse则是通过ProtoBuffer序列化的byte[].  
如果是KeepAlive或者Ack则直接传输String 内容。  