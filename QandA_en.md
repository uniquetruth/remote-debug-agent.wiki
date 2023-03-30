# Description
I list some descriptions here. All items are linked from other place, no need to read this chapter independently.  

## About invoke chain  
### What is invoke chain transfer  
The invoke chain transfer here we say is the ability of transferring invoker's identification among multiple applications. The "multiple applications" refers to applications in logical, not only to multiple computer machines or progresses.  
E.g. a client send a request to the back-end service A, then A invokes an interface of service B. And we can know which codes are executed both in A and B, only if A and B meet some conditions.  

### Transfer conditions  
First of all A and B both need use this agent. For the agent on service B, there is no different weather the request comes from A of a client, so we only need to discuss A's conditions. I have to explain some detail of transferring. A thread in service A binds to a user identification, then it goes to the codes that invokes B's interface. And agent injected some logic into A's net client, makes the request it sends brings the identification. B uses this manipulated information as its own identification binding, not request's(A's) ip. So this is how a identification transfers from A to B.  
**Full details**
1. Agent use HTTP header to transfer invoker's identification, so two services must use HTTP as their net protocal.  
2. There are many specific HTTP client, for now I just support 2 kind of clients that are used in micro service popularly: 1) spring-cloud-open-feign(including Hystrix); 2) RestTemplate of spring-web(initialized by SimpleClientHttpRequestFactory)  
> _You can contact me to make this agent support more HTTP clients._  

## About SQL recording  
Agent records SQL infomation by injecting some logic into the classes under java.sql package. Since there are a lot of methods in these classes, I've not supported all related methods. Here are the details:  
1. Get sql expression from these methods  
    1.1. Connection.prepareStatement(all parameters)  
    1.2. Connection.prepareCall(all parameters)  
    1.3. Statement.addBatch(String)  
    1.4. Statement.execute(all parameters)  
    1.5. Statement.executeQuery(String)  
    1.6. Statement.executeUpdate(all parameters)  
2. Get sql prameters from these methods  
    2.1. PreparedStatement.setString(int, String)  
    2.2. PreparedStatement.setInt(int, int)  
    2.3. PreparedStatement.setLong(int, long)  
    2.2. PreparedStatement.setFloat(int, float)  
    2.2. PreparedStatement.setDouble(int, double)  
    2.2. PreparedStatement.setShort(int, short)  
    2.2. PreparedStatement.setBigDecimal(int, java.math.BigDecimal)  
    2.2. PreparedStatement.setDate(int, java.sql.Date)  
    2.2. PreparedStatement.setTime(int, java.sql.Time)  
    2.2. PreparedStatement.setTimestamp(int, java.sql.Timestamp)  

Other methods are not supported for now.  

## About hot-plugging  
### Hot attaching  
You can use this command to attach the agent to a running application: `java -cp ${path of remote-debug-agent.jar};${path of tools.jar} com.github.rdagent.JVMattacher pid/displayName agentParameters`(in jdk8)  
The first parameter can be the process id of web application, or the [display name](https://docs.oracle.com/javase/8/docs/jdk/api/attach/spec/com/sun/tools/attach/VirtualMachineDescriptor.html#displayName--) of the JVM. The second parameter is agent's parameters, which is after -javaagent:agent.jar= (don't include =).  
> _Hot attaching relies on the attach listener thread of JVM, so different JVMs may perform differently. This function seems like a non-standard function of Java, so as my personal experience, the Hotspot VM provided by sun(oracle) jdk and openjdk performs perfectly. But on the JRocket used by weblogic, I've both succeeded and failed, I can't figure it out clearly for now._  

### Hot detaching  
You can send this request to detaching the agent: `http://ip:8098/manage/detach`  
> + _Hot attaching and detaching will cause retransforming a lot of classes, it may bring some lag for you application. The effect depends on application's size and running time._  
> + _Hot detaching can't unload class defination of the agent. Which means if you detach the agent and change something of remote-debug-agent.jar, then hot-attach it again, it may load classes in old version. The reason is Java don't let programmer unload classes manually._  

## Compatible with other JVM languages  
Since the agent working on bytecode level, it can be compatible with any other JVM languages in theory. So please use it in your JVM application directly, if you encounter any compatible problems please contact me.  
Notice: some language may use different class loading logic from Java, it may cause ClassNotFoundException during business code executing(not in JVM launching or initializing phase). If you encounter this situation, you can try to add this agent jar into bootclasspath. Which is adding `-Xbootclasspath/a:${agent path}/remote-debug-agent.jar` into JAVA_OPTS.  
> + _The reason is quite complex, I just try to explain simplely here. According to JVM specification, jar file in javaagent parameters is automatically added into classpath, which means agent's classes are loaded by JVM's AppClassloader normally, such as sun.misc.Launcher$AppClassLoader. But some language (such as Scala) may not use this class loader for business code. And the classloader it uses has no relation with AppClassLoader. So when thread goes from classes loaded by its's own loader(business code) to agent's classes, a ClassNotFoundException may be thrown. But if we add agent's classes into bootclasspath, as boot class loader is the parent classloader of all loaders, according to Java's parent delegation, it can be loaded successfully._  
> + _For the same reason, if your application use -jar to launch, as application in jar ignores external classpath, you need to add this agent jar into bootclasspath too._

## Risks  
1. Thread isolation is invalide for child thread. E.g. a request is handled by thread A. During handling, A creates a child thread B. Then code executed by thread B will not be recorded by trace/list interface, and not be recorded into coverage raw data either(in the default thread isolation mode). I can inject some bytecode into Thread class to fix this problem, but I am also prudent in injecting these underlying classes. So this open source tool has not this function, if anyone need this, please contact me.  
2. Performance decrease: any APM tool affects performance. I haven't found any obviously effects on performance yet and in theory we can totally ignore the affects caused by this agent. About memory cost, I suggest to invoke clean interface regularly for long time running application.  
3. About Java version: Although Java is compatible with lower version, I can't say this agent is compatible with any Java version. I've used it in Java 11, but I can't promise more.  
4. To other potential developer: I will provide as much safe developing interface for custom development as I can, like DefaultJdbcAdapter and DefaultServletAdatper. But if it doesn't match your require, you can develop your own function too, and I'm glad to provide any help. Just notice to follow the class isolation rule I designed, you should keep agent's class from application's class strictly.  

