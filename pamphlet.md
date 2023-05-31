# 配置手册  

## javaagent参数  
|参数名|含义|说明|示例|
| --- | ---|--- |--- |
|includes|探针关注的类前缀范围|必填，多个范围由:隔开。支持使用正则表达式（perl或java格式）|includes=com.foo.bar|
|excludes|例外类的范围|多个范围由:隔开。前缀范围支持使用正则表达式（perl或java格式）。@开头的类全名或简单名字表示排除使用了特定注解的类（注解的生命周期需为RUNTIME或CLASS）|excludes=com.foo.bar.pub:@Entity|
|apiport|指定探针提供的api端口|不填或为0则不开启api端口|apiport=8098|
|outputdir|覆盖率文件保存目录|默认为agent所在的目录，/开头为绝对路径，非/开头为相对于agent所在目录的路径|outputdir=data|
|dependIP|开关线程隔离模式|true/false，默认为true，即开启线程隔离|dependIP=false|
|traceMax|限制trace/list保存的方法数量|默认为65535，达到上限后会从先记录的方法开始删除|traceMax=100000|
|asmVersion|指定asm的api版本|asm是用于修改底层字节码的工具库，因Java版本众多，您可能会碰到需要指定使用某个版本的api的情况（通常在agent启动阶段的报错日志中都会有明显的日志），默认为ASM5，可选值请查看[ASM的API文档](https://asm.ow2.io/javadoc/org/objectweb/asm/Opcodes.html#ASM4)|asmVersion=ASM7|  

## java命令行-D参数  
|参数名|含义|说明|示例|
| --- | ---|--- |--- |
|rdagent.trace|进程级trace开关|本地程序适用，为true时，等同于在程序开始运行前即向探针发送了trace/start的请求。默认为false，请和dependIP=false配合适用|-Drdagent.trace=true|
|rdagent.trace.time|进程级trace参数|本地程序适用，类似于 trace/list 请求中的timecost参数，默认为false|-Drdagent.trace.time=true|
|rdagent.trace.lines|进程级trace参数|本地程序适用，类似于 trace/list 请求中的coverage参数，默认为false|-Drdagent.trace.lines=true|
|rdagent.trace.sql|进程级trace参数|本地程序适用，类似于 trace/list 请求中的sql参数，默认为false|-Drdagent.trace.sql=true|
|rdagent.coverage|进程级覆盖率开关|默认为true。为false时，进程正常结束时不生成覆盖率元数据文件|-Drdagent.coverage=false|  

## api接口参数  
<table>
  <tr>
    <th>接口</th>
    <th>参数</th>
    <th>含义</th>
    <th>说明</th>
  </tr>
  <tr>
    <td>trace/start</td>
    <td>无</td>
    <td>开始记录某调用者执行的代码</td>
    <td>默认目标为身份是本请求IP的调用者</td>
  </tr>
  <tr>
    <td rowspan="3">trace/list</td>
    <td>coverage</td>
    <td>是否显示覆盖的代码行号</td>
    <td>true/false，默认为false</td>
  </tr>
  <tr>
    <td>timecost</td>
    <td>是否显示方法耗时</td>
    <td>true/false，默认为false</td>
  </tr>
  <tr>
    <td>sql</td>
    <td>是否显示sql语句</td>
    <td>true/false，默认为false</td>
  </tr>
  <tr>
    <td>trace/stop</td>
    <td>无</td>
    <td>停止记录某调用者执行的代码</td>
    <td>默认目标为身份是本请求IP的调用者</td>
  </tr>
  <tr>
    <td>trace/clean</td>
    <td>无</td>
    <td>清空某调用者执行的代码记录</td>
    <td>默认目标为身份是本请求IP的调用者</td>
  </tr>
  <tr>
    <td colspan="4">以上请求均可携带header <strong>test-coverage-sip</strong>，若带有该header，则使用其值来指定目标，而非用请求IP</td>
  </tr>
  <tr>
    <td>manage/dump</td>
    <td>logfile</td>
    <td>将覆盖率数据写入磁盘，logfile可指定文件名</td>
    <td>如无参数，则使用时间戳作为文件名</td>
  </tr>
  <tr>
    <td>manage/clean</td>
    <td>ip</td>
    <td>清空内存中的覆盖率数据，可用ip参数指定清理某个调用者的数据</td>
    <td>如无参数，则清空所有调用者的数据。一个请求可携带多个ip参数</td>
  </tr>
  <tr>
    <td>manage/detach</td>
    <td>无</td>
    <td>热卸载探针，并关闭api接口</td>
    <td>参见热插拔的说明</td>
  </tr>
</table>
