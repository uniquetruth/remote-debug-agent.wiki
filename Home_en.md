Welcome to the remote-debug-agent wiki!    

# Summary  
remote-debug-agent is a testing and debugging tool used in web applications which run in JVM. It focuses on back-end intergration testing. The basic function is providing interfaces to testers so that they can get realtime code executing information while they doing tests. This tool also provide some useful functions for statistics in testing coverage.  

## Quick Start  
This tool as a javaagent works on the same JVM with applications. Once it is deployed, the agent opens a HTTP api port, You can use it with any HTTP client.  
  
Let's assume there is a button on the front page of your application. It sends a request to back-end and invokes some methods in class com.foo.bar.MyClass. Before clicking this button, you can send a request `http://ip:8098/trace/start` to the api port, then click this button and send another request `http://ip:8098/trace/list?covergae=true`. Finally the api port will return you the information of the code executing that you just invoked. Like this:  
```json
[{
    "method": "java.lang.String com.foo.bar.MyClass.handle()",  // which method has been executed
    "coverage": "[11,13][16,16]",  // which code lines have been executed
    "calls": [{  // the underlying methods called by this method
        "coverage": "[21,21][24,24]",
        "method": "boolean foo.bar.MyClass.largeThanHalf(double)",
        "parameters": ["0.24444334899195885"], // method's parameters
        "return value": "0"
    }],
    "return value": "random number( 0.24444334899195885 ) is little than half"  // the return value of this method
}]
```  
It's a json list, one element is one method that has been invoked.  

## Features  
+ **Thread isolation**: Every thread's code executing record is stored independently. And they are related to identifications of invoekrs. So multiple testers can use this tool in intergration environment at the same time.[more](#how-to-make-this-agent-be-compatible-with-more-frameworks)
+ **Natural dyeing**: This agent use natural information in the invoker's request as the identification, so no need to add extra devices or clients to testers.[more](#How to use it in the internet environment)
+ **Invoke chain transferring**: The identification of invoker can transfer to another applications that also use this agent, if they use HTTP interfaces(support some kinds of HTTP clients)[more](QandA_en#what-is-invoke-chain-transfer)
+ **Support Servlet**: This agent can be used in most frameworks and middlewares that use Java Servlet, such as spring-web, tomcat and so on. I also provide a convient interface that allows you extend the support list.
+ **Support Struts2**
+ **Support Dubbo**
+ **Support Spring RabbitMQ**
+ **Support other Language in JVM**: Since this agent works on the bytecode level, it can be used in not only Java, but also other languages of JVM, like Groovy and Scala(also support Play framework)[more](QandA_en#compatible-with-other-jvm-languages)
+ **SQL recording**: This agent can record SQL expressions executed by application program. It supports Oracle and Mysql in default. I also provide a convenient interface, you can use it to make the tool be compatible with more Relation Databases. [About sql and jdbc driver](#about-sql-and-jdbc-driver) [SQL information](QandA_en#about-sql-recording)
+ **Hot-plugging** [more](QandA_en#about-hot-plugging)  

## How to deploy  
1. Preparing jars  
I can not ensure provide release file timely. So I suggest you to **build from source**. This project use Gradle, so after downloading source code, `cd agent` and type `gradle jar`, you can find all jars you need in the build/libs directory.(You can use release file any way)  

> _Why I suggest build from source: One of the most important reason is this agent need to run in the same JVM with your application. It means its classes version must not be higher than your application's. My release file is compiled by **Java 8**. You can change Java version in build.gradle file_  

2. Deploy  
Put all jars into any empty directory in you server, assume using /home/user/agent_dir/  

3. Config(cold deploy)  
You need to add javaagent parameters into application's JAVA_OPTS. This step is depending on what middleware or framework you use. Here I give an example of tomcat: Open tomcat/bin/catalina.sh, find the line like `JAVA_OPTS="$JAVA_OPTS $JSSE_OPTS"`, add `JAVA_OPTS="$JAVA_OPTS -javaagent:/home/user/agent_dir/remote-debug-agent.jar=includes=com.foo.bar,apiport=8098"` below. Before the first equal mark is javaagent's jar file, and after this equal mark is config parameters of this tool. They are key-value pairs connected by equal mark. Use comma to separate multiple pairs.  
> + **includes** The prefix of including scopes, this agent only concerns classes under this package(and their child packages). This parameter is required. Use colon to separate multiple scopes. E.g. `includes=com.foo.bar:org.foo.bar`
> + **excludes** The prefix of excluding scopes. E.g. `includes=com.foo.bar,excludes=com.foo.bar.util`
> + **apiport** Number of api port, Default or 0 means not open api.  

Above is a basic config example. More in [Config Manual](pamphlet_en)。  

## Usage  
### Testing/Debugging  
The agent will open an api port after application started. Here are some interfaces in it:  
> + `http://ip:8098/trace/start` Tell agent starting to record executing information of an invoker. The agent use invoker's IP address as its identification by default. E.g. a machine with IP=10.20.30.40 sends this request. After, a tester visits your application's web page by a browser in this machine, then all code executed by this tester will be recorded. If this request has a HTTP header `test-coverage-sip: 10.20.30.50`, the agent will record request from IP 10.20.30.50, instead of 10.20.30.40.
> + `http://ip:8098/trace/stop` Tell agent stopping to record executing information of an invoker.
> + `http://ip:8098/trace/list` Get record list of executed methods. You can use test-coverage-sip header to specify whose record too. In default, this interface returns some basic information including method signature, parameters and return value. Add these parameters to get more information：
>> `covergae=true` Get line numbers of executed codes  
>> `sql=true` Get SQL executed  
>> `timecost=true` Get time cost of every method(ms)  
> + `http://ip:8098/trace/clean` Clean an invoker's record.  

### Test coverage
Although test coverage is just a extending usage of this agent, this function is very useful, so I've provided some special supports to it.  
[To coverage page](coverage)

## Advance usage  
### How to make this agent be compatible with more frameworks  
The thread isolation mechanism relates on web frameworks. Since HttpServlet of JAVA EE is the base of many web frameworks, this agent supports frameworks that use HttpServlet and doesn't override service method. Besides, I also have provided an easy way to support more frameworks that based on HttpServlet. E.g. you have a web application that uses com.foo.bar.MyServlet as core frame, in order to use this agent, you need to:  
1. write a class extends **com.github.rdagent.transformer.handler.DefaultServletAdatper**  
2. override injectClassNameList() method, make it return a List contains String value "com.foo.bar.MyServlet"  
3. pack this class into a jar, put it beside remote-debug-agent.jar  

And now you can use this agent to your application.  
> _PS1: If you don't need thread isolation, add `dependIP=false` in javaagent's parameters. According to my experience, it still matches some situation. Like you are the only user of a application sometime._  
> _PS2: There are many frameworks of Java web application. I haven't provided any supports for frameworks that don't use HttpServlet. If you are familiar with an unsupported frameworks and want to use this agent, please contact me, we can make it together._  
> _PS3: The thread isolation mechanism is implemented by agent's thread binding function. When thread enters HttpServlet.service method the agent binds current thread to invoker's identification, and unbinds it when exiting. So only codes **behinds** servlet can be recorded by agent. Those in **front** of servlet(such as codes in filers), won't be recorded unless you disable the thread isolation._  

### How to use it in the internet environment  
By default, this agent uses the client's IP address as threads' identification to distinguish different invokers. But if you work in the internet environment or can't fix your IP address for any reason, this default way may not be enough. But no need to worry, like the above chapter, I've provided a convient way to let you change the information extracted from requests as identification. You just need to:  
1. write a class extends **com.github.rdagent.transformer.handler.DefaultServletAdatper**  
2. override extractIdentity() method, make it return the identification you need. You can use methods which provided by DefaultServletAdatper, like getHttpXXX(such as getHttpHeader) to get other information of request  
3. pack this class into a jar, put it beside remote-debug-agent.jar  

> _PS: I've just provided **some** methods to get request information for now. If it is not enough for your requiring, contact me. I will be pleased to find solutions for you._  

### About sql and jdbc driver  
You can use `http://ip:8098/trace/list?sql=true` to get what SQL was executed by a method. This function depends on which jdbc driver you use. By default, the agent supports oracle and mysql database. If you use other databases, you have to do a little development:  
1. write a class extends **com.github.rdagent.transformer.handler.DefaultJdbcAdapter**  
2. override filterClassName() method, make is return a List contains the prefix of your jdbc driver's package, like "com.mysql", "oracle.jdbc" and son on (E.g. if you use PostgreSql, you should return "org.postgresql". You can unzip your jdbc driver's jar file to check the prefix of package).  
3. pack this class into a jar, put it beside remote-debug-agent.jar  
  

***
[Other risks](QandA_en#risks)

