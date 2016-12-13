一。介绍：  
TProfiler是掏宝开源的一款软件，用于系统监控及问题排查。   
参考地址：   
https://github.com/alibaba/TProfiler/wiki/TProfiler%E4%BB%8B%E7%BB%8D%E6%96%87%E6%A1%A3   

优点：   
1。避免了java自带的dump对系统的影响。可以在运行期使用。   
2。随时启动、关闭   
3。使用简单  
缺点：  
1。对性能有影响，降低30%（待验证）  
2。日志输出量，每小时50M（待验证）  

二。安装使用  
1。下载git地址  
https://github.com/alibaba/TProfiler.wiki.git  
2。安装配置  
下载之后，把TProfiler-master\dist\TProfiler_1.0.1.zip 解压缩  
把tprofiler-1.0.1.jar 和 profile.properties 拷贝到d:\TProfiler_1.0.1  
3. 修改配置profile.properties  
startProfTime = 8:00:00  
endProfTime = 23:00:00  
port = 30000  //后面要用这个端口  
//windows注意斜杠的写法，写成"\"就有问题。linux的就用原来的写法没问题。  
logFilePath = D:/scf/log/tprofiler.log  
methodFilePath = D:/scf/log/tmethod.log  
samplerFilePath = D:/scf/log/tsampler.log  

//这三个表示不监听以及监听的内容  
excludeClassLoader = org.eclipse.osgi.internal.baseadaptor.DefaultClassLoader  
includePackageStartsWith = com.taobao;com.taobao.common;//此处加上自己的包比如com.abc.ccc;  
excludePackageStartsWith = com.taobao.sketch;org.apache.velocity;com.alibaba;com.taobao.forest.domain.dataobject  

4.启动系统的jvm配置  
linux：  
-javaagent:/opt/tprofiler/tprofiler-1.0.1.jar -Dprofile.properties=/opt/tprofiler/profile.properties  
windows：  
-javaagent:D:\TProfiler_1.0.1\tprofiler-1.0.1.jar -Dprofile.properties=D:\TProfiler_1.0.1\profile.properties  

启动系统即可。  

5。使用帮助  
a）TProfiler运行状态查看，断口和profile.properties里面一致。  
java -cp D:\TProfiler_1.0.1/tprofiler-1.0.1.jar com.taobao.profile.client.TProfilerClient 127.0.0.1 30000 status  
b）刷出数据，注意，这句话不执行，可能导致Tmethod.log没数据，所以必须要。  
java -cp D:\TProfiler_1.0.1/tprofiler-1.0.1.jar com.taobao.profile.client.TProfilerClient 127.0.0.1 30000 flushmethod  
c）分析数据  
top： //前两个是tprofiler生成的数据，后两个是分析后产生的数据  
 java -cp D:\TProfiler_1.0.1/tprofiler-1.0.1.jar com.taobao.profile.analysis.ProfilerLogAnalysis  tprofiler.log
 tmethod.log  topmethod.log  topobject.log  
普通方法、线程方法：  
java -cp D:\TProfiler_1.0.1/tprofiler-1.0.1.jar com.taobao.profile.analysis.SamplerLogAnalysis  tsampler.log method.log thread.log

d）关闭，启动  
java -cp D:\TProfiler_1.0.1/tprofiler-1.0.1.jar com.taobao.profile.client.TProfilerClient 127.0.0.1 30000 stop  
java -cp D:\TProfiler_1.0.1/tprofiler-1.0.1.jar com.taobao.profile.client.TProfilerClient 127.0.0.1 30000 start  

效果示例：  
4264表示调用了4264次，每次平均2毫秒，总耗时8248毫秒。  

    
com/bj58/spat/scf/server/core/proxy/AsyncInvokerHandle$1:run:110 	4264 	2 	8340  
com/bj58/spat/scf/server/core/communication/tcp/SocketHandler:messageReceived:73	 4257 	2 	8248  
...
    



