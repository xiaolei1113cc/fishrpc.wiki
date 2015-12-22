### step 1:声明一个Rpc的Service

`

@RpcService(name="AddServer")
public class RpcServerMock {
	
	@RpcMethod(name="add")
	public AddOutputArgs add(AddInputArgs input){
		AddOutputArgs output = new AddOutputArgs();
		int sum = input.getX() + input.getY();
		output.setSum(sum);
		return output;
	}
	
	@RpcMethod(name="duang")
	public void duang(){
		//System.out.println("duang ~ ~ ~");
	}

}

`

说明：
@RpcService(name="AddServer") 和 @RpcMethod(name="add") 重要，客户端调用时要明确指定这俩参数。

### step 2:RpcServer服务端启动

`

public class RpcServerTest {
	
	public static Timer timer;
	
	public static void main(String[] args) {
		//注册自己定义的RpcService
		RpcServerFactory.getInstance().register(new RpcServerMock());
		
		RpcServerBootstrap server = new RpcServerBootstrap(9001);
		server.start();
                //这个timer可以不要，此处是为了输出计数器
		timer = new Timer();
		timer.schedule(new TimerTask(){

			@Override
			public void run() {
				            System.out.println("***********************************************************");
				System.out.println(CounterFactory.getInstance().getLog("RPC"));
				System.out.println(CounterFactory.getInstance().getLog("RPC-AddServer-add"));
				System.out.println(CounterFactory.getInstance().getLog("RPC-AddServer-duang"));
			}
			
		}, 1000,10000);
		
	}

}

`

### step 3:客户端调用

`

public class RpcClientTestOnce {

	public static void main(String[] args){
		 try {
			RpcClient client = new RpcClient("127.0.0.1",9001);
			testAdd(client);
			testDuang(client);
		} catch (RpcException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}
	
	public static void testAdd(RpcClient client) throws RpcException{
		Random rand = new Random(System.currentTimeMillis());
		
		AddInputArgs input = new AddInputArgs();
		input.setX(rand.nextInt(10000));
		input.setY(rand.nextInt(20000));
		//AddServer和add对应RpcServerMock的声明
		client.send("AddServer", "add", input, AddOutputArgs.class,new RpcClientTransactionListener(){

			@Override
			public void callBack(Object o) {
				AddOutputArgs output = (AddOutputArgs)o;
				System.out.println("sum:" + output.getSum());
				
			}

			@Override
			public void error(RpcException ex) {
				System.out.println(ex.toString());
			}
			
		});
		
	}
	
	public static void testDuang(RpcClient client) throws RpcException{
		client.send("AddServer", "duang", null, Void.class, new RpcClientTransactionListener(){

			@Override
			public void callBack(Object o) {
				System.out.println("duang ~ ~ ~ ");
				
			}

			@Override
			public void error(RpcException ex) {
				System.out.println(ex.toString());
			}
			
		});
	}
	
}

`

备注：

* 1.目前一个RpcClient一个常连接，强烈建议这个类在使用中重用。
* 2.如果为了提高性能，可以声明多个RpcClient。
* 3.RpcClient的连接断开会自动重连。
* 4.src/test/java/RpcServerTest.java 可以启动测试Rpc Server。
* 5.src/test/java/RpcClientTest.java 可以启动测试Rpc client，每秒钟发送一个add请求。RpcClientTestOnce.java发送一个add的请求。
