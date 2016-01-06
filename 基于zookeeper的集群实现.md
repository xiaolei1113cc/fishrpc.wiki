实现思想：
* 1.服务器端启动时候会在zookeeper注册一个临时节点。  
节点路径/rpcserver/{service}/{server000000},示例如下：  
[zk: localhost:2181(CONNECTED) 8] ls /rpcserver/AddServer
[server0000000040, server0000000039]    

* 2.客户端启动时候，会根据需要调用的服务名称去订阅这个节点，并根据变化来更新本地缓存。  

* 3.客户端会根据这个节点，来实现负载均衡，目前支持两种负载均衡的方式。  
A) random 随机负载  
B) consistancehash 一致性hash，根据录入参数的hashcode进行负载均衡，因此需要inputArgs支持hashcode()方法。  

例子介绍：  
RpcServerClusterTest ，服务器端启动代码：  
备注：只要RpcServerConfig指定了zookeeper的地址，则服务器启动时候就会注册。  

`
public class RpcServerClusterTest {
	
	public static Timer timer;
	private String host;
	private int port;
	private String zkConnection;
	
	public void start() {
		
		final RpcServerConfig config = new RpcServerConfig();
		config.setIp(host);
		config.setPort(port);
		config.setZkConnection(zkConnection);
		config.setZkTimeout(2000);
		
		RpcServerBootstrap server = new RpcServerBootstrap(config.getIp(),config.getPort());
		server.start();
		
		RpcServerFactory.getInstance().register(config,new RpcServerMock());
		
		timer = new Timer();
		timer.schedule(new TimerTask(){

			@Override
			public void run() {
				
				System.out.println(config.getIp() + ":" + config.getPort() + "*****************");
				System.out.println(CounterFactory.getInstance().getLog("RPC"));
				System.out.println(CounterFactory.getInstance().getLog("RPC-AddServer-add"));
				System.out.println(CounterFactory.getInstance().getLog("RPC-AddServer-duang"));
			}
			
		}, 1000,10000);
		
	}

	public String getHost() {
		return host;
	}

	public void setHost(String host) {
		this.host = host;
	}

	public int getPort() {
		return port;
	}

	public void setPort(int port) {
		this.port = port;
	}
	
	
	
	public String getZkConnection() {
		return zkConnection;
	}

	public void setZkConnection(String zkConnection) {
		this.zkConnection = zkConnection;
	}

	public static void main(String[] args){
		for(int i=0;i<10;i++){
			RpcServerClusterTest server = new RpcServerClusterTest();
			server.setHost("127.0.0.1");
			server.setPort(9000+i);
			server.setZkConnection("192.168.77.254:2181");
			server.start();
		}
		try {
			System.in.read();
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}
	

}

`

RpcClientBalanceTest

`
public class RpcClientBalanceTest {
	
	private static Random rand = new Random(System.currentTimeMillis());
	private static int times = Integer.MAX_VALUE;
	
	public static void main(String[] args){
		ExecutorService executor = Executors.newFixedThreadPool(20);
		
		final RpcBalanceClient balanceClient = new RpcBalanceClient("192.168.77.254:2181",2000,"AddServer",RpcBalanceClient.Balance_Random);
		Timer timer = new Timer();
		timer.scheduleAtFixedRate(new TimerTask(){

			@Override
			public void run() {
				System.out.println(CounterFactory.getInstance().getLog(String.format("rpcClient-%s-%s", "AddServer","add")));
			}
			
		}, 100, 1000);
		
		try {
			Thread.sleep(10000);
		} catch (InterruptedException e1) {
			// TODO Auto-generated catch block
			e1.printStackTrace();
		}

		for(int i=0;i<times;i++){
			for(int j=0;j<20;j++) {
				executor.execute(new Runnable(){
					@Override
					public void run() {
						test(balanceClient);
					}
				});
			}
			try {
				Thread.sleep(2);
			} catch (InterruptedException e) {
					// TODO Auto-generated catch block
				e.printStackTrace();
			}
		}
		
	}
	
	public static void test(RpcBalanceClient client){
		AddInputArgs input = new AddInputArgs();
		input.setX(rand.nextInt(10000));
		input.setY(rand.nextInt(20000));
		try {
			client.send("add", input, AddOutputArgs.class,new RpcClientTransactionListener<AddOutputArgs>(){
			//client.send("AddServer", "duang", null, Void.class,new RpcClientTransactionListener(){

				@Override
				public void callBack(AddOutputArgs o) {
					AddOutputArgs output = (AddOutputArgs)o;					
				}

				@Override
				public void error(RpcException ex) {

				}
				
			});
		} catch (RpcException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

}

`
