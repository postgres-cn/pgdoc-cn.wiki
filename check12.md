# PostgreSQL 12.2 手册校对

## 背景

从PostgreSQL 9.3开始的每个大版本的PostgreSQL手册我们都已完成了中文翻译，但是限于人力有限，没有对手册做过完整的校对。中文手册中不免有一些瑕疵。比如：错别字，漏翻，语句有歧义，术语不统一等等。

因此，基于刚刚完成的PostgreSQL 12.2中文手册，我们准备开展一次中文手册的全文校对工作。因为工作量巨大，现公开募集志愿者，欢迎广大PostgreSQL用户和爱好者与！

## 谁可以参与

没有特别的硬性要求，只要能腾出一点时间为社区做贡献，都可以参与。

## 做什么工作

我们的工作分两类

- 手册检查
  - 通读或者精度中文手册，将手册中有问题的地方以issues的形式报告到中文手册的github仓库。
- 手册修正
  - 修正中文手册中问题，以PR的形式提交Patch到中文手册的github仓库。

上面2项工作，您可以一起做，即自己发现的问题自己修正。也可以只做其中一项。初次参加翻译工作的同学，建议先从手册检查工作开始。

## 如何参与

1. 首先你需要有一个github账号

2. 加入我们翻译管理微信群

   还不在翻译群里的人可以联系陈华军(微信号chenhj_07)加入。（这一项不是必须要求，但建议和大家保持联系）

3. 认领检查任务

   编辑本wiki页面，从下面的`[任务一览]`中认领任务，即将`检查者`改成自己，将任务`状态`改成`检查中`。每个任务对应一个html页面。

​	示例:
```
12 | ... | 17 | 4615 | start.sgml | 检查中 | ChenHuajun |  |  | 
```
4. 阅读手册

   点击`[任务一览]`中手册页面的链接，阅读手册。对有疑问的地方可以对照英文手册。

5. 报告issue

   如果发现中文手册中存在翻译问题，点击中文在线手册右上角的 [问题报告](https://github.com/postgres-cn/pgdoc-cn/issues/new)，报告issue。issue的标题要能反应问题位置，建议统一采用以下模板作为标题(全局的问题可例外)

```
[校对] [1.2. 架构基础] XXXXXX
```

​	一个html页面检查完成后，如果没有发现问题，将其`状态`改成`完成`；如果发现问题，将其`状态`改成`检查完成`(如果你准备自己修正这些问题，可以直接把状态改成`修正中`)并记录该任务对应的issue编号。

​	示例:

```
12 | ... | 17 | 4615 | start.sgml | 检查完成 | ChenHuajun | #xxx |  | 
```

6. 认领修正任务

   将状态为`检查完成`的任务改成`修正中`，修正者改成自己。
​	示例:

```
12 | ... | 17 | 4615 | start.sgml | 修正中 | ChenHuajun | #xxx | ChenHuajun | 
```

   **注意：为减少修改sgml的冲突风险，希望修正者一次将自同一个sgml的所有html任务全部认领。**

7. 修正问题

   修正手册问题并提交PR到github仓库。一个html页面修正完成后，将任务状态改成`完成`。个别的问题修正，可以通过点击手册页面右上角的`纠错本页面`直接在github网站上修改。比较多的修改建议clone github仓库到本地修改后再提交。

​	示例:

```
12 | ... | 17 | 4615 | start.sgml | 完成 | ChenHuajun | #xxx | ChenHuajun | #yyy
```

## `Part`维护者

每个`Part`指定一名维护者，主要的任务是处理该Part中无人认领的修正任务，维护者认领检查任务时也优先认领自己Part内的任务。

Part | 维护者
--- | ---
部分 I. 教程 | 
部分 II. SQL 语言 |
部分 III. 服务器管理 |
部分 IV. 客户端接口 |
部分 V. 服务器编程 |
部分 VI. 参考 |
部分 VII. 内部 |
部分 VIII. 附录 |


## 注意事项

1. 修改sgml时需要保留sgml的tag
2. 对于新发现的术语不一致问题，先记录到 [术语表](https://github.com/postgres-cn/pgdoc-cn/wiki/Glossary) ，意见一致后，统一修改。
3. `release12.sgml`可以不用校对

## 任务一览

认领任务和更新状体时，编辑这个wiki，修改下面的表格。

状态 = (待认领 | 检查中 | 检查完成 | 修正中 | 完成)

编号 | 章节  | 英文 | 行数 | 大小(Byte) | 源文件 | 状态 | 检查者 | issue | 修正者 | pr
----- | ---- | ---- | ---- | ------ | ------- | ------- | ------- | ------- | ------- | -------
1 | [PostgreSQL 12.2 手册](http://www.postgres.cn/docs/12/index.html) | [en](https://www.postgresql.org/docs/12/index.html) | 11 | 13427 | postgres.sgml | 完成 | ChenHuajun |  |  | 
2 | [版权声明](http://www.postgres.cn/docs/12/legalnotice.html) | [en](https://www.postgresql.org/docs/12/legalnotice.html) | 39 | 3069 | legal.sgml | 完成 | ChenHuajun |  |  | 
3 | [前言](http://www.postgres.cn/docs/12/preface.html) | [en](https://www.postgresql.org/docs/12/preface.html) | 22 | 5861 | intro.sgml | 完成 | ChenHuajun |  | ChenHuajun | #304
4 | [1. 何为PostgreSQL？](http://www.postgres.cn/docs/12/intro-whatis.html) | [en](https://www.postgresql.org/docs/12/intro-whatis.html) | 14 | 3856 | intro.sgml | 完成 | ChenHuajun |  | ChenHuajun | #303
5 | [2. PostgreSQL简史](http://www.postgres.cn/docs/12/history.html) | [en](https://www.postgresql.org/docs/12/history.html) | 40 | 11153 | history.sgml | 完成 | ChenHuajun |  |  | 
6 | [3. 约定](http://www.postgres.cn/docs/12/notation.html) | [en](https://www.postgresql.org/docs/12/notation.html) | 8 | 3276 | notation.sgml | 完成 | ChenHuajun |  |  | 
7 | [4. 进一步的信息](http://www.postgres.cn/docs/12/resources.html) | [en](https://www.postgresql.org/docs/12/resources.html) | 14 | 3979 | info.sgml | 完成 | ChenHuajun |  |  | 
8 | [5. 缺陷报告指南](http://www.postgres.cn/docs/12/bug-reporting.html) | [en](https://www.postgresql.org/docs/12/bug-reporting.html) | 83 | 17882 | problems.sgml | 完成 | ChenHuajun |  |  | 
9 | [部分 I. 教程](http://www.postgres.cn/docs/12/tutorial.html) | [en](https://www.postgresql.org/docs/12/tutorial.html) | 6 | 5394 | postgres.sgml | 待认领 |  |  |  | 
10 | [第 1 章 从头开始](http://www.postgres.cn/docs/12/tutorial-start.html) | [en](https://www.postgresql.org/docs/12/tutorial-start.html) | 2 | 2591 | start.sgml | 待认领 |  |  |  | 
11 | [1.1. 安装](http://www.postgres.cn/docs/12/tutorial-install.html) | [en](https://www.postgresql.org/docs/12/tutorial-install.html) | 10 | 4204 | start.sgml | 待认领 |  |  |  | 
12 | [1.2. 架构基础](http://www.postgres.cn/docs/12/tutorial-arch.html) | [en](https://www.postgresql.org/docs/12/tutorial-arch.html) | 17 | 4615 | start.sgml | 待认领 |  |  |  | 
13 | [1.3. 创建一个数据库](http://www.postgres.cn/docs/12/tutorial-createdb.html) | [en](https://www.postgresql.org/docs/12/tutorial-createdb.html) | 60 | 8734 | start.sgml | 待认领 |  |  |  | 
14 | [1.4. 访问数据库](http://www.postgres.cn/docs/12/tutorial-accessdb.html) | [en](https://www.postgresql.org/docs/12/tutorial-accessdb.html) | 70 | 7248 | start.sgml | 待认领 |  |  |  | 
15 | [第 2 章 SQL语言](http://www.postgres.cn/docs/12/tutorial-sql.html) | [en](https://www.postgresql.org/docs/12/tutorial-sql.html) | 2 | 3158 | query.sgml | 待认领 |  |  |  | 
16 | [2.1. 引言](http://www.postgres.cn/docs/12/tutorial-sql-intro.html) | [en](https://www.postgresql.org/docs/12/tutorial-sql-intro.html) | 27 | 4587 | query.sgml | 待认领 |  |  |  | 
17 | [2.2. 概念](http://www.postgres.cn/docs/12/tutorial-concepts.html) | [en](https://www.postgresql.org/docs/12/tutorial-concepts.html) | 20 | 3943 | query.sgml | 待认领 |  |  |  | 
18 | [2.3. 创建一个新表](http://www.postgres.cn/docs/12/tutorial-table.html) | [en](https://www.postgresql.org/docs/12/tutorial-table.html) | 38 | 5460 | query.sgml | 待认领 |  |  |  | 
19 | [2.4. 在表中增加行](http://www.postgres.cn/docs/12/tutorial-populate.html) | [en](https://www.postgresql.org/docs/12/tutorial-populate.html) | 39 | 4648 | query.sgml | 待认领 |  |  |  | 
20 | [2.5. 查询一个表](http://www.postgres.cn/docs/12/tutorial-select.html) | [en](https://www.postgresql.org/docs/12/tutorial-select.html) | 111 | 7716 | query.sgml | 待认领 |  |  |  | 
21 | [2.6. 在表之间连接](http://www.postgres.cn/docs/12/tutorial-join.html) | [en](https://www.postgresql.org/docs/12/tutorial-join.html) | 104 | 9009 | query.sgml | 待认领 |  |  |  | 
22 | [2.7. 聚集函数](http://www.postgres.cn/docs/12/tutorial-agg.html) | [en](https://www.postgresql.org/docs/12/tutorial-agg.html) | 93 | 7301 | query.sgml | 待认领 |  |  |  | 
23 | [2.8. 更新](http://www.postgres.cn/docs/12/tutorial-update.html) | [en](https://www.postgresql.org/docs/12/tutorial-update.html) | 22 | 3030 | query.sgml | 待认领 |  |  |  | 
24 | [2.9. 删除](http://www.postgres.cn/docs/12/tutorial-delete.html) | [en](https://www.postgresql.org/docs/12/tutorial-delete.html) | 28 | 3323 | query.sgml | 待认领 |  |  |  | 
25 | [第 3 章 高级特性](http://www.postgres.cn/docs/12/tutorial-advanced.html) | [en](https://www.postgresql.org/docs/12/tutorial-advanced.html) | 2 | 2855 | advanced.sgml | 待认领 |  |  |  | 
26 | [3.1. 简介](http://www.postgres.cn/docs/12/tutorial-advanced-intro.html) | [en](https://www.postgresql.org/docs/12/tutorial-advanced-intro.html) | 6 | 3139 | advanced.sgml | 待认领 |  |  |  | 
27 | [3.2. 视图](http://www.postgres.cn/docs/12/tutorial-views.html) | [en](https://www.postgresql.org/docs/12/tutorial-views.html) | 17 | 3214 | advanced.sgml | 待认领 |  |  |  | 
28 | [3.3. 外键](http://www.postgres.cn/docs/12/tutorial-fk.html) | [en](https://www.postgresql.org/docs/12/tutorial-fk.html) | 34 | 4040 | advanced.sgml | 待认领 |  |  |  | 
29 | [3.4. 事务](http://www.postgres.cn/docs/12/tutorial-transactions.html) | [en](https://www.postgresql.org/docs/12/tutorial-transactions.html) | 63 | 8643 | advanced.sgml | 待认领 |  |  |  | 
30 | [3.5. 窗口函数](http://www.postgres.cn/docs/12/tutorial-window.html) | [en](https://www.postgresql.org/docs/12/tutorial-window.html) | 127 | 11563 | advanced.sgml | 待认领 |  |  |  | 
31 | [3.6. 继承](http://www.postgres.cn/docs/12/tutorial-inheritance.html) | [en](https://www.postgresql.org/docs/12/tutorial-inheritance.html) | 83 | 5663 | advanced.sgml | 待认领 |  |  |  | 
32 | [3.7. 小结](http://www.postgres.cn/docs/12/tutorial-conclusion.html) | [en](https://www.postgresql.org/docs/12/tutorial-conclusion.html) | 6 | 2606 | advanced.sgml | 待认领 |  |  |  | 
33 | [部分 II. SQL 语言](http://www.postgres.cn/docs/12/sql.html) | [en](https://www.postgresql.org/docs/12/sql.html) | 8 | 16765 | postgres.sgml | 待认领 |  |  |  | 
34 | [第 4 章 SQL语法](http://www.postgres.cn/docs/12/sql-syntax.html) | [en](https://www.postgresql.org/docs/12/sql-syntax.html) | 6 | 5720 | syntax.sgml | 待认领 |  |  |  | 
35 | [4.1. 词法结构](http://www.postgres.cn/docs/12/sql-syntax-lexical.html) | [en](https://www.postgresql.org/docs/12/sql-syntax-lexical.html) | 313 | 43966 | syntax.sgml | 待认领 |  |  |  | 
36 | [4.2. 值表达式](http://www.postgres.cn/docs/12/sql-expressions.html) | [en](https://www.postgresql.org/docs/12/sql-expressions.html) | 564 | 59408 | syntax.sgml | 待认领 |  |  |  | 
37 | [4.3. 调用函数](http://www.postgres.cn/docs/12/sql-syntax-calling-funcs.html) | [en](https://www.postgresql.org/docs/12/sql-syntax-calling-funcs.html) | 86 | 8482 | syntax.sgml | 待认领 |  |  |  | 
38 | [第 5 章 数据定义](http://www.postgres.cn/docs/12/ddl.html) | [en](https://www.postgresql.org/docs/12/ddl.html) | 4 | 7203 | ddl.sgml | 待认领 |  |  |  | 
39 | [5.1. 表基础](http://www.postgres.cn/docs/12/ddl-basics.html) | [en](https://www.postgresql.org/docs/12/ddl-basics.html) | 42 | 7562 | ddl.sgml | 待认领 |  |  |  | 
40 | [5.2. 默认值](http://www.postgres.cn/docs/12/ddl-default.html) | [en](https://www.postgresql.org/docs/12/ddl-default.html) | 32 | 4389 | ddl.sgml | 待认领 |  |  |  | 
41 | [5.3. 生成列](http://www.postgres.cn/docs/12/ddl-generated-columns.html) | [en](https://www.postgresql.org/docs/12/ddl-generated-columns.html) | 50 | 5786 | ddl.sgml | 待认领 |  |  |  | 
42 | [5.4. 约束](http://www.postgres.cn/docs/12/ddl-constraints.html) | [en](https://www.postgresql.org/docs/12/ddl-constraints.html) | 321 | 25376 | ddl.sgml | 待认领 |  |  |  | 
43 | [5.5. 系统列](http://www.postgres.cn/docs/12/ddl-system-columns.html) | [en](https://www.postgresql.org/docs/12/ddl-system-columns.html) | 23 | 5655 | ddl.sgml | 待认领 |  |  |  | 
44 | [5.6. 修改表](http://www.postgres.cn/docs/12/ddl-alter.html) | [en](https://www.postgresql.org/docs/12/ddl-alter.html) | 95 | 11940 | ddl.sgml | 待认领 |  |  |  | 
45 | [5.7. 权限](http://www.postgres.cn/docs/12/ddl-priv.html) | [en](https://www.postgresql.org/docs/12/ddl-priv.html) | 156 | 23420 | ddl.sgml | 待认领 |  |  |  | 
46 | [5.8. 行安全性策略](http://www.postgres.cn/docs/12/ddl-rowsecurity.html) | [en](https://www.postgresql.org/docs/12/ddl-rowsecurity.html) | 322 | 21142 | ddl.sgml | 待认领 |  |  |  | 
47 | [5.9. 模式](http://www.postgres.cn/docs/12/ddl-schemas.html) | [en](https://www.postgresql.org/docs/12/ddl-schemas.html) | 161 | 20783 | ddl.sgml | 待认领 |  |  |  | 
48 | [5.10. 继承](http://www.postgres.cn/docs/12/ddl-inherit.html) | [en](https://www.postgresql.org/docs/12/ddl-inherit.html) | 154 | 15995 | ddl.sgml | 待认领 |  |  |  | 
49 | [5.11. 表分区](http://www.postgres.cn/docs/12/ddl-partitioning.html) | [en](https://www.postgresql.org/docs/12/ddl-partitioning.html) | 535 | 48518 | ddl.sgml | 待认领 |  |  |  | 
50 | [5.12. 外部数据](http://www.postgres.cn/docs/12/ddl-foreign-data.html) | [en](https://www.postgresql.org/docs/12/ddl-foreign-data.html) | 17 | 5133 | ddl.sgml | 待认领 |  |  |  | 
51 | [5.13. 其他数据库对象](http://www.postgres.cn/docs/12/ddl-others.html) | [en](https://www.postgresql.org/docs/12/ddl-others.html) | 14 | 3050 | ddl.sgml | 待认领 |  |  |  | 
52 | [5.14. 依赖跟踪](http://www.postgres.cn/docs/12/ddl-depend.html) | [en](https://www.postgresql.org/docs/12/ddl-depend.html) | 39 | 6560 | ddl.sgml | 待认领 |  |  |  | 
53 | [第 6 章 数据操纵](http://www.postgres.cn/docs/12/dml.html) | [en](https://www.postgresql.org/docs/12/dml.html) | 4 | 2863 | dml.sgml | 待认领 |  |  |  | 
54 | [6.1. 插入数据](http://www.postgres.cn/docs/12/dml-insert.html) | [en](https://www.postgresql.org/docs/12/dml-insert.html) | 56 | 5815 | dml.sgml | 待认领 |  |  |  | 
55 | [6.2. 更新数据](http://www.postgres.cn/docs/12/dml-update.html) | [en](https://www.postgresql.org/docs/12/dml-update.html) | 26 | 5479 | dml.sgml | 待认领 |  |  |  | 
56 | [6.3. 删除数据](http://www.postgres.cn/docs/12/dml-delete.html) | [en](https://www.postgresql.org/docs/12/dml-delete.html) | 15 | 3424 | dml.sgml | 待认领 |  |  |  | 
57 | [6.4. 从修改的行中返回数据](http://www.postgres.cn/docs/12/dml-returning.html) | [en](https://www.postgresql.org/docs/12/dml-returning.html) | 43 | 5066 | dml.sgml | 待认领 |  |  |  | 
58 | [第 7 章 查询](http://www.postgres.cn/docs/12/queries.html) | [en](https://www.postgresql.org/docs/12/queries.html) | 4 | 4946 | queries.sgml | 待认领 |  |  |  | 
59 | [7.1. 概述](http://www.postgres.cn/docs/12/queries-overview.html) | [en](https://www.postgresql.org/docs/12/queries-overview.html) | 27 | 4768 | queries.sgml | 待认领 |  |  |  | 
60 | [7.2. 表表达式](http://www.postgres.cn/docs/12/queries-table-expressions.html) | [en](https://www.postgresql.org/docs/12/queries-table-expressions.html) | 631 | 53884 | queries.sgml | 待认领 |  |  |  | 
61 | [7.3. 选择列表](http://www.postgres.cn/docs/12/queries-select-lists.html) | [en](https://www.postgresql.org/docs/12/queries-select-lists.html) | 57 | 9602 | queries.sgml | 待认领 |  |  |  | 
62 | [7.4. 组合查询](http://www.postgres.cn/docs/12/queries-union.html) | [en](https://www.postgresql.org/docs/12/queries-union.html) | 25 | 5160 | queries.sgml | 待认领 |  |  |  | 
63 | [7.5. 行排序](http://www.postgres.cn/docs/12/queries-order.html) | [en](https://www.postgresql.org/docs/12/queries-order.html) | 37 | 6930 | queries.sgml | 待认领 |  |  |  | 
64 | [7.6. LIMIT和OFFSET](http://www.postgres.cn/docs/12/queries-limit.html) | [en](https://www.postgresql.org/docs/12/queries-limit.html) | 22 | 5370 | queries.sgml | 待认领 |  |  |  | 
65 | [7.7. VALUES列表](http://www.postgres.cn/docs/12/queries-values.html) | [en](https://www.postgresql.org/docs/12/queries-values.html) | 41 | 5161 | queries.sgml | 待认领 |  |  |  | 
66 | [7.8. WITH查询（公共表表达式）](http://www.postgres.cn/docs/12/queries-with.html) | [en](https://www.postgresql.org/docs/12/queries-with.html) | 261 | 22488 | queries.sgml | 待认领 |  |  |  | 
67 | [第 8 章 数据类型](http://www.postgres.cn/docs/12/datatype.html) | [en](https://www.postgresql.org/docs/12/datatype.html) | 12 | 19387 | datatype.sgml | 待认领 |  |  |  | 
68 | [8.1. 数字类型](http://www.postgres.cn/docs/12/datatype-numeric.html) | [en](https://www.postgresql.org/docs/12/datatype-numeric.html) | 137 | 23099 | datatype.sgml | 待认领 |  |  |  | 
69 | [8.2. 货币类型](http://www.postgres.cn/docs/12/datatype-money.html) | [en](https://www.postgresql.org/docs/12/datatype-money.html) | 19 | 5259 | datatype.sgml | 待认领 |  |  |  | 
70 | [8.3. 字符类型](http://www.postgres.cn/docs/12/datatype-character.html) | [en](https://www.postgresql.org/docs/12/datatype-character.html) | 53 | 12828 | datatype.sgml | 待认领 |  |  |  | 
71 | [8.4. 二进制数据类型](http://www.postgres.cn/docs/12/datatype-binary.html) | [en](https://www.postgresql.org/docs/12/datatype-binary.html) | 46 | 12851 | datatype.sgml | 待认领 |  |  |  | 
72 | [8.5. 日期/时间类型](http://www.postgres.cn/docs/12/datatype-datetime.html) | [en](https://www.postgresql.org/docs/12/datatype-datetime.html) | 230 | 49917 | datatype.sgml | 待认领 |  |  |  | 
73 | [8.6. 布尔类型](http://www.postgres.cn/docs/12/datatype-boolean.html) | [en](https://www.postgresql.org/docs/12/datatype-boolean.html) | 36 | 6613 | datatype.sgml | 待认领 |  |  |  | 
74 | [8.7. 枚举类型](http://www.postgres.cn/docs/12/datatype-enum.html) | [en](https://www.postgresql.org/docs/12/datatype-enum.html) | 91 | 7277 | datatype.sgml | 待认领 |  |  |  | 
75 | [8.8. 几何类型](http://www.postgres.cn/docs/12/datatype-geometric.html) | [en](https://www.postgresql.org/docs/12/datatype-geometric.html) | 116 | 15060 | datatype.sgml | 待认领 |  |  |  | 
76 | [8.9. 网络地址类型](http://www.postgres.cn/docs/12/datatype-net-types.html) | [en](https://www.postgresql.org/docs/12/datatype-net-types.html) | 54 | 13949 | datatype.sgml | 待认领 |  |  |  | 
77 | [8.10. 位串类型](http://www.postgres.cn/docs/12/datatype-bit.html) | [en](https://www.postgresql.org/docs/12/datatype-bit.html) | 27 | 5047 | datatype.sgml | 待认领 |  |  |  | 
78 | [8.11. 文本搜索类型](http://www.postgres.cn/docs/12/datatype-textsearch.html) | [en](https://www.postgresql.org/docs/12/datatype-textsearch.html) | 142 | 10808 | datatype.sgml | 待认领 |  |  |  | 
79 | [8.12. UUID类型](http://www.postgres.cn/docs/12/datatype-uuid.html) | [en](https://www.postgresql.org/docs/12/datatype-uuid.html) | 23 | 4542 | datatype.sgml | 待认领 |  |  |  | 
80 | [8.13. XML类型](http://www.postgres.cn/docs/12/datatype-xml.html) | [en](https://www.postgresql.org/docs/12/datatype-xml.html) | 61 | 10992 | datatype.sgml | 待认领 |  |  |  | 
81 | [8.14. JSON 类型](http://www.postgres.cn/docs/12/datatype-json.html) | [en](https://www.postgresql.org/docs/12/datatype-json.html) | 480 | 39609 | json.sgml | 待认领 |  |  |  | 
82 | [8.15. 数组](http://www.postgres.cn/docs/12/arrays.html) | [en](https://www.postgresql.org/docs/12/arrays.html) | 462 | 28662 | array.sgml | 待认领 |  |  |  | 
83 | [8.16. 组合类型](http://www.postgres.cn/docs/12/rowtypes.html) | [en](https://www.postgresql.org/docs/12/rowtypes.html) | 246 | 24049 | rowtypes.sgml | 待认领 |  |  |  | 
84 | [8.17. 范围类型](http://www.postgres.cn/docs/12/rangetypes.html) | [en](https://www.postgresql.org/docs/12/rangetypes.html) | 223 | 23474 | rangetypes.sgml | 待认领 |  |  |  | 
85 | [8.18. 域类型](http://www.postgres.cn/docs/12/domains.html) | [en](https://www.postgresql.org/docs/12/domains.html) | 16 | 3996 | datatype.sgml | 待认领 |  |  |  | 
86 | [8.19. 对象标识符类型](http://www.postgres.cn/docs/12/datatype-oid.html) | [en](https://www.postgresql.org/docs/12/datatype-oid.html) | 38 | 10404 | datatype.sgml | 待认领 |  |  |  | 
87 | [8.20. pg_lsn 类型](http://www.postgres.cn/docs/12/datatype-pg-lsn.html) | [en](https://www.postgresql.org/docs/12/datatype-pg-lsn.html) | 11 | 3229 | datatype.sgml | 待认领 |  |  |  | 
88 | [8.21. 伪类型](http://www.postgres.cn/docs/12/datatype-pseudo.html) | [en](https://www.postgresql.org/docs/12/datatype-pseudo.html) | 10 | 9042 | datatype.sgml | 待认领 |  |  |  | 
89 | [第 9 章 函数和操作符](http://www.postgres.cn/docs/12/functions.html) | [en](https://www.postgresql.org/docs/12/functions.html) | 6 | 12679 | func.sgml | 待认领 |  |  |  | 
90 | [9.1. 逻辑操作符](http://www.postgres.cn/docs/12/functions-logical.html) | [en](https://www.postgresql.org/docs/12/functions-logical.html) | 26 | 4840 | func.sgml | 待认领 |  |  |  | 
91 | [9.2. 比较函数和操作符](http://www.postgres.cn/docs/12/functions-comparison.html) | [en](https://www.postgresql.org/docs/12/functions-comparison.html) | 87 | 15838 | func.sgml | 待认领 |  |  |  | 
92 | [9.3. 数学函数和操作符](http://www.postgres.cn/docs/12/functions-math.html) | [en](https://www.postgresql.org/docs/12/functions-math.html) | 164 | 29067 | func.sgml | 待认领 |  |  |  | 
93 | [9.4. 字符串函数和操作符](http://www.postgres.cn/docs/12/functions-string.html) | [en](https://www.postgresql.org/docs/12/functions-string.html) | 406 | 74772 | func.sgml | 待认领 |  |  |  | 
94 | [9.5. 二进制串函数和操作符](http://www.postgres.cn/docs/12/functions-binarystring.html) | [en](https://www.postgresql.org/docs/12/functions-binarystring.html) | 115 | 16101 | func.sgml | 待认领 |  |  |  | 
95 | [9.6. 位串函数和操作符](http://www.postgres.cn/docs/12/functions-bitstring.html) | [en](https://www.postgresql.org/docs/12/functions-bitstring.html) | 29 | 6607 | func.sgml | 待认领 |  |  |  | 
96 | [9.7. 模式匹配](http://www.postgres.cn/docs/12/functions-matching.html) | [en](https://www.postgresql.org/docs/12/functions-matching.html) | 469 | 85638 | func.sgml | 待认领 |  |  |  | 
97 | [9.8. 数据类型格式化函数](http://www.postgres.cn/docs/12/functions-formatting.html) | [en](https://www.postgresql.org/docs/12/functions-formatting.html) | 111 | 39978 | func.sgml | 待认领 |  |  |  | 
98 | [9.9. 时间/日期函数和操作符](http://www.postgres.cn/docs/12/functions-datetime.html) | [en](https://www.postgresql.org/docs/12/functions-datetime.html) | 499 | 62821 | func.sgml | 待认领 |  |  |  | 
99 | [9.10. 枚举支持函数](http://www.postgres.cn/docs/12/functions-enum.html) | [en](https://www.postgresql.org/docs/12/functions-enum.html) | 22 | 5477 | func.sgml | 待认领 |  |  |  | 
100 | [9.11. 几何函数和操作符](http://www.postgres.cn/docs/12/functions-geometry.html) | [en](https://www.postgresql.org/docs/12/functions-geometry.html) | 33 | 21533 | func.sgml | 待认领 |  |  |  | 
101 | [9.12. 网络地址函数和操作符](http://www.postgres.cn/docs/12/functions-net.html) | [en](https://www.postgresql.org/docs/12/functions-net.html) | 67 | 17274 | func.sgml | 待认领 |  |  |  | 
102 | [9.13. 文本搜索函数和操作符](http://www.postgres.cn/docs/12/functions-textsearch.html) | [en](https://www.postgresql.org/docs/12/functions-textsearch.html) | 118 | 33120 | func.sgml | 待认领 |  |  |  | 
103 | [9.14. XML 函数](http://www.postgres.cn/docs/12/functions-xml.html) | [en](https://www.postgresql.org/docs/12/functions-xml.html) | 602 | 45581 | func.sgml | 待认领 |  |  |  | 
104 | [9.15. JSON 函数和操作符](http://www.postgres.cn/docs/12/functions-json.html) | [en](https://www.postgresql.org/docs/12/functions-json.html) | 530 | 65669 | func.sgml | 待认领 |  |  |  | 
105 | [9.16. 序列操作函数](http://www.postgres.cn/docs/12/functions-sequence.html) | [en](https://www.postgresql.org/docs/12/functions-sequence.html) | 62 | 13548 | func.sgml | 待认领 |  |  |  | 
106 | [9.17. 条件表达式](http://www.postgres.cn/docs/12/functions-conditional.html) | [en](https://www.postgresql.org/docs/12/functions-conditional.html) | 112 | 12000 | func.sgml | 待认领 |  |  |  | 
107 | [9.18. 数组函数和操作符](http://www.postgres.cn/docs/12/functions-array.html) | [en](https://www.postgresql.org/docs/12/functions-array.html) | 112 | 18317 | func.sgml | 待认领 |  |  |  | 
108 | [9.19. 范围函数和操作符](http://www.postgres.cn/docs/12/functions-range.html) | [en](https://www.postgresql.org/docs/12/functions-range.html) | 50 | 11299 | func.sgml | 待认领 |  |  |  | 
109 | [9.20. 聚集函数](http://www.postgres.cn/docs/12/functions-aggregate.html) | [en](https://www.postgresql.org/docs/12/functions-aggregate.html) | 464 | 37793 | func.sgml | 待认领 |  |  |  | 
110 | [9.21. 窗口函数](http://www.postgres.cn/docs/12/functions-window.html) | [en](https://www.postgresql.org/docs/12/functions-window.html) | 94 | 12679 | func.sgml | 待认领 |  |  |  | 
111 | [9.22. 子查询表达式](http://www.postgres.cn/docs/12/functions-subquery.html) | [en](https://www.postgresql.org/docs/12/functions-subquery.html) | 87 | 17582 | func.sgml | 待认领 |  |  |  | 
112 | [9.23. 行和数组比较](http://www.postgres.cn/docs/12/functions-comparisons.html) | [en](https://www.postgresql.org/docs/12/functions-comparisons.html) | 101 | 16529 | func.sgml | 待认领 |  |  |  | 
113 | [9.24. 集合返回函数](http://www.postgres.cn/docs/12/functions-srf.html) | [en](https://www.postgresql.org/docs/12/functions-srf.html) | 149 | 10632 | func.sgml | 待认领 |  |  |  | 
114 | [9.25. 系统信息函数和运算符](http://www.postgres.cn/docs/12/functions-info.html) | [en](https://www.postgresql.org/docs/12/functions-info.html) | 367 | 100685 | func.sgml | 待认领 |  |  |  | 
115 | [9.26. 系统管理函数](http://www.postgres.cn/docs/12/functions-admin.html) | [en](https://www.postgresql.org/docs/12/functions-admin.html) | 648 | 96737 | func.sgml | 待认领 |  |  |  | 
116 | [9.27. 触发器函数](http://www.postgres.cn/docs/12/functions-trigger.html) | [en](https://www.postgresql.org/docs/12/functions-trigger.html) | 16 | 4262 | func.sgml | 待认领 |  |  |  | 
117 | [9.28. 事件触发器函数](http://www.postgres.cn/docs/12/functions-event-triggers.html) | [en](https://www.postgresql.org/docs/12/functions-event-triggers.html) | 101 | 11996 | func.sgml | 待认领 |  |  |  | 
118 | [9.29. Statistics Information Functions](http://www.postgres.cn/docs/12/functions-statistics.html) | [en](https://www.postgresql.org/docs/12/functions-statistics.html) | 17 | 4534 | func.sgml | 待认领 |  |  |  | 
119 | [第 10 章 类型转换](http://www.postgres.cn/docs/12/typeconv.html) | [en](https://www.postgresql.org/docs/12/typeconv.html) | 8 | 3922 | typeconv.sgml | 待认领 |  |  |  | 
120 | [10.1. 概述](http://www.postgres.cn/docs/12/typeconv-overview.html) | [en](https://www.postgresql.org/docs/12/typeconv-overview.html) | 51 | 8272 | typeconv.sgml | 待认领 |  |  |  | 
121 | [10.2. 操作符](http://www.postgres.cn/docs/12/typeconv-oper.html) | [en](https://www.postgresql.org/docs/12/typeconv-oper.html) | 158 | 15919 | typeconv.sgml | 待认领 |  |  |  | 
122 | [10.3. 函数](http://www.postgres.cn/docs/12/typeconv-func.html) | [en](https://www.postgresql.org/docs/12/typeconv-func.html) | 153 | 15625 | typeconv.sgml | 待认领 |  |  |  | 
123 | [10.4. 值存储](http://www.postgres.cn/docs/12/typeconv-query.html) | [en](https://www.postgresql.org/docs/12/typeconv-query.html) | 29 | 5450 | typeconv.sgml | 待认领 |  |  |  | 
124 | [10.5. UNION、CASE和相关结构](http://www.postgres.cn/docs/12/typeconv-union-case.html) | [en](https://www.postgresql.org/docs/12/typeconv-union-case.html) | 73 | 8400 | typeconv.sgml | 待认领 |  |  |  | 
125 | [10.6. SELECT的输出列](http://www.postgres.cn/docs/12/typeconv-select.html) | [en](https://www.postgresql.org/docs/12/typeconv-select.html) | 16 | 4038 | typeconv.sgml | 待认领 |  |  |  | 
126 | [第 11 章 索引](http://www.postgres.cn/docs/12/indexes.html) | [en](https://www.postgresql.org/docs/12/indexes.html) | 4 | 3764 | indices.sgml | 待认领 |  |  |  | 
127 | [11.1. 简介](http://www.postgres.cn/docs/12/indexes-intro.html) | [en](https://www.postgresql.org/docs/12/indexes-intro.html) | 33 | 5731 | indices.sgml | 待认领 |  |  |  | 
128 | [11.2. 索引类型](http://www.postgres.cn/docs/12/indexes-types.html) | [en](https://www.postgresql.org/docs/12/indexes-types.html) | 74 | 12232 | indices.sgml | 待认领 |  |  |  | 
129 | [11.3. 多列索引](http://www.postgres.cn/docs/12/indexes-multicolumn.html) | [en](https://www.postgresql.org/docs/12/indexes-multicolumn.html) | 33 | 6278 | indices.sgml | 待认领 |  |  |  | 
130 | [11.4. 索引和ORDER BY](http://www.postgres.cn/docs/12/indexes-ordering.html) | [en](https://www.postgresql.org/docs/12/indexes-ordering.html) | 19 | 6090 | indices.sgml | 待认领 |  |  |  | 
131 | [11.5. 组合多个索引](http://www.postgres.cn/docs/12/indexes-bitmap-scans.html) | [en](https://www.postgresql.org/docs/12/indexes-bitmap-scans.html) | 10 | 5962 | indices.sgml | 待认领 |  |  |  | 
132 | [11.6. 唯一索引](http://www.postgres.cn/docs/12/indexes-unique.html) | [en](https://www.postgresql.org/docs/12/indexes-unique.html) | 14 | 3382 | indices.sgml | 待认领 |  |  |  | 
133 | [11.7. 表达式索引](http://www.postgres.cn/docs/12/indexes-expressional.html) | [en](https://www.postgresql.org/docs/12/indexes-expressional.html) | 33 | 4600 | indices.sgml | 待认领 |  |  |  | 
134 | [11.8. 部分索引](http://www.postgres.cn/docs/12/indexes-partial.html) | [en](https://www.postgresql.org/docs/12/indexes-partial.html) | 92 | 11498 | indices.sgml | 待认领 |  |  |  | 
135 | [11.9. 只用索引的扫描和覆盖索引](http://www.postgres.cn/docs/12/indexes-index-only-scans.html) | [en](https://www.postgresql.org/docs/12/indexes-index-only-scans.html) | 74 | 13775 | indices.sgml | 待认领 |  |  |  | 
136 | [11.10. 操作符类和操作符族](http://www.postgres.cn/docs/12/indexes-opclass.html) | [en](https://www.postgresql.org/docs/12/indexes-opclass.html) | 60 | 7615 | indices.sgml | 待认领 |  |  |  | 
137 | [11.11. 索引和排序规则](http://www.postgres.cn/docs/12/indexes-collations.html) | [en](https://www.postgresql.org/docs/12/indexes-collations.html) | 26 | 3430 | indices.sgml | 待认领 |  |  |  | 
138 | [11.12. 检查索引使用](http://www.postgres.cn/docs/12/indexes-examine.html) | [en](https://www.postgresql.org/docs/12/indexes-examine.html) | 22 | 7014 | indices.sgml | 待认领 |  |  |  | 
139 | [第 12 章 全文搜索](http://www.postgres.cn/docs/12/textsearch.html) | [en](https://www.postgresql.org/docs/12/textsearch.html) | 2 | 6344 | textsearch.sgml | 待认领 |  |  |  | 
140 | [12.1. 介绍](http://www.postgres.cn/docs/12/textsearch-intro.html) | [en](https://www.postgresql.org/docs/12/textsearch-intro.html) | 153 | 22249 | textsearch.sgml | 待认领 |  |  |  | 
141 | [12.2. 表和索引](http://www.postgres.cn/docs/12/textsearch-tables.html) | [en](https://www.postgresql.org/docs/12/textsearch-tables.html) | 88 | 9127 | textsearch.sgml | 待认领 |  |  |  | 
142 | [12.3. 空值文本搜索](http://www.postgres.cn/docs/12/textsearch-controls.html) | [en](https://www.postgresql.org/docs/12/textsearch-controls.html) | 335 | 31693 | textsearch.sgml | 待认领 |  |  |  | 
143 | [12.4. 额外特性](http://www.postgres.cn/docs/12/textsearch-features.html) | [en](https://www.postgresql.org/docs/12/textsearch-features.html) | 259 | 23885 | textsearch.sgml | 待认领 |  |  |  | 
144 | [12.5. 解析器](http://www.postgres.cn/docs/12/textsearch-parsers.html) | [en](https://www.postgresql.org/docs/12/textsearch-parsers.html) | 38 | 8889 | textsearch.sgml | 待认领 |  |  |  | 
145 | [12.6. 词典](http://www.postgres.cn/docs/12/textsearch-dictionaries.html) | [en](https://www.postgresql.org/docs/12/textsearch-dictionaries.html) | 430 | 34012 | textsearch.sgml | 待认领 |  |  |  | 
146 | [12.7. 配置例子](http://www.postgres.cn/docs/12/textsearch-configuration.html) | [en](https://www.postgresql.org/docs/12/textsearch-configuration.html) | 84 | 5882 | textsearch.sgml | 待认领 |  |  |  | 
147 | [12.8. 测试和调试文本搜索](http://www.postgres.cn/docs/12/textsearch-debugging.html) | [en](https://www.postgresql.org/docs/12/textsearch-debugging.html) | 201 | 17629 | textsearch.sgml | 待认领 |  |  |  | 
148 | [12.9. GIN 和 GiST 索引类型](http://www.postgres.cn/docs/12/textsearch-indexes.html) | [en](https://www.postgresql.org/docs/12/textsearch-indexes.html) | 34 | 6131 | textsearch.sgml | 待认领 |  |  |  | 
149 | [12.10. psql支持](http://www.postgres.cn/docs/12/textsearch-psql.html) | [en](https://www.postgresql.org/docs/12/textsearch-psql.html) | 152 | 9731 | textsearch.sgml | 待认领 |  |  |  | 
150 | [12.11. 限制](http://www.postgres.cn/docs/12/textsearch-limitations.html) | [en](https://www.postgresql.org/docs/12/textsearch-limitations.html) | 10 | 3914 | textsearch.sgml | 待认领 |  |  |  | 
151 | [第 13 章 并发控制](http://www.postgres.cn/docs/12/mvcc.html) | [en](https://www.postgresql.org/docs/12/mvcc.html) | 4 | 4385 | mvcc.sgml | 待认领 |  |  |  | 
152 | [13.1. 介绍](http://www.postgres.cn/docs/12/mvcc-intro.html) | [en](https://www.postgresql.org/docs/12/mvcc-intro.html) | 8 | 4089 | mvcc.sgml | 待认领 |  |  |  | 
153 | [13.2. 事务隔离](http://www.postgres.cn/docs/12/transaction-iso.html) | [en](https://www.postgresql.org/docs/12/transaction-iso.html) | 209 | 27939 | mvcc.sgml | 待认领 |  |  |  | 
154 | [13.3. 显式锁定](http://www.postgres.cn/docs/12/explicit-locking.html) | [en](https://www.postgresql.org/docs/12/explicit-locking.html) | 139 | 28734 | mvcc.sgml | 待认领 |  |  |  | 
155 | [13.4. 应用级别的数据完整性检查](http://www.postgres.cn/docs/12/applevel-consistency.html) | [en](https://www.postgresql.org/docs/12/applevel-consistency.html) | 24 | 9453 | mvcc.sgml | 待认领 |  |  |  | 
156 | [13.5. 提醒](http://www.postgres.cn/docs/12/mvcc-caveats.html) | [en](https://www.postgresql.org/docs/12/mvcc-caveats.html) | 6 | 3804 | mvcc.sgml | 待认领 |  |  |  | 
157 | [13.6. 锁定和索引](http://www.postgres.cn/docs/12/locking-indexes.html) | [en](https://www.postgresql.org/docs/12/locking-indexes.html) | 20 | 4089 | mvcc.sgml | 待认领 |  |  |  | 
158 | [第 14 章 性能提示](http://www.postgres.cn/docs/12/performance-tips.html) | [en](https://www.postgresql.org/docs/12/performance-tips.html) | 4 | 4967 | perform.sgml | 待认领 |  |  |  | 
159 | [14.1. 使用EXPLAIN](http://www.postgres.cn/docs/12/using-explain.html) | [en](https://www.postgresql.org/docs/12/using-explain.html) | 465 | 43569 | perform.sgml | 待认领 |  |  |  | 
160 | [14.2. 规划器使用的统计信息](http://www.postgres.cn/docs/12/planner-stats.html) | [en](https://www.postgresql.org/docs/12/planner-stats.html) | 164 | 20206 | perform.sgml | 待认领 |  |  |  | 
161 | [14.3. 用显式JOIN子句控制规划器](http://www.postgres.cn/docs/12/explicit-joins.html) | [en](https://www.postgresql.org/docs/12/explicit-joins.html) | 57 | 10430 | perform.sgml | 待认领 |  |  |  | 
162 | [14.4. 填充一个数据库](http://www.postgres.cn/docs/12/populate.html) | [en](https://www.postgresql.org/docs/12/populate.html) | 69 | 17948 | perform.sgml | 待认领 |  |  |  | 
163 | [14.5. 非持久设置](http://www.postgres.cn/docs/12/non-durability.html) | [en](https://www.postgresql.org/docs/12/non-durability.html) | 22 | 4605 | perform.sgml | 待认领 |  |  |  | 
164 | [第 15 章 并行查询](http://www.postgres.cn/docs/12/parallel-query.html) | [en](https://www.postgresql.org/docs/12/parallel-query.html) | 4 | 4337 | parallel.sgml | 待认领 |  |  |  | 
165 | [15.1. 并行查询如何工作](http://www.postgres.cn/docs/12/how-parallel-query-works.html) | [en](https://www.postgresql.org/docs/12/how-parallel-query-works.html) | 23 | 6530 | parallel.sgml | 待认领 |  |  |  | 
166 | [15.2. 何时会用到并行查询？](http://www.postgres.cn/docs/12/when-can-parallel-query-be-used.html) | [en](https://www.postgresql.org/docs/12/when-can-parallel-query-be-used.html) | 26 | 7077 | parallel.sgml | 待认领 |  |  |  | 
167 | [15.3. 并行计划](http://www.postgres.cn/docs/12/parallel-plans.html) | [en](https://www.postgresql.org/docs/12/parallel-plans.html) | 42 | 12835 | parallel.sgml | 待认领 |  |  |  | 
168 | [15.4. 并行安全性](http://www.postgres.cn/docs/12/parallel-safety.html) | [en](https://www.postgresql.org/docs/12/parallel-safety.html) | 26 | 7556 | parallel.sgml | 待认领 |  |  |  | 
169 | [部分 III. 服务器管理](http://www.postgres.cn/docs/12/admin.html) | [en](https://www.postgresql.org/docs/12/admin.html) | 8 | 16291 | postgres.sgml | 待认领 |  |  |  | 
170 | [第 16 章 从源代码安装](http://www.postgres.cn/docs/12/installation.html) | [en](https://www.postgresql.org/docs/12/installation.html) | 7 | 4389 | installation.sgml | 待认领 |  |  |  | 
171 | [16.1. 简单版](http://www.postgres.cn/docs/12/install-short.html) | [en](https://www.postgresql.org/docs/12/install-short.html) | 18 | 2656 | installation.sgml | 待认领 |  |  |  | 
172 | [16.2. 要求](http://www.postgres.cn/docs/12/install-requirements.html) | [en](https://www.postgresql.org/docs/12/install-requirements.html) | 98 | 13568 | installation.sgml | 待认领 |  |  |  | 
173 | [16.3. 获取源码](http://www.postgres.cn/docs/12/install-getsource.html) | [en](https://www.postgresql.org/docs/12/install-getsource.html) | 11 | 3394 | installation.sgml | 待认领 |  |  |  | 
174 | [16.4. 安装过程](http://www.postgres.cn/docs/12/install-procedure.html) | [en](https://www.postgresql.org/docs/12/install-procedure.html) | 367 | 49166 | installation.sgml | 待认领 |  |  |  | 
175 | [16.5. 安装后设置](http://www.postgres.cn/docs/12/install-post.html) | [en](https://www.postgresql.org/docs/12/install-post.html) | 58 | 8015 | installation.sgml | 待认领 |  |  |  | 
176 | [16.6. 平台支持](http://www.postgres.cn/docs/12/supported-platforms.html) | [en](https://www.postgresql.org/docs/12/supported-platforms.html) | 11 | 4762 | installation.sgml | 待认领 |  |  |  | 
177 | [16.7. 平台相关的说明](http://www.postgres.cn/docs/12/installation-platform-notes.html) | [en](https://www.postgresql.org/docs/12/installation-platform-notes.html) | 131 | 22257 | installation.sgml | 待认领 |  |  |  | 
178 | [第 17 章 在Windows上从源代码安装](http://www.postgres.cn/docs/12/install-windows.html) | [en](https://www.postgresql.org/docs/12/install-windows.html) | 18 | 5978 | install-windows.sgml | 待认领 |  |  |  | 
179 | [17.1. 使用Visual C++或Microsoft Windows SDK构建](http://www.postgres.cn/docs/12/install-windows-full.html) | [en](https://www.postgresql.org/docs/12/install-windows-full.html) | 165 | 20178 | install-windows.sgml | 待认领 |  |  |  | 
180 | [第 18 章 服务器设置和操作](http://www.postgres.cn/docs/12/runtime.html) | [en](https://www.postgresql.org/docs/12/runtime.html) | 4 | 6321 | runtime.sgml | 待认领 |  |  |  | 
181 | [18.1. PostgreSQL用户账户](http://www.postgres.cn/docs/12/postgres-user.html) | [en](https://www.postgresql.org/docs/12/postgres-user.html) | 6 | 3295 | runtime.sgml | 待认领 |  |  |  | 
182 | [18.2. 创建一个数据库集簇](http://www.postgres.cn/docs/12/creating-cluster.html) | [en](https://www.postgresql.org/docs/12/creating-cluster.html) | 63 | 14646 | runtime.sgml | 待认领 |  |  |  | 
183 | [18.3. 启动数据库服务器](http://www.postgres.cn/docs/12/server-start.html) | [en](https://www.postgresql.org/docs/12/server-start.html) | 137 | 15476 | runtime.sgml | 待认领 |  |  |  | 
184 | [18.4. 管理内核资源](http://www.postgres.cn/docs/12/kernel-resources.html) | [en](https://www.postgresql.org/docs/12/kernel-resources.html) | 336 | 41768 | runtime.sgml | 待认领 |  |  |  | 
185 | [18.5. 关闭服务器](http://www.postgres.cn/docs/12/server-shutdown.html) | [en](https://www.postgresql.org/docs/12/server-shutdown.html) | 25 | 6129 | runtime.sgml | 待认领 |  |  |  | 
186 | [18.6. 升级一个PostgreSQL集簇](http://www.postgres.cn/docs/12/upgrading.html) | [en](https://www.postgresql.org/docs/12/upgrading.html) | 109 | 14345 | runtime.sgml | 待认领 |  |  |  | 
187 | [18.7. 阻止服务器欺骗](http://www.postgres.cn/docs/12/preventing-server-spoofing.html) | [en](https://www.postgresql.org/docs/12/preventing-server-spoofing.html) | 15 | 5269 | runtime.sgml | 待认领 |  |  |  | 
188 | [18.8. 加密选项](http://www.postgres.cn/docs/12/encryption-options.html) | [en](https://www.postgresql.org/docs/12/encryption-options.html) | 31 | 7041 | runtime.sgml | 待认领 |  |  |  | 
189 | [18.9. 用 SSL 进行安全的 TCP/IP 连接](http://www.postgres.cn/docs/12/ssl-tcp.html) | [en](https://www.postgresql.org/docs/12/ssl-tcp.html) | 123 | 19361 | runtime.sgml | 待认领 |  |  |  | 
190 | [18.10. Secure TCP/IP Connections with GSSAPI Encryption](http://www.postgres.cn/docs/12/gssapi-enc.html) | [en](https://www.postgresql.org/docs/12/gssapi-enc.html) | 10 | 4191 | runtime.sgml | 待认领 |  |  |  | 
191 | [18.11. 使用SSH隧道的安全 TCP/IP 连接](http://www.postgres.cn/docs/12/ssh-tunnels.html) | [en](https://www.postgresql.org/docs/12/ssh-tunnels.html) | 30 | 5976 | runtime.sgml | 待认领 |  |  |  | 
192 | [18.12. 在Windows上注册事件日志](http://www.postgres.cn/docs/12/event-log-registration.html) | [en](https://www.postgresql.org/docs/12/event-log-registration.html) | 20 | 4260 | runtime.sgml | 待认领 |  |  |  | 
193 | [第 19 章 服务器配置](http://www.postgres.cn/docs/12/runtime-config.html) | [en](https://www.postgresql.org/docs/12/runtime-config.html) | 5 | 9990 | config.sgml | 待认领 |  |  |  | 
194 | [19.1. 设置参数](http://www.postgres.cn/docs/12/config-setting.html) | [en](https://www.postgresql.org/docs/12/config-setting.html) | 208 | 22050 | config.sgml | 待认领 |  |  |  | 
195 | [19.2. 文件位置](http://www.postgres.cn/docs/12/runtime-config-file-locations.html) | [en](https://www.postgresql.org/docs/12/runtime-config-file-locations.html) | 32 | 6556 | config.sgml | 待认领 |  |  |  | 
196 | [19.3. 连接和认证](http://www.postgres.cn/docs/12/runtime-config-connection.html) | [en](https://www.postgresql.org/docs/12/runtime-config-connection.html) | 240 | 31437 | config.sgml | 待认领 |  |  |  | 
197 | [19.4. 资源消耗](http://www.postgres.cn/docs/12/runtime-config-resource.html) | [en](https://www.postgresql.org/docs/12/runtime-config-resource.html) | 218 | 41177 | config.sgml | 待认领 |  |  |  | 
198 | [19.5. 预写式日志](http://www.postgres.cn/docs/12/runtime-config-wal.html) | [en](https://www.postgresql.org/docs/12/runtime-config-wal.html) | 320 | 49593 | config.sgml | 待认领 |  |  |  | 
199 | [19.6. 复制](http://www.postgres.cn/docs/12/runtime-config-replication.html) | [en](https://www.postgresql.org/docs/12/runtime-config-replication.html) | 226 | 34157 | config.sgml | 待认领 |  |  |  | 
200 | [19.7. 查询规划](http://www.postgres.cn/docs/12/runtime-config-query.html) | [en](https://www.postgresql.org/docs/12/runtime-config-query.html) | 262 | 40352 | config.sgml | 待认领 |  |  |  | 
201 | [19.8. 错误报告和日志](http://www.postgres.cn/docs/12/runtime-config-logging.html) | [en](https://www.postgresql.org/docs/12/runtime-config-logging.html) | 348 | 52926 | config.sgml | 待认领 |  |  |  | 
202 | [19.9. 运行时统计数据](http://www.postgres.cn/docs/12/runtime-config-statistics.html) | [en](https://www.postgresql.org/docs/12/runtime-config-statistics.html) | 41 | 8911 | config.sgml | 待认领 |  |  |  | 
203 | [19.10. 自动清理](http://www.postgres.cn/docs/12/runtime-config-autovacuum.html) | [en](https://www.postgresql.org/docs/12/runtime-config-autovacuum.html) | 73 | 12461 | config.sgml | 待认领 |  |  |  | 
204 | [19.11. 客户端连接默认值](http://www.postgres.cn/docs/12/runtime-config-client.html) | [en](https://www.postgresql.org/docs/12/runtime-config-client.html) | 351 | 52746 | config.sgml | 待认领 |  |  |  | 
205 | [19.12. 锁管理](http://www.postgres.cn/docs/12/runtime-config-locks.html) | [en](https://www.postgresql.org/docs/12/runtime-config-locks.html) | 31 | 7884 | config.sgml | 待认领 |  |  |  | 
206 | [19.13. 版本和平台兼容性](http://www.postgres.cn/docs/12/runtime-config-compatible.html) | [en](https://www.postgresql.org/docs/12/runtime-config-compatible.html) | 61 | 13413 | config.sgml | 待认领 |  |  |  | 
207 | [19.14. 错误处理](http://www.postgres.cn/docs/12/runtime-config-error-handling.html) | [en](https://www.postgresql.org/docs/12/runtime-config-error-handling.html) | 21 | 4725 | config.sgml | 待认领 |  |  |  | 
208 | [19.15. 预置选项](http://www.postgres.cn/docs/12/runtime-config-preset.html) | [en](https://www.postgresql.org/docs/12/runtime-config-preset.html) | 80 | 10918 | config.sgml | 待认领 |  |  |  | 
209 | [19.16. 自定义选项](http://www.postgres.cn/docs/12/runtime-config-custom.html) | [en](https://www.postgresql.org/docs/12/runtime-config-custom.html) | 8 | 3239 | config.sgml | 待认领 |  |  |  | 
210 | [19.17. 开发者选项](http://www.postgres.cn/docs/12/runtime-config-developer.html) | [en](https://www.postgresql.org/docs/12/runtime-config-developer.html) | 131 | 18369 | config.sgml | 待认领 |  |  |  | 
211 | [19.18. 短选项](http://www.postgres.cn/docs/12/runtime-config-short.html) | [en](https://www.postgresql.org/docs/12/runtime-config-short.html) | 19 | 6460 | config.sgml | 待认领 |  |  |  | 
212 | [第 20 章 客户端认证](http://www.postgres.cn/docs/12/client-authentication.html) | [en](https://www.postgresql.org/docs/12/client-authentication.html) | 12 | 5707 | client-auth.sgml | 待认领 |  |  |  | 
213 | [20.1. pg_hba.conf文件](http://www.postgres.cn/docs/12/auth-pg-hba-conf.html) | [en](https://www.postgresql.org/docs/12/auth-pg-hba-conf.html) | 261 | 32863 | client-auth.sgml | 待认领 |  |  |  | 
214 | [20.2. 用户名映射](http://www.postgres.cn/docs/12/auth-username-maps.html) | [en](https://www.postgresql.org/docs/12/auth-username-maps.html) | 35 | 8305 | client-auth.sgml | 待认领 |  |  |  | 
215 | [20.3. 认证方法](http://www.postgres.cn/docs/12/auth-methods.html) | [en](https://www.postgresql.org/docs/12/auth-methods.html) | 34 | 5141 | client-auth.sgml | 待认领 |  |  |  | 
216 | [20.4. 信任认证](http://www.postgres.cn/docs/12/auth-trust.html) | [en](https://www.postgresql.org/docs/12/auth-trust.html) | 10 | 4365 | client-auth.sgml | 待认领 |  |  |  | 
217 | [20.5. 口令认证](http://www.postgres.cn/docs/12/auth-password.html) | [en](https://www.postgresql.org/docs/12/auth-password.html) | 22 | 7091 | client-auth.sgml | 待认领 |  |  |  | 
218 | [20.6. GSSAPI 认证](http://www.postgres.cn/docs/12/gssapi-auth.html) | [en](https://www.postgresql.org/docs/12/gssapi-auth.html) | 67 | 9970 | client-auth.sgml | 待认领 |  |  |  | 
219 | [20.7. SSPI 认证](http://www.postgres.cn/docs/12/sspi-auth.html) | [en](https://www.postgresql.org/docs/12/sspi-auth.html) | 30 | 6676 | client-auth.sgml | 待认领 |  |  |  | 
220 | [20.8. Ident 认证](http://www.postgres.cn/docs/12/auth-ident.html) | [en](https://www.postgresql.org/docs/12/auth-ident.html) | 20 | 5476 | client-auth.sgml | 待认领 |  |  |  | 
221 | [20.9. Peer 认证](http://www.postgres.cn/docs/12/auth-peer.html) | [en](https://www.postgresql.org/docs/12/auth-peer.html) | 11 | 3278 | client-auth.sgml | 待认领 |  |  |  | 
222 | [20.10. LDAP 认证](http://www.postgres.cn/docs/12/auth-ldap.html) | [en](https://www.postgresql.org/docs/12/auth-ldap.html) | 91 | 13051 | client-auth.sgml | 待认领 |  |  |  | 
223 | [20.11. RADIUS 认证](http://www.postgres.cn/docs/12/auth-radius.html) | [en](https://www.postgresql.org/docs/12/auth-radius.html) | 36 | 5786 | client-auth.sgml | 待认领 |  |  |  | 
224 | [20.12. 证书认证](http://www.postgres.cn/docs/12/auth-cert.html) | [en](https://www.postgresql.org/docs/12/auth-cert.html) | 13 | 3698 | client-auth.sgml | 待认领 |  |  |  | 
225 | [20.13. PAM 认证](http://www.postgres.cn/docs/12/auth-pam.html) | [en](https://www.postgresql.org/docs/12/auth-pam.html) | 14 | 3958 | client-auth.sgml | 待认领 |  |  |  | 
226 | [20.14. BSD 认证](http://www.postgres.cn/docs/12/auth-bsd.html) | [en](https://www.postgresql.org/docs/12/auth-bsd.html) | 8 | 3351 | client-auth.sgml | 待认领 |  |  |  | 
227 | [20.15. 认证问题](http://www.postgres.cn/docs/12/client-authentication-problems.html) | [en](https://www.postgresql.org/docs/12/client-authentication-problems.html) | 26 | 3803 | client-auth.sgml | 待认领 |  |  |  | 
228 | [第 21 章 数据库角色](http://www.postgres.cn/docs/12/user-manag.html) | [en](https://www.postgresql.org/docs/12/user-manag.html) | 8 | 4072 | user-manag.sgml | 待认领 |  |  |  | 
229 | [21.1. 数据库角色](http://www.postgres.cn/docs/12/database-roles.html) | [en](https://www.postgresql.org/docs/12/database-roles.html) | 29 | 6275 | user-manag.sgml | 待认领 |  |  |  | 
230 | [21.2. 角色属性](http://www.postgres.cn/docs/12/role-attributes.html) | [en](https://www.postgresql.org/docs/12/role-attributes.html) | 33 | 7974 | user-manag.sgml | 待认领 |  |  |  | 
231 | [21.3. 角色成员关系](http://www.postgres.cn/docs/12/role-membership.html) | [en](https://www.postgresql.org/docs/12/role-membership.html) | 53 | 8061 | user-manag.sgml | 待认领 |  |  |  | 
232 | [21.4. 删除角色](http://www.postgres.cn/docs/12/role-removal.html) | [en](https://www.postgresql.org/docs/12/role-removal.html) | 44 | 5153 | user-manag.sgml | 待认领 |  |  |  | 
233 | [21.5. 默认角色](http://www.postgres.cn/docs/12/default-roles.html) | [en](https://www.postgresql.org/docs/12/default-roles.html) | 24 | 6662 | user-manag.sgml | 待认领 |  |  |  | 
234 | [21.6. 函数和触发器安全性](http://www.postgres.cn/docs/12/perm-functions.html) | [en](https://www.postgresql.org/docs/12/perm-functions.html) | 6 | 3430 | user-manag.sgml | 待认领 |  |  |  | 
235 | [第 22 章 管理数据库](http://www.postgres.cn/docs/12/managing-databases.html) | [en](https://www.postgresql.org/docs/12/managing-databases.html) | 4 | 3340 | manage-ag.sgml | 待认领 |  |  |  | 
236 | [22.1. 概述](http://www.postgres.cn/docs/12/manage-ag-overview.html) | [en](https://www.postgresql.org/docs/12/manage-ag-overview.html) | 14 | 4991 | manage-ag.sgml | 待认领 |  |  |  | 
237 | [22.2. 创建一个数据库](http://www.postgres.cn/docs/12/manage-ag-createdb.html) | [en](https://www.postgresql.org/docs/12/manage-ag-createdb.html) | 39 | 6450 | manage-ag.sgml | 待认领 |  |  |  | 
238 | [22.3. 模板数据库](http://www.postgres.cn/docs/12/manage-ag-templatedbs.html) | [en](https://www.postgresql.org/docs/12/manage-ag-templatedbs.html) | 25 | 7847 | manage-ag.sgml | 待认领 |  |  |  | 
239 | [22.4. 数据库配置](http://www.postgres.cn/docs/12/manage-ag-config.html) | [en](https://www.postgresql.org/docs/12/manage-ag-config.html) | 11 | 3530 | manage-ag.sgml | 待认领 |  |  |  | 
240 | [22.5. 销毁一个数据库](http://www.postgres.cn/docs/12/manage-ag-dropdb.html) | [en](https://www.postgresql.org/docs/12/manage-ag-dropdb.html) | 16 | 3561 | manage-ag.sgml | 待认领 |  |  |  | 
241 | [22.6. 表空间](http://www.postgres.cn/docs/12/manage-ag-tablespaces.html) | [en](https://www.postgresql.org/docs/12/manage-ag-tablespaces.html) | 60 | 9569 | manage-ag.sgml | 待认领 |  |  |  | 
242 | [第 23 章 本地化](http://www.postgres.cn/docs/12/charset.html) | [en](https://www.postgresql.org/docs/12/charset.html) | 10 | 4424 | charset.sgml | 待认领 |  |  |  | 
243 | [23.1. 区域支持](http://www.postgres.cn/docs/12/locale.html) | [en](https://www.postgresql.org/docs/12/locale.html) | 67 | 13393 | charset.sgml | 待认领 |  |  |  | 
244 | [23.2. 排序规则支持](http://www.postgres.cn/docs/12/collation.html) | [en](https://www.postgresql.org/docs/12/collation.html) | 240 | 28863 | charset.sgml | 待认领 |  |  |  | 
245 | [23.3. 字符集支持](http://www.postgres.cn/docs/12/multibyte.html) | [en](https://www.postgresql.org/docs/12/multibyte.html) | 237 | 31641 | charset.sgml | 待认领 |  |  |  | 
246 | [第 24 章 日常数据库维护工作](http://www.postgres.cn/docs/12/maintenance.html) | [en](https://www.postgresql.org/docs/12/maintenance.html) | 14 | 5582 | maintenance.sgml | 待认领 |  |  |  | 
247 | [24.1. 日常清理](http://www.postgres.cn/docs/12/routine-vacuuming.html) | [en](https://www.postgresql.org/docs/12/routine-vacuuming.html) | 207 | 40324 | maintenance.sgml | 待认领 |  |  |  | 
248 | [24.2. 日常重建索引](http://www.postgres.cn/docs/12/routine-reindex.html) | [en](https://www.postgresql.org/docs/12/routine-reindex.html) | 14 | 3887 | maintenance.sgml | 待认领 |  |  |  | 
249 | [24.3. 日志文件维护](http://www.postgres.cn/docs/12/logfile-maintenance.html) | [en](https://www.postgresql.org/docs/12/logfile-maintenance.html) | 27 | 8678 | maintenance.sgml | 待认领 |  |  |  | 
250 | [第 25 章 备份和恢复](http://www.postgres.cn/docs/12/backup.html) | [en](https://www.postgresql.org/docs/12/backup.html) | 8 | 4675 | backup.sgml | 待认领 |  |  |  | 
251 | [25.1. SQL转储](http://www.postgres.cn/docs/12/backup-dump.html) | [en](https://www.postgresql.org/docs/12/backup-dump.html) | 120 | 17357 | backup.sgml | 待认领 |  |  |  | 
252 | [25.2. 文件系统级别备份](http://www.postgres.cn/docs/12/backup-file.html) | [en](https://www.postgresql.org/docs/12/backup-file.html) | 28 | 7535 | backup.sgml | 待认领 |  |  |  | 
253 | [25.3. 连续归档和时间点恢复（PITR）](http://www.postgres.cn/docs/12/continuous-archiving.html) | [en](https://www.postgresql.org/docs/12/continuous-archiving.html) | 340 | 56830 | backup.sgml | 待认领 |  |  |  | 
254 | [第 26 章 高可用、负载均衡和复制](http://www.postgres.cn/docs/12/high-availability.html) | [en](https://www.postgresql.org/docs/12/high-availability.html) | 16 | 8174 | high-availability.sgml | 待认领 |  |  |  | 
255 | [26.1. 不同方案的比较](http://www.postgres.cn/docs/12/different-replication-solutions.html) | [en](https://www.postgresql.org/docs/12/different-replication-solutions.html) | 38 | 15045 | high-availability.sgml | 待认领 |  |  |  | 
256 | [26.2. 日志传送后备服务器](http://www.postgres.cn/docs/12/warm-standby.html) | [en](https://www.postgresql.org/docs/12/warm-standby.html) | 239 | 44673 | high-availability.sgml | 待认领 |  |  |  | 
257 | [26.3. 故障转移](http://www.postgres.cn/docs/12/warm-standby-failover.html) | [en](https://www.postgresql.org/docs/12/warm-standby-failover.html) | 18 | 5998 | high-availability.sgml | 待认领 |  |  |  | 
258 | [26.4. 日志传送的替代方法](http://www.postgres.cn/docs/12/log-shipping-alternative.html) | [en](https://www.postgresql.org/docs/12/log-shipping-alternative.html) | 48 | 10462 | high-availability.sgml | 待认领 |  |  |  | 
259 | [26.5. 热备](http://www.postgres.cn/docs/12/hot-standby.html) | [en](https://www.postgresql.org/docs/12/hot-standby.html) | 236 | 35527 | high-availability.sgml | 待认领 |  |  |  | 
260 | [第 27 章 监控数据库活动](http://www.postgres.cn/docs/12/monitoring.html) | [en](https://www.postgresql.org/docs/12/monitoring.html) | 6 | 5103 | monitoring.sgml | 检查中 | ChenHuajun |  |  | 
261 | [27.1. 标准 Unix 工具](http://www.postgres.cn/docs/12/monitoring-ps.html) | [en](https://www.postgresql.org/docs/12/monitoring-ps.html) | 44 | 6949 | monitoring.sgml | 检查中 | ChenHuajun |  |  | 
262 | [27.2. 统计收集器](http://www.postgres.cn/docs/12/monitoring-stats.html) | [en](https://www.postgresql.org/docs/12/monitoring-stats.html) | 291 | 117237 | monitoring.sgml | 检查中 | ChenHuajun |  |  | 
263 | [27.3. 查看锁](http://www.postgres.cn/docs/12/monitoring-locks.html) | [en](https://www.postgresql.org/docs/12/monitoring-locks.html) | 14 | 3577 | monitoring.sgml | 检查中 | ChenHuajun |  |  | 
264 | [27.4. 进度报告](http://www.postgres.cn/docs/12/progress-reporting.html) | [en](https://www.postgresql.org/docs/12/progress-reporting.html) | 120 | 23637 | monitoring.sgml | 检查中 | ChenHuajun |  |  | 
265 | [27.5. 动态追踪](http://www.postgres.cn/docs/12/dynamic-trace.html) | [en](https://www.postgresql.org/docs/12/dynamic-trace.html) | 110 | 29374 | monitoring.sgml | 检查中 | ChenHuajun|  |  | 
266 | [第 28 章 监控磁盘使用](http://www.postgres.cn/docs/12/diskusage.html) | [en](https://www.postgresql.org/docs/12/diskusage.html) | 4 | 2595 | diskusage.sgml | 待认领 |  |  |  | 
267 | [28.1. 判断磁盘用量](http://www.postgres.cn/docs/12/disk-usage.html) | [en](https://www.postgresql.org/docs/12/disk-usage.html) | 62 | 5708 | diskusage.sgml | 待认领 |  |  |  | 
268 | [28.2. 磁盘满失败](http://www.postgres.cn/docs/12/disk-full.html) | [en](https://www.postgresql.org/docs/12/disk-full.html) | 10 | 3295 | diskusage.sgml | 待认领 |  |  |  | 
269 | [第 29 章 可靠性和预写式日志](http://www.postgres.cn/docs/12/wal.html) | [en](https://www.postgresql.org/docs/12/wal.html) | 4 | 2907 | wal.sgml | 待认领 |  |  |  | 
270 | [29.1. 可靠性](http://www.postgres.cn/docs/12/wal-reliability.html) | [en](https://www.postgresql.org/docs/12/wal-reliability.html) | 44 | 12875 | wal.sgml | 待认领 |  |  |  | 
271 | [29.2. 预写式日志（WAL）](http://www.postgres.cn/docs/12/wal-intro.html) | [en](https://www.postgresql.org/docs/12/wal-intro.html) | 10 | 5112 | wal.sgml | 待认领 |  |  |  | 
272 | [29.3. 异步提交](http://www.postgres.cn/docs/12/wal-async-commit.html) | [en](https://www.postgresql.org/docs/12/wal-async-commit.html) | 22 | 7626 | wal.sgml | 待认领 |  |  |  | 
273 | [29.4. WAL配置](http://www.postgres.cn/docs/12/wal-configuration.html) | [en](https://www.postgresql.org/docs/12/wal-configuration.html) | 45 | 18356 | wal.sgml | 待认领 |  |  |  | 
274 | [29.5. WAL内部](http://www.postgres.cn/docs/12/wal-internals.html) | [en](https://www.postgresql.org/docs/12/wal-internals.html) | 20 | 6463 | wal.sgml | 待认领 |  |  |  | 
275 | [第 30 章 逻辑复制](http://www.postgres.cn/docs/12/logical-replication.html) | [en](https://www.postgresql.org/docs/12/logical-replication.html) | 28 | 6149 | logical-replication.sgml | 待认领 |  |  |  | 
276 | [30.1. 发布](http://www.postgres.cn/docs/12/logical-replication-publication.html) | [en](https://www.postgresql.org/docs/12/logical-replication-publication.html) | 16 | 5431 | logical-replication.sgml | 待认领 |  |  |  | 
277 | [30.2. 订阅](http://www.postgres.cn/docs/12/logical-replication-subscription.html) | [en](https://www.postgresql.org/docs/12/logical-replication-subscription.html) | 39 | 7765 | logical-replication.sgml | 待认领 |  |  |  | 
278 | [30.3. 冲突](http://www.postgres.cn/docs/12/logical-replication-conflicts.html) | [en](https://www.postgresql.org/docs/12/logical-replication-conflicts.html) | 8 | 3631 | logical-replication.sgml | 待认领 |  |  |  | 
279 | [30.4. 限制](http://www.postgres.cn/docs/12/logical-replication-restrictions.html) | [en](https://www.postgresql.org/docs/12/logical-replication-restrictions.html) | 14 | 5008 | logical-replication.sgml | 待认领 |  |  |  | 
280 | [30.5. 架构](http://www.postgres.cn/docs/12/logical-replication-architecture.html) | [en](https://www.postgresql.org/docs/12/logical-replication-architecture.html) | 12 | 4990 | logical-replication.sgml | 待认领 |  |  |  | 
281 | [30.6. 监控](http://www.postgres.cn/docs/12/logical-replication-monitoring.html) | [en](https://www.postgresql.org/docs/12/logical-replication-monitoring.html) | 8 | 3315 | logical-replication.sgml | 待认领 |  |  |  | 
282 | [30.7. 安全性](http://www.postgres.cn/docs/12/logical-replication-security.html) | [en](https://www.postgresql.org/docs/12/logical-replication-security.html) | 16 | 3403 | logical-replication.sgml | 待认领 |  |  |  | 
283 | [30.8. 配置设置](http://www.postgres.cn/docs/12/logical-replication-config.html) | [en](https://www.postgresql.org/docs/12/logical-replication-config.html) | 8 | 3471 | logical-replication.sgml | 待认领 |  |  |  | 
284 | [30.9. 快速设置](http://www.postgres.cn/docs/12/logical-replication-quick-setup.html) | [en](https://www.postgresql.org/docs/12/logical-replication-quick-setup.html) | 25 | 3369 | logical-replication.sgml | 待认领 |  |  |  | 
285 | [第 31 章 即时编译（JIT）](http://www.postgres.cn/docs/12/jit.html) | [en](https://www.postgresql.org/docs/12/jit.html) | 4 | 3825 | jit.sgml | 待认领 |  |  |  | 
286 | [31.1. 什么是JIT编译？](http://www.postgres.cn/docs/12/jit-reason.html) | [en](https://www.postgresql.org/docs/12/jit-reason.html) | 18 | 6226 | jit.sgml | 待认领 |  |  |  | 
287 | [31.2. 什么时候会用JIT？](http://www.postgres.cn/docs/12/jit-decision.html) | [en](https://www.postgresql.org/docs/12/jit-decision.html) | 39 | 7103 | jit.sgml | 待认领 |  |  |  | 
288 | [31.3. 配置](http://www.postgres.cn/docs/12/jit-configuration.html) | [en](https://www.postgresql.org/docs/12/jit-configuration.html) | 8 | 3493 | jit.sgml | 待认领 |  |  |  | 
289 | [31.4. 可扩展性](http://www.postgres.cn/docs/12/jit-extensibility.html) | [en](https://www.postgresql.org/docs/12/jit-extensibility.html) | 24 | 5686 | jit.sgml | 待认领 |  |  |  | 
290 | [第 32 章 回归测试](http://www.postgres.cn/docs/12/regress.html) | [en](https://www.postgresql.org/docs/12/regress.html) | 4 | 4673 | regress.sgml | 完成 | ChenHuajun |  | ChenHuajun | #319
291 | [32.1. 运行测试](http://www.postgres.cn/docs/12/regress-run.html) | [en](https://www.postgresql.org/docs/12/regress-run.html) | 150 | 17310 | regress.sgml | 完成 | ChenHuajun |  | ChenHuajun | #319
292 | [32.2. 测试评估](http://www.postgres.cn/docs/12/regress-evaluation.html) | [en](https://www.postgresql.org/docs/12/regress-evaluation.html) | 52 | 12977 | regress.sgml | 完成 | ChenHuajun |  | ChenHuajun | #319
293 | [32.3. 变体比较文件](http://www.postgres.cn/docs/12/regress-variant.html) | [en](https://www.postgresql.org/docs/12/regress-variant.html) | 27 | 6502 | regress.sgml | 完成 | ChenHuajun |  | ChenHuajun | #319
294 | [32.4. TAP 测试](http://www.postgres.cn/docs/12/regress-tap.html) | [en](https://www.postgresql.org/docs/12/regress-tap.html) | 25 | 4343 | regress.sgml | 完成 | ChenHuajun |  | ChenHuajun | #319
295 | [32.5. 测试覆盖检查](http://www.postgres.cn/docs/12/regress-coverage.html) | [en](https://www.postgresql.org/docs/12/regress-coverage.html) | 25 | 3562 | regress.sgml | 完成 | ChenHuajun |  | ChenHuajun | #319
296 | [部分 IV. 客户端接口](http://www.postgres.cn/docs/12/client-interfaces.html) | [en](https://www.postgresql.org/docs/12/client-interfaces.html) | 4 | 16113 | postgres.sgml | 待认领 |  |  |  | 
297 | [第 33 章 libpq - C 库](http://www.postgres.cn/docs/12/libpq.html) | [en](https://www.postgresql.org/docs/12/libpq.html) | 10 | 8596 | libpq.sgml | 待认领 |  |  |  | 
298 | [33.1. 数据库连接控制函数](http://www.postgres.cn/docs/12/libpq-connect.html) | [en](https://www.postgresql.org/docs/12/libpq-connect.html) | 450 | 60377 | libpq.sgml | 待认领 |  |  |  | 
299 | [33.2. 连接状态函数](http://www.postgres.cn/docs/12/libpq-status.html) | [en](https://www.postgresql.org/docs/12/libpq-status.html) | 303 | 25034 | libpq.sgml | 待认领 |  |  |  | 
300 | [33.3. 命令执行函数](http://www.postgres.cn/docs/12/libpq-exec.html) | [en](https://www.postgresql.org/docs/12/libpq-exec.html) | 635 | 67206 | libpq.sgml | 待认领 |  |  |  | 
301 | [33.4. 异步命令处理](http://www.postgres.cn/docs/12/libpq-async.html) | [en](https://www.postgresql.org/docs/12/libpq-async.html) | 199 | 20367 | libpq.sgml | 待认领 |  |  |  | 
302 | [33.5. 一行一行地检索查询结果](http://www.postgres.cn/docs/12/libpq-single-row-mode.html) | [en](https://www.postgresql.org/docs/12/libpq-single-row-mode.html) | 21 | 5899 | libpq.sgml | 待认领 |  |  |  | 
303 | [33.6. 取消进行中的查询](http://www.postgres.cn/docs/12/libpq-cancel.html) | [en](https://www.postgresql.org/docs/12/libpq-cancel.html) | 55 | 7459 | libpq.sgml | 待认领 |  |  |  | 
304 | [33.7. 快速路径接口](http://www.postgres.cn/docs/12/libpq-fastpath.html) | [en](https://www.postgresql.org/docs/12/libpq-fastpath.html) | 34 | 5838 | libpq.sgml | 待认领 |  |  |  | 
305 | [33.8. 异步提示](http://www.postgres.cn/docs/12/libpq-notify.html) | [en](https://www.postgresql.org/docs/12/libpq-notify.html) | 27 | 6245 | libpq.sgml | 待认领 |  |  |  | 
306 | [33.9. COPY命令相关的函数](http://www.postgres.cn/docs/12/libpq-copy.html) | [en](https://www.postgresql.org/docs/12/libpq-copy.html) | 154 | 22159 | libpq.sgml | 待认领 |  |  |  | 
307 | [33.10. 控制函数](http://www.postgres.cn/docs/12/libpq-control.html) | [en](https://www.postgresql.org/docs/12/libpq-control.html) | 86 | 8590 | libpq.sgml | 待认领 |  |  |  | 
308 | [33.11. 杂项函数](http://www.postgres.cn/docs/12/libpq-misc.html) | [en](https://www.postgresql.org/docs/12/libpq-misc.html) | 140 | 16548 | libpq.sgml | 待认领 |  |  |  | 
309 | [33.12. 通知处理](http://www.postgres.cn/docs/12/libpq-notice-processing.html) | [en](https://www.postgresql.org/docs/12/libpq-notice-processing.html) | 48 | 6115 | libpq.sgml | 待认领 |  |  |  | 
310 | [33.13. 事件系统](http://www.postgres.cn/docs/12/libpq-events.html) | [en](https://www.postgresql.org/docs/12/libpq-events.html) | 293 | 22946 | libpq.sgml | 待认领 |  |  |  | 
311 | [33.14. 环境变量](http://www.postgres.cn/docs/12/libpq-envars.html) | [en](https://www.postgresql.org/docs/12/libpq-envars.html) | 106 | 12090 | libpq.sgml | 待认领 |  |  |  | 
312 | [33.15. 口令文件](http://www.postgres.cn/docs/12/libpq-pgpass.html) | [en](https://www.postgresql.org/docs/12/libpq-pgpass.html) | 12 | 5018 | libpq.sgml | 待认领 |  |  |  | 
313 | [33.16. 连接服务文件](http://www.postgres.cn/docs/12/libpq-pgservice.html) | [en](https://www.postgresql.org/docs/12/libpq-pgservice.html) | 16 | 3819 | libpq.sgml | 待认领 |  |  |  | 
314 | [33.17. 连接参数的 LDAP 查找](http://www.postgres.cn/docs/12/libpq-ldap.html) | [en](https://www.postgresql.org/docs/12/libpq-ldap.html) | 50 | 5584 | libpq.sgml | 待认领 |  |  |  | 
315 | [33.18. SSL 支持](http://www.postgres.cn/docs/12/libpq-ssl.html) | [en](https://www.postgresql.org/docs/12/libpq-ssl.html) | 87 | 20120 | libpq.sgml | 待认领 |  |  |  | 
316 | [33.19. 在线程化程序中的行为](http://www.postgres.cn/docs/12/libpq-threading.html) | [en](https://www.postgresql.org/docs/12/libpq-threading.html) | 24 | 5344 | libpq.sgml | 待认领 |  |  |  | 
317 | [33.20. 编译 libpq 程序](http://www.postgres.cn/docs/12/libpq-build.html) | [en](https://www.postgresql.org/docs/12/libpq-build.html) | 78 | 6849 | libpq.sgml | 待认领 |  |  |  | 
318 | [33.21. 例子程序](http://www.postgres.cn/docs/12/libpq-example.html) | [en](https://www.postgresql.org/docs/12/libpq-example.html) | 508 | 17131 | libpq.sgml | 待认领 |  |  |  | 
319 | [第 34 章 大对象](http://www.postgres.cn/docs/12/largeobjects.html) | [en](https://www.postgresql.org/docs/12/largeobjects.html) | 6 | 4779 | lobj.sgml | 待认领 |  |  |  | 
320 | [34.1. 简介](http://www.postgres.cn/docs/12/lo-intro.html) | [en](https://www.postgresql.org/docs/12/lo-intro.html) | 6 | 3528 | lobj.sgml | 待认领 |  |  |  | 
321 | [34.2. 实现特性](http://www.postgres.cn/docs/12/lo-implementation.html) | [en](https://www.postgresql.org/docs/12/lo-implementation.html) | 8 | 3858 | lobj.sgml | 待认领 |  |  |  | 
322 | [34.3. 客户端接口](http://www.postgres.cn/docs/12/lo-interfaces.html) | [en](https://www.postgresql.org/docs/12/lo-interfaces.html) | 165 | 20328 | lobj.sgml | 待认领 |  |  |  | 
323 | [34.4. 服务器端函数](http://www.postgres.cn/docs/12/lo-funcs.html) | [en](https://www.postgresql.org/docs/12/lo-funcs.html) | 59 | 7960 | lobj.sgml | 待认领 |  |  |  | 
324 | [34.5. 例子程序](http://www.postgres.cn/docs/12/lo-examplesect.html) | [en](https://www.postgresql.org/docs/12/lo-examplesect.html) | 278 | 9542 | lobj.sgml | 待认领 |  |  |  | 
325 | [第 35 章 ECPG - C 中的嵌入式 SQL](http://www.postgres.cn/docs/12/ecpg.html) | [en](https://www.postgresql.org/docs/12/ecpg.html) | 6 | 12419 | ecpg.sgml | 待认领 |  |  |  | 
326 | [35.1. 概念](http://www.postgres.cn/docs/12/ecpg-concept.html) | [en](https://www.postgresql.org/docs/12/ecpg-concept.html) | 17 | 4888 | ecpg.sgml | 待认领 |  |  |  | 
327 | [35.2. 管理数据库连接](http://www.postgres.cn/docs/12/ecpg-connect.html) | [en](https://www.postgresql.org/docs/12/ecpg-connect.html) | 151 | 12935 | ecpg.sgml | 待认领 |  |  |  | 
328 | [35.3. 运行 SQL 命令](http://www.postgres.cn/docs/12/ecpg-commands.html) | [en](https://www.postgresql.org/docs/12/ecpg-commands.html) | 120 | 10740 | ecpg.sgml | 待认领 |  |  |  | 
329 | [35.4. 使用主变量](http://www.postgres.cn/docs/12/ecpg-variables.html) | [en](https://www.postgresql.org/docs/12/ecpg-variables.html) | 625 | 41228 | ecpg.sgml | 待认领 |  |  |  | 
330 | [35.5. 动态 SQL](http://www.postgres.cn/docs/12/ecpg-dynamic.html) | [en](https://www.postgresql.org/docs/12/ecpg-dynamic.html) | 77 | 6859 | ecpg.sgml | 待认领 |  |  |  | 
331 | [35.6. pgtypes 库](http://www.postgres.cn/docs/12/ecpg-pgtypes.html) | [en](https://www.postgresql.org/docs/12/ecpg-pgtypes.html) | 520 | 55436 | ecpg.sgml | 待认领 |  |  |  | 
332 | [35.7. 使用描述符区域](http://www.postgres.cn/docs/12/ecpg-descriptors.html) | [en](https://www.postgresql.org/docs/12/ecpg-descriptors.html) | 592 | 35030 | ecpg.sgml | 待认领 |  |  |  | 
333 | [35.8. 错误处理](http://www.postgres.cn/docs/12/ecpg-errors.html) | [en](https://www.postgresql.org/docs/12/ecpg-errors.html) | 259 | 25886 | ecpg.sgml | 待认领 |  |  |  | 
334 | [35.9. 预处理器指令](http://www.postgres.cn/docs/12/ecpg-preproc.html) | [en](https://www.postgresql.org/docs/12/ecpg-preproc.html) | 80 | 9353 | ecpg.sgml | 待认领 |  |  |  | 
335 | [35.10. 处理嵌入式 SQL 程序](http://www.postgres.cn/docs/12/ecpg-process.html) | [en](https://www.postgresql.org/docs/12/ecpg-process.html) | 37 | 5373 | ecpg.sgml | 待认领 |  |  |  | 
336 | [35.11. 库函数](http://www.postgres.cn/docs/12/ecpg-library.html) | [en](https://www.postgresql.org/docs/12/ecpg-library.html) | 19 | 5484 | ecpg.sgml | 待认领 |  |  |  | 
337 | [35.12. 大对象](http://www.postgres.cn/docs/12/ecpg-lo.html) | [en](https://www.postgresql.org/docs/12/ecpg-lo.html) | 87 | 5597 | ecpg.sgml | 待认领 |  |  |  | 
338 | [35.13. C++ 应用](http://www.postgres.cn/docs/12/ecpg-cpp.html) | [en](https://www.postgresql.org/docs/12/ecpg-cpp.html) | 175 | 9638 | ecpg.sgml | 待认领 |  |  |  | 
339 | [35.14. 嵌入式 SQL 命令](http://www.postgres.cn/docs/12/ecpg-sql-commands.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-commands.html) | 4 | 5401 | ecpg.sgml | 待认领 |  |  |  | 
340 | [ALLOCATE DESCRIPTOR](http://www.postgres.cn/docs/12/ecpg-sql-allocate-descriptor.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-allocate-descriptor.html) | 14 | 3833 | ecpg.sgml | 待认领 |  |  |  | 
341 | [CONNECT](http://www.postgres.cn/docs/12/ecpg-sql-connect.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-connect.html) | 98 | 9360 | ecpg.sgml | 待认领 |  |  |  | 
342 | [DEALLOCATE DESCRIPTOR](http://www.postgres.cn/docs/12/ecpg-sql-deallocate-descriptor.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-deallocate-descriptor.html) | 12 | 3605 | ecpg.sgml | 待认领 |  |  |  | 
343 | [DECLARE](http://www.postgres.cn/docs/12/ecpg-sql-declare.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-declare.html) | 30 | 5422 | ecpg.sgml | 待认领 |  |  |  | 
344 | [DESCRIBE](http://www.postgres.cn/docs/12/ecpg-sql-describe.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-describe.html) | 22 | 4430 | ecpg.sgml | 待认领 |  |  |  | 
345 | [DISCONNECT](http://www.postgres.cn/docs/12/ecpg-sql-disconnect.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-disconnect.html) | 34 | 4556 | ecpg.sgml | 待认领 |  |  |  | 
346 | [EXECUTE IMMEDIATE](http://www.postgres.cn/docs/12/ecpg-sql-execute-immediate.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-execute-immediate.html) | 16 | 3548 | ecpg.sgml | 待认领 |  |  |  | 
347 | [GET DESCRIPTOR](http://www.postgres.cn/docs/12/ecpg-sql-get-descriptor.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-get-descriptor.html) | 85 | 7408 | ecpg.sgml | 待认领 |  |  |  | 
348 | [OPEN](http://www.postgres.cn/docs/12/ecpg-sql-open.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-open.html) | 21 | 4407 | ecpg.sgml | 待认领 |  |  |  | 
349 | [PREPARE](http://www.postgres.cn/docs/12/ecpg-sql-prepare.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-prepare.html) | 19 | 4071 | ecpg.sgml | 待认领 |  |  |  | 
350 | [SET AUTOCOMMIT](http://www.postgres.cn/docs/12/ecpg-sql-set-autocommit.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-set-autocommit.html) | 8 | 2983 | ecpg.sgml | 待认领 |  |  |  | 
351 | [SET CONNECTION](http://www.postgres.cn/docs/12/ecpg-sql-set-connection.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-set-connection.html) | 15 | 3757 | ecpg.sgml | 待认领 |  |  |  | 
352 | [SET DESCRIPTOR](http://www.postgres.cn/docs/12/ecpg-sql-set-descriptor.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-set-descriptor.html) | 27 | 5385 | ecpg.sgml | 待认领 |  |  |  | 
353 | [TYPE](http://www.postgres.cn/docs/12/ecpg-sql-type.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-type.html) | 84 | 4842 | ecpg.sgml | 待认领 |  |  |  | 
354 | [VAR](http://www.postgres.cn/docs/12/ecpg-sql-var.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-var.html) | 17 | 3282 | ecpg.sgml | 待认领 |  |  |  | 
355 | [WHENEVER](http://www.postgres.cn/docs/12/ecpg-sql-whenever.html) | [en](https://www.postgresql.org/docs/12/ecpg-sql-whenever.html) | 52 | 4433 | ecpg.sgml | 待认领 |  |  |  | 
356 | [35.15. Informix兼容模式](http://www.postgres.cn/docs/12/ecpg-informix-compat.html) | [en](https://www.postgresql.org/docs/12/ecpg-informix-compat.html) | 629 | 51612 | ecpg.sgml | 待认领 |  |  |  | 
357 | [35.16. 内部](http://www.postgres.cn/docs/12/ecpg-develop.html) | [en](https://www.postgresql.org/docs/12/ecpg-develop.html) | 92 | 7744 | ecpg.sgml | 待认领 |  |  |  | 
358 | [第 36 章 信息模式](http://www.postgres.cn/docs/12/information-schema.html) | [en](https://www.postgresql.org/docs/12/information-schema.html) | 11 | 12633 | information_schema.sgml | 待认领 |  |  |  | 
359 | [36.1. 模式](http://www.postgres.cn/docs/12/infoschema-schema.html) | [en](https://www.postgresql.org/docs/12/infoschema-schema.html) | 6 | 2912 | information_schema.sgml | 待认领 |  |  |  | 
360 | [36.2. 数据类型](http://www.postgres.cn/docs/12/infoschema-datatypes.html) | [en](https://www.postgresql.org/docs/12/infoschema-datatypes.html) | 20 | 4013 | information_schema.sgml | 待认领 |  |  |  | 
361 | [36.3. information_schema_catalog_name](http://www.postgres.cn/docs/12/infoschema-information-schema-catalog-name.html) | [en](https://www.postgresql.org/docs/12/infoschema-information-schema-catalog-name.html) | 4 | 3395 | information_schema.sgml | 待认领 |  |  |  | 
362 | [36.4. administrable_role_authorizations](http://www.postgres.cn/docs/12/infoschema-administrable-role-authorizations.html) | [en](https://www.postgresql.org/docs/12/infoschema-administrable-role-authorizations.html) | 6 | 3784 | information_schema.sgml | 待认领 |  |  |  | 
363 | [36.5. applicable_roles](http://www.postgres.cn/docs/12/infoschema-applicable-roles.html) | [en](https://www.postgresql.org/docs/12/infoschema-applicable-roles.html) | 10 | 4042 | information_schema.sgml | 待认领 |  |  |  | 
364 | [36.6. attributes](http://www.postgres.cn/docs/12/infoschema-attributes.html) | [en](https://www.postgresql.org/docs/12/infoschema-attributes.html) | 41 | 11929 | information_schema.sgml | 待认领 |  |  |  | 
365 | [36.7. character_sets](http://www.postgres.cn/docs/12/infoschema-character-sets.html) | [en](https://www.postgresql.org/docs/12/infoschema-character-sets.html) | 17 | 6852 | information_schema.sgml | 待认领 |  |  |  | 
366 | [36.8. check_constraint_routine_usage](http://www.postgres.cn/docs/12/infoschema-check-constraint-routine-usage.html) | [en](https://www.postgresql.org/docs/12/infoschema-check-constraint-routine-usage.html) | 6 | 4326 | information_schema.sgml | 待认领 |  |  |  | 
367 | [36.9. check_constraints](http://www.postgres.cn/docs/12/infoschema-check-constraints.html) | [en](https://www.postgresql.org/docs/12/infoschema-check-constraints.html) | 4 | 3847 | information_schema.sgml | 待认领 |  |  |  | 
368 | [36.10. collations](http://www.postgres.cn/docs/12/infoschema-collations.html) | [en](https://www.postgresql.org/docs/12/infoschema-collations.html) | 7 | 3873 | information_schema.sgml | 待认领 |  |  |  | 
369 | [36.11. collation_character_set_applicability](http://www.postgres.cn/docs/12/infoschema-collation-character-set-applicab.html) | [en](https://www.postgresql.org/docs/12/infoschema-collation-character-set-applicab.html) | 4 | 4425 | information_schema.sgml | 待认领 |  |  |  | 
370 | [36.12. column_column_usage](http://www.postgres.cn/docs/12/infoschema-column-column-usage.html) | [en](https://www.postgresql.org/docs/12/infoschema-column-column-usage.html) | 4 | 4003 | information_schema.sgml | 待认领 |  |  |  | 
371 | [36.13. column_domain_usage](http://www.postgres.cn/docs/12/infoschema-column-domain-usage.html) | [en](https://www.postgresql.org/docs/12/infoschema-column-domain-usage.html) | 4 | 4142 | information_schema.sgml | 待认领 |  |  |  | 
372 | [36.14. column_options](http://www.postgres.cn/docs/12/infoschema-column-options.html) | [en](https://www.postgresql.org/docs/12/infoschema-column-options.html) | 4 | 4008 | information_schema.sgml | 待认领 |  |  |  | 
373 | [36.15. column_privileges](http://www.postgres.cn/docs/12/infoschema-column-privileges.html) | [en](https://www.postgresql.org/docs/12/infoschema-column-privileges.html) | 12 | 4916 | information_schema.sgml | 待认领 |  |  |  | 
374 | [36.16. column_udt_usage](http://www.postgres.cn/docs/12/infoschema-column-udt-usage.html) | [en](https://www.postgresql.org/docs/12/infoschema-column-udt-usage.html) | 10 | 4473 | information_schema.sgml | 待认领 |  |  |  | 
375 | [36.17. columns](http://www.postgres.cn/docs/12/infoschema-columns.html) | [en](https://www.postgresql.org/docs/12/infoschema-columns.html) | 66 | 16551 | information_schema.sgml | 待认领 |  |  |  | 
376 | [36.18. constraint_column_usage](http://www.postgres.cn/docs/12/infoschema-constraint-column-usage.html) | [en](https://www.postgresql.org/docs/12/infoschema-constraint-column-usage.html) | 12 | 4593 | information_schema.sgml | 待认领 |  |  |  | 
377 | [36.19. constraint_table_usage](http://www.postgres.cn/docs/12/infoschema-constraint-table-usage.html) | [en](https://www.postgresql.org/docs/12/infoschema-constraint-table-usage.html) | 8 | 4480 | information_schema.sgml | 待认领 |  |  |  | 
378 | [36.20. data_type_privileges](http://www.postgres.cn/docs/12/infoschema-data-type-privileges.html) | [en](https://www.postgresql.org/docs/12/infoschema-data-type-privileges.html) | 8 | 4894 | information_schema.sgml | 待认领 |  |  |  | 
379 | [36.21. domain_constraints](http://www.postgres.cn/docs/12/infoschema-domain-constraints.html) | [en](https://www.postgresql.org/docs/12/infoschema-domain-constraints.html) | 4 | 4565 | information_schema.sgml | 待认领 |  |  |  | 
380 | [36.22. domain_udt_usage](http://www.postgres.cn/docs/12/infoschema-domain-udt-usage.html) | [en](https://www.postgresql.org/docs/12/infoschema-domain-udt-usage.html) | 4 | 4102 | information_schema.sgml | 待认领 |  |  |  | 
381 | [36.23. domains](http://www.postgres.cn/docs/12/infoschema-domains.html) | [en](https://www.postgresql.org/docs/12/infoschema-domains.html) | 32 | 10514 | information_schema.sgml | 待认领 |  |  |  | 
382 | [36.24. element_types](http://www.postgres.cn/docs/12/infoschema-element-types.html) | [en](https://www.postgresql.org/docs/12/infoschema-element-types.html) | 39 | 10641 | information_schema.sgml | 待认领 |  |  |  | 
383 | [36.25. enabled_roles](http://www.postgres.cn/docs/12/infoschema-enabled-roles.html) | [en](https://www.postgresql.org/docs/12/infoschema-enabled-roles.html) | 8 | 4005 | information_schema.sgml | 待认领 |  |  |  | 
384 | [36.26. foreign_data_wrapper_options](http://www.postgres.cn/docs/12/infoschema-foreign-data-wrapper-options.html) | [en](https://www.postgresql.org/docs/12/infoschema-foreign-data-wrapper-options.html) | 4 | 3900 | information_schema.sgml | 待认领 |  |  |  | 
385 | [36.27. foreign_data_wrappers](http://www.postgres.cn/docs/12/infoschema-foreign-data-wrappers.html) | [en](https://www.postgresql.org/docs/12/infoschema-foreign-data-wrappers.html) | 4 | 4190 | information_schema.sgml | 待认领 |  |  |  | 
386 | [36.28. foreign_server_options](http://www.postgres.cn/docs/12/infoschema-foreign-server-options.html) | [en](https://www.postgresql.org/docs/12/infoschema-foreign-server-options.html) | 4 | 3840 | information_schema.sgml | 待认领 |  |  |  | 
387 | [36.29. foreign_servers](http://www.postgres.cn/docs/12/infoschema-foreign-servers.html) | [en](https://www.postgresql.org/docs/12/infoschema-foreign-servers.html) | 4 | 4522 | information_schema.sgml | 待认领 |  |  |  | 
388 | [36.30. foreign_table_options](http://www.postgres.cn/docs/12/infoschema-foreign-table-options.html) | [en](https://www.postgresql.org/docs/12/infoschema-foreign-table-options.html) | 4 | 3917 | information_schema.sgml | 待认领 |  |  |  | 
389 | [36.31. foreign_tables](http://www.postgres.cn/docs/12/infoschema-foreign-tables.html) | [en](https://www.postgresql.org/docs/12/infoschema-foreign-tables.html) | 4 | 3994 | information_schema.sgml | 待认领 |  |  |  | 
390 | [36.32. key_column_usage](http://www.postgres.cn/docs/12/infoschema-key-column-usage.html) | [en](https://www.postgresql.org/docs/12/infoschema-key-column-usage.html) | 4 | 4759 | information_schema.sgml | 待认领 |  |  |  | 
391 | [36.33. parameters](http://www.postgres.cn/docs/12/infoschema-parameters.html) | [en](https://www.postgresql.org/docs/12/infoschema-parameters.html) | 22 | 10629 | information_schema.sgml | 待认领 |  |  |  | 
392 | [36.34. referential_constraints](http://www.postgres.cn/docs/12/infoschema-referential-constraints.html) | [en](https://www.postgresql.org/docs/12/infoschema-referential-constraints.html) | 23 | 5440 | information_schema.sgml | 待认领 |  |  |  | 
393 | [36.35. role_column_grants](http://www.postgres.cn/docs/12/infoschema-role-column-grants.html) | [en](https://www.postgresql.org/docs/12/infoschema-role-column-grants.html) | 8 | 4905 | information_schema.sgml | 待认领 |  |  |  | 
394 | [36.36. role_routine_grants](http://www.postgres.cn/docs/12/infoschema-role-routine-grants.html) | [en](https://www.postgresql.org/docs/12/infoschema-role-routine-grants.html) | 6 | 5301 | information_schema.sgml | 待认领 |  |  |  | 
395 | [36.37. role_table_grants](http://www.postgres.cn/docs/12/infoschema-role-table-grants.html) | [en](https://www.postgresql.org/docs/12/infoschema-role-table-grants.html) | 11 | 5350 | information_schema.sgml | 待认领 |  |  |  | 
396 | [36.38. role_udt_grants](http://www.postgres.cn/docs/12/infoschema-role-udt-grants.html) | [en](https://www.postgresql.org/docs/12/infoschema-role-udt-grants.html) | 4 | 4733 | information_schema.sgml | 待认领 |  |  |  | 
397 | [36.39. role_usage_grants](http://www.postgres.cn/docs/12/infoschema-role-usage-grants.html) | [en](https://www.postgresql.org/docs/12/infoschema-role-usage-grants.html) | 4 | 4963 | information_schema.sgml | 待认领 |  |  |  | 
398 | [36.40. routine_privileges](http://www.postgres.cn/docs/12/infoschema-routine-privileges.html) | [en](https://www.postgresql.org/docs/12/infoschema-routine-privileges.html) | 6 | 4989 | information_schema.sgml | 待认领 |  |  |  | 
399 | [36.41. routines](http://www.postgres.cn/docs/12/infoschema-routines.html) | [en](https://www.postgresql.org/docs/12/infoschema-routines.html) | 38 | 22098 | information_schema.sgml | 待认领 |  |  |  | 
400 | [36.42. schemata](http://www.postgres.cn/docs/12/infoschema-schemata.html) | [en](https://www.postgresql.org/docs/12/infoschema-schemata.html) | 4 | 4225 | information_schema.sgml | 待认领 |  |  |  | 
401 | [36.43. sequences](http://www.postgres.cn/docs/12/infoschema-sequences.html) | [en](https://www.postgresql.org/docs/12/infoschema-sequences.html) | 14 | 5632 | information_schema.sgml | 待认领 |  |  |  | 
402 | [36.44. sql_features](http://www.postgres.cn/docs/12/infoschema-sql-features.html) | [en](https://www.postgresql.org/docs/12/infoschema-sql-features.html) | 8 | 4701 | information_schema.sgml | 待认领 |  |  |  | 
403 | [36.45. sql_implementation_info](http://www.postgres.cn/docs/12/infoschema-sql-implementation-info.html) | [en](https://www.postgresql.org/docs/12/infoschema-sql-implementation-info.html) | 8 | 4286 | information_schema.sgml | 待认领 |  |  |  | 
404 | [36.46. sql_languages](http://www.postgres.cn/docs/12/infoschema-sql-languages.html) | [en](https://www.postgresql.org/docs/12/infoschema-sql-languages.html) | 16 | 4948 | information_schema.sgml | 待认领 |  |  |  | 
405 | [36.47. sql_packages](http://www.postgres.cn/docs/12/infoschema-sql-packages.html) | [en](https://www.postgresql.org/docs/12/infoschema-sql-packages.html) | 8 | 4131 | information_schema.sgml | 待认领 |  |  |  | 
406 | [36.48. sql_parts](http://www.postgres.cn/docs/12/infoschema-sql-parts.html) | [en](https://www.postgresql.org/docs/12/infoschema-sql-parts.html) | 8 | 4017 | information_schema.sgml | 待认领 |  |  |  | 
407 | [36.49. sql_sizing](http://www.postgres.cn/docs/12/infoschema-sql-sizing.html) | [en](https://www.postgresql.org/docs/12/infoschema-sql-sizing.html) | 6 | 3959 | information_schema.sgml | 待认领 |  |  |  | 
408 | [36.50. sql_sizing_profiles](http://www.postgres.cn/docs/12/infoschema-sql-sizing-profiles.html) | [en](https://www.postgresql.org/docs/12/infoschema-sql-sizing-profiles.html) | 6 | 4088 | information_schema.sgml | 待认领 |  |  |  | 
409 | [36.51. table_constraints](http://www.postgres.cn/docs/12/infoschema-table-constraints.html) | [en](https://www.postgresql.org/docs/12/infoschema-table-constraints.html) | 7 | 5143 | information_schema.sgml | 待认领 |  |  |  | 
410 | [36.52. table_privileges](http://www.postgres.cn/docs/12/infoschema-table-privileges.html) | [en](https://www.postgresql.org/docs/12/infoschema-table-privileges.html) | 11 | 5072 | information_schema.sgml | 待认领 |  |  |  | 
411 | [36.53. tables](http://www.postgres.cn/docs/12/infoschema-tables.html) | [en](https://www.postgresql.org/docs/12/infoschema-tables.html) | 14 | 5745 | information_schema.sgml | 待认领 |  |  |  | 
412 | [36.54. transforms](http://www.postgres.cn/docs/12/infoschema-transforms.html) | [en](https://www.postgresql.org/docs/12/infoschema-transforms.html) | 14 | 5041 | information_schema.sgml | 待认领 |  |  |  | 
413 | [36.55. triggered_update_columns](http://www.postgres.cn/docs/12/infoschema-triggered-update-columns.html) | [en](https://www.postgresql.org/docs/12/infoschema-triggered-update-columns.html) | 6 | 4438 | information_schema.sgml | 待认领 |  |  |  | 
414 | [36.56. triggers](http://www.postgres.cn/docs/12/infoschema-triggers.html) | [en](https://www.postgresql.org/docs/12/infoschema-triggers.html) | 40 | 9518 | information_schema.sgml | 待认领 |  |  |  | 
415 | [36.57. udt_privileges](http://www.postgres.cn/docs/12/infoschema-udt-privileges.html) | [en](https://www.postgresql.org/docs/12/infoschema-udt-privileges.html) | 8 | 4586 | information_schema.sgml | 待认领 |  |  |  | 
416 | [36.58. usage_privileges](http://www.postgres.cn/docs/12/infoschema-usage-privileges.html) | [en](https://www.postgresql.org/docs/12/infoschema-usage-privileges.html) | 8 | 5422 | information_schema.sgml | 待认领 |  |  |  | 
417 | [36.59. user_defined_types](http://www.postgres.cn/docs/12/infoschema-user-defined-types.html) | [en](https://www.postgresql.org/docs/12/infoschema-user-defined-types.html) | 8 | 9501 | information_schema.sgml | 待认领 |  |  |  | 
418 | [36.60. user_mapping_options](http://www.postgres.cn/docs/12/infoschema-user-mapping-options.html) | [en](https://www.postgresql.org/docs/12/infoschema-user-mapping-options.html) | 4 | 4331 | information_schema.sgml | 待认领 |  |  |  | 
419 | [36.61. user_mappings](http://www.postgres.cn/docs/12/infoschema-user-mappings.html) | [en](https://www.postgresql.org/docs/12/infoschema-user-mappings.html) | 4 | 3786 | information_schema.sgml | 待认领 |  |  |  | 
420 | [36.62. view_column_usage](http://www.postgres.cn/docs/12/infoschema-view-column-usage.html) | [en](https://www.postgresql.org/docs/12/infoschema-view-column-usage.html) | 12 | 4520 | information_schema.sgml | 待认领 |  |  |  | 
421 | [36.63. view_routine_usage](http://www.postgres.cn/docs/12/infoschema-view-routine-usage.html) | [en](https://www.postgresql.org/docs/12/infoschema-view-routine-usage.html) | 6 | 4364 | information_schema.sgml | 待认领 |  |  |  | 
422 | [36.64. view_table_usage](http://www.postgres.cn/docs/12/infoschema-view-table-usage.html) | [en](https://www.postgresql.org/docs/12/infoschema-view-table-usage.html) | 12 | 4291 | information_schema.sgml | 待认领 |  |  |  | 
423 | [36.65. views](http://www.postgres.cn/docs/12/infoschema-views.html) | [en](https://www.postgresql.org/docs/12/infoschema-views.html) | 21 | 5668 | information_schema.sgml | 待认领 |  |  |  | 
424 | [部分 V. 服务器编程](http://www.postgres.cn/docs/12/server-programming.html) | [en](https://www.postgresql.org/docs/12/server-programming.html) | 4 | 13775 | postgres.sgml | 待认领 |  |  |  | 
425 | [第 37 章 扩展 SQL](http://www.postgres.cn/docs/12/extend.html) | [en](https://www.postgresql.org/docs/12/extend.html) | 19 | 12652 | extend.sgml | 待认领 |  |  |  | 
426 | [37.1. 扩展性如何工作](http://www.postgres.cn/docs/12/extend-how.html) | [en](https://www.postgresql.org/docs/12/extend-how.html) | 6 | 4145 | extend.sgml | 待认领 |  |  |  | 
427 | [37.2. PostgreSQL类型系统](http://www.postgres.cn/docs/12/extend-type-system.html) | [en](https://www.postgresql.org/docs/12/extend-type-system.html) | 32 | 11931 | extend.sgml | 待认领 |  |  |  | 
428 | [37.3. 用户定义的函数](http://www.postgres.cn/docs/12/xfunc.html) | [en](https://www.postgresql.org/docs/12/xfunc.html) | 22 | 4543 | xfunc.sgml | 待认领 |  |  |  | 
429 | [37.4. 用户定义的过程](http://www.postgres.cn/docs/12/xproc.html) | [en](https://www.postgresql.org/docs/12/xproc.html) | 8 | 3629 | xfunc.sgml | 待认领 |  |  |  | 
430 | [37.5. 查询语言（SQL）函数](http://www.postgres.cn/docs/12/xfunc-sql.html) | [en](https://www.postgresql.org/docs/12/xfunc-sql.html) | 803 | 47127 | xfunc.sgml | 待认领 |  |  |  | 
431 | [37.6. 函数重载](http://www.postgres.cn/docs/12/xfunc-overload.html) | [en](https://www.postgresql.org/docs/12/xfunc-overload.html) | 48 | 6005 | xfunc.sgml | 待认领 |  |  |  | 
432 | [37.7. 函数易变性分类](http://www.postgres.cn/docs/12/xfunc-volatility.html) | [en](https://www.postgresql.org/docs/12/xfunc-volatility.html) | 83 | 9226 | xfunc.sgml | 待认领 |  |  |  | 
433 | [37.8. 过程语言函数](http://www.postgres.cn/docs/12/xfunc-pl.html) | [en](https://www.postgresql.org/docs/12/xfunc-pl.html) | 8 | 2828 | xfunc.sgml | 待认领 |  |  |  | 
434 | [37.9. 内部函数](http://www.postgres.cn/docs/12/xfunc-internal.html) | [en](https://www.postgresql.org/docs/12/xfunc-internal.html) | 25 | 3897 | xfunc.sgml | 待认领 |  |  |  | 
435 | [37.10. C 语言函数](http://www.postgres.cn/docs/12/xfunc-c.html) | [en](https://www.postgresql.org/docs/12/xfunc-c.html) | 1091 | 71911 | xfunc.sgml | 待认领 |  |  |  | 
436 | [37.11. 函数优化信息](http://www.postgres.cn/docs/12/xfunc-optimization.html) | [en](https://www.postgresql.org/docs/12/xfunc-optimization.html) | 43 | 7310 | xfunc.sgml | 待认领 |  |  |  | 
437 | [37.12. 用户定义的聚集](http://www.postgres.cn/docs/12/xaggr.html) | [en](https://www.postgresql.org/docs/12/xaggr.html) | 228 | 28896 | xaggr.sgml | 待认领 |  |  |  | 
438 | [37.13. 用户定义的类型](http://www.postgres.cn/docs/12/xtypes.html) | [en](https://www.postgresql.org/docs/12/xtypes.html) | 212 | 16262 | xtypes.sgml | 待认领 |  |  |  | 
439 | [37.14. 用户定义的操作符](http://www.postgres.cn/docs/12/xoper.html) | [en](https://www.postgresql.org/docs/12/xoper.html) | 35 | 4742 | xoper.sgml | 待认领 |  |  |  | 
440 | [37.15. 操作符优化信息](http://www.postgres.cn/docs/12/xoper-optimization.html) | [en](https://www.postgresql.org/docs/12/xoper-optimization.html) | 80 | 21800 | xoper.sgml | 待认领 |  |  |  | 
441 | [37.16. 索引的接口扩展](http://www.postgres.cn/docs/12/xindex.html) | [en](https://www.postgresql.org/docs/12/xindex.html) | 353 | 49662 | xindex.sgml | 待认领 |  |  |  | 
442 | [37.17. 打包相关对象到一个扩展中](http://www.postgres.cn/docs/12/extend-extensions.html) | [en](https://www.postgresql.org/docs/12/extend-extensions.html) | 187 | 37164 | extend.sgml | 待认领 |  |  |  | 
443 | [37.18. 扩展的构建基础设施](http://www.postgres.cn/docs/12/extend-pgxs.html) | [en](https://www.postgresql.org/docs/12/extend-pgxs.html) | 126 | 17406 | extend.sgml | 待认领 |  |  |  | 
444 | [第 38 章 触发器](http://www.postgres.cn/docs/12/triggers.html) | [en](https://www.postgresql.org/docs/12/triggers.html) | 10 | 3874 | trigger.sgml | 待认领 |  |  |  | 
445 | [38.1. 触发器行为概述](http://www.postgres.cn/docs/12/trigger-definition.html) | [en](https://www.postgresql.org/docs/12/trigger-definition.html) | 86 | 19256 | trigger.sgml | 待认领 |  |  |  | 
446 | [38.2. 数据改变的可见性](http://www.postgres.cn/docs/12/trigger-datachanges.html) | [en](https://www.postgresql.org/docs/12/trigger-datachanges.html) | 22 | 4881 | trigger.sgml | 待认领 |  |  |  | 
447 | [38.3. 用 C 编写触发器函数](http://www.postgres.cn/docs/12/trigger-interface.html) | [en](https://www.postgresql.org/docs/12/trigger-interface.html) | 109 | 12069 | trigger.sgml | 待认领 |  |  |  | 
448 | [38.4. 一个完整的触发器实例](http://www.postgres.cn/docs/12/trigger-example.html) | [en](https://www.postgresql.org/docs/12/trigger-example.html) | 172 | 7598 | trigger.sgml | 待认领 |  |  |  | 
449 | [第 39 章 事件触发器](http://www.postgres.cn/docs/12/event-triggers.html) | [en](https://www.postgresql.org/docs/12/event-triggers.html) | 10 | 3658 | event-trigger.sgml | 待认领 |  |  |  | 
450 | [39.1. 事件触发器行为总览](http://www.postgres.cn/docs/12/event-trigger-definition.html) | [en](https://www.postgresql.org/docs/12/event-trigger-definition.html) | 62 | 7266 | event-trigger.sgml | 待认领 |  |  |  | 
451 | [39.2. 事件触发器触发矩阵](http://www.postgres.cn/docs/12/event-trigger-matrix.html) | [en](https://www.postgresql.org/docs/12/event-trigger-matrix.html) | 5 | 38077 | event-trigger.sgml | 待认领 |  |  |  | 
452 | [39.3. 用 C 编写事件触发器函数](http://www.postgres.cn/docs/12/event-trigger-interface.html) | [en](https://www.postgresql.org/docs/12/event-trigger-interface.html) | 61 | 6018 | event-trigger.sgml | 待认领 |  |  |  | 
453 | [39.4. 一个完整的事件触发器例子](http://www.postgres.cn/docs/12/event-trigger-example.html) | [en](https://www.postgresql.org/docs/12/event-trigger-example.html) | 73 | 5002 | event-trigger.sgml | 待认领 |  |  |  | 
454 | [39.5. 一个表重写事件触发器例子](http://www.postgres.cn/docs/12/event-trigger-table-rewrite-example.html) | [en](https://www.postgresql.org/docs/12/event-trigger-table-rewrite-example.html) | 47 | 3782 | event-trigger.sgml | 待认领 |  |  |  | 
455 | [第 40 章 规则系统](http://www.postgres.cn/docs/12/rules.html) | [en](https://www.postgresql.org/docs/12/rules.html) | 8 | 4920 | rules.sgml | 待认领 |  |  |  | 
456 | [40.1. 查询树](http://www.postgres.cn/docs/12/querytree.html) | [en](https://www.postgresql.org/docs/12/querytree.html) | 58 | 10169 | rules.sgml | 待认领 |  |  |  | 
457 | [40.2. 视图和规则系统](http://www.postgres.cn/docs/12/rules-views.html) | [en](https://www.postgresql.org/docs/12/rules-views.html) | 313 | 26490 | rules.sgml | 待认领 |  |  |  | 
458 | [40.3. 物化视图](http://www.postgres.cn/docs/12/rules-materializedviews.html) | [en](https://www.postgresql.org/docs/12/rules-materializedviews.html) | 165 | 8872 | rules.sgml | 待认领 |  |  |  | 
459 | [40.4. INSERT、UPDATE和DELETE上的规则](http://www.postgres.cn/docs/12/rules-update.html) | [en](https://www.postgresql.org/docs/12/rules-update.html) | 578 | 33194 | rules.sgml | 待认领 |  |  |  | 
460 | [40.5. 规则和权限](http://www.postgres.cn/docs/12/rules-privileges.html) | [en](https://www.postgresql.org/docs/12/rules-privileges.html) | 53 | 10905 | rules.sgml | 待认领 |  |  |  | 
461 | [40.6. 规则和命令状态](http://www.postgres.cn/docs/12/rules-status.html) | [en](https://www.postgresql.org/docs/12/rules-status.html) | 14 | 4037 | rules.sgml | 待认领 |  |  |  | 
462 | [40.7. 规则 vs 触发器](http://www.postgres.cn/docs/12/rules-triggers.html) | [en](https://www.postgresql.org/docs/12/rules-triggers.html) | 122 | 9007 | rules.sgml | 待认领 |  |  |  | 
463 | [第 41 章 过程语言](http://www.postgres.cn/docs/12/xplang.html) | [en](https://www.postgresql.org/docs/12/xplang.html) | 11 | 4471 | xplang.sgml | 待认领 |  |  |  | 
464 | [41.1. 安装过程语言](http://www.postgres.cn/docs/12/xplang-install.html) | [en](https://www.postgresql.org/docs/12/xplang-install.html) | 84 | 9961 | xplang.sgml | 待认领 |  |  |  | 
465 | [第 42 章 PL/pgSQL - SQL过程语言](http://www.postgres.cn/docs/12/plpgsql.html) | [en](https://www.postgresql.org/docs/12/plpgsql.html) | 2 | 9110 | plpgsql.sgml | 待认领 |  |  |  | 
466 | [42.1. 综述](http://www.postgres.cn/docs/12/plpgsql-overview.html) | [en](https://www.postgresql.org/docs/12/plpgsql-overview.html) | 45 | 9419 | plpgsql.sgml | 待认领 |  |  |  | 
467 | [42.2. PL/pgSQL的结构](http://www.postgres.cn/docs/12/plpgsql-structure.html) | [en](https://www.postgresql.org/docs/12/plpgsql-structure.html) | 61 | 7996 | plpgsql.sgml | 待认领 |  |  |  | 
468 | [42.3. 声明](http://www.postgres.cn/docs/12/plpgsql-declarations.html) | [en](https://www.postgresql.org/docs/12/plpgsql-declarations.html) | 260 | 21011 | plpgsql.sgml | 待认领 |  |  |  | 
469 | [42.4. 表达式](http://www.postgres.cn/docs/12/plpgsql-expressions.html) | [en](https://www.postgresql.org/docs/12/plpgsql-expressions.html) | 20 | 4403 | plpgsql.sgml | 待认领 |  |  |  | 
470 | [42.5. 基本语句](http://www.postgres.cn/docs/12/plpgsql-statements.html) | [en](https://www.postgresql.org/docs/12/plpgsql-statements.html) | 303 | 35133 | plpgsql.sgml | 待认领 |  |  |  | 
471 | [42.6. 控制结构](http://www.postgres.cn/docs/12/plpgsql-control-structures.html) | [en](https://www.postgresql.org/docs/12/plpgsql-control-structures.html) | 625 | 51786 | plpgsql.sgml | 待认领 |  |  |  | 
472 | [42.7. 游标](http://www.postgres.cn/docs/12/plpgsql-cursors.html) | [en](https://www.postgresql.org/docs/12/plpgsql-cursors.html) | 217 | 23730 | plpgsql.sgml | 待认领 |  |  |  | 
473 | [42.8. 事务管理](http://www.postgres.cn/docs/12/plpgsql-transactions.html) | [en](https://www.postgresql.org/docs/12/plpgsql-transactions.html) | 52 | 5577 | plpgsql.sgml | 待认领 |  |  |  | 
474 | [42.9. 错误和消息](http://www.postgres.cn/docs/12/plpgsql-errors-and-messages.html) | [en](https://www.postgresql.org/docs/12/plpgsql-errors-and-messages.html) | 93 | 13103 | plpgsql.sgml | 待认领 |  |  |  | 
475 | [42.10. 触发器函数](http://www.postgres.cn/docs/12/plpgsql-trigger.html) | [en](https://www.postgresql.org/docs/12/plpgsql-trigger.html) | 379 | 28287 | plpgsql.sgml | 待认领 |  |  |  | 
476 | [42.11. PL/pgSQL的内部](http://www.postgres.cn/docs/12/plpgsql-implementation.html) | [en](https://www.postgresql.org/docs/12/plpgsql-implementation.html) | 114 | 16880 | plpgsql.sgml | 待认领 |  |  |  | 
477 | [42.12. PL/pgSQL开发提示](http://www.postgres.cn/docs/12/plpgsql-development-tips.html) | [en](https://www.postgresql.org/docs/12/plpgsql-development-tips.html) | 169 | 14072 | plpgsql.sgml | 待认领 |  |  |  | 
478 | [42.13. 从Oracle PL/SQL 移植](http://www.postgres.cn/docs/12/plpgsql-porting.html) | [en](https://www.postgresql.org/docs/12/plpgsql-porting.html) | 442 | 27113 | plpgsql.sgml | 待认领 |  |  |  | 
479 | [第 43 章 PL/Tcl - Tcl 过程语言](http://www.postgres.cn/docs/12/pltcl.html) | [en](https://www.postgresql.org/docs/12/pltcl.html) | 4 | 3927 | pltcl.sgml | 待认领 |  |  |  | 
480 | [43.1. 概述](http://www.postgres.cn/docs/12/pltcl-overview.html) | [en](https://www.postgresql.org/docs/12/pltcl-overview.html) | 12 | 4656 | pltcl.sgml | 待认领 |  |  |  | 
481 | [43.2. PL/Tcl 函数和参数](http://www.postgres.cn/docs/12/pltcl-functions.html) | [en](https://www.postgresql.org/docs/12/pltcl-functions.html) | 108 | 7317 | pltcl.sgml | 待认领 |  |  |  | 
482 | [43.3. PL/Tcl 中的数据值](http://www.postgres.cn/docs/12/pltcl-data.html) | [en](https://www.postgresql.org/docs/12/pltcl-data.html) | 4 | 2762 | pltcl.sgml | 待认领 |  |  |  | 
483 | [43.4. PL/Tcl 中的全局数据](http://www.postgres.cn/docs/12/pltcl-global.html) | [en](https://www.postgresql.org/docs/12/pltcl-global.html) | 12 | 4646 | pltcl.sgml | 待认领 |  |  |  | 
484 | [43.5. 从 PL/Tcl 访问数据库](http://www.postgres.cn/docs/12/pltcl-dbaccess.html) | [en](https://www.postgresql.org/docs/12/pltcl-dbaccess.html) | 95 | 13183 | pltcl.sgml | 待认领 |  |  |  | 
485 | [43.6. PL/Tcl 中的触发器函数](http://www.postgres.cn/docs/12/pltcl-trigger.html) | [en](https://www.postgresql.org/docs/12/pltcl-trigger.html) | 62 | 8881 | pltcl.sgml | 待认领 |  |  |  | 
486 | [43.7. PL/Tcl 中的事件触发器函数](http://www.postgres.cn/docs/12/pltcl-event-trigger.html) | [en](https://www.postgresql.org/docs/12/pltcl-event-trigger.html) | 24 | 3652 | pltcl.sgml | 待认领 |  |  |  | 
487 | [43.8. PL/Tcl 中的错误处理](http://www.postgres.cn/docs/12/pltcl-error-handling.html) | [en](https://www.postgresql.org/docs/12/pltcl-error-handling.html) | 29 | 5697 | pltcl.sgml | 待认领 |  |  |  | 
488 | [43.9. PL/Tcl中的显式子事务](http://www.postgres.cn/docs/12/pltcl-subtransactions.html) | [en](https://www.postgresql.org/docs/12/pltcl-subtransactions.html) | 40 | 5542 | pltcl.sgml | 待认领 |  |  |  | 
489 | [43.10. 事务管理](http://www.postgres.cn/docs/12/pltcl-transactions.html) | [en](https://www.postgresql.org/docs/12/pltcl-transactions.html) | 24 | 3358 | pltcl.sgml | 待认领 |  |  |  | 
490 | [43.11. PL/Tcl配置](http://www.postgres.cn/docs/12/pltcl-config.html) | [en](https://www.postgresql.org/docs/12/pltcl-config.html) | 20 | 4462 | pltcl.sgml | 待认领 |  |  |  | 
491 | [43.12. Tcl 过程名](http://www.postgres.cn/docs/12/pltcl-procnames.html) | [en](https://www.postgresql.org/docs/12/pltcl-procnames.html) | 4 | 2882 | pltcl.sgml | 待认领 |  |  |  | 
492 | [第 44 章 PL/Perl - Perl 过程语言](http://www.postgres.cn/docs/12/plperl.html) | [en](https://www.postgresql.org/docs/12/plperl.html) | 20 | 4981 | plperl.sgml | 待认领 |  |  |  | 
493 | [44.1. PL/Perl 函数和参数](http://www.postgres.cn/docs/12/plperl-funcs.html) | [en](https://www.postgresql.org/docs/12/plperl-funcs.html) | 249 | 13253 | plperl.sgml | 待认领 |  |  |  | 
494 | [44.2. PL/Perl 中的数据值](http://www.postgres.cn/docs/12/plperl-data.html) | [en](https://www.postgresql.org/docs/12/plperl-data.html) | 7 | 2651 | plperl.sgml | 待认领 |  |  |  | 
495 | [44.3. 内建函数](http://www.postgres.cn/docs/12/plperl-builtins.html) | [en](https://www.postgresql.org/docs/12/plperl-builtins.html) | 324 | 21178 | plperl.sgml | 待认领 |  |  |  | 
496 | [44.4. PL/Perl 中的全局值](http://www.postgres.cn/docs/12/plperl-global.html) | [en](https://www.postgresql.org/docs/12/plperl-global.html) | 61 | 4805 | plperl.sgml | 待认领 |  |  |  | 
497 | [44.5. 可信的和不可信的 PL/Perl](http://www.postgres.cn/docs/12/plperl-trusted.html) | [en](https://www.postgresql.org/docs/12/plperl-trusted.html) | 59 | 6451 | plperl.sgml | 待认领 |  |  |  | 
498 | [44.6. PL/Perl 触发器](http://www.postgres.cn/docs/12/plperl-triggers.html) | [en](https://www.postgresql.org/docs/12/plperl-triggers.html) | 71 | 6594 | plperl.sgml | 待认领 |  |  |  | 
499 | [44.7. PL/Perl 事件触发器](http://www.postgres.cn/docs/12/plperl-event-triggers.html) | [en](https://www.postgresql.org/docs/12/plperl-event-triggers.html) | 26 | 3567 | plperl.sgml | 待认领 |  |  |  | 
500 | [44.8. PL/Perl 下面的东西](http://www.postgres.cn/docs/12/plperl-under-the-hood.html) | [en](https://www.postgresql.org/docs/12/plperl-under-the-hood.html) | 90 | 9402 | plperl.sgml | 待认领 |  |  |  | 
501 | [第 45 章 PL/Python - Python 过程语言](http://www.postgres.cn/docs/12/plpython.html) | [en](https://www.postgresql.org/docs/12/plpython.html) | 12 | 6203 | plpython.sgml | 待认领 |  |  |  | 
502 | [45.1. Python 2 vs. Python 3](http://www.postgres.cn/docs/12/plpython-python23.html) | [en](https://www.postgresql.org/docs/12/plpython-python23.html) | 37 | 6713 | plpython.sgml | 待认领 |  |  |  | 
503 | [45.2. PL/Python 函数](http://www.postgres.cn/docs/12/plpython-funcs.html) | [en](https://www.postgresql.org/docs/12/plpython-funcs.html) | 58 | 5425 | plpython.sgml | 待认领 |  |  |  | 
504 | [45.3. 数据值](http://www.postgres.cn/docs/12/plpython-data.html) | [en](https://www.postgresql.org/docs/12/plpython-data.html) | 269 | 16597 | plpython.sgml | 待认领 |  |  |  | 
505 | [45.4. 共享数据](http://www.postgres.cn/docs/12/plpython-sharing.html) | [en](https://www.postgresql.org/docs/12/plpython-sharing.html) | 7 | 2836 | plpython.sgml | 待认领 |  |  |  | 
506 | [45.5. 匿名代码块](http://www.postgres.cn/docs/12/plpython-do.html) | [en](https://www.postgresql.org/docs/12/plpython-do.html) | 12 | 2647 | plpython.sgml | 待认领 |  |  |  | 
507 | [45.6. 触发器函数](http://www.postgres.cn/docs/12/plpython-trigger.html) | [en](https://www.postgresql.org/docs/12/plpython-trigger.html) | 25 | 5124 | plpython.sgml | 待认领 |  |  |  | 
508 | [45.7. 数据库访问](http://www.postgres.cn/docs/12/plpython-database.html) | [en](https://www.postgresql.org/docs/12/plpython-database.html) | 140 | 15186 | plpython.sgml | 待认领 |  |  |  | 
509 | [45.8. 显式子事务](http://www.postgres.cn/docs/12/plpython-subtransaction.html) | [en](https://www.postgresql.org/docs/12/plpython-subtransaction.html) | 64 | 7645 | plpython.sgml | 待认领 |  |  |  | 
510 | [45.9. 事务管理](http://www.postgres.cn/docs/12/plpython-transactions.html) | [en](https://www.postgresql.org/docs/12/plpython-transactions.html) | 22 | 3352 | plpython.sgml | 待认领 |  |  |  | 
511 | [45.10. 实用函数](http://www.postgres.cn/docs/12/plpython-util.html) | [en](https://www.postgresql.org/docs/12/plpython-util.html) | 38 | 6905 | plpython.sgml | 待认领 |  |  |  | 
512 | [45.11. 环境变量](http://www.postgres.cn/docs/12/plpython-envar.html) | [en](https://www.postgresql.org/docs/12/plpython-envar.html) | 7 | 3816 | plpython.sgml | 待认领 |  |  |  | 
513 | [第 46 章 服务器编程接口](http://www.postgres.cn/docs/12/spi.html) | [en](https://www.postgresql.org/docs/12/spi.html) | 18 | 13414 | spi.sgml | 待认领 |  |  |  | 
514 | [46.1. 接口函数](http://www.postgres.cn/docs/12/spi-interface.html) | [en](https://www.postgresql.org/docs/12/spi-interface.html) | 7 | 7524 | spi.sgml | 待认领 |  |  |  | 
515 | [SPI_connect](http://www.postgres.cn/docs/12/spi-spi-connect.html) | [en](https://www.postgresql.org/docs/12/spi-spi-connect.html) | 19 | 3972 | spi.sgml | 待认领 |  |  |  | 
516 | [SPI_finish](http://www.postgres.cn/docs/12/spi-spi-finish.html) | [en](https://www.postgresql.org/docs/12/spi-spi-finish.html) | 10 | 3213 | spi.sgml | 待认领 |  |  |  | 
517 | [SPI_execute](http://www.postgres.cn/docs/12/spi-spi-execute.html) | [en](https://www.postgresql.org/docs/12/spi-spi-execute.html) | 123 | 12835 | spi.sgml | 待认领 |  |  |  | 
518 | [SPI_exec](http://www.postgres.cn/docs/12/spi-spi-exec.html) | [en](https://www.postgresql.org/docs/12/spi-spi-exec.html) | 15 | 3456 | spi.sgml | 待认领 |  |  |  | 
519 | [SPI_execute_with_args](http://www.postgres.cn/docs/12/spi-spi-execute-with-args.html) | [en](https://www.postgresql.org/docs/12/spi-spi-execute-with-args.html) | 57 | 7012 | spi.sgml | 待认领 |  |  |  | 
520 | [SPI_prepare](http://www.postgres.cn/docs/12/spi-spi-prepare.html) | [en](https://www.postgresql.org/docs/12/spi-spi-prepare.html) | 70 | 8088 | spi.sgml | 待认领 |  |  |  | 
521 | [SPI_prepare_cursor](http://www.postgres.cn/docs/12/spi-spi-prepare-cursor.html) | [en](https://www.postgresql.org/docs/12/spi-spi-prepare-cursor.html) | 32 | 5016 | spi.sgml | 待认领 |  |  |  | 
522 | [SPI_prepare_params](http://www.postgres.cn/docs/12/spi-spi-prepare-params.html) | [en](https://www.postgresql.org/docs/12/spi-spi-prepare-params.html) | 23 | 4316 | spi.sgml | 待认领 |  |  |  | 
523 | [SPI_getargcount](http://www.postgres.cn/docs/12/spi-spi-getargcount.html) | [en](https://www.postgresql.org/docs/12/spi-spi-getargcount.html) | 15 | 3531 | spi.sgml | 待认领 |  |  |  | 
524 | [SPI_getargtypeid](http://www.postgres.cn/docs/12/spi-spi-getargtypeid.html) | [en](https://www.postgresql.org/docs/12/spi-spi-getargtypeid.html) | 22 | 4041 | spi.sgml | 待认领 |  |  |  | 
525 | [SPI_is_cursor_plan](http://www.postgres.cn/docs/12/spi-spi-is-cursor-plan.html) | [en](https://www.postgresql.org/docs/12/spi-spi-is-cursor-plan.html) | 25 | 4408 | spi.sgml | 待认领 |  |  |  | 
526 | [SPI_execute_plan](http://www.postgres.cn/docs/12/spi-spi-execute-plan.html) | [en](https://www.postgresql.org/docs/12/spi-spi-execute-plan.html) | 44 | 6338 | spi.sgml | 待认领 |  |  |  | 
527 | [SPI_execute_plan_with_paramlist](http://www.postgres.cn/docs/12/spi-spi-execute-plan-with-paramlist.html) | [en](https://www.postgresql.org/docs/12/spi-spi-execute-plan-with-paramlist.html) | 26 | 4761 | spi.sgml | 待认领 |  |  |  | 
528 | [SPI_execp](http://www.postgres.cn/docs/12/spi-spi-execp.html) | [en](https://www.postgresql.org/docs/12/spi-spi-execp.html) | 32 | 5156 | spi.sgml | 待认领 |  |  |  | 
529 | [SPI_cursor_open](http://www.postgres.cn/docs/12/spi-spi-cursor-open.html) | [en](https://www.postgresql.org/docs/12/spi-spi-cursor-open.html) | 43 | 6071 | spi.sgml | 待认领 |  |  |  | 
530 | [SPI_cursor_open_with_args](http://www.postgres.cn/docs/12/spi-spi-cursor-open-with-args.html) | [en](https://www.postgresql.org/docs/12/spi-spi-cursor-open-with-args.html) | 52 | 7109 | spi.sgml | 待认领 |  |  |  | 
531 | [SPI_cursor_open_with_paramlist](http://www.postgres.cn/docs/12/spi-spi-cursor-open-with-paramlist.html) | [en](https://www.postgresql.org/docs/12/spi-spi-cursor-open-with-paramlist.html) | 28 | 4953 | spi.sgml | 待认领 |  |  |  | 
532 | [SPI_cursor_find](http://www.postgres.cn/docs/12/spi-spi-cursor-find.html) | [en](https://www.postgresql.org/docs/12/spi-spi-cursor-find.html) | 12 | 3304 | spi.sgml | 待认领 |  |  |  | 
533 | [SPI_cursor_fetch](http://www.postgres.cn/docs/12/spi-spi-cursor-fetch.html) | [en](https://www.postgresql.org/docs/12/spi-spi-cursor-fetch.html) | 21 | 4017 | spi.sgml | 待认领 |  |  |  | 
534 | [SPI_cursor_move](http://www.postgres.cn/docs/12/spi-spi-cursor-move.html) | [en](https://www.postgresql.org/docs/12/spi-spi-cursor-move.html) | 17 | 3794 | spi.sgml | 待认领 |  |  |  | 
535 | [SPI_scroll_cursor_fetch](http://www.postgres.cn/docs/12/spi-spi-scroll-cursor-fetch.html) | [en](https://www.postgresql.org/docs/12/spi-spi-scroll-cursor-fetch.html) | 32 | 4801 | spi.sgml | 待认领 |  |  |  | 
536 | [SPI_scroll_cursor_move](http://www.postgres.cn/docs/12/spi-spi-scroll-cursor-move.html) | [en](https://www.postgresql.org/docs/12/spi-spi-scroll-cursor-move.html) | 33 | 4897 | spi.sgml | 待认领 |  |  |  | 
537 | [SPI_cursor_close](http://www.postgres.cn/docs/12/spi-spi-cursor-close.html) | [en](https://www.postgresql.org/docs/12/spi-spi-cursor-close.html) | 13 | 3171 | spi.sgml | 待认领 |  |  |  | 
538 | [SPI_keepplan](http://www.postgres.cn/docs/12/spi-spi-keepplan.html) | [en](https://www.postgresql.org/docs/12/spi-spi-keepplan.html) | 18 | 3684 | spi.sgml | 待认领 |  |  |  | 
539 | [SPI_saveplan](http://www.postgres.cn/docs/12/spi-spi-saveplan.html) | [en](https://www.postgresql.org/docs/12/spi-spi-saveplan.html) | 28 | 4372 | spi.sgml | 待认领 |  |  |  | 
540 | [SPI_register_relation](http://www.postgres.cn/docs/12/spi-spi-register-relation.html) | [en](https://www.postgresql.org/docs/12/spi-spi-register-relation.html) | 24 | 4399 | spi.sgml | 待认领 |  |  |  | 
541 | [SPI_unregister_relation](http://www.postgres.cn/docs/12/spi-spi-unregister-relation.html) | [en](https://www.postgresql.org/docs/12/spi-spi-unregister-relation.html) | 24 | 4283 | spi.sgml | 待认领 |  |  |  | 
542 | [SPI_register_trigger_data](http://www.postgres.cn/docs/12/spi-spi-register-trigger-data.html) | [en](https://www.postgresql.org/docs/12/spi-spi-register-trigger-data.html) | 24 | 4746 | spi.sgml | 待认领 |  |  |  | 
543 | [46.2. 接口支持函数](http://www.postgres.cn/docs/12/spi-interface-support.html) | [en](https://www.postgresql.org/docs/12/spi-interface-support.html) | 7 | 4078 | spi.sgml | 待认领 |  |  |  | 
544 | [SPI_fname](http://www.postgres.cn/docs/12/spi-spi-fname.html) | [en](https://www.postgresql.org/docs/12/spi-spi-fname.html) | 17 | 3597 | spi.sgml | 待认领 |  |  |  | 
545 | [SPI_fnumber](http://www.postgres.cn/docs/12/spi-spi-fnumber.html) | [en](https://www.postgresql.org/docs/12/spi-spi-fnumber.html) | 19 | 3746 | spi.sgml | 待认领 |  |  |  | 
546 | [SPI_getvalue](http://www.postgres.cn/docs/12/spi-spi-getvalue.html) | [en](https://www.postgresql.org/docs/12/spi-spi-getvalue.html) | 22 | 4031 | spi.sgml | 待认领 |  |  |  | 
547 | [SPI_getbinval](http://www.postgres.cn/docs/12/spi-spi-getbinval.html) | [en](https://www.postgresql.org/docs/12/spi-spi-getbinval.html) | 25 | 4194 | spi.sgml | 待认领 |  |  |  | 
548 | [SPI_gettype](http://www.postgres.cn/docs/12/spi-spi-gettype.html) | [en](https://www.postgresql.org/docs/12/spi-spi-gettype.html) | 16 | 3552 | spi.sgml | 待认领 |  |  |  | 
549 | [SPI_gettypeid](http://www.postgres.cn/docs/12/spi-spi-gettypeid.html) | [en](https://www.postgresql.org/docs/12/spi-spi-gettypeid.html) | 16 | 3564 | spi.sgml | 待认领 |  |  |  | 
550 | [SPI_getrelname](http://www.postgres.cn/docs/12/spi-spi-getrelname.html) | [en](https://www.postgresql.org/docs/12/spi-spi-getrelname.html) | 12 | 3133 | spi.sgml | 待认领 |  |  |  | 
551 | [SPI_getnspname](http://www.postgres.cn/docs/12/spi-spi-getnspname.html) | [en](https://www.postgresql.org/docs/12/spi-spi-getnspname.html) | 13 | 3298 | spi.sgml | 待认领 |  |  |  | 
552 | [SPI_result_code_string](http://www.postgres.cn/docs/12/spi-spi-result-code-string.html) | [en](https://www.postgresql.org/docs/12/spi-spi-result-code-string.html) | 10 | 3178 | spi.sgml | 待认领 |  |  |  | 
553 | [46.3. 内存管理](http://www.postgres.cn/docs/12/spi-memory.html) | [en](https://www.postgresql.org/docs/12/spi-memory.html) | 38 | 6581 | spi.sgml | 待认领 |  |  |  | 
554 | [SPI_palloc](http://www.postgres.cn/docs/12/spi-spi-palloc.html) | [en](https://www.postgresql.org/docs/12/spi-spi-palloc.html) | 12 | 3105 | spi.sgml | 待认领 |  |  |  | 
555 | [SPI_repalloc](http://www.postgres.cn/docs/12/spi-realloc.html) | [en](https://www.postgresql.org/docs/12/spi-realloc.html) | 16 | 3499 | spi.sgml | 待认领 |  |  |  | 
556 | [SPI_pfree](http://www.postgres.cn/docs/12/spi-spi-pfree.html) | [en](https://www.postgresql.org/docs/12/spi-spi-pfree.html) | 13 | 3120 | spi.sgml | 待认领 |  |  |  | 
557 | [SPI_copytuple](http://www.postgres.cn/docs/12/spi-spi-copytuple.html) | [en](https://www.postgresql.org/docs/12/spi-spi-copytuple.html) | 15 | 3525 | spi.sgml | 待认领 |  |  |  | 
558 | [SPI_returntuple](http://www.postgres.cn/docs/12/spi-spi-returntuple.html) | [en](https://www.postgresql.org/docs/12/spi-spi-returntuple.html) | 20 | 4150 | spi.sgml | 待认领 |  |  |  | 
559 | [SPI_modifytuple](http://www.postgres.cn/docs/12/spi-spi-modifytuple.html) | [en](https://www.postgresql.org/docs/12/spi-spi-modifytuple.html) | 47 | 6951 | spi.sgml | 待认领 |  |  |  | 
560 | [SPI_freetuple](http://www.postgres.cn/docs/12/spi-spi-freetuple.html) | [en](https://www.postgresql.org/docs/12/spi-spi-freetuple.html) | 12 | 3132 | spi.sgml | 待认领 |  |  |  | 
561 | [SPI_freetuptable](http://www.postgres.cn/docs/12/spi-spi-freetupletable.html) | [en](https://www.postgresql.org/docs/12/spi-spi-freetupletable.html) | 21 | 3897 | spi.sgml | 待认领 |  |  |  | 
562 | [SPI_freeplan](http://www.postgres.cn/docs/12/spi-spi-freeplan.html) | [en](https://www.postgresql.org/docs/12/spi-spi-freeplan.html) | 15 | 3357 | spi.sgml | 待认领 |  |  |  | 
563 | [46.4. 事务管理](http://www.postgres.cn/docs/12/spi-transaction.html) | [en](https://www.postgresql.org/docs/12/spi-transaction.html) | 6 | 3681 | spi.sgml | 待认领 |  |  |  | 
564 | [SPI_commit](http://www.postgres.cn/docs/12/spi-spi-commit.html) | [en](https://www.postgresql.org/docs/12/spi-spi-commit.html) | 12 | 3261 | spi.sgml | 待认领 |  |  |  | 
565 | [SPI_rollback](http://www.postgres.cn/docs/12/spi-spi-rollback.html) | [en](https://www.postgresql.org/docs/12/spi-spi-rollback.html) | 12 | 3308 | spi.sgml | 待认领 |  |  |  | 
566 | [SPI_start_transaction](http://www.postgres.cn/docs/12/spi-spi-start-transaction.html) | [en](https://www.postgresql.org/docs/12/spi-spi-start-transaction.html) | 8 | 3115 | spi.sgml | 待认领 |  |  |  | 
567 | [46.5. 数据改变的可见性](http://www.postgres.cn/docs/12/spi-visibility.html) | [en](https://www.postgresql.org/docs/12/spi-visibility.html) | 30 | 4012 | spi.sgml | 待认领 |  |  |  | 
568 | [46.6. 例子](http://www.postgres.cn/docs/12/spi-examples.html) | [en](https://www.postgresql.org/docs/12/spi-examples.html) | 151 | 6095 | spi.sgml | 待认领 |  |  |  | 
569 | [第 47 章 后台工作者进程](http://www.postgres.cn/docs/12/bgworker.html) | [en](https://www.postgresql.org/docs/12/bgworker.html) | 103 | 16643 | bgworker.sgml | 待认领 |  |  |  | 
570 | [第 48 章 逻辑解码](http://www.postgres.cn/docs/12/logicaldecoding.html) | [en](https://www.postgresql.org/docs/12/logicaldecoding.html) | 22 | 6204 | logicaldecoding.sgml | 待认领 |  |  |  | 
571 | [48.1. 逻辑解码的例子](http://www.postgres.cn/docs/12/logicaldecoding-example.html) | [en](https://www.postgresql.org/docs/12/logicaldecoding-example.html) | 108 | 7895 | logicaldecoding.sgml | 待认领 |  |  |  | 
572 | [48.2. 逻辑解码概念](http://www.postgres.cn/docs/12/logicaldecoding-explanation.html) | [en](https://www.postgresql.org/docs/12/logicaldecoding-explanation.html) | 44 | 8170 | logicaldecoding.sgml | 待认领 |  |  |  | 
573 | [48.3. 流复制协议接口](http://www.postgres.cn/docs/12/logicaldecoding-walsender.html) | [en](https://www.postgresql.org/docs/12/logicaldecoding-walsender.html) | 11 | 3656 | logicaldecoding.sgml | 待认领 |  |  |  | 
574 | [48.4. 逻辑解码的 SQL 接口](http://www.postgres.cn/docs/12/logicaldecoding-sql.html) | [en](https://www.postgresql.org/docs/12/logicaldecoding-sql.html) | 7 | 2997 | logicaldecoding.sgml | 待认领 |  |  |  | 
575 | [48.5. 与逻辑解码相关的系统目录](http://www.postgres.cn/docs/12/logicaldecoding-catalogs.html) | [en](https://www.postgresql.org/docs/12/logicaldecoding-catalogs.html) | 7 | 2962 | logicaldecoding.sgml | 待认领 |  |  |  | 
576 | [48.6. 逻辑解码输出插件](http://www.postgres.cn/docs/12/logicaldecoding-output-plugin.html) | [en](https://www.postgresql.org/docs/12/logicaldecoding-output-plugin.html) | 194 | 19020 | logicaldecoding.sgml | 待认领 |  |  |  | 
577 | [48.7. 逻辑解码输出写入器](http://www.postgres.cn/docs/12/logicaldecoding-writer.html) | [en](https://www.postgresql.org/docs/12/logicaldecoding-writer.html) | 7 | 2900 | logicaldecoding.sgml | 待认领 |  |  |  | 
578 | [48.8. 逻辑解码的同步复制支持](http://www.postgres.cn/docs/12/logicaldecoding-synchronous.html) | [en](https://www.postgresql.org/docs/12/logicaldecoding-synchronous.html) | 16 | 3624 | logicaldecoding.sgml | 待认领 |  |  |  | 
579 | [第 49 章 复制进度追踪](http://www.postgres.cn/docs/12/replication-origins.html) | [en](https://www.postgresql.org/docs/12/replication-origins.html) | 45 | 6685 | replication-origins.sgml | 待认领 |  |  |  | 
580 | [部分 VI. 参考](http://www.postgres.cn/docs/12/reference.html) | [en](https://www.postgresql.org/docs/12/reference.html) | 23 | 39228 | reference.sgml | 待认领 |  |  |  | 
581 | [SQL 命令](http://www.postgres.cn/docs/12/sql-commands.html) | [en](https://www.postgresql.org/docs/12/sql-commands.html) | 14 | 31533 | reference.sgml | 待认领 |  |  |  | 
582 | [ABORT](http://www.postgres.cn/docs/12/sql-abort.html) | [en](https://www.postgresql.org/docs/12/sql-abort.html) | 20 | 4604 | ref/abort.sgml | 待认领 |  |  |  | 
583 | [ALTER AGGREGATE](http://www.postgres.cn/docs/12/sql-alteraggregate.html) | [en](https://www.postgresql.org/docs/12/sql-alteraggregate.html) | 70 | 8339 | ref/alter_aggregate.sgml | 待认领 |  |  |  | 
584 | [ALTER COLLATION](http://www.postgres.cn/docs/12/sql-altercollation.html) | [en](https://www.postgresql.org/docs/12/sql-altercollation.html) | 59 | 7430 | ref/alter_collation.sgml | 待认领 |  |  |  | 
585 | [ALTER CONVERSION](http://www.postgres.cn/docs/12/sql-alterconversion.html) | [en](https://www.postgresql.org/docs/12/sql-alterconversion.html) | 29 | 5094 | ref/alter_conversion.sgml | 待认领 |  |  |  | 
586 | [ALTER DATABASE](http://www.postgres.cn/docs/12/sql-alterdatabase.html) | [en](https://www.postgresql.org/docs/12/sql-alterdatabase.html) | 62 | 9632 | ref/alter_database.sgml | 待认领 |  |  |  | 
587 | [ALTER DEFAULT PRIVILEGES](http://www.postgres.cn/docs/12/sql-alterdefaultprivileges.html) | [en](https://www.postgresql.org/docs/12/sql-alterdefaultprivileges.html) | 112 | 10966 | ref/alter_default_privileges.sgml | 待认领 |  |  |  | 
588 | [ALTER DOMAIN](http://www.postgres.cn/docs/12/sql-alterdomain.html) | [en](https://www.postgresql.org/docs/12/sql-alterdomain.html) | 132 | 12664 | ref/alter_domain.sgml | 待认领 |  |  |  | 
589 | [ALTER EVENT TRIGGER](http://www.postgres.cn/docs/12/sql-altereventtrigger.html) | [en](https://www.postgresql.org/docs/12/sql-altereventtrigger.html) | 24 | 4675 | ref/alter_event_trigger.sgml | 待认领 |  |  |  | 
590 | [ALTER EXTENSION](http://www.postgres.cn/docs/12/sql-alterextension.html) | [en](https://www.postgresql.org/docs/12/sql-alterextension.html) | 126 | 13619 | ref/alter_extension.sgml | 待认领 |  |  |  | 
591 | [ALTER FOREIGN DATA WRAPPER](http://www.postgres.cn/docs/12/sql-alterforeigndatawrapper.html) | [en](https://www.postgresql.org/docs/12/sql-alterforeigndatawrapper.html) | 60 | 7645 | ref/alter_foreign_data_wrapper.sgml | 待认领 |  |  |  | 
592 | [ALTER FOREIGN TABLE](http://www.postgres.cn/docs/12/sql-alterforeigntable.html) | [en](https://www.postgresql.org/docs/12/sql-alterforeigntable.html) | 195 | 20503 | ref/alter_foreign_table.sgml | 待认领 |  |  |  | 
593 | [ALTER FUNCTION](http://www.postgres.cn/docs/12/sql-alterfunction.html) | [en](https://www.postgresql.org/docs/12/sql-alterfunction.html) | 144 | 15370 | ref/alter_function.sgml | 待认领 |  |  |  | 
594 | [ALTER GROUP](http://www.postgres.cn/docs/12/sql-altergroup.html) | [en](https://www.postgresql.org/docs/12/sql-altergroup.html) | 46 | 5691 | ref/alter_group.sgml | 待认领 |  |  |  | 
595 | [ALTER INDEX](http://www.postgres.cn/docs/12/sql-alterindex.html) | [en](https://www.postgresql.org/docs/12/sql-alterindex.html) | 101 | 12197 | ref/alter_index.sgml | 待认领 |  |  |  | 
596 | [ALTER LANGUAGE](http://www.postgres.cn/docs/12/sql-alterlanguage.html) | [en](https://www.postgresql.org/docs/12/sql-alterlanguage.html) | 18 | 4043 | ref/alter_language.sgml | 待认领 |  |  |  | 
597 | [ALTER LARGE OBJECT](http://www.postgres.cn/docs/12/sql-alterlargeobject.html) | [en](https://www.postgresql.org/docs/12/sql-alterlargeobject.html) | 15 | 3836 | ref/alter_large_object.sgml | 待认领 |  |  |  | 
598 | [ALTER MATERIALIZED VIEW](http://www.postgres.cn/docs/12/sql-altermaterializedview.html) | [en](https://www.postgresql.org/docs/12/sql-altermaterializedview.html) | 66 | 8202 | ref/alter_materialized_view.sgml | 待认领 |  |  |  | 
599 | [ALTER OPERATOR](http://www.postgres.cn/docs/12/sql-alteroperator.html) | [en](https://www.postgresql.org/docs/12/sql-alteroperator.html) | 49 | 6600 | ref/alter_operator.sgml | 待认领 |  |  |  | 
600 | [ALTER OPERATOR CLASS](http://www.postgres.cn/docs/12/sql-alteropclass.html) | [en](https://www.postgresql.org/docs/12/sql-alteropclass.html) | 31 | 5247 | ref/alter_opclass.sgml | 待认领 |  |  |  | 
601 | [ALTER OPERATOR FAMILY](http://www.postgres.cn/docs/12/sql-alteropfamily.html) | [en](https://www.postgresql.org/docs/12/sql-alteropfamily.html) | 153 | 13813 | ref/alter_opfamily.sgml | 待认领 |  |  |  | 
602 | [ALTER POLICY](http://www.postgres.cn/docs/12/sql-alterpolicy.html) | [en](https://www.postgresql.org/docs/12/sql-alterpolicy.html) | 40 | 5926 | ref/alter_policy.sgml | 待认领 |  |  |  | 
603 | [ALTER PROCEDURE](http://www.postgres.cn/docs/12/sql-alterprocedure.html) | [en](https://www.postgresql.org/docs/12/sql-alterprocedure.html) | 82 | 11533 | ref/alter_procedure.sgml | 待认领 |  |  |  | 
604 | [ALTER PUBLICATION](http://www.postgres.cn/docs/12/sql-alterpublication.html) | [en](https://www.postgresql.org/docs/12/sql-alterpublication.html) | 52 | 7400 | ref/alter_publication.sgml | 待认领 |  |  |  | 
605 | [ALTER ROLE](http://www.postgres.cn/docs/12/sql-alterrole.html) | [en](https://www.postgresql.org/docs/12/sql-alterrole.html) | 161 | 15657 | ref/alter_role.sgml | 待认领 |  |  |  | 
606 | [ALTER ROUTINE](http://www.postgres.cn/docs/12/sql-alterroutine.html) | [en](https://www.postgresql.org/docs/12/sql-alterroutine.html) | 37 | 6860 | ref/alter_routine.sgml | 待认领 |  |  |  | 
607 | [ALTER RULE](http://www.postgres.cn/docs/12/sql-alterrule.html) | [en](https://www.postgresql.org/docs/12/sql-alterrule.html) | 22 | 4147 | ref/alter_rule.sgml | 待认领 |  |  |  | 
608 | [ALTER SCHEMA](http://www.postgres.cn/docs/12/sql-alterschema.html) | [en](https://www.postgresql.org/docs/12/sql-alterschema.html) | 21 | 4314 | ref/alter_schema.sgml | 待认领 |  |  |  | 
609 | [ALTER SEQUENCE](http://www.postgres.cn/docs/12/sql-altersequence.html) | [en](https://www.postgresql.org/docs/12/sql-altersequence.html) | 131 | 13794 | ref/alter_sequence.sgml | 待认领 |  |  |  | 
610 | [ALTER SERVER](http://www.postgres.cn/docs/12/sql-alterserver.html) | [en](https://www.postgresql.org/docs/12/sql-alterserver.html) | 42 | 5980 | ref/alter_server.sgml | 待认领 |  |  |  | 
611 | [ALTER STATISTICS](http://www.postgres.cn/docs/12/sql-alterstatistics.html) | [en](https://www.postgresql.org/docs/12/sql-alterstatistics.html) | 30 | 4948 | ref/alter_statistics.sgml | 待认领 |  |  |  | 
612 | [ALTER SUBSCRIPTION](http://www.postgres.cn/docs/12/sql-altersubscription.html) | [en](https://www.postgresql.org/docs/12/sql-altersubscription.html) | 71 | 9271 | ref/alter_subscription.sgml | 待认领 |  |  |  | 
613 | [ALTER SYSTEM](http://www.postgres.cn/docs/12/sql-altersystem.html) | [en](https://www.postgresql.org/docs/12/sql-altersystem.html) | 49 | 6426 | ref/alter_system.sgml | 待认领 |  |  |  | 
614 | [ALTER TABLE](http://www.postgres.cn/docs/12/sql-altertable.html) | [en](https://www.postgresql.org/docs/12/sql-altertable.html) | 678 | 64875 | ref/alter_table.sgml | 待认领 |  |  |  | 
615 | [ALTER TABLESPACE](http://www.postgres.cn/docs/12/sql-altertablespace.html) | [en](https://www.postgresql.org/docs/12/sql-altertablespace.html) | 40 | 6009 | ref/alter_tablespace.sgml | 待认领 |  |  |  | 
616 | [ALTER TEXT SEARCH CONFIGURATION](http://www.postgres.cn/docs/12/sql-altertsconfig.html) | [en](https://www.postgresql.org/docs/12/sql-altertsconfig.html) | 63 | 8137 | ref/alter_tsconfig.sgml | 待认领 |  |  |  | 
617 | [ALTER TEXT SEARCH DICTIONARY](http://www.postgres.cn/docs/12/sql-altertsdictionary.html) | [en](https://www.postgresql.org/docs/12/sql-altertsdictionary.html) | 53 | 6458 | ref/alter_tsdictionary.sgml | 待认领 |  |  |  | 
618 | [ALTER TEXT SEARCH PARSER](http://www.postgres.cn/docs/12/sql-altertsparser.html) | [en](https://www.postgresql.org/docs/12/sql-altertsparser.html) | 19 | 4279 | ref/alter_tsparser.sgml | 待认领 |  |  |  | 
619 | [ALTER TEXT SEARCH TEMPLATE](http://www.postgres.cn/docs/12/sql-altertstemplate.html) | [en](https://www.postgresql.org/docs/12/sql-altertstemplate.html) | 19 | 4218 | ref/alter_tstemplate.sgml | 待认领 |  |  |  | 
620 | [ALTER TRIGGER](http://www.postgres.cn/docs/12/sql-altertrigger.html) | [en](https://www.postgresql.org/docs/12/sql-altertrigger.html) | 35 | 5216 | ref/alter_trigger.sgml | 待认领 |  |  |  | 
621 | [ALTER TYPE](http://www.postgres.cn/docs/12/sql-altertype.html) | [en](https://www.postgresql.org/docs/12/sql-altertype.html) | 135 | 12637 | ref/alter_type.sgml | 待认领 |  |  |  | 
622 | [ALTER USER](http://www.postgres.cn/docs/12/sql-alteruser.html) | [en](https://www.postgresql.org/docs/12/sql-alteruser.html) | 37 | 4959 | ref/alter_user.sgml | 待认领 |  |  |  | 
623 | [ALTER USER MAPPING](http://www.postgres.cn/docs/12/sql-alterusermapping.html) | [en](https://www.postgresql.org/docs/12/sql-alterusermapping.html) | 34 | 5687 | ref/alter_user_mapping.sgml | 待认领 |  |  |  | 
624 | [ALTER VIEW](http://www.postgres.cn/docs/12/sql-alterview.html) | [en](https://www.postgresql.org/docs/12/sql-alterview.html) | 63 | 8256 | ref/alter_view.sgml | 待认领 |  |  |  | 
625 | [ANALYZE](http://www.postgres.cn/docs/12/sql-analyze.html) | [en](https://www.postgresql.org/docs/12/sql-analyze.html) | 64 | 12950 | ref/analyze.sgml | 待认领 |  |  |  | 
626 | [BEGIN](http://www.postgres.cn/docs/12/sql-begin.html) | [en](https://www.postgresql.org/docs/12/sql-begin.html) | 64 | 7056 | ref/begin.sgml | 待认领 |  |  |  | 
627 | [CALL](http://www.postgres.cn/docs/12/sql-call.html) | [en](https://www.postgresql.org/docs/12/sql-call.html) | 25 | 4471 | ref/call.sgml | 待认领 |  |  |  | 
628 | [CHECKPOINT](http://www.postgres.cn/docs/12/sql-checkpoint.html) | [en](https://www.postgresql.org/docs/12/sql-checkpoint.html) | 23 | 3566 | ref/checkpoint.sgml | 待认领 |  |  |  | 
629 | [CLOSE](http://www.postgres.cn/docs/12/sql-close.html) | [en](https://www.postgresql.org/docs/12/sql-close.html) | 39 | 5148 | ref/close.sgml | 待认领 |  |  |  | 
630 | [CLUSTER](http://www.postgres.cn/docs/12/sql-cluster.html) | [en](https://www.postgresql.org/docs/12/sql-cluster.html) | 101 | 9024 | ref/cluster.sgml | 待认领 |  |  |  | 
631 | [COMMENT](http://www.postgres.cn/docs/12/sql-comment.html) | [en](https://www.postgresql.org/docs/12/sql-comment.html) | 178 | 17215 | ref/comment.sgml | 待认领 |  |  |  | 
632 | [COMMIT](http://www.postgres.cn/docs/12/sql-commit.html) | [en](https://www.postgresql.org/docs/12/sql-commit.html) | 25 | 4514 | ref/commit.sgml | 待认领 |  |  |  | 
633 | [COMMIT PREPARED](http://www.postgres.cn/docs/12/sql-commit-prepared.html) | [en](https://www.postgresql.org/docs/12/sql-commit-prepared.html) | 26 | 4293 | ref/commit_prepared.sgml | 待认领 |  |  |  | 
634 | [COPY](http://www.postgres.cn/docs/12/sql-copy.html) | [en](https://www.postgresql.org/docs/12/sql-copy.html) | 509 | 42148 | ref/copy.sgml | 待认领 |  |  |  | 
635 | [CREATE ACCESS METHOD](http://www.postgres.cn/docs/12/sql-create-access-method.html) | [en](https://www.postgresql.org/docs/12/sql-create-access-method.html) | 26 | 5430 | ref/create_access_method.sgml | 待认领 |  |  |  | 
636 | [CREATE AGGREGATE](http://www.postgres.cn/docs/12/sql-createaggregate.html) | [en](https://www.postgresql.org/docs/12/sql-createaggregate.html) | 374 | 35433 | ref/create_aggregate.sgml | 待认领 |  |  |  | 
637 | [CREATE CAST](http://www.postgres.cn/docs/12/sql-createcast.html) | [en](https://www.postgresql.org/docs/12/sql-createcast.html) | 196 | 18185 | ref/create_cast.sgml | 待认领 |  |  |  | 
638 | [CREATE COLLATION](http://www.postgres.cn/docs/12/sql-createcollation.html) | [en](https://www.postgresql.org/docs/12/sql-createcollation.html) | 87 | 9458 | ref/create_collation.sgml | 待认领 |  |  |  | 
639 | [CREATE CONVERSION](http://www.postgres.cn/docs/12/sql-createconversion.html) | [en](https://www.postgresql.org/docs/12/sql-createconversion.html) | 52 | 6350 | ref/create_conversion.sgml | 待认领 |  |  |  | 
640 | [CREATE DATABASE](http://www.postgres.cn/docs/12/sql-createdatabase.html) | [en](https://www.postgresql.org/docs/12/sql-createdatabase.html) | 98 | 13351 | ref/create_database.sgml | 待认领 |  |  |  | 
641 | [CREATE DOMAIN](http://www.postgres.cn/docs/12/sql-createdomain.html) | [en](https://www.postgresql.org/docs/12/sql-createdomain.html) | 109 | 10652 | ref/create_domain.sgml | 待认领 |  |  |  | 
642 | [CREATE EVENT TRIGGER](http://www.postgres.cn/docs/12/sql-createeventtrigger.html) | [en](https://www.postgresql.org/docs/12/sql-createeventtrigger.html) | 56 | 6916 | ref/create_event_trigger.sgml | 待认领 |  |  |  | 
643 | [CREATE EXTENSION](http://www.postgres.cn/docs/12/sql-createextension.html) | [en](https://www.postgresql.org/docs/12/sql-createextension.html) | 99 | 10108 | ref/create_extension.sgml | 待认领 |  |  |  | 
644 | [CREATE FOREIGN DATA WRAPPER](http://www.postgres.cn/docs/12/sql-createforeigndatawrapper.html) | [en](https://www.postgresql.org/docs/12/sql-createforeigndatawrapper.html) | 65 | 7967 | ref/create_foreign_data_wrapper.sgml | 待认领 |  |  |  | 
645 | [CREATE FOREIGN TABLE](http://www.postgres.cn/docs/12/sql-createforeigntable.html) | [en](https://www.postgresql.org/docs/12/sql-createforeigntable.html) | 180 | 17051 | ref/create_foreign_table.sgml | 待认领 |  |  |  | 
646 | [CREATE FUNCTION](http://www.postgres.cn/docs/12/sql-createfunction.html) | [en](https://www.postgresql.org/docs/12/sql-createfunction.html) | 211 | 32766 | ref/create_function.sgml | 待认领 |  |  |  | 
647 | [CREATE GROUP](http://www.postgres.cn/docs/12/sql-creategroup.html) | [en](https://www.postgresql.org/docs/12/sql-creategroup.html) | 25 | 3899 | ref/create_group.sgml | 待认领 |  |  |  | 
648 | [CREATE INDEX](http://www.postgres.cn/docs/12/sql-createindex.html) | [en](https://www.postgresql.org/docs/12/sql-createindex.html) | 341 | 33843 | ref/create_index.sgml | 待认领 |  |  |  | 
649 | [CREATE LANGUAGE](http://www.postgres.cn/docs/12/sql-createlanguage.html) | [en](https://www.postgresql.org/docs/12/sql-createlanguage.html) | 140 | 14131 | ref/create_language.sgml | 待认领 |  |  |  | 
650 | [CREATE MATERIALIZED VIEW](http://www.postgres.cn/docs/12/sql-creatematerializedview.html) | [en](https://www.postgresql.org/docs/12/sql-creatematerializedview.html) | 52 | 8136 | ref/create_materialized_view.sgml | 待认领 |  |  |  | 
651 | [CREATE OPERATOR](http://www.postgres.cn/docs/12/sql-createoperator.html) | [en](https://www.postgresql.org/docs/12/sql-createoperator.html) | 124 | 11479 | ref/create_operator.sgml | 待认领 |  |  |  | 
652 | [CREATE OPERATOR CLASS](http://www.postgres.cn/docs/12/sql-createopclass.html) | [en](https://www.postgresql.org/docs/12/sql-createopclass.html) | 121 | 13030 | ref/create_opclass.sgml | 待认领 |  |  |  | 
653 | [CREATE OPERATOR FAMILY](http://www.postgres.cn/docs/12/sql-createopfamily.html) | [en](https://www.postgresql.org/docs/12/sql-createopfamily.html) | 35 | 5842 | ref/create_opfamily.sgml | 待认领 |  |  |  | 
654 | [CREATE POLICY](http://www.postgres.cn/docs/12/sql-createpolicy.html) | [en](https://www.postgresql.org/docs/12/sql-createpolicy.html) | 224 | 25877 | ref/create_policy.sgml | 待认领 |  |  |  | 
655 | [CREATE PROCEDURE](http://www.postgres.cn/docs/12/sql-createprocedure.html) | [en](https://www.postgresql.org/docs/12/sql-createprocedure.html) | 78 | 14224 | ref/create_procedure.sgml | 待认领 |  |  |  | 
656 | [CREATE PUBLICATION](http://www.postgres.cn/docs/12/sql-createpublication.html) | [en](https://www.postgresql.org/docs/12/sql-createpublication.html) | 80 | 7987 | ref/create_publication.sgml | 待认领 |  |  |  | 
657 | [CREATE ROLE](http://www.postgres.cn/docs/12/sql-createrole.html) | [en](https://www.postgresql.org/docs/12/sql-createrole.html) | 118 | 20723 | ref/create_role.sgml | 待认领 |  |  |  | 
658 | [CREATE RULE](http://www.postgres.cn/docs/12/sql-createrule.html) | [en](https://www.postgresql.org/docs/12/sql-createrule.html) | 146 | 13287 | ref/create_rule.sgml | 待认领 |  |  |  | 
659 | [CREATE SCHEMA](http://www.postgres.cn/docs/12/sql-createschema.html) | [en](https://www.postgresql.org/docs/12/sql-createschema.html) | 103 | 9324 | ref/create_schema.sgml | 待认领 |  |  |  | 
660 | [CREATE SEQUENCE](http://www.postgres.cn/docs/12/sql-createsequence.html) | [en](https://www.postgresql.org/docs/12/sql-createsequence.html) | 163 | 14668 | ref/create_sequence.sgml | 待认领 |  |  |  | 
661 | [CREATE SERVER](http://www.postgres.cn/docs/12/sql-createserver.html) | [en](https://www.postgresql.org/docs/12/sql-createserver.html) | 44 | 6744 | ref/create_server.sgml | 待认领 |  |  |  | 
662 | [CREATE STATISTICS](http://www.postgres.cn/docs/12/sql-createstatistics.html) | [en](https://www.postgresql.org/docs/12/sql-createstatistics.html) | 89 | 7795 | ref/create_statistics.sgml | 待认领 |  |  |  | 
663 | [CREATE SUBSCRIPTION](http://www.postgres.cn/docs/12/sql-createsubscription.html) | [en](https://www.postgresql.org/docs/12/sql-createsubscription.html) | 102 | 11090 | ref/create_subscription.sgml | 待认领 |  |  |  | 
664 | [CREATE TABLE](http://www.postgres.cn/docs/12/sql-createtable.html) | [en](https://www.postgresql.org/docs/12/sql-createtable.html) | 845 | 85684 | ref/create_table.sgml | 待认领 |  |  |  | 
665 | [CREATE TABLE AS](http://www.postgres.cn/docs/12/sql-createtableas.html) | [en](https://www.postgresql.org/docs/12/sql-createtableas.html) | 121 | 13257 | ref/create_table_as.sgml | 待认领 |  |  |  | 
666 | [CREATE TABLESPACE](http://www.postgres.cn/docs/12/sql-createtablespace.html) | [en](https://www.postgresql.org/docs/12/sql-createtablespace.html) | 66 | 7887 | ref/create_tablespace.sgml | 待认领 |  |  |  | 
667 | [CREATE TEXT SEARCH CONFIGURATION](http://www.postgres.cn/docs/12/sql-createtsconfig.html) | [en](https://www.postgresql.org/docs/12/sql-createtsconfig.html) | 36 | 5298 | ref/create_tsconfig.sgml | 待认领 |  |  |  | 
668 | [CREATE TEXT SEARCH DICTIONARY](http://www.postgres.cn/docs/12/sql-createtsdictionary.html) | [en](https://www.postgresql.org/docs/12/sql-createtsdictionary.html) | 42 | 5504 | ref/create_tsdictionary.sgml | 待认领 |  |  |  | 
669 | [CREATE TEXT SEARCH PARSER](http://www.postgres.cn/docs/12/sql-createtsparser.html) | [en](https://www.postgresql.org/docs/12/sql-createtsparser.html) | 46 | 6043 | ref/create_tsparser.sgml | 待认领 |  |  |  | 
670 | [CREATE TEXT SEARCH TEMPLATE](http://www.postgres.cn/docs/12/sql-createtstemplate.html) | [en](https://www.postgresql.org/docs/12/sql-createtstemplate.html) | 39 | 5350 | ref/create_tstemplate.sgml | 待认领 |  |  |  | 
671 | [CREATE TRANSFORM](http://www.postgres.cn/docs/12/sql-createtransform.html) | [en](https://www.postgresql.org/docs/12/sql-createtransform.html) | 92 | 8976 | ref/create_transform.sgml | 待认领 |  |  |  | 
672 | [CREATE TRIGGER](http://www.postgres.cn/docs/12/sql-createtrigger.html) | [en](https://www.postgresql.org/docs/12/sql-createtrigger.html) | 193 | 29308 | ref/create_trigger.sgml | 待认领 |  |  |  | 
673 | [CREATE TYPE](http://www.postgres.cn/docs/12/sql-createtype.html) | [en](https://www.postgresql.org/docs/12/sql-createtype.html) | 494 | 39284 | ref/create_type.sgml | 待认领 |  |  |  | 
674 | [CREATE USER](http://www.postgres.cn/docs/12/sql-createuser.html) | [en](https://www.postgresql.org/docs/12/sql-createuser.html) | 33 | 4381 | ref/create_user.sgml | 待认领 |  |  |  | 
675 | [CREATE USER MAPPING](http://www.postgres.cn/docs/12/sql-createusermapping.html) | [en](https://www.postgresql.org/docs/12/sql-createusermapping.html) | 34 | 5906 | ref/create_user_mapping.sgml | 待认领 |  |  |  | 
676 | [CREATE VIEW](http://www.postgres.cn/docs/12/sql-createview.html) | [en](https://www.postgresql.org/docs/12/sql-createview.html) | 245 | 21001 | ref/create_view.sgml | 待认领 |  |  |  | 
677 | [DEALLOCATE](http://www.postgres.cn/docs/12/sql-deallocate.html) | [en](https://www.postgresql.org/docs/12/sql-deallocate.html) | 19 | 3808 | ref/deallocate.sgml | 待认领 |  |  |  | 
678 | [DECLARE](http://www.postgres.cn/docs/12/sql-declare.html) | [en](https://www.postgresql.org/docs/12/sql-declare.html) | 151 | 14962 | ref/declare.sgml | 待认领 |  |  |  | 
679 | [DELETE](http://www.postgres.cn/docs/12/sql-delete.html) | [en](https://www.postgresql.org/docs/12/sql-delete.html) | 125 | 11432 | ref/delete.sgml | 待认领 |  |  |  | 
680 | [DISCARD](http://www.postgres.cn/docs/12/sql-discard.html) | [en](https://www.postgresql.org/docs/12/sql-discard.html) | 38 | 4478 | ref/discard.sgml | 待认领 |  |  |  | 
681 | [DO](http://www.postgres.cn/docs/12/sql-do.html) | [en](https://www.postgresql.org/docs/12/sql-do.html) | 43 | 5268 | ref/do.sgml | 待认领 |  |  |  | 
682 | [DROP ACCESS METHOD](http://www.postgres.cn/docs/12/sql-drop-access-method.html) | [en](https://www.postgresql.org/docs/12/sql-drop-access-method.html) | 20 | 4237 | ref/drop_access_method.sgml | 待认领 |  |  |  | 
683 | [DROP AGGREGATE](http://www.postgres.cn/docs/12/sql-dropaggregate.html) | [en](https://www.postgresql.org/docs/12/sql-dropaggregate.html) | 51 | 6795 | ref/drop_aggregate.sgml | 待认领 |  |  |  | 
684 | [DROP CAST](http://www.postgres.cn/docs/12/sql-dropcast.html) | [en](https://www.postgresql.org/docs/12/sql-dropcast.html) | 23 | 4252 | ref/drop_cast.sgml | 待认领 |  |  |  | 
685 | [DROP COLLATION](http://www.postgres.cn/docs/12/sql-dropcollation.html) | [en](https://www.postgresql.org/docs/12/sql-dropcollation.html) | 25 | 4543 | ref/drop_collation.sgml | 待认领 |  |  |  | 
686 | [DROP CONVERSION](http://www.postgres.cn/docs/12/sql-dropconversion.html) | [en](https://www.postgresql.org/docs/12/sql-dropconversion.html) | 23 | 4366 | ref/drop_conversion.sgml | 待认领 |  |  |  | 
687 | [DROP DATABASE](http://www.postgres.cn/docs/12/sql-dropdatabase.html) | [en](https://www.postgresql.org/docs/12/sql-dropdatabase.html) | 23 | 4236 | ref/drop_database.sgml | 待认领 |  |  |  | 
688 | [DROP DOMAIN](http://www.postgres.cn/docs/12/sql-dropdomain.html) | [en](https://www.postgresql.org/docs/12/sql-dropdomain.html) | 24 | 4353 | ref/drop_domain.sgml | 待认领 |  |  |  | 
689 | [DROP EVENT TRIGGER](http://www.postgres.cn/docs/12/sql-dropeventtrigger.html) | [en](https://www.postgresql.org/docs/12/sql-dropeventtrigger.html) | 23 | 4399 | ref/drop_event_trigger.sgml | 待认领 |  |  |  | 
690 | [DROP EXTENSION](http://www.postgres.cn/docs/12/sql-dropextension.html) | [en](https://www.postgresql.org/docs/12/sql-dropextension.html) | 32 | 4946 | ref/drop_extension.sgml | 待认领 |  |  |  | 
691 | [DROP FOREIGN DATA WRAPPER](http://www.postgres.cn/docs/12/sql-dropforeigndatawrapper.html) | [en](https://www.postgresql.org/docs/12/sql-dropforeigndatawrapper.html) | 25 | 4715 | ref/drop_foreign_data_wrapper.sgml | 待认领 |  |  |  | 
692 | [DROP FOREIGN TABLE](http://www.postgres.cn/docs/12/sql-dropforeigntable.html) | [en](https://www.postgresql.org/docs/12/sql-dropforeigntable.html) | 26 | 4668 | ref/drop_foreign_table.sgml | 待认领 |  |  |  | 
693 | [DROP FUNCTION](http://www.postgres.cn/docs/12/sql-dropfunction.html) | [en](https://www.postgresql.org/docs/12/sql-dropfunction.html) | 57 | 7127 | ref/drop_function.sgml | 待认领 |  |  |  | 
694 | [DROP GROUP](http://www.postgres.cn/docs/12/sql-dropgroup.html) | [en](https://www.postgresql.org/docs/12/sql-dropgroup.html) | 9 | 2985 | ref/drop_group.sgml | 待认领 |  |  |  | 
695 | [DROP INDEX](http://www.postgres.cn/docs/12/sql-dropindex.html) | [en](https://www.postgresql.org/docs/12/sql-dropindex.html) | 38 | 5359 | ref/drop_index.sgml | 待认领 |  |  |  | 
696 | [DROP LANGUAGE](http://www.postgres.cn/docs/12/sql-droplanguage.html) | [en](https://www.postgresql.org/docs/12/sql-droplanguage.html) | 29 | 4939 | ref/drop_language.sgml | 待认领 |  |  |  | 
697 | [DROP MATERIALIZED VIEW](http://www.postgres.cn/docs/12/sql-dropmaterializedview.html) | [en](https://www.postgresql.org/docs/12/sql-dropmaterializedview.html) | 23 | 4724 | ref/drop_materialized_view.sgml | 待认领 |  |  |  | 
698 | [DROP OPERATOR](http://www.postgres.cn/docs/12/sql-dropoperator.html) | [en](https://www.postgresql.org/docs/12/sql-dropoperator.html) | 45 | 5598 | ref/drop_operator.sgml | 待认领 |  |  |  | 
699 | [DROP OPERATOR CLASS](http://www.postgres.cn/docs/12/sql-dropopclass.html) | [en](https://www.postgresql.org/docs/12/sql-dropopclass.html) | 40 | 5809 | ref/drop_opclass.sgml | 待认领 |  |  |  | 
700 | [DROP OPERATOR FAMILY](http://www.postgres.cn/docs/12/sql-dropopfamily.html) | [en](https://www.postgresql.org/docs/12/sql-dropopfamily.html) | 35 | 5594 | ref/drop_opfamily.sgml | 待认领 |  |  |  | 
701 | [DROP OWNED](http://www.postgres.cn/docs/12/sql-drop-owned.html) | [en](https://www.postgresql.org/docs/12/sql-drop-owned.html) | 35 | 5247 | ref/drop_owned.sgml | 待认领 |  |  |  | 
702 | [DROP POLICY](http://www.postgres.cn/docs/12/sql-droppolicy.html) | [en](https://www.postgresql.org/docs/12/sql-droppolicy.html) | 25 | 4601 | ref/drop_policy.sgml | 待认领 |  |  |  | 
703 | [DROP PROCEDURE](http://www.postgres.cn/docs/12/sql-dropprocedure.html) | [en](https://www.postgresql.org/docs/12/sql-dropprocedure.html) | 26 | 6014 | ref/drop_procedure.sgml | 待认领 |  |  |  | 
704 | [DROP PUBLICATION](http://www.postgres.cn/docs/12/sql-droppublication.html) | [en](https://www.postgresql.org/docs/12/sql-droppublication.html) | 21 | 4073 | ref/drop_publication.sgml | 待认领 |  |  |  | 
705 | [DROP ROLE](http://www.postgres.cn/docs/12/sql-droprole.html) | [en](https://www.postgresql.org/docs/12/sql-droprole.html) | 34 | 5447 | ref/drop_role.sgml | 待认领 |  |  |  | 
706 | [DROP ROUTINE](http://www.postgres.cn/docs/12/sql-droproutine.html) | [en](https://www.postgresql.org/docs/12/sql-droproutine.html) | 18 | 4846 | ref/drop_routine.sgml | 待认领 |  |  |  | 
707 | [DROP RULE](http://www.postgres.cn/docs/12/sql-droprule.html) | [en](https://www.postgresql.org/docs/12/sql-droprule.html) | 26 | 4447 | ref/drop_rule.sgml | 待认领 |  |  |  | 
708 | [DROP SCHEMA](http://www.postgres.cn/docs/12/sql-dropschema.html) | [en](https://www.postgresql.org/docs/12/sql-dropschema.html) | 32 | 4800 | ref/drop_schema.sgml | 待认领 |  |  |  | 
709 | [DROP SEQUENCE](http://www.postgres.cn/docs/12/sql-dropsequence.html) | [en](https://www.postgresql.org/docs/12/sql-dropsequence.html) | 26 | 4459 | ref/drop_sequence.sgml | 待认领 |  |  |  | 
710 | [DROP SERVER](http://www.postgres.cn/docs/12/sql-dropserver.html) | [en](https://www.postgresql.org/docs/12/sql-dropserver.html) | 24 | 4456 | ref/drop_server.sgml | 待认领 |  |  |  | 
711 | [DROP STATISTICS](http://www.postgres.cn/docs/12/sql-dropstatistics.html) | [en](https://www.postgresql.org/docs/12/sql-dropstatistics.html) | 19 | 3860 | ref/drop_statistics.sgml | 待认领 |  |  |  | 
712 | [DROP SUBSCRIPTION](http://www.postgres.cn/docs/12/sql-dropsubscription.html) | [en](https://www.postgresql.org/docs/12/sql-dropsubscription.html) | 35 | 5398 | ref/drop_subscription.sgml | 待认领 |  |  |  | 
713 | [DROP TABLE](http://www.postgres.cn/docs/12/sql-droptable.html) | [en](https://www.postgresql.org/docs/12/sql-droptable.html) | 32 | 5202 | ref/drop_table.sgml | 待认领 |  |  |  | 
714 | [DROP TABLESPACE](http://www.postgres.cn/docs/12/sql-droptablespace.html) | [en](https://www.postgresql.org/docs/12/sql-droptablespace.html) | 25 | 4497 | ref/drop_tablespace.sgml | 待认领 |  |  |  | 
715 | [DROP TEXT SEARCH CONFIGURATION](http://www.postgres.cn/docs/12/sql-droptsconfig.html) | [en](https://www.postgresql.org/docs/12/sql-droptsconfig.html) | 29 | 4886 | ref/drop_tsconfig.sgml | 待认领 |  |  |  | 
716 | [DROP TEXT SEARCH DICTIONARY](http://www.postgres.cn/docs/12/sql-droptsdictionary.html) | [en](https://www.postgresql.org/docs/12/sql-droptsdictionary.html) | 28 | 4811 | ref/drop_tsdictionary.sgml | 待认领 |  |  |  | 
717 | [DROP TEXT SEARCH PARSER](http://www.postgres.cn/docs/12/sql-droptsparser.html) | [en](https://www.postgresql.org/docs/12/sql-droptsparser.html) | 28 | 4794 | ref/drop_tsparser.sgml | 待认领 |  |  |  | 
718 | [DROP TEXT SEARCH TEMPLATE](http://www.postgres.cn/docs/12/sql-droptstemplate.html) | [en](https://www.postgresql.org/docs/12/sql-droptstemplate.html) | 28 | 4737 | ref/drop_tstemplate.sgml | 待认领 |  |  |  | 
719 | [DROP TRANSFORM](http://www.postgres.cn/docs/12/sql-droptransform.html) | [en](https://www.postgresql.org/docs/12/sql-droptransform.html) | 29 | 4793 | ref/drop_transform.sgml | 待认领 |  |  |  | 
720 | [DROP TRIGGER](http://www.postgres.cn/docs/12/sql-droptrigger.html) | [en](https://www.postgresql.org/docs/12/sql-droptrigger.html) | 30 | 4709 | ref/drop_trigger.sgml | 待认领 |  |  |  | 
721 | [DROP TYPE](http://www.postgres.cn/docs/12/sql-droptype.html) | [en](https://www.postgresql.org/docs/12/sql-droptype.html) | 26 | 4544 | ref/drop_type.sgml | 待认领 |  |  |  | 
722 | [DROP USER](http://www.postgres.cn/docs/12/sql-dropuser.html) | [en](https://www.postgresql.org/docs/12/sql-dropuser.html) | 11 | 3096 | ref/drop_user.sgml | 待认领 |  |  |  | 
723 | [DROP USER MAPPING](http://www.postgres.cn/docs/12/sql-dropusermapping.html) | [en](https://www.postgresql.org/docs/12/sql-dropusermapping.html) | 27 | 4690 | ref/drop_user_mapping.sgml | 待认领 |  |  |  | 
724 | [DROP VIEW](http://www.postgres.cn/docs/12/sql-dropview.html) | [en](https://www.postgresql.org/docs/12/sql-dropview.html) | 24 | 4381 | ref/drop_view.sgml | 待认领 |  |  |  | 
725 | [END](http://www.postgres.cn/docs/12/sql-end.html) | [en](https://www.postgresql.org/docs/12/sql-end.html) | 26 | 4687 | ref/end.sgml | 待认领 |  |  |  | 
726 | [EXECUTE](http://www.postgres.cn/docs/12/sql-execute.html) | [en](https://www.postgresql.org/docs/12/sql-execute.html) | 29 | 4920 | ref/execute.sgml | 待认领 |  |  |  | 
727 | [EXPLAIN](http://www.postgres.cn/docs/12/sql-explain.html) | [en](https://www.postgresql.org/docs/12/sql-explain.html) | 176 | 17176 | ref/explain.sgml | 待认领 |  |  |  | 
728 | [FETCH](http://www.postgres.cn/docs/12/sql-fetch.html) | [en](https://www.postgresql.org/docs/12/sql-fetch.html) | 165 | 14455 | ref/fetch.sgml | 待认领 |  |  |  | 
729 | [GRANT](http://www.postgres.cn/docs/12/sql-grant.html) | [en](https://www.postgresql.org/docs/12/sql-grant.html) | 169 | 19617 | ref/grant.sgml | 待认领 |  |  |  | 
730 | [IMPORT FOREIGN SCHEMA](http://www.postgres.cn/docs/12/sql-importforeignschema.html) | [en](https://www.postgresql.org/docs/12/sql-importforeignschema.html) | 53 | 6569 | ref/import_foreign_schema.sgml | 待认领 |  |  |  | 
731 | [INSERT](http://www.postgres.cn/docs/12/sql-insert.html) | [en](https://www.postgresql.org/docs/12/sql-insert.html) | 376 | 30269 | ref/insert.sgml | 待认领 |  |  |  | 
732 | [LISTEN](http://www.postgres.cn/docs/12/sql-listen.html) | [en](https://www.postgresql.org/docs/12/sql-listen.html) | 29 | 5582 | ref/listen.sgml | 待认领 |  |  |  | 
733 | [LOAD](http://www.postgres.cn/docs/12/sql-load.html) | [en](https://www.postgresql.org/docs/12/sql-load.html) | 26 | 4199 | ref/load.sgml | 待认领 |  |  |  | 
734 | [LOCK](http://www.postgres.cn/docs/12/sql-lock.html) | [en](https://www.postgresql.org/docs/12/sql-lock.html) | 126 | 11966 | ref/lock.sgml | 待认领 |  |  |  | 
735 | [MOVE](http://www.postgres.cn/docs/12/sql-move.html) | [en](https://www.postgresql.org/docs/12/sql-move.html) | 57 | 4905 | ref/move.sgml | 待认领 |  |  |  | 
736 | [NOTIFY](http://www.postgres.cn/docs/12/sql-notify.html) | [en](https://www.postgresql.org/docs/12/sql-notify.html) | 52 | 10295 | ref/notify.sgml | 待认领 |  |  |  | 
737 | [PREPARE](http://www.postgres.cn/docs/12/sql-prepare.html) | [en](https://www.postgresql.org/docs/12/sql-prepare.html) | 61 | 11326 | ref/prepare.sgml | 待认领 |  |  |  | 
738 | [PREPARE TRANSACTION](http://www.postgres.cn/docs/12/sql-prepare-transaction.html) | [en](https://www.postgresql.org/docs/12/sql-prepare-transaction.html) | 71 | 8341 | ref/prepare_transaction.sgml | 待认领 |  |  |  | 
739 | [REASSIGN OWNED](http://www.postgres.cn/docs/12/sql-reassign-owned.html) | [en](https://www.postgresql.org/docs/12/sql-reassign-owned.html) | 36 | 5490 | ref/reassign_owned.sgml | 待认领 |  |  |  | 
740 | [REFRESH MATERIALIZED VIEW](http://www.postgres.cn/docs/12/sql-refreshmaterializedview.html) | [en](https://www.postgresql.org/docs/12/sql-refreshmaterializedview.html) | 49 | 6278 | ref/refresh_materialized_view.sgml | 待认领 |  |  |  | 
741 | [REINDEX](http://www.postgres.cn/docs/12/sql-reindex.html) | [en](https://www.postgresql.org/docs/12/sql-reindex.html) | 178 | 18401 | ref/reindex.sgml | 待认领 |  |  |  | 
742 | [RELEASE SAVEPOINT](http://www.postgres.cn/docs/12/sql-release-savepoint.html) | [en](https://www.postgresql.org/docs/12/sql-release-savepoint.html) | 38 | 5059 | ref/release_savepoint.sgml | 待认领 |  |  |  | 
743 | [RESET](http://www.postgres.cn/docs/12/sql-reset.html) | [en](https://www.postgresql.org/docs/12/sql-reset.html) | 36 | 4997 | ref/reset.sgml | 待认领 |  |  |  | 
744 | [REVOKE](http://www.postgres.cn/docs/12/sql-revoke.html) | [en](https://www.postgresql.org/docs/12/sql-revoke.html) | 191 | 14452 | ref/revoke.sgml | 待认领 |  |  |  | 
745 | [ROLLBACK](http://www.postgres.cn/docs/12/sql-rollback.html) | [en](https://www.postgresql.org/docs/12/sql-rollback.html) | 23 | 4576 | ref/rollback.sgml | 待认领 |  |  |  | 
746 | [ROLLBACK PREPARED](http://www.postgres.cn/docs/12/sql-rollback-prepared.html) | [en](https://www.postgresql.org/docs/12/sql-rollback-prepared.html) | 27 | 4437 | ref/rollback_prepared.sgml | 待认领 |  |  |  | 
747 | [ROLLBACK TO SAVEPOINT](http://www.postgres.cn/docs/12/sql-rollback-to.html) | [en](https://www.postgresql.org/docs/12/sql-rollback-to.html) | 64 | 6440 | ref/rollback_to.sgml | 待认领 |  |  |  | 
748 | [SAVEPOINT](http://www.postgres.cn/docs/12/sql-savepoint.html) | [en](https://www.postgresql.org/docs/12/sql-savepoint.html) | 49 | 5753 | ref/savepoint.sgml | 待认领 |  |  |  | 
749 | [SECURITY LABEL](http://www.postgres.cn/docs/12/sql-security-label.html) | [en](https://www.postgresql.org/docs/12/sql-security-label.html) | 80 | 10073 | ref/security_label.sgml | 待认领 |  |  |  | 
750 | [SELECT](http://www.postgres.cn/docs/12/sql-select.html) | [en](https://www.postgresql.org/docs/12/sql-select.html) | 1251 | 96704 | ref/select.sgml | 检查中 | jingsam |  |  | 
751 | [SELECT INTO](http://www.postgres.cn/docs/12/sql-selectinto.html) | [en](https://www.postgresql.org/docs/12/sql-selectinto.html) | 60 | 8123 | ref/select_into.sgml | 待认领 |  |  |  | 
752 | [SET](http://www.postgres.cn/docs/12/sql-set.html) | [en](https://www.postgresql.org/docs/12/sql-set.html) | 130 | 12057 | ref/set.sgml | 待认领 |  |  |  | 
753 | [SET CONSTRAINTS](http://www.postgres.cn/docs/12/sql-set-constraints.html) | [en](https://www.postgresql.org/docs/12/sql-set-constraints.html) | 60 | 6432 | ref/set_constraints.sgml | 待认领 |  |  |  | 
754 | [SET ROLE](http://www.postgres.cn/docs/12/sql-set-role.html) | [en](https://www.postgresql.org/docs/12/sql-set-role.html) | 70 | 6743 | ref/set_role.sgml | 待认领 |  |  |  | 
755 | [SET SESSION AUTHORIZATION](http://www.postgres.cn/docs/12/sql-set-session-authorization.html) | [en](https://www.postgresql.org/docs/12/sql-set-session-authorization.html) | 57 | 5813 | ref/set_session_auth.sgml | 待认领 |  |  |  | 
756 | [SET TRANSACTION](http://www.postgres.cn/docs/12/sql-set-transaction.html) | [en](https://www.postgresql.org/docs/12/sql-set-transaction.html) | 147 | 11973 | ref/set_transaction.sgml | 待认领 |  |  |  | 
757 | [SHOW](http://www.postgres.cn/docs/12/sql-show.html) | [en](https://www.postgresql.org/docs/12/sql-show.html) | 75 | 6879 | ref/show.sgml | 待认领 |  |  |  | 
758 | [START TRANSACTION](http://www.postgres.cn/docs/12/sql-start-transaction.html) | [en](https://www.postgresql.org/docs/12/sql-start-transaction.html) | 38 | 5290 | ref/start_transaction.sgml | 待认领 |  |  |  | 
759 | [TRUNCATE](http://www.postgres.cn/docs/12/sql-truncate.html) | [en](https://www.postgresql.org/docs/12/sql-truncate.html) | 95 | 9160 | ref/truncate.sgml | 待认领 |  |  |  | 
760 | [UNLISTEN](http://www.postgres.cn/docs/12/sql-unlisten.html) | [en](https://www.postgresql.org/docs/12/sql-unlisten.html) | 44 | 4832 | ref/unlisten.sgml | 待认领 |  |  |  | 
761 | [UPDATE](http://www.postgres.cn/docs/12/sql-update.html) | [en](https://www.postgresql.org/docs/12/sql-update.html) | 231 | 18557 | ref/update.sgml | 待认领 |  |  |  | 
762 | [VACUUM](http://www.postgres.cn/docs/12/sql-vacuum.html) | [en](https://www.postgresql.org/docs/12/sql-vacuum.html) | 89 | 15222 | ref/vacuum.sgml | 待认领 |  |  |  | 
763 | [VALUES](http://www.postgres.cn/docs/12/sql-values.html) | [en](https://www.postgresql.org/docs/12/sql-values.html) | 125 | 10642 | ref/values.sgml | 待认领 |  |  |  | 
764 | [PostgreSQL 客户端应用](http://www.postgres.cn/docs/12/reference-client.html) | [en](https://www.postgresql.org/docs/12/reference-client.html) | 12 | 6869 | reference.sgml | 待认领 |  |  |  | 
765 | [clusterdb](http://www.postgres.cn/docs/12/app-clusterdb.html) | [en](https://www.postgresql.org/docs/12/app-clusterdb.html) | 66 | 11554 | ref/clusterdb.sgml | 待认领 |  |  |  | 
766 | [createdb](http://www.postgres.cn/docs/12/app-createdb.html) | [en](https://www.postgresql.org/docs/12/app-createdb.html) | 82 | 13732 | ref/createdb.sgml | 待认领 |  |  |  | 
767 | [createuser](http://www.postgres.cn/docs/12/app-createuser.html) | [en](https://www.postgresql.org/docs/12/app-createuser.html) | 111 | 16648 | ref/createuser.sgml | 待认领 |  |  |  | 
768 | [dropdb](http://www.postgres.cn/docs/12/app-dropdb.html) | [en](https://www.postgresql.org/docs/12/app-dropdb.html) | 61 | 10288 | ref/dropdb.sgml | 待认领 |  |  |  | 
769 | [dropuser](http://www.postgres.cn/docs/12/app-dropuser.html) | [en](https://www.postgresql.org/docs/12/app-dropuser.html) | 58 | 10248 | ref/dropuser.sgml | 待认领 |  |  |  | 
770 | [ecpg](http://www.postgres.cn/docs/12/app-ecpg.html) | [en](https://www.postgresql.org/docs/12/app-ecpg.html) | 55 | 8580 | ref/ecpg-ref.sgml | 待认领 |  |  |  | 
771 | [pg_basebackup](http://www.postgres.cn/docs/12/app-pgbasebackup.html) | [en](https://www.postgresql.org/docs/12/app-pgbasebackup.html) | 189 | 30211 | ref/pg_basebackup.sgml | 待认领 |  |  |  | 
772 | [pgbench](http://www.postgres.cn/docs/12/pgbench.html) | [en](https://www.postgresql.org/docs/12/pgbench.html) | 462 | 72940 | ref/pgbench.sgml | 待认领 |  |  |  | 
773 | [pg_config](http://www.postgres.cn/docs/12/app-pgconfig.html) | [en](https://www.postgresql.org/docs/12/app-pgconfig.html) | 70 | 9929 | ref/pg_config-ref.sgml | 待认领 |  |  |  | 
774 | [pg_dump](http://www.postgres.cn/docs/12/app-pgdump.html) | [en](https://www.postgresql.org/docs/12/app-pgdump.html) | 334 | 55436 | ref/pg_dump.sgml | 待认领 |  |  |  | 
775 | [pg_dumpall](http://www.postgres.cn/docs/12/app-pg-dumpall.html) | [en](https://www.postgresql.org/docs/12/app-pg-dumpall.html) | 150 | 28085 | ref/pg_dumpall.sgml | 待认领 |  |  |  | 
776 | [pg_isready](http://www.postgres.cn/docs/12/app-pg-isready.html) | [en](https://www.postgresql.org/docs/12/app-pg-isready.html) | 55 | 8927 | ref/pg_isready.sgml | 待认领 |  |  |  | 
777 | [pg_receivewal](http://www.postgres.cn/docs/12/app-pgreceivewal.html) | [en](https://www.postgresql.org/docs/12/app-pgreceivewal.html) | 119 | 17796 | ref/pg_receivewal.sgml | 待认领 |  |  |  | 
778 | [pg_recvlogical](http://www.postgres.cn/docs/12/app-pgrecvlogical.html) | [en](https://www.postgresql.org/docs/12/app-pgrecvlogical.html) | 125 | 16287 | ref/pg_recvlogical.sgml | 待认领 |  |  |  | 
779 | [pg_restore](http://www.postgres.cn/docs/12/app-pgrestore.html) | [en](https://www.postgresql.org/docs/12/app-pgrestore.html) | 238 | 35799 | ref/pg_restore.sgml | 待认领 |  |  |  | 
780 | [psql](http://www.postgres.cn/docs/12/app-psql.html) | [en](https://www.postgresql.org/docs/12/app-psql.html) | 1049 | 180880 | ref/psql-ref.sgml | 待认领 |  |  |  | 
781 | [reindexdb](http://www.postgres.cn/docs/12/app-reindexdb.html) | [en](https://www.postgresql.org/docs/12/app-reindexdb.html) | 88 | 13738 | ref/reindexdb.sgml | 待认领 |  |  |  | 
782 | [vacuumdb](http://www.postgres.cn/docs/12/app-vacuumdb.html) | [en](https://www.postgresql.org/docs/12/app-vacuumdb.html) | 126 | 18204 | ref/vacuumdb.sgml | 待认领 |  |  |  | 
783 | [PostgreSQL 服务器应用](http://www.postgres.cn/docs/12/reference-server.html) | [en](https://www.postgresql.org/docs/12/reference-server.html) | 5 | 5717 | reference.sgml | 待认领 |  |  |  | 
784 | [initdb](http://www.postgres.cn/docs/12/app-initdb.html) | [en](https://www.postgresql.org/docs/12/app-initdb.html) | 95 | 18796 | ref/initdb.sgml | 待认领 |  |  |  | 
785 | [pg_archivecleanup](http://www.postgres.cn/docs/12/pgarchivecleanup.html) | [en](https://www.postgresql.org/docs/12/pgarchivecleanup.html) | 77 | 8961 | ref/pgarchivecleanup.sgml | 待认领 |  |  |  | 
786 | [pg_checksums](http://www.postgres.cn/docs/12/app-pgchecksums.html) | [en](https://www.postgresql.org/docs/12/app-pgchecksums.html) | 40 | 8383 | ref/pg_checksums.sgml | 待认领 |  |  |  | 
787 | [pg_controldata](http://www.postgres.cn/docs/12/app-pgcontroldata.html) | [en](https://www.postgresql.org/docs/12/app-pgcontroldata.html) | 10 | 4194 | ref/pg_controldata.sgml | 待认领 |  |  |  | 
788 | [pg_ctl](http://www.postgres.cn/docs/12/app-pg-ctl.html) | [en](https://www.postgresql.org/docs/12/app-pg-ctl.html) | 137 | 26929 | ref/pg_ctl-ref.sgml | 待认领 |  |  |  | 
789 | [pg_resetwal](http://www.postgres.cn/docs/12/app-pgresetwal.html) | [en](https://www.postgresql.org/docs/12/app-pgresetwal.html) | 58 | 14931 | ref/pg_resetwal.sgml | 待认领 |  |  |  | 
790 | [pg_rewind](http://www.postgres.cn/docs/12/app-pgrewind.html) | [en](https://www.postgresql.org/docs/12/app-pgrewind.html) | 64 | 14104 | ref/pg_rewind.sgml | 待认领 |  |  |  | 
791 | [pg_test_fsync](http://www.postgres.cn/docs/12/pgtestfsync.html) | [en](https://www.postgresql.org/docs/12/pgtestfsync.html) | 27 | 5414 | ref/pgtestfsync.sgml | 待认领 |  |  |  | 
792 | [pg_test_timing](http://www.postgres.cn/docs/12/pgtesttiming.html) | [en](https://www.postgresql.org/docs/12/pgtesttiming.html) | 106 | 11866 | ref/pgtesttiming.sgml | 待认领 |  |  |  | 
793 | [pg_upgrade](http://www.postgres.cn/docs/12/pgupgrade.html) | [en](https://www.postgresql.org/docs/12/pgupgrade.html) | 303 | 33524 | ref/pgupgrade.sgml | 待认领 |  |  |  | 
794 | [pg_waldump](http://www.postgres.cn/docs/12/pgwaldump.html) | [en](https://www.postgresql.org/docs/12/pgwaldump.html) | 60 | 9097 | ref/pg_waldump.sgml | 待认领 |  |  |  | 
795 | [postgres](http://www.postgres.cn/docs/12/app-postgres.html) | [en](https://www.postgresql.org/docs/12/app-postgres.html) | 179 | 31521 | ref/postgres-ref.sgml | 待认领 |  |  |  | 
796 | [postmaster](http://www.postgres.cn/docs/12/app-postmaster.html) | [en](https://www.postgresql.org/docs/12/app-postmaster.html) | 6 | 3018 | ref/postmaster.sgml | 待认领 |  |  |  | 
797 | [部分 VII. 内部](http://www.postgres.cn/docs/12/internals.html) | [en](https://www.postgresql.org/docs/12/internals.html) | 4 | 24500 | postgres.sgml | 待认领 |  |  |  | 
798 | [第 50 章 PostgreSQL内部概述](http://www.postgres.cn/docs/12/overview.html) | [en](https://www.postgresql.org/docs/12/overview.html) | 6 | 4065 | arch-dev.sgml | 待认领 |  |  |  | 
799 | [50.1. 一个查询的路径](http://www.postgres.cn/docs/12/query-path.html) | [en](https://www.postgresql.org/docs/12/query-path.html) | 20 | 4836 | arch-dev.sgml | 待认领 |  |  |  | 
800 | [50.2. 连接如何建立](http://www.postgres.cn/docs/12/connect-estab.html) | [en](https://www.postgresql.org/docs/12/connect-estab.html) | 7 | 3957 | arch-dev.sgml | 待认领 |  |  |  | 
801 | [50.3. 分析器阶段](http://www.postgres.cn/docs/12/parser-stage.html) | [en](https://www.postgresql.org/docs/12/parser-stage.html) | 30 | 7377 | arch-dev.sgml | 待认领 |  |  |  | 
802 | [50.4. PostgreSQL规则系统](http://www.postgres.cn/docs/12/rule-system.html) | [en](https://www.postgresql.org/docs/12/rule-system.html) | 13 | 3938 | arch-dev.sgml | 待认领 |  |  |  | 
803 | [50.5. 规划器/优化器](http://www.postgres.cn/docs/12/planner-optimizer.html) | [en](https://www.postgresql.org/docs/12/planner-optimizer.html) | 28 | 8472 | arch-dev.sgml | 待认领 |  |  |  | 
804 | [50.6. 执行器](http://www.postgres.cn/docs/12/executor.html) | [en](https://www.postgresql.org/docs/12/executor.html) | 12 | 6045 | arch-dev.sgml | 待认领 |  |  |  | 
805 | [第 51 章 系统目录](http://www.postgres.cn/docs/12/catalogs.html) | [en](https://www.postgresql.org/docs/12/catalogs.html) | 4 | 15101 | catalogs.sgml | 待认领 |  |  |  | 
806 | [51.1. 概述](http://www.postgres.cn/docs/12/catalogs-overview.html) | [en](https://www.postgresql.org/docs/12/catalogs-overview.html) | 6 | 14446 | catalogs.sgml | 待认领 |  |  |  | 
807 | [51.2. pg_aggregate](http://www.postgres.cn/docs/12/catalog-pg-aggregate.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-aggregate.html) | 24 | 10873 | catalogs.sgml | 待认领 |  |  |  | 
808 | [51.3. pg_am](http://www.postgres.cn/docs/12/catalog-pg-am.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-am.html) | 11 | 4726 | catalogs.sgml | 待认领 |  |  |  | 
809 | [51.4. pg_amop](http://www.postgres.cn/docs/12/catalog-pg-amop.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-amop.html) | 23 | 7862 | catalogs.sgml | 待认领 |  |  |  | 
810 | [51.5. pg_amproc](http://www.postgres.cn/docs/12/catalog-pg-amproc.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-amproc.html) | 6 | 5121 | catalogs.sgml | 待认领 |  |  |  | 
811 | [51.6. pg_attrdef](http://www.postgres.cn/docs/12/catalog-pg-attrdef.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-attrdef.html) | 4 | 4060 | catalogs.sgml | 待认领 |  |  |  | 
812 | [51.7. pg_attribute](http://www.postgres.cn/docs/12/catalog-pg-attribute.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-attribute.html) | 53 | 11465 | catalogs.sgml | 待认领 |  |  |  | 
813 | [51.8. pg_authid](http://www.postgres.cn/docs/12/catalog-pg-authid.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-authid.html) | 31 | 7611 | catalogs.sgml | 待认领 |  |  |  | 
814 | [51.9. pg_auth_members](http://www.postgres.cn/docs/12/catalog-pg-auth-members.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-auth-members.html) | 6 | 4425 | catalogs.sgml | 待认领 |  |  |  | 
815 | [51.10. pg_cast](http://www.postgres.cn/docs/12/catalog-pg-cast.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-cast.html) | 24 | 7121 | catalogs.sgml | 待认领 |  |  |  | 
816 | [51.11. pg_class](http://www.postgres.cn/docs/12/catalog-pg-class.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-class.html) | 78 | 15156 | catalogs.sgml | 待认领 |  |  |  | 
817 | [51.12. pg_collation](http://www.postgres.cn/docs/12/catalog-pg-collation.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-collation.html) | 14 | 6711 | catalogs.sgml | 待认领 |  |  |  | 
818 | [51.13. pg_constraint](http://www.postgres.cn/docs/12/catalog-pg-constraint.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-constraint.html) | 43 | 11600 | catalogs.sgml | 待认领 |  |  |  | 
819 | [51.14. pg_conversion](http://www.postgres.cn/docs/12/catalog-pg-conversion.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-conversion.html) | 6 | 4744 | catalogs.sgml | 待认领 |  |  |  | 
820 | [51.15. pg_database](http://www.postgres.cn/docs/12/catalog-pg-database.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-database.html) | 26 | 7611 | catalogs.sgml | 待认领 |  |  |  | 
821 | [51.16. pg_db_role_setting](http://www.postgres.cn/docs/12/catalog-pg-db-role-setting.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-db-role-setting.html) | 6 | 4193 | catalogs.sgml | 待认领 |  |  |  | 
822 | [51.17. pg_default_acl](http://www.postgres.cn/docs/12/catalog-pg-default-acl.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-default-acl.html) | 17 | 5416 | catalogs.sgml | 待认领 |  |  |  | 
823 | [51.18. pg_depend](http://www.postgres.cn/docs/12/catalog-pg-depend.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-depend.html) | 34 | 11705 | catalogs.sgml | 待认领 |  |  |  | 
824 | [51.19. pg_description](http://www.postgres.cn/docs/12/catalog-pg-description.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-description.html) | 8 | 4504 | catalogs.sgml | 待认领 |  |  |  | 
825 | [51.20. pg_enum](http://www.postgres.cn/docs/12/catalog-pg-enum.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-enum.html) | 8 | 4771 | catalogs.sgml | 待认领 |  |  |  | 
826 | [51.21. pg_event_trigger](http://www.postgres.cn/docs/12/catalog-pg-event-trigger.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-event-trigger.html) | 12 | 4955 | catalogs.sgml | 待认领 |  |  |  | 
827 | [51.22. pg_extension](http://www.postgres.cn/docs/12/catalog-pg-extension.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-extension.html) | 6 | 5585 | catalogs.sgml | 待认领 |  |  |  | 
828 | [51.23. pg_foreign_data_wrapper](http://www.postgres.cn/docs/12/catalog-pg-foreign-data-wrapper.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-foreign-data-wrapper.html) | 12 | 5109 | catalogs.sgml | 待认领 |  |  |  | 
829 | [51.24. pg_foreign_server](http://www.postgres.cn/docs/12/catalog-pg-foreign-server.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-foreign-server.html) | 8 | 4939 | catalogs.sgml | 待认领 |  |  |  | 
830 | [51.25. pg_foreign_table](http://www.postgres.cn/docs/12/catalog-pg-foreign-table.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-foreign-table.html) | 6 | 4120 | catalogs.sgml | 待认领 |  |  |  | 
831 | [51.26. pg_index](http://www.postgres.cn/docs/12/catalog-pg-index.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-index.html) | 26 | 9673 | catalogs.sgml | 待认领 |  |  |  | 
832 | [51.27. pg_inherits](http://www.postgres.cn/docs/12/catalog-pg-inherits.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-inherits.html) | 10 | 3947 | catalogs.sgml | 待认领 |  |  |  | 
833 | [51.28. pg_init_privs](http://www.postgres.cn/docs/12/catalog-pg-init-privs.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-init-privs.html) | 14 | 5371 | catalogs.sgml | 待认领 |  |  |  | 
834 | [51.29. pg_language](http://www.postgres.cn/docs/12/catalog-pg-language.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-language.html) | 16 | 6120 | catalogs.sgml | 待认领 |  |  |  | 
835 | [51.30. pg_largeobject](http://www.postgres.cn/docs/12/catalog-pg-largeobject.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-largeobject.html) | 10 | 5182 | catalogs.sgml | 待认领 |  |  |  | 
836 | [51.31. pg_largeobject_metadata](http://www.postgres.cn/docs/12/catalog-pg-largeobject-metadata.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-largeobject-metadata.html) | 6 | 3902 | catalogs.sgml | 待认领 |  |  |  | 
837 | [51.32. pg_namespace](http://www.postgres.cn/docs/12/catalog-pg-namespace.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-namespace.html) | 6 | 3951 | catalogs.sgml | 待认领 |  |  |  | 
838 | [51.33. pg_opclass](http://www.postgres.cn/docs/12/catalog-pg-opclass.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-opclass.html) | 8 | 6167 | catalogs.sgml | 待认领 |  |  |  | 
839 | [51.34. pg_operator](http://www.postgres.cn/docs/12/catalog-pg-operator.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-operator.html) | 11 | 7304 | catalogs.sgml | 待认领 |  |  |  | 
840 | [51.35. pg_opfamily](http://www.postgres.cn/docs/12/catalog-pg-opfamily.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-opfamily.html) | 8 | 5202 | catalogs.sgml | 待认领 |  |  |  | 
841 | [51.36. pg_partitioned_table](http://www.postgres.cn/docs/12/catalog-pg-partitioned-table.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-partitioned-table.html) | 16 | 6228 | catalogs.sgml | 待认领 |  |  |  | 
842 | [51.37. pg_pltemplate](http://www.postgres.cn/docs/12/catalog-pg-pltemplate.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-pltemplate.html) | 10 | 5368 | catalogs.sgml | 待认领 |  |  |  | 
843 | [51.38. pg_policy](http://www.postgres.cn/docs/12/catalog-pg-policy.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-policy.html) | 15 | 5344 | catalogs.sgml | 待认领 |  |  |  | 
844 | [51.39. pg_proc](http://www.postgres.cn/docs/12/catalog-pg-proc.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-proc.html) | 42 | 14238 | catalogs.sgml | 待认领 |  |  |  | 
845 | [51.40. pg_publication](http://www.postgres.cn/docs/12/catalog-pg-publication.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-publication.html) | 5 | 4783 | catalogs.sgml | 待认领 |  |  |  | 
846 | [51.41. pg_publication_rel](http://www.postgres.cn/docs/12/catalog-pg-publication-rel.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-publication-rel.html) | 4 | 3813 | catalogs.sgml | 待认领 |  |  |  | 
847 | [51.42. pg_range](http://www.postgres.cn/docs/12/catalog-pg-range.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-range.html) | 6 | 5563 | catalogs.sgml | 待认领 |  |  |  | 
848 | [51.43. pg_replication_origin](http://www.postgres.cn/docs/12/catalog-pg-replication-origin.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-replication-origin.html) | 6 | 3779 | catalogs.sgml | 待认领 |  |  |  | 
849 | [51.44. pg_rewrite](http://www.postgres.cn/docs/12/catalog-pg-rewrite.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-rewrite.html) | 20 | 5494 | catalogs.sgml | 待认领 |  |  |  | 
850 | [51.45. pg_seclabel](http://www.postgres.cn/docs/12/catalog-pg-seclabel.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-seclabel.html) | 8 | 4614 | catalogs.sgml | 待认领 |  |  |  | 
851 | [51.46. pg_sequence](http://www.postgres.cn/docs/12/catalog-pg-sequence.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-sequence.html) | 4 | 4492 | catalogs.sgml | 待认领 |  |  |  | 
852 | [51.47. pg_shdepend](http://www.postgres.cn/docs/12/catalog-pg-shdepend.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-shdepend.html) | 25 | 7255 | catalogs.sgml | 待认领 |  |  |  | 
853 | [51.48. pg_shdescription](http://www.postgres.cn/docs/12/catalog-pg-shdescription.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-shdescription.html) | 8 | 4398 | catalogs.sgml | 待认领 |  |  |  | 
854 | [51.49. pg_shseclabel](http://www.postgres.cn/docs/12/catalog-pg-shseclabel.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-shseclabel.html) | 8 | 4584 | catalogs.sgml | 待认领 |  |  |  | 
855 | [51.50. pg_statistic](http://www.postgres.cn/docs/12/catalog-pg-statistic.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-statistic.html) | 23 | 10003 | catalogs.sgml | 待认领 |  |  |  | 
856 | [51.51. pg_statistic_ext](http://www.postgres.cn/docs/12/catalog-pg-statistic-ext.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-statistic-ext.html) | 15 | 5728 | catalogs.sgml | 待认领 |  |  |  | 
857 | [51.52. pg_statistic_ext_data](http://www.postgres.cn/docs/12/catalog-pg-statistic-ext-data.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-statistic-ext-data.html) | 12 | 5035 | catalogs.sgml | 待认领 |  |  |  | 
858 | [51.53. pg_subscription](http://www.postgres.cn/docs/12/catalog-pg-subscription.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-subscription.html) | 11 | 5614 | catalogs.sgml | 待认领 |  |  |  | 
859 | [51.54. pg_subscription_rel](http://www.postgres.cn/docs/12/catalog-pg-subscription-rel.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-subscription-rel.html) | 14 | 4493 | catalogs.sgml | 待认领 |  |  |  | 
860 | [51.55. pg_tablespace](http://www.postgres.cn/docs/12/catalog-pg-tablespace.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-tablespace.html) | 10 | 4440 | catalogs.sgml | 待认领 |  |  |  | 
861 | [51.56. pg_transform](http://www.postgres.cn/docs/12/catalog-pg-transform.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-transform.html) | 11 | 4677 | catalogs.sgml | 待认领 |  |  |  | 
862 | [51.57. pg_trigger](http://www.postgres.cn/docs/12/catalog-pg-trigger.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-trigger.html) | 16 | 9051 | catalogs.sgml | 待认领 |  |  |  | 
863 | [51.58. pg_ts_config](http://www.postgres.cn/docs/12/catalog-pg-ts-config.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-ts-config.html) | 8 | 4769 | catalogs.sgml | 待认领 |  |  |  | 
864 | [51.59. pg_ts_config_map](http://www.postgres.cn/docs/12/catalog-pg-ts-config-map.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-ts-config-map.html) | 6 | 4343 | catalogs.sgml | 待认领 |  |  |  | 
865 | [51.60. pg_ts_dict](http://www.postgres.cn/docs/12/catalog-pg-ts-dict.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-ts-dict.html) | 8 | 4876 | catalogs.sgml | 待认领 |  |  |  | 
866 | [51.61. pg_ts_parser](http://www.postgres.cn/docs/12/catalog-pg-ts-parser.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-ts-parser.html) | 8 | 5502 | catalogs.sgml | 待认领 |  |  |  | 
867 | [51.62. pg_ts_template](http://www.postgres.cn/docs/12/catalog-pg-ts-template.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-ts-template.html) | 8 | 4530 | catalogs.sgml | 待认领 |  |  |  | 
868 | [51.63. pg_type](http://www.postgres.cn/docs/12/catalog-pg-type.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-type.html) | 67 | 20296 | catalogs.sgml | 待认领 |  |  |  | 
869 | [51.64. pg_user_mapping](http://www.postgres.cn/docs/12/catalog-pg-user-mapping.html) | [en](https://www.postgresql.org/docs/12/catalog-pg-user-mapping.html) | 8 | 4208 | catalogs.sgml | 待认领 |  |  |  | 
870 | [51.65. 系统视图](http://www.postgres.cn/docs/12/views-overview.html) | [en](https://www.postgresql.org/docs/12/views-overview.html) | 10 | 9088 | catalogs.sgml | 待认领 |  |  |  | 
871 | [51.66. pg_available_extensions](http://www.postgres.cn/docs/12/view-pg-available-extensions.html) | [en](https://www.postgresql.org/docs/12/view-pg-available-extensions.html) | 6 | 4033 | catalogs.sgml | 待认领 |  |  |  | 
872 | [51.67. pg_available_extension_versions](http://www.postgres.cn/docs/12/view-pg-available-extension-versions.html) | [en](https://www.postgresql.org/docs/12/view-pg-available-extension-versions.html) | 6 | 4719 | catalogs.sgml | 待认领 |  |  |  | 
873 | [51.68. pg_config](http://www.postgres.cn/docs/12/view-pg-config.html) | [en](https://www.postgresql.org/docs/12/view-pg-config.html) | 6 | 3783 | catalogs.sgml | 待认领 |  |  |  | 
874 | [51.69. pg_cursors](http://www.postgres.cn/docs/12/view-pg-cursors.html) | [en](https://www.postgresql.org/docs/12/view-pg-cursors.html) | 25 | 5603 | catalogs.sgml | 待认领 |  |  |  | 
875 | [51.70. pg_file_settings](http://www.postgres.cn/docs/12/view-pg-file-settings.html) | [en](https://www.postgresql.org/docs/12/view-pg-file-settings.html) | 31 | 6077 | catalogs.sgml | 待认领 |  |  |  | 
876 | [51.71. pg_group](http://www.postgres.cn/docs/12/view-pg-group.html) | [en](https://www.postgresql.org/docs/12/view-pg-group.html) | 4 | 4081 | catalogs.sgml | 待认领 |  |  |  | 
877 | [51.72. pg_hba_file_rules](http://www.postgres.cn/docs/12/view-pg-hba-file-rules.html) | [en](https://www.postgresql.org/docs/12/view-pg-hba-file-rules.html) | 18 | 5435 | catalogs.sgml | 待认领 |  |  |  | 
878 | [51.73. pg_indexes](http://www.postgres.cn/docs/12/view-pg-indexes.html) | [en](https://www.postgresql.org/docs/12/view-pg-indexes.html) | 4 | 4415 | catalogs.sgml | 待认领 |  |  |  | 
879 | [51.74. pg_locks](http://www.postgres.cn/docs/12/view-pg-locks.html) | [en](https://www.postgresql.org/docs/12/view-pg-locks.html) | 71 | 14561 | catalogs.sgml | 待认领 |  |  |  | 
880 | [51.75. pg_matviews](http://www.postgres.cn/docs/12/view-pg-matviews.html) | [en](https://www.postgresql.org/docs/12/view-pg-matviews.html) | 4 | 4858 | catalogs.sgml | 待认领 |  |  |  | 
881 | [51.76. pg_policies](http://www.postgres.cn/docs/12/view-pg-policies.html) | [en](https://www.postgresql.org/docs/12/view-pg-policies.html) | 5 | 4781 | catalogs.sgml | 待认领 |  |  |  | 
882 | [51.77. pg_prepared_statements](http://www.postgres.cn/docs/12/view-pg-prepared-statements.html) | [en](https://www.postgresql.org/docs/12/view-pg-prepared-statements.html) | 18 | 5065 | catalogs.sgml | 待认领 |  |  |  | 
883 | [51.78. pg_prepared_xacts](http://www.postgres.cn/docs/12/view-pg-prepared-xacts.html) | [en](https://www.postgresql.org/docs/12/view-pg-prepared-xacts.html) | 18 | 4966 | catalogs.sgml | 待认领 |  |  |  | 
884 | [51.79. pg_publication_tables](http://www.postgres.cn/docs/12/view-pg-publication-tables.html) | [en](https://www.postgresql.org/docs/12/view-pg-publication-tables.html) | 4 | 4304 | catalogs.sgml | 待认领 |  |  |  | 
885 | [51.80. pg_replication_origin_status](http://www.postgres.cn/docs/12/view-pg-replication-origin-status.html) | [en](https://www.postgresql.org/docs/12/view-pg-replication-origin-status.html) | 6 | 4511 | catalogs.sgml | 待认领 |  |  |  | 
886 | [51.81. pg_replication_slots](http://www.postgres.cn/docs/12/view-pg-replication-slots.html) | [en](https://www.postgresql.org/docs/12/view-pg-replication-slots.html) | 11 | 6834 | catalogs.sgml | 待认领 |  |  |  | 
887 | [51.82. pg_roles](http://www.postgres.cn/docs/12/view-pg-roles.html) | [en](https://www.postgresql.org/docs/12/view-pg-roles.html) | 12 | 5777 | catalogs.sgml | 待认领 |  |  |  | 
888 | [51.83. pg_rules](http://www.postgres.cn/docs/12/view-pg-rules.html) | [en](https://www.postgresql.org/docs/12/view-pg-rules.html) | 6 | 4214 | catalogs.sgml | 待认领 |  |  |  | 
889 | [51.84. pg_seclabels](http://www.postgres.cn/docs/12/view-pg-seclabels.html) | [en](https://www.postgresql.org/docs/12/view-pg-seclabels.html) | 12 | 5252 | catalogs.sgml | 待认领 |  |  |  | 
890 | [51.85. pg_sequences](http://www.postgres.cn/docs/12/view-pg-sequences.html) | [en](https://www.postgresql.org/docs/12/view-pg-sequences.html) | 4 | 5455 | catalogs.sgml | 待认领 |  |  |  | 
891 | [51.86. pg_settings](http://www.postgres.cn/docs/12/view-pg-settings.html) | [en](https://www.postgresql.org/docs/12/view-pg-settings.html) | 36 | 11410 | catalogs.sgml | 待认领 |  |  |  | 
892 | [51.87. pg_shadow](http://www.postgres.cn/docs/12/view-pg-shadow.html) | [en](https://www.postgresql.org/docs/12/view-pg-shadow.html) | 12 | 5610 | catalogs.sgml | 待认领 |  |  |  | 
893 | [51.88. pg_stats](http://www.postgres.cn/docs/12/view-pg-stats.html) | [en](https://www.postgresql.org/docs/12/view-pg-stats.html) | 24 | 8192 | catalogs.sgml | 待认领 |  |  |  | 
894 | [51.89. pg_stats_ext](http://www.postgres.cn/docs/12/view-pg-stats-ext.html) | [en](https://www.postgresql.org/docs/12/view-pg-stats-ext.html) | 18 | 7951 | catalogs.sgml | 待认领 |  |  |  | 
895 | [51.90. pg_tables](http://www.postgres.cn/docs/12/view-pg-tables.html) | [en](https://www.postgresql.org/docs/12/view-pg-tables.html) | 4 | 5575 | catalogs.sgml | 待认领 |  |  |  | 
896 | [51.91. pg_timezone_abbrevs](http://www.postgres.cn/docs/12/view-pg-timezone-abbrevs.html) | [en](https://www.postgresql.org/docs/12/view-pg-timezone-abbrevs.html) | 6 | 3961 | catalogs.sgml | 待认领 |  |  |  | 
897 | [51.92. pg_timezone_names](http://www.postgres.cn/docs/12/view-pg-timezone-names.html) | [en](https://www.postgresql.org/docs/12/view-pg-timezone-names.html) | 4 | 4156 | catalogs.sgml | 待认领 |  |  |  | 
898 | [51.93. pg_user](http://www.postgres.cn/docs/12/view-pg-user.html) | [en](https://www.postgresql.org/docs/12/view-pg-user.html) | 9 | 4616 | catalogs.sgml | 待认领 |  |  |  | 
899 | [51.94. pg_user_mappings](http://www.postgres.cn/docs/12/view-pg-user-mappings.html) | [en](https://www.postgresql.org/docs/12/view-pg-user-mappings.html) | 19 | 5525 | catalogs.sgml | 待认领 |  |  |  | 
900 | [51.95. pg_views](http://www.postgres.cn/docs/12/view-pg-views.html) | [en](https://www.postgresql.org/docs/12/view-pg-views.html) | 4 | 4028 | catalogs.sgml | 待认领 |  |  |  | 
901 | [第 52 章 前端/后端协议](http://www.postgres.cn/docs/12/protocol.html) | [en](https://www.postgresql.org/docs/12/protocol.html) | 8 | 7505 | protocol.sgml | 待认领 |  |  |  | 
902 | [52.1. 概述](http://www.postgres.cn/docs/12/protocol-overview.html) | [en](https://www.postgresql.org/docs/12/protocol-overview.html) | 30 | 9278 | protocol.sgml | 待认领 |  |  |  | 
903 | [52.2. 消息流](http://www.postgres.cn/docs/12/protocol-flow.html) | [en](https://www.postgresql.org/docs/12/protocol-flow.html) | 302 | 53768 | protocol.sgml | 待认领 |  |  |  | 
904 | [52.3. SASL认证](http://www.postgres.cn/docs/12/sasl-authentication.html) | [en](https://www.postgresql.org/docs/12/sasl-authentication.html) | 36 | 8496 | protocol.sgml | 待认领 |  |  |  | 
905 | [52.4. 流复制协议](http://www.postgres.cn/docs/12/protocol-replication.html) | [en](https://www.postgresql.org/docs/12/protocol-replication.html) | 297 | 30036 | protocol.sgml | 待认领 |  |  |  | 
906 | [52.5. 逻辑流复制协议](http://www.postgres.cn/docs/12/protocol-logical-replication.html) | [en](https://www.postgresql.org/docs/12/protocol-logical-replication.html) | 35 | 6036 | protocol.sgml | 待认领 |  |  |  | 
907 | [52.6. 消息数据类型](http://www.postgres.cn/docs/12/protocol-message-types.html) | [en](https://www.postgresql.org/docs/12/protocol-message-types.html) | 24 | 4644 | protocol.sgml | 待认领 |  |  |  | 
908 | [52.7. 消息格式](http://www.postgres.cn/docs/12/protocol-message-formats.html) | [en](https://www.postgresql.org/docs/12/protocol-message-formats.html) | 1172 | 51767 | protocol.sgml | 待认领 |  |  |  | 
909 | [52.8. 错误和通知消息域](http://www.postgres.cn/docs/12/protocol-error-fields.html) | [en](https://www.postgresql.org/docs/12/protocol-error-fields.html) | 80 | 8556 | protocol.sgml | 待认领 |  |  |  | 
910 | [52.9. 逻辑复制消息格式](http://www.postgres.cn/docs/12/protocol-logicalrep-message-formats.html) | [en](https://www.postgresql.org/docs/12/protocol-logicalrep-message-formats.html) | 281 | 12728 | protocol.sgml | 待认领 |  |  |  | 
911 | [52.10. 自协议2.0以来的变化总结](http://www.postgres.cn/docs/12/protocol-changes.html) | [en](https://www.postgresql.org/docs/12/protocol-changes.html) | 30 | 6353 | protocol.sgml | 待认领 |  |  |  | 
912 | [第 53 章 PostgreSQL编码习惯](http://www.postgres.cn/docs/12/source.html) | [en](https://www.postgresql.org/docs/12/source.html) | 2 | 2754 | sources.sgml | 检查中 | ChenHuajun |  |  | 
913 | [53.1. 格式化](http://www.postgres.cn/docs/12/source-format.html) | [en](https://www.postgresql.org/docs/12/source-format.html) | 37 | 4786 | sources.sgml | 检查中 | ChenHuajun |  |  | 
914 | [53.2. 在服务器中报告错误](http://www.postgres.cn/docs/12/error-message-reporting.html) | [en](https://www.postgresql.org/docs/12/error-message-reporting.html) | 97 | 16409 | sources.sgml | 检查中 | ChenHuajun |  |  | 
915 | [53.3. 错误消息风格指导](http://www.postgres.cn/docs/12/error-style-guide.html) | [en](https://www.postgresql.org/docs/12/error-style-guide.html) | 144 | 16499 | sources.sgml | 检查中 | ChenHuajun|  |  | 
916 | [53.4. 其他编码习惯](http://www.postgres.cn/docs/12/source-conventions.html) | [en](https://www.postgresql.org/docs/12/source-conventions.html) | 61 | 7153 | sources.sgml | 检查中 | ChenHuajun |  |  | 
917 | [第 54 章 本国语言支持](http://www.postgres.cn/docs/12/nls.html) | [en](https://www.postgresql.org/docs/12/nls.html) | 2 | 3156 | nls.sgml | 待认领 |  |  |  | 
918 | [54.1. 给翻译者](http://www.postgres.cn/docs/12/nls-translator.html) | [en](https://www.postgresql.org/docs/12/nls-translator.html) | 82 | 13927 | nls.sgml | 待认领 |  |  |  | 
919 | [54.2. 给编程者](http://www.postgres.cn/docs/12/nls-programmer.html) | [en](https://www.postgresql.org/docs/12/nls-programmer.html) | 93 | 9759 | nls.sgml | 待认领 |  |  |  | 
920 | [第 55 章 编写一个过程语言处理器](http://www.postgres.cn/docs/12/plhandler.html) | [en](https://www.postgresql.org/docs/12/plhandler.html) | 78 | 12592 | plhandler.sgml | 待认领 |  |  |  | 
921 | [第 56 章 编写一个外部数据包装器](http://www.postgres.cn/docs/12/fdwhandler.html) | [en](https://www.postgresql.org/docs/12/fdwhandler.html) | 8 | 5600 | fdwhandler.sgml | 待认领 |  |  |  | 
922 | [56.1. 外部数据包装器函数](http://www.postgres.cn/docs/12/fdw-functions.html) | [en](https://www.postgresql.org/docs/12/fdw-functions.html) | 8 | 4238 | fdwhandler.sgml | 待认领 |  |  |  | 
923 | [56.2. 外部数据包装器回调例程](http://www.postgres.cn/docs/12/fdw-callbacks.html) | [en](https://www.postgresql.org/docs/12/fdw-callbacks.html) | 501 | 60242 | fdwhandler.sgml | 待认领 |  |  |  | 
924 | [56.3. 外部数据包装器助手函数](http://www.postgres.cn/docs/12/fdw-helpers.html) | [en](https://www.postgresql.org/docs/12/fdw-helpers.html) | 75 | 7012 | fdwhandler.sgml | 待认领 |  |  |  | 
925 | [56.4. 外部数据包装器查询规划](http://www.postgres.cn/docs/12/fdw-planning.html) | [en](https://www.postgresql.org/docs/12/fdw-planning.html) | 34 | 14871 | fdwhandler.sgml | 待认领 |  |  |  | 
926 | [56.5. 外部数据包装器中的行锁定](http://www.postgres.cn/docs/12/fdw-row-locking.html) | [en](https://www.postgresql.org/docs/12/fdw-row-locking.html) | 18 | 8367 | fdwhandler.sgml | 待认领 |  |  |  | 
927 | [第 57 章 编写一种表采样方法](http://www.postgres.cn/docs/12/tablesample-method.html) | [en](https://www.postgresql.org/docs/12/tablesample-method.html) | 43 | 6019 | tablesample-method.sgml | 待认领 |  |  |  | 
928 | [57.1. 采样方法支持函数](http://www.postgres.cn/docs/12/tablesample-support-functions.html) | [en](https://www.postgresql.org/docs/12/tablesample-support-functions.html) | 131 | 10711 | tablesample-method.sgml | 待认领 |  |  |  | 
929 | [第 58 章 编写一个自定义扫描提供者](http://www.postgres.cn/docs/12/custom-scan.html) | [en](https://www.postgresql.org/docs/12/custom-scan.html) | 6 | 4383 | custom-scan.sgml | 待认领 |  |  |  | 
930 | [58.1. 创建自定义扫描路径](http://www.postgres.cn/docs/12/custom-scan-path.html) | [en](https://www.postgresql.org/docs/12/custom-scan-path.html) | 49 | 6990 | custom-scan.sgml | 待认领 |  |  |  | 
931 | [58.2. 创建自定义扫描计划](http://www.postgres.cn/docs/12/custom-scan-plan.html) | [en](https://www.postgresql.org/docs/12/custom-scan-plan.html) | 28 | 6305 | custom-scan.sgml | 待认领 |  |  |  | 
932 | [58.3. 执行自定义扫描](http://www.postgres.cn/docs/12/custom-scan-execution.html) | [en](https://www.postgresql.org/docs/12/custom-scan-execution.html) | 98 | 9125 | custom-scan.sgml | 待认领 |  |  |  | 
933 | [第 59 章 遗传查询优化器](http://www.postgres.cn/docs/12/geqo.html) | [en](https://www.postgresql.org/docs/12/geqo.html) | 7 | 3611 | geqo.sgml | 待认领 |  |  |  | 
934 | [59.1. 将查询处理看成是一个复杂的优化问题](http://www.postgres.cn/docs/12/geqo-intro.html) | [en](https://www.postgresql.org/docs/12/geqo-intro.html) | 10 | 3926 | geqo.sgml | 待认领 |  |  |  | 
935 | [59.2. 遗传算法](http://www.postgres.cn/docs/12/geqo-intro2.html) | [en](https://www.postgresql.org/docs/12/geqo-intro2.html) | 32 | 5140 | geqo.sgml | 待认领 |  |  |  | 
936 | [59.3. PostgreSQL 中的遗传查询优化（GEQO）](http://www.postgres.cn/docs/12/geqo-pg-intro.html) | [en](https://www.postgresql.org/docs/12/geqo-pg-intro.html) | 40 | 8523 | geqo.sgml | 待认领 |  |  |  | 
937 | [59.4. 进一步阅读](http://www.postgres.cn/docs/12/geqo-biblio.html) | [en](https://www.postgresql.org/docs/12/geqo-biblio.html) | 17 | 3381 | geqo.sgml | 待认领 |  |  |  | 
938 | [第 60 章 表访问方法接口定义](http://www.postgres.cn/docs/12/tableam.html) | [en](https://www.postgresql.org/docs/12/tableam.html) | 21 | 7003 | tableam.sgml | 待认领 |  |  |  | 
939 | [第 61 章 索引访问方法接口定义](http://www.postgres.cn/docs/12/indexam.html) | [en](https://www.postgresql.org/docs/12/indexam.html) | 8 | 5158 | indexam.sgml | 待认领 |  |  |  | 
940 | [61.1. 索引的基本 API 结构](http://www.postgres.cn/docs/12/index-api.html) | [en](https://www.postgresql.org/docs/12/index-api.html) | 84 | 11316 | indexam.sgml | 待认领 |  |  |  | 
941 | [61.2. 索引访问方法函数](http://www.postgres.cn/docs/12/index-functions.html) | [en](https://www.postgresql.org/docs/12/index-functions.html) | 196 | 25027 | indexam.sgml | 待认领 |  |  |  | 
942 | [61.3. 索引扫描](http://www.postgres.cn/docs/12/index-scanning.html) | [en](https://www.postgresql.org/docs/12/index-scanning.html) | 30 | 9863 | indexam.sgml | 待认领 |  |  |  | 
943 | [61.4. 索引锁定考虑](http://www.postgres.cn/docs/12/index-locking.html) | [en](https://www.postgresql.org/docs/12/index-locking.html) | 24 | 7568 | indexam.sgml | 待认领 |  |  |  | 
944 | [61.5. 索引唯一性检查](http://www.postgres.cn/docs/12/index-unique-checks.html) | [en](https://www.postgresql.org/docs/12/index-unique-checks.html) | 34 | 8252 | indexam.sgml | 待认领 |  |  |  | 
945 | [61.6. 索引开销估计函数](http://www.postgres.cn/docs/12/index-cost-estimation.html) | [en](https://www.postgresql.org/docs/12/index-cost-estimation.html) | 93 | 9815 | indexam.sgml | 待认领 |  |  |  | 
946 | [第 62 章 通用WAL 记录](http://www.postgres.cn/docs/12/generic-wal.html) | [en](https://www.postgresql.org/docs/12/generic-wal.html) | 43 | 7352 | generic-wal.sgml | 待认领 |  |  |  | 
947 | [第 63 章 B-树索引](http://www.postgres.cn/docs/12/btree.html) | [en](https://www.postgresql.org/docs/12/btree.html) | 2 | 2670 | btree.sgml | 待认领 |  |  |  | 
948 | [63.1. 简介](http://www.postgres.cn/docs/12/btree-intro.html) | [en](https://www.postgresql.org/docs/12/btree-intro.html) | 6 | 3010 | btree.sgml | 待认领 |  |  |  | 
949 | [63.2. B-树操作符类的行为](http://www.postgres.cn/docs/12/btree-behavior.html) | [en](https://www.postgresql.org/docs/12/btree-behavior.html) | 43 | 9202 | btree.sgml | 待认领 |  |  |  | 
950 | [63.3. B-树支持函数](http://www.postgres.cn/docs/12/btree-support-funcs.html) | [en](https://www.postgresql.org/docs/12/btree-support-funcs.html) | 50 | 13061 | btree.sgml | 待认领 |  |  |  | 
951 | [63.4. 实现](http://www.postgres.cn/docs/12/btree-implementation.html) | [en](https://www.postgresql.org/docs/12/btree-implementation.html) | 4 | 2335 | btree.sgml | 待认领 |  |  |  | 
952 | [第 64 章 GiST 索引](http://www.postgres.cn/docs/12/gist.html) | [en](https://www.postgresql.org/docs/12/gist.html) | 2 | 2854 | gist.sgml | 待认领 |  |  |  | 
953 | [64.1. 简介](http://www.postgres.cn/docs/12/gist-intro.html) | [en](https://www.postgresql.org/docs/12/gist-intro.html) | 8 | 3378 | gist.sgml | 待认领 |  |  |  | 
954 | [64.2. 内建操作符类](http://www.postgres.cn/docs/12/gist-builtin-opclasses.html) | [en](https://www.postgresql.org/docs/12/gist-builtin-opclasses.html) | 102 | 7959 | gist.sgml | 待认领 |  |  |  | 
955 | [64.3. 可扩展性](http://www.postgres.cn/docs/12/gist-extensibility.html) | [en](https://www.postgresql.org/docs/12/gist-extensibility.html) | 423 | 27973 | gist.sgml | 待认领 |  |  |  | 
956 | [64.4. 实现](http://www.postgres.cn/docs/12/gist-implementation.html) | [en](https://www.postgresql.org/docs/12/gist-implementation.html) | 8 | 3975 | gist.sgml | 待认领 |  |  |  | 
957 | [64.5. 示例](http://www.postgres.cn/docs/12/gist-examples.html) | [en](https://www.postgresql.org/docs/12/gist-examples.html) | 6 | 3652 | gist.sgml | 待认领 |  |  |  | 
958 | [第 65 章 SP-GiST索引](http://www.postgres.cn/docs/12/spgist.html) | [en](https://www.postgresql.org/docs/12/spgist.html) | 2 | 3168 | spgist.sgml | 待认领 |  |  |  | 
959 | [65.1. 简介](http://www.postgres.cn/docs/12/spgist-intro.html) | [en](https://www.postgresql.org/docs/12/spgist-intro.html) | 12 | 4006 | spgist.sgml | 待认领 |  |  |  | 
960 | [65.2. 内建操作符类](http://www.postgres.cn/docs/12/spgist-builtin-opclasses.html) | [en](https://www.postgresql.org/docs/12/spgist-builtin-opclasses.html) | 93 | 7579 | spgist.sgml | 待认领 |  |  |  | 
961 | [65.3. 可扩展性](http://www.postgres.cn/docs/12/spgist-extensibility.html) | [en](https://www.postgresql.org/docs/12/spgist-extensibility.html) | 254 | 35916 | spgist.sgml | 待认领 |  |  |  | 
962 | [65.4. 实现](http://www.postgres.cn/docs/12/spgist-implementation.html) | [en](https://www.postgresql.org/docs/12/spgist-implementation.html) | 20 | 8002 | spgist.sgml | 待认领 |  |  |  | 
963 | [65.5. 例子](http://www.postgres.cn/docs/12/spgist-examples.html) | [en](https://www.postgresql.org/docs/12/spgist-examples.html) | 4 | 2644 | spgist.sgml | 待认领 |  |  |  | 
964 | [第 66 章 GIN 索引](http://www.postgres.cn/docs/12/gin.html) | [en](https://www.postgresql.org/docs/12/gin.html) | 2 | 3110 | gin.sgml | 待认领 |  |  |  | 
965 | [66.1. 简介](http://www.postgres.cn/docs/12/gin-intro.html) | [en](https://www.postgresql.org/docs/12/gin-intro.html) | 14 | 4255 | gin.sgml | 待认领 |  |  |  | 
966 | [66.2. 内建操作符类](http://www.postgres.cn/docs/12/gin-builtin-opclasses.html) | [en](https://www.postgresql.org/docs/12/gin-builtin-opclasses.html) | 29 | 4563 | gin.sgml | 待认领 |  |  |  | 
967 | [66.3. 可扩展性](http://www.postgres.cn/docs/12/gin-extensibility.html) | [en](https://www.postgresql.org/docs/12/gin-extensibility.html) | 83 | 16732 | gin.sgml | 待认领 |  |  |  | 
968 | [66.4. 实现](http://www.postgres.cn/docs/12/gin-implementation.html) | [en](https://www.postgresql.org/docs/12/gin-implementation.html) | 24 | 7102 | gin.sgml | 待认领 |  |  |  | 
969 | [66.5. GIN 提示和技巧](http://www.postgres.cn/docs/12/gin-tips.html) | [en](https://www.postgresql.org/docs/12/gin-tips.html) | 27 | 5787 | gin.sgml | 待认领 |  |  |  | 
970 | [66.6. 限制](http://www.postgres.cn/docs/12/gin-limit.html) | [en](https://www.postgresql.org/docs/12/gin-limit.html) | 4 | 2626 | gin.sgml | 待认领 |  |  |  | 
971 | [66.7. 例子](http://www.postgres.cn/docs/12/gin-examples.html) | [en](https://www.postgresql.org/docs/12/gin-examples.html) | 6 | 3229 | gin.sgml | 待认领 |  |  |  | 
972 | [第 67 章 BRIN 索引](http://www.postgres.cn/docs/12/brin.html) | [en](https://www.postgresql.org/docs/12/brin.html) | 2 | 2642 | brin.sgml | 待认领 |  |  |  | 
973 | [67.1. 简介](http://www.postgres.cn/docs/12/brin-intro.html) | [en](https://www.postgresql.org/docs/12/brin-intro.html) | 38 | 6515 | brin.sgml | 待认领 |  |  |  | 
974 | [67.2. 内建操作符类](http://www.postgres.cn/docs/12/brin-builtin-opclasses.html) | [en](https://www.postgresql.org/docs/12/brin-builtin-opclasses.html) | 200 | 13261 | brin.sgml | 待认领 |  |  |  | 
975 | [67.3. 可扩展性](http://www.postgres.cn/docs/12/brin-extensibility.html) | [en](https://www.postgresql.org/docs/12/brin-extensibility.html) | 88 | 12770 | brin.sgml | 待认领 |  |  |  | 
976 | [第 68 章 数据库物理存储](http://www.postgres.cn/docs/12/storage.html) | [en](https://www.postgresql.org/docs/12/storage.html) | 4 | 3424 | storage.sgml | 待认领 |  |  |  | 
977 | [68.1. 数据库文件布局](http://www.postgres.cn/docs/12/storage-file-layout.html) | [en](https://www.postgresql.org/docs/12/storage-file-layout.html) | 32 | 13736 | storage.sgml | 待认领 |  |  |  | 
978 | [68.2. TOAST](http://www.postgres.cn/docs/12/storage-toast.html) | [en](https://www.postgresql.org/docs/12/storage-toast.html) | 106 | 17664 | storage.sgml | 待认领 |  |  |  | 
979 | [68.3. 空闲空间映射](http://www.postgres.cn/docs/12/storage-fsm.html) | [en](https://www.postgresql.org/docs/12/storage-fsm.html) | 10 | 3870 | storage.sgml | 待认领 |  |  |  | 
980 | [68.4. 可见性映射](http://www.postgres.cn/docs/12/storage-vm.html) | [en](https://www.postgresql.org/docs/12/storage-vm.html) | 21 | 3942 | storage.sgml | 待认领 |  |  |  | 
981 | [68.5. 初始化分支](http://www.postgres.cn/docs/12/storage-init.html) | [en](https://www.postgresql.org/docs/12/storage-init.html) | 4 | 2681 | storage.sgml | 待认领 |  |  |  | 
982 | [68.6. 数据库页面布局](http://www.postgres.cn/docs/12/storage-page-layout.html) | [en](https://www.postgresql.org/docs/12/storage-page-layout.html) | 56 | 14648 | storage.sgml | 待认领 |  |  |  | 
983 | [第 69 章 系统目录声明和初始内容](http://www.postgres.cn/docs/12/bki.html) | [en](https://www.postgresql.org/docs/12/bki.html) | 14 | 7190 | bki.sgml | 待认领 |  |  |  | 
984 | [69.1. 系统目录声明规则](http://www.postgres.cn/docs/12/system-catalog-declarations.html) | [en](https://www.postgresql.org/docs/12/system-catalog-declarations.html) | 12 | 6824 | bki.sgml | 待认领 |  |  |  | 
985 | [69.2. 系统目录初始数据](http://www.postgres.cn/docs/12/system-catalog-initial-data.html) | [en](https://www.postgresql.org/docs/12/system-catalog-initial-data.html) | 152 | 24250 | bki.sgml | 待认领 |  |  |  | 
986 | [69.3. BKI文件格式](http://www.postgres.cn/docs/12/bki-format.html) | [en](https://www.postgresql.org/docs/12/bki-format.html) | 8 | 3315 | bki.sgml | 待认领 |  |  |  | 
987 | [69.4. BKI命令](http://www.postgres.cn/docs/12/bki-commands.html) | [en](https://www.postgresql.org/docs/12/bki-commands.html) | 58 | 9380 | bki.sgml | 待认领 |  |  |  | 
988 | [69.5. 自举BKI文件的结构](http://www.postgres.cn/docs/12/bki-structure.html) | [en](https://www.postgresql.org/docs/12/bki-structure.html) | 33 | 4516 | bki.sgml | 待认领 |  |  |  | 
989 | [69.6. BKI例子](http://www.postgres.cn/docs/12/bki-example.html) | [en](https://www.postgresql.org/docs/12/bki-example.html) | 11 | 2957 | bki.sgml | 待认领 |  |  |  | 
990 | [第 70 章 规划器如何使用统计信息](http://www.postgres.cn/docs/12/planner-stats-details.html) | [en](https://www.postgresql.org/docs/12/planner-stats-details.html) | 6 | 3777 | planstats.sgml | 待认领 |  |  |  | 
991 | [70.1. 行估计例子](http://www.postgres.cn/docs/12/row-estimation-examples.html) | [en](https://www.postgresql.org/docs/12/row-estimation-examples.html) | 268 | 18885 | planstats.sgml | 待认领 |  |  |  | 
992 | [70.2. 多变量统计例子](http://www.postgres.cn/docs/12/multivariate-statistics-examples.html) | [en](https://www.postgresql.org/docs/12/multivariate-statistics-examples.html) | 179 | 13640 | planstats.sgml | 待认领 |  |  |  | 
993 | [70.3. 规划器统计和安全](http://www.postgres.cn/docs/12/planner-stats-security.html) | [en](https://www.postgresql.org/docs/12/planner-stats-security.html) | 34 | 5074 | planstats.sgml | 待认领 |  |  |  | 
994 | [部分 VIII. 附录](http://www.postgres.cn/docs/12/appendixes.html) | [en](https://www.postgresql.org/docs/12/appendixes.html) | 2 | 9438 | postgres.sgml | 待认领 |  |  |  | 
995 | [附录 A. PostgreSQL错误代码](http://www.postgres.cn/docs/12/errcodes-appendix.html) | [en](https://www.postgresql.org/docs/12/errcodes-appendix.html) | 12 | 39302 | errcodes.sgml | 待认领 |  |  |  | 
996 | [附录 B. 日期/时间支持](http://www.postgres.cn/docs/12/datetime-appendix.html) | [en](https://www.postgresql.org/docs/12/datetime-appendix.html) | 6 | 3563 | datetime.sgml | 待认领 |  |  |  | 
997 | [B.1. 日期/时间输入解释](http://www.postgres.cn/docs/12/datetime-input-rules.html) | [en](https://www.postgresql.org/docs/12/datetime-input-rules.html) | 43 | 6694 | datetime.sgml | 待认领 |  |  |  | 
998 | [B.2. 处理无效或不明确的时间戳](http://www.postgres.cn/docs/12/datetime-invalid-input.html) | [en](https://www.postgresql.org/docs/12/datetime-invalid-input.html) | 46 | 4879 | datetime.sgml | 待认领 |  |  |  | 
999 | [B.3. 日期/时间关键词](http://www.postgres.cn/docs/12/datetime-keywords.html) | [en](https://www.postgresql.org/docs/12/datetime-keywords.html) | 8 | 5289 | datetime.sgml | 待认领 |  |  |  | 
1000 | [B.4. 日期/时间配置文件](http://www.postgres.cn/docs/12/datetime-config-files.html) | [en](https://www.postgresql.org/docs/12/datetime-config-files.html) | 45 | 8171 | datetime.sgml | 待认领 |  |  |  | 
1001 | [B.5. 单位的历史](http://www.postgres.cn/docs/12/datetime-units-history.html) | [en](https://www.postgresql.org/docs/12/datetime-units-history.html) | 49 | 7079 | datetime.sgml | 待认领 |  |  |  | 
1002 | [附录 C. SQL关键词](http://www.postgres.cn/docs/12/sql-keywords-appendix.html) | [en](https://www.postgresql.org/docs/12/sql-keywords-appendix.html) | 15 | 103845 | keywords.sgml | 待认领 |  |  |  | 
1003 | [附录 D. SQL 符合性](http://www.postgres.cn/docs/12/features.html) | [en](https://www.postgresql.org/docs/12/features.html) | 24 | 7948 | features.sgml | 待认领 |  |  |  | 
1004 | [D.1. 已支持特性](http://www.postgres.cn/docs/12/features-sql-standard.html) | [en](https://www.postgresql.org/docs/12/features-sql-standard.html) | 4 | 36859 | features.sgml | 待认领 |  |  |  | 
1005 | [D.2. 未支持特性](http://www.postgres.cn/docs/12/unsupported-features-sql-standard.html) | [en](https://www.postgresql.org/docs/12/unsupported-features-sql-standard.html) | 6 | 30115 | features.sgml | 待认领 |  |  |  | 
1006 | [D.3. XML对于SQL的限制和符合性/XML](http://www.postgres.cn/docs/12/xml-limits-conformance.html) | [en](https://www.postgresql.org/docs/12/xml-limits-conformance.html) | 83 | 15369 | features.sgml | 待认领 |  |  |  | 
1007 | [附录 E. 版本说明](http://www.postgres.cn/docs/12/release.html) | [en](https://www.postgresql.org/docs/12/release.html) | 16 | 4707 | release.sgml | 待认领 |  |  |  | 
1008 | [E.1. 版本 12.2](http://www.postgres.cn/docs/12/release-12-2.html) | [en](https://www.postgresql.org/docs/12/release-12-2.html) | 276 | 25910 | release-12.sgml | 待认领 |  |  |  | 
1009 | [E.2. 版本 12.1](http://www.postgres.cn/docs/12/release-12-1.html) | [en](https://www.postgresql.org/docs/12/release-12-1.html) | 189 | 17511 | release-12.sgml | 待认领 |  |  |  | 
1010 | [E.3. 版本 12](http://www.postgres.cn/docs/12/release-12.html) | [en](https://www.postgresql.org/docs/12/release-12.html) | 733 | 95008 | release-12.sgml | 待认领 |  |  |  | 
1011 | [E.4. 先前的版本](http://www.postgres.cn/docs/12/release-prior.html) | [en](https://www.postgresql.org/docs/12/release-prior.html) | 6 | 2423 | release.sgml | 待认领 |  |  |  | 
1012 | [附录 F. 额外提供的模块](http://www.postgres.cn/docs/12/contrib.html) | [en](https://www.postgresql.org/docs/12/contrib.html) | 47 | 30116 | contrib.sgml | 待认领 |  |  |  | 
1013 | [F.1. adminpack](http://www.postgres.cn/docs/12/adminpack.html) | [en](https://www.postgresql.org/docs/12/adminpack.html) | 40 | 6838 | adminpack.sgml | 待认领 |  |  |  | 
1014 | [F.2. amcheck](http://www.postgres.cn/docs/12/amcheck.html) | [en](https://www.postgresql.org/docs/12/amcheck.html) | 95 | 16834 | amcheck.sgml | 待认领 |  |  |  | 
1015 | [F.3. auth_delay](http://www.postgres.cn/docs/12/auth-delay.html) | [en](https://www.postgresql.org/docs/12/auth-delay.html) | 20 | 3981 | auth-delay.sgml | 待认领 |  |  |  | 
1016 | [F.4. auto_explain](http://www.postgres.cn/docs/12/auto-explain.html) | [en](https://www.postgresql.org/docs/12/auto-explain.html) | 118 | 13177 | auto-explain.sgml | 待认领 |  |  |  | 
1017 | [F.5. bloom](http://www.postgres.cn/docs/12/bloom.html) | [en](https://www.postgresql.org/docs/12/bloom.html) | 138 | 12730 | bloom.sgml | 待认领 |  |  |  | 
1018 | [F.6. btree_gin](http://www.postgres.cn/docs/12/btree-gin.html) | [en](https://www.postgresql.org/docs/12/btree-gin.html) | 23 | 4966 | btree-gin.sgml | 待认领 |  |  |  | 
1019 | [F.7. btree_gist](http://www.postgres.cn/docs/12/btree-gist.html) | [en](https://www.postgresql.org/docs/12/btree-gist.html) | 57 | 7369 | btree-gist.sgml | 待认领 |  |  |  | 
1020 | [F.8. citext](http://www.postgres.cn/docs/12/citext.html) | [en](https://www.postgresql.org/docs/12/citext.html) | 87 | 12621 | citext.sgml | 待认领 |  |  |  | 
1021 | [F.9. cube](http://www.postgres.cn/docs/12/cube.html) | [en](https://www.postgresql.org/docs/12/cube.html) | 130 | 20985 | cube.sgml | 待认领 |  |  |  | 
1022 | [F.10. dblink](http://www.postgres.cn/docs/12/dblink.html) | [en](https://www.postgresql.org/docs/12/dblink.html) | 11 | 6275 | dblink.sgml | 待认领 |  |  |  | 
1023 | [dblink_connect](http://www.postgres.cn/docs/12/contrib-dblink-connect.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-connect.html) | 80 | 7495 | dblink.sgml | 待认领 |  |  |  | 
1024 | [dblink_connect_u](http://www.postgres.cn/docs/12/contrib-dblink-connect-u.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-connect-u.html) | 11 | 3946 | dblink.sgml | 待认领 |  |  |  | 
1025 | [dblink_disconnect](http://www.postgres.cn/docs/12/contrib-dblink-disconnect.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-disconnect.html) | 23 | 3487 | dblink.sgml | 待认领 |  |  |  | 
1026 | [dblink](http://www.postgres.cn/docs/12/contrib-dblink-function.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-function.html) | 110 | 8337 | dblink.sgml | 待认领 |  |  |  | 
1027 | [dblink_exec](http://www.postgres.cn/docs/12/contrib-dblink-exec.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-exec.html) | 53 | 5286 | dblink.sgml | 待认领 |  |  |  | 
1028 | [dblink_open](http://www.postgres.cn/docs/12/contrib-dblink-open.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-open.html) | 31 | 5225 | dblink.sgml | 待认领 |  |  |  | 
1029 | [dblink_fetch](http://www.postgres.cn/docs/12/contrib-dblink-fetch.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-fetch.html) | 63 | 5680 | dblink.sgml | 待认领 |  |  |  | 
1030 | [dblink_close](http://www.postgres.cn/docs/12/contrib-dblink-close.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-close.html) | 35 | 4482 | dblink.sgml | 待认领 |  |  |  | 
1031 | [dblink_get_connections](http://www.postgres.cn/docs/12/contrib-dblink-get-connections.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-get-connections.html) | 8 | 3023 | dblink.sgml | 待认领 |  |  |  | 
1032 | [dblink_error_message](http://www.postgres.cn/docs/12/contrib-dblink-error-message.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-error-message.html) | 16 | 3857 | dblink.sgml | 待认领 |  |  |  | 
1033 | [dblink_send_query](http://www.postgres.cn/docs/12/contrib-dblink-send-query.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-send-query.html) | 16 | 3890 | dblink.sgml | 待认领 |  |  |  | 
1034 | [dblink_is_busy](http://www.postgres.cn/docs/12/contrib-dblink-is-busy.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-is-busy.html) | 12 | 3298 | dblink.sgml | 待认领 |  |  |  | 
1035 | [dblink_get_notify](http://www.postgres.cn/docs/12/contrib-dblink-get-notify.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-get-notify.html) | 29 | 4047 | dblink.sgml | 待认领 |  |  |  | 
1036 | [dblink_get_result](http://www.postgres.cn/docs/12/contrib-dblink-get-result.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-get-result.html) | 73 | 6606 | dblink.sgml | 待认领 |  |  |  | 
1037 | [dblink_cancel_query](http://www.postgres.cn/docs/12/contrib-dblink-cancel-query.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-cancel-query.html) | 12 | 3550 | dblink.sgml | 待认领 |  |  |  | 
1038 | [dblink_get_pkey](http://www.postgres.cn/docs/12/contrib-dblink-get-pkey.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-get-pkey.html) | 33 | 4189 | dblink.sgml | 待认领 |  |  |  | 
1039 | [dblink_build_sql_insert](http://www.postgres.cn/docs/12/contrib-dblink-build-sql-insert.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-build-sql-insert.html) | 30 | 5668 | dblink.sgml | 待认领 |  |  |  | 
1040 | [dblink_build_sql_delete](http://www.postgres.cn/docs/12/contrib-dblink-build-sql-delete.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-build-sql-delete.html) | 26 | 5141 | dblink.sgml | 待认领 |  |  |  | 
1041 | [dblink_build_sql_update](http://www.postgres.cn/docs/12/contrib-dblink-build-sql-update.html) | [en](https://www.postgresql.org/docs/12/contrib-dblink-build-sql-update.html) | 29 | 5867 | dblink.sgml | 待认领 |  |  |  | 
1042 | [F.11. dict_int](http://www.postgres.cn/docs/12/dict-int.html) | [en](https://www.postgresql.org/docs/12/dict-int.html) | 36 | 4846 | dict-int.sgml | 待认领 |  |  |  | 
1043 | [F.12. dict_xsyn](http://www.postgres.cn/docs/12/dict-xsyn.html) | [en](https://www.postgresql.org/docs/12/dict-xsyn.html) | 77 | 6690 | dict-xsyn.sgml | 待认领 |  |  |  | 
1044 | [F.13. earthdistance](http://www.postgres.cn/docs/12/earthdistance.html) | [en](https://www.postgresql.org/docs/12/earthdistance.html) | 32 | 8925 | earthdistance.sgml | 待认领 |  |  |  | 
1045 | [F.14. file_fdw](http://www.postgres.cn/docs/12/file-fdw.html) | [en](https://www.postgresql.org/docs/12/file-fdw.html) | 104 | 9791 | file-fdw.sgml | 待认领 |  |  |  | 
1046 | [F.15. fuzzystrmatch](http://www.postgres.cn/docs/12/fuzzystrmatch.html) | [en](https://www.postgresql.org/docs/12/fuzzystrmatch.html) | 108 | 8817 | fuzzystrmatch.sgml | 待认领 |  |  |  | 
1047 | [F.16. hstore](http://www.postgres.cn/docs/12/hstore.html) | [en](https://www.postgresql.org/docs/12/hstore.html) | 176 | 27817 | hstore.sgml | 待认领 |  |  |  | 
1048 | [F.17. intagg](http://www.postgres.cn/docs/12/intagg.html) | [en](https://www.postgresql.org/docs/12/intagg.html) | 60 | 6376 | intagg.sgml | 待认领 |  |  |  | 
1049 | [F.18. intarray](http://www.postgres.cn/docs/12/intarray.html) | [en](https://www.postgresql.org/docs/12/intarray.html) | 54 | 14767 | intarray.sgml | 待认领 |  |  |  | 
1050 | [F.19. isn](http://www.postgres.cn/docs/12/isn.html) | [en](https://www.postgresql.org/docs/12/isn.html) | 113 | 14615 | isn.sgml | 待认领 |  |  |  | 
1051 | [F.20. lo](http://www.postgres.cn/docs/12/lo.html) | [en](https://www.postgresql.org/docs/12/lo.html) | 33 | 7047 | lo.sgml | 待认领 |  |  |  | 
1052 | [F.21. ltree](http://www.postgres.cn/docs/12/ltree.html) | [en](https://www.postgresql.org/docs/12/ltree.html) | 228 | 29698 | ltree.sgml | 待认领 |  |  |  | 
1053 | [F.22. pageinspect](http://www.postgres.cn/docs/12/pageinspect.html) | [en](https://www.postgresql.org/docs/12/pageinspect.html) | 381 | 25025 | pageinspect.sgml | 待认领 |  |  |  | 
1054 | [F.23. passwordcheck](http://www.postgres.cn/docs/12/passwordcheck.html) | [en](https://www.postgresql.org/docs/12/passwordcheck.html) | 15 | 4555 | passwordcheck.sgml | 待认领 |  |  |  | 
1055 | [F.24. pg_buffercache](http://www.postgres.cn/docs/12/pgbuffercache.html) | [en](https://www.postgresql.org/docs/12/pgbuffercache.html) | 46 | 8290 | pgbuffercache.sgml | 待认领 |  |  |  | 
1056 | [F.25. pgcrypto](http://www.postgres.cn/docs/12/pgcrypto.html) | [en](https://www.postgresql.org/docs/12/pgcrypto.html) | 382 | 43811 | pgcrypto.sgml | 待认领 |  |  |  | 
1057 | [F.26. pg_freespacemap](http://www.postgres.cn/docs/12/pgfreespacemap.html) | [en](https://www.postgresql.org/docs/12/pgfreespacemap.html) | 56 | 5827 | pgfreespacemap.sgml | 待认领 |  |  |  | 
1058 | [F.27. pg_prewarm](http://www.postgres.cn/docs/12/pgprewarm.html) | [en](https://www.postgresql.org/docs/12/pgprewarm.html) | 50 | 7340 | pgprewarm.sgml | 待认领 |  |  |  | 
1059 | [F.28. pgrowlocks](http://www.postgres.cn/docs/12/pgrowlocks.html) | [en](https://www.postgresql.org/docs/12/pgrowlocks.html) | 37 | 6810 | pgrowlocks.sgml | 待认领 |  |  |  | 
1060 | [F.29. pg_stat_statements](http://www.postgres.cn/docs/12/pgstatstatements.html) | [en](https://www.postgresql.org/docs/12/pgstatstatements.html) | 209 | 24634 | pgstatstatements.sgml | 待认领 |  |  |  | 
1061 | [F.30. pgstattuple](http://www.postgres.cn/docs/12/pgstattuple.html) | [en](https://www.postgresql.org/docs/12/pgstattuple.html) | 144 | 18309 | pgstattuple.sgml | 待认领 |  |  |  | 
1062 | [F.31. pg_trgm](http://www.postgres.cn/docs/12/pgtrgm.html) | [en](https://www.postgresql.org/docs/12/pgtrgm.html) | 224 | 23568 | pgtrgm.sgml | 待认领 |  |  |  | 
1063 | [F.32. pg_visibility](http://www.postgres.cn/docs/12/pgvisibility.html) | [en](https://www.postgresql.org/docs/12/pgvisibility.html) | 44 | 7834 | pgvisibility.sgml | 待认领 |  |  |  | 
1064 | [F.33. postgres_fdw](http://www.postgres.cn/docs/12/postgres-fdw.html) | [en](https://www.postgresql.org/docs/12/postgres-fdw.html) | 158 | 30317 | postgres-fdw.sgml | 待认领 |  |  |  | 
1065 | [F.34. seg](http://www.postgres.cn/docs/12/seg.html) | [en](https://www.postgresql.org/docs/12/seg.html) | 129 | 15685 | seg.sgml | 待认领 |  |  |  | 
1066 | [F.35. sepgsql](http://www.postgres.cn/docs/12/sepgsql.html) | [en](https://www.postgresql.org/docs/12/sepgsql.html) | 390 | 32582 | sepgsql.sgml | 待认领 |  |  |  | 
1067 | [F.36. spi](http://www.postgres.cn/docs/12/contrib-spi.html) | [en](https://www.postgresql.org/docs/12/contrib-spi.html) | 33 | 7610 | contrib-spi.sgml | 待认领 |  |  |  | 
1068 | [F.37. sslinfo](http://www.postgres.cn/docs/12/sslinfo.html) | [en](https://www.postgresql.org/docs/12/sslinfo.html) | 100 | 8756 | sslinfo.sgml | 待认领 |  |  |  | 
1069 | [F.38. tablefunc](http://www.postgres.cn/docs/12/tablefunc.html) | [en](https://www.postgresql.org/docs/12/tablefunc.html) | 474 | 32327 | tablefunc.sgml | 待认领 |  |  |  | 
1070 | [F.39. tcn](http://www.postgres.cn/docs/12/tcn.html) | [en](https://www.postgresql.org/docs/12/tcn.html) | 41 | 4707 | tcn.sgml | 待认领 |  |  |  | 
1071 | [F.40. test_decoding](http://www.postgres.cn/docs/12/test-decoding.html) | [en](https://www.postgresql.org/docs/12/test-decoding.html) | 25 | 3308 | test-decoding.sgml | 待认领 |  |  |  | 
1072 | [F.41. tsm_system_rows](http://www.postgres.cn/docs/12/tsm-system-rows.html) | [en](https://www.postgresql.org/docs/12/tsm-system-rows.html) | 30 | 4058 | tsm-system-rows.sgml | 待认领 |  |  |  | 
1073 | [F.42. tsm_system_time](http://www.postgres.cn/docs/12/tsm-system-time.html) | [en](https://www.postgresql.org/docs/12/tsm-system-time.html) | 31 | 4135 | tsm-system-time.sgml | 待认领 |  |  |  | 
1074 | [F.43. unaccent](http://www.postgres.cn/docs/12/unaccent.html) | [en](https://www.postgresql.org/docs/12/unaccent.html) | 90 | 8268 | unaccent.sgml | 待认领 |  |  |  | 
1075 | [F.44. uuid-ossp](http://www.postgres.cn/docs/12/uuid-ossp.html) | [en](https://www.postgresql.org/docs/12/uuid-ossp.html) | 77 | 9477 | uuid-ossp.sgml | 待认领 |  |  |  | 
1076 | [F.45. xml2](http://www.postgres.cn/docs/12/xml2.html) | [en](https://www.postgresql.org/docs/12/xml2.html) | 220 | 17132 | xml2.sgml | 待认领 |  |  |  | 
1077 | [附录 G. 额外提供的程序](http://www.postgres.cn/docs/12/contrib-prog.html) | [en](https://www.postgresql.org/docs/12/contrib-prog.html) | 6 | 3964 | contrib.sgml | 待认领 |  |  |  | 
1078 | [G.1. 客户端应用](http://www.postgres.cn/docs/12/contrib-prog-client.html) | [en](https://www.postgresql.org/docs/12/contrib-prog-client.html) | 4 | 3126 | contrib.sgml | 待认领 |  |  |  | 
1079 | [oid2name](http://www.postgres.cn/docs/12/oid2name.html) | [en](https://www.postgresql.org/docs/12/oid2name.html) | 161 | 14005 | oid2name.sgml | 待认领 |  |  |  | 
1080 | [vacuumlo](http://www.postgres.cn/docs/12/vacuumlo.html) | [en](https://www.postgresql.org/docs/12/vacuumlo.html) | 36 | 8840 | vacuumlo.sgml | 待认领 |  |  |  | 
1081 | [G.2. 服务器应用](http://www.postgres.cn/docs/12/contrib-prog-server.html) | [en](https://www.postgresql.org/docs/12/contrib-prog-server.html) | 4 | 2901 | contrib.sgml | 待认领 |  |  |  | 
1082 | [pg_standby](http://www.postgres.cn/docs/12/pgstandby.html) | [en](https://www.postgresql.org/docs/12/pgstandby.html) | 104 | 15183 | pgstandby.sgml | 待认领 |  |  |  | 
1083 | [附录 H. 外部项目](http://www.postgres.cn/docs/12/external-projects.html) | [en](https://www.postgresql.org/docs/12/external-projects.html) | 4 | 2936 | external-projects.sgml | 待认领 |  |  |  | 
1084 | [H.1. 客户端接口](http://www.postgres.cn/docs/12/external-interfaces.html) | [en](https://www.postgresql.org/docs/12/external-interfaces.html) | 11 | 5664 | external-projects.sgml | 待认领 |  |  |  | 
1085 | [H.2. 管理工具](http://www.postgres.cn/docs/12/external-admin-tools.html) | [en](https://www.postgresql.org/docs/12/external-admin-tools.html) | 4 | 2532 | external-projects.sgml | 待认领 |  |  |  | 
1086 | [H.3. 过程语言](http://www.postgres.cn/docs/12/external-pl.html) | [en](https://www.postgresql.org/docs/12/external-pl.html) | 7 | 4411 | external-projects.sgml | 待认领 |  |  |  | 
1087 | [H.4. 扩展](http://www.postgres.cn/docs/12/external-extensions.html) | [en](https://www.postgresql.org/docs/12/external-extensions.html) | 4 | 3065 | external-projects.sgml | 待认领 |  |  |  | 
1088 | [附录 I. 源代码仓库](http://www.postgres.cn/docs/12/sourcerepo.html) | [en](https://www.postgresql.org/docs/12/sourcerepo.html) | 11 | 3399 | sourcerepo.sgml | 待认领 |  |  |  | 
1089 | [I.1. 通过Git得到源码](http://www.postgres.cn/docs/12/git.html) | [en](https://www.postgresql.org/docs/12/git.html) | 29 | 4227 | sourcerepo.sgml | 待认领 |  |  |  | 
1090 | [附录 J. 文档](http://www.postgres.cn/docs/12/docguide.html) | [en](https://www.postgresql.org/docs/12/docguide.html) | 18 | 4948 | docguide.sgml | 待认领 |  |  |  | 
1091 | [J.1. DocBook](http://www.postgres.cn/docs/12/docguide-docbook.html) | [en](https://www.postgresql.org/docs/12/docguide-docbook.html) | 6 | 3312 | docguide.sgml | 待认领 |  |  |  | 
1092 | [J.2. 工具集](http://www.postgres.cn/docs/12/docguide-toolsets.html) | [en](https://www.postgresql.org/docs/12/docguide-toolsets.html) | 63 | 8285 | docguide.sgml | 待认领 |  |  |  | 
1093 | [J.3. 编译文档](http://www.postgres.cn/docs/12/docguide-build.html) | [en](https://www.postgresql.org/docs/12/docguide-build.html) | 59 | 7135 | docguide.sgml | 待认领 |  |  |  | 
1094 | [J.4. 文档创作](http://www.postgres.cn/docs/12/docguide-authoring.html) | [en](https://www.postgresql.org/docs/12/docguide-authoring.html) | 10 | 3598 | docguide.sgml | 待认领 |  |  |  | 
1095 | [J.5. 样式指导](http://www.postgres.cn/docs/12/docguide-style.html) | [en](https://www.postgresql.org/docs/12/docguide-style.html) | 38 | 7042 | docguide.sgml | 待认领 |  |  |  | 
1096 | [附录 K. PostgreSQL限制](http://www.postgres.cn/docs/12/limits.html) | [en](https://www.postgresql.org/docs/12/limits.html) | 14 | 5130 | limits.sgml | 待认领 |  |  |  | 
1097 | [附录 L. 首字母缩写词](http://www.postgres.cn/docs/12/acronyms.html) | [en](https://www.postgresql.org/docs/12/acronyms.html) | 209 | 20148 | acronyms.sgml | 待认领 |  |  |  | 
1098 | [参考书目](http://www.postgres.cn/docs/12/biblio.html) | [en](https://www.postgresql.org/docs/12/biblio.html) | 19 | 14342 | biblio.sgml | 待认领 |  |  |  | 
