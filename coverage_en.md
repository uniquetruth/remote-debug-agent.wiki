## Intergration Testing Coverage  

> _I believe that you can find out some ways about testing coverage according to the information on this Wiki's home page. As we can get line numbers from trace/list interface, adding some local development based on your own source code repository, every can get their own testing coverage report. But according my personal experience of intergration testing coverage, the "local development" should be extreme **locally** so that you can get an acceptable effect. So not like Jacoco, I don't provide a general and full solution of testing coverage. (I even don't think anyone can or should provide a general and full solution.)  
> In other words, about testing coverage, I just provide solution of collecting "numerator". You should find your own solutions about "denominator" and calculating the rate._  

_Reading this chapter may require some knowledge about structure of class file. [About the line number table of class file](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html#jvms-4.7.12)_  

**How to record coverage raw data**  

Recording coverage raw data doesn't rely on trace/start interface, nor need to extra config. The agent starts to record coverage data automatically since it launched. By default, it only record codes which belong to an **Invoker**. Like I described on the home page, such as someone clicks a button and triggers an execution, or codes in an interface an invoked by another application. Other codes like executed by a timer, or executed by deamon threads, they are not recorded. If you don't want the **Invoker** condition, or you want to collect coverage data for a local application, you can add `dependIP=false` in the agent's parameters. It will allow agent to record every method of classes in the **includes** scope. But remember, it also makes agent do not record "invoker's identification".  

**Coverage raw data**  

The agent registers a shutdown hook for JVM after it launched. When JVM shutting down normally, this hook saves all coverage raw data into a file. The default location is the directory of agent jar's, it can be changed by outputdir parameter. E.g. `outputdir=data` a directory named data will be created in the agent jar's directory, can raw data will be store in it. If the value starts with / , it indicates an absolute path.  
> _Notice: the JVM shutdown hooks only executes when shutting down normally. So don't use kill -9(in Linux) or click X of the web application's window(in Windows) to stop you application. Better to use kill/kill -15(in Linux) or Ctrl+C(in Windows) to close JVM._  

Besides you can send a `http://ip:8098/manage/dump` request to dump coverage data into disk at any time. Sending a `http://ip:8098/manage/clean` request can clean all coverage data in memory.  

**What are in the raw data file**  

The agent uses 3 Map objects to store coverage data.  
+ **Methods are executed**: `Map<String, Set<String>> methodMap`, Key is invoker's identification, Value is method signature. If `dependIP=false` was used, there is only one element in this map, its Key is 999.999.999.999  
+ **Methods' line numbers**: `Map<String, ArrayList<Integer>> methodsLine`, Key is method signtaure, Value is this method's line numbers.  
+ **Coverage map**: `Map<String, boolean[]> methodCover`, Key is IP&Method(invoker's identification and method signature, connected by a & mark), Value is an array of probes. E.g. we have a method like this:  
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
After compiling, there will be 5 lines in class file. Then in the coverage map, its value is a boolean[10] array. Every two elements indicate one code line's coverage(if the head and the rear of this line executed). Assume this array is `[true, true, true, true, true, true, false, false, true, true]`, it means 1st, 2nd, 3rd and 5th lines are executed, the 4th line isn't. If this method's value of methodsLine is `[10, 11, 12, 13, 14]`, it means the response of trace/list interface is [10, 12][14, 14].  

The agent uses program like below to save coverage data into raw files. So you can use java.io.ObjectInputStream to obtain 3 Maps in order. This is the "numerator".
```java
ObjectOutputStream bos = new ObjectOutputStream(new FileOutputStream(f));
bos.writeObject(methodMap);
bos.writeObject(methodCover);
bos.writeObject(methodsLine);
```
