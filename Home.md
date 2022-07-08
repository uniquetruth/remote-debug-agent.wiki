Welcome to the remote-debug-agent wiki!_[建设中]_  
我打算先用中文写一下wiki，以后有机会再翻译为English。  

# 总览  
remote-debug-agent是一个为JVM系语言的WEB应用打造的测试调试工具，专注于集成测试阶段的后端测试。其基础功能是为测试人员提供便利的接口，能够在执行测试操作时，实时的获得后端代码的执行细节。另外工具也为测试覆盖率统计提供了丰富的支持。  

## 快速开始  
本工具作为一个javaagent与被测应用在同一个JVM上工作，正确部署并启动应用后，工具会开启一个http的api端口，您可以用任意http客户端工具与其交互。
  
假设您的应用在前端有一个按钮，点击后会调用到后端 com.foo.bar.MyClass 类中的某个方法。那么在点击按钮前，您可以先发送请求`http://ip:8098/trace/start`到api接口，之后点击前端的按钮，最后发送请求`http://ip:8098/trace/list?covergae=true`，接口会将刚才按钮执行的后端代码细节返回给您。类似这样：  
```json
[{
    "method": "java.lang.String com.foo.bar.MyClass.handle()",  // 执行的方法签名
    "coverage": "[11,13][16,16]",  // 执行了哪几行代码
    "calls": [{  // 该方法调用的底层方法
        "coverage": "[21,21][24,24]",
        "method": "boolean foo.bar.MyClass.largeThanHalf(double)",
        "parameters": ["0.24444334899195885"], // 方法的入参
        "return value": "0"
    }],
    "return value": "random number( 0.24444334899195885 ) is little than half"  // 方法的返回值
}]
```  
内容是一个json的列表，每个元素即为一个被调用的方法。  

