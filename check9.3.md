# PostgreSQL 9.3.1 中文手册的翻译校对 #

## 为什么要进行校对 ##
目前PG的中文手册已经翻译完成，但校对工作严重滞后，文档中有很多地方的翻译还不太理想。所以我们希望能有更多人志愿者参与校对工作，进一步完善PG中文手册。

## PG手册的构成 ##
PG手册由若干sgml文件（准确的说应该是sgml格式的docbook）构成，PG中文手册在翻译时将原始sgml文件中需要翻译的tag用注释包起来，然后再拷贝一份进行翻译。比如下面这个sgml的片段：

    <!--
    <title>Server Administration</title>
    -->
    <title>服务器管理</title>
  
    <partintro>
    <!--
    <para>
    This part covers topics that are of interest to a
    <productname>PostgreSQL</> database administrator.  This includes
    installation of the software, set up and configuration of the
    server, management of users and databases, and maintenance tasks.
    Anyone who runs a <productname>PostgreSQL</> server, even for
    personal use, but especially in production, should be familiar
    with the topics covered in this part.
    </para>
    -->
    <para>
    这部分覆盖的内容是那些 <productname>PostgreSQL</> 数据库管理员感兴趣的东西。
    包括安装软件、设置和配置服务器、管理用户和数据库、日常维护任务。任何运行 
    <productname>PostgreSQL</> 服务器的人，尤其是生产环境中的使用者，
    都应该熟悉这部分中讨论的内容。
    </para>


## 参与规则 ##
1. 校对者只需具备基本的IT知识，能够理解PG手册中讲述的内容即可。   
2. 校对作业以sgml文件为单位，但对于很大的sgml文件，也可以按章节拆成多份。   
3. 为了避免不必要的重复校对，校对前先在[作业分工及进度]中对要校对的sgml文件进行预定。   
4. 预定校对作业时，注意sgml文件的大小（行数），不建议一次预定太多，希望量力而行。   
5. 预定了某个sgml文件并不代表别人不会同时修改这个文件，所以如果克隆了git仓库到本地，仍然要注意及时从远程仓库同步更新。   
6. 如果某个sgml文件的校对工作进展缓慢，或某个已校对的sgml文件仍有翻译问题，可以对正在校对或已经校对过的sgml文件进行再次校对。   
7. 有任何问题可以发行Issues，或到翻译QQ群:309292849进行讨论。    
8. 希望尽量加入翻译QQ群:309292849，便于相关事宜的通知和讨论。


## 校对步骤 ##
0. 登录github   
   如果还没有github账号，先注册一个，然后登录。
1. 校对预定   
   点击本页面右上角的Edit按按钮编辑下面的[作业分工及进度]，在要预定的sgml文件的"校对预定By:"后面填上自己的github的用户名，比如“校对预定By:@XXX”。 同时把sgml文件的的状态从"待校对"改成”校对中“ 。
   对于很大的sgml文件，也可以只预定其中的一部门章节，比如： “校对预定By:[9.1~9.6]@XXX,[9.7~9.10]@YYY”
