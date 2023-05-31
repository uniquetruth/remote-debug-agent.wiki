# Config Manual  

## javaagent's parameters  
|name|meaning|discription|example|
| --- | ---|--- |--- |
|includes|the prefix of including scopes|Required, use : to separate multiple scopes. Support regular expression(Perl or Java format)|includes=com.foo.bar|
|excludes|the prefix of excluding scopes|Use : to separate multiple scopes. Support regular expression(Perl or Java format). Scope starts with @ indicates classes that use an annotation(The RetentionPolicy of annotation must be CLASS or RUNTIME)|excludes=com.foo.bar.pub:@Entity|
|apiport|number of api port|Default or 0 means not open api|apiport=8098|
|outputdir|the directory of coverage data stored|Default is the same with agent jar's directory. Use initial "/" to indicate an absolute path, otherwise a path relative to agent jar's directory|outputdir=data|
|dependIP|the switch of thread isolation|true/false, default is true, enable thread isolation|dependIP=false|
|traceMax|limited length of trace/list|Default is 65535 methods, it's a FIFO queue|traceMax=100000|
|asmVersion|specify the api version of ASM|ASM is a tool to manipulate class byte code, since there are many Java versions, you may need to use a specific asm api version(Typically you will find some obvious error messages in the log of booting phase). Default value is ASM5, all available values can be found in the [ASM's api doc](https://asm.ow2.io/javadoc/org/objectweb/asm/Opcodes.html#ASM4)|asmVersion=ASM7|  

## java command line -D parameters  
|name|meaning|discription|example|
| --- | ---|--- |--- |
|rdagent.trace|progress's tracing switch|Designed for local application. Setting true equals to send a trace/start request before application running. Default is false, need to use it with dependIP=false|-Drdagent.trace=true|
|rdagent.trace.time|parameter for progress's tracing|Designed for local application. Like timecost parameter in trace/list request, default is false|-Drdagent.trace.time=true|
|rdagent.trace.lines|parameter for progress's tracing|Designed for local application. Like coverage parameter in trace/list request, default is false|-Drdagent.trace.lines=true|
|rdagent.trace.sql|parameter for progress's tracing|Designed for local application. Like sql parameter in trace/list request, default is false|-Drdagent.trace.sql=true|
|rdagent.coverage|progress's coverage switch|Default is true. False means no coverage raw data saved when application stops|-Drdagent.coverage=false|  

## api port parameters  
<table>
  <tr>
    <th>interface</th>
    <th>parameter</th>
    <th>meaning</th>
    <th>discription</th>
  </tr>
  <tr>
    <td>trace/start</td>
    <td> - </td>
    <td>start to record executing information of an invoker</td>
    <td>default invoker has the same IP with this request</td>
  </tr>
  <tr>
    <td rowspan="3">trace/list</td>
    <td>coverage</td>
    <td>if print covered line numbers</td>
    <td>true/false, default is false</td>
  </tr>
  <tr>
    <td>timecost</td>
    <td>if print time cost of methods</td>
    <td>true/false, default is false</td>
  </tr>
  <tr>
    <td>sql</td>
    <td>if print sql expressions</td>
    <td>true/false, default is false</td>
  </tr>
  <tr>
    <td>trace/stop</td>
    <td> - </td>
    <td>stop to record executing information of an invoker</td>
    <td>default invoker has the same IP with this request</td>
  </tr>
  <tr>
    <td>trace/clean</td>
    <td> - </td>
    <td>clean the trace records of a invoker</td>
    <td>default invoker has the same IP with this request</td>
  </tr>
  <tr>
    <td colspan="4">the above requests may use header <strong>test-coverage-sip</strong> to specify an invoker, instead of request's IP</td>
  </tr>
  <tr>
    <td>manage/dump</td>
    <td>logfile</td>
    <td>dump coverage data into disk, use logfile to specify the file name</td>
    <td>default file name is timestamp</td>
  </tr>
  <tr>
    <td>manage/clean</td>
    <td>ip</td>
    <td>clean the coverage data in memory, use ip to specify an invoker's data</td>
    <td>all data will be cleaned without parameter, multiple ip parameters are allowed</td>
  </tr>
  <tr>
    <td>manage/detach</td>
    <td> - </td>
    <td>hot-detach the agent and close api port</td>
    <td>see also hot-plugging in QandA</td>
  </tr>
</table>