## 特性一览  
+ **线程隔离**： 代码执行情况是分线程记录的，且能通过一些信息标识调用者身份，因此可在集成环境中多人同时使用，互不影响。[更多](#如何扩展本工具适配的web框架)
+ **自然染色**： 调用者身份使用其发起的请求中的天然信息进行染色，无需给测试人员增加额外的客户端。[更多](#如何在互联网环境下使用)
+ **调用链传递**： 调用者身份信息可在多个都使用了探针的应用间传递，如果它们使用http协议通信的话（支持部分通信组件）
+ **Servlet 框架支持**： 工具支持大部分使用 HttpServlet 的框架或中间件，比如 spring-web、tomcat 等，也提供了非常方便的接口扩展支持其它同类框架
+ **支持 Struts2**
+ **支持 Dubbo**
+ **支持 Spring RabbitMQ**
+ **支持 JVM 系语言**： 探针工作在字节码层，所以不仅支持 Java，也支持 Groovy、Scala 等语言（特意支持了 Play 框架）
+ **SQL 语句记录**： 工具可记录应用程序发送到数据库的sql语句，默认支持 oracle 和 mysql 数据库，也提供了非常便利的接口扩展支持其它关系型数据库。[更多](#关于SQL和jdbc驱动)
+ **支持热插拔**

## 如何部署  
1. 准备jar包  
目前暂不保证提供较为及时的release文件，建议**从源代码打包**。本工程使用gradle构建，下载源代码后，进入agent目录，命令行输入`gradle jar`，即可在build/libs目录下得到所有需要的二进制文件。（当然您也可以直接从release中获取这些二进制文件）  

_为什么推荐使用源代码自己打包：很重要的一点原因是，工具jar包需要与您的测试系统在同一个java虚拟机下工作，这意味着工具的class文件必须由与您的应用java版本一致或更低的jdk编译生成，我提供的release文件使用**Java 8**编译，您可以在build.gradle文件中更改要使用的java版本_  
2. 部署到服务器  
任意找一个目录，将所有jar放到您的应用所在的服务器上，我推荐您使用一个独立的空目录，例如/home/user/agent_dir/  
3. 配置（冷部署）  
您需要将javaagent参数添加到web应用的java启动命令中，这一步根据您使用的中间件或具体web技术会各有差异。这里以tomcat为例，您可以修改tomcat/bin/catalina.sh，找到JAVA_OPTS="$JAVA_OPTS $JSSE_OPTS"一行，在其下添加`JAVA_OPTS="$JAVA_OPTS -javaagent:/home/user/agent_dir/remote-debug-agent.jar=includes=com.foo.bar,apiport=8098"`。其中第1个等号前为javaagent参数的固定格式，等号后的部分本工具的配置参数，由多个等号连接的键值对组成，各键值对由逗号分隔。  
> + **includes** 指定您想关注的程序包前缀，接口返回的代码执行细节仅包含指定范围的类，这是一个必传参数。多个包前缀可用冒号分隔，例如`includes=com.foo.bar:org.foo.bar`
> + **excludes** 您也可以使用这个参数，指定例外包前缀，例如`includes=com.foo.bar,excludes=com.foo.bar.util`
> + **apiport** 指定调试接口的端口号，如果不传该值，或设置为0，则不开启调试接口。  

这里展示的仅是一个基础配置，更多高级配置请参考后续各章节。  

## 使用方法  
### 测试/调试  
应用启动后，agent会开启api接口，部分接口介绍如下：  
> + `http://ip:8098/trace/start` 告知探针开始记录某个调用者的调用链。默认情况下，探针使用调用者的IP地址作为身份标识。例如从IP=10.20.30.40的机器上发送该请求后，通过该机器的浏览器访问被测应用，那么这些访问操作执行的代码将被记录下来。另外如果在发送本请求时，指定了header `test-coverage-sip: 10.20.30.50`，则探针后续将记录10.20.30.50这个IP来源执行的代码。
> + `http://ip:8098/trace/stop` 告知探针停止记录某个调用者的调用链。
> + `http://ip:8098/trace/list` 获取探针保存的代码执行记录，同样可以通过test-coverage-sip请求头来指定得到哪个调用者的记录。此接口默认仅返回一些基础信息，包括方法签名、入参和返回值。可带参数获取更多信息：
>> `covergae=true` 获取执行代码行号  
>> `sql=true` 获取执行的sql语句  
>> `timecost=true` 获取每个方法的执行耗时(ms)  
> + `http://ip:8098/trace/clean` 清空探针保存的属于某个调用者的记录  

### 测试覆盖率
严格来说测试覆盖率统计属于本工具的扩展应用范围的一部分，但由于这个功能非常实用，因此我也对其进行了一些额外的支持。
> _相信从上述介绍中您也可以了解到，其实得到了从list接口返回的代码行号等信息后，辅以一些本地化的开发即可实现代码覆盖率报告的效果。然而根据我的个人经验，如果想要达到比较好的效果，这个 “本地化的开发” 得非常的 **本地化**，您需要根据自己的源码管理方式、分支策略、配置管理规则、发布规则等制定自己的覆盖率统计方法。因此我并未像jacoco一样提供一套完整的测试覆盖率解决方案（况且在我看来没有人可以对集成环境的测试覆盖率统计提供通用的解决方案）。  
> 换句话说，本工具仅提供代码覆盖率中，“分子”部分的收集能力，至于“分母”的收集与整个结果的“求解”部分，需要您根据自己的具体情况来实现。_  

_本章节可能涉及一些与class文件结构相关的知识，您可能需要先了解相关知识再开始阅读。[关于class文件行号表](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html#jvms-4.7.12)_  

**如何记录覆盖率**  

覆盖率数据的记录不依赖于trace/start接口的调用，也无需额外的配置，探针启动后会默认开始记录覆盖率。默认情况下，探针只记录有**调用者**执行的代码，例如上面所说的有人在前端操作运行到的代码，或者您的应用提供了接口给别的应用使用，别的应用调用了接口所执行到的代码。而诸如应用中的某个定时任务线程执行到的代码，某个守护线程执行到的代码，是不记录的。如果您不需要有**调用者**这个条件，或者您想统计一个本地应用的覆盖率的话，可在探针启动参数中增加`dependIP=false`参数，这将使探针无条件的记录每一个includes范围内的类执行的方法。但缺点是会丢失覆盖率数据中“执行者身份”的信息。  

**覆盖率元文件**  

探针在启动后会给jvm虚拟机注册一个关闭钩子，当jvm正常关闭时，会将覆盖率数据写入1个元文件中。该文件默认位于agent jar包所在目录，可通过outputdir参数指定输出目录，例如`outputdir=data`则会在agent jar包所在目录中新建data目录，将源文件存放在其中。如果指定的值以 / 开头，探针会将其视为绝对路径。  
> _注意jvm关闭钩子仅在虚拟机正常关闭时起效，因此不要使用kill -9（linux系统中）或点击窗口关闭按钮（windows系统中）来停止应用，应使用kill/kill -15（linux系统中）或Ctrl+C（windows系统中）来关闭jvm。_  

另外您也可以发送`http://ip:8098/manage/dump`请求来主动落盘覆盖率数据。发送`http://ip:8098/manage/clean`则可以清空已记录的覆盖率数据（释放内存）  

**元文件保存了什么**  

探针使用了3个Map对象来记录覆盖率数据  
+ **调用方法表**: `Map<String, Set<String>> methodMap`Key为调用者身份，Value为该调用者执行到的方法签名。当启用`dependIP=false`参数时，该表只有一个元素，Key值为999.999.999.999  
+ **方法行号表**: `Map<String, ArrayList<Integer>> methodsLine`，Key为方法签名，Value为该方法的行号表。  
+ **覆盖率表**: `Map<String, boolean[]> methodCover`Key为IP&Method，即调用者身份和Method签名用 & 符号连接组成的字符串，Value为该方法每行被执行的情况。具个例子，假设一个方法如下:
```java
public double getNumber() {
    double r = Math.random();
    System.out.println(r);
    if(largeThanHalf(r)) {
        System.out.println("It's a big number");
    }
    return r;
}
```
该方法编译后会形成5个代码行，那么它对应的methodCover的value将是一个boolean[10]的数组。每2个元素表示1个代码行的行首与行尾是否被执行到了，假设该数组的值为`[true, true, true, true, true, true, false, false, true, true]`，则表示第1、2、3、5行被执行到了，而if分支内的第4行未被执行到。如果此方法的methodsLine表记录为`[10, 11, 12, 13, 14]`，则trace/list接口返回的覆盖行记录就[10, 12][14, 14]

探针通过类似如下的程序，将覆盖率数据写入元文件，因此用对应的java.io.ObjectInputStream按顺序读取，即可得到3个Map的数据，这就是本工具提供的覆盖率“分子”。
```java
ObjectOutputStream bos = new ObjectOutputStream(new FileOutputStream(f));
bos.writeObject(methodMap);
bos.writeObject(methodCover);
bos.writeObject(methodsLine);
```

## 进阶用法  
### 如何扩展本工具适配的web框架  
工具的线程隔离机制依赖于具体的WEB框架。JAVA EE的HttpServlet无疑是许多框架的底层结构，因此工具默认支持直接使用了HttpServlet，且没有重写其service方法的框架。另外我也为适配基于HttpServlet结构的框架提供了简单的接口。假设您的应用以一个com.foo.bar.MyServlet作为核心，且重写了HttpServlet的service方法，那么您需要：  
1. 写一个类，继承**com.github.rdagent.transformer.handler.DefaultServletAdatper**  
2. 重写injectClassNameList()方法，使其返回一个List，其中包含String值"com.foo.bar.MyServlet"  
3. 将此类打成jar包，放至remote-debug-agent.jar所在目录  

如此既可让探针适配您的servlet。  
> _注1：如果您不需要线程隔离机制，可添加`dependIP=false`参数直接使用本工具，根据我的经验这在某些情况下依然满足实际使用需要。例如当您确定某个时间系统只有您一个人使用的时候，_  
> _注2：JAVA的网络应用框架、组件非常丰富，我暂未对非HttpServlet架构的应用提供此类支持。如果您熟悉某个未被支持的框架，且希望在其上运用本工具的话，请联系我，让我们一起丰富其功能。_  
> _注3：线程隔离效果由探针的线程绑定功能提供，即程序运行至HttpServlet.service方法入口时，将当前线程与调用者身份进行绑定，在方法出口处进行解绑，因此只有运行在Servelt“后方”的程序代码才会被探针所记录，在“前方”的代码（比如filter中的代码）是不会被记录的，除非不启用线程隔离机制_  

### 如何在互联网环境下使用  
探针默认使用客户端的ip地址作为调用者的身份标识。但如果您的工作环境是互联网，或者因为其它原因您无法以一个固定的ip去访问被测应用的话，这种默认的方式可能就无法满足需要。但不用担心，类似上一章节，我也提供了一个便捷的方法，让您能够改变探针的调用者身份提取行为，使用请求中的其它信息来作为身份标识。您只需要：  
1. 写一个类，继承**com.github.rdagent.transformer.handler.DefaultServletAdatper**  
2. 重写extractIdentity()方法，返回您所需要的身份标识。您可以使用基类提供的getHttpXXX方法（比如 getHttpHeader()）得到请求携带的其它信息  
3. 将此类打成jar包，放至remote-debug-agent.jar所在目录  

> _注：目前我提供的获得请求中其它信息的方法可能还比较有限，如果无法满足您的需要，欢迎提出来我会尝试寻找解决办法。_  

### 关于SQL和jdbc驱动  
通过trace/list api，您可以获得代码执行的sql语句信息，但此功能与具体的数据库、或者说jdbc驱动有关，目前流行的数据库种类繁多，而我仅默认支持了oracle和mysql数据库。如果您使用的是其它数据库，也可以按照以下步骤，使本工具支持它：  
1. 写一个类，继承**com.github.rdagent.transformer.handler.DefaultJdbcAdapter**  
2. 重写filterClassName()方法，使其返回一个List，其中包含您所使用数据库jdbc驱动程序的包前缀（例如oracle为"oracle.jdbc"，mysql为"com.mysql"，PostgreSql为"org.postgresql"）。您可以解压缩一个jdbc驱动jar包来获知其包前缀是什么  
3. 将此类打成jar包，放至remote-debug-agent.jar所在目录  
  