## 测试覆盖率  

> _相信从首页介绍中您也可以了解到，其实得到了从list接口返回的代码行号等信息后，辅以一些本地化的开发即可实现代码覆盖率报告的效果。然而根据我的个人经验，如果想要达到比较好的效果，这个 “本地化的开发” 得非常的 **本地化**，您需要根据自己的源码管理方式、分支策略、配置管理规则、发布规则等制定自己的覆盖率统计方法。因此我并未像jacoco一样提供一套完整的测试覆盖率解决方案（况且在我看来没有人可以对集成环境的测试覆盖率统计提供通用的解决方案）。  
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
