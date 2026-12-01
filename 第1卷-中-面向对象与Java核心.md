### JAVA BACKEND DEVELOPMENT

# Java 后端开发完整自学教材

## 从 0 到 1 · 系统 · 深入 · 就业导向

## 第一卷 · 中册　VOLUME 1-B

# 面向对象与 Java 核心

### _OOP & Java Core_

### 本卷内容：面向对象 · 继承多态与接口 · 集合与 HashMap 原理 · 泛型 · 异常处理 · Lambda

### 与 Stream

**Client · Browser / App**

**Controller · Spring MVC**

**Service · Business Logic**

**Mapper · MyBatis**

**MySQL · Redis · RabbitMQ**

JDK 21 · Spring Boot 3.5 · MySQL 8.4 · Redis 7.4 · RabbitMQ 4.1 · Docker 2026 版

# Java 后端开发完整自学教材 · 第一卷（中） 目录

# [目录](#java-后端开发完整自学教材--第一卷中-目录)

| [**全书总目录（全五卷结构）**](#java-后端开发完整自学教材--第一卷中-全书总目录) |  |  |  | [**4**](#java-后端开发完整自学教材--第一卷中-全书总目录) |
| --- | ---: | --- | --- | ---: |
| [**PHASE 2 · Java 核心（Java Core）**](#phase-2) |  |  |  | [**7**](#phase-2) |
| [**第 7 章　面向对象（一）：类与对象、构造器、封装、访问修饰符、static 与 final**](#第-7-章) |  |  |  | [**8**](#第-7-章) |
| [7.1 为什么需要面向对象](#重要说明-本章示例的运行方式) |  |  |  | [9](#重要说明-本章示例的运行方式) |
| [7.2 类与对象](#72-类与对象-must-know) |  |  |  | [13](#72-类与对象-must-know) |
| [7.3 构造器 Constructor](#73-构造器-constructor-must-know) |  |  |  | [20](#73-构造器-constructor-must-know) |
| [7.4 封装 Encapsulation](#74-封装-encapsulation-must-know) |  |  |  | [26](#74-封装-encapsulation-must-know) |
| [7.5 包与访问修饰符](#75-包与访问修饰符-must-know) |  |  |  | [34](#75-包与访问修饰符-must-know) |
| [7.6 static：属于类，而不属于对象](#每一层只依赖它下面的层controller-调用-serviceservice-调用-mapper反过来不行为什么要这样分-层什么时候改用按功能分包第-32-章专门讨论) |  |  |  | [40](#每一层只依赖它下面的层controller-调用-serviceservice-调用-mapper反过来不行为什么要这样分-层什么时候改用按功能分包第-32-章专门讨论) |
| [7.7 final：不可改变的承诺](#77-final不可改变的承诺-must-know) |  |  |  | [53](#77-final不可改变的承诺-must-know) |
| [7.8 Object 类初识：toString、equals、hashCode](#78-object-类初识tostringequalshashcode-must-know) |  |  |  | [59](#78-object-类初识tostringequalshashcode-must-know) |
| [7.9 对象的生命周期](#79-对象的生命周期-should-know) |  |  |  | [62](#79-对象的生命周期-should-know) |
| [7.10 后端实战：MiniMall 的实体类与工具类](#服务运行几天后堆内存被这些永远可达的订单占满最终抛出-outofmemoryerror-第-15-章会带你用-工具定位这类问题) |  |  |  | [64](#服务运行几天后堆内存被这些永远可达的订单占满最终抛出-outofmemoryerror-第-15-章会带你用-工具定位这类问题) |
| [本章练习 73](#711-本章练习) · [迷你项目 79](#712-迷你项目购物车) · [面试题 87](#713-面试题) · [本章小结 90](#714-本章小结) · [掌握检查清单](#715-掌握检查清单mastery-checklist) | [ 91](#715-掌握检查清单mastery-checklist) | · | [练习答案与解析 91](#715-掌握检查清单mastery-checklist) |  |
| [**第 8 章　面向对象（二）：继承、多态、抽象类、接口、枚举与 record**](#第-8-章) |  |  |  | [**103**](#第-8-章) |
| [8.1 继承 Inheritance：extends、super 与构造器链](#81-继承-inheritanceextendssuper-与构造器链-must-know) |  |  |  | [104](#81-继承-inheritanceextendssuper-与构造器链-must-know) |
| [8.2 重写 vs 重载](#82-重写-vs-重载-must-know) |  |  |  | [112](#82-重写-vs-重载-must-know) |
| [8.3 多态 Polymorphism：同一调用，不同行为](#83-多态-polymorphism同一调用不同行为-must-know) |  |  |  | [115](#83-多态-polymorphism同一调用不同行为-must-know) |
| [8.4 抽象类 Abstract Class：专门用来被继承的“半成品”](#根本原因root-cause方法的参数类型是-payment-说明调用方可能传入任何支付方式但实现-里隐含了一定是支付宝的假设向下转型在编译期无法验证只有在运行时遇到-wechatpayment-时-才暴露出来) |  |  |  | [122](#根本原因root-cause方法的参数类型是-payment-说明调用方可能传入任何支付方式但实现-里隐含了一定是支付宝的假设向下转型在编译期无法验证只有在运行时遇到-wechatpayment-时-才暴露出来) |
| [8.5 接口 Interface：定义契约](#85-接口-interface定义契约-must-know) |  |  |  | [128](#85-接口-interface定义契约-must-know) |
| [8.6 抽象类 vs 接口](#86-抽象类-vs-接口-must-know) |  |  |  | [134](#86-抽象类-vs-接口-must-know) |
| [8.7 组合优于继承（Composition over Inheritance）](#87-组合优于继承composition-over-inheritance-must-know) |  |  |  | [136](#87-组合优于继承composition-over-inheritance-must-know) |
| [8.8 枚举 Enum：把有限的取值变成类型](#88-枚举-enum把有限的取值变成类型-must-know) |  |  |  | [139](#88-枚举-enum把有限的取值变成类型-must-know) |
| [8.9 record：不可变数据载体](#89-record不可变数据载体-must-know) |  |  |  | [150](#89-record不可变数据载体-must-know) |
| [8.10 内部类、匿名内部类与 sealed 类](#895-record-适合什么场景) |  |  |  | [154](#895-record-适合什么场景) |
| [8.11 后端实战：面向接口的支付与通知模块](#811-后端实战面向接口的支付与通知模块-must-know) |  |  |  | [158](#811-后端实战面向接口的支付与通知模块-must-know) |

| [本章练习 163](#812-本章练习) · [迷你项目 169](#五实践任务-1) · [面试题 180](#8137-扩展挑战) · [本章小结 183](#815-本章小结) · [掌握检查清单](#816-掌握检查清单mastery-checklist) | [ 184](#816-掌握检查清单mastery-checklist) | · | [练习答案与解析](#817-练习答案与解析) | [ 185](#817-练习答案与解析) |  |
| --- | ---: | --- | --- | ---: | ---: |
| [**第 9 章　集合框架：List、Set、Map 与 HashMap 原理**](#第-9-章) |  |  |  |  | [**196**](#第-9-章) |
| [9.1 为什么需要集合：数组的局限](#91-为什么需要集合数组的局限-must-know) |  |  |  |  | [197](#91-为什么需要集合数组的局限-must-know) |
| [9.2 时间复杂度 Big-O 入门](#92-时间复杂度-big-o-入门-must-know) |  |  |  |  | [199](#92-时间复杂度-big-o-入门-must-know) |
| [9.3 集合框架全景](#93-集合框架全景-must-know) |  |  |  |  | [202](#93-集合框架全景-must-know) |
| [9.4 List：ArrayList 与 LinkedList](#94-listarraylist-与-linkedlist-must-know) |  |  |  |  | [205](#94-listarraylist-与-linkedlist-must-know) |
| [9.5 遍历与修改：Iterator 与 ConcurrentModificationException](#95-遍历与修改iterator-与-concurrentmodificationexception) |  |  |  |  | [211](#95-遍历与修改iterator-与-concurrentmodificationexception) |
| [9.6 Set：HashSet、LinkedHashSet 与 TreeSet](#96-sethashsetlinkedhashset-与-treeset-must-know) |  |  |  |  | [216](#96-sethashsetlinkedhashset-与-treeset-must-know) |
| [9.7 Map：键值对映射](#963-集合运算并集交集与差集) |  |  |  |  | [219](#963-集合运算并集交集与差集) |
| [9.8 equals() 与 hashCode() 契约](#98-equals-与-hashcode-契约-must-know) |  |  |  |  | [225](#98-equals-与-hashcode-契约-must-know) |
| [9.9 HashMap 底层原理](#986-实体类的-equals-应该比较什么) |  |  |  |  | [231](#986-实体类的-equals-应该比较什么) |
| [9.10 Queue、Deque 与 PriorityQueue](#9910-jdk-7-与-jdk-8-的-hashmap-有什么不同) |  |  |  |  | [244](#9910-jdk-7-与-jdk-8-的-hashmap-有什么不同) |
| [9.11 排序：Comparable 与 Comparator](#911-排序comparable-与-comparator-must-know) |  |  |  |  | [246](#911-排序comparable-与-comparator-must-know) |
| [9.12 Collection 与 Collections；不可变集合的陷阱](#最佳实践-排序应该放在哪里做) |  |  |  |  | [249](#最佳实践-排序应该放在哪里做) |
| [9.13 后端实战：在 MiniMall 中选对集合](#913-后端实战在-minimall-中选对集合-must-know) |  |  |  |  | [253](#913-后端实战在-minimall-中选对集合-must-know) |
| [本章练习 257](#9134-简易本地缓存与它的边界) · [迷你项目 262](#五实践任务-2) · [面试题 272](#916-面试题) · [本章小结 276](#917-本章小结) · [掌握检查清单](#918-掌握检查清单mastery-checklist) | [ 277](#918-掌握检查清单mastery-checklist) | · | [练习答案与解析](#919-练习答案与解析) | [ 278](#919-练习答案与解析) |  |
| [**第 10 章　泛型**](#java-后端开发完整自学教材--第一卷中-第-10-章-泛型) |  |  |  |  | [**286**](#java-后端开发完整自学教材--第一卷中-第-10-章-泛型) |

| Java 后端开发完整自学教材 · 第一卷（中） |  |  |  | 目录 |
| --- | ---: | --- | --- | ---: |
| [10.1 为什么需要泛型：没有泛型时的强制转换与 ClassCastException](#repositoryproduct-long--function-super-t--extends-r-这样的签名看不懂它们就只能照抄示-例看懂了你就能自己设计通用组件也能在报错时迅速定位问题) |  |  |  | [287](#repositoryproduct-long--function-super-t--extends-r-这样的签名看不懂它们就只能照抄示-例看懂了你就能自己设计通用组件也能在报错时迅速定位问题) |
| [10.2 泛型类：\`Box\<T\>\`、\`ApiResult\<T\>\` 与 \`PageResponse\<T\>\`](#102-泛型类-boxt--apiresultt-与-pageresponset-must-know) |  |  |  | [290](#102-泛型类-boxt--apiresultt-与-pageresponset-must-know) |
| [10.3 泛型方法与类型推断](#103-泛型方法与类型推断-must-know) |  |  |  | [295](#103-泛型方法与类型推断-must-know) |
| [10.4 泛型接口：\`Repository\<T, ID\>\` 与 \`Converter\<S, T\>\`](#104-泛型接口-repositoryt-id-与-converters-t-must-know) |  |  |  | [298](#104-泛型接口-repositoryt-id-与-converters-t-must-know) |
| [10.5 有界类型参数：\`\<T extends Number\>\` 与 \`\<T extends Comparable\<T\>\>\`](#105-有界类型参数-t-extends-number-与-t-extends-comparablet-must-know) |  |  |  | [302](#105-有界类型参数-t-extends-number-与-t-extends-comparablet-must-know) |
| [10.6 通配符：\`?\`、\`? extends T\`、\`? super T\` 与 PECS](#运行结果-70) |  |  |  | [305](#运行结果-70) |
| [10.7 类型擦除 Type Erasure](#107-类型擦除-type-erasure-should-know) |  |  |  | [316](#107-类型擦除-type-erasure-should-know) |
| [10.8 原始类型 raw type 与 unchecked 警告](#108-原始类型-raw-type-与-unchecked-警告-should-know) |  |  |  | [329](#108-原始类型-raw-type-与-unchecked-警告-should-know) |
| [10.9 后端实战：通用分页、通用仓储与通用转换器](#1083-正确对待-unchecked-警告) |  |  |  | [332](#1083-正确对待-unchecked-警告) |
| [10.10 泛型设计的边界：什么时候不该用泛型](#1010-泛型设计的边界什么时候不该用泛型-should-know) |  |  |  | [341](#1010-泛型设计的边界什么时候不该用泛型-should-know) |
| [本章练习 342](#1011-本章练习) · [迷你项目 348](#五实践任务-3) · [面试题 356](#1013-面试题) · [本章小结 359](#场景-scenario-3) · [掌握检查清单](#1015-掌握检查清单mastery-checklist) | [ 360](#1015-掌握检查清单mastery-checklist) | · | [练习答案与解析 361](#1016-练习答案与解析) |  |
| [**第 11 章　异常处理**](#java-后端开发完整自学教材--第一卷中-第-11-章-异常处理) |  |  |  | [**368**](#java-后端开发完整自学教材--第一卷中-第-11-章-异常处理) |
| [11.1 什么是异常](#java-后端开发完整自学教材--第一卷中-第-11-章-异常处理) |  |  |  | [368](#java-后端开发完整自学教材--第一卷中-第-11-章-异常处理) |
| [11.2 异常体系：Throwable、Error 与 Exception](#112-异常体系throwableerror-与-exception-must-know) |  |  |  | [372](#112-异常体系throwableerror-与-exception-must-know) |
| [11.3 受检异常与非受检异常](#113-受检异常与非受检异常-must-know) |  |  |  | [375](#113-受检异常与非受检异常-must-know) |
| [11.4 try / catch / finally](#114-try--catch--finally-must-know) |  |  |  | [378](#114-try--catch--finally-must-know) |
| [11.5 try-with-resources 与 AutoCloseable](#115-try-with-resources-与-autocloseable-must-know) |  |  |  | [386](#115-try-with-resources-与-autocloseable-must-know) |
| [11.6 throw 与 throws](#最佳实践-资源管理的最佳实践) |  |  |  | [390](#最佳实践-资源管理的最佳实践) |
| [11.7 自定义异常：设计 MiniMall 的业务异常体系](#回到准确的定义throw-在运行时执行产生真正的异常throws-只在编译期起作用是方法签名的一-部分供编译器检查调用方是否处理了受检异常) |  |  |  | [392](#回到准确的定义throw-在运行时执行产生真正的异常throws-只在编译期起作用是方法签名的一-部分供编译器检查调用方是否处理了受检异常) |
| [11.8 异常链与异常转换](#118-异常链与异常转换-must-know) |  |  |  | [398](#118-异常链与异常转换-must-know) |
| [11.9 读懂堆栈跟踪](#119-读懂堆栈跟踪-must-know) |  |  |  | [404](#119-读懂堆栈跟踪-must-know) |
| [11.10 异常处理的最佳实践](#java--xx-omitstacktraceinfastthrow-fastthrowdemo-关闭这项优化后再运行就会打印没有出现无-堆栈的异常) |  |  |  | [408](#java--xx-omitstacktraceinfastthrow-fastthrowdemo-关闭这项优化后再运行就会打印没有出现无-堆栈的异常) |
| [11.11 与 Spring Boot 的连接：从异常到 HTTP 响应](#1111-与-spring-boot-的连接从异常到-http-响应-must-know) |  |  |  | [412](#1111-与-spring-boot-的连接从异常到-http-响应-must-know) |
| [本章练习 416](#1112-本章练习) · [迷你项目 422](#五实践任务-4) · [面试题 429](#1114-面试题) · [本章小结 433](#1115-本章小结) · [掌握检查清单](#1116-掌握检查清单mastery-checklist) | [ 434](#1116-掌握检查清单mastery-checklist) | · | [练习答案与解析 434](#1116-掌握检查清单mastery-checklist) |  |
| [**第 12 章　Lambda、函数式接口与 Stream API**](#java-后端开发完整自学教材--第一卷中-第-12-章-lambda函数式接口与-stream-api) |  |  |  | [**442**](#java-后端开发完整自学教材--第一卷中-第-12-章-lambda函数式接口与-stream-api) |
| [12.1 从匿名内部类到 Lambda](#121-从匿名内部类到-lambda-must-know) |  |  |  | [443](#121-从匿名内部类到-lambda-must-know) |
| 12.2 Lambda 语法与变量捕获 |  |  |  | 449 |
| [12.3 函数式接口](#123-函数式接口-must-know) |  |  |  | [452](#123-函数式接口-must-know) |
| [12.4 方法引用](#1235-什么时候自定义函数式接口) |  |  |  | [457](#1235-什么时候自定义函数式接口) |
| [12.5 Stream 是什么](#后果如果-lazy-永远不被调用程序不会出错而-eager-在创建时就抛出了-npe而且异常信息里) |  |  |  | [460](#后果如果-lazy-永远不被调用程序不会出错而-eager-在创建时就抛出了-npe而且异常信息里) |
| [12.6 创建流、中间操作与终端操作](#bigdecimal-amount--paidordersstream--需要时再开一个新流-mapordertotalamount) |  |  |  | [464](#bigdecimal-amount--paidordersstream--需要时再开一个新流-mapordertotalamount) |
| [12.7 Collectors：把流收集成需要的结果](#版本说明-stream-api-的版本演进) |  |  |  | [469](#版本说明-stream-api-的版本演进) |
| [12.8 原始类型流与 BigDecimal 求和](#此外-summarizingintorderitemquantity-一次遍历就能同时得到个数总和最小值平均值和最大-值对本章的-16-条明细结果是-intsummarystatisticscount16-sum23-min1-average1437500-max3-适合做简单的统计面板) |  |  |  | [475](#此外-summarizingintorderitemquantity-一次遍历就能同时得到个数总和最小值平均值和最大-值对本章的-16-条明细结果是-intsummarystatisticscount16-sum23-min1-average1437500-max3-适合做简单的统计面板) |
| [12.9 Stream 内部机制：惰性、短路与逐元素流水线](#129-stream-内部机制惰性短路与逐元素流水线-should-know) |  |  |  | [477](#129-stream-内部机制惰性短路与逐元素流水线-should-know) |
| [12.10 并行流 parallelStream 的风险](#1210-并行流-parallelstream-的风险-advanced) |  |  |  | [479](#1210-并行流-parallelstream-的风险-advanced) |
| [12.11 后端数据处理实战](#12104-风险三顺序与归约) |  |  |  | [482](#12104-风险三顺序与归约) |
| [12.12 何时不用 Stream](#1212-何时不用-stream-must-know) |  |  |  | [487](#1212-何时不用-stream-must-know) |
| [本章练习 490](#12125-选择指南) · [迷你项目 494](#五实践任务-5) · [面试题 497](#12147-扩展挑战) · [本章小结 501](#1216-本章小结) · [掌握检查清单](#1217-掌握检查清单mastery-checklist) | [ 502](#1217-掌握检查清单mastery-checklist) | · | [练习答案与解析 503](#1218-练习答案与解析) |  |

# Java 后端开发完整自学教材 · 第一卷（中） 全书总目录

# 全书总目录

整套教材共五卷、11 个阶段、67 章，为便于阅读分为 10 册 PDF。下面是全部分册的章节结构；本册详细目录（含页 码）见前文“目录”。章节编号全书连续。

### 第一卷（上）　后端全景与 Java 入门（Backend Overview & Java Fundamentals）

**Phase 1 · 入门基础（Beginner Foundation）** 第 1 章　后端开发全景：一次点击背后发生了什么

第 2 章　客户端-服务器架构与网络基础

第 3 章　开发环境与计算机基础：命令行、编码与第一个 Java 程序 第 4 章　Java 基础语法（一）：变量、数据类型、运算符与输入输出

第 5 章　Java 基础语法（二）：流程控制、方法与数组

第 6 章　字符串与常用类：String、StringBuilder、包装类与 BigDecimal

Phase 1 阶段验收

### 第一卷（中）　面向对象与 Java 核心（OOP & Java Core）

**Phase 2 · Java 核心（Java Core）** 第 7 章　面向对象（一）：类与对象、构造器、封装、访问修饰符、static 与 final

第 8 章　面向对象（二）：继承、多态、抽象类、接口、枚举与 record

第 9 章　集合框架：List、Set、Map 与 HashMap 原理 第 10 章　泛型

第 11 章　异常处理 第 12 章　Lambda、函数式接口与 Stream API

### 第一卷（下）　JVM、并发与工程工具（JVM, Concurrency & Engineering Tools）

**Phase 2 · Java 核心（Java Core）** 第 13 章　Optional 与日期时间 API

第 14 章　文件 I/O、注解与反射：读懂框架的基础 第 15 章　JVM 与内存基础

第 16 章　Java 并发编程基础 第 17 章　Git 版本控制与团队协作

第 18 章　Maven 项目构建与依赖管理 Phase 2 阶段验收

### 第二卷（上）　数据库与 Web 基础（Database & Web Fundamentals）

**Phase 3 · 数据库与 Web 基础（Database & Web Fundamentals）** 第 19 章　数据库基础与数据库设计

第 20 章　SQL 基础与 MySQL 实战（单表操作） 第 21 章　多表查询、子查询与高级 SQL

第 22 章　MySQL 索引原理与优化 第 23 章　事务、隔离级别与锁

第 24 章　MySQL 性能优化基础 第 25 章　JDBC：Java 与数据库通信的底层机制

第 26 章　HTTP 协议与 Web 基础 第 27 章　RESTful API 设计

Java 后端开发完整自学教材 · 第一卷（中） 全书总目录

Phase 3 阶段验收

### 第二卷（下）　Spring 后端开发（Spring Backend Development）

**Phase 4 · Spring 后端开发（Spring Backend Development）** 第 28 章　Spring 核心：IoC 容器与依赖注入 第 29 章　Spring AOP 与代理机制

第 30 章　Spring Boot 入门与核心机制 第 31 章　Spring MVC：构建 REST API

第 32 章　后端分层架构：Controller、Service、Mapper 与 DTO

第 33 章　MyBatis 入门：Spring Boot 整合与 CRUD 第 34 章　参数校验 Validation

第 35 章　统一异常处理 第 36 章　日志 Logging

第 37 章　API 文档与接口测试：Swagger/OpenAPI 与 Postman

Phase 4 阶段验收

### 第三卷（上）　数据访问进阶与安全（Advanced Data Access & Security）

**Phase 5 · 安全与数据访问（Security & Data Access）**

第 38 章　MyBatis 进阶：动态 SQL、关联映射、分页与批处理 第 39 章　Spring 事务管理：@Transactional 原理与实践

第 40 章　Spring Security 基础：认证、授权与过滤器链

第 41 章　JWT 认证实战：注册、登录、Refresh Token 与登出

第 42 章　RBAC 权限控制：角色、权限、资源归属与方法级安全

第 43 章　Web 安全：OWASP 与后端安全实践 Phase 5 阶段验收

### 第三卷（下）　中间件：Redis 与 RabbitMQ（Middleware: Redis & RabbitMQ）

**Phase 6 · 中间件（Middleware）** 第 44 章　Redis 基础：数据结构与核心原理 第 45 章　Redis 实战：缓存设计、缓存问题与分布式锁 第 46 章　RabbitMQ 基础：消息队列模型与交换机

第 47 章　RabbitMQ 实战：可靠投递、重试、死信与幂等消费

Phase 6 阶段验收

### 第四卷　测试、Linux、Docker 与部署（Testing, Linux, Docker & Deployment）

**Phase 7 · 测试（Testing）** 第 48 章　测试基础与 JUnit 5

第 49 章　Mockito 与 Spring Boot 测试 Phase 7 阶段验收

**Phase 8 · 运维与部署（DevOps & Deployment）** 第 50 章　Linux 基础与服务器操作

第 51 章　Docker 与 Docker Compose 第 52 章　部署上线：从 JAR 到生产环境

第 53 章　CI/CD 与 GitHub Actions 第 54 章　监控与可观测性：Actuator、Metrics 与日志 Phase 8 阶段验收

Java 后端开发完整自学教材 · 第一卷（中） 全书总目录

### 第五卷（上）　进阶后端（Advanced Backend）

**Phase 9 · 进阶后端（Advanced Backend）** 第 55 章　代码质量：Clean Code、SOLID 与重构 第 56 章　后端常用设计模式

第 57 章　后端进阶实战：异步、定时任务、事件、外部 API 与幂等设计 第 58 章　Spring Cloud 与微服务

第 59 章　性能优化：定位与解决慢接口 第 60 章　系统设计基础

第 61 章　后端调试与故障排查手册 Phase 9 阶段验收

### 第五卷（下）　综合项目与求职（Capstone Project & Job Readiness）

**Phase 10 · 综合项目（Complete Project）**

第 62 章　综合项目（一）：需求分析、数据库设计与 API 设计

第 63 章　综合项目（二）：项目骨架、CRUD 与核心业务

第 64 章　综合项目（三）：安全、缓存与消息队列

第 65 章　综合项目（四）：测试、容器化、部署与优化

Phase 10 阶段验收 **Phase 11 · 求职与面试（Job & Interview Preparation）**

第 66 章　求职准备：简历、作品集与项目讲解 第 67 章　面试准备：高频问题、场景题与模拟面试 Phase 11 阶段验收

附录 A　全书知识地图：后端开发者的心智模型 附录 B　术语表（Glossary）

附录 C　最终能力验收清单（Final Learning Checklist）

附录 D　版本速查与 Spring Boot 4 升级指南

Java 后端开发完整自学教材 · 第一卷（中） Phase 2 · Java 核心

# PHASE 2

# Phase 2　Java 核心

### _Java Core_

掌握后端开发必需的 Java 核心能力：面向对象、集合、泛型、异常、函数式编程、注解与反射、JVM 与并

发，并学会用 Git 和 Maven 组织工程。

| **第 7 章** | 面向对象（一）：类与对象、构造器、封装、访问修饰符、static 与 final |
| --- | --- |
| **第 8 章** | 面向对象（二）：继承、多态、抽象类、接口、枚举与 record |
| **第 9 章** | 集合框架：List、Set、Map 与 HashMap 原理 |
| **第 10 章** | 泛型 |
| **第 11 章** | 异常处理 |
| **第 12 章** | Lambda、函数式接口与 Stream API |
| **第 13 章** | Optional 与日期时间 API |
| **第 14 章** | 文件 I/O、注解与反射：读懂框架的基础 |
| **第 15 章** | JVM 与内存基础 |
| **第 16 章** | Java 并发编程基础 |
| **第 17 章** | Git 版本控制与团队协作 |
| **第 18 章** | Maven 项目构建与依赖管理 |
| **验收** | Phase 2 阶段验收（Mastery Checkpoint） |

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

**PHASE 2 · JAVA CORE · JAVA 核心**

## 第 7 章

# 面向对象（一）：类与对象、构造器、封装、访 问修饰符、static 与 final

_Chapter 7 · OOP I: Classes, Objects, Encapsulation, static & final_

**本章学习目标**

- 解释后端代码为什么要用“对象”组织数据，能把 User、Product、Order、Cart 等业务概念建模 为类。
- 画出 `new` 一个对象之后的栈与堆内存图，判断多个引用指向同一对象、引用为 `null` 时程序会发生 什么。
- 编写带重载构造器和 `this(...)` 链式调用的类，说清 `this` 关键字的三种用途。
- 用 private 字段加业务方法实现封装，在构造器和修改方法中守住“价格不能为负、库存不能为负” 等业务规则。
- 比较 public、protected、默认、private 四种访问级别，为后端项目中的类和成员选择合适的可见 性。
- 解释静态变量和静态代码块的初始化时机、静态方法为什么不能访问实例成员，说明为什么 Spring Bean 中要避免可变的静态状态。
- 区分 final 变量、final 方法和 final 类，解释“final 引用不等于不可变对象”，并能设计一个不可变 类。
- 独立排查空指针异常、字段被参数遮蔽、静态上下文编译错误、共享引用导致的意外修改等典型问 题。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 4 章的变量、引用类型与栈堆初步图解；第 5 章的方法、重载与值传递；第 6 章的

String 不可变性、 `==` 与 `equals` 、BigDecimal 金额计算。

- **本章解决的问题**：怎样把散落的数据和规则组织成“对象”，并让对象自己保护自己的数据。这是读 懂和编写任何 Java 后端代码的起点。
- **后续应用**：第 8 章在本章基础上讲继承、多态、接口、枚举与 record；第 9 章深入 `equals` 与 `hashCode` ；第 14 章用反射“看穿”类的结构；第 15 章讲 JVM 内存与垃圾回收；第 16 章讲线程 安全；第 28 章的构造器注入、第 32 章的分层包结构、第 33 章的 MyBatis 实体映射都直接建立在 本章之上。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 重要说明 本章示例的运行方式

### 本章的大部分示例都是单文件程序：文件里先写带 main 方法的 public 类，再写辅助类，可以用第 3 章

### 介绍的 java 文件名.java 直接运行。不同示例里都有名为 Product 的类，请把每个示例放在单独的目 录里。7.5、7.10 节和迷你项目等少数示例按包（package）组织成多个文件，编译和运行方法见 7.5.1 节。

### 7.1 为什么需要面向对象 MUST KNOW

## 7.1.1 一个“平行数组”引发的超卖 MUST KNOW

### 到目前为止，你写的程序都是“变量 + 方法”：数据放在变量或数组里，逻辑写在 static 方法里。假设要 在 MiniMall 里管理三个商品，最直接的做法是为每种属性开一个数组，下标相同的元素描述同一个商品。这 种写法叫平行数组（Parallel Arrays）。

### 现在要把商品按价格从低到高展示：

**ParallelArrayDemo.java** **Java**

import java.math.BigDecimal;

public class ParallelArrayDemo { public static void main(String\[\] args) {

 _// 三个“平行数组”：下标相同的元素描述同一个商品_ String\[\] names = {"机械键盘", "显示器", "无线鼠标"};

| BigDecimal | \[\] prices = { |
| --- | --- |
| new | BigDecimal("299.00"), |
| new | BigDecimal("1299.00"), |
| new | BigDecimal("99.00") |

 }; int\[\] stocks = {10, 5, 0};

 sortByPrice(names, prices); _// 按价格从低到高排序_

 for (int i = 0; i \< names.length; i++) { System.out.println(names\[i\] + " 价格 " + prices\[i\] + " 库存 " + stocks\[i\]); }

 }

 _// 冒泡排序：交换了名称和价格，却忘了交换库存_ static void sortByPrice(String\[\] names, BigDecimal\[\] prices) {

 for (int i = 0; i \< prices.length - 1; i++) { for (int j = 0; j \< prices.length - 1 - i; j++) {

 if (prices\[j\].compareTo(prices\[j + 1\]) \> 0) { BigDecimal p = prices\[j\];

 prices\[j\] = prices\[j + 1\]; prices\[j + 1\] = p;

 String n = names\[j\]; names\[j\] = names\[j + 1\];

 names\[j + 1\] = n; }

 } }

 } }

| Java 后端开发完整自学教材 · 第一卷（中） | 第 7 章 面向对象（一） |
| --- | --- |
| 运行结果： |  |
| 无线鼠标 价格 99.00  | 库存 10 |
| 机械键盘 价格 299.00  | 库存 5 |
| 显示器 价格 1299.00  | 库存 0 |

### 价格排好了，库存却全乱了：无线鼠标的真实库存是 0，屏幕上显示的却是 10。如果下单逻辑读到这个数

### 字，就会把一件没有货的商品卖出去，这就是电商系统最怕的超卖（Oversell）。

### 问题不在冒泡排序本身，而在数据的组织方式：

- **数据是散的**：代码里并不存在“一个商品”，只有三个数组里恰好下标相同的三个元素。任何一处忘了同 步，数据就错位，编译器也发现不了。
- **方法签名会膨胀**：给商品再加一个“状态”属性，所有处理商品的方法都要多一个数组参数。
- **规则没人守护**：任何代码都能写 stocks\[i\] = -5 ，“库存不能为负”只能靠每个人自觉。

## 7.1.2 把数据“打包”成对象 MUST KNOW

### 换一种思路：既然名称、价格、库存描述的是同一个东西，就把它们打包成一个新类型 Product ，排序时交

### 换的是“整个商品”：

**ObjectArrayDemo.java** **Java**

import java.math.BigDecimal;

public class ObjectArrayDemo { public static void main(String\[\] args) {

 Product\[\] products = { new Product("机械键盘", new BigDecimal("299.00"), 10), new Product("显示器", new BigDecimal("1299.00"), 5), new Product("无线鼠标", new BigDecimal("99.00"), 0) };

 sortByPrice(products);

 for (Product p : products) { System.out.println(p.name + " 价格 " + p.price + " 库存 " + p.stock); }

 }

 _// 交换的是“整个商品”，名称、价格、库存永远在一起_ static void sortByPrice(Product\[\] products) {

 for (int i = 0; i \< products.length - 1; i++) { for (int j = 0; j \< products.length - 1 - i; j++) { if (products\[j\].price.compareTo(products\[j + 1\].price) \> 0) { Product tmp = products\[j\];

 products\[j\] = products\[j + 1\]; products\[j + 1\] = tmp;

 } }

 } }

}

_// 把描述同一个商品的数据“打包”成一个类型_ class Product {

 String name; BigDecimal price;

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一） `int stock;`

```
    Product(String name, BigDecimal price, int stock) {        this.name = name;
        this.price = price;        this.stock = stock;
    }}
```

运行结果：

无线鼠标 价格`  99.00   `库存`  0 ` 机械键盘 价格`  299.00   `库存`  10 `

显示器 价格`  1299.00   `库存`  5 `

这一次库存跟着商品一起移动，因为它们根本不会被拆开。 `class Product { ... }` 定义了一个新类型， `new` `Product(...)` 创建了这个类型的一个具体商品， `products[j].price` 读取某个商品的价格。这些语法 7.2、

7.3 节会逐一讲解，现在只需要体会一点：**把相关的数据放在一起，错位问题就从根上消失了**。

### 7.1.3 面向对象是什么 MUST KNOW

面向对象编程（Object-Oriented Programming，OOP）是一种组织代码的方式：把程序看成一组相互协作 的对象（Object），每个对象既保存自己的数据（状态），又提供操作这些数据的方法（行为）。与之相对 的面向过程编程（Procedural Programming）把程序看成一串步骤，数据和处理数据的函数是分开的。

| **对比项** | **面向过程** | **面向对象** |
| --- | --- | --- |
| 基本单位 | 函数 + 散落的数据 | 对象（数据 + 行为） |
| 典型写法 | `decreaseStock(stocks, i, 3)` | `product.decreaseStock(3)` |
| 业务规则放在哪里 | 分散在各个调用处 | 集中在对象自己的方法里 |
| 适合的场景 | 简单计算、脚本、算法 | 业务概念多、规则复杂的系统 |

两者并不对立：对象的方法内部照样是一步一步的过程式代码。面向对象解决的是“代码规模变大以后怎样组 织”的问题，而后端系统恰恰是业务概念多、规则多、需求变化频繁的典型。

业界通常说面向对象有三大特性：

- **封装（Encapsulation）**：把数据藏在对象内部，只通过方法访问，由对象自己保证数据合法。这是本章 的核心。
- **继承（Inheritance）**：在已有类的基础上扩展出新类，见第 8 章。
- **多态（Polymorphism）**：同一个方法调用，根据对象的实际类型执行不同的实现，见第 8 章。它是 Spring 依赖注入的基础。

有的资料还会加上抽象（Abstraction）：只暴露必要的信息、隐藏实现细节。它贯穿上面三者。

### 7.1.4 为 MiniMall 建模：User、Product、Order MUST KNOW

建模（Modeling）就是把业务概念翻译成类：业务里的名词常常成为类或字段，动词常常成为方法。下面是 MiniMall 几个核心对象的类图（图中 - 表示私有、 + 表示公开，7.5 节讲解）：

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

**User**

-Long id

-String username

-String status

1 +disable() : void

1

拥有 下单

- 1

**Order** **Cart**

-String orderNo -String status

+add(product, quantity) : void +getTotalPrice() : BigDecimal +pay() : void

+cancel() : void

1 1

| 包含 | 包含 |
| --- | --- |
| \* | 1..\* |
| **CartItem** | **OrderItem** |
| -int quantity | -String productName |

-BigDecimal unitPrice +getSubtotal() : BigDecimal

引用 快照

**Product**

-BigDecimal price -int stock

+changePrice(newPrice) : void +decreaseStock(quantity) : void

读这张图时注意三点：

1. **每个类既有字段又有方法**。 `Product` 不只是“价格 + 库存”的数据袋，它还知道怎样安全地改价、扣库 存。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

2. **类之间有关系**。一个用户有多个订单，一个订单包含多条明细；购物车条目引用商品对象，订单明细保存 的却是下单那一刻商品的快照。两者的区别会在迷你项目和练习 7-12 中看到。
3. **字段与数据库表对应**。 `Product` 的字段对应第 19 章起使用的 `products` 表的列，只是命名从下划线风格 变成了驼峰风格（ `created_at` 变成 `createdAt` ）。

**开发者思维** **是不是所有东西都要写成类？** 不是。“名词找类、动词找方法”只是起点，真正的判断标准是：这个概念有没有需要保护的状态和规 则。

- `Product` 有价格、库存，还有“库存不能为负”的规则，值得做成类。
- “把元转换成分”只是一个纯计算，没有状态，写成工具类中的静态方法就够了（7.10.4）。
- 只用于在接口之间搬运数据、没有任何规则的对象，第 8 章会用更简洁的 record 表示。 为了“看起来面向对象”而把每个函数都包进一个类，只会增加理解成本。

### 7.2 类与对象 MUST KNOW

### 7.2.1 类是图纸，对象是按图纸造出来的东西 MUST KNOW

**通俗理解** **图纸与房子** 类像一张户型图纸：规定了房子有几个房间、每个房间叫什么，但图纸本身不能住人。对象是按图纸盖 出来的一套套房子，每套房子有自己的门牌号和自己的家具。同一张图纸可以盖出成百上千套房子，在 一套房子里摆家具，不会影响另一套。

回到 Java：类（Class）定义了一种对象有哪些字段（Field，也叫成员变量、属性）和方法 （Method）；对象（Object）是类的实例（Instance），在运行时通过 `new` 创建，每个对象都有自己 的一份字段。

下面的 `Product` 类有 5 个字段和 2 个方法：

`ProductBasicsDemo.java` **Java** `import java.math.BigDecimal;`

```
public class ProductBasicsDemo {
    public static void main(String[] args) {
```

 `Product keyboard = new` ` Product();           `` // 1.  `_创建对象，_` keyboard  `_保存它的引用_ `         System.out.println( `"刚创建：`id=" + keyboard.id + ", name=" + keyboard.name`

```
                + ", price=" + keyboard.price + ", stock=" + keyboard.stock                + ", onSale=" + keyboard.onSale);
```

`         keyboard.id = 1L `; ` // 2.  `_通过引用给字段赋值_ `         keyboard.name =  `"机械键盘";

```
        keyboard.price = new BigDecimal("299.00");        keyboard.stock = 10;
```

`         keyboard.onSale = true `; `         keyboard.printInfo();                        `` // 3.  `_通过引用调用方法_

`         System.out.println( `"买`  3  `个需要："`  + keyboard.subtotal(3)); ` ` Product sameOne = keyboard;                  `` // 4.  `_复制的是引用，不是对象_

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 sameOne.stock = 7; System.out.println("keyboard.stock = " + keyboard.stock); System.out.println("keyboard == sameOne ? " + (keyboard == sameOne));

 Product another = new Product(); _// 5. 另一个对象，哪怕内容一样_ another.id = 1L;

 another.name = "机械键盘"; System.out.println("keyboard == another ? " + (keyboard == another));

 keyboard = null; _// 6. keyboard 不再指向任何对象_ System.out.println("keyboard = " + keyboard);

 System.out.println("sameOne 仍然可用：" + sameOne.name); }

}

class Product { _// 字段（Field）：对象的状态_

 Long id; String name;

 BigDecimal price; int stock;

 boolean onSale;

 _// 方法（Method）：对象的行为_ BigDecimal subtotal(int quantity) {

 return price.multiply(BigDecimal.valueOf(quantity)); }

 void printInfo() { System.out.println("\[" + id + "\] " + name + " 价格 " + price + " 库存 " + stock + (onSale ? " 在售" : " 已下架"));

 } }

### 运行结果：

刚创建：id=null, name=null, price=null, stock=0, onSale=false \[1\] 机械键盘 价格 299.00 库存 10 在售

买 3 个需要：897.00 keyboard.stock = 7

keyboard == sameOne ? true keyboard == another ? false

keyboard = null sameOne 仍然可用：机械键盘

### 先看前三步（第 4～6 步在 7.2.3、7.2.4 讲解）：

- **class Product { ... }** 定义了一个类。字段写在类体里、方法外面；方法可以直接使用本对象的字段，

### 例如 subtotal 里的 price 。这两个方法没有 static ，它们属于对象，必须通过某个具体对象调用（7.6 节详细对比）。

- **new Product()** 在内存中创建一个新的 Product 对象，并返回它的引用（Reference）。 Product

### keyboard 声明了一个类型为 Product 的引用变量（Reference Variable），用来保存这个引用。

- **keyboard.name = ...** **、** **keyboard.printInfo()** 用点号通过引用访问对象的字段、调用对象的方法。
- **刚创建的对象，字段都有默认值**：引用类型为 null ， int 为 0 ， boolean 为 false 。这与第 4 章讲的

### 局部变量不同，局部变量没有默认值，不赋值就使用会编译失败。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

| **字段类型** | **默认值** |
| --- | --- |
| `byte` 、 `short` 、 `int` 、 `long` | `0` |
| `float` 、 `double` | `0.0` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| 引用类型（ `String` 、 `Long` 、 `BigDecimal` 、数组等） | `null` |

注意 `id` 的类型是 `Long` 而不是 `long` 。MiniMall 约定 ID 用包装类 `Long` ：新对象还没存入数据库时没有 ID，可以用 `null` 表示；如果用 `long` ，默认值 0 会和“ID 为 0”混淆。

### 7.2.2 内存图：栈里的引用，堆里的对象 MUST KNOW

第 4 章初步介绍过栈和堆，现在用它看清 `new` 到底做了什么。执行完第 2 步的赋值之后，内存大致如下：

`   Stack (main  `栈帧`)                  Heap` `   +---------------------+           +-----------------------+ `

```
  | keyboard  ref ------+---------->| Product               |
  +---------------------+           |   id      ref --------+--> Long(1)
                                    |   name    ref --------+--> String                                    |   price   ref --------+--> BigDecimal
                                    |   stock   10          |                                    |   onSale  true        |
                                    +-----------------------+
```

- 引用变量 `keyboard` 是 `main` 方法的局部变量，位于栈（Stack）中 `main` 方法的栈帧里；对象本身位于 堆（Heap）中。
- 引用变量里保存的不是对象本身，而是“能找到这个对象的值”，可以先把它理解为对象的地址。
- 对象的字段如果是引用类型，保存的同样是引用： `name` 指向一个 `String` 对象， `price` 指向一个 `BigDecimal` 对象，它们都是堆中独立的对象。
- 方法执行完，栈帧被弹出， `keyboard` 这个变量就消失了；堆中的对象会不会被回收，取决于还有没有别 的引用能找到它（7.9 节）。

**深入原理** **一个 Product 对象到底占多少内存？** **ADVANCED** 在 HotSpot JVM（Temurin 使用的 JVM）中，每个对象都以对象头（Object Header）开始，里面有 mark word（存放哈希码、锁状态、GC 年龄等）和指向类元数据的类型指针。在 64 位 JVM 上，堆小 于 32 GB 时默认开启压缩指针，对象头占 12 字节，每个引用字段占 4 字节，对象总大小按 8 字节对 齐。

于是本节的 `Product` ：12（对象头）+ 3 × 4（ `id` 、 `name` 、 `price` 三个引用）+ 4（ `int stock` ）+ 1 （ `boolean onSale` ）= 29 字节，对齐后为 32 字节。在 JDK 21 上用 `Instrumentation.getObjectSize` 实测： `new Object()` 为 16 字节， `Product` 为 32 字节。注意这是浅大小（Shallow Size），不包括它 引用的 `String` 、 `BigDecimal` 等对象。

这个细节的意义在于：内存里缓存 100 万个商品对象，开销远不止“100 万 × 几个字段”。第 15 章讲 JVM 内存时会再次用到这种估算。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

## 7.2.3 多个引用指向同一个对象 MUST KNOW

### 第 4 步 Product sameOne = keyboard; 没有创建新对象，它只是把 keyboard 中保存的引用复制了一份给 sameOne 。于是两个变量指向堆中的同一个对象，而第 5 步 new 出来的 another 是另一个对象：

 Stack Heap +---------------------+

 \| keyboard ref ------+---+ \| sameOne ref ------+---+----\> \[Product A\] name=机械键盘, stock=7

 \| another ref ------+--------\> \[Product B\] name=机械键盘, stock=0 +---------------------+

### 由此得到两个结论：

1. **通过任何一个引用修改对象，另一个引用都能“看到”变化**，因为从头到尾只有一个对象。所以

### sameOne.stock = 7 之后， keyboard.stock 也是 7。

2. **== 作用在引用类型上时，比较的是“是不是同一个对象”**，而不是内容是否相同。所以 keyboard == sameOne 为 true ， keyboard == another 为 false ，哪怕两者的名称一样。这与第 6 章 String 的 == 陷阱是同一个原理，比较内容要用 equals （7.8 节）。

### 同样的道理也适用于方法参数。第 5 章讲过 Java 只有值传递（Pass-by-Value）：传递引用类型参数时，复 制的是引用的值。

**PassReferenceDemo.java** **Java**

public class PassReferenceDemo { public static void main(String\[\] args) {

 Product mouse = new Product(); mouse.name = "无线鼠标";

 mouse.stock = 3;

 restock(mouse, 5); System.out.println("restock 之后：" + mouse.name + " 库存 " + mouse.stock);

 replace(mouse); System.out.println("replace 之后：" + mouse.name + " 库存 " + mouse.stock); }

 _// 参数 p 是 mouse 引用的副本：两者指向同一个对象_ static void restock(Product p, int amount) {

 p.stock = p.stock + amount; }

 _// 让副本 p 指向新对象，调用方的 mouse 不受影响_ static void replace(Product p) {

 p = new Product(); p.name = "新商品";

 p.stock = 100; }

}

class Product { String name;

 int stock; }

### 运行结果：

|  | Java 后端开发完整自学教材 · 第一卷（中） |  | 第 7 章 面向对象（一） |
| --- | --- | --- | --- |
| restock  | 之后：无线鼠标 | 库存 8 |  |
| replace  | 之后：无线鼠标 | 库存 8 |  |

### 两次调用时的内存状态：

 restock(mouse, 5) 执行时： main 栈帧: mouse ref ---+

 +---\> \[Product\] name=无线鼠标, stock 3 -\> 8 restock 栈帧: p ref ---+

 replace(mouse) 执行时： main 栈帧: mouse ref -------\> \[Product\] name=无线鼠标, stock=8 replace 栈帧: p ref -------\> \[Product\] name=新商品, stock=100（新对象）

### restock 通过副本 p 修改了共享的对象，调用方能看到； replace 只是让副本 p 改为指向一个新对象，

### mouse 仍然指向原来的商品，方法结束后新对象就没人引用了。

### 调试训练 复制出来的秒杀商品，把原商品也改了

### 现象（Symptom）：运营要基于“机械键盘”创建一个秒杀商品，开发写了“复制再修改”的代码。 上线后发现原商品的名称和价格也变成了秒杀版本。

### 错误信息（Error Message）：程序没有报错，输出的数据是错的：

秒杀商品：机械键盘【秒杀】 199.00 原商品： 机械键盘【秒杀】 199.00

### 有 bug 的代码（Broken Code）：

**CopyProductBugDemo.java** **Java**

import java.math.BigDecimal;

public class CopyProductBugDemo { public static void main(String\[\] args) {

 Product original = new Product(); original.name = "机械键盘";

 original.price = new BigDecimal("299.00"); original.stock = 10;

 Product flashSale = original; _// 本意：复制一份做秒杀商品_ flashSale.name = "机械键盘【秒杀】";

 flashSale.price = new BigDecimal("199.00");

 System.out.println("秒杀商品：" + flashSale.name + " " + flashSale.price); System.out.println("原商品： " + original.name + " " + original.price); }

}

class Product { String name;

 BigDecimal price; int stock;

}

### 可能原因（Possible Causes）：1. 修改秒杀商品的代码误用了 original 变量；2. 两个变量其实指向 同一个对象；3. 别的代码在之后又改了原商品。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

**排查过程（Investigation）**：1. 在 IDEA 中于打印语句处打断点，Variables 面板中 `original` 和 `flashSale` 后面显示的对象编号（形如 `Product@512` ）完全相同，说明它们是同一个对象。2. 在 Evaluate Expression 中执行 `original == flashSale` ，结果为 `true` 。3. 回到赋值语句 `Product` `flashSale = original;` ：这里没有 `new` ，所以没有创建新对象。

**根本原因（Root Cause）**：赋值语句复制的是引用，不是对象。 `flashSale` 和 `original` 指向同一个 `Product` ，修改任何一个都会影响“另一个”。

**修复（Fix）**：用 `new` 创建第二个对象，再把字段逐个复制过去：

`CopyProductFixedDemo.java`**（节选）** **Java** ` Product flashSale = copyOf(original);       `` //  `_真正创建了第二个对象_

` // new  `_一个新对象，再把字段逐个复制过去_ `static` `Product` `copyOf(Product source) {`

```
    Product copy = new Product();    copy.name = source.name;
```

`     copy.price = source.price;    ``// String`_、_` BigDecimal  `_不可变，共享同一个对象是安全的_ `     copy.stock = source.stock; `

```
    return copy;}
```

修复后运行：

秒杀商品：机械键盘【秒杀】`  199.00 ` 原商品： 机械键盘`  299.00 `

**预防（Prevention）**：看到 `A a2 = a1;` 时提醒自己“这是同一个对象”。需要副本时显式创建新对 象，7.3 节学完构造器后，可以把复制逻辑写成复制构造器 `Product(Product source)` 。注意这里只复制 了引用字段的引用（浅拷贝），之所以安全，是因为 `String` 和 `BigDecimal` 不可变；如果字段是一个 可变的列表，还需要把列表也复制一份。

### 7.2.4 null：不指向任何对象的引用 MUST KNOW

第 6 步 `keyboard = null;` 之后，内存变成这样：

`   keyboard  null            ( `不指向任何对象) `   sameOne   ref ----------> [Product A] name= `机械键盘`, stock=7`

- `null` 是引用类型变量的特殊值，表示“不指向任何对象”。
- 把 `keyboard` 设为 `null` 不会销毁对象：只要 `sameOne` 还指向它，它就继续存在。
- 打印 `null` 引用不会出错，字符串拼接会把它变成文字 `"null"` 。
- 但是，**通过** `null` **引用访问字段或调用方法，会抛出** `NullPointerException` （简称 NPE），这是 Java 后 端最常见的运行时异常。

**调试训练** **查不到商品时，下单代码抛出 NullPointerException** **现象（Symptom）**：购买存在的商品一切正常；用户购买一个已删除的商品（id=99）时，程序直接崩 溃。

**错误信息（Error Message）**：在 IDEA 中运行（输出较长，书中按页面宽度折行显示，下同）：

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "Product.subtotal(int)" because "product" is null

at NullProductDemo.main(NullProductDemo.java:6)

### 有 bug 的代码（Broken Code）：

**NullProductDemo.java** **Java**

import java.math.BigDecimal;

public class NullProductDemo { public static void main(String\[\] args) {

 Product product = findById(99L); _// 数据库里没有 id=99 的商品_ BigDecimal total = product.subtotal(2);

 System.out.println("应付：" + total); }

| _// 模拟_ | _“按 id 查询商品”：查不到时返回 null_ |
| --- | --- |
| static | Product findById(long id) { |
| if |  (id == 1L) { |
|  | Product p = new Product(); |
|  p.name =  | "机械键盘"; |
|  p.price =  | new BigDecimal("299.00"); |

 return p; }

 return null; }

}

class Product { String name;

 BigDecimal price;

 BigDecimal subtotal(int quantity) { return price.multiply(BigDecimal.valueOf(quantity));

 } }

### 可能原因（Possible Causes）：1. 查询方法在查不到数据时返回了 null ；2. 调用方没有判断就直接

### 使用；3. 对象存在，但它的某个引用字段（如 price ）是 null 。

**排查过程（Investigation）**：1. 读异常信息的后半句。JDK 14 引入、JDK 15 起默认开启的“有帮助 的空指针信息”（Helpful NullPointerExceptions）会指出哪个表达式为 null ，这里是变量 product ，排除了原因 3。2. 看堆栈 at NullProductDemo.main(NullProductDemo.java:6) ，定位到第 6 行 product.subtotal(2) 。3. 在第 5 行打断点，Step Into 进入 findById(99L) ，确认 99 不满足条件， 方法执行到了 return null 。

### 根本原因（Root Cause）： findById 用 null 表示“查不到”，调用方却默认它一定返回对象。

### 修复（Fix）：

**Java**

Product product = findById(99L); if (product == null) { _// 卫语句：先处理“查不到”的情况_

 System.out.println("商品不存在：id=99"); _// 真实接口中返回 404（第 35 章）_ return;

} BigDecimal total = product.subtotal(2);

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

**预防（Prevention）**：返回 `null` 的方法要在方法名或注释中写清楚，调用方在使用前判空。第 11 章 会用“抛出业务异常”代替返回 `null` ，第 13 章会介绍用 `Optional` 表达“可能不存在”。

**重要说明** **为什么有时在空指针信息中看不到变量名**

同一个程序，如果用 `java NullProductDemo.java` 直接运行，或用不带参数的 `javac` 编译后运行，信息 会变成：

```
Exception in thread "main" java.lang.NullPointerException:
    Cannot invoke "Product.subtotal(int)" because "<local1>" is null
```

局部变量的名字属于调试信息， `javac` 默认不把它写进 `.class` 文件，JVM 只能用“第 1 号局部变量” 来称呼它。IDEA 和 Maven 默认使用 `-g` 参数编译、保留调试信息，所以在真实项目中你会看到变量 名。字段则不受影响，总能显示为 `this.items` 这样的形式。

### 7.3 构造器 Constructor MUST KNOW

### 7.3.1 构造器是什么 MUST KNOW

7.2 节的写法是先 `new` 一个“空壳”对象，再一行一行给字段赋值，中间任何一步忘写，就会得到一个半成 品对象。构造器（Constructor，也叫构造方法）是创建对象时自动执行的一段特殊代码，用来给新对象的字 段赋初值、检查参数是否合法，让“创建”和“初始化”一步完成。

构造器的语法特点：

- 名字必须与类名完全相同；
- 没有返回类型，连 `void` 也不写；
- 不能像普通方法那样随意调用，只能由 `new` 触发，或在另一个构造器中通过 `this(...)` （本类）、 `super(...)` （父类，第 8 章）调用。

**重要说明** **本书中编译错误信息的语言**

在简体中文 Windows 上， `javac` 默认输出中文的编译错误，本书展示的是中文环境下的真实输出。英

文环境下的内容完全对应，必要时会在正文中附上英文原文，方便你搜索资料。

**常见错误** **给构造器加了 void，它就不再是构造器**

错误写法：

**Java**

```
class Product {    String name;
```

 `public` `void` ` Product(String name) {    `` //  `_多写了_`  void ` `this.name = name;`

```
    }}
```

| Java 后端开发完整自学教材 · 第一卷（中） |  | 第 7 章 面向对象（一） |
| --- | --- | --- |
| 后果：编译器把它当成一个恰好与类同名的普通方法。类里没有任何构造器，编译器于是自动生成一个 |  |  |
| 无参构造器， `new Product("`机械键盘`")` |  编译失败： |  |

` VoidConstructorMistake.java:3:  `错误: 无法将类`  Product `中的构造器`  Product `应用到给定类型; `         Product p = new Product(" `机械键盘`");`

 ^ 需要: 没有参数

 找到`:    String` 原因: 实际参数列表和形式参数列表长度不同

` 1  `个错误

英文环境下的信息是 `constructor Product in class Product cannot be applied to given types` 。注 意“需要: 没有参数”：这说明类里只剩编译器生成的无参构造器。正确写法是去掉 `void` 。

### 7.3.2 默认构造器：什么时候有，什么时候消失 MUST KNOW

如果一个类没有声明任何构造器，编译器会自动生成一个无参的默认构造器（Default Constructor）。它不 做任何赋值（只调用父类构造器，第 8 章），访问级别与类相同。这就是 7.2 节中 `new Product()` 能够编译 的原因，练习 7-19 会用 `javap` 让你亲眼看到它。

但是，**只要你写了任何一个构造器，编译器就不再生成默认构造器**：

`DefaultConstructorGone.java` **Java**

```
public class DefaultConstructorGone {
    public static void main(String[] args) {
        Product draft = new Product();    }
}
class Product {    String name;
    Product(String name) {        this.name = name;
    }}
```

编译结果：

` DefaultConstructorGone.java:3:  `错误: 无法将类`  Product `中的构造器`  Product `应用到给定类型; `         Product draft = new Product(); `

 ^ 需要`: String`

 找到: 没有参数 原因: 实际参数列表和形式参数列表长度不同

` 1  `个错误

这个错误在真实项目中经常以另一种面目出现：你给实体类加了一个带参构造器，项目里其他地方、测试代码 或框架原本使用的无参构造器就都失效了。解决办法有两种：调用时提供参数，或者确实需要无参创建时，显 式写一个无参构造器。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 开发者思维 实体类为什么常常保留一个无参构造器？

### 从封装角度看，强迫调用方 new Product(name, price, stock) 一次给全必填信息最安全。但不少框架

### 是“先用无参构造器创建对象，再逐个填充字段”的，例如第 33 章 MyBatis 把查询结果映射成实体对 象时，最常见的方式就是这样。

### 所以 MiniMall 的实体类会同时提供两个构造器：一个给框架使用的无参构造器，一个给业务代码使 用、带校验的构造器（7.10 节）。这是“严格封装”和“框架约定”之间的务实折中；第 8 章的 record 和第 33 章的构造器映射提供了更严格的选择。

## 7.3.3 构造器重载与 this(...) 链式调用 MUST KNOW

### 一个类可以有多个参数列表不同的构造器，这叫构造器重载（Constructor Overloading），规则与第 5 章的 方法重载相同。商品刚录入时可能还不知道库存，于是提供多个“入口”：

**ConstructorDemo.java** **Java**

import java.math.BigDecimal;

public class ConstructorDemo { public static void main(String\[\] args) {

 System.out.println("== new Product()"); Product draft = new Product();

 System.out.println(draft.describe());

 System.out.println("== new Product(name, price)"); Product mouse = new Product("无线鼠标", new BigDecimal("99.00")); System.out.println(mouse.describe());

 System.out.println("== new Product(name, price, stock)"); Product keyboard = new Product("机械键盘", new BigDecimal("299.00"), 10); System.out.println(keyboard.describe());

 } }

class Product { String name;

 BigDecimal price; int stock;

 _// 1. 无参构造器：先建一个“草稿”商品，之后再补全信息_ Product() {

 this("未命名商品", BigDecimal.ZERO, 0); System.out.println(" Product() 执行完毕");

 }

 _// 2. 两个参数：刚上架还没有库存，库存默认为 0_ Product(String name, BigDecimal price) {

 this(name, price, 0); _// 委托给三个参数的构造器_ System.out.println(" Product(String, BigDecimal) 执行完毕"); }

 _// 3. 三个参数：真正给字段赋值的“主构造器”_ Product(String name, BigDecimal price, int stock) {

 this.name = name; _// this.name 是字段，name 是参数_ this.price = price;

 this.stock = stock; System.out.println(" Product(String, BigDecimal, int) 执行完毕");

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

```
    }
```

 `String` `describe() {` ` return name +  `" 价格 "`  + price +  `" 库存 "`  + stock; `

```
    }}
```

运行结果：

`== new Product()` `   Product(String, BigDecimal, int)  `执行完毕

`   Product()  `执行完毕 未命名商品 价格`  0  `库存`  0 `

`== new Product(name, price)` `   Product(String, BigDecimal, int)  `执行完毕

`   Product(String, BigDecimal)  `执行完毕 无线鼠标 价格`  99.00  `库存`  0 `

`== new Product(name, price, stock)` `   Product(String, BigDecimal, int)  `执行完毕

机械键盘 价格`  299.00  `库存`  10 `

`this(...)` 表示“调用本类的另一个构造器”。三个构造器中只有一个真正给字段赋值，另外两个都委托 （Delegate）给它。好处是赋值逻辑以及将来要加的校验只写在一处，不会出现“改了一个构造器、忘了另 一个”的情况。执行顺序如下：

| **两参构造器** | this(...) | **三参构造器** | 返回 | **两参构造器** |
| --- | --- | --- | --- | --- |
| 被 new 调用 |  | 给字段赋值 |  | 执行剩余语句 |
| 从运行结果也能看出：被委托的三参构造器先执行完，才回到调用者的剩余语句。 |  |  |  | `this(...)` 有两条硬性规 |

则，违反时的编译错误如下：

` ThisNotFirst.java:7:  `错误: 对`this`的调用必须是构造器中的第一个语句 `         this(name, 0); `

 ^ ` 1  `个错误

` RecursiveCtor.java:9:  `错误: 递归构造器调用 `         this(); `

 ^ ` 1  `个错误

1. **必须是构造器中的第一条语句**（英文信息： `call to this must be first statement in constructor` ）。
2. **不能形成循环调用**： `Product()` 调用 `this("`未命名`")` ， `Product(String)` 又调用 `this()` ，就永远无法真

正完成构造（英文信息： `recursive constructor invocation` ）。

**版本说明** **JDK 25：构造器“第一条语句”的限制被放宽**

从 JDK 22 开始，这项改进以预览特性的形式出现，JDK 25 通过 JEP 513（Flexible Constructor

Bodies）正式发布：允许在 `this(...)` 或 `super(...)` 之前写一些不访问当前对象的语句，例如先校验 参数。本书以 JDK 21 为基线，仍然遵守“第一条语句”规则。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

## 7.3.4 this 关键字 MUST KNOW

### this 是一个指向“当前对象”的引用：哪个对象调用了这个方法（或者正在被这个构造器初始化）， this 就指向谁。它有三种常见用途：

| **用法** | **示例** | **作用** |
| --- | --- | --- |
| this.字段 | this.name = name; | 区分同名的字段与参数 |
| this(...) | this(name, price, 0); | 调用本类的另一个构造器 |
| 把 this 当作值 | cart.add(this) 、 return this; | 把当前对象传出去或返回 |

### 为什么需要 this.name ？在构造器 Product(String name, ...) 中，参数 name 和字段 name 同名，参数会

### 遮蔽（Shadow）同名字段：在方法体内直接写 name ，指的是参数。写成 this.name ，才表示“当前对象的 name 字段”。

### this 怎么知道该指向谁？可以把每个实例方法想象成多了一个隐藏参数：

 keyboard.describe() 大致相当于 describe(this = keyboard) mouse.describe() 大致相当于 describe(this = mouse)

### 同一份方法代码，因为 this 不同，读到的就是不同对象的字段。这也解释了 7.6 节的一条规则：静态方法不

### 属于任何对象，没有这个隐藏参数，所以静态方法中不能使用 this 。

### 调试训练 构造器里明明赋值了，字段却是 null

### 现象（Symptom）：注册用户后，邮箱正常，用户名却是 null ，后续计算用户名长度时程序崩溃。

### 错误信息（Error Message）：

用户名：null 邮箱：alice@example.com

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.length()" because "user.username" is null

at ThisBugDemo.main(ThisBugDemo.java:6)

### 有 bug 的代码（Broken Code）：

**ThisBugDemo.java** **Java**

public class ThisBugDemo { public static void main(String\[\] args) {

 User user = new User("alice", "alice@example.com"); System.out.println("用户名：" + user.username);

 System.out.println("邮箱：" + user.email); System.out.println("用户名长度：" + user.username.length());

 } }

class User { String username;

 String email;

 User(String username, String email) { username = username; _// 本意是给字段赋值_

 this.email = email;

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一） }

```
}
```

**可能原因（Possible Causes）**：1. 构造器没有执行到赋值语句；2. 赋值赋给了别的变量；3. 之后有代 码把字段改回了 `null` 。

**排查过程（Investigation）**：1. NPE 信息指出为 `null` 的是 `user.username` ，说明 `user` 对象存在， 问题出在它的字段上。2. 在构造器第一行打断点，Step Over 执行 `username = username;` ，观察 Variables 面板：参数 `username` 的值是 `"alice"` ，展开 `this` ，字段 `username` 仍然是 `null` 。3. 对比 下一行 `this.email = email;` ，执行后 `this.email` 有值，差别就在 `this.` 。IDEA 也会在第一行给出 “变量被赋值给自身”的黄色警告。

**根本原因（Root Cause）**：参数 `username` 遮蔽了同名字段， `username = username;` 是把参数赋值给 参数自己，字段从未被赋值。

**修复（Fix）**：

**Java**

```
User(String username, String email) {    this.username = username;
    this.email = email;}
```

**预防（Prevention）**：在构造器和 setter 中给字段赋值，一律写 `this.` ；不要忽略 IDE 的黄色警告； 用 IDEA 的 Generate（Windows 快捷键 Alt+Insert）生成构造器，减少手写错误。

### 7.3.5 new 一个对象，到底发生了什么 MUST KNOW

把前面的内容串起来，执行 `Product p = new Product("`机械键盘`", price, 10);` 时，大致经历下面几步：

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

**new Product(...)**

遇到 new 表达式

仅在第一次使用这个类时

**类加载与初始化**

加载 Product.class，执行静态初始化（7.6.3）

每次 new 都会执行

**分配内存**

在堆上为对象分配空间

**字段置默认值**

数值为 0，boolean 为 false，引用为 null

**执行实例初始化**

字段的初始值表达式与实例代码块，按书写顺序

**执行构造器体**

校验参数、给字段赋值

**返回引用**

把对象的引用赋给变量 p

这张图能解释很多现象：

1. **字段为什么有默认值**：分配内存后、执行任何代码之前，字段已经被置为 0、 `false` 或 `null` 。
2. **构造器中抛出异常会怎样**： `new` 表达式不会完成，调用方拿不到引用，自然也用不到这个半成品对象。这

正是 7.4 节在构造器中做参数校验的理论基础。

3. **字段初始值和实例代码块在构造器体之前执行**：7.6.3 会用程序验证完整的初始化顺序。
4. **有父类时还要先执行父类的构造器**：这一步在第 8 章讲继承时补上。

**面试提示** **构造器能被重写吗？**

不能。重写（Override）发生在父类与子类之间，针对的是被继承的方法；而构造器不会被子类继承，

子类只能在自己的构造器里通过 `super(...)` 调用父类构造器（第 8 章）。构造器可以重载 （Overload）。

面试官常常接着追问：“构造器可以是 private 的吗？”可以。工具类（7.10.4）用私有构造器禁止创建 对象，单例模式（第 56 章）用它控制对象只能创建一个。

### 7.4 封装 Encapsulation MUST KNOW

### 7.4.1 public 字段的代价 MUST KNOW

先看看字段谁都能改会发生什么：

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

**PublicFieldProblemDemo.java** **Java**

import java.math.BigDecimal;

public class PublicFieldProblemDemo { public static void main(String\[\] args) {

 Product p = new Product(); p.name = "机械键盘";

 p.price = new BigDecimal("299.00"); p.stock = 1;

 _// 某处促销代码写错了：本想“减 50 元”，却把价格直接改成了 -50_ p.price = new BigDecimal("-50.00");

 _// 另一处下单代码忘了检查库存，直接扣减_ p.stock = p.stock - 3;

 BigDecimal total = p.price.multiply(BigDecimal.valueOf(3)); System.out.println("价格：" + p.price + "，库存：" + p.stock

 + "，买 3 件应付：" + total); }

}

class Product { public String name;

 public BigDecimal price; public int stock;

}

### 运行结果：

价格：-50.00，库存：-2，买 3 件应付：-150.00

### 应付 -150 元的订单，如果后续流程直接拿这个金额去结算或退款，平台就要倒贴钱；库存 -2 则意味着卖出 了根本不存在的商品。根源在于：价格和库存的合法性没有任何代码负责，任何拿到 Product 引用的代码都 能随意改写字段。在几十个开发者、几十万行代码的后端项目里，“大家都小心一点”不是方案。

### 通俗理解 ATM 取款机

### 银行不会打开金库让客户自己拿钱，而是提供一台 ATM：你只能通过“查询余额”“取款”这几个按钮 操作，取款前机器会检查密码和余额。金库相当于对象的 private 字段，按钮相当于 public 方法，机器 内部的检查就是方法里的校验逻辑。

### 准确地说，封装（Encapsulation）就是把对象的状态隐藏起来，只暴露经过设计的操作，由对象自己保 证状态始终合法。

## 7.4.2 private 字段 + 业务方法：让对象自己守住规则 MUST KNOW

**EncapsulatedProductDemo.java** **Java**

import java.math.BigDecimal;

public class EncapsulatedProductDemo { public static void main(String\[\] args) {

 Product keyboard = new Product("机械键盘", new BigDecimal("299.00"), 10); keyboard.decreaseStock(3);

 System.out.println(keyboard.getName() + " 剩余库存：" + keyboard.getStock());

| Java 后端开发完整自学教材 · 第一卷（中） |  | 第 7 章 面向对象（一） |
| --- | --- | --- |
| try { |  |  |
|  keyboard.changePrice(new | BigDecimal("-50.00")); |  |

 } catch (IllegalArgumentException e) { System.out.println("改价失败：" + e.getMessage()); }

 try { keyboard.decreaseStock(100); } catch (IllegalStateException e) { System.out.println("扣库存失败：" + e.getMessage()); }

 try { new Product(" ", new BigDecimal("10.00"), 1); } catch (IllegalArgumentException e) { System.out.println("创建失败：" + e.getMessage()); }

 System.out.println("最终状态：" + keyboard.getName() + " 价格 " + keyboard.getPrice() + " 库存 " + keyboard.getStock()); }

}

class Product { private String name;

 private BigDecimal price; private int stock;

 Product(String name, BigDecimal price, int stock) { this.name = requireName(name);

 this.price = requirePrice(price); if (stock \< 0) {

 throw new IllegalArgumentException("库存不能为负数：" + stock); }

 this.stock = stock; }

 _// ---------- 读：getter ----------_ public String getName() {

 return name; }

 public BigDecimal getPrice() { return price;

 }

 public int getStock() { return stock;

 }

 _// ---------- 写：带校验的业务方法 ----------_ public void rename(String newName) { this.name = requireName(newName); }

 public void changePrice(BigDecimal newPrice) { this.price = requirePrice(newPrice); }

 public void decreaseStock(int quantity) { if (quantity \<= 0) {

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 throw new IllegalArgumentException("扣减数量必须大于 0：" + quantity); }

 if (quantity \> stock) { throw new IllegalStateException(

 "库存不足：剩余 " + stock + "，需要 " + quantity); }

 stock -= quantity; }

| public | void increaseStock(int quantity) { |  |  |
| --- | --- | --- | --- |
| if |  (quantity \<= 0) { |  |  |
|  | throw new IllegalArgumentException("增加数量必须大于 0 | ：" |  + quantity); |

 } stock += quantity;

 }

| _// ----------_  |  | _校验逻辑集中在一处 ----------_ |
| --- | --- | --- |
| private |  | static String requireName(String name) { |
| if |  |  (name == null \|\| name.isBlank()) { |
|  |  | throw new IllegalArgumentException("商品名称不能为空"); |

 } return name.strip();

 }

| private |  | static BigDecimal requirePrice(BigDecimal price) { |
| --- | --- | --- |
| if |  |  (price == null \|\| price.signum() \< 0) { |
|  |  | throw new IllegalArgumentException("价格不能为空或负数：" + price); |

 } return price;

 } }

### 运行结果：

机械键盘 剩余库存：7 改价失败：价格不能为空或负数：-50.00

扣库存失败：库存不足：剩余 7，需要 100 创建失败：商品名称不能为空

最终状态：机械键盘 价格 299.00 库存 7

### 非法的改价和扣减都被拒绝了，对象始终保持合法。设计要点：

- **字段全部 private**：外部代码再写 keyboard.stock = -2 会直接编译失败（7.5 节的访问控制）。
- **构造器校验**：对象一“出生”就是合法的。参数不合法时构造器抛出异常， new 不会返回半成品

### （7.3.5）。

- **修改操作是有业务含义的方法**： changePrice 、 decreaseStock 、 increaseStock ，而不是“万能”的

### setStock 。

- **校验逻辑集中在 private static 方法里**：构造器和修改方法共用，规则只写一次。它们是 private 的， 因为外部不需要知道；也是 static 的，因为只检查参数、不读写对象字段（7.6 节）。
- **用异常表示“这个操作不被允许”**： IllegalArgumentException 表示参数不合法， IllegalStateException 表示对象当前的状态不允许这个操作（例如库存不足）。示例里的 try/catch 只 是为了在一个程序中演示多种失败。第 11 章系统讲解异常，并设计带错误码的业务异常 BusinessException ；第 35 章用全局异常处理器把这类业务失败统一转换成 HTTP 400、409 等错误响 应，35.7.5 节还会解释为什么不把 IllegalArgumentException 一律映射成 400。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

这里有一个重要概念：不变式（Invariant），即对象在任何时刻都必须满足的条件，例如“名称非空、价格 不小于 0、库存不小于 0”。封装的目标可以精确地表述为：**除了构造器和本类的方法，没有任何途径能修改** **对象的状态；而构造器和这些方法都会维护不变式**。

**开发者思维** **为什么是 decreaseStock(3)，而不是 setStock(getStock() - 3)？**

1. **规则内聚**：“扣减数量必须为正、不能超过现有库存”是商品自己的规则，写在 `decreaseStock` 里 只需写一次。如果提供 `setStock` ，每个调用方都要自己检查，迟早有人忘记。
2. **表达业务意图**：读代码的人看到 `decreaseStock` 就知道发生了“扣库存”； `setStock(7)` 只说明 “库存变成了 7”，看不出原因。
3. **为并发做准备**：“读出来、减一下、写回去”在多线程下会丢失更新（第 16 章），放到数据库里要 写成 `UPDATE products SET stock = stock - ? WHERE id = ? AND stock >= ?` （第 23 章）。把扣库 存收拢成一个方法，以后修改实现只需要改一处。

这背后的原则常被概括为“告诉对象做什么，而不是把数据要出来自己算”（Tell, Don't Ask）。

### 7.4.3 getter/setter：约定与误区 MUST KNOW

Java 社区有一套命名约定，称为 JavaBean 规范：字段 `price` 的读方法叫 `getPrice()` ，写方法叫 `setPrice(...)` ； `boolean` 字段 `onSale` 的读方法叫 `isOnSale()` 。很多框架依赖这套约定自动读写对象，例 如第 31 章的 Jackson 把对象转成 JSON 时，就是通过 getter 找到属性的。

但“能生成”不等于“应该全部生成”。以订单状态为例：订单只能从“待支付”变成“已支付”或“已取 消”，如果提供 `setStatus(String)` ，任何代码都能把已取消的订单改回“已支付”。正确的做法是只提供表 达业务动作的方法：

`OrderStateDemo.java` **Java**

| `import` | `  java.math.BigDecimal; ` |
| --- | --- |
| `import` | `  java.time.LocalDateTime; ` |
| `public` | `class` `OrderStateDemo` { |
| `public` | `static` `void` `main(String[] args) {` |
|  | `Order order = new` `Order`(`"20261101103000001482913"`, `1001L`, |
|  | `new` `BigDecimal`(`"897.00"));` |

`         System.out.println( `"新订单状态："`  + order.getStatus()); ` `         order.pay(); `

`         System.out.println( `"支付后状态："`  + order.getStatus() ` + "，已记录支付时间："`  + (order.getPaidAt() != null)); `

 `try` { `             order.cancel();  `` //  `_已支付的订单不能直接取消，应该走退款流程_

 } `catch (IllegalStateException e) {` `             System.out.println( `"取消失败："`  + e.getMessage()); `

```
        }
        try {
```

`             order.pay();     `` //  `_重复支付_ } `catch (IllegalStateException e) {`

`             System.out.println( `"重复支付被拒绝："`  + e.getMessage()); ` }

```
    }}
```

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

class Order { _// 状态常量（static final 见 7.6、7.7；第 8 章会改用枚举 OrderStatus）_ static final String PENDING\_PAYMENT = "PENDING\_PAYMENT"; static final String PAID = "PAID";

 static final String CANCELLED = "CANCELLED";

 private final String orderNo; private final Long userId;

 private final BigDecimal totalAmount; private String status;

 private LocalDateTime paidAt; private LocalDateTime cancelledAt;

 Order(String orderNo, Long userId, BigDecimal totalAmount) { this.orderNo = orderNo;

 this.userId = userId; this.totalAmount = totalAmount;

 this.status = PENDING\_PAYMENT; _// 新订单一定是“待支付”_ }

| _// 没有_ |  |  _setStatus_ |  | _：状态只能沿着业务规则允许的路线变化_ |
| --- | --- | --- | --- | --- |
| void | pay | () { |  |  |
| if |  |  |  |  (!PENDING\_PAYMENT.equals(status)) { |
|  |  | throw | new | IllegalStateException("只有待支付订单才能支付，当前：" + status); |

 } status = PAID;

 paidAt = LocalDateTime.now(); }

| void |  | cancel() { |  |
| --- | --- | --- | --- |
| if |  |  |  (!PENDING\_PAYMENT.equals(status)) { |
|  |  | throw new | IllegalStateException("只有待支付订单才能取消，当前：" + status); |

 } status = CANCELLED;

 cancelledAt = LocalDateTime.now(); }

 String getStatus() { return status;

 }

 LocalDateTime getPaidAt() { return paidAt;

 }

 _// getOrderNo()、getUserId() 等其余 getter 写法相同，此处省略_ }

### 运行结果：

新订单状态：PENDING\_PAYMENT 支付后状态：PAID，已记录支付时间：true

取消失败：只有待支付订单才能取消，当前：PAID 重复支付被拒绝：只有待支付订单才能支付，当前：PAID

### Order 把 MiniMall 约定的状态流转规则（ PENDING\_PAYMENT → PAID 、 PENDING\_PAYMENT → CANCELLED ）封装 在 pay() 和 cancel() 中，并且顺带记录了支付时间和取消时间，调用方不可能“改了状态却忘了记时

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

间”。 `orderNo` 、 `userId` 、 `totalAmount` 声明为 `private final` ，创建后不能再改（7.7 节）。第 8 章会用 枚举 `OrderStatus` 和 `canTransitionTo` 方法把这套规则表达得更完整。

**常见错误** **无脑生成全部 getter 和 setter**

错误写法：类一写完，就用 IDE 为所有字段生成 getter 和 setter。

后果：private 字段形同 public， `setPrice(new BigDecimal("-50"))` 和直接改字段没有区别； `id` 、 `status` 、 `createdAt` 这些不该被随意修改的字段也暴露了出去。

正确写法：getter 按需提供；修改操作优先设计成带校验的业务方法（ `changePrice` 、 `decreaseStock` 、 `pay` ）；确实需要 setter 时，在 setter 里做校验。

另一个与命名相关的坑： `boolean` 字段不要命名为 `isOnSale` 。IDE 会为它生成 `isOnSale()` 和 `setOnSale()` ，框架据此推断出的属性名是 `onSale` ，与字段名不一致，在 JSON 序列化和数据库映射时 容易出现名字对不上的问题。字段直接叫 `onSale` 即可。

### 7.4.4 别让可变字段从 getter “漏”出去 MUST KNOW

封装还有一个容易被忽略的漏洞：getter 返回了内部的可变对象。假设订单把明细放在一个列表里 （ `ArrayList` 可以理解为能自动变长的数组，第 9 章详解）：

**Java**

```
public class Order {
    private final List<OrderItem> items = new ArrayList<>();
```

 `public` `List<OrderItem> getItems() {` ` return items;                  `` //  `_把内部列表的引用直接交了出去_

```
    }}
```

` //  `_调用方_ ` order.getItems().clear();              `` //  `_绕过_`  Order  `_的所有规则，明细被清空了_

字段虽然是 private，但 getter 交出去的是同一个列表对象的引用，这正是 7.2.3 讲的“多个引用指向同一个 对象”。两种常见修复：

- **返回只读视图**： `return Collections.unmodifiableList(items);` ，调用方可以遍历，一旦尝试修改就会抛 出 `UnsupportedOperationException` 。迷你项目中 `Cart.getItems()` 就是这样做的。
- **防御性复制**（Defensive Copy）：构造器接收外部传入的列表时，用 `List.copyOf(list)` 复制一份，避

免调用方事后修改原列表影响对象。练习 7-16 会让你亲手修复这类问题。

### 7.4.5 不可变对象初识 MUST KNOW

如果一个对象创建之后状态就永远不变，它就是不可变对象（Immutable Object）。第 6 章的 `String` 和 `BigDecimal` 都是不可变的： `price.add(x)` 不会修改 `price` ，而是返回一个新的 `BigDecimal` 。 业务中也有很多天然不该变的东西，例如订单的收货地址：下单那一刻确定的地址，不应该因为用户后来修改 了地址簿而改变。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

**ImmutableAddressDemo.java** **Java**

public class ImmutableAddressDemo { public static void main(String\[\] args) {

 ShippingAddress home = new ShippingAddress( "张三", "13800001234", "浙江省", "杭州市", "西湖区文三路 100 号"); ShippingAddress office = home.withDetail("滨江区网商路 699 号");

 System.out.println("home = " + home); System.out.println("office = " + office);

 System.out.println("home == office ? " + (home == office)); }

}

| _// final 类_ |  _+ private final 字段 + 没有 setter = 不可变对象_ |
| --- | --- |
| final class | ShippingAddress { |
| private | final String receiver; |
| private | final String phone; |
| private | final String province; |
| private | final String city; |
| private | final String detail; |

 ShippingAddress(String receiver, String phone, String province, String city, String detail) {

 this.receiver = requireText(receiver, "收货人"); this.phone = requireText(phone, "手机号");

 this.province = requireText(province, "省份"); this.city = requireText(city, "城市");

 this.detail = requireText(detail, "详细地址"); }

 _// “修改”不会改变当前对象，而是返回一个新对象_ ShippingAddress withDetail(String newDetail) {

 return new ShippingAddress(receiver, phone, province, city, newDetail); }

 String getReceiver() { return receiver;

 }

 String getPhone() { return phone;

 }

 String getDetail() { return detail;

 }

 @Override public String toString() { _// 7.8 节讲解 toString；手机号脱敏后再输出_ String maskedPhone = phone.substring(0, 3) + "\*\*\*\*" + phone.substring(7); return receiver + " " + maskedPhone + " " + province + city + detail; }

| private |  | static String | requireText(String value, String fieldName) { |  |
| --- | --- | --- | --- | --- |
| if |  |  (value == null |  \|\| value.isBlank()) { |  |
|  |  | throw new | IllegalArgumentException(fieldName +  | "不能为空"); |

 } return value.strip();

 } }

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

运行结果：

` home   =  `张三`  138****1234  `浙江省杭州市西湖区文三路`  100  `号 ` office =  `张三`  138****1234  `浙江省杭州市滨江区网商路`  699  `号

```
home == office ? false
```

`withDetail` 没有修改 `home` ，而是返回了一个新地址对象。设计不可变类的规则：

1. 所有字段 `private final` （7.7 节）：只能在构造器中赋值一次；
2. 不提供任何修改字段的方法，需要“修改”时返回一个新对象；
3. 类本身声明为 `final` ，防止子类添加可变状态（7.7.4）；
4. 如果字段引用了可变对象（如 `List` ），构造器中做防御性复制，getter 不暴露内部可变对象（7.4.4）。

不可变对象最大的好处是可以放心共享。假设两个订单都引用了 `home` ：

`   order1.address ---+ ` `                     +---> [ShippingAddress A]  `文三路`  100  `号（永远不会变）

`   order2.address ---+ ` `   office ---------------> [ShippingAddress B]  `网商路`  699  `号（` withDetail  `新建）

没有人能修改地址 A，所以两个订单共享它不会互相影响；同样的原因，多个线程同时读取它也是安全的（第 16 章），它还适合作为 `HashMap` 的 key（前提是按 7.8 节重写了 `equals` 和 `hashCode` ，第 9 章详解）。

**最佳实践** **什么时候把类设计成不可变**

值对象（Value Object，由“值”而不是 ID 决定身份的对象，如金额、地址、商品规格）、快照（订单

明细中下单时的价格）、配置项、请求与响应 DTO（第 8 章用 record 实现）都应优先设计成不可变 的。

实体（User、Product、Order 这类有 ID、状态会随业务变化的对象）通常是可变的，但可变性必须通 过业务方法受控地暴露。经验法则：能不可变就不可变，必须可变时，让变化只发生在少数几个经过校 验的方法里。

### 7.5 包与访问修饰符 MUST KNOW

### 7.5.1 包：类的“籍贯”和“文件夹” MUST KNOW

项目中有成百上千个类时，会遇到两个问题：怎样分组管理？不同模块都想叫 `Product` 怎么办？包 （Package）同时解决这两个问题。

**通俗理解** **籍贯与门牌**

全国叫“张伟”的人很多，加上籍贯（“浙江杭州的张伟”）就能区分开。包就是类的“籍贯”：

`com.example.minimall.entity.Product` 和 `com.example.minimall.dto.Product` 是两个不同的类。包还 对应磁盘上的目录，就像门牌号对应一栋真实的楼。

准确地说，包是 Java 的命名空间（Namespace），也是访问控制的边界。类的完整名称叫全限定名 （Fully Qualified Name），等于“包名 + 点 + 类名”。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 使用包的规则：

- 源文件的第一条语句（注释除外）写 package com.example.minimall.entity; 。
- 包名全小写，通常以公司域名倒写开头，避免与别人的类重名： example.com 倒写为 com.example ，再加

### 上项目名和模块名。

- 包名与目录结构一一对应： com.example.minimall.entity.Product 必须放在

### .../com/example/minimall/entity/Product.java 。

- 一个 .java 文件最多有一个 public 顶层类，文件名必须与它同名（第 3 章见过违反时的编译错误）。

### 编译和运行带包的程序（源代码放在 src 目录下）：

**PowerShell**

_# Windows PowerShell：编译 src 下所有 .java 文件，输出到 out 目录_ javac -encoding UTF-8 -d out (Get-ChildItem -Path src -Recurse -Filter \*.java).FullName _# 运行时写主类的全限定名，-cp 指定类路径（Classpath）_

java -cp out com.example.minimall.AccessDemoApp

**Shell**

_# macOS / Linux / Git Bash_ javac -encoding UTF-8 -d out $(find src -name "\*.java")

java -cp out com.example.minimall.AccessDemoApp

### -d out 让编译器按包名在 out 下创建对应的目录，例如

### out/com/example/minimall/entity/Product.class ；类路径告诉 JVM 去哪里找类。日常开发中这些步骤由 IDEA 和第 18 章的 Maven 自动完成，但理解它们，你才能在遇到 ClassNotFoundException 时知道该往哪里 查。

## 7.5.2 import：只是为了少写字 MUST KNOW

### 使用其他包中的类，要么写全限定名，要么在文件开头用 import 导入：

**Java**

import java.math.BigDecimal; _// 单类型导入：最推荐_ import java.util.\*; _// 按需导入：java.util 包中用到的类_

import com.example.minimall.entity.Product;

### 规则：

- java.lang 包（ String 、 Integer 、 Math 、 System 等）自动导入；同一个包中的类互相使用不需要导 入。
- import java.util.\*; 不会导入子包，例如不会导入 java.util.concurrent 中的类。
- 两个包中有同名的类时，不能同时用单类型导入：

ImportClash.java:2: 错误: Date的 single-type-import 已定义具有相同简名的类型 import java.sql.Date;

^ 1 个错误

### 这时只导入其中一个，另一个写全限定名，例如 java.sql.Date sqlDate = ...; 。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 深入原理 import 不会“加载”任何东西

### 初学者有时以为 `import` 像 C 语言的 `#include` ，会把别的代码复制进来，或者导入越多程序越慢。实

### 际上 `import` 只在编译期起作用：它告诉编译器“这个简单类名对应哪个全限定名”。编译出来的 `.class` 文件中，所有类都以全限定名记录， `import` 语句本身不留任何痕迹。类什么时候被加载，由 JVM 在运行时决定（7.6.3 节、第 15 章）。

### 很多团队规范禁止使用 \* 导入，理由是可读性（一眼看不出类来自哪里）和避免重名冲突，而不是性 能。

## 7.5.3 四种访问修饰符：完整对照表 MUST KNOW

### Java 用访问修饰符（Access Modifier）控制“谁能看见谁”。从宽到窄依次是 public、protected、默认 （不写任何修饰符，也叫包私有，Package-Private）、private：

| **修饰符** | **同一个类** | **同一个包** | **不同包的子类** | **不同包的其他类** |
| --- | --- | --- | --- | --- |
| `public` | 能 | 能 | 能 | 能 |
| `protected` | 能 | 能 | 能（通过继承） | 不能 |
| 默认（不写） | 能 | 能 | 不能 | 不能 |
| `private` | 能 | 不能 | 不能 | 不能 |

### 记忆方法：private 只有自己；默认是自己加同包；protected 是默认再加其他包里的子类；public 是所有 人。

### 下面用一个实验逐格验证这张表。注意这个 `Product` 只为演示访问级别，真实实体的字段应当全部 private：

`src/com/example/minimall/entity/Product.java` **Java**

```
package com.example.minimall.entity;
```

`public` `class` `Product` { ` //  `_注意：为了演示四种访问级别才这样写，真实实体的字段应当全部_`  private `

 `public` ` String name =  `"机械键盘"; `protected` `int stock = 10`;

 `String warehouseCode = "WH-HZ-01"`; ` //  `_不写修饰符 = 默认（包私有）_ `private` `int costPrice = 180`; ` //  `_成本价，商业机密_

 `public` `void` `selfCheck() {` ` //  `_同一个类：四种级别都能访问_

`         System.out.println("[Product  `自己`] " + name + " / " + stock + " / "` `                 + warehouseCode + " / " + costPrice); `

```
    }
```

 ` //  `_访问控制以“类”为单位：同一个类里，可以访问另一个_`  Product  `_对象的_`  private  `_字段_ `public` `boolean` `costLowerThan(Product other) {`

```
        return this.costPrice < other.costPrice;    }
}
```

`src/com/example/minimall/entity/ProductAssembler.java` **Java**

```
package com.example.minimall.entity;
```

` //  `_与_`  Product  `_在同一个包_

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

public class ProductAssembler { public void check(Product p) {

 System.out.println("\[同包 ProductAssembler\] " + p.name + " / " + p.stock + " / " + p.warehouseCode);

 System.out.println(p.costPrice); _// 编译错误_ }

}

**src/com/example/minimall/promo/FlashSaleProduct.java** **Java**

package com.example.minimall.promo;

import com.example.minimall.entity.Product;

_// 不同包的子类（extends 表示继承，第 8 章详解）_ public class FlashSaleProduct extends Product {

 public void check() { System.out.println("\[不同包子类 FlashSaleProduct\] " + name + " / " + stock); System.out.println(warehouseCode); _// 编译错误_ System.out.println(costPrice); _// 编译错误_ }

 public void checkOther(Product other) { System.out.println(other.stock); _// 编译错误：不能通过父类引用访问 protected_ }

}

**src/com/example/minimall/service/ProductService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.entity.Product;

_// 不同包，也不是子类_ public class ProductService {

 public void check(Product p) { System.out.println("\[其他包 ProductService\] " + p.name); System.out.println(p.stock); _// 编译错误_ System.out.println(p.warehouseCode); _// 编译错误_ System.out.println(p.costPrice); _// 编译错误_ }

}

### 用 7.5.1 的命令编译， javac 报告 7 个错误 ，每一个都对应表格中的一个“不能”。其中一条的完整输出如 下（折行显示）：

src\\com\\example\\minimall\\service\\ProductService.java:11: 错误: costPrice 在 Product 中是 private 访问控制

 System.out.println(p.costPrice); // 编译错误 ^

### 7 个错误汇总如下：

| **出错位置** | **访问的成员** | **编译器报错信息** |
| --- | --- | --- |
| ProductAssembler 第 8 行（同包） | costPrice | costPrice 在 Product 中是 private 访问控制 |
| FlashSaleProduct 第 9 行（不同包子类） | warehouseCode | warehouseCode在Product中不是公共的; 无法从外部程序包中对其进行访问 |

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

| **出错位置** | **访问的成员** | **编译器报错信息** |
| --- | --- | --- |
| FlashSaleProduct 第 10 行 | costPrice | costPrice 在 Product 中是 private 访问控制 |
| FlashSaleProduct 第 14 行 | other.stock | stock 在 Product 中是 protected 访问控制 |
| ProductService 第 9 行（不同包） | p.stock | stock 在 Product 中是 protected 访问控制 |
| ProductService 第 10 行 | p.warehouseCode | 同 FlashSaleProduct 第 9 行的信息 |
| ProductService 第 11 行 | p.costPrice | costPrice 在 Product 中是 private 访问控制 |

### 对应的英文信息分别是 costPrice has private access in Product 、 stock has protected access in

### Product 、 warehouseCode is not public in Product; cannot be accessed from outside package 。删除所 有标注“编译错误”的行，再加一个入口类：

**src/com/example/minimall/AccessDemoApp.java** **Java**

package com.example.minimall;

import com.example.minimall.entity.Product; import com.example.minimall.entity.ProductAssembler;

import com.example.minimall.promo.FlashSaleProduct; import com.example.minimall.service.ProductService;

public class AccessDemoApp { public static void main(String\[\] args) {

 Product product = new Product(); product.selfCheck();

 new ProductAssembler().check(product); new FlashSaleProduct().check();

 new ProductService().check(product); System.out.println("costLowerThan：" + product.costLowerThan(new Product()));

 } }

### 运行结果：

\[Product 自己\] 机械键盘 / 10 / WH-HZ-01 / 180 \[同包 ProductAssembler\] 机械键盘 / 10 / WH-HZ-01

\[不同包子类 FlashSaleProduct\] 机械键盘 / 10 \[其他包 ProductService\] 机械键盘

costLowerThan：false

### 两个值得注意的细节：

1. **访问控制以类为单位，而不是以对象为单位**。 costLowerThan(Product other) 能直接读取 other.costPrice ：同一个类的代码可以访问这个类任何对象的 private 成员。第 8 章重写 equals 时会 用到这一点。
2. **protected 的“通过继承”是有条件的** **ADVANCED** 。在不同包的子类 FlashSaleProduct 中，可以访问

### 自己继承来的 stock ，也可以访问另一个 FlashSaleProduct 对象的 stock ，但不能通过 Product 类型 的引用访问（ checkOther 报错）。初学阶段记住“在子类中通过 this 访问继承来的 protected 成员” 即可。

### 访问修饰符能用在哪些地方：

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

| **位置** | **可用的修饰符** | **说明** |
| --- | --- | --- |
| 顶层类 | public、默认 | 写 `private class` 会报“此处不允许使用修饰符private” |
| 字段、方法、构造器 | 四种都可以 | private 构造器用于工具类（7.10.4） |
| 局部变量、方法参数 | 都不能用 | 它们只存在于方法内部，谈不上“谁能访问” |

**常见错误** **以为 protected 比默认访问级别“更私密”**

错误理解：protected 听起来像“受保护的、半私有的”，于是把只想给同包类使用的方法标成 protected。

后果：protected 的范围实际上比默认更大，它包含同包的所有类，还额外开放给其他包中的子类。

正确做法：只给同包协作者使用，就不写修饰符；只有明确设计成“让子类扩展”的方法（第 8 章的模

板方法）才使用 protected。

### 7.5.4 选择访问级别的原则 MUST KNOW

**最佳实践** **从最小可见性开始**

1. **字段一律 private**。唯一常见的例外是 `public static final` 的不可变常量（7.7 节）。
2. **方法从 private 开始，需要时再放宽**。放宽可见性很容易，收窄却会破坏已有的调用方。
3. **public 是一种承诺**。public 方法会被其他模块、其他团队调用，签名一旦发布就很难修改。只有真 正属于对外 API 的方法才设为 public。
4. **用包私有表达“模块内部协作”**。迷你项目中 `CartItem` 的构造器和 `changeQuantity` 是包私有的， 只有同包的 `Cart` 能调用，外部代码无法绕过 `Cart` 的校验直接创建或修改购物车条目。
5. **protected 只留给设计好的扩展点**。

这条原则在安全领域叫最小权限原则（Principle of Least Privilege）：只授予完成任务所必需的权限。

### 7.5.5 后端项目的包结构（预告） MUST KNOW

真实的 Spring Boot 项目会按职责把类分到不同的包中。MiniMall 采用初学者友好的“按层分包”，请求自

上而下流经各层：

**controller** 接收 HTTP 请求、校验参数、返回响应（第 31 章）

**service** 业务规则：下单、扣库存、计算金额（第 32 章）

**mapper** 执行 SQL，把结果映射成 entity 对象（第 33 章）

**MySQL** 持久化 users、products、orders 等表（第 19 章起）

对应的目录结构如下， `entity` 、 `dto` 、 `common` 等包中的类被各层共同使用：

`src/main/java/com/example/minimall/` ` |-- MiniMallApplication.java    `启动类（第`  30  `章）

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

\|-- controller/ ProductController、OrderController \|-- service/ ProductService、OrderService

\|-- mapper/ ProductMapper、OrderMapper（第 33 章） \|-- entity/ User、Product、Order、OrderItem

\|-- dto/ CreateProductRequest、ProductResponse（第 8 章 record） \|-- exception/ BusinessException、GlobalExceptionHandler（第 35 章）

\|-- config/ 配置类 \|-- common/ MoneyUtils 等工具类

### 每一层只依赖它下面的层：Controller 调用 Service，Service 调用 Mapper，反过来不行。为什么要这样分 层、什么时候改用按功能分包，第 32 章专门讨论。

### 开发者思维 访问修饰符和分层有什么关系？

### Java 的访问控制只认“包”，不认“层”。按层分包时，Service 和 Mapper 在不同的包里，彼此调用

### 的方法只能是 public 的，这意味着访问修饰符无法阻止 Controller 越过 Service 直接调用 Mapper， 只能靠团队规范和代码评审。

### 按功能分包（ product 包里放 ProductController 、 ProductService 、 ProductMapper ）时，就可以把 只在模块内部使用的类设为包私有，让编译器帮你守住边界。这是第 32 章比较两种分包方式时的一个 重要论据。

### 7.6 static：属于类，而不属于对象 MUST KNOW

### static 修饰的成员属于类本身，而不属于某个对象：静态变量在内存中只有一份，被所有对象共享；静态方

### 法不需要创建对象就能调用。没有 static 的成员叫实例成员（Instance Member），每个对象各有一份。

## 7.6.1 静态变量：所有对象共享的一份 MUST KNOW

### 通俗理解 教室里的白板

### 每个学生有自己的笔记本，写在自己本子上的内容别人看不到，这是实例变量；教室前面只有一块白

### 板，任何人写上去，所有人都能看到，也都能擦掉重写，这是静态变量。

**StaticCounterDemo.java** **Java**

public class StaticCounterDemo { public static void main(String\[\] args) {

 User alice = new User("alice"); User bob = new User("bob");

 User carol = new User("carol");

 System.out.println(alice.id + " " + alice.username); System.out.println(bob.id + " " + bob.username);

 System.out.println(carol.id + " " + carol.username); System.out.println("已创建用户数：" + User.createdCount);

 System.out.println("通过对象访问静态变量（不推荐）：" + alice.createdCount); }

}

class User { static long nextId = 1001; _// 静态变量：属于类，所有 User 共享这一份_

 static int createdCount = 0;

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 long id; _// 实例变量：每个 User 对象各有一份_ String username;

 User(String username) { this.id = nextId++; _// 先把当前值作为 id，再让共享计数器加 1_ this.username = username;

 createdCount++; }

}

### 运行结果：

1001 alice 1002 bob

1003 carol 已创建用户数：3

通过对象访问静态变量（不推荐）：3

### 三个对象创建完之后，内存中是这样的：

 User 类的静态变量（整个程序只有一份） +---------------------------+

 \| nextId 1004 \| \| createdCount 3 \|

 +---------------------------+

 堆中的 User 对象（每个对象一份实例变量） \[User\] id=1001, username=alice

 \[User\] id=1002, username=bob \[User\] id=1003, username=carol

- 每次构造器执行 nextId++ ，修改的都是同一个 nextId ，所以三个对象依次拿到 1001、1002、1003。
- 访问静态变量应写成“类名.变量名”，如 User.createdCount 。通过对象引用访问

### （ alice.createdCount ）也能编译，但会让读者误以为它属于 alice。用 javac -Xlint:static 编译会得 到警告：

StaticCounterDemo.java:11: 警告: \[static\] static 变量应由类型名称User而不是表达式限定 System.out.println("通过对象访问静态变量（不推荐）：" + alice.createdCount); ^

1 个警告

- 静态变量在类初始化时初始化（7.6.3），生命周期与类相同，通常一直持续到程序结束。

### 警告 内存中的自增 ID 不能用于生产环境

这里的 nextId++ 只用于演示“共享”。真实系统中它至少有三个问题：多个线程同时执行 nextId++ 会拿到重复的 ID（第 16 章）；程序一重启，计数就从头开始；部署多台服务器时，每台机器各有一份 nextId 。MiniMall 的 ID 由数据库的 AUTO\_INCREMENT 生成（第 20 章），分布式场景下的 ID 生成方 案见第 60 章。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

**深入原理** **静态变量存放在哪里？** **ADVANCED** 概念上，静态变量属于“类”而不属于任何对象。在 HotSpot JVM（JDK 8 及以后）的实现中，类的元 数据（方法字节码、字段描述等）放在元空间（Metaspace），而静态变量的值存放在这个类对应的 `java.lang.Class` 对象中，位于堆上。第 15 章会画出完整的 JVM 内存区域图。写代码时只需记住一 点：静态变量在一个类加载器范围内只有一份，通常可以理解为“全局一份”。

### 7.6.2 静态方法：不需要对象就能调用 MUST KNOW

静态方法（Static Method）通过“类名.方法名(...)”调用，不需要先 `new` 对象。你其实早就用过很多： `Math.max(3, 7)` 、 `Integer.parseInt("42")` 、 `BigDecimal.valueOf(2)` 、 `Objects.requireNonNull(x)` 。它们 的共同点是：只依赖参数完成计算，不依赖某个对象的状态。适合写成静态方法的场景有：

- **工具方法**：输入决定输出，没有状态，例如 7.10.4 的 `MoneyUtils.multiply` 。
- **静态工厂方法**（Static Factory Method）：用有名字的静态方法代替构造器创建对象，例如 `BigDecimal.valueOf` 、 `List.of` ，以及练习 7-12 中的 `OrderItem.snapshotOf(product, quantity)` 。名 字能说明创建的意图，这是它相对于构造器的优势。
- **main 方法**：JVM 启动程序时还没有任何对象，只能调用静态方法。 静态方法有一条铁律：**不能直接访问实例变量和实例方法，也不能使用** `this` 。原因在 7.3.4 已经提到：实例 成员必须属于某个具体对象，而调用静态方法时根本没有“当前对象”。

`StaticContextError.java` **Java** `class` `Product` {

```
    String name;    int stock;
    boolean hasStock() {        return stock > 0;
    }
    static String describe() {
        return name + " " + hasStock() + " " + this.stock;    }
}
```

编译结果（英文信息为 `non-static variable name cannot be referenced from a static context` ）：

` StaticContextError.java:10:  `错误: 无法从静态上下文中引用非静态 变量`  name ` `         return name + " " + hasStock() + " " + this.stock; `

 ^ ` StaticContextError.java:10:  `错误: 无法从静态上下文中引用非静态 方法`  hasStock() `

```
        return name + " " + hasStock() + " " + this.stock;                            ^
```

` StaticContextError.java:10:  `错误: 无法从静态上下文中引用非静态 变量`  this ` `         return name + " " + hasStock() + " " + this.stock; `

 ^ ` 3  `个错误

反过来，实例方法可以随意访问静态成员：静态成员只有一份，不需要知道“是哪个对象的”。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 版本说明 main 方法一定要是 static 吗？

### 在 JDK 21 中，标准的入口仍然是 public static void main(String\[\] args) 。JDK 21 以预览特性

### （JEP 445）引入了“实例 main 方法”，需要加 --enable-preview 才能使用；JDK 25 通过 JEP 512 正式发布了这一特性，允许直接写 void main() ，由 JVM 创建对象后再调用，主要目的是降低初学门 槛。本书以 JDK 21 为基线，继续使用标准写法。

### 调试训练 在 main 中调用自己写的方法，报“无法从静态上下文中引用非静态方法”

### 现象（Symptom）：把折扣计算抽成一个方法后， main 方法中的调用编译失败。

### 错误信息（Error Message）：

CartCalculator.java:7: 错误: 无法从静态上下文中引用非静态 方法 applyDiscount(BigDecimal) BigDecimal total = applyDiscount(new BigDecimal("100.00"));

 ^ 1 个错误

### 有 bug 的代码（Broken Code）：

**CartCalculator.java** **Java**

import java.math.BigDecimal;

public class CartCalculator { BigDecimal discountRate = new BigDecimal("0.90"); _// 实例变量：九折_

 public static void main(String\[\] args) { BigDecimal total = applyDiscount(new BigDecimal("100.00"));

 System.out.println("折后金额：" + total); }

 BigDecimal applyDiscount(BigDecimal amount) { _// 实例方法_ return amount.multiply(discountRate);

 } }

### 可能原因（Possible Causes）：1. 方法忘了加 static ；2. 方法本来就应该是实例方法，但调用时没

### 有对象；3. 方法用到了实例变量。

### 排查过程（Investigation）：1. 看错误指向的位置： main 是静态方法， applyDiscount 是实例方法。

2. 再看 applyDiscount 依赖什么：它读取了实例变量 discountRate 。这说明它在概念上属于某个“计

### 算器对象”，不同的计算器可以有不同的折扣率。

### 根本原因（Root Cause）：静态上下文中没有 this ，编译器无法确定该使用哪个对象的 discountRate 。

### 修复（Fix）：两种改法，选哪种取决于设计意图：

**Java**

_// 改法一：方法依赖对象状态 -\> 先创建对象，再调用_ CartCalculator calculator = new CartCalculator();

System.out.println("改法一：" + calculator.applyDiscount(new BigDecimal("100.00")));

_// 改法二：纯计算 -\> 折扣率作为参数，方法是 static_ static BigDecimal discount(BigDecimal amount, BigDecimal rate) {

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 return amount.multiply(rate); }

### 两种改法都输出 90.0000 （两位小数乘两位小数，结果有四位小数，第 6 章讲过 setScale 的用法）。

### 预防（Prevention）：不要一看到这个错误就机械地给所有东西加 static 。先问自己：这个方法依赖

### 对象的状态吗？依赖，就创建对象再调用；不依赖，才考虑改成静态方法。如果为了通过编译把 discountRate 也改成 static ，就制造了 7.6.6 要讲的“可变静态状态”问题。

| **7.6.3 静态代码块与类的初始化时机**  | **MUST KNOW** |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| 有些静态变量的初始化不是一行表达式能写完的，例如要读取配置、构建一张查找表，这时可以用静态代码块 |  |  |  |  |  |
| （Static Initializer Block） static { ... } | 。与之对应，不带  | static |  的  | { ... } |  叫实例代码块（Instance |

### Initializer Block），每次创建对象时执行。

### 它们的执行顺序是面试高频题，也是排查启动问题的基础。不要死记，直接运行一遍：

**InitOrderDemo.java** **Java**

public class InitOrderDemo { public static void main(String\[\] args) {

 System.out.println("main 开始"); new Product("机械键盘");

 System.out.println("----- 第二个对象 -----"); new Product();

 System.out.println("main 结束，createdCount = " + Product.createdCount); }

}

class Product { static int createdCount = initCount(); _// 静态变量_

 static { _// 静态代码块_ System.out.println("\[静态代码块\] 执行，createdCount = " + createdCount); }

 String name = initName(); _// 实例变量_

 { _// 实例代码块_ System.out.println("\[实例代码块\] 执行，name = " + name); }

 Product() { this("未命名商品");

 System.out.println("\[构造器 Product()\] 执行"); }

 Product(String name) { System.out.println("\[构造器 Product(String)\] 执行，参数 name = " + name); this.name = name;

 createdCount++; }

| private static | int initCount() { |
| --- | --- |
|  System.out.println( | "\[静态变量\] createdCount 初始化"); |
| return 0; |  |
|  } |  |
| private String | initName() { |

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

`         System.out.println("[ `实例变量` ] name  `初始化"`);` `return` "默认名称";

```
    }}
```

运行结果：

` main  `开始 \[静态变量` ] createdCount  `初始化

\[静态代码块\] 执行，`createdCount = 0` \[实例变量` ] name  `初始化

\[实例代码块\] 执行，` name =  `默认名称 \[构造器`  Product(String)]  `执行，参数`  name =  `机械键盘

` -----  `第二个对象`  ----- ` \[实例变量` ] name  `初始化

\[实例代码块\] 执行，` name =  `默认名称 \[构造器`  Product(String)]  `执行，参数`  name =  `未命名商品

\[构造器`  Product()]  `执行 ` main  `结束，`createdCount = 2`

从输出可以得出四条结论：

1. **静态部分只执行一次**，并且发生在第一次使用 `Product` 时（“main 开始”之后），而不是程序启动时。
2. **静态变量的初始化和静态代码块按书写顺序执行**：先 \[静态变量\] ，后 \[静态代码块\] 。
3. **每次** `new` **都会执行实例部分**：实例变量初始化和实例代码块按书写顺序执行，然后才执行构造器体。
4. **使用** `this(...)` **时，实例初始化只执行一次**：第二个对象从 `Product()` 进入，先委托给 `Product(String)` ；实例初始化发生在 `Product(String)` 的构造器体之前， `Product()` 自己的语句最后执 行。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 第一次主动使用类 new、调用静态方法 读写非常量静态变量

### 加载、链接 静态变量先置为默认值

### 类初始化，只执行一次 按书写顺序执行

### 静态变量赋值与静态代码块

### 每次 new：分配内存 实例变量置为默认值

### 按书写顺序执行 实例变量赋值与实例代码块

### 再次 new

### 执行构造器体

### 返回对象引用

### 那么“第一次主动使用”具体指什么？下面的程序逐一试探：

| **ClassInitTimingDemo.java** |  |  | **Java** |
| --- | --- | --- | --- |
| public class ClassInitTimingDemo { |  |  |  |
| public static void main(String\[\] args)  | throws |  Exception { |  |

 System.out.println("1) 声明变量、创建数组"); AppConfig config = null;

 AppConfig\[\] configs = new AppConfig\[3\];

 System.out.println("2) 读取编译期常量：" + AppConfig.MAX\_PAGE\_SIZE + "，" + AppConfig.DEFAULT\_SORT);

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 System.out.println("3) 获取 Class 对象：" + AppConfig.class.getSimpleName());

 System.out.println("4) 读取 static final Integer（不是编译期常量）"); System.out.println(" MAX\_UPLOAD\_MB = " + AppConfig.MAX\_UPLOAD\_MB);

 System.out.println("5) 调用静态方法"); AppConfig.printInfo();

 System.out.println("6) 第一次 new OrderConfig()"); new OrderConfig();

 System.out.println("7) 第二次 new OrderConfig()"); new OrderConfig();

 System.out.println("8) Class.forName(\\"CacheConfig\\")"); Class.forName("CacheConfig");

 } }

class AppConfig { static final int MAX\_PAGE\_SIZE = 100; _// 编译期常量：基本类型 + 常量表达式_ static final String DEFAULT\_SORT = "createdAt"; _// 编译期常量：String + 字面量_ static final Integer MAX\_UPLOAD\_MB = 10; _// 不是编译期常量：类型是 Integer_

 static { System.out.println(" \>\>\> AppConfig 静态代码块执行（类初始化）"); }

 static void printInfo() { System.out.println(" AppConfig.printInfo() 被调用"); }

}

class OrderConfig { static {

 System.out.println(" \>\>\> OrderConfig 静态代码块执行（类初始化）"); }

}

class CacheConfig { static {

 System.out.println(" \>\>\> CacheConfig 静态代码块执行（类初始化）"); }

}

### 运行结果：

1. 声明变量、创建数组
2. 读取编译期常量：100，createdAt
3. 获取 Class 对象：AppConfig
4. 读取 static final Integer（不是编译期常量） \>\>\> AppConfig 静态代码块执行（类初始化）

 MAX\_UPLOAD\_MB = 10

5. 调用静态方法 AppConfig.printInfo() 被调用
6. 第一次 new OrderConfig() \>\>\> OrderConfig 静态代码块执行（类初始化）
7. 第二次 new OrderConfig()
8. Class.forName("CacheConfig") \>\>\> CacheConfig 静态代码块执行（类初始化）

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 整理成表：

| **操作** | **是否触发类初始化** | **对应步骤** |
| --- | --- | ---: |
| 声明变量、创建该类型的数组 | 不会 | 1 |
| 读取编译期常量 | 不会 | 2 |
| 获取 类名.class | 不会 | 3 |
| 读取非编译期常量的静态变量 | 会 | 4 |
| 调用静态方法 | 会（已初始化则不重复） | 5 |
| new 对象 | 会，只有第一次触发 | 6、7 |
| Class.forName("类名") | 会 | 8 |

### 为什么读取 MAX\_PAGE\_SIZE 不会触发初始化？编译期常量（Compile-time Constant）指用常量表达式初始

### 化的 static final 基本类型或 String 变量，编译器会直接把值写进使用它的代码中（7.7.3 会用 javap 证 明），运行时根本不需要访问 AppConfig 类。 Integer 不是基本类型，所以 static final Integer 不算编 译期常量。

### 深入原理 编译器把初始化代码变成了什么？ ADVANCED

javac 会把所有静态变量的赋值和静态代码块，按书写顺序合并成一个特殊方法 \<clinit\> （class initializer），由 JVM 在类初始化时调用一次；同时把实例变量的赋值和实例代码块复制到每个“不以 this(...) 开头”的构造器中，位置在调用父类构造器之后、构造器自己的语句之前。构造器在字节码 中叫 \<init\> 。练习 7-19 会用 javap 查看它们。

### JVM 保证 \<clinit\> 只执行一次，并且是线程安全的：多个线程同时首次使用一个类时，只有一个线程

### 执行初始化，其他线程等待它完成。第 56 章的“静态内部类单例”正是利用了这一点。类加载、链 接、初始化的完整过程见第 15 章。

### 调试训练 第一次调用报 ExceptionInInitializerError，之后一直报 NoClassDefFoundError

### 现象（Symptom）：服务启动正常，第一次支付请求失败；之后每一次支付请求都失败，日志里的异 常却换了一种，而且 Could not initialize class 看起来像是“类找不到”。

### 错误信息（Error Message）：

===== 第 1 次请求失败 ===== java.lang.ExceptionInInitializerError

at PaymentApp.handleRequest(PaymentApp.java:14) at PaymentApp.main(PaymentApp.java:5)

Caused by: java.lang.IllegalStateException: 缺少环境变量 MINIMALL\_PAY\_MERCHANT\_ID at PaymentClient.loadMerchantId(PaymentApp.java:29)

at PaymentClient.\<clinit\>(PaymentApp.java:20) ... 2 more

===== 第 2 次请求失败 ===== java.lang.NoClassDefFoundError: Could not initialize class PaymentClient

at PaymentApp.handleRequest(PaymentApp.java:14) at PaymentApp.main(PaymentApp.java:5)

Caused by: java.lang.ExceptionInInitializerError: Exception java.lang.IllegalStateException: 缺少环境变量 MINIMALL\_PAY\_MERCHANT\_ID \[in thread "main"\]

at PaymentClient.loadMerchantId(PaymentApp.java:29)

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

at PaymentClient.\<clinit\>(PaymentApp.java:20) ... 2 more

### 有 bug 的代码（Broken Code）：

| **PaymentApp.java** |  |  | **Java** |
| --- | --- | --- | --- |
| public class PaymentApp |  |  { |  |
| public static | void |  | main(String\[\] args) { |

 for (int i = 1; i \<= 2; i++) { _// 模拟两次支付请求_ try {

 handleRequest(); } catch (Throwable e) { _// 模拟 Web 框架兜底记录错误日志_ System.err.println("===== 第 " + i + " 次请求失败 =====");

 e.printStackTrace(); }

 } }

 static void handleRequest() { PaymentClient client = new PaymentClient();

 client.pay("20261101103000001482913"); }

}

class PaymentClient { private static final String MERCHANT\_ID = loadMerchantId();

 void pay(String orderNo) { System.out.println("使用商户号 " + MERCHANT\_ID + " 支付订单 " + orderNo); }

 private static String loadMerchantId() { String value = System.getenv("MINIMALL\_PAY\_MERCHANT\_ID");

 if (value == null) { throw new IllegalStateException("缺少环境变量 MINIMALL\_PAY\_MERCHANT\_ID"); }

 return value; }

}

### 可能原因（Possible Causes）：1. 类文件真的缺失（打包或部署问题）；2. 类的静态初始化曾经失

### 败；3. 静态初始化依赖的配置或资源不存在。

**排查过程（Investigation）**：1. 读清第二个异常： Could not initialize class PaymentClient 的意 思是“这个类之前初始化失败过”，而不是“找不到这个类”。类文件真的缺失时， NoClassDefFoundError 后面跟的是类名本身，不会出现 Could not initialize 。2. 往日志前面翻，找 到第一次出现的 ExceptionInInitializerError ，看它的 Caused by ：缺少环境变量。在 JDK 21 中， 第二个异常的 Caused by 也附带了最初的原因，可以直接顺藤摸瓜。3. 堆栈中的 PaymentClient. \<clinit\> 说明异常发生在静态初始化阶段（ \<clinit\> 见上面的深入原理）。 **根本原因（Root Cause）**：静态常量 MERCHANT\_ID 的初始化依赖环境变量，环境变量缺失时 loadMerchantId 抛出异常，类初始化失败。JVM 会把这个类标记为“初始化失败”，之后任何使用它 的地方都直接抛出 NoClassDefFoundError ，不会重试。

### 修复（Fix）：类初始化失败在运行时无法恢复，只能补上配置后重启程序：

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

**PowerShell**

$env:MINIMALL\_PAY\_MERCHANT\_ID = "M10001" java -cp out PaymentApp

### 运行结果：

使用商户号 M10001 支付订单 20261101103000001482913 使用商户号 M10001 支付订单 20261101103000001482913

### 预防（Prevention）：不要在静态初始化中做可能失败的事情，例如读取配置、访问网络、连接数据 库。在 Spring Boot 中，配置应通过 @ConfigurationProperties 等方式注入（第 30 章），缺少必填配 置时让应用在启动阶段就失败，并给出清晰的错误信息。

## 7.6.4 静态导入 SHOULD KNOW

**StaticImportDemo.java** **Java**

import static java.math.RoundingMode.HALF\_UP; import static java.util.Objects.requireNonNull;

import java.math.BigDecimal;

public class StaticImportDemo { public static void main(String\[\] args) {

 BigDecimal price = requireNonNull(new BigDecimal("99.995"), "price 不能为空"); System.out.println(price.setScale(2, HALF\_UP)); _// 不用写 RoundingMode.HALF\_UP_ System.out.println(Math.max(3, 7)); _// 普通写法：类名.静态方法_ }

}

### 运行结果：

100.00 7

### import static 导入的是类的静态成员，之后可以省略类名。它适合少数“读起来像语言一部分”的场景，

### 例如测试中的断言方法（第 48 章的 assertEquals ）和 HALF\_UP 这样的常量。不要滥用：写了 import static java.lang.Math.\*; 之后到处写 max(a, b) ，读者很难判断 max 是哪里来的。

## 7.6.5 静态成员 vs 实例成员 MUST KNOW

| **对比项** | **静态成员** | **实例成员** |
| --- | --- | --- |
| 属于谁 | 类 | 某个对象 |
| 内存中有几份 | 只有一份 | 每个对象一份 |
| 何时初始化 | 类初始化时（首次主动使用） | 每次 new 时 |
| 怎样访问 | 类名.成员 | 对象引用.成员 |
| 能否使用 this | 不能 | 能 |
| 能否访问另一种成员 | 不能直接访问实例成员 | 可以访问静态成员 |
| 典型用途 | 常量、工具方法、工厂方法 | 对象的状态与行为 |

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

## 7.6.6 为什么 Spring Bean 中要避免可变静态状态 MUST KNOW

### 后端开发中 static 最危险的用法，是用可变的静态变量保存“属于某一次请求”的数据。理解它的危险需要 两个事实（第 16、28 章会详细展开）：

1. **Web 服务器用多个线程同时处理请求**。Spring Boot 内置的 Tomcat 维护着一个线程池，100 个用户同 时下单，就可能有 100 个线程同时执行你的代码。
2. **Spring 管理的 Bean 默认是单例（Singleton）**。整个应用只有一个 OrderService 对象，所有请求共用 它。

### 也就是说，很多线程在同时调用同一个对象的同一个方法。局部变量位于每个线程自己的栈中，互不干扰；静 态变量只有一份，被所有线程共享。下面用两个线程模拟两个用户几乎同时下单。这里用到的 Thread 和 () -\> 写法分别在第 16 章、第 12 章讲解，现在只需知道这两段代码在同时运行：

**StaticStateLeakDemo.java** **Java**

public class StaticStateLeakDemo { public static void main(String\[\] args) throws InterruptedException {

 OrderService service = new OrderService(); _// 相当于 Spring 容器里的单例 Bean_

 _// 模拟 Tomcat 用两个线程同时处理两个用户的请求（线程见第 16 章）_ Thread request1 = new Thread(() -\> service.placeOrder("alice", 300), "请求-1"); Thread request2 = new Thread(() -\> service.placeOrder("bob", 0), "请求-2");

 request1.start(); Thread.sleep(100); _// 让 bob 的请求稍晚一点到达_

 request2.start();

 request1.join(); _// 等两个请求都处理完_ request2.join();

 } }

class OrderService {

| _// 错误示范：用可变的静态变量保存“_ | _当前登录用户”_ |
| --- | --- |
| private static String currentUser; |  |
| void placeOrder(String loginUser, long |  workMillis) { |

 currentUser = loginUser; _// 1. 记录本次请求的用户_ pause(workMillis); _// 2. 模拟查库存、算价格等耗时操作_

 System.out.println(Thread.currentThread().getName() + "：登录用户 " + loginUser + "，订单归属 " + currentUser);

 }

 private static void pause(long millis) { try {

 Thread.sleep(millis); } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 } }

### 运行结果：

请求-2：登录用户 bob，订单归属 bob 请求-1：登录用户 alice，订单归属 bob

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 时间线如下：

请求-1（alice） OrderService 单例 静态变量 currentUser 请求-2（bob）

placeOrder(alice)

currentUser = alice

alice 的请求还在处理（300 毫秒）

placeOrder(bob)

currentUser = bob，覆盖了 alice

订单归属 bob

订单归属 currentUser，读到的是 bob

### alice 的订单被记到了 bob 名下。在真实系统中，这意味着用户 A 能看到用户 B 的订单、地址和手机号，这

### 是严重的数据泄露事故。更麻烦的是，它只在并发时偶发，开发时一个人测试永远复现不了。修复思路是不保 存任何“属于某次请求”的状态，用户信息通过参数传递（ `main` 方法与上例相同）：

`StaticStateFixedDemo.java`**（节选）** **Java**

`class` `OrderService` { ` //  `_正确做法：不保存任何“属于某次请求”的状态，用户信息通过参数传入_

 `void` `placeOrder(String loginUser, long workMillis) {` ` String orderOwner = loginUser;     `` //  `_局部变量：每个线程的栈里各有一份_

`         pause(workMillis); ` `         System.out.println(Thread.currentThread().getName() +  `"：登录用户 "`  + loginUser ` + "，订单归属 "`  + orderOwner); `

 } ` // pause  `_方法同上_

```
}
```

### 运行结果：

请求`-2`：登录用户`  bob `，订单归属`  bob ` 请求`-1`：登录用户`  alice `，订单归属`  alice `

### 除了线程安全，可变静态状态在 Spring 项目中还有几个问题：

### Spring 不会向静态字段注入依赖。下面的代码看起来没有问题，但用 Spring 6.2 容器实际运行后，容器 只在日志中留下一条 INFO 级别的提示，字段始终为 `null` ，第一次调用就抛出 NPE。正确做法是构造器 注入，并把依赖声明为 `private final` 的实例字段（7.7.5、第 28 章）。

**Java**

```
@Service
class ProductService {
```

 `@Autowired` ` static ProductMapper mapper;    `` //  `_错误示范：想把依赖注入到静态字段_

```
    String findName(Long id) {
        return mapper.selectNameById(id);
```

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 } }

运行结果（节选；这里直接使用 Spring 容器运行，日志格式与 Spring Boot 不同，内容一致）：

INFO: Autowired annotation is not supported on static fields: static com.example.minimall.ProductMapper com.example.minimall.ProductService.mapper Exception in thread "main" java.lang.NullPointerException: Cannot invoke

 "com.example.minimall.ProductMapper.selectNameById(java.lang.Long)" because "com.example.minimall.ProductService.mapper" is null

- **难以测试**：静态状态会在多个测试之间“残留”，测试结果依赖执行顺序，也无法像实例依赖那样替换成 测试替身（第 49 章）。
- **多实例部署时不一致**：静态变量只存在于一个 JVM 中。应用部署了 3 台服务器，就有 3 份互不相通的 “全局计数器”或“全局缓存”。需要跨实例共享的状态，应放到数据库或 Redis 中（第 44 章）。
- **内存泄漏**：只往静态集合里加、从不删除，里面的对象永远不会被回收（7.9 节、第 15 章）。

**警告** **后端代码中 static 的安全边界**

可以放心使用的 static：

- static final 的不可变常量，如 MAX\_QUANTITY\_PER\_ITEM ，以及日志对象 private static final Logger log = LoggerFactory.getLogger(OrderService.class); （第 36 章）；
- 无状态的静态工具方法，如 MoneyUtils.multiply 。

应当避免的 static：保存当前用户、当前请求、业务数据或可变缓存的静态变量。确实需要“每个请求 一份”的上下文时，用参数传递，或使用第 16 章的 ThreadLocal （Spring Security 的 SecurityContextHolder 默认就基于它，见第 40 章）。

### 7.7 final：不可改变的承诺 MUST KNOW

final 的含义是“最终的、不能再改的”。它可以修饰变量、方法和类，三种用法的含义不同：final 变量只 能赋值一次，final 方法不能被子类重写，final 类不能被继承。

### 7.7.1 final 变量：只能赋值一次 MUST KNOW

final 可以修饰字段、局部变量和方法参数。下面的代码有 4 处错误：

**FinalErrors.java** **Java**

import java.time.LocalDateTime;

class Order { private final String orderNo;

 private final LocalDateTime createdAt;

 Order(String orderNo) { this.orderNo = orderNo;

 this.createdAt = LocalDateTime.now(); }

 Order() {

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 ` //  `_忘了给两个_`  final  `_字段赋值_ }

```
    void changeOrderNo(String newOrderNo) {        this.orderNo = newOrderNo;
    }
    int limit(final int quantity) {        final int max = 99;
        max = 100;
        quantity = Math.min(quantity, max);
        return quantity;    }
}
```

第一次编译只报告两个错误：

` FinalErrors.java:17:  `错误: 无法为`  final  `变量`  orderNo  `分配值 `         this.orderNo = newOrderNo; `

 ^ ` FinalErrors.java:22:  `错误: 无法为`  final  `变量`  max  `分配值 `         max = 100; `

 ^ ` 2  `个错误

把第 17、22 行注释掉再编译，另外两个错误才出现：

` FinalErrors.java:14:  `错误: 可能尚未初始化变量`orderNo` }

 ^ ` FinalErrors.java:23:  `错误: 不能分配最终参数`quantity` `         quantity = Math.min(quantity, max); `

 ^ ` 2  `个错误

规则总结：

- **final 字段必须在对象构造完成前被赋值，且恰好一次**：要么在声明时赋值，要么在实例代码块中赋值，

要么在每一个构造器中赋值。 `Order()` 结束时 `orderNo` 还没有值，所以错误指向构造器的右花括号。补 上 `orderNo` 后再编译，编译器会接着报告 `createdAt` 。

- **final 局部变量、final 参数一旦有值，就不能再赋值**。
- **常量通常是** `static final` ：全类只需一份（static），且不能修改（final）。常量名全大写、单词之间用 下划线分隔（UPPER\_SNAKE\_CASE），如 `MAX_QUANTITY_PER_ITEM` 。

**重要说明** **编译错误为什么是分批出现的**

`javac` 的检查分为多个阶段。“可能尚未初始化”这类明确赋值（Definite Assignment）检查在较后 的阶段进行，前面的阶段有错误时，后面的错误可能不会报告。所以修完一批错误又冒出新的一批是正 常现象，逐个修就好。

| Java 后端开发完整自学教材 · 第一卷（中） |  | 第 7 章 面向对象（一） |
| --- | --- | --- |
| **7.7.2 final 引用 ≠ 不可变对象**  | **MUST KNOW** |  |
| **FinalReferenceDemo.java** |  | **Java** |

| import |  java.math.BigDecimal; |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| import |  java.util.ArrayList; |  |  |  |  |
| import |  java.util.List; |  |  |  |  |
| public | class FinalReferenceDemo { |  |  |  |  |
| public | static void main(String\[\] args) { |  |  |  |  |
|  | final Product product = new Product("机械键盘 | ",  |  | new | BigDecimal("299.00")); |
|  |  product.price = new BigDecimal("279.00");  | _//_  |  |  | _可以：改的是对象里的内容_ |

 _// product = new Product("显示器", BigDecimal.TEN); // 编译错误：引用不能改指向_ System.out.println(product.name + " 现价 " + product.price);

 final List\<String\> tags = new ArrayList\<\>(); tags.add("热销"); _// 可以：往列表里加元素_ tags.add("包邮");

 _// tags = new ArrayList\<\>(); // 编译错误_ System.out.println("tags = " + tags);

 List\<String\> frozen = List.of("热销", "包邮"); _// 内容不可修改的列表（第 9 章）_ try {

 frozen.add("新品"); } catch (UnsupportedOperationException e) {

 System.out.println("List.of 的结果不能修改：" + e); }

 } }

class Product { final String name; _// final 字段：构造完成后不能再改_ BigDecimal price; _// 普通字段：可以改_

 Product(String name, BigDecimal price) { this.name = name;

 this.price = price; }

}

### 运行结果：

机械键盘 现价 279.00 tags = \[热销, 包邮\]

List.of 的结果不能修改：java.lang.UnsupportedOperationException

 product (final) ======\> \[Product\] name(final)=机械键盘, price=299.00 -\> 279.00 ^^^^^^

 锁住的是这根“箭头”：product 不能再指向别的对象 对象本身没有被锁：没有 final 的字段照样可以修改

### final 锁住的是变量（引用）本身，而不是引用指向的对象。 product 不能改为指向别的商品，但商品的 price 照样能改； tags 不能指向新的列表，但可以往列表里加元素。想要“内容也不能改”，对象本身必须 是不可变的（7.4.5），或者使用不可修改的集合（ List.of 、 List.copyOf ）。

### 常见错误 用 public static final 暴露一个可变集合

### 错误写法：

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

**Java**

public static final List\<String\> HOT\_KEYWORDS = new ArrayList\<\>();

### 后果： final 只保证 HOT\_KEYWORDS 永远指向这个列表，任何代码都能调用 HOT\_KEYWORDS.add(...) 或 clear() 。它既是全局共享的（static），又是可变的，正是 7.6.6 警告的可变静态状态。 正确写法：

**Java**

public static final List\<String\> HOT\_KEYWORDS = List.of("键盘", "鼠标");

### 只有引用不可变对象（ String 、 Integer 、 BigDecimal 、 List.of 的结果等）的 static final 字段，

### 才是真正意义上的常量。

## 7.7.3 编译期常量会被“内联” ADVANCED

### 深入原理 改了常量的值，程序却还在用旧值

### 编译器会把编译期常量的值直接写进使用它的地方，这叫常量内联（Constant Inlining）。用两个文件 做一个实验：

**Limits.java** **Java**

public class Limits { public static final int MAX\_QUANTITY = 99;

}

**CheckoutApp.java** **Java**

public class CheckoutApp { public static void main(String\[\] args) {

 System.out.println("单品最多购买 " + Limits.MAX\_QUANTITY + " 件"); }

}

**Shell**

$ javac -d out Limits.java CheckoutApp.java $ java -cp out CheckoutApp

单品最多购买 99 件 _# 把 Limits.java 中的 99 改成 200，只重新编译 Limits.java_

$ javac -d out Limits.java $ java -cp out CheckoutApp

单品最多购买 99 件 $ javac -d out Limits.java CheckoutApp.java

$ java -cp out CheckoutApp 单品最多购买 200 件

### 只重新编译 Limits.java 时，输出仍是 99。用 javap -c 反编译 CheckoutApp 就能看到原因（节选， 压缩了列之间的空格）：

 public static void main(java.lang.String\[\]); Code:

 0: getstatic #7 // Field java/lang/System.out:Ljava/io/PrintStream; 3: ldc #15 // String 单品最多购买 99 件

 5: invokevirtual #17 // Method java/io/PrintStream.println:(Ljava/lang/String;)V 8: return

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 字符串“单品最多购买 99 件”在编译时就已经拼好了， CheckoutApp.class 中根本没有对 Limits 的 引用。这也是 7.6.3 中读取 MAX\_PAGE\_SIZE 不会触发类初始化的原因。

### 在实际项目中，如果某个公共库（jar 包）中的常量改了值，而依赖它的模块没有重新编译，就会出现这 种“改了不生效”的诡异现象。用 Maven 完整地重新构建（第 18 章的 mvn clean package ）可以避 免。会随环境变化的值不要做成常量，而应放在配置文件中（第 30 章）。

## 7.7.4 final 方法与 final 类 MUST KNOW

### final 方法不能被子类重写，final 类不能被继承（ extends 和重写在第 8 章详细讲解，这里先看规则）：

**FinalInheritErrors.java** **Java**

class BaseService { final void audit() {

 System.out.println("记录审计日志"); }

}

class OrderService extends BaseService { void audit() { _// 想“重写” final 方法_

 System.out.println("跳过审计"); }

}

| final | class MoneyUtils { |  |
| --- | --- | --- |
| } |  |  |
| class | MyMoneyUtils extends MoneyUtils { |  |
| } |  |  |
| class | MyString extends String { |  |

}

### 编译结果：

FinalInheritErrors.java:16: 错误: 无法从最终MoneyUtils进行继承 class MyMoneyUtils extends MoneyUtils {

 ^ FinalInheritErrors.java:19: 错误: 无法从最终String进行继承

class MyString extends String { ^

FinalInheritErrors.java:8: 错误: OrderService中的audit()无法覆盖BaseService中的audit() void audit() { // 想“重写” final 方法

 ^ 被覆盖的方法为final

3 个错误

### final 方法常用于“必须执行、不允许子类绕过”的步骤，例如审计、权限检查。JDK 中很多核心类是 final

### 的，可以用一个小程序检查（反射在第 14 章讲解，这里只看结果）：

**FinalClassCheck.java** **Java**

import java.lang.reflect.Modifier; import java.math.BigDecimal;

import java.time.LocalDateTime; import java.util.ArrayList;

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

public class FinalClassCheck { public static void main(String\[\] args) {

 Class\<?\>\[\] types = {String.class, Integer.class, Long.class, LocalDateTime.class, Math.class, BigDecimal.class, ArrayList.class};

 for (Class\<?\> type : types) { boolean isFinal = Modifier.isFinal(type.getModifiers()); _// 反射见第 14 章_ System.out.println(type.getSimpleName() + " 是 final 类吗？" + isFinal);

 } }

}

### 运行结果：

String 是 final 类吗？true Integer 是 final 类吗？true

Long 是 final 类吗？true LocalDateTime 是 final 类吗？true

Math 是 final 类吗？true BigDecimal 是 final 类吗？false

ArrayList 是 final 类吗？false

### 一个有意思的发现： BigDecimal 不是 final 类。它的所有方法都不修改自身，所以它是不可变的；只是没有 用 final 禁止继承。这说明“不可变”和“final 类”是两个概念：前者靠类的设计，后者只是禁止继承。 为什么 String 必须是 final？

1. **安全**： String 被用来表示类名、文件路径、数据库连接地址、用户名和密码。如果它能被继承，攻击者 就可能传入一个“看起来是 String”的子类对象，在通过安全检查之后再改变自己的行为。
2. **保证不可变**：第 6 章讲过，String 的不可变性带来了字符串常量池复用、hashCode 缓存和线程安全。不 可变性靠“没有修改方法”实现，而 final 保证没有子类能偷偷加上修改方法。
3. **行为可预期**：所有代码都可以假定 equals 、 hashCode 、 length 的行为与 JDK 的定义完全一致， HashMap 才能放心地把 String 当作 key。

## 7.7.5 final 在后端中的意义 MUST KNOW

1. **构造器注入的依赖用 private final** ：

**Java**

@Service public class ProductService {

 private final ProductMapper productMapper; _// 必须在构造时提供，之后不能被替换_

 public ProductService(ProductMapper productMapper) { this.productMapper = productMapper;

 } }

### final 让编译器保证：每个构造器都必须给 productMapper 赋值， ProductService 不可能处于“依赖还没

### 注入”的半成品状态，运行中也没有代码能把它换掉。这正是本书统一使用构造器注入的原因（第 28 章）。

2. **常量**：业务上限（ MAX\_QUANTITY\_PER\_ITEM ）、日志对象（ private static final Logger log ）。
3. **不可变的值对象与 DTO**：final 字段配合不可变设计（7.4.5）；第 8 章的 record 会自动把字段设为 private final 。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

4. **线程安全** **ADVANCED** ：Java 内存模型对 final 字段有特殊保证：对象构造完成后，其他线程一定能看到 final 字段被正确赋值后的值（前提是构造过程中没有把 `this` 泄露出去）。这是不可变对象天然线程安全 的底层原因之一，第 16 章展开。

**开发者思维** **final 是不是越多越好？**

不是。工具类和值对象设为 final 是好习惯；但 Spring 管理的类（ `@Service` 、 `@Configuration` 等）不 要设为 final，也不要把它们的 public 方法设为 final。

原因是 Spring 实现 `@Transactional` 等功能时，常常在运行时生成一个继承你的类的代理子类（CGLIB

代理，第 29 章），在子类中重写方法、加入事务逻辑。final 类无法生成代理子类，应用启动时就会报 错；final 方法无法被重写，事务等增强随之失效，方法中访问注入的字段时还会抛出 NPE（原因见第 29 章 29.7.3 节），这是第 39 章“事务不生效”排查清单中的一项。

至于局部变量要不要都加 final，团队之间习惯不同：有的团队要求尽量加，有的认为它增加噪音。更重 要的是保持方法短小、变量不被反复赋值。

**面试提示** **final、finally、finalize 有什么区别？**

三者只是拼写相近：

- `final` 是修饰符：修饰变量表示只能赋值一次，修饰方法表示不能被重写，修饰类表示不能被继

承。

- `finally` 是异常处理的语句块： `try` 之后无论是否发生异常都会执行，常用于释放资源（第 11 章）。
- `finalize` 是 `Object` 的一个方法，原本设计为对象被垃圾回收前调用、用于清理资源。但它的执行 时机不确定、性能差、容易引发问题，JDK 9 起被标记为弃用，JDK 18 起被标记为“将要移除” （JEP 421）。现代代码应使用 try-with-resources 释放资源。

回答时补上“finalize 已被弃用”，能体现你了解 Java 的演进。

### 7.8 Object 类初识：toString、equals、hashCode MUST KNOW

### 7.8.1 所有类的祖先：Object MUST KNOW

如果一个类没有用 `extends` 声明父类，编译器会让它自动继承 `java.lang.Object` （继承见第 8 章）。因此 所有对象都拥有 `Object` 定义的方法：

| **方法** | **作用** | **何处深入** |
| --- | --- | --- |
| `toString()` | 返回对象的字符串表示 | 本节 |
| `equals(Object)` | 判断两个对象是否“相等” | 本节、第 9 章 |
| `hashCode()` | 返回哈希码，供 `HashMap` 等使用 | 本节、第 9 章 |
| `getClass()` | 返回对象运行时的类 | 第 14 章 |
| `wait()` 、 `notify()` 等 | 线程间协作 | 第 16 章 |
| `clone()` | 复制对象，设计有缺陷，很少使用 | 了解即可 |

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

| **方法** | **作用** | **何处深入** |
| --- | --- | --- |
| finalize() | 已弃用，不要使用 | 7.9 节 |

## 7.8.2 toString 与 equals、hashCode 的默认行为 MUST KNOW

**ObjectMethodsDemo.java** **Java**

import java.util.Objects;

public class ObjectMethodsDemo { public static void main(String\[\] args) {

 Product p1 = new Product(1L, "机械键盘"); Product p2 = new Product(1L, "机械键盘");

 System.out.println("默认 toString：" + p1); System.out.println("p1 == p2 ? " + (p1 == p2) + "，p1.equals(p2) ? " + p1.equals(p2)); System.out.println("p1.getClass().getName() = " + p1.getClass().getName());

 ProductSpec s1 = new ProductSpec("黑色", "标准版"); ProductSpec s2 = new ProductSpec("黑色", "标准版"); System.out.println("重写后的 toString：" + s1); System.out.println("s1 == s2 ? " + (s1 == s2) + "，s1.equals(s2) ? " + s1.equals(s2)); System.out.println("hashCode 相同吗？" + (s1.hashCode() == s2.hashCode())); }

}

class Product { _// 没有重写任何 Object 的方法_ Long id;

 String name;

 Product(Long id, String name) { this.id = id;

 this.name = name; }

}

| final class | ProductSpec {  | _//_  | _商品规格：颜色_ |  _+_  | _版本，是一个“值”_ |
| --- | --- | --- | --- | --- | --- |
| private | final String color; |  |  |  |  |
| private | final String edition; |  |  |  |  |

 ProductSpec(String color, String edition) { this.color = color;

 this.edition = edition; }

 @Override public String toString() {

 return "ProductSpec{color=" + color + ", edition=" + edition + "}"; }

 @Override 

| public | boolean equals(Object o) { |  |  |
| --- | --- | --- | --- |
| if ( | this == o) {  | _//_  | _同一个对象，必然相等_ |
|  | return true; |  |  |

 } if (o == null \|\| getClass() != o.getClass()) { _// null 或类型不同，必然不等_ return false;

 }

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一） ` ProductSpec that = (ProductSpec) o;                  `` //  `_引用类型转换（第_`  8  `_章）_

```
        return Objects.equals(color, that.color) && Objects.equals(edition, that.edition);    }
    @Override
    public int hashCode() {
```

 ` return Objects.hash(color, edition);                 `` //  `_用参与_`  equals  `_的字段计算_ }

```
}
```

运行结果（ @ 后面的数字在你的电脑上可能不同）：

默认`  toString `：`Product@3c72f59f` `p1 == p2 ? false`，`p1.equals(p2) ? false`

`p1.getClass().getName() = Product` 重写后的`  toString `：`ProductSpec{color=`黑色`, edition=`标准版}

`s1 == s2 ? false`，`s1.equals(s2) ? true` ` hashCode  `相同吗？`true`

**toString**： `Product` 没有重写它，打印出的是 `Object` 的默认实现“类名@哈希码的十六进制”，对排查问 题几乎没有帮助。 `System.out.println(obj)` 和字符串拼接都会自动调用 `toString()` （ `obj` 为 `null` 时得到 `"null"` ），日志框架打印对象时也一样（第 36 章）。为实体类重写 `toString` 、输出关键字段，排查问题时 就能在日志中一眼看出对象的状态。

`@Override` 是一个注解（第 14 章），告诉编译器“这个方法是在重写父类的方法”。如果方法名拼错，例如 写成 `tostring` ，编译器会报错，而不是悄悄多出一个新方法。重写方法时一定要加上它。

**警告** **toString 中不要包含敏感信息** `toString` 的输出最终往往进入日志文件，而日志会被收集、检索、长期保存，能看到日志的人远多于能 访问数据库的人。密码哈希、完整手机号、身份证号、Token 等字段绝不能出现在 `toString` 中：7.10 节的 `User.toString()` 故意省略了 `passwordHash` 和 `phone` ，7.4.5 节的地址对手机号做了脱敏。第 30 章介绍 Lombok 时还会提醒你注意 `@ToString` 默认输出全部字段的风险。

**equals**： `Object.equals` 的默认实现就是 `==` ，只有同一个对象才相等，所以 `p1.equals(p2)` 是 `false` 。对 `ProductSpec` 这样的值对象，我们希望“颜色和版本都相同就是同一个规格”，于是重写 `equals` ，标准写法 分三步：

1. `this == o` ：同一个对象直接返回 `true` ，这也是一条性能捷径；
2. `o` 为 `null` 或类型不同，返回 `false` ；
3. 类型转换后逐个比较参与相等判断的字段。 `Objects.equals(a, b)` 在两者都为 `null` 时返回 `true` ，省去 了自己判空（第 6 章）。

**hashCode**：重写了 `equals` 就必须同时重写 `hashCode` ，并且使用相同的字段。规则是：两个对象 `equals` 相等，它们的 `hashCode` 必须相等。 `HashMap` 、 `HashSet` 先用 `hashCode` 找到存放位置，再用 `equals` 精确比 较，违反这条约定会导致去重失效、查找失败。完整的契约和 `HashMap` 原理是第 9 章的重点。

**常见错误** **只重写 equals，不重写 hashCode** 错误写法：为 `ProductSpec` 写了 `equals` ，却没有写 `hashCode` 。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

后果：两个“相等”的规格对象 `hashCode` 不同，放进 `HashSet` 后会被当成两个元素；用其中一个作为 key 去 `HashMap` 中查找，也找不到另一个存进去的值。程序不报错，结果却悄悄地错了。 正确写法：两个方法一起重写，使用同一组字段，例如 `Objects.hash(color, edition)` 。IDEA 的 Generate 菜单会把两者一起生成，第 8 章的 record 则会自动生成。

实体（如 `Product` ）的相等性比值对象更微妙：两个 id 相同的 `Product` 对象通常表示数据库中的同一行， 但新建、尚未保存的商品 id 为 `null` 。实体到底要不要重写 `equals` 、按什么字段判断，留到第 9 章讨论。

**深入原理** **默认的 hashCode 是内存地址吗？** **ADVANCED**

很多资料说默认的 `hashCode` “就是对象的内存地址”，这并不准确。HotSpot JVM 在第一次调用时为 对象生成一个数值（JDK 8 起默认使用基于线程状态的伪随机算法），保存在对象头的 mark word 中， 之后不再改变。对象在垃圾回收过程中可能被移动到别的内存位置，但哈希码保持不变；如果它真的是 地址，移动之后就对不上了。

### 7.9 对象的生命周期 SHOULD KNOW

一个对象从创建到消失，经历下面几个阶段：

new

已创建 Created

引用赋给变量或字段

使用中 Reachable

没有引用链能到达它 调用方法、修改字段

不可达 Unreachable

GC 在某个时刻回收内存

已回收 Collected

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

1. **创建**： `new` 分配内存，执行初始化和构造器（7.3.5）。
2. **使用中**：只要还能通过引用找到它，对象就是可达的（Reachable），可以被使用。
3. **不可达**：没有任何引用链能从“根”到达它。常见的三种情况：引用变量离开作用域（方法执行完，栈帧 弹出）；引用被设为 `null` ；引用被重新赋值，原来的对象没人引用了。
4. **被回收**：垃圾回收器（Garbage Collector）在某个时刻发现它不可达，回收它占用的内存。这种由 JVM 自动找出不可达对象、回收其内存的机制，叫垃圾回收（Garbage Collection，GC）。

以“引用被重新赋值”为例：

`   Product p = new Product();    //  `对象`  A ` `   p = new Product();            //  `对象`  B `

`   p  ref --------> [Product B]    `可达 `                    [Product A]    `没有任何引用指向它`  ->  `不可达，等待`  GC  `回收

几个关键认识：

- **Java 没有手动释放对象内存的语法**，也没有 C++ 那样的析构函数。程序员只负责“不再引用”，何时回 收由 JVM 决定。
- **回收时机不确定**。 `System.gc()` 只是向 JVM 提“建议”，不保证立即执行，业务代码不要调用它。
- **GC 判断的是“可达性”**，而不是“有没有人引用它”。两个对象互相引用、但从外界够不着它们时，照 样会被回收。从哪些“根”（GC Roots）出发判断可达性，第 15 章详细讲解。

**版本说明** **finalize 的弃用**

`Object.finalize()` 从 JDK 9 开始被标记为弃用，JDK 18 的 JEP 421 进一步把它标记为“将要移 除”。在 JDK 21 中重写它，即使不加任何参数，编译器也会给出警告：

` Fin.java:3:  `警告` : [removal] Object  `中的`  finalize()  `已过时, 且标记为待删除 `     protected void finalize() throws Throwable { `

 ^ ` 1  `个警告

释放文件、网络连接、数据库连接等资源，请使用第 11 章的 try-with-resources。

从后端视角看对象的生命周期：

- 每个 HTTP 请求都会创建大量短命对象：请求 DTO、查询出的实体、响应 DTO。请求结束后它们就不可

达了，很快被回收。大多数对象“朝生夕死”，这正是 JVM 分代回收设计的依据（第 15 章）。

- Spring 的单例 Bean，以及静态变量引用的对象，则从应用启动一直存活到关闭。
- 因此，**被静态变量或单例 Bean 长期引用的集合，只要只增不减，就是内存泄漏**：

**Java**

`public` `class` `OrderService` { ` //  `_错误示范：每个订单都加进来，从不移除_

```
    private static final List<Order> RECENT_ORDERS = new ArrayList<>();
```

 `public` `void` `placeOrder(Order order) {` `         RECENT_ORDERS.add(order);    `` //  `_这些_`  Order  `_永远可达，永远不会被回收_

```
    }}
```

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 服务运行几天后，堆内存被这些“永远可达”的订单占满，最终抛出 OutOfMemoryError 。第 15 章会带你用 工具定位这类问题。

### 7.10 后端实战：MiniMall 的实体类与工具类 MUST KNOW

### 本节把前面的知识组合起来，写出 MiniMall 中真正会用到的 User 、 Product 实体和 MoneyUtils 工具类。

### 它们与第 19 章起使用的 users 、 products 表结构一致，第 33 章的 MyBatis 会直接把查询结果映射成这些 对象。

## 7.10.1 项目结构 MUST KNOW

ch07-entity/ \|-- src/com/example/minimall/

 \|-- EntityDemoApp.java 演示入口 \|-- common/MoneyUtils.java 金额工具类

 \|-- entity/User.java 用户实体 \|-- entity/Product.java 商品实体

### 编译和运行命令与 7.5.1 相同，只需把主类换成 com.example.minimall.EntityDemoApp 。

## 7.10.2 User 实体 MUST KNOW

**src/com/example/minimall/entity/User.java** **Java**

package com.example.minimall.entity;

import java.time.LocalDateTime;

public class User { _// 状态常量：第 8 章会改成枚举 UserStatus_

 public static final String STATUS\_ACTIVE = "ACTIVE"; public static final String STATUS\_DISABLED = "DISABLED";

 private static final int USERNAME\_MAX\_LENGTH = 50; _// 与 username VARCHAR(50) 一致_

 private Long id; private String username;

 private String email; private String passwordHash;

 private String phone; private String status;

 private LocalDateTime createdAt; _// 查询时由 MyBatis 从 created\_at 列映射（第 33 章）_ private LocalDateTime updatedAt;

 _/\*\* 供框架（如第 33 章的 MyBatis）创建对象时使用。 \*/_ public User() {

 }

 _/\*\* 注册新用户：必填信息一次给全，状态默认为 ACTIVE。 \*/_ public User(String username, String email, String passwordHash) { this.username = requireUsername(username);

 this.email = requireEmail(email); this.passwordHash = requireText(passwordHash, "passwordHash"); this.status = STATUS\_ACTIVE;

 }

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 _// ---------- 业务方法 ----------_ public void changeEmail(String newEmail) { this.email = requireEmail(newEmail); }

 public void bindPhone(String phone) { this.phone = requireText(phone, "phone"); }

| public | void disable() { |  |
| --- | --- | --- |
| if |  (STATUS\_DISABLED.equals(status)) { |  |
|  | throw new IllegalStateException("用户已经是禁用状态：" |  + username); |

 } this.status = STATUS\_DISABLED; }

 public boolean isActive() { return STATUS\_ACTIVE.equals(status); }

|  | _// ---------- id 只能设置一次（插入数据库后回填）_ |  _----------_ |  |  |
| --- | --- | --- | --- | --- |
| public | void setId(Long id) { |  |  |  |
| if ( | this.id != null) { |  |  |  |
|  | throw new IllegalStateException("id  | 已存在，不能修改：" |  +  | this.id); |

 } this.id = id; }

 _// ---------- getter ----------_ public Long getId() { return id;

 }

 public String getUsername() { return username; }

 public String getEmail() { return email; }

 public String getPasswordHash() { return passwordHash; }

 public String getPhone() { return phone; }

 public String getStatus() { return status; }

 public LocalDateTime getCreatedAt() { return createdAt; }

 public LocalDateTime getUpdatedAt() { return updatedAt; }

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 @Override public String toString() {

 _// 故意不输出 passwordHash 和 phone：toString 的结果经常被写进日志_ return "User{id=" + id + ", username=" + username + ", email=" + email + ", status=" + status + "}";

 }

 _// ---------- 校验 ----------_ private static String requireUsername(String username) { String value = requireText(username, "username"); if (value.length() \> USERNAME\_MAX\_LENGTH) {

 throw new IllegalArgumentException( "username 不能超过 " + USERNAME\_MAX\_LENGTH + " 个字符"); }

 return value; }

 private static String requireEmail(String email) { String value = requireText(email, "email");

 if (!value.contains("@")) { _// 简化校验，第 34 章使用 @Email_ throw new IllegalArgumentException("email 格式不正确：" + value); }

 return value; }

| private |  | static String | requireText(String value, String fieldName) { |  |  |
| --- | --- | --- | --- | --- | --- |
| if |  |  (value == null |  \|\| value.isBlank()) { |  |  |
|  |  | throw new | IllegalArgumentException(fieldName +  | "  | 不能为空"); |

 } return value.strip();

 } }

### 设计说明：

- **字段与 users 表一一对应，全部 private**；用户名长度上限与数据库的 VARCHAR(50) 保持一致，Java 层 先拦截超长数据，比等数据库报错更早、提示更友好。
- **两个构造器**：无参构造器给框架使用； User(username, email, passwordHash) 给注册业务使用，一次给 全必填信息并校验，状态默认为 ACTIVE 。
- **没有 setStatus** **、** **setPasswordHash** ：修改操作是 changeEmail 、 bindPhone 、 disable 这些有业务含义

### 的方法。

- **setId 只允许设置一次**：ID 由数据库生成并回填（第 33 章），之后不应再改变。
- **toString 不输出敏感字段**；状态暂时用字符串常量，第 8 章换成枚举。

## 7.10.3 Product 实体：封装价格与库存校验 MUST KNOW

**src/com/example/minimall/entity/Product.java** **Java**

package com.example.minimall.entity;

import java.math.BigDecimal; import java.time.LocalDateTime;

import java.util.Objects;

public class Product { public static final String STATUS\_ON\_SALE = "ON\_SALE";

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 public static final String STATUS\_OFF\_SALE = "OFF\_SALE";

 _// 与 products.price DECIMAL(10,2) 一致：整数最多 8 位，小数 2 位_ private static final BigDecimal MAX\_PRICE = new BigDecimal("99999999.99"); private static final int NAME\_MAX\_LENGTH = 100; _// 与 name VARCHAR(100) 一致_

 private Long id; private Long categoryId;

 private Long merchantId; 

| private |  String name; |  |  |  |  |
| --- | --- | --- | --- | ---: | --- |
| private |  String description; |  |  |  |  |
| private |  BigDecimal price; |  |  |  |  |
| private | int stock; |  |  |  |  |
| private |  String status; |  |  |  |  |
| private | int version;  | _//_  | _乐观锁版本号（第_ |  _23、38_  | _章）_ |

 private LocalDateTime createdAt;

 private LocalDateTime updatedAt;

 _/\*\* 供框架创建对象时使用。 \*/_ public Product() {

 }

 _/\*\* 商家发布新商品：新商品默认在售。 \*/_ public Product(Long categoryId, String name, BigDecimal price, int stock) { this.categoryId = Objects.requireNonNull(categoryId, "categoryId 不能为空"); this.name = requireName(name);

 this.price = requirePrice(price); if (stock \< 0) {

 throw new IllegalArgumentException("库存不能为负数：" + stock); }

 this.stock = stock; this.status = STATUS\_ON\_SALE;

 }

 _// ---------- 业务方法：所有修改都经过校验 ----------_ public void rename(String newName) {

 this.name = requireName(newName); }

 public void changePrice(BigDecimal newPrice) { this.price = requirePrice(newPrice);

 }

 public void changeDescription(String newDescription) { this.description = newDescription; _// 描述允许为空_ }

| public | void decreaseStock(int quantity) { |  |  |
| --- | --- | --- | --- |
| if |  (quantity \<= 0) { |  |  |
|  | throw new IllegalArgumentException("扣减数量必须大于 0 | ：" |  + quantity); |

 } if (quantity \> stock) {

 throw new IllegalStateException("库存不足：" + name + " 剩余 " + stock + "，需要 " + quantity);

 } stock -= quantity;

 }

| public | void increaseStock(int quantity) { |  |  |
| --- | --- | --- | --- |
| if |  (quantity \<= 0) { |  |  |
|  | throw new IllegalArgumentException("增加数量必须大于 0 | ：" |  + quantity); |

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 } stock += quantity; }

 public boolean isOnSale() { return STATUS\_ON\_SALE.equals(status); }

 public void putOnSale() { this.status = STATUS\_ON\_SALE; }

 public void takeOffSale() { this.status = STATUS\_OFF\_SALE; }

| public | void setId(Long id) { |  |  |  |
| --- | --- | --- | --- | --- |
| if ( | this.id != null) { |  |  |  |
|  | throw new IllegalStateException("id  | 已存在，不能修改：" |  +  | this.id); |

 } this.id = id; }

 _// ---------- getter ----------_ public Long getId() { return id; }

 public Long getCategoryId() { return categoryId; }

 public Long getMerchantId() { return merchantId; }

 public String getName() { return name; }

 public String getDescription() { return description; }

 public BigDecimal getPrice() { return price; }

 public int getStock() { return stock; }

 public String getStatus() { return status; }

 public int getVersion() { return version; }

 public LocalDateTime getCreatedAt() {

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 return createdAt; }

 public LocalDateTime getUpdatedAt() { return updatedAt;

 }

 @Override public String toString() {

 return "Product{id=" + id + ", name=" + name + ", price=" + price + ", stock=" + stock + ", status=" + status + "}"; }

| _// ----------_  |  | _校验 ----------_ |
| --- | --- | --- |
| private |  | static String requireName(String name) { |
| if |  |  (name == null \|\| name.isBlank()) { |
|  |  | throw new IllegalArgumentException("商品名称不能为空"); |

 } String value = name.strip();

 if (value.length() \> NAME\_MAX\_LENGTH) { throw new IllegalArgumentException(

 "商品名称不能超过 " + NAME\_MAX\_LENGTH + " 个字符"); }

 return value; }

| private |  | static BigDecimal | requirePrice(BigDecimal price) { |
| --- | --- | --- | --- |
| if |  |  (price == null) { |  |
|  |  | throw new | IllegalArgumentException("价格不能为空"); |

 } if (price.signum() \< 0) {

 throw new IllegalArgumentException("价格不能为负数：" + price); }

 if (price.stripTrailingZeros().scale() \> 2) { throw new IllegalArgumentException("价格最多两位小数：" + price); }

 if (price.compareTo(MAX\_PRICE) \> 0) { throw new IllegalArgumentException("价格超出上限：" + price); }

 return price.setScale(2); _// 统一为两位小数：299 -\> 299.00_ }

}

### requirePrice 是本类的重点，它把数据库约束“翻译”成了 Java 规则：

- 不能为空、不能为负，这是最基本的业务规则；
- stripTrailingZeros().scale() \> 2 判断“是否有超过两位的有效小数”： 19.999 被拒绝； 299.000 去

### 掉末尾的 0 后是 299 ，可以接受；

- 上限 99999999.99 对应 DECIMAL(10,2) ：总共 10 位数字，其中 2 位是小数；
- 最后 setScale(2) 统一成两位小数，数据库、接口返回、页面显示保持一致（第 6 章讲过 setScale ）。

### 这些校验是对象的“最后一道防线”。第 34 章还会在接口层用 Bean Validation 校验请求参数，两者并不重 复：接口层校验给前端友好的 400 错误；实体校验保证无论数据从哪里来，对象都不会进入非法状态。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

## 7.10.4 工具类：私有构造器 + 静态方法 MUST KNOW

**src/com/example/minimall/common/MoneyUtils.java** **Java**

package com.example.minimall.common;

import java.math.BigDecimal; import java.math.RoundingMode;

_/\*\* 金额工具类：final 类 + 私有构造器 + 静态方法。 \*/_ public final class MoneyUtils {

 public static final int SCALE = 2; private static final BigDecimal HUNDRED = BigDecimal.valueOf(100);

 private MoneyUtils() { throw new AssertionError("MoneyUtils 是工具类，不允许创建对象");

 }

 _/\*\* 统一保留两位小数，四舍五入。 \*/_ public static BigDecimal normalize(BigDecimal amount) {

 return amount.setScale(SCALE, RoundingMode.HALF\_UP); }

 _/\*\* 小计 = 单价 × 数量。 \*/_ public static BigDecimal multiply(BigDecimal unitPrice, int quantity) { return normalize(unitPrice.multiply(BigDecimal.valueOf(quantity))); }

 _/\*\* 元转分：部分支付渠道要求以“分”为单位的整数。 \*/_ public static long yuanToFen(BigDecimal yuan) {

 return normalize(yuan).multiply(HUNDRED).longValueExact(); }

 _/\*\* 分转元：29900 -\> 299.00。 \*/_ public static BigDecimal fenToYuan(long fen) {

 return BigDecimal.valueOf(fen, SCALE); }

}

### 工具类（Utility Class）的标准写法：

1. **类声明为 final** ：不需要也不允许被继承。
2. **构造器 private** ：创建工具类的对象毫无意义，私有构造器让外部无法 new MoneyUtils() 。构造器中再 抛出 AssertionError ，防止有人在类内部误用，或通过反射（第 14 章）强行创建对象。
3. **所有方法都是 public static** ，只依赖参数。
4. **常量用 static final** 。

### JDK 中的 Math 、 Objects 、 Arrays 、 Collections 都是“私有构造器 + 静态方法”的工具类，其中前三个

### 还声明为 final （ Collections 没有）； Objects 的私有构造器同样会抛出 AssertionError 。

### 开发者思维 工具类还是 Spring Bean？

### 判断标准是：这段逻辑有没有依赖和配置。 MoneyUtils 只做纯计算，写成静态工具类最简单。

### 而“发送短信”“生成订单号（依赖 Redis 自增）”“查询汇率（依赖外部 API）”这类逻辑依赖其他 组件或配置，就应该写成由 Spring 管理的 Bean，通过构造器注入使用（第 28 章）。这样才能注入依

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 赖、读取配置，测试时也能替换成测试替身。把它们写成静态方法、在方法里自己创建连接，代码会变 得难以测试和替换。

## 7.10.5 运行效果 MUST KNOW

**src/com/example/minimall/EntityDemoApp.java** **Java**

package com.example.minimall;

import com.example.minimall.common.MoneyUtils; import com.example.minimall.entity.Product;

import com.example.minimall.entity.User;

import java.math.BigDecimal;

public class EntityDemoApp { public static void main(String\[\] args) {

 User alice = new User("alice", "alice@example.com", "$2a$10$demoHashOnly"); alice.setId(1001L); _// 模拟插入数据库后回填 id_ System.out.println(alice); _// toString 不含密码哈希_ System.out.println("可以登录吗？" + alice.isActive());

 Product keyboard = new Product(1L, "机械键盘", new BigDecimal("299"), 10); keyboard.setId(1L);

 System.out.println(keyboard); _// 价格被统一成 299.00_

 try { keyboard.changePrice(new BigDecimal("19.999")); } catch (IllegalArgumentException e) {

 System.out.println("改价失败：" + e.getMessage()); }

 try { keyboard.setId(2L);

 } catch (IllegalStateException e) { System.out.println("改 id 失败：" + e.getMessage()); }

 keyboard.decreaseStock(2); BigDecimal amount = MoneyUtils.multiply(keyboard.getPrice(), 2); System.out.println("买 2 件应付 " + amount + " 元，即 " + MoneyUtils.yuanToFen(amount) + " 分；剩余库存 " + keyboard.getStock()); System.out.println("29900 分 = " + MoneyUtils.fenToYuan(29900) + " 元");

 alice.disable(); System.out.println("禁用后：" + alice);

 System.out.println("可以登录吗？" + alice.isActive()); }

}

### 运行结果：

User{id=1001, username=alice, email=alice@example.com, status=ACTIVE} 可以登录吗？true

Product{id=1, name=机械键盘, price=299.00, stock=10, status=ON\_SALE} 改价失败：价格最多两位小数：19.999

改 id 失败：id 已存在，不能修改：1 买 2 件应付 598.00 元，即 59800 分；剩余库存 8

29900 分 = 299.00 元

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

禁用后：User{id=1001, username=alice, email=alice@example.com, status=DISABLED} 可以登录吗？false

### 注意第三行：构造商品时传入的是 299 ，对象中保存的却是 299.00 ，这就是 requirePrice 统一精度的效 果。

## 7.10.6 常量类 vs 枚举（预告） MUST KNOW

### User 中的 STATUS\_ACTIVE 这类字符串常量用起来方便，但有一个根本缺陷：编译器只知道它是 String 。下

### 面的调用都能通过编译：

**Java**

boolean canLogin(String status) { return User.STATUS\_ACTIVE.equals(status);

}

canLogin("ACTVE"); _// 拼写错误，永远返回 false_ canLogin("DELETED"); _// 根本不存在的状态_

### 第 8 章的枚举（Enum）会把“状态只能是这几个值”交给编译器检查：

**Java**

public enum UserStatus { ACTIVE, DISABLED }

boolean canLogin(UserStatus status) { ... } _// 只能传 UserStatus.ACTIVE 或 DISABLED_

### 那么常量类还有用吗？有。当一组值不是“封闭的状态集合”，而只是一些固定的字符串时，常量类依然合

### 适，例如 Redis 的键前缀（第 44、45 章，商品详情缓存的完整键形如 minimall:product:1001 ）：

**Java**

public final class RedisKeys { public static final String PRODUCT\_DETAIL = "minimall:product:";

 public static final String CART = "minimall:cart:";

 private RedisKeys() { }

}

### 最佳实践 选择常量类还是枚举

- 取值是一个封闭集合，并且参与业务判断（订单状态、用户状态、支付方式）：用枚举。
- 只是固定的字符串或数值（Redis 键前缀、请求头名称、默认分页大小）：用 static final 常量。
- 会随环境变化的值（数据库地址、密钥、超时时间）：两者都不是，应放到配置文件中（第 30 章）。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 7.11 本章练习

## 一、概念题

### 练习 7-1　用自己的话解释类与对象的关系，并以 MiniMall 的 Product 为例说明：一个类可以创建多少个

### 对象？修改其中一个对象的字段，会影响其他对象吗？

### 练习 7-2　为什么实体类的字段通常声明为 private？请举出至少两个“字段为 public”在后端项目中可能 导致的问题，并说明封装之后如何避免。

### 练习 7-3　静态变量和实例变量在内存中各有几份？分别在什么时候初始化？为什么静态方法中不能使用 this ？

### 练习 7-4　判断正误并说明理由：“用 final 修饰的引用变量，它指向的对象就是不可变对象。”要让一个 类的对象真正不可变，需要满足哪些条件？

### 练习 7-5　把 public、protected、默认、private 按可见范围从小到大排列。protected 和默认哪个范围更

### 大？顶层类可以使用哪些访问修饰符？

## 二、代码阅读题

### 练习 7-6　写出下面程序的输出，并画出 change(a) 执行到最后一行时的内存图。

**Exercise0706.java** **Java**

public class Exercise0706 { public static void main(String\[\] args) {

 Product a = new Product("键盘", 10); Product b = a;

 b.stock = 8; change(a);

 System.out.println(a.name + " " + a.stock); System.out.println(b.name + " " + b.stock);

 reset(b); System.out.println(a.name + " " + a.stock);

 }

| static void | change(Product p) { |  |
| --- | --- | ---: |
|  p.stock = p.stock -  | 1; |  |
|  p = new | Product("鼠标",  | 100); |

 p.stock = 0; }

 static void reset(Product p) { p.name = "显示器";

 p = null; }

}

class Product { String name;

 int stock;

 Product(String name, int stock) { this.name = name;

 this.stock = stock;

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 } }

### 练习 7-7　写出下面程序的输出，注意每一行的先后顺序。

**Exercise0707.java** **Java**

public class Exercise0707 { public static void main(String\[\] args) { System.out.println("A"); new Coupon(50);

 new Coupon(20); }

}

class Coupon { static int count;

 int amount = 10;

 static { System.out.println("B count=" + count); }

 { System.out.println("C amount=" + amount); }

 Coupon(int amount) { System.out.println("D this.amount=" + this.amount + " amount=" + amount); this.amount = amount; count++;

 System.out.println("E count=" + count); }

}

### 练习 7-8　写出输出结果，并解释 v2.totalVisits = 100; 为什么会影响 v1 。

**Exercise0708.java** **Java**

public class Exercise0708 { public static void main(String\[\] args) { Visitor v1 = new Visitor(); Visitor v2 = new Visitor(); v1.visit();

 v1.visit(); v2.visit();

 System.out.println(v1.myVisits + " " + v2.myVisits + " " + Visitor.totalVisits); v2.totalVisits = 100; System.out.println(v1.totalVisits); }

}

class Visitor { static int totalVisits; int myVisits;

 void visit() { myVisits++;

 totalVisits++; }

}

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 练习 7-9　写出输出结果。提示：注意“Settings 初始化”在什么时候打印，以及 TAGS 为什么能被修改。

**Exercise0709.java** **Java**

import java.util.ArrayList; import java.util.List;

public class Exercise0709 { public static void main(String\[\] args) {

 System.out.println(Settings.PAGE\_SIZE); System.out.println("---");

 System.out.println(Settings.TAGS.size()); Settings.TAGS.add("新品");

 System.out.println(Settings.TAGS); }

}

| class Settings |  { |  |  |  |
| --- | --- | --- | --- | ---: |
| static | final | int |  PAGE\_SIZE =  | 20; |
| static | final | List | \<String\> TAGS =  | new ArrayList\<\>(); |

 static { System.out.println("Settings 初始化");

 TAGS.add("热销"); }

}

### 三、编程练习

### 练习 7-10　为 MiniMall 的商品分类编写 Category 类（对应 categories 表的 id 、 name 、 parent\_id 、 sort\_order ）。要求：

1. 字段全部 private， parentId 为 null 表示顶级分类；
2. 提供 Category(String name) （顶级分类，排序值为 0）和 Category(String name, Long parentId, int

### sortOrder) 两个构造器，前者用 this(...) 委托给后者；

3. 名称不能为空且不超过 50 个字符，排序值不能为负；
4. 提供 isTopLevel() 、 moveTo(Long newParentId) （不能把自己设为自己的父分类）、 changeSortOrder(int) 、只能设置一次的 setId(Long) 和 toString() 。

### 练习 7-11　编写分页工具类 PageUtils ：私有构造器；常量 DEFAULT\_PAGE\_SIZE = 10 、 MAX\_PAGE\_SIZE =

### 100 ； normalizePage(int page) 在页码小于 1 时按 1 处理； normalizeSize(int size) 在小于等于 0 时使用 默认值、超过上限时取上限；再用第 5 章的分页公式实现 offset(int page, int size) 和 totalPages(long total, int size) 。

### 练习 7-12　下单时，订单明细要保存商品名称和单价的快照。编写不可变类 OrderItem （ productId 、

### productName 、 unitPrice 、 quantity ），构造器为 private，通过静态工厂方法 OrderItem.snapshotOf(Product product, int quantity) 创建，并提供 getSubtotal() 。写一段测试代码证 明：下单后商品改价、改名，订单明细不受影响。

### 练习 7-13　编写满减券模板类 CouponTemplate ：

1. final 字段 name 、 threshold （满多少）、 discount （减多少），创建后不可修改；
2. 构造器校验：两个金额都大于 0， discount 小于 threshold ，且不超过常量 MAX\_DISCOUNT （500 元）；

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

3. apply(BigDecimal orderAmount) ：达到门槛就减去优惠金额，否则原价返回；
4. 用一个静态计数器统计“成功创建”的模板数量，并提供读取它的静态方法。

## 四、调试练习

### 练习 7-14　下面的购物车一加入商品就崩溃。找出原因并修复。

**CartNpeDemo.java** **Java**

import java.util.ArrayList; import java.util.List;

| public | class | CartNpeDemo { |
| --- | --- | --- |
| public |  | static void main(String\[\] args) { |
|  | Cart |  cart = new Cart(1001L); |

 cart.add("机械键盘"); System.out.println("购物车商品数：" + cart.size()); }

}

class Cart { private final Long userId;

 private List\<String\> items; _// 只声明了引用变量_

 Cart(Long userId) { this.userId = userId;

 }

 void add(String productName) { items.add(productName);

 }

 int size() { return items.size();

 } }

### 报错信息：

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.items" is null

at Cart.add(CartNpeDemo.java:21) at CartNpeDemo.main(CartNpeDemo.java:7)

### 练习 7-15　每个新用户应该拿到不同的 id，实际输出却全是 3。找出原因并修复。

**UserIdBugDemo.java** **Java**

public class UserIdBugDemo { public static void main(String\[\] args) {

 User alice = new User("alice"); User bob = new User("bob");

 User carol = new User("carol"); System.out.println(alice.getId() + " " + alice.getUsername()); System.out.println(bob.getId() + " " + bob.getUsername()); System.out.println(carol.getId() + " " + carol.getUsername()); }

}

| Java 后端开发完整自学教材 · 第一卷（中） |  | 第 7 章 面向对象（一） |
| --- | --- | --- |
| class User { |  |  |
| private static | long |  nextId = 1; |
| private static | long |  id; |

 private String username;

 User(String username) { id = nextId++;

 this.username = username; }

 long getId() { return id;

 }

 String getUsername() { return username;

 } }

### 运行结果：

3 alice 3 bob

3 carol

| **练习 7-16** | ProductInfo 的作者认为它是不可变类，但标签还是被外部代码改掉了。找出其中的两个漏洞 |  |
| --- | --- | --- |
| 并修复。 |  |  |
| **LeakyProductDemo.java** |  | **Java** |

import java.util.ArrayList; import java.util.List;

public class LeakyProductDemo { public static void main(String\[\] args) { List\<String\> tags = new ArrayList\<\>(); tags.add("热销");

 ProductInfo info = new ProductInfo("机械键盘", tags);

 tags.add("清仓"); _// 调用方修改了自己手里的列表_ info.getTags().clear(); _// 调用方修改了 getter 返回的列表_ info.getTags().add("违规标签"); System.out.println(info.getName() + " 的标签：" + info.getTags()); }

}

| final class | ProductInfo {  | _//_  | _作者以为这是一个不可变类_ |
| --- | --- | --- | --- |
| private | final String name; |  |  |
| private | final List\<String\> tags; |  |  |

 ProductInfo(String name, List\<String\> tags) { this.name = name;

 this.tags = tags; }

 String getName() { return name;

 }

 List\<String\> getTags() {

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 return tags; }

}

### 运行结果：

机械键盘 的标签：\[违规标签\]

### 练习 7-17　重构时，开发者把 CartItem 放进 com.example.minimall.cart 包，把 CartService 放进

### com.example.minimall.service 包，然后编译失败。解释原因，并给出你认为最合适的修复方式。

**src/com/example/minimall/cart/CartItem.java** **Java**

package com.example.minimall.cart;

public class CartItem { private final String productName;

 private int quantity;

 CartItem(String productName, int quantity) { _// 包私有构造器_ this.productName = productName;

 this.quantity = quantity; }

 public String getProductName() { return productName;

 }

 public int getQuantity() { return quantity;

 } }

**src/com/example/minimall/service/CartService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.cart.CartItem;

public class CartService { public CartItem addToCart(String productName, int quantity) {

 return new CartItem(productName, quantity); }

}

### 报错信息：

src\\com\\example\\minimall\\service\\CartService.java:7: 错误: CartItem(String,int)在CartItem中不是公共的; 无法从外部程序包中对其进行访问

 return new CartItem(productName, quantity); ^

1 个错误

## 五、实践任务

### 练习 7-18　用 IDEA 调试器观察对象。在 7.2.1 节 ProductBasicsDemo 的 Product sameOne = keyboard;

### 和 keyboard = null; 两行打断点，记录：（1）刚执行完 new Product() 时 Variables 面板中各字段的值； （2） keyboard 和 sameOne 显示的对象编号；（3）用 Evaluate Expression 计算 keyboard == sameOne 的

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

结果；（4） `keyboard = null` 执行后两个变量的显示。最后用一两句话说明你看到的现象与本章内存图的对 应关系。

**练习 7-19**　用 `javap` 查看编译器替你生成了什么。编译下面的 `Coupon.java` ，执行 `javap -p -c Coupon` 和 `javap -p NoConstructor` ，回答：（1）实例变量 `amount = 10` 的赋值和实例代码块出现在哪个方法里？ （2）静态代码块变成了什么？（3） `NoConstructor` 没有写构造器，为什么 `javap` 能看到一个构造器？

`Coupon.java` **Java** `public` `class` `Coupon` {

```
    static int count = 0;    int amount = 10;
    static {
        System.out.println("static block");
    }    {
        System.out.println("instance block");    }
    Coupon() {
        System.out.println("constructor");
    }}
class NoConstructor {    String name;
}
```

**练习 7-20**　把 7.10 节和迷你项目的代码整理成 `entity` 、 `common` 、 `cart` 三个包，用命令行 `javac -d` 编 译并运行。为每个类和每个成员写一句“为什么选择这个访问修饰符”。最后做一个实验：把 `CartItem` 的构 造器临时改成 public，在其他包中执行 `new CartItem(keyboard, 1000)` ，观察结果；再思考：如果给 `Cart` 增加一个 public 的 `addItem(CartItem item)` 方法，会绕过哪些规则？

### 7.12 迷你项目：购物车

### 7.12.1 需求与功能清单

为 MiniMall 实现一个内存版购物车：用户可以把商品加入购物车、修改数量、删除商品、查看总价。核心要 求是**良好封装**：任何外部代码都无法让购物车进入非法状态。

| **功能** | **方法** | **业务规则** |
| --- | --- | --- |
| 加入商品 | `add(Product, int)` | 商品有 id 且在售；数量至少为 1；同一商品合并数量 |
| 修改数量 | `updateQuantity(Long, int)` | 数量为 1～99，且不超过库存 |
| 删除商品 | `remove(Long)` | 购物车中没有该商品时返回 `false` |
| 计算总价 | `getTotalPrice()` | `BigDecimal` ，保留两位小数 |
| 统计件数 | `getTotalQuantity()` | 各条目数量之和 |
| 查看条目 | `getItems()` | 只读，不能绕过 `Cart` 修改 |

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

| **功能** | **方法** | **业务规则** |
| --- | --- | --- |
| 容量上限 | 常量 | 最多 20 种商品，单个商品最多 99 件 |

### 7.12.2 技术要求

- 复用 7.10 节的 `Product` 和 `MoneyUtils` ；新建 `cart` 包，包含 `CartItem` （某个商品 + 数量）和 `Cart`

### （某个用户的购物车）。

- 金额一律使用 `BigDecimal` ；所有字段 private；上限值用 `public static final` 常量。
- `CartItem` 的构造器和修改数量的方法设为包私有，只有 `Cart` 能调用。
- 不使用任何可变的静态变量。

### 7.12.3 实现步骤提示

1. 先写 `CartItem` ：持有 `final Product product` 和 `int quantity` 。把“数量为 1～99 且不超过库存”的 校验写成一个私有静态方法，构造器和 `changeQuantity` 都调用它。
2. 再写 `Cart` ：用 `ArrayList<CartItem>` 保存条目，写一个私有的 `findItem(Long productId)` 做线性查找 （第 5 章）。
3. `add` 方法按下图的顺序校验，任何一步失败都抛出异常，购物车保持原样。
4. `getItems()` 返回 `Collections.unmodifiableList(items)` 。
5. 最后写 `CartApp` ，覆盖正常流程和各种失败情况。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### cart.add(product, quantity)

### 检查商品：非空、有 id、在售

### 通过

### 检查数量：至少为 1

### 通过

| 不通过 按 productId 查找已有条目 |  |
| --- | --- |
| 不通过 已存在 | 不存在 |
| 合并数量 | 检查种类上限 20 |
| CartItem 校验数量与库存 | new CartItem 并加入列表 |
| 超出上限或库存 | 超出上限或库存 |

### 抛出异常 购物车保持不变

## 7.12.4 参考实现

### Product 与 MoneyUtils 使用 7.10 节的完整代码，放在 entity 和 common 包中。

**src/com/example/minimall/cart/CartItem.java** **Java**

package com.example.minimall.cart;

import com.example.minimall.common.MoneyUtils; import com.example.minimall.entity.Product;

| import |  java.math.BigDecimal; |
| --- | --- |
| import |  java.util.Objects; |
| _/\*\*_  | _购物车中的一行：某个商品 + 购买数量。 \*/_ |
| public class | CartItem { |
| private | final Product product; _// 引用商品对象：价格变化会实时反映到购物车_ |
| private | int quantity; |

 _// 包私有构造器：只有同包的 Cart 能创建 CartItem_

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 CartItem(Product product, int quantity) { this.product = Objects.requireNonNull(product, "product 不能为空"); this.quantity = checkQuantity(product, quantity); }

 _// 包私有：外部只能通过 Cart 修改数量，从而保证每次修改都经过校验_ void changeQuantity(int newQuantity) {

 this.quantity = checkQuantity(product, newQuantity); }

 public Long getProductId() { return product.getId();

 }

 public String getProductName() { return product.getName();

 }

 public BigDecimal getUnitPrice() { return product.getPrice();

 }

 public int getQuantity() { return quantity;

 }

 _/\*\* 小计 = 当前单价 × 数量。 \*/_ public BigDecimal getSubtotal() {

 return MoneyUtils.multiply(product.getPrice(), quantity); }

 @Override public String toString() {

 return getProductName() + " ¥" + getUnitPrice() + " × " + quantity + " = ¥" + getSubtotal();

 }

 _// 数量规则只写一处：1~99 件，且不能超过当前库存_ private static int checkQuantity(Product product, int quantity) { if (quantity \< 1 \|\| quantity \> Cart.MAX\_QUANTITY\_PER\_ITEM) { throw new IllegalArgumentException("购买数量必须在 1~" + Cart.MAX\_QUANTITY\_PER\_ITEM + " 之间：" + quantity); }

 if (quantity \> product.getStock()) { throw new IllegalStateException("库存不足：" + product.getName() + " 剩余 " + product.getStock() + "，需要 " + quantity); }

 return quantity; }

}

**src/com/example/minimall/cart/Cart.java** **Java**

package com.example.minimall.cart;

import com.example.minimall.common.MoneyUtils; import com.example.minimall.entity.Product;

import java.math.BigDecimal; import java.util.ArrayList;

import java.util.Collections;

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

import java.util.List; import java.util.Objects;

_/\*\* 某个用户的购物车。 \*/_ public class Cart {

 public static final int MAX\_ITEM\_TYPES = 20; _// 最多 20 种商品_ public static final int MAX\_QUANTITY\_PER\_ITEM = 99; _// 单个商品最多 99 件_

 private final Long userId; private final List\<CartItem\> items = new ArrayList\<\>(); _// 第 9 章详解 ArrayList_

 public Cart(Long userId) { this.userId = Objects.requireNonNull(userId, "userId 不能为空"); }

 _/\*\* 加入购物车；同一商品再次加入时合并数量。 \*/_ public void add(Product product, int quantity) {

 Objects.requireNonNull(product, "product 不能为空"); if (product.getId() == null) {

 throw new IllegalArgumentException("商品还没有 id：" + product.getName()); }

 if (!product.isOnSale()) { throw new IllegalStateException("商品已下架：" + product.getName()); }

 if (quantity \< 1) { throw new IllegalArgumentException("加购数量必须大于 0：" + quantity); }

 CartItem existing = findItem(product.getId()); if (existing != null) {

 existing.changeQuantity(existing.getQuantity() + quantity); return;

 } if (items.size() \>= MAX\_ITEM\_TYPES) {

 throw new IllegalStateException("购物车最多放 " + MAX\_ITEM\_TYPES + " 种商品"); }

 items.add(new CartItem(product, quantity)); }

 _/\*\* 把某个商品的数量直接改成 newQuantity。 \*/_ public void updateQuantity(Long productId, int newQuantity) { CartItem item = findItem(productId);

 if (item == null) { throw new IllegalArgumentException("购物车中没有该商品：" + productId); }

 item.changeQuantity(newQuantity); }

 _/\*\* 删除商品；购物车里没有该商品时返回 false。 \*/_ public boolean remove(Long productId) {

 CartItem item = findItem(productId); if (item == null) {

 return false; }

 items.remove(item);

|  | return |  |  | true; |
| --- | --- | --- | --- | --- |
|  } |  |  |  |  |
| public |  | void |  | clear() { |

 items.clear(); }

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 public BigDecimal getTotalPrice() { BigDecimal total = BigDecimal.ZERO; for (CartItem item : items) { total = total.add(item.getSubtotal()); }

 return MoneyUtils.normalize(total); }

 public int getTotalQuantity() { int total = 0;

 for (CartItem item : items) { total += item.getQuantity(); }

 return total; }

 _/\*\* 返回只读视图：调用方可以遍历，但不能绕过 Cart 增删元素。 \*/_ public List\<CartItem\> getItems() { return Collections.unmodifiableList(items); }

 public boolean isEmpty() { return items.isEmpty();

 }

 public Long getUserId() { return userId;

 }

 private CartItem findItem(Long productId) { for (CartItem item : items) { if (item.getProductId().equals(productId)) { return item;

 } }

 return null; }

}

**src/com/example/minimall/CartApp.java** **Java**

package com.example.minimall;

import com.example.minimall.cart.Cart; import com.example.minimall.cart.CartItem; import com.example.minimall.entity.Product;

import java.math.BigDecimal;

public class CartApp { public static void main(String\[\] args) { Product keyboard = newProduct(1L, "机械键盘", "299.00", 10); Product mouse = newProduct(2L, "无线鼠标", "99.50", 3); Product monitor = newProduct(3L, "27 寸显示器", "1299.00", 5); monitor.takeOffSale();

 Cart cart = new Cart(1001L); cart.add(keyboard, 2);

 cart.add(mouse, 1); cart.add(keyboard, 1); _// 再次加入键盘：合并为 3 件_ print("加购之后", cart);

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 try { cart.add(mouse, 5); _// 1 + 5 = 6 件，超过库存 3_ } catch (IllegalStateException e) {

 System.out.println("鼠标再加 5 件失败：" + e.getMessage()); }

 try { cart.add(monitor, 1);

 } catch (IllegalStateException e) { System.out.println("加入显示器失败：" + e.getMessage()); }

 try { cart.updateQuantity(2L, 0);

 } catch (IllegalArgumentException e) { System.out.println("数量改为 0 失败：" + e.getMessage()); }

 cart.updateQuantity(2L, 3); print("鼠标改为 3 件", cart);

 keyboard.changePrice(new BigDecimal("279.00")); _// 商家降价_ print("键盘降价到 279.00 之后", cart);

 System.out.println("删除键盘：" + cart.remove(1L)); System.out.println("再删一次：" + cart.remove(1L)); try {

 cart.getItems().clear(); _// 想绕过 Cart 直接清空_ } catch (UnsupportedOperationException e) {

 System.out.println("直接修改 getItems() 失败：" + e); }

 print("最终", cart); }

 private static Product newProduct(Long id, String name, String price, int stock) { Product product = new Product(10L, name, new BigDecimal(price), stock); product.setId(id); _// 模拟从数据库查出的商品_ return product;

 }

 private static void print(String title, Cart cart) { System.out.println("== " + title + "：共 " + cart.getItems().size() + " 种、" + cart.getTotalQuantity() + " 件");

 int lineNo = 1; for (CartItem item : cart.getItems()) {

 System.out.println(" \[" + lineNo + "\] " + item); lineNo++;

 } System.out.println(" 合计：¥" + cart.getTotalPrice()); }

}

### 编译与运行（PowerShell 写法见 7.5.1）：

**Shell**

javac -encoding UTF-8 -d out $(find src -name "\*.java") java -cp out com.example.minimall.CartApp

### 运行结果：

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一） ` ==  `加购之后：共`  2  `种、` 4  `件

`   [1]  `机械键盘`  ¥299.00 × 3 = ¥897.00 ` `   [2]  `无线鼠标`  ¥99.50 × 1 = ¥99.50 `

 合计：`¥996.50` 鼠标再加`  5  `件失败：库存不足：无线鼠标 剩余`  3 `，需要`  6 `

加入显示器失败：商品已下架：` 27  `寸显示器 数量改为`  0  `失败：购买数量必须在`  1~99  `之间：`0`

` ==  `鼠标改为`  3  `件：共`  2  `种、` 6  `件 `   [1]  `机械键盘`  ¥299.00 × 3 = ¥897.00 `

`   [2]  `无线鼠标`  ¥99.50 × 3 = ¥298.50 ` 合计：`¥1195.50`

` ==  `键盘降价到`  279.00  `之后：共`  2  `种、` 6  `件 `   [1]  `机械键盘`  ¥279.00 × 3 = ¥837.00 `

`   [2]  `无线鼠标`  ¥99.50 × 3 = ¥298.50 ` 合计：`¥1135.50`

删除键盘：`true` 再删一次：`false`

直接修改`  getItems()  `失败：`java.lang.UnsupportedOperationException` ` ==  `最终：共`  1  `种、` 3  `件

`   [1]  `无线鼠标`  ¥99.50 × 3 = ¥298.50 ` 合计：`¥298.50`

几处关键设计：

- **校验分工**： `CartItem` 守护“单个条目”的规则（数量范围、库存）， `Cart` 守护“整个购物车”的规则 （商品状态、合并、种类上限）。规则放在拥有相关数据的对象里，这就是封装。
- **引用而非快照**： `CartItem` 持有 `Product` 的引用，商家降价后购物车自动按新价格计算，这是 7.2.3“多 个引用指向同一对象”的正面用法。订单明细则恰好相反，必须保存下单时的快照（练习 7-12）。
- **只读视图**： `getItems()` 让调用方能遍历展示，却无法绕过 `Cart` 增删元素。
- **购物车不锁库存**：加购时的库存校验只是提前提示，真正扣减库存发生在下单时，并且要在数据库中保证 并发安全（第 23 章事务与锁、第 45 章 Redis）。

### 7.12.5 验收标准

1. 运行 `CartApp` 的输出与参考结果一致：合并数量、库存不足、商品下架、数量非法、降价后重算、删除、 只读视图七种情况都被覆盖。
2. `cart` 包之外的代码无法创建 `CartItem` 、无法修改条目数量、无法通过 `getItems()` 增删元素（可以自己 写代码验证编译错误或运行时异常）。
3. 所有金额都是 `BigDecimal` ，并保留两位小数。
4. 代码中没有 public 字段，没有可变的 static 字段，用 `javac -Xlint:all` 编译没有警告。
5. 你能说出每一个 public 方法维护了哪一条业务规则。

### 7.12.6 扩展挑战

1. **勾选结算**：给 `CartItem` 增加 `selected` 状态， `getSelectedTotalPrice()` 只计算勾选的商品。
2. **满减优惠**：接入练习 7-13 的 `CouponTemplate` ，计算优惠后的应付金额。
3. **生成订单快照**：实现 `Cart.checkout()` ，为勾选的条目生成练习 7-12 中的 `OrderItem` 列表，并从购物车 移除它们。
4. **更快的查找**：学完第 9 章后，改用 `LinkedHashMap<Long, CartItem>` 实现按 `productId` 的常数时间查 找，同时保持加入顺序。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

5. **思考题**：多个线程同时操作同一个购物车会发生什么（第 16 章）？购物车数据存放在 Redis 中时， `Cart` 对象的职责会怎样变化（第 45 章）？

### 7.13 面试题

### 初级 Beginner

**Q1. 面向对象的三大特性是什么？请结合后端代码说明。**

**参考答案：** 封装、继承、多态。封装是把数据和操作数据的方法放在一起，隐藏内部状态，只通过方法访 问，例如 `Product` 的 `price` 是 private 的，只能通过带校验的 `changePrice` 修改。继承是子类在父类基础 上复用和扩展。多态是同一个方法调用在运行时根据对象的实际类型执行不同实现，例如 `PaymentService` 有 支付宝、微信等多种实现，它是 Spring 依赖注入的基础（第 8、28 章）。有的说法还会加上“抽象”。 **考察点：** 能否用真实例子说明，而不是背定义；是否理解封装的核心是保护不变式，而不是“给字段加 getter 和 setter”。

**Q2. 类和对象有什么区别？** `Product p = new Product();` **在内存中做了什么？**

**参考答案：** 类是对一类事物的描述，规定对象有哪些字段和方法；对象是类在运行时创建的实例。执行这行 代码时：如果 `Product` 还没有初始化，先加载并初始化这个类；然后在堆上分配内存，把字段置为默认值， 执行字段初始值、实例代码块和构造器；最后返回对象的引用，存入栈中的局部变量 `p` 。 `p` 保存的是引用， 不是对象本身。

**考察点：** 栈与堆的基本概念；引用变量与对象的区别；对象创建步骤的大致顺序。

**Q3. 构造器有什么特点？构造器能被重写吗？能被重载吗？**

**参考答案：** 构造器与类同名、没有返回类型、在 `new` 时执行。类中没有声明任何构造器时，编译器生成默认 的无参构造器；一旦声明了构造器，就不再生成。构造器不能被重写，因为它不会被子类继承；但可以重载， 并可通过 `this(...)` 调用本类的另一个构造器（JDK 21 中必须是第一条语句）。构造器可以是 private 的， 用于工具类和单例。

**考察点：** 默认构造器何时消失；重写与重载的区别； `this(...)` 的规则。

**Q4. Java 的四种访问修饰符分别能在哪些范围访问？**

**参考答案：** private 只能在本类中访问；默认（不写）可以在同一个包中访问；protected 在默认的基础上，

再加上不同包的子类（通过继承）；public 在任何地方都能访问。顶层类只能用 public 或默认。实践原则是 最小可见性：字段一律 private，方法从最小的可见性开始，按需放宽。

**考察点：** 是否知道 protected 的范围比默认更大；能否说出选择访问级别的原则。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 中级 Intermediate

**Q5. static 变量和实例变量有什么区别？静态方法为什么不能访问实例成员？** **参考答案：** 静态变量属于类，只有一份，在类初始化时初始化，通过“类名.变量”访问；实例变量属于对 象，每个对象一份，每次 `new` 时初始化。实例方法调用时隐含一个指向当前对象的 `this` ，静态方法通过类 调用，没有当前对象，也就没有 `this` ，因此无法确定要访问哪个对象的实例成员。需要注意，静态变量被所 有线程共享，在 Web 应用中保存可变数据会带来线程安全和数据串号问题。

**考察点：** 是否理解 `this` 的本质；能否联系到并发场景下静态变量的风险。

**Q6. 说说类的初始化顺序。静态代码块什么时候执行？** **参考答案：** 类在第一次被主动使用时初始化，例如 `new` 对象、调用静态方法、读写非编译期常量的静态变 量、 `Class.forName` ；声明变量、创建数组、读取编译期常量不会触发。初始化时按书写顺序执行静态变量赋 值和静态代码块，只执行一次。之后每次 `new` ，按书写顺序执行实例变量赋值和实例代码块，再执行构造器 体。有继承时的完整顺序是：父类静态部分、子类静态部分、父类实例初始化与构造器、子类实例初始化与构 造器，静态部分只在第一次时执行。

**考察点：** 是否亲手验证过，而不是死记；是否知道编译期常量不会触发初始化；能否联系静态初始化失败后 的 `NoClassDefFoundError` 。

**Q7. final、finally、finalize 有什么区别？** **参考答案：** `final` 是修饰符：修饰变量表示只能赋值一次，修饰方法表示不能被重写，修饰类表示不能被继 承。 `finally` 是异常处理中的语句块，无论是否发生异常都会执行，常用于释放资源。 `finalize` 是 `Object` 的方法，原本在对象被回收前调用，但执行时机不确定、问题很多，JDK 9 起被弃用，JDK 18 起被标记为将 要移除，资源释放应使用 try-with-resources。

**考察点：** 概念区分；是否了解 `finalize` 已被弃用及替代方案。

**Q8. final 修饰的引用变量，对象内容能改吗？如何设计一个不可变类？** **参考答案：** 能改。 `final` 只锁住引用本身，引用不能再指向别的对象，但对象的非 final 字段仍可修改， `final List` 也仍可增删元素。设计不可变类：所有字段 `private final` ；不提供修改方法，“修改”时返回 新对象；类声明为 `final` ；可变字段在构造器中做防御性复制，getter 不暴露内部可变对象。 `String` 和 MiniMall 中的 `ShippingAddress` 都是例子，第 8 章的 record 可以更简洁地实现。

**考察点：** 是否区分“引用不可变”和“对象不可变”；是否知道防御性复制。

**Q9. String 为什么被设计成 final？** **参考答案：** 一是安全：String 用于表示类名、文件路径、连接地址、用户名密码等，如果能被继承，恶意子 类可以在通过安全检查后改变行为。二是保证不可变：不可变性是常量池复用、hashCode 缓存、线程安全的 前提，final 防止子类添加可变状态或改写方法。三是行为可预期：HashMap 等可以放心地依赖 String 的 `equals` 和 `hashCode` 。可以补充：不可变不一定需要 final，例如 `BigDecimal` 不可变但不是 final 类。 **考察点：** 能否把 final 与不可变性、安全性联系起来；能说出 BigDecimal 的反例是加分项。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 实践 Practical

**Q10. 你会怎样写一个工具类？为什么要把构造器设为私有？** **参考答案：** 类声明为 `final` ；提供私有构造器，并在其中抛出 `AssertionError` ；所有方法为 `public` `static` ，只依赖参数、不保存状态；常量用 `static final` 。私有构造器的原因是工具类只是一组函数，创建 它的对象没有意义，还可能误导调用方，私有构造器在编译期就禁止了 `new` 。另外，如果一段逻辑依赖其他 组件或配置（发短信、调外部接口），就不应写成静态工具类，而应写成 Spring Bean，以便注入依赖和测 试。

**考察点：** 工具类的标准写法；能否判断“什么时候不该用静态工具类”。

**Q11. 实体类的每个字段都要提供 getter 和 setter 吗？你会怎样设计 Product 的价格和库存修改？** **参考答案：** 不需要。getter 按需提供，setter 会让 private 形同虚设，尤其是 `id` 、 `status` 、 `createdAt` 这 类不该随意修改的字段。价格修改设计为 `changePrice(BigDecimal)` ，校验非空、非负、最多两位小数、不超 过数据库字段上限；库存修改设计为 `decreaseStock(int)` 和 `increaseStock(int)` ，校验数量为正、库存充 足。这样规则只写一处，也表达了业务意图。为了兼容框架，可以保留无参构造器，必要的 setter 中也要做 校验。

**考察点：** 是否理解“贫血的 getter/setter”与封装的冲突；能否给出兼顾框架约定的务实方案。

**Q12. 为什么 Spring 推荐构造器注入并把依赖声明为 final？能在静态字段上用 @Autowired 吗？** **参考答案：** 构造器注入让依赖在对象创建时一次给全，配合 `final` ，编译器保证每个构造器都给依赖赋值， 对象不会处于“依赖未注入”的半成品状态，运行中也不能被替换；依赖关系一目了然，单元测试时可以直接 `new` 并传入测试替身。静态字段不能注入：Spring 对 `@Autowired` 静态字段只记录一条 INFO 日志并忽略， 字段保持 `null` ，调用时抛出 NPE。而且静态字段是全局共享的，脱离了容器对 Bean 生命周期的管理。 **考察点：** 对构造器注入优势的理解；是否知道静态字段注入不生效的真实表现。

### 场景 Scenario

**Q13. 线上偶发：用户 A 下单后，订单详情中出现了用户 B 的收货信息。排查发现 OrderService 中有** `private static User currentUser` **。请分析原因并给出修复方案。**

**参考答案：** Tomcat 用多个线程并发处理请求， `OrderService` 是单例，静态变量 `currentUser` 被所有线程共 享。请求 A 写入 `currentUser = A` 后还在处理中，请求 B 把它覆盖成 B，A 后续读取到的就是 B，于是订单 与收货信息串号。它只在并发时出现，所以表现为偶发。修复：删除这个静态变量，用户信息通过方法参数传 递，或从请求上下文获取（Spring Security 的 `SecurityContextHolder` 基于 `ThreadLocal` ，第 40 章）；复 查所有 Bean 中的可变成员变量和静态变量；补充并发测试。还要评估数据泄露的影响范围，按公司流程处理 安全事件。

**考察点：** 能否把“单例 + 多线程 + 共享可变状态”串起来；修复是否从根上消除共享状态；是否有事故处理 意识。

**Q14. 服务上线后，第一次调用支付接口报 ExceptionInInitializerError，之后每次都报** **NoClassDefFoundError: Could not initialize class PaymentClient，但 jar 包中明明有这个类。怎样排**

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

**查？** **参考答案：** `Could not initialize class` 说明类之前初始化失败过，而不是类文件缺失。应在日志中找到第 一次出现的 `ExceptionInInitializerError` ，看它的 `Caused by` （JDK 21 中第二个异常的 cause 也带有最初 的原因），堆栈中 `<clinit>` 指出失败发生在静态初始化中。常见根因是静态变量初始化或静态代码块依赖的 配置、环境变量、文件、网络资源不可用。类初始化失败在运行时无法恢复，需要修正配置后重启。长期方案 是不在静态初始化中做可能失败的操作，改用 Spring 的配置注入，让缺失配置在启动阶段就暴露。 **考察点：** 能否区分“类找不到”和“类初始化失败”；是否会顺着 cause 找根因；是否理解静态初始化只执 行一次的后果。

**Q15. 运营后台的“复制商品”功能：复制出新商品并修改价格后，原商品的价格也变了。可能是什么原因？** **如果商品中有** `List<String> tags` **字段，复制时要注意什么？**

**参考答案：** 最可能的原因是代码写成了 `Product copy = original;` ，只复制了引用，两个变量指向同一个对 象。修复方法是创建新对象并复制字段，例如编写复制构造器 `Product(Product source)` 。 `String` 、 `BigDecimal` 这类不可变字段直接复制引用是安全的； `tags` 这种可变集合必须复制一份新列表（ `new` `ArrayList<>(source.tags)` 或 `List.copyOf` ），否则两个商品会共享同一个标签列表，修改一方会影响另一 方，这就是浅拷贝与深拷贝的区别。此外，新商品的 `id` 应置为 `null` ，由数据库重新生成。 **考察点：** 是否理解引用赋值；能否区分浅拷贝与深拷贝；是否考虑到 id 等业务细节。

**Q16. 公共模块把常量** `MAX_QUANTITY` **从 99 改成 200 并发布了新 jar，订单服务替换了依赖，但线上仍然限** **制 99 件。可能是什么原因？**

**参考答案：** `public static final int MAX_QUANTITY = 99` 是编译期常量，编译订单服务时，99 已经被内联 进订单服务自己的 `.class` 文件中，运行时并不读取公共模块的字段。如果只替换了 jar 而没有重新编译订单 服务（或者增量编译没有重新编译引用它的类），就仍然是 99。解决：完整重新构建订单服务（ `mvn clean` `package` ）；对可能变化的值，不要用编译期常量，改为配置项，或者通过方法获取。

**考察点：** 是否了解常量内联；能否从“改了不生效”的现象联想到编译期行为。

### 7.14 本章小结

- **面向对象**把相关的数据和规则组织进对象，解决了“平行数组”式代码的数据错位和规则分散问题。三大 特性是封装、继承、多态，本章聚焦封装。
- **类与对象**：类是模板，对象是实例。引用变量保存的是对象的引用，对象位于堆中；赋值复制的是引用， 多个引用可以指向同一个对象； `==` 比较的是引用；对 `null` 引用调用方法会抛出 NPE。
- **构造器**负责创建时的初始化与校验。声明了任何构造器后，编译器不再生成默认构造器；构造器可以重 载，用 `this(...)` 委托给主构造器； `this` 指向当前对象，用来区分同名的字段与参数。
- **封装**：字段 private，修改通过带校验的业务方法，维护对象的不变式；不要无脑生成 setter；不要让 getter 泄露内部可变对象；值对象和快照优先设计成不可变的。
- **包与访问修饰符**：包是命名空间和访问边界；访问级别从小到大为 private、默认、protected、public； 遵循最小可见性原则。

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

- **static** 成员属于类，只有一份。静态方法没有 `this` 。静态部分在类第一次被主动使用时按书写顺序初始 化一次，失败后该类不可再用。Spring Bean 中避免可变静态状态，static 只用于常量、日志对象和无状 态工具方法。
- **final**：变量只能赋值一次，方法不能重写，类不能继承。final 引用不等于不可变对象；编译期常量会被

内联；构造器注入的依赖用 `private final` ；Spring 代理的类和方法不要设为 final。

- **Object** 提供 `toString` 、 `equals` 、 `hashCode` ： `toString` 方便日志排查但不能输出敏感信息；重写 `equals` 必须同时重写 `hashCode` 。
- **对象生命周期**：创建、使用、不可达、被 GC 回收；被静态集合长期引用的对象永远不会被回收。

**知识连接** **本章知识将在哪里继续使用**

- 第 8 章：继承、多态、接口、枚举（ `OrderStatus` 、 `UserStatus` ）与 record，会替换本章的字符串

常量并简化不可变类。

- 第 9 章： `equals` / `hashCode` 契约与 HashMap 原理；集合的不可变视图。
- 第 15、16 章：JVM 内存、类加载、GC 与内存泄漏；线程安全、 `ThreadLocal` 、final 字段的内存

语义。

- 第 28、29、39 章：构造器注入、单例 Bean、CGLIB 代理与 final 的冲突、事务失效排查。
- 第 32、33、34 章：分层包结构、MyBatis 实体映射、接口层参数校验。

### 7.15 掌握检查清单（Mastery Checklist）

我能不看资料画出 `new` 一个对象后的栈与堆内存图，并解释引用变量里保存的是什么。

我能判断一段代码中哪些变量指向同一个对象，并预测修改字段、重新赋值引用、传参后的结果。

我能读懂“有帮助的空指针信息”，在 5 分钟内定位一个 NPE 的根因。

我能写出带构造器重载和 `this(...)` 委托的类，并解释默认构造器在什么情况下会消失。

我能为一个实体类设计 private 字段和带校验的业务方法，说出它维护了哪些不变式。

我能设计一个不可变类，并指出 getter 泄露可变集合的问题及两种修复方式。

我能默写四种访问修饰符的对照表，并为一个类的每个成员说出选择该访问级别的理由。

我能用命令行编译、运行带包结构的多文件程序。

我能写出程序验证类的初始化顺序，并说出哪些操作会、哪些不会触发类初始化。

我能排查 `ExceptionInInitializerError` 与 `Could not initialize class` 组合出现的问题。

我能解释为什么 Spring 单例 Bean 中不能保存可变的静态状态，并给出正确的替代方案。

我能区分 final 引用与不可变对象，解释常量内联的后果，以及 Spring 代理类为什么不应声明为 final。

我能为一个值对象正确重写 `toString` 、 `equals` 和 `hashCode` ，并保证 `toString` 不输出敏感信息。

### 7.16 练习答案与解析

**练习 7-1 解答**　类是对一类事物的描述，规定了对象有哪些字段和方法，本身不占用对象的存储空间；对象 是类在运行时通过 `new` 创建的实例，位于堆中。一个类可以创建任意多个对象，只受内存限制： `new`

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

`Product(...)` 三次就得到三个互相独立的商品。每个对象有自己的一份实例字段，修改一个对象的字段不会 影响其他对象。两种例外要特别小心：两个引用指向的其实是同一个对象（7.2.3），或者修改的是所有对象 共享的静态变量（7.6.1）。

**练习 7-2 解答**　字段 private 的目的是让对象自己维护不变式，并隐藏内部实现。字段为 public 时的典型问 题：

1. 任何代码都能写入非法值，例如 `product.price = new BigDecimal("-50")` 导致订单金额为负（7.4.1）。
2. 状态可以绕过业务流程被直接修改，例如 `order.status = "PAID"` ，既没有校验当前状态，也没有记录支 付时间。
3. 字段成了对外契约：想把价格的类型或表示方式改掉时，所有直接访问字段的代码都要跟着改。
4. 无法在修改时附加逻辑，例如校验、记录日志、更新修改时间。 封装后，字段 private，修改只能通过 `changePrice` 、 `decreaseStock` 、 `pay` 等方法，校验集中在一处；内部 表示可以自由调整，不影响调用方。

**练习 7-3 解答**　静态变量每个类只有一份（准确地说，是被一个类加载器加载的一个类一份），在类第一次 被主动使用、进行类初始化时初始化，只初始化一次；实例变量每个对象一份，每次 `new` 时分配内存并初始 化。静态方法通过类调用，调用时不存在“当前对象”，没有隐藏参数 `this` ；而实例成员必须属于某个具体 对象，所以静态方法中既不能直接访问实例成员，也不能使用 `this` （7.3.4、7.6.2）。

**练习 7-4 解答**　错误。 `final` 只保证引用变量不能再指向别的对象，对象内容是否可变，取决于对象所属的 类。7.7.2 中， `final Product product` 仍可修改 `price` ， `final List<String> tags` 仍可添加元素。要让对 象真正不可变，需要：所有字段 `private final` ；不提供任何修改字段的方法，需要“修改”时返回新对 象；类声明为 `final` ，防止子类加入可变状态；引用可变对象的字段要在构造器中做防御性复制，getter 不 暴露内部可变对象（7.4.5）。

**练习 7-5 解答**　从小到大：private、默认、protected、public。protected 的范围比默认更大：它包含同 一个包中的所有类，还包括其他包中的子类。顶层类只能使用 public 或默认，写成 `private class` 会得到编 译错误“此处不允许使用修饰符private”（英文为 `modifier private not allowed here` ）。 **练习 7-6 解答**　运行结果：

键盘`  7 ` 键盘`  7 `

显示器`  7 `

`b = a` 只复制了引用， `a` 、 `b` 指向同一个对象， `b.stock = 8` 后这个对象的库存为 8。调用 `change(a)` 时， 参数 `p` 是引用的副本： `p.stock = p.stock - 1` 修改的是共享对象，库存变为 7；随后 `p` 指向一个新的“鼠 标”对象，之后的修改只影响新对象。所以前两行都是“键盘 7”。 `reset(b)` 中 `p.name = "`显示器" 修改的 仍是共享对象， `p = null` 只影响副本，于是第三行是“显示器 7”。 `change(a)` 执行到最后一行时：

`   main    `栈帧`:  a ref ---+` `                 b ref ---+---> [Product] name= `键盘`, stock=7`

`   change  `栈帧`:  p ref -------> [Product] name=`鼠标`, stock=0`（新对象，方法结束后不可达）

**练习 7-7 解答**　运行结果：

```
A
B count=0
C amount=10
```

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

D this.amount=10 amount=50 E count=1

C amount=10 D this.amount=10 amount=20

E count=2

“A”最先输出，因为 Coupon 直到第一次 new 才初始化；静态代码块只在第一次输出“B count=0”。每次 创建对象时，先执行字段初始值 amount = 10 和实例代码块（C），再执行构造器体（D、E）。在构造器 中， this.amount 是已经被初始化为 10 的字段， amount 是参数； count 是静态变量，两个对象共享，所以 依次变为 1、2。

### 练习 7-8 解答　运行结果：

2 1 3 100

myVisits 是实例变量， v1 访问 2 次、 v2 访问 1 次； totalVisits 是静态变量，三次访问累加为 3。 v2.totalVisits = 100; 虽然写成了通过对象访问，实际访问的是 Visitor.totalVisits 这唯一的一份，所 以 v1.totalVisits 也是 100。这种写法很有迷惑性，应写成 Visitor.totalVisits ，用 -Xlint:static 编 译时编译器会给出警告。

### 练习 7-9 解答　运行结果：

20 --- Settings 初始化

1 \[热销, 新品\]

PAGE\_SIZE 是编译期常量，值 20 被内联到 Exercise0709 中，读取它不会触发 Settings 初始化，所以 “Settings 初始化”没有出现在 20 之前。 TAGS 的类型是 List ，不是编译期常量，第一次访问它时触发类 初始化，静态代码块执行并加入“热销”，所以长度为 1。 TAGS 虽然是 final ，但引用的 ArrayList 是可 变的， add 照样成功。如果它被设计为常量，应写成 List.of("热销") （7.7.2）。

### 练习 7-10 解答　参考实现：

**CategoryDemo.java** **Java**

public class CategoryDemo { public static void main(String\[\] args) {

 Category digital = new Category("数码"); digital.setId(1L);

 Category keyboard = new Category("键盘", 1L, 10); keyboard.setId(2L);

 System.out.println(digital + "，顶级分类？" + digital.isTopLevel()); System.out.println(keyboard + "，顶级分类？" + keyboard.isTopLevel());

 try { keyboard.moveTo(2L); _// 把自己设为自己的父分类_

 } catch (IllegalArgumentException e) { System.out.println("移动失败：" + e.getMessage());

 } try {

 keyboard.changeSortOrder(-1); } catch (IllegalArgumentException e) {

 System.out.println("排序失败：" + e.getMessage());

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 }

 keyboard.moveTo(null); _// 提升为顶级分类_ System.out.println(keyboard + "，顶级分类？" + keyboard.isTopLevel()); }

}

class Category { private static final int NAME\_MAX\_LENGTH = 50; _// 与 name VARCHAR(50) 一致_

 private Long id; private String name;

 private Long parentId; _// null 表示顶级分类_ private int sortOrder;

 Category(String name) { this(name, null, 0); _// 顶级分类、排序值 0_ }

 Category(String name, Long parentId, int sortOrder) { this.name = requireName(name); this.parentId = parentId;

 this.sortOrder = requireSortOrder(sortOrder); }

 boolean isTopLevel() { return parentId == null;

 }

 void moveTo(Long newParentId) { if (id != null && id.equals(newParentId)) { throw new IllegalArgumentException("分类不能成为自己的父分类：id=" + id); }

 this.parentId = newParentId; }

 void changeSortOrder(int newSortOrder) { this.sortOrder = requireSortOrder(newSortOrder); }

 void setId(Long id) { if (this.id != null) {

 throw new IllegalStateException("id 已存在，不能修改"); }

 this.id = id; }

 _// getId()、getName() 等 getter 写法同 7.10 节，此处省略_

 @Override public String toString() {

 return "Category{id=" + id + ", name=" + name + ", parentId=" + parentId + ", sortOrder=" + sortOrder + "}"; }

| private |  | static String requireName(String name) { |
| --- | --- | --- |
| if |  |  (name == null \|\| name.isBlank()) { |
|  |  | throw new IllegalArgumentException("分类名称不能为空"); |

 } String value = name.strip();

 if (value.length() \> NAME\_MAX\_LENGTH) {

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 throw new IllegalArgumentException( "分类名称不能超过 " + NAME\_MAX\_LENGTH + " 个字符"); }

 return value; }

 private static int requireSortOrder(int sortOrder) { if (sortOrder \< 0) {

 throw new IllegalArgumentException("排序值不能为负数：" + sortOrder); }

 return sortOrder; }

}

### 运行结果：

Category{id=1, name=数码, parentId=null, sortOrder=0}，顶级分类？true Category{id=2, name=键盘, parentId=1, sortOrder=10}，顶级分类？false 移动失败：分类不能成为自己的父分类：id=2

排序失败：排序值不能为负数：-1 Category{id=2, name=键盘, parentId=null, sortOrder=10}，顶级分类？true

要点：单参构造器用 this(...) 委托给主构造器，校验只写一次；校验放在 private static 方法中，构造 器与 changeSortOrder 共用； moveTo 维护了“不能成为自己的父分类”这条规则（更完整的“不能移动到自 己的子孙分类下”需要查询数据库，属于 Service 层的职责）； Long 的比较用 equals 而不是 == （第 6 章 的包装类陷阱）。

### 练习 7-11 解答　参考实现：

**PageUtilsDemo.java** **Java**

public class PageUtilsDemo { public static void main(String\[\] args) {

 System.out.println("offset(1, 10) = " + PageUtils.offset(1, 10)); System.out.println("offset(3, 20) = " + PageUtils.offset(3, 20)); System.out.println("offset(-5, 10) = " + PageUtils.offset(-5, 10)); System.out.println("size(0) = " + PageUtils.normalizeSize(0)); System.out.println("size(500) = " + PageUtils.normalizeSize(500)); System.out.println("pages(0, 10) = " + PageUtils.totalPages(0, 10)); System.out.println("pages(101, 10) = " + PageUtils.totalPages(101, 10)); System.out.println("pages(100, 10) = " + PageUtils.totalPages(100, 10)); }

}

_/\*\* 分页计算工具类（第 5 章的分页公式 + 本章的工具类写法）。 \*/_ final class PageUtils {

 static final int DEFAULT\_PAGE\_SIZE = 10; static final int MAX\_PAGE\_SIZE = 100; _// 防止客户端一次请求 100 万条_

 private PageUtils() { throw new AssertionError("PageUtils 是工具类，不允许创建对象"); }

 static int normalizePage(int page) { return Math.max(page, 1); _// 页码从 1 开始_ }

 static int normalizeSize(int size) { if (size \<= 0) {

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 return DEFAULT\_PAGE\_SIZE; }

 return Math.min(size, MAX\_PAGE\_SIZE); }

 static long offset(int page, int size) { return (long) (normalizePage(page) - 1) \* normalizeSize(size); }

 static int totalPages(long total, int size) { int pageSize = normalizeSize(size);

 return (int) ((total + pageSize - 1) / pageSize); }

}

### 运行结果：

offset(1, 10) = 0 offset(3, 20) = 40

offset(-5, 10) = 0 size(0) = 10

size(500) = 100 pages(0, 10) = 0

pages(101, 10) = 11 pages(100, 10) = 10

要点： final 类加私有构造器是工具类的标准写法； MAX\_PAGE\_SIZE 防止客户端一次查询过多数据拖垮数据 库； offset 先把 int 转成 long 再相乘，避免页码很大时整数溢出（第 4 章）；对非法输入“纠正”还是 “报错”是一个设计选择，关键是写进接口文档：MiniMall 的接口对越界的 page 、 size 采用本题这样的纠 正，对无法猜测意图的参数（例如不在白名单中的排序字段）才返回 400（第 27 章 27.7.6 节）。 **练习 7-12 解答**　参考实现：

**OrderItemSnapshotDemo.java** **Java**

import java.math.BigDecimal;

public class OrderItemSnapshotDemo { public static void main(String\[\] args) {

 Product keyboard = new Product(1L, "机械键盘", new BigDecimal("299.00")); OrderItem item = OrderItem.snapshotOf(keyboard, 2); _// 下单：拍一张“快照”_

 keyboard.changePrice(new BigDecimal("259.00")); _// 下单之后商品降价、改名_ keyboard.rename("机械键盘（新款）");

 System.out.println("商品现在：" + keyboard.getName() + " ¥" + keyboard.getPrice());

 System.out.println("订单明细：" + item); }

}

| _/\*\*_  | _订单明细：不可变的“下单时快照”。 \*/_ |
| --- | --- |
| final class | OrderItem { |
| private | final Long productId; |
| private | final String productName; _// 下单时的商品名_ |
| private | final BigDecimal unitPrice; _// 下单时的单价_ |
| private | final int quantity; |
| private | OrderItem(Long productId, String productName, BigDecimal unitPrice, |

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 int quantity) { this.productId = productId; this.productName = productName; this.unitPrice = unitPrice; this.quantity = quantity; }

 _/\*\* 静态工厂方法：从商品当前状态创建快照。 \*/_ static OrderItem snapshotOf(Product product, int quantity) { if (quantity \< 1) {

 throw new IllegalArgumentException("购买数量必须大于 0：" + quantity); }

 _// String 与 BigDecimal 本身不可变，直接复制引用就是安全的快照_ return new OrderItem(product.getId(), product.getName(), product.getPrice(), quantity);

 }

 BigDecimal getSubtotal() { return unitPrice.multiply(BigDecimal.valueOf(quantity)); }

 Long getProductId() { return productId;

 }

 @Override public String toString() {

 return productName + " ¥" + unitPrice + " × " + quantity + " = ¥" + getSubtotal(); }

}

class Product { private final Long id;

 private String name; private BigDecimal price;

 Product(Long id, String name, BigDecimal price) { this.id = id;

 this.name = name; this.price = price;

 }

 void changePrice(BigDecimal newPrice) { this.price = newPrice;

 }

 void rename(String newName) { this.name = newName;

 }

 Long getId() { return id;

 }

 String getName() { return name;

 }

 BigDecimal getPrice() { return price;

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 } }

### 运行结果：

商品现在：机械键盘（新款） ¥259.00 订单明细：机械键盘 ¥299.00 × 2 = ¥598.00

### 要点：构造器私有，外部只能通过名字清楚的静态工厂方法创建； OrderItem 保存的是下单时商品名和单价

### 的副本，所以商品改价、改名都不影响订单明细，这正是 order\_items 表中 product\_name 、 unit\_price 两 列存在的原因。对比迷你项目中的 CartItem ：购物车引用商品对象，显示的是最新价格。 练习 7-13 解答　参考实现：

**CouponDemo.java** **Java**

import java.math.BigDecimal;

public class CouponDemo { public static void main(String\[\] args) {

 CouponTemplate c1 = new CouponTemplate("满300减50", yuan("300"), yuan("50")); CouponTemplate c2 = new CouponTemplate("满100减10", yuan("100"), yuan("10"));

 System.out.println(c1.getName() + "，299.00 应付：" + c1.apply(yuan("299.00"))); System.out.println(c1.getName() + "，300.00 应付：" + c1.apply(yuan("300.00"))); System.out.println(c2.getName() + "，158.50 应付：" + c2.apply(yuan("158.50")));

 try { new CouponTemplate("满50减80", yuan("50"), yuan("80")); } catch (IllegalArgumentException e) {

 System.out.println("创建失败：" + e.getMessage()); }

 try { new CouponTemplate("满5000减600", yuan("5000"), yuan("600")); } catch (IllegalArgumentException e) {

 System.out.println("创建失败：" + e.getMessage()); }

 System.out.println("成功创建的模板数：" + CouponTemplate.getCreatedCount()); }

 private static BigDecimal yuan(String value) { return new BigDecimal(value);

 } }

| _/\*\* 满减券模板：创建后规则不可修改。_ |  _\*/_ |  |  |
| --- | --- | --- | --- |
| final class | CouponTemplate { |  |  |
| private | final String name; |  |  |
| private | final BigDecimal threshold;  | _//_  | _满多少_ |
| private | final BigDecimal discount;  | _//_  | _减多少_ |

BigDecimal("500"); _// 最多减 500_

_所有模板共享的计数器_

 CouponTemplate(String name, BigDecimal threshold, BigDecimal discount) { if (name == null \|\| name.isBlank()) {

 throw new IllegalArgumentException("模板名称不能为空"); }

 if (threshold == null \|\| discount == null \|\| threshold.signum() \<= 0 \|\| discount.signum() \<= 0) {

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

 throw new IllegalArgumentException("门槛和优惠金额都必须大于 0"); }

 if (discount.compareTo(threshold) \>= 0) { throw new IllegalArgumentException("优惠金额必须小于门槛：" + name); }

 if (discount.compareTo(MAX\_DISCOUNT) \> 0) { throw new IllegalArgumentException(

 "优惠金额不能超过 " + MAX\_DISCOUNT + "：" + name); }

 this.name = name; this.threshold = threshold;

 this.discount = discount; createdCount++; _// 校验全部通过才计数_

 }

 BigDecimal apply(BigDecimal orderAmount) { if (orderAmount.compareTo(threshold) \>= 0) {

 return orderAmount.subtract(discount); }

 return orderAmount; }

 String getName() { return name;

 }

 static int getCreatedCount() { return createdCount;

 } }

### 运行结果：

满300减50，299.00 应付：299.00 满300减50，300.00 应付：250.00

满100减10，158.50 应付：148.50 创建失败：优惠金额必须小于门槛：满50减80

创建失败：优惠金额不能超过 500：满5000减600 成功创建的模板数：2

### 要点：计数器放在所有校验之后，失败的创建不会被统计；金额比较用 compareTo （第 6 章）；

### MAX\_DISCOUNT 可以安全地声明为 public static final ，因为 BigDecimal 不可变。注意 createdCount 是 一个可变的静态变量，在本练习中用于理解“共享”，但它不是线程安全的，程序重启后也会清零；真实系统 中这类统计数据应存放在数据库中。

**练习 7-14 解答**

### 排查过程：NPE 信息指出为 null 的是 this.items ，即当前对象的字段；堆栈第一行 Cart.add(CartNpeDemo.java:21) 定位到 items.add(...) 。查看字段声明， items 只声明了引用变量，构造 器中也没有赋值。

### 根本原因：声明引用变量不会创建对象，字段的默认值是 null ，对 null 调用 add 就抛出 NPE。

### 修复：在声明时创建列表，并加上 final ，既保证一定被初始化，又防止之后被替换为 null ：

**Java**

private final List\<String\> items = new ArrayList\<\>(); _// 声明时就创建列表_

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

修复后运行：

购物车商品数：`1`

**预防**：集合类型的字段在声明时或构造器中初始化，永远用空集合代替 `null` ；能声明为 `final` 的字段尽量 声明为 `final` ，编译器会帮你检查是否每条构造路径都赋了值。

**练习 7-15 解答** **排查过程**：三个用户的 id 相同，而且都等于最后一个用户应得的值 3，说明大家读到的是同一个变量，并且 这个变量被每次构造覆盖了。查看字段声明，发现 `id` 被声明为 `private static long id` 。 **根本原因**： `static` 让 `id` 变成了所有 `User` 共享的一份。每次构造都把共享的 `id` 改成新值，最后一次构造 后它是 3，所有对象的 `getId()` 读到的都是它。

**修复**： `id` 应当是实例变量， `nextId` 才是共享的计数器：

**Java**

`private` `static` `long nextId = 1`; `private` ` long id;                  `` //  `_去掉_`  static `_：每个对象一份_

修复后运行：

```
1 alice2 bob
3 carol
```

**预防**：给字段加 `static` 之前先问：“这个值是每个对象一份，还是整个类一份？”描述对象自身状态的字段 （id、名称、价格）绝不能是 static。

**练习 7-16 解答** **两个漏洞**：一是构造器直接保存了调用方传入的列表引用，调用方之后修改自己的 `tags` ，对象内部跟着变； 二是 `getTags()` 把内部列表直接交了出去，调用方可以 `clear()` 、 `add()` 。两者都是“多个引用指向同一个 可变对象”。

**修复**：在构造器中做防御性复制。 `List.copyOf` 返回的是一份不可修改的副本，所以 getter 可以直接返回 它：

**Java**

```
ProductInfo(String name, List<String> tags) {    this.name = name;
```

 ` this.tags = List.copyOf(tags);      `` //  `_防御性复制，得到一份不可修改的副本_ }

`List<String> getTags() {` ` return tags;                        `` //  `_本身不可修改，可以放心返回_

```
}
```

| 把 `main` |  中修改 getter 结果的代码放进  | `try/catch` |  后运行： |
| --- | --- | --- | --- |
| ` getTags()  ` | 返回的列表不能修改：`java.lang.UnsupportedOperationException` |  |  |
| 机械键盘 | 的标签：\[热销\] |  |  |

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一）

### 调用方之后往自己的列表里加“清仓”也不再影响对象。注意 List.copyOf 不接受 null 元素，遇到 null 会抛出 NPE，这通常正是我们想要的“尽早失败”。

**练习 7-17 解答**

### 原因： CartItem 的构造器没有写访问修饰符，是包私有的，只有 com.example.minimall.cart 包中的类能调 用； CartService 位于 service 包，编译器因此报错。

### 修复方式比较：

1. 把构造器改成 public：最省事，但破坏了设计意图，任何代码都能随意创建购物车条目，绕过 Cart 的规 则。
2. 把 CartService 挪进 cart 包：能编译，但打乱了分层结构。
3. **推荐**： CartService 不直接创建 CartItem ，而是调用 cart 包对外公开的 API，例如加载用户的 Cart

### 后调用 cart.add(product, quantity) 。 Cart 是对外的入口， CartItem 的创建细节留在包内。

### 这体现了 7.5.4 的原则：先想清楚“谁应该负责这件事”，而不是看到访问错误就把修饰符改成 public。

### 练习 7-18 解答　你应该观察到：（1）刚执行完 new Product() 时， id 、 name 、 price 为 null ， stock

为 0， onSale 为 false ，对应 7.2.1 的默认值表；（2） keyboard 和 sameOne 后面显示的对象编号（形如 Product@数字 ，具体数字每次运行可能不同）完全相同；（3） keyboard == sameOne 的结果为 true ； （4） keyboard = null 执行后， keyboard 显示为 null ， sameOne 仍然显示同一个对象，其中 name 为 “机械键盘”、 stock 为 7。总结：调试器中的“对象编号”就是内存图中的那一个对象，两个变量显示相 同编号，就是两根箭头指向同一个对象；把其中一个变量设为 null ，只是拔掉了一根箭头。 **练习 7-19 解答**　javap -p -c Coupon 的输出：

Compiled from "Coupon.java" public class Coupon {

 static int count;

 int amount;

 Coupon(); Code:

 0: aload\_0 1: invokespecial #1 // Method java/lang/Object."\<init\>":()V

 4: aload\_0 5: bipush 10

 7: putfield #7 // Field amount:I 10: getstatic #13 // Field java/lang/System.out:Ljava/io/PrintStream;

 13: ldc #19 // String instance block 15: invokevirtual #21 // Method java/io/PrintStream.println:(Ljava/lang/String;)V 18: getstatic #13 // Field java/lang/System.out:Ljava/io/PrintStream;

 21: ldc #27 // String constructor 23: invokevirtual #21 // Method java/io/PrintStream.println:(Ljava/lang/String;)V 26: return

 static {}; Code:

 0: iconst\_0 1: putstatic #29 // Field count:I

 4: getstatic #13 // Field java/lang/System.out:Ljava/io/PrintStream; 7: ldc #32 // String static block

 9: invokevirtual #21 // Method java/io/PrintStream.println:(Ljava/lang/String;)V

Java 后端开发完整自学教材 · 第一卷（中） 第 7 章 面向对象（一） 12: return

}

javap -p NoConstructor 的输出：

Compiled from "Coupon.java" class NoConstructor {

 java.lang.String name; NoConstructor();

}

（上面两段输出压缩了指令与注释之间的空格。）回答：（1） amount = 10 （字节码偏移 4～7 的 bipush 10 、 putfield ）和实例代码块的打印（偏移 10～15）都被编译器复制进了构造器 Coupon() ，位置在调用父 类构造器 Object.\<init\> 之后、构造器自己的语句（打印 constructor）之前，这就是 7.6.3 中“实例初始化 先于构造器体”的原因。（2）静态代码块和静态变量 count = 0 的赋值合并成了 static {} ，也就是类初 始化方法 \<clinit\> 。（3） NoConstructor 没有声明构造器，编译器生成了默认构造器 NoConstructor() ， 访问级别与类相同（这里是默认访问级别），这就是 7.3.2 中的默认构造器。

**练习 7-20 解答**　参考包结构：

src/com/example/minimall/ \|-- CartApp.java public：程序入口

\|-- common/MoneyUtils.java public final：各包都要用的工具类 \|-- entity/Product.java public：各层都要使用的实体

\|-- cart/Cart.java public：购物车对外的唯一入口 \|-- cart/CartItem.java public 类，但构造器和 changeQuantity 为包私有

访问修饰符的理由举例：所有字段 private，保证只能通过方法修改； Cart.MAX\_ITEM\_TYPES 是 public static final ，因为它是不可变的、调用方可能需要展示的常量； CartItem 的 getter 是 public，因为页面 展示需要读取； CartItem(Product, int) 和 changeQuantity 为包私有，保证条目只能由 Cart 创建和修 改； Cart.findItem 为 private，它只是内部实现细节。

实验结果：把构造器改为 public 后，在其他包的实验类 Exp720 中执行 new CartItem(keyboard, 1000) 会 立即失败：

Exception in thread "main" java.lang.IllegalArgumentException: 购买数量必须在 1~99 之间：1000

at com.example.minimall.cart.CartItem.checkQuantity(CartItem.java:55) at com.example.minimall.cart.CartItem.\<init\>(CartItem.java:17)

at com.example.minimall.Exp720.main(Exp720.java:12)

这说明 CartItem 自己守住了“单个条目”的规则。但如果再给 Cart 增加一个 public 的 addItem(CartItem item) ，就会绕过只有 Cart 才能检查的规则：商品必须有 id 且在售、同一商品合并数量（否则会出现重复 条目）、最多 20 种商品。包私有构造器的价值正在于此：它把“创建条目”这件事限制在 Cart 内部，让整 体规则无法被绕开。实验结束后记得把构造器改回包私有。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**PHASE 2 · JAVA CORE · JAVA 核心**

## 第 8 章

# 面向对象（二）：继承、多态、抽象类、接口、 枚举与 record

_Chapter 8 · OOP II: Inheritance, Polymorphism, Abstraction & Interfaces_

**本章学习目标**

- 使用 `extends` 、 `super` 与构造器链编写子类，准确说出子类继承了什么、没有继承什么。
- 比较方法重写（Override）与方法重载（Overload），用 `@Override` 让编译器替你发现错误，并能 排查 `equals(Order)` 重载陷阱。
- 解释多态与动态绑定的原理（编译期类型、运行期类型、 `invokevirtual` 与方法表），正确使用

`instanceof` 模式匹配，避免 ClassCastException。

- 设计抽象类与接口：用模板方法固定流程骨架，用接口定义契约，并能根据场景在两者之间做出选 择。
- 判断何时应当“组合优于继承”，把不合理的继承重构为组合。
- 编写带字段、方法和状态流转校验（ `canTransitionTo` ）的枚举，并安全地把外部字符串解析为枚

举。

- 使用 record 编写不可变 DTO，在紧凑构造器中完成校验与防御性拷贝。
- 用“面向接口编程 + 构造器注入”实现多支付方式模块，并解释它为什么是第 28 章 Spring 依赖注

入的前身。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 7 章（类与对象、构造器、封装、访问修饰符、 `static` 与 `final` 、Object 类初 识）；第 6 章（String、 `equals` 、BigDecimal）；第 5 章（方法与方法重载、 `switch` ）。
- **本章解决的问题**：第 7 章教你把一个业务概念写成一个类。但真实系统里，类与类之间有大量关 系：支付宝、微信、银行卡都是“支付方式”；短信和邮件都是“通知渠道”；订单状态只能在几个 固定值之间按规则变化。本章教你用继承、多态、抽象类、接口、枚举和 record 表达这些关系，写 出“新增一种支付方式，老代码一行都不用改”的结构。
- **后续应用**：第 9 章深入 `equals` / `hashCode` 契约；第 10 章泛型接口；第 11 章异常类的继承体系； 第 12 章用 Lambda 替代匿名内部类；第 14 章用反射和动态代理为接口生成实现；第 28 章 Spring 依赖注入；第 29 章 AOP 代理（JDK 动态代理基于接口，CGLIB 基于继承）；第 31、34 章用 record 做请求与响应 DTO；第 55、56 章 SOLID 原则与策略、模板方法等设计模式。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 8.1 继承 Inheritance：extends、super 与构造器链 MUST KNOW

### 8.1.1 为什么需要继承

MiniMall 的商品表、订单表、用户表都有 `id` 、 `created_at` 、 `updated_at` 三列（第 19、20 章会正式设计 这些表）。如果每个实体类都自己写一遍这三个字段和它们的 getter，代码会是这样：

**Java**

```
public class Product {    private Long id;
    private LocalDateTime createdAt;    private LocalDateTime updatedAt;
```

 `// ……getter`_、更新时间的方法_`……`_再加上商品自己的字段_ }

```
public class Order {    private Long id;
    private LocalDateTime createdAt;    private LocalDateTime updatedAt;
```

 `// ……`_同样的_`  getter  `_和方法再抄一遍_`……`_再加上订单自己的字段_ }

三个实体就抄三遍，十个实体就抄十遍。更麻烦的是修改：哪天要求“更新时间统一改用 UTC”，你得逐个 打开十个类去改，漏掉一个就是一个 Bug。

**继承（Inheritance）** 就是为这种情况准备的：让一个类（**子类**，subclass）自动拥有另一个类（**父类**， superclass）的字段和方法，并在此基础上扩展新功能或修改已有行为。公共部分只写一次，放在父类里。

**通俗理解** **继承像“分店继承总店的标准配置”** 总店定好了收银流程、会员制度、装修标准。每开一家分店，不用从零设计这些东西，直接沿用；分店 只需要加上自己的特色菜（新增方法），或者按当地口味调整某道菜的做法（重写方法）。 回到准确的定义：继承在两个类型之间建立 **is-a（是一个）** 关系——“商品是一个实体”“支付宝支付 是一种支付”。子类对象可以被当作父类对象使用，这正是 8.3 节多态的基础。如果两个类之间说不出 “A 是一个 B”，就不应该用继承。

### 8.1.2 extends 语法与 is-a 关系

**重要说明** **如何运行本章示例** 本章示例大多是“一个文件里放多个类、 `main` 方法所在的类放在最后”。JDK 21 的单文件启动方式 ` java  `文件名`.java` 要求文件中第一个类包含 `main` ，所以本章统一先编译再运行： `javac -encoding` ` UTF-8 -d out  `文件名`.java` ，然后 ` java -cp out  `类名 。 `-d out` 把 `.class` 文件输出到 `out` 目录。不 同示例里有同名的类（例如好几个 `Payment` ），请为每个示例单独建一个目录。本章所有运行结果都来 自 JDK 21 的真实运行。

Java 用 `extends` 关键字声明继承。下面把公共字段抽到 `BaseEntity` ，让 `Product` 继承它：

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**InheritanceDemo.java** **Java**

import java.math.BigDecimal; import java.time.LocalDateTime;

_// 父类：所有实体都有的字段和行为，只写一次_ class BaseEntity {

 private Long id; private LocalDateTime createdAt; private LocalDateTime updatedAt;

 BaseEntity(Long id) { System.out.println("1. BaseEntity 构造器：初始化 id、createdAt、updatedAt"); this.id = id;

 this.createdAt = LocalDateTime.now(); this.updatedAt = this.createdAt; }

 public Long getId() { return id;

 }

 public LocalDateTime getCreatedAt() { return createdAt;

 }

 public LocalDateTime getUpdatedAt() { return updatedAt;

 }

 _// protected：只打算给子类（以及同包类）使用的方法_ protected void touch() {

 this.updatedAt = LocalDateTime.now(); }

}

_// 子类：商品“是一个”实体（is-a）_ class Product extends BaseEntity { private String name;

 private BigDecimal price;

 Product(Long id, String name, BigDecimal price) { super(id); _// 必须是构造器的第一条语句：先把父类那一部分构造好_ System.out.println("2. Product 构造器：初始化 name、price"); this.name = name;

 this.price = price; }

| public | void changePrice(BigDecimal newPrice) { |
| --- | --- |
| if |  (newPrice == null \|\| newPrice.signum() \< 0) { |
|  | throw new IllegalArgumentException("价格不能为负数"); |

 } this.price = newPrice;

 touch(); _// 调用从父类继承来的 protected 方法_ }

 public String getName() { return name;

 }

 public BigDecimal getPrice() { return price;

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 } }

public class InheritanceDemo { public static void main(String\[\] args) {

 Product keyboard = new Product(1001L, "机械键盘", new BigDecimal("299.00")); keyboard.changePrice(new BigDecimal("259.00"));

 System.out.println("id = " + keyboard.getId()); _// 继承自 BaseEntity_ System.out.println("name = " + keyboard.getName()); _// Product 自己的_ System.out.println("price = " + keyboard.getPrice());

 System.out.println("createdAt 已初始化：" + (keyboard.getCreatedAt() != null)); boolean isEntity = keyboard instanceof BaseEntity;

 System.out.println("keyboard 是 BaseEntity 吗：" + isEntity); }

}

**PowerShell**

javac -encoding UTF-8 -d out InheritanceDemo.java java -cp out InheritanceDemo

### 运行结果：

1. BaseEntity 构造器：初始化 id、createdAt、updatedAt
2. Product 构造器：初始化 name、price id = 1001

name = 机械键盘 price = 259.00

createdAt 已初始化：true keyboard 是 BaseEntity 吗：true

### 逐段看这个程序：

- BaseEntity 是父类，集中保存所有实体共有的 id 、 createdAt 、 updatedAt ，并提供 getter。字段依然 是 private ，封装没有被破坏（第 7 章）。
- class Product extends BaseEntity 表示“Product 继承 BaseEntity”。 Product 中没有写 getId() ， 但 keyboard.getId() 可以直接调用——这个方法是从父类继承来的。
- touch() 用 protected 修饰：它不是给外部调用的，而是留给子类在数据变化时更新时间戳，

### changePrice 就调用了它。

- keyboard instanceof BaseEntity 为 true ：一个 Product 对象同时也“是一个” BaseEntity 。

### 下面的类图展示了这种关系（空心三角箭头指向父类， - 表示 private， + 表示 public； touch() 是

### protected 方法，图中没有标符号）：

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**BaseEntity**

-Long id

-LocalDateTime createdAt -LocalDateTime updatedAt

+getId() : Long touch() : void

**Product**

**Order**

-String name

-String orderNo

-BigDecimal price -BigDecimal totalAmount

+changePrice(newPrice) : void

很多项目（例如使用 MyBatis-Plus 的项目）都会抽取这样一个“实体公共父类”。它是继承的一个合理用

法：字段稳定、层次只有一层、确实满足 is-a。8.7 节会讨论它的边界。

### 8.1.3 子类到底继承了什么

“继承”这个词容易让人以为父类的一切都归子类所有。准确的规则是：

| **父类成员** | **子类能否直接使用** | **说明** |
| --- | --- | --- |
| `public` 、 `protected` 字段和方法 | 能 | 子类代码中可以直接调用 |
| 默认（包访问）成员 | 同包的子类能，不同包不能 | 访问规则见第 7 章对照表 |
| `private` 字段 | 不能直接访问 | 数据确实存在于子类对象中，只能通过父类提供的方法间接使用 |
| `private` 方法 | 不继承 | 子类看不见，也就谈不上重写 |
| 构造器 | 不继承 | 子类有自己的构造器（没写时编译器生成默认构造器），并通过`super(...)` 调用父类构造器 |
| `static` 成员 | 可以通过子类名访问 | 但它属于父类本身，不参与多态（8.3.5 节） |

| 试着在  | `Product` |  里直接修改父类的  | `private` |  字段，编译器会拒绝： |  |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  | **Java** |
| `void` | `resetId() {` |  |  |  |  |

 `this.id = null`; ` //  `_试图直接访问父类的_`  private  `_字段_ }

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

PrivateAccess.java:15: error: id has private access in BaseEntity this.id = null; // 试图直接访问父类的 private 字段

 ^ 1 error

### 如果你的系统是中文环境， javac 会输出对应的中文提示： 错误: id 在 BaseEntity 中是 private 访问控 制 ，含义相同。本章展示英文原文，因为搜索问题时英文原文更容易找到资料。

### 还有一个常见的误解：“ new Product(...) 会不会同时创建一个 BaseEntity 对象？”不会。堆中只有 一个 对象，只是这个对象的内存里既有从父类继承来的那部分字段，也有子类自己声明的字段：

 栈（main 方法） 堆 +-----------+ +-- Product 对象（只有这一个对象）

 \| keyboard \| ------\> \| 对象头：类型指针指向 Product 的类信息 +-----------+ \| \[从 BaseEntity 继承的部分\]

 \| id = 1001 \| createdAt = 2026-...

 \| updatedAt = 2026-... \| \[Product 自己声明的部分\]

 \| name = "机械键盘" \| price = 259.00

 +--

### 对象头里的“类型指针”会在 8.3.4 节再次出现：JVM 正是靠它在运行时知道“这个对象到底是什么类 型”。

## 8.1.4 super 与构造器链

### 运行结果的前两行说明：创建子类对象时，父类构造器先执行，子类构造器后执行。这个过程叫 构造器链 （Constructor Chaining）。规则只有三条：

1. 子类构造器的第一条语句必须是 super(...) （调用父类构造器）或 this(...) （调用本类另一个构造 器）。
2. 如果两者都没写，编译器会自动插入一句 super(); ，调用父类的 **无参** 构造器。
3. 因此，如果父类没有无参构造器，子类就必须显式写出 super(参数) ，否则编译失败。

### 第 3 条是初学者最常见的编译错误。 BaseEntity 只有 BaseEntity(Long id) 这一个构造器，下面的 Order

### 忘了调用它：

**Java**

class Order extends BaseEntity { private String orderNo;

 Order(String orderNo) { _// 忘记写 super(id)_ this.orderNo = orderNo;

 } }

NoSuper.java:12: error: constructor BaseEntity in class BaseEntity cannot be applied to given types; Order(String orderNo) { // 忘记写 super(id)

 ^ required: Long

 found: no arguments

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二） `   reason: actual and formal argument lists differ in length `

```
1 error
```

报错信息读起来有点绕，但信息很完整：编译器替你插入了 `super()` （ `found: no arguments` ），而父类构造 器需要一个 `Long` （ `required: Long` ）。修复方法是在第一行写 `super(id);` ，并给 `Order` 的构造器补上 `id` 参数。

完整的创建顺序如下（ `Object` 是所有类的最终父类，它的构造器最先完成）：

**new Product(...)**

JVM 在堆中分配内存，所有字段先为默认值（null、0）

进入 Product 构造器，第一句是 super(id)

**BaseEntity 构造器**

先隐式调用 Object 的构造器，再给 id、createdAt、updatedAt 赋值

父类部分初始化完毕，回到子类

**Product 构造器剩余语句**

子类字段的初始化，然后给 name、price 赋值

构造完成

**返回对象引用**

赋值给变量 keyboard

`super` 还有第二种用法： `super.`方法名`(...)` 调用父类版本的方法，下一小节马上会用到。 `this` 是指向当前 对象的引用； `super` 则不是一个独立的对象，只是告诉编译器“从父类开始查找这个成员”。

**版本说明** **JDK 25 放宽了“super 必须是第一条语句”** JDK 25 正式引入灵活构造器体（Flexible Constructor Bodies，JEP 513），允许在 `super(...)` 之前 写一些不使用当前对象的语句，典型用途是先校验参数再调用父类构造器。本书代码以 JDK 21 为准， 请始终把 `super(...)` 写在第一行。

### 8.1.5 方法重写与 @Override

继承来的方法不一定适合子类。**方法重写（Override）** 指子类声明一个与父类方法签名相同的方法，用新的 实现替换父类的行为。下面用支付场景演示：

`OverrideDemo.java` **Java** `import java.math.BigDecimal;`

```
class Payment {
    public String channelName() {
```

 `return` "通用支付"; }

 `public` `void` `pay(String orderNo, BigDecimal amount) {` ` //  `_注意：这里调用的_`  channelName()  `_可能是子类重写后的版本_

`         System.out.println("[" + channelName() + "]  `订单 "`  + orderNo ` + " 支付 "`  + amount +  `" 元"`);`

```
    }}
```

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

class AlipayPayment extends Payment { @Override

 public String channelName() { return "支付宝";

 } }

class WechatPayment extends Payment { @Override

 public String channelName() { return "微信支付";

 }

 @Override public void pay(String orderNo, BigDecimal amount) { System.out.println("\[微信支付\] 先生成支付二维码……"); super.pay(orderNo, amount); _// 复用父类的通用逻辑，再做自己的扩展_ }

}

public class OverrideDemo { public static void main(String\[\] args) {

 new Payment().pay("NO1001", new BigDecimal("99.00")); new AlipayPayment().pay("NO1002", new BigDecimal("199.00")); new WechatPayment().pay("NO1003", new BigDecimal("59.90")); }

}

### 运行结果：

\[通用支付\] 订单 NO1001 支付 99.00 元 \[支付宝\] 订单 NO1002 支付 199.00 元

\[微信支付\] 先生成支付二维码…… \[微信支付\] 订单 NO1003 支付 59.90 元

### 这里有两个值得细看的细节：

- AlipayPayment 只重写了 channelName() ， pay() 是从父类继承的。可是第二行输出的是“\[支付宝\]”而

### 不是“\[通用支付\]”。原因是：父类 pay() 内部调用的 channelName() 实际上是 this.channelName() ， 而此刻的 this 是一个 AlipayPayment 对象，所以执行的是子类版本。方法调用跟着对象的真实类型走 ——这就是 8.3 节的动态绑定，先记住这个现象。

- WechatPayment 重写了 pay() ，先做自己的事（生成二维码），再用 super.pay(...) 复用父类逻辑。

### “完全替换”和“在父类基础上扩展”是重写的两种典型方式。

### @Override 是一个注解（第 14 章详解），作用是告诉编译器：“我打算重写父类的方法，请帮我检查。”如 果方法名拼错，编译器会立刻报错：

**Java**

class AlipayPayment extends Payment { @Override

 public String channelname() { _// 手误：n 写成了小写_ return "支付宝";

 } }

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二） `TypoOverride.java:8: error: method does not override or implement a method from a supertype`
`     @Override `

```
    ^
1 error
```

**常见错误** **不写 @Override，拼写错误变成“静默 Bug”** **错误写法**：重写方法时不加 `@Override` ，并且把 `channelName` 误写成 `channelname` 。 **后果**：编译完全通过——编译器认为你只是新增了一个叫 `channelname` 的方法。运行时调用的仍是父类 的 `channelName()` ，日志里所有支付宝订单都显示“通用支付”，对账时才发现问题。参数类型写错 （例如把 `BigDecimal` 写成 `double` ）也是同样的结果。

**正确写法**：只要打算重写，就一律加上 `@Override` ，让编译器帮你检查方法名、参数列表是否与父类完 全一致。

### 8.1.6 单继承与 Object 根类

Java 的类 **只能有一个直接父类**。试图同时继承两个类，连语法都通不过：

**Java**

```
class Order extends BaseEntity, Auditable { }
Multi.java:3: error: '{' expected
class Order extends BaseEntity, Auditable { }
                              ^1 error
```

为什么这样设计？设想两个父类都有一个 `pay()` 方法、实现各不相同，子类到底继承哪一个？这就是多继承 中著名的 **菱形问题（Diamond Problem）**。Java 选择了更简单的方案：类只能单继承，需要“同时具备多 种能力”时用接口（8.5 节），一个类可以实现多个接口。

另外两条与继承相关的规则：

- 一个类如果没有写 `extends` ，就隐式继承 `java.lang.Object` 。所以任何对象都有 `toString()` 、 `equals()` 、 `hashCode()` 等方法（第 7 章）。
- `final` 类不能被继承（例如 `String` ）， `final` 方法不能被重写（第 7 章）。如果一个类不是为继承而设 计的，用 `final` 明确禁止，比让别人误用好得多。

**开发者思维** **继承是为了“复用代码”吗？** 很多初学者把继承理解成“复用代码的工具”：看到 `DateUtil` 里有个好用的格式化方法，就写 `class` `OrderService extends DateUtil` 。这是误用。

继承的首要含义是 **类型关系**（is-a），复用只是附带效果。“订单服务是一个日期工具”说不通，所以 不该继承。只想复用一段代码时，直接调用那个工具类，或者把它作为字段持有（组合，8.7 节）。判断 标准很简单：把子类对象交给任何期望父类对象的代码，它都能正常工作吗？如果不能，就不是 is-a。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 8.2 重写 vs 重载 MUST KNOW

### 8.2.1 重写的规则

重写要让子类对象能够“无缝顶替”父类对象，因此必须遵守下面的规则：

1. **方法名和参数列表完全相同**（参数的类型、个数、顺序都一样）。
2. **返回类型相同，或者是父类返回类型的子类型**。后者叫协变返回类型（Covariant Return Type），例如 父类方法返回 `Payment` ，子类重写后可以返回 `AlipayPayment` 。
3. **访问权限不能更严格**。父类是 `public` ，子类就不能改成 `protected` 或 `private` 。
4. **不能抛出比父类更宽泛的受检异常**（第 11 章讲受检异常）。
5. `private` **、** `static` **、** `final` **方法不能被重写**： `private` 方法子类看不见； `static` 方法属于类本身，子类 写同名静态方法只是“隐藏”（8.3.5 节）； `final` 方法明确禁止重写。

第 3 条的报错是这样的：

`WeakerAccess.java:9: error: channelName() in AlipayPayment cannot override channelName() in Payment` `     protected String channelName() { //  `访问权限从`  public  `缩小为`  protected `

```
                     ^
  attempting to assign weaker access privileges; was public
1 error
```

道理很直观：别人手里拿着一个 `Payment` 类型的引用，可以合法地调用 `public` 的 `channelName()` 。如果实

际对象是子类、而子类把它改成了 `protected` ，这次调用就“突然不合法”了。所以规则要求子类只能放 宽、不能收紧权限。

### 8.2.2 重写与重载对比

第 5 章学过 **方法重载（Overload）**：同一个类中，方法名相同、参数列表不同。两者名字相近，本质完全不

同：

| **对比项** | **重写 Override** | **重载 Overload** |
| --- | --- | --- |
| 发生位置 | 子类与父类之间 | 同一个类中（父子类之间同名不同参也算） |
| 方法签名 | 方法名、参数列表都相同 | 方法名相同，参数列表不同 |
| 返回类型 | 相同或协变 | 可以不同，但不能只靠返回类型区分 |
| 访问权限 | 不能更严格 | 没有限制 |
| 何时决定调用哪个 | **运行期**，看对象的真实类型 | **编译期**，看参数的声明类型 |
| 典型用途 | 多态：子类定制父类的行为 | 便利：同一操作支持多种参数 |
| 注解 | 应当加 `@Override` | 不需要 |

表中最重要的是“何时决定”这一行。第 5 章给过一句口诀：重载看参数，编译时定；重写看对象，运行时

定。更精确地说：**重载在编译期按参数的声明类型选定，重写在运行期按对象的真实类型选定。** 8.3.5 节会用 字节码证明这一点，接下来的调试训练则展示它在真实项目中造成的事故。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 8.2.3 重写 Object 的 toString 与 equals

每个类都从 Object 继承了 toString() 和 equals() ，但默认实现通常不适合业务对象：

- 默认 toString() 返回 类名@哈希码 ，例如 Order@6d06d69c ，写进日志毫无用处。重写后可以输出关键 字段，例如 Order{orderNo='NO20260301001'} 。注意不要把密码哈希、完整手机号这类敏感字段放进 toString() ，它们会随日志泄露（第 36、43 章）。
- 默认 equals() 等价于 == ，比较的是“是不是同一个对象”。但业务上，两个订单号相同的 Order 对象 应当被视为同一个订单（例如支付平台重复推送了回调）。

正确重写 equals 的写法如下（ hashCode 必须同时重写，原因在第 9 章详解）：

**EqualsFixedDemo.java（Order 类）** **Java** final class Order {

 private final String orderNo; Order(String orderNo) {

 this.orderNo = orderNo; }

 @Override _// 加上它，参数类型写错时编译器会立刻报错_ 

| public | boolean equals(Object o) { |
| --- | --- |
| if ( | this == o) { |
|  | return true; |

 } if (!(o instanceof Order other)) { _// 模式匹配：判断类型并绑定变量_

 return false; }

 return orderNo.equals(other.orderNo); }

 @Override public int hashCode() {

 return Objects.hash(orderNo); }

 @Override public String toString() {

 return "Order{orderNo='" + orderNo + "'}"; }

}

逐行解释： this == o 是快速路径； o instanceof Order other 同时完成“类型判断 + 转换 + 声明变量” （Java 16 的模式匹配，8.3.6 节）， o 为 null 时结果是 false ，顺便处理了空值；最后按业务主键 orderNo 比较—— other.orderNo 能直接读取另一个对象的 private 字段，因为访问控制以类为单位（第 7 章）。类声明为 final ，避免子类破坏 equals 的对称性（第 9 章会解释为什么可继承的类写 equals 更复 杂）。

**最佳实践** **equals 的三条铁律**

1. 参数类型必须是 Object ，并且加上 @Override 。
2. equals 和 hashCode 必须一起重写，并且使用相同的字段。
3. 能交给工具就交给工具：IDE 可以生成这两个方法；8.9 节的 record 会自动生成正确的实现。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

下面这个调试训练来自一个非常典型的线上问题。

**调试训练** **订单明明重复了，HashSet 却没有去重** **现象（Symptom）**：支付回调处理代码用 Set\<Order\> 记录已经处理过的订单，防止重复处理。开发 者给 Order 写了 equals 和 hashCode ，单独测试 a.equals(b) 返回 true ；可是同一个订单号的两次 回调都被处理了，用户收到两条“支付成功”短信。

**错误信息（Error Message）**：没有任何异常，只有错误的结果。复现程序的输出如下：

a.equals(b) = true a.equals(asObject) = false

去重后的订单数 = 2 list.contains(b) = false

**可能原因（Possible Causes）**：1. hashCode 没有重写或用了不同字段；2. 订单号前后有空格，其实 并不相等；3. equals 没有被集合真正调用。

**排查过程（Investigation）**：1. 打印两个对象的 hashCode() ，确认相同，排除原因 1。2. 打印订单号 并用 \[\] 包起来，确认完全一致，排除原因 2。3. 注意到一个奇怪的现象： a.equals(b) 是 true ， a.equals(asObject) 却是 false ——同一个对象，只是声明类型从 Order 变成了 Object ，结果就变 了。这说明两次调用根本不是同一个方法。4. 打开 Order 类，发现 equals 的签名是这样的：

**Java**

_// Bug：参数类型写成了 Order —— 这是“重载”，不是“重写”_ public boolean equals(Order other) {

 return other != null && orderNo.equals(other.orderNo); }

**根本原因（Root Cause）**： equals(Order) 的参数类型与 Object.equals(Object) 不同，所以它是一 个 **重载** 方法， Order 类里同时存在两个 equals 。重载在编译期按参数的 **声明类型** 选择： a.equals(b) 中 b 声明为 Order ，选中了新写的 equals(Order) ；而 HashSet 、 ArrayList 的源码 里，参数的声明类型都是 Object （泛型参数编译后按 Object 处理，第 10 章），编译时选中的是从 Object 继承来的 equals(Object) ，它只比较是否为同一个对象。于是集合永远认为这两个订单不同。 **修复（Fix）**：

**Java**

@Override

| public | boolean equals(Object o) { |
| --- | --- |
| if ( | this == o) { |
|  | return true; |

 } if (!(o instanceof Order other)) {

 return false; }

 return orderNo.equals(other.orderNo); }

修复后的运行结果： a.equals(asObject) = true ， 去重后的订单数 = 1 ， list.contains(b) = true 。 **预防（Prevention）**：重写任何方法都加 @Override ——在错误版本上加 @Override ，编译器会直接 报 method does not override or implement a method from a supertype ；用 IDE 生成

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

`equals` / `hashCode` ，或直接使用 record；为去重逻辑写一个“把两个相等对象放进 HashSet，断言 size 为 1”的单元测试（第 48 章）。

### 8.3 多态 Polymorphism：同一调用，不同行为 MUST KNOW

### 8.3.1 多态是什么

**多态（Polymorphism）** 指同一个方法调用，作用在不同类型的对象上，会产生不同的行为。8.1.5 节已经 见过它的影子：同样是调用 `pay()` ，支付宝对象打印“\[支付宝\]”，微信对象先生成二维码。 在 Java 中，多态需要三个前提：

1. 存在继承关系（或者接口实现关系，8.5 节）；
2. 子类重写了父类的方法；
3. 用 **父类型的引用** 指向 **子类对象**，并通过这个引用调用方法。

**通俗理解** **多态就像收银台上的“付款”按钮**

收银员只认识一个“付款”按钮。顾客选了支付宝，按钮背后走支付宝的通道；选了微信，就走微信的 通道。收银员不需要为每种支付方式学一套新操作，商场接入第四种支付方式时，收银员的操作流程也 不用变。

回到技术定义：调用方（收银员）只依赖父类型 `Payment` 提供的方法；具体执行哪段代码，由运行时对 象的真实类型（顾客选的支付方式）决定。

### 8.3.2 向上转型与“面向父类型编程”

在 `OverrideDemo.java` 的基础上做两处修改：给 `AlipayPayment` 增加一个子类特有的方法

`buyerAccount()` ，再新增第三种支付方式 `CardPayment` ；然后把 `main` 所在的类换成 `PolymorphismDemo` （ `Payment` 和 `WechatPayment` 保持不变，文件开头增加 `import java.util.List;` ）：

`PolymorphismDemo.java`**（新增与修改的部分）** **Java**

```
class AlipayPayment extends Payment {    @Override
```

 `public` `String` `channelName() {` `return` "支付宝";

```
    }
```

 ` //  `_新增：子类特有的方法，父类_`  Payment  `_中没有_ `public` `String` `buyerAccount() {`

```
        return "buyer***@example.com";    }
}
```

` //  `_新增：第三种支付方式_

| `class` `CardPayment` | `extends` | `Payment` { |
| --- | --- | --- |
| `@Override` |  |  |
| `public` `String` | `channelName` | `() {` |
| `return` " | 银行卡"; |  |

```
    }}
```

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

public class PolymorphismDemo {

 _// 只依赖父类型 Payment：将来新增支付方式，这个方法一行都不用改_ static void checkout(Payment payment, String orderNo, BigDecimal amount) {

 payment.pay(orderNo, amount); }

 public static void main(String\[\] args) { Payment p = new AlipayPayment(); _// 向上转型：父类引用指向子类对象_

 p.pay("NO1001", new BigDecimal("99.00"));

 List\<Payment\> payments = List.of(new AlipayPayment(), new WechatPayment(), new CardPayment());

 for (Payment payment : payments) { checkout(payment, "NO1002", new BigDecimal("199.00"));

 } }

}

### 运行结果：

\[支付宝\] 订单 NO1001 支付 99.00 元 \[支付宝\] 订单 NO1002 支付 199.00 元

\[微信支付\] 先生成支付二维码…… \[微信支付\] 订单 NO1002 支付 199.00 元

\[银行卡\] 订单 NO1002 支付 199.00 元

Payment p = new AlipayPayment(); 叫 **向上转型（Upcasting）**：把子类对象赋给父类型的变量。它是自动 的、安全的，因为“支付宝支付是一种支付”，凡是 Payment 能做的事， AlipayPayment 都能做。 真正的价值在 checkout 方法：它的参数类型是 Payment ，从头到尾不知道、也不关心传进来的是哪种支付 方式。新增 CardPayment 时，我们只新增了一个类， checkout 没有任何改动。这种“对扩展开放、对修改关 闭”的效果叫 **开闭原则（Open-Closed Principle）**，第 55 章会系统讨论；本章最后的支付模块就是建立 在它之上的。

### 第 3 章的 printItem 方法把参数声明为 Object 、却能打印任何对象，也是同一个原理：所有类都是 Object 的子类，打印时调用的 toString() 是各个类自己重写的版本。

## 8.3.3 编译期类型与运行期类型

### 对于 Payment p = new AlipayPayment(); ，变量 p 有两个类型：

- **编译期类型**（声明类型，static type）： Payment ，写在等号左边。编译器只根据它决定“这个变量 **能** 调

### 用哪些方法”。

- **运行期类型**（实际类型，runtime type）： AlipayPayment ，由等号右边 new 出来的对象决定。JVM 根

### 据它决定“实际执行 哪个版本的方法”。

### 所以，即使对象确实是 AlipayPayment ，通过 Payment 类型的变量也调用不到子类特有的方法：

**Java**

Payment p = new AlipayPayment(); System.out.println(p.buyerAccount()); _// 编译期类型是 Payment_

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

`CallSubMethod.java:14: error: cannot find symbol` `         System.out.println(p.buyerAccount()); //  `编译期类型是`  Payment `

```
                            ^
  symbol:   method buyerAccount()
  location: variable p of type Payment1 error
```

### 注意报错的最后一行 `variable p of type Payment` ：编译器眼里只有 `Payment` 。常见口诀是 编译看左边，运 行看右边，但它只适用于实例方法，字段和静态方法并不“运行看右边”（8.3.5 节）。

## 8.3.4 动态绑定的原理 SHOULD KNOW

### “运行时根据对象的真实类型选择方法”这个机制叫 动态绑定（Dynamic Binding），也叫动态分派

### （Dynamic Dispatch）。它是怎么实现的？先用 JDK 自带的反汇编工具 `javap` 看看 `checkout` 方法编译成 了什么字节码（为排版删去了部分对齐空格）：

**PowerShell**

```
javap -c -cp out PolymorphismDemo
static void checkout(Payment, java.lang.String, java.math.BigDecimal);  Code:
     0: aload_0     1: aload_1
     2: aload_2
     3: invokevirtual #7  // Method Payment.pay:(Ljava/lang/String;Ljava/math/BigDecimal;)V     6: return
```

### 关键是标号为 3 的 `invokevirtual` 指令。它的注释写的是 `Payment.pay` ——编译器在字节码里只记录了“调

### 用 `Payment` 类中签名为 `pay(String, BigDecimal)` 的方法”这个 符号引用，并没有写死调用哪个子类的实 现。真正的选择发生在运行时：

### 编译期

javac 检查 Payment 有没有 pay(String, BigDecimal)，生成 invokevirtual Payment.pay

程序运行到这条指令

### 取出接收者对象

从操作数栈拿到 payment 引用指向的那个对象

### 读取对象头中的类型指针

得到对象的真实类，例如 WechatPayment

在真实类中查找

### 查方法表

在 WechatPayment 的方法表中找到 pay 对应的条目

### 执行找到的方法

WechatPayment 重写了 pay，执行子类版本；若没重写，条目指向父类的实现

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 深入原理 方法表：动态绑定为什么很快 ADVANCED

### 如果每次调用都沿着继承链逐层查找方法，多态会很慢。HotSpot 虚拟机的做法是在类加载时为每个类

### 建立一张 虚方法表（vtable）：表中按固定顺序列出该类所有可被重写的实例方法的入口地址。子类的 方法表先复制父类的表，被重写的方法在 同一位置 替换成子类的实现，新增的方法追加在后面（下表只 是示意，并非真实的序号）：

` Payment  `的方法表`             WechatPayment  `的方法表 序号 方法 序号 方法

`  ...  Object  `的方法`           ...  Object  `的方法（继承） `   5   Payment.channelName     5   WechatPayment.channelName `（重写，同一位置替换） `   6   Payment.pay             6   WechatPayment.pay `（重写，同一位置替换）

### 因为同一个方法在父子类方法表中的序号相同， `invokevirtual` 只需要“找到对象的真实类 → 取表中第 N 项”，代价接近一次数组访问。通过接口调用时使用 `invokeinterface` 指令和接口方法表 （itable），查找稍复杂一些（8.11.2 节会看到它）。

### 此外，JIT 即时编译器（第 15 章）发现某个调用点总是同一种实现时，会直接内联它。所以不要为了 “性能”回避接口和多态，它们的开销远小于一次数据库查询。

## 8.3.5 哪些东西不参与多态

### 动态绑定只作用于 可被重写的实例方法。字段、静态方法、重载选择都在编译期就确定了。下面的程序把这 几种情况放在一起对比：

`BindingRulesDemo.java` **Java**

`class` `Parent` { ` String name = "Parent  `的字段";

 `static` `String` `staticHello() {` `return` ` "Parent  `的静态方法";

```
    }
```

 `String` `hello() {` `return` ` "Parent  `的实例方法";

```
    }}
class Child extends Parent {
    }
```

| ` String name = "Child  `的字段"; ` //  ` | _隐藏（_`hide`_）了父类字段，不是重写_ |
| --- | --- |
| `static` `String` ` staticHello() {  `` //  ` | _隐藏了父类静态方法，不是重写_ |
| `return` ` "Child  `的静态方法"; |  |

 `@Override` `String` ` hello() {  `` //  `_真正的重写_

 `return` ` "Child  `的实例方法"; }

```
}
public class BindingRulesDemo {
```

 `static` `void` `describe(Parent p) {` `         System.out.println( `"重载选择：`describe(Parent)");`

```
    }
```

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 static void describe(Child c) { System.out.println("重载选择：describe(Child)");

 }

 public static void main(String\[\] args) { Parent p = new Child(); _// 编译期类型 Parent，运行期类型 Child_

 System.out.println(p.name); _// 字段：看编译期类型_ System.out.println(p.staticHello()); _// 静态方法：看编译期类型（不推荐这样调用）_ System.out.println(p.hello()); _// 实例方法：看运行期类型 → 动态绑定_ describe(p); _// 重载：编译期按声明类型选定_ System.out.println(((Child) p).name); _// 转成 Child 再访问，拿到子类字段_ }

}

### 运行结果：

Parent 的字段 Parent 的静态方法

Child 的实例方法 重载选择：describe(Parent)

Child 的字段

### 再用 javap -c 看 main 方法中这几行对应的指令（只保留相关行，删去了对齐空格）：

12: getfield #26 // Field Parent.name:Ljava/lang/String; 23: invokestatic #32 // Method Parent.staticHello:()Ljava/lang/String;

33: invokevirtual #36 // Method Parent.hello:()Ljava/lang/String; 40: invokestatic #39 // Method describe:(LParent;)V

50: getfield #45 // Field Child.name:Ljava/lang/String;

### 字节码把一切都说清楚了：

- 字段访问编译成 getfield Parent.name ，编译期就定死了读 Parent 的字段。 Child 中同名的 name 是 另一个独立的字段，两个字段同时存在于对象中，这叫 **字段隐藏（Field Hiding）**。
- 静态方法编译成 invokestatic Parent.staticHello ，不存在“运行时换成子类版本”的步骤。
- 只有实例方法 hello() 编译成 invokevirtual ，运行时才根据真实类型选择 Child.hello 。
- 两个 describe 是重载，编译器按 p 的声明类型 Parent 选定了 describe(LParent;)V ，运行时不会再 改变。这正是 8.2 节 equals(Order) 陷阱的根源。

### 另外， private 方法不会被继承， final 方法禁止重写，所以调用它们时目标方法只有一个，同样不会出现 “运行时换成子类版本”的情况。

| **成员** | **由什么决定调用哪个** | **发生时机** |
| --- | --- | --- |
| 可重写的实例方法 | 对象的真实类型 | 运行期（动态绑定） |
| 字段 | 引用的声明类型 | 编译期 |
| static 方法 | 引用的声明类型（应当用类名调用） | 编译期 |
| 重载方法的选择 | 实参的声明类型 | 编译期 |
| private 、 final 方法 | 目标唯一，不存在选择 | — |

### 在子类中重复声明父类已有的字段

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**常见错误**

### 错误写法：父类有 protected String status; ，子类又声明了一个 String status; ，以为这样就“覆

### 盖”了父类字段。

### 后果：对象里同时存在两个 status 。父类的方法读写的是父类那个，子类的方法读写的是子类那个；通 过父类型引用访问时又是父类那个。数据看起来“时有时无”，非常难排查。

### 正确写法：不要在子类中重复声明同名字段。字段保持 private ，通过方法访问——方法是参与多态

### 的，字段不是。

## 8.3.6 向下转型、instanceof 与模式匹配

### 有时你确实需要使用子类特有的方法，例如只有支付宝订单才需要记录买家账号。这时要把父类型引用转回子 类型，叫 向下转型（Downcasting）。它必须显式写出 (AlipayPayment) ，而且有风险：如果对象的真实类 型不是 AlipayPayment ，运行时会抛出 ClassCastException 。

### 安全的做法是先用 instanceof 判断。下面的程序沿用 PolymorphismDemo 中的类，并给 WechatPayment 增 加一个返回微信 openId 的方法 openId() ：

**CastDemo.java（main 所在的类）** **Java**

public class CastDemo {

 static void printPayer(Payment payment) { _// 写法一：传统写法，先用 instanceof 判断，再强制转换_

 if (payment instanceof AlipayPayment) { AlipayPayment alipay = (AlipayPayment) payment;

 System.out.println("支付宝买家账号：" + alipay.buyerAccount()); }

 _// 写法二：Java 16 模式匹配，判断 + 转换 + 声明变量一步完成_ if (payment instanceof WechatPayment wechat) {

 System.out.println("微信用户 openId：" + wechat.openId()); }

 }

| public static void | main(String\[\] args) { |  |
| --- | --- | --- |
|  printPayer(new | AlipayPayment()); |  |
|  printPayer(new | WechatPayment()); |  |
|  printPayer(new | CardPayment()); _//_  | _两个条件都不满足，什么也不打印_ |
| Payment p = new | WechatPayment(); |  |

 Payment nothing = null; System.out.println(p instanceof Payment); _// true_

 System.out.println(p instanceof AlipayPayment); _// false：真实类型是 WechatPayment_ System.out.println(nothing instanceof Payment); _// false：null 不是任何类型的实例_ }

}

### 运行结果：

支付宝买家账号：buyer\*\*\*@example.com 微信用户 openId：oWx\*\*\*9a

true false

false

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

要点：

- `x instanceof T` 判断 `x` 指向的对象是不是 `T` 或其子类型，看的是运行期类型； `x` 为 `null` 时返回 `false` ，不会抛出空指针异常。
- **模式匹配（Pattern Matching for instanceof，Java 16）** 的写法 `payment instanceof WechatPayment` `wechat` ：判断成功时，自动把转换后的结果赋给新变量 `wechat` 。这个变量只在判断为真的分支里可用； 也可以和 `&&` 连用，例如 `p instanceof AlipayPayment a && a.buyerAccount() != null` 。8.2.3 节 `equals` 中的 `if (!(o instanceof Order other)) return false;` 用的是取反形式：判断失败直接返回， 之后的代码就可以放心使用 `other` 。
- 编译器会挡住不可能成功的转换，毫无继承关系的类型之间强转直接编译失败：

`BadCast.java:6: error: incompatible types: Payment cannot be converted to String` `         String s = (String) payment; //  `两个类型毫无继承关系

```
                            ^1 error
```

而 `Payment` 转 `AlipayPayment` 在编译期“有可能成功”（父类引用可能指向子类对象），编译器只能放行， 把检查留到运行期。

**开发者思维** **到处都是 instanceof，说明行为放错了地方** 如果代码里频繁出现“ `if (p instanceof A) ... else if (p instanceof B) ...` ”，每新增一个子类就 要回来加一个分支——这恰恰是多态想消灭的写法。更好的做法是把这个行为声明成父类（或接口）的 方法，让每个子类自己实现，调用方只管调用。

`instanceof` 并非不能用： `equals` 的实现、处理 8.10.3 节的 sealed 类型、以及确实只有某个子类才有 的可选能力，都是它的正当用途。判断标准是：新增一个子类时，你是否不得不修改这段代码？

**调试训练** **接入微信支付后，回调接口抛出 ClassCastException** **现象（Symptom）**：MiniMall 最初只接入了支付宝，支付回调运行正常。上线微信支付后，所有微信 订单的回调都失败，订单一直停留在“待支付”。

**错误信息（Error Message）**：用一个 `main` 方法依次模拟一笔支付宝回调和一笔微信回调，复现结果 如下：

订单`  NO1001  `付款人：`buyer***@example.com` `Exception in thread "main" java.lang.ClassCastException: class WechatPayment cannot be cast to class AlipayPayment (WechatPayment and AlipayPayment are in unnamed module of loader 'app')`

```
at PaymentCallbackHandler.handle(CallbackDemo.java:22)at CallbackDemo.main(CallbackDemo.java:31)
```

**可能原因（Possible Causes）**：1. 回调处理代码对支付对象做了错误的强制转换；2. 支付对象被创建 成了错误的类型；3. 同一个类被不同的类加载器加载了两次（少见，报错信息中两个类所属的 loader 会 不同）。

**排查过程（Investigation）**：1. 读异常消息： `class WechatPayment cannot be cast to class` `AlipayPayment` ，真实对象是 `WechatPayment` ，代码却想把它当作 `AlipayPayment` 。括号里两个类都属于 `loader 'app'` ，排除原因 3。2. 看栈追踪的第一行“自己的代码”：

`PaymentCallbackHandler.handle(CallbackDemo.java:22)` ，打开第 22 行：

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**Java**

` //  `_处理支付回调：开发者想当然地认为“回调都来自支付宝”_ `void` `handle(Payment payment, String orderNo) {`

 `AlipayPayment alipay = (AlipayPayment) payment;` `     System.out.println( `"订单 "`  + orderNo +  `" 付款人："`  + alipay.buyerAccount()); ` }

3. 第一笔支付宝订单处理成功（输出第一行），第二笔微信订单在强转处失败，与现象吻合，排除原因 2。

### 根本原因（Root Cause）：方法的参数类型是 `Payment` ，说明调用方可能传入任何支付方式，但实现 里隐含了“一定是支付宝”的假设。向下转型在编译期无法验证，只有在运行时遇到 `WechatPayment` 时 才暴露出来。

### 修复（Fix）：把“付款人标识”提升为父类的方法，每种支付方式重写它，回调处理代码不再需要强 转：

**Java**

`class` `Payment` { ` //  `_把“付款人标识”提升为父类的方法，每种支付方式重写它_

 `public` `String` `payerIdentity() {` `return` "未知付款人";

```
    }}
class WechatPayment extends Payment {    @Override
```

 `public` `String` `payerIdentity() {` `return` "微信`  openId oWx***9a" `;

```
    }}
class PaymentCallbackHandler {
    void handle(Payment payment, String orderNo) {
```

 ` //  `_不再强转：交给多态，运行时自动调用正确的实现_ `         System.out.println( `"订单 "`  + orderNo +  `" 付款人："`  + payment.payerIdentity()); ` }

```
}
```

### `AlipayPayment` 同样重写 `payerIdentity()` ，返回支付宝账号。修复后两笔回调都处理成功，输出 订单 ` NO1002  `付款人：微信`  openId oWx***9a ` 。8.4 节会看到更严格的写法：把它声明成抽象方法，强制每个 子类都必须实现。

### 预防（Prevention）：看到对参数做强制转换时，先问“调用方真的只会传这一种类型吗？”；确实需 要向下转型时，用 `instanceof` 模式匹配并处理不匹配的分支；为每种支付方式都编写回调测试。

### 8.4 抽象类 Abstract Class：专门用来被继承的“半成品” MUST KNOW

## 8.4.1 为什么需要抽象类

### 回头看 8.3 节的 `Payment` ，它有三个让人不安的地方：

1. `new Payment()` 是合法的，可现实中不存在“通用支付”这种支付方式。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

2. `channelName()` 返回“通用支付”只是凑数。将来新增 `UnionPayPayment` 时忘了重写它，日志里就会出现 莫名其妙的“通用支付”，编译器不会提醒。
3. 8.3.6 节调试训练中 `payerIdentity()` 默认返回的“未知付款人”，同样是凑数的默认实现。

我们真正想要的是：父类可以写公共代码，但是 **不能被实例化**，并且能 **强制子类实现** 某些方法。这就是抽象 类。

**抽象类（Abstract Class）** 是用 `abstract` 修饰、不能直接 `new` 的类，专门用来被继承。它可以包含 **抽象**

**方法（Abstract Method）**——只有声明、没有方法体、必须由子类实现的方法；也可以像普通类一样包含 字段、构造器和具体方法。

### 8.4.2 abstract 的语法规则

**Java**

| `public` | `abstract` `class` `AbstractPaymentProcessor` |  {  | ` //  ` | _抽象类_ |
| --- | --- | --- | --- | --- |
| ` //  ` | _抽象方法：没有方法体，直接以分号结束_ |  |  |  |
|  | `protected` `abstract` `boolean` `doPay` |  |  | `(String orderNo, BigDecimal amount);` |

```
}
```

规则如下，每一条都由编译器强制检查：

1. **抽象类不能实例化**。 `new AbstractPaymentProcessor()` 的报错：

```
NewAbstract.java:7: error: AbstractPaymentProcessor is abstract; cannot be instantiated        AbstractPaymentProcessor p = new AbstractPaymentProcessor();
                                     ^1 error
```

2. **抽象类可以有构造器、字段、具体方法和静态方法**。构造器虽然不能被 `new` 直接调用，但子类构造器会

通过 `super(...)` 调用它。

3. **含有抽象方法的类必须声明为** `abstract` 。反过来不要求：一个抽象类可以一个抽象方法都没有，只为了 禁止被实例化。
4. **子类必须实现全部抽象方法，否则它自己也必须是抽象类**。漏实现一个：

```
MissingImpl.java:9: error: WechatProcessor is not abstract and does not override abstract method doPay(String,BigDecimal) in AbstractPaymentProcessor
class WechatProcessor extends AbstractPaymentProcessor {^
```

这条报错正是我们想要的效果：新增支付方式时，编译器会逼你写完所有必需的步骤。

5. `abstract` **不能与** `private` **、** `static` **、** `final` **同时使用**。 `abstract` 的意思是“必须被重写”，而这三个

修饰符都意味着“不能被重写”，放在一起自相矛盾，编译器会报 `illegal combination of modifiers:` `abstract and private` （ `static` 、 `final` 同理）。

### 8.4.3 模板方法初识：AbstractPaymentProcessor

每种支付渠道的处理流程其实大同小异：校验参数 → 调用第三方接口 → 处理结果 → 记录支付流水。第 1、 4 步所有渠道完全一样，第 2 步各不相同，第 3 步偶尔不同。如果让每个渠道各写一遍完整流程，迟早有人 忘记校验金额，或者忘记记录流水。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 模板方法模式（Template Method Pattern） 解决的正是这个问题：在父类中定义算法的骨架（有哪些步 骤、按什么顺序执行），把会变化的步骤声明为抽象方法，交给子类实现。

### 校验参数 doPay afterPay

父类实现，所有渠道相同 抽象方法，子类必须实现 钩子方法，子类可选覆盖

### 记录流水

父类实现，所有渠道相同

**TemplateMethodDemo.java** **Java**

import java.math.BigDecimal;

abstract class AbstractPaymentProcessor {

 _// 模板方法：定义流程骨架。声明为 final，子类不能改变步骤顺序_ public final boolean process(String orderNo, BigDecimal amount) { System.out.println("== 处理订单 " + orderNo + "，渠道：" + channelName() + " =="); if (!validate(orderNo, amount)) {

 System.out.println("参数校验失败，终止支付"); return false;

 } boolean success = doPay(orderNo, amount); _// 变化的步骤：交给子类_ afterPay(orderNo, success); _// 钩子方法：子类可选覆盖_ System.out.println("记录支付流水：orderNo=" + orderNo + ", success=" + success); return success;

 }

 _// 不变的步骤：所有渠道都一样，写在父类里_ private boolean validate(String orderNo, BigDecimal amount) { return orderNo != null && !orderNo.isBlank()

 && amount != null && amount.signum() \> 0; }

 protected abstract String channelName();

 protected abstract boolean doPay(String orderNo, BigDecimal amount);

 _// 钩子方法（hook）：给出默认的空实现_ protected void afterPay(String orderNo, boolean success) { }

}

class AlipayProcessor extends AbstractPaymentProcessor { @Override

 protected String channelName() { return "支付宝";

 }

 @Override protected boolean doPay(String orderNo, BigDecimal amount) { System.out.println("调用支付宝开放平台接口，金额 " + amount); return true;

 } }

class CardProcessor extends AbstractPaymentProcessor { private static final BigDecimal SINGLE\_LIMIT = new BigDecimal("5000.00");

 @Override

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 protected String channelName() { return "银行卡";

 }

 @Override protected boolean doPay(String orderNo, BigDecimal amount) { if (amount.compareTo(SINGLE\_LIMIT) \> 0) { System.out.println("超过单笔限额 " + SINGLE\_LIMIT); return false;

 } System.out.println("调用银行卡网关扣款，金额 " + amount); return true;

 }

 @Override protected void afterPay(String orderNo, boolean success) { if (!success) {

 System.out.println("提示用户：请更换支付方式"); }

 } }

public class TemplateMethodDemo { public static void main(String\[\] args) { AbstractPaymentProcessor alipay = new AlipayProcessor(); AbstractPaymentProcessor card = new CardProcessor();

 alipay.process("NO1001", new BigDecimal("99.00")); card.process("NO1002", new BigDecimal("8000.00")); card.process("NO1003", new BigDecimal("-1.00")); }

}

### 运行结果：

== 处理订单 NO1001，渠道：支付宝 == 调用支付宝开放平台接口，金额 99.00

记录支付流水：orderNo=NO1001, success=true == 处理订单 NO1002，渠道：银行卡 ==

超过单笔限额 5000.00 提示用户：请更换支付方式

记录支付流水：orderNo=NO1002, success=false == 处理订单 NO1003，渠道：银行卡 ==

参数校验失败，终止支付

### 每个修饰符都是有意选择的：

- process 是 public final ：它是对外的唯一入口； final 保证子类不能重写它，从而不能跳过校验或打

### 乱步骤顺序。

- validate 是 private ：不变的步骤，子类连看都看不到。
- doPay 、 channelName 是 protected abstract ：子类必须实现；用 protected 是因为它们只是流程中的 一步，不应该被外部直接调用（否则就绕过了校验）。
- afterPay 是带空实现的 protected 方法，叫 **钩子方法（Hook Method）**：默认什么都不做， CardProcessor 选择覆盖它来提示用户。
- main 中的变量类型是 AbstractPaymentProcessor ：调用方面向父类型编程，多态依然成立。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

你会在框架中反复见到这种结构。第 41 章编写 JWT 过滤器时要继承 Spring 的 OncePerRequestFilter ：它 的 doFilter 是 final 的模板方法，负责保证“每个请求只过滤一次”，你只需要实现抽象方法 doFilterInternal 。JDK 的 AbstractList 也是如此：子类只要实现 get 和 size ，就自动获得 indexOf 、 iterator 、 equals 等一大批方法。

**最佳实践** **设计模板方法的四个要点**

1. 骨架方法声明为 final ，防止子类改变流程。
2. 必须变化的步骤用 protected abstract ，可选变化的步骤用带默认实现的钩子方法。
3. 不变的步骤用 private ，不给子类改动的机会。
4. 步骤保持在三到五个。步骤太多、钩子太多，说明一个类承担了太多职责，应当拆分。

### 8.4.4 构造器中调用可重写方法 ADVANCED

模板方法让父类调用子类的实现，这在普通方法中是安全的。但如果在 **构造器** 里这样做，就会掉进一个隐蔽 的陷阱。

**调试训练** **短信发送器一创建就抛出 NullPointerException** **现象（Symptom）**：通知模块中， AbstractNotificationSender 在构造器里调用 init() 做初始化， 子类 SmsNotificationSender 重写 init() 打印短信签名。签名明明通过构造器传入了，可对象一创建 就抛出空指针异常。

**错误信息（Error Message）**：

父类构造器开始执行 Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.trim()" because "this.signature" is null

at SmsNotificationSender.init(CtorTrapDemo.java:23) at AbstractNotificationSender.\<init\>(CtorTrapDemo.java:5)

at SmsNotificationSender.\<init\>(CtorTrapDemo.java:16) at CtorTrapDemo.main(CtorTrapDemo.java:29)

**可能原因（Possible Causes）**：1. 调用方传入的签名就是 null ；2. 子类构造器忘了给 signature 赋 值；3. init() 在 signature 赋值之前就被调用了。

**排查过程（Investigation）**：1. 查看调用方，传入的是 "【MiniMall】" ，不是 null ，排除原因 1。2. 查看子类构造器，确实有 this.signature = signature; ，排除原因 2。3. 自下而上读栈追踪： SmsNotificationSender.\<init\> （子类构造器）→ AbstractNotificationSender.\<init\> （父类构造 器）→ SmsNotificationSender.init 。 \<init\> 是构造器在字节码中的名字。“父类构造器里调用了子 类的方法”正是这个陷阱的特征。代码如下：

**Java**

abstract class AbstractNotificationSender { protected AbstractNotificationSender() {

 System.out.println("父类构造器开始执行"); init(); _// 危险：在构造器中调用可被子类重写的方法_

 } protected void init() {

 }

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

}

class SmsNotificationSender extends AbstractNotificationSender { private final String signature;

 SmsNotificationSender(String signature) { super(); _// 隐式或显式，父类构造器总是先执行_

 this.signature = signature; _// 这一行在 init() 之后才执行_ System.out.println("子类构造器执行完毕，signature = " + this.signature); }

 @Override protected void init() {

 System.out.println("初始化短信签名：" + signature.trim()); }

}

**根本原因（Root Cause）**：8.1.4 节讲过，父类构造器先于子类的字段赋值执行。而动态绑定在构造器 中同样生效——对象从一开始就是 SmsNotificationSender 类型，所以父类构造器调用的 init() 是子 类重写的版本。此时子类构造器的 this.signature = signature; 还没有执行， signature 仍是默认值 null 。连 final 字段都能被观察到“未初始化”的状态，这就是这个陷阱的危险之处。 **修复（Fix）**：父类构造器只初始化父类自己的状态，子类的初始化放在子类构造器中完成：

**Java**

abstract class AbstractNotificationSender {

 protected AbstractNotificationSender() { System.out.println("父类构造器只做自己的事，不调用可重写方法");

 } }

class SmsNotificationSender extends AbstractNotificationSender { private final String signature;

 SmsNotificationSender(String signature) { super();

 this.signature = signature.trim(); _// 在自己的构造器里完成自己的初始化_ System.out.println("短信签名初始化完成：" + this.signature);

 } }

### 修复后的输出为两行： 父类构造器只做自己的事，不调用可重写方法 和 短信签名初始化完成： 【MiniMall】 。

**预防（Prevention）**：构造器中只调用 private 、 static 或 final 方法；确实需要“创建后再初始 化”时，交给工厂方法或框架的生命周期回调（第 28 章的 @PostConstruct 在对象构造和依赖注入完成 之后才执行）；不要忽略 IntelliJ IDEA 的 “Overridable method called during object construction” 警告。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 8.5 接口 Interface：定义契约 MUST KNOW

## 8.5.1 接口是什么

### 抽象类回答“你 是 什么、你们共享什么”；接口回答“你 能做 什么”。

### 接口（Interface） 是一组方法声明的集合，规定实现者必须提供哪些能力，而不规定怎样实现。它是调用方

### 与实现方之间的 契约（Contract）：调用方只依赖契约编程，实现方只负责履行契约，双方互不依赖对方的 具体代码。

### 通俗理解 接口就像电源插座的国家标准

国标规定了插孔的形状、间距和电压。电器厂商按标准做插头，装修师傅按标准装插座，双方从未见过 面，买回来的电器插上就能用。你搬家时换了一家装修公司，冰箱也照样能插。 回到 Java： PaymentService 接口就是“支付插座标准”。 OrderService 只认这个标准；支付宝、微 信、银行卡的实现类各自按标准“做插头”。替换或新增实现，不影响 OrderService 的任何代码。

## 8.5.2 定义、实现与多实现

### 下面以通知渠道为例，一次展示接口的主要语法。 NotificationSender 是通知契约，短信和邮件是它的两个 实现：

**InterfaceDemo.java** **Java**

import java.util.List;

interface NotificationSender {

 String channel(); _// 抽象方法：隐式 public abstract_

 void send(String to, String content);

 _// default 方法（Java 8）：接口新增方法时，老的实现类不用改也能编译_ default void sendBatch(List\<String\> receivers, String content) {

 for (String to : receivers) { send(to, content);

 } logBatch(receivers.size());

 }

 _// static 方法（Java 8）：属于接口本身，用“接口名.方法名”调用_ static String maskPhone(String phone) {

 return phone.substring(0, 3) + "\*\*\*\*" + phone.substring(7); }

 _// private 方法（Java 9）：只供接口内部的 default 方法复用_ private void logBatch(int count) {

 System.out.println(" (" + channel() + " 批量发送结束，共 " + count + " 个接收者)");

 } }

interface Retryable { default int maxRetries() {

 return 3;

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 } }

_// 一个类可以同时实现多个接口_ class SmsNotificationSender implements NotificationSender, Retryable { @Override

 public String channel() { return "SMS";

 }

 @Override public void send(String to, String content) { System.out.println("\[SMS\] " + NotificationSender.maskPhone(to) + "：" + content); }

}

class EmailNotificationSender implements NotificationSender { @Override

 public String channel() { return "EMAIL";

 }

 @Override public void send(String to, String content) { System.out.println("\[EMAIL\] " + to + "：" + content); }

 _// 邮件服务支持一次发给多人：重写 default 方法，用更高效的方式实现_ @Override

 public void sendBatch(List\<String\> receivers, String content) { System.out.println("\[EMAIL\] 群发 " + String.join(", ", receivers) + "：" + content);

 } }

public class InterfaceDemo {

| public | static void main | (String\[\] args) { |
| --- | --- | --- |
|  | NotificationSender |  sms = new SmsNotificationSender(); |
|  | NotificationSender |  email = new EmailNotificationSender(); |

 sms.send("13800001111", "您的验证码是 386521"); sms.sendBatch(List.of("13800001111", "13900002222"), "大促将于今晚 20:00 开始"); email.sendBatch(List.of("a@example.com", "b@example.com"), "您的月度账单已生成");

 _// 同一个对象，可以通过不同的接口类型来“看”它_ SmsNotificationSender smsSender = new SmsNotificationSender(); NotificationSender asSender = smsSender; Retryable asRetryable = smsSender;

 System.out.println(asSender.channel() + " 最多重试 " + asRetryable.maxRetries() + " 次"); }

}

### 运行结果：

\[SMS\] 138\*\*\*\*1111：您的验证码是 386521 \[SMS\] 138\*\*\*\*1111：大促将于今晚 20:00 开始

\[SMS\] 139\*\*\*\*2222：大促将于今晚 20:00 开始 (SMS 批量发送结束，共 2 个接收者)

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二） \[EMAIL\] 群发 a@example.com, b@example.com：您的月度账单已生成

SMS 最多重试 3 次

先看接口最基本的规则：

- 接口中没有方法体的方法隐式为 public abstract ；如果声明字段，隐式为 public static final ，也就 是常量。接口不能有实例字段，也没有构造器，不能被 new 。
- 类用 implements 实现接口，并且必须实现全部抽象方法。实现方法必须写 public ——接口方法本来就 是 public ，少写 public 等于缩小访问权限。报错信息的第一行写的是 cannot implement （8.2.1 节是 cannot override ），源代码行下方的附加说明与 8.2.1 节相同： attempting to assign weaker access privileges; was public 。
- 一个类可以同时实现多个接口（ SmsNotificationSender implements NotificationSender, Retryable ），这弥补了类只能单继承的限制。一个接口也可以继承多个接口，例如 interface RefundablePaymentService extends PaymentService, Refundable { } 。
- 接口是一种类型，可以用来声明变量、参数、返回值和集合元素。 main 的最后几行说明：同一个 SmsNotificationSender 对象，既可以被看作 NotificationSender ，也可以被看作 Retryable ，通过哪 种类型的引用，就只能看到那个接口规定的方法。

### 8.5.3 default、static 与 private 方法

在 Java 8 之前，接口里只能有抽象方法和常量。这带来一个严重的问题：**接口一旦发布就无法扩展**。给接口 加一个抽象方法，所有实现类都会编译失败。JDK 自己就面临这个困境：Java 8 要给 Collection 增加 stream() 、给 Iterable 增加 forEach() ，而世界上有无数个实现了这些接口的类。

于是 Java 8 引入了 **默认方法（default method）**：带方法体的接口方法，实现类自动继承，也可以重写。 上面的 sendBatch 就是例子：假设第一版接口只有 send ，第二版新增 sendBatch 并给出“逐个调用 send ”的默认实现，老的实现类不改也能编译； EmailNotificationSender 则重写它，改用群发能力。 另外两种方法：

- **静态方法（static method，Java 8）** 属于接口本身，只能用“接口名.方法名”调用，例如 NotificationSender.maskPhone(...) 。它 **不会被实现类继承**，也不能通过对象调用，下面两种写法（ s 是 NotificationSender 类型的变量）都无法编译：

StaticIface.java:12: error: cannot find symbol System.out.println(SmsNotificationSender.maskPhone("13800001111"));

 ^ symbol: method maskPhone(String)

 location: class SmsNotificationSender StaticIface.java:14: error: illegal static interface method call

 System.out.println(s.maskPhone("13800001111")); ^

 the receiver expression should be replaced with the type qualifier 'NotificationSender'

- **私有方法（private method，Java 9）** 只在接口内部可见，用来给多个 default 方法抽取公共逻辑（例 如上面的 logBatch ），不会暴露给实现类。

无论哪种方法，接口都 **不能保存状态**（没有实例字段），default 方法要用到对象的数据时，只能借助接口中 的其他方法（例如 sendBatch 调用 send ）来完成，这是它与抽象类的本质区别之一。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 版本说明 接口能力的演进

- Java 8：增加 default 方法和 static 方法。
- Java 9：增加 private 方法（包括 private static 方法）。
- 接口字段始终只能是 public static final 常量，至今没有变化。

### 常见错误 把接口当成“放常量和公共代码的地方”

### 错误写法一：定义 interface OrderConstants { int MAX\_ITEMS = 50; } ，再让业务类 implements

### OrderConstants 以便直接写 MAX\_ITEMS 。

### 后果：“实现接口”本应表示“具备某种能力”，这里却只是为了少写类名。这些常量会污染实现类及 其所有子类的命名空间，而且一旦对外发布就很难删除。

### 错误写法二：往 default 方法里塞大量业务逻辑，把接口当作“可以多继承的抽象类”。

### 后果：接口没有状态，复杂逻辑只能靠层层调用其他方法拼凑，可读性差；多个接口的 default 方法还 可能冲突（8.5.4 节）。

### 正确写法：常量放进 final 工具类（私有构造器，第 7 章）或枚举（8.8 节）；接口只定义契约， default 方法仅用于“给新方法一个合理的默认实现”这类演进场景。

## 8.5.4 default 方法冲突

### 一个类实现的两个接口里有签名相同的 default 方法，编译器无法替你决定用哪一个：

**Java**

interface Auditable { default String describe() {

 return "会记录审计日志"; }

}

interface Retryable { default String describe() {

 return "失败会自动重试"; }

}

class SmsNotificationSender implements Auditable, Retryable { }

DefaultConflict.java:13: error: types Auditable and Retryable are incompatible; class SmsNotificationSender implements Auditable, Retryable {

^ class SmsNotificationSender inherits unrelated defaults for describe() from types Auditable and Retryable 1 error

### 解决办法是在实现类中重写这个方法，需要时用 接口名.super.方法名() 明确调用某个接口的默认实现：

**Java**

class SmsNotificationSender implements Auditable, Retryable { @Override

 public String describe() {

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 _// 用“接口名.super.方法名()”明确调用某个接口的 default 实现_ return Auditable.super.describe() + "，" + Retryable.super.describe();

 } }

### 运行 new SmsNotificationSender().describe() 的输出是 会记录审计日志，失败会自动重试 。Java 判断方法 来源的完整规则有三条：

1. **类优先**：父类（或本类）中的具体方法，优先于任何接口的 default 方法。
2. **更具体的接口优先**：如果接口 B 继承了接口 A 并重写了 A 的 default 方法，实现类得到的是 B 的版本。
3. 以上两条都无法决定时，实现类 **必须** 自己重写，否则编译失败。

## 8.5.5 面向接口编程

### 现在把接口放回 MiniMall 的下单流程。下面是很多初学者的第一版写法：

**Java**

public class OrderService { _// 直接依赖具体类：OrderService 自己决定了“用支付宝”_

 private final AlipayPaymentService paymentService = new AlipayPaymentService();

 public void payOrder(String orderNo, BigDecimal amount) { paymentService.pay(orderNo, amount);

 } }

### 它能运行，但隐患很多：

- **难以扩展**：接入微信支付就得修改 OrderService ，很快演变成越来越长的 if ... else if ... 。
- **难以测试**：单元测试时它会真的去调用支付宝的接口。
- **耦合过紧**：支付宝 SDK 的任何变化，都可能波及订单逻辑。

### 改成依赖接口：

**Java**

public class OrderService { private final PaymentService paymentService; _// 字段类型是接口_

 public OrderService(PaymentService paymentService) { _// 具体实现由外部传入_ this.paymentService = paymentService;

 }

 public void payOrder(String orderNo, BigDecimal amount) { paymentService.pay(orderNo, amount); _// 多态：运行时执行真实实现_

 } }

_// 由“组装者”决定用哪个实现：_ _// new OrderService(new AlipayPaymentService())_

_// new OrderService(new CardPaymentService())_

### 这就是 面向接口编程（Programming to an Interface）：声明字段、参数、返回值时使用接口类型，具体

### 用哪个实现由外部决定。而“对象不自己创建依赖，由外部通过构造器传进来”的做法叫 依赖注入 （Dependency Injection，DI），通过构造器传入的方式叫 构造器注入（Constructor Injection）。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**OrderService**

-PaymentService paymentService

+payOrder(orderNo, amount) : void

只依赖接口

«interface» **PaymentService**

+channel() : String +pay(orderNo, amount) : String

**AlipayPaymentService** **WechatPayPaymentService** **CardPaymentService**

图中虚线空心三角表示“实现接口”，实线箭头表示“持有并使用”（UML 中叫关联，这里就是 `OrderService` 对接口的依赖）。注意 `OrderService` 只有一条箭头，指向接口；它和三个实现类之间没有任 何连线。

**最佳实践** **依赖注入的标准写法**

1. 依赖声明为 `private final` 字段，类型用接口（或抽象类型）。
2. 通过构造器传入依赖，并把构造器参数写全，让人一眼看出这个类依赖什么。
3. 类内部不 `new` 任何“可替换的”依赖。

这正是本书全程使用的构造器注入风格（第 28 章起由 Spring 自动完成传参）。

### 8.5.6 为什么 Spring 依赖注入大量依赖接口

第 28 章开始，Spring 会接管“创建对象、把依赖传进构造器”的工作。到时你会发现，被注入的类型很多

都是接口，原因有四个：

1. **可替换**：同一个接口有多个实现，按配置或场景切换（本地用模拟短信，生产用真实服务商），使用方代 码不变。
2. **可测试**：测试时注入假的实现（测试替身），不必连接真实的支付平台。第 49 章的 Mockito 能自动生成 这种假实现。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

3. **可代理**： `@Transactional` 、日志、权限检查等功能，是 Spring 在你的对象外面包一层 **代理对象** 实现的 （第 29、39 章）。JDK 动态代理只能基于接口生成代理（第 14 章）；另一种 CGLIB 代理则在运行时生 成一个 **子类** 并重写你的方法——又回到了本章的继承与重写，这也是 `final` 类和 `final` 方法无法被 CGLIB 代理的原因。
4. **解耦与分工**：团队可以先约定接口，再并行开发调用方和实现方。

**开发者思维** **是不是每个类都要先抽一个接口？**

不是。本书 MiniMall 中的 `ProductService` 、 `OrderService` 等业务 Service 直接写成具体类（第 32 章

会讨论 `XxxService` + `XxxServiceImpl` 写法的来龙去脉和利弊）。

接口留给真正需要它的地方：**有多种实现**（支付渠道、通知渠道、文件存储的本地与云端实现），或者 **需要隔离外部系统**（第三方 API、短信服务商）。一个只有一个实现、而且看不出将来会有第二个实现 的接口，只会让读代码的人多跳转一次。Spring 也不强制使用接口：没有接口的具体类同样可以被注 入、被代理、被 Mockito 模拟。

### 8.6 抽象类 vs 接口 MUST KNOW

### 8.6.1 对比表

| **对比项** | **抽象类** | **接口** |
| --- | --- | --- |
| 关键字 | `abstract class` ，子类用 `extends` | `interface` ，实现类用 `implements` |
| 数量限制 | 一个类只能继承一个 | 一个类可以实现多个 |
| 字段 | 可以有实例字段（保存状态） | 只能有 `public static final` 常量 |
| 构造器 | 有，供子类 `super(...)` 调用 | 没有 |
| 方法 | 抽象方法 + 任意具体方法 | 抽象方法 + default、static、private 方法 |
| 方法访问权限 | 可以是 `protected` 、包访问等 | 抽象方法和 default 方法一律 `public` |
| 设计含义 | is-a：“是什么”，共享状态与流程 | can-do：“能做什么”，定义契约 |
| 演进影响 | 新增具体方法，子类自动获得 | 新增抽象方法会破坏所有实现类，需用 default 缓解 |
| 典型例子 | `AbstractPaymentProcessor` 、 `AbstractList` | `PaymentService` 、 `Comparable` 、 `Runnable` |

**面试提示** **面试中怎样回答“抽象类和接口有什么区别”**

不要只背语法差异。先讲设计含义，再讲关键语法差异，最后讲怎么选，并举项目中的例子（参考答案 见 8.14 节 Q3）。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 8.6.2 选择原则

要为一组类抽取共同点

只是想复用一段代码？

是 否

用组合：持有工具对象 只是几个固定的取值？

见 8.7 节

是 否

用枚举 先定义接口，描述能做什么

见 8.8 节

多个实现要共享字段或固定流 程？

是 否

再加一个抽象骨架类实现该接口 实现类直接实现接口

可以把它总结成四句话：

1. **默认优先接口**：需要定义能力、需要多个实现、需要被替换或被模拟的依赖，先定义接口。
2. **需要共享状态或流程时，再加抽象类**。最常见的组合是“接口 + 抽象骨架类 + 具体实现”：本章迷你项

目的 `PaymentService` ← `AbstractPaymentService` ← `AlipayPaymentService` ，JDK 的 `List` ← `AbstractList` ← `ArrayList` ，都是这种结构。调用方只依赖接口，实现方从骨架类继承公共代码。

3. **只想复用代码，用组合**，不要为了复用而继承（8.7 节）。
4. **只是有限的几个固定取值，用枚举**（8.8 节）。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 8.7 组合优于继承（Composition over Inheritance） MUST KNOW

## 8.7.1 继承滥用的代价

### 假设你需要一个“只接受数量大于 0 的订单明细”的列表。一个很自然的想法是：继承 ArrayList ，重写

### add 加上校验。

**InheritListDemo.java（OrderItem 是只有商品名和数量的简单类，省略）** **Java**

_// 想法：继承 ArrayList，重写 add 加上校验，就得到“只接受合法明细的列表”_ class ValidatedItemList extends ArrayList\<OrderItem\> {

 @Override public boolean add(OrderItem item) {

 if (item.getQuantity() \<= 0) { throw new IllegalArgumentException("数量必须大于 0：" + item);

 } return super.add(item);

 } }

public class InheritListDemo { public static void main(String\[\] args) {

 ValidatedItemList items = new ValidatedItemList(); items.add(new OrderItem("机械键盘", 1));

 try { items.add(new OrderItem("鼠标垫", 0));

 } catch (IllegalArgumentException e) { System.out.println("add 被拦截：" + e.getMessage());

 }

 items.addAll(List.of(new OrderItem("显示器", -2))); _// 没有经过 add_ items.add(0, new OrderItem("耳机", 0)); _// 另一个重载的 add(int, E)_ items.set(1, new OrderItem("键帽", -5)); _// set 也能塞进非法数据_

 System.out.println("最终列表：" + items); }

}

### 运行结果：

add 被拦截：数量必须大于 0：鼠标垫 x0 最终列表：\[耳机 x0, 键帽 x-5, 显示器 x-2\]

### 校验只拦住了一次，最终列表里的三项 全都不合法（ set(1, ...) 把合法的“机械键盘”替换掉了）。问题

### 出在哪里？

- **继承暴露了父类的全部公开方法**。 ArrayList 有 add(E) 、 add(int, E) 、 addAll 、 set 、 replaceAll 、 迭代器的 add ……任何一个都能绕过校验。子类要么全部重写，要么留下漏洞；你也无法“隐藏”父类的 public 方法。
- **子类依赖父类的实现细节**。 ArrayList.addAll 内部不调用 add ，所以重写 add 拦不住 addAll ；而 HashSet 继承来的 addAll 内部恰恰会逐个调用 add （练习 8-8 会看到它造成的另一种 Bug）。这些细 节没有写进接口契约，JDK 升级时还可能改变。父类一改，子类就坏，这叫 **脆弱基类问题（Fragile Base** **Class Problem）**。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 继承是最强的耦合，而且只有一次机会： ValidatedItemList 继承了 ArrayList ，就不能再继承别的类 了。

### 连 JDK 自己也犯过这种错误： java.util.Stack 继承了 Vector ，于是你可以对一个“栈”调用 add(0, x) 在栈底插入元素，破坏了栈“只能操作栈顶”的语义； Properties 继承了 Hashtable ，于是可以往配置里放 入非字符串的值。这两个类至今仍为了兼容性保留着这些设计。

## 8.7.2 改用组合：has-a 与转发

### 组合（Composition） 指在一个类中持有另一个对象作为字段（has-a，“有一个”），把部分工作 转发 （Forwarding） 给它，也叫 委托（Delegation）。用组合重写上面的需求：

**ComposeListDemo.java（OrderItem 同上，省略）** **Java**

_// 组合：OrderItems “有一个”（has-a）List，只暴露业务需要的操作_ class OrderItems {

 private final List\<OrderItem\> items = new ArrayList\<\>();

 public void add(OrderItem item) { validate(item);

 items.add(item); _// 转发（forwarding）给内部的 List_ }

 public void addAll(List\<OrderItem\> newItems) { for (OrderItem item : newItems) {

 validate(item); _// 先全部校验，再一次性加入，避免“加了一半”_ }

 items.addAll(newItems); }

| private |  | void validate(OrderItem item) { |
| --- | --- | --- |
| if |  |  (item.getQuantity() \<= 0) { |
|  |  | throw new IllegalArgumentException("数量必须大于 0：" + item); |

 } }

 public int size() { return items.size();

 }

 public List\<OrderItem\> asList() { return List.copyOf(items); _// 返回只读副本，外部无法绕过校验修改内部列表_ }

}

public class ComposeListDemo { public static void main(String\[\] args) {

 OrderItems items = new OrderItems(); items.add(new OrderItem("机械键盘", 1));

 try { items.addAll(List.of(new OrderItem("显示器", -2))); } catch (IllegalArgumentException e) {

 System.out.println("addAll 被拦截：" + e.getMessage()); }

 try { items.asList().add(new OrderItem("耳机", 0));

 } catch (UnsupportedOperationException e) { System.out.println("只读副本不允许修改：" + e.getClass().getSimpleName()); }

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

`         System.out.println( `"最终列表："`  + items.asList() ` + "，共 "`  + items.size() +  `" 项"`);`

```
    }}
```

运行结果：

` addAll  `被拦截：数量必须大于`  0 `：显示器`  x-2 ` 只读副本不允许修改：`UnsupportedOperationException`

最终列表：\[机械键盘`  x1] `，共`  1  `项

组合版本的优势一目了然：

- **入口由你决定**： `OrderItems` 只提供业务需要的 `add` 、 `addAll` 、 `size` 、 `asList` ，所有写入都经过

`validate` ，不存在“漏掉的入口”。

- **不依赖父类的实现细节**：只使用 `List` 的公开契约，JDK 怎么实现 `addAll` 都与它无关。
- **可以随时更换内部实现**：把 `ArrayList` 换成别的结构，甚至换成数据库，调用方毫无感知。
- **不占用继承名额**： `OrderItems` 将来仍然可以继承其他类、实现任意接口。

**OrderItems**

**ArrayList\<OrderItem\>** -List items

+add(item) : void +addAll(newItems) : void +asList() : List

继承，暴露父类全部方法 组合，只暴露需要的方法

**ValidatedItemList** «interface»

**List\<OrderItem\>**

+add(item) : boolean

（图中空心三角表示继承，实心菱形表示组合。）

组合并不只用于集合。 `OrderService` 持有一个 `PaymentService` 字段，就是组合；再加上“字段类型是接

口、具体实现可替换”，这就是 **策略模式（Strategy Pattern）**——把一组可互换的算法分别封装起来，第 56 章会系统介绍。练习 8-16 还会用组合实现给通知加上自动重试的“装饰器”。

### 8.7.3 什么时候继承仍然合适

“组合优于继承”不是“禁止继承”。满足下面条件时，继承是合适的：

1. **真正的 is-a，并且满足里氏替换原则（Liskov Substitution Principle，LSP）**：任何使用父类对象的地 方，换成子类对象都能正常工作（第 55 章）。 `Stack` 继承 `Vector` 恰恰违反了这一点。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

2. **父类专门为继承而设计**，并且写明了扩展点：模板方法、框架提供的基类。第 11 章的 `BusinessException extends RuntimeException` 、第 41 章的 `JwtAuthenticationFilter extends` `OncePerRequestFilter` ，都是标准用法。
3. **父类与子类由同一个团队维护**，父类的实现细节变化时，子类能及时同步。

**开发者思维** **实体公共父类 BaseEntity 算不算继承滥用？**

8.1 节的 `BaseEntity` 是可以接受的：它只放 `id` 、 `createdAt` 、 `updatedAt` 这些所有实体都有、而且极 少变化的字段；层次只有一层；“商品是一个实体”也说得通。

危险信号是有人开始往里面塞业务行为，比如 `calculateDiscount()` 、 `sendNotification()` ——这些行

为并不属于“所有实体”。一旦看到父类越来越胖、子类不得不重写一堆用不上的方法，就该把这些行 为拆出去，改用组合。

**最佳实践** **继承与组合的使用建议**

- 想复用代码时，先考虑组合（把对方作为字段持有，转发调用）。
- 允许继承的类要“为继承而设计”：明确哪些方法可以重写、重写时要遵守什么约定，并写进文档注 释。
- 不是为继承而设计的类，声明为 `final` 。
- 继承层次保持浅：业务代码中超过三层的继承链，几乎总是设计出了问题。

### 8.8 枚举 Enum：把有限的取值变成类型 MUST KNOW

### 8.8.1 为什么需要枚举

订单状态只有六种可能。如果用字符串表示，代码通常是这样的：

**Java**

` order.setStatus("PIAD");                  `` //  `_拼写错误，编译照样通过_ ` if (order.getStatus().equals("paid")) {   `` //  `_大小写不一致，永远为_`  false `

```
    // ……}
```

`void` ` cancel(String status) { }            `` //  `_参数可以传入任意字符串_

第 7 章的 `Order` 和 `User` 用 `static final String` 常量表示状态，消除了拼写错误，但参数类型仍然是

`String` ，调用方照样可以传入 `"HELLO"` 。用 `int` 常量（1 表示待支付、2 表示已支付……）更糟糕：日志里 只有一串看不懂的数字。

**枚举（Enum）** 是一种特殊的类，它的全部实例在编译期就固定为有限的几个常量。一个变量的类型是 `OrderStatus` ，它的值就只能是这几个常量之一（或者 `null` ），其他任何值都无法通过编译。

**通俗理解** **枚举就像表单里的下拉框**

让用户在文本框里手填“订单状态”，你会收到“已付款”“付了”“paid”“PAID ”等各种写法；改 成下拉框，用户只能从固定的几个选项里选，后台拿到的数据永远规范。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 回到 Java： String 类型的参数相当于文本框， OrderStatus 类型的参数相当于下拉框——非法值在编 译期就被挡在门外。同理，第 7 章 User 的状态常量应改为 enum UserStatus { ACTIVE, DISABLED } ， 商品状态则是 ProductStatus （练习 8-10）。

## 8.8.2 枚举基础

**EnumBasicDemo.java** **Java**

enum OrderStatus { PENDING\_PAYMENT, PAID, SHIPPED, COMPLETED, CANCELLED, REFUNDED

}

public class EnumBasicDemo { public static void main(String\[\] args) {

 OrderStatus status = OrderStatus.PAID;

 System.out.println("toString : " + status); _// 默认等于 name()_ System.out.println("name() : " + status.name()); _// 常量名_

 System.out.println("ordinal() : " + status.ordinal()); _// 声明顺序，从 0 开始_ System.out.println("== 比较 : " + (status == OrderStatus.PAID));

 System.out.println("valueOf : " + OrderStatus.valueOf("SHIPPED")); System.out.println("compareTo : " + status.compareTo(OrderStatus.COMPLETED));

 System.out.print("values() : "); for (OrderStatus s : OrderStatus.values()) {

 System.out.print(s + " "); }

 System.out.println(); }

}

### 运行结果：

toString : PAID name() : PAID

ordinal() : 1 == 比较 : true

valueOf : SHIPPED compareTo : -2

values() : PENDING\_PAYMENT PAID SHIPPED COMPLETED CANCELLED REFUNDED

- 每个枚举常量都是一个对象，并且在整个 JVM 中只有一个，所以比较枚举直接用 == ，既安全又高效 （ == 遇到 null 也不会抛异常）。
- name() 返回常量名； toString() 默认也返回常量名，但可以被重写，所以需要“稳定的名字”时用

### name() 。

- ordinal() 返回声明顺序（从 0 开始）， compareTo 就是按它比较的： PAID （1）比 COMPLETED （3）小 2。它依赖声明顺序，8.8.7 节会说明为什么不能把它存进数据库。
- values() 返回所有常量组成的数组， valueOf(String) 按常量名查找对应的常量。

## 8.8.3 带字段、构造器与方法的枚举

### 枚举不只是“一组名字”，它是一个完整的类，可以有字段、构造器和方法。给订单状态加上中文描述和“能 否取消”：

| Java 后端开发完整自学教材 · 第一卷（中） | 第 8 章 面向对象（二） |
| --- | --- |
| **EnumFieldDemo.java** | **Java** |
| enum OrderStatus { |  |

 PENDING\_PAYMENT("待支付", true), PAID("已支付", false),

 SHIPPED("已发货", false), COMPLETED("已完成", false),

 CANCELLED("已取消", false), REFUNDED("已退款", false); _// 常量列表后面有字段/方法时，这里的分号不能省_

 private final String description; private final boolean cancellable;

 _// 枚举的构造器隐式为 private，外部无法 new_ OrderStatus(String description, boolean cancellable) { this.description = description; this.cancellable = cancellable; }

 public String getDescription() { return description;

 }

 public boolean isCancellable() { return cancellable;

 } }

public class EnumFieldDemo {

 static void cancel(String orderNo, OrderStatus current) { if (!current.isCancellable()) { System.out.println("订单 " + orderNo + " " + current.getDescription() + "，不能取消");

 return; }

 System.out.println("订单 " + orderNo + " 已取消"); }

 public static void main(String\[\] args) { for (OrderStatus s : OrderStatus.values()) { System.out.println(s + " -\> " + s.getDescription() + "，可取消：" + s.isCancellable()); }

 cancel("NO1001", OrderStatus.PENDING\_PAYMENT); cancel("NO1002", OrderStatus.SHIPPED); }

}

### 运行结果：

PENDING\_PAYMENT -\> 待支付，可取消：true PAID -\> 已支付，可取消：false

SHIPPED -\> 已发货，可取消：false COMPLETED -\> 已完成，可取消：false

CANCELLED -\> 已取消，可取消：false REFUNDED -\> 已退款，可取消：false

订单 NO1001 已取消 订单 NO1002 已发货，不能取消

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 语法要点：常量后面的括号就是构造器参数， PAID("已支付", false) 相当于用这两个参数创建 PAID 这个唯 一的对象；构造器隐式为 private ，写成 public 会报 modifier public not allowed here ；常量列表必须 写在最前面，后面还有其他成员时以分号结束。

### 这样做的好处是 数据跟着常量走：中文描述、业务属性都定义在枚举里， cancel 方法不需要写“如果是待支

### 付就……”的判断，新增状态时也只需要改枚举这一个地方。

### 常见错误 给枚举加可变字段或 setter

### 错误写法：在枚举里声明 private String description; 并提供 setDescription(...) ，在某个接口里 根据语言环境修改描述。

### 后果：枚举常量是整个 JVM 共享的单例，修改它的字段等于修改全局状态。Web 应用中多个请求线程

### 同时修改，A 用户会看到 B 用户的语言（第 16 章线程安全）。

### 正确写法：枚举的字段一律 private final ，只在构造器中赋值。需要多语言文案时，用枚举的 name() 作为 key 去查国际化资源，而不是修改枚举本身。

## 8.8.4 switch 与枚举

| 枚举和 switch 是天然的搭档。第 5 章学过两种  | switch | ，用在枚举上的区别很值得注意： |  |
| --- | --- | --- | --- |
| **EnumSwitchDemo.java** |  |  | **Java** |
| enum OrderStatus { |  |  |  |

 PENDING\_PAYMENT, PAID, SHIPPED, COMPLETED, CANCELLED, REFUNDED }

| public | class EnumSwitchDemo { |  |
| --- | --- | --- |
| _//_  | _传统 switch 语句：case_  | _后直接写常量名；每个分支别忘了 break/return_ |
| static | String buttonTextOld | (OrderStatus status) { |

| static String | buttonTextOld(OrderStatus status) { |
| --- | --- |
| switch (status) { |  |
| case |  PENDING\_PAYMENT: |
| return | "去支付"; |
| case PAID: |  |
| return | "提醒发货"; |
| case SHIPPED: |  |
| return | "确认收货"; |
| default: |  |
| return | "查看详情"; |

 } }

 _// Java 14 switch 表达式：箭头语法，不会穿透，覆盖全部常量时不需要 default_ static String buttonText(OrderStatus status) {

 return switch (status) { case PENDING\_PAYMENT -\> "去支付";

 case PAID -\> "提醒发货"; case SHIPPED -\> "确认收货";

 case COMPLETED -\> "去评价"; case CANCELLED, REFUNDED -\> "再次购买";

 }; }

 public static void main(String\[\] args) { for (OrderStatus s : OrderStatus.values()) {

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 System.out.println(s + "：" + buttonTextOld(s) + " / " + buttonText(s)); }

 } }

### 运行结果：

PENDING\_PAYMENT：去支付 / 去支付 PAID：提醒发货 / 提醒发货

SHIPPED：确认收货 / 确认收货 COMPLETED：查看详情 / 去评价

| CANCELLED：查看详情 |  /  | 再次购买 |  |  |
| --- | --- | --- | --- | --- |
| REFUNDED：查看详情 |  / 再次购买 |  |  |  |
|  | switch 表达式有一个对后端开发极有价值的特性： |  | **穷举检查（Exhaustiveness Check）** | ，也就是第 5 章 |
| 5.2.5 节说的穷尽性。如果  |  | case |  没有覆盖全部枚举常量、又没有 default | ，编译直接失败。设想产品经理新 |
| 增了 REFUNDED |  |  状态，而某处代码还没有处理它： |  |  |
|  |  |  |  | **Java** |
| return switch |  (status) { |  |  |  |

 case PENDING\_PAYMENT -\> "去支付"; case PAID -\> "提醒发货";

 case SHIPPED -\> "确认收货"; case COMPLETED -\> "去评价";

 case CANCELLED -\> "再次购买"; _// 漏掉了 REFUNDED_ };

SwitchMissing.java:7: error: the switch expression does not cover all possible input values return switch (status) {

 ^ 1 error

### 这个编译错误是在帮你：新增一个状态后，编译器会把 所有 需要处理它的 switch 表达式逐一指出来，一个

### 都漏不掉。反过来，如果你习惯性地写上 default ，就主动放弃了这层保护——新状态会悄悄落进 default 分支，就像上面 buttonTextOld 把“已完成”显示成“查看详情”一样。

## 8.8.5 valueOf 的异常与安全解析

### 枚举在系统内部很安全，但数据总要从外部进来：HTTP 请求参数、JSON 请求体、数据库字段、配置文件。

### 把字符串转换为枚举的那一刻，是最容易出错的地方。

### 调试训练 查询“已支付订单”的接口报 500 错误

### 现象（Symptom）：前端调用 GET /api/orders?status=paid 查询已支付订单，接口返回 500。后端 同事用 Postman 测试时传的是 status=PAID ，一切正常。

### 错误信息（Error Message）：本章还没有引入 Web 框架，这里用一个 main 方法模拟收到 status=paid 参数，复现出的异常如下：

Exception in thread "main" java.lang.IllegalArgumentException: No enum constant com.example.minimall.entity.OrderStatus.paid

at java.base/java.lang.Enum.valueOf(Enum.java:293) at com.example.minimall.entity.OrderStatus.valueOf(OrderStatus.java:3) at com.example.minimall.OrderQueryDemo.main(OrderQueryDemo.java:9)

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**可能原因（Possible Causes）**：1. 前端传的值和枚举常量名大小写不一致；2. 参数前后带有空格；3. 前端使用了后端根本不存在的状态值。

**排查过程（Investigation）**：1. 读异常消息： `No enum constant ...OrderStatus.paid` ，消息末尾的 `paid` 就是实际传入的值，是小写的。2. 看栈追踪：异常从 `Enum.valueOf` 抛出，调用者是我们代码中的 `OrderStatus.valueOf(statusParam)` 。3. 查阅 `valueOf` 的语义：它按常量名 **精确匹配**，区分大小写， 不会去除空格；传入 `null` 时抛出的则是 `NullPointerException: Name is null` 。 **根本原因（Root Cause）**：用 `valueOf` 直接解析外部输入。前后端没有约定大小写，而 `valueOf` 对 `"paid"` 和 `"PAID"` 一视同仁地要求精确匹配；未捕获的 `IllegalArgumentException` 一路抛到框架，变 成了 500。

**修复（Fix）**：在枚举中提供一个宽容的解析方法，在系统边界统一使用它：

**Java**

` /**  `_宽容地解析外部输入：忽略首尾空格和大小写，失败时给出清晰的错误信息。_`  */ `

| `public` | `static` `OrderStatus` `fromCode(String code) {` |
| --- | --- |
| `if` | `  (code == null || code.isBlank()) { ` |
|  | `throw` `new` `IllegalArgumentException`("订单状态不能为空"`);` |

```
    }
    String normalized = code.strip().toUpperCase(Locale.ROOT);
    for (OrderStatus status : values()) {
        if (status.name().equals(normalized)) {
            return status;        }
```

 } `throw` `new` `IllegalArgumentException`("未知的订单状态："`  + code `

 + "，可选值："`  + Arrays.toString(values())); ` }

`OrderStatus.fromCode("paid")` 和 `fromCode(" Shipped ")` 分别得到 `PAID` 和 `SHIPPED` ； `fromCode("unpaid")` 抛出 未知的订单状态：`unpaid`，可选值：`[PENDING_PAYMENT, PAID, ...]` ，调用方 一看就知道该传什么。 `toUpperCase(Locale.ROOT)` 指定了与地区无关的转换规则，避免在土耳其语等特 殊地区设置下把 `i` 转成带点的大写字母，导致匹配失败。

**预防（Prevention）**：外部输入一律经过 `fromCode` 这类方法解析，不直接调用 `valueOf` ；接口文档写 明可选值；解析失败应当返回 400（参数错误）而不是 500。第 31 章你会看到，Spring MVC 和 Jackson 默认也是区分大小写地按常量名匹配，转换失败时返回 400；第 35 章用全局异常处理器把参 数解析失败这类错误转换为统一的错误响应，并在 35.7.5 节讨论为什么不把所有

`IllegalArgumentException` 都映射成 400。

### 8.8.6 用枚举实现状态流转校验 canTransitionTo

订单状态不是想变就能变的。按照 MiniMall 的业务规则，状态只能沿下图的箭头流转：

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 创建订单

### PENDING\_PAYMENT

### 支付成功

### PAID

| 商家发货 |  | 用户取消或超时未付 |
| --- | --- | --- |
| SHIPPED | 退款 |  |
| 确认收货 |  |  |
| COMPLETED | REFUNDED | CANCELLED |

### 第 7 章的 Order 在 pay() 、 cancel() 中各自判断 PENDING\_PAYMENT.equals(status) 。状态一多，“已发货 不能取消”“已取消不能再支付”这类规则就会散落在各个方法里，迟早遗漏。更好的做法是让枚举自己回答 “我能不能变成那个状态”：

**src/com/example/minimall/entity/OrderStatus.java** **Java**

package com.example.minimall.entity;

import java.util.Arrays; import java.util.Locale;

public enum OrderStatus { PENDING\_PAYMENT("待支付"),

 PAID("已支付"), SHIPPED("已发货"),

 COMPLETED("已完成"), CANCELLED("已取消"),

 REFUNDED("已退款");

 private final String description;

 OrderStatus(String description) { this.description = description;

 }

 public String getDescription() { return description;

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 }

 _/\*\* 状态机规则：当前状态能否流转到目标状态。 \*/_ public boolean canTransitionTo(OrderStatus target) {

 return switch (this) { case PENDING\_PAYMENT -\> target == PAID \|\| target == CANCELLED; case PAID -\> target == SHIPPED \|\| target == REFUNDED; case SHIPPED -\> target == COMPLETED;

 case COMPLETED, CANCELLED, REFUNDED -\> false; _// 终态，不能再变化_ };

 }

 _/\*\* “能否取消”不再单独存一个字段，而是由状态机规则推导，规则只写一处。 \*/_ public boolean isCancellable() {

 return canTransitionTo(CANCELLED); }

 _/\*\* 宽容地解析外部输入：忽略首尾空格和大小写，失败时给出清晰的错误信息。 \*/_ 

| public | static OrderStatus fromCode(String code) { |
| --- | --- |
| if |  (code == null \|\| code.isBlank()) { |
|  | throw new IllegalArgumentException("订单状态不能为空"); |

 } String normalized = code.strip().toUpperCase(Locale.ROOT); for (OrderStatus status : values()) {

 if (status.name().equals(normalized)) { return status;

 } }

 throw new IllegalArgumentException("未知的订单状态：" + code + "，可选值：" + Arrays.toString(values())); }

}

### 注意 isCancellable() 的变化：8.8.3 节用一个 cancellable 字段保存“能否取消”，现在改为由 canTransitionTo(CANCELLED) 推导。同一条业务规则如果在两个地方表达，迟早会出现一处改了、另一处忘 了改的情况。

### 再让 Order 实体把所有状态变化都收口到一个方法里。注意它 没有 setStatus （为了聚焦状态流转，这里省 略了第 7 章记录的 paidAt 、 cancelledAt ；实际项目中 pay() 、 cancel() 这类表达业务意图的方法仍然保 留，它们在内部调用 changeStatus 并记录时间）：

**src/com/example/minimall/entity/Order.java** **Java**

package com.example.minimall.entity;

import java.math.BigDecimal;

public class Order { private final Long id;

 private final String orderNo; private final Long userId;

 private final BigDecimal totalAmount; private OrderStatus status;

 public Order(Long id, String orderNo, Long userId, BigDecimal totalAmount) { this.id = id;

 this.orderNo = orderNo; this.userId = userId;

 this.totalAmount = totalAmount; this.status = OrderStatus.PENDING\_PAYMENT; _// 新订单一律从“待支付”开始_

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 }

 _/\*\* 所有状态变化都必须经过这里，非法流转直接拒绝。 \*/_ public void changeStatus(OrderStatus target) { if (!status.canTransitionTo(target)) { String message = String.format("订单 %s 不能从【%s】变为【%s】", orderNo, status.getDescription(), target.getDescription()); throw new IllegalStateException(message); }

 this.status = target; }

 public Long getId() { return id;

 }

 public String getOrderNo() { return orderNo;

 }

 public Long getUserId() { return userId;

 }

 public BigDecimal getTotalAmount() { return totalAmount;

 }

 public OrderStatus getStatus() { return status;

 } }

### 用一个演示程序验证这套规则（ OrderStatusFlowDemo 位于 com.example.minimall 包，这里只列出 main 方 法和辅助方法）：

**src/com/example/minimall/OrderStatusFlowDemo.java（节选）** **Java**

public static void main(String\[\] args) { _// 1. 打印完整的状态机规则_

 for (OrderStatus from : OrderStatus.values()) { List\<String\> next = new ArrayList\<\>(); for (OrderStatus to : OrderStatus.values()) { if (from.canTransitionTo(to)) {

 next.add(to.getDescription()); }

 } System.out.println(from.getDescription() + " -\> " + next); }

 _// 2. 一个订单的正常生命周期，以及两次非法操作_ Order order = new Order(1L, "NO20260301001", 42L, new BigDecimal("398.00")); order.changeStatus(OrderStatus.PAID);

 order.changeStatus(OrderStatus.SHIPPED); tryChange(order, OrderStatus.CANCELLED); order.changeStatus(OrderStatus.COMPLETED); tryChange(order, OrderStatus.REFUNDED);

 System.out.println("最终状态：" + order.getStatus().getDescription());

 _// 3. 解析外部输入_ System.out.println(OrderStatus.fromCode("paid"));

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 System.out.println(OrderStatus.fromCode(" Shipped ")); try {

 OrderStatus.fromCode("unpaid"); } catch (IllegalArgumentException e) {

 System.out.println(e.getMessage()); }

}

private static void tryChange(Order order, OrderStatus target) { try {

 order.changeStatus(target); } catch (IllegalStateException e) {

 System.out.println("拒绝：" + e.getMessage()); }

}

### 在 src 的上一级目录编译并运行（PowerShell 中用 Get-ChildItem 收集所有源文件；Git Bash 或 macOS/Linux 中把括号部分换成 $(find src -name "\*.java") 即可）：

**PowerShell**

javac -encoding UTF-8 -d out (Get-ChildItem -Path src -Recurse -Filter \*.java).FullName java -cp out com.example.minimall.OrderStatusFlowDemo

### 运行结果：

待支付 -\> \[已支付, 已取消\] 已支付 -\> \[已发货, 已退款\]

已发货 -\> \[已完成\] 已完成 -\> \[\]

已取消 -\> \[\] 已退款 -\> \[\]

拒绝：订单 NO20260301001 不能从【已发货】变为【已取消】 拒绝：订单 NO20260301001 不能从【已完成】变为【已退款】

最终状态：已完成 PAID

SHIPPED 未知的订单状态：unpaid，可选值：\[PENDING\_PAYMENT, PAID, SHIPPED, COMPLETED, CANCELLED, REFUNDED\]

### 前六行由 canTransitionTo 推导出来，与状态图完全一致。这套设计有三个关键点：

1. **规则集中**：所有流转规则写在枚举的一个方法里，测试它只需要遍历 6 × 6 种组合。
2. **入口唯一**： Order 不提供 setStatus ，任何状态变化都必须经过 changeStatus 的校验，这是第 7 章封装 思想的延续。
3. **编译器兜底**： canTransitionTo 用的是 switch 表达式，将来新增状态而忘记声明它的流转规则，编译直

### 接失败。

### 另一种直觉写法是把“下一步可去的状态”作为构造器参数，例如 PENDING\_PAYMENT(Set.of(PAID, CANCELLED)) 。它会编译失败，报 illegal forward reference ：构造 PENDING\_PAYMENT 时，声明在后面的 PAID 还不存在。

### 开发者思维 状态规则放在枚举里，还是放在 Service 里？

### 可以按“是什么”和“做什么”来划分：

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

- **“这次流转合不合法”** 是纯粹的规则，没有副作用，放在枚举（或实体）里，容易测试、到处复 用。
- **“流转时要做什么”**——退款要调用支付渠道、取消要恢复库存、发货要通知用户——涉及外部系 统和事务，放在 Service 里编排（8.11 节和迷你项目）。

### 还要提前知道一点：枚举里的校验只在一个 JVM 内有效。线上通常有多台服务器同时处理请求，两个请 求可能同时读到“待支付”并都认为可以支付。最终的防线在数据库： UPDATE orders SET status = 'PAID' WHERE id = ? AND status = 'PENDING\_PAYMENT' ，只有一个请求能更新成功（第 23、39 章）。

## 8.8.7 枚举的底层与使用建议

### 深入原理 枚举编译后是什么 ADVANCED

### 用 javap -p 查看 8.8.3 节的 OrderStatus ：

final class OrderStatus extends java.lang.Enum\<OrderStatus\> { public static final OrderStatus PENDING\_PAYMENT;

 public static final OrderStatus PAID; public static final OrderStatus SHIPPED;

 public static final OrderStatus COMPLETED; public static final OrderStatus CANCELLED;

 public static final OrderStatus REFUNDED; private final java.lang.String description;

 private final boolean cancellable; private static final OrderStatus\[\] $VALUES;

 public static OrderStatus\[\] values(); public static OrderStatus valueOf(java.lang.String);

 private OrderStatus(java.lang.String, boolean); public java.lang.String getDescription();

 public boolean isCancellable(); private static OrderStatus\[\] $values();

 static {}; }

### 再用 javap -c -p 查看静态初始化块 static {} 的开头（删去了对齐空格）：

 0: new #1 // class OrderStatus 3: dup

 4: ldc #49 // String PENDING\_PAYMENT 6: iconst\_0

 7: ldc #50 // String 待支付 9: iconst\_1

10: invokespecial #52 // Method "\<init\>":(Ljava/lang/String;ILjava/lang/String;Z)V 13: putstatic #3 // Field PENDING\_PAYMENT:LOrderStatus;

### 从这两段输出可以读出枚举的全部秘密：

- 枚举就是一个继承了 java.lang.Enum 的类，所以它不能再继承别的类，但可以实现接口。像本例这 样常量都不带自己的类体时，编译器还把它标记为 final （常量带类体的写法见第 55 章 55.9.4 节）。
- 每个常量是一个 public static final 字段，在类初始化时由 static {} 依次 new 出来。JVM 保

### 证类初始化只执行一次，并且是线程安全的，所以枚举常量是天然的单例（第 16、56 章）。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

- 构造器的真实签名是 `(String, int, String, boolean)` ：编译器偷偷加上了常量名 `"PENDING_PAYMENT"` 和序号 `0` 两个参数，交给 `Enum` 父类保存，这就是 `name()` 和 `ordinal()` 的来 源。
- `values()` 每次返回 `$VALUES` 的一个副本，防止调用方修改内部数组。

以枚举为 key 时，JDK 提供了专门的高效集合： `EnumMap` （内部用数组按 `ordinal` 存放）和 `EnumSet`

（内部用位向量）。迷你项目中会用 `EnumMap` 按支付方式查找支付实现。

**警告** **不要把 ordinal() 存进数据库**

`ordinal()` 只是常量的声明顺序。如果把它存进数据库（ `status = 1` 表示已支付），某天有人在 `PAID` 前面插入一个新常量 `PAYING` ，所有常量的序号都会后移一位：数据库里原本表示“已支付”的 1，从此 被解读成“支付中”。没有任何报错，历史数据的含义却全部错乱，这类事故很难发现，也很难修复。 正确做法是存 `name()` 。MiniMall 的 `orders.status` 列就是 `VARCHAR(20)` ，保存 `'PENDING_PAYMENT'` 这样的常量名，可读、稳定、与声明顺序无关。由此也得出另一条规则：常量名一旦投入使用就不要随 意改名；需要调整的只是展示给用户的文案时，修改 `description` 即可。

### 8.9 record：不可变数据载体 MUST KNOW

### 8.9.1 为什么需要 record

后端代码中有大量只负责“装数据”的类：请求参数、响应、服务之间传递的消息。按传统写法，一个只有两 个字段的请求类需要字段、全参构造器、getter，再加上 `equals` 、 `hashCode` 、 `toString` ——四十行左右的 **样板代码（Boilerplate Code）**；新增一个字段要改五个地方，忘了改 `equals` 就是一个隐藏的 Bug。 **record（记录类，Java 16）** 是专门用来表示 **不可变数据载体** 的类。你只需要声明它由哪些 **组件** **（Component）** 组成，编译器自动生成： `private final` 字段、全参构造器（叫规范构造器，Canonical Constructor）、与组件同名的访问器方法、 `equals` 、 `hashCode` 和 `toString` 。

**通俗理解** **record 就像一张快递面单**

面单上有收件人、电话、地址几个固定栏目；填好以后就不能涂改，要改只能重新填一张；两张面单的 内容完全一样，就视为同一份信息；拿起来一看，所有栏目一目了然。

对应到 record：组件就是栏目；字段是 `final` 的，没有 setter； `equals` 按全部组件比较； `toString` 打印全部组件。

### 8.9.2 语法与自动生成的成员

用 record 编写下单请求中的商品明细，一行声明就够了：

**Java**

```
record OrderItemRequest(Long productId, Integer quantity) { }
```

下面的程序在此基础上加入了校验（紧凑构造器，8.9.3 节讲解），并演示自动生成的成员：

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**RecordDemo.java** **Java**

import java.util.ArrayList; import java.util.List;

import java.util.Objects;

_// 一行声明：编译器自动生成 private final 字段、构造器、访问器、equals、hashCode、toString_ record OrderItemRequest(Long productId, Integer quantity) {

 _// 紧凑构造器（compact constructor）：没有参数列表，专门用来校验和规范化_ OrderItemRequest {

 Objects.requireNonNull(productId, "productId 不能为空"); if (quantity == null \|\| quantity \< 1) {

 throw new IllegalArgumentException("购买数量必须 \>= 1，实际为 " + quantity); }

 } }

record CreateOrderRequest(List\<OrderItemRequest\> items, String remark) {

 CreateOrderRequest { if (items == null \|\| items.isEmpty()) {

 throw new IllegalArgumentException("订单至少包含一个商品"); }

 items = List.copyOf(items); _// 防御性拷贝，得到不可修改的列表_ remark = (remark == null) ? "" : remark.strip(); _// 规范化：去掉首尾空白_ }

 _// record 中可以定义普通方法_ public int totalQuantity() {

 int total = 0; for (OrderItemRequest item : items) {

 total += item.quantity(); }

 return total; }

}

public class RecordDemo {

| public | static void main |  | (String\[\] args) { |  |
| --- | --- | --- | --- | --- |
|  | OrderItemRequest a =  | new | OrderItemRequest(1001L,  | 2); |
|  | OrderItemRequest b =  | new | OrderItemRequest(1001L,  | 2); |

 System.out.println(a); _// 自动生成的 toString_ System.out.println(a.productId() + ", " + a.quantity()); _// 访问器没有 get 前缀_ System.out.println("a.equals(b) = " + a.equals(b)); _// 按全部组件比较_ System.out.println("hashCode 相等 = " + (a.hashCode() == b.hashCode()));

 List\<OrderItemRequest\> source = new ArrayList\<\>(List.of(a)); CreateOrderRequest request = new CreateOrderRequest(source, " 请尽快发货 "); source.add(new OrderItemRequest(2002L, 5)); _// 事后修改传入的原始列表_ System.out.println("items 数量 = " + request.items().size() + "，remark = \[" + request.remark() + "\]"

 + "，总件数 = " + request.totalQuantity());

 try { new OrderItemRequest(1001L, 0);

 } catch (IllegalArgumentException e) { System.out.println("校验失败：" + e.getMessage()); }

 try { request.items().add(b);

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 } catch (UnsupportedOperationException e) { System.out.println("items 不可修改：" + e.getClass().getSimpleName());

 } }

}

### 运行结果：

OrderItemRequest\[productId=1001, quantity=2\] 1001, 2

a.equals(b) = true hashCode 相等 = true

items 数量 = 1，remark = \[请尽快发货\]，总件数 = 2 校验失败：购买数量必须 \>= 1，实际为 0

items 不可修改：UnsupportedOperationException

### 用 javap -p 看编译器为 OrderItemRequest 生成了什么：

final class OrderItemRequest extends java.lang.Record { private final java.lang.Long productId;

 private final java.lang.Integer quantity; OrderItemRequest(java.lang.Long, java.lang.Integer);

 public final java.lang.String toString(); public final int hashCode();

 public final boolean equals(java.lang.Object); public java.lang.Long productId();

 public java.lang.Integer quantity(); }

### 几个容易忽略的细节：record 是 final 类，隐式继承 java.lang.Record ；访问器叫 productId() 而不是

### getProductId() ；生成的 equals 参数是 Object ，8.2 节的重载陷阱在这里不会出现。Jackson（Spring Boot 默认的 JSON 库）和 Bean Validation 都支持 record，所以第 31、34 章可以直接把 record 当作请求 和响应的 DTO（Data Transfer Object，数据传输对象）。

## 8.9.3 紧凑构造器：校验与规范化

### OrderItemRequest { ... } 这种没有参数列表的构造器叫 紧凑构造器（Compact Constructor）。它的工

### 作方式是：

1. 参数列表隐式地与组件相同，在构造器体内可以直接使用 productId 、 quantity 这些参数。
2. 构造器体执行完之后，编译器自动补上 this.productId = productId; 这样的赋值。
3. 因此你可以 **校验** 参数（不合法就抛异常，对象根本不会被创建），也可以 **重新给参数赋值** 来做规范化 —— CreateOrderRequest 中的 items = List.copyOf(items); 和 remark = ... strip(); 改的是参数， 最终被写入字段的是改过的值。

### 不能做的是直接给字段赋值，因为字段是 final 的，赋值工作留给了编译器：

AssignInCompact.java:4: error: cannot assign a value to final variable quantity this.quantity = 1; // 错误：在紧凑构造器里给字段赋值

 ^ 1 error

### List.copyOf(items) 是一次 防御性拷贝（Defensive Copy）：它复制出一个新的不可修改列表（并且拒绝 null 元素）。运行结果中，事后往原始列表 source 里加入第二个商品， request.items().size() 仍然是

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

1；试图修改 `request.items()` 则抛出 `UnsupportedOperationException` 。

**开发者思维** **紧凑构造器校验与 Bean Validation 怎样分工？** 第 34 章会用 `@NotNull` 、 `@Min(1)` 这样的注解校验请求参数，由 Spring 在 Controller 入口统一执行， 并返回包含每个字段错误信息的 400 响应。那还要在紧凑构造器里校验吗？

可以这样分工：**面向用户输入的格式校验交给 Bean Validation**，它能一次收集全部字段错误、生成友 好的提示；**紧凑构造器只守护“无论这个对象从哪里创建都必须成立”的不变式**，例如 `PaymentRequest` 的金额必须大于 0。在 Spring MVC 中，如果紧凑构造器在 JSON 反序列化阶段就抛出异常，前端得到 的错误信息往往不够清晰，所以不要把所有用户输入校验都塞进紧凑构造器。

### 8.9.4 record 的限制与浅不可变

record 的设计目标是“透明的数据载体”，因此有一些刻意的限制：

- **不能继承其他类**（它已经隐式继承了 `Record` ），写 `extends` 连语法都通不过（报 `'{' expected` ）；它 本身是 `final` 的，也不能被继承。
- **不能声明实例字段**，所有状态都必须是组件：

`InstanceField.java:2: error: field declaration must be static` `     private String remark; //  `错误：` record  `不能声明实例字段

```
                   ^
  (consider replacing field with record component)
1 error
```

- **可以** 实现接口、声明静态字段和静态方法、定义实例方法、定义嵌套类型、重写访问器和 `toString` 。 最需要警惕的是：record 只保证 **浅不可变**。字段本身不能重新赋值，但如果组件是一个可变对象（ `List` 、 数组、 `Date` ），对象内部的内容照样可以被修改。这就是 `CreateOrderRequest` 要做 `List.copyOf` 的原因。

**常见错误** **以为 record 是“深不可变”的** **错误写法**： `record CreateOrderRequest(List<OrderItemRequest> items) { }` ，没有做任何拷贝，然后 把调用方传入的 `ArrayList` 直接存了进去。

**后果**：调用方之后修改自己的列表，record 里的数据随之改变。审计日志记录的是两件商品，实际处理 的却是三件；如果这个对象被缓存或者被多个线程共享，问题会更加诡异。

**正确写法**：可变的组件在紧凑构造器中做防御性拷贝（ `List.copyOf` 、 `Map.copyOf` 、 `Set.copyOf` ）；尽 量不要用数组做组件（数组无法做到不可修改，而且 record 生成的 `equals` 比较数组时只比较引用，见 练习 8-13）。

**警告** **record 的 toString 会打印所有组件，包括敏感数据** `record LoginRequest(String username, String password)` 的默认 `toString()` 是 `LoginRequest[username=alice, password=123456]` 。只要有人写下 `log.info("login request: {}",` `request)` ，明文密码就进了日志文件，而日志往往会被同步到日志平台、被很多人看到（第 36、43 章）。包含密码、Token、身份证号的 record，一定要重写 `toString()` 进行脱敏，或者确保这类对象 永远不被记录到日志中。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 8.9.5 record 适合什么场景

| **场景** | **是否适合** | **说明** |
| --- | --- | --- |
| 请求 DTO： `CreateOrderRequest` 、 `LoginRequest` | 适合 | 只承载数据，创建后不应修改 |
| 响应 DTO： `OrderResponse` 、 `PageResponse<T>` 、`ErrorResponse` | 适合 | 本书第 31、35 章的标准写法 |
| 值对象：金额 `Money` 、坐标、日期区间 | 适合 | 按值比较，不可变（练习 8-11） |
| 方法返回多个值： `PaymentResult` | 适合 | 比返回 `Object[]` 或 `Map` 清晰得多 |
| 复合的 Map key、去重用的组合键 | 适合 | 自动生成正确的 `equals` / `hashCode` |
| 状态会变化的实体： `Order` 、 `Product` | 不适合 | 订单状态要不断变化，用普通类 + 封装 |
| JPA 实体（ `@Entity` ） | 不能用 | JPA 要求无参构造器、非 final 类，record 两条都不满足 |

### 最佳实践 DTO 优先使用 record

### 本书的约定是：请求与响应 DTO 一律使用 record（例如 `PageResponse<T>` 、 `ErrorResponse` 及其嵌套

### 的 `FieldErrorItem` ），实体类使用普通类。record 让“这个对象只是数据”成为编译器能检查的事 实；需要校验和规范化时用紧凑构造器，包含可变组件时做防御性拷贝。

### 8.10 内部类、匿名内部类与 sealed 类 SHOULD KNOW

### 8.10.1 四种嵌套类

### Java 允许在一个类的内部再定义类，统称为 嵌套类（Nested Class）。按定义位置和是否持有外部对象，分 为四种：

| **种类** | **定义位置** | **是否持有外部类实例** | **典型用途** |
| --- | --- | --- | --- |
| 静态嵌套类（static nestedclass） | 类中，带 `static` | 否 | Builder、只为外部类服务的辅助类型、嵌套 DTO |
| 成员内部类（inner class） | 类中，不带 `static` | 是，隐式持有 | 需要直接访问外部对象状态的辅助对象（少见） |
| 局部类（local class） | 方法中 | 是（在实例方法中） | 极少使用 |
| 匿名内部类（anonymousclass） | 表达式中，当场定义并创建 | 是（在实例方法中） | 临时实现一个接口，是 Lambda 的前身 |

### 嵌套的 record、枚举和接口都隐式为 `static` 。第 35 章统一错误响应 `ErrorResponse` 中的 `FieldErrorItem` （字段错误明细）就是一个嵌套在 record 里的 record，它只为 `ErrorResponse` 服务，放在内部能让这种从 属关系一目了然。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**InnerClassDemo.java** **Java**

import java.util.ArrayList; import java.util.Comparator;

import java.util.List;

| public | class | InnerClassDemo { |  |
| --- | --- | --- | --- |
|  | interface | NotificationSender { |  |
|  | void | send(String to, String content); |  |

 }

 _// 1. 静态嵌套类：不依赖外部类实例，是最常用的一种_ 

| static class | SendRecord |  { |
| --- | --- | --- |
| private | final |  String to; |
| private | final |  String content; |

 SendRecord(String to, String content) { this.to = to;

 this.content = content; }

 @Override public String toString() {

 return to + "=" + content; }

 }

 _// 2. 成员内部类：每个实例都隐式持有外部类实例的引用_ private final List\<SendRecord\> history = new ArrayList\<\>();

 class HistoryPrinter { void print() {

 System.out.println("发送历史：" + history); _// 直接访问外部类的字段_ }

 }

 public static void main(String\[\] args) { InnerClassDemo demo = new InnerClassDemo();

 String prefix = "【MiniMall】"; _// 被匿名类使用，必须是 effectively final_

 _// 3. 匿名内部类：当场定义并创建一个接口的实现类对象_ NotificationSender console = new NotificationSender() { @Override

 public void send(String to, String content) { System.out.println("发送给 " + to + "：" + prefix + content); demo.history.add(new SendRecord(to, content)); }

 }; console.send("13800001111", "您的订单已发货");

 _// 等价的 Lambda 写法（第 12 章详解）：接口只有一个抽象方法时才能这样写_ NotificationSender lambda = (to, content) -\> System.out.println("Lambda 发送给 " + to + "：" + prefix + content);

 lambda.send("13900002222", "您的订单已签收");

 _// 成员内部类的创建语法：外部类实例.new 内部类()_ InnerClassDemo.HistoryPrinter printer = demo.new HistoryPrinter(); printer.print();

 _// 匿名内部类的经典用途：临时实现一个 Comparator_ List\<String\> orderNos = new ArrayList\<\>(List.of("NO1003", "NO1001", "NO1002"));

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 orderNos.sort(new Comparator\<String\>() { @Override

 public int compare(String a, String b) { return b.compareTo(a); _// 倒序_

 } });

 System.out.println("倒序：" + orderNos); }

}

### 运行结果，以及编译后 out 目录中的文件：

发送给 13800001111：【MiniMall】您的订单已发货 Lambda 发送给 13900002222：【MiniMall】您的订单已签收

发送历史：\[13800001111=您的订单已发货\] 倒序：\[NO1003, NO1002, NO1001\]

InnerClassDemo$1.class InnerClassDemo$2.class

InnerClassDemo$HistoryPrinter.class InnerClassDemo$NotificationSender.class

InnerClassDemo$SendRecord.class InnerClassDemo.class

### 每个嵌套类都编译成独立的 .class 文件，名为 外部类$内部类 ；匿名类按出现顺序编号为 $1 、 $2 。成员

### 内部类 HistoryPrinter 必须通过外部对象创建（ demo.new HistoryPrinter() ），它隐式保存着指向 demo 的引用，所以能直接读取 history 字段。

### 这个隐式引用也是风险所在：只要内部类对象还活着，外部对象就无法被垃圾回收（第 15 章内存泄漏）。所 以除非确实需要访问外部对象，嵌套类一律加 static 。

## 8.10.2 匿名内部类：通往 Lambda 的桥

### new NotificationSender() { ... } 一次完成了两件事：定义一个实现 NotificationSender 的无名类，并创

### 建它的一个对象。在 Java 8 之前，这是“临时传一段行为”（排序规则、回调、线程任务）最常用的写法。

### 匿名类可以使用外部方法中的局部变量（上例的 prefix ），但这个变量必须是 final 或 effectively final （虽然没写 final ，但赋值后从未被修改）。如果之后又修改了它：

CaptureError.java:11: error: local variables referenced from an inner class must be final or effectively final

 System.out.println(prefix + content); ^

1 error

### 原因是匿名类对象拿到的是变量值的一份 拷贝，而它可能在方法结束后才被调用；如果允许修改，拷贝和原 变量就会不一致，所以 Java 直接禁止。

当接口只有一个抽象方法时（这样的接口叫函数式接口，第 12 章详解），匿名类可以简写为 **Lambda 表达** **式**： (to, content) -\> System.out.println(...) 。注意上面的文件列表中没有 Lambda 对应的 .class 文 件：Lambda 的方法体被编译成外部类中的一个私有方法，实现类在运行时才通过 invokedynamic 指令动态 生成（第 12 章）。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

## 8.10.3 sealed 类与模式匹配 ADVANCED

### 普通的接口谁都可以实现，抽象类谁都可以继承。但有些类型的子类型是确定、有限的，例如“一次支付的结 果”只有成功和失败两种。密封类（sealed class，Java 17） 用 permits 明确列出允许哪些类型继承或实 现它，编译器因此知道全部的可能性：

**SealedDemo.java** **Java**

import java.math.BigDecimal;

_// sealed：明确列出“只允许”哪些类型实现这个接口_ sealed interface PaymentOutcome permits PaymentSucceeded, PaymentFailed { }

record PaymentSucceeded(String transactionId, BigDecimal amount) implements PaymentOutcome {

}

record PaymentFailed(String errorCode, String reason) implements PaymentOutcome { }

public class SealedDemo {

 _// Java 21：switch 模式匹配。编译器知道只有两种可能，所以不需要 default_ static String describe(PaymentOutcome outcome) {

 return switch (outcome) { case PaymentSucceeded s -\>

 "支付成功，流水号 " + s.transactionId() + "，金额 " + s.amount(); case PaymentFailed f -\> "支付失败 \[" + f.errorCode() + "\]：" + f.reason(); };

 }

 _// 记录模式（record pattern，Java 21）：直接把组件“拆”出来_ static boolean isLargeSuccess(PaymentOutcome outcome) {

 return outcome instanceof PaymentSucceeded(String txId, BigDecimal amount) && amount.compareTo(new BigDecimal("1000")) \>= 0; }

 public static void main(String\[\] args) { PaymentOutcome ok =

 new PaymentSucceeded("ALI202603010001", new BigDecimal("1299.00")); PaymentOutcome fail = new PaymentFailed("CARD\_LIMIT\_EXCEEDED", "超过单笔限额"); System.out.println(describe(ok));

 System.out.println(describe(fail)); System.out.println("大额成功支付：" + isLargeSuccess(ok)); }

}

### 运行结果：

支付成功，流水号 ALI202603010001，金额 1299.00 支付失败 \[CARD\_LIMIT\_EXCEEDED\]：超过单笔限额

大额成功支付：true

### 被允许的子类型必须是 final 、 sealed 或 non-sealed 三者之一（record 天然是 final ）。不在 permits 列表中的类型试图实现它，编译失败：

SealedViolation.java:10: error: class is not allowed to extend sealed class: PaymentOutcome (as it is not listed in its 'permits' clause)

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

` record PaymentPending(String reason) implements PaymentOutcome { //  `不在`  permits  `列表中 ^

```
1 error
```

sealed 类型配合 switch 模式匹配，效果与 8.8.4 节的枚举穷举检查相同：新增一种子类型（例如 `PaymentPending` ），所有没有 `default` 、又没有处理它的模式匹配 switch 都会编译失败。区别在于，枚举的 每个常量是同一个类的单例，而 sealed 类型的每个子类型可以携带 **完全不同的数据**（成功时有流水号和金 额，失败时有错误码和原因）。它适合为支付结果、领域事件、回调消息这类“有限几种形态、每种形态数据 不同”的概念建模。

**版本说明** **本节涉及的语言特性版本**

- `instanceof` 模式匹配：Java 16 正式发布。
- record：Java 16 正式发布。
- sealed 类与接口：Java 17 正式发布。
- switch 模式匹配、记录模式：Java 21 正式发布。

本书基线 JDK 21 可以使用以上全部特性。

### 8.11 后端实战：面向接口的支付与通知模块 MUST KNOW

### 8.11.1 需求与设计

把本章的知识放进一个真实的业务场景。MiniMall 的支付环节有四条需求：

1. 支持支付宝、微信支付、银行卡三种支付方式，将来还会接入更多。
2. 支付成功后通知用户，渠道可能是短信，也可能是邮件。
3. 订单逻辑（ `OrderService` ）不能依赖任何一家具体的支付或通知渠道。
4. 测试订单逻辑时，不能真的调用支付平台、真的发短信。

按 8.5.6 节的判断标准，“支付”和“通知”都有多种实现，并且都要对接外部系统，因此为它们定义接口； `OrderService` 是普通的具体类，通过构造器接收这两个接口类型的依赖。整体分层如下：

**OrderService** 业务编排：发起支付、发送通知；只依赖接口

**PaymentService /** 契约：规定能做什么，不关心怎么做

**NotificationSender 接口**

| **各渠道的实现类** | 三个支付实现、两个通知实现，各自封装第三方平台的调用细节 |
| --- | --- |
| **第三方平台** | 支付宝开放平台、微信支付、银行网关、短信与邮件服务商 |
| 上层只认识紧挨着它的下一层： | `OrderService` 只认识接口，接口不认识实现，只有实现类知道第三方平台的 |

细节。任何一家第三方平台的接口变化，影响范围都被限制在它自己的实现类里。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

## 8.11.2 代码实现

### 为了便于运行，下面把所有类型放在一个文件中（真实项目中每个类型一个文件，迷你项目会按包组织）：

**OrderServiceDemo.java** **Java**

import java.math.BigDecimal; import java.util.ArrayList;

import java.util.List;

_// ===== 契约一：支付 =====_ interface PaymentService {

 String channel();

 _/\*\* 发起支付，返回第三方支付平台的流水号。 \*/_ String pay(String orderNo, BigDecimal amount); }

class AlipayPaymentService implements PaymentService { @Override

 public String channel() { return "支付宝";

 }

 @Override public String pay(String orderNo, BigDecimal amount) { System.out.println(" 调用支付宝开放平台，金额 " + amount); return "ALI-" + orderNo;

 } }

class WechatPayPaymentService implements PaymentService { @Override

 public String channel() { return "微信支付";

 }

 @Override public String pay(String orderNo, BigDecimal amount) { System.out.println(" 调用微信支付统一下单接口，金额 " + amount); return "WX-" + orderNo;

 } }

class CardPaymentService implements PaymentService { @Override

 public String channel() { return "银行卡";

 }

 @Override public String pay(String orderNo, BigDecimal amount) { System.out.println(" 调用银行卡网关扣款，金额 " + amount); return "CARD-" + orderNo;

 } }

_// ===== 契约二：通知 =====_ interface NotificationSender {

 void send(String to, String content); }

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

| class | SmsNotificationSender | implements | NotificationSender { |
| --- | --- | --- | --- |
| @Override |  |  |  |
| public void | send | (String to, String content) { |  |

 System.out.println(" \[SMS\] " + to + "：" + content); }

}

class EmailNotificationSender implements NotificationSender { @Override

 public void send(String to, String content) { System.out.println(" \[EMAIL\] " + to + "：" + content); }

}

| _// ===== 业务服务：只认识接口，不认识任何具体实现_ |  |  _=====_ |
| --- | --- | --- |
| class OrderService |  |  { |
| private | final PaymentService paymentService; |  |
| private | final NotificationSender notificationSender; |  |

 _// 依赖通过构造器“注入”进来，而不是在内部自己 new_ OrderService(PaymentService paymentService, NotificationSender notificationSender) { this.paymentService = paymentService; this.notificationSender = notificationSender; }

 public void payOrder(String orderNo, BigDecimal amount, String contact) { String channel = paymentService.channel(); System.out.println("订单 " + orderNo + " 使用【" + channel + "】支付"); String transactionId = paymentService.pay(orderNo, amount); String message = "订单 " + orderNo + " 支付成功，流水号 " + transactionId; notificationSender.send(contact, message); }

}

| _// ===== 测试替身：不调用任何外部系统，专门用来测试_ |  _OrderService =====_ |
| --- | --- |
| class FakePaymentService | implements PaymentService { |
| @Override |  |
| public String channel | () { |
| return "假支付"; |  |

 }

 @Override public String pay(String orderNo, BigDecimal amount) { return "FAKE-" + orderNo;

 } }

class RecordingNotificationSender implements NotificationSender { private final List\<String\> messages = new ArrayList\<\>();

 @Override public void send(String to, String content) { messages.add(content); _// 只记录，不真正发送_ }

 String lastMessage() { return messages.get(messages.size() - 1); }

}

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

public class OrderServiceDemo { public static void main(String\[\] args) {

 _// “组装者”决定用哪些实现：这就是依赖注入，此刻由 main 方法亲手完成_ OrderService service1 =

 new OrderService(new AlipayPaymentService(), new SmsNotificationSender()); service1.payOrder("NO1001", new BigDecimal("99.00"), "138\*\*\*\*1111");

 OrderService service2 = new OrderService( new WechatPayPaymentService(), new SmsNotificationSender()); service2.payOrder("NO1002", new BigDecimal("59.90"), "139\*\*\*\*2222");

 OrderService service3 = new OrderService(new CardPaymentService(), new EmailNotificationSender()); service3.payOrder("NO1003", new BigDecimal("2599.00"), "user@example.com");

 _// 单元测试场景：换成假的实现，OrderService 的代码一行都不用改_ RecordingNotificationSender recorder = new RecordingNotificationSender(); OrderService underTest = new OrderService(new FakePaymentService(), recorder); underTest.payOrder("NO1004", new BigDecimal("1.00"), "tester"); boolean passed = recorder.lastMessage().contains("FAKE-NO1004"); System.out.println("测试断言通过：" + passed);

 } }

### 运行结果：

订单 NO1001 使用【支付宝】支付 调用支付宝开放平台，金额 99.00

 \[SMS\] 138\*\*\*\*1111：订单 NO1001 支付成功，流水号 ALI-NO1001 订单 NO1002 使用【微信支付】支付

 调用微信支付统一下单接口，金额 59.90 \[SMS\] 139\*\*\*\*2222：订单 NO1002 支付成功，流水号 WX-NO1002

订单 NO1003 使用【银行卡】支付 调用银行卡网关扣款，金额 2599.00

 \[EMAIL\] user@example.com：订单 NO1003 支付成功，流水号 CARD-NO1003 订单 NO1004 使用【假支付】支付

测试断言通过：true

### 请注意这段代码 没有 做什么：

- OrderService 中没有出现任何一个具体渠道的名字，三种支付方式与两种通知渠道的六种组合，它用同

### 一份代码全部支持。

- OrderService 中没有 new 任何依赖。“用哪个实现”这个决定被移到了 main 方法。这个负责创建对

### 象、把依赖连接起来的地方，叫 组合根（Composition Root）。

- 最后一段演示了测试替身： FakePaymentService 不调用任何外部系统， RecordingNotificationSender 只 把消息记下来供断言检查。第 48、49 章写单元测试时，你会大量使用这种手法（Mockito 能自动生成测 试替身）。

### 用 javap -c -cp out OrderService 查看 payOrder 的字节码，三次接口调用都编译成了 invokeinterface （只保留相关行，删去了对齐空格）：

 4: invokeinterface #17, 1 // InterfaceMethod PaymentService.channel:()Ljava/lang/String; 31: invokeinterface #39, 3 // InterfaceMethod PaymentService.pay:(...)Ljava/lang/String; 55: invokeinterface #44, 3 // InterfaceMethod NotificationSender.send:(...)V

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### （为了排版， pay 和 send 的参数描述符用 ... 代替。）与 8.3.4 节的 invokevirtual 一样，字节码只记录 “调用接口中的这个方法”，运行时再根据对象的真实类型找到实现。

| main 组合根 | OrderService | PaymentService | NotificationSender |
| --- | --- | --- | --- |
|  |  | 实现 | 实现 |
|  |  |  |  |

new OrderService( 支付实现, 通知实现)

payOrder(orderNo, amount, contact)

channel() 与 pay(orderNo, amount)

返回流水号

send(contact, 支付成功消息)

## 8.11.3 从手动组装到 Spring 依赖注入

### main 方法里的手工组装，在真实项目中会膨胀成成百上千行：几十个 Service，每个都依赖好几个对象。第 28 章的 Spring IoC 容器就是来接管这份工作的。先预览一下（注解的含义第 28 章详解）：

**Java**

@Component _// 告诉 Spring：请创建这个类的对象并管理起来_ public class AlipayPaymentService implements PaymentService {

 _// ……实现与 8.11.2 节相同_ }

@Component public class SmsNotificationSender implements NotificationSender {

 _// ……_ }

@Service public class OrderService {

 private final PaymentService paymentService; private final NotificationSender notificationSender;

 _// 只有一个构造器时，Spring 自动用它注入依赖，不需要写 @Autowired_ public OrderService(PaymentService paymentService,

 NotificationSender notificationSender) { this.paymentService = paymentService;

 this.notificationSender = notificationSender; }

}

### OrderService 的代码与 8.11.2 节几乎一模一样，只多了一个注解。Spring 启动时做的事情，就是把 main 方法里的手工劳动自动化：

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**扫描**

找到带 @Component、@Service 等注解的类

**创建对象**

为每个类创建一个对象（在 Spring 中叫 Bean）

**分析构造器**

发现 OrderService 需要一个 PaymentService 和一个 NotificationSender

**按类型查找并注入**

在容器中找到实现了这两个接口的 Bean，传进构造器

**得到可用的 OrderService**

与 main 方法手动组装的结果相同

那么，如果三个支付实现都标上了 `@Component` ，Spring 该给 `OrderService` 注入哪一个？它不会替你猜，而 是直接启动失败：

```
org.springframework.beans.factory.NoUniqueBeanDefinitionException: No qualifying bean of type 
'com.example.minimall.payment.PaymentService' available: expected single matching bean but found 3: alipayPaymentService,cardPaymentService,wechatPayPaymentService
```

报错说得很清楚：需要 1 个，找到了 3 个。第 28 章会介绍几种解决办法： `@Primary` 指定默认实现、 `@Qualifier` 按名字指定，或者把所有实现都注入进来、运行时按用户的选择挑选。最后一种正是迷你项目的 做法： `PaymentServiceRegistry` 的构造器接收 `List<PaymentService>` ，原封不动地放进 Spring 项目， Spring 就会把全部实现收集成 `List` 传进来。

**知识连接** **从本章到 Spring** 本章你亲手完成了 Spring 的核心工作：用接口解耦，用构造器注入依赖，在组合根中组装对象。第 14 章会用注解和反射写一个迷你 IoC 容器，第 28 章再学习真正的 Spring IoC 容器——它没有引入什么魔 法，只是把本章的手工组装变成了自动组装。

### 8.12 本章练习

### 一、概念题

| **练习 8-1** | 　子类会继承父类的 `private` |  |  |  |  |  |  |  字段吗？构造器呢？结合 8.1.3 节的内存图，说明  |  | `new` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `Product(...)` |  创建的对象里有什么。 |  |  |  |  |  |  |  |  |  |
| **练习 8-2** | 　某个类的 `a.equals(b)` 返回  | `true` | ，把  | `a` | 、 | `b` |  放进  | `HashSet` |  后却没有去重（ | `hashCode` 已正确 |

重写）。请解释最可能的原因，并说明为什么“重载在编译期决定、重写在运行期决定”是理解这个问题的关 键。

|  | Java 后端开发完整自学教材 · 第一卷（中） |  | 第 8 章 面向对象（二） |
| --- | --- | --- | --- |
| **练习 8-3** | 　Java 8 为什么要给接口增加 default 方法？接口的 default 方法与抽象类中的具体方法有什么本 |  |  |
| 质区别？ |  |  |  |
| **练习 8-4** | 　为什么不能把枚举的  | ordinal() 存进数据库？应该存什么？如果产品经理要求把“已支付”在页 |  |

### 面上改叫“付款成功”，应该修改代码的哪个地方？

## 二、代码阅读题

### 练习 8-5　阅读下面的代码，写出输出结果并解释原因。

**Java**

class Product { String type = "普通商品";

 String describe() { return "Product.describe -\> " + type; }

 void show() { System.out.println(describe()); }

}

class VirtualProduct extends Product { String type = "虚拟商品";

 @Override String describe() {

 return "VirtualProduct.describe -\> " + type; }

}

| public | class Exercise05 { |  |
| --- | --- | --- |
| public | static void | main(String\[\] args) { |
|  | Product p = new | VirtualProduct(); |

 System.out.println(p.type); System.out.println(p.describe()); p.show();

 System.out.println(((VirtualProduct) p).type); }

}

### 练习 8-6　阅读下面的代码，写出两次调用分别输出什么，并说明每一次“编译期选了哪个方法、运行期执 行了哪个实现”。

**Java**

class Payment { }

| class | AlipayPayment | extends Payment { |
| --- | --- | --- |
| } |  |  |
| class | Notifier { |  |
| void | send(Payment p) { |  |

 System.out.println("Notifier.send(Payment)"); }

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 void send(AlipayPayment p) { System.out.println("Notifier.send(AlipayPayment)"); }

}

| class SmsNotifier | extends | Notifier { |
| --- | --- | --- |
| @Override |  |  |
| void send | (Payment p) { |  |

 System.out.println("SmsNotifier.send(Payment)"); }

}

public class Exercise06 { public static void main(String\[\] args) { Notifier notifier = new SmsNotifier(); Payment payment = new AlipayPayment();

 notifier.send(payment); notifier.send(new AlipayPayment()); }

}

### 练习 8-7　阅读下面的代码，写出 new C() 的完整输出顺序，并解释字段初始化、 super(...) 和

### this(...) 各自在什么时候执行。

**Java**

class A { A() {

 System.out.println("A 构造器"); }

}

class B extends A { private String name = initName();

 B() { super();

 System.out.println("B 构造器，name = " + name); }

 private String initName() { System.out.println("B 字段初始化"); return "b";

 } }

class C extends B { C() {

 this("默认"); System.out.println("C 无参构造器"); }

 C(String tag) { System.out.println("C 带参构造器：" + tag); }

}

| public | class Exercise07 |  |  { |  |
| --- | --- | --- | --- | --- |
| public | static | void |  | main(String\[\] args) { |
|  | new C(); |  |  |  |

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 } }

### 练习 8-8　同事想统计“一共尝试添加过多少个商品标签”，写了下面的类。 addCount 会输出多少？为什 么？这说明了继承的什么问题？（ Collection\<? extends String\> 是泛型通配符，第 10 章讲解，这里把它 理解为“装着 String 的集合”即可。）

**Java**

import java.util.Collection; import java.util.HashSet;

import java.util.List;

_// 想统计“一共尝试添加过多少个标签”_ class CountingTagSet extends HashSet\<String\> {

 private int addCount = 0;

 @Override public boolean add(String tag) {

 addCount++; return super.add(tag);

 }

 @Override

| public | boolean | addAll(Collection\<? extends String\> tags) { |
| --- | --- | --- |
|  addCount += tags.size(); |  |  |
| return |  | super.addAll(tags); |
|  } |  |  |
| public | int | getAddCount() { |

 return addCount; }

}

| public | class Exercise08 |  { |  |  |
| --- | --- | --- | --- | --- |
| public | static void | main |  | (String\[\] args) { |
|  | CountingTagSet |  tags =  | new | CountingTagSet(); |

 tags.addAll(List.of("新品", "包邮", "热销")); System.out.println("addCount = " + tags.getAddCount());

 System.out.println("size = " + tags.size()); }

}

## 三、编程练习

### 练习 8-9　为 MiniMall 设计订单优惠计算。定义接口 DiscountPolicy （方法： String name() 和

BigDecimal apply(BigDecimal originalAmount) ），实现三种策略：无优惠 NoDiscount 、满减 FullReductionDiscount （如满 300 减 30）、折扣 PercentageDiscount （如折扣率 0.85）。再编写 OrderPriceCalculator ，通过构造器接收一个 DiscountPolicy ，计算结果保留两位小数 （ RoundingMode.HALF\_UP ），且不能为负数。分别用三种策略计算 328.00 和 199.99 的优惠后价格。 **练习 8-10**　编写商品状态枚举 ProductStatus （ ON\_SALE 在售、 OFF\_SALE 已下架），包含中文描述和 isPurchasable() 方法。再编写静态方法 fromText(String text) ：既能解析编码（忽略大小写和首尾空格， 如 " on\_sale " ），也能解析中文描述（如运营后台导入的 Excel 里写的 "在售" ）；无法解析时抛出 IllegalArgumentException ，并在消息中列出可选值。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**练习 8-11**　用 record 编写金额值对象 Money(BigDecimal amount) ：紧凑构造器中校验金额非空、非负， 并统一规范为两位小数；提供静态工厂方法 of(String) ，以及返回新对象的 add(Money) 与 multiply(int) 。验证：单价 19.9 元买 3 件再加 0.3 元运费险，总价是 60.00； Money.of("2.0") 与 Money.of("2.00") 相等。

## 四、调试练习

### 练习 8-12　下面的代码编译失败：

**Java**

class BaseNotification { protected final Long userId;

 BaseNotification(Long userId) { this.userId = userId;

 } }

class SmsNotification extends BaseNotification { private final String phone;

 SmsNotification(Long userId, String phone) { this.phone = phone;

 } }

SmsNotification.java:12: error: constructor BaseNotification in class BaseNotification cannot be applied to given types;

 SmsNotification(Long userId, String phone) { ^

 required: Long found: no arguments

 reason: actual and formal argument lists differ in length 1 error

### 同事建议给父类补一个无参构造器 BaseNotification() { } ，照做后报错变成了：

SmsNotification.java:5: error: variable userId might not have been initialized }

 ^ 1 error

### 请解释两次报错的原因，说明同事的建议为什么是错误的修复方向（如果 userId 不是 final 会怎样？）， 并给出正确修复。

### 练习 8-13　商品标签用 record 表示，用 HashSet 去重，结果去重失效，打印出来的内容也很奇怪：

**Java**

| import |  java.util.HashSet; |
| --- | --- |
| import |  java.util.Set; |
| record | ProductTags(Long productId, String\[\] tags) { |
| } |  |
| public | class TagDedupDemo { |
| public | static void main(String\[\] args) { |

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 ProductTags a = new ProductTags(1001L, new String\[\] {"新品", "包邮"}); ProductTags b = new ProductTags(1001L, new String\[\] {"新品", "包邮"});

 Set\<ProductTags\> unique = new HashSet\<\>(); unique.add(a);

 unique.add(b);

 System.out.println("a.equals(b) = " + a.equals(b)); System.out.println("去重后数量 = " + unique.size()); System.out.println("a = " + a);

 } }

a.equals(b) = false 去重后数量 = 2

a = ProductTags\[productId=1001, tags=\[Ljava.lang.String;@6f496d9f\]

### “record 不是会自动生成 equals 吗？”请找出根本原因并修复。

### 练习 8-14　订单列表页显示的状态文案不对：待支付的订单显示成了“已支付”，已退款的订单显示“其 他”。程序没有任何报错。

**Java**

enum OrderStatus { PENDING\_PAYMENT, PAID, SHIPPED, COMPLETED, CANCELLED, REFUNDED }

public class StatusTextDemo {

 static String statusText(OrderStatus status) { String text;

 switch (status) { case PENDING\_PAYMENT:

 text = "待支付"; case PAID:

 text = "已支付"; break;

 case SHIPPED: text = "已发货";

 break; default:

 text = "其他"; }

 return text; }

 public static void main(String\[\] args) { System.out.println("NO1001 状态：" + statusText(OrderStatus.PENDING\_PAYMENT)); System.out.println("NO1002 状态：" + statusText(OrderStatus.SHIPPED)); System.out.println("NO1003 状态：" + statusText(OrderStatus.REFUNDED)); }

}

NO1001 状态：已支付 NO1002 状态：已发货

NO1003 状态：其他

### 请找出两个问题的根本原因，给出修复方案，并说明如何让编译器在以后帮你发现这类问题。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 五、实践任务

**练习 8-15**　MiniMall 要区分实物商品和虚拟商品（会员卡、充值码）：实物商品要计算运费、需要物流， 虚拟商品不需要。运营还会在大促期间临时修改运费规则（平时满 99 元包邮，大促时满 49 元包邮）。有人 提议设计 `PhysicalProduct extends Product` 、 `VirtualProduct extends Product` ，以后再加 `PresalePhysicalProduct` ……请分析继承方案的问题，用“枚举 + 接口 + 组合”设计替代方案，写出核心代 码并运行验证。

**练习 8-16**　短信服务商偶尔超时。请用 **组合** 实现 `RetryingNotificationSender` ：它本身实现 `NotificationSender` ，内部持有另一个 `NotificationSender` ，发送失败时自动重试，最多尝试 N 次，全部 失败后把最后一次的异常抛给调用方。再编写一个“前两次调用必定失败”的 `FlakySmsSender` ，验证最多尝 试 3 次时成功、最多尝试 2 次时失败。最后思考：重试有什么风险？

### 8.13 迷你项目：多支付方式模块

8.11 节的 `OrderService` 在创建时就绑定了一种支付方式。真实的收银台是用户每次下单时自己选择支付方 式，后端据此找到对应的实现。本项目把本章知识组合起来，完成一个可运行的多支付方式模块。

### 8.13.1 项目需求

1. 前端以字符串传入支付方式（ `alipay` 、 `wechat_pay` 、 `card` ，大小写不敏感），后端据此选择对应的支付 实现。
2. 支付成功后，订单状态从“待支付”变为“已支付”，并同时通过短信和邮件通知用户；支付失败时订单 保持“待支付”，用户可以换一种方式重试。
3. 银行卡单笔限额 5000 元，超过限额返回失败结果（这是正常的业务结果，不是程序异常）。
4. 非法的状态流转一律拒绝：重复支付、取消已支付的订单等。
5. 非法输入在边界处拦截：不支持的支付方式、金额小于等于 0、金额超过两位小数。
6. 组装错误尽早暴露：同一种支付方式注册了两个实现、或者使用了尚未接入的支付方式，要给出清晰的错 误信息。

### 8.13.2 功能清单

| **功能** | **对应的类** | **用到的知识** |
| --- | --- | --- |
| 支付契约与三种实现 | `PaymentService` 、三个实现类 | 接口、多态（8.3、8.5） |
| 统一的支付流程 | `AbstractPaymentService` | 抽象类、模板方法（8.4） |
| 支付方式解析与路由 | `PaymentMethod` 、 `PaymentServiceRegistry` | 枚举、 `EnumMap` （8.8） |
| 支付请求与结果 | `PaymentRequest` 、 `PaymentResult` | record、紧凑构造器（8.9） |
| 订单状态流转 | `OrderStatus` 、 `Order` | 枚举状态机、封装（8.8.6） |
| 多渠道通知 | `NotificationSender` 及两个实现 | 接口、组合（8.5、8.7） |
| 业务编排与组装 | `OrderService` 、 `PaymentModuleApp` | 构造器注入、组合根（8.5.5、8.11） |

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

## 8.13.3 技术要求

- 只使用 JDK 21，不引入任何第三方库。
- OrderService 只依赖 PaymentServiceRegistry 和 NotificationSender 接口，不出现任何具体支付渠道 的类名。
- 所有依赖通过构造器传入，字段一律 private final 。
- 新增一种支付方式时，只允许“新增一个实现类 + 新增一个枚举常量 + 在组合根中注册”，不允许修改 OrderService 。
- 订单状态变化必须经过 Order.changeStatus ， Order 不提供 setStatus 。

### 项目结构：

payment-module/ └── src/com/example/minimall/

 ├── PaymentModuleApp.java 组合根 + 演示场景 ├── entity/

 │ ├── Order.java 与 8.8.6 节相同 │ └── OrderStatus.java 与 8.8.6 节相同 ├── payment/

 │ ├── PaymentMethod.java 支付方式枚举 │ ├── PaymentRequest.java 支付请求 record │ ├── PaymentResult.java 支付结果 record │ ├── PaymentService.java 支付契约（接口） │ ├── AbstractPaymentService.java 骨架实现（模板方法） │ ├── AlipayPaymentService.java

 │ ├── WechatPayPaymentService.java │ ├── CardPaymentService.java

 │ └── PaymentServiceRegistry.java 按支付方式查找实现 ├── notification/

 │ ├── NotificationSender.java 通知契约（接口） │ ├── SmsNotificationSender.java │ └── EmailNotificationSender.java └── service/

 └── OrderService.java 业务编排

### 类之间的关系如下（ OrderService 只指向接口和注册表）：

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**OrderService**

按支付方式查找 通知全部渠道

«interface» **PaymentServiceRegistry**

**NotificationSender**

EnumMap 保存

«interface»

**SmsNotificationSender** **EmailNotificationSender**

**PaymentService**

«abstract» **AbstractPaymentService**

**AlipayPaymentService** **WechatPayPaymentService** **CardPaymentService**

### 8.13.4 实现步骤提示

建议先自己动手，卡住时再看 8.13.5 节的参考实现。

1. **复用实体**：把 8.8.6 节的 `OrderStatus` 和 `Order` 放进 `entity` 包。
2. **定义数据载体**：用 record 编写 `PaymentRequest` （在紧凑构造器中校验订单号、金额和支付方式）与

`PaymentResult` （提供 `ok` 、 `fail` 两个静态工厂方法）。

3. **定义契约与骨架**： `PaymentService` 接口包含 `method()` 和 `pay(...)` ； `AbstractPaymentService` 实现该 接口，把 `pay` 写成 `final` 的模板方法，统一做“路由校验 → 打印日志 → 调用 `doPay` → 打印结果”。
4. **编写三种实现**：每个实现类只关心自己的 `doPay` ；银行卡实现检查单笔限额。
5. **编写注册表**：构造器接收 `List<PaymentService>` ，放进 `EnumMap` ；发现重复实现立即抛出异常； `get` 找 不到实现时给出清晰的错误。
6. **编排业务**： `OrderService.pay` 先校验订单状态，再查找实现、发起支付，成功后流转状态并通知所有渠 道。最后在 `PaymentModuleApp` 中组装全部对象，并编写覆盖六条需求的演示场景。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

## 8.13.5 参考实现

### entity 包中的 OrderStatus.java 和 Order.java 与 8.8.6 节完全相同，这里不再重复。其余文件如下。

**src/com/example/minimall/payment/PaymentMethod.java** **Java**

package com.example.minimall.payment;

import java.util.Arrays; import java.util.Locale;

public enum PaymentMethod { ALIPAY("支付宝"),

 WECHAT\_PAY("微信支付"), CARD("银行卡");

 private final String description;

 PaymentMethod(String description) { this.description = description;

 }

 public String getDescription() { return description;

 }

| public | static PaymentMethod fromCode(String code) { |
| --- | --- |
| if |  (code == null \|\| code.isBlank()) { |
|  | throw new IllegalArgumentException("支付方式不能为空"); |

 } String normalized = code.strip().toUpperCase(Locale.ROOT); for (PaymentMethod method : values()) {

 if (method.name().equals(normalized)) { return method;

 } }

 throw new IllegalArgumentException("不支持的支付方式：" + code + "，可选值：" + Arrays.toString(values())); }

}

### PaymentMethod 与 OrderStatus 一样提供宽容的 fromCode 解析，前端传 alipay 还是 ALIPAY 都能正确识

### 别。

**src/com/example/minimall/payment/PaymentRequest.java** **Java**

package com.example.minimall.payment;

import java.math.BigDecimal; import java.util.Objects;

_/\*\* 支付请求：不可变的数据载体，创建时就保证数据合法。 \*/_ public record PaymentRequest(String orderNo, BigDecimal amount, PaymentMethod method) {

 public PaymentRequest { if (orderNo == null \|\| orderNo.isBlank()) { throw new IllegalArgumentException("订单号不能为空"); }

 Objects.requireNonNull(method, "支付方式不能为空"); if (amount == null \|\| amount.signum() \<= 0) { throw new IllegalArgumentException("支付金额必须大于 0，实际为 " + amount);

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 } if (amount.stripTrailingZeros().scale() \> 2) {

 throw new IllegalArgumentException("支付金额最多两位小数，实际为 " + amount); }

 } }

**src/com/example/minimall/payment/PaymentResult.java** **Java**

package com.example.minimall.payment;

_/\*\* 支付结果：业务上的失败（例如超过限额）用返回值表达，而不是抛异常。 \*/_ public record PaymentResult(boolean success, String transactionId, String message) {

 public static PaymentResult ok(String transactionId) { return new PaymentResult(true, transactionId, "支付成功");

 }

 public static PaymentResult fail(String message) { return new PaymentResult(false, null, message);

 } }

PaymentRequest 在创建时就保证了数据合法，后面的代码不必再检查金额是否为正。精度检查用 stripTrailingZeros().scale() ： 10.00 去掉末尾的零后是 10 ，允许； 10.001 有三位小数，拒绝（scale 见第 6 章）。 PaymentResult 用返回值表达“超过限额”这类预期之内的业务失败，调用方据此提示用户， 而不是当作程序错误（第 11 章讨论“什么时候用异常”）。

**src/com/example/minimall/payment/PaymentService.java** **Java**

package com.example.minimall.payment;

_/\*\* 支付契约：OrderService 只依赖这个接口，不关心背后是哪家支付渠道。 \*/_ public interface PaymentService {

 _/\*\* 当前实现负责哪一种支付方式。 \*/_ PaymentMethod method();

 _/\*\* 发起支付。 \*/_ PaymentResult pay(PaymentRequest request);

}

**src/com/example/minimall/payment/AbstractPaymentService.java** **Java**

package com.example.minimall.payment;

_/\*\* 骨架实现：接口定义“做什么”，抽象类固定公共流程（模板方法）。 \*/_ public abstract class AbstractPaymentService implements PaymentService {

 @Override public final PaymentResult pay(PaymentRequest request) {

 if (request.method() != method()) { _// 防御：路由错误时尽早失败_ throw new IllegalArgumentException(getClass().getSimpleName() + " 不能处理 " + request.method() + " 支付");

 } String channel = method().getDescription();

 System.out.println(" \[" + channel + "\] 发起支付：orderNo=" + request.orderNo() + ", amount=" + request.amount());

 PaymentResult result = doPay(request); System.out.println(" \[" + channel + "\] " + result.message());

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 return result; }

 _/\*\* 各渠道真正不同的部分：调用各自的第三方接口。 \*/_ protected abstract PaymentResult doPay(PaymentRequest request); }

**src/com/example/minimall/payment/AlipayPaymentService.java** **Java**

package com.example.minimall.payment;

public class AlipayPaymentService extends AbstractPaymentService {

 @Override public PaymentMethod method() {

 return PaymentMethod.ALIPAY; }

 @Override protected PaymentResult doPay(PaymentRequest request) { _// 真实项目：调用支付宝 SDK。这里用固定规则模拟_ return PaymentResult.ok("ALI-" + request.orderNo()); }

}

**src/com/example/minimall/payment/WechatPayPaymentService.java** **Java**

package com.example.minimall.payment;

public class WechatPayPaymentService extends AbstractPaymentService {

 @Override public PaymentMethod method() {

 return PaymentMethod.WECHAT\_PAY; }

 @Override protected PaymentResult doPay(PaymentRequest request) { return PaymentResult.ok("WX-" + request.orderNo()); }

}

**src/com/example/minimall/payment/CardPaymentService.java** **Java**

package com.example.minimall.payment;

import java.math.BigDecimal;

public class CardPaymentService extends AbstractPaymentService {

| private static final | BigDecimal |  |  SINGLE\_LIMIT =  | new | BigDecimal | ("5000.00"); |
| --- | --- | --- | --- | --- | --- | ---: |
| @Override |  |  |  |  |  |  |
| public PaymentMethod | method() { |  |  |  |  |  |

 return PaymentMethod.CARD; }

 @Override protected PaymentResult doPay(PaymentRequest request) { if (request.amount().compareTo(SINGLE\_LIMIT) \> 0) { return PaymentResult.fail("超过银行卡单笔限额 " + SINGLE\_LIMIT + " 元"); }

 return PaymentResult.ok("CARD-" + request.orderNo());

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 } }

### 这正是 8.6.2 节推荐的“接口 + 抽象骨架类 + 具体实现”结构：调用方只认识 PaymentService ； AbstractPaymentService 用 final 模板方法固定公共流程，其中的匹配检查能在路由出错时立刻失败，而不 是用错误的渠道扣款；三个实现类只写真正不同的部分。

**src/com/example/minimall/payment/PaymentServiceRegistry.java** **Java**

package com.example.minimall.payment;

import java.util.EnumMap; import java.util.List;

import java.util.Map;

_/\*\* 根据支付方式找到对应的实现：用一张 EnumMap 代替一长串 if-else。 \*/_ public class PaymentServiceRegistry {

 private final Map\<PaymentMethod, PaymentService\> services = new EnumMap\<\>(PaymentMethod.class);

 public PaymentServiceRegistry(List\<PaymentService\> serviceList) { for (PaymentService service : serviceList) {

 PaymentService old = services.put(service.method(), service); if (old != null) {

 throw new IllegalStateException("支付方式 " + service.method() + " 有重复实现：" + old.getClass().getSimpleName()

 + "、" + service.getClass().getSimpleName()); }

 } }

 public PaymentService get(PaymentMethod method) { PaymentService service = services.get(method);

 if (service == null) { throw new IllegalArgumentException("暂未接入的支付方式：" + method); }

 return service; }

}

### 注册表把“根据支付方式选择实现”集中在一处，否则 OrderService 里会出现一长串 if (method == ALIPAY) ... else if ... 。 EnumMap 内部是按 ordinal 索引的数组，查找很快。构造器中的重复检查对应需 求 6：组装错误应当在启动时暴露，而不是等到用户付款时才发现。

**src/com/example/minimall/notification/NotificationSender.java** **Java**

package com.example.minimall.notification;

_/\*\* 通知契约：短信、邮件、站内信……都只是它的一种实现。 \*/_ public interface NotificationSender {

 String channel();

 void send(Long userId, String content); }

**src/com/example/minimall/notification/SmsNotificationSender.java** **Java**

package com.example.minimall.notification;

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

public class SmsNotificationSender implements NotificationSender {

 @Override public String channel() {

 return "SMS"; }

 @Override public void send(Long userId, String content) { _// 真实项目：根据 userId 查出手机号，再调用短信服务商的接口_ System.out.println(" \[SMS\] -\> 用户 " + userId + "：" + content); }

}

**src/com/example/minimall/notification/EmailNotificationSender.java** **Java**

package com.example.minimall.notification;

public class EmailNotificationSender implements NotificationSender {

 @Override public String channel() {

 return "EMAIL"; }

 @Override public void send(Long userId, String content) { System.out.println(" \[EMAIL\] -\> 用户 " + userId + "：" + content); }

}

**src/com/example/minimall/service/OrderService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.entity.Order; import com.example.minimall.entity.OrderStatus;

import com.example.minimall.notification.NotificationSender; import com.example.minimall.payment.PaymentMethod;

import com.example.minimall.payment.PaymentRequest; import com.example.minimall.payment.PaymentResult;

import com.example.minimall.payment.PaymentService; import com.example.minimall.payment.PaymentServiceRegistry;

import java.util.List;

public class OrderService { private final PaymentServiceRegistry paymentServiceRegistry; private final List\<NotificationSender\> notificationSenders;

 _// 构造器注入：依赖由外部传入，OrderService 不 new 任何具体实现_ public OrderService(PaymentServiceRegistry paymentServiceRegistry, List\<NotificationSender\> notificationSenders) { this.paymentServiceRegistry = paymentServiceRegistry; this.notificationSenders = List.copyOf(notificationSenders); }

 public PaymentResult pay(Order order, PaymentMethod method) { _// 1. 先校验状态，再调用支付渠道：绝不能先扣钱、后发现订单不能支付_ if (!order.getStatus().canTransitionTo(OrderStatus.PAID)) { throw new IllegalStateException("订单 " + order.getOrderNo() + " 当前【" + order.getStatus().getDescription() + "】，不能支付");

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 } _// 2. 按支付方式选出实现，之后的调用全部面向接口（多态）_ PaymentService paymentService = paymentServiceRegistry.get(method); PaymentRequest request =

 new PaymentRequest(order.getOrderNo(), order.getTotalAmount(), method); PaymentResult result = paymentService.pay(request); _// 3. 支付成功才流转状态并通知用户_

 if (result.success()) { order.changeStatus(OrderStatus.PAID);

 notifyUser(order.getUserId(), "订单 " + order.getOrderNo() + " 支付成功（" + method.getDescription() + "）");

 } return result;

 }

 public void ship(Order order) { order.changeStatus(OrderStatus.SHIPPED);

 notifyUser(order.getUserId(), "订单 " + order.getOrderNo() + " 已发货"); }

 public void cancel(Order order) { order.changeStatus(OrderStatus.CANCELLED); _// 非法流转由 Order 自己拒绝_ notifyUser(order.getUserId(), "订单 " + order.getOrderNo() + " 已取消"); }

 private void notifyUser(Long userId, String content) { for (NotificationSender sender : notificationSenders) { sender.send(userId, content);

 } }

}

OrderService.pay 的三个步骤顺序很重要。第 1 步的状态检查看起来与 Order.changeStatus 中的检查重 复，其实不然： changeStatus 在第 3 步才执行，如果没有第 1 步，一个已支付的订单会先被再扣一次钱，然 后才在 changeStatus 中被拒绝。**有外部副作用的操作（扣款、发短信）之前，先把能做的校验都做完**，这是 后端开发的一条重要原则。

**src/com/example/minimall/PaymentModuleApp.java** **Java**

package com.example.minimall;

import com.example.minimall.entity.Order; import com.example.minimall.notification.EmailNotificationSender; import com.example.minimall.notification.SmsNotificationSender; import com.example.minimall.payment.AlipayPaymentService;

import com.example.minimall.payment.CardPaymentService; import com.example.minimall.payment.PaymentMethod;

import com.example.minimall.payment.PaymentRequest; import com.example.minimall.payment.PaymentResult;

import com.example.minimall.payment.PaymentServiceRegistry; import com.example.minimall.payment.WechatPayPaymentService; import com.example.minimall.service.OrderService;

import java.math.BigDecimal; import java.util.List;

public class PaymentModuleApp {

 public static void main(String\[\] args) { _// 组装对象：第 28 章起，这件事由 Spring 容器替我们完成_

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 PaymentServiceRegistry registry = new PaymentServiceRegistry(List.of( new AlipayPaymentService(),

 new WechatPayPaymentService(), new CardPaymentService()));

 OrderService orderService = new OrderService(registry, List.of(new SmsNotificationSender(), new EmailNotificationSender()));

 System.out.println("== 场景 1：前端传来 alipay，支付宝支付成功 =="); Order order1 = new Order(1L, "NO20260301001", 42L, new BigDecimal("398.00")); print(order1, orderService.pay(order1, PaymentMethod.fromCode("alipay")));

 System.out.println("== 场景 2：银行卡超限额失败，改用微信支付 =="); Order order2 = new Order(2L, "NO20260301002", 43L, new BigDecimal("8999.00")); print(order2, orderService.pay(order2, PaymentMethod.CARD)); print(order2, orderService.pay(order2, PaymentMethod.WECHAT\_PAY));

 System.out.println("== 场景 3：重复支付、取消已支付订单，都被拒绝 =="); attempt(() -\> orderService.pay(order1, PaymentMethod.ALIPAY)); attempt(() -\> orderService.cancel(order1));

 System.out.println("== 场景 4：发货，以及取消一个待支付订单 =="); orderService.ship(order1);

 Order order3 = new Order(3L, "NO20260301003", 44L, new BigDecimal("59.90")); orderService.cancel(order3);

 System.out.println(" order1=" + order1.getStatus() + ", order3=" + order3.getStatus());

 System.out.println("== 场景 5：非法输入在边界处被拦截 =="); attempt(() -\> PaymentMethod.fromCode("unionpay"));

 attempt(() -\> new PaymentRequest("NO20260301004", new BigDecimal("10.001"), PaymentMethod.ALIPAY));

 System.out.println("== 场景 6：组装错误尽早暴露 =="); attempt(() -\> new PaymentServiceRegistry(

 List.of(new AlipayPaymentService(), new AlipayPaymentService()))); PaymentServiceRegistry onlyAlipay =

 new PaymentServiceRegistry(List.of(new AlipayPaymentService())); attempt(() -\> onlyAlipay.get(PaymentMethod.CARD));

 }

 private static void print(Order order, PaymentResult result) { System.out.println(" 结果：success=" + result.success() + ", transactionId=" + result.transactionId() + ", 订单状态=" + order.getStatus().getDescription()); }

 _// Runnable 是 JDK 自带的接口；() -\> ... 是 Lambda 写法（第 12 章详解）_ private static void attempt(Runnable action) {

 try { action.run();

 } catch (IllegalArgumentException \| IllegalStateException e) { System.out.println(" 被拒绝：" + e.getMessage()); }

 } }

### attempt 接收一个 Runnable （JDK 自带的接口）， () -\> orderService.pay(...) 是 8.10.2 节提到的

### Lambda 写法，等价于一个实现 Runnable 的匿名内部类（第 12 章）。

### 在 payment-module 目录下编译并运行：

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**PowerShell**

javac -encoding UTF-8 -d out (Get-ChildItem -Path src -Recurse -Filter \*.java).FullName java -cp out com.example.minimall.PaymentModuleApp

**Shell**

javac -encoding UTF-8 -d out $(find src -name "\*.java") java -cp out com.example.minimall.PaymentModuleApp

### 运行结果：

== 场景 1：前端传来 alipay，支付宝支付成功 == \[支付宝\] 发起支付：orderNo=NO20260301001, amount=398.00

 \[支付宝\] 支付成功 \[SMS\] -\> 用户 42：订单 NO20260301001 支付成功（支付宝）

 \[EMAIL\] -\> 用户 42：订单 NO20260301001 支付成功（支付宝） 结果：success=true, transactionId=ALI-NO20260301001, 订单状态=已支付

== 场景 2：银行卡超限额失败，改用微信支付 == \[银行卡\] 发起支付：orderNo=NO20260301002, amount=8999.00

 \[银行卡\] 超过银行卡单笔限额 5000.00 元 结果：success=false, transactionId=null, 订单状态=待支付

 \[微信支付\] 发起支付：orderNo=NO20260301002, amount=8999.00 \[微信支付\] 支付成功

 \[SMS\] -\> 用户 43：订单 NO20260301002 支付成功（微信支付） \[EMAIL\] -\> 用户 43：订单 NO20260301002 支付成功（微信支付）

 结果：success=true, transactionId=WX-NO20260301002, 订单状态=已支付 == 场景 3：重复支付、取消已支付订单，都被拒绝 ==

 被拒绝：订单 NO20260301001 当前【已支付】，不能支付 被拒绝：订单 NO20260301001 不能从【已支付】变为【已取消】

== 场景 4：发货，以及取消一个待支付订单 == \[SMS\] -\> 用户 42：订单 NO20260301001 已发货

 \[EMAIL\] -\> 用户 42：订单 NO20260301001 已发货 \[SMS\] -\> 用户 44：订单 NO20260301003 已取消

 \[EMAIL\] -\> 用户 44：订单 NO20260301003 已取消 order1=SHIPPED, order3=CANCELLED

== 场景 5：非法输入在边界处被拦截 == 被拒绝：不支持的支付方式：unionpay，可选值：\[ALIPAY, WECHAT\_PAY, CARD\]

 被拒绝：支付金额最多两位小数，实际为 10.001

| == 场景 6：组装错误尽早暴露 |  == |  |  |
| --- | --- | --- | --- |
| 被拒绝：支付方式 ALIPAY  | 有重复实现：AlipayPaymentService、 | AlipayPaymentService |  |
| 被拒绝：暂未接入的支付方式： | CARD |  |  |
| 如果控制台中的中文显示为问号或乱码，请按第 3 章的方法把终端切换为 UTF-8，并在运行时加上参数  |  |  | - |
| Dstdout.encoding=UTF-8 | （在 PowerShell 中这个参数需要加引号： | java "-Dstdout.encoding=UTF-8" -cp |  |
| out ... ）。 |  |  |  |

## 8.13.6 验收标准

### javac 编译无错误、无警告，运行输出覆盖六个场景。

### 场景 1： alipay （小写）被正确解析，支付成功后订单变为“已支付”，短信和邮件各收到一条通知。

### 场景 2：银行卡因超限额失败时订单仍为“待支付”、没有发出通知；改用微信支付后成功。

### 场景 3：对已支付的订单再次支付、取消已支付的订单，都被拒绝，并且 没有 调用任何支付渠道（输出

### 中没有“发起支付”字样）。

### 场景 4：已支付订单可以发货，待支付订单可以取消，最终状态分别为 SHIPPED 和 CANCELLED 。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

场景 5、6：非法支付方式、非法金额、重复注册、未接入的支付方式都给出清晰的错误信息。

代码审查： `OrderService` 不出现具体渠道的类名； `Order` 没有 `setStatus` ；依赖字段都是 `private` `final` 。

### 8.13.7 扩展挑战

1. **接入数字人民币**：新增 `DigitalRmbPaymentService` 和枚举常量 `DIGITAL_RMB` 。完成后检查：除了新增的 类、常量和组合根中的一行注册代码，还改了别的文件吗？如果改了，说明设计还有改进空间。
2. **支持退款**：并非所有渠道都支持原路退款。新增接口 `Refundable` ，只让支持退款的实现类实现它； `OrderService.refund(Order)` 先用 `canTransitionTo(REFUNDED)` 校验状态，再用 `instanceof` 模式匹配判 断渠道是否支持退款。这里用 `instanceof` 合理吗？（回顾 8.3.6 节的“开发者思维”。）
3. **用 sealed 类型表达支付结果**：参考 8.10.3 节，把 `PaymentResult` 改成 `sealed interface` ，成功和失败 分别是两个 record，让 `switch` 帮你检查是否处理了所有结果。
4. **消除重复的解析代码**： `OrderStatus.fromCode` 与 `PaymentMethod.fromCode` 几乎一样。学完第 10 章泛型 后，写一个通用的 `EnumParser.parse(Class<E> type, String code)` ，让两个枚举共用。
5. **编写单元测试**：学完第 48 章后，为 `canTransitionTo` 的全部 36 种组合、 `PaymentRequest` 的校验规则和

`OrderService` 的六个场景编写 JUnit 测试，并使用 8.11 节介绍的测试替身。

### 8.14 面试题

### 初级 Beginner

**Q1. 什么是多态？Java 实现多态需要哪些条件？**

**参考答案：** 多态是指同一个方法调用，作用在不同类型的对象上产生不同的行为。Java 中需要三个条件：存 在继承或接口实现关系；子类重写了父类（或实现了接口）的方法；通过父类型的引用指向子类对象并调用该 方法。例如 `Payment p = new AlipayPayment(); p.pay(...)` 执行的是支付宝的实现。它的价值在于调用方只 依赖父类型，新增子类时调用方代码不用修改。

**考察点：** 能否说出三个条件，并用业务例子说明多态的价值（可扩展），而不只是背定义。

**Q2. 重写（Override）和重载（Overload）有什么区别？**

**参考答案：** 重写发生在父子类之间，方法名和参数列表都相同，返回类型相同或协变，访问权限不能更严 格，在 **运行期** 根据对象的真实类型决定调用哪个实现；重载发生在同一个类中，方法名相同、参数列表不 同，在 **编译期** 根据实参的声明类型选定。一句话：重载看参数，编译时定；重写看对象，运行时定（第 5 章）。

**考察点：** 是否理解“编译期 vs 运行期”这一本质区别（实际后果见 Q9）。

**Q3. 抽象类和接口有什么区别？分别在什么时候使用？**

**参考答案：** 设计含义上，抽象类表达 is-a，用来共享状态和流程骨架；接口表达能力与契约。语法上，类只 能继承一个抽象类，但可以实现多个接口；抽象类可以有实例字段和构造器，接口只能有常量，方法默认

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

`public` （Java 8 起可以有 default、static 方法）。选择上，默认先用接口定义契约；多个实现需要共享字段 或固定流程时，再加一个实现该接口的抽象骨架类，例如 `PaymentService` + `AbstractPaymentService` 。 **考察点：** 能否从设计含义讲起，知道 Java 8 之后接口的变化，并给出“接口 + 抽象骨架类”的组合用法。

**Q4. 枚举相比用** `static final` **的 String 或 int 常量，有什么优点？** **参考答案：** 一是类型安全，非法值在编译期就被拒绝；二是可读，日志里是 `PAID` 而不是 `2` ；三是能力强， 枚举是完整的类，可以带字段、方法、实现接口；四是配合 switch 表达式做穷举检查，新增常量时编译器会 指出所有未处理的地方；五是天然单例、线程安全，可以用 `==` 比较。

**考察点：** 是否理解类型安全与编译期检查，是否知道枚举可以承载行为。

### 中级 Intermediate

**Q5. 多态在 JVM 层面是怎样实现的？** **参考答案：** 编译器把实例方法调用编译成 `invokevirtual` （通过接口调用时是 `invokeinterface` ），字节码 中只记录“调用某个类型的某个方法签名”的符号引用。运行时，JVM 根据栈上接收者对象的对象头找到它 的真实类，再在该类的虚方法表（vtable）中查找对应条目：子类的方法表复制自父类，被重写的方法在同一 位置替换为子类实现，所以只需按固定序号取表项。静态方法（ `invokestatic` ）、构造器和 `super.xxx()` （ `invokespecial` ）不参与动态绑定，字段访问和重载选择也在编译期确定。JIT 还会内联只出现一种类型的 调用点，开销很小。

**考察点：** 是否能区分编译期符号引用与运行期查找，是否知道字段、静态方法、重载不参与多态。

**Q6. 为什么说“组合优于继承”？什么情况下仍然应该使用继承？** **参考答案：** 继承是最强的耦合：子类暴露父类的全部公开方法，又依赖父类的实现细节，父类一变子类就可 能出错（脆弱基类问题）。例如继承 `ArrayList` 只重写 `add` 做校验， `addAll` 、 `add(int, E)` 、 `set` 都能绕 过。组合则只通过对方的公开契约协作，可以只暴露需要的方法、随时更换内部实现，也不占用唯一的继承名 额。继承仍然适用于：真正的 is-a 且满足里氏替换原则；父类专门为继承而设计、明确了扩展点（模板方 法、 `OncePerRequestFilter` 这类框架基类）；父子类由同一团队维护。

**考察点：** 能否举出具体的继承破坏封装的例子，并给出继承的合理使用边界，而不是绝对化地否定继承。

**Q7. record 是什么？适合什么场景？和 Lombok 的** `@Data` **有什么区别？** **参考答案：** record 是 Java 16 引入的不可变数据载体，声明组件后编译器自动生成 `private final` 字段、 规范构造器、同名访问器、 `equals` 、 `hashCode` 、 `toString` ，可以用紧凑构造器做校验和规范化。它适合 DTO、值对象、多返回值、复合 key；不适合状态会变化的实体和 JPA 实体。与 `@Data` 相比，record 是语言 特性、天然不可变、访问器没有 `get` 前缀； `@Data` 会生成 setter，对象可变（第 30 章）。注意 record 只 是浅不可变。

**考察点：** 是否理解 record 的不可变语义和适用边界，是否知道浅不可变问题。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**Q8. 构造器能被重写吗？在父类构造器中调用可被重写的方法会有什么问题？** **参考答案：** 构造器不能被继承，因此也不能被重写，只能通过 `super(...)` 调用父类构造器。父类构造器先 于子类字段初始化执行，而动态绑定在构造器中同样生效，所以父类构造器调用的可重写方法实际执行的是子 类版本，此时子类字段还是默认值（ `null` 、0），容易导致空指针或逻辑错误。构造器中应只调用 `private` 、 `static` 或 `final` 方法，“创建后初始化”的逻辑交给工厂方法或框架的 `@PostConstruct` 回调。 **考察点：** 是否理解对象构造顺序与动态绑定的相互作用。

### 实践 Practical

**Q9. 把** `equals` **的参数写成** `Order` **而不是** `Object` **，会出现什么问题？工程上怎样避免？** **参考答案：** `equals(Order)` 是对 `Object.equals(Object)` 的重载而不是重写。直接用 `Order` 类型的变量调 用时结果正确，但 `HashSet` 、 `ArrayList.contains` 、 `HashMap` 等集合内部按 `Object` 类型调用 `equals` ，用 到的仍是 `Object` 的默认实现（比较引用），于是去重失效、查找失败，而且没有任何报错。避免方法：重写 时一律加 `@Override` （写错签名会编译失败）；用 IDE 生成或直接使用 record； `equals` 和 `hashCode` 一起 重写；为去重逻辑写单元测试。

**考察点：** 能否把“重载在编译期按声明类型选择”与集合的内部行为联系起来，并给出工程化的预防手段。

**Q10. 怎样用枚举实现订单状态流转校验？数据库中应该存什么？** **参考答案：** 在 `OrderStatus` 中提供 `canTransitionTo(OrderStatus target)` ，用 switch 表达式描述每个状态 允许去往的目标状态，终态返回 `false` ；实体 `Order` 不提供 `setStatus` ，只提供 `changeStatus(target)` ， 在其中调用 `canTransitionTo` 校验，非法时抛出异常。switch 表达式的穷举检查保证新增状态时必须补充规 则。数据库存 `name()` ，不能存 `ordinal()` （插入新常量会让序号错位）。多实例并发时，最终靠 `UPDATE` `... WHERE status = '`旧状态' 这样的条件更新兜底。

**考察点：** 能否把规则集中、入口唯一、编译器兜底、持久化方式、并发安全这几层都讲到。

**Q11. 接口的 default 方法有什么用？两个接口有同名的 default 方法怎么办？** **参考答案：** default 方法让接口在发布后仍能新增方法而不破坏已有的实现类，JDK 用它给 `Collection` 增加 了 `stream()` 、给 `Iterable` 增加了 `forEach()` 。冲突时遵循三条规则：类中的具体方法优先于接口的 default 方法；子接口的 default 方法优先于父接口；仍然无法决定时，实现类必须重写该方法，可以用 接 口名`.super.`方法名`()` 显式调用某个接口的默认实现，否则编译报错 `inherits unrelated defaults` 。 **考察点：** 是否理解 default 方法的设计动机（接口演进），是否掌握冲突解决规则。

### 场景 Scenario

**Q12. MiniMall 要接入第四种支付方式（例如数字人民币），怎样设计才能让改动最小？** **参考答案：** 前提是现有设计已经面向接口： `PaymentService` 定义契约，各渠道实现它， `OrderService` 通过 注册表按 `PaymentMethod` 查找实现。接入新渠道时只需要：新增 `DigitalRmbPaymentService` （继承 `AbstractPaymentService` ，只实现 `doPay` ）；在 `PaymentMethod` 中新增常量；在组合根中注册（使用 Spring 后，加上 `@Component` 即可被自动收集）。 `OrderService` 和其他渠道的代码都不用改，符合开闭原

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

则。如果现有代码是 `if-else` 判断支付类型，应先重构，再接入。工程上还要考虑配置、回调验签、对账和 灰度开关。

**考察点：** 是否能用开闭原则与策略模式解决扩展问题，能否兼顾工程上的配置、回调与发布。

**Q13. Code Review 时你看到同事写了** `class OrderService extends RedisUtil` **，目的是复用缓存方法。你** **会怎么评价，怎么改？**

**参考答案：** 这是为复用代码而滥用继承：“订单服务是一个 Redis 工具”不成立。后果是 `OrderService` 暴 露了 `RedisUtil` 的全部公开方法、与缓存细节强耦合、占用了唯一的继承名额，测试时也难以替换缓存。应 改为组合：把缓存能力作为依赖通过构造器注入（例如 `ProductCache` 或 Spring 的 `StringRedisTemplate` ， 第 45 章）。评审意见要讲清原因和改法，而不只是说“不要这样写”。

**考察点：** 能否识别继承滥用，给出组合 + 依赖注入的改法，以及代码评审中的沟通方式。

**Q14. 前端把订单状态以字符串传给后端，怎样安全地转换成枚举？如果前后端对大小写约定不一致怎么办？** **参考答案：** 不要直接调用 `valueOf` ：它区分大小写、不去除空格，遇到未知值抛

`IllegalArgumentException` 、遇到 `null` 抛 `NullPointerException` ，处理不当会变成 500。应在枚举中提供 `fromCode` ：判空， `strip()` 后用 `toUpperCase(Locale.ROOT)` 规范化再与 `name()` 匹配，失败时抛出列出可 选值的异常，并在调用它的边界处捕获、转换成表示“参数错误”的业务异常（第 11 章），最终返回 400； 不要让全局处理器把所有 `IllegalArgumentException` 都映射成 400（第 35 章 35.7.5 节）。接口文档写明可 选值和大小写约定。

**考察点：** 是否了解 `valueOf` 的行为细节，是否有“在系统边界统一解析和校验外部输入”的意识。

### 8.15 本章小结

- **继承** 建立 is-a 关系： `private` 字段存在于子类对象中但不能直接访问，构造器不继承；父类构造器先执 行，子类构造器第一句必须是 `super(...)` 或 `this(...)` ；类只能单继承。
- **重写与重载** 的本质区别在于决定时机：重写在运行期按对象的真实类型选择，重载在编译期按参数的声明 类型选择。重写一律加 `@Override` ；把 `equals(Object)` 写成 `equals(Order)` 会变成重载，集合去重随之 失效。
- **多态** 让调用方只依赖父类型：编译器按编译期类型检查“能调用什么”，JVM 通过 `invokevirtual` / `invokeinterface` 和方法表在运行期决定“执行哪个实现”。字段、静态方法和重载选择 不参与多态。向下转型前用 `instanceof` 模式匹配。
- **抽象类** 不能实例化，可以强制子类实现抽象方法；模板方法用 `final` 的骨架方法固定流程，把变化的步 骤交给子类。不要在构造器中调用可重写的方法。
- **接口** 定义契约，一个类可以实现多个接口；default 方法支持接口演进，冲突时必须显式重写。**面向接口** **编程 + 构造器注入** 让业务代码与实现解耦，可替换、可测试、可代理，这正是第 28 章 Spring 依赖注入 的基础；只有一个实现的类不必强行抽接口。
- **组合优于继承**：继承暴露父类全部方法、依赖父类实现细节；只想复用代码时，持有对方作为字段并转发 调用。真正的 is-a 且父类为继承而设计时，继承仍然合适。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

- **枚举** 用类型表达有限取值，可以带字段和方法；switch 表达式对枚举做穷举检查；外部输入用宽容的 `fromCode` 解析而不是直接 `valueOf` ； `canTransitionTo` 把状态流转规则集中在一处；数据库存 `name()` ，不存 `ordinal()` 。
- **record** 是不可变数据载体，自动生成构造器、访问器、 `equals` 、 `hashCode` 、 `toString` ；紧凑构造器负 责校验与规范化；它只是浅不可变，可变组件要做防御性拷贝；DTO 优先使用 record，实体使用普通 类。
- **嵌套类**：优先使用静态嵌套类；匿名内部类是 Lambda 的前身，只能捕获 effectively final 的局部变量； sealed 类型配合模式匹配，适合为“有限几种形态”的概念建模。

**知识连接** **本章知识的后续应用**

- 第 9、10、11、12 章： `equals` / `hashCode` 契约与 HashMap、泛型接口、异常继承体系、用 Lambda 替代匿名内部类。
- 第 14、28、29 章：动态代理与迷你 IoC 容器，Spring 依赖注入与 AOP 代理——本章的支付模块 将交给 Spring 组装。
- 第 31、34、35 章：用 record 编写 DTO、参数校验与统一错误响应。
- 第 55、56 章：SOLID 原则，策略、模板方法与装饰器模式。

### 8.16 掌握检查清单（Mastery Checklist）

我能不看资料写出带构造器链的父类与子类，并解释“父类没有无参构造器”时的编译错误及正确修复。

我能说清子类继承了什么、没有继承什么，并画出一个子类对象的内存结构。

我能用一张表比较重写与重载，并解释 `equals(Order)` 为什么会导致 HashSet 去重失效。

我能判断一段代码中字段访问、静态方法调用、重载调用、重写调用分别在编译期还是运行期确定，并用 `javap -c` 验证。

我能读懂 ClassCastException 的异常信息，定位错误的强转，并用多态或 `instanceof` 模式匹配修复。

我能用抽象类实现模板方法，正确选择 `final` 、 `protected abstract` 、钩子方法和 `private` 修饰符。

我能独立设计一个接口及其多个实现，用构造器注入的方式让业务类只依赖接口，并为它编写测试替身。

我能在具体场景中做出抽象类、接口、组合、枚举之间的选择，并说出理由。

我能识别继承滥用（例如为复用代码而继承工具类），并把它重构为组合。

我能编写带字段、 `fromCode` 解析和 `canTransitionTo` 状态流转校验的枚举，并解释为什么数据库中存 `name()` 而不是 `ordinal()` 。

我能用 record 编写 DTO，在紧凑构造器中完成校验、规范化和防御性拷贝，并能说出 record 不适合的

场景。

我能解释 Spring 依赖注入与本章“手动组装对象”的对应关系，以及多个实现同时存在时 Spring 为什

么会启动失败。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 8.17 练习答案与解析

**练习 8-1 解答**　`private` 字段会随对象一起存在： `new Product(...)` 创建的对象中确实有 `id` 、 `createdAt` 、 `updatedAt` 的存储空间，但子类代码不能直接访问它们（编译报 `has private access` ），只能 通过父类提供的 `public` 或 `protected` 方法间接使用。构造器不会被继承：子类有自己的构造器（没写时编 译器生成默认构造器，其中只有一句 `super();` ），并通过 `super(...)` 调用父类构造器来初始化父类那部分 状态。堆中只有 **一个** `Product` 对象：对象头中的类型指针指向 `Product` 的类信息，对象体中依次是从 `BaseEntity` 继承的字段和 `Product` 自己的字段。不存在一个单独的 `BaseEntity` 对象。 **练习 8-2 解答**　最可能是 `equals` 的参数写成了具体类型（如 `equals(Order other)` ），成了 `Object.equals(Object)` 的重载。重载在编译期按参数的声明类型选择：手写 `a.equals(b)` 时 `b` 声明为 `Order` ，选中新写的 `equals(Order)` ，结果为 `true` ； `HashSet` 源码中参数声明为 `Object` ，选中的是 `equals(Object)` ，而 `Order` 没有重写它，运行时执行 `Object` 的默认实现——比较引用。这就是“单独测试 正确、放进集合失效”的原因（详见 8.2.3 节调试训练）。修复： `@Override public boolean equals(Object` `o)` 。

**练习 8-3 解答**　动机是 **接口演进**：Java 8 要给 `Collection` 、 `Iterable` 、 `List` 等已经被无数类实现的接口 增加 `stream()` 、 `forEach()` 、 `sort()` 等方法。如果只能加抽象方法，所有实现类都会编译失败；default 方 法提供了默认实现，老代码不改也能编译。它与抽象类具体方法的本质区别在于 **状态**：接口不能有实例字 段，default 方法要用到对象的数据时只能借助接口中的其他方法；抽象类的具体方法可以读写实例字段，访 问权限也不限于 `public` 。此外，一个类可以实现多个接口，所以 default 方法有冲突问题，需要“类优先、 子接口优先、否则必须重写”的规则；抽象类只能单继承，没有这类冲突。

**练习 8-4 解答**　`ordinal()` 是常量的声明顺序。只要有人在中间插入、删除或调整常量的顺序，序号就会整 体变化，数据库里已存的数字随之被解读成另一个状态，而且不会有任何报错。应当存 `name()` ，例如 MiniMall `orders.status` 列中的 `'PAID'` 。页面上改叫“付款成功”只是展示文案的变化，应修改 `PAID` 常 量的 `description` （例如 `PAID("`付款成功`")` ），**不要** 改常量名 `PAID` ——它已经被存进数据库、写进接口文 档，改名会导致历史数据无法解析。

**练习 8-5 解答**　输出：

普通商品 ` VirtualProduct.describe ->  `虚拟商品

` VirtualProduct.describe ->  `虚拟商品 虚拟商品

第 1 行：字段不参与多态， `p.type` 按编译期类型 `Product` 读取父类字段。第 2 行： `describe()` 被重写， 按运行期类型执行 `VirtualProduct.describe` ，其中的 `type` 指 `VirtualProduct` 自己声明的字段。第 3 行： 继承来的 `show()` 中调用的是 `this.describe()` ， `this` 是 `VirtualProduct` 对象，仍动态绑定到子类版本。 第 4 行：强转后编译期类型变为 `VirtualProduct` ，读到子类字段。同名字段造成两个 `type` 并存（字段隐 藏），实际开发中应避免。

**练习 8-6 解答**　输出：

```
SmsNotifier.send(Payment)
Notifier.send(AlipayPayment)
```

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

方法调用分两步决定。第一次调用：**编译期** 按实参的声明类型 Payment 在 Notifier 中选定 send(Payment) ；**运行期** 接收者是 SmsNotifier ，它重写了 send(Payment) ，于是执行子类版本。第二次调 用：编译期实参类型是 AlipayPayment ，选定更具体的 send(AlipayPayment) ；运行期 SmsNotifier 没有重 写这个方法，执行从 Notifier 继承来的版本。记住：先由编译器按参数类型选“哪个签名”（重载），再由 JVM 按接收者类型选“哪个实现”（重写）。

**练习 8-7 解答**　输出：

A 构造器 B 字段初始化

B 构造器，name = b C 带参构造器：默认

C 无参构造器

C() 的第一句 this("默认") 委托给 C(String) ； C(String) 隐式调用 super() 进入 B() ； B() 先执行 super() 打印“A 构造器”，父类构造器返回后才执行 B 的字段初始化器 name = initName() ，再执行 B() 剩余语句。之后回到 C(String) ，最后回到 C() 中 this(...) 之后的语句。规则：字段初始化发生在 super(...) 返回之后、构造器剩余语句之前；用 this(...) 委托的构造器不会重复执行父类构造器和字段初 始化。

**练习 8-8 解答**　输出 addCount = 6 、 size = 3 。 HashSet 没有重写 addAll ，它继承的 AbstractCollection.addAll 会遍历参数、对每个元素调用 add ——而 add 已被子类重写并计数。于是 addAll 先加了 3，内部的 3 次 add 又各加 1。这正是 8.7.1 节的脆弱基类问题：子类的正确性依赖父类 “ addAll 是否调用 add ”这一未写进契约的实现细节（对照 8.7.1 节， ArrayList.addAll 恰恰不调用 add ）。只删掉 addAll 的重写也不可靠，因为仍然依赖同一个实现细节。正确做法是改用组合：

**Java**

_// 组合版本：不再继承 HashSet，计数逻辑完全由自己掌控_ class CountingTags {

 private final Set\<String\> tags = new HashSet\<\>(); private int addCount = 0;

 public boolean add(String tag) { addCount++;

 return tags.add(tag); }

 public void addAll(Collection\<String\> newTags) { for (String tag : newTags) {

 add(tag); }

 } public int getAddCount() {

 return addCount; }

 public int size() { return tags.size();

 } }

同样添加三个标签，组合版本的输出为：

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

addCount = 3 size = 3

### 练习 8-9 解答　参考实现：

**DiscountDemo.java** **Java**

import java.math.BigDecimal; import java.math.RoundingMode;

import java.util.List;

interface DiscountPolicy { String name();

 _/\*\* 输入原价，返回优惠后的价格。 \*/_ BigDecimal apply(BigDecimal originalAmount); }

class NoDiscount implements DiscountPolicy { @Override

 public String name() { return "无优惠";

 }

 @Override public BigDecimal apply(BigDecimal originalAmount) { return originalAmount;

 } }

class FullReductionDiscount implements DiscountPolicy { private final BigDecimal threshold; private final BigDecimal reduction;

 FullReductionDiscount(String threshold, String reduction) { this.threshold = new BigDecimal(threshold); this.reduction = new BigDecimal(reduction); }

 @Override public String name() {

 return "满" + threshold + "减" + reduction; }

 @Override public BigDecimal apply(BigDecimal originalAmount) { if (originalAmount.compareTo(threshold) \>= 0) { return originalAmount.subtract(reduction); }

 return originalAmount; }

}

class PercentageDiscount implements DiscountPolicy { private final BigDecimal rate; _// 0.85 表示八五折_

 PercentageDiscount(String rate) { this.rate = new BigDecimal(rate); }

 @Override

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 public String name() { return "折扣率 " + rate;

 }

 @Override public BigDecimal apply(BigDecimal originalAmount) {

 return originalAmount.multiply(rate); }

}

class OrderPriceCalculator { private final DiscountPolicy discountPolicy;

 OrderPriceCalculator(DiscountPolicy discountPolicy) { this.discountPolicy = discountPolicy;

 }

 BigDecimal calculate(BigDecimal originalAmount) { BigDecimal result = discountPolicy.apply(originalAmount); if (result.signum() \< 0) { _// 兜底：任何策略都不能把价格算成负数_ result = BigDecimal.ZERO;

 } return result.setScale(2, RoundingMode.HALF\_UP);

 } }

public class DiscountDemo { public static void main(String\[\] args) {

 List\<DiscountPolicy\> policies = List.of(new NoDiscount(), new FullReductionDiscount("300", "30"), new PercentageDiscount("0.85")); for (DiscountPolicy policy : policies) {

 OrderPriceCalculator calculator = new OrderPriceCalculator(policy); System.out.println(policy.name() + "：328.00 -\> " + calculator.calculate(new BigDecimal("328.00")) + "，199.99 -\> " + calculator.calculate(new BigDecimal("199.99"))); }

 } }

### 运行结果：

无优惠：328.00 -\> 328.00，199.99 -\> 199.99 满300减30：328.00 -\> 298.00，199.99 -\> 199.99

折扣率 0.85：328.00 -\> 278.80，199.99 -\> 169.99

### 要点： OrderPriceCalculator 只依赖 DiscountPolicy 接口，新增“第二件半价”等策略时不用修改它（开

### 闭原则，即策略模式）。金额用字符串构造 BigDecimal （第 6 章）；舍入和“结果不能为负”的兜底统一放 在计算器最后一步，任何策略都无法绕过。199.99 × 0.85 = 169.9915，按 HALF\_UP 保留两位得到 169.99。

### 练习 8-10 解答　参考实现：

**ProductStatusDemo.java** **Java**

import java.util.Arrays; import java.util.Locale;

enum ProductStatus { ON\_SALE("在售"),

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

 OFF\_SALE("已下架");

 private final String description;

 ProductStatus(String description) { this.description = description;

 }

 public String getDescription() { return description;

 }

 public boolean isPurchasable() { return this == ON\_SALE;

 }

 _/\*\* 同时支持编码（ON\_SALE，忽略大小写）和中文描述（在售）。 \*/_ public static ProductStatus fromText(String text) { if (text == null \|\| text.isBlank()) {

 throw new IllegalArgumentException("商品状态不能为空"); }

 String value = text.strip(); for (ProductStatus status : values()) { if (status.name().equals(value.toUpperCase(Locale.ROOT)) \|\| status.description.equals(value)) { return status;

 } }

 throw new IllegalArgumentException("未知的商品状态：" + text + "，可选值：" + Arrays.toString(values())); }

}

public class ProductStatusDemo { public static void main(String\[\] args) {

 for (String input : new String\[\] {"on\_sale", " OFF\_SALE ", "在售", "deleted"}) { try {

 ProductStatus status = ProductStatus.fromText(input); System.out.println("\[" + input + "\] -\> " + status + "，可购买：" + status.isPurchasable()); } catch (IllegalArgumentException e) { System.out.println("\[" + input + "\] -\> " + e.getMessage()); }

 } }

}

### 运行结果：

\[on\_sale\] -\> ON\_SALE，可购买：true \[ OFF\_SALE \] -\> OFF\_SALE，可购买：false

\[在售\] -\> ON\_SALE，可购买：true \[deleted\] -\> 未知的商品状态：deleted，可选值：\[ON\_SALE, OFF\_SALE\]

### 要点：先判空并 strip() ，再分别与 name() （转大写后）和中文描述比较； isPurchasable() 把“能否购 买”的规则放在枚举里，调用方不必写 status == ON\_SALE 这样的判断；错误消息列出全部可选值，方便调 用方自查。

### 练习 8-11 解答　参考实现：

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

**MoneyDemo.java** **Java**

import java.math.BigDecimal; import java.math.RoundingMode;

import java.util.Objects;

record Money(BigDecimal amount) {

 Money { Objects.requireNonNull(amount, "金额不能为空");

 if (amount.signum() \< 0) { throw new IllegalArgumentException("金额不能为负数：" + amount); }

 amount = amount.setScale(2, RoundingMode.HALF\_UP); _// 统一保留两位小数_ }

 static Money of(String value) { return new Money(new BigDecimal(value));

 }

 Money add(Money other) { return new Money(amount.add(other.amount)); _// 返回新对象，自身不变_ }

 Money multiply(int quantity) { return new Money(amount.multiply(BigDecimal.valueOf(quantity))); }

}

public class MoneyDemo { public static void main(String\[\] args) {

 Money unitPrice = Money.of("19.9"); Money total = unitPrice.multiply(3).add(Money.of("0.3"));

 System.out.println("unitPrice = " + unitPrice + "，total = " + total); boolean same = Money.of("2.0").equals(Money.of("2.00"));

 System.out.println("2.0 与 2.00 相等：" + same); try {

 Money.of("-1"); } catch (IllegalArgumentException e) {

 System.out.println("创建失败：" + e.getMessage()); }

 } }

### 运行结果：

unitPrice = Money\[amount=19.90\]，total = Money\[amount=60.00\]

2.0 与 2.00 相等：true 创建失败：金额不能为负数：-1

### 要点：紧凑构造器先校验，再通过给参数 amount 重新赋值完成规范化，最终写入字段的是两位小数的值。规

范化还带来一个好处：第 6 章讲过 new BigDecimal("2.0").equals(new BigDecimal("2.00")) 为 false （scale 不同），而这里两个 Money 的 scale 被统一为 2，record 自动生成的 equals 就能得到符合业务直 觉的结果。 add 、 multiply 返回新对象而不修改自身，这是不可变值对象的标准写法。 **练习 8-12 解答**　第一次报错： SmsNotification 的构造器没有写 super(...) ，编译器自动插入 super() ， 而 BaseNotification 只有带 Long 参数的构造器（ required: Long ， found: no arguments ）。第二次报

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

错：同事补的无参构造器没有给 final 字段 userId 赋值，而 final 字段必须在每个构造器结束前被赋值， 所以报 variable userId might not have been initialized 。

这个建议的方向是错的：它试图让父类“迁就”子类的错误，却破坏了父类的设计意图—— BaseNotification 要求每个通知都必须有 userId 。如果 userId 不是 final ，第二次编译会通过，但所有 短信通知的 userId 都是 null ，问题从编译期被推迟到了运行期，更难发现。正确修复是在子类构造器的第 一行把参数交给父类：

**Java**

class SmsNotification extends BaseNotification { private final String phone;

 SmsNotification(Long userId, String phone) { super(userId); _// 第一条语句：把 userId 交给父类初始化_

 this.phone = phone; }

}

为子类加上 toString() 后， new SmsNotification(42L, "138\*\*\*\*1111") 打印 SmsNotification{userId=42, phone=138\*\*\*\*1111} 。

**练习 8-13 解答**　record 自动生成的 equals 对每个引用类型组件调用 Objects.equals 比较，而数组没有 重写 equals ，比较的是引用——两个内容相同的数组是两个不同的对象，所以 a.equals(b) 为 false ， hashCode 也不同， HashSet 无法去重。同理，数组的 toString() 输出的是

\[Ljava.lang.String;@6f496d9f 这样的“类型@哈希码”。修复方法是把数组换成 List （ List 的 equals 、 hashCode 、 toString 都基于内容），并在紧凑构造器中做防御性拷贝：

**Java**

record ProductTags(Long productId, List\<String\> tags) { ProductTags {

 tags = List.copyOf(tags); _// 防御性拷贝 + 不可修改_ }

}

修复后的输出：

a.equals(b) = true 去重后数量 = 1

a = ProductTags\[productId=1001, tags=\[新品, 包邮\]\]

也可以保留数组并手动重写 equals 、 hashCode 、 toString （使用 Arrays.equals 等方法），但代码多、易 出错，数组还能被外部修改，不推荐。

**练习 8-14 解答**　问题一： case PENDING\_PAYMENT 末尾漏写了 break ，执行完 text = "待支付" 后 **穿透** **（fall-through）** 进入 case PAID ，被覆盖成“已支付”。问题二： REFUNDED 等状态没有对应的 case ，落 进了 default 。根本原因是“状态 → 文案”的映射写在了枚举之外，每次新增状态都要记得来改。 最好的修复是像 8.8.6 节那样把文案放进枚举本身（每个常量带一个 description 字段），调用方不再需要 switch：

|  |  | Java 后端开发完整自学教材 · 第一卷（中） | 第 8 章 面向对象（二） |
| --- | --- | --- | --- |
|  |  |  | **Java** |
| static | String | statusText(OrderStatus status) { |  |

 return status.getDescription(); _// 文案跟着枚举常量走，不再需要 switch_ }

### 修复后的输出：

NO1001 状态：待支付 NO1002 状态：已发货

NO1003 状态：已退款

### 如果确实需要 switch，就改用 switch 表达式（箭头语法不会穿透），并且不写 default ，让穷举检查在新增

### 常量时报错。对于老代码中的 switch 语句，可以用 javac -Xlint:fallthrough 让编译器提示可能的穿透：

StatusTextDemo.java:12: warning: \[fallthrough\] possible fall-through into case case PAID:

 ^ 1 warning

**练习 8-15 解答**　继承方案的问题：一是 **组合爆炸**，“实物/虚拟”“普通/预售”“自营/商家”每个维度都 是二选一，用继承表达所有组合需要 2 × 2 × 2 = 8 个子类，再加一个维度就翻倍；二是 **运行时无法改变**， 对象一旦创建，类型就固定了，大促时把运费规则从“满 99 包邮”改成“满 49 包邮”无法通过继承实现； 三是单继承只能表达一个维度。替代方案：把“是什么”和“怎么算”拆开——商品类型只是标签，用枚 举；运费规则有不同算法，用接口；商品通过组合持有运费规则，需要时随时替换。

**ShippingDesignDemo.java** **Java**

import java.math.BigDecimal;

_// 维度一：商品类型 —— 只是一个“标签”，用枚举_ enum ProductType {

 PHYSICAL, VIRTUAL }

_// 维度二：运费规则 —— 有不同算法，用接口（策略）_ interface ShippingPolicy {

 BigDecimal fee(BigDecimal orderAmount);

 default boolean requiresDelivery() { return true;

 } }

class FlatRateShipping implements ShippingPolicy { private final BigDecimal fee;

 private final BigDecimal freeThreshold;

 FlatRateShipping(String fee, String freeThreshold) { this.fee = new BigDecimal(fee);

 this.freeThreshold = new BigDecimal(freeThreshold); }

 @Override public BigDecimal fee(BigDecimal orderAmount) {

 return orderAmount.compareTo(freeThreshold) \>= 0 ? new BigDecimal("0.00") : fee; }

}

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

class NoDelivery implements ShippingPolicy { @Override

 public BigDecimal fee(BigDecimal orderAmount) { return new BigDecimal("0.00");

 }

 @Override public boolean requiresDelivery() {

 return false; }

}

_// 商品通过组合拥有这些能力，而不是为每种组合写一个子类_

| class Product |  { |  |
| --- | --- | --- |
| private | final |  String name; |
| private | final ProductType type; |  |

 private ShippingPolicy shippingPolicy; _// 运营活动期间可以随时替换_

 Product(String name, ProductType type, ShippingPolicy shippingPolicy) { this.name = name;

 this.type = type; this.shippingPolicy = shippingPolicy;

 }

 void changeShippingPolicy(ShippingPolicy newPolicy) { this.shippingPolicy = newPolicy;

 }

 String quote(BigDecimal orderAmount) { return name + "（" + type + "）运费 " + shippingPolicy.fee(orderAmount) + "，需要物流：" + shippingPolicy.requiresDelivery(); }

}

public class ShippingDesignDemo { public static void main(String\[\] args) {

 Product keyboard = new Product("机械键盘", ProductType.PHYSICAL, new FlatRateShipping("8.00", "99.00")); Product vipCard =

 new Product("年度会员卡", ProductType.VIRTUAL, new NoDelivery());

 System.out.println(keyboard.quote(new BigDecimal("59.00"))); System.out.println(vipCard.quote(new BigDecimal("199.00")));

 _// 大促：所有实物商品改为满 49 包邮 —— 换一个策略对象即可，不需要新的子类_ keyboard.changeShippingPolicy(new FlatRateShipping("8.00", "49.00")); System.out.println(keyboard.quote(new BigDecimal("59.00"))); }

}

### 运行结果：

机械键盘（PHYSICAL）运费 8.00，需要物流：true 年度会员卡（VIRTUAL）运费 0.00，需要物流：false

机械键盘（PHYSICAL）运费 0.00，需要物流：true

### 新增运费规则只需新增一个 ShippingPolicy 实现；新增一个维度（例如预售）只需给 Product 加一个字 段，而不是让子类数量翻倍。

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二）

### 练习 8-16 解答　参考实现：

**RetryDemo.java** **Java**

interface NotificationSender { void send(Long userId, String content);

}

_// 模拟一个不稳定的短信网关：前两次调用都会失败_

| class FlakySmsSender | implements | NotificationSender { |  |
| --- | --- | --- | --- |
| private int |  calls = 0; |  |  |
| @Override |  |  |  |
| public void | send(Long userId, String content) { |  |  |

 calls++; if (calls \<= 2) {

 throw new IllegalStateException("短信网关超时（第 " + calls + " 次调用）"); }

 System.out.println(" \[SMS\] -\> 用户 " + userId + "：" + content); }

}

_// 装饰器：自己也实现 NotificationSender，内部“持有”另一个 NotificationSender_ class RetryingNotificationSender implements NotificationSender { private final NotificationSender delegate;

 private final int maxAttempts;

 RetryingNotificationSender(NotificationSender delegate, int maxAttempts) { this.delegate = delegate;

 this.maxAttempts = maxAttempts; }

 @Override public void send(Long userId, String content) { for (int attempt = 1; ; attempt++) {

 try { delegate.send(userId, content);

 return; } catch (IllegalStateException e) {

 System.out.println(" 第 " + attempt + " 次失败：" + e.getMessage()); if (attempt \>= maxAttempts) {

 throw e; }

 } }

 } }

public class RetryDemo { public static void main(String\[\] args) {

 System.out.println("最多尝试 3 次："); NotificationSender sender =

 new RetryingNotificationSender(new FlakySmsSender(), 3); sender.send(42L, "您的订单已发货");

 System.out.println("最多尝试 2 次："); NotificationSender strict =

 new RetryingNotificationSender(new FlakySmsSender(), 2); try {

 strict.send(43L, "您的订单已发货"); } catch (IllegalStateException e) {

Java 后端开发完整自学教材 · 第一卷（中） 第 8 章 面向对象（二） `             System.out.println( `" 最终失败，交给上层处理："`  + e.getMessage()); `

```
        }    }
}
```

运行结果：

最多尝试`  3  `次： 第`  1  `次失败：短信网关超时（第`  1  `次调用）

 第`  2  `次失败：短信网关超时（第`  2  `次调用） `   [SMS] ->  `用户`  42 `：您的订单已发货

最多尝试`  2  `次：

| 第`  1  `次失败：短信网关超时（第 | `  1  `次调用） |
| --- | --- |
| 第`  2  `次失败：短信网关超时（第 | `  2  `次调用） |
|  | 最终失败，交给上层处理：短信网关超时（第`  2  `次调用） |
| `RetryingNotificationSender` |  自己实现 `NotificationSender` ，内部持有被包装的另一个 |
| `NotificationSender` | ，在转发调用的前后加上重试逻辑。调用方看到的仍然是一个普通的 |
| `NotificationSender` | ，完全不知道重试的存在。这种“实现同一个接口、包装同类对象、增强其行为”的结 |

构叫 **装饰器模式（Decorator Pattern）**（第 56 章），它只能用组合实现，用继承无法做到“给任意一个 实现加重试”。

重试的风险：一是 **重复发送**，第一次调用可能其实成功了、只是响应超时，因此被重试的操作必须幂等，或 携带唯一请求号让服务商去重（第 47、57 章）；二是 **重试风暴**，下游过载时立即重试只会雪上加霜，应间 隔递增地重试（退避，backoff）并限制次数；三是 **只重试可恢复的错误**，超时值得重试，“手机号格式错 误”重试多少次也不会成功。生产环境通常使用 Spring Retry（第 57 章）或 Resilience4j 等成熟组件。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

**PHASE 2 · JAVA CORE · JAVA 核心**

## 第 9 章

# 集合框架：List、Set、Map 与 HashMap 原理

_Chapter 9 · Collections Framework_

**本章学习目标**

- 解释数组在业务开发中的局限，说出 List、Set、Map、Queue 各自的特点，并能为具体场景选出合 适的接口与实现类。
- 用 Big-O 描述常见集合操作的时间复杂度，判断一段代码在数据量从 100 增长到 100 万时是否会成 为瓶颈。
- 画出 ArrayList（动态数组）与 LinkedList（双向链表）的内存结构，解释 ArrayList 的 1.5 倍扩 容，并说明为什么实际开发几乎总是选择 ArrayList。
- 在遍历集合时安全地删除元素，并用 modCount 机制解释 ConcurrentModificationException 的 成因。
- 编写符合契约的 equals() 与 hashCode()，独立排查“HashSet 去重失效”“HashMap 明明放了 却取不到”这类问题。
- 完整讲述 HashMap 的底层原理：数组 + 链表 + 红黑树、hash 扰动、下标计算、put 流程、树化 条件、负载因子与扩容。
- 使用 Comparator 链式排序以及 Map 的 merge、computeIfAbsent 完成排序、计数、分组等后端 常见的数据处理。
- 识别 Arrays.asList、List.of 等固定大小或不可变集合的陷阱，在接口返回值中做出合理的集合选 择。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 5 章数组与 `Arrays` 工具类；第 6 章包装类与自动装箱、BigDecimal 的 `equals` 与

`compareTo` ；第 7 章 Object 类的 `equals` / `hashCode` 初识；第 8 章接口与面向接口编程、匿名内部 类、record。

- **本章解决的问题**：程序如何高效地存放、查找、去重、分组和排序“一组数据”；HashMap 为什么 快、什么时候会变慢、怎样用错会出 Bug。
- **后续应用**：第 10 章用泛型读懂 `List<? extends T>` 等签名；第 12 章用 Stream 声明式地处理集 合；第 16 章学习 ConcurrentHashMap 等线程安全集合；第 22 章 MySQL 索引会再次用到 Big-O 与树结构；第 24、38 章用 `Map` 批量组装数据解决 N+1 查询；第 44 章 Redis 的 Hash、Set、 ZSet 与本章的数据结构一一对应。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 9.1 为什么需要集合：数组的局限 MUST KNOW

### 后端程序时时刻刻都在处理“一组数据”：购物车里的若干商品、一次分页查询返回的 20 条订单、商品详情 页上的所有标签、缓存里的上万条记录。第 5 章学过的数组可以存放一组数据，但真正用来写业务，很快就 会碰壁。

## 9.1.1 用数组实现购物车有多麻烦

### 下面先用数组实现一个购物车，再用集合做同样的事，对比一下。

**ArrayVsListDemo.java** **Java**

| import |  java.util.ArrayList; |  |
| --- | --- | --- |
| import |  java.util.Arrays; |  |
| import |  java.util.List; |  |
| public | class ArrayVsListDemo { |  |
| public | static void main(String\[\] args) { |  |
|  | _// ===== 1. 用数组实现购物车 =====_ |  |
|  | String\[\] cart = new String\[2\];  | _// 长度在创建时就固定为 2_ |

 cart\[0\] = "键盘"; cart\[1\] = "鼠标";

 _// cart\[2\] = "耳机"; // 运行时抛 ArrayIndexOutOfBoundsException_

 _// 想再放一件：只能自己“搬家”——创建更大的数组，再把旧元素复制过去_ cart = Arrays.copyOf(cart, cart.length \* 2);

 cart\[2\] = "耳机"; int count = 3; _// 还得自己记住“真正放了几个”_ System.out.println("数组购物车：" + Arrays.toString(cart) + "，count=" + count);

 _// 删除“鼠标”：自己找下标、自己把后面的元素往前挪、自己维护 count_ int index = -1;

 for (int i = 0; i \< count; i++) { if (cart\[i\].equals("鼠标")) {

 index = i; break;

 } }

 System.arraycopy(cart, index + 1, cart, index, count - index - 1); cart\[--count\] = null;

 System.out.println("删除鼠标后：" + Arrays.toString(cart) + "，count=" + count);

 _// ===== 2. 用集合实现购物车 =====_ List\<String\> list = new ArrayList\<\>(); _// 不用关心容量_ list.add("键盘");

 list.add("鼠标"); list.add("耳机"); _// 放不下时内部自动扩容_ list.remove("鼠标"); _// 查找 + 移动元素由集合完成_ System.out.println("集合购物车：" + list + "，size=" + list.size()); System.out.println("包含耳机吗？" + list.contains("耳机")); }

}

### 运行结果：

数组购物车：\[键盘, 鼠标, 耳机, null\]，count=3 删除鼠标后：\[键盘, 耳机, null, null\]，count=2

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

集合购物车：\[键盘, 耳机\]，`size=2` 包含耳机吗？`true`

数组版本暴露了四个痛点：

1. **长度固定**：数组创建时就确定了长度，放满以后只能自己创建新数组再复制。
2. **要自己记录真实个数**：数组的 `length` 是“格子数”而不是“元素个数”，必须额外维护 `count` ，忘记更 新就会出错——输出里那几个 `null` 就是空格子。
3. **查找、删除都要手写**：删除一个元素要先找下标，再用 `System.arraycopy` 把后面的元素往前挪，最后把 末尾置为 `null` 。
4. **表达不了更多语义**：“不允许重复”“按商品 id 直接找到商品”“自动按价格排序”，数组都无法直接

表达。

集合版本只用了 `add` 、 `remove` 、 `contains` 三个方法。扩容、移动元素、维护个数这些琐碎又容易出错的工 作，集合在内部替你完成了。

**重要说明** **如何运行本章示例**

本章的示例大多是单文件程序（没有 `package` 声明），可以在 IDEA 中直接运行，也可以在命令行中编 译运行（PowerShell 与 Git Bash 命令相同）：

**Shell**

```
javac -encoding UTF-8 ArrayVsListDemo.javajava ArrayVsListDemo
```

本章所有运行结果都来自 JDK 21（Temurin 21.0.12）的真实运行。涉及耗时、哈希值的输出在你的电

脑上数字会不同，但规律一致。

### 9.1.2 集合是什么

**集合（Collection）** 是 JDK 提供的一组用来存放和管理对象的容器类，位于 `java.util` 包中（这里的“集

合”是泛称，包括后面的 Map，并不特指 9.3 节的 `Collection` 接口）。整套设计称为 **Java 集合框架** **（Java Collections Framework，JCF）**，由三部分组成：

- **接口（Interface）**：规定“能做什么”，例如 `List` 、 `Set` 、 `Map` ；
- **实现类（Implementation）**：决定“怎么做”，例如 `ArrayList` 、 `HashSet` 、 `HashMap` ；
- **算法与工具（Algorithm）**：例如排序、查找、包装成只读集合，集中在 `Collections` 工具类中。

`List<String> list = new ArrayList<>();` 中的尖括号叫 **泛型（Generics）**： `<String>` 告诉编译器“这个 List 只放 String”，取出时不需要强制类型转换，放错类型会直接编译失败；右边空的 `<>` 叫 **菱形语法** **（diamond）**，由编译器自动推断类型。泛型的完整原理在第 10 章讲解，本章会用即可。 需要注意：集合只能存放 **对象**，不能直接存放 `int` 、 `double` 这样的基本类型。写 `list.add(10)` 时，编译 器会把 `10` **自动装箱（autoboxing）** 成 `Integer` ——这正是第 6 章讲的包装类，它在本章还会制造一个经 典陷阱（9.4.1 节）。

**通俗理解** **鸡蛋托与收纳柜**

数组像超市的鸡蛋托：格子数量出厂时就固定了，放满了只能换一个更大的托，再把鸡蛋一个个挪过 去。集合像一组智能收纳柜：东西多了柜子会自己“长大”；有的柜子保证同一样东西只放一份

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

（Set），有的柜子按编号直接取物（Map），有的柜子按到达顺序取物（Queue）。

回到技术本身：数组是 JVM 直接支持的、长度固定的连续内存；集合是用 Java 代码写成的普通类，内 部往往也用数组或链表存放数据，只是把扩容、查找、去重等逻辑封装成了方法。

| **对比项** | **数组** | **集合** |
| --- | --- | --- |
| 长度 | 创建时固定 | 按需自动扩容 |
| 元素类型 | 基本类型、对象都可以 | 只能是对象（基本类型自动装箱） |
| 功能 | 下标读写和 `length` | 增删改查、去重、排序、按键查找等 |
| 语义 | 只有“一排格子” | List、Set、Map、Queue 等多种语义 |
| 开销 | 最小 | 有少量对象与装箱开销 |

**开发者思维** **有了集合，数组还有用吗？**

有。数组仍然适合这些场景：元素个数固定且已知（例如一周 7 天的统计值）；需要存放大量基本类 型、在意内存与速度（100 万个 `int` 放在 `int[]` 中约占 4 MB，放进 `List<Integer>` 则会变成 100 万 个 `Integer` 对象，占用要多好几倍）；方法的可变参数 `String... args` 本身就是数组。此外， ArrayList、HashMap 的底层恰恰都是数组——理解数组，是理解集合的前提。

日常业务代码中的原则是：**默认用集合，有明确理由时才用数组**。

### 9.2 时间复杂度 Big-O 入门 MUST KNOW

挑选集合时，你会反复听到“ArrayList 按下标访问是 O(1)”“HashMap 查找是 O(1)”“TreeMap 是

O(log n)”。要读懂这些话，先要理解时间复杂度。

### 9.2.1 用“操作次数的增长趋势”衡量算法

**时间复杂度（Time Complexity）** 描述的是：当输入规模 n 变大时，算法执行的基本操作次数 **以什么趋势** **增长**。它通常用 **大 O 表示法（Big-O Notation）** 书写，例如 O(n) 表示“操作次数大致与 n 成正比”。 Big-O 只关心增长趋势，所以有两条简化规则：

- **忽略常数系数**：执行 `3n` 次和 `n` 次都记作 O(n)，因为 n 翻倍时两者都翻倍；
- **只保留最高阶项**： `n² + 100n + 5` 记作 O(n²)，因为 n 很大时 n² 起决定作用。

讨论复杂度时，通常指 **最坏情况** 或 **平均情况**。例如在 ArrayList 中线性查找一个元素，运气好第一个就找 到，运气差要找遍全部，平均和最坏都是 O(n)。

**通俗理解** **在字典里找一个字**

- 从第一页开始一页页往后翻：字典越厚越慢，这是 **O(n)**；
- 先翻到中间，根据拼音决定往前还是往后，每次排除一半：1000 页的字典大约翻 10 次，100 万页 也只要 20 次左右，这是 **O(log n)**；
- 事先知道“这个字在第 358 页”，直接翻过去：字典再厚也一样快，这是 **O(1)**。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### HashMap 能做到 O(1) 的秘密，就是它能根据 key 算出 元素所在的位置，而不是一个个去找（9.9 节）。

## 9.2.2 五种常见的复杂度

| **复杂度** | **名称** | **典型代码 / 集合操作** | **n = 100** | **n = 100 万** |
| --- | --- | --- | --- | --- |
| O(1) | 常数 | 数组下标访问、 ArrayList.get(i) 、 HashMap.get | 1 | 1 |
| O(log n) | 对数 | 二分查找、 TreeMap.get | 约 7 | 约 20 |
| O(n) | 线性 | 单层循环、 ArrayList.contains | 100 | 100 万 |
| O(n log n) | 线性对数 | 高效排序 List.sort | 约 700 | 约 2000 万 |
| O(n²) | 平方 | 双重循环两两比较 | 1 万 | 1 万亿 |

### 后两列是“大约需要多少次基本操作”。重点看 O(n²) 那一行：数据量从 100 涨到 100 万，操作次数从 1 万 暴涨到 1 万亿。即使一次操作只要 1 纳秒，也要 1000 秒，也就是 16 分钟以上——而一个接口通常要求在 几百毫秒内返回。

## 9.2.3 为什么后端必须关心复杂度

### 开发环境里只有几十条测试数据，什么写法都很快；上线后数据量涨到几万、几十万，O(n²) 的代码就会让接

### 口超时。下面模拟一个真实场景：运营批量导入订单，需要找出其中重复的订单号。

**BigODemo.java** **Java**

import java.util.ArrayList; import java.util.HashSet;

import java.util.List; import java.util.Set;

public class BigODemo { public static void main(String\[\] args) {

 countDuplicatesNested(buildOrderNos(2\_000)); _// 预热，让 JIT 先编译热点代码_ countDuplicatesWithSet(buildOrderNos(2\_000));

 for (int n : new int\[\]{10\_000, 20\_000, 40\_000}) { List\<String\> orderNos = buildOrderNos(n);

 long t1 = System.nanoTime(); int d1 = countDuplicatesNested(orderNos);

 long t2 = System.nanoTime(); int d2 = countDuplicatesWithSet(orderNos);

 long t3 = System.nanoTime();

 System.out.printf("n=%,6d \| 双重循环 %5d ms（重复 %d 个）" + "\| HashSet %5.2f ms（重复 %d 个）%n",

 n, (t2 - t1) / 1\_000\_000, d1, (t3 - t2) / 1\_000\_000.0, d2); }

 }

 _/\*\* 生成 n 个订单号，最后 10 个故意和前面的重复（模拟批量导入时的脏数据） \*/_ static List\<String\> buildOrderNos(int n) {

 List\<String\> list = new ArrayList\<\>(n); for (int i = 0; i \< n - 10; i++) {

 list.add("MM" + (20260000000L + i));

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 } for (int i = 0; i \< 10; i++) {

 list.add("MM" + (20260000000L + i \* 7)); }

 return list; }

 _/\*\* 做法一：拿每个元素和它前面的所有元素比较——O(n²) \*/_ static int countDuplicatesNested(List\<String\> list) {

 int duplicates = 0; for (int i = 0; i \< list.size(); i++) {

 for (int j = 0; j \< i; j++) { if (list.get(i).equals(list.get(j))) {

 duplicates++; break;

 } }

 } return duplicates;

 }

 _/\*\* 做法二：用 HashSet 记录“见过的”订单号——O(n) \*/_ static int countDuplicatesWithSet(List\<String\> list) {

 Set\<String\> seen = new HashSet\<\>(); int duplicates = 0;

 for (String orderNo : list) { if (!seen.add(orderNo)) { _// add 返回 false 说明之前已经存在_

 duplicates++; }

 } return duplicates;

 } }

### 运行结果：

n=10,000 \| 双重循环 395 ms（重复 10 个）\| HashSet 2.45 ms（重复 10 个） n=20,000 \| 双重循环 1624 ms（重复 10 个）\| HashSet 3.56 ms（重复 10 个）

n=40,000 \| 双重循环 6409 ms（重复 10 个）\| HashSet 9.14 ms（重复 10 个）

观察规律：n 每翻一倍，双重循环的耗时大约变成原来的 4 倍，这是 O(n²) 的特征；HashSet 版本大约只变 成 2 倍，这是 O(n) 的特征。n = 4 万时两者已经相差约 700 倍。按这个趋势推算，100 万条数据时双重循 环要跑一个多小时，HashSet 版本不到一秒。两段代码的结果完全相同，差别只在于选对了数据结构。 countDuplicatesWithSet 利用了 Set.add 的返回值：元素已经存在时返回 false 。HashSet 判断“是否存 在”平均只需要 O(1)，所以整个循环是 O(n)。程序开头先用小数据各跑一遍做“预热”：JVM 会在运行过 程中把频繁执行的代码编译成机器码，这叫 **即时编译（Just-In-Time Compilation，JIT）**，第 15 章介 绍。预热之后再计时，数字更能反映稳定运行时的水平。

### 开发者思维 复杂度低就一定快吗？

### 不一定。Big-O 忽略了常数，而常数在 n 很小时可能起决定作用：只有 5 个元素时，遍历一个 List 可能 比计算哈希值还快。另外还要考虑 空间复杂度（Space Complexity）：HashSet 用额外的内存换来了 速度，内存紧张时也要权衡。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

复杂度最大的价值在于帮你预判“数据变多以后会怎样”。业务数据只会越来越多，所以写代码时应当 优先避免高复杂度的写法，而不是等线上超时了再救火。

**最佳实践** **写循环时问自己三个问题**

1. 这段代码要处理的数据，上线一年后最多会有多少条？
2. 循环里有没有隐藏的循环？例如在循环里调用 `list.contains()` 、 `list.indexOf()` ，或者在循环里 查数据库。
3. 能不能用 HashSet / HashMap 把“查找”从 O(n) 降到 O(1)？这是后端最常用、性价比最高的优 化手段之一。

### 9.3 集合框架全景 MUST KNOW

### 9.3.1 两大家族：Collection 与 Map

Java 集合分为两大家族：存放 **单个元素** 的 `Collection` ，以及存放 **键值对（key-value）** 的 `Map` 。注意， `Map` **不是** `Collection` 的子接口，它们是平行的两套体系。下面两张图中，箭头表示“继承或实现”。

Iterable 可以被 for-each 遍历

Collection 单个元素的集合

Queue Set 按规则进出的队列 不允许重复

List Deque PriorityQueue HashSet TreeSet 有序、可重复、按下标访问 双端队列 优先队列 无序 自动排序

ArrayList LinkedList LinkedHashSet ArrayDeque 动态数组，最常用 双向链表 保持插入顺序 循环数组

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

Map 键值对，key 不重复

HashMap SortedMap / NavigableMap Hashtable ConcurrentHashMap 无序，最常用 按 key 排序 遗留类，不推荐 线程安全，第 16 章

LinkedHashMap TreeMap 保持插入或访问顺序 红黑树

几个要点：

- `List` ：有序（按放入顺序排列）、可重复、可以按下标访问；
- `Set` ：不允许重复元素；
- `Queue` ：队列，元素按特定规则进出（先进先出或按优先级）； `Deque` 是两端都能进出的双端队列；
- `Map` ：键值对映射，key 不能重复，每个 key 对应一个 value；
- `LinkedList` 同时实现了 `List` 和 `Deque` ，所以图中有两条箭头指向它。

### 9.3.2 面向接口编程：左边写接口，右边写实现

**Java**

`List<String> names = new` ` ArrayList<>();        `` //  `_推荐：变量声明为接口类型_ `ArrayList<String> names2 = new` ` ArrayList<>();  `` //  `_不推荐：变量声明为实现类_

这就是第 8 章讲的“面向接口编程”。把变量、参数、返回值声明成 `List` ，使用方只依赖“List 能做什么”

这份契约；将来想换一种实现，只需要修改 `new` 的那一处。Spring 依赖注入大量依赖接口（第 28 章），也 是同一个思想。

**常见错误** **方法参数和返回值写成具体实现类**

错误写法： `public ArrayList<OrderResponse> listOrders(HashMap<String, String> params)` 。

后果：调用方被迫传入 `HashMap` ，不能传 `LinkedHashMap` 或 `Map.of(...)` ；你想改为返回一个不可修改 的列表，也必须修改方法签名，牵连所有调用方。

正确写法： `public List<OrderResponse> listOrders(Map<String, String> params)` ——参数用能满足

需要的最宽泛接口，返回值用能表达语义的接口。

### 9.3.3 Collection 接口的通用方法

所有 List、Set、Queue 都继承了 `Collection` 接口的这些方法：

| **方法** | **作用** | **返回值说明** |
| --- | --- | --- |
| `add(e)` | 添加元素 | 集合是否改变（Set 中已存在则返回 `false` ） |
| `remove(o)` | 删除一个与 `o` 相等的元素 | 是否删除成功 |

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

| **方法** | **作用** | **返回值说明** |
| --- | --- | --- |
| `contains(o)` | 是否包含与 `o` 相等的元素 | `boolean` |
| `size()` / `isEmpty()` | 元素个数 / 是否为空 | `int` / `boolean` |
| `addAll` / `removeAll` / `retainAll` | 批量添加 / 批量删除 / 只保留交集 | 集合是否改变 |
| `clear()` | 清空 | 无 |
| `iterator()` | 获取迭代器（9.5 节） | `Iterator<E>` |
| `toArray(new String[0])` | 转为数组 | `String[]` |
| `stream()` | 获取 Stream（第 12 章） | `Stream<E>` |

请特别留意“相等”这个词： `contains` 、 `remove` 判断相等用的是 `equals()` ，而不是 `==` 。这就是 9.8 节 equals/hashCode 契约如此重要的原因。

### 9.3.4 如何选择集合

面对一个具体需求，可以按下面的顺序提问：

要存放一组数据

需要按 key 查找 value 吗？

是 否

Map 必须去重吗？

按插入或 按 key 排序 默认 是 否

访问顺序 或区间查找

先进先出或 HashMap LinkedHashMap TreeMap Set

按优先级取出？

|  | 默认 | 保持插入顺序 |  | 自动排序 |  | 是 | 否 |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  | ArrayDeque 或 |  |
|  | HashSet | LinkedHashSet |  | TreeSet |  |  | ArrayList |
|  |  |  |  |  |  | PriorityQueue |  |
| **最佳实践** | **不确定时的默认选择** |  |  |  |  |  |  |
| 列表用  | `ArrayList` ，去重用 `HashSet` | ，键值对用 `HashMap` |  | ，队列和栈用  |  | `ArrayDeque` 。只有当你明确需 |  |

要“保持插入顺序”或“自动排序”时，再换成 Linked 系列或 Tree 系列——它们分别要付出额外的内 存和 O(log n) 的代价。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 9.4 List：ArrayList 与 LinkedList MUST KNOW

## 9.4.1 List 的特点与常用方法

| List 是最常用的集合：元素  | **有序**（取出顺序与放入顺序一致）、**允许重复**、可以通过  | **下标（index）** |  访 |
| --- | --- | --- | --- |
| 问。下面演示常用操作： |  |  |  |
| **ListBasicsDemo.java** |  |  | **Java** |

| import |  java.util.ArrayList; |  |
| --- | --- | --- |
| import |  java.util.List; |  |
| public | class ListBasicsDemo { |  |
| public | static void main | (String\[\] args) { |
|  | List\<String\> names = new | ArrayList\<\>(); |

 names.add("手机"); _// 尾部追加_ names.add("耳机");

 names.add("手机"); _// List 允许重复元素_ names.add(1, "键盘"); _// 在下标 1 处插入，原来的元素整体后移_ System.out.println("names = " + names + "，size = " + names.size()); System.out.println("get(2) = " + names.get(2));

 String old = names.set(0, "平板"); _// 替换下标 0 的元素，返回被替换的旧值_ System.out.println("set(0) 替换掉了 " + old + "，现在 = " + names); System.out.println("indexOf(手机) = " + names.indexOf("手机") + "，contains(耳机) = " + names.contains("耳机"));

 names.remove("手机"); _// 按“对象”删除：只删第一个相等的元素_ System.out.println("remove(\\"手机\\") 后 = " + names);

 _// 陷阱：List\<Integer\> 上的 remove(int index) 与 remove(Object o)_ List\<Integer\> ids = new ArrayList\<\>(List.of(10, 20, 30)); _// List.of 见 9.12 节_ ids.remove(1); _// 实参是 int，匹配 remove(int index)：删下标 1_ System.out.println("ids.remove(1) 后 = " + ids);

 ids.remove(Integer.valueOf(10)); _// 实参是 Integer，匹配 remove(Object)：删值 10_ System.out.println("ids.remove(Integer.valueOf(10)) 后 = " + ids); }

}

### 运行结果：

names = \[手机, 键盘, 耳机, 手机\]，size = 4 get(2) = 耳机

set(0) 替换掉了 手机，现在 = \[平板, 键盘, 耳机, 手机\] indexOf(手机) = 3，contains(耳机) = true

remove("手机") 后 = \[平板, 键盘, 耳机\] ids.remove(1) 后 = \[10, 30\]

ids.remove(Integer.valueOf(10)) 后 = \[30\]

### new ArrayList\<\>(List.of(10, 20, 30)) 是创建“带初始元素的可变列表”的常用写法： List.of 生成一个

### 不可变列表，再把它的元素复制进新的 ArrayList（原因见 9.12 节）。常用方法与 ArrayList 中的复杂度如 下：

| **方法** | **作用** | **ArrayList 复杂度** |
| --- | --- | --- |
| add(e) | 尾部追加 | 均摊 O(1) |

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

| **方法** | **作用** | **ArrayList 复杂度** |
| --- | --- | --- |
| add(i, e) | 在下标 i 处插入 | O(n)，要移动后面的元素 |
| get(i) / set(i, e) | 按下标读取 / 替换 | O(1) |
| remove(i) / remove(o) | 按下标删除 / 按对象删除 | O(n) |
| indexOf(o) / contains(o) | 查找 | O(n) |
| subList(from, to) | 子列表视图，区间 \[from, to) | O(1) |
| sort(c) | 排序 | O(n log n) |

### 常见错误 List\<Integer\> 的 remove 陷阱

### List 有两个 remove 方法： remove(int index) 按下标删除， remove(Object o) 按元素删除。元素类 型是 Integer 时， ids.remove(1) 的实参 1 是 int ，编译器优先选择不需要装箱的 remove(int index) ，于是删掉的是 下标 1 的元素 20，而不是值为 1 的元素。

### 正确写法： ids.remove(Integer.valueOf(1)) ，明确传入对象。练习 9-17 会让你排查一个由此引发的

### 线上异常。

### subList 返回的是原列表的 视图（view），而不是副本：修改子列表会影响原列表；对原列表做了增删之后

### 再访问子列表，会抛出 ConcurrentModificationException 。需要一个独立的子列表时，复制一份： new ArrayList\<\>(list.subList(0, 10)) 。

## 9.4.2 ArrayList 底层：动态数组与 1.5 倍扩容

### ArrayList 内部就是一个 Object\[\] 数组（字段名 elementData ），再加一个记录元素个数的 size 。数组的 长度叫 容量（capacity），通常大于 size ，多出来的空位留给后续添加的元素：

 ArrayList elementData (Object\[\], capacity = 10) +----------------+ +---+---+---+---+---+---+---+---+---+---+

\| size = 4 \| \| A \| B \| C \| D \| - \| - \| - \| - \| - \| - \| \| elementData ---+-------\> +---+---+---+---+---+---+---+---+---+---+

+----------------+ 0 1 2 3 4 5 6 7 8 9 \|\<-- used --\>\| \|\<------ free -------\>\|

### 元素引用在内存中连续存放， get(i) 可以根据下标直接算出位置，所以是 O(1)，这叫 随机访问（Random Access）。

### 当 size == capacity 时再 add ，ArrayList 会创建一个更大的新数组，把旧元素全部复制过去，这就是 扩

### 容。JDK 21 的核心逻辑如下（合并了几个方法，并加了中文注释）：

**JDK 21 java.util.ArrayList（简化）** **Java**

private static final int DEFAULT\_CAPACITY = 10; private static final Object\[\] DEFAULTCAPACITY\_EMPTY\_ELEMENTDATA = {}; _// 共享空数组_

transient Object\[\] elementData; _// 存放元素的数组_ private int size; _// 实际元素个数_

public boolean add(E e) { modCount++; _// 结构修改计数，9.5 节会用到_

 if (size == elementData.length) { elementData = grow(size + 1); _// 放满了，扩容_

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 } elementData\[size++\] = e;

 return true; }

private Object\[\] grow(int minCapacity) { int oldCapacity = elementData.length;

 if (oldCapacity \> 0 \|\| elementData != DEFAULTCAPACITY\_EMPTY\_ELEMENTDATA) { _// 新容量 = 旧容量 + max(至少需要增加的量, 旧容量的一半)_

 int newCapacity = ArraysSupport.newLength(oldCapacity, minCapacity - oldCapacity, oldCapacity \>\> 1);

 return elementData = Arrays.copyOf(elementData, newCapacity); } else {

 _// 无参构造器创建、第一次添加：直接分配 10 个位置_ return elementData = new Object\[Math.max(DEFAULT\_CAPACITY, minCapacity)\]; }

}

### 三个要点：

1. **延迟分配**： new ArrayList\<\>() 时， elementData 指向一个共享的空数组；第一次 add 才真正分配 10 个

### 位置，创建了却没用的列表不浪费内存。

2. **1.5 倍增长**： oldCapacity \>\> 1 就是“除以 2”，所以通常新容量 = 旧容量 × 1.5。如果 addAll 一次加 入的元素太多，1.5 倍也不够，就直接扩到所需的大小。
3. **扩容要复制**： Arrays.copyOf 会把旧数组的所有元素复制到新数组，发生扩容的那一次 add 是 O(n) 的。

### 想亲眼看到容量的变化？下面的程序用反射读取 JDK 内部的 elementData 字段（反射见第 14 章）。从 JDK

### 16 起，JDK 内部实现默认不允许反射访问，需要用 --add-opens 显式打开——这只适合学习实验，业务代 码不要这样做。

**ArrayListGrowDemo.java** **Java**

import java.lang.reflect.Field; import java.util.ArrayList;

_/\*\*_  _\* 观察 ArrayList 的扩容过程。_

 _\* 需要用 --add-opens 打开 java.util 包，才能用反射读取 JDK 内部字段：_  _\* java --add-opens java.base/java.util=ALL-UNNAMED ArrayListGrowDemo_  _\*/_

public class ArrayListGrowDemo { public static void main(String\[\] args) throws Exception {

 Field elementData = ArrayList.class.getDeclaredField("elementData"); elementData.setAccessible(true);

 ArrayList\<Integer\> list = new ArrayList\<\>(); int lastCapacity = capacityOf(list, elementData);

 System.out.println("new ArrayList\<\>() 之后：size=0，capacity=" + lastCapacity);

 for (int i = 1; i \<= 50; i++) { list.add(i);

 int capacity = capacityOf(list, elementData); if (capacity != lastCapacity) {

 System.out.printf("添加第 %2d 个元素时扩容：%2d -\> %2d%n", i, lastCapacity, capacity);

 lastCapacity = capacity; }

 }

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架 }

```
    static int capacityOf(ArrayList<?> list, Field elementData) throws Exception {        return ((Object[]) elementData.get(list)).length;
    }}
```

**Shell**

```
javac -encoding UTF-8 ArrayListGrowDemo.java
java --add-opens java.base/java.util=ALL-UNNAMED ArrayListGrowDemo
```

运行结果：

` new ArrayList<>()  `之后：`size=0`，`capacity=0` 添加第`   1  `个元素时扩容：`  0 -> 10 `

添加第`  11  `个元素时扩容：`10 -> 15` 添加第`  16  `个元素时扩容：`15 -> 22`

添加第`  23  `个元素时扩容：`22 -> 33` 添加第`  34  `个元素时扩容：`33 -> 49`

添加第`  50  `个元素时扩容：`49 -> 73`

容量序列 0 → 10 → 15 → 22 → 33 → 49 → 73，正是“乘以 1.5 后向下取整”（15 × 1.5 = 22.5，取 22）。

**深入原理** **扩容是 O(n)，为什么说 add 是“均摊 O(1)”？** **ADVANCED** 设最终放入 n 个元素。每次扩容复制的元素个数等于当时的旧容量，而这些旧容量依次约为 n/1.5、 n/1.5²、n/1.5³……总复制次数约为 n × (2/3 + 4/9 + 8/27 + …) = 2n。也就是说，平均每次 `add` 只额 外复制了约 2 个元素，是常数级的。这种“偶尔很贵、平均下来很便宜”的分析方法叫 **均摊分析** **（Amortized Analysis）**。

如果每次只固定增加 10 个位置，总复制次数就变成 10 + 20 + 30 + … ≈ n²/20，是 O(n²)。按比例扩 容，正是为了让均摊成本保持在 O(1)。

在中间插入或删除时，ArrayList 需要移动后面的所有元素（底层用 `System.arraycopy` 批量复制）。以 `add(1, X)` 为例：

```
| A | B | C | D | - | - |     before: size = 4
| A | B | B | C | D | - |     System.arraycopy: B, C, D shift right by one
| A | X | B | C | D | - |     elementData[1] = X, size = 5
```

所以 `add(i, e)` 和 `remove(i)` 是 O(n)，位置越靠前，要移动的元素越多。删除时方向相反：后面的元素整 体前移一位，ArrayList 还会把末尾空出来的位置置为 `null` ，否则数组会一直引用这个已经删除的对象，妨 碍垃圾回收（第 15 章）。

**最佳实践** **已知大小时预设容量** 把数据库查出的 500 条记录转换成 DTO 时，结果数量是已知的： `List<ProductResponse> result = new` `ArrayList<>(entities.size());` 。这样只分配一次数组，避免 10 → 15 → 22 → … → 549 这一路的 10 次扩容和复制。数据量只有几十条时差别可以忽略，不必刻意为之。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

## 9.4.3 LinkedList 底层：双向链表

### LinkedList 是 双向链表（Doubly Linked List）：每个元素被包装在一个 Node 节点对象中，节点同时记录 前一个节点和后一个节点的引用；LinkedList 自身只记住头节点 first 、尾节点 last 和元素个数 size 。

**JDK 21 java.util.LinkedList（节选）** **Java**

transient int size = 0; transient Node\<E\> first; _// 头节点_

transient Node\<E\> last; _// 尾节点_

private static class Node\<E\> { E item; _// 元素本身_

 Node\<E\> next; _// 后一个节点_ Node\<E\> prev; _// 前一个节点_

}

 first last \| \|

 v v +----------+ +----------+ +----------+

null \<--+ prev \|\<------+ prev \|\<------+ prev \|

| \| item = A \| | \| item = B \| \| item = C \| |  |
| --- | --- | --- |
| \| next | +------\>\| next +------\>\| next +--\> null |  |
| +----------+ | +----------+ +----------+ |  |
| 链表的节点在内存中  | **不连续**，无法根据下标直接算出位置。 get(i) |  只能从头（或尾）一个节点一个节点地走 |
| 仍然是 O(n)。 |  |  |
| LinkedList 还实现了  | Deque 接口，可以当作队列或栈使用。 |  |

## 9.4.4 ArrayList vs LinkedList：为什么几乎总是选 ArrayList

### 很多资料把两者概括成“ArrayList 查询快、LinkedList 增删快”。这句话只对了一半。先看实测：

**ListPerfDemo.java** **Java**

| import |  java.util.ArrayList; |
| --- | --- |
| import |  java.util.LinkedList; |
| import |  java.util.List; |
| public class | ListPerfDemo { |
| static | final int N = 50\_000; |
| public | static void main(String\[\] args) { |

 for (int round = 1; round \<= 2; round++) { _// 第 1 轮包含 JIT 预热，看第 2 轮_ System.out.println("---- 第 " + round + " 轮，N = " + N + " ----");

 run("ArrayList ", new ArrayList\<\>()); run("LinkedList", new LinkedList\<\>());

 } }

 static void run(String label, List\<Integer\> list) { long t0 = System.nanoTime();

 for (int i = 0; i \< N; i++) { list.add(0, i); _// 场景 1：每次都插到头部_

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 } long t1 = System.nanoTime();

 long sum = 0; for (int i = 0; i \< list.size(); i++) {

 sum += list.get(i); _// 场景 2：按下标随机访问_ }

 long t2 = System.nanoTime();

 for (int i = 0; i \< 10\_000; i++) { list.add(list.size() / 2, i); _// 场景 3：插到中间_

 } long t3 = System.nanoTime();

 System.out.printf("%s 头部插入 %4d ms \| get(i) 遍历 %5d ms \| 中间插入 %4d ms%n", label, ms(t0, t1), ms(t1, t2), ms(t2, t3));

 if (sum \< 0) { System.out.println(sum); _// 使用 sum，防止循环被优化掉_ }

 }

 static long ms(long from, long to) { return (to - from) / 1\_000\_000;

 } }

### 运行结果：

---- 第 1 轮，N = 50000 ---- ArrayList 头部插入 112 ms \| get(i) 遍历 3 ms \| 中间插入 23 ms LinkedList 头部插入 3 ms \| get(i) 遍历 1593 ms \| 中间插入 733 ms ---- 第 2 轮，N = 50000 ---- ArrayList 头部插入 108 ms \| get(i) 遍历 0 ms \| 中间插入 23 ms LinkedList 头部插入 1 ms \| get(i) 遍历 1606 ms \| 中间插入 727 ms

### 解读：

- **头部插入**：LinkedList 完胜（1 ms 对 108 ms），因为 ArrayList 每次都要把所有元素后移一位。
- **按下标遍历**：LinkedList 惨败（1606 ms 对 0 ms）。在循环里调用 get(i) ，每次都要从头走到第 i 个 节点，整个循环是 O(n²)。
- **中间插入**：LinkedList 也输了（727 ms 对 23 ms）。链表插入本身只要改几个引用，但它得先 **走到** 中 间位置，这一步就是 O(n)；而 ArrayList 移动元素用的是高度优化的内存批量复制，常数非常小。

| **对比项** | **ArrayList** | **LinkedList** |
| --- | --- | --- |
| 底层结构 | 动态数组，内存连续 | 双向链表，节点分散在堆中 |
| get(i) | O(1) | O(n) |
| 尾部添加 | 均摊 O(1) | O(1) |
| 头部插入 / 删除 | O(n) | O(1) |
| 中间插入 / 删除 | O(n)，但常数很小 | 定位 O(n)，修改 O(1) |
| 每个元素的额外内存 | 约 4 字节（一个引用槽位） | 约 24 字节（一个 Node 对象） |
| CPU 缓存友好度 | 高 | 低 |

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

除了复杂度，还有两个常被忽视的因素：

1. **内存开销**：在 64 位 JVM 默认开启压缩指针的情况下，LinkedList 每存一个元素都要额外创建一个约 24 字节的 Node 对象（对象头 + 3 个引用），而 ArrayList 每个元素只占数组中一个 4 字节的引用位置。
2. **CPU 缓存**：CPU 从内存读取数据时，会把相邻的一整块数据装进高速缓存（CPU Cache）。ArrayList 的 元素引用连续存放，遍历时缓存命中率高；链表节点散落在堆中各处，每走一步都可能要到主存去取数 据，慢上一个数量级。

结论：**需要 List 时几乎总是用 ArrayList**；需要队列、栈，或在两端频繁增删时，优先用 9.10 节的 `ArrayDeque` 。LinkedList 真正占优的场景非常少。

**常见错误** **用下标循环遍历 LinkedList** 错误写法： `for (int i = 0; i < list.size(); i++) { list.get(i); }` ，当 `list` 是 LinkedList 时整 体是 O(n²)。

后果：10 万条数据就可能耗时数秒，而且这种代码在测试环境中（数据很少）完全看不出问题。方法参 数声明为 `List` 时，你甚至不知道传进来的是哪种实现。

正确写法：遍历任何 List 都优先使用增强 for 循环或迭代器（9.5 节），它们对 LinkedList 是逐个节点 向后走，整体 O(n)。

**开发者思维** **既然很少用，为什么还要学 LinkedList？** 一是它是面试高频题，你需要讲清两者的区别和背后的原因；二是“链表”这种结构本身非常重要： HashMap 的桶里挂的就是链表（9.9 节），Redis 的 List 类型也用到了链表的思想（第 44 章）。理解 数据结构之间的取舍，比记住“该用哪个”更有价值。

**真实后端例子**：MiniMall 的商品列表接口中，Mapper 查询返回 `List<Product>` （MyBatis 默认用 ArrayList 装查询结果），Service 再把它逐个转换成 `List<ProductResponse>` 返回给 Controller。整条链路 上的 List 都是 ArrayList——按顺序追加、按顺序遍历，正是 ArrayList 最擅长的事。

### 9.5 遍历与修改：Iterator 与 ConcurrentModificationException

**MUST KNOW**

### 9.5.1 四种遍历方式

**Java**

`List<String> cart = new` `ArrayList<>(List.of(`"手机", "耳机", "键盘"`));` ` // 1.  `_普通_`  for  `_循环：需要下标时使用（只适合_`  ArrayList  `_这类支持随机访问的_`  List `_）_

```
for (int i = 0; i < cart.size(); i++) {
    System.out.println(i + ": " + cart.get(i));
```

} ` // 2.  `_增强_`  for  `_循环（_`for-each`_）：最常用，可读性最好_

```
for (String item : cart) {
    System.out.println(item);
}
```

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

_// 3. 显式使用迭代器 Iterator：需要在遍历中删除元素时使用_ Iterator\<String\> it = cart.iterator();

while (it.hasNext()) { String item = it.next();

 System.out.println(item); }

_// 4. forEach 方法 + Lambda（Java 8+，第 12 章详解）_ cart.forEach(item -\> System.out.println(item));

**迭代器（Iterator）** 是专门负责“逐个取出元素”的对象，有三个核心方法： hasNext() 判断是否还有下一 个元素； next() 取出下一个元素并把游标后移； remove() 删除上一次 next() 返回的元素。迭代器把“怎 样遍历”与“集合内部怎样存储”分离开：不管底层是数组还是链表，使用方都用同一种方式遍历。 增强 for 循环其实是 **语法糖（Syntactic Sugar）**：编译器会把 for (String item : cart) { ... } 翻译成 第 3 种迭代器写法。任何实现了 Iterable 接口的对象都可以用于增强 for 循环（数组是编译器单独处理的 特例）——这就是集合体系图最顶端那个 Iterable 的作用。记住“增强 for 背后是迭代器”，下面的异常就 好理解了。

## 9.5.2 在遍历中删除元素

### 需求：清理购物车，删除所有已下架的商品。很多初学者会写出这样的代码：

**CmeDemo.java** **Java**

| import |  java.util.ArrayList; |  |  |  |
| --- | --- | --- | --- | --- |
| import |  java.util.List; |  |  |  |
| public | class CmeDemo { |  |  |  |
| public | static void | main |  | (String\[\] args) { |
|  | List\<String\> cart =  |  | new | ArrayList\<\>(List.of("手机", "下架-旧款耳机", "键盘", "鼠标")); |

 for (String item : cart) { if (item.startsWith("下架")) {

 cart.remove(item); _// 在增强 for 循环中直接调用集合的 remove_ }

 } System.out.println("清理后的购物车：" + cart);

 } }

### 运行结果：

Exception in thread "main" java.util.ConcurrentModificationException at java.base/java.util.ArrayList$Itr.checkForComodification(ArrayList.java:1095)

at java.base/java.util.ArrayList$Itr.next(ArrayList.java:1049) at CmeDemo.main(CmeDemo.java:7)

### 程序抛出了 ConcurrentModificationException（并发修改异常，常简称 CME）。名字里有“并发”，可 这里明明只有一个线程。它真正的含义是：在用迭代器遍历期间，集合被迭代器以外的方式修改了结构。 那正确写法是什么？下面对比一种“不报错但结果错误”的写法和三种正确写法：

**SafeRemoveDemo.java** **Java**

import java.util.ArrayList; import java.util.Iterator;

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

import java.util.List;

public class SafeRemoveDemo { static List\<String\> newCart() {

 return new ArrayList\<\>(List.of("下架-A", "下架-B", "手机", "下架-C", "键盘")); }

 public static void main(String\[\] args) { _// 错误示范：正序下标循环 + remove(i)，删除后后面的元素前移，会“跳过”一个元素_ List\<String\> wrong = newCart();

 for (int i = 0; i \< wrong.size(); i++) { if (wrong.get(i).startsWith("下架")) {

 wrong.remove(i); }

 } System.out.println("正序下标删除（错误）：" + wrong);

 _// 正确做法 1：显式使用 Iterator，并调用迭代器自己的 remove()_ List\<String\> a = newCart();

 Iterator\<String\> it = a.iterator(); while (it.hasNext()) {

 String item = it.next(); if (item.startsWith("下架")) {

 it.remove(); _// 删除“上一次 next() 返回的元素”_ }

 } System.out.println("Iterator.remove() ：" + a);

 _// 正确做法 2：removeIf（Java 8+），一行表达“删除满足条件的元素”_ List\<String\> b = newCart();

 boolean changed = b.removeIf(item -\> item.startsWith("下架")); System.out.println("removeIf ：" + b + "，有元素被删除吗？" + changed);

 _// 正确做法 3：倒序下标循环，删除只影响“已经检查过”的位置_ List\<String\> c = newCart();

 for (int i = c.size() - 1; i \>= 0; i--) { if (c.get(i).startsWith("下架")) {

 c.remove(i); }

 } System.out.println("倒序下标删除 ：" + c); }

}

### 运行结果：

正序下标删除（错误）：\[下架-B, 手机, 键盘\] Iterator.remove() ：\[手机, 键盘\]

removeIf ：\[手机, 键盘\]，有元素被删除吗？true 倒序下标删除 ：\[手机, 键盘\]

### 正序下标删除为什么漏掉了“下架-B”？删除下标 0 的“下架-A”之后，后面的元素整体前移一位，“下架-

### B”来到了下标 0；而循环变量 i 已经递增到 1，于是“下架-B”被跳过了。这种 Bug 不抛异常，比 CME 更隐蔽。

### 三种正确写法怎么选：

### removeIf ：首选。一行代码表达意图，而且 ArrayList 的 removeIf 会先标记所有要删的元素，再一次性 把剩余元素往前压缩，整体 O(n)。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

- **Iterator.remove()** ：删除的同时还要做其他事情（例如记录日志、累加被删商品的金额）时使用。注意 对 ArrayList 而言，每删一个元素都要移动后面的元素，大量删除时最坏 O(n²)。
- **倒序下标循环**：可以用，但可读性不如前两种。

### 重要说明 先认识 Lambda 与方法引用（第 12 章详解）

### removeIf 需要你传入一个“判断条件”。第 8 章学过用匿名内部类实现接口， item -\>

### item.startsWith("下架") 就是它的简写，叫 Lambda 表达式：箭头左边是参数，右边是要执行的代 码；像这里右边只有一个表达式时，表达式的值就是返回值。

**Java**

_// 匿名内部类写法_

| cart.removeIf(new |  | Predicate\<String\>() { |
| --- | --- | --- |
| @Override |  |  |
| public boolean |  | test(String item) { |

 return item.startsWith("下架"); }

}); _// Lambda 写法：效果完全相同_

cart.removeIf(item -\> item.startsWith("下架"));

### 本章还会出现 方法引用（Method Reference）： Integer::sum 等价于 (a, b) -\> Integer.sum(a,

1. ， Product::getPrice 等价于 p -\> p.getPrice() 。现在能看懂、会照着写就够了，第 12 章系统讲

### 解。

## 9.5.3 ConcurrentModificationException 原理：modCount

### ArrayList 从父类 AbstractList 继承了一个字段 modCount （modification count，结构修改次数）。每次 add 、 remove 、 clear 这类改变元素个数的 结构修改（Structural Modification），都会让 modCount 加 1； set(i, e) 只替换元素、不改变结构，不会增加 modCount 。

### 迭代器创建时，会把当时的 modCount 记在自己的 expectedModCount 字段中，之后每次 next() 都先检查两 者是否相等：

**JDK 21 java.util.ArrayList.Itr（简化）** **Java**

private class Itr implements Iterator\<E\> { int cursor; _// 下一个要返回的元素下标_

 int lastRet = -1; _// 上一次返回的元素下标_ int expectedModCount = modCount; _// 创建迭代器时记下的修改次数_

 public boolean hasNext() { return cursor != size;

 }

 public E next() { checkForComodification(); _// 先检查，再取元素_

 int i = cursor; cursor = i + 1;

 return (E) elementData\[lastRet = i\]; }

 public void remove() { _// ……省略参数检查_

 ArrayList.this.remove(lastRet); _// 调用集合的 remove，modCount 加 1_

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

```
        cursor = lastRet;        lastRet = -1;
```

`         expectedModCount = modCount;      `` //  `_关键：同步期望值，所以不会报错_ }

| `final` |  | `void` `checkForComodification() {` |
| --- | --- | --- |
| `if` | `  (modCount != expectedModCount) { ` |  |
|  |  | `throw` `new` `ConcurrentModificationException();` |

```
        }    }
}
```

### 把 CmeDemo 的执行过程画成时序图（列表通过构造器创建，此时 `modCount` 为 0）：

for-each 循环 迭代器 Itr ArrayList

iterator()

| next() 返回 手机，next() 返回 下架-旧款耳机 | 创建迭代器，expectedModCount = modCount = 0 |
| --- | --- |
| remove(下架-旧款耳机) | 创建迭代器，expectedModCount = modCount = 0 |
| hasNext()：cursor 为 2，size 为 3，返回 true | modCount 变为 1，size 变为 3checkForComodification()：1 不等于 0 |
| next() | modCount 变为 1，size 变为 3checkForComodification()：1 不等于 0 |
| 抛出 ConcurrentModificationException | modCount 变为 1，size 变为 3checkForComodification()：1 不等于 0 |

### 这种“一旦发现集合被意外修改，就立刻抛出异常”的策略叫 快速失败（fail-fast）：与其带着错误的状态 继续运行、在将来某个莫名其妙的地方出错，不如在问题发生的第一时间暴露出来。 `Iterator.remove()` 之所 以安全，是因为它在删除之后同步了 `expectedModCount` 。

### 一个有趣的细节： `hasNext()` 只比较 `cursor != size` 。如果删除的恰好是 倒数第二个 元素，删除后 `size` 正好等于 `cursor` ，循环直接结束——既不抛异常，也不会访问最后一个元素。练习 9-6 会让你分析这个现 象。它说明 CME 并不是每次都能触发，不能依赖它来发现所有 Bug。

### 警告 fail-fast 不是线程安全机制

### 多个线程同时读写同一个 ArrayList 或 HashMap 时，可能抛出 ConcurrentModificationException， 也可能 什么都不抛，但数据已经错乱。JDK 文档明确说明，fail-fast 只是“尽力而为（best-effort）”

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

的检测手段，只能用来发现 Bug，不能用来保证正确性。多线程场景要使用第 16 章介绍的线程安全集 合，例如 `ConcurrentHashMap` 、 `CopyOnWriteArrayList` ，它们的迭代器不会抛出 CME。

**调试训练** **清理购物车时抛出 ConcurrentModificationException**

**现象（Symptom）**：结算前要清理购物车中的下架商品，这段逻辑一执行就崩溃。上面的 CmeDemo

就是从项目中提取出的最小复现。

**错误信息（Error Message）**：

```
Exception in thread "main" java.util.ConcurrentModificationException
at java.base/java.util.ArrayList$Itr.checkForComodification(ArrayList.java:1095)at java.base/java.util.ArrayList$Itr.next(ArrayList.java:1049)
at CmeDemo.main(CmeDemo.java:7)
```

**可能原因（Possible Causes）**：1. 在增强 for 循环中调用了集合自身的 `add` 或 `remove` ；2. 遍历时调

用的某个方法间接修改了同一个集合；3. 多个线程同时读写同一个集合。

**排查过程（Investigation）**：1. 看异常栈：最上面两行都在 `ArrayList$Itr` 中，说明问题是在“迭 代”时被发现的；2. 往下找到第一行自己的代码 `CmeDemo.java:7` ，这一行是 `for (String item :` `cart)` ，增强 for 循环背后正是迭代器的 `next()` ；3. 检查循环体，发现 `cart.remove(item)` 直接修改 了正在被遍历的集合；4. 若循环体里调用了其他方法，就在这些方法中搜索对同一集合的 `add` / `remove` 调用。

**根本原因（Root Cause）**： `cart.remove()` 让 `modCount` 加 1，而迭代器的 `expectedModCount` 没有同 步，下一次 `next()` 检查时两者不相等，于是抛出异常。

**修复（Fix）**：

**Java**

`cart.removeIf(item -> item.startsWith(`"下架"`));`

修复后运行结果为 清理后的购物车：\[手机, 键盘, 鼠标\] 。

**预防（Prevention）**：遍历时需要删除，一律使用 `removeIf` 或 `Iterator.remove()` ；遍历时需要添

加，先把新元素收集到另一个集合，循环结束后再 `addAll` 。代码评审时看到“循环体里修改正在遍历的 集合”，要立刻警惕。

### 9.6 Set：HashSet、LinkedHashSet 与 TreeSet MUST KNOW

### 9.6.1 Set 的特点

`Set` 是 **不包含重复元素** 的集合，相当于数学上的集合。它没有下标，不能 `get(i)` ；它最擅长回答“某个元

素在不在里面”。Java 提供了三种常用实现，它们的区别主要在于 **迭代顺序** 和 **判重方式**。

### 9.6.2 三种 Set 实现

`SetDemo.java` **Java**

```
import java.math.BigDecimal;import java.util.HashSet;
```

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

import java.util.LinkedHashSet; import java.util.List;

import java.util.Set; import java.util.TreeSet;

public class SetDemo { public static void main(String\[\] args) {

 _// 用户给商品打的标签，有重复_ List\<String\> input =

 List.of("redis", "java", "spring", "mysql", "java", "docker");

 Set\<String\> hashSet = new HashSet\<\>(input); _// 去重，不保证顺序_ Set\<String\> linkedSet = new LinkedHashSet\<\>(input); _// 去重，保持插入顺序_ Set\<String\> treeSet = new TreeSet\<\>(input); _// 去重，并按自然顺序排序_ System.out.println("原始输入 ：" + input);

 System.out.println("HashSet ：" + hashSet); System.out.println("LinkedHashSet ：" + linkedSet); System.out.println("TreeSet ：" + treeSet);

 _// add 的返回值告诉你“这次是否真的加进去了”_ System.out.println("再 add(\\"java\\") 返回：" + hashSet.add("java"));

 _// 集合运算：用户拥有的权限 vs 接口要求的权限（第 42 章 RBAC 会用到）_

| Set\<String\> userPerms = new HashSet\<\>(Set.of( | "product:read" |  | ,  |  | "order:create")); |
| --- | --- | --- | ---: | ---: | --- |
| Set\<String\> required = Set.of("product:read",  | "product:update" |  |  | ); |  |
|  System.out.println("权限是否足够：" |  + userPerms.containsAll(required)); |  |  |  |  |
| Set\<String\> missing = new HashSet\<\>(required); |  |  |  |  |  |
|  missing.removeAll(userPerms);  | _//_  | _差集：_ |  |  | _required - userPerms_ |
|  System.out.println("缺少的权限 ：" + missing); |  |  |  |  |  |
| _// TreeSet 的导航方法：找到“离某个值最近”的元素_ |  |  |  |  |  |
| TreeSet\<Integer\> priceLevels = new TreeSet\<\>(List.of( | 99 | ,  | 199,  | 299,  | 499)); |

 System.out.println("floor(250)=" + priceLevels.floor(250) + "，ceiling(250)=" + priceLevels.ceiling(250) + "，headSet(299)=" + priceLevels.headSet(299) + "，first=" + priceLevels.first() + "，last=" + priceLevels.last());

 _// HashSet 用 equals 判重，TreeSet 用 compareTo 判重_ BigDecimal a = new BigDecimal("2.0");

 BigDecimal b = new BigDecimal("2.00"); System.out.println("a.equals(b)=" + a.equals(b)

 + "，a.compareTo(b)=" + a.compareTo(b)); System.out.println("HashSet 大小：" + new HashSet\<\>(List.of(a, b)).size() + "，TreeSet 大小：" + new TreeSet\<\>(List.of(a, b)).size()); }

}

### 运行结果：

原始输入 ：\[redis, java, spring, mysql, java, docker\] HashSet ：\[spring, java, mysql, redis, docker\]

LinkedHashSet ：\[redis, java, spring, mysql, docker\] TreeSet ：\[docker, java, mysql, redis, spring\]

再 add("java") 返回：false 权限是否足够：false

缺少的权限 ：\[product:update\] floor(250)=199，ceiling(250)=299，headSet(299)=\[99, 199\]，first=99，last=499 a.equals(b)=false，a.compareTo(b)=0

HashSet 大小：2，TreeSet 大小：1

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

三种 Set 都去掉了重复的 `java` ，但输出顺序各不相同。 **HashSet** 基于哈希表， `add` 、 `remove` 、 `contains` 平均 O(1)，**不保证迭代顺序**：输出顺序取决于元素的哈希 值，扩容后还可能改变。它的实现出奇地简单——内部就是一个 HashMap，元素作为 key，value 统一放一 个占位对象：

`JDK 21 java.util.HashSet`**（节选）** **Java** `transient HashMap<E,Object> map;`

`static` `final` `Object PRESENT = new` ` Object();      `` //  `_所有_`  key  `_共用的占位_`  value ` `public` `boolean` `add(E e) {`

 `return map.put(e, PRESENT) == null`; ` //  `_之前不存在才返回_`  true ` }

所以“HashSet 怎样去重”的答案，就是“HashMap 怎样保证 key 不重复”——依赖元素的 `hashCode()` 和 `equals()` ，9.8、9.9 节会详细展开。

**LinkedHashSet** 在 HashSet 的基础上，用一条双向链表把所有元素按 **插入顺序** 串起来，迭代顺序等于插入 顺序，性能与 HashSet 接近。需要“去重但保留原有顺序”时使用，例如保留用户输入标签的先后顺序。 **TreeSet** 基于 **红黑树（Red-Black Tree）**（9.9.7 节介绍），元素始终 **按大小排序**， `add` 、 `remove` 、 `contains` 都是 O(log n)。除了排序，它还提供 `first` 、 `last` 、 `floor` （小于等于 x 的最大元素）、 `ceiling` （大于等于 x 的最小元素）、 `headSet` 、 `tailSet` 等导航方法。元素必须能比较大小：要么实现 `Comparable` ，要么在构造 TreeSet 时传入 `Comparator` （9.11 节）。

最后两行输出值得琢磨： `2.0` 和 `2.00` 在 HashSet 中是两个元素，在 TreeSet 中却只算一个。因为 **HashSet 用** `equals` **判断重复，而 TreeSet 用** `compareTo` **（或比较器的** `compare` **）返回 0 判断重复**。第 6 章讲过，BigDecimal 的 `equals` 会比较精度（scale）， `compareTo` 只比较数值大小。

| **对比项** | **HashSet** | **LinkedHashSet** | **TreeSet** |
| --- | --- | --- | --- |
| 底层结构 | HashMap | LinkedHashMap | TreeMap（红黑树） |
| 迭代顺序 | 不保证 | 插入顺序 | 按元素大小排序 |
| add / contains | 平均 O(1) | 平均 O(1) | O(log n) |
| 判重依据 | `hashCode` + `equals` | `hashCode` + `equals` | 比较结果为 0 |
| 允许 null | 允许一个 | 允许一个 | 默认不允许 |

**常见错误** **TreeSet 的比较器只比较了部分字段** 错误写法：为了“按价格排序展示商品”，写成 `new TreeSet<>`

`(Comparator.comparing(Product::price))` 。 后果：两件价格相同的商品比较结果为 0，TreeSet 认为它们“重复”，后加入的那件被直接丢弃，商品 莫名其妙地“消失”了（练习 9-16 会复现）。

正确写法：比较器必须能区分所有不同的元素，例如 `Comparator.comparing(Product::price).thenComparing(Product::id)` ；或者干脆用 List 存放，再调用 `list.sort(...)` 排序。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 9.6.3 集合运算：并集、交集与差集

| **运算** | **方法** | **含义** |
| --- | --- | --- |
| 并集 | `a.addAll(b)` | a 变为 a 与 b 的并集 |
| 交集 | `a.retainAll(b)` | a 只保留同时出现在 b 中的元素 |
| 差集 | `a.removeAll(b)` | a 去掉出现在 b 中的元素 |
| 包含判断 | `a.containsAll(b)` | b 的元素是否都在 a 中 |

前三个方法都会 **修改调用者 a**。不想改动原集合时先复制一份，例如 SetDemo 中的 `new HashSet<>` `(required)` 。第 42 章的权限校验，本质上就是判断“用户拥有的权限集合是否包含接口要求的全部权限”， 也就是 `containsAll` 的语义（Spring Security 会替你逐项比较）；该章判断“用户的角色是否被撤销”时也 直接用到了 `containsAll` 。

### 9.6.4 List vs Set

| **对比项** | **List** | **Set** |
| --- | --- | --- |
| 是否允许重复 | 允许 | 不允许 |
| 顺序 | 插入顺序 | HashSet 无序，LinkedHashSet 插入序，TreeSet 排序 |
| 按下标访问 | 支持 `get(i)` | 不支持 |
| `contains` 复杂度 | O(n) | HashSet O(1)，TreeSet O(log n) |
| 典型场景 | 订单明细、查询结果、排行榜 | 去重、判断是否存在、权限集合、标签 |

选择口诀：**关心顺序和位置用 List，关心“有没有”和“不重复”用 Set**。

**开发者思维** **去重为什么不写成“先 contains 再 add”？**

`if (!list.contains(x)) { list.add(x); }` 逻辑上没错，但 `list.contains` 是 O(n)，放在循环里整体 就是 O(n²)，9.2 节的实验已经展示了它在数据量大时的代价。用 `LinkedHashSet` 既能 O(1) 去重，又保 留原有顺序；最后确实需要 List 时，再 `new ArrayList<>(set)` 转回来即可。

### 9.7 Map：键值对映射 MUST KNOW

### 9.7.1 Map 的特点与基本操作

`Map` 存放的是 **键值对（key-value pair）**：每个 key 唯一，对应一个 value；不同的 key 可以对应相同的 value。它最核心的能力是 **按 key 快速找到 value**，就像通过学号找学生、通过商品 id 找商品。一个键值对 在 Map 中用 `Map.Entry<K, V>` 表示。

`MapDemo.java` **Java**

```
import java.util.ArrayList;import java.util.HashMap;
import java.util.List;import java.util.Map;
import java.util.TreeMap;
```

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

public class MapDemo { public static void main(String\[\] args) {

 _// ===== 1. 基本操作：商品 id -\> 商品名 =====_ Map\<Long, String\> names = new HashMap\<\>();

 System.out.println("put(1L, iPhone 15) 返回：" + names.put(1L, "iPhone 15")); System.out.println("put(1L, iPhone 15 Pro) 返回：" + names.put(1L, "iPhone 15 Pro")); names.put(2L, "AirPods");

 System.out.println("get(1L)=" + names.get(1L) + "，get(99L)=" + names.get(99L)); System.out.println("getOrDefault(99L)=" + names.getOrDefault(99L, "未知商品")); System.out.println("containsKey(2L)=" + names.containsKey(2L) + "，remove(2L) 返回：" + names.remove(2L) + "，size=" + names.size()); System.out.println("putIfAbsent(3L, Kindle) 返回："

 + names.putIfAbsent(3L, "Kindle")); System.out.println("putIfAbsent(3L, Kindle 2) 返回："

 + names.putIfAbsent(3L, "Kindle 2") + "，当前 3L=" + names.get(3L));

 _// ===== 2. 计数模式：统计搜索关键词出现次数 =====_ String\[\] keywords = {"手机", "耳机", "手机", "键盘", "手机", "耳机"}; Map\<String, Integer\> counter = new HashMap\<\>();

 for (String k : keywords) { counter.merge(k, 1, Integer::sum); _// 不存在就放 1，存在就“旧值 + 1”_ }

 System.out.println("关键词计数：" + counter);

 _// ===== 3. 分组模式：按分类把商品分组（TreeMap 让分类名有序） =====_ String\[\]\[\] products = {

 {"数码", "iPhone 15"}, {"图书", "Java 核心技术"}, {"数码", "AirPods"}, {"家电", "扫地机器人"}, {"图书", "深入理解 JVM"}

 }; Map\<String, List\<String\>\> byCategory = new TreeMap\<\>();

 for (String\[\] p : products) { byCategory.computeIfAbsent(p\[0\], k -\> new ArrayList\<\>()).add(p\[1\]); }

 System.out.println("按分类分组：" + byCategory);

 _// ===== 4. 遍历：优先使用 entrySet，一次拿到 key 和 value =====_ for (Map.Entry\<String, List\<String\>\> e : byCategory.entrySet()) { System.out.println(" " + e.getKey() + " 有 " + e.getValue().size() + " 件商品"); }

 System.out.println("keySet=" + byCategory.keySet() + "，values=" + byCategory.values());

 } }

### 运行结果：

put(1L, iPhone 15) 返回：null put(1L, iPhone 15 Pro) 返回：iPhone 15

get(1L)=iPhone 15 Pro，get(99L)=null getOrDefault(99L)=未知商品

containsKey(2L)=true，remove(2L) 返回：AirPods，size=1 putIfAbsent(3L, Kindle) 返回：null

putIfAbsent(3L, Kindle 2) 返回：Kindle，当前 3L=Kindle 关键词计数：{手机=3, 键盘=1, 耳机=2}

按分类分组：{图书=\[Java 核心技术, 深入理解 JVM\], 家电=\[扫地机器人\], 数码=\[iPhone 15, AirPods\]} 

| 图书 | 有 |  2  | 件商品 |
| --- | --- | --- | --- |
| 家电 | 有 |  1  | 件商品 |
| 数码 | 有 |  2  | 件商品 |

keySet=\[图书, 家电, 数码\]，values=\[\[Java 核心技术, 深入理解 JVM\], \[扫地机器人\], \[iPhone 15, AirPods\]\]

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 基本操作逐条解读：

- put(k, v) ：key 不存在时新增并返回 null ；key 已存在时 **覆盖** 旧值，并返回旧值。
- get(k) ：返回对应的 value；key 不存在时返回 null 。
- getOrDefault(k, d) ：key 不存在时返回默认值 d，避免拿到 null 。
- containsKey(k) ：判断 key 是否存在，平均 O(1)。对应的 containsValue(v) 要遍历所有 value，是

### O(n)，应少用。

- remove(k) ：删除这个键值对，并返回被删除的 value。
- putIfAbsent(k, v) ：只有 key 不存在（或对应的值为 null ）时才放入，返回放入前的旧值；已存在时

### 什么都不改。

### 常见错误 把 get 的返回值直接赋给基本类型

### Map.get 在 key 不存在时返回 null 。如果直接赋给 int ，自动拆箱会抛出 NullPointerException（第 6 章的拆箱陷阱）：

**Java**

Map\<Long, Integer\> stockMap = new HashMap\<\>(); int stock = stockMap.get(99L); _// 99 号商品不在 Map 中_

### 异常信息：

Cannot invoke "java.lang.Integer.intValue()" because the return value of "java.util.Map.get(Object)" is null

### 正确写法： int stock = stockMap.getOrDefault(99L, 0); ，或者先用 containsKey 判断。另外

### HashMap 允许 value 为 null ，所以 get 返回 null 既可能是“key 不存在”，也可能是“key 存在 但值为 null”，需要区分时请用 containsKey 。

## 9.7.2 遍历 Map：entrySet、keySet 与 values

**Java**

Map\<String, Integer\> stock = new LinkedHashMap\<\>(); stock.put("手机", 10);

stock.put("耳机", 0);

for (Map.Entry\<String, Integer\> e : stock.entrySet()) { _// 同时需要 key 和 value_ System.out.println(e.getKey() + " = " + e.getValue());

} for (String name : stock.keySet()) { _// 只需要 key_

 System.out.println(name); }

for (Integer qty : stock.values()) { _// 只需要 value_ System.out.println(qty);

} stock.forEach((name, qty) -\> System.out.println(name + " = " + qty)); _// Lambda 写法_ stock.entrySet().removeIf(e -\> e.getValue() == 0); _// 遍历中删除：删掉库存为 0 的_

### 要点：

- 同时需要 key 和 value 时用 entrySet 。不要写成“遍历 keySet，再在循环里 get(key) ”，那样每个元

### 素都多查了一次哈希表。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

- keySet() 、 values() 、 entrySet() 返回的都是 Map 的 **视图**，不是副本：通过视图删除元素，会直接影 响 Map 本身。
- 遍历期间不能直接调用 map.remove 或用 put 新增 key，否则同样会抛 CME；要删除就用

entrySet().removeIf(...) 。用 put 覆盖一个已存在 key 的值、或调用 entry.setValue(v) 是允许的， 它们不属于结构修改。

### 9.7.3 计数与分组：merge 与 computeIfAbsent

Map 在后端代码中最常见的两种用法是 **计数** 和 **分组**。传统写法需要先判断 key 是否存在：

**Java**

_// 传统写法：计数_ Integer old = counter.get(k);

counter.put(k, old == null ? 1 : old + 1);

_// 传统写法：分组_ List\<String\> list = byCategory.get(category);

if (list == null) { list = new ArrayList\<\>();

 byCategory.put(category, list); }

list.add(name);

Java 8 起，Map 提供了更简洁的方法，正是 MapDemo 第 2、3 部分的写法：

- merge(key, value, 合并函数) ：key 不存在时直接放入 value；已存在时，用 合并函数(旧值, value) 的计算结果替换旧值。计数写作 counter.merge(k, 1, Integer::sum) ，金额累加写作 totals.merge(userId, amount, BigDecimal::add) 。
- computeIfAbsent(key, 创建函数) ：key 不存在时调用创建函数生成 value 并放入；无论是否新建，都返 回 key 当前对应的 value。分组写作 map.computeIfAbsent(k, x -\> new ArrayList\<\>()).add(v) 。
- compute 、 computeIfPresent ：根据旧值计算新值，用得较少，需要时查阅 JDK 文档即可。

**常见错误** **用 putIfAbsent 实现分组**

错误写法： groups.putIfAbsent("数码", new ArrayList\<\>()).add("耳机");

后果： putIfAbsent 返回的是 **放入之前的旧值**。第一次调用时旧值是 null ，于是抛出：

Cannot invoke "java.util.List.add(Object)" because the return value of "java.util.Map.putIfAbsent(Object, Object)" is null

而且即使 key 已存在， new ArrayList\<\>() 也会被白白创建一次。

正确写法： groups.computeIfAbsent("数码", k -\> new ArrayList\<\>()).add("耳机"); ——只在需要时 才创建列表，并且总是返回 Map 中的那个列表。

### 9.7.4 HashMap、LinkedHashMap 与 TreeMap

**MapOrderDemo.java** **Java**

import java.math.BigDecimal; import java.util.HashMap;

import java.util.LinkedHashMap;

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

import java.util.Map; import java.util.TreeMap;

public class MapOrderDemo { public static void main(String\[\] args) {

 String\[\] cities = {"上海", "北京", "深圳", "杭州", "成都"}; Map\<String, Integer\> hash = new HashMap\<\>();

 Map\<String, Integer\> linked = new LinkedHashMap\<\>(); Map\<String, Integer\> tree = new TreeMap\<\>();

 for (int i = 0; i \< cities.length; i++) { hash.put(cities\[i\], i);

 linked.put(cities\[i\], i); tree.put(cities\[i\], i);

 } System.out.println("HashMap ：" + hash);

 System.out.println("LinkedHashMap ：" + linked); System.out.println("TreeMap ：" + tree);

 _// TreeMap 实战：满减档位。key = 门槛金额，value = 减免金额_ TreeMap\<BigDecimal, BigDecimal\> tiers = new TreeMap\<\>();

 tiers.put(new BigDecimal("100"), new BigDecimal("10")); tiers.put(new BigDecimal("200"), new BigDecimal("30"));

 tiers.put(new BigDecimal("500"), new BigDecimal("100")); for (String amount : new String\[\]{"88.00", "268.00", "500.00", "999.00"}) { _// floorEntry：找到“小于等于订单金额”的最大门槛_

 Map.Entry\<BigDecimal, BigDecimal\> tier = tiers.floorEntry(new BigDecimal(amount));

 String discount = (tier == null) ? "0" : tier.getValue().toString(); System.out.println("订单金额 " + amount + " -\> 命中档位 " + tier + "，减 " + discount); }

 } }

### 运行结果：

HashMap ：{成都=4, 上海=0, 杭州=3, 北京=1, 深圳=2} LinkedHashMap ：{上海=0, 北京=1, 深圳=2, 杭州=3, 成都=4}

TreeMap ：{上海=0, 北京=1, 成都=4, 杭州=3, 深圳=2} 订单金额 88.00 -\> 命中档位 null，减 0

订单金额 268.00 -\> 命中档位 200=30，减 30 订单金额 500.00 -\> 命中档位 500=100，减 100

订单金额 999.00 -\> 命中档位 500=100，减 100

### 三者的区别与 Set 家族一一对应——事实上，HashSet、LinkedHashSet、TreeSet 内部正是用这三种 Map 实现的：

- **HashMap**：不保证顺序，平均 O(1)，最常用。
- **LinkedHashMap**：保持 **插入顺序**。构造时传入 accessOrder = true ，还可以改为按 **访问顺序** 排列，

### 再重写 removeEldestEntry 方法，就能实现淘汰“最久未使用”数据的 LRU 缓存（练习 9-12）。

- **TreeMap**：按 key 排序，O(log n)，提供 firstKey 、 floorEntry 、 ceilingEntry 、 headMap 、 subMap 等导航方法。

### 注意 TreeMap 对中文的排序结果：“上海、北京、成都、杭州、深圳”既不是拼音顺序，也不是笔画顺序，

### 而是 Unicode 编码顺序（“上”是 U+4E0A，“北”是 U+5317……）。需要按拼音排序时，可以用 java.text.Collator.getInstance(Locale.CHINA) 作为比较器，常用汉字会按拼音排列为“北京、成都、杭 州、上海、深圳”。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 满减档位的例子展示了 TreeMap 的独特价值： floorEntry(amount) 在 O(log n) 时间内找到“不超过订单金 额的最大门槛”。如果用 HashMap，只能遍历所有档位逐个比较。

| **对比项** | **HashMap** | **LinkedHashMap** | **TreeMap** |
| --- | --- | --- | --- |
| 底层结构 | 数组 + 链表 + 红黑树 | HashMap + 双向链表 | 红黑树 |
| 迭代顺序 | 不保证 | 插入顺序或访问顺序 | 按 key 排序 |
| get / put | 平均 O(1) | 平均 O(1) | O(log n) |
| null key | 允许一个 | 允许一个 | 默认不允许 |
| 典型场景 | 查找表、计数、缓存 | 有序输出、LRU 缓存 | 区间查找、排行、档位 |

### 另外两个你会在老代码和面试中见到的 Map：Hashtable 是 JDK 1.0 时代的遗留类，所有方法都加了 synchronized ，性能差、不允许 null，新代码不要使用；ConcurrentHashMap 是高并发场景下的线程安 全 Map，第 16 章详细介绍。

### 调试训练 按优惠券分组时 TreeMap 抛出 NullPointerException

### 现象（Symptom）：运营要求导出“各优惠券的订单列表”，券码要有序，于是开发选择了 TreeMap。测试时一切正常，上线后导出功能报错。下面是提取出的最小复现：

**CouponReport.java** **Java**

import java.util.ArrayList; import java.util.List;

import java.util.Map; import java.util.TreeMap;

public class CouponReport { record Order(String orderNo, String couponCode) { } _// couponCode 可能为 null_

 public static void main(String\[\] args) { List\<Order\> orders = List.of(

 new Order("MM20260301001", "NEW100"), new Order("MM20260301002", "VIP50"),

 new Order("MM20260301003", null), _// 没有使用优惠券_ new Order("MM20260301004", "NEW100"));

 _// 按优惠券分组，希望报表里的券码有序，于是选了 TreeMap_ Map\<String, List\<String\>\> byCoupon = new TreeMap\<\>();

 for (Order o : orders) { byCoupon.computeIfAbsent(o.couponCode(), k -\> new ArrayList\<\>()) .add(o.orderNo());

 } System.out.println(byCoupon);

 } }

### 错误信息（Error Message）：

Exception in thread "main" java.lang.NullPointerException at java.base/java.util.Objects.requireNonNull(Objects.java:233)

at java.base/java.util.TreeMap.computeIfAbsent(TreeMap.java:621) at CouponReport.main(CouponReport.java:19)

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

**可能原因（Possible Causes）**：1. 传给 TreeMap 的 key 为 `null` ；2. 自定义比较器内部访问了为 null 的字段；3. 传入的映射函数本身为 null 或在内部抛出了 NPE。

**排查过程（Investigation）**：1. 栈顶是 `Objects.requireNonNull` ，由 `TreeMap.computeIfAbsent` 调 用，说明 JDK 在主动检查某个参数不能为 null；2. 第 19 行只传了两个参数：key `o.couponCode()` 和 一个 Lambda，Lambda 显然不为 null，嫌疑落在 key 上；3. 在第 19 行设置条件断点 `o.couponCode()` `== null` ，发现订单 `MM20260301003` 没有使用优惠券，券码为 `null` 。测试数据里每个订单都用了券，所 以测试时没有发现。

**根本原因（Root Cause）**：没有自定义比较器时，TreeMap 用 key 的 `compareTo` 排序， `null` 无法参

与比较，所以 TreeMap 直接拒绝 null key。HashMap 允许 null key（它把 null 的哈希值定义为 0），所以同样的代码换成 HashMap 就不报错——这也是这个 Bug 容易被“换个 Map 试试”掩盖的 原因。

**修复（Fix）**：明确业务含义，把没用券的订单单独归为一组：

**Java**

```
String key = (o.couponCode() == null) ? "NO_COUPON" : o.couponCode();byCoupon.computeIfAbsent(key, k -> new ArrayList<>()).add(o.orderNo());
```

修复后运行结果：

```
{NEW100=[MM20260301001, MM20260301004], NO_COUPON=[MM20260301003], VIP50=[MM20260301002]}
```

如果确实需要保留 null key，可以给 TreeMap 传入能处理 null 的比较器： `new TreeMap<>`

`(Comparator.nullsFirst(Comparator.naturalOrder()))` 。

**预防（Prevention）**：使用 TreeMap、TreeSet 之前先确认 key 是否可能为 null；对来自数据库可空 列（NULL）的字段做分组、排序时，提前约定 null 的业务含义；测试数据要覆盖“字段为空”的情 况。

### 9.8 equals() 与 hashCode() 契约 MUST KNOW

前面几节反复出现一句话：HashSet 去重、HashMap 查找“依赖元素的 `hashCode()` 和 `equals()` ”。本节 把这句话讲透。它既是面试高频题，也是线上“数据重复”“缓存取不到”这类 Bug 最常见的根源。

### 9.8.1 回顾：Object 的默认实现

第 7 章提到，所有类都继承自 `Object` ，其中两个方法与集合密切相关：

- `equals(Object o)` ：默认实现就是 `this == o` ，只有 **同一个对象** 才相等；
- `hashCode()` ：返回一个 int 型的 **哈希值（hash code）**。默认实现由 JVM 生成，与对象身份绑定：同一 个对象多次调用结果相同，两个不同对象的默认哈希值几乎总是不同。

String、Integer、Long、BigDecimal、record 等类都重写了这两个方法，按 **内容** 判断相等。你自己写的类 如果要放进 HashSet、或作为 HashMap 的 key，并且希望“内容相同就算同一个”，就必须重写它们。

### 9.8.2 契约的内容

`Object` 类的 Javadoc 规定了 equals 必须满足的五条性质（对任意非 null 的引用 x、y、z）：

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

1. **自反性**： x.equals(x) 为 true；
2. **对称性**： x.equals(y) 为 true，当且仅当 y.equals(x) 为 true；
3. **传递性**： x.equals(y) 且 y.equals(z) 为 true，则 x.equals(z) 为 true；
4. **一致性**：对象没有被修改时，多次调用的结果不变；
5. **非空性**： x.equals(null) 为 false。

### hashCode 的契约有三条：

1. 参与比较的字段没有变化时，同一个对象多次调用 hashCode() 必须返回同一个值；
2. **如果 x.equals(y) 为 true，那么 x.hashCode() == y.hashCode() 必须成立**；
3. 如果 x.equals(y) 为 false，不要求 hashCode 不同。不相等的对象哈希值相同叫 **哈希冲突（Hash**

### Collision），这是允许的，只是会降低哈希表的性能。

### 一句话记住：equals 相等，hashCode 必须相等；hashCode 相等，equals 不一定相等。

### 通俗理解 快递驿站取件

### 去快递驿站取件时，店员先根据取件码的前两位找到 货架（相当于用 hashCode 找到桶），再在这个货 架上逐个核对完整的取件码（相当于用 equals 精确比较）。

### 如果两个包裹“明明属于同一个人”（equals 相等），却被放在了不同的货架上（hashCode 不同），

### 店员只会去其中一个货架找，另一个包裹就永远“找不到”了。这正是第 2 条契约存在的意义。

## 9.8.3 只重写 equals 会怎样

**EqualsHashCodeDemo.java** **Java**

import java.util.HashMap; import java.util.HashSet;

import java.util.Map; import java.util.Set;

public class EqualsHashCodeDemo { _/\*\* 错误示范：只重写了 equals，没有重写 hashCode \*/_

 static class SkuOnlyEquals { private final String code;

 SkuOnlyEquals(String code) { this.code = code;

 }

 @Override 

| public | boolean equals(Object o) { |
| --- | --- |
| if ( | this == o) { |
|  | return true; |

 } return o instanceof SkuOnlyEquals other && code.equals(other.code); }

 }

 _/\*\* 对照组：record 由编译器按所有组件自动生成 equals、hashCode、toString \*/_ record Sku(String code) { }

 public static void main(String\[\] args) { SkuOnlyEquals x = new SkuOnlyEquals("SKU-1001");

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 SkuOnlyEquals y = new SkuOnlyEquals("SKU-1001"); System.out.println("x.equals(y) = " + x.equals(y));

 System.out.println("x.hashCode() = " + x.hashCode() + "，y.hashCode() = " + y.hashCode());

 Set\<SkuOnlyEquals\> set1 = new HashSet\<\>(); set1.add(x);

 set1.add(y); Map\<SkuOnlyEquals, Integer\> stock1 = new HashMap\<\>();

 stock1.put(new SkuOnlyEquals("SKU-1001"), 50); System.out.println("只重写 equals：HashSet 大小 = " + set1.size()

 + "，get = " + stock1.get(new SkuOnlyEquals("SKU-1001")));

 Set\<Sku\> set2 = new HashSet\<\>(); set2.add(new Sku("SKU-1001"));

 set2.add(new Sku("SKU-1001")); Map\<Sku, Integer\> stock2 = new HashMap\<\>();

 stock2.put(new Sku("SKU-1001"), 50); System.out.println("record：HashSet 大小 = " + set2.size()

 + "，get = " + stock2.get(new Sku("SKU-1001")) + "，hashCode 相等吗？"

 + (new Sku("SKU-1001").hashCode() == new Sku("SKU-1001").hashCode())); }

}

### 运行结果（两个 hashCode 的具体数值每次运行都可能不同）：

x.equals(y) = true x.hashCode() = 1927950199，y.hashCode() = 868693306

只重写 equals：HashSet 大小 = 2，get = null record：HashSet 大小 = 1，get = 50，hashCode 相等吗？true

### x.equals(y) 为 true，HashSet 却存了两个，HashMap 也取不到值。原因要从 HashMap 查找一个 key 的 过程说起：

### key.hashCode() 定位桶 equals 比较 命中或返回 null

得到 int 哈希值 根据哈希值算出数组下标 只在这个桶里逐个比较 找到相同 key 才算命中

### 第一步就出了问题： SkuOnlyEquals 没有重写 hashCode() ，两个对象使用 Object 的默认哈希值，几乎必然

### 不同，于是被分配到不同的桶。HashMap 只会在 key 所在的那个桶里调用 equals ，你精心重写的 equals 根本没有被调用的机会。

### record 版本则一切正常：编译器根据所有组件自动生成了 equals、hashCode 和 toString（第 8 章），相 等的对象一定有相同的哈希值，落在同一个桶，再由 equals 确认是同一个 key。

### 调试训练 商品 SKU 去重失效

### 现象（Symptom）：批量导入商品时用 HashSet\<SkuOnlyEquals\> 对 SKU 去重，导入后数据库中仍出

### 现了重复的 SKU；用 HashMap\<SkuOnlyEquals, Integer\> 统计库存时， get 总是返回 null。

### 错误信息（Error Message）：没有任何异常，只有错误的结果：

x.equals(y) = true 只重写 equals：HashSet 大小 = 2，get = null

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

**可能原因（Possible Causes）**：1. 只重写了 equals，没有重写 hashCode；2. 把 equals 写成了重载 `equals(SkuOnlyEquals)` ，而不是重写 `equals(Object)` （第 8 章的调试训练，练习 9-15 会再次遇 到）；3. equals 与 hashCode 使用了不同的字段；4. 对象放入集合后，参与 hashCode 计算的字段被 修改了（9.8.5 节）。

**排查过程（Investigation）**：1. 写一个最小复现：创建两个内容相同的对象，分别打印 `equals` 和 `hashCode` 的结果；2. 发现 equals 为 true 而 hashCode 不同，违反了契约第 2 条；3. 打开类定义，确 认确实没有 `hashCode()` 方法——在 IDEA 中可以用 Structure 窗口（Alt + 7）查看一个类重写了哪些 方法。

**根本原因（Root Cause）**：HashSet / HashMap 先用 hashCode 定位桶，再用 equals 比较。 hashCode 不同的两个“相等”对象落在不同的桶里，equals 永远没有机会被调用。 **修复（Fix）**：

**Java**

```
@Override
public int hashCode() {
```

 ` return Objects.hash(code);      `` //  `_与_`  equals  `_使用同一组字段_ }

补上 hashCode 后，HashSet 大小变为 1， `get` 返回 50，与 record 版本的结果一致。 **预防（Prevention）**：重写 equals 时必须同时重写 hashCode，最好让 IDE 一起生成（IDEA：Code → Generate → equals() and hashCode()）；只承载数据的类直接用 record；编译时打开警告 `javac` `-Xlint:all` ，编译器会直接指出这个问题： `warning: [overrides] Class SkuOnlyEquals overrides` `equals, but neither it nor any superclass overrides hashCode method` ；为这类类编写单元测试（第 48 章），断言“相等的对象 hashCode 也相等”。

### 9.8.4 如何正确重写 equals 和 hashCode

以 MiniMall 购物车中的“一项”为例，它由用户 id 和商品 id 唯一确定：

`CartKey.java` **Java** `import java.util.Objects;`

```
public final class CartKey {    private final Long userId;
    private final Long productId;
    public CartKey(Long userId, Long productId) {
        this.userId = userId;
        this.productId = productId;
    }
    @Override
```

| `public` | `boolean` `equals(Object o) {` |  |  |
| --- | --- | --- | --- |
| `if` ( | ` this == o) {                         ` | ` // 1.  ` | _同一个对象，直接相等_ |
|  | `return` `true`; |  |  |

 } ` if (!(o instanceof CartKey other)) {     `` // 2.  `_类型不同（含_`  null `_）一律不等_

```
            return false;        }
```

 ` return Objects.equals(userId, other.userId)        `` // 3.  `_逐个比较关键字段_

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架 `                 && Objects.equals(productId, other.productId); `

```
    }
    @Override
```

 `public` `int` `hashCode() {` ` return Objects.hash(userId, productId);  `` // 4.  `_与_`  equals  `_使用完全相同的字段_

```
    }}
```

逐条说明：

- 参数类型必须是 `Object` ，并加上 `@Override` ，让编译器帮你确认“真的重写了”；
- `o instanceof CartKey other` 是 Java 16 的模式匹配（第 8 章）。 `o` 为 null 时 instanceof 的结果是 false，顺便满足了“非空性”；
- `Objects.equals(a, b)` 能正确处理 null（两个都是 null 时返回 true），比 `a.equals(b)` 更安全；
- `Objects.hash(...)` 内部用“ ` 31 * result +  `字段哈希值 ”的方式把多个字段组合成一个哈希值。它使用 可变参数，每次调用都会创建一个数组并对基本类型装箱，在极端追求性能的热点代码中可以手写组合公 式，日常开发完全够用；
- 类和字段都声明为 `final` ，对象创建后不能被修改，这样它作为 HashMap 的 key 才是安全的（9.8.5 节）。

当然，上面这个类用 record 只需要一行： `public record CartKey(Long userId, Long productId) { }` 。它 天然不可变，equals/hashCode 自动生成。**作为 Map 的 key 或 Set 元素的值对象，优先使用 record**。

**最佳实践** **equals / hashCode 的编写原则**

1. 两个方法同时重写，并且使用同一组字段；
2. 只让 **不可变** 的字段参与计算；
3. 优先用 record，其次用 IDE 生成，尽量不要凭手感手写；
4. 类型检查有 `instanceof` 和 `getClass() != o.getClass()` 两种写法。前者允许子类对象与父类对象 相等，如果子类又改写了 equals，就可能破坏对称性。最简单的规避办法是把类声明为 `final` ；本 书的实体类不会被继承，统一使用 `instanceof` 。

### 9.8.5 可变对象做 key 的危险

`MutableKeyDemo.java` **Java** `import java.util.HashSet;`

```
import java.util.Objects;import java.util.Set;
public class MutableKeyDemo {    static class Coupon {
```

 ` private String code;                `` //  `_参与_`  equals/hashCode `_，却可以被修改_ `         Coupon(String code) { `

```
            this.code = code;        }
        void setCode(String code) {            this.code = code;
        }
```

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 @Override public boolean equals(Object o) {

 return o instanceof Coupon other && Objects.equals(code, other.code); }

 @Override public int hashCode() {

 return Objects.hashCode(code); }

 @Override public String toString() {

 return "Coupon(" + code + ")"; }

 }

 public static void main(String\[\] args) { Set\<Coupon\> usedCoupons = new HashSet\<\>();

 Coupon coupon = new Coupon("NEW100"); usedCoupons.add(coupon);

 System.out.println("修改前 contains = " + usedCoupons.contains(coupon));

 coupon.setCode("VIP200"); _// 放进 HashSet 之后修改了参与 hashCode 的字段_ System.out.println("修改后 contains(同一个对象) = " + usedCoupons.contains(coupon)); System.out.println("修改后 contains(NEW100) = "

 + usedCoupons.contains(new Coupon("NEW100"))); System.out.println("remove 返回 = " + usedCoupons.remove(coupon));

 System.out.println("集合里实际还剩：" + usedCoupons + "，size = " + usedCoupons.size()); }

}

### 运行结果：

修改前 contains = true 修改后 contains(同一个对象) = false

修改后 contains(NEW100) = false remove 返回 = false

集合里实际还剩：\[Coupon(VIP200)\]，size = 1

### 对象明明还在集合里， contains 和 remove 却都找不到它。原因是：对象加入时，按 "NEW100" 的哈希值放

进了某个桶，这个哈希值还被记在了内部节点里（9.9 节）；修改 code 之后，再用这个对象查找时，用的是 "VIP200" 的哈希值。多数情况下新哈希值会指向另一个桶，自然找不到；即使碰巧落在同一个桶（本例在默 认 16 个桶时恰好都落在 15 号桶），HashMap 也会先比较节点里记下的旧哈希值和新哈希值，两者不相 等，直接判定“不是同一个 key”，根本不调用 equals。而用 new Coupon("NEW100") 去查，哈希值与记下 的一致，找到了当初那个节点，但节点里那个对象的 code 已经变成了 "VIP200" ，equals 不成立。

### 警告 修改 key 会制造“幽灵数据”与内存泄漏

放进 HashSet / HashMap 之后，又被修改了参与 hashCode 计算的字段的对象，会变成一个 **再也查** **不到、也删不掉** 的“幽灵”。如果这个集合是长期存在的缓存（例如一个静态的 Map ），幽灵对象会一 直占用内存，最终可能导致第 15 章介绍的内存泄漏，甚至 OutOfMemoryError。 规则：**作为 key 的对象必须不可变**，至少参与 equals/hashCode 的字段不可变。实际项目中最常见、 也最安全的 key 是 Long 、 String 、枚举和 record。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 9.8.6 实体类的 equals 应该比较什么

**开发者思维** **两个 Product 对象“相等”是什么意思？** 对 **值对象（Value Object）** 而言，例如金额、坐标、 `CartKey` ，所有字段都相同才算相等，任何一个 字段变了就是另一个值——这类对象适合用 record。

对 **实体（Entity）** 而言，例如 Product、Order，它们有唯一标识（数据库主键 id）。价格、库存会不 断变化，但“id 为 42 的商品”始终是同一个商品，所以实体的 equals/hashCode 通常只比较 id，本 章迷你项目中的 `Product` 就是这样写的。

还要注意一个边界情况：新建的实体在插入数据库之前，id 可能还是 `null` ，此时多个新实体之间无法 用 id 区分。实际项目中更稳妥的做法是：**不要把实体对象本身当作 HashMap 的 key 或放进** **HashSet，而是使用它的 id**，即 `Map<Long, Product>` 、 `Set<Long>` ，这正是 9.13 节的写法。

### 9.9 HashMap 底层原理 MUST KNOW

HashMap 是 Java 后端使用最频繁的数据结构之一，也是面试的必考题。本节以 JDK 21 的源码为准，按 “结构 → 定位 → put → 冲突与树化 → 扩容 → 线程安全”的顺序把它彻底拆开。

### 9.9.1 整体结构：数组 + 链表 + 红黑树

HashMap 内部有一个数组 `table` ，数组的每个位置叫一个 **桶（bucket，源码中叫 bin）**。每个键值对被包 装成一个 `Node` 对象放进某个桶里。不同的 key 可能被分到同一个桶（哈希冲突），这时同一个桶里的多个 节点用 `next` 引用串成 **链表**；当某个桶的链表过长时，它会被转换成 **红黑树**。

```
 table: Node<K,V>[]  (n = 16)
 +----+
 |  0 |--> [null=v0]                       <- null key is always in bucket 0
 +----+ |  1 |
 +----+
 |  2 |--> ["MiniMall"=v1]                 <- (n - 1) & hash = 2
 +----+
 |  3 |--> [k1=v] --> [k2=v] --> [k3=v]    <- collision: linked list
 +----+ | .. |
 +----+
 | 10 |--> (TreeNode)                      <- list too long: red-black tree
 +----+        /        \
 | .. |   (TreeNode)  (TreeNode)
 +----+ | 15 |
 +----+
 Node = [ int hash | K key | V value | Node next ]
```

`JDK 21 java.util.HashMap.Node`**（节选）** **Java** `static` `class` `Node<K,V> implements` `Map.Entry<K,V> {`

 `final` ` int hash;       `` //  `_扰动后的哈希值，缓存起来避免重复计算_ `final K key;`

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

`     V value; ` `     Node<K,V> next;       `` //  `_同一个桶中的下一个节点_

```
}
```

### 通俗理解 小区的快递柜

把 HashMap 想象成一排编号 0~15 的快递柜格口（数组）。快递员根据收件人的手机号算出一个格口 号（hash 与下标计算），把包裹放进去。两个人算出同一个格口号时，包裹就在格口里叠放（链表）； 某个格口叠得太高、翻找太慢，就换成带分类隔板的架子（红黑树）。整排格口快要放满时，物业把快 递柜扩建成两倍大，再把包裹重新分配到新格口（扩容）。

## 9.9.2 关键常量与字段（JDK 21）

`JDK 21 java.util.HashMap`**（节选）** **Java**

`static` `final` `int DEFAULT_INITIAL_CAPACITY = 1 << 4`; ` //  `_默认容量_`  16 ` `static` `final` `int MAXIMUM_CAPACITY = 1 << 30`; ` //  `_最大容量_`  2  `_的_`  30  `_次方_

`static` `final` `float DEFAULT_LOAD_FACTOR = 0.75f`; ` //  `_默认负载因子_ `static` `final` `int TREEIFY_THRESHOLD = 8`; ` //  `_链表转红黑树的阈值_

`static` `final` `int UNTREEIFY_THRESHOLD = 6`; ` //  `_红黑树退化为链表的阈值_ `static` `final` `int MIN_TREEIFY_CAPACITY = 64`; ` //  `_允许树化的最小数组长度_

` transient Node<K,V>[] table;    `` //  `_桶数组，长度总是_`  2  `_的幂，第一次_`  put  `_时才创建_

| `transient` ` int size;             ` | ` //  ` | _键值对个数_ |  |  |
| --- | --- | --- | --- | --- |
| `transient` ` int modCount;         ` | ` //  ` | _结构修改次数，用于_ | `  fail-fast ` |  |
| `final` ` float loadFactor;         ` | ` //  ` | _负载因子_ |  |  |

| **名称** | **默认值** | **含义** |
| --- | ---: | --- |
| 容量（capacity） | 16 | `table` 数组的长度，必须是 2 的幂 |
| 负载因子（load factor） | 0.75 | 允许数组“装满”到什么程度 |
| 阈值（threshold） | 16 × 0.75 = 12 | `size` 超过它就扩容 |
| 树化阈值 | 8 | 链表已有 8 个节点时再插入，考虑树化 |
| 最小树化容量 | 64 | 数组长度小于 64 时优先扩容，而不是树化 |
| 退化阈值 | 6 | 扩容拆分后树节点不超过 6 个，就退回链表 |

| **9.9.3 动手实验：用反射“透视” HashMap**  | **ADVANCED** |  |  |
| --- | --- | --- | --- |
| 只读源码不够直观。下面的程序用反射读取 HashMap 内部的  |  | `table` 、 `threshold` |  字段，做三个实验，分别 |
| 对应 9.9.5、9.9.8、9.9.7 节。初学时可以先跳过代码只看运行结果，学完第 14 章反射之后再回来细读。 |  |  |  |
| `HashMapInternalsDemo.java` |  |  | **Java** |

```
import java.lang.reflect.Field;import java.util.ArrayList;
import java.util.HashMap;import java.util.List;
```

`/**`  _\* 用反射“透视_` ”HashMap  `_内部（仅用于学习，生产代码不要这样做）。_

 _\* 运行：_`java --add-opens java.base/java.util=ALL-UNNAMED HashMapInternalsDemo` `  */ `

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

public class HashMapInternalsDemo { static Field tableField, thresholdField, keyField, nextField;

 public static void main(String\[\] args) throws Exception { tableField = HashMap.class.getDeclaredField("table"); thresholdField = HashMap.class.getDeclaredField("threshold"); Class\<?\> nodeClass = Class.forName("java.util.HashMap$Node"); keyField = nodeClass.getDeclaredField("key"); nextField = nodeClass.getDeclaredField("next"); for (Field f : new Field\[\]{tableField, thresholdField, keyField, nextField}) { f.setAccessible(true);

 } capacityDemo();

 resizeSplitDemo(); treeifyDemo();

 }

 _// ===== 实验 1：容量总是 2 的幂；table 延迟到第一次 put 才创建 =====_ static void capacityDemo() throws Exception {

 System.out.println("== 实验 1：初始容量 =="); HashMap\<String, Integer\> m = new HashMap\<\>(); System.out.println("new HashMap\<\>()：put 前 table = " + tableField.get(m)); m.put("a", 1);

 System.out.println("第一次 put 后：capacity=" + capacity(m) + "，threshold=" + thresholdField.get(m)); for (int init : new int\[\]{10, 17, 1000}) {

 HashMap\<Integer, Integer\> x = new HashMap\<\>(init); x.put(0, 0);

 System.out.println("new HashMap\<\>(" + init + ") -\> capacity=" + capacity(x) + "，threshold=" + thresholdField.get(x)); }

 System.out.println("放入 1000 个元素：new HashMap\<\>(1000) 扩容 " + countResizes(new HashMap\<\>(1000)) + " 次，HashMap.newHashMap(1000) 扩容 " + countResizes(HashMap.newHashMap(1000)) + " 次"); }

 static int countResizes(HashMap\<Integer, Integer\> m) throws Exception { int resizes = 0;

 m.put(-1, -1); _// 先触发 table 初始化_ int cap = capacity(m);

 for (int i = 0; i \< 999; i++) { m.put(i, i);

 if (capacity(m) != cap) { resizes++;

 cap = capacity(m); }

 } return resizes;

 }

 _// ===== 实验 2：扩容时链表被拆成“低位链”和“高位链” =====_ static void resizeSplitDemo() throws Exception {

 System.out.println("== 实验 2：扩容拆分 =="); HashMap\<Integer, String\> m = new HashMap\<\>(); for (int k : new int\[\]{5, 21, 37, 53}) { _// 低 4 位都是 0101，全部落在 5 号桶_ m.put(k, "v" + k);

 } System.out.println("扩容前 capacity=" + capacity(m) + "：桶\[5\]=" + bucket(m, 5)); for (int k : new int\[\]{0, 1, 2, 3, 4, 6, 7, 8, 9}) { _// 再放 9 个，size=13 \> 12_ m.put(k, "v" + k);

 }

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 System.out.println("扩容后 capacity=" + capacity(m) + "：桶\[5\]=" + bucket(m, 5) + "，桶\[21\]=" + bucket(m, 21)); }

 _// ===== 实验 3：同一个桶里的冲突越来越多时，先扩容，容量够了才树化 =====_ static void treeifyDemo() throws Exception {

 System.out.println("== 实验 3：树化条件 =="); HashMap\<BadKey, Integer\> m = new HashMap\<\>();

 for (int i = 1; i \<= 11; i++) { m.put(new BadKey(i), i);

 Object\[\] tab = (Object\[\]) tableField.get(m); Object bin = tab\[(tab.length - 1) & 42\];

 System.out.printf("放入第 %2d 个冲突 key：capacity=%2d，桶类型=%s%n", i, tab.length, bin.getClass().getSimpleName()); }

 }

| _/\*\* 所有实例的_ |  _hashCode 都是 42：故意制造哈希冲突 \*/_ |
| --- | --- |
| @Override |  |
| public int | hashCode() { |
| return | 42; |

 }

 @Override public int compareTo(BadKey o) {

 return Integer.compare(id, o.id); }

 }

 static int capacity(HashMap\<?, ?\> m) throws Exception { Object\[\] tab = (Object\[\]) tableField.get(m);

 return tab == null ? 0 : tab.length; }

 _/\*\* 沿着 next 指针，按顺序取出某个桶里链表上的所有 key \*/_ static List\<Object\> bucket(HashMap\<?, ?\> m, int index) throws Exception { Object\[\] tab = (Object\[\]) tableField.get(m);

 List\<Object\> keys = new ArrayList\<\>(); for (Object node = tab\[index\]; node != null; node = nextField.get(node)) { keys.add(keyField.get(node));

 } return keys;

 } }

**Shell**

javac -encoding UTF-8 HashMapInternalsDemo.java java --add-opens java.base/java.util=ALL-UNNAMED HashMapInternalsDemo

### 如果忘了加 --add-opens ，会看到下面的错误。这是 JDK 9 引入的模块系统在保护 JDK 的内部实现（JDK 16 起默认强封装）：

Exception in thread "main" java.lang.reflect.InaccessibleObjectException: Unable to make field transient java.util.HashMap$Node\[\] java.util.HashMap.table accessible: module java.base does not "opens java.util" to unnamed module @2f92e0f4

### 三个实验的输出会在后面对应的小节中逐一展示和解读。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

## 9.9.4 第一步：计算 hash（扰动函数）

**JDK 21 HashMap.hash()** **Java**

static final int hash(Object key) { int h;

 return (key == null) ? 0 : (h = key.hashCode()) ^ (h \>\>\> 16); }

### 这一行做了三件事：

1. key 为 null 时 hash 固定为 0——这就是 HashMap 允许一个 null key 的原因，它总是放在 0 号桶；
2. 调用 key 的 hashCode() ，得到 32 位整数 h；
3. h \>\>\> 16 把 h **无符号右移** 16 位，相当于把高 16 位挪到低 16 位的位置，再与 h 做 **异或**（ ^ ，相同为 0、不同为 1）。结果是：高 16 位保持不变，低 16 位混入了高 16 位的信息。这一步叫 **扰动** **（perturbation）**。

### 为什么要扰动？因为下一步计算下标时，只会用到 hash 的 低几位（容量为 16 时只用最低 4 位）。如果不 扰动，高位再怎么不同也影响不到下标。下面的程序把计算过程逐位打印出来：

**HashIndexDemo.java** **Java**

public class HashIndexDemo { _/\*\* 与 JDK 21 HashMap.hash(Object) 相同的扰动计算 \*/_

 static int spread(Object key) { int h;

 return (key == null) ? 0 : (h = key.hashCode()) ^ (h \>\>\> 16); }

 _/\*\* 把 int 按 32 位二进制输出，每 8 位一组，便于肉眼对比 \*/_ static String bits(int v) {

 String s = String.format("%32s", Integer.toBinaryString(v)).replace(' ', '0'); return s.substring(0, 8) + " " + s.substring(8, 16) + " "

 + s.substring(16, 24) + " " + s.substring(24); }

 static void row(String label, int v) { System.out.printf("%-20s %s (%d)%n", label, bits(v), v);

 }

 public static void main(String\[\] args) { int n = 16; _// 默认容量_

 String key = "MiniMall"; int h = key.hashCode();

 int hash = spread(key); System.out.println("key = \\"" + key + "\\"，table 长度 n = " + n); row("h = hashCode()", h);

 row("h \>\>\> 16", h \>\>\> 16); row("hash = h ^ (h\>\>\>16)", hash);

 row("n - 1", n - 1); row("(n - 1) & hash", (n - 1) & hash);

 System.out.println("对比：hash % n = " + (hash % n) + "（负数，不能当数组下标）");

 System.out.println(); System.out.println("只在高 16 位不同的 4 个 key（n = 16）："); for (int i = 1; i \<= 4; i++) {

 Integer k = i \<\< 16; _// 65536、131072、196608、262144_ System.out.printf("key=%6d 不扰动下标=%d 扰动后下标=%d%n", k, (n - 1) & k.hashCode(), (n - 1) & spread(k));

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架 }

`         System.out.println("null  `的`  hash = " + spread(null) +  `"，所以`  null  `键总在`  0  `号桶"`);` }

```
}
```

运行结果：

| `key = "MiniMall"`， | ` table  `长度`  n = 16 ` |  |
| --- | ---: | ---: |
| `h = hashCode()` | `10110010 11001001 11111111 00101011` | `(-1295384789)` |
| `h >>> 16` | `00000000 00000000 10110010 11001001` | `(45769)` |
| `hash = h ^ (h>>>16)` | `10110010 11001001 01001101 11100010` | `(-1295430174)` |
| `n - 1` | `00000000 00000000 00000000 00001111` | `(15)` |
| `(n - 1) & hash` | `00000000 00000000 00000000 00000010` | `(2)` |

对比：`hash % n = -14`（负数，不能当数组下标） 只在高`  16  `位不同的`  4  `个`  key `（`n = 16`）：

` key= 65536   `不扰动下标` =0   `扰动后下标`=1` ` key=131072   `不扰动下标` =0   `扰动后下标`=2`

` key=196608   `不扰动下标` =0   `扰动后下标`=3` ` key=262144   `不扰动下标` =0   `扰动后下标`=4`

` null  `的`  hash = 0 `，所以`  null  `键总在`  0  `号桶

对照二进制看：hash 的高 16 位与 h 完全相同，低 16 位则是 h 的低 16 位与高 16 位异或的结果；最低 4 位 `0010` 决定了 `"MiniMall"` 落在 2 号桶（不扰动的话，h 的最低 4 位是 `1011` ，会落在 11 号桶）。后半部 分更能说明问题：4 个 key 只在高 16 位不同、低 16 位全是 0，不扰动时全部挤进 0 号桶；扰动后分散到 1、2、3、4 号桶。JDK 源码注释中提到，用连续整数值的 Float 作 key 时，就会出现这种“只有高位不同” 的情况。

扰动只用了一次移位和一次异或，几乎没有成本。JDK 7 的扰动函数要做四次移位和多次异或（9.9.10 节）；JDK 8 起简化为一次，因为哈希冲突严重时还有红黑树兜底。

### 9.9.5 第二步：计算下标，以及容量为什么必须是 2 的幂

有了 hash，下标的计算方式是：

**Java**

` int index = (n - 1) & hash;      `` // n  `_是_`  table  `_数组的长度_

当 n 是 2 的幂时， `n - 1` 的二进制恰好是“低位全 1”（16 - 1 = 15，二进制 `1111` ）。与 hash 做 **按位与** （ & ，两位都为 1 结果才为 1），等于 **只保留 hash 的低 4 位**，结果一定落在 0~15 之间。它与 `hash % n` 在 hash 非负时结果相同，但有两个优势：

1. **更快**：按位与只需要一条 CPU 指令，取模则要做除法；
2. **不会得到负数**：hash 可能是负数（例如 `"MiniMall"` ）， `hash % 16` 得到 -14，不能当作数组下标； & 运算的结果一定非负。

**容量为什么必须是 2 的幂？**

1. 只有这样， `n - 1` 才是“低位全 1”的掩码，按位与才等价于取模，并且 hash 的每一个低位都能参与决 定下标。假如 n = 10， `n - 1 = 9` ，二进制 `1001` ，按位与之后中间两位永远是 0，下标只可能是 0、1、 8、9，其余 6 个桶永远空着，冲突大大增加；
2. 扩容时容量翻倍，每个节点的新下标只有“原位置”和“原位置 + 旧容量”两种可能，可以非常高效地拆 分链表（9.9.8 节）。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

那么写 new HashMap\<\>(10) 会怎样？HashMap 会用 tableSizeFor 方法把它调整为 **大于等于 10 的最小的** **2 的幂**，也就是 16。实验 1 的输出验证了这一点：

== 实验 1：初始容量 == new HashMap\<\>()：put 前 table = null

第一次 put 后：capacity=16，threshold=12 new HashMap\<\>(10) -\> capacity=16，threshold=12

new HashMap\<\>(17) -\> capacity=32，threshold=24 new HashMap\<\>(1000) -\> capacity=1024，threshold=768

放入 1000 个元素：new HashMap\<\>(1000) 扩容 1 次，HashMap.newHashMap(1000) 扩容 0 次

注意两点。一是 table 是 **延迟初始化** 的： new HashMap\<\>() 时并不分配数组，第一次 put 才创建。二是最 后一行：很多人以为 new HashMap\<\>(1000) 能装下 1000 个元素而不扩容，实际上 1024 × 0.75 = 768，放 到第 769 个元素时就会扩容一次。

**版本说明** **JDK 19+：按“预期元素个数”创建 HashMap** JDK 19 新增了静态工厂方法 HashMap.newHashMap(int numMappings) （还有 HashSet.newHashSet 、 LinkedHashMap.newLinkedHashMap 等）。参数的含义是“预计要放多少个元素”，内部按 numMappings / 0.75 向上取整计算容量，保证放入这么多元素都不会扩容。在 JDK 17 及更早的版本中，常见的等价 写法是 new HashMap\<\>((int) (expected / 0.75f) + 1) 。

### Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

# 9.9.6 put 的完整流程

put(key, value) 先用扰动函数计算 hash

table 为空？

是

resize() 初始化数组 否

默认容量 16

下标 = (n-1) 与 hash 按位与 该桶为空？

否

首节点的 key 相同？ hash 相等且 equals 为 true

否

首节点是 TreeNode？

| 是 | 是 | 是 | 否 |
| --- | --- | --- | --- |
|  |  | putTreeVal | 遍历链表：找到相同 key 则覆盖 |
|  |  | 在红黑树中查找或插入 | 否则在尾部插入新节点 |
|  |  | 找到相同 key 找到相同 key | 尾插了新节点 |

找到相同 key

覆盖 value 插入前链表已有 8 个节点？

返回旧值，结束

|  | 插入了新节点 | 是 |  |
| --- | --- | --- | --- |
|  |  | treeifyBin |  |
| 直接放入新 Node |  | 容量小于 64 先扩容，否则树化 | 否 |

容量小于 64 先扩容，否则树化

++size 超过 threshold？

是

resize() 扩容为 2 倍 否

返回 null

## 对照 JDK 21 的 `putVal` 源码（加了中文注释，省略了与 LinkedHashMap 相关的回调方法）：

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

**JDK 21 HashMap.putVal()（简化）** **Java**

final V putVal(int hash, K key, V value, boolean onlyIfAbsent, boolean evict) { Node\<K,V\>\[\] tab; Node\<K,V\> p; int n, i;

 if ((tab = table) == null \|\| (n = tab.length) == 0) { n = (tab = resize()).length; _// ① 第一次 put：初始化数组_ }

 if ((p = tab\[i = (n - 1) & hash\]) == null) { tab\[i\] = newNode(hash, key, value, null); _// ② 桶为空：直接放入_ } else {

 Node\<K,V\> e; K k; if (p.hash == hash

 && ((k = p.key) == key \|\| (key != null && key.equals(k)))) { e = p; _// ③ 首节点就是这个 key_ } else if (p instanceof TreeNode) { _// ④ 红黑树：按树的方式插入_ e = ((TreeNode\<K,V\>) p).putTreeVal(this, tab, hash, key, value); } else {

 for (int binCount = 0; ; ++binCount) { _// ⑤ 遍历链表_ if ((e = p.next) == null) {

 p.next = newNode(hash, key, value, null); _// 尾插法_ if (binCount \>= TREEIFY\_THRESHOLD - 1) {

 treeifyBin(tab, hash); _// ⑥ 链表太长，尝试树化_ }

 break; }

 if (e.hash == hash && ((k = e.key) == key \|\| (key != null && key.equals(k)))) { break; _// 找到了相同的 key_ }

 p = e; }

 } if (e != null) { _// ⑦ key 已存在：覆盖并返回旧值_ V oldValue = e.value;

 if (!onlyIfAbsent \|\| oldValue == null) { e.value = value;

 } return oldValue;

 } }

 ++modCount; _// ⑧ 新增了节点，属于结构修改_ if (++size \> threshold) {

 resize(); _// ⑨ 超过阈值，扩容_ }

 return null; }

### 几个值得注意的细节：

- **判断“key 相同”的条件**： p.hash == hash && (k == key \|\| key.equals(k)) 。先比较 int 型的 hash

### （极快），hash 相同才调用可能较慢的 equals ； == 判断则覆盖了“同一个对象”以及两个 key 都为 null 的情况。这正是 9.8 节契约的用武之地。

- **尾插法**：JDK 8 起，新节点插在链表的尾部（JDK 7 是头插法，9.9.10 节解释它带来的问题）。反正要遍 历链表检查 key 是否已存在，走到尾部顺手插入，没有额外成本。
- **树化时机**： binCount 从 0 开始计数， binCount \>= 7 成立时，说明插入前链表已有 8 个节点、新节点是 第 9 个。
- **覆盖不是结构修改**：key 已存在时直接 return 旧值，不会增加 modCount 和 size 。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

`onlyIfAbsent` ： `putIfAbsent` 调用的也是 `putVal` ，只是这个参数为 true。 get 的流程是 put 的“只读版”：

**计算 hash** **定位桶** **检查首节点**

key 为 null 时为 0 (n-1) 与 hash 按位与 hash 相等且 equals 为 true 则命中

**继续查找**

红黑树按树查找，链表逐个比较

**面试提示** **面试时如何讲 put 流程** 建议按“四步 + 两个检查”组织回答：① 用扰动函数计算 hash；② table 为空则初始化；③ 用 `(n -`

1. `& hash` 定位桶，桶为空直接放入；④ 桶不为空则比较 key：相同就覆盖，是红黑树就按树插入，是 链表就遍历并尾插。两个检查：插入链表后，如果链表长度达到阈值，就检查是否树化（容量不足 64 时先扩容）；插入完成后，如果 `size` 超过 `threshold` ，就扩容。

面试官常见的追问：为什么容量是 2 的幂？为什么树化阈值是 8？为什么负载因子是 0.75？JDK 7 和 JDK 8 有什么区别？本节后面会逐一回答。

### 9.9.7 哈希冲突与树化：为什么是 8 和 64

不同的 key 算出同一个下标，就是 **哈希冲突**。HashMap 用 **链地址法（Separate Chaining）** 解决冲突： 同一个桶的节点串成链表。链表的问题在于查找要逐个比较，长度为 k 时是 O(k)。极端情况下（大量 key 的 hashCode 相同，可能来自糟糕的 hashCode 实现，也可能是攻击者故意构造的请求参数），HashMap 会 退化成一个长链表，所有操作都变成 O(n)。

JDK 8 引入了 **树化（treeify）**：链表过长时转换成红黑树，最坏情况从 O(n) 改善为 O(log n)。树化需要 **同** **时满足** 两个条件：

1. 向一个已经有 8 个节点（ `TREEIFY_THRESHOLD` ）的链表再插入新节点；
2. `table` 的长度不小于 64（ `MIN_TREEIFY_CAPACITY` ）。 如果只满足第 1 条，HashMap 会选择 **扩容** 而不是树化——数组太小时，冲突多半是“桶太少”造成的，扩 容让元素分散开才是正道。实验 3 用一个 hashCode 永远返回 42 的 `BadKey` ，把所有元素强行塞进同一个 桶：

` ==  `实验`  3 `：树化条件`  == ` 放入第`   1  `个冲突`  key `：`capacity=16`，桶类型`=Node`

放入第`   2  `个冲突`  key `：`capacity=16`，桶类型`=Node` 放入第`   3  `个冲突`  key `：`capacity=16`，桶类型`=Node`

放入第`   4  `个冲突`  key `：`capacity=16`，桶类型`=Node` 放入第`   5  `个冲突`  key `：`capacity=16`，桶类型`=Node`

放入第`   6  `个冲突`  key `：`capacity=16`，桶类型`=Node` 放入第`   7  `个冲突`  key `：`capacity=16`，桶类型`=Node`

放入第`   8  `个冲突`  key `：`capacity=16`，桶类型`=Node` 放入第`   9  `个冲突`  key `：`capacity=32`，桶类型`=Node`

放入第`  10  `个冲突`  key `：`capacity=64`，桶类型`=Node` 放入第`  11  `个冲突`  key `：`capacity=64`，桶类型`=TreeNode`

解读：前 8 个 key 形成长度为 8 的链表；放入第 9 个时链表已有 8 个节点，触发 `treeifyBin` ，但容量 16 小于 64，于是扩容到 32（所有 key 的 hash 都相同，扩容后仍在同一个桶）；第 10 个再次触发，扩容到

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

64；第 11 个触发时容量已满足 64，这个桶终于变成了 `TreeNode` 。 **为什么阈值是 8？** JDK 源码注释给出了统计依据：在 hashCode 分布良好、负载因子为 0.75 时，一个桶中 的节点个数近似服从参数约为 0.5 的 **泊松分布（Poisson Distribution）**，一个桶里出现 8 个节点的概率约 为 0.00000006，即一亿分之六。也就是说，正常使用时几乎不会发生树化；树化是应对“hashCode 写得很 差”或“恶意攻击”的保险措施。而 TreeNode 对象的大小约为普通 Node 的两倍，没必要为小概率事件提 前付出代价——这也回答了“为什么不一开始就用红黑树”。

**为什么退化阈值是 6 而不是 8？** 如果树化和退化用同一个阈值，一个桶的节点数在 8 附近反复增减时，就会 在链表和红黑树之间来回转换，白白消耗性能。中间留出缓冲区间，这种设计叫 **滞后（hysteresis）**。更准 确地说，6 用于扩容拆分时：拆分后节点数不超过 6 的树会退化为链表；删除节点时，JDK 则根据树的形状 判断它是否“太小”，大约在 2 到 6 个节点之间触发退化。

**深入原理** **红黑树是什么 ADVANCED** **红黑树（Red-Black Tree）** 是一种 **自平衡的二叉查找树**。二叉查找树（Binary Search Tree，BST）的 规则是“左子树的值都比根小，右子树的值都比根大”，查找时每一步都能排除一半，理想情况是 O(log n)；但如果按 1、2、3、4……的顺序插入，普通 BST 会退化成一条链。

红黑树给每个节点标上红色或黑色，并始终维持几条规则：根节点是黑色；红色节点的子节点必须是黑 色；从任一节点到其下所有叶子的路径上，黑色节点的数量相同。每次插入或删除之后，通过“变色” 和“旋转”恢复这些规则，从而保证树高不超过 2·log2(n+1)，查找、插入、删除的最坏情况都是 O(log n)。

TreeMap、TreeSet 以及 HashMap 中被树化的桶都使用红黑树。对实习和初级岗位来说，你需要知道 它“是什么、为什么用、复杂度是多少”，旋转的具体步骤属于数据结构课程的内容，一般不要求手 写。

在 HashMap 的树化桶中，节点首先按 hash 值排序；hash 相同时，如果 key 实现了 `Comparable` ，就 用 `compareTo` 排序。所以自定义的 key 类实现 Comparable，在严重冲突时能获得更好的性能，实验 中的 `BadKey` 就实现了它。

### 9.9.8 负载因子与扩容

**负载因子（load factor）** 决定数组可以“装多满”才扩容： `threshold = capacity × loadFactor` 。默认值 是 16 × 0.75 = 12，第 13 个元素放入后（ `++size > threshold` ）触发扩容。

0.75 是时间与空间的折中：

- 负载因子越大（例如 1.0），数组利用率越高、越省内存，但冲突更多、链表更长，查找变慢；
- 负载因子越小（例如 0.5），冲突更少、查找更快，但数组中至少有一半的桶是空的，浪费内存，扩容也 更频繁。

绝大多数情况下保持默认值即可。 **扩容（resize）** 做两件事：创建一个容量为原来 **2 倍** 的新数组；把所有节点重新分配到新数组中。重新分配 时，HashMap 并不为每个 key 从头计算下标，而是利用了一个巧妙的性质：容量从 16 变为 32，掩码从 `01111` 变为 `11111` ，只多出一个二进制位，这一位的数值恰好等于旧容量 16。所以每个节点的新下标只取决 于 `hash & oldCap` 这一位：

- 结果为 0：新下标 = 原下标，节点进入“低位链”；

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 结果不为 0：新下标 = 原下标 + 旧容量，节点进入“高位链”。

| **key** | **hash 的低 6 位** | **hash & 16** | **原下标（容量 16）** | **新下标（容量 32）** |
| ---: | ---: | ---: | ---: | ---: |
| 5 | 000101 | 0 | 5 | 5 |
| 21 | 010101 | 16 | 5 | 21 |
| 37 | 100101 | 0 | 5 | 5 |
| 53 | 110101 | 16 | 5 | 21 |

before resize (cap = 16): table\[5\] --\> 5 --\> 21 --\> 37 --\> 53

after resize (cap = 32): table\[5\] --\> 5 --\> 37 lo list: (hash & 16) == 0, same index

 table\[21\] --\> 21 --\> 53 hi list: (hash & 16) != 0, index + 16

### 实验 2 的输出验证了这个过程（Integer 的 hashCode 就是它的值，这些小整数扰动后也不变）：

== 实验 2：扩容拆分 == 扩容前 capacity=16：桶\[5\]=\[5, 21, 37, 53\]

扩容后 capacity=32：桶\[5\]=\[5, 37\]，桶\[21\]=\[21, 53\]

### 对应的 JDK 21 源码（ resize 方法中拆分链表的部分）：

**JDK 21 HashMap.resize()（链表拆分部分，简化）** **Java**

Node\<K,V\> loHead = null, loTail = null; _// 低位链：留在原下标 j_ Node\<K,V\> hiHead = null, hiTail = null; _// 高位链：移到 j + oldCap_

Node\<K,V\> next; do {

 next = e.next; if ((e.hash & oldCap) == 0) { _// 新增的那一位是 0_

 if (loTail == null) loHead = e; else loTail.next = e; loTail = e;

 } else { _// 新增的那一位是 1_ if (hiTail == null) hiHead = e; else hiTail.next = e;

 hiTail = e; }

} while ((e = next) != null); if (loTail != null) { loTail.next = null; newTab\[j\] = loHead; }

if (hiTail != null) { hiTail.next = null; newTab\[j + oldCap\] = hiHead; }

### 拆分时保持了节点原有的相对顺序（5 仍在 37 前面，21 仍在 53 前面），每个节点只被访问一次，整个扩容 是 O(n)。扩容虽然高效，但仍要分配新数组、遍历所有节点；如果事先知道大概要放多少元素，用 9.9.5 节 的 HashMap.newHashMap(n) 一次分配到位。

## 9.9.9 null 键与线程安全

**null 键**：HashMap 允许一个 null key（hash 为 0，放在 0 号桶）和任意多个 null value。Hashtable 和 ConcurrentHashMap 则既不允许 null key，也不允许 null value。原因是在并发环境下， get 返回 null 时 无法判断是“key 不存在”还是“值为 null”，又不能像单线程那样再调用一次 containsKey 确认——两次 调用之间，别的线程可能已经修改了 Map。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 线程安全：HashMap 不是线程安全的。多个线程同时 put 时，两个线程可能同时判断某个桶为空，各自放 入节点，后放入的覆盖先放入的； ++size 也不是原子操作（第 16 章会讲 count++ 为什么不安全）。下面的 程序让 4 个线程各自放入 1 万个互不重复的 key：

**HashMapRaceDemo.java** **Java**

| import |  java.util.HashMap; |  |
| --- | --- | --- |
| import |  java.util.Map; |  |
| import |  java.util.concurrent.ConcurrentHashMap; |  |
| public | class HashMapRaceDemo { |  |
| public | static void main(String\[\] args) throws InterruptedException { |  |
|  | for (int round = 1; round \<= 3; round++) { |  |
|  |  System.out.println("第 " + round + " 次：HashMap size = " + fill(new | HashMap\<\>()) |
|  |  + "，ConcurrentHashMap size = " + fill(new ConcurrentHashMap | \<\>())); |

 } }

 _/\*\* 4 个线程同时往同一个 Map 放入互不重复的 key，共 40000 个 \*/_ static int fill(Map\<Integer, Integer\> map) throws InterruptedException {

 Thread\[\] threads = new Thread\[4\]; for (int t = 0; t \< threads.length; t++) {

 int base = t \* 10\_000; threads\[t\] = new Thread(() -\> {

 for (int i = 0; i \< 10\_000; i++) { map.put(base + i, i);

 } });

 threads\[t\].start(); }

 for (Thread thread : threads) { thread.join(); _// 等待所有线程执行完（第 16 章详解）_

 } return map.size();

 } }

### 运行结果（每次运行的数字都不同）：

第 1 次：HashMap size = 26157，ConcurrentHashMap size = 40000 第 2 次：HashMap size = 24288，ConcurrentHashMap size = 40000

第 3 次：HashMap size = 24624，ConcurrentHashMap size = 40000

HashMap 丢失了三分之一以上的数据，而且不报任何错误；ConcurrentHashMap 每次都准确地得到 40000。多线程共享的 Map 必须使用 ConcurrentHashMap，第 16 章会讲它的原理（JDK 8 起使用 CAS 加上只锁单个桶的 synchronized）。 Collections.synchronizedMap 也能保证安全，但它用一把锁锁住整个 Map，并发性能较差。

### 警告 Spring 单例 Bean 中的 HashMap 字段

第 16 章会讲到，Spring 管理的 Service 默认是单例，会被多个请求线程同时调用。如果在 Service 中 用 private final Map\<Long, Product\> cache = new HashMap\<\>(); 这样的字段做缓存，并在处理请求时 读写它，就会出现上面这种数据丢失，严重时还会破坏 HashMap 的内部结构。这是真实项目中很常见 的并发 Bug。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 9.9.10 JDK 7 与 JDK 8+ 的 HashMap 有什么不同

| **对比项** | **JDK 7** | **JDK 8 及以后（含 JDK 21）** |
| --- | --- | --- |
| 数据结构 | 数组 + 链表 | 数组 + 链表 + 红黑树 |
| 链表插入方式 | 头插法 | 尾插法 |
| hash 扰动 | 4 次移位 + 多次异或 | 1 次移位 + 1 次异或 |
| 扩容迁移 | 逐个重新计算下标，链表顺序反转 | 按 `hash & oldCap` 拆成高低两条链，保持顺序 |
| 最坏查找复杂度 | O(n) | O(log n) |
| 扩容检查时机 | 插入新节点之前 | 插入新节点之后 |

**版本说明** **JDK 7 的头插法与并发死循环**

JDK 7 扩容时用头插法把节点迁移到新数组，链表顺序会反转。两个线程同时扩容时，可能形成 A 的 next 指向 B、B 的 next 又指向 A 的环形链表，之后任何访问这个桶的 `get` 都会陷入死循环，CPU 飙 升到 100%。JDK 8 改用尾插法并保持顺序，消除了这个死循环问题，但 **HashMap 依然不是线程安全** **的**，数据丢失、size 不准确等问题仍然存在。面试中常说的“HashMap 多线程死循环”特指 JDK 7。

### 9.10 Queue、Deque 与 PriorityQueue SHOULD KNOW

**队列（Queue）** 是按规则进出的集合，最常见的规则是 **先进先出（First In First Out，FIFO）**：先排队的

人先办理。**双端队列（Deque，Double Ended Queue）** 两端都能进出，既可以当队列用，也可以当 **栈** **（Stack）** 用——栈的规则是 **后进先出（Last In First Out，LIFO）**。

**通俗理解** **排队、叠盘子与急诊**

食堂排队打饭是队列：从队尾加入，从队头离开。洗好的盘子叠成一摞是栈：最后放上去的最先被拿 走。医院急诊是优先队列：不按到达顺序，而是病情最重的人先看。

对应到 Java： `ArrayDeque` 既能当队列也能当栈， `PriorityQueue` 是优先队列。

Queue 的方法分为两组，区别在于操作失败时的表现：

| **操作** | **失败时抛出异常** | **失败时返回特殊值（推荐）** |
| --- | --- | --- |
| 入队 | `add(e)` | `offer(e)` ，失败返回 false |
| 出队 | `remove()` | `poll()` ，队列为空返回 null |
| 查看队头 | `element()` | `peek()` ，队列为空返回 null |

`QueueDemo.java` **Java**

```
import java.util.ArrayDeque;import java.util.Comparator;
import java.util.Deque;
import java.util.PriorityQueue;
import java.util.Queue;
public class QueueDemo {
```

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 _/\*\* 待支付订单：还剩多少分钟超时 \*/_ record PendingOrder(String orderNo, int minutesLeft) { @Override

 public String toString() { return orderNo + "(" + minutesLeft + "分钟)"; }

 }

 public static void main(String\[\] args) { _// 1. ArrayDeque 当队列用：先进先出（FIFO）_

 Queue\<String\> tasks = new ArrayDeque\<\>(); tasks.offer("发送注册邮件");

 tasks.offer("生成发票"); tasks.offer("同步库存");

 System.out.println("队头 peek = " + tasks.peek() + "，poll = " + tasks.poll() + "，剩余 = " + tasks);

 _// 2. ArrayDeque 当栈用：后进先出（LIFO），代替古老的 Stack 类_ Deque\<String\> history = new ArrayDeque\<\>();

 history.push("首页"); history.push("商品列表");

 history.push("商品详情"); System.out.println("点击“返回”：pop = " + history.pop() + "，剩余 = " + history);

 _// 3. PriorityQueue：每次取出“最小”的元素（这里是最快超时的订单）_ Queue\<PendingOrder\> timeouts = new PriorityQueue\<\>( Comparator.comparingInt(PendingOrder::minutesLeft)); timeouts.offer(new PendingOrder("MM003", 25)); timeouts.offer(new PendingOrder("MM001", 3)); timeouts.offer(new PendingOrder("MM004", 30)); timeouts.offer(new PendingOrder("MM002", 12)); System.out.println("直接打印（堆的内部顺序，不是有序的）：" + timeouts); System.out.print("依次 poll（真正的优先级顺序）："); while (!timeouts.isEmpty()) {

 System.out.print(timeouts.poll().orderNo() + " "); }

 System.out.println();

 _// 4. 队列为空时：poll 返回 null，remove 抛异常_ Queue\<String\> empty = new ArrayDeque\<\>();

 System.out.println("空队列 poll() = " + empty.poll()); try {

 empty.remove(); } catch (Exception e) {

 System.out.println("空队列 remove() 抛出 " + e.getClass().getName()); }

 } }

### 运行结果：

队头 peek = 发送注册邮件，poll = 发送注册邮件，剩余 = \[生成发票, 同步库存\] 点击“返回”：pop = 商品详情，剩余 = \[商品列表, 首页\]

直接打印（堆的内部顺序，不是有序的）：\[MM001(3分钟), MM002(12分钟), MM004(30分钟), MM003(25分钟)\] 依次 poll（真正的优先级顺序）：MM001 MM002 MM003 MM004 空队列 poll() = null

空队列 remove() 抛出 java.util.NoSuchElementException

### ArrayDeque：基于 循环数组（circular array） 的双端队列，两端的增删都是 O(1)，比 LinkedList 更 省内存、更快。当栈使用时调用 push 、 pop 、 peek 。JDK 文档也推荐用它代替古老的 Stack 类

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

（ `Stack` 继承自 `Vector` ，每个方法都加了锁，设计上也不够干净）。注意 ArrayDeque 不允许存放 null。

- **PriorityQueue**：**优先队列**，每次 `poll` 都取出“最小”的元素，大小由 Comparable 或构造时传入的 Comparator 决定。底层是 **二叉堆（Binary Heap）**，入队和出队 O(log n)，查看最小值 O(1)。注意输 出的第三行：直接打印或遍历 PriorityQueue 时，看到的是堆的内部存储顺序，**并不是有序的**；只有不断 `poll` ，才能按优先级依次取出。

后端中的应用：PriorityQueue 适合“取前 K 个”（Top K）以及按截止时间处理任务，例如 MiniMall 定时 扫描即将超时的待支付订单；**阻塞队列（BlockingQueue）** 是线程池的核心组件（第 16 章）；而跨进程、 跨服务的“队列”就是消息队列 RabbitMQ（第 46 章）。它们共享同一个思想：用队列把“生产任务的一 方”和“处理任务的一方”解耦。

### 9.11 排序：Comparable 与 Comparator MUST KNOW

### 9.11.1 Comparable：对象的“自然顺序”

一个类实现了 `Comparable<T>` 接口，就拥有了 **自然顺序（Natural Ordering）**。这个接口只有一个方法 `int compareTo(T other)` ，返回值的约定是：

- 负数：this 排在 other 前面（this 更“小”）；
- 0：两者在排序上相等，不分先后；
- 正数：this 排在 other 后面。 String（字典序）、Integer、Long、BigDecimal、LocalDate 等常用类都实现了 Comparable。 `Collections.sort(list)` 、TreeSet、TreeMap 在没有提供比较器时，用的都是自然顺序。JDK 文档还建议 自然顺序与 equals **保持一致**（compareTo 返回 0 时 equals 也为 true），否则就会出现 9.6.2 节 BigDecimal 那样“HashSet 与 TreeSet 结果不同”的情况。

### 9.11.2 Comparator：灵活的外部比较器

一个类只能有一种自然顺序，但业务上常常需要多种排序方式：商品列表一会儿按价格排，一会儿按销量排。 **比较器（Comparator）** 把比较规则从类中分离出来，想怎么排就传入什么比较器。Java 8 起， Comparator 提供了一组静态方法和默认方法，可以像搭积木一样组合排序规则：

| **方法** | **作用** |
| --- | --- |
| `Comparator.comparing(`取值函数) | 按某个字段的自然顺序比较 |
| `comparingInt` / `comparingLong` | 字段是基本类型时使用，避免装箱 |
| `thenComparing(...)` | 前面的规则比较结果相等时，再按这个规则比较 |
| `reversed()` | 反转 **到目前为止整条链** 的顺序 |
| `naturalOrder()` / `reverseOrder()` | 自然顺序 / 自然顺序的反序 |
| `nullsFirst(c)` / `nullsLast(c)` | null 排在最前 / 最后，非 null 值用 c 比较 |

| Java 后端开发完整自学教材 · 第一卷（中） | 第 9 章 集合框架 |
| --- | --- |
| **9.11.3 链式排序实战** |  |
| **SortDemo.java** | **Java** |

import java.math.BigDecimal; import java.util.ArrayList;

import java.util.Collections; import java.util.Comparator;

import java.util.List;

public class SortDemo { _/\*\* 商品展示数据；sales 可能为 null（新上架的商品还没有销量统计） \*/_ record ProductView(Long id, String name, BigDecimal price, Integer sales) implements Comparable\<ProductView\> {

 @Override public int compareTo(ProductView other) { _// 自然顺序：按 id 升序_ return Long.compare(id, other.id);

 }

 @Override public String toString() {

 return id + ":" + name + "/" + price + "/" + sales; }

 }

 public static void main(String\[\] args) { List\<ProductView\> list = new ArrayList\<\>(List.of(

| new ProductView(3L, "键盘", new BigDecimal("199"),  | 80), |
| --- | ---: |
| new ProductView(1L, "耳机", new BigDecimal("299"),  | null), |
| new ProductView(4L, "鼠标", new BigDecimal("199"),  | 120), |

 new ProductView(2L, "音箱", new BigDecimal("299"), 50)));

 Collections.sort(list); _// 使用 Comparable（自然顺序）_ System.out.println("自然顺序(id) ：" + list);

 list.sort(Comparator.comparing(ProductView::price)); System.out.println("价格升序 ：" + list);

 list.sort(Comparator.comparing(ProductView::price).reversed() .thenComparing(ProductView::name));

 System.out.println("价格降序，再名称升序 ：" + list);

 list.sort(Comparator.comparing(ProductView::price) .thenComparing(ProductView::name).reversed()); System.out.println("整条链 reversed ：" + list);

 list.sort(Comparator.comparing(ProductView::sales, Comparator.nullsLast(Comparator.reverseOrder()))); System.out.println("销量降序，null 排最后：" + list);

 _// 陷阱：用减法写比较器，数值很大时会整数溢出_ List\<Integer\> nums = new ArrayList\<\>(List.of(2\_000\_000\_000, -2\_000\_000\_000, 0)); nums.sort((a, b) -\> a - b);

 System.out.println("减法比较器（错误） ：" + nums); nums.sort(Integer::compare);

 System.out.println("Integer::compare ：" + nums); }

}

### 运行结果（每个元素的格式是“id:名称/价格/销量”）：

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

自然顺序(id) ：\[1:耳机/299/null, 2:音箱/299/50, 3:键盘/199/80, 4:鼠标/199/120\] 价格升序 ：\[3:键盘/199/80, 4:鼠标/199/120, 1:耳机/299/null, 2:音箱/299/50\] 价格降序，再名称升序 ：\[1:耳机/299/null, 2:音箱/299/50, 3:键盘/199/80, 4:鼠标/199/120\] 整条链 reversed ：\[2:音箱/299/50, 1:耳机/299/null, 4:鼠标/199/120, 3:键盘/199/80\] 销量降序，null 排最后：\[4:鼠标/199/120, 3:键盘/199/80, 2:音箱/299/50, 1:耳机/299/null\] 减法比较器（错误） ：\[2000000000, -2000000000, 0\]

Integer::compare ：\[-2000000000, 0, 2000000000\]

### 逐行解读：

- Collections.sort(list) 使用 record 中实现的 compareTo ，按 id 升序。
- comparing(ProductView::price) 按价格升序。两件 199 元的商品保持了排序前的相对顺序（键盘仍在鼠

### 标前），因为 List.sort 是 稳定排序（Stable Sort）：比较结果相等的元素不会交换位置。

- comparing(price).reversed().thenComparing(name) ： reversed() 只反转了它前面的“价格”规则，之

### 后再追加“名称升序”，所以结果是价格降序、同价时名称升序。

- comparing(price).thenComparing(name).reversed() ： reversed() 作用在整条链上，价格和名称 **都** 变成 了降序，与上一行不同。写链式比较器时， reversed() 的位置决定了它管多大的范围。
- comparing(sales, nullsLast(reverseOrder())) ：销量降序，销量为 null 的新品排在最后。
- 中文名称按 Unicode 编码比较，“耳”（U+8033）小于“音”（U+97F3），与 9.7.4 节 TreeMap 的 现象相同。

### 常见错误 忘记处理 null 字段

### 如果把上例的销量排序写成 list.sort(Comparator.comparing(ProductView::sales)) ，遇到销量为 null

### 的元素就会崩溃。在一个与 SortDemo 结构相同的小程序 SortNullCrash 中运行，得到：

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.lang.Comparable.compareTo(Object)" because the return value of 

"java.util.function.Function.apply(Object)" is null at java.base/java.util.Comparator.lambda$comparing$77a9974f$1(Comparator.java:473) at java.base/java.util.TimSort.countRunAndMakeAscending(TimSort.java:355)

at java.base/java.util.TimSort.sort(TimSort.java:220) at java.base/java.util.Arrays.sort(Arrays.java:1308)

at java.base/java.util.ArrayList.sort(ArrayList.java:1804) at SortNullCrash.main(SortNullCrash.java:13)

### 正确写法： Comparator.comparing(ProductView::sales, Comparator.nullsLast(Comparator.naturalOrder())) 。数据库中允许为 NULL 的列映射到 Java 之后， 一定要想清楚 null 应该排在哪里。

### 常见错误 用减法实现比较器

### 错误写法： nums.sort((a, b) -\> a - b);

### 后果： a - b 在数值很大时会 整数溢出（第 4 章）。上例中 2000000000 - (-2000000000) 超出了 int 的范围，结果变成了负数，比较器错误地认为 20 亿“小于” -20 亿，排序结果完全错乱。ID、金额 （以分为单位）、时间戳这类大数值最容易踩坑。

### 正确写法：使用 Integer.compare(a, b) 、 Long.compare(a, b) ，或者直接用 Comparator.comparingInt(...) 。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 最佳实践 排序应该放在哪里做？

1. 数据来自数据库时，**优先在 SQL 中用** `ORDER BY` **排序**，并配合分页（第 20、24 章）。把 100 万条

### 数据查到内存里再排序，既慢又占内存。

2. 内存排序适合数据量小，或者排序规则依赖计算结果的场景（例如按“折后价”排序）。
3. 排序规则要有一个确定的 **兜底字段**（通常是 id），保证同样的数据每次排序结果都相同。否则分页

### 查询时，同价商品在第 1 页和第 2 页之间“跳来跳去”，用户会看到重复或遗漏的商品。

### 9.12 Collection 与 Collections；不可变集合的陷阱 MUST KNOW

## 9.12.1 Collection 与 Collections 的区别

### 两个名字只差一个字母，却是完全不同的东西：

| **对比项** | **Collection** | **Collections** |
| --- | --- | --- |
| 是什么 | 接口 | 工具类（构造器私有，只有静态方法） |
| 作用 | List、Set、Queue 的共同父接口，定义集合的基本操作 | 提供排序、查找、包装等操作集合的静态方法 |
| 用法 | `Collection<String> c = new ArrayList<>();` | `Collections.sort(list);` |
| 类似的搭配 | 数组本身 | 数组的工具类 `Arrays` |

### `Collections` 的常用方法：

| **方法** | **作用** |
| --- | --- |
| `sort(list)` / `sort(list, c)` | 排序，等价于 `list.sort(...)` |
| `reverse` / `shuffle` / `swap` | 反转 / 随机打乱 / 交换两个位置的元素 |
| `max` / `min` / `frequency` | 最大值 / 最小值 / 某个元素出现的次数 |
| `emptyList()` / `emptyMap()` | 返回不可变的空集合 |
| `singletonList(e)` | 只含一个元素的不可变 List |
| `nCopies(n, e)` | 由 n 个相同元素组成的不可变 List |
| `unmodifiableList(list)` 等 | 包装成只读视图 |
| `synchronizedList(list)` 等 | 包装成线程安全的版本，第 16 章讨论它的局限 |

## 9.12.2 Arrays.asList：固定大小的“数组视图”

### 先看一个真实场景中的 Bug：

`TagService.java` **Java**

```
import java.util.Arrays;import java.util.List;
```

### `public` `class` `TagService` { ` /**  `_解析前端传来的标签字符串，例如 "新品,热卖_`" */`

```
    static List<String> parseTags(String raw) {
```

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 return Arrays.asList(raw.split(",")); }

 public static void main(String\[\] args) { List\<String\> tags = parseTags("新品,热卖");

 tags.add("包邮"); _// 业务规则：所有商品默认追加“包邮”标签_ System.out.println(tags);

 } }

### 运行结果：

Exception in thread "main" java.lang.UnsupportedOperationException at java.base/java.util.AbstractList.add(AbstractList.java:155)

at java.base/java.util.AbstractList.add(AbstractList.java:113) at TagService.main(TagService.java:12)

### Arrays.asList 返回的 不是 java.util.ArrayList ，而是 Arrays 类内部一个同名的私有静态类

### java.util.Arrays$ArrayList 。它直接包装传入的数组，没有扩容能力，所以没有重写 add 、 remove ；调用 时执行的是父类 AbstractList 中的默认实现，直接抛出 UnsupportedOperationException（不支持的操 作异常）。这正是异常栈中出现 AbstractList.add 的原因。

### Arrays.asList 还有两个特点（见下面 ImmutableTrapsDemo 的第 1、2 部分）：它与原数组 双向联动，

### 改数组 List 跟着变， set 也会写回数组；传入基本类型数组 int\[\] 时，得到的是“只有 1 个元素（数组本 身）”的 List\<int\[\]\> ，而不是你以为的 List\<Integer\> 。

## 9.12.3 List.of、Set.of、Map.of：真正的不可变集合

### Java 9 引入的 List.of 、 Set.of 、 Map.of 创建的是 不可变集合（Immutable Collection）：创建之后不

### 能增加、删除或修改任何元素。不可变集合天然线程安全，可以放心地共享和返回。它们还有几条严格的规 则：

- 不允许 null 元素，连 contains(null) 都会抛出 NullPointerException；
- Set.of 不允许重复元素， Map.of 不允许重复 key，否则在创建时就抛出 IllegalArgumentException；
- Map.of 最多接收 10 对键值，更多时用 Map.ofEntries(Map.entry(k, v), ...) 。

**ImmutableTrapsDemo.java** **Java**

import java.util.ArrayList; import java.util.Arrays;

import java.util.Collections; import java.util.List;

import java.util.Map; import java.util.Set;

public class ImmutableTrapsDemo { public static void main(String\[\] args) {

 _// 1. Arrays.asList：固定大小，可以 set，不能 add/remove；与原数组“双向联动”_ String\[\] array = {"新品", "热卖"};

 List\<String\> asList = Arrays.asList(array); asList.set(0, "爆款"); _// 允许：改的是底层数组_

 array\[1\] = "清仓"; _// 改数组，List 也跟着变_ System.out.println("asList = " + asList + "，array = " + Arrays.toString(array)); attempt("asList.add", () -\> asList.add("包邮"));

 _// 2. 基本类型数组传给 Arrays.asList：得到的是“只有 1 个元素（数组本身）的 List”_

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 int\[\] ids = {1, 2, 3}; System.out.println("Arrays.asList(int\[\]).size() = " + Arrays.asList(ids).size());

 _// 3. List.of / Set.of / Map.of：真正不可变，且不允许 null_ List\<String\> of = List.of("A", "B");

 attempt("List.of.add", () -\> of.add("C")); attempt("List.of.set", () -\> of.set(0, "Z"));

 attempt("List.of(含 null)", () -\> List.of("A", null)); attempt("List.of.contains(null)", () -\> of.contains(null)); attempt("Set.of(重复元素)", () -\> Set.of("java", "java"));

 attempt("Map.of(重复 key)", () -\> Map.of("k", 1, "k", 2));

 _// 4. unmodifiableList 是“只读视图”；List.copyOf 是“不可变快照”_ List\<String\> source = new ArrayList\<\>(List.of("手机"));

 List\<String\> view = Collections.unmodifiableList(source); List\<String\> copy = List.copyOf(source);

 source.add("耳机"); _// 修改原集合_ System.out.println("原集合 = " + source + "，只读视图 = " + view + "，快照 = " + copy); attempt("view.add", () -\> view.add("键盘"));

 }

 static void attempt(String label, Runnable action) { try {

 action.run(); System.out.println(label + " -\> 成功");

 } catch (RuntimeException e) { System.out.println(label + " -\> " + e.getClass().getSimpleName() + (e.getMessage() == null ? "" : "：" + e.getMessage())); }

 } }

### 运行结果：

asList = \[爆款, 清仓\]，array = \[爆款, 清仓\] asList.add -\> UnsupportedOperationException

Arrays.asList(int\[\]).size() = 1 List.of.add -\> UnsupportedOperationException

List.of.set -\> UnsupportedOperationException List.of(含 null) -\> NullPointerException

List.of.contains(null) -\> NullPointerException Set.of(重复元素) -\> IllegalArgumentException：duplicate element: java Map.of(重复 key) -\> IllegalArgumentException：duplicate key: k

原集合 = \[手机, 耳机\]，只读视图 = \[手机, 耳机\]，快照 = \[手机\] view.add -\> UnsupportedOperationException

### 辅助方法 attempt 接收一段代码（ Runnable 是一个函数式接口，第 12 章讲解），执行它并把可能抛出的异

### 常打印出来，这样一个程序就能演示多种“会出错”的操作。

还有一个容易忽视的细节： Set.of 和 Map.of 的 **迭代顺序是不确定的**。JDK 会在每次 JVM 启动时随机生成 一个“盐值（salt）”来打乱迭代顺序，目的就是防止开发者依赖它。笔者把打印 Set.of("java", "spring", "mysql", "redis", "docker") 的程序连续运行三次，第一次输出 \[redis, mysql, docker, java, spring\] ， 后两次输出 \[java, docker, mysql, redis, spring\] ——同一行代码，每次启动的结果都可能不同。需要固 定顺序时，请使用 LinkedHashSet 或 LinkedHashMap。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 9.12.4 只读视图与不可变副本

ImmutableTrapsDemo 第 4 部分揭示了 `Collections.unmodifiableList` 与 `List.copyOf` 的本质区别：前 者是原集合的 **只读视图**，你不能通过它修改数据，但原集合变了，视图会跟着变；后者是创建时刻的 **不可变** **快照**，与原集合再无关系。

| **创建方式** | **能否 add/remove** | **能否 set** | **是否随原数据变化** | **允许 null** |
| --- | --- | --- | --- | --- |
| `new ArrayList<>(c)` | 能 | 能 | 否，独立副本 | 允许 |
| `Arrays.asList(arr)` | 不能 | 能，写回数组 | 是，与数组联动 | 允许 |
| `Collections.unmodifiableList(l)` | 不能 | 不能 | 是，只读视图 | 允许 |
| `List.of(...)` / `List.copyOf(c)` | 不能 | 不能 | 否 | 不允许 |
| `stream.toList()` （第 12 章） | 不能 | 不能 | 否 | 允许 |

**版本说明** **不可变集合工厂方法的版本** `List.of` 、 `Set.of` 、 `Map.of` 从 Java 9 开始提供； `List.copyOf` 、 `Set.copyOf` 、 `Map.copyOf` 从 Java 10 开始提供； `Stream.toList()` 从 Java 16 开始提供。在 Java 8 的老项目中，只能用 `Collections.unmodifiableList(new ArrayList<>(list))` 达到类似效果。

**调试训练** **给 Arrays.asList 的结果添加元素** **现象（Symptom）**：商品发布接口在处理标签时返回 500。单独测试“解析标签”一切正常，一追加 默认标签就出错。上面的 TagService 是提取出的最小复现。

**错误信息（Error Message）**：

```
Exception in thread "main" java.lang.UnsupportedOperationExceptionat java.base/java.util.AbstractList.add(AbstractList.java:155)
at java.base/java.util.AbstractList.add(AbstractList.java:113)at TagService.main(TagService.java:12)
```

**可能原因（Possible Causes）**：1. 对 `Arrays.asList` 的结果调用了 `add` 或 `remove` ；2. 修改了 `List.of` 、 `Collections.emptyList()` 、 `Stream.toList()` 等不可变集合；3. 修改了某个方法返回的只读 视图（例如被 `unmodifiableList` 包装过的列表）。

**排查过程（Investigation）**：1. 异常类型是 UnsupportedOperationException，说明“这个集合不 支持该操作”，而不是参数错误；2. 栈中出现 `AbstractList.add` ，说明实际对象的类没有重写 `add` ——普通的 ArrayList 不会走到这里；3. 在第 12 行打断点，在 IDEA 的 Variables 窗口查看 `tags` 的实 际类型，显示为 `Arrays$ArrayList` ；4. 顺着变量来源，找到 `parseTags` 中的

`Arrays.asList(raw.split(","))` 。 **根本原因（Root Cause）**： `Arrays.asList` 返回的是固定大小的数组视图，不支持改变大小的操作； 而方法的返回类型声明为 `List` ，调用方无从得知它不能 `add` 。

**修复（Fix）**：需要可变列表时，复制到一个新的 ArrayList：

**Java**

```
static List<String> parseTags(String raw) {
    return new ArrayList<>(Arrays.asList(raw.split(",")));
}
```

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

修复后运行结果为 \[新品, 热卖, 包邮\] 。

**预防（Prevention）**：团队约定“方法返回的集合默认视为不可修改”，调用方需要修改时自己复制一

份；需要可变集合时显式写 `new ArrayList<>(...)` ；在方法的 Javadoc 中写清楚返回值能否修改。

**警告** **不要把内部的可变集合直接交给外部**

第 7 章讲封装时说过，字段应该是 private 的。但如果 getter 直接返回内部的 `List` ，调用方就能通过 `order.getItems().clear()` 绕过所有业务校验，直接清空订单明细。正确做法是返回不可修改的视图或 副本： `return Collections.unmodifiableList(items);` 或 `return List.copyOf(items);` 。本章迷你项 目中 `ProductInventory` 的查询方法都返回 `List.copyOf(...)` ，就是这个原因。

### 9.13 后端实战：在 MiniMall 中选对集合 MUST KNOW

### 9.13.1 用 `Map<Long, Product>` 做查找表，消除循环查询

查询订单详情时，需要为每条订单明细补上商品名称和价格。最直观的写法是“遍历明细，每条明细查一次商

品表”：一页 20 个订单、每个订单 5 条明细，就要执行 100 次 SQL。这就是第 24、38 章要专门解决的 **N+1 查询问题**。更好的做法是：

**订单明细列表**

5 条明细，引用了 3 种商品

遍历一次，收集 productId

**productId 集合（Set）**

自动去重，得到 1、2、3

一次查询：WHERE id IN (1, 2, 3)

**商品列表（List）**

3 个商品对象

遍历一次，以 id 为 key 放入 Map

**商品查找表（Map）**

key 是商品 id，value 是商品

遍历明细，按 productId 取商品，O(1)

**组装结果**

明细 + 商品名称 + 小计

`OrderAssembleDemo.java` **Java**

```
import java.math.BigDecimal;import java.util.ArrayList;
import java.util.HashMap;
import java.util.LinkedHashSet;
import java.util.List;import java.util.Map;
import java.util.Set;
public class OrderAssembleDemo {
    record Product(Long id, String name, BigDecimal price) { }
```

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 record OrderItem(Long orderId, Long productId, int quantity) { }

 _/\*\* 模拟 ProductMapper：每调用一次就相当于执行一次 SQL \*/_ static class FakeProductMapper {

 private final Map\<Long, Product\> table = new HashMap\<\>(); int queryCount = 0;

 FakeProductMapper() { table.put(1L, new Product(1L, "iPhone 15", new BigDecimal("5999.00"))); table.put(2L, new Product(2L, "AirPods", new BigDecimal("1299.00"))); table.put(3L, new Product(3L, "MagSafe 充电器", new BigDecimal("329.00"))); }

 Product findById(Long id) { _// SELECT ... WHERE id = ?_ queryCount++;

 return table.get(id); }

 List\<Product\> findByIds(Set\<Long\> ids) { _// SELECT ... WHERE id IN (...)_ queryCount++;

 List\<Product\> result = new ArrayList\<\>(); for (Long id : ids) {

 Product p = table.get(id); if (p != null) {

 result.add(p); }

 } return result;

 } }

 public static void main(String\[\] args) { List\<OrderItem\> items = List.of(

 new OrderItem(1001L, 1L, 1), new OrderItem(1001L, 2L, 2), new OrderItem(1002L, 1L, 1), new OrderItem(1002L, 3L, 3), new OrderItem(1003L, 2L, 1));

 _// 做法一：循环里逐个查询（N+1 问题的雏形）_ FakeProductMapper mapper1 = new FakeProductMapper(); for (OrderItem item : items) {

 mapper1.findById(item.productId()); }

 System.out.println("逐个查询：执行 SQL " + mapper1.queryCount + " 次");

 _// 做法二：先用 Set 收集去重后的 id，一次查询，再建 Map 作为查找表_ FakeProductMapper mapper2 = new FakeProductMapper(); Set\<Long\> productIds = new LinkedHashSet\<\>(); for (OrderItem item : items) {

 productIds.add(item.productId()); }

 Map\<Long, Product\> productMap = new HashMap\<\>(); for (Product p : mapper2.findByIds(productIds)) { productMap.put(p.id(), p);

 } System.out.println("批量查询：执行 SQL " + mapper2.queryCount + " 次，productIds = " + productIds);

 for (OrderItem item : items) { Product p = productMap.get(item.productId()); _// O(1) 查找，不再访问数据库_ BigDecimal subtotal = p.price().multiply(BigDecimal.valueOf(item.quantity()));

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 System.out.println(" 订单 " + item.orderId() + "：" + p.name() + " x " + item.quantity() + " = " + subtotal); }

 } }

### 运行结果：

逐个查询：执行 SQL 5 次 批量查询：执行 SQL 1 次，productIds = \[1, 2, 3\]

 订单 1001：iPhone 15 x 1 = 5999.00 订单 1001：AirPods x 2 = 2598.00

 订单 1002：iPhone 15 x 1 = 5999.00 订单 1002：MagSafe 充电器 x 3 = 987.00

 订单 1003：AirPods x 1 = 1299.00

### 代码中的三个集合各司其职：

- LinkedHashSet\<Long\> 收集 productId：自动去重（5 条明细只引用了 3 种商品），并保留首次出现的顺 序，生成的 SQL 也更稳定；
- findByIds 一次查出所有商品，SQL 次数从“明细条数”降为 1——真实项目中每次 SQL 都有网络往 返，这个差别会被放大成几十甚至上百毫秒；
- 构建 Map\<Long, Product\> 是 O(n)，之后每次 get 都是 O(1)，整体 O(n)。如果改成“对每条明细在 List\<Product\> 里循环查找”，整体就变成了 O(n × m)。

### 这个“收集 id → 批量查询 → 建立 Map → 组装结果”的套路在后端代码中极其常见。第 12 章会用 Stream 的 Collectors.toMap 把它写得更简洁，第 38 章则会在 MyBatis 中正式解决 N+1 问题。

## 9.13.2 用 Set 规范化标签，用 EnumMap 按状态分组订单

**OrderStatsDemo.java** **Java**

import java.math.BigDecimal; import java.util.ArrayList;

import java.util.EnumMap; import java.util.LinkedHashSet;

import java.util.List; import java.util.Map;

import java.util.Set;

public class OrderStatsDemo { enum OrderStatus { PENDING\_PAYMENT, PAID, SHIPPED, COMPLETED, CANCELLED }

 record Order(String orderNo, Long userId, OrderStatus status, BigDecimal totalAmount) { }

 public static void main(String\[\] args) { _// ===== 1. 标签规范化 + 去重：保留用户输入的先后顺序 =====_ String raw = " Java, spring ,JAVA,Redis,, spring "; Set\<String\> tags = new LinkedHashSet\<\>();

 for (String t : raw.split(",")) { String normalized = t.strip().toLowerCase(); if (!normalized.isEmpty()) {

 tags.add(normalized); }

 } System.out.println("规范化后的标签：" + tags);

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 _// ===== 2. 按状态分组订单：key 是枚举时用 EnumMap =====_ List\<Order\> orders = List.of(

 new Order("MM001", 7L, OrderStatus.PAID, new BigDecimal("5999.00")), new Order("MM002", 8L, OrderStatus.PENDING\_PAYMENT,

 new BigDecimal("129.00")), new Order("MM003", 7L, OrderStatus.PAID, new BigDecimal("1299.00")), new Order("MM004", 9L, OrderStatus.CANCELLED, new BigDecimal("88.00")), new Order("MM005", 8L, OrderStatus.COMPLETED, new BigDecimal("329.00")));

 Map\<OrderStatus, List\<String\>\> byStatus = new EnumMap\<\>(OrderStatus.class); Map\<OrderStatus, Integer\> countByStatus = new EnumMap\<\>(OrderStatus.class);

 Map\<OrderStatus, BigDecimal\> amountByStatus = new EnumMap\<\>(OrderStatus.class); for (Order o : orders) {

 byStatus.computeIfAbsent(o.status(), s -\> new ArrayList\<\>()).add(o.orderNo()); countByStatus.merge(o.status(), 1, Integer::sum);

 amountByStatus.merge(o.status(), o.totalAmount(), BigDecimal::add); }

 System.out.println("按状态分组：" + byStatus); System.out.println("各状态数量：" + countByStatus);

 System.out.println("各状态金额：" + amountByStatus); }

}

### 运行结果：

规范化后的标签：\[java, spring, redis\] 按状态分组：{PENDING\_PAYMENT=\[MM002\], PAID=\[MM001, MM003\], COMPLETED=\[MM005\], CANCELLED=\[MM004\]} 各状态数量：{PENDING\_PAYMENT=1, PAID=2, COMPLETED=1, CANCELLED=1}

各状态金额：{PENDING\_PAYMENT=129.00, PAID=7298.00, COMPLETED=329.00, CANCELLED=88.00}

- **标签处理**：先 strip() 去掉首尾空白、 toLowerCase() 统一大小写，再放入 LinkedHashSet 。“Java” “JAVA”“java”被视为同一个标签，空字符串被过滤，顺序保留用户首次输入的顺序。注意 **去重之前要** **先规范化**，否则“Java”和“java”会被当作两个不同的元素。
- **EnumMap**：key 为枚举类型时专用的 Map。它内部用一个按枚举序号（ordinal）索引的数组存储数 据，比 HashMap 更快、更省内存，迭代顺序就是枚举的声明顺序，所以输出总是 PENDING\_PAYMENT 在前。没有订单的状态（SHIPPED）不会出现在结果中；如果页面要求“每个状态都显示，没有就显示 0”，可以先遍历 OrderStatus.values() 为每个状态放入 0。
- **一次遍历完成三件事**：分组用 computeIfAbsent ，计数用 merge 加 Integer::sum ，金额汇总用 merge 加 BigDecimal::add 。金额一律使用 BigDecimal，这是全书的约定。

## 9.13.3 接口返回列表时如何选择集合

### Controller 返回的集合会被 Jackson 序列化成 JSON（第 31 章）：List 和 Set 都会变成 JSON 数组，Map 会变成 JSON 对象。

### 最佳实践 接口返回集合的五条原则

1. **列表数据用 List** ：JSON 数组本身是有序的，前端通常按顺序渲染。不要返回 HashSet，它的顺序

### 不确定，同样的数据两次请求可能顺序不同。

2. **永远不要返回 null**：没有数据时返回空列表 List.of() 或 Collections.emptyList() ，调用方就不

### 必到处判空（第 13 章会再次强调）。

3. **返回不可修改的集合**：防止调用方篡改内部状态，见 9.12 节的 warning。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

4. **有顺序要求的 Map 用 LinkedHashMap 或 EnumMap**：例如“按状态统计”的结果需要固定的展 示顺序。JSON 对象的 key 都是字符串，Map 的 key 最好就是 String 或枚举。
5. **列表必须分页**：不要一次返回成千上万条记录，使用统一的 `PageResponse<T>` （第 27 章），既保护 数据库，也保护网络和前端。

### 9.13.4 简易本地缓存与它的边界

**Java**

```
private final Map<Long, CategoryResponse> categoryCache = new HashMap<>();
```

`public` `CategoryResponse` `getCategory(Long id) {` ` //  `_缓存中没有才查询数据库，查到后放入缓存；之后同一个_`  id  `_直接从内存返回_

```
    return categoryCache.computeIfAbsent(id, key -> loadCategoryFromDb(key));}
```

用 `computeIfAbsent` 几行代码就实现了“查不到才加载”的缓存，对商品分类这类很少变化的数据效果明

显。但它离生产级的缓存还差得很远：

**开发者思维** **这个 Map 缓存在生产环境会遇到什么问题？**

1. **线程安全**：多个请求线程同时读写 HashMap 会丢数据（9.9.9 节），至少要换成 ConcurrentHashMap（第 16 章）。
2. **没有容量上限**：数据只进不出，Map 越来越大，最终可能导致内存溢出（第 15 章）。需要淘汰策 略，例如练习 9-12 的 LRU。
3. **没有过期时间**：数据库中的分类改了名，缓存里还是旧值。
4. **多实例不一致**：服务部署在 3 台机器上，每台都有自己的 Map，一台更新了，另外两台并不知道。

前三个问题可以用成熟的本地缓存库（如 Caffeine）解决；第 4 个问题需要分布式缓存 Redis（第 44、 45 章）。真正理解“为什么一个 Map 不够用”，你才会理解 Redis 到底解决了什么问题。

### 9.14 本章练习

### 一、概念题

**练习 9-1**　从长度、元素类型、功能三个角度说明数组与 ArrayList 的区别，并举出两个仍然应该使用数组

的场景。

**练习 9-2**　写出下列操作的平均时间复杂度：（1） `ArrayList.get(i)` ；（2） `ArrayList.add(e)` （尾部追 加）；（3） `ArrayList.add(0, e)` ；（4） `LinkedList.get(i)` ；（5） `LinkedList.addFirst(e)` ；（6） `HashMap.get(k)` ；（7） `TreeMap.get(k)` ；（8） `ArrayList.contains(o)` ；（9） `HashSet.contains(o)` 。再 说明：JDK 8 以后， `HashMap.get` 的最坏时间复杂度是多少？为什么？

**练习 9-3**　什么是快速失败（fail-fast）机制？为什么不能依靠 ConcurrentModificationException 来保证 多线程下集合的正确性？

**练习 9-4**　HashSet 认为 `new BigDecimal("2.0")` 与 `new BigDecimal("2.00")` 是两个元素，TreeSet 却认

为是同一个元素，为什么？这对你在业务中使用集合有什么启示？

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 练习 9-5　如果把 HashMap 的负载因子改为 0.5 或 1.0，分别会带来什么影响？什么情况下才值得修改默 认值？

## 二、代码阅读题

### 练习 9-6　下面的程序分别尝试在增强 for 循环中删除 "A"、"B"、"C"，写出三次的输出结果并解释原因。

**RemoveInForeachQuiz.java** **Java**

import java.util.ArrayList; import java.util.List;

public class RemoveInForeachQuiz { public static void main(String\[\] args) {

 for (String target : new String\[\]{"A", "B", "C"}) { List\<String\> list = new ArrayList\<\>(List.of("A", "B", "C")); try {

 for (String s : list) { if (s.equals(target)) {

 list.remove(s); }

 } System.out.println("删除 " + target + "：正常结束，list = " + list); } catch (Exception e) {

 System.out.println("删除 " + target + "：抛出 " + e.getClass().getSimpleName() + "，list = " + list);

 } }

 } }

### 练习 9-7　写出下面代码每一行的输出（代码位于 main 方法中，省略了 import）。

**Java**

Map\<String, Integer\> m = new HashMap\<\>(); System.out.println(m.put("a", 1));

System.out.println(m.put("a", 2)); System.out.println(m.putIfAbsent("a", 3));

System.out.println(m.merge("a", 10, Integer::sum)); System.out.println(m.merge("b", 10, Integer::sum));

System.out.println(m.computeIfAbsent("c", k -\> k.length())); System.out.println(m.getOrDefault("d", -1) + " " + m.containsKey("d"));

System.out.println(m);

### 练习 9-8　写出下面代码的输出，并说明 Arrays.asList 返回的列表与原数组之间的关系（代码位于 main 方法中）。

**Java**

String\[\] arr = {"x", "y", "z"}; List\<String\> list = Arrays.asList(arr);

arr\[0\] = "A"; list.set(1, "B");

System.out.println(Arrays.toString(arr) + " " + list);

List\<String\> copy = new ArrayList\<\>(list); copy.add("w");

System.out.println(copy.size() + " " + list.size());

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

List\<Integer\> nums = new ArrayList\<\>(List.of(5, 6, 7)); nums.remove(1);

nums.remove(Integer.valueOf(5)); System.out.println(nums);

### 练习 9-9　写出排序后的输出顺序（ Item 是一个 record，代码位于 main 方法中）。

**Java**

record Item(String category, int price, String name) { }

List\<Item\> items = new ArrayList\<\>(List.of( new Item("图书", 59, "Redis 实战"),

 new Item("数码", 299, "耳机"), new Item("图书", 89, "MySQL 必知必会"),

 new Item("数码", 299, "音箱"), new Item("数码", 99, "鼠标")));

items.sort(Comparator.comparing(Item::category) .thenComparing(Item::price, Comparator.reverseOrder())

 .thenComparing(Item::name)); for (Item i : items) {

 System.out.println(i.category() + " " + i.price() + " " + i.name()); }

## 三、编程练习

**练习 9-10**　热搜词统计：给定用户的搜索关键词数组（大小写和首尾空格可能不同，例如 "iPhone"、"iphone "、"IPHONE" 视为同一个词），统计每个词出现的次数，按次数降序输出前 3 名；次数 相同时，按词的字典序升序。测试数据： {"iPhone", "耳机", "iphone ", "键盘", "耳机", "IPHONE", "鼠 标", "键盘", "显示器"} 。

| **练习 9-11**　凑单推荐：给定商品价格数组  | int\[\] prices |  和凑单目标金额  | target | ，找出两件商品，使它们 |
| --- | --- | --- | --- | --- |
| 300, 80, 55, 210} 、 target = 100 时返回  | \[1, 4\] 。 |  |  |  |
| **Used，最近最少使用）** 策略。 |  |  |  |  |

### 练习 9-13　用户消费汇总：给定订单列表（订单号、用户 id、订单金额 BigDecimal ），计算每个用户的消 费总额，先按用户 id 升序输出，再按消费总额降序输出排行。

## 四、调试练习

### 练习 9-14　下面的代码要删除购物车中所有已下架的商品，运行后没有任何异常，结果中却仍然有一件下 架商品。找出原因并修复。

**CartCleaner.java** **Java**

import java.util.ArrayList; import java.util.List;

public class CartCleaner { record CartItem(String name, boolean onSale) { }

 _/\*\* 删除购物车里所有已下架的商品 \*/_

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 static void removeOffSale(List\<CartItem\> items) { for (int i = 0; i \< items.size(); i++) { if (!items.get(i).onSale()) { items.remove(i);

 } }

 }

 public static void main(String\[\] args) { List\<CartItem\> items = new ArrayList\<\>(List.of( new CartItem("手机", true), new CartItem("旧款耳机", false), new CartItem("旧款充电线", false), new CartItem("键盘", true))); removeOffSale(items);

 System.out.println(items); }

}

### 运行结果：

\[CartItem\[name=手机, onSale=true\], CartItem\[name=旧款充电线, onSale=false\], CartItem\[name=键盘, onSale=true\]\]

### 练习 9-15　用户重复点击“收藏”后，收藏夹里出现了两件相同的商品，而且判断“是否已收藏”总是返 回 false。 Product 明明重写了 hashCode ，问题出在哪里？

**FavoriteDedup.java** **Java**

import java.util.HashSet; import java.util.Set;

public class FavoriteDedup { static class Product {

 private final Long id; private final String name;

 Product(Long id, String name) { this.id = id;

 this.name = name; }

 public boolean equals(Product other) { _// 注意参数类型_ return other != null && id.equals(other.id); }

 @Override public int hashCode() {

 return id.hashCode(); }

 }

 public static void main(String\[\] args) { Set\<Product\> favorites = new HashSet\<\>(); favorites.add(new Product(1001L, "iPhone 15")); favorites.add(new Product(1001L, "iPhone 15")); _// 用户重复点击“收藏”_ System.out.println("收藏数量：" + favorites.size()); System.out.println("已收藏 1001 吗？" + favorites.contains(new Product(1001L, ""))); }

}

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 运行结果：

收藏数量：2 已收藏 1001 吗？false

### 练习 9-16　商品价格榜上架了 4 件商品，页面却只展示了 3 件，而且没有任何报错。

**PriceBoard.java** **Java**

import java.math.BigDecimal; import java.util.Comparator;

import java.util.Set; import java.util.TreeSet;

public class PriceBoard { record Product(Long id, String name, BigDecimal price) { }

 public static void main(String\[\] args) { _// 需求：商品按价格从低到高展示_

 Set\<Product\> board = new TreeSet\<\>(Comparator.comparing(Product::price)); board.add(new Product(1L, "鼠标", new BigDecimal("99.00"))); board.add(new Product(2L, "键盘", new BigDecimal("199.00"))); board.add(new Product(3L, "鼠标垫", new BigDecimal("99.00"))); board.add(new Product(4L, "耳机", new BigDecimal("299.00"))); System.out.println("上架 4 件，展示 " + board.size() + " 件："); for (Product p : board) {

 System.out.println(" " + p.name() + " " + p.price()); }

 } }

### 运行结果：

上架 4 件，展示 3 件： 鼠标 99.00

 键盘 199.00 耳机 299.00

### 练习 9-17　“取消收藏”功能上线后，日志中出现了下面的异常。找出原因并修复。

**FavoriteRemove.java** **Java**

| import |  java.util.ArrayList; |  |  |
| --- | --- | --- | --- |
| import |  java.util.List; |  |  |
| public | class FavoriteRemove { |  |  |
| public | static void main(String\[\] args) { |  |  |
|  | List\<Integer\> favoriteIds =  | new | ArrayList\<\>(List.of(1001, 1002, 1003)); |

 int productId = 1002; _// 用户点击“取消收藏”的商品 id_ favoriteIds.remove(productId);

 System.out.println(favoriteIds); }

}

### 运行结果：

Exception in thread "main" java.lang.IndexOutOfBoundsException: Index 1002 out of bounds for length 3 at java.base/jdk.internal.util.Preconditions.outOfBounds(Preconditions.java:100) at java.base/jdk.internal.util.Preconditions.outOfBoundsCheckIndex(Preconditions.java:106)

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

```
at java.base/jdk.internal.util.Preconditions.checkIndex(Preconditions.java:302)at java.base/java.util.Objects.checkIndex(Objects.java:385)
at java.base/java.util.ArrayList.remove(ArrayList.java:551)at FavoriteRemove.main(FavoriteRemove.java:8)
```

### 五、实践任务

**练习 9-18**　源码调试：在 IDEA 中新建一个程序，向 `new HashMap<String, Integer>()` 中依次放入 13 个

不同的 key。在 `HashMap.putVal` 方法中设置断点（连按两次 Shift 搜索 `HashMap` ，打开源码后在方法体第一 行的行号旁单击），以调试模式运行，观察并记录：第 1 次 put 时 `table` 在哪一步被创建、长度是多少， `threshold` 是多少；第 13 次 put 前后， `table` 的长度与 `threshold` 如何变化。写一段 200 字左右的观察 记录。

**练习 9-19**　集合选型评审：为 MiniMall 的以下 6 个场景选择集合（接口 + 实现类），写出核心操作的时 间复杂度和选择理由：（1）按商品 id 查询商品详情的本地缓存；（2）支付回调时判断订单号是否已经处理 过；（3）订单详情页展示的订单明细列表；（4）统计今天每个搜索词被搜索的次数；（5）定时任务每次取 出最快超时的待支付订单；（6）判断用户是否拥有访问某个接口所需的全部权限。

### 9.15 迷你项目：内存版商品库存管理

### 9.15.1 需求

在学习数据库之前，用集合实现一个“内存版”的 MiniMall 商品库存管理模块：所有数据保存在内存中的 `Map<Long, Product>` 里，程序结束后数据消失。这个模块的方法设计与后面章节的 `ProductService` 基本一 致：第 31 章会用类似的内存存储（届时换成线程安全的 ConcurrentHashMap）写出第一个商品 REST API，第 33 章再把底层的 Map 换成真正的 MySQL 数据库。

### 9.15.2 功能清单

1. **增**：添加商品（分类 id、名称、价格、库存），自动分配自增 id；分类不存在时拒绝。
2. **查**：按 id 查询；查询全部（按 id 排序）；按价格升序或降序排序；按名称排序（忽略英文大小写）。
3. **分组**：按分类分组展示，分类按 id 排序，组内商品按 id 排序。
4. **搜索**：按关键词搜索在售商品，忽略大小写。
5. **改**：修改价格；入库（增加库存）；出库（扣减库存，库存不足时拒绝）；下架。
6. **删**：按 id 删除，返回是否删除成功。
7. **统计**：库存预警（库存低于阈值的商品，库存少的在前）；统计各状态的商品数量。

### 9.15.3 技术要求

- 包名 `com.example.minimall.inventory` ，实体类 `Product` 、枚举 `ProductStatus` （ `ON_SALE` 、 `OFF_SALE` ），与全书约定一致；
- 金额使用 `BigDecimal` ，id 使用 `Long` ；
- `Product` 是实体：equals/hashCode 只基于 id，setter 中校验“名称非空、价格和库存不能为负”；
- 用 `Map<Long, Product>` 作为主存储，按 id 的增删改查都是 O(1)；
- 查询方法返回 **不可修改** 的集合，查不到时返回空集合而不是 null；

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

- 排序使用 Comparator 链，并以 id 作为兜底字段，保证结果稳定；
- 本章还没有学习 Stream（第 12 章）和 Optional（第 13 章），请用循环和集合 API 实现。

## 9.15.4 实现步骤提示

1. 先写 ProductStatus 枚举和 Product 实体：把校验逻辑写成私有静态方法，由构造器和 setter 共用（不

### 要在构造器中调用可被子类重写的 setter）；

2. 在 ProductInventory 中定义 Map\<Long, Product\> products 和 long nextId ，实现 addProduct 与

### findById ；

3. 写一个私有的 sortedCopy(Comparator) 工具方法：复制 products.values() 到 ArrayList、排序、返回 List.copyOf ，所有排序查询都复用它；
4. 分组用 TreeMap\<Long, List\<Product\>\> 加 computeIfAbsent ，再把分类 id 转换为分类名；
5. 写一个私有的 getExisting(id) ，查不到时抛出 NoSuchElementException ，所有“改”操作都通过它获 取商品；
6. 最后写 InventoryApp ，按固定脚本调用各个功能，并覆盖异常场景。

## 9.15.5 参考实现

**src/com/example/minimall/inventory/ProductStatus.java** **Java**

package com.example.minimall.inventory;

_/\*\* 商品状态，与 products.status 列的取值一致 \*/_ public enum ProductStatus {

 ON\_SALE("在售"), OFF\_SALE("已下架");

 private final String description;

 ProductStatus(String description) { this.description = description;

 }

 public String getDescription() { return description;

 } }

**src/com/example/minimall/inventory/Product.java** **Java**

package com.example.minimall.inventory;

import java.math.BigDecimal; import java.util.Objects;

| _/\*\*_  | _商品实体（内存版）：字段是_ |  _products 表的一个子集 \*/_ |
| --- | --- | --- |
| public class | Product |  { |
| private | final |  Long id; _// 主键，创建后不再改变——适合作为 Map 的 key_ |
| private | final |  Long categoryId; |

 private String name; private BigDecimal price;

 private int stock; private ProductStatus status;

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 public Product(Long id, Long categoryId, String name, BigDecimal price, int stock) { this.id = Objects.requireNonNull(id, "id 不能为空"); this.categoryId = Objects.requireNonNull(categoryId, "categoryId 不能为空"); this.name = checkName(name); _// 构造器与 setter 共用同一套校验_ this.price = checkPrice(price); this.stock = checkStock(stock); this.status = ProductStatus.ON\_SALE; }

 public Long getId() { return id;

 }

 public Long getCategoryId() { return categoryId; }

 public String getName() { return name;

 }

 public void setName(String name) { this.name = checkName(name); }

 public BigDecimal getPrice() { return price;

 }

 public void setPrice(BigDecimal price) { this.price = checkPrice(price); }

 public int getStock() { return stock;

 }

 public void setStock(int stock) { this.stock = checkStock(stock); }

 public ProductStatus getStatus() { return status; }

 public void setStatus(ProductStatus status) { this.status = Objects.requireNonNull(status, "status 不能为空"); }

| _// 校验逻辑写成私有静态方法：构造器中不调用可被子类重写的_ |  |  _setter_ |
| --- | --- | --- |
| private |  | static String checkName(String name) { |
| if |  |  (name == null \|\| name.isBlank()) { |
|  |  | throw new IllegalArgumentException("商品名称不能为空"); |

 } return name.strip(); }

| private |  | static BigDecimal checkPrice(BigDecimal price) { |
| --- | --- | --- |
| if |  |  (price == null \|\| price.signum() \< 0) { |
|  |  | throw new IllegalArgumentException("价格不能为空或负数：" + price); |

 }

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 return price; }

| private |  | static int checkStock(int |  stock) { |
| --- | --- | --- | --- |
| if |  |  (stock \< 0) { |  |
|  |  | throw new IllegalArgumentException | ("库存不能为负数：" + stock); |

 } return stock;

 }

| _/\*\*_  | _实体的相等性：id 相同就是同一个商品（其余字段会变化，不参与比较） \*/_ |
| --- | --- |
| @Override |  |
| public | boolean equals(Object o) { |
| if ( | this == o) { |
|  | return true; |

 } return o instanceof Product other && id.equals(other.id); }

 @Override public int hashCode() {

 return id.hashCode(); }

 @Override public String toString() {

 return "#" + id + " " + name + " \| " + price + " 元 \| 库存 " + stock + " \| " + status.getDescription(); }

}

**src/com/example/minimall/inventory/ProductInventory.java** **Java**

package com.example.minimall.inventory;

import java.math.BigDecimal; import java.util.ArrayList;

import java.util.Collections; import java.util.Comparator;

import java.util.EnumMap; import java.util.HashMap;

import java.util.LinkedHashMap; import java.util.List;

import java.util.Map; import java.util.NoSuchElementException;

import java.util.TreeMap;

_/\*\*_  _\* 内存版商品库存管理。_

 _\* 核心数据结构：Map\<Long, Product\>，相当于一张“以主键为索引”的内存表。_  _\*/_

public class ProductInventory { _/\*\* 分类 id -\> 分类名称：只读的查找表 \*/_ private static final Map\<Long, String\> CATEGORY\_NAMES = Map.of(1L, "手机数码", 2L, "电脑办公", 3L, "图书");

 private final Map\<Long, Product\> products = new HashMap\<\>(); private long nextId = 1; _// 模拟数据库自增主键_

 _// ===================== 增 =====================_ public Product addProduct(Long categoryId, String name, BigDecimal price, int stock) {

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 if (!CATEGORY\_NAMES.containsKey(categoryId)) { throw new IllegalArgumentException("分类不存在：categoryId=" + categoryId); }

 Product product = new Product(nextId, categoryId, name, price, stock); _// 校验失败会抛异常_ nextId++; _// 创建成功后才消耗一个 id_ products.put(product.getId(), product);

 return product; }

 _// ===================== 查 =====================_ _/\*\* 按 id 查找，O(1)；查不到返回 null（第 13 章会改为返回 Optional） \*/_ public Product findById(Long id) {

 return products.get(id); }

 _/\*\* 全部商品，按 id 升序 \*/_ public List\<Product\> listAll() {

 return sortedCopy(Comparator.comparing(Product::getId)); }

 _/\*\* 按价格排序；价格相同再按 id，保证每次输出顺序稳定 \*/_ public List\<Product\> listByPrice(boolean descending) { Comparator\<Product\> byPrice = Comparator.comparing(Product::getPrice); if (descending) {

 byPrice = byPrice.reversed(); }

 return sortedCopy(byPrice.thenComparing(Product::getId)); }

 _/\*\* 按名称排序（忽略英文大小写） \*/_ public List\<Product\> listByName() {

 return sortedCopy(Comparator .comparing(Product::getName, String.CASE\_INSENSITIVE\_ORDER) .thenComparing(Product::getId));

 }

 _/\*\* 按分类分组：分类按 id 排序，组内商品按 id 排序 \*/_ public Map\<String, List\<Product\>\> groupByCategory() { Map\<Long, List\<Product\>\> grouped = new TreeMap\<\>(); for (Product p : listAll()) {

 grouped.computeIfAbsent(p.getCategoryId(), k -\> new ArrayList\<\>()).add(p); }

 Map\<String, List\<Product\>\> result = new LinkedHashMap\<\>(); for (Map.Entry\<Long, List\<Product\>\> e : grouped.entrySet()) { result.put(CATEGORY\_NAMES.get(e.getKey()), List.copyOf(e.getValue())); }

 return Collections.unmodifiableMap(result); }

 _/\*\* 关键词搜索：忽略大小写，只返回在售商品 \*/_ public List\<Product\> search(String keyword) {

 if (keyword == null \|\| keyword.isBlank()) { return List.of(); _// 返回空集合，而不是 null_ }

 String k = keyword.strip().toLowerCase(); List\<Product\> result = new ArrayList\<\>();

 for (Product p : products.values()) { if (p.getStatus() == ProductStatus.ON\_SALE && p.getName().toLowerCase().contains(k)) { result.add(p);

 }

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 } result.sort(Comparator.comparing(Product::getId)); return List.copyOf(result);

 }

 _/\*\* 库存预警：库存低于阈值的商品，库存越少越靠前 \*/_ public List\<Product\> lowStock(int threshold) { List\<Product\> result = new ArrayList\<\>(); for (Product p : products.values()) { if (p.getStock() \< threshold) { result.add(p);

 } }

 result.sort(Comparator.comparingInt(Product::getStock) .thenComparing(Product::getId)); return List.copyOf(result);

 }

 _/\*\* 统计各状态的商品数量 \*/_ public Map\<ProductStatus, Integer\> countByStatus() { Map\<ProductStatus, Integer\> counts = new EnumMap\<\>(ProductStatus.class); for (Product p : products.values()) { counts.merge(p.getStatus(), 1, Integer::sum); }

 return Collections.unmodifiableMap(counts); _// 与其他查询方法一样，返回只读结果_ }

 _// ===================== 改 =====================_ public void updatePrice(Long id, BigDecimal newPrice) { getExisting(id).setPrice(newPrice); }

 public void increaseStock(Long id, int quantity) { checkPositive(quantity);

 Product p = getExisting(id); p.setStock(p.getStock() + quantity); }

 _/\*\* 扣减库存：库存不足时拒绝，不允许出现负库存 \*/_ public void decreaseStock(Long id, int quantity) { checkPositive(quantity);

 Product p = getExisting(id); if (p.getStock() \< quantity) { throw new IllegalStateException("库存不足：" + p.getName() + " 剩余 " + p.getStock() + "，需要 " + quantity); }

 p.setStock(p.getStock() - quantity); }

 public void offShelf(Long id) { getExisting(id).setStatus(ProductStatus.OFF\_SALE); }

 _// ===================== 删 =====================_ _/\*\* 删除成功返回 true；id 不存在返回 false \*/_ public boolean deleteById(Long id) { return products.remove(id) != null; }

 _// ===================== 内部工具方法 =====================_ private List\<Product\> sortedCopy(Comparator\<Product\> comparator) {

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 List\<Product\> list = new ArrayList\<\>(products.values()); list.sort(comparator);

 return List.copyOf(list); _// 不可变副本：调用方改不动内部数据_ }

 private Product getExisting(Long id) { Product p = products.get(id);

 if (p == null) { throw new NoSuchElementException("商品不存在：id=" + id); }

 return p; }

| private |  | static void | checkPositive(int |  quantity) { |
| --- | --- | --- | --- | --- |
| if |  |  (quantity \<=  | 0) { |  |
|  |  | throw new | IllegalArgumentException | ("数量必须大于 0：" + quantity); |

 } }

}

**src/com/example/minimall/inventory/InventoryApp.java** **Java**

package com.example.minimall.inventory;

import java.math.BigDecimal; import java.util.List;

import java.util.Map; import java.util.NoSuchElementException;

_/\*\* 演示入口：按固定脚本调用库存管理的各项功能 \*/_ public class InventoryApp {

 public static void main(String\[\] args) { ProductInventory inventory = new ProductInventory(); inventory.addProduct(1L, "iPhone 15", new BigDecimal("5999.00"), 50); inventory.addProduct(1L, "AirPods Pro", new BigDecimal("1899.00"), 8); inventory.addProduct(2L, "MacBook Air", new BigDecimal("7999.00"), 5); inventory.addProduct(2L, "机械键盘", new BigDecimal("399.00"), 120); inventory.addProduct(3L, "Java 核心技术", new BigDecimal("149.00"), 3); inventory.addProduct(1L, "iPhone 15 手机壳", new BigDecimal("59.00"), 300);

 section("1. 全部商品（按 id）"); print(inventory.listAll());

 section("2. 修改：降价、卖出、入库、下架"); inventory.updatePrice(1L, new BigDecimal("5799.00")); _// iPhone 15 降价_ inventory.decreaseStock(2L, 3); _// AirPods Pro 卖出 3 件_ inventory.increaseStock(4L, 30); _// 机械键盘入库 30 件_ inventory.offShelf(6L); _// 手机壳下架_ for (Long id : List.of(1L, 2L, 4L, 6L)) {

 System.out.println(inventory.findById(id)); }

 section("3. 按价格降序"); print(inventory.listByPrice(true));

 section("4. 按名称排序（忽略大小写）"); print(inventory.listByName());

 section("5. 按分类分组"); Map\<String, List\<Product\>\> groups = inventory.groupByCategory(); for (Map.Entry\<String, List\<Product\>\> e : groups.entrySet()) {

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 System.out.println(e.getKey() + "（" + e.getValue().size() + " 件）"); for (Product p : e.getValue()) { System.out.println(" " + p); }

 }

 section("6. 搜索 \\"IPHONE\\"（忽略大小写，只看在售）"); print(inventory.search("IPHONE"));

 section("7. 库存预警（库存 \< 10）"); print(inventory.lowStock(10));

 section("8. 各状态商品数量"); System.out.println(inventory.countByStatus());

 section("9. 异常场景"); try {

 inventory.decreaseStock(5L, 10); } catch (IllegalStateException e) { System.out.println("扣减失败：" + e.getMessage()); }

 try { inventory.updatePrice(99L, new BigDecimal("1.00")); } catch (NoSuchElementException e) { System.out.println("修改失败：" + e.getMessage()); }

 try { inventory.listAll().clear();

 } catch (UnsupportedOperationException e) { System.out.println("listAll() 返回的是只读列表，调用方无法清空内部数据"); }

 section("10. 删除 id=3"); System.out.println("第一次删除：" + inventory.deleteById(3L) + "，第二次删除：" + inventory.deleteById(3L)); print(inventory.listAll());

 }

 private static void section(String title) { System.out.println();

 System.out.println("=== " + title + " ==="); }

 private static void print(List\<Product\> list) { if (list.isEmpty()) {

 System.out.println("（空）"); }

 for (Product p : list) { System.out.println(p);

 } }

}

### 在项目根目录（ src 的上一级）执行：

**Shell**

javac -encoding UTF-8 -d out src/com/example/minimall/inventory/\*.java java -cp out com.example.minimall.inventory.InventoryApp

### 运行结果：

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

=== 1. 全部商品（按 id） === #1 iPhone 15 \| 5999.00 元 \| 库存 50 \| 在售 #2 AirPods Pro \| 1899.00 元 \| 库存 8 \| 在售 #3 MacBook Air \| 7999.00 元 \| 库存 5 \| 在售 #4 机械键盘 \| 399.00 元 \| 库存 120 \| 在售 #5 Java 核心技术 \| 149.00 元 \| 库存 3 \| 在售 #6 iPhone 15 手机壳 \| 59.00 元 \| 库存 300 \| 在售

=== 2. 修改：降价、卖出、入库、下架 === #1 iPhone 15 \| 5799.00 元 \| 库存 50 \| 在售 #2 AirPods Pro \| 1899.00 元 \| 库存 5 \| 在售 #4 机械键盘 \| 399.00 元 \| 库存 150 \| 在售 #6 iPhone 15 手机壳 \| 59.00 元 \| 库存 300 \| 已下架

=== 3. 按价格降序 === #3 MacBook Air \| 7999.00 元 \| 库存 5 \| 在售 #1 iPhone 15 \| 5799.00 元 \| 库存 50 \| 在售 #2 AirPods Pro \| 1899.00 元 \| 库存 5 \| 在售 #4 机械键盘 \| 399.00 元 \| 库存 150 \| 在售 #5 Java 核心技术 \| 149.00 元 \| 库存 3 \| 在售 #6 iPhone 15 手机壳 \| 59.00 元 \| 库存 300 \| 已下架

=== 4. 按名称排序（忽略大小写） === #2 AirPods Pro \| 1899.00 元 \| 库存 5 \| 在售 #1 iPhone 15 \| 5799.00 元 \| 库存 50 \| 在售 #6 iPhone 15 手机壳 \| 59.00 元 \| 库存 300 \| 已下架 #5 Java 核心技术 \| 149.00 元 \| 库存 3 \| 在售 #3 MacBook Air \| 7999.00 元 \| 库存 5 \| 在售 #4 机械键盘 \| 399.00 元 \| 库存 150 \| 在售

=== 5. 按分类分组 === 手机数码（3 件）

 #1 iPhone 15 \| 5799.00 元 \| 库存 50 \| 在售 #2 AirPods Pro \| 1899.00 元 \| 库存 5 \| 在售 #6 iPhone 15 手机壳 \| 59.00 元 \| 库存 300 \| 已下架 电脑办公（2 件）

 #3 MacBook Air \| 7999.00 元 \| 库存 5 \| 在售 #4 机械键盘 \| 399.00 元 \| 库存 150 \| 在售 图书（1 件）

 #5 Java 核心技术 \| 149.00 元 \| 库存 3 \| 在售

=== 6. 搜索 "IPHONE"（忽略大小写，只看在售） === #1 iPhone 15 \| 5799.00 元 \| 库存 50 \| 在售

=== 7. 库存预警（库存 \< 10） === #5 Java 核心技术 \| 149.00 元 \| 库存 3 \| 在售 #2 AirPods Pro \| 1899.00 元 \| 库存 5 \| 在售 #3 MacBook Air \| 7999.00 元 \| 库存 5 \| 在售

=== 8. 各状态商品数量 === {ON\_SALE=5, OFF\_SALE=1}

=== 9. 异常场景 === 扣减失败：库存不足：Java 核心技术 剩余 3，需要 10 修改失败：商品不存在：id=99 listAll() 返回的是只读列表，调用方无法清空内部数据

=== 10. 删除 id=3 === 第一次删除：true，第二次删除：false #1 iPhone 15 \| 5799.00 元 \| 库存 50 \| 在售 #2 AirPods Pro \| 1899.00 元 \| 库存 5 \| 在售

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架 ` #4  `机械键盘`  | 399.00  `元 \| 库存`  150 |  `在售

` #5 Java  `核心技术`  | 149.00  `元 \| 库存`  3 |  `在售 ` #6 iPhone 15  `手机壳`  | 59.00  `元 \| 库存`  300 |  `已下架

几个设计要点：

- **为什么用** `Map<Long, Product>` **而不是** `List<Product>` ：按 id 的查找、修改、删除在 Map 中是 O(1)， 在 List 中是 O(n)。排序、分组这类“看全部数据”的操作，再临时复制成 List 处理。
- **为什么查询方法都返回** `List.copyOf` ：第 9 个异常场景演示了效果——调用方拿到的列表无法修改，内部 的 Map 不会被意外破坏。
- **为什么“改”操作要通过** `getExisting` ：查不到商品时尽早抛出带 id 的异常信息（快速失败），而不是 返回 null 让调用方在后面某处遇到 NullPointerException。第 11 章会把它改成自定义的业务异常，第 35 章再把业务异常统一转换成 HTTP 404。
- **按名称排序的结果**： `String.CASE_INSENSITIVE_ORDER` 忽略大小写比较，所以两件 “iPhone” 商品排在 “Java 核心技术”“MacBook Air” 前面；如果按默认的区分大小写比较，小写字母的编码大于所有大 写字母，它们会被排到 “MacBook Air” 之后。中文名称按 Unicode 编码排在英文之后。
- **为什么** `nextId` **在创建成功后才递增**：如果写成 `new Product(nextId++, ...)` ， `nextId++` 会在构造器执 行之前求值，校验失败抛出异常时 id 已经被白白消耗，商品 id 就会出现“空洞”。
- **为什么校验逻辑写成私有静态方法**：如果在构造器中调用 `setName` 这类可以被子类重写的方法，子类重写 后可能在对象还没初始化完成时就访问它（第 8 章讨论过这个陷阱）。用 JDK 21 编译时加上 - `Xlint:all` ， `javac` 会对这种写法给出警告 `[this-escape] possible 'this' escape before subclass is` `fully initialized` 。

### 9.15.6 验收标准

- 程序能编译运行，输出与上面的运行结果一致；
- 不存在的分类、空名称、负价格、负库存、小于等于 0 的出入库数量都会被拒绝，并给出清晰的错误信 息；
- 扣减库存时库存不足会被拒绝，任何操作之后库存都不会出现负数；
- 所有查询方法对外返回的集合都无法被调用方修改，查不到数据时返回空集合；
- 价格相同的商品排序结果稳定（以 id 兜底）；
- 能说出每个方法的时间复杂度，以及为什么主存储选择 `Map<Long, Product>` 。

### 9.15.7 扩展挑战

1. 用 `Scanner` 改造 `InventoryApp` ，做成命令行菜单（添加、查询、修改、删除、退出），并处理非法输 入。
2. 按名称排序时，让中文名称按拼音排列：使用 `Collator.getInstance(Locale.CHINA)` 作为比较器。
3. 增加“按价格区间查询”功能：额外维护一个 `TreeMap<BigDecimal, Set<Long>>` 价格索引，用 `subMap(min, true, max, true)` 在 O(log n) 时间内定位区间。思考：修改价格时，这个索引应当如何同 步更新？
4. 增加“商品标签”功能：每个商品有一组标签，支持按标签查询商品。提示：维护 `Map<String,` `Set<Long>>` ，即“标签 → 商品 id 集合”的倒排索引（Inverted Index），这正是搜索引擎的基本原理。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

5. 学完第 16 章后，让 `ProductInventory` 在多线程下安全运行，并用多个线程同时扣减库存来验证不会超 卖。

### 9.16 面试题

### 初级 Beginner

**Q1. ArrayList 和 LinkedList 有什么区别？实际开发中你会怎么选？**

**参考答案：** 结论是几乎总选 ArrayList。

- **底层结构**：ArrayList 是动态数组，元素引用在内存中连续存放；LinkedList 是双向链表，每个元素包装

在一个带 prev、next 引用的 Node 中。

- **访问**：ArrayList 的 `get(i)` 是 O(1)；LinkedList 需要从头或尾逐个走过去，是 O(n)。
- **增删**：两者在尾部添加都很快（ArrayList 均摊 O(1)）。LinkedList 在头部增删是 O(1)，ArrayList 是

O(n)。但在中间插入时，LinkedList 必须先花 O(n) 走到插入位置，而 ArrayList 用批量内存复制移动元 素，常数极小，实测反而更快。

- **内存与缓存**：LinkedList 每个元素多一个约 24 字节的 Node 对象，节点分散导致 CPU 缓存命中率低。
- **ArrayList 扩容**：无参构造时第一次 add 才分配容量 10，之后每次放满扩容为原来的 1.5 倍（ `old +`

`(old >> 1)` ），通过 `Arrays.copyOf` 复制，所以已知数据量时应预设容量。

需要队列或栈时，用 ArrayDeque 而不是 LinkedList。

**考察点：** 是否只会背“查询快、增删慢”；能否从内存布局、定位成本、CPU 缓存给出有深度的分析；是否

了解 ArrayList 的扩容机制。

**Q2. List、Set、Map 有什么区别？List 和 Set 怎么选？**

**参考答案：** List 有序、允许重复、可以按下标访问，典型实现是 ArrayList；Set 不允许重复，HashSet 无 序、LinkedHashSet 保持插入顺序、TreeSet 自动排序；Map 存放键值对，key 不能重复，典型实现是 HashMap。注意 Map 不是 Collection 的子接口。选择时，关心顺序、位置、允许重复用 List；需要去重或 频繁判断“是否存在”用 Set，因为 HashSet 的 `contains` 是 O(1)，而 List 是 O(n)。 **考察点：** 基础概念是否清晰；能否结合复杂度和业务场景做选择。

**Q3. Collection 和 Collections 有什么区别？**

**参考答案：** `Collection` 是接口，是 List、Set、Queue 的共同父接口，定义了 add、remove、contains、

size、iterator 等集合的基本操作； `Collections` 是工具类，构造器私有，只提供静态方法，例如 `sort` 、 `reverse` 、 `max` 、 `frequency` 、 `emptyList` 、 `unmodifiableList` 、 `synchronizedList` 。它与数组的工具类 `Arrays` 地位相同。需要注意 `unmodifiableList` 返回的是只读视图，原集合变化时视图也会变； `synchronizedList` 用一把锁保护所有操作，并发性能一般，遍历时仍需手动加锁。

**考察点：** 能否区分接口与工具类；是否了解常用工具方法以及包装类集合的特点。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

**Q4. Comparable 和 Comparator 有什么区别？** **参考答案：** Comparable 定义在类的内部，通过 `compareTo` 给类一种“自然顺序”，例如 String、 Integer、BigDecimal；一个类只能有一种自然顺序。Comparator 是外部比较器，通过 `compare` 定义排序 规则，可以为同一个类定义任意多种排序，并且可以链式组合：

`Comparator.comparing(Product::getPrice).reversed().thenComparing(Product::getId)` ，处理 null 用 `nullsFirst` 、 `nullsLast` 。两个注意点：不要用减法实现比较，会整数溢出，应使用 `Integer.compare` ； TreeSet、TreeMap 用比较结果是否为 0 判断重复，比较器只比较部分字段会导致元素丢失。 **考察点：** 是否理解“内部比较”与“外部比较”的设计差异；是否熟悉 Java 8 的比较器组合写法和常见坑。

### 中级 Intermediate

**Q5. 说一下 HashMap 的底层数据结构和 put 流程。** **参考答案：** JDK 8 起，HashMap 是“数组 + 链表 + 红黑树”。数组 `table` 的每个位置是一个桶，键值对 封装为 Node；冲突的节点在桶内用链表串起来；链表过长时转为红黑树。

put 流程：① 用扰动函数计算 hash： `(h = key.hashCode()) ^ (h >>> 16)` ，null key 的 hash 为 0；② 如 果 table 为空，调用 `resize()` 初始化（默认容量 16）；③ 用 `(n - 1) & hash` 计算下标，桶为空就直接放 入新节点；④ 桶不为空时，先比较首节点：hash 相等且 key `==` 或 `equals` 则覆盖 value 并返回旧值；首节 点是 TreeNode 就按红黑树插入；否则遍历链表，找到相同 key 就覆盖，找不到就在尾部插入新节点；⑤ 插 入后如果链表在插入前已有 8 个节点，调用 `treeifyBin` ：数组长度小于 64 时先扩容，否则把链表转为红黑 树；⑥ 最后 `++size` ，超过 `threshold` （容量 × 0.75）就扩容为 2 倍。

**考察点：** 能否完整、有条理地讲出流程；是否知道尾插法、树化的两个条件、扩容时机这些细节。

**Q6. HashMap 的 hash 方法为什么要做 h ^ (h \>\>\> 16)？容量为什么必须是 2 的幂？** **参考答案：** 下标由 `(n - 1) & hash` 计算，只用到 hash 的低几位（容量 16 时只用低 4 位）。如果不扰动， 只在高位不同的 hashCode 会全部冲突。 `h ^ (h >>> 16)` 把高 16 位异或到低 16 位，让高位也参与下标计 算，而且只需一次移位和一次异或，成本极低。

容量必须是 2 的幂，原因有三：一是只有这时 `n - 1` 才是低位全 1 的掩码， `(n - 1) & hash` 才相当于对 n 取模（hash 非负时与 `hash % n` 结果相同），而且位运算比取模快，结果总在 0 到 n - 1 之间（hash 为负时 % 会得到负数）；二是 hash 的每个低位都能参与决定下标，分布更均匀，若 n 不是 2 的幂，某些桶永远用 不到；三是扩容翻倍时，节点的新位置只可能是原下标或“原下标 + 旧容量”，只需检查 `hash & oldCap` 一 位即可拆分链表。传入非 2 的幂的初始容量时， `tableSizeFor` 会将其调整为不小于它的最小 2 的幂。 **考察点：** 是否真正理解位运算与下标计算的关系，而不是背结论；能否把“2 的幂”与扩容拆分联系起来。

**Q7. HashMap 什么时候扩容？负载因子为什么默认是 0.75？扩容时元素如何重新分布？** **参考答案：** 插入新节点后， `size` 超过 `threshold = capacity × loadFactor` 时扩容（默认第 13 个元素放入 时）；另外，链表需要树化但数组长度小于 64 时，也会扩容。0.75 是时间与空间的折中：负载因子高则省内 存但冲突多、查找慢，低则查找快但浪费内存、扩容频繁；JDK 注释指出，在 0.75 下桶内节点数近似服从参 数约 0.5 的泊松分布，链表长度达到 8 的概率极低。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

扩容时创建 2 倍容量的新数组，遍历旧桶：单个节点直接按新掩码放入；链表按 `(e.hash & oldCap) == 0` 拆 成低位链和高位链，低位链留在原下标 j，高位链移到 `j + oldCap` ，并保持原有顺序；红黑树同样拆分，拆 分后节点数不超过 6 时退化为链表。实践中应根据预计数据量预设容量，JDK 19+ 可以用 `HashMap.newHashMap(n)` 。

**考察点：** 是否清楚扩容的触发条件、0.75 的权衡理由，以及 JDK 8 高低位拆分的巧妙之处。

**Q8. 为什么链表要转成红黑树？为什么阈值是 8、退化阈值是 6？为什么不一开始就用红黑树？** **参考答案：** 链表查找是 O(k)，在大量冲突时（hashCode 实现很差，或攻击者构造了大量冲突的 key）会退 化到 O(n)；转为红黑树后最坏是 O(log n)，这是一种保险措施。阈值 8 来自统计：hashCode 分布良好时， 一个桶出现 8 个节点的概率约为千万分之 0.6，正常情况几乎不会树化。不一开始就用红黑树，是因为 TreeNode 的大小约为普通 Node 的两倍，维护平衡也有成本，节点少时链表更快、更省内存。退化阈值取 6 而不是 8，是为了在两者之间留出缓冲，避免节点数在临界值附近反复增删时，在链表和树之间频繁转换。此 外，数组长度小于 64 时优先扩容而不是树化，因为此时冲突多半是桶太少导致的。

**考察点：** 能否讲出树化的目的、两个条件和数字背后的权衡，而不仅仅是背出 8 和 6。

**Q9. 为什么重写 equals 必须重写 hashCode？两个对象 hashCode 相同，equals 一定为 true 吗？** **参考答案：** 契约规定：equals 为 true 的两个对象，hashCode 必须相等。HashMap、HashSet 查找时先用 hashCode 定位桶，再在桶内用 equals 比较。如果只重写 equals，两个“相等”的对象使用 Object 的默认 hashCode，几乎必然落在不同的桶，equals 根本不会被调用，结果是 HashSet 去重失效、HashMap 放进 去取不出来。反过来，hashCode 相同 equals 不一定为 true，这就是哈希冲突，是允许的，只是会影响性 能。写法上：两个方法使用同一组不可变字段，用 `Objects.equals` 和 `Objects.hash` ，参数类型必须是 Object 并加 `@Override` ；值对象优先使用 record。

**考察点：** 是否理解契约与哈希表查找过程之间的因果关系；能否给出正确的写法与常见错误。

### 实践 Practical

**Q10. 如何在遍历 List 时安全地删除元素？ConcurrentModificationException 是怎么产生的？** **参考答案：** 首选 `list.removeIf(`条件) ，也可以显式使用 Iterator 并调用 `iterator.remove()` ，或倒序下标 循环。原理：ArrayList 维护结构修改计数 `modCount` ，迭代器创建时把它记为 `expectedModCount` ，每次 `next()` 都检查两者是否相等。在增强 for 循环（底层是迭代器）中直接调用 `list.remove()` ，会让 `modCount` 加 1 而迭代器不知情，下一次 `next()` 就抛出 CME； `iterator.remove()` 在删除后会同步 `expectedModCount` ，所以安全。还要注意：正序下标循环删除不会抛异常，但会漏删；删除倒数第二个元素 时也不会抛异常，说明 fail-fast 只是尽力而为的检测手段，不能依赖它。

**考察点：** 能否给出正确写法并讲清 modCount 机制；是否知道“不报错的错误写法”。

**Q11. HashMap 是线程安全的吗？多线程使用会有什么问题？如何解决？** **参考答案：** 不是。多个线程同时 put，可能同时判断某个桶为空而互相覆盖， `++size` 也不是原子操作，导致 数据丢失、size 不准确（本章实验中 4 个线程放入 40000 个 key，结果只剩约 2.5 万个）；并发扩容时可能 破坏内部结构；一边遍历一边修改还会抛 CME。JDK 7 由于扩容时采用头插法，并发扩容可能形成环形链 表，导致 get 死循环、CPU 100%；JDK 8 改为尾插法解决了死循环，但依然不安全。解决办法：多线程共

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

享的 Map 使用 ConcurrentHashMap（JDK 8 起使用 CAS 加上只锁单个桶的 synchronized，并发度 高）； `Collections.synchronizedMap` 和 Hashtable 也安全，但用一把锁锁住整个 Map，性能较差， Hashtable 属于遗留类，不推荐使用。

**考察点：** 是否知道具体会出什么问题（而不只是说“不安全”）；能否区分 JDK 7 与 JDK 8 的差异；能否给 出合适的替代方案。

**Q12. Arrays.asList 和 List.of 有哪些坑？** **参考答案：** `Arrays.asList` 返回 `Arrays` 的内部类，是原数组的固定大小视图：可以 `set` （会写回数组）， 但 `add` 、 `remove` 会抛 UnsupportedOperationException；修改原数组，列表也会跟着变；传入 `int[]` 等 基本类型数组时，得到的是只有一个元素的 `List<int[]>` 。 `List.of` 返回真正的不可变集合：任何修改都抛 UnsupportedOperationException；不允许 null，连 `contains(null)` 都会抛 NPE； `Set.of` 、 `Map.of` 遇 到重复元素或重复 key 会抛 IllegalArgumentException，并且迭代顺序在每次 JVM 启动时随机变化。需要 可变列表时，用 `new ArrayList<>(Arrays.asList(...))` 或 `new ArrayList<>(List.of(...))` 。 **考察点：** 是否在实际开发中踩过或了解这些坑；能否说出原因与正确用法。

### 场景 Scenario

**Q13. 支付回调接口需要防止同一个订单被重复处理，你会怎么设计？如果服务部署了多台机器呢？** **参考答案：** 单机、并且只需要在进程存活期间防重时，可以用一个线程安全的 Set 记录已处理的订单号，例 如 `ConcurrentHashMap.newKeySet()` ，判断与添加都是 O(1)，并用 `add` 的返回值原子地判断“是否第一 次”。但这种做法有三个问题：内存会随订单数增长，需要定期清理或设置容量上限；进程重启后记录丢失； 多台机器之间无法共享。

生产环境中应以数据库为准：订单状态机只允许 `PENDING_PAYMENT → PAID` ，用带条件的更新 `UPDATE orders` `SET status = 'PAID' WHERE order_no = ? AND status = 'PENDING_PAYMENT'` ，影响行数为 0 说明已经处理 过；也可以为回调流水号建立唯一索引。多实例下如果需要高性能的快速判重，可以在数据库前加一层 Redis （ ` SET key value NX EX  `秒数 ，一条命令完成“不存在才写入”并设置过期时间，第 44、45 章）。这类“同 一请求处理多次，结果与处理一次相同”的设计叫幂等，第 57 章详细讨论。

**考察点：** 能否从数据结构出发，进一步考虑内存、重启、多实例等工程问题；是否具备幂等意识。

**Q14. 线上出现“明明 put 进 HashMap 了，却 get 不到”，你会如何排查？** **参考答案：** 按“key 是否真的相等”逐项排查：1. key 的类是否同时正确重写了 equals 和 hashCode， equals 的参数是不是 Object（写成 `equals(Product)` 是重载，不会被 HashMap 调用）；2. key 放入之后 有没有被修改过参与 hashCode 计算的字段；3. 放入和查询时 key 的 **类型** 是否一致—— `Map<Long,` `String>` 用 `map.get(1)` 查询时，传入的是 Integer， `Integer.valueOf(1).equals(1L)` 为 false，结果是 null，而编译器不会报错，因为 `get` 的参数类型是 Object；4. 字符串 key 是否有大小写、首尾空格之类的 差异；5. 放入和查询的是不是同一个 Map 实例（例如返回了副本，或者不同实例各有一份缓存）；6. 是否有 多个线程并发读写 HashMap 导致数据丢失。排查时，打印或在调试器中查看两个 key 的 `getClass()` 、 `hashCode()` 和 `equals()` 结果，通常很快就能定位。

**考察点：** 是否有系统化的排查思路；是否知道 Long 与 Integer 混用这类隐蔽的陷阱。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

**Q15. 你需要为商品详情实现一个本地缓存，要求容量有限、优先淘汰最久未访问的数据，怎么实现？什么时** **候应该换成 Redis？**

**参考答案：** 用 LinkedHashMap 实现 LRU：构造时传入 `accessOrder = true` ，让每次 get、put 都把条目 移到链表尾部；重写 `removeEldestEntry` ，在 `size() > capacity` 时返回 true，插入后自动删除链表头部最 久未访问的条目（练习 9-12）。LinkedHashMap 不是线程安全的，在 Web 应用中至少要用锁保护；生产 环境更推荐成熟的本地缓存库 Caffeine，它支持并发、过期时间和更优秀的淘汰算法。当出现以下情况时应 使用 Redis 这类分布式缓存：服务部署多个实例、需要各实例看到一致的数据；缓存数据量大到不适合放在 JVM 堆中；希望应用重启后缓存仍然存在。常见做法是本地缓存与 Redis 组成多级缓存（第 45 章）。 **考察点：** 是否会用 JDK 自带的结构实现 LRU；是否了解本地缓存的局限，能否做出合理的技术选型。

### 9.17 本章小结

1. **为什么需要集合**：数组长度固定、只有下标读写；集合框架用“接口 + 实现类 + 工具类”提供了自动扩 容、查找、去重、排序、按键查找等能力。变量、参数和返回值声明为接口（ `List` 、 `Set` 、 `Map` ），右边 再选择具体实现。
2. **时间复杂度**：Big-O 描述操作次数随数据量增长的趋势。O(1) 与 O(n)、O(n) 与 O(n²) 的差距会随数据量 放大成几百、几千倍。后端最常用、最有效的优化之一，就是用 HashSet / HashMap 把循环中的查找从 O(n) 降到 O(1)。
3. **List**：ArrayList 是动态数组，随机访问 O(1)，默认容量 10，按 1.5 倍扩容，尾部追加均摊 O(1)； LinkedList 是双向链表，按下标访问 O(n)。由于定位成本、内存开销和 CPU 缓存的影响，实际开发几乎 总是选择 ArrayList，队列和栈用 ArrayDeque。
4. **遍历与修改**：增强 for 循环背后是迭代器。在遍历中直接修改集合，会因为 `modCount` 与 `expectedModCount` 不一致而抛出 ConcurrentModificationException；删除元素用 `removeIf` 或 `Iterator.remove()` 。fail-fast 只用于发现 Bug，不保证线程安全。
5. **Set 与 Map**：HashSet / HashMap 无序、平均 O(1)；LinkedHashSet / LinkedHashMap 保持插入顺 序（LinkedHashMap 还可以按访问顺序实现 LRU）；TreeSet / TreeMap 基于红黑树，有序、O(log n)，支持 floor、ceiling 等区间查找，但默认不允许 null key。计数用 `merge` ，分组用 `computeIfAbsent` ，遍历 Map 优先用 `entrySet` 。
6. **equals 与 hashCode 契约**：equals 相等则 hashCode 必须相等。只重写 equals 会导致 HashSet 去重 失效、HashMap 取不到值；作为 key 的对象必须不可变；值对象优先用 record，实体按 id 判断相等， 集合中优先存放 id。
7. **HashMap 原理**：数组 + 链表 + 红黑树。put 时先用 `h ^ (h >>> 16)` 扰动，再用 `(n - 1) & hash` 定位 桶；容量必须是 2 的幂；链表已有 8 个节点再插入、且数组长度不小于 64 时才树化，否则先扩容； `size` 超过“容量 × 0.75”时扩容为 2 倍，节点按 `hash & oldCap` 拆分为高低两条链。HashMap 允许 一个 null key，但不是线程安全的，多线程使用 ConcurrentHashMap。
8. **队列与排序**：ArrayDeque 兼任队列和栈，PriorityQueue 每次取出最小元素。Comparable 定义自然顺 序，Comparator 通过 `comparing` 、 `thenComparing` 、 `reversed` 、 `nullsLast` 灵活组合；不要用减法写比 较器，排序要有兜底字段。
9. **不可变集合**： `Arrays.asList` 是固定大小的数组视图； `List.of` 等是真正的不可变集合，并且不允许 null； `Collections.unmodifiableList` 是只读视图， `List.copyOf` 是不可变快照。不要把内部可变集合直

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

接暴露给外部。

10. **后端实战**：用“收集 id → 批量查询 → 建立 `Map<Long, Product>` 查找表 → 组装”消除循环查询；接口 返回 List、永不返回 null、必要时分页；HashMap 做本地缓存会遇到线程安全、容量、过期和多实例一 致性问题，这些正是后续 ConcurrentHashMap、Caffeine 和 Redis 要解决的。

**知识连接** **本章知识的后续应用**

- 第 10 章 泛型：读懂 `List<? extends Product>` 、 `Map<K, V>` 、 `Comparator<? super T>` 等签名，并 实现通用的 `InMemoryRepository<T, ID>` 。
- 第 12 章 Stream：用 `groupingBy` 、 `toMap` 、 `sorted` 、 `Collectors.counting` 重写本章的分组、查 找表、计数与排序代码。
- 第 13 章 Optional：把迷你项目中“查不到返回 null”的 `findById` 改为返回 `Optional<Product>` 。
- 第 16 章 并发：ConcurrentHashMap 的 CAS 与按桶加锁、CopyOnWriteArrayList、 BlockingQueue 与线程池。
- 第 22 章 索引：对比哈希表、红黑树与 B+ 树，理解 MySQL 为什么选择 B+ 树。
- 第 24、38 章：用本章的 Map 查找表思想解决 N+1 查询。
- 第 44、45 章 Redis：String、Hash、List、Set、ZSet 与本章的数据结构一一对应；本地缓存与分 布式缓存的取舍。

### 9.18 掌握检查清单（Mastery Checklist）

我能根据“是否有序、是否允许重复、是否按 key 查找、是否需要排序”为一个业务场景选出合适的集合 接口和实现类，并说明理由。

我能写出 ArrayList、LinkedList、HashMap、TreeMap、HashSet 常用操作的时间复杂度，并估算一段 双重循环代码在 10 万条数据时的大致耗时。

我能画出 ArrayList 和 LinkedList 的内存结构，解释 ArrayList 的扩容过程（0 → 10 → 15 → 22……），并说清楚为什么实际开发几乎总用 ArrayList。

我能写出在遍历中安全删除元素的三种写法，并用 modCount 机制解释 ConcurrentModificationException 为什么会出现、为什么删除倒数第二个元素时不会出现。

我能熟练使用 `getOrDefault` 、 `putIfAbsent` 、 `merge` 、 `computeIfAbsent` 完成计数、分组和查找表构 建，并知道 `putIfAbsent` 与 `computeIfAbsent` 的区别。

我能为一个类正确重写 equals 和 hashCode，并能当场演示“只重写 equals”和“修改了 key 的字 段”分别会导致什么后果。

我能不看资料画出 HashMap 的桶结构，完整讲出 put 流程，并解释扰动函数、 `(n - 1) & hash` 、容量 为 2 的幂、树化的两个条件、0.75 负载因子和扩容拆分的原理。

我能说明 HashMap 为什么不是线程安全的、JDK 7 与 JDK 8 的区别，以及多线程场景应该换成什么。 我能用 Comparator 链写出“价格降序、同价按名称升序、销量为 null 排最后”这样的多条件排序，并

解释 `reversed()` 的作用范围。

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

我能说出 `Arrays.asList` 、 `List.of` 、 `Collections.unmodifiableList` 、 `List.copyOf` 的区别，遇到 UnsupportedOperationException 时能迅速定位原因。

我能用 `Map<Long, Product>` 查找表把“循环中逐个查询”改写为“一次批量查询 + 内存组装”，并能说 出用 HashMap 做本地缓存的四个局限。

### 9.19 练习答案与解析

**练习 9-1 解答**　（1）长度：数组创建后长度固定，放满后只能手动创建新数组并复制；ArrayList 会自动扩 容（默认容量 10，之后按 1.5 倍增长）。（2）元素类型：数组可以直接存放基本类型（如 `int[]` ）； ArrayList 只能存放对象，基本类型会被自动装箱成包装类，每个元素都是一个对象，内存开销更大，而且元 素可能为 null。（3）功能：数组只有下标读写和 `length` ；ArrayList 提供 `add` 、 `remove` 、 `contains` 、 `indexOf` 、 `sort` 、 `subList` 等方法，并且实现了 List 接口，可以与迭代器、Collections 工具类、Stream 配 合使用。

仍然适合使用数组的场景：元素个数固定、数据量大且是基本类型、对性能和内存敏感，例如统计一天 24 小 时每小时的订单数 `int[24]` 、图片像素数据；API 本身使用数组，例如 `main(String[] args)` 、可变参数、 `String.split` 的返回值；实现底层数据结构时，ArrayList、HashMap、ArrayDeque 的内部都是数组。 **练习 9-2 解答**　（1）O(1)；（2）均摊 O(1)，发生扩容的那一次是 O(n)；（3）O(n)，需要把所有元素后 移一位；（4）O(n)，需要从头或尾逐个节点走过去；（5）O(1)；（6）平均 O(1)；（7）O(log n)；（8） O(n)，需要逐个调用 equals 比较；（9）平均 O(1)。

JDK 8 以后，链表过长时会转为红黑树，树化桶中的查找是 O(log n)，所以通常说 HashMap.get 的最坏复 杂度是 O(log n)；JDK 7 及以前没有树化，最坏是 O(n)。进阶细节：严格地说，红黑树要靠 hash 值或 `compareTo` 区分 key，如果大量冲突的 key hash 完全相同又没有实现 Comparable，树中查找仍可能退化为 逐个比较。

**练习 9-3 解答**　快速失败是指：迭代器在遍历过程中一旦发现集合被迭代器以外的方式做了结构修改，就立 即抛出 ConcurrentModificationException，而不是带着不一致的状态继续运行。实现方式是集合维护 `modCount` ，迭代器创建时记下 `expectedModCount` ，每次 `next()` 都比较两者。

不能依靠它保证多线程正确性，原因有三：第一，检查只发生在 `next()` 等少数时刻，两次检查之间其他线程 的修改不会被立刻发现；第二， `modCount` 不是 volatile 变量，一个线程的修改不保证能被另一个线程及时看 到，所以可能根本检测不到；第三，即使检测到，异常也是在数据已经被破坏之后才抛出的，就像本章 HashMapRaceDemo 中 HashMap 丢失了上万条数据却没有任何异常。因此 JDK 文档明确说明 fail-fast 只 能用来发现 Bug。多线程场景应使用并发集合（ConcurrentHashMap、CopyOnWriteArrayList）或显式加 锁。

**练习 9-4 解答**　HashSet 用 `hashCode` 加 `equals` 判断重复。BigDecimal 的 `equals` 同时比较数值和精度 （scale）， `2.0` 的 scale 是 1， `2.00` 的 scale 是 2，所以 equals 为 false，hashCode 也不同，被当作两 个元素。TreeSet 用 `compareTo` 判断重复，BigDecimal 的 `compareTo` 只比较数值大小， `2.0` 与 `2.00` 比较 结果为 0，被当作同一个元素。

启示：第一，使用集合之前要清楚它依靠哪种“相等”来判重——哈希类集合看 equals，树形集合看比较结 果；第二，BigDecimal 的自然顺序与 equals 不一致，用金额作为 Set 元素或 Map 的 key 时，应当先统一

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

精度（例如 `setScale(2, RoundingMode.HALF_UP)` ），或者明确使用 TreeSet / TreeMap；第三，自己实现 Comparable 时，应尽量让 compareTo 与 equals 保持一致。

**练习 9-5 解答**　负载因子为 0.5 时， `threshold` 只有容量的一半：同样多的数据需要两倍的桶，内存占用更 大，扩容更频繁；冲突减少，链表更短，get 和 put 略快；由于遍历 HashMap 的耗时与“容量 + 元素个 数”成正比，遍历反而会变慢。负载因子为 1.0 时，扩容次数更少、内存更省，但冲突更多、链表更长，get 和 put 变慢。

绝大多数情况下保持默认的 0.75 即可。只有在经过压测确认的特殊场景才考虑修改：例如数据量极大、内存 非常紧张而查询不频繁时可以适当调高；查询是绝对热点、内存充足时可以适当调低。比修改负载因子更常 用、也更有效的手段，是根据预计数据量预设容量，例如 `HashMap.newHashMap(n)` 。

**练习 9-6 解答**　运行结果：

删除`  A `：抛出`  ConcurrentModificationException `，`list = [B, C]` 删除`  B `：正常结束，`list = [A, C]`

删除`  C `：抛出`  ConcurrentModificationException `，`list = [A, B]`

解释（ `hasNext()` 只判断 `cursor != size` ， `next()` 才检查 modCount）：

- 删除 A：返回 A 之后 `cursor = 1` ；删除后 `size = 2` 、 `modCount` 加 1； `hasNext()` 判断 1 不等于 2，返 回 true；下一次 `next()` 检查发现 modCount 不一致，抛出 CME。此时元素其实已经被删除了。
- 删除 B：返回 B 之后 `cursor = 2` ；删除后 `size = 2` ； `hasNext()` 判断 2 等于 2，返回 false，循环正常 结束。没有异常，但最后一个元素 C 根本没有被检查——如果 C 也满足删除条件，就会被漏删。
- 删除 C：返回 C 之后 `cursor = 3` ；删除后 `size = 2` ； `hasNext()` 判断 3 不等于 2，返回 true（虽然已 经没有元素了）； `next()` 检查发现 modCount 不一致，抛出 CME。

结论：在增强 for 循环中修改集合，结果取决于被删元素的位置，有时报错，有时静默出错，所以绝对不能这 样写，应当使用 `removeIf` 。

**练习 9-7 解答**　运行结果：

```
null1
212
101
-1 false
{a=12, b=10, c=1}
```

逐行解释：第 1 行 `put` 新 key，返回 null；第 2 行 key 已存在，覆盖为 2，返回旧值 1；第 3 行 `putIfAbsent` 发现 key 已存在，不做修改，返回当前值 2；第 4 行 `merge` 发现 key 已存在，用 `Integer::sum` 计算 2 + 10 = 12 并存入，返回 **新值** 12；第 5 行 `merge` 发现 key 不存在，直接放入 10，返 回 10；第 6 行 `computeIfAbsent` 发现 "c" 不存在，计算 `"c".length()` 得到 1 并放入，返回 1；第 7 行 `getOrDefault` 返回默认值 -1，但它 **不会** 把 key 放进 Map，所以 `containsKey("d")` 为 false；最后打印整 个 Map。注意 HashMap 不保证顺序，这里输出恰好是 a、b、c，是因为单字符字符串的哈希值就是字符编 码 97、98、99，分别落在 1、2、3 号桶。

**练习 9-8 解答**　运行结果：

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

\[A, B, z\] \[A, B, z\] 4 3

\[7\]

Arrays.asList(arr) 返回的是原数组的视图，两者共享同一块数据：修改 arr\[0\] ，列表中也能看到；通过 list.set(1, "B") 修改列表，也会写回数组。 copy 是复制出来的独立 ArrayList，可以 add ，大小变为 4， 而原来的 list 仍然是 3（它本身也不支持 add ）。最后一部分： nums.remove(1) 的实参是 int，按下标删 除了 6，得到 \[5, 7\] ； nums.remove(Integer.valueOf(5)) 按对象删除了 5，得到 \[7\] 。 **练习 9-9 解答**　运行结果：

图书 89 MySQL 必知必会 图书 59 Redis 实战

数码 299 耳机 数码 299 音箱

数码 99 鼠标

排序规则依次是：先按分类的自然顺序（字符串按 Unicode 比较，“图”是 U+56FE，小于“数”的 U+6570，所以图书在前）；分类相同时按价格降序—— thenComparing(Item::price, Comparator.reverseOrder()) 的第二个参数只反转价格这一项，不影响其他规则；价格也相同时按名称升序 （“耳”U+8033 小于“音”U+97F3，所以耳机在音箱前）。

### 练习 9-10 解答　思路：先规范化（ strip 去空格、 toLowerCase 统一大小写），再用 merge 计数，最后把

### entrySet 复制到 List 中排序并截取前 n 个。

**KeywordTopN.java** **Java**

import java.util.ArrayList;

| import |  java.util.HashMap; |  |  |
| --- | --- | --- | --- |
| import |  java.util.List; |  |  |
| import |  java.util.Map; |  |  |
| public | class KeywordTopN { |  |  |
| static |  List\<Map.Entry\<String, Integer\>\> topN(String\[\] keywords,  |  | int n) { |
|  | Map\<String, Integer\> counter =  | new | HashMap\<\>(); |

 for (String k : keywords) { counter.merge(k.strip().toLowerCase(), 1, Integer::sum);

 } List\<Map.Entry\<String, Integer\>\> entries = new ArrayList\<\>(counter.entrySet()); entries.sort(Map.Entry.\<String, Integer\>comparingByValue().reversed()

 .thenComparing(Map.Entry.comparingByKey())); return entries.subList(0, Math.min(n, entries.size()));

 }

 public static void main(String\[\] args) { String\[\] keywords = {"iPhone", "耳机", "iphone ", "键盘", "耳机", "IPHONE",

 "鼠标", "键盘", "显示器"}; System.out.println(topN(keywords, 3));

 } }

### 运行结果：

\[iphone=3, 耳机=2, 键盘=2\]

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

要点：计数是 O(n)，排序是 O(k log k)（k 为不同关键词的个数）。 Map.Entry.\<String, Integer\>comparingByValue() 中尖括号里的类型实参不能省略：它后面紧跟着 .reversed() ，结果并不直接 赋给变量或传给方法，编译器没有“目标类型”可用，推断不出 Entry 的类型（类型推断与这种显式写法见 第 10 章 10.3.2 节）。“耳机”和“键盘”都是 2 次，按字典序“耳机”在前。 Math.min 避免不足 n 个词 时 subList 越界； subList 返回的是视图，如果要作为接口返回值，最好再用 List.copyOf 复制一份。数据 量极大而 n 很小时，还可以用容量为 n 的 PriorityQueue（小顶堆）把排序部分降到 O(k log n)。 **练习 9-11 解答**　思路：遍历时对每个价格计算“还差多少”，在 HashMap 中 O(1) 查找这个差值是否出现 过；没有出现过，就把当前价格和下标记下来。

**TwoSum.java** **Java**

import java.util.Arrays; import java.util.HashMap;

import java.util.Map;

public class TwoSum { _/\*\* 返回两件商品的下标，使它们的价格之和恰好等于 target；找不到返回空数组 \*/_

 static int\[\] findPair(int\[\] prices, int target) { Map\<Integer, Integer\> seen = new HashMap\<\>(); _// 价格 -\> 下标_

 for (int i = 0; i \< prices.length; i++) { Integer j = seen.get(target - prices\[i\]); _// 需要的“另一半”出现过吗？_

 if (j != null) { return new int\[\]{j, i};

 } seen.put(prices\[i\], i);

 }

|  | return |  | new |  | int\[ | 0\]; |
| --- | --- | --- | --- | --- | --- | --- |
|  } |  |  |  |  |  |  |
| public |  | static |  |  | void | main(String\[\] args) { |

 int\[\] prices = {120, 45, 300, 80, 55, 210}; System.out.println(Arrays.toString(findPair(prices, 100))); _// 45 + 55_

 System.out.println(Arrays.toString(findPair(prices, 1000))); _// 不存在_ }

}

### 运行结果：

\[1, 4\] \[\]

### 先查找、后放入，保证一件商品不会和自己配对（例如 target 为 100、某件商品价格为 50 时）。时间复杂 度 O(n)，空间复杂度 O(n)；暴力双重循环是 O(n²)。这是“用空间换时间”的典型例子，也是面试中检验 HashMap 运用能力的经典题。找不到时返回空数组而不是 null，调用方无需判空。

**练习 9-12 解答**　思路：LinkedHashMap 的三参数构造器 LinkedHashMap(初始容量, 负载因子, accessOrder) 中， accessOrder 为 true 时，每次 get 或 put 已有的 key 都会把该条目移到链表尾部，链 表头部就是最久未访问的条目；每次插入新条目后，LinkedHashMap 会调用 removeEldestEntry ，返回 true 就删除头部条目。

**RecentViewCache.java** **Java**

import java.util.LinkedHashMap; import java.util.Map;

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

_/\*\* 最近浏览商品：最多保留 capacity 个，超出时淘汰“最久没被访问”的 \*/_ public class RecentViewCache\<K, V\> extends LinkedHashMap\<K, V\> { private final int capacity;

 public RecentViewCache(int capacity) { super(16, 0.75f, true); _// 第三个参数 true：按访问顺序排列_ this.capacity = capacity;

 }

 @Override protected boolean removeEldestEntry(Map.Entry\<K, V\> eldest) { return size() \> capacity; _// 每次插入后调用，返回 true 就删除最老的条目_ }

 public static void main(String\[\] args) { RecentViewCache\<Long, String\> cache = new RecentViewCache\<\>(3); cache.put(1L, "iPhone 15");

 cache.put(2L, "AirPods");

|  cache.put(3L, "MacBook Air" |  | ); |  |  |
| --- | --- | --- | --- | --- |
|  System.out.println("初始 |  |  | ：" + cache); |  |
|  cache.get(1L);  |  |  | _// 访问 1，它变成“最近使用”_ |  |
|  System.out.println("访问 |  1  | 后 | ：" + cache); |  |
|  cache.put(4L, "Kindle" |  | );  | _// 超出容量，淘汰最久未访问的 2_ |  |
|  System.out.println("放入 |  4  | 后 | ：" + cache); |  |

 } }

### 运行结果：

初始 ：{1=iPhone 15, 2=AirPods, 3=MacBook Air} 访问 1 后 ：{2=AirPods, 3=MacBook Air, 1=iPhone 15}

放入 4 后 ：{3=MacBook Air, 1=iPhone 15, 4=Kindle}

这里使用继承，是因为 removeEldestEntry 是 LinkedHashMap 专门为子类设计的扩展点（protected 方 法）。如果不希望把 Map 的全部方法暴露给使用者，也可以按第 8 章“组合优于继承”的思路，把一个 LinkedHashMap 作为私有字段，只对外提供 get 、 put 两个方法。注意它不是线程安全的，生产环境推荐 使用 Caffeine 等成熟的缓存库。

### 练习 9-13 解答　思路：用 TreeMap 让结果按用户 id 有序，用 merge 加 BigDecimal::add 累加金额；排

### 行则把 entrySet 复制到 List，按 value 降序排序。

**UserSpending.java** **Java**

import java.math.BigDecimal; import java.util.ArrayList;

import java.util.List; import java.util.Map;

import java.util.TreeMap;

public class UserSpending { record Order(String orderNo, Long userId, BigDecimal totalAmount) { }

 public static void main(String\[\] args) { List\<Order\> orders = List.of(

 new Order("MM001", 8L, new BigDecimal("199.90")), new Order("MM002", 3L, new BigDecimal("599.00")), new Order("MM003", 8L, new BigDecimal("2088.10")), new Order("MM004", 5L, new BigDecimal("1299.00")), new Order("MM005", 3L, new BigDecimal("20.00")));

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

 Map\<Long, BigDecimal\> totals = new TreeMap\<\>(); _// 按 userId 有序_ for (Order o : orders) {

 totals.merge(o.userId(), o.totalAmount(), BigDecimal::add); }

 System.out.println("按用户 id：" + totals);

 List\<Map.Entry\<Long, BigDecimal\>\> ranking = new ArrayList\<\>(totals.entrySet()); ranking.sort(Map.Entry.\<Long, BigDecimal\>comparingByValue().reversed());

 System.out.println("消费排行：" + ranking); }

}

### 运行结果：

按用户 id：{3=619.00, 5=1299.00, 8=2288.00} 消费排行：\[8=2288.00, 5=1299.00, 3=619.00\]

### 金额必须使用 BigDecimal， BigDecimal::add 作为合并函数；如果用 double 累加，就会遇到 0.1 + 0.2

### 得到 0.30000000000000004 这类精度误差（第 6 章）。BigDecimal 实现了 Comparable，可以直接用 comparingByValue() 排序。真实项目中这类统计应由 SQL 的 GROUP BY 完成（第 20 章），内存计算适合数 据已经在内存中的场景。

### 练习 9-14 解答　排查过程：输出中残留的是“旧款充电线”，它紧跟在“旧款耳机”之后。逐步推演： i = 1 时删除“旧款耳机”，后面的元素整体前移，“旧款充电线”来到下标 1；循环 i++ 变为 2，检查的是 “键盘”，“旧款充电线”被跳过。

### 根本原因：正序下标循环中删除元素，被删元素之后的那个元素会被跳过。连续出现两个需要删除的元素时， 第二个必然漏删。

### 修复：

**Java**

static void removeOffSale(List\<CartItem\> items) { items.removeIf(item -\> !item.onSale());

}

### 修复后运行结果：

\[CartItem\[name=手机, onSale=true\], CartItem\[name=键盘, onSale=true\]\]

### 也可以使用倒序下标循环或 Iterator.remove() 。预防：遍历中删除元素一律使用 removeIf ；编写测试数据

### 时，特意构造“连续两个需要删除的元素”以及“需要删除的元素在末尾”这类边界情况。

**练习 9-15 解答**　**根本原因**： public boolean equals(Product other) 的参数类型是 Product ，它是对 Object.equals(Object) 的 **重载（overload）**，而不是 **重写（override）**。HashSet 内部调用的是 equals(Object) ，执行的仍然是 Object 的默认实现（比较引用）。两个对象的 hashCode 相同、落在同一 个桶里，但 equals 返回 false，于是被当作两个不同的元素， contains 也返回 false。 **修复**：

**Java**

@Override public boolean equals(Object o) {

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架 `if` (`this == o) {`

```
        return true;    }
    return o instanceof Product other && id.equals(other.id);}
```

修复后运行结果：

收藏数量：`1` 已收藏`  1001  `吗？`true`

**预防**：重写方法时一定加上 `@Override` 。如果在原来的 `equals(Product other)` 上加 `@Override` ，编译器会 立刻报错： 方法不会覆盖或实现超类型的方法 （英文环境下为 `method does not override or implement a` `method from a supertype` ），问题在编译期就暴露了。

**练习 9-16 解答**　**根本原因**：TreeSet 用比较器的结果判断元素是否重复。比较器只比较价格，“鼠标”和 “鼠标垫”都是 99.00 元，比较结果为 0，TreeSet 认为它们是同一个元素，后加入的“鼠标垫”被丢弃 （ `add` 返回 false，但代码没有检查返回值）。

**修复**：让比较器能够区分所有不同的商品，在价格之后用 id 兜底：

**Java**

```
Set<Product> board = new TreeSet<>(Comparator.comparing(Product::price)        .thenComparing(Product::id));
```

修复后运行结果：

上架`  4  `件，展示`  4  `件： 鼠标`  99.00 `

 鼠标垫`  99.00 ` 键盘`  199.00 `

 耳机`  299.00 `

另一种做法是用 ArrayList 存放商品，再调用 `list.sort(...)` ，排序就不会影响元素的去留。**预防**：给 TreeSet / TreeMap 写比较器时，问自己一句“两个不同的元素有没有可能比较结果为 0”； `add` 的返回值 包含有用的信息，不要随手丢弃。

**练习 9-17 解答**　**根本原因**： `favoriteIds.remove(productId)` 的实参是 int，编译器优先匹配不需要装箱的 `remove(int index)` ，于是把 1002 当作 **下标**，列表只有 3 个元素，抛出 IndexOutOfBoundsException。 异常信息“Index 1002 out of bounds for length 3”已经给出了提示：1002 被当成了下标。 **修复**：明确传入对象， `favoriteIds.remove(Integer.valueOf(productId));` ，修复后运行结果为 `[1001,` `1003]` 。

**更好的设计**：收藏夹既要去重，又要频繁判断和删除，更适合用 `Set` 存放（例如保持收藏顺序的 `LinkedHashSet<Long>` ）： `remove` 是 O(1)，也不存在下标与对象的歧义。另外，本书约定 id 使用 `Long` ：对 `List<Long>` 调用 `remove(1002L)` 时，long 不能自动转换为 int，编译器会把它装箱为 Long 并调用 `remove(Object)` ，结果同样是 `[1001, 1003]` 。

**练习 9-18 解答**　参考观察记录：第 1 次 put 进入 `putVal` 时， `table` 为 null，于是调用 `resize()` ；由于 使用无参构造器，旧容量和旧阈值都是 0， `resize` 走默认分支，创建长度为 16 的数组， `threshold` 设为 16 × 0.75 = 12。第 2 到第 12 次 put 只是往桶里放节点， `table` 长度和 `threshold` 都不变。第 13 次 put 插

Java 后端开发完整自学教材 · 第一卷（中） 第 9 章 集合框架

### 入节点后执行 `++size > threshold` ，即 13 \> 12，触发 `resize()` ：新容量为 32，新阈值由旧阈值左移一位 得到 24，原有节点按 `hash & 16` 拆分到新数组中。

### 调试技巧：

- IDEA 默认用“集合视图”展示 HashMap，只显示键值对。想看 `table` 、 `threshold` 等内部字段，可以

### 在 Variables 窗口中右键该变量，选择 View as → Object；

- HashMap 在 JVM 启动和类加载过程中被大量使用，直接在 `putVal` 上打断点，程序还没执行到你的代

### 码就会停下很多次。可以先在自己代码的 put 语句上打断点，到达后再启用 `putVal` 中的断点，或者给断 点设置条件，例如 `key instanceof String && ((String) key).startsWith("k")` （前提是你的 key 都以 k 开头）。

### 练习 9-19 解答　参考方案：

| **场景** | **选择** | **核心操作复杂度** | **理由** |
| --- | --- | --- | --- |
| 商品详情本地缓存 | `Map<Long, ProductResponse>` ，生产用ConcurrentHashMap 或 Caffeine | get / put 平均O(1) | 按 id 查找；多线程访问需线程安全；还需容量上限和过期 |
| 回调订单号去重 | `ConcurrentHashMap.newKeySet()` | add / contains平均 O(1) | `add` 返回值可原子判断“是否第一次”；最终以数据库状态为准 |
| 订单明细列表 | `List` ，用 ArrayList | 顺序遍历 O(n) | 有序、可重复，序列化为 JSON 数组；对外返回不可修改的列表 |
| 搜索词计数 | `Map<String, Integer>` ，HashMap 加 `merge` | 平均 O(1) | 典型计数模式；多线程时用ConcurrentHashMap 的 `merge` |
| 取最快超时的订单 | `PriorityQueue` ，按截止时间比较 | offer / pollO(log n) | 每次取最小值；数据量大时改用数据库按时间查询或延迟消息 |
| 接口权限校验 | `Set<String>` ，用 HashSet | `containsAll` 为O(m) | m 为接口要求的权限数，每个权限 O(1)判断 |

说明：第 2 个场景在多实例部署时，需要依赖数据库的条件更新或唯一索引、Redis 等共享存储（见面试题 Q13）；第 5 个场景中，订单超时取消在实际项目里常用定时任务扫描数据库，或使用消息队列的延迟消息 实现（第 46、47、57 章）。选型的关键是先想清楚核心操作是什么，再选择让这个操作最快、语义最贴切 的集合。

## Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

**PHASE 2 · JAVA CORE · JAVA 核心**

**第 10 章**

# 泛型

_Chapter 10 · Generics_

**本章学习目标**

- 解释泛型解决的问题：用代码演示没有泛型时强制转换导致的 ClassCastException，并说明泛型如 何把错误提前到编译期。
- 编写泛型类、泛型 record、泛型接口与泛型方法，正确使用类型参数命名约定、菱形语法与类型推 断。
- 使用有界类型参数（ `<T extends Number>` 、 `<T extends Comparable<? super T>>` ）表达“这个类型 必须具备某种能力”。
- 解释 `List<Integer>` 为什么不是 `List<Number>` ，并按 PECS 原则为方法参数选择 ? 、 `? extends T` 或 `? super T` 。
- 解释类型擦除的过程与限制（不能 `new T()` 、不能用基本类型、运行时拿不到类型实参），说清 Jackson `TypeReference` 与 Spring `ParameterizedTypeReference` 为什么能拿到完整的泛型类型。
- 识别 raw type 与 unchecked 警告造成的堆污染，独立排查“没有强转的那一行却抛出 ClassCastException”这类问题。
- 设计并实现 `PageResponse<T>` 、 `Repository<T, ID>` 、 `InMemoryRepository<T extends` `Identifiable<ID>, ID>` 与 `Converter<S, T>` ，并能逐段读懂 Spring、MyBatis 中的泛型签名。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 6 章包装类与自动装箱（泛型的类型实参只能是引用类型）；第 8 章继承、多态、接 口、匿名内部类与 record；第 9 章集合框架（ `List<String>` 、 `Map<Long, Product>` 、 `Comparator` ）。
- **本章解决的问题**：怎样写出“只写一次、适用于多种类型、同时保持类型安全”的代码；怎样读懂框 架里那些带尖括号、问号和 extends 的方法签名。
- **后续应用**：第 12 章 Lambda 与 Stream 中的 `Function<? super T, ? extends R>` ；第 13 章 `Optional<T>` ；第 14 章用反射读取泛型信息；第 16 章 `CompletableFuture<T>` 、 `ThreadLocal<T>` ； 第 27、31、35 章 `ResponseEntity<T>` 、统一响应与分页；第 33、38 章 MyBatis 的 `selectList` 、 `getMapper(Class<T>)` 与分页查询；第 44 章 `RedisTemplate<K, V>` ；第 57 章用 RestClient 调用外 部 API。

第 9 章你已经天天在写 `List<String>` 、 `Map<Long, Product>` ，当时我们说“尖括号里的类型告诉编译器这个 集合装什么，会用即可”。本章把这件事彻底讲清楚。泛型是 Java 后端代码里出现频率最高的语法之一：打 开任何一个 Spring Boot 项目，你都会看到 `ResponseEntity<PageResponse<ProductResponse>>` 、

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

### Repository\<Product, Long\> 、 Function\<? super T, ? extends R\> 这样的签名。看不懂它们，就只能照抄示 例；看懂了，你就能自己设计通用组件，也能在报错时迅速定位问题。

### 重要说明 如何运行本章示例

本章示例大多是单文件程序（没有 package 声明），保存为 ch10/类名.java 后，可以先执行 javac - encoding UTF-8 类名.java 再执行 java 类名 ，也可以直接执行 java 类名.java 。所有运行结果都来 自 JDK 21（Temurin 21.0.12）的真实运行。编译错误展示的是 javac 的英文原文，因为泛型的报错信 息用英文搜索最容易找到资料；在中文环境下，可以用 javac "-J-Duser.language=en" ... 得到同样的 英文输出（第 3 章）。在 Windows PowerShell 中这对引号不能省略：去掉引号，参数会在点号处被拆 成两段，javac 报 error: invalid flag: .language=en 。

### 10.1 为什么需要泛型：没有泛型时的强制转换与 ClassCastException

**MUST KNOW**

### 理解一样东西最好的办法，是看看没有它的时候会遇到什么麻烦。

## 10.1.1 没有泛型的年代：一切都是 Object

### Java 5（2004 年）之前，Java 没有泛型。那时的 List 只能“装 Object”：任何对象都能放进去，取出来 时统统是 Object ，要用之前必须自己强制转换回原来的类型。下面用今天的 JDK 重现当年的写法：

**ch10/RawListDemo.java** **Java**

import java.util.ArrayList; import java.util.List;

public class RawListDemo { public static void main(String\[\] args) {

 _// Java 5 之前的写法：没有尖括号，List 里装的都是 Object_ List productNames = new ArrayList();

 productNames.add("机械键盘"); productNames.add("无线鼠标");

 productNames.add(1001L); _// 手滑：把商品 id 也放了进去，编译器不阻止_

 for (int i = 0; i \< productNames.size(); i++) { String name = (String) productNames.get(i); _// 每次取出都要强制转换_

 System.out.println(i + ": " + name + "，" + name.length() + " 个字"); }

 } }

### 编译与运行结果：

Note: RawListDemo.java uses unchecked or unsafe operations. Note: Recompile with -Xlint:unchecked for details.

0: 机械键盘，4 个字 1: 无线鼠标，4 个字

Exception in thread "main" java.lang.ClassCastException: class java.lang.Long cannot be cast to class java.lang.String (java.lang.Long and java.lang.String are in module java.base of loader 'bootstrap')

at RawListDemo.main(RawListDemo.java:13)

| Java 后端开发完整自学教材 · 第一卷（中） |  | 第 10 章 泛型 |
| --- | --- | --- |
| 这段代码暴露了没有泛型时的三个问题： |  |  |
| 来“担保”。担保错了，就是 ClassCastException | 。 |  |

3. **错误在运行时才暴露，而且离犯错的地方很远**。放错数据的是第 10 行，爆炸的却是第 13 行。在真实项 目中，往集合里放数据的可能是模块 A，取数据的是模块 B，中间隔着缓存、消息队列和好几天时间，排 查起来非常痛苦。

## 10.1.2 用泛型改写：错误提前到编译期

### 把 List 换成 List\<String\> ，再试一次同样的“手滑”：

**ch10/GenericListDemo.java** **Java**

| import |  java.util.ArrayList; |  |  |
| --- | --- | --- | --- |
| import |  java.util.List; |  |  |
| public | class GenericListDemo { |  |  |
| public | static void main(String\[\] args) { |  |  |
|  | List\<String\> productNames =  | new | ArrayList\<\>(); _// 尖括号：这个 List 只放 String_ |

 productNames.add("机械键盘"); productNames.add("无线鼠标");

 productNames.add(1001L); _// 放错类型：编译直接失败_

 for (String name : productNames) { _// 取出来就是 String，不用强转_ System.out.println(name + "，" + name.length() + " 个字");

 } }

}

### 编译结果：

GenericListDemo.java:9: error: incompatible types: long cannot be converted to String productNames.add(1001L); // 放错类型：编译直接失败

 ^ Note: Some messages have been simplified; recompile with -Xdiags:verbose to get full output 1 error

### 中文环境下同一条错误显示为 错误: 不兼容的类型: long无法转换为String 。删掉第 9 行后，程序正常输出 机械键盘，4 个字 和 无线鼠标，4 个字 ，而且循环里再也不需要 (String) 强转。两种写法的差别可以用一 张图概括：

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

没有泛型：List 只认识 Object

add(1001L) 取出时强转 运行时抛出 编译通过 (String) list.get(i) ClassCastException

使用泛型：List＜String＞

编译失败 add(1001L) javac 检查类型实参

问题当场暴露

同样的错误，没有泛型时要等到程序运行、执行到那一行才暴露；有了泛型，在你按下编译键的那一刻就暴露

了。

### 10.1.3 泛型到底是什么

**泛型（Generics）** 是 Java 5 引入的“类型参数化”机制：定义类、接口或方法时，用一个占位符代表“某 种类型”，等到使用时再填入具体类型。编译器会根据填入的类型做检查，并自动完成类型转换。

**通俗理解** **方法参数让“值”可变，泛型让“类型”可变**

写方法时，你不会为 1 + 2、3 + 4 各写一个方法，而是写 `add(int a, int b)` ，让 a、b 在调用时才确

定。泛型做的是同样的事，只不过变化的不是“值”，而是“类型”： `List<E>` 中的 `E` 就是一个“类型 形参”，写 `List<String>` 时传入了“类型实参” String。

你也可以把参数化类型想象成贴了标签的收纳盒：贴着“只放 String”标签的盒子，放进 Long 会被管

理员（编译器）当场拒绝，取出来的东西也不用再验货。回到准确的定义：这个标签只在编译期由 javac 检查，运行时并不存在，10.7 节会解释这一点带来的种种后果。

本章会反复用到下面几个术语，先把它们对齐：

| **术语** | **英文** | **示例** | **含义** |
| --- | --- | --- | --- |
| 类型参数 | type parameter | `class Box<T>` 中的 `T` | 定义时的占位符，相当于“形参” |
| 类型实参 | type argument | `Box<String>` 中的 `String` | 使用时填入的具体类型，相当于“实参” |
| 参数化类型 | parameterized type | `Box<String>` 、 `List<Long>` | 填入类型实参之后得到的完整类型 |
| 原始类型 | raw type | `Box` 、 `List` | 不写类型实参，为兼容旧代码而保留（10.8 节） |
| 菱形语法 | diamond | `new ArrayList<>()` | 让编译器推断右侧的类型实参（Java 7） |

### 10.1.4 泛型带来的三个好处

1. **类型安全**：类型错误在编译期被发现，而不是在线上被用户发现。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

2. **消除强制转换**： `for (String name : productNames)` 不需要强转。转换其实仍然存在，只是由编译器替你 插入，而且只要代码不触发 unchecked 警告，编译器插入的转换就不会出错（10.7 节会在字节码里看到 它，10.8 节会看到忽略警告的后果）。
3. **代码复用，签名即文档**：一个 `ArrayList` 类服务于所有元素类型；看到 `Map<Long, Product>` ，你立刻知 道 key 是商品 id、value 是商品，不需要翻注释。

**开发者思维** **为什么“编译期报错”比“运行时报错”好得多？** 一个 bug 被发现得越晚，代价越大：编译期发现，改一行代码只要几秒；测试阶段发现，要复现、定 位、重新部署；上线后才发现，可能已经影响了成千上万个用户，还要写事故报告。泛型的价值就在于 让编译器成为你“最便宜的测试员”，这与第 6 章 `requireNonNull` 体现的快速失败（Fail Fast）是同 一种思想。

但也要清楚它的边界：泛型只能检查**你的代码之间**的类型是否一致。从 HTTP 请求、数据库、JSON 文 件这些外部来源读进来的数据，编译器无法检查，仍然需要运行时的校验（第 34 章）和正确的反序列 化方式（10.7.5 节）。

## 10.2 泛型类： `Box<T>` 、 `ApiResult<T>` 与 `PageResponse<T>` MUST KNOW

### 10.2.1 从 ObjectBox 到 `Box<T>`

假设你要写一个“盒子”类，可以装一个商品名、一个库存数或者一个价格。不用泛型只有两条路：要么为每 种类型各写一个 `StringBox` 、 `IntegerBox` 、 `BigDecimalBox` ，代码几乎一模一样；要么写一个装 `Object` 的 盒子，取出时强转，又回到了 10.1.1 节的老问题：

**Java**

```
class ObjectBox {
    private Object value;
    public Object get() {        return value;
    }}
```

` String name = (String) objectBox.get();      `` //  `_又要靠程序员“担保”类型_

**泛型类（Generic Class）** 是带类型参数的类：在类名后面用尖括号声明类型参数，类体中就可以把它当作一 个普通类型来使用。

`ch10/BoxDemo.java` **Java** `import java.math.BigDecimal;`

```
public class BoxDemo {
    public static void main(String[] args) {
```

 `Box<String> nameBox = new` `Box<>(`"机械键盘"` );            ``// T = String` `Box<Integer> stockBox = new` ` Box<>(50);                  ``// T = Integer`_（_` 50  `_自动装箱）_ `Box<BigDecimal> priceBox = new` `Box<>(new` `BigDecimal`(`"299.00"));`

 ` String name = nameBox.get();                            `` //  `_取出就是_`  String `_，不用强转_ `         stockBox.set(stockBox.get() - 1);                       `` //  `_拆箱、减_`  1 `_、再装箱_

`         System.out.println(name +  `" 库存 "`  + stockBox.get() +  `"，单价 "`  + priceBox.get()); `

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 System.out.println(nameBox + " / " + stockBox + " / " + priceBox);

 Box\<String\> emptyBox = new Box\<\>(null); System.out.println("emptyBox 为空吗？" + emptyBox.isEmpty()); _// nameBox.set(100); // 编译错误：Box\<String\> 的 set 只接受 String_ }

}

_/\*\* 一个能装任意类型对象的盒子：T 是类型参数，使用时才确定具体类型 \*/_ class Box\<T\> {

 private T value;

 public Box(T value) { this.value = value;

 }

 public T get() { return value;

 }

 public void set(T value) { this.value = value;

 }

 public boolean isEmpty() { return value == null;

 }

 @Override public String toString() {

 return "Box\[" + value + "\]"; }

}

### 运行结果：

机械键盘 库存 49，单价 299.00 Box\[机械键盘\] / Box\[49\] / Box\[299.00\]

emptyBox 为空吗？true

### 逐行看这段代码：

- **class Box\<T\>** ：类名后的 \<T\> 声明了一个类型参数。在类体中， T 可以用作字段类型（ private T

### value ）、参数类型（ set(T value) ）和返回类型（ T get() ）。

- **Box\<String\> nameBox = new Box\<\>("机械键盘")** ：使用时提供类型实参 String 。右边的 \<\> 是菱形语 法，编译器从左边推断出它是 Box\<String\> 。
- **一个类，三种用法**： Box\<String\> 、 Box\<Integer\> 、 Box\<BigDecimal\> 共用同一份 Box 代码，编译器对

### 每一种分别做类型检查： nameBox.get() 的类型是 String， priceBox.get() 的类型是 BigDecimal。

- **类型实参只能是引用类型**：没有 Box\<int\> ，只能写 Box\<Integer\> 。 new Box\<\>(50) 中的 50 被自动装箱 成 Integer， stockBox.get() - 1 先拆箱再计算（第 6 章）。原因在 10.7 节揭晓。

### 把注释掉的最后一行恢复，编译器会拒绝：

BoxDemo.java:16: error: incompatible types: int cannot be converted to String nameBox.set(100); // 编译错误：Box\<String\> 的 set 只接受 String ^

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

Note: Some messages have been simplified; recompile with -Xdiags:verbose to get full output 1 error

### 常见错误 在静态成员中使用类的类型参数

### 错误写法：想给 Box 加一个“共享的默认值”：

| **ch10/StaticTypeVar.java** |  | **Java** |
| --- | --- | --- |
| public class StaticTypeVar\<T\> { |  |  |
| private static T defaultValue;  | _//_  | _静态字段属于类，不属于某个具体的 StaticTypeVar\<X\>_ |
| public static T getDefault() {  | _//_  | _静态方法同理_ |

 return defaultValue; }

}

### 后果：编译失败：

StaticTypeVar.java:2: error: non-static type variable T cannot be referenced from a static context private static T defaultValue; // 静态字段属于类，不属于某个具体的 StaticTypeVar\<X\> ^

StaticTypeVar.java:4: error: non-static type variable T cannot be referenced from a static context public static T getDefault() { // 静态方法同理

 ^ 2 errors

### 静态字段只有一份，被 StaticTypeVar\<String\> 、 StaticTypeVar\<Integer\> 等所有用法共享（第 7

### 章）。如果它的类型是 T，那这个 T 到底是 String 还是 Integer？无法回答，所以 Java 禁止在静态上 下文中使用类的类型参数。

### 正确写法：静态方法如果需要类型参数，就自己声明一个，写成 public static \<T\> T firstOrNull(List\<T\> list) ，这就是 10.3 节的泛型方法。

## 10.2.2 类型参数的命名约定

### 类型参数的名字可以随便起，但业界约定使用单个大写字母，一眼就能和真实的类名区分开：

| **名字** | **含义** | **常见出处** |
| --- | --- | --- |
| T | Type，任意类型 | Box\<T\> 、 Optional\<T\> 、 Comparable\<T\> |
| E | Element，集合元素 | List\<E\> 、 Set\<E\> |
| K 、 V | Key、Value | Map\<K, V\> 、 RedisTemplate\<K, V\> |
| R | Result，返回结果 | Function\<T, R\> |
| S 、 U | 第二、第三个类型 | Converter\<S, T\> 、 \<U\> Optional\<U\> map(...) |
| ID | 主键类型（多字母例外） | CrudRepository\<T, ID\> |

### ID 是多字母的例外：它比单个字母 I 更清楚，被 Spring Data 等框架广泛采用。千万不要用真实的类名作类

### 型参数名： class Box\<String\> 能够通过编译，此后类体中的 String 指的是类型参数，而不是 java.lang.String ，读代码的人会被彻底误导。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

## 10.2.3 多个类型参数与泛型 record

### 类型参数可以有多个，用逗号分隔。第 8 章学过的 record 也可以是泛型的，组件的类型可以使用类型参数：

**Java**

record Pair\<K, V\>(K key, V value) { }

Pair\<Long, BigDecimal\> price = new Pair\<\>(1001L, new BigDecimal("299.00")); Pair\<String, Integer\> stock = new Pair\<\>("机械键盘", 50);

Long id = price.key(); _// 访问器的返回类型跟随类型实参_ Integer left = stock.value();

### 开发者思维 Pair 这么方便，要不要到处用？

Pair 适合在一个方法内部临时“绑”两个值，JDK 也提供了现成的 Map.entry(k, v) 。但在接口返回 值、DTO 这类对外暴露的地方，应该定义有业务含义的 record： record PriceRange(BigDecimal min, BigDecimal max) 一眼能看懂；换成 Pair\<BigDecimal, BigDecimal\> ，读代码的人只能猜 key() 到底是 最低价还是最高价。**泛型解决的是“类型”的复用，不能代替“含义”的表达。**

## 10.2.4 后端实战：统一响应 ApiResult\<T\> 与分页 PageResponse\<T\>

### 后端接口的响应常常有一个固定的“外壳”加一块变化的“数据”。很多国内项目把每个接口都包装成 {code, message, data} ，其中 code 和 message 的类型固定，data 的类型随接口变化：查询商品返回一个 商品，查询列表返回一个列表，删除操作没有数据。这正是泛型类的用武之地：

**ch10/ApiResultDemo.java** **Java**

import java.math.BigDecimal; import java.util.List;

public class ApiResultDemo { _/\*\* 统一响应包装：code、message 的类型固定，data 的类型由 T 决定 \*/_

 record ApiResult\<T\>(int code, String message, T data) { static \<T\> ApiResult\<T\> success(T data) {

 return new ApiResult\<\>(0, "OK", data); }

 static \<T\> ApiResult\<T\> fail(int code, String message) { return new ApiResult\<\>(code, message, null);

 } }

 _/\*\* 分页响应的雏形（10.9 节完善）：items 的元素类型由 T 决定 \*/_ record PageResponse\<T\>(List\<T\> items, int page, int size, long total,

 int totalPages) { }

 record ProductResponse(Long id, String name, BigDecimal price) { }

 public static void main(String\[\] args) { var keyboard = new ProductResponse(1001L, "机械键盘", new BigDecimal("299.00")); var mouse = new ProductResponse(1002L, "无线鼠标", new BigDecimal("99.00"));

 ApiResult\<ProductResponse\> one = ApiResult.success(keyboard);

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型 ApiResult\<List\<ProductResponse\>\> many =

 ApiResult.success(List.of(keyboard, mouse)); ApiResult\<Void\> failed = ApiResult.fail(40401, "商品不存在：id=42");

 PageResponse\<ProductResponse\> page = new PageResponse\<\>(List.of(keyboard, mouse), 1, 2, 5, 3);

 System.out.println(one); System.out.println(many.data().size() + " 件，第一件是 " + many.data().get(0).name()); System.out.println(failed);

 System.out.println("第 " + page.page() + "/" + page.totalPages() + " 页，共 " + page.total() + " 条，本页 " + page.items().size() + " 条");

 } }

运行结果：

ApiResult\[code=0, message=OK, data=ProductResponse\[id=1001, name=机械键盘, price=299.00\]\] 2 件，第一件是 机械键盘

ApiResult\[code=40401, message=商品不存在：id=42, data=null\] 第 1/3 页，共 5 条，本页 2 条

几个值得注意的细节：

- **类型实参可以嵌套**： ApiResult\<List\<ProductResponse\>\> 读作“data 是一个 ProductResponse 列表的 统一响应”。从外往里读，每一层尖括号回答“里面装的是什么”。
- **ApiResult\<Void\>** ： Void 是 JDK 中代表关键字 void 的占位类（不能创建实例，也不参与自动装箱，不 属于第 6 章的 8 个包装类），它唯一合法的值是 null，用来表达“这个响应没有数据”。Spring 中的 ResponseEntity\<Void\> 也是这个意思（第 31 章返回 204 时会用到）。
- **static \<T\> ApiResult\<T\> success(T data)** ：静态方法不能使用 record 的 T（10.2.1 节的常见错误）， 所以它自己声明了一个 \<T\> 。这个 T 与 record 的 T 同名，却是全新的类型参数，每次调用时根据实参推 断： success(keyboard) 推断出 T = ProductResponse。JDK 中的 Optional.of 、 List.of 都是这种写 法，这就是下一节的泛型方法。
- **外壳固定，前端好处理**：Jackson 把 ApiResult\<ProductResponse\> 序列化成 {"code":0,"message":"OK","data":{...}} 。无论 data 是什么，外层结构都一样，前端可以统一处理。

**重要说明** **本书的响应格式选择** ApiResult\<T\> 这种“统一包装 + 总是返回 HTTP 200”的风格在国内项目中很常见。本书的 MiniMall 采用“HTTP 语义状态码 + 统一错误体 ErrorResponse ”的方式，成功时直接返回资源 DTO，分页时返 回 PageResponse\<T\> 。两种风格的优缺点在第 27 章和第 35 章详细比较。无论选择哪一种，泛型都是实 现它的基础。

**最佳实践** **设计泛型类的四条建议**

1. **只把真正会变化的部分泛型化**： ApiResult 中 code 和 message 的类型固定不变，只有 data 用 T。
2. **提供静态工厂方法**： ApiResult.success(data) 比 new ApiResult\<ProductResponse\>(0, "OK", data) 简洁，类型实参交给编译器推断。
3. **优先设计成不可变的**：用 record 或 final 字段。泛型对象常被到处传递和缓存，不可变就不必担心 被别人改掉（第 6 章 String 的不可变性也是同样的道理）。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

4. **只有一种用法时不要泛型化**：如果某个类永远只装 Product，就直接写 Product。泛型增加了阅读成 本，只有在出现第二种、第三种用法时，它才物有所值（10.10 节）。

### 10.3 泛型方法与类型推断 MUST KNOW

## 10.3.1 定义泛型方法

### 泛型方法（Generic Method） 是自己声明类型参数的方法。它的语法特征是：尖括号写在返回类型之前。

**Java**

| public static \<T\> T | firstOrNull(List\<T\> list) |  |
| --- | --- | --- |
| 中，这正是 Collections 、 | Arrays 这类工具类的写法： |  |
| **ch10/GenericMethodDemo.java** |  | **Java** |

import java.util.ArrayList; import java.util.Collections;

import java.util.List;

| public class GenericMethodDemo { |  |  |
| --- | --- | --- |
| _/\*\* 返回第一个元素；列表为_ |  _null_  | _或为空时返回 null \*/_ |
| static \<T\> T firstOrNull | (List\<T\> list) { |  |

 return (list == null \|\| list.isEmpty()) ? null : list.get(0); }

 _/\*\* 把一个大列表切成若干批，每批最多 size 个：批量插入、批量调用外部接口时常用 \*/_ static \<T\> List\<List\<T\>\> partition(List\<T\> list, int size) { if (size \<= 0) {

 throw new IllegalArgumentException("size 必须大于 0：" + size); }

 List\<List\<T\>\> batches = new ArrayList\<\>(); for (int start = 0; start \< list.size(); start += size) { int end = Math.min(start + size, list.size());

 batches.add(new ArrayList\<\>(list.subList(start, end))); }

 return batches; }

 public static void main(String\[\] args) { List\<String\> names = List.of("机械键盘", "无线鼠标");

 List\<Long\> ids = List.of(1001L, 1002L, 1003L, 1004L, 1005L);

 String firstName = firstOrNull(names); _// 根据实参推断 T = String_ Long firstId = firstOrNull(ids); _// 根据实参推断 T = Long_ Integer none = firstOrNull(new ArrayList\<Integer\>());

 System.out.println(firstName + " / " + firstId + " / " + none);

 List\<List\<Long\>\> batches = partition(ids, 2); _// T = Long_ System.out.println("分批结果：" + batches);

 List\<String\> empty = Collections.emptyList(); _// 根据赋值目标推断 T = String_ List\<Long\> emptyIds = Collections.\<Long\>emptyList(); _// 显式指定 T，很少需要_ System.out.println(empty.size() + " " + emptyIds.size());

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型 }

```
}
```

运行结果：

机械键盘`  / 1001 / null ` 分批结果：`[[1001, 1002], [1003, 1004], [1005]]`

```
0 0
```

- `firstOrNull` 每次调用都会重新确定 T：传入 `List<String>` 时 T 是 String，返回值可以直接赋给 String 变量；传入 `List<Long>` 时 T 是 Long。一个方法，类型安全地服务于所有元素类型。
- `partition` 是一个真实的后端工具方法：第 5 章讲过分批处理。向数据库批量插入 1 万条数据时，通常 分成每批几百到一千行（取决于每行的大小和 MySQL 的 `max_allowed_packet` ，第 38 章的示例每批 1000 行）；批量调用外部接口时，每批的大小则由对方接口的上限决定，例如第 27 章 MiniMall 的批量 查询一次最多 100 个 id。它的返回类型 `List<List<T>>` 读作“由 T 列表组成的列表”。
- `Collections.emptyList()` 没有任何参数，T 是从赋值目标 `List<String>` 推断出来的。

### 10.3.2 类型推断：编译器如何确定 T

**类型推断（Type Inference）** 指编译器根据上下文自动确定类型实参，让你不必到处手写尖括号。它的信息 来源主要有三个：

1. **方法实参**： `firstOrNull(names)` 中，names 的类型是 `List<String>` ，所以 T = String。
2. **目标类型**： `List<String> empty = Collections.emptyList();` 中，结果要赋给 `List<String>` ，所以 T = String。作为方法实参时同样适用：10.12 节会把 `new InMemoryRepository<>()` 直接传给构造器，菱形中 的类型实参由构造器的参数类型 `Repository<Product, Long>` 推断出来。
3. **菱形语法**： `new ArrayList<>()` 从左侧的声明类型推断类型实参。 极少数情况下推断不出来，或者推断结果不是你想要的，可以用 `Collections.<Long>emptyList()` 这种写法 显式指定，叫作**类型见证（type witness）**。日常代码中几乎用不到它，见到时认识即可。 需要类型见证的典型场景是**链式调用**。第 9 章写过 `Map.Entry.<String,`

`Integer>comparingByValue().reversed()` ，当时说尖括号不能省略。去掉它， `counts.sort(Map.Entry.comparingByValue().reversed())` （counts 是 `List<Map.Entry<String,` `Integer>>` ）会编译失败，报错 `Comparator<Entry<Object,V>> cannot be converted to Comparator<? super` `Entry<String,Integer>>` 。原因是目标类型只作用于整个表达式最后的结果： `comparingByValue()` 后面紧跟 着 `.reversed()` ，它的结果只是“调用 reversed 的那个对象”，编译器推断它的 K、V 时看不到 sort 需要 什么类型，于是 K 被推断成了 Object。不调用 reversed、直接写

`counts.sort(Map.Entry.comparingByValue())` 就能编译，因为这时它的结果直接作为 sort 的实参，目标类 型能传进来。

推断也有“推不对”的时候，下面两个坑在后端代码中都真实出现过：

`ch10/InferencePitfallDemo.java` **Java** `import java.util.ArrayList;`

```
import java.util.Arrays;import java.util.List;
public class InferencePitfallDemo {
    public static void main(String[] args) {
```

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 _// 坑 1：var 加菱形，编译器没有任何线索，只能推断为 ArrayList\<Object\>_ var tags = new ArrayList\<\>();

 tags.add("新品"); tags.add(5); _// 也能放进去：元素类型是 Object_ System.out.println("tags = " + tags);

 _// 坑 2：泛型参数不能是 int，于是 Arrays.asList 把整个 int\[\] 当成一个元素_ int\[\] stocks = {50, 3, 120};

 List\<int\[\]\> wrong = Arrays.asList(stocks); _// T 被推断为 int\[\]_ List\<Integer\> right = Arrays.asList(50, 3, 120);

 System.out.println("wrong.size() = " + wrong.size() + ", right.size() = " + right.size());

 } }

### 运行结果：

tags = \[新品, 5\] wrong.size() = 1, right.size() = 3

### 常见错误 var 与菱形语法一起用，类型退化成 Object

### 错误写法： var tags = new ArrayList\<\>();

### 后果： var 要从右边推断变量类型，菱形 \<\> 要从左边推断类型实参，两边都在等对方，编译器只好推

### 断成 ArrayList\<Object\> 。于是任何东西都能放进去，取出来又都是 Object，泛型的保护完全失效。练 习 10-13 就是这个错误引发的编译失败。

### 正确写法：二选一，在一边写清类型：

**Java**

var tags = new ArrayList\<String\>(); _// var + 显式类型实参_ List\<String\> tags2 = new ArrayList\<\>(); _// 声明类型 + 菱形（更常见）_

### 第二个坑的原因是： Arrays.asList(T... a) 的 T 只能是引用类型。 int\[\] 本身是一个对象，于是 T 被推断 为 int\[\] ，整个数组成了列表里唯一的元素， wrong.size() 是 1 而不是 3。数字数组要么一开始就声明成 Integer\[\] ，要么用第 12 章的 Arrays.stream(stocks).boxed() 转换。

## 10.3.3 泛型方法还是泛型类

### 同样是“通用”，什么时候把类型参数放在类上，什么时候放在方法上？判断标准是：这个类型属于对象的状 态，还是只与一次调用有关？

| **场景** | **选择** | **例子** |
| --- | --- | --- |
| 类型是对象状态的一部分，多个方法共用 | 泛型类、泛型接口 | Box\<T\> 的字段、 Repository\<T, ID\> 管理的实体 |
| 类型只与某一次调用有关 | 泛型方法 | firstOrNull 、 partition 、 Collections.max |
| 静态工厂方法 | 泛型方法（自己声明\<T\> ） | ApiResult.success 、 List.of 、 Optional.of |

### Collections 只是一个普通类，它的方法却几乎都是泛型方法： Collections 对象本身没有任何状态，它处 理的元素类型完全由每次调用传进来的集合决定。反过来， ArrayList\<E\> 中的 E 被 add 、 get 、 remove 等

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

几十个方法共同使用，必须放在类上。

## 10.4 泛型接口： Repository\<T, ID\> 与 Converter\<S, T\> MUST KNOW

### 10.4.1 定义泛型接口

接口同样可以带类型参数，写法与泛型类一致。后端代码中最重要的两个泛型接口，一个负责“存取数据”， 一个负责“转换对象”：

**Java**

_/\*\* 仓储：管理类型为 T、主键类型为 ID 的实体 \*/_ public interface Repository\<T, ID\> {

 T save(T entity); Optional\<T\> findById(ID id); _// Optional\<T\>：可能为空的结果，第 13 章详解_

 List\<T\> findAll(); boolean deleteById(ID id);

} _/\*\* 转换器：把 S 类型的对象转换成 T 类型 \*/_

public interface Converter\<S, T\> { T convert(S source);

}

Repository\<T, ID\> 描述的是“对某种实体做增删改查”这份契约，它既不关心实体是商品还是用户，也不关 心主键是 Long 还是 String ，这些都交给实现者和使用者决定。Spring Data 的 CrudRepository\<T, ID\> 正 是这个结构，10.9 节会实现一个完整的内存版本。 Converter\<S, T\> 与 Spring 框架中 org.springframework.core.convert.converter.Converter\<S, T\> 的名字和含义完全相同：S 是源类型 （source），T 是目标类型（target）。

### 10.4.2 实现泛型接口的三种方式

实现一个泛型接口时，你可以决定“把哪些类型参数定下来”：

1. **全部确定**： class ProductToResponseConverter implements Converter\<Product, ProductResponse\> 。实 现类不再是泛型的，方法签名中的 S、T 被替换成具体类型： ProductResponse convert(Product p) 。
2. **全部保留**： class LoggingConverter\<S, T\> implements Converter\<S, T\> 。实现类自己也是泛型类，把类 型参数原样“传递下去”，适合写通用的装饰器、通用的仓储实现。
3. **部分确定**： abstract class LongIdRepository\<T\> implements Repository\<T, Long\> 。主键固定为 Long，实体类型仍然保留。

下面的程序演示前两种方式，并用一个泛型方法把它们串起来：

**ch10/ConverterDemo.java** **Java** import java.math.BigDecimal;

import java.util.ArrayList; import java.util.List;

import java.util.Locale;

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

public class ConverterDemo { _/\*\* 泛型接口：把 S 类型的对象转换成 T 类型（与 Spring 的 Converter\<S, T\> 含义相同） \*/_ interface Converter\<S, T\> {

 T convert(S source); }

 enum OrderStatus { PENDING\_PAYMENT, PAID, SHIPPED, COMPLETED, CANCELLED }

 record Product(Long id, String name, BigDecimal price, int stock) { }

 record ProductResponse(Long id, String name, String priceText, boolean inStock) { }

 _// 实现方式 1：实现类给出全部类型实参_ static class ProductToResponseConverter

 implements Converter\<Product, ProductResponse\> { @Override

 public ProductResponse convert(Product p) { return new ProductResponse(p.id(), p.name(), "¥" + p.price(), p.stock() \> 0); }

 }

| static class | StringToOrderStatusConverter | implements Converter\<String, OrderStatus\> { |
| --- | --- | --- |
| @Override |  |  |
| public OrderStatus | convert(String source) { |  |

 return OrderStatus.valueOf(source.strip().toUpperCase(Locale.ROOT)); }

 }

 _// 实现方式 2：实现类自己也是泛型类，把类型参数“传递下去”_ static class LoggingConverter\<S, T\> implements Converter\<S, T\> { private final Converter\<S, T\> delegate;

 LoggingConverter(Converter\<S, T\> delegate) { this.delegate = delegate;

 }

 @Override public T convert(S source) {

 T result = delegate.convert(source); System.out.println(" \[convert\] \[" + source + "\] -\> " + result); return result;

 } }

 _/\*\* 泛型方法 + 泛型接口：批量转换 \*/_ static \<S, T\> List\<T\> convertAll(List\<S\> sources, Converter\<S, T\> converter) { List\<T\> result = new ArrayList\<\>(sources.size()); for (S source : sources) {

 result.add(converter.convert(source)); }

 return result; }

 public static void main(String\[\] args) { List\<Product\> products = List.of(

 new Product(1001L, "机械键盘", new BigDecimal("299.00"), 50), new Product(1002L, "无线鼠标", new BigDecimal("99.00"), 0)); List\<ProductResponse\> responses =

 convertAll(products, new ProductToResponseConverter());

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 for (ProductResponse r : responses) { System.out.println(r);

 }

 Converter\<String, OrderStatus\> toStatus = new LoggingConverter\<\>(new StringToOrderStatusConverter());

 OrderStatus status = toStatus.convert(" paid "); System.out.println("是 PAID 吗？" + (status == OrderStatus.PAID));

 _// 只有一个抽象方法的泛型接口，也可以用 Lambda 实现（第 12 章详解）_ Converter\<String, Long\> toLong = text -\> Long.valueOf(text.strip());

 System.out.println(convertAll(List.of("1001", " 1002 "), toLong)); }

}

### 运行结果：

ProductResponse\[id=1001, name=机械键盘, priceText=¥299.00, inStock=true\] ProductResponse\[id=1002, name=无线鼠标, priceText=¥99.00, inStock=false\]

 \[convert\] \[ paid \] -\> PAID 是 PAID 吗？true

\[1001, 1002\]

- ProductToResponseConverter 把实体转换成响应 DTO。实体里可能有成本价、商家 id 这些不该给前端看 的字段，DTO 只保留需要展示的内容，并把库存数量换算成“是否有货”。第 32 章会专门讨论为什么 Controller 不能直接返回实体。
- StringToOrderStatusConverter 把请求参数里的字符串转换成枚举。Spring MVC 把 ?status=PAID 绑定 到 OrderStatus 类型的方法参数时，背后的类型转换服务做的就是这类“字符串 → 枚举”的转换（第 31 章）。不过 Spring 默认按常量名匹配、区分大小写（第 8 章提到过）， ?status=paid 会转换失败；想 像这里一样接受小写，就要向 Spring 注册自己写的 Converter。
- LoggingConverter\<S, T\> 是一个**装饰器**：它包装任意一个转换器，在转换前后加上日志，而且对 S、T 一 无所知。正因为它保留了类型参数， new LoggingConverter\<\>(new StringToOrderStatusConverter()) 得 到的仍然是类型精确的 Converter\<String, OrderStatus\> 。
- convertAll 是泛型方法，S 和 T 都从实参推断。同一个方法既能把商品列表转换成 DTO 列表，也能把字 符串列表转换成 id 列表。

### 这几种实现关系画成类图如下，10.9 节的通用仓储也是这样组织的：

«interface» **Repository\<T, ID\>**

+save(T entity) : T +findById(ID id) : Optional\<T\>

+findAll() : List\<T\>

方式2 保留全部类型参数 方式3 确定 ID 为 Long 方式1 确定为 Product 和 Long

**InMemoryRepository\<T, ID\>** «abstract» **ProductRepository**

**LongIdRepository\<T\>** -Map\<ID, T\> store

+findByName(String name) : List\<Product\>

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

### 图中虚线空心三角表示“实现接口”。三个实现类面对的是同一份契约，区别只在于“什么时候确定类型”： 从方式 2 到方式 3 再到方式 1，类型确定得越来越早，可复用的范围越来越小，能写的业务方法也越来越具 体（例如只有 `ProductRepository` 才能有 `findByName` ）。

### 常见错误 用原始类型实现泛型接口

### 错误写法： `class ProductConverter implements Converter { ... }` ，省略了类型实参。

### 后果：接口退化成原始类型（10.8 节），要实现的方法变成了 `Object convert(Object source)` 。方法

体里必须自己强转 `(Product) source` ，调用方拿到的也是 Object，泛型的保护全部丢失。用 - `Xlint:rawtypes` 编译会得到 `found raw type: Converter` 警告；如果有人把它赋给 `Converter<String,` `Integer>` 这样的参数化类型，编译器只给出一个 unchecked 警告，错误要到运行时才以 ClassCastException 的形式出现。

### 正确写法：实现泛型接口时总是写出类型实参，要么写具体类型 `Converter<Product,`

### `ProductResponse>` ，要么让实现类本身泛型化 `MyConverter<S, T> implements Converter<S, T>` 。

### 10.4.3 JDK 与框架中的泛型接口

### 你其实早就在使用泛型接口了：

| **接口** | **核心方法** | **你在哪里见过或将要见到** |
| --- | --- | --- |
| `Comparable<T>` | `int compareTo(Tother)` | String、Integer、BigDecimal 都实现了它（第 9章） |
| `Comparator<T>` | `int compare(T a, Tb)` | `list.sort(...)` 、 `Comparator.comparing(...)`（第 9 章） |
| `Iterable<T>` | `Iterator<T>iterator()` | 增强 for 循环的基础（第 9 章） |
| `Function<T, R>` 、 `Predicate<T>` 、`Supplier<T>` | `apply` 、 `test` 、 `get` | Lambda 与 Stream（第 12 章） |
| `Converter<S, T>` （Spring） | `T convert(Ssource)` | 请求参数类型转换（第 31 章） |
| `CrudRepository<T, ID>` （Spring Data） | `save` 、 `findById` …… | 数据访问层（本章 10.9 节） |

### 以 `Comparable` 为例：Java 5 之前它的方法是 `compareTo(Object o)` ，实现类必须在方法里自己强转参数； 有了泛型， `class Money implements Comparable<Money>` 直接得到 `compareTo(Money other)` ，传错类型在编 译期就会被发现。

### 开发者思维 为什么框架这么喜欢泛型接口？

### 写框架的人有一个根本难题：他们写代码时，你的 Product、User 类还不存在。 泛型接口给出的答案 是：框架定义契约 `CrudRepository<T, ID>` ，你在使用时把类型告诉它：

**Java**

```
public interface ProductRepository extends CrudRepository<Product, Long> {}
```

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

这一行声明之后，你就得到了一个“针对 Product、主键为 Long”的仓储， findById 的参数是 Long，返回值是 Optional\<Product\> ，类型完全精确。Spring Data 会在运行时为这个接口生成实现类 （动态代理，第 14 章），它正是通过读取 extends CrudRepository\<Product, Long\> 这段声明，得知 实体类型是 Product 的。“类型信息为什么在运行时还能读到”，是 10.7.5 节要回答的问题。

# 10.5 有界类型参数： \<T extends Number\> 与 \<T extends Comparable\<T\>\> MUST KNOW

## 10.5.1 为什么需要上界

### 写一个求最大值的泛型方法，看起来很简单：

**ch10/NoBoundError.java** **Java**

import java.util.List;

public class NoBoundError { static \<T\> T maxOf(List\<T\> list) {

 T max = list.get(0); for (T item : list) {

 if (item.compareTo(max) \> 0) { _// T 没有上界，编译器只知道它是 Object_ max = item;

 } }

 return max; }

}

### 编译结果：

NoBoundError.java:7: error: cannot find symbol if (item.compareTo(max) \> 0) { // T 没有上界，编译器只知道它是 Object ^

 symbol: method compareTo(T) location: variable item of type T

 where T is a type-variable: T extends Object declared in method \<T\>maxOf(List\<T\>)

1 error

### 注意错误信息最后一行： T extends Object 。没有任何约束的 T 可能是任何类型，编译器只能保证它拥有 Object 的方法（ equals 、 hashCode 、 toString ……），而 compareTo 不在其中。

### 有界类型参数（Bounded Type Parameter） 用来给类型参数加上约束： \<T extends 上界\> 表示“T 必须 是上界本身或它的子类型”。有了约束，编译器就允许你在方法内部调用上界的方法；调用方传入不满足约束 的类型时，编译器会拒绝。

## 10.5.2 上界、多重边界与递归边界

**ch10/BoundedTypeDemo.java** **Java**

import java.math.BigDecimal; import java.util.List;

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

public class BoundedTypeDemo { _/\*\* T 的上界是 Comparable\<T\>：编译器因此允许调用 compareTo \*/_ static \<T extends Comparable\<T\>\> T maxOf(List\<T\> list) { if (list.isEmpty()) {

 throw new IllegalArgumentException("列表不能为空"); }

 T max = list.get(0); for (T item : list) {

 if (item.compareTo(max) \> 0) { max = item;

 } }

 return max; }

 _/\*\* 多重边界：T 既是 Number，又能和同类型比较大小 \*/_ static \<T extends Number & Comparable\<T\>\> T clamp(T value, T min, T max) { if (value.compareTo(min) \< 0) {

 return min; }

 return value.compareTo(max) \> 0 ? max : value; }

 _/\*\* 上界是 Number：可以调用 Number 的 doubleValue() \*/_ static \<T extends Number\> double sumAsDouble(List\<T\> numbers) { double sum = 0;

 for (T n : numbers) { sum += n.doubleValue();

 } return sum;

 }

 public static void main(String\[\] args) { List\<BigDecimal\> prices = List.of(new BigDecimal("0.10"), new BigDecimal("0.20")); System.out.println(maxOf(List.of(50, 3, 120, 8))); System.out.println(maxOf(List.of("banana", "apple", "cherry"))); System.out.println(maxOf(prices));

 System.out.println("size=200 -\> " + clamp(200, 1, 100)); _// 每页最多 100 条_ System.out.println("size=0 -\> " + clamp(0, 1, 100)); System.out.println("rate=1.5 -\> " + clamp(new BigDecimal("1.5"), BigDecimal.ZERO, BigDecimal.ONE)); _// 折扣率不能超过 1_

 System.out.println(sumAsDouble(List.of(1, 2, 3))); System.out.println(sumAsDouble(prices)); _// 金额求和会怎样？_ }

}

### 运行结果：

120 cherry

0.20 size=200 -\> 100

size=0 -\> 1 rate=1.5 -\> 1

6.0 0.30000000000000004

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

- `<T extends Comparable<T>>` 读作“T 必须能和另一个 T 比较大小”。T 出现在了自己的上界里，这种写 法叫**递归边界**（recursive bound）。Integer 实现了 `Comparable<Integer>` ，String 实现了 `Comparable<String>` ，BigDecimal 实现了 `Comparable<BigDecimal>` ，所以三种列表都能传进来。
- `extends` **同时表示“继承类”和“实现接口”**。Comparable 是接口，这里仍然写 extends，在类型参数 中永远不写 implements。
- `<T extends Number & Comparable<T>>` **是多重边界**：T 必须同时满足所有条件，用 & 连接。上界中最多 只能有一个类，而且类必须写在第一个，后面跟若干接口。 `clamp` 把分页的 size 限制在 \[1, 100\]，把折扣 率限制在 \[0, 1\]，Integer 和 BigDecimal 都适用。这里只是演示“截断到区间”：MiniMall 实际的分页 约定是 size 超过 100 时截断为 100、小于 1 时取默认值 10（10.12 节的 `PageQuery` ，第 27 章），并不 是把 0 截断成 1。
- `<T extends Number>` 让方法可以调用 `doubleValue()` ，但最后一行的输出给了我们一个警告。

**警告** **泛型的“通用”不能凌驾于业务正确性之上** `sumAsDouble` 能处理一切 Number，看起来非常通用，可它把 0.10 + 0.20 算成了

`0.30000000000000004` ：所有 Number 都被转成 double 再相加，BigDecimal 辛辛苦苦保住的精度在 这一步全部丢失（第 4、6 章）。如果有人拿它汇总订单金额，账就对不上了。

**金额就应该写一个只接收** `List<BigDecimal>` **、用** `add` **累加的专用方法。** “更通用”只是一种手段，代 码首先要正确。当通用版本必须借助一个有损的公共接口（这里是 `doubleValue()` ）才能工作时，就是 该停下来的信号。

**常见错误** **在类型参数的边界里写 implements** **错误写法**： `static <T implements Comparable<T>> T maxOf(List<T> list)`

**后果**：语法错误，而且报错信息看不出真正的原因：

```
ImplementsBound.java:4: error: > expected
    static <T implements Comparable<T>> T maxOf(List<T> list) {
             ^
ImplementsBound.java:4: error: illegal start of type
    static <T implements Comparable<T>> T maxOf(List<T> list) {              ^
ImplementsBound.java:4: error: <identifier> expected
    static <T implements Comparable<T>> T maxOf(List<T> list) {
                                      ^
```

**正确写法**： `static <T extends Comparable<T>> T maxOf(List<T> list)` 。在类型参数和通配符中，无论 上界是类还是接口，一律写 extends。

### 10.5.3 后端实战：通用枚举解析器

| 第 8 章的迷你项目里， `OrderStatus.fromCode` 与 `PaymentMethod.fromCode` |  的解析逻辑几乎一模一样，当时 |
| --- | --- |
| 留下了一个扩展挑战：写一个通用的枚举解析器。现在可以完成它了： |  |
| `ch10/EnumParserDemo.java` | **Java** |

```
import java.util.Arrays;import java.util.Locale;
```

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

public class EnumParserDemo { enum OrderStatus { PENDING\_PAYMENT, PAID, SHIPPED, COMPLETED, CANCELLED }

 enum ProductStatus { ON\_SALE, OFF\_SALE }

 _/\*\* E 必须是枚举类型：一个方法就能解析所有枚举 \*/_ static \<E extends Enum\<E\>\> E parseEnum(Class\<E\> type, String text) {

 if (text == null \|\| text.isBlank()) { throw new IllegalArgumentException(type.getSimpleName() + " 不能为空"); }

 try { return Enum.valueOf(type, text.strip().toUpperCase(Locale.ROOT));

 } catch (IllegalArgumentException e) { throw new IllegalArgumentException(type.getSimpleName() + " 不支持的值：" + text + "，可选值：" + Arrays.toString(type.getEnumConstants()));

 } }

 public static void main(String\[\] args) { OrderStatus paid = parseEnum(OrderStatus.class, " paid ");

 ProductStatus onSale = parseEnum(ProductStatus.class, "on\_sale"); System.out.println(paid + " / " + onSale);

 try { parseEnum(OrderStatus.class, "deleted");

 } catch (IllegalArgumentException e) { System.out.println(e.getMessage());

 } }

}

### 运行结果：

PAID / ON\_SALE OrderStatus 不支持的值：deleted，可选值：\[PENDING\_PAYMENT, PAID, SHIPPED, COMPLETED, CANCELLED\]

- **\<E extends Enum\<E\>\>** ：每个枚举都隐式继承 Enum\<自己\> ，例如 OrderStatus 继承的是 Enum\<OrderStatus\> （第 8 章）。这个边界保证 E 一定是枚举，传入 String.class 会直接编译失败。 JDK 中 Enum.valueOf 的签名正是 \<T extends Enum\<T\>\> T valueOf(Class\<T\> enumClass, String name) 。
- **为什么还要传 Class\<E\>** **？** 方法内部需要知道“到底是哪个枚举”，才能查找常量、列出可选值。而泛型

### 的类型实参在运行时并不存在（10.7 节），只能让调用方把 OrderStatus.class 这个 Class 对象传进 来。这种用 Class 对象携带类型信息的做法叫类型令牌（type token），10.7.4 节会再次遇到它。

- **错误信息要对调用方有用**：列出所有可选值，前端开发者看到报错就知道该传什么。在 Web 项目中，这 类“用户输入不合法”应当返回 400；但第 35 章 35.7.5 节会说明，不能因此把所有 IllegalArgumentException 一律映射成 400，更稳妥的做法是在解析用户输入的地方把它转换成带 VALIDATION\_FAILED 错误码的业务异常。

# 10.6 通配符： ? 、 ? extends T 、 ? super T 与 PECS MUST KNOW

### 通配符是泛型中最让初学者头疼的部分，也是读懂框架签名的关键。我们从一个“违反直觉”的事实讲起。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

## 10.6.1 泛型不是协变的： List\<Integer\> 不是 List\<Number\>

### Integer 是 Number 的子类型，那么 List\<Integer\> 是不是 List\<Number\> 的子类型？直觉说“是”，Java 说“不是”。先看数组的情况：

**ch10/ArrayCovarianceDemo.java** **Java**

public class ArrayCovarianceDemo { public static void main(String\[\] args) {

 Integer\[\] stocks = {50, 3, 120}; Number\[\] numbers = stocks; _// 编译通过：Integer\[\] 是 Number\[\] 的子类型_ System.out.println("numbers\[0\] = " + numbers\[0\]);

 numbers\[1\] = 3.5; _// 编译也通过，但运行时数组会检查真实类型_ System.out.println("这一行不会执行");

 } }

### 运行结果：

numbers\[0\] = 50 Exception in thread "main" java.lang.ArrayStoreException: java.lang.Double

at ArrayCovarianceDemo.main(ArrayCovarianceDemo.java:6)

### 数组是协变的（covariant）：既然 Integer 是 Number， Integer\[\] 就被当作 Number\[\] 。代价是第 6 行能

### 通过编译：通过 Number\[\] 这个引用，可以往一个实际上是 Integer\[\] 的数组里放 Double。Java 用运行时 检查兜底：数组对象知道自己的元素类型是 Integer，发现放进来的是 Double，抛出

### ArrayStoreException 。

### 泛型选择了另一条路。把同样的逻辑换成集合：

**ch10/InvariantError.java** **Java**

| import |  java.util.ArrayList; |  |  |
| --- | --- | --- | --- |
| import |  java.util.List; |  |  |
| public | class InvariantError { |  |  |
| public | static void main |  | (String\[\] args) { |
|  | List\<Integer\> stocks =  | new | ArrayList\<\>(List.of(50, 3, 120)); |

 List\<Number\> numbers = stocks; _// 假如这一行能通过编译……_ numbers.add(3.5); _// ……就能把 Double 放进 List\<Integer\>_

 Integer last = stocks.get(3); _// ……这里就会在运行时出错_ List\<Object\> objects = new ArrayList\<String\>(); _// 同理，也是编译错误_

 } }

### 编译结果：

InvariantError.java:7: error: incompatible types: List\<Integer\> cannot be converted to List\<Number\> List\<Number\> numbers = stocks; // 假如这一行能通过编译……

 ^ InvariantError.java:10: error: incompatible types: ArrayList\<String\> cannot be converted to List\<Object\> List\<Object\> objects = new ArrayList\<String\>(); // 同理，也是编译错误

 ^ 2 errors

### 假如第 7 行被允许，第 8 行就能把 3.5 放进一个 List\<Integer\> ，第 9 行取出时才会出错，这正是 10.1 节

### 要消灭的那类问题。和数组不同，集合在运行时并不知道自己的元素类型（10.7 节的类型擦除），没有办法

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

### 像数组那样在 add 时兜底，所以只能在编译期一刀切：无论 A 和 B 是什么关系， List\<A\> 和 List\<B\> 之间 都没有子类型关系。 这叫作泛型的不变性（invariance）。 List\<Object\> 不能指向 ArrayList\<String\> ，也 是同样的道理。

### 不变性保证了安全，却也带来了不便，下面的调试训练就是一个真实的例子。

### 调试训练 List\<Integer\> 传给 List\<Number\> 参数，编译失败

### 现象（Symptom）：同事写了一个报表工具方法 total(List\<Number\> values) ，本意是“任何数字列

### 表都能求和”。可是传入每日订单数（ List\<Integer\> ）和每日访客数（ List\<Long\> ）时，代码都无法 编译。

**ch10/ReportBug.java** **Java**

import java.util.List;

public class ReportBug { _/\*\* 求和：本意是“任何数字列表都能用” \*/_

 static long total(List\<Number\> values) { long sum = 0;

 for (Number v : values) { sum += v.longValue();

 } return sum;

 }

 public static void main(String\[\] args) { List\<Integer\> dailyOrders = List.of(120, 98, 143); _// 每天的订单数_ List\<Long\> dailyVisitors = List.of(10\_000L, 8\_500L); _// 每天的访客数_ System.out.println("订单总数：" + total(dailyOrders));

 System.out.println("访客总数：" + total(dailyVisitors)); }

}

### 错误信息（Error Message）：

ReportBug.java:16: error: incompatible types: List\<Integer\> cannot be converted to List\<Number\> System.out.println("订单总数：" + total(dailyOrders));

 ^ ReportBug.java:17: error: incompatible types: List\<Long\> cannot be converted to List\<Number\> System.out.println("访客总数：" + total(dailyVisitors));

 ^ Note: Some messages have been simplified; recompile with -Xdiags:verbose to get full output 2 errors

### 可能原因（Possible Causes）：1. 传入的列表元素不是数字；2. 方法的参数类型写得太“窄”；3. 导 错了 List（例如误用了 java.awt.List ）。

### 排查过程（Investigation）：1. 按提示加上 -Xdiags:verbose 重新编译，得到完整信息： required:

List\<Number\> 、 found: List\<Integer\> 、 reason: argument mismatch; List\<Integer\> cannot be converted to List\<Number\> ，说明元素确实是数字，排除原因 1。2. 检查 import，是 java.util.List ，排除原因 3。3. 对照 10.6.1 节：即使 Integer 是 Number， List\<Integer\> 也不是 List\<Number\> 。

### 根本原因（Root Cause）：泛型是不变的。 List\<Number\> 只接受“恰好是 List\<Number\> ”的实参，

### 而方法实际上只从列表中读取数字，根本不需要这么严格的类型。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

**修复（Fix）**：把参数改为上界通配符，表示“元素是 Number 或其子类型的任意列表”：

**Java**

```
static long total(List<? extends Number> values) {    long sum = 0;
```

 ` for (Number v : values) {           `` //  `_读出来的元素至少是_`  Number ` `         sum += v.longValue(); `

```
    }
    return sum;
}
```

修复后的运行结果：

订单总数：`361` 访客总数：`18500`

**预防（Prevention）**：编写“只读取”集合参数的通用方法时，参数类型优先使用 `? extends T` ；看到 `cannot be converted to List<...>` 这类报错，先想到泛型的不变性。同时也要留意 10.5.2 节的警告： 这个方法用 `longValue()` 汇总整数计数没有问题，金额则必须使用 BigDecimal。

### 10.6.2 无界通配符 ?

**通配符（Wildcard）** 用问号 ? 表示“某种未知的类型”。 `List<?>` 读作“元素是某种未知类型的 List”， 任何 List 都可以赋给它： `List<String>` 、 `List<Product>` 、 `List<int[]>` 都行。

既然类型未知，能做的事情就有限：可以读取元素（只能当作 Object），可以调用 `size()` 、 `isEmpty()` 、 `clear()` 这些与元素类型无关的方法，但**不能往里添加任何元素**（null 除外），因为编译器无法确认你添加 的东西和那个未知类型是否匹配。 `List<?>` 适合“只关心集合本身、不关心元素类型”的场景，例如打印、 统计个数； `Class<?>` 表示“某个类的 Class 对象”，在反射代码中非常常见（第 14 章）。 三个容易混淆的写法：

| **写法** | **能接收哪些 List** | **往里添加元素** | **编译器检查** |
| --- | --- | --- | --- |
| `List<Object>` | 只有 `List<Object>` | 任何对象 | 有 |
| `List<?>` | 任何 List | 只能添加 null | 有 |
| `List` （原始类型） | 任何 List | 任何对象（只有警告） | 基本放弃 |

`List<?>` 和原始类型 `List` 看起来都能“接收任何 List”，本质却完全不同：前者是安全的，编译器会阻止 你往里乱放东西；后者关闭了类型检查，是 10.8 节堆污染问题的源头。

**常见错误** `Map<Long, ...>.get(1001)` **永远返回 null** 泛型集合中有几个方法的参数是 Object 而不是类型参数： `Map.get(Object key)` 、 `Map.containsKey(Object key)` 、 `Collection.contains(Object o)` 、 `Collection.remove(Object o)` 。这 是 JDK 为兼容性做的设计，它们靠 `equals` 判断是否相等，所以不对参数类型做限制。代价是下面这种 代码能编译，却得不到正确结果：

`ch10/MapGetPitfall.java` **Java** `import java.util.HashMap;`

```
import java.util.Map;
```

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

public class MapGetPitfall { public static void main(String\[\] args) {

 Map\<Long, String\> productNames = new HashMap\<\>(); productNames.put(1001L, "机械键盘");

 int productId = 1001; _// 例如从请求参数解析成了 int_ System.out.println(productNames.get(productId)); _// 编译通过，结果却是 null_ System.out.println(productNames.get((long) productId)); _// 先转成 long，再装箱成 Long_ System.out.println(productNames.containsKey(1001)); _// 同样的坑_

 } }

### 运行结果：

null 机械键盘

false

**原因**：int 1001 被自动装箱成 Integer ，而 Integer.valueOf(1001).equals(Long.valueOf(1001)) 是 false（第 6 章包装类的 equals 会先比较类型）。即使加上 -Xlint:all ，javac 也不会给出任何警告； IntelliJ IDEA 的 Suspicious collections method calls 检查会把这一行标为可疑调用，不要忽视它。 **正确写法**：本书约定 id 一律使用 Long / long （第 4 章），从请求参数解析 id 时就解析成 long，从源 头上避免 Integer 与 Long 混用。

## 10.6.3 上界通配符 ? extends T ：只读的生产者

### List\<? extends Entity\> 读作“元素是 Entity 或其子类型的某种 List”。 List\<Product\> 、 List\<Order\> 都

### 能传进来，读出的元素至少是 Entity，所以可以放心地调用 Entity 的方法；但编译器不知道它到底是 List\<Product\> 还是 List\<Order\> ，所以不允许往里添加元素：万一你往一个 List\<Order\> 里放了 Product 呢？这种只能从中读取数据的参数，叫作生产者（Producer）：它为你“生产”元素。

## 10.6.4 下界通配符 ? super T ：只写的消费者

Collection\<? super Long\> 读作“元素是 Long 或其父类型的某种集合”。 Collection\<Long\> 、 Collection\<Number\> 、 Collection\<Object\> 都能传进来，无论是哪一种，放一个 Long 进去都是安全的，所 以**可以添加 Long**；但读出来的元素只能当作 Object，因为它可能是一个 List\<Object\> 。这种接收你写入数 据的参数，叫作**消费者（Consumer）**。

### 下面的程序把三种通配符放在一起。 Entity 是所有实体的公共接口，Product 和 Order 都实现了它：

**ch10/WildcardDemo.java** **Java**

import java.util.ArrayList; import java.util.Collection;

import java.util.Comparator; import java.util.LinkedHashSet;

import java.util.List; import java.util.Set;

import java.util.function.Consumer;

public class WildcardDemo { _/\*\* 所有实体的公共接口：record 的 id() 访问器正好实现了它 \*/_

 interface Entity { Long id();

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 }

 record Product(Long id, String name) implements Entity { }

 record Order(Long id, String orderNo) implements Entity { }

 _/\*\* ?：不关心元素是什么类型，只用到所有对象都有的能力 \*/_ static void printAll(String label, List\<?\> list) { System.out.println(label + "（" + list.size() + " 个）：" + list); }

 _/\*\* ? extends Entity：只从 source 中读；任何“实体列表”都能传进来 \*/_ static List\<Long\> collectIds(List\<? extends Entity\> source) { List\<Long\> ids = new ArrayList\<\>();

 for (Entity e : source) { ids.add(e.id());

 } return ids;

 }

 _/\*\* source 是生产者（extends），target 是消费者（super） \*/_ static void collectIdsTo(List\<? extends Entity\> source, Collection\<? super Long\> target) { for (Entity e : source) {

 target.add(e.id()); }

 }

 public static void main(String\[\] args) { List\<Product\> products = new ArrayList\<\>(List.of( new Product(3L, "机械键盘"), new Product(1L, "无线鼠标"))); List\<Order\> orders = new ArrayList\<\>(List.of( new Order(12L, "A1012"), new Order(10L, "A1010")));

 printAll("商品", products); System.out.println("商品 id：" + collectIds(products) + "，订单 id：" + collectIds(orders));

 Set\<Long\> idSet = new LinkedHashSet\<\>(); _// 去重后用于 WHERE id IN (...)_ List\<Object\> logArgs = new ArrayList\<\>(List.of("ids")); collectIdsTo(products, idSet);

 collectIdsTo(orders, idSet); collectIdsTo(orders, logArgs);

 System.out.println("Set\<Long\>：" + idSet + "，List\<Object\>：" + logArgs);

 _// JDK 中的 ? super：一个 Comparator\<Entity\> 能给任何实体列表排序_ Comparator\<Entity\> byId = Comparator.comparing(Entity::id); products.sort(byId); _// List\<Product\>.sort(Comparator\<? super Product\>)_ orders.sort(byId); _// List\<Order\>.sort(Comparator\<? super Order\>)_ Consumer\<Object\> audit = o -\> System.out.println(" \[audit\] " + o); products.forEach(audit); _// forEach(Consumer\<? super Product\>)_ orders.forEach(audit);

 } }

### 运行结果：

商品（2 个）：\[Product\[id=3, name=机械键盘\], Product\[id=1, name=无线鼠标\]\] 商品 id：\[3, 1\]，订单 id：\[12, 10\]

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

Set\<Long\>：\[3, 1, 12, 10\]，List\<Object\>：\[ids, 12, 10\] \[audit\] Product\[id=1, name=无线鼠标\]

 \[audit\] Product\[id=3, name=机械键盘\] \[audit\] Order\[id=10, orderNo=A1010\]

 \[audit\] Order\[id=12, orderNo=A1012\]

- collectIds 只写了一次，商品列表和订单列表都能用。后端经常需要这样“先收集 id，再用一条 WHERE id IN (...) 批量查询”，以避免循环查库（第 24、38 章的 N+1 问题）。
- collectIdsTo 的 target 可以是 Set\<Long\> （自动去重），也可以是 List\<Object\> （拼日志参数）：它

### 们都“能装 Long”。

- 最后几行是你每天都在用、却未必注意过的 ? super ： List.sort 的参数是 Comparator\<? super E\> ，所

### 以一个为 Entity 编写的比较器能排序 List\<Product\> ； forEach 的参数是 Consumer\<? super T\> ，所以 一个接收 Object 的审计日志函数适用于任何列表。

### 反过来，违反读写规则的代码都会被编译器拒绝：

**ch10/WildcardError.java** **Java**

import java.util.List;

public class WildcardError { static void test(List\<? extends Number\> producer, List\<? super Integer\> consumer, List\<?\> unknown) {

 Number n = producer.get(0); _// 可以：读出来的至少是 Number_ producer.add(1); _// 不行：它可能是 List\<Double\>_

 consumer.add(1); _// 可以：它一定能装 Integer_ Integer i = consumer.get(0); _// 不行：它可能是 List\<Object\>_

 Object o = unknown.get(0); _// 可以：读出来的至少是 Object_ unknown.add("x"); _// 不行：元素类型未知_

 unknown.add(null); _// 可以：null 属于任何引用类型_ }

}

### 编译结果：

WildcardError.java:7: error: incompatible types: int cannot be converted to CAP#1 producer.add(1); // 不行：它可能是 List\<Double\>

 ^ where CAP#1 is a fresh type-variable:

 CAP#1 extends Number from capture of ? extends Number WildcardError.java:9: error: incompatible types: CAP#1 cannot be converted to Integer Integer i = consumer.get(0); // 不行：它可能是 List\<Object\>

 ^ where CAP#1 is a fresh type-variable:

 CAP#1 extends Object super: Integer from capture of ? super Integer WildcardError.java:11: error: incompatible types: String cannot be converted to CAP#1 unknown.add("x"); // 不行：元素类型未知

 ^ where CAP#1 is a fresh type-variable:

 CAP#1 extends Object from capture of ? Note: Some messages have been simplified; recompile with -Xdiags:verbose to get full output 3 errors

### 报错中的 CAP#1 是编译器给“那个未知类型”临时起的名字，这个过程叫通配符捕获（wildcard capture）。 CAP#1 extends Number from capture of ? extends Number 的意思是：“这里有一个具体但未

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

知的类型，我只知道它是 Number 的某个子类型。”把一个 int 放进“某个未知的 Number 子类型”的列 表，编译器无法证明它是安全的，于是拒绝。以后看到 CAP#1，就知道是通配符的读写规则被违反了。 几种声明之间的子类型关系如下图（箭头从子类型指向父类型）：

List＜?＞ 只能读出 Object

List＜? extends Number＞ List＜? super Integer＞ 可以读出 Number 可以写入 Integer

List＜Number＞ List＜Object＞

没有子类型关系

List＜Integer＞

| **参数声明** | **可以传入** | **读出的类型** | **可以写入** |
| --- | --- | --- | --- |
| `List<Number>` | 只有 `List<Number>` | Number | Number 及其子类型 |
| `List<? extends Number>` | `List<Number>` 、 `List<Integer>` 、 `List<Double>` …… | Number | 只能写 null |
| `List<? super Integer>` | `List<Integer>` 、 `List<Number>` 、 `List<Object>` | Object | Integer 及其子类型 |
| `List<?>` | 任何 List | Object | 只能写 null |

### 10.6.5 PECS 原则与 JDK 中的真实签名

什么时候用 extends，什么时候用 super？《Effective Java》的作者 Joshua Bloch 总结了一条记忆口诀：

**PECS，Producer Extends，Consumer Super。**

- 参数是**生产者**（你从它那里读取 T）：用 `? extends T` 。
- 参数是**消费者**（你往它那里写入 T）：用 `? super T` 。
- 既读又写：不用通配符，直接用 `T` 。

**通俗理解** **仓库发货员的视角**

想象你是一名仓库发货员。供货方（生产者）送来一箱“手机配件”，里面可能全是耳机，也可能全是 数据线，你只关心“拿出来的都是手机配件”，这就是 ` ? extends  `手机配件 。收货方（消费者）给你一 个空箱子，上面贴着“电子产品”甚至“任意物品”，你只关心“手机配件能放进去”，这就是 ? ` super  `手机配件 。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

### 回到技术本身：PECS 关注的是参数在方法内部扮演的角色，而不是调用方传入的具体类型。同一个方法 可以同时有一个 extends 参数和一个 super 参数， Collections.copy 就是这样。

### JDK 的集合工具类处处体现着 PECS。以 Collections.copy 为例，数据的流向如下：

### src： List\<? extends T\> 读出 T Collections.copy 写入 T dest： List\<? super T\>

生产者，只从中读出 T 按下标逐个复制 消费者，只往里写入 T

**ch10/PecsDemo.java** **Java**

import java.time.LocalDate; import java.util.ArrayList;

import java.util.Collections; import java.util.List;

public class PecsDemo { public static void main(String\[\] args) {

 List\<Integer\> src = List.of(50, 3, 120);

 _// 1. copy(List\<? super T\> dest, List\<? extends T\> src)：从 src 读，往 dest 写_ List\<Number\> dest = new ArrayList\<\>(List.of(0, 0, 0, 9.9));

 Collections.copy(dest, src); _// T = Integer_ System.out.println("copy -\> " + dest);

 _// 2. Collection\<E\>.addAll(Collection\<? extends E\> c)：c 是生产者_ List\<Number\> all = new ArrayList\<\>(List.of(0.5));

 all.addAll(src); System.out.println("addAll -\> " + all);

 _// 3. Collections.addAll(Collection\<? super T\> c, T... elements)：c 是消费者_ List\<Object\> logArgs = new ArrayList\<\>();

 Collections.addAll(logArgs, "orderNo", "A1001", "userId", 42L); System.out.println("addAll2 -\> " + logArgs);

 _// 4. \<T extends Comparable\<? super T\>\> T max(Collection\<? extends T\> coll)_ List\<LocalDate\> dates =

 List.of(LocalDate.of(2026, 3, 1), LocalDate.of(2026, 11, 1)); System.out.println("max -\> " + Collections.max(dates));

 } }

### 运行结果：

copy -\> \[50, 3, 120, 9.9\] addAll -\> \[0.5, 50, 3, 120\]

addAll2 -\> \[orderNo, A1001, userId, 42\] max -\> 2026-11-01

### 逐个读懂这四个签名（都已用 javap 核对过 JDK 21 的真实声明）：

1. **static \<T\> void copy(List\<? super T\> dest, List\<? extends T\> src)** ：T 推断为 Integer。src 是

### List\<Integer\> ，满足 ? extends Integer ；dest 是 List\<Number\> ，满足 ? super Integer 。注意 copy 是按下标覆盖，dest 中必须已经有足够多的元素，所以示例中 dest 先放了 4 个元素，第 4 个 9.9 没有被 覆盖。练习 10-14 就是这里的一个经典坑。

2. **boolean addAll(Collection\<? extends E\> c)** ： List\<Number\> 的 E 是 Number， List\<Integer\> 满足 ?

### extends Number 。如果签名写成 addAll(Collection\<E\> c) ，这一行就无法编译。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

3. **static \<T\> boolean addAll(Collection\<? super T\> c, T... elements)** ：往 c 里写入元素，所以 c 用 super。
4. **static \<T extends Comparable\<? super T\>\> T max(Collection\<? extends T\> coll)** ：collection 是生产

### 者，用 ? extends T ；比较这件事则有一个更微妙的 Comparable\<? super T\> ，下面专门解释。（这是 javap 显示的形式，JDK 源码中的边界还多了一个 Object & ，原因见 10.7.2 节。）

### 为什么 max 的边界不像 10.5.2 节那样写成 \<T extends Comparable\<T\>\> ？用我们自己写的版本试一试：

**ch10/MyMaxError.java** **Java**

import java.time.LocalDate; import java.util.List;

public class MyMaxError { static \<T extends Comparable\<T\>\> T myMax(List\<T\> list) {

 T max = list.get(0); for (T item : list) {

 if (item.compareTo(max) \> 0) { max = item;

 } }

 return max; }

 public static void main(String\[\] args) { List\<LocalDate\> dates =

 List.of(LocalDate.of(2026, 3, 1), LocalDate.of(2026, 11, 1)); System.out.println(myMax(dates)); _// 编译错误_

 } }

### 编译结果：

MyMaxError.java:18: error: method myMax in class MyMaxError cannot be applied to given types; System.out.println(myMax(dates)); // 编译错误

 ^ required: List\<T\>

 found: List\<LocalDate\> reason: inference variable T has incompatible equality constraints ChronoLocalDate,LocalDate where T is a type-variable:

 T extends Comparable\<T\> declared in method \<T\>myMax(List\<T\>) 1 error

### 报错提到了 ChronoLocalDate。用 javap java.time.LocalDate 查看 LocalDate 的比较方法（节选）：

 public int compareTo(java.time.chrono.ChronoLocalDate); int compareTo0(java.time.LocalDate);

 public int compareTo(java.lang.Object);

原来 LocalDate 实现的不是 Comparable\<LocalDate\> ，而是父接口 ChronoLocalDate 声明的 Comparable\<ChronoLocalDate\> ：它可以和任何 ChronoLocalDate 比较。 \<T extends Comparable\<T\>\> 要求 T 必须能和“恰好是 T”的对象比较，LocalDate 不满足； Comparable\<? super T\> 只要求 T 能和“T 或 T 的 某个父类型”比较，LocalDate 满足。同样的情况在业务代码里也会出现：如果 Product implements Comparable\<Product\> ，它的子类 VipProduct 也只是 Comparable\<Product\> ，只有 ? super T 的写法才能接

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

### 受 List\<VipProduct\> 。至于第三行那个参数为 Object 的 compareTo，它是编译器生成的“桥方法”，

### 10.7.6 节揭晓。

### 最佳实践 通配符的使用建议

1. **通配符用在方法参数上，不要用在返回值上**。返回 List\<? extends Product\> 会把麻烦转嫁给每一 个调用方：他们拿到的列表什么也放不进去。返回值应该是确定的类型，如 List\<Product\> 。
2. **只读用 extends，只写用 super，又读又写用 T**。拿不准时，先问自己“这个参数在方法里是被读 还是被写”。
3. **类型参数只出现一次时，可以换成通配符**。 static \<T\> void printAll(List\<T\> list) 中 T 只用了

### 一次，写成 static void printAll(List\<?\> list) 更简洁、意图更清楚。

4. **不要过度设计**。业务代码中的大多数参数直接写 List\<Product\> 就够了；PECS 最能发挥作用的地方

### 是工具类、框架和通用组件，以及读懂 JDK 与 Spring 的签名。

## 10.6.6 通配符捕获与辅助方法 ADVANCED

### 有时你希望方法签名对调用方友好（参数用 List\<?\> ），但方法内部又需要“把读出来的元素写回去”，例 如交换两个元素：

**ch10/SwapCapture.java** **Java**

import java.util.List;

public class SwapCapture { static void swap(List\<?\> list, int i, int j) {

 Object first = list.get(i); list.set(i, list.get(j)); _// 编译错误_

 list.set(j, first); _// 编译错误_ }

}

### 编译结果：

SwapCapture.java:6: error: incompatible types: Object cannot be converted to CAP#1 list.set(i, list.get(j)); // 编译错误

 ^ where CAP#1 is a fresh type-variable:

 CAP#1 extends Object from capture of ? SwapCapture.java:7: error: incompatible types: Object cannot be converted to CAP#1

 list.set(j, first); // 编译错误 ^

 where CAP#1 is a fresh type-variable: CAP#1 extends Object from capture of ?

Note: Some messages have been simplified; recompile with -Xdiags:verbose to get full output 2 errors

### 我们知道读出的元素来自同一个列表，写回去一定安全，但编译器只看到“一个 Object 要放进元素类型为 CAP#1 的列表”。解决办法是写一个私有的泛型辅助方法，借助类型参数给“那个未知类型”起一个名字：

**ch10/SwapHelperDemo.java** **Java**

import java.util.ArrayList; import java.util.List;

| Java 后端开发完整自学教材 · 第一卷（中） |  | 第 10 章 泛型 |
| --- | --- | --- |
| `public` `class` `SwapHelperDemo` { |  |  |
| ` /**  `_对外：调用方不必关心元素类型_ | `  */ ` |  |

 `public` `static` `void` `swap(List<?> list, int i, int j) {` `         swapHelper(list, i, j);                      `` //  `_编译器把 ? 捕获为一个具体的_`  T ` }

 ` /**  `_对内：借助类型参数_`  T  `_给“那个未知类型”起个名字_`  */ ` `private` `static <T> void` `swapHelper(List<T> list, int i, int j) {`

```
        T first = list.get(i);
        list.set(i, list.get(j));
        list.set(j, first);    }
```

 `public` `static` `void` `main(String[] args) {` `List<String> names = new` `ArrayList<>(List.of(`"机械键盘", "无线鼠标", "显示器"`));` `         swap(names, 0 `, `2);`

```
        System.out.println(names);    }
}
```

运行结果：

\[显示器, 无线鼠标, 机械键盘\]

调用 `swapHelper(list, ...)` 时，编译器把 `List<?>` 捕获为 `List<CAP#1>` ，再推断出 T = CAP#1。在 swapHelper 内部，读出的元素类型是 T，写回去的也是 T，类型完全吻合。JDK 的 `Collections.swap(List<?> list, int i, int j)` 对外暴露的也是 `List<?>` ，让调用方用起来最简单。

### 10.7 类型擦除 Type Erasure SHOULD KNOW

前面多次说到“这个限制的原因在 10.7 节揭晓”：为什么没有 `List<int>` ？为什么集合不能像数组那样在运 行时检查元素类型？答案都是同一个机制。

### 10.7.1 什么是类型擦除

**类型擦除（Type Erasure）** 指 Java 的泛型只存在于编译期：javac 用类型实参完成类型检查之后，就把它们 “擦掉”，类型参数被替换成它的上界（没有上界就是 Object），在需要的地方插入强制转换，必要时再生 成桥方法（10.7.6 节）。JVM 运行的字节码里， `List<String>` 和 `List<Integer>` 都只是 `List` 。

**通俗理解** **快递面单** 寄快递时，箱子上贴着一张面单，写着“内装：手机，易碎”。分拣中心根据面单检查、分拣，发现写 着“手机”的箱子被扔进了“生鲜”通道，当场拦下。等箱子送到收件人手里，面单已经撕掉了，收件 人看到的只是一个普通的纸箱，至于里面是什么，要打开（强转）才知道。

回到准确的说法：面单就是类型实参，分拣中心是 javac，收件人是 JVM。所有的类型检查都在编译期 完成，运行时的对象身上没有类型实参；编译器在“开箱”的位置替你插入了强制转换，并保证它不会 失败（前提是代码没有触发 unchecked 警告，10.8 节）。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

**ch10/ErasureDemo.java** **Java**

import java.lang.reflect.Method; import java.util.ArrayList;

import java.util.List;

public class ErasureDemo { static class Holder\<T\> {

 private T value;

 T get() { return value;

 } }

 static class NumberHolder\<T extends Number\> { private T value;

 T get() { return value;

 } }

 public static void main(String\[\] args) throws Exception { List\<String\> names = new ArrayList\<\>();

 List\<Integer\> stocks = new ArrayList\<\>(); System.out.println("是同一个 Class 吗？" + (names.getClass() == stocks.getClass())); System.out.println("运行时的类名：" + names.getClass().getName());

 _// 反射（第 14 章）：查看编译后的方法签名_ Method get = Holder.class.getDeclaredMethod("get");

 Method numberGet = NumberHolder.class.getDeclaredMethod("get"); System.out.println("Holder.get() 擦除后返回：" + get.getReturnType().getName()); System.out.println("NumberHolder.get() 擦除后返回："

 + numberGet.getReturnType().getName()); System.out.println("声明中记录的泛型返回类型：" + get.getGenericReturnType()); }

}

### 运行结果：

是同一个 Class 吗？true 运行时的类名：java.util.ArrayList

Holder.get() 擦除后返回：java.lang.Object NumberHolder.get() 擦除后返回：java.lang.Number

声明中记录的泛型返回类型：T

- ArrayList\<String\> 和 ArrayList\<Integer\> 在运行时是**同一个 Class 对象**，对象身上没有任何地方记录

### “我装的是 String”。

- 没有上界的 T 被擦除成 Object， T extends Number 被擦除成 Number。
- 最后一行很关键：方法的**声明**里仍然记录着“返回类型是 T”。擦除抹掉的是对象和字节码指令中的类型

### 实参，类、字段、方法声明上的泛型信息会以元数据的形式保留在 class 文件里。10.7.5 节的 TypeReference 正是利用了这一点。

### 强制转换到底是谁插入的？写一个最小的方法，用 javap -c 看它的字节码：

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

**ch10/ErasureBytecode.java** **Java**

| import |  java.util.ArrayList; |  |
| --- | --- | --- |
| import |  java.util.List; |  |
| public | class ErasureBytecode { |  |
| static | String firstName() { |  |
|  | List\<String\> names =  | new ArrayList\<\>(); |

 names.add("机械键盘"); return names.get(0);

 } }

### 执行 javac -encoding UTF-8 ErasureBytecode.java 和 javap -c ErasureBytecode ， firstName 方法的字节 码如下：

 static java.lang.String firstName(); Code:

 0: new #7 // class java/util/ArrayList 3: dup

 4: invokespecial #9 // Method java/util/ArrayList."\<init\>":()V 7: astore\_0

 8: aload\_0 9: ldc #10 // String 机械键盘

 11: invokeinterface #12, 2 // InterfaceMethod java/util/List.add:(Ljava/lang/Object;)Z 16: pop

 17: aload\_0 18: iconst\_0

 19: invokeinterface #18, 2 // InterfaceMethod java/util/List.get:(I)Ljava/lang/Object; 24: checkcast #22 // class java/lang/String

 27: areturn }

- 偏移 11：调用的是 List.add:(Ljava/lang/Object;)Z ，参数类型是 Object，字节码里根本没有 String

### 的影子。

- 偏移 19： List.get 返回的也是 Object。
- 偏移 24： **checkcast java/lang/String** ，这就是编译器替你插入的强制转换。你在源代码里没有写

### (String) ，但它确实存在。只要代码不触发 unchecked 警告（用 @SuppressWarnings 压掉的也算触 发），编译器就能保证它永远不会失败（10.8 节会看到警告被忽略时它怎样失败）。10.1.4 节说“转换仍 然存在，只是由编译器替你插入”，证据就在这里。

### 再用 javap -s Box 看 10.2.1 节的 Box 类，每个方法都有两种签名：

Compiled from "BoxDemo.java" class Box\<T\> {

 public Box(T); descriptor: (Ljava/lang/Object;)V

 public T get(); descriptor: ()Ljava/lang/Object;

 public void set(T); descriptor: (Ljava/lang/Object;)V

 public boolean isEmpty(); descriptor: ()Z

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型 `   public java.lang.String toString(); `

```
    descriptor: ()Ljava/lang/String;}
```

`descriptor` 是 JVM 真正用来调用方法的“擦除后的签名”， `get` 返回 `Ljava/lang/Object;` ；而 `public T` `get();` 这一行是 javap 从 class 文件的 **Signature 属性**中读出来的“泛型签名”，它只供编译器和反射使 用，JVM 执行时并不看它。整个过程可以概括为：

**源代码**

`List<String> names = new ArrayList<>();` 与 `String s = names.get(0);`

javac 第 1 步：类型检查

**类型检查**

`names.add(1001L)` 这类错误在这里被拦截

javac 第 2 步：擦除

**擦除类型参数**

`List<String>` 变成 `List` ； `T` 变成 `Object` ，有上界时变成上界

javac 第 3 步：插入强转、生成桥方法

**字节码**

`get` 返回 Object，调用处多了一条 `checkcast String` ；声明上的泛型信息存入 Signature 属性 类加载、执行

**JVM**

只认识 `ArrayList` ，不知道它“应该”装 String

**开发者思维** **Java 为什么要用擦除来实现泛型？** 泛型是在 Java 5 才加入的，那时世界上已经有数以亿行计的、不带泛型的 Java 代码和第三方 jar 包。 Java 的设计者必须保证：新写的 `List<String>` 能直接传给十年前编译好的、只认识 `List` 的老代码， 反过来也一样。擦除让新旧代码在运行时是**同一个类**，老代码一行都不用改、一个 jar 都不用重新编 译，JVM 也不需要做任何修改。这叫**迁移兼容性（migration compatibility）**。 代价就是本节后面要讲的种种限制。C# 在 .NET 2.0 中选择了另一条路：运行时保留类型实参（reified generics，具体化泛型），能力更强，但为此引入了一整套新的泛型集合类。两种方案没有绝对的对 错，这是一个典型的工程权衡：**兼容庞大的存量生态，往往比语言特性的完美更重要。**

### 10.7.2 擦除的规则

| **源代码中的写法** | **擦除后的类型** |
| --- | --- |
| `T` （没有上界） | `Object` |
| `T extends Number` | `Number` |
| `T extends Number & Comparable<T>` | `Number` （擦除为第一个边界） |
| `List<String>` 、 `List<T>` 、 `List<?>` | `List` |
| `T[]` | `Object[]` （有上界时为上界的数组） |

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

### 深入原理 Collections.max 为什么写成 T extends Object & Comparable\<? super T\> ADVANCED

### JDK 源码中， Collections.max 的完整声明是 public static \<T extends Object & Comparable\<?

### super T\>\> T max(Collection\<? extends T\> coll) 。T 本来就是 Object 的子类， Object & 看起来完全 多余，为什么要写？

### 答案在“擦除为第一个边界”这条规则里。 Collections.max 在 Java 1.2 就有了，那时它的签名是“接

收 Collection，返回 Object”，大量已编译的老代码按这个签名调用它。如果 Java 5 把边界写成 \<T extends Comparable\<? super T\>\> ，擦除后返回类型会变成 Comparable，方法的二进制签名随之改 变，那些老 jar 包在运行时就会因为找不到原来的方法而报错（ NoSuchMethodError ）。在前面加上 Object & ，擦除结果仍是 Object，二进制签名与 Java 1.2 完全一致。用 javap -s java.util.Collections 可以验证，max 的 descriptor 正是

### (Ljava/util/Collection;)Ljava/lang/Object; 。这个细节再次说明：类型擦除首先是为兼容性服务 的。

## 10.7.3 擦除带来的限制

### 把擦除的后果集中在一个文件里，看看编译器怎么说：

**ch10/ErasureLimits.java** **Java**

import java.util.List;

public class ErasureLimits\<T\> { private T\[\] items = new T\[10\]; _// 限制 1：不能创建泛型数组_

 private List\<int\> stocks; _// 限制 2：类型实参不能是基本类型_

 T create() { return new T(); _// 限制 3：不能 new T()_

 }

 boolean isStringList(Object obj) { return obj instanceof List\<String\>; _// 限制 4：运行时无法检查类型实参_ }

 void send(List\<String\> emails) { } _// 限制 5：擦除后签名相同，不能重载_ void send(List\<Long\> userIds) { }

}

### 编译结果（javac 按处理阶段报告错误，所以行号不是从小到大排列的）：

ErasureLimits.java:5: error: unexpected type private List\<int\> stocks; // 限制 2：类型实参不能是基本类型 ^

 required: reference found: int

ErasureLimits.java:16: error: name clash: send(List\<Long\>) and send(List\<String\>) have the same erasure void send(List\<Long\> userIds) { }

 ^ ErasureLimits.java:4: error: generic array creation

 private T\[\] items = new T\[10\]; // 限制 1：不能创建泛型数组 ^

ErasureLimits.java:8: error: unexpected type return new T(); // 限制 3：不能 new T()

 ^

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型 `   required: class `

```
  found:    type parameter T  where T is a type-variable:
    T extends Object declared in class ErasureLimits
ErasureLimits.java:12: error: Object cannot be safely cast to List<String>
```

`         return obj instanceof List<String>;       //  `限制`  4 `：运行时无法检查类型实参 ^

```
5 errors
```

逐条理解它们与擦除的关系：

1. **不能创建泛型数组** `new T[10]` ：数组在运行时必须知道自己的元素类型，才能做 10.6.1 节那样的 ArrayStoreException 检查；而 T 在运行时已经被擦除，JVM 无从得知该创建什么类型的数组。替代方 案：优先用 `List<T>` ；ArrayList 内部用的是 `Object[] elementData` ，取出元素时再转换成 E；确实需要 数组时，传入 `Class<T>` 并调用 `java.lang.reflect.Array.newInstance(type, n)` 。
2. **类型实参不能是基本类型**：T 擦除后是 Object，而 int 不是对象，放不进“Object 的位置”，只能装箱 成 Integer。代价是装箱的时间和内存开销（第 9 章：100 万个 int 放进 `List<Integer>` 会变成 100 万 个对象），这也是 JDK 专门提供 IntStream、LongStream（第 12 章）的原因。
3. **不能** `new T()` ：运行时不知道 T 是什么，而且 T 可能是接口、抽象类，或者根本没有无参构造器。替代 方案见 10.7.4 节。
4. **不能用** `instanceof` **检查类型实参**：对象身上没有类型实参的记录，运行时只能检查“是不是 List”，无 法检查“是不是 `List<String>` ”，所以要写成 `obj instanceof List<?>` 。Java 16 起，只有在编译器能 证明检查安全时才允许带类型实参的 instanceof，例如 `List<String>` 类型的变量 `instanceof` `ArrayList<String>` （练习 10-7）。
5. **不能仅靠类型实参区分重载**：两个 `send` 擦除后都是 `send(List)` ，在 class 文件中是同一个签名，于是 发生 name clash。练习 10-16 是这个错误在 Service 中的真实形态。

此外还有两条你已经见过或很少遇到的限制：静态成员不能使用类的类型参数（10.2.1 节）；泛型类不能继 承 Throwable（写 `class GenericException<T> extends RuntimeException` 会得到 `error: a generic class` `may not extend java.lang.Throwable` ），因为 catch 子句在运行时需要区分异常的确切类型，而擦除后不同 类型实参的异常无法区分。

**版本说明** **泛型能支持基本类型吗？** 截至本书使用的 JDK 21，类型实参仍然只能是引用类型。OpenJDK 的 Valhalla 项目一直在探索值类型 （value class）以及让泛型更好地支持基本类型，但相关特性在 JDK 21 中都不可用。在那之前，处理 大量数值时，用基本类型数组或 IntStream 这类专门的 API 来避免装箱开销。

| **10.7.4 绕过限制：类型令牌**  | `Class<T>` |  **与**  | `Supplier<T>` |  |
| --- | --- | --- | --- | --- |
| 运行时既然不知道 T，那就让调用方把类型信息“带进来”。常用的方案有两种： |  |  |  |  |
| `ch10/TypeTokenDemo.java` |  |  |  | **Java** |

```
import java.util.ArrayList;import java.util.EnumMap;
import java.util.List;import java.util.Map;
import java.util.function.Supplier;
```

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

public class TypeTokenDemo { enum OrderStatus { PENDING\_PAYMENT, PAID, CANCELLED }

 public static class Cart { private final List\<String\> items = new ArrayList\<\>();

 @Override public String toString() {

 return "Cart(" + items.size() + " 件)"; }

 }

 _/\*\* 方案 1：传入 Class\<T\>（类型令牌），在运行时用它创建对象（反射，第 14 章） \*/_ static \<T\> T newInstance(Class\<T\> type) throws ReflectiveOperationException { return type.getDeclaredConstructor().newInstance();

 }

 _/\*\* 方案 2：传入 Supplier\<T\>（“怎么创建 T”交给调用方，第 12 章） \*/_ static \<T\> List\<T\> createMany(Supplier\<T\> factory, int count) {

 List\<T\> result = new ArrayList\<\>(); for (int i = 0; i \< count; i++) {

 result.add(factory.get()); }

 return result; }

 public static void main(String\[\] args) throws Exception { Cart cart = newInstance(Cart.class);

 List\<Cart\> carts = createMany(Cart::new, 2); System.out.println(cart + " " + carts);

 _// JDK 中的类型令牌：EnumMap 需要知道枚举有哪些常量，只能靠 Class 对象_ Map\<OrderStatus, Integer\> counts = new EnumMap\<\>(OrderStatus.class); counts.put(OrderStatus.PAID, 3);

 System.out.println(counts + "，Class.cast：" + String.class.cast("A1001")); }

}

### 运行结果：

Cart(0 件) \[Cart(0 件), Cart(0 件)\] {PAID=3}，Class.cast：A1001

- **Class\<T\> 本身就是泛型类**： Cart.class 的类型是 Class\<Cart\> ， String.class 的类型是

### Class\<String\> 。把它作为参数传入，编译器就能从中推断出 T，方法内部又能在运行时使用它（创建对 象、 cast 转换、读取枚举常量）。这种做法叫类型令牌（type token），10.5.3 节的 parseEnum(Class\<E\> type, ...) 已经用过它。

- **Supplier\<T\>** 把“怎么创建 T”交给调用方， Cart::new 是构造器引用（第 12 章）。它不依赖反射，也

### 不要求 T 必须有无参构造器，是更现代的写法。

### 现在你应该能理解框架 API 为什么总是要你传一个 xxx.class ： objectMapper.readValue(json,

### Product.class) 、MyBatis 的 sqlSession.getMapper(ProductMapper.class) （签名是 \<T\> T getMapper(Class\<T\> type) ，第 33 章）、RestClient 的 body(ProductResponse.class) （签名是 \<T\> T body(Class\<T\> bodyType) ）。框架在运行时需要知道目标类型，而泛型帮不上忙，只能靠 Class 对象。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

### 但类型令牌有一个致命的缺陷：Class 对象只能表示“原始的类”。 List\<Product\>.class 这种写法根本不存 在， List.class 的类型是 Class\<List\> ，它不包含“元素是 Product”这一信息。下面的调试训练就是由此 引发的真实问题。

## 10.7.5 为什么 Jackson 需要 TypeReference、RestClient 需要 ParameterizedTypeReference

### 调试训练 反序列化 List\<ProductResponse\> ，得到的却是 List\<LinkedHashMap\>

### 现象（Symptom）：订单服务调用商品服务的接口，拿到一个 JSON 数组，用 Jackson（Java 最常用 的 JSON 库，Spring Boot 默认使用它，第 31 章）转成 List\<ProductResponse\> 。列表的 size 是对 的，可一遍历就抛出 ClassCastException，而且出错的那一行没有任何强制转换。

**ch10/ProductClientBug.java** **Java**

import com.fasterxml.jackson.databind.ObjectMapper; import java.math.BigDecimal;

import java.util.List;

public class ProductClientBug { public record ProductResponse(Long id, String name, BigDecimal price) {

 }

 public static void main(String\[\] args) throws Exception { _// 模拟“商品服务”返回的 JSON（HTTP 见第 26 章，Jackson 见第 31 章）_

 String json = """ \[{"id":1001,"name":"机械键盘","price":299.00},

 {"id":1002,"name":"无线鼠标","price":99.00}\] """;

 ObjectMapper mapper = new ObjectMapper(); List\<ProductResponse\> products = mapper.readValue(json, List.class);

 System.out.println("共 " + products.size() + " 件商品"); Object first = products.get(0);

 System.out.println("第一件的运行时类型：" + first.getClass().getName());

 BigDecimal total = BigDecimal.ZERO; for (ProductResponse p : products) {

 total = total.add(p.price()); }

 System.out.println("总价：" + total); }

}

### 这个程序依赖 Jackson 的三个 jar 包（笔者使用 Spring Boot 3.5.16 所管理的 Jackson 2.21.4）。现在 还没有学 Maven（第 18 章），可以先阅读输出，学完 Maven 后再自己运行。编译时要用 -cp 指定 jar 包：

**PowerShell**

$cp = "jackson-databind-2.21.4.jar;jackson-core-2.21.4.jar;jackson-annotations-2.21.jar" javac -encoding UTF-8 -cp $cp ProductClientBug.java

java -cp "$cp;." ProductClientBug

### 错误信息（Error Message）：

共 2 件商品 第一件的运行时类型：java.util.LinkedHashMap

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

Exception in thread "main" java.lang.ClassCastException: class java.util.LinkedHashMap cannot be cast to class ProductClientBug$ProductResponse (java.util.LinkedHashMap is in module java.base of loader 'bootstrap'; ProductClientBug$ProductResponse is in unnamed module of loader 'app')

at ProductClientBug.main(ProductClientBug.java:22)

### 可能原因（Possible Causes）：1. JSON 字段名与 record 组件名不一致；2. 商品服务返回的数据结构 变了；3. 反序列化时没有告诉 Jackson 元素类型。

**排查过程（Investigation）**：1. 列表 size 为 2，说明 JSON 被成功解析，结构没有变，原因 2 基本排 除。2. 打印第一个元素的运行时类型，是 java.util.LinkedHashMap ，而不是 ProductResponse： Jackson 根本没有尝试创建 ProductResponse，所以也谈不上字段名对不上，排除原因 1。3. 出错的第 22 行是增强 for 循环，没有强转。回忆 10.7.1 节：编译器在这里插入了 checkcast ProductResponse ， 强转失败。4. 用 -Xlint:unchecked 重新编译，编译器其实早就发出了警告：

ProductClientBug.java:16: warning: \[unchecked\] unchecked conversion List\<ProductResponse\> products = mapper.readValue(json, List.class);

 ^ required: List\<ProductResponse\>

 found: List 1 warning

**根本原因（Root Cause）**： readValue(String content, Class\<T\> valueType) 收到的是 List.class ，它只能告诉 Jackson “结果是一个 List”，无法告诉它“元素是 ProductResponse”。 Jackson 只好按默认规则，把每个 JSON 对象转换成 LinkedHashMap 。左边声明的 List\<ProductResponse\> 在运行时已经被擦除，Jackson 无从得知。原始类型 List 赋值给 List\<ProductResponse\> 时，编译器只给了一个 unchecked 警告，于是一个装满 LinkedHashMap 的 列表混进了 List\<ProductResponse\> 类型的变量，直到遍历时才爆炸（这就是 10.8 节的堆污染）。 **修复（Fix）**：用 TypeReference 把完整的泛型类型告诉 Jackson，或者用 TypeFactory 在运行时构造 这个类型：

**ch10/ProductClientFixed.java** **Java**

import com.fasterxml.jackson.core.type.TypeReference; import com.fasterxml.jackson.databind.JavaType;

import com.fasterxml.jackson.databind.ObjectMapper; import java.math.BigDecimal;

import java.util.List;

public class ProductClientFixed { public record ProductResponse(Long id, String name, BigDecimal price) {

 }

 public static void main(String\[\] args) throws Exception { String json = """

 \[{"id":1001,"name":"机械键盘","price":299.00}, {"id":1002,"name":"无线鼠标","price":99.00}\]

 """; ObjectMapper mapper = new ObjectMapper();

 _// 写法 1：TypeReference 的匿名子类记住了完整的 List\<ProductResponse\>_ List\<ProductResponse\> products =

 mapper.readValue(json, new TypeReference\<List\<ProductResponse\>\>() { });

 _// 写法 2：用 TypeFactory 在运行时“拼”出 List\<ProductResponse\>_ JavaType listType = mapper.getTypeFactory()

 .constructCollectionType(List.class, ProductResponse.class);

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 List\<ProductResponse\> again = mapper.readValue(json, listType);

 BigDecimal total = BigDecimal.ZERO; for (ProductResponse p : products) {

 total = total.add(p.price()); }

 System.out.println(products.get(0)); System.out.println("总价：" + total + "，写法 2 结果相同：" + products.equals(again)); }

}

### 运行结果（用 -Xlint:unchecked 编译也没有任何警告）：

ProductResponse\[id=1001, name=机械键盘, price=299.00\] 总价：398.00，写法 2 结果相同：true

### 预防（Prevention）：反序列化泛型类型（ List\<X\> 、 Map\<K, V\> 、 PageResponse\<X\> ）时，永远不要 传 List.class 这类原始类型的 Class 对象；把 unchecked 警告当作错误对待；为接口客户端编写单元 测试，断言元素的真实类型（第 48 章）。

### 修复中的 new TypeReference\<List\<ProductResponse\>\>() { } 有一个容易被忽略的细节：末尾的 { } 。它不 是在创建 TypeReference 对象（TypeReference 是抽象类，不能直接 new），而是定义并创建了一个匿名 子类（第 8 章 8.10.2 节）。这正是它能“绕过”擦除的关键：

- 擦除抹掉的是对象实例和字节码指令里的类型实参。 new ArrayList\<Product\>() 创建出来的对象，没有任

### 何地方记录 Product。

- 但**类的声明**会被完整保留。匿名子类的声明相当于 class 某个名字 extends TypeReference\<List\<ProductResponse\>\> ，javac 会把“父类是

### TypeReference\<List\<ProductResponse\>\> ”写进这个子类 class 文件的 Signature 属性。

- 运行时，TypeReference 的构造器调用 getClass().getGenericSuperclass() ，拿到的是一个

### ParameterizedType ，从中取出第一个类型实参，得到完整的 List\<ProductResponse\> 。

### 这种技巧叫超类型令牌（super type token）：用一个子类的“父类声明”来携带完整的泛型类型。原理说

### 穿了并不复杂，我们自己就能实现一个：

**ch10/SuperTypeTokenDemo.java** **Java**

import java.lang.reflect.ParameterizedType; import java.lang.reflect.Type;

import java.util.List; import java.util.Map;

public class SuperTypeTokenDemo { _/\*\* 自己实现的“超类型令牌”，原理与 TypeReference、ParameterizedTypeReference 相同 \*/_ abstract static class TypeRef\<T\> {

 private final Type type;

 protected TypeRef() { _// getClass() 是那个匿名子类；它的“父类声明”里记录着 TypeRef\<具体类型\>_

 Type superClass = getClass().getGenericSuperclass(); this.type = ((ParameterizedType) superClass).getActualTypeArguments()\[0\]; }

 Type getType() { return type;

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 } }

 record Product(Long id, String name) { }

 interface Repository\<T, ID\> { }

 static class ProductRepository implements Repository\<Product, Long\> { }

 public static void main(String\[\] args) { _// 末尾的 { } 表示创建一个匿名子类，而不是直接创建 TypeRef 对象_ TypeRef\<List\<Product\>\> listRef = new TypeRef\<List\<Product\>\>() { }; TypeRef\<Map\<String, List\<Long\>\>\> mapRef = new TypeRef\<\>() { }; System.out.println("listRef -\> " + listRef.getType()); System.out.println("mapRef -\> " + mapRef.getType()); System.out.println("匿名子类的父类声明 -\> " + listRef.getClass().getGenericSuperclass());

 _// 同样的原理：从“类的声明”中读出 Repository\<Product, Long\>_ Type repo = ProductRepository.class.getGenericInterfaces()\[0\]; System.out.println("ProductRepository 实现的接口 -\> " + repo); }

}

### 运行结果：

listRef -\> java.util.List\<SuperTypeTokenDemo$Product\> mapRef -\> java.util.Map\<java.lang.String, java.util.List\<java.lang.Long\>\> 匿名子类的父类声明 -\> SuperTypeTokenDemo$TypeRef\<java.util.List\<SuperTypeTokenDemo$Product\>\> ProductRepository 实现的接口 -\> SuperTypeTokenDemo$Repository\<SuperTypeTokenDemo$Product, java.lang.Long\>

### 把整个过程画成时序图（以 Jackson 为例）：

你的代码 javac TypeReference ObjectMapper

构造器

编译 new TypeReference＜List＜ProductResponse＞＞

匿名子类

| 生成匿名类的 class 文件，父类声明写入 Signature 属性运行时创建匿名子类对象，先执行父类构造器 |  | getClass().getGenericSuperclass()取出类型实参List＜ProductResponse＞ 并保存 |
| --- | --- | --- |
| readValue(json, typeRef) |  | getClass().getGenericSuperclass()取出类型实参List＜ProductResponse＞ 并保存 |
| 按 List＜ProductResponse＞ 反序列化，元素是 ProductResponse |  |  |

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

Spring 的 ParameterizedTypeReference\<T\> 是同样的设计，用于 RestClient、RestTemplate、WebClient 这些 HTTP 客户端。调用一个返回商品列表的外部接口（第 57 章）时这样写：

**Java**

List\<ProductResponse\> products = restClient.get() .uri("/api/products")

 .retrieve() .body(new ParameterizedTypeReference\<List\<ProductResponse\>\>() { });

RestClient 的 ResponseSpec 同时提供了 \<T\> T body(Class\<T\> bodyType) 和 \<T\> T body(ParameterizedTypeReference\<T\> bodyType) 两个重载。笔者用 Spring Framework 6.2.19 的 RestClient 对接 JDK 自带的 HttpServer 实测： body(List.class) 得到的元素是

java.util.LinkedHashMap ，与 Jackson 的调试训练一模一样；换成上面的 ParameterizedTypeReference 写法后，元素就是 ProductResponse。

SuperTypeTokenDemo 的最后一行揭示了框架“知道你的实体类型”的秘密： ProductRepository.class.getGenericInterfaces() 读出了 Repository\<Product, Long\> 。Spring Data 正是 这样从 interface ProductRepository extends CrudRepository\<Product, Long\> 中得知实体是 Product、主 键是 Long 的；MyBatis-Plus 这类增强框架的 BaseMapper\<T\> 也是用同样的方法找到实体类。哪些泛型信息 在运行时还能读到，可以总结成一张表：

| **泛型出现的位置** | **例子** | **运行时能否读到类型实参** |
| --- | --- | --- |
| 类、接口声明中的父类型 | class ProductRepository implementsRepository\<Product, Long\> | 能： getGenericSuperclass() 、getGenericInterfaces() |
| 字段、方法参数与返回值的声明 | private List\<Product\> items 、 T get() | 能： getGenericType() 、getGenericReturnType() |
| 对象实例 | new ArrayList\<Product\>() | 不能 |
| 局部变量 | List\<Product\> list = ... | 不能 |

**常见错误** **在泛型方法里创建 TypeReference** 有人想把 TypeReference 封装进工具方法，写成 static \<T\> List\<T\> parseList(String json) ，方法 体中用 new TypeReference\<List\<T\>\>() { } 。这样的匿名子类，父类声明里记录的是 TypeReference\<List\<T\>\> ，T 只是一个类型变量，并不是 ProductResponse，Jackson 只能把它当作 Object 处理，结果又得到 LinkedHashMap，而且**连 unchecked 警告都没有**。匿名子类必须在“类型 已经完全确定”的地方创建；需要通用封装时，让调用方传入 Class\<T\> ，再用 TypeFactory 构造类 型。练习 10-15 会完整地复现并修复这个问题。

### 10.7.6 桥方法 ADVANCED

擦除还带来一个隐蔽的问题。 Comparator\<T\> 的方法是 compare(T a, T b) ，擦除后变成 compare(Object, Object) ；而实现类写的是 compare(Product, Product) 。在字节码层面，两个方法的参数类型不同，后者并 没有覆盖前者，多态岂不是失效了？编译器的解决办法是自动生成一个**桥方法（Bridge Method）**：

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

**ch10/BridgeMethodDemo.java** **Java**

import java.lang.reflect.Method; import java.util.Comparator;

public class BridgeMethodDemo { record Product(Long id, String name) {

 }

 static class ProductNameComparator implements Comparator\<Product\> { @Override

 public int compare(Product a, Product b) { return a.name().compareTo(b.name());

 } }

 @SuppressWarnings({"rawtypes", "unchecked"}) public static void main(String\[\] args) {

 for (Method m : ProductNameComparator.class.getDeclaredMethods()) { String type = m.getParameterTypes()\[0\].getSimpleName(); String signature = "compare(" + type + ", " + type + ")"; System.out.println(signature + " isBridge=" + m.isBridge()); }

 Comparator raw = new ProductNameComparator(); _// 原始类型：绕过编译期检查_ raw.compare("A1001", "A1002"); _// 运行时进入的是桥方法_ }

}

### 运行结果（ getDeclaredMethods 不保证顺序，你的输出顺序可能不同）：

compare(Product, Product) isBridge=false compare(Object, Object) isBridge=true

Exception in thread "main" java.lang.ClassCastException: class java.lang.String cannot be cast to class BridgeMethodDemo$Product (java.lang.String is in module java.base of loader 'bootstrap'; BridgeMethodDemo$Product is in unnamed module of loader 'app')

at BridgeMethodDemo$ProductNameComparator.compare(BridgeMethodDemo.java:8)

at BridgeMethodDemo.main(BridgeMethodDemo.java:23)

### 我们只写了一个 compare，反射却找到了两个。用 javap -c -p

### 'BridgeMethodDemo$ProductNameComparator' 查看那个多出来的方法：

 public int compare(java.lang.Object, java.lang.Object); Code:

 0: aload\_0 1: aload\_1

 2: checkcast #8 // class BridgeMethodDemo$Product 5: aload\_2

 6: checkcast #8 // class BridgeMethodDemo$Product 9: invokevirtual #19 // Method compare: (LBridgeMethodDemo$Product;LBridgeMethodDemo$Product;)I

 12: ireturn

### 桥方法做的事情很简单：把两个 Object 参数强转成 Product，再调用我们写的 compare(Product,

### Product) 。框架代码通过 Comparator 接口调用 compare(Object, Object) 时，进入的是桥方法，再被“桥 接”到真正的实现，多态得以保持。用 javap -v 查看，它带有 ACC\_BRIDGE, ACC\_SYNTHETIC 标志，表示 “由编译器生成的桥方法”。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

桥方法在 JDK 和框架里随处可见：10.6.5 节 LocalDate 那个参数为 Object 的 `compareTo` 、Jackson 的 TypeReference 类中的 `compareTo(java.lang.Object)` ，都是桥方法；子类方法用协变返回类型覆盖父类方 法时，编译器同样会生成桥方法，Spring Data 的 `Page<T>` 接口中就有两个分别返回 Slice 和 Streamable 的 `map` 桥方法。

**调试训练** **堆栈指向类声明那一行** **现象（Symptom）**：上面程序的异常堆栈中， `ProductNameComparator.compare` 一帧的行号是第 8 行，可第 8 行是 `static class ProductNameComparator implements ...` 这句类声明，根本没有可执行 的代码。

**错误信息（Error Message）**：

```
at BridgeMethodDemo$ProductNameComparator.compare(BridgeMethodDemo.java:8)at BridgeMethodDemo.main(BridgeMethodDemo.java:23)
```

**可能原因（Possible Causes）**：1. 源代码与运行的 class 文件版本不一致，行号错位；2. 这一帧是编 译器生成的方法。

**排查过程（Investigation）**：1. 重新编译后问题依旧，排除原因 1。2. 用 `javap -p` 查看该类，发现有 两个 compare，其中参数为 Object 的那个是桥方法，编译器把它的行号记为类声明所在的行。3. 桥方 法的第一件事就是 checkcast，异常正是在这里抛出的：有人用原始类型的 Comparator 传入了两个 String。

**根本原因（Root Cause）**：原始类型绕过了编译期检查，错误类型的参数一路畅通地进入桥方法，在桥 方法的强制转换处失败。

**修复（Fix）**：

**Java**

`Comparator<Product> byName = new` `ProductNameComparator();` ` // byName.compare("A1001", "A1002");    //  `_恢复泛型后，这种调用在编译期就会被拒绝_

**预防（Prevention）**：看到堆栈中某个方法的行号落在类声明那一行，就想到桥方法以及“有错误类型 的数据混了进来”，再顺着上一帧找到传入数据的地方。框架处理注解时也要考虑桥方法：Spring 提供 了 `BridgeMethodResolver` ，从桥方法找到真正被调用的那个方法，再去读它上面的注解。

### 10.8 原始类型 raw type 与 unchecked 警告 SHOULD KNOW

### 10.8.1 原始类型从哪里来

**原始类型（raw type）** 指使用泛型类或泛型接口时不写类型实参，例如 `List` 、 `Comparator` 、 `Class` 。它的 存在只有一个理由：兼容 Java 5 之前的老代码。Java 语言规范明确提醒，原始类型只为兼容而保留，新代码 不应该使用。

你仍然会在这些地方遇到它：公司里多年前写的老模块、一些年代久远的第三方库、同事忘了写尖括号的代 码，以及“为了让编译通过随手删掉类型实参”的修改。原始类型最大的危害，是它让编译器放弃了检查，把 错误推迟到运行时，并且推迟到离原因很远的地方。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

## 10.8.2 堆污染：错误在远处爆发

### 堆污染（Heap Pollution） 指一个参数化类型的变量，实际指向了一个不符合该类型的对象，例如一个 List\<Long\> 里混进了 String。堆污染本身不会立刻报错，它像一颗定时炸弹，等到某段代码按 Long 取出元 素时才会爆炸。

### 调试训练 raw type 导致运行时 ClassCastException

### 现象（Symptom）：首页“热门商品”接口突然返回 500。运营同学刚刚修改过热门商品的配置，新 配置是 1001, 1002, 10O3, 1004 。下面的程序模拟了这段逻辑：

**ch10/RawTypeBug.java** **Java**

import java.util.ArrayList; import java.util.List;

public class RawTypeBug { _/\*\* 老代码（写于没有泛型的年代）：从“热门商品”配置中解析商品 id \*/_

 static List loadHotProductIds(String config) { List ids = new ArrayList();

 for (String part : config.split(",")) { String text = part.strip();

 try { ids.add(Long.valueOf(text));

 } catch (NumberFormatException e) { ids.add(text); _// 解析不了的先原样放着，“以后再处理”_ }

 } return ids;

 }

 public static void main(String\[\] args) { List\<Long\> hotIds = loadHotProductIds("1001, 1002, 10O3, 1004"); _// 混进了字母 O_ System.out.println("热门商品数量：" + hotIds.size());

 for (Long id : hotIds) { System.out.println("加载商品详情：id=" + id);

 } }

}

### 错误信息（Error Message）：

Note: RawTypeBug.java uses unchecked or unsafe operations. Note: Recompile with -Xlint:unchecked for details.

热门商品数量：4 加载商品详情：id=1001

加载商品详情：id=1002 Exception in thread "main" java.lang.ClassCastException: class java.lang.String cannot be cast to class java.lang.Long (java.lang.String and java.lang.Long are in module java.base of loader 'bootstrap')

at RawTypeBug.main(RawTypeBug.java:22)

### 可能原因（Possible Causes）：1. 配置格式错误；2. 解析逻辑把非法数据放进了列表；3. 某处强制转 换写错了。

### 排查过程（Investigation）：1. 第 22 行是 for (Long id : hotIds) ，没有写任何强转，这正是编译

### 器插入的 checkcast 失败了（10.7.1 节）：列表里有一个元素不是 Long。2. 列表在解析阶段就已经

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

### “坏了”，但出错的位置在使用阶段，要往回找“是谁放进去的”。3. 用 -Xlint:unchecked 重新编 译，看清编译器具体在担心什么：

RawTypeBug.java:11: warning: \[unchecked\] unchecked call to add(E) as a member of the raw type List ids.add(Long.valueOf(text));

 ^ where E is a type-variable:

 E extends Object declared in interface List RawTypeBug.java:13: warning: \[unchecked\] unchecked call to add(E) as a member of the raw type List ids.add(text); // 解析不了的先原样放着，“以后再处理” ^

 where E is a type-variable: E extends Object declared in interface List

RawTypeBug.java:20: warning: \[unchecked\] unchecked conversion List\<Long\> hotIds = loadHotProductIds("1001, 1002, 10O3, 1004"); // 混进了字母 O ^

 required: List\<Long\> found: List

3 warnings

4. 在真实项目中，往集合里放数据的地方可能有很多处。一个快速定位的技巧是临时把集合换成**类型检**

### 查集合：把第 7 行改为 List ids = Collections.checkedList(new ArrayList(), Long.class); （并 导入 java.util.Collections ），它会在每次 add 时检查元素类型，让错误在“放进去”的那一刻 就暴露：

Exception in thread "main" java.lang.ClassCastException: Attempt to insert class java.lang.String element into collection with element type class java.lang.Long

at java.base/java.util.Collections$CheckedCollection.typeCheck(Collections.java:3356) at java.base/java.util.Collections$CheckedCollection.add(Collections.java:3404) at RawTypeBug.loadHotProductIds(RawTypeBug.java:14)

at RawTypeBug.main(RawTypeBug.java:21)

### 堆栈直接指向了 ids.add(text) 那一行（多了一行 import，所以行号是 14）。

### 根本原因（Root Cause）：老方法返回原始类型 List，并且把解析失败的字符串“原样放进”了列表；

### 调用方用 List\<Long\> 接收时只得到一个 unchecked 警告，谁也没有在意。原始类型让编译器无法阻止 String 进入一个 List\<Long\> ，错误一直潜伏到遍历时才爆发。

### 修复（Fix）：给老方法加上类型实参，并且明确处理非法数据，而不是把它塞进列表：

**Java**

static List\<Long\> loadHotProductIds(String config) { List\<Long\> ids = new ArrayList\<\>();

 for (String part : config.split(",")) { String text = part.strip();

 try { ids.add(Long.valueOf(text));

 } catch (NumberFormatException e) { _// 跳过非法配置并记录日志（第 36 章），而不是把 String 放进 List\<Long\>_ System.out.println("忽略非法的商品 id 配置：" + text);

 } }

 return ids; }

### 修改后，如果有人再试图 ids.add(text) ，编译器会直接报错。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

**预防（Prevention）**：新代码禁止使用原始类型；修改老代码时，顺手把原始类型改成参数化类型；不 要忽略 “uses unchecked or unsafe operations” 这条 Note，定期用 `-Xlint:unchecked` 、 - `Xlint:rawtypes` 检查；排查“没有强转的那一行抛出 ClassCastException”时，第一个怀疑对象就是堆 污染。

### 10.8.3 正确对待 unchecked 警告

**unchecked 警告**的含义是：“这里的类型安全我无法验证，出了问题后果自负。”javac 默认只用一句 Note 汇总，加上 `-Xlint:unchecked` 才会列出每一处； `-Xlint:rawtypes` 会列出每一个原始类型。第 18 章学习 Maven 后，可以在 maven-compiler-plugin 中统一开启这些检查。

`@SuppressWarnings("unchecked")` 可以关闭警告，但它不是用来“消除烦人提示”的，而是用来表达“我已 经证明这里是安全的”。JDK 的 ArrayList 就是一个正当的例子：内部用 `Object[] elementData` 存放元素 （泛型数组无法创建），取出时转换成 E。因为放进数组的只可能是 E，这个转换一定成功，所以那个只有一 行的取元素方法上标注了 `@SuppressWarnings("unchecked")` 。

**最佳实践** **对待 unchecked 警告的规则**

1. **新代码中不出现原始类型**： `List` 、 `Map` 、 `Comparator` 、 `Class` 都写上类型实参；不关心具体类型时 用 ? ，例如 `Class<?>` 、 `List<?>` 。
2. **每一个 unchecked 警告都要么消除，要么证明安全**。能通过加类型实参、改用 TypeReference 消 除的，就消除它。
3. `@SuppressWarnings` **的范围越小越好**：加在一个局部变量声明或一个很短的方法上，绝不加在整个类 上，并写一行注释说明为什么安全。
4. **让构建帮你把关**：团队可以约定“零警告”，在构建中开启 `-Xlint:all` ，甚至用 `-Werror` 把警告当 作错误，让问题在合并代码之前就被发现（第 53 章 CI）。

### 10.9 后端实战：通用分页、通用仓储与通用转换器 MUST KNOW

本节把前面学到的泛型类、泛型接口、有界类型和通配符组合起来，为 MiniMall 写三个真正通用的组件：分 页响应 `PageResponse<T>` 、仓储 `Repository<T, ID>` 与内存实现 `InMemoryRepository` 、转换器 `Converter<S, T>` 。它们在后端分层中的位置如下：

| Java 后端开发完整自学教材 · 第一卷（中） |  |  | 第 10 章 泛型 |
| --- | --- | --- | --- |
|  | 直接返回  |  | PageResponse\<ProductResponse\> ，需要控制状态码时包进 |
| **Controller 层** | **Controller 层** | **Controller 层** | **Controller 层** |
|  |  | ResponseEntity\<T\> | （第 31 章） |

### 返回 PageResponse\<ProductResponse\> ：业务规则，调用仓储与转换 Service 层

器

### Converter\<Product, ProductResponse\> ：实体转换为 DTO，隐藏内 Converter

部字段

### Repository\<Product, Long\> ：本章是 InMemoryRepository ，第 33 Repository 层

章换成 ProductMapper

### 存储 Map\<Long, Product\> ：内存中的“表”，第 19 章起换成 MySQL

### 本节的代码组织成一个小项目，包名遵循全书约定，目录结构如下：

src/com/example/minimall/ ├── GenericInfraDemo.java 演示入口

├── common/PageResponse.java 通用分页响应 ├── repository/Identifiable.java “有主键”的约定

├── repository/Repository.java 通用仓储接口 ├── repository/InMemoryRepository.java

├── converter/Converter.java 通用转换器接口 ├── converter/ProductConverter.java

├── entity/Product.java、ProductStatus.java └── dto/ProductResponse.java

## 10.9.1 通用分页 PageResponse\<T\>

### 第 5 章推导过分页公式，本书约定的分页响应格式是 PageResponse\<T\>(List\<T\> items, int page, int size, long total, int totalPages) 。现在把它完整实现出来：

**src/com/example/minimall/common/PageResponse.java** **Java**

package com.example.minimall.common;

import java.util.ArrayList; import java.util.List;

import java.util.function.Function;

_/\*\* 通用分页响应：items 的元素类型由 T 决定，page 从 1 开始 \*/_ public record PageResponse\<T\>(List\<T\> items, int page, int size, long total, int totalPages) {

 public PageResponse { if (page \< 1 \|\| size \< 1 \|\| total \< 0) {

 throw new IllegalArgumentException( "非法的分页参数：page=" + page + ", size=" + size + ", total=" + total); }

 items = List.copyOf(items); _// 防御性复制：调用方拿到后改不动_ }

 _/\*\* 静态工厂：根据 total 计算总页数（第 5 章的向上取整公式） \*/_ public static \<T\> PageResponse\<T\> of(List\<T\> items, int page, int size, long total) { if (size \< 1) {

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 throw new IllegalArgumentException("size 必须大于 0：" + size); }

 int totalPages = (int) ((total + size - 1) / size); return new PageResponse\<\>(items, page, size, total, totalPages);

 }

 _/\*\* 内存分页：从完整列表中截取第 page 页（数据库分页见第 38 章） \*/_ public static \<T\> PageResponse\<T\> slice(List\<? extends T\> all, int page, int size) { if (page \< 1 \|\| size \< 1) {

 throw new IllegalArgumentException("page 和 size 都必须大于 0"); }

 long offset = (long) (page - 1) \* size; if (offset \>= all.size()) {

 return of(List.of(), page, size, all.size()); }

 int from = (int) offset; int to = Math.min(from + size, all.size());

 return of(List.copyOf(all.subList(from, to)), page, size, all.size()); }

 _/\*\* 把 PageResponse\<T\> 转换成 PageResponse\<R\>，分页信息保持不变 \*/_ public \<R\> PageResponse\<R\> map(Function\<? super T, ? extends R\> mapper) {

 List\<R\> mapped = new ArrayList\<\>(items.size()); for (T item : items) {

 mapped.add(mapper.apply(item)); }

 return new PageResponse\<\>(mapped, page, size, total, totalPages); }

}

### 这个不到 50 行的 record 用到了本章的大部分知识：

- **泛型 record + 紧凑构造器**：紧凑构造器（第 8 章）校验分页参数，并用 List.copyOf 做防御性复制。 返回给调用方的列表不可修改，而且 List.copyOf 遇到 null 元素会直接抛出 NPE，从源头上杜绝“列表 里混进 null”。
- **静态泛型工厂 of** ：自己声明 \<T\> ，总页数由 total 和 size 计算出来，调用方不可能传入一个自相矛盾的

### totalPages。

- **slice(List\<? extends T\> all, ...)** ：all 只被读取，是生产者，所以用 ? extends T 。超出最后一页时 返回空列表，而不是抛异常（第 5 章讨论过这个约定）。
- **\<R\> PageResponse\<R\> map(Function\<? super T, ? extends R\> mapper)** ：这是本节最重要的一个签名。 Function\<T, R\> 是 JDK 自带的泛型函数式接口，“输入 T、输出 R”（第 12 章详解）。mapper 消费 T，所以入参是 ? super T ；mapper 生产 R，所以出参是 ? extends R ，这正是 PECS。有了它， Service 层可以把 PageResponse\<Product\> 一行转换成 PageResponse\<ProductResponse\> 。Spring Data 的 Page\<T\> 接口中有一个签名完全相同的方法： \<U\> Page\<U\> map(Function\<? super T, ? extends U\> converter) 。

## 10.9.2 通用仓储 Repository\<T, ID\> 与 InMemoryRepository

### 通用仓储要用实体的主键作为 Map 的 key，可它怎么知道“主键是哪个字段”？办法是定义一个约定，让实

### 体实现它：

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

**src/com/example/minimall/repository/Identifiable.java** **Java**

package com.example.minimall.repository;

_/\*\* 有主键的对象：实体实现它，通用仓储才知道“用什么做 key” \*/_

| public | interface | Identifiable\<ID\> { |
| --- | --- | --- |
| ID | getId(); |  |
| } |  |  |

**src/com/example/minimall/repository/Repository.java** **Java**

package com.example.minimall.repository;

import java.util.ArrayList; import java.util.List;

import java.util.Optional; import java.util.function.Predicate;

_/\*\* 通用仓储接口：T 是实体类型，ID 是主键类型（与 Spring Data 的 CrudRepository 同构） \*/_ public interface Repository\<T, ID\> {

 T save(T entity);

 Optional\<T\> findById(ID id);

 List\<T\> findAll();

 boolean deleteById(ID id);

 long count();

 _/\*\* 默认方法：按条件查询。参数是 Predicate\<? super T\>，针对父类型写的条件也能用 \*/_ default List\<T\> findAll(Predicate\<? super T\> condition) {

 List\<T\> result = new ArrayList\<\>(); for (T entity : findAll()) {

 if (condition.test(entity)) { result.add(entity);

 } }

 return List.copyOf(result); }

}

**src/com/example/minimall/repository/InMemoryRepository.java** **Java**

package com.example.minimall.repository;

import java.util.LinkedHashMap; import java.util.List;

import java.util.Map; import java.util.Objects;

import java.util.Optional;

_/\*\* 通用内存仓储：任何实现了 Identifiable\<ID\> 的实体都能直接复用 \*/_ public class InMemoryRepository\<T extends Identifiable\<ID\>, ID\>

 implements Repository\<T, ID\> { private final Map\<ID, T\> store = new LinkedHashMap\<\>(); _// 保持插入顺序_

 @Override public T save(T entity) {

 Objects.requireNonNull(entity, "entity 不能为空"); ID id = Objects.requireNonNull(entity.getId(), "id 不能为空"); _// 有上界才能调用 getId_ store.put(id, entity); _// id 已存在时覆盖，相当于“更新”_

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 return entity; }

 @Override public Optional\<T\> findById(ID id) {

 return Optional.ofNullable(store.get(id)); }

 @Override public List\<T\> findAll() {

 return List.copyOf(store.values()); }

 @Override public boolean deleteById(ID id) {

 return store.remove(id) != null; }

 @Override public long count() {

 return store.size(); }

}

### 重点理解类声明 InMemoryRepository\<T extends Identifiable\<ID\>, ID\> ：

- **两个类型参数互相关联**：T 的上界 Identifiable\<ID\> 中又用到了 ID。它的含义是“T 必须是一个主键类 型为 ID 的实体”。 InMemoryRepository\<Product, Long\> 合法，因为 Product 实现了 Identifiable\<Long\> ； InMemoryRepository\<Product, String\> 会被编译器拒绝，因为 Product 的主键不 是 String。
- **上界带来了能力**：正是因为有了这个上界， save 里才能调用 entity.getId() ，并且编译器知道它的返回 类型就是 ID，可以直接作为 Map\<ID, T\> 的 key。
- **Optional\<T\> findById(ID id)** ：Optional 本身也是一个泛型类，表示“可能有值，也可能没有”，比返

### 回 null 更明确（第 13 章）。

- **默认方法 findAll(Predicate\<? super T\> condition)** ： Predicate\<T\> 是 JDK 的“判断条件”接口（第

### 12 章）。参数用 ? super T ，所以一个 Predicate\<Object\> （例如“非 null”）也能用来筛选 Product。写在接口里的默认方法（第 8 章），所有实现类都自动获得。

- **返回 List.copyOf(...)** ：调用方拿到的是不可修改的副本，无法绕过仓储直接改动内部的 Map（第 9 章 迷你项目的同一原则）。

## 10.9.3 通用转换器 Converter\<S, T\>

**src/com/example/minimall/converter/Converter.java** **Java**

package com.example.minimall.converter;

import java.util.ArrayList; import java.util.List;

_/\*\* 通用转换器：S 是源类型，T 是目标类型（与 Spring 的 Converter\<S, T\> 含义相同） \*/_ @FunctionalInterface

public interface Converter\<S, T\> { T convert(S source);

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 _/\*\* 批量转换：参数是 List\<? extends S\>，S 的子类型列表也能转换 \*/_ default List\<T\> convertAll(List\<? extends S\> sources) {

 List\<T\> result = new ArrayList\<\>(sources.size()); for (S source : sources) {

 result.add(convert(source)); }

 return result; }

 _/\*\* 组合：先 S → T，再 T → U（签名与 Spring Converter 的 andThen 相同） \*/_ default \<U\> Converter\<S, U\> andThen(Converter\<? super T, ? extends U\> after) { return source -\> after.convert(convert(source));

 } }

**src/com/example/minimall/converter/ProductConverter.java** **Java**

package com.example.minimall.converter;

import com.example.minimall.dto.ProductResponse; import com.example.minimall.entity.Product;

_/\*\* 实现泛型接口时给出全部类型实参：Product → ProductResponse \*/_ public class ProductConverter implements Converter\<Product, ProductResponse\> { @Override

 public ProductResponse convert(Product p) { boolean inStock = p.getStock() \> 0;

 return new ProductResponse(p.getId(), p.getName(), p.getPrice(), inStock); }

}

- **@FunctionalInterface** ：声明“这个接口只有一个抽象方法”，因此可以用 Lambda 实现（第 12 章）， 编译器也会帮你检查这一点。
- **convertAll(List\<? extends S\> sources)** ：如果某天出现了 Product 的子类， List\<子类\> 也能交给

### Converter\<Product, ...\> 批量转换。

- **andThen(Converter\<? super T, ? extends U\> after)** ：组合两个转换器。after 消费前一步的输出 T （super），生产最终结果 U（extends）。javap 显示 Spring 的 Converter 接口也有一个签名完全相同 的默认方法 andThen 。

### 实体、枚举和 DTO 都很简单。实体实现 Identifiable\<Long\> ，DTO 用 record：

**src/com/example/minimall/entity/Product.java** **Java**

package com.example.minimall.entity;

import com.example.minimall.repository.Identifiable; import java.math.BigDecimal;

_/\*\* 商品实体（内存版）：实现 Identifiable\<Long\>，主键类型是 Long \*/_ public class Product implements Identifiable\<Long\> {

 private final Long id; private final String name;

 private final BigDecimal price; private final int stock;

 private final ProductStatus status;

 public Product(Long id, String name, BigDecimal price, int stock, ProductStatus status) {

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 this.id = id; this.name = name;

 this.price = price; this.stock = stock;

 this.status = status; }

 @Override public Long getId() {

 return id; }

 public String getName() { return name;

 }

 public BigDecimal getPrice() { return price;

 }

 public int getStock() { return stock;

 }

 public ProductStatus getStatus() { return status;

 } }

**src/com/example/minimall/entity/ProductStatus.java** **Java**

package com.example.minimall.entity;

public enum ProductStatus { ON\_SALE, OFF\_SALE }

**src/com/example/minimall/dto/ProductResponse.java** **Java**

package com.example.minimall.dto;

import java.math.BigDecimal;

_/\*\* 商品响应 DTO：只暴露前端需要的字段 \*/_ public record ProductResponse(Long id, String name, BigDecimal price, boolean inStock) { }

## 10.9.4 把它们组装起来

**src/com/example/minimall/GenericInfraDemo.java** **Java**

package com.example.minimall;

import static com.example.minimall.entity.ProductStatus.OFF\_SALE; import static com.example.minimall.entity.ProductStatus.ON\_SALE;

import com.example.minimall.common.PageResponse; import com.example.minimall.converter.Converter; import com.example.minimall.converter.ProductConverter; import com.example.minimall.dto.ProductResponse; import com.example.minimall.entity.Product; import com.example.minimall.repository.InMemoryRepository; import java.math.BigDecimal;

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

import java.util.ArrayList; import java.util.Comparator;

import java.util.List;

public class GenericInfraDemo { public static void main(String\[\] args) {

 InMemoryRepository\<Product, Long\> repo = new InMemoryRepository\<\>(); repo.save(new Product(1001L, "iPhone 15", price("5999.00"), 50, ON\_SALE)); repo.save(new Product(1002L, "AirPods Pro", price("1899.00"), 0, ON\_SALE)); repo.save(new Product(1003L, "机械键盘", price("399.00"), 120, ON\_SALE)); repo.save(new Product(1004L, "手机壳", price("59.00"), 300, OFF\_SALE)); repo.save(new Product(1005L, "显示器", price("1299.00"), 8, ON\_SALE));

 _// 1. 按 id 查询：返回 Optional\<Product\>，表示“可能查不到”（第 13 章详解）_ String found = repo.findById(1003L).map(Product::getName).orElse("无"); String missing = repo.findById(9999L).map(Product::getName).orElse("无"); System.out.println("1003 -\> " + found + "，9999 -\> " + missing);

 _// 2. 条件查询 + 排序 + 内存分页：在售商品按价格从高到低，每页 2 条，取第 2 页_ List\<Product\> onSale =

 new ArrayList\<\>(repo.findAll(p -\> p.getStatus() == ON\_SALE)); onSale.sort(Comparator.comparing(Product::getPrice).reversed()); PageResponse\<Product\> page = PageResponse.slice(onSale, 2, 2);

 _// 3. PageResponse\<Product\> → PageResponse\<ProductResponse\>_ ProductConverter converter = new ProductConverter(); PageResponse\<ProductResponse\> response = page.map(converter::convert); System.out.println("第 " + response.page() + "/" + response.totalPages() + " 页，共 " + response.total() + " 条");

 for (ProductResponse r : response.items()) { System.out.println(" " + r);

 }

 _// 4. 转换器组合：Product → ProductResponse → 一行展示文本_ Converter\<Product, String\> toLine = converter.andThen( r -\> r.name() + "（" + (r.inStock() ? "有货" : "缺货") + "）"); System.out.println(toLine.convertAll(repo.findAll())); }

 private static BigDecimal price(String value) { return new BigDecimal(value);

 } }

### 在项目根目录（src 的上一级）用 Git Bash 编译并运行：

**Shell**

javac -encoding UTF-8 -d out $(find src -name "\*.java") java -cp out com.example.minimall.GenericInfraDemo

### 运行结果：

1003 -\> 机械键盘，9999 -\> 无 第 2/2 页，共 4 条

 ProductResponse\[id=1005, name=显示器, price=1299.00, inStock=true\] ProductResponse\[id=1003, name=机械键盘, price=399.00, inStock=true\] \[iPhone 15（有货）, AirPods Pro（缺货）, 机械键盘（有货）, 手机壳（有货）, 显示器（有货）\]

### 跟着数据走一遍：

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

1. **查询**： findById 返回 Optional\<Product\> ；它的 map(Product::getName) 又是一个泛型方法，签名是 \<U\> Optional\<U\> map(Function\<? super T, ? extends U\> mapper) ，把 Optional\<Product\> 变成 Optional\<String\> ，查不到时 orElse 给出默认值。
2. **筛选、排序、分页**： findAll(p -\> p.getStatus() == ON\_SALE) 得到 4 件在售商品，按价格降序后，第 2 页是“显示器、机械键盘”。 PageResponse.slice 的第一个参数是 List\<? extends T\> ，T 被推断为 Product。
3. **转换**： page.map(converter::convert) 中， converter::convert 是方法引用（第 12 章），它被当作

### Function\<Product, ProductResponse\> 传入，于是 R 被推断为 ProductResponse，得到 PageResponse\<ProductResponse\> ，分页信息原样保留。

4. **组合**： converter.andThen(...) 返回 Converter\<Product, String\> ，再用 convertAll 批量转换全部商

### 品。

整段代码中没有一处对象类型的强制转换（分页计算中的 (int) 、 (long) 只是数值转换），也没有一个 unchecked 警告（用 -Xlint:all 编译同样干净），所有类型都由编译器推断和检查。这就是泛型在后端代 码中的理想形态：**通用组件写一次，业务代码在类型安全的前提下随意组合。** 10.12 节的迷你项目会在这套 组件上再加入 User，验证它们的复用能力。

### 10.9.5 读懂 Spring 与 MyBatis 中的泛型签名

### 到这里，你已经具备了读懂框架签名的全部知识。面对一个陌生的泛型签名，可以按四个步骤拆解：

1. **找声明**：尖括号写在返回类型之前，是方法自己的类型参数；写在类名或接口名之后，是类的类型参数。
2. **看边界**： extends 后面是对类型的能力要求，例如 E extends ApplicationEvent 。
3. **判角色**：参数中的 ? extends X 是生产者，只读； ? super X 是消费者，只写。
4. **代入**：用你手上的具体类型替换一遍，算出结果类型。

### 下面是你在后续章节一定会遇到的签名，全部来自本书所用版本 jar 包的 javap 输出（为了便于阅读，省略了

### 包名）：

| **签名** | **出处** | **读法** |
| --- | --- | --- |
| public static \<T\>ResponseEntity\<T\> ok(Tbody) | Spring Web | 泛型静态工厂，T 由 body 推断： ResponseEntity.ok(page) 得到ResponseEntity\<PageResponse\<ProductResponse\>\> （第 31 章） |
| \<S extends T\> S save(Sentity) | Spring DataCrudRepository\<T,ID\> | 传入 T 的子类型 S，返回的仍然是 S，调用方不用强转回子类型（练习 10-8） |
| void deleteAll(Iterable\<?extends T\> entities) | Spring DataCrudRepository\<T,ID\> | entities 只被读取，是生产者 |
| \<U\> Page\<U\>map(Function\<? super T, ?extends U\> converter) | Spring DataPage\<T\> | 与 10.9.1 节的 PageResponse.map 完全相同 |
| \<T\> T getMapper(Class\<T\>type) | MyBatis SqlSession | 类型令牌：传入 ProductMapper.class ，得到 ProductMapper（第 33 章） |

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

| **签名** | **出处** | **读法** |
| --- | --- | --- |
| `<E> List<E>selectList(Stringstatement, Objectparameter)` | MyBatis `SqlSession` | E 只出现在返回值中，完全由赋值目标推断 |
| `<T> Tbody(ParameterizedTypeReference<T> bodyType)` | Spring Web`RestClient.ResponseSpec` | 超类型令牌，携带完整泛型类型（10.7.5 节） |
| `interfaceApplicationListener<Eextends ApplicationEvent>` | Spring Context | 有界类型：只能监听 ApplicationEvent 的子类型（Spring 事件，第 56、57 章） |
| `<R> Stream<R>map(Function<? super T, ?extends R> mapper)` | JDK `Stream<T>` | 与 PageResponse.map 同一模式（第 12 章） |

以 `<S extends T> S save(S entity)` 为例走一遍四步：

1. 方法自己声明了类型参数 S，同时使用了接口的类型参数 T。
2. 边界 `S extends T` ：S 必须是 T 或 T 的子类型。
3. entity 参数既是输入也被原样返回，没有通配符。
4. 代入 `CrudRepository<User, Long>` ，传入一个 `VipUser` （User 的子类），则 S = VipUser，返回值的类 型也是 VipUser，可以直接调用 VipUser 特有的方法。如果签名写成 `T save(T entity)` ，返回值就只能 是 User，调用方还得自己强转。

**警告** `selectList` **这类“只靠返回值推断”的方法不做任何检查**

`<E> List<E> selectList(...)` 中，E 没有出现在任何参数里，编译器只能从 `List<Product> list =` `sqlSession.selectList("...")` 的赋值目标推断 E = Product。MyBatis 在运行时并不知道你“期望” 的是 Product，它返回的是按 XML 中 `resultType` 或 `resultMap` 映射出来的对象。如果映射配置写错 了，你得到的就是又一个“ `List<Product>` 里装着别的东西”的堆污染，直到使用元素时才抛出 ClassCastException。所以第 33 章推荐使用类型安全的 Mapper 接口（ `List<Product>` `selectByCategory(Long categoryId)` ），而不是直接调用 `selectList` 。

### 10.10 泛型设计的边界：什么时候不该用泛型 SHOULD KNOW

学会了泛型，很容易产生“什么都想通用化”的冲动。以下几种情况，恰恰是不该用、或者不该那样用泛型的 信号。

1. **只有一种用法。** 一个只处理订单的工具方法，写成 `<T> void process(T item)` 不会带来任何好处，只会

让读者多想一层。等第二种、第三种用法真正出现时再提炼，并不晚。

2. **想用一个泛型基类统一所有业务。** 很多项目里都能见到这样的代码：

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

**Java**

```
public abstract class BaseService<T, ID> {
    protected abstract Repository<T, ID> repository();
    public T create(T entity) { return repository().save(entity); }    public T update(T entity) { return repository().save(entity); }
```

 `public` `void` `delete(ID id) { repository().deleteById(id); }` ` //  `_再加上分页、导出、批量导入_`……`_所有_`  Service  `_都继承它_

```
}
```

它看上去消除了重复，但很快就会出问题：创建商品要校验价格，注册用户要检查用户名是否重复，订单根本 不允许“直接 update”，只能按状态机流转（第 8 章）。于是子类不停地重写父类方法，父类又不断加入各 种“钩子”和开关参数，最终谁也说不清一个方法到底会执行什么。这正是第 8 章“组合优于继承”警告过 的局面。

更好的做法是本章 10.9 节的方式：**把真正与业务无关的部分做成通用组件**（Repository、PageResponse、 Converter），**让每个 Service 组合使用它们**，业务规则留在各自的 Service 中，清清楚楚。

3. **类型参数太多。** `Processor<A, B, C, D, E>` 这样的签名，几乎没有人能一次读懂。类型参数超过两三个 时，通常说明一个类承担了太多职责，应该拆分，或者把几个相关的类型合并成一个有含义的 record。
4. **用泛型掩盖设计问题。** 返回值写成 `List<? extends Product>` 、到处使用 `Object` 加强转、用原始类型 “绕过编译错误”，这些都不是在使用泛型，而是在放弃泛型提供的保护。

**开发者思维** **为什么不是所有重复代码都必须抽象？**

10.12 节的 ProductService 和 UserService 会长得有点像：都有创建、查询、分页。要不要再抽一个 `BaseService` 把它们合并？

判断重复是否值得消除，要看它们是**本质相同**，还是**碰巧相似**。分页切片、主键查找、对象转换在所有 业务中都一模一样，这是本质相同，适合做成泛型组件。而“创建商品”和“注册用户”只是此刻碰巧 都只有几行代码，它们背后的业务规则会朝完全不同的方向演化：商品会加上审核、库存预警，用户会 加上验证码、密码强度、风控。过早把它们合并，等于把两段不相干的业务绑在一起，将来修改一处就 要担心另一处。

业界常说的“三次法则”（Rule of Three）可以作为参考：同样的代码出现第三次，并且确认它们因为 同样的原因而变化时，再动手抽象。**错误的抽象比重复的代码更难修复。** 第 55 章讨论 Clean Code 时 还会回到这个话题。

### 10.11 本章练习

### 一、概念题

**练习 10-1**　泛型解决了什么问题？与“全部用 Object 写通用代码”相比，泛型在编译期和运行期分别做了 什么？

**练习 10-2**　解释类型参数、类型实参、参数化类型、原始类型四个术语，并分别指出 `class` `InMemoryRepository<T extends Identifiable<ID>, ID>` 与 `InMemoryRepository<Product, Long> repo = new` `InMemoryRepository<>();` 中哪些部分属于它们。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

### 练习 10-3　为什么 Integer\[\] 是 Number\[\] 的子类型，而 List\<Integer\> 不是 List\<Number\> 的子类型？ 两种设计各自付出了什么代价？

### 练习 10-4　比较 List\<Object\> 、 List\<?\> 、 List\<? extends Object\> 与原始类型 List ：它们各能接收哪 些实参？能否调用 add ？编译器的检查有什么不同？

### 练习 10-5　什么是类型擦除？列举至少 4 条由它带来的限制，并说明为什么 new TypeReference\<List\<Product\>\>() { } 能让 Jackson 拿到完整的 List\<Product\> ，而 List.class 不能。

## 二、代码阅读题

### 练习 10-6　下面的代码中，哪几行无法通过编译？分别说明原因。

**ch10/Ex1006.java** **Java**

import java.util.ArrayList; import java.util.List;

public class Ex1006 { public static void main(String\[\] args) {

 List\<Integer\> ints = new ArrayList\<\>(List.of(1, 2)); List\<? extends Number\> a = ints; _// (1)_ List\<? super Integer\> b = new ArrayList\<Number\>(); _// (2)_ List\<Number\> c = ints; _// (3)_ Number n = a.get(0); _// (4)_ a.add(3); _// (5)_ b.add(3); _// (6)_ Integer i = b.get(0); _// (7)_ Object o = b.get(0); _// (8)_ List\<?\> d = ints; _// (9)_ d.add(null); _// (10)_ }

}

### 练习 10-7　写出下面程序的输出（包括异常发生的位置），并解释每一行的结果。

**ch10/Ex1007.java** **Java**

| import java.util.ArrayList; |  |  |
| --- | --- | --- |
| import java.util.List; |  |  |
| public | class Ex1007 { |  |
| static | class Box | \<T\> { |
|  | private final |  T value; |

 Box(T value) { this.value = value;

 }

 T get() { return value;

 } }

 public static void main(String\[\] args) { Box\<String\> a = new Box\<\>("A1001");

 Box\<Integer\> b = new Box\<\>(42); System.out.println(a.getClass() == b.getClass());

 System.out.println(a.getClass().getSimpleName());

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 List\<String\> names = new ArrayList\<\>(); System.out.println(names instanceof ArrayList\<String\>);

 Object obj = b; @SuppressWarnings("unchecked") Box\<String\> fake = (Box\<String\>) obj; System.out.println("强转成功"); Object v = fake.get(); System.out.println(v); String s = fake.get(); System.out.println(s.length()); }

}

| **练习 10-8**　下面的  | CrudRepo 仿照了 Spring Data 的签名。标注 (1)(2)(3) 的三行能否通过编译？其中的 |  |  |
| --- | --- | --- | --- |
|  | S、T、R 分别被推断为什么类型？写出程序的输出。 |  |  |
| **ch10/Ex1008.java** |  |  | **Java** |

import java.util.ArrayList; import java.util.List;

import java.util.function.Function;

public class Ex1008 { static class User { final String name;

 User(String name) { this.name = name; }

 @Override public String toString() { return "User(" + name + ")"; }

 }

 static class VipUser extends User { VipUser(String name) { super(name); }

 int discountPercent() { return 12;

 } }

 _/\*\* 仿照 Spring Data CrudRepository 的签名 \*/_ interface CrudRepo\<T, ID\> { \<S extends T\> S save(S entity);

 List\<T\> findAll(); }

 static class ListRepo\<T\> implements CrudRepo\<T, Long\> { private final List\<T\> data = new ArrayList\<\>();

 @Override public \<S extends T\> S save(S entity) { data.add(entity);

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 return entity; }

 @Override public List\<T\> findAll() {

 return List.copyOf(data); }

 }

 static \<T, R\> List\<R\> mapAll(List\<? extends T\> source, Function\<? super T, ? extends R\> fn) { List\<R\> result = new ArrayList\<\>(); for (T item : source) {

 result.add(fn.apply(item)); }

 return result; }

 public static void main(String\[\] args) { CrudRepo\<User, Long\> repo = new ListRepo\<\>(); VipUser vip = repo.save(new VipUser("lisi")); _// (1)_ User normal = repo.save(new User("zhangsan")); _// (2)_ System.out.println(vip.discountPercent() + " " + normal);

 Function\<Object, String\> describe = o -\> "对象:" + o; List\<CharSequence\> texts = mapAll(repo.findAll(), describe); _// (3)_ System.out.println(texts);

 } }

| **练习 10-9**　写出下面程序的输出。为什么 System.out.println(ids) |  能正常打印，异常却出现在后面的循 |
| --- | --- |
| 环里？ @SuppressWarnings 在这里起了什么作用？ |  |
| **ch10/Ex1009.java** | **Java** |

import java.util.ArrayList; import java.util.List;

| public | class |  | Ex1009 |  { |  |
| --- | --- | --- | ---: | --- | --- |
| @SuppressWarnings({"rawtypes", "unchecked"}) |  |  |  |  |  |
| static |  | void |  |  | appendLegacy(List list) { |

 list.add("1003"); _// 老接口：id 用字符串传递_ }

 public static void main(String\[\] args) { List\<Long\> ids = new ArrayList\<\>(List.of(1001L, 1002L)); appendLegacy(ids);

 System.out.println("size = " + ids.size()); System.out.println(ids);

 Object last = ids.get(2); System.out.println(last.getClass().getSimpleName()); long sum = 0;

 for (Long id : ids) { sum += id;

 } System.out.println("sum = " + sum); }

}

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

## 三、编程练习

**练习 10-10**　编写泛型方法 groupBy ：接收一个元素集合和一个“提取分组键”的函数，返回 Map\<K, List\<T\>\> ，分组顺序与元素首次出现的顺序一致。签名中请按 PECS 原则使用通配符，并用它把订单按状态 分组、按用户 id 分组。（提示：“提取分组键的函数”可以用 java.util.function.Function 表示，调用时 传入 Order::status 这样的方法引用。）

### 练习 10-11　编写两个重载的 isSorted 方法：一个按元素的自然顺序判断列表是否升序，另一个接收 Comparator。要求第一个方法能接受 List\<LocalDate\> ，第二个方法能用一个 Comparator\<Object\> 判断 List\<Integer\> 。

### 练习 10-12　编写一个泛型类 LruCache\<K, V\> ：容量固定，超出容量时淘汰“最久未被访问”的元素，可 用于缓存热门商品详情。提示：继承 LinkedHashMap\<K, V\> ，使用它“按访问顺序排列”的构造器，并重写 removeEldestEntry 。

## 四、调试练习

### 练习 10-13　统计购物车商品总件数的代码无法编译。请找出原因并修复。

**ch10/CartTotalBug.java** **Java**

import java.util.ArrayList;

public class CartTotalBug { public static void main(String\[\] args) {

 var quantities = new ArrayList\<\>(); _// 购物车中每件商品的数量_ quantities.add(2);

 quantities.add(1); quantities.add(3);

 int total = 0; for (var q : quantities) {

 total += q; }

 System.out.println("商品总件数：" + total); }

}

CartTotalBug.java:11: error: bad operand types for binary operator '+' total += q;

 ^ first type: int

 second type: Object 1 error

### 练习 10-14　下单前要先备份购物车中的商品 id 列表，下面的代码却抛出了异常。请找出原因并修复。

**ch10/BackupBug.java** **Java**

| import |  java.util.ArrayList; |  |
| --- | --- | ---: |
| import |  java.util.Collections; |  |
| import |  java.util.List; |  |
| public | class BackupBug { |  |
| public | static void main(String\[\] args) { |  |
|  | List\<Long\> cartIds = List.of(1001L, 1002L,  | 1003L); |
|  | List\<Long\> backup = new ArrayList | \<\>(cartIds.size()); _// 以为“能放 3 个”_ |

 Collections.copy(backup, cartIds);

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 System.out.println("备份完成：" + backup); }

}

Exception in thread "main" java.lang.IndexOutOfBoundsException: Source does not fit in dest at java.base/java.util.Collections.copy(Collections.java:585)

at BackupBug.main(BackupBug.java:9)

### 练习 10-15　同事封装了一个 JSON 工具方法，希望调用方不用再写 TypeReference。编译没有任何警

### 告，运行却抛出了异常。请找出原因并修复（运行方式与 10.7.5 节相同，需要 Jackson 的 jar 包）。

**ch10/JsonUtilsBug.java** **Java**

import com.fasterxml.jackson.core.type.TypeReference; import com.fasterxml.jackson.databind.ObjectMapper;

import java.util.List;

public class JsonUtilsBug { public record OrderItemResponse(Long productId, String productName, int quantity) { }

 private static final ObjectMapper MAPPER = new ObjectMapper();

 _/\*\* 同事封装的“通用”工具方法：希望调用方不用再写 TypeReference \*/_ static \<T\> List\<T\> parseList(String json) throws Exception {

 return MAPPER.readValue(json, new TypeReference\<List\<T\>\>() { }); }

 public static void main(String\[\] args) throws Exception { String json = """

 \[{"productId":1001,"productName":"机械键盘","quantity":2}\] """;

 List\<OrderItemResponse\> items = parseList(json); int count = 0;

 for (OrderItemResponse item : items) { count += item.quantity();

 } System.out.println("商品总件数：" + count);

 } }

Exception in thread "main" java.lang.ClassCastException: class java.util.LinkedHashMap cannot be cast to class JsonUtilsBug$OrderItemResponse (java.util.LinkedHashMap is in module java.base of loader 'bootstrap'; JsonUtilsBug$OrderItemResponse is in unnamed module of loader 'app')

at JsonUtilsBug.main(JsonUtilsBug.java:22)

### 练习 10-16　通知服务新增了一个“给订单买家发送发货通知”的方法后，整个类无法编译。请找出原因并 修复。

**ch10/NoticeService.java** **Java**

import java.util.List;

public class NoticeService { record User(Long id, String email) {

 }

 record Order(String orderNo, Long userId) { }

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 ` /**  `_给一批用户发送营销邮件_`  */ ` `public` `void` `send(List<User> users) {`

`         System.out.println( `"发送营销邮件："`  + users.size() +  `" 人"`);` }

 ` /**  `_给一批订单的买家发送发货通知_`  */ ` `public` `void` `send(List<Order> orders) {`

`         System.out.println( `"发送发货通知："`  + orders.size() +  `" 单"`);` }

```
}
NoticeService.java:16: error: name clash: send(List<Order>) and send(List<User>) have the same erasure    public void send(List<Order> orders) {
                ^1 error
```

### 五、实践任务

**练习 10-17**　用 `javap` 亲自验证本章关于擦除的三个结论，并写一份简短的观察记录：（1）对 `Box` 执行 `javap -s` ，对比每个方法的泛型签名与 descriptor；（2）对 `ErasureBytecode` 执行 `javap -c` ，找到编译 器插入的 checkcast；（3）对 `BridgeMethodDemo$ProductNameComparator` 执行 `javap -v` ，找到桥方法及其 访问标志。另外，用 `-Xlint:unchecked` 和 `-Xlint:rawtypes` 重新编译 10.1.1 节的 RawListDemo，记录编 译器指出了哪些问题。

**练习 10-18**　签名阅读训练：任选 8 个 JDK 或框架中的泛型方法，按 10.9.5 节的四个步骤做一张分析表， 列出“类型参数声明、边界、每个参数的生产者或消费者角色、代入 MiniMall 类型后的结果”。JDK 部分现 在就能用 `javap java.util.Collections` 或 IDEA 的“查看源码”（Ctrl+B）完成；Spring、MyBatis 部分 可以在第 30 章创建 Spring Boot 项目之后补上。建议至少包含 `Collections.sort` 、 `Collections.max` 、 `List.copyOf` 、 `Map.computeIfAbsent` 、 `Optional.map` 和 `Comparator.comparing` 。

### 10.12 迷你项目：通用内存仓储与分页工具

### 10.12.1 需求

在 10.9 节通用组件的基础上，为 MiniMall 实现“商品管理”和“用户管理”两个内存模块。两个模块必须 复用**同一个** `InMemoryRepository<T extends Identifiable<ID>, ID>` 类和同一套分页工具，各自只编写与业 务相关的代码。到第 33 章，你只需要把仓储实现换成 MyBatis 的 Mapper，Service 层的代码几乎不用改 动。

### 10.12.2 功能清单

1. **分页参数** `PageQuery` ：page 缺失或小于 1 时取 1；size 缺失或小于 1 时取 10，大于 100 时截断为 100。
2. **仓储分页**：在 `Repository` 接口中增加默认方法 `findPage(int page, int size, Comparator<? super T>` `order)` ，先排序、再内存分页，所有仓储实现自动获得这个能力。
3. **主键生成器** `IdGenerator<ID>` ：商品 id 从 1001 开始，用户 id 从 1 开始。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

4. **商品**：创建（价格不能为空或为负）、按 id 查询（不存在时抛出 NoSuchElementException ）、按价格升 序分页（价格相同按 id）。
5. **用户**：注册（用户名不能重复）、按用户名排序分页；响应 UserResponse 中不能出现 passwordHash，

手机号必须脱敏。

6. **演示入口**：按固定脚本调用以上功能，输出与验收标准一致。

### 10.12.3 技术要求

- 包结构沿用 10.9 节： common 、 repository 、 converter 、 entity 、 dto ，新增 service 。
- Service 只依赖接口： Repository\<T, ID\> 、 IdGenerator\<ID\> 、 Converter\<S, T\> ，并通过构造器传入

（构造器注入，第 8 章，这正是第 28 章依赖注入的雏形）。

- 不允许出现原始类型；用 -Xlint:all 编译时零警告。
- 通配符遵循 PECS：只读参数用 ? extends ，只写参数用 ? super ，返回值不用通配符。
- 实体用类加 getter，DTO 用 record；金额用 BigDecimal，id 用 Long。

### 10.12.4 实现步骤提示

1. 先确认 10.9 节的 10 个文件能编译运行，输出与 10.9.4 节一致。
2. 写 PageQuery ：一个 record 加一个静态工厂 of(Integer page, Integer size) 。参数用包装类型，是为

了表达“请求中没有传这个参数”（null）。

3. 在 Repository 中增加 findPage 。想一想：order 参数为什么是 Comparator\<? super T\> ，而不是 Comparator\<T\> ？
4. 写 IdGenerator\<ID\> 接口和它的 Long 实现。
5. 照着 Product 的写法完成 User、UserStatus、UserResponse，在 UserConverter 中完成脱敏。
6. 写两个 Service，最后写演示入口 GenericRepositoryApp 。

### 10.12.5 参考实现

完整源码由 10.9 节的 10 个文件和本节的文件组成。首先，在 10.9.2 节 Repository 接口的末尾增加一个默 认方法，并补充 com.example.minimall.common.PageResponse 与 java.util.Comparator 两个 import：

**src/com/example/minimall/repository/Repository.java（新增部分）** **Java**

 _/\*\* 默认方法（迷你项目新增）：排序 + 分页，所有实现类自动获得 \*/_ default PageResponse\<T\> findPage(int page, int size, Comparator\<? super T\> order) { List\<T\> all = new ArrayList\<\>(findAll());

 all.sort(order); return PageResponse.slice(all, page, size);

 }

**src/com/example/minimall/common/PageQuery.java** **Java**

package com.example.minimall.common;

_/\*\* 分页查询参数：统一做默认值与上限修正（第 5 章的 normalizePage / normalizeSize） \*/_ public record PageQuery(int page, int size) {

 public static final int DEFAULT\_SIZE = 10; public static final int MAX\_SIZE = 100;

 public static PageQuery of(Integer page, Integer size) {

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 int p = (page == null \|\| page \< 1) ? 1 : page; int s = (size == null \|\| size \< 1) ? DEFAULT\_SIZE : Math.min(size, MAX\_SIZE); return new PageQuery(p, s);

 } }

**src/com/example/minimall/repository/IdGenerator.java** **Java**

package com.example.minimall.repository;

| _/\*\*_  | _主键生成器：_ | _ID 的类型由使用者决定（Long 自增、String 令牌……） \*/_ |
| --- | --- | --- |
|  | @FunctionalInterface |  |
| public | interface | IdGenerator\<ID\> { |
| ID | nextId(); |  |
| } |  |  |

**src/com/example/minimall/repository/SequenceIdGenerator.java** **Java**

| package com.example.minimall.repository; |  |  |  |
| --- | --- | --- | --- |
| _/\*\* 模拟数据库自增主键：从 start_  |  | _开始，每次加_ |  _1 \*/_ |
| public class SequenceIdGenerator |  | implements | IdGenerator\<Long\> { |
| private long next; |  |  |  |
| public SequenceIdGenerator(long |  |  start) { |  |

 this.next = start; }

 @Override public synchronized Long nextId() { _// synchronized 保证多线程下不重复（第 16 章）_ return next++;

 } }

**src/com/example/minimall/entity/UserStatus.java** **Java**

package com.example.minimall.entity;

public enum UserStatus { ACTIVE, DISABLED }

**src/com/example/minimall/entity/User.java** **Java**

package com.example.minimall.entity;

import com.example.minimall.repository.Identifiable;

_/\*\* 用户实体（内存版）：同一个 InMemoryRepository 也能存放它 \*/_ public class User implements Identifiable\<Long\> {

 private final Long id; private final String username;

 private final String passwordHash; _// 绝不能出现在响应中_ private final String phone;

 private final UserStatus status;

 public User(Long id, String username, String passwordHash, String phone, UserStatus status) {

 this.id = id; this.username = username;

 this.passwordHash = passwordHash; this.phone = phone;

 this.status = status; }

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 @Override public Long getId() {

 return id; }

 public String getUsername() { return username;

 }

 public String getPasswordHash() { return passwordHash;

 }

 public String getPhone() { return phone;

 }

 public UserStatus getStatus() { return status;

 } }

**src/com/example/minimall/dto/UserResponse.java** **Java**

package com.example.minimall.dto;

_/\*\* 用户响应 DTO：没有 passwordHash，手机号已脱敏 \*/_ public record UserResponse(Long id, String username, String phone, String status) { }

**src/com/example/minimall/converter/UserConverter.java** **Java**

package com.example.minimall.converter;

import com.example.minimall.dto.UserResponse; import com.example.minimall.entity.User;

public class UserConverter implements Converter\<User, UserResponse\> { @Override

 public UserResponse convert(User u) { return new UserResponse(u.getId(), u.getUsername(), maskPhone(u.getPhone()), u.getStatus().name());

 }

| _/\*\* 手机号脱敏（第 6_  | _章）：格式不对时整体打码 \*/_ |
| --- | --- |
| private static String | maskPhone(String phone) { |
| if (phone == null |  \|\| phone.length() != 11) { |
| return "\*\*\*"; |  |

 } return phone.substring(0, 3) + "\*\*\*\*" + phone.substring(7); }

}

**src/com/example/minimall/service/ProductService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.common.PageQuery; import com.example.minimall.common.PageResponse; import com.example.minimall.converter.Converter; import com.example.minimall.dto.ProductResponse;

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

import com.example.minimall.entity.Product; import com.example.minimall.entity.ProductStatus; import com.example.minimall.repository.IdGenerator; import com.example.minimall.repository.Repository; import java.math.BigDecimal;

import java.util.Comparator; import java.util.NoSuchElementException;

public class ProductService { private final Repository\<Product, Long\> productRepository; private final IdGenerator\<Long\> idGenerator;

 private final Converter\<Product, ProductResponse\> converter;

 public ProductService(Repository\<Product, Long\> productRepository, IdGenerator\<Long\> idGenerator, Converter\<Product, ProductResponse\> converter) { this.productRepository = productRepository; this.idGenerator = idGenerator;

 this.converter = converter; }

| public | ProductResponse create(String name, BigDecimal price,  | int |  stock) { |
| --- | --- | --- | --- |
| if |  (price == null \|\| price.signum() \< 0) { |  |  |
|  } |  |  |  |

 Product product = new Product(idGenerator.nextId(), name, price, stock, ProductStatus.ON\_SALE);

 return converter.convert(productRepository.save(product)); }

 public ProductResponse getById(Long id) { return productRepository.findById(id)

 .map(converter::convert) .orElseThrow(() -\> new NoSuchElementException("商品不存在：id=" + id)); }

 _/\*\* 商品按价格升序分页；价格相同时按 id，保证顺序稳定 \*/_ public PageResponse\<ProductResponse\> listByPrice(PageQuery query) { Comparator\<Product\> byPrice =

 Comparator.comparing(Product::getPrice).thenComparing(Product::getId); return productRepository.findPage(query.page(), query.size(), byPrice) .map(converter::convert);

 } }

**src/com/example/minimall/service/UserService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.common.PageQuery; import com.example.minimall.common.PageResponse;

import com.example.minimall.converter.Converter; import com.example.minimall.dto.UserResponse;

import com.example.minimall.entity.User; import com.example.minimall.entity.UserStatus;

import com.example.minimall.repository.IdGenerator; import com.example.minimall.repository.Repository; import java.util.Comparator;

public class UserService { private final Repository\<User, Long\> userRepository;

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 private final IdGenerator\<Long\> idGenerator; private final Converter\<User, UserResponse\> converter;

 public UserService(Repository\<User, Long\> userRepository, IdGenerator\<Long\> idGenerator,

 Converter\<User, UserResponse\> converter) { this.userRepository = userRepository;

 this.idGenerator = idGenerator; this.converter = converter;

 }

 public UserResponse register(String username, String passwordHash, String phone) { if (!userRepository.findAll(u -\> u.getUsername().equals(username)).isEmpty()) { throw new IllegalStateException("用户名已被占用：" + username); }

 User user = new User(idGenerator.nextId(), username, passwordHash, phone, UserStatus.ACTIVE);

 return converter.convert(userRepository.save(user)); }

 _/\*\* 用户按用户名排序分页 \*/_ public PageResponse\<UserResponse\> list(PageQuery query) { return userRepository.findPage(query.page(), query.size(), Comparator.comparing(User::getUsername)) .map(converter::convert);

 } }

**src/com/example/minimall/GenericRepositoryApp.java** **Java**

package com.example.minimall;

import com.example.minimall.common.PageQuery; import com.example.minimall.common.PageResponse;

import com.example.minimall.converter.ProductConverter; import com.example.minimall.converter.UserConverter;

import com.example.minimall.dto.ProductResponse; import com.example.minimall.repository.InMemoryRepository; import com.example.minimall.repository.SequenceIdGenerator; import com.example.minimall.service.ProductService;

import com.example.minimall.service.UserService; import java.math.BigDecimal;

import java.util.NoSuchElementException;

public class GenericRepositoryApp { public static void main(String\[\] args) {

 _// 同一个 InMemoryRepository 类，分别被实例化为 \<Product, Long\> 和 \<User, Long\>_ ProductService productService = new ProductService(new InMemoryRepository\<\>(), new SequenceIdGenerator(1001), new ProductConverter()); UserService userService = new UserService(new InMemoryRepository\<\>(), new SequenceIdGenerator(1), new UserConverter());

 productService.create("iPhone 15", new BigDecimal("5999.00"), 50); productService.create("AirPods Pro", new BigDecimal("1899.00"), 0); productService.create("机械键盘", new BigDecimal("399.00"), 120); productService.create("手机壳", new BigDecimal("59.00"), 300); productService.create("显示器", new BigDecimal("1299.00"), 8); userService.register("zhangsan", "hash-of-zhangsan", "13812341234"); userService.register("lisi", "hash-of-lisi", "13900005678"); userService.register("wangwu", "hash-of-wangwu", "1390000");

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 section("1. 商品按价格升序，每页 2 条"); for (int page = 1; page \<= 3; page++) {

 print(productService.listByPrice(PageQuery.of(page, 2))); }

 section("2. 用户按用户名排序（响应中没有密码哈希，手机号已脱敏）"); print(userService.list(PageQuery.of(null, null)));

 section("3. 边界与异常"); PageResponse\<ProductResponse\> beyond =

 productService.listByPrice(PageQuery.of(9, 2)); System.out.println("第 9 页：" + beyond.items() + "，总页数 " + beyond.totalPages()); System.out.println("size=500 被修正为 " + PageQuery.of(1, 500).size());

 try { userService.register("lisi", "hash-of-another", "13700001111");

 } catch (IllegalStateException e) { System.out.println("注册失败：" + e.getMessage());

 } try {

 productService.getById(9999L); } catch (NoSuchElementException e) {

 System.out.println("查询失败：" + e.getMessage()); }

 }

 private static void section(String title) { System.out.println();

 System.out.println("=== " + title + " ==="); }

 _/\*\* PageResponse\<?\>：只读取分页信息并打印元素，不关心元素具体类型 \*/_ private static void print(PageResponse\<?\> page) {

 System.out.println("第 " + page.page() + "/" + page.totalPages() + " 页（共 " + page.total() + " 条）");

 for (Object item : page.items()) { System.out.println(" " + item);

 } }

}

### 几个设计要点：

- **new InMemoryRepository\<\>() 直接作为构造器实参**：菱形中的类型实参由 ProductService 构造器的参数 类型 Repository\<Product, Long\> 推断出来（10.3.2 节的目标类型推断）。同一个类在一个程序中被实例 化成了两种参数化类型，这就是“通用仓储”的含义。
- **Service 只认识接口**：ProductService 不知道仓储是内存实现还是数据库实现，也不知道 id 是怎么生成 的。测试时可以传入一个假的实现（第 49 章的 Mock），切换数据库时只需在组装处替换实现类。
- **findPage 的参数是 Comparator\<? super T\>** ：比较器只“消费”元素，所以用 super。这样一个为父类 型或接口编写的通用比较器（例如“按 id 排序”的 Comparator\<Identifiable\<Long\>\> ）也能传给任何实 体的仓储。
- **print(PageResponse\<?\> page)** ：打印方法只读取分页信息，把元素当作 Object 打印，用无界通配符最合

### 适，商品分页和用户分页都能传进来。

- **安全由类型保证**：UserService 的返回类型是 PageResponse\<UserResponse\> ，而 UserResponse 根本没

### 有 passwordHash 字段。只要编译通过，密码哈希就不可能出现在响应里，这比依靠“记得把这个字段 置空”要可靠得多。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

### 在项目根目录用 Git Bash 编译并运行：

**Shell**

javac -encoding UTF-8 -Xlint:all -d out $(find src -name "\*.java") java -cp out com.example.minimall.GenericRepositoryApp

## 10.12.6 验收标准

1. 用 -Xlint:all 编译没有任何警告，项目中没有原始类型，也没有任何对象类型的强制转换。
2. 运行输出与下面一致：

=== 1. 商品按价格升序，每页 2 条 === 第 1/3 页（共 5 条）

 ProductResponse\[id=1004, name=手机壳, price=59.00, inStock=true\] ProductResponse\[id=1003, name=机械键盘, price=399.00, inStock=true\]

第 2/3 页（共 5 条） ProductResponse\[id=1005, name=显示器, price=1299.00, inStock=true\]

 ProductResponse\[id=1002, name=AirPods Pro, price=1899.00, inStock=false\] 第 3/3 页（共 5 条）

 ProductResponse\[id=1001, name=iPhone 15, price=5999.00, inStock=true\]

=== 2. 用户按用户名排序（响应中没有密码哈希，手机号已脱敏） === 第 1/1 页（共 3 条）

 UserResponse\[id=2, username=lisi, phone=139\*\*\*\*5678, status=ACTIVE\] UserResponse\[id=3, username=wangwu, phone=\*\*\*, status=ACTIVE\]

 UserResponse\[id=1, username=zhangsan, phone=138\*\*\*\*1234, status=ACTIVE\]

=== 3. 边界与异常 === 第 9 页：\[\]，总页数 3

size=500 被修正为 100 注册失败：用户名已被占用：lisi

查询失败：商品不存在：id=9999

3. 10.9.4 节的 GenericInfraDemo 在新版本的 Repository 下仍能运行，输出不变（说明新增的默认方法没 有破坏原有代码）。
4. 能回答：如果把 findPage 的参数改成 Comparator\<T\> ，示例代码还能编译吗？什么样的调用会因此无法 编译？

## 10.12.7 扩展挑战

1. **非 Long 主键**：第 41 章的 Refresh Token 只保存令牌的哈希值，并按这个哈希字符串查找记录（数据库

### 表中另有自增 id ，这里的内存版直接用哈希值做 key）。定义 record RefreshToken(String tokenHash, Long userId, Instant expiresAt) ，让它实现 Identifiable\<String\> ，用

### InMemoryRepository\<RefreshToken, String\> 存取，体会 ID 类型参数的价值；再试着写出 InMemoryRepository\<RefreshToken, Long\> ，观察编译器如何拒绝它。

2. **按字段排序的白名单**： PageQuery 增加 sort 参数（如 price,desc ），用 Map\<String, Comparator\<Product\>\> 做排序字段白名单（第 6 章参数解析中的白名单思想），不在白名单中的字段一律 按 id 排序。
3. **类型安全的批量删除**：在 Repository 中增加 default int deleteAll(Collection\<? extends ID\> ids) ， 返回实际删除的条数，并思考为什么参数用 ? extends ID 。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

4. **思考题**：ProductService 和 UserService 有不少相似的代码，要不要抽一个 `BaseService<T, ID>` ？结合

10.10 节写下你的判断和理由。

### 10.13 面试题

### 初级 Beginner

**Q1. 什么是泛型？它解决了什么问题？** **参考答案：** 泛型是 Java 5 引入的类型参数化机制：定义类、接口或方法时用类型参数（如 T）代表“某种类 型”，使用时再填入具体类型。它解决了三个问题：一是类型安全，没有泛型时集合里装的都是 Object，放 错类型编译器不拦，要到运行时取出强转才抛 ClassCastException，有了泛型， `List<String>` 中放入 Long 会直接编译失败；二是消除了手写的强制转换，转换由编译器插入，只要代码不触发 unchecked 警告就保证 不会失败；三是代码复用和可读性，一个 ArrayList 服务所有元素类型， `Map<Long, Product>` 这样的签名本 身就是文档。Java 的泛型通过类型擦除实现，类型检查只发生在编译期。

**考察点：** 能否从“错误从运行期提前到编译期”说明价值，而不是只说“可以装任何类型”。

**Q2. 泛型类、泛型接口、泛型方法分别怎么定义？泛型方法的** `<T>` **写在哪里？** **参考答案：** 泛型类和泛型接口在名字后面声明类型参数，如 `class Box<T>` 、 `interface Repository<T,` `ID>` 。泛型方法在返回类型之前声明自己的类型参数，如 `static <T> T firstOrNull(List<T> list)` ，前面的 `<T>` 是声明，后面的 T 是使用。静态方法不能使用类的类型参数，因为静态成员被所有参数化类型共享，所 以静态工厂方法要自己声明，例如 `Optional` 中的 `public static <T> Optional<T> of(T value)` ，这个 T 是 一个全新的类型参数。类型参数多数时候由编译器根据实参或赋值目标推断，必要时可以用 `Collections.` `<Long>emptyList()` 显式指定。

**考察点：** 语法是否准确；是否理解静态上下文的限制；能否区分类型参数的声明与使用。

**Q3. 为什么泛型的类型实参不能是基本类型？** **参考答案：** 因为类型擦除。T 在擦除后变成 Object（或它的上界），而 int、long 这些基本类型不是对象， 无法放进 Object 的位置，所以只能写 `List<Integer>` ，由自动装箱完成转换。代价是装箱拆箱的时间开销和 额外的对象内存，大量数值时尤其明显，100 万个 int 放进 `List<Integer>` 会产生大量 Integer 对象。性能 敏感的场景可以用基本类型数组，或 IntStream、LongStream 等专门的 API。截至 JDK 21 仍不支持基本类 型作为类型实参，OpenJDK 的 Valhalla 项目正在探索这一方向。另外要警惕装箱带来的陷阱，例如 `Map<Long, ...>.get(1001)` 中 int 被装箱成 Integer，永远查不到 Long 类型的 key。

**考察点：** 能否把这个限制归因到擦除，并说出性能代价和替代方案。

**Q4.** `List<Object>` **和** `List<String>` **是什么关系？** **参考答案：** 没有任何子类型关系， `List<String>` 不能赋给 `List<Object>` ，这叫泛型的不变性。原因可以用 反证法说明：如果允许 `List<Object> objs = strings;` ，就能通过 objs 执行 `objs.add(42)` ，把 Integer 放 进一个 `List<String>` ，类型安全被破坏。数组是协变的， `String[]` 可以赋给 `Object[]` ，但为此付出了运行 时检查的代价，放错类型会抛 ArrayStoreException；而集合在运行时不知道自己的元素类型（擦除），无法

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

做同样的检查，只能在编译期禁止。如果方法想接收“任何类型的 List”，参数应该写成 `List<?>` ；只读取 Number 时写成 `List<? extends Number>` 。

**考察点：** 是否理解不变性的原因（类型安全加上擦除导致无法在运行时检查），能否给出正确的替代写法。

### 中级 Intermediate

**Q5. 什么是类型擦除？擦除之后，泛型信息还存在吗？** **参考答案：** 类型擦除是 Java 泛型的实现方式：javac 在编译期用类型实参做类型检查，然后把类型参数替换 为它的第一个上界（没有上界就是 Object），在使用处插入 checkcast 强制转换，必要时生成桥方法。所以 运行时 `ArrayList<String>` 和 `ArrayList<Integer>` 是同一个 Class，对象实例和局部变量上不保留类型实 参。但类、字段、方法**声明**中的泛型信息会以 Signature 属性的形式保留在 class 文件里，可以通过反射的 `getGenericSuperclass()` 、 `getGenericInterfaces()` 、 `getGenericReturnType()` 读取，Jackson 的 TypeReference 和 Spring Data 识别实体类型都依赖这一点。Java 选择擦除是为了迁移兼容：泛型代码与 Java 5 之前的老代码、老 jar 包在运行时是同一个类，可以无缝互操作。

**考察点：** 能否说清擦除的三个动作；能区分“实例上丢失、声明上保留”是明显的加分项。

**Q6.** `? extends T` **和** `? super T` **有什么区别？什么是 PECS？** **参考答案：** `? extends T` 是上界通配符，表示“T 或 T 的某个子类型”，可以从中读出 T，但不能写入 （null 除外），因为不知道它到底是哪个子类型的集合； `? super T` 是下界通配符，表示“T 或 T 的某个父 类型”，可以写入 T，读出来却只能当作 Object。PECS 即 Producer Extends、Consumer Super：参数为 你提供数据时用 extends，接收你写入的数据时用 super，既读又写就用确切的 T。JDK 中的例子： `Collections.copy(List<? super T> dest, List<? extends T> src)` ，src 是生产者、dest 是消费者； `Collection.addAll(Collection<? extends E> c)` ； `List.sort(Comparator<? super E> c)` ，一个 `Comparator<Object>` 可以排序任何列表；Stream 的 `map(Function<? super T, ? extends R> mapper)` 。 **考察点：** 能否从读写能力的角度解释，并举出真实的 JDK 签名，而不是只会背口诀。

**Q7. 为什么不能** `new T()` **？有什么替代方案？** **参考答案：** 因为擦除后运行时根本不知道 T 是什么类型；而且 T 可能是接口或抽象类，也可能没有无参构造 器，编译器无法保证 `new T()` 有意义。同理也不能 `new T[n]` 。替代方案有两种：一是传入 `Class<T>` 作为 类型令牌，用 `type.getDeclaredConstructor().newInstance()` 反射创建，框架 API 要求传 `Product.class` 就是这个原因，缺点是要处理反射异常，并要求存在可访问的无参构造器；二是传入 `Supplier<T>` ，由调用 方用 `Cart::new` 这样的构造器引用告诉方法“怎么创建”，不依赖反射，更安全、更灵活。泛型数组则通常 用 `List<T>` 代替，或借助 `Array.newInstance(type, n)` 。

**考察点：** 是否理解根本原因；是否知道两种方案及其优缺点。

**Q8. 什么是桥方法？为什么需要它？** **参考答案：** 桥方法是编译器为了在类型擦除后保持多态而自动生成的合成方法。例如 `class` `ProductNameComparator implements Comparator<Product>` 实现了 `compare(Product, Product)` ，而接口方法 擦除后是 `compare(Object, Object)` ，两者在字节码层面签名不同，并不构成覆盖。编译器于是生成一个 `compare(Object, Object)` ，先把参数 checkcast 成 Product，再调用真正的实现；它带有 ACC\_BRIDGE 和

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

ACC\_SYNTHETIC 标志，反射中 `Method.isBridge()` 返回 true。覆盖方法使用协变返回类型时也会生成桥方 法。实际排查中，如果异常堆栈的行号指向类声明那一行，往往就是桥方法中的强转失败了，说明有错误类型 的数据混了进来。框架处理方法上的注解时也要识别桥方法，Spring 为此提供了 `BridgeMethodResolver` 。 **考察点：** 能否讲清擦除与多态之间的矛盾，以及编译器如何化解；能联系排查经验是加分项。

**Q9.** `<T extends Comparable<? super T>>` **为什么要这样写？直接写** `<T extends Comparable<T>>` **有什么问** **题？**

**参考答案：** `Comparable<T>` 要求 T 必须能与“恰好是 T”的对象比较，而现实中很多类实现的是父类型的 Comparable。最典型的例子是 LocalDate：它实现的是 `Comparable<ChronoLocalDate>` ，不是 `Comparable<LocalDate>` ，所以 `<T extends Comparable<T>> T max(List<T>)` 根本无法接收 `List<LocalDate>` ，编译器会报 `inference variable T has incompatible equality constraints` `ChronoLocalDate,LocalDate` 。业务中如果 `Product implements Comparable<Product>` ，子类 VipProduct 同 样只是 `Comparable<Product>` 。写成 `Comparable<? super T>` 后，只要 T 能与它的某个父类型比较即可，这 是 PECS 在边界上的应用：Comparable 消费 T。JDK 的 `Collections.max` 进一步写成 `<T extends Object` `& Comparable<? super T>>` ，前面的 `Object &` 让 T 擦除为 Object，保持了与 Java 1.2 版本相同的二进制签 名。

**考察点：** 能否给出真实的反例；是否理解 PECS 在类型参数边界中的应用；能讲出 `Object &` 的用途是很强 的加分项。

### 实践 Practical

**Q10. 如何设计一个通用的分页响应** `PageResponse<T>` **？怎样把** `PageResponse<Product>` **转换成** `PageResponse<ProductResponse>` **？**

**参考答案：** 用泛型 record： `record PageResponse<T>(List<T> items, int page, int size, long total,` `int totalPages)` 。紧凑构造器中校验 page、size、total 的合法性，并用 `List.copyOf` 做防御性复制，让响 应不可变；提供静态工厂 `of(items, page, size, total)` ，由它用 `(total + size - 1) / size` 计算总页 数，避免调用方传入矛盾的数据；超出最后一页时返回空列表而不是抛异常；size 设上限（如 100）保护数 据库。转换通过实例方法 `<R> PageResponse<R> map(Function<? super T, ? extends R> mapper)` 完成：逐个 转换元素、保留分页信息，参数按 PECS 声明，Service 中一行 `page.map(converter::convert)` 即可。这与 Spring Data 中 `Page<T>` 的 map 签名完全一致。

**考察点：** 泛型 API 的设计能力：不可变、静态工厂、PECS，以及分页边界的业务考虑。

**Q11. 用 Jackson 反序列化** `List<Product>` **，为什么得到的元素是 LinkedHashMap？TypeReference 的** **原理是什么？**

**参考答案：** `readValue(json, List.class)` 中的 `List.class` 只能表示“一个 List”，不包含元素类型，而左 侧声明的 `List<Product>` 在运行时已被擦除，Jackson 只能把每个 JSON 对象映射成默认的 LinkedHashMap。编译器对这次赋值只给出 unchecked 警告，错误要等到遍历时编译器插入的 checkcast 失败才暴露。解决办法是 `mapper.readValue(json, new TypeReference<List<Product>>() { })` ，或用 `TypeFactory.constructCollectionType(List.class, Product.class)` 。TypeReference 的原理叫超类型令 牌：末尾的 `{ }` 创建了一个匿名子类，它的父类声明 `TypeReference<List<Product>>` 被写进 class 文件的

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

Signature 属性；TypeReference 的构造器通过 `getClass().getGenericSuperclass()` 拿到 ParameterizedType，取出完整的类型实参。Spring 的 `ParameterizedTypeReference` 原理相同，用于 RestClient 等 HTTP 客户端。要注意的是，在泛型方法里写 `new TypeReference<List<T>>() { }` 是无效的， 记录下来的只是类型变量 T。

**考察点：** 能否用类型擦除解释现象和解决方案，以及是否知道“在泛型方法中创建 TypeReference”这个常 见陷阱。

### 场景 Scenario

**Q12. 线上出现 ClassCastException，堆栈指向** `for (Long id : ids)` **这一行，可那里没有写任何强制转** **换。你会怎么排查？**

**参考答案：** 先明确原理：泛型代码中取出元素时，编译器会插入 checkcast，失败就在使用处抛出异常，说 明这个 `List<Long>` 里混进了别的类型，即发生了堆污染。真正的问题在“放进去”的地方，所以要沿着数据 来源往回找：一是检查是否有原始类型或 unchecked 转换，用 `-Xlint:unchecked` 、 `-Xlint:rawtypes` 重新 编译，列出所有可疑位置，特别留意被 `@SuppressWarnings` 压掉的警告；二是检查外部数据入口，例如 JSON 反序列化是否传了 `List.class` 、MyBatis 的 `selectList` 映射配置是否正确、缓存反序列化出来的类 型对不对；三是在可疑的集合创建处临时换成 `Collections.checkedList(list, Long.class)` ，让错误在插入 时就暴露，堆栈直接指向元凶。修复要在源头：补上类型实参、改用 TypeReference、对外部数据做校验和 转换。最后用单元测试覆盖这条路径，并在团队中推行零警告。

**考察点：** 是否理解“错误在远处爆发”，能否给出系统化的排查路径和定位工具，而不是在出错的那一行打 补丁。

**Q13. 团队里有人写了一个** `BaseService<T, ID>` **，要求所有 Service 都继承它。你怎么看？** **参考答案：** 先肯定它的动机：消除重复的增删改查样板代码。但用继承来统一业务层风险很大：各业务的规 则差异很大，商品要校验价格，用户要保证用户名唯一，订单只能按状态机流转、根本不允许直接 update， 结果子类不断重写父类方法，父类不断增加钩子和开关参数，越来越难理解；继承还让所有 Service 与这个基 类强耦合，修改基类会影响全部业务，这违背了“组合优于继承”。我更倾向于把真正与业务无关的部分做成 泛型基础组件，例如 `Repository<T, ID>` 、 `PageResponse<T>` 、 `Converter<S, T>` ，让每个 Service 通过构造 器组合使用它们，业务规则留在各自的 Service 中。判断是否抽象，要看重复是本质相同还是碰巧相似，可以 参考“三次法则”。如果团队已经大量使用 BaseService，至少约定它只放与业务无关的薄逻辑，绝不在其中 加入业务分支。

**考察点：** 工程判断力：是否明白“越通用不等于越好”，能否给出可执行的替代方案和权衡。

### 10.14 本章小结

本章从“没有泛型时的强制转换”出发，一直走到能够读懂框架签名、写出通用组件。 **为什么需要泛型**：没有泛型时集合只认识 Object，放错类型编译器不拦，取出时要手动强转，错误在运行 时、而且在远离原因的地方爆发。泛型把类型检查提前到编译期，消除了手写的强转，并让 `Map<Long,` `Product>` 这样的签名本身就是文档。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

- **泛型类、接口与方法**：类型参数写在类名或接口名之后（ `Box<T>` 、 `Repository<T, ID>` ），泛型方法的类 型参数写在返回类型之前（ `static <T> T firstOrNull(List<T>)` ）。静态成员不能使用类的类型参数；类 型实参通常由编译器根据实参、赋值目标和菱形语法推断， `var` 与菱形不要同时使用。
- **有界类型**： ` <T extends  `上界\> 让方法可以调用上界的方法，extends 同时用于类和接口，多重边界用 & 连接、类写在最前面。“更通用”不能牺牲正确性，金额求和就不该借助 `doubleValue()` 。
- **通配符与 PECS**：泛型是不变的， `List<Integer>` 不是 `List<Number>` 。 ? 表示未知类型； `? extends T` 是只读的生产者； `? super T` 是只写的消费者；既读又写用 T。通配符用于参数，不用于返回值。 `Collections.copy` 、 `addAll` 、 `List.sort` 、 `Collections.max` 的签名都是 PECS 的范例。
- **类型擦除**：编译器检查完类型后，把类型参数擦除为第一个上界，插入 checkcast，必要时生成桥方法。 由此带来了不能使用基本类型、不能 `new T()` 、不能创建泛型数组、不能 `instanceof List<String>` 、不 能仅凭类型实参重载等限制。对象实例上没有类型实参，但类、字段、方法的声明会保留泛型信息。
- **绕过擦除**： `Class<T>` 类型令牌和 `Supplier<T>` 解决“运行时需要知道 T”的问题； `List.class` 表达不 了 `List<Product>` ，于是 Jackson 的 `TypeReference` 与 Spring 的 `ParameterizedTypeReference` 用匿名 子类的父类声明携带完整类型，这就是超类型令牌。它必须在类型完全确定的地方创建。
- **raw type 与堆污染**：原始类型只为兼容老代码而存在，它让编译器放弃检查，导致“没有强转的那一行 抛出 ClassCastException”。用 `-Xlint:unchecked` 、 `-Xlint:rawtypes` 找出隐患，用 `Collections.checkedList` 定位污染源， `@SuppressWarnings` 只用于已经证明安全的最小范围。
- **后端实战**： `PageResponse<T>` 用静态工厂计算总页数，用 `map(Function<? super T, ? extends R>)` 完成 分页结果转换； `InMemoryRepository<T extends Identifiable<ID>, ID>` 用有界类型拿到主键； `Converter<S, T>` 负责实体到 DTO 的转换。通用组件只承载与业务无关的部分，业务规则留在各自的 Service 中，不要为了消除表面相似而建立 `BaseService` 继承体系。

**知识连接** **本章知识的后续应用**

- 第 12 章： `Function<T, R>` 、 `Predicate<T>` 、 `Supplier<T>` 等函数式接口，以及 Stream 中 `map(Function<? super T, ? extends R>)` 、 `Collectors.groupingBy` 的泛型签名。
- 第 13 章： `Optional<T>` 的 `map` 、 `flatMap` 、 `orElseThrow` 的完整用法。
- 第 14 章：反射 API 与注解，以及用 `getGenericType()` 读取字段声明上的泛型信息（与本章 10.7.5 节的 `getGenericSuperclass()` 、 `getGenericInterfaces()` 同属一组 API）。
- 第 16 章： `CompletableFuture<T>` 、 `ThreadLocal<T>` 、 `ConcurrentHashMap<K, V>` 。
- 第 27、31、35 章： `ResponseEntity<T>` 、 `ResponseEntity<Void>` 、 `PageResponse<T>` 与统一响应格 式。
- 第 33、38 章：MyBatis 的 `getMapper(Class<T>)` 、 `selectList` 与分页查询，用真正的数据库替换 本章的内存仓储。
- 第 44 章： `RedisTemplate<K, V>` 与缓存对象的序列化；第 57 章：用 RestClient 调用外部 API，响 应体是 `List<X>` 这类泛型类型时，使用本章的 `ParameterizedTypeReference` 。

### 10.15 掌握检查清单（Mastery Checklist）

我能写一段代码演示“没有泛型时的 ClassCastException”，并说出泛型在编译期和运行期分别做了什 么。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

我能独立定义泛型类、泛型 record、泛型接口和泛型方法，并解释为什么静态方法要自己声明类型参 数。

我能说出类型推断的三个信息来源，并指出 `var` 加菱形、 `Arrays.asList(int[])` 这两个推断陷阱。 我能根据需要写出 `<T extends Comparable<? super T>>` 、 `<T extends Number & Comparable<T>>` 、 `<E`

`extends Enum<E>>` 这类有界类型参数，并解释每个边界的作用。 我能用反证法解释 `List<Integer>` 为什么不是 `List<Number>` ，并能画出 `List<?>` 、 `List<? extends`

`Number>` 、 `List<? super Integer>` 之间的子类型关系。 我能按 PECS 原则为方法参数选择通配符，并逐个讲清 `Collections.copy` 、 `Collections.max` 、

`List.sort` 的签名。 我能看懂含有 `CAP#1` 的编译错误，知道它意味着通配符的读写规则被违反了，并会用私有的泛型辅助方

法解决捕获问题。 我能用 `javap -c` 、 `javap -s` 找到编译器插入的 checkcast、擦除后的 descriptor 和桥方法，并解释它

们的来历。 我能列出类型擦除带来的至少 5 条限制，并给出 `Class<T>` 、 `Supplier<T>` 、TypeReference 等对应的解

决方案。 我能独立排查“反序列化后得到 LinkedHashMap”和“没有强转的一行抛出 ClassCastException”这

两类问题，并说出定位工具。 我能不看书写出 `PageResponse<T>` （含 `of` 、 `slice` 、 `map` ）和 `InMemoryRepository<T extends`

`Identifiable<ID>, ID>` ，并在 Product、User 两种实体上复用它们。 我能用“找声明、看边界、判角色、代入”四步读懂 Spring Data、MyBatis、RestClient 中的泛型签

名，并能判断一个通用抽象是否值得引入。

### 10.16 练习答案与解析

**练习 10-1 解答**　泛型解决了三个问题：类型安全（放错类型编译即失败）、消除手写强转、代码复用并让签 名自带文档。**编译期**，javac 根据类型实参检查每一次读写，推断省略的类型实参，在取出元素的地方插入 checkcast，必要时生成桥方法，并把类、字段、方法声明上的泛型信息写入 Signature 属性。**运行期**，泛型 几乎不存在： `ArrayList<String>` 与 `ArrayList<Integer>` 是同一个类，对象身上没有类型实参，JVM 只是 执行编译器插入的 checkcast。用 Object 写通用代码时，检查全部推迟到运行期，由程序员手写的强转来 “担保”，担保错了就在远离原因的地方抛出 ClassCastException；而泛型的强转由编译器插入，只要代码 不触发 unchecked 警告就保证成功。

**练习 10-2 解答**　类型参数是定义时的占位符： `class InMemoryRepository<T extends Identifiable<ID>,` `ID>` 中的 T 和 ID，其中 `Identifiable<ID>` 是 T 的上界。类型实参是使用时填入的具体类型： `InMemoryRepository<Product, Long>` 中的 Product 和 Long。参数化类型是填入类型实参后的完整类型： `InMemoryRepository<Product, Long>` ，以及声明中的 `Identifiable<ID>` 、 `Repository<T, ID>` 。原始类型是 不写类型实参的 `InMemoryRepository` ，本例中没有出现，也不应该出现。等号右边的 `<>` 是菱形语法，编译 器从左边推断出 `<Product, Long>` 。

**练习 10-3 解答**　数组从 Java 1.0 起就是协变的。那时还没有泛型，为了让一个接收 `Object[]` 的通用方法 （例如排序、查找）能处理任何对象数组， `Integer[]` 被设计为 `Number[]` 、 `Object[]` 的子类型。代价是类 型安全被推迟到运行时：每次向数组写入元素，JVM 都要检查真实类型，放错就抛 ArrayStoreException

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

（10.6.1 节）。泛型选择了不变性， List\<Integer\> 与 List\<Number\> 没有子类型关系，因为擦除后集合在 运行时不知道自己的元素类型，无法像数组那样兜底，只能在编译期禁止。代价是灵活性下降，需要借助 ? extends 、 ? super 通配符才能写出通用的方法。

**练习 10-4 解答**

| **写法** | **能接收的实参** | **能否 add** | **编译器检查** |
| --- | --- | --- | --- |
| List\<Object\> | 只有 List\<Object\> | 能放任何对象 | 有 |
| List\<?\> | 任何 List | 只能放 null | 有 |
| List\<? extends Object\> | 任何 List | 只能放 null | 有，与 List\<?\> 等价 |
| List （原始类型） | 任何 List | 能放任何对象，只有 unchecked 警告 | 基本放弃 |

List\<?\> 与 List\<? extends Object\> 含义相同，通常写更简洁的前者。原始类型看起来与 List\<?\> 一样 “什么都能接收”，但它还允许什么都往里放，是堆污染的源头；新代码应该用 List\<?\> 代替原始类型。 **练习 10-5 解答**　类型擦除指 javac 完成类型检查后，把类型参数替换为第一个上界（没有上界就是 Object），在使用处插入强制转换，必要时生成桥方法，运行时不保留对象的类型实参。它带来的限制包 括：类型实参不能是基本类型；不能 new T() ；不能 new T\[n\] ；不能 obj instanceof List\<String\> （只能 检查 List\<?\> ）；不能定义只有类型实参不同的重载方法；静态成员不能使用类的类型参数；泛型类不能继 承 Throwable。 List.class 是一个 Class 对象，只能代表原始的 List 类，Java 根本没有 List\<Product\>.class 这种写法。 new TypeReference\<List\<Product\>\>() { } 创建的是一个匿名子类，它的 父类声明 TypeReference\<List\<Product\>\> 被写入 class 文件的 Signature 属性；TypeReference 的构造器调 用 getClass().getGenericSuperclass() 得到 ParameterizedType，取出类型实参，就拿到了完整的 List\<Product\> 。

**练习 10-6 解答**　(3)、(5)、(7) 三行无法编译，javac 的输出如下：

Ex1006.java:9: error: incompatible types: List\<Integer\> cannot be converted to List\<Number\> List\<Number\> c = ints; // (3)

 ^ Ex1006.java:11: error: incompatible types: int cannot be converted to CAP#1

 a.add(3); // (5) ^

 where CAP#1 is a fresh type-variable: CAP#1 extends Number from capture of ? extends Number

Ex1006.java:13: error: incompatible types: CAP#1 cannot be converted to Integer Integer i = b.get(0); // (7)

 ^ where CAP#1 is a fresh type-variable:

 CAP#1 extends Object super: Integer from capture of ? super Integer Note: Some messages have been simplified; recompile with -Xdiags:verbose to get full output

3. 泛型是不变的， List\<Integer\> 不能赋给 List\<Number\> 。(5) a 是生产者，可能是 List\<Double\> ，不能 写入。(7) b 是消费者，可能是 List\<Object\> ，读出来只能当作 Object。其余各行都能编译：(1) List\<Integer\> 满足 ? extends Number ；(2) List\<Number\> 满足 ? super Integer ；(4) 从生产者读出 Number；(6) 往消费者写入 Integer；(8) 读出 Object；(9) 任何 List 都能赋给 List\<?\> ；(10) null 可以放 进任何引用类型的列表。

**练习 10-7 解答**　运行结果：

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型 true

Box true

强转成功 42

Exception in thread "main" java.lang.ClassCastException: class java.lang.Integer cannot be cast to class java.lang.String (java.lang.Integer and java.lang.String are in module java.base of loader 'bootstrap')

at Ex1007.main(Ex1007.java:32)

（1）擦除后 Box\<String\> 与 Box\<Integer\> 是同一个类，true。（2） getSimpleName() 只有类名 Box，没 有类型实参。（3）Java 16 起，编译器能证明 List\<String\> 转换为 ArrayList\<String\> 是安全的，所以允 许这样的 instanceof，结果为 true。（4） (Box\<String\>) obj 是一个 unchecked 强转，运行时只能检查 “是不是 Box”，所以成功，这里制造了堆污染。（5） Object v = fake.get() 的目标类型是 Object，编译 器不需要插入 checkcast String，打印出 42。（6） String s = fake.get() 处编译器插入了 checkcast String，Integer 无法转换，在第 32 行抛出异常。这说明 @SuppressWarnings("unchecked") 压掉警告并不会 让代码变安全，错误只是被推迟了。

**练习 10-8 解答**　三行都能编译，运行结果：

12 User(zhangsan) \[对象:User(lisi), 对象:User(zhangsan)\]

1. 传入 VipUser，S 被推断为 VipUser，满足 S extends User ，返回值类型也是 VipUser，所以可以直接 调用 discountPercent() ，这正是 Spring Data 把 save 设计成 \<S extends T\> S save(S entity) 的原因。
2. S 被推断为 User。(3) repo.findAll() 返回 List\<User\> ，匹配 List\<? extends T\> ，T 被推断为 User； R 由赋值目标 List\<CharSequence\> 推断为 CharSequence； Function\<Object, String\> 满足 Function\<? super User, ? extends CharSequence\> ：它能接收 User（Object 是 User 的父类型），产出的 String 是 CharSequence 的子类型。如果 mapAll 的参数写成 Function\<T, R\> ，这一行就无法编译。 **练习 10-9 解答**　运行结果：

size = 3 \[1001, 1002, 1003\]

String Exception in thread "main" java.lang.ClassCastException: class java.lang.String cannot be cast to class java.lang.Long (java.lang.String and java.lang.Long are in module java.base of loader 'bootstrap')

at Ex1009.main(Ex1009.java:18)

appendLegacy 通过原始类型把字符串 "1003" 放进了 List\<Long\> ，造成堆污染，size 变为 3。 println(ids) 调用的是列表的 toString，它把每个元素当作 Object 处理，不涉及 Long，所以能正常打 印； Object last = ids.get(2) 的目标类型是 Object，也没有 checkcast，于是打印出真实类型 String。只 有 for 循环把元素赋给 Long id 时，编译器插入了 checkcast Long，异常才在第 18 行爆发。 @SuppressWarnings({"rawtypes", "unchecked"}) 恰恰压掉了编译器在 appendLegacy 处本可以给出的警 告，让唯一的线索消失了。

**练习 10-10 解答**　核心方法如下（完整程序还包含构造订单数据并打印结果的 main 方法）：

**Java**

static \<T, K\> Map\<K, List\<T\>\> groupBy(Collection\<? extends T\> items, Function\<? super T, ? extends K\> keyFn) {

 Map\<K, List\<T\>\> result = new LinkedHashMap\<\>(); for (T item : items) {

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

 K key = keyFn.apply(item); result.computeIfAbsent(key, k -\> new ArrayList\<\>()).add(item);

 } return result;

}

### 用四个订单（A1001 用户 1 已支付、A1002 用户 2 已取消、A1003 用户 1 已支付、A1004 用户 3 待支 付）分别调用 groupBy(orders, Order::status) 与 groupBy(orders, Order::userId) ，运行结果：

PAID -\> \[A1001, A1003\] CANCELLED -\> \[A1002\]

PENDING\_PAYMENT -\> \[A1004\] 用户 1 的订单数：2

items 只被读取，是生产者，用 Collection\<? extends T\> ；keyFn 消费 T、产出 K，用 Function\<? super T, ? extends K\> ；返回值使用确切的 Map\<K, List\<T\>\> ，不用通配符。用 LinkedHashMap 保持分组首次出 现的顺序， computeIfAbsent 在 key 不存在时创建新的列表（第 9 章）。第 12 章的 Collectors.groupingBy 提供了同样的能力，签名也遵循同样的原则。

### 练习 10-11 解答　核心方法如下：

**Java**

_/\*\* 自然顺序版本：T 自己或它的某个父类型实现了 Comparable \*/_ static \<T extends Comparable\<? super T\>\> boolean isSorted(List\<? extends T\> list) { for (int i = 1; i \< list.size(); i++) {

 if (list.get(i - 1).compareTo(list.get(i)) \> 0) { return false;

 } }

 return true; }

_/\*\* 比较器版本：比较器可以是为 T 的父类型编写的 \*/_ static \<T\> boolean isSorted(List\<? extends T\> list, Comparator\<? super T\> cmp) {

 for (int i = 1; i \< list.size(); i++) { if (cmp.compare(list.get(i - 1), list.get(i)) \> 0) {

 return false; }

 } return true;

}

### 分别用 List.of(1, 3, 3, 8) 、 List.of("b", "a") 、两个递增的 LocalDate，以及 List.of(10, 9) 加上按

### toString 比较的 Comparator\<Object\> 测试，运行结果：

true false

true true

### 第一个方法的边界写成 Comparable\<? super T\> ，所以接受 LocalDate（它实现的是

### Comparable\<ChronoLocalDate\> ）。第二个方法的比较器是消费者，用 Comparator\<? super T\> ，所以一个 Comparator\<Object\> 能判断 List\<Integer\> 。最后一行按字符串比较，"10" 小于 "9"，因此 \[10, 9\] 被判 定为升序，这也提醒我们：比较规则决定了“有序”的含义。

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

**练习 10-12 解答**　参考实现：

**Java**

` /**  `_泛型类继承泛型类：把自己的_`  K `_、_` V  `_传给父类_`  LinkedHashMap<K, V> */ ` `static` `class` `LruCache<K, V> extends` `LinkedHashMap<K, V> {`

```
    private final int capacity;    LruCache(int capacity) {
```

 `super`(`16`, `0.75f`, ` true);               `` //  `_第三个参数_`  true `_：按访问顺序排列_ `this.capacity = capacity;`

```
    }
    @Override
```

 `protected` `boolean` `removeEldestEntry(Map.Entry<K, V> eldest) {` ` return size() > capacity;             `` //  `_超出容量时，淘汰最久未访问的元素_

```
    }}
```

容量为 2 时，依次放入 1001、1002，访问 1001，再放入 1003，运行结果：

`[1001, 1003]` ` 1002  `还在吗？`false`

`LruCache<K, V>` 自己是泛型类，又把 K、V 原样传给父类 `LinkedHashMap<K, V>` ，这是 10.4.2 节“保留类型 参数”的方式在继承中的应用；重写的 `removeEldestEntry(Map.Entry<K, V> eldest)` 中，参数类型也跟随 K、V。LinkedHashMap 的三参数构造器把 accessOrder 设为 true 后，每次 get 都会把元素移到链表末 尾，每次 put 插入新的键之后都会调用 `removeEldestEntry` 决定是否删除最老的元素（put 只是覆盖已有键 的值时不会调用）。注意它不是线程安全的（第 16 章），生产环境的本地缓存通常使用成熟的缓存库。另 外，用 `-Xlint:all` 编译会看到 serialVersionUID 的 serial 警告，因为 LinkedHashMap 实现了 Serializable，这与泛型无关。

**练习 10-13 解答**　**排查**：错误信息说 + 的两个操作数分别是 int 和 Object，也就是说 q 的类型是 Object。q 来自 quantities，而 quantities 是用 `var quantities = new ArrayList<>();` 声明的。**根本原** **因**：var 从右边推断类型，菱形从左边推断类型实参，两边都没有线索，quantities 被推断为 `ArrayList<Object>` （10.3.2 节）。Object 不能参与算术运算，也不会被自动拆箱。**修复**：在一边写清类 型：

**Java**

`var quantities = new` ` ArrayList<Integer>();    `` //  `_或_`  List<Integer> quantities = new ArrayList<>(); `

修复后运行结果为 商品总件数：`6` 。**预防**：var 只用在右边类型一目了然的地方，不与菱形一起使用；IDEA 的类型提示（inlay hints）能直接显示推断出的类型。

**练习 10-14 解答**　**排查**：异常发生在 `Collections.copy` ，信息是 `Source does not fit in dest` ，说明 dest 放不下 src。可 backup 明明是 `new ArrayList<>(cartIds.size())` 创建的。**根本原因**：ArrayList 构造 器的 int 参数是**初始容量**，不是元素个数（第 9 章），新列表的 size 仍然是 0。而 `Collections.copy(List<?` `super T> dest, List<? extends T> src)` 是用 set 按下标覆盖 dest 中已有的元素，要求 `dest.size() >=` `src.size()` ，它不会帮你 add。**修复**：复制一个列表，直接使用拷贝构造器或 `List.copyOf` ：

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

**Java**

List\<Long\> backup = new ArrayList\<\>(cartIds); _// 需要可修改的副本_ List\<Long\> snapshot = List.copyOf(cartIds); _// 只读快照_

修复后运行结果为 备份完成：\[1001, 1002, 1003\] 。**预防**：分清 capacity 与 size； Collections.copy 适用 于“覆盖已有元素”的场景，日常复制集合几乎用不到它。

**练习 10-15 解答**　**排查**：现象与 10.7.5 节的调试训练完全一样，元素是 LinkedHashMap，而且这次编译时 连 unchecked 警告都没有。区别在于 TypeReference 是在泛型方法 parseList 里创建的。**根本原因**：匿名 子类的父类声明在编译时就确定了，这里记录的是 TypeReference\<List\<T\>\> ，T 只是方法的类型变量，而不 是调用方的 OrderItemResponse。运行时 Jackson 读到的是一个“上界为 Object 的类型变量”，只好按 Object 处理，把 JSON 对象转换成 LinkedHashMap。调用方的 List\<OrderItemResponse\> 只参与了编译期 的类型推断，并没有被传递到运行时。**修复**：让调用方把元素类型作为类型令牌传进来，在运行时构造完整类 型：

**Java**

static \<T\> List\<T\> parseList(String json, Class\<T\> elementType) throws Exception { JavaType type = MAPPER.getTypeFactory()

 .constructCollectionType(List.class, elementType); return MAPPER.readValue(json, type);

} _// 调用方：List\<OrderItemResponse\> items = parseList(json, OrderItemResponse.class);_

（需要把 import 中的 TypeReference 换成 com.fasterxml.jackson.databind.JavaType 。）修复后运行结 果为 商品总件数：2 。另一种做法是把 TypeReference 交给调用方创建： static \<T\> T parse(String json, TypeReference\<T\> type) ，调用时写 parse(json, new TypeReference\<List\<OrderItemResponse\>\>() { }) 。 **预防**：超类型令牌只能在类型完全确定的地方创建；为 JSON 工具方法编写单元测试，断言反序列化后元素 的真实类型。

**练习 10-16 解答**　**排查**：错误信息 name clash: send(List\<Order\>) and send(List\<User\>) have the same erasure 直接点明了原因。**根本原因**：两个 send 方法只有类型实参不同，擦除后都是 send(List) ，在 class 文件中是同一个方法签名，无法构成重载（10.7.3 节）。**修复**：这两个方法本来就是不同的业务动作，用名 字把它们区分开，可读性反而更好：

**Java**

public void sendMarketingEmails(List\<User\> users) { System.out.println("发送营销邮件：" + users.size() + " 人");

} public void sendShippingNotices(List\<Order\> orders) {

 System.out.println("发送发货通知：" + orders.size() + " 单"); }

分别传入 1 个用户和 2 个订单，运行结果：

发送营销邮件：1 人 发送发货通知：2 单

如果两个方法的逻辑确实完全一样，也可以让 User 和 Order 实现同一个接口，再写一个 send(List\<? extends Notifiable\> targets) 。**预防**：不要指望靠泛型参数区分重载；方法名应当表达业务含义，而不是依

Java 后端开发完整自学教材 · 第一卷（中） 第 10 章 泛型

### 赖参数类型。

### 练习 10-17 解答　参考观察记录：（1） javap -s Box 中， public T get(); 是 Signature 属性记录的泛型

签名，descriptor 是 ()Ljava/lang/Object; ；构造器和 set 的 descriptor 都是 (Ljava/lang/Object;)V ，说 明 T 被擦除成了 Object，而泛型信息只以元数据的形式保留。（2） javap -c ErasureBytecode 中， List.add 和 List.get 的签名都使用 Object，偏移 24 处有一条 checkcast java/lang/String ，这就是编 译器替我们插入的转换。（3） javap -v 显示参数为 Object 的那个 compare 方法的访问标志是 (0x1041) ACC\_PUBLIC, ACC\_BRIDGE, ACC\_SYNTHETIC ，方法体是两次 checkcast 加一次 invokevirtual。（4）用 - Xlint:unchecked 编译 RawListDemo，三次 add 调用各得到一条 unchecked call to add(E) as a member of the raw type List ；用 -Xlint:rawtypes 编译，第 7 行的 List 和 ArrayList 各得到一条 found raw type 。观察记录的重点应当是：**泛型信息在声明上保留、在执行中消失，类型安全靠编译器插入的** **checkcast 维持；原始类型让编译器无法插入正确的检查。**

### 练习 10-18 解答　参考分析表（签名来自 JDK 21 的 javap 输出，省略了包名与 public 、 default 修饰

### 符，补上了参数名；max 一行按 JDK 源码写出了 Object & ，javap 不显示它，见 10.6.5 节）：

| **方法签名** | **类型参数与边界** | **参数角色** | **代入 MiniMall 类型** |
| --- | --- | --- | --- |
| static \<T extends Comparable\<? super T\>\>void sort(List\<T\> list) | T 能与自身或父类型比较 | list 既读又写，用T | List\<LocalDate\> 可以排序 |
| static \<T extends Object & Comparable\<?super T\>\> T max(Collection\<? extends T\>coll) | 同上， Object &保证擦除为Object | coll 是生产者 | 传 List\<LocalDate\> ，返回LocalDate |
| static \<E\> List\<E\> copyOf(Collection\<?extends E\> coll) | E 无边界 | coll 是生产者 | List\<Product\> 得到不可变的 List\<Product\> |
| V computeIfAbsent(K key, Function\<? superK, ? extends V\> fn) | 使用 Map 的 K、V | fn 消费 K、生产 V | Map\<Long, List\<Order\>\> 中按用户 id 分组 |
| \<U\> Optional\<U\> map(Function\<? super T, ?extends U\> mapper) | 方法声明 U | mapper 消费 T、生产 U | Optional\<Product\> 转换为Optional\<String\> |
| static \<T, U extends Comparable\<? superU\>\> Comparator\<T\> comparing(Function\<?super T, ? extends U\> keyExtractor) | U 必须可比较 | keyExtractor 消费T、生产 U | comparing(Product::getPrice) 得到Comparator\<Product\> |

### 做这张表的目的不是背下这些签名，而是练出一种能力：看到任何泛型签名，都能在一分钟内说出“谁提供数 据、谁接收数据、结果是什么类型”。Spring 部分可以在第 30 章之后用同样的方法补充，例如 ResponseEntity.ok 、 CrudRepository.save 、 Page.map 。

## Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**PHASE 2 · JAVA CORE · JAVA 核心**

**第 11 章**

# 异常处理

_Chapter 11 · Exception Handling_

**本章学习目标**

- 解释异常的作用与传播过程，画出 Throwable、Error、Exception、RuntimeException 的层次关 系，并区分受检异常与非受检异常。
- 准确预测 try / catch / finally 在正常结束、抛出异常、执行 return 等情况下的执行顺序，说清 finally 中 return 的危害。
- 使用 try-with-resources 安全地释放资源，并解释 suppressed 异常是怎样产生和保存的。
- 为 MiniMall 设计业务异常体系： `ErrorCode` 枚举、 `BusinessException` 基类，以及 `ProductNotFoundException` 、 `InsufficientStockException` 等子类。
- 在分层架构中正确转换异常并保留异常链，识别“吞掉异常”“记录后再抛出”等反模式。
- 读懂包含 `Caused by` 、 `... N more` 、 `Suppressed` 的多层堆栈，快速定位根本原因和第一行自己的代 码。
- 说明 Service 抛出的异常如何经过全局异常处理器，变成 HTTP 状态码与统一的错误 JSON。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 3 章（读错误信息与第一个堆栈跟踪）、第 5 章（方法调用栈）、第 6 章 （NumberFormatException、BigDecimal、 `Objects.requireNonNull` 与快速失败）、第 7 章（封 装与不变式）、第 8 章（继承、多态、枚举与 record）、第 9 章（集合）。
- **本章解决的问题**：前面各章多次见到异常，却一直“只抛不管”。真实后端里，错误处理写得好不 好，决定了系统出问题时是“快速定位、友好提示”，还是“静默失败、数据错乱、日志里什么也查 不到”。本章建立完整的异常观：何时抛、何时捕获、如何设计业务异常、如何读堆栈。
- **后续应用**：第 12 章 Lambda 与受检异常的冲突；第 13 章 `Optional.orElseThrow` ；第 14 章文件 I/O 与反射中的异常；第 16 章多线程中的异常；第 25 章 JDBC 的 `SQLException` 与资源关闭；第 34 章参数校验；第 35 章全局异常处理；第 36 章在日志中记录异常；第 39 章 `@Transactional` 的 回滚规则；第 61 章系统化排障。

### 11.1 什么是异常 MUST KNOW

从第 3 章开始，你已经见过不少红色的错误输出： `NumberFormatException` 、 `ArithmeticException: / by` `zero` 、 `NullPointerException` 。当时我们只是读懂它们，或者先用 `try/catch` 把它们“接住”。本章正式回 答这些问题：异常到底是什么？出错时程序应该怎样报告？谁来处理？

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### 11.1.1 异常是什么

**异常（Exception）** 是程序运行时发生的、让当前操作无法按正常流程继续下去的意外情况，例如要解析的 文本不是数字、要读的文件不存在、要扣减的库存不够。在 Java 中，异常是一个**对象**：发现问题的代码创建 一个异常对象并把它**抛出（throw）**，JVM 沿着调用链寻找能够**捕获（catch）** 它的代码。 一个异常对象携带四类信息：

| **信息** | **回答的问题** | **例子** |
| --- | --- | --- |
| 类型（class） | 出了哪一类问题 | `NumberFormatException` |
| 消息（message） | 具体细节是什么 | `For input string: "abc"` |
| 堆栈（stack trace） | 在哪里发生、经过了哪些调用 | `at QuantityParser.parse(QuantityParser.java:17)` |
| 原因（cause） | 是不是由另一个异常引起的 | 11.8 节 |

**通俗理解** **流水线上的停线拉绳** 汽车工厂的流水线旁有一根拉绳。工人发现零件装不上时，不会悄悄跳过，也不会硬装，而是拉一下绳 子：流水线立刻停下，警报响起，班组长赶来处理。拉绳传递了三件事：出事了、在哪个工位、出了什 么问题。

回到准确的定义：throw 就是“拉绳”，它立刻中断当前方法的正常流程；异常对象记录了“什么问 题、在什么位置”；JVM 沿着调用链向上寻找“班组长”，也就是类型匹配的 catch 块。和工厂不同的 是，如果一直找不到处理者，当前线程就会终止。

### 11.1.2 没有异常机制会怎样：用返回值报告错误

在没有异常机制的语言里（例如 C），函数通常用特殊的返回值报告失败：返回 -1、返回 null、返回 false。 Java 也可以这样写，我们对比一下两种写法：

| `ch11/ReturnCodeVsException.java` | **Java** |
| --- | --- |
| `public` `class` `ReturnCodeVsException` { |  |
| `private` `static` `int stock = 5`; |  |
| ` //  `_写法一：用返回值报告错误。_` 0  ` | _表示成功，_` -1  `_表示数量非法，_` -2  `_表示库存不足_ |
| `static` `int` `deductByCode`(`int` | `  quantity) { ` |

```
        if (quantity <= 0) {            return -1;
        }
        if (quantity > stock) {
            return -2;        }
        stock -= quantity;        return 0;
    }
```

| ` //  ` | _写法二：用异常报告错误_ |  |  |
| --- | --- | --- | --- |
| `static` | `void` `deduct`(`int quantity) {` |  |  |
| `if` | `  (quantity <= 0) { ` |  |  |
|  | `throw` `new` `IllegalArgumentException`("购买数量必须大于`  0 ` | ：" | `  + quantity); ` |

```
        }
        if (quantity > stock) {
```

 `throw` `new` `IllegalStateException`("库存不足：剩余 "`  + stock +  `"，需要 "`  + quantity); `

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

```
        }
        stock -= quantity;
    }
```

 `public` `static` `void` `main(String[] args) {` `         deductByCode(10);                     `` //  `_调用方忘了检查返回值_

`         System.out.println( `"写法一：订单已创建，剩余库存 "`  + stock); `

`         deduct(10);                           `` //  `_异常无法被“忘记”_ `         System.out.println( `"写法二：订单已创建，剩余库存 "`  + stock); `

```
    }}
```

### 运行结果：

写法一：订单已创建，剩余库存`  5 ` ` Exception in thread "main" java.lang.IllegalStateException:  `库存不足：剩余`  5 `，需要`  10 `

```
at ReturnCodeVsException.deduct(ReturnCodeVsException.java:22)at ReturnCodeVsException.main(ReturnCodeVsException.java:31)
```

### 两种写法遇到的是同一个问题：库存只有 5 件，却要买 10 件。写法一的调用方忘了检查返回值，程序若无其

### 事地打印出“订单已创建”，在真实系统里，这就是一张没有扣库存的订单，问题要等到发货时才暴露。写法 二的 throw 立刻中断了 `deduct` ，也中断了 `main` ，“写法二：订单已创建”这一行根本没有机会执行。 用返回值报告错误有四个问题，而异常机制恰好逐一解决了它们：

| **返回值报错的问题** | **异常机制的做法** |
| --- | --- |
| 可以被忽略，编译器不会提醒 | 没人处理就中断执行，无法被忽略 |
| 与正常结果混在一起：-1 是错误还是库存？ | 正常结果走返回值，错误走异常，两条通道分离 |
| 信息贫乏：-2 说不清哪个商品、差多少 | 异常对象自带类型、消息和堆栈 |
| 每一层都要手工检查、再往上传 | 中间层不关心时什么都不用写，异常自动向上传播 |

## 11.1.3 异常如何传播

### 异常被抛出后，JVM 按下面的规则寻找处理者：

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

throw：抛出异常对象

当前方法中 有类型匹配的 catch 吗？

| 有 | 没有 |  |
| --- | --- | --- |
| 执行该 catch 块 | 当前方法立即结束 |  |
|  |  | 否 |
| 从 try 语句之后继续执行 | 栈帧弹出，异常交给调用者 |  |

已经是线程最外层的方法？

是

打印堆栈，线程终止

当前方法找不到匹配的 catch 时，它会**立即结束**，不返回任何值，栈帧被弹出，异常在调用点重新开始匹 配。这个逐层退出的过程叫**栈展开（Stack Unwinding）**，途中经过的 finally 块都会执行（11.4 节）。如 果一直退到 main 方法都没人处理，线程默认的未捕获异常处理器会把堆栈打印到标准错误输出，main 线程 终止；没有其他线程在运行时，程序随之以退出码 1 结束，这就是第 3 章看到的现象。 后端程序的情况有所不同。在 Web 服务器中，每个请求由一个线程处理（第 16 章），Tomcat 和 Spring 在 请求线程的最外层捕获了所有异常。一个请求抛出未处理的异常，不会让整个服务器退出，而是让**这一个请求** 失败并返回 HTTP 500，11.11 节会看到真实的效果。所以后端真正要警惕的，往往不是“崩溃”，而是另一 种更隐蔽的情况：**错误被隐藏**。异常被某个空的 catch 吞掉之后，程序看起来一切正常，数据却已经错了 （11.8.3 节）。

**开发者思维** **什么时候用异常，什么时候用返回值？** 第 8 章的 `PaymentResult` 用返回值表达“超过银行卡限额”，而本节又说返回值容易被忽略，两者矛盾 吗？判断标准是：**方法能不能完成它承诺的事**。

- 方法承诺“扣减库存”“查出这个商品”“保存订单”，却做不到（库存不足、商品不存在、数据库 宕机），应该抛异常，调用方不能假装它成功了。
- 方法本来就是在“问一个问题”，否定的答案是正常结果： `isUsernameAvailable` 返回 false、 `Map.get` 查不到时返回 null、第 13 章的 `Optional` 。支付渠道“拒绝扣款”是一次支付尝试的正常 结果之一，用 `PaymentResult` 表达也合理。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

经验法则：调用方**每次都必须分支处理**的结果，用返回值；调用方通常处理不了、只能向上报告的失 败，用异常。

### 11.2 异常体系：Throwable、Error 与 Exception MUST KNOW

### 11.2.1 层次结构

Java 中所有能被 throw 的对象，都是 `java.lang.Throwable` 的子类。它下面分成两大分支，常见类型的关系 如下（图中省略了部分中间层，例如 OutOfMemoryError 与 StackOverflowError 都继承自 VirtualMachineError）：

OutOfMemoryError Error

严重错误， 通常不捕获

StackOverflowError

| Throwable |  |  | NullPointerException |  |
| --- | --- | --- | --- | --- |
| 所有异常与 | 所有异常与 | 所有异常与 | 所有异常与 | 所有异常与 |
| 错误的根 |  | IOException |  |  |
|  |  | 受检 |  |  |
|  |  |  | IllegalArgumentException | NumberFormatException |
|  | Exception | RuntimeException |  |  |
|  | 程序可以 | 运行时异常， | IllegalStateException |  |
|  | 处理的异常 | 非受检 |  |  |

IndexOutOfBoundsException SQLException

受检 ArithmeticException

- **Throwable**：定义了消息、堆栈、原因等所有异常共有的能力。
- **Error（错误）**：JVM 或运行环境层面的严重问题，如内存耗尽、栈溢出、类加载失败。应用程序通常无 法从中恢复，也不应该捕获它。
- **Exception（异常）**：程序本身可能遇到、可以合理处理的情况。其中 **RuntimeException（运行时异** **常）** 及其子类是一个特殊分支，11.3 节会讲它为什么特殊。

### 11.2.2 用程序验证继承链

不必死记这张图，可以让程序自己“说出”继承关系：

`ch11/ExceptionHierarchyDemo.java` **Java** `import java.io.FileNotFoundException;`

```
import java.sql.SQLException;
public class ExceptionHierarchyDemo {
    public static void main(String[] args) {        Class<?>[] types = {
            NumberFormatException.class, ArrayIndexOutOfBoundsException.class,            FileNotFoundException.class, SQLException.class,
```

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 StackOverflowError.class, OutOfMemoryError.class };

 for (Class\<?\> type : types) { boolean unchecked = RuntimeException.class.isAssignableFrom(type) \|\| Error.class.isAssignableFrom(type); System.out.println(type.getSimpleName() + (unchecked ? "（非受检）" : "（受检）")); StringBuilder chain = new StringBuilder(" "); Class\<?\> c = type.getSuperclass();

 while (c != Object.class) { _// 沿继承链一直向上_ chain.append(c.getSimpleName()).append(" \> "); c = c.getSuperclass();

 } chain.setLength(chain.length() - 3); _// 去掉最后多余的 " \> "_ System.out.println(chain);

 } }

}

### 运行结果：

NumberFormatException（非受检） IllegalArgumentException \> RuntimeException \> Exception \> Throwable ArrayIndexOutOfBoundsException（非受检）

 IndexOutOfBoundsException \> RuntimeException \> Exception \> Throwable FileNotFoundException（受检）

 IOException \> Exception \> Throwable SQLException（受检）

 Exception \> Throwable StackOverflowError（非受检）

 VirtualMachineError \> Error \> Throwable OutOfMemoryError（非受检）

 VirtualMachineError \> Error \> Throwable

getSuperclass() 返回父类， isAssignableFrom 判断一个类是不是另一个类的子类，它们属于第 14 章的反 射，这里先照着用。从结果中可以读出两个重要事实：NumberFormatException 是 IllegalArgumentException 的子类，所以 catch (IllegalArgumentException e) 也能捕获它； SQLException 直接继承 Exception，是受检异常，这就是 JDBC 代码处处要处理它的原因（第 25 章）。

## 11.2.3 Throwable 里装了什么

| **ch11/ThrowableInfoDemo.java** | **Java** |
| --- | --- |
| public class ThrowableInfoDemo { |  |
| public static void main | (String\[\] args) { |

 try { parseQuantity("3件");

 } catch (IllegalArgumentException e) { System.out.println("类型 : " + e.getClass().getName()); System.out.println("消息 : " + e.getMessage()); System.out.println("toString : " + e);

 System.out.println("栈顶帧 : " + e.getStackTrace()\[0\]); System.out.println("栈帧数量 : " + e.getStackTrace().length); System.out.println("原因 : " + e.getCause()); }

 }

 static int parseQuantity(String text) { try {

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

```
            return Integer.parseInt(text);        } catch (NumberFormatException e) {
```

 `throw` `new` `IllegalArgumentException`("购买数量格式不正确："`  + text, e); ` }

```
    }}
```

### 运行结果：

类型`      : java.lang.IllegalArgumentException ` 消息 : 购买数量格式不正确：`3`件

` toString : java.lang.IllegalArgumentException:  `购买数量格式不正确：`3`件 栈顶帧`    : ThrowableInfoDemo.parseQuantity(ThrowableInfoDemo.java:19) `

栈帧数量`  : 2 ` 原因`      : java.lang.NumberFormatException: For input string: "3 `件"

| **方法** | **作用** | **注意** |
| --- | --- | --- |
| `getMessage()` | 异常消息 | 可能为 null |
| `toString()` | 形如 类名: 消息 的字符串 | 打印时比 `getMessage()` 多了类型信息 |
| `getStackTrace()` | 栈帧数组，下标 0 是异常对象被创建的位置 | 在异常对象创建时填充 |
| `getCause()` | 引起它的原因异常 | 11.8 节 |
| `getSuppressed()` | 被抑制的异常 | 11.5 节 |
| `printStackTrace()` | 打印完整堆栈 | 生产代码改用日志框架（第 36 章） |

### 注意“栈帧数量”是 2：只有 `parseQuantity` 和 `main` 。堆栈记录的是异常对象被创建（new）那一刻的调用

### 链，Throwable 的构造器会调用 `fillInStackTrace()` 把当前调用栈抓取下来。所以在哪里 new 异常，堆栈 就指向哪里；第 19 行正是 `throw new IllegalArgumentException(...)` 所在的行。

### 11.2.4 Error 与 Exception 的区别

### 两者的根本区别在于能不能、该不该由程序处理。Exception 表示程序逻辑或外部输入层面的问题，可以捕

### 获、转换、重试；Error 表示运行环境已经出了严重问题，程序往往无能为力。常见的 Error：

| **Error** | **什么时候出现** | **详见** |
| --- | --- | --- |
| `OutOfMemoryError` | 堆内存耗尽，例如一次把百万行数据装进 List | 第 15 章 |
| `StackOverflowError` | 递归太深，栈空间耗尽 | 第 5、15 章 |
| `NoClassDefFoundError` | 编译时存在的类，运行时找不到或初始化失败 | 练习 11-15 |
| `ExceptionInInitializerError` | 静态初始化代码抛出了异常 | 练习 11-15 |

### 后端代码中最常遇到的则是各种 RuntimeException：

| **异常** | **典型原因** | **后端中的例子** |
| --- | --- | --- |
| `NullPointerException` | 在 null 上调用方法、拆箱 | 数据库 NULL 拆箱（第 6 章） |
| `IllegalArgumentException` | 参数不合法 | 价格为负、非法的枚举名（第 7、8 章） |
| `NumberFormatException` | 字符串不是合法数字 | 解析请求参数 |

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

| **异常** | **典型原因** | **后端中的例子** |
| --- | --- | --- |
| `IllegalStateException` | 对象当前状态不允许该操作 | 已发货的订单再取消（第 8 章） |
| `IndexOutOfBoundsException` | 下标越界 | `split` 的结果长度不够（第 6 章） |
| `ArithmeticException` | 整数除零、BigDecimal 除不尽 | 计算平均价（第 6 章） |
| `ClassCastException` | 强制类型转换失败 | 向下转型（第 8 章） |
| `UnsupportedOperationException` | 对象不支持该操作 | 修改 `List.of` 的结果（第 9 章） |

**常见错误** **在业务代码中捕获 Throwable 或 Error** **错误写法**：

**Java**

```
try {
    exportAllOrders();
```

} ` catch (Throwable t) {           `` //  `_连_`  OutOfMemoryError  `_也一起“处理”掉_ `return` "导出失败，请重试";

```
}
```

**后果**：OutOfMemoryError 发生时，JVM 的内存已经极度紧张，其他线程可能在同一时刻失败，程序 状态可能已经不一致。吞掉它让进程带病运行，用户反复点“重试”，每次都把内存撑爆。 `catch` `(Throwable)` 还会吞掉 StackOverflowError 这类明确表示“代码有 bug”的错误。 **正确写法**：业务代码只捕获具体的 Exception 子类。Error 交给 JVM 和运维手段：用 - `XX:+HeapDumpOnOutOfMemoryError` 留下内存快照（第 15 章），由容器平台或进程管理器重启服务（第 51、52 章）。只有框架的最外层（Web 容器、线程池的工作线程）才会捕获 Throwable，目的也只是 记录日志，再决定是否继续运行。

### 11.3 受检异常与非受检异常 MUST KNOW

### 11.3.1 编译器到底检查什么

**受检异常（Checked Exception）**：Exception 及其子类中，除 RuntimeException 分支以外的所有异常， 例如 IOException、SQLException。编译器强制要求：调用一个可能抛出受检异常的方法时，要么用 try- catch 捕获它，要么在自己的方法签名上用 throws 声明“我会继续往外抛”。这条规则叫“捕获或声明” （Catch or Specify）。

**非受检异常（Unchecked Exception）**：RuntimeException、Error 以及它们的子类。编译器不做任何检 查，可以不捕获、也不声明。

下面的代码读取一个商品数据文件，既没有捕获也没有声明：

`ch11/CheckedDemo.java` **Java** `import java.nio.file.Files;`

```
import java.nio.file.Path;public class CheckedDemo {
    public static void main(String[] args) {
        String text = Files.readString(Path.of("products.csv"));
```

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 System.out.println(text.length()); }

}

### 编译结果：

CheckedDemo.java:6: 错误: 未报告的异常错误IOException; 必须对其进行捕获或声明以便抛出 String text = Files.readString(Path.of("products.csv"));

 ^ 1 个错误

### 英文环境下的提示是 unreported exception IOException; must be caught or declared to be thrown ，搜

### 索资料时用得上。 Files.readString 的签名是 public static String readString(Path path) throws IOException ，编译器读到 throws 子句，就要求调用方表态。第一种表态方式是捕获：

**ch11/CheckedFixDemo.java** **Java**

import java.io.IOException; import java.nio.file.Files;

import java.nio.file.Path;

public class CheckedFixDemo { public static void main(String\[\] args) {

 try { String text = Files.readString(Path.of("products.csv"));

 System.out.println("读取成功，共 " + text.length() + " 个字符"); } catch (IOException e) {

 System.out.println("读取失败：" + e); }

 } }

### 运行结果（当前目录下没有这个文件）：

读取失败：java.nio.file.NoSuchFileException: products.csv

### 实际抛出的是 NoSuchFileException，它是 IOException 的子类，所以能被 catch (IOException e) 捕获，

### 这正是第 8 章的多态。第二种表态方式是声明：把 main 写成 public static void main(String\[\] args) throws IOException ，异常就会继续向外抛，最终由 JVM 打印堆栈。示例程序可以这样偷懒，业务代码中的 取舍见 11.3.4 节。

### 深入原理 受检异常只存在于编译期

- “捕获或声明”完全由 javac 检查。在 class 文件中，方法的 throws 列表只是一项名为 Exceptions 的属性；JVM 执行 athrow 指令抛出异常时，根本不区分它是否受检。
- 因此，同样运行在 JVM 上的 Kotlin 没有受检异常，调用 Files.readString 不需要任何 try-

### catch。

- Java 中也有绕过编译检查的技巧：利用泛型擦除（第 10 章）“偷偷抛出”受检异常，Lombok 的

### @SneakyThrows 就是这样实现的。了解即可，业务代码不要这样做，否则调用方根本不知道自己会收 到一个受检异常。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### 11.3.2 两者的对比

| **对比项** | **受检异常** | **非受检异常** |
| --- | --- | --- |
| 范围 | Exception 中除 RuntimeException 外的子类 | RuntimeException、Error 及其子类 |
| 编译器 | 强制捕获或声明 | 不检查 |
| 典型含义 | 外部环境导致，调用方可能恢复 | 编程错误、违反业务规则、无法恢复 |
| 例子 | IOException、SQLException、InterruptedException | NullPointerException、IllegalArgumentException |
| Spring`@Transactional` 默认 | 不回滚 | 回滚 |

### 11.3.3 该用哪一种

Java 设计受检异常时的设想是：

- 调用方**能够合理地恢复**、而且**必须意识到**的情况，用受检异常。例如文件不存在时提示用户换一个文件， 网络中断时稍后重试。
- **编程错误**用非受检异常：参数为 null、下标越界、对象状态不对。调用方应该去修 bug，而不是“恢 复”。

这个设想在类库层面依然成立，JDK 的 I/O 和 JDBC API 都遵循它。但在后端业务代码中，业界形成了另一 种共识。

### 11.3.4 现代 Java 与 Spring 的趋势：业务异常用非受检

现代后端项目的普遍做法是：**业务异常继承 RuntimeException；底层的受检异常在最贴近来源的地方转换** **成非受检异常**。理由有四个。

1. **throws 会层层“传染”。** 假如 Repository 声明了 `throws SQLException` ，调用它的 Service 也必须声

明，Controller 再声明……可中间层根本处理不了数据库错误：

**Repository** **Service** **Controller**

throws SQLException 处理不了，只能 throws SQLException 还是处理不了，继续 throws

**全局异常处理器**

真正处理它的地方

每一层的签名都被底层细节污染，底层换一种实现（例如从 JDBC 换成调用远程服务），所有上层签名都要跟 着改。

2. **与 Lambda 格格不入。** JDK 为 Lambda 和 Stream 准备的函数式接口（ `java.util.function` 包，例如

`forEach` 接收的 Consumer）的方法都没有声明受检异常（第 12 章），Lambda 中不能直接抛出它：

`ch11/LambdaChecked.java` **Java**

```
import java.nio.file.Files;import java.nio.file.Path;
import java.util.List;
public class LambdaChecked {
```

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理 `public` `static` `void` `main(String[] args) {`

```
        List<String> files = List.of("a.csv", "b.csv");
        files.forEach(f -> System.out.println(Files.readString(Path.of(f)).length()));    }
}
```

` LambdaChecked.java:8:  `错误: 未报告的异常错误` IOException;  `必须对其进行捕获或声明以便抛出 `         files.forEach(f -> System.out.println(Files.readString(Path.of(f)).length())); ` ^

` 1  `个错误

这时只能在 Lambda 里写 try-catch，把它包装成非受检异常再抛出。JDK 8 为此专门增加了 `java.io.UncheckedIOException` 。

3. **Spring 的选择。** Spring 把 JDBC 的受检异常 SQLException 统一翻译成非受检的 DataAccessException 体系（第 33 章）； `@Transactional` 默认只在遇到 RuntimeException 和 Error 时回 滚事务（第 39 章）。如果业务异常是受检的，“库存不足”抛出后事务**默认不会回滚**，之前已经执行的 SQL 会被提交。
4. **统一处理。** 业务异常最终由全局异常处理器统一转换成错误响应（11.11 节），中间层只需让它通过，不 需要声明，也不需要捕获。

**常见错误** **把业务异常设计成受检异常** **错误写法**： `public class InsufficientStockException extends Exception { ... }` **后果**：从 Repository 到 Controller，每个方法签名都要加上 `throws InsufficientStockException` ，或 者写一堆 catch 把它包起来；更严重的是，在 Spring 中它不会触发 `@Transactional` 的默认回滚，扣了 一半的库存、已经写入的订单明细会被提交，数据从此不一致。

**正确写法**：让 `InsufficientStockException` 继承 `BusinessException` ，而 `BusinessException` 继承 RuntimeException（11.7 节）。如果确实要让受检异常触发回滚，必须显式写

`@Transactional(rollbackFor = Exception.class)` （第 39 章）。

**开发者思维** **受检异常是一个失败的设计吗？** 不能简单这样下结论。受检异常的初衷很好：让“可能失败”成为方法契约的一部分，逼调用方思考失 败路径。问题在于**大多数调用方处理不了它**，强制声明换来的往往是空 catch，或者一路 throws 到顶。 所以现代后端采用折中方案：在**最贴近来源的那一层**处理或转换受检异常，例如 Repository 转换 SQLException、调用外部 API 的客户端转换 IOException，之后一律以非受检异常的形式向上传播。 转换时保留原始异常作为 cause（11.8 节），信息一点也不会丢，上层代码也不会被污染。

### 11.4 try / catch / finally MUST KNOW

### 11.4.1 基本语法与执行流程

**Java**

`try` { ` //  `_可能抛出异常的代码_

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

} catch (异常类型A e) { _// 处理 A 类异常_

} catch (异常类型B e) { _// 处理 B 类异常_

} finally { _// 无论是否发生异常都会执行的收尾代码_ }

### try 后面至少要跟一个 catch 或一个 finally（11.5 节的 try-with-resources 例外，两者都可以不写）； catch 的参数 e 就是被捕获的异常对象，只在这个 catch 块内有效。下面的程序把 12 件商品平均装箱，用 三个输入分别走三条不同的路径：

**ch11/TryCatchFinallyFlow.java** **Java**

public class TryCatchFinallyFlow { public static void main(String\[\] args) { String\[\] inputs = {"4", "abc", "0"}; for (String input : inputs) { try {

 pack(input); } catch (RuntimeException e) { System.out.println("main : 捕获到 " + e); }

 System.out.println("------"); }

 }

 _// 把 12 件商品平均装进 quantity 个箱子_ static void pack(String input) { try {

 System.out.println("try : 解析 " + input); int quantity = Integer.parseInt(input); int perBox = 12 / quantity; _// quantity 为 0 时抛出 ArithmeticException_ System.out.println("try : 每箱 " + perBox + " 件"); } catch (NumberFormatException e) { System.out.println("catch : 不是数字，" + e.getMessage()); } finally {

 System.out.println("finally: 总会执行"); }

 System.out.println("pack : try 语句之后的代码"); }

}

### 运行结果：

try : 解析 4 try : 每箱 3 件

finally: 总会执行 pack : try 语句之后的代码

------ try : 解析 abc

catch : 不是数字，For input string: "abc" finally: 总会执行

pack : try 语句之后的代码 ------ try : 解析 0

finally: 总会执行 main : 捕获到 java.lang.ArithmeticException: / by zero ------

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

三条路径可以总结成一张图：

执行 try 块

try 块中抛出异常了吗？

抛出了

有类型匹配的 catch 吗？

没有 有 没有

跳过 try 中剩余的代码 执行 finally

执行匹配的 catch

异常继续抛给调用者

执行 finally 执行 finally

try 之后的代码不执行

继续执行 try 语句之后的代码

- 输入 `"4"` ：try 完整执行，finally 执行，然后继续后面的代码。
- 输入 `"abc"` ： `parseInt` 抛出 NumberFormatException，try 中剩余的语句被跳过，进入匹配的

catch；异常被处理，finally 执行后程序照常往下走。

- 输入 `"0"` ：除零抛出 ArithmeticException，没有 catch 能匹配它，finally 照样执行，然后异常离开

`pack` ，“try 语句之后的代码”没有打印，最终被 main 中的 catch 捕获。

还有一条规则常让初学者困惑：在 try 中赋值的变量，在 try 之后可能“没有值”。

| `ch11/UninitTry.java` |  | **Java** |
| --- | --- | --- |
| `public` `class` `UninitTry` { |  |  |
| `public` `static` `void` | `main(String[] args) {` |  |

```
        int page;        try {
            page = Integer.parseInt(args[0]);        } catch (NumberFormatException e) {
```

`             System.out.println( `"页码不是数字"`);` }

```
        System.out.println(page);
```

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 } }

UninitTry.java:9: 错误: 可能尚未初始化变量page System.out.println(page);

 ^ 1 个错误

### 编译器的推理很严谨：如果 parseInt 抛出异常，赋值就没有发生，而 catch 里也没有给 page 赋值。修复方

### 法是在 catch 中给出默认值（ page = 1; ），或者在声明时就初始化。这正是第 4 章提到的“只在 try 代码块 中赋了值”的情况。

## 11.4.2 多个 catch 与 catch 的顺序

### 抛出异常后，JVM 从上到下依次检查每个 catch，选中第一个类型匹配的（抛出的异常是该类型或其子类，

### 相当于 instanceof 判断），只执行这一个 catch。由此得出一条硬性规则：子类异常的 catch 必须写在父类 之前。否则子类的 catch 永远轮不到，编译器会把这种“不可达的代码”当作错误。 Java 7 起，处理方式相同的几种异常可以合并成一个多重捕获（multi-catch）：

**Java**

} catch (IOException \| SQLException e) { _// e 隐式为 final，不能重新赋值_ throw new IllegalStateException("导出订单失败", e);

}

### 竖线两边的类型不能有继承关系，否则编译失败，练习 11-12 会遇到这个错误。

### 调试训练 调整 catch 之后，项目编译不通过

### 现象（Symptom）：小林负责发送“支付成功”短信。为了让“模板文件不存在”时提示更友好，他 在原有的 catch (IOException e) 后面新加了一个 catch，项目随即编译失败：

**ch11/CatchOrderBug.java** **Java**

import java.io.IOException; import java.nio.file.Files;

import java.nio.file.NoSuchFileException; import java.nio.file.Path;

public class CatchOrderBug { public static void main(String\[\] args) {

 System.out.println(loadTemplate("order-paid.txt")); }

 _// 读取“支付成功”短信模板_ static String loadTemplate(String name) {

 try {

| return |  Files.readString(Path.of("templates", name)); |
| --- | --- |
|  } catch |  (IOException e) { |
| return | "读取模板失败：" + e.getMessage(); |
|  } catch |  (NoSuchFileException e) { |
| return | "模板不存在：" + name; |

 } }

}

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**错误信息（Error Message）**：

` CatchOrderBug.java:17:  `错误: 已捕获到异常错误`NoSuchFileException` `         } catch (NoSuchFileException e) { `

 ^ ` 1  `个错误

**可能原因（Possible Causes）**：1. 没有导入 NoSuchFileException；2. 同一个异常类型写了两次 catch；3. catch 的顺序与继承关系冲突。

**排查过程（Investigation）**：1. 错误不是“找不到符号”，说明导入没有问题，排除原因 1。2. 提示的 意思是“走到这个 catch 时，NoSuchFileException 已经被捕获过了”，可是前面只有一个 `catch` `(IOException e)` 。3. 在 IDEA 中对 NoSuchFileException 按 Ctrl+H 查看类层次： NoSuchFileException → FileSystemException → IOException，它是 IOException 的子类。 **根本原因（Root Cause）**：catch 按从上到下的顺序匹配， `catch (IOException e)` 已经能接住所有 IOException 的子类，后面的 `catch (NoSuchFileException e)` 永远不可能执行，Java 把不可达的代码 视为编译错误。

**修复（Fix）**：

**Java**

} ` catch (NoSuchFileException e) {                `` //  `_子类在前_ `return` "模板不存在："`  + name; `

} ` catch (IOException e) {                        `` //  `_父类兜底_ `return` "读取模板失败："`  + e.getMessage(); `

```
}
```

修复后运行，输出 模板不存在：`order-paid.txt` 。 **预防（Prevention）**：catch 永远按“从具体到一般”排列；不确定继承关系时用 IDEA 查看类层次； 新增 catch 之前先问自己，这两种异常真的需要不同的处理吗？如果不需要，一个父类 catch 就够了。

### 11.4.3 finally 的执行规则

finally 块在 try 语句结束时执行，不论 try 是正常结束、抛出异常、执行了 return，还是用 break、 continue 跳出。这让它成为释放资源、恢复状态（例如释放锁，第 16 章）的标准位置。但“总会执行”有 例外，以下情况 finally 不会执行：

1. try 或 catch 中调用了 `System.exit()` ：JVM 直接开始退出，不再回到 finally（练习 11-8）。
2. JVM 崩溃，或者进程被强制杀死（ `kill -9` 、任务管理器“结束进程”）、机器断电。
3. try 中出现死循环或死锁，永远走不到 finally。
4. 守护线程（Daemon Thread）中的 finally：所有非守护线程结束时 JVM 直接退出，守护线程里还没执行 的 finally 就不会执行了（第 16 章）。

finally 与 return 同时出现时，又会怎样？

| `ch11/FinallyReturnDemo.java` | **Java** |
| --- | --- |
| `public` `class` `FinallyReturnDemo` { |  |
| `public` `static` `void` `main` | `(String[] args) {` |

`         System.out.println("1. finally  `修改局部变量："`  + returnPrimitive()); ` `         System.out.println("2. finally  `修改对象内容："`  + returnObject()); `

`         System.out.println("3. try  `与`  finally  `都`  return `："`  + returnTwice()); `

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 System.out.println("4. try 抛异常，finally 中 return：" + swallow()); }

 static int returnPrimitive() { int stock = 10;

 try { return stock; _// 返回值 10 在这一刻就确定了_ } finally {

 stock = 0; _// 只改了局部变量，不影响已确定的返回值_ }

 }

 static StringBuilder returnObject() { StringBuilder log = new StringBuilder("下单"); try {

 return log; _// 确定下来的是“引用”_ } finally {

 log.append(" -\> 释放锁"); _// 修改的是同一个对象_ }

 }

 static int returnTwice() { try {

 return 1; } finally {

 return 2; _// 覆盖了 try 中的返回值_ }

 }

| static |  | int |  | swallow | () { |
| --- | --- | --- | --- | --- | --- |
| try |  { |  |  |  |  |
|  |  | throw |  | new | IllegalStateException("库存不足"); |

 } finally { return -1; _// 异常被悄无声息地丢弃_ }

 } }

### 运行结果：

1. finally 修改局部变量：10
2. finally 修改对象内容：下单 -\> 释放锁
3. try 与 finally 都 return：2
4. try 抛异常，finally 中 return：-1

### 前两行说明了 return 的真实过程：执行 return stock; 时，先计算表达式的值并暂存起来，再执行 finally，

### 最后才把暂存的值返回。finally 把局部变量 stock 改成 0，影响不到已经暂存的 10；而第二个方法暂存的是 StringBuilder 的引用，finally 通过同一个引用修改了对象内容，调用方当然看得到。这和第 5 章讲的值传递 是同一个道理。

### 深入原理 finally 在字节码中是怎样实现的

### 用 javap -c -p FinallyReturnDemo 查看 returnPrimitive 的字节码（注释为笔者所加）：

 static int returnPrimitive(); Code:

 0: bipush 10 // stock = 10（局部变量槽位 0）

 2: istore\_0 3: iload\_0 // 读出 stock 的值

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理 `        4: istore_1              //  `存进一个“隐藏变量”（槽位`  1 `）：返回值在此确定

`        5: iconst_0              // finally  `代码的第一份拷贝：`stock = 0` `        6: istore_0 `

`        7: iload_1               //  `取回隐藏变量 `        8: ireturn               //  `返回`  10 `

`        9: astore_2              //  `异常路径：先把异常对象存起来 `       10: iconst_0              // finally  `代码的第二份拷贝

```
      11: istore_0      12: aload_2
```

`       13: athrow                //  `重新抛出原来的异常 `     Exception table: `

```
       from    to  target type           3     5     9   any
```

可以看到两个事实：

- **finally 的代码被复制到了每一条出口路径上**：正常返回路径（偏移 5～6）一份，异常路径（偏移 10～11）一份。try 中每多一个 return，就多一份拷贝。
- **异常表（Exception table）** 中类型为 `any` 的条目表示：偏移 3 到 5（不含 5，正是 try 块对应的 指令）之间抛出的任何异常，都跳到偏移 9 处理，执行完 finally 的拷贝后用 `athrow` 原样抛出。所 谓“finally 总会执行”，就是编译器替你在每个出口都写了一遍收尾代码。

catch 也是这样实现的：每个 catch 在异常表中对应一个条目，type 一列写着它要捕获的异常类，JVM 按条目顺序查找匹配项，这就是 11.4.2 节“从上到下匹配”的底层依据。

### 11.4.4 finally 中 return 的陷阱

再看运行结果的后两行。第 3 行，finally 中的 `return 2` **覆盖**了 try 中的返回值。第 4 行更危险：try 中抛出 了“库存不足”，可方法却正常返回了 -1，**异常被彻底丢弃**，没有任何痕迹。

Java 语言规范的规则是：如果 finally 块本身“非正常结束”（执行了 return、throw、break 或 continue），那么整个 try 语句就以 finally 的结果为准，try 或 catch 中原有的返回值或异常一律作废。同 理，finally 中抛出的新异常会**取代**原来的异常，原始异常从此丢失。在 finally 中关闭资源时最容易出现这种 情况，11.5 节的 try-with-resources 专门解决了它。

javac 能发现这种写法，但默认不提示，需要加上 `-Xlint:finally` ：

` FinallyReturnDemo.java:32:  `警告` : [finally] finally  `子句无法正常完成 }

 ^ ` FinallyReturnDemo.java:40:  `警告` : [finally] finally  `子句无法正常完成

```
        }        ^
```

` 2  `个警告

IntelliJ IDEA 也会对 finally 中的 return 给出 “'return' inside 'finally' block” 警告。

**调试训练** **无效的优惠券也能“使用成功”** **现象（Symptom）**：测试同学在下单页输入了一个根本不存在的优惠券码 `FAKE99` ，页面没有任何错误 提示，订单按原价 199.00 元创建，前端却显示“优惠券已使用”。日志里只有一条 WARN。计算应付 金额的代码如下：

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**ch11/CouponBug.java** **Java**

| import |  java.math.BigDecimal; |  |  |  |
| --- | --- | --- | --- | --- |
| import |  java.math.RoundingMode; |  |  |  |
| public | class CouponBug { |  |  |  |
| public | static void | main |  | (String\[\] args) { |
|  | BigDecimal total =  |  | new | BigDecimal("199.00"); |

 System.out.println("使用 SAVE20：应付 " + payable(total, "SAVE20")); System.out.println("使用 FAKE99：应付 " + payable(total, "FAKE99"));

 }

 static BigDecimal payable(BigDecimal total, String couponCode) { BigDecimal result = total;

 try { result = total.subtract(discountOf(couponCode));

 return result; } catch (IllegalArgumentException e) {

 System.out.println("\[WARN\] 优惠券校验失败：" + e.getMessage()); throw e; _// 本意：让调用方提示用户“优惠券无效”_ } finally {

 return result.setScale(2, RoundingMode.HALF\_UP); _// 想统一保留两位小数_ }

 }

| static | BigDecimal discountOf(String couponCode) { |
| --- | --- |
| if ( | "SAVE20".equals(couponCode)) { |
|  | return new BigDecimal("20"); |
|  } |  |
| throw | new IllegalArgumentException("优惠券不存在：" + couponCode); |

 } }

### 错误信息（Error Message）：没有异常，只有一条日志和错误的业务结果：

使用 SAVE20：应付 179.00 \[WARN\] 优惠券校验失败：优惠券不存在：FAKE99

使用 FAKE99：应付 199.00

### 可能原因（Possible Causes）：1. 前端没有处理接口返回的错误；2. discountOf 没有抛出异常；3.

### 异常在传给调用方的途中丢失了。

**排查过程（Investigation）**：1. 日志中的 WARN 证明 discountOf 抛出了异常，catch 也执行了，排 除原因 2。2. 在 catch 的 throw e 和 finally 的 return 两行各打一个断点调试：程序先停在 throw e ， 继续执行后竟停在了 finally 的 return，随后 payable 正常返回 199.00，调用方根本没收到异常，排除 原因 1。3. 用 javac -Xlint:finally 重新编译，得到“finally 子句无法正常完成”的警告，问题锁定 在 finally。

### 根本原因（Root Cause）：开发者为了让“所有路径”都保留两位小数，把 return 写进了 finally。 finally 的 return 让整个 try 语句以“正常返回”结束，catch 中重新抛出的异常被丢弃，无效优惠券就 这样“通过”了校验。

### 修复（Fix）：finally 只做清理，不写 return；统一的处理放在正常路径上。顺带去掉“记录日志后再

### 抛出”的写法（原因见 11.10.3 节）：

**Java**

static BigDecimal payable(BigDecimal total, String couponCode) { BigDecimal discount = discountOf(couponCode); _// 无效时异常直接交给调用方_

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理 `return total.subtract(discount).setScale(2, RoundingMode.HALF_UP);`

```
}
```

修复后的运行结果中，第二次调用抛出了 ` java.lang.IllegalArgumentException:  `优惠券不存在： `FAKE99` ，调用方据此返回 400，前端提示“优惠券无效”。

**预防（Prevention）**：团队规范中明确“finally 中禁止 return 和 throw”；构建时开启 - `Xlint:finally` （第 18 章可以在 Maven 编译插件中统一配置）；Code Review 时把 finally 中的 return 当作必查项。

### 11.5 try-with-resources 与 AutoCloseable MUST KNOW

### 11.5.1 为什么需要它

**资源（Resource）** 指数据库连接、文件句柄、网络连接这类由操作系统或其他进程分配、数量有限、用完必 须归还的东西。垃圾回收器只负责回收内存，不会及时帮你关闭文件和连接。忘记关闭的后果，第 2 章已经 提到过：连接堆积在 CLOSE\_WAIT 状态，直到连接数或文件句柄耗尽。落到具体的程序上，就是数据库连接 池被借空（练习 11-13、第 25 章），或者打开的文件超过操作系统的句柄上限，报出 “Too many open files”。

Java 7 之前，关闭资源要这样写：

**Java**

```
BufferedReader reader = null;try {
    reader = Files.newBufferedReader(path);    return reader.readLine();
} finally {
    if (reader != null) {
        try {
            reader.close();
```

 } `catch (IOException e) {` ` //  `_关闭失败怎么办？吞掉它？再抛出又会覆盖_`  try  `_中的异常_

```
        }    }
}
```

为了一行业务代码，写了将近十行收尾逻辑，而且问题不少：要记得判 null； `close()` 本身会抛受检异常； close 抛出的异常会覆盖 try 中真正的错误；有两三个资源时，嵌套会更深。**try-with-resources**（Java 7） 就是为解决这些问题而生的。

### 11.5.2 语法与执行顺序

在 try 后面的括号里声明资源，多个资源用分号分隔。资源的类型必须实现 `java.lang.AutoCloseable` 接 口，它只有一个方法 `void close() throws Exception` 。

`ch11/TryWithResourcesDemo.java` **Java** `public` `class` `TryWithResourcesDemo` {

 `public` `static` `void` `main(String[] args) {` `try` (`DemoResource db = new` `DemoResource`("数据库连接"`);`

 `DemoResource cache = new` `DemoResource`("缓存连接"`)) {`

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 db.execute("SELECT stock FROM products WHERE id = 1001"); cache.execute("非法命令");

 } catch (IllegalStateException e) { System.out.println("catch : " + e.getMessage()); } finally {

 System.out.println("finally: 执行"); }

 } }

_/\*\* 模拟一个用完必须关闭的资源，例如数据库连接 \*/_ class DemoResource implements AutoCloseable {

 private final String name;

 DemoResource(String name) { this.name = name;

 System.out.println("打开 : " + name); }

 void execute(String command) { System.out.println("执行 : " + name + " -\> " + command); if (command.startsWith("非法")) {

 throw new IllegalStateException(name + " 执行失败：" + command); }

 }

 @Override public void close() {

 System.out.println("关闭 : " + name); }

}

### 运行结果：

打开 : 数据库连接 打开 : 缓存连接

执行 : 数据库连接 -\> SELECT stock FROM products WHERE id = 1001 执行 : 缓存连接 -\> 非法命令

关闭 : 缓存连接 关闭 : 数据库连接

catch : 缓存连接 执行失败：非法命令 finally: 执行

### 从输出可以读出 try-with-resources 的规则：

1. **按声明顺序打开，按相反顺序关闭**。后打开的资源往往依赖先打开的资源，例如 JDBC 中 ResultSet 依赖

### Statement，Statement 又依赖 Connection（第 25 章），所以要先关闭后打开、依赖别人的那一个。

2. **关闭发生在 catch 和 finally 之前**。catch 执行时，资源已经关闭了。
3. 无论 try 块正常结束还是抛出异常，资源都会关闭；资源变量为 null 时则跳过它的 close，不会引发 NullPointerException。
4. 括号中声明的变量隐式为 final，只在 try 块内可见。Java 9 起，已经声明好的 effectively final 变量也可 以直接放进括号： try (conn) { ... } 。

## 11.5.3 suppressed 异常

### 如果 try 块抛出了异常，关闭资源时 close 又抛出了异常，调用方会看到哪一个？

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**ch11/SuppressedDemo.java** **Java**

public class SuppressedDemo { public static void main(String\[\] args) {

 try { manualClose();

 } catch (IllegalStateException e) { System.out.println("手写 finally，调用方看到：" + e.getMessage()); }

 withResources(); _// 不捕获，看 JVM 打印的完整堆栈_ }

 static void manualClose() { FlakyConnection conn = new FlakyConnection();

 try { conn.update("UPDATE products SET stock = stock - 1 WHERE id = 1001"); } finally {

 conn.close(); _// close 的异常会覆盖 update 的异常_ }

 }

 static void withResources() { try (FlakyConnection conn = new FlakyConnection()) {

 conn.update("UPDATE products SET stock = stock - 1 WHERE id = 1001"); }

 } }

| _/\*\*_  | _一个很不靠谱的连接：执行 SQL_  | _会失败，关闭也会失败_ |  |  _\*/_ |
| --- | --- | --- | --- | --- |
| class | FlakyConnection implements | AutoCloseable |  { |  |
| void | update(String sql) { |  |  |  |
|  | throw new IllegalStateException | ("SQL  |  | 执行失败：锁等待超时"); |

 }

 @Override public void close() {

 throw new IllegalStateException("关闭连接失败：网络已断开"); }

}

### 运行结果：

手写 finally，调用方看到：关闭连接失败：网络已断开 Exception in thread "main" java.lang.IllegalStateException: SQL 执行失败：锁等待超时

at FlakyConnection.update(SuppressedDemo.java:30) at SuppressedDemo.withResources(SuppressedDemo.java:22)

at SuppressedDemo.main(SuppressedDemo.java:8) Suppressed: java.lang.IllegalStateException: 关闭连接失败：网络已断开

at FlakyConnection.close(SuppressedDemo.java:35) at SuppressedDemo.withResources(SuppressedDemo.java:21) ... 1 more

- **手写 finally**：close 抛出的异常取代了 update 的异常。调用方只看到“网络已断开”，真正的根因“锁

### 等待超时”消失得无影无踪，排查方向从一开始就错了。

- **try-with-resources**：主异常是 try 块中的“锁等待超时”，close 的异常没有覆盖它，而是通过

### addSuppressed 附加在主异常上，成为被抑制的异常（Suppressed Exception）。堆栈中缩进的 Suppressed: 一段就是它，程序中可以用 e.getSuppressed() 取得这个数组。主次分明，一个也不丢。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

## 11.5.4 编译器做了什么

### 深入原理 try-with-resources 的“翻译”结果

### try-with-resources 是一种语法糖，javac 会把它翻译成普通的 try-catch-finally。 withResources 方法

### 大致相当于下面的代码（示意，省略了部分细节）：

**Java**

FlakyConnection conn = new FlakyConnection(); Throwable primary = null;

try { conn.update(sql);

} catch (Throwable t) { primary = t; _// 记住主异常_

 throw t; } finally {

 if (conn != null) { if (primary != null) {

 try { conn.close();

 } catch (Throwable closeFailure) { primary.addSuppressed(closeFailure); _// close 的异常附加到主异常上_ }

 } else { conn.close(); _// 没有主异常时，close 的异常正常抛出_ }

 } }

### 用 javap -c -p SuppressedDemo 查看真实的字节码，能看到对 addSuppressed 的调用（节选，为适应 版面压缩了注释前的空格）：

 15: invokevirtual #45 // Method FlakyConnection.close:()V 18: goto 37

 21: astore\_1 22: aload\_0

 23: invokevirtual #45 // Method FlakyConnection.close:()V 26: goto 35

 29: astore\_2 30: aload\_1

 31: aload\_2 32: invokevirtual #50 // Method java/lang/Throwable.addSuppressed:(Ljava/lang/Throwable;)V 35: aload\_1

 36: athrow

### Throwable.addSuppressed 和 getSuppressed 是 Java 7 为了配合 try-with-resources 一起加入的。因 为这里的资源是 new 出来的，编译器知道它不可能为 null，于是省掉了 null 判断，这是现代 javac 的 一个小优化。

## 11.5.5 后端中的资源

| **资源** | **实现AutoCloseable？** | **说明** |
| --- | --- | --- |
| JDBC 的 Connection、PreparedStatement、ResultSet | 是 | 第 25 章；连接池中的 close 表示“归还”，不是断开 |

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

| **资源** | **实现AutoCloseable？** | **说明** |
| --- | --- | --- |
| InputStream、Reader、 `Files.lines` 返回的Stream | 是 | 第 14 章 |
| ExecutorService | 是（JDK 19 起） | close 会等待已提交的任务执行完，第 16 章 |
| Lock | 否 | 必须 `lock()` 之后用 `try { } finally {unlock(); }` ，第 16 章 |
| StringBuilder、List 等普通对象 | 否 | 只占用内存，交给垃圾回收 |

### 最佳实践 资源管理的最佳实践

- 凡是实现了 AutoCloseable 的对象，用完都放进 try-with-resources，并且**把创建写在括号里**。如 果先在外面创建、再进入 try，两行之间一旦抛出异常，资源就泄漏了。
- 自己实现 close 时，保证重复调用没有副作用（幂等），并尽量不抛受检异常：可以把 `throws`

### `Exception` 收窄或去掉，调用方就不必再处理它。 `java.io.Closeable` 是 AutoCloseable 的子接 口，close 声明为 `throws IOException` ，并明确要求幂等。

- 不要在 try-with-resources 块内返回一个依赖资源的对象，例如尚未读取的 ResultSet 或 Stream： 方法返回时资源已经关闭，调用方拿到的是一个“死”对象。
- 练习 11-13 是一个真实的连接泄漏场景，建议亲手调试一遍。

### 11.6 throw 与 throws MUST KNOW

### 两个关键字只差一个字母，作用完全不同：

| **对比项** | **throw** | **throws** |
| --- | --- | --- |
| 是什么 | 一条语句，抛出一个异常对象 | 方法签名的一部分，声明可能抛出的异常类型 |
| 位置 | 方法体内 | 参数列表之后、方法体之前 |
| 后面跟 | 一个异常对象，如 `throw new XxxException(...)` | 一个或多个异常类名，用逗号分隔 |
| 作用 | 立即中断当前流程 | 告诉编译器和调用方“调用我要处理这些异常” |
| 与受检异常 | 抛出受检异常时，方法必须捕获或声明它 | 受检异常必须声明，非受检异常可声明可不声明 |

| **throw 之后的语句永远执行不到** | ，编译器会直接报错： |  |
| --- | --- | --- |
| `ch11/AfterThrow.java` |  | **Java** |
| `public` `class` `AfterThrow` { |  |  |
| `static` `void` `checkQuantity`(`int` | `  quantity) { ` |  |
| `if (quantity <= 0) {` |  |  |

 `throw` `new` `IllegalArgumentException`("购买数量必须大于`  0 `："`  + quantity); ` `             System.out.println( `"数量检查完毕"`);`

```
        }    }
}
```

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理 AfterThrow.java:5: 错误: 无法访问的语句

 System.out.println("数量检查完毕"); ^

1 个错误

throw 的对象一般在抛出的地方现场 new 出来，这样堆栈会准确地指向这一行（11.2.3 节）。JDK 也提供了 一些“检查并抛出”的工具方法，例如 Objects.requireNonNull(obj, "提示") 在参数为 null 时抛出带提示 的 NullPointerException， Objects.checkIndex(index, length) 在下标越界时抛出

IndexOutOfBoundsException。 **throws 声明的是契约。** 非受检异常不需要声明，但如果调用方应该知道它，可以写在 Javadoc 的 @throws 中：

**Java**

_/\*\*_  _\* 扣减库存。_

 _\*_  _\* @param quantity 扣减数量，必须大于 0_

 _\* @throws InsufficientStockException 库存不足时_  _\*/_

public void decreaseStock(int quantity)

第 8 章提到过一条重写规则：**子类重写方法时，不能抛出比父类方法更多或更宽泛的受检异常**（可以更少、 更具体，也可以抛非受检异常）。现在来看真实的编译错误：

**ch11/OverrideThrows.java** **Java** import java.io.IOException;

interface PaymentGateway { String pay(String orderNo);

} public class OverrideThrows implements PaymentGateway {

 @Override public String pay(String orderNo) throws IOException {

 throw new IOException("连接支付网关失败：" + orderNo); }

}

OverrideThrows.java:9: 错误: OverrideThrows中的pay(String)无法实现PaymentGateway中的pay(String) public String pay(String orderNo) throws IOException {

 ^ 被覆盖的方法未抛出IOException

1 个错误

原因在于多态：调用方写的是 PaymentGateway gateway = ...; gateway.pay(orderNo); ，它只按接口的声明 来处理异常。如果实现类能偷偷多抛一个受检异常，编译器的检查就被绕过了。这也是第 55 章里氏替换原则 的一个具体体现。正确的做法是在实现类内部把 IOException 转换成非受检异常（11.8 节）。

**通俗理解** **throw 是“扔出去”，throws 是“提前打招呼”** throw 像快递员把包裹扔过围墙，是一个动作，扔一次就是一个具体的包裹；throws 像小区门口贴的告 示“本楼可能有包裹从天而降”，它不扔任何东西，只是提醒路过的人注意。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### 回到准确的定义：throw 在运行时执行，产生真正的异常；throws 只在编译期起作用，是方法签名的一 部分，供编译器检查调用方是否处理了受检异常。

### 11.7 自定义异常：设计 MiniMall 的业务异常体系 MUST KNOW

## 11.7.1 为什么需要业务异常

### 第 7～9 章用 JDK 自带的异常表达业务失败：库存不足抛 IllegalStateException，商品不存在抛

### NoSuchElementException。放到一个真实的接口里，这种做法会遇到三个问题：

1. **无法区分**：同样是 IllegalStateException，可能是“库存不足”（应该返回 409，提示用户），也可能是 代码 bug（应该返回 500 并报警）。统一处理异常的代码拿到它，不知道该怎么办。
2. **缺少约定**：前端需要一个稳定的错误码（例如 INSUFFICIENT\_STOCK ）来决定显示什么，而不是去解析中 文消息。
3. **缺少结构化数据**：消息里的“剩余 3 件”只是文字，程序拿不到数字 3，就没法提示“最多可买 3 件”。

### 本书的方案是：一个携带错误码的业务异常基类 BusinessException ，加上少量需要额外数据的子类。从本节

### 开始，示例放进一个带包结构的小项目 ch11/minimall/ ：

ch11/minimall/src/com/example/minimall/ \|-- exception/ ErrorCode、BusinessException、ProductNotFoundException、

\| InsufficientStockException、OrderNotFoundException（练习 11-9）、 \| CliExceptionHandler（迷你项目）

\|-- entity/ Product \|-- repository/ ProductRepository、UserRepository、DataAccessException、DuplicateKeyException \|-- service/ ProductService、UserService、OrderService（迷你项目）

\|-- dto/ CreateOrderRequest、OrderItemRequest、OrderResponse（迷你项目） \|-- controller/ OrderCliController（迷你项目）

\|-- exercise/ 练习 11-9～11-11 的参考答案 \|-- ProductServiceDemo.java、RegisterDemo.java、OrderCliApp.java 等演示入口

### 在 src 的上一级目录编译并运行（与第 8 章相同，Git Bash 或 macOS/Linux 中把括号部分换成 $(find src -name "\*.java") ）：

**PowerShell**

javac -encoding UTF-8 -d out (Get-ChildItem -Path src -Recurse -Filter \*.java).FullName java -cp out com.example.minimall.ProductServiceDemo

## 11.7.2 错误码枚举 ErrorCode

**src/com/example/minimall/exception/ErrorCode.java** **Java**

package com.example.minimall.exception;

_/\*\* 错误码：枚举名就是对外的 code，同时约定 HTTP 状态码与默认提示（完整列表见第 35 章） \*/_ public enum ErrorCode {

 VALIDATION\_FAILED(400, "请求参数不合法"), PRODUCT\_NOT\_FOUND(404, "商品不存在"),

 ORDER\_NOT\_FOUND(404, "订单不存在"), USERNAME\_TAKEN(409, "用户名已被占用"),

 INSUFFICIENT\_STOCK(409, "库存不足"), ORDER\_CANNOT\_CANCEL(409, "订单当前状态不允许取消"),

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 INTERNAL\_ERROR(500, "服务器内部错误，请稍后重试"), SERVICE\_UNAVAILABLE(503, "服务暂时不可用，请稍后重试");

 private final int httpStatus; private final String defaultMessage;

 ErrorCode(int httpStatus, String defaultMessage) { this.httpStatus = httpStatus;

 this.defaultMessage = defaultMessage; }

 public int getHttpStatus() { return httpStatus;

 }

 public String getDefaultMessage() { return defaultMessage;

 } }

- **枚举名就是错误码**：返回给前端的 JSON 中写 "code": "PRODUCT\_NOT\_FOUND" 。命名遵循全书统一的约定

### “大写下划线、名词\_状态”，这里只列出本章用到的几个。

- **每个错误码固定对应一个 HTTP 状态码**：参数不合法 400、资源不存在 404、与资源当前状态冲突

### 409、服务器内部错误 500、依赖的服务不可用 503（第 26 章）。本章还没有引入 Spring，所以用 int 保存；第 35 章可以换成 Spring 的 HttpStatus 枚举。

- **默认提示**：抛出异常时可以用更具体的消息覆盖它。
- 用枚举而不是字符串常量或数字，是第 8 章的老规矩：类型安全、集中管理、可以携带属性，switch 还能 做穷举检查。

## 11.7.3 业务异常基类 BusinessException

**src/com/example/minimall/exception/BusinessException.java** **Java**

package com.example.minimall.exception;

import java.util.Objects;

_/\*\* 所有业务异常的基类：携带错误码，由统一的异常处理器转换成错误响应 \*/_

| public class BusinessException extends | RuntimeException { |
| --- | --- |
| private final ErrorCode errorCode; |  |
| public BusinessException | (ErrorCode errorCode) { |

 this(errorCode, errorCode.getDefaultMessage()); }

 public BusinessException(ErrorCode errorCode, String message) { super(message);

 this.errorCode = Objects.requireNonNull(errorCode, "errorCode"); }

 public BusinessException(ErrorCode errorCode, String message, Throwable cause) { super(message, cause);

 this.errorCode = Objects.requireNonNull(errorCode, "errorCode"); }

 public ErrorCode getErrorCode() { return errorCode;

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 } }

- **继承 RuntimeException**：理由见 11.3.4 节。这也是第 8 章说的“专门为继承而设计的父类”的标准用 法。
- **三个构造器**：只给错误码时使用默认提示；给错误码和具体消息；再加一个 cause，专门用于异常转换 （11.8 节）。消息和 cause 交给父类 RuntimeException 保存， getMessage() 、 getCause() 直接可 用。
- **errorCode 是 final 的，并在构造时检查非 null**：没有错误码的业务异常毫无意义，构造时就快速失败； 没有 setter，异常对象创建后不可修改。

## 11.7.4 携带数据的子类

**src/com/example/minimall/exception/ProductNotFoundException.java** **Java**

package com.example.minimall.exception;

public class ProductNotFoundException extends BusinessException { private final Long productId;

 public ProductNotFoundException(Long productId) { super(ErrorCode.PRODUCT\_NOT\_FOUND, "商品不存在：id=" + productId); this.productId = productId;

 }

 public Long getProductId() { return productId;

 } }

**src/com/example/minimall/exception/InsufficientStockException.java** **Java**

package com.example.minimall.exception;

public class InsufficientStockException extends BusinessException { private final Long productId;

 private final int available; private final int requested;

 public InsufficientStockException(Long productId, String productName, int available, int requested) { super(ErrorCode.INSUFFICIENT\_STOCK, "商品【" + productName + "】库存不足：剩余 " + available + " 件，需要 " + requested + " 件");

 this.productId = productId; this.available = available;

 this.requested = requested; }

 public Long getProductId() { return productId;

 }

 public int getAvailable() { return available;

 }

 public int getRequested() { return requested;

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 } }

### 子类在构造器里固定了错误码，调用方只需要传业务数据， throw new ProductNotFoundException(id) 读起 来就像一句话。消息中带上了定位信息（id、剩余数量、需要数量）；同时把 available、requested 保存为 字段，异常处理器或前端可以据此提示“最多可买 3 件”，不必解析文字。

## 11.7.5 放进 MiniMall

### 第 7 章的 Product.decreaseStock 在库存不足时抛出 IllegalStateException，现在换成

### InsufficientStockException：

**src/com/example/minimall/entity/Product.java** **Java**

package com.example.minimall.entity;

import com.example.minimall.exception.InsufficientStockException;

import java.math.BigDecimal;

public class Product { private final Long id;

 private final String name; private final BigDecimal price;

 private int stock;

| public Product(Long id, String name, BigDecimal price,  | int |  stock) { |  |
| --- | --- | --- | --- |
| if (price == null \|\| price.signum() \< 0) { |  |  |  |
| throw new IllegalArgumentException("价格不能为空或负数： |  | " |  + price); |

 } if (stock \< 0) {

 throw new IllegalArgumentException("库存不能为负数：" + stock); }

 this.id = id; this.name = name;

 this.price = price; this.stock = stock;

 }

| _/\*\*_  | _扣减库存：第 7 章抛的是 IllegalStateException_ | _，现在换成携带错误码的业务异常_ |  _\*/_ |
| --- | --- | --- | --- |
| public | void decreaseStock(int quantity) { |  |  |
| if |  (quantity \<= 0) { |  |  |
|  | throw new IllegalArgumentException("扣减数量必须大于 0 | ：" |  + quantity); |

 } if (quantity \> stock) {

 throw new InsufficientStockException(id, name, stock, quantity); }

 stock -= quantity; }

 public Long getId() { return id;

 }

 public String getName() { return name;

 }

 public BigDecimal getPrice() {

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 return price; }

 public int getStock() { return stock;

 } }

第 9 章的库存管理中，“查不到商品”用 getExisting 抛出 NoSuchElementException，当时说第 11 章会 把它改成自定义的业务异常。 ProductRepository 用一个 Map 模拟商品表， findById 查不到时返回 null， 与 MyBatis 中返回实体类型的查询方法一致（完整代码见迷你项目）；第 13 章学习 Optional 之后，本书 Repository 与 Mapper 的 findById 一律改为返回 Optional （第 33 章）。Service 负责把“查不到”变成 业务异常：

**src/com/example/minimall/service/ProductService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.entity.Product; import com.example.minimall.exception.ProductNotFoundException;

import com.example.minimall.repository.ProductRepository;

public class ProductService { private final ProductRepository productRepository;

 public ProductService(ProductRepository productRepository) { this.productRepository = productRepository;

 }

 _/\*\* 查询商品：查不到就抛出业务异常，调用方拿到的一定是非 null 的商品 \*/_ public Product getById(Long id) {

 Product product = productRepository.findById(id); if (product == null) {

 throw new ProductNotFoundException(id); }

 return product; }

}

**src/com/example/minimall/ProductServiceDemo.java** **Java**

package com.example.minimall;

import com.example.minimall.entity.Product; import com.example.minimall.exception.BusinessException;

import com.example.minimall.exception.ErrorCode; import com.example.minimall.exception.InsufficientStockException;

import com.example.minimall.repository.ProductRepository; import com.example.minimall.service.ProductService;

import java.math.BigDecimal;

public class ProductServiceDemo { public static void main(String\[\] args) {

 ProductRepository repository = new ProductRepository(); repository.save(new Product(1001L, "机械键盘 K87", new BigDecimal("299.00"), 3)); ProductService productService = new ProductService(repository);

 Product keyboard = productService.getById(1001L); System.out.println("查到商品：" + keyboard.getName() + "，库存 " + keyboard.getStock());

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

```
        try {
            productService.getById(42L);
```

 } ` catch (BusinessException e) {           `` //  `_用基类统一处理_ `             print(e); `

```
        }
        try {
```

`             keyboard.decreaseStock(5); ` } ` catch (InsufficientStockException e) {  `` //  `_需要额外数据时，捕获具体子类_

`             print(e); ` `             System.out.println( `" 最多还能买 "`  + e.getAvailable() +  `" 件"`);`

```
        }    }
    private static void print(BusinessException e) {        ErrorCode code = e.getErrorCode();
```

`         System.out.println(code.getHttpStatus() + " " + code +  `"："`  + e.getMessage()); ` }

```
}
```

运行结果：

查到商品：机械键盘`  K87 `，库存`  3 ` `404 PRODUCT_NOT_FOUND`：商品不存在：`id=42`

`409 INSUFFICIENT_STOCK`：商品【机械键盘`  K87 `】库存不足：剩余`  3  `件，需要`  5  `件 最多还能买`  3  `件

`getById` 的返回值一定不是 null，调用方不必再写 `if (product == null)` ，第 7 章那种“返回 null 导致远 处 NPE”的问题从根上消失了。 `print` 方法只认识 BusinessException 基类，却能处理所有业务异常，这正 是 11.11 节全局异常处理器的雏形。

### 11.7.6 异常类的设计原则

**最佳实践** **设计业务异常的七条原则**

1. **统一的基类，继承 RuntimeException**：所有业务异常都是 BusinessException，统一处理时只需 要认识它一个。
2. **用错误码区分错误种类**，而不是解析消息文本。错误码一旦对外发布就是 API 契约的一部分（第 27 章），不能随意改名。
3. **提供带 cause 的构造器**，转换异常时一定把原始异常传进去。
4. **名字描述“出了什么问题”**：ProductNotFoundException，而不是描述“在哪里出的问题”的 ProductServiceException；以 Exception 结尾。
5. **不可变**：字段 final、不提供 setter，需要的业务数据作为字段携带。用 `-Xlint:serial` 编译时， javac 会提示 可序列化类`BusinessException`没有`  serialVersionUID  `的定义 ，因为 Throwable 实现 了 Serializable；业务异常一般不做 Java 序列化，本书示例省略这个字段。
6. **消息给“看错误的人”看**：包含定位信息（id、数量），绝不包含密码、完整手机号、SQL 语句等敏 感内容，因为业务异常的消息会直接返回给前端。
7. **层次保持扁平**：一个基类加少量子类，不要为每个方法建一个异常类。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**开发者思维** **一个基类加错误码，还是每种错误一个子类？**

- **只用基类**： `throw new BusinessException(ErrorCode.ORDER_CANNOT_CANCEL, "`订单已发货，不能取 消`")` 。类很少，新增一种错误只要加一个枚举值；缺点是无法按类型单独捕获某一种错误，也无法 携带特有的字段。
- **每种错误一个子类**：类型清晰，可以携带数据；缺点是类的数量随错误种类一起膨胀。 本书采用组合方案：默认只用基类和错误码；当某种错误**需要携带额外数据**

（InsufficientStockException 的 available）、**需要被调用方单独捕获**（例如乐观锁冲突时自动重试， 第 23 章）、或者**在很多地方被抛出**（ProductNotFoundException 会出现在几十个地方）时，才为它 建子类。不要为了“看起来专业”而建一堆空壳子类。

### 11.8 异常链与异常转换 MUST KNOW

### 11.8.1 什么是异常链

**异常链（Exception Chaining）** 指创建新异常时，把原来的异常作为**原因**（cause）传进去：新异常包着旧 异常，旧异常可能又包着更早的异常，形成一条链。cause 可以通过构造器 `new XxxException(message,` `cause)` 传入，也可以调用 `initCause(cause)` 设置（只能设置一次），用 `getCause()` 取出。11.2.3 节的 ThrowableInfoDemo 已经用过它。

为什么要把一个异常换成另一个？因为**每一层都应该用自己这一层的语言报告错误**：Repository 说“数据访 问失败”，Service 说“用户名已被占用”，Controller 说“HTTP 409”。上层不应该知道下层用的是 JDBC 还是 Redis，否则底层一换实现，上层全要跟着改。但转换不能丢失信息，这就是 cause 的作用：**换一** **种说法，留下原始证据**。

### 11.8.2 在层边界转换异常：用户注册的例子

注册时用户名重复，是一个经过多层转换的典型场景：

BusinessException(USERNAME\_TAKEN) 变成 HTTP 409 和错误 **全局异常处理器**

JSON

捕获 DuplicateKeyException，抛出 **Service 层**

BusinessException(USERNAME\_TAKEN)

捕获 SQLException，抛出 DuplicateKeyException 或 **Repository 层**

DataAccessException

唯一键冲突：抛出 SQLIntegrityConstraintViolationException（受 **JDBC 驱动**

检）

**MySQL** 唯一索引 uk\_users\_username 拒绝重复的用户名，错误码 1062

先定义数据访问层的非受检异常。Spring 已经提供了同名而且完整得多的体系（ `org.springframework.dao` 包），第 33 章起直接使用；这里写一个极简版本，是为了看清它的原理：

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**src/com/example/minimall/repository/DataAccessException.java** **Java**

package com.example.minimall.repository;

_/\*\* 数据访问失败（非受检）：屏蔽 JDBC 的 SQLException，Spring 中有同名的现成类 \*/_ public class DataAccessException extends RuntimeException {

 public DataAccessException(String message, Throwable cause) { super(message, cause);

 } }

**src/com/example/minimall/repository/DuplicateKeyException.java** **Java**

package com.example.minimall.repository;

_/\*\* 违反唯一约束：例如用户名重复 \*/_ public class DuplicateKeyException extends DataAccessException { public DuplicateKeyException(String message, Throwable cause) { super(message, cause);

 } }

### Repository 模拟 JDBC 驱动的真实行为：MySQL 驱动在唯一键冲突时抛出 SQLIntegrityConstraintViolationException ，它是 SQLException 的子类，消息就是 MySQL 返回的原文。

**src/com/example/minimall/repository/UserRepository.java** **Java**

package com.example.minimall.repository;

import java.sql.SQLException; import java.sql.SQLIntegrityConstraintViolationException;

import java.util.HashSet; import java.util.Set;

_/\*\* 用户仓储：对上层隐藏 JDBC 细节（第 25 章换成真正的 JDBC，第 33 章换成 MyBatis） \*/_ public class UserRepository {

 private final Set\<String\> usernames = new HashSet\<\>();

 public void insert(String username, String email) { try {

 executeInsert(username, email); } catch (SQLIntegrityConstraintViolationException e) {

 throw new DuplicateKeyException("插入 users 失败：违反唯一约束", e); } catch (SQLException e) {

 throw new DataAccessException("插入 users 失败", e); }

 }

 _/\*\* 模拟 JDBC 驱动的行为：用户名重复时 MySQL 返回错误码 1062（SQLState 23000） \*/_ private void executeInsert(String username, String email) throws SQLException { if (!usernames.add(username)) {

 throw new SQLIntegrityConstraintViolationException("Duplicate entry '" + username + "' for key 'users.uk\_users\_username'", "23000", 1062); }

 } }

**src/com/example/minimall/service/UserService.java** **Java**

package com.example.minimall.service;

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

import com.example.minimall.exception.BusinessException; import com.example.minimall.exception.ErrorCode;

import com.example.minimall.repository.DuplicateKeyException; import com.example.minimall.repository.UserRepository;

public class UserService { private final UserRepository userRepository;

 public UserService(UserRepository userRepository) { this.userRepository = userRepository;

 }

 public void register(String username, String email) { try {

 userRepository.insert(username, email); } catch (DuplicateKeyException e) {

 throw new BusinessException(ErrorCode.USERNAME\_TAKEN, "用户名已被占用：" + username, e);

 } }

}

**src/com/example/minimall/RegisterDemo.java** **Java**

package com.example.minimall;

import com.example.minimall.repository.UserRepository; import com.example.minimall.service.UserService;

public class RegisterDemo { public static void main(String\[\] args) {

 UserService userService = new UserService(new UserRepository()); userService.register("tom", "tom@example.com");

 System.out.println("第一次注册 tom：成功"); userService.register("tom", "tom2@example.com");

 System.out.println("第二次注册 tom：成功"); }

}

### 运行结果：

第一次注册 tom：成功 Exception in thread "main" com.example.minimall.exception.BusinessException: 用户名已被占用：tom

at com.example.minimall.service.UserService.register(UserService.java:19) at com.example.minimall.RegisterDemo.main(RegisterDemo.java:11)

Caused by: com.example.minimall.repository.DuplicateKeyException: 插入 users 失败：违反唯一约束 at com.example.minimall.repository.UserRepository.insert(UserRepository.java:16) at com.example.minimall.service.UserService.register(UserService.java:17) ... 1 more

Caused by: java.sql.SQLIntegrityConstraintViolationException: Duplicate entry 'tom' for key 'users.uk\_users\_username'

at com.example.minimall.repository.UserRepository.executeInsert(UserRepository.java:25) at com.example.minimall.repository.UserRepository.insert(UserRepository.java:14) ... 2 more

### 每一层各司其职：

### Repository 先捕获更具体的 SQLIntegrityConstraintViolationException ，再用 SQLException 兜底，

### 把 JDBC 的受检异常转换成本层的非受检异常，并把原异常作为 cause 传入。上层从此不必 import

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### java.sql.\* 。

- **Service** 只捕获它**能赋予业务含义**的 DuplicateKeyException，把它变成“用户名已被占用”；其他 DataAccessException（例如数据库宕机）它处理不了，就不捕获，让它继续上传，最终变成 500。
- **最终的堆栈**：首行是给用户看的业务消息；两个 Caused by 原样保留了技术细节，连 MySQL 的原始报错 都在。下一节专门讲怎样读它。

### 开发者思维 为什么不先查用户名是否存在，再插入？

“先查后插”（Check-Then-Act）在并发下不可靠：两个请求同时查到“tom 不存在”，然后都去插 入（第 16、23 章）。可以先查，用来给出更友好的提示、减少一次注定失败的插入；但最终的正确性 必须由数据库的唯一索引保证，捕获唯一键冲突就是最后的兜底。这和第 6 章“订单号靠唯一索引兜 底”是同一个思路。

## 11.8.3 不要吞掉异常

### 吞掉异常（Swallowing Exceptions） 指异常被捕获后，既没有被妥善处理，也没有留下记录，更没有继续 抛出。常见的几种写法与它们丢失的信息：

| **写法** | **丢失了什么** |
| --- | --- |
| catch (Exception e) { } 空 catch | 全部：类型、消息、堆栈，连“出过错”这件事都没留下 |
| catch (...) { return null; } 或 return false; | 失败的原因；调用方还可能因为 null 引发新的 NPE |
| 只记录 e.getMessage() | 类型和堆栈；有些异常的消息甚至是 null（练习 11-14） |
| throw new XxxException(e.getMessage()) | 原始异常和它的整条堆栈 |

### 看看最后一种写法的效果：把 UserService 中的转换改成只拿走消息、不传 cause：

**src/com/example/minimall/LostCauseDemo.java** **Java**

package com.example.minimall;

import com.example.minimall.exception.BusinessException; import com.example.minimall.exception.ErrorCode;

import com.example.minimall.repository.DuplicateKeyException; import com.example.minimall.repository.UserRepository;

| public | class LostCauseDemo |  { |  |  |
| --- | --- | --- | --- | --- |
| public | static void | main(String\[\] args) { |  |  |
|  | UserRepository |  repository =  | new | UserRepository(); |

 registerBadly(repository, "tom"); registerBadly(repository, "tom");

 }

 _// 错误示范：转换异常时只拿走了 message，丢掉了 cause_ static void registerBadly(UserRepository repository, String username) {

 try { repository.insert(username, username + "@example.com");

 } catch (DuplicateKeyException e) { throw new BusinessException(ErrorCode.USERNAME\_TAKEN, e.getMessage());

 } }

}

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### 运行结果：

Exception in thread "main" com.example.minimall.exception.BusinessException: 插入 users 失败：违反唯一约束 at com.example.minimall.LostCauseDemo.registerBadly(LostCauseDemo.java:20)

at com.example.minimall.LostCauseDemo.main(LostCauseDemo.java:12)

### 三段的链条只剩一段。违反的是哪个约束、重复的是哪条数据，全都看不出来；更糟的是，用户看到的提示是

### 一句技术性的“插入 users 失败”。

### 调试训练 支付成功了，积分却没有到账

### 现象（Symptom）：MiniMall 规定每消费 1 元积 1 分。一位用户支付了 99.90 元，积分一分没涨； 另一位支付 100.00 元的用户积分正常。日志里搜不到任何 ERROR 或 WARN。

**ch11/PointsSilentBug.java** **Java**

| import |  java.math.BigDecimal; |
| --- | --- |
| import |  java.util.HashMap; |
| import |  java.util.Map; |
| public | class PointsSilentBug {private static final Map\<Long, Integer\> POINTS =  |
| public | static void main(String\[\] args) { onPaid(1L, new BigDecimal("100.00")); |
|  |  onPaid(2L, new BigDecimal("99.90")); |

new HashMap\<\>();

 System.out.println("用户积分：" + POINTS); }

 _/\*\* 支付成功后的后续处理：发货通知、发放积分……这里只保留积分 \*/_ static void onPaid(Long userId, BigDecimal amount) {

 System.out.println("订单已支付：userId=" + userId + "，金额 " + amount); try {

 addPoints(userId, amount); } catch (Exception e) {

 _// 积分不是核心流程，失败了也不能影响支付_ }

 }

 _/\*\* 每消费 1 元积 1 分 \*/_ static void addPoints(Long userId, BigDecimal amount) {

 int points = amount.intValueExact(); POINTS.put(userId, POINTS.getOrDefault(userId, 0) + points);

 } }

### 错误信息（Error Message）：没有任何错误，只有不对的结果：

订单已支付：userId=1，金额 100.00 订单已支付：userId=2，金额 99.90

用户积分：{1=100}

### 可能原因（Possible Causes）：1. 积分发放根本没有被调用；2. 积分计算有误；3. 发放失败了，但错 误被隐藏。

### 排查过程（Investigation）：1. 在 addPoints 入口加一行日志，确认两次支付都调用了它，排除原因

### 1。2. 注意到 onPaid 中的 catch 是空的，这是“错误被隐藏”的典型特征。3. 临时把 catch 中的注释 换成 e.printStackTrace(System.out); （行号不变），重新运行，第二次支付打印出：

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

java.lang.ArithmeticException: Rounding necessary at java.base/java.math.BigDecimal.commonNeedIncrement(BigDecimal.java:4997)

at java.base/java.math.BigDecimal.needIncrement(BigDecimal.java:5047) at java.base/java.math.BigDecimal.divideAndRound(BigDecimal.java:4961)

at java.base/java.math.BigDecimal.setScale(BigDecimal.java:2943) at java.base/java.math.BigDecimal.longValueExact(BigDecimal.java:3653)

at java.base/java.math.BigDecimal.intValueExact(BigDecimal.java:3712) at PointsSilentBug.addPoints(PointsSilentBug.java:26)

at PointsSilentBug.onPaid(PointsSilentBug.java:18) at PointsSilentBug.main(PointsSilentBug.java:10)

### 根本原因（Root Cause）： intValueExact() 要求数值没有非零的小数部分，否则抛出

### ArithmeticException: Rounding necessary 。100.00 的小数部分是 0，“碰巧”正常；99.90 就失败 了。空 catch 把异常吞掉，积分发放静默失败，没有留下一点痕迹。

### 修复（Fix）：两处都要改。一是修正计算，不足 1 元的部分不积分；二是绝不留空 catch，非核心流程

### 失败时也要完整记录，并登记补偿任务：

**Java**

static void onPaid(Long userId, BigDecimal amount) { System.out.println("订单已支付：userId=" + userId + "，金额 " + amount);

 try { addPoints(userId, amount);

 } catch (RuntimeException e) { _// 不影响支付，但必须留下完整记录（真实项目：log.warn(..., e) + 登记补偿任务）_ System.out.println("\[WARN\] 积分发放失败，userId=" + userId + "，amount=" + amount + "，原因：" + e);

 } }

| static | void addPoints(Long userId, BigDecimal amount) { |
| --- | --- |
| if |  (userId == null) { |
|  | throw new IllegalArgumentException("userId 不能为空"); |

 } int points = amount.setScale(0, RoundingMode.DOWN).intValueExact(); _// 不足 1 元不积分_ POINTS.put(userId, POINTS.getOrDefault(userId, 0) + points);

}

### 完整程序 ch11/PointsFixed.java 在 main 中多加了一次 onPaid(null, new BigDecimal("10.00")) ， 用来制造一次真正的失败，运行结果：

订单已支付：userId=1，金额 100.00 订单已支付：userId=2，金额 99.90

订单已支付：userId=null，金额 10.00 \[WARN\] 积分发放失败，userId=null，amount=10.00，原因：java.lang.IllegalArgumentException: userId 不能 为空

用户积分：{1=100, 2=99}

### 真实项目中写成 log.warn("积分发放失败，userId={}, amount={}", userId, amount, e); ，SLF4J 会把 最后一个异常参数的完整堆栈一起记录下来（第 36 章）；补偿任务可以写入数据库表，或者发送到消 息队列稍后重试（第 47 章）。

### 预防（Prevention）：团队规范禁止空 catch，IDEA 的 “Empty 'catch' block” 检查要打开；确实

### 要忽略某个异常时，写清楚理由并至少记录一条日志；“不影响主流程”的失败必须有补偿和监控告警 （第 54 章），否则它就会变成没人知道的数据错误。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### 11.9 读懂堆栈跟踪 MUST KNOW

### 第 3、5 章学会了读单层的堆栈。真实项目中的堆栈往往有好几段、上百行，本节以 11.8.2 节 RegisterDemo 的输出为例，把每个部分讲透。

### 11.9.1 堆栈的组成

| **部分** | **示例** | **含义** |
| --- | --- | --- |
| 首行 | ` Exception in thread "main" ...BusinessException:  `用户名已被占用：`tom` | 线程名、异常的完整类名和消息 |
| at 行 | `at ...UserService.register(UserService.java:19)` | 一个栈帧，格式为 包名.类名.方法名(文件名:行号) |
| Caused by | ` Caused by: ...DuplicateKeyException:  `插入`  users  `失败`...` | 原因异常，越往下越接近根源 |
| ... N more | `... 1 more` | 这一段剩下的 N 帧与外层那一段末尾的帧相同，省略不印 |
| Suppressed | `Suppressed: java.lang.IllegalStateException: ...` | 被抑制的异常（11.5.3 节），带缩进 |

### 栈帧中还会出现一些特殊的写法：

| **写法** | **含义** |
| --- | --- |
| `<init>` | 构造器 |
| `<clinit>` | 类的静态初始化：static 字段赋值与 static 代码块（练习 11-15） |
| `lambda$main$0` | main 方法中的第一个 Lambda（第 12 章） |
| `Outer$Inner` 、 `Outer$1` | 内部类、匿名内部类（第 8 章） |
| `(Native Method)` 、 `(UnknownSource)` | 本地方法；class 文件中没有源文件名等调试信息（例如用 `javac -g:none` 编译） |
| `java.base/` 前缀 | 该类来自 JDK 的 java.base 模块 |

### 11.9.2 `... N more` 是怎样算出来的

### 每一段 Caused by 本来都有自己完整的调用链，打印时 Java 会把它与外层那一段从最底下开始逐帧比较， 相同的帧不再重复打印，只写一个 `... N more` ：

- DuplicateKeyException 完整的调用链是 `insert(16)` → `register(17)` → `main(11)` 。最后一帧 `RegisterDemo.main(RegisterDemo.java:11)` 与外层 BusinessException 的最后一帧相同，所以只打印前 两帧，剩下 1 帧写成 `... 1 more` 。
- SQL 异常完整的调用链是 `executeInsert(25)` → `insert(14)` → `register(17)` → `main(11)` ，末尾两帧

### 与 DuplicateKeyException 相同，所以是 `... 2 more` 。

### 注意 `UserService.register` 在两段中各出现一次，行号却不同：第 17 行是调用 `insert` 的地方，

### DuplicateKeyException 从这里穿过；第 19 行是 catch 中 `new BusinessException(...)` 的地方。比较时连 行号也要一致，所以它们算两个不同的帧。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### 11.9.3 阅读策略

读首行：什么类型、什么消息

下面有 Caused by 吗？

有 没有

跳到最后一个 Caused by 就在首段中分析

那里通常是根本原因

在这一段中找第一行自己的代码 例如 com.example.minimall 

开头的帧

打开源码看那一行 结合消息中的数据推断原因

回到外层各段 看它被转换成了什么、影响了谁

Spring Boot 项目中，一段堆栈常常有五六十帧，其中属于你自己代码的只有寥寥几行（11.11.1 节有一个真

实的例子）。这时按包名搜索 `com.example.minimall` ，比从头逐行阅读快得多。在 IDEA 中，把日志里的堆 栈复制下来，通过菜单 Code → Analyze Stack Trace or Thread Dump 粘贴进去，每一帧都会变成可以点 击跳转的链接。

**调试训练** **从多层 Caused by 中找到真正的根因**

**现象（Symptom）**：运维修改配置后重启订单服务，服务启动失败。值班同学看到首行的“订单模块

启动失败”，第一反应是“数据库连不上了”，花了半小时排查数据库和网络，一切正常。

`ch11/ConfigLoadBug.java` **Java**

```
import java.util.Properties;
public class ConfigLoadBug {
    public static void main(String[] args) {
```

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 Properties config = new Properties(); config.setProperty("order.pay-timeout-minutes", "30m"); _// 运维改配置时多写了单位_ startOrderModule(config);

 System.out.println("订单模块启动成功"); }

 static void startOrderModule(Properties config) { try {

 int timeout = loadPayTimeout(config); System.out.println("支付超时时间：" + timeout + " 分钟"); } catch (RuntimeException e) {

 throw new IllegalStateException("订单模块启动失败", e); }

 }

 static int loadPayTimeout(Properties config) { try {

 return readPositiveInt(config, "order.pay-timeout-minutes"); } catch (RuntimeException e) {

 throw new IllegalArgumentException("加载订单配置失败", e); }

 }

 static int readPositiveInt(Properties config, String key) { String value = config.getProperty(key);

 try { return Integer.parseInt(value);

 } catch (NumberFormatException e) { throw new IllegalArgumentException("配置项 " + key + " 必须是整数，实际为 " + value, e); }

 } }

### 错误信息（Error Message）：

Exception in thread "main" java.lang.IllegalStateException: 订单模块启动失败 at ConfigLoadBug.startOrderModule(ConfigLoadBug.java:16)

at ConfigLoadBug.main(ConfigLoadBug.java:7) Caused by: java.lang.IllegalArgumentException: 加载订单配置失败

at ConfigLoadBug.loadPayTimeout(ConfigLoadBug.java:24) at ConfigLoadBug.startOrderModule(ConfigLoadBug.java:13)

... 1 more Caused by: java.lang.IllegalArgumentException: 配置项 order.pay-timeout-minutes 必须是整数，实际为 30m

at ConfigLoadBug.readPositiveInt(ConfigLoadBug.java:33) at ConfigLoadBug.loadPayTimeout(ConfigLoadBug.java:22)

... 2 more Caused by: java.lang.NumberFormatException: For input string: "30m"

at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67) at java.base/java.lang.Integer.parseInt(Integer.java:662)

at java.base/java.lang.Integer.parseInt(Integer.java:778) at ConfigLoadBug.readPositiveInt(ConfigLoadBug.java:31)

... 3 more

### 可能原因（Possible Causes）：1. 数据库或网络故障；2. 配置错误；3. 新版本代码有 bug。

### 排查过程（Investigation）：1. 首行只说“启动失败”，信息太笼统，不能据此下结论。2. 跳到最后 一个 Caused by： NumberFormatException: For input string: "30m" ，有一个字符串无法解析成整 数。3. 倒数第二段的消息说明了是哪个配置项： order.pay-timeout-minutes 。4. 在最后一段中找到第

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

一行自己的代码 `ConfigLoadBug.readPositiveInt(ConfigLoadBug.java:31)` ，正是 `parseInt` 那一行。 整个过程不到一分钟，与数据库毫无关系。

**根本原因（Root Cause）**：配置值 `30m` 多写了单位 m， `Integer.parseInt` 无法解析。 **修复（Fix）**：把配置改回 `30` 。更进一步，可以让配置的类型更明确：Spring Boot 能把 `30m` 这样的写 法直接绑定成 `Duration` （第 30 章），单位就不再是陷阱。代码中的第二层包装“加载订单配置失败” 没有提供任何新信息，可以删掉，让异常链更短。

**预防（Prevention）**：读堆栈先看最后一个 Caused by；配置在启动时集中校验，出错时给出包含配置 项名称和实际值的消息（这正是第三段做对了的地方）；每一层包装都应该增加新的信息，否则就不要 包装。

**深入原理** **日志里只有一行 NullPointerException，没有堆栈 ADVANCED** 线上日志有时会出现一行孤零零的 `java.lang.NullPointerException` ，没有消息，也没有任何 at 行。 这不是日志框架出了问题，而是 HotSpot JIT 编译器的一项优化：同一处代码反复抛出“隐式异常” （NullPointerException、ArithmeticException、ArrayIndexOutOfBoundsException、 ClassCastException、ArrayStoreException）时，JIT 会把它重新编译成直接抛出一个**预先分配好、没**

| **有堆栈的异常对象** |  | ，省掉每次填充堆栈的开销。用一个循环验证： |
| --- | --- | --- |
| `ch11/FastThrowDemo.java` |  | **Java** |
| `public` `class` `FastThrowDemo` |  { |  |
| `public` `static` `void` | `main` | `(String[] args) {` |

```
        for (int i = 1; i <= 100_000; i++) {            try {
                nameLength(null);
            } catch (NullPointerException e) {
                int depth = e.getStackTrace().length;                if (i == 1 || depth == 0) {
```

`                     System.out.println( `"第 "`  + i +  `" 次：`message=" + e.getMessage()` + "，栈帧数`=" + depth);`

```
                }
                if (depth == 0) {
                    return;                }
            }        }
```

`         System.out.println( `"没有出现无堆栈的异常"`);` }

```
    static int nameLength(String name) {        return name.length();
    }}
```

运行结果（具体是第几次取决于 JIT 何时完成编译，每次运行可能不同）：

第`  1  `次：`message=Cannot invoke "String.length()" because "<parameter1>" is null`，栈帧数`=2` 第`  6411  `次：`message=null`，栈帧数`=0`

第一次的消息来自“有帮助的 NPE 信息”（第 6 章）；因为编译时没有带 `-g` 参数，class 文件里没有 参数名，所以显示为 `<parameter1>` 。到了第 6411 次，异常变成了没有消息、没有堆栈的“空壳”。用

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### java -XX:-OmitStackTraceInFastThrow FastThrowDemo 关闭这项优化后再运行，就会打印“没有出现无 堆栈的异常”。

### 排查线上问题时有两个办法：在日志中往前翻，找到这个异常最早出现的时候，那时 JIT 还没有优化， 堆栈是完整的；或者在启动参数中加上 -XX:-OmitStackTraceInFastThrow ，用一点性能换取完整的诊断 信息。

### 11.10 异常处理的最佳实践 MUST KNOW

### 前面各节零散地提到了不少规则，这一节把它们整理成一套可以直接执行的实践。

## 11.10.1 捕获具体的异常

只捕获你**预期会发生、并且知道怎么处理**的异常类型。 catch (Exception e) 会把 NullPointerException、 ClassCastException 这类代码 bug 一起吞进去，让本该暴露的问题被当成普通失败处理。迷你项目的 OrderCliController.parseItem 只捕获 NumberFormatException，而不是它的父类 IllegalArgumentException，就是为了不把 OrderItemRequest 构造器抛出的、消息已经很清楚的异常再包 一层。

宽泛的捕获只在**边界**上合理：全局异常处理器、线程池任务的最外层、批量处理中“单条记录”的循环（这里 兜底到什么范围需要权衡，练习 11-11 的答案讨论了这一点）。它们的职责就是兜底，并且必须记录完整的 堆栈。另外，永远不要用 catch (NullPointerException e) 代替判空，那等于承认“我知道这里有 bug，但 我选择不修”。

## 11.10.2 不要用异常控制正常流程

### 异常表达的是“意外”。把它当作普通的分支语句来用，代价比你想象的大：

**ch11/ExceptionCostDemo.java** **Java**

public class ExceptionCostDemo { public static void main(String\[\] args) {

 String\[\] inputs = new String\[1\_000\_000\]; for (int i = 0; i \< inputs.length; i++) {

 inputs\[i\] = (i % 2 == 0) ? String.valueOf(i) : "x" + i; _// 一半合法、一半非法_ }

 for (int round = 1; round \<= 3; round++) { long t1 = System.nanoTime();

 int a = countByException(inputs); long t2 = System.nanoTime();

 int b = deep(60, inputs); _// 在 60 层调用深处做同样的事_ long t3 = System.nanoTime();

 int c = countByCheck(inputs); long t4 = System.nanoTime();

 System.out.printf("第 %d 轮：异常判断 %4d ms，深调用栈中 %4d ms，" + "先检查再解析 %3d ms（%d/%d/%d）%n", round, (t2 - t1) / 1\_000\_000, (t3 - t2) / 1\_000\_000, (t4 - t3) / 1\_000\_000, a, b, c);

 } }

 static int deep(int depth, String\[\] inputs) { return depth == 0 ? countByException(inputs) : deep(depth - 1, inputs);

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 }

 _// 用异常判断“是不是数字”_ static int countByException(String\[\] inputs) { int count = 0;

 for (String s : inputs) { try {

 Integer.parseInt(s); count++;

 } catch (NumberFormatException e) { _// 非法输入：忽略_ }

 } return count;

 }

 _// 先检查格式，只对合法输入调用 parseInt_ static int countByCheck(String\[\] inputs) { int count = 0;

 for (String s : inputs) { if (isDigits(s)) { Integer.parseInt(s); count++;

 } }

 return count; }

| static | boolean isDigits(String s) { |  |
| --- | --- | --- |
| if (s.isEmpty() \|\| s.length() \>  |  | 9) { |
|  | return false; |  |

 } for (int i = 0; i \< s.length(); i++) { if (s.charAt(i) \< '0' \|\| s.charAt(i) \> '9') { return false; }

 } return true;

 } }

### 运行结果（耗时与机器有关，你的数字会不同，但趋势一致）：

第 1 轮：异常判断 657 ms，深调用栈中 2708 ms，先检查再解析 53 ms（500000/500000/500000）

| 第 2 轮：异常判断 728 ms，深调用栈中 3049 ms | ，先检查再解析 40 ms（ | 500000/500000/500000 | ） |  |
| --- | --- | ---: | --- | --- |
| 第 3 轮：异常判断 529 ms，深调用栈中 3135 ms | ，先检查再解析 42 ms（ | 500000/500000/500000 | ） |  |
| 50 万次失败的解析，用异常判断比先检查再解析慢了十几倍；同样的代码放到 60 层调用的深处，又慢了四 |  |  |  |  |
| 到六倍。原因在 11.2.3 节：创建异常对象时， | fillInStackTrace() |  |  要遍历整个调用栈，栈越深越慢。Spring |  |
| 应用中一个请求的调用栈常常有上百帧（11.11.1 节的例子是 50 帧）。 |  |  |  |  |
| 但不要矫枉过正。**真正的意外偶尔发生一次，异常的成本完全可以忽略** |  | ；第 6 章的  | parseIntOrDefault |  用 |

### catch 返回默认值，每个请求只执行一两次，没有任何问题。需要警惕的是“预期经常失败”的热点路径，例 如批量校验百万行数据。更重要的理由其实是可读性：异常表达意外，用它表达正常分支，会让读代码的人误 解你的意图，调试时异常断点也会被频繁触发。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### 11.10.3 要么处理，要么抛出

**常见错误** **记录日志后再抛出（Log and Throw）** **错误写法**：每一层都“负责任”地记录一次：

**Java**

```
// Repository
} catch (SQLException e) {
```

`     log.error( `"查询商品失败"`, e);` `throw` `new` `DataAccessException`("查询商品失败"`, e);`

```
}
// Service
```

} `catch (DataAccessException e) {` `     log.error( `"下单失败"`, e);`

```
    throw e;}
```

` //  `_全局异常处理器中再记录一次_ `log.error(`"请求处理失败"`, e);`

**后果**：同一个错误在日志中出现三份完整堆栈，日志量成倍增加；监控告警被触发三次；排查的人分不 清这是三个错误还是一个。

**正确写法**：一个异常**只记录一次**，在最终处理它的地方记录，通常就是全局异常处理器。中间层要么把 它处理掉（处理时记录），要么转换后抛出（不记录，但一定传 cause）。11.4.4 节修复优惠券问题时 去掉 `[WARN]` 那一行，就是这个原因。

### 11.10.4 在层边界转换异常

把 11.8 节的做法推广到整个后端：

| **层** | **捕获什么** | **抛出什么** |
| --- | --- | --- |
| Repository /Mapper | SQLException 等技术异常 | DataAccessException（使用 Spring 后自动完成） |
| 调用外部 API 的客户端 | IOException、超时 | 本系统的非受检异常，如`BusinessException(SERVICE_UNAVAILABLE)` |
| Service | 少数能赋予业务含义的下层异常，如唯一键冲突 | BusinessException 及其子类 |
| Controller | 通常什么都不捕获 | 无 |
| 全局异常处理器 | 所有异常 | HTTP 状态码 + 统一错误 JSON，并记录日志 |

规则只有一条：**异常每穿过一层边界，就换成上层能理解的语言，同时保留 cause**。

### 11.10.5 快速失败（Fail Fast）

**快速失败（Fail Fast）** 指一旦发现问题就立即报错，而不是带着错误的数据继续往下走。具体做法：在方法 入口用卫语句检查参数（第 5 章）；在构造器中维护不变式（第 7 章）；用 `Objects.requireNonNull(obj,` "提示`")` 拒绝 null（第 6 章）；在启动时校验配置（11.9 节的调试训练）。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

与之相反的做法是“悄悄修正”：购买数量是负数就当成 1，userId 为 null 就当成 0。程序看起来更“健 壮”了，实际上是把 bug 藏了起来，等它在数据里爆发时，已经离源头很远，查都查不到。

**通俗理解** **快速失败就像家里的保险丝** 电路一旦短路，保险丝立刻熔断，整个房间断电。这看起来很“脆弱”，却避免了电线持续发热最后引 起火灾。

回到软件：快速失败让错误在**离源头最近的地方**、以**最清楚的方式**暴露出来，代价是这一次操作失败； 不快速失败，代价是错误数据被写进数据库、扩散到下游系统。需要注意的是，“快速失败”针对的是 错误的数据和状态；像积分这类非核心流程的失败，则应当被隔离并补偿（11.8.3 节），不能让它拖垮 整笔支付。

### 11.10.6 反模式速查表

| **反模式** | **后果** | **正确做法** |
| --- | --- | --- |
| 空 catch | 静默失败，无从排查 | 处理、记录或抛出，三选一 |
| 到处 `catch (Exception)` / `catch(Throwable)` | 代码 bug 被当成普通失败 | 捕获具体异常，兜底只在边界 |
| finally 中 return 或 throw | 吞掉异常、覆盖返回值 | finally 只做清理 |
| 转换异常时不传 cause | 根本原因丢失 | `new XxxException(message, e)` |
| 只记录 `e.getMessage()` | 丢失类型和堆栈 | `log.error("...", e)` |
| 记录后再抛出 | 重复日志、重复告警 | 只在最终处理处记录一次 |
| 用异常控制正常流程 | 慢，而且难读 | 先检查，再执行 |
| 返回 null 表示失败 | 在远处引发 NPE | 抛出异常，或返回 Optional（第 13章） |
| 业务异常继承 Exception | throws 传染、事务默认不回滚 | 继承 RuntimeException |
| 把内部异常信息返回给用户 | 信息泄露 | 500 只返回通用提示 |

**警告** **不要把内部异常信息返回给客户端** 堆栈、SQL 语句、表名、服务器文件路径、框架版本号，都会帮助攻击者摸清你的系统，这叫**信息泄露** **（Information Disclosure）**（第 43 章）。规则是：业务异常的消息是专门写给用户看的，可以返 回；其他所有异常一律只返回 `INTERNAL_ERROR` 的通用提示，细节只写进日志，再通过请求的追踪 ID 把 用户看到的错误和日志关联起来（第 36、54 章）。Spring Boot 默认也是这样做的： `server.error.include-message` 和 `server.error.include-stacktrace` 的默认值都是 never，下一节的 真实输出可以看到这一点。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### 11.11 与 Spring Boot 的连接：从异常到 HTTP 响应 MUST KNOW

### 本章的异常体系，最终要服务于 Web 接口。这一节用一个最小的 Spring Boot 3.5 程序预览整条链路：注解 的含义在第 30、31 章正式学习，第 35 章会完整实现全局异常处理，这里先建立整体印象。

GlobalException 客户端 DispatcherServlet ProductController ProductService Handler

GET /api/products/42

|  | 调用 getById(42) | getById(42) |  |
| --- | --- | --- | --- |
|  | 不捕获，异常继续向上传播 | getById(42) |  |
|  | 不捕获，异常继续向上传播 | 抛出ProductNotFoundException按异常类型找到处理方法 |  |

ErrorResponse 与状态码 404

HTTP 404 + 错误 JSON

### DispatcherServlet 是 Spring MVC 的“总调度”，所有请求都经过它（第 31 章）。异常从 Service 抛出， 穿过 Controller，回到 DispatcherServlet，由它交给全局异常处理器，变成 HTTP 响应。

## 11.11.1 没有全局异常处理器时

### 示例工程基于 Spring Boot 3.5.16，只引入了 spring-boot-starter-web 一个依赖，启动类 MiniMallApplication 是标准写法（第 30 章）。Service 和 Controller 直接复用本章的异常类， ErrorCode 、 BusinessException 、 ProductNotFoundException 与 11.7 节完全相同：

**src/main/java/com/example/minimall/service/ProductService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.dto.ProductResponse; import com.example.minimall.exception.ProductNotFoundException;

import org.springframework.stereotype.Service;

import java.math.BigDecimal; import java.util.Map;

@Service public class ProductService {

 _// 暂时用 Map 代替数据库（第 33 章换成 MyBatis）_ private final Map\<Long, ProductResponse\> products = Map.of(

 1001L, new ProductResponse(1001L, "机械键盘 K87", new BigDecimal("299.00"), 10));

 public ProductResponse getById(Long id) { ProductResponse product = products.get(id);

 if (product == null) { throw new ProductNotFoundException(id);

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 } return product;

 } }

**src/main/java/com/example/minimall/controller/ProductController.java** **Java**

package com.example.minimall.controller;

import com.example.minimall.dto.ProductResponse; import com.example.minimall.service.ProductService;

import org.springframework.web.bind.annotation.GetMapping; import org.springframework.web.bind.annotation.PathVariable;

import org.springframework.web.bind.annotation.RequestMapping; import org.springframework.web.bind.annotation.RestController;

@RestController @RequestMapping("/api/products")

public class ProductController { private final ProductService productService;

 public ProductController(ProductService productService) { this.productService = productService;

 }

 @GetMapping("/{id}") public ProductResponse getById(@PathVariable Long id) {

 return productService.getById(id); _// 没有 try-catch：异常交给全局处理器_ }

}

### ProductResponse 是一个 record： record ProductResponse(Long id, String name, BigDecimal price, Integer stock) 。启动程序后（端口改成了 18111），分别请求一个存在和一个不存在的商品：

**Shell**

curl -i http://localhost:18111/api/products/1001 curl -i http://localhost:18111/api/products/42

### 运行结果：

HTTP/1.1 200 Content-Type: application/json

Transfer-Encoding: chunked Date: Sun, 01 Nov 2026 12:06:14 GMT

{"id":1001,"name":"机械键盘 K87","price":299.00,"stock":10}

HTTP/1.1 500 Content-Type: application/json

Transfer-Encoding: chunked Date: Sun, 01 Nov 2026 12:06:14 GMT

Connection: close

{"timestamp":"2026-11-01T12:06:14.662+00:00","status":500,"error":"Internal Server Error","path":"/api/products/42"}

### 应用日志中出现了一条 ERROR（节选：省略了时间戳和进程号之外的部分前缀，长行已折行，中间的帧也做

### 了删减）：

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

ERROR 251372 --- \[minimall\] \[io-18111-exec-2\] o.a.c.c.C.\[.\[.\[/\].\[dispatcherServlet\] : Servlet.service() for servlet \[dispatcherServlet\] in context with path \[\] threw exception \[Request processing failed: com.example.minimall.exception.ProductNotFoundException: 商品不存在：id=42\] with root cause

com.example.minimall.exception.ProductNotFoundException: 商品不存在：id=42 at com.example.minimall.service.ProductService.getById(ProductService.java:19) ~\[!/:0.0.1-SNAPSHOT\] at com.example.minimall.controller.ProductController.getById(ProductController.java:21) ~\[!/:0.0.1-

SNAPSHOT\] at 

java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:103) ~ \[na:na\]

……（中间省略 46 帧 Spring MVC 与 Tomcat 内部的调用） at java.base/java.lang.Thread.run(Thread.java:1583) ~\[na:na\]

### 这次运行暴露了三个问题，也印证了前面几节的结论：

- **状态码错了**：“商品不存在”本应是 404，客户端却收到 500，而且 JSON 中没有任何错误码，前端无法

### 区分“商品不存在”和“服务器出 bug”，这正是 11.7.1 节说的问题。消息“商品不存在”也没有返 回，因为 Spring Boot 默认不把异常消息交给客户端（上一节的警告）。

- **日志级别错了**：一个普通的业务情况，被当作服务器故障记录成带完整堆栈的 ERROR，监控系统会为此 报警。
- **堆栈有 50 帧，属于我们自己的只有前两帧**：这就是 11.9.3 节建议“按包名找自己的代码”的原因。行尾 的 ~\[spring-web-6.2.19.jar!/:6.2.19\] 这类标记，是日志框架附加的“该类来自哪个 jar、什么版 本”，排查依赖冲突时很有用（第 18 章）。

## 11.11.2 一个简化版的全局异常处理器

### 先按全书约定定义错误响应体（第 35 章会完整使用 errors 字段）：

**src/main/java/com/example/minimall/dto/ErrorResponse.java** **Java**

package com.example.minimall.dto;

import java.time.Instant; import java.util.List;

_/\*\* 统一错误响应体（第 35 章完整实现） \*/_ public record ErrorResponse(int status, String code, String message, String path, Instant timestamp, List\<FieldErrorItem\> errors) {

 public record FieldErrorItem(String field, String message) { } }

**src/main/java/com/example/minimall/exception/GlobalExceptionHandler.java** **Java**

package com.example.minimall.exception;

import com.example.minimall.dto.ErrorResponse; import jakarta.servlet.http.HttpServletRequest;

import org.slf4j.Logger; import org.slf4j.LoggerFactory;

import org.springframework.http.ResponseEntity; import org.springframework.web.bind.annotation.ExceptionHandler;

import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.time.Instant; import java.util.List;

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

_/\*\* 全局异常处理器（简化版，只处理业务异常；第 35 章补全其余情况） \*/_ @RestControllerAdvice

public class GlobalExceptionHandler { private static final Logger log =

 LoggerFactory.getLogger(GlobalExceptionHandler.class);

 @ExceptionHandler(BusinessException.class) public ResponseEntity\<ErrorResponse\> handleBusiness(BusinessException e,

 HttpServletRequest request) { ErrorCode code = e.getErrorCode();

 log.warn("business error, code={}, message={}", code, e.getMessage()); ErrorResponse body = new ErrorResponse(code.getHttpStatus(), code.name(),

 e.getMessage(), request.getRequestURI(), Instant.now(), List.of()); return ResponseEntity.status(code.getHttpStatus()).body(body);

 } }

- @RestControllerAdvice ：声明一个对所有 Controller 生效的“增强”类，方法的返回值直接写成

### JSON。

- @ExceptionHandler(BusinessException.class) ：任何 Controller 中抛出的 BusinessException，包括它

### 的所有子类，都交给这个方法处理。这正是业务异常要有共同基类的原因。

- ResponseEntity.status(...).body(...) ：用错误码对应的状态码和统一的 ErrorResponse 构造响应。
- 日志用 WARN 且不带堆栈：业务异常是预期之内的情况，不是故障。

### 重新启动后再请求一次，并顺便请求一个格式错误的 id：

HTTP/1.1 404 Content-Type: application/json

Transfer-Encoding: chunked Date: Sun, 01 Nov 2026 12:06:53 GMT

{"status":404,"code":"PRODUCT\_NOT\_FOUND","message":"商品不存在： id=42","path":"/api/products/42","timestamp":"2026-11-01T12:06:53.146705800Z","errors":\[\]}

HTTP/1.1 400 Content-Type: application/json

Transfer-Encoding: chunked Date: Sun, 01 Nov 2026 12:06:53 GMT

Connection: close

{"timestamp":"2026-11-01T12:06:53.343+00:00","status":400,"error":"Bad Request","path":"/api/products/abc"}

### 状态码变成了 404，响应体就是全书约定的错误格式；日志中只有一行 business error,

code=PRODUCT\_NOT\_FOUND, message=商品不存在：id=42 。第二个请求中， abc 无法转换成 Long，Spring MVC 抛出了自己的 MethodArgumentTypeMismatchException ，我们的处理器只管业务异常，于是它仍按 Spring Boot 的默认格式返回 400。第 35 章会把这类框架异常统一成 MALFORMED\_REQUEST ，并增加一个兜底 的处理方法，把所有未预料的异常转换成 INTERNAL\_ERROR ，同时记录完整堆栈。

### 开发者思维 为什么 Controller 里不写 try-catch？

### 设想每个 Controller 方法都自己捕获业务异常、拼装错误 JSON：几十个接口就有几十份重复代码，错

### 误格式迟早不一致，新加的接口还可能忘了处理。全局异常处理器把“异常变成响应”这件事集中到一

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

处：Controller 只负责 HTTP 与业务方法之间的映射，Service 只负责在规则被违反时抛出异常，各自 职责单一。

这种把“横切关注点”集中处理的思想，在第 29 章的 AOP 中还会再次出现。本章迷你项目中的 `CliExceptionHandler` ，就是它的命令行版本。

后续章节会在这条链路上继续添砖加瓦：第 34 章的参数校验失败会抛出 `MethodArgumentNotValidException` ，由全局处理器转换成 `VALIDATION_FAILED` 并填充 errors 字段；第 27 章

27.8.4 节介绍 RFC 9457 Problem Details 标准，第 35 章再用 Spring 的 `ProblemDetail` 落地；第 36 章规 范异常日志；第 39 章的 `@Transactional` 遇到 RuntimeException 时回滚事务，这是业务异常设计成非受检 异常的又一个理由；第 48、49 章用 `assertThrows` 测试异常。

### 11.12 本章练习

### 一、概念题

**练习 11-1**　Error 和 Exception 有什么区别？为什么业务代码一般不捕获 Error？举出两种 Error，说明它 们分别在什么情况下出现。

**练习 11-2**　受检异常和非受检异常的区别是什么？“编译器检查”到底检查了什么？为什么说受检异常只 是一个编译期的概念？

**练习 11-3**　下面五种情况，哪些适合抛出异常，哪些适合用返回值表达？说明理由。（1）Service 层的 `getById` 查询商品，商品不存在；（2）注册页面实时检查“用户名是否可用”；（3）下单时库存不足； （4）启动时读取配置，端口号不是数字；（5）调用支付渠道扣款，渠道返回“余额不足”。 **练习 11-4**　为什么在 Spring 项目中，业务异常通常继承 RuntimeException 而不是 Exception？如果把 `InsufficientStockException` 设计成受检异常，在使用 `@Transactional` 的下单方法中会发生什么？

### 二、代码阅读题

**练习 11-5**　写出下面程序的输出，并解释原因。

`ch11/Ex1105.java` **Java** `public` `class` `Ex1105` {

```
    public static void main(String[] args) {        System.out.println(test("10"));
        System.out.println(test("x"));    }
    static int test(String s) {        int result = 0;
        try {
            result = Integer.parseInt(s);
            System.out.println("A");            return result;
        } catch (NumberFormatException e) {            System.out.println("B");
            result = -1;
            return result;
        } finally {
```

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 System.out.println("C"); result = 100;

 } }

}

### 练习 11-6　写出下面程序的输出，并说明每个 catch 为什么会或不会执行。

| **ch11/Ex1106.java** |  | **Java** |
| --- | --- | --- |
| public class Ex1106 { |  |  |
| public static void | main(String\[\] args) { |  |

 try { step();

 } catch (IllegalStateException e) { System.out.println("main 捕获：" + e.getMessage() + "，cause=" + e.getCause().getClass().getSimpleName()); }

 }

 static void step() { try {

 System.out.println("1"); Object value = "MiniMall"; Integer count = (Integer) value; System.out.println("2：" + count); } catch (IllegalArgumentException e) { System.out.println("3");

 } catch (RuntimeException e) { System.out.println("4");

 throw new IllegalStateException("步骤失败", e); } finally {

 System.out.println("5"); }

 System.out.println("6"); }

}

### 练习 11-7　写出下面程序的输出，并解释资源的关闭顺序和 suppressed 的个数。

**ch11/Ex1107.java** **Java**

public class Ex1107 { public static void main(String\[\] args) { try (Res a = new Res("A");

 Res b = new Res("B")) { System.out.println("body"); throw new IllegalStateException("body 失败"); } catch (IllegalStateException e) { System.out.println("catch：" + e.getMessage() + "，suppressed 个数=" + e.getSuppressed().length); } finally {

 System.out.println("finally"); }

 } }

class Res implements AutoCloseable { private final String name;

 Res(String name) {

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 this.name = name; System.out.println("open " + name);

 }

 @Override public void close() {

 System.out.println("close " + name); if (name.equals("A")) {

 throw new IllegalStateException("close A 失败"); }

 } }

### 练习 11-8　写出下面程序的输出。main 中的 finally 会执行吗？ first() 返回的是 PAID 还是 CANCELLED？

| **ch11/Ex1108.java** |  | **Java** |
| --- | --- | --- |
| public class Ex1108 { |  |  |
| public static void | main(String\[\] args) { |  |

 System.out.println(first()); try {

 System.out.println("退出前"); System.exit(0);

 } finally { System.out.println("main 的 finally");

 } }

 static String first() { String status = "PENDING\_PAYMENT";

 try { status = "PAID";

 return status; } finally {

 status = "CANCELLED"; System.out.println("first 的 finally：status=" + status);

 } }

}

## 三、编程练习

**练习 11-9**　为 MiniMall 编写 OrderNotFoundException （继承 BusinessException，携带 orderId），并 实现 cancelOrder(Long orderId) ：用 Map\<Long, OrderStatus\> 模拟订单表；订单不存在时抛出 OrderNotFoundException；状态不是 PENDING\_PAYMENT 时抛出错误码为 ORDER\_CANNOT\_CANCEL 的 BusinessException。用迷你项目的 CliExceptionHandler 输出结果，测试“正常取消、已发货、不存在、重 复取消”四种情况。

**练习 11-10**　查询支付状态的接口 String queryStatus(String orderNo) throws TimeoutException 偶尔超 时。编写 queryWithRetry(gateway, orderNo, maxAttempts) ：最多尝试 maxAttempts 次，成功就返回；全 部失败后抛出错误码为 SERVICE\_UNAVAILABLE 的 BusinessException，并且**每一次**失败的信息都不能丢失。 提示：异常链和 addSuppressed 可以同时使用。

### 练习 11-11　运营人员通过上传 CSV 批量导入商品，每行格式为 id,name,price,stock 。编写

### parseLine(int lineNo, String line) ：任何格式问题都抛出错误码为 VALIDATION\_FAILED 的

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### BusinessException，消息以“第 N 行：”开头，并保留原始异常；再编写导入循环：某一行失败不影响其 他行，最后汇总“成功几行、失败几行”以及每一行的失败原因。

## 四、调试练习

### 练习 11-12　下面的分页参数解析方法编译失败。修复第一个错误后，又出现了第二个错误。请解释两个错

### 误的原因，并给出正确的写法。

**ch11/Ex1112.java** **Java**

import java.io.IOException;

public class Ex1112 { public static void main(String\[\] args) {

 System.out.println(parsePage(args.length \> 0 ? args\[0\] : "2")); }

 _// 解析分页参数 page，非法时退回第 1 页_ static int parsePage(String text) {

 try { return Integer.parseInt(text);

 } catch (NumberFormatException \| IllegalArgumentException e) {

| return | 1; |
| --- | --- |
|  } catch (IOException e) { |  |
| return | 1; |

 } }

}

Ex1112.java:12: 错误: multi-catch 语句中的替代无法通过子类化关联 } catch (NumberFormatException \| IllegalArgumentException e) { ^

 替代NumberFormatException是替代IllegalArgumentException的子类 1 个错误

| **练习 11-13** | 　商品详情接口上线后，前几个请求正常，之后所有请求都失败，重启服务后又恢复，过一阵子 |  |
| ---: | --- | --- |
| 再次失败。下面的程序模拟了这个过程（连接池中只有 2 个连接），请找出原因并修复。 |  |  |
|  | **ch11/ConnectionLeakBug.java** | **Java** |

import java.util.ArrayDeque; import java.util.Deque;

public class ConnectionLeakBug { private static final SimplePool POOL = new SimplePool(2); _// 连接池里只有 2 个连接_

 public static void main(String\[\] args) { long\[\] ids = {1001, -1, -2, 1002};

 for (long id : ids) { try {

 System.out.println("查询商品 " + id + "：" + findProductName(id)); } catch (RuntimeException e) {

 System.out.println("查询商品 " + id + " 失败：" + e.getMessage()); }

 } }

 static String findProductName(long id) { PooledConnection conn = POOL.borrow();

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 String name = conn.query(id); POOL.giveBack(conn);

 return name; }

}

class SimplePool { private final Deque\<PooledConnection\> idle = new ArrayDeque\<\>();

 SimplePool(int size) { for (int i = 1; i \<= size; i++) {

 idle.push(new PooledConnection("conn-" + i)); }

 }

 PooledConnection borrow() { if (idle.isEmpty()) {

 throw new IllegalStateException("连接池已耗尽，没有可用连接"); }

 return idle.pop(); }

 void giveBack(PooledConnection conn) { idle.push(conn);

 } }

class PooledConnection { private final String name;

 PooledConnection(String name) { this.name = name;

 }

| String | query(long id) { |
| --- | --- |
| if |  (id \<= 0) { |
|  } |  |

IllegalArgumentException("商品 id 必须为正数：" + id);

 return "商品#" + id + "（使用 " + name + "）"; }

}

查询商品 1001：商品#1001（使用 conn-2） 查询商品 -1 失败：商品 id 必须为正数：-1

查询商品 -2 失败：商品 id 必须为正数：-2 查询商品 1002 失败：连接池已耗尽，没有可用连接

### 练习 11-14　前端漏传了收货地址，接口返回 500。值班同学查日志，只找到两行，完全看不出原因。请指 出这段代码在异常处理上的所有问题，并修复。

**ch11/LostInfoBug.java** **Java**

import java.util.Objects;

public class LostInfoBug { public static void main(String\[\] args) {

 try { submitOrder(7L, null); _// 模拟前端漏传了收货地址_ } catch (RuntimeException e) {

 System.out.println("\[ERROR\] 接口返回 500：" + e.getMessage());

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 } }

 static void submitOrder(Long userId, Long addressId) { try {

 createOrder(userId, addressId); } catch (Exception e) {

 System.out.println("\[ERROR\] 下单失败：" + e.getMessage()); throw new RuntimeException("下单失败");

 } }

 static void createOrder(Long userId, Long addressId) { Objects.requireNonNull(userId);

 Objects.requireNonNull(addressId); System.out.println("订单创建成功");

 } }

\[ERROR\] 下单失败：null \[ERROR\] 接口返回 500：下单失败

### 练习 11-15　运费计算第一次调用就失败了，之后每次调用都报 NoClassDefFoundError 。同事看到这个错 误，坚持说“打包时漏了 ShippingFee 这个类”。请根据输出判断他说得对不对，找到真正的原因并修复。

**ch11/StaticInitBug.java** **Java**

public class StaticInitBug { public static void main(String\[\] args) {

 for (int i = 1; i \<= 2; i++) { try {

 System.out.println("第 " + i + " 次计算运费：" + ShippingFee.of(3)); } catch (Throwable t) { _// 仅为演示，业务代码不要捕获 Throwable_ System.out.println("第 " + i + " 次失败：" + t); }

 } System.out.println("---- 第 2 次失败的完整堆栈 ----"); ShippingFee.of(1);

 } }

class ShippingFee { _// 每件商品的运费，可以用 -Dfee.perItem=10 覆盖；默认值被误写成了 "8元"_ private static final int PER\_ITEM =

 Integer.parseInt(System.getProperty("fee.perItem", "8元"));

 static int of(int quantity) { return PER\_ITEM \* quantity;

 } }

第 1 次失败：java.lang.ExceptionInInitializerError 第 2 次失败：java.lang.NoClassDefFoundError: Could not initialize class ShippingFee ---- 第 2 次失败的完整堆栈 ---- Exception in thread "main" java.lang.NoClassDefFoundError: Could not initialize class ShippingFee

at StaticInitBug.main(StaticInitBug.java:11) Caused by: java.lang.ExceptionInInitializerError: Exception java.lang.NumberFormatException: For input string: "8元" \[in thread "main"\]

at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67) at java.base/java.lang.Integer.parseInt(Integer.java:662)

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

```
at java.base/java.lang.Integer.parseInt(Integer.java:778)at ShippingFee.<clinit>(StaticInitBug.java:18)
at StaticInitBug.main(StaticInitBug.java:5)
```

### 五、实践任务

**练习 11-16**　用工具亲自验证本章的三个底层结论，并写一份观察记录：（1）对 FinallyReturnDemo 执行 `javap -c -p` ，数一数 `returnObject` 方法中 finally 的代码被复制了几份，找出异常表中类型为 `any` 的条 目；（2）对 SuppressedDemo 执行 `javap -c -p` ，找到 `addSuppressed` 调用，说明它在哪条执行路径 上；（3）分别用默认参数和 `-XX:-OmitStackTraceInFastThrow` 运行 FastThrowDemo 各三次，记录“无堆 栈异常”出现在第几次。

**练习 11-17**　为 MiniMall 设计一张完整的错误码表：列出用户（注册、登录）、商品、订单（下单、支 付、取消）三个模块中你能想到的所有错误场景，每一项给出错误码名称、HTTP 状态码、默认提示、使用哪 个异常类（基类还是专门的子类）及理由。命名必须遵循“大写下划线、名词\_状态”的约定，并尽量复用本 书已有的错误码。

### 11.13 迷你项目：下单流程异常体系设计

**需求**：为 MiniMall 的“提交订单”设计一套完整的异常体系，并用命令行模拟下单。用户输入形如 商品`id*`

数量 的列表，程序校验后下单；遇到商品不存在、库存不足、参数非法等情况，输出带状态码和错误码的友 好错误信息；遇到预料之外的系统故障，用户只看到通用提示，完整的异常链写进“日志”。 **功能清单**：

1. 解析输入，例如 `1001*2,1002*3` ；格式不对或不是整数时，视为参数非法。
2. 校验请求：商品 id 为正整数、数量在 1～99 之间、至少一件商品、同一商品不能出现两次。不满足时返 回 400 `VALIDATION_FAILED` 。
3. 商品不存在时返回 404 `PRODUCT_NOT_FOUND` 。
4. 库存不足时返回 409 `INSUFFICIENT_STOCK` ，并且**不扣减任何商品的库存**。
5. 下单成功时生成 23 位订单号（UTC 毫秒时间 + 6 位随机数），用 BigDecimal 计算应付金额。
6. 数据库故障（模拟）时返回 500 `INTERNAL_ERROR` ，用户只看到通用提示，异常链只记录一次。

**技术要求**：

- 复用 11.7、11.8 节的 `ErrorCode` 、 `BusinessException` 、 `ProductNotFoundException` 、

`InsufficientStockException` 、 `DataAccessException` 、 `Product` 、 `ProductService` 。

- 分层：controller（解析输入）→ service（业务规则）→ repository（数据访问）；请求对象用 record，在紧凑构造器中校验（第 8 章）。
- Controller 和 Service 中不出现 `catch (Exception e)` ；“把异常变成错误信息”只在 `CliExceptionHandler` 一处完成。
- 转换异常时一律保留 cause；不允许空 catch；金额全程使用 BigDecimal。

**实现步骤提示**：

1. 先写 dto 包中的两个 record，把校验规则放进紧凑构造器。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

2. 仿照 11.8 节的 UserRepository 写 ProductRepository：用 Map 模拟商品表，提供“模拟宕机”的开 关，宕机时把 SQLException 转换成 DataAccessException。
3. OrderService.placeOrder 分两轮循环：第一轮查询并检查所有商品，第二轮才扣库存、算金额。
4. OrderCliController 解析字符串，只捕获 NumberFormatException 并转换。
5. CliExceptionHandler 按“业务异常 → 参数异常 → 其他异常”的顺序判断。
6. OrderCliApp 准备商品数据，依次提交测试输入，最后模拟一次数据库宕机。

### 参考实现如下（先自己写，再对照）。首先是两个请求对象和一个响应对象：

**src/com/example/minimall/dto/OrderItemRequest.java** **Java**

package com.example.minimall.dto;

_/\*\* 订单中的一行：买哪个商品、买几件。创建时就校验，非法数据进不了 Service \*/_ public record OrderItemRequest(Long productId, Integer quantity) {

 public OrderItemRequest { if (productId == null \|\| productId \<= 0) {

 throw new IllegalArgumentException("商品 id 必须是正整数：" + productId); }

 if (quantity == null \|\| quantity \< 1 \|\| quantity \> 99) { throw new IllegalArgumentException("购买数量必须在 1~99 之间：" + quantity); }

 } }

**src/com/example/minimall/dto/CreateOrderRequest.java** **Java**

package com.example.minimall.dto;

import java.util.HashSet; import java.util.List;

import java.util.Set;

_/\*\* 下单请求：与第 8 章相同的 items + remark；下单用户不在请求里，由调用方另外传入 \*/_

| public record |  |  | CreateOrderRequest |  | (List\<OrderItemRequest\> items, String remark) { |
| --- | --- | --- | --- | --- | --- |
| public |  |  CreateOrderRequest { |  |  |  |
| if |  (items ==  |  | null |  |  \|\| items.isEmpty()) { |
|  | throw | new |  |  | IllegalArgumentException("订单至少包含一件商品"); |
|  } |  |  |  |  |  |
| Set | \<Long\> seen =  |  |  | new | HashSet\<\>(); |

 for (OrderItemRequest item : items) { if (!seen.add(item.productId())) {

 throw new IllegalArgumentException("同一商品请合并为一行：id=" + item.productId()); }

 } items = List.copyOf(items);

 remark = (remark == null) ? "" : remark.strip(); _// 备注可选_ }

}

**src/com/example/minimall/dto/OrderResponse.java** **Java**

package com.example.minimall.dto;

import java.math.BigDecimal;

public record OrderResponse(String orderNo, BigDecimal totalAmount) { }

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

### 商品仓储与 11.8 节的 UserRepository 结构相同， findById 把模拟的 SQLException 转换成 DataAccessException：

**src/com/example/minimall/repository/ProductRepository.java** **Java**

package com.example.minimall.repository;

import com.example.minimall.entity.Product;

import java.sql.SQLException; import java.util.LinkedHashMap;

import java.util.List; import java.util.Map;

_/\*\* 商品仓储：用 Map 模拟数据库表，并能模拟“数据库宕机” \*/_ public class ProductRepository {

 private final Map\<Long, Product\> table = new LinkedHashMap\<\>(); private boolean databaseDown;

 public void save(Product product) { table.put(product.getId(), product);

 }

 _/\*\* 与 MyBatis 的 selectById 一样，查不到时返回 null \*/_ public Product findById(Long id) {

 try { return selectById(id);

 } catch (SQLException e) { throw new DataAccessException("查询商品失败：id=" + id, e); }

 }

 public List\<Product\> findAll() { return List.copyOf(table.values());

 }

 public void simulateOutage(boolean down) { this.databaseDown = down;

 }

 _/\*\* 模拟 JDBC 查询：数据库宕机时，驱动抛出 SQLException \*/_ private Product selectById(Long id) throws SQLException { if (databaseDown) {

 throw new SQLException("Communications link failure", "08S01"); }

 return table.get(id); }

}

### Communications link failure 是 MySQL 驱动在与数据库的连接中断时报告的典型消息，SQLState 08S01 表示通信链路故障。下单的核心逻辑在 OrderService 中：

**src/com/example/minimall/service/OrderService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.dto.CreateOrderRequest; import com.example.minimall.dto.OrderItemRequest; import com.example.minimall.dto.OrderResponse; import com.example.minimall.entity.Product;

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

import com.example.minimall.exception.InsufficientStockException;

import java.math.BigDecimal; import java.time.LocalDateTime;

import java.time.ZoneOffset; import java.time.format.DateTimeFormatter;

import java.util.ArrayList; import java.util.List;

import java.util.concurrent.ThreadLocalRandom;

public class OrderService { private static final DateTimeFormatter ORDER\_TIME =

 DateTimeFormatter.ofPattern("yyyyMMddHHmmssSSS");

 private final ProductService productService;

 public OrderService(ProductService productService) { this.productService = productService;

 }

 public OrderResponse placeOrder(Long userId, CreateOrderRequest request) { _// 1. 先检查全部商品：任何一项不满足就抛异常，此时还没有修改任何数据_ List\<Product\> products = new ArrayList\<\>();

 for (OrderItemRequest item : request.items()) { Product product = productService.getById(item.productId()); _// 不存在：404_ if (product.getStock() \< item.quantity()) { _// 不足：409_ throw new InsufficientStockException(product.getId(), product.getName(), product.getStock(), item.quantity());

 } products.add(product);

 } _// 2. 全部检查通过之后，才扣库存、算金额_

 BigDecimal total = BigDecimal.ZERO; for (int i = 0; i \< products.size(); i++) {

 Product product = products.get(i); int quantity = request.items().get(i).quantity();

 product.decreaseStock(quantity); total = total.add(product.getPrice().multiply(BigDecimal.valueOf(quantity))); }

 return new OrderResponse(nextOrderNo(), total); }

 _/\*\* 订单号：UTC 毫秒时间（17 位）+ 6 位随机数，共 23 位 \*/_ private static String nextOrderNo() {

 String time = LocalDateTime.now(ZoneOffset.UTC).format(ORDER\_TIME); int random = ThreadLocalRandom.current().nextInt(1\_000\_000);

 return time + String.format("%06d", random); }

}

两轮循环是这个方法最重要的设计。如果边检查边扣减，第一件商品扣完库存后，第二件才发现不足，抛出的 异常会让订单失败，第一件商品的库存却已经少了。“先全部检查，再统一修改”保证了失败时数据不被改 动。在真实系统里，多个请求会同时下单，还需要数据库事务和条件更新来保证这一点：异常抛出时由 @Transactional 回滚（第 39 章），并用 UPDATE ... WHERE stock \>= ? 防止超卖（第 23 章）。 placeOrder 的第一个参数 userId 是下单用户，它没有放进 CreateOrderRequest：真实接口中，它由 Controller 从登录信息中取出、再作为参数传给 Service（第 41、42 章），如果让客户端在请求里自己填 userId，任何人都能冒充别人下单。本迷你项目不保存订单，所以 Service 暂时用不到它。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**src/com/example/minimall/controller/OrderCliController.java** **Java**

package com.example.minimall.controller;

import com.example.minimall.dto.CreateOrderRequest; import com.example.minimall.dto.OrderItemRequest;

import com.example.minimall.dto.OrderResponse; import com.example.minimall.service.OrderService;

import java.util.ArrayList; import java.util.List;

_/\*\* 命令行版的 Controller：把用户输入解析成请求对象，再交给 Service；不捕获业务异常 \*/_ public class OrderCliController {

 private final OrderService orderService;

 public OrderCliController(OrderService orderService) { this.orderService = orderService;

 }

 _/\*\* 输入格式：商品id\*数量，多件商品用逗号分隔，例如 1001\*2,1002\*1 \*/_ public OrderResponse placeOrder(Long userId, String input) { List\<OrderItemRequest\> items = new ArrayList\<\>();

 if (input != null && !input.isBlank()) { for (String token : input.split(",")) {

 items.add(parseItem(token.strip())); }

 } return orderService.placeOrder(userId, new CreateOrderRequest(items, null)); }

 private static OrderItemRequest parseItem(String token) { String\[\] parts = token.split("\\\\\*");

 if (parts.length != 2) { throw new IllegalArgumentException("商品格式应为“商品id\*数量”：" + token); }

 try { return new OrderItemRequest(Long.parseLong(parts\[0\].strip()), Integer.parseInt(parts\[1\].strip()));

 } catch (NumberFormatException e) { throw new IllegalArgumentException("商品 id 和数量必须是整数：" + token, e); }

 } }

### split("\\\\\*") 中的星号要转义，因为 split 的参数是正则表达式（第 6 章）。命令行版的“全局异常处理 器”如下：

**src/com/example/minimall/exception/CliExceptionHandler.java** **Java**

package com.example.minimall.exception;

_/\*\* 命令行版的“全局异常处理器”：把异常翻译成给用户看的错误信息（对照第 35 章） \*/_ public class CliExceptionHandler {

 public String handle(RuntimeException e) { if (e instanceof BusinessException be) {

 return format(be.getErrorCode(), be.getMessage()); _// 业务异常：消息可以给用户看_ }

 if (e instanceof IllegalArgumentException) { return format(ErrorCode.VALIDATION\_FAILED, e.getMessage());

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 } _// 预料之外的异常：完整堆栈只进日志（只记录这一次），用户只看到通用提示_ System.out.println("\[ERROR\] 未预料的异常：");

 e.printStackTrace(System.out); ErrorCode code = ErrorCode.INTERNAL\_ERROR;

 return format(code, code.getDefaultMessage()); }

 private static String format(ErrorCode code, String message) { return "\[" + code.getHttpStatus() + " " + code + "\] " + message; }

}

判断顺序与 catch 的规则一样，从具体到一般：先业务异常，再参数异常，最后兜底。这里把 IllegalArgumentException 映射为 400，是本书的约定：请求对象和解析代码用它表示“参数不合法”。这 个约定成立的前提是团队不用它表示别的意思，否则一个由代码 bug 引起的 IllegalArgumentException 会 被误报成“参数错误”，第 35 章会进一步讨论这个取舍。最后是程序入口：

**src/com/example/minimall/OrderCliApp.java** **Java**

package com.example.minimall;

import com.example.minimall.controller.OrderCliController; import com.example.minimall.dto.OrderResponse;

import com.example.minimall.entity.Product; import com.example.minimall.exception.CliExceptionHandler;

import com.example.minimall.repository.ProductRepository; import com.example.minimall.service.OrderService;

import com.example.minimall.service.ProductService;

import java.math.BigDecimal;

public class OrderCliApp { private static final ProductRepository REPOSITORY = new ProductRepository(); private static final OrderCliController CONTROLLER =

 new OrderCliController(new OrderService(new ProductService(REPOSITORY))); private static final CliExceptionHandler HANDLER = new CliExceptionHandler();

 public static void main(String\[\] args) { REPOSITORY.save(new Product(1001L, "机械键盘 K87", new BigDecimal("299.00"), 10)); REPOSITORY.save(new Product(1002L, "鼠标垫", new BigDecimal("19.90"), 50)); REPOSITORY.save(new Product(1003L, "显示器支架", new BigDecimal("159.00"), 2));

 String\[\] inputs = args.length \> 0 ? args : new String\[\] { "1001\*2,1002\*3", "1001\*0", "1001\*two", "", "42\*1",

 "1002\*1,1002\*2", "1001\*1,1003\*5" };

 for (String input : inputs) { submit(input);

 } for (Product p : REPOSITORY.findAll()) {

 System.out.println("库存：" + p.getId() + " " + p.getName() + " = " + p.getStock());

 }

 REPOSITORY.simulateOutage(true); _// 模拟数据库宕机_ submit("1001\*1");

 }

 _/\*\* 相当于框架做的事：调用 Controller，异常统一交给处理器 \*/_

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 private static void submit(String input) { System.out.println("\> 下单 " + (input.isBlank() ? "（空）" : input)); try {

 OrderResponse order = CONTROLLER.placeOrder(7L, input); System.out.println(" 下单成功：订单号 " + order.orderNo() + "，应付 " + order.totalAmount());

 } catch (RuntimeException e) { System.out.println(" " + HANDLER.handle(e));

 } }

}

### submit 中唯一的 try-catch 扮演的正是 Spring 中 DispatcherServlet 的角色：调用 Controller，把逃出来 的异常统一交给处理器。

### 验收标准：在 ch11/minimall 目录下编译，执行 java -cp out com.example.minimall.OrderCliApp ，参考实 现的输出如下（订单号与运行时刻有关，每次不同）：

\> 下单 1001\*2,1002\*3 下单成功：订单号 20261101123259055880569，应付 657.70

\> 下单 1001\*0 \[400 VALIDATION\_FAILED\] 购买数量必须在 1~99 之间：0

\> 下单 1001\*two \[400 VALIDATION\_FAILED\] 商品 id 和数量必须是整数：1001\*two

\> 下单 （空） \[400 VALIDATION\_FAILED\] 订单至少包含一件商品

\> 下单 42\*1 \[404 PRODUCT\_NOT\_FOUND\] 商品不存在：id=42

\> 下单 1002\*1,1002\*2 \[400 VALIDATION\_FAILED\] 同一商品请合并为一行：id=1002

\> 下单 1001\*1,1003\*5 \[409 INSUFFICIENT\_STOCK\] 商品【显示器支架】库存不足：剩余 2 件，需要 5 件 库存：1001 机械键盘 K87 = 8

库存：1002 鼠标垫 = 47 库存：1003 显示器支架 = 2

\> 下单 1001\*1 \[ERROR\] 未预料的异常：

com.example.minimall.repository.DataAccessException: 查询商品失败：id=1001 at com.example.minimall.repository.ProductRepository.findById(ProductRepository.java:24) at com.example.minimall.service.ProductService.getById(ProductService.java:16) at com.example.minimall.service.OrderService.placeOrder(OrderService.java:31) at com.example.minimall.controller.OrderCliController.placeOrder(OrderCliController.java:27) at com.example.minimall.OrderCliApp.submit(OrderCliApp.java:44)

at com.example.minimall.OrderCliApp.main(OrderCliApp.java:37) Caused by: java.sql.SQLException: Communications link failure

at com.example.minimall.repository.ProductRepository.selectById(ProductRepository.java:39) at com.example.minimall.repository.ProductRepository.findById(ProductRepository.java:22) ... 5 more

 \[500 INTERNAL\_ERROR\] 服务器内部错误，请稍后重试

### 逐条对照：成功的订单应付 299.00 × 2 + 19.90 × 3 = 657.70；“10011,10035”失败后，1001 的库存仍

### 是 8，说明失败的订单没有扣减任何商品；数据库宕机时，用户只看到通用提示，完整的异常链只打印了一 次。也可以在命令行参数中提交自己的订单，例如 java -cp out com.example.minimall.OrderCliApp "1003\*1,1002\*2" "1001\*100" ，输出的前四行是：

\> 下单 1003\*1,1002\*2 下单成功：订单号 20261101123300037959264，应付 198.80

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理 \> 下单`  1001*100 `

`   [400 VALIDATION_FAILED]  `购买数量必须在`  1~99  `之间：`100`

**扩展挑战**：

1. 增加“商品已下架”：为 Product 加上 ProductStatus（ `ON_SALE` 、 `OFF_SALE` ），下架商品被下单时抛 出新的错误码。按照“名词\_状态”的约定为它命名并选择 HTTP 状态码，再判断它需不需要一个专门的 子类。
2. 改成交互式程序：用 Scanner 循环读取用户输入，输入 exit 退出（第 4、5 章）。要求任何输入都不能 让程序崩溃。
3. 让 CliExceptionHandler 输出 JSON 格式的错误，字段与 11.11.2 节的 ErrorResponse 一致；再为每次 下单生成一个 traceId，同时出现在错误信息和“日志”中。
4. 模拟“库存已经扣减，生成订单号时失败”的场景，思考在没有事务的情况下如何把已扣的库存补回来， 再对比第 39 章 `@Transactional` 自动回滚的做法。
5. 学完第 48 章后，用 JUnit 的 `assertThrows` 为每一种错误场景编写单元测试。

### 11.14 面试题

### 初级 Beginner

**Q1. Error 和 Exception 有什么区别？** **参考答案：** 两者都继承自 Throwable。Exception 表示程序本身可能遇到、可以合理处理的情况，例如文件 不存在、参数不合法、库存不足；Error 表示 JVM 或运行环境层面的严重问题，例如 OutOfMemoryError、 StackOverflowError、NoClassDefFoundError，应用程序通常无法恢复，也不应该捕获。Exception 下又分 为受检异常和 RuntimeException（非受检）。实践中，业务代码只捕获具体的 Exception 子类；发生 OutOfMemoryError 时应该保留堆转储（ `-XX:+HeapDumpOnOutOfMemoryError` ），让服务重启，而不是吞掉 它继续运行。常被一起追问的是 ClassNotFoundException 与 NoClassDefFoundError：前者是受检异常， 通常在用反射按名字加载类时找不到；后者是 Error，表示编译时存在的类在运行时找不到，或者它的静态初 始化曾经失败过。

**考察点：** 是否清楚两者的定位和处理原则；能否举出具体的 Error 并说明出现场景；能区分 ClassNotFoundException 与 NoClassDefFoundError 是加分项。

**Q2. 受检异常和非受检异常有什么区别？你在项目中怎么选？** **参考答案：** 受检异常是 Exception 中除 RuntimeException 外的子类，编译器强制调用方“捕获或声明”， 例如 IOException、SQLException；非受检异常是 RuntimeException、Error 及其子类，编译器不检查， 例如 NullPointerException、IllegalArgumentException。这个区别只存在于编译期，JVM 运行时并不区 分。选择上，类库中“调用方能够恢复且必须意识到”的情况适合受检异常；而在后端业务代码中，业务异常 统一继承 RuntimeException，理由是：throws 会层层传染，污染每一层的签名；与 Lambda 不兼容； Spring 的 `@Transactional` 默认只对 RuntimeException 和 Error 回滚；业务异常最终由全局处理器统一处 理，中间层不需要关心。底层的受检异常在最贴近来源的一层转换成非受检异常，并保留 cause。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**考察点：** 定义是否准确；能否结合 Spring 的事务回滚规则说明为什么业务异常用非受检；是否知道“在边界 转换并保留 cause”这一实践。

**Q3. throw 和 throws 有什么区别？** **参考答案：** throw 是一条语句，写在方法体中，抛出一个具体的异常对象，例如 `throw new` `ProductNotFoundException(id)` ，执行到它时当前流程立即中断，它后面的语句不可达。throws 是方法签名 的一部分，写在参数列表之后，声明这个方法可能抛出哪些异常类型，可以有多个；受检异常必须声明，非受 检异常可以不声明，但可以写在 Javadoc 的 `@throws` 中供调用方参考。另外，重写方法不能声明比父类方法 更多或更宽泛的受检异常，否则面向父类型编程的调用方就会漏掉处理。

**考察点：** 能否从“语句与声明”“运行期与编译期”两个角度区分；是否知道重写时的 throws 规则。

**Q4. final、finally、finalize 有什么区别？** **参考答案：** 三者只是长得像。final 是修饰符：修饰变量表示只能赋值一次，修饰方法表示不能被重写，修饰 类表示不能被继承（第 7 章）。finally 是异常处理的语句块，无论 try 是正常结束、抛出异常还是执行 return，它都会执行，常用于释放锁、恢复状态等清理工作；但调用 `System.exit()` 、JVM 崩溃或进程被强 制杀死时不会执行。finalize 是 Object 的一个方法，原本在对象被垃圾回收前调用，但调用时机不确定、甚 至可能不调用，还有性能和安全问题，JDK 9 起被标记为过时，JDK 18 起被标记为将要删除（JEP 421）。 释放资源应该用 try-with-resources，确实需要“对象被回收后做清理”时用 `java.lang.ref.Cleaner` 。 **考察点：** 基础概念是否清楚；是否知道 finalize 已被废弃以及替代方案。

### 中级 Intermediate

**Q5. finally 一定会执行吗？try 中有 return 时，finally 还会执行吗？最终返回什么？** **参考答案：** 绝大多数情况下会执行，但不是“绝对”：try 或 catch 中调用了 `System.exit()` 、JVM 崩溃、 进程被 `kill -9` 、断电、try 中死循环或死锁、守护线程在 JVM 退出时，finally 都不会执行。try 中有 return 时，finally 会在方法真正返回之前执行：先计算 return 表达式的值并暂存，再执行 finally，最后返回 暂存的值。所以 finally 修改基本类型的局部变量不影响返回值，但通过引用修改对象的内容会影响调用方看 到的对象。如果 finally 中自己也写了 return，它会覆盖 try 中的返回值，更严重的是会把 try 或 catch 中抛 出的异常丢弃。字节码层面，javac 把 finally 的代码复制到了每一条出口路径上，并在异常表中登记一个 any 类型的条目，所以 finally 中禁止写 return 和 throw。

**考察点：** 是否知道 finally 不执行的边界情况；是否理解“返回值先暂存”的机制；是否意识到 finally 中 return 会吞掉异常。

**Q6. try-with-resources 的原理是什么？什么是 suppressed 异常？** **参考答案：** try-with-resources 是 Java 7 引入的语法糖，括号中声明的资源必须实现 AutoCloseable，try 块结束时（无论正常还是异常）按声明的相反顺序自动调用 close，而且在 catch、finally 之前完成。javac 会把它翻译成普通的 try-catch-finally：记住 try 块中抛出的主异常，关闭资源时如果 close 也抛出异常，就 调用主异常的 `addSuppressed` 把它附加上去，而不是用它覆盖主异常；没有主异常时，close 的异常正常抛 出。被附加的异常叫 suppressed 异常，可以用 `getSuppressed()` 取得，堆栈中以缩进的 `Suppressed:` 显 示。它解决了手写 finally 关闭资源时“close 的异常把真正的错误覆盖掉”的问题。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**考察点：** 是否了解语法糖背后的翻译逻辑、关闭顺序和时机；是否能说出 suppressed 解决的实际问题。

**Q7. 为什么业务异常一般设计成 RuntimeException？** **参考答案：** 主要有四点。第一，业务异常通常由最外层统一处理（全局异常处理器转换成 HTTP 响应），中 间层既处理不了也不需要关心，设计成受检异常只会让 throws 从 Repository 一路传染到 Controller。第 二， `java.util.function` 包中的函数式接口（Function、Consumer 等）都没有声明受检异常，受检的业务 异常在 Stream、Lambda 中很难使用。第三，Spring 的 `@Transactional` 默认只在 RuntimeException 和 Error 时回滚，受检的业务异常抛出后事务默认会提交，导致数据不一致，除非每处都写 `rollbackFor` 。第 四，Spring 自身的 DataAccessException 体系也是非受检的，与之风格一致。设计时让所有业务异常继承 同一个 BusinessException 基类，携带错误码，便于统一处理。

**考察点：** 能否从代码结构、事务、框架风格多个角度回答；“事务默认不回滚”是关键点。

**Q8. 异常对性能有什么影响？** **参考答案：** 抛出和捕获本身的开销不大，主要成本在创建异常对象时的 `fillInStackTrace()` ：它要遍历当前 线程的整个调用栈，栈越深越慢。本章实测，50 万次失败的 `parseInt` 用异常判断比先检查再解析慢十几 倍，放到 60 层调用的深处又慢四到六倍。因此不要用异常控制正常流程，尤其是在“预期经常失败”的热点 路径上。真正的意外偶尔发生，异常的成本可以忽略，不应该为了性能把所有异常改成返回码。另外， HotSpot 会对频繁抛出的隐式异常做 OmitStackTraceInFastThrow 优化，返回没有堆栈的预分配异常，这会 让日志中出现没有堆栈的 NPE，可以用 `-XX:-OmitStackTraceInFastThrow` 关闭。对于极高频的业务异常，也 可以通过 Throwable 的受保护构造器关闭堆栈填充，但这会失去诊断信息，需要权衡。 **考察点：** 是否知道成本来自堆栈填充；能否给出“何时在意、何时不在意”的判断；了解 fast throw 优化是 加分项。

### 实践 Practical

**Q9. 如果让你为一个项目设计业务异常体系，你会怎么做？** **参考答案：** 第一，定义错误码枚举 ErrorCode，枚举名就是对外的 code，按“名词\_状态”命名，每个错误 码固定对应一个 HTTP 状态码和默认提示，例如 `PRODUCT_NOT_FOUND` 对应 404、 `INSUFFICIENT_STOCK` 对应 409。第二，定义 `BusinessException extends RuntimeException` ，持有 final 的 ErrorCode，提供“错误 码”“错误码 + 消息”“错误码 + 消息 + cause”三个构造器。第三，只为需要携带额外数据、需要被单独 捕获或者被频繁使用的错误建子类，例如 InsufficientStockException 携带可购买数量，其他情况直接用基 类加错误码。第四，在层边界转换异常：Repository 把 SQLException 转换为 DataAccessException， Service 把有业务含义的下层异常转换为 BusinessException，并保留 cause。第五，由全局异常处理器统一 转换成 HTTP 状态码和统一的错误 JSON；业务异常的消息可以返回给用户，其他异常只返回通用提示并记录 完整堆栈。最后，错误码是 API 契约，发布后不能随意修改，要写进接口文档。

**考察点：** 是否有完整的体系化思路（错误码、基类、子类取舍、转换、统一处理）；是否考虑了安全与契约 稳定性。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**Q10. 什么是异常链？在分层架构中应该如何转换异常？** **参考答案：** 异常链是指创建新异常时把原异常作为 cause 传入，通过 `getCause()` 可以逐层追溯，堆栈中表 现为一段段 `Caused by` 。转换异常的原则是“每一层用自己的语言报告错误，同时保留原始证据”： Repository 捕获 SQLException，抛出非受检的 DataAccessException 或 DuplicateKeyException； Service 只捕获它能赋予业务含义的异常，例如把唯一键冲突转换为 `BusinessException(USERNAME_TAKEN)` ， 处理不了的就不捕获；Controller 不捕获；全局异常处理器统一转换成响应。最常见的错误是 `throw new` `XxxException(e.getMessage())` ，丢掉了 cause，堆栈里再也看不到根因；其次是每层都记录日志后再抛出， 导致重复日志。

**考察点：** 是否理解 cause 的价值；能否结合分层架构说明每层的职责；能否指出常见反模式。

**Q11. 拿到一段很长的异常堆栈，你如何快速定位问题？** **参考答案：** 先读首行，了解异常类型和消息；如果有 Caused by，直接跳到**最后一个** Caused by，那里通常 是根本原因；在那一段中找第一行属于自己项目包名（例如 `com.example.minimall` ）的栈帧，打开源码看那 一行，结合消息中的数据分析；再回到外层各段，看异常被转换成了什么、影响了哪个功能。 `... N more` 表 示这一段剩下的 N 帧与外层那一段末尾的帧相同，被省略了，不是信息丢失； `Suppressed:` 是被抑制的异 常，例如关闭资源时的失败。Spring 应用的堆栈往往有几十帧框架代码，按包名搜索比逐行阅读高效；也可 以用 IDEA 的 Analyze Stack Trace 把堆栈变成可点击的链接。

**考察点：** 是否有系统的阅读方法；是否理解 `... N more` 和 `Suppressed` 的含义；是否知道根因与修复位置 不一定在同一处。

### 场景 Scenario

**Q12. 线上日志里只有一行** `java.lang.NullPointerException` **，没有消息也没有堆栈，你怎么排查？** **参考答案：** 首先意识到这很可能是 HotSpot 的 OmitStackTraceInFastThrow 优化：同一处代码频繁抛出隐 式 NPE 后，JIT 编译的代码会直接抛出一个预分配的、没有消息和堆栈的异常对象。排查分三步。第一，在 日志中往前翻，找到这个异常最早出现的时间点，优化生效之前打印的是完整堆栈，从中定位代码位置。第 二，如果日志已经滚动删除，可以在启动参数中加上 `-XX:-OmitStackTraceInFastThrow` 重启，等问题再次出 现时拿到完整堆栈。第三，检查日志代码本身是否写成了只记录 `e.getMessage()` 或 `e.toString()` ，那样即 使有堆栈也不会被打印，应该改成 `log.error("...", e)` 。定位后修复空值的根源，例如对可能为 null 的数 据库字段做判断，而不是用 catch NPE 掩盖。

**考察点：** 是否了解 JVM 的 fast throw 优化；是否有从历史日志找线索的意识；是否会检查日志写法本身的 问题。

**Q13. 下单接口偶尔返回 500，日志中同一个错误出现了三遍，你会如何排查和改进？** **参考答案：** 排查：先根据时间和请求的追踪 ID 找到那次请求的日志，选其中最完整的一份堆栈，跳到最后一 个 Caused by 找根因，例如数据库锁等待超时或第三方支付接口超时；再结合“偶尔”这一特征，从并发、 外部依赖、特定数据这几个方向分析，例如只有某类商品、某个时间段才会失败。改进：同一个错误出现三 遍，说明 Repository、Service、全局处理器各记录了一次，属于“记录后再抛出”的反模式，应改为只在全 局异常处理器记录一次，中间层转换异常时只传 cause、不记录。同时检查异常分类：如果根因是可预期的业

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

务情况（库存不足），应该转换成 409 等业务异常，而不是 500；如果是外部依赖超时，可以对幂等操作重 试，最终失败时返回 503 `SERVICE_UNAVAILABLE` 并告警。最后为这个场景补充测试和监控。 **考察点：** 是否有“根据追踪 ID 定位请求、根据 Caused by 找根因”的方法；能否识别重复日志的成因；能 否正确区分 4xx 与 5xx、合理使用重试。

### 11.15 本章小结

- **异常是什么**：异常是一个携带类型、消息、堆栈和原因的对象。它不能被忽略，正常结果与错误分离，并 会自动沿调用链传播，直到被捕获，或者终止当前线程。后端中要警惕的不只是崩溃，更是“错误被隐 藏”。
- **异常体系**：Throwable 分为 Error 与 Exception；Exception 中的 RuntimeException 分支是非受检异 常。业务代码不捕获 Error，也不捕获 Throwable。
- **受检与非受检**：受检异常由编译器强制“捕获或声明”，只是编译期概念。后端业务异常继承 RuntimeException，底层受检异常在最贴近来源的一层转换，并保留 cause。
- **try / catch / finally**：catch 从上到下匹配，子类在前；finally 在 return 之前执行，return 的值先暂 存； `System.exit` 等情况下 finally 不执行；finally 中禁止 return 和 throw，否则会覆盖返回值、吞掉异 常。
- **try-with-resources**：资源按相反顺序自动关闭，且先于 catch 和 finally；close 的异常作为 suppressed 附加到主异常上，不再覆盖真正的错误。
- **throw 与 throws**：一个是抛出异常的语句，一个是方法签名中的声明；重写方法不能抛出更宽泛的受检 异常。
- **自定义异常**：ErrorCode 枚举 + BusinessException 基类 + 少量携带数据的子类；名字描述问题，字段 不可变，消息不含敏感信息。
- **异常链与转换**：每一层用自己的语言报告错误，同时用 cause 保留原始证据；不要吞掉异常，不要只记录 `getMessage()` 。
- **读堆栈**：读首行，跳到最后一个 Caused by，找第一行自己的代码；理解 `... N more` 与 `Suppressed` ； 日志中没有堆栈的 NPE 可能来自 fast throw 优化。
- **最佳实践**：捕获具体异常；不用异常控制流程；要么处理要么抛出，只记录一次；在层边界转换；快速失 败；不向用户泄露内部信息。
- **与 Spring Boot 的连接**：Service 抛出业务异常，Controller 不捕获，全局异常处理器根据错误码返回正 确的 HTTP 状态码与统一错误 JSON。

**知识连接** **本章知识的后续应用**

- 第 12 章：Lambda 与受检异常的冲突及包装方法。
- 第 13 章： `Optional.orElseThrow(() -> new ProductNotFoundException(id))` 。
- 第 14 章：文件读写中的 IOException，反射调用中的 InvocationTargetException。
- 第 16 章：线程中的未捕获异常、 `ExecutionException` 、 `CompletableFuture.exceptionally` ，以及 InterruptedException 的正确处理。
- 第 25 章：JDBC 的 SQLException，用 try-with-resources 关闭 Connection、 PreparedStatement、ResultSet。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

- 第 33、35 章：Spring 的 DataAccessException 体系；完整的 GlobalExceptionHandler 与 ProblemDetail。
- 第 36、39 章：异常日志规范； `@Transactional` 的回滚规则与 rollbackFor。
- 第 47、57、61 章：消息消费失败的重试与死信、外部 API 的超时与重试、系统化的故障排查。

### 11.16 掌握检查清单（Mastery Checklist）

我能不看资料画出 Throwable、Error、Exception、RuntimeException 的层次图，并为每个分支举出 两个常见类型。

我能判断一个异常是受检还是非受检，并解释为什么后端的业务异常要继承 RuntimeException。 我能准确预测 try / catch / finally 在正常、异常、return、 `System.exit` 等情况下的执行顺序和返回

值。 我能说出 finally 中写 return 的两个危害，并能在代码审查中发现这种写法。

我能用 try-with-resources 管理资源，并解释关闭顺序、关闭时机和 suppressed 异常的产生过程。 我能独立设计 ErrorCode 枚举、BusinessException 基类，并判断什么时候需要专门的子类。 我能在 Repository、Service、全局异常处理器之间正确地转换异常，转换时始终保留 cause。 我能识别空 catch、只记录 `getMessage()` 、记录后再抛出、丢失 cause 等反模式，并给出改法。 我能读懂包含多个 `Caused by` 、 `... N more` 、 `Suppressed` 的堆栈，在一分钟内定位根本原因和第一行自

己的代码。 我能解释日志中没有堆栈的 NPE 从何而来，并说出两种获取完整堆栈的办法。

我能说清 Service 抛出的业务异常如何经过全局异常处理器变成 404、409 等状态码和统一的错误 JSON。

我能独立完成“下单流程异常体系”迷你项目，保证失败的订单不会修改任何库存。

### 11.17 练习答案与解析

**练习 11-1 解答**　两者都继承自 Throwable。Exception 表示程序逻辑或外部输入层面的问题，可以捕获、 转换、重试；Error 表示 JVM 或运行环境已经出了严重问题。业务代码不捕获 Error，原因有三：一是通常无 法恢复，OutOfMemoryError 发生时内存已经耗尽，其他线程可能同时失败，程序状态可能已经不一致；二 是捕获它等于把故障藏起来，让进程带病运行；三是正确的处理方式在代码之外：保留堆转储、记录日志、由 平台重启服务。两个例子：OutOfMemoryError，例如一次查询把上百万行数据装进 List，或者静态集合只 增不减造成内存泄漏（第 15 章）；StackOverflowError，例如递归没有终止条件（第 5 章）。此外还有 NoClassDefFoundError，见练习 11-15。

**练习 11-2 解答**　受检异常是 Exception 中除 RuntimeException 分支以外的子类，非受检异常是 RuntimeException、Error 及其子类。编译器检查的是“捕获或声明”：凡是调用了 throws 子句中含有受 检异常的方法，或者用 throw 抛出了受检异常，所在的代码要么被一个能捕获该类型（或其父类）的 catch 包住，要么所在方法用 throws 声明它。编译器还会反过来检查：catch 一个 try 块中根本不可能抛出的受检 异常，同样是编译错误（练习 11-12）。说它只是编译期概念，是因为 class 文件中的 throws 只是一项

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

Exceptions 属性，JVM 执行 `athrow` 时根本不区分受检与否；Kotlin 等 JVM 语言没有受检异常，Java 中也 可以借助泛型擦除绕过检查。

**练习 11-3 解答**　（1）抛异常： `getById` 承诺返回一个商品，做不到就应该抛出 ProductNotFoundException，返回 null 只会在远处引发 NPE。（2）用返回值：它本来就是在问“可不可 用”，“已被占用”是正常而且常见的答案，返回 boolean 即可。（3）抛异常：下单承诺扣减库存并创建 订单，库存不足时做不到，抛出 InsufficientStockException，由全局处理器返回 409。（4）抛异常，并且 要快速失败：配置错误必须阻止程序启动，带着错误的配置运行比启动失败危险得多（参考 11.9 节的调试训 练）。（5）用返回值是合理的：“拒绝扣款”是一次支付尝试的正常结果之一，调用方每次都必须处理（提 示用户、换一种支付方式），第 8 章的 PaymentResult 就是这样设计的；如果上层的“支付订单”接口因此 无法完成，再由 Service 转换成携带错误码的业务异常交给前端。判断标准始终是：方法能否完成它承诺的 事，以及调用方是否每次都需要分支处理。

**练习 11-4 解答**　理由见 11.3.4 节：受检异常的 throws 会从 Repository 一路传染到 Controller；它与 Lambda 不兼容；业务异常最终由全局处理器统一处理，中间层不需要关心；Spring 自身的数据访问异常也 是非受检的。最关键的是事务： `@Transactional` 默认只在 RuntimeException 和 Error 时回滚。如果 InsufficientStockException 是受检异常，下单方法在插入订单、扣减了前几件商品的库存之后才发现某件商 品不足并抛出异常，事务会被**提交**而不是回滚，数据库里就留下了一张“半成品”订单和被错误扣减的库存。 修复办法是让它继承 RuntimeException；如果确实要使用受检异常，就必须写

`@Transactional(rollbackFor = Exception.class)` ，而这很容易被遗忘（第 39 章）。 **练习 11-5 解答**　运行结果：

```
AC
10B
C-1
```

`test("10")` ：解析成功，打印 A；执行 `return result;` 时先把 10 暂存起来，再执行 finally，打印 C，并把 局部变量 result 改为 100，但这不影响已经暂存的 10，所以返回 10。 `test("x")` ：parseInt 抛出 NumberFormatException，跳过 A，进入 catch，打印 B，result 变为 -1 并暂存为返回值；finally 打印 C、修改 result，最终返回 -1。两次调用的 finally 都执行了，修改局部变量都没有影响返回值。 **练习 11-6 解答**　运行结果：

` main  `捕获：步骤失败，`cause=ClassCastException`

`(Integer) value` 中 value 实际是 String，强制转换抛出 ClassCastException，所以“2”没有打印。 ClassCastException 是 RuntimeException 的子类，但**不是** IllegalArgumentException 的子类，第一个 catch 不匹配，“3”不打印；第二个 `catch (RuntimeException e)` 匹配，打印 4，然后抛出一个以原异常为 cause 的 IllegalStateException。离开 try 语句之前 finally 执行，打印 5；由于异常继续向外传播，“6”不 会打印。main 捕获 IllegalStateException，通过 `getCause()` 取到原始的 ClassCastException。这道题说 明了三点：只有第一个匹配的 catch 会执行；catch 中抛出的新异常照样会先经过 finally；转换时保留 cause，外层仍然能看到根因。

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**练习 11-7 解答**　运行结果：

open A open B

body close B

close A catch：body 失败，suppressed 个数=1

finally

资源按声明顺序打开（A、B），按相反顺序关闭（B、A），而且关闭发生在 catch 之前。try 块抛出的 “body 失败”是主异常；关闭 A 时抛出的“close A 失败”没有覆盖它，而是被 addSuppressed 附加到主 异常上，所以 suppressed 的个数是 1；关闭 B 没有抛异常，不计入。如果把 try 块中的 throw 去掉再运 行，close A 的异常就没有主异常可以依附，会作为普通异常抛出，输出变成 catch：close A 失败， suppressed 个数=0 。

**练习 11-8 解答**　运行结果：

first 的 finally：status=CANCELLED PAID

退出前

return status; 执行时，先把 status 当前的值（指向字符串 "PAID" 的引用）暂存起来，finally 把局部变量 status 重新指向 "CANCELLED"，这只改变了变量本身，不影响已暂存的引用，所以返回 PAID。这与 11.4.3 节 StringBuilder 的例子不同：那里 finally 修改的是同一个对象的内容，这里是让变量指向另一个对象，何 况 String 本身不可变。main 中调用 System.exit(0) 后 JVM 直接开始退出，不再回到 finally，所以 “main 的 finally”没有打印。

**练习 11-9 解答**　OrderNotFoundException 与 ProductNotFoundException 写法相同：

**Java**

public class OrderNotFoundException extends BusinessException { private final Long orderId;

 public OrderNotFoundException(Long orderId) { super(ErrorCode.ORDER\_NOT\_FOUND, "订单不存在：id=" + orderId);

 this.orderId = orderId; }

 public Long getOrderId() { return orderId;

 } }

取消订单的方法（完整程序为 com.example.minimall.exercise.OrderCancelDemo ，其中用一个简化的 OrderStatus 枚举和 Map\<Long, OrderStatus\> 模拟订单表）：

**Java**

static void cancelOrder(Long orderId) { OrderStatus status = ORDERS.get(orderId);

 if (status == null) { throw new OrderNotFoundException(orderId);

 } if (status != OrderStatus.PENDING\_PAYMENT) { _// 完整项目中写 !status.isCancellable()_

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

 throw new BusinessException(ErrorCode.ORDER\_CANNOT\_CANCEL, "订单 " + orderId + " 当前状态为 " + status + "，不能取消");

 } ORDERS.put(orderId, OrderStatus.CANCELLED);

}

### 依次取消订单 1、2、99、1，运行结果：

取消订单 1：成功 取消订单 2：\[409 ORDER\_CANNOT\_CANCEL\] 订单 2 当前状态为 SHIPPED，不能取消

取消订单 99：\[404 ORDER\_NOT\_FOUND\] 订单不存在：id=99 取消订单 1：\[409 ORDER\_CANNOT\_CANCEL\] 订单 1 当前状态为 CANCELLED，不能取消

“订单不存在”会在查询、支付、取消等很多地方用到，又携带 orderId，适合建子类；“不能取消”没有额 外数据，直接用基类加错误码。先检查存在性，再检查状态，顺序不能反。完整项目中应使用第 8 章的 isCancellable() ，让状态规则只写在一处。最后一行值得思考：对“已取消的订单再取消一次”，有的系统 选择报错，有的系统直接返回成功（幂等），这是一个需要在接口文档中明确的设计决定（第 57 章）。 **练习 11-10 解答**　核心方法：

**Java**

static String queryWithRetry(PaymentGateway gateway, String orderNo, int maxAttempts) { TimeoutException failure = null;

 for (int attempt = 1; attempt \<= maxAttempts; attempt++) { try {

 return gateway.queryStatus(orderNo); } catch (TimeoutException e) {

 if (failure == null) { failure = e; _// 第一次失败作为主要原因_

 } else { failure.addSuppressed(e); _// 之后的失败附加上去，一个都不丢_

 } }

 } throw new BusinessException(ErrorCode.SERVICE\_UNAVAILABLE,

 "支付网关暂时不可用，已尝试 " + maxAttempts + " 次：" + orderNo, failure); }

### 完整程序 com.example.minimall.exercise.PaymentQueryRetryDemo 用一个“前 N 次超时”的测试替身验

### 证，运行结果：

A1001 支付状态：PAID SERVICE\_UNAVAILABLE：支付网关暂时不可用，已尝试 3 次：A1002

 cause ：第 1 次查询超时：A1002 suppressed：第 2 次查询超时：A1002

 suppressed：第 3 次查询超时：A1002

要点：只捕获 TimeoutException，其他异常（例如代码 bug）不应该被重试；第一次失败作为 cause，之 后的失败作为 suppressed，三次失败全部保留；受检的 TimeoutException 被转换成非受检的业务异常，对 应 503。还有两条生产环境的规则：**只重试幂等的操作**，查询状态可以重试，发起扣款就不能随便重试，否则 可能重复扣款；两次尝试之间要等待一段时间，并逐次加长间隔（指数退避），第 57 章会讨论完整的重试与 幂等设计。

### 练习 11-11 解答　核心代码：

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

**Java**

static ImportedProduct parseLine(int lineNo, String line) { String\[\] fields = line.split(",", -1);

 if (fields.length != 4) { throw invalid(lineNo, "应有 4 个字段，实际 " + fields.length + " 个", null);

 } try {

 Long id = Long.valueOf(fields\[0\].strip()); BigDecimal price = new BigDecimal(fields\[2\].strip());

 int stock = Integer.parseInt(fields\[3\].strip()); if (price.signum() \< 0) {

 throw invalid(lineNo, "价格不能为负数：" + price, null); }

 return new ImportedProduct(id, fields\[1\].strip(), price, stock); } catch (NumberFormatException e) {

 throw invalid(lineNo, "数字格式错误", e); }

}

private static BusinessException invalid(int lineNo, String reason, Throwable cause) { return new BusinessException(ErrorCode.VALIDATION\_FAILED,

 "第 " + lineNo + " 行：" + reason, cause); }

### 导入循环中只捕获 BusinessException，把消息和原因收集起来（完整程序为 com.example.minimall.exercise.ProductImportDemo ）。用 6 行测试数据运行：

成功 2 行，失败 4 行： 第 2 行：数字格式错误（NumberFormatException：For input string: "5O"）

| 第 3  | 行：应有 4  | 个字段，实际 |  3 个 |  |
| --- | --- | --- | --- | --- |
| 第 4  | 行：数字格式错误（ |  | NumberFormatException：For input string: "abc" | ） |
| 第 5  | 行：价格不能为负数： |  | -59.00 |  |
| 要点： | split(",", -1) 保留末尾的空字段，字段个数才可靠（第 6 章）；只捕获 |  |  |  |
| NumberFormatException，转换时带上行号并保留 cause；“价格为负”在 try 中抛出的是 |  |  |  |  |
|  | BusinessException，不会被  |  | catch (NumberFormatException e) |  误捕获。循环中**只**捕获 |

### BusinessException，是刻意的选择：数据有问题的行被隔离和汇报，而代码 bug（例如 NPE）会让整个导

### 入停下来，不会被伪装成“第 N 行数据错误”。对用户上传的文件，一次性报告所有错误比遇到第一个就停 止友好得多；至于是否允许“部分导入成功”，取决于业务，也可以先校验全部行、全部通过后再在一个事务 中写入（第 39 章）。

### 练习 11-12 解答　第一个错误：NumberFormatException 是 IllegalArgumentException 的子类， catch

### (IllegalArgumentException e) 已经能捕获它，multi-catch 中再写一遍是多余的，Java 规定竖线两边的类 型不能有继承关系。把它改成 catch (NumberFormatException e) 后，第二个错误出现：

Ex1112.java:14: 错误: 在相应的 try 语句主体中不能抛出异常错误IOException } catch (IOException e) {

 ^ 1 个错误

### IOException 是受检异常，而 try 块中的 parseInt 不可能抛出它，编译器认定这个 catch 永远执行不到。这 条检查只针对受检异常，捕获非受检异常或 Exception 本身不会报这个错。正确写法是只捕获真正可能发生 的那一种：

|  |  | Java 后端开发完整自学教材 · 第一卷（中） | 第 11 章 异常处理 |
| --- | --- | --- | --- |
|  |  |  | **Java** |
| `static` | `int` | `parsePage(String text) {` |  |

```
    try {
        return Integer.parseInt(text);
```

 } ` catch (NumberFormatException e) {          `` //  `_只捕获真正可能发生的那一种_ `return` `1`;

```
    }}
```

修改后， `parsePage("2")` 返回 2， `parsePage("abc")` 返回 1。实际项目中还要处理页码小于 1 的情况： MiniMall 约定把越界的分页参数修正到合法范围（page 小于 1 按 1 处理，第 27 章 27.7.6 节），而不是返 回 400；第 34 章 34.5.1 节会说明“修正”与用 `@Min(1)` 直接拒绝这两种做法的取舍。 **练习 11-13 解答**　**排查**：第一个请求用 conn-2 查询成功；两个 id 非法的请求失败之后，第四个合法请求报 “连接池已耗尽”。失败次数与连接数恰好相等，说明每次失败都“吃掉”了一个连接。**根本原因**： `conn.query(id)` 抛出异常时，后面的 `POOL.giveBack(conn)` 被跳过，连接再也没有归还，这就是**连接泄漏**。 连接池只有 2 个连接，泄漏两次后所有请求都拿不到连接；重启服务重建了连接池，所以“重启就好”，过 一阵子又复发。**修复**：让连接实现 AutoCloseable，close 的含义是“归还连接池”，再用 try-with- resources 保证任何情况下都会归还（完整程序为 `ch11/ConnectionLeakFixed.java` ）：

**Java**

`static` `String` `findProductName`(`long id) {` `try` (` FixedConnection conn = POOL.borrow()) {     `` //  `_无论成功失败都会_`  close `

```
        return conn.query(id);    }
}
```

FixedConnection 的 close 方法只有一行 `pool.giveBack(this);` 。修复后的运行结果：

查询商品`  1001 `：商品`#1001`（使用`  conn-2 `） 查询商品`  -1  `失败：商品`  id  `必须为正数：`-1`

查询商品`  -2  `失败：商品`  id  `必须为正数：`-2` 查询商品`  1002 `：商品`#1002`（使用`  conn-2 `）

真实的数据库连接池（Spring Boot 默认使用 HikariCP）正是这样设计的：从连接池拿到的 Connection 调 用 close 时并不断开，而是归还。连接泄漏时，HikariCP 会在等待超时后报出类似 `Connection is not` `available, request timed out after 30000ms` 的错误（第 25 章）。**预防**：凡是“借了要还”的资源一律使 用 try-with-resources；开启 HikariCP 的泄漏检测（ `spring.datasource.hikari.leak-detection-` `threshold` ），连接被借出过久时会在日志中打印借出它的那段堆栈。

**练习 11-14 解答**　问题一共有五处：（1） `Objects.requireNonNull(addressId)` 没有提示信息，抛出的 NPE 消息是 null，日志中出现了“下单失败：null”；（2）中间层 `catch (Exception e)` 范围过宽；（3） 日志只记录了 `e.getMessage()` ，丢失了异常类型和堆栈；（4） `throw new RuntimeException("`下单失败`")` 没有传入 cause，根因彻底丢失；（5）记录后再抛出，同一个错误被记录了两次。此外，“漏传收货地址” 是客户端的错误，本应返回 400，现在却变成了 500。修复后的代码（ `ch11/LostInfoFixed.java` ）：

**Java**

`static` `void` `submitOrder(Long userId, Long addressId) {` `     createOrder(userId, addressId);         `` //  `_不在这里捕获：交给最外层统一处理并记录_

```
}
```

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理 `static` `void` `createOrder(Long userId, Long addressId) {`

`     Objects.requireNonNull(userId, "userId  `不能为空"`);` `     Objects.requireNonNull(addressId, "addressId  `不能为空"`);`

`     System.out.println( `"订单创建成功"`);` }

运行结果中，异常的类型、消息和位置一目了然：

` Exception in thread "main" java.lang.NullPointerException: addressId  `不能为空 `at java.base/java.util.Objects.requireNonNull(Objects.java:259)`

```
at LostInfoFixed.createOrder(LostInfoFixed.java:14)at LostInfoFixed.submitOrder(LostInfoFixed.java:9)
at LostInfoFixed.main(LostInfoFixed.java:5)
```

在 Web 项目中更进一步：在请求入口校验参数（第 34 章的 `@NotNull` ），校验失败返回 400 `VALIDATION_FAILED` ，而 Service 中的 requireNonNull 只作为最后一道防线；全局异常处理器负责把未预料 的异常记录一次完整堆栈。

**练习 11-15 解答**　同事说得不对。如果类真的缺失，错误会是 `NoClassDefFoundError: ShippingFee` ，并带 有 `Caused by: java.lang.ClassNotFoundException` ；而这里的消息是 **Could not initialize class**，意思是 “这个类找到了，但它的初始化以前失败过”。第一次调用 `ShippingFee.of` 时，JVM 初始化 ShippingFee 类，执行静态字段 PER\_ITEM 的赋值， `Integer.parseInt("8`元`")` 抛出 NumberFormatException，JVM 把 它包装成 ExceptionInInitializerError，这是第一次失败。初始化失败的类会被标记为“不可用”，之后每次 使用它都直接抛出 NoClassDefFoundError，不会再重新初始化，所以“重试”永远不会成功，只能修复后 重启。JDK 17 起，NoClassDefFoundError 的 Caused by 会带上当初那个异常的信息，堆栈中的 `ShippingFee.<clinit>(StaticInitBug.java:18)` 直接指向了静态初始化中调用 parseInt 的那一行。**修复**：把 默认值改为 `"8"` ，两次调用都输出 第`  N  `次计算运费：`24` 。**预防**：不要在静态初始化中做可能失败的解析， 配置应在启动时集中加载和校验，失败时给出包含配置项名称和实际值的清晰提示（11.9 节）；看到 NoClassDefFoundError，先区分是“类缺失”还是“初始化失败”，后者一定要往日志前面找第一次失败的 原因。

**练习 11-16 解答**　参考观察记录：（1） `returnObject` 的字节码中，finally 里的 ` log.append(" ->  `释放 锁`")` 出现了两次：正常返回路径（偏移 12～18）一份，异常路径（偏移 22～28）一份；异常表中有一条 `from 10 to 12 target 21 type any` ，表示 try 块中抛出的任何异常都跳到偏移 21，执行 finally 的拷贝后用 athrow 重新抛出。（2）SuppressedDemo 中， `addSuppressed` 只出现在“try 块抛出了异常”的那条路径 上：偏移 21 处保存主异常，接着调用 close；如果 close 也抛出异常，就跳到偏移 29，调用 `Throwable.addSuppressed` ，最后抛出主异常。try 块正常结束的路径上，close 只是被直接调用。（3）笔者 用默认参数运行三次，无堆栈的异常分别出现在第 5614、5618、5613 次（11.9 节那次是第 6411 次），说 明具体次数取决于 JIT 何时完成编译；加上 `-XX:-OmitStackTraceInFastThrow` 后，三次运行都打印“没有出 现无堆栈的异常”。结论：finally 和 try-with-resources 都是编译器生成的普通代码；fast throw 是 JIT 的 行为，与源代码无关。

**练习 11-17 解答**　参考设计（只列出部分场景，命名尽量复用全书已有的错误码）：

| **场景** | **错误码** | **HTTP** | **异常类** |
| --- | --- | ---: | --- |
| 请求参数校验失败 | `VALIDATION_FAILED` | 400 | 框架校验异常或 BusinessException |
| 注册时用户名、邮箱已存在 | `USERNAME_TAKEN` 、 `EMAIL_TAKEN` | 409 | BusinessException |

Java 后端开发完整自学教材 · 第一卷（中） 第 11 章 异常处理

| **场景** | **错误码** | **HTTP** | **异常类** |
| --- | --- | ---: | --- |
| 用户名或密码错误 | `BAD_CREDENTIALS` | 401 | BusinessException |
| 未登录、Token 过期 | `UNAUTHORIZED` 、 `TOKEN_EXPIRED` | 401 | 由 Spring Security 处理（第 40、41章） |
| 查询的用户、商品、订单不存在 | `USER_NOT_FOUND` 、 `PRODUCT_NOT_FOUND` 、`ORDER_NOT_FOUND` | 404 | 专门的子类，携带 id |
| 下单时库存不足 | `INSUFFICIENT_STOCK` | 409 | InsufficientStockException，携带可购买数量 |
| 商品已下架 | `PRODUCT_OFF_SALE` （新增） | 409 | BusinessException |
| 取消、支付时订单状态不允许 | `ORDER_CANNOT_CANCEL` 、`ORDER_STATUS_INVALID` | 409 | BusinessException |
| 重复提交同一笔订单 | `DUPLICATE_REQUEST` | 409 | BusinessException |
| 请求过于频繁 | `TOO_MANY_REQUESTS` | 429 | BusinessException（第 45 章限流） |
| 支付网关等依赖不可用 | `SERVICE_UNAVAILABLE` | 503 | BusinessException，保留 cause |
| 其他未预料的错误 | `INTERNAL_ERROR` | 500 | 不新建异常，由全局处理器兜底 |

设计理由：只有“需要携带数据”或“被频繁使用”的错误才建子类，其余用基类加错误码；新增的 `PRODUCT_OFF_SALE` 遵循“名词\_状态”的命名约定，选择 409 是因为请求本身没有错，而是与商品的当前状 态冲突。还有一个安全细节：登录失败时，“用户不存在”和“密码错误”应该统一返回 `BAD_CREDENTIALS` ， 否则攻击者可以借此探测哪些用户名已经注册（第 41、43 章）。

## Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

**PHASE 2 · JAVA CORE · JAVA 核心**

**第 12 章**

# Lambda、函数式接口与 Stream API

_Chapter 12 · Lambda, Functional Interfaces & Stream API_

**本章学习目标**

- 解释 Lambda 表达式是什么、它解决了匿名内部类的哪些痛点，能把匿名内部类改写成 Lambda 和 方法引用。
- 说清 effectively final 规则的含义和原因，独立排查“从 lambda 表达式引用的本地变量必须是最终 变量”这一编译错误。
- 识别 `Predicate` 、 `Function` 、 `Consumer` 、 `Supplier` 、 `BiFunction` 、 `UnaryOperator` 、 `BinaryOperator` 等常用函数式接口，并用 `and` 、 `negate` 、 `andThen` 、 `compose` 组合业务规则。
- 区分四种方法引用，写出与之等价的 Lambda，并解释“绑定对象提前求值”带来的空指针风险。
- 描述 Stream“数据源 → 中间操作 → 终端操作”的管道模型，用 `peek` 验证惰性求值、短路和逐元

素处理。

- 使用 `toMap` （合并函数）、 `groupingBy` （下游收集器）、 `partitioningBy` 、 `joining` 完成

Entity→DTO 转换、分组统计、去重与 Top N，并用 `reduce` 正确汇总 BigDecimal 金额。

- 排查 toMap 重复键、流被重复使用、排序字段为 null、 `Stream.toList()` 结果不可修改、在 `map` 中修改外部状态等典型错误。
- 判断什么情况下不该使用 Stream，说明为什么在 Web 后端中要慎用 `parallelStream` 。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 8 章的接口、匿名内部类、枚举与 record（本章从 8.10.2 节“通往 Lambda 的桥”

接着讲）；第 9 章的 List、Set、Map， `Comparator` 链式排序， `merge` 、 `computeIfAbsent` 与不可 变集合；第 10 章的泛型与通配符；第 11 章的受检异常与非受检异常；第 6 章的 BigDecimal。

- **本章解决的问题**：后端代码每天都在“处理一组数据”：把数据库查出的实体转换成返回给前端的 DTO、按状态统计订单、找出销量前几名、去重、把订单明细按订单分组。本章教你用 Lambda 把 “行为”当作参数传递，用 Stream 以声明式的方式写出这些数据处理，并理解它背后的执行机制与 适用边界。
- **后续应用**：第 13 章 Optional 的 `map` 、 `flatMap` 、 `filter` 与 Stream 一脉相承；第 16 章的线程池

任务和 `CompletableFuture` 回调全部接收函数式接口，并会讲到 ForkJoinPool；第 32 章分层架构 中的 Entity→DTO 转换；第 24、38 章解决 N+1 查询时“按 id 分组再组装”；第 40 章 Spring Security 6 用 Lambda DSL 写安全配置；第 49 章 Mockito 用 `argThat(x -> ...)` 匹配参数。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 12.1 从匿名内部类到 Lambda MUST KNOW

## 12.1.1 准备：本章贯穿示例的数据

### 本章的所有例子都处理同一组 MiniMall 数据：8 个商品、4 个用户下的 9 个订单、16 条订单明细。字段与 全书统一的 products 、 orders 、 order\_items 表一致（只取了本章用得到的列），金额用 BigDecimal ，ID 用 Long ，时间用 UTC 的 LocalDateTime 。先把下面 6 个源文件放进同一个目录：

**本章公共数据（6 个源文件，放在同一目录）** **Java**

_// ===== ProductStatus.java =====_ _/\*\* 商品状态 \*/_

public enum ProductStatus { ON\_SALE, OFF\_SALE }

_// ===== OrderStatus.java =====_ _/\*\* 订单状态（第 8 章） \*/_

public enum OrderStatus { PENDING\_PAYMENT, PAID, SHIPPED, COMPLETED, CANCELLED, REFUNDED;

 _/\*\* 计入销售额的状态：已支付、已发货、已完成 \*/_ public boolean countsAsSales() {

 return this == PAID \|\| this == SHIPPED \|\| this == COMPLETED; }

}

_// ===== Product.java =====_ import java.math.BigDecimal;

_/\*\* 商品：products 表的部分列 \*/_ public record Product(Long id, Long categoryId, String name, BigDecimal price, int stock, ProductStatus status) { }

_// ===== Order.java =====_ import java.math.BigDecimal;

import java.time.LocalDateTime;

_/\*\* 订单：orders 表的部分列；paidAt 为 null 表示从未支付 \*/_ public record Order(Long id, String orderNo, Long userId, BigDecimal totalAmount, OrderStatus status, LocalDateTime createdAt, LocalDateTime paidAt) { }

_// ===== OrderItem.java =====_ import java.math.BigDecimal;

_/\*\* 订单明细：order\_items 表；productName、unitPrice 是下单时的快照 \*/_ public record OrderItem(Long id, Long orderId, Long productId, String productName, BigDecimal unitPrice, int quantity) { public BigDecimal subtotal() {

 return unitPrice.multiply(BigDecimal.valueOf(quantity)); }

}

_// ===== MallData.java =====_ import java.math.BigDecimal;

import java.time.LocalDateTime; import java.util.List;

import java.util.Map;

_/\*\* 本章贯穿示例的内存数据，相当于从 MySQL 查询出的结果 \*/_ public final class MallData {

| Java 后端开发完整自学教材 · 第一卷（中） |  | 第 12 章 Lambda、函数式接口与 Stream API |
| --- | --- | --- |
| private MallData() { } |  |  |
| public static List\<Product\>  | products() { |  |

 return List.of( product(1, 10, "机械键盘", "299.00", 120, "ON\_SALE"), product(2, 10, "无线鼠标", "99.00", 300, "ON\_SALE"), product(3, 11, "27 寸显示器", "1299.00", 15, "ON\_SALE"), product(4, 12, "降噪耳机", "899.00", 0, "ON\_SALE"), product(5, 13, "Java 核心技术", "149.00", 60, "ON\_SALE"), product(6, 10, "USB-C 扩展坞", "199.00", 80, "OFF\_SALE"), product(7, 13, "MySQL 必知必会", "59.00", 200, "ON\_SALE"), product(8, 11, "显示器支架", "159.00", 40, "ON\_SALE")); }

 public static List\<Order\> orders() { return List.of(

 order(1, "20260301083015123482913", 1001, "497.00", "PAID", "2026-03-01T08:30:15.123", "2026-03-01T08:31:02"), order(2, "20260301091240456105827", 1002, "1458.00", "COMPLETED", "2026-03-01T09:12:40.456", "2026-03-01T09:15:00"), order(3, "20260301130509789730164", 1001, "899.00", "CANCELLED", "2026-03-01T13:05:09.789", null),

 order(4, "20260302022033010264905", 1003, "357.00", "SHIPPED", "2026-03-02T02:20:33.010", "2026-03-02T02:22:10"), order(5, "20260302104500250918372", 1002, "99.00", "PENDING\_PAYMENT", "2026-03-02T10:45:00.250", null),

 order(6, "20260302163012888047216", 1004, "697.00", "PAID", "2026-03-02T16:30:12.888", "2026-03-02T16:31:40"), order(7, "20260303010845300553810", 1003, "1598.00", "COMPLETED", "2026-03-03T01:08:45.300", "2026-03-03T01:10:00"), order(8, "20260303064020600386472", 1001, "318.00", "REFUNDED", "2026-03-03T06:40:20.600", "2026-03-03T06:41:00"), order(9, "20260303111111111629051", 1004, "524.00", "PAID", "2026-03-03T11:11:11.111", "2026-03-03T11:12:30")); }

 public static List\<OrderItem\> orderItems() { return List.of(

 item(1, 1, 1, "机械键盘", "299.00", 1), item(2, 1, 2, "无线鼠标", "99.00", 2), item(3, 2, 3, "27 寸显示器", "1299.00", 1),

 item(4, 2, 8, "显示器支架", "159.00", 1), item(5, 3, 4, "降噪耳机", "899.00", 1),

 item(6, 4, 5, "Java 核心技术", "149.00", 2), item(7, 4, 7, "MySQL 必知必会", "59.00", 1), item(8, 5, 2, "无线鼠标", "99.00", 1),

 item(9, 6, 1, "机械键盘", "299.00", 2), item(10, 6, 2, "无线鼠标", "99.00", 1), item(11, 7, 3, "27 寸显示器", "1299.00", 1), item(12, 7, 1, "机械键盘", "299.00", 1),

 item(13, 8, 8, "显示器支架", "159.00", 2), item(14, 9, 5, "Java 核心技术", "149.00", 1), item(15, 9, 7, "MySQL 必知必会", "59.00", 3), item(16, 9, 2, "无线鼠标", "99.00", 2));

 }

 _/\*\* 模拟 product\_tags 关联表的查询结果：商品 id → 标签列表 \*/_ public static Map\<Long, List\<String\>\> productTags() {

 return Map.of( 1L, List.of("外设", "热销", "办公"), 2L, List.of("外设", "办公", "热销"), 3L, List.of("显示", "办公"), 4L, List.of("音频", "新品"), 5L, List.of("图书", "编程"), 6L, List.of("外设"), 7L, List.of("图书", "编程", "热销"), 8L, List.of("显示", "办公"));

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

 }

 _// 数据库中的状态是字符串，映射成枚举用的正是 valueOf（第 8 章）_ private static Product product(long id, long categoryId, String name, String price, int stock, String status) {

 return new Product(id, categoryId, name, new BigDecimal(price), stock, ProductStatus.valueOf(status));

 }

 private static Order order(long id, String orderNo, long userId, String total, String status, String createdAt, String paidAt) {

 return new Order(id, orderNo, userId, new BigDecimal(total), OrderStatus.valueOf(status), LocalDateTime.parse(createdAt),

 paidAt == null ? null : LocalDateTime.parse(paidAt)); }

 private static OrderItem item(long id, long orderId, long productId, String name, String unitPrice, int quantity) {

 return new OrderItem(id, orderId, productId, name, new BigDecimal(unitPrice), quantity);

 } }

### 这组数据刻意埋了几个“后面会用到”的特点：降噪耳机在售但库存为 0；USB-C 扩展坞已下架；订单 3、5

从未支付， paidAt 为 null ；订单号是“UTC 毫秒时间 + 6 位随机数”的 23 位格式（全书约定）。 products() 等方法返回的都是 List.of 创建的不可变列表，任何示例都改不坏它。 本章的每个示例都是一个带 main 方法的独立类，和上面 6 个文件放在同一目录，用下面两条命令编译并运 行（以第一个示例为例）：

**Shell**

javac -encoding UTF-8 -d out \*.java java -cp out LambdaEvolutionDemo

### 重要说明 为什么用 record 表示实体

第 8 章 8.9.5 节说过，状态会变化的实体（ Order 、 Product ）在真实项目中应该写成普通类加封装。 本章用 record，是把它们当作“从数据库查出来的只读快照”，让示例更短。Stream 对两种写法的用 法完全相同，只是方法引用从 Product::price 变成 Product::getPrice 。另外，JDK 22 起（JEP 458）可以用 java LambdaEvolutionDemo.java 直接运行这种多文件程序，本书基线 JDK 21 仍需先用 javac 编译。

## 12.1.2 痛点：每多一个筛选条件，就多一个方法

### 商品列表页要支持“只看在售”“只看 200 元以下”“只看售罄”……按第 9 章的写法，每个需求一个方

### 法：

**Java**

static List\<Product\> findOnSale(List\<Product\> products) { List\<Product\> result = new ArrayList\<\>();

 for (Product p : products) { if (p.status() == ProductStatus.ON\_SALE) { _// 只有这一行不同_

 result.add(p); }

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

 } return result;

} _// findCheaperThan(products, limit)、findSoldOut(products) 与上面逐行相同，_ _// 只是 if 里换成 p.price().compareTo(limit) \< 0、p.stock() == 0_

几个方法 90% 的代码一模一样，变化的只有 if 里的条件。条件再多几个，就是一堆复制粘贴；哪天要给 “遍历”这部分加上日志或分页，每个方法都得改一遍。 问题的本质是：**变化的部分不是数据，而是一段“行为”（判断规则）**。如果能把行为当作参数传进方法，遍 历逻辑就只需要写一次。这种思路叫行为参数化（Behavior Parameterization）。

## 12.1.3 把行为抽象成接口：实现类与匿名内部类

### Java 8 之前，传递行为的唯一办法是第 8 章学过的“接口 + 实现类”：定义一个只有一个抽象方法的接口， 调用方传入它的实现。

**LambdaEvolutionDemo.java** **Java**

import java.math.BigDecimal; import java.util.ArrayList;

import java.util.List;

public class LambdaEvolutionDemo {

 _/\*\* 把“筛选条件”抽象成一个接口：只有一个抽象方法 \*/_ interface ProductFilter {

 boolean matches(Product product); }

 _/\*\* 通用的筛选方法：怎样遍历是固定的，筛选什么由调用方传进来 \*/_ static List\<Product\> filter(List\<Product\> products, ProductFilter filter) { List\<Product\> result = new ArrayList\<\>();

 for (Product p : products) { if (filter.matches(p)) {

 result.add(p); }

 } return result;

 }

| _/\*\* 写法一：专门写一个实现类_ |  |  _\*/_ |  |
| --- | --- | --- | --- |
| static class OnSaleFilter |  | implements | ProductFilter { |
| @Override |  |  |  |
| public boolean | matches | (Product product) { |  |

 return product.status() == ProductStatus.ON\_SALE; }

 }

 public static void main(String\[\] args) { List\<Product\> products = MallData.products(); BigDecimal limit = new BigDecimal("200");

 print("实现类：在售", filter(products, new OnSaleFilter()));

 _// 写法二：匿名内部类，当场定义并创建实现类对象_ print("匿名类：低于 200 元", filter(products, new ProductFilter() { @Override

 public boolean matches(Product product) {

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API `return product.price().compareTo(limit) < 0`;

```
            }        }));
```

 ` //  `_写法三：_`Lambda`_，只写“参数_`  ->  `_判断逻辑”_ `         print("Lambda `：低于`  200  `元"`, filter(products, p -> p.price().compareTo(limit) < 0));` `         print("Lambda `：已售罄"`, filter(products, p -> p.stock() == 0));`

```
    }
    static void print(String label, List<Product> list) {
        List<String> names = new ArrayList<>();        for (Product p : list) {
            names.add(p.name());        }
        System.out.println(label + " -> " + names);    }
}
```

运行结果：

实现类：在售`  -> [ `机械键盘, 无线鼠标` , 27  `寸显示器, 降噪耳机` , Java  `核心技术` , MySQL  `必知必会, 显示器支架\] 匿名类：低于`  200  `元`  -> [ `无线鼠标` , Java  `核心技术` , USB-C  `扩展坞` , MySQL  `必知必会, 显示器支架\] `Lambda`：低于`  200  `元`  -> [ `无线鼠标` , Java  `核心技术` , USB-C  `扩展坞` , MySQL  `必知必会, 显示器支架\] `Lambda`：已售罄`  -> [ `降噪耳机\]

三种写法的效果完全相同，区别在于“为了表达一个判断条件，要写多少无关的代码”：

- **实现类**：要起一个类名、写 `implements` 、写 `@Override` 和方法签名，真正有用的只有 `return` 那一行。 条件只用一次时，专门建一个类很不划算。
- **匿名内部类**：省掉了类名，但 `new ProductFilter() { @Override public boolean matches(Product` `product) { ... } }` 这层“包装纸”仍然占了 5 行。
- **Lambda**： `p -> p.price().compareTo(limit) < 0` ，只剩下参数和判断逻辑。

### 12.1.4 Lambda：只留下真正有用的部分

编译器为什么允许删掉那么多代码？因为被删掉的部分它都能推断出来： `filter` 方法的第二个参数类型是 `ProductFilter` ，这个接口只有一个抽象方法 `boolean matches(Product)` ，所以传进来的这段代码一定是在 实现它，参数一定是 `Product` ，返回值一定是 `boolean` 。

**实现类** 去类名 **匿名内部类** 去签名 **Lambda** 仅转调 **方法引用**

类名 + 方法签名 + 方法体 new 接口() { 方法 } p -\> 判断逻辑 Product::name（12.4 节）

图中最后一步的“仅转调”是指：Lambda 的函数体只是把参数交给一个已有的方法，这时还能进一步简写 成方法引用。

**Lambda 表达式（Lambda Expression）** 是一个匿名函数：它没有名字，只有参数列表、箭头 `->` 和函数 体，却可以像普通的值一样赋给变量、作为参数传递、作为返回值返回。它的名字来自数学家 Alonzo Church 提出的 λ 演算（Lambda Calculus）。

**通俗理解** **Lambda 就像点餐时写的备注** 点外卖时你会在备注里写“少辣、不要香菜”。备注本身不是菜，而是一条“做菜时要遵守的规则”： 你写下它，交给后厨，后厨在做菜的那一刻才按它执行。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### `filter` 方法就是后厨：“把所有商品过一遍”这套固定流程归它管；Lambda 就是你递过去的备注： “价格低于 200 的留下”。回到准确的说法：Lambda 是一段可以传递、稍后再执行的代码，它的类型 是某个只有一个抽象方法的接口，调用这个方法时才真正执行 Lambda 的函数体。

## 12.1.5 Lambda 与匿名内部类的区别

### Lambda 并不只是匿名内部类的“语法糖”，两者有几处本质区别。先看 `this` 的含义：

`ThisDemo.java` **Java**

`public` `class` `ThisDemo` { `private` `final` ` String name = "ThisDemo  `实例";

```
    void run() {
        Runnable anonymous = new Runnable() {
```

 `@Override` `public` `void` ` run() {    `` //  `_这里的_`  this  `_是匿名类自己的对象_

`                 System.out.println( `"匿名内部类：` this  `的类型`  = " ` + `this.getClass().getName());` }

`         }; ` ` Runnable lambda = () ->    `` // Lambda  `_没有自己的_`  this `_，用的是外层_`  run()  `_的_`  this ` `                 System.out.println("Lambda `：`this.name = "` + `this.name);`

```
        anonymous.run();        lambda.run();
```

`         System.out.println("Lambda  `对象的运行时类`  = " + lambda.getClass().getName()); ` }

```
    public static void main(String[] args) {        new ThisDemo().run();
    }}
```

### 运行结果（最后一行的十六进制数字每次运行都可能不同）：

匿名内部类：` this  `的类型`  = ThisDemo$1 ` `Lambda`：` this.name = ThisDemo  `实例

` Lambda  `对象的运行时类`  = ThisDemo$$Lambda/0x0000020b4e000c40 `

### 匿名内部类是一个真正的类，它的对象有自己的 `this` ；Lambda 不引入新的作用域，函数体里的 `this` 就是

### 外层方法的 `this` 。完整对比如下：

| **对比项** | **匿名内部类** | **Lambda** |
| --- | --- | --- |
| 能实现什么 | 任何接口或抽象类，抽象方法可以有多个 | 只能是函数式接口（只有一个抽象方法） |
| `this` 指向 | 匿名类对象自己 | 外层对象，与外层代码一致 |
| 能否有字段 | 能，可以保存自己的状态 | 不能，只是一段函数体 |
| 编译产物 | 单独的 `ThisDemo$1.class` | 外部类中的一个私有方法，实现类在运行时生成 |
| 典型用途 | 需要多个方法或自身状态的回调 | 一次性的判断、转换、回调 |

### 所以，接口有多个抽象方法、或者需要在回调对象里保存状态时，仍然只能用匿名内部类（或者普通的实现 类）。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

**深入原理** **Lambda 在底层是怎样实现的？** **ADVANCED** 编译 `ThisDemo` 后，目录里只有 `ThisDemo.class` 和 `ThisDemo$1.class` ，没有 Lambda 对应的类文 件。用 `javap -p ThisDemo` 能看到编译器多生成了一个私有方法 `private void lambda$run$0();` ， Lambda 的函数体就被放在这里。再用 `javap -c -p ThisDemo` 看 `run()` 的字节码开头：

```
  void run();    Code:
       0: new           #15                 // class ThisDemo$1       3: dup
       4: aload_0
       5: invokespecial #17                 // Method ThisDemo$1."<init>":(LThisDemo;)V       8: astore_1
       9: aload_0
      10: invokedynamic #20,  0             // InvokeDynamic #0:run:(LThisDemo;)Ljava/lang/Runnable;      15: astore_2
```

匿名内部类用 `new` 创建一个早已编译好的类的对象；Lambda 用的则是 `invokedynamic` 指令。它第一 次执行时，JVM 调用引导方法 `LambdaMetafactory.metafactory` ，在运行时生成一个实现 `Runnable` 的 隐藏类（Hidden Class，JDK 15 引入），这个类的 `run()` 只是转调 `lambda$run$0` 。之后再执行到这 里，直接复用已经链接好的结果。第 6 章讲过的字符串拼接 `makeConcatWithConstants` 用的也是 `invokedynamic` 。

这样设计的好处是：不会为每个 Lambda 生成一个类文件，类加载开销更小；生成策略由 JVM 决定， 未来可以继续优化。一个可观察的细节是：在 HotSpot 中，不捕获任何变量的 Lambda 每次求值通常 得到同一个对象，捕获了变量的 Lambda 每次求值都创建新对象（12.2.3 节讲“捕获”）。程序逻辑不 应该依赖这一点。

| **12.2 Lambda 语法与变量捕获**  |  | **MUST KNOW** |
| --- | --- | --- |
| **12.2.1 语法规则** | **12.2.1 语法规则** | **12.2.1 语法规则** |
| Lambda 的完整形式是 (参数列表` ) -> {  `函数体 } |  | ，很多部分在不引起歧义时可以省略： |

| **形式** | **示例** | **规则** |
| --- | --- | --- |
| 没有参数 | `() -> MallData.products()` | 括号不能省 |
| 一个参数 | `p -> p.stock() > 0` | 可以省略括号 |
| 多个参数 | `(price, qty) -> price.multiply(...)` | 括号不能省 |
| 显式类型 | `(Product p) -> p.name()` | 要写就全部参数都写 |
| `var` 参数（Java 11） | `(var a, var b) -> a.add(b)` | 便于给参数加注解 |
| 代码块体 | `p -> { log(p); return p.stock() > 0; }` | 有返回值时必须写 `return` |

函数体有两种：

- **表达式体**：箭头右边是一个表达式，它的值就是返回值，不写 `return` ，也不写分号和花括号。
- **代码块体**：用花括号包起来的若干语句，和普通方法体一样，需要返回值时显式 `return` 。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### Lambda 的参数和函数体里声明的变量，与外层方法的局部变量处在同一个作用域，不能重名：

DupName.java:5: 错误: 已在方法 main(String\[\])中定义了变量 p Predicate\<String\> isPeripheral = p -\> p.equals("外设");

 ^ 1 个错误

### 英文环境下的信息是 variable p is already defined in method main(String\[\]) 。匿名内部类则不同，它的 方法参数可以遮蔽外层变量，这又是两者“作用域不同”的一个体现。

## 12.2.2 目标类型：Lambda 自己没有类型

### 同一段 p -\> p.stock() \> 0 ，赋给 ProductFilter 时它就是 ProductFilter ，赋给 JDK 的

### Predicate\<Product\> 时它就是 Predicate\<Product\> 。Lambda 的类型由它所在的上下文决定，这个“期望 的类型”叫目标类型（Target Type）。赋值语句的左边、方法的参数类型、 return 语句所在方法的返回类 型，都可以提供目标类型。

### 反过来，没有目标类型时编译器无从推断：

VarLambda.java:3: 错误: 无法推断本地变量 isEmpty 的类型 var isEmpty = s -\> s.isEmpty();

 ^ (lambda 表达式需要显式目标类型)

1 个错误

### 英文信息为 cannot infer type for local variable isEmpty 、 (lambda expression needs an explicit

### target-type) 。第 4 章介绍的 var 要根据右边推断类型，而 Lambda 恰恰需要根据左边推断类型，两者凑 在一起就“互相等待”。

## 12.2.3 变量捕获与 effectively final

### LambdaEvolutionDemo 中的 p -\> p.price().compareTo(limit) \< 0 用到了外层方法的局部变量 limit 。

### Lambda 使用外层局部变量，叫作变量捕获（Variable Capture）。Java 对捕获有一条硬性规定：被捕获的 局部变量必须是 final 或 effectively final（事实上的最终变量），也就是虽然没写 final ，但初始化之后 从未被重新赋值。

### 初学者最常撞上这条规则的场景，是想在 Lambda 里“顺便累加一下”：

**CaptureErrorDemo.java** **Java**

import java.math.BigDecimal;

public class CaptureErrorDemo { public static void main(String\[\] args) {

 BigDecimal total = BigDecimal.ZERO; MallData.orders().forEach(o -\> total = total.add(o.totalAmount()));

 System.out.println("订单总额：" + total); }

}

### 编译结果：

CaptureErrorDemo.java:6: 错误: 从lambda 表达式引用的本地变量必须是最终变量或实际上的最终变量 MallData.orders().forEach(o -\> total = total.add(o.totalAmount()));

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API ^

` CaptureErrorDemo.java:6:  `错误: 从` lambda  `表达式引用的本地变量必须是最终变量或实际上的最终变量 `         MallData.orders().forEach(o -> total = total.add(o.totalAmount())); `

 ^ ` 2  `个错误

英文环境下的信息是 `local variables referenced from a lambda expression must be final or` `effectively final` ，搜索资料时用这句话最准确。两个箭头分别指向读取和赋值 `total` 的位置。 **为什么要有这条规定？** 局部变量存放在方法的栈帧里（第 5 章），方法返回后栈帧就被销毁；而 Lambda 对 象可能活得比方法更久：它可能被存进集合，稍后才执行，甚至交给另一个线程执行（第 16 章）。所以 Lambda 捕获的其实是变量值的一份**拷贝**。如果允许之后修改原变量，拷贝和原变量就会不一致；如果改成 共享同一份存储，多个线程同时读写又会产生数据竞争。Java 的选择是直接禁止修改，让“拷贝”和“原 值”永远相等。

字段不受这条限制：Lambda 里可以读写 `this.count` 或静态变量。实例字段通过 `this` 访问，Lambda 捕 获的是 `this` 引用（引用本身不会变），字段存放在堆上；静态变量属于类，根本不需要捕获。但这正是线程 安全问题的来源，12.10 节会看到它在并行流中造成的后果。

那么正确的累加写法是什么？不要在 Lambda 里修改外部变量，而是让 Stream 把结果“算出来”交给你 （12.8 节详细讲解）：

**Java**

```
BigDecimal total = MallData.orders().stream()        .map(Order::totalAmount)
        .reduce(BigDecimal.ZERO, BigDecimal::add);
```

或者干脆用普通的增强 for 循环，循环里可以随意修改局部变量。

**常见错误** **用数组或 AtomicInteger“绕过”effectively final** 错误写法：

**Java**

` int[] count = {0};                                           `` //  `_引用不变，内容可变_ ` MallData.orders().forEach(o -> count[0]++);                   `` //  `_编译通过了_

`AtomicInteger counter = new` `AtomicInteger();` ` MallData.orders().forEach(o -> counter.incrementAndGet());   `` //  `_也编译通过了_

后果：数组引用确实没变，编译器无话可说，但你绕开的恰恰是这条规则想保护的东西。顺序执行时结 果正确，一旦改成并行流或者把 Lambda 交给线程池，数组写法会丢失更新； `AtomicInteger` 虽然线程 安全，却让代码变成“边遍历边改外部状态”，读者很难看出结果从哪里来。

正确写法：让计算直接产出结果， `long count = MallData.orders().stream().count();` ；求和用 `sum()` 或 `reduce` ；确实需要逐个修改状态时，老老实实写循环。

**调试训练** **循环里创建的通知任务编译不过** **现象（Symptom）**：要分 3 批发送订单通知，开发者在 `for` 循环里为每一批创建一个任务，结果编译 失败。

**错误信息（Error Message）**：

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API ` LoopCaptureDemo.java:8:  `错误: 从` lambda  `表达式引用的本地变量必须是最终变量或实际上的最终变量 `             tasks.add(() -> System.out.println(" `发送第`  " + i + "  `批通知`"));`

 ^ ` 1  `个错误

有 bug 的代码（Broken Code）：

`LoopCaptureDemo.java`**（节选，第**`  6 `**～**` 10  `**行）** **Java** `List<Runnable> tasks = new` `ArrayList<>();`

`for` (`int i = 1; i <= 3; i++) {` `     tasks.add(() -> System.out.println( `"发送第 "`  + i +  `" 批通知"`));`

} ` tasks.forEach(Runnable::run);               `` //  `_依次执行_`  3  `_个任务_

**可能原因（Possible Causes）**：1. Lambda 捕获的变量在别处被修改了；2. 捕获的是循环变量；3. 变 量在 Lambda 之后又被赋值。

**排查过程（Investigation）**：1. 箭头指向 `i` ，说明问题出在对 `i` 的捕获上；2. 在整个方法里查找对 `i` 的赋值，发现 `for` 语句的 `i++` 每轮都在修改它， `i` 不是 effectively final；3. 设想如果允许编译： 三个任务真正执行时循环早已结束，它们该打印 1、2、3 还是同一个 4？这种歧义正是规则要消除的。 **根本原因（Root Cause）**：传统 `for` 循环的循环变量只有一个，每轮都被 `i++` 修改，不满足 effectively final。

**修复（Fix）**：每轮循环声明一个新的局部变量，它在本轮中只赋值一次：

**Java**

`for` (`int i = 1; i <= 3; i++) {` ` int batch = i;                     `` //  `_每轮都是一个新变量，赋值后不再改变_

`     tasks.add(() -> System.out.println( `"发送第 "`  + batch +  `" 批通知"`));` }

`for (Long userId : List.of(1001L`, ` 1002L)) {    `` //  `_增强_`  for  `_的循环变量每轮都是新的_ `     tasks.add(() -> System.out.println( `"通知用户 "`  + userId)); `

```
}
```

修复后运行：

发送第`  1  `批通知 发送第`  2  `批通知

发送第`  3  `批通知 通知用户`  1001 `

通知用户`  1002 `

**预防（Prevention）**：需要在 Lambda 中使用的值，先用一个只赋值一次的局部变量“定格”下来。 增强 for 循环每轮都会声明一个新的循环变量，可以直接捕获。

### 12.3 函数式接口 MUST KNOW

### 12.3.1 什么是函数式接口

**函数式接口（Functional Interface）** 是只有一个抽象方法的接口，也叫 SAM 接口（Single Abstract Method）。只有函数式接口才能作为 Lambda 的目标类型，因为编译器必须确定 Lambda 实现的是哪一个 方法。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 判断时要注意三点：

1. default 方法和 static 方法有方法体，不算抽象方法，可以有任意多个。
2. 与 Object 的 public 方法签名相同的抽象方法不计入。 Comparator 里声明了 boolean equals(Object

### obj) ，但它仍然是函数式接口，因为任何实现类都从 Object 继承了 equals 。

3. 接口继承来的抽象方法也要算上。

### @FunctionalInterface 注解用来让编译器帮你检查。它不是必需的，没有它，满足条件的接口照样能用 Lambda；但加上之后，一旦有人给接口多加了一个抽象方法，编译立刻失败：

**DiscountPolicy.java** **Java**

import java.math.BigDecimal;

@FunctionalInterface public interface DiscountPolicy {

 BigDecimal apply(BigDecimal amount);

 String name(); _// 新增了第二个抽象方法_ }

DiscountPolicy.java:3: 错误: 意外的 @FunctionalInterface 批注 @FunctionalInterface

^ DiscountPolicy 不是函数接口

 在 接口 DiscountPolicy 中找到多个非覆盖抽象方法 1 个错误

### 英文信息为 Unexpected @FunctionalInterface annotation 、 multiple non-overriding abstract methods found in interface DiscountPolicy 。没有这个注解时，错误会推迟到“某处用 Lambda 实现它”时才出 现，而且出现在使用者的代码里，排查起来更绕。

### 12.3.2 JDK 内置的常用函数式接口

### 如果每个场景都自己定义接口，项目里会充斥着 ProductFilter 、 OrderFilter 、 UserFilter 。JDK 8 在 java.util.function 包中预置了 43 个通用的函数式接口，最常用的是下面 7 个：

| **接口** | **抽象方法** | **含义** | **后端中的典型用法** |
| --- | --- | --- | --- |
| Predicate\<T\> | boolean test(T t) | 判断 | 过滤商品、校验条件 |
| Function\<T, R\> | R apply(T t) | 转换 | Entity → DTO、取字段 |
| Consumer\<T\> | void accept(T t) | 消费 | 打印、发通知、写日志 |
| Supplier\<T\> | T get() | 提供 | 延迟创建对象、默认值 |
| BiFunction\<T, U, R\> | R apply(T t, U u) | 两个参数的转换 | 单价 × 数量 |
| UnaryOperator\<T\> | T apply(T t) | 参数与结果同类型 | 脱敏、规范化字符串 |
| BinaryOperator\<T\> | T apply(T t1, T t2) | 两个同类型合成一个 | 金额相加、取较大值 |

### 此外还有三类“家族成员”，看到名字就能猜出用途：

### 两个参数的版本： BiPredicate\<T, U\> 、 BiConsumer\<T, U\> ，例如 Map.forEach((k, v) -\> ...) 接收的 就是 BiConsumer 。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

- **基本类型特化版本**： IntPredicate 、 ToIntFunction\<T\> 、 IntFunction\<R\> 、 LongSupplier 等，参数或返 回值是 int 、 long 、 double ，避免自动装箱（第 6 章）。
- **更早就有的函数式接口**： Runnable （无参数无返回值）、 Callable\<V\> （有返回值、可以抛出受检异常，

### 第 16 章）、 Comparator\<T\> （第 9 章）。

### 下面的程序把 7 个接口各用一次：

**FunctionalInterfacesDemo.java** **Java**

import java.math.BigDecimal; import java.math.RoundingMode;

import java.util.List; import java.util.function.BiFunction;

import java.util.function.BinaryOperator; import java.util.function.Consumer;

import java.util.function.Function; import java.util.function.Predicate;

import java.util.function.Supplier; import java.util.function.UnaryOperator;

public class FunctionalInterfacesDemo { public static void main(String\[\] args) {

 Supplier\<List\<Product\>\> loader = () -\> MallData.products(); _// 提供数据_ Predicate\<Product\> onSale = p -\> p.status() == ProductStatus.ON\_SALE; _// 判断_ Predicate\<Product\> inStock = p -\> p.stock() \> 0;

 Function\<Product, String\> toLabel = p -\> p.name() + " ¥" + p.price(); _// 转换_ Consumer\<String\> printer = s -\> System.out.println(" " + s); _// 消费_ BiFunction\<BigDecimal, Integer, BigDecimal\> subtotal =

 (price, quantity) -\> price.multiply(BigDecimal.valueOf(quantity)); UnaryOperator\<String\> maskPhone =

 phone -\> phone.substring(0, 3) + "\*\*\*\*" + phone.substring(7); BinaryOperator\<BigDecimal\> add = (a, b) -\> a.add(b);

 System.out.println("可以购买的商品："); Predicate\<Product\> canBuy = onSale.and(inStock); _// 组合条件_ for (Product p : loader.get()) {

 if (canBuy.test(p)) { printer.accept(toLabel.apply(p));

 } }

 Product headphones = loader.get().get(3); _// 在售但无库存_ System.out.println(headphones.name() + " 不能购买？"

 + canBuy.negate().test(headphones));

 BigDecimal keyboards = subtotal.apply(new BigDecimal("299.00"), 3); System.out.println("3 个键盘小计：" + keyboards);

 System.out.println("加 1 个鼠标：" + add.apply(keyboards, new BigDecimal("99.00"))); System.out.println("手机号脱敏：" + maskPhone.apply("13812345678"));

 _// 价格规则的组合：顺序不同，结果不同_ Function\<BigDecimal, BigDecimal\> off10 = a -\> a.multiply(new BigDecimal("0.9")); Function\<BigDecimal, BigDecimal\> minus20 = a -\> a.subtract(new BigDecimal("20")); Function\<BigDecimal, BigDecimal\> round = a -\> a.setScale(2, RoundingMode.HALF\_UP); BigDecimal amount = new BigDecimal("300.00");

 System.out.println("先九折再减 20：" + off10.andThen(minus20).andThen(round) .apply(amount));

 System.out.println("先减 20 再九折：" + off10.compose(minus20).andThen(round) .apply(amount));

 } }

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

运行结果：

可以购买的商品： 机械键盘`  ¥299.00 `

 无线鼠标`  ¥99.00 ` `   27  `寸显示器`  ¥1299.00 `

`   Java  `核心技术`  ¥149.00 ` `   MySQL  `必知必会`  ¥59.00 `

 显示器支架`  ¥159.00 ` 降噪耳机 不能购买？`true`

` 3  `个键盘小计：`897.00` 加`  1  `个鼠标：`996.00`

手机号脱敏：`138****5678` 先九折再减`  20 `：`250.00`

先减`  20  `再九折：`252.00`

注意两件事。第一，**定义 Lambda 时什么都不会执行**， `loader` 、 `toLabel` 只是被“存”了起来，直到调用 `get()` 、 `apply()` 的那一刻函数体才运行，这为 12.5 节的惰性求值埋下伏笔。第二，调用时用的是接口里的 方法名： `Predicate` 用 `test` ， `Function` 用 `apply` ， `Consumer` 用 `accept` ， `Supplier` 用 `get` ，不要写成 `loader()` 这种“函数调用”的样子，Java 中并没有独立的函数类型。

### 12.3.3 组合：and、or、negate 与 andThen、compose

这些接口还提供了 `default` 方法，可以把小规则拼成大规则，而不必写一个越来越长的 Lambda：

| **方法** | **所属接口** | **效果** |
| --- | --- | --- |
| `a.and(b)` / `a.or(b)` | `Predicate` | 两个条件都满足 / 满足任意一个，短路求值 |
| `a.negate()` | `Predicate` | 取反 |
| `Predicate.not(a)` | `Predicate` （Java 11） | 静态方法版的取反，常写 `filter(Predicate.not(String::isBlank))` |
| `f.andThen(g)` | `Function` 、 `Consumer` | 先执行 f，再把结果交给 g |
| `f.compose(g)` | `Function` | 先执行 g，再把结果交给 f |
| `Function.identity()` | `Function` | 原样返回参数，等价于 `x -> x` |

`andThen` 和 `compose` 的区别只在顺序， `FunctionalInterfacesDemo` 的最后两行把它暴露得很清楚：同一个

300 元，“先九折再减 20”得 250.00，“先减 20 再九折”得 252.00。真实的计价引擎里，“折扣与满减 谁先谁后”是要写进需求文档的业务规则，用组合函数表达，顺序就一目了然。

### 12.3.4 真实后端例子：用 Predicate 组合动态查询条件

| 商品搜索页上有关键词、分类、最低价、最高价四个可选条件，用户填了哪个就按哪个过滤。用  | `Predicate` |
| --- | --- |
| 的组合可以把“查询条件对象”翻译成一个判断规则： |  |
| `ProductSearchDemo.java` | **Java** |

```
import java.math.BigDecimal;import java.util.List;
import java.util.function.Predicate;
```

`public` `class` `ProductSearchDemo` { ` /**  `_商品搜索条件：字段为_`  null  `_表示“不限_`” */`

```
    record ProductQuery(String keyword, Long categoryId, BigDecimal minPrice,
```

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

 BigDecimal maxPrice) { }

 _/\*\* 把查询条件翻译成一个组合好的 Predicate \*/_ static Predicate\<Product\> toPredicate(ProductQuery q) {

 Predicate\<Product\> predicate = p -\> p.status() == ProductStatus.ON\_SALE; if (q.keyword() != null && !q.keyword().isBlank()) {

 String keyword = q.keyword().strip().toLowerCase(); predicate = predicate.and(p -\> p.name().toLowerCase().contains(keyword)); }

 if (q.categoryId() != null) { predicate = predicate.and(p -\> p.categoryId().equals(q.categoryId())); }

 if (q.minPrice() != null) { predicate = predicate.and(p -\> p.price().compareTo(q.minPrice()) \>= 0); }

 if (q.maxPrice() != null) { predicate = predicate.and(p -\> p.price().compareTo(q.maxPrice()) \<= 0); }

 return predicate; }

 static List\<String\> search(List\<Product\> products, ProductQuery query) { _// 按条件过滤、只取名字、收集成列表（Stream 的写法，12.5 节详解）_ return products.stream().filter(toPredicate(query)).map(Product::name).toList(); }

 public static void main(String\[\] args) { List\<Product\> products = MallData.products();

 System.out.println(search(products, new ProductQuery(null, null, null, null))); System.out.println(search(products, new ProductQuery(" 显示 ", null, null, null))); System.out.println(search(products,

 new ProductQuery(null, 10L, null, new BigDecimal("200")))); System.out.println(search(products,

 new ProductQuery("java", 13L, new BigDecimal("100"), null))); }

}

### 运行结果：

\[机械键盘, 无线鼠标, 27 寸显示器, 降噪耳机, Java 核心技术, MySQL 必知必会, 显示器支架\] \[27 寸显示器, 显示器支架\]

\[无线鼠标\] \[Java 核心技术\]

### 逐段解读：

- ProductQuery 是全书统一使用的商品查询请求 DTO 的名字，这里用 record 写成嵌套类型；到了 Spring

### MVC 阶段，它会直接接收列表接口的查询参数。

- 起点是“只查在售商品”，之后每个非空条件都用 and 追加一条规则。 predicate = predicate.and(...) 每次都创建一个新的组合对象，原来的对象不会被修改， Predicate 本身是不可变 的。
- 关键词先 strip() 再转小写，存进局部变量 keyword 后再被 Lambda 捕获。 keyword 只赋值一次，满

### 足 effectively final；而 predicate 虽然被反复赋值，但它没有被任何 Lambda 捕获，所以没有问题。

- 第三个查询“分类 10、200 元以内”只剩无线鼠标：机械键盘 299 元超出上限，USB-C 扩展坞虽然 199 元但已下架。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

`search` 方法提前用了一行 Stream： `filter` 接收的参数类型正是 `Predicate<Product>` ，组合好的规则 直接交给它。现在能读懂“过滤、取名字、收集成列表”就够了，12.5 节起系统讲解。

**开发者思维** **动态条件应该在内存里过滤，还是交给数据库？**

`ProductSearchDemo` 先把全部商品查进内存，再用 `Predicate` 过滤。商品只有几十个时没问题；如果是 100 万个，每次搜索都要把 100 万行数据从 MySQL 传到 Java，内存和网络都会被压垮，而且根本没法 走索引。

真实项目里，这类可选条件应该翻译成 SQL 的 `WHERE` 子句，在数据库端过滤，并配合分页：第 38 章

会用 MyBatis 动态 SQL（ `<where>` 、 `<if>` ）实现同样的效果。内存中的 `Predicate` 组合更适合两类场 景：数据本来就在内存里（缓存、配置、一次请求内已经查出的几十条记录）；或者规则无法用 SQL 表 达（例如调用一段复杂的 Java 计价逻辑）。**先问数据在哪里、有多少，再决定在哪一层过滤。**

### 12.3.5 什么时候自定义函数式接口

**最佳实践** **优先使用 JDK 内置接口，必要时再自定义**

1. **默认用** `java.util.function` **里的接口**。所有 Java 开发者都认识 `Predicate<Order>` ，而看到 `OrderChecker` 还得点进去确认它是什么。JDK 的接口还自带 `and` 、 `andThen` 等组合方法。
2. **当名字本身能表达业务含义时，可以自定义**，例如计价模块里的 `DiscountPolicy` ： `BigDecimal`

`apply(BigDecimal amount)` 比 `UnaryOperator<BigDecimal>` 更能说明“这是一条折扣规则”，也方 便以后加上 `default` 方法。

3. **需要抛出受检异常时，通常只能自定义**。 `java.util.function` 中的接口都没有声明 `throws` ，

Lambda 里无法抛出受检异常（12.12 节）； `Callable` 虽然可以抛出，但它不接收参数。

4. 自定义的函数式接口一律加 `@FunctionalInterface` ，让编译器守住“只有一个抽象方法”。

### 12.4 方法引用 MUST KNOW

### 12.4.1 什么是方法引用

很多 Lambda 的函数体只做一件事：把参数原样交给一个已有的方法。比如 `p -> p.name()` 、 `s ->` `System.out.println(s)` 。这时可以写得更短： `Product::name` 、 `System.out::println` 。这种写法叫方法引用 （Method Reference），语法是“类名或对象 `::` 方法名”。

方法引用不是“调用”方法，而是“指向”方法： `Product::name` 这一行代码本身不会执行 `name()` ，它和

Lambda 一样，只是创建了一个函数式接口的实例，等接口方法被调用时才转调 `name()` 。所以方法引用同样 需要目标类型。

**通俗理解** **方法引用就像递上一张名片**

Lambda `p -> p.name()` 像一张手写便签：“拿到商品后，问它叫什么名字”。方法引用

`Product::name` 则是直接递上一张名片：“这件事找 `Product` 的 `name` 方法”。干活的还是同一个方 法，你只是省去了“把参数交过去”这句废话。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 准确地说：当 Lambda 的函数体只是用参数调用一个已经存在的方法，并且参数的顺序和个数正好对得 上时，编译器可以根据目标类型自动完成参数传递，你只需要指明是哪个方法。

## 12.4.2 四种形式

| **种类** | **语法** | **示例** | **等价的 Lambda** |
| --- | --- | --- | --- |
| 静态方法引用 | 类名::静态方法 | Long::valueOf | s -\> Long.valueOf(s) |
| 绑定对象的实例方法引用 | 对象::实例方法 | System.out::println | x -\> System.out.println(x) |
| 未绑定的实例方法引用 | 类名::实例方法 | Product::name | p -\> p.name() |
| 构造器引用 | 类名::new | BigDecimal::new | s -\> new BigDecimal(s) |

**MethodRefDemo.java** **Java**

import java.math.BigDecimal; import java.util.ArrayList;

import java.util.Comparator; import java.util.List;

import java.util.Map; import java.util.Objects;

import java.util.function.BinaryOperator; import java.util.function.Function;

import java.util.function.IntFunction; import java.util.function.Predicate;

import java.util.function.Supplier;

public class MethodRefDemo { public static void main(String\[\] args) {

 Map\<Long, Product\> cache = Map.of(1L, MallData.products().get(0));

 _// 1. 静态方法引用：类名::静态方法_ Function\<String, Long\> parseId = Long::valueOf; _// s -\> Long.valueOf(s)_ Predicate\<Object\> notNull = Objects::nonNull; _// o -\> Objects.nonNull(o)_ _// 2. 绑定对象的实例方法引用：对象::实例方法_

 Function\<Long, Product\> findById = cache::get; _// id -\> cache.get(id)_ Predicate\<String\> isHot = "热销"::equals; _// s -\> "热销".equals(s)_ _// 3. 未绑定的实例方法引用：类名::实例方法，第一个参数充当调用者_ Function\<Product, String\> getName = Product::name; _// p -\> p.name()_ BinaryOperator\<BigDecimal\> add = BigDecimal::add; _// (a, b) -\> a.add(b)_ Comparator\<String\> byText = String::compareTo; _// (a, b) -\> a.compareTo(b)_ _// 4. 构造器引用：类名::new_

 Function\<String, BigDecimal\> toMoney = BigDecimal::new; _// s -\> new BigDecimal(s)_ Supplier\<List\<String\>\> newList = ArrayList::new; _// () -\> new ArrayList\<\>()_ IntFunction\<String\[\]\> newArray = String\[\]::new; _// n -\> new String\[n\]_

 Product p = findById.apply(parseId.apply("1")); System.out.println("查到商品：" + getName.apply(p) + "，非空？" + notNull.test(p)); System.out.println("是热销标签？" + isHot.test("热销") + " / " + isHot.test("新品")); System.out.println("金额相加：" + add.apply(toMoney.apply("299.00"), p.price())); System.out.println("比较字符串：" + byText.compare("apple", "banana")); List\<String\> names = newList.get();

 names.add(p.name()); System.out.println("新列表：" + names + "，新数组长度：" + newArray.apply(3).length); }

}

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

运行结果：

查到商品：机械键盘，非空？true 是热销标签？true / false

金额相加：598.00 比较字符串：-1

新列表：\[机械键盘\]，新数组长度：3

四种形式中最容易混淆的是第 2 种和第 3 种，区别在于 :: 左边是“一个具体的对象”还是“一个类名”：

- **绑定（Bound）**： cache::get 左边是对象 cache ，调用者已经确定，函数式接口的参数全部传给 get 。 id -\> cache.get(id) ，接口有 1 个参数， get 也收 1 个参数。
- **未绑定（Unbound）**： Product::name 左边是类名，而 name() 是实例方法，那么调用者从哪来？答案 是：**函数式接口的第一个参数充当调用者，其余参数依次传给方法**。所以 Product::name 需要一个“收 1 个 Product ”的接口； BigDecimal::add 需要“收 2 个 BigDecimal ”的接口，第一个调用 add ，第二个 当参数； String::compareTo 正好可以当 Comparator\<String\> 。

BigDecimal::new 能匹配哪个构造器？ BigDecimal 有十几个构造器，编译器根据目标类型 Function\<String, BigDecimal\> 选中了 BigDecimal(String) 。方法引用的重载选择全靠目标类型，有时会选不出来： Function\<Integer, String\> f = Integer::toString; 既能理解成静态方法 Integer.toString(int) ，也能理 解成实例方法 i.toString() ，编译器报错：

Amb.java:4: 错误: 不兼容的类型: 方法引用无效 Function\<Integer, String\> f = Integer::toString;

 ^ 对toString的引用不明确

 Integer 中的方法 toString(int) 和 Integer 中的方法 toString() 都匹配 1 个错误

英文信息为 reference to toString is ambiguous 。遇到这种情况，改回 Lambda i -\> i.toString() 或者 换成 String::valueOf 即可。另外还有两种不常用的写法： this::validate 引用当前对象的方法， super::toString 引用父类的实现。

### 12.4.3 绑定对象在创建时就已求值

**常见错误** **以为方法引用和 Lambda 在任何情况下都等价** 大多数时候两者可以互换，但绑定形式的方法引用有一个区别： :: 左边的表达式**在创建方法引用的那** **一刻就被求值**，而 Lambda 函数体要等到调用时才执行。

**Java** Product missing = null; _// 例如按 id 没查到商品_

Supplier\<String\> lazy = () -\> missing.name(); _// 只定义行为，此刻不执行_ System.out.println("Lambda 创建成功");

Supplier\<String\> eager = missing::name; _// 创建时就要确定调用者_ System.out.println("方法引用创建成功");

运行结果（MethodRefNpeDemo.java，第 10 行是 eager 那一行）：

Lambda 创建成功 Exception in thread "main" java.lang.NullPointerException

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

at java.base/java.util.Objects.requireNonNull(Objects.java:233) at MethodRefNpeDemo.main(MethodRefNpeDemo.java:10)

### 后果：如果 lazy 永远不被调用，程序不会出错；而 eager 在创建时就抛出了 NPE，而且异常信息里

### 没有“有帮助的空指针提示”，只有一行 Objects.requireNonNull ，第一次见很难联想到原因。编译器 在这里插入了一次判空，方法引用不允许“绑定到一个 null 对象”。

### 正确做法：绑定形式的方法引用 obj::method ，要先保证 obj 不为 null ；如果对象可能为空，或者希

### 望每次调用时再读取变量的最新值，就用 Lambda。

### 最佳实践 什么时候用方法引用，什么时候用 Lambda

1. **只是转调一个已有方法时，用方法引用**： map(Product::name) 比 map(p -\> p.name()) 更像一句 话，读者不必再看参数名。
2. **需要额外逻辑时，用 Lambda**： map(p -\> p.name() + " ¥" + p.price()) 、参数顺序对不上、要调 用多个方法。
3. **把复杂的 Lambda 抽成一个有名字的方法，再用方法引用调用它**： filter(this::isVisibleToUser) 比一个五行的 Lambda 更好读，也更好测试。这也是 12.6.4 节末尾“让 Stream 管道保持可读”的 核心技巧。
4. 方法引用有歧义或者让人看不懂时，宁可写回 Lambda。

### 12.5 Stream 是什么 MUST KNOW

## 12.5.1 从“怎么做”到“做什么”

### 需求：在售且有库存的商品中，找出价格最高的 3 个，只要名称。分别用循环和 Stream 实现：

**ImperativeVsStreamDemo.java** **Java**

import java.util.ArrayList; import java.util.Comparator;

import java.util.List;

public class ImperativeVsStreamDemo { public static void main(String\[\] args) {

 List\<Product\> products = MallData.products();

 _// 命令式：一步一步告诉计算机“怎么做”_ List\<Product\> candidates = new ArrayList\<\>();

 for (Product p : products) { if (p.status() == ProductStatus.ON\_SALE && p.stock() \> 0) {

 candidates.add(p); }

 } candidates.sort(Comparator.comparing(Product::price).reversed());

 List\<String\> top3 = new ArrayList\<\>(); for (int i = 0; i \< candidates.size() && i \< 3; i++) {

 top3.add(candidates.get(i).name()); }

 System.out.println("循环写法：" + top3);

 _// 声明式：描述“要什么”，由 Stream 负责遍历_

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API `List<String> top3ByStream = products.stream()`

`                 .filter(p -> p.status() == ProductStatus.ON_SALE)    `` //  `_在售_ `                 .filter(p -> p.stock() > 0 `) ` //  `_有库存_

`                 .sorted(Comparator.comparing(Product::price).reversed())  `` //  `_价格降序_ `                 .limit(3 `) ` //  `_前_`  3  `_个_

`                 .map(Product::name)                                   `` //  `_只要名称_ `                 .toList(); `

`         System.out.println("Stream  `写法："`  + top3ByStream); ` }

```
}
```

运行结果：

循环写法：` [27  `寸显示器, 机械键盘, 显示器支架\] ` Stream  `写法：` [27  `寸显示器, 机械键盘, 显示器支架\]

循环写法是命令式编程（Imperative Programming）：创建临时列表、逐个判断、排序、用下标取前 3 个，每一步都要你亲手安排，还要小心 `i < candidates.size()` 这种边界条件。Stream 写法是声明式编程 （Declarative Programming）：每一行描述“要对数据做什么”，读起来就像需求本身——过滤在售、过 滤有库存、按价格降序、取前 3、只要名称。至于怎样遍历、要不要临时集合，交给 Stream 去安排。

### 12.5.2 Stream 的三段结构

**Stream（流）** 是 `java.util.stream` 包提供的一种 API，用来对一个数据源中的元素执行一连串计算。注 意：它不是又一种集合，它自己不存储任何元素，你可以把它理解为“描述一条数据加工流水线”的对象。一 条流水线由三部分组成：

**数据源 Source**

products.stream()：集合、数组、文件、生成器 元素一个个流出

**中间操作 filter**

返回新的 Stream，可以有任意多个

**中间操作 sorted / limit**

仍然只是在“搭建”流水线

**中间操作 map**

每个元素从 Product 变成 String 终端操作触发整条流水线运行

**终端操作 toList**

产生最终结果：List、数值、Map，或者副作用

- **数据源**：最常见的是 集合`.stream()` ，也可以是数组、 `Stream.of(...)` 、文件的每一行等。
- **中间操作（Intermediate Operation）**： `filter` 、 `map` 、 `sorted` 、 `limit` 等，每个都返回一个新的 `Stream` ，所以能一个接一个地“链”起来。
- **终端操作（Terminal Operation）**： `toList` 、 `collect` 、 `count` 、 `forEach` 等，它们不再返回 `Stream` ，而是产生结果。**一条流水线只有一个终端操作，而且必须有，否则什么都不会发生。**

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

**通俗理解** **工厂里的传送带** 把 Stream 想象成工厂的一条传送带。数据源是原料仓库；每个中间操作是传送带旁的一个工位：质检 工位（filter）把不合格品拿下来，贴标工位（map）给每件货贴上标签，计数工位（limit）数够 3 件就 喊停；终端操作是末端的装箱工。

这条传送带有两个特别之处：一是装箱工不到岗，传送带就不转，前面的工位再多也不会开工，这就是 惰性求值；二是原料一件一件往下走，第一件可能已经装箱了，第二件才刚出仓库，而不是质检工把所 有原料都检查完再交给贴标工，这就是 12.9 节的逐元素处理。回到 Java：中间操作只记录“要做什 么”，终端操作调用时，元素才逐个从数据源流出，依次经过每个中间操作。

### 12.5.3 Stream 与集合的区别

| **对比项** | **集合 Collection** | **流 Stream** |
| --- | --- | --- |
| 本质 | 存放数据的容器 | 描述计算过程的管道，不存放数据 |
| 何时计算 | 元素加入时就已经存在 | 终端操作调用时才计算（惰性） |
| 能用几次 | 可以反复遍历 | 只能消费一次 |
| 对数据源的影响 | `add` 、 `remove` 修改集合自身 | 不修改数据源，产生新的结果 |
| 大小 | 有限 | 可以是无限的（ `Stream.iterate` ），配合 `limit` 使用 |
| 遍历方式 | 外部迭代：你写 `for` 控制遍历 | 内部迭代：Stream 自己控制遍历 |

最后一行值得多说一句。外部迭代（External Iteration）是“你拿着迭代器，一个个取元素自己处理”；内 部迭代（Internal Iteration）是“你把要做的事交给 Stream，它自己决定怎样遍历”。正因为遍历的控制权 在 Stream 手里，它才能做惰性求值、短路、并行这些优化——外部迭代时，你写的 `for` 循环一行都不会被 跳过。

### 12.5.4 惰性求值：没有终端操作，什么都不会发生

`LazyStreamDemo.java` **Java** `import java.util.stream.Stream;`

```
public class LazyStreamDemo {
    public static void main(String[] args) {
        Stream<Product> soldOut = MallData.products().stream()                .filter(p -> {
```

`                     System.out.println( `" 检查："`  + p.name()); ` `return p.stock() == 0`;

`                 }); ` `         System.out.println( `"流水线已经搭好，但还没有执行任何检查"`);`

`         System.out.println( `"售罄商品数："`  + soldOut.count());     `` //  `_终端操作触发执行_ }

```
}
```

运行结果：

流水线已经搭好，但还没有执行任何检查 检查：机械键盘

 检查：无线鼠标 检查：` 27  `寸显示器

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

 检查：降噪耳机 检查：Java 核心技术

 检查：USB-C 扩展坞 检查：MySQL 必知必会

 检查：显示器支架 售罄商品数：1

第一行输出出现在所有“检查”之前，说明执行到 filter(...) 时，Lambda 一次都没有运行， filter 只 是记下了“将来要用这个条件过滤”。直到 count() 这个终端操作被调用，8 个商品才逐个被检查。这种 “用到时才计算”的策略叫惰性求值（Lazy Evaluation）。它的意义在于：知道了全部步骤再开始干活，才 能做全局优化，比如 12.9 节的短路——找够 3 个就停，后面的元素连看都不用看。

### 调试训练 同一个流用了两次

### 现象（Symptom）：订单统计接口要同时返回“已支付订单数”和“已支付金额”。开发者为了不重 复写过滤条件，把过滤后的流存进变量用了两次，接口一调用就返回 500。

### 错误信息（Error Message）（较长的行已按页面宽度折行，下同）：

Exception in thread "main" java.lang.IllegalStateException: stream has already been operated upon or closed

at java.base/java.util.stream.AbstractPipeline.\<init\>(AbstractPipeline.java:203) at java.base/java.util.stream.ReferencePipeline.\<init\>(ReferencePipeline.java:96) at java.base/java.util.stream.ReferencePipeline$StatelessOp.\<init\>(ReferencePipeline.java:800) at java.base/java.util.stream.ReferencePipeline$3.\<init\>(ReferencePipeline.java:191) at java.base/java.util.stream.ReferencePipeline.map(ReferencePipeline.java:190) at ReuseStreamBug.main(ReuseStreamBug.java:10)

### 有 bug 的代码（Broken Code）：

**ReuseStreamBug.java（节选）** **Java**

Stream\<Order\> paidOrders = MallData.orders().stream() .filter(o -\> o.status() == OrderStatus.PAID);

long count = paidOrders.count(); _// 第一次使用_ BigDecimal amount = paidOrders.map(Order::totalAmount) _// 第 10 行：第二次使用_ .reduce(BigDecimal.ZERO, BigDecimal::add);

### 可能原因（Possible Causes）：1. 同一个 Stream 对象被两个终端操作使用；2. 对一个已经接上了下 游操作的流，又接了另一个操作；3. 流被 close() 之后又被使用（例如 try-with-resources 中的 Files.lines ）。

### 排查过程（Investigation）：1. 异常信息直译就是“流已经被操作过或已关闭”；2. 堆栈最后一行指 向第 10 行的 map ，而 AbstractPipeline.\<init\> 说明是在“创建新的流水线阶段”时被拒绝的；3. 往 上找这个流的来源，发现第 9 行的 count() 已经用过它一次。

### 根本原因（Root Cause）：每个 Stream 对象内部都有一个“已被使用”的标记。接上下游操作或执行 终端操作时，标记被置位；再次使用就抛出 IllegalStateException 。Stream 描述的是“一次性的计算 过程”，不是可以反复读取的数据。

### 修复（Fix）：需要多次使用的是数据，就先收集成集合，每次需要时再开一个新流：

**Java**

List\<Order\> paidOrders = MallData.orders().stream() .filter(o -\> o.status() == OrderStatus.PAID)

 .toList(); _// 先把过滤结果收集成 List_ long count = paidOrders.size();

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### BigDecimal amount = paidOrders.stream() _// 需要时再开一个新流_ .map(Order::totalAmount)

 .reduce(BigDecimal.ZERO, BigDecimal::add);

### 修复后输出 3 单，共 1718.00 。如果想复用的是“过滤条件”而不是结果，也可以写成

### Supplier\<Stream\<Order\>\> paid = () -\> orders.stream().filter(...) ，每次 paid.get() 都得到一个 新流。

### 预防（Prevention）：不要把 Stream 存进字段或长期存活的变量，也不要让方法返回一个“别人可能

### 用两次”的流；在方法之间传递数据时，用 List 、 Set 这样的集合。

### 12.6 创建流、中间操作与终端操作 MUST KNOW

## 12.6.1 创建流

| **来源** | **写法** | **说明** |
| --- | --- | --- |
| 集合 | list.stream() 、 set.stream() | 最常用 |
| Map | map.entrySet().stream() 、 map.values().stream() | Map 本身不是 Collection，要先取视图 |
| 若干个值 | Stream.of("a", "b") | 参数是可变参数 |
| 数组 | Arrays.stream(array) | int\[\] 得到 IntStream （12.8 节） |
| 整数区间 | IntStream.range(0, 10) 、 rangeClosed(1, 10) | 左闭右开 / 两端都闭 |
| 无限流 | Stream.iterate(1, n -\> n \* 2) 、Stream.generate(supplier) | 必须配合 limit 等操作截断 |
| 字符串 | "abc".chars() | 第 6 章见过，得到字符编码组成的IntStream |
| 文件 | Files.lines(path) | 逐行读取，用完要关闭（第 14 章） |
| 空流 | Stream.empty() 、 Stream.ofNullable(x) | 后者在 x 为 null 时得到空流（Java 9） |

## 12.6.2 中间操作与终端操作一览

### 中间操作按“处理一个元素时是否需要知道其他元素”分为两类：

| **中间操作** | **作用** | **类别** |
| --- | --- | --- |
| filter(Predicate) | 只保留满足条件的元素 | 无状态 |
| map(Function) | 把每个元素转换成另一个值 | 无状态 |
| flatMap(Function) | 把每个元素转换成一个流，再把这些流“摊平”成一个流 | 无状态 |
| peek(Consumer) | 对每个经过的元素执行一个动作，原样放行，主要用于调试 | 无状态 |
| distinct() | 去重，依据 equals / hashCode （第 9 章） | 有状态 |
| sorted() / sorted(Comparator) | 排序 | 有状态 |

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

| **中间操作** | **作用** | **类别** |
| --- | --- | --- |
| limit(n) | 只保留前 n 个 | 有状态、短路 |
| skip(n) | 跳过前 n 个 | 有状态 |

### 无状态操作（Stateless）处理每个元素时只看这一个元素；有状态操作（Stateful）需要记住之前见过的元 素，例如 distinct 要记住出现过哪些值， sorted 甚至要等全部元素到齐才能输出第一个。短路操作 （Short-circuiting）不必处理完所有元素就能得出结果。

| **终端操作** | **返回值** | **说明** |
| --- | --- | --- |
| toList() / collect(...) | 集合等容器 | 12.7 节详解 |
| forEach(Consumer) | void | 对每个元素执行动作 |
| count() | long | 元素个数 |
| reduce(...) | 归约结果 | 把所有元素合并成一个值 |
| anyMatch / allMatch / noneMatch | boolean | 任意一个 / 全部 / 没有一个满足，均可短路 |
| findFirst() / findAny() | Optional\<T\> | 第一个 / 任意一个元素，短路 |
| min(Comparator) / max(Comparator) | Optional\<T\> | 最小 / 最大元素 |

### findFirst 、 min 、 max 返回的是 Optional ，因为流可能是空的，“没有结果”必须被显式表达出来。第 13 章会系统讲解 Optional，本章先用到它的 map 和 orElse 。

**StreamOpsDemo.java** **Java**

import java.util.Comparator; import java.util.List;

import java.util.Map;

public class StreamOpsDemo { public static void main(String\[\] args) {

 List\<Product\> products = MallData.products(); List\<Order\> orders = MallData.orders();

 Map\<Long, List\<String\>\> tags = MallData.productTags();

 _// 一、中间操作_ System.out.println("filter+map：" + products.stream()

 .filter(p -\> p.stock() == 0).map(Product::name).toList()); System.out.println("distinct 下单用户：" + orders.stream() .map(Order::userId).distinct().toList());

 System.out.println("sorted 价格降序：" + products.stream() .sorted(Comparator.comparing(Product::price).reversed() .thenComparing(Product::id))

 .limit(3).map(p -\> p.name() + "/" + p.price()).toList()); int page = 2;

 int size = 3; _// 第 2 页，每页 3 条_ System.out.println("skip+limit 分页：" + products.stream() .skip((long) (page - 1) \* size).limit(size).map(Product::id).toList()); System.out.println("flatMap 标签：" + products.stream()

 .filter(p -\> p.status() == ProductStatus.ON\_SALE) .flatMap(p -\> tags.getOrDefault(p.id(), List.of()).stream()) .distinct().sorted().toList());

 _// 二、终端操作_ System.out.println("count 已支付：" + orders.stream()

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

 .filter(o -\> o.status() == OrderStatus.PAID).count()); System.out.println("anyMatch 有售罄：" + products.stream()

 .anyMatch(p -\> p.stock() == 0)); System.out.println("allMatch 都有价格：" + products.stream()

 .allMatch(p -\> p.price().signum() \> 0)); System.out.println("noneMatch 无负库存：" + products.stream()

 .noneMatch(p -\> p.stock() \< 0)); System.out.println("findFirst 第一个待支付：" + orders.stream()

 .filter(o -\> o.status() == OrderStatus.PENDING\_PAYMENT) .map(Order::id).findFirst());

 System.out.println("min 最便宜：" + products.stream() .min(Comparator.comparing(Product::price)).map(Product::name));

 System.out.println("max 库存最多：" + products.stream() .max(Comparator.comparingInt(Product::stock)).map(Product::name));

 System.out.println("reduce 总库存：" + products.stream() .map(Product::stock).reduce(0, Integer::sum));

 } }

### 运行结果：

filter+map：\[降噪耳机\] distinct 下单用户：\[1001, 1002, 1003, 1004\]

sorted 价格降序：\[27 寸显示器/1299.00, 降噪耳机/899.00, 机械键盘/299.00\] skip+limit 分页：\[4, 5, 6\]

flatMap 标签：\[办公, 图书, 外设, 新品, 显示, 热销, 编程, 音频\] count 已支付：3

anyMatch 有售罄：true allMatch 都有价格：true

noneMatch 无负库存：true findFirst 第一个待支付：Optional\[5\]

min 最便宜：Optional\[MySQL 必知必会\] max 库存最多：Optional\[无线鼠标\]

reduce 总库存：815

### 几处值得注意的地方：

- **distinct**：9 个订单来自 4 个用户， distinct() 保留每个 userId 第一次出现的位置，结果有序。它依赖

### equals 和 hashCode ，对 Long 和 record 都能正确工作；对一个没有重写这两个方法的普通类，它只能 去掉“同一个对象”。

- **sorted**：链式比较器的写法与第 9 章完全相同，价格相同时用 thenComparing(Product::id) 兜底，保证 结果稳定。
- **skip + limit**：这就是内存分页，跳过 (page - 1) \* size 条再取 size 条，公式与第 5 章相同。注意先 转成 long ： skip 的参数是 long ，页码很大时 int 相乘会溢出。
- **reduce**： reduce(0, Integer::sum) 中的 0 是初始值（Identity）， Integer::sum 是累加函数，含义是

### “从 0 开始，把每个库存加上去”。12.8 节会用同样的方式汇总 BigDecimal 金额。

- **flatMap**：每个商品对应一个标签列表， flatMap 把“一个商品 → 一串标签”的多个小流摊平成一个标 签流，下一节详细图解。

## 12.6.3 map 与 flatMap

### map 是“一对一”：进来一个元素，出去一个元素。 flatMap 是“一对多再摊平”：进来一个元素，先变成

### 一个流（可能有 0 个、1 个或多个元素），然后把所有小流首尾相接，合成一个大流。

| Java 后端开发完整自学教材 · 第一卷（中） |  | 第 12 章 Lambda、函数式接口与 Stream API |
| --- | --- | --- |
|  |  | 列表流：3 个元素 |
|  | map | \[外设, 热销, 办公\] |
|  | 每个商品变成它的标签列表 | \[外设, 办公, 热销\] |

### \[音频, 新品\]

### 商品流 键盘、鼠标、耳机

### 标签流：8 个元素

### flatMap

### 外设, 热销, 办公, 外设,

### 每个商品变成标签流，再摊平

### 办公, 热销, 音频, 新品

### 如果在上面的 StreamOpsDemo 中把 flatMap 换成 map(p -\> tags.getOrDefault(p.id(), List.of())) ，得到

### 的是 Stream\<List\<String\>\> ，接着调用 distinct() 去重的就是“整个列表”而不是标签。经验法则：当 map 的结果是集合或流、而你想要的是其中的元素时，就该用 flatMap 。 后端中最典型的两个用法是“订单 列表 → 所有订单的全部明细”和“商品列表 → 所有标签”（12.11.6 节）。

### 常见错误 用 allMatch 判断“全部满足”，却忘了空集合

### 错误写法：购物车结算前检查“所有商品都有库存”：

**Java**

boolean allInStock = cartProducts.stream().allMatch(p -\> p.stock() \> 0); if (allInStock) {

 createOrder(cartProducts); _// 购物车为空时也会走到这里_ }

### 后果：对空流， allMatch 返回 true ， noneMatch 返回 true ， anyMatch 返回 false 。这在逻辑上没

### 错（“空集合中的所有元素都满足条件”是真命题，叫作空真 Vacuous Truth），却会让一个空购物车 顺利通过校验，生成一张 0 元订单。

### 正确写法：把“非空”作为单独的业务规则先检查， if (cartProducts.isEmpty()) { 抛出业务异常 } ，再做 allMatch 。

## 12.6.4 排序遇到 null

### 调试训练 订单按支付时间排序，接口直接崩溃

### 现象（Symptom）：后台订单列表新增“按支付时间倒序”排序，测试环境只有已支付订单时一切正 常；上线后列表页报 500。

### 错误信息（Error Message）：

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.time.chrono.ChronoLocalDateTime.toLocalDate()" because "other" is null

at java.base/java.time.chrono.ChronoLocalDateTime.compareTo(ChronoLocalDateTime.java:511) at java.base/java.time.LocalDateTime.compareTo(LocalDateTime.java:1821)

at java.base/java.time.LocalDateTime.compareTo(LocalDateTime.java:135) at java.base/java.util.Comparator.lambda$comparing$77a9974f$1(Comparator.java:473) at java.base/java.util.Collections$ReverseComparator2.compare(Collections.java:5642)

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API ...（省略 JDK 内部的排序与 Stream 调用栈，共 11 行）

at PaidSortBugDemo.main(PaidSortBugDemo.java:10)

有 bug 的代码（Broken Code）：

**PaidSortBugDemo.java（节选）** **Java** List\<String\> rows = MallData.orders().stream()

 .sorted(Comparator.comparing(Order::paidAt).reversed()) .map(o -\> o.id() + " " + o.status() + " " + o.paidAt())

 .toList();

**可能原因（Possible Causes）**：1. 排序字段为 null ；2. 列表中有 null 元素；3. 比较器本身写错。 **排查过程（Investigation）**：1. NPE 信息中的 "other" is null 说明是 compareTo 的参数为 null ， 即“和一个 null 的时间比较”；2. 堆栈中 Comparator.lambda$comparing 指向

comparing(Order::paidAt) ， ReverseComparator2 对应 .reversed() ；3. 回到数据：待支付和已取消 的订单从未支付， paidAt 为 null 。测试数据里恰好没有这类订单。

**根本原因（Root Cause）**： Comparator.comparing(keyExtractor) 默认用字段的自然顺序比较，不处 理 null ；数据库中允许为 NULL 的列映射到 Java 后，排序时必须显式决定 null 排在哪里。 **修复（Fix）**：用带第二个参数的 comparing ，给字段指定一个能处理 null 的比较器：

**Java**

.sorted(Comparator.comparing(Order::paidAt, Comparator.nullsLast(Comparator.reverseOrder()))) _// 非 null 的倒序，null 排最后_

修复后的输出（前 3 行与后 2 行）：

9 PAID 2026-03-03T11:12:30 8 REFUNDED 2026-03-03T06:41

7 COMPLETED 2026-03-03T01:10 3 CANCELLED null

5 PENDING\_PAYMENT null

注意 reversed() 的位置。如果写成 Comparator.comparing(Order::paidAt, Comparator.nullsLast(Comparator.naturalOrder())).reversed() ， reversed() 会把整条比较链连同 “null 在后”一起反转，结果两个 null 跑到了最前面。如果需求是“只展示已支付的订单”，更直接 的修复是在排序前加 .filter(o -\> o.paidAt() != null) 。

**预防（Prevention）**：为可空字段排序时一律写 nullsFirst / nullsLast ；测试数据要覆盖可空字段为 null 的情况；对照第 19 章的表结构，记住哪些列是 NULL （如 paid\_at 、 cancelled\_at ）。

**最佳实践** **让 Stream 管道保持可读**

1. **每个操作占一行**，以点号开头对齐，像本章所有示例那样；一行一个步骤，读起来就是一份处理清 单。
2. **Lambda 超过一两行就抽成方法**，用方法引用调 用： .filter(this::isVisible) 、 .map(ProductResponse::from) 。
3. **先过滤再转换、再排序**： filter 尽量放在前面，后面的 map 、 sorted 要处理的元素就少了。
4. **给中间结果起名字**：一条管道超过七八个操作时，用一个命名良好的局部变量把它拆成两段。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 版本说明 Stream API 的版本演进

- Java 8：引入 Lambda、方法引用、Stream、 java.util.function 。
- Java 9： takeWhile 、 dropWhile 、 Stream.ofNullable 、三参数的 Stream.iterate ，

### Collectors.filtering 与 flatMapping 。

- Java 10： Collectors.toUnmodifiableList 等不可变收集器。
- Java 11： Predicate.not 。Java 12： Collectors.teeing 。
- Java 16： Stream.toList() 、 mapMulti 。
- JDK 24：Stream Gatherers（JEP 485）正式发布，可以自定义中间操作。本书基线 JDK 21 还不能 使用。

### 12.7 Collectors：把流收集成需要的结果 MUST KNOW

### 12.7.1 collect 与 Collector

### toList() 只能收集成列表，而后端经常需要 Map ：id → 商品的查找表、状态 → 订单数的统计表、订单 id

### → 明细列表的分组表。这些都由终端操作 collect(Collector) 完成。 Collector （收集器）描述“怎样把一 个个元素装进容器”，它由四个函数组成：

| **组成部分** | **作用** | **以 toList() 收集器为例** |
| --- | --- | --- |
| supplier | 创建一个空容器 | ArrayList::new |
| accumulator | 把一个元素放进容器 | List::add |
| combiner | 合并两个容器（并行流用） | addAll |
| finisher | 最后做一次转换（可选） | 原样返回 |

### 你几乎不需要自己实现 Collector ，工具类 Collectors 已经提供了几十种现成的收集器，而且它们可以层层

**嵌套**：分组之后，每一组再交给另一个收集器去计数、求和或转换。下面的示例在第一行用 import static java.util.stream.Collectors.\*; 静态导入了全部方法（第 7 章 7.6 节），所以可以直接写 groupingBy(...) 、 counting() ，不必每次都写 Collectors. 前缀。如果团队规范禁止通配符导入，IDE 可 以一键展开成逐个导入。

**CollectorsDemo.java** **Java**

import static java.util.stream.Collectors.\*;

import java.util.ArrayList; import java.util.EnumMap;

import java.util.List; import java.util.Map;

import java.util.Set; import java.util.TreeMap;

import java.util.function.Function;

public class CollectorsDemo { public static void main(String\[\] args) {

 List\<Product\> products = MallData.products(); List\<Order\> orders = MallData.orders();

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

 List\<OrderItem\> items = MallData.orderItems();

 _// 1. 收集成 List / Set / 指定的集合_ List\<String\> names = products.stream().map(Product::name).collect(toList()); Set\<Long\> categoryIds = products.stream().map(Product::categoryId) .collect(toSet());

 ArrayList\<Long\> ids = products.stream().map(Product::id) .collect(toCollection(ArrayList::new));

 System.out.println("1. " + names.size() + " 个名称，分类 " + categoryIds + "，" + ids);

 _// 2. toMap：id → 商品的查找表；productId → 购买总量（重复 key 用 Integer::sum 合并）_ Map\<Long, Product\> productById = products.stream()

 .collect(toMap(Product::id, Function.identity())); Map\<Long, Integer\> quantityByProduct = items.stream()

 .collect(toMap(OrderItem::productId, OrderItem::quantity, Integer::sum, TreeMap::new));

 System.out.println("2. " + productById.get(3L).name() + "，" + quantityByProduct);

 _// 3. groupingBy：分类 → 商品名；状态 → 订单数；订单 → 件数；分类 → 平均库存_ Map\<Long, List\<String\>\> namesByCategory = products.stream() .collect(groupingBy(Product::categoryId, TreeMap::new, mapping(Product::name, toList())));

 Map\<OrderStatus, Long\> countByStatus = orders.stream() .collect(groupingBy(Order::status, () -\> new EnumMap\<\>(OrderStatus.class), counting()));

 Map\<Long, Integer\> quantityByOrder = items.stream() .collect(groupingBy(OrderItem::orderId, TreeMap::new, summingInt(OrderItem::quantity)));

 Map\<Long, Double\> avgStock = products.stream() .collect(groupingBy(Product::categoryId, TreeMap::new, averagingInt(Product::stock)));

 System.out.println("3. " + namesByCategory); System.out.println(" " + countByStatus);

 System.out.println(" " + quantityByOrder); System.out.println(" " + avgStock);

 _// 4. partitioningBy：一分为二，结果总有 true 和 false 两个 key_ Map\<Boolean, List\<String\>\> byStock = products.stream() .collect(partitioningBy(p -\> p.stock() \> 0,

 mapping(Product::name, toList()))); System.out.println("4. 无库存 " + byStock.get(false) + "，有库存 " + byStock.get(true).size() + " 个");

 _// 5. joining：拼接字符串_ String hot = products.stream().limit(3).map(Product::name) .collect(joining("、", "热卖：", " 等"));

 String sql = List.of(101L, 102L, 103L).stream().map(id -\> "?") .collect(joining(", ", "SELECT \* FROM products WHERE id IN (", ")")); System.out.println("5. " + hot + "\\n " + sql);

 } }

### 运行结果：

1. 8 个名称，分类 \[10, 11, 12, 13\]，\[1, 2, 3, 4, 5, 6, 7, 8\]
2. 27 寸显示器，{1=4, 2=6, 3=2, 4=1, 5=3, 7=4, 8=3}
3. {10=\[机械键盘, 无线鼠标, USB-C 扩展坞\], 11=\[27 寸显示器, 显示器支架\], 12=\[降噪耳机\], 13=\[Java 核心技术, MySQL 必知必会\]}

 {PENDING\_PAYMENT=1, PAID=3, SHIPPED=1, COMPLETED=2, CANCELLED=1, REFUNDED=1} {1=3, 2=2, 3=1, 4=3, 5=1, 6=3, 7=2, 8=2, 9=6}

 {10=166.66666666666666, 11=27.5, 12=0.0, 13=130.0}

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

4. 无库存 \[降噪耳机\]，有库存 7 个
5. 热卖：机械键盘、无线鼠标、27 寸显示器 等 SELECT \* FROM products WHERE id IN (?, ?, ?)

### （第 3 行输出较长，按页面宽度折成了两行。）下面按收集器的种类逐个讲解。

## 12.7.2 toList、toSet 与 Stream.toList()

### 收集成列表有好几种写法，它们返回的列表“能不能改”各不相同：

| **写法** | **返回的列表** | **能否修改** | **允许 null 元素** |
| --- | --- | --- | --- |
| collect(Collectors.toList()) | 目前是 ArrayList ，但规范不做保证 | 目前可以，但不应依赖 | 允许 |
| stream.toList() （Java 16） | 不可修改的列表 | 不能 | 允许 |
| collect(Collectors.toUnmodifiableList())（Java 10） | 不可修改的列表 | 不能 | 不允许，遇到 null 抛NPE |
| collect(Collectors.toCollection(ArrayList::new)) | 你指定的集合类型 | 能 | 允许 |

Collectors.toList() 的 Javadoc 明确写着“不保证返回的 List 的类型、可变性”，今天它恰好是 ArrayList ，不代表明天还是。需要可变列表时用 toCollection(ArrayList::new) 写明白；只读结果用 stream.toList() ，它最短，也最安全。 toSet() 同理，目前返回的是 HashSet ，元素顺序不确定，需要保 持顺序时用 toCollection(LinkedHashSet::new) 。

### 调试训练 给 Stream.toList() 的结果追加元素

### 现象（Symptom）：首页推荐接口把库存充足的商品查出来后，要在列表末尾追加一个“赠品”项， 接口报 500。改回 collect(Collectors.toList()) 又正常了。

### 错误信息（Error Message）：

Exception in thread "main" java.lang.UnsupportedOperationException at java.base/java.util.ImmutableCollections.uoe(ImmutableCollections.java:142) at 

java.base/java.util.ImmutableCollections$AbstractImmutableCollection.add(ImmutableCollections.java:14

7. at ToListAddDemo.main(ToListAddDemo.java:9)

### 有 bug 的代码（Broken Code）：

**ToListAddDemo.java（节选）** **Java**

List\<String\> names = MallData.products().stream() .filter(p -\> p.stock() \> 100)

 .map(Product::name) .toList();

names.add("赠品：鼠标垫"); _// 第 9 行：想在结果后面追加一个赠品_

### 可能原因（Possible Causes）：1. 对 Stream.toList() 、 List.of 等不可变列表调用了 add 、

### remove 、 set ；2. 对 Arrays.asList 的结果调用了 add （第 9 章）；3. 修改了某个方法返回的只读视 图。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

**排查过程（Investigation）**：1. 异常类型说明“这个集合不支持该操作”；2. 栈中出现 ImmutableCollections ，说明列表是 JDK 的不可变集合实现，第 9 章的 List.of 返回的也是这一类集 合；3. 顺着 names 的来源，找到 .toList() 。

**根本原因（Root Cause）**： Stream.toList() 返回不可修改的列表，这是它的设计，不是缺陷。代码依 赖了“结果可以修改”这个从未被保证过的假设。

**修复（Fix）**：需要修改时，明确要一个可变列表：

**Java**

List\<String\> names = new ArrayList\<\>(MallData.products().stream() .filter(p -\> p.stock() \> 100).map(Product::name).toList());

names.add("赠品：鼠标垫");

也可以写成 .collect(Collectors.toCollection(ArrayList::new)) ，或者在流里用 Stream.concat 把 赠品拼接进去。

**预防（Prevention）**：团队约定“Stream 的结果默认只读”；确实要修改时显式写出可变集合的类 型。这与第 9 章“方法返回的集合默认视为不可修改”是同一条原则。

### 12.7.3 toMap：构建查找表

toMap(keyMapper, valueMapper) 用两个函数分别从元素中取出 key 和 value。 Function.identity() 表示 “value 就是元素本身”， productById 就是第 9 章 9.13.1 节的那张商品查找表，过去要写一个循环加 put ，现在一行就够了。

它有两个“坑”：**key 重复时会抛异常**，**value 为 null 时也会抛异常**。

**调试训练** **toMap 抛出 Duplicate key** **现象（Symptom）**：运营后台要显示“每个商品一共卖了多少件”，开发者用 toMap 把订单明细收集 成 productId → 数量 ，本地只造了 3 条测试数据时一切正常，连上测试库就报错。 **错误信息（Error Message）**：

Exception in thread "main" java.lang.IllegalStateException: Duplicate key 2 (attempted merging values 2 and 1)

at java.base/java.util.stream.Collectors.duplicateKeyException(Collectors.java:135) at java.base/java.util.stream.Collectors.lambda$uniqKeysMapAccumulator$1(Collectors.java:182) ...（省略 7 行 JDK 内部调用）

at DuplicateKeyDemo.main(DuplicateKeyDemo.java:8)

有 bug 的代码（Broken Code）：

**DuplicateKeyDemo.java（节选）** **Java** Map\<Long, Integer\> quantityByProduct = MallData.orderItems().stream()

 .collect(Collectors.toMap(OrderItem::productId, OrderItem::quantity));

**可能原因（Possible Causes）**：1. 作为 key 的字段在数据中并不唯一；2. 数据里有重复记录（例如 JOIN 查询导致一行变多行）；3. key 的 equals / hashCode 写错，把不同的对象当成了同一个。 **排查过程（Investigation）**：1. 读懂异常信息： Duplicate key 2 中的 2 是**重复的 key**，即 productId = 2（无线鼠标）， attempted merging values 2 and 1 是两条冲突记录的 value，第一条买

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

了 2 件，第二条买了 1 件；2. 回到业务：同一个商品当然会出现在多个订单里，productId 在订单明细 中本来就不唯一；3. 本地 3 条测试数据恰好没有重复的商品，所以没暴露。

**根本原因（Root Cause）**：两个参数的 `toMap` 要求 key 唯一，遇到重复 key 时它不知道该保留哪个 value，于是直接抛出 `IllegalStateException` 。这里的需求其实是“同一个 key 的值要相加”。 **修复（Fix）**：用三个参数的 `toMap` ，第三个参数是合并函数（Merge Function），告诉它 key 冲突时 怎样合并两个 value；第四个参数可以指定 Map 的实现：

**Java**

```
Map<Long, Integer> quantityByProduct = MallData.orderItems().stream()
        .collect(Collectors.toMap(OrderItem::productId, OrderItem::quantity,
```

`                 Integer::sum, TreeMap::new));        `` //  `_冲突时相加；按_`  key  `_排序_

这正是 `CollectorsDemo` 第 2 部分的写法，结果是 `{1=4, 2=6, 3=2, 4=1, 5=3, 7=4, 8=3}` 。同样的需 求也可以写成 `groupingBy(OrderItem::productId, summingInt(OrderItem::quantity))` ，语义上更像 “分组求和”。

**预防（Prevention）**：写 `toMap` 前先问自己“这个 key 在数据中真的唯一吗？”。唯一时（如主键 id），重复就是数据错误，让它尽早抛出异常是对的；不唯一时，必须写合并函数，并想清楚合并规 则：相加、取第一个 `(a, b) -> a` 、还是取最新的一个。

合并函数的常见写法：

| **业务含义** | **合并函数** |
| --- | --- |
| 数量或金额相加 | `Integer::sum` 、 `BigDecimal::add` |
| 保留先出现的 | `(first, second) -> first` |
| 保留后出现的 | `(first, second) -> second` |
| 保留较大或较新的 | `BinaryOperator.maxBy(Comparator.comparing(Order::createdAt))` |

至于 value 为 null， `toMap` 在 value 为 `null` 时直接抛出 `NullPointerException` ，哪怕 `HashMap` 本身允许 null 值。练习 12-14 会让你亲手排查这个问题。

### 12.7.4 groupingBy：分组与下游收集器

`groupingBy(classifier)` 用分类函数（Classifier）算出每个元素属于哪一组，返回 `Map<`分组`  key, List< `元 素`>>` 。它的威力在于第二个参数：下游收集器（Downstream Collector），对**每一组**再做一次收集。

PAID 组 订单 1、6、9

下游收集器 订单流 分类函数 COMPLETED 组 结果 Map

对每一组分别执行

其余 4 个状态 各自一组

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

**通俗理解** **groupingBy 就像快递分拣中心** 包裹（元素）从传送带上过来，分拣员看一眼收件城市（分类函数），把它扔进对应城市的筐里（分 组）。所有包裹分完后，每个筐再交给一位统计员（下游收集器）：有的只数筐里有几件 （ `counting` ），有的把重量加起来（ `summingInt` ），有的只抄下单号（ `mapping` ）。 回到 Java： `groupingBy(`分类函数, 下游收集器) 先按分类函数的结果把元素分组，再对每一组独立地执 行下游收集器，最终得到“分组 key → 该组的收集结果”。不写下游收集器时，默认是 `toList()` 。

常用的下游收集器：

| **下游收集器** | **每一组的结果** | **示例** |
| --- | --- | --- |
| `toList()` / `toSet()` | 元素列表 / 集合 | 默认行为 |
| `counting()` | `Long` 个数 | 各状态订单数 |
| `summingInt(f)` / `summingLong(f)` | 整数和 | 每个订单的商品件数 |
| `averagingInt(f)` / `averagingDouble(f)` | `Double` 平均值 | 每个分类的平均库存 |
| ` mapping(f,  `下游) | 先转换再收集 | 每个分类只要商品名 |
| `reducing(`初始值` , f,  `合并) | 归约结果 | 每个状态的 BigDecimal 总金额（12.11 节） |
| `maxBy(c)` / `minBy(c)` | `Optional<`元素\> | 每个分类最贵的商品 |
| `collectingAndThen(`下游`, f)` | 收集后再转换 | 把 `Optional` 拆开、包装成不可变集合 |

三个参数的版本 `groupingBy(`分类函数` , Map  `工厂, 下游收集器) 还能指定 Map 的实现。默认的 `HashMap` 不 保证顺序； `TreeMap::new` 按 key 排序；key 是枚举时用 `() -> new EnumMap<>(OrderStatus.class)` ，结果按 枚举声明的顺序排列，第 9 章 9.13.2 节用 `computeIfAbsent` 加 `merge` 写了十几行的分组统计，现在每一项 都只是一条 `collect` 。

还要注意两点： `averagingInt` 返回 `Double` ， `166.66666666666666` 这样的结果用于库存这种“统计参考值” 没问题，**金额的平均值绝不能这样算**，要用 BigDecimal 的 `divide` 指定精度（迷你项目中的客单价）；分类 函数返回 `null` 时， `groupingBy` 会抛出 `NullPointerException: element cannot be mapped to a null key` （练习 12-15）。

### 12.7.5 partitioningBy 与 joining

`partitioningBy(predicate)` 是 `groupingBy` 的特例：按一个条件把元素分成 `true` 和 `false` 两组。与 `groupingBy` 的关键区别是，**结果中永远同时有** `true` **和** `false` **两个 key**，哪怕某一组是空的；而 `groupingBy` 只包含实际出现过的分组。所以“缺货与不缺货”“已支付与未支付”这类二分场景用 `partitioningBy` 更合适，取值时不必担心 `get` 返回 `null` 。它同样支持下游收集器，上例中用 `mapping` 只 保留了商品名。

`joining(`分隔符, 前缀, 后缀) 把字符串流拼接成一个字符串，内部用的正是第 6 章的 `StringJoiner` （不带 参数的 `joining()` 则直接用 `StringBuilder` ）。上例用它生成了 `IN (?, ?, ?)` 的占位符：与第 6 章一样， 拼进 SQL 的只有 ? ，真正的 id 值要通过参数绑定传入（第 25 章），**永远不要把用户输入直接 joining 进** **SQL**。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 此外， summarizingInt(OrderItem::quantity) 一次遍历就能同时得到个数、总和、最小值、平均值和最大 值，对本章的 16 条明细，结果是 IntSummaryStatistics{count=16, sum=23, min=1, average=1.437500, max=3} ，适合做简单的统计面板。

### 12.8 原始类型流与 BigDecimal 求和 SHOULD KNOW

## 12.8.1 为什么需要 IntStream

### Stream\<Integer\> 中的每个元素都是 Integer 对象。求和时要先拆箱成 int 再相加，结果再装箱，数据量大

### 时这些装箱、拆箱和临时对象都是开销（第 6 章）。为此 Java 提供了三种原始类型流（Primitive Stream）： IntStream 、 LongStream 、 DoubleStream ，元素直接是 int 、 long 、 double ，并且多了 sum() 、 average() 、 summaryStatistics() 这些数值专用的方法。

| **转换** | **方法** | **示例** |
| --- | --- | --- |
| 对象流 → 原始类型流 | mapToInt 、 mapToLong 、 mapToDouble | items.stream().mapToInt(OrderItem::quantity) |
| 原始类型流 → 对象流 | boxed() 、 mapToObj(f) | IntStream.range(0, 3).mapToObj(i -\> "?") |
| 原始类型流之间 | asLongStream() 、 asDoubleStream() | 求和可能溢出 int 时先转 long |

**PrimitiveStreamDemo.java** **Java**

import java.math.BigDecimal; import java.util.List;

import java.util.OptionalDouble; import java.util.stream.IntStream;

public class PrimitiveStreamDemo { public static void main(String\[\] args) {

 List\<OrderItem\> items = MallData.orderItems();

 _// 1. mapToInt 得到 IntStream：sum、average 直接在 int 上计算，不需要装箱_ int totalQuantity = items.stream().mapToInt(OrderItem::quantity).sum(); OptionalDouble average = items.stream().mapToInt(OrderItem::quantity).average(); System.out.println("总件数：" + totalQuantity + "，平均每行：" + average.orElse(0));

 _// 2. range / rangeClosed 生成连续整数；boxed 和 mapToObj 再变回对象流_ System.out.println("页码：" + IntStream.rangeClosed(1, 5).boxed().toList()); System.out.println("占位符：" + IntStream.range(0, 3).mapToObj(i -\> "?").toList());

 _// 3. 金额求和：double 有精度误差，BigDecimal 用 reduce_ List\<String\> amounts = List.of("19.90", "9.90", "0.30");

 double wrong = amounts.stream().mapToDouble(Double::parseDouble).sum(); BigDecimal right = amounts.stream().map(BigDecimal::new)

 .reduce(BigDecimal.ZERO, BigDecimal::add); System.out.println("double 求和：" + wrong + "，BigDecimal 求和：" + right);

 _// 4. 对账：订单明细小计之和 应等于 订单 totalAmount 之和_ BigDecimal itemsTotal = items.stream().map(OrderItem::subtotal)

 .reduce(BigDecimal.ZERO, BigDecimal::add); BigDecimal ordersTotal = MallData.orders().stream().map(Order::totalAmount) .reduce(BigDecimal.ZERO, BigDecimal::add);

 System.out.println("明细合计 " + itemsTotal + "，订单合计 " + ordersTotal + "，一致？" + (itemsTotal.compareTo(ordersTotal) == 0));

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

```
    }}
```

### 运行结果：

总件数：`23`，平均每行：`1.4375` 页码：`[1, 2, 3, 4, 5]`

占位符：`[?, ?, ?]` ` double  `求和：`30.099999999999998`，` BigDecimal  `求和：`30.10`

明细合计`  6447.00 `，订单合计`  6447.00 `，一致？`true`

- `average()` 返回 `OptionalDouble` ：空流没有平均值，所以要用 `orElse` 给出默认值，这与 `findFirst` 返

### 回 `Optional` 的道理相同。

- `IntStream.range(0, 3)` 是左闭右开的 0、1、2， `rangeClosed(1, 5)` 是两端都包含的 1 到 5。它们常用 来生成编号、造测试数据，或者替代 `for (int i = 0; i < n; i++)` 。
- `sum()` 的返回类型与流相同： `IntStream.sum()` 返回 `int` ，**溢出时不会报错**，结果只会悄悄“绕回”， 常见的是变成负数，也可能是一个看起来正常的错误值（第 4 章）。统计销量、金额（以分为单位）这类 可能很大的数字，用 `mapToLong` 。

### 12.8.2 金额求和：BigDecimal 用 reduce

### `BigDecimal` 没有对应的原始类型流，求和的标准写法是 `reduce(BigDecimal.ZERO, BigDecimal::add)` ：

- `BigDecimal.ZERO` 是**初始值（Identity）**：流为空时直接返回它，所以没有订单时总额是 0 而不是

### `null` ；它还必须是“加上它不改变结果”的值，写成 `BigDecimal.ONE` 结果就会多出 1（并行流中多出的 还不止 1，见 12.10.4 节）。

- `BigDecimal::add` 是**累加函数**，相当于 `(sum, x) -> sum.add(x)` 。 `BigDecimal` 不可变， `add` 返回新对 象，正好符合 `reduce` 的要求。
- 在 `groupingBy` 中要对每一组求和时，用下游收集器 `reducing(BigDecimal.ZERO, Order::totalAmount,`

### `BigDecimal::add)` ，12.11 节的“按状态汇总金额”就是这样写的。

### `PrimitiveStreamDemo` 第 4 部分顺便做了一次真实系统中很常见的对账：订单表的 `total_amount` 是下单时写

### 入的冗余数据，它必须等于各条明细小计之和。如果两者不一致，说明有 Bug 或数据被改过。练习 12-10 会 让你进一步找出“哪一笔订单”对不上。

### 常见错误 用 mapToDouble 汇总金额

### 错误写法： `double total = items.stream().mapToDouble(i -> i.unitPrice().doubleValue() *` `i.quantity()).sum();`

### 后果： `double` 是二进制浮点数，无法精确表示 0.1、0.3 这样的十进制小数（第 4、6 章）。上例中

### 19.90 + 9.90 + 0.30 得到 `30.099999999999998` ：显示在页面上是一分钱的差异，进了财务报表就是对

### 不上的账，参与 `compareTo` 判断时还会让“满 30.10 减 5”的优惠莫名其妙地失效。

### 正确写法：金额全程使用 BigDecimal， `map(OrderItem::subtotal).reduce(BigDecimal.ZERO,`

### `BigDecimal::add)` 。 `averagingDouble` 、 `summingDouble` 、 `DoubleStream.sum()` 都只能用于“允许有微 小误差”的统计值，比如平均评分、平均库存。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 12.9 Stream 内部机制：惰性、短路与逐元素流水线 SHOULD KNOW

## 12.9.1 用 peek 看清执行顺序

| 很多初学者以为 Stream 是这样执行的： |  |  | filter |  先把 8 个商品全部过滤一遍，得到一个中间列表； | map 再把 |
| --- | --- | --- | --- | --- | --- |
| 这个列表全部转换一遍，得到第二个列表……如果真是这样，每个中间操作都会生成一个临时集合，Stream |  |  |  |  |  |
| 就会比循环慢得多。用  | peek |  |  在每个阶段打印一下，就能看到真相： |  |  |
| **PipelineTraceDemo.java** |  |  |  |  | **Java** |

| import |  java.math.BigDecimal; |  |
| --- | --- | --- |
| import |  java.util.Comparator; |  |
| import |  java.util.List; |  |
| public | class PipelineTraceDemo { |  |
| public | static void main | (String\[\] args) { |
|  | BigDecimal limit = new | BigDecimal("200"); |

 System.out.println("== 实验一：逐个元素流过整条管道 + limit 短路"); List\<String\> result = MallData.products().stream() .peek(p -\> System.out.println("源头取出 " + p.name())) .filter(p -\> p.price().compareTo(limit) \> 0) .peek(p -\> System.out.println(" filter 放行 " + p.name())) .map(p -\> p.name() + " ¥" + p.price()) .peek(s -\> System.out.println(" map 得到 " + s)) .limit(2)

 .toList(); System.out.println("结果：" + result);

 System.out.println("== 实验二：sorted 必须先收齐上游的全部元素"); MallData.products().stream()

 .filter(p -\> p.stock() \> 100) .peek(p -\> System.out.println(" 进入 sorted " + p.name())) .sorted(Comparator.comparing(Product::price)) .peek(p -\> System.out.println(" 离开 sorted " + p.name())) .limit(1)

 .forEach(p -\> System.out.println("最便宜的：" + p.name())); }

}

### 运行结果：

== 实验一：逐个元素流过整条管道 + limit 短路

| 源头取出 | 机械键盘 |  |
| --- | --- | ---: |
|  filter  | 放行 机械键盘 |  |
|  map  | 得到 机械键盘 |  ¥299.00 |
| 源头取出 | 无线鼠标 |  |

源头取出 27 寸显示器 filter 放行 27 寸显示器

 map 得到 27 寸显示器 ¥1299.00 结果：\[机械键盘 ¥299.00, 27 寸显示器 ¥1299.00\]

== 实验二：sorted 必须先收齐上游的全部元素 进入 sorted 机械键盘

 进入 sorted 无线鼠标 进入 sorted MySQL 必知必会

 离开 sorted MySQL 必知必会 最便宜的：MySQL 必知必会

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

实验一揭示了 Stream 执行的三个关键事实：

1. **逐元素处理（纵向执行）**：机械键盘从源头出来后，一口气走完 filter、map，被收集进结果，然后才轮 到无线鼠标。不是“横向地”一个操作处理完所有元素再交给下一个操作，因此中间操作之间**没有临时集** **合**。这种把多个操作合并到一次遍历中的做法，常被称为操作融合（Operation Fusion）。
2. **过滤掉的元素到此为止**：无线鼠标 99 元没通过 filter，后面的 map 根本没看到它。
3. **短路（Short-circuit）**：拿到 2 个结果后， `limit(2)` 通知上游“够了”，降噪耳机等后 5 个商品**连源头** **都没出**。这就是惰性求值的回报：Stream 知道全部步骤以后才开始干活，所以能在中途停下。

### 12.9.2 有状态操作与“屏障”

实验二中， `sorted` 打破了“逐元素”的节奏：3 个库存大于 100 的商品先全部“进入 sorted”，然后才有 元素“离开 sorted”。道理很简单，不看完所有元素，谁也不知道最便宜的是哪一个。所以 `sorted` 内部会 先把上游元素全部收进一个缓冲区，排好序后再逐个往下游推送；又因为下游的 `limit(1)` 只要 1 个，只有 MySQL 必知必会“离开”了 sorted。

`sorted` 这种必须看完全部元素才能输出的有状态操作像一道屏障（Barrier）：屏障之前的部分要先全部执行 完，而且需要额外的内存保存全部元素。 `distinct` 也是有状态操作，要用一个集合记住出现过的值，但在顺 序流中它遇到新值就立即放行，不必等全部元素到齐。这带来两条实用结论：

- **先 filter 再 sorted**：先把不需要的元素过滤掉， `sorted` 要缓存和比较的元素就少了。把 `sorted` 写在 `filter` 前面，结果相同，代价却更高。
- **无限流不能直接 sorted**： `Stream.iterate(1, n -> n + 1).sorted().limit(3)` 永远得不到结果，因为 `sorted` 要等一个永远等不到的“最后一个元素”，只能不停地缓存元素，直到内存耗尽抛出 `OutOfMemoryError` 。必须先 `limit` 再 `sorted` 。

### 12.9.3 管道是怎样搭起来、又怎样跑起来的 ADVANCED

**深入原理** **用异常栈“透视”Stream 的 Sink 链** 在 `filter(...).map(...)` 管道的 `map` 里故意打印一次调用栈（ `new`

`Throwable().printStackTrace()` ），能看到 JDK 21 中真实的执行路径（从下往上读；省略了最底部 `toList` 与 `main` 的 5 行）：

` java.lang.Throwable:  `在`  map  `中打印调用栈 `at SinkChain.lambda$main$1(SinkChain.java:9)`

```
at java.base/java.util.stream.ReferencePipeline$3$1.accept(ReferencePipeline.java:197)at java.base/java.util.stream.ReferencePipeline$2$1.accept(ReferencePipeline.java:179)at 
java.base/java.util.AbstractList$RandomAccessSpliterator.forEachRemaining(AbstractList.java:722)at java.base/java.util.stream.AbstractPipeline.copyInto(AbstractPipeline.java:509)
at java.base/java.util.stream.AbstractPipeline.wrapAndCopyInto(AbstractPipeline.java:499)at java.base/java.util.stream.AbstractPipeline.evaluate(AbstractPipeline.java:575)
```

结合 JDK 源码，整个过程可以概括为下面几步：

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

**搭建阶段**

stream() 创建 Head，每个中间操作 new 一个新阶段对象，彼此链接成链表 调用终端操作 toList()

**包装 Sink**

wrapSink 从最后一个阶段往前，把每个阶段包装成一个 Sink（接收器） filterSink 持有 mapSink，mapSink 持有收集结果的 Sink

**推送元素**

copyInto 让数据源的 Spliterator 调用 forEachRemaining，逐个把元素推给第一个 Sink

**逐级传递**

ReferencePipeline$2$1（filter）判断通过才调用下游 ReferencePipeline$3$1（map）的 accept

**短路时**

改走 copyIntoWithCancel：每推一个元素前检查 cancellationRequested，limit 够数就停

所以“中间操作只是记录”在代码层面的含义是：调用 `filter` 时只是创建了一个阶段对象并把你的 Lambda 存进去；真正的循环只有一个，就是数据源 `Spliterator` （可拆分迭代器，12.10 节的并行流 就靠它拆分数据）的那次遍历，每个元素沿着 Sink 链一路调用下去。带 `limit` 的管道再打印一次调用 栈，会看到 `forEachRemaining` 换成了 `tryAdvance` 、 `forEachWithCancel` 和 `copyIntoWithCancel` ，这 就是短路的实现。

每个阶段还带有一组标志位（Stream Flags），例如 `SIZED` （已知元素个数）、 `SORTED` 、 `DISTINCT` 。 管道据此做优化：源头是 `List` 、中间只有 `map` 、 `peek` 、 `sorted` 这类不改变元素个数的操作时，流是 `SIZED` 的（ `filter` 、 `flatMap` 、 `distinct` 会去掉这个标志）， `count()` 直接返回列表大小，**整条管道** **根本不执行**（JDK 9 起）。这意味着 `list.stream().peek(...).count()` 中的 `peek` 可能一行都不打 印，练习 12-6 会让你验证。这也是“不要在 `peek` 里写业务逻辑”的原因之一：它是否执行、执行几 次，都取决于管道的优化。

### 12.10 并行流 parallelStream 的风险 ADVANCED

### 12.10.1 并行流是怎样工作的

把 `list.stream()` 换成 `list.parallelStream()` ，或者在任意流上调用 `.parallel()` ，就得到一个并行流 （Parallel Stream）。它借助数据源的 `Spliterator` 把数据一分为二、二分为四，交给多个线程同时处理， 最后再把各部分的结果合并起来：

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 数据源：10000 个元素

### trySplit 拆分 trySplit 拆分

### 前 5000 个 后 5000 个

### 0 到 2499 2500 到 4999 5000 到 7499 7500 到 9999 调用线程 main worker-1 worker-2 worker-3

### 逐级合并各部分的结果

干活的线程来自 ForkJoinPool.commonPool() ，这是整个 JVM 共享的一个公共线程池，默认线程数为“CPU 核数 - 1”，调用并行流的线程自己也会参与计算。ForkJoinPool 的每个工作线程都有自己的任务队列，做完 自己的任务后会去别的线程的队列里“偷”任务来做，这叫工作窃取（Work Stealing），它让拆分出来的大 小不一的子任务在线程之间自动均衡。第 16 章 16.12.3 节会从线程池的角度再讨论 commonPool 的局限， 这里先看并行流在后端代码中会带来哪些风险。

**ParallelRiskDemo.java** **Java**

import java.util.ArrayList; import java.util.List;

import java.util.Set; import java.util.TreeSet;

import java.util.concurrent.ForkJoinPool; import java.util.stream.IntStream;

public class ParallelRiskDemo { public static void main(String\[\] args) {

 System.out.println("CPU 核数 " + Runtime.getRuntime().availableProcessors() + "，公共池并行度 " + ForkJoinPool.commonPool().getParallelism());

 _// 1. 谁在干活：调用线程（main）+ 公共 ForkJoinPool 的工作线程_ Set\<String\> threads = new TreeSet\<\>(IntStream.range(0, 1\_000).parallel()

 .mapToObj(i -\> Thread.currentThread().getName()).toList()); System.out.println("参与的线程共 " + threads.size() + " 个，包括 main？"

 + threads.contains("main") + "，例如 " + threads.iterator().next());

 _// 2. 错误：多个线程同时往同一个 ArrayList 里 add_ for (int round = 1; round \<= 3; round++) {

 List\<Integer\> unsafe = new ArrayList\<\>(); try {

 IntStream.range(0, 10\_000).parallel().forEach(unsafe::add); System.out.println("第 " + round + " 轮：期望 10000，实际 " + unsafe.size()); } catch (ArrayIndexOutOfBoundsException e) {

 System.out.println("第 " + round + " 轮：" + e); }

 }

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

 ` // 3.  `_正确：不共享可变状态，让_`  Stream  `_自己收集结果_ `List<Integer> safe = IntStream.range(0`, `10_000).parallel().boxed().toList();`

`         System.out.println("toList  `收集："`  + safe.size() +  `" 个，最后一个是 "`  + safe.get(9_999)); ` }

```
}
```

在作者的 24 核电脑上某一次的运行结果（核数、线程数和第 2 部分的数字每次运行、每台电脑都可能不 同）：

` CPU  `核数`  24 `，公共池并行度`  23 ` 参与的线程共`  17  `个，包括`  main `？`true`，例如`  ForkJoinPool.commonPool-worker-1 `

第`  1  `轮：`java.lang.ArrayIndexOutOfBoundsException` 第`  2  `轮：期望`  10000 `，实际`  1906 `

第`  3  `轮：`java.lang.ArrayIndexOutOfBoundsException` ` toList  `收集：` 10000  `个，最后一个是`  9999 `

### 12.10.2 风险一：共享可变状态

第 2 部分的结果触目惊心：10000 个元素只剩不到两千个，有两轮干脆抛出了异常。原因在第 9 章讲过的 `ArrayList.add` 的实现里：“把元素放进 `elementData[size]` ，再 `size++` ”不是原子操作，多个线程同时执 行时，会互相覆盖同一个位置、丢失 `size` 的更新，甚至在一个线程扩容的同时，另一个线程往旧数组的末尾 之外写数据，于是抛出 `ArrayIndexOutOfBoundsException` 。这就是第 16 章要系统讲解的竞态条件（Race Condition）。

异常信息里没有下标，是因为并行流把工作线程中抛出的异常重新包装后才抛给调用线程，原始信息在 `e.getCause()` 里，类似 `Index 561 out of bounds for length 549` 。排查并行流的异常时，记得看 cause。 第 3 部分是正确做法：**不要在并行流的 Lambda 里修改共享的集合或变量**，让 `toList()` 、 `collect` 去收集 结果。收集器在并行时会为拆分出来的每一段数据准备独立的容器（supplier），各自累加 （accumulator），最后用 combiner 合并，整个过程不需要加锁，而且 `toList()` 的结果仍然保持原来的顺 序。同样的错误换成 `HashMap.merge` ，会得到更诡异的结果：总数不对、偶尔抛出

`ConcurrentModificationException` （练习 12-17）。

### 12.10.3 风险二：公共线程池被拖垮

`commonPool` 是 JVM 级别共享的：同一个应用里所有的并行流，以及没有指定线程池的 `CompletableFuture.supplyAsync` （第 16 章），默认都用它。在 Web 后端中这会带来连锁反应：

1. 某个接口在并行流里调用外部接口或查询数据库，每个工作线程都阻塞着等待 I/O；
2. 公共池的工作线程（上例的 24 核电脑上只有 23 个）很快被占满，其他请求里的并行流和异步任务只能 排队等待空闲线程；并行流的调用线程（Tomcat 的请求线程）会自己承担大部分计算，“并行”退化成 了串行，还多了拆分合并的开销；
3. 整个服务的响应时间一起变长，而 CPU 使用率却很低，看监控时很难第一时间想到是并行流。

**开发者思维** **为什么 Web 后端要慎用并行流？** Web 服务器本身就是“并行”的：Tomcat 用一个线程池同时处理几百个请求（第 16 章），每个请求 一个线程。系统繁忙时，CPU 已经被这些请求线程占满，在单个请求内部再并行，不会让整体吞吐量变 高，只会多出线程切换与任务拆分合并的开销，还把所有请求绑在了同一个公共线程池上。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

真正需要在一个请求里并发调用多个下游服务时（比如商品详情页同时查价格、库存、评价），应该用 `CompletableFuture` 加上**专门配置的线程池**（第 16 章 16.15 节），让不同业务互相隔离、线程数可 控、可以监控。并行流更适合离线批处理、数据分析这类 CPU 密集、独占机器资源的场景。

### 12.10.4 风险三：顺序与归约

- `forEach` **不保证顺序**：并行流的 `forEach` 按“哪个线程先处理完”执行， `IntStream.rangeClosed(1,` `8).parallel().forEach(...)` 打印出来可能是 `6 3 7 5 2 8 1 4` 。需要按原顺序处理时用 `forEachOrdered` ，但这会抵消大部分并行的好处。 `findAny` 在并行时每次可能返回不同的元素，需要“第 一个”时用 `findFirst` 。
- `reduce` **的初始值必须是真正的“单位元”**：并行时数据被拆成多段，每段都会用一次初始值。 `IntStream.range(0, 100).reduce(10, Integer::sum)` 顺序执行得到 4960（只多加了一次 10），改成并 行后在作者的电脑上得到 5950；对 1 到 100 这 100 个 BigDecimal 求和时误用 `BigDecimal.ONE` 当初始 值，顺序流得到 5051，并行流得到 5150（正确答案是 5050）。所以求和的初始值只能是 0 （ `BigDecimal.ZERO` ），累加函数还必须满足结合律（Associativity）。

**警告** **不要在 Web 请求中随手把 stream() 改成 parallelStream()** “改一个单词就能变快”是并行流最危险的地方。上线前请确认四件事：数据量足够大（通常至少上万 个元素）；每个元素的计算是 CPU 密集的，**没有任何 I/O**；Lambda 没有副作用，不修改共享状态；数 据源容易拆分（ `ArrayList` 、数组、 `IntStream.range` 拆分得好； `LinkedList` 、 `Stream.iterate` 、 `BufferedReader.lines()` 拆分得差）。最后，用压测或 JMH（Java 微基准测试工具）证明它确实更 快。四条中有一条不满足，就用普通的 `stream()` 。

### 12.11 后端数据处理实战 MUST KNOW

### 12.11.1 场景：从数据库实体到接口返回值

前面的例子都是“为了演示某个操作”而写的，这一节把它们放回真实的后端场景。数据库查出来的是实体 （Entity），而接口返回给前端的应该是 DTO：只包含前端需要的字段、字段名和格式为接口设计。下面的

| `BackendPracticeDemo` |  一次演示 6 个最常见的数据处理任务： |
| --- | --- |
| `BackendPracticeDemo.java` | **Java** |
| `import` `static` | `  java.util.stream.Collectors.*; ` |

```
import java.math.BigDecimal;import java.util.Collection;
import java.util.Comparator;import java.util.EnumMap;
import java.util.List;import java.util.Map;
import java.util.Set;
import java.util.TreeMap;
import java.util.function.BinaryOperator;import java.util.function.Function;
public class BackendPracticeDemo {
```

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

 _// ===== 返回给前端的 DTO（第 31、32 章）=====_ record ProductResponse(Long id, String name, BigDecimal price, boolean inStock) { static ProductResponse from(Product p) {

 return new ProductResponse(p.id(), p.name(), p.price(), p.stock() \> 0); }

 }

 record OrderItemResponse(String productName, BigDecimal unitPrice, int quantity, BigDecimal subtotal) {

 static OrderItemResponse from(OrderItem i) { return new OrderItemResponse(i.productName(), i.unitPrice(), i.quantity(), i.subtotal());

 } }

 record OrderResponse(String orderNo, OrderStatus status, BigDecimal totalAmount, List\<OrderItemResponse\> items) { }

 record ProductSales(Long productId, int quantity) { }

 _/\*\* 模拟 OrderItemMapper：SELECT ... WHERE order\_id IN (...)，并记录查询次数 \*/_ static int queryCount = 0;

 static List\<OrderItem\> findItemsByOrderIds(Collection\<Long\> orderIds) { queryCount++;

 return MallData.orderItems().stream() .filter(i -\> orderIds.contains(i.orderId())).toList(); }

 public static void main(String\[\] args) { List\<Product\> products = MallData.products();

 List\<Order\> orders = MallData.orders();

 _// 1. Entity → DTO：只暴露前端需要的字段，库存数量变成“是否有货”_ List\<ProductResponse\> onSale = products.stream()

 .filter(p -\> p.status() == ProductStatus.ON\_SALE) .map(ProductResponse::from)

 .toList(); System.out.println("1. 在售 " + onSale.size() + " 个，例如 " + onSale.get(3));

 _// 2. 订单列表：一次查出本页订单的全部明细，按 orderId 分组后组装 OrderResponse_ List\<Order\> orderPage = orders.subList(0, 3);

 List\<Long\> orderIds = orderPage.stream().map(Order::id).toList(); Map\<Long, List\<OrderItemResponse\>\> itemsByOrderId = findItemsByOrderIds(orderIds) .stream()

 .collect(groupingBy(OrderItem::orderId, mapping(OrderItemResponse::from, toList()))); List\<OrderResponse\> responses = orderPage.stream()

 .map(o -\> new OrderResponse(o.orderNo(), o.status(), o.totalAmount(), itemsByOrderId.getOrDefault(o.id(), List.of()))) .toList();

 System.out.println("2. 组装 " + responses.size() + " 个订单，明细只查询了 " + queryCount + " 次");

 responses.forEach(r -\> System.out.println(" " + r.orderNo() + " " + r.status() + " " + r.items().stream().map(OrderItemResponse::productName).toList()));

 _// 3. 按状态汇总金额：EnumMap 保证按枚举声明顺序输出_ Map\<OrderStatus, BigDecimal\> amountByStatus = orders.stream() .collect(groupingBy(Order::status, () -\> new EnumMap\<\>(OrderStatus.class), reducing(BigDecimal.ZERO, Order::totalAmount, BigDecimal::add))); System.out.println("3. 各状态金额：");

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

 amountByStatus.forEach((status, amount) -\> System.out.println(" " + status + " = " + amount));

 _// 4. 销量 Top 5：只统计计入销售额的订单，销量相同按商品 id 升序_ Set\<Long\> salesOrderIds = orders.stream()

 .filter(o -\> o.status().countsAsSales()) .map(Order::id).collect(toSet());

 Map\<Long, String\> nameById = products.stream() .collect(toMap(Product::id, Product::name)); List\<String\> top5 = MallData.orderItems().stream() .filter(i -\> salesOrderIds.contains(i.orderId())) .collect(groupingBy(OrderItem::productId, summingInt(OrderItem::quantity))) .entrySet().stream()

 .map(e -\> new ProductSales(e.getKey(), e.getValue())) .sorted(Comparator.comparingInt(ProductSales::quantity).reversed() .thenComparing(ProductSales::productId)) .limit(5)

 .map(s -\> nameById.get(s.productId()) + "×" + s.quantity()) .toList();

 System.out.println("4. 销量 Top 5：" + top5);

 _// 5. 去重：distinct 按 equals 去重；按某个字段去重用 toMap + 合并函数_ List\<Long\> buyers = orders.stream().map(Order::userId).distinct().toList(); Map\<Long, Order\> latestByUser = orders.stream() .collect(toMap(Order::userId, Function.identity(), BinaryOperator.maxBy(Comparator.comparing(Order::createdAt)), TreeMap::new));

 System.out.println("5. 下单用户 " + buyers + "，各自最近一单的 id " + latestByUser.values().stream().map(Order::id).toList());

 _// 6. flatMap 展开标签：在售商品中出现最多的 3 个标签_ Map\<Long, List\<String\>\> tags = MallData.productTags(); List\<String\> hotTags = products.stream()

 .filter(p -\> p.status() == ProductStatus.ON\_SALE) .flatMap(p -\> tags.getOrDefault(p.id(), List.of()).stream()) .collect(groupingBy(Function.identity(), counting())) .entrySet().stream()

 .sorted(Map.Entry.\<String, Long\>comparingByValue().reversed() .thenComparing(Map.Entry.comparingByKey())) .limit(3)

 .map(e -\> e.getKey() + "(" + e.getValue() + ")") .toList();

 System.out.println("6. 热门标签：" + hotTags); }

}

### 运行结果：

1. 在售 7 个，例如 ProductResponse\[id=4, name=降噪耳机, price=899.00, inStock=false\]
2. 组装 3 个订单，明细只查询了 1 次 20260301083015123482913 PAID \[机械键盘, 无线鼠标\]

 20260301091240456105827 COMPLETED \[27 寸显示器, 显示器支架\] 20260301130509789730164 CANCELLED \[降噪耳机\]

3. 各状态金额： PENDING\_PAYMENT = 99.00

 PAID = 1718.00 SHIPPED = 357.00

 COMPLETED = 3056.00 CANCELLED = 899.00

 REFUNDED = 318.00

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

4. 销量`  Top 5 `：\[无线鼠标` ×5,  `机械键盘` ×4, MySQL  `必知必会` ×4, Java  `核心技术` ×3, 27  `寸显示器`×2]`
5. 下单用户`  [1001, 1002, 1003, 1004] `，各自最近一单的`  id [8, 5, 7, 9] `
6. 热门标签：\[办公` (4),  `热销` (3),  `图书`(2)]`

下面逐个任务解读。

### 12.11.2 Entity → DTO 转换

任务 1 是后端代码里出现频率最高的一行 Stream： `map(ProductResponse::from)` 。转换逻辑写在 DTO 的静 态工厂方法 `from` 中，Stream 只负责“对每个元素调用它”。 `ProductResponse` 没有 `stock` 字段，只有 `inStock` ：前端只需要显示“有货/缺货”，精确库存属于运营数据，不应该暴露给所有用户。

**开发者思维** **为什么不直接把实体返回给前端？**

直接返回 `Product` 看起来省事，但会带来三个问题：一是**泄露数据**，实体里的库存、成本价、商家 id、

乐观锁版本号都会被序列化成 JSON；二是**耦合**，数据库表一改字段名，接口格式跟着变，前端随之出 错；三是**格式不合适**，前端要的“是否有货”“状态的中文名”需要计算，实体里没有。所以分层架构 的约定是：Mapper 层处理实体，Controller 层返回 DTO，转换发生在 Service 层（第 32 章）。 Stream 的 `map` 让这个转换只需要一行。

### 12.11.3 按 orderId 分组明细：为解决 N+1 查询做铺垫

任务 2 是订单列表接口的标准写法。如果对每个订单单独查询一次明细，一页 20 个订单就要执行 1 + 20 次

SQL，这就是第 9 章 9.13.1 节提到、第 24、38 章将正式解决的 N+1 查询问题。正确的做法是“批量查 询，内存组装”：

**查询本页订单**

1 次 SQL：SELECT ... FROM orders LIMIT ...

map(Order::id).toList()

**收集订单 id**

\[1, 2, 3\]

1 次 SQL：WHERE order\_id IN (1, 2, 3)

**本页全部明细**

5 条 OrderItem

groupingBy(OrderItem::orderId, mapping(OrderItemResponse::from, toList()))

**按订单分组**

map(o -\> new OrderResponse(..., itemsByOrderId.getOrDefault(o.id(), List.of())))

**组装结果**

几个细节决定了这段代码在生产环境是否可靠：

`groupingBy` 的下游用了 `mapping(OrderItemResponse::from, toList())` ，分组的同时完成了明细的

Entity → DTO 转换，不必再遍历一次。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

- 组装时用 `getOrDefault(o.id(), List.of())` ：一个订单如果没有明细（数据异常或者被过滤掉了），得 到的是空列表而不是 `null` ，前端拿到的是 `"items": []` 。
- 最后一步遍历的是 `orderPage` 而不是分组结果，所以**订单的顺序与分页查询的顺序一致**； `groupingBy` 默 认返回的 `HashMap` 是无序的，不能直接拿来当列表顺序。

同样的套路也适用于“明细 → 商品”：先用 `toCollection(LinkedHashSet::new)` 收集去重后的 productId，批量查询商品，再用 `toMap(Product::id, Function.identity())` 建立查找表。练习 12-13 会让 你用 Stream 重写第 9 章的 `OrderAssembleDemo` 。

### 12.11.4 订单统计：按状态汇总金额与销量 Top 5

**任务 3** 用 `groupingBy` 的三参数版本： `EnumMap` 让结果按枚举声明顺序排列， `reducing(BigDecimal.ZERO,` `Order::totalAmount, BigDecimal::add)` 对每个状态的订单金额求和。 `reducing` 的三个参数分别是初始值、 “从元素中取出要归约的值”的函数、合并函数，与 12.8.2 节的 `map` 加 `reduce` 是同一件事的收集器版本。 **任务 4** 是一条“两段式”管道：第一段 `collect(groupingBy(..., summingInt(...)))` 得到 `Map<`商品`  id,  `销 量\> ；第二段对这个 Map 的 `entrySet()` 再开一个流，排序、取前 5 个。几个要点：

- **先过滤再统计**：取消、退款、待支付的订单不算销量，所以先用 `countsAsSales()` 选出有效订单的 id， 放进 `Set` 中， `contains` 是 O(1)（第 9 章）。
- **把** `Map.Entry` **转成有名字的 record**： `ProductSales::quantity` 比 `Map.Entry::getValue` 好懂得多，排 序规则也能写得更自然。
- **排序要有兜底字段**：机械键盘和 MySQL 必知必会都卖了 4 件， `thenComparing(ProductSales::productId)` 保证每次结果都一样。没有兜底字段时，相同销量的商品谁先 谁后取决于 HashMap 的遍历顺序，排行榜可能“自己会动”。
- 商品名从 `nameById` 查找表中取，而不是对每个商品查一次数据库。

### 12.11.5 去重：按对象去重与按字段去重

`distinct()` 依据 `equals` 去重，适合“值本身就是要去重的东西”，比如 userId。但另一类需求是“按某个 字段去重，并决定保留哪一个对象”，比如“每个用户只保留最近的一笔订单”， `distinct` 做不到，因为两 笔订单的 `equals` 本来就不相等。

标准写法是任务 5 中的 `toMap(`按什么去重` , Function.identity(),  `冲突时保留谁` , Map  `工厂) ：key 是去重依 据 userId，value 是订单本身，合并函数 `BinaryOperator.maxBy(Comparator.comparing(Order::createdAt))` 表示 key 冲突时保留创建时间更晚的那个。结果中 1001 用户有订单 1、3、8 三笔，留下的是最晚的订单 8。

网上还流传一种写法： `filter(o -> seen.add(o.userId()))` ，借助外部的 `Set` 判断是否第一次出现。它能工 作，但这是一个带状态的 Lambda：保留的是“遍历时先遇到的”而不是你指定的那个，在并行流中还有线 程安全问题。优先使用 `toMap` 加合并函数，规则写在明面上。

### 12.11.6 flatMap 展开标签

任务 6 与 12.6.3 节的图解对应： `flatMap` 把每个在售商品展开成它的标签流， `groupingBy(Function.identity(), counting())` 统计每个标签出现的次数，最后取出现最多的 3 个。这次排 序直接使用了 `Map.Entry` 自带的比较器： `Map.Entry.<String, Long>comparingByValue()` 中的 `<String,`

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

`Long>` 是第 10 章介绍的类型见证（type witness），用来显式指定类型参数，因为后面紧跟着 `.reversed()` ，编译器无法从上下文推断出 Entry 的类型，必须手动告诉它。对比任务 4 的写法，你可以体 会到“转成 record 再排序”为什么更易读。

**警告** **不要把整张表搬进内存用 Stream 统计** 本节所有统计都建立在“数据已经在内存里”的前提上，例如一次请求查出的一页订单。如果需求是 “统计全站各状态的订单金额”，正确做法是让数据库用 `GROUP BY status` 和 `SUM(total_amount)` 算好 （第 20、21 章），只把几行结果返回给 Java。把 100 万笔订单 `SELECT *` 到内存再 `groupingBy` ，会 让接口变慢几个数量级，还可能触发 `OutOfMemoryError` （第 15 章）。数据库擅长集合运算，Stream 擅长对已经在手里的数据做转换和组装，两者各司其职。

### 12.12 何时不用 Stream MUST KNOW

### 12.12.1 可读性：不要为了“一行流”而写 Stream

Stream 的优势是“声明式、可读”，一旦写出来反而更难读，就失去了意义。下面几类场景，普通循环通常 更清楚：

| **场景** | **为什么循环更好** |
| --- | --- |
| 需要中途 `break` 、 `continue` 或`return` | Stream 只有 `limit` 、 `takeWhile` 、 `anyMatch` 等少数几种提前结束的方式 |
| 需要下标，或者同时遍历两个列表 | Stream 没有“当前下标”，只能用 `IntStream.range` 绕一圈 |
| 一次遍历要同时更新多个结果 | 循环里可以一次累加三个变量，Stream 要么遍历三次，要么写复杂的自定义收集器 |
| 逻辑分支多、每一步都要处理异常 | 一个十几行的 Lambda 比循环更难读 |
| 需要逐个修改对象的状态 | 循环里的“改”一目了然，Stream 中的副作用容易被优化掉（见 12.12.4） |

例如校验下单请求时，要告诉用户“第几个商品”出了什么问题，并且遇到第一个错误就停止：

**Java**

```
for (int i = 0; i < items.size(); i++) {    OrderItemRequest item = items.get(i);
```

 `if (item.quantity() > MAX_QUANTITY) {` `throw` `new` `IllegalArgumentException`("第 "`  + (i + 1) +  `" 个商品的购买数量超过上限"`);` }

 ` // ...  `_其他校验_ }

这段代码用 Stream 也能写，但需要 `IntStream.range` 配合 `filter` 和 `findFirst` ，再把下标取回来，可读 性反而更差。真实项目中这里会抛出第 11 章的业务异常 `BusinessException` 。

### 12.12.2 调试：异常栈里的 lambda$main$1 是谁

Stream 出错时，异常栈里有大量 JDK 内部的调用，例如 12.9 节看到的 `ReferencePipeline$3$1.accept` 、 `AbstractPipeline.copyInto` 。读这种异常栈有三个技巧：

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

1. **找自己的类名**：从上往下找第一个属于你的代码的帧， `SinkChain.lambda$main$1(SinkChain.java:9)` 表 示“ `SinkChain` 类 `main` 方法里的某个 Lambda，第 9 行”。编号由编译器分配，不必记，看行号就行。
2. **看最后一个自己的帧**：它通常是终端操作所在的那一行，告诉你是哪条管道出的错。
3. **把复杂的 Lambda 抽成有名字的方法**：异常栈里会出现 `ProductService.isVisible(...)` 这样有意义的 名字，断点也更好打。

IntelliJ IDEA 为 Stream 提供了专门的调试工具：在包含 Stream 的那一行打断点，调试暂停后点击调试窗口 工具栏中的 **Trace Current Stream Chain** 按钮，IDEA 会把整条管道每一步的输入和输出画成表格，哪个元 素在哪一步被过滤掉、 `map` 之后变成了什么，一眼就能看到（练习 12-18）。在 Lambda 内部打断点时， IDEA 会询问断点停在整行还是停在 Lambda 里面，选择后者即可。

### 12.12.3 受检异常：Lambda 里的 IOException 怎么办

`Function.apply` 、 `Predicate.test` 等方法都没有声明 `throws` ，所以 Lambda 里不能抛出受检异常（第 11 章）。批量读取商品描述文件时就会撞上这个限制：

`ImportDescriptions.java`**（节选）** **Java** `List<String> texts = files.stream()`

`         .map(path -> Files.readString(path))       `` //  `_读取每个商品的描述文件_ `         .toList(); `

` ImportDescriptions.java:9:  `错误: 未报告的异常错误` IOException;  `必须对其进行捕获或声明以便抛出 `                 .map(path -> Files.readString(path))      //  `读取每个商品的描述文件

 ^ ` 1  `个错误

英文信息是 `unreported exception IOException; must be caught or declared to be thrown` ；写成方法引 用 `map(Files::readString)` 时，信息变为“函数表达式中抛出的类型 IOException 不兼容” （ `incompatible thrown types IOException in functional expression` ）。注意，给 `main` 方法加上 `throws` `IOException` 也没用：异常是在 Lambda 的函数体里抛出的，而这个函数体实现的是 `Function.apply` 。 有三种解决办法：

1. **改用循环**，在方法签名上声明 `throws IOException` ，让调用方处理。逻辑简单时，这往往是最清楚的。
2. **在一个辅助方法中把受检异常转换为非受检异常**，保留原始异常作为 cause（第 11 章的异常链）：

**Java**

```
private static String readDescription(Path path) {    try {
        return Files.readString(path);    } catch (IOException e) {
```

 `throw` `new` `UncheckedIOException`("读取商品描述失败："`  + path, e); ` }

} ` //  `_使用：_`files.stream().map(ImportDescriptions::readDescription).toList();`

3. **业务异常本来就应该是非受检的**：MiniMall 的 `BusinessException` 继承自 `RuntimeException` （第 11 章），在 Lambda 中可以直接抛出。练习 12-16 演示了“旧代码把业务异常设计成受检异常”在 Stream 中造成的麻烦。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 12.12.4 副作用：不要在 map 里修改外部状态

**调试训练** **缺货提醒“偶尔”收不到** **现象（Symptom）**：首页展示前 3 个商品，开发者在生成商品卡片的 `map` 里“顺便”把缺货商品记下 来，用于给运营发补货提醒。上线后发现降噪耳机明明库存为 0，补货提醒却从来没有它。 **错误信息（Error Message）**：程序没有报错，输出的数据是错的：

首页商品：` 3  `个 需要补货：`[]`

有 bug 的代码（Broken Code）：

`SideEffectBug.java`**（节选）** **Java** `List<String> soldOut = new` ` ArrayList<>();           `` //  `_顺便收集售罄商品，用于提醒补货_ `List<ProductCard> firstPage = MallData.products().stream()`

```
        .map(p -> {
            if (p.stock() == 0) {
```

`                 soldOut.add(p.name());               `` //  `_在_`  map  `_里修改外部状态_ }

```
            return new ProductCard(p.id(), p.name());        })
```

`         .limit(3 `) ` //  `_首页只展示_`  3  `_个_ `         .toList(); `

**可能原因（Possible Causes）**：1. 库存数据本身不对；2. 判断条件写错；3. `map` 中的代码根本没有对 所有商品执行。

**排查过程（Investigation）**：1. 单独打印降噪耳机的库存，确认为 0，排除原因 1；2. 在 `soldOut.add` 处打断点，发现断点一次都没有停下；3. 在 `map` 的第一行加 `System.out.println(p.name())` ，只打印 出前 3 个商品。回想 12.9 节： `limit(3)` 拿够 3 个元素后就短路了，排在第 4 位的降噪耳机从未进入 `map` 。

**根本原因（Root Cause）**：Stream 的中间操作只对“终端操作真正需要的元素”执行。把副作用 （Side Effect）塞进 `map` ，等于把业务逻辑的执行与否交给了 `limit` 等优化去决定；换成并行流， `soldOut.add` 还会遇到 12.10 节的线程安全问题。

**修复（Fix）**：两件事分开做，每条管道只负责计算一个结果：

**Java**

```
List<ProductCard> firstPage = MallData.products().stream()
        .limit(3).map(p -> new ProductCard(p.id(), p.name())).toList();
```

`List<String> soldOut = MallData.products().stream()` `         .filter(p -> p.stock() == 0).map(Product::name).toList();    ``// [`_降噪耳机\]_

**预防（Prevention）**： `filter` 、 `map` 中的 Lambda 应当是无副作用的纯函数（Pure Function）：只 根据参数计算返回值，不修改任何外部变量、集合或数据库。需要副作用时放在终端操作 `forEach` 中， 并且确保那条管道会处理所有需要处理的元素。 `peek` 只用于调试打印。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 12.12.5 选择指南

| **场景** | **推荐** |
| --- | --- |
| 过滤、转换、排序、分组、统计一组已在内存中的数据 | Stream |
| Entity → DTO、构建查找表、按 id 分组组装 | Stream |
| 需要提前退出、需要下标、一次遍历更新多个结果 | 循环 |
| 每一步都可能抛出受检异常 | 循环，或者先转换异常 |
| 逐个修改对象状态、调用有副作用的外部服务 | 循环或 `forEach` |
| 统计全表数据 | SQL 的 `GROUP BY` 、 `SUM` 、 `COUNT` |
| Web 请求中的“并行加速” | 带专用线程池的 `CompletableFuture` ，不用 `parallelStream` |

**开发者思维** **Stream 比循环慢吗？** 在微基准测试中，一个极其简单的求和，手写的 `for` 循环通常比 Stream 略快：Stream 要创建管道对 象、经过几层 Sink 调用，JIT 编译器也未必能把它优化得和循环一样彻底。但在后端代码中，一次接口 调用的耗时主要花在数据库查询、网络 I/O 和序列化上，处理几十、几百个元素的 Stream 和循环的差 别通常只有微秒级，远小于一次 SQL 的毫秒级。

所以选择的依据首先是**可读性和正确性**，其次才是性能。只有当性能分析工具（第 59 章）证明某段 Stream 就是热点时，才值得为它改写。反过来，“循环更快”也不能成为把所有代码都写成三层嵌套循 环的理由。

### 12.13 本章练习

代码阅读题和调试练习中的程序只列出了 `main` 方法体或关键片段，省略了 `import` 语句与类声明。动手运行 时请补全，并与 12.1.1 节的公共数据文件放在同一目录。

### 一、概念题

**练习 12-1**　判断下列说法是否正确，并说明理由：（1）Lambda 是匿名内部类的语法糖，编译后同样会生 成 外部类`$1.class` ；（2）在 Lambda 的函数体中， `this` 指向外层类的对象；（3）只要接口中只有一个方 法，就能用 Lambda 实现它；（4）有两个抽象方法的接口，只能用匿名内部类或普通实现类来实现。 **练习 12-2**　下面 5 个接口中，哪些是函数式接口？说明理由。

**Java**

```
interface A { boolean test(String s); boolean equals(Object o); }
interface B { void run(); default void log() { } static B noop() { return () -> { }; } }interface C extends A { }
interface D { }
interface E extends A { boolean check(String s); }
```

**练习 12-3**　写出下列方法引用属于四种形式中的哪一种、等价的 Lambda 是什么，并为每一个写出一个能 作为目标类型的函数式接口： `String::isBlank` 、 `cache::containsKey` （ `cache` 的类型是 `Map<Long,` `Product>` ）、 `HashSet::new` 、 `Order::totalAmount` 、 `System.out::println` 、 `BigDecimal::add` 。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

**练习 12-4**　说明中间操作与终端操作的区别。再把下列操作分成“无状态中间操作”“有状态中间操作” “终端操作”三类，并标出其中的短路操作： filter 、 sorted 、 count 、 limit 、 map 、 anyMatch 、 distinct 、 collect 、 findFirst 、 skip 、 flatMap 、 forEach 。 **练习 12-5**　effectively final 规则为什么存在？为什么 Lambda 可以修改外部对象的字段，却不能给外部的 局部变量重新赋值？“允许修改字段”是否意味着在 Lambda 中修改字段是安全的？

## 二、代码阅读题

### 练习 12-6　写出下面程序的输出，并解释为什么两个 count() 的“打印行为”不同。

**Ex1206.java（main 方法）** **Java**

List\<Product\> products = MallData.products(); long a = products.stream()

 .peek(p -\> System.out.println("A " + p.id())) .count();

long b = products.stream() .filter(p -\> p.stock() \> 100)

 .peek(p -\> System.out.println("B " + p.id())) .count();

System.out.println(a + " " + b);

### 练习 12-7　写出下面程序的完整输出，注意每一行出现的先后顺序。

**Ex1207.java（main 方法）** **Java**

List\<Integer\> result = Stream.of(5, 3, 8, 1, 9, 2) .filter(n -\> {

 System.out.println("filter " + n); return n \> 2;

 }) .map(n -\> {

 System.out.println("map " + n); return n \* 10;

 }) .limit(2)

 .toList(); System.out.println(result);

### 练习 12-8　写出下面程序的输出，重点说明第 3 行两个 Map 的区别。

**Ex1208.java（main 方法）** **Java**

List\<String\> words = List.of("java", "spring", "jvm", "sql", "redis", "jdbc"); Map\<Integer, Long\> byLength = words.stream()

 .collect(Collectors.groupingBy(String::length, TreeMap::new, Collectors.counting()));

Map\<Boolean, List\<String\>\> byPrefix = words.stream() .collect(Collectors.partitioningBy(w -\> w.startsWith("j"))); Map\<Boolean, List\<String\>\> emptyPartition = words.stream()

 .filter(w -\> w.length() \> 10) .collect(Collectors.partitioningBy(w -\> w.startsWith("j"))); Map\<Integer, List\<String\>\> emptyGroups = words.stream()

 .filter(w -\> w.length() \> 10) .collect(Collectors.groupingBy(String::length));

System.out.println(byLength); System.out.println(byPrefix);

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

System.out.println(emptyPartition + " " + emptyGroups); System.out.println(Stream.\<String\>empty().allMatch(String::isEmpty));

### 练习 12-9　写出下面 4 行的输出，并说出每一行中流的元素类型。

**Ex1209.java（main 方法）** **Java**

List\<List\<String\>\> tagGroups = List.of(List.of("外设", "热销"), List.of("图书"), List.of());

System.out.println(tagGroups.stream().map(List::size).toList()); System.out.println(tagGroups.stream().flatMap(List::stream).toList());

System.out.println(tagGroups.stream().map(List::stream).count()); System.out.println(tagGroups.stream().flatMap(List::stream).count());

## 三、编程练习

### 练习 12-10　订单对账。实现 List\<String\> findMismatches(List\<Order\> orders, List\<OrderItem\>

### items) ，找出 totalAmount 与其明细小计之和不一致的订单，每个返回一行“订单号 订单金额 x，明细合计 y”。用本章数据验证结果为空列表；再把订单 2 的金额改为 1458.10，验证能找出它。要求：金额比较用 compareTo ，没有明细的订单视为明细合计为 0。

**练习 12-11**　商品列表接口。实现 PageResponse\<ProductResponse\> listOnSale(List\<Product\> products, int page, int size) ：只返回在售商品，按价格升序、价格相同按 id 升序；返回第 page 页（从 1 开 始），每页 size 条； total 是筛选后的总条数， totalPages 用第 5 章的分页公式计算。 PageResponse\<T\> 使用全书统一的定义， ProductResponse 使用 12.11 节的定义。验证 page=1, size=3 与 page=3, size=3 的 结果。

### 练习 12-12　分类统计。按 categoryId 升序，输出每个分类中在售商品的个数和最低价的商品，格式如 “分类 10：2 个在售，最低价 无线鼠标 ¥99.00”。要求只用一条 collect ，提示： groupingBy 的下游可以 使用 collectingAndThen 。

### 练习 12-13　用 Stream 重写第 9 章 9.13.1 节的 OrderAssembleDemo ：取本章 MallData.orderItems() 的

### 前 5 条明细，用 toCollection(LinkedHashSet::new) 收集去重后的 productId，用一个模拟的 findByIds(Set\<Long\>) 方法“批量查询”商品并统计查询次数，再用 toMap 建立查找表，输出每条明细的 “订单 id、商品名、数量、小计”。

## 四、调试练习

### 练习 12-14　订单列表页要显示“支付于 xx”，开发者想先建一张“订单 id → 支付时间”的表，程序却抛 出了一个没有任何提示信息的空指针异常。找出原因，给出两种修复方式，并说明各自适合的场景。

**NullValueToMapDemo.java（节选）** **Java**

_// 订单 id → 支付时间，用于在列表页显示“支付于 xx”_ Map\<Long, LocalDateTime\> paidAtById = MallData.orders().stream()

 .collect(Collectors.toMap(Order::id, Order::paidAt)); _// 第 9 行_

Exception in thread "main" java.lang.NullPointerException at java.base/java.util.Objects.requireNonNull(Objects.java:233)

at java.base/java.util.stream.Collectors.lambda$uniqKeysMapAccumulator$1(Collectors.java:180) ...（省略 7 行 JDK 内部调用）

at NullValueToMapDemo.main(NullValueToMapDemo.java:9)

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 练习 12-15　运营通过 Excel 批量导入商品，导入前系统要先显示一个预览：“每个分类将导入多少个商 品”。测试时一切正常，某天导入失败了。找出原因并修复，要求修复后的预览既能显示正常分类的数量，又 能把有问题的数据报告给运营。

**NullKeyBug.java（main 方法，第 9～16 行）** **Java**

List\<Product\> products = new ArrayList\<\>(MallData.products()); _// 模拟导入的数据_ _// 运营刚录入的新品还没有选择分类，categoryId 为 null_

products.add(new Product(9L, null, "机械键盘键帽", new BigDecimal("39.00"), 50, ProductStatus.ON\_SALE));

Map\<Long, Long\> countByCategory = products.stream() .collect(Collectors.groupingBy(Product::categoryId, _// 第 14 行_

 Collectors.counting())); System.out.println(countByCategory);

Exception in thread "main" java.lang.NullPointerException: element cannot be mapped to a null key at java.base/java.util.Objects.requireNonNull(Objects.java:259)

at java.base/java.util.stream.Collectors.lambda$groupingBy$53(Collectors.java:1105) ...（省略 7 行 JDK 内部调用）

at NullKeyBug.main(NullKeyBug.java:14)

### 练习 12-16　购物车页面要显示商品名称。旧模块中的 getById 声明了一个受检异常，开发者在 main 上 加了 throws ProductNotFoundException ，编译仍然失败。解释为什么加了 throws 也没用，并给出你认为最 合适的修复。

**CheckedInLambda.java（节选）** **Java**

static class ProductNotFoundException extends Exception { _// 旧模块定义的受检异常_ ProductNotFoundException(Long id) {

 super("商品不存在：id=" + id); }

}

static Product getById(Long id) throws ProductNotFoundException { return MallData.products().stream()

 .filter(p -\> p.id().equals(id)) .findFirst()

 .orElseThrow(() -\> new ProductNotFoundException(id)); }

public static void main(String\[\] args) throws ProductNotFoundException { List\<Long\> cartProductIds = List.of(1L, 3L, 99L);

 List\<String\> names = cartProductIds.stream() .map(id -\> getById(id).name()) _// 第 21 行_

 .toList(); System.out.println(names);

}

CheckedInLambda.java:21: 错误: 未报告的异常错误ProductNotFoundException; 必须对其进行捕获或声明以便抛出 .map(id -\> getById(id).name())

 ^ 1 个错误

### 练习 12-17　为了“加快统计速度”，开发者把计数改成了并行流，结果每次运行都不一样。解释每一种现

### 象，并给出正确的写法。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API **ParallelMapBug.java（main 方法）** **Java** for (int round = 1; round \<= 3; round++) {

 Map\<Integer, Integer\> countByBucket = new HashMap\<\>(); _// 0~9 号分桶的计数_ try {

 IntStream.range(0, 100\_000).parallel() .forEach(i -\> countByBucket.merge(i % 10, 1, Integer::sum));

 int total = countByBucket.values().stream() .mapToInt(Integer::intValue).sum();

 System.out.println("第 " + round + " 轮：期望总数 100000，实际 " + total); } catch (RuntimeException e) {

 System.out.println("第 " + round + " 轮：" + e); }

}

某一次的运行结果：

第 1 轮：期望总数 100000，实际 49847 第 2 轮：java.util.ConcurrentModificationException: java.util.ConcurrentModificationException 第 3 轮：期望总数 100000，实际 50233

### 五、实践任务

**练习 12-18**　用 IntelliJ IDEA 的 Stream 调试器观察管道。在 12.9 节 PipelineTraceDemo 实验一的 List\<String\> result = ... 一行打断点，以调试模式运行，暂停后点击 Trace Current Stream Chain，记 录：（1）每个操作的标签页里分别有几个元素；（2）无线鼠标在哪一步消失；（3）降噪耳机为什么根本没 有出现；（4）切换到 Flat Mode 后看到了什么。把你的观察与 peek 打印的结果对照。 **练习 12-19**　性能实验。分别用 for 循环、 LongStream.rangeClosed(1, N).sum() 、它的并行版本、 Stream.iterate(1L, n -\> n + 1).limit(N).reduce(0L, Long::sum) 以及它的并行版本计算 1 到 N（N = 5000 万）的和，每种方式连续运行 5 次，用 System.nanoTime() 记录耗时。回答：为什么第一次往往最 慢？ iterate 版本为什么比 LongStream 慢一个数量级？它的并行版本为什么可能比顺序版本更慢？这种测 量方法有什么缺陷？

**练习 12-20**　代码评审。从第 9 章迷你项目（内存版商品库存管理）中挑出 5 段遍历集合的代码，逐段判断 “改写为 Stream 是否更好”，改写其中适合的部分，每段用一两句话写明理由。至少要有一段你认为应该保 留循环。

### 12.14 迷你项目：订单数据分析报表

### 12.14.1 需求

运营同学每天早上要看一份订单报表。给定内存中的订单列表和订单明细（本章的 MallData ），用 Stream 计算并在控制台输出一份报表：成交概况、各状态订单数、用户消费排行、热销商品 Top N、按日期统计。 “成交”是指订单状态为已支付、已发货或已完成（ OrderStatus.countsAsSales() ），取消、退款和待支付 的订单不计入销售额。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 12.14.2 功能清单

| **统计项** | **内容** | **规则** |
| --- | --- | --- |
| 成交概况 | 订单总数、成交单数、总销售额、客单价 | 客单价 = 总销售额 / 成交单数，保留两位小数，四舍五入 |
| 各状态订单数 | 6 种状态各有多少单 | 按枚举顺序输出，没有订单的状态显示 0 |
| 用户消费排行 | 每个用户的成交单数与金额 | 金额降序，金额相同按用户 id 升序 |
| 热销商品 Top N | 商品名、销量、销售额 | 销量降序，再按销售额降序，再按商品 id 升序 |
| 按日期统计 | 每天的下单数与成交金额 | 按 `createdAt` 的日期（UTC）分组，日期升序 |

### 12.14.3 技术要求

- 每种统计写成 `OrderReport` 类中的一个方法，返回 record（如 `UserSpending` 、 `ProductSales` 、 `DailyStats` ）或 Map， `main` 方法只负责打印。
- 金额一律使用 `BigDecimal` ，求和用 `reduce` 或 `reducing` ，不得出现 `double` 。
- 所有 Lambda 无副作用；不使用并行流；不使用 `peek` 实现业务逻辑。
- 有顺序要求的 Map 使用 `EnumMap` 或 `TreeMap` ；排序必须有兜底字段，保证结果稳定。

### 12.14.4 实现步骤提示

**构造 OrderReport**

用 countsAsSales 筛出成交订单；用它们的 id 组成 Set，筛出成交明细

后续每个统计方法都复用这两份数据

**成交概况**

成交订单的金额 reduce 求和；divide 时指定 2 位小数与 HALF\_UP

**各状态订单数**

groupingBy + EnumMap + counting，再用 putIfAbsent 补 0

**用户消费排行**

groupingBy(userId) 得到每人的订单列表，转成 UserSpending 后排序

**热销商品**

按 productId 分组明细，计算销量与销售额，三级排序后 limit(n)

**按日期统计**

groupingBy(createdAt 的日期, TreeMap::new, toList())，再分别计数与求和

### 12.14.5 参考实现要点

### 完整参考程序 `OrderReportApp.java` 约 120 行，下面只给出构造器和两个最有代表性的统计方法，其余方法

### 的写法与 12.7、12.11 节一致：

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

**OrderReportApp.java（节选）** **Java**

OrderReport(List\<Order\> orders, List\<OrderItem\> items) { this.orders = List.copyOf(orders);

 this.salesOrders = orders.stream() .filter(o -\> o.status().countsAsSales()).toList(); Set\<Long\> salesIds = salesOrders.stream().map(Order::id).collect(toSet()); this.salesItems = items.stream()

 .filter(i -\> salesIds.contains(i.orderId())).toList(); }

_/\*\* 热销商品 Top N：销量降序 → 销售额降序 → 商品 id 升序 \*/_ List\<ProductSales\> topProducts(int n) {

 return salesItems.stream() .collect(groupingBy(OrderItem::productId))

 .values().stream() .map(list -\> new ProductSales(list.get(0).productId(), list.get(0).productName(),

 list.stream().mapToInt(OrderItem::quantity).sum(), list.stream().map(OrderItem::subtotal) .reduce(BigDecimal.ZERO, BigDecimal::add))) .sorted(Comparator.comparingInt(ProductSales::quantity).reversed() .thenComparing(ProductSales::amount, Comparator.reverseOrder()) .thenComparing(ProductSales::productId)) .limit(n)

 .toList(); }

_/\*\* 按下单日期（UTC）统计下单数与成交金额，日期升序 \*/_ List\<DailyStats\> dailyStats() {

 return orders.stream() .collect(groupingBy(o -\> o.createdAt().toLocalDate(), TreeMap::new, toList())) .entrySet().stream()

 .map(e -\> new DailyStats(e.getKey(), e.getValue().size(), sumAmount(e.getValue().stream()

 .filter(o -\> o.status().countsAsSales()).toList()))) .toList();

}

### 两处设计值得体会：热销商品按 productId 分组后，商品名直接取自明细中的 productName 快照（第 7 章），报表展示的是“下单时的名字”； dailyStats 先按日期分组，再在每一组中分别计算“下单数”（全 部订单）和“成交金额”（只算成交订单），两个指标的口径不同，这正是报表需求中最容易出错的地方。

## 12.14.6 验收标准

1. 用本章数据运行，输出与下面的参考结果完全一致（顺序也要一致）：

===== MiniMall 订单分析报表 ===== 订单总数 9，成交 6 单，总销售额 ¥5131.00，客单价 ¥855.17 -- 各状态订单数

 PENDING\_PAYMENT：1 PAID：3

 SHIPPED：1 COMPLETED：2

 CANCELLED：1 REFUNDED：1

-- 用户消费排行 1. 用户 1003，2 单，¥1955.00

 2. 用户 1002，1 单，¥1458.00

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API `    3.  `用户`  1004 `，` 2  `单，`¥1221.00`

`    4.  `用户`  1001 `，` 1  `单，`¥497.00` ` --  `热销商品`  Top 3 `

 无线鼠标，` 5  `件，`¥495.00` 机械键盘，` 4  `件，`¥1196.00`

`    MySQL  `必知必会，` 4  `件，`¥236.00` ` --  `按日期统计（`UTC`）

`    2026-03-01 `：下单`  3  `单，成交`  ¥1955.00 ` `    2026-03-02 `：下单`  3  `单，成交`  ¥1054.00 `

`    2026-03-03 `：下单`  3  `单，成交`  ¥2122.00 `

2. 三个交叉校验必须成立：各用户金额之和、按日期的成交金额之和都等于总销售额 5131.00；热销商品取 Top 100 时，各商品销售额之和也等于 5131.00。
3. 传入空的订单列表时程序不崩溃：总销售额与客单价都显示为 ¥0.00（注意 `BigDecimal.ZERO` 的标度是 0，要用 `setScale(2)` 统一成两位小数），各状态都显示 0，排行与日期统计为空。
4. 代码中没有 `double` 、没有在 Lambda 中修改外部变量、没有 `parallelStream` 。

### 12.14.7 扩展挑战

1. **按北京时间统计**：学完第 13 章的 `ZoneId` 后，把 UTC 时间转换为 `Asia/Shanghai` 再按日期分组。订单 6 创建于 UTC 时间 3 月 2 日 16:30，在北京已经是 3 月 3 日 0:30，分组结果会发生变化，想想报表应该 用哪个时区。
2. **复购率**：成交 2 单及以上的用户数 / 有成交的用户数。
3. **一次遍历**：用 `Collectors.teeing` （Java 12）一次遍历同时算出成交单数和总金额。
4. **变成接口**：把报表结果封装成 record `OrderReportResponse` ，学完第 31 章后通过 `GET` `/api/admin/reports/orders` 返回 JSON。
5. **交给数据库**：学完第 20、21 章后，用 `GROUP BY` 和 `SUM` 写出同样的统计，思考数据量达到百万级时应该 选择哪种实现。

### 12.15 面试题

### 初级 Beginner

**Q1. 什么是 Lambda 表达式？它和匿名内部类有什么区别？** **参考答案：** Lambda 是 Java 8 引入的匿名函数写法 (参数` ) ->  `函数体 ，用来简洁地创建函数式接口的实 例，把“行为”当作参数传递。它与匿名内部类的区别：一是适用范围，Lambda 只能实现函数式接口，匿 名内部类可以实现任意接口或继承抽象类；二是 `this` 的含义，Lambda 中的 `this` 指向外层对象，匿名内 部类中的 `this` 指向匿名类对象自己；三是状态，匿名内部类可以有字段，Lambda 不能；四是实现方式， 匿名内部类编译成单独的 外部类`$1.class` ，Lambda 编译成外部类的私有方法，实现类在运行时通过 `invokedynamic` 生成。两者都只能捕获 effectively final 的局部变量。

**考察点：** 是否知道 Lambda 不只是“语法糖”，能否说出 `this` 与编译产物的差异。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

**Q2. 什么是函数式接口？@FunctionalInterface 有什么作用？说出几个 JDK 内置的函数式接口。** **参考答案：** 只有一个抽象方法的接口就是函数式接口， `default` 、 `static` 方法以及与 `Object` 的 public 方 法签名相同的抽象方法不计入，所以 `Comparator` 虽然声明了 `equals` ，仍是函数式接口。 `@FunctionalInterface` 是可选的，作用是让编译器检查“恰好一个抽象方法”，有人多加一个抽象方法时立 即编译失败，同时也是一种文档说明。常用的内置接口： `Predicate<T>` （判断）、 `Function<T, R>` （转 换）、 `Consumer<T>` （消费）、 `Supplier<T>` （提供）、 `BiFunction` 、 `UnaryOperator` 、 `BinaryOperator` ，以 及更早就有的 `Runnable` 、 `Callable` 、 `Comparator` 。

**考察点：** 定义是否准确（尤其是 Object 方法和 default 方法不计入）；能否把接口和使用场景对应起来。

**Q3. Stream 的中间操作和终端操作有什么区别？各举几个例子。** **参考答案：** 中间操作返回一个新的 Stream，可以链式调用，而且是惰性的，调用时只记录操作，不处理数 据，例如 `filter` 、 `map` 、 `flatMap` 、 `sorted` 、 `distinct` 、 `limit` 、 `skip` 、 `peek` 。终端操作返回一个非 Stream 的结果或产生副作用，例如 `collect` 、 `toList` 、 `forEach` 、 `reduce` 、 `count` 、 `anyMatch` 、 `findFirst` 、 `min` 、 `max` ；只有调用终端操作，整条管道才会执行，并且执行后这个流就不能再使用了。中间 操作还可以分为无状态（ `filter` 、 `map` ）和有状态（ `sorted` 、 `distinct` ）两类。

**考察点：** 是否理解“终端操作触发执行”；能否进一步说出有状态与无状态、短路操作。

**Q4. map 和 flatMap 有什么区别？** **参考答案：** `map` 是一对一转换，每个元素经过函数得到一个新元素，元素个数不变； `flatMap` 的函数为每个 元素返回一个流，然后把这些流“摊平”成一个流，元素个数可以变多或变少。例如订单列表的每个订单有一 个明细列表， `map(o -> o.items())` 得到的是“列表的流”，而 `flatMap(o -> o.items().stream())` 得到的 是所有订单的全部明细组成的流，可以直接统计销量。判断方法： `map` 的结果是集合或流、而你需要的是其 中的元素时，就用 `flatMap` 。

**考察点：** 能否用后端例子说明；是否理解结果流的元素类型。

### 中级 Intermediate

**Q5. 为什么 Lambda 中使用的局部变量必须是 final 或 effectively final？** **参考答案：** 局部变量存放在方法的栈帧中，方法返回后就不存在了，而 Lambda 对象可能被保存起来稍后执 行，甚至交给其他线程执行，所以 Lambda 捕获的是变量值的一份拷贝。如果允许修改原变量，拷贝和原值 就会不一致；如果改成共享同一份存储，又会带来多线程的数据竞争。因此 Java 规定被捕获的局部变量不能 再被赋值。Lambda 可以修改字段，因为它捕获的是 `this` 引用，字段位于堆上，但这并不安全，在并行流 或异步任务中修改共享字段会产生竞态条件。正确做法是让 Stream 通过 `reduce` 、 `collect` 产出结果，而不 是在 Lambda 里累加外部变量。

**考察点：** 是否理解“值捕获”和变量生命周期；是否知道用数组、AtomicInteger 绕过规则是坏味道。

**Q6. 什么是 Stream 的惰性求值？它带来了什么好处？** **参考答案：** 中间操作被调用时只把操作记录在管道中，不处理任何元素，直到终端操作被调用，元素才从数 据源逐个流出，依次经过每个操作。好处有三：一是短路， `limit` 、 `findFirst` 、 `anyMatch` 得到结果后立即

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

停止，后面的元素不会被处理，因此可以处理无限流；二是操作融合，多个中间操作在一次遍历中完成，不产 生中间集合；三是可以根据整条管道的信息优化，例如 JDK 9 起，源头大小已知、中间又没有 `filter` 这类 改变元素个数的操作时， `count()` 直接返回大小而不遍历。可以在每个阶段加 `peek` 打印来验证执行顺序。 **考察点：** 能否用“逐元素”和“短路”解释惰性；有没有亲手用 peek 验证过。

**Q7. Stream 和集合有什么区别？为什么一个 Stream 只能消费一次？** **参考答案：** 集合是存放数据的容器，可以反复遍历、增删元素；Stream 是描述计算过程的管道，不存储数 据，不修改数据源，惰性执行，可以是无限的，使用内部迭代。Stream 只能消费一次是设计决定：它代表 “一次计算过程”，数据源可能是一次性的（文件流、网络流、生成器），无法保证能重新读取；每个 Stream 对象内部有“已链接或已消费”的标记，第二次使用会抛出 `IllegalStateException: stream has` `already been operated upon or closed` 。需要多次使用时，应该把结果收集成集合，或者用 `Supplier<Stream<T>>` 每次创建新流。

**考察点：** 对 Stream 本质的理解；是否遇到过并能解释这个异常。

**Q8. Lambda 在底层是怎样实现的？会为每个 Lambda 生成一个类吗？** **参考答案：** 编译时，javac 把 Lambda 的函数体编译成外部类中的一个私有方法（如 `lambda$main$0` ），在 创建 Lambda 的位置生成一条 `invokedynamic` 指令，不会生成 `.class` 文件。运行时第一次执行这条指令， JVM 调用引导方法 `LambdaMetafactory.metafactory` ，动态生成一个实现函数式接口的类（JDK 15 起是隐藏 类），它的方法转调那个私有方法；之后直接复用链接结果。不捕获变量的 Lambda 通常复用同一个实例， 捕获变量的 Lambda 每次创建新实例。这样做减少了类文件数量和类加载开销，也把实现策略交给了 JVM。 **考察点：** 是否了解 invokedynamic 与 LambdaMetafactory；是否能用 javap 验证（加分项）。

**Q9. Collectors.toList() 和 Stream.toList() 有什么区别？** **参考答案：** `Stream.toList()` 是 Java 16 新增的，返回不可修改的列表，调用 `add` 会抛出 `UnsupportedOperationException` ，允许 null 元素。 `Collectors.toList()` 的规范不保证返回列表的类型、可 变性和线程安全性，目前的实现是 `ArrayList` ，但不应依赖这一点。 `Collectors.toUnmodifiableList()` （Java 10）也返回不可修改列表，但遇到 null 元素会抛出 NPE。需要可变列表时写

`collect(Collectors.toCollection(ArrayList::new))` ；只读结果优先用 `stream.toList()` 。 **考察点：** 是否踩过不可变列表的坑；能否说出三者在可变性与 null 上的差异。

**Q10. 方法引用有哪几种？** `String::length` **和** `str::length` **有什么区别？** **参考答案：** 四种：静态方法引用 `Integer::parseInt` ；绑定对象的实例方法引用 `System.out::println` ；未 绑定的实例方法引用 `String::length` ；构造器引用 `ArrayList::new` 、 `String[]::new` 。 `String::length` 是 未绑定的，函数式接口的第一个参数充当调用者，等价于 `s -> s.length()` ，可以作为 `Function<String,` `Integer>` ； `str::length` 绑定到变量 `str` 这个对象，等价于 `() -> str.length()` ，可以作为 `Supplier<Integer>` 。另外，绑定形式在创建方法引用时就会对 `str` 求值并判空， `str` 为 null 时立刻抛出 NPE，而 Lambda 要到调用时才执行。

**考察点：** 能否说清“第一个参数充当调用者”；是否知道绑定对象提前求值的细节。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

### 实践 Practical

**Q11. 如何用 Stream 把** `List<Product>` **转成** `Map<Long, Product>` **？遇到重复的 key 会怎样？** **参考答案：** `products.stream().collect(Collectors.toMap(Product::id, Function.identity()))` 。两个参数 的 `toMap` 遇到重复 key 会抛出 `IllegalStateException: Duplicate key ...` ，value 为 null 时会抛出 NPE。如果 key 不唯一，要用三个参数的版本提供合并函数，例如 `(a, b) -> a` 保留第一个、 `Integer::sum` 相加；需要保持顺序时用四个参数的版本指定 `LinkedHashMap::new` 。如果 key 理应唯一（如主键），重复本 身就是数据错误，让它抛异常是合理的。实际项目中，这种查找表常用于“批量查询后在内存中组装”，避免 循环中逐条查库。

**考察点：** 是否知道重复 key 和 null 值两个陷阱；能否结合 N+1 问题说明用途。

**Q12. 怎样统计每种订单状态的订单数和总金额？金额为什么不能用 summingDouble？** **参考答案：** 订单数用 `groupingBy(Order::status, counting())` ；总金额用 `groupingBy(Order::status,` `reducing(BigDecimal.ZERO, Order::totalAmount, BigDecimal::add))` ；状态是枚举，第二个参数传 `() ->` `new EnumMap<>(OrderStatus.class)` 可以让结果按枚举顺序排列。金额不能用 `summingDouble` ，因为 double 是二进制浮点数，无法精确表示 0.1 这类十进制小数，例如 19.90 + 9.90 + 0.30 会得到 30.099999999999998，导致对账不平、金额比较出错。如果数据在数据库中，更好的做法是直接用 SQL 的 `GROUP BY status` 与 `SUM(total_amount)` 。

**考察点：** 下游收集器的使用；金额的精度意识；能否意识到统计应尽量交给数据库。

**Q13. 怎样按对象的某个字段去重？比如每个用户只保留最近的一笔订单。** **参考答案：** `distinct()` 依据 `equals` 去重，无法按某个字段去重，也无法指定保留哪一个。标准做法是 `toMap(Order::userId, Function.identity(),`

`BinaryOperator.maxBy(Comparator.comparing(Order::createdAt)))` ，key 是去重依据，合并函数决定冲突时 保留谁，需要保持顺序时再传入 `LinkedHashMap::new` ，最后取 `values()` 。也可以用

`groupingBy(Order::userId, collectingAndThen(maxBy(...), Optional::get))` 。不推荐 `filter(o ->` `seen.add(o.userId()))` 这种依赖外部可变 Set 的写法，它带有副作用，保留的是“先遇到的”，在并行流中 也不安全。

**考察点：** 是否理解 distinct 的局限；合并函数的灵活运用；对有状态 Lambda 的警惕。

### 场景 Scenario

**Q14. 线上某个接口为了提速，把** `stream()` **改成了** `parallelStream()` **，并在里面调用了下游的库存服务。** **高峰期整个服务都变慢了，但 CPU 使用率并不高。请分析原因并给出方案。**

**参考答案：** 并行流默认使用 JVM 共享的 `ForkJoinPool.commonPool()` ，线程数约等于 CPU 核数减一。在并 行流里做远程调用，工作线程大部分时间阻塞在网络 I/O 上，很快被占满；所有请求中的并行流以及默认的 `CompletableFuture.supplyAsync` 都排队等待这几个线程，于是整个服务变慢，而 CPU 是空闲的，这正是 “阻塞 I/O 占满线程池”的典型特征。排查可以用 `jstack` 查看线程栈（第 15、16 章），会看到大量 `ForkJoinPool.commonPool-worker` 线程阻塞在 socket 读取上。方案：去掉并行流；需要并发调用下游时，使

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

用 `CompletableFuture` 加专用的、有界的线程池，并设置超时；更好的是让库存服务提供批量查询接口，一 次请求查回所有商品的库存。并行流只用于 CPU 密集、无 I/O、无共享状态的大数据量计算。 **考察点：** 是否知道 commonPool 是全局共享的；能否把“CPU 低但响应慢”与线程阻塞联系起来；方案是 否考虑线程池隔离与批量接口。

**Q15. 一个报表接口把 50 万笔订单查到内存中，再用 Stream 分组统计，接口很慢，偶尔还会** **OutOfMemoryError。你会怎样优化？**

**参考答案：** 根本问题是把“集合运算”放在了错误的一层。50 万个订单对象要从数据库传输、反序列化、占 用几百 MB 堆内存，并发请求一多就会 OOM。优化思路：一是把统计下推到数据库，用 `GROUP BY` 与 `SUM` 、 `COUNT` 算好，只返回几十行结果，并确认相关列上有合适的索引（第 22 章）；二是报表数据允许延迟 时，用定时任务预先计算并存入统计表或 Redis（第 44、57 章），接口直接读取；三是确实需要在 Java 中 逐条处理时，分批查询（按 id 范围分页）或使用流式查询，每批处理完就释放，而不是一次性全部加载。 Stream 适合对一次请求内已经查出的有限数据做转换和组装，而不是替代数据库做海量统计。 **考察点：** 是否有“数据在哪里就在哪里计算”的意识；能否给出分层的、可落地的方案。

**Q16. Code Review 时，你发现同事写了一条 15 行的 Stream，里面有两层嵌套的 groupingBy，** **Lambda 中还有 if-else 和 try-catch。你会给出什么建议？什么时候不该用 Stream？** **参考答案：** 建议按可读性重构：把复杂 Lambda 抽成有名字的私有方法，用方法引用调用；把多段管道拆 开，中间结果用命名良好的局部变量或 record 表达；把 `Map.Entry` 转成有业务含义的 record 再排序；受检 异常在辅助方法中转换为非受检异常；如果拆完仍然难懂，就改回循环。不该用 Stream 的场景：需要提前 `break` / `return` 或需要下标；一次遍历要更新多个结果；每一步都要处理受检异常；需要逐个修改对象状态或 调用有副作用的服务；数据量大、应该在数据库中统计；以及 Web 请求中不加分析地使用并行流。判断标准 是：Stream 写出来是否比循环更接近需求的描述。

**考察点：** 是否把可读性放在首位；能否说出 Stream 的适用边界，而不是“Stream 一定更好”。

### 12.16 本章小结

- **Lambda** 把“行为”变成可以传递的值，解决了匿名内部类样板代码多、意图被淹没的问题。它的类型由 目标类型决定， `this` 指向外层对象，底层通过 `invokedynamic` 与 `LambdaMetafactory` 在运行时生成实现 类。
- **变量捕获**：Lambda 只能捕获 final 或 effectively final 的局部变量，因为捕获的是值的拷贝。不要用数 组、 `AtomicInteger` 绕过规则，让 Stream 用 `reduce` 、 `collect` 产出结果。
- **函数式接口**只有一个抽象方法。 `Predicate` 、 `Function` 、 `Consumer` 、 `Supplier` 、 `BiFunction` 、 `UnaryOperator` 、 `BinaryOperator` 覆盖了绝大多数场景， `and` 、 `negate` 、 `andThen` 、 `compose` 可以把小 规则组合成大规则。自定义接口时加 `@FunctionalInterface` 。
- **方法引用**有静态、绑定对象、未绑定、构造器四种；未绑定形式的第一个参数充当调用者；绑定形式在创 建时就对对象求值。
- **Stream** 是“数据源 → 中间操作 → 终端操作”的管道，不存储数据、不修改数据源、只能消费一次。它 是惰性的：元素逐个流过整条管道，没有中间集合； `limit` 、 `findFirst` 、 `anyMatch` 可以短路； `sorted` 要先缓存全部元素，是有状态操作中的屏障； `distinct` 也有状态，要记住见过的值。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

- **Collectors**： `toMap` 要警惕重复 key 与 null 值，用合并函数和 Map 工厂控制行为； `groupingBy` 配合下 游收集器完成分组统计， `EnumMap` 、 `TreeMap` 保证顺序； `partitioningBy` 永远有两个 key； `joining` 拼 接字符串； `Stream.toList()` 返回不可修改的列表。
- **数值与金额**：整数统计用 `mapToInt` 、 `mapToLong` 避免装箱，注意 `int` 溢出；金额一律用 BigDecimal， `reduce(BigDecimal.ZERO, BigDecimal::add)` 或 `reducing` 求和，绝不用 double。
- **并行流**使用 JVM 共享的公共线程池，Lambda 中不能修改共享状态， `reduce` 的初始值必须是单位元。 Web 后端中慎用，需要并发调用下游时用带专用线程池的 `CompletableFuture` 。
- **后端实战**：Entity → DTO 用 `map(XxxResponse::from)` ；批量查询后用 `groupingBy` 、 `toMap` 在内存中组 装，为解决 N+1 打基础；Top N 用“分组统计 + 排序（带兜底字段）+ limit”；按字段去重用 `toMap` 加合并函数。
- **何时不用 Stream**：需要提前退出或下标、一次遍历更新多个结果、受检异常密集、需要副作用、数据应 该交给数据库统计时，循环或 SQL 往往更合适。可读性和正确性优先于“写成一行”。

**知识连接** **本章知识将在哪里继续使用**

- 第 13 章： `Optional` 的 `map` 、 `flatMap` 、 `filter` 、 `orElseGet` 都接收本章的函数式接口； `findFirst` 、 `max` 返回的 `Optional` 会被系统讲解。
- 第 16 章： `Runnable` 、 `Callable` 、 `CompletableFuture.thenApply/thenAccept/thenCompose` 全部建 立在函数式接口之上；竞态条件、线程安全集合与 commonPool 的局限（16.12.3 节）会进一步解 释并行流的风险。
- 第 24、38 章：用本章的“批量查询 + groupingBy/toMap 组装”解决 N+1 查询。
- 第 32 章：Service 层的 Entity → DTO 转换；第 40 章：Spring Security 6 的 Lambda DSL；第 49 章：Mockito 的 `argThat(x -> ...)` 。
- 第 20、21、22 章：把大规模统计下推到 SQL 的 `GROUP BY` ，并用索引加速。

### 12.17 掌握检查清单（Mastery Checklist）

我能把一个匿名内部类改写成 Lambda 和方法引用，并说出两者在 `this` 、编译产物上的区别。 我能解释 effectively final 规则存在的原因，并在 2 分钟内修复“从 lambda 表达式引用的本地变量必须

是最终变量”编译错误。 我能不看资料写出 7 个常用函数式接口的抽象方法签名，并为每个举出一个 MiniMall 中的用法。 我能用 `Predicate.and` 、 `Function.andThen/compose` 组合业务规则，并说清 `andThen` 与 `compose` 的执

行顺序。 我能区分四种方法引用，写出等价的 Lambda，并解释绑定对象为 null 时为什么在创建时就抛出 NPE。 我能画出 Stream 管道的三段结构，并用 `peek` 证明惰性求值、逐元素处理和 `limit` 短路。 我能说出常用中间操作哪些是有状态的、哪些是短路的，并据此调整操作顺序（先 filter 后 sorted）。 我能用 `toMap` （含合并函数与 Map 工厂）、 `groupingBy` （含下游收集器与 EnumMap）、

`partitioningBy` 、 `joining` 完成分组统计，并预测输出。 我能用 `reduce(BigDecimal.ZERO, BigDecimal::add)` 和 `reducing` 正确汇总金额，并解释为什么不能用

double。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

我能写出“批量查询 → groupingBy 分组 → 组装 OrderResponse”的完整代码，并说明它如何避免 N+1 查询。

我能独立排查 toMap 重复键、toMap null 值、groupingBy null 键、流被重复使用、排序字段为 null、 `Stream.toList()` 不可修改这六类异常。

我能解释在 `map` 中修改外部状态为什么会“偶尔不执行”，以及并行流中修改共享集合的后果。 我能说出 `parallelStream` 在 Web 后端中的风险，并给出替代方案。

我能针对一段代码判断用 Stream、循环还是 SQL 更合适，并说出理由。

### 12.18 练习答案与解析

**练习 12-1 解答**　（1）错误。Lambda 不会生成 外部类`$1.class` ，函数体被编译成外部类中的私有方法， 实现类在运行时由 `invokedynamic` 和 `LambdaMetafactory` 生成（12.1.5 节）。而且两者语义不同，并不只是 语法糖。（2）正确。Lambda 不引入新的作用域， `this` 就是外层方法的 `this` ；在静态方法中的 Lambda 里不能使用 `this` 。（3）不准确。条件是“恰好一个**抽象**方法”： `default` 、 `static` 方法和 `Object` 的 public 方法不计入；另外目标必须是接口，只有一个抽象方法的抽象类也不能用 Lambda 实现。（4）正 确，有多个抽象方法的接口不是函数式接口。

**练习 12-2 解答**　A 是： `equals(Object)` 与 `Object` 的 public 方法签名相同，不计入，只剩 `test` 一个抽 象方法。B 是： `log` 和 `noop` 都有方法体，只有 `run` 是抽象的。C 是：它从 A 继承了唯一的抽象方法 `test` 。D 不是：没有任何抽象方法，这种接口叫标记接口（Marker Interface），如 `Serializable` 。E 不 是：继承来的 `test` 加上自己的 `check` ，共两个抽象方法。给 D、E 加上 `@FunctionalInterface` 都会编译失 败。

**练习 12-3 解答**

| **方法引用** | **种类** | **等价的 Lambda** | **目标类型示例** |
| --- | --- | --- | --- |
| `String::isBlank` | 未绑定的实例方法引用 | `s -> s.isBlank()` | `Predicate<String>` |
| `cache::containsKey` | 绑定对象的实例方法引用 | `id -> cache.containsKey(id)` | `Predicate<Long>` |
| `HashSet::new` | 构造器引用 | `() -> new HashSet<>()` | `Supplier<Set<String>>` |
| `Order::totalAmount` | 未绑定的实例方法引用 | `o -> o.totalAmount()` | `Function<Order, BigDecimal>` |
| `System.out::println` | 绑定对象的实例方法引用 | `x -> System.out.println(x)` | `Consumer<String>` |
| `BigDecimal::add` | 未绑定的实例方法引用 | `(a, b) -> a.add(b)` | `BinaryOperator<BigDecimal>` |

两个容易答错的地方： `System.out::println` 不是静态方法引用， `System.out` 是一个 `PrintStream` 对象， `println` 是它的实例方法； `HashSet::new` 匹配哪个构造器由目标类型决定，目标类型是 `Function<Collection<String>, HashSet<String>>` 时，它就变成了复制构造器 `c -> new HashSet<>(c)` 。 **练习 12-4 解答**　中间操作返回新的 Stream、惰性执行、可以链式调用；终端操作产生结果或副作用，触发 整条管道执行，一条管道只有一个，执行后流不能再用。分类：无状态中间操作为 `filter` 、 `map` 、 `flatMap` ；有状态中间操作为 `sorted` 、 `distinct` 、 `limit` 、 `skip` ；终端操作为 `count` 、 `anyMatch` 、 `collect` 、 `findFirst` 、 `forEach` 。短路操作： `limit` （中间）、 `anyMatch` 、 `findFirst` （终端）。 `limit` 之 所以算有状态，是因为它要记住已经放行了多少个元素。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

**练习 12-5 解答**　Lambda 可能在方法返回之后才执行，也可能在别的线程中执行，而局部变量随方法的栈 帧销毁，所以 Lambda 捕获的是值的拷贝；禁止重新赋值，才能保证拷贝与原值永远一致，也避免了多线程 同时读写一个局部变量。修改字段之所以被允许，是因为 Lambda 捕获的是 `this` 这个引用，引用本身没有 变，字段在堆上，谁持有对象谁就能访问。但这只是“语言允许”，不代表安全：在并行流、线程池任务中修 改共享字段会产生竞态条件（12.10 节），在 `map` 中修改字段还可能因为短路而根本不执行（12.12.4 节）。

**练习 12-6 解答**　运行结果：

```
B 1B 2
B 78 3
```

第一条管道的源头是 `List` ，元素个数已知（ `SIZED` ），中间只有 `peek` ，不改变元素个数，JDK 9 起 `count()` 直接返回列表大小 8，整条管道没有执行，所以一行 `A` 都没有打印（在 JDK 8 上会打印 8 行）。第 二条管道中有 `filter` ，结果个数未知，必须真正遍历：库存大于 100 的是 id 为 1、2、7 的商品（120、 300、200）， `peek` 打印 3 行， `b` 为 3。结论：不要在 `peek` 里放业务逻辑，它是否执行取决于管道的优 化。

**练习 12-7 解答**　运行结果：

```
filter 5map 5
filter 3map 3
[50, 30]
```

元素逐个流过管道：5 通过 filter 后立即进入 map，然后才轮到 3。拿到 50、30 两个结果后， `limit(2)` 短 路，8、1、9、2 都没有被处理。如果你的答案是先打印 6 行 `filter` ，说明还在用“每个操作处理完所有元 素再交给下一个”的模型思考。

**练习 12-8 解答**　运行结果：

```
{3=2, 4=2, 5=1, 6=1}
{false=[spring, sql, redis], true=[java, jvm, jdbc]}
{false=[], true=[]} {}true
```

第 1 行：按长度分组计数， `TreeMap` 让 key 升序（jvm、sql 长度 3；java、jdbc 长度 4）。第 2 行： `partitioningBy` 按是否以 j 开头分成两组，组内保持原顺序。第 3 行是本题重点：过滤后流为空， `partitioningBy` 仍然返回包含 `false` 、 `true` 两个 key 的 Map，值是空列表； `groupingBy` 只包含实际出现 过的分组，所以是空 Map。第 4 行：空流的 `allMatch` 返回 `true` （空真）。

**练习 12-9 解答**　运行结果：

`[2, 1, 0]` \[外设, 热销, 图书\]

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

第 1 行中流的元素类型是 Integer ，每个列表映射成它的大小。第 2 行是 String ，三个列表被摊平，空列 表贡献 0 个元素。第 3 行是 Stream\<String\> ，即“流的流”，有 3 个元素（每个列表对应一个小流），所 以 count 为 3，这是想用 flatMap 却误写成 map 的典型现象。第 4 行是 String ，摊平后恰好也是 3 个标 签。后两行数字相同，原因却完全不同。

### 练习 12-10 解答　先把明细按订单分组求和，建成一张查找表，再遍历订单比较，整体 O(n + m)；如果对 每个订单都遍历一遍明细，就是 O(n × m)。

**Ans1210.java（节选）** **Java**

static List\<String\> findMismatches(List\<Order\> orders, List\<OrderItem\> items) { Map\<Long, BigDecimal\> itemTotalByOrder = items.stream()

 .collect(groupingBy(OrderItem::orderId, reducing(BigDecimal.ZERO, OrderItem::subtotal, BigDecimal::add))); return orders.stream()

 .filter(o -\> o.totalAmount().compareTo( itemTotalByOrder.getOrDefault(o.id(), BigDecimal.ZERO)) != 0)

 .map(o -\> o.orderNo() + " 订单金额 " + o.totalAmount() + "，明细合计 " + itemTotalByOrder.getOrDefault(o.id(), BigDecimal.ZERO))

 .toList(); }

_// main 中：先用原始数据调用；再复制订单列表，把订单 2 替换成金额为 1458.10 的新 Order 后调用_

### 运行结果：

原始数据：\[\] 改坏一单：\[20260301091240456105827 订单金额 1458.10，明细合计 1458.00\]

### 要点：比较金额用 compareTo 而不是 equals ，否则 1458.0 与 1458.00 会被误判为不相等（第 6 章）； getOrDefault(..., BigDecimal.ZERO) 处理没有明细的订单；record 不可变，“修改”订单金额只能创建一 个新的 Order 。

**练习 12-11 解答**

**Ans1211.java（节选，record 定义同 12.11 节与全书统一的 PageResponse）** **Java**

static PageResponse\<ProductResponse\> listOnSale(List\<Product\> products, int page, int size) {

 List\<Product\> matched = products.stream() .filter(p -\> p.status() == ProductStatus.ON\_SALE)

 .sorted(Comparator.comparing(Product::price).thenComparing(Product::id)) .toList(); _// 先得到筛选、排序后的全部结果_ List\<ProductResponse\> items = matched.stream()

 .skip((long) (page - 1) \* size) .limit(size)

 .map(ProductResponse::from) .toList();

 int totalPages = (int) ((matched.size() + size - 1) / size); return new PageResponse\<\>(items, page, size, matched.size(), totalPages);

}

### 打印两页商品名、 total 与 totalPages 的结果：

\[MySQL 必知必会, 无线鼠标, Java 核心技术\] total=7 pages=3 \[27 寸显示器\]

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

要点：分页需要“当前页数据”和“总条数”两样东西，所以先把筛选、排序的结果收集成 matched ， total 取它的大小，再对它 skip 、 limit ；如果在一条管道里直接 skip 、 limit ，就拿不到总数了。数据 在数据库中时，对应的做法是一条 COUNT(\*) 加一条带 LIMIT ... OFFSET ... 的查询（第 20 章）。 skip 的参数先转为 long ，避免溢出。

**练习 12-12 解答**

**Ans1212.java（节选）** **Java**

record CategoryStats(long onSaleCount, String cheapest) { }

Map\<Long, CategoryStats\> stats = MallData.products().stream() .filter(p -\> p.status() == ProductStatus.ON\_SALE)

 .collect(groupingBy(Product::categoryId, TreeMap::new, collectingAndThen(toList(), list -\> new CategoryStats(

 list.size(), list.stream().min(Comparator.comparing(Product::price))

 .map(p -\> p.name() + " ¥" + p.price()) .orElse("无")))));

stats.forEach((categoryId, s) -\> System.out.println("分类 " + categoryId + "：" + s.onSaleCount() + " 个在售，最低价 " + s.cheapest()));

### 运行结果：

分类 10：2 个在售，最低价 无线鼠标 ¥99.00 分类 11：2 个在售，最低价 显示器支架 ¥159.00

分类 12：1 个在售，最低价 降噪耳机 ¥899.00 分类 13：2 个在售，最低价 MySQL 必知必会 ¥59.00

### 要点：先 filter 掉下架商品，所以分类 10 只剩 2 个（USB-C 扩展坞已下架）； collectingAndThen(toList(), 函数) 先把每组收集成列表，再把列表变成你想要的任何结果，这里一次算出 两个统计值； TreeMap::new 让分类按 id 升序。

**练习 12-13 解答**

**Ans1213.java（节选）** **Java**

List\<OrderItem\> items = MallData.orderItems().subList(0, 5); Set\<Long\> productIds = items.stream().map(OrderItem::productId)

 .collect(Collectors.toCollection(LinkedHashSet::new)); _// 去重并保留顺序_ Map\<Long, Product\> productMap = findByIds(productIds).stream() _// 1 次批量查询_

 .collect(Collectors.toMap(Product::id, Function.identity())); _// 之后遍历 items，用 productMap.get(i.productId()) 取商品名和单价，拼成一行输出_

_// findByIds：queryCount++，再返回 id 在集合中的商品，模拟 WHERE id IN (...)_

### 运行结果：

查询 1 次，productIds = \[1, 2, 3, 8, 4\] 订单 1：机械键盘 x 1 = 299.00

 订单 1：无线鼠标 x 2 = 198.00 订单 2：27 寸显示器 x 1 = 1299.00

 订单 2：显示器支架 x 1 = 159.00 订单 3：降噪耳机 x 1 = 899.00

### 对比第 9 章的版本：收集 id、建立查找表各从一个循环变成了一条 collect ，“批量查询、内存组装”的思

### 路完全相同。注意这里的小计用的是商品的当前价格，而订单详情应该显示下单时的 unitPrice 快照，真实 接口中要用 OrderItem::subtotal 。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API **练习 12-14 解答**

**排查过程**：异常没有任何提示信息，只有 Objects.requireNonNull 和 Collectors.lambda$uniqKeysMapAccumulator ，说明是 toMap 内部的判空失败；key 是主键 id 不可能为 null，那就是 value；回到数据，订单 3（已取消）和订单 5（待支付）的 paidAt 为 null 。 **根本原因**： Collectors.toMap 不接受 null 值，哪怕底层的 HashMap 允许，遇到 null 值直接抛出 NPE。 **修复**：方式一，如果页面只需要显示已支付订单的支付时间，先过滤： .filter(o -\> o.paidAt() != null).collect(toMap(Order::id, Order::paidAt)) ，得到 7 个条目，页面查不到时显示“未支付”。方式 二，确实需要保留 null 值时，改用三参数的 collect ： collect(HashMap::new, (m, o) -\> m.put(o.id(), o.paidAt()), Map::putAll) ，得到 9 个条目， get(3L) 为 null 。实际验证输出为 7 9 null 。 **预防**：尽量不要让 Map 的 value 为 null，“没有”就不放进去，读取时用 getOrDefault 或第 13 章的 Optional；数据库中可为 NULL 的列（ paid\_at 、 cancelled\_at ）在转换成 Map 之前都要想清楚 null 怎么 处理。

**练习 12-15 解答** **排查过程**：异常信息 element cannot be mapped to a null key 已经说明了一切：分类函数 Product::categoryId 对某个元素返回了 null ；栈顶的 Collectors.lambda$groupingBy 也确认了位置。找 到数据中 categoryId 为 null 的那一行：机械键盘键帽。

**根本原因**： groupingBy 不允许 null 作为分组的 key。数据库中 products.category\_id 是 NOT NULL ，但 Excel 导入的数据还没有经过数据库约束，Java 代码不能假设它一定合法。

**修复**：先校验、再预览。用 partitioningBy 把数据分成合法与不合法两组，不合法的报告给运营；预览时把 缺失的分类显示为“未分类”：

**Java**

Map\<Boolean, List\<String\>\> check = products.stream() .collect(Collectors.partitioningBy(p -\> p.categoryId() != null,

 Collectors.mapping(Product::name, Collectors.toList()))); System.out.println("缺少分类：" + check.get(false));

Map\<String, Long\> preview = products.stream() .collect(Collectors.groupingBy(

 p -\> p.categoryId() == null ? "未分类" : "分类" + p.categoryId(), TreeMap::new, Collectors.counting()));

运行结果：

缺少分类：\[机械键盘键帽\] {分类10=3, 分类11=2, 分类12=1, 分类13=2, 未分类=1}

**预防**：外部输入（Excel、第三方接口、前端参数）在进入业务逻辑前先校验必填字段，快速失败（Fail Fast，第 11 章 11.10.5 节），第 34 章会用 Bean Validation 系统地完成这件事；分组前想清楚分类函数会 不会返回 null。

**练习 12-16 解答** **原因**： throws ProductNotFoundException 声明的是 main 方法自己的方法体可能抛出这个异常；而 getById(id) 是在 Lambda 的函数体中调用的，这个函数体实现的是 Function.apply ， apply 没有声明任 何受检异常。编译器检查的是“Lambda 所实现的那个方法”，所以 main 上的 throws 帮不上忙。

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

**修复**：最合适的做法是把它改成非受检异常。按第 11 章的设计原则，“商品不存在”是业务异常，MiniMall 中应该继承 BusinessException （ RuntimeException 的子类）并携带错误码 PRODUCT\_NOT\_FOUND ，最终由全 局异常处理器转成 404（第 35 章）。这里为了单独演示，只把 extends Exception 改成 extends RuntimeException ，并删掉两处 throws 。修复后编译通过，运行到 id=99 时异常正常抛出：

Exception in thread "main" CheckedInLambda$ProductNotFoundException: 商品不存在：id=99 at CheckedInLambda.lambda$getById$1(CheckedInLambda.java:15)

at java.base/java.util.Optional.orElseThrow(Optional.java:403) at CheckedInLambda.getById(CheckedInLambda.java:15)

at CheckedInLambda.lambda$main$2(CheckedInLambda.java:21) ...（省略 JDK 内部调用）

如果旧模块不能修改，就用 12.12.3 节的办法写一个辅助方法，在其中捕获受检异常并包装成非受检异常（保 留 cause）；或者干脆改用普通循环。

**预防**：新代码中的业务异常一律设计成非受检异常；需要在 Lambda 中调用会抛受检异常的 API（I/O、反 射）时，先想好在哪一层把它转换掉。

**练习 12-17 解答** **现象解释**： HashMap 不是线程安全的（第 9 章 9.9.9 节）。多个线程同时执行 merge ，“读出旧值、加 1、 写回”三步交错进行，大量更新互相覆盖，所以总数只有 5 万左右； HashMap.merge 在调用合并函数前后会 检查结构修改计数 modCount ，发现其他线程同时修改了结构，就抛出 ConcurrentModificationException 。 异常信息重复了两遍类名，是因为并行流把工作线程中的异常重新包装后抛给了调用线程（12.10.2 节）。 **正确写法**：不共享可变状态，让收集器为拆分出来的每一段数据准备独立的容器，最后再合并：

**Java**

Map\<Integer, Long\> counts = IntStream.range(0, 100\_000).parallel().boxed() .collect(Collectors.groupingBy(i -\> i % 10, Collectors.counting()));

运行结果每次都是 {0=10000, 1=10000, 2=10000, 3=10000, 4=10000, 5=10000, 6=10000, 7=10000, 8=10000, 9=10000} 。也可以用 Collectors.groupingByConcurrent ，或者把 HashMap 换成 ConcurrentHashMap （第 16 章），但后者在高并发计数时竞争激烈。最后要问一句：10 万次简单的取模加一，顺序流只需要几毫秒，这 里根本不值得并行。

**练习 12-18 解答**　你应该观察到：（1）Stream 调试器为每个操作显示一个标签页，第一个 peek 处有 3 个 元素（机械键盘、无线鼠标、27 寸显示器）， filter 之后剩 2 个， map 、 limit 、 toList 处都是 2 个； （2）无线鼠标在 filter 处消失，因为 99 元不大于 200；（3）降噪耳机及之后的商品根本没有出现，因为 limit(2) 拿够两个元素后短路，它们从未离开数据源；（4）Flat Mode 把所有操作排在一个视图中，并用 连线标出每个元素从一个操作走到下一个操作的路径。这些观察与 12.9 节 peek 打印的结果一一对应：调试 器展示的就是“逐元素流过管道”的过程。不同版本的 IDEA 界面细节可能略有不同。

**练习 12-19 解答**　在作者的 24 核电脑上，每种方式 5 次运行的耗时如下（毫秒，你的数字会不同）：

for 循环：31 ms 51 ms 26 ms 26 ms 26 ms 结果 1250000025000000 LongStream 顺序：47 ms 30 ms 26 ms 25 ms 25 ms 结果 1250000025000000

LongStream 并行：6 ms 1 ms 1 ms 1 ms 1 ms 结果 1250000025000000 iterate 顺序：785 ms 617 ms 510 ms 514 ms 673 ms 结果 1250000025000000

iterate 并行：2217 ms 1830 ms 1500 ms 1605 ms 1322 ms 结果 1250000025000000

Java 后端开发完整自学教材 · 第一卷（中） 第 12 章 Lambda、函数式接口与 Stream API

解释：第一次最慢，是因为类加载和 JIT 编译还没完成，代码先在解释模式下运行（第 15 章）。 `LongStream` 顺序版与 `for` 循环几乎一样快，说明对原始类型流而言，Stream 的额外开销很小；

`LongStream.rangeClosed` 极易拆分，又是纯 CPU 计算，并行后快了一个数量级。 `iterate` 版本慢了 20 多 倍，因为每个元素都是装箱的 `Long` ，要分配几千万个对象；它的并行版本更慢，因为 `iterate` 的下一个元 素依赖上一个，天然无法拆分， `limit` 在并行有序流上还要额外缓冲和协调。这种测量方法的缺陷：没有区 分预热与正式测量、只运行了 5 次、受 GC 和其他进程干扰、JIT 可能把无用的计算优化掉。JMH 通过预热 轮次、多次 fork 独立的 JVM、Blackhole 防止死代码消除和统计误差来解决这些问题，严肃的性能结论要用 JMH 得出。

**练习 12-20 解答**　本题没有唯一答案，评判标准是“改写后是否更接近需求的描述”。适合改写的典型代 码：按价格或名称排序后输出（ `sorted` 加链式比较器）；按分类分组（ `groupingBy` ）；关键词搜索 （ `filter` 加 `toList` ）；统计库存总量（ `mapToInt(...).sum()` ）。应该保留循环的典型代码：扣减库存，它 要校验数量、修改对象状态、在库存不足时抛出异常，是带副作用的命令式逻辑；批量入库时遇到第一个非法 数据就停止并报告是第几行，需要提前退出和下标。写理由时，用本章的标准衡量：有没有副作用、要不要提 前退出或下标、一次遍历是否要更新多个结果、改写后是否更好读。

---

[^7]: 

[^8]: 

[^11]: 

[^12]: 

[^13]: 

[^15]: 

[^18]: 

[^20]: 

[^21]: 

[^23]: 

[^25]: 

[^26]: 

[^30]: 

[^32]: 

[^34]: 

[^39]: 

[^42]: 

[^45]: 

[^53]: 

[^54]: 

[^59]: 

[^61]: 

[^62]: 

[^63]: 

[^79]: 

[^86]: 

[^87]: 

[^88]: 

[^89]: 

[^90]: 

[^91]: 

[^92]: 

[^100]: 

[^102]: 

[^103]: 

[^104]: 

[^107]: 

[^109]: 

[^111]: 

[^112]: 

[^113]: 

[^114]: 

[^115]: 

[^121]: 

[^1]: `error`

[^123]: 

[^126]: 

[^2]: `errors`

[^130]: 

[^133]: 

[^134]: 

[^135]: 

[^138]: 

[^139]: 

[^144]: 

[^150]: 

[^153]: 

[^158]: 

[^163]: 

[^169]: 

[^171]: 

[^180]: 

[^181]: 

[^182]: 

[^183]: 

[^184]: 

[^185]: 

[^186]: 

[^191]: 

[^195]: 

[^196]: 

[^198]: 

[^199]: 

[^202]: 

[^203]: 

[^204]: 

[^208]: 

[^211]: 

[^216]: 

[^218]: 

[^219]: 

[^222]: 

[^225]: 

[^228]: 

[^229]: 

[^231]: 

[^236]: 

[^237]: 

[^240]: 

[^241]: 

[^244]: 

[^246]: 

[^252]: 

[^253]: 

[^257]: 

[^262]: 

[^271]: 

[^272]: 

[^273]: 

[^274]: 

[^275]: 

[^276]: 

[^277]: 

[^278]: 

[^279]: 

[^284]: 

[^286]: 

[^289]: 

[^290]: 

[^294]: 

[^296]: 

[^298]: 

[^3]: `errors`

[^304]: 

[^308]: 

[^312]: 

[^316]: 

[^319]: 

[^321]: 

[^327]: 

[^329]: 

[^332]: 

[^341]: 

[^342]: 

[^348]: 

[^349]: 

[^356]: 

[^357]: 

[^358]: 

[^359]: 

[^360]: 

[^361]: 

[^3]: `errors`

[^362]: 

[^363]: 

[^365]: 

[^366]: 

[^368]: 

[^369]: 

[^371]: 

[^372]: 

[^375]: 

[^377]: 

[^378]: 

[^380]: 

[^382]: 

[^384]: 

[^386]: 

[^391]: 

[^397]: 

[^398]: 

[^405]: 

[^407]: 

[^410]: 

[^411]: 

[^416]: 

[^422]: 

[^429]: 

[^430]: 

[^431]: 

[^432]: 

[^433]: 

[^434]: 

[^1]: 

[^4]: 

[^5]: 

[^435]: 

[^439]: 

[^440]: 

[^442]: 

[^447]: 

[^449]: 

[^451]: 

[^452]: 

[^455]: 

[^457]: 

[^459]: 

[^461]: 

[^462]: 

[^468]: 

[^472]: 

[^9]: 个订单 Order::status 订单 2、7 PAID=3, COMPLETED=2, ... counting()

[^473]: 

[^474]: 

[^478]: 

[^479]: 

[^481]: 

[^482]: 

[^1]: → 2 条明细，2 → 2 条明细，3 → 1 条明细

[^3]: 个 OrderResponse，每个都带着自己的明细

[^485]: 

[^486]: 

[^487]: 

[^488]: 

[^489]: 

[^490]: 

[^494]: 

[^497]: 

[^498]: 

[^499]: 

[^500]: 

[^501]: 

[^502]: 

[^503]: 

[^3]: 

[^3]: 

[^504]: 

[^507]: 

[^508]: 

[^509]: 