2. 检查译文    
   对照英文原文检查译文。可以点开下面对应sgml文件的链接，对照sgml中被注释的英文原文进行检查(发现问题可以在线修改)；也可以点开下面的章节标题在线浏览翻译后的html，对照[PG官网英文手册](http://www.postgresql.org/docs/9.3/static/index.html)或sgml中被注释的英文原文进行检查。如果釆用后一种方法，请务必在校对完成后再确认一下sgml文件中的所有章节都已经检查过了。
3. 问题纠正   
   如果发现问题直接修改sgml文件，修改完成后发送pull request请求。对暂时不太好处理的问题可以[发行issues](https://github.com/postgres-cn/pgdoc-cn/issues/new)报告。    
   修改sgml文件可以在线修改,也可以离线修改后再通过git push推送修改请求。在线修改点开下面对应sgml文件的链接即可。至于离线修改的方法请自行百度github的用法。对大sgml文件的校对修改，github在线修改的响应比较慢，建议釆用离线方式。
   参考:   
   - [PostgreSQL9.3中文手册的在线纠错](http://blog.chinaunix.net/uid-20726500-id-5056303.html)
   - [校对修改的例子(oid2name.sgml)](https://github.com/postgres-cn/pgdoc-cn/commit/facd6d07278534418d28e0cfccc763c7f2cc0afe)
4. 状态更新    
   校对完成后在[作业分工及进度]中更新校对状态，比如“校对完成By:@XXX”。同时把sgml文件的的状态从"校对中"改成”完成“    
   也可以在校对中途更新状态，比如，如果已经完成9.1节到9.6节的校对并把发现的问题通过pull request或issues处理过了，可以更新状态为"校对完成By:[9.1~9.6]@XXX"


## 作业分工及进度 ##

状态:待翻译，翻译中，待校对，校对中，完成


1.   [*postgres.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/postgres.sgml)    [**PostgreSQL 9.3.1 中文手册**](http://postgres.cn/docs/9.3/index.html)    共274行   **完成**    
翻译By:@ChenHuajun    校对预定By:媛媛    校对完成By:媛媛

2.   [*legal.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/legal.sgml)    [**Legal Notice**](http://postgres.cn/docs/9.3/LEGALNOTICE.html)    共48行   **完成**    
翻译By:@ChenHuajun    校对预定By:阿弟    校对完成By:阿弟

    ### Preface ###

3.   [*intro.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/intro.sgml)    [**前言**](http://postgres.cn/docs/9.3/preface.html)    共161行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

4.   [*history.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/history.sgml)    [**PostgreSQL简史**](http://postgres.cn/docs/9.3/history.html)    共222行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

5.   [*notation.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/notation.sgml)    [**格式约定**](http://postgres.cn/docs/9.3/notation.html)    共31行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

6.   [*info.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/info.sgml)    [**更多信息**](http://postgres.cn/docs/9.3/resources.html)    共69行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

    ### I. Tutorial ###

7.   [*problems.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/problems.sgml)    [**Bug汇报指导**](http://postgres.cn/docs/9.3/bug-reporting.html)    共366行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

8.   [*start.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/start.sgml)    [**1.从头开始**](http://postgres.cn/docs/9.3/tutorial-start.html)    共411行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

9.   [*query.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/query.sgml)    [**2.SQL语言**](http://postgres.cn/docs/9.3/tutorial-sql.html)    共880行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

10.   [*advanced.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/advanced.sgml)    [**3.高级特性**](http://postgres.cn/docs/9.3/tutorial-advanced.html)    共717行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

    ### II. The SQL Language ###

11.   [*syntax.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/syntax.sgml)    [**4.SQL语法**](http://postgres.cn/docs/9.3/sql-syntax.html)    共2508行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

12.   [*ddl.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ddl.sgml)    [**5.数据定义**](http://postgres.cn/docs/9.3/ddl.html)    共3201行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

13.   [*dml.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/dml.sgml)    [**6.数据操作**](http://postgres.cn/docs/9.3/dml.html)    共255行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

14.   [*queries.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/queries.sgml)    [**7.查询**](http://postgres.cn/docs/9.3/queries.html)    共2094行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

15.   [*datatype.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/datatype.sgml)    [**8.数据类型**](http://postgres.cn/docs/9.3/datatype.html)    共4666行   **校对中**    
翻译By:瀚高-韩悦悦    校对预定By:@xiaowing    校对完成By:[~8.1]@xiaowing

16.   [*array.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/array.sgml)    [**8.15.Arrays**](http://postgres.cn/docs/9.3/arrays.html)    共723行   **校对中**    
翻译By:瀚高-韩悦悦    校对预定By:@媛媛    校对完成By:

17.   [*rowtypes.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/rowtypes.sgml)    [**8.16.复合类型**](http://postgres.cn/docs/9.3/rowtypes.html)    共330行   **校对中**    
翻译By:瀚高-韩悦悦    校对预定By:@sannmaime    校对完成By:

18.   [*rangetypes.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/rangetypes.sgml)    [**8.17.范围类型**](http://postgres.cn/docs/9.3/rangetypes.html)    共508行   **完成**    
翻译By:motes    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

19.   [*func.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/func.sgml)    [**9.函数和操作符**](http://postgres.cn/docs/9.3/functions.html)    共16370行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

20.   [*typeconv.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/typeconv.sgml)    [**10.类型转换**](http://postgres.cn/docs/9.3/typeconv.html)    共1004行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

21.   [*indices.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/indices.sgml)    [**11.索引**](http://postgres.cn/docs/9.3/indexes.html)    共1198行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

22.   [*textsearch.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/textsearch.sgml)    [**12.全文检索**](http://postgres.cn/docs/9.3/textsearch.html)    共3668行   **校对中**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:

23.   [*mvcc.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/mvcc.sgml)    [**13.并发控制**](http://postgres.cn/docs/9.3/mvcc.html)    共1558行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

24.   [*perform.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/perform.sgml)    [**14.性能提升技巧**](http://postgres.cn/docs/9.3/performance-tips.html)    共1576行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

    ### III. Server Administration ###

25.   [*installation.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/installation.sgml)    [**15.源码安装**](http://postgres.cn/docs/9.3/installation.html)    共2973行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@CuiK    校对完成By:@CuiK

26.   [*install-windows.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/install-windows.sgml)    [**16.Windows下用源代码安装**](http://postgres.cn/docs/9.3/install-windows.html)    共611行   **完成**    
翻译By:北极之北    校对预定By:@CuiK    校对完成By:@CuiK

27.   [*runtime.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/runtime.sgml)    [**17.服务器设置和操作**](http://postgres.cn/docs/9.3/runtime.html)    共2290行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

28.   [*config.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/config.sgml)    [**18.服务器配置**](http://postgres.cn/docs/9.3/runtime-config.html)    共6798行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

29.   [*client-auth.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/client-auth.sgml)    [**19.用户认证**](http://postgres.cn/docs/9.3/client-authentication.html)    共1804行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

30.   [*user-manag.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/user-manag.sgml)    [**20.数据库角色**](http://postgres.cn/docs/9.3/user-manag.html)    共442行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

31.   [*manage-ag.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/manage-ag.sgml)    [**21.管理数据库**](http://postgres.cn/docs/9.3/managing-databases.html)    共510行   **校对中**    
翻译By:瀚高-韩悦悦    校对预定By:@YuGuangHong    校对完成By:@YuGuangHong

32.   [*charset.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/charset.sgml)    [**22.区域**](http://postgres.cn/docs/9.3/charset.html)    共1540行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

33.   [*maintenance.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/maintenance.sgml)    [**23.日常数据库维护工作**](http://postgres.cn/docs/9.3/maintenance.html)    共883行   **校对中**    
翻译By:瀚高-韩悦悦    校对预定By:@YuGuangHong    校对完成By:

34.   [*backup.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/backup.sgml)    [**24.备份与恢复**](http://postgres.cn/docs/9.3/backup.html)    共1426行   **校对中**    
翻译By:瀚高-韩悦悦    校对预定By:@ldming    校对完成By:

35.   [*high-availability.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/high-availability.sgml)    [**25.高可用性与负载均衡，复制**](http://postgres.cn/docs/9.3/high-availability.html)    共2197行   **校对中**    
翻译By:瀚高-韩悦悦    校对预定By:@ldming    校对完成By:

36.   [*recovery-config.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/recovery-config.sgml)    [**26.恢复配置**](http://postgres.cn/docs/9.3/recovery-config.html)    共361行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@hayleeliu    校对完成By:@hayleeliu

37.   [*monitoring.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/monitoring.sgml)    [**27.监控数据库的活动**](http://postgres.cn/docs/9.3/monitoring.html)    共2539行   **校对中**    
翻译By:瀚高-韩悦悦    校对预定By:@YuGuangHong    校对完成By:

38.   [*diskusage.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/diskusage.sgml)    [**28.监控磁盘使用情况**](http://postgres.cn/docs/9.3/diskusage.html)    共144行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

39.   [*wal.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/wal.sgml)    [**29.可靠性和预写式日志**](http://postgres.cn/docs/9.3/wal.html)    共766行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ldming    校对完成By:@ldming

40.   [*regress.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/regress.sgml)    [**30.回归测试**](http://postgres.cn/docs/9.3/regress.html)    共605行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

    ### IV. Client Interfaces ###

41.   [*libpq.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/libpq.sgml)    [**31.libpq - C 库**](http://postgres.cn/docs/9.3/libpq.html)    共8240行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

42.   [*lobj.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/lobj.sgml)    [**32.大对象**](http://postgres.cn/docs/9.3/largeobjects.html)    共853行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

43.   [*ecpg.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ecpg.sgml)    [**33.ECPG - 在C中嵌入SQL**](http://postgres.cn/docs/9.3/ecpg.html)    共9678行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

44.   [*information_schema.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/information_schema.sgml)    [**34.信息模式**](http://postgres.cn/docs/9.3/information-schema.html)    共6612行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

    ### V. Server Programming ###

45.   [*extend.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/extend.sgml)    [**35.扩展SQL**](http://postgres.cn/docs/9.3/extend.html)    共1206行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

46.   [*xfunc.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/xfunc.sgml)    [**35.3.用户定义的函数**](http://postgres.cn/docs/9.3/xfunc.html)    共3388行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

47.   [*dfunc.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/dfunc.sgml)    [**编译和链接动态加载的函数**](http://postgres.cn/docs/9.3/dfunc.html)    共299行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

48.   [*xaggr.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/xaggr.sgml)    [**35.10.用户定义聚集**](http://postgres.cn/docs/9.3/xaggr.html)    共196行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

49.   [*xtypes.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/xtypes.sgml)    [**35.11.用户定义类型**](http://postgres.cn/docs/9.3/xtypes.html)    共294行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

50.   [*xoper.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/xoper.sgml)    [**35.12.用户定义操作符**](http://postgres.cn/docs/9.3/xoper.html)    共466行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

51.   [*xindex.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/xindex.sgml)    [**35.14.扩展索引接口**](http://postgres.cn/docs/9.3/xindex.html)    共1177行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

52.   [*trigger.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/trigger.sgml)    [**36.触发器**](http://postgres.cn/docs/9.3/triggers.html)    共842行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

53.   [*event-trigger.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/event-trigger.sgml)    [**37.事件触发器**](http://postgres.cn/docs/9.3/event-triggers.html)    共822行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

54.   [*rules.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/rules.sgml)    [**38.规则系统**](http://postgres.cn/docs/9.3/rules.html)    共2438行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

55.   [*xplang.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/xplang.sgml)    [**39.过程语言**](http://postgres.cn/docs/9.3/xplang.html)    共239行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

56.   [*plpgsql.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/plpgsql.sgml)    [**40.PL/pgSQL - SQL过程语言**](http://postgres.cn/docs/9.3/plpgsql.html)    共5384行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

57.   [*pltcl.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pltcl.sgml)    [**41.PL/Tcl - Tcl 过程语言**](http://postgres.cn/docs/9.3/pltcl.html)    共778行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

58.   [*plperl.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/plperl.sgml)    [**42.PL/Perl - Perl 过程语言**](http://postgres.cn/docs/9.3/plperl.html)    共1389行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

59.   [*plpython.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/plpython.sgml)    [**43.PL/Python - Python 过程语言**](http://postgres.cn/docs/9.3/plpython.html)    共1440行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

60.   [*spi.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/spi.sgml)    [**44.服务器编程接口**](http://postgres.cn/docs/9.3/spi.html)    共4260行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

61.   [*bgworker.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/bgworker.sgml)    [**45.后台工作进程**](http://postgres.cn/docs/9.3/bgworker.html)    共138行   **完成**    
翻译By:motes    校对预定By:@韩悦悦    校对完成By:韩悦悦

    ### VI. Reference ###

62.   [*reference.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/reference.sgml)    [**参考手册**](http://postgres.cn/docs/9.3/reference.html)    共262行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

    #### VI. Reference -> I. SQL Commands ####

63.   [*ref/abort.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/abort.sgml)    [**ABORT**](http://postgres.cn/docs/9.3/sql-abort.html)    共100行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

64.   [*ref/alter_aggregate.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_aggregate.sgml)    [**ALTER AGGREGATE**](http://postgres.cn/docs/9.3/sql-alteraggregate.html)    共148行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

65.   [*ref/alter_collation.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_collation.sgml)    [**ALTER COLLATION**](http://postgres.cn/docs/9.3/sql-altercollation.html)    共127行   **完成**    
翻译By:游侠    校对预定By:阿弟    校对完成By:阿弟

66.   [*ref/alter_conversion.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_conversion.sgml)    [**ALTER CONVERSION**](http://postgres.cn/docs/9.3/sql-alterconversion.html)    共127行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

67.   [*ref/alter_database.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_database.sgml)    [**ALTER DATABASE**](http://postgres.cn/docs/9.3/sql-alterdatabase.html)    共215行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

68.   [*ref/alter_default_privileges.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_default_privileges.sgml)    [**ALTER DEFAULT PRIVILEGES**](http://postgres.cn/docs/9.3/sql-alterdefaultprivileges.html)    共221行   **完成**    
翻译By:游侠    校对预定By:媛媛    校对完成By:媛媛

69.   [*ref/alter_domain.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_domain.sgml)    [**ALTER DOMAIN**](http://postgres.cn/docs/9.3/sql-alterdomain.html)    共347行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

70.   [*ref/alter_extension.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_extension.sgml)    [**ALTER EXTENSION**](http://postgres.cn/docs/9.3/sql-alterextension.html)    共314行   **完成**    
翻译By:游侠    校对预定By:媛媛    校对完成By:媛媛

71.   [*ref/alter_event_trigger.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_event_trigger.sgml)    [**ALTER EVENT TRIGGER**](http://postgres.cn/docs/9.3/sql-altereventtrigger.html)    共105行   **待校对**    
翻译By:forone    校对预定By:@待认领    校对完成By:

72.   [*ref/alter_foreign_data_wrapper.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_foreign_data_wrapper.sgml)    [**ALTER FOREIGN DATA WRAPPER**](http://postgres.cn/docs/9.3/sql-alterforeigndatawrapper.html)    共186行   **待校对**    
翻译By:aven    校对预定By:@待认领    校对完成By:

73.   [*ref/alter_foreign_table.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_foreign_table.sgml)    [**ALTER FOREIGN TABLE**](http://postgres.cn/docs/9.3/sql-alterforeigntable.html)    共371行   **完成**    
翻译By:山东王瑜    校对预定By:媛媛    校对完成By:媛媛

74.   [*ref/alter_function.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_function.sgml)    [**ALTER FUNCTION**](http://postgres.cn/docs/9.3/sql-alterfunction.html)    共330行   **完成**    
翻译By:doudou586    校对预定By:韩悦悦   校对完成By:韩悦悦

75.   [*ref/alter_group.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_group.sgml)    [**ALTER GROUP**](http://postgres.cn/docs/9.3/sql-altergroup.html)    共128行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

76.   [*ref/alter_index.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_index.sgml)    [**ALTER INDEX**](http://postgres.cn/docs/9.3/sql-alterindex.html)    共225行   **完成**    
翻译By:doudou586    校对预定By:媛媛    校对完成By:媛媛

77.   [*ref/alter_language.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_language.sgml)    [**ALTER LANGUAGE**](http://postgres.cn/docs/9.3/sql-alterlanguage.html)    共91行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

78.   [*ref/alter_large_object.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_large_object.sgml)    [**ALTER LARGE OBJECT**](http://postgres.cn/docs/9.3/sql-alterlargeobject.html)    共80行   **完成**    
翻译By:held    校对预定By:@lyhabc    校对完成By:@lyhabc

79.   [*ref/alter_materialized_view.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_materialized_view.sgml)    [**ALTER MATERIALIZED VIEW**](http://postgres.cn/docs/9.3/sql-altermaterializedview.html)    共167行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

80.   [*ref/alter_operator.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_operator.sgml)    [**ALTER OPERATOR**](http://postgres.cn/docs/9.3/sql-alteroperator.html)    共128行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

81.   [*ref/alter_opclass.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_opclass.sgml)    [**ALTER OPERATOR CLASS**](http://postgres.cn/docs/9.3/sql-alteropclass.html)    共119行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

82.   [*ref/alter_opfamily.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_opfamily.sgml)    [**ALTER OPERATOR FAMILY**](http://postgres.cn/docs/9.3/sql-alteropfamily.html)    共351行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

83.   [*ref/alter_role.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_role.sgml)    [**ALTER ROLE**](http://postgres.cn/docs/9.3/sql-alterrole.html)    共326行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

84.   [*ref/alter_rule.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_rule.sgml)    [**ALTER RULE**](http://postgres.cn/docs/9.3/sql-alterrule.html)    共105行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

85.   [*ref/alter_schema.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_schema.sgml)    [**ALTER SCHEMA**](http://postgres.cn/docs/9.3/sql-alterschema.html)    共100行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

86.   [*ref/alter_sequence.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_sequence.sgml)    [**ALTER SEQUENCE**](http://postgres.cn/docs/9.3/sql-altersequence.html)    共319行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

87.   [*ref/alter_server.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_server.sgml)    [**ALTER SERVER**](http://postgres.cn/docs/9.3/sql-alterserver.html)    共144行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

88.   [*ref/alter_table.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_table.sgml)    [**ALTER TABLE**](http://postgres.cn/docs/9.3/sql-altertable.html)    共1116行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

89.   [*ref/alter_tablespace.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_tablespace.sgml)    [**ALTER TABLESPACE**](http://postgres.cn/docs/9.3/sql-altertablespace.html)    共134行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

90.   [*ref/alter_tsconfig.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_tsconfig.sgml)    [**ALTER TEXT SEARCH CONFIGURATION**](http://postgres.cn/docs/9.3/sql-altertsconfig.html)    共189行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

91.   [*ref/alter_tsdictionary.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_tsdictionary.sgml)    [**ALTER TEXT SEARCH DICTIONARY**](http://postgres.cn/docs/9.3/sql-altertsdictionary.html)    共170行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

92.   [*ref/alter_tsparser.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_tsparser.sgml)    [**ALTER TEXT SEARCH PARSER**](http://postgres.cn/docs/9.3/sql-altertsparser.html)    共93行   **完成**    
翻译By:doudou586    校对预定By:@lyhabc    校对完成By:@lyhabc

93.   [*ref/alter_tstemplate.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_tstemplate.sgml)    [**ALTER TEXT SEARCH TEMPLATE**](http://postgres.cn/docs/9.3/sql-altertstemplate.html)    共93行   **完成**    
翻译By:doudou586    校对预定By:@lyhabc    校对完成By:@lyhabc

94.   [*ref/alter_trigger.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_trigger.sgml)    [**ALTER TRIGGER**](http://postgres.cn/docs/9.3/sql-altertrigger.html)    共114行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

95.   [*ref/alter_type.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_type.sgml)    [**ALTER TYPE**](http://postgres.cn/docs/9.3/sql-altertype.html)    共344行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

96.   [*ref/alter_user.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_user.sgml)    [**ALTER USER**](http://postgres.cn/docs/9.3/sql-alteruser.html)    共74行   **完成**    
翻译By:doudou586    校对预定By:@lyhabc    校对完成By:@lyhabc

97.   [*ref/alter_user_mapping.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_user_mapping.sgml)    [**ALTER USER MAPPING**](http://postgres.cn/docs/9.3/sql-alterusermapping.html)    共124行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

98.   [*ref/alter_view.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/alter_view.sgml)    [**ALTER VIEW**](http://postgres.cn/docs/9.3/sql-alterview.html)    共188行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

99.   [*ref/analyze.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/analyze.sgml)    [**ANALYZE**](http://postgres.cn/docs/9.3/sql-analyze.html)    共227行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

100.   [*ref/begin.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/begin.sgml)    [**BEGIN**](http://postgres.cn/docs/9.3/sql-begin.html)    共161行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

101.   [*ref/checkpoint.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/checkpoint.sgml)    [**CHECKPOINT**](http://postgres.cn/docs/9.3/sql-checkpoint.html)    共64行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

102.   [*ref/close.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/close.sgml)    [**CLOSE**](http://postgres.cn/docs/9.3/sql-close.html)    共132行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

103.   [*ref/cluster.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/cluster.sgml)    [**CLUSTER**](http://postgres.cn/docs/9.3/sql-cluster.html)    共227行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

104.   [*ref/comment.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/comment.sgml)    [**COMMENT**](http://postgres.cn/docs/9.3/sql-comment.html)    共313行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

105.   [*ref/commit.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/commit.sgml)    [**COMMIT**](http://postgres.cn/docs/9.3/sql-commit.html)    共96行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

106.   [*ref/commit_prepared.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/commit_prepared.sgml)    [**COMMIT PREPARED**](http://postgres.cn/docs/9.3/sql-commit-prepared.html)    共107行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

107.   [*ref/copy.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/copy.sgml)    [**COPY**](http://postgres.cn/docs/9.3/sql-copy.html)    共975行   **完成**    
翻译By:doudou586    校对预定By:媛媛    校对完成By:媛媛

108.   [*ref/create_aggregate.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_aggregate.sgml)    [**CREATE AGGREGATE**](http://postgres.cn/docs/9.3/sql-createaggregate.html)    共318行   **校对中**    
翻译By:doudou586    校对预定By:Sterlingwong    校对完成By:

109.   [*ref/create_cast.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_cast.sgml)    [**CREATE CAST**](http://postgres.cn/docs/9.3/sql-createcast.html)    共430行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

110.   [*ref/create_collation.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_collation.sgml)    [**CREATE COLLATION**](http://postgres.cn/docs/9.3/sql-createcollation.html)    共177行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

111.   [*ref/create_conversion.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_conversion.sgml)    [**CREATE CONVERSION**](http://postgres.cn/docs/9.3/sql-createconversion.html)    共170行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

112.   [*ref/create_database.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_database.sgml)    [**CREATE DATABASE**](http://postgres.cn/docs/9.3/sql-createdatabase.html)    共289行   **完成**    
翻译By:doudou586    校对预定By:阿弟    校对完成By:阿弟

113.   [*ref/create_domain.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_domain.sgml)    [**CREATE DOMAIN**](http://postgres.cn/docs/9.3/sql-createdomain.html)    共230行   **待校对**    
翻译By:doudou586    校对预定By:@待认领    校对完成By:

114.   [*ref/create_extension.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_extension.sgml)    [**CREATE EXTENSION**](http://postgres.cn/docs/9.3/sql-createextension.html)    共210行   **待校对**    
翻译By:held    校对预定By:@待认领    校对完成By:

115.   [*ref/create_event_trigger.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_event_trigger.sgml)    [**CREATE EVENT TRIGGER**](http://postgres.cn/docs/9.3/sql-createeventtrigger.html)    共162行   **待校对**    
翻译By:held    校对预定By:@待认领    校对完成By:

116.   [*ref/create_foreign_data_wrapper.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_foreign_data_wrapper.sgml)    [**CREATE FOREIGN DATA WRAPPER**](http://postgres.cn/docs/9.3/sql-createforeigndatawrapper.html)    共183行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

117.   [*ref/create_foreign_table.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_foreign_table.sgml)    [**CREATE FOREIGN TABLE**](http://postgres.cn/docs/9.3/sql-createforeigntable.html)    共237行   **待校对**    
翻译By:山东王瑜    校对预定By:@待认领    校对完成By:

118.   [*ref/create_function.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_function.sgml)    [**CREATE FUNCTION**](http://postgres.cn/docs/9.3/sql-createfunction.html)    共782行   **待校对**    
翻译By:swida    校对预定By:@待认领    校对完成By:

119.   [*ref/create_group.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_group.sgml)    [**CREATE GROUP**](http://postgres.cn/docs/9.3/sql-creategroup.html)    共70行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

120.   [*ref/create_index.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_index.sgml)    [**CREATE INDEX**](http://postgres.cn/docs/9.3/sql-createindex.html)    共650行   **待校对**    
翻译By:held    校对预定By:@待认领    校对完成By:

121.   [*ref/create_language.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_language.sgml)    [**CREATE LANGUAGE**](http://postgres.cn/docs/9.3/sql-createlanguage.html)    共332行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

122.   [*ref/create_materialized_view.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_materialized_view.sgml)    [**CREATE MATERIALIZED VIEW**](http://postgres.cn/docs/9.3/sql-creatematerializedview.html)    共151行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

123.   [*ref/create_operator.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_operator.sgml)    [**CREATE OPERATOR**](http://postgres.cn/docs/9.3/sql-createoperator.html)    共296行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

124.   [*ref/create_opclass.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_opclass.sgml)    [**CREATE OPERATOR CLASS**](http://postgres.cn/docs/9.3/sql-createopclass.html)    共325行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

125.   [*ref/create_opfamily.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_opfamily.sgml)    [**CREATE OPERATOR FAMILY**](http://postgres.cn/docs/9.3/sql-createopfamily.html)    共118行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

126.   [*ref/create_role.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_role.sgml)    [**CREATE ROLE**](http://postgres.cn/docs/9.3/sql-createrole.html)    共484行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

127.   [*ref/create_rule.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_rule.sgml)    [**CREATE RULE**](http://postgres.cn/docs/9.3/sql-createrule.html)    共297行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

128.   [*ref/create_schema.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_schema.sgml)    [**CREATE SCHEMA**](http://postgres.cn/docs/9.3/sql-createschema.html)    共221行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

129.   [*ref/create_sequence.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_sequence.sgml)    [**CREATE SEQUENCE**](http://postgres.cn/docs/9.3/sql-createsequence.html)    共362行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

130.   [*ref/create_server.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_server.sgml)    [**CREATE SERVER**](http://postgres.cn/docs/9.3/sql-createserver.html)    共155行   **待校对**    
翻译By:forone    校对预定By:@待认领    校对完成By:

131.   [*ref/create_table.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_table.sgml)    [**CREATE TABLE**](http://postgres.cn/docs/9.3/sql-createtable.html)    共1463行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

132.   [*ref/create_table_as.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_table_as.sgml)    [**CREATE TABLE AS**](http://postgres.cn/docs/9.3/sql-createtableas.html)    共352行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

133.   [*ref/create_tablespace.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_tablespace.sgml)    [**CREATE TABLESPACE**](http://postgres.cn/docs/9.3/sql-createtablespace.html)    共145行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

134.   [*ref/create_tsconfig.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_tsconfig.sgml)    [**CREATE TEXT SEARCH CONFIGURATION**](http://postgres.cn/docs/9.3/sql-createtsconfig.html)    共126行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

135.   [*ref/create_tsdictionary.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_tsdictionary.sgml)    [**CREATE TEXT SEARCH DICTIONARY**](http://postgres.cn/docs/9.3/sql-createtsdictionary.html)    共141行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

136.   [*ref/create_tsparser.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_tsparser.sgml)    [**CREATE TEXT SEARCH PARSER**](http://postgres.cn/docs/9.3/sql-createtsparser.html)    共153行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

137.   [*ref/create_tstemplate.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_tstemplate.sgml)    [**CREATE TEXT SEARCH TEMPLATE**](http://postgres.cn/docs/9.3/sql-createtstemplate.html)    共126行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

138.   [*ref/create_trigger.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_trigger.sgml)    [**CREATE TRIGGER**](http://postgres.cn/docs/9.3/sql-createtrigger.html)    共575行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

139.   [*ref/create_type.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_type.sgml)    [**CREATE TYPE**](http://postgres.cn/docs/9.3/sql-createtype.html)    共948行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

140.   [*ref/create_user.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_user.sgml)    [**CREATE USER**](http://postgres.cn/docs/9.3/sql-createuser.html)    共78行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

141.   [*ref/create_user_mapping.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_user_mapping.sgml)    [**CREATE USER MAPPING**](http://postgres.cn/docs/9.3/sql-createusermapping.html)    共120行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

142.   [*ref/create_view.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/create_view.sgml)    [**CREATE VIEW**](http://postgres.cn/docs/9.3/sql-createview.html)    共386行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

143.   [*ref/deallocate.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/deallocate.sgml)    [**DEALLOCATE**](http://postgres.cn/docs/9.3/sql-deallocate.html)    共98行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

144.   [*ref/declare.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/declare.sgml)    [**DECLARE**](http://postgres.cn/docs/9.3/sql-declare.html)    共349行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

145.   [*ref/delete.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/delete.sgml)    [**DELETE**](http://postgres.cn/docs/9.3/sql-delete.html)    共282行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

146.   [*ref/discard.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/discard.sgml)    [**DISCARD**](http://postgres.cn/docs/9.3/sql-discard.html)    共108行   **待校对**    
翻译By:山东王瑜    校对预定By:@待认领    校对完成By:

147.   [*ref/do.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/do.sgml)    [**DO**](http://postgres.cn/docs/9.3/sql-do.html)    共128行   **待校对**    
翻译By:山东王瑜    校对预定By:@待认领    校对完成By:

148.   [*ref/drop_aggregate.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_aggregate.sgml)    [**DROP AGGREGATE**](http://postgres.cn/docs/9.3/sql-dropaggregate.html)    共123行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

149.   [*ref/drop_cast.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_cast.sgml)    [**DROP CAST**](http://postgres.cn/docs/9.3/sql-dropcast.html)    共114行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

150.   [*ref/drop_collation.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_collation.sgml)    [**DROP COLLATION**](http://postgres.cn/docs/9.3/sql-dropcollation.html)    共109行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

151.   [*ref/drop_conversion.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_conversion.sgml)    [**DROP CONVERSION**](http://postgres.cn/docs/9.3/sql-dropconversion.html)    共104行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

152.   [*ref/drop_database.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_database.sgml)    [**DROP DATABASE**](http://postgres.cn/docs/9.3/sql-dropdatabase.html)    共101行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

153.   [*ref/drop_domain.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_domain.sgml)    [**DROP DOMAIN**](http://postgres.cn/docs/9.3/sql-dropdomain.html)    共112行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

154.   [*ref/drop_extension.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_extension.sgml)    [**DROP EXTENSION**](http://postgres.cn/docs/9.3/sql-dropextension.html)    共121行   **完成**    
翻译By:山东王瑜    校对预定By:阿弟    校对完成By:阿弟

155.   [*ref/drop_event_trigger.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_event_trigger.sgml)    [**DROP EVENT TRIGGER**](http://postgres.cn/docs/9.3/sql-dropeventtrigger.html)    共113行   **待校对**    
翻译By:山东王瑜    校对预定By:@待认领    校对完成By:

156.   [*ref/drop_foreign_data_wrapper.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_foreign_data_wrapper.sgml)    [**DROP FOREIGN DATA WRAPPER**](http://postgres.cn/docs/9.3/sql-dropforeigndatawrapper.html)    共112行   **待校对**    
翻译By:山东王瑜    校对预定By:@待认领    校对完成By:

157.   [*ref/drop_foreign_table.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_foreign_table.sgml)    [**DROP FOREIGN TABLE**](http://postgres.cn/docs/9.3/sql-dropforeigntable.html)    共111行   **完成**    
翻译By:山东王瑜    校对预定By:阿弟    校对完成By:阿弟

158.   [*ref/drop_function.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_function.sgml)    [**DROP FUNCTION**](http://postgres.cn/docs/9.3/sql-dropfunction.html)    共157行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

159.   [*ref/drop_group.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_group.sgml)    [**DROP GROUP**](http://postgres.cn/docs/9.3/sql-dropgroup.html)    共53行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

160.   [*ref/drop_index.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_index.sgml)    [**DROP INDEX**](http://postgres.cn/docs/9.3/sql-dropindex.html)    共133行   **完成**    
翻译By:forone    校对预定By:阿弟    校对完成By:阿弟

161.   [*ref/drop_language.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_language.sgml)    [**DROP LANGUAGE**](http://postgres.cn/docs/9.3/sql-droplanguage.html)    共125行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

162.   [*ref/drop_materialized_view.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_materialized_view.sgml)    [**DROP MATERIALIZED VIEW**](http://postgres.cn/docs/9.3/sql-dropmaterializedview.html)    共114行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

163.   [*ref/drop_operator.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_operator.sgml)    [**DROP OPERATOR**](http://postgres.cn/docs/9.3/sql-dropoperator.html)    共146行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

164.   [*ref/drop_opclass.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_opclass.sgml)    [**DROP OPERATOR CLASS**](http://postgres.cn/docs/9.3/sql-dropopclass.html)    共147行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

165.   [*ref/drop_opfamily.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_opfamily.sgml)    [**DROP OPERATOR FAMILY**](http://postgres.cn/docs/9.3/sql-dropopfamily.html)    共136行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

166.   [*ref/drop_owned.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_owned.sgml)    [**DROP OWNED**](http://postgres.cn/docs/9.3/sql-drop-owned.html)    共119行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

167.   [*ref/drop_role.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_role.sgml)    [**DROP ROLE**](http://postgres.cn/docs/9.3/sql-droprole.html)    共122行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

168.   [*ref/drop_rule.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_rule.sgml)    [**DROP RULE**](http://postgres.cn/docs/9.3/sql-droprule.html)    共121行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

169.   [*ref/drop_schema.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_schema.sgml)    [**DROP SCHEMA**](http://postgres.cn/docs/9.3/sql-dropschema.html)    共120行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

170.   [*ref/drop_sequence.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_sequence.sgml)    [**DROP SEQUENCE**](http://postgres.cn/docs/9.3/sql-dropsequence.html)    共113行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

171.   [*ref/drop_server.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_server.sgml)    [**DROP SERVER**](http://postgres.cn/docs/9.3/sql-dropserver.html)    共112行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

172.   [*ref/drop_table.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_table.sgml)    [**DROP TABLE**](http://postgres.cn/docs/9.3/sql-droptable.html)    共127行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

173.   [*ref/drop_tablespace.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_tablespace.sgml)    [**DROP TABLESPACE**](http://postgres.cn/docs/9.3/sql-droptablespace.html)    共110行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

174.   [*ref/drop_tsconfig.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_tsconfig.sgml)    [**DROP TEXT SEARCH CONFIGURATION**](http://postgres.cn/docs/9.3/sql-droptsconfig.html)    共119行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

175.   [*ref/drop_tsdictionary.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_tsdictionary.sgml)    [**DROP TEXT SEARCH DICTIONARY**](http://postgres.cn/docs/9.3/sql-droptsdictionary.html)    共118行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

176.   [*ref/drop_tsparser.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_tsparser.sgml)    [**DROP TEXT SEARCH PARSER**](http://postgres.cn/docs/9.3/sql-droptsparser.html)    共116行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

177.   [*ref/drop_tstemplate.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_tstemplate.sgml)    [**DROP TEXT SEARCH TEMPLATE**](http://postgres.cn/docs/9.3/sql-droptstemplate.html)    共117行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

178.   [*ref/drop_trigger.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_trigger.sgml)    [**DROP TRIGGER**](http://postgres.cn/docs/9.3/sql-droptrigger.html)    共125行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

179.   [*ref/drop_type.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_type.sgml)    [**DROP TYPE**](http://postgres.cn/docs/9.3/sql-droptype.html)    共114行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

180.   [*ref/drop_user.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_user.sgml)    [**DROP USER**](http://postgres.cn/docs/9.3/sql-dropuser.html)    共55行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

181.   [*ref/drop_user_mapping.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_user_mapping.sgml)    [**DROP USER MAPPING**](http://postgres.cn/docs/9.3/sql-dropusermapping.html)    共110行   **待校对**    
翻译By:forone    校对预定By:@待认领    校对完成By:

182.   [*ref/drop_view.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/drop_view.sgml)    [**DROP VIEW**](http://postgres.cn/docs/9.3/sql-dropview.html)    共112行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

183.   [*ref/end.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/end.sgml)    [**END**](http://postgres.cn/docs/9.3/sql-end.html)    共100行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

184.   [*ref/execute.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/execute.sgml)    [**EXECUTE**](http://postgres.cn/docs/9.3/sql-execute.html)    共122行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

185.   [*ref/explain.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/explain.sgml)    [**EXPLAIN**](http://postgres.cn/docs/9.3/sql-explain.html)    共436行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

186.   [*ref/fetch.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/fetch.sgml)    [**FETCH**](http://postgres.cn/docs/9.3/sql-fetch.html)    共418行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

187.   [*ref/grant.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/grant.sgml)    [**GRANT**](http://postgres.cn/docs/9.3/sql-grant.html)    共672行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

188.   [*ref/insert.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/insert.sgml)    [**INSERT**](http://postgres.cn/docs/9.3/sql-insert.html)    共337行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

189.   [*ref/listen.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/listen.sgml)    [**LISTEN**](http://postgres.cn/docs/9.3/sql-listen.html)    共136行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

190.   [*ref/load.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/load.sgml)    [**LOAD**](http://postgres.cn/docs/9.3/sql-load.html)    共79行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

191.   [*ref/lock.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/lock.sgml)    [**LOCK**](http://postgres.cn/docs/9.3/sql-lock.html)    共248行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

192.   [*ref/move.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/move.sgml)    [**MOVE**](http://postgres.cn/docs/9.3/sql-move.html)    共124行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

193.   [*ref/notify.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/notify.sgml)    [**NOTIFY**](http://postgres.cn/docs/9.3/sql-notify.html)    共228行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

194.   [*ref/prepare.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/prepare.sgml)    [**PREPARE**](http://postgres.cn/docs/9.3/sql-prepare.html)    共229行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

195.   [*ref/prepare_transaction.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/prepare_transaction.sgml)    [**PREPARE TRANSACTION**](http://postgres.cn/docs/9.3/sql-prepare-transaction.html)    共180行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

196.   [*ref/reassign_owned.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/reassign_owned.sgml)    [**REASSIGN OWNED**](http://postgres.cn/docs/9.3/sql-reassign-owned.html)    共117行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

197.   [*ref/refresh_materialized_view.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/refresh_materialized_view.sgml)    [**REFRESH MATERIALIZED VIEW**](http://postgres.cn/docs/9.3/sql-refreshmaterializedview.html)    共112行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

198.   [*ref/reindex.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/reindex.sgml)    [**REINDEX**](http://postgres.cn/docs/9.3/sql-reindex.html)    共275行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

199.   [*ref/release_savepoint.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/release_savepoint.sgml)    [**RELEASE SAVEPOINT**](http://postgres.cn/docs/9.3/sql-release-savepoint.html)    共130行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

200.   [*ref/reset.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/reset.sgml)    [**RESET**](http://postgres.cn/docs/9.3/sql-reset.html)    共113行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

    #### VI. Reference -> II. PostgreSQL Client Applications ####

201.   [*ref/revoke.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/revoke.sgml)    [**REVOKE**](http://postgres.cn/docs/9.3/sql-revoke.html)    共301行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

202.   [*ref/rollback.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/rollback.sgml)    [**ROLLBACK**](http://postgres.cn/docs/9.3/sql-rollback.html)    共96行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

203.   [*ref/rollback_prepared.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/rollback_prepared.sgml)    [**ROLLBACK PREPARED**](http://postgres.cn/docs/9.3/sql-rollback-prepared.html)    共107行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

204.   [*ref/rollback_to.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/rollback_to.sgml)    [**ROLLBACK TO SAVEPOINT**](http://postgres.cn/docs/9.3/sql-rollback-to.html)    共158行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

205.   [*ref/savepoint.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/savepoint.sgml)    [**SAVEPOINT**](http://postgres.cn/docs/9.3/sql-savepoint.html)    共137行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

206.   [*ref/security_label.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/security_label.sgml)    [**SECURITY LABEL**](http://postgres.cn/docs/9.3/sql-security-label.html)    共219行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

207.   [*ref/select.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/select.sgml)    [**SELECT**](http://postgres.cn/docs/9.3/sql-select.html)    共1853行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

208.   [*ref/select_into.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/select_into.sgml)    [**SELECT INTO**](http://postgres.cn/docs/9.3/sql-selectinto.html)    共154行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

209.   [*ref/set.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/set.sgml)    [**SET**](http://postgres.cn/docs/9.3/sql-set.html)    共322行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

210.   [*ref/set_constraints.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/set_constraints.sgml)    [**SET CONSTRAINTS**](http://postgres.cn/docs/9.3/sql-set-constraints.html)    共123行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

211.   [*ref/set_role.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/set_role.sgml)    [**SET ROLE**](http://postgres.cn/docs/9.3/sql-set-role.html)    共148行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

212.   [*ref/set_session_auth.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/set_session_auth.sgml)    [**SET SESSION AUTHORIZATION**](http://postgres.cn/docs/9.3/sql-set-session-authorization.html)    共126行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

213.   [*ref/set_transaction.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/set_transaction.sgml)    [**SET TRANSACTION**](http://postgres.cn/docs/9.3/sql-set-transaction.html)    共273行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

214.   [*ref/show.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/show.sgml)    [**SHOW**](http://postgres.cn/docs/9.3/sql-show.html)    共200行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

215.   [*ref/start_transaction.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/start_transaction.sgml)    [**START TRANSACTION**](http://postgres.cn/docs/9.3/sql-start-transaction.html)    共97行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

216.   [*ref/truncate.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/truncate.sgml)    [**TRUNCATE**](http://postgres.cn/docs/9.3/sql-truncate.html)    共228行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

217.   [*ref/unlisten.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/unlisten.sgml)    [**UNLISTEN**](http://postgres.cn/docs/9.3/sql-unlisten.html)    共133行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:阿弟    校对完成By:阿弟

218.   [*ref/update.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/update.sgml)    [**UPDATE**](http://postgres.cn/docs/9.3/sql-update.html)    共385行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

219.   [*ref/vacuum.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/vacuum.sgml)    [**VACUUM**](http://postgres.cn/docs/9.3/sql-vacuum.html)    共277行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

220.   [*ref/values.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/values.sgml)    [**VALUES**](http://postgres.cn/docs/9.3/sql-values.html)    共247行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:媛媛    校对完成By:媛媛

221.   [*ref/clusterdb.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/clusterdb.sgml)    [**clusterdb**](http://postgres.cn/docs/9.3/app-clusterdb.html)    共332行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

222.   [*ref/createdb.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/createdb.sgml)    [**createdb**](http://postgres.cn/docs/9.3/app-createdb.html)    共384行   **待校对**    
翻译By:dai    校对预定By:@待认领    校对完成By:

223.   [*ref/createlang.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/createlang.sgml)    [**createlang**](http://postgres.cn/docs/9.3/app-createlang.html)    共291行   **待校对**    
翻译By:dai    校对预定By:@待认领    校对完成By:

224.   [*ref/createuser.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/createuser.sgml)    [**createuser**](http://postgres.cn/docs/9.3/app-createuser.html)    共489行   **待校对**    
翻译By:dai    校对预定By:@待认领    校对完成By:

225.   [*ref/dropdb.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/dropdb.sgml)    [**dropdb**](http://postgres.cn/docs/9.3/app-dropdb.html)    共291行   **待校对**    
翻译By:dai    校对预定By:@待认领    校对完成By:

226.   [*ref/droplang.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/droplang.sgml)    [**droplang**](http://postgres.cn/docs/9.3/app-droplang.html)    共288行   **待校对**    
翻译By:dai    校对预定By:@待认领    校对完成By:

227.   [*ref/dropuser.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/dropuser.sgml)    [**dropuser**](http://postgres.cn/docs/9.3/app-dropuser.html)    共283行   **待校对**    
翻译By:dai    校对预定By:@待认领    校对完成By:

228.   [*ref/ecpg-ref.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/ecpg-ref.sgml)    [**ecpg**](http://postgres.cn/docs/9.3/app-ecpg.html)    共259行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

229.   [*ref/pg_basebackup.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/pg_basebackup.sgml)    [**pg_basebackup**](http://postgres.cn/docs/9.3/app-pgbasebackup.html)    共571行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

230.   [*ref/pg_config-ref.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/pg_config-ref.sgml)    [**pg_config**](http://postgres.cn/docs/9.3/app-pgconfig.html)    共344行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

231.   [*ref/pg_dump.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/pg_dump.sgml)    [**pg_dump**](http://postgres.cn/docs/9.3/app-pgdump.html)    共1242行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

232.   [*ref/pg_dumpall.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/pg_dumpall.sgml)    [**pg_dumpall**](http://postgres.cn/docs/9.3/app-pg-dumpall.html)    共623行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

233.   [*ref/pg_isready.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/pg_isready.sgml)    [**pg_isready**](http://postgres.cn/docs/9.3/app-pg-isready.html)    共213行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

234.   [*ref/pg_receivexlog.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/pg_receivexlog.sgml)    [**pg_receivexlog**](http://postgres.cn/docs/9.3/app-pgreceivexlog.html)    共312行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

235.   [*ref/pg_restore.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/pg_restore.sgml)    [**pg_restore**](http://postgres.cn/docs/9.3/app-pgrestore.html)    共878行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

236.   [*ref/psql-ref.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/psql-ref.sgml)    [**psql**](http://postgres.cn/docs/9.3/app-psql.html)    共3751行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

237.   [*ref/reindexdb.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/reindexdb.sgml)    [**reindexdb**](http://postgres.cn/docs/9.3/app-reindexdb.html)    共375行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

238.   [*ref/vacuumdb.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/vacuumdb.sgml)    [**vacuumdb**](http://postgres.cn/docs/9.3/app-vacuumdb.html)    共402行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

    #### VI. Reference -> III. PostgreSQL Server Applications ####

239.   [*ref/initdb.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/initdb.sgml)    [**initdb**](http://postgres.cn/docs/9.3/app-initdb.html)    共444行   **待校对**    
翻译By:dai    校对预定By:@待认领    校对完成By:

240.   [*ref/pg_controldata.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/pg_controldata.sgml)    [**pg_controldata**](http://postgres.cn/docs/9.3/app-pgcontroldata.html)    共67行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

241.   [*ref/pg_ctl-ref.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/pg_ctl-ref.sgml)    [**pg_ctl**](http://postgres.cn/docs/9.3/app-pg-ctl.html)    共627行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

242.   [*ref/pg_resetxlog.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/pg_resetxlog.sgml)    [**pg_resetxlog**](http://postgres.cn/docs/9.3/app-pgresetxlog.html)    共208行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

243.   [*ref/postgres-ref.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/postgres-ref.sgml)    [**postgres**](http://postgres.cn/docs/9.3/app-postgres.html)    共863行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

244.   [*ref/postmaster.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ref/postmaster.sgml)    [**postmaster**](http://postgres.cn/docs/9.3/app-postmaster.html)    共44行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

    ### VII. Internals ###

245.   [*arch-dev.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/arch-dev.sgml)    [**46.PostgreSQL内部概述**](http://postgres.cn/docs/9.3/overview.html)    共555行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@[ldming](https://github.com/ldming)    校对完成By:@[ldming](https://github.com/ldming)

246.   [*catalogs.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/catalogs.sgml)    [**47.系统表**](http://postgres.cn/docs/9.3/catalogs.html)    共9261行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

247.   [*protocol.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/protocol.sgml)    [**48.前/后端协议**](http://postgres.cn/docs/9.3/protocol.html)    共5001行   **完成**    
翻译By:@ChenHuajun    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

248.   [*sources.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/sources.sgml)    [**49.PostgreSQL 编码约定**](http://postgres.cn/docs/9.3/source.html)    共838行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

249.   [*nls.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/nls.sgml)    [**50.本地语言支持**](http://postgres.cn/docs/9.3/nls.html)    共539行   **完成**    
翻译By:@ChenHuajun    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

250.   [*plhandler.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/plhandler.sgml)    [**51.书写一个过程语言处理器**](http://postgres.cn/docs/9.3/plhandler.html)    共242行   **完成**    
翻译By:@ChenHuajun    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

251.   [*fdwhandler.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/fdwhandler.sgml)    [**52.写一个外数据包**](http://postgres.cn/docs/9.3/fdwhandler.html)    共955行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

252.   [*geqo.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/geqo.sgml)    [**53.基因查询优化器**](http://postgres.cn/docs/9.3/geqo.html)    共360行   **完成**    
翻译By:@ChenHuajun    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

253.   [*indexam.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/indexam.sgml)    [**54.索引访问方法接口定义**](http://postgres.cn/docs/9.3/indexam.html)    共1141行   **完成**    
翻译By:@ChenHuajun    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

254.   [*gist.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/gist.sgml)    [**55.1.介绍**](http://postgres.cn/docs/9.3/gist-intro.html)    共762行   **完成**    
翻译By:@ChenHuajun    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

255.   [*spgist.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/spgist.sgml)    [**56.SP-GiST索引**](http://postgres.cn/docs/9.3/spgist.html)    共751行   **完成**    
翻译By:@ChenHuajun    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

256.   [*gin.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/gin.sgml)    [**57.GIN索引**](http://postgres.cn/docs/9.3/gin.html)    共527行   **完成**    
翻译By:@ChenHuajun    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

257.   [*storage.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/storage.sgml)    [**58.数据库物理存储**](http://postgres.cn/docs/9.3/storage.html)    共886行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ldming    校对完成By:@ldming

258.   [*bki.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/bki.sgml)    [**59.BKI后端接口**](http://postgres.cn/docs/9.3/bki.html)    共357行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ldming    校对完成By:@ldming

259.   [*planstats.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/planstats.sgml)    [**60.规划器如何使用统计信息**](http://postgres.cn/docs/9.3/planner-stats-details.html)    共451行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ldming    校对完成By:@ldming

    ### VIII. Appendixes ###

260.   [*errcodes.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/errcodes.sgml)    [**A.PostgreSQL 错误代码**](http://postgres.cn/docs/9.3/errcodes-appendix.html)    共89行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

261.   [*datetime.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/datetime.sgml)    [**B.日期/时间支持**](http://postgres.cn/docs/9.3/datetime-appendix.html)    共594行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

262.   [*keywords.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/keywords.sgml)    [**C.SQL关键字**](http://postgres.cn/docs/9.3/sql-keywords-appendix.html)    共5327行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

263.   [*features.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/features.sgml)    [**D.SQL兼容性**](http://postgres.cn/docs/9.3/features.html)    共158行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

264.   [*release.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release.sgml)    [**E.版本说明**](http://postgres.cn/docs/9.3/release.html)    共91行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

265.   [*release-9.3.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release-9.3.sgml)    [**E.1.版本 9.3.1**](http://postgres.cn/docs/9.3/release-9-3-1.html)    共2268行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

266.   [*release-9.2.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release-9.2.sgml)    [**E.3.版本9.2.5**](http://postgres.cn/docs/9.3/release-9-2-5.html)    共5128行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

267.   [*release-9.1.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release-9.1.sgml)    [**E.9.发布9.1.10**](http://postgres.cn/docs/9.3/release-9-1-10.html)    共6906行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

268.   [*release-9.0.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release-9.0.sgml)    [**E.20.版本 9.0.14**](http://postgres.cn/docs/9.3/release-9-0-14.html)    共8012行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

269.   [*release-8.4.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release-8.4.sgml)    [**E.35.发布8.4.18**](http://postgres.cn/docs/9.3/release-8-4-18.html)    共8978行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

270.   [*release-8.3.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release-8.3.sgml)    [**E.54.发布8.3.23**](http://postgres.cn/docs/9.3/release-8-3-23.html)    共8549行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

271.   [*release-8.2.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release-8.2.sgml)    [**E.78.版本 8.2.23**](http://postgres.cn/docs/9.3/release-8-2-23.html)    共7077行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

272.   [*release-8.1.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release-8.1.sgml)    [**E.102.版本 8.1.23**](http://postgres.cn/docs/9.3/release-8-1-23.html)    共5444行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

273.   [*release-8.0.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release-8.0.sgml)    [**E.126.版本 8.0.26**](http://postgres.cn/docs/9.3/release-8-0-26.html)    共5421行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

274.   [*release-7.4.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release-7.4.sgml)    [**E.153.版本 7.4.30**](http://postgres.cn/docs/9.3/release-7-4-30.html)    共4622行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

275.   [*release-old.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/release-old.sgml)    [**E.184.版本 7.3.21**](http://postgres.cn/docs/9.3/release-7-3-21.html)    共6657行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

276.   [*contrib.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/contrib.sgml)    [**F.额外提供的模块**](http://postgres.cn/docs/9.3/contrib.html)    共212行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

277.   [*adminpack.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/adminpack.sgml)    [**F.1.adminpack**](http://postgres.cn/docs/9.3/adminpack.html)    共40行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

278.   [*auth-delay.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/auth-delay.sgml)    [**F.2.auth_delay**](http://postgres.cn/docs/9.3/auth-delay.html)    共65行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

279.   [*auto-explain.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/auto-explain.sgml)    [**F.3.auto_explain**](http://postgres.cn/docs/9.3/auto-explain.html)    共233行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

280.   [*btree-gin.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/btree-gin.sgml)    [**F.4.btree_gin**](http://postgres.cn/docs/9.3/btree-gin.html)    共58行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

281.   [*btree-gist.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/btree-gist.sgml)    [**F.5.btree_gist**](http://postgres.cn/docs/9.3/btree-gist.html)    共110行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

282.   [*chkpass.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/chkpass.sgml)    [**F.6.chkpass**](http://postgres.cn/docs/9.3/chkpass.html)    共95行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

283.   [*citext.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/citext.sgml)    [**F.7.citext**](http://postgres.cn/docs/9.3/citext.html)    共255行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

284.   [*cube.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/cube.sgml)    [**F.8.cube**](http://postgres.cn/docs/9.3/cube.html)    共420行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

285.   [*dblink.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/dblink.sgml)    [**F.9.dblink**](http://postgres.cn/docs/9.3/dblink.html)    共2109行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

286.   [*dict-int.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/dict-int.sgml)    [**F.10.dict_int**](http://postgres.cn/docs/9.3/dict-int.html)    共85行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

287.   [*dict-xsyn.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/dict-xsyn.sgml)    [**F.11.dict_xsyn**](http://postgres.cn/docs/9.3/dict-xsyn.html)    共149行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

288.   [*dummy-seclabel.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/dummy-seclabel.sgml)    [**F.12.dummy_seclabel**](http://postgres.cn/docs/9.3/dummy-seclabel.html)    共74行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

289.   [*earthdistance.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/earthdistance.sgml)    [**F.13.earthdistance**](http://postgres.cn/docs/9.3/earthdistance.html)    共193行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

290.   [*file-fdw.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/file-fdw.sgml)    [**F.14.file_fdw**](http://postgres.cn/docs/9.3/file-fdw.html)    共234行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

291.   [*fuzzystrmatch.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/fuzzystrmatch.sgml)    [**F.15.fuzzystrmatch**](http://postgres.cn/docs/9.3/fuzzystrmatch.html)    共233行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

292.   [*hstore.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/hstore.sgml)    [**F.16.hstore**](http://postgres.cn/docs/9.3/hstore.html)    共616行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

293.   [*intagg.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/intagg.sgml)    [**F.17.intagg**](http://postgres.cn/docs/9.3/intagg.html)    共131行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

294.   [*intarray.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/intarray.sgml)    [**F.18.intarray**](http://postgres.cn/docs/9.3/intarray.html)    共341行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

295.   [*isn.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/isn.sgml)    [**F.19.isn**](http://postgres.cn/docs/9.3/isn.html)    共389行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

296.   [*lo.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/lo.sgml)    [**F.20.lo**](http://postgres.cn/docs/9.3/lo.html)    共129行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

297.   [*ltree.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/ltree.sgml)    [**F.21.ltree**](http://postgres.cn/docs/9.3/ltree.html)    共679行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

298.   [*pageinspect.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pageinspect.sgml)    [**F.22.pageinspect**](http://postgres.cn/docs/9.3/pageinspect.html)    共223行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

299.   [*passwordcheck.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/passwordcheck.sgml)    [**F.23.passwordcheck**](http://postgres.cn/docs/9.3/passwordcheck.html)    共62行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

300.   [*pgbuffercache.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgbuffercache.sgml)    [**F.24.pg_buffercache**](http://postgres.cn/docs/9.3/pgbuffercache.html)    共184行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

301.   [*pgcrypto.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgcrypto.sgml)    [**F.25.pgcrypto**](http://postgres.cn/docs/9.3/pgcrypto.html)    共1365行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

302.   [*pgfreespacemap.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgfreespacemap.sgml)    [**F.26.pg_freespacemap**](http://postgres.cn/docs/9.3/pgfreespacemap.html)    共126行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

303.   [*pgrowlocks.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgrowlocks.sgml)    [**F.27.pgrowlocks**](http://postgres.cn/docs/9.3/pgrowlocks.html)    共144行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

304.   [*pgstatstatements.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgstatstatements.sgml)    [**F.28.pg_stat_statements**](http://postgres.cn/docs/9.3/pgstatstatements.html)    共412行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

305.   [*pgstattuple.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgstattuple.sgml)    [**F.29.pgstattuple**](http://postgres.cn/docs/9.3/pgstattuple.html)    共340行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

306.   [*pgtrgm.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgtrgm.sgml)    [**F.30.pg_trgm**](http://postgres.cn/docs/9.3/pgtrgm.html)    共326行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

307.   [*postgres-fdw.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/postgres-fdw.sgml)    [**F.31.postgres_fdw**](http://postgres.cn/docs/9.3/postgres-fdw.html)    共385行   **待校对**    
翻译By:as6575810    校对预定By:@待认领    校对完成By:

308.   [*seg.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/seg.sgml)    [**F.32.seg**](http://postgres.cn/docs/9.3/seg.html)    共397行   **待校对**    
翻译By:as6575810    校对预定By:@待认领    校对完成By:

309.   [*sepgsql.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/sepgsql.sgml)    [**F.33.sepgsql**](http://postgres.cn/docs/9.3/sepgsql.html)    共789行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

310.   [*contrib-spi.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/contrib-spi.sgml)    [**F.34.spi**](http://postgres.cn/docs/9.3/contrib-spi.html)    共230行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

311.   [*sslinfo.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/sslinfo.sgml)    [**F.35.sslinfo**](http://postgres.cn/docs/9.3/sslinfo.html)    共238行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

312.   [*tablefunc.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/tablefunc.sgml)    [**F.36.tablefunc**](http://postgres.cn/docs/9.3/tablefunc.html)    共835行   **待校对**    
翻译By:held    校对预定By:@待认领    校对完成By:

313.   [*tcn.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/tcn.sgml)    [**F.37.tcn**](http://postgres.cn/docs/9.3/tcn.html)    共71行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@lyhabc    校对完成By:@lyhabc

314.   [*test-parser.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/test-parser.sgml)    [**F.38.test_parser**](http://postgres.cn/docs/9.3/test-parser.html)    共90行   **完成**    
翻译By:中移-zhanggang    校对预定By:@lyhabc    校对完成By:@lyhabc

315.   [*tsearch2.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/tsearch2.sgml)    [**F.39.tsearch2**](http://postgres.cn/docs/9.3/tsearch2.html)    共203行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

316.   [*unaccent.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/unaccent.sgml)    [**F.40.unaccent**](http://postgres.cn/docs/9.3/unaccent.html)    共157行   **待校对**    
翻译By:soueer    校对预定By:@待认领    校对完成By:

317.   [*uuid-ossp.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/uuid-ossp.sgml)    [**F.41.uuid-ossp**](http://postgres.cn/docs/9.3/uuid-ossp.html)    共175行   **待校对**    
翻译By:swida    校对预定By:@待认领    校对完成By:

318.   [*xml2.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/xml2.sgml)    [**F.42.xml2**](http://postgres.cn/docs/9.3/xml2.html)    共467行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

319.   [*oid2name.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/oid2name.sgml)    [**oid2name**](http://postgres.cn/docs/9.3/oid2name.html)    共332行   **完成**    
翻译By:zhangjun    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

320.   [*pgbench.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgbench.sgml)    [**pgbench**](http://postgres.cn/docs/9.3/pgbench.html)    共954行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

321.   [*vacuumlo.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/vacuumlo.sgml)    [**vacuumlo**](http://postgres.cn/docs/9.3/vacuumlo.html)    共193行   **待校对**    
翻译By:aven    校对预定By:@待认领    校对完成By:

322.   [*pgarchivecleanup.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgarchivecleanup.sgml)    [**pg_archivecleanup**](http://postgres.cn/docs/9.3/pgarchivecleanup.html)    共211行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

323.   [*pgstandby.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgstandby.sgml)    [**pg_standby**](http://postgres.cn/docs/9.3/pgstandby.html)    共394行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

324.   [*pgtestfsync.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgtestfsync.sgml)    [**pg_test_fsync**](http://postgres.cn/docs/9.3/pgtestfsync.html)    共121行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

325.   [*pgtesttiming.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgtesttiming.sgml)    [**pg_test_timing**](http://postgres.cn/docs/9.3/pgtesttiming.html)    共308行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

326.   [*pgupgrade.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pgupgrade.sgml)    [**pg_upgrade**](http://postgres.cn/docs/9.3/pgupgrade.html)    共663行   **校对中**    
翻译By:doom.zhou    校对预定By:@xifanlou    校对完成By:@xifanlou    

327.   [*pg_xlogdump.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/pg_xlogdump.sgml)    [**pg_xlogdump**](http://postgres.cn/docs/9.3/pgxlogdump.html)    共205行   **完成**    
翻译By:doom.zhou    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun

328.   [*external-projects.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/external-projects.sgml)    [**H.外部项目**](http://postgres.cn/docs/9.3/external-projects.html)    共242行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

329.   [*sourcerepo.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/sourcerepo.sgml)    [**I.源代码库**](http://postgres.cn/docs/9.3/sourcerepo.html)    共97行   **完成**    
翻译By:doom.zhou    校对预定By:@lyhabc    校对完成By:@lyhabc

330.   [*docguide.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/docguide.sgml)    [**J.文档**](http://postgres.cn/docs/9.3/docguide.html)    共1299行   **待校对**    
翻译By:瀚高-韩悦悦    校对预定By:@待认领    校对完成By:

331.   [*acronyms.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/acronyms.sgml)    [**K.首字母缩略词**](http://postgres.cn/docs/9.3/acronyms.html)    共757行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@韩悦悦    校对完成By:韩悦悦

332.   [*biblio.sgml*](https://github.com/postgres-cn/pgdoc-cn/edit/master/postgresql/doc/src/sgml/biblio.sgml)    [**参考书目**](http://postgres.cn/docs/9.3/biblio.html)    共541行   **完成**    
翻译By:瀚高-韩悦悦    校对预定By:@ChenHuajun    校对完成By:@ChenHuajun