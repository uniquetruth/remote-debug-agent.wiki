# 描述
这里罗列一些补充说明，所有条目均可由其它位置跳转过来，没有必要单独看这页。

## 关于调用链  
### 什么是调用链传递  
本工具所说的调用链传递是指，能在多个程序之间传递标识调用者身份的能力。这里的“多个程序”指逻辑上的多个程序，不特定指多个计算机、多个进程或者多个线程。  
例如客户端发送一个请求到后端服务A，服务A执行程序的时候需要再调用服务B，那么当A、B满足一定条件时，我们可以了解该客户端各执行了两者中的哪些程序。  

### 传递条件  
大前提是A、B应用都应该部署本工具，对于B应用上的agent来说，A调用其接口，和客户端直接调用其接口是完全一样的，与普通使用没有区别，所以这里主要讨论A应满足的条件。首先要说明传递方法，A中某线程绑定用户身份后，其可能运行至调用B接口的代码处，此时探针会对A的客户端程序进行一些注入，使其调用B的请求中带上身份标识，B会优先使用该身份标识绑定自己的工作线程，而不是使用A的ip，这样就实现的调用链的传递。  
**具体细节**
1. 探针使用Http header来传递调用者身份，因此A与B必须用Http协议进行通信才可能传递调用链。  
2. Http客户端非常多样，目前我仅支持了两种在微服务架构中使用较多的客户端：1）spring-cloud-open-feign（同时也支持Hystrix组件）；2）spring-web的RestTemplate（使用SimpleClientHttpRequestFactory初始化）  
> _如果您使用其它的Http客户端，可联系我将其加入支持。_  

## SQL语句的记录  
探针通过注入实现了java.sql软件包内关键接口的类，来获取应用程序发送到数据库的sql语句和参数，但相关的类和方法非常多，我尚未对其进行全面的覆盖，因此这里做一点特别说明。  
1. 探针从以下方法中抓取sql语句  
    1.1. Connection.prepareStatement(所有参数格式)  
    1.2. Connection.prepareCall(所有参数格式)  
    1.3. Statement.addBatch(String)  
    1.4. Statement.execute(所有参数格式)  
    1.5. Statement.executeQuery(String)  
    1.6. Statement.executeUpdate(所有参数格式)  
2. 探针从以下方法中抓取sql参数  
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

除此以外的其它方法暂不支持  

## 关于热插拔
### 热部署
要对已启动的应用追加探针，可使用命令`java -cp ${path of remote-debug-agent.jar};${path of tools.jar} com.github.rdagent.JVMattacher pid/displayName agentParameters`（以jdk8为例）  
第1个参数可以为web应用的进程号，或进jvm的[显示名](https://docs.oracle.com/javase/8/docs/jdk/api/attach/spec/com/sun/tools/attach/VirtualMachineDescriptor.html#displayName--)，第2个参数为agent的参数，即-javaagent:agent.jar=后面的部分（不包括等号）  
> _热部署基于JVM提供的attach listener线程，因此实际效果与虚拟机实现有关。此功能似乎并不是java的通用标准，因此不同的虚拟机可能对热部署的支持各不相同。目前以我个人经验来看，标准jdk和openjdk用的Hotspot虚拟机是支持得比较良好的，我没有碰到过热部署失败的情况。在weblogic使用的jrocket上有失败也有成功的经历，暂不太清楚具体支持热部署的条件是什么。_  

### 热卸载
调用探针的`http://ip:8098/manage/detach`接口，即可卸载探针。  
> + _热部署和热卸载都会触发大量class的重转换过程，因此可能造成应用短时间的卡顿和缓慢，影响程度与应用的大小、运行时间有关。_  
> + _热卸载无法移除探针自身的类定义，即热卸载后，如果更换了remote-debug-agent.jar的版本，再次热部署时可能还会加载旧版本的类。这与Java不提供类卸载的接口给程序员有关。_  

## 适配其它JVM语言  
探针主要使用的是字节码注入技术，因此理论上任何JVM上的语言均可适用。如果您使用的是Java以外的其它JVM语言，请大胆尝试本工具，如有任何适配性的问题也请告诉我。  
需要注意的是某些语言的类加载逻辑可能与Java不同，可能导致程序在运行过程中（注意是某个具体的业务代码运行过程中，而不是web应用启动的过程中）报探针中的某些类找不到的Exception。遇到这种情况可尝试将本工具jar包加入JVM的bootclasspath，即在JAVA_OPTS中最佳参数`-Xbootclasspath/a:${agent路径}/remote-debug-agent.jar`。  
> + _具体原因较为复杂，这里简要描述一下。根据JVM的规范，在javaagent参数中指定的jar包会被默认加入classpath，即本工具的类正常情况下会被JVM提供者的应用程序类加载器加载进内存，例如sun.misc.Launcher$AppClassLoader。但有的语言（比如Scala）可能默认不使用该类加载器去运行应用程序的代码，并且其使用的类加载器与AppClassLoader并无父子关系，因此当线程从其自定义的类加载器加载的类（业务代码）中走到探针使用的类中时，会出现ClassNotFoundException。而将探针加入boot类加载器后，由于boot类加载器是所有类加载器的父加载器，根据双亲委托规范，便可正常加载探针的类。_  
> + _同样，在使用以-jar参数启动的应用中，因为jar内的程序会忽略外部设置的classpath，要使用本工具也需要将其加入bootclasspath。_

## 风险提示  
1. 线程隔离对于子线程是无法记录的，举个例子，某个IP的客户端的请求由线程A处理，处理过程中，A新建了一个子线程B，则B内的代码不会被trace/list接口捕获，也不会统计到覆盖率元文件中（默认的线程隔离模式下）。我可以注入字节码到Thread类中解决此问题，但我对修改Java底层的类持谨慎态度，因此这里开源的版本未包含该功能，如有需要可与我沟通。  
2. 性能损耗：任何APM类的工具都会对应用程序的性能有影响。目前暂未观察到本工具对性能的明显影响，理论上在时间消耗上的增加可以无视，空间消耗方面，若是长期线上运行的系统，请定期使用各接口提供的clean功能释放内存。  
3. 关于高版本Java：Java有良好的向下兼容特性，但极端情况下仍可能造成旧版本程序的兼容性问题。目前本工具实际适配过Java 11，理论上也适配最新的Java版本，但对此不做任何保证。  
4. 给二次开发者：我会尽量提供安全的接口供二次开发，比如DefaultJdbcAdapter和DefaultServletAdatper，但如有需要改动工具本身代码的朋友也很欢迎，我乐意提供支持或合作。二次开发者应特别注意的是不要破坏本工具的类隔离模式，应严格保持工具使用的类与应用程序隔离的效果。  

