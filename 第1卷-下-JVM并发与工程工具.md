### JAVA BACKEND DEVELOPMENT

# Java 后端开发完整自学教材

## 从 0 到 1 · 系统 · 深入 · 就业导向

## 第一卷 · 下册　VOLUME 1-C

# JVM、并发与工程工具

### _JVM, Concurrency & Engineering Tools_

### 本卷内容：Optional 与日期时间 · 文件 I/O、注解与反射 · JVM 与内存 · 并发编程 · Git ·

### Maven

**Client · Browser / App**

**Controller · Spring MVC**

**Service · Business Logic**

**Mapper · MyBatis**

**MySQL · Redis · RabbitMQ**

JDK 21 · Spring Boot 3.5 · MySQL 8.4 · Redis 7.4 · RabbitMQ 4.1 · Docker 2026 版

# Java 后端开发完整自学教材 · 第一卷（下） 目录

# [目录](#java-后端开发完整自学教材--第一卷下-目录)

| [**全书总目录（全五卷结构）**](#java-后端开发完整自学教材--第一卷下-全书总目录) |  |  | [**4**](#java-后端开发完整自学教材--第一卷下-全书总目录) |
| --- | --- | --- | ---: |
| [**PHASE 2 · Java 核心（Java Core）**](#phase-2) |  |  | [**7**](#phase-2) |
| [**第 13 章　Optional 与日期时间 API**](#java-后端开发完整自学教材--第一卷下-第-13-章-optional-与日期时间-api) |  |  | [**8**](#java-后端开发完整自学教材--第一卷下-第-13-章-optional-与日期时间-api) |
| [13.1 NullPointerException：空值的根源与代价](#131-nullpointerexception空值的根源与代价-must-know) |  |  | [9](#131-nullpointerexception空值的根源与代价-must-know) |
| [13.2 Optional 是什么：创建 Optional](#这就是快速失败fail-fast原则第-11-章在边界上构造器公共方法入口接口参数尽早拒-绝非法的-null在内部让可能为空的值用-optional-或空集合显式表达最糟糕的做法是到处写-if-x--null-默默跳过它不会报错但会把错误数据悄悄带到下游) |  |  | [12](#这就是快速失败fail-fast原则第-11-章在边界上构造器公共方法入口接口参数尽早拒-绝非法的-null在内部让可能为空的值用-optional-或空集合显式表达最糟糕的做法是到处写-if-x--null-默默跳过它不会报错但会把错误数据悄悄带到下游) |
| [13.3 从 Optional 中取值](#运行结果) |  |  | [13](#运行结果) |
| [13.4 转换 Optional：map、flatMap、filter 与更多](#把几种取值方式放在一起选择思路如下) |  |  | [17](#把几种取值方式放在一起选择思路如下) |
| [13.5 Optional 的正确用法与坏设计](#此外还有专门用于基本类型的-optionalint--optionallong--optionaldouble-可以避免装箱例如-intstreamofscoresaverage-返回-optionaldouble-空数组没有平均值这正是第-5-章留下的-空数组的平均分该返回什么的标准答案) |  |  | [20](#此外还有专门用于基本类型的-optionalint--optionallong--optionaldouble-可以避免装箱例如-intstreamofscoresaverage-返回-optionaldouble-空数组没有平均值这正是第-5-章留下的-空数组的平均分该返回什么的标准答案) |
| [13.6 旧的 Date 与 Calendar 有什么问题](#136-旧的-date-与-calendar-有什么问题-should-know) |  |  | [23](#136-旧的-date-与-calendar-有什么问题-should-know) |
| [13.7 LocalDate、LocalTime 与 LocalDateTime](#137-localdatelocaltime-与-localdatetime-must-know) |  |  | [26](#137-localdatelocaltime-与-localdatetime-must-know) |
| [13.8 Instant、ZoneId、ZonedDateTime 与 OffsetDateTime](#138-instantzoneidzoneddatetime-与-offsetdatetime) |  |  | [28](#138-instantzoneidzoneddatetime-与-offsetdatetime) |
| [13.9 Duration 与 Period](#1384-zoneddatetime-与-offsetdatetime) |  |  | [31](#1384-zoneddatetime-与-offsetdatetime) |
| [13.10 DateTimeFormatter：格式化与解析](#最后三行展示了两者的本质区别美国在-2026-年-3-月-8-日凌晨-2-点进入夏令时daylight-saving-timedst时钟从-200-直接拨到-300这一天只有-23-个小时) |  |  | [33](#最后三行展示了两者的本质区别美国在-2026-年-3-月-8-日凌晨-2-点进入夏令时daylight-saving-timedst时钟从-200-直接拨到-300这一天只有-23-个小时) |
| [13.11 后端中的时间：时区、UTC 与数据库](#1311-后端中的时间时区utc-与数据库-must-know) |  |  | [39](#1311-后端中的时间时区utc-与数据库-must-know) |
| [13.12 后端实战：订单超时、优惠券有效期与“今天的订单”](#1312-后端实战订单超时优惠券有效期与今天的订单-must-know) |  |  | [46](#1312-后端实战订单超时优惠券有效期与今天的订单-must-know) |
| [本章练习 51](#1313-本章练习) · [迷你项目 56](#五实践任务) · [面试题 61](#1315-面试题) · [本章小结 64](#1316-本章小结) · |  | [掌握检查清单 65](#1317-掌握检查清单mastery-checklist) · [练习答案与解析 66](#1318-练习答案与解析) |  |
| [**第 14 章　文件 I/O、注解与反射：读懂框架的基础**](#第-14-章) |  |  | [**72**](#第-14-章) |
| [14.1 File、Path 与 Files：读写文件的现代方式](#141-filepath-与-files读写文件的现代方式-must-know) |  |  | [73](#141-filepath-与-files读写文件的现代方式-must-know) |
| 14.2 I/O 流体系概览 |  |  | 78 |
| [14.3 字符编码再谈：读写文件时显式指定 UTF-8](#143-字符编码再谈读写文件时显式指定-utf-8-must-know) |  |  | [81](#143-字符编码再谈读写文件时显式指定-utf-8-must-know) |
| [14.4 序列化：对象 ⇄ 字节或文本](#1442-java-原生序列化serializable-must-know) |  |  | [83](#1442-java-原生序列化serializable-must-know) |
| [14.5 注解是什么](#145-注解是什么-must-know) |  |  | [87](#145-注解是什么-must-know) |
| [14.6 元注解与自定义注解](#1453-使用注解的语法-must-know) |  |  | [88](#1453-使用注解的语法-must-know) |
| [14.7 反射 Reflection：在运行时“看穿”一个类](#147-反射-reflection在运行时看穿一个类-must-know) |  |  | [93](#147-反射-reflection在运行时看穿一个类-must-know) |
| [14.8 注解 + 反射实战：迷你测试框架与迷你校验器](#开发者思维-什么时候应该在自己的代码里用反射) |  |  | [103](#开发者思维-什么时候应该在自己的代码里用反射) |
| [14.9 JDK 动态代理：在方法前后“插入”逻辑](#149-jdk-动态代理在方法前后插入逻辑-should-know) |  |  | [110](#149-jdk-动态代理在方法前后插入逻辑-should-know) |
| [14.10 框架如何处理注解：扫描 → 读取 → 执行](#1493-局限以及它与-spring-aop-的关系-should-know) |  |  | [115](#1493-局限以及它与-spring-aop-的关系-should-know) |
| [本章练习 117](#1411-本章练习) · [迷你项目 121](#报错信息按页面宽度折行) · [面试题 133](#14128-扩展挑战) · [本章小结 136](#1414-本章小结) | · | [掌握检查清单 137](#1415-掌握检查清单mastery-checklist) · [练习答案与解析](#1416-练习答案与解析) | [ 138](#1416-练习答案与解析) |
| [**第 15 章　JVM 与内存基础**](#java-后端开发完整自学教材--第一卷下-第-15-章-jvm-与内存基础) |  |  | [**144**](#java-后端开发完整自学教材--第一卷下-第-15-章-jvm-与内存基础) |
| [15.1 JDK、JRE 与 JVM](#java-后端开发完整自学教材--第一卷下-第-15-章-jvm-与内存基础) |  |  | [144](#java-后端开发完整自学教材--第一卷下-第-15-章-jvm-与内存基础) |
| [15.2 从源代码到运行：字节码、解释器与 JIT](#152-从源代码到运行字节码解释器与-jit-must-know) |  |  | [147](#152-从源代码到运行字节码解释器与-jit-must-know) |
| [15.3 类加载机制](#153-类加载机制-should-know) |  |  | [151](#153-类加载机制-should-know) |
| [15.4 运行时数据区：JVM 的内存地图](#154-运行时数据区jvm-的内存地图-must-know) |  |  | [156](#154-运行时数据区jvm-的内存地图-must-know) |
| [15.5 对象与引用](#155-对象与引用-must-know) |  |  | [159](#155-对象与引用-must-know) |
| [15.6 垃圾回收 GC](#156-垃圾回收-gc-must-know) |  |  | [161](#156-垃圾回收-gc-must-know) |
| [15.7 强引用、软引用、弱引用与虚引用](#157-强引用软引用弱引用与虚引用-advanced) |  |  | [168](#157-强引用软引用弱引用与虚引用-advanced) |
| [15.8 常见内存问题：OOM、栈溢出与内存泄漏](#158-常见内存问题oom栈溢出与内存泄漏-must-know) |  |  | [169](#158-常见内存问题oom栈溢出与内存泄漏-must-know) |
| 15.9 常用 JVM 参数 |  |  | 177 |
| [15.10 JVM 诊断工具](#在容器中传递-jvm-参数最省事的方式是环境变量-java_tool_options-jvm-启动时会自动读取它并在标准-错误中打印一行提示) |  |  | [179](#在容器中传递-jvm-参数最省事的方式是环境变量-java_tool_options-jvm-启动时会自动读取它并在标准-错误中打印一行提示) |
| [15.11 JVM 与 Spring Boot 后端](#1511-jvm-与-spring-boot-后端-must-know) |  |  | [186](#1511-jvm-与-spring-boot-后端-must-know) |
| [本章练习 189](#1512-本章练习) · [迷你项目 193](#1513-迷你项目minimall最近浏览内存泄漏侦探) · [面试题 196](#15135-验收标准) · [本章小结 199](#场景-scenario-2) | · | [掌握检查清单 200](#1516-掌握检查清单mastery-checklist) · [练习答案与解析](#1517-练习答案与解析) | [ 201](#1517-练习答案与解析) |
| [**第 16 章　Java 并发编程基础**](#java-后端开发完整自学教材--第一卷下-第-16-章-java-并发编程基础) |  |  | [**206**](#java-后端开发完整自学教材--第一卷下-第-16-章-java-并发编程基础) |
| [16.1 进程与线程；并发 vs 并行](#161-进程与线程并发-vs-并行-must-know) |  |  | [207](#161-进程与线程并发-vs-并行-must-know) |

| Java 后端开发完整自学教材 · 第一卷（下） | 目录 |
| --- | ---: |
| [16.2 为什么 Web 后端必须理解线程安全](#162-为什么-web-后端必须理解线程安全-must-know) | [209](#162-为什么-web-后端必须理解线程安全-must-know) |
| [16.3 创建线程与线程的生命周期](#1624-什么是线程安全) | [213](#1624-什么是线程安全) |
| [16.4 竞态条件：count++ 为什么会出错](#深入原理-runnable-不等于正在使用-cpu-advanced) | [218](#深入原理-runnable-不等于正在使用-cpu-advanced) |
| [16.5 synchronized：最常用的锁](#165-synchronized最常用的锁-must-know) | [221](#165-synchronized最常用的锁-must-know) |
| [16.6 可见性、volatile 与 Java 内存模型](#注意有-两个-monitorexit-每行开头的数字是指令的偏移量偏移量-18-处的是正常路径偏移量-24) | [226](#注意有-两个-monitorexit-每行开头的数字是指令的偏移量偏移量-18-处的是正常路径偏移量-24) |
| [16.7 原子类与 CAS](#instance--new-configholder-在底层大致分为三步分配内存执行构造器初始化字段把内存地) | [229](#instance--new-configholder-在底层大致分为三步分配内存执行构造器初始化字段把内存地) |
| [16.8 Lock 与 ReentrantLock](#运行结果-21) | [234](#运行结果-21) |
| [16.9 死锁](#深入原理-aqs并发包的地基-advanced) | [237](#深入原理-aqs并发包的地基-advanced) |
| [16.10 线程安全的集合](#1610-线程安全的集合-must-know) | [241](#1610-线程安全的集合-must-know) |
| [16.11 线程池与 Executor 框架](#1611-线程池与-executor-框架-must-know) | [246](#1611-线程池与-executor-框架-must-know) |
| [16.12 Future 与 CompletableFuture](#给你的提货单) | [255](#给你的提货单) |
| [16.13 ThreadLocal：线程私有的储物柜](#1613-threadlocal线程私有的储物柜-must-know) | [259](#1613-threadlocal线程私有的储物柜-must-know) |
| [16.14 虚拟线程](#1614-虚拟线程-advanced) | [263](#1614-虚拟线程-advanced) |
| [16.15 后端实战：在 MiniMall 中正确使用并发](#1615-后端实战在-minimall-中正确使用并发-must-know) | [265](#1615-后端实战在-minimall-中正确使用并发-must-know) |

| [本章练习 271](#1616-本章练习) · [迷你项目 276](#五实践任务-3) · [面试题 282](#16178-验收标准) · [本章小结 286](#1619-本章小结) | · | [掌握检查清单](#1620-掌握检查清单mastery-checklist) | [ 287](#1620-掌握检查清单mastery-checklist) · [练习答案与解析 287](#1620-掌握检查清单mastery-checklist) |  |
| --- | --- | --- | --- | ---: |
| [**第 17 章　Git 版本控制与团队协作**](#java-后端开发完整自学教材--第一卷下-第-17-章-git-版本控制与团队协作) |  |  |  | [**294**](#java-后端开发完整自学教材--第一卷下-第-17-章-git-版本控制与团队协作) |
| [17.1 为什么需要版本控制](#171-为什么需要版本控制-must-know) |  |  |  | [295](#171-为什么需要版本控制-must-know) |
| [17.2 Git 的核心概念](#172-git-的核心概念-must-know) |  |  |  | [296](#172-git-的核心概念-must-know) |
| [17.3 安装与配置](#173-安装与配置-must-know) |  |  |  | [299](#173-安装与配置-must-know) |
| [17.4 基础命令：从第一次提交开始](#另一个和中文相关的配置是-corequotepath-它的默认值是-true-会把非-ascii-的文件名显示成八进制转-义) |  |  |  | [303](#另一个和中文相关的配置是-corequotepath-它的默认值是-true-会把非-ascii-的文件名显示成八进制转-义) |
| [17.5 .gitignore：哪些文件不该进仓库](#预防prevention使用-idea-自带的终端它默认在项目根目录留意-git-bash-提示符末尾有没-有分支名) |  |  |  | [310](#预防prevention使用-idea-自带的终端它默认在项目根目录留意-git-bash-提示符末尾有没-有分支名) |
| [17.6 分支：并行开发的基础](#路径-设为全局忽略不必改项目的-gitignore-) |  |  |  | [313](#路径-设为全局忽略不必改项目的-gitignore-) |
| [17.7 远程仓库：与团队同步](#177-远程仓库与团队同步-must-know) |  |  |  | [318](#177-远程仓库与团队同步-must-know) |
| [17.8 撤销与回退](#178-撤销与回退-must-know) |  |  |  | [323](#178-撤销与回退-must-know) |
| [17.9 git stash：临时保存工作现场](#179-git-stash临时保存工作现场-must-know) |  |  |  | [327](#179-git-stash临时保存工作现场-must-know) |
| [17.10 合并冲突：为什么会发生，怎样解决](#开发者思维-stash-还是临时提交) |  |  |  | [329](#开发者思维-stash-还是临时提交) |
| [17.11 Git 与 GitHub、Feature Branch、Pull Request 与 Code Review](#1711-git-与-githubfeature-branchpull-request-与-code-review-must-know) |  |  |  | [332](#1711-git-与-githubfeature-branchpull-request-与-code-review-must-know) |
| [17.12 提交规范：Conventional Commits 与好的提交信息](#17114-code-review评审者看什么作者怎么回应-must-know) |  |  |  | [334](#17114-code-review评审者看什么作者怎么回应-must-know) |
| [17.13 git rebase 与 tag](#1713-git-rebase-与-tag-should-know) |  |  |  | [336](#1713-git-rebase-与-tag-should-know) |
| [17.14 真实团队开发场景演练：feature/order-cancel](#17134-tag-与版本发布-should-know) |  |  |  | [338](#17134-tag-与版本发布-should-know) |
| [本章练习 343](#1715-本章练习) · [迷你项目 346](#1716-迷你项目用-git-管理-minimall完成两个功能的-pr-协作) · [面试题 347](#1717-面试题) · [本章小结 350](#1718-本章小结) | · | [掌握检查清单](#1719-掌握检查清单mastery-checklist) | [ 351](#1719-掌握检查清单mastery-checklist) · [练习答案与解析 352](#1720-练习答案与解析) |  |
| [**第 18 章　Maven 项目构建与依赖管理**](#java-后端开发完整自学教材--第一卷下-第-18-章-maven-项目构建与依赖管理) |  |  |  | [**358**](#java-后端开发完整自学教材--第一卷下-第-18-章-maven-项目构建与依赖管理) |
| [18.1 为什么 Java 项目需要 Maven](#181-为什么-java-项目需要-maven-must-know) |  |  |  | [359](#181-为什么-java-项目需要-maven-must-know) |
| [18.2 安装与配置 Maven](#182-安装与配置-maven-must-know) |  |  |  | [362](#182-安装与配置-maven-must-know) |
| [18.3 约定优于配置：标准目录结构](#1823-在-idea-与-powershell-中使用-maven-must-know) |  |  |  | [365](#1823-在-idea-与-powershell-中使用-maven-must-know) |
| [18.4 pom.xml 详解](#1832-创建-maven-项目的三种方式-must-know) |  |  |  | [367](#1832-创建-maven-项目的三种方式-must-know) |
| [18.5 坐标与仓库](#185-坐标与仓库-must-know) |  |  |  | [374](#185-坐标与仓库-must-know) |
| [18.6 依赖范围 Scope](#186-依赖范围-scope-must-know) |  |  |  | [378](#186-依赖范围-scope-must-know) |
| [18.7 传递依赖与依赖冲突](#187-传递依赖与依赖冲突-must-know) |  |  |  | [381](#187-传递依赖与依赖冲突-must-know) |
| [18.8 生命周期：clean、default 与 site](#原因是代码-import-了-jackson-core-中的-jsonprocessingexception-却只声明了-jackson-) |  |  |  | [387](#原因是代码-import-了-jackson-core-中的-jsonprocessingexception-却只声明了-jackson-) |
| [18.9 常用命令与参数](#所以不应该习惯性地使用--dskiptests-1892-节真正的问题是测试太慢或不稳定时应该优化测-试本身把慢的集成测试交给-failsafe-插件在-verify-阶段运行1810-节把不稳定的测试修好而-不是拆掉整个安全网) |  |  |  | [390](#所以不应该习惯性地使用--dskiptests-1892-节真正的问题是测试太慢或不稳定时应该优化测-试本身把慢的集成测试交给-failsafe-插件在-verify-阶段运行1810-节把不稳定的测试修好而-不是拆掉整个安全网) |
| [18.10 插件：compiler、surefire 与 spring-boot-maven-plugin](#1810-插件compilersurefire-与-spring-boot-maven-plugin) |  |  |  | [392](#1810-插件compilersurefire-与-spring-boot-maven-plugin) |
| [18.11 dependencyManagement、BOM 与 parent](#18105-spring-boot-maven-plugin打包可执行的-fat-jar-must-know) |  |  |  | [396](#18105-spring-boot-maven-plugin打包可执行的-fat-jar-must-know) |
| [18.12 多模块项目：聚合与继承](#1812-多模块项目聚合与继承-should-know) |  |  |  | [400](#1812-多模块项目聚合与继承-should-know) |
| [18.13 Maven Wrapper 与 Gradle 简介](#改了公共模块想确认下游没被改坏用--amd-只打包某个应用又要保证它依赖的模块是最新的用---am-多模块构建中途失败时可以用--rf-模块名-resume-from从失败的模块继续) |  |  |  | [404](#改了公共模块想确认下游没被改坏用--amd-只打包某个应用又要保证它依赖的模块是最新的用---am-多模块构建中途失败时可以用--rf-模块名-resume-from从失败的模块继续) |
| [18.14 逐行读懂一个真实的 Spring Boot pom.xml](#1814-逐行读懂一个真实的-spring-boot-pomxml-must-know) |  |  |  | [406](#1814-逐行读懂一个真实的-spring-boot-pomxml-must-know) |
| [本章练习 411](#1815-本章练习) · [迷你项目 414](#1816-迷你项目多模块-minimall-订单-json-工具) · [面试题 419](#1817-面试题) · [本章小结 421](#场景-scenario-5) | · | [掌握检查清单](#1819-掌握检查清单mastery-checklist) | [ 422](#1819-掌握检查清单mastery-checklist) · [练习答案与解析 423](#1820-练习答案与解析) |  |
| [**Phase 2 阶段验收：Java 核心（Java Core）**](#java-后端开发完整自学教材--第一卷下-phase-2-阶段验收java-核心java-core) |  |  |  | [**427**](#java-后端开发完整自学教材--第一卷下-phase-2-阶段验收java-核心java-core) |

# Java 后端开发完整自学教材 · 第一卷（下） 全书总目录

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

Java 后端开发完整自学教材 · 第一卷（下） 全书总目录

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

Java 后端开发完整自学教材 · 第一卷（下） 全书总目录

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

Java 后端开发完整自学教材 · 第一卷（下） Phase 2 · Java 核心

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

## Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

**PHASE 2 · JAVA CORE · JAVA 核心**

**第 13 章**

# Optional 与日期时间 API

_Chapter 13 · Optional & Date-Time API_

**本章学习目标**

- 说出 NullPointerException 的常见来源，读懂 Java 14 起“有帮助的 NPE 信息”，快速定位链式 调用中为 null 的那一环。
- 使用 `of` 、 `ofNullable` 、 `empty` 创建 Optional，并用 `map` 、 `flatMap` 、 `filter` 、 `orElseGet` 、 `orElseThrow` 写出不需要层层判空的取值代码。
- 解释 `orElse` 与 `orElseGet` 的求值时机，排查“默认值方法被意外执行”引起的重复注册、多发短

信等问题。

- 判断 Optional 适合与不适合的场景，识别 `isPresent()` + `get()` 、Optional 字段、Optional 参数 等坏设计。
- 说出 Date、Calendar、SimpleDateFormat 的缺陷，熟练使用 LocalDate、LocalDateTime、 Instant、ZonedDateTime、OffsetDateTime、Duration、Period 完成时间的创建、计算与转换。
- 用 DateTimeFormatter 正确格式化与解析时间，复现并解释 `yyyy` 与 `YYYY` 的跨年 Bug，排查 DateTimeParseException。
- 按“存储用 UTC、展示时转换、接口用 ISO-8601、范围查询用半开区间、时间来源注入 Clock”的 原则设计后端时间处理，比较 MySQL `DATETIME` 与 `TIMESTAMP` 。
- 实现订单 30 分钟支付超时、优惠券有效期校验与“今天的订单”查询范围，并用固定时钟验证边界 时刻。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 4 章（long 与毫秒时间戳）；第 6 章（包装类拆箱 NPE、不可变的 String、订单号 生成）；第 7 章（null 引用、不可变对象、Order 实体）；第 8 章（record、枚举、sealed 接 口）；第 9 章（ `Map.get` 查不到返回 null、返回空集合）；第 11 章（异常与

BusinessException）；第 12 章（Lambda、Supplier、 `findFirst` 返回 Optional）。

- **本章解决的问题**：空值和时间是后端 Bug 的两大高发区。前者让接口莫名其妙地返回 500，后者让

订单时间差 8 小时、优惠券提前失效、报表少算一天。本章教你用 Optional 把“可能不存在”写进 类型，用 java.time 把“时刻”和“本地时间”分清楚，并建立一套全书统一的时间处理约定。

- **后续应用**：第 16 章讲解线程安全与 ThreadLocal（13.6 节 SimpleDateFormat 问题的根源）；第 19、20 章使用 `DATETIME` 与日期函数；第 22 章解释范围查询与索引；第 25 章配置 JDBC 时区； 第 31 章配置 Jackson 日期格式；第 33 章让 Mapper 返回 Optional 并映射 LocalDateTime；第 35 章把 `orElseThrow` 抛出的业务异常转换为 404；第 47、57 章用延迟消息和定时任务实现订单超 时取消；第 48 章用 Clock 写出稳定的时间测试；第 51、52 章统一容器与 JVM 的时区。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 13.1 NullPointerException：空值的根源与代价 MUST KNOW

### 13.1.1 null 从哪里来

第 7 章讲过，**null** 表示“这个引用不指向任何对象”。对 null 调用方法、访问字段、自动拆箱或者读取数组 长度，JVM 都会抛出 **NullPointerException（NPE，空指针异常）**。NPE 本身很简单，难的是 null 的来源 太多、太隐蔽：

- **数据库**：允许 NULL 的列，例如 `orders.paid_at` （还没支付）、 `users.phone` （没填手机号），映射到 Java 后就是 null。
- **请求参数**：前端没有传某个 JSON 字段，反序列化后 DTO 的这个字段就是 null。
- **集合与 Map**： `map.get(key)` 查不到时返回 null（第 9 章）。
- **方法约定**：“查不到就返回 null”的查询方法，例如第 9 章迷你项目里的 `findById` 。
- **自动拆箱**： `Integer stock = null; int s = stock;` （第 6 章）。
- **外部系统**：第三方接口返回的 JSON 中缺了某个嵌套字段。

这些 null 最终会在某一行代码爆发。在后端，一个没有被处理的 NPE 会一路抛到框架层，用户看到的就是 500：

**数据来源**

数据库 NULL 列、缺失的 JSON 字段、Map.get 查不到、外部接口

没有判空就直接使用

**某一行业务代码**

抛出 NullPointerException

没有人处理，一路向上抛

**全局异常处理器**

记录 ERROR 日志，返回 500 INTERNAL\_ERROR（第 35 章）

**用户**

看到“服务器开小差了，请稍后再试”

快速排序的发明者 Tony Hoare 曾公开反思，把自己发明的空引用称为“价值十亿美元的错误”。null 的问 题不在于它存在，而在于**类型系统看不出一个引用会不会是 null**： `User findById(Long id)` 这个签名不会告 诉你“查不到时返回 null”，调用方只能靠文档和运气。本章前半部分就围绕这个问题展开。

### 13.1.2 有帮助的 NPE 信息 MUST KNOW

在 Java 14 之前，NPE 只告诉你“哪一行”出错。如果这一行是 `order.buyer().address().city()` ，三次方 法调用中到底哪一次返回了 null？只能靠猜或者打断点。**有帮助的 NPE 信息（Helpful** **NullPointerExceptions，JEP 358）** 在 Java 14 引入，从 Java 15 起默认开启，它会精确指出“哪个值是 null”。

`ch13/HelpfulNpeDemo.java` **Java**

```
import java.util.Map;
```

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

public class HelpfulNpeDemo { record Address(String city, String detail) { }

 record User(Long id, String username, Address address) { } record Order(String orderNo, User buyer, Long couponId) { }

 public static void main(String\[\] args) { _// 新注册的用户还没有填写收货地址：address 为 null；订单也没有使用优惠券_ User user = new User(1001L, "zhangsan", null);

 Order order = new Order("20261101111215242754435", user, null);

 try { _// 1. 链式调用中的某一环返回 null_ System.out.println(order.buyer().address().city()); } catch (NullPointerException e) {

 System.out.println("1) " + e.getMessage()); }

 try { _// 2. Map.get 找不到 key，返回 null_ Map\<Long, String\> nicknames = Map.of(1001L, "张三"); System.out.println(nicknames.get(1002L).length()); } catch (NullPointerException e) {

 System.out.println("2) " + e.getMessage()); }

 try { _// 3. 包装类型自动拆箱（第 6 章）_ long couponId = order.couponId();

 System.out.println(couponId); } catch (NullPointerException e) {

 System.out.println("3) " + e.getMessage()); }

 String remark = null; _// 4. 局部变量本身就是 null，且没有被捕获_ System.out.println(remark.strip());

 } }

### 本章示例都是单文件程序，全部用 JDK 21 实际运行。本节用 javac -g 编译（IDEA 与 Maven 默认带 -g ， 原因见下面的深入原理）：

**Shell**

javac -g -encoding UTF-8 HelpfulNpeDemo.java java HelpfulNpeDemo

### 运行结果（长行已折行）：

1. Cannot invoke "HelpfulNpeDemo$Address.city()" because the return value of "HelpfulNpeDemo$User.address()" is null
2. Cannot invoke "String.length()" because the return value of "java.util.Map.get(Object)" is null
3. Cannot invoke "java.lang.Long.longValue()" because the return value of "HelpfulNpeDemo$Order.couponId()" is null

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "String.strip()" because "remark" is null

at HelpfulNpeDemo.main(HelpfulNpeDemo.java:31)

### 逐条解读：

- 第 1 条：调用 Address.city() 失败，因为 User.address() 的返回值是 null。不用猜，就是“用户没有

### 地址”。 HelpfulNpeDemo$Address 是嵌套 record 编译后的类名，格式为“外部类$内部类”（第 8 章）。

- 第 2 条： Map.get(Object) 返回了 null，说明 1002 不在 Map 中。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

- 第 3 条：最隐蔽的一种。代码里看不到任何方法调用，信息却说调用 `Long.longValue()` 失败：这正是自 动拆箱在背后做的事（第 6 章）。
- 第 4 条：局部变量 `remark` 本身是 null。没有被捕获的异常会打印“异常类型 + 信息 + 堆栈”， `HelpfulNpeDemo.java:31` 指出了出错的行（第 11 章）。

加上 `-XX:-ShowCodeDetailsInExceptionMessages` 关掉这个特性，就能看到 Java 14 之前的样子：

```
1) null
2) null
3) null
Exception in thread "main" java.lang.NullPointerException
at HelpfulNpeDemo.main(HelpfulNpeDemo.java:31)
```

`getMessage()` 返回 null，日志里只剩一个光秃秃的异常类名。

**深入原理** **JVM 怎样知道“谁是 null” ADVANCED** NPE 发生时，JVM 只记下出错的字节码位置。直到有人第一次调用 `getMessage()` （例如打印日志）， JVM 才回头分析这个方法的字节码：出错的指令是调用 `Address.city()` ，它的调用对象来自上一条指 令 `User.address()` 的返回值，于是生成“because the return value of ... is null”。这种**延迟计算**意 味着没人读取信息时几乎没有额外开销。

局部变量名来自 class 文件中的局部变量表（LocalVariableTable），只有用 `javac -g` 编译才会生成。 没有它时，信息里会写成 `"<local1>"` 这样的槽位编号（第 5 章提过）；用 `java HelpfulNpeDemo.java` 直接运行源文件时也是如此。另外，手动 `throw new NullPointerException()` 或

`Objects.requireNonNull` 抛出的 NPE 不会被改写，它们的信息由你自己决定。

### 13.1.3 对付 null 的几种武器 MUST KNOW

有了精确的 NPE 信息，排查变容易了。但更好的做法是让 null 少出现、早暴露：

| **手段** | **写法** | **适用场景** |
| --- | --- | --- |
| 快速失败 | ` Objects.requireNonNull(order, "order  `不能为空`")` | 方法入口，参数绝不应为 null |
| 给默认值 | `Objects.requireNonNullElse(keyword, "")` | 可能为 null，且有合理默认值 |
| 返回空集合 | 返回 `List.of()` 而不是 null（第 9 章） | 一组结果为空 |
| 返回 Optional | `Optional<Product> findById(Long id)` | 单个结果可能不存在 |
| 参数校验 | `@NotNull` 、 `@NotBlank` （第 34 章） | 拦住请求中缺失的字段 |
| 数据库约束 | `NOT NULL` 与默认值（第 19 章） | 从源头禁止空值 |

**开发者思维** **null 越早暴露越好** 看两种写法：一种在 `OrderService` 的构造器里写 `this.mapper = Objects.requireNonNull(mapper)` ； 另一种什么都不检查，等到第一次下单时才在 `mapper.insert(...)` 处抛出 NPE。前者在应用启动、对 象创建的那一刻就失败，异常栈直接指向“谁传了 null”；后者可能在上线几天后的某个请求里才爆 发，异常栈指向的是“使用 null 的地方”，离真正的源头已经隔了好几层调用。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 这就是快速失败（Fail Fast）原则（第 11 章）：在边界上（构造器、公共方法入口、接口参数）尽早拒 绝非法的 null；在内部，让“可能为空”的值用 Optional 或空集合显式表达。最糟糕的做法是到处写 `if (x != null)` 默默跳过——它不会报错，但会把错误数据悄悄带到下游。

### 本章接下来的重点是第四种：Optional。

### 13.2 Optional 是什么：创建 Optional MUST KNOW

## 13.2.1 一个“可能为空”的盒子

### Optional（ `java.util.Optional<T>` ，Java 8 引入）是一个容器对象：它要么装着一个非 null 的值，要么是 空的。它最重要的价值，是把“可能不存在”写进方法签名：

**Java**

`User` ` findById(Long id);               `` //  `_查不到时返回什么？_`null`_？抛异常？签名里看不出来_ ` Optional<User> findById(Long id);     `` //  `_签名本身就在说：结果可能不存在，请你处理_

### 调用方拿到 `Optional<User>` 后，编译器不允许把它直接当 `User` 用，必须先决定“不存在怎么办”。一个原

### 本要到运行期才暴露的 NPE，就这样被提前到了写代码的时候。

### 通俗理解 把 Optional 想象成一个快递盒

### 快递盒可能装着商品，也可能是空的（商家缺货）。你不会闭着眼睛把手伸进去就用，而是先看一眼： 有货就拆开用，没货就换一家（默认值），或者投诉（抛异常）。

### 回到准确的定义：Optional 是最多包含一个非 null 元素的不可变容器，它提供了一组方法，让你声明

### “有值时怎样、没值时怎样”，而不必写 `if (x != null)` 。注意盒子本身不能是 null：返回 Optional 的方法绝不应该返回 null。

## 13.2.2 三种创建方式

`ch13/OptionalCreateDemo.java` **Java**

```
import java.util.Optional;
public class OptionalCreateDemo {
    public static void main(String[] args) {
```

 `Optional<String> name = Optional.of(`"机械键盘`  K87");     `` //  `_确定有值_ ` Optional<String> phone = Optional.ofNullable(null);    `` //  `_可能为_`  null  `_的值_

 ` Optional<String> none = Optional.empty();              `` //  `_明确表示“没有”_

```
        System.out.println(name + " | " + phone + " | " + none);        System.out.println(name.isPresent() + " " + phone.isEmpty()
                + " " + phone.equals(none));
```

 `try` { `             Optional.of(null);                                 `` // of  `_拒绝_`  null `_：快速失败_ } `catch (NullPointerException e) {`

```
            System.out.println("Optional.of(null) -> " + e);        }
```

 `try` { `             none.get();                                        `` //  `_空盒子里取不出东西_

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 } catch (RuntimeException e) { System.out.println("none.get() -\> " + e);

 } }

}

### 运行结果：

Optional\[机械键盘 K87\] \| Optional.empty \| Optional.empty true true true

Optional.of(null) -\> java.lang.NullPointerException none.get() -\> java.util.NoSuchElementException: No value present

| **方法** | **参数为 null 时** | **用途** |
| --- | --- | --- |
| Optional.of(value) | 立即抛出 NPE | 值一定不为 null；为 null 说明程序有 Bug |
| Optional.ofNullable(value) | 返回空 Optional | 值可能为 null，最常用 |
| Optional.empty() | 不接收参数 | 明确返回“没有” |

### 几个细节：

- toString 输出 Optional\[值\] 或 Optional.empty ；两个空 Optional 用 equals 比较为 true。
- Optional.of(null) 抛出的 NPE 没有详细信息，因为它是 Objects.requireNonNull 主动抛出的，不是 JVM 生成的。
- 空 Optional 调用 get() 抛出 NoSuchElementException: No value present ——这只是把 NPE 换了个名 字，13.3.1 节会说明为什么要避免 get() 。

### 常见错误 用 Optional.of 包装可能为 null 的值

### 错误写法： return Optional.of(productMap.get(id));

### 后果：id 不存在时 get 返回 null， Optional.of(null) 当场抛出 NPE。本想用 Optional 消灭 NPE， 结果亲手制造了一个。

### 正确写法：来源可能为 null 时一律用 Optional.ofNullable(productMap.get(id)) 。只有当你确定值不 为 null、并且希望它一旦为 null 就立即暴露 Bug 时，才用 of 。

### 13.3 从 Optional 中取值 MUST KNOW

## 13.3.1 get 与 isPresent：为什么要避免

### 初学者最自然的写法是：

**Java**

Optional\<User\> user = userRepository.findById(id); if (user.isPresent()) {

 return user.get().getUsername(); }

return "匿名用户";

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 它能工作，但和 if (user != null) 没有本质区别，只是更啰嗦；一旦漏写 isPresent() ， get() 照样抛异 常。正因为 get() 太容易被误用，Java 10 增加了含义完全相同、名字却更醒目的 orElseThrow() ，提醒你 “这里可能抛异常”。上面的代码应当写成一行（ map 在 13.4 节讲解）：

**Java**

return userRepository.findById(id).map(User::getUsername).orElse("匿名用户");

## 13.3.2 orElse 与 orElseGet：立即求值的陷阱

### 两者都是“有值就返回值，没值就返回默认值”，区别在于默认值什么时候计算：

**ch13/OrElseTrapDemo.java** **Java**

import java.util.Map; import java.util.Optional;

public class OrElseTrapDemo { _// 模拟本地缓存：只缓存了 1001 号商品的名称_

 static final Map\<Long, String\> CACHE = Map.of(1001L, "机械键盘 K87");

 static Optional\<String\> findInCache(Long id) { return Optional.ofNullable(CACHE.get(id));

 }

 static String loadFromDb(Long id) { _// 代价高：要查数据库_ System.out.println(" \[DB\] SELECT name FROM products WHERE id = " + id); return "商品-" + id;

 }

 public static void main(String\[\] args) { System.out.println("1. orElse，缓存命中：");

 String a = findInCache(1001L).orElse(loadFromDb(1001L)); System.out.println(" 结果：" + a);

 System.out.println("2. orElseGet，缓存命中："); String b = findInCache(1001L).orElseGet(() -\> loadFromDb(1001L)); System.out.println(" 结果：" + b);

 System.out.println("3. orElseGet，缓存未命中："); String c = findInCache(2002L).orElseGet(() -\> loadFromDb(2002L)); System.out.println(" 结果：" + c);

 } }

### 运行结果：

1. orElse，缓存命中： \[DB\] SELECT name FROM products WHERE id = 1001

 结果：机械键盘 K87

2. orElseGet，缓存命中： 结果：机械键盘 K87
3. orElseGet，缓存未命中： \[DB\] SELECT name FROM products WHERE id = 2002

 结果：商品-2002

### 第 1 段：缓存命中了，结果也是缓存里的值，但数据库查询照样执行了。第 2 段用 orElseGet ，命中时没有 查数据库。第 3 段未命中， orElseGet 才去查。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

原因不在 Optional，而在 Java 的方法调用规则：**调用方法之前，必须先算出所有实参的值**。 orElse(loadFromDb(1001L)) 的实参是一个表达式，Java 先执行 loadFromDb(1001L) ，再把结果传给 orElse ——这时 orElse 还没开始判断有没有值。 orElseGet 的参数是一个 Supplier （第 12 章），传进去的是 “一段还没有执行的代码”，只在需要时才调用。JDK 源码（简化）一目了然：

**Java**

public T orElse(T other) { return value != null ? value : other; _// other 早在调用前就算好了_

}

public T orElseGet(Supplier\<? extends T\> supplier) { return value != null ? value : supplier.get(); _// 需要时才执行 supplier_

}

| **写法** | **默认值何时计算** | **适合** |
| --- | --- | --- |
| orElse(常量或现成的变量) | 调用前（反正不费事） | orElse("匿名用户") 、 orElse(0) |
| orElseGet(() -\> 计算) | 只在值不存在时 | 查数据库、调远程接口、创建对象、有副作用的操作 |

### 警告 orElse 的参数里不要放有副作用的调用

### “副作用”指除了返回值之外还改变了外部世界：写数据库、发短信、扣库存、发消息。写在 orElse(...) 里的这类调用每次都会执行，不管 Optional 有没有值。轻则多一次数据库查询、拖慢接 口；重则重复注册、重复发券、多发短信。只要默认值需要“做点什么”才能得到，就用 orElseGet 。

### 调试训练 老用户每次登录都收到“欢迎注册”短信

### 现象（Symptom）：MiniMall 上线“手机号快捷登录”：账号存在就直接登录，不存在就自动注册并 发送欢迎短信。上线第二天，客服收到投诉：老用户每次登录都会收到一条“欢迎注册 MiniMall”；运 营还发现用户表里出现了许多手机号重复的账号。下面的程序复现了这段逻辑：

**ch13/LoginOrElseBug.java** **Java**

| import |  java.util.ArrayList; |
| --- | --- |
| import |  java.util.List; |
| import |  java.util.Optional; |
| public class | LoginOrElseBug { |
| record | User(Long id, String phone) { } |
| static | final List\<User\> USERS = new ArrayList\<\>(List.of(new User(1L, "13800001111"))); |
| static | Optional\<User\> findByPhone(String phone) { |

 return USERS.stream().filter(u -\> u.phone().equals(phone)).findFirst(); }

 static User registerAndWelcome(String phone) { User user = new User(USERS.size() + 1L, phone);

 USERS.add(user); _// 模拟 INSERT INTO users_ System.out.println("\[SMS\] 发送给 " + phone + "：欢迎注册 MiniMall！");

 return user; }

 static User login(String phone) { _// 手机号快捷登录_ return findByPhone(phone).orElse(registerAndWelcome(phone));

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API }

 `public` `static` `void` `main(String[] args) {` ` User user = login("13800001111");                      `` //  `_老用户登录_

`         System.out.println( `"登录成功，用户`  id=" + user.id()); ` `long count = USERS.stream().filter(u -> u.phone().equals("13800001111")).count();` `         System.out.println( `"手机号`  13800001111  `的账号数："`  + count); `

```
    }}
```

**错误信息（Error Message）**：没有异常，只有错误的副作用：

` [SMS]  `发送给`  13800001111 `：欢迎注册`  MiniMall `！ 登录成功，用户`  id=1 `

手机号`  13800001111  `的账号数：`2`

**可能原因（Possible Causes）**：1. `findByPhone` 没查到老用户，例如手机号带了空格或区号；2. 登录 接口被前端重复调用；3. 注册逻辑在不该执行的时候执行了。

**排查过程（Investigation）**：1. 单独打印 `findByPhone("13800001111")` ，结果是 `Optional[User[id=1, phone=13800001111]]` ，能查到，排除原因 1。2. 输出显示登录的确实是老账号 id=1，并且 `login` 只调用了一次，排除原因 2。3. 在 `registerAndWelcome` 第一行打断点，调试运行， 查看调用栈（Frames 面板）：它是从 `login` 中被调用的，此时 `orElse` 还没有开始执行。 **根本原因（Root Cause）**： `orElse` 的参数在调用前就会被求值。不管账号是否存在， `registerAndWelcome(phone)` 都会执行：插入一个新用户、发送一条短信，它的返回值随后被 `orElse` 丢弃，所以登录结果“看起来”完全正确。 `users.phone` 列没有唯一约束，数据库也没能拦住重复数 据。

**修复（Fix）**：

**Java**

```
return findByPhone(phone).orElseGet(() -> registerAndWelcome(phone));
```

修复后再运行，输出只剩“登录成功，用户 id=1”和“手机号 13800001111 的账号数：1”。 **预防（Prevention）**： `orElse` 只放常量或已经算好的值；Code Review 时把“ `orElse(` 后面跟着方 法调用”列为必查项；为“老用户登录”编写测试，断言注册方法从未被调用（第 49 章 Mockito 的 `verify(..., never())` ）；需要唯一的业务字段加唯一索引兜底（第 19 章）。

### 13.3.3 orElseThrow：不存在就是错误

很多时候“查不到”本身就是错误：用户请求的商品不存在，应该返回 404，而不是给一个假的默认商品。这 时用 `orElseThrow(Supplier)` 抛出业务异常：

**Java** `Product product = productRepository.findById(id)`

`         .orElseThrow(() -> new ` `BusinessException`( `                 ErrorCode.PRODUCT_NOT_FOUND,  `"商品不存在：`id=" + id));`

参数同样是 Supplier：异常对象只在值不存在时才创建（创建异常要收集堆栈，并不便宜）。无参的 `orElseThrow()` 抛出 `NoSuchElementException` ，适合“逻辑上一定有值，没有就是程序 Bug”的场合。13.5 节有完整的后端示例。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 把几种取值方式放在一起，选择思路如下：

### 拿到一个 Optional

### 值不存在时， 这算错误吗？

| 是 | 否 |
| --- | --- |
| orElseThrow | 只想在有值时 |
| 抛出业务异常，例如 404 | 做一件事？ |
| 是 | 否，需要一个结果 |
| ifPresent | 默认值的计算有成本 |
| ifPresentOrElse | 或有副作用吗？ |
|  | 否 是 |
|  | orElse orElseGet |
|  | 给出常量默认值 需要时才计算 |

### 13.4 转换 Optional：map、flatMap、filter 与更多 MUST KNOW

### Optional 真正的威力在于“转换”：不用打开盒子，就能对里面的值做处理，结果仍然装在盒子里。盒子是 空的，转换就自动跳过。下面的程序覆盖了全部常用的转换方法：

`ch13/OptionalTransformDemo.java` **Java**

| `import` | `  java.util.List; ` |
| --- | --- |
| `import` | `  java.util.Map; ` |
| `import` | `  java.util.Optional; ` |
| `public` `class` | `OptionalTransformDemo` { |
| `record` | `Address(String city) { }` |
| `record` | `User(Long id, String nickname, Address address) {` |

 ` Optional<Address> findAddress() {               `` //  `_返回值本身就是_`  Optional ` `return Optional.ofNullable(address);`

```
        }    }
    record Product(Long id, String name, boolean onSale) { }
```

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 static final Map\<Long, User\> USERS = Map.of( 1L, new User(1L, "张三", new Address("杭州")), 2L, new User(2L, null, null)); _// 没填昵称，也没填地址_ static final Map\<Long, Product\> PRODUCTS = Map.of( 1001L, new Product(1001L, "机械键盘 K87", true), 1002L, new Product(1002L, "旧款鼠标", false));

 static Optional\<User\> findUser(Long id) { return Optional.ofNullable(USERS.get(id));

 }

 static Optional\<Product\> findProduct(Long id) { return Optional.ofNullable(PRODUCTS.get(id)); }

 public static void main(String\[\] args) { _// 1. map：转换盒子里的值；转换结果为 null 时得到空的 Optional_ System.out.println(findUser(1L).map(User::nickname).orElse("匿名用户")); System.out.println(findUser(2L).map(User::nickname).orElse("匿名用户"));

 _// 2. flatMap：转换函数本身返回 Optional 时使用_ System.out.println(findUser(1L).flatMap(User::findAddress) .map(Address::city).orElse("未填写地址")); System.out.println(findUser(2L).flatMap(User::findAddress) .map(Address::city).orElse("未填写地址"));

 _// 3. filter：有值但不满足条件，同样变成空的 Optional_ boolean onSale = findProduct(1002L).filter(Product::onSale).isPresent(); System.out.println("1002 在售吗？" + onSale);

 _// 4. ifPresent / ifPresentOrElse（Java 9）_ findProduct(1001L).ifPresent(p -\> System.out.println("加入购物车：" + p.name())); findProduct(9999L).ifPresentOrElse(

 p -\> System.out.println("加入购物车：" + p.name()), () -\> System.out.println("商品 9999 不存在"));

 _// 5. or（Java 9）：自己为空时，换另一个 Optional 来源_ Optional\<Product\> fromCache = Optional.empty(); Optional\<Product\> product = fromCache.or(() -\> findProduct(1001L)); System.out.println("or -\> " + product.map(Product::name).orElseThrow());

 _// 6. stream（Java 9）：接入 Stream，配合 flatMap 丢掉不存在的元素_ List\<String\> names = List.of(1001L, 9999L, 1002L).stream() .map(OptionalTransformDemo::findProduct) .flatMap(Optional::stream)

 .map(Product::name) .toList();

 System.out.println(names); }

}

### 运行结果：

张三 匿名用户

杭州 未填写地址

1002 在售吗？false 加入购物车：机械键盘 K87

商品 9999 不存在

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API ` or ->  `机械键盘`  K87 `

\[机械键盘`  K87,  `旧款鼠标\]

逐个说明：

- `map(f)` ：有值时用 f 转换，并用 `ofNullable` 包装转换结果；没值时直接返回空。所以 2 号用户的 `nickname` 为 null 时， `map` 自然得到空 Optional， `orElse` 补上“匿名用户”，全程没有一句判空。
- `flatMap(f)` ：f 本身返回 Optional 时使用。 `User::findAddress` 返回 `Optional<Address>` ，如果用 `map` ，得到的是 `Optional<Optional<Address>>` ——盒子套盒子； `flatMap` 会把它“压平”。这和第 12 章 Stream 的 `flatMap` 是同一个思想。
- `filter(p)` ：有值但不满足条件时，变成空。“商品存在**并且**在售”这类组合条件，用它写起来很自然。
- `ifPresent(consumer)` ：有值时执行一段代码； `ifPresentOrElse(consumer, runnable)` 同时处理没值的情 况。它们没有返回值，适合“做一件事”，例如记日志、发事件。
- `or(supplier)` ：自己为空时，换一个 Optional。它和 `orElseGet` 的区别是返回值仍然是 Optional，适 合“先查本地缓存、再查 Redis、最后查数据库”这种多级回退，每一级都可能查不到。
- `stream()` ：有值时是只含一个元素的流，没值时是空流。配合 `flatMap(Optional::stream)` ，可以一步丢 掉批量查询中不存在的结果。

用一张图看清 `flatMap` 链上的类型变化（图中用括号代替泛型的尖括号）：

**Optional（User）**

findUser(1L) 的结果，可能为空

flatMap(User::findAddress)

**Optional（Address）**

用户可能没填地址；为空时后续步骤全部跳过

map(Address::city)

**Optional（String）**

城市名

orElse("未填写地址")

**String**

最终一定有值

链上任何一步得到空，后面的 `map` 、 `flatMap` 都会被跳过，直接走到 `orElse` 。这正是它能替代层层 `if (x` `!= null)` 的原因：判空逻辑被统一收进了 Optional 内部，业务代码只描述“有值时怎样转换”和“最后没 值时怎样兜底”。

**版本说明** **Optional 的 API 是逐步补齐的** Java 8 提供了 `of` 、 `ofNullable` 、 `empty` 、 `get` 、 `isPresent` 、 `ifPresent` 、 `orElse` 、 `orElseGet` 、 `orElseThrow(Supplier)` 、 `map` 、 `flatMap` 、 `filter` ；Java 9 增加了 `ifPresentOrElse` 、 `or` 、 `stream` ；Java 10 增加了无参的 `orElseThrow()` ；Java 11 增加了 `isEmpty()` 。本书基于 JDK 21，这些 方法都可以使用；维护基于 Java 8 的老项目时要留意。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 此外还有专门用于基本类型的 OptionalInt 、 OptionalLong 、 OptionalDouble ，可以避免装箱。例如 IntStream.of(scores).average() 返回 OptionalDouble ：空数组没有平均值，这正是第 5 章留下的 “空数组的平均分该返回什么”的标准答案。

### 13.5 Optional 的正确用法与坏设计 MUST KNOW

## 13.5.1 适合：可能不存在的查询返回值

### Optional 的设计初衷很明确：作为方法的返回值，表示“可能没有结果”。最典型的就是按 id 查询。第 9 章迷你项目的 findById 查不到时返回 null，现在把它改成 Optional，并看看 Service 层怎样使用：

**ch13/ProductServiceDemo.java** **Java**

import java.math.BigDecimal; import java.util.HashMap;

| import |  java.util.List; |  |
| --- | --- | --- |
| import |  java.util.Map; |  |
| import java.util.Optional; |  |  |
| public_//_  | class ProductServiceDemo {_简化版的错误码与业务异常（第_ |  |
| enum PRODUCT\_NOT\_FOUND( | ErrorCode { 404); |  |
|  | final int status; |  |

 _11 章完整设计，第 35 章转换为 HTTP 响应）_

 ErrorCode(int status) { this.status = status; } }

 static class BusinessException extends RuntimeException { final ErrorCode errorCode;

 BusinessException(ErrorCode errorCode, String message) { super(message);

 this.errorCode = errorCode; }

 }

 record Product(Long id, Long categoryId, String name, BigDecimal price) { }

 _/\*\* 数据访问层：查询单个对象，“查不到”是正常结果，用 Optional 表达 \*/_ static class ProductRepository {

 private final Map\<Long, Product\> products = new HashMap\<\>();

 void save(Product p) { products.put(p.id(), p); }

 Optional\<Product\> findById(Long id) { return Optional.ofNullable(products.get(id));

 }

 List\<Product\> findByCategoryId(Long categoryId) { _// 集合：查不到返回空列表_ return products.values().stream()

 .filter(p -\> p.categoryId().equals(categoryId)) .toList();

 } }

 _/\*\* 业务层：由业务决定“查不到”意味着什么 \*/_ static class ProductService {

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 private final ProductRepository repository;

 ProductService(ProductRepository repository) { this.repository = repository; }

 Product getProduct(Long id) { _// 商品详情：查不到就是错误_ return repository.findById(id)

 .orElseThrow(() -\> new BusinessException( ErrorCode.PRODUCT\_NOT\_FOUND, "商品不存在：id=" + id));

 }

 String nameOrPlaceholder(Long id) { _// 历史订单：查不到用占位名_ return repository.findById(id).map(Product::name).orElse("（商品已删除）"); }

 }

 public static void main(String\[\] args) {

| ProductRepository repo = new | ProductRepository(); |
| --- | --- |
|  repo.save(new Product(1001L,  | 1L, "机械键盘 K87", new BigDecimal("299.00"))); |
| ProductService service = new | ProductService(repo); |

 System.out.println(service.getProduct(1001L)); System.out.println(service.nameOrPlaceholder(42L));

 System.out.println("分类 2 的商品：" + repo.findByCategoryId(2L)); try {

 service.getProduct(42L); } catch (BusinessException e) { _// 第 35 章交给全局异常处理器_ ErrorCode code = e.errorCode;

 System.out.println(code.status + " " + code + " " + e.getMessage()); }

 } }

### 运行结果：

Product\[id=1001, categoryId=1, name=机械键盘 K87, price=299.00\] （商品已删除）

分类 2 的商品：\[\] 404 PRODUCT\_NOT\_FOUND 商品不存在：id=42

### 这段代码体现了后端分层中的一条重要分工：

1. **Repository（数据访问层）只陈述事实**：“这个 id 有没有对应的商品”。查不到不是错误，所以返回

### Optional\<Product\> ，而不是抛异常，也不是返回 null。

2. **Service（业务层）决定后果**：同样是“查不到”，商品详情接口要抛出 PRODUCT\_NOT\_FOUND （第 35 章由

### 全局异常处理器转换为 HTTP 404，错误体中的 message 正是“商品不存在：id=42”）；而历史订单页 面只需要一个占位名。同一个 findById ，在不同业务里用 orElseThrow 或 map + orElse 表达不同的语 义。

3. **集合查询不用 Optional**： findByCategoryId 查不到时返回空列表 \[\] 。空列表本身就能表达“没有”， 调用方直接遍历即可（第 9 章的“永远不要返回 null”）。

### 这也是主流框架的做法：Spring Data 的 CrudRepository.findById 返回 Optional\<T\> ；MyBatis 从 3.5

### 起，Mapper 接口的单行查询方法也可以声明为返回 Optional\<Product\> （第 33 章）。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

**面试提示** **为什么不在 Repository 里直接抛“商品不存在”？** 因为“查不到意味着什么”是业务规则，不是数据访问规则。如果 Repository 直接抛异常，那么“下单 前检查商品是否存在”“后台批量导入时跳过不存在的商品”这些不把“查不到”当错误的场景，就只 能用 try/catch 来控制流程——这是第 11 章明确反对的做法。回答时能说出“数据层陈述事实、业务 层决定后果”，并举出两种不同的处理方式，就说明你理解了分层的意义。

### 13.5.2 不适合：字段、参数、集合与序列化

下面这些用法在代码评审中经常被打回：

**Java**

`public` `class` `User` { ` private Optional<String> phone;                       `` // 1.  `_不要用作字段_

} `public` ` List<Product> search(Optional<String> keyword);    `` // 2.  `_不要用作参数_

`public` ` Optional<List<Order>> findOrders(Long userId);     `` // 3.  `_不要包装集合_ ` List<Optional<Product>> results;                          `` // 4.  `_不要放进集合_

1. **字段**：Optional 没有实现 `Serializable` ，不能参与 Java 原生序列化；MyBatis 映射实体字段时也不认 识它；字段本身还可能被赋值为 null，反而多了一种“空”。字段直接用普通类型，需要时另写一个返回 Optional 的方法，就像 OptionalTransformDemo 中 `User` 的 `findAddress()` 。
2. **参数**：调用方被迫写 `search(Optional.empty())` ，而且仍然可以传 null 进来。可选参数用方法重载 （ `search()` 与 `search(String keyword)` ），或者允许 null 并在方法开头处理。
3. **集合**：空集合已经能表达“没有”， `Optional<List<Order>>` 让调用方先拆盒子、再判断列表是否为空， 双重麻烦。
4. **集合元素**： `List<Optional<Product>>` 通常说明上游少做了一步，应该先用 `flatMap(Optional::stream)` 过滤掉空值。

关于 JSON 序列化：Spring Boot 默认为 Jackson 注册了处理 Optional 的模块，空 Optional 会被写成 `null` ；但没有注册这个模块的普通 `ObjectMapper` 遇到 Optional 字段会直接报错（用 Jackson 2.21 实测， 错误信息以 `Java 8 optional type ... not supported by default` 为主体）。DTO 的字段同样保持普通类 型，能不能为空交给 `@NotNull` 等校验注解表达（第 34 章），这样无论换哪种序列化方式都不会出问题。

### 13.5.3 反模式速查

| **反模式** | **问题** | **改进** |
| --- | --- | --- |
| `isPresent()` + `get()` | 和判 null 一样啰嗦，漏判就抛异常 | `map` 、 `orElse` 、`orElseThrow` |
| 返回 Optional 的方法里 `returnnull` | 调用方 `.map(...)` 直接 NPE | 永远返回`Optional.empty()` |
| `Optional.of(`可能为`  null  `的值) | 当场 NPE | `ofNullable` |
| `orElse(`有副作用的调用) | 副作用每次都执行 | `orElseGet` |
| 只为替代一次判空就包一层 | `Optional.ofNullable(x).ifPresent(...)` 不比 if清楚 | 简单判空直接写 if |

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

| **反模式** | **问题** | **改进** |
| --- | --- | --- |
| 用 `==` 比较 Optional、对它加锁 | Optional 是“基于值的类”，不保证对象身份 | 用 `equals` ，不要同步 |

最后一行需要解释一下：Optional 被 JDK 文档声明为**基于值的类（value-based class）**，只关心“装的是

什么”，不承诺“是不是同一个对象”。两个内容相同的 Optional 可能是同一个对象，也可能不是，所以不 能用 `==` 判断，也不能用作 `synchronized` 的锁对象。

**开发者思维** **什么时候不该用 Optional？**

Optional 是表达“可能没有返回值”的工具，不是消灭 null 的万能药。判断时可以问自己三个问题：

1. 这是方法的**返回值**吗？字段、参数、集合元素基本都不该用它。
2. “没有”是一种**正常结果**吗？如果“没有”说明调用方用错了（例如必填参数传了 null），应当快速 失败、抛出异常，而不是返回空 Optional 把问题往后推。
3. 调用方真的需要处理“没有”吗？如果一个方法总是有结果，返回 Optional 只会让每个调用方多写 一次 `orElseThrow()` 。

另外，Optional 是一个对象，每次包装都有一次内存分配。在处理百万条数据的循环里大量创建

Optional，或者在性能敏感的底层代码中使用它，都不划算。简单清晰永远优先于“看起来很函数 式”。

**最佳实践** **Optional 使用清单**

- 查询单个对象、可能查不到的方法，返回 `Optional<T>` ；查询多个对象的方法，返回空集合。
- 返回 Optional 的方法内部永远不要 `return null` 。
- 取值优先用 `map` 、 `flatMap` 、 `orElse` 、 `orElseGet` 、 `orElseThrow` ，避免 `get()` 。
- “查不到”应当成为业务错误时，在 Service 层用 `orElseThrow` 抛出带错误码的 `BusinessException` 。
- 字段、方法参数、DTO 属性使用普通类型，配合 `@NotNull` 等校验注解表达是否必填。

### 13.6 旧的 Date 与 Calendar 有什么问题 SHOULD KNOW

从这一节开始进入本章的第二个主题：时间。Java 8 之前，处理时间只能用 `java.util.Date` 、

`java.util.Calendar` 和 `java.text.SimpleDateFormat` 。你仍会在老项目、老教程和 JDBC 的 `java.sql.Timestamp` 中遇到它们，所以要知道它们错在哪里。

`ch13/LegacyDateDemo.java` **Java**

```
import java.util.Calendar;import java.util.Date;
public class LegacyDateDemo {
    @SuppressWarnings("deprecation")
```

 `public` `static` `void` `main(String[] args) {` ` // 1.  `_年份从_`  1900  `_起算、月份从_`  0  `_起算：本想表示_`  2026-03-01 `

```
        Date wrong = new Date(2026, 3, 1);
        System.out.println("new Date(2026, 3, 1) = " + wrong);
```

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 _// 2. Calendar 的月份同样从 0 开始：2 表示三月_ Calendar cal = Calendar.getInstance();

 cal.clear(); cal.set(2026, 2, 1, 20, 0, 0);

 Date promoStart = cal.getTime(); System.out.println("促销开始 = " + promoStart + "，毫秒 = " + promoStart.getTime());

 _// 3. Date 是可变的：把对象交给别人，别人就能改掉你的数据_ Date reportTime = promoStart; _// 以为只是“借用一下”_

 reportTime.setTime(0); System.out.println("被改之后 promoStart = " + promoStart);

 } }

### 为了模拟国内的服务器，用 -Duser.timezone=Asia/Shanghai 指定 JVM 默认时区运行：

**Shell**

javac -encoding UTF-8 LegacyDateDemo.java java -Duser.timezone=Asia/Shanghai LegacyDateDemo

### 运行结果：

new Date(2026, 3, 1) = Thu Apr 01 00:00:00 CST 3926 促销开始 = Sun Mar 01 20:00:00 CST 2026，毫秒 = 1772366400000

被改之后 promoStart = Thu Jan 01 08:00:00 CST 1970

### 四个问题一目了然：

1. **反直觉的 API**： new Date(2026, 3, 1) 的年份要加上 1900、月份从 0 开始，于是得到 3926 年 4 月 1

### 日。这个构造器早已被标记为 @Deprecated 。 Calendar 的月份同样从 0 开始， cal.set(2026, 2, 1, ...) 才是 3 月 1 日，代码里写 Calendar.MARCH 能稍微好一点。

2. **名不副实**： Date 并不是“日期”，它内部只有一个 long，表示距离 1970-01-01T00:00:00Z 的毫秒数 （第 4 章的时间戳）。打印出来的“北京时间”是 toString() 临时按 JVM 默认时区换算的，换一台时 区设置不同的服务器，同一个 Date 打印出来就不一样。
3. **可变**： Date 有 setTime 等修改方法。 reportTime = promoStart 只复制了引用（第 7 章），改 reportTime 就改了 promoStart ，促销开始时间变成了 1970 年。把 Date 作为字段的类，getter 必须返 回副本，否则封装形同虚设。
4. **含糊的时区缩写**：输出中的 CST 本意是中国标准时间（China Standard Time），但它同时也是美国中

### 部标准时间（Central Standard Time）的缩写。13.8.3 节会看到这个歧义在数据库连接中造成的事故。

### 第五个问题是线程安全。 SimpleDateFormat 在解析和格式化的过程中会修改自己内部的 Calendar 字段，多 个线程共享同一个实例就会互相踩踏：

**ch13/SimpleDateFormatRace.java** **Java**

import java.text.SimpleDateFormat; import java.util.concurrent.ExecutorService;

import java.util.concurrent.Executors; import java.util.concurrent.TimeUnit;

import java.util.concurrent.atomic.AtomicInteger; import java.util.concurrent.atomic.AtomicReference;

public class SimpleDateFormatRace { _// 错误示范：多个线程共享同一个 SimpleDateFormat（线程池见第 16 章）_

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 static final SimpleDateFormat SHARED = new SimpleDateFormat("yyyy-MM-dd");

 public static void main(String\[\] args) throws InterruptedException { String\[\] inputs = {"2026-01-15", "2026-06-30", "2026-12-31", "2027-02-28"};

 AtomicInteger wrong = new AtomicInteger(); AtomicInteger failed = new AtomicInteger();

 AtomicReference\<String\> sample = new AtomicReference\<\>(); ExecutorService pool = Executors.newFixedThreadPool(8);

 for (int i = 0; i \< 10\_000; i++) { String text = inputs\[i % inputs.length\];

 pool.submit(() -\> { try {

 String back = SHARED.format(SHARED.parse(text)); _// 解析后再格式化回去_ if (!back.equals(text)) {

 wrong.incrementAndGet(); }

 } catch (Exception e) { failed.incrementAndGet();

 sample.compareAndSet(null, e.toString()); }

 }); }

 pool.shutdown(); pool.awaitTermination(1, TimeUnit.MINUTES);

 System.out.println("10000 次中：结果错误 " + wrong + " 次，抛出异常 " + failed + " 次"); System.out.println("异常示例：" + sample.get());

 } }

### 运行结果（具体次数每次运行都不同）：

10000 次中：结果错误 3833 次，抛出异常 5878 次 异常示例：java.lang.NumberFormatException: For input string: ""

上面这次运行中，一万次操作近四成结果错误、近六成直接抛出异常；多运行几次，两者的比例会明显变化， 但出问题的总是大多数。更可怕的是“结果错误”的那些：程序不报错，悄悄写入了错误的日期。老项目里把 SimpleDateFormat 定义成 static final 常量，让所有请求线程共享，是一个非常经典的线上 Bug。旧时代 的补救办法是每次都 new 一个，或者用 ThreadLocal 给每个线程一份（第 16 章）；现代的答案是改用不可 变、线程安全的 DateTimeFormatter （13.10 节）。

### Java 8 引入的 java.time 包（JSR 310，由 Joda-Time 的作者主导设计）从根本上解决了这些问题：所有类 都不可变、线程安全；月份从 1 开始；“日期”“时间”“时刻”“时区”“时长”各有专门的类型。新代 码一律使用 java.time；需要与旧 API 交互时，用下面的转换方法：

| **旧类型** | **转为 java.time** | **从 java.time 转回** |
| --- | --- | --- |
| java.util.Date | date.toInstant() | Date.from(instant) |
| java.sql.Timestamp | ts.toLocalDateTime() 、ts.toInstant() | Timestamp.valueOf(ldt) 、Timestamp.from(instant) |
| java.util.GregorianCalendar | cal.toZonedDateTime() | GregorianCalendar.from(zdt) |

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 13.7 LocalDate、LocalTime 与 LocalDateTime MUST KNOW

### java.time 中最常用的三个类都以 Local 开头：

- **LocalDate**：日期，例如 2026-03-01 。
- **LocalTime**：一天之中的时间，例如 10:00 。
- **LocalDateTime**：日期 + 时间，例如 2026-03-01T20:00:30 。

### “Local”的意思是“本地的”：它们只描述日历和钟表上的读数，不包含任何时区信息。

### 通俗理解 桌上的台历与墙上的挂钟

### LocalDate 像一本台历，LocalTime 像一块挂钟，LocalDateTime 就是“台历 + 挂钟”的读数。读数

### 本身不说明你在哪里：同样是“晚上 8 点”，北京的晚上 8 点和伦敦的晚上 8 点相差 8 个小时（伦敦实 行夏令时的月份是 7 个小时）。

回到准确的定义：LocalDateTime 不是时间线上一个确定的时刻，只有再告诉它时区，才能确定它是哪 一刻（13.8 节）。这三个 Local 类适合表达生日（LocalDate）、营业时间和“每天 10:00 开抢” （LocalTime）、门店活动“3 月 1 日 10:00 开始”（LocalDateTime）这类与地点无关或地点不言自 明的概念。MiniMall 的实体字段 createdAt 等用的是 LocalDateTime，但约定含义一律是 UTC （13.11 节）。

**ch13/LocalDateTimeDemo.java** **Java**

import java.time.\*; import java.time.temporal.ChronoUnit;

import java.time.temporal.TemporalAdjusters;

public class LocalDateTimeDemo { public static void main(String\[\] args) {

 _// 1. 创建：月份从 1 开始，也可以用 Month 枚举_ LocalDate date = LocalDate.of(2026, Month.JANUARY, 31);

 LocalTime time = LocalTime.of(10, 0); _// 每天 10:00 开抢_ LocalDateTime start = LocalDateTime.of(date, time);

 LocalDateTime parsed = LocalDateTime.parse("2026-03-01T20:00:30"); System.out.println(date + " \| " + time + " \| " + start + " \| " + parsed);

 _// 2. 加减：返回新对象；超出月末时自动调整为当月最后一天_ LocalDate leapJan = LocalDate.of(2028, 1, 31);

 System.out.println("2026-01-31 加 1 个月 = " + date.plusMonths(1)); System.out.println("2028-01-31 加 1 个月 = " + leapJan.plusMonths(1));

 System.out.println("3 天后再加 30 分钟 = " + start.plusDays(3).plusMinutes(30)); System.out.println("当月最后一天 = " + date.with(TemporalAdjusters.lastDayOfMonth()) + "，下一个周一 = " + date.with(TemporalAdjusters.next(DayOfWeek.MONDAY)));

 _// 3. 比较_ LocalDate deadline = LocalDate.of(2026, 2, 1);

 System.out.println(date.isBefore(deadline) + " " + date.isAfter(deadline) + " " + date.isEqual(LocalDate.parse("2026-01-31"))

 + "，相差 " + ChronoUnit.DAYS.between(date, deadline) + " 天");

 _// 4. 获取字段_ System.out.println(date.getYear() + " 年 " + date.getMonthValue() + " 月 " + date.getDayOfMonth() + " 日，" + date.getDayOfWeek()

 + "，当年第 " + date.getDayOfYear() + " 天，闰年？" + date.isLeapYear());

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API _// 5. 非法日期在创建时就被拒绝_

 try { LocalDate.of(2026, 2, 30);

 } catch (DateTimeException e) { System.out.println(e.getMessage());

 } }

}

本章的 java.time 示例使用 import java.time.\*; ：同一个包中导入的类达到 5 个时，IDEA 默认也会自动合 并成这种写法。运行结果：

2026-01-31 \| 10:00 \| 2026-01-31T10:00 \| 2026-03-01T20:00:30 2026-01-31 加 1 个月 = 2026-02-28

2028-01-31 加 1 个月 = 2028-02-29 3 天后再加 30 分钟 = 2026-02-03T10:30

当月最后一天 = 2026-01-31，下一个周一 = 2026-02-02 true false true，相差 1 天

2026 年 1 月 31 日，SATURDAY，当年第 31 天，闰年？false Invalid date 'FEBRUARY 30'

- **创建**： of(...) 的月份从 1 开始，也可以写 Month.JANUARY ； parse 解析 ISO-8601 格式的文本（13.10 节）。注意 LocalDateTime 的 toString 在秒为 0 时会省略秒，所以打印出来是 2026-01-31T10:00 。
- **加减**： plusDays 、 plusMonths 、 minusHours 等方法都返回**新对象**。1 月 31 日加一个月，2 月没有 31 日，结果自动调整为当月最后一天：平年是 2 月 28 日，闰年 2028 年是 2 月 29 日。
- **调整**： with(TemporalAdjusters.xxx()) 能得到“当月最后一天”“下一个周一”“当月第一个周五” 等，比手工计算可靠得多。
- **比较**： isBefore 、 isAfter 、 isEqual ；计算间隔用 ChronoUnit.DAYS.between(a, b) ，结果为 b 减 a。
- **字段**： getYear 、 getMonthValue 、 getDayOfWeek （返回 DayOfWeek 枚举）、 getDayOfYear 、 isLeapYear 。
- **校验**： LocalDate.of(2026, 2, 30) 直接抛出 DateTimeException: Invalid date 'FEBRUARY 30' 。非法日 期在创建时就被拦住，不会像旧 API 那样悄悄“滚动”成 3 月 2 日。

**常见错误** **调用了加减方法，却忘了接住返回值** **错误写法**：

**Java**

LocalDateTime expireAt = order.getCreatedAt(); expireAt.plusMinutes(30); _// 返回值被丢弃_

**后果**：java.time 的类都不可变， plusMinutes 不会修改 expireAt ，而是返回一个新对象。这里的截止 时间仍然等于下单时间，订单刚创建就被判定为超时。

**正确写法**： LocalDateTime expireAt = order.getCreatedAt().plusMinutes(30); 。这和第 6 章 String 的“记得接住返回值”是同一个道理，IDEA 同样会对忽略返回值的调用给出警告。不可变的好处也和 String 一样：可以放心地在多个线程、多个对象之间共享，不用担心被别人改掉——这正是 13.6 节 Date 的反面。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 13.8 Instant、ZoneId、ZonedDateTime 与 OffsetDateTime

**MUST KNOW**

### 13.8.1 时间线上的点 vs 本地时间

理解 java.time 的关键，是分清两类概念：

- **时间线上的点（Instant，瞬间）**：全世界同一时刻，例如“MiniMall 促销开始的那一刻”。无论你在北 京还是纽约，这一刻只有一个。
- **本地时间（Local Date-Time）**：某个地方钟表上的读数，例如“北京时间 20:00”“纽约时间 07:00”。同一个瞬间，在不同地方的读数不同。

两者通过**时区**互相转换：瞬间 + 时区 = 本地时间；本地时间 + 时区 = 瞬间。缺少时区，二者就无法互换。

**通俗理解** **酒店大堂的世界时钟墙**

酒店大堂常挂着一排时钟，分别写着“北京”“伦敦”“纽约”。秒针同时走动，说明它们指向同一个 瞬间（Instant）；每块钟的读数不同，那是各地的本地时间（LocalDateTime）；钟下面的城市牌就是 时区（ZoneId）。

回到准确的定义：Instant 是相对于 UTC 时间 1970-01-01T00:00:00Z 的偏移量（秒 + 纳秒），与时 区无关；本地时间必须配上时区规则，才能落到时间线上的某一点。

java.time 几个核心类型之间的转换关系如下，箭头上是转换方法：

Instant 时间线上的一个点

atZone(zone) toInstant()

ZonedDateTime toInstant()

本地时间 + 时区规则

| toOffsetDateTime() | toLocalDateTime()atZone(zone) |
| --- | --- |
| OffsetDateTime | LocalDateTime |
| 本地时间 + 固定偏移 toLocalDate()LocalDate日期 | 不带时区的日期时间toLocalTime()LocalTime时间 |

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 注意从 LocalDateTime 到 Instant 的路上，必须经过 atZone(zone) 或 toInstant(offset) ，也就是必须交 代时区——java.time 用 API 设计强迫你回答“这是哪里的时间”。

## 13.8.2 Instant 与时间戳

**时间戳（Timestamp）** 在后端通常指 **Unix 时间（Unix Time）**：从 **1970-01-01T00:00:00Z** 开始经过的 秒数或毫秒数，这个起点叫 **纪元（Epoch）**。时间戳与时区无关，是不同系统之间交换时刻最朴素的方式： System.currentTimeMillis() 、JavaScript 的 Date.now() 返回的都是毫秒时间戳。在 Java 中，Instant 就 是时间戳的面向对象版本。

**ch13/InstantZoneDemo.java** **Java**

import java.time.\*;

public class InstantZoneDemo { public static void main(String\[\] args) {

 _// MiniMall 促销开始的时刻（第 1 章 1.11 节）：UTC 2026-03-01 12:00_ Instant start = Instant.parse("2026-03-01T12:00:00Z");

 System.out.println("Instant = " + start + "，epoch 毫秒 = " + start.toEpochMilli());

 _// 1. 同一个时刻，在不同时区的“墙上时间”不同_ String\[\] zones = {"Asia/Shanghai", "Europe/London", "America/New\_York"}; for (String id : zones) {

 System.out.println(start.atZone(ZoneId.of(id))); }

 _// 2. 同一个“墙上时间”，放进不同时区，是不同的时刻_ LocalDateTime wall = LocalDateTime.of(2026, 3, 1, 20, 0);

 Instant inShanghai = wall.atZone(ZoneId.of("Asia/Shanghai")).toInstant(); Instant inUtc = wall.atZone(ZoneOffset.UTC).toInstant();

 System.out.println(inShanghai + " 与 " + inUtc + " 相差 " + Duration.between(inShanghai, inUtc).toHours() + " 小时");

 _// 3. OffsetDateTime：本地时间 + 固定偏移量_ OffsetDateTime odt = start.atOffset(ZoneOffset.ofHours(8));

 System.out.println("OffsetDateTime = " + odt + "，同一时刻 = " + odt.toInstant());

 _// 4. 换时区：保持时刻不变，还是保持墙上时间不变？_ ZonedDateTime bj = start.atZone(ZoneId.of("Asia/Shanghai")); System.out.println("SameInstant -\> " + bj.withZoneSameInstant(ZoneOffset.UTC)); System.out.println("SameLocal -\> " + bj.withZoneSameLocal(ZoneOffset.UTC));

 _// 5. 时间戳：把秒当成毫秒的后果_ long seconds = start.getEpochSecond();

 System.out.println(seconds + " 当成毫秒 -\> " + Instant.ofEpochMilli(seconds)); }

}

### 运行结果：

Instant = 2026-03-01T12:00:00Z，epoch 毫秒 = 1772366400000 2026-03-01T20:00+08:00\[Asia/Shanghai\]

2026-03-01T12:00Z\[Europe/London\] 2026-03-01T07:00-05:00\[America/New\_York\]

2026-03-01T12:00:00Z 与 2026-03-01T20:00:00Z 相差 8 小时 OffsetDateTime = 2026-03-01T20:00+08:00，同一时刻 = 2026-03-01T12:00:00Z SameInstant -\> 2026-03-01T12:00Z

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API `SameLocal   -> 2026-03-01T20:00Z`

` 1772366400  `当成毫秒`  -> 1970-01-21T12:19:26.400Z `

逐段解读：

1. `Instant.parse("2026-03-01T12:00:00Z")` 末尾的 `Z` 表示 UTC（零偏移）。它的毫秒时间戳是 `1772366400000` ，与 13.6 节旧 Date 的 `getTime()` 完全相同——它们表示的是同一个瞬间。
2. 同一个瞬间，北京是 20:00（+08:00），伦敦是 12:00（冬季与 UTC 相同），纽约是 07:00 （-05:00）。这和第 1 章 1.11 节“3 月 1 日晚上 8 点（UTC 时间 12:00）开始促销”对得上。
3. 反过来，同一个本地时间“2026-03-01 20:00”，按北京时间理解和按 UTC 理解，是相差 8 小时的两个 瞬间。**一个 LocalDateTime 如果不约定时区，就无法确定是哪一刻**——这是后端时间 Bug 的总根源。
4. `withZoneSameInstant` 保持瞬间不变，换算成另一个时区的读数，这几乎总是你想要的； `withZoneSameLocal` 保持读数不变、只换时区标签，结果变成了另一个瞬间，相当于凭空把时间拨动了 8 小时。
5. 秒与毫秒混用： `1772366400` 是 10 位的秒级时间戳，误当成毫秒传给 `ofEpochMilli` ，得到 1970 年 1 月 21 日。

**常见错误** **秒级时间戳与毫秒级时间戳混用** **错误写法**：第三方支付回调里的 `pay_time` 字段是秒级时间戳 `1772366400` ，代码却写成 `Instant.ofEpochMilli(payTime)` 。

**后果**：支付时间变成 1970-01-21，对账报表里出现一批“五十多年前”的订单；反过来把毫秒当成 秒，会得到几万年以后的时间。

**正确写法**：先看清对方文档的单位：10 位数字通常是秒，13 位通常是毫秒，分别用 `Instant.ofEpochSecond(...)` 和 `Instant.ofEpochMilli(...)` 。自己设计接口时，优先使用 ISO-8601 字符串而不是裸数字；必须用数字时，在字段名中写明单位，例如 `expireAtMillis` （第 4 章的命名建 议）。

### 13.8.3 ZoneId 与 ZoneOffset

- **ZoneOffset（时区偏移量）**：与 UTC 相差多少，例如 `+08:00` 、 `-05:00` 、 `Z` 。它只是一个固定的数字。
- **ZoneId（时区）**：一个地区的时间规则，例如 `Asia/Shanghai` 、 `America/New_York` 。它包含历史上和未 来的偏移量变化：纽约冬季是 `-05:00` ，夏季是 `-04:00` 。

时区 ID 采用“大洲/城市”的格式，来自全球协作维护的 **IANA 时区数据库（tz database，简称 tzdb）**。 中国统一使用 `Asia/Shanghai` ，并不存在 `Asia/Beijing` 。

**不要使用三个字母的时区缩写**，它们有歧义。 `CST` 既可以是中国标准时间，也可以是美国中部标准时间，还 可以是古巴标准时间。在 JDK 21 中实测：

**Java**

`ZoneId.of("CST");` ` //  `_抛出_`  java.time.zone.ZoneRulesException: Unknown time-zone ID: CST `

`TimeZone.getTimeZone("CST").getRawOffset();` ` //  `_返回_`  -21600000 `_，即_`  -6  `_小时：这是美国中部时间！_

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

旧 API `TimeZone` 把 `CST` 理解为美国中部时间。早年的 MySQL 驱动正是在这里“翻车”：Linux 上的 MySQL 把自己的系统时区报告为 `CST` （本意是中国标准时间），驱动却按美国中部时间换算，读写的时间相 差 13 或 14 个小时（取决于美国当时是否处于夏令时）。这也是 MiniMall 在 JDBC URL 中显式写明 `serverTimezone=UTC` 的原因之一（13.11.4 节）。

### 13.8.4 ZonedDateTime 与 OffsetDateTime

| **类型** | **组成** | **是时间线上的点吗** | **典型用途** |
| --- | --- | --- | --- |
| `Instant` | 秒 + 纳秒（相对UTC） | 是 | 事件发生的时刻、日志、 `ErrorResponse.timestamp` |
| `LocalDateTime` | 日期 + 时间 | 否 | 地点不言自明的日期时间（如门店活动开始时间）；MiniMall 实体字段（约定为 UTC） |
| `ZonedDateTime` | 本地时间 + ZoneId | 是 | 按某地规则做日历计算：“北京时间明天 0 点” |
| `OffsetDateTime` | 本地时间 +ZoneOffset | 是 | 接口与数据交换： `2026-03-01T20:00+08:00` |

ZonedDateTime 知道夏令时规则，适合做“加一天”“到下个月”这类日历计算；OffsetDateTime 只记住 一个固定偏移量，不知道规则，但格式简单、含义明确，适合在 JSON、日志和数据库之间传递。

**深入原理** **这些对象里到底存了什么 ADVANCED**

- `Instant` ：一个 `long seconds` （距 1970-01-01T00:00:00Z 的秒数）加一个 `int nanos` （0～ 999,999,999）。时间线可以向前、向后延伸约十亿年，精度比 `java.util.Date` 的毫秒高得多，也 没有 32 位秒级时间戳的 2038 年上限（13.11.3 节）。
- `LocalDateTime` ：一个 `LocalDate` （年、月、日）加一个 `LocalTime` （时、分、秒、纳秒），没有任 何时区字段。
- `ZonedDateTime` ： `LocalDateTime` + `ZoneOffset` + `ZoneId` 。在夏令时切换的时候，同一个本地时间 可能对应两个偏移量（时钟回拨造成的重叠），或者一个都没有（时钟拨快造成的间隙），所以它既 要保存“规则来源” ZoneId，也要保存“算出来的偏移量” ZoneOffset。
- 时区规则来自 JDK 自带的 tzdb 数据文件（ `lib/tzdb.dat` ）。各国会调整时区政策，tzdb 每年都会 发布若干次更新，JDK 的更新版本会随之带上新数据。本书使用的 JDK 21.0.12 中， `ZoneRulesProvider.getVersions("UTC")` 显示的版本是 `2026b` 。服务器长期不升级 JDK，就可能在 某国调整时区政策后算错当地时间。

### 13.9 Duration 与 Period MUST KNOW

两个类都表示“一段时间”，区别在于计量单位：

- **Duration（时长）**：基于**秒和纳秒**，例如“30 分钟”“90 秒”。适合精确的机器时间。
- **Period（时段）**：基于**年、月、日**，例如“1 年 2 个月 3 天”。适合日历意义上的“一个月”“一 年”。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

**ch13/DurationPeriodDemo.java** **Java**

import java.time.\*; import java.time.temporal.ChronoUnit;

public class DurationPeriodDemo { public static void main(String\[\] args) {

 _// 1. Duration：以秒和纳秒计量的“时间长度”_ Duration payTimeout = Duration.ofMinutes(30);

 LocalDateTime createdAt = LocalDateTime.of(2026, 3, 1, 12, 0, 0); LocalDateTime now = LocalDateTime.of(2026, 3, 1, 12, 17, 25);

 Duration elapsed = Duration.between(createdAt, now); Duration left = payTimeout.minus(elapsed);

 System.out.println(payTimeout + " - " + elapsed + " = " + left); System.out.printf("剩余 %d 分 %02d 秒（共 %d 秒）%n",

 left.toMinutes(), left.toSecondsPart(), left.toSeconds()); System.out.println("30 天的毫秒数 = " + Duration.ofDays(30).toMillis());

 _// 2. Period：以年、月、日计量的“日期间隔”_ LocalDate birthday = LocalDate.of(2004, 3, 15);

 LocalDate today = LocalDate.of(2026, 3, 1); Period age = Period.between(birthday, today);

 System.out.println(age + "：" + age.getYears() + " 岁 " + age.getMonths() + " 个月 " + age.getDays() + " 天，总天数 " + ChronoUnit.DAYS.between(birthday, today));

 _// 3. 跨夏令时：“加 1 天”与“加 24 小时”不同（美国 2026-03-08 凌晨 2 点拨快 1 小时）_ ZoneId ny = ZoneId.of("America/New\_York");

 ZonedDateTime sat = ZonedDateTime.of(2026, 3, 7, 12, 0, 0, 0, ny); System.out.println("plusDays(1) = " + sat.plusDays(1));

 System.out.println("plus(24 小时) = " + sat.plus(Duration.ofHours(24))); ZonedDateTime gap = ZonedDateTime.of(2026, 3, 8, 2, 30, 0, 0, ny);

 System.out.println("凌晨 2:30 不存在 -\> " + gap); }

}

### 运行结果：

PT30M - PT17M25S = PT12M35S 剩余 12 分 35 秒（共 755 秒）

30 天的毫秒数 = 2592000000 P21Y11M14D：21 岁 11 个月 14 天，总天数 8021

plusDays(1) = 2026-03-08T12:00-04:00\[America/New\_York\] plus(24 小时) = 2026-03-08T13:00-04:00\[America/New\_York\]

凌晨 2:30 不存在 -\> 2026-03-08T03:30-04:00\[America/New\_York\]

- Duration.between(a, b) 计算两个时间点之间的长度； toString 采用 ISO-8601 的时长格式： PT30M 表

### 示 30 分钟， PT17M25S 表示 17 分 25 秒（P 是 Period 的意思，T 之后是时、分、秒）。 toMinutes() 返回总分钟数， toSecondsPart() （Java 9）返回去掉整分钟后剩下的秒数，格式化“剩余 12 分 35 秒” 这样的倒计时非常方便。

- 第 4 章计算“30 天的毫秒数”时要小心 int 溢出， Duration.ofDays(30).toMillis() 就没有这个烦恼，

### 可读性也更好。

- Period.between(birthday, today) 得到 P21Y11M14D （21 年 11 个月 14 天）， getYears() 就是周岁年

### 龄。要计算总天数，用 ChronoUnit.DAYS.between ，而不是 getDays() ——后者只是“14 天”这一部 分。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 最后三行展示了两者的本质区别。美国在 2026 年 3 月 8 日凌晨 2 点进入夏令时（Daylight Saving Time，DST），时钟从 2:00 直接拨到 3:00，这一天只有 23 个小时：

- plusDays(1) 是日历上的“明天同一时刻”：3 月 8 日 12:00，偏移量自动从 -05:00 变成 -04:00。
- plus(Duration.ofHours(24)) 是精确地过去 24 小时：由于这一天少了一个小时，落在 13:00。
- 凌晨 2:30 在这一天根本不存在，ZonedDateTime 自动把它顺延为 3:30。

### 所以，“会员有效期 1 个月”“每天 0 点结算”这类按日历定义的规则，应当用 Period 或 plusDays 、 plusMonths 在 ZonedDateTime 上计算；“支付超时 30 分钟”“验证码 5 分钟有效”这类精确时长，用 Duration。

### 常见错误 用 Duration 计算两个日期之间的天数

### 错误写法： Duration.between(LocalDate.of(2026, 3, 1), LocalDate.of(2026, 3, 8)) 。

### 后果：运行时抛出 UnsupportedTemporalTypeException: Unsupported unit: Seconds 。Duration 以秒

### 计量，而 LocalDate 没有“秒”这个概念。同理， Instant.plus(1, ChronoUnit.MONTHS) 也会失败：一 个月有多长取决于日历和时区，Instant 并不知道（练习 13-14）。

### 正确写法：日期之间的间隔用 Period.between 或 ChronoUnit.DAYS.between ；需要按月、按年计算的

### 时刻，先转换成某个时区的 ZonedDateTime ，计算完再转回 Instant。

| **13.10 DateTimeFormatter：格式化与解析**  |  | **MUST KNOW** |  |
| --- | --- | --- | --- |
| **13.10.1 格式化、解析与线程安全** | **13.10.1 格式化、解析与线程安全** | **13.10.1 格式化、解析与线程安全** | **13.10.1 格式化、解析与线程安全** |
| **格式化（Format）** 把时间对象变成字符串， | **解析（Parse）** |  把字符串变回时间对象。java.time 用 |  |
| DateTimeFormatter 完成这两件事。它 | **不可变、线程安全** | ，可以放心地定义成 static final |  常量，在所有请 |
| 求线程之间共享——这正是 13.6 节的  | SimpleDateFormat |  做不到的。 |  |
| **ch13/FormatterDemo.java** |  |  | **Java** |

import java.time.\*; import java.time.format.DateTimeFormatter;

import java.util.Locale;

public class FormatterDemo { _// DateTimeFormatter 不可变、线程安全：放心做成 static final 常量_

 static final DateTimeFormatter DISPLAY = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

 static final DateTimeFormatter ORDER\_NO\_TIME = DateTimeFormatter.ofPattern("yyyyMMddHHmmssSSS");

 static final DateTimeFormatter CN\_TEXT = DateTimeFormatter.ofPattern("M月d日 EEEE a h:mm", Locale.CHINA);

 static final DateTimeFormatter US\_TEXT = DateTimeFormatter.ofPattern("EEE, MMM d, h:mm a", Locale.US);

 public static void main(String\[\] args) { Instant paidAt = Instant.parse("2026-03-01T12:05:09.042Z");

 LocalDateTime utc = LocalDateTime.ofInstant(paidAt, ZoneOffset.UTC); _// 存储用_ ZonedDateTime beijing = paidAt.atZone(ZoneId.of("Asia/Shanghai")); _// 展示用_

 System.out.println("订单号时间部分 : " + utc.format(ORDER\_NO\_TIME));

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 System.out.println("ISO 本地时间 : " + utc.format(DateTimeFormatter.ISO\_LOCAL\_DATE\_TIME));

 System.out.println("ISO 时刻 : " + DateTimeFormatter.ISO\_INSTANT.format(paidAt));

 System.out.println("ISO 带偏移 : " + beijing.format(DateTimeFormatter.ISO\_OFFSET\_DATE\_TIME));

 System.out.println("北京时间展示 : " + beijing.format(DISPLAY)); System.out.println("中文文本 : " + beijing.format(CN\_TEXT));

 System.out.println("英文文本 : " + beijing.format(US\_TEXT));

 _// 解析：文本必须与模式一一对应_ LocalDateTime parsed = LocalDateTime.parse("2026-03-01 20:05:09", DISPLAY);

 System.out.println("解析结果 : " + parsed); }

}

### 运行结果：

订单号时间部分 : 20260301120509042 ISO 本地时间 : 2026-03-01T12:05:09.042

ISO 时刻 : 2026-03-01T12:05:09.042Z ISO 带偏移 : 2026-03-01T20:05:09.042+08:00

北京时间展示 : 2026-03-01 20:05:09 中文文本 : 3月1日 星期日 下午 8:05

英文文本 : Sun, Mar 1, 8:05 PM 解析结果 : 2026-03-01T20:05:09

- **存储与计算用 UTC**：订单号的时间部分按全书约定（第 1 章 1.11.3 节的修复代码已经用过）使用 UTC 毫 秒时间 yyyyMMddHHmmssSSS ，后面再拼接 6 位随机数，共 23 位。
- **展示时才转换**：同一个 paidAt ，展示给北京用户的是 2026-03-01 20:05:09 。
- **ISO-8601 预定义格式**： ISO\_LOCAL\_DATE\_TIME （不带时区）、 ISO\_INSTANT （UTC，带 Z ）、 ISO\_OFFSET\_DATE\_TIME （带偏移量）。各类型的 toString() 和 parse(text) 默认就使用 ISO 格式，所 以 13.7 节可以直接 LocalDateTime.parse("2026-03-01T20:00:30") 。
- **显式指定 Locale**：星期、月份名称、上午/下午这些文字依赖语言环境。同一个模式， Locale.CHINA 输 出“星期日 下午”， Locale.US 输出“Sun ... PM”。不指定时使用 JVM 默认 Locale，换一台服务器结 果就可能改变。

### 开发者思维 订单号里的时间该用 UTC 还是北京时间？

本书约定订单号使用 UTC 时间（第 1 章），理由是与数据库中的时间保持同一个基准，排查问题时可以 直接拿订单号里的时间去对照 created\_at 。也有团队选择业务时区，好处是客服一眼就能看出“这是哪 天的订单”，第 6 章 6.10.1 节的 20 位方案就是这样写的。两种做法都说得通，关键是**全团队统一，并** **写进接口文档**；最怕的是一半代码用 UTC、一半用本地时间，同一个订单号里的时间和数据库对不上， 排查时还得先猜它是哪个时区。

## 13.10.2 模式字母：大小写不同，含义完全不同

| **字母** | **含义** | **示例** | **容易混淆的字母** |
| --- | --- | ---: | --- |
| y 、 u | 年 | 2026 | Y 是基于周的年 |
| M | 月 | 03 、 3 | m 是分钟 |

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

| **字母** | **含义** | **示例** | **容易混淆的字母** |
| --- | --- | --- | --- |
| d | 一个月中的第几天 | 01 | D 是一年中的第几天 |
| H | 小时（0～23） | 20 | h 是 12 小时制，需配合 a |
| m 、 s | 分、秒 | 05 、 09 | S 是秒的小数部分 |
| E 、 a | 星期、上午/下午 | 星期日、下午 | 文字依赖 Locale |
| XXX | 偏移量 | +08:00 ，零偏移输出 Z | 不要用 z 输出 CST 这类缩写 |

### 字母的个数决定宽度： MM 固定输出两位（ 03 ）， M 只输出必要的位数（ 3 ）。解析时同样如此： MM 要求 文本中恰好是两位数字，这是 13.10.4 节解析错误最常见的原因。

## 13.10.3 yyyy 与 YYYY：一个只在年底出现的 Bug

### y 是我们熟悉的“年”，而 Y 是基于周的年（week-based year）：先把一年划分成一周一周，再看跨年

### 的那一周算作哪一年。这取决于两条规则：“一周从周几开始”和“新年的第一周至少要包含几天”，它们因 地区而异，由 Locale 决定。在 JDK 21 中， Locale.CHINA 的规则是“周一开始、第一周至少 1 天”； Locale.UK 是“周一开始、第一周至少 4 天”，这也是 ISO 8601 的规则。

### 一年中绝大多数日子里， yyyy 和 YYYY 的结果一模一样，所以这个 Bug 能顺利通过开发、测试和上线，直 到年底才爆发。国外已有知名互联网公司在年底因此出现过大面积的线上故障。

### 调试训练 12 月 30 日的订单显示成了 2027 年

### 现象（Symptom）：2026 年 12 月 28 日起，陆续有用户反馈“我的订单”里的下单时间变成了 2027

### 年，例如 12 月 30 日上午下的单显示为 2027-12-30 10:15:00 ，整整“穿越”了一年。到了 1 月 1 日，新下的订单又显示正常了，问题像是“自己好了”，但 12 月 28 日至 31 日的那些订单仍然显示为 2027 年。数据库里的时间完全正确。

### 错误信息（Error Message）：没有异常。用一个小程序复现展示逻辑，并把跨年前后每一天的格式化

### 结果打印出来对比：

**ch13/WeekYearBug.java** **Java**

import java.time.LocalDate; import java.time.LocalDateTime;

import java.time.format.DateTimeFormatter; import java.util.Locale;

public class WeekYearBug { _// 订单列表的展示格式：开发者把 yyyy 写成了 YYYY_

 static final DateTimeFormatter BUGGY = DateTimeFormatter.ofPattern("YYYY-MM-dd HH:mm:ss", Locale.CHINA);

 public static void main(String\[\] args) { LocalDateTime createdAt = LocalDateTime.of(2026, 12, 30, 10, 15, 0);

 System.out.println("订单下单时间：" + createdAt.format(BUGGY));

 _// 排查：把跨年前后的日期全部打印出来，对比 yyyy 与 YYYY_ DateTimeFormatter year = DateTimeFormatter.ofPattern("yyyy");

 DateTimeFormatter weekYearCn = DateTimeFormatter.ofPattern("YYYY", Locale.CHINA); DateTimeFormatter weekYearUk = DateTimeFormatter.ofPattern("YYYY", Locale.UK); System.out.println("日期 星期 yyyy YYYY(CHINA) YYYY(UK)");

 LocalDate d = LocalDate.of(2026, 12, 26);

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API `for` (`int i = 0; i < 10; i++, d = d.plusDays(1)) {`

```
            System.out.printf("%s  %-9s  %s  %s         %s%n", d, d.getDayOfWeek(),                    d.format(year), d.format(weekYearCn), d.format(weekYearUk));
        }    }
}
```

订单下单时间：`2027-12-30 10:15:00` 日期 星期`        yyyy  YYYY(CHINA)  YYYY(UK) `

| `2026-12-26` | `SATURDAY` | `2026` | `2026` | `2026` |
| ---: | --- | ---: | ---: | ---: |
| `2026-12-27` | `SUNDAY` | `2026` | `2026` | `2026` |
| `2026-12-28` | `MONDAY` | `2026` | `2027` | `2026` |
| `2026-12-29` | `TUESDAY` | `2026` | `2027` | `2026` |
| `2026-12-30` | `WEDNESDAY` | `2026` | `2027` | `2026` |
| `2026-12-31` | `THURSDAY` | `2026` | `2027` | `2026` |
| `2027-01-01` | `FRIDAY` | `2027` | `2027` | `2026` |
| `2027-01-02` | `SATURDAY` | `2027` | `2027` | `2026` |
| `2027-01-03` | `SUNDAY` | `2027` | `2027` | `2026` |
| `2027-01-04` | `MONDAY` | `2027` | `2027` | `2027` |

**可能原因（Possible Causes）**：1. 数据库中的时间本身错了；2. 时区换算出错，把时间推到了未来；

3. 格式化模式写错了。 **排查过程（Investigation）**：1. 直接查询数据库，这笔订单的 `created_at` 是 `2026-12-30 02:15:00` （UTC），完全正确，排除原因 1。2. 时区换算最多差十几个小时，不可能差出整整一年，基本排除原 因 2。3. 打印跨年前后十天的格式化结果： `yyyy` 一列全部正确； `YYYY(CHINA)` 从 12 月 28 日（周一） 开始变成了 2027；按英国规则，1 月 1 日至 3 日反而显示成 2026。问题锁定在模式字母上。 **根本原因（Root Cause）**：模式中的 `YYYY` 是基于周的年。按 `Locale.CHINA` 的规则，2027 年的第 1 周是包含 1 月 1 日（周五）的那一周，从 2026 年 12 月 28 日（周一）开始，所以这几天的“周年 份”是 2027；从 1 月 1 日起，日历年也到了 2027，两者重新一致，这就是新订单“自愈”的原因。换 成英国规则，第一周至少要有 4 天，2027 年的第 1 周要到 1 月 4 日才开始，1 月 1 日至 3 日仍属于 2026 年的最后一周：同一个 Bug 在这种规则下会表现为新年头三天显示成 2026 年，到 1 月 4 日才 “自愈”。

**修复（Fix）**：

**Java**

`static` `final` `DateTimeFormatter DISPLAY =` `         DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");    `` //  `_小写_`  yyyy `

**预防（Prevention）**：除非你真的在做“按周统计”的报表，否则永远不要用 `Y` ；SonarQube 等静态 检查工具有专门的规则（S3986）对 `YYYY` 报警，把它接入 CI（第 53 章）；为日期格式化编写单元测 试时，覆盖 12 月最后一周和 1 月第一周这样的边界日期，并用固定时钟（13.11.6 节）让测试结果与运 行测试的日期无关。

### 13.10.4 解析失败：DateTimeParseException

解析比格式化更容易出错，因为输入来自外部。下面把常见的失败情况集中跑一遍：

`ch13/ParseErrorsDemo.java` **Java** `import java.time.Instant;`

```
import java.time.LocalDate;
import java.time.LocalDateTime;
```

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

import java.time.OffsetDateTime; import java.time.format.DateTimeFormatter;

import java.time.format.DateTimeParseException; import java.time.format.ResolverStyle;

import java.util.function.Supplier;

public class ParseErrorsDemo { static final DateTimeFormatter DAY = DateTimeFormatter.ofPattern("yyyy-MM-dd"); static final DateTimeFormatter STRICT\_U = DateTimeFormatter.ofPattern("uuuu-MM-dd") .withResolverStyle(ResolverStyle.STRICT);

 static final DateTimeFormatter STRICT\_Y = DateTimeFormatter.ofPattern("yyyy-MM-dd") .withResolverStyle(ResolverStyle.STRICT);

 public static void main(String\[\] args) { tryParse("1", () -\> LocalDate.parse("2026-3-1", DAY));

 tryParse("2", () -\> LocalDateTime.parse("2026-03-01 20:00:00")); tryParse("3", () -\> LocalDateTime.parse("2026-03-01T12:00:00.000Z")); tryParse("4", () -\> LocalDate.parse("2026-02-30", DAY)); _// 默认 SMART 模式_ tryParse("5", () -\> LocalDate.parse("2026-02-30", STRICT\_U)); tryParse("6", () -\> LocalDate.parse("2026-03-01", STRICT\_Y)); tryParse("7", () -\> OffsetDateTime.parse("2026-03-01T20:00:00+08:00")); tryParse("8", () -\> Instant.parse("2026-03-01T12:00:00.000Z")); }

 static void tryParse(String no, Supplier\<Object\> parser) { try {

 System.out.println(no + ") OK " + parser.get()); } catch (DateTimeParseException e) {

 System.out.println(no + ") ERROR " + e.getMessage()); }

 } }

### 运行结果（长行已折行）：

1. ERROR Text '2026-3-1' could not be parsed at index 5
2. ERROR Text '2026-03-01 20:00:00' could not be parsed at index 10
3. ERROR Text '2026-03-01T12:00:00.000Z' could not be parsed, unparsed text found at index 23
4. OK 2026-02-28
5. ERROR Text '2026-02-30' could not be parsed: Invalid date 'FEBRUARY 30'
6. ERROR Text '2026-03-01' could not be parsed: Unable to obtain LocalDate from TemporalAccessor: {MonthOfYear=3, YearOfEra=2026, DayOfMonth=1},ISO of type java.time.format.Parsed
7. OK 2026-03-01T20:00+08:00
8. OK 2026-03-01T12:00:00Z

<div></div>

1. MM 要求两位数字， 2026-3-1 在下标 5（即 3 所在的位置）处不匹配。异常信息中的 index 从 0 开始

### 数，是定位问题最直接的线索。

2. LocalDateTime.parse(text) 只接受 ISO 格式，日期和时间之间必须是 T 而不是空格。
3. 文本末尾带了 Z ，而 LocalDateTime 无法表示偏移量，解析到下标 23 时剩下了无法处理的文本。
4. 默认的 **SMART** 解析模式把 2 月 30 日“聪明地”调整为 2 月 28 日，不报错——这往往比报错更危险，

### 用户填错的日期被悄悄改掉了。

5. 需要严格校验时，用 ResolverStyle.STRICT ，它正确地拒绝了 2 月 30 日。
6. 但 STRICT 模式下年份要写成 uuuu ： yyyy 是“纪元中的年”，严格模式要求同时知道纪元（公元或公元

### 前），缺了它就无法确定日期。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

7. 带偏移量的文本应该用 `OffsetDateTime` 解析；第 8 种带 `Z` 的文本用 `Instant` 解析，二者都能准确还原 时刻。

**调试训练** **前端传来的时间解析失败，接口返回 400** **现象（Symptom）**：运营后台“创建优惠券”的接口 `POST /api/admin/coupons` 总是返回 400，错误 码 `MALFORMED_REQUEST` 。前端同事说：“时间是按 ISO-8601 传的，没问题啊。”请求体如下：

**JSON**

```
{ "code": "D11-100", "validUntil": "2026-11-12T00:00:00+08:00" }
```

**错误信息（Error Message）**：后端日志中的关键异常信息（用 Jackson 2.21 实测，省略了位置信 息，长行已折行）：

```
Cannot deserialize value of type `java.time.LocalDateTime` from String
"2026-11-12T00:00:00+08:00": Failed to deserialize java.time.LocalDateTime:
(java.time.format.DateTimeParseException) Text '2026-11-12T00:00:00+08:00'could not be parsed, unparsed text found at index 19
```

**可能原因（Possible Causes）**：1. JSON 本身格式有误；2. 字段名与 DTO 对不上；3. 时间字符串的 格式与 Java 字段类型不匹配。

**排查过程（Investigation）**：1. 错误码是 `MALFORMED_REQUEST` 而不是 `VALIDATION_FAILED` ，说明请求 在 JSON 反序列化阶段就失败了，还没走到参数校验（第 34、35 章）。2. 异常信息点明了目标类型 `LocalDateTime` 和失败位置 index 19——正好是 `+08:00` 开始的地方，JSON 格式和字段名都没问题， 排除原因 1、2。3. 对照 ParseErrorsDemo 的第 3 种情况，确认是“带偏移量的文本被解析成 LocalDateTime”。

**根本原因（Root Cause）**：前端传的是带偏移量的 ISO-8601 时间，这本身是好的做法，含义明确；而 请求 DTO 的字段类型是 `LocalDateTime` ，它容纳不了偏移量。还有一个隐蔽之处：如果前端改用 JavaScript 的 `new Date().toISOString()` 传 `...Z` 结尾的时间，Jackson 默认的宽松模式会直接丢掉 `Z` 并解析成功——恰好与 MiniMall 的 UTC 约定吻合，但这是巧合，不是设计。 **修复（Fix）**：请求 DTO 用能表达时刻的类型接收，进入业务层时统一换算成 UTC 的 LocalDateTime：

**Java**

```
public record CreateCouponRequest(String code, OffsetDateTime validUntil) { }LocalDateTime validUntilUtc = request.validUntil()
        .withOffsetSameInstant(ZoneOffset.UTC).toLocalDateTime();   // 2026-11-11T16:00
```

**预防（Prevention）**：在接口文档（第 37 章）中写清每个时间字段的格式和时区；入参统一使用 `OffsetDateTime` 或 `Instant` ，同时兼容 `Z` 和 `+08:00` 两种写法；为“带偏移的时间”“不带偏移的时 间”“非法时间”各写一个接口测试。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 13.11 后端中的时间：时区、UTC 与数据库 MUST KNOW

### 13.11.1 几个基本概念

- **UTC（Coordinated Universal Time，协调世界时）**：全世界共同的时间基准，没有夏令时。各地时间 都表示成“UTC 加减多少”，例如北京时间是 UTC+8。
- **GMT（Greenwich Mean Time，格林尼治标准时间）**：历史上的世界时间基准，日常可以近似看作 UTC+0。但 `Europe/London` 夏季会切换到 UTC+1 的英国夏令时，所以“伦敦时间”并不等于 UTC。
- **时区（Time Zone）**：一个地区使用的时间规则，包括相对 UTC 的偏移量和夏令时规则（13.8.3 节）。
- **时间戳（Timestamp）**：距 1970-01-01T00:00:00Z 的秒数或毫秒数，与时区无关（13.8.2 节）。
- **夏令时（DST）**：部分国家和地区在夏季把时钟拨快 1 小时。切换当天会出现一天只有 23 或 25 小时、 某个本地时间不存在或出现两次的情况（13.9 节）。中国在 1986—1991 年也实行过夏令时，tzdb 仍保 留着这段历史：用 `Asia/Shanghai` 换算 1988 年 6 月 1 日零点，得到的偏移量是 +09:00。处理出生日期 这类老数据时，这个细节偶尔会冒出来。

### 13.11.2 黄金法则：存储用 UTC，展示时转换

后端处理时间的核心原则可以归纳成一句话：**系统内部只使用一个时间基准——UTC，只在“入口”和“出** **口”与用户的时区打交道**。一个时间值在 MiniMall 中的旅程如下：

**浏览器 / App** 按用户时区展示：2026-03-01 20:00（北京时间）

ISO-8601 字符串：2026-03-01T12:00:00Z 或 2026-03- **接口 JSON**

01T20:00:00+08:00

**Controller 与 DTO** 入参用 OffsetDateTime 或 Instant 接收，转换为 UTC

**Service** 从注入的 Clock（UTC）取当前时间；Duration 计算；半开区间

**Mapper 与 JDBC** LocalDateTime（约定为 UTC），URL 中 serverTimezone=UTC

**MySQL** DATETIME 列，保存 UTC 的日期时间：2026-03-01 12:00:00

**开发者思维** **为什么一定要统一成 UTC？**

设想 MiniMall 的服务器分别部署在北京和新加坡，用户遍布多个国家，数据库还要和支付平台对账。 如果每台服务器按自己的本地时间写库，同一张表里的时间就有了多个基准，任何比较、排序、统计都 可能出错，而且从数据本身完全看不出某一行是按哪个基准写入的。

UTC 的好处：没有夏令时，不会出现“不存在”或“重复”的时间；与服务器部署在哪里无关；与时间

戳、日志系统、云服务的默认设置天然一致。时区本质上是展示问题，应该推迟到离用户最近的地方再 处理。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 有一类计算必须使用用户时区：“今天”“本月”“11 月 11 日全天有效”。这些概念是按用户的日历 定义的，做法是在入口处按用户时区算出起止时刻，再换算成 UTC 去查询和比较（13.12 节）。

## 13.11.3 MySQL：DATETIME 还是 TIMESTAMP

### MySQL 有两种常用的日期时间类型，它们的时区行为完全不同（第 19 章还会从表设计的角度再讨论一 次）：

| **对比项** | **DATETIME** | **TIMESTAMP** |
| --- | --- | --- |
| 取值范围 | 1000-01-01 至 9999-12-31 | 1970-01-01 至 2038-01-19（UTC） |
| 存储空间（不含小数秒） | 5 字节 | 4 字节 |
| 时区行为 | 原样存储、原样返回，不做换算 | 写入时从会话时区换算成 UTC 存储，读取时再换回会话时区 |
| 受会话变量 time\_zone 影响 | 否 | 是 |
| DEFAULTCURRENT\_TIMESTAMP | 支持 | 支持 |

### 用一段 SQL 感受两者的差别（会话时区由 time\_zone 变量控制）。下面的结果来自 MySQL 8.4.11 的实际运 行：

**SQL**

CREATE TABLE time\_demo (dt DATETIME, ts TIMESTAMP); SET time\_zone = '+00:00'; _-- 会话时区：UTC_

INSERT INTO time\_demo VALUES ('2026-03-01 12:00:00', '2026-03-01 12:00:00'); SELECT @@session.time\_zone, dt, ts FROM time\_demo;

SET time\_zone = '+08:00'; _-- 换成东八区，再读同一行_ SELECT @@session.time\_zone, dt, ts FROM time\_demo;

### 运行结果：

+---------------------+---------------------+---------------------+ \| @@session.time\_zone \| dt \| ts \|

+---------------------+---------------------+---------------------+ \| +00:00 \| 2026-03-01 12:00:00 \| 2026-03-01 12:00:00 \|

+---------------------+---------------------+---------------------+ +---------------------+---------------------+---------------------+

\| @@session.time\_zone \| dt \| ts \| +---------------------+---------------------+---------------------+

\| +08:00 \| 2026-03-01 12:00:00 \| 2026-03-01 20:00:00 \| +---------------------+---------------------+---------------------+

### 同一行数据， dt 原样返回， ts 却随会话时区变成了 20:00:00。TIMESTAMP 的“自动换算”看起来很贴

心，实际上让读出来的值依赖于每个连接的会话设置。它还有 **2038 年问题**：内部是 32 位的秒级时间戳，最 大只能表示 2038-01-19 03:14:07（UTC）。实测在 UTC 会话中写入 '2038-01-19 03:14:07' 成功，多一秒 就被拒绝，错误码 1292： Incorrect datetime value: '2038-01-19 03:14:08' for column 'ts' at row 1 ； 而 '2099-12-31 00:00:00' 写入 DATETIME 列毫无问题。一张“有效期到 2099 年”的优惠券、一份 20 年 期的保险合同，今天就已经超出了 TIMESTAMP 的范围。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

MiniMall 的选择（与全书数据库约定一致）：**时间列一律使用** `DATETIME` **，存储 UTC 时间，由应用保证写入** **的值是 UTC**。数据库不做任何换算，看到的就是存进去的，行为简单、可预测。

还要注意由数据库自己生成的时间： `created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP` 取的是**会话** **时区**下的当前时间。第 51 章用 Docker 运行的 `mysql:8.4` 默认时区就是 UTC；如果你的 MySQL 装在系统 时区为北京时间的机器上，就要在服务器配置中设置 `default-time-zone='+00:00'` ，否则数据库生成的 `created_at` 与应用写入的 `paid_at` 会相差 8 小时。可以用下面的语句检查（第 20 章）：

**SQL**

```
SELECT @@global.time_zone, @@session.time_zone, @@system_time_zone,       NOW(), UTC_TIMESTAMP();
```

`NOW()` 与 `UTC_TIMESTAMP()` 相同，说明会话时区是 UTC；相差 8 小时，就说明 `DEFAULT CURRENT_TIMESTAMP` 写入的是北京时间（13.11.4 节的实验会直接看到这一点）。同样的道理，手写 SQL 需要“当前时间”时 （例如取消订单时写 `cancelled_at` ），用 `UTC_TIMESTAMP()` 而不是 `NOW()` ：前者总是返回 UTC，不受会话 时区影响（第 20 章 20.11.2 节沿用这条约定）。

配置时区时优先使用偏移量写法 `'+00:00'` 。MySQL 要先导入时区表，才认识 `'UTC'` 、 `'Asia/Shanghai'` 这 样的名字；在没有导入时区表的实例上（例如本书验证用的 Windows 版 MySQL 8.4）， `SET time_zone =` `'UTC'` 会直接报错，错误码 1298： `Unknown or incorrect time zone: 'UTC'` 。

### 13.11.4 JDBC 的 serverTimezone 与实体类型的取舍

MiniMall 的 JDBC URL（第 25、30 章会用到）：

**YAML**

```
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/minimall?serverTimezone=UTC&characterEncoding=utf8
```

`serverTimezone` 告诉 MySQL 驱动（Connector/J）：在“表示时刻的 Java 类型”与数据库中的日期时间值 之间换算时，以 UTC 作为这条连接的时区。从 8.0.23 版起，它是新参数 `connectionTimeZone` 的别名。要理 解它，先区分两类 Java 类型：

- **LocalDateTime、LocalDate**：本身没有时区，驱动按原样写入、按原样读出，不做换算。MiniMall 的 实体用的就是它，所以“写进去是 UTC、读出来还是 UTC”完全由应用保证。
- **Instant、OffsetDateTime、java.sql.Timestamp**：表示时刻，驱动必须先把它换算成某个时区的“年 月日时分秒”，才能存进 `DATETIME` ，用的就是连接时区。

下面的程序把同一组值用四种连接配置写入数据库，再读出数据库里实际存储的内容。它用到第 25 章才讲的 JDBC，现在只需要看懂注释和输出。程序会在库中创建（并覆盖）一张演示表 `tz_demo` ，实验结束后可以执 行 `DROP TABLE tz_demo` 删除它。

`ch13/JdbcTimeZoneDemo.java` **Java** `import java.sql.*;`

`import java.time.*;` ` /**  `_观察_`  MySQL  `_驱动的时区参数（_` JDBC  `_在第_`  25  `_章详细讲解，这里先看现象）_`  */ `

```
public class JdbcTimeZoneDemo {
    public static void main(String[] args) throws SQLException {
        String base = args.length > 0 ? args[0] : "jdbc:mysql://localhost:3306/minimall"
```

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 + "?user=minimall&password=minimall123"; try (Connection c = DriverManager.getConnection(base);

 Statement st = c.createStatement()) { st.execute("DROP TABLE IF EXISTS tz\_demo");

 st.execute("CREATE TABLE tz\_demo (id INT AUTO\_INCREMENT PRIMARY KEY," + " dt DATETIME, created\_at DATETIME DEFAULT CURRENT\_TIMESTAMP)"); }

 System.out.println("JVM 默认时区：" + ZoneId.systemDefault()); String\[\] params = {"", "&serverTimezone=UTC", "&connectionTimeZone=%2B08:00", "&connectionTimeZone=%2B08:00&forceConnectionTimeZoneToSession=true"}; for (String p : params) {

 try (Connection c = DriverManager.getConnection(base + p); Statement st = c.createStatement()) {

 _// 把本会话的 NOW() 固定为 2026-03-01T12:00:00Z，让结果可复现_ st.execute("SET TIMESTAMP = 1772366400");

 st.execute("DELETE FROM tz\_demo"); String insert = "INSERT INTO tz\_demo (dt) VALUES (?), (?)"; try (PreparedStatement ps = c.prepareStatement(insert)) { ps.setObject(1, LocalDateTime.of(2026, 3, 1, 12, 0)); _// 本地时间_ ps.setObject(2, Instant.parse("2026-03-01T12:00:00Z")); _// 时刻_ ps.executeUpdate();

 } ResultSet rs = st.executeQuery("SELECT @@session.time\_zone, TIME(dt)," + " TIME(created\_at) FROM tz\_demo ORDER BY id"); rs.next();

 String zone = rs.getString(1), local = rs.getString(2); String dbNow = rs.getString(3);

 rs.next(); System.out.printf("%s%n 会话时区 %s \| LocalDateTime 存为 %s \| Instant 存为 %s" + " \| 默认值 %s%n", p.isEmpty() ? "（不配置）" : p.substring(1), zone, local, rs.getString(2), dbNow);

 } }

 } }

### 运行时需要把 MySQL 驱动的 jar 放进类路径。本书在 MySQL 8.4.11 与 Connector/J 9.7.0（Spring Boot

### 3.5.16 管理的版本）上运行，用 -Duser.timezone=Asia/Shanghai 模拟国内的服务器，并通过参数传入了验 证环境的连接地址；不传参数时，程序连接第 20 章搭建的本地 minimall 库：

**Shell**

java -Duser.timezone=Asia/Shanghai -cp mysql-connector-j-9.7.0.jar JdbcTimeZoneDemo.java

### 运行结果：

JVM 默认时区：Asia/Shanghai （不配置）

 会话时区 +00:00 \| LocalDateTime 存为 12:00:00 \| Instant 存为 20:00:00 \| 默认值 12:00:00 serverTimezone=UTC

 会话时区 +00:00 \| LocalDateTime 存为 12:00:00 \| Instant 存为 12:00:00 \| 默认值 12:00:00 connectionTimeZone=%2B08:00

 会话时区 +00:00 \| LocalDateTime 存为 12:00:00 \| Instant 存为 20:00:00 \| 默认值 12:00:00 connectionTimeZone=%2B08:00&forceConnectionTimeZoneToSession=true

 会话时区 +08:00 \| LocalDateTime 存为 12:00:00 \| Instant 存为 20:00:00 \| 默认值 20:00:00

### （这台 MySQL 的全局时区配置为 +00:00 ，所以会话时区默认是 UTC；“默认值”一列是 DEFAULT CURRENT\_TIMESTAMP 生成的时间。）逐行解读：

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

1. **LocalDateTime 在四种配置下都存为 12:00:00**：驱动从不换算它，这正是 MiniMall 选择它的原因之 一。
2. **不配置时，Instant 存成了 20:00:00**：驱动默认按 JVM 默认时区（这里是北京时间）换算。把 JVM 时 区换成 UTC 再运行，同一行存下来的就是 12:00:00——同一份代码，存储结果取决于部署在哪台机器 上。更早的驱动在不配置时还会去解析服务器报告的时区名，于是有了 13.8.3 节的 `CST` 事故。
3. `serverTimezone=UTC` **让 Instant 也存为 12:00:00**，与机器的时区设置无关。实测把它换成 `connectionTimeZone=UTC` ，结果完全相同（二者是别名）。
4. **连接时区不会改变会话时区**：第三组把连接时区设为 +08:00，Instant 按 +08:00 存成 20:00:00，但会话 时区仍是 +00:00，数据库生成的默认值也仍是 12:00:00。也就是说， `serverTimezone=UTC` 本身**不会**修改 MySQL 会话的 `time_zone` ， `DEFAULT CURRENT_TIMESTAMP` 是不是 UTC，取决于上一节的服务器设置。
5. `forceConnectionTimeZoneToSession=true` **才会修改会话时区**：第四组的会话时区变成 +08:00，数据库生 成的默认值随之变成 20:00:00。在 MiniMall 中，可以用它让会话时区与 `serverTimezone=UTC` 保持一 致，作为服务器设置之外的补充手段。

读取方向同样如此：不配置时，用 `getTimestamp()` 把 `DATETIME` 中的 `2026-03-01 12:00:00` 读成时刻，实 测得到 `2026-03-01T04:00:00Z` ，又差了 8 小时。还有一个小坑：URL 中的 + 会被解码成空格，所以偏移量 要写成 `%2B08:00` ；直接写 `+08:00` ，连接会失败，异常的根因是 `Invalid ID for region-based ZoneId,` `invalid format: 08:00` 。

**开发者思维** **实体时间字段用 LocalDateTime、Instant 还是 OffsetDateTime？** 三种方案都有成熟的团队在用，本书选择第一种：

| **方案** | **优点** | **代价** |
| --- | --- | --- |
| `LocalDateTime` + 约定 UTC（本书） | 与 `DATETIME` 一一对应，驱动不做换算，数据库里看到的就是 Java 里的值；可以直接按天、按月计算 | 类型不带时区，“它是 UTC”只靠团队约定；最大的风险是有人写了无参的 `now()` |
| `Instant` | 类型本身就是“时刻”，不会被误解成某地的时间 | 不能直接按月、按天做日历计算；JDBC 4.2 规范没有规定Instant 的映射，依赖驱动与 MyBatis 的类型处理器；存进`DATETIME` 的值取决于连接时区配置（见上面的实验） |
| `OffsetDateTime` | 自带偏移量，接口输出自带时区信息 | MySQL 没有“带时区的时间”列类型，偏移量不会被存下来，读回时由驱动按连接时区重建 |

选择 LocalDateTime，就必须守住两条纪律：**写入前一定是 UTC**（用注入的 UTC Clock 取当前时间，

13.11.6 节）；**对外输出时让调用方知道它是 UTC**（下一节）。如果团队无法保证这两点，选择 Instant 会更安全。

### 13.11.5 JSON 与 ISO-8601：Jackson 怎样输出时间

接口中的时间一律使用 **ISO-8601** 格式的字符串：年月日用 - 连接，日期和时间之间用 `T` ，末尾用 `Z` 或 `+08:00` 表示偏移量。它能被所有主流语言直接解析，按字符串排序就是时间顺序，也不会出现 “03/01/2026 是 3 月 1 日还是 1 月 3 日”的歧义。

Spring Boot 用 Jackson 在对象与 JSON 之间转换（第 26、31 章）。Spring Boot 的默认配置注册了 java.time 支持模块，并关闭了“把日期、时长写成数字”的选项。用 Jackson 2.21 实测，各类型的默认输

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

出如下：

| **Java 类型** | **Spring Boot 默认输出** | **说明** |
| --- | --- | --- |
| `LocalDateTime` | `"2026-11-01T11:12:15"` | 不带偏移量，需要文档约定时区 |
| `Instant` | `"2026-03-01T12:05:09Z"` | 带 `Z` ，含义无歧义 |
| `OffsetDateTime` | `"2026-03-01T20:05:09+08:00"` | 带偏移量 |
| `Duration` | `"PT30M"` | ISO-8601 时长格式 |

如果直接 `new ObjectMapper()` 、不注册任何模块，序列化这些类型会报错，信息以 `Java 8 date/time type` `... not supported by default` 为主体；只注册模块而保持 Jackson 自己的默认值，LocalDateTime 会被写 成数组 `[2026,11,1,11,12,15]` ，Instant 会被写成 `1772366709.000000000` 这样的数字。一些老项目接口中那 些奇怪的时间格式，往往就是这么来的。

MiniMall 的 `ErrorResponse.timestamp` 是 `Instant` ，所以输出 `"2026-03-01T08:30:00Z"` ；订单的 `createdAt` 是 LocalDateTime，输出 `"2026-11-01T11:12:15"` （第 1 章 1.4 节），不带 `Z` ，所以接口文档必 须写明“所有时间字段均为 UTC”。如果希望 JSON 自己说明时区，可以在组装响应 DTO 时把 UTC 的 LocalDateTime 转成 Instant： `createdAt.toInstant(ZoneOffset.UTC)` 输出就是 `"2026-11-` `01T11:12:15Z"` 。具体格式、 `spring.jackson.*` 配置与 `@JsonFormat` 的用法在第 31 章展开。

**版本说明** **Spring Boot 4 与 Jackson 3** Spring Boot 4 默认使用 Jackson 3。本章表格中的输出，以及 13.5.2 节和本节“直接 `new` `ObjectMapper()` 会报错”的说法，都基于 Spring Boot 3.5 所用的 Jackson 2.x。Jackson 3 已经内置 了 java.time 与 Optional 的支持：用 Jackson 3.1.7 实测，直接 `new ObjectMapper()` 就能把 LocalDateTime、Instant、Duration 写成 ISO-8601 字符串，空 Optional 写成 `null` ，不再报错。其 余差异在第 31 章与附录 D 中集中说明。

### 13.11.6 用 Clock 代替 now()：可测试的时间

无参的 `LocalDateTime.now()` 有两个隐藏的问题：

1. **依赖 JVM 默认时区**：它等价于 `LocalDateTime.now(Clock.systemDefaultZone())` 。同一份代码部署到时 区设置不同的服务器上，会得到相差若干小时的结果。
2. **无法测试**：“30 分钟后超时”这样的逻辑，测试时总不能真的等 30 分钟；跨年、月末、夏令时这些边 界，更不可能等到那一天再测。

java.time 的解决方案是 **Clock（时钟）**：把“现在是什么时候”抽象成一个对象，通过构造器注入（第 28 章）。生产环境注入 `Clock.systemUTC()` ，测试时注入一个固定或偏移的时钟：

| **写法** | **含义** |
| --- | --- |
| `Clock.systemUTC()` | 真实的当前时间，时区为 UTC（生产环境） |
| `Clock.fixed(instant, zone)` | 永远停在某一刻（测试） |
| `Clock.offset(base, Duration.ofMinutes(30))` | 在另一个时钟的基础上快进 30 分钟（测试“30 分钟后”） |
| `LocalDateTime.now(clock)` 、 `Instant.now(clock)` | 从指定的时钟取当前时间 |

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 在 Spring Boot 中，只需要声明一个 Clock Bean，所有需要“当前时间”的 Service 都通过构造器拿到它：

**src/main/java/com/example/minimall/config/TimeConfig.java** **Java**

@Configuration public class TimeConfig {

 @Bean public Clock clock() {

 return Clock.systemUTC(); _// 全系统统一的时间来源，时区为 UTC_ }

}

**Java**

public OrderService(OrderMapper orderMapper, Clock clock) { _// 构造器注入_ this.orderMapper = orderMapper;

 this.clock = clock; }

_// 业务代码中：LocalDateTime now = LocalDateTime.now(clock); 一定是 UTC_

### 第 48 章会用 Clock.fixed 为订单超时逻辑写出稳定的单元测试，13.12 节和本章迷你项目已经在用这种写

### 法。

### 调试训练 新扩容的服务器上，订单刚下就被取消

### 现象（Symptom）：促销前，运维新扩容了一台服务器。当天开始陆续有用户投诉：刚下单还没来得 及付款，订单就显示“已取消（支付超时）”。奇怪的是，并不是所有订单都这样，而且旧服务器上的 日志一切正常。

### 错误信息（Error Message）：没有异常。超时取消任务每分钟扫描一次待支付订单，用下面的程序复

### 现它的判断逻辑。为了结果可复现，程序把“此刻”固定在 UTC 12:05，但时区仍取 JVM 默认时区， 因此与直接调用 LocalDateTime.now() 的行为一致：

**ch13/OrderTimeoutJob.java** **Java**

import java.time.Clock; import java.time.Instant;

import java.time.LocalDateTime; import java.time.ZoneId;

public class OrderTimeoutJob { public static void main(String\[\] args) {

 _// 订单 created\_at 由 MySQL 的 DEFAULT CURRENT\_TIMESTAMP 生成，会话时区是 UTC_ LocalDateTime createdAt = LocalDateTime.of(2026, 3, 1, 12, 0, 0);

 _// 定时任务在下单 5 分钟后运行。为了结果可复现，把“此刻”固定住；_ _// 时区仍取 JVM 默认时区，所以 now(clock) 的行为与 LocalDateTime.now() 一致_ Instant jobTime = Instant.parse("2026-03-01T12:05:00Z");

 Clock clock = Clock.fixed(jobTime, ZoneId.systemDefault()); LocalDateTime now = LocalDateTime.now(clock);

 LocalDateTime deadline = now.minusMinutes(30); _// 30 分钟前下的单算超时_

 System.out.println("JVM 默认时区 = " + ZoneId.systemDefault()); System.out.println("now = " + now + "，deadline = " + deadline);

 System.out.println(createdAt.isBefore(deadline) ? "订单 " + createdAt + " 已超时，执行取消"

 : "订单 " + createdAt + " 未超时，保留"); }

}

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

分别模拟旧服务器（UTC）和新服务器（北京时间）运行：

**Shell**

```
javac -encoding UTF-8 OrderTimeoutJob.javajava -Duser.timezone=UTC OrderTimeoutJob
java -Duser.timezone=Asia/Shanghai OrderTimeoutJob
```

` JVM  `默认时区`  = UTC ` `now = 2026-03-01T12:05`，`deadline = 2026-03-01T11:35`

订单`  2026-03-01T12:00  `未超时，保留 ` JVM  `默认时区`  = Asia/Shanghai `

`now = 2026-03-01T20:05`，`deadline = 2026-03-01T19:35` 订单`  2026-03-01T12:00  `已超时，执行取消

**可能原因（Possible Causes）**：1. 超时时长的配置被改小了；2. 定时任务在多台机器上重复执行；3. 新服务器的时间或时区与旧服务器不一致。

**排查过程（Investigation）**：1. 检查配置，所有机器的超时时长都是 30 分钟，排除原因 1。2. 按订单 号搜索日志，发现被错误取消的订单全部是由新服务器上的任务取消的，问题与机器有关；重复执行只 会多取消一次，不会提前取消，排除原因 2。3. 登录新服务器执行 `date` 并查看 Java 进程的启动参数， 发现运维为了让日志显示北京时间，把系统时区改成了 `Asia/Shanghai` ，JVM 默认时区随之改变。4. 对 照上面的输出：同一时刻，新服务器上的 `LocalDateTime.now()` 比 UTC 快了 8 小时， `deadline` 变成 19:35，而数据库中订单的 `created_at` （UTC）都不晚于此刻的 12:05，连刚刚创建的订单也“早于” 它。

**根本原因（Root Cause）**：数据库中的 `created_at` 是 UTC，代码中无参的 `LocalDateTime.now()` 取 到的却是 JVM 默认时区的本地时间，两个不同基准的时间被直接比较。旧服务器恰好运行在 UTC 时 区，所以这个隐患一直没有暴露。

**修复（Fix）**：

**Java**

`private` ` final Clock clock;                         `` //  `_由_`  Spring  `_注入_`  Clock.systemUTC() ` ` LocalDateTime now = LocalDateTime.now(clock);      `` //  `_不再依赖服务器的时区设置_

```
LocalDateTime deadline = now.minusMinutes(30);
```

**预防（Prevention）**：代码中禁止使用无参的 `now()` （写进 Code Review 清单和静态检查规则），一 律通过注入的 Clock 获取时间；JVM 启动参数统一加 `-Duser.timezone=UTC` 、容器统一设置时区（第 51、52 章），作为第二道防线；日志需要显示北京时间时，在日志格式中单独指定时区（第 36 章）， 而不是修改服务器时区。

### 13.12 后端实战：订单超时、优惠券有效期与“今天的订单” MUST KNOW

### 13.12.1 需求与设计

MiniMall 有三个与时间密切相关的需求：

1. **订单支付超时**：下单后 30 分钟内未支付，订单自动取消；支付页显示剩余支付时间。
2. **优惠券有效期**：“双十一”优惠券在北京时间 11 月 11 日全天有效。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

3. **今天的订单**：“我的订单”页面提供“今天”筛选，按用户所在时区的“今天”查询。

### 把前面各节的结论落到设计上：

- 所有“现在”都来自注入的 Clock ；内部统一使用 UTC 的 LocalDateTime ，与实体字段保持一致。
- 所有时间范围都用**半开区间（Half-open Interval）** \[start, end) ：包含起点，不包含终点。
- 用户时区只用于两件事：定义“哪一天”，以及最终展示。

### 在第 8 章的订单状态流转中，超时取消是 PENDING\_PAYMENT → CANCELLED 这条路径：

### 下单，记录 createdAt（UTC）

### PENDING\_PAYMENT

### 截止时刻之前支付成功 到达截止时刻仍未支付

### PAID CANCELLED

| 其中“截止时刻”（deadline）= createdAt |  + 30 分钟。 |  |
| --- | --- | --- |
| **13.12.2 完整代码与运行结果** | **13.12.2 完整代码与运行结果** | **13.12.2 完整代码与运行结果** |
| **ch13/MiniMallTimeRules.java** |  | **Java** |

| import |  java.time.\*; |  |  |
| --- | --- | --- | ---: |
| import java.time.format.DateTimeFormatter; |  |  |  |
| public class |  | MiniMallTimeRules { |  |
| static | final | Duration PAY\_TIMEOUT = Duration.ofMinutes( | 30); |
| static | final | DateTimeFormatter |  DISPLAY = |

 DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

 _/\*\* 左闭右开的时间范围 \[start, end)，两端都是 UTC 的 LocalDateTime \*/_ record TimeRange(LocalDateTime start, LocalDateTime end) {

 boolean contains(LocalDateTime t) { return !t.isBefore(start) && t.isBefore(end);

 }

 @Override public String toString() {

 return "\[" + start + ", " + end + ")"; }

 }

 record Coupon(String code, TimeRange validPeriod) { }

 enum CouponState { NOT\_STARTED, VALID, EXPIRED }

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 private final Clock clock; _// 所有“现在”都从这里取得_

 MiniMallTimeRules(Clock clock) { this.clock = clock;

 }

 LocalDateTime nowUtc() { return LocalDateTime.ofInstant(clock.instant(), ZoneOffset.UTC); }

 _// ===== 1. 订单 30 分钟支付超时 =====_ LocalDateTime payDeadline(LocalDateTime createdAt) { return createdAt.plus(PAY\_TIMEOUT);

 }

 boolean isPayExpired(LocalDateTime createdAt) { _// 到达截止时刻即超时_ return !nowUtc().isBefore(payDeadline(createdAt)); }

 Duration remainingPayTime(LocalDateTime createdAt) { Duration left = Duration.between(nowUtc(), payDeadline(createdAt)); return left.isNegative() ? Duration.ZERO : left; _// 不给前端返回负数_ }

 _// ===== 2. 优惠券有效期 =====_ CouponState check(Coupon coupon) {

 LocalDateTime now = nowUtc(); TimeRange period = coupon.validPeriod();

 if (now.isBefore(period.start())) { return CouponState.NOT\_STARTED;

 } return now.isBefore(period.end()) ? CouponState.VALID : CouponState.EXPIRED; }

 _// ===== 3. 用户时区里的“某一天”，换算成 UTC 的半开区间 =====_ static TimeRange dayRange(LocalDate day, ZoneId zone) { return new TimeRange(toUtc(day.atStartOfDay(zone)), toUtc(day.plusDays(1).atStartOfDay(zone))); }

 TimeRange today(ZoneId userZone) { return dayRange(LocalDate.now(clock.withZone(userZone)), userZone); }

 static LocalDateTime toUtc(ZonedDateTime zdt) { return zdt.withZoneSameInstant(ZoneOffset.UTC).toLocalDateTime(); }

 static String display(LocalDateTime utc, ZoneId zone) { _// 展示时才转换时区_ return utc.atOffset(ZoneOffset.UTC).atZoneSameInstant(zone).format(DISPLAY); }

 static MiniMallTimeRules at(String instant) { _// 固定时钟，结果可复现_ return new MiniMallTimeRules(Clock.fixed(Instant.parse(instant), ZoneOffset.UTC)); }

 public static void main(String\[\] args) { ZoneId shanghai = ZoneId.of("Asia/Shanghai");

 System.out.println("== 1. 订单 30 分钟支付超时 ==");

| Java 后端开发完整自学教材 · 第一卷（下） |  |  | 第 13 章 Optional 与日期时间 API |
| --- | ---: | ---: | --- |
| LocalDateTime createdAt = LocalDateTime.of(2026,  | 11,  | 10, 16, 5,  | 30); _// UTC_ |
| for (String now : new String\[\]{"2026-11-10T16:20:00Z" |  | , |  |

 "2026-11-10T16:35:29Z", "2026-11-10T16:35:30Z"}) { MiniMallTimeRules rules = at(now);

 Duration left = rules.remainingPayTime(createdAt); System.out.printf("now=%s 剩余 %02d:%02d 超时=%s%n", now, left.toMinutes(), left.toSecondsPart(), rules.isPayExpired(createdAt)); }

 System.out.println("== 2. 优惠券：北京时间 11 月 11 日全天有效 =="); TimeRange double11 = dayRange(LocalDate.of(2026, 11, 11), shanghai); Coupon coupon = new Coupon("D11-100", double11); System.out.println("有效期（UTC）" + coupon.validPeriod()); for (String now : new String\[\]{"2026-11-10T15:59:59Z", "2026-11-10T16:00:00Z", "2026-11-11T15:59:59Z", "2026-11-11T16:00:00Z"}) { MiniMallTimeRules rules = at(now);

 System.out.println("北京时间 " + display(rules.nowUtc(), shanghai) + " -\> " + rules.check(coupon));

 }

 System.out.println("== 3. 北京时间的“今天的订单” =="); MiniMallTimeRules rules = at("2026-11-10T16:20:00Z"); TimeRange today = rules.today(shanghai);

 System.out.println("现在 UTC " + rules.nowUtc() + "，北京时间 " + display(rules.nowUtc(), shanghai)); System.out.println("今天（UTC）" + today);

 System.out.println("SQL: WHERE user\_id = ? AND created\_at \>= '" + today.start().format(DISPLAY) + "'"); System.out.println(" AND created\_at \< '"

 + today.end().format(DISPLAY) + "'"); System.out.println("16:05:30 属于今天？" + today.contains(createdAt) + "，区间终点属于今天？" + today.contains(today.end())); }

}

### 运行结果：

== 1. 订单 30 分钟支付超时 == now=2026-11-10T16:20:00Z 剩余 15:30 超时=false

now=2026-11-10T16:35:29Z 剩余 00:01 超时=false now=2026-11-10T16:35:30Z 剩余 00:00 超时=true

== 2. 优惠券：北京时间 11 月 11 日全天有效 == 有效期（UTC）\[2026-11-10T16:00, 2026-11-11T16:00)

北京时间 2026-11-10 23:59:59 -\> NOT\_STARTED 北京时间 2026-11-11 00:00:00 -\> VALID

北京时间 2026-11-11 23:59:59 -\> VALID 北京时间 2026-11-12 00:00:00 -\> EXPIRED

== 3. 北京时间的“今天的订单” == 现在 UTC 2026-11-10T16:20，北京时间 2026-11-11 00:20:00 今天（UTC）\[2026-11-10T16:00, 2026-11-11T16:00)

SQL: WHERE user\_id = ? AND created\_at \>= '2026-11-10 16:00:00' AND created\_at \< '2026-11-11 16:00:00'

16:05:30 属于今天？true，区间终点属于今天？false

### main 方法用 Clock.fixed 把“现在”分别固定在各个边界时刻，所以每次运行的结果都完全相同。这正是 注入 Clock 的价值：生产环境注入 Clock.systemUTC() ，同一套代码在演示和测试中可以随意“穿越”到任 何时刻。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 13.12.3 订单超时：边界由谁说了算

- ` payDeadline = createdAt + 30  `分钟 。**到达**截止时刻即超时： `!now.isBefore(deadline)` ，也就是 `now` `>= deadline` 。输出中，16:35:29 还剩 1 秒、未超时；16:35:30 剩余 0、已超时。边界必须在代码中明 确，并且前端倒计时、支付接口、取消任务三处使用同一条规则，否则会出现“倒计时还剩 1 秒，支付却 提示订单已关闭”的体验问题。
- `remainingPayTime` 不返回负数：超时之后返回 0，前端显示“已超时”，而不是“剩余 -3 分钟”。
- 时间计算只是第一步，“到点自动取消”还需要有人在 30 分钟后触发：可以用定时任务扫描（第 57 章），也可以用 RabbitMQ 的延迟消息（第 47 章）。无论哪种方式，**取消前都要再次检查状态**，支付回 调也要检查——用户可能恰好在第 29 分 59 秒付了款。最终由数据库的条件更新兜底，保证两者只有一 个能成功： `UPDATE orders SET status = 'CANCELLED', cancelled_at = ? WHERE id = ? AND status =` `'PENDING_PAYMENT'` （第 23、57 章）。

### 13.12.4 优惠券有效期：按用户时区定义“一天”

“北京时间 11 月 11 日全天有效”换算成 UTC 是 `[2026-11-10T16:00, 2026-11-11T16:00)` ，起点落在 UTC 的 11 月 10 日。这一点常常让人困惑：“11 月 11 日的券”在数据库里存的开始时间是 11 月 10 日。道理 其实很简单：北京的 11 月 11 日零点，伦敦还是 11 月 10 日下午 4 点。

- `day.atStartOfDay(zone)` 求“某地某一天的开始时刻”， `day.plusDays(1).atStartOfDay(zone)` 就是这 一天的结束（不包含）。它直接表达了“这一天在该时区从什么时候开始”：个别地区在夏令时切换日没 有 00:00 这个时刻，一天从 01:00 开始，它也会给出正确的结果。也正因为每一天的起点都按当地规则计 算，“一天”的长度不一定是 24 小时（迷你项目中会看到纽约的某一天只有 23 小时），所以不要用 “起点 + 24 小时”去求终点。
- 输出中的四个边界：23:59:59 未开始，00:00:00 生效，最后一秒 23:59:59 仍有效，次日 00:00:00 失 效。用半开区间， `end` 恰好就是“下一天的开始”，根本不需要写 `23:59:59` 这样的数字。

### 13.12.5 “今天的订单”：半开区间与 SQL

把“北京时间的今天”画在时间轴上（Beijing 一行是北京时间，UTC 一行是同一时刻的 UTC 时间）：

```
Beijing   2026-11-11 00:00                  2026-11-12 00:00          |<------ Nov 11 (Beijing) ------->|
UTC       2026-11-10 16:00                  2026-11-11 16:00          [start                         end)
          (included)               (excluded)
```

查询写成 `created_at >= start AND created_at < end` 。为什么不用下面两种常见写法？

1. `created_at BETWEEN '2026-11-10 16:00:00' AND '2026-11-11 15:59:59'` ： `BETWEEN` 两端都包含。只要 列带有小数秒（如 `DATETIME(3)` ）， `15:59:59.500` 下的订单就被漏掉了（练习 13-15）；而把终点写成 `16:00:00` ，又会把下一天零点整的订单也算进来。
2. `DATE(created_at) = '2026-11-11'` ：一是 `DATE()` 取的是 UTC 日期，不是用户的日期，结果整体偏移 8 小时；二是对列使用函数后，MySQL 无法利用 `created_at` 上的索引（第 22 章）。

半开区间同时避开了这两个坑：边界精确，不受小数秒精度影响；条件是对列本身的范围比较，有机会走索引 （第 22 章讲解联合索引与范围查询）。另一个好处是相邻区间首尾相接、不重叠也不遗漏：“今天”的 `end` 就是“明天”的 `start` ，按天汇总报表时每一笔订单恰好被统计一次。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

**通俗理解** **营业时间“9:00—21:00”**

商场写着“营业时间 9:00—21:00”，意思是 9:00 整可以进门，21:00 整就关门了：包含开始，不包含

结束。如果把它理解成“21:00 还能进”，那么相邻的夜场“21:00—24:00”就和它重叠了一分钟。

回到准确的定义：半开区间 `[start, end)` 满足 `start <= t < end` 。一组首尾相接的半开区间能把时间 线不重不漏地切开，这正是“按天、按小时统计”需要的性质。

**警告** **不要用 LocalTime.MAX 或 23:59:59 表示“一天的结束”**

`date.atTime(LocalTime.MAX)` 得到 `23:59:59.999999999` 。MySQL 把小数秒存进精度更低的列时，默认

会**四舍五入**，而且不产生任何警告；只有开启 `TIME_TRUNCATE_FRACTIONAL` SQL 模式后才改为直接截 断。在 MySQL 8.4.11 中实测：

| **写入的值** | **存入** `DATETIME` | **存入** `DATETIME(3)` |
| --- | --- | --- |
| `2026-03-01 23:59:59.4` | `2026-03-01 23:59:59` | `2026-03-01 23:59:59.400` |
| `2026-03-01 23:59:59.5` | `2026-03-02 00:00:00` | `2026-03-01 23:59:59.500` |
| `2026-03-01 23:59:59.999999` | `2026-03-02 00:00:00` | `2026-03-02 00:00:00.000` |

通过 JDBC（Connector/J 9.7.0）把 `LocalDate.of(2026, 11, 11).atTime(LocalTime.MAX)` 作为“优惠 券截止时间”写入， `DATETIME` 列里存下的是 `2026-11-12 00:00:00` ，连 `DATETIME(3)` 列也是 `2026-11-` `12 00:00:00.000` ——优惠券的有效期凭空多出一整天。而写成 `23:59:59` 又会漏掉最后那一秒之内的数 据。表示“截止”时，一律存储“下一个起点”，并用 \< 比较。

**最佳实践** **后端时间处理清单**

1. **一个基准**：存储、计算、日志统一使用 UTC；MiniMall 的实体字段为 `LocalDateTime` ，语义为

UTC，数据库列为 `DATETIME` 。

2. **一个入口**：当前时间只从注入的 `Clock` （ `Clock.systemUTC()` ）获取，禁止无参的 `now()` 。
3. **一种格式**：接口使用 ISO-8601；入参用 `OffsetDateTime` 或 `Instant` 接收后转成 UTC；文档写明 时区。
4. **一种区间**：时间范围一律左闭右开 `[start, end)` ，SQL 写 `>= start AND < end` 。
5. **用户时区只在边缘**：只在定义“今天”“本月”“某天全天”，以及最终展示时使用。
6. **配置兜底**：JDBC URL 带 `serverTimezone=UTC` ，MySQL、JVM、容器的时区统一为 UTC（第 51、 52 章）。
7. **测试边界**：用固定时钟测试截止时刻、跨天、跨月、跨年和夏令时切换日。

### 13.13 本章练习

### 一、概念题

**练习 13-1**　判断下面的设计是否合理，并说明理由：（1） `Optional<User> findByEmail(String email)` ； （2）实体类 `User` 中的字段 `private Optional<String> phone;` ；（3） `List<Product>`

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### search(Optional\<String\> keyword) ；（4） Optional\<List\<Order\>\> findOrdersByUserId(Long userId) ； （5）返回 Optional\<Coupon\> 的方法在参数为空时 return null; ；（6） OptionalDouble averageRating(Long productId) 。

### 练习 13-2　为下列场景选择最合适的类型（LocalDate、LocalTime、LocalDateTime、Instant、

ZonedDateTime、OffsetDateTime、Duration、Period），并说明理由：（1）用户生日；（2）MiniMall 订单实体的 createdAt ；（3）门店每天 10:00 开门；（4）“30 分钟内未支付自动取消”中的 30 分钟； （5） ErrorResponse 的 timestamp ；（6）会员“有效期 1 个月”；（7）一场跨国直播“纽约时间 2026 年 3 月 8 日 20:00 开始”，需要算出各地观众的开播时间。

### 练习 13-3　为什么 Instant 不支持 plus(1, ChronoUnit.MONTHS) ，而 ZonedDateTime 支持？“加 1 天” 与“加 24 小时”在什么情况下结果不同？举一个具体的例子。

### 练习 13-4　MiniMall 为什么选择 DATETIME 而不是 TIMESTAMP ？JDBC URL 中的 serverTimezone=UTC 解 决了什么问题？只配置了它，能否保证 DEFAULT CURRENT\_TIMESTAMP 生成的是 UTC 时间？

## 二、代码阅读题

### 练习 13-5　写出下面程序的输出，重点解释每一行末尾的 calls 值。

**ch13/OrElseQuiz.java** **Java**

import java.util.Optional;

public class OrElseQuiz { static int calls = 0;

 static String defaultName() { calls++;

 return "默认商品"; }

 public static void main(String\[\] args) { Optional\<String\> found = Optional.of("机械键盘");

 Optional\<String\> missing = Optional.empty(); System.out.println(found.orElse(defaultName()) + " " + calls);

 System.out.println(found.orElseGet(() -\> defaultName()) + " " + calls); System.out.println(missing.orElseGet(OrElseQuiz::defaultName) + " " + calls); System.out.println(missing.map(String::length).orElse(-1));

 System.out.println(found.filter(s -\> s.startsWith("鼠标")).isPresent()); }

}

### 练习 13-6　写出下面程序的输出，并解释 C003 的折扣为什么是 0。

**ch13/CouponChainQuiz.java** **Java**

| import |  java.util.List; |
| --- | --- |
| import |  java.util.Optional; |
| public class | CouponChainQuiz { |
| record | Coupon(String code, Integer discount) { } |
| record | Order(String orderNo, Coupon coupon) { |

 Optional\<Coupon\> findCoupon() { return Optional.ofNullable(coupon);

 }

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 }

 public static void main(String\[\] args) { Order a = new Order("A001", new Coupon("NEW10", 10)); Order b = new Order("B002", null);

 Order c = new Order("C003", new Coupon("ZERO", null)); for (Order o : List.of(a, b, c)) {

 int discount = o.findCoupon().map(Coupon::discount).orElse(0); String code = o.findCoupon().map(Coupon::code).orElse("无"); System.out.println(o.orderNo() + " " + code + " " + discount); }

 System.out.println(Optional.of(a).map(Order::findCoupon)); System.out.println(Optional.of(a).flatMap(Order::findCoupon)); }

}

### 练习 13-7　写出下面代码的输出（代码位于 main 方法中，省略了 import），并解释第 1 行为什么没有变 化、第 2 行的两个结果为什么不同、最后一行为什么是这个值。

**Java**

LocalDate d = LocalDate.of(2026, 1, 31); d.plusDays(1);

System.out.println(d); System.out.println(d.plusMonths(1).plusMonths(1) + " " + d.plusMonths(2)); System.out.println(LocalDate.of(2024, 2, 29).plusYears(1)); System.out.println(LocalDate.of(2026, 3, 1).minusDays(1).getDayOfMonth()); System.out.println(LocalDateTime.of(2026, 12, 31, 23, 59, 59).plusSeconds(1)); System.out.println(ChronoUnit.MONTHS.between(d, LocalDate.of(2026, 2, 28)));

### 练习 13-8　写出下面代码中每个模式的格式化结果（代码位于 main 方法中，省略了 import），并指出哪 些模式写错了。

**Java**

LocalDateTime t = LocalDateTime.of(2026, 12, 29, 14, 5, 9); String\[\] patterns = {"yyyy-MM-dd HH:mm", "YYYY-MM-dd", "yyyy-mm-dd", "yyyy-MM-DD", "hh:mm a", "uuuu/M/d"};

for (String p : patterns) { DateTimeFormatter f = DateTimeFormatter.ofPattern(p, Locale.CHINA); System.out.println(p + " -\> " + t.format(f));

}

## 三、编程练习

### 练习 13-9　把下面层层判空的代码改写为 Optional 链，要求城市为空字符串或只含空白时也返回“未知城 市”（ Order 、 User 、 Address 都是 record）。

**Java**

static String cityOf(Order order) { if (order != null && order.buyer() != null && order.buyer().address() != null && order.buyer().address().city() != null

 && !order.buyer().address().city().isBlank()) { return order.buyer().address().city();

 } return "未知城市";

}

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

**练习 13-10**　会员生日福利：编写 ageInfo(LocalDate birthday, Clock clock, ZoneId zone) ，返回用户在 其时区“今天”的周岁年龄，以及距离下一次生日还有多少天（今天就是生日时为 0）。2 月 29 日出生的用 户在平年按 2 月 28 日过生日。用固定时钟测试北京时间 2027-02-28 00:30 这一刻：2004-02-29 和 2004- 03-15 出生的两位用户，分别是多少岁、还有几天过生日？

### 练习 13-11　“最近 7 天的订单”：编写 lastNDays(int n, ZoneId zone, Clock clock) ，返回用户时区下

### “包括今天在内的最近 n 天”所对应的 UTC 半开区间。北京时间 2026-03-01 10:00 时， n = 7 的结果是什 么？

## 四、调试练习

### 练习 13-12　结算页根据优惠码计算优惠金额。用户没填优惠码时，接口报 500。找出原因并修复。

**ch13/CouponLookupBug.java** **Java**

import java.util.Map; import java.util.Optional;

public class CouponLookupBug { record Coupon(String code, int discount) { }

 static final Map\<String, Coupon\> COUPONS = Map.of("NEW10", new Coupon("NEW10", 10));

 static Optional\<Coupon\> findByCode(String code) { if (code == null \|\| code.isBlank()) {

 return null; _// “没填优惠码，那就返回 null 吧”_ }

 return Optional.ofNullable(COUPONS.get(code.strip())); }

 public static void main(String\[\] args) { int a = findByCode("NEW10").map(Coupon::discount).orElse(0);

 System.out.println("NEW10 优惠：" + a); int b = findByCode("").map(Coupon::discount).orElse(0);

 System.out.println("未填写优惠：" + b); }

}

### 运行结果（长行已折行）：

NEW10 优惠：10 Exception in thread "main" java.lang.NullPointerException: Cannot invoke

"java.util.Optional.map(java.util.function.Function)" because the return value of "CouponLookupBug.findByCode(String)" is null

at CouponLookupBug.main(CouponLookupBug.java:19)

### 练习 13-13　运营在后台录入两场秒杀的开始时间，第二场总是保存失败。找出原因，并给出至少两种修复 思路。

**ch13/FlashSaleParseBug.java** **Java**

import java.time.LocalDateTime; import java.time.format.DateTimeFormatter;

public class FlashSaleParseBug { static final DateTimeFormatter FMT = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm");

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 public static void main(String\[\] args) { _// 运营在后台录入两场秒杀的开始时间（北京时间）_

 String\[\] inputs = {"2026-03-01 09:05", "2026-3-8 9:05"}; for (String text : inputs) {

 System.out.println("秒杀开始：" + LocalDateTime.parse(text, FMT)); }

 } }

### 运行结果（长行已折行）：

秒杀开始：2026-03-01T09:05 Exception in thread "main" java.time.format.DateTimeParseException: Text '2026-3-8 9:05' could not be parsed at index 5

at java.base/java.time.format.DateTimeFormatter.parseResolved0(DateTimeFormatter.java:2108) at java.base/java.time.format.DateTimeFormatter.parse(DateTimeFormatter.java:2010) at java.base/java.time.LocalDateTime.parse(LocalDateTime.java:494) at FlashSaleParseBug.main(FlashSaleParseBug.java:11)

### 练习 13-14　月卡会员功能上线当天，开通接口全部失败。修复它，并讨论“1 月 31 日开通的月卡哪天到

### 期”这个业务问题。

**ch13/MembershipBug.java** **Java**

import java.time.Instant; import java.time.temporal.ChronoUnit;

public class MembershipBug { public static void main(String\[\] args) {

 Instant openedAt = Instant.parse("2026-01-31T02:00:00Z"); _// 用户开通月卡会员_ Instant expireAt = openedAt.plus(1, ChronoUnit.MONTHS);

 System.out.println("会员到期：" + expireAt); }

}

### 运行结果（长行已折行）：

Exception in thread "main" java.time.temporal.UnsupportedTemporalTypeException: Unsupported unit: Months

at java.base/java.time.Instant.plus(Instant.java:861) at MembershipBug.main(MembershipBug.java:7)

### 练习 13-15　财务对账发现，“3 月 1 日订单日报”总比实际少几单，而且少的都是 23:59:59 之后下的 单。程序没有任何报错。找出原因并修复。

**ch13/DailyReportBug.java** **Java**

import java.time.LocalDate; import java.time.LocalDateTime;

import java.util.List;

public class DailyReportBug { public static void main(String\[\] args) {

 _// 统计 UTC 日期 2026-03-01 的订单数（created\_at 列为 DATETIME(3)，精确到毫秒）_ LocalDate day = LocalDate.of(2026, 3, 1);

 LocalDateTime start = day.atStartOfDay(); LocalDateTime end = day.atTime(23, 59, 59); _// “当天的最后一秒”_ List\<LocalDateTime\> createdAts = List.of(

 LocalDateTime.of(2026, 3, 1, 0, 0, 0),

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API `                 LocalDateTime.of(2026 `, `3`, `1`, `12`, `30`, `0),`

```
                LocalDateTime.of(2026, 3, 1, 23, 59, 59, 500_000_000),                LocalDateTime.of(2026, 3, 2, 0, 0, 0));
```

 ` long count = createdAts.stream()                `` //  `_等价于_`  BETWEEN start AND end ` `                 .filter(t -> !t.isBefore(start) && !t.isAfter(end)) `

`                 .count(); ` `         System.out.println("3  `月`  1  `日订单数："`  + count); `

```
    }}
```

运行结果：

` 3  `月`  1  `日订单数：`2`

### 五、实践任务

**练习 13-16**　环境时区体检：（1）编写程序打印 `ZoneId.systemDefault()` 、 `TimeZone.getDefault().getID()` 和 `LocalDateTime.now()` ，分别直接运行和加上 `-Duser.timezone=UTC` 运 行，对比结果；（2）学完第 20 章后，在你的 MySQL 中执行 13.11.3 节的检查语句，记录全局时区、会话 时区、系统时区，以及 `NOW()` 与 `UTC_TIMESTAMP()` 的差值；（3）把结果整理成一张表，判断你的环境是否 满足 MiniMall 的“全链路 UTC”约定，不满足时写出修改方案。

**练习 13-17**　时间代码评审：回顾第 7 章 `Order` 的 `pay()` 、 `cancel()` （使用了无参的 `LocalDateTime.now()` ）和第 9 章迷你项目的 `findById` （查不到时返回 null）。（1）改造 `Order` ，让“当 前时间”从外部传入；（2）把 `findById` 改为返回 `Optional<Product>` ，并修改所有调用方；（3）写一个 main 方法，用 `Clock.fixed` 与 `Clock.offset` 验证“支付时间被正确记录”“下单 30 分钟后不能再支 付”；（4）写一段 200 字左右的评审意见，说明修改前的代码在哪些部署环境下会出错。

### 13.14 迷你项目：优惠券有效期与订单超时工具

### 13.14.1 需求

13.12 节实现了最基本的三条时间规则。真实的营销系统中，优惠券的有效期规则远不止“某天全天有效”。 本项目把 MiniMall 的时间规则整理成一个可复用、可测试的工具类 `CouponTimeTool` ：判断优惠券在当前时 刻（按指定的用户时区）是否可用、计算订单剩余支付时间、生成各种查询时间范围。它将为第 48 章的单元 测试和后续的营销模块打下基础。

### 13.14.2 功能清单

1. **时间范围** `TimeRange` ：UTC 的左闭右开区间，构造时校验 `start < end` ，提供 `contains` 。
2. **范围生成**：按用户时区生成“今天”“本周（周一开始）”“本月”的 UTC 区间。
3. **三种有效期规则**：固定区间（ `Fixed` ）；领取后 N 天有效（ `DaysAfterReceive` ，领取当天算第 1 天，到 第 N 天结束）；每日时段券（ `DailyWindow` ，在日期区间内，每天用户时区的 11:00—14:00 可用，例如 午餐券）。
4. **校验结果**： `NOT_STARTED` （未开始）、 `VALID` （可用）、 `OUT_OF_WINDOW` （不在今天的可用时段）、 `EXPIRED` （已过期）。
5. **订单剩余支付时间**：沿用 13.12 节的规则，返回“mm:ss”或“已超时”。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

6. **自测**：用固定时钟覆盖各类边界时刻，输出 PASS / FAIL。

## 13.14.3 技术要求

- 所有方法都不调用无参的 now() ，时间来源只有构造器注入的 Clock ；
- 存储与比较使用 UTC 的 LocalDateTime ，用户时区只用于“定义一天”和判断“几点”；
- 区间一律左闭右开；
- 三种规则用 sealed 接口 + record 表达，校验逻辑用 switch 模式匹配（第 8 章），将来新增规则时，编 译器会提醒你补全分支；
- 只使用 JDK 自带的类，不引入第三方库。

## 13.14.4 实现步骤提示

1. 先写 TimeRange record，在紧凑构造器中校验参数（第 8 章）；
2. 写 startOfDayUtc(LocalDate) ： day.atStartOfDay(userZone) → toInstant() → UTC 的 LocalDateTime，所有按天的区间都基于它；
3. 写 thisWeek() 、 thisMonth() ：先求出用户时区的“今天”，再用 TemporalAdjusters.previousOrSame(DayOfWeek.MONDAY) 、 withDayOfMonth(1) 找到起点；
4. 写 sealed 接口与三个 record，再写 check(rule, receivedAt) ；
5. 最后写自测：专挑最容易出错的时刻——跨年的那一周、规则的起止时刻、夏令时切换日。

## 13.14.5 参考实现

### 下面给出核心部分的参考实现；剩余支付时间与 13.12 节的 remainingPayTime 写法相同，此处从略。

**ch13/CouponTimeTool.java** **Java**

import java.time.\*; import java.time.temporal.TemporalAdjusters;

public class CouponTimeTool { _/\*\* UTC 的左闭右开区间 \[start, end) \*/_

 record TimeRange(LocalDateTime start, LocalDateTime end) { TimeRange {

 if (!start.isBefore(end)) { throw new IllegalArgumentException("start 必须早于 end"); }

 }

 boolean contains(LocalDateTime t) { return !t.isBefore(start) && t.isBefore(end);

 }

 @Override public String toString() {

 return "\[" + start + ", " + end + ")"; }

 }

 _/\*\* 三种有效期规则：sealed 接口 + record（第 8 章） \*/_ sealed interface ValidityRule permits Fixed, DaysAfterReceive, DailyWindow { } record Fixed(TimeRange period) implements ValidityRule { }

 record DaysAfterReceive(int days) implements ValidityRule { } _// 领取当天算第 1 天_

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 record DailyWindow(TimeRange period, LocalTime from, LocalTime to) implements ValidityRule { }

 enum CouponState { NOT\_STARTED, VALID, OUT\_OF\_WINDOW, EXPIRED }

 private final Clock clock; private final ZoneId userZone;

 CouponTimeTool(Clock clock, ZoneId userZone) { this.clock = clock;

 this.userZone = userZone; }

 LocalDateTime nowUtc() { return LocalDateTime.ofInstant(clock.instant(), ZoneOffset.UTC); }

 LocalDateTime toUser(LocalDateTime utc) { _// 需要判断“哪天”“几点”时才转换_ return utc.atOffset(ZoneOffset.UTC).atZoneSameInstant(userZone).toLocalDateTime(); }

 LocalDateTime startOfDayUtc(LocalDate day) { _// 用户时区某天的开始，换算成 UTC_ Instant start = day.atStartOfDay(userZone).toInstant(); return LocalDateTime.ofInstant(start, ZoneOffset.UTC); }

 TimeRange days(LocalDate fromInclusive, LocalDate toExclusive) { return new TimeRange(startOfDayUtc(fromInclusive), startOfDayUtc(toExclusive)); }

 TimeRange thisWeek() { _// 周一是一周的第一天_ LocalDate monday = toUser(nowUtc()).toLocalDate() .with(TemporalAdjusters.previousOrSame(DayOfWeek.MONDAY)); return days(monday, monday.plusWeeks(1));

 }

 TimeRange thisMonth() { LocalDate first = toUser(nowUtc()).toLocalDate().withDayOfMonth(1); return days(first, first.plusMonths(1));

 }

 CouponState check(ValidityRule rule, LocalDateTime receivedAtUtc) { LocalDateTime now = nowUtc();

 return switch (rule) { case Fixed f -\> stateOf(f.period(), now);

 case DaysAfterReceive d -\> { LocalDate firstDay = toUser(receivedAtUtc).toLocalDate(); LocalDateTime end = startOfDayUtc(firstDay.plusDays(d.days())); yield stateOf(new TimeRange(receivedAtUtc, end), now); }

 case DailyWindow w -\> { CouponState s = stateOf(w.period(), now); LocalTime t = toUser(now).toLocalTime(); boolean inWindow = !t.isBefore(w.from()) && t.isBefore(w.to()); yield (s == CouponState.VALID && !inWindow) ? CouponState.OUT\_OF\_WINDOW : s; }

 }; }

 static CouponState stateOf(TimeRange r, LocalDateTime now) {

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

 if (now.isBefore(r.start())) { return CouponState.NOT\_STARTED;

 } return r.contains(now) ? CouponState.VALID : CouponState.EXPIRED; }

 _// ===================== 自测：固定时钟 + 边界时刻 =====================_ static int failures = 0;

 static CouponTimeTool at(String instant, String zone) { Clock fixed = Clock.fixed(Instant.parse(instant), ZoneOffset.UTC); return new CouponTimeTool(fixed, ZoneId.of(zone));

 }

 static void expect(String name, Object actual, Object expected) { boolean ok = actual.equals(expected);

 failures += ok ? 0 : 1; System.out.println((ok ? "PASS " : "FAIL ") + name + " -\> " + actual); }

 public static void main(String\[\] args) { _// 北京时间 2027-01-01 00:30（周五）：同时跨年、跨月，“本周”横跨两年_ CouponTimeTool t = at("2026-12-31T16:30:00Z", "Asia/Shanghai"); expect("本周", t.thisWeek().toString(), "\[2026-12-27T16:00, 2027-01-03T16:00)"); expect("本月", t.thisMonth().toString(), "\[2026-12-31T16:00, 2027-01-31T16:00)");

 LocalDateTime received = LocalDateTime.of(2026, 12, 30, 2, 0); _// 北京 12-30 10:00_ ValidityRule threeDays = new DaysAfterReceive(3);

 expect("领取后 3 天：第 3 天", t.check(threeDays, received), CouponState.VALID); expect("领取后 3 天：第 4 天 0 点", at("2027-01-01T16:00:00Z", "Asia/Shanghai") .check(threeDays, received), CouponState.EXPIRED);

 ValidityRule lunch = new DailyWindow(t.thisMonth(), LocalTime.of(11, 0), LocalTime.of(14, 0)); expect("午餐券 00:30", t.check(lunch, received), CouponState.OUT\_OF\_WINDOW); expect("午餐券 11:00", at("2027-01-05T03:00:00Z", "Asia/Shanghai") .check(lunch, received), CouponState.VALID);

 expect("午餐券 14:00", at("2027-01-05T06:00:00Z", "Asia/Shanghai") .check(lunch, received), CouponState.OUT\_OF\_WINDOW);

 _// 夏令时开始的那一天，纽约的“这一天”只有 23 小时_ CouponTimeTool ny = at("2026-03-08T15:00:00Z", "America/New\_York"); LocalDate day = LocalDate.of(2026, 3, 8);

 TimeRange r = ny.days(day, day.plusDays(1)); expect("纽约 3 月 8 日的长度", Duration.between(r.start(), r.end()), Duration.ofHours(23));

 System.out.println(failures == 0 ? "全部通过" : failures + " 项失败"); }

}

### 运行结果：

PASS 本周 -\> \[2026-12-27T16:00, 2027-01-03T16:00) PASS 本月 -\> \[2026-12-31T16:00, 2027-01-31T16:00)

PASS 领取后 3 天：第 3 天 -\> VALID PASS 领取后 3 天：第 4 天 0 点 -\> EXPIRED

PASS 午餐券 00:30 -\> OUT\_OF\_WINDOW PASS 午餐券 11:00 -\> VALID

PASS 午餐券 14:00 -\> OUT\_OF\_WINDOW

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

` PASS  `纽约`  3  `月`  8  `日的长度`  -> PT23H ` 全部通过

几个设计要点：

- **为什么“本周”的起点是 UTC 的 12 月 27 日 16:00**：北京时间此刻是 2027 年 1 月 1 日（周五），本 周一是 2026 年 12 月 28 日，它的零点换算成 UTC 是 12 月 27 日 16:00。如果直接用 UTC 的日期求 “本周”，会得到完全不同的区间——这就是“用户时区只用于定义一天”的意义。
- **为什么“领取后 3 天”的终点是“第 4 天 0 点”**：领取当天算第 1 天，第 3 天结束就是第 4 天的开始， 正好对应半开区间的 `end` 。北京时间 12 月 30 日 10:00 领取，到 2027 年 1 月 2 日 0 点（UTC 1 月 1 日 16:00）失效。
- **为什么用 sealed 接口**： `check` 中的 switch 没有 `default` 分支，编译器知道 `ValidityRule` 只有三种实 现。将来新增“周末券”而忘记处理它，编译会直接失败，而不是在线上走进某个默认分支（第 8 章）。
- **为什么纽约的一天是 23 小时**：3 月 8 日凌晨 2 点时钟拨快到 3 点。按天生成区间时用的是 `atStartOfDay(zone)` ，而不是“起点 + 24 小时”，所以区间自动跟随当地日历。
- **为什么自测能覆盖未来的日期**：所有时间都来自注入的 Clock，你不需要等到 2027 年元旦，也不需要等 到美国的夏令时切换日。

### 13.14.6 验收标准

- 程序能编译运行，全部自测通过，输出与上面的运行结果一致；
- 任何一种规则都满足：在起点时刻判定为有效，在终点时刻判定为无效；
- “本周”“本月”在跨年、跨月时都正确，“本周”从周一开始；
- 在 `America/New_York` 这样实行夏令时的时区，按天生成的区间可以是 23 或 25 小时，而不是固定的 24 小时；
- 能说出构造器参数为什么是 `Clock` ，而不是在方法里直接调用 `LocalDateTime.now()` 。

### 13.14.7 扩展挑战

1. 为 `TimeRange` 增加 `overlaps(TimeRange other)` ，检测两个营销活动的时间是否冲突。两个半开区间相交 的条件是什么？首尾相接算不算冲突？
2. 增加“周末券”规则：只在用户时区的周六、周日可用。体会 sealed 接口如何“逼”你修改 `check` 。
3. 把“领取后 N 天”扩展为两种口径：“到第 N 天 24 点”与“领取后满 N × 24 小时”，比较二者在夏 令时地区的差异。
4. 学完第 48 章后，把 main 中的自测改写为 JUnit 5 参数化测试。
5. 学完第 31 章后，为这个工具设计一个接口 `GET /api/coupons/{code}/state` ，请求与响应中的时间字段 都使用 ISO-8601。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

### 13.15 面试题

### 初级 Beginner

**Q1. Optional 是什么？它解决了什么问题？你在项目中怎样使用它？** **参考答案：** Optional 是 Java 8 引入的容器类，要么包含一个非 null 的值，要么为空。它的核心价值是把 “结果可能不存在”写进方法签名，迫使调用方在写代码时就显式处理“不存在”，而不是在运行时遇到 NPE。项目中主要用于“查询单个对象、可能查不到”的返回值，例如 `Optional<Product> findById(Long` `id)` ：Repository 只陈述“有没有”，Service 根据业务决定后果——商品详情用 `orElseThrow` 抛出带 `PRODUCT_NOT_FOUND` 错误码的 `BusinessException` ，由全局异常处理器转成 404；历史订单展示用 `map(...).orElse("`（商品已删除）`")` 给出占位值。取值时用 `map` 、 `flatMap` 、 `orElseGet` 、 `orElseThrow` ， 避免 `isPresent()` + `get()` ；字段、参数、集合不用 Optional。

**考察点：** 是否理解 Optional 的设计意图是“返回值”；能否结合分层架构说明“查不到”由谁来决定后果。

**Q2. orElse 和 orElseGet 有什么区别？** **参考答案：** 结论：值存在时， `orElse` 的参数照样会被求值，而 `orElseGet` 的 Supplier 不会被调用。原因在 于 Java 调用方法前必须先计算出所有实参： `orElse(T other)` 接收的是一个已经算好的值； `orElseGet(Supplier)` 接收的是一段延迟执行的代码，只在值不存在时才调用 `supplier.get()` 。所以默认值 是常量或现成的变量时，两者等价，用 `orElse` 更简洁；默认值需要查数据库、调远程接口、创建对象，或者 带有副作用（发短信、插入数据、扣库存）时，必须用 `orElseGet` 。典型的线上 Bug 是 `findByPhone(phone).orElse(register(phone))` ：老用户每次登录都会被重复注册，并收到欢迎短信。 **考察点：** 是否真正理解求值时机，而不是只背“一个传值、一个传函数”；能否说出副作用带来的实际后 果。

**Q3. 为什么不推荐使用 Date 和 SimpleDateFormat？SimpleDateFormat 的线程安全问题怎么解决？** **参考答案：** Date 的问题：可变，作为字段或参数传递时可能被别人修改； `new Date(year, month, day)` 的 年份要加 1900、月份从 0 开始；名字叫“日期”，实际是毫秒时间戳， `toString` 按 JVM 默认时区展示， 还会输出 `CST` 这种有歧义的缩写。Calendar 同样月份从 0 开始、API 繁琐。SimpleDateFormat 在 `parse` 和 `format` 时会修改内部的 Calendar 字段，不是线程安全的：多个线程共享一个实例，会得到错误的日期或 抛出 `NumberFormatException` ，而“错误的日期”往往不报错，更难发现。旧代码的补救办法是每次新建实 例、加锁，或者用 `ThreadLocal` 为每个线程保存一份；新代码直接使用不可变、线程安全的 `DateTimeFormatter` ，可以定义为 `static final` 常量。整个 java.time 包都不可变、线程安全，月份从 1 开 始，概念划分清晰。

**考察点：** 是否了解旧 API 的具体缺陷，以及线程不安全的根源；是否知道现代的替代方案。

**Q4. LocalDateTime 和 Instant 有什么区别？** **参考答案：** Instant 是时间线上的一个点，内部是相对 1970-01-01T00:00:00Z 的秒数加纳秒，与时区无 关，全世界同一时刻的 Instant 都相同。LocalDateTime 是“日期 + 时间”的读数，不包含时区，同一个 LocalDateTime 在北京和纽约代表不同的时刻。两者转换必须给出时区：

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

`instant.atZone(zone).toLocalDateTime()` ， `ldt.atZone(zone).toInstant()` 。Instant 适合记录事件发生的 时刻，例如日志、事件时间、 `ErrorResponse` 的 timestamp；LocalDateTime 适合时区不言自明或已经约定 好的场合，例如门店活动的开始时间，以及 MiniMall 中约定为 UTC 的实体字段；只有日期的生日用 LocalDate，只有钟点的营业时间用 LocalTime。另外，Instant 不能直接按“月”计算，需要先转成 ZonedDateTime。

**考察点：** 能否分清“时刻”与“本地时间”两个概念，并说出各自的适用场景。

### 中级 Intermediate

**Q5. Optional 在哪些场景下是坏设计？** **参考答案：** （1）作为字段：Optional 没有实现 Serializable，MyBatis、Jackson 等框架处理字段时需要额 外支持，而且字段本身仍可能被赋值为 null；（2）作为方法参数：调用方被迫包装，还可以传 null 进来，可 选参数应该用方法重载或允许 null；（3）包装集合： `Optional<List<T>>` 多此一举，返回空集合即可； （4）作为集合元素： `List<Optional<T>>` 应先过滤掉空值；（5） `isPresent()` + `get()` ：等同于判 null， 失去了意义；（6）返回 Optional 的方法里 `return null` ：最糟糕，调用方链式调用直接 NPE；（7） `Optional.of(`可能为`  null  `的值) ；（8）只为一次简单判空而包装，或在热点循环中大量创建 Optional。 Optional 的定位是“可能没有结果”的返回值类型，超出这个范围，一般都有更直接的写法。 **考察点：** 是否有清晰的使用边界；能否说出每种坏设计的具体代价。

**Q6. ZonedDateTime 和 OffsetDateTime 有什么区别？夏令时会带来什么问题？** **参考答案：** OffsetDateTime = 本地时间 + 固定偏移量（如 +08:00），只知道“与 UTC 差多少”； ZonedDateTime = 本地时间 + ZoneId（如 America/New\_York），知道这个地区完整的偏移规则，包括夏 令时。两者都能确定时间线上的一个点。做日历计算（加一天、到下个月）时用 ZonedDateTime，它会按规 则调整偏移量；在 JSON、日志、数据库之间传递时用 OffsetDateTime 或 Instant，格式简单、没有歧义。 夏令时的问题：切换当天一天只有 23 或 25 小时， `plusDays(1)` 与 `plus(Duration.ofHours(24))` 结果不 同；春季拨快时会出现不存在的本地时间（如 2:30，Java 会顺延到 3:30），秋季拨回时会出现重复的本地时 间。所以后端用 UTC 存储和计算，只在展示以及“按当地日历定义的业务”中使用 ZonedDateTime。 **考察点：** 是否理解 ZoneId 与 ZoneOffset 的区别；是否了解夏令时带来的边界问题。

**Q7. MySQL 的 DATETIME 和 TIMESTAMP 有什么区别？你们项目怎么选？serverTimezone 起什么作** **用？**

**参考答案：** 范围：DATETIME 为 1000-01-01 至 9999-12-31；TIMESTAMP 为 1970 年至 2038-01-19 （UTC），有 2038 年问题。存储：不含小数秒时 DATETIME 5 字节、TIMESTAMP 4 字节。时区： DATETIME 原样存取；TIMESTAMP 写入时从会话时区换算成 UTC，读取时再换回会话时区，同一行数据在 不同会话时区下读出的值不同。我们的项目选 DATETIME，约定存 UTC，由应用保证写入的是 UTC（注入 UTC Clock），实体字段用 LocalDateTime。JDBC URL 中的 `serverTimezone=UTC` （新版驱动中是 `connectionTimeZone` 的别名）让驱动在 Instant、Timestamp 等时刻类型与数据库值之间换算时使用 UTC， 也避免了旧驱动误读服务器 `CST` 时区名的问题；LocalDateTime 驱动不做换算；不配置时，Connector/J

9.7 按 JVM 默认时区换算时刻类型。另外， `serverTimezone` 不会修改会话的 `time_zone` ，而 `DEFAULT`

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

`CURRENT_TIMESTAMP` 取的是会话时区下的当前时间，所以数据库服务器本身也要设为 UTC，或者加上 `forceConnectionTimeZoneToSession=true` 让会话时区跟随连接时区。

**考察点：** 是否清楚两种类型的范围与时区行为；是否理解应用、驱动、数据库三者之间的时区关系。

### 实践 Practical

**Q8. 说说 yyyy 和 YYYY 的区别。你会怎样防止这类 Bug？** **参考答案：** `y` 是日历年， `Y` 是基于周的年（week-based year）：跨年那一周算作哪一年，取决于 Locale 的周规则（一周从周几开始、新年第一周至少包含几天）。一年中大多数日子两者相同，只在年底年初的几天 不同：按 JDK 21 中 `Locale.CHINA` 的规则，2026-12-28 至 12-31 用 `YYYY` 会显示成 2027 年；按英国规 则，2027-01-01 至 01-03 会显示成 2026 年。所以这个 Bug 能顺利通过测试，在年底突然爆发。防范措 施：年份一律用 `yyyy` （严格解析时用 `uuuu` ）；在 SonarQube 等静态检查中启用针对 `YYYY` 的规则；单元 测试用固定时钟覆盖 12 月最后一周与 1 月第一周；格式化器定义为集中管理的常量，不在各处临时手写模 式。

**考察点：** 是否真正理解 week-based year 及其与 Locale 的关系；是否有工程化的防范手段。

**Q9. 依赖当前时间的代码怎么写单元测试？** **参考答案：** 不在业务代码里直接调用无参的 `LocalDateTime.now()` 、 `Instant.now()` ，而是通过构造器注入 `java.time.Clock` ：生产环境注入 `Clock.systemUTC()` （在 Spring 中声明一个 Clock Bean），业务代码写 `LocalDateTime.now(clock)` 。测试时注入 `Clock.fixed(Instant.parse("2026-11-10T16:35:30Z"),` `ZoneOffset.UTC)` ，把“现在”固定在边界时刻；需要模拟时间流逝时用 `Clock.offset(base,` `Duration.ofMinutes(30))` ，或在每次断言前构造新的固定时钟。这样就能稳定、快速地测试“恰好 30 分 钟”“跨年”“月末”“夏令时切换日”这些边界，不需要真的等待，也不会因为运行测试的日期不同而时好 时坏。附带的好处是：代码不再依赖服务器的默认时区。

**考察点：** 是否知道 Clock 抽象与依赖注入的结合；是否有测试边界时刻的意识。

**Q10. 为什么建议后端存储 UTC？前端怎么展示成本地时间？** **参考答案：** UTC 是全球统一的基准，没有夏令时，不存在“不存在的时间”或“重复的时间”；它与服务器 部署在哪里无关，多地部署、跨国用户、与第三方对账时都只有一个基准，比较、排序、统计不会出错；也与 时间戳、日志系统、云服务的默认值一致。做法：存储与计算统一用 UTC；接口使用 ISO-8601（带 `Z` 或偏 移量，或者在文档中声明所有时间均为 UTC）；前端拿到时刻后，按浏览器或用户设置的时区格式化展示； “今天”“某天全天有效”这类按用户日历定义的业务，在后端按用户时区换算成 UTC 区间再查询。不应该 做的，是修改服务器时区来“让时间看起来对”。

**考察点：** 是否能说清“存 UTC、展示时转换”的理由与完整链路。

### 场景 Scenario

**Q11. 用户反馈订单时间和实际差了 8 小时，你会怎样排查？** **参考答案：** 沿着时间流经的链路逐段确认基准：1. 数据库：直接查询这条订单的 `created_at` ，与 `UTC_TIMESTAMP()` 对比，判断库里存的是 UTC 还是北京时间；查看 `@@global.time_zone` 、

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

`@@session.time_zone` 、 `@@system_time_zone` ，以及列类型是 DATETIME 还是 TIMESTAMP（后者受会话时 区影响）。2. 写入方：这个值是应用写入的，还是 `DEFAULT CURRENT_TIMESTAMP` 生成的？应用代码是否用了 无参的 `LocalDateTime.now()` ，所在服务器的 JVM 默认时区是什么（ `-Duser.timezone` 、容器 TZ）。3. 驱 动：JDBC URL 是否带 `serverTimezone=UTC` ，实体字段是 LocalDateTime 还是 Timestamp、Instant。4. 接口：JSON 中的时间是否带 `Z` 或偏移量；前端是否把不带偏移的时间当成了本地时间，或者重复转换了一 次。5. 定位后修复根因（统一用注入的 UTC Clock，各环节配置统一为 UTC），并评估已经写错的数据是否 需要用 SQL 订正。经验上，差“正好 8 小时”通常是 UTC 与北京时间混用；差 13 或 14 小时，则要怀疑 `CST` 被当成了美国中部时间。

**考察点：** 是否有分层、逐段验证的排查思路；是否熟悉时区出错的常见位置。

**Q12. 设计“订单 30 分钟未支付自动取消”，时间相关的细节有哪些？** **参考答案：** 1. 截止时刻 = `createdAt + Duration.ofMinutes(30)` ， `createdAt` 是 UTC；MiniMall 由 `created_at` 计算截止时间，如果超时时长会因商品或活动而变化，也可以考虑在下单时把截止时间单独存下 来。2. 边界规则统一： `now >= deadline` 即超时，前端倒计时、支付接口、取消任务使用同一规则，剩余时 间不返回负数。3. 触发方式：定时任务扫描 ` status = 'PENDING_PAYMENT' AND created_at <=  `当前`  UTC  `时间 ` - 30  `分钟 （注意多实例重复执行的问题，第 57 章），或者 RabbitMQ 延迟消息（第 47 章）、Redis ZSet （第 44 章）。4. 并发与幂等：取消与支付回调可能同时发生，用 `UPDATE orders SET status = 'CANCELLED'` `... WHERE id = ? AND status = 'PENDING_PAYMENT'` 的条件更新保证只有一方成功；超时后才到达的支付回 调要走退款或人工处理流程。5. 可测试：时间来源注入 Clock，用固定时钟测试 29 分 59 秒、30 分整等边 界。6. 取消订单后释放库存与优惠券，与状态变更放在同一个事务中（第 39 章）。

**考察点：** 能否把时间计算、边界规则、触发机制、并发与测试结合起来考虑。

**Q13. 产品要求“查询我今天的订单”，SQL 怎么写？为什么这样写？** **参考答案：** 先按用户时区确定“今天”： `LocalDate today = LocalDate.now(clock.withZone(userZone))` ， 起点 `today.atStartOfDay(userZone)` ，终点 `today.plusDays(1).atStartOfDay(userZone)` ，都换算成 UTC 的 LocalDateTime；SQL 写成半开区间： `WHERE user_id = ? AND created_at >= ? AND created_at < ?` 。理 由：（1）数据库存的是 UTC，北京时间的“今天”对应 UTC 前一天 16:00 到当天 16:00，不能直接按日期 比较；（2）半开区间首尾相接，不会因为小数秒漏掉 23:59:59.5 的订单，也不会把次日零点的订单算进来， 比 `BETWEEN ... '23:59:59'` 可靠；（3）不对列使用 `DATE()` 等函数，范围条件才有机会利用索引；（4）同 样的方法可以推广到“本周”“本月”“最近 7 天”。

**考察点：** 是否同时考虑了时区换算、区间边界与索引。

### 13.16 本章小结

1. **NPE 与有帮助的 NPE 信息**：null 来自数据库 NULL、缺失的 JSON 字段、 `Map.get` 、返回 null 的方法和 自动拆箱。Java 14 引入、15 起默认开启的有帮助的 NPE 信息会指出“哪个值是 null”；显示局部变量 名需要 `-g` 编译。边界上用 `Objects.requireNonNull` 快速失败。
2. **Optional 的创建与取值**： `of` （不接受 null）、 `ofNullable` 、 `empty` ；取值用 `orElse` （参数立即求 值）、 `orElseGet` （需要时才计算）、 `orElseThrow` ；避免 `get()` 。默认值有成本或副作用时，必须用 `orElseGet` 。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

3. **Optional 的转换**： `map` 、 `flatMap` 、 `filter` 、 `ifPresent` 、 `ifPresentOrElse` 、 `or` 、 `stream` ，用一条链 代替层层判空。
4. **Optional 的边界**：用于“可能没有结果”的返回值；不用于字段、参数、集合与序列化；返回 Optional 的方法绝不返回 null。Repository 陈述事实，Service 决定“查不到”的后果。
5. **旧 API 的缺陷**：Date 可变、月份从 0 开始、 `toString` 依赖默认时区；SimpleDateFormat 非线程安

全。新代码使用不可变、线程安全的 java.time，与旧 API 交互时用 `toInstant` 、 `Date.from` 等方法转 换。

6. **本地时间与时刻**：LocalDate、LocalTime、LocalDateTime 是不带时区的读数；Instant 是时间线上的 点；ZonedDateTime 带时区规则，OffsetDateTime 带固定偏移。转换必须交代时区； `withZoneSameInstant` 与 `withZoneSameLocal` 含义不同；不用 `CST` 这类缩写。
7. **Duration 与 Period**：前者按秒计量，用于精确时长；后者按年月日计量，用于日历间隔。夏令时切换 日，“加 1 天”与“加 24 小时”结果不同。
8. **DateTimeFormatter**：不可变、线程安全，定义为常量并显式指定 Locale；注意 `y` / `Y` 、 `M` / `m` 、

`d` / `D` 、 `H` / `h` 的区别， `YYYY` 只在年底年初暴露问题；解析失败抛出 DateTimeParseException，严格校 验用 `STRICT` + `uuuu` 。

9. **后端时间约定**：存储、计算用 UTC；MiniMall 实体用 LocalDateTime（UTC 语义）+ `DATETIME` 列 + `serverTimezone=UTC` ；接口用 ISO-8601，入参用 OffsetDateTime 或 Instant 接收；当前时间来自注入 的 Clock；范围查询用半开区间 `[start, end)` 。

10. **后端实战**：订单截止时刻 = 创建时间 + 30 分钟，到达即超时，取消前再查状态；优惠券“某天全天有 效”按用户时区换算为 UTC 区间；“今天的订单”用 `>= start AND < end` 查询。

**知识连接** **本章知识的后续应用**

- 第 16 章：线程安全与 `ThreadLocal` ，理解 SimpleDateFormat 为什么不能被多个线程共享。
- 第 19、20 章： `DATETIME` 与 `TIMESTAMP` 的选型； `NOW()` 、 `UTC_TIMESTAMP()` 、 `DATE_ADD` 等日期函 数。
- 第 22 章：范围查询、联合索引与最左前缀；为什么不要在列上使用 `DATE()` 。
- 第 25、33 章：JDBC 与 MyBatis 中 LocalDateTime 的映射、 `serverTimezone` 配置、Mapper 返 回 Optional。
- 第 31、35 章：Jackson 的日期格式配置； `orElseThrow` 抛出的业务异常如何变成 404。
- 第 47、57 章：用延迟消息和定时任务实现订单超时取消。
- 第 48 章：注入 Clock，编写稳定的时间相关单元测试。
- 第 51、52 章：容器与 JVM 的时区配置。

### 13.17 掌握检查清单（Mastery Checklist）

我能读懂“Cannot invoke ... because the return value of ... is null”这类 NPE 信息，迅速定位链式调 用中为 null 的那一环，并说出局部变量名为什么有时显示成 `<local1>` 。

我能说出 `of` 、 `ofNullable` 、 `empty` 的区别，并在不使用 `isPresent()` + `get()` 的前提下，写出取值、

转换、给默认值和抛异常的代码。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

我能用一行打印语句当场演示 `orElse` 与 `orElseGet` 的区别，并举出一个因 `orElse` 产生副作用的真实 场景。

我能判断一个方法签名或字段中 Optional 的用法是否合理，并给出替代写法。 我能说出 Date、Calendar、SimpleDateFormat 的至少四个缺陷，并写出它们与 java.time 互相转换的

代码。 我能画出 Instant、LocalDateTime、ZonedDateTime、OffsetDateTime 之间的转换关系，并为“生

日”“下单时刻”“营业时间”“跨国活动开始时间”选对类型。 我能解释为什么夏令时切换日 `plusDays(1)` 与 `plus(Duration.ofHours(24))` 结果不同，以及 Duration

与 Period 各自适合什么场景。 我能当场复现 `YYYY` 的跨年 Bug，并说清楚它与 Locale 周规则的关系。

我能根据 DateTimeParseException 的信息判断是模式不匹配、类型不匹配还是日期非法，并给出修复 方案。

我能完整讲出 MiniMall 的时间约定（UTC、LocalDateTime、DATETIME、serverTimezone=UTC、 ISO-8601、Clock），并比较 DATETIME 与 TIMESTAMP。

我能写出订单支付截止时刻、剩余时间、优惠券有效期和“今天的订单”UTC 半开区间的代码，并用固 定时钟测试边界时刻。

### 13.18 练习答案与解析

**练习 13-1 解答**　（1）合理：按邮箱查用户可能查不到，“查不到”是正常结果，用 Optional 表达再合适 不过。（2）不合理：Optional 没有实现 Serializable，框架映射与 JSON 处理需要额外支持，字段本身还可 能被赋值为 null；字段用 `String phone` ，需要时另外提供 `Optional<String> findPhone()` 。（3）不合理： 调用方被迫写 `search(Optional.empty())` ，而且仍可能传入 null；改为允许 `keyword` 为 null 并在方法开头 处理，或者提供 `search()` 与 `search(String keyword)` 两个重载。（4）不合理：返回空列表就能表达“没 有订单”。（5）严重错误：调用方 `findByCode(...).map(...)` 会直接 NPE（练习 13-12），应返回 `Optional.empty()` 。（6）合理：商品没有评价时就没有平均分， `OptionalDouble` 避免用 0 冒充“没有数 据”，而且它是基本类型版本，不需要装箱。

**练习 13-2 解答**　（1） `LocalDate` ：生日是日历上的一天，与时区和时刻无关。（2） `LocalDateTime` ，按 MiniMall 的约定语义为 UTC，对应 `DATETIME` 列；也可以选择 Instant，取舍见 13.11.4 节。（3） `LocalTime` ：每天重复的钟表读数，所在时区由门店决定。（4） `Duration.ofMinutes(30)` ：精确的时间长 度。（5） `Instant` ：错误发生的时刻，输出为带 `Z` 的 ISO-8601，与全书统一的 `ErrorResponse` 定义一 致。（6） `Period.ofMonths(1)` ：“一个月”是日历概念，需要在某个时区的 ZonedDateTime 上计算到期时 刻（练习 13-14）。（7） `ZonedDateTime.of(2026, 3, 8, 20, 0, 0, 0, ZoneId.of("America/New_York"))` ： 必须使用带时区规则的类型，因为 3 月 8 日正是美国夏令时开始的日子，当晚的偏移量是 -04:00 而不是 -05:00；再用 `withZoneSameInstant` 换算到各地，或者转成 Instant 存储。

**练习 13-3 解答**　Instant 是时间线上的绝对位置，只有秒和纳秒，没有日历与时区信息。“一个月”有 28 到 31 天，在夏令时地区“一天”也可能是 23 或 25 小时，不知道日历和时区，就无法确定“加一个月”到 底是多长。所以 Instant 只支持从纳秒到天这些固定长度的单位（其中 DAYS 被视为精确的 24 小时）， `plus(1, MONTHS)` 抛出 `UnsupportedTemporalTypeException` 。ZonedDateTime 带有日历与时区规则，可以 先在本地时间上加一个月，再按规则确定偏移量。“加 1 天”与“加 24 小时”在夏令时切换日不同：13.9

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

节中，纽约 2026-03-07 12:00 `plusDays(1)` 得到 3 月 8 日 12:00，而加 24 小时得到 13:00，因为 3 月 8 日只有 23 小时。在 UTC 和北京时间（目前不实行夏令时）下，两者的结果相同。

**练习 13-4 解答**　选择 DATETIME 的理由：范围到 9999 年，没有 2038 年问题；原样存取、不受会话时区 影响，行为可预测；配合“应用只写入 UTC”的约定，数据库里看到的就是 Java 中的值。 `serverTimezone=UTC` 让驱动在 Instant、OffsetDateTime、Timestamp 等时刻类型与数据库日期时间值之 间换算时使用 UTC，并避免旧驱动解析服务器时区名时的歧义（例如 `CST` ）；对 LocalDateTime，驱动不做 换算。13.11.4 节的实验显示，不配置时 Connector/J 9.7 按 JVM 默认时区换算，同一份代码部署在时区不 同的机器上，会存进不同的值。只配置它**不能**保证 `DEFAULT CURRENT_TIMESTAMP` 是 UTC：这个默认值取自 MySQL 的会话时区，而 `serverTimezone` 本身不会修改会话的 `time_zone` 。还需要把 MySQL 服务器设为 UTC（Docker 镜像默认如此，或者配置 `default-time-zone='+00:00'` ），或使用驱动参数 `forceConnectionTimeZoneToSession=true` 让会话时区跟随连接时区（13.11.4 节实验的第三、四组正好对比 了加与不加这个参数的区别），最后用 `SELECT @@session.time_zone, NOW(), UTC_TIMESTAMP()` 验证。 **练习 13-5 解答**　运行结果：

机械键盘`  1 ` 机械键盘`  1 `

默认商品`  2 ` `-1`

```
false
```

第 1 行： `found` 有值，但 `orElse(defaultName())` 的参数在调用前就已求值， `calls` 变为 1；字符串拼接从 左到右进行，读取 `calls` 时它已经是 1。第 2 行： `orElseGet` 在有值时不调用 Supplier， `calls` 仍为 1。第 3 行： `missing` 为空，调用 `defaultName()` ， `calls` 变为 2。第 4 行：空 Optional 的 `map` 不执行转换， `orElse(-1)` 返回 -1。第 5 行：“机械键盘”不以“鼠标”开头， `filter` 之后为空， `isPresent()` 为 false。

**练习 13-6 解答**　运行结果：

`A001 NEW10 10` ` B002  `无`  0 `

```
C003 ZERO 0
Optional[Optional[Coupon[code=NEW10, discount=10]]]
Optional[Coupon[code=NEW10, discount=10]]
```

B002 没有优惠券， `findCoupon()` 为空，两次 `map` 都被跳过，取默认值。C003 有优惠券但 `discount` 为 null： `map(Coupon::discount)` 会用 `ofNullable` 包装转换结果，得到空 Optional，于是折扣为 0。如果这里 直接写 `int discount = o.coupon().discount();` ，就会在自动拆箱时抛出 NPE。最后两行展示了 `map` 与 `flatMap` 的区别： `findCoupon` 本身返回 Optional，用 `map` 得到盒子套盒子，用 `flatMap` 才得到我们想要 的 `Optional<Coupon>` 。

**练习 13-7 解答**　运行结果：

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

第 1 行：LocalDate 不可变， plusDays(1) 的返回值被丢弃了， d 没有变化。第 2 行：分两次加月，1 月 31 日 → 2 月 28 日（调整到月末）→ 3 月 28 日，“原来是 31 日”这个信息在第一步就丢失了；一次加两 个月则直接得到 3 月 31 日。所以“连续加 1 个月”与“一次加 N 个月”并不等价，按月计费、分期还款 时，应当每次都从同一个起点计算。第 3 行：2025 年不是闰年，2 月 29 日加一年调整为 2 月 28 日。第 4 行：2026 年是平年，3 月 1 日的前一天是 2 月 28 日。第 5 行：跨年；秒为 0 时 toString 省略秒。第 6 行： ChronoUnit.MONTHS.between 计算的是“完整的月数”：先看月份差，再看结束日期的“日”是否已经到 达起始日的“日”。2 月 28 日还没有到达“31 日”，不足一个完整月，所以结果是 0——尽管 d.plusMonths(1) 恰好等于 2 月 28 日。计算会员月数、账龄时要特别留意这种不对称。 **练习 13-8 解答**　运行结果：

yyyy-MM-dd HH:mm -\> 2026-12-29 14:05 YYYY-MM-dd -\> 2027-12-29

yyyy-mm-dd -\> 2026-05-29 yyyy-MM-DD -\> 2026-12-363

hh:mm a -\> 02:05 下午 uuuu/M/d -\> 2026/12/29

第 2、3、4 个模式写错了： YYYY 是基于周的年，按 Locale.CHINA 的规则，12 月 29 日所在的周属于 2027 年； mm 是分钟，月份的位置显示成了 05； DD 是一年中的第几天（第 363 天）。 hh:mm a 本身没错，但它 是 12 小时制，必须配合 a ，否则下午两点和凌晨两点无法区分；后端接口和日志中一律使用 24 小时制的 HH 。 uuuu/M/d 正确，单个字母表示不补零。

**练习 13-9 解答**　

**Java**

static String cityOf(Order order) { return Optional.ofNullable(order)

 .map(Order::buyer) .map(User::address)

 .map(Address::city) .filter(city -\> !city.isBlank())

 .orElse("未知城市"); }

用 map 逐层导航，任何一层为 null 都会得到空 Optional； filter 负责处理空白字符串。用四组数据验证 （正常城市、用户没有地址、城市为空白、order 为 null），结果依次为“杭州”“未知城市”“未知城市” “未知城市”。这里 Optional 只用于方法内部的局部导航，没有出现在字段或参数中，是可以接受的用法。 但也要想一想：如果订单在业务上必须有买家， order.buyer() 为 null 本身就是数据错误，更好的做法是在 数据入口校验并快速失败，而不是在展示时默默“容忍”。

**练习 13-10 解答**　关键代码：

**Java**

record AgeInfo(int age, long daysToNextBirthday) { } static AgeInfo ageInfo(LocalDate birthday, Clock clock, ZoneId zone) {

 LocalDate today = LocalDate.now(clock.withZone(zone)); _// 用户时区的“今天”_ MonthDay md = MonthDay.from(birthday);

 LocalDate thisYear = md.atYear(today.getYear()); _// 2 月 29 日在平年变成 2 月 28 日_ int age = today.getYear() - birthday.getYear() - (today.isBefore(thisYear) ? 1 : 0); LocalDate next = today.isAfter(thisYear) ? md.atYear(today.getYear() + 1) : thisYear;

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API return new AgeInfo(age, ChronoUnit.DAYS.between(today, next));

}

用 Clock.fixed(Instant.parse("2027-02-27T16:30:00Z"), ZoneOffset.UTC) （北京时间 2027-02-28 00:30）测试：2004-02-29 出生的用户得到 AgeInfo\[age=23, daysToNextBirthday=0\] ，今天就是生日； 2004-03-15 出生的用户得到 AgeInfo\[age=22, daysToNextBirthday=15\] 。要点：“今天”必须按用户时区计 算，此刻 UTC 还是 2 月 27 日； MonthDay.atYear 会把 2 月 29 日在平年调整为 2 月 28 日。值得注意的 是， Period.between(2004-02-29, 2027-02-28) 的结果是 P22Y11M30D ，按它算年龄是 22 岁。闰日出生的人 在平年哪天“长一岁”，不同系统、不同地区的规定并不相同，这是需要和产品确认的业务规则，而不是可以 随手决定的技术细节。

**练习 13-11 解答**　

**Java**

static TimeRange lastNDays(int n, ZoneId zone, Clock clock) { LocalDate today = LocalDate.now(clock.withZone(zone));

 return new TimeRange(toUtc(today.minusDays(n - 1).atStartOfDay(zone)), toUtc(today.plusDays(1).atStartOfDay(zone)));

} static LocalDateTime toUtc(ZonedDateTime zdt) {

 return LocalDateTime.ofInstant(zdt.toInstant(), ZoneOffset.UTC); }

北京时间 2026-03-01 10:00（UTC 02:00）时，结果为 \[2026-02-22T16:00, 2026-03-01T16:00) ，对应北京 时间 2 月 23 日 0 点到 3 月 2 日 0 点，正好 7 天（2026 年 2 月有 28 天）。注意“包括今天在内的 n 天” 起点是 today.minusDays(n - 1) ，写成 minusDays(n) 会多出一天；终点取“明天的开始”，与“今天”区 间的写法保持一致。

**练习 13-12 解答**　**排查**：异常信息 Cannot invoke "java.util.Optional.map(...)" because the return value of "CouponLookupBug.findByCode(String)" is null 已经说明了一切： findByCode 返回了 null，而调 用方理所当然地对返回的 Optional 调用了 map 。**根本原因**：返回类型为 Optional 的方法在“没填优惠码” 时返回了 null，破坏了 Optional 的契约，调用方无从防范。**修复**：

**Java**

if (code == null \|\| code.isBlank()) { return Optional.empty();

}

修复后第二行输出“未填写优惠：0”。**预防**：返回 Optional 的方法内部永远不写 return null ，Code Review 时把它作为必查项。

**练习 13-13 解答**　**排查**：异常 Text '2026-3-8 9:05' could not be parsed at index 5 指向下标 5，即月 份的位置：模式中的 MM 要求两位数字，而输入是一位的 3 （后面的日、小时同样只有一位）。**修复思路**： （1）放宽模式为 yyyy-M-d H:mm ：单个字母在解析时接受一位或两位数字，两个输入都能解析，分别得到 2026-03-01T09:05 和 2026-03-08T09:05 ；（2）更好的做法是让前端使用日期时间选择器，统一提交 ISO- 8601 格式（最好带偏移量，如 2026-03-08T09:05:00+08:00 ），后端用 OffsetDateTime 接收；（3）无论哪 种，都要捕获 DateTimeParseException ，转换为 400 VALIDATION\_FAILED 并提示“时间格式应为……”，而 不是让它变成 500。另外别忘了：运营录入的是北京时间，保存前要换算成 UTC。

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

**练习 13-14 解答**　**原因**：Instant 没有日历信息，不支持按月计算， plus(1, ChronoUnit.MONTHS) 抛出 UnsupportedTemporalTypeException: Unsupported unit: Months 。**修复**：先转成业务时区的 ZonedDateTime，再加月：

**Java**

ZoneId zone = ZoneId.of("Asia/Shanghai"); Instant expireAt = openedAt.atZone(zone).plusMonths(1).toInstant(); _// 2026-02-28T02:00:00Z_

北京时间 1 月 31 日 10:00 开通，加一个月是 2 月 28 日 10:00（2 月没有 31 日，调整为月末）。**业务讨** **论**：“1 月 31 日开通的月卡哪天到期”没有唯一正确的答案：按日历月是 2 月 28 日，用户可能觉得少了几 天；按固定 30 天计算， openedAt.plus(Duration.ofDays(30)) 是 3 月 2 日 10:00（北京时间）。必须由产 品明确口径并写进规则说明。开发者要做的，是把这个问题提出来，而不是悄悄选择一种。 **练习 13-15 解答**　**原因**： end = 23:59:59 加上“两端都包含”的比较（相当于 SQL 的 BETWEEN ），会漏掉 23:59:59 到 24:00:00 之间带小数秒的订单：列类型是 DATETIME(3) ， 23:59:59.500 大于 23:59:59 。所以 只统计到 2 单，实际应为 3 单。**修复**：改为半开区间：

**Java**

LocalDateTime start = day.atStartOfDay(); LocalDateTime end = day.plusDays(1).atStartOfDay(); _// 次日 00:00，不包含_

long count = createdAts.stream() .filter(t -\> !t.isBefore(start) && t.isBefore(end)) _// SQL：\>= start AND \< end_ .count();

修复后结果为 3。在 MySQL 8.4.11 中用同样的 4 条数据（ created\_at 为 DATETIME(3) ）实测，结论一致： created\_at BETWEEN '2026-03-01 00:00:00' AND '2026-03-01 23:59:59' 统计出 2 条， created\_at \>= '2026-03-01 00:00:00' AND created\_at \< '2026-03-02 00:00:00' 统计出 3 条。不要试图用 23:59:59.999 或 LocalTime.MAX 来“补救”：列的精度一变就又错了，而且 LocalTime.MAX 存入 DATETIME 列会被进位到 次日 00:00:00（13.12.5 节的实测）。真实的日报还应先按业务时区定义“3 月 1 日”，再换算成 UTC 区 间。

**练习 13-16 解答**　参考程序的核心是一行：

**Java**

System.out.println(ZoneId.systemDefault() + " \| " + TimeZone.getDefault().getID() + " \| " + LocalDateTime.now());

直接运行时打印操作系统的时区（国内的开发机通常是 Asia/Shanghai ）；加上 -Duser.timezone=UTC 后， 前两项都变为 UTC， LocalDateTime.now() 的读数相应减少 8 小时——这直观地说明了无参 now() 依赖运行 环境。MySQL 部分：如果 @@global.time\_zone 为 SYSTEM 、 @@system\_time\_zone 显示 CST 或中国时间， NOW() 会比 UTC\_TIMESTAMP() 快 8 小时，说明 DEFAULT CURRENT\_TIMESTAMP 生成的不是 UTC，需要设置 default-time-zone='+00:00' ，或改用默认时区为 UTC 的 Docker 版 MySQL（第 51 章）。满足 MiniMall 约定的环境应当是：应用通过 UTC Clock 取时间；JVM 与容器时区为 UTC（双保险）；JDBC URL 带 serverTimezone=UTC ；MySQL 会话时区为 UTC。

**练习 13-17 解答**　改造要点：（1） Order 是实体，不适合持有 Clock 字段，更好的做法是把当前时间作为 业务方法的参数传入： order.pay(LocalDateTime.now(clock)) ，由 Service 持有注入的 Clock，实体只负责 校验状态与记录时间。“下单 30 分钟后不能支付”的规则也可以放在 pay(LocalDateTime now) 中： now 不 早于 createdAt.plus(PAY\_TIMEOUT) 时抛出异常（按第 11 章的做法，抛出错误码为 ORDER\_STATUS\_INVALID

Java 后端开发完整自学教材 · 第一卷（下） 第 13 章 Optional 与日期时间 API

的 `BusinessException` ）。（2） `findById` 改为返回 `Optional<Product>` 后，调用方按业务分别改为 `orElseThrow` 或 `map` + `orElse` ；由于返回类型变了，编译器会帮你找出每一个需要修改的地方。（3）测试 时用 `Clock.fixed(base, ZoneOffset.UTC)` 下单，再分别用 `Clock.offset(fixed, Duration.ofMinutes(29))` 与 `Clock.offset(fixed, Duration.ofMinutes(30))` 支付，验证前者成功、后者被拒绝。（4）评审意见的核 心：原代码在 JVM 默认时区不是 UTC 的环境（开发机、修改过时区的服务器、未统一 TZ 的容器）中会写入 非 UTC 的时间，与数据库生成的时间混用就会出现 8 小时偏差；而且无法在不等待的情况下测试超时逻辑。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

**PHASE 2 · JAVA CORE · JAVA 核心**

## 第 14 章

# 文件 I/O、注解与反射：读懂框架的基础

_Chapter 14 · File I/O, Annotations & Reflection_

**本章学习目标**

- 使用 `Path` 与 `Files` 读写 UTF-8 文本文件、遍历和操作目录，并能根据 `NoSuchFileException` 排 查相对路径与工作目录问题。
- 区分字节流与字符流，解释缓冲流和 `InputStreamReader` 的作用，用 try-with-resources 正确关闭 资源。
- 解释序列化与反序列化，比较 Java 原生序列化与 JSON，说出原生序列化的安全风险和防御手段。
- 定义带属性的自定义注解，根据用途选择 `@Retention` 与 `@Target` ，并解释“注解本身不做任何 事”。
- 使用反射获取 `Class` 对象、字段、方法和构造器，完成创建对象、调用方法、读写私有字段，并评 估反射的代价与风险。
- 用注解加反射编写迷你测试框架和迷你校验器，用 JDK 动态代理为接口统一添加日志与计时。
- 手写一个能扫描组件、注入依赖、检测循环依赖的迷你 IoC 容器，并说清它与 Spring 的差距。
- 独立排查注解读不到、 `IllegalAccessException` 、 `NoSuchMethodException` 、 `InaccessibleObjectException` 等典型问题。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 3 章的字符编码与当前工作目录 `user.dir` ；第 7 章的封装、构造器与类初始化；第 8 章的接口、多态、record 与“组合根”；第 9 章的 `Map` ；第 11 章的异常与 try-with-resources； 第 12 章的 Lambda 与 Stream；第 13 章的 `Optional` 。
- **本章解决的问题**：程序怎样和文件打交道；对象怎样变成可以存储、传输的字节或文本；框架为什么 只凭几个注解，就能“自动”创建对象、调用方法、校验参数。答案是注解 + 反射 + 动态代理，它 们是 Spring、JUnit、Bean Validation、MyBatis 的共同地基。
- **后续应用**：第 15 章的类加载；第 18 章 Maven 的资源目录；第 26、31 章的 JSON 与 Jackson； 第 28 章 Spring IoC；第 29、39 章的 AOP 代理与 `@Transactional` ；第 33 章 MyBatis 的 Mapper 代理；第 34 章 Bean Validation；第 43 章的反序列化漏洞；第 44、45 章的 Redis 序列 化与缓存；第 48 章 JUnit 5。

**重要说明** **本章示例的运行方式** 14.1～14.6 节的示例大多是单文件程序，用第 3 章介绍的 ` java  `文件名`.java` 直接运行；需要用 `javap` 查看 `.class` 文件时，先用 `javac -d out` 编译。从 14.7 节开始，示例组织成一个带包结构的小项目， 源码放在 `src/com/example/minimall/` 下，编译和运行的方式与第 7 章 7.5.1 节相同：

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

**Shell**

```
javac -encoding UTF-8 -d out $(find src -name "*.java")java -cp out com.example.minimall.IocDemoApp
```

PowerShell 中把 `$(find src -name "*.java")` 换成 `(Get-ChildItem -Path src -Recurse -Filter`

`*.java).FullName` 。所有命令都在项目根目录（ `src` 和 `out` 所在的目录）执行，这一点在 14.1.4 节会 变得很重要。

### 14.1 File、Path 与 Files：读写文件的现代方式 MUST KNOW

### 14.1.1 后端为什么也要读写文件 MUST KNOW

后端的业务数据大多存在数据库里，但文件从来没有离开过后端工程师的日常：

- **导入导出**：运营用 Excel 整理好 500 个新商品，导出成 CSV 文件上传，后端逐行解析入库；财务每天早

上要下载前一天的订单报表。

- **配置与资源**： `application.yml` 、SQL 脚本、邮件模板、证书和密钥文件。
- **用户上传**：商品图片、营业执照照片，先落到磁盘或对象存储。
- **日志**：第 36 章的日志框架每秒都在往文件里追加内容。

更深的理由是：后面的 HTTP 请求体、文件上传、Redis 与消息队列中的数据，本质上都是“一串字节的读 写”，学扎实本节，理解它们会轻松得多。

### 14.1.2 Path：先描述“文件在哪里” MUST KNOW

Java 有两套文件 API：JDK 1.0 起就有的 `java.io.File` ，以及 JDK 7 引入的 NIO.2（ `java.nio.file` 包）， 核心是 `Path` （路径）与 `Files` （文件操作工具类）。新代码一律使用后者，原因在本节末尾对比。 `Path` 表示文件系统中的一个路径。它只是一个“地址”，**创建** `Path` **对象并不会检查文件是否存在**。常用操 作如下：

| **方法** | **作用** | **示例结果（Windows）** |
| --- | --- | --- |
| `Path.of("data", "products.csv")` | 按当前系统的分隔符拼出路径 | `data\products.csv` |
| `dir.resolve("products.csv")` | 在目录路径后面追加一段 | `data\products.csv` |
| `getFileName()` 、 `getParent()` | 取文件名、父路径 | `products.csv` 、 `data` |
| `toAbsolutePath()` | 转成绝对路径 | `C:\...\data\products.csv` |
| `normalize()` | 去掉多余的 . 和 `..` | `a/./b/../c` 变成 `a\c` |

`Path.of` 是 JDK 11 加入的写法，与旧的 `Paths.get` 等价。

**通俗理解** **绝对路径与相对路径**

绝对路径像完整的门牌地址“某某市某某路 1 号”，从哪里出发都能找到；相对路径像“出门左转第二

家”，结果取决于你站在哪里。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 回到 Java：Windows 上以盘符开头（如 C:\\ ）、Linux 和 macOS 上以根目录 / 开头的是绝对路径； 其余都是相对路径，JVM 会把它拼接在当前工作目录（系统属性 user.dir ）后面再去查找。第 3 章讲 过，当前工作目录是启动 java 命令时 Shell 所在的目录，而不是 .class 文件所在的目录。

## 14.1.3 Files：读写文本、判断存在、操作目录 MUST KNOW

### Files 提供一组静态方法，覆盖了日常的文件操作。下面的程序在 data 目录中生成一份商品 CSV （Comma-Separated Values，逗号分隔值）文件，再用三种方式读回来：

**FilesBasicsDemo.java** **Java**

import java.io.IOException; import java.nio.charset.StandardCharsets;

import java.nio.file.Files; import java.nio.file.Path;

import java.nio.file.StandardCopyOption; import java.nio.file.StandardOpenOption;

import java.util.List; import java.util.stream.Stream;

public class FilesBasicsDemo { public static void main(String\[\] args) throws IOException { Path dir = Path.of("data"); _// 相对路径：相对于当前工作目录_ Files.createDirectories(dir); _// 目录已存在也不会报错_ Path csv = dir.resolve("products.csv"); _// 拼接路径：data/products.csv_ System.out.println("路径：" + csv + "，文件名：" + csv.getFileName() + "，父目录：" + csv.getParent());

 System.out.println("绝对路径：" + csv.toAbsolutePath());

 String content = """ id,name,price,stock

 1,机械键盘,299.00,10 2,无线鼠标,99.00,0

 """; Files.writeString(csv, content, StandardCharsets.UTF\_8); _// 覆盖写入_ Files.writeString(csv, "3,显示器,1299.00,5\\n", StandardCharsets.UTF\_8, StandardOpenOption.APPEND); _// 追加写入_ System.out.println("存在？" + Files.exists(csv) + "，是目录？" + Files.isDirectory(csv) + "，大小：" + Files.size(csv) + " 字节");

 List\<String\> lines = Files.readAllLines(csv, StandardCharsets.UTF\_8); System.out.println("共 " + lines.size() + " 行，表头：" + lines.get(0));

 try (Stream\<String\> stream = Files.lines(csv, StandardCharsets.UTF\_8)) { long inStock = stream.skip(1) _// 跳过表头_ .map(line -\> line.split(","))

 .filter(cols -\> Integer.parseInt(cols\[3\]) \> 0) .count();

 System.out.println("有库存的商品：" + inStock + " 个"); }

 Path backup = Files.copy(csv, dir.resolve("products-backup.csv"), StandardCopyOption.REPLACE\_EXISTING);

 try (Stream\<Path\> files = Files.list(dir)) { _// 列出目录中的文件_ files.sorted().forEach(p -\> System.out.println(" " + p.getFileName())); }

 Files.delete(backup); System.out.println("删除备份后还存在？" + Files.exists(backup));

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射 }

```
}
```

在 `ch14` 目录下执行 `java FilesBasicsDemo.java` 。运行结果（为保护隐私，绝对路径的前半部分已改写为示 例路径）：

路径：`data\products.csv`，文件名：`products.csv`，父目录：`data` 绝对路径：`C:\Users\you\java-lab\ch14\data\products.csv`

存在？`true`，是目录？`false`，大小：` 90  `字节 共`  4  `行，表头：`id,name,price,stock`

有库存的商品：` 2  `个 `   products-backup.csv `

`   products.csv ` 删除备份后还存在？`false`

逐段来看：

- **创建目录**： `createDirectories` 会把不存在的各级父目录一起建好，目录已存在也不报错； `createDirectory` 只建一级，目录已存在时抛出 `FileAlreadyExistsException` 。
- **写入**： `writeString` 默认是“覆盖写”：文件不存在就创建，存在就清空后重写。要追加内容，需要传入 `StandardOpenOption.APPEND` 。
- **90 字节**：文件中有 57 个英文字母、数字、逗号和换行符，各占 1 字节；还有 11 个汉字，在 UTF-8 中 各占 3 字节，合计 57 + 33 = 90 字节。**字节数不等于字符数**，14.3 节会再次用到这个事实。
- **复制与删除**： `copy` 遇到目标文件已存在时默认抛异常， `REPLACE_EXISTING` 表示覆盖； `delete` 在文件不 存在时抛 `NoSuchFileException` ，不想报错就用 `deleteIfExists` 。此外还有 `move` （移动或重命名）等方 法。
- **遍历目录**： `list` 只列出一层， `walk` 会递归进入所有子目录，14.12 节的迷你 IoC 容器就用它找出包目 录下的 `.class` 文件。

三种读取方式的区别在于**一次把多少内容放进内存**：

| **方法** | **返回值** | **内存占用** | **适用场景** |
| --- | --- | --- | --- |
| `Files.readString(path)` | 整个文件一个 `String` | 与文件大小成正比 | 小文件：配置、模板 |
| `Files.readAllLines(path)` | `List<String>` | 与文件大小成正比 | 小文件，需要按下标访问某一行 |
| `Files.lines(path)` | 惰性的 `Stream<String>` | 只保留正在处理的行 | 大文件：日志分析、批量导入 |

用 `readAllLines` 读一个 2 GB 的日志文件，JVM 需要几 GB 的堆内存来存放这些字符串，很可能直接 `OutOfMemoryError` （第 15 章）； `lines` 则一次只处理一行，内存占用与文件大小无关。

**常见错误** **用完 Files.lines、list、walk 不关闭** 错误写法：

**Java**

` long count = Files.lines(csv).count();      `` //  `_流没有关闭，文件一直处于打开状态_

后果：这三个方法返回的 `Stream` 背后连着一个打开的文件或目录，每个未关闭的流都占用一个操作系 统文件句柄（File Handle）。偶尔一次看不出问题，但定时任务每分钟处理上百个文件时，句柄越积越

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 多，最终在 Linux 服务器上报出 Too many open files 。网络连接同样要占用句柄，到那时连新的 HTTP 请求都接不进来。

### 正确写法：放进 try-with-resources，用完自动关闭。

**Java**

try (Stream\<String\> lines = Files.lines(csv, StandardCharsets.UTF\_8)) { long count = lines.count();

}

### readString 、 readAllLines 、 writeString 会在方法内部自己关闭文件，不需要额外处理。

### 最后对比新旧两套 API。同样是删除一个不存在的文件：

**OldFileDemo.java（节选）** **Java**

File oldApi = new File("no-such.txt"); System.out.println("File.delete() 返回：" + oldApi.delete()); _// 失败只返回 false_ Files.delete(Path.of("no-such.txt")); _// 失败抛出带原因的异常_

### 运行结果：

File.delete() 返回：false Exception in thread "main" java.nio.file.NoSuchFileException: no-such.txt

...（省略 5 行 JDK 内部调用） at java.base/java.nio.file.Files.delete(Files.java:1153)

at OldFileDemo.main(OldFileDemo.java:10)

### File.delete() 只告诉你“失败了”，至于是文件不存在、没有权限还是被别的程序占用，一概不说； Files.delete 直接用异常类型说明原因。

| **对比项** | **java.io.File** | **Path + Files** |
| --- | --- | --- |
| 出错时 | 多数方法只返回 false 或 null | 抛出 NoSuchFileException 、 AccessDeniedException 等具体异常 |
| 字符集 | 读写要自己组装流 | 方法直接接收 Charset ，不传时固定为 UTF-8 |
| 功能 | 基础 | 复制、移动、遍历、文件属性、符号链接 |
| 相互转换 | file.toPath() | path.toFile() |

### 老代码和部分第三方库仍然使用 File ，需要时用 toPath() 、 toFile() 互相转换即可。

## 14.1.4 相对路径与工作目录 MUST KNOW

### 相对路径的坑，几乎每个初学者都会踩一次。

### 调试训练 在 IDEA 里能导入，换到命令行就 NoSuchFileException

### 现象（Symptom）：商品导入程序在 IDEA 中运行一切正常。同事进入编译输出目录 out ，执行 java

### CsvImportDemo ，程序立刻崩溃。

### 有 bug 的代码（Broken Code）：

**CsvImportDemo.java** **Java**

import java.io.IOException; import java.nio.charset.StandardCharsets;

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射 import java.nio.file.Files;

import java.nio.file.Path; import java.util.List;

public class CsvImportDemo { public static void main(String\[\] args) throws IOException {

 Path csv = Path.of("data/products.csv"); _// 相对路径_ List\<String\> lines = Files.readAllLines(csv, StandardCharsets.UTF\_8);

 System.out.println("导入商品 " + (lines.size() - 1) + " 个"); }

}

**错误信息（Error Message）**：在项目根目录运行时输出“导入商品 3 个”；在 out 目录运行时：

Exception in thread "main" java.nio.file.NoSuchFileException: data\\products.csv ...（省略 9 行 JDK 内部调用）

at java.base/java.nio.file.Files.readAllLines(Files.java:3405) at CsvImportDemo.main(CsvImportDemo.java:10)

**可能原因（Possible Causes）**：1. 文件确实不存在，或者文件名拼错了；2. 相对路径所基于的工作目 录和你以为的不一样；3. 没有读权限（那样抛出的会是 AccessDeniedException ）。 **排查过程（Investigation）**：1. 异常信息里只有 data\\products.csv ，没有盘符，说明这是相对路径， 先弄清它被解析成了哪个绝对路径。2. 在读取前临时加一行

System.out.println(csv.toAbsolutePath()); ：在项目根目录运行时是 ...\\ch14\\data\\products.csv ， 在 out 目录运行时变成了 ...\\ch14\\out\\data\\products.csv ，那里并没有这个文件。3. IDEA 默认把项 目根目录作为工作目录，可以在 Run → Edit Configurations 的 Working directory 一栏确认，这就是 “IDEA 里一切正常”的原因。

**根本原因（Root Cause）**：相对路径相对于当前工作目录解析，而工作目录取决于“从哪里启动程 序”，与源代码、 .class 文件放在哪里无关。

**修复（Fix）**：不要把与运行环境相关的路径硬编码成相对路径。让调用方把路径传进来，并在读取前把 绝对路径打印出来：

**Java**

Path csv = Path.of(args.length \> 0 ? args\[0\] : "data/products.csv"); System.out.println("读取文件：" + csv.toAbsolutePath()); _// 出问题时一眼看出去哪里找了_

**预防（Prevention）**：读写文件前把绝对路径写进日志；服务器上的导入目录、上传目录一律通过配置 项给出绝对路径（第 30 章的 @ConfigurationProperties ）；和程序一起发布的只读资源放进类路径， 见下面的“开发者思维”。

**开发者思维** **为什么 Spring Boot 项目不用文件路径读取自带的模板和配置？** 因为程序上线时会被打成一个 JAR 包（第 18、52 章）， src/main/resources 中的文件被压缩进了 JAR，服务器的文件系统上根本不存在一个叫 templates/order-mail.html 的文件，任何 Path 都找不 到它。

正确的做法是从**类路径（Classpath）**读取： getClass().getResourceAsStream("/templates/order- mail.html") 返回一个 InputStream ，无论资源在目录里还是在 JAR 里都能读到，Spring 把它封装成了 ClassPathResource （第 30 章）。经验法则：程序**自带的只读资源**走类路径；**运行时产生或由外部提供** **的文件**（上传、导入、导出）走配置好的绝对路径。

| Java 后端开发完整自学教材 · 第一卷（下） |  | 第 14 章 文件 I/O、注解与反射 |
| --- | --- | --- |
| **14.2 I/O 流体系概览**  | **SHOULD KNOW** |  |
| **14.2.1 流：按顺序流动的数据**  | **SHOULD KNOW** |  |

`Files.readString` 这类方法用起来很方便，但它们的底层都是“流”。流（Stream）是对“一串按顺序读写

的数据”的抽象：数据从数据源（文件、网络连接、内存中的数组）一点一点流进程序，或者从程序一点一点 流出去。注意，它与第 12 章的 Stream API 只是同名，两者没有关系。

**通俗理解** **水管**

把流想象成水管：水只能从一头流向另一头，只能按顺序接水，不能跳到中间取一杯。 `InputStream` 是 进水管， `OutputStream` 是出水管；接上过滤器（缓冲、解码），水管就有了新能力，这就是后面的“装 饰器”。

回到 Java：流按顺序、分批处理数据，所以能处理比内存大得多的数据，10 GB 的日志文件也能一行一 行读完。

Java 的 I/O 流按处理单位分成字节流和字符流两大家族，常用的类又可以一层套一层地组合起来。以读取一 个 UTF-8 文本文件为例，从下往上看，每一层都在下一层的基础上增加一种能力：

**BufferedReader** 字符流：缓冲，并提供按行读取的 readLine()

**InputStreamReader** 桥梁：按指定字符集把字节解码成字符

**FileInputStream** 字节流：从文件中读取原始字节

**磁盘上的文件** 操作系统保存的一串字节

写文件时方向相反，对应的是 `BufferedWriter` 、 `OutputStreamWriter` 和 `FileOutputStream` 。两大家族的区

别如下：

| **对比项** | **字节流** | **字符流** |
| --- | --- | --- |
| 顶层抽象类 | `InputStream` 、 `OutputStream` | `Reader` 、 `Writer` |
| 处理单位 | 字节（8 位） | 字符（ `char` ，16 位） |
| 是否涉及字符集 | 不涉及，原样搬运 | 必须按某种字符集编码、解码 |
| 典型数据 | 图片、压缩包、序列化数据、文件复制 | CSV、JSON、日志等文本 |

后端里字节流无处不在： `HttpServletRequest.getInputStream()` 读取请求体， `MultipartFile.getInputStream()` 读取上传的文件（第 31 章），14.4 节的对象序列化也是字节流。字符流 只是在字节流之上，加了一层“按字符集编解码”。

| Java 后端开发完整自学教材 · 第一卷（下） | 第 14 章 文件 I/O、注解与反射 |
| --- | --- |
| **14.2.2 缓冲流与装饰器 SHOULD KNOW** |  |
| **BufferDemo.java** | **Java** |

import java.io.BufferedOutputStream; import java.io.BufferedReader;

import java.io.FileInputStream; import java.io.FileOutputStream;

import java.io.IOException; import java.io.InputStreamReader;

import java.io.OutputStream; import java.nio.charset.StandardCharsets;

public class BufferDemo { static final int SIZE = 1\_000\_000; _// 写 100 万个字节_

 public static void main(String\[\] args) throws IOException { long start = System.nanoTime();

 try (OutputStream out = new FileOutputStream("raw.bin")) { _// 无缓冲_ for (int i = 0; i \< SIZE; i++) {

 out.write('A'); _// 每次都是一次系统调用_ }

 } System.out.println("FileOutputStream 逐字节写：" + elapsedMs(start) + " ms");

 start = System.nanoTime(); try (OutputStream out =

 new BufferedOutputStream(new FileOutputStream("buf.bin"))) { for (int i = 0; i \< SIZE; i++) {

 out.write('A'); _// 先写进 8 KB 内存缓冲区_ }

 } _// close 时自动 flush_ System.out.println("BufferedOutputStream 逐字节写：" + elapsedMs(start) + " ms");

 _// 字节流 → 字符流：InputStreamReader 按指定字符集把字节解码成字符_ try (BufferedReader reader = new BufferedReader(new InputStreamReader( new FileInputStream("data/products.csv"), StandardCharsets.UTF\_8))) { System.out.println("第一行：" + reader.readLine()); _// 按行读取_ }

 }

 static long elapsedMs(long start) { return (System.nanoTime() - start) / 1\_000\_000;

 } }

### 运行结果（笔者的 Windows 11 笔记本，耗时因机器而异）：

FileOutputStream 逐字节写：6741 ms BufferedOutputStream 逐字节写：43 ms

第一行：id,name,price,stock

### 同样写 100 万个字节，耗时相差 150 多倍：缓冲把 100 万次系统调用合并成了大约 123 次（1,000,000 ÷ 8,192）。要注意两点：

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

- **数据先进缓冲区**： `write` 返回时，数据可能还没有到达文件， `flush()` 或 `close()` 才会把缓冲区的内容 真正写出去。try-with-resources 关闭外层的 `BufferedOutputStream` 时，会先 flush，再关闭它包着的 `FileOutputStream` 。
- **一层包一层**：最后一段代码正是 14.2.1 节图中的三层结构。这种“用一个对象包住另一个同类对象、给它 增加功能”的设计叫装饰器模式（Decorator Pattern），第 56 章会专门讲；14.9 节的动态代理也是 “包一层”，只是目的不同。

这串三层嵌套可以简写成 `Files.newBufferedReader(path, StandardCharsets.UTF_8)` ，它返回的就是一个按 UTF-8 解码的 `BufferedReader` 。

**常见错误** **写完文件忘了关闭，文件是空的**

错误写法：

**Java**

`BufferedWriter writer = Files.newBufferedWriter(report, StandardCharsets.UTF_8);` `writer.write(`"订单日报：今日订单`  128  `笔` \n");       `` //  `_只写进了缓冲区_

` //  `_程序结束，从头到尾没有调用_`  close() `

后果：笔者实测，程序结束后 `report.txt` 的大小是 0 字节。数据还留在 JVM 的缓冲区里，进程退出时 没有人替你 flush。在生产环境里，它表现为“报表偶尔是空的”或者“日志最后几行丢了”。 正确写法：用 try-with-resources 包住 writer，关闭时自动 flush；需要在不关闭的情况下立刻落盘 时，显式调用 `writer.flush()` 。

### 14.2.3 try-with-resources 与 API 的选择 SHOULD KNOW

第 11 章讲过 try-with-resources：声明在 `try (...)` 中的资源，无论代码正常结束还是抛出异常都会被关 闭，多个资源按声明的相反顺序关闭。对装饰器链来说，只需要关闭最外层，它会依次关闭里面包着的流。

**最佳实践** **读写文件时按这个顺序挑选 API**

1. **小文本文件**： `Files.readString` 、 `Files.writeString` 、 `Files.readAllLines` ，一行搞定，内部自

动关闭。

2. **大文本文件或需要逐行处理**： `Files.lines` ，或者 `Files.newBufferedReader` 、 `Files.newBufferedWriter` ，配合 try-with-resources。
3. **二进制数据、复制、对接网络流**： `Files.newInputStream` 、 `Files.newOutputStream` ；复制可以用 `Files.copy` 或 `InputStream.transferTo` （JDK 9+）。
4. 只有对接老代码时才手工组装 `new BufferedReader(new InputStreamReader(...))` ，并且一定显式传

入字符集。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 14.3 字符编码再谈：读写文件时显式指定 UTF-8 MUST KNOW

## 14.3.1 字节变字符，必须知道字符集 MUST KNOW

### 第 3 章讲过：文件里存的只有字节。同一串字节，用不同的字符集（Charset）解码，得到的文字完全不同， 用错了就是乱码。每一个读写文本的 API，背后都在做编码（字符变字节）或解码（字节变字符），区别只在 于用哪个字符集：

| **API** | **不指定字符集时使用** |
| --- | --- |
| Files.readString 、 readAllLines 、 lines 、 newBufferedReader 、writeString | 固定 UTF-8，与 JDK 版本、操作系统无关 |
| FileReader 、 FileWriter 、 InputStreamReader 、 OutputStreamWriter | 默认字符集 |
| String.getBytes() 、 new String(bytes) 、 new Scanner(file) | 默认字符集 |

### 默认字符集（ Charset.defaultCharset() ）从 JDK 18 起统一为 UTF-8（第 3 章介绍的 JEP 400）；在 JDK

### 17 及以前，它跟随操作系统，简体中文 Windows 上是 GBK。也就是说，同一段不指定字符集的代码，在开 发机的 JDK 21 上一切正常，部署到仍在使用 JDK 17 的老服务器上，就可能读出乱码。

## 14.3.2 实验：读取一份 GBK 编码的 CSV MUST KNOW

### 现实中最常见的编码事故，是合作方提供的文件不是 UTF-8。下面模拟供应商在中文 Windows 上导出的 GBK 编码文件，再用三种方式读取它：

**CharsetDemo.java** **Java**

import java.io.IOException; import java.nio.charset.Charset;

import java.nio.charset.StandardCharsets; import java.nio.file.Files;

import java.nio.file.Path;

public class CharsetDemo { public static void main(String\[\] args) throws IOException {

 Charset gbk = Charset.forName("GBK"); String name = "机械键盘";

 System.out.println("UTF-8 编码 " + name.getBytes(StandardCharsets.UTF\_8).length + " 字节，GBK 编码 " + name.getBytes(gbk).length + " 字节");

 _// 模拟供应商在中文 Windows 上导出的 GBK 编码 CSV_ Path csv = Path.of("supplier-gbk.csv");

 Files.writeString(csv, "1,机械键盘,299.00\\n", gbk);

 try { _// 方式 1：Files 默认按 UTF-8 严格解码_ Files.readString(csv);

 } catch (IOException e) { System.out.println("readString 失败：" + e);

 } _// 方式 2：宽松解码，非法字节被替换成 U+FFFD（显示为 �），数据悄悄损坏_

 String broken = new String(Files.readAllBytes(csv), StandardCharsets.UTF\_8); System.out.print("按 UTF-8 宽松解码：" + broken);

 _// 方式 3：按文件真实的编码读取_ System.out.print("按 GBK 解码：" + Files.readString(csv, gbk));

 System.out.println("默认字符集：" + Charset.defaultCharset());

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射 }

```
}
```

运行结果：

` UTF-8  `编码`  12  `字节，` GBK  `编码`  8  `字节 ` readString  `失败：`java.nio.charset.MalformedInputException: Input length = 1`

按`  UTF-8  `宽松解码：`1,`��`е`����`,299.00` 按`  GBK  `解码：`1,`机械键盘`,299.00`

默认字符集：`UTF-8`

这几行输出值得逐一读懂：

- **字节数不同**：“机械键盘”在 UTF-8 中每字 3 字节、共 12 字节，在 GBK 中每字 2 字节、共 8 字节。用 错字符集，连字符的边界都对不上。
- **严格解码会报错**： `Files.readString` 、 `readAllLines` 遇到不符合 UTF-8 规则的字节，直接抛出 `MalformedInputException` ， `Input length = 1` 表示出错位置有 1 个字节无法构成合法字符。 `Files.lines` 是惰性的，遍历到坏数据那一行才失败，抛出包着同一个异常的 `UncheckedIOException` 。
- **宽松解码不报错**： `new String(bytes, UTF_8)` 把无法解码的字节替换成 U+FFFD（显示为 �）。更隐蔽 的是中间那个“е”：“械”的 GBK 编码 `D0 B5` 恰好也是合法的 UTF-8 序列，解出来是西里尔字母 е。 乱码里混着“看起来正常”的字符，肉眼很难发现数据已经损坏。
- **正确的方式**：知道文件的真实编码，就按它读取： `Files.readString(csv, Charset.forName("GBK"))` 。 怎样知道一个文件是什么编码？遗憾的是，无法从字节中百分之百可靠地推断出来。工程上的做法是：在接口 文档中约定导入文件必须是 UTF-8；上传页面允许用户选择编码；或者先用严格的 UTF-8 解码，失败时提示 “请将文件另存为 UTF-8 后重新上传”。从这个角度看，**严格解码抛异常是好事**：问题在导入的那一刻就暴 露，而不是让乱码悄悄写进数据库，几周后才被客服发现。

### 14.3.3 显式指定 UTF-8 的规则 MUST KNOW

**最佳实践** **读写文本时永远显式传入字符集** 即使在默认字符集已经是 UTF-8 的 JDK 21 上，也要写上 `StandardCharsets.UTF_8` ：

- 代码可能运行在更老的 JDK 上，公司里的存量项目很多还在 JDK 8、11、17；
- 显式写出来，读代码的人一眼就知道文件是什么编码，代码审查和静态检查工具也会对“依赖默认字 符集”的写法发出警告；
- 使用 `StandardCharsets` 常量而不是 `"UTF-8"` 字符串，既避免拼写错误，也避开了 `getBytes(String)` 声明的受检异常 `UnsupportedEncodingException` 。

**常见错误** **计算签名时用了不带字符集的 getBytes()** 错误写法：

**Java** ` //  `_支付回调验签：把参数拼成字符串，再计算_`  HMAC  `_签名_

`byte[] data = "orderNo=20260301083000123456789&amount=299.00&remark=`机械键盘"`.getBytes();`

后果： `getBytes()` 使用默认字符集。在 JDK 17 的中文 Windows 开发机上它是 GBK，在 Linux 服务 器上通常是 UTF-8。含中文的同一个字符串得到的字节不同，算出的签名也就不同，表现为“本地验签

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

通过，线上验签全部失败”，或者反过来。 正确写法：凡是参与签名、摘要、加密、网络传输的字节，一律显式指定字符集： `text.getBytes(StandardCharsets.UTF_8)` 。同理， `new String(bytes)` 要写成 `new String(bytes,` `StandardCharsets.UTF_8)` 。

| **14.4 序列化：对象 ⇄ 字节或文本**  | **MUST KNOW** |  |  |  |
| --- | --- | --- | --- | --- |
| **14.4.1 什么是序列化 MUST KNOW** | **14.4.1 什么是序列化 MUST KNOW** | **14.4.1 什么是序列化 MUST KNOW** | **14.4.1 什么是序列化 MUST KNOW** | **14.4.1 什么是序列化 MUST KNOW** |
| 内存中的对象是一张“引用图”：一个 `UserSession` |  对象引用着 `Long` | 、 | `String` |  对象，它们散落在堆的不同 |

位置，这些地址只在当前的 JVM 进程里有意义。要把对象写进文件、放进 Redis、通过网络发给另一台服务 器，必须先把它变成一串与内存地址无关的字节或文本，这一步叫序列化（Serialization）；接收方再按同样 的规则把字节或文本还原成对象，叫反序列化（Deserialization）。

**通俗理解** **搬家打包** 搬家时，衣柜没法整个塞进货车。你把它拆成木板装箱，在箱子上写好清单（序列化）；到了新家，照 着清单重新组装（反序列化）。组装出来的衣柜和原来的一模一样，但已经不是“原来那一件”；而且 清单的写法必须双方都看得懂。

回到技术：序列化格式就是那份清单。Java 原生序列化是只有 Java 看得懂的私有格式，JSON 是几乎 所有语言都看得懂的通用格式。反序列化得到的永远是一个新对象。

**Java 对象** 序列化 **字节或文本** 存储或传输 **文件、Redis、网络** 反序列化 **新的 Java 对象**

堆中的对象图 原生字节流、JSON 磁盘、缓存、HTTP、MQ 内容相同的新对象

后端里序列化无处不在：HTTP 接口收发 JSON（第 26、31 章）、对象存入 Redis（第 44 章）、发送 MQ 消息（第 46 章）、微服务之间的远程调用（第 58 章）。

### 14.4.2 Java 原生序列化：Serializable MUST KNOW

| 一个类只要实现 `java.io.Serializable` |  接口，它的对象就能被  | `ObjectOutputStream` |  写成字节、被 |  |
| --- | --- | --- | --- | --- |
| 化。 |  |  |  |  |
| `JavaSerializationDemo.java` |  |  |  | **Java** |

```
import java.io.ByteArrayInputStream;import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.InvalidClassException;
import java.io.ObjectInputFilter;import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;import java.io.Serial;
import java.io.Serializable;import java.util.HexFormat;
public class JavaSerializationDemo {
```

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 public static void main(String\[\] args) throws Exception { UserSession session = new UserSession(1001L, "alice", "836712"); ByteArrayOutputStream buffer = new ByteArrayOutputStream(); try (ObjectOutputStream out = new ObjectOutputStream(buffer)) { out.writeObject(session); _// 序列化：对象 → 字节_ }

 byte\[\] bytes = buffer.toByteArray(); System.out.println("序列化后共 " + bytes.length + " 字节，前 4 个字节：" + HexFormat.of().formatHex(bytes, 0, 4));

 try (ObjectInputStream in = new ObjectInputStream(new ByteArrayInputStream(bytes))) { UserSession copy = (UserSession) in.readObject(); _// 反序列化：字节 → 对象_ System.out.println("反序列化得到：" + copy); System.out.println("和原对象是同一个吗？" + (copy == session)); }

 _// 防御：只允许反序列化白名单中的类，!\* 表示拒绝其他所有类_ ObjectInputFilter filter =

 ObjectInputFilter.Config.createFilter("java.lang.\*;java.util.\*;!\*"); try (ObjectInputStream in =

 new ObjectInputStream(new ByteArrayInputStream(bytes))) { in.setObjectInputFilter(filter);

 in.readObject(); } catch (InvalidClassException e) {

 System.out.println("被过滤器拒绝：" + e); }

 } }

| class UserSession | implements Serializable { |  |  |  |
| --- | --- | --- | --- | --- |
| @Serial |  |  |  |  |
| private | static final long serialVersionUID =  | 1L | ; _//_  | _版本号：判断类是否兼容_ |
| private | final Long userId; |  |  |  |
| private | final String username; |  |  |  |
| private | transient String smsCode;  |  |  | _// transient：不参与序列化_ |

 UserSession(Long userId, String username, String smsCode) { this.userId = userId;

 this.username = username; this.smsCode = smsCode;

 }

 @Serial private void readObject(ObjectInputStream in)

 throws IOException, ClassNotFoundException { in.defaultReadObject();

 System.out.println(" readObject() 被调用：反序列化会执行类自己的代码"); }

 @Override public String toString() {

 return "UserSession{userId=" + userId + ", username=" + username + ", smsCode=" + smsCode + "}";

 } }

### 运行结果（用 javac -Xlint:all 编译没有任何警告）：

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射 序列化后共`  178  `字节，前`  4  `个字节：`aced0005`

`   readObject()  `被调用：反序列化会执行类自己的代码 反序列化得到：`UserSession{userId=1001, username=alice, smsCode=null}`

和原对象是同一个吗？`false` 被过滤器拒绝：`java.io.InvalidClassException: filter status: REJECTED`

要点如下：

- **魔数** `aced0005` ：原生序列化的数据总是以魔数（Magic Number） `AC ED` 和版本号 `00 05` 开头。在 Redis 中看到以 `\xac\xed\x00\x05` 开头的 key 或 value，就知道它是 Java 原生序列化的产物：Spring 的 `RedisTemplate` 没有配置序列化器时就会这样存（第 44 章会换成 JSON）。
- **178 字节**：数据里不仅有字段值，还有类名、字段名和类型等描述信息，所以比内容本身大得多。
- `transient` **与新对象**：被 `transient` 修饰的字段不参与序列化，反序列化后取默认值 `null` ，短信验证码 这类临时、敏感的数据不应被持久化；反序列化创建的是一个新对象， `==` 的结果是 `false` 。
- `readObject` **钩子**：类可以定义私有的 `readObject` 方法定制反序列化过程，输出表明它确实被调用了。 方法上的 `@Serial` （JDK 14）是一个注解，标明这个成员是给序列化机制使用的，提醒维护者不要随意改 名或删除，14.5 节会系统地讲注解。签名检查并不依赖它：编译时加上 `-Xlint:serial` （或 - `Xlint:all` ），javac 会检查 `readObject` 、 `serialVersionUID` 这类成员的修饰符和参数是否写对；而笔者 在 JDK 21 上实测，把方法名拼错成 `readObjekt` 并标上 `@Serial` ，javac 不会给出任何提示。
- `serialVersionUID` ：类的序列化版本号。没有显式声明时，JVM 根据类的结构（类名、字段、方法等） 计算出一个值，类一修改它就变了。笔者先用旧版本的 `CartSnapshot` 类把对象写进文件，再给类增加一 个字段后读取，得到（按页面宽度折行）：

```
Exception in thread "main" java.io.InvalidClassException: CartSnapshot; local class    incompatible: stream classdesc serialVersionUID = -5584205632550416565, local
    class serialVersionUID = -4043257165305945429
```

这就是“新版本上线后，Redis 里的旧缓存全部读不出来”的经典事故。显式声明 `serialVersionUID = 1L` 可以让增加字段这类兼容修改继续工作，但更根本的办法是：需要长期保存、跨版本读取的数据，不要使用原 生序列化。

### 14.4.3 原生序列化的安全风险 MUST KNOW

**警告** **永远不要对不可信的数据做原生反序列化** 上面的输出揭示了一个危险的事实：**反序列化会执行代码**。 `ObjectInputStream.readObject()` 按照字节 流中写的类名去加载类、创建对象，并调用这些类的 `readObject` 等方法。字节流由谁构造，就由谁决 定创建哪些类的对象。

攻击者不需要把恶意代码发给你，他只需要在你的类路径上找到一些在 `readObject` 中会做“危险动 作”的类，把它们像积木一样拼成一条调用链，这种链叫 Gadget Chain。2015 年，研究人员公开了一 条基于 Apache Commons Collections 的调用链，WebLogic、JBoss、Jenkins 等大量 Java 产品因为 对外暴露了原生反序列化入口，可以被远程执行任意命令。OWASP Top 10 也把不安全的反序列化列为 高危风险（2021 版归入 A08“软件和数据完整性失败”，第 43 章详解）。

防御手段，按优先级排列：

1. **不用**：对外接口、缓存、消息一律使用 JSON 等不包含“类名指令”的格式。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

2. **非用不可时加过滤器**：JDK 9 起（JEP 290）可以用 `ObjectInputFilter` 设置白名单。示例中的 `"java.lang.*;java.util.*;!*"` 只放行这两个包中的类， `UserSession` 在读取类描述时就被拒绝， 它的 `readObject()` 根本没有机会执行；JDK 17 又增加了按上下文选择过滤器的能力（JEP 415）。
3. **及时升级依赖**：已知的调用链大多存在于老版本的第三方库中。

### 14.4.4 JSON：后端的通用语言 MUST KNOW

JSON（JavaScript Object Notation）是一种文本格式，几乎所有编程语言都能读写它。Java 中最常用的 JSON 库是 Jackson，Spring Boot 默认用它把 Controller 的返回值转成 JSON（第 31 章）。使用 Jackson 需要引入它的 jar 包，学完第 18 章的 Maven 就能运行下面的代码，这里先看核心的几行，以及笔者用 Jackson 2.21（Spring Boot 3.5.16 管理的版本）运行的结果：

`JsonPreviewDemo.java`**（节选）** **Java** `record` `ProductResponse(Long id, String name, BigDecimal price, int stock) { }`

`ObjectMapper mapper = new` ` ObjectMapper();                 `` // Jackson  `_的核心类_ `var product = new` `ProductResponse`(`1L`, "机械键盘", `new` `BigDecimal`(`"299.00"), 10);`

` String json = mapper.writeValueAsString(product);         `` //  `_序列化：对象_`  → JSON  `_文本_ ` ProductResponse copy = mapper.readValue(json, ProductResponse.class);    `` //  `_反序列化_

运行结果（第一行末尾的字节数由程序计算后附加）：

`{"id":1,"name":"`机械键盘`","price":299.00,"stock":10}`（` 56  `字节） `ProductResponse[id=1, name=`机械键盘`, price=299.00, stock=10]`

同样一个 `ProductResponse` ，笔者改用原生序列化（给 record 加上 `implements Serializable` ），得到的是 487 字节人类读不懂的二进制数据；JSON 只有 56 字节，打开就能看懂。Jackson 是怎么知道 record 有哪 些字段、该调用哪个构造器的？它在运行时用反射读取了类的结构，14.7 节你就会亲手做同样的事情。

| **对比项** | **Java 原生序列化** | **JSON** |
| --- | --- | --- |
| 可读性 | 二进制，人看不懂 | 文本，可以直接阅读和调试 |
| 跨语言 | 只有 Java 能读 | 几乎所有语言都支持 |
| 体积（本节示例） | 487 字节 | 56 字节 |
| 安全性 | 由字节流决定创建哪些类，风险高 | 由接收方代码决定目标类型，风险低 |
| 版本兼容 | 依赖 `serialVersionUID` ，容易失效 | 增删字段通常可以兼容 |

**开发者思维** **JSON 就一定安全吗？** 不一定。风险的根源不在于二进制还是文本，而在于“由数据来决定创建哪个类”。Jackson 的默认类 型（Default Typing）功能和 Fastjson 的 autoType 功能，都允许在 JSON 中写一个类名、让库去创建 这个类的对象，它们都曾经是严重漏洞的来源。所以原则只有一条：**目标类型由你的代码决定** （ `readValue(json, ProductResponse.class)` ），永远不要让外部输入指定要创建哪个类。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 14.5 注解是什么 MUST KNOW

### 14.5.1 贴在代码上的标签 MUST KNOW

你已经写过很多次 `@Override` ，也在第 8 章的预览中见过 `@Component` 、 `@Service` 。这些以 @ 开头的东西叫

注解（Annotation）：附加在类、方法、字段、参数等程序元素上的元数据（Metadata，即“描述数据的数 据”）。

**通俗理解** **快递箱上的“易碎品”标签**

快递箱上贴着一张“易碎品”标签。标签本身不会保护箱子，是分拣员看到标签后，才决定轻拿轻放； 如果分拣员根本不看标签，贴了也是白贴。

回到 Java：注解就是那张标签，它本身不包含任何逻辑，**必须有一个“读者”读取它、并据此采取行**

**动**，注解才会产生效果。

注解的读者有三类：

| **读者** | **什么时候读** | **例子** |
| --- | --- | --- |
| 编译器 | 编译时 | `@Override` ：检查方法是否真的重写了父类方法 |
| 注解处理器（AnnotationProcessor） | 编译时，可以生成新代码 | Lombok 的 `@Getter` （第 30 章）、MapStruct |
| 框架，通过反射 | 运行时 | Spring 的 `@Component` 、JUnit 的 `@Test` 、Bean Validation的 `@NotBlank` |

本章的重点是第三类：在运行时由框架通过反射读取的注解。

### 14.5.2 四个常用的内置注解 MUST KNOW

`@Override` ：第 8 章已经用过。方法名拼错、参数列表不一致时编译失败，它只给编译器看。

`@Deprecated` ：标记过时的 API。 `since` 说明从哪个版本开始过时， `forRemoval = true` 表示将来会被删除：

`DeprecatedDemo.java`**（节选）** **Java**

`class` `PriceCalculator` { ` /**  ``@deprecated` _金额不能用_`  double `_，请改用 {_`@link``  #discount(java.math.BigDecimal)} */ ` `@Deprecated(since = "1.2", forRemoval = true)`

```
    double discount(double price) {        return price * 0.9;
```

 } `// ……`_另有一个参数为_`  BigDecimal  `_的_`  discount  `_方法，省略_

```
}
```

在 `main` 方法中调用 `calc.discount(100.0)` ， `javac DeprecatedDemo.java` 的输出（第一行按页面宽度折

行）：

` DeprecatedDemo.java:4:  `警告` : [removal] PriceCalculator  `中的`  discount(double) ` 已过时, 且标记为待删除

`         System.out.println(calc.discount(100.0));            //  `调用了过时方法

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射 ^

` 1  `个警告

编译仍然成功，只是给出警告，英文环境下为 `warning: [removal] discount(double) in PriceCalculator` `has been deprecated and marked for removal` 。去掉 `forRemoval = true` 后，默认只给一条汇总提示“注: DeprecatedDemo.java使用或覆盖了已过时的 API。”，加上 `-Xlint:deprecation` 才显示详情。升级 Spring Boot 等框架时留意这些警告，能提前发现下一个大版本会删除哪些 API。

`@FunctionalInterface` ：第 12 章讲 Lambda 时用过。标在接口上，让编译器检查它是否恰好只有一个抽象 方法。给一个有两个抽象方法的接口加上它，编译失败：“错误: 意外的 @FunctionalInterface 批注……在 接口 PriceRule 中找到多个非覆盖抽象方法”，英文为 `Unexpected @FunctionalInterface annotation` 。注 意，中文版的 javac 把 annotation 译作“批注”，搜索资料时用英文原文更方便。

`@SuppressWarnings` ：让编译器对指定类别的警告保持沉默，例如第 10 章的 `@SuppressWarnings("unchecked")` 。它应该加在尽可能小的范围上（一个局部变量或一个方法，而不是整个 类），并且要先确认警告确实无害，否则就是在掩盖问题。

此外还有 14.4 节见过的 `@Serial` ，以及用于可变参数方法的 `@SafeVarargs` 。

### 14.5.3 使用注解的语法 MUST KNOW

注解可以有属性（Attribute，也叫元素 Element），使用时以“名字 = 值”的形式赋值。下面每一行都是一 个独立的用法示例：

**Java**

`@Deprecated(since = "1.2", forRemoval = true)` ` //  `_多个属性：名字 = 值_

| `@SuppressWarnings({"unchecked", "rawtypes"})` | ` //  `_数组属性用花括号_ |
| --- | --- |
| `@SuppressWarnings("unchecked")` | ` //  `_数组只有一个元素时可省略花括号_ |
| `@GetMapping("/api/products/{id}")` | ` //  `_只给_`  value  `_赋值时可省略_`  "value =" ` |
| `@RequestParam(defaultValue = "1")` | ` //  `_其余属性都使用默认值_ |
| 几条规则： |  |
| 法（第 31 章）。 |  |
| 型前面，例如 `List<@NotBlank String>` | 。具体能写在哪里，由 14.6.3 节的 `@Target` 决定。 |
| **14.6 元注解与自定义注解**  | **MUST KNOW** |
| **14.6.1 定义一个注解 MUST KNOW** |  |
| `@OperationLog` ： |  |
| `OperationLog.java` | **Java** |

```
import java.lang.annotation.Documented;import java.lang.annotation.ElementType;
```

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

import java.lang.annotation.Retention; import java.lang.annotation.RetentionPolicy;

import java.lang.annotation.Target;

@Retention(RetentionPolicy.RUNTIME) _// 14.6.2：保留到运行时_ @Target(ElementType.METHOD) _// 14.6.3：只能用在方法上_

@Documented _// 14.6.4：出现在 Javadoc 中_ public @interface OperationLog {

 String value(); _// 操作名称，必填_ boolean logArgs() default true; _// 是否记录参数，有默认值，可以不写_

}

### 使用时写成 @OperationLog("创建订单") 或 @OperationLog(value = "修改价格", logArgs = false) 。

### 贴在注解定义上的注解叫元注解（Meta-annotation）， @Retention 、 @Target 、 @Documented 、

### @Inherited 都是 JDK 提供的元注解。定义属性时要注意：

- 属性的写法像一个无参方法， default 给出默认值；没有默认值的属性，使用时必须赋值。
- 属性的类型只能是基本类型、 String 、 Class 、枚举、其他注解，以及它们的一维数组。写成 Integer

### value(); 会编译失败：“错误: 批注接口元素的类型无效”，英文为 invalid type for annotation interface element 。

- 默认值不能是 null 。需要表示“没有设置”时，通常用空字符串或者一个特殊值，例如 Spring @Component 的 value 默认值就是 "" 。

## 14.6.2 @Retention：注解能活到什么时候 MUST KNOW

### @Retention 决定注解保留到哪个阶段，取值是枚举 RetentionPolicy 的三个常量：

### .java 源文件

SOURCE 注解只存在于这里，编译后被丢弃

javac 编译

### .class 文件

CLASS 注解保留到这里，但 JVM 加载类时不把它交给反射

类加载

### JVM 运行时

只有 RUNTIME 注解能通过反射读取

### 用一个实验看清三者的区别：

**RetentionDemo.java** **Java**

import java.lang.annotation.Retention; import java.lang.annotation.RetentionPolicy;

import java.util.Arrays;

| @Retention(RetentionPolicy.SOURCE) | _//_  | _只存在于源代码中_ |
| --- | --- | --- |
| @interface SourceTag { } |  |  |
| @Retention(RetentionPolicy.CLASS) | _//_  | _保留到 .class 文件，也是默认值_ |
| @interface ClassTag { } |  |  |
| @Retention(RetentionPolicy.RUNTIME) | _//_  | _保留到运行时，反射能读到_ |

@interface RuntimeTag {

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 String value(); }

@SourceTag @ClassTag

@RuntimeTag("order-service") public class RetentionDemo {

 public static void main(String\[\] args) { Class\<RetentionDemo\> type = RetentionDemo.class;

 System.out.println("运行时读到：" + Arrays.toString(type.getAnnotations())); System.out.println("有 ClassTag 吗？" + type.isAnnotationPresent(ClassTag.class)); RuntimeTag tag = type.getAnnotation(RuntimeTag.class);

 System.out.println("value = " + tag.value() + "，注解对象：" + tag.getClass()); }

}

### 先编译、运行，再用 javap -v 查看生成的 class 文件：

**Shell**

javac -encoding UTF-8 -d out RetentionDemo.java java -cp out RetentionDemo

javap -v -cp out RetentionDemo

### 运行结果：

运行时读到：\[@RuntimeTag("order-service")\] 有 ClassTag 吗？false

value = order-service，注解对象：class $Proxy1

### javap -v 输出中靠近末尾的几行（其后还有 BootstrapMethods 等内容，这里省略）：

SourceFile: "RetentionDemo.java" RuntimeVisibleAnnotations:

 0: #76(#54=s#77) RuntimeTag(

 value="order-service" )

RuntimeInvisibleAnnotations: 0: #79()

 ClassTag

三个注解贴在同一个类上，命运各不相同： SourceTag 在 class 文件中完全找不到（在 javap -v 的输出中搜 索 SourceTag ，一处也没有）； ClassTag 被写进了名为 RuntimeInvisibleAnnotations （运行时不可见的注 解）的属性中，反射读不到；只有 RuntimeTag 位于 RuntimeVisibleAnnotations 中，能被 getAnnotation 读出来。

| **保留策略** | **保留到** | **谁会读它** | **例子** |
| --- | --- | --- | --- |
| SOURCE | 源代码 | 编译器、注解处理器 | @Override 、 @SuppressWarnings 、Lombok 的 @Getter |
| CLASS （默认值） | .class 文件 | 字节码分析、增强工具 | 日常开发中很少直接使用 |
| RUNTIME | 运行时 | 框架通过反射读取 | @Deprecated 、 @FunctionalInterface 、 @Component 、 @Test 、@NotBlank |

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

**深入原理** **运行时拿到的注解对象是什么？** **ADVANCED**

`@interface` 定义的其实是一种特殊的接口，它自动继承 `java.lang.annotation.Annotation` ，每个属性

就是接口中的一个抽象方法。那么 `tag.value()` 调用的是谁的实现？输出中的 `class $Proxy1` 给出了 答案：JDK 解析注解时，用 14.9 节将要学习的**动态代理**生成了一个实现 `RuntimeTag` 接口的对象， `value()` 的返回值来自 class 文件中 `RuntimeVisibleAnnotations` 记录的数据。另外，注解的 `toString()` 会把非 ASCII 字符转义成 `\uXXXX` 的形式，下面的调试训练中就会看到。

### 14.6.3 @Target：注解能贴在哪里 MUST KNOW

`@Target` 用枚举 `ElementType` 限定注解的使用位置，不写时几乎可以用在所有声明上：

| `ElementType` | **位置** | **例子** |
| --- | --- | --- |
| `TYPE` | 类、接口、枚举、record | `@Component` 、 `@RestController` |
| `FIELD` | 字段（包括 record 组件对应的字段） | `@NotBlank` 、字段上的 `@Autowired` |
| `METHOD` | 方法 | `@Test` 、 `@GetMapping` 、 `@Transactional` |
| `PARAMETER` | 方法参数 | `@PathVariable` 、 `@RequestBody` |
| `CONSTRUCTOR` | 构造器 | 有多个构造器时的 `@Autowired` |
| `ANNOTATION_TYPE` | 注解定义 | `@Retention` 、 `@Target` 自己 |
| `TYPE_USE` | 任何使用类型的地方 | `List<@NotBlank String>` |

把只允许用在方法上的 `@OperationLog` 贴到类上，编译器会拒绝：

` TargetDemo.java:9:  `错误: 批注接口不适用于此类型的声明 `@OperationLog("`订单服务` ")          //  `只允许用在方法上，却用在了类上

^ ` 1  `个错误

英文为 `annotation interface not applicable to this kind of declaration` 。 `@Target` 的价值就在这里：

用错位置的注解在编译期就会暴露，而不是在运行时被框架悄悄忽略。

### 14.6.4 @Documented、@Inherited 与 @Repeatable SHOULD KNOW

- `@Documented` ：用 javadoc 生成 API 文档时，把这个注解也写进文档。
- `@Inherited` ：让子类“继承”父类上的这个注解。它的规则很窄：只对**类上的**注解有效，只沿**父类**向下传 递；接口上的注解、方法上的注解都不会被继承，练习 14-7 会让你亲手验证。Spring 的 `@Transactional` 就带有 `@Inherited` 。
- `@Repeatable` （JDK 8） **ADVANCED** ：允许同一个注解在同一位置出现多次。例如 Bean Validation 的

`@NotBlank` 是可重复的，可以针对不同的校验分组各写一个。

### 14.6.5 组合注解：@Service 为什么等于 @Component SHOULD KNOW

注解也可以贴在另一个注解上。用 `javap -v` 查看 Spring 6.2 中 `@Service` 的 class 文件，它身上有四个注

解，整理成 Java 源码相当于：

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

**Java**

@Target(ElementType.TYPE) @Retention(RetentionPolicy.RUNTIME)

@Documented @Component _// 关键：@Service 自己被 @Component 标记_ public @interface Service {

 _// value 属性省略_ }

@RestController 同理，它被 @Controller 和 @ResponseBody 标记。不过 Java 语言本身并不认为“贴了 @Service 就等于贴了 @Component ”：笔者实测，对一个只标了 @Service 的类调用 isAnnotationPresent(Component.class) ，结果是 false ，而 Spring 的 AnnotatedElementUtils.hasAnnotation(type, Component.class) 返回 true 。Spring 多做了一步：读到一个 注解后，继续读取这个注解身上的注解，层层向上查找。这种由多个注解组合而成的注解叫组合注解 （Composed Annotation），第 30 章的 @SpringBootApplication 就是典型。 最后来看自定义注解最常见的一个坑。

### 调试训练 加了 @OperationLog，操作日志却一条都没有

### 现象（Symptom）：给 createOrder 方法加上了 @OperationLog("创建订单") ，负责记录日志的代码

### 却从来没有输出过“\[操作日志\] 创建订单”，也没有任何报错。

### 有 bug 的代码（Broken Code），用 main 方法模拟框架读取注解的过程：

**OperationLogDemo.java** **Java**

import java.lang.annotation.ElementType; import java.lang.annotation.Target;

import java.lang.reflect.Method;

@Target(ElementType.METHOD) @interface OperationLog { _// 定义注解时忘了写 @Retention_ String value();

}

class OrderService { @OperationLog("创建订单")

 public void createOrder() { System.out.println("执行 createOrder()");

 } }

public class OperationLogDemo { public static void main(String\[\] args) throws Exception { Method method = OrderService.class.getMethod("createOrder"); OperationLog log = method.getAnnotation(OperationLog.class); _// 读取注解_ System.out.println("读取到的注解：" + log);

 if (log != null) { System.out.println("\[操作日志\] " + log.value()); }

 method.invoke(new OrderService()); }

}

### 错误信息（Error Message）：没有异常，只是输出里少了日志：

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射 读取到的注解：`null`

执行`  createOrder() `

**可能原因（Possible Causes）**：1. 读取注解的代码根本没有执行；2. 读取的不是同一个方法，例如注 解加在实现类上，读取的却是接口中的方法；3. 注解在运行时根本不存在。

**排查过程（Investigation）**：1. 在 `getAnnotation` 那一行打断点，确认代码执行了， `method` 也正是 `OrderService.createOrder` ，排除前两个原因。2. 返回值为 `null` ，说明反射在这个方法上找不到注 解。3. 用 `javac -d out` 编译后执行 `javap -v -cp out OrderService` ， `createOrder` 方法下只有 `RuntimeInvisibleAnnotations` ，没有 `RuntimeVisibleAnnotations` 。4. 回到注解定义，发现没有写 `@Retention` 。

**根本原因（Root Cause）**：不写 `@Retention` 时，保留策略默认是 `CLASS` ：注解被写进了 class 文件， 但 JVM 加载类时不把它交给反射， `getAnnotation` 只能返回 `null` 。整个过程没有任何编译错误或运行 时异常，这正是它难查的原因。

**修复（Fix）**：

**Java**

`@Retention(RetentionPolicy.RUNTIME)` ` //  `_运行时要读取的注解必须写这一行_ `@Target(ElementType.METHOD)`

```
@interface OperationLog {    String value();
}
```

补上 `import java.lang.annotation.Retention;` 和 `import java.lang.annotation.RetentionPolicy;` 后重新运行：

读取到的注解：`@OperationLog("\u521b\u5efa\u8ba2\u5355")` \[操作日志\] 创建订单

执行`  createOrder() `

第一行中的中文被注解的 `toString()` 转义成了 `\uXXXX` ，这是正常现象， `value()` 返回的仍是“创建 订单”。

**预防（Prevention）**：只要注解需要在运行时被读取，就必须写 `@Retention(RetentionPolicy.RUNTIME)` ；把 `@Retention` 、 `@Target` 、 `@Documented` 当作自定义注解的 固定模板；为读取注解的代码写单元测试（第 48 章），断言 `getAnnotation` 的结果不是 `null` 。

### 14.7 反射 Reflection：在运行时“看穿”一个类 MUST KNOW

### 14.7.1 反射是什么，框架为什么离不开它 MUST KNOW

到目前为止，你调用一个方法，必须在写代码时就知道类名和方法名，例如 `product.decreaseStock(3)` 。编 译器检查这个方法确实存在、参数类型正确，然后才生成字节码。

现在换个角度：假如你是 Spring 的作者。Spring 诞生于二十多年前，不可能知道今天有一个叫 `OrderService` 的类，可它启动时偏偏要创建你的 `OrderService` 、把 `ProductRepository` 传进构造器。框架 面对的是**写框架时还不存在的类**，只能在运行时根据扫描到的类名或配置中的字符串，现场“了解”这个类长 什么样，再去创建对象、调用方法。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

反射（Reflection）就是 Java 提供的这种能力：**在运行时获取类的结构信息（字段、方法、构造器、注** **解），并动态地创建对象、调用方法、读写字段**。

**通俗理解** **X 光机** 平时你只能从外面使用一个对象：按它公开的按钮（public 方法）。反射像一台 X 光机，能看清对象内 部有哪些零件（字段）、哪些开关（方法），甚至能伸手进去拨动内部的开关（调用私有方法、修改私 有字段）。

回到 Java：反射的入口是 `Class` 对象，通过它拿到 `Field` 、 `Method` 、 `Constructor` ，再读写字段、调 用方法、创建实例。能力越大，代价和风险也越大（14.7.6 节）。

其实你已经用过反射：第 7 章用 `Modifier.isFinal` 检查类是否为 final，第 9 章用 `getDeclaredField("table")` 窥探 HashMap 的内部数组。反射 API 的整体结构如下：

Class 对象 例如 Product.class

Field 字段 Method 方法 Constructor 构造器 Annotation 注解

get 与 set invoke newInstance 读写字段值 调用方法 创建对象

图中只画了类上的注解； `Field` 、 `Method` 、 `Constructor` 也有 `getAnnotation` 方法，读取各自身上的注解。 从本节开始，示例都围绕下面这个 `Product` 展开。它是第 7 章 7.10.3 节 `Product` 的精简版，只保留本章用 到的成员：

`src/com/example/minimall/entity/Product.java` **Java** `package com.example.minimall.entity;`

```
import java.math.BigDecimal;import java.util.Objects;
```

` /** 7.10.3  `_节_`  Product  `_的精简版：只保留本章用到的成员。_`  */ ` `public` `class` `Product` {

```
    private Long id;
    private String name;
    private BigDecimal price;    private int stock;
```

 `public` ` Product() {                                    `` //  `_供框架通过反射创建对象_ }

 `public` `Product(String name, BigDecimal price, int stock) {` ` this.name = Objects.requireNonNull(name, "name  `不能为空"`);`

```
        this.price = requirePrice(price);
```

| Java 后端开发完整自学教材 · 第一卷（下） |  | 第 14 章 文件 I/O、注解与反射 |
| --- | --- | --- |
| if (stock \< 0) { |  |  |
| throw new IllegalArgumentException("库存不能为负数：" |  + stock); |  |

 } this.stock = stock;

 }

 public void changePrice(BigDecimal newPrice) { this.price = requirePrice(newPrice); }

| public | void decreaseStock(int quantity) { |  |  |
| --- | --- | --- | --- |
| if |  (quantity \<= 0) { |  |  |
|  | throw new IllegalArgumentException("扣减数量必须大于 0 | ：" |  + quantity); |

 } if (quantity \> stock) { throw new IllegalStateException("库存不足：" + name + " 剩余 " + stock + "，需要 " + quantity); }

 stock -= quantity; }

| public | void setId(Long id) { |  |  |  |
| --- | --- | --- | --- | --- |
| if ( | this.id != null) { |  |  |  |
|  | throw new IllegalStateException("id  | 已存在，不能修改：" |  +  | this.id); |

 } this.id = id;

 }

 public Long getId() { return id; } public String getName() { return name; } public BigDecimal getPrice() { return price; } public int getStock() { return stock; }

 @Override public String toString() { return "Product{id=" + id + ", name=" + name + ", price=" + price + ", stock=" + stock + "}"; }

| private |  | static BigDecimal requirePrice(BigDecimal price) { |
| --- | --- | --- |
| if |  |  (price == null \|\| price.signum() \< 0) { |
|  |  | throw new IllegalArgumentException("价格不能为空或负数：" + price); |

 } return price;

 } }

## 14.7.2 Class 对象：反射的入口 MUST KNOW

### JVM 每加载一个类，就在内存中为它创建一个 java.lang.Class 对象，记录这个类的全部结构信息（类加载

### 的过程见第 15 章）。同一个类加载器加载的同一个类，只有一个 Class 对象。获取它有三种方式：

**src/com/example/minimall/reflect/ClassObjectDemo.java** **Java**

package com.example.minimall.reflect;

import com.example.minimall.entity.Product;

public class ClassObjectDemo { public static void main(String\[\] args) throws ClassNotFoundException {

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 Class\<Product\> c1 = Product.class; _// 方式 1：类名.class_ Class\<? extends Product\> c2 = new Product().getClass(); _// 方式 2：getClass()_ Class\<?\> c3 = Class.forName("com.example.minimall.entity.Product"); _// 方式 3_

 System.out.println("getName：" + c1.getName()); System.out.println("getSimpleName：" + c1.getSimpleName());

 System.out.println("是同一个 Class 对象吗？" + (c1 == c2 && c2 == c3)); System.out.println(int.class + "，" + String\[\].class.getName());

 Class.forName("com.example.minimall.entity.Prodcut"); _// 类名拼错了_ }

}

### 运行结果（异常信息按页面宽度折行）：

getName：com.example.minimall.entity.Product getSimpleName：Product

是同一个 Class 对象吗？true int，\[Ljava.lang.String;

Exception in thread "main" java.lang.ClassNotFoundException: com.example.minimall.entity.Prodcut

...（省略 6 行 JDK 内部调用） at com.example.minimall.reflect.ClassObjectDemo.main(ClassObjectDemo.java:16)

| **方式** | **需要什么** | **特点** | **典型使用者** |
| --- | --- | --- | --- |
| Product.class | 编译时就知道这个类 | 最安全，不会抛异常，不会触发类初始化 | 自己写的代码，如getBean(OrderService.class) |
| obj.getClass() | 一个对象 | 得到对象的**运行时类型**（第 8 章） | 通用工具：日志、 toString |
| Class.forName("全限定名") | 一个字符串 | 类名可以来自配置或扫描；默认会初始化类 | 框架、老式 JDBC 代码加载驱动（第 25章） |

### 几点补充：

- 基本类型和数组也有 Class 对象： int.class 、 String\[\].class ，数组类名 \[Ljava.lang.String; 是 JVM 内部的类型描述符写法。
- Class.forName(name) 会初始化类，即执行它的静态代码块（第 7 章 7.6.3 节）， Product.class 则不 会。只想加载、不想初始化时，用三参数的 Class.forName(name, false, classLoader) ，14.12 节的迷 你容器就是这样做的（练习 14-6）。
- 类名写错时抛出受检异常 ClassNotFoundException ，先检查全限定名，再检查类路径（第 7 章 7.5.1 节、 第 18 章）。

## 14.7.3 获取字段、方法和构造器 MUST KNOW

### 拿到 Class 对象后，就可以列出类的成员：

**src/com/example/minimall/reflect/ReflectionInspectDemo.java** **Java**

package com.example.minimall.reflect;

import com.example.minimall.entity.Product;

import java.lang.reflect.Executable; import java.lang.reflect.Field;

import java.lang.reflect.Method;

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

import java.lang.reflect.Modifier; import java.util.Arrays;

import java.util.Comparator; import java.util.stream.Collectors;

public class ReflectionInspectDemo { public static void main(String\[\] args) {

 Class\<Product\> type = Product.class;

 System.out.println("== getDeclaredFields()：本类声明的全部字段"); for (Field f : type.getDeclaredFields()) {

 System.out.println(" " + Modifier.toString(f.getModifiers()) + " " + f.getType().getSimpleName() + " " + f.getName()); }

 System.out.println("getFields() 只返回 public 字段：" + type.getFields().length);

 System.out.println("== getDeclaredMethods()（顺序不固定，这里按名称排序）"); Arrays.stream(type.getDeclaredMethods())

 .sorted(Comparator.comparing(Method::getName)) .forEach(m -\> System.out.println(" " + Modifier.toString( m.getModifiers()) + " " + m.getReturnType().getSimpleName() + " " + m.getName() + params(m))); int publicMethods = type.getMethods().length; System.out.println("getMethods() 含继承来的 public 方法：" + publicMethods); }

 private static String params(Executable e) { return Arrays.stream(e.getParameterTypes())

 .map(Class::getSimpleName) .collect(Collectors.joining(", ", "(", ")")); }

}

### 运行结果：

== getDeclaredFields()：本类声明的全部字段 private Long id

 private String name private BigDecimal price

 private int stock getFields() 只返回 public 字段：0

== getDeclaredMethods()（顺序不固定，这里按名称排序） public void changePrice(BigDecimal)

 public void decreaseStock(int) public Long getId()

 public String getName() public BigDecimal getPrice()

 public int getStock() private static BigDecimal requirePrice(BigDecimal) public void setId(Long)

 public String toString() getMethods() 含继承来的 public 方法：16

### 反射 API 的命名很有规律，记住“带 Declared 与不带 Declared ”的区别就够了：

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

| **方法** | **返回范围** | **含private？** | **含继承来的？** |
| --- | --- | --- | --- |
| getFields() 、 getMethods() | public 成员 | 否 | 是（方法包括 Object 的方法） |
| getDeclaredFields() 、getDeclaredMethods() | 本类声明的全部成员 | 是 | 否 |
| getConstructors() 、getDeclaredConstructors() | public 构造器、全部构造器 | 后者含 | 构造器不会被继承 |
| getMethod(name, 参数类型...) | 按签名查找单个 public 方法 | 否 | 是 |
| getDeclaredMethod(name, 参数类型...) | 按签名查找本类声明的方法 | 是 | 否 |

### 对照输出： getMethods() 返回的 16 个方法，是 Product 自己的 8 个 public 方法，加上 Object 的 8 个 public 方法（ equals 、 hashCode 、 getClass 、 notify 、 notifyAll 和 3 个重载的 wait ； toString 被重 写了，只算一次）。私有的 requirePrice 只出现在 getDeclaredMethods() 中。另外两点要注意：

- **顺序不固定**：Javadoc 明确说明这些方法返回的数组“没有特定顺序”，所以示例先排序再输出。框架代 码同样不能依赖它，14.8 节的测试运行器也要先排序。
- **父类的私有成员**： getDeclaredFields() 只看本类，想拿到父类的 private 字段，需要沿着 getSuperclass() 一级一级向上找，Spring 的 ReflectionUtils 就是这样实现的。

### 深入原理 反射能拿到泛型信息吗？ ADVANCED

第 10 章说“类型擦除后，运行时拿不到泛型参数”，这句话针对的是**对象**：一个 ArrayList\<String\> 对象在运行时并不知道自己装的是 String 。但**声明**上的泛型会以签名（Signature）的形式保存在 class 文件中：对字段 List\<String\> tags 调用 getType() 得到 interface java.util.List ，调用 getGenericType() 则得到 java.util.List\<java.lang.String\> （笔者实测）。Jackson 的 new TypeReference\<List\<Product\>\>() { } 正是利用了这一点：它创建一个匿名子类，把完整的泛型类型写 进这个子类的父类声明里，运行时再通过反射读出来。

### 14.7.4 创建对象、调用方法、读写字段 MUST KNOW

### 知道了类的结构，下一步就是“动手”：

**src/com/example/minimall/reflect/ReflectionInvokeDemo.java** **Java**

package com.example.minimall.reflect;

import com.example.minimall.entity.Product;

import java.lang.reflect.Constructor; import java.lang.reflect.Field;

import java.lang.reflect.InvocationTargetException; import java.lang.reflect.Method;

import java.math.BigDecimal;

public class ReflectionInvokeDemo { public static void main(String\[\] args) throws Exception {

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 Class\<Product\> type = Product.class;

 _// 1. 通过构造器创建对象：参数类型必须与声明一致（int.class 不是 Integer.class）_ Constructor\<Product\> constructor =

 type.getConstructor(String.class, BigDecimal.class, int.class); Product keyboard =

 constructor.newInstance("机械键盘", new BigDecimal("299.00"), 10); System.out.println("newInstance：" + keyboard);

 _// 2. 调用方法：method.invoke(哪个对象, 实参...)_ Method decrease = type.getMethod("decreaseStock", int.class); decrease.invoke(keyboard, 3);

 Object stock = type.getMethod("getStock").invoke(keyboard); _// int 被装箱_ System.out.println("decreaseStock(3) 之后，getStock() = " + stock);

 _// 3. 读写 private 字段_ Field price = type.getDeclaredField("price");

 try { price.get(keyboard); _// 还没有 setAccessible_ } catch (IllegalAccessException e) {

 System.out.println("读取 private 字段失败：" + e); }

 price.setAccessible(true); _// 关闭语言访问检查_ price.set(keyboard, new BigDecimal("-1")); _// 绕过了价格校验_ System.out.println("setAccessible 之后改价：" + keyboard);

 _// 4. 目标方法自己抛出的异常，会被包装进 InvocationTargetException_ try {

 decrease.invoke(keyboard, 100); } catch (InvocationTargetException e) {

 System.out.println("e.getMessage() = " + e.getMessage()); System.out.println("e.getCause() = " + e.getCause()); }

 } }

### 运行结果（第三行按页面宽度折行）：

newInstance：Product{id=null, name=机械键盘, price=299.00, stock=10} decreaseStock(3) 之后，getStock() = 7

读取 private 字段失败：java.lang.IllegalAccessException: class com.example.minimall. reflect.ReflectionInvokeDemo cannot access a member of class com.example.minimall. entity.Product with modifiers "private"

setAccessible 之后改价：Product{id=null, name=机械键盘, price=-1, stock=7} e.getMessage() = null

e.getCause() = java.lang.IllegalStateException: 库存不足：机械键盘 剩余 7，需要 100

### 逐段解释：

1. **创建对象**： getConstructor 按参数类型**精确**查找构造器， newInstance 传入实参。老代码里的 Class.newInstance() 从 JDK 9 起已弃用，因为它会把构造器抛出的受检异常原样抛出、绕过编译器检 查，应统一写成 getDeclaredConstructor().newInstance() 。
2. **调用方法**： invoke 的第一个参数是“在哪个对象上调用”，静态方法传 null ；实参自动装箱、拆箱；返

### 回值类型是 Object ， void 方法返回 null 。

3. **读写字段**： price 是 private 的，直接 get 抛出 IllegalAccessException ，下一节专门讨论。
4. **异常被包装**：目标方法自己抛出的异常被包装进 InvocationTargetException ，它的 getMessage() 是 null ，真正的异常在 getCause() 中。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 常见错误 捕获 InvocationTargetException 后只记录 getMessage()

### 错误写法：

**Java**

} catch (InvocationTargetException e) { log.error("调用失败：{}", e.getMessage()); _// 日志里只有“调用失败：null”_ }

### 后果：日志里只有一个 null ，真正的原因（库存不足？空指针？）被吞掉了，排查时毫无线索。

### 正确写法：取出 cause，并把异常对象交给日志框架，让它打印完整的堆栈：

**Java**

} catch (InvocationTargetException e) { log.error("调用 {} 失败", method.getName(), e.getCause());

}

### 框架调用你的方法时都会做这一步“拆包”：Spring MVC 反射调用 Controller 方法后，会把 cause 取

### 出来交给第 35 章的全局异常处理器，所以你在 @ExceptionHandler 中拿到的是业务异常本身，而不是 InvocationTargetException 。

### 调试训练 明明有 decreaseStock 方法，却报 NoSuchMethodException

### 现象（Symptom）：后台的“批量调整”任务从配置中读取方法名和参数，通过一个通用的反射工具

### 执行。调用 decreaseStock(3) 时任务失败。

### 有 bug 的代码（Broken Code）：

**src/com/example/minimall/reflect/ReflectiveCallDemo.java** **Java**

package com.example.minimall.reflect;

import com.example.minimall.entity.Product;

import java.lang.reflect.Method; import java.math.BigDecimal;

public class ReflectiveCallDemo { public static void main(String\[\] args) throws Exception {

 Product keyboard = new Product("机械键盘", new BigDecimal("299.00"), 10); call(keyboard, "decreaseStock", 3); _// 反射调用 decreaseStock(3)_ System.out.println(keyboard);

 }

 _// 通用调用工具：根据实参推断参数类型，再查找方法_ static Object call(Object target, String name, Object... args) throws Exception { Class\<?\>\[\] types = new Class\<?\>\[args.length\];

 for (int i = 0; i \< args.length; i++) { types\[i\] = args\[i\].getClass();

 } Method method = target.getClass().getMethod(name, types);

 return method.invoke(target, args); }

}

### 错误信息（Error Message）（第一行按页面宽度折行）：

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射 Exception in thread "main" java.lang.NoSuchMethodException: com.example.minimall.entity. Product.decreaseStock(java.lang.Integer)

at java.base/java.lang.Class.getMethod(Class.java:2397) at com.example.minimall.reflect.ReflectiveCallDemo.call(ReflectiveCallDemo.java:21) at com.example.minimall.reflect.ReflectiveCallDemo.main(ReflectiveCallDemo.java:11)

**可能原因（Possible Causes）**：1. 方法名拼错；2. 方法不是 public，而 getMethod 只查找 public 方 法（这种情况应该用 getDeclaredMethod ）；3. 参数类型和声明不一致；4. 方法定义在别的类中。 **排查过程（Investigation）**：1. 读异常消息，它打印的是“查找时使用的签名”： decreaseStock(java.lang.Integer) 。2. 用 14.7.3 节的程序列出 Product 的方法，真实签名是 decreaseStock(int) ：名字对，可见性对，差在参数类型。3. 在 types\[i\] = args\[i\].getClass() 处打 断点： args 的类型是 Object... ，实参 3 传进来时已经被自动装箱成 Integer ， getClass() 只能得 到 Integer.class 。

**根本原因（Root Cause）**： getMethod 按参数类型精确匹配， int.class 和 Integer.class 是两个不 同的 Class 对象，查找时不会自动转换（ invoke 调用时倒是会自动拆箱）。

**修复（Fix）**：查找时按“方法名 + 参数个数”匹配，再让 invoke 完成拆箱：

**Java**

_// 按“方法名 + 参数个数”查找，再交给 invoke 完成拆箱等转换_ static Object call(Object target, String name, Object... args) throws Exception { for (Method method : target.getClass().getMethods()) {

 boolean sameName = method.getName().equals(name); if (sameName && method.getParameterCount() == args.length) {

 return method.invoke(target, args); _// Integer 3 自动拆箱为 int_ }

 } throw new NoSuchMethodException(name + "，参数个数 " + args.length);

}

修复后输出 Product{id=null, name=机械键盘, price=299.00, stock=7} 。如果存在参数个数相同的重 载方法，还要进一步比较参数类型：把基本类型换成对应的包装类型，再用 isAssignableFrom 判断兼 容性，Spring 的 MethodInvoker 等工具就是这样做的。

**预防（Prevention）**：反射查找构造器和方法时，参数类型按声明写（ int.class ）；不要用实参的 getClass() 推断参数类型，实参为 null 时它还会直接抛出 NPE。同样的错误也会发生在构造器上： 框架要求类必须有无参构造器，你却只写了带参构造器时，会看到 NoSuchMethodException: ...Product.\<init\>() ，其中 \<init\> 就是构造器在字节码中的名字。

### 14.7.5 setAccessible：打开访问检查的“后门” MUST KNOW

反射默认执行与普通代码相同的访问检查，14.7.4 节的输出说得很清楚： ReflectionInvokeDemo 不能访问 Product 中修饰符为 private 的成员。调用 setAccessible(true) 后，反射对象不再执行 Java 语言层面的 访问检查，于是可以读写私有字段、调用私有方法和构造器。

但这扇后门并不总能打开。从 JDK 9 的模块系统开始，JDK 自己的内部实现被模块封装起来；JDK 16（JEP 396）起默认禁止反射访问 JDK 内部的私有成员，JDK 17（JEP 403）又移除了放宽限制的启动参数 -- illegal-access 。对 ArrayList 的私有字段调用 setAccessible(true) 会抛出

InaccessibleObjectException （练习 14-15），所以第 9 章的实验必须加上 --add-opens java.base/java.util=ALL-UNNAMED 。你自己的类位于“未命名模块”中，不受这个限制。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

**警告** **setAccessible 会击穿封装** `ReflectionInvokeDemo` 只用两行代码就把价格改成了 -1：第 7 章精心设计的 `changePrice` 校验被完全 绕过，对象进入了一个“不可能出现”的非法状态。反射还能修改 final 实例字段、调用私有方法、创建 只有私有构造器的对象，第 7 章的工具类要在私有构造器中再抛出一个 `AssertionError` ，防的就是这一 手。

所以：业务代码中禁止用 `setAccessible` 访问别人的私有成员，它只属于框架、测试工具这类需要“特 权”的基础设施。一旦你觉得需要用反射修改某个私有字段，几乎总说明设计出了问题：应该给那个类 增加一个正当的方法。

### 14.7.6 反射的代价与风险 MUST KNOW

**性能**。笔者在 JDK 21 上把 `getStock()` 调用一千万次，粗略测量（代码见练习 14-17，数字因机器而异，只 看数量级）：直接调用约 10～30 ms；提前查好 `Method` 再反复 `invoke` 约 150～300 ms；每次调用前都 `getMethod` 查找一遍约 700～850 ms。慢在两处：

- **查找**： `getMethod` 要在类的全部方法中按名字和参数类型搜索，并复制出新的 `Method` 对象。
- **调用**：实参要装进 `Object[]` ，基本类型要装箱，每次调用都要检查参数类型和访问权限，JIT 编译器也更 难内联优化。

结论不是“反射很慢，不能用”，而是：**查找结果要缓存，反射尽量放在启动阶段**。一次 HTTP 请求通常以 毫秒计，几次反射调用的开销可以忽略；但在处理百万条数据的循环里反复 `getMethod` ，就是实打实的性能 问题。

**风险**：

1. **编译期检查失效**： `getMethod("decreseStock")` 拼错了也能编译通过，直到运行时才抛出 `NoSuchMethodException` 。
2. **破坏封装**：见 14.7.5 节。
3. **重构不安全**：IDE 重命名方法时，不会修改字符串里的方法名。
4. **难读、难调试**：调用栈中多出好几层反射调用，新人很难看出到底执行了哪个方法。
5. **安全**：绝不能把用户输入直接交给 `Class.forName` 或 `getMethod` ，那等于让用户决定你的程序执行哪段 代码。
6. **提前编译（AOT）** **ADVANCED** ：GraalVM 原生镜像（Native Image）在构建时就要知道所有反射目标， Spring Boot 3 的 AOT 引擎会提前生成“反射提示”。用 14.6.5 节的方法查看 Spring 6.2 的 `@Transactional` ，会发现它的元注解中有一个 `@Reflective` ，它就是为这套机制服务的。

**深入原理** **框架怎样让反射变快 ADVANCED** JDK 18 起（JEP 416）， `Method.invoke` 等核心反射在内部改用方法句柄（MethodHandle）实现。方 法句柄是 Java 7 引入的一种更底层的“方法指针”，可以被 JIT 充分优化； `LambdaMetafactory` 还能在 运行时为某个方法生成一个真正的函数式接口实现，调用速度接近直接调用。主流框架普遍采用“启动 时用反射分析、把结果缓存起来，热点路径上使用缓存或生成的代码”的策略：Spring 缓存每个类的方 法和字段列表，Jackson 为每个类型缓存序列化器。14.9 节你还会看到，JDK 动态代理把 `Method` 对象 存进生成类的静态字段里，只查找一次。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 开发者思维 什么时候应该在自己的代码里用反射？

### 反射适合编写“面向未知类型”的通用基础设施：序列化、对象映射、依赖注入、测试框架、通用的导

入导出工具。业务代码几乎用不到它。如果你想根据支付渠道的名字，反射调用 payByAlipay 、 payByWechat 方法，应该回到第 8 章，用接口 + 多态 + 注册表（第 8 章迷你项目中的 PaymentServiceRegistry ）来解决：编译器能检查，IDE 能重构，新同事看得懂。经验法则：**类型在写** **代码时已知，就不要用反射**。

### 14.8 注解 + 反射实战：迷你测试框架与迷你校验器 MUST KNOW

### 注解负责“做标记”，反射负责“读标记并行动”，两者组合起来，就是框架最核心的工作方式。本节用它们 写两个迷你框架，分别对应第 48 章的 JUnit 和第 34 章的 Bean Validation。

## 14.8.1 迷你测试框架 @MyTest MUST KNOW

### JUnit 的用法你可能见过：在方法上标 @Test ，运行器自动找到并执行这些方法。我们来写一个迷你版。先定 义注解和一个断言工具：

**src/com/example/minimall/minitest/MyTest.java** **Java**

package com.example.minimall.minitest;

import java.lang.annotation.ElementType; import java.lang.annotation.Retention;

import java.lang.annotation.RetentionPolicy; import java.lang.annotation.Target;

| _/\*\* 标记一个测试方法，相当于 JUnit 5_  | _的_ | _@Test。 \*/_ |
| --- | --- | --- |
| @Retention(RetentionPolicy.RUNTIME) |  | _// 运行器要在运行时通过反射读取它_ |
| @Target(ElementType.METHOD) |  | _// 只能标在方法上_ |
| public @interface MyTest { |  |  |
| } |  |  |

**src/com/example/minimall/minitest/MiniAssert.java** **Java**

package com.example.minimall.minitest;

import java.util.Objects;

_/\*\* 断言工具：不满足预期时抛出 AssertionError，运行器据此判定“失败”。 \*/_ public final class MiniAssert {

 private MiniAssert() { }

 public static void assertEquals(Object expected, Object actual) { if (!Objects.equals(expected, actual)) {

 throw new AssertionError("期望 " + expected + "，实际 " + actual); }

 }

 public static void assertThrows(Class\<? extends Throwable\> expected, Runnable action) {

 String name = expected.getSimpleName(); try {

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 action.run(); } catch (Throwable actual) {

 if (expected.isInstance(actual)) { return; _// 抛出了期望的异常：通过_ }

 throw new AssertionError("期望抛出 " + name + "，实际抛出 " + actual); }

 throw new AssertionError("期望抛出 " + name + "，实际没有抛出异常"); }

}

### 运行器是这个框架的核心：

**src/com/example/minimall/minitest/MiniTestRunner.java** **Java**

package com.example.minimall.minitest;

import java.lang.reflect.InvocationTargetException; import java.lang.reflect.Method;

import java.util.ArrayList; import java.util.Comparator;

import java.util.List;

_/\*\* 迷你测试运行器。用法：java MiniTestRunner 测试类的全限定名... \*/_ public class MiniTestRunner {

 public static void main(String\[\] args) throws Exception { for (String className : args) {

 run(Class.forName(className)); _// 1. 按类名加载测试类_ }

 }

 static void run(Class\<?\> testClass) throws ReflectiveOperationException { List\<Method\> tests = new ArrayList\<\>();

 for (Method method : testClass.getDeclaredMethods()) { _// 2. 找出测试方法_ if (method.isAnnotationPresent(MyTest.class)) {

 tests.add(method); }

 } tests.sort(Comparator.comparing(Method::getName)); _// 让执行顺序固定_ System.out.println("== " + testClass.getSimpleName() + "：发现 " + tests.size() + " 个测试");

 int passed = 0; for (Method test : tests) {

 String name = test.getAnnotation(MyTest.class).value(); Object instance = testClass.getDeclaredConstructor().newInstance(); _// 3. 实例_ try {

 test.invoke(instance); _// 4. 反射调用测试方法_ passed++;

 System.out.println(" \[通过\] " + name); } catch (InvocationTargetException e) { _// 5. 真实异常在 cause 里_ Throwable cause = e.getCause();

 String kind = cause instanceof AssertionError ? "失败" : "错误"; System.out.println(" \[" + kind + "\] " + name + " -\> " + cause); }

 } System.out.println("结果：共 " + tests.size() + " 个，通过 " + passed + " 个，未通过 " + (tests.size() - passed) + " 个"); }

}

### 最后是测试类。其中第四个测试是故意写错的：

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

**src/com/example/minimall/entity/ProductTest.java** **Java**

package com.example.minimall.entity;

import com.example.minimall.minitest.MyTest;

import java.math.BigDecimal;

import static com.example.minimall.minitest.MiniAssert.assertEquals; import static com.example.minimall.minitest.MiniAssert.assertThrows;

_/\*\* 与被测类放在同一个包中，就像第 18 章 Maven 项目的 src/test/java。 \*/_ public class ProductTest {

 private final Product keyboard = new Product("机械键盘", new BigDecimal("299.00"), 10);

 @MyTest("扣减库存后，剩余数量正确") public void decreaseStockReducesStock() {

 keyboard.decreaseStock(3); assertEquals(7, keyboard.getStock());

 }

 @MyTest("库存不足时抛出 IllegalStateException") public void decreaseStockFailsWhenNotEnough() {

 assertThrows(IllegalStateException.class, () -\> keyboard.decreaseStock(11)); }

| @MyTest(" |  | 价格不能为负数") |  |  |  |
| --- | --- | --- | --- | --- | --- |
| public | void | negativePriceRejected() { |  |  |  |
|  assertThrows(IllegalArgumentException.class, |  |  |  |  |  |
|  () -\>  |  | new Product("鼠标",  | new | BigDecimal("-1"),  | 1)); |

 }

 @MyTest("改价后价格正确（故意写错）") public void changePriceUpdatesPrice() {

 keyboard.changePrice(new BigDecimal("259.00")); assertEquals(new BigDecimal("259"), keyboard.getPrice()); _// 精度不同_ }

 public void helper() { _// 没有 @MyTest：运行器不会调用它_ throw new UnsupportedOperationException();

 } }

### 编译后运行（PowerShell 中写成一行）：

**Shell**

java -cp out com.example.minimall.minitest.MiniTestRunner \\ com.example.minimall.entity.ProductTest

### 运行结果：

== ProductTest：发现 4 个测试 \[失败\] 改价后价格正确（故意写错） -\> java.lang.AssertionError: 期望 259，实际 259.00 \[通过\] 库存不足时抛出 IllegalStateException

 \[通过\] 扣减库存后，剩余数量正确 \[通过\] 价格不能为负数

结果：共 4 个，通过 3 个，未通过 1 个

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

运行器只做了五件事，对应代码中的五个注释：

1. **按名字加载类**：类名来自命令行参数；真实的 JUnit 会扫描类路径，自动找出测试类。
2. **用注解筛选方法**：没有 `@MyTest` 的 `helper()` 不会被调用，否则它抛出的异常早就出现在输出里了。
3. **每个测试一个新对象**：第一个测试扣减了库存，第二个测试拿到的仍是库存为 10 的新商品，测试之间互 不干扰。JUnit 5 默认也是“每个测试方法一个实例”。
4. **反射调用**： `test.invoke(instance)` 。
5. **拆包判定结果**：断言失败抛出 `AssertionError` ，记为“失败”；其他异常说明测试代码或被测代码本身 出错，记为“错误”。

那个失败的测试揭示了第 6 章讲过的陷阱： `BigDecimal.equals` 同时比较数值和精度， `259` 与 `259.00` 不相 等，应该写成 `assertEquals(new BigDecimal("259.00"), ...)` 或用 `compareTo` 比较（第 48 章的 AssertJ 为 此提供了 `isEqualByComparingTo` ）。几十行代码的测试框架，已经在帮你发现真实的 bug 了。

| **迷你框架** | **JUnit 5** | **说明** |
| --- | --- | --- |
| `@MyTest` | `@Test` | 都是 RUNTIME 注解，都只能标在方法上 |
| 命令行传入类名 | JUnit Platform 扫描类路径，由 Maven 或 IDEA 启动 | 第 18、48 章 |
| 每个测试新建一个实例 | 默认的 `PER_METHOD` 生命周期 | 测试之间互相隔离 |
| 抛出 `AssertionError` 判定失败 | 断言抛出 `AssertionFailedError` ，它是`AssertionError` 的子类 | 原理相同 |
| 没有 | `@BeforeEach` 、 `@DisplayName` 、参数化测试、扩展模型 | 迷你项目之外的扩展方向 |

**调试训练** **照着 JUnit 5 的习惯写测试，运行器报 IllegalAccessException** **现象（Symptom）**：同事习惯 JUnit 5 的写法，把测试类和测试方法前面的 `public` 都去掉了： `class` `ProductTest { @MyTest(...) void decreaseStockReducesStock() { ... } }` 。运行器找到了 4 个测 试，然后整个程序崩溃。

**错误信息（Error Message）**（第二行按页面宽度折行）：

`== ProductTest`：发现`  4  `个测试 `Exception in thread "main" java.lang.IllegalAccessException: class com.example.minimall.    minitest.MiniTestRunner cannot access a member of class com.example.minimall.entity.    ProductTest with package access`

`...`（省略`  3  `行`  JDK  `内部调用） `at java.base/java.lang.reflect.Constructor.newInstance(Constructor.java:486)`

```
at com.example.minimall.minitest.MiniTestRunner.run(MiniTestRunner.java:30)at com.example.minimall.minitest.MiniTestRunner.main(MiniTestRunner.java:13)
```

**可能原因（Possible Causes）**：1. 运行器所在的 `minitest` 包，访问不了 `entity` 包中的包私有成 员；2. 某个测试方法不是 public；3. 测试类没有可以访问的构造器。

**排查过程（Investigation）**：1. 读异常消息： `MiniTestRunner` 访问 `ProductTest` 的一个成员失败，原 因是 `with package access` ，即这个成员是包私有的。2. 看堆栈：失败发生在 `MiniTestRunner.java:30` 的 `newInstance` ，也就是创建测试类实例这一步，还没轮到调用测试方法。3. `ProductTest` 没有写构造 器，编译器生成的默认构造器访问级别与类相同（第 7 章 7.3.2 节）：类是包私有的，构造器也就是包 私有的。即使修好了构造器，包私有的测试方法也会在 `invoke` 时遇到同样的错误。

| Java 后端开发完整自学教材 · 第一卷（下）**根本原因（Root Cause）** | ：反射默认执行与普通代码相同的访问检查， |  | 第 14 章 文件 I/O、注解与反射minitest 包中的代码不能访问 |
| --- | --- | --- | --- |
| 包私有的，是因为它在调用之前会先执行  | setAccessible(true) | 。 |  |
| java.lang.reflect.Constructor; ： |  |  |  |

**Java**

Constructor\<?\> constructor = testClass.getDeclaredConstructor(); constructor.setAccessible(true); _// 允许访问包私有的类和构造器_

Object instance = constructor.newInstance(); test.setAccessible(true); _// 允许调用包私有的测试方法_

### 修复后重新运行，输出与前面完全相同。

### 预防（Prevention）：编写框架代码时，要预料到用户的类可能使用各种访问级别，必要时调用

### setAccessible(true) ；使用框架时，则要了解它对可见性的要求，例如 JUnit 4 和 JUnit 5 在这一点上 就不同。

## 14.8.2 迷你校验器 @NotBlankField MUST KNOW

### 接口收到“创建商品”请求时，必须先校验参数。最直接的写法是在 Controller 里写一串 if ：名称为空就 报错，价格小于等于 0 就报错……每个请求 DTO 都要写一遍，校验规则和数据定义分散在两个地方，新增字 段时很容易忘记补上校验。

### Bean Validation（第 34 章）的思路是：把规则以注解的形式写在字段上，由一个通用的校验器统一检查。 我们先定义两个约束注解：

**src/com/example/minimall/validation/NotBlankField.java** **Java**

package com.example.minimall.validation;

import java.lang.annotation.ElementType; import java.lang.annotation.Retention;

import java.lang.annotation.RetentionPolicy; import java.lang.annotation.Target;

_/\*\* 字符串不能为 null、空串或全是空白，相当于 Bean Validation 的 @NotBlank。 \*/_ @Retention(RetentionPolicy.RUNTIME)

@Target(ElementType.FIELD) public @interface NotBlankField {

 String message() default "不能为空"; }

**src/com/example/minimall/validation/MinValue.java** **Java**

package com.example.minimall.validation;

import java.lang.annotation.ElementType; import java.lang.annotation.Retention;

import java.lang.annotation.RetentionPolicy; import java.lang.annotation.Target;

_/\*\* 数值不能小于 value，相当于 Bean Validation 的 @DecimalMin。null 值不检查。 \*/_ @Retention(RetentionPolicy.RUNTIME)

@Target(ElementType.FIELD)

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

public @interface MinValue { String value(); _// 用字符串表示，才能写 "0.01" 这样的小数_ String message() default "数值太小";

}

### 校验结果用一个 record 表示，校验器遍历字段、读取注解、检查字段值：

**src/com/example/minimall/validation/FieldErrorItem.java** **Java**

package com.example.minimall.validation;

_/\*\* 一条字段错误，与第 35 章 ErrorResponse.FieldErrorItem 的结构相同。 \*/_ public record FieldErrorItem(String field, String message) { }

**src/com/example/minimall/validation/MiniValidator.java** **Java**

package com.example.minimall.validation;

import java.lang.reflect.Field; import java.math.BigDecimal;

import java.util.ArrayList; import java.util.List;

_/\*\* 迷你校验器：读取字段上的约束注解，逐个检查字段值。 \*/_ public final class MiniValidator {

 private MiniValidator() { }

 public static List\<FieldErrorItem\> validate(Object target) { List\<FieldErrorItem\> errors = new ArrayList\<\>();

 for (Field field : target.getClass().getDeclaredFields()) { Object value = readField(field, target);

 NotBlankField notBlank = field.getAnnotation(NotBlankField.class); if (notBlank != null && (value == null \|\| value.toString().isBlank())) { errors.add(new FieldErrorItem(field.getName(), notBlank.message())); }

 MinValue min = field.getAnnotation(MinValue.class); if (min != null && value instanceof Number number && toDecimal(number).compareTo(new BigDecimal(min.value())) \< 0) { errors.add(new FieldErrorItem(field.getName(), min.message())); }

 } return errors;

 }

 private static BigDecimal toDecimal(Number number) { return new BigDecimal(number.toString()); _// Integer、BigDecimal 都能转换_ }

 private static Object readField(Field field, Object target) { try {

 field.setAccessible(true); _// 字段通常是 private 的_ return field.get(target);

 } catch (IllegalAccessException e) { throw new IllegalStateException("无法读取字段 " + field.getName(), e); }

 } }

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 把注解用在请求 DTO 上，再写一个演示程序：

**src/com/example/minimall/dto/CreateProductRequest.java** **Java**

package com.example.minimall.dto;

import com.example.minimall.validation.MinValue; import com.example.minimall.validation.NotBlankField;

import java.math.BigDecimal;

_/\*\* 创建商品的请求 DTO。record 组件上的注解会被传递到对应的 private 字段上。 \*/_ public record CreateProductRequest(

 @NotBlankField(message = "商品名称不能为空") String name, @MinValue(value = "0.01", message = "价格必须大于 0") BigDecimal price, @MinValue(value = "0", message = "库存不能为负数") Integer stock) { }

**src/com/example/minimall/validation/ValidationDemo.java** **Java**

package com.example.minimall.validation;

import com.example.minimall.dto.CreateProductRequest;

import java.math.BigDecimal;

public class ValidationDemo { public static void main(String\[\] args) {

 var good = new CreateProductRequest("机械键盘", new BigDecimal("299.00"), 10); System.out.println("合法请求的错误列表：" + MiniValidator.validate(good));

 var bad = new CreateProductRequest(" ", new BigDecimal("0.00"), -5); System.out.println("非法请求的错误列表：");

 for (FieldErrorItem error : MiniValidator.validate(bad)) { System.out.println(" " + error.field() + "：" + error.message()); }

 var partial = new CreateProductRequest("无线鼠标", null, null); _// null 不检查_ System.out.println("价格和库存为 null：" + MiniValidator.validate(partial)); }

}

### 运行结果：

合法请求的错误列表：\[\] 非法请求的错误列表：

 name：商品名称不能为空 price：价格必须大于 0

 stock：库存不能为负数 价格和库存为 null：\[\]

### 几个值得注意的设计：

**record 组件上的注解去了哪里**：编译器把组件上的注解“传递”到由组件生成的成员上，传到哪里由 @Target 决定。 @Target(ElementType.FIELD) 让它落在 private final 字段 name 上，所以 getDeclaredFields() 能读到；若只写 METHOD ，它就落在访问器 name() 上。读取 record 的私有字段需 要 setAccessible(true) ，修改却不行：笔者实测对 CreateProductRequest 的 stock 字段调用 set 会

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

抛出 `IllegalAccessException: Can not set final java.lang.Integer field ...` ，record 的不可变性 连反射也破坏不了。

- **属性类型的取舍**： `@MinValue` 的 `value` 用 `String` 而不是 `long` ，才能表达 `"0.01"` ；比较时统一转成 `BigDecimal` 并用 `compareTo` （第 6 章）。
- **null 不归** `@MinValue` **管**：这是 Bean Validation 的约定，除 `@NotNull` 、 `@NotBlank` 这类“必填”约束 外，其余约束都把 `null` 视为合法。每个注解只管一件事，才能自由组合。
- **错误结构一致**： `FieldErrorItem(field, message)` 与第 35 章 `ErrorResponse` 中的 `FieldErrorItem` 相 同，最终成为响应 JSON 中 `errors` 数组的元素。

换成第 34 章的 Bean Validation，DTO 写成下面这样，Spring MVC 在调用带有 `@Valid @RequestBody` `CreateProductRequest request` 参数的 Controller 方法之前，就会自动完成校验，失败时抛出 `MethodArgumentNotValidException` ，再由第 35 章的全局异常处理器转成 400 响应：

**Java**

`public` `record` `CreateProductRequest`( `         @NotBlank(message = " `商品名称不能为空`") String name,`

 `@NotNull` `@DecimalMin(value = "0.01", message = "`价格必须大于`  0") BigDecimal price, ` `@NotNull` `@Min(value = 0, message = "`库存不能为负数`") Integer stock) {`

```
}
```

注解换了名字，原理和你刚写的 `MiniValidator` 完全一样：读取字段上的约束注解，逐个检查，收集错误。

**最佳实践** **声明式校验：规则跟着数据走** 把格式类规则写成字段上的注解，好处是：规则和数据定义放在一起，一眼可见；一个通用校验器服务 所有 DTO；新增字段时，规则就写在字段旁边，不容易遗漏。但要分清两类规则：“名称不能为空、价 格大于 0”这类只看请求本身就能判断的**格式规则**，适合用注解；“库存是否充足、优惠券是否属于当 前用户”这类需要查询数据库的**业务规则**，属于 Service 层（第 32 章），不要硬塞进注解里。

### 14.9 JDK 动态代理：在方法前后“插入”逻辑 SHOULD KNOW

### 14.9.1 为什么需要代理 SHOULD KNOW

新需求：统计商品仓储每个方法的耗时。最直接的写法，是在每个方法里加上计时代码：

**Java**

`public` `Optional<Product> findById(Long id) {` ` long start = System.nanoTime();                       `` //  `_重复的样板代码_

 `try` { ` return Optional.ofNullable(store.get(id));        `` //  `_真正的业务只有这一行_

 } `finally` { `         log.info("findById  `耗时`  {}  `微秒"`, (System.nanoTime() - start) / 1000);`

```
    }}
```

每个方法都要复制一遍；明天还要加日志、权限检查、事务……业务代码会被这些与业务无关的“横切关注点 （Cross-Cutting Concern）”淹没。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 第一种改进是静态代理（Static Proxy）：再写一个实现同一接口的类，持有真实对象，每个方法先计时再转 发。业务类干净了，但每个接口都要手写一个代理类、每个方法都要手写转发，10 个接口、3 种附加功能就 是 30 个代理类。

### 第二种改进是动态代理（Dynamic Proxy）：在运行时自动生成代理类，所有方法调用都汇集到同一个处理 器中统一处理。附加逻辑只写一次，对任何接口都适用。

### 通俗理解 明星和经纪人

想请一位明星演出，你联系的其实是他的经纪人：经纪人负责谈价格、排档期、签合同，真正上台表演 的还是明星本人。对你来说，经纪人“代表”了明星，你不需要关心背后的流程。 回到 Java：代理对象（Proxy）和真实对象（Target）实现同一个接口，调用方拿到的是代理对象；代 理在调用前后做附加工作，中间把调用转发给真实对象。

## 14.9.2 Proxy 与 InvocationHandler SHOULD KNOW

### JDK 动态代理由两部分组成： java.lang.reflect.Proxy 负责在运行时生成代理类并创建代理对象； InvocationHandler 是你实现的处理器，代理对象上的每一次方法调用，都会变成一次对 invoke(proxy, method, args) 的调用。

### 先准备一个接口和它的实现，14.12 节的迷你项目也会用到它们：

**src/com/example/minimall/repository/ProductRepository.java** **Java**

package com.example.minimall.repository;

import com.example.minimall.entity.Product;

import java.util.List; import java.util.Optional;

_/\*\* 商品仓储接口：第 33 章会被 MyBatis 的 ProductMapper 取代。 \*/_ public interface ProductRepository {

 Optional\<Product\> findById(Long id);

 List\<Product\> findAll(); }

**src/com/example/minimall/repository/InMemoryProductRepository.java** **Java**

package com.example.minimall.repository;

import com.example.minimall.entity.Product;

import java.math.BigDecimal; import java.util.LinkedHashMap;

import java.util.List; import java.util.Map;

import java.util.Optional;

_/\*\* 用 Map 模拟数据库的商品仓储（第 9 章的查找表）。 \*/_ public class InMemoryProductRepository implements ProductRepository {

 private final Map\<Long, Product\> store = new LinkedHashMap\<\>();

 public InMemoryProductRepository() { add(new Product("机械键盘", new BigDecimal("299.00"), 10));

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 add(new Product("无线鼠标", new BigDecimal("99.00"), 0)); }

 private void add(Product product) { product.setId(store.size() + 1L);

 store.put(product.getId(), product); }

 @Override public Optional\<Product\> findById(Long id) {

 return Optional.ofNullable(store.get(id)); }

 @Override public List\<Product\> findAll() {

 return List.copyOf(store.values()); }

}

### 然后是处理器和演示程序：

**src/com/example/minimall/proxy/LoggingHandler.java** **Java**

package com.example.minimall.proxy;

import java.lang.reflect.InvocationHandler; import java.lang.reflect.InvocationTargetException;

import java.lang.reflect.Method; import java.lang.reflect.Proxy;

import java.util.Arrays;

| _/\*\* 日志 + 计时处理器：代理对象上的每一次方法调用都会进入_ |  |  _invoke。 \*/_ |
| --- | --- | --- |
| public class LoggingHandler implements | InvocationHandler |  { |
| private final Object target;  |  | _// 被代理的真实对象_ |
| public LoggingHandler(Object target) { |  |  |

 this.target = target; }

 @Override public Object invoke(Object proxy, Method method, Object\[\] args) throws Throwable { String call = method.getName() + (args == null ? "()" : Arrays.toString(args)); System.out.println("\[LOG\] 调用 " + call);

 long start = System.nanoTime(); try {

 Object result = method.invoke(target, args); _// 转发给真实对象_ long micros = (System.nanoTime() - start) / 1\_000; System.out.println("\[LOG\] 返回 " + result + "，耗时 " + micros + " 微秒"); return result;

 } catch (InvocationTargetException e) { System.out.println("\[LOG\] 抛出 " + e.getCause()); throw e.getCause(); _// 把真实异常原样抛给调用方_ }

 }

 _/\*\* 为 target 生成一个实现了 interfaceType 的代理对象。 \*/_ public static \<T\> T createProxy(T target, Class\<T\> interfaceType) { Object proxy = Proxy.newProxyInstance(

 interfaceType.getClassLoader(), _// 用哪个类加载器定义代理类_ new Class\<?\>\[\]{interfaceType}, _// 代理类要实现哪些接口_ new LoggingHandler(target)); _// 方法调用交给谁处理_

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 return interfaceType.cast(proxy); }

}

**src/com/example/minimall/proxy/ProxyDemo.java** **Java**

package com.example.minimall.proxy;

import com.example.minimall.repository.InMemoryProductRepository; import com.example.minimall.repository.ProductRepository;

import java.util.Arrays;

public class ProxyDemo { public static void main(String\[\] args) {

 ProductRepository target = new InMemoryProductRepository(); ProductRepository repository =

 LoggingHandler.createProxy(target, ProductRepository.class);

 repository.findById(1L); _// 调用方的写法和以前完全一样_ repository.findById(99L);

 Class\<?\> proxyClass = repository.getClass(); System.out.println("代理类：" + proxyClass.getName()

 + "，父类：" + proxyClass.getSuperclass().getName()); System.out.println("实现的接口：" + Arrays.toString(proxyClass.getInterfaces())); System.out.println("代理对象是 InMemoryProductRepository 吗？"

 + (repository instanceof InMemoryProductRepository)); }

}

### 运行结果（耗时每次运行都不同；第二行按页面宽度折行）：

\[LOG\] 调用 findById\[1\] \[LOG\] 返回 Optional\[Product{id=1, name=机械键盘, price=299.00, stock=10}\]，

 耗时 2203 微秒 \[LOG\] 调用 findById\[99\]

\[LOG\] 返回 Optional.empty，耗时 32 微秒 代理类：jdk.proxy1.$Proxy0，父类：java.lang.reflect.Proxy

实现的接口：\[interface com.example.minimall.repository.ProductRepository\] 代理对象是 InMemoryProductRepository 吗？false

### 逐一解释：

- **newProxyInstance 的三个参数**：类加载器（用来定义新生成的代理类）、接口数组（代理类要实现哪些 接口）、处理器。返回值是 Object ，用 interfaceType.cast 转换，安全且没有未检查转换的警告。
- **invoke 的三个参数**： proxy 是代理对象本身，很少使用，在 invoke 中调用它的方法会再次进入

### invoke ，造成无限递归； method 是被调用的接口方法； args 是实参，无参方法时为 null 。转发用的 method.invoke(target, args) 正是 14.7 节的反射调用。

- **异常要拆包**：真实对象抛出的异常被包装成 InvocationTargetException ，处理器必须取出 cause 再抛 出，否则调用方收到的是一个莫名其妙的包装异常。处理器若抛出接口方法没有声明的受检异常，调用方 会收到 UndeclaredThrowableException **ADVANCED** 。
- **第一次调用慢**：第一次 2203 微秒，第二次只有 32 微秒，因为第一次要加载类、初始化反射的内部结 构，JIT 也还没有介入，所以测性能前要先“预热”。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 代理类的身份： jdk.proxy1.$Proxy0 继承 Proxy 、实现 ProductRepository ，与 InMemoryProductRepository 是“兄弟”而不是“父子”，只能当作接口使用（练习 14-14）。

调用方 代理对象 $Proxy0 LoggingHandler InMemoryProductRepository

findById(1L)

|  | invoke(proxy, method, args) | 打印调用日志，记录开始时间method.invoke(target, args) |
| --- | --- | --- |
|  |  | 打印调用日志，记录开始时间method.invoke(target, args) |

Optional\[Product\]

打印返回值与耗时

返回结果

返回结果

### 深入原理 生成的 $Proxy0 里有什么 ADVANCED

### 加上 JVM 参数 -Djdk.proxy.ProxyGenerator.saveGeneratedFiles=true 运行 ProxyDemo ，JDK 会把生

### 成的代理类保存到当前目录（本例为 jdk/proxy1/$Proxy0.class ）。用 javap -p 查看（节选并折 行）：

public final class jdk.proxy1.$Proxy0 extends java.lang.reflect.Proxy implements com.example.minimall.repository.ProductRepository {

 private static final java.lang.reflect.Method m0; ...（m1～m4 同上，共 5 个 Method 字段）

 public jdk.proxy1.$Proxy0(java.lang.reflect.InvocationHandler); public final int hashCode();

 public final boolean equals(java.lang.Object); public final java.lang.String toString();

 public final java.util.Optional findById(java.lang.Long); public final java.util.List findAll();

 static {};

### 再用 javap -c 看 findById 的字节码，翻译成 Java 大致相当于下面的示意代码：

**Java**

public final Optional findById(Long id) { return (Optional) h.invoke(this, m3, new Object\[\]{id}); _// h 是父类 Proxy 的字段_ }

### 由此可以看出三点（方法的排列顺序和 m 字段的编号，每次生成时可能不同）：第一，代理类实现了接

### 口的每一个方法，方法体都是“把调用交给 h.invoke ”；第二， m0 ～ m4 这些 Method 对象在静态初 始化块中只查找一次，之后一直复用，这就是 14.7.6 节说的“缓存反射对象”；第三， hashCode 、 equals 、 toString 也被代理了，在代理对象上调用 toString() 同样会进入处理器，笔者实测

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

`System.out.println(repository)` 会先多打印 ` [LOG]  `调用`  toString() ` 和对应的 ` [LOG]  `返回`  ... ` 两行 日志。

### 14.9.3 局限，以及它与 Spring AOP 的关系 SHOULD KNOW

JDK 动态代理有三个必须了解的局限：

1. **只能代理接口**。把类传给 `newProxyInstance` ，会抛出 `IllegalArgumentException:` `com.example.minimall.repository.InMemoryProductRepository is not an interface` 。没有接口的类， 可以用 CGLIB、ByteBuddy 这类字节码库在运行时生成目标类的**子类**作为代理。Spring AOP 两种方式都 支持，Spring Boot 默认使用基于子类的 CGLIB 代理（第 29 章）。子类代理的前提是能继承、能重写， 所以 final 类和 final 方法无法被代理，这正是第 7、8 章提醒“Spring 管理的类和方法不要声明为 final”的原因。
2. **自调用不经过代理**。代理只能拦截“从外部通过代理对象”发起的调用。对象在自己的方法中调用 `this.checkStock()` 时， `this` 是真实对象而不是代理，这次调用不会进入处理器（练习 14-8）。第 39 章“同一个类中调用 `@Transactional` 方法，事务不生效”就是这个原因。
3. **代理对象只是接口类型**。它不能强制转换成实现类（练习 14-14）。

动态代理是许多框架的基础：Spring AOP 用它织入日志、事务和权限检查（第 29、39 章）；MyBatis 的 Mapper 接口根本没有实现类，你注入的 `ProductMapper` 就是一个动态代理，处理器根据被调用的方法找到 SQL 并执行（第 33 章）；Spring Cloud OpenFeign 的远程调用接口也是同样的原理（第 58 章）。

**开发者思维** **动态代理这么方便，什么逻辑都可以塞进去吗？**

不可以。代理适合放置与具体业务无关、又需要统一施加在许多方法上的“横切”逻辑：日志、计时、 事务、权限、缓存、重试。真正的业务规则，例如“下单要扣减库存”，必须写在业务代码中，让读代 码的人看得见。把业务逻辑藏进代理，等于制造了“看不见的代码”：排查问题时，调用栈里多出一堆 `$Proxy` 和 `invoke` ，新同事很难找到真正执行逻辑的地方。

### 14.10 框架如何处理注解：扫描 → 读取 → 执行 MUST KNOW

### 14.10.1 一个通用的套路 MUST KNOW

回头看本章写过的测试运行器、校验器、日志代理，以及 14.12 节即将完成的 IoC 容器，它们都遵循同一个 套路：

**找到类**

扫描类路径上的目录，或者由调用方传入类名、对象

反射

**读取注解**

getAnnotation、isAnnotationPresent，读出注解的属性

根据注解决定做什么

**执行逻辑**

创建对象、调用方法、校验字段、生成代理

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 主流框架也是如此，只是工程化程度高得多：

| **注解** | **谁来读** | **什么时候读** | **读到之后用反射做什么** |
| --- | --- | --- | --- |
| `@Component` 、 `@Service` 、`@RestController` | Spring IoC 容器 | 启动时扫描类路径 | 创建 Bean（第 28 章） |
| 构造器参数、 `@Autowired` | Spring IoC 容器 | 创建 Bean 时 | 查找依赖并注入 |
| `@Transactional` | Spring AOP | Bean 创建完成后 | 生成代理，在方法前后开启、提交或回滚事务（第 39 章） |
| `@GetMapping` 、 `@PostMapping` | Spring MVC | 启动时建立映射表，请求到来时调用 | `method.invoke` 调用 Controller 方法（第 31 章） |
| `@NotBlank` 加 `@Valid` | HibernateValidator | 调用 Controller 方法之前 | 读取字段值并校验（第 34 章） |
| `@Test` | JUnit 5 | 运行测试时 | 发现测试方法并反射调用（第 48 章） |
| Mapper 接口、 `@Select` | MyBatis | 启动时 | 为接口生成动态代理（第 33 章） |

|  | **14.10.2 一次 HTTP 请求中的反射**  | **MUST KNOW** |  |  |  |
| --- | --- | --- | --- | --- | --- |
| 以  | `GET /api/products/42` 为例，看看反射出现在请求处理的哪些环节（细节在第 31 章展开）： |  |  |  |  |
|  | 浏览器 | DispatcherServlet | 映射表 | ProductController | Jackson |

启动时已扫描 @GetMapping， 建立 URL 到 Method 的映射

GET /api/products/42

|  | 查找能处理这个URL 的方法 |  |  |
| --- | --- | --- | --- |
|  | MethodgetProduct(Long id)反射调用method.invoke(controller, 42L) |  |  |
|  | ProductResponse 对象 | 把返回值序列化为 JSON |  |
|  | 200 OK 与 JSON 响应体 |  |  |

### 启动时，Spring 扫描 `@RestController` 类，用反射读出方法上的 `@GetMapping` 等注解，建立“URL 加

HTTP 方法 → Java 方法”的映射表。请求到来时，根据 URL 找到 `Method` 对象，把路径中的 `"42"` 转换成 参数类型 `Long` （参数类型也是反射读出来的），再调用 `invoke` ；返回的对象交给 Jackson，Jackson 又用 反射读取 record 的组件生成 JSON。你的 Controller 里没有一行“框架代码”，却被框架完整地驱动了起 来。

| Java 后端开发完整自学教材 · 第一卷（下） |  | 第 14 章 文件 I/O、注解与反射 |
| --- | --- | --- |
| **深入原理** **不依赖运行时反射的注解处理**  | **ADVANCED** |  |
| 并不是所有注解都在运行时处理： |  |  |

- **编译期注解处理器**：Lombok 的 `@Getter` 是 `SOURCE` 级别的注解，javac 编译时由 Lombok 的注解 处理器读取，直接在编译结果中加上 getter（第 30 章）；MapStruct 在编译期生成对象转换代 码。运行时没有反射开销，class 文件中也找不到这些注解。
- **扫描时不加载类**：Spring 扫描组件时不是用 `Class.forName` 加载每个类，而是用 ASM 字节码库直 接读取 class 文件中的注解信息（14.6.2 节用 javap 看到的那部分），确认是组件后才加载，既快， 又不会触发无关类的静态初始化。
- **提前编译**：Spring Boot 3 可以在构建期提前分析应用，生成配置代码和反射提示，再配合 GraalVM 编译成启动更快、内存更省的原生程序。

**开发者思维** **业务项目里需要自己定义注解吗？** 需要，但很少需要自己写反射框架。公司项目中最常见的做法是“自定义注解 + Spring AOP”：定义 `@OperationLog` 、 `@RateLimit` 这样的注解，再写一个切面统一处理（第 29 章）。扫描、代理、拦截都 由 Spring 完成，你只需读取注解属性、编写附加逻辑。从零编写扫描器、容器和代理，基本只发生在开 发框架、中间件，或者像本章这样学习原理的时候。第 28 章学习 Spring IoC 时，你会发现它做的正是

14.12 节迷你容器的事，只是完备得多。

### 14.11 本章练习

### 一、概念题

**练习 14-1**　定时任务每天凌晨分析约 2 GB 的访问日志，统计包含 `ERROR` 的行数。同事用 `Files.readAllLines(path)` 实现，测试环境正常，线上却频繁 `OutOfMemoryError` 。解释原因，给出改进方 案，并说明改进后的写法为什么必须使用 try-with-resources。

**练习 14-2**　字节流和字符流有什么区别？复制一张商品图片应该用哪一种，为什么？ `InputStreamReader` 在两者之间扮演什么角色？同样一行不传字符集的 `new InputStreamReader(in)` ，在 JDK 17 的中文 Windows 和 JDK 21 上分别按什么编码解码？

**练习 14-3**　用自己的话解释：为什么说“对不可信的数据做原生反序列化”是危险的？ `transient` 关键字 有什么用？本书为什么在 HTTP 接口和 Redis 缓存中优先使用 JSON，而不是 Java 原生序列化？ **练习 14-4**　分别说明 `@Override` 、Lombok 的 `@Getter` 、Spring 的 `@Component` 为什么分别采用 `SOURCE` 、 `SOURCE` 、 `RUNTIME` 保留策略。如果把 `@Component` 的保留策略改成 `CLASS` ，Spring 应用启动时会 发生什么？

**练习 14-5**　Spring 的源码中不可能有 `new OrderService(...)` 这样的代码，它是怎样创建你编写的类的对 象的？为什么这件事“非反射不可”？又为什么说业务代码应该尽量避免使用反射？

### 二、代码阅读题

**练习 14-6**　写出下面程序的输出，并解释“Coupon 静态代码块执行”为什么出现在那个位置。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

**Exercise1406.java** **Java**

public class Exercise1406 { public static void main(String\[\] args) throws Exception { System.out.println("A");

 Class\<?\> c1 = Coupon.class; System.out.println("B");

 Class\<?\> c2 = Class.forName("Coupon", false, Exercise1406.class.getClassLoader()); System.out.println("C " + (c1 == c2));

 Class\<?\> c3 = Class.forName("Coupon"); System.out.println("D " + (c2 == c3));

 new Coupon(); System.out.println("E");

 } }

class Coupon { static {

 System.out.println("Coupon 静态代码块执行"); }

}

### 练习 14-7　写出输出结果，并逐行解释原因。

**Exercise1407.java** **Java**

import java.lang.annotation.Inherited; import java.lang.annotation.Retention;

import java.lang.annotation.RetentionPolicy;

public class Exercise1407 { public static void main(String\[\] args) throws Exception { Class\<OrderService\> type = OrderService.class; System.out.println("1 " + type.isAnnotationPresent(Audited.class)); System.out.println("2 " + type.isAnnotationPresent(Cached.class)); System.out.println("3 " + type.getDeclaredAnnotations().length); boolean saveAudited = type.getMethod("save").isAnnotationPresent(Audited.class); System.out.println("4 " + saveAudited);

 System.out.println("5 " + ReportService.class.isAnnotationPresent(Audited.class)); }

}

@Retention(RetentionPolicy.RUNTIME) @Inherited

@interface Audited { }

@Retention(RetentionPolicy.RUNTIME) @interface Cached { }

@Audited @Cached

class BaseService { @Audited

 public void save() { } }

class OrderService extends BaseService { @Override

 public void save() { } }

@Audited

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

interface Exportable { }

class ReportService implements Exportable { }

### 练习 14-8　下面的程序使用 14.9.2 节的 LoggingHandler 。写出输出结果（耗时数字不必写出），解释为什 么 placeOrder 内部对 checkStock 的调用没有日志，并说明这个现象与第 39 章的哪个经典问题有关。

**src/com/example/minimall/proxy/SelfInvocationDemo.java** **Java**

package com.example.minimall.proxy;

interface CheckoutService { void placeOrder(Long productId);

 void checkStock(Long productId); }

class CheckoutServiceImpl implements CheckoutService { @Override

 public void placeOrder(Long productId) { System.out.println(" placeOrder 开始");

 checkStock(productId); _// 等价于 this.checkStock(productId)_ System.out.println(" placeOrder 结束");

 }

 @Override public void checkStock(Long productId) {

 System.out.println(" 检查库存：productId=" + productId); }

}

public class SelfInvocationDemo { public static void main(String\[\] args) {

 CheckoutService service = LoggingHandler.createProxy( new CheckoutServiceImpl(), CheckoutService.class);

 service.placeOrder(1L); System.out.println("---");

 service.checkStock(2L); }

}

## 三、编程练习

**练习 14-9**　为 MiniMall 编写商品 CSV 导入导出工具 ProductCsv ： export(List\<Product\>, Path) 把商品 写成带表头 id,name,price,stock 的 UTF-8 文件，目录不存在时自动创建； importFrom(Path) 读回 List\<Product\> ，要求逐行流式读取并跳过空行；最后统计导入商品的总库存和库存总价值（单价乘以库存再 求和，使用 BigDecimal ）。用 InMemoryProductRepository 中的数据测试。

**练习 14-10**　为 14.8.2 节的迷你校验器增加 @MaxLength(int value, String message) 注解，限制字符串的 最大长度，并用它约束 CreateProductRequest.name 不超过 100 个字符（与 products.name VARCHAR(100) 一致）。思考：长度应该用 String.length() 计算吗？用 100 个表情符号作为名称测试一下。 **练习 14-11**　编写通用工具 ReflectionToString.toString(Object obj) ，用反射输出 类名{字段1=值1, 字 段2=值2} ，跳过静态字段；字段上标有自定义注解 @SensitiveField 时，值输出为 \*\*\*\*\*\* 。用一个包含 passwordHash 、 phone 字段的 UserAccount 类测试（第 7 章强调过， toString 不能输出敏感信息）。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 练习 14-12　仿照 LoggingHandler 编写缓存处理器 CachingHandler ：对名字以 find 开头的方法，以“方 法名 + 参数”为缓存键，再次调用时直接返回缓存结果；其他方法直接转发。为 ProductRepository 生成代 理，验证 findById(1L) 调用两次只真正查询一次，并说说这种缓存放到生产环境还缺少什么（第 45 章）。

## 四、调试练习

| **练习 14-13**　运营人员用 Excel 把商品表“另存为 CSV UTF-8”后上传。导入程序明明找的是  | id |  列，却说 |
| --- | --- | --- |
| 找不到；打印出来的表头看起来完全正常。找出原因并修复。 |  |  |
| **BomImportDemo.java** |  | **Java** |

import java.io.IOException; import java.nio.charset.StandardCharsets;

import java.nio.file.Files; import java.nio.file.Path;

import java.util.List;

public class BomImportDemo { public static void main(String\[\] args) throws IOException { _// 模拟 Excel 另存为“CSV UTF-8”的文件：开头有 BOM，即字节 EF BB BF_ Path csv = Path.of("excel-export.csv");

 Files.writeString(csv, "\\uFEFFid,name,price\\n1,机械键盘,299.00\\n");

 List\<String\> lines = Files.readAllLines(csv, StandardCharsets.UTF\_8); List\<String\> headers = List.of(lines.get(0).split(",")); int idIndex = headers.indexOf("id");

 System.out.println("表头：" + headers + "，id 列的位置：" + idIndex); String\[\] firstRow = lines.get(1).split(",");

 System.out.println("第一行 id = " + firstRow\[idIndex\]); }

}

### 运行结果（异常信息按页面宽度折行）：

表头：\[id, name, price\]，id 列的位置：-1 Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index -1 out of bounds for length 3

at BomImportDemo.main(BomImportDemo.java:18)

### 练习 14-14　为了调用实现类中“特有”的方法，开发者把代理对象强制转换成了实现类，程序随即崩溃。 解释原因，并给出两种修复思路。

**src/com/example/minimall/proxy/CastDemo.java** **Java**

package com.example.minimall.proxy;

import com.example.minimall.repository.InMemoryProductRepository; import com.example.minimall.repository.ProductRepository;

public class CastDemo { public static void main(String\[\] args) {

 ProductRepository proxy = LoggingHandler.createProxy( new InMemoryProductRepository(), ProductRepository.class); _// 想拿到实现类，调用它特有的方法_

 InMemoryProductRepository repo = (InMemoryProductRepository) proxy; System.out.println(repo.findAll().size());

 } }

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 报错信息（按页面宽度折行）：

Exception in thread "main" java.lang.ClassCastException: class jdk.proxy1.$Proxy0 cannot be cast to class com.example.minimall.repository.InMemoryProductRepository

 (jdk.proxy1.$Proxy0 is in module jdk.proxy1 of loader 'app'; com.example.minimall.repository.InMemoryProductRepository is in unnamed module

 of loader 'app') at com.example.minimall.proxy.CastDemo.main(CastDemo.java:11)

### 练习 14-15　读完第 9 章后，有同学想写一个小工具查看 ArrayList 的真实容量，却得到了下面的异常。 解释原因；如果只是学习实验，应该怎样运行？如果是业务代码，又应该怎么办？

**CapacityPeek.java** **Java**

| import |  java.lang.reflect.Field; |  |  |  |  |
| --- | --- | --- | --- | ---: | --- |
| import |  java.util.ArrayList; |  |  |  |  |
| public | class CapacityPeek { |  |  |  |  |
| public | static void main | (String\[\] args)  |  | throws |  Exception { |
|  | ArrayList\<String\> list =  | new | ArrayList | \<\>(32 | ); |

 Field elementData = ArrayList.class.getDeclaredField("elementData"); elementData.setAccessible(true);

 System.out.println("容量：" + ((Object\[\]) elementData.get(list)).length); }

}

### 报错信息（按页面宽度折行）：

Exception in thread "main" java.lang.reflect.InaccessibleObjectException: Unable to make field transient java.lang.Object\[\] java.util.ArrayList.elementData accessible: module java.base does not "opens java.util" to unnamed module @372f7a8d

...（省略 4 行 JDK 内部调用） at java.base/java.lang.reflect.Field.setAccessible(Field.java:177)

at CapacityPeek.main(CapacityPeek.java:8)

## 五、实践任务

**练习 14-16**　用工具观察“看不见的东西”：（1）用 javap -v 查看 14.6.2 节的 RetentionDemo 和 14.6.5 节调试训练中 OrderService 的 class 文件，找出注解存放在哪个属性中；（2）用 - Djdk.proxy.ProxyGenerator.saveGeneratedFiles=true 运行 14.9.2 节的 ProxyDemo ，用 javap -p 、 javap -c 查看生成的代理类及其 findById 方法，说明它怎样把调用交给 InvocationHandler 。 **练习 14-17**　编写程序，粗略测量三种方式调用 getStock() 一千万次的耗时：直接调用、缓存 Method 后 反射调用、每次先 getMethod 再调用，连续测两轮。思考：为什么第二轮不一定比第一轮快？怎样才能得到 可信的性能数据？

### 14.12 迷你项目：迷你 IoC 容器

## 14.12.1 需求与功能清单

### 第 8 章 8.11 节，你在 main 方法这个“组合根”里手动 new 出所有对象，再把依赖一个个传进构造器。真 实项目有上百个类，这份手工劳动必须自动化，本项目就来写一个迷你 IoC 容器。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

控制反转（Inversion of Control，IoC）是指：对象不再自己创建依赖，也不再由 `main` 方法手工组装，而 是把“创建对象、组装依赖”的控制权交给容器；依赖注入（Dependency Injection，DI）是实现 IoC 的具 体方式：由容器把对象需要的依赖“注入”进去。第 28 章会详细讲解它们在 Spring 中的样子，现在先亲手 实现一遍。

| **功能** | **说明** |
| --- | --- |
| 组件扫描 | 扫描指定包（类路径上的目录）下所有带 `@MyComponent` 的具体类 |
| 反射创建 | 用反射调用构造器创建对象，每个组件只创建一个，即单例 |
| 构造器注入 | 构造器参数的类型就是依赖；参数是接口时，自动找到它唯一的实现类 |
| 字段注入 | 给标了 `@MyInject` 的字段赋值 |
| 构造器选择 | 只有一个构造器时直接使用；有多个时使用标了 `@MyInject` 的那个，否则用无参构造器 |
| 清晰报错 | 找不到实现、实现不唯一、出现循环依赖时，抛出说明原因和依赖路径的异常 |
| 获取组件 | `getBean(Class<T>)` ，可以传入接口类型 |

### 14.12.2 技术要求

- 只用 JDK 21 标准库，注解的保留策略都是 `RUNTIME` 。
- 扫描用 14.1 节的 `Files.walk` ，加载类用 `Class.forName(name, false, loader)` ，URL 转路径用 `Path.of(url.toURI())` 。
- 复用 14.7.1 节的 `Product` 和 14.9.2 节的 `ProductRepository` 、 `InMemoryProductRepository` 。
- 业务类一律使用构造器注入（本书的约定），字段注入只在一个类中演示； `javac -Xlint:all` 编译无警 告。

### 14.12.3 实现步骤提示

1. 定义注解 `@MyComponent` （用在类上）和 `@MyInject` （用在字段和构造器上），定义异常

### `BeanCreationException` 。

2. **扫描**：包名 → 资源路径 `com/example/minimall/service` → `ClassLoader.getResource` 得到 URL → 转成 `Path` → `Files.walk` 找出 `.class` 文件 → 拼出全限定类名并加载 → 保留带 `@MyComponent` 的具体类。
3. **解析依赖**：给定一个类型（往往是接口），在组件列表中用 `isAssignableFrom` 找出它的实现类，没有或

### 者多于一个都要报错。

4. **创建对象**：按下图递归创建，用一个保持插入顺序的 `LinkedHashSet` 记录“正在创建中”的类，用来检测

### 循环依赖并打印依赖路径。

5. **字段注入**：对象创建后，遍历字段，为标了 `@MyInject` 的字段赋值。
6. 编写 `IocDemoApp` ，覆盖正常启动、漏扫包、循环依赖三个场景。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

getOrCreate(type)

单例池中已经有了？

| 是 |  | 否 |  |
| --- | --- | --- | --- |
| 直接返回这个单例 |  | type 已在“创建中”名单里？ |  |
|  | 是 |  | 否 |
|  | 抛出 BeanCreationException |  | 加入“创建中”名单 |
|  | 检测到循环依赖：A → B → A |  | 选择构造器 |

对每个构造器参数： 找到唯一实现类，递归 

getOrCreate

反射 newInstance 创建对象

为 @MyInject 字段注入依赖

放入单例池 移出“创建中”名单

### 14.12.4 参考实现

项目结构如下， `entity` 和 `repository` 包中的类沿用前面的代码：

`src/com/example/minimall/` ` |-- IocDemoApp.java       `演示程序

`|-- ioc/                 MyComponent`、`MyInject`、`BeanCreationException`、`MiniContainer` `|-- entity/              Product`（` 14.7.1  `节）

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

\|-- repository/ ProductRepository、InMemoryProductRepository（14.9.2 节） \|-- service/ OrderService、StockReportService

\|-- cycle/ UserService、CouponService（演示循环依赖）

### 先是两个注解和一个异常类：

**src/com/example/minimall/ioc/MyComponent.java** **Java**

package com.example.minimall.ioc;

import java.lang.annotation.ElementType; import java.lang.annotation.Retention;

import java.lang.annotation.RetentionPolicy; import java.lang.annotation.Target;

_/\*\* 标记一个类交给 MiniContainer 管理，相当于 Spring 的 @Component。 \*/_ @Retention(RetentionPolicy.RUNTIME)

@Target(ElementType.TYPE) public @interface MyComponent {

}

**src/com/example/minimall/ioc/MyInject.java** **Java**

package com.example.minimall.ioc;

import java.lang.annotation.ElementType; import java.lang.annotation.Retention;

import java.lang.annotation.RetentionPolicy; import java.lang.annotation.Target;

_/\*\* 标记要注入的字段，或在有多个构造器时指定用哪一个，相当于 Spring 的 @Autowired。 \*/_ @Retention(RetentionPolicy.RUNTIME)

@Target({ElementType.FIELD, ElementType.CONSTRUCTOR}) public @interface MyInject {

}

**src/com/example/minimall/ioc/BeanCreationException.java** **Java**

package com.example.minimall.ioc;

import java.io.Serial;

_/\*\* 容器启动或创建组件失败时抛出（名字借鉴 Spring 的同名异常）。 \*/_ public class BeanCreationException extends RuntimeException { @Serial

 private static final long serialVersionUID = 1L; _// 异常类都是可序列化的_

 public BeanCreationException(String message) { super(message);

 }

 public BeanCreationException(String message, Throwable cause) { super(message, cause);

 } }

### Throwable 实现了 Serializable ，所以每个自定义异常都是可序列化的类，不声明 serialVersionUID 时 -

### Xlint:all 会给出警告，这正是 14.4 节的知识。接下来是容器本身：

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

**src/com/example/minimall/ioc/MiniContainer.java** **Java**

package com.example.minimall.ioc;

import java.io.File; import java.io.IOException;

import java.lang.reflect.Constructor; import java.lang.reflect.Field;

import java.lang.reflect.InvocationTargetException; import java.lang.reflect.Modifier;

import java.net.URISyntaxException; import java.net.URL;

import java.nio.file.Files; import java.nio.file.Path;

import java.util.ArrayList; import java.util.Arrays;

import java.util.HashMap; import java.util.LinkedHashSet;

import java.util.List; import java.util.Map;

import java.util.Set; import java.util.stream.Collectors;

import java.util.stream.Stream;

_/\*\* 迷你 IoC 容器：扫描组件、反射创建单例、注入依赖、检测循环依赖。 \*/_ public class MiniContainer {

 private final List\<Class\<?\>\> componentClasses = new ArrayList\<\>(); _// 组件类_ private final Map\<Class\<?\>, Object\> singletons = new HashMap\<\>(); _// 类 → 单例_ private final Set\<Class\<?\>\> inCreation = new LinkedHashSet\<\>(); _// 创建中的类_

 public MiniContainer(String... basePackages) { for (String basePackage : basePackages) {

 scan(basePackage); }

 log("扫描完成，发现 " + componentClasses.size() + " 个组件：" + names(componentClasses));

 for (Class\<?\> type : componentClasses) { getOrCreate(type); _// 启动时创建全部单例，让错误尽早暴露_ }

 log("启动完成，容器中共有 " + singletons.size() + " 个单例"); }

 _/\*\* 按类型获取组件；可以传接口，容器会找到它唯一的实现类。 \*/_ public \<T\> T getBean(Class\<T\> type) {

 return type.cast(getOrCreate(findImplementation(type))); }

 _// ===== 第 1 步：扫描类路径上的包目录，找出带 @MyComponent 的具体类 =====_ private void scan(String basePackage) {

 ClassLoader loader = Thread.currentThread().getContextClassLoader(); URL url = loader.getResource(basePackage.replace('.', '/')); if (url == null \|\| !"file".equals(url.getProtocol())) { throw new BeanCreationException("找不到包目录（不支持 JAR）：" + basePackage); }

 try { Path root = Path.of(url.toURI()); _// 不要用 url.getPath()_ List\<String\> classNames;

 try (Stream\<Path\> files = Files.walk(root)) { _// 递归遍历目录_ classNames = files.map(p -\> root.relativize(p).toString()) .filter(name -\> name.endsWith(".class") && !name.contains("$")) .map(name -\> basePackage + "." + name .substring(0, name.length() - ".class".length())

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 .replace(File.separatorChar, '.')) .sorted()

 .toList(); }

 for (String className : classNames) { Class\<?\> type = Class.forName(className, false, loader); _// 不初始化_ if (type.isAnnotationPresent(MyComponent.class) && !type.isInterface() && !Modifier.isAbstract(type.getModifiers())) { componentClasses.add(type);

 } }

 } catch (IOException \| URISyntaxException \| ClassNotFoundException e) { throw new BeanCreationException("扫描包失败：" + basePackage, e); }

 }

 _// ===== 第 2 步：根据依赖的类型（常常是接口），找到唯一的实现类 =====_ private Class\<?\> findImplementation(Class\<?\> type) {

 List\<Class\<?\>\> candidates = componentClasses.stream() .filter(type::isAssignableFrom) _// type 本身或它的实现类、子类_ .toList();

 if (candidates.isEmpty()) { throw new BeanCreationException("找不到类型为 " + type.getSimpleName() + " 的组件：实现类是否忘了加 @MyComponent，或者不在扫描的包中？"); }

 if (candidates.size() \> 1) { throw new BeanCreationException("类型 " + type.getSimpleName() + " 有多个候选组件 " + names(candidates) + "，无法决定注入哪一个"); }

 return candidates.get(0); }

 _// ===== 第 3 步：创建单例，并在创建过程中检测循环依赖 =====_ private Object getOrCreate(Class\<?\> type) {

 Object existing = singletons.get(type); if (existing != null) {

 return existing; _// 单例：每个组件只创建一次_ }

 if (!inCreation.add(type)) { _// 已经在创建中：依赖绕回来了_ throw new BeanCreationException("检测到循环依赖：" + cyclePath(type)); }

 try { Constructor\<?\> constructor = chooseConstructor(type); Class\<?\>\[\] paramTypes = constructor.getParameterTypes(); Object\[\] args = new Object\[paramTypes.length\];

 for (int i = 0; i \< paramTypes.length; i++) { args\[i\] = getOrCreate(findImplementation(paramTypes\[i\])); _// 先建依赖_ }

 constructor.setAccessible(true); Object bean = constructor.newInstance(args); _// 反射调用构造器_ log("创建 " + type.getSimpleName() + "，构造器参数 " + names(Arrays.asList(paramTypes)));

 injectFields(bean); _// 再处理字段注入_ singletons.put(type, bean);

 return bean; } catch (InvocationTargetException e) {

 throw new BeanCreationException( "创建 " + type.getSimpleName() + " 时构造器抛出异常", e.getCause()); } catch (ReflectiveOperationException e) {

 throw new BeanCreationException( "创建 " + type.getSimpleName() + " 失败：" + e, e);

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 } finally { inCreation.remove(type);

 } }

 _// 只有一个构造器就用它；有多个就用标了 @MyInject 的；都没标就用无参构造器_ private Constructor\<?\> chooseConstructor(Class\<?\> type) throws NoSuchMethodException { Constructor\<?\>\[\] constructors = type.getDeclaredConstructors(); if (constructors.length == 1) {

 return constructors\[0\]; }

 for (Constructor\<?\> constructor : constructors) { if (constructor.isAnnotationPresent(MyInject.class)) { return constructor;

 } }

 return type.getDeclaredConstructor(); }

 _// 字段注入：给标了 @MyInject 的字段赋值_ private void injectFields(Object bean) throws IllegalAccessException { for (Field field : bean.getClass().getDeclaredFields()) { if (field.isAnnotationPresent(MyInject.class)) { Object dependency = getOrCreate(findImplementation(field.getType())); field.setAccessible(true); _// 字段通常是 private 的_ field.set(bean, dependency);

 log(" 字段注入 " + field.getDeclaringClass().getSimpleName() + "." + field.getName());

 } }

 }

 private String cyclePath(Class\<?\> repeated) { return inCreation.stream()

 .dropWhile(c -\> c != repeated) _// 从它第一次出现的位置开始_ .map(Class::getSimpleName)

 .collect(Collectors.joining(" → ", "", " → " + repeated.getSimpleName())); }

 private static String names(List\<Class\<?\>\> types) { return types.stream()

 .map(Class::getSimpleName) .collect(Collectors.joining(", ", "\[", "\]")); }

 private static void log(String message) { System.out.println("\[MiniContainer\] " + message); }

}

### 然后让业务类交给容器管理。14.9.2 节的 InMemoryProductRepository 只需要在类声明前加一个注解（并导

### 入它）：

**src/com/example/minimall/repository/InMemoryProductRepository.java（修改部分）** **Java**

import com.example.minimall.ioc.MyComponent;

@MyComponent public class InMemoryProductRepository implements ProductRepository {

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 _// ……类体与 14.9.2 节完全相同_ }

### OrderService 用构造器注入依赖于接口 ProductRepository ； StockReportService 用字段注入，只为演示 容器的这项能力：

**src/com/example/minimall/service/OrderService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.entity.Product; import com.example.minimall.ioc.MyComponent;

import com.example.minimall.repository.ProductRepository;

import java.math.BigDecimal;

@MyComponent public class OrderService {

 private final ProductRepository productRepository;

 _// 构造器注入：依赖在创建时一次给全，可以声明为 final（本书推荐的方式）_ public OrderService(ProductRepository productRepository) {

 this.productRepository = productRepository; }

 _/\*\* 下单并返回应付金额。为突出容器，这里没有使用第 11 章的 BusinessException。 \*/_ public BigDecimal placeOrder(Long productId, int quantity) { Product product = productRepository.findById(productId).orElseThrow( () -\> new IllegalArgumentException("商品不存在：" + productId)); product.decreaseStock(quantity); _// 库存不足时抛出异常_ return product.getPrice().multiply(BigDecimal.valueOf(quantity)); }

}

**src/com/example/minimall/service/StockReportService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.ioc.MyComponent; import com.example.minimall.ioc.MyInject;

import com.example.minimall.repository.ProductRepository;

import java.util.stream.Collectors;

@MyComponent public class StockReportService {

 @MyInject private ProductRepository productRepository; _// 字段注入：仅为演示容器能力，不推荐_

 public String report() { return productRepository.findAll().stream()

 .map(p -\> p.getName() + " 剩余 " + p.getStock() + " 件") .collect(Collectors.joining("；"));

 } }

### cycle 包中是一对互相依赖的服务：新用户注册时要发新人券，发券前又要检查用户状态，这是真实项目中

### 很常见的循环依赖：

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

**src/com/example/minimall/cycle/UserService.java** **Java**

package com.example.minimall.cycle;

import com.example.minimall.ioc.MyComponent;

@MyComponent public class UserService {

 private final CouponService couponService; _// 新用户注册时要发新人券_

 public UserService(CouponService couponService) { this.couponService = couponService;

 } }

**src/com/example/minimall/cycle/CouponService.java** **Java**

package com.example.minimall.cycle;

import com.example.minimall.ioc.MyComponent;

@MyComponent public class CouponService {

 private final UserService userService; _// 发券前要检查用户状态_

 public CouponService(UserService userService) { this.userService = userService;

 } }

### 最后是演示程序：

**src/com/example/minimall/IocDemoApp.java** **Java**

package com.example.minimall;

import com.example.minimall.ioc.BeanCreationException; import com.example.minimall.ioc.MiniContainer;

import com.example.minimall.service.OrderService; import com.example.minimall.service.StockReportService;

public class IocDemoApp {

| public | static void main | (String\[\] args) { |  |
| --- | --- | --- | --- |
|  |  System.out.println("=====  | 场景 1：正常启动 |  ====="); |
|  | MiniContainer container =  | new MiniContainer | ( |

 "com.example.minimall.repository", "com.example.minimall.service"); OrderService orderService = container.getBean(OrderService.class); StockReportService reportService = container.getBean(StockReportService.class);

 System.out.println("下单成功，应付：" + orderService.placeOrder(1L, 2)); System.out.println("库存报表：" + reportService.report()); try {

 orderService.placeOrder(2L, 1); } catch (IllegalStateException e) {

 System.out.println("下单失败：" + e.getMessage()); }

 System.out.println("再次 getBean 得到同一个对象？" + (container.getBean(OrderService.class) == orderService));

 System.out.println("===== 场景 2：漏扫了 repository 包 ====="); startAndReport("com.example.minimall.service");

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 System.out.println("===== 场景 3：循环依赖 ====="); startAndReport("com.example.minimall.cycle");

 }

| private | static |  | void | startAndReport(String... basePackages) { |
| --- | --- | --- | --- | --- |
| try { |  |  |  |  |
|  | new |  | MiniContainer | (basePackages); |

 } catch (BeanCreationException e) { System.out.println("启动失败：" + e.getMessage());

 } }

}

## 14.12.5 运行结果与关键设计

### 在项目根目录编译并运行（命令见本章开头的说明）：

**Shell**

javac -encoding UTF-8 -Xlint:all -d out $(find src -name "\*.java") java -cp out com.example.minimall.IocDemoApp

### 运行结果（第 2 行与场景 2 的最后一行按页面宽度折行）：

===== 场景 1：正常启动 ===== \[MiniContainer\] 扫描完成，发现 3 个组件：

 \[InMemoryProductRepository, OrderService, StockReportService\] \[MiniContainer\] 创建 InMemoryProductRepository，构造器参数 \[\]

\[MiniContainer\] 创建 OrderService，构造器参数 \[ProductRepository\] \[MiniContainer\] 创建 StockReportService，构造器参数 \[\]

\[MiniContainer\] 字段注入 StockReportService.productRepository \[MiniContainer\] 启动完成，容器中共有 3 个单例

下单成功，应付：598.00 库存报表：机械键盘 剩余 8 件；无线鼠标 剩余 0 件

下单失败：库存不足：无线鼠标 剩余 0，需要 1 再次 getBean 得到同一个对象？true

===== 场景 2：漏扫了 repository 包 ===== \[MiniContainer\] 扫描完成，发现 2 个组件：\[OrderService, StockReportService\]

启动失败：找不到类型为 ProductRepository 的组件：实现类是否忘了加 @MyComponent， 或者不在扫描的包中？

===== 场景 3：循环依赖 ===== \[MiniContainer\] 扫描完成，发现 2 个组件：\[CouponService, UserService\]

启动失败：检测到循环依赖：CouponService → UserService → CouponService

### 把输出与代码对照，几个关键设计就清楚了：

- **面向接口的回报**： OrderService 只知道 ProductRepository 接口，是容器用 isAssignableFrom 找到了 InMemoryProductRepository 。第 33 章换成 MyBatis 实现时， OrderService 一行都不用改，这正是第 8 章“面向接口编程”的意义。
- **单例与共享**： OrderService 扣减了键盘的库存， StockReportService 的报表里键盘随即只剩 8 件，因为 两者拿到的是同一个仓储对象。第 16 章会讲到，单例会被多个线程共享，所以 Spring 的 Bean 应该设计 成无状态的。
- **启动即失败**：容器在构造时就递归创建全部单例（每个组件放入单例池之前，它的依赖都已创建完成）， 漏扫包、循环依赖这类配置错误在启动时立刻暴露，错误信息还指明了类型和依赖路径，而不是等到第一 个请求时才出现莫名其妙的空指针。Spring 默认也在启动时创建全部单例 Bean。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

**只加载、不初始化**：扫描时使用 `Class.forName(name, false, loader)` ，避免触发无关类的静态代码 块； `!name.contains("$")` 跳过了内部类编译出的 `Outer$Inner.class` 。

**常见错误** **把资源 URL 转成路径时用了 url.getPath()**

错误写法：

**Java**

` Path root = Path.of(url.getPath());            `` //  `_或_`  new File(url.getPath()) `

后果：URL 中的空格和中文都经过了百分号编码（Percent-Encoding）。笔者把编译结果放进名为“我 的 项目”的目录中实验： `url.getPath()` 返回

`/C:/.../%e6%88%91%e7%9a%84%20%e9%a1%b9%e7%9b%ae/out/com/example/minimall/service` ， `new` `File(...)` 指向一个不存在的目录， `exists()` 返回 `false` ； `Path.of(...)` 则在 Windows 上直接抛出 `InvalidPathException: Illegal char <:> at index 2` ，因为路径开头的 `/C:` 不是合法的 Windows 路径。你的电脑上一切正常，同学的项目路径里有个空格或中文，容器就“一个组件都扫不到”。 正确写法： `Path.of(url.toURI())` 。 `toURI()` 会正确解码，并处理不同操作系统的路径格式。

**开发者思维** **容器同时支持两种注入，为什么本书坚持构造器注入？**

对比 `OrderService` 和 `StockReportService` 就能看出差别：

- **依赖一目了然**：构造器的参数列表就是全部依赖；字段注入把依赖藏在字段中间，一个类依赖了十几 个对象也不易察觉，而那往往说明它职责过多。
- **可以是 final**：构造器注入的字段可以是 `final` ，依赖创建后不再改变（第 7 章）； `final` 字段必须

在构造器中赋值，而字段注入发生在构造之后，所以不能是 `final` 。

- **便于测试**：单元测试中可以直接 `new OrderService(`假的仓储) （第 49 章）； `new` `StockReportService()` 得到的对象， `productRepository` 是 `null` ，一调用就是 NPE。
- **循环依赖无处藏身**：构造器之间的循环无法“先创建、后赋值”地绕过，会在启动时直接暴露设计问 题。

所以字段注入只出现在少数场景，例如测试类中注入被测对象。

### 14.12.6 与 Spring 的差距

迷你容器只有一百多行，却已经包含了 Spring IoC 的骨架。差距在于工程上的完备性：

| **能力** | **迷你容器** | **Spring** |
| --- | --- | --- |
| 扫描 | 只支持类路径上的目录；用`Class.forName` 加载每个类 | 目录和 JAR 都支持；用 ASM 读取 class 文件，确认是组件才加载 |
| 组件注解 | 只认 `@MyComponent` | `@Component` 及 `@Service` 、 `@Repository` 、 `@Controller` 、`@Configuration` 等，递归识别组合注解 |
| Bean 的来源 | 只有被扫描到的类 | 还有 `@Bean` 工厂方法、自动配置与条件装配（第 30 章） |
| 作用域 | 只有单例 | singleton、prototype、request、session 等 |
| 多个实现 | 直接报错 | `@Primary` 、 `@Qualifier` 、按参数名匹配，或注入 `List` 、 `Map` |

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

| **能力** | **迷你容器** | **Spring** |
| --- | --- | --- |
| 循环依赖 | 一律报错 | 构造器循环无法解决；字段注入的循环可借助三级缓存提前暴露对象，但 Spring Boot 2.6 起默认禁止 |
| 生命周期 | 没有 | @PostConstruct 、 @PreDestroy 、 InitializingBean 、各种 Aware接口 |
| 扩展点与AOP | 没有 | BeanPostProcessor 等扩展点， @Transactional 等代理正是在这里生成 |
| 泛型与线程安全 | 只按原始类型匹配；只在启动时单线程使用 | 支持按泛型匹配，例如 Repository\<Product\> ；容器内部线程安全 |

### 把场景 3 的两个类改成 @Service 、放进 Spring Boot 3.5.16 应用启动，得到的报告与迷你容器异曲同工 （路径已省略，最后一段按页面宽度折行）：

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* APPLICATION FAILED TO START

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Description:

The dependencies of some of the beans in the application context form a cycle:

┌─────┐ \| couponService defined in URL \[jar:nested:/.../CouponService.class\]

↑ ↓ \| userService defined in URL \[jar:nested:/.../UserService.class\]

└─────┘

Action:

Relying upon circular references is discouraged and they are prohibited by default. Update your application to remove the dependency cycle between beans. As a last

resort, it may be possible to break the cycle automatically by setting spring.main.allow-circular-references to true.

### 同一份日志中，底层异常的消息是 Requested bean is currently in creation: Is there an unresolvable

### circular reference or an asynchronous initialization dependency? ：Spring 内部同样维护着一个“正在 创建中的单例”集合，与迷你容器的 inCreation 如出一辙。报告的建议也值得留意：首选是消除循环（例如 把两者共同依赖的逻辑抽到第三个类中），打开 allow-circular-references 只是最后的手段。

## 14.12.7 验收标准

1. 运行 IocDemoApp ，输出与参考结果一致，三个场景全部覆盖。
2. OrderService 、 StockReportService 中没有任何 new 依赖对象的代码。
3. 再增加一个实现 ProductRepository 的组件（如 JdbcProductRepository ），启动时报错指出“有多个候 选组件”及其类名。
4. 去掉 InMemoryProductRepository 上的 @MyComponent ，报错指出找不到 ProductRepository 的组件。
5. 把项目放进路径含空格和中文的目录，扫描结果不变。
6. 能对照 14.12.6 节说出迷你容器与 Spring 至少五处差距。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 14.12.8 扩展挑战

1. **组合注解**：定义被 `@MyComponent` 标注的 `@MyService` ，让容器递归检查“注解上的注解”（14.6.5 节）。
2. **生命周期回调**：支持 `@MyPostConstruct` ，在依赖全部注入后调用被标注的方法。
3. **多实现选择**：支持 `@MyPrimary` ，或在注入点用 `@MyQualifier("inMemoryProductRepository")` 按名字选 择。
4. **字段注入的循环依赖**：先创建对象并放进“提前暴露”的缓存，再注入字段。想一想，为什么构造器注入 的循环无论如何都解决不了（第 28 章的三级缓存）。
5. **扫描 JAR**：URL 的协议是 `jar` 时，用 `java.util.jar.JarFile` 遍历条目。
6. **迷你 AOP**：结合 14.9 节，为方法上标有 `@OperationLog` 的组件生成日志代理再放进单例池，这就是第

29 章 Spring AOP 的雏形。思考：代理只能基于接口时， `getBean(OrderService.class)` 会遇到什么问 题？

### 14.13 面试题

### 初级 Beginner

**Q1. 什么是反射？它有哪些优点和缺点？**

**参考答案：** 反射是在运行时获取类的结构信息（字段、方法、构造器、注解），并动态创建对象、调用方 法、读写字段的能力，入口是 `Class` 对象。优点是灵活：框架能操作写框架时还不存在的类，Spring 的依赖 注入、Spring MVC 调用 Controller、Jackson 序列化、JUnit 执行测试都依赖它。缺点：有性能开销，需要 缓存 `Method` 等对象；失去编译期检查，方法名写错要到运行时才报错； `setAccessible` 能绕过访问控制、破 坏封装；代码难读、难调试，IDE 重构也追踪不到字符串中的方法名。所以反射适合写框架和通用工具，业务 代码应尽量避免。

**考察点：** 能否说清反射为什么是框架的基础，而不是只背“动态获取信息”的定义；能否辩证地说出代价， 以及“缓存反射对象”的优化方向。

**Q2. 注解是什么？@Retention 的三种保留策略有什么区别？**

**参考答案：** 注解是附加在代码元素上的元数据，本身不包含逻辑，必须由编译器、注解处理器或运行时框架 读取才会产生效果。 `@Retention` 决定注解保留到什么阶段： `SOURCE` 只存在于源码，编译后丢弃，如 `@Override` 、Lombok 的 `@Getter` ； `CLASS` 保留在 class 文件中但运行时反射读不到，是不写 `@Retention` 时的默认值； `RUNTIME` 保留到运行时，可以通过反射读取，Spring、JUnit、Bean Validation 的注解都是 `RUNTIME` 。自定义注解如果要在运行时被读取，必须显式声明 `RUNTIME` ，否则 `getAnnotation` 返回 `null` ， 而且不会有任何报错。

**考察点：** 是否理解“注解本身不做任何事”；是否知道默认值是 `CLASS` 及其带来的坑。

**Q3. 获取 Class 对象有哪几种方式？它们有什么区别？**

**参考答案：** 三种： 类名`.class` 、 对象`.getClass()` 、 `Class.forName("`全限定类名`")` 。第一种要求编译时就知 道类，不会触发类的初始化；第二种需要一个对象，得到的是对象的运行时类型；第三种只需要一个字符串，

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

类名可以来自配置或扫描结果，是框架最常用的方式，默认会初始化类、执行静态代码块，类不存在时抛出受 检异常 `ClassNotFoundException` 。用三参数的 `Class.forName(name, false, loader)` 可以只加载不初始化。 对同一个类加载器加载的同一个类，三种方式得到的是同一个 `Class` 对象。

**考察点：** 是否了解类初始化时机的差异；能否说出各自的使用场景。

### 中级 Intermediate

**Q4. getDeclaredMethods() 和 getMethods() 有什么区别？setAccessible(true) 的作用和限制是什么？** **参考答案：** `getMethods()` 返回本类及所有父类、接口中的 public 方法（包括 `Object` 的方法）； `getDeclaredMethods()` 返回本类自己声明的全部方法，包括 private，但不包括继承来的；两者的返回顺序都 没有保证，字段和构造器的 API 同理。 `setAccessible(true)` 关闭 Java 语言层面的访问检查，框架用它读写 私有字段、调用包私有的测试方法。限制来自模块系统：JDK 16 起默认强封装 JDK 内部实现，对 `ArrayList.elementData` 这类成员调用它会抛出 `InaccessibleObjectException` ，只能用 `--add-opens` 显式 开放，且只适合调试和学习。它还会破坏封装，业务代码中不应使用。

**考察点：** API 细节是否清楚；是否了解 JDK 9 之后模块化带来的变化。

**Q5. JDK 动态代理的原理是什么？它和 CGLIB 有什么区别？** **参考答案：** `Proxy.newProxyInstance` 在运行时生成一个代理类（如 `jdk.proxy1.$Proxy0` ），它继承 `java.lang.reflect.Proxy` 并实现指定的接口；代理类的每个方法都只做一件事：调用

`InvocationHandler.invoke(proxy, method, args)` ， `Method` 对象在代理类的静态初始化中查找好并缓存。处 理器在 `invoke` 中执行附加逻辑，再通过反射调用真实对象。CGLIB 则在运行时生成目标类的子类，重写父 类方法来拦截调用，所以不需要接口，但不能代理 final 类和 final 方法。Spring AOP 两种都支持，Spring Boot 默认使用 CGLIB。两者有一个共同点：对象内部通过 `this` 发起的自调用不会经过代理，这是 `@Transactional` 自调用失效的根本原因。

**考察点：** 能否讲出“生成代理类、转发到 handler”的机制；能否联系 final、自调用这些实际问题。

**Q6. Java 原生序列化有什么问题？serialVersionUID 的作用是什么？** **参考答案：** 原生序列化让类实现 `Serializable` ，用 `ObjectOutputStream` 、 `ObjectInputStream` 读写对象。 问题有三：一是安全，反序列化时由字节流决定创建哪些类，并执行它们的 `readObject` 等方法，攻击者可以 用类路径上的类拼出 Gadget Chain 实现远程代码执行；二是只能被 Java 读取，体积大（本章示例中同一个 对象 487 字节，JSON 只有 56 字节），也无法直接阅读；三是版本兼容脆弱。 `serialVersionUID` 是类的序 列化版本号，反序列化时与数据中记录的版本比较，不一致就抛出 `InvalidClassException: local class` `incompatible` ；不显式声明时由类结构自动计算，类一改就变。所以对外接口和缓存优先用 JSON；非用原生 反序列化不可时，用 `ObjectInputFilter` 设置白名单。

**考察点：** 是否知道反序列化漏洞的原理和防御；能否把 `serialVersionUID` 与“升级后缓存读不出来”联系 起来。

**Q7. 反射为什么比直接调用慢？框架是怎样优化的？** **参考答案：** 慢在两个环节：查找时， `getMethod` 要按名字和参数类型搜索，并复制出新的 `Method` 对象；调 用时，实参要装进 `Object[]` 、基本类型要装箱，每次都做参数和访问检查，JIT 也更难内联。笔者粗略测量

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

一千万次调用：直接调用约 10～30 ms，缓存 `Method` 后约 150～300 ms，每次都查找约 700～850 ms， 差距明显，但对单次请求来说开销很小。优化手段：缓存 `Method` 、 `Field` 等元数据（Spring、Jackson 都这 样做，JDK 动态代理也在静态字段中缓存 `Method` ）；把反射集中在启动阶段；热点路径改用 `MethodHandle` 、 `LambdaMetafactory` ，或在编译期生成代码（Lombok、MapStruct）。JDK 18 起核心反射 本身也改用方法句柄实现（JEP 416）。

**考察点：** 能否说清慢在哪里，而不是笼统地说“反射慢”；是否了解缓存和编译期生成这两种主流思路。

### 实践 Practical

**Q8. 如果让你实现一个简单的 IoC 容器，你会怎样设计？怎样检测循环依赖？** **参考答案：** 分三步。一是扫描：把包名转成资源路径，遍历类路径目录中的 class 文件，加载类，筛选出带 组件注解的具体类。二是解析依赖：读取构造器的参数类型，参数是接口时在组件中找唯一的实现类，找不到 或找到多个都要清晰地报错。三是创建：用 `Map` 做单例池，递归地先创建依赖，再反射调用构造器，最后处 理注入字段。检测循环依赖时，维护一个有序的“正在创建中”集合：开始创建时加入，创建完毕移出；递归 中发现要创建的类已在集合里，就说明依赖绕回来了，从它第一次出现的位置截取集合，即可打印出 `CouponService → UserService → CouponService` 这样的路径。Spring 用 `singletonsCurrentlyInCreation` 集合做同样的事；对字段注入的循环，它还能用三级缓存提前暴露半成品对象，但 Spring Boot 2.6 起默认禁 止循环引用。

**考察点：** 能否把扫描、反射、递归、单例池串成完整的设计；能否讲清循环检测的数据结构，并与 Spring 对 照。

**Q9. 如何用注解 + 反射实现参数校验？它和 Bean Validation 是什么关系？** **参考答案：** 定义 `RUNTIME` 、 `@Target(FIELD)` 的约束注解，属性包括错误消息和约束参数（如 `@MinValue("0.01")` ）；校验器遍历 `getDeclaredFields()` ， `setAccessible(true)` 后读取字段值，按字段上 的注解逐条检查，把不通过的字段和消息收集成列表返回，而不是遇到第一个错误就抛异常，这样前端能一次 显示所有错误；除“必填”类约束外，约束对 `null` 不做检查。Bean Validation（Jakarta Validation）是这 套思路的标准规范，Hibernate Validator 是它的实现：Spring MVC 遇到 `@Valid` 参数时调用校验器，失败 抛出 `MethodArgumentNotValidException` ，再由全局异常处理器转成 400 和字段错误列表。 **考察点：** 是否理解声明式校验的原理；是否知道“收集全部错误”“null 交给 @NotNull”这些设计取舍。

### 场景 Scenario

**Q10. 团队新增了基于自定义注解的限流切面 @RateLimit，上线后完全不生效，也没有报错。你会怎样排** **查？**

**参考答案：** 按“注解 → 切面 → 代理与调用路径”的顺序排查。一，注解本身：确认 `@Retention(RUNTIME)` ，可以用一个小测试反射读取，或用 `javap -v` 检查是否位于

`RuntimeVisibleAnnotations` ；确认 `@Target` 与使用位置一致。二，切面：切面类是否被 Spring 扫描到，切 点表达式中注解的全限定名是否写对。三，代理与调用路径：被标注的方法是否属于 Spring 管理的 Bean； 是否是同一个类内部的 `this` 自调用；方法或类是否为 final，导致 CGLIB 无法代理；注解加在接口方法上还

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

是实现类方法上，与切点的匹配方式是否一致。最后打印 `bean.getClass()` ，确认注入的确实是代理类（名字 中带 `$$SpringCGLIB$$` 或 `$Proxy` ）。

**考察点：** 是否有系统化的排查思路；能否把本章的 Retention、代理原理与 Spring AOP 的常见失效原因联 系起来。

**Q11. 供应商每天上传 CSV 文件导入商品，某天起导入的商品名称全是乱码，偶尔还报** **MalformedInputException。怎样排查和处理？**

**参考答案：** 先确认文件的真实编码：用十六进制查看器看一个汉字占 2 字节还是 3 字节，或在编辑器中查看 编码，很可能是对方换了导出工具、改成了 GBK。再检查代码：读取时是否显式指定字符集；用了 `new` `String(bytes)` 、 `FileReader` 等依赖默认字符集的写法时，还要检查运行环境的 JDK 版本是否变了。处理 上：与供应商约定统一使用 UTF-8 并写进接口文档；导入时严格解码，失败就拒绝整个文件并说明原因，不 要宽松解码把乱码写进数据库；必要时提供编码参数、处理 UTF-8 BOM；已写入的乱码数据，根据原始文件 重新导入修复。

**考察点：** 是否理解乱码的本质是编解码不一致；是否有“严格校验、尽早失败”的工程意识和数据修复意 识。

**Q12. 新版本上线后，从 Redis 读取旧缓存时报 InvalidClassException: local class incompatible，下单** **接口大量失败。如何止损？以后如何避免？**

**参考答案：** 原因是缓存使用 Java 原生序列化，类没有显式声明 `serialVersionUID` ，新版本改了类结构，自 动计算的版本号随之改变。止损：让读取缓存失败时降级为查询数据库，并重新写入缓存；或批量删除受影响 的 key，让它们按新格式重建；必要时回滚。避免：缓存改用 JSON 序列化，为 `RedisTemplate` 配置字符串 序列化器加 JSON 序列化器（第 44 章）；key 中带版本前缀，结构不兼容时换前缀；发布前演练“新代码读 旧缓存”。暂时无法替换原生序列化时，至少显式声明 `serialVersionUID` ，并只做兼容性修改。 **考察点：** 能否从异常信息定位到序列化版本问题；是否有先止损、再根治的事故处理思路。

### 14.14 本章小结

- **文件读写**： `Path` 描述位置， `Files` 完成操作。小文件用 `readString` 、 `writeString` ，大文件用 `Files.lines` 逐行处理， `lines` 、 `list` 、 `walk` 返回的流必须关闭。相对路径相对于当前工作目录解析； 服务器目录通过配置给出绝对路径，程序自带的资源走类路径。
- **I/O 流**：字节流原样搬运字节，字符流在其上按字符集编解码， `InputStreamReader` 是桥梁；缓冲流把大 量小的系统调用合并成少量大的调用，flush 或 close 之前数据还在缓冲区里。
- **字符编码**：读写文本时永远显式指定 `StandardCharsets.UTF_8` ；默认字符集在 JDK 18 前后不同。严格解 码失败要尽早报错，不要让乱码进入数据库。
- **序列化**：原生序列化体积大、只能被 Java 读取、版本脆弱，反序列化不可信数据可能导致远程代码执 行；对外接口和缓存优先使用 JSON。
- **注解**：注解是元数据，本身不做任何事。 `@Retention` 决定能活到哪个阶段，运行时要读取必须是 `RUNTIME` ； `@Target` 限定位置； `@Inherited` 只对父类上的类注解有效；组合注解靠框架递归查找元注解 实现。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

- **反射**：以 `Class` 对象为入口，通过 `Field` 、 `Method` 、 `Constructor` 读写字段、调用方法、创建对象。查 找按参数类型精确匹配；目标方法的异常包在 `InvocationTargetException` 中； `setAccessible` 会击穿封 装并受模块系统限制。反射适合写框架，查找结果要缓存。
- **动态代理**：在运行时生成实现接口的代理类，每次调用都转交 `InvocationHandler` ，适合横切逻辑；只能 代理接口，自调用不经过代理。
- **框架原理**：扫描 → 反射读取注解 → 执行逻辑。本章的迷你测试框架、校验器、IoC 容器分别对应 JUnit、Bean Validation、Spring IoC 的核心思路。

**知识连接** **本章知识将在哪里继续使用**

- 第 15 章：类加载、 `Class` 对象与元空间，一次性读入大量数据为什么会 OOM（15.8.2 节）。
- 第 18 章：Maven 的 `src/main/resources` 与类路径资源。
- 第 26、31 章：HTTP 请求体与 JSON 序列化，Spring MVC 用反射调用 Controller 方法。
- 第 28、29 章：Spring IoC 容器、Bean 生命周期、三级缓存；AOP、JDK 动态代理与 CGLIB。
- 第 33、34、35 章：MyBatis 的 Mapper 代理；Bean Validation；统一错误响应中的 `FieldErrorItem` 。
- 第 39、43 章： `@Transactional` 的代理与自调用失效；反序列化漏洞与 OWASP。
- 第 44、45、48 章：Redis 序列化方式的选择、 `@Cacheable` ；JUnit 5 的工作原理。

### 14.15 掌握检查清单（Mastery Checklist）

我能用 `Path` 和 `Files` 完成文本文件的读写、追加、复制、删除和目录遍历，并说出 `readAllLines` 与 `lines` 的内存差异。

我能在 5 分钟内排查相对路径导致的 `NoSuchFileException` ，说清工作目录从何而来。

我能解释缓冲流为什么快，忘记 close 为什么会丢数据。

我能识别依赖默认字符集的代码，复现并解释 GBK 文件按 UTF-8 读取的两种结果（抛异常与乱码）。

我能说出 Java 原生序列化的三个问题和反序列化漏洞的原理，并用 `ObjectInputFilter` 设置白名单。

我能独立定义带属性的自定义注解，并为它选择正确的 `@Retention` 和 `@Target` 。

我能用 `javap -v` 判断一个注解在运行时能否被反射读到。

我能用反射创建对象、调用方法、读写私有字段，并正确处理 `InvocationTargetException` 。

我能根据异常信息区分 `NoSuchMethodException` 、 `IllegalAccessException` 、

`InaccessibleObjectException` 的成因并修复。

我能不看书写出基于注解的迷你测试运行器或校验器。

我能用 `Proxy` 和 `InvocationHandler` 为任意接口添加日志或计时，并解释自调用为什么不会被拦截。

我能写出一个支持组件扫描、构造器注入和循环依赖检测的迷你 IoC 容器，并说出它与 Spring 的至少五 处差距。

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### 14.16 练习答案与解析

**练习 14-1 解答**　`readAllLines` 把整个文件一次性读进内存：2 GB 的日志变成上千万个 `String` 对象，加 上对象头、数组和 `List` 的开销，所需堆内存远超 2 GB（第 15 章），测试环境数据量小才没暴露。改用惰 性的 `Files.lines` ，内存中只保留正在处理的行：

**Java**

```
try (Stream<String> lines = Files.lines(logFile, StandardCharsets.UTF_8)) {    long errorCount = lines.filter(line -> line.contains("ERROR")).count();
}
```

必须使用 try-with-resources，是因为 `Files.lines` 返回的流背后打开着文件，不关闭就会泄漏文件句柄， 定时任务每天运行，泄漏会不断累积（14.1.3 节）。

**练习 14-2 解答**　字节流原样搬运字节；字符流在字节流之上，按某个字符集在字节和字符之间转换。图片是 二进制数据，必须用字节流（ `Files.copy` 或 `InputStream.transferTo` ）：用字符流读写，无法解码的字节会 被替换成 U+FFFD，写回去的图片就损坏了。 `InputStreamReader` 是字节流通往字符流的桥梁，负责按字符 集解码。不传字符集时使用默认字符集：JDK 17 的中文 Windows 上是 GBK，JDK 21 上是 UTF-8（JEP 400），同一行代码在两个环境中行为不同，所以要显式传入字符集。

**练习 14-3 解答**　原生反序列化时，由字节流决定加载哪些类、创建哪些对象，并执行这些类的 `readObject` 等方法，攻击者可以构造字节流，把你类路径上的类拼成调用链，最终执行任意命令（14.4.3 节）。 `transient` 修饰的字段不参与序列化，适合临时、敏感或可以重新计算的数据，例如短信验证码。优先使用 JSON，是因为它跨语言、可读、体积小（本章示例中 56 字节对 487 字节），目标类型由接收方代码决定， 更安全，增删字段通常也能兼容，不会因为 `serialVersionUID` 变化而读不出旧缓存。

**练习 14-4 解答**　`@Override` 只让编译器检查重写是否正确，编译结束就没有用了，所以是 `SOURCE` 。 Lombok 的 `@Getter` 在编译期由注解处理器读取并生成 getter，运行时不再需要，也是 `SOURCE` 。Spring 的 `@Component` 要在程序启动、扫描组件时被读取，必须是 `RUNTIME` 。如果改成 `CLASS` ，Spring 在运行时读不 到它，这个类就不会被注册为 Bean：有别的 Bean 依赖它时，启动失败并报告找不到该类型的 Bean，与迷 你容器的场景 2 相同；没有别的 Bean 依赖它时，它会悄无声息地“消失”，更难排查。 **练习 14-5 解答**　Spring 启动时扫描类路径得到类名，加载类、读取注解，确认是组件后用 `getDeclaredConstructors` 找到构造器，按参数类型找到依赖，再用 `Constructor.newInstance` 创建对象， 与 14.12 节的迷你容器思路相同。“非反射不可”，是因为编写和编译框架时，你的类还不存在，编译器不 可能生成对它的直接调用，只能在运行时根据名字动态操作。业务代码中类型在编写时就已知，直接调用或接 口多态有编译期检查、更快、更易读也更易重构，所以应尽量避免反射（14.7.6 节）。 **练习 14-6 解答**　运行结果：

```
AB
```

`C true` ` Coupon  `静态代码块执行

```
D trueE
```

`Coupon.class` 只是获取 `Class` 对象，不会触发初始化；三参数的 `Class.forName(name, false, loader)` 明 确要求“只加载、不初始化”。单参数的 `Class.forName("Coupon")` 默认初始化类，所以静态代码块在打印

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

### D 之前执行；之后的 new Coupon() 不会再执行它，因为类的初始化只发生一次（第 7 章 7.6.3 节）。三种方 式拿到的是同一个 Class 对象，C、D 两行都是 true 。

### 练习 14-7 解答　运行结果：

1 true 2 false

3 0 4 false

5 false

### 第 1 行： @Audited 带有 @Inherited ， OrderService 从父类继承了它。第 2 行： @Cached 没有

@Inherited ，不被继承。第 3 行： getDeclaredAnnotations() 只返回直接写在 OrderService 上的注解，继 承来的不算；换成 getAnnotations() 才包含 @Audited 。第 4 行： @Inherited 对方法无效，子类重写的 save 上没有注解。第 5 行： @Inherited 只沿父类传递，接口上的注解不会被实现类继承。Spring 的 AnnotatedElementUtils.findMergedAnnotation 等 find 系列方法会进一步搜索接口和父类方法，所以同一 个注解在纯反射和 Spring 中的表现可能不同。

### 练习 14-8 解答　运行结果（耗时为笔者某次运行的数字）：

\[LOG\] 调用 placeOrder\[1\] placeOrder 开始

 检查库存：productId=1 placeOrder 结束

\[LOG\] 返回 null，耗时 3149 微秒 --- \[LOG\] 调用 checkStock\[2\]

 检查库存：productId=2 \[LOG\] 返回 null，耗时 225 微秒

service 是代理对象，调用 placeOrder 时先进入处理器，再被转发给真实对象。在真实对象内部， checkStock(productId) 等价于 this.checkStock(productId) ， this 是真实对象而不是代理，所以没有经过 处理器；从外部直接调用 service.checkStock(2L) 才会被拦截。这正是第 39 章“同一个类中调用 @Transactional 方法，事务不生效”的原因，常见的解决办法是把需要被拦截的方法移到另一个 Bean 中， 通过注入的代理来调用。

### 练习 14-9 解答　参考实现的关键部分（ parse 方法按逗号拆分后 new Product 并 setId ，省略）：

**Java**

public static void export(List\<Product\> products, Path file) throws IOException { List\<String\> lines = new ArrayList\<\>();

 lines.add(HEADER); _// "id,name,price,stock"_ for (Product p : products) {

 lines.add(p.getId() + "," + p.getName() + "," + p.getPrice() + "," + p.getStock());

 } Files.createDirectories(file.toAbsolutePath().getParent());

 Files.write(file, lines, StandardCharsets.UTF\_8); _// 每个元素写成一行_ }

public static List\<Product\> importFrom(Path file) throws IOException { try (Stream\<String\> lines = Files.lines(file, StandardCharsets.UTF\_8)) {

 return lines.skip(1) _// 跳过表头_ .filter(line -\> !line.isBlank())

 .map(ProductCsv::parse)

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 .toList(); }

}

### 库存总价值用 BigDecimal 求和： imported.stream().map(p -\> p.getPrice().multiply(BigDecimal.valueOf(p.getStock()))).reduce(BigDecimal.ZERO, BigDecimal::add) 。导出到 export/products.csv 再导入，运行结果：

导入 2 个商品，总库存 10，库存总价值 2990.00

### 两个细节：先 toAbsolutePath() 再 getParent() ，是因为 Path.of("products.csv").getParent() 返回

### null ，传给 createDirectories 会抛出 NPE； toList() 在流关闭前就已收集完毕，所以在 try 块中返回是 安全的。真实项目中商品名称可能包含逗号、引号和换行，需要按 CSV 规范转义，应使用成熟的 CSV 库，而 不是简单地 split(",") 。

### 练习 14-10 解答　注解与校验逻辑：

**Java**

@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.FIELD)

public @interface MaxLength { int value();

 String message() default "长度超出限制"; }

_// MiniValidator.validate 的循环中增加：_ MaxLength max = field.getAnnotation(MaxLength.class);

if (max != null && value instanceof String s && s.codePointCount(0, s.length()) \> max.value()) { _// 按字符计数_

 errors.add(new FieldErrorItem(field.getName(), max.message())); }

### 在 DTO 的 name 组件上增加 @MaxLength(value = 100, message = "商品名称不能超过 100 个字符") 。分别

### 用 101 个“键”和 100 个表情符号作为名称测试，并打印第二个名称的 length() ，运行结果：

\[FieldErrorItem\[field=name, message=商品名称不能超过 100 个字符\]\] 200 \[\]

### 表情符号在 UTF-16 中由两个 char 组成（代理对），100 个表情的 length() 是 200，按 length() 判断

### 会误判为超长；MySQL utf8mb4 下的 VARCHAR(100) 按字符计数，用 codePointCount 才与数据库语义一 致。顺带一提，第 34 章 Hibernate Validator 的 @Size 对字符串按 length() 计数，遇到表情符号时同样 要留意。

### 练习 14-11 解答　关键代码（ read 方法与 MiniValidator.readField 相同，先 setAccessible(true) 再 field.get(obj) ）：

**Java**

public static String toString(Object obj) { String prefix = obj.getClass().getSimpleName() + "{";

 StringJoiner joiner = new StringJoiner(", ", prefix, "}"); for (Field field : obj.getClass().getDeclaredFields()) {

 if (Modifier.isStatic(field.getModifiers())) { continue; _// 静态字段不属于对象状态_

 }

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 boolean sensitive = field.isAnnotationPresent(SensitiveField.class); joiner.add(field.getName() + "=" + (sensitive ? "\*\*\*\*\*\*" : read(field, obj))); }

 return joiner.toString(); }

### UserAccount 中还有一个静态常量 TABLE ，被正确地跳过了。运行结果：

UserAccount{id=1, username=alice, passwordHash=\*\*\*\*\*\*, phone=\*\*\*\*\*\*}

### 改进方向：为每个类缓存字段列表和“是否敏感”的判断结果（14.7.6 节）；只调用字段值的 toString ，不

### 要递归展开，以免两个对象互相引用时无限递归。第 30 章的 Lombok 提供了 @ToString.Exclude ，可以达 到类似效果。

### 练习 14-12 解答　处理器的核心是 invoke 方法（ call 负责反射调用并拆包

### InvocationTargetException ，与 LoggingHandler 相同）：

**Java**

@Override public Object invoke(Object proxy, Method method, Object\[\] args) throws Throwable {

 if (!method.getName().startsWith("find")) { return call(method, args); _// 只缓存查询方法_

 } String key = method.getName() + Arrays.toString(args); _// 方法名 + 参数作为缓存键_ Object cached = cache.get(key); _// cache 是 ConcurrentHashMap_ if (cached != null) {

 System.out.println("\[CACHE\] 命中 " + key); return cached;

 } System.out.println("\[CACHE\] 未命中 " + key + "，调用真实对象");

 Object result = call(method, args); cache.put(key, result);

 return result; }

### 依次调用 findById(1L) 、 findById(1L) 、 findById(2L) ，再调用一次 findById(1L) 并打印商品名称，运 行结果：

\[CACHE\] 未命中 findById\[1\]，调用真实对象 \[CACHE\] 命中 findById\[1\]

\[CACHE\] 未命中 findById\[2\]，调用真实对象 \[CACHE\] 命中 findById\[1\]

机械键盘

放到生产环境还缺少：过期时间和容量上限，否则内存无限增长；数据更新后的缓存失效，否则商品改价后读 到的仍是旧值；缓存的是可变的 Product 对象，调用方一修改就污染了缓存；多台服务器各自一份缓存，彼 此不一致。第 44、45 章会用 Redis 和 Spring 的 @Cacheable 解决这些问题，而 @Cacheable 本身正是通过 代理实现的。

### 练习 14-13 解答　排查时打印 headers.get(0).length() ，结果是 3 而不是 2；打印第一个字符的码点，得

到 U+FEFF；用十六进制查看器打开文件，开头是 EF BB BF 。原因是 Excel 的“CSV UTF-8”格式会在文件 开头写入 BOM（Byte Order Mark，字节顺序标记）U+FEFF，它的 UTF-8 编码正是 EF BB BF ，而 Java 的 UTF-8 解码器不会自动去掉它。于是第一个列名其实是 "\\uFEFFid" ，看不见却不等于 "id" ， indexOf 返回 -1，再拿 -1 当下标就越界了。修复：

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

**Java**

String header = lines.get(0); if (header.startsWith("\\uFEFF")) {

 header = header.substring(1); _// 去掉不可见的 BOM_ }

笔者实测去掉 BOM 后， indexOf("id") 返回 0。预防：导入工具统一处理 BOM；找不到必需的列时立即给 出明确的错误，例如“缺少列 id，实际表头为……”，而不是带着 -1 继续执行（快速失败）。 **练习 14-14 解答**　代理类 jdk.proxy1.$Proxy0 继承 Proxy 、实现 ProductRepository ，它和 InMemoryProductRepository 是两个互不相干的类，代理对象只能当作接口使用，强制转换成实现类必然失 败；消息中的 is in module jdk.proxy1 也说明它是运行时生成的。修复思路：一是把需要的方法提升到接 口中，调用方只依赖接口，这是首选，也符合第 8 章的面向接口编程；二是确实需要按实现类代理时，改用 基于子类的代理（CGLIB、ByteBuddy），代理对象是实现类的子类，可以赋值给实现类类型。在 Spring 中，按实现类类型获取一个 JDK 代理 Bean，会得到同类的 BeanNotOfRequiredTypeException 。 **练习 14-15 解答**　从 JDK 9 起，JDK 自身被划分为模块， java.base 模块没有向你的代码所在的未命名模 块开放（opens） java.util 包；JDK 16 起（JEP 396）默认强封装 JDK 内部实现，JDK 17 起（JEP 403） 也不能再用 --illegal-access 放宽，所以 setAccessible(true) 抛出 InaccessibleObjectException 。学习 实验可以显式开放这个包，与第 9 章的做法相同：

**Shell**

java --add-opens java.base/java.util=ALL-UNNAMED -cp out CapacityPeek

笔者运行的输出是“容量：32”。业务代码则不应依赖 JDK 的内部字段，它们随时可能改名或删除：需要控 制容量就在构造时指定初始容量，或使用 ensureCapacity 、 trimToSize 等公开 API；某个第三方库必须加 --add-opens 才能运行时，应升级到支持新版 JDK 的版本。

**练习 14-16 解答**　（1） RetentionDemo 的 class 文件末尾有 RuntimeVisibleAnnotations （ RuntimeTag ） 和 RuntimeInvisibleAnnotations （ ClassTag ），找不到 SourceTag ；调试训练中 OrderService 的 createOrder 方法下只有 RuntimeInvisibleAnnotations （ OperationLog ），这正是反射读到 null 的原 因。（2）运行后当前目录下出现 jdk/proxy1/$Proxy0.class 。接口是 public 时，代理类放在 jdk.proxyN 这样的动态模块中；接口不是 public 时，代理类与接口位于同一个包，笔者用练习 14-8 的包私有接口实 验，生成的是 com/example/minimall/proxy/$Proxy0.class 。 javap -p 显示它是继承 Proxy 、实现 ProductRepository 的 final 类，有 5 个静态 Method 字段和一个接收 InvocationHandler 的构造器； javap -c 显示 findById 读取父类字段 h 和静态字段 m3 （编号每次生成时可能不同，笔者也见过 m4 ），把参数 装进 Object\[\] 后调用 InvocationHandler.invoke ，再把返回值强转为 Optional ，与 14.9.2 节的示意代码 一致。

**练习 14-17 解答**　测量部分的关键代码（ p 是一个 Product ， N 为一千万）：

**Java**

Method cached = Product.class.getMethod("getStock"); _// 只查找一次_ for (int round = 1; round \<= 2; round++) { _// 第 1 轮兼作预热_

 long sum = 0; long t0 = System.nanoTime();

 for (int i = 0; i \< N; i++) { sum += p.getStock(); _// 直接调用_

 } long t1 = System.nanoTime();

Java 后端开发完整自学教材 · 第一卷（下） 第 14 章 文件 I/O、注解与反射

 `for` (`int i = 0; i < N; i++) {` `         sum += (Integer) cached.invoke(p);                  `` //  `_复用_`  Method ` }

```
    long t2 = System.nanoTime();    for (int i = 0; i < N; i++) {
```

 ` Method m = Product.class.getMethod("getStock");         `` //  `_每次都查找_ `         sum += (Integer) m.invoke(p); `

 } `// ……`_计算_`  t3 `_，打印三段耗时，并打印_`  sum `

```
}
```

笔者某次运行的结果：

| 第`  1  `轮：直接`  9 ms ` | ，缓存 | `  157 ms `，每次查找`  812 ms `（`300000000`） |  |  |
| --- | --- | ---: | --- | --- |
| 第`  2  `轮：直接`  28 ms ` | ，缓存 | `  268 ms `，每次查找`  712 ms `（`300000000`） |  |  |
| 结论很清楚：缓存  | `Method` 后的反射调用比直接调用慢一个数量级左右，每次都查找又慢好几倍。第二轮不一 |  |  |  |
| 定更快，因为 JIT 编译器何时、以什么方式编译这些循环（例如第一轮的循环通过栈上替换 OSR 单独优 |  |  |  |  |
| 化），以及垃圾回收、CPU 频率变化，都会让单次测量大幅波动；打印  |  |  | `sum` |  是为了防止 JIT 发现结果没人使 |

用而把循环优化掉。要得到可信的数据，应该使用 JMH（Java Microbenchmark Harness），它负责预热、

多次分叉运行、防止无用代码消除，并给出带误差范围的统计结果。

## Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

**PHASE 2 · JAVA CORE · JAVA 核心**

**第 15 章**

# JVM 与内存基础

_Chapter 15 · JVM & Memory Basics_

**本章学习目标**

- 解释 JDK、JRE、JVM 的关系与 JVM 的三大组成部分，说明 Java 11 之后为什么不再单独发行 JRE。
- 用 `javap` 读懂简单方法的字节码，说明解释执行与 JIT 的分工以及“预热”现象的成因。
- 描述类加载的五个阶段与三种内置类加载器，画出双亲委派模型的流程。
- 画出 JVM 运行时数据区，指出哪些线程私有、哪些线程共享，以及各区域可能抛出的错误。
- 用 GC Roots 判断对象能否被回收，解释分代收集、Minor GC 与 Full GC、STW，比较常见收集器

并读懂 `-Xlog:gc` 日志。

- 复现并排查 `Java heap space` 、 `Metaspace` 、 `StackOverflowError` 与三类典型内存泄漏。
- 使用 jps、jcmd、jstat、jstack、jmap、JFR 定位内存增长、CPU 飙高与死锁问题。
- 为容器中的 Spring Boot 应用设置合理的堆大小与诊断参数，并按步骤排查线上 OOM。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 3 章（ `javac` / `java` 、JVM 进程、 `javap` 初识）、第 5 章（调用栈与栈帧、值传递、 `StackOverflowError` ）、第 7 章（栈与堆的内存图、static 与类初始化、对象生命周期）、第 9 章 （HashMap、 `equals` / `hashCode` 、LRU 缓存）、第 11 章（Error 与 Exception）、第 14 章 （ `Class` 对象与反射）。
- **本章解决的问题**：把前面各章“留到第 15 章细讲”的内容收拢成完整的 JVM 心智模型：代码怎样 被加载和执行、对象放在哪里、垃圾怎样回收，以及出了 OOM、栈溢出、CPU 飙高、服务卡死时 怎样用工具找到原因，而不是只会重启。
- **后续应用**：第 16 章（线程栈、ThreadLocal、死锁）、第 28–30 章（Spring 容器与动态代理生成 的类、Spring Boot 启动过程）、第 51–52 章（Docker 与部署中的 JVM 参数）、第 54 章 （Actuator 暴露的 JVM 指标）、第 59 章（性能优化）、第 61 章（故障排查手册）。

### 15.1 JDK、JRE 与 JVM MUST KNOW

第 3 章 3.4.1 节已经给出了三者的定义：**JVM**（Java Virtual Machine，Java 虚拟机）执行字节码；**JRE** （Java Runtime Environment，Java 运行环境）= JVM + 核心类库；**JDK**（Java Development Kit，Java 开发工具包）= JRE + 开发与诊断工具。本节打开 JVM 这个“黑盒子”，看看里面有哪些部件。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 15.1.1 三者的关系与 JVM 的内部结构 MUST KNOW

JDK：开发工具包

开发与诊断工具 javac、javap、jcmd、jstack、

jfr

JRE：运行环境

Java 核心类库

.class 字节码文件

java.base、java.sql 等模块

JVM：Java 虚拟机

类加载子系统 执行引擎 加载、链接、初始化 解释器、JIT、垃圾回收器

运行时数据区 本地方法接口 JNI

堆、虚拟机栈、元空间等

本地库与操作系统

JVM 内部可以粗分为三大部分，本章的结构也按它们展开：

- **类加载子系统（Class Loader Subsystem）**：找到 `.class` 文件，校验后变成 JVM 内部的类结构 （15.3 节）。
- **运行时数据区（Runtime Data Areas）**：程序运行时 JVM 管理的内存，包括堆、虚拟机栈、元空间等 （15.4、15.5 节）。
- **执行引擎（Execution Engine）**：解释器逐条执行字节码，JIT 编译器把热点代码编译成机器码（15.2 节），垃圾回收器自动回收不再使用的对象（15.6 节）。

图中的**本地方法接口**（Java Native Interface，JNI）让 Java 代码能调用 C/C++ 写的本地库，例如读写文 件、网络通信最终都要经过它去调用操作系统。

**通俗理解** **JVM 像一位常驻各国的项目经理**

你写好一份通用的“工作说明书”（字节码），派往不同国家（操作系统、CPU）。每个国家都有一位 懂当地语言的项目经理（该平台的 JVM）：先审核说明书（类加载与校验），再安排工位和仓库（内 存），然后指挥工人照着干（执行引擎），还定期清理没人要的东西（垃圾回收）。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

回到准确的说法：JVM 是一个运行在操作系统之上的程序，它把平台无关的字节码翻译成当前机器的指 令来执行，并负责内存的分配与回收。

### 15.1.2 JVM 是规范，HotSpot 是实现 SHOULD KNOW

“JVM”有两层含义。一层是**规范**：《Java 虚拟机规范》（The Java Virtual Machine Specification）规定 了 class 文件格式、字节码指令集、运行时数据区的逻辑划分，但**不规定**垃圾回收用什么算法、JIT 怎么优 化。另一层是**实现**：最主流的是 OpenJDK 自带的 **HotSpot**，Temurin、Oracle JDK、Amazon Corretto 等发行版都使用它，此外还有 Eclipse OpenJ9、GraalVM 等。

本书说到的元空间、G1、ZGC、 `-XX:` 参数，都是 HotSpot 的实现细节。 `java -version` 最后一行里的 `Server VM` 就是 HotSpot，括号里的 `mixed mode, sharing` 在第 3 章留下了伏笔。换几个启动参数，括号里 的内容会跟着变化（笔者本机的真实输出，只摘录最后一行括号中的部分）：

| **命令** | **最后一行括号中的内容** |
| --- | --- |
| `java -version` | `build 21.0.12.1+1-LTS, mixed mode, sharing` |
| `java -Xint -version` | `build 21.0.12.1+1-LTS, interpreted mode, sharing` |
| `java -Xcomp -version` | `build 21.0.12.1+1-LTS, compiled mode, sharing` |
| `java -Xshare:off -version` | `build 21.0.12.1+1-LTS, mixed mode` |

- `mixed mode` （默认）：解释执行与 JIT 编译混合工作； `-Xint` 只用解释器， `-Xcomp` 强制先编译再执行， 二者都只用于实验（15.2.3 节）。
- `sharing` ：启用了**类数据共享（Class Data Sharing，CDS）**。JDK 把常用核心类预先处理好存成一个归 档文件，启动时直接映射进内存，省去逐个解析的时间； `-Xshare:off` 关闭后， `sharing` 就消失了。

15.3.1 节的类加载日志中会看到它的效果。

### 15.1.3 Java 11 之后的 JRE：jlink 与 JRE 镜像 SHOULD KNOW

**版本说明** **JRE 去哪儿了** 从 JDK 11 开始，Oracle 不再单独发布 JRE。原因是 JDK 9 引入了**模块系统（Java Platform Module** **System，JPMS）**，把 JDK 拆成约 70 个模块（在本机执行 `java --list-modules` 统计为 70 个），并 提供了 `jlink` 工具：每个应用可以只挑选自己用到的模块，生成一个“定制运行时”，不再需要一个人 人相同的大 JRE。Temurin 等发行版仍然提供 JRE 安装包和 `eclipse-temurin:21-jre` 镜像（第 51 章），供只需运行、不需编译的服务器使用。

以 15.3.2 节将要编写的 `ClassLoaderDemo` 为例（它用到了 `java.sql` 模块中的类）。 `jdeps` 分析出它依赖哪 些模块， `jlink` 只打包这些模块（在 PowerShell 中要给 `java.base,java.sql` 加上引号，否则逗号会被当成 数组分隔符）：

**Shell**

```
jdeps --print-module-deps ClassLoaderDemo.class
jlink --add-modules java.base,java.sql --strip-debug --no-man-pages \
      --no-header-files --output minijre./minijre/bin/java --list-modules
```

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

运行结果（Git Bash）：

```
java.base,java.sqljava.base@21.0.12.1
java.logging@21.0.12.1java.sql@21.0.12.1
java.transaction.xa@21.0.12.1java.xml@21.0.12.1
```

用 `du -sh` 统计，完整的 JDK 目录约 329 MB，这个定制运行时只有 54 MB， `java.sql` 依赖的 `java.logging` 、 `java.xml` 等模块被自动带了进来。日常开发仍然安装完整 JDK，部署时用 JRE 镜像或 jlink 让容器更小。注意 **JRE 里没有** `jcmd` **、** `jstack` **这类诊断工具**，15.10 节会讲这种容器里如何排查问题。

### 15.2 从源代码到运行：字节码、解释器与 JIT MUST KNOW

### 15.2.1 一次编译，到处运行的原理 MUST KNOW

**OrderService.java**

源代码：人写的文本

javac 编译（在任何平台编译，产物都一样）

**OrderService.class**

字节码：面向 JVM 的指令，与 CPU、操作系统无关

复制到 Windows、Linux 或 macOS

**各平台的 JVM**

类加载器读入字节码并校验

执行

**解释器与 JIT 编译器**

翻译成当前 CPU 的机器指令（x86-64 或 ARM64）

**CPU 执行**

操作系统负责进程、内存与 I/O

**字节码**（Bytecode）是为一台“虚拟的”栈式计算机设计的指令集：每条指令的操作码只占 1 个字节（名字

由此而来），不对应任何真实 CPU。各平台的 JVM 都理解同一份字节码，再各自翻译成本机指令。所以第 3 章那句话可以说得更完整：**跨平台的是字节码和 JVM 规范，不跨平台的是 JVM 实现本身**。这句口号也有边 界：路径分隔符、换行符、默认编码（第 3 章）、调用的本地库仍与平台有关。

### 15.2.2 用 javap 读懂字节码 SHOULD KNOW

第 3、4 章已经用 `javap -c` 看过几条指令。现在用一个带字段和实例方法的类，把局部变量和操作数栈看清

楚：

`CartLine.java` **Java**

`public` `class` `CartLine` { `private` `final` ` int unitPriceInCents;      `` //  `_单价（分）_

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

 public CartLine(int unitPriceInCents) { this.unitPriceInCents = unitPriceInCents; }

 public int subtotal(int quantity) { int total = unitPriceInCents \* quantity;

 return total; }

 public static void main(String\[\] args) { CartLine line = new CartLine(2\_500);

 System.out.println(line.subtotal(3)); }

}

### javac -g 会在 class 文件中保留局部变量名等调试信息， javap -c -l 同时打印指令和局部变量表：

**PowerShell**

javac -g CartLine.java java CartLine

javap -c -l CartLine

### 运行结果（ java CartLine 输出 7500 ； javap 部分只保留 subtotal 与 main 两个方法，并省略了行号表等 内容）：

 public int subtotal(int); Code:

 0: aload\_0 1: getfield #7 // Field unitPriceInCents:I 4: iload\_1

 5: imul 6: istore\_2

 7: iload\_2 8: ireturn

 LocalVariableTable: Start Length Slot Name Signature

| 0 | 9 | 0 this LCartLine; |
| --- | --- | --- |
| 0 | 9 | 1 quantity I |
| 7 | 2 | 2 total I |

 public static void main(java.lang.String\[\]); Code:

 0: new #8 // class CartLine 3: dup

 4: sipush 2500 7: invokespecial #13 // Method "\<init\>":(I)V 10: astore\_1

 11: getstatic #16 // Field java/lang/System.out:Ljava/io/PrintStream; 14: aload\_1

 15: iconst\_3 16: invokevirtual #22 // Method subtotal:(I)I 19: invokevirtual #26 // Method java/io/PrintStream.println:(I)V 22: return

| 先看局部变量表（LocalVariableTable）： | subtotal |  的 0 号槽位（Slot）是  | this | 。这说明第 7 章的  |  | this |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 并不神秘，**实例方法的第一个参数就是当前对象的引用** |  | ，只是编译器替你传了；1 号槽位是参数  |  |  | quantity |  | ， |
| 2 号槽位是局部变量 total 。 |  |  |  |  |  |  |  |

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

再逐条执行 `subtotal(3)` ，看**操作数栈**（Operand Stack）怎样变化（栈顶在右）：

| **指令** | **做了什么** | **执行后的操作数栈** |
| --- | --- | ---: |
| `aload_0` | 把 0 号槽位的 `this` 压栈 | `this` |
| `getfield #7` | 弹出 `this` ，读取它的字段，把值压栈 | `2500` |
| `iload_1` | 把 1 号槽位的 `quantity` 压栈 | `2500, 3` |
| `imul` | 弹出两个 int，相乘，结果压栈 | `7500` |
| `istore_2` | 弹出栈顶，存入 2 号槽位 `total` | （空） |
| `iload_2` 、 `ireturn` | 取出 `total` 压栈，返回栈顶的值 | `7500` → 返回 |

JVM 的指令几乎都是“从操作数栈取数、算完再放回去”，所以称为**基于栈的指令集**。执行 `javap -v` 还能 看到 `subtotal` 的一行元信息 `stack=2, locals=3, args_size=2` ：编译器已经算好了这个方法最多需要 2 格 操作数栈、3 个局部变量槽位，JVM 每次调用时按这个尺寸分配栈帧（15.4.2 节）。 `main` 中的 `new` 、 `dup` 、 `invokespecial` 、 `astore_1` 四条指令，则是“创建对象”在字节码层面的样子，15.5.1 节会逐条解 释。

**开发者思维** **后端工程师为什么要会看一点字节码？** 你不需要手写字节码，但遇到“代码看起来没问题，行为却很奇怪”的时候， `javap` 是最诚实的证人： `n = n++` 为什么不变（第 4 章）、改了常量却不生效（第 7 章的常量内联）、 `synchronized` 代码块变 成了 `monitorenter` / `monitorexit` 两条指令（第 16 章）、 `finally` 中的代码被编译器复制到了哪几条 执行路径上。更常见的用途是看 `javap -v` 的 `major version` ，确认一个 jar 包是用哪个 JDK 编译的 （第 3 章的 `UnsupportedClassVersionError` ）。

### 15.2.3 解释执行与 JIT 即时编译 MUST KNOW

JVM 拿到字节码后有两种执行方式：

- **解释器（Interpreter）**：读一条字节码、执行一条，启动快，但每次执行都要重新“翻译”，速度慢。
- **即时编译器（Just-In-Time Compiler，JIT）**：在运行过程中统计哪些方法、哪些循环被频繁执行（称 为**热点代码**，HotSpot 的名字正来源于此），把它们编译成本机机器码并缓存起来，之后直接运行机器 码。编译时还会利用运行期收集到的信息做激进优化，例如把小方法内联到调用处、把只有一种实现的接 口调用变成直接调用（第 8 章提过）。

下面的程序把同一段计算连续执行 6 轮，每轮计时：

| `JitWarmupDemo.java` | **Java** |
| --- | --- |
| `public` `class` `JitWarmupDemo` { |  |
| ` //  `_模拟一段“热点代码”_ | _：计算一批订单金额的校验和_ |
| `static` `long` `checksum`(`int` | `  n) { ` |

```
        long sum = 0;
        for (int i = 0; i < n; i++) {
            sum += (i * 31L) % 97;        }
        return sum;    }
    public static void main(String[] args) {
```

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

 for (int round = 1; round \<= 6; round++) { long start = System.nanoTime();

 long result = checksum(2\_000\_000); long micros = (System.nanoTime() - start) / 1\_000;

 System.out.printf("第 %d 轮：%,6d 微秒（结果 %d）%n", round, micros, result); }

 } }

### 分别用默认方式和 -Xint （只用解释器）运行（英文版 Windows 需要加 -Dstdout.encoding=UTF-8 ，见第 3 章 3.5.4 节）：

== java JitWarmupDemo（默认：解释器 + JIT） 第 1 轮： 8,613 微秒（结果 96000059）

第 2 轮： 7,447 微秒（结果 96000059） 第 3 轮： 4,300 微秒（结果 96000059）

第 4 轮： 4,297 微秒（结果 96000059） 第 5 轮： 4,316 微秒（结果 96000059）

第 6 轮： 4,300 微秒（结果 96000059） == java -Xint JitWarmupDemo（只用解释器）

第 1 轮：59,256 微秒（结果 96000059） 第 2 轮：58,531 微秒（结果 96000059）

第 3 轮：63,382 微秒（结果 96000059） 第 4 轮：62,791 微秒（结果 96000059）

第 5 轮：63,836 微秒（结果 96000059） 第 6 轮：63,864 微秒（结果 96000059）

### 两点结论：默认模式下前两轮较慢，第 3 轮起稳定在约 4.3 毫秒，这就是预热（Warm-up）；纯解释执行始 终在 60 毫秒左右，慢了十几倍。想亲眼看到编译发生，可以加上诊断参数 -XX:+PrintCompilation ，下面只 筛选出与 checksum 有关的行：

61 82 % 3 JitWarmupDemo::checksum @ 4 (30 bytes) 61 83 3 JitWarmupDemo::checksum (30 bytes)

61 84 % 4 JitWarmupDemo::checksum @ 4 (30 bytes) 65 82 % 3 JitWarmupDemo::checksum @ 4 (30 bytes) made not entrant

68 84 % 4 JitWarmupDemo::checksum @ 4 (30 bytes) made not entrant 103 188 % 4 JitWarmupDemo::checksum @ 4 (30 bytes)

107 189 4 JitWarmupDemo::checksum (30 bytes) 110 83 3 JitWarmupDemo::checksum (30 bytes) made not entrant

各列依次是：启动后的毫秒数、编译任务编号、标记、编译层级、方法名。 % 表示**栈上替换（On-Stack** **Replacement，OSR）**：循环在第一次调用里就要跑两百万次，JIT 直接把正在执行的循环替换成编译好的 版本， @ 4 是循环开始处的字节码偏移。层级 3 是 C1 编译器（编译快、优化轻，并继续收集运行数据）， 层级 4 是 C2 编译器（编译慢、优化重）。 made not entrant 表示旧版本作废。

### 通俗理解 口译员与讲稿

### 解释器像同声传译：你说一句他翻一句，马上能开始，但每次都要现场翻。JIT 像一位聪明的秘书：发现 某段话你天天要讲，就提前写成当地语言的讲稿，下次直接照着念。写讲稿要花时间，所以只为“经常 讲的话”写。

### 回到准确的说法：HotSpot 先解释执行，同时统计方法调用次数与循环回跳次数，超过阈值后交给 JIT 编译成机器码并缓存在代码缓存（Code Cache）中。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

**开发者思维** **为什么服务刚上线的几分钟接口偏慢？** 刚启动的 Spring Boot 应用，大量代码还在解释执行，很多类要等第一次用到时才加载（15.3 节），所 以最初一批请求明显更慢。成熟的发布流程会让新实例先“热身”：通过健康检查后先放少量流量或发 送预热请求，再逐步切入全部流量（第 52 章）。同理，**测性能不能只跑一次**，正式的微基准测试应使 用 JMH 这类专门工具。 `-Xint` 、 `-Xcomp` 只用于实验，不要用在生产环境。

**深入原理** **分层编译与“退优化” ADVANCED** HotSpot 默认开启**分层编译（Tiered Compilation）**，共 5 层：第 0 层是解释器；第 1–3 层由 C1 编 译，其中第 3 层会插入统计代码、收集分支走向和实际类型；第 4 层由 C2 根据这些统计做深度优化。 C2 的很多优化建立在“假设”之上，例如“这个接口目前只有一个实现类”。一旦假设被打破（比如运 行中加载了第二个实现类），JVM 会**退优化（Deoptimization）**：丢弃编译好的代码，回到解释执 行，之后再重新编译。上面输出里的 `made not entrant` 就是这类“作废”的痕迹。编译后的机器码存 放在**代码缓存**（Code Cache）中，JDK 21 默认最多预留 240 MB（参数 `ReservedCodeCacheSize` ）， 它属于堆外内存（15.4.6 节）。

### 15.3 类加载机制 SHOULD KNOW

`java CartLine` 启动后，JVM 并不会一次性加载所有类，而是**用到哪个类才加载哪个类**。把一个类从 `.class` 字节变成 JVM 中可用的类型，这个过程叫**类加载（Class Loading）**。

### 15.3.1 类的生命周期：加载、链接、初始化 SHOULD KNOW

| **加载** **验证** | **准备** |
| --- | --- |
| 找到字节码，生成 Class 对象 检查格式与字节码安全 | 为静态变量分配内存并置默认值 |
| **解析** | **初始化** |
| 把符号引用换成直接引用 | 执行静态初始化代码 |

其中验证、准备、解析三步合称**链接（Linking）**。之后类进入“使用”阶段，条件满足时还可能被“卸 载”。

1. **加载（Loading）**：根据类的全限定名找到字节流，来源可以是目录、jar 包、JDK 的模块文件，也可以 是运行时动态生成的字节（Spring 的代理类就是这样来的，第 29 章）。JVM 把它解析成内部的类结构 放进元空间（15.4.5 节），并在堆中创建代表它的 `java.lang.Class` 对象，也就是第 14 章反射的入口。
2. **验证（Verification）**：class 文件可能来自任何地方，JVM 不能盲目信任。验证包括检查文件格式（开 头是不是魔数 `CAFEBABE` ），以及字节码不会让操作数栈溢出、不会跳转到方法外、类型使用正确等。把 `CartLine.class` 的第 4 个字节改掉再运行：

```
Error: LinkageError occurred while loading main class CartLine
java.lang.ClassFormatError: Incompatible magic value 3405691583 in class file CartLine
```

3405691583 是十六进制 `CAFEBABF` 的十进制写法，JVM 发现魔数不对，直接拒绝加载。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

3. **准备（Preparation）**：为类的静态变量分配内存，并设置为**默认值**（0、 false 、 null ）。注意此时还 没有执行你写的赋值语句， static int count = 10 在准备阶段之后的值是 0；只有编译期常量（第 7 章

### 7.6.3 节）会在这一步直接得到最终值。练习 15-6 会用一个经典谜题检验你是否真正理解这一步。

4. **解析（Resolution）**：class 文件里对其他类、字段、方法的引用都是“符号”，例如上面 getfield #7 中的 #7 指向常量池里的 CartLine.unitPriceInCents:I 。解析就是把这些符号换成内存中的实际位置。 HotSpot 通常在某条指令第一次执行时才解析它用到的符号。
5. **初始化（Initialization）**：执行编译器生成的类构造器 \<clinit\> ，也就是按书写顺序执行静态变量赋值

### 和静态代码块。什么操作会触发初始化、初始化失败为何会导致 NoClassDefFoundError ，第 7 章 7.6.3 节已经做过完整实验，这里不再重复。

### 用 -Xlog:class+load 可以看到类加载的全过程。笔者用它运行 15.3.2 节的 ClassLoaderDemo ，节选如下

### （路径已改写为示例路径）：

\[0.026s\]\[info\]\[class,load\] java.lang.Object source: shared objects file \[0.026s\]\[info\]\[class,load\] java.io.Serializable source: shared objects file

…… \[0.073s\]\[info\]\[class,load\] ClassLoaderDemo source: file:/C:/Users/you/dev/java-lab/ch15/ ……

\[0.100s\]\[info\]\[class,load\] java.sql.Connection source: jrt:/java.sql

### 一个只有二十几行的小程序，启动时共加载了 674 个类，其中 652 个来自 shared objects file ，也就是

### 15.1.2 节说的 CDS 归档，这是 JVM 启动只需几十毫秒的原因之一。 java.sql.Connection 直到程序第一次 用到它时才从 jrt:/java.sql （JDK 模块文件）加载，印证了“按需加载”。

## 15.3.2 三种类加载器 SHOULD KNOW

### 负责“加载”这一步的组件叫类加载器（ClassLoader）。JDK 9 之后有三个内置类加载器：

- **启动类加载器（Bootstrap ClassLoader）**：由 JVM 内部的 C++ 代码实现，负责 java.base 、 java.logging 、 java.xml 等核心模块。在 Java 代码中它表示为 null 。
- **平台类加载器（Platform ClassLoader）**：负责 java.sql 、 java.net.http 等另一部分平台模块。它取

### 代了 JDK 8 及以前的“扩展类加载器”。

- **应用类加载器（Application ClassLoader）**：负责类路径（classpath）上的类，也就是你写的代码和

### Maven 引入的第三方 jar。

**ClassLoaderDemo.java** **Java**

public class ClassLoaderDemo { public static void main(String\[\] args) {

 print("String（java.base）", String.class); print("java.sql.Connection（java.sql）", java.sql.Connection.class);

 print("ClassLoaderDemo（我们自己的类）", ClassLoaderDemo.class);

 System.out.println("---- 应用类加载器的“父亲链” ----"); ClassLoader loader = ClassLoaderDemo.class.getClassLoader();

 while (loader != null) { System.out.println(loader.getName() + " -\> " + loader.getClass().getName()); loader = loader.getParent();

 } System.out.println("null -\> 启动类加载器（Bootstrap，由 JVM 内部的 C++ 代码实现）"); }

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

 static void print(String label, Class\<?\> type) { ClassLoader loader = type.getClassLoader();

 String name = (loader == null) ? "null（启动类加载器 Bootstrap）" : loader.getName(); System.out.println(label + " 由 " + name + " 加载");

 } }

### 运行结果：

String（java.base） 由 null（启动类加载器 Bootstrap） 加载 java.sql.Connection（java.sql） 由 platform 加载

ClassLoaderDemo（我们自己的类） 由 app 加载 ---- 应用类加载器的“父亲链” ---- app -\> jdk.internal.loader.ClassLoaders$AppClassLoader

platform -\> jdk.internal.loader.ClassLoaders$PlatformClassLoader null -\> 启动类加载器（Bootstrap，由 JVM 内部的 C++ 代码实现）

### 每个类加载器都有一个“父加载器”（ getParent() ），三者组成一条链：app 的父亲是 platform，

### platform 的父亲是启动类加载器。注意这里的“父子”是委派关系，不是 Java 的继承关系。

## 15.3.3 双亲委派模型 SHOULD KNOW

### 类加载器收到加载请求时，按双亲委派模型（Parent Delegation Model）工作：先看自己是否已经加载过； 没有的话先交给父加载器去加载，父加载器再交给它的父亲，一直到启动类加载器；只有父加载器找不到，才 由自己去查找。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

应用类加载器 app 收到请求：加载 OrderService

先委派给父加载器

平台类加载器 platform

再委派给父加载器

启动类加载器 Bootstrap

核心模块中有这个类吗

没有，退回

平台模块中有这个类吗

|  | 有 |  | 没有，退回 |
| --- | --- | --- | --- |
|  | 有 |  | classpath 中有这个类吗 |
|  |  | 有 | 没有 |
|  | 由找到它的加载器定义这个类 |  | 抛出 ClassNotFoundException |
| **通俗理解** | **快递先送总部** |  |  |

收发室收到一个包裹（类名），规矩是先送总部（启动类加载器）问“是你们的吗”，总部不认领再送 分公司（平台类加载器），最后才轮到本部门（应用类加载器）签收。这样写着“总部财务部”的包 裹，任何部门都冒领不了。

回到准确的说法：双亲委派保证核心类永远由更上层的加载器加载，同名的类在整条委派链上只会被加

载一次。

双亲委派带来两个好处。第一，**保护核心类库**。假如你在自己的项目里写一个 `java.lang.String` ，JDK 21

在编译阶段就拒绝了：

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础 java\\lang\\String.java:1: error: package exists in another module: java.base

package java.lang; ^

1 error

即使用 javac --patch-module 这种特殊参数强行编译出 java/lang/String.class ，再放到类路径上运行， JVM 也不会用它：

$ java -cp . java.lang.String Error: Main method not found in class java.lang.String, please define the main method as: public static void main(String\[\] args)

or a JavaFX application class must extend javafx.application.Application

假 String 明明写了 main 方法，JVM 却说找不到：请求被委派到启动类加载器，它加载的是 java.base 里 真正的 String （ -Xlog:class+load 显示它来自 shared objects file ），类路径上的假货根本没机会被读 取。

第二，**保证类的唯一性**。在 JVM 中，一个类由“全限定名 + 定义它的类加载器”共同确定，双亲委派让 String 、 List 这样的类在整个 JVM 里只有一份。

严格地说，JDK 9 之后平台和应用类加载器在委派前会先看类所在的包属于哪个命名模块，直接交给负责该模 块的加载器： java.lang 属于 java.base ，只能由启动类加载器定义。日常按“先问父亲”理解即可，结论 相同。

### 15.3.4 后端中的类加载 ADVANCED

后端框架大量使用自定义类加载器。用第 30 章的方式把一个最简单的 Spring Boot 3.5.16 应用打成可执行 jar 并启动，再用 jcmd \<pid\> VM.classloaders 查看它的类加载器树（ jcmd 见 15.10 节）：

+-- \<bootstrap\> +-- "platform", jdk.internal.loader.ClassLoaders$PlatformClassLoader

 +-- "app", jdk.internal.loader.ClassLoaders$AppClassLoader +-- org.springframework.boot.loader.launch.LaunchedClassLoader

（删去了只含竖线的连接行。） java -jar 时，应用类加载器只加载 Spring Boot 的启动器， BOOT-INF/lib 下的依赖和你写的类都由 LaunchedClassLoader 加载。 jcmd \<pid\> VM.classloader\_stats 显示，这个只有一 个 Controller 的应用中，它加载了 4340 个类，启动类加载器加载了 2467 个。

有些场景会**有意打破**双亲委派：Tomcat 为每个 Web 应用创建独立的类加载器，并优先加载应用自己 WEB- INF/lib 中的类，让同一台 Tomcat 上的应用可以使用同一个库的不同版本；JDBC 驱动、SPI（服务提供者 接口）机制借助线程上下文类加载器，让核心类库“反过来”加载应用提供的实现。

由于类的身份由“类名 + 类加载器”决定，两个加载器各自加载的同名类是两个不同的类型，互相转换会抛 出“自己转不成自己”的 ClassCastException ：强制类型转换时报 class X cannot be cast to class X （括号里会注明两边各由哪个类加载器加载），用 Class.cast 转换时报 Cannot cast X to X 。使用 DevTools 热重启或插件化系统时偶尔会遇到（练习 15-12）。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 15.4 运行时数据区：JVM 的内存地图 MUST KNOW

第 4、5、7 章用“栈和堆”两块内存解释了赋值、方法调用与对象引用。这个简化模型够用，但不完整：类 的信息放在哪里？JIT 编译出的机器码放在哪里？为什么进程占用的内存总比 `-Xmx` 大？本节补全整张地图。

### 15.4.1 一张图看全：线程私有与线程共享 MUST KNOW

《Java 虚拟机规范》规定了五块**运行时数据区（Runtime Data Areas）**。按“是不是每个线程各有一份” 可以分成两组：

线程 1 私有 线程 2 私有

| 程序计数器 | 虚拟机栈 | 本地方法栈 | 程序计数器 | 虚拟机栈 | 本地方法栈 |
| --- | --- | --- | --- | --- | --- |
|  | 一个方法调用一个栈帧 |  |  |  |  |
|  | 局部变量中的引用 |  |  | 局部变量中的引用 |  |

所有线程共享

堆 Heap 对象与数组，GC 的主战场

对象头中的类型指针

方法区，HotSpot 实现为元空 间

类的元数据、方法字节码、运行 时常量池

| **区域** | **存放什么** | **线程私有还是共享** | **可能的错误** | **相关参数** |
| --- | --- | --- | --- | --- |
| 程序计数器 | 当前正在执行的字节码位置 | 私有 | 无 | 无 |
| 虚拟机栈 | 栈帧：局部变量、操作数栈等 | 私有 | `StackOverflowError` | `-Xss` |
| 本地方法栈 | 本地（native）方法的调用 | 私有 | 同上 | HotSpot 与虚拟机栈合一 |
| 堆 | 对象、数组 | 共享 | `OutOfMemoryError: Java heapspace` | `-Xms` 、 `-Xmx` |
| 方法区（元空间） | 类的元数据 | 共享 | `OutOfMemoryError: Metaspace` | -`XX:MaxMetaspaceSize` |

**通俗理解** **工位与公司仓库**

每位员工（线程）都有自己的工位：一张便签记着“做到第几步了”（程序计数器），一摞工作单，最 上面那张是手头正在处理的任务（栈帧）。工位是私人的，别人碰不到。公司还有两处共用的地方：存 放所有货物的大仓库（堆），存放每种产品说明书的档案室（元空间）。

回到准确的说法：线程私有的区域随线程创建而创建、随线程结束而销毁，不存在线程安全问题；共享

区域被所有线程同时访问，堆中的对象由垃圾回收器回收，多线程同时修改同一个对象就会出现第 16

| Java 后端开发完整自学教材 · 第一卷（下） |  | 第 15 章 JVM 与内存基础 |
| --- | --- | --- |
| 章的线程安全问题。 |  |  |
| **15.4.2 程序计数器与虚拟机栈**  | **MUST KNOW** |  |

**程序计数器**（Program Counter Register）记录当前线程正在执行的字节码指令的位置，也就是 `javap` 输出 中每条指令前面的编号。CPU 会在多个线程之间来回切换，切回来时每个线程都要知道自己上次执行到哪 里，所以它必须是线程私有的。它只占很小的空间，是规范中唯一不会抛出 `OutOfMemoryError` 的区域。 **虚拟机栈**（Java Virtual Machine Stack）就是第 5 章 5.4.5 节画过的调用栈。每调用一个方法，压入一个**栈** **帧（Stack Frame）**；方法返回，栈帧弹出。一个栈帧主要包含：

- **局部变量表（Local Variable Table）**：按槽位编号存放参数和局部变量，实例方法的 0 号槽位是 `this` （15.2.2 节）， `long` 、 `double` 各占两个槽位。
- **操作数栈（Operand Stack）**：字节码计算时的临时区域。
- **动态链接与返回地址**：指向所属类的运行时常量池，以便把 `#7` 这样的符号引用解析成真实地址；以及方 法返回后回到调用者的哪条指令继续执行。

栈帧的大小在编译时就确定了， `javap -v` 中的 `stack=2, locals=3` 正是这两个尺寸。每个线程的栈容量由 - `Xss` 决定，64 位 Linux 和 Windows 上默认为 1 MB。栈的深度超过容量，抛出 `StackOverflowError` （第 5 章 5.6.4 节测过不同 `-Xss` 下能递归多少层，15.8.4 节看一个后端中的真实案例）；而每创建一个线程都要为 它分配一块栈内存，线程多到操作系统无法再分配时，抛出的是 `OutOfMemoryError: unable to create` `native thread` （15.8.1 节）。

因为栈是线程私有的，只操作局部变量的代码天然是线程安全的，这正是 Spring 中无状态 Service 可以被多 个请求线程同时调用的原因（第 16 章）。

### 15.4.3 本地方法栈 SHOULD KNOW

**本地方法栈**（Native Method Stack）服务于 `native` 方法，即用 C/C++ 实现、通过 JNI 调用的方法， HotSpot 把它和虚拟机栈合在一起实现。堆栈中的 `(Native Method)` 就是这类方法，例如 15.8.3 节的 `ClassLoader.defineClass1(Native Method)` 。

### 15.4.4 堆 MUST KNOW

**堆**（Heap）是 JVM 管理的最大一块内存，几乎所有对象和数组都在这里分配，被所有线程共享，由垃圾回 收器管理。为了提高回收效率，堆在逻辑上又分为年轻代和老年代（15.6.4 节）。

堆的大小由 `-Xms` （初始大小）和 `-Xmx` （最大值）控制。不指定时，JVM 根据物理内存自动计算。可以用 - `XX:+PrintFlagsFinal` 查看最终生效的值（省略了 `-version` 本身输出的三行，并为排版压缩了空格）：

**Shell**

```
java -XX:+PrintFlagsFinal -version \
  | grep -E " (InitialHeapSize|MaxHeapSize|\w+RAMPercentage) "
   size_t InitialHeapSize      = 255852544    {product} {ergonomic}   double InitialRAMPercentage = 1.562500     {product} {default}
   size_t MaxHeapSize          = 4085252096   {product} {ergonomic}   double MaxRAMPercentage     = 25.000000    {product} {default}
   double MinRAMPercentage     = 50.000000    {product} {default}
```

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

笔者电脑的物理内存约 15.2 GB：初始堆 255852544 字节约 244 MB，就是物理内存的 1/64 （ `InitialRAMPercentage` = 1.5625%），再向上取整到 2 MB 的整数倍；最大堆 4085252096 字节约 3896 MB，就是 1/4（ `MaxRAMPercentage` = 25%），同样向上取整。这就是第 3 章迷你项目中“最大堆内存 3896 MB、已分配 244 MB”的来历。 `{ergonomic}` 表示这个值是 JVM 根据机器情况自动推算的， `{default}` 表 示是内置默认值。物理内存非常小时 JVM 会改用 `MinRAMPercentage` ，容器场景下这几个百分比的意义见

15.9.3 节。

### 15.4.5 方法区与元空间 MUST KNOW

**方法区**（Method Area）是规范中的逻辑概念，存放每个类的元数据：类名、父类、接口、字段和方法的描 述、方法的字节码，以及**运行时常量池（Run-Time Constant Pool）**，即 class 文件中常量池（ `javap -v` 里的 `#1` 、 `#7` ……）在运行时的版本。

HotSpot 在 JDK 8 及以后用**元空间**（Metaspace）实现方法区。元空间不在堆里，而是直接使用本地内存 （Native Memory），默认没有上限： `-XX:+PrintFlagsFinal` 中 `MaxMetaspaceSize` 显示为 18446744073709551615，也就是 64 位无符号整数的最大值。另一个参数 `MetaspaceSize` （默认 21 MB） 不是大小上限，而是“元空间用量第一次达到它时触发一次 GC 尝试卸载类”的阈值，15.8.3 节的 GC 日志 中会看到 `Metadata GC Threshold` 这个原因。

两类数据**不在**元空间：静态变量的值存放在该类的 `Class` 对象中，位于堆上（第 7 章 7.6.1 节）；字符串常 量池中的字符串对象也位于堆上（15.5.3 节）。

**版本说明** **从永久代到元空间** JDK 7 及以前，HotSpot 用一块由 GC 管理、大小固定的**永久代**（Permanent Generation， PermGen）实现方法区，大小由 `-XX:MaxPermSize` 控制。应用服务器反复热部署、动态生成大量类时， 经常出现 `OutOfMemoryError: PermGen space` 。JDK 7 先把字符串常量池和静态变量移到了堆中，JDK 8 彻底删除永久代，改用元空间。JDK 21 已经不认识 `-XX:MaxPermSize` ，带着它启动会直接失败（15.9.1 节的真实报错）。所以看到“方法区就是永久代”“字符串常量池在永久代”这类说法，要知道它们描 述的是 JDK 7 之前的实现。

### 15.4.6 堆之外的内存：代码缓存与直接内存 SHOULD KNOW

规范中的五块区域之外，JVM 进程还会占用其他本地内存，常被统称为**非堆内存**：

- **代码缓存（Code Cache）**：JIT 编译出的机器码（15.2.3 节）。
- **直接内存（Direct Memory）**：通过 `ByteBuffer.allocateDirect` 在堆外分配的缓冲区。NIO 和 Netty 用它减少数据在堆与操作系统之间的复制，第 44 章 Redis 客户端 Lettuce 底层的 Netty 就大量使用直接 内存。上限由 `-XX:MaxDirectMemorySize` 控制，不设置时默认与最大堆大小相同。
- **线程栈**：每个线程的虚拟机栈本身也是本地内存。
- **GC 自身的数据结构、类元数据的符号表、CDS 归档**等。 所以要记住一个等式：**JVM 进程占用的内存 ≈ 堆 + 元空间 + 代码缓存 + 线程栈 + 直接内存 + 其他本地内** **存**。 `-Xmx512m` 的进程实际占用 700 MB 并不奇怪，15.11.1 节会用 Spring Boot 应用实测每一项的大小，这 也是在容器中不能把堆设为容器内存 100% 的根本原因。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 15.5 对象与引用 MUST KNOW

### 15.5.1 new 一个对象，JVM 做了什么 MUST KNOW

第 7 章 7.3.5 节从语言层面讲了 `new` 的步骤，现在落到 JVM 层面。回到 15.2.2 节 `CartLine.main` 的前五条 字节码 `new` 、 `dup` 、 `sipush 2500` 、 `invokespecial <init>` 、 `astore_1` ：

**new #8**

检查 CartLine 是否已经加载、链接并初始化，没有就先完成类加载（15.3 节）

**分配内存**

在堆中划出对象所需的空间，通常只需在线程自己的 TLAB 中移动一下指针

**清零**

对象的所有字段变为 0、false 或 null

**设置对象头**

写入 mark word，以及指向元空间中 CartLine 类元数据的类型指针

**dup**

把新对象的引用复制一份，一份交给构造器，一份留着赋值

**invokespecial 构造器**

执行字段初始值、实例代码块和构造器体（参数 2500 已由 sipush 压栈）

**astore\_1**

把引用存入局部变量表的 1 号槽位，也就是变量 line

前四步都在一条 `new` 指令里完成，所以构造器执行之前字段已经有了默认值。再看“分配内存”：堆是共享 的，如果每次分配都要加锁，速度会很慢。HotSpot 给每个线程在年轻代里预留一小块私有区域，叫**线程本** **地分配缓冲区（Thread Local Allocation Buffer，TLAB）**，在其中分配对象只需把“空闲位置”的指针往 后挪一下，这叫**指针碰撞（Bump the Pointer）**。所以在 Java 中**创建短命对象非常便宜**，昂贵的是让大量 对象长期存活（15.6 节）。

对象的布局在第 7 章 7.2.2 节讲过：对象头（开启压缩指针时 12 字节）+ 字段 + 对齐到 8 的倍数。15.13 节迷你项目中 `jcmd` 统计出的真实数据完全符合这个规则： `record ProductView(Long userId, Long` `productId, Instant viewedAt)` 每个实例 24 字节（12 + 3 × 4）， `Long` 每个 24 字节（12 + 8 = 20，对齐 到 24）， `Instant` 每个 24 字节（12 + 8 + 4）。一条“用户浏览了商品”的记录光这几个对象就要 96 字 节，存的只是两个数字和一个时间。在内存里缓存百万条数据之前，先算一算这笔账。

**深入原理** **逃逸分析与标量替换 ADVANCED** “对象都在堆上分配”是 Java 语义层面的模型，JIT 可以在不改变程序结果的前提下优化它。C2 编译器 会做**逃逸分析（Escape Analysis）**：如果一个对象只在方法内部使用，既没有被返回、也没有被存进

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

字段或传给其他线程（没有“逃逸”），JIT 可以干脆不创建这个对象，把它的字段拆成几个局部变量放 在寄存器或栈上，这叫**标量替换（Scalar Replacement）**。所以在热点代码中创建临时的小对象，实 际开销往往比想象的小。但这只是优化，不要依赖它来写代码，也不要为了“避免创建对象”而把代码 写得难以阅读。

### 15.5.2 对象在堆，引用在栈：再看值传递 MUST KNOW

`main` 中执行 `line.subtotal(3)` 的三条指令是 `aload_1` 、 `iconst_3` 、 `invokevirtual` ：先把 1 号槽位中的值 （一个引用）和常量 3 压入 `main` 的操作数栈， `invokevirtual` 再把它们弹出，放进新栈帧的 0 号和 1 号槽 位。 `subtotal` 执行到 `return` 之前，内存如下：

```
  Java Stack (thread "main")                     Heap +-------------------------------+
```

`  | subtotal(int)                 |  <--  `栈顶：正在执行 `  |   [0] this     = ref ---------+--------+ `

```
 |   [1] quantity = 3            |        |
 |   [2] total    = 7500         |        |    +-------------------------+
 +-------------------------------+        +--->| CartLine                | | main(String[])                |        |    |   unitPriceInCents=2500 |
 |   [0] args     = ref          |        |    +-------------------------+ |   [1] line     = ref ---------+--------+
 +-------------------------------+
```

这张图把第 5 章的“值传递”翻译成了 JVM 的语言：**调用方法就是把调用者槽位中的值复制到被调用者的槽** **位中**。JVM 的指令集里根本没有“把变量本身交给另一个方法”的操作。复制的如果是 3 这样的数值，被调 用方法怎么改都影响不到调用者；复制的如果是引用，两个槽位就指向堆中同一个对象，通过任何一个修改对 象的字段，另一方都能看到。

图中也能看出栈与堆在“回收”上的区别： `subtotal` 返回时栈帧整个弹出，三个槽位随之消失，不需要 GC 参与；堆中的 `CartLine` 对象何时回收，取决于还有没有引用“够得着”它（15.6 节）。

### 15.5.3 字符串常量池在哪里 MUST KNOW

第 6 章 6.2.4 节讲过，字符串字面量会被放进**字符串常量池（String Constant Pool）**，同样内容只保留一 个实例。在 JVM 层面：class 文件的常量池里记录着字面量的文本；第一次执行引用它的 `ldc` 指令时，JVM 到一张全局的哈希表 StringTable 中查找，没有就创建一个 `String` 对象并登记进去。从 JDK 7 开始，**这些** `String` **对象和普通对象一样位于堆中**，不再用到就可以被回收。

把本节和上一节的内容汇总成一张“代码中的东西在哪里”对照表：

| **代码中的东西** | **运行时位置** |
| --- | --- |
| 局部变量 `line` （一个引用） | 虚拟机栈， `main` 栈帧的局部变量表 |
| `new CartLine(2_500)` 创建的对象 | 堆 |
| 字段 `unitPriceInCents` 的值 2500 | 堆，对象内部 |
| 静态变量的值 | 堆，该类的 `Class` 对象中 |
| 字面量 "机械键盘" 对应的 `String` 对象 | 堆，由字符串常量池引用 |
| `CartLine` 的字段描述与方法字节码 | 元空间 |

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

| **代码中的东西** | **运行时位置** |
| --- | --- |
| JIT 编译后的 `checksum` 机器码 | 代码缓存 |

回答“某某存放在哪里”这类问题时，要说清“哪个版本、哪个实现”。例如大量 `intern()` 的字符串在 JDK

7 之后占用的是堆，而不是元空间（15.4.5 节）。

### 15.6 垃圾回收 GC MUST KNOW

在 C 语言里，用 `malloc` 申请的内存必须由程序员 `free` ：忘了释放会泄漏，释放两次或释放后继续使用会让 程序崩溃甚至被攻击。Java 把这件事交给了**垃圾回收器（Garbage Collector，GC）**：你只管创建对象和 “不再引用它”，回收由 JVM 完成。需要回收的主要是堆，其次是元空间（类被卸载时）；虚拟机栈不需要 GC，栈帧随方法返回自动弹出。

GC 要回答三个问题：哪些对象是垃圾？怎么回收？什么时候回收？

### 15.6.1 哪些对象是垃圾：引用计数与可达性分析 MUST KNOW

最直观的办法是**引用计数（Reference Counting）**：每个对象记录有多少个引用指向它，计数归零就回收。 它简单、及时，但有一个致命缺陷：**循环引用**。15.8.4 节的 `Order` 和 `OrderItem` 互相引用，即使外界再也没 有任何变量指向它们，两者的计数也永远是 1，永远不会被回收。

JVM 采用的是**可达性分析（Reachability Analysis）**：从一组称为 **GC Roots** 的根对象出发，沿着引用关 系向下遍历，能走到的对象是“可达的”（存活），走不到的就是垃圾。循环引用的两个对象只要从根出发走 不到，照样会被回收，第 7 章 7.9 节已经提到了这一点。

### 15.6.2 GC Roots MUST KNOW

在 HotSpot 中，可以作为 GC Roots 的主要有：

1. **所有存活线程的栈帧中，局部变量和操作数栈里的引用**：正在执行的方法还要用它们。
2. **类的静态变量引用的对象**：类不被卸载，它们就一直可达，这是静态集合容易造成泄漏的原因。
3. **被** `synchronized` **持有的锁对象**，以及 JNI 代码持有的引用。
4. **JVM 内部的引用**：存活的线程对象、系统类加载器、常驻的异常对象等。
5. 只回收年轻代时（15.6.4 节），**老年代对象指向年轻代对象的引用**也被当作根，JVM 用“卡表”记录这些 跨代引用，避免每次 Minor GC 都扫描整个老年代。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

GC Roots

main 线程栈帧中的 Order 对象 OrderItem 对象

局部变量 order

静态变量

HashMap 对象 ProductView 对象

RECENT\_VIEWS

A 与 B 互相引用 但从任何 GC Root 都走不到 旧购物车对象 A 购物车条目 B

所以都是垃圾

**通俗理解** **手里牵着的气球**

把 GC Roots 想象成你手里攥着的几根绳子，对象是绳子上的气球，气球之间也可以互相拴着。能沿着

绳子连到你手上的气球不会飞走；一串气球彼此拴得再紧，只要没有绳子连到你手上，就会整串飘走。 GC 就是顺着绳子清点还连着的气球，其余的全部收走。

回到准确的说法：对象是否存活，取决于从 GC Roots 出发是否存在一条引用链能到达它，与“有没有 别的对象引用它”无关。

由此得到一个对后端开发极其重要的推论：**Java 中的内存泄漏，就是不再需要的对象仍然被某条引用链连在** **GC Roots 上**。GC 只认“可达”，不知道你还要不要它们（15.8.5 节）。

### 15.6.3 三种基础回收算法 SHOULD KNOW

找出垃圾之后，回收的方式有三种基本思路：

| **算法** | **做法** | **优点** | **缺点** |
| --- | --- | --- | --- |
| 标记-清除（Mark-Sweep） | 标记存活对象，直接清掉其余对象 | 简单，不移动对象 | 留下内存碎片 |
| 标记-复制（Mark-Copy） | 把存活对象复制到另一块空闲区域，原区域整块清空 | 没有碎片，分配极快 | 需要预留空间；存活对象多时复制很慢 |
| 标记-整理（Mark-Compact） | 把存活对象向一端移动，压紧排列 | 没有碎片，不浪费空间 | 移动对象、更新引用的代价高 |

关键在于：**复制算法的成本只与存活对象的数量成正比，与垃圾有多少无关**。一块区域里 98% 的对象都死 了，复制剩下的 2% 就非常快。下一节会看到，JVM 正是利用这一点来设计年轻代的。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 15.6.4 分代收集：年轻代与老年代 MUST KNOW

分代收集建立在两条经验观察之上，称为**分代假说（Generational Hypothesis）**：

- **绝大多数对象朝生夕死**。一次 HTTP 请求创建的请求 DTO、查询出的实体、拼接日志用的字符串，请求 结束就没用了（第 7 章 7.9 节）。
- **熬过越多次 GC 的对象，越难消亡**。缓存中的数据、Spring 单例 Bean 持有的对象，往往从启动一直活到 关闭。

于是 JVM 把堆分成两部分，用不同策略分别回收。以 Serial 和 Parallel 收集器的经典布局为例：

```
 +--------------------------------------+------------------------------------+ |        Young Generation (1/3)        |        Old Generation (2/3)        |
 +----------------------+-------+-------+                                    | |     Eden  (8/10)     | S0    | S1    |                                    |
 +----------------------+-------+-------+------------------------------------+
```

**年轻代**（Young Generation）由一个 **Eden 区**和两个大小相同的 **Survivor 区**（S0、S1，幸存者区）组成， 默认比例 8:1:1（参数 `SurvivorRatio=8` ）；年轻代与**老年代**（Old Generation）默认是 1:2（参数 `NewRatio=2` ）。一个对象的一生通常是这样的：

**new 一个对象**

在 Eden 区分配（通常在 TLAB 中）

Eden 满了

**Minor GC**

存活对象复制到空的 Survivor 区，年龄记为 1，Eden 整块清空

下一次 Minor GC

**在两个 Survivor 区之间来回复制**

每熬过一次 Minor GC，年龄加 1

年龄达到阈值（最大 15），或 Survivor 区放不下

**晋升到老年代**

长期存活的对象：缓存数据、单例 Bean 持有的对象

老年代也快满了

**Major GC 或 Full GC**

回收老年代，停顿时间长得多

年轻代用复制算法：每次 Minor GC 时活下来的对象很少，复制成本低，两个 Survivor 区轮流当“目的

地”，总有一个是空的。老年代的对象大多长期存活，复制不划算，通常用标记-整理或标记-清除。有两种对 象会“提前”进入老年代：一是 Survivor 区放不下的存活对象；二是特别大的对象，例如 G1 中不小于半个 Region 的数组会直接分配到专门的 Humongous 区域（属于老年代），避免在 Survivor 区之间来回复制大 块内存。

### 15.6.5 Minor GC、Major GC、Full GC 与 Stop-The-World MUST KNOW

| **名称** | **回收范围** | **常见触发原因** | **代价** |
| --- | --- | --- | --- |
| Minor GC（YoungGC） | 年轻代 | Eden 区满 | 通常几毫秒 |

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

| **名称** | **回收范围** | **常见触发原因** | **代价** |
| --- | --- | --- | --- |
| Major GC | 老年代 | 老年代占用过高 | 较高 |
| Mixed GC（G1 特有） | 年轻代 + 部分老年代 | 并发标记完成后 | 与 Minor GC 接近 |
| Full GC | 整个堆，通常还包括元空间 | 老年代或元空间不足、 `System.gc()` 、回收速度跟不上分配速度 | 最高，可达数百毫秒到数秒 |

“Major GC”这个说法并不统一，有的资料把它当作 Full GC 的同义词。面试和读日志时，以“回收了哪块 区域”为准。

所有收集器在某些阶段都必须**暂停全部应用线程**，这叫 **Stop-The-World（STW）**。原因很简单：如果一边 标记、移动对象，一边有业务线程在修改引用，GC 看到的对象关系就是错的。JVM 只能在一些称为**安全点** （Safepoint）的位置让线程停下，例如方法返回和循环回跳处。各种收集器的区别不在于“有没有 STW”， 而在于**停多久、多频繁**。

对后端来说，STW 意味着这段时间里所有请求都卡住：一次 1 秒的 Full GC 让正在处理的请求统统慢 1 秒， 监控上表现为响应时间的毛刺；停顿超过健康检查的超时时间，实例还可能被判为故障（第 52、54 章）。

**常见错误** **手动调用 System.gc()，或者以为把变量设为 null 就能立即释放** **错误写法**：在业务代码里调用 `System.gc()` “帮 JVM 释放内存”；在方法末尾把局部变量逐个设为 `null` 。

**后果**： `System.gc()` 默认会触发 Full GC（15.6.7 节日志中的 `Pause Full (System.gc())` ），在大堆上 就是一次长时间的 STW；把局部变量设为 `null` 毫无意义，方法一返回栈帧就弹出了。 **正确写法**：让 JVM 自己决定何时回收。只有**长期存在的容器**（集合、缓存、长生命周期对象的字段）不 再需要某个对象时，才需要主动断开引用，例如第 9 章 ArrayList 删除元素后把空位置为 `null` 。第三方 库滥用 `System.gc()` 时，可以用 `-XX:+DisableExplicitGC` 让它失效。

### 15.6.6 常见垃圾收集器：Serial、Parallel、G1、ZGC MUST KNOW

| **收集器** | **特点** | **适用场景** | **启用参数** |
| --- | --- | --- | --- |
| Serial | 单线程回收，全程 STW | 小堆、单核容器 | `-XX:+UseSerialGC` |
| Parallel | 多线程回收，全程 STW，追求吞吐量（JDK 8 默认） | 批处理、离线计算 | `-XX:+UseParallelGC` |
| G1 | 分 Region、可预测停顿，大部分标记并发进行（JDK 9 起默认） | 通用服务端应用 | `-XX:+UseG1GC` |
| ZGC | 几乎全部工作并发完成，停顿通常低于 1 毫秒 | 大堆、低延迟 | `-XX:+UseZGC` |
| Shenandoah | 并发整理，低延迟 | 低延迟 | -`XX:+UseShenandoahGC` |

**G1**（Garbage-First）是 Spring Boot 应用最常遇到的收集器。它不再把堆切成固定的两大块，而是划分成 许多大小相等的 **Region**（1 MB 到 32 MB 之间，由 JVM 根据堆大小自动选择），每个 Region 动态地充当 Eden、Survivor、Old 或 Humongous（存放不小于半个 Region 的大对象）：

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础 `  +----+----+----+----+----+----+----+----+ `

```
 | E  | O  | S  | E  | H  | H  | O  |    | +----+----+----+----+----+----+----+----+
 | O  |    | E  | O  | E  |    | O  | E  | +----+----+----+----+----+----+----+----+
```

`   E = Eden   S = Survivor   O = Old   H = Humongous    `空白 = 空闲

G1 的工作节奏是：平时做 Young GC；堆占用超过一定比例（初始阈值 45%，运行中自适应调整）时，与业 务线程同时**并发标记**整个堆；随后的 Mixed GC 除了年轻代，还挑选**垃圾最多的老年代 Region** 一起回收， “Garbage-First”由此得名。它尽量把每次停顿控制在目标之内（ `-XX:MaxGCPauseMillis` ，默认 200 毫 秒）。回收速度跟不上分配速度时，G1 会退化为 Full GC，这是线上需要警惕的信号（15.13 节）。 **ZGC** 把标记、移动对象、更新引用几乎全部与业务线程并发完成，STW 只剩几个极短的步骤，停顿时间基本 与堆大小无关。代价是需要更多 CPU 和空闲内存余量：笔者用 128 MB 的小堆运行 ZGC 时，日志中出现了 `Allocation Stall (main) 9.119ms` ，即分配太快、并发回收来不及，业务线程只好停下来等。 JVM 会根据机器配置自动选择收集器：至少 2 个 CPU 且内存不少于约 1792 MB 的“服务器级”机器默认用 G1，否则用 Serial。用 `-XX:ActiveProcessorCount=1` 假装只有 1 个 CPU，就能看到变化：

```
$ java -XX:ActiveProcessorCount=1 -Xlog:gc -version[0.013s][info][gc] Using Serial
```

这一点在容器中很重要：JVM 会把容器的 CPU 配额和内存上限当作“这台机器”的配置，给容器只分配 1 个 CPU，或者内存上限低于约 1792 MB（例如常见的 1 GB）时，你的 Spring Boot 应用会悄悄换成 Serial GC（15.11.2 节）。

**版本说明** **CMS 的退场与分代 ZGC**

- CMS（Concurrent Mark Sweep）曾是低延迟场景的主流选择，JDK 9 被标记为弃用，JDK 14 被 删除。在 JDK 21 上使用 `-XX:+UseConcMarkSweepGC` 会直接报错 `Unrecognized VM option` `'UseConcMarkSweepGC'` ，JVM 无法启动。
- ZGC 在 JDK 15 成为正式功能。JDK 21 引入了**分代 ZGC**，需要同时指定 `-XX:+UseZGC -` `XX:+ZGenerational` ；JDK 23 起分代模式成为默认，JDK 24 移除了不分代模式。本书以 JDK 21 为 准。

**开发者思维** **应该选哪个收集器？要不要调 GC 参数？** 绝大多数 Spring Boot 服务用默认的 G1 就很好：先把堆大小设对（15.9 节），再看监控数据，**没有证** **据不要调参**，网上流传的长串 GC 参数往往针对某个旧版本、某种负载，照搬可能适得其反。值得考虑 更换的情况：堆达到几十 GB 且对延迟极其敏感，压测 ZGC；纯后台批处理更看重吞吐，试试 Parallel；1 个 CPU、几百 MB 内存的小容器，Serial 开销最小。换收集器只改一个参数，但必须在接近 真实的负载下对比吞吐量、停顿时间和 CPU 占用后再决定。

### 15.6.7 读懂 GC 日志：-Xlog:gc MUST KNOW

GC 日志是判断内存是否健康的第一手资料。下面的程序模拟一个后端服务：启动时加载约 30 MB 的“热门 商品缓存”（长期存活），然后处理 10 万次请求，每次创建 10 KB 的临时数据（朝生夕死）：

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

**GcLogDemo.java** **Java**

import java.util.ArrayList; import java.util.List;

public class GcLogDemo { _// 长期存活：模拟启动时加载的“热门商品缓存”，共约 30 MB_

 static final List\<byte\[\]\> HOT\_PRODUCT\_CACHE = new ArrayList\<\>();

 public static void main(String\[\] args) { for (int i = 0; i \< 480; i++) {

 HOT\_PRODUCT\_CACHE.add(new byte\[64 \* 1024\]); }

 _// 短命对象：模拟 10 万次请求，每次创建约 10 KB 的临时数据_ long checksum = 0;

 for (int request = 0; request \< 100\_000; request++) { byte\[\] responseBody = new byte\[10 \* 1024\];

 checksum += responseBody.length; }

 System.out.println("处理完成，checksum = " + checksum); System.gc(); _// 仅为演示 Full GC，业务代码不要调用_

 } }

### 用 128 MB 的固定堆运行，并用 -Xlog:gc 打开基本的 GC 日志：

**Shell**

java -Xms128m -Xmx128m -Xlog:gc GcLogDemo

### 运行结果（共 19 行，省略了中间几行）：

\[0.012s\]\[info\]\[gc\] Using G1 \[0.074s\]\[info\]\[gc\] GC(0) Pause Young (Normal) (G1 Evacuation Pause) 22M-\>21M(128M) 8.186ms \[0.081s\]\[info\]\[gc\] GC(1) Pause Young (Normal) (G1 Evacuation Pause) 35M-\>32M(128M) 5.233ms \[0.084s\]\[info\]\[gc\] GC(2) Pause Young (Normal) (G1 Evacuation Pause) 55M-\>32M(128M) 1.308ms \[0.090s\]\[info\]\[gc\] GC(3) Pause Young (Normal) (G1 Evacuation Pause) 66M-\>32M(128M) 0.432ms \[0.101s\]\[info\]\[gc\] GC(4) Pause Young (Normal) (G1 Evacuation Pause) 95M-\>32M(128M) 0.459ms \[0.109s\]\[info\]\[gc\] GC(5) Pause Young (Normal) (G1 Evacuation Pause) 101M-\>32M(128M) 0.461ms ……（GC(6) 到 GC(14) 与下一行几乎相同）

\[0.193s\]\[info\]\[gc\] GC(15) Pause Young (Normal) (G1 Evacuation Pause) 108M-\>32M(128M) 0.487ms 处理完成，checksum = 1024000000

\[0.216s\]\[info\]\[gc\] GC(16) Pause Full (System.gc()) 63M-\>30M(128M) 3.254ms

### 以 GC(2) 这一行为例，逐段解读：

| **片段** | **含义** |
| --- | --- |
| \[0.084s\] | JVM 启动后经过的时间 |
| GC(2) | 第 3 次 GC（编号从 0 开始） |
| Pause Young (Normal) | 一次年轻代回收的停顿， Normal 表示普通的 Young GC |
| (G1 Evacuation Pause) | 触发原因：Eden 用完了，需要把存活对象“疏散”出去 |
| 55M-\>32M(128M) | 回收前堆用了 55 MB，回收后剩 32 MB，括号中是当前堆的总大小 |
| 1.308ms | 这次停顿持续了 1.3 毫秒 |

### 从整段日志能读出三件事：

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

1. **回收后的值反映了存活数据量**。从 GC(2) 起每次回收后都稳定在 32 MB，约等于 30 MB 缓存加少量其 他对象，10 KB 的临时数据全部死在了年轻代。健康的服务就是这样一条锯齿：涨上去，回收后落回同一 水平。“回收后”的值一次比一次高，就要怀疑内存泄漏（15.13 节）。
2. **停顿时间取决于存活对象，而不是垃圾**。最早的 GC(0) 、 GC(1) 用了 8 毫秒和 5 毫秒，因为刚创建的 30

### MB 缓存还在年轻代，需要被复制；它们进入老年代后，每次回收 80 MB 垃圾只用 0.5 毫秒，印证了

### 15.6.3 节“复制成本与存活对象成正比”。

3. **System.gc() 触发的是 Full GC**：最后一行 Pause Full (System.gc()) 回收了整个堆。

### 想看对象在各区域之间怎样移动，把参数换成 -Xlog:gc\* （星号表示所有带 gc 标签的日志，如 gc,heap 、

### gc,phases ），就会得到每次 GC 的详细信息。下面摘取前两次 GC 中关于 Region 的行：

\[0.074s\]\[info\]\[gc,heap \] GC(0) Eden regions: 23-\>0(14) \[0.074s\]\[info\]\[gc,heap \] GC(0) Survivor regions: 0-\>3(3)

\[0.074s\]\[info\]\[gc,heap \] GC(0) Old regions: 0-\>19 \[0.074s\]\[info\]\[gc,heap \] GC(0) Humongous regions: 0-\>0

\[0.080s\]\[info\]\[gc,heap \] GC(1) Eden regions: 14-\>0(23) \[0.080s\]\[info\]\[gc,heap \] GC(1) Survivor regions: 3-\>3(3)

\[0.080s\]\[info\]\[gc,heap \] GC(1) Old regions: 19-\>30

128 MB 的堆被分成 1 MB 一个的 Region。第一次 GC 清空了 Eden 中的 23 个 Region，存活的缓存远超 Survivor 区能容纳的 3 个 Region，于是 19 个 Region 的数据直接晋升到老年代；第二次 GC 后老年代达到 30 个 Region，缓存全部“定居”老年代，这就是 15.6.4 节说的“Survivor 区放不下就提前晋升”。 换成其他收集器，日志的措辞会有所不同（同一个程序；Serial 同样用 128 MB 堆，ZGC 在 128 MB 下会出 现 15.6.6 节说的 Allocation Stall，所以改用 512 MB）：

== -XX:+UseSerialGC \[0.013s\]\[info\]\[gc\] Using Serial

\[0.070s\]\[info\]\[gc\] GC(0) Pause Young (Allocation Failure) 34M-\>30M(123M) 8.119ms \[0.075s\]\[info\]\[gc\] GC(1) Pause Young (Allocation Failure) 64M-\>30M(123M) 2.172ms

\[0.156s\]\[info\]\[gc\] GC(30) Pause Full (System.gc()) 31M-\>30M(123M) 1.939ms == -Xmx512m -XX:+UseZGC -XX:+ZGenerational，-Xlog:gc\* 中与停顿有关的行

\[0.098s\]\[info\]\[gc,phases \] GC(0) Y: Pause Mark Start (Major) 0.024ms \[0.100s\]\[info\]\[gc,phases \] GC(0) Y: Pause Mark End 0.018ms

\[0.105s\]\[info\]\[gc,phases \] GC(0) Y: Pause Relocate Start 0.007ms

### Serial 的触发原因写作 Allocation Failure （分配失败，即 Eden 满了）；ZGC 的停顿通常只有几到几十微

### 秒（多次运行中偶尔出现一两百微秒的），比 G1 的 0.5 毫秒又小了一个数量级。

### 生产环境应该把 GC 日志写入文件并自动滚动，避免撑满磁盘：

**Shell**

java "-Xlog:gc\*:file=logs/gc.log:time,uptime,level,tags:filecount=5,filesize=20m" \\ -Xms128m -Xmx128m GcLogDemo

### -Xlog 的格式是“标签:输出:装饰:输出选项”： gc\* 是要记录的标签； file=logs/gc.log 写入文件（目录需

### 事先存在）； time,uptime,level,tags 是每行开头的装饰，有了 time ，每行都以 \[2026-11- 01T20:19:41.292+0800\]\[0.084s\] 这样的真实时间开头，方便与业务日志对照； filecount=5,filesize=20m 表 示最多保留 5 个、每个 20 MB 的文件。参数加了引号，PowerShell 就不会错误解析其中的逗号和星号。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 15.7 强引用、软引用、弱引用与虚引用 ADVANCED

### 前面说的“引用”都是强引用（Strong Reference）： Product p = new Product() 中的 p 。只要强引用可 达，对象就绝不会被回收，哪怕内存即将耗尽、JVM 宁可抛出 OOM。 java.lang.ref 包还提供了三种“更 弱”的引用，让对象在特定条件下可以被回收：

| **引用类型** | **什么时候被回收** | **get() 返回** | **典型用途** |
| --- | --- | --- | --- |
| 强引用 | 可达就不回收 | 不适用 | 普通变量与字段 |
| 软引用 SoftReference | 内存不足时；抛出 OOM 之前一定会被清除 | 回收前返回对象 | 对内存敏感的缓存 |
| 弱引用 WeakReference | 下一次 GC 时 | 回收后返回null | WeakHashMap 、 ThreadLocal 内部 |
| 虚引用PhantomReference | 对象被回收后，引用本身进入队列 | 永远返回 null | 对象被回收后清理堆外资源 |

### 用一个程序同时观察四种引用（软引用指向 8 MB 数组，弱引用指向 1 MB 数组，用 64 MB 的小堆运行）：

**ReferenceDemo.java** **Java**

import java.lang.ref.PhantomReference; import java.lang.ref.ReferenceQueue;

import java.lang.ref.SoftReference; import java.lang.ref.WeakReference;

import java.util.ArrayList; import java.util.List;

public class ReferenceDemo { public static void main(String\[\] args) throws InterruptedException { byte\[\] strong = new byte\[4 \* 1024 \* 1024\]; _// 强引用_ SoftReference\<byte\[\]\> soft = new SoftReference\<\>(new byte\[8 \* 1024 \* 1024\]); WeakReference\<byte\[\]\> weak = new WeakReference\<\>(new byte\[1024 \* 1024\]); ReferenceQueue\<Object\> queue = new ReferenceQueue\<\>();

 PhantomReference\<Object\> phantom = new PhantomReference\<\>(new Object(), queue);

 report("创建之后", strong, soft, weak, "get()=" + phantom.get()); System.gc(); _// 仅为演示，业务代码不要调用_ Thread.sleep(100);

 report("一次 GC 后", strong, soft, weak, "已入队=" + (queue.poll() == phantom));

 List\<byte\[\]\> pressure = new ArrayList\<\>(); try {

 while (true) { pressure.add(new byte\[1024 \* 1024\]); _// 不断申请内存，制造压力_ }

 } catch (OutOfMemoryError e) { _// 仅为演示，业务代码不要捕获 OOM_ pressure = null; _// 释放压力数据，让后面的代码能继续运行_ }

 report("内存耗尽后", strong, soft, weak, "-"); }

 static void report(String stage, byte\[\] strong, SoftReference\<byte\[\]\> soft, WeakReference\<byte\[\]\> weak, String phantomInfo) { System.out.printf("%s：强=%s，软=%s，弱=%s，虚引用 %s%n", stage, strong != null, soft.get() != null, weak.get() != null, phantomInfo);

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础 }

```
}
```

运行结果（ `java -Xmx64m ReferenceDemo` ）：

创建之后：强`=true`，软`=true`，弱`=true`，虚引用`  get()=null ` 一次`  GC  `后：强`=true`，软`=true`，弱`=false`，虚引用 已入队`=true`

内存耗尽后：强`=true`，软`=false`，弱`=false`，虚引用 -

一次 GC 之后，只被弱引用指向的 1 MB 数组立即被回收；只被虚引用指向的 `Object` 也被回收，虚引用进入 队列，程序由此得知“那个对象已经不在了”。软引用指向的 8 MB 数组熬过了这次 GC，直到堆被耗尽， JVM 才在抛出 OOM 之前把它清除。强引用始终有效。

这几种引用在后端代码中很少直接使用，但它们藏在你天天用的类库里： `ThreadLocal` 内部的 `ThreadLocalMap` 用弱引用指向 `ThreadLocal` 对象本身，值却是强引用，这是 15.8.5 节 ThreadLocal 内存泄 漏的根源；JDK 内部的清理器（Cleaner）基于虚引用， `DirectByteBuffer` 对象被回收后，正是靠它释放对 应的堆外内存，JDK 9 起还提供了公开的 `java.lang.ref.Cleaner` 供应用使用。

**开发者思维** **为什么不推荐自己用软引用做缓存？** 软引用看起来是缓存的完美搭档：内存够就留着，不够就丢弃。实际上它有三个问题：何时清除由 GC 决定，命中率无法预测；内存紧张时可能**一次性全部清空**，大量请求瞬间打到数据库；大量软引用还会 增加 GC 的工作量。现代项目更推荐有明确容量上限和过期时间的缓存，例如本地缓存库 Caffeine，或 第 44、45 章的 Redis。自己决定缓存多少、缓存多久，比交给 GC 去猜可靠得多。

### 15.8 常见内存问题：OOM、栈溢出与内存泄漏 MUST KNOW

### 15.8.1 OutOfMemoryError 的几种面孔 MUST KNOW

`OutOfMemoryError` （简称 OOM）表示 JVM 无法再为某块内存区域分配空间，它和 `StackOverflowError` 一 样属于 `Error` （第 11 章）。排查的第一步是**看冒号后面的信息**，它直接指出是哪块内存出了问题：

| **错误信息** | **含义** | **常见原因** |
| --- | --- | --- |
| `Java heap space` | 堆放不下新对象了 | 内存泄漏；一次加载过多数据；堆设得太小 |
| `GC overhead limit exceeded` | 绝大部分时间都在 GC，却几乎回收不到内存（Parallel GC 会报告） | 与上一行相同 |
| `Metaspace` | 元空间满了 | 动态生成的类过多；类加载器泄漏 |
| `Cannot reserve ... directbuffer memory` | 直接内存超过上限 | NIO、Netty 的缓冲区没有及时释放 |
| `unable to create nativethread` | 操作系统无法再创建线程 | 线程泄漏；无界线程池（第 16章） |
| `Requested array size exceedsVM limit` | 要创建的数组超过 JVM 的上限 | 程序 bug，例如长度计算错误 |

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 笔者在本机用小参数逐一复现了其中五种，下面是各自异常信息的第一行（过长的一行做了折行）：

java.lang.OutOfMemoryError: Java heap space java.lang.OutOfMemoryError: GC overhead limit exceeded

java.lang.OutOfMemoryError: Metaspace java.lang.OutOfMemoryError: Cannot reserve 1048576 bytes of direct buffer memory (allocated: 16777216, limit: 16777216)

java.lang.OutOfMemoryError: Requested array size exceeds VM limit

## 15.8.2 Java heap space：堆被撑满 MUST KNOW

### 后端最常见的 OOM 有两类：一类是内存泄漏，对象只增不减，几小时或几天后耗尽堆（15.8.5 节与 15.13 节）；另一类是单次请求的峰值过大，例如把一张大表一次性查进内存。下面先看后一类。

### 调试训练 运营点击“导出全部订单”，服务直接 OOM

### 现象（Symptom）：后台的“导出全部订单为 CSV”功能，在测试环境好好的，上线后一点击，服务

### 就报 OOM，其他用户的请求也跟着失败。下面的程序模拟这段导出逻辑，用 32 MB 的小堆让问题很快 出现：

**OrderExportDemo.java** **Java**

import java.math.BigDecimal; import java.util.ArrayList;

import java.util.List;

public class OrderExportDemo { record Order(Long id, String orderNo, Long userId,

 BigDecimal totalAmount, String status) { }

 public static void main(String\[\] args) { List\<Order\> all = new ArrayList\<\>(); _// 一次性把“全部订单”装进内存_ for (long id = 1; ; id++) {

 String orderNo = "20261101083000123" + String.format("%06d", id % 1\_000\_000); all.add(new Order(id, orderNo, id % 5\_000, new BigDecimal("199.00"), "PAID")); if (id % 100\_000 == 0) {

 System.out.println("已加载订单：" + id); }

 } }

}

**Shell**

java -Xmx32m -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=dumps OrderExportDemo

### （ dumps 是事先建好的目录。目录不存在时，JVM 会把转储直接写成一个名为 dumps 的文件，15.9.2 节会专门讨论这个参数的写法。）

### 错误信息（Error Message）：

已加载订单：100000 java.lang.OutOfMemoryError: Java heap space

Dumping heap to dumps\\java\_pid316580.hprof ... Heap dump file created \[50079723 bytes in 0.085 secs\]

Exception in thread "main" java.lang.OutOfMemoryError: Java heap space at java.base/java.util.Formatter.format(Formatter.java:2791)

at java.base/java.util.Formatter.format(Formatter.java:2728)

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础 `at java.base/java.lang.String.format(String.java:4379)`

```
at OrderExportDemo.main(OrderExportDemo.java:12)
```

**可能原因（Possible Causes）**：1. 一次性加载的数据量超过了堆容量；2. 某处存在内存泄漏，导出只 是“最后一根稻草”；3. 堆本身设置得过小。

**排查过程（Investigation）**：1. 看信息： `Java heap space` ，是堆的问题。2. 看堆栈，但不要被栈顶迷 惑：栈顶是 `String.format` 内部的 `Formatter.format` ，可它不是凶手，只是恰好在堆满的那一刻申请 内存的代码（多运行几次，栈顶会落在不同的位置）。真正的线索是第 12 行所在的循环。3. 因为加了 `-XX:+HeapDumpOnOutOfMemoryError` ，JVM 在崩溃前把整个堆写成了 `java_pid316580.hprof` （**堆转储，** **Heap Dump**；转储格式要为每个对象记录额外信息，所以文件比 32 MB 的堆还大）。用 VisualVM 或 Eclipse MAT 打开它（15.10.6 节），按占用排序，最大的是一个 `ArrayList` ，里面是十几万个 `OrderExportDemo$Order` 及其引用的 `String` 、 `BigDecimal` 、 `Long` ；它到 GC Roots 的引用链指向 `main` 线程栈帧中的局部变量 `all` 。

**根本原因（Root Cause）**：导出逻辑把所有订单同时放进一个 `List` ，内存占用与订单总数成正比，测 试环境只有几百条，线上有几百万条。这不是泄漏（请求结束后对象就能回收），而是**单次处理的数据** **量没有上限**。

**修复（Fix）**：分批读取、分批写出，同一时刻内存里只有一批数据。核心循环如下（ `fetchBatch` 模拟 按主键分页查询，完整代码与上面类似，省略）：

**Java**

```
long exported = 0;long lastId = 0;
```

`while` (`true) {` ` List<Order> batch = fetchBatch(lastId, BATCH_SIZE);    `` //  `_每次只查_`  1000  `_条_

```
    if (batch.isEmpty()) {        break;
```

 } `     exported += writeCsv(batch);        `` //  `_写完这一批，下一轮_`  batch  `_指向新列表，旧的变成垃圾_ `     lastId = batch.get(batch.size() - 1).id(); `

```
}
```

同样用 `-Xmx32m` 运行，模拟 100 万条订单：

导出完成：` 1000000  `条，当前堆占用约`  6 MB `

**预防（Prevention）**：所有“可能返回很多行”的查询都要分页或流式处理（第 20、38 章）；接口的 分页参数要设上限，例如每页最多 100 条（第 27 章）；导出这类重任务改为异步生成文件、完成后通 知下载（第 57 章）；生产环境始终开启 `-XX:+HeapDumpOnOutOfMemoryError` （15.9.2 节），出事时才有 证据可查。

### 15.8.3 Metaspace：类太多 SHOULD KNOW

元空间存放类的元数据，正常应用加载的类数量在启动后基本稳定。元空间持续增长，通常是因为运行时**不断** **生成新的类**，又因为某些引用而**无法卸载**：反复编译脚本或规则引擎的规则、每次都新建 CGLIB/ByteBuddy 代理类、应用服务器反复热部署。一个类只有在**加载它的类加载器整体不可达**时才能被卸载，所以这类问题又 叫**类加载器泄漏**。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

**MetaspaceLeakDemo.java** **Java**

import java.net.URL; import java.net.URLClassLoader;

import java.nio.file.Path; import java.util.ArrayList;

import java.util.List;

public class MetaspaceLeakDemo { _// Bug：每次“热更新规则”都新建一个类加载器，却把加载出的 Class 对象缓存起来_

 static final List\<Class\<?\>\> LOADED\_RULES = new ArrayList\<\>();

 public static void main(String\[\] args) throws Exception { URL\[\] classpath = { Path.of(".").toUri().toURL() };

 for (int i = 1; ; i++) { ClassLoader loader = new URLClassLoader(classpath, null); _// 父加载器：启动类加载器_ LOADED\_RULES.add(loader.loadClass("PriceRule"));

 if (i % 5\_000 == 0) { System.out.println("已加载 PriceRule 类：" + i + " 次");

 } }

 } }

class PriceRule { long apply(long cents) { return cents \* 90 / 100; }

}

### 每个新的 URLClassLoader 的父加载器都是启动类加载器，找不到 PriceRule ，只好自己从当前目录加载一

### 份。于是同一个 PriceRule.class 被加载了成千上万次，每次都是一个新的类（15.3.3 节：类的身份 = 类名 + 类加载器）。用 -XX:MaxMetaspaceSize=32m 给元空间设一个上限后运行：

已加载 PriceRule 类：5000 次 Exception in thread "main" java.lang.OutOfMemoryError: Metaspace

at java.base/java.lang.ClassLoader.defineClass1(Native Method) at java.base/java.lang.ClassLoader.defineClass(ClassLoader.java:1027)

……（中间 8 行是 URLClassLoader 内部的调用，省略） at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:526)

at MetaspaceLeakDemo.main(MetaspaceLeakDemo.java:15)

### LOADED\_RULES 是静态变量（GC Root），它持有每个 Class 对象，而每个 Class 对象又引用着加载它的类 加载器，整串都可达，一个也卸载不了。修复方法是不再缓存，并用 try-with-resources 及时关闭类加载 器：

**Java**

try (URLClassLoader loader = new URLClassLoader(classpath, null)) { Class\<?\> rule = loader.loadClass("PriceRule"); _// 用完即丢，不再缓存_

}

修复后循环 5 万次不再 OOM。加上 -Xlog:gc,class+unload 可以看到 49533 次类卸载，GC 原因中出现了 Metadata GC Threshold ：元空间用量达到阈值，JVM 发起 GC，回收了不可达的类加载器和它们加载的类。 不过这个版本运行了约两分钟，可见反复创建类加载器、加载类本身就很昂贵，真实系统应当只在规则真正变 化时才重新加载。

### 如果不设 -XX:MaxMetaspaceSize ，元空间默认没有上限，这样的泄漏会一直吃掉本地内存，在容器中最终表

### 现为进程被操作系统杀死（15.11.2 节）。所以有的团队会给元空间设一个宽松的上限（例如 256 MB），让

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 问题以清晰的 OutOfMemoryError: Metaspace 暴露出来。

## 15.8.4 StackOverflowError：栈太深 MUST KNOW

### 第 5 章 5.6.4 节用没有终止条件的递归复现过 StackOverflowError 。后端代码中很少有人故意写递归，但

### “隐藏的无限递归”并不少见，最典型的就是互相引用的对象。

### 调试训练 打印一行订单日志，线程栈溢出了

### 现象（Symptom）：新增了一行订单日志后，下单接口开始返回 500，日志里是一大段重复的堆栈。 出问题的那行代码只是打印了订单对象。

**OrderToStringDemo.java** **Java**

| import |  java.util.ArrayList; |
| --- | --- |
| import |  java.util.List; |
| public | class OrderToStringDemo { |
| public | static void main(String\[\] args) { |
|  | Order order = new Order("20261101083000123456789"); |
|  |  order.addItem(new OrderItem("机械键盘")); |

 System.out.println("创建订单：" + order); _// 打印日志时触发 toString_ }

}

class Order { private final String orderNo;

 private final List\<OrderItem\> items = new ArrayList\<\>();

 Order(String orderNo) { this.orderNo = orderNo; }

 String getOrderNo() { return orderNo; }

 void addItem(OrderItem item) { items.add(item);

 item.setOrder(this); _// 双向关联：明细也指回订单_ }

 @Override public String toString() {

 return "Order{orderNo=" + orderNo + ", items=" + items + "}"; }

}

class OrderItem { private final String productName;

 private Order order;

 OrderItem(String productName) { this.productName = productName; }

 void setOrder(Order order) { this.order = order; }

 @Override public String toString() {

 return "OrderItem{productName=" + productName + ", order=" + order + "}"; }

}

### 错误信息（Error Message）（共 1025 行，这里保留开头）：

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

Exception in thread "main" java.lang.StackOverflowError at java.base/java.util.AbstractCollection.toString(AbstractCollection.java:451) at java.base/java.lang.String.valueOf(String.java:4454)

at Order.toString(OrderToStringDemo.java:27) at java.base/java.lang.String.valueOf(String.java:4454)

at OrderItem.toString(OrderToStringDemo.java:41) at java.base/java.lang.String.valueOf(String.java:4454)

at java.base/java.lang.StringBuilder.append(StringBuilder.java:173) at java.base/java.util.AbstractCollection.toString(AbstractCollection.java:459) at java.base/java.lang.String.valueOf(String.java:4454)

at Order.toString(OrderToStringDemo.java:27) at java.base/java.lang.String.valueOf(String.java:4454)

at OrderItem.toString(OrderToStringDemo.java:41) ……

### 可能原因（Possible Causes）：1. 方法递归缺少终止条件；2. 两个对象的 toString 、 equals 、 hashCode 互相调用；3. 合法的递归层次太深（例如解析嵌套极深的数据）。

### 排查过程（Investigation）：1. 堆栈很长时不要从头读到尾，找重复出现的模式： Order.toString 第

### 27 行和 OrderItem.toString 第 41 行交替出现，中间夹着 JDK 拼接字符串的方法。2. 打开这两行： Order 打印 items ，列表调用每个 OrderItem 的 toString ，它又打印 order ……形成闭环。3. JVM 默认最多打印 1024 个栈帧，所以看不到最底下的 main 。

**根本原因（Root Cause）**： Order 与 OrderItem 是双向关联（对象图中有环），两个 toString 都把 对方完整地拼了进来，于是无限递归，直到虚拟机栈耗尽。这类问题在使用 Lombok @Data 、 @ToString 自动生成方法的实体上尤其常见（第 30 章会解释为什么实体不要用 @Data ），把双向关联 的对象直接交给 Jackson（第 31 章）序列化成 JSON 也会陷入同样的无限递归（Spring Boot 3.5 自带 的 Jackson 会在嵌套超过 1000 层时报 Document nesting depth ... exceeds the maximum allowed 并 中止）。

### 修复（Fix）：打破环，让“子”对象只输出“父”对象的标识，而不是整个父对象：

**Java**

@Override public String toString() {

 String orderNo = (order == null) ? null : order.getOrderNo(); _// 只输出订单号_ return "OrderItem{productName=" + productName + ", orderNo=" + orderNo + "}"; }

### 运行结果（实际输出为一行，这里折行显示）：

创建订单：Order{orderNo=20261101083000123456789, items=\[OrderItem{productName=机械键盘, orderNo=20261101083000123456789}\]}

### 预防（Prevention）：有双向关联的类，手写 toString / equals / hashCode 时只使用一侧；对外返回 JSON 时使用不含环的 DTO（第 32 章）。遇到 StackOverflowError ，首先找代码中的环和递归，而不 是急着调大 -Xss ：对于无限递归，栈再大也只是推迟崩溃。

## 15.8.5 内存泄漏：有 GC 也会泄漏 MUST KNOW

### 内存泄漏（Memory Leak）在 Java 中的准确含义是：程序已经不再需要的对象，仍然被引用链连接在 GC Roots 上，GC 无法回收它们。它的典型表现是：GC 之后的堆占用一次比一次高，Full GC 越来越频繁，接 口越来越慢，最后 OOM。后端中最常见的有三类。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

**第一类：静态集合与无界缓存**。第 7 章 7.9 节的 static List\<Order\> RECENT\_ORDERS 、第 9 章没有容量上限 的 Map 缓存，都会让放进去的对象永远可达。15.13 节的迷你项目会完整地复现、观察并修复这一类泄漏。 **第二类：没有关闭的资源**。数据库连接、文件、网络连接占用的不只是堆中的对象，还有连接池中的名额、操 作系统的文件句柄和本地内存：

**Java**

_// 错误：一旦中间抛出异常，close() 不会执行，连接永远不会还给连接池_ Connection conn = dataSource.getConnection();

PreparedStatement ps = conn.prepareStatement(sql); ResultSet rs = ps.executeQuery();

_// ……_ conn.close();

_// 正确：try-with-resources 保证无论是否抛出异常都会按相反顺序关闭（第 11 章）_ try (Connection conn = dataSource.getConnection();

 PreparedStatement ps = conn.prepareStatement(sql); ResultSet rs = ps.executeQuery()) {

 _// ……_ }

### 连接泄漏的症状往往不是 OOM，而是连接池很快耗尽，后续请求都卡在“获取连接”上直到超时（第 25 章）；文件句柄泄漏会让 Linux 报出 Too many open files 。在 Spring 项目中用 MyBatis、 JdbcTemplate 访问数据库时，资源由框架负责关闭（第 33 章）。

### 第三类：ThreadLocal 用完不清理。 ThreadLocal 为每个线程保存一份独立的变量（第 16 章详细讲解）。

### 值实际存放在线程对象内部的 ThreadLocalMap 中，而 Web 服务器的工作线程来自线程池，处理完一个请求 并不会销毁，而是去处理下一个请求：

**ThreadLocalLeakDemo.java** **Java**

import java.util.concurrent.ExecutorService; import java.util.concurrent.Executors;

import java.util.concurrent.TimeUnit;

public class ThreadLocalLeakDemo { _// 每个线程一份的“报表缓冲区”_

 static final ThreadLocal\<byte\[\]\> REPORT\_BUFFER = new ThreadLocal\<\>();

 public static void main(String\[\] args) throws Exception { boolean cleanUp = args.length \> 0 && args\[0\].equals("remove");

 ExecutorService pool = Executors.newFixedThreadPool(4); _// 模拟 Tomcat 的工作线程池_ for (int i = 0; i \< 4; i++) {

 pool.submit(() -\> { REPORT\_BUFFER.set(new byte\[8 \* 1024 \* 1024\]); _// 每个请求用 8 MB 缓冲区_ try {

 _// ……生成报表……_ } finally {

 if (cleanUp) { REPORT\_BUFFER.remove(); _// 正确做法：用完即清理_ }

 } });

 } Thread.sleep(500); _// 此时请求都已处理完_ System.gc(); _// 仅为演示_

 Runtime rt = Runtime.getRuntime(); long usedMb = (rt.totalMemory() - rt.freeMemory()) \>\> 20;

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础 ` String mode = cleanUp ?  `"调用了`  remove()" ` : "没有`  remove()" `;

`         System.out.println(mode +  `"：` GC  `之后堆中仍被占用约 "`  + usedMb + " MB"); ` `         pool.shutdown(); `

```
        pool.awaitTermination(1, TimeUnit.SECONDS);    }
}
```

分别运行 `java ThreadLocalLeakDemo` 和 `java ThreadLocalLeakDemo remove` ：

没有`  remove() `：` GC  `之后堆中仍被占用约`  41 MB ` 调用了`  remove() `：` GC  `之后堆中仍被占用约`  1 MB `

四个“请求”都已处理完，没有 `remove()` 时 4 个 8 MB 的缓冲区依然留在堆里（多出的部分是 G1 按整个 Region 为大数组分配空间所致）。引用链是：存活的线程池线程（GC Root）→ 线程的 `ThreadLocalMap` → 值 `byte[]` 。 `ThreadLocalMap` 的 key 虽是弱引用（15.7 节），但 key 所指的静态变量 `REPORT_BUFFER` 一直 强可达，弱引用派不上用场，而线程池的线程会一直活到应用关闭。下一个复用该线程的请求还可能读到上一 个请求的数据，第 16 章会演示这种“串号”。

**开发者思维** **既然有 GC，为什么还会内存泄漏？** GC 只能回答“这个对象还**能不能**被访问到”，不能回答“还**需不需要**”。缓存里一年前的浏览记录，在 GC 看来是可达的、合法的，它无权替你删除。所以 Java 中内存管理的责任并没有消失，只是从“记得 释放”变成了“**记得断开引用**”：缓存设上限和过期时间，资源及时关闭， `ThreadLocal` 用完就 `remove()` ，注册的监听器要有注销的时机。

**常见错误** **捕获 OutOfMemoryError，让程序“继续运行”** **错误写法**：在全局异常处理或任务循环中 `catch (Throwable t)` （或者专门 `catch (OutOfMemoryError`

1. ），记录一行日志后继续处理下一个请求。 **后果**：OOM 发生时，其他线程可能正好分配失败，留下更新到一半的数据结构；堆依然几乎是满的， GC 疯狂运转，服务处于“活着但几乎不响应”的状态，比直接宕机更难发现。15.13 节的日志里，堆耗 尽时 JVM 甚至连异常堆栈都打印不出来了。

**正确写法**：业务代码只捕获自己能处理的 `Exception` 。对 OOM 的正确态度是**保留现场、尽快重启**：开 启 `-XX:+HeapDumpOnOutOfMemoryError` 留下证据，开启 `-XX:+ExitOnOutOfMemoryError` 让进程立即退 出，由 Docker 或 Kubernetes 自动拉起新实例（15.9.2 节）。15.7 节的演示程序捕获 OOM，只是为 了观察软引用的行为。

**最佳实践** **预防内存问题的编码习惯**

1. **缓存必须有上限和过期策略**，优先使用成熟的缓存库（Caffeine）或 Redis，而不是自己用 `static` `Map` 实现。
2. **查询必须分页**，大批量处理分批或流式进行，接口参数限制最大页大小。
3. **资源一律用 try-with-resources**； `ThreadLocal` 一律在 `finally` 中 `remove()` 。
4. **双向关联的对象**， `toString` 、 `equals` 、 `hashCode` 和 JSON 序列化只走一侧。
5. **在内存中保存大量对象之前先估算**：一个对象至少 16 字节，包装类型和集合的额外开销往往比数据 本身还大（15.5.1 节）。

| Java 后端开发完整自学教材 · 第一卷（下） |  | 第 15 章 JVM 与内存基础 |
| --- | --- | --- |
| **15.9 常用 JVM 参数**  | **MUST KNOW** |  |
| **15.9.1 堆、栈与元空间大小**  | **MUST KNOW** |  |

| **参数** | **作用** | **示例** | **说明** |
| --- | --- | --- | --- |
| `-Xms` | 初始堆大小 | `-Xms512m` | 等价于 `-XX:InitialHeapSize` |
| `-Xmx` | 最大堆大小 | `-Xmx512m` | 等价于 `-XX:MaxHeapSize` |
| `-Xss` | 每个线程的栈大小 | `-Xss512k` | 默认 1 MB；线程很多时可适当调小 |
| -`XX:MaxMetaspaceSize` | 元空间上限 | -`XX:MaxMetaspaceSize=256m` | 默认不限 |
| -`XX:MaxRAMPercentage` | 最大堆占可用内存的百分比 | `-XX:MaxRAMPercentage=75` | 容器中常用，见 15.9.3 节 |

单位可以写 `k` 、 `m` 、 `g` 。老资料中常见的 `-Xmn` （年轻代大小）在使用 G1 时**不要设置**：G1 靠动态调整年轻 代大小来满足停顿目标，固定年轻代会让这一机制失效。确认参数是否生效，可以用 `java -` `XX:+PrintFlagsFinal -version` 、 `java -XshowSettings:vm -version` ，或对运行中的进程执行 `jcmd <pid>` `VM.flags` （15.10.1 节）。

**开发者思维** **Xms 要不要设成和 -Xmx 一样？** 很多团队在生产环境把两者设为相同的值：堆从一开始就是最终大小，避免运行中扩容、缩容带来的额 外 GC，内存占用稳定可预测。代价是空闲时也占着这么多内存。独占机器或容器的服务通常可以接受， 开发机和与其他程序共享内存的测试环境就没必要。容器中更常见的是用百分比参数（15.9.3 节），让 同一个镜像适配不同规格。

**常见错误** **照搬 JDK 8 时代的启动参数** **错误写法**：从旧项目或老博客复制启动脚本，例如 `-XX:MaxPermSize=256m -XX:+UseConcMarkSweepGC -` `XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:gc.log` ，直接用于 JDK 21。 **后果**：有的参数已被删除，JVM 根本启动不了；有的只给出警告，你以为配置生效了，其实已经变了含 义。笔者在 JDK 21 上逐个试验的真实输出：

```
Unrecognized VM option 'MaxPermSize=256m'Unrecognized VM option 'UseConcMarkSweepGC'
Unrecognized VM option 'PrintGCDateStamps'
[0.007s][warning][gc] -XX:+PrintGCDetails is deprecated. Will use -Xlog:gc* instead.[0.008s][warning][gc] -Xloggc is deprecated. Will use -Xlog:gc:gc.log instead.
```

前三个都伴随着 `Error: Could not create the Java Virtual Machine.` ，进程直接退出。 **正确写法**：删除永久代参数（必要时改用 `-XX:MaxMetaspaceSize` ）；删除 CMS，使用默认的 G1；GC 日志统一改用 `-Xlog` （15.6.7 节）。升级 JDK 时，把启动脚本中的每个参数都对照新版本核实一遍。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 15.9.2 出事时保留现场：Heap Dump 与 GC 日志 MUST KNOW

线上出问题时，最怕的是“重启之后什么都没留下”。下面几个参数应该成为生产环境的标配：

- -XX:+HeapDumpOnOutOfMemoryError ：发生 OOM 时自动生成堆转储。
- -XX:HeapDumpPath=/app/dumps/ ：堆转储的保存位置。**建议写成一个已存在的目录**，JVM 会自动命名为 java\_pid\<进程号\>.hprof 。
- -XX:+ExitOnOutOfMemoryError ：发生 OOM 时立即退出进程，交给容器平台重启。
- -Xlog:gc\*:file=... ：把 GC 日志写入文件并滚动（15.6.7 节）。 HeapDumpPath 写错时，转储会失败，而且只在出事那一刻才会发现。笔者用 15.8.2 节的导出程序故意试了两 种错误写法，并加上了 ExitOnOutOfMemoryError ，输出如下（只保留与转储有关的行）： == -XX:HeapDumpPath=dumps2/minimall.hprof（第二次 OOM 时，同名文件已存在）

Dumping heap to dumps2/minimall.hprof ... Unable to create dumps2/minimall.hprof: File exists

Terminating due to java.lang.OutOfMemoryError: Java heap space == -XX:HeapDumpPath=nonexist-dir/（目录不存在）

Dumping heap to nonexist-dir/ ... Unable to create nonexist-dir/: Invalid argument

Terminating due to java.lang.OutOfMemoryError: Java heap space

指定固定文件名时，第二次 OOM 不会覆盖旧文件，新的现场就丢了；目录不存在时，转储直接失败。 Terminating due to ... 是 ExitOnOutOfMemoryError 的输出，进程以退出码 3 结束。在容器中还要注意： 转储目录必须挂载到容器外部的存储卷上，否则容器一重启，转储文件就随容器一起消失了（第 51 章）。

**最佳实践** **生产环境 JVM 参数的起点**

**Shell**

java \\ -XX:MaxRAMPercentage=75 \\

 -XX:+HeapDumpOnOutOfMemoryError \\ -XX:HeapDumpPath=/app/dumps/ \\

 -XX:+ExitOnOutOfMemoryError \\ -Xlog:gc\*:file=/app/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=20m \\ -jar minimall.jar

这份清单刻意**没有**指定垃圾收集器和各种调优参数：JDK 21 在服务器级机器上默认就是 G1，在拿到监 控数据之前，默认值往往就是最好的选择。堆大小用百分比表达，适配不同规格的容器；剩下三项都是 为了“出事时有证据、能自愈”。在此基础上，再根据压测和监控结果小步调整，每次只改一个参数。

### 15.9.3 容器环境：-XX:MaxRAMPercentage MUST KNOW

在 Docker 或 Kubernetes 中，一个容器通常被限制了内存，例如 1 GB。JDK 10 起（JDK 8 从 8u191 起），JVM 默认开启 -XX:+UseContainerSupport ，会读取容器的内存和 CPU 限制，把它当作“这台机器” 的配置来计算默认值。问题在于，默认的最大堆只有可用内存的 25%：一个 1 GB 的容器，堆只有 256 MB，大部分内存白白闲置。

本机不是容器，但可以用 -XX:MaxRAM 模拟“这台机器只有 1 GB 内存”，观察三种写法的效果：

$ java -XX:MaxRAM=1g -XshowSettings:vm -version VM settings:

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

 Max. Heap Size (Estimated): 256.00M $ java -XX:MaxRAM=1g -XX:MaxRAMPercentage=75 -XshowSettings:vm -version

VM settings: Max. Heap Size (Estimated): 768.00M

$ java -XX:MaxRAM=1g -Xmx300m -XX:MaxRAMPercentage=75 -XshowSettings:vm -version VM settings:

 Max. Heap Size: 300.00M

（每条命令都省略了 Using VM 一行和 -version 的输出。）三点结论：默认是 25%； - XX:MaxRAMPercentage=75 把最大堆提到 768 MB；**同时指定 -Xmx 时，** **-Xmx 优先**，百分比参数被忽略。百分 比的好处是同一个镜像放进 1 GB 或 4 GB 的容器都能自动适配，不必为每种规格改参数。 为什么是 75% 而不是 100%？因为 15.4.6 节说过，JVM 进程除了堆还有元空间、线程栈、代码缓存、直接 内存等，这些都算在容器的内存配额里。堆占满容器内存，进程总占用一定会超过限制，被操作系统直接杀掉 （15.11.2 节）。一般建议从 60%–75% 起步，再根据实测的非堆内存调整。

### 在容器中传递 JVM 参数最省事的方式是环境变量 JAVA\_TOOL\_OPTIONS ，JVM 启动时会自动读取它，并在标准 错误中打印一行提示：

Picked up JAVA\_TOOL\_OPTIONS: -XX:MaxRAMPercentage=75

### 在 Dockerfile 中可以这样设置（这里只给出与 JVM 有关的部分，第 51 章会完整讲解镜像的构建）：

**Dockerfile**

FROM eclipse-temurin:21-jre COPY target/minimall-0.0.1-SNAPSHOT.jar /app/app.jar

ENV JAVA\_TOOL\_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError" ENTRYPOINT \["java", "-jar", "/app/app.jar"\]

### 15.10 JVM 诊断工具 SHOULD KNOW

### JDK 自带一整套诊断工具，都能连接（attach）到正在运行的 JVM，不重启、不改代码就能查看它的内部状 态：

| **工具** | **一句话用途** | **常用命令** |
| --- | --- | --- |
| jps | 列出本机的 Java 进程 | jps -l |
| jcmd | 万能诊断命令，推荐优先使用 | jcmd \<pid\> help |
| jstat | 周期性地输出 GC 统计 | jstat -gcutil \<pid\> 5000 |
| jstack | 打印线程转储 | jstack \<pid\> |
| jmap | 对象统计、生成堆转储 | jmap -histo:live \<pid\> |
| jfr | 分析 JFR 记录文件 | jfr view gc rec.jfr |

### 两个前提：诊断工具必须以与目标 JVM 相同的操作系统用户运行；它们属于 JDK，JRE 和 eclipse- temurin:21-jre 这类镜像里没有。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

## 15.10.1 jps 与 jcmd：先找到进程，再问它问题 SHOULD KNOW

### jps -l 列出进程号和主类（或 jar 包）。下面是 15.13 节修复版的 RecentViewLeakApp 运行时的结果，第一 行是另一个窗口里正在运行的 Maven 构建，Maven 本身也是 Java 程序：

234788 org.codehaus.plexus.classworlds.launcher.Launcher 270460 jdk.jcmd/sun.tools.jps.Jps

264904 RecentViewLeakApp

### jps -lvm 还会显示启动参数。拿到进程号后， jcmd \<pid\> help 会列出这个 JVM 支持的约 50 条诊断命 令，按前缀分组，常用的有：

- GC.heap\_info 、 GC.class\_histogram 、 GC.heap\_dump ：堆概况、对象统计、堆转储。
- Thread.print ：线程转储，与 jstack 相同。
- VM.flags 、 VM.command\_line 、 VM.system\_properties 、 VM.uptime ：生效的参数、启动命令、系统属

### 性、运行时长。

- VM.native\_memory 、 VM.classloaders 、 VM.metaspace ：本地内存、类加载器、元空间明细。
- JFR.start 、 JFR.dump 、 JFR.stop ：控制飞行记录（15.10.5 节）。

### 例如 jcmd 264904 GC.heap\_info ：

264904: garbage-first heap total 65536K, used 12759K \[0x00000000fc000000, 0x0000000100000000) region size 1024K, 13 young (13312K), 0 survivors (0K)

 Metaspace used 237K, committed 448K, reserved 1114112K class space used 11K, committed 128K, reserved 1048576K

### 一眼就能看出：使用 G1，堆总共 64 MB、已用约 12.5 MB，Region 大小 1 MB，元空间几乎没怎么用。 jcmd 一个工具覆盖了 jstack 、 jmap 的大部分功能，开销也更小，Oracle 官方推荐优先使用它。

## 15.10.2 jstat：观察 GC 的“心电图” SHOULD KNOW

### jstat -gcutil \<pid\> \<间隔毫秒\> \<次数\> 每隔一段时间输出一行 GC 统计。下面是 15.13 节存在内存泄漏的

### 程序运行初期，每 5 秒采样一次的结果：

 S0 S1 E O M CCS YGC YGCT FGC FGCT CGC CGCT GCT

| - - 30.43 0.00 - - | 0 | 0.000 | 0 | 0.000 | 0 | 0.000 | 0.000 |
| ---: | --- | ---: | --- | ---: | --- | ---: | ---: |
| - - 56.52 0.00 - - | 0 | 0.000 | 0 | 0.000 | 0 | 0.000 | 0.000 |
| - - 78.26 0.00 - - | 0 | 0.000 | 0 | 0.000 | 0 | 0.000 | 0.000 |
| - 100.00 0.00 37.23 62.65 10.33 | 1 | 0.040 | 0 | 0.000 | 0 | 0.000 | 0.040 |
| - 100.00 28.57 39.36 62.88 10.33 | 1 | 0.040 | 0 | 0.000 | 0 | 0.000 | 0.040 |
| - 100.00 57.14 39.36 62.88 10.33 | 1 | 0.040 | 0 | 0.000 | 0 | 0.000 | 0.040 |
| - 100.00 12.50 59.26 63.39 10.33 | 2 | 0.078 | 0 | 0.000 | 0 | 0.000 | 0.078 |
| - 100.00 25.00 66.36 62.20 9.14 | 3 | 0.094 | 0 | 0.000 | 2 | 0.001 | 0.095 |

| **列** | **含义** |
| --- | --- |
| S0 、 S1 、 E 、 O | 两个 Survivor 区、Eden 区、老年代的使用率（%）；G1 没有固定的 S0，所以显示 - |
| M 、 CCS | 元空间、压缩类空间的使用率（%） |
| YGC 、 YGCT | Young GC 的次数与累计耗时（秒） |
| FGC 、 FGCT | Full GC 的次数与累计耗时 |

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

| **列** | **含义** |
| --- | --- |
| CGC 、 CGCT | 并发周期中的停顿次数与耗时（G1 的 Remark、Cleanup） |
| GCT | 所有 GC 的总耗时 |

### 读 jstat 的关键是看趋势：Eden（ E ）在 0 到 100 之间反复涨落是正常的；老年代（ O ）每次 Young GC 后都更高（0 → 37 → 59 → 66），说明对象不断晋升却不被回收，这是泄漏的早期信号，健康的服务中老年 代应在某个水平附近小幅波动。想看绝对值（KB）可以用 jstat -gc 。

## 15.10.3 jstack：线程转储 SHOULD KNOW

### 线程转储（Thread Dump）是某一瞬间 JVM 中所有线程的快照：每个线程叫什么、处于什么状态、正在执 行哪一行、持有和等待哪些锁。 jstack \<pid\> 和 jcmd \<pid\> Thread.print 都能生成它。下面是一个线程的 头部信息，以及它的状态和栈顶：

"order-sync-1" #32 \[315708\] prio=5 os\_prio=0 cpu=8968.75ms elapsed=9.05s tid=0x000001711bce1310 nid=315708 runnable \[0x00000007b59fe000\]

 java.lang.Thread.State: RUNNABLE at CpuHogDemo.syncAllOrders(CpuHogDemo.java:29)

### （第一行原本是一整行，这里折成了两行。）

### 依次是：线程名、Java 线程编号 #32 、操作系统线程号 \[315708\] 、优先级、该线程累计占用的 CPU 时间

**cpu=8968.75ms** 、已存在时间 elapsed=9.05s 、JVM 内部地址 tid 、本地线程号 nid ，然后是状态与调用 栈。常见状态有 RUNNABLE （正在运行或可以运行）、 BLOCKED （等待进入 synchronized ）、 WAITING / TIMED\_WAITING （等待唤醒或限时等待，如 sleep 、空闲线程池在等任务），第 16 章详细讲解。线 程名一定要有意义： order-sync-1 一看就知道是谁， Thread-7 就只能靠猜。

### 调试训练 CPU 突然飙到 100%，用 jstack 找出“忙碌的线程”

### 现象（Symptom）：监控显示某台服务器上 Java 进程的 CPU 持续接近一个核满载，接口没有报错， 但部分请求变慢。

**CpuHogDemo.java** **Java**

import java.util.List; import java.util.concurrent.LinkedBlockingQueue;

public class CpuHogDemo { public static void main(String\[\] args) {

 LinkedBlockingQueue\<Runnable\> requests = new LinkedBlockingQueue\<\>(); for (int i = 1; i \<= 3; i++) { _// 模拟空闲的 Web 工作线程_

 new Thread(() -\> { try {

 requests.take().run(); } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 }, "http-nio-8080-exec-" + i).start(); }

 new Thread(CpuHogDemo::syncAllOrders, "order-sync-1").start(); }

 _// 定时任务：分页同步订单。Bug：忘了 page++，永远在处理第 1 页_ static void syncAllOrders() {

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

 int page = 1; long processed = 0;

 while (true) { List\<Long\> batch = fetchOrderIds(page, 100);

 if (batch.isEmpty()) { break;

 } processed += batch.size();

 } System.out.println("同步完成：" + processed);

 }

 static List\<Long\> fetchOrderIds(int page, int size) { _// 假装查询数据库_ return page \<= 50 ? List.of((long) page, page + 1L) : List.of();

 } }

### 错误信息（Error Message）：没有任何异常。用 jps -l 找到进程号，间隔 5 秒连续执行两次 jstack \<pid\> ，每次只看线程的头部（删去了 tid= 之后的部分）：

== 第 1 次 "http-nio-8080-exec-1" #29 \[315480\] prio=5 os\_prio=0 cpu=0.00ms elapsed=3.66s

"http-nio-8080-exec-2" #30 \[316304\] prio=5 os\_prio=0 cpu=0.00ms elapsed=3.66s "http-nio-8080-exec-3" #31 \[314076\] prio=5 os\_prio=0 cpu=0.00ms elapsed=3.66s

"order-sync-1" #32 \[315708\] prio=5 os\_prio=0 cpu=3625.00ms elapsed=3.66s == 第 2 次（5 秒之后）

"http-nio-8080-exec-1" #29 \[315480\] prio=5 os\_prio=0 cpu=0.00ms elapsed=9.06s "http-nio-8080-exec-2" #30 \[316304\] prio=5 os\_prio=0 cpu=0.00ms elapsed=9.06s

"http-nio-8080-exec-3" #31 \[314076\] prio=5 os\_prio=0 cpu=0.00ms elapsed=9.06s "order-sync-1" #32 \[315708\] prio=5 os\_prio=0 cpu=8968.75ms elapsed=9.05s

### 可能原因（Possible Causes）：1. 业务代码陷入死循环；2. 频繁的 GC 占满了 CPU（ jstat 中 GCT 快速增长）；3. 正则表达式回溯、大量序列化之类的计算密集操作。

### 排查过程（Investigation）：1. 对比两次转储的 cpu= ： order-sync-1 在 5.4 秒内多消耗了约 5.3 秒

### CPU，几乎占满一个核，Web 线程都是 0。2. 它的状态和栈在多次转储中都停在同一位置：

 java.lang.Thread.State: RUNNABLE at CpuHogDemo.syncAllOrders(CpuHogDemo.java:29)

at CpuHogDemo$$Lambda/0x000001711d000c30.run(Unknown Source)

3. 第 29 行是 while 循环的结束括号，即循环回跳处，线程一直在这个循环里打转。4. 读代码： page

### 从未改变， fetchOrderIds(1, 100) 永远返回非空列表，循环永不结束。

在 Linux 服务器上更常用的方法是： top 找到 CPU 最高的 Java 进程， top -H -p \<pid\> 列出它各个线 程的 CPU 占用，记下最高的线程号，再到 jstack 的输出中搜索。JDK 21 转储中方括号里的数字和 nid 都是十进制线程号，可以直接搜索；JDK 17 及更早版本的 nid 是十六进制（形如 nid=0x3e9c ），要先用 printf '%x\\n' \<线程号\> 转换。

### 根本原因（Root Cause）：分页循环漏写了 page++ ，形成死循环（第 5 章 5.3.8 节的“无意的死循

### 环”）。

### 修复（Fix）：

**Java**

processed += batch.size(); page++; _// 推进到下一页_

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 预防（Prevention）：依赖外部数据才能结束的循环加一道保险（最大页数或最大耗时），超出就告警 退出；长任务定期打印进度日志；给线程和线程池起有业务含义的名字。

### 调试训练 下单和取消订单接口同时卡住，jstack 报告死锁

### 现象（Symptom）：压测时，“下单”和“取消订单”两个接口突然全部卡住不返回，CPU 却很低。

**DeadlockDemo.java** **Java**

public class DeadlockDemo { static final class StockLock { } _// 用专门的类当锁，线程转储里一眼就能认出_ static final class OrderLock { }

 static final StockLock STOCK = new StockLock(); static final OrderLock ORDER = new OrderLock();

 public static void main(String\[\] args) { new Thread(() -\> { _// 下单：先锁库存，再锁订单_ synchronized (STOCK) {

 pause(); synchronized (ORDER) {

 System.out.println("下单完成"); }

 } }, "order-create").start();

 new Thread(() -\> { _// 取消订单：先锁订单，再锁库存_ synchronized (ORDER) {

 pause(); synchronized (STOCK) {

 System.out.println("取消完成"); }

 } }, "order-cancel").start();

 }

 static void pause() { _// 放大时间窗口，让死锁稳定复现_ try {

 Thread.sleep(100); } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 } }

### 错误信息（Error Message）：程序没有任何输出，也不退出。执行 jstack \<pid\> ，输出的最后一部 分如下（第二个线程的栈与第一个对称，省略了重复的 Thread.run 等行）：

Found one Java-level deadlock: =============================

"order-create": waiting to lock monitor 0x00000155d35cfcf0 (object 0x000000071bbe7340, a DeadlockDemo$OrderLock), which is held by "order-cancel"

"order-cancel": waiting to lock monitor 0x00000155d0fc2d00 (object 0x000000071bbe6820, a DeadlockDemo$StockLock), which is held by "order-create"

Java stack information for the threads listed above: ===================================================

"order-create":

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

at DeadlockDemo.lambda$main$0(DeadlockDemo.java:13) - waiting to lock \<0x000000071bbe7340\> (a DeadlockDemo$OrderLock)

\- locked \<0x000000071bbe6820\> (a DeadlockDemo$StockLock) "order-cancel":

at DeadlockDemo.lambda$main$1(DeadlockDemo.java:21) - waiting to lock \<0x000000071bbe6820\> (a DeadlockDemo$StockLock)

\- locked \<0x000000071bbe7340\> (a DeadlockDemo$OrderLock)

Found 1 deadlock.

### 可能原因（Possible Causes）：1. 多个线程以不同顺序获取多把锁，形成死锁；2. 线程池被占满，请

### 求在排队（转储中大量线程 WAITING ）；3. 下游服务或数据库无响应，线程都卡在网络读取上。

**排查过程（Investigation）**：1. CPU 低而请求卡住，说明线程都在“等”而不是在“算”，首选线程 转储。2. jstack 能自动检测 synchronized 和 ReentrantLock 造成的死锁，并在末尾给出结论 Found one Java-level deadlock 。3. 读结论： order-create 持有 StockLock 、等待 OrderLock ， order- cancel 正好相反。4. 按行号回到代码：报告的第 13、21 行是两个内层 synchronized 块里的第一条语 句（ println ），结合 waiting to lock 可知线程还没执行到它，而是卡在上一行进入内层锁的地方。 **根本原因（Root Cause）**：两段代码以相反的顺序获取同两把锁，两个线程各自拿到第一把锁后就会永 远等下去。

### 修复（Fix）：所有代码按统一的顺序加锁，例如约定“先库存、后订单”，把取消订单的加锁顺序改成 与下单一致：

**Java**

synchronized (STOCK) { _// 与下单保持相同的加锁顺序_ synchronized (ORDER) {

 System.out.println("取消完成"); }

}

### 预防（Prevention）：尽量缩小锁的范围、避免嵌套加锁；必须获取多把锁时规定全局顺序，或者使用 带超时的 tryLock ；关键线程定期做死锁检测（练习 15-11）。死锁的四个必要条件与更多预防手段在 第 16 章系统讲解。

### 在只有 JRE 的容器里没有 jstack ，可以用 Linux 命令 kill -3 \<pid\> 向 JVM 发送 SIGQUIT 信号，JVM 会

### 把线程转储打印到它自己的标准输出（也就是应用日志或 docker logs 中），而不是你的终端，进程也不会 退出。

## 15.10.4 jmap 与 Heap Dump SHOULD KNOW

### jmap -histo:live \<pid\> 统计堆中每个类的实例数和总字节数，与 jcmd \<pid\> GC.class\_histogram 等价；

### jmap -dump:live,format=b,file=\<文件\> \<pid\> 生成堆转储，与 jcmd \<pid\> GC.heap\_dump \<文件\> 等价。对

### 15.13 节修复后的程序执行（路径已改写）：

$ jmap -dump:live,format=b,file=out/heap-jmap.hprof 264904 Dumping heap to C:\\Users\\you\\dev\\java-lab\\ch15\\out\\heap-jmap.hprof ...

Heap dump file created \[7751181 bytes in 0.027 secs\] $ jcmd 264904 GC.heap\_dump out/heap-jcmd.hprof

264904: Dumping heap to out/heap-jcmd.hprof ...

Heap dump file created \[7694156 bytes in 0.026 secs\]

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

`live` 表示只统计、只转储存活对象，为此 JVM 会先做一次 Full GC。注意 `jcmd` 的相对路径是相对于**目标进** **程**的工作目录解析的，生产环境请写绝对路径。

**警告** **在生产环境做 Heap Dump 之前，先想清楚三件事**

1. **会停顿**：生成堆转储期间 JVM 处于 STW 状态，加上 `live` 还要先做一次 Full GC。几 GB 的堆可能 停顿数秒到数十秒，正在处理的请求全部超时。操作前应先把这台实例从负载均衡中摘除。
2. **占磁盘**：文件大小接近堆的已用大小，几 GB 的文件可能写满磁盘，连累应用日志也写不进去。
3. **含敏感数据**：堆转储是内存的完整副本，里面有用户的手机号、地址、Token，甚至密码明文。必须 按敏感数据管理：限制访问权限，用完删除，绝不上传到公共网盘、在线分析网站或 AI 工具。

### 15.10.5 JFR：飞行记录仪 SHOULD KNOW

**JFR**（JDK Flight Recorder，飞行记录仪）是内置在 JVM 中的事件记录框架，像飞机的黑匣子一样持续记录 GC、内存分配采样、锁竞争、方法热点、异常、I/O 等事件。它在 JDK 11 开源，默认配置的开销通常在 1% 左右，可以在生产环境长期开启。启动时或对运行中的进程都可以开启：

**Shell**

```
java -XX:StartFlightRecording=duration=30s,filename=leak.jfr,settings=profile -jar app.jarjcmd <pid> JFR.start duration=10s filename=rec.jfr
```

`settings=profile` 使用信息更详细的配置。第二条命令的真实输出（路径已改写）：

```
264904:
Started recording 1. The result will be written to:
C:\Users\you\dev\java-lab\ch15\out\rec.jfr
```

拿到 `.jfr` 文件后，可以用图形化的 JDK Mission Control（JMC）分析，也可以用 JDK 自带的 `jfr` 命令。

JDK 21 新增的 `jfr view` 提供了几十种预定义视图，例如 `gc` 、 `gc-pauses` 、 `hot-methods` 、 `allocation-by-` `class` 。对 15.13 节存在泄漏的程序录制 30 秒（ `settings=profile` ），然后查看“疑似内存泄漏的分配位 置”：

```
$ jfr view --width 100 memory-leaks-by-site leak.jfr
                                   Memory Leak Candidates by Site
Alloc. Time Application Method                                                Object Age Heap Usage----------- ----------------------------------------------------------------- ---------- ----------
```

`--width 100` 让表格适应版面宽度。JFR 采样了那些存活了很久的对象，并指出它们是在 `recordView` 方法中

分配的，直接把怀疑范围缩小到了一个方法。

### 15.10.6 图形化工具：JConsole、VisualVM 与 MAT SHOULD KNOW

**JConsole**：JDK 自带（ `bin` 目录下的 `jconsole` ），连接本地进程后实时查看堆、线程、类加载曲线， “线程”页面还有“检测死锁”按钮。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

- **VisualVM**：JDK 9 起需要到官网单独下载。除了实时监控，还能一键生成线程转储和堆转储、做 CPU 与 内存采样、直接打开 `.hprof` 文件浏览对象。
- **Eclipse MAT（Memory Analyzer Tool）**：专门分析堆转储，适合几 GB 的大文件。最常用的是： **Leak Suspects** 报告，自动给出疑似泄漏点；**Dominator Tree**，按“回收这个对象能释放多少内存” （保留大小，Retained Size）排序；**Path to GC Roots**，显示对象被哪条引用链拖住（查看时排除弱引 用和软引用）。
- **JDK Mission Control（JMC）**：图形化分析 JFR 记录。国内团队还常用阿里巴巴开源的 Arthas，在线 查看线程、方法耗时和参数。

**最佳实践** **线上诊断的基本规范**

1. **先保留现场，再重启**：重启前花一两分钟执行几条 `jcmd` 命令（线程转储、 `GC.heap_info` 、 `GC.class_histogram` ），重启之后这些信息就永远没有了。
2. **线程转储至少抓三次**，每次间隔 5–10 秒。只有一次快照，分不清线程是“卡住了”还是“恰好经 过”。
3. **优先使用** `jcmd` ；会触发 STW 的操作（ `live` 统计、堆转储）先摘流量再执行。
4. **提前准备**：生产环境默认开启 GC 日志和 `HeapDumpOnOutOfMemoryError` ，必要时持续开启 JFR；为 JRE 镜像准备好替代方案（ `kill -3` 、带 JDK 的诊断镜像）。

### 15.11 JVM 与 Spring Boot 后端 MUST KNOW

### 15.11.1 Spring Boot 应用为什么要占几百 MB 内存 MUST KNOW

很多同学第一次看到自己的 Spring Boot 应用占了两三百 MB 内存，会以为哪里写错了。实测一下：用 Spring Boot 3.5.16 创建一个只引入 `spring-boot-starter-web` 、只有一个返回固定商品的 `GET` `/api/products/{id}` 的应用，打成 jar 后加上**本地内存跟踪**（Native Memory Tracking，NMT）启动，请 求几十次后查看各部分内存：

**Shell**

```
java -XX:NativeMemoryTracking=summary -jar target/minimall-0.0.1-SNAPSHOT.jarjcmd <pid> VM.native_memory summary scale=MB
```

运行结果（节选，省略了每类的明细行）：

```
Total: reserved=5462MB, committed=197MB       malloc: 55MB #138808
       mmap:   reserved=5407MB, committed=143MB
-                 Java Heap (reserved=3896MB, committed=46MB)
-                     Class (reserved=1025MB, committed=5MB)                            (classes #7771)
-                    Thread (reserved=56MB, committed=3MB)                            (threads #56)
-                      Code (reserved=243MB, committed=17MB)-                        GC (reserved=146MB, committed=71MB)
-                    Symbol (reserved=11MB, committed=11MB)
```

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础 `-        Shared class space (reserved=16MB, committed=13MB, readonly=0MB)`

```
-                 Metaspace (reserved=64MB, committed=28MB)
```

`reserved` 是预留的地址空间， `committed` 才是真正占用的内存。这个“只有一个接口”的应用实际占用 197 MB，而堆只占 46 MB：

- **类（7771 个）**：Spring、Tomcat、Jackson 加上 JDK 自身的类，元空间和类空间合计约 33 MB，CDS 归档 13 MB，符号表 11 MB，依赖越多越大。
- **代码缓存 17 MB**：JIT 编译出的机器码，运行越久越多。
- **GC 71 MB**：G1 的辅助数据结构，大小与最大堆和 CPU 核数有关；笔者的电脑有 24 个逻辑处理器、默 认最大堆 3896 MB，所以偏大。
- **线程 56 个**：Tomcat 默认预先创建的 10 个工作线程，加上随 CPU 核数增加的 GC 线程、JIT 编译线程 等。

为了模拟一个 1 GB 内存、2 核 CPU 的容器，笔者又加上 `-XX:MaxRAM=1g -XX:MaxRAMPercentage=75 -` `XX:ActiveProcessorCount=2` 重新启动，并用 16 个线程连续发起 48000 次请求，之后再次查看：总占用 205 MB，堆 60 MB，GC 数据结构降到 38 MB；GC 日志显示每次回收后存活数据只有约 15 MB（ `50M-` `>15M(60M)` ）。注意这个模拟有一处与真实容器不同： `-XX:MaxRAM` 只影响堆大小等默认值的推算，不影响 “是不是服务器级机器”的判断，所以这里仍然是 G1；真正的 1 GB 容器低于约 1792 MB 的门槛，默认会 选 Serial（15.6.6 节），想用 G1 要显式加 `-XX:+UseG1GC` 。

在负载更高的真实服务中，G1 会继续扩大堆以减少 GC 次数，直到接近最大堆；再加上 MyBatis、Spring Security、Redis 等依赖带来的成千上万个类，一个普通业务服务占用几百 MB 内存完全正常。所以评估一个 服务需要多少内存，要按“堆 + 非堆”来算，并用 NMT 和监控中的进程常驻内存（RSS）实测，而不是只 看 `-Xmx` （第 54 章）。

### 15.11.2 为容器设置堆大小 MUST KNOW

把 15.9.3 节和上一小节合起来，为容器中的 Spring Boot 服务设置内存可以按这几步走：

1. **确定容器内存上限**，例如 1 GB。
2. **用百分比设置堆**： `-XX:MaxRAMPercentage=60` 到 `75` ，给非堆留出 250 MB 以上的余量，依赖多、线程 多、用 Netty 的服务留得更多。
3. **开启保留现场的参数**：堆转储目录挂载到存储卷，GC 日志写入文件（15.9.2 节）。
4. **注意 CPU 与内存配额**：只给 1 个 CPU，或者内存上限低于约 1792 MB（例如第 1 步的 1 GB）时， JVM 默认选择 Serial GC（15.6.6 节）；需要 G1 时用 `-XX:+UseG1GC` 显式指定，或者调整配额。
5. **压测验证**：在接近真实的负载下观察 GC 日志、NMT 和容器的内存曲线，再小步调整。 容器中的内存问题有两种截然不同的表现，一定要分清：

| **对比项** | **JVM 抛出 OutOfMemoryError** | **容器因内存超限被杀（OOMKilled）** |
| --- | --- | --- |
| 谁触发 | JVM：堆、元空间等达到自身上限 | 操作系统内核：进程总内存超过容器上限 |
| 应用日志 | 有 `OutOfMemoryError` 和堆栈 | 戛然而止，没有任何异常 |
| 堆转储 | 开启参数后会生成 | 不会生成，JVM 来不及做任何事 |

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

| **对比项** | **JVM 抛出 OutOfMemoryError** | **容器因内存超限被杀（OOMKilled）** |
| --- | --- | --- |
| 进程状态 | 不一定退出，Web 服务常常带病运行；开启`ExitOnOutOfMemoryError` 时以退出码 3 退出 | 被 `SIGKILL` 强制结束，退出码 137（128 + 9） |
| 排查方向 | 分析堆转储，修复泄漏或调整堆大小 | 降低堆占比、提高容器上限，检查线程数与直接内存 |

### 在 Docker 中可以用 `docker inspect` 查看容器状态中的 `OOMKilled` 字段，在 Kubernetes 中 `kubectl`

### `describe pod` 会显示上一次终止的原因 `OOMKilled` （第 51、52 章）。

## 15.11.3 线上 OOM 的排查思路 MUST KNOW

告警：实例重启、接口超时 或出现 OOM 日志

日志中有 OutOfMemoryError 吗

没有 有

容器 OOMKilled，退出码 137 看冒号后的错误信息

查 NMT、线程数、直接内存

unable to create native 

Java heap space Metaspace thread

取得堆转储与 GC 日志 查类加载器与类的数量

jstack 数线程，查线程池

用 MAT 分析堆转储 Dominator Tree 与 GC Roots 

路径

泄漏：断开多余的引用

峰值过大：分页、流式、限流

缓存加上限、remove、关闭资

或确实需要调大堆

源

压测验证，补充监控与告警

### 把这张图落到行动上，就是六个步骤：

1. **止血**：重启故障实例、扩容、对出问题的功能限流或降级；重启之前确认堆转储和日志已经保存。
2. **确认类型**：根据日志和退出码判断是哪一种 OOM，还是容器被杀。
3. **收集证据**：堆转储、GC 日志、线程转储、前后的监控曲线（堆内存、GC 次数、请求量）以及最近的发布 记录。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

4. **分析**：在 MAT 中找到占用最多的对象和拖住它们的引用链，结合 GC 日志判断是缓慢泄漏（回收后的占 用持续升高）还是瞬时峰值。
5. **修复并验证**：在测试环境用相同的数据规模和负载复现，确认内存曲线恢复为健康的锯齿形。
6. **复盘与预防**：补充老年代占用率、Full GC 次数等告警，把根因和改进措施写进复盘文档（第 61 章）。

**开发者思维** **为什么不应该第一时间把 -Xmx 调大？**

调大堆是最容易想到的操作，却常常只是把问题推迟：如果是泄漏，堆越大，撑满需要的时间越长，下 一次爆发时堆转储也越大、越难分析，Full GC 的停顿也越长。只有在分析证实“业务数据量确实增长 了、内存使用是合理的”之后，调大堆才是正确的修复。先找原因，再决定要不要加资源。

### 15.12 本章练习

### 一、概念题

**练习 15-1**　说明 JDK、JRE、JVM 的关系。为什么开发机必须安装 JDK，而生产环境的容器镜像常常只用 JRE？只用 JRE 镜像会给线上排查带来什么不便，如何弥补？

**练习 15-2**　比较堆和虚拟机栈：各自存放什么、线程私有还是共享、空间何时释放、空间不足时分别抛出 什么错误。

**练习 15-3**　什么是 GC Roots？至少列举四种。JVM 为什么不使用引用计数来判断对象是否存活？

**练习 15-4**　Minor GC 与 Full GC 有什么区别？什么是 Stop-The-World？为什么后端开发者特别关心 Full GC？

**练习 15-5**　描述双亲委派模型的工作过程，并说明它带来的两个好处。如果你在项目里写了一个 `java.lang.String` ，会发生什么？

### 二、代码阅读题

**练习 15-6**　不运行程序，写出输出结果，并用类加载的“准备”和“初始化”阶段解释原因。

`Counter.java` **Java**

```
public class Counter {
    static Counter INSTANCE = new Counter();
    static int count1;
    static int count2 = 0;
    Counter() {
        count1++;
        count2++;    }
    public static void main(String[] args) {
        System.out.println("count1 = " + count1 + ", count2 = " + count2);
    }}
```

**练习 15-7**　下面是 `javap -c PriceRules` 的部分输出（源代码已隐藏）。回答：（1）哪个方法是静态方

法，你是怎么判断的？（2）写出这两个方法对应的 Java 源代码。（3） `withShipping` 的局部变量表中，1

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 号和 2 号槽位分别是什么？

 static int discounted(int); Code:

 0: iload\_0 1: bipush 90

 3: imul 4: bipush 100

 6: idiv 7: ireturn

 int withShipping(int); Code:

 0: iload\_1 1: sipush 9900

 4: if\_icmplt 11 7: iconst\_0

 8: goto 14 11: sipush 800

 14: istore\_2 15: iload\_1

 16: iload\_2 17: iadd

 18: ireturn

### 练习 15-8　程序执行到注释 // 此处 时，对象 A、B、C、D 中哪些可以被 GC 回收？说明理由。

**Java**

| import |  java.util.ArrayList; |  |  |  |
| --- | --- | --- | --- | --- |
| import |  java.util.List; |  |  |  |
| publicstatic | class ReachabilityQuiz {List\<Object\> registry = new | ArrayList\<\>(); |  |  |
| public | static void main(String\[\] args) {Object a = new Object(); registry.add(new Object()); Object\[\] pair = new Object\[2\];  | _// // //_  | _对象 A对象 B对象 C_ |  |
|  pair\[ | 0\] = new Object();  | _//_  | _对象 D_ |  |

_（数组）_

 pair\[1\] = pair; _// 数组引用了自己_ a = null;

 pair = null; _// 此处_

 } }

### 练习 15-9　下面是两个程序的 G1 日志节选（省略了每行开头的时间戳）。分别说明每一行中 -\> 两侧的数

### 字、括号中的数字和最后的毫秒数是什么意思，并判断哪一段更可能存在内存泄漏。

（日志一） GC(5) Pause Young (Normal) (G1 Evacuation Pause) 101M-\>32M(128M) 0.461ms GC(6) Pause Young (Normal) (G1 Evacuation Pause) 107M-\>32M(128M) 0.500ms （日志二）

GC(4) Pause Young (Prepare Mixed) (G1 Evacuation Pause) 42M-\>42M(64M) 24.393ms GC(9) Pause Young (Mixed) (G1 Evacuation Pause) 57M-\>57M(64M) 15.520ms GC(13) Pause Full (G1 Compaction Pause) 64M-\>57M(64M) 133.733ms

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

## 三、编程练习

**练习 15-10**　编写 JvmInfo 程序，使用 java.lang.management.ManagementFactory 打印：堆的已用、已提 交、最大值，JVM 启动参数，已加载类的数量，线程数，JIT 编译器名称，以及每个垃圾收集器的名称、回收 次数和累计耗时。分别用默认参数和 -XX:+UseSerialGC 运行，比较收集器名称的差异。 **练习 15-11**　编写一个“死锁看门狗”：在程序中启动两个以相反顺序加锁的线程，主线程每秒调用一次 ThreadMXBean.findDeadlockedThreads() ，发现死锁时打印每个死锁线程的名称、它在等待的锁以及锁的持有 者。

### 练习 15-12　编写 ClassIdentityDemo ：用两个父加载器为 null 的 URLClassLoader 分别从同一个目录加 载同一个 PriceRule 类，打印两个 Class 对象是否相等；再用其中一个类创建实例，尝试用另一个 Class 对象的 cast 方法转换它，观察结果并解释。

## 四、调试练习

### 练习 15-13　商品详情缓存上线后内存不断上涨，几小时后服务 OOM。只有 100 种商品，缓存条数却和请 求数一样多。找出原因并修复。

**ProductCacheBug.java** **Java**

import java.util.HashMap; import java.util.Map;

public class ProductCacheBug { _// 商品详情缓存：键是“商品 id + 语言”_

 static final Map\<CacheKey, String\> CACHE = new HashMap\<\>();

 static String getDetail(long productId, String lang) { return CACHE.computeIfAbsent(new CacheKey(productId, lang),

 key -\> "detail-" + productId + "-" + lang); }

 public static void main(String\[\] args) { for (long i = 1; ; i++) {

 getDetail(i % 100, "zh-CN"); _// 只有 100 种商品_ if (i % 100\_000 == 0) {

 System.out.println("请求数 " + i + "，缓存条数 " + CACHE.size()); }

 } }

}

| class CacheKey |  { |  |  |
| --- | --- | --- | --- |
| private | final | long |  productId; |
| private | final |  |  String lang; |

 CacheKey(long productId, String lang) { this.productId = productId;

 this.lang = lang; }

}

### 用 java -Xmx64m -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=dumps ProductCacheBug 运行，输出 的最后几行：

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

请求数 400000，缓存条数 400000 请求数 500000，缓存条数 500000

java.lang.OutOfMemoryError: Java heap space Dumping heap to dumps\\java\_pid294572.hprof ...

Heap dump file created \[100901078 bytes in 0.184 secs\]

Exception: java.lang.OutOfMemoryError thrown from the UncaughtExceptionHandler in thread "main"

### 练习 15-14　团队把服务从 JDK 8 升级到 JDK 21 后，沿用原来的启动脚本，服务无法启动。脚本和报错如 下，请逐个说明每个参数该如何处理，并给出修改后的启动命令。

**Shell**

java -Xms512m -Xmx512m -XX:PermSize=128m -XX:MaxPermSize=256m \\ -XX:+UseConcMarkSweepGC -XX:+PrintGCDetails -Xloggc:gc.log -jar minimall.jar

Unrecognized VM option 'PermSize=128m' Error: Could not create the Java Virtual Machine.

Error: A fatal exception has occurred. Program will exit.

### 练习 15-15　仓库调拨功能偶尔卡死。下面是调拨方法和 jstack 输出的结论部分，请分析原因并修复，要

### 求修复后无论调拨方向如何都不会死锁。

**Java**

_// 库存调拨：从 from 仓调 quantity 件到 to 仓（Warehouse 有 Long id 与 int stock 两个字段）_ static void transfer(Warehouse from, Warehouse to, int quantity) {

 synchronized (from) { sleepQuietly(100); _// 模拟查询与校验，放大时间窗口_

 synchronized (to) { from.stock -= quantity;

 to.stock += quantity; System.out.println("调拨完成：" + from.id + " -\> " + to.id);

 } }

}

Found one Java-level deadlock: =============================

"transfer-bj-to-sh": waiting to lock monitor 0x00000252111c5290 (object 0x000000071bbe86b8, a Warehouse), which is held by "transfer-sh-to-bj"

"transfer-sh-to-bj": waiting to lock monitor 0x00000252111c54f0 (object 0x000000071bbe6930, a Warehouse), which is held by "transfer-bj-to-sh"

## 五、实践任务

**练习 15-16**　运行 15.13 节迷你项目的泄漏版本，用 JConsole 或 VisualVM 观察堆和老年代的变化并手动 生成一次堆转储；再用 VisualVM 或 Eclipse MAT 打开 OOM 时自动生成的堆转储，找到占用最大的对象及 其到 GC Roots 的引用链。写一份不超过一页的分析报告：现象、证据、根因、修复方案。 **练习 15-17**　为一个 Spring Boot 应用（可以用第 30 章的入门项目）做内存预算：开启 NMT 启动，请求 几千次后记录各部分内存；假设要部署到 1 GB 内存、2 核 CPU 的容器中，写出建议的 JVM 参数及理由。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 15.13 迷你项目：MiniMall“最近浏览”内存泄漏侦探

### 15.13.1 需求

### MiniMall 的商品详情页要展示“你最近浏览过的商品”。初版实现图省事，把每个用户的浏览记录存进了 JVM 内存中的一个静态 `Map` 。上线后，服务每隔一段时间就 OOM 重启一次。你的任务是：复现问题，用本 章的工具拿到证据、定位根因，修复后再用同样的工具证明问题已经解决。

### 15.13.2 功能清单与技术要求

| **项目** | **要求** |
| --- | --- |
| 泄漏版程序 | 每 100 毫秒模拟 1000 次“浏览商品”请求，用户 id 在 1–50000 之间，商品 id 在 1–1000 之间 |
| 观察 | 用 `jstat` 观察老年代趋势；间隔 15 秒做两次 `jcmd GC.class_histogram` 对比；开启 GC 日志与 OOM 堆转储 |
| 分析 | 从直方图和 GC 日志中找出泄漏的类和泄漏的速度；用 VisualVM 或 MAT 找到引用链（练习 15-16） |
| 修复 | 每个用户只保留最近 20 条；最多缓存 1 万个用户，超出时淘汰最久未访问的用户 |
| 验收环境 | JDK 21，纯 Java，不使用第三方库，不调用 `System.gc()` ；固定 `-Xms64m -Xmx64m` |

### 15.13.3 实现步骤提示

1. 写出泄漏版并启动，用 `jps -l` 找到进程号。
2. 用 `jstat -gcutil <pid> 5000` 观察：老年代 `O` 是否只涨不落？
3. 间隔 15 秒执行两次 `jcmd <pid> GC.class_histogram` ，找出实例数持续增长的类，并估算增长速度。
4. 开启 `-Xlog:gc:file=leak-gc.log` 重新运行直到 OOM，读 GC 日志中“回收后”的数值变化。
5. 修复：用 `LinkedHashMap` 的访问顺序模式加 `removeEldestEntry` 实现 LRU（第 9 章），用 `ArrayDeque`

### 保存每个用户的最近记录。

6. 用同样的命令验证修复效果。

### 15.13.4 参考实现与观测记录

### 泄漏版：

`RecentViewLeakApp.java` **Java**

```
import java.time.Instant;
import java.util.ArrayList;
import java.util.HashMap;import java.util.List;
import java.util.Map;
import java.util.Random;
public class RecentViewLeakApp {
    record ProductView(Long userId, Long productId, Instant viewedAt) { }
```

 `// Bug`_：用户的“最近浏览”记录只增不减，静态_`  Map  `_让它们永远可达_ `static` `final` `Map<Long, List<ProductView>> RECENT_VIEWS = new` `HashMap<>();`

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

 static void recordView(Long userId, Long productId) { RECENT\_VIEWS.computeIfAbsent(userId, id -\> new ArrayList\<\>())

 .add(new ProductView(userId, productId, Instant.now())); }

 public static void main(String\[\] args) throws InterruptedException { Random random = new Random(42);

 long requests = 0; while (true) { _// 每 100 毫秒处理 1000 次“浏览商品”请求_ for (int i = 0; i \< 1\_000; i++) {

 recordView(1L + random.nextInt(50\_000), 1L + random.nextInt(1\_000)); }

 requests += 1\_000; if (requests % 100\_000 == 0) {

 System.out.println("已处理请求：" + requests); }

 Thread.sleep(100); }

 } }

### 观测一：jstat。用 java -Xms64m -Xmx64m -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=dumps

### RecentViewLeakApp 启动， jstat 的输出就是 15.10.2 节那张表：老年代从 0 涨到 37%、59%、66%，每次 Young GC 之后都更高。

### 观测二：两次对象直方图，间隔约 15 秒（各保留前 3 行）：

== 第 1 次 jcmd \<pid\> GC.class\_histogram 1: 746792 17923008 java.lang.Long (java.base@21.0.12.1)

 2: 399003 9576072 java.time.Instant (java.base@21.0.12.1) 3: 399000 9576000 RecentViewLeakApp$ProductView

== 第 2 次 1: 1008668 24208032 java.lang.Long (java.base@21.0.12.1)

 2: 539003 12936072 java.time.Instant (java.base@21.0.12.1) 3: 539000 12936000 RecentViewLeakApp$ProductView

GC.class\_histogram 默认只统计存活对象（会先做一次 Full GC），这些都是 GC 回收不掉的对象。15 秒里 ProductView 多了 14 万个，与每秒约 1 万次请求的速度吻合：**每一次请求产生的记录都被永久保留了下来**。 Long 约为 ProductView 的两倍，因为每条记录引用两个 Long （只有 -128～127 之间的 Long 会被缓存复 用）。

### 观测三：一直运行到 OOM 的 GC 日志（加上 -Xlog:gc:file=leak-gc.log 重新运行，共 51 行，节选）：

\[17.318s\]\[info\]\[gc\] GC(0) Pause Young (Normal) (G1 Evacuation Pause) 23M-\>20M(64M) 48.247ms \[31.797s\]\[info\]\[gc\] GC(1) Pause Young (Normal) (G1 Evacuation Pause) 33M-\>33M(64M) 44.950ms \[41.162s\]\[info\]\[gc\] GC(4) Pause Young (Prepare Mixed) (G1 Evacuation Pause) 42M-\>42M(64M) 24.393ms \[46.773s\]\[info\]\[gc\] GC(5) Pause Young (Mixed) (G1 Evacuation Pause) 47M-\>47M(64M) 24.392ms \[54.383s\]\[info\]\[gc\] GC(8) Pause Young (Prepare Mixed) (G1 Evacuation Pause) 55M-\>55M(64M) 15.874ms \[56.585s\]\[info\]\[gc\] GC(9) Pause Young (Mixed) (G1 Evacuation Pause) 57M-\>57M(64M) 15.520ms \[60.933s\]\[info\]\[gc\] GC(13) Pause Full (G1 Compaction Pause) 64M-\>57M(64M) 133.733ms ……

\[70.590s\]\[info\]\[gc\] GC(30) Pause Full (G1 Compaction Pause) 63M-\>63M(64M) 164.226ms \[70.712s\]\[info\]\[gc\] GC(32) Pause Full (G1 Compaction Pause) 63M-\>63M(64M) 120.280ms \[70.871s\]\[info\]\[gc\] GC(34) Pause Full (G1 Compaction Pause) 63M-\>63M(64M) 159.509ms

### 控制台的最后几行：

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

已处理请求：600000 java.lang.OutOfMemoryError: Java heap space

Dumping heap to dumps\\java\_pid148008.hprof ... Heap dump file created \[109258660 bytes in 0.308 secs\]

Exception: java.lang.OutOfMemoryError thrown from the UncaughtExceptionHandler in thread "main"

这是内存泄漏的“标准病历”：**回收后的占用一路上升**（20 → 33 → 42 → 47 → 55 → 57 MB）；Mixed GC 几乎回收不到东西；接着出现 5 次 Evacuation Failure （存活对象多到无处可复制）和 Full GC；最后 10 秒内连续 11 次 Full GC，每次停顿 100–160 毫秒却回收不到内存，这种状态常被称为 **GC 风暴**，服务虽 然活着却几乎无法处理请求。堆耗尽时 JVM 连打印异常堆栈的内存都申请不到，幸好堆转储保存了证据。 **修复版**（只列出与泄漏版不同的部分， main 方法打印时多输出了缓存用户数）：

**Java**

import java.util.ArrayDeque; import java.util.Deque;

import java.util.LinkedHashMap; _// ……其余 import 与泄漏版相同_

static final int MAX\_USERS = 10\_000; _// 最多缓存 1 万个用户_ static final int MAX\_VIEWS\_PER\_USER = 20; _// 每个用户只保留最近 20 条_

_// accessOrder=true 的 LinkedHashMap 按访问顺序排列，超出上限时淘汰最久未访问的用户_ static final Map\<Long, Deque\<ProductView\>\> RECENT\_VIEWS =

 new LinkedHashMap\<\>(16, 0.75f, true) { @Override

 protected boolean removeEldestEntry( Map.Entry\<Long, Deque\<ProductView\>\> eldest) {

 return size() \> MAX\_USERS; }

 };

static void recordView(Long userId, Long productId) { Deque\<ProductView\> views =

 RECENT\_VIEWS.computeIfAbsent(userId, id -\> new ArrayDeque\<\>()); views.addFirst(new ProductView(userId, productId, Instant.now()));

 if (views.size() \> MAX\_VIEWS\_PER\_USER) { views.removeLast(); _// 丢弃该用户最旧的一条_

 } }

### 用同样的参数运行修复版，每 10 秒采样一次 jstat ，最后做一次直方图，并记下程序的最后一行输出：

== jstat -gcutil \<pid\> 10000 7

| S0 S1 E O M | CCS | YGC |  | YGCT | FGC | FGCT | CGC | CGCT | GCT |
| ---: | ---: | --- | --- | ---: | --- | ---: | --- | ---: | ---: |
| - - 30.43 0.00 - | - |  | 0 | 0.000 | 0 | 0.000 | 0 | 0.000 | 0.000 |
| - 100.00 11.76 1.04 53.57 | 9.07 |  | 1 | 0.008 | 0 | 0.000 | 0 | 0.000 | 0.008 |
| - 100.00 67.65 1.04 53.57 | 9.07 |  | 1 | 0.008 | 0 | 0.000 | 0 | 0.000 | 0.008 |
| - 100.00 24.32 3.91 68.75 | 15.80 |  | 2 | 0.017 | 0 | 0.000 | 0 | 0.000 | 0.017 |
| - 100.00 75.68 3.91 68.75 | 15.80 |  | 2 | 0.017 | 0 | 0.000 | 0 | 0.000 | 0.017 |
| - 93.92 32.43 4.36 69.19 | 15.80 |  | 3 | 0.022 | 0 | 0.000 | 0 | 0.000 | 0.022 |
| - 93.92 83.78 4.36 69.19 | 15.80 |  | 3 | 0.022 | 0 | 0.000 | 0 | 0.000 | 0.022 |

== jcmd \<pid\> GC.class\_histogram（第 3～5 行） 3: 10000 400000 java.util.LinkedHashMap$Entry (java.base@21.0.12.1) 4: 12416 297984 java.time.Instant (java.base@21.0.12.1)

 5: 12413 297912 RecentViewLeakApp$ProductView

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

` ==  `程序输出的最后一行 已处理请求：`500000`，缓存用户数：`10000`

老年代稳定在 4% 左右，Full GC 为 0；处理了 50 万次请求后， `ProductView` 只有 12413 个，缓存用户数停 在上限 10000。泄漏消失了。

**开发者思维** **这个功能真的应该放在 JVM 内存里吗？**

修复版还有两个问题： `LinkedHashMap` 不是线程安全的，多个请求线程同时调用 `recordView` 会出错

（第 16 章）；多实例部署时每台服务器各存一份，换一台服务器“最近浏览”就不见了，重启也会丢 失。这种“多实例共享、有上限、允许过期”的数据更适合放进 Redis： `LPUSH` 加 `LTRIM` 只保留最近 20 条，再用 `EXPIRE` 设置过期（第 44、45 章）。JVM 内存适合放体量小、可重建、各实例独立的数 据。

### 15.13.5 验收标准

- 泄漏版能稳定复现 OOM，并生成堆转储文件。
- 能用 `jstat` 说明“老年代只涨不落”，能用两次直方图算出泄漏速度，能从 GC 日志中指出泄漏的三个 特征（回收后占用上升、Mixed GC 回收不到内存、连续 Full GC）。
- 修复版在 `-Xmx64m` 下连续运行 5 分钟以上不发生 OOM， `FGC` 保持为 0（ `jcmd GC.class_histogram` 和 带 `live` 的堆转储会主动触发 Full GC，也计入 `FGC` ，这几次不算）， `ProductView` 实例数稳定。
- 能说出泄漏对象的引用链：静态变量 `RECENT_VIEWS` → `HashMap` → 每个用户的 `ArrayList` →

`ProductView` 。

### 15.13.6 扩展挑战

1. 把修复版改为线程安全的实现，并用 10 个线程并发调用 `recordView` 验证。
2. 用 JFR 录制泄漏版 30 秒，用 `jfr view memory-leaks-by-site` 找出泄漏的分配位置（15.10.5 节）。
3. 写一个守护线程，每 10 秒用 `MemoryMXBean` 打印一次堆占用，超过 80% 时打印告警，体会第 54 章监控 告警的思路。
4. 为 LRU 淘汰逻辑写单元测试：插入 10001 个用户后，第一个用户应该已被淘汰（第 48 章）。

### 15.14 面试题

### 初级 Beginner

**Q1. JDK、JRE、JVM 有什么区别？**

**参考答案：** JVM 执行字节码、管理内存，是跨平台的关键；JRE 是 JVM 加核心类库，能运行程序；JDK 是 JRE 加 `javac` 、 `javap` 、 `jcmd` 等开发与诊断工具。开发要装 JDK，部署可以用 JRE 镜像或 `jlink` 定制的运 行时。JDK 11 起 Oracle 不再单独发布 JRE；JRE 镜像中没有诊断工具，线上排查要提前准备。 **考察点：** 三者的包含关系；是否了解 JDK 11 之后的变化及其对部署、排查的影响。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

**Q2. JVM 运行时数据区有哪些？哪些是线程私有的？**

**参考答案：** 程序计数器、虚拟机栈、本地方法栈线程私有；堆和方法区线程共享。堆存放对象和数组，是 GC 的主要区域；虚拟机栈中每次方法调用对应一个栈帧，包含局部变量表和操作数栈；方法区存放类的元数据， HotSpot 在 JDK 8 以后用本地内存中的元空间实现。代码缓存、直接内存等堆外内存也计入进程占用。 **考察点：** 区域划分与私有/共享；JDK 8 永久代到元空间的变化；是否知道堆外内存。

**Q3. 堆和栈有什么区别？**

**参考答案：** 栈线程私有，存放栈帧，局部变量（基本类型的值、对象的引用）随方法返回自动释放，空间不

足抛 `StackOverflowError` ；堆线程共享，存放对象本身，由 GC 回收，空间不足抛 `OutOfMemoryError: Java` `heap space` 。方法调用复制的是栈帧槽位中的值，所以 Java 只有值传递；多个线程访问堆中同一对象时要考 虑线程安全。

**考察点：** 能否从生命周期、共享性、错误类型对比，并联系值传递和线程安全。

**Q4. Java 有 GC，为什么还会内存泄漏？**

**参考答案：** GC 只回收从 GC Roots 不可达的对象。不再需要的对象如果仍被静态集合、无界缓存、线程池线 程的 `ThreadLocal` 等持有，GC 就无法回收，这就是 Java 的内存泄漏。表现为回收后的堆占用持续上升、 Full GC 越来越频繁，最终 OOM。预防：缓存设上限和过期时间， `ThreadLocal` 在 `finally` 中 `remove` ，资 源用 try-with-resources 关闭。

**考察点：** 是否理解“可达”与“需要”的区别；能否举出真实场景。

### 中级 Intermediate

**Q5. JVM 如何判断对象可以被回收？哪些对象可以作为 GC Roots？**

**参考答案：** HotSpot 使用可达性分析：从 GC Roots 出发遍历引用链，不可达的对象就是垃圾，互相引用也 照样回收；不用引用计数，是因为它无法处理循环引用。GC Roots 主要有：各线程栈帧中的局部变量和操作 数栈里的引用、类的静态变量、被 `synchronized` 持有的锁对象、JNI 引用、JVM 内部引用；只回收年轻代 时，老年代指向年轻代的引用也被当作根。

**考察点：** 可达性分析与引用计数的对比；GC Roots 的种类；加分项是知道跨代引用与卡表。

**Q6. 讲讲分代回收。对象什么时候进入老年代？Minor GC 和 Full GC 有什么区别？**

**参考答案：** 依据“大多数对象朝生夕死、熬过多次 GC 的对象难以消亡”的假说，堆分为年轻代（Eden 和两 个 Survivor）与老年代。新对象在 Eden 分配；Minor GC 把存活对象复制到 Survivor，年龄加 1；年龄达 到阈值（最大 15）、Survivor 放不下或是大对象时进入老年代。Minor GC 只回收年轻代，通常几毫秒； Full GC 回收整个堆和元空间，停顿长，常由老年代或元空间不足、 `System.gc()` 、回收跟不上分配引起。所 有 GC 都有 STW，区别在停顿长短。

**考察点：** 分代的依据；晋升条件；能否说清 STW 对接口延迟的影响。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

**Q7. 类加载的过程是怎样的？什么是双亲委派？为什么这样设计，有没有打破它的例子？** **参考答案：** 过程是加载、验证、准备、解析、初始化：准备阶段给静态变量赋默认值，初始化阶段执行 `<clinit>` 。JDK 9 之后有启动、平台、应用三个内置类加载器。双亲委派指先委派给父加载器，父加载器无 法加载时才自己加载，它保证核心类不被同名类替换、同一个类只加载一次。打破的例子：Tomcat 为每个 Web 应用使用独立的类加载器并优先加载应用自己的类；JDBC、SPI 通过线程上下文类加载器加载应用提供 的实现；热部署用新的类加载器重新加载类。

**考察点：** 各阶段的作用；委派流程与目的；能否举出真实框架的例子。

**Q8. G1 和 ZGC 各有什么特点？JDK 21 默认使用哪个收集器？** **参考答案：** 服务器级机器上默认是 G1，只有 1 个 CPU 或内存较小时默认用 Serial。G1 把堆划分为大小相 等的 Region，平时做 Young GC，堆占用较高时并发标记，再通过 Mixed GC 优先回收垃圾最多的老年代 Region，尽量满足停顿目标（默认 200 毫秒），适合大多数服务端应用。ZGC 几乎所有工作都与业务线程并 发，停顿通常低于 1 毫秒且与堆大小基本无关，适合大堆、低延迟场景，代价是更多 CPU 和内存余量；JDK 21 用 `-XX:+UseZGC -XX:+ZGenerational` 开启分代模式。

**考察点：** 收集器的工作方式与适用场景；默认值及其与容器配置的关系。

**Q9. 强、软、弱、虚四种引用有什么区别？ThreadLocal 为什么可能导致内存泄漏？** **参考答案：** 强引用可达就不回收；软引用在内存不足时回收，OOM 前一定被清除；弱引用在下一次 GC 时 回收；虚引用的 `get()` 永远为 `null` ，用于得知对象已被回收以清理堆外资源。 `ThreadLocal` 的值存放在线 程的 `ThreadLocalMap` 中，key 是对 `ThreadLocal` 的弱引用，value 是强引用。线程池线程长期存活，不调用 `remove()` 时 value 一直可达； `ThreadLocal` 通常还是静态变量，弱引用的 key 也不会被清除。所以必须在 `finally` 中 `remove()` ，这同时避免了下一个请求读到脏数据。

**考察点：** 四种引用的回收时机；能否把弱引用与 ThreadLocal 的结构、线程池的生命周期联系起来。

### 实践 Practical

**Q10. 常见的 OOM 有哪些？线上发生 OOM 你会怎么排查？** **参考答案：** 常见的有 `Java heap space` 、 `GC overhead limit exceeded` 、 `Metaspace` 、直接内存不足、 `unable to create native thread` 。步骤：根据错误信息确定区域；用事先开启的

`HeapDumpOnOutOfMemoryError` 拿到堆转储，结合 GC 日志判断是缓慢泄漏还是瞬时峰值；在 MAT 中用 Dominator Tree 找出占用最多的对象，沿 GC Roots 引用链定位代码；修复后用相同数据规模压测验证。没 有 OOM 日志而退出码是 137，则是容器内存超限被杀。

**考察点：** 是否有“先保留证据”的意识；工具链是否完整；能否区分 JVM OOM 与容器 OOMKilled。

**Q11. 线上 CPU 使用率突然飙到 100%，怎么定位到具体代码？** **参考答案：** 用 `top` 找到 CPU 最高的 Java 进程， `top -H -p <pid>` 找到最忙的线程号，再用 `jstack` 生成线 程转储，按线程号找到对应线程（JDK 21 的 `nid` 是十进制，JDK 17 及更早是十六进制），看它的状态和 栈。连续抓两三次，同一线程始终 `RUNNABLE` 且停在同一段代码，基本就是死循环或计算密集逻辑；JDK 21 转储中两次 `cpu=` 的差值也能直接找到忙碌线程。还要用 `jstat` 排除频繁 GC 造成的 CPU 高。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

**考察点：** 从进程到线程再到代码的定位链路；是否多次采样；是否想到 GC 也会造成 CPU 高。

**Q12. 在 Docker 或 Kubernetes 中，堆应该怎么设置？为什么不把 -Xmx 设成容器内存大小？如果 Pod 因** **OOMKilled 反复重启、却没有任何 OutOfMemoryError 日志，该怎么查？**

**参考答案：** JDK 10 起 JVM 能识别容器的内存限制，但默认最大堆只有 25%。推荐用 - `XX:MaxRAMPercentage=60` 到 `75` 让堆随容器规格调整，并开启 `HeapDumpOnOutOfMemoryError` （转储目录挂载 存储卷）和 `ExitOnOutOfMemoryError` 。不能设成 100%，因为元空间、线程栈、代码缓存、直接内存和 GC 数据结构都在堆外，总占用超过限制会被内核直接杀死（退出码 137），既没有异常日志也没有堆转储。 OOMKilled 正是这种情况：开启 NMT，用 `jcmd VM.native_memory` 查看各部分内存，检查线程数、直接内 存与元空间是否持续增长；解决办法是降低堆比例、为元空间和直接内存设上限、修复非堆泄漏，必要时提高 容器内存。另外，容器只有 1 个 CPU 或内存上限低于约 1792 MB 时，JVM 会默认选择 Serial GC，需要 G1 就显式指定 `-XX:+UseG1GC` 。

**考察点：** 容器感知与百分比参数；对“堆 + 非堆”的理解；能否区分 JVM OOM 与容器 OOMKilled 并使用 NMT。

### 场景 Scenario

**Q13. 一个服务刚重启时一切正常，运行几天后接口越来越慢，最后 OOM 重启，周而复始。你会如何分析？** **参考答案：** 典型的内存泄漏。先看 GC 日志或监控，确认每次 GC 后的占用持续抬升、Full GC 越来越频繁， 接口变慢正是 GC 停顿越来越多所致，最后形成 GC 风暴。然后在两个时间点用 `jcmd GC.class_histogram` 对比，找出数量持续增长的类；在 OOM 堆转储中查看这些对象到 GC Roots 的引用链，通常指向静态集 合、无界缓存、未清理的 `ThreadLocal` 或未注销的监听器。修复后观察几天，确认回收后的占用不再上升。 定期重启加告警只能止血，不是解决方案。

**考察点：** 能否从现象联想到泄漏；是否会对比两个时间点的证据；是否区分止血与根治。

**Q14. 某个时刻所有接口都超时，但 CPU 和内存都很低，你会怎么排查？** **参考答案：** CPU 低说明线程都在等待而不是计算，第一时间连续抓几次线程转储，重点看三种情况：末尾是 否报告 `Found one Java-level deadlock` ，若是就按锁持有关系修正加锁顺序；Tomcat 工作线程是否都卡在 同一个调用上，例如等待数据库连接池、等待一个没有超时的外部 HTTP 调用；线程池是否已满、请求都在 排队。临时可以重启实例、对慢的下游熔断降级；根治要统一加锁顺序、为远程调用设置超时、合理配置连接 池与线程池（第 16、57 章）。

**考察点：** 能否根据“CPU 低”判断线程在等待；是否熟悉线程转储分析；是否有超时、熔断等工程意识。

### 15.15 本章小结

- **JDK、JRE、JVM**：JDK = JRE + 工具，JRE = JVM + 核心类库；HotSpot 由类加载子系统、运行时数 据区、执行引擎组成；JDK 11 起不再单独发布 JRE。
- **执行**：字节码与平台无关；解释器负责启动，JIT 编译热点代码，所以有预热； `javap` 能看到局部变量表 与操作数栈如何配合。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

- **类加载**：加载、验证、准备、解析、初始化，按需进行；三个内置类加载器按双亲委派协作；类的身份是 “类名 + 类加载器”。
- **内存区域**：程序计数器、虚拟机栈、本地方法栈线程私有，堆和元空间共享；进程内存 = 堆 + 非堆。 `new` 在 TLAB 中分配；方法调用复制槽位中的值；字符串常量池中的字符串在堆中。
- **GC**：从 GC Roots 做可达性分析；年轻代复制、老年代整理；Minor、Mixed、Full GC 范围与代价不 同，都有 STW；默认 G1，ZGC 面向低延迟；GC 日志中回收后的值反映存活数据量。
- **内存问题**：先看 OOM 信息定位区域；峰值过大用分页与流式处理；Metaspace 问题多是类加载器泄 漏；栈溢出先找递归和对象环；典型泄漏是静态集合、未关闭资源、未 `remove` 的 `ThreadLocal` 。
- **参数、工具与后端实践**：容器中用 `MaxRAMPercentage` 设堆并留足非堆余量，开启堆转储、GC 日志与

`ExitOnOutOfMemoryError` ； `jcmd` 、 `jstat` 、 `jstack` 、 `jmap` 、JFR 各有分工；分清 JVM OOM 与 OOMKilled，线上 OOM 按“止血、确认类型、保留证据、分析、修复验证、复盘”处理。

**知识连接** **本章知识将在哪里继续使用**

- 第 16 章：线程状态、 `synchronized` 的字节码、死锁的四个必要条件、ThreadLocal 与线程池。
- 第 28–30 章：单例 Bean 常驻老年代；动态代理生成的类存放在元空间；Spring Boot 的启动与类

加载。

- 第 51、52 章：镜像中的 JVM 参数、挂载存储卷保存堆转储、发布时的预热与健康检查。
- 第 54 章：用 Actuator 和 Micrometer 监控堆、GC、线程等 JVM 指标并设置告警。
- 第 59、61 章：性能优化；把本章的工具组合成完整的故障排查手册。

### 15.16 掌握检查清单（Mastery Checklist）

我能不看资料画出 JVM 运行时数据区，标出线程私有和共享的区域，并说出各区域可能抛出的错误。

我能用 `javap -c -l` 阅读一个简单方法的字节码，逐条说出操作数栈和局部变量表的变化。

我能用计时程序和 `-XX:+PrintCompilation` 证明 JIT 预热的存在，并解释服务上线时为什么要预热。

我能描述类加载的五个阶段，解释练习 15-6 的输出，并画出双亲委派的流程。

我能用 GC Roots 判断一段代码中哪些对象可以被回收，并解释循环引用为什么不影响回收。

我能读懂一行 G1 日志，并根据一段日志判断内存是健康的锯齿形还是存在泄漏。

我能比较 Serial、Parallel、G1、ZGC 的特点，说出 JDK 21 的默认选择以及容器中可能发生的变化。

我能复现 `Java heap space` 、 `Metaspace` 与 `StackOverflowError` ，并给出各自的定位思路与修复方法。

我能识别静态集合、未关闭资源、未清理 ThreadLocal 三类内存泄漏，并写出正确的代码。

我能为生产环境写出一组 JVM 参数（堆比例、堆转储、OOM 退出、GC 日志），并解释每一项的作 用。

我能用 `jstat` 和两次对象直方图找出持续增长的类，用 `jstack` 找出 CPU 最高的线程和死锁线程。

我能解释 Spring Boot 应用的内存构成，为 1 GB 的容器给出合理的堆设置，并区分 JVM OOM 与容器 OOMKilled。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

### 15.17 练习答案与解析

**练习 15-1 解答**　JDK 包含 JRE，JRE 包含 JVM：JVM 执行字节码、管理内存；JRE 加入核心类库，能运行 程序；JDK 再加入 `javac` 、 `jcmd` 等开发和诊断工具。开发机要编译、调试，必须装 JDK；生产容器只需运 行，JRE 镜像更小、攻击面更小。代价是容器内没有 `jcmd` 、 `jstack` 、 `jmap` 。弥补：预先开启 GC 日志、 `HeapDumpOnOutOfMemoryError` ，必要时开启 JFR；用 `kill -3 <pid>` 把线程转储输出到应用日志；或准备一 个带完整 JDK 的诊断镜像（第 51、52 章）。

**练习 15-2 解答**　虚拟机栈线程私有，每次方法调用一个栈帧，存放局部变量表（基本类型的值、对象的引 用）、操作数栈和返回地址；方法返回时栈帧自动弹出，不需要 GC；调用太深抛 `StackOverflowError` ，线 程多到无法再分配栈时抛 `OutOfMemoryError: unable to create native thread` 。堆所有线程共享，存放对象 和数组，对象不可达后由 GC 回收，空间不足抛 `OutOfMemoryError: Java heap space` 。所以只用局部变量的 方法天然线程安全，共享对象则要考虑线程安全（第 16 章）。

**练习 15-3 解答**　GC Roots 是可达性分析的起点：各线程栈帧中局部变量和操作数栈里的引用、类的静态变 量、被 `synchronized` 持有的锁对象、JNI 引用、JVM 内部引用，以及只回收年轻代时老年代指向年轻代的引 用。不用引用计数，是因为循环引用的对象计数永远不为 0，外界访问不到也无法回收，而且每次引用赋值都 要增减计数。可达性分析从根出发，循环引用不影响结果。

**练习 15-4 解答**　Minor GC 只回收年轻代，存活对象少、用复制算法，通常几毫秒；Full GC 回收整个堆和 元空间，停顿可达数百毫秒甚至数秒，常由老年代或元空间不足、 `System.gc()` 、回收跟不上分配引起。 Stop-The-World 指 GC 某些阶段必须暂停所有应用线程，否则对象关系会在标记、移动过程中被修改。停顿 期间所有请求被挂起，响应时间出现毛刺，严重时请求超时、健康检查失败；频繁 Full GC 往往还是内存泄漏 的信号。

**练习 15-5 解答**　类加载器先检查是否已加载过；没有就委派给父加载器，层层向上到启动类加载器；父加载 器找不到，子加载器才自己查找；都找不到则抛 `ClassNotFoundException` 。好处一是保护核心类库， `java.lang.String` 只能由启动类加载器加载；好处二是保证同一个类只加载一次。自己写 `java.lang.String` ，JDK 21 编译时就报 `package exists in another module: java.base` ；即使强行编译出 class 文件放到类路径上，JVM 加载的仍是真正的 `String` ，15.3.3 节的实验甚至报告“找不到 main 方 法”。

**练习 15-6 解答**　输出：

```
count1 = 1, count2 = 0
```

准备阶段，三个静态变量被置为默认值： `INSTANCE = null` 、 `count1 = 0` 、 `count2 = 0` 。初始化阶段按书写 顺序执行 `<clinit>` ： `INSTANCE = new Counter()` 执行构造器， `count1` 、 `count2` 都变为 1； `static int` `count1;` 没有赋值语句，保持 1； `static int count2 = 0;` 又把 `count2` 赋值为 0。可见“默认值”和“你 写的初始值”在两个阶段分别赋予，而初始化严格按书写顺序进行。实际开发中应避免这种依赖顺序的写法。 **练习 15-7 解答**　（1） `discounted` 是静态方法：签名中带有 `static` ；更本质的是它的第一条指令 `iload_0` 把 0 号槽位当作 int 参数，而实例方法的 0 号槽位总是 `this` ， `withShipping` 的参数从 `iload_1` 开始读。（2）源代码：

**Java**

```
static int discounted(int priceInCents) {    return priceInCents * 90 / 100;
```

|  | Java 后端开发完整自学教材 · 第一卷（下） | 第 15 章 JVM 与内存基础 |
| --- | --- | --- |
| } |  |  |
| int | withShipping(int |  priceInCents) { |

 int shipping = priceInCents \>= 9900 ? 0 : 800; return priceInCents + shipping;

}

### if\_icmplt 11 表示“小于 9900 就跳到偏移量为 11 的指令”（指令前的编号是字节偏移，不是第几条指 令），即运费 800；否则 iconst\_0 得到 0，两个分支在偏移量 14 的 istore\_2 汇合。（3）0 号槽位是 this ，1 号是参数 priceInCents ，2 号是局部变量 shipping 。

### 练习 15-8 解答　A、C、D 可以被回收，B 不能。A 只被局部变量 a 引用， a = null 后没有引用链到达

它。B 被静态变量 registry 引用的列表持有，静态变量是 GC Root。C 是数组，D 是它的元素，数组又通 过 pair\[1\] 引用自己形成环； pair = null 之后，从任何 GC Root 都到达不了 C，环内的 C 和 D 一起成为 垃圾，这正是可达性分析优于引用计数之处。注意“可以被回收”不等于“立即被回收”，时机由 GC 决定。 **练习 15-9 解答**　以 101M-\>32M(128M) 0.461ms 为例：回收前堆用了 101 MB，回收后剩 32 MB，括号中是 当前堆的总大小，最后是停顿时间。日志一（15.6.7 节）每次回收后都落回 32 MB，存活数据稳定、停顿不 到 1 毫秒，是健康的锯齿形。日志二（15.13 节）回收前后几乎相等（ 42M-\>42M ），说明堆里几乎全是存活 对象，且回收后的值从 42 MB 涨到 57 MB，最后出现 133 毫秒的 Full GC。日志二更可能存在泄漏，下一步 用对象直方图和堆转储确认。

### 练习 15-10 解答　关键代码（完整程序还包括 import 和制造垃圾的循环）：

**Java**

MemoryUsage heap = ManagementFactory.getMemoryMXBean().getHeapMemoryUsage(); System.out.printf("堆：used=%d MB, committed=%d MB, max=%d MB%n",

 heap.getUsed() \>\> 20, heap.getCommitted() \>\> 20, heap.getMax() \>\> 20); System.out.println("JIT 编译器：" + ManagementFactory.getCompilationMXBean().getName()); for (GarbageCollectorMXBean gc : ManagementFactory.getGarbageCollectorMXBeans()) {

 System.out.printf("GC \[%s\]：次数=%d，累计耗时=%d ms%n", gc.getName(), gc.getCollectionCount(), gc.getCollectionTime());

} _// 启动参数、已加载类、线程数分别来自 RuntimeMXBean、ClassLoadingMXBean、ThreadMXBean_

### java -Xmx64m -Dstdout.encoding=UTF-8 JvmInfo 的运行结果：

堆：used=8 MB, committed=64 MB, max=64 MB JVM 参数：\[-Xmx64m, -Dstdout.encoding=UTF-8\]

已加载类：915 线程数：7

JIT 编译器：HotSpot 64-Bit Tiered Compilers GC \[G1 Young Generation\]：次数=14，累计耗时=16 ms

GC \[G1 Concurrent GC\]：次数=0，累计耗时=0 ms GC \[G1 Old Generation\]：次数=0，累计耗时=0 ms

### 加上 -XX:+UseSerialGC 后，最后两行变为 GC \[Copy\]：次数=12，累计耗时=9 ms 和 GC \[MarkSweepCompact\]：次数=0，累计耗时=0 ms ：年轻代用复制算法，老年代用标记-清除-整理，名称直接对应

### 15.6.3 节的算法。第 54 章 Actuator 暴露的 jvm.gc.\* 指标底层用的就是这些 MXBean。

### 练习 15-11 解答　核心是 ThreadMXBean.findDeadlockedThreads() ，没有死锁时返回 null ：

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

**Java**

ThreadMXBean threads = ManagementFactory.getThreadMXBean(); while (true) {

 Thread.sleep(1\_000); long\[\] ids = threads.findDeadlockedThreads();

 if (ids != null) { for (ThreadInfo info : threads.getThreadInfo(ids)) {

 System.out.println("发现死锁：" + info.getThreadName() + " 等待 " + info.getLockName() + "，该锁被 " + info.getLockOwnerName() + " 持有"); }

 System.exit(1); _// 真实系统中应该报警，而不是退出_ }

}

### 两个工作线程（设为守护线程）用 synchronized 以相反顺序获取 STOCK 、 ORDER 两把锁。运行结果：

发现死锁：order-create 等待 java.lang.Object@50040f0c，该锁被 order-cancel 持有 发现死锁：order-cancel 等待 java.lang.Object@1a6c5a9e，该锁被 order-create 持有

### jstack 的死锁检测用的是同一套机制。死锁一旦发生，相关线程无法自行恢复，看门狗只能报警；根本办法 仍是统一加锁顺序或使用带超时的 tryLock 。

### 练习 15-12 解答　关键代码（ plugins 目录中放的是编译好的 public class PriceRule 。如果直接使用

### 15.8.3 节那个没有 public 的 PriceRule ，由于运行时包由“包名 + 类加载器”共同决定， ClassIdentityDemo 与 loaderA 定义的 PriceRule 不在同一个包里， newInstance() 会先抛出 IllegalAccessException ）：

**Java**

URL\[\] path = { Path.of("plugins").toUri().toURL() }; try (URLClassLoader loaderA = new URLClassLoader("loaderA", path, null);

 URLClassLoader loaderB = new URLClassLoader("loaderB", path, null)) { Class\<?\> a = loaderA.loadClass("PriceRule");

 Class\<?\> b = loaderB.loadClass("PriceRule"); System.out.println("是同一个类：" + (a == b));

 Object ruleFromA = a.getDeclaredConstructor().newInstance(); System.out.println("b.isInstance(ruleFromA)：" + b.isInstance(ruleFromA));

 b.cast(ruleFromA); }

### 运行结果（另外两行打印了类名是否相同、 a 的加载器名称）：

类名相同：true 是同一个类：false

a 的加载器：loaderA b.isInstance(ruleFromA)：false

Exception in thread "main" java.lang.ClassCastException: Cannot cast PriceRule to PriceRule at java.base/java.lang.Class.cast(Class.java:4069)

at ClassIdentityDemo.main(ClassIdentityDemo.java:17)

### 两个加载器的父加载器都是启动类加载器，找不到 PriceRule ，于是各自从 plugins 目录加载了一份。类的

### 身份是“类名 + 定义它的类加载器”， a 和 b 是两个类型，所以出现了“PriceRule 不能转换成 PriceRule”这种看似荒谬的报错。在热部署、插件系统、DevTools 中遇到它，就检查同一个类是否被多个类 加载器加载了。

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础

**练习 15-13 解答**　**根本原因**： CacheKey 没有重写 equals 和 hashCode ，默认按对象身份比较。每次请求 new 出的 CacheKey 即使内容相同， HashMap 也视为不同的键，于是每次都插入新数据，最终 OOM（第 9 章 equals / hashCode 契约）。**排查思路**：“缓存条数 = 请求数”是最直接的线索；对象直方图中 CacheKey 、 HashMap$Node 持续增长；堆转储中有大量内容相同的 CacheKey 。**修复**：把键改为 record，它根 据所有字段自动生成 equals 和 hashCode ：

**Java**

record CacheKey(long productId, String lang) { }

### 把循环改为 30 万次以便程序结束，修复后的输出：

请求数 100000，缓存条数 100 请求数 200000，缓存条数 100

请求数 300000，缓存条数 100

### 预防：作为 Map 键或放入 Set 的类，保证 equals / hashCode 正确，优先用 record；缓存还应设置容量上 限，即使键写错了，也只是命中率低，而不会撑爆内存。

### 练习 15-14 解答　JVM 遇到第一个无法识别的参数就退出，所以只报了 PermSize ，删掉它又会报

MaxPermSize 、 UseConcMarkSweepGC ，应一次性逐项核对： -XX:PermSize 、 -XX:MaxPermSize 随永久代被移 除，删除，如需限制类元数据改用 -XX:MaxMetaspaceSize ； -XX:+UseConcMarkSweepGC 在 JDK 14 被移除， 删除，使用默认的 G1； -XX:+PrintGCDetails 和 -Xloggc 只给出警告并被映射为 -Xlog ，应直接改写； - Xms512m -Xmx512m 仍然有效。修改后：

**Shell**

java -Xms512m -Xmx512m -XX:MaxMetaspaceSize=256m \\ -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/app/dumps/ \\

 "-Xlog:gc\*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m" \\ -jar minimall.jar

### 部署在容器中时，还可以把 -Xms / -Xmx 换成 -XX:MaxRAMPercentage=75 。

### 练习 15-15 解答　根本原因： transfer 按参数顺序加锁。线程一执行 transfer(北京, 上海) ，先锁北京再

### 锁上海；线程二执行 transfer(上海, 北京) ，顺序相反。两个线程各自拿到第一把锁后都在等对方手里的 锁， jstack 的结论正是“互相等待对方持有的 Warehouse 锁”。修复：无论方向如何，都按仓库 id 从小到 大的固定顺序加锁：

**Java**

static void transfer(Warehouse from, Warehouse to, int quantity) { Warehouse first = from.id \< to.id ? from : to; _// 永远先锁 id 小的仓库_

 Warehouse second = (first == from) ? to : from; synchronized (first) {

 sleepQuietly(100); synchronized (second) {

 from.stock -= quantity; to.stock += quantity;

 System.out.println("调拨完成：" + from.id + " -\> " + to.id); }

 } }

### 两个方向同时调拨，修复后的运行结果：

Java 后端开发完整自学教材 · 第一卷（下） 第 15 章 JVM 与内存基础 调拨完成：`1 -> 2`

调拨完成：`2 -> 1`

加锁顺序变了，但扣减和增加的仍是 `from` 和 `to` ，业务含义不变。真实系统中库存在数据库里，多实例部署 时 JVM 锁也不再有效，要用数据库行锁或分布式锁，同样要注意加锁顺序（第 23、45 章）。 **练习 15-16 解答**　参考做法：在 JConsole 或 VisualVM 中连接 `RecentViewLeakApp` ，堆曲线呈锯齿形，但 每个低谷都比上一个高，老年代几乎单调上升。生成堆转储后在“类”视图按实例数排序，排在前面的是 `Long` 、 `Instant` 、 `ProductView` 。用 MAT 打开 OOM 时的 `.hprof` ，Dominator Tree 中占用最大的是一个 `HashMap` ，展开后是约 5 万个 `ArrayList` （每个用户一个，与直方图中的数量一致）；对任一 `ProductView` 执行 Path to GC Roots（排除弱引用和软引用），引用链为静态字段 `RECENT_VIEWS` → `HashMap` → `ArrayList` → `ProductView` 。报告应包含现象、证据（曲线、直方图对比、引用链）、根因、修复与验证结 果。

**练习 15-17 解答**　参考思路：以 15.11.1 节模拟 1 GB、2 核容器的那次实测为基准，压测后总占用 205 MB、堆 60 MB，非堆约 145 MB：元空间与类空间约 34 MB、代码缓存约 20 MB、GC 数据结构约 38 MB、CDS 归档与符号表约 24 MB，线程栈、JIT 编译器工作区等约 29 MB。依赖越多，元空间与代码缓存 越大，可按 200–300 MB 预留非堆。1 GB、2 核容器的参考参数：

**Shell**

```
java -XX:MaxRAMPercentage=70 \     -XX:+UseG1GC \
     -XX:MaxMetaspaceSize=256m \
     -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/app/dumps/ \
     -XX:+ExitOnOutOfMemoryError \
     "-Xlog:gc*:file=/app/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=20m" \     -jar app.jar
```

理由：最大堆约 700 MB，给非堆留出约 300 MB；元空间设宽松上限，让类加载器泄漏以清晰的错误暴露， 而不是让容器被杀；堆转储写到挂载的存储卷；OOM 时立即退出，由平台重启；GC 日志用于事后分析。显 式指定 G1，是因为 1 GB 低于服务器级机器约 1792 MB 的内存门槛，即使有 2 核，JVM 默认也会选 Serial （15.6.6 节），而上面的预算是按 G1 实测的；想用 Serial 也可以，但要在压测中对比停顿时间后再决定。 这只是起点，还要在压测下观察 NMT、GC 日志和容器内存曲线再调整。

## Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

**PHASE 2 · JAVA CORE · JAVA 核心**

**第 16 章**

# Java 并发编程基础

_Chapter 16 · Java Concurrency_

**本章学习目标**

- 解释进程与线程、并发与并行的区别，说清 Tomcat“一个请求一个线程”的模型为什么会让 Spring 单例 Bean 面临线程安全问题。
- 用 Thread、Runnable、Callable 创建线程，区分 `start()` 与 `run()` ，并根据线程的六种状态判断 一个线程正在做什么。
- 识别“读-改-写”和“先检查后执行”两类竞态条件，选择 synchronized、ReentrantLock、原子 类或并发集合加以修复，并说明 volatile 能做什么、不能做什么。
- 解释监视器锁、可重入、CAS、可见性与 happens-before 等底层机制，说出 LongAdder 与 ConcurrentHashMap 高性能的原因。
- 用 jstack 定位死锁、线程池耗尽、线程池饥饿等问题，并用固定加锁顺序、tryLock 超时等手段预防 死锁。
- 按七大参数正确创建 ThreadPoolExecutor，画出任务提交流程，选择拒绝策略，并说明为什么不推 荐 Executors 的工厂方法。
- 用 CompletableFuture 配合自定义线程池并行聚合多个下游调用，处理异常、超时与降级；正确使 用并清理 ThreadLocal。
- 了解虚拟线程的适用场景，并解释为什么多实例部署时 JVM 内的锁无法防止超卖。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 3 章进程与线程的初步概念；第 4 章 4.6.2 节局部变量自增（ `n = n++` ）的字节码；第

5 章虚拟机栈与局部变量；第 7 章可变静态变量导致的“订单串号”与 final；第 9 章 HashMap 非 线程安全的实验；第 11 章异常处理；第 12 章 Lambda 与 Stream；第 15 章 JVM 内存区域与 jstack、jcmd 等工具。

- **本章解决的问题**：多个线程同时执行同一段代码时，怎样保证数据正确；怎样安全、高效地使用线程 资源；出现卡死、超卖、数据串号时如何排查。
- **后续应用**：第 23 章事务、行锁与库存条件更新；第 28 章单例 Bean 与无状态设计；第 30、31 章 Tomcat 线程配置；第 36 章 MDC 与 traceId；第 38 章 PageHelper 的 ThreadLocal 陷阱；第 39 章 `@Transactional` 用 ThreadLocal 绑定数据库连接；第 40 章 SecurityContextHolder；第 45 章 Redis 分布式锁；第 56 章双重检查单例；第 57 章 `@Async` 、线程池配置与并发控制选型；第 59 章 线程池调优与 CPU 飙高排查；第 60 章秒杀系统设计。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### 16.1 进程与线程；并发 vs 并行 MUST KNOW

在命令行输入 `java -jar minimall.jar` ，一个 Spring Boot 应用就启动了。它监听 8080 端口，同时为成百 上千个用户服务。“同时”是怎么做到的？答案就藏在进程和线程里。

### 16.1.1 进程：操作系统分配资源的单位

**进程（Process）** 是一个正在运行的程序实例。操作系统为每个进程分配独立的内存地址空间、打开的文 件、网络端口等资源。第 3 章说过，部署好的 MiniMall 就是一个长期运行的 JVM 进程；MySQL 是另一个 进程，两者通过 TCP 的 3306 端口通信。

进程之间是隔离的：MiniMall 崩溃不会直接破坏 MySQL 的内存。隔离带来了安全，也带来了成本——创建 进程、在进程之间交换数据都比较“重”。

### 16.1.2 线程：CPU 调度的单位

**线程（Thread）** 是进程内部的一条执行路径，是操作系统调度 CPU 的基本单位。一个进程可以有很多线 程，它们共享进程的大部分内存，但各自拥有独立的执行现场。结合第 15 章的 JVM 运行时数据区，可以画 成这样：

**JVM 进程（MiniMall，监听** 操作系统为它分配内存、文件句柄、网络端口

**8080 端口）**

new 出来的对象：单例 Bean、缓存 Map、static 变量（位于 Class **堆 Heap：所有线程共享**

对象中）

**方法区 / 元空间：所有线程共** 类的元数据、方法字节码

**享**

**线程私有：每个线程一份** 虚拟机栈（局部变量、方法参数）、程序计数器、本地方法栈

这张图是理解本章的钥匙：

- **堆是共享的**。任何线程只要拿到某个对象的引用，就能读写它的字段。
- **栈是私有的**。方法的局部变量和参数存放在当前线程的栈帧中，其他线程看不到（第 5 章）。

由此得到一条贯穿全章的结论：**线程安全问题只会出现在“多个线程共享、并且可以被修改”的数据上**。只用 局部变量的方法，天然线程安全。

| **对比项** | **进程** | **线程** |
| --- | --- | --- |
| 定位 | 资源分配的单位 | CPU 调度的单位 |
| 内存 | 独立地址空间，互相隔离 | 共享所属进程的堆和方法区 |
| 创建与切换成本 | 高 | 较低（但也不便宜，见 16.11 节） |
| 通信方式 | 网络、文件、管道等 | 直接读写共享对象 |
| 一个崩溃时 | 通常不影响其他进程 | 未捕获异常只结束该线程，但可能破坏共享数据 |

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

## 16.1.3 一个最简单的 Java 程序有几个线程

### 你可能以为只有一个 main 线程。来看看实际情况：

`JvmThreadsDemo.java` **Java**

```
import java.util.Comparator;
public class JvmThreadsDemo {
    public static void main(String[] args) {
```

`         System.out.println("CPU  `逻辑核数："`  + Runtime.getRuntime().availableProcessors()); ` `         System.out.println( `"当前线程："`  + Thread.currentThread().getName()); `

`         System.out.println("JVM  `中存活的`  Java  `线程："`);` `         Thread.getAllStackTraces().keySet().stream() `

`                 .sorted(Comparator.comparing(Thread::getName)) ` `                 .forEach(t -> System.out.printf("  %-20s  `守护线程` =%-5b  `状态`=%s%n"`,

```
                        t.getName(), t.isDaemon(), t.getState()));    }
}
```

### 重要说明 如何运行本章示例

### 本章示例都是单文件程序，可以在 IDEA 中直接运行，也可以在命令行中执行 `javac -encoding UTF-8`

### `JvmThreadsDemo.java` 和 `java JvmThreadsDemo` 。所有运行结果都来自本书作者电脑上 JDK 21 （Temurin 21.0.12，24 个逻辑核）的真实运行。多线程程序的输出顺序和数字每次都可能不同，你的 结果不必与书中完全一致，但规律是一样的。

### 运行结果：

` CPU  `逻辑核数：`24` 当前线程：`main`

` JVM  `中存活的`  Java  `线程： `   Attach Listener       `守护线程` =true   `状态`=RUNNABLE`

`   Common-Cleaner        `守护线程` =true   `状态`=TIMED_WAITING` `   Finalizer             `守护线程` =true   `状态`=WAITING`

`   Notification Thread   `守护线程` =true   `状态`=RUNNABLE` `   Reference Handler     `守护线程` =true   `状态`=RUNNABLE`

`   Signal Dispatcher     `守护线程` =true   `状态`=RUNNABLE` `   main                  `守护线程` =false  `状态`=RUNNABLE`

### 这么简单的程序，JVM 里也有 7 个 Java 线程：Reference Handler、Finalizer、Common-Cleaner 处理垃

圾回收中的引用对象（第 15 章）；Signal Dispatcher 和 Attach Listener 响应操作系统信号以及 jstack、 jcmd 等工具的连接请求；Notification Thread 负责向 JMX 监控发送内存、GC 等事件通知。GC 线程、JIT 编译线程是 JVM 内部线程，不在列表中，16.9 节的 jstack 输出里能看到。除了 main，其余都是 **守护线程** **（Daemon Thread）**：JVM 中只剩守护线程时，JVM 就会退出。

## 16.1.4 并发与并行

### 这两个词经常被混用，但含义不同：

- **并发（Concurrency）**：多个任务在 **同一时间段内** 都在推进。即使只有一个 CPU 核心，操作系统也可 以给每个线程分配很短的 **时间片（Time Slice）**，轮流执行，看起来像是同时进行。
- **并行（Parallelism）**：多个任务在 **同一时刻** 真正同时执行，需要多个 CPU 核心。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

操作系统把 CPU 从一个线程切换到另一个线程时，要保存和恢复寄存器、程序计数器等执行现场，这叫 **上下** **文切换（Context Switch）**。一次只需微秒级时间，但线程太多、切换太频繁时，CPU 会把大量时间花在 “切换”而不是“干活”上。

**通俗理解** **一个咖啡师与三个咖啡师** 一个咖啡师接了三张订单：先给 A 磨豆，趁萃取的空当给 B 打奶泡，再回来给 A 拉花——三杯都在推 进，这是**并发**。三个咖啡师每人各做一杯，同一时刻三杯都在制作，这是**并行**。

回到技术：并发描述“程序的结构”，即有多个可以交替推进的任务；并行描述“执行的方式”，即多 个核心同时运行。单核只能并发，多核上两者通常同时存在。

放到后端：8 核服务器上 Tomcat 可能有 200 个线程在处理请求，但任一时刻最多 8 个真正占用 CPU，其余 大多在等数据库、Redis 或第三方接口返回。等待 I/O 不需要 CPU，所以线程数可以远多于核心数，这一点 在 16.11 节（线程池大小）和 16.14 节（虚拟线程）中会反复出现。

**开发者思维** **单核 CPU 上会出现线程安全问题吗？** 会。线程安全问题来自 **交替执行（Interleaving）**：线程 A 刚读出一个值、还没写回，时间片用完，切 换到线程 B 修改了同一个值；A 恢复后写回的是基于旧值算出的结果。只要共享可变数据，单核多核都 必须做同步保护，多核只是让冲突更频繁、更容易暴露。

### 16.2 为什么 Web 后端必须理解线程安全 MUST KNOW

“我写的是业务代码，又没有创建线程，和并发有什么关系？”——关系非常大。你写的每一个 Controller、Service，从上线第一天起就运行在多线程环境中。

### 16.2.1 Tomcat：一个请求一个线程

Spring Boot 默认内嵌 Tomcat。它的接收线程（Acceptor）接受 TCP 连接，轮询线程（Poller）发现某个 连接有数据可读，就把它交给 **工作线程池** 中的一个线程；这个线程解析 HTTP 请求，依次执行过滤器、 DispatcherServlet、Controller、Service、Mapper，直到写回响应。

整个过程中这个线程一直被该请求占用，包括等待数据库的时间，这叫 **一个请求一个线程（Thread-per-** **Request）**。处理完以后线程回到线程池，接着处理下一个请求——**线程会被不同的请求反复复用**，这一点 在 16.13 节讲 ThreadLocal 时至关重要。

Spring Boot 3.5 中 Tomcat 工作线程默认最多 200 个（ `server.tomcat.threads.max=200` ），最少保持 10 个（ `server.tomcat.threads.min-spare=10` ），线程名形如 `http-nio-8080-exec-1` 。这些配置在第 30 章详 细介绍。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

用户 A POST /api/orders

http-nio-8080-exec-1

|  | Acceptor / Poller |  | OrderService 单例 | 实例字段与 |
| --- | --- | --- | --- | --- |
| 用户 B |  |  |  | static 字段 |
|  | 接收连接、 | http-nio-8080-exec-2 | 整个应用 |  |
| POST /api/orders |  |  |  | 位于堆中， |
|  | 发现可读事件 |  | 只有一个对象 | 被所有线程共享 |

被所有线程共享

http-nio-8080-exec-3

用户 C POST /api/orders

## 16.2.2 Spring 单例 Bean：所有线程共用一个对象

### 第 28 章会学到，Spring 容器管理的 Bean 默认是 单例（Singleton） 的：整个应用只创建一个 `OrderService` 对象、一个 `ProductController` 对象，所有请求共用它们。

### 把两个事实放在一起：100 个用户同时下单，就有 100 个线程在同一时刻调用同一个 `OrderService` 对象的 同一个方法。哪些数据会被这些线程共享？

| **数据位置** | **是否被多个线程共享** | **例子** |
| --- | --- | --- |
| 方法的局部变量、参数 | 否，每次调用各有一份 | `BigDecimal total =BigDecimal.ZERO;` |
| 单例 Bean 的实例字段 | 是 | `private Map<Long, Product>cache` |
| static 字段 | 是 | `private static int orderCount` |
| 局部变量引用的对象 | 默认否；一旦被放进共享的地方（字段、集合、缓存），就变成共享 | 把新建的 `List` 放进单例的缓存Map |
| ThreadLocal 中的值 | 每个线程一份（16.13 节） | 当前登录用户 |

### 第 7 章的 StaticStateLeakDemo 已经演示过 static 变量导致的“订单串号”。下面看一个更隐蔽的例子：没 有 static，只是单例对象的一个普通实例字段。

## 16.2.3 有状态单例的事故现场

### 某位同学为了“少传几个参数”，把计算订单金额时的中间结果放进了 Service 的字段里：

`StatefulSingletonDemo.java` **Java**

| `import` | `  java.math.BigDecimal; ` |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| `import` | `  java.util.Arrays; ` |  |  |  |  |  |
| `import` | `  java.util.List; ` |  |  |  |  |  |
| `public` | `class` `StatefulSingletonDemo` { |  |  |  |  |  |
| `public` | `static` `void` ` main(String[] args)  ` |  | `throws` | `  InterruptedException { ` |  |  |
|  | `OrderPriceService service = new` |  | `OrderPriceService` | ` ();    ` | ` //  ` | _相当于_`  Spring  `_中的单例_`  Bean ` |

 `List<List<BigDecimal>> carts = List.of(` `                 prices("100" `, `"200"`, ` "300"),        `` //  `_期望_`  600 `

`                 prices("1" `, `"2"`, ` "3"),              `` //  `_期望_`  6 ` `                 prices("10" `, `"20"`, ` "30"),           `` //  `_期望_`  60 `

`                 prices("1000" `, `"2000"`, ` "3000"));    `` //  `_期望_`  6000 `

```
        Thread[] workers = new Thread[carts.size()];
```

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 for (int i = 0; i \< carts.size(); i++) { List\<BigDecimal\> cart = carts.get(i);

 _// 模拟 Tomcat 的工作线程：每个线程处理一个“计算订单金额”的请求_ workers\[i\] = new Thread(() -\> {

 BigDecimal expected = cart.stream().reduce(BigDecimal.ZERO, BigDecimal::add); BigDecimal actual = service.calculate(cart);

 System.out.printf("%s：期望 %s，实际 %s%s%n", Thread.currentThread().getName(), expected, actual, expected.equals(actual) ? "" : " \<-- 错误"); }, "http-nio-8080-exec-" + (i + 1));

 workers\[i\].start(); }

 for (Thread worker : workers) { worker.join(); _// 等待所有请求处理完（16.3 节）_ }

 }

 static List\<BigDecimal\> prices(String... values) { return Arrays.stream(values).map(BigDecimal::new).toList(); }

}

class OrderPriceService { private BigDecimal total; _// 错误：用实例字段保存“本次计算”的中间结果_

 BigDecimal calculate(List\<BigDecimal\> prices) { total = BigDecimal.ZERO;

 for (BigDecimal price : prices) { total = total.add(price);

 pause(10); _// 模拟每件商品查询一次优惠信息_ }

 return total; }

 private static void pause(long millis) { try {

 Thread.sleep(millis); } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 } }

### main 方法用 4 个线程模拟 Tomcat 同时处理 4 个请求，线程名也仿照了 Tomcat 的命名； Thread 的用法在

### 16.3 节详细讲解。两次运行的结果（每次都不同）：

http-nio-8080-exec-3：期望 60，实际 4536 \<-- 错误 http-nio-8080-exec-2：期望 6，实际 4536 \<-- 错误

http-nio-8080-exec-1：期望 600，实际 4536 \<-- 错误 http-nio-8080-exec-4：期望 6000，实际 4536 \<-- 错误

http-nio-8080-exec-1：期望 600，实际 2535 \<-- 错误 http-nio-8080-exec-3：期望 60，实际 2535 \<-- 错误

http-nio-8080-exec-2：期望 6，实际 2535 \<-- 错误 http-nio-8080-exec-4：期望 6000，实际 2535 \<-- 错误

### 这两次运行中，4 个请求全部算错，而且算出了 同一个 错误金额（多运行几次，有时会出现两种不同的错误 金额，偶尔也有个别请求碰巧算对）。原因是 4 个线程操作的是同一个对象的同一个 total 字段：一个线程

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

刚把它清零，另一个线程正在往上累加，谁最后写入，谁的结果就覆盖了别人的。下面是两个线程交替执行的 一种可能时间线：

exec-1（100、200、300） 共享字段 total exec-2（1、2、3）

total = 0

| total = 0 + 100 = 100 | total = 0（把 exec-1 的进度清掉了） |
| --- | --- |
| total = 1 + 200 = 201 | total = 0（把 exec-1 的进度清掉了） |
| total = 1 + 200 = 201 | total = 0 + 1 = 1 |
| total = 1 + 200 = 201 | total = 201 + 2 = 203 |
|  | total = 201 + 2 = 203 |

两个线程交替修改同一个字段，结果互相污染

返回混合后的结果

返回同一个混合结果

在真实系统里，这意味着用户实付金额错误，而且 **没有任何异常和报错日志**。修复方法很简单：让中间结果 回到局部变量里，每个线程的栈中各有一份。

**Java**

`BigDecimal` `calculate(List<BigDecimal> prices) {` ` BigDecimal total = BigDecimal.ZERO;             `` //  `_局部变量：每次调用各有一份_

```
    for (BigDecimal price : prices) {        total = total.add(price);
    }
    return total;
}
```

**开发者思维** **单例 Bean 一定线程不安全吗？** 不一定。线程安全与否取决于 **有没有共享的可变状态**，而不是“是不是单例”。典型的 Spring Service 只有这样的字段： `private final ProductMapper productMapper;` ——引用在构造时注入、之后不再改 变， `ProductMapper` 本身也不保存请求数据。这样的 Bean 叫 **无状态（Stateless）** Bean，被 1000 个 线程同时调用也没有问题。

判断一个单例是否安全，看它的字段：没有可变字段，安全；字段只读，并且指向不可变对象或线程安 全的对象，安全；有会被请求修改的字段，就必须采用本章介绍的同步手段，或者干脆把状态挪到数据 库、Redis 中。16.15.2 节会总结无状态 Service 的设计规则。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

## 16.2.4 什么是线程安全

**线程安全（Thread Safety）** 的定义是：当多个线程访问一个类（对象或方法）时，无论操作系统怎样调 度、这些线程怎样交替执行，调用方都不需要做额外的同步，这个类始终表现出正确的行为。 判断一段代码是否线程安全，依次问三个问题：数据是否被多个线程 **共享**？共享的数据是否 **可变**？对它的读 写是否有 **同步保护**？对应地，实现线程安全也只有四条路，本章会逐一展开：

| **思路** | **做法** | **本章位置** |
| --- | --- | --- |
| 不共享 | 局部变量、参数传递、ThreadLocal | 16.2、16.13 |
| 不可变 | final 字段、String、record、BigDecimal 等不可变对象 | 16.6 |
| 加锁 | synchronized、ReentrantLock | 16.5、16.8 |
| 使用线程安全的组件 | 原子类、并发集合、线程池 | 16.7、16.10、16.11 |

### 这张表的顺序也是推荐的优先级：能不共享就不共享，能不可变就不可变，实在需要共享可变状态，再考虑加 锁或并发工具。前两种方式从根本上消除了问题，后两种是在“管理”问题。

### 16.3 创建线程与线程的生命周期 MUST KNOW

## 16.3.1 三种创建方式

### Java 中创建线程有三种基本方式：继承 Thread、实现 Runnable、实现 Callable。

**CreateThreadDemo.java** **Java**

import java.util.concurrent.Callable; import java.util.concurrent.FutureTask;

public class CreateThreadDemo { public static void main(String\[\] args) throws Exception {

 _// 方式一：继承 Thread，重写 run()_ Thread t1 = new StockSyncThread();

 _// 方式二：实现 Runnable（这里用 Lambda），交给 Thread 执行_ Runnable smsTask = () -\> System.out.println(

 Thread.currentThread().getName() + "：发送下单成功短信"); Thread t2 = new Thread(smsTask, "sms-sender");

 _// 方式三：实现 Callable，有返回值、可以抛出受检异常，用 FutureTask 包装_ Callable\<Integer\> stockQuery = () -\> {

 Thread.sleep(100); _// 模拟查询库存耗时 100 ms_ return 42;

 }; FutureTask\<Integer\> future = new FutureTask\<\>(stockQuery);

 Thread t3 = new Thread(future, "stock-query");

 t1.start(); t2.start();

 t3.start(); System.out.println("main：三个线程已启动，main 继续往下执行");

 System.out.println("main：库存查询结果 = " + future.get()); _// get() 阻塞到结果就绪_ t1.join();

 t2.join();

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 _// start() 与 run() 的区别_ Thread t4 = new Thread(() -\> System.out.println(

 "run() 方法体在 " + Thread.currentThread().getName() + " 中执行"), "worker-4"); t4.run(); _// 普通方法调用：仍在 main 线程中执行_ t4.start(); _// 真正启动新线程_

 t4.join(); try {

 t4.start(); _// 同一个 Thread 对象不能 start 两次_ } catch (IllegalThreadStateException e) {

 System.out.println("第二次 start()：" + e); }

 } }

class StockSyncThread extends Thread { StockSyncThread() {

 super("stock-sync"); _// 给线程起一个有意义的名字_ }

 @Override public void run() {

 System.out.println(getName() + "：把库存同步到搜索引擎"); }

}

### 运行结果（前三行的顺序每次可能不同）：

main：三个线程已启动，main 继续往下执行 sms-sender：发送下单成功短信

stock-sync：把库存同步到搜索引擎 main：库存查询结果 = 42

run() 方法体在 main 中执行 run() 方法体在 worker-4 中执行

第二次 start()：java.lang.IllegalThreadStateException

### 逐一分析：

- **继承 Thread**：最直观，但占用了唯一的继承机会，而且把“要做的事”和“执行它的线程”绑在了一 起。
- **实现 Runnable**：只描述“要做的事”，交给 Thread 或线程池（16.11 节）执行，任务与线程解耦。这 是最常用的写法，配合 Lambda 非常简洁。
- **实现 Callable**： call() 有返回值，并且可以抛出受检异常。 FutureTask 既是 Runnable（可以交给

### Thread），又是 Future（可以 get() 取结果）， get() 会阻塞到结果就绪。

### 常用方法： join() 等待目标线程结束； Thread.sleep(ms) 暂停当前线程；构造器第二个参数或 setName() 为线程命名； setDaemon(true) 必须在 start() 之前调用。

### 最佳实践 永远给线程起一个有意义的名字

Thread-0 、 pool-3-thread-7 这样的默认名字在日志和线程转储中毫无信息量。线上排查时，看到 sms-sender 、 order-pool-3 就能立刻知道这个线程属于哪块业务。16.11 节会用 ThreadFactory 为线 程池中的线程统一命名。另外，业务代码中几乎不应该直接 new Thread() ：每来一个请求就新建线程， 线程数量失去控制，应当把任务交给线程池。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### 16.3.2 start() 与 run() 的区别

输出的最后三行揭示了一个初学者高频错误：

- `start()` 请求 JVM 创建一个新的操作系统线程，新线程准备就绪后由 JVM 调用 `run()` ； `start()` 本身

会立即返回，不等待 `run()` 执行。

- `run()` 只是一个普通方法。直接调用它，方法体就在 **当前线程** 中同步执行，根本没有新线程，所以打印 出来的是 `main` 。
- 一个 Thread 对象只能 `start()` 一次，线程结束后再次调用会抛出 `IllegalThreadStateException` 。需要 再执行一次，就创建新的 Thread，或者使用线程池。

**常见错误** **调用 run() 以为启动了线程**

错误写法： `new Thread(() -> sendSms(order)).run();`

后果：代码能正常运行、短信也能发出去，但它在当前请求线程中同步执行。短信接口慢 2 秒，下单接 口就慢 2 秒，你却以为它是“异步”的。

正确写法：调用 `start()` ；在实际项目中，把任务提交给线程池 `notifyPool.execute(() ->`

`sendSms(order))` ，或者使用第 57 章的 `@Async` 。

**重要说明** **InterruptedException 应该怎么处理**

**中断（Interrupt）** 是 Java 中“请求一个线程停下来”的协作机制： `t.interrupt()` 给线程 t 设置中断 标记；t 如果正阻塞在 `sleep` 、 `wait` 、 `join` 、 `BlockingQueue.take` 等方法中，会立即抛出 `InterruptedException` 并清除标记。处理原则：要么继续向上抛出；要么在 catch 中调用 `Thread.currentThread().interrupt()` 恢复标记。**不要用空 catch 吞掉它**，16.11 节的 `shutdownNow()` 正是靠中断停止任务的。

### 16.3.3 线程的六种状态

`Thread.getState()` 返回线程当前的状态， `java.lang.Thread.State` 枚举一共定义了 6 种：

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### new

### NEW

### start

### RUNNABLE

### 等锁拿到锁 时间到 wait 或 join 被唤醒 sleep 执行结束

### BLOCKED WAITING TIMED\_WAITING TERMINATED

### 图中的箭头只标出了最典型的触发方式，完整的触发条件见下面的表格。

### 下面的程序让线程依次进入每一种状态：

| **ThreadStateDemo.java** |  |  | **Java** |
| --- | --- | --- | --- |
| public class ThreadStateDemo { |  |  |  |
| public static void main(String\[\] args)  | throws |  InterruptedException { |  |

 Thread sleeper = new Thread(() -\> sleepQuietly(300), "sleeper"); System.out.println("1. 刚创建：" + sleeper.getState()); sleeper.start();

 Thread.sleep(50); System.out.println("2. 正在 sleep(300)：" + sleeper.getState());

 Thread busy = new Thread(() -\> { long end = System.nanoTime() + 300\_000\_000L; while (System.nanoTime() \< end) { } _// 空转 300 ms，一直占用 CPU_ }, "busy");

 busy.start(); Thread.sleep(50);

 System.out.println("3. 正在计算：" + busy.getState());

 Thread waiter = new Thread(() -\> { synchronized (LOCK) {

 try { LOCK.wait(); _// 无限期等待，直到被 notify_ } catch (InterruptedException e) { Thread.currentThread().interrupt(); }

 } }, "waiter");

 waiter.start(); Thread.sleep(50);

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 System.out.println("4. 正在 wait()：" + waiter.getState());

 synchronized (LOCK) { _// main 线程先拿到锁_ Thread blocked = new Thread(() -\> {

 synchronized (LOCK) { } _// 拿不到锁，只能等_ }, "blocked");

 blocked.start(); Thread.sleep(50);

 System.out.println("5. 等待进入 synchronized：" + blocked.getState()); LOCK.notifyAll(); _// 唤醒 waiter，退出代码块时释放锁_ }

 sleeper.join(); busy.join();

 waiter.join(); System.out.println("6. 执行完毕：" + sleeper.getState()); }

 private static void sleepQuietly(long millis) { try {

 Thread.sleep(millis); } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 } }

### 运行结果：

1. 刚创建：NEW
2. 正在 sleep(300)：TIMED\_WAITING
3. 正在计算：RUNNABLE
4. 正在 wait()：WAITING
5. 等待进入 synchronized：BLOCKED
6. 执行完毕：TERMINATED

### main 线程每次 sleep(50) ，是为了给目标线程一点时间进入预期的状态再去观察。 synchronized 和 wait() 在 16.5 节讲解，这里先认识状态本身：

| **状态** | **含义** | **常见原因** |
| --- | --- | --- |
| NEW | 已创建，还没有调用 start() | new Thread(...) |
| RUNNABLE | 可运行：正在 CPU 上执行，或者在等待操作系统分配 CPU | 执行计算、等待网络数据（见下方说明） |
| BLOCKED | 等待获取 synchronized 监视器锁 | 锁被别的线程持有 |
| WAITING | 无限期等待另一个线程的特定动作 | wait() 、 join() 、 LockSupport.park() |
| TIMED\_WAITING | 有时限的等待 | sleep(ms) 、 wait(ms) 、 join(ms) 、带超时的tryLock |
| TERMINATED | 已结束 | run() 正常返回或抛出未捕获异常 |

### 有一个细节：被 notify() 唤醒的线程需要重新获得锁才能从 wait() 返回，如果此时锁仍被别人持有，它会

### 先进入 BLOCKED，拿到锁后才回到 RUNNABLE。状态图为了简洁省略了这一步。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### 深入原理 RUNNABLE 不等于“正在使用 CPU” ADVANCED

### Java 的 RUNNABLE 把操作系统层面的“就绪”和“运行中”合并成了一个状态。更容易误解的是：线

### 程阻塞在 Socket 读写这类本地 I/O 调用 上时，在 Java 看来它仍然是 RUNNABLE，因为它正在执行 一个本地方法，JVM 并不知道操作系统让它睡着了。

这对排查问题很重要：在线程转储中看到 200 个 Tomcat 线程都是 RUNNABLE，并不说明 CPU 很忙。 如果它们的栈顶都是 SocketDispatcher.read0 或 Net.poll 这类本地方法，往下几行是 NioSocketImpl.read （Socket 读数据），真实情况是全部卡在等待网络数据——通常是某个下游服务 变慢了。真正消耗 CPU 的线程，要结合 top -H 找出线程号，再到 jstack 中对照（第 59 章）。

### 16.4 竞态条件：count++ 为什么会出错 MUST KNOW

## 16.4.1 演示：浏览量统计丢失

### MiniMall 想统计商品详情页的浏览量（Page View，PV），最直接的写法是在一个单例对象里放一个计数

### 器，每次请求加 1。下面用 4 个线程各加 10 万次：

**RaceConditionDemo.java** **Java**

public class RaceConditionDemo { static final int THREADS = 4;

 static final int TIMES = 100\_000;

 public static void main(String\[\] args) throws InterruptedException { for (int round = 1; round \<= 3; round++) {

 PageViewCounter counter = new PageViewCounter(); Thread\[\] threads = new Thread\[THREADS\];

 for (int i = 0; i \< THREADS; i++) { threads\[i\] = new Thread(() -\> {

 for (int j = 0; j \< TIMES; j++) { counter.increment(); _// 每次浏览商品详情页，计数加 1_ }

 }); threads\[i\].start();

 } for (Thread t : threads) {

 t.join(); }

 System.out.printf("第 %d 次：期望 %d，实际 %d，丢失 %d 次%n", round, THREADS \* TIMES, counter.get(), THREADS \* TIMES - counter.get()); }

 } }

class PageViewCounter { private int count;

 void increment() { count++; _// 看起来只有一步，实际是三步_ }

 int get() { return count;

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础 }

```
}
```

运行两次的结果（结果每次都不同）：

第`  1  `次：期望`  400000 `，实际`  134215 `，丢失`  265785  `次 第`  2  `次：期望`  400000 `，实际`  324152 `，丢失`  75848  `次

第`  3  `次：期望`  400000 `，实际`  400000 `，丢失`  0  `次

第`  1  `次：期望`  400000 `，实际`  134189 `，丢失`  265811  `次 第`  2  `次：期望`  400000 `，实际`  193715 `，丢失`  206285  `次

第`  3  `次：期望`  400000 `，实际`  295546 `，丢失`  104454  `次

最多时丢失了六成以上的计数。更值得注意的是第一次运行的第 3 轮 **完全正确**——并发 Bug 最危险之处就 在于它不是每次都出错：JIT 优化、线程启动的先后都会影响时序，某一轮恰好没有交替执行，结果就碰巧对 了。

### 16.4.2 count++ 拆开看：读-改-写

第 4 章用 `javap` 看过局部变量自增的字节码。这次对 `PageViewCounter` 执行 `javap -c PageViewCounter` ， 看看对 **字段** 自增时发生了什么：

```
  void increment();    Code:
       0: aload_0       1: dup
       2: getfield      #7                  // Field count:I       5: iconst_1
       6: iadd
       7: putfield      #7                  // Field count:I
      10: return
```

一行 `count++` 变成了三个核心步骤： `getfield` 从堆中的对象读取 count 的当前值， `iconst_1` 加 `iadd` 在 线程自己的操作数栈上算出“当前值 + 1”， `putfield` 把结果写回对象。这三步之间，其他线程随时可能插 进来：

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

线程 1 count（堆中，当前为 5） 线程 2

getfield：读到 5

getfield：读到 5

iadd：5 + 1 = 6

iadd：5 + 1 = 6

putfield：写入 6

putfield：写入 6

自增了两次，count 只增加了 1，丢失一次更新

这种“结果取决于多个线程执行时序”的情况，叫 **竞态条件（Race Condition）**。访问共享资源、同一时刻 只允许一个线程执行的那段代码，叫 **临界区（Critical Section）**。一个操作要么完整执行、要么完全不执 行，中途不会被其他线程看到“半成品”，叫 **原子性（Atomicity）**。 `count++` 不是原子操作，这就是计数 丢失的根本原因。

### 16.4.3 竞态条件的两种典型形态

后端代码中的竞态条件，几乎都属于下面两种形态之一：

1. **读-改-写（Read-Modify-Write）**：先读出旧值，基于旧值算出新值，再写回去。例如 `count++` 、 `balance = balance - amount` 、 `map.put(key, map.get(key) + 1)` 。
2. **先检查后执行（Check-Then-Act）**：先判断一个条件，再根据判断结果行动，但行动时条件可能已经不

成立了。例如 `if (stock > 0) { stock--; }` 、 `if (!map.containsKey(key)) { map.put(key, value);` } 、延迟初始化 `if (instance == null) { instance = new Xxx(); }` ，以及“先查询用户名是否存在，再 插入新用户”。

第二种形态更隐蔽，因为每一步单独看都没问题。库存超卖就是它的典型后果：两个线程同时看到“还剩 1 件”，都扣减成功（16.15.3、16.17 节会完整复现）。“先查用户名再插入”跨越了 Java 与数据库，多台服 务器之间仍可能重复，最终要靠数据库的唯一索引兜底（第 19、23 章）。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

**开发者思维** **为什么本地测试从来没出过这个问题？**

因为开发环境的时序太“友好”：只有你一个人在点页面，请求从不重叠；单元测试的循环次数很少，

第一个线程跑完了第二个还没启动。上线后几百个请求真正同时到达，问题才暴露，而且往往只是“数 据偶尔对不上”。所以不能指望靠测试“碰”出并发 Bug：写代码时就分析共享状态，评审时重点检查 单例和 static 字段，对关键逻辑用较大的线程数和循环次数做压力测试。

**调试训练** **商品浏览量统计总是偏少**

**现象（Symptom）**：运营发现，后台统计的商品浏览量明显少于 Nginx 访问日志中的请求数，促销期 间差距更大；系统没有任何异常日志。

**错误信息（Error Message）**：没有报错。用多线程测试复现时，得到如下数据：

第`  1  `次：期望`  400000 `，实际`  134215 `，丢失`  265785  `次

**可能原因（Possible Causes）**：1. 统计代码有遗漏分支（例如异常时没有计数）；2. 计数器被多个线 程并发修改，发生丢失更新；3. 部署了多个实例，每个实例各计各的，汇总时只取了其中一台。 **排查过程（Investigation）**：1. 差距与并发量正相关：凌晨几乎一致，大促时差距巨大，这是并发问题 的典型特征；2. 计数代码位于单例 Bean 中，字段是普通的 `int count` ，写法是 `count++` ；3. 用 RaceConditionDemo 复现成功；4. 确认只部署了一个实例，排除原因 3。

**根本原因（Root Cause）**： `count++` 由“读取、加 1、写回”三步组成，不是原子操作。多个请求线程

交替执行时，后写入的结果覆盖了先写入的结果。

**修复（Fix）**：

**Java**

`private` `final` `LongAdder pageViews = new` ` LongAdder();    `` //  `_高并发计数首选，见_`  16.7  `_节_

```
void increment() {
    pageViews.increment();
}
```

**预防（Prevention）**：单例 Bean 中的可变字段必须在代码评审中重点检查；计数类需求优先使用 `AtomicLong` 或 `LongAdder` ；如果部署了多个实例，需要全局一致的计数，就使用 Redis 的 `INCR` （第 44 章）。

### 16.5 synchronized：最常用的锁 MUST KNOW

### 16.5.1 监视器锁是什么

Java 中 **每个对象** 都关联着一个 **监视器（Monitor）**，可以理解为一把只能被一个线程持有的锁。 `synchronized` 在进入代码块前获取指定对象的监视器锁，退出时释放它，提供三个保证：**互斥**，其他想获取 这把锁的线程进入 BLOCKED 状态排队；**自动释放**，正常结束或抛出异常都会释放锁；**可见性**，释放锁之前 的修改对之后获得同一把锁的线程可见（16.6 节）。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### 通俗理解 只有一把钥匙的试衣间

### 试衣间门口挂着一把钥匙，拿到钥匙的人才能进去，其他人在门口排队。试衣间是临界区，钥匙是监视

### 器锁，排队的人是 BLOCKED 状态的线程；不管里面的人是换好衣服出来，还是接了电话急忙跑出来 （抛出异常），钥匙都会被挂回去。

### 回到技术：关键在于 大家要抢同一把钥匙。如果每人手里各有一把，门锁就形同虚设——这就是 16.5.3 节“锁对象选错”的问题。

## 16.5.2 三种写法与修复计数器

| **写法** | **锁住的对象** | **示例** |
| --- | --- | --- |
| 同步实例方法 | 当前对象 this | synchronized void increment() { ... } |
| 同步静态方法 | 类的 Class 对象，例如 PageViewCounter.class | static synchronized long nextId() { ... } |
| 同步代码块 | 括号中指定的对象 | synchronized (lock) { ... } |

### 用同步代码块修复浏览量计数器。 main 方法与 RaceConditionDemo 完全相同，只是把 new

### PageViewCounter() 换成了 new SafePageViewCounter() ，并在最后增加了 3 行可重入演示：

**SynchronizedDemo.java（节选）** **Java**

 _// ……前面的循环与 RaceConditionDemo 相同_ SafePageViewCounter c = new SafePageViewCounter();

 c.incrementTwice(); _// 演示可重入_ System.out.println("可重入：持有锁时再次进入同一把锁，count = " + c.get()); }

}

class SafePageViewCounter { private final Object lock = new Object(); _// 专门用作锁的私有对象_ private int count;

 void increment() { synchronized (lock) { _// 同一时刻只有一个线程能进入_ count++;

 } }

 int get() { synchronized (lock) { _// 读也加同一把锁，保证读到最新值_ return count;

 } }

 void incrementTwice() { synchronized (lock) { _// 第一次获得 lock_ increment(); _// 内部再次获得 lock：可重入_ increment();

 } }

}

### 运行结果：

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础 第`  1  `次：期望`  400000 `，实际`  400000 `，丢失`  0  `次

第`  2  `次：期望`  400000 `，实际`  400000 `，丢失`  0  `次 第`  3  `次：期望`  400000 `，实际`  400000 `，丢失`  0  `次

可重入：持有锁时再次进入同一把锁，`count = 2`

三个设计要点：

1. **锁对象是** `private final` **的 Object**：外部代码拿不到它，不会意外地在它上面加锁； `final` 保证它不会 被换成别的对象。
2. **读操作也加了同一把锁**： `get()` 不加锁时，读线程不一定能看到最新写入（16.6 节）。规则是：**同一份** **共享数据，所有读写都由同一把锁保护**。
3. `incrementTwice()` **持有锁时调用** `increment()` **，再次获取同一把锁**，程序没有卡住，这就是可重入。

### 16.5.3 锁对象的选择

synchronized 只在 **多个线程竞争同一个锁对象** 时才起作用。选错锁对象，代码看起来加了锁，实际上没有 任何保护。

**常见错误** **三种“假装加了锁”的写法** 错误写法：

**Java**

` //  `_错误_`  1 `_：每次调用都创建一把新锁，每个线程各锁各的_ `void` `increment() {`

```
    synchronized (new Object()) {        count++;
    }}
```

` //  `_错误_`  2 `_：锁住一个会被重新赋值的字段_ `private` `Integer total = 0`;

`void` `add() {` ` synchronized (total) {          `` // total++  `_之后，_` total  `_指向了另一个_`  Integer  `_对象_ `         total++; `

```
    }}
```

` //  `_错误_`  3 `_：锁住字符串字面量_ `void` `refresh() {`

 `synchronized` (` "CACHE_LOCK") {   `` //  `_字面量在常量池中共享，整个_`  JVM  `_的同名字面量都是同一把锁_ `         reloadCache(); `

```
    }}
```

后果：错误 1 完全没有互斥；错误 2 的 `total++` 是“拆箱、加 1、装箱成新对象”，线程很快就锁在不 同对象上了，而 -128～127 的 Integer 被缓存共享（第 6 章），还会与无关代码争抢同一把锁；错误 3 可能与第三方库中同名的字面量互相阻塞。

正确写法：用 `private final Object lock = new Object();` 专门作锁；保护 static 数据用 `private` `static final Object LOCK` 或同步静态方法。注意 **同步实例方法锁的是 this**，两个对象就是两把锁，保 护不了共享的 static 字段（练习 16-7）。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### 16.5.4 可重入：同一个线程可以重复获得同一把锁

**可重入（Reentrant）** 指线程持有某把锁时，可以再次获取它而不会被自己阻塞。JVM 为每个监视器记录 “持有者线程”和“重入次数”，每进入一次加 1、退出一次减 1，减到 0 才真正释放。否则，同步方法调用 同一对象的另一个同步方法、子类同步方法调用 `super` 的同步方法、递归调用同步方法，都会把自己锁死。 ReentrantLock（16.8 节）名字中的 Reentrant 就是这个意思。

### 16.5.5 锁粒度：锁住的范围越小越好

**锁粒度（Lock Granularity）** 指一把锁保护的代码和数据范围。反例：为了“防止并发问题”，把整个下单 方法声明为 synchronized。

**Java**

` //  `_粗粒度：整个下单流程串行执行，_` 200  `_个请求线程排成一队_ `public` `synchronized` `OrderResponse` `placeOrder(Long userId, CreateOrderRequest request) {` `     checkUser(userId);                                 `` //  `_查询用户（数据库）_

 ` List<Product> products = loadProducts(request);    `` //  `_查询商品（数据库）_ `     deductStock(products, request);                    `` //  `_真正需要互斥的只有这一步_

 ` Order order = saveOrder(userId, request);          `` //  `_写订单表_ `     sendSms(order);                                    `` //  `_调用短信服务，可能耗时数百毫秒_ `return toResponse(order);`

```
}
```

一次下单 300 毫秒，这个方法每秒最多处理 3 单，其余请求线程全部 BLOCKED。缩小临界区之后：

**Java**

`public` `OrderResponse` `placeOrder(Long userId, CreateOrderRequest request) {` `     checkUser(userId);                                 `` //  `_不涉及共享状态，不需要锁_

 `List<Product> products = loadProducts(request);` ` synchronized (stockLock) {                         `` //  `_只锁住修改共享库存的那一小段_ `         deductStock(products, request); `

```
    }
    Order order = saveOrder(userId, request);
```

`     sendSms(order);                                    `` //  `_耗时的远程调用放在锁外_ `return toResponse(order);`

```
}
```

**最佳实践** **缩小临界区的三条原则**

1. **锁内只做必须原子执行的操作**，查询、计算、组装数据放在锁外。
2. **持有锁时不做 I/O**：不调用远程接口、不查数据库、不发消息，对方一变慢，所有等锁的线程都被拖 住。
3. **不能为了缩小范围拆散原子操作**：“检查库存”和“扣减库存”必须在同一个临界区里。 说明：这里的内存锁只为讲解锁粒度。真实的 MiniMall 中库存在数据库里，要用条件更新扣减（第 23 章）；16.17 节会解释为什么多台服务器时 JVM 锁保护不了库存。

### 16.5.6 线程协作：wait 与 notify SHOULD KNOW

有时线程还需要 **协作**：消费者发现队列为空，要等生产者放入数据后再继续。Object 类为此提供了 `wait()` 、 `notify()` 、 `notifyAll()` （第 7 章提到过）：

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

**Java**

_// 消费者_ synchronized (lock) {

 while (queue.isEmpty()) { _// 必须用 while 循环重新检查条件_ lock.wait(); _// 释放 lock 并进入 WAITING，被唤醒后重新竞争 lock_ }

 task = queue.poll(); }

_// 生产者_ synchronized (lock) {

 queue.offer(task); lock.notifyAll(); _// 唤醒所有在 lock 上等待的线程_ }

### 规则：必须在持有该对象锁时调用，否则抛出 IllegalMonitorStateException ； wait() 会 释放锁， sleep() 不会；必须在 while 循环中等待，因为线程可能被 虚假唤醒（Spurious Wakeup），或醒来时条 件已被别人改变。

| **对比项** | **Thread.sleep(ms)** | **obj.wait()** |
| --- | --- | --- |
| 所属 | Thread 的静态方法 | Object 的实例方法 |
| 是否需要持有锁 | 不需要 | 必须持有 obj 的锁 |
| 是否释放锁 | 不释放（抱着锁睡觉） | 释放 |
| 如何结束等待 | 时间到、被中断 | 被 notify/notifyAll、超时、被中断 |

### 业务开发中很少直接写 wait/notify，优先使用更高层的 BlockingQueue（16.10 节）、 CountDownLatch、Semaphore 和 Lock 的 Condition，但你需要读懂它。

| **深入原理** **synchronized 的底层实现**  |  |  | **ADVANCED** |
| --- | --- | --- | --- |
| 对 SafePageViewCounter 执行  | javap -c |  | ，可以看到同步代码块被编译成了一对 monitorenter / |
| monitorexit 指令： |  |  |  |

 void increment(); Code:

 0: aload\_0

 1: getfield #7 // Field lock:Ljava/lang/Object;

 4: dup 5: astore\_1

 6: monitorenter 7: aload\_0

 8: dup 9: getfield #13 // Field count:I 12: iconst\_1

 13: iadd 14: putfield #13 // Field count:I 17: aload\_1

 18: monitorexit 19: goto 27

 22: astore\_2 23: aload\_1

 24: monitorexit 25: aload\_2

 26: athrow

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 27: return Exception table:

 from to target type 7 19 22 any

 22 25 22 any

### 注意有 两个 monitorexit （每行开头的数字是指令的偏移量）：偏移量 18 处的是正常路径；偏移量 24

处的位于异常处理路径——异常表规定，偏移量 7～19 之间的指令抛出任何异常（ any ），都跳到偏移 量 22，先释放锁再把异常重新抛出。这就是“抛出异常也会释放锁”的实现原理。同步方法则不生成这 两条指令，而是在方法的访问标志上加 ACC\_SYNCHRONIZED ，由 JVM 在调用和返回时自动加锁、解锁。 锁的状态记录在对象头的 **Mark Word** 中：没有竞争时，用一次 CAS（16.7 节）在对象头上做标记， 常称为“轻量级锁”；出现竞争后锁 **膨胀（Inflate）** 为“重量级锁”，关联一个 ObjectMonitor，抢 不到锁的线程在其等待队列中挂起，不再消耗 CPU。早期的“偏向锁”优化从 JDK 15 起默认关闭并被 标记为废弃，后续版本已移除，不必深究。

### 16.6 可见性、volatile 与 Java 内存模型 SHOULD KNOW

## 16.6.1 一个永远停不下来的线程

### 原子性不是并发的唯一问题。下面的程序中，main 线程在 1 秒后把标志改为 false，通知两个工作线程停

### 止，它们唯一的区别是标志变量有没有 volatile：

**VisibilityDemo.java** **Java**

public class VisibilityDemo { private static boolean plainRunning = true; _// 普通变量_

 private static volatile boolean volatileRunning = true; _// volatile 变量_

 public static void main(String\[\] args) throws InterruptedException { Thread plain = new Thread(() -\> {

 long loops = 0; while (plainRunning) {

 loops++; }

 System.out.println("plain-worker 退出，循环 " + loops + " 次"); }, "plain-worker");

 Thread vol = new Thread(() -\> { long loops = 0;

 while (volatileRunning) { loops++;

 } System.out.println("volatile-worker 退出，循环 " + loops + " 次");

 }, "volatile-worker");

 plain.start(); vol.start();

 Thread.sleep(1000); _// 让两个线程先跑 1 秒_

 plainRunning = false; _// 通知两个线程停下来_ volatileRunning = false;

 System.out.println("main：已把两个标志都改为 false");

 plain.join(2000); _// 最多再等 2 秒_

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础 `         vol.join(2000); `

`         System.out.println("2  `秒后`  plain-worker  `还在运行吗？"`  + plain.isAlive()); ` `         System.out.println("2  `秒后`  volatile-worker  `还在运行吗？"`  + vol.isAlive()); `

`         System.exit(0);                                     `` //  `_强制结束仍在空转的线程_ }

```
}
```

运行结果（连续运行 3 次，结论相同，循环次数每次不同）：

`main`：已把两个标志都改为`  false ` ` volatile-worker  `退出，循环`  1864154359  `次

` 2  `秒后`  plain-worker  `还在运行吗？`true` ` 2  `秒后`  volatile-worker  `还在运行吗？`false`

volatile 版本立刻退出；普通版本 2 秒后仍在空转，不调用 `System.exit(0)` 就会永远运行下去。main 明明 已经把 `plainRunning` 改成了 false，worker 为什么“看不见”？

因为对于普通变量，Java 不保证一个线程的写入 **何时** 能被另一个线程看到。JIT 发现循环体内没有代码修改 `plainRunning` ，于是做了一个完全合法的优化：只在循环前读一次，循环变成了 `while (true)` 。此外，CPU 各核心的缓存也可能让写入暂时停留。这就是 **可见性（Visibility）** 问题。

### 16.6.2 Java 内存模型

**Java 内存模型（Java Memory Model，JMM）** 是 Java 语言规范的一部分，规定了一个线程对共享变量 的写入在什么条件下 **保证** 能被其他线程读到。它常被简化成下面的抽象模型：每个线程有自己的“工作内 存”（对应 CPU 缓存、寄存器和编译器优化），共享变量存放在“主内存”中：

**线程 A 的工作内存** 写回 读取 **线程 B 的工作内存**

**主内存**

running = false（已修改，何时写回不 running = true（旧副本，可能一直不

共享变量 running 确定） 刷新）

并发程序要正确，需要同时满足三个性质：

- **原子性**：操作不可分割，16.4 节的 `count++` 不满足。
- **可见性**：一个线程的修改能及时被其他线程看到，16.6.1 节的普通变量不满足。
- **有序性**：为了提高性能，编译器和 CPU 可能在不改变单线程执行结果的前提下调整指令顺序，这叫 **指令** **重排序（Instruction Reordering）**。单线程看不出差别，多线程下其他线程可能观察到“乱序”的中间 状态。

synchronized 同时保证了临界区的这三个性质，所以 16.5 节的计数器既不丢失、也能读到最新值。

### 16.6.3 volatile 的两个保证与一个不保证

被 `volatile` 修饰的变量有两个保证：

1. **可见性**：对 volatile 变量的写入，对之后读取这个变量的其他线程立即可见。可以理解为写入时刷新到主 内存、读取时从主内存获取，JIT 也不会再把读取挪到循环外。
2. **禁止特定的重排序**：volatile 写之前的普通读写，不会被重排到 volatile 写之后；volatile 读之后的普通 读写，不会被重排到 volatile 读之前。因此，“先准备好数据，再写 volatile 标志”这种模式是安全的： 读线程看到标志变了，就一定能看到标志之前写入的数据。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

一个 **不保证**：volatile **不保证复合操作的原子性**。 `volatile int count; count++` 仍然是“读-改-写”三步， 仍然会丢失更新（练习 16-13 会用真实数据验证）。

| **对比项** | **volatile** | **synchronized** | **原子类（16.7 节）** |
| --- | --- | --- | --- |
| 原子性 | 只保证单次读、单次写 | 保证整个临界区 | 保证单个变量的复合操作 |
| 可见性 | 保证 | 保证 | 保证 |
| 有序性 | 保证（禁止相关重排序） | 保证 | 保证 |
| 会不会阻塞线程 | 不会 | 会 | 不会（失败时自旋重试） |
| 典型场景 | 状态标志、发布不可变对象的引用 | 多个变量或多步操作的组合 | 计数器、序列号、条件更新 |

volatile 适合的模式是：**一个线程写、其他线程读，新值不依赖旧值**。例如停止标志 `volatile boolean` `running` ；又如配置热更新：后台线程构造好新的不可变配置对象，再赋值给 `volatile Config current` ，请 求线程总能读到完整的新配置。

**常见错误** **用 volatile 修饰计数器**

错误写法： `private volatile int orderCount; ... orderCount++;`

后果：开发者以为“volatile 保证了线程安全”，实际上只解决了可见性， `++` 依旧不是原子操作，计数

照样丢失。

正确写法：计数器用 `AtomicInteger` 、 `AtomicLong` 或 `LongAdder` ；涉及多个变量的一致性修改，用 synchronized 或 Lock。

### 16.6.4 happens-before 规则

开发者不必关心 CPU 缓存的细节，只需掌握 JMM 的 **happens-before（先行发生）** 规则：如果操作 A happens-before 操作 B，那么 A 的结果对 B 可见，且 A 排在 B 之前。最常用的规则有：

1. **程序顺序规则**：同一个线程中，前面的操作 happens-before 后面的操作。
2. **监视器锁规则**：对一把锁的解锁 happens-before 之后对同一把锁的加锁。这是 16.5 节“读也要加同一

把锁”的理论依据。

3. **volatile 变量规则**：对一个 volatile 变量的写 happens-before 之后对它的读。
4. **线程启动规则**：调用 `t.start()` 之前的操作 happens-before 线程 t 中的任何操作。所以 main 线程在

`start()` 之前准备好的数据，新线程一定能看到。

5. **线程终止规则**：线程 t 中的所有操作 happens-before 其他线程从 `t.join()` 返回。所以本章的示例在 `join()` 之后读取计数结果是安全的。
6. **传递性**：A happens-before B、B happens-before C，则 A happens-before C。

还有一条与第 7 章相关的保证：**final 字段语义**。构造器执行完毕后，其他线程即使没有同步，也能看到 final

| 字段被正确赋值后的值（前提是构造过程中没有泄露  |  | `this` | ）。这是 String、record、BigDecimal 等不可变 |
| --- | --- | --- | --- |
| 对象可以在线程间随意共享的底层原因。 |  |  |  |
| **深入原理** **双重检查锁定为什么需要 volatile**  |  | **ADVANCED** |  |

懒加载单例的“双重检查锁定（Double-Checked Locking，DCL）”写法如下，第 56 章会完整讨论单 例模式：

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

**Java**

class ConfigHolder { private static volatile ConfigHolder instance; _// 去掉 volatile 就有隐患_

 static ConfigHolder getInstance() { if (instance == null) { _// 第一次检查：已初始化就不加锁_ synchronized (ConfigHolder.class) {

 if (instance == null) { _// 第二次检查：防止重复创建_ instance = new ConfigHolder();

 } }

 } return instance;

 } }

### instance = new ConfigHolder() 在底层大致分为三步：分配内存、执行构造器初始化字段、把内存地

### 址赋给 instance。没有 volatile 时，后两步可能被重排序：instance 先指向了一块 还没初始化完 的内 存。此时另一个线程执行第一次检查，发现 instance 不为 null，直接返回并使用了一个“半成品”对 象。volatile 禁止了这种重排序，配合锁才构成正确的写法。

### 16.7 原子类与 CAS MUST KNOW

### synchronized 能解决计数问题，但为了一次小小的加 1 就让线程排队、阻塞、唤醒，代价有点大。 java.util.concurrent.atomic 包提供了一组 原子类（Atomic Classes），不加锁也能保证单个变量复合操 作的原子性。

## 16.7.1 AtomicInteger：不加锁的线程安全计数

**AtomicDemo.java** **Java**

import java.util.concurrent.atomic.AtomicInteger; import java.util.concurrent.atomic.AtomicLong;

import java.util.concurrent.atomic.LongAdder;

public class AtomicDemo { public static void main(String\[\] args) {

 _// 1. 用 AtomicInteger 修复浏览量计数器_ AtomicInteger pageViews = new AtomicInteger();

 runConcurrently(4, 100\_000, pageViews::incrementAndGet); System.out.println("AtomicInteger 计数：期望 400000，实际 " + pageViews.get());

 _// 2. 常用方法_ AtomicInteger stock = new AtomicInteger(10);

 System.out.println("getAndAdd(-3) 返回 " + stock.getAndAdd(-3) + "，当前 " + stock.get());

 System.out.println("compareAndSet(7, 6) = " + stock.compareAndSet(7, 6) + "，当前 " + stock.get());

 System.out.println("compareAndSet(7, 5) = " + stock.compareAndSet(7, 5) + "，当前 " + stock.get());

 System.out.println("updateAndGet(x -\> x \* 2) = " + stock.updateAndGet(x -\> x \* 2));

 _// 3. 激烈竞争下的计数：16 个线程，每个线程加 200 万次_ for (int round = 1; round \<= 2; round++) {

| Java 后端开发完整自学教材 · 第一卷（下） |  |  | 第 16 章 Java 并发编程基础 |
| --- | --- | --- | --- |
| AtomicLong atomic =  | new |  | AtomicLong(); |
| LongAdder adder = new |  |  | LongAdder(); |

 long t1 = timeMillis( () -\> runConcurrently(16, 2\_000\_000, atomic::incrementAndGet)); long t2 = timeMillis(

 () -\> runConcurrently(16, 2\_000\_000, adder::increment)); System.out.printf("第 %d 轮：AtomicLong %4d ms（%d）\| LongAdder %3d ms（%d）%n", round, t1, atomic.get(), t2, adder.sum()); }

 }

 _/\*\* 启动 threads 个线程，每个线程执行 times 次 action，并等待全部结束 \*/_ static void runConcurrently(int threads, int times, Runnable action) { Thread\[\] workers = new Thread\[threads\];

 for (int i = 0; i \< threads; i++) { workers\[i\] = new Thread(() -\> {

 for (int j = 0; j \< times; j++) { action.run();

 } });

 workers\[i\].start(); }

 try { for (Thread w : workers) {

 w.join(); }

 } catch (InterruptedException e) { Thread.currentThread().interrupt();

 } }

 static long timeMillis(Runnable task) { long start = System.nanoTime();

 task.run(); return (System.nanoTime() - start) / 1\_000\_000; }

}

### 运行结果（耗时每次不同）：

AtomicInteger 计数：期望 400000，实际 400000 getAndAdd(-3) 返回 10，当前 7

compareAndSet(7, 6) = true，当前 6 compareAndSet(7, 5) = false，当前 6

updateAndGet(x -\> x \* 2) = 12 第 1 轮：AtomicLong 672 ms（32000000）\| LongAdder 73 ms（32000000） 第 2 轮：AtomicLong 802 ms（32000000）\| LongAdder 30 ms（32000000）

### 第一部分只把 count++ 换成 incrementAndGet() ，没写任何锁，计数就准确了。第二部分的方法命名有规

### 律： getAndXxx 返回 修改前 的值， xxxAndGet 返回 修改后 的值。

| **方法** | **作用** | **返回值** |
| --- | --- | --- |
| get() / set(v) | 读取 / 写入（具有 volatile 语义） | 当前值 / 无 |
| incrementAndGet() / getAndIncrement() | 加 1 | 新值 / 旧值 |
| addAndGet(d) / getAndAdd(d) | 加上 d（d 可以为负） | 新值 / 旧值 |
| compareAndSet(expect, update) | 当前值等于 expect 时才改为 update | 是否成功 |

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

| **方法** | **作用** | **返回值** |
| --- | --- | --- |
| `updateAndGet(fn)` / `getAndUpdate(fn)` | 用函数计算新值 | 新值 / 旧值 |
| `accumulateAndGet(x, fn)` | 用当前值和 x 计算新值 | 新值 |

原子类家族还包括 `AtomicLong` 、 `AtomicBoolean` 、 `AtomicReference<V>` （原子地替换一个对象引用）以及 `AtomicIntegerArray` 等。第三部分的 LongAdder 留到 16.7.5 节解释。

### 16.7.2 CAS：比较并交换

原子类的秘密是 **CAS（Compare-And-Swap，比较并交换）**。它是一条由 CPU 直接支持的原子指令，涉 及三个操作数：内存位置 V、期望的旧值 A、要写入的新值 B。语义是：**如果 V 当前的值等于 A，就把它改** **为 B，否则什么也不做**，并告诉调用者是否成功。整个“比较 + 写入”由硬件保证不可分割，例如 x86 上的 `lock cmpxchg` 指令。

`compareAndSet(7, 5)` 失败，正是因为当前值已经是 6 而不是期望的 7。用 CAS 实现“加 1”，需要配合一 个循环：

读取当前值 current

计算新值 next = current + 1 否：被其他线程抢先修改

CAS：内存中的值还等于 current 吗？

是

写入 next，操作成功

JDK 21 中 `AtomicInteger.incrementAndGet()` 调用的是 `Unsafe.getAndAddInt` ，源码正是这样一个循环：

`JDK 21 jdk.internal.misc.Unsafe`**（节选，中文注释为本书所加）** **Java** `@IntrinsicCandidate`

```
public final int getAndAddInt(Object o, long offset, int delta) {    int v;
```

 `do` { `         v = getIntVolatile(o, offset);                         `` // 1.  `_读取当前值_

 } ` while (!weakCompareAndSetInt(o, offset, v, v + delta));  `` // 2. CAS  `_失败就重试_ `return v;`

```
}
```

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

AtomicInteger 内部的字段是 `private volatile int value` ：volatile 保证可见性，CAS 保证原子性。这种 “失败就重读、重算、重试”的循环叫 **自旋（Spin）**，线程不会进入 BLOCKED，没有挂起和唤醒的开销。 `@IntrinsicCandidate` 表示 HotSpot 可以用更高效的机器指令替换这段代码，在 x86 上通常直接变成一条 `lock xadd` 指令。

### 16.7.3 用 CAS 实现“有库存才扣减”

计数只是“读-改-写”。秒杀扣库存还多了一个条件：**库存大于 0 才能扣**，这是“先检查后执行”。用 CAS 循环可以把检查和扣减合成一个原子操作：

**Java**

` /**  `_有库存才扣减_`  1  `_件：成功返回_`  true `_，库存不足返回_`  false */ ` `static` `boolean` `tryDeduct(AtomicInteger stock) {`

```
    while (true) {
        int current = stock.get();
```

 `if (current <= 0) {` `return` `false`; ` //  `_检查：没有库存，直接失败_

```
        }
        if (stock.compareAndSet(current, current - 1)) {
```

 `return` `true`; ` //  `_执行：库存仍是_`  current  `_时才扣减_ }

 ` // CAS  `_失败：读取之后有别的线程改过库存，回到循环开头重新检查_ }

```
}
```

`compareAndSet(current, current - 1)` 成功，说明从“检查”到“写入”之间库存没被修改过，检查的结论 依然有效。更简洁的写法是 `stock.getAndUpdate(s -> s > 0 ? s - 1 : s) > 0` ： `getAndUpdate` 内部就是 CAS 循环，返回旧值，旧值大于 0 说明扣减成功；传给它的函数在竞争时可能执行多次，不能有副作用。

16.17 节会用 100 个线程验证上面的 CAS 循环。

**常见错误** **先扣减再判断，扣成负数再补回去** 错误写法：

**Java** `if (stock.decrementAndGet() < 0) {`

`     stock.incrementAndGet();       `` //  `_扣多了，再加回去_

|  | `return` |  | `false`; |
| --- | --- | --- | --- |
| } |  |  |  |
| `return` |  | `true` | ; |

后果：库存会短暂变成负数，其他线程此时读取用于展示或对账就会出错；补偿逻辑一旦因异常没执 行，库存就永久错了。

正确写法：用上面的 CAS 循环或 `getAndUpdate` ，让检查和扣减在同一次原子操作中完成。

### 16.7.4 乐观锁与悲观锁

- **悲观锁（Pessimistic Locking）**：假设冲突一定发生，先加锁再操作，如 synchronized、 ReentrantLock。
- **乐观锁（Optimistic Locking）**：假设冲突很少，不加锁直接操作，提交时检查数据是否被改过，改过就 重试或放弃，如 CAS。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

数据库中完全一样：第 23 章的 `UPDATE products SET stock = ?, version = version + 1 WHERE id = ? AND` `version = ?` 影响行数为 0 说明数据已被修改，这是数据库版本的 CAS； `SELECT ... FOR UPDATE` 是数据库 版本的悲观锁。选择依据是 **冲突的激烈程度**：冲突少时乐观锁几乎不用重试；冲突激烈时大量 CAS 失败、反 复自旋，让线程排队的悲观锁反而更高效。

### 16.7.5 LongAdder：高并发计数的利器

AtomicDemo 第三部分中，16 个线程激烈竞争时 LongAdder 比 AtomicLong 快了约 10 倍，第 2 轮更是 快了 20 多倍。AtomicLong 只有一个 `value` ，所有线程 CAS 同一个内存位置，失败、重试、再失败，这个 变量所在的 CPU 缓存行还要在各核心之间来回传递。

LongAdder 的思路是 **分散热点**：内部有一个 `base` 和一个 `Cell[]` 数组，没有竞争时累加到 base，检测到 竞争后不同线程分散到不同的 Cell 上各自累加， `sum()` 时再全部加起来。每个 Cell 用 `@Contended` 做了填 充，避免多个 Cell 挤在同一个缓存行上互相干扰，即 **伪共享（False Sharing）**。

| **对比项** | **AtomicLong** | **LongAdder** |
| --- | --- | --- |
| 内部结构 | 一个 volatile long | base + Cell 数组 |
| 低竞争性能 | 很好 | 很好 |
| 高竞争性能 | 大量 CAS 失败，较慢 | 很快 |
| 读取 | `get()` 得到精确的当前值 | `sum()` 在并发写入时只是近似快照 |
| 条件更新 | 支持 `compareAndSet` | 不支持 |
| 内存占用 | 小 | 较大（竞争时创建多个 Cell） |
| 适用场景 | 序列号、库存这类需要精确值或条件更新的场景 | 访问量、调用次数等统计指标 |

所以，**统计用 LongAdder，控制用 AtomicLong**：扣库存需要“有库存才扣”，只能用 CAS；浏览量、调 用次数这类只加不判断的指标用 LongAdder。

**深入原理** **ABA 问题 ADVANCED** CAS 只比较“值是否相同”，不关心值在这期间有没有变过。假设线程 1 读到 A，准备改成 C；在它执 行 CAS 之前，线程 2 把值从 A 改成 B，又改回了 A。线程 1 的 CAS 依然成功——它以为什么都没发 生过。这就是 **ABA 问题**。

`AbaDemo.java` **Java** `import java.util.concurrent.atomic.AtomicReference;`

```
import java.util.concurrent.atomic.AtomicStampedReference;public class AbaDemo {
    enum Slot { FREE, BUSY }
    public static void main(String[] args) {
```

 ` //  `_普通_`  CAS `_：只比较当前值，察觉不到_`  FREE -> BUSY -> FREE ` `AtomicReference<Slot> slot = new` `AtomicReference<>(Slot.FREE);`

 ` Slot seen = slot.get();                           `` //  `_线程_`  1  `_读到_`  FREE `_，准备改为_`  BUSY ` `         slot.set(Slot.BUSY);                              `` //  `_线程_`  2  `_抢先占用_

`         slot.set(Slot.FREE);                              `` //  `_线程_`  2  `_用完释放_ `         System.out.println( `"普通`  CAS  `成功？"`  + slot.compareAndSet(seen, Slot.BUSY)); `

 ` //  `_带版本号（_`stamp`_）的_`  CAS `_：值和版本号都没变才成功_

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 AtomicStampedReference\<Slot\> stamped = new AtomicStampedReference\<\>(Slot.FREE, 0); int seenStamp = stamped.getStamp(); _// 线程 1 记下版本 0_

 stamped.compareAndSet(Slot.FREE, Slot.BUSY, 0, 1); _// 线程 2：版本 0 -\> 1_ stamped.compareAndSet(Slot.BUSY, Slot.FREE, 1, 2); _// 线程 2：版本 1 -\> 2_ boolean ok = stamped.compareAndSet(Slot.FREE, Slot.BUSY, seenStamp, seenStamp + 1); System.out.println("带版本号的 CAS 成功？" + ok + "，当前版本 " + stamped.getStamp()); }

}

### 运行结果：

普通 CAS 成功？true 带版本号的 CAS 成功？false，当前版本 2

为了看清楚，这里在一个线程中按顺序模拟了两个线程的操作。对计数器来说 ABA 无关紧要；但如果 “值相同”不代表“什么都没发生”，例如无锁链表中被删除又放回的节点、一次已被处理过的状态流 转，ABA 就会出错。解决办法是加上只增不减的 **版本号**： AtomicStampedReference 同时比较引用和版 本号，数据库乐观锁的 version 字段天然就是这种版本号。

### 16.8 Lock 与 ReentrantLock SHOULD KNOW

### synchronized 简单可靠，但功能有限：拿不到锁就只能一直等，不能设置超时，也不能中途放弃。JDK 5 引

### 入的 java.util.concurrent.locks.Lock 接口弥补了这些不足，最常用的实现是 ReentrantLock（可重入 锁）。

## 16.8.1 Lock 的标准写法

**Java**

| private | final | ReentrantLock |  |  lock =  | new | ReentrantLock(); |
| --- | --- | --- | --- | --- | --- | --- |
| private | int |  stock; |  |  |  |  |
| public | void | increaseStock(int |  |  quantity) { |  |  |

 lock.lock(); _// 1. 在 try 之前加锁_ try {

 stock += quantity; _// 2. 临界区_ } finally {

 lock.unlock(); _// 3. 在 finally 中释放，保证一定执行_ }

}

### 与 synchronized 最大的区别是：Lock 不会自动释放。加锁和解锁都由你负责，所以 unlock() 必须放在

### finally 中。Lock 接口的主要方法：

| **方法** | **作用** |
| --- | --- |
| lock() | 获取锁，拿不到就一直等待 |
| tryLock() | 尝试获取，立即返回是否成功，不等待 |
| tryLock(time, unit) | 最多等待指定时间，期间可以响应中断 |
| lockInterruptibly() | 获取锁，等待期间可以被中断 |
| unlock() | 释放锁，必须由持有锁的线程调用 |

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

| **方法** | **作用** |
| --- | --- |
| newCondition() | 创建条件队列，相当于可以有多个“等待室”的 wait/notify |

### 常见错误 把 lock() 写在 try 里面，或者忘记 unlock()

### 错误写法一：

**Java**

try { lock.lock();

 doBusiness(); } finally {

 lock.unlock(); }

后果：如果加锁本身抛出异常（例如 lockInterruptibly() 被中断），线程没拿到锁，finally 中的 unlock() 却会执行，抛出 IllegalMonitorStateException ，掩盖真正的异常。 错误写法二：没有 finally， doBusiness() 抛出异常或中途 return 时锁没有释放，之后所有需要这把锁 的线程永远等待，表现为“某个功能卡死，其他功能正常”。

### 正确写法： lock.lock() 紧挨在 try 之前， unlock() 写在 finally 中。

## 16.8.2 tryLock 与超时：拿不到锁就放弃

| 用户在支付页面连续点了两次“立即支付”，第二次请求不应该再去调用一次支付网关。下面用  | tryLock 加 |
| --- | --- |
| 超时实现：第二个请求最多等待 500 毫秒，拿不到锁就直接返回提示。 |  |
| **TryLockDemo.java** | **Java** |

import java.util.concurrent.TimeUnit; import java.util.concurrent.locks.ReentrantLock;

public class TryLockDemo { _// 简化：只演示一个订单，真实代码要按订单号区分不同的锁_

 private static final ReentrantLock PAY\_LOCK = new ReentrantLock();

 public static void main(String\[\] args) throws InterruptedException { Thread first = new Thread(() -\> pay("第一次点击", 1500), "http-nio-8080-exec-1"); Thread second = new Thread(() -\> pay("重复点击", 0), "http-nio-8080-exec-2"); first.start();

 Thread.sleep(100); _// 用户 0.1 秒后又点了一次_ second.start();

 first.join(); second.join();

 pay("支付完成后再次点击", 0); }

 static void pay(String action, long workMillis) { String thread = Thread.currentThread().getName();

 try { if (PAY\_LOCK.tryLock(500, TimeUnit.MILLISECONDS)) { _// 最多等待 500 ms_ try {

 System.out.println(thread + "：" + action + " -\> 拿到锁，调用支付网关"); Thread.sleep(workMillis); _// 模拟支付处理耗时_ System.out.println(thread + "：" + action + " -\> 支付处理完成"); } finally {

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

`                     PAY_LOCK.unlock();                         `` //  `_必须在_`  finally  `_中释放_ }

 } `else` { `                 System.out.println(thread +  `"："`  + action + " ->  `等待`  500 ms  `仍未拿到锁，" + "提示“订单正在支付，请勿重复提交`”");`

```
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();        }
    }}
```

### 运行结果：

`http-nio-8080-exec-1`：第一次点击`  ->  `拿到锁，调用支付网关 `http-nio-8080-exec-2`：重复点击`  ->  `等待`  500 ms  `仍未拿到锁，提示“订单正在支付，请勿重复提交” `http-nio-8080-exec-1`：第一次点击`  ->  `支付处理完成

`main`：支付完成后再次点击`  ->  `拿到锁，调用支付网关 `main`：支付完成后再次点击`  ->  `支付处理完成

### 注意写法： `tryLock` 成功之后才进入 `try { ... } finally { unlock(); }` ，没拿到锁的分支不能

### `unlock()` ；带超时的 `tryLock` 可以被中断，要处理 `InterruptedException` 。这个例子只能防住同一个 JVM 内的重复请求，多台服务器时两次点击可能落到不同机器上，完整的防重方案（状态机、唯一约束、分布式 锁、幂等令牌）见第 45、57 章。

### 16.8.3 公平锁与非公平锁

`new ReentrantLock()` 是 **非公平锁（Nonfair Lock）**：锁释放时，新来的线程可以“插队”直接抢到锁。 `new ReentrantLock(true)` 是 **公平锁（Fair Lock）**：严格按申请顺序分配。公平锁避免了线程长期抢不到锁 的 **饥饿（Starvation）**，但每次都要唤醒队列中挂起的线程，吞吐量明显更低。绝大多数场景用默认的非公 平锁即可，synchronized 也是非公平的。

### 16.8.4 synchronized 还是 ReentrantLock

| **对比项** | **synchronized** | **ReentrantLock** |
| --- | --- | --- |
| 实现 | JVM 关键字，基于对象监视器 | JDK 类，基于 AQS |
| 加锁与释放 | 自动，异常时也会释放 | 手动，必须在 finally 中 `unlock()` |
| 尝试加锁、超时 | 不支持 | `tryLock()` 、 `tryLock(time, unit)` |
| 等待时响应中断 | 不支持 | `lockInterruptibly()` |
| 公平性 | 只有非公平 | 可选公平或非公平 |
| 条件等待 | 每个对象一个等待队列（wait/notify） | 可以创建多个 Condition |
| 可重入 | 是 | 是 |

### 选择原则：默认用 synchronized，更简洁、不会忘记释放，性能也已与 ReentrantLock 相当；需要

### tryLock、超时、可中断、公平锁或多个条件队列时再用 ReentrantLock。读多写少的场景还可以用读写锁 `ReentrantReadWriteLock` ：多个线程可同时持有读锁，写锁与所有读写互斥。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### 深入原理 AQS：并发包的地基 ADVANCED

### ReentrantLock、Semaphore、CountDownLatch 等都建立在 AQS

**（AbstractQueuedSynchronizer，抽象队列同步器）** 之上。它的核心是一个 volatile int state （对 ReentrantLock 来说，0 表示没人持有，大于 0 表示重入次数）和一个 FIFO 等待队列（CLH 队列 的变体）。加锁时先 CAS 把 state 从 0 改为 1，失败就加入队尾并调用 LockSupport.park() 挂起；释 放时把 state 减回 0，再 unpark() 唤醒下一个线程。所以在线程转储中，等待 ReentrantLock 的线程 显示为 WAITING (parking) ，带有 parking to wait for \<...\> (a

### java.util.concurrent.locks.ReentrantLock$NonfairSync) ，而等待 synchronized 的线程显示为 BLOCKED (on object monitor) 。

### 16.9 死锁 MUST KNOW

## 16.9.1 演示：两个方向相反的库存调拨

### MiniMall 有多个仓库，运营可以在仓库之间调拨库存。调拨要同时修改两个仓库的数据，于是代码先锁调出

### 仓，再锁调入仓。某天，北京仓向上海仓调拨的同时，上海仓也在向北京仓调拨：

**DeadlockDemo.java** **Java**

public class DeadlockDemo { public static void main(String\[\] args) {

 Warehouse beijing = new Warehouse(1L, "北京仓", 100); Warehouse shanghai = new Warehouse(2L, "上海仓", 100);

 _// 两个调拨任务同时执行，方向相反_ new Thread(() -\> transfer(beijing, shanghai, 10), "transfer-BJ-to-SH").start(); new Thread(() -\> transfer(shanghai, beijing, 20), "transfer-SH-to-BJ").start(); }

 _/\*\* 从 from 仓库调拨 quantity 件商品到 to 仓库：先锁调出仓，再锁调入仓 \*/_ static void transfer(Warehouse from, Warehouse to, int quantity) {

 synchronized (from) { System.out.println(Thread.currentThread().getName() + "：已锁定 " + from.name); sleep(100); _// 模拟校验库存等操作_ synchronized (to) {

 from.stock -= quantity; to.stock += quantity;

 System.out.println(Thread.currentThread().getName() + "：调拨完成"); }

 } }

 static void sleep(long millis) { try {

 Thread.sleep(millis); } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 } }

class Warehouse { final Long id;

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

```
    final String name;    int stock;
    Warehouse(Long id, String name, int stock) {        this.id = id;
        this.name = name;
        this.stock = stock;
    }}
```

运行结果：

`transfer-SH-to-BJ`：已锁定 上海仓 `transfer-BJ-to-SH`：已锁定 北京仓

打印两行之后，程序再无输出，也不退出，没有异常，CPU 占用为零。这就是 **死锁（Deadlock）**：两个或

多个线程各自持有对方需要的锁，又在等待对方释放，谁也无法继续。

线程 transfer-BJ-to-SH

等待

上海仓的锁

被它持有 被它持有

线程 transfer-SH-to-BJ

等待

北京仓的锁

沿着箭头走一圈：BJ-to-SH 等待上海仓的锁，这把锁被 SH-to-BJ 持有；SH-to-BJ 等待北京仓的锁，这把锁 又被 BJ-to-SH 持有——等待关系形成了一个环。

### 16.9.2 死锁的四个必要条件

死锁的发生必须 **同时满足** 下面四个条件，只要破坏其中任意一个，死锁就不会发生：

| **条件** | **含义** | **在本例中** | **如何破坏** |
| --- | --- | --- | --- |
| 互斥 | 资源同一时刻只能被一个线程占用 | 一把锁只能被一个线程持有 | 通常无法破坏，锁的本质就是互斥 |
| 占有并等待 | 持有资源的同时，等待其他资源 | 持有调出仓的锁，等待调入仓的锁 | 一次性申请所有资源 |

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

| **条件** | **含义** | **在本例中** | **如何破坏** |
| --- | --- | --- | --- |
| 不可剥夺 | 已获得的资源不能被强行夺走，只能自己释放 | synchronized 锁不能被抢走 | 用 tryLock 超时，拿不到就主动放弃已持有的锁 |
| 循环等待 | 线程之间形成环形的等待链 | A 等 B 的锁，B 等 A 的锁 | 规定全局统一的加锁顺序 |

## 16.9.3 用 jstack 定位死锁

### 死锁不会抛异常、不会打日志，只能去“看”线程在干什么。第 15 章介绍过 JDK 自带的线程转储工具，保 持上面的程序运行，在另一个终端中执行：

**Shell**

jps -l _# 列出本机所有 Java 进程，找到 DeadlockDemo 的进程号_ jstack 264456 _# 打印该进程所有线程的调用栈（264456 换成你看到的进程号）_

### jcmd 264456 Thread.print 的输出与 jstack 相同。jstack 的完整输出有 140 多行，包含 GC 线程、JIT 编译

### 线程（例如 C2 CompilerThread0 ）等 JVM 内部线程。下面是与死锁相关的部分（节选，长行省略了部分字 段）：

"transfer-BJ-to-SH" #29 \[262620\] prio=5 os\_prio=0 cpu=15.62ms elapsed=2.90s ... java.lang.Thread.State: BLOCKED (on object monitor)

at DeadlockDemo.transfer(DeadlockDemo.java:17) - waiting to lock \<0x000000071bbe8950\> (a Warehouse)

\- locked \<0x000000071bbe6b98\> (a Warehouse) at DeadlockDemo.lambda$main$0(DeadlockDemo.java:7)

"transfer-SH-to-BJ" #30 \[259208\] prio=5 os\_prio=0 cpu=15.62ms elapsed=2.90s ... java.lang.Thread.State: BLOCKED (on object monitor)

at DeadlockDemo.transfer(DeadlockDemo.java:17) - waiting to lock \<0x000000071bbe6b98\> (a Warehouse)

\- locked \<0x000000071bbe8950\> (a Warehouse) at DeadlockDemo.lambda$main$1(DeadlockDemo.java:8)

Found one Java-level deadlock: =============================

"transfer-BJ-to-SH": waiting to lock monitor 0x0000019b06248630 (object 0x000000071bbe8950, a Warehouse), which is held by "transfer-SH-to-BJ"

"transfer-SH-to-BJ": waiting to lock monitor 0x0000019b0624a150 (object 0x000000071bbe6b98, a Warehouse), which is held by "transfer-BJ-to-SH"

Found 1 deadlock.

### 读这份输出的方法：

1. 先找 **Found one Java-level deadlock** ：JVM 会自动检测由监视器锁或 ReentrantLock 构成的死锁，直 接告诉你谁在等谁持有的锁，这里两个线程形成了环。
2. 再看每个线程的栈：状态是 BLOCKED (on object monitor) ， - locked 是已持有的锁， - waiting to lock 是正在等待的锁，两个线程的对象地址正好交叉。
3. 最后看代码位置： DeadlockDemo.java:17 是卡住的位置，即第 16～17 行进入内层 synchronized (to)

### 处； lambda$main$0(DeadlockDemo.java:7) 说明线程由第 7 行启动。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

有意义的线程名让你不读代码就知道是哪个业务。Spring Boot 中还可以通过 Actuator 的 `/actuator/threaddump` 端点获取线程转储（第 54 章）。

### 16.9.4 预防死锁

**方法一：固定加锁顺序（破坏循环等待）**。规定所有线程都按同一种全局顺序加锁，例如按仓库 id 从小到 大。无论调拨方向如何，都先锁 id 小的仓库，环就不可能形成：

**Java**

`static` `void` `transfer(Warehouse from, Warehouse to, int quantity) {` ` Warehouse first = from.id < to.id ? from : to;         `` //  `_总是先锁_`  id  `_小的_

```
    Warehouse second = first == from ? to : from;    synchronized (first) {
        synchronized (second) {
            if (from.stock >= quantity) {
                from.stock -= quantity;                to.stock += quantity;
            }        }
    }}
```

两个仓库初始各 1000 件，用两个线程各执行 1 万次方向相反、每次 1 件的调拨，程序很快结束，输出形如 完成，北京仓`  759 `，上海仓`  1241 ` 。两个线程的执行进度不同，某个仓库被调空后，这个方向的调拨会因库存 不足被跳过，所以各仓库的数字每次运行都不一样（作者连续运行 10 次，有 1000 与 1000，也有 2000 与 0）；但合计始终是 2000 件，既没有死锁，也没有数据错乱。

**方法二：tryLock 超时（破坏不可剥夺）**。用 `tryLock` 获取第二把锁，拿不到就释放第一把锁，稍后重试， 超过截止时间就放弃（练习 16-12）。

**方法三：避免嵌套加锁**。能用一个原子操作完成的，就不要同时持有多把锁；持有锁时不要调用不清楚内部是 否加锁的外部方法。

**警告** **JVM 不会帮你解开死锁** 数据库死锁时，InnoDB 会自动选择一个事务回滚（第 23 章）。**JVM 只检测、不处理**：死锁的线程会 一直卡到进程重启。如果它们是 Tomcat 请求线程，每发生一次死锁，线程池就永久少两个可用线程， 最终整个服务失去响应。死锁只能靠设计预防。

**调试训练** **库存调拨接口偶发“卡死”** **现象（Symptom）**：运营反馈“仓库调拨”按钮偶尔点了之后一直转圈，超时失败；之后这个接口越 来越慢，几天后其他接口也开始超时，重启后恢复正常。服务器 CPU 使用率很低。 **错误信息（Error Message）**：应用日志中没有任何异常。用 `jstack <pid>` 获取线程转储后，末尾出 现下面的内容（这里借用 16.9.1 节 DeadlockDemo 的真实输出；线上的线程名会是 `http-nio-8080-` `exec-N` ，栈中是真实的业务类和行号）：

```
Found one Java-level deadlock:=============================
"transfer-BJ-to-SH":
```

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础 `   waiting to lock monitor 0x0000019b06248630 (object 0x000000071bbe8950, a Warehouse), `
`   which is held by "transfer-SH-to-BJ" `

**可能原因（Possible Causes）**：1. 线程死锁；2. 调用了没有超时设置的下游接口，线程一直在等待网 络响应；3. 数据库锁等待（长事务持有行锁）。

**排查过程（Investigation）**：1. CPU 低而请求卡住，说明线程在“等”而不是在“算”；2. `jps -l` 找到进程号，间隔 10 秒左右连续执行两次 `jstack` ，对比一直不变的线程；3. 在末尾找到 `Found one` `Java-level deadlock` ，记下两个线程名；4. 根据 `DeadlockDemo.transfer(DeadlockDemo.java:17)` 定位 到嵌套的 synchronized；5. 两个线程都按“调出仓、调入仓”的顺序加锁，方向相反时形成了环。 **根本原因（Root Cause）**：嵌套加锁的顺序取决于调用参数，方向相反的调拨同时执行时满足循环等待 条件；JVM 不会自动解除，卡住的请求线程越积越多。

**修复（Fix）**：

**Java**

` Warehouse first = from.id < to.id ? from : to;      `` //  `_按_`  id  `_固定加锁顺序_ `Warehouse second = first == from ? to : from;`

```
synchronized (first) {
    synchronized (second) {
```

 ` //  `_调拨逻辑_ }

```
}
```

**预防（Prevention）**：需要多把锁时规定全局统一的加锁顺序并写进注释；优先考虑只用一把锁或一个 原子操作；等待外部资源一律用带超时的 API。真实的 MiniMall 中调拨应在一个数据库事务中按固定顺 序更新行，避免数据库死锁（第 23 章）。

### 16.10 线程安全的集合 MUST KNOW

第 9 章的实验中，4 个线程同时往 HashMap 放入 4 万个 key，结果丢了三分之一，而且没有任何报错。 JDK 的 `java.util.concurrent` 包（常简称 JUC）提供了专门为并发设计的集合。

### 16.10.1 选型总览

| **非线程安全** | **线程安全的替代** | **实现思路** | **典型场景** |
| --- | --- | --- | --- |
| HashMap | ConcurrentHashMap | CAS + 只锁单个桶 | 本地缓存、计数、去重 |
| HashSet | `ConcurrentHashMap.newKeySet()` | 同上 | 并发去重，如已处理的回调单号 |
| ArrayList | CopyOnWriteArrayList | 写时复制 | 读多写极少：监听器列表、白名单 |
| 用作队列的ArrayDeque | ArrayBlockingQueue、LinkedBlockingQueue | 锁 + 条件等待 | 生产者-消费者、线程池的任务队列 |
| TreeMap | ConcurrentSkipListMap | 跳表 + CAS | 需要排序的并发 Map |
| 任意集合 | `Collections.synchronizedXxx(...)` | 一把锁包住所有方法 | 遗留代码、低并发场景 |

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

Hashtable、Vector 是 JDK 1.0 时代的遗留类，所有方法都加了 synchronized，新代码不要使用。

### 16.10.2 ConcurrentHashMap 的原理

JDK 8 起，ConcurrentHashMap 的结构与 HashMap 相同：数组 + 链表 + 红黑树（第 9 章）。区别在于 `put` 只在必要时、在尽量小的范围内加锁：

1. 定位到 `(n - 1) & hash` 对应的桶；数组还没创建时，用 CAS 保证只有一个线程负责初始化。
2. **桶为空**：用 CAS 直接放入新节点，**不加锁**；CAS 失败说明别人刚放入了节点，重试。
3. **桶正在扩容**（头节点是 ForwardingNode）：当前线程先帮忙迁移数据，再重试。
4. **桶不为空**：用 `synchronized` 锁住这个桶的 **头节点**，再插入或覆盖。
5. 更新元素个数时采用与 LongAdder 相同的“base + 多个计数单元”思路。

`get` 全程不加锁：节点的 `val` 和 `next` 字段是 volatile 的，读线程总能看到已完成的写入。

```
 table (Node[], volatile access)
 +------+------+------+------+------+------+------+------+
 |  0   |  1   |  2   |  3   |  4   |  5   |  6   |  7   | +------+------+------+------+------+------+------+------+
    |             |                    |  (empty)        [A] -> [B]           [C]
    ^             ^                    ^
 T1: CAS a new   T2: synchronized(A)  T3: synchronized(C)
 node, no lock   locks bucket 2 only  runs in parallel with T2
```

所以，**只有落在同一个桶里的写操作才会互相阻塞**，这是它比用一把锁锁住整个 Map 的

`Collections.synchronizedMap` 快得多的原因。

**版本说明** **JDK 7 的分段锁**

JDK 7 的 ConcurrentHashMap 采用 **分段锁（Segment）**：Map 被分成默认 16 个 Segment，每个 Segment 是一个继承 ReentrantLock 的小哈希表，写操作锁住整个 Segment。JDK 8 改为“CAS + 锁单个桶头节点”，锁粒度从 Segment 缩小到桶，并引入了红黑树。

ConcurrentHashMap **不允许 null 键和 null 值**（原因见第 9 章 9.9.9 节）； `size()` 在并发写入时只是估计

值，不要依靠它做精确判断。

### 16.10.3 线程安全的集合不等于线程安全的业务

ConcurrentHashMap 保证每一次 `get` 、每一次 `put` 本身是线程安全的，但 **两次调用组合起来就不是原子** **的了**。下面用 8 个线程统计热搜词，对比两种写法：

`ConcurrentMapDemo.java` **Java**

| `import` | `  java.util.List; ` |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| `import` | `  java.util.Map; ` |  |  |  |  |
| `import java.util.concurrent.ConcurrentHashMap;` |  |  |  |  |  |
| `public` `class` | `ConcurrentMapDemo` { |  |  |  |  |
| `static` | `final` `List<String> KEYWORDS = List.of(` | " | 手机",  | "耳机",  | "键盘"`);` |
| `public` | `static` `void` ` main(String[] args)  ` | `throws` |  | `  InterruptedException { ` |  |

```
        for (int round = 1; round <= 2; round++) {
```

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 Map\<String, Integer\> wrong = new ConcurrentHashMap\<\>(); Map\<String, Integer\> right = new ConcurrentHashMap\<\>(); _// 8 个线程模拟 8 个请求线程，每个线程把每个热搜词各记录 10000 次_ Thread\[\] threads = new Thread\[8\];

 for (int i = 0; i \< threads.length; i++) { threads\[i\] = new Thread(() -\> {

 for (int j = 0; j \< 10\_000; j++) { for (String word : KEYWORDS) {

 _// 错误：get 和 put 各自线程安全，但组合起来不是原子操作_ wrong.put(word, wrong.getOrDefault(word, 0) + 1); _// 正确：merge 对同一个 key 的“读-改-写”是原子的_ right.merge(word, 1, Integer::sum); }

 } });

 threads\[i\].start(); }

 for (Thread t : threads) { t.join();

 } System.out.println("第 " + round + " 次（期望每个词 80000）"); System.out.println(" get + put：" + wrong); System.out.println(" merge ：" + right); }

 } }

### 运行结果（get + put 的数字每次都不同）：

第 1 次（期望每个词 80000） get + put：{手机=63691, 耳机=49027, 键盘=48248}

 merge ：{手机=80000, 耳机=80000, 键盘=80000} 第 2 次（期望每个词 80000）

 get + put：{手机=70297, 耳机=59940, 键盘=57276} merge ：{手机=80000, 耳机=80000, 键盘=80000}

### 用的同样是 ConcurrentHashMap， get + put 照样丢失了三成左右的计数——又是“读-改-写”问题。复 合操作要用它提供的原子方法，它们在桶锁保护下完成整个计算：

| **需求** | **错误的组合写法** | **正确的原子方法** |
| --- | --- | --- |
| 计数 | put(k, get(k) + 1) | merge(k, 1, Integer::sum) |
| 不存在才放入 | if (!containsKey(k)) put(k,v) | putIfAbsent(k, v) |
| 不存在才创建（例如每个商品一个计数器） | get 为 null 时 new 再 put | computeIfAbsent(k, key -\> newLongAdder()) |
| 基于旧值计算新值 | put(k, f(get(k))) | compute(k, (key, old) -\> ...) |

### 这些函数在持有桶锁时执行，必须 简短、不做 I/O、不修改同一个 Map 的其他 key，否则会阻塞其他线

### 程，甚至抛出 IllegalStateException: Recursive update 。

## 16.10.4 CopyOnWriteArrayList：写时复制

### 写时复制（Copy-On-Write）：读操作直接读取当前数组，不加锁；写操作先加锁，复制整个数组，在副本 上修改后再把引用指向新数组。读极快，迭代器遍历的是快照，不会抛出

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### ConcurrentModificationException；代价是每次写入都是 O(n) 的复制，还会读到稍旧的数据。所以它只适 合 读远多于写、元素不多 的场景，例如启动时注册的事件监听器、IP 白名单。

## 16.10.5 BlockingQueue：生产者-消费者模式

### 阻塞队列（BlockingQueue） 在队列满时让放入的线程阻塞，在队列空时让取出的线程阻塞，是实现 生产

### 者-消费者（Producer-Consumer） 模式最简单的工具：下单线程只管把“发送通知”的任务放进队列，后 台线程慢慢处理，两边速度不必一致。

**ProducerConsumerDemo.java** **Java**

import java.util.concurrent.ArrayBlockingQueue; import java.util.concurrent.BlockingQueue;

public class ProducerConsumerDemo { private static final String STOP = "STOP"; _// 结束信号（毒丸）_

 public static void main(String\[\] args) throws InterruptedException { BlockingQueue\<String\> queue = new ArrayBlockingQueue\<\>(2); _// 有界队列，容量 2_ long start = System.currentTimeMillis();

 Thread consumer = new Thread(() -\> { try {

 while (true) { String orderNo = queue.take(); _// 队列空时阻塞等待_ if (STOP.equals(orderNo)) {

 break; }

 Thread.sleep(300); _// 发送通知较慢：每条 300 ms_ log(start, "发送通知：" + orderNo);

 } } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 }, "notify-consumer"); consumer.start();

 for (int i = 1; i \<= 5; i++) { _// 下单线程连续产生 5 个订单_ String orderNo = "ORDER-" + i;

 queue.put(orderNo); _// 队列满时阻塞等待_ log(start, "放入队列：" + orderNo + "，队列中 " + queue.size() + " 个"); }

 queue.put(STOP); consumer.join();

 }

 static void log(long start, String message) { System.out.printf("\[%4d ms\] %-15s %s%n", System.currentTimeMillis() - start, Thread.currentThread().getName(), message);

 } }

### 运行结果：

\[ 26 ms\] main 放入队列：ORDER-1，队列中 1 个 \[ 45 ms\] main 放入队列：ORDER-2，队列中 1 个

\[ 47 ms\] main 放入队列：ORDER-3，队列中 2 个 \[ 325 ms\] notify-consumer 发送通知：ORDER-1

\[ 325 ms\] main 放入队列：ORDER-4，队列中 2 个

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础 ` [ 640 ms] notify-consumer  `发送通知：`ORDER-2`

` [ 640 ms] main             `放入队列：`ORDER-5`，队列中`  2  `个 ` [ 954 ms] notify-consumer  `发送通知：`ORDER-3`

` [1268 ms] notify-consumer  `发送通知：`ORDER-4` ` [1570 ms] notify-consumer  `发送通知：`ORDER-5`

ORDER-1 一放进去就被消费者取走，放入 ORDER-3 后队列满了。main 在放 ORDER-4 时阻塞了近 300 毫 秒，直到消费者取走 ORDER-2 腾出空位——这就是 **背压（Backpressure）**：下游处理不过来时，上游被 迫放慢，而不是无限堆积。最后的 `STOP` 是约定的结束信号，常称为“毒丸（Poison Pill）”。 BlockingQueue 的方法分为四组，区别在于“做不到时怎么办”：

| **操作** | **抛出异常** | **返回特殊值** | **阻塞等待** | **超时等待** |
| --- | --- | --- | --- | --- |
| 放入 | `add(e)` | `offer(e)` 返回 false | `put(e)` | `offer(e, time, unit)` |
| 取出 | `remove()` | `poll()` 返回 null | `take()` | `poll(time, unit)` |
| 查看 | `element()` | `peek()` | — | — |

ArrayBlockingQueue **必须指定容量**；LinkedBlockingQueue **不指定容量时上限是** `Integer.MAX_VALUE` ，相 当于无界，16.11 节会看到它制造的 OOM。线程池用 BlockingQueue 存放待执行的任务；跨进程的“阻塞 队列”就是第 46 章的 RabbitMQ。

### 16.10.6 Collections.synchronizedList 的局限

`Collections.synchronizedList(list)` 用同一把锁（包装对象本身）保护每个方法，单个调用是安全的，但 有三个局限：

**Java**

```
List<String> skus = Collections.synchronizedList(new ArrayList<>());
```

` //  `_局限_`  1 `_：复合操作仍然需要自己加锁，而且必须锁住_`  skus  `_这个包装对象_ `synchronized (skus) {`

```
    if (!skus.contains(sku)) {        skus.add(sku);
    }}
```

` //  `_局限_`  2 `_：遍历必须手动加锁，否则其他线程修改时可能抛出_`  ConcurrentModificationException ` `synchronized (skus) {`

```
    for (String s : skus) {
        System.out.println(s);
    }}
```

局限 3：所有操作抢同一把锁，读与读也互斥，并发性能差。新代码优先选择 16.10.1 节表格中的并发集合。

### 16.10.7 CountDownLatch 与 Semaphore SHOULD KNOW

**CountDownLatch（倒计时门闩）**：创建时指定计数 n，线程调用 `await()` 等待，每次 `countDown()` 计数减 1，减到 0 时所有等待者同时放行，且不能重置。它像赛跑的“发令枪”：100 个选手在起跑线 `await()` ，裁判 `countDown()` 一次，所有人同时出发。迷你项目会用到它。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

**Semaphore（信号量）**：维护若干“许可证”， `acquire()` 拿走一个， `release()` 归还，没有许可证时 等待。常用于限制同时访问某个资源的线程数，例如最多 10 个线程同时调用短信服务：

**Java**

```
private final Semaphore smsPermits = new Semaphore(10);
void sendSms(String phone, String text) throws InterruptedException {
```

`     smsPermits.acquire();              `` //  `_拿不到许可证就等待_ `try` {

```
        smsClient.send(phone, text);    } finally {
```

`         smsPermits.release();          `` //  `_一定要归还_ }

```
}
```

### 16.11 线程池与 Executor 框架 MUST KNOW

### 16.11.1 为什么需要线程池

每来一个任务就 `new Thread()` 有三个问题：**有成本**，每个平台线程对应一个操作系统线程，通常预留约 1 MB 栈空间；**数量失控**，高峰时线程暴涨，上下文切换拖垮 CPU，甚至抛出 `OutOfMemoryError: unable to` `create native thread` ；**难以管理**，无法统一命名、监控和关闭。

**线程池（Thread Pool）** 维护一组可复用的线程，任务提交后放进队列，由空闲线程取出执行，把“提交” 和“执行”解耦，并用上限保护系统。Tomcat 的工作线程就是一个线程池。

**通俗理解** **银行营业厅** 营业厅平时开着 2 个常驻窗口（核心线程）。客户多了先在等候区排队（工作队列）；座位坐满了，临 时加开 2 个窗口（非核心线程，最多 4 个）；窗口全开、座位也满，再来的客户被告知“今天的号发完 了”（拒绝策略）。客流过去后，临时窗口的柜员空闲一段时间就下班（空闲存活时间）。 回到技术：顺序是 **先排队，排满了才加窗口**，而不是先把窗口开满。ThreadPoolExecutor 完全如此，

16.11.4 节会用程序验证。

### 16.11.2 Executor 框架

| **类型** | **角色** | **关键方法** |
| --- | --- | --- |
| Executor | 最顶层接口，只负责“执行一个任务” | `execute(Runnable)` |
| ExecutorService | 增加了提交、批量执行、关闭等管理能力 | `submit` 、 `invokeAll` 、 `shutdown` 、`shutdownNow` 、 `awaitTermination` 、`close` （JDK 19+） |
| ScheduledExecutorService | 支持延迟执行和周期执行 | `schedule` 、 `scheduleAtFixedRate` |
| ThreadPoolExecutor | 最常用的线程池实现，有七大参数 | — |
| ScheduledThreadPoolExecutor | 定时任务线程池 | — |

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

| **类型** | **角色** | **关键方法** |
| --- | --- | --- |
| ForkJoinPool | 采用工作窃取算法的线程池，它的公共池`commonPool()` 被并行流和CompletableFuture 默认使用 | — |
| Executors | 工具类，提供创建线程池的工厂方法 | `newFixedThreadPool` 等（16.11.6节） |

### `execute(Runnable)` 提交任务后不关心结果； `submit(Callable)` 返回一个 `Future` ，可以获取结果或异常 （16.12 节）。

### 16.11.3 ThreadPoolExecutor 的七大参数

**Java**

```
public ThreadPoolExecutor(int corePoolSize,
                          int maximumPoolSize,
                          long keepAliveTime,                          TimeUnit unit,
                          BlockingQueue<Runnable> workQueue,                          ThreadFactory threadFactory,
                          RejectedExecutionHandler handler)
```

| **参数** | **含义** | **要点** |
| --- | --- | --- |
| corePoolSize | 核心线程数 | 线程池长期保持的线程数；默认情况下即使空闲也不会被回收 |
| maximumPoolSize | 最大线程数 | 线程总数的上限；只有队列满了才会创建超出核心数的线程 |
| keepAliveTime | 空闲存活时间 | 超出核心数的线程空闲这么久就被回收； `allowCoreThreadTimeOut(true)` 时核心线程也适用 |
| unit | 时间单位 | 例如 `TimeUnit.SECONDS` |
| workQueue | 工作队列 | 存放等待执行的任务，**生产环境必须使用有界队列** |
| threadFactory | 线程工厂 | 创建线程的方式，最重要的用途是给线程命名 |
| handler | 拒绝策略 | 线程数达到最大值、队列也满时如何处理新任务 |

### 16.11.4 任务提交流程

### 调用 `execute(task)` 后，线程池按下面的顺序决策：

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### execute(task) 提交任务

### 当前线程数小于 corePoolSize ？

### 是 否

### 创建核心线程

### 任务能放进工作队列吗？

### 直接执行这个任务

### 能 不能，队列已满

### 任务在队列中排队 当前线程数小于 等待线程空闲后取走 maximumPoolSize ？

### 是 否

### 创建非核心线程 执行拒绝策略

### 直接执行这个任务 RejectedExecutionHandler

### 下面的程序创建一个核心线程 2、最大线程 4、队列容量 2 的线程池，连续提交 8 个耗时 1 秒的任务：

**ThreadPoolFlowDemo.java** **Java**

import java.util.concurrent.ArrayBlockingQueue; import java.util.concurrent.RejectedExecutionException;

import java.util.concurrent.RejectedExecutionHandler; import java.util.concurrent.ThreadFactory;

import java.util.concurrent.ThreadPoolExecutor; import java.util.concurrent.TimeUnit;

import java.util.concurrent.atomic.AtomicInteger;

public class ThreadPoolFlowDemo { public static void main(String\[\] args) throws InterruptedException {

 boolean callerRuns = args.length \> 0 && args\[0\].equals("caller"); RejectedExecutionHandler policy = callerRuns

 ? new ThreadPoolExecutor.CallerRunsPolicy() _// 由提交任务的线程自己执行_ : new ThreadPoolExecutor.AbortPolicy(); _// 默认策略：抛出异常_

 AtomicInteger seq = new AtomicInteger(); ThreadFactory factory = r -\> new Thread(r, "order-pool-" + seq.incrementAndGet()); ThreadPoolExecutor pool = new ThreadPoolExecutor(

 2, _// corePoolSize 核心线程数_ 4, _// maximumPoolSize 最大线程数_ 30, TimeUnit.SECONDS, _// keepAliveTime + unit 非核心线程空闲存活时间_

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 new ArrayBlockingQueue\<\>(2), _// workQueue 有界工作队列，容量 2_ factory, _// threadFactory 给线程起名字_ policy); _// handler 拒绝策略_

 for (int i = 1; i \<= 8; i++) { int taskId = i;

 try { pool.execute(() -\> {

 System.out.println(" 任务 " + taskId + " 由 " + Thread.currentThread().getName() + " 执行"); sleep(1000); _// 每个任务耗时 1 秒_ });

 System.out.printf("提交任务 %d 后：线程数 %d，队列中 %d 个%n", taskId, pool.getPoolSize(), pool.getQueue().size()); } catch (RejectedExecutionException e) {

 System.out.println("提交任务 " + taskId + " 被拒绝：" + e.getMessage()); }

 } pool.shutdown(); _// 不再接收新任务，已提交的继续执行_ pool.awaitTermination(10, TimeUnit.SECONDS);

 System.out.println("线程池已关闭，共完成 " + pool.getCompletedTaskCount() + " 个任务"); }

 static void sleep(long millis) { try {

 Thread.sleep(millis); } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 } }

### 执行 java ThreadPoolFlowDemo ，运行结果（拒绝信息的长行已折行）：

提交任务 1 后：线程数 1，队列中 0 个 任务 1 由 order-pool-1 执行

提交任务 2 后：线程数 2，队列中 0 个 任务 2 由 order-pool-2 执行

提交任务 3 后：线程数 2，队列中 1 个 提交任务 4 后：线程数 2，队列中 2 个

提交任务 5 后：线程数 3，队列中 2 个 任务 5 由 order-pool-3 执行

提交任务 6 后：线程数 4，队列中 2 个 任务 6 由 order-pool-4 执行

提交任务 7 被拒绝：Task ThreadPoolFlowDemo$$Lambda/0x000002f0d2000c30@6f496d9f rejected from java.util.concurrent.ThreadPoolExecutor@3a71f4dd\[Running, pool size = 4, active threads = 4, queued tasks = 2, completed tasks = 0\]

提交任务 8 被拒绝：Task ThreadPoolFlowDemo$$Lambda/0x000002f0d2000c30@723279cf rejected from java.util.concurrent.ThreadPoolExecutor@3a71f4dd\[Running, pool size = 4, active threads = 4, queued tasks = 2, completed tasks = 0\]

 任务 3 由 order-pool-1 执行 任务 4 由 order-pool-4 执行

线程池已关闭，共完成 6 个任务

### 对照流程图解读：

- **任务 1、2**：线程数小于核心数，各创建一个核心线程（线程池是“懒”的，提交任务时才创建线程）。
- **任务 3、4**：核心线程都在忙，任务进入队列，**没有创建新线程**。
- **任务 5、6**：队列满了，线程数小于最大值 4，创建非核心线程 order-pool-3、4，**直接执行任务 5、6**。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

- **任务 7、8**：线程和队列都满了，默认的 AbortPolicy 抛出 `RejectedExecutionException` ，信息中的 `pool size` 、 `active threads` 、 `queued tasks` 是排查线上问题的重要线索。
- **执行顺序**：后提交的任务 5、6 比排队的任务 3、4 先执行，线程池 **不保证按提交顺序执行**。

### 16.11.5 四种拒绝策略

| **策略** | **行为** | **适用场景** |
| --- | --- | --- |
| AbortPolicy（默认） | 抛出 RejectedExecutionException | 调用方需要知道任务没被接受，并自行处理（返回503、记录后重试） |
| CallerRunsPolicy | 由提交任务的线程自己执行这个任务 | 任务不能丢，并且可以接受提交方被拖慢，形成自然的背压 |
| DiscardPolicy | 直接丢弃，什么也不报 | 极少使用：丢了也无所谓、并且不需要知道的任务 |
| DiscardOldestPolicy | 丢弃队列中最老的任务，再尝试提交当前任务 | 只关心最新数据的场景，例如刷新行情；业务任务慎用 |

### 用 `java ThreadPoolFlowDemo caller` 改用 CallerRunsPolicy 再运行一次，从任务 6 开始的输出如下（前面

### 的行与上面相同）：

 任务`  6  `由`  order-pool-4  `执行 任务`  7  `由`  main  `执行

提交任务`  7  `后：线程数`  4 `，队列中`  0  `个 任务`  4  `由`  order-pool-2  `执行

 任务`  3  `由`  order-pool-1  `执行 提交任务`  8  `后：线程数`  4 `，队列中`  1  `个

 任务`  8  `由`  order-pool-3  `执行 线程池已关闭，共完成`  7  `个任务

### 任务 7 由提交它的 main 线程执行，main 在这 1 秒内无法提交任务 8，等它执行完，线程池已腾出空间。8

### 个任务全部完成，而 `getCompletedTaskCount()` 返回 7，因为任务 7 不是池中线程执行的。如果提交任务的 是 Tomcat 请求线程，这次 HTTP 请求会因此变慢。实际项目中也常自定义拒绝策略：记录日志和指标，再 把任务持久化到数据库或消息队列稍后重试。

**Java**

```
RejectedExecutionHandler logAndSave = (task, executor) -> {    log.warn("task rejected, poolSize={}, queueSize={}",
```

`             executor.getPoolSize(), executor.getQueue().size()); ` `     retryTaskStore.save(task);        `` //  `_持久化，等待补偿任务重新执行（示意）_

```
};
```

### 16.11.6 为什么不推荐 Executors 的工厂方法

### Executors 提供了一组创建线程池的便捷方法，但它们的默认参数在生产环境中埋着隐患：

| **工厂方法** | **实际参数** | **风险** |
| --- | --- | --- |
| `newFixedThreadPool(n)` | 核心 = 最大 = n， `LinkedBlockingQueue` 不指定容量 | 队列无界，任务无限堆积，最终OOM |
| `newSingleThreadExecutor()` | 核心 = 最大 = 1，同样是无界的 `LinkedBlockingQueue` | 同上 |

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

| **工厂方法** | **实际参数** | **风险** |
| --- | --- | --- |
| newCachedThreadPool() | 核心 0，最大 Integer.MAX\_VALUE ，SynchronousQueue ，空闲 60 秒回收 | 线程数无上限，突发流量时创建成千上万个线程 |
| newScheduledThreadPool(n) | 最大 Integer.MAX\_VALUE ， DelayedWorkQueue 无界 | 定时任务堆积 |

### SynchronousQueue 容量为 0，没有空闲线程时“放入队列”立即失败，于是马上创建新线程——任务提交得

### 多快，线程就创建得多快。下面用 -Xmx64m 把堆限制为 64 MB，演示 newFixedThreadPool 的无界队列：

**FixedPoolOomDemo.java** **Java**

import java.util.concurrent.ExecutorService; import java.util.concurrent.Executors;

import java.util.concurrent.ThreadPoolExecutor;

public class FixedPoolOomDemo { public static void main(String\[\] args) {

 ExecutorService pool = Executors.newFixedThreadPool(2); ThreadPoolExecutor tpe = (ThreadPoolExecutor) pool;

 System.out.println("队列类型：" + tpe.getQueue().getClass().getSimpleName() + "，剩余容量：" + tpe.getQueue().remainingCapacity()); int submitted = 0;

 try { while (true) {

 byte\[\] payload = new byte\[1024\]; _// 每个任务携带 1 KB 数据（例如订单 JSON）_ pool.execute(() -\> slowHandle(payload));

 if (++submitted % 20\_000 == 0) { System.out.println("已提交 " + submitted + " 个任务，队列积压 " + tpe.getQueue().size());

 } }

 } catch (OutOfMemoryError e) { _// 仅为演示才捕获 OOM，业务代码不要这样做_ int queued = tpe.getQueue().size();

 tpe.getQueue().clear(); _// 先释放积压的任务，腾出内存打印信息_ System.out.println("提交第 " + (submitted + 1) + " 个任务时：" + e + "，队列积压 " + queued);

 pool.shutdownNow(); }

 }

 static void slowHandle(byte\[\] payload) { try {

 Thread.sleep(1000); _// 处理得很慢：每个任务 1 秒_ } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 } }

### 执行 java -Xmx64m FixedPoolOomDemo ，运行结果：

队列类型：LinkedBlockingQueue，剩余容量：2147483647 已提交 20000 个任务，队列积压 19998

已提交 40000 个任务，队列积压 39998 已提交 60000 个任务，队列积压 59998

提交第 61423 个任务时：java.lang.OutOfMemoryError: Java heap space，队列积压 61420

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

队列剩余容量是 `Integer.MAX_VALUE` ，线程池从不拒绝任务，6 万多个任务连同它们引用的数据全部堆在内存 中，直到 OOM。线上的过程更隐蔽：下游变慢 → 队列缓慢增长 → 几小时后 Full GC 频繁、接口变慢 → 最 终 OOM，重启后队列中的任务全部丢失。

**最佳实践** **显式创建线程池**

1. 使用 `new ThreadPoolExecutor(...)` ：**有界队列** + **有意义的线程名** + **明确的拒绝策略**。《阿里巴巴 Java 开发手册》也把“线程池不允许使用 Executors 创建”列为强制规范。
2. **按业务隔离线程池**：发短信、导出报表、调用推荐服务各用各的，一个下游变慢只占满它自己的线程 池。这叫 **舱壁隔离（Bulkhead）**，名字来自船舱的防水隔板。
3. Spring 项目使用交给容器管理的 `ThreadPoolTaskExecutor` （第 57 章）。Spring Boot 自动配置的 `applicationTaskExecutor` 默认队列也是无界的，上线前要按业务调整。

### 16.11.7 线程池大小怎么定

没有放之四海而皆准的数字，但有估算的出发点：

- **CPU 密集型任务**（加解密、图片处理、复杂计算）：线程数约等于 CPU 核数（有时再加 1）。线程再多 也只能轮流使用这几个核心，徒增上下文切换。
- **I/O 密集型任务**（调用接口、查数据库、读写文件）：线程大部分时间在等待，可以多开。常用的估算公 式是：线程数 ≈ CPU 核数 × (1 + 平均等待时间 / 平均计算时间)。例如 8 核机器，每个任务计算 10 ms、等待 90 ms，线程数约为 8 × (1 + 9) = 80。

公式只是起点，最终要通过压测确定（第 59 章），并考虑下游的承受能力：线程池开到 200，但数据库连接 池只有 10 个连接，多出来的线程只会在等连接时排队。

### 16.11.8 正确关闭线程池

| **方法** | **行为** |
| --- | --- |
| `shutdown()` | 不再接收新任务，已提交的任务（包括队列中的）继续执行完 |
| `shutdownNow()` | 不再接收新任务，尝试中断正在执行的任务，并返回队列中尚未执行的任务列表 |
| `awaitTermination(time, unit)` | 阻塞等待线程池完全终止，超时返回 false |
| `close()` （JDK 19+） | 相当于 shutdown 之后一直等待所有任务结束，可以配合 try-with-resources 使用 |

推荐的关闭方式是“先礼后兵”：

**Java**

`void` `shutdownGracefully(ExecutorService pool) {` `     pool.shutdown();                                      `` // 1.  `_停止接收新任务_

```
    try {
        if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
```

 ` List<Runnable> dropped = pool.shutdownNow();  `` // 2.  `_等不及了，中断正在执行的任务_ `             log.warn("{} queued tasks were not executed", dropped.size()); `

```
        }
    } catch (InterruptedException e) {
        pool.shutdownNow();
        Thread.currentThread().interrupt();
```

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 } }

### shutdownNow() 依靠中断停止任务，任务吞掉了 InterruptedException 就停不下来。忘记关闭线程池时，非 守护的工作线程会让 JVM 无法退出；交给 Spring 容器管理的线程池会在应用关闭时自动关闭。

### 警告 submit 提交的任务，异常会被“吞掉”

### execute() 提交的任务抛出异常时，异常传播到工作线程，默认打印到标准错误输出，线程池补充一个

### 新线程。 submit() 提交的任务抛出异常时，异常被保存在返回的 Future 中——没有人调用 future.get() ，异常就悄无声息地消失了。练习 16-14 会让你排查一个“积分没有发放、却找不到任何 错误日志”的问题。后台任务要么在内部 try-catch 并记录日志，要么检查 Future 的结果。

### 调试训练 支付网关变慢，连商品详情页都打不开了

### 现象（Symptom）：大促期间，支付网关响应变慢。奇怪的是，连与支付无关的商品详情接口也开始 大量超时，部分请求直接返回 503；服务器 CPU 使用率却很低。

### 错误信息（Error Message）：下面用一个 4 线程、队列容量 4 的线程池模拟缩小版的 Tomcat，前 4 个请求调用一个 5 秒才响应、且没有设置超时的支付接口：

**PoolExhaustionDemo.java** **Java**

import java.util.concurrent.ArrayBlockingQueue; import java.util.concurrent.RejectedExecutionException;

import java.util.concurrent.ThreadPoolExecutor; import java.util.concurrent.TimeUnit;

import java.util.concurrent.atomic.AtomicInteger;

public class PoolExhaustionDemo { static final long START = System.currentTimeMillis();

 public static void main(String\[\] args) throws InterruptedException { _// 缩小版的“Tomcat”：4 个工作线程，最多 4 个请求排队_

 AtomicInteger seq = new AtomicInteger(); ThreadPoolExecutor tomcat = new ThreadPoolExecutor(4, 4, 0, TimeUnit.SECONDS, new ArrayBlockingQueue\<\>(4),

 r -\> new Thread(r, "http-nio-8080-exec-" + seq.incrementAndGet())); for (int i = 1; i \<= 10; i++) {

 String api = i \<= 4 ? "POST /api/orders/" + i + "/pay" _// 前 4 个是支付请求_ : "GET /api/products/" + i; _// 其余是查商品详情_ long arrivedAt = System.currentTimeMillis();

 try { tomcat.execute(() -\> {

 long waited = System.currentTimeMillis() - arrivedAt; if (api.startsWith("POST")) {

 PaymentClient.queryStatus(); _// 支付网关卡住，而且没有设置超时_ }

 log(api + " 完成，排队 " + waited + " ms"); });

 } catch (RejectedExecutionException e) { log(api + " 被拒绝，返回 503");

 } }

 tomcat.shutdown(); tomcat.awaitTermination(1, TimeUnit.MINUTES);

 }

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 static void log(String msg) { System.out.printf("\[%5d ms\] %s%n", System.currentTimeMillis() - START, msg); }

}

class PaymentClient { static void queryStatus() {

 try { Thread.sleep(5000); _// 模拟对方 5 秒才响应_ } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 } }

### 运行结果：

\[ 22 ms\] GET /api/products/9 被拒绝，返回 503 \[ 42 ms\] GET /api/products/10 被拒绝，返回 503

\[ 5055 ms\] POST /api/orders/1/pay 完成，排队 4 ms \[ 5055 ms\] POST /api/orders/3/pay 完成，排队 1 ms

\[ 5055 ms\] POST /api/orders/2/pay 完成，排队 1 ms \[ 5055 ms\] POST /api/orders/4/pay 完成，排队 0 ms

\[ 5056 ms\] GET /api/products/5 完成，排队 5035 ms \[ 5056 ms\] GET /api/products/6 完成，排队 5035 ms

\[ 5057 ms\] GET /api/products/7 完成，排队 5036 ms \[ 5057 ms\] GET /api/products/8 完成，排队 5036 ms

### 程序运行期间执行 jstack ，4 个工作线程的栈完全相同（节选其中一个）：

"http-nio-8080-exec-1" #29 \[313400\] prio=5 os\_prio=0 cpu=0.00ms elapsed=2.52s ... java.lang.Thread.State: TIMED\_WAITING (sleeping)

at java.lang.Thread.sleep0(java.base@21.0.12.1/Native Method) at java.lang.Thread.sleep(java.base@21.0.12.1/Thread.java:509)

at PaymentClient.queryStatus(PoolExhaustionDemo.java:44) at PoolExhaustionDemo.lambda$main$1(PoolExhaustionDemo.java:24)

### 可能原因（Possible Causes）：1. 某个下游依赖变慢，占满了所有工作线程；2. 死锁导致线程卡住；

3. 应用本身 CPU 计算过重；4. 数据库连接池耗尽，线程都在等连接。

### 排查过程（Investigation）：1. CPU 低、请求慢，说明线程在等待而不是计算，排除原因 3；2.

jstack 中没有 Found one Java-level deadlock ，排除原因 2；3. 统计 http-nio-8080-exec-\* 线程的栈 顶，发现全部停在 PaymentClient.queryStatus ；4. 结论：工作线程全被慢接口占住，只要 10 毫秒的 商品请求也要排队 5 秒，队列满后直接被拒绝。真实 Tomcat 线程卡在网络读取上时显示为 RUNNABLE（16.3.3 节），判断依据同样是栈顶方法。

### 根本原因（Root Cause）：外部调用 没有设置超时，并且与其他接口 共用同一个线程池，一个下游的 故障通过耗尽线程池扩散成了整个服务的故障。

### 修复（Fix）：

**Java**

_// 1. 所有外部调用都必须设置连接超时和读取超时（第 57 章用 RestClient 配置）_ _// 2. 慢调用隔离到独立的线程池，或者用 Semaphore 限制并发数，不让它占满 Tomcat 线程_ private final Semaphore paymentPermits = new Semaphore(20);

### 预防（Prevention）：任何网络调用都要设置超时；对重要依赖做舱壁隔离和熔断降级（第 58 章）； 监控线程池的活跃线程数和队列长度，接近上限时告警（第 54 章）。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

| **16.12 Future 与 CompletableFuture**  |  | **MUST KNOW** |
| --- | --- | --- |
| **16.12.1 Future：异步结果的“提货单”** | **16.12.1 Future：异步结果的“提货单”** | **16.12.1 Future：异步结果的“提货单”** |
| 向线程池 submit 一个 Callable，会立即拿到一个  | **Future** | ，它代表一个“将来才会有的结果”，就像蛋糕店 |

### 给你的提货单：

**Java**

Future\<Integer\> future = pool.submit(() -\> stockClient.query(1001L)); _// ……当前线程可以先做别的事_

Integer stock = future.get(500, TimeUnit.MILLISECONDS); _// 最多等 500 ms，超时抛 TimeoutException_

### Future 的局限也很明显： get() 只能阻塞等待；没有“完成后自动执行下一步”的回调；多个 Future 之间

### 无法组合（“等这三个都完成”“谁先完成用谁”）；异常处理也很笨拙。JDK 8 引入的 CompletableFuture 解决了这些问题，它既实现了 Future，又实现了表示“异步计算阶段”的 CompletionStage 接口，可以把多个异步步骤像流水线一样串起来。

## 16.12.2 CompletableFuture 的核心用法

### 下面的程序依次演示创建、转换、组合、聚合、异常处理和超时。所有任务都提交到一个名为 cf-pool 的自

### 定义线程池，日志中带有毫秒时间戳和线程名，方便观察哪些任务在并行执行：

**CompletableFutureDemo.java** **Java**

import static java.util.concurrent.CompletableFuture.supplyAsync;

import java.math.BigDecimal; import java.util.concurrent.ArrayBlockingQueue;

import java.util.concurrent.CompletableFuture; import java.util.concurrent.ExecutorService;

import java.util.concurrent.ThreadPoolExecutor; import java.util.concurrent.TimeUnit;

import java.util.concurrent.atomic.AtomicInteger;

public class CompletableFutureDemo { static final long START = System.currentTimeMillis();

 public static void main(String\[\] args) throws InterruptedException { AtomicInteger seq = new AtomicInteger();

 ExecutorService pool = new ThreadPoolExecutor(4, 4, 0, TimeUnit.SECONDS, new ArrayBlockingQueue\<\>(100),

 r -\> new Thread(r, "cf-pool-" + seq.incrementAndGet()));

 _// 1. supplyAsync 异步执行；thenApply 转换结果；thenAccept 消费结果_ supplyAsync(() -\> call("查询商品名", 100, "iPhone 15"), pool)

 .thenApply(name -\> name + "（256G）") .thenAccept(name -\> log("1. 展示：" + name))

 .join();

 _// 2. thenCompose：第二步依赖第一步的结果（先查用户，再查他的优惠券）_ String coupon = supplyAsync(() -\> call("查询当前用户", 100, 1001L), pool) .thenCompose(userId -\> supplyAsync(

 () -\> call("查询用户 " + userId + " 的优惠券", 100, "满100减10"), pool))

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 .join(); log("2. thenCompose 结果：" + coupon);

 _// 3. thenCombine：两个互不依赖的任务并行执行，都完成后合并结果_ CompletableFuture\<BigDecimal\> price =

 supplyAsync(() -\> call("查询价格", 200, new BigDecimal("5999.00")), pool); CompletableFuture\<Integer\> stock = supplyAsync(() -\> call("查询库存", 300, 42), pool); log("3. thenCombine 结果：" + price.thenCombine(stock, (p, s) -\> p + " 元，库存 " + s) .join());

 _// 4. anyOf：两家物流同时报价，谁先返回用谁_ CompletableFuture\<String\> a = supplyAsync(() -\> call("物流A报价", 300, "A：12元"), pool); CompletableFuture\<String\> b = supplyAsync(() -\> call("物流B报价", 150, "B：10元"), pool); log("4. anyOf 结果：" + CompletableFuture.anyOf(a, b).join());

 _// 5. exceptionally：出错时返回兜底值；handle：同时拿到结果和异常_ String review = supplyAsync(() -\> callAndFail("查询评价"), pool) .exceptionally(ex -\> {

 log("5. 捕获 " + ex.getClass().getSimpleName() + "，原因：" + ex.getCause().getMessage()); return "暂无评价";

 }).join(); String tag = supplyAsync(() -\> call("查询标签", 50, "新品"), pool) .handle((result, ex) -\> ex == null ? result : "无标签") .join();

 log("5. exceptionally 结果：" + review + "；handle 结果：" + tag);

 _// 6. orTimeout：超时后以 TimeoutException 结束；completeOnTimeout：超时后用默认值_ String rec = supplyAsync(() -\> call("慢服务-推荐", 1000, "推荐列表"), pool) .orTimeout(300, TimeUnit.MILLISECONDS)

 .exceptionally(ex -\> "降级（" + ex.getClass().getSimpleName() + "）") .join();

 String ad = supplyAsync(() -\> call("慢服务-广告", 1000, "广告"), pool) .completeOnTimeout("默认广告", 300, TimeUnit.MILLISECONDS) .join();

 log("6. orTimeout 结果：" + rec + "；completeOnTimeout 结果：" + ad);

 pool.shutdown(); _// 已提交的慢任务仍会执行完_ pool.awaitTermination(5, TimeUnit.SECONDS);

 }

 static \<T\> T call(String what, long millis, T result) { log("开始" + what);

 try { Thread.sleep(millis);

 } catch (InterruptedException e) { Thread.currentThread().interrupt();

 } log("完成" + what);

 return result; }

 static String callAndFail(String what) { log("开始" + what);

 throw new IllegalStateException("评价服务不可用"); }

 static void log(String msg) { System.out.printf("\[%4d ms\] %-9s %s%n", System.currentTimeMillis() - START, Thread.currentThread().getName(), msg);

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 } }

### 运行结果（时间戳每次略有不同）：

\[ 21 ms\] cf-pool-1 开始查询商品名 \[ 149 ms\] cf-pool-1 完成查询商品名

\[ 150 ms\] cf-pool-1 1. 展示：iPhone 15（256G） \[ 153 ms\] cf-pool-2 开始查询当前用户

\[ 258 ms\] cf-pool-2 完成查询当前用户 \[ 268 ms\] cf-pool-3 开始查询用户 1001 的优惠券

\[ 384 ms\] cf-pool-3 完成查询用户 1001 的优惠券 \[ 384 ms\] main 2. thenCompose 结果：满100减10

\[ 386 ms\] cf-pool-1 开始查询库存 \[ 389 ms\] cf-pool-4 开始查询价格

\[ 602 ms\] cf-pool-4 完成查询价格 \[ 697 ms\] cf-pool-1 完成查询库存

\[ 704 ms\] main 3. thenCombine 结果：5999.00 元，库存 42 \[ 706 ms\] cf-pool-2 开始物流A报价

\[ 706 ms\] cf-pool-3 开始物流B报价 \[ 868 ms\] cf-pool-3 完成物流B报价

\[ 868 ms\] main 4. anyOf 结果：B：10元 \[ 869 ms\] cf-pool-4 开始查询评价

\[ 870 ms\] cf-pool-4 5. 捕获 CompletionException，原因：评价服务不可用 \[ 871 ms\] cf-pool-1 开始查询标签

\[ 930 ms\] cf-pool-1 完成查询标签 \[ 930 ms\] main 5. exceptionally 结果：暂无评价；handle 结果：新品

\[ 931 ms\] cf-pool-3 开始慢服务-推荐 \[1008 ms\] cf-pool-2 完成物流A报价

\[1241 ms\] cf-pool-4 开始慢服务-广告 \[1552 ms\] main 6. orTimeout 结果：降级（TimeoutException）；completeOnTimeout 结果：默认广告 \[1942 ms\] cf-pool-3 完成慢服务-推荐

\[2254 ms\] cf-pool-4 完成慢服务-广告

### 按编号对照输出：

1. **supplyAsync(supplier, executor)** 把有返回值的任务交给指定线程池（无返回值用 runAsync ）；

### thenApply 转换结果，相当于 Stream 的 map ； thenAccept 消费结果； join() 等待整个链条完成。

2. **thenCompose** 用于“下一步本身也是异步调用，并且依赖上一步的结果”，相当于 flatMap ；写成 thenApply 会得到嵌套的 CompletableFuture\<CompletableFuture\<String\>\> 。
3. **thenCombine** 合并两个 **互不依赖** 的任务：价格和库存同时开始，约 300 ms 完成，而不是 500 ms。等 待更多任务用 **allOf** （16.15.1 节）。
4. **anyOf** 在任一任务完成时完成，返回 Object 。物流 A 在 1008 ms 才完成：**anyOf 不会取消其他任务**。
5. **exceptionally** 只在异常时调用，返回兜底值； **handle** 总会调用，同时拿到结果和异常； **whenComplete**

### 只观察、不改变结果。异常被包装成 CompletionException ，用 getCause() 取出原因。

6. **orTimeout** （JDK 9+）超时后以 TimeoutException 结束； **completeOnTimeout** 超时后用默认值正常结 束。最后两行说明：**超时只是调用方不再等待，后台任务并没有停止**，“慢服务-推荐”在 1942 ms 才执 行完，一直占着线程。

| **类别** | **方法** | **说明** |
| --- | --- | --- |
| 创建 | supplyAsync 、 runAsync | 有返回值 / 无返回值；**第二个参数传自定义线程池** |

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

| **类别** | **方法** | **说明** |
| --- | --- | --- |
| 转换与消费 | `thenApply` 、 `thenAccept` 、`thenRun` | 对上一步结果进行转换 / 消费 / 不关心结果 |
| 组合 | `thenCompose` 、 `thenCombine` | 有依赖的串联 / 无依赖的合并 |
| 聚合 | `allOf` 、 `anyOf` | 全部完成 / 任一完成 |
| 异常 | `exceptionally` 、 `handle` 、`whenComplete` | 兜底 / 统一处理结果与异常 / 只观察 |
| 超时 | `orTimeout` 、 `completeOnTimeout` | 超时抛异常 / 超时用默认值 |
| 获取结果 | `join()` 、 `get()` | join 抛非受检的 CompletionException；get 抛受检的ExecutionException |

回调在哪个线程执行？第 5 步的 `exceptionally` 运行在完成上一步的 cf-pool-4 上；如果注册回调时上一步 已经完成，回调就在调用者线程中立即执行。需要明确指定时，使用 `thenApplyAsync(fn, pool)` 这类带 Async 后缀、传入线程池的版本。

### 16.12.3 为什么必须使用自定义线程池

`supplyAsync(supplier)` 不传线程池时，任务交给 `ForkJoinPool.commonPool()` ，它有三个问题：**线程少**，默 认并行度是“CPU 核数 - 1”，作者的 24 核电脑上是 23，2 核容器里只有 1（并行度小于 2 时， CompletableFuture 干脆不用公共池，而是为每个任务新建一个线程，线程数同样失去控制）；**全 JVM 共** **享**，并行流和其他库也在用它，一个阻塞的 HTTP 调用就会占住一个公共线程；**无法定制**，不能设置队列上 限、拒绝策略和线程名。

**警告** **后端代码中的 CompletableFuture 必须指定线程池** 业务中的异步任务几乎都包含 I/O，而 commonPool 是为 CPU 密集的分治计算设计的。规则：**每一个** `supplyAsync` **、** `runAsync` **、** `xxxAsync` **都传入按业务创建的自定义线程池**，使用有界队列并为线程命 名。由于超时不会中断任务，下游调用本身也必须设置超时（第 57 章的 RestClient 配置）。

**常见错误** **异步任务的异常没人处理** 错误写法： `CompletableFuture.runAsync(() -> pointService.addPoints(orderId), pool);` ，调用后既 不 `join()` ，也没有 `exceptionally` 或 `whenComplete` 。

后果：任务失败时，异常被保存在这个没人引用的 CompletableFuture 里，日志中没有任何痕迹，与

16.11.8 节 `submit` 吞掉异常的问题一样。 正确写法：在链条末尾处理异常， `runAsync(..., pool).whenComplete((v, ex) -> { if (ex != null)` `log.error("add points failed, orderId={}", orderId, ex); });` ，或者在任务内部 try-catch 并记录 日志。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### 16.13 ThreadLocal：线程私有的储物柜 MUST KNOW

### 16.13.1 是什么，为什么需要

用户登录后，Service 判断订单归属、审计日志记录操作人，各层代码都需要“当前用户是谁”。把 `userId` 作为参数一路传到最底层，每个方法签名都要多一个参数。

**ThreadLocal（线程局部变量）** 为 **每个线程** 保存一份独立的变量副本：请求开始时把当前用户放进去，这个 线程后续执行的代码都能直接取出，其他线程看到的是它们自己的值。主要方法有 `set(value)` 、 `get()` 、 `remove()` 和指定初始值的 `ThreadLocal.withInitial(supplier)` 。

**通俗理解** **健身房的储物柜** 健身房有一整排储物柜，每位会员拿着自己的手环只能打开属于自己的那一格，看不到别人的东西—— 这就是“每个线程一份”。但储物柜是会被下一位会员接着使用的：如果你离开时没有把东西取走，下 一个分到这个柜子的人打开一看，里面是你的钱包。

回到技术：Tomcat 的工作线程会被不同的请求反复复用（16.2.1 节），ThreadLocal 中的值属于 **线程** 而不是 **请求**。请求结束时不清理，下一个请求就会读到上一个请求留下的数据。

### 16.13.2 后端中的典型用途

- **用户上下文**：过滤器解析出登录用户后存入 ThreadLocal，16.13.4 节的 `UserContext` 是最简版本。
- **Spring Security 的 SecurityContextHolder**：默认基于 ThreadLocal，任何地方都能取到当前认证信 息（第 40 章）。
- **日志 MDC**：把 traceId 放入 MDC（Mapped Diagnostic Context），同一请求的日志自动带上它（第 36 章）。
- **Spring 事务**： `@Transactional` 把数据库连接绑定到当前线程（第 39 章），所以新线程中的代码不在原 来的事务里。
- **PageHelper 分页**： `PageHelper.startPage()` 把分页参数放进 ThreadLocal，供紧随其后的查询使用 （第 38 章）。

### 16.13.3 原理：数据存放在线程对象里

直觉上，ThreadLocal 像一个“以线程为 key 的 Map”。实际实现正好相反：**每个 Thread 对象内部都有一** **个** `threadLocals` **字段**，类型是 ThreadLocal 的内部类 ThreadLocalMap；这个 Map 的 key 是 ThreadLocal 对象本身，value 是你放进去的值。JDK 21 中 `get()` 的核心逻辑如下：

`JDK 21 java.lang.ThreadLocal`**（节选，略有简化）** **Java** `private` `T` `get(Thread t) {`

 ` ThreadLocalMap map = getMap(t);                   `` //  `_取出线程_`  t  `_自己的_`  threadLocals ` `if (map != null) {`

`         ThreadLocalMap.Entry e = map.getEntry(this);  `` //  `_以当前_`  ThreadLocal  `_对象为_`  key  `_查找_ `if (e != null) {`

```
            return (T) e.value;        }
    }
```

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 return setInitialValue(t); _// 没有值：使用 withInitial 的初始值_ }

### Entry：key 弱引用 USER

### value = alice

### threadLocals

### Thread exec-1

### ThreadLocalMap

### Entry：key 弱引用 TRACE\_ID

### value = 7f3a9c

|  | threadLocals | Entry：key 弱引用 USER |
| --- | --- | --- |
| Thread exec-2 | Thread exec-2 | Thread exec-2 |
|  | ThreadLocalMap | value = bob |

### 因为数据存放在各个线程自己的 Map 里，线程之间天然隔离，读写都不需要加锁。ThreadLocalMap 的 Entry 继承自 WeakReference\<ThreadLocal\<?\>\> ：key 是弱引用，value 是强引用。

## 16.13.4 线程池中的脏数据与内存泄漏

### 下面的程序先用两个线程验证隔离性，再用一个只有 1 个线程的线程池模拟“Tomcat 线程被下一个请求复

### 用”：

**ThreadLocalDemo.java** **Java**

import java.util.concurrent.ArrayBlockingQueue; import java.util.concurrent.ExecutorService;

import java.util.concurrent.ThreadPoolExecutor; import java.util.concurrent.TimeUnit;

public class ThreadLocalDemo { public static void main(String\[\] args) throws InterruptedException { _// 1. 线程隔离：两个线程各自 set，各自读到自己的值_

 Thread t1 = new Thread(() -\> handle("alice", false), "http-nio-8080-exec-1"); Thread t2 = new Thread(() -\> handle("bob", false), "http-nio-8080-exec-2"); t1.start();

 t2.start(); t1.join();

 t2.join();

 _// 2. 线程复用：只有 1 个线程的线程池，模拟 Tomcat 线程处理完一个请求再处理下一个_ ExecutorService tomcat = new ThreadPoolExecutor(1, 1, 0, TimeUnit.SECONDS, new ArrayBlockingQueue\<\>(10), r -\> new Thread(r, "http-nio-8080-exec-9")); System.out.println("--- 不调用 remove() ---");

 tomcat.execute(() -\> handle("carol", false)); tomcat.execute(() -\> handle(null, false)); _// 匿名请求：没有登录信息_ tomcat.execute(() -\> System.out.println("--- 在 finally 中调用 remove() ---")); tomcat.execute(() -\> handle("dave", true));

 tomcat.execute(() -\> handle(null, true)); tomcat.shutdown();

 tomcat.awaitTermination(5, TimeUnit.SECONDS); }

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 _/\*\* 模拟一次请求：过滤器解析出登录用户，Service 读取当前用户 \*/_ static void handle(String loginUser, boolean removeAfterRequest) { try {

 if (loginUser != null) { UserContext.set(loginUser); _// 过滤器：token 有效，保存当前用户_ }

 sleep(100); _// 模拟业务处理_ System.out.println(Thread.currentThread().getName() + "：请求携带的用户 = " + loginUser + "，UserContext 中的用户 = " + UserContext.get()); } finally {

 if (removeAfterRequest) { UserContext.clear(); _// 请求结束，清理当前线程的数据_ }

 } }

 static void sleep(long millis) { try {

 Thread.sleep(millis); } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 } }

| final class | UserContext { |
| --- | --- |
| private | static final ThreadLocal\<String\> CURRENT\_USER = new ThreadLocal\<\>(); |
| private | UserContext() { |
|  } |  |
| static | void set(String username) { |

 CURRENT\_USER.set(username); }

 static String get() { return CURRENT\_USER.get();

 }

 static void clear() { CURRENT\_USER.remove();

 } }

### 运行结果：

http-nio-8080-exec-2：请求携带的用户 = bob，UserContext 中的用户 = bob http-nio-8080-exec-1：请求携带的用户 = alice，UserContext 中的用户 = alice --- 不调用 remove() --- http-nio-8080-exec-9：请求携带的用户 = carol，UserContext 中的用户 = carol http-nio-8080-exec-9：请求携带的用户 = null，UserContext 中的用户 = carol --- 在 finally 中调用 remove() --- http-nio-8080-exec-9：请求携带的用户 = dave，UserContext 中的用户 = dave http-nio-8080-exec-9：请求携带的用户 = null，UserContext 中的用户 = null

### 前两行说明了隔离性。第 5 行是一次真实的事故：没有登录的匿名请求，读到了上一个请求的用户 carol，如 果据此查询“我的订单”，就泄露了 carol 的数据。在 finally 中调用 remove() 后，问题消失。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

**脏数据** 之外还有 **内存泄漏**：线程池中的线程长期存活，ThreadLocalMap 一直强引用着 value。如果 value 较大（例如权限列表、查询结果），200 个 Tomcat 线程各挂一份，就永远无法回收。key 的弱引用只在 ThreadLocal 对象本身不再被引用时起作用：key 被回收变成 null，value 却要等这个线程以后调用 `get` 、 `set` 、 `remove` 时碰巧扫描到才清理。而实际项目中 ThreadLocal 通常是 `static final` 的，key 永远不会被 回收——**弱引用救不了你，** `remove()` **才能**。

**调试训练** **用户反馈“我的订单”里出现了别人的订单** **现象（Symptom）**：少数用户反馈，退出登录后访问“我的订单”页面，偶尔能看到别人的订单；刷 新几次后又正常了。测试环境无法复现。

**错误信息（Error Message）**：没有异常。在日志中按线程名检索，发现同一个线程先后处理了两个请 求：

`http-nio-8080-exec-9`：请求携带的用户`  = carol `，` UserContext  `中的用户`  = carol ` `http-nio-8080-exec-9`：请求携带的用户`  = null `，` UserContext  `中的用户`  = carol `

**可能原因（Possible Causes）**：1. 用户信息缓存的 key 设计错误；2. 单例 Bean 中保存了“当前用 户”字段；3. ThreadLocal 在请求结束时没有清理，被线程复用带到了下一个请求。 **排查过程（Investigation）**：1. 日志中加入线程名后，发现出错的请求总是与上一个用户的请求由同一 个线程处理，指向原因 3；2. 搜索 `UserContext.set` ：拦截器在 token 有效时才 set，token 为空时直 接放行；3. 搜索 `UserContext.clear` ：只在正常结束的分支调用，异常和匿名请求都遗漏了；4. 用只有 1 个线程的线程池稳定复现。测试环境线程多、请求少，同一线程很少被连续复用，所以复现不了。 **根本原因（Root Cause）**：ThreadLocal 的值属于线程而不是请求；Tomcat 线程被复用，未清理的旧 值“串”到了下一个请求。

**修复（Fix）**：

**Java**

` //  `_在过滤器或拦截器这一层成对地设置和清理，清理放在_`  finally  `_中_ `try` {

```
    if (user != null) {
        UserContext.set(user);
    }
    chain.doFilter(request, response);
```

} `finally` { `     UserContext.clear();           `` //  `_无论成功、失败、匿名，都要清理_

```
}
```

**预防（Prevention）**： `set` 和 `remove` 必须出现在同一层代码中，并用 try-finally 配对；优先使用框 架提供的上下文（SecurityContextHolder 由 Spring Security 的过滤器负责清理）；自己写的 MDC、 UserContext 都要检查清理逻辑；编写测试时把线程池大小设为 1，让线程复用问题必然暴露。

**最佳实践** **ThreadLocal 使用守则**

1. 声明为 `private static final` ，用一个工具类（如 UserContext）封装 set/get/clear，不要把 ThreadLocal 对象到处传递。
2. **谁设置，谁清理**：在请求入口处 set，在同一处的 finally 中 remove。
3. 只放小而必要的数据（用户 id、traceId），不要放大对象或缓存。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

4. **ThreadLocal 不会传递给其他线程**：在 `supplyAsync` 、 `@Async` 的任务中 `UserContext.get()` 只能 得到 null（练习 16-16）。应在提交前取出值作为参数传入，或用第 57 章的 TaskDecorator。 `InheritableThreadLocal` 只在创建子线程时复制一次，对早已创建好的线程池线程无效。

**版本说明** **Scoped Values**

**作用域值（Scoped Values）** 在 JDK 21 中还是预览特性，到 JDK 25 才成为正式特性。它让一个值只 在某段代码的执行范围内有效，离开范围自动失效，不可修改，也不需要手动清理，更适合与 16.14 节 的虚拟线程配合。本书基于 JDK 21，正文仍以 ThreadLocal 为准。

### 16.14 虚拟线程 ADVANCED

### 16.14.1 平台线程的瓶颈

到目前为止用的都是 **平台线程（Platform Thread）**：每个 Java 线程对应一个操作系统线程，是“重”资 源，同时运行几千个已经很吃力。而一个耗时 100 ms 的请求，真正占用 CPU 的可能只有 5 ms，其余时间 线程在等待 I/O，却一直被占着。所以在“一个请求一个线程”的模型下，**线程数而不是 CPU** 往往先成为瓶 颈。

### 16.14.2 虚拟线程是什么

**虚拟线程（Virtual Thread）** 在 JDK 21 中成为正式特性（JEP 444），是由 JVM 管理的轻量级线程：大量

虚拟线程运行在少量 **载体线程（Carrier Thread）** 上，载体线程是平台线程，由专用的 ForkJoinPool 管 理，数量默认等于 CPU 核数。虚拟线程执行阻塞操作（sleep、Socket 读写、 `BlockingQueue.take` 、等待 ReentrantLock 等）时，JVM 把它从载体线程上 **卸载（Unmount）**，栈保存到堆中，载体线程去运行别的 虚拟线程；I/O 完成后再 **挂载（Mount）** 回来继续执行。创建一个虚拟线程的成本与创建普通对象相近，同 时存在上百万个也没有问题。

| 虚拟线程 1 | 虚拟线程 3 至 10000 | 虚拟线程 2 |
| --- | --- | --- |
|  | 已卸载，等待 I/O |  |
| 已挂载，正在执行 | 栈保存在堆中 | 已挂载，正在执行 |

栈保存在堆中

I/O 完成后重新挂载

载体线程 1 载体线程 2

操作系统线程 操作系统线程

| Java 后端开发完整自学教材 · 第一卷（下） | 第 16 章 Java 并发编程基础 |
| --- | --- |
| **16.14.3 使用方式与效果** |  |
| **VirtualThreadDemo.java** | **Java** |

| import |  java.util.concurrent.ExecutorService; |  |
| --- | --- | --- |
| import |  java.util.concurrent.Executors; |  |
| import |  java.util.stream.IntStream; |  |
| public class | VirtualThreadDemo { |  |
| static | final int TASKS = 5\_000;  | _// 5000 个请求_ |
| static | final long IO\_MILLIS = 500;  | _// 每个请求等待下游服务 500 ms_ |
| public | static void main(String\[\] args) throws |  InterruptedException { |

 Thread vt = Thread.ofVirtual().name("vt-demo").start(() -\> System.out.println("虚拟线程：" + Thread.currentThread())); vt.join();

 _// 方式一：200 个平台线程（相当于 Tomcat 默认的最大线程数）_ _// 任务总数固定，这里用 newFixedThreadPool 只为对比；生产代码请显式创建 ThreadPoolExecutor_ ExecutorService platformPool = Executors.newFixedThreadPool(200); System.out.println("平台线程池（200 线程）耗时：" + run(platformPool) + " ms");

 _// 方式二：每个任务一个新的虚拟线程_ ExecutorService virtualExecutor = Executors.newVirtualThreadPerTaskExecutor(); System.out.println("虚拟线程（每任务一个）耗时：" + run(virtualExecutor) + " ms"); }

 static long run(ExecutorService executor) { long start = System.currentTimeMillis();

 try (executor) { _// JDK 19+：close() 会等待所有任务结束_ IntStream.range(0, TASKS).forEach(i -\> executor.submit(() -\> { Thread.sleep(IO\_MILLIS); _// 模拟阻塞式 I/O，例如调用 HTTP 接口_ return i;

 })); }

 return System.currentTimeMillis() - start; }

}

### 运行结果：

虚拟线程：VirtualThread\[#29,vt-demo\]/runnable@ForkJoinPool-1-worker-1

| 平台线程池（200 线程）耗时： | 12741 ms |  |  |  |
| --- | ---: | --- | --- | --- |
| 虚拟线程（每任务一个）耗时： | 540 ms |  |  |  |
| @ForkJoinPool-1-worker-1 |  表示这个虚拟线程此刻挂载在 1 号载体线程上。200 个平台线程处理 5000 个等 |  |  |  |

### 待 500 ms 的任务，要分 25 批，约 12.7 秒；每个任务一个虚拟线程，几乎同时开始等待，约 0.5 秒完成。

### 创建虚拟线程有三种写法： Thread.ofVirtual().start(task) 、 Thread.startVirtualThread(task) 和最常用 的 Executors.newVirtualThreadPerTaskExecutor() 。

## 16.14.4 适用场景与注意事项

- **只对 I/O 密集型任务有效**，不会让计算变快。
- **不要池化虚拟线程**，每个任务创建一个新的即可。需要限制并发（例如保护只有 10 个连接的数据库连接 池）时，用 16.10.7 节的 Semaphore。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

- **JDK 21 中的“钉住”问题**：虚拟线程在 synchronized 代码块或方法内阻塞时（在本地方法中阻塞时也 一样）无法卸载，载体线程被 **钉住（Pinning）**，大量这样阻塞会占满载体线程。在 JDK 21 上，长时间 阻塞的临界区优先用 ReentrantLock。
- **ThreadLocal 依然可用**，但每个虚拟线程各有一份，上百万个虚拟线程会成倍放大其中大对象的内存占 用。
- **排查方式不同**：传统的 jstack 转储不包含虚拟线程，要用 `jcmd <pid> Thread.dump_to_file -`

`format=json <`文件名\> 。

**版本说明** **虚拟线程的版本演进与 Spring Boot 支持**

虚拟线程在 JDK 19、20 中是预览特性，JDK 21 转正，JDK 24 通过 JEP 491 解决了 synchronized 导 致的钉住问题。Spring Boot 3.2 起，在 JDK 21 上配置 `spring.threads.virtual.enabled=true` ， Tomcat 会用虚拟线程处理请求， `@Async` 等执行器也改用虚拟线程。它能提升 I/O 密集型接口的并发能 力，但不会增加数据库连接数，慢 SQL 依然是慢 SQL（第 57 章）。

### 16.15 后端实战：在 MiniMall 中正确使用并发 MUST KNOW

### 16.15.1 商品详情页并行聚合

商品详情页需要基本信息、价格、库存和评价摘要，分别来自四个下游服务。串行调用的耗时是四者之和；它

们互不依赖，并行调用后耗时降为最慢的那一个。

基本信息 约 50 ms

价格服务 约 100 ms

GET /api/products/1001 allOf 汇总 请求线程 组装 ProductDetailResponse

库存服务 约 80 ms

评价服务 约 120 ms，超过 200 ms 降级

`ProductDetailDemo.java` **Java**

```
import static java.util.concurrent.CompletableFuture.supplyAsync;
import java.math.BigDecimal;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.CompletableFuture;import java.util.concurrent.CompletionException;
```

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

import java.util.concurrent.Executor; import java.util.concurrent.ThreadPoolExecutor;

import java.util.concurrent.TimeUnit; import java.util.concurrent.atomic.AtomicInteger;

import java.util.function.Supplier;

public class ProductDetailDemo { public static void main(String\[\] args) {

 AtomicInteger seq = new AtomicInteger(); ThreadPoolExecutor detailPool = new ThreadPoolExecutor(8, 16, 60, TimeUnit.SECONDS, new ArrayBlockingQueue\<\>(200),

 r -\> new Thread(r, "detail-pool-" + seq.incrementAndGet()), new ThreadPoolExecutor.CallerRunsPolicy());

 ProductDetailService service = new ProductDetailService(new RemoteClients(), detailPool);

 timed("串行聚合 1001", () -\> service.getDetailSerially(1001L)); timed("并行聚合 1001", () -\> service.getDetail(1001L));

 timed("并行聚合 1002（评价服务卡住）", () -\> service.getDetail(1002L)); timed("并行聚合 1003（评价服务报错）", () -\> service.getDetail(1003L)); System.out.println("此时线程池中仍有 " + detailPool.getActiveCount() + " 个线程在忙"); detailPool.shutdown();

 }

 static void timed(String label, Supplier\<ProductDetailResponse\> action) { long start = System.currentTimeMillis();

 ProductDetailResponse detail = action.get(); long cost = System.currentTimeMillis() - start;

 System.out.printf("%s：%d ms%n %s%n", label, cost, detail); }

}

record ProductDetailResponse(Long id, String name, BigDecimal price, int stock, String review) { }

class ProductDetailService { private final RemoteClients clients;

 private final Executor executor; _// 详情页专用线程池（构造器注入）_

 ProductDetailService(RemoteClients clients, Executor executor) { this.clients = clients;

 this.executor = executor; }

 _/\*\* 串行：总耗时 ≈ 四次调用之和 \*/_ ProductDetailResponse getDetailSerially(Long id) {

 return new ProductDetailResponse(id, clients.name(id), clients.price(id), clients.stock(id), clients.review(id));

 }

 _/\*\* 并行：总耗时 ≈ 最慢的一次调用；评价是非核心数据，失败或超时就降级 \*/_ ProductDetailResponse getDetail(Long id) {

 CompletableFuture\<String\> name = supplyAsync(() -\> clients.name(id), executor); CompletableFuture\<BigDecimal\> price = supplyAsync(() -\> clients.price(id), executor); CompletableFuture\<Integer\> stock = supplyAsync(() -\> clients.stock(id), executor); CompletableFuture\<String\> review = supplyAsync(() -\> clients.review(id), executor) .orTimeout(200, TimeUnit.MILLISECONDS) _// 评价最多等 200 ms_ .exceptionally(ex -\> fallbackReview(id, ex));

 return CompletableFuture.allOf(name, price, stock, review) .thenApply(v -\> new ProductDetailResponse(id, name.join(), price.join(), stock.join(), review.join()))

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 .orTimeout(1, TimeUnit.SECONDS) _// 整体兜底：最多等 1 秒_ .join();

 }

 private String fallbackReview(Long id, Throwable ex) { Throwable cause = ex instanceof CompletionException ? ex.getCause() : ex; System.out.println(" \[WARN\] 商品 " + id + " 评价降级：" + cause); return "暂无评价";

 } }

_/\*\* 模拟四个下游服务（真实项目中是 HTTP 调用或数据库查询） \*/_ class RemoteClients {

 String name(Long id) { pause(50);

 return "机械键盘 K" + id; }

 BigDecimal price(Long id) { pause(100);

 return new BigDecimal("399.00"); }

 int stock(Long id) { pause(80);

 return 120; }

 String review(Long id) { if (id.equals(1002L)) {

 pause(2000); _// 评价服务卡住 2 秒_ }

 if (id.equals(1003L)) { throw new IllegalStateException("评价服务返回 500"); }

 pause(120); return "好评率 98%";

 }

 private static void pause(long millis) { try {

 Thread.sleep(millis); } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 } }

### 运行结果：

串行聚合 1001：391 ms ProductDetailResponse\[id=1001, name=机械键盘 K1001, price=399.00, stock=120, review=好评率 98%\] 并行聚合 1001：137 ms

 ProductDetailResponse\[id=1001, name=机械键盘 K1001, price=399.00, stock=120, review=好评率 98%\] \[WARN\] 商品 1002 评价降级：java.util.concurrent.TimeoutException 并行聚合 1002（评价服务卡住）：207 ms

 ProductDetailResponse\[id=1002, name=机械键盘 K1002, price=399.00, stock=120, review=暂无评价\] \[WARN\] 商品 1003 评价降级：java.lang.IllegalStateException: 评价服务返回 500 并行聚合 1003（评价服务报错）：105 ms

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

`   ProductDetailResponse[id=1003, name= `机械键盘`  K1003, price=399.00, stock=120, review= `暂无评价\] 此时线程池中仍有`  1  `个线程在忙

设计要点：

- **耗时从 391 ms 降到 137 ms**，约等于最慢的评价服务加上调度开销。
- **只有非核心数据降级**：评价卡住或报错时返回“暂无评价”，页面照常展示；价格、库存不设降级，宁可 请求失败也不能展示错误的价格。 `fallbackReview` 解开了 CompletionException，日志记录的是真正的 原因。
- **整体兜底超时**： `allOf` 之后的 `orTimeout(1, SECONDS)` 保证接口最多等待 1 秒。
- **专用线程池**：通过构造器注入，有界队列加 CallerRunsPolicy，线程池满时由请求线程自己执行，任务不 丢失。
- **最后一行很关键**：卡住的评价调用在接口返回后仍占着一个线程，真实代码中 HTTP 调用本身必须设置读 取超时。任务中也读不到请求线程的 UserContext、MDC，需要的数据要作为参数传入。

**开发者思维** **什么时候不应该并行化？**

并行化要占用线程池，代码更难读、出错更难排查。这些情况不值得甚至不应该并行：调用之间有依

赖；接口本来只要几十毫秒；多个查询打到同一个数据库，并行只是把压力集中过去，往往一条 JOIN 或批量查询更好（第 21、24 章）；需要在同一个事务中完成的操作，因为其他线程中的 SQL 不在当前 线程绑定的事务里（16.13.2 节）。先测量，确认瓶颈是“串行等待多个独立的慢调用”，再引入 CompletableFuture。

### 16.15.2 无状态 Service 设计

MiniMall 中所有 Controller、Service、Mapper 都遵循 **无状态设计**：

1. **字段只保存依赖**，声明为 `private final` ，通过构造器注入。
2. **请求数据只放在局部变量、参数和返回值中**，例如订单金额、查询条件。
3. **请求级上下文**（当前用户）使用 SecurityContextHolder，或在入口处成对设置、清理的 ThreadLocal。
4. **确实需要共享的状态，放在合适的位置**：

| **状态类型** | **单实例内的做法** | **多实例部署时的做法** |
| --- | --- | --- |
| 请求内的中间结果 | 局部变量 | 局部变量 |
| 计数、统计 | AtomicLong、LongAdder | Redis `INCR` （第 44 章） |
| 本地缓存 | ConcurrentHashMap 或缓存库Caffeine | Redis，或本地缓存 + Redis 两级缓存（第45 章） |
| 业务数据（库存、余额、订单状态） | 不要放在内存里 | 数据库，配合条件更新或乐观锁（第 23 章） |
| 用户会话 | 不要放在内存里 | Redis 或无状态的 JWT（第 41 章） |

**Java**

```
@Service
```

| `public` `class` |  | `OrderService` { |
| --- | --- | --- |
| `private` | `final` | `  OrderMapper orderMapper;            `` //  `_只读的依赖：线程安全_ |
| `private` | `final` | `  ProductMapper productMapper; ` |

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 public OrderService(OrderMapper orderMapper, ProductMapper productMapper) { this.orderMapper = orderMapper;

 this.productMapper = productMapper; }

 public OrderResponse placeOrder(Long userId, CreateOrderRequest request) { BigDecimal totalAmount = BigDecimal.ZERO; _// 请求数据：只放在局部变量中_ _// ……校验商品、累加金额、扣减库存（数据库条件更新）、保存订单并返回 OrderResponse_ _// 示意代码，完整实现见第 32、33、39 章_

 } }

## 16.15.3 内存中的“超卖”：线程安全的容器不等于线程安全的业务

### 在学习数据库之前，假设库存保存在一个 ConcurrentHashMap\<Long, Integer\> 中。50 个用户同时购买只有

### 10 件库存的商品：

**InMemoryStockDemo.java** **Java**

import java.util.Map; import java.util.concurrent.ConcurrentHashMap;

import java.util.concurrent.atomic.AtomicBoolean; import java.util.concurrent.atomic.AtomicInteger;

public class InMemoryStockDemo { public static void main(String\[\] args) throws InterruptedException { for (boolean safe : new boolean\[\] {false, true}) { InMemoryStockService service = new InMemoryStockService(); service.init(1001L, 10); _// 商品 1001 只有 10 件库存_ AtomicInteger success = new AtomicInteger();

 Thread\[\] buyers = new Thread\[50\]; _// 50 个用户同时下单_ for (int i = 0; i \< buyers.length; i++) {

 buyers\[i\] = new Thread(() -\> { boolean ok = safe ? service.deduct(1001L, 1) : service.deductUnsafe(1001L, 1); if (ok) {

 success.incrementAndGet(); }

 }); buyers\[i\].start();

 } for (Thread buyer : buyers) {

 buyer.join(); }

 System.out.printf("%-16s：下单成功 %d 次，剩余库存 %d%n", safe ? "computeIfPresent" : "get + put", success.get(), service.stockOf(1001L)); }

 } }

class InMemoryStockService { private final Map\<Long, Integer\> stocks = new ConcurrentHashMap\<\>();

 void init(Long productId, int stock) { stocks.put(productId, stock);

 }

 int stockOf(Long productId) {

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 return stocks.get(productId); }

 _/\*\* 错误：先查再改。get 和 put 各自线程安全，两步之间库存可能已被别人改掉 \*/_ boolean deductUnsafe(Long productId, int quantity) {

 Integer stock = stocks.get(productId); if (stock == null \|\| stock \< quantity) {

 return false; }

 pause(); _// 模拟校验限购等操作_ stocks.put(productId, stock - quantity);

 return true; }

 _/\*\* 正确：computeIfPresent 对同一个 key 的“读-判断-写”整体原子执行 \*/_ boolean deduct(Long productId, int quantity) {

 AtomicBoolean success = new AtomicBoolean(false); _// 用它从 Lambda 中带出结果_ stocks.computeIfPresent(productId, (id, stock) -\> { if (stock \< quantity) {

 return stock; _// 库存不足：保持原值_ }

 success.set(true); return stock - quantity;

 }); return success.get();

 }

 private static void pause() { try {

 Thread.sleep(1); } catch (InterruptedException e) {

 Thread.currentThread().interrupt(); }

 } }

### 运行两次的结果（get + put 一行的数字每次可能不同）：

get + put ：下单成功 50 次，剩余库存 6 computeIfPresent：下单成功 10 次，剩余库存 0

get + put ：下单成功 50 次，剩余库存 7 computeIfPresent：下单成功 10 次，剩余库存 0

10 件商品卖出 50 单，账面却还剩 6 件——既是 **超卖**，也是 **丢失更新**：大量线程读到同一个库存值，各自 减 1 后写回，互相覆盖。用了 ConcurrentHashMap，“查询、判断、写入”的组合仍然不是原子的；改用 computeIfPresent 后，判断与扣减在桶锁保护下完成，结果正确。 但这个“正确”有前提：数据只在内存中，重启就丢失；只有一个 JVM 进程。真实系统的库存在 MySQL 中，并且部署多个实例。16.17 节的迷你项目会完整模拟一次抢购，并说明多实例部署时 JVM 内的锁为什么 都会失效，正确做法是第 23 章的数据库条件更新和第 45 章的 Redis 方案。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### 16.16 本章练习

## 一、概念题

**练习 16-1**　为什么说“线程安全问题只出现在多个线程共享、并且可以被修改的数据上”？请从 JVM 内存 区域的角度解释，并用 MiniMall 中的例子各举一个“共享且可变”“共享但不可变”“不共享”的数据。 **练习 16-2**　synchronized、volatile、AtomicInteger 分别能保证原子性、可见性、有序性中的哪几项？为 什么 volatile int count 执行 count++ 仍然会丢失更新？

### 练习 16-3　一个线程池的参数为：核心线程数 4、最大线程数 8、工作队列 new ArrayBlockingQueue\<\>

### (100) 、拒绝策略 AbortPolicy。同时提交 120 个执行时间很长的任务：（1）最终有多少个线程？队列中有 多少个任务？有多少个任务被拒绝？（2）第 105 个任务是在什么时候开始执行的？（3）如果把队列换成不 指定容量的 new LinkedBlockingQueue\<\>() ，结果又如何？

### 练习 16-4　ThreadLocalMap 中 Entry 的 key 为什么设计成弱引用？既然有弱引用，为什么还会发生内存 泄漏？为什么在线程池环境中必须调用 remove() ？

### 练习 16-5　开发者思维：同事提议“为了让接口更快，把所有 Service 方法都改成用 CompletableFuture

### 异步执行”。你怎么看？请说明什么情况下并行化有收益，什么情况下没有收益甚至有害。

## 二、代码阅读题

### 练习 16-6　写出下面程序的输出，并解释每一行。

**StartRunQuiz.java** **Java**

public class StartRunQuiz { public static void main(String\[\] args) throws InterruptedException {

 Thread t = new Thread(() -\> System.out.println("A：" + Thread.currentThread().getName()), "worker"); t.run();

 System.out.println("B：" + t.getState()); t.start();

 t.join(); System.out.println("C：" + t.getState());

 } }

### 练习 16-7　add() 已经加了 synchronized，下面的程序会输出 200000 吗？为什么？请给出两种修复方

### 法。

| **SyncInstanceQuiz.java** |  |  |  | **Java** |
| --- | --- | --- | --- | --- |
| public class SyncInstanceQuiz { |  |  |  |  |
| static int total = 0 | ;  | _//_  | _所有对象共享的静态变量_ |  |
| synchronized void add | () {  | _//_  | _同步实例方法_ |  |

 total++; }

 public static void main(String\[\] args) throws InterruptedException { SyncInstanceQuiz a = new SyncInstanceQuiz();

 SyncInstanceQuiz b = new SyncInstanceQuiz(); Thread t1 = new Thread(() -\> {

 for (int i = 0; i \< 100\_000; i++) {

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 a.add(); }

 }); Thread t2 = new Thread(() -\> {

 for (int i = 0; i \< 100\_000; i++) { b.add();

 } });

 t1.start(); t2.start();

 t1.join(); t2.join();

 System.out.println("total = " + total); }

}

### 练习 16-8　写出下面代码的 5 行输出（代码位于 main 方法中， pool 是一个有 2 个线程的线程池， divide(a, b) 返回 a / b ）。

**Java**

String r1 = CompletableFuture.supplyAsync(() -\> divide(10, 0), pool) .thenApply(x -\> "结果：" + x)

 .exceptionally(ex -\> "兜底") .thenApply(s -\> s + "!")

 .join(); System.out.println("1. " + r1);

String r2 = CompletableFuture.supplyAsync(() -\> "正常", pool) .handle((v, ex) -\> ex == null ? v + "-handle" : "出错")

 .whenComplete((v, ex) -\> System.out.println("2. whenComplete 看到：" + v)) .join();

System.out.println("3. " + r2);

try { CompletableFuture.supplyAsync(() -\> divide(10, 0), pool)

 .whenComplete((v, ex) -\> System.out.println("4. whenComplete 看到：" + ex)) .join();

} catch (CompletionException e) { System.out.println("5. join 抛出：" + e.getCause());

}

### 练习 16-9　下面的线程池最大线程数是 10，提交 100 个耗时 1 秒的任务后，立即打印的线程数和队列长 度分别是多少？为什么 maximumPoolSize 没有起作用？（代码位于 main 方法中， sleep(ms) 是对 Thread.sleep 的简单包装）

**Java**

ThreadPoolExecutor pool = new ThreadPoolExecutor(2, 10, 60, TimeUnit.SECONDS, new LinkedBlockingQueue\<\>()); _// 没有指定容量_

for (int i = 0; i \< 100; i++) { pool.execute(() -\> sleep(1000));

} System.out.println("线程数：" + pool.getPoolSize() + "，队列中：" + pool.getQueue().size());

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

## 三、编程练习

### 练习 16-10　实现一个线程安全、高并发下性能好的商品浏览量计数器 ProductViewCounter ： record(Long productId) 记录一次浏览， count(Long productId) 返回该商品的浏览次数（从未浏览过返回 0）。用 8 个 线程、每个线程记录 10 万次（轮流浏览 1001、1002、1003 三个商品）验证结果。

### 练习 16-11　下单页需要展示运费。编写 lowestFee(List\<Carrier\> carriers) ：并行向多家物流公司询 价，在 800 毫秒内取所有已返回报价中的最低价；超时或报错的报价直接忽略；如果全部失败，返回默认运 费 15.00 元。要求使用自定义线程池，金额使用 BigDecimal。

### 练习 16-12　用 ReentrantLock 的 tryLock() 改写 16.9.1 节的仓库调拨，使它在任何调用顺序下都不会死 锁：拿不到第二把锁时，释放已经持有的第一把锁，随机等待几毫秒后重试，超过 1 秒仍未成功就返回 false。用两个线程各执行 200 次方向相反的调拨，验证程序能够结束，并且两个仓库的库存总和不变。

## 四、调试练习

### 练习 16-13　同事说：“我已经给计数器加了 volatile，它保证了可见性，所以是线程安全的。”运行结果 却不对，请解释原因并修复。

**VolatileCounterBug.java** **Java**

public class VolatileCounterBug { private static volatile int count = 0; _// 以为加了 volatile 就线程安全了_

 public static void main(String\[\] args) throws InterruptedException { Thread\[\] threads = new Thread\[4\];

 for (int i = 0; i \< threads.length; i++) { threads\[i\] = new Thread(() -\> {

 for (int j = 0; j \< 100\_000; j++) { count++;

 } });

 threads\[i\].start(); }

 for (Thread t : threads) { t.join();

 } System.out.println("期望 400000，实际 " + count);

 } }

### 运行结果（两次）：

期望 400000，实际 152304

期望 400000，实际 154195

### 练习 16-14　客服反馈：订单 2 的用户下单成功后没有收到积分。查遍日志，没有找到任何错误信息。

**PointsTaskBug.java** **Java**

import java.util.concurrent.ArrayBlockingQueue; import java.util.concurrent.ExecutorService;

import java.util.concurrent.ThreadPoolExecutor; import java.util.concurrent.TimeUnit;

import java.util.concurrent.atomic.AtomicInteger;

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

public class PointsTaskBug { public static void main(String\[\] args) throws InterruptedException { AtomicInteger seq = new AtomicInteger();

 ExecutorService pool = new ThreadPoolExecutor(2, 2, 0, TimeUnit.SECONDS, new ArrayBlockingQueue\<\>(10),

 r -\> new Thread(r, "points-pool-" + seq.incrementAndGet())); for (long orderId = 1; orderId \<= 3; orderId++) { long id = orderId;

 pool.submit(() -\> addPoints(id)); _// 下单成功后，异步给用户加积分_ }

 pool.shutdown(); pool.awaitTermination(5, TimeUnit.SECONDS); System.out.println("积分任务已全部执行完毕"); }

| static | void addPoints(long orderId) { |  |
| --- | --- | --- |
| if |  (orderId == 2) { |  |
|  | throw new IllegalStateException("积分服务不可用，orderId=" |  + orderId); |

 } System.out.println("订单 " + orderId + " 的积分已发放"); }

}

### 运行结果：

订单 1 的积分已发放 订单 3 的积分已发放

积分任务已全部执行完毕

### 练习 16-15　“导出月度报表”功能上线后，点击导出按钮就再也没有响应。程序没有任何输出，也不会退 出，CPU 占用为零。

**ExportReportBug.java** **Java**

import java.util.concurrent.ArrayBlockingQueue; import java.util.concurrent.ExecutorService;

import java.util.concurrent.Future; import java.util.concurrent.ThreadPoolExecutor;

import java.util.concurrent.TimeUnit; import java.util.concurrent.atomic.AtomicInteger;

public class ExportReportBug { private static final AtomicInteger SEQ = new AtomicInteger(); private static final ExecutorService POOL = new ThreadPoolExecutor(2, 2, 0, TimeUnit.SECONDS, new ArrayBlockingQueue\<\>(100), r -\> new Thread(r, "report-pool-" + SEQ.incrementAndGet()));

 public static void main(String\[\] args) throws Exception { Future\<String\> january = POOL.submit(() -\> exportReport("1月")); Future\<String\> february = POOL.submit(() -\> exportReport("2月")); System.out.println(january.get());

 System.out.println(february.get()); POOL.shutdown();

 }

 _/\*\* 导出月度报表：并行查询订单数据和用户数据，再合并 \*/_ static String exportReport(String month) throws Exception { Future\<String\> orders = POOL.submit(() -\> query(month + "订单")); Future\<String\> users = POOL.submit(() -\> query(month + "用户")); return month + "报表 = " + orders.get() + " + " + users.get();

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 }

 static String query(String what) throws InterruptedException { Thread.sleep(100); _// 模拟查询数据库_ return what;

 } }

### 用 jstack 获取的线程转储中，report-pool-1 的栈如下（节选）；report-pool-2 的栈与之相同，只是最后一 行是 lambda$main$2(ExportReportBug.java:16) ：

"report-pool-1" #29 \[285372\] prio=5 os\_prio=0 cpu=0.00ms elapsed=3.62s ... java.lang.Thread.State: WAITING (parking)

at jdk.internal.misc.Unsafe.park(java.base@21.0.12.1/Native Method) - parking to wait for \<0x000000071b8e5278\> (a java.util.concurrent.FutureTask) at java.util.concurrent.locks.LockSupport.park(java.base@21.0.12.1/LockSupport.java:221) at java.util.concurrent.FutureTask.awaitDone(java.base@21.0.12.1/FutureTask.java:500) at java.util.concurrent.FutureTask.get(java.base@21.0.12.1/FutureTask.java:190) at ExportReportBug.exportReport(ExportReportBug.java:26)

at ExportReportBug.lambda$main$1(ExportReportBug.java:15)

### 练习 16-16　推荐接口在请求线程中已经设置了当前用户，异步生成推荐列表时却抛出了异常。

**AsyncUserBug.java** **Java**

import java.util.concurrent.ArrayBlockingQueue; import java.util.concurrent.CompletableFuture;

import java.util.concurrent.ExecutorService; import java.util.concurrent.ThreadPoolExecutor;

import java.util.concurrent.TimeUnit;

public class AsyncUserBug { private static final ThreadLocal\<String\> CURRENT\_USER = new ThreadLocal\<\>();

 public static void main(String\[\] args) { ExecutorService pool = new ThreadPoolExecutor(2, 2, 0, TimeUnit.SECONDS, new ArrayBlockingQueue\<\>(10), r -\> new Thread(r, "recommend-pool")); CURRENT\_USER.set("alice"); _// 过滤器已在请求线程中设置当前用户_ try {

 String result = CompletableFuture .supplyAsync(() -\> recommendFor(CURRENT\_USER.get()), pool) .join();

 System.out.println(result); } finally {

 CURRENT\_USER.remove(); pool.shutdown();

 } }

 static String recommendFor(String username) { return "为 " + username.toUpperCase() + " 推荐 3 件商品"; }

}

### 运行结果（节选，长行已折行）：

Exception in thread "main" java.util.concurrent.CompletionException: java.lang.NullPointerException: Cannot invoke "String.toUpperCase()" because "\<parameter1\>" is null

at java.base/java.util.concurrent.CompletableFuture.encodeThrowable(CompletableFuture.java:315)

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础 `...`

```
Caused by: java.lang.NullPointerException: Cannot invoke "String.toUpperCase()"    because "<parameter1>" is null
at AsyncUserBug.recommendFor(AsyncUserBug.java:26)at AsyncUserBug.lambda$main$1(AsyncUserBug.java:16)
...
```

`<parameter1>` 指方法的第 1 个参数 username：javac 默认不把参数名写进 class 文件，用 `javac -g` 编译 就会显示参数名（第 4 章）。

### 五、实践任务

**练习 16-17**　观察线程池的生命周期。复制一份 ThreadPoolFlowDemo，做三处修改：任务耗时改为 8 秒、keepAliveTime 改为 5 秒、删除最后的 shutdown 和 awaitTermination 改为 `Thread.sleep(30000)` 。 运行后，分别在第 3 秒和第 25 秒左右执行 `jcmd <pid> Thread.print` ，记录两次转储中 `order-pool-*` 线程 的数量、状态和栈顶方法，并解释变化的原因。

**练习 16-18**　第 9 章迷你项目中的 `ProductInventory` 使用 HashMap 存储商品，并用 `long nextId` 生成 id。请把它改造为多线程安全的版本：说明你修改了哪些地方、为什么这样改，并编写一个测试——100 个 线程同时对一件库存为 50 的商品执行 `decreaseStock(id, 1)` ，验证恰好 50 次成功、50 次因库存不足失 败、最终库存为 0。

### 16.17 迷你项目：并发抢购模拟器

### 16.17.1 需求

MiniMall 要做一次限量抢购：某款商品只有 10 件库存，活动开始的一瞬间有 100 个用户同时点击“立即购 买”。请编写一个命令行模拟器，先复现“无保护代码”的超卖问题，再分别用 synchronized 和 AtomicInteger 修复，并用数据对比三种实现；最后分析：当 MiniMall 部署了多台服务器时，这些修复为什 么会全部失效。

### 16.17.2 功能清单

1. 定义抢购接口 `FlashSale` ： `purchase(userId)` 尝试购买 1 件， `remaining()` 返回剩余库存。
2. 实现三个版本：无保护版、synchronized 版、AtomicInteger + CAS 版。
3. 模拟器用 100 个线程同时抢购，每个版本运行 3 轮，输出抢到的人数、剩余库存、是否超卖、耗时； CAS 版本额外输出 CAS 重试次数。
4. 用文字和图说明多实例部署时 JVM 锁失效的原因，以及正确的解决方向。

### 16.17.3 技术要求

- 使用 CountDownLatch 作为“发令枪”，让 100 个线程尽可能在同一时刻开始抢购，再用另一个 CountDownLatch 等待所有线程结束。
- 为每个线程命名（ `buyer-1` 到 `buyer-100` ）。
- synchronized 版本使用私有的锁对象，临界区只包含“检查库存 + 扣减库存”，创建订单放在锁外。
- CAS 版本使用 16.7.3 节的 CAS 循环实现“有库存才扣减”，库存在任何时刻都不能为负。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### 用 1 毫秒的 sleep 模拟“创建订单”，用来放大竞态窗口：真实系统中，这个窗口来自查询数据库、调 用风控服务等耗时操作。

## 16.17.4 实现步骤提示

1. 先写 FlashSale 接口，用 default 方法提供空的 extraInfo() ，只有 CAS 版本需要重写它。
2. 无保护版按照“读库存 → 判断 → 创建订单 → 写回 current - 1 ”的顺序实现，这正是“先查再改”的 典型错误写法。
3. 模拟器的 simulate 方法接收一个 IntFunction\<FlashSale\> ，传入构造器引用（如 UnsafeFlashSale::new ），这样三个版本可以共用同一套测试代码。
4. 每一轮都创建新的 FlashSale 对象和新的 CountDownLatch，CountDownLatch 不能重复使用。

## 16.17.5 参考实现

**FlashSaleSimulator.java** **Java**

import java.util.concurrent.CountDownLatch; import java.util.concurrent.atomic.AtomicInteger;

import java.util.concurrent.atomic.LongAdder; import java.util.function.IntFunction;

public class FlashSaleSimulator { static final int STOCK = 10; _// 库存 10 件_ static final int BUYERS = 100; _// 100 个用户同时抢购_

 public static void main(String\[\] args) throws InterruptedException { simulate("版本 1：无保护（先查再改）", UnsafeFlashSale::new); simulate("版本 2：synchronized", SynchronizedFlashSale::new); simulate("版本 3：AtomicInteger + CAS", CasFlashSale::new);

 }

 static void simulate(String title, IntFunction\<FlashSale\> factory) throws InterruptedException {

|  System.out.println( | "== " + title); |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| for (int round = 1 | ; round \<= 3 |  | ; round++) { |  |  |
| FlashSale |  sale = factory.apply(STOCK); |  |  |  |  |
| CountDownLatch |  startGun =  | new | CountDownLatch(1);  | _//_  | _发令枪_ |
| CountDownLatch |  finished =  | new | CountDownLatch(BUYERS);  | _//_  | _终点线_ |
| AtomicInteger |  success = new |  | AtomicInteger(); |  |  |

 for (int i = 1; i \<= BUYERS; i++) { String userId = "user-" + i;

 new Thread(() -\> { try {

 startGun.await(); _// 所有线程在这里等待同一声枪响_ if (sale.purchase(userId)) {

 success.incrementAndGet(); }

 } catch (InterruptedException e) { Thread.currentThread().interrupt();

 } finally { finished.countDown(); _// 无论成败，到达终点_ }

 }, "buyer-" + i).start(); }

 long begin = System.nanoTime(); startGun.countDown(); _// 开抢_

 finished.await(); _// 等 100 个线程全部结束_

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 long costMs = (System.nanoTime() - begin) / 1\_000\_000; int sold = success.get();

 String verdict = sold \> STOCK ? "超卖 " + (sold - STOCK) + " 件" : "没有超卖"; System.out.printf(" 第 %d 轮：抢到 %3d 人，剩余库存 %2d，%s，耗时 %2d ms%s%n", round, sold, sale.remaining(), verdict, costMs, sale.extraInfo()); }

 } }

interface FlashSale { _/\*\* 尝试购买 1 件，成功返回 true \*/_

 boolean purchase(String userId);

 int remaining();

 default String extraInfo() { return "";

 } }

_/\*\* 版本 1：没有任何保护——读库存、判断、创建订单、写回库存 \*/_ class UnsafeFlashSale implements FlashSale {

 private int stock;

 UnsafeFlashSale(int stock) { this.stock = stock;

 }

 @Override public boolean purchase(String userId) {

 int current = stock; _// ① 读库存_ if (current \<= 0) { _// ② 判断_ return false;

 } OrderMaker.create(userId); _// ③ 创建订单（约 1 ms）_ stock = current - 1; _// ④ 写回库存_ return true;

 }

 @Override public int remaining() {

 return stock; }

}

_/\*\* 版本 2：synchronized 让“检查 + 扣减”成为原子操作，创建订单放在锁外 \*/_ class SynchronizedFlashSale implements FlashSale { private final Object lock = new Object();

 private int stock;

 SynchronizedFlashSale(int stock) { this.stock = stock;

 }

 @Override public boolean purchase(String userId) {

 synchronized (lock) { _// 临界区只做必须原子的事_ if (stock \<= 0) {

 return false; }

 stock--;

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 } OrderMaker.create(userId); _// 耗时操作不占用锁_ return true;

 }

 @Override public int remaining() {

 synchronized (lock) { return stock;

 } }

}

_/\*\* 版本 3：AtomicInteger + CAS 循环，实现“有库存才扣减”的条件扣减 \*/_ class CasFlashSale implements FlashSale { private final AtomicInteger stock; private final LongAdder casRetries = new LongAdder(); _// 统计 CAS 失败重试的次数_

 CasFlashSale(int stock) { this.stock = new AtomicInteger(stock); }

 @Override public boolean purchase(String userId) { while (true) {

 int current = stock.get(); if (current \<= 0) {

 return false; _// 卖完了，直接失败_ }

 if (stock.compareAndSet(current, current - 1)) { break; _// 扣减成功_ }

 casRetries.increment(); _// 被别人抢先修改，重新读取再试_ }

 OrderMaker.create(userId); return true;

 }

 @Override public int remaining() {

 return stock.get(); }

 @Override public String extraInfo() {

 return "，CAS 重试 " + casRetries.sum() + " 次"; }

}

final class OrderMaker { private OrderMaker() {

 }

 _/\*\* 模拟创建订单：写订单表、记录日志等，约 1 ms \*/_ static void create(String userId) { try {

 Thread.sleep(1); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础 }

```
}
```

### 16.17.6 运行结果与分析

运行结果（结果每次可能不同）：

` ==  `版本`  1 `：无保护（先查再改） 第`  1  `轮：抢到`  100  `人，剩余库存`   9 `，超卖`  90  `件，耗时`   4 ms `

 第`  2  `轮：抢到`  100  `人，剩余库存`   9 `，超卖`  90  `件，耗时`   2 ms ` 第`  3  `轮：抢到`  100  `人，剩余库存`   9 `，超卖`  90  `件，耗时`   2 ms `

` ==  `版本`  2 `：`synchronized` 第`  1  `轮：抢到`   10  `人，剩余库存`   0 `，没有超卖，耗时`   2 ms `

 第`  2  `轮：抢到`   10  `人，剩余库存`   0 `，没有超卖，耗时`   1 ms ` 第`  3  `轮：抢到`   10  `人，剩余库存`   0 `，没有超卖，耗时`   2 ms `

` ==  `版本`  3 `：`AtomicInteger + CAS` 第`  1  `轮：抢到`   10  `人，剩余库存`   0 `，没有超卖，耗时`   4 ms `，` CAS  `重试`  2  `次

 第`  2  `轮：抢到`   10  `人，剩余库存`   0 `，没有超卖，耗时`   1 ms `，` CAS  `重试`  0  `次 第`  3  `轮：抢到`   10  `人，剩余库存`   0 `，没有超卖，耗时`   3 ms `，` CAS  `重试`  1  `次

再运行一次，版本 1 的第 3 轮变成了 抢到`  100  `人，剩余库存`  8 `，超卖`  90  `件 ，其余规律不变。分析：

- **版本 1 最可怕**：10 件商品卖出 100 单，库存却显示还剩 9 件。几乎所有线程都在 1 毫秒的“创建订单” 期间读到 `current = 10` ，最后各自写回 9，互相覆盖——既是超卖（先检查后执行），也是丢失更新 （读-改-写），账面库存与实际卖出完全对不上。
- **版本 2、3 都正确**：每轮恰好 10 人抢到、库存为 0。synchronized 让检查和扣减互斥执行；CAS 版本中 只有读到的值仍是当前值的线程才能扣减成功。
- **CAS 重试只有 0～2 次**：比较和写入的窗口极短，线程很少恰好同时撞上；库存卖完后，后面的线程在 “判断”这一步就直接返回了。
- **耗时都在几毫秒**：两个正确版本都把 1 毫秒的“创建订单”放在临界区外。放进 synchronized 块，10 个成功的线程就要串行等待——这就是 16.5.5 节讲的锁粒度。

### 16.17.7 多实例部署：为什么 JVM 锁会失效

到目前为止，所有正确的方案都有一个隐含前提：**所有抢购请求都在同一个 JVM 进程中处理**。生产环境中的 MiniMall 为了高可用和扩容，通常会部署多个实例，前面由 Nginx 等负载均衡器分发请求（第 52 章）：

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

100 个用户同时抢购

Nginx 负载均衡 把请求分发到不同实例

实例 A：JVM 进程 1 实例 B：JVM 进程 2 synchronized 锁对象 A synchronized 锁对象 B

查询库存后再更新 查询库存后再更新

MySQL products 表，stock = 10

问题出在两个层面：

1. **锁只存在于各自的 JVM 中**。实例 A 的锁对象和实例 B 的锁对象是两个进程中的两个对象，彼此完全不知 道对方的存在。synchronized、ReentrantLock、AtomicInteger 的作用范围都只是一个 JVM。
2. **共享的资源在 JVM 之外**。真实的库存存放在 MySQL 中，两个实例各自持有自己的锁，却在修改同一行 数据。如果代码采用“先 SELECT 库存、在 Java 中判断、再 UPDATE 写回”的方式，就会重演版本 1 的 悲剧：

实例 A MySQL（stock = 1） 实例 B

获得 JVM 1 中的锁

获得 JVM 2 中的锁，两把锁互不相干

SELECT stock，读到 1

SELECT stock，读到 1

UPDATE stock = 0，创建订单

UPDATE stock = 0，创建订单

只剩 1 件商品，却卖出了 2 单

如果库存干脆放在每个实例自己的 AtomicInteger 里，情况更糟：两个实例各有 10 件“库存”，一共会卖 出 20 件。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

正确的方向是把“检查 + 扣减”的原子性交给 **所有实例共享的那个组件** 来保证：

| **方案** | **做法** | **作用范围** | **本书位置** |
| --- | --- | --- | --- |
| JVM 锁 / 原子类 | synchronized、ReentrantLock、AtomicInteger | 单个JVM | 本章 |
| 数据库条件更新 | `UPDATE products SET stock = stock - 1 WHERE id = ? AND stock >= 1` ，影响行数为 1 表示扣减成功，为 0 表示库存不足 | 所有实例 | 第 23章 |
| 数据库乐观锁 | `version` 字段， `WHERE id = ? AND version = ?` | 所有实例 | 第 23章 |
| Redis 原子操作与分布式锁 | 预扣库存用 `DECR` 或 Lua 脚本；分布式锁 `SET key value NX PX` | 所有实例 | 第 45章 |

数据库条件更新的思想与版本 3 的 CAS 完全一致：**把“判断”写进“修改”的条件里，让一次原子的写操作**

**同时完成检查与扣减**。MySQL 在更新这一行时会加行锁，同一时刻只有一个事务能修改它，因此无论有多少 个实例都不会超卖。第 57 章会对这几种并发控制方案做系统的选型对比，第 60 章的秒杀系统设计会把它们 组合起来。

### 16.17.8 验收标准

- 程序能编译运行，版本 1 稳定复现超卖，版本 2、3 每一轮都恰好卖出 10 件、剩余库存为 0。
- 任何时刻库存都不会出现负数；synchronized 版本的临界区中没有耗时操作。
- 能说清楚版本 1 为什么“卖出 100 单、库存还剩 9 件”，并画出两个线程交替执行的时间线。
- 能画出多实例部署的示意图，解释 JVM 锁失效的原因，并说出至少两种跨实例防超卖的方案。

### 16.17.9 扩展挑战

1. 在 synchronized 版本中把 `OrderMaker.create(userId)` 移进临界区，对比耗时的变化，并解释原因。
2. 把用户数改为 10000、库存改为 1000，并去掉 `OrderMaker.create` 中的 `sleep` ，观察 CAS 重试次数如

何变化，并解释原因。

3. 增加“一人限购一件”：同一个 userId 只能成功一次。提示：用 `ConcurrentHashMap.newKeySet()` 的 `add` 返回值原子地判断“是否第一次购买”，并思考“限购判断”和“扣库存”的顺序与失败补偿。
4. 学完第 23 章后，用 H2 或 MySQL 实现“数据库条件更新”版本的 FlashSale，并用两个独立的 JVM 进 程同时运行抢购，验证依然不会超卖。

### 16.18 面试题

### 初级 Beginner

**Q1. 进程和线程有什么区别？并发和并行呢？**

**参考答案：** 进程是操作系统分配资源的单位，有独立的内存地址空间；线程是 CPU 调度的单位，同一进程的 线程共享堆和方法区，各自拥有虚拟机栈和程序计数器。线程更轻量、可以直接读写共享对象，也因此带来线

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

程安全问题。并发指多个任务在同一时间段内交替推进，单核也能实现；并行指多个任务在同一时刻同时执 行，需要多核。Web 服务器的线程数远多于核数，因为大部分线程在等待 I/O。

**考察点：** 能否从“共享内存”的角度解释线程安全问题的来源，而不只是背定义。

**Q2. 创建线程有哪几种方式？start() 和 run() 有什么区别？** **参考答案：** 继承 Thread 重写 `run()` ；实现 Runnable 交给 Thread 执行；实现 Callable（有返回值、可抛 受检异常），用 FutureTask 包装或提交给线程池。推荐后两种，任务与线程解耦，生产中通过线程池而不是 `new Thread()` 执行。 `start()` 让 JVM 创建新线程，由新线程调用 `run()` ，自身立即返回；直接调用 `run()` 只是在当前线程中执行普通方法。一个 Thread 对象只能 `start()` 一次，否则抛出

IllegalThreadStateException。 **考察点：** 是否理解“任务”与“线程”的区别，是否知道线程池才是生产中的用法。

**Q3. 线程有哪几种状态？sleep() 和 wait() 有什么区别？** **参考答案：** NEW、RUNNABLE、BLOCKED（等待进入 synchronized）、WAITING（ `wait()` 、 `join()` 、 `park()` ）、TIMED\_WAITING（ `sleep(ms)` 等有时限的等待）、TERMINATED。阻塞在 Socket 读取上的线 程也显示为 RUNNABLE。 `sleep` 是 Thread 的静态方法，不需要持有锁、也不释放锁； `wait` 是 Object 的 方法，必须在持有该对象锁时调用，调用后释放锁，被 notify、超时或中断后要重新竞争锁，并应在 while 循环中检查条件以防虚假唤醒。

**考察点：** 能否把状态与 jstack 中的显示对应起来；是否抓住“是否释放锁”这个关键区别。

**Q4. synchronized 有哪几种用法？锁的是什么？什么是可重入？** **参考答案：** 同步实例方法锁 `this` ，同步静态方法锁类的 Class 对象，同步代码块锁括号中的对象。它保证互 斥和可见性，异常时自动释放。同步代码块编译为 `monitorenter` / `monitorexit` （异常路径上另有一个 monitorexit），同步方法依靠 `ACC_SYNCHRONIZED` 标志；无竞争时用 CAS 轻量加锁，竞争激烈时膨胀为重量 级锁。可重入指持有锁的线程可以再次获取同一把锁，JVM 记录持有者和重入次数。常见错误是锁对象选 错，例如不同实例的同步实例方法保护不了 static 字段。

**考察点：** 是否清楚“锁的是哪个对象”，能否说出实现原理和常见误用。

### 中级 Intermediate

**Q5. volatile 有什么作用？能代替 synchronized 吗？** **参考答案：** volatile 保证可见性（写入对之后的读取立即可见）和有序性（禁止相关的指令重排序），JMM 规定对它的写 happens-before 之后对它的读。它不保证复合操作的原子性， `volatile count++` 仍会丢失更 新，所以不能代替 synchronized。适用于“一个线程写、多个线程读、新值不依赖旧值”的场景，如停止标 志、发布不可变的配置对象。双重检查锁定单例中 instance 必须是 volatile，防止“赋值引用”被重排到 “执行构造器”之前，让别的线程拿到未初始化完成的对象。

**考察点：** 是否区分可见性与原子性，能否讲出 DCL 需要 volatile 的原因。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

**Q6. 什么是 CAS？它有什么问题？AtomicLong 和 LongAdder 怎么选？** **参考答案：** CAS（比较并交换）由 CPU 原子指令实现：内存值等于期望值时才写入新值，否则失败。原子类 用“读取、计算、CAS，失败重试”的自旋循环实现无锁更新，属于乐观锁。问题：竞争激烈时反复重试浪费 CPU；只能保护单个变量；存在 ABA 问题，可用带版本号的 AtomicStampedReference 解决。LongAdder 把竞争分散到多个 Cell， `sum()` 时汇总，高并发计数快得多，但 `sum()` 不是精确快照、不支持 compareAndSet。统计指标用 LongAdder，需要精确值或条件更新（如扣库存）用 AtomicLong。 **考察点：** 能否讲清 CAS 循环与乐观锁思想，并结合场景做选择。

**Q7. synchronized 和 ReentrantLock 有什么区别？** **参考答案：** synchronized 是 JVM 关键字，自动加锁解锁；ReentrantLock 是基于 AQS 的类，必须在 finally 中 `unlock()` 。ReentrantLock 额外支持 `tryLock()` 与超时、 `lockInterruptibly()` 、公平锁和多个 Condition。两者都可重入，默认都非公平。默认用 synchronized，简洁且不会忘记释放；需要超时放弃、 可中断、公平性或多个等待队列时用 ReentrantLock。JDK 21 的虚拟线程中，长时间阻塞的临界区用 ReentrantLock 可以避免钉住载体线程。

**考察点：** 是否了解 ReentrantLock 的额外能力和标准写法，能否说出选择依据。

**Q8. ConcurrentHashMap 是怎么保证线程安全的？JDK 7 和 JDK 8 有什么不同？** **参考答案：** JDK 8 的结构与 HashMap 相同。put 时，空桶用 CAS 放入节点，不加锁；遇到正在迁移的桶就 帮助扩容；非空桶用 synchronized 锁住头节点再插入，只有同一个桶的写操作互斥。get 不加锁，依靠 volatile 读；计数采用类似 LongAdder 的方式。JDK 7 使用 Segment 分段锁（默认 16 段，每段一个 ReentrantLock），粒度更粗。它不允许 null 键值，避免 get 返回 null 时无法区分“不存在”和“值为 null”。单个方法安全不代表组合安全，复合操作要用 `merge` 、 `compute` 、 `putIfAbsent` 等原子方法。 **考察点：** 能否讲到“CAS + 锁桶头节点”这一层，是否知道复合操作陷阱。

**Q9. 线程池的核心参数有哪些？任务提交后的执行流程是怎样的？** **参考答案：** 七个参数：corePoolSize、maximumPoolSize、keepAliveTime、unit、workQueue、 threadFactory、handler。流程：线程数小于核心数就创建核心线程执行；否则放入队列；队列满了且线程 数小于最大值，创建非核心线程直接执行该任务；都满了就执行拒绝策略。要点是“先排队、后扩容”：使用 无界队列时最大线程数永远不生效；后提交的任务可能先执行；非核心线程空闲超过 keepAliveTime 被回 收。拒绝策略有 AbortPolicy（默认，抛异常）、CallerRunsPolicy、DiscardPolicy、

DiscardOldestPolicy。 **考察点：** 能否画出流程，并指出“无界队列让最大线程数失效”这一高频陷阱。

**Q10. ThreadLocal 的原理是什么？为什么会内存泄漏？** **参考答案：** 每个 Thread 对象有一个 ThreadLocalMap，key 是 ThreadLocal 对象（弱引用），value 是线 程自己的副本（强引用）， `get()` 在当前线程的 Map 中查找，所以线程间天然隔离。线程池中的线程长期存 活，value 被强引用，不 `remove()` 就无法回收；key 被回收后 value 也只能等以后的 get、set 碰巧清理， 而常用的 `static final` ThreadLocal 根本不会被回收。更严重的是线程复用带来的脏数据：下一个请求读到

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

上一个请求的用户。正确做法是在请求入口 set、在同一处的 finally 中 remove。SecurityContextHolder、 MDC、Spring 事务都基于它。

**考察点：** 是否理解数据存放在线程中，能否讲清弱引用的作用与局限。

### 实践 Practical

**Q11. 线上服务疑似死锁，你怎么排查？怎么避免？** **参考答案：** 典型现象是请求卡住而 CPU 很低。用 `jps -l` 找到进程号， `jstack <pid>` 或 `jcmd <pid>` `Thread.print` 抓取线程转储，间隔几秒抓两三次对比。JVM 会在末尾打印 `Found one Java-level` `deadlock` ，列出谁在等谁持有的锁；栈中的 `- locked` 与 `- waiting to lock` 交叉对应，再按类名和行号定 位代码。Spring Boot 也可以用 Actuator 的 threaddump 端点。预防要针对四个必要条件：按全局固定顺 序加锁破坏循环等待；用 `tryLock` 超时，失败就释放已持有的锁并随机退避重试；避免嵌套加锁，持有锁时 不调用外部方法。JVM 不会自动解开死锁。

**考察点：** 是否真正用过 jstack，预防手段能否与四个条件对应。

**Q12. 线程池参数怎么设置？拒绝策略怎么选？为什么不用 Executors 创建？** **参考答案：** CPU 密集型任务线程数约等于核数，I/O 密集型约为核数 ×（1 + 等待时间 / 计算时间），最终 以压测为准，并考虑下游容量（如数据库连接池大小）。必须用有界队列，长度按可接受的排队延迟确定；用 ThreadFactory 命名线程；按业务隔离线程池并监控队列长度。调用方能处理失败就用 AbortPolicy 并返回 503 或记录重试；任务不能丢、可以接受减速就用 CallerRunsPolicy；重要任务可以自定义策略写入数据库 或 MQ。newFixedThreadPool、newSingleThreadExecutor 的队列无界，任务堆积会 OOM； newCachedThreadPool 的最大线程数是 Integer.MAX\_VALUE，流量突增时线程失控。 **考察点：** 是否有“压测 + 下游容量 + 隔离 + 监控”的工程意识。

**Q13. 用 CompletableFuture 并行调用多个服务时要注意什么？** **参考答案：** 一是传入自定义线程池，不用默认的 commonPool（线程少、全局共享，阻塞 I/O 会互相拖 累）。二是处理异常：异常被包装为 CompletionException，用 `exceptionally` 或 `handle` 降级，未处理的 异常会被静默吞掉。三是设置超时：单个调用用 `orTimeout` 或 `completeOnTimeout` ，聚合结果再加整体超 时；超时不会中断底层任务，下游调用本身也要设置超时。四是只有非核心数据可以降级。五是 ThreadLocal 上下文不会传到线程池线程中，需提前取出作为参数传入或用 TaskDecorator。六是确认调用 互不依赖，有依赖用 `thenCompose` 。

**考察点：** 是否考虑过线程池、异常、超时、上下文这些落地细节。

### 场景 Scenario

**Q14. Spring 的 Controller 和 Service 默认是单例，它们是线程安全的吗？** **参考答案：** 是否单例不决定是否线程安全，关键看有没有共享的可变状态。Tomcat 一个请求一个线程，多个 线程会同时调用同一个单例对象。只持有 `private final` 依赖的无状态 Bean 是安全的；在字段中保存当前 用户、中间计算结果或非线程安全的对象（如 SimpleDateFormat）就会出现串号和计算错误。保证方法： 请求数据只放在局部变量和参数中；请求级上下文用 ThreadLocal 并在 finally 中清理；需要共享的计数用原

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

子类，缓存用 ConcurrentHashMap 或 Caffeine；业务状态放到数据库或 Redis。不应靠改成 prototype 作 用域来掩盖设计问题。

**考察点：** 能否把 Tomcat 线程模型、单例 Bean 和无状态设计串起来。

**Q15. 秒杀活动只有 10 件库存，如何防止超卖？单机和集群分别怎么做？** **参考答案：** 超卖的本质是“检查库存”和“扣减库存”不是原子操作。单机内存中可以用 synchronized 把 两步放进同一个临界区，或用 AtomicInteger 的 CAS 循环实现“有库存才扣减”，并把创建订单等耗时操作 放在锁外。生产环境多实例部署，JVM 锁只在各自进程内有效，库存也在数据库中，必须依靠共享组件：数 据库条件更新 `UPDATE products SET stock = stock - 1 WHERE id = ? AND stock >= 1` ，按影响行数判断成 败，或用 version 乐观锁；流量很大时在前面用 Redis 预扣库存（ `DECR` 或 Lua 脚本），配合限流、一人一 单、异步下单，数据库兜底。分布式锁也可行，但吞吐量更低。

**考察点：** 能否从并发原理推导方案，并清楚区分单机与集群。

### 16.19 本章小结

1. **为什么后端必须懂并发**：Tomcat 一个请求一个线程，线程会被复用；Spring Bean 默认单例，多个线程 同时执行同一个对象的方法。局部变量在私有的栈中，天然安全；实例字段和 static 字段在共享的堆中， 可变就有风险。
2. **线程基础**：用 Runnable/Callable 描述任务，交给线程池执行； `start()` 才创建新线程；六种状态与 jstack 的显示一一对应；不要吞掉 InterruptedException。
3. **竞态条件**： `count++` 是“读-改-写”三步；“先检查后执行”是超卖的根源。并发 Bug 偶发、无异常、 难复现，要靠分析共享状态来预防。
4. **synchronized**：锁的是对象，同一份数据的所有读写用同一把锁；可重入；异常时自动释放；临界区只 放必须原子的操作，持有锁时不做 I/O。
5. **可见性与 volatile**：JMM 用 happens-before 规定可见性；volatile 保证可见性和有序性，不保证复合 操作的原子性；final 字段语义让不可变对象可以安全共享。
6. **原子类与 CAS**：CAS 是乐观锁，失败就重试；条件扣减用 CAS 循环；统计用 LongAdder，控制用 AtomicLong；ABA 用版本号解决。
7. **Lock 与死锁**：ReentrantLock 支持 tryLock、超时、可中断和公平锁，必须在 finally 中释放；预防死锁 最实用的是固定加锁顺序和 tryLock 超时；用 jstack 定位。
8. **并发集合**：ConcurrentHashMap 用 CAS 加锁单个桶；复合操作用 `merge` 、 `compute` ； CopyOnWriteArrayList 适合读多写少；BlockingQueue 实现生产者-消费者与背压。
9. **线程池**：七大参数与“核心线程 → 队列 → 非核心线程 → 拒绝策略”的流程；使用有界队列、命名线 程、明确拒绝策略、按业务隔离，不用 Executors 的工厂方法； `submit` 的异常会被吞掉。

10. **CompletableFuture、ThreadLocal 与虚拟线程**：并行聚合要用自定义线程池并处理异常与超时，超时 不会中断任务；ThreadLocal 必须在 finally 中 remove，且不会传递到其他线程；虚拟线程适合 I/O 密 集型任务，不要池化。
11. **JVM 锁的边界**：所有 JVM 内的同步手段只在单个进程中有效，多实例部署时，库存这类共享数据的并发 控制必须交给数据库或 Redis。

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

**知识连接** **本章知识的后续应用**

- 第 23 章：条件更新、version 乐观锁、 `SELECT ... FOR UPDATE` 与数据库死锁。
- 第 28、30、31 章：单例 Bean 与无状态设计、Tomcat 线程池配置、Servlet 线程模型。
- 第 36、38、39、40 章：MDC、PageHelper、事务同步、SecurityContextHolder，都基于 ThreadLocal。
- 第 45 章：Redis 分布式锁与 Lua 预扣库存；第 54 章：线程池与 JVM 线程监控。
- 第 57 章： `@Async` 、ThreadPoolTaskExecutor、TaskDecorator、CompletableFuture 编排、并发 控制选型、在 Spring Boot 中启用虚拟线程。
- 第 59、60 章：线程池调优与 CPU 飙高排查；秒杀系统设计。

### 16.20 掌握检查清单（Mastery Checklist）

我能结合 Tomcat 线程池和单例 Bean，解释为什么“没写多线程代码”也必须考虑线程安全，并能指出 一个 Service 中哪些字段有风险。

我能写出三种创建线程的方式，说清 `start()` 与 `run()` 的区别，并根据 jstack 中的线程状态判断线程 在等锁、等通知、睡眠还是等 I/O。

我能用字节码解释 `count++` 为什么不是原子操作，并识别代码中的“读-改-写”和“先检查后执行”两 类竞态条件。

我能用 synchronized、ReentrantLock、AtomicInteger 分别修复计数器或库存扣减问题，并说出锁对 象选择的注意事项。

我能写出一个因可见性问题停不下来的程序并用 volatile 修复，能说出 volatile 不能保证什么。

我能手写 CAS 循环实现“有库存才扣减”，并解释乐观锁、ABA 问题以及 LongAdder 更快的原因。

我能复现一个死锁，用 jstack 找到 `Found one Java-level deadlock` 并定位到代码行，再用固定加锁顺 序或 tryLock 超时消除它。

我能说清 ConcurrentHashMap 在 JDK 8 中的加锁方式，并把 `get` + `put` 的组合改写为 `merge` 或 `compute` 。

我能不看资料画出线程池的任务提交流程，根据参数推算线程数、队列长度和被拒绝的任务数，并说明为 什么不用 Executors。

我能用 CompletableFuture 和自定义线程池并行聚合多个调用，为非核心数据设置超时与降级，并解释 超时为什么不会中断任务。

我能写出在过滤器中正确设置与清理 ThreadLocal 的代码，并演示不清理时线程复用造成的脏数据。

我能画图解释多实例部署时 JVM 锁为什么无法防止超卖，并说出数据库条件更新与 Redis 两类正确方 案。

### 16.21 练习答案与解析

**练习 16-1 解答**　堆和方法区被所有线程共享，虚拟机栈是线程私有的。局部变量和参数位于当前线程的栈帧 中，其他线程访问不到；只有堆中的对象和 static 变量才可能被多个线程同时访问。共享的数据如果不可

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

变，大家只读不写，也不会出错。所以“共享”和“可变”同时成立时才需要同步。例子：共享且可变—— 单例 Service 中的 `Map<Long, Product> cache` 字段、static 计数器；共享但不可变—— `private static` `final BigDecimal MAX_DISCOUNT` 、 `List.of(...)` 常量、被多个线程读取的 record DTO；不共享——方法中 的局部变量 `BigDecimal total` 、每个请求各自反序列化出的 `CreateOrderRequest` （只要没有放进共享集 合）。

**练习 16-2 解答**　synchronized 保证临界区的原子性、可见性和有序性；volatile 保证可见性和有序性，只 保证单次读、单次写的原子性；AtomicInteger 用 volatile 字段保证可见性与有序性，用 CAS 保证单个变量 复合操作的原子性。 `volatile count++` 仍是 getfield、iadd、putfield 三步：两个线程都读到最新值 5，各 自算出 6 再写回，volatile 保证它们读到的是最新值，却挡不住两次写入互相覆盖。

**练习 16-3 解答**　（1）8 个线程，队列中 100 个任务，12 个被拒绝：任务 1～4 创建核心线程；任务 5～ 104 填满队列；任务 105～108 到来时队列已满，各创建一个非核心线程；任务 109～120 被 AbortPolicy 拒绝。（2）任务 105 一提交就由新建的非核心线程立即执行，比排队的任务 5～104 都早。（3）换成无界 队列后队列永远不满：只有 4 个线程，116 个任务排队，没有任务被拒绝，最大线程数永不生效；任务持续 到来时队列无限增长，可能 OOM。

**练习 16-4 解答**　key 用弱引用，是为了让不再被用户代码引用的 ThreadLocal 对象能被回收，不会因为线 程的 Map 持有它而“活”下去；回收后这个 Entry 的 key 变成 null，在以后的 get、set、remove 中被顺 带清理。但 value 被 Entry 强引用，线程池中的线程又长期存活，value 在被清理之前一直占用内存，而清理 只是碰巧发生的。实际项目中 ThreadLocal 一般是 `static final` ，key 永远不会被回收，弱引用完全帮不上 忙。更直接的危害是线程复用带来的脏数据。 `remove()` 立即删除当前线程的这个 Entry，所以必须在请求结 束的 finally 中调用。

**练习 16-5 解答**　不赞成。并行化只在一个请求包含 **多个互不依赖、耗时较长的 I/O 调用** 时才有明显收益 （16.15.1 节）。它的代价是占用线程池、排查变难，并且 ThreadLocal 上下文和 `@Transactional` 都不会跟 到其他线程中。16.15.1 节“什么时候不应该并行化”列出的情况——调用之间有依赖、接口本来只要几十毫 秒、并行查询同一个数据库、必须在同一事务中完成——并行化没有收益甚至有害。正确做法是先测量，只 对确实受串行等待拖累的接口做并行。

**练习 16-6 解答**　运行结果：

`A`：`main` `B`：`NEW`

`A`：`worker` `C`：`TERMINATED`

`t.run()` 是普通方法调用，在 main 线程中执行；线程从未启动，状态仍是 NEW。 `start()` 后方法体在 worker 线程中执行， `join()` 等待结束后状态为 TERMINATED。

**练习 16-7 解答**　不会。两次实际运行输出 `total = 185966` 和 `total = 185204` 。同步实例方法锁的是 `this` ，a 和 b 是两把不同的锁，对共享的 static 变量没有互斥效果。修复一：所有线程使用同一把锁，例如 改为 `static synchronized void add()` （锁 `SyncInstanceQuiz.class` ），或在方法中 `synchronized` `(LOCK)` ， `LOCK` 为 `private static final Object` 。修复二：把 total 改为 `static final AtomicInteger` ，用 `incrementAndGet()` 自增。

**练习 16-8 解答**　运行结果（第 4 行的长行已折行）：

1. 兜底!
2. ` whenComplete  `看到：正常`-handle`

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

3. 正常-handle
4. whenComplete 看到：java.util.concurrent.CompletionException: java.lang.ArithmeticException: / by zero
5. join 抛出：java.lang.ArithmeticException: / by zero

第一段：除以 0 抛出异常，跳过第一个 thenApply ，被 exceptionally 捕获并返回“兜底”，之后的 thenApply 照常执行。第二段： handle 收到正常值； whenComplete 只观察不改变结果，并且在 join() 返 回前执行，所以第 2 行在第 3 行之前。第三段： whenComplete 看到的是包装后的 CompletionException， 它不会吞掉异常， join() 抛出 CompletionException， getCause() 才是原始的 ArithmeticException。 **练习 16-9 解答**　输出 线程数：2，队列中：98 。前 2 个任务创建核心线程，之后的任务都能放进不限容量 的队列，队列永远不满，也就永远不会创建非核心线程， maximumPoolSize = 10 形同虚设，100 个任务约需 50 秒才能执行完。修复：使用有界队列（如 new ArrayBlockingQueue\<\>(20) ），或者直接把核心线程数设为 期望的并发数。

### 练习 16-10 解答　每个商品一个 LongAdder，放在 ConcurrentHashMap 中，用 computeIfAbsent 保证同 一个商品只创建一个 LongAdder（手写“get 为 null 就 new 再 put”会有竞态，丢失计数）。

**ProductViewCounter.java（核心部分，main 方法省略）** **Java**

public class ProductViewCounter { private final Map\<Long, LongAdder\> views = new ConcurrentHashMap\<\>();

 _/\*\* 记录一次浏览：computeIfAbsent 保证每个商品只创建一个 LongAdder \*/_ public void record(Long productId) {

 views.computeIfAbsent(productId, id -\> new LongAdder()).increment(); }

 public long count(Long productId) { LongAdder adder = views.get(productId);

 return adder == null ? 0 : adder.sum(); }

}

### 8 个线程各记录 10 万次的运行结果：

商品 1001 浏览量：266672 商品 1002 浏览量：266664

商品 1003 浏览量：266664 商品 1004 浏览量：0

### 合计正好 800000：每个线程的 10 万次按三个商品轮流分配，1001 多分到 1 次，8 个线程合计多 8 次。多 实例部署时需要全局计数，就改用 Redis 的 INCR （第 44 章）。

### 练习 16-11 解答　为每个报价单独处理超时和失败，统一变成 null，再取最小值：

**ShippingQuoteService.java（核心部分）** **Java**

_/\*\* 并行询价：800 ms 内取最低价，超时或失败的报价忽略，全部失败用默认运费 \*/_ BigDecimal lowestFee(List\<Carrier\> carriers) {

 List\<CompletableFuture\<BigDecimal\>\> quotes = carriers.stream() .map(c -\> supplyAsync(c::quote, pool) _// pool 为自定义线程池_ .completeOnTimeout(null, 800, TimeUnit.MILLISECONDS)

 .exceptionally(ex -\> null)) _// 失败也当作“没有报价”_ .toList();

 CompletableFuture.allOf(quotes.toArray(new CompletableFuture\[0\])).join(); return quotes.stream()

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

 .map(CompletableFuture::join) .filter(Objects::nonNull)

 .min(BigDecimal::compareTo) .orElse(DEFAULT\_FEE); _// new BigDecimal("15.00")_ }

### 测试数据：A 耗时 300 ms 报价 12.00，B 耗时 2 秒报价 8.00，C 100 ms 后报错。运行结果：

最低运费 12.00，耗时 828 ms 全部失败时：15.00

### B 更便宜但超时被忽略，C 的异常被兜底为 null，总耗时约等于超时时间。金额比较用 compareTo （第 6

### 章）。B 的任务超时后仍在运行，真实的 HTTP 客户端也必须设置读取超时。

### 练习 16-12 解答　拿到第一把锁后用 tryLock() 尝试第二把，失败就在 finally 中释放第一把，破坏死锁的 “不可剥夺”条件；随机等待再重试，避免两个线程步调一致地“同时放手、同时重试”，这种一直重试却谁 也无法前进的现象叫 活锁（Livelock）；设置截止时间防止无限重试。

**TryLockTransferDemo.java（核心部分，Warehouse 增加了 ReentrantLock lock 字段）** **Java**

static boolean transfer(Warehouse from, Warehouse to, int quantity, long timeoutMillis) throws InterruptedException {

 long deadline = System.nanoTime() + TimeUnit.MILLISECONDS.toNanos(timeoutMillis); while (System.nanoTime() \< deadline) {

 if (from.lock.tryLock()) { try {

 Thread.sleep(1); _// 模拟校验，放大冲突窗口_ if (to.lock.tryLock()) {

 try { from.stock -= quantity;

 to.stock += quantity; return true;

 } finally { to.lock.unlock();

 } }

 } finally { from.lock.unlock(); _// 拿不到 to 的锁：先放手_ }

 } RETRIES.incrementAndGet(); _// 统计重试次数，便于观察_ _// 随机退避：避免两个线程步调一致地反复冲突（活锁）_

 Thread.sleep(ThreadLocalRandom.current().nextInt(1, 5)); }

 return false; _// 超时，放弃本次调拨_ }

### 两个线程各执行 200 次方向相反的调拨，运行结果（重试次数每次不同）：

成功 400 次，重试 188 次，耗时 772 ms 北京仓 1000 + 上海仓 1000 = 2000

### 程序正常结束、库存总和不变，188 次重试说明冲突频繁发生，但都通过“放手重试”化解了。这种方案比固 定加锁顺序复杂，还可能超时失败；能固定顺序时优先固定顺序。

### 练习 16-13 解答　volatile 只解决可见性， count++ 仍是“读-改-写”三步，多个线程互相覆盖（见练习 16-2）。把计数器改为 private static final AtomicInteger count = new AtomicInteger(); ，循环中调用

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础

### count.incrementAndGet() ，修复后两次运行都输出 期望 400000，实际 400000 。预防：看到 volatile 变量参 与 ++ 、 += 或“先读后写”，就要警惕。

**练习 16-14 解答**　订单 1、3 成功，订单 2 没有任何记录，说明它的任务失败了，异常却没有出现在任何地 方。 submit() 把任务包装成 FutureTask，异常被保存在返回的 Future 中，只有调用 get() 时才会以 ExecutionException 抛出；这里没人检查 Future，异常就被吞掉了。修复：在任务内部捕获并记录（真实项 目再把失败记录写入数据库或 MQ 等待补偿）：

**Java**

pool.execute(() -\> { try {

 addPoints(id); } catch (RuntimeException e) {

 _// 真实项目用日志框架：log.error("add points failed, orderId={}", id, e)_ System.out.println("\[ERROR\] 订单 " + id + " 加积分失败：" + e.getMessage());

 } });

### 修复后的运行结果：

订单 1 的积分已发放 订单 3 的积分已发放

\[ERROR\] 订单 2 加积分失败：积分服务不可用，orderId=2 积分任务已全部执行完毕

### 也可以改用 execute() ：作者实测，未捕获的异常会由默认处理器打印 Exception in thread "points-pool- 2" java.lang.IllegalStateException: ... ；或者保存所有 Future 并逐个 get() 。

**练习 16-15 解答**　这是 **线程池饥饿死锁（Thread Starvation Deadlock）**：线程池只有 2 个线程，分别执 行两个月的 exportReport ，它们又向 **同一个线程池** 提交子任务，并在第 26 行的 orders.get() 处等待。两 个线程都被父任务占着，子任务只能在队列里排队，父任务永远等不到结果。这里没有锁的循环等待，jstack 不会打印 Found one Java-level deadlock ，判断依据是“所有线程池线程都 WAITING 在 FutureTask.get 上”。修复：父任务和子任务使用不同的线程池，并用 CompletableFuture 组合结果：

**Java**

private static final ExecutorService REPORT\_POOL = newPool("report-pool", 2); private static final ExecutorService QUERY\_POOL = newPool("query-pool", 4);

static String exportReport(String month) { CompletableFuture\<String\> orders = supplyAsync(() -\> query(month + "订单"), QUERY\_POOL); CompletableFuture\<String\> users = supplyAsync(() -\> query(month + "用户"), QUERY\_POOL); return orders.thenCombine(users, (o, u) -\> month + "报表 = " + o + " + " + u).join(); }

_// Supplier 不能抛出受检异常，query 改为在内部处理 InterruptedException_ static String query(String what) {

 try { Thread.sleep(100); _// 模拟查询数据库_

 } catch (InterruptedException e) { Thread.currentThread().interrupt();

 throw new IllegalStateException("查询被中断：" + what, e); }

 return what;

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础 }

` // newPool  `_用_`  ThreadPoolExecutor  `_创建固定大小、有界队列、带线程名前缀的线程池（省略）_

原来的 `query` 声明了 `throws InterruptedException` ，直接写进 `supplyAsync` 的 Lambda 会编译失败 （unreported exception InterruptedException），所以要在 `query` 内部处理中断。父任务改为 `supplyAsync(() -> exportReport("1`月`"), REPORT_POOL)` 提交，运行结果：

`1`月报表`  = 1 `月订单`  + 1 `月用户 `2`月报表`  = 2 `月订单`  + 2 `月用户

单纯调大线程池只会推迟问题。规则：不要在线程池的任务中同步等待提交到同一个线程池的子任务。 **练习 16-16 解答**　`CURRENT_USER.get()` 写在 Lambda 中，而 Lambda 在 recommend-pool 线程中执行， ThreadLocal 的值只存在于设置它的 main 线程，所以取到 null， `toUpperCase()` 抛出 NPE，被包装成 CompletionException。修复：在请求线程中先取出，再作为参数传入：

**Java**

` String username = CURRENT_USER.get();                   `` //  `_在请求线程中先取出_ `String result = CompletableFuture`

`         .supplyAsync(() -> recommendFor(username), pool)    `` //  `_作为参数传入_ `         .join(); `

修复后输出 为`  ALICE  `推荐`  3  `件商品 。SecurityContextHolder、MDC 有同样的问题，Spring 中可以用 TaskDecorator 复制上下文（第 57 章）。

**练习 16-17 解答**　第 3 秒左右有 4 个线程 order-pool-1～4，都是 `TIMED_WAITING (sleeping)` ，栈顶是任 务中的 `Thread.sleep` 。第 25 秒左右只剩 2 个线程，状态为 `WAITING (parking)` ，栈中依次是 `ArrayBlockingQueue.take` 、 `ThreadPoolExecutor.getTask` 、 `runWorker` 。原因：任务在第 16 秒左右全部执 行完；空闲线程在 `getTask()` 中等待新任务，超出核心数的线程用带超时的 `poll(keepAliveTime)` 等待，空 闲 5 秒后退出；剩下的线程用 `take()` 无限期等待。作者运行时留下的是 order-pool-1 和 order-pool-3： 线程本身没有“核心”“非核心”的固定身份，线程池只保证空闲时保留 corePoolSize 个线程。也正因为这 两个线程一直在 `take()` 中等待，删掉 shutdown 后，main 结束时程序不会退出（16.11.8 节），观察完要 手动结束进程。

**练习 16-18 解答**　需要修改四处：（1）主存储改为 ConcurrentHashMap；（2） `addProduct` 加 synchronized，保留“创建成功才消耗 id”的语义，若能接受 id 空洞也可以用 AtomicLong；（3） `decreaseStock` 的“检查 + 修改”和 `increaseStock` 的“读-改-写”都必须原子执行：两个方法都锁住商品 对象本身，不同商品互不阻塞，并把 Product 的 `getStock` 、 `setStock` 改为 synchronized，它们锁的是同 一个对象，保证读到最新库存；name、price、status 的 getter/setter 也同样改为 synchronized，否则 `updatePrice` 、 `offShelf` 的修改不保证被其他线程看到（16.6 节）；（4） `findById` 直接返回可变的 Product，调用方可能在锁外修改，更稳妥的是返回不可变的 record 快照。

**Java**

```
public void decreaseStock(Long id, int quantity) {    checkPositive(quantity);
```

 `Product p = getExisting(id);` ` synchronized (p) {                                     `` //  `_以商品为单位加锁，粒度更细_ `if (p.getStock() < quantity) {`

 `throw` `new` `IllegalStateException`("库存不足："`  + p.getName() ` + " 剩余 "`  + p.getStock() +  `"，需要 "`  + quantity); `

```
        }
```

Java 后端开发完整自学教材 · 第一卷（下） 第 16 章 Java 并发编程基础 `         p.setStock(p.getStock() - quantity); `

```
    }}
```

测试时用 CountDownLatch 让 100 个线程同时扣减，统计成功次数和捕获到 IllegalStateException 的次 数。作者用只保留 id、名称和库存字段的简化 Product 按此方案实测，输出 成功`  50 `，库存不足`  50 `，剩余 `0` 。第 33 章把商品存进 MySQL 后，扣减库存改用数据库条件更新（第 23 章），这把锁也就不再需要了。

## Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

**PHASE 2 · JAVA CORE · JAVA 核心**

**第 17 章**

# Git 版本控制与团队协作

_Chapter 17 · Git & Team Collaboration_

**本章学习目标**

- 解释仓库、工作区、暂存区、提交、分支、HEAD、远程仓库七个核心概念，画出一次修改从工作区 流转到远程仓库的过程，并说出每一步对应的命令。
- 完成 Git 的安装与配置（身份、默认分支 main、换行符、编辑器），用 `init` 、 `clone` 、 `status` 、 `add` 、 `commit` 、 `log` 、 `diff` 管理一个 Java 项目，并为 Java/Maven/IDEA 项目编写 `.gitignore` 。
- 用 `branch` 、 `switch` 、 `checkout` 、 `merge` 创建与合并分支，区分 fast-forward 与三方合并，并能从 detached HEAD 状态中救回提交。
- 用 `remote` 、 `push` 、 `fetch` 、 `pull` 与团队同步，解释“pull = fetch + merge”，独立排查 push 被拒绝的问题，并配置 SSH Key 连接 GitHub。
- 根据改动所处的阶段，正确选择 `restore` 、 `commit --amend` 、 `reset` 、 `revert` 、 `stash` 、 `reflog` 撤销或找回修改，并说明哪些操作会改写历史。
- 读懂冲突标记，手动或借助 IntelliJ IDEA 解决合并冲突；比较 merge 与 rebase，遵守“不要 rebase 已共享的分支”这条黄金法则。
- 按 Feature Branch + Pull Request + Code Review 的流程完成一次团队协作，写出符合 Conventional Commits 的提交信息，并用 tag 标记发布版本。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 3 章（命令行、路径与环境变量；3.2.2 节的换行符 CR 与 LF；3.8 节的目录习惯与版 本控制预告）；第 1 章 1.6 节（一个需求从开发到上线的流程）。示例代码会用到第 8 章的 `OrderStatus` 枚举，但本章不需要新的 Java 语法。
- **本章解决的问题**：让代码的每一次修改都有记录、能比较、能回退；让多人同时修改同一个项目而不 互相覆盖；按团队通行的分支、评审与提交规范协作。这是进入任何开发团队的第一项“入职技 能”。
- **后续应用**：第 18 章 Maven 的构建产物 `target/` 为什么不进仓库；第 30 章 Spring Initializr 自带 的 `.gitignore` ；第 41、43 章的密钥管理（ `JWT_SECRET` 绝不能提交）；第 53 章由 Pull Request 触发的 GitHub Actions 持续集成与分支保护；第 55 章在 Code Review 中运用 Clean Code；第 62–65 章综合项目全程使用本章的工作流；第 66 章把 GitHub 仓库作为求职作品集。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 17.1 为什么需要版本控制 MUST KNOW

学完前 16 章，你的电脑上已经积累了不少代码。如果它们只是“放在一个文件夹里，重要的时候复制一 份”，那么本章要解决的，正是这种做法迟早会带来的麻烦。

### 17.1.1 “最终版\_v3\_真的最终版.zip”的痛苦 MUST KNOW

下面这种目录，很多同学做课程设计时都见过：

课程设计/ `├── minimall/`

`├── minimall_`备份/ `├── minimall_v2_`改了下单逻辑`.zip`

`├── minimall_v3_`最终版`.zip` `├── minimall_v3_`真的最终版`.zip`

`└── minimall_v3_`真的最终版\_老师改过`.zip`

靠复制文件夹保存历史，会遇到五个绕不开的问题：

1. **说不清改了什么**。v2 和 v3 之间到底改了哪几行？只能逐个文件对比。
2. **回不到“昨天还能运行”的版本**。今天改坏了，想回到昨天下午那一版，可昨天下午恰好没有备份。
3. **多人协作互相覆盖**。两个人用微信、U 盘互传代码，后发的人把先发的人的修改整个覆盖了，而且谁也没

发现。

4. **不知道是谁、为什么改的**。某个判断条件被改过，没人记得原因，不敢删也不敢留。
5. **没有真正的备份**。硬盘损坏或误删（命令行删除不进回收站），几周的工作瞬间消失。

到了团队里，几个到几十个开发者每天同时修改同一个项目，没有专门的工具，协作根本无法进行。

### 17.1.2 版本控制系统：给每一次修改拍快照 MUST KNOW

**版本控制系统（Version Control System，VCS）** 是记录文件变化历史的工具。它把项目在某一时刻的状态

保存为一个**版本**，同时记下是谁、在什么时间、出于什么原因做了这次修改。有了它，你可以：

- 查看完整历史，比较任意两个版本之间的差异；
- 把整个项目或单个文件回退到任意一个历史版本；
- 开辟互不干扰的**分支**并行开发多个功能，完成后再**合并**；
- 让多人基于同一份历史协作：互不冲突的修改自动合并，冲突的修改提醒人工处理；
- 追溯每一行代码是谁、在哪一次修改中写下的。

版本控制系统分为两大类：

| **对比项** | **集中式（如 SVN）** | **分布式（如 Git）** |
| --- | --- | --- |
| 完整历史保存在哪里 | 只在中央服务器上 | 每个开发者的电脑上都有一份 |
| 断网时能否提交 | 不能 | 能，联网后再同步 |
| 服务器故障的影响 | 无法工作，甚至丢失历史 | 任何一份副本都能恢复 |
| 创建分支的成本 | 较高 | 极低，几乎瞬间完成 |

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

**Git** 是目前最主流的分布式版本控制系统，2005 年由 Linux 的创造者 Linus Torvalds 为管理 Linux 内核源码 而开发。今天绝大多数公司的项目都用 Git 管理，GitHub、GitLab、Gitee 等代码托管平台也都建立在 Git 之上。

**通俗理解** **游戏存档**

玩单机游戏时，你会在打 Boss 之前存一次档，打输了就读档重来。Git 的“提交”就像存档：每存一 次，项目的完整状态就被保存下来，之后随时可以回到这个存档点。

但 Git 比存档强得多：每个存档都记录了“谁、何时、为什么”，两个存档的差别可以精确到行，还能 从同一个存档分出两条进度线再合并。类比到此为止，下面回到准确的概念。

**开发者思维** **代码放进网盘自动同步，不就等于有了版本控制吗？**

不等于。网盘同步的是“文件的最新状态”，它不知道一次修改的意图，无法合并两个人对同一个文件

的不同修改，冲突时只会生成“文件（1）”这样的副本，也不会记录“这一组修改属于同一个功能”。 构建产生的大量临时文件还会让同步软件不停上传、甚至锁住文件导致编译失败（第 3 章 3.8.1 节）。 正确的分工是：**代码交给 Git 管理，再推送到远程仓库做异地备份**；网盘只适合存放不需要合并的文 档、图片。

### 17.2 Git 的核心概念 MUST KNOW

只背命令的人一遇到意外就手足无措。Git 的命令其实都在操作下面几样东西，理解了它们之间的关系，命令 自然就记住了。

### 17.2.1 七个核心概念 MUST KNOW

| **概念** | **是什么** | **存放在哪里** |
| --- | --- | --- |
| 仓库（Repository） | 保存项目全部历史的数据库 | 项目根目录下的隐藏目录 `.git` |
| 工作区（WorkingDirectory） | 你能看见、能编辑的项目文件 | 项目目录中 `.git` 以外的部分 |
| 暂存区（Staging Area） | 下一次提交的“草稿”，又称索引（Index） | `.git/index` 文件 |
| 提交（Commit） | 项目在某一时刻的完整快照，附带作者、时间与说明 | `.git/objects` 目录 |
| 分支（Branch） | 指向某个提交的、可以移动的指针 | `.git/refs/heads/` 目录 |
| HEAD | 表示“你现在在哪里”，通常指向当前分支 | `.git/HEAD` 文件 |
| 远程仓库（Remote） | 存放在别处的同一个仓库的另一份副本 | GitHub 等服务器，默认名字叫`origin` |

工作区在 Git 官方文档中叫作 working tree，两种叫法指的是同一个东西。除了远程仓库，其余六样都在你 自己的电脑上，这正是“分布式”的含义：**没有网络，你照样可以提交、查看历史、创建分支**。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 17.2.2 三个区域与一次修改的旅程 MUST KNOW

一次修改从诞生到被同事看见，要经过下图中的几个区域：

暂存区 git add git commit

Staging Area 本地仓库 git push

Local Repository 工作区 远程仓库

git switch / git restore git fetch Working Directory Remote Repository

git pull（fetch + merge）

按箭头读一遍：你在**工作区**编辑文件； `git add` 把选中的修改放进**暂存区**； `git commit` 把暂存区的内容做成 快照，永久记入**本地仓库**； `git push` 把新提交上传到**远程仓库**。反方向上， `git fetch` 把远程的新提交下载 到本地仓库， `git pull` 下载后还会合并进你的工作区， `git switch` 、 `git restore` 则从本地仓库取出某个 版本放回工作区。

为什么要多一个暂存区？因为工作区里常常混着几类修改。比如你同时改了 `OrderStatus.java` （新功能）和 `README.md` （顺手修了个错别字），暂存区让你先只 `add` 前者提交一次，再单独提交后者，**让每个提交只做** **一件事**，这样的历史才便于评审、回退和追查问题（17.12 节）。

**通俗理解** **寄快递**

- **工作区**是你的书桌，东西摊得到处都是；
- **暂存区**是打开的快递箱，你挑出这次要寄的东西放进去，放错了还能拿出来；
- **提交**是封箱、贴上写着内容说明的单号，存进自家仓库；
- **推送**是把封好的箱子交给快递公司，送到公共仓库，别人从那里取货。 类比只帮你建立直觉。准确地说，暂存区保存的是“下一次提交时每个文件的内容”，提交保存的是整 个项目的快照，而不只是“这次放进箱子的几件东西”。17.4 节的“深入原理”会打开 `.git` 目录验证 这一点。

### 17.2.3 文件的四种状态 MUST KNOW

在 Git 眼中，工作区里的每个文件都处于下面四种状态之一：

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

新建文件

未跟踪 Untracked

git add

已暂存 Staged git rm --cached

git commit

git restore --staged 未修改 Unmodified git add

编辑文件 git restore

已修改 Modified

- **未跟踪（Untracked）**：Git 从未记录过这个文件，比如刚新建的类，提交时不会包含它。
- **未修改（Unmodified）**：文件已被跟踪，内容与最近一次提交相同。
- **已修改（Modified）**：工作区中的内容与暂存区不同，修改还没准备提交。
- **已暂存（Staged）**：修改已放进暂存区，下一次 `git commit` 会包含它。

后三种状态统称为已被跟踪（tracked）。 `git status` 的全部工作，就是告诉你每个文件此刻处于哪种状态

（17.4.2 节）。

### 17.2.4 提交、分支与 HEAD 的关系 MUST KNOW

每个提交都有一个唯一的 ID：根据提交内容计算出的 **SHA-1 哈希值**，写成 40 位十六进制数，例如 `baac35062e86a6d7e6ba1ada2844b00e55e68fb6` ，平时只用前 7 位 `baac350` 就足以区分。每个提交还记录着它 的**父提交（parent）**，所有提交因此串成一条链。下图是 17.4 节将要创建的前三个提交：

图中有三个要点：

- **箭头从子提交指向父提交**。Git 只记录“我的上一个版本是谁”，所以沿着 parent 一路往回走，就能遍历 全部历史。
- **分支只是一个指向提交的指针**。 `main` 本质上是一个文本文件，里面只写着一个提交 ID。在 `main` 上每提 交一次，Git 就把这个指针挪到新提交上。所以在 Git 中创建分支只需写一个 41 字节的小文件，几乎瞬间

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

完成。

**HEAD 指向当前所在的分支**。HEAD 指向哪个分支，新的提交就会让哪个分支前进；切换分支，实际上就 是让 HEAD 改为指向另一个分支，同时把工作区换成那个分支的内容。

记住这三句话，后面的分支、合并、撤销都只是“移动指针”和“创建新提交”的不同组合。

### 17.3 安装与配置 MUST KNOW

**重要说明** **关于本章的命令输出**

本章所有命令都在笔者的 Windows 11 电脑上用 Git 2.56（Git Bash）真实执行，输出原样粘贴。几点 说明：提交哈希包含提交时间，你执行时一定会不同；实验目录统一改写为 `D:/git-lab` ，用户主目录改 写为 `C:/Users/you` ；个别超长的输出行为了排版折成两行，续行用缩进表示；两位同事 Alice 和 Bob 是在同一台电脑上用两个本地仓库模拟的。如果你的 Git 界面显示中文，提示文字会被翻译，但结构与 含义完全相同，搜索报错时建议使用英文原文。

### 17.3.1 安装 Git MUST KNOW

**Windows**：从 Git 官网 git-scm.com 下载 Git for Windows 安装包。它会同时安装 Git Bash（第 3 章

3.3.1 节介绍过），本书中标注为 `bash` 的命令都可以在 Git Bash 中运行。安装向导有十几个页面，大部分

保持默认即可，下面几项值得留意：

| **安装页面** | **建议选择** | **对应的配置** |
| --- | --- | --- |
| 默认编辑器（default editor） | 选你会用的编辑器，如 VS Code、Notepad++ | `core.editor` |
| 初始分支名（name of the initialbranch） | 选择 Override，填写 `main` | `init.defaultBranch` |
| PATH 环境变量 | 保持推荐项，让命令行与 IDE 都能找到 git | 写入系统 PATH |
| 换行符转换（line endingconversions） | 保持默认的 Checkout Windows-style, commitUnix-style | `core.autocrlf=true` |
| git pull 的默认行为 | 保持默认的 Fast-forward or merge | `pull.rebase=false` |
| 凭据助手（credential helper） | 保持默认的 Git Credential Manager | `credential.helper=manager` |

**macOS**：在终端执行 `xcode-select --install` 安装 Apple 的命令行工具（其中包含 Git），或者用 Homebrew 执行 `brew install git` 安装较新的版本。**Linux**：Ubuntu/Debian 执行 `sudo apt install` `git` ，Fedora 执行 `sudo dnf install git` 。

安装后验证：

```
$ git --version
git version 2.56.0.windows.2
```

本书基于 Git 2.56 编写，本章用到的命令在 Git 2.40 及以上版本中的行为基本一致，个别版本差异会用“版 本说明”标出。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

## 17.3.2 配置身份：user.name 与 user.email MUST KNOW

### 每一个提交都会永久记录作者的名字和邮箱，所以安装后的第一件事就是告诉 Git 你是谁：

$ git config --global user.name "Alice" $ git config --global user.email "alice@example.com"

$ git config --global init.defaultBranch main $ git config --global core.quotepath false

$ git config --global --list user.name=Alice

user.email=alice@example.com init.defaultbranch=main

core.quotepath=false

后两项分别把新仓库的默认分支设为 main （17.3.3 节），并让中文文件名正常显示（17.3.5 节）。邮箱请使 用你在 GitHub 注册时用的邮箱，GitHub 靠它把提交关联到你的账号，提交记录才会显示你的头像。不想公 开真实邮箱，可以在 GitHub 的邮件设置中开启隐私保护，改用 GitHub 提供的 noreply 地址。 --global 表示写入**用户级**配置。Git 的配置分三个级别，范围越小、优先级越高：

### local（仓库级） 当前仓库的 .git/config，只对这个仓库生效，优先级最高

### global（用户级） 用户主目录下的 .gitconfig，对当前用户的所有仓库生效

### system（系统级） Git 安装目录下的 etc/gitconfig，对本机所有用户生效，优先级最低

### 用 --show-origin 可以看清每一项配置来自哪个文件（节选，系统级配置共 13 项）：

$ git config --list --show-origin file:C:/Program Files/Git/etc/gitconfig core.autocrlf=true

file:C:/Program Files/Git/etc/gitconfig pull.rebase=false file:C:/Program Files/Git/etc/gitconfig credential.helper=manager

file:C:/Program Files/Git/etc/gitconfig init.defaultbranch=master file:C:/Users/you/.gitconfig user.name=Alice

file:C:/Users/you/.gitconfig user.email=alice@example.com file:C:/Users/you/.gitconfig init.defaultbranch=main

file:C:/Users/you/.gitconfig core.quotepath=false $ git config --show-origin --show-scope user.name

global file:C:/Users/you/.gitconfig Alice

### 注意 init.defaultbranch 出现了两次：系统级是 master ，用户级是 main ，用户级覆盖系统级，最终生效

### 的是 main 。排查“配置为什么不生效”时， --show-origin 是第一个要用的工具。17.7 节模拟两位同事 时，Bob 会用不带 --global 的仓库级配置设置自己的身份，你会再次看到优先级的作用。

### 常见错误 没有配置身份就提交

### 错误做法：装好 Git 直接提交。在没有任何身份配置的电脑上，笔者得到的真实输出如下（机器名已改

### 写）：

Author identity unknown

\*\*\* Please tell me who you are.

Run

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

 git config --global user.email "you@example.com" git config --global user.name "Your Name"

to set your account's default identity. Omit --global to set the identity only in this repository.

fatal: unable to auto-detect email address (got 'you@DESKTOP-XXXX.(none)')

**后果**：提交失败；有些环境下 Git 能猜出一个“用户名@机器名”形式的邮箱并提交成功，这样的提交 在 GitHub 上关联不到任何账号，而且已经写进历史，很难再改。

**正确做法**：先按上面的命令配置 user.name 与 user.email 。在公司电脑上同时参与个人项目时，可以 在个人项目的仓库里用不带 --global 的命令单独设置个人邮箱。

**版本说明** **git config 的子命令写法** Git 2.46 起， git config 推荐使用子命令写法，例如 git config set --global user.name "Alice" 、 git config get user.name 、 git config list ，原来的 --get 这类选项式写法被标记为不推荐使用。 本书仍使用 git config --global user.name "Alice" 这种写法，因为它在所有版本中都有效，网上的 资料也大多这样写；你在新版 Git 的提示中看到 git config set ... 时，知道两者等价即可。

### 17.3.3 默认分支名 main MUST KNOW

在一台既没有系统级、也没有用户级 init.defaultBranch 配置的电脑上（例如新装 Git 的 macOS 或 Linux），执行 git init 会看到这样的提示：

$ git init demo hint: Using 'master' as the name for the initial branch. This default branch name

hint: will change to "main" in Git 3.0. To configure the initial branch name hint: to use in all of your new repositories, which will suppress this warning,

hint: call: hint:

hint: git config --global init.defaultBranch \<name\> ...（省略其余 7 行 hint：常见的替代名称、用 git branch -m 改名、如何关闭提示）

Initialized empty Git repository in D:/git-lab/tmp/demo/.git/

Git 长期以来把第一个分支命名为 master 。2020 年起，GitHub、GitLab 等平台陆续把新仓库的默认分支改 为 main ，Git 官方也已宣布将在 Git 3.0 中把默认值改为 main 。两个名字在功能上没有区别，本书统一使用 main 。公司里用 master 的老项目照着用即可；想给自己的仓库改名，执行 git branch -m main 。

### 17.3.4 换行符：core.autocrlf 与 .gitattributes MUST KNOW

第 3 章 3.2.2 节讲过：Windows 用 CR LF 两个字符表示换行，macOS 与 Linux 只用 LF。团队混用系统又 不加处理，就会出现两个问题：有人只改了一行， git diff 却显示整个文件每一行都变了；在 Windows 上 保存成 CRLF 的 shell 脚本部署到 Linux 后无法执行，报 /bin/bash^M: bad interpreter 。 core.autocrlf 配置让 Git 在提交和检出时自动转换换行符：

| **取值** | **提交时** | **检出时** | **适用场景** |
| --- | --- | --- | --- |
| true | CRLF 转为 LF | LF 转为 CRLF | Windows（Git for Windows 的默认值） |

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

| **取值** | **提交时** | **检出时** | **适用场景** |
| --- | --- | --- | --- |
| `input` | CRLF 转为 LF | 不转换 | macOS、Linux |
| `false` | 不转换 | 不转换 | 不推荐，除非团队另有统一方案 |

在 Windows 上，向一个没有特殊设置的仓库添加 LF 换行的文件时，会看到这样的警告：

```
$ git add Hello.java win.txt
warning: in the working copy of 'Hello.java', LF will be replaced by CRLF the next time    Git touches it
$ git commit -q -m "test eol"$ git ls-files --eol
i/lf    w/lf    attr/                   Hello.javai/lf    w/crlf  attr/                   win.txt
```

这个警告不是错误，它提醒你： `Hello.java` 在工作区里是 LF，下次检出时会按 `autocrlf=true` 写成 CRLF。 `git ls-files --eol` 显示文件在仓库（ `i/` ，index）和工作区（ `w/` ）中的换行符： `win.txt` 在工作区是 CRLF，进入仓库时已统一转成 LF。

`core.autocrlf` 的问题在于它是**个人配置**，只要有一个人设错，仓库里就会混进 CRLF。更可靠的做法是在项 目根目录提交 `.gitattributes` ，**把换行规则写进仓库本身**，它对所有人生效，并且优先于个人的 `core.autocrlf` ：

`.gitattributes` # 统一换行符：仓库中一律保存为`  LF `，` Windows  `脚本保持`  CRLF `

```
* text=auto eol=lf*.cmd text eol=crlf
```

`*.bat text eol=crlf` # 二进制文件不做任何转换

```
*.jar binary*.png binary
```

- `text=auto eol=lf` 表示由 Git 自动判断文本文件，仓库与工作区中都使用 LF； `.cmd` 、 `.bat` 是 Windows 批处理脚本，必须保持 CRLF（Maven Wrapper 的 `mvnw.cmd` 就是，第 18 章）； `binary` 表示不做任何转 换，也不显示文本差异。笔者在另一个仓库中验证：加上这个文件后不再出现警告， `git ls-files --eol` 显 示 `Hello.java` 为 `i/lf w/lf attr/text=auto eol=lf` ， `run.cmd` 为 `i/lf w/crlf attr/text eol=crlf` 。 IDEA、VS Code 都能正常编辑 LF 文件。在已有项目中新加 `.gitattributes` 后，还要执行一次 `git add --` `renormalize .` ，让已跟踪的文件按新规则重新规范化。

### 17.3.5 编辑器与中文文件名 MUST KNOW

执行 `git commit` 时如果没有用 `-m` 写提交信息，Git 会打开**默认编辑器**让你输入；合并、回滚等操作也会打 开编辑器让你确认自动生成的信息。Git for Windows 的默认编辑器通常是 Vim，很多初学者打开后不知道 怎么退出。两种解决办法：

- 学会 Vim 的最小操作：按 `i` 进入编辑模式输入文字，按 `Esc` 退出编辑模式，再输入 `:wq` 并回车，表示 保存并退出；输入 `:q!` 并回车则放弃修改并退出。
- 换成熟悉的编辑器，例如 VS Code： `git config --global core.editor "code --wait"` 。 `--wait` 让 Git 等你关闭编辑器标签页后再继续。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 另一个和中文相关的配置是 core.quotepath 。它的默认值是 true ，会把非 ASCII 的文件名显示成八进制转 义：

$ git -c core.quotepath=true status --short ?? "\\351\\234\\200\\346\\261\\202\\346\\226\\207\\346\\241\\243.md"

$ git status --short ?? 需求文档.md

### git -c 名字=值 只对这一条命令临时生效。第二条命令使用了前面全局配置的 core.quotepath=false ，中文 文件名显示正常。顺带一提， \\351\\234\\200 正是“需”字 UTF-8 编码 E9 9C 80 的八进制写法，第 3 章

### 3.2.2 节学过的知识在这里又出现了。

### 17.4 基础命令：从第一次提交开始 MUST KNOW

### 从这一节起，我们跟着 Alice 把 MiniMall 交给 Git 管理。她刚用 IntelliJ IDEA 新建了项目，并放入第 8 章的 OrderStatus 枚举；IDEA 会自动生成 .idea/ 目录和 minimall.iml 文件（第 3 章 3.6 节）。 src/main/java 是 Maven 约定的源码目录（第 18 章）：

minimall/ ├── .gitattributes 17.3.4 节的换行规则

├── .idea/ IDEA 自动生成的项目配置 ├── minimall.iml IDEA 自动生成的模块文件

├── README.md 项目说明 └── src/main/java/com/example/minimall/entity/

 └── OrderStatus.java 第 8 章的订单状态枚举

**src/main/java/com/example/minimall/entity/OrderStatus.java** **Java**

package com.example.minimall.entity;

_/\*\* 订单状态（来自第 8 章 8.8 节） \*/_ public enum OrderStatus {

 PENDING\_PAYMENT("待支付"), PAID("已支付"),

 SHIPPED("已发货"), COMPLETED("已完成"),

 CANCELLED("已取消"), REFUNDED("已退款");

 private final String description;

 OrderStatus(String description) { this.description = description;

 }

 public String getDescription() { return description;

 } }

### 本章的 Java 代码都很短，并已用 javac 编译通过。代码不是重点，重点是观察 Git 怎样记录它们的变化。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

## 17.4.1 git init：创建仓库 MUST KNOW

$ git init Initialized empty Git repository in D:/git-lab/alice/minimall/.git/

git init 在当前目录下创建隐藏的 .git 目录，从此这个目录就是一个仓库，全部历史都保存在 .git 里。 **删除 .git 就等于删除了全部历史**。不要在用户主目录、桌面这类大目录里执行 git init ，也不要在仓库里 再嵌套仓库。在 Git Bash 中，进入仓库后提示符末尾会显示当前分支，例如 (main) ，这是判断“我是否在 仓库里、在哪个分支上”的最快方法。

## 17.4.2 git status：随时确认“我在哪、改了什么” MUST KNOW

### git status 只读不写，任何操作前后都可以执行：

$ git status On branch main

No commits yet

Untracked files: (use "git add \<file\>..." to include in what will be committed) .gitattributes

 .idea/ README.md

 minimall.iml src/

nothing added to commit but untracked files present (use "git add" to track)

### On branch main 表示当前分支； No commits yet 表示还没有提交； Untracked files 列出未跟踪的文件， 目录中全是新文件时只显示目录名。括号里是 Git 建议的下一步操作，养成读提示的习惯，能少查一半资料。

## 17.4.3 git add：把修改放进暂存区 MUST KNOW

$ git add README.md .gitattributes $ git status

On branch main

No commits yet

Changes to be committed: (use "git rm --cached \<file\>..." to unstage)

 new file: .gitattributes new file: README.md

Untracked files: (use "git add \<file\>..." to include in what will be committed) .idea/

 minimall.iml src/

$ git add . $ git status --short

A .gitattributes A .idea/misc.xml

A .idea/workspace.xml

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

A README.md A minimall.iml

A src/main/java/com/example/minimall/entity/OrderStatus.java

### Changes to be committed 下面就是暂存区的内容； git add . 把当前目录下的所有新文件和修改都加入暂存 区。 git status --short （ -s ）用两列字母表示状态：左列是暂存区相对于最近一次提交的变化，右列是工 作区相对于暂存区的变化：

| **标记** | **含义** |
| --- | --- |
| ?? | 未跟踪的文件 |
| A + 空格 | 新文件，已加入暂存区 |
| M + 空格 | 已修改，修改已暂存 |
| 空格 + M | 已修改，还没有暂存 |
| MM | 暂存之后又修改了一次 |
| 空格 + D | 文件被删除，删除还没有暂存 |

### 细心的你可能发现， .idea/ 和 minimall.iml 也进了暂存区。这是新手最常见的错误之一，我们先“将错就

### 错”，17.5 节再收拾。

### 一个文件里混着两处不相关的修改时，可以用 git add -p 文件名 逐块（hunk）挑选：Git 显示每一块差异 并提问 (1/1) Stage this hunk \[y,n,q,a,d,e,p,P,?\]? ， y 暂存、 n 跳过、 q 退出、 ? 查看全部选项含 义。

## 17.4.4 git commit：生成快照 MUST KNOW

$ git commit -m "chore: 初始化 MiniMall 项目" \[main (root-commit) 23ffd0f\] chore: 初始化 MiniMall 项目

 6 files changed, 41 insertions(+) create mode 100644 .gitattributes

 create mode 100644 .idea/misc.xml create mode 100644 .idea/workspace.xml

 create mode 100644 README.md create mode 100644 minimall.iml

 create mode 100644 src/main/java/com/example/minimall/entity/OrderStatus.java $ git log

commit 23ffd0f0806e5fa9dd90aa60f47ff3851888f83e (HEAD -\> main) Author: Alice \<alice@example.com\>

Date: Sun Nov 1 20:30:34 2026 +0800

 chore: 初始化 MiniMall 项目

\[main (root-commit) 23ffd0f\] 依次是：所在分支、这是没有父提交的第一个提交（root commit）、提交 ID 的前 7 位； create mode 100644 表示新建了一个普通文件。 git log 中的 (HEAD -\> main) 表示 HEAD 指向 main ， main 指向这个提交。 -m 后面是**提交信息（commit message）**， chore: ... 这种格式叫 Conventional Commits（17.12 节）；省略 -m 时 Git 会打开编辑器让你输入。

### 接下来给 OrderStatus 增加 isCancellable() 方法，看看修改已跟踪的文件时会发生什么：

$ git status On branch main

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

Changes not staged for commit: (use "git add \<file\>..." to update what will be committed)

 (use "git restore \<file\>..." to discard changes in working directory) modified: src/main/java/com/example/minimall/entity/OrderStatus.java

no changes added to commit (use "git add" and/or "git commit -a") $ git diff

diff --git a/src/main/java/com/example/minimall/entity/OrderStatus.java b/src/main/java/com/example/minimall/entity/OrderStatus.java

index a889ac6..0165ffc 100644 --- a/src/main/java/com/example/minimall/entity/OrderStatus.java

+++ b/src/main/java/com/example/minimall/entity/OrderStatus.java @@ -18,4 +18,9 @@ public enum OrderStatus {

 public String getDescription() { return description;

 } +

\+ /\*\* 只有待支付的订单可以取消；已支付的订单只能走退款流程 \*/ + public boolean isCancellable() {

\+ return this == PENDING\_PAYMENT; + }

 } $ git add src/main/java/com/example/minimall/entity/OrderStatus.java

$ git diff $ git diff --staged

（输出与上面的 git diff 完全相同，此处省略） $ git commit -m "feat(order): OrderStatus 新增 isCancellable 方法"

\[main 8ec50b0\] feat(order): OrderStatus 新增 isCancellable 方法 1 file changed, 5 insertions(+)

### 修改后文件处于“已修改、未暂存”； git add 之后 git diff 输出为空，因为工作区与暂存区已经一致，

### 要用 git diff --staged 才能看到即将提交的内容。第三次修改给 README 补充环境要求，对已跟踪的文 件可以用 -a 把暂存和提交合成一步：

$ git commit -am "docs: README 补充环境要求" \[main baac350\] docs: README 补充环境要求

 1 file changed, 5 insertions(+)

### 常见错误 以为 git commit -a 会提交所有文件

### 错误理解： git commit -am 等于 git add . 加 git commit 。

### 后果： -a 只暂存已被跟踪的文件的修改和删除，新建的文件不会被包含。新写的类没有进入提交，同 事拉下代码后编译失败，你的电脑上却一切正常。

### 正确做法：有新文件时先 git add ；提交前用 git status 确认没有遗漏的 Untracked files 。

## 17.4.5 git diff：看清改了什么 MUST KNOW

读懂上面的统一差异格式（unified diff）是 Code Review 的基本功： diff --git a/... b/... 表示比较同 一文件的旧版本 a 与新版本 b； index a889ac6..0165ffc 是新旧内容在 Git 中的对象 ID（见本节末的“深入 原理”）； @@ -18,4 +18,9 @@ 表示这一块差异（hunk）在旧文件中从第 18 行起共 4 行、在新文件中从第 18 行起共 9 行，后面的 public enum OrderStatus { 是 Git 找到的上下文；以空格开头的是未改动的行， + 是新增， - 是删除，修改一行显示为一删一增。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

| **命令** | **比较的两边** | **回答的问题** |
| --- | --- | --- |
| git diff | 工作区与暂存区 | 哪些修改还没 add？ |
| git diff --staged | 暂存区与最近一次提交 | 这次提交会包含什么？ |
| git diff HEAD | 工作区与最近一次提交 | 距上次提交一共改了什么？ |
| git diff 提交A 提交B | 两个提交 | 两个版本之间改了什么？ |
| git diff main feature/x | 两个分支的最新提交 | 两个分支此刻的代码有什么不同？ |
| git diff main...feature/x | 两者的共同祖先与分支的最新提交 | 这个分支自创建以来改了什么？ |

### 如果分支创建之后 main 也有了新提交， git diff main feature/x 会把这些新提交的内容显示成“分支删掉

### 了它们”；三个点的写法从两者分叉的位置（17.6.4 节的合并基础）开始比较，只显示分支自己的修改， GitHub 上 PR 的 Files changed 显示的就是这种差异。

### 任何形式都可以加 --stat 只看文件级统计。 HEAD~1 是 HEAD 的父提交， HEAD~2 是父提交的父提交，即沿

### 历史往回数 2 个提交：

$ git diff HEAD~2 HEAD --stat README.md \| 5 +++++

 src/main/java/com/example/minimall/entity/OrderStatus.java \| 5 +++++ 2 files changed, 10 insertions(+)

### 最佳实践 提交前的“三看”

1. **看 git status** ：有没有漏掉的新文件？有没有不该提交的文件（日志、IDE 配置、密钥）？
2. **看 git diff** ：还有没暂存的修改吗？它们应该进这次提交吗？
3. **看 git diff --staged** ：逐行确认即将提交的内容，删掉调试用的打印语句和注释掉的旧代码。

## 17.4.6 git log：查看历史 MUST KNOW

$ git log --oneline baac350 (HEAD -\> main) docs: README 补充环境要求

8ec50b0 feat(order): OrderStatus 新增 isCancellable 方法 23ffd0f chore: 初始化 MiniMall 项目

$ git log --stat -1 commit baac35062e86a6d7e6ba1ada2844b00e55e68fb6 (HEAD -\> main)

Author: Alice \<alice@example.com\> Date: Sun Nov 1 20:30:36 2026 +0800

 docs: README 补充环境要求

 README.md \| 5 +++++ 1 file changed, 5 insertions(+)

$ git log --oneline --author=Alice -- README.md baac350 (HEAD -\> main) docs: README 补充环境要求

23ffd0f chore: 初始化 MiniMall 项目

### 历史按时间倒序排列。常用选项：

| **选项** | **作用** |
| --- | --- |
| --oneline | 每个提交一行：短哈希 + 提交信息 |

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

| **选项** | **作用** |
| --- | --- |
| --graph --all | 画出所有分支的分叉与合并结构 |
| -5 | 只显示最近 5 个提交 |
| --stat / -p | 附带文件统计 / 完整差异 |
| --author=Alice | 只看某人的提交 |
| -- 路径 | 只看修改过某个文件或目录的提交 |
| --since="2 weeks ago" | 只看某个时间之后的提交 |

### 在终端中，输出较长时 git log 会进入分页器：空格翻页， q 退出。

## 17.4.7 git clone：获取已有的仓库 MUST KNOW

### 加入一个已有的项目时，用 git clone 把远程仓库完整复制到本地：

**Shell**

git clone https://github.com/minimall-team/minimall.git _# HTTPS 地址_ git clone git@github.com:minimall-team/minimall.git _# SSH 地址_

git clone git@github.com:minimall-team/minimall.git minimall-dev _# 指定目录名_

### git clone 一次完成四件事：下载远程仓库的全部历史；把远程仓库登记为 origin ；创建本地 main 并让它

### 跟踪远程的 main ；把最新版本检出到工作区。两种地址的认证方式见 17.7.5 节，Bob 加入项目时（17.7.2 节）你会看到真实输出。

## 17.4.8 重命名与删除：git mv 与 git rm MUST KNOW

### 删除或重命名已跟踪的文件，用 git rm 文件 、 git mv 旧名 新名 ，删除和改名会直接进入暂存区。在

### Windows 上，只改大小写的重命名必须用 git mv ，例如第 3 章练习 3-13 中把 orderService.java 改为 OrderService.java ：

$ git config core.ignorecase true

$ mv orderService.java OrderService.java $ git status --short

$ git mv orderService.java OrderService.java $ git status --short

R orderService.java -\> OrderService.java

### Windows 文件系统不区分大小写，Git 会自动设置 core.ignorecase=true ，所以用 mv 或资源管理器改大小 写后 git status 什么也看不到，仓库里仍是旧文件名，Linux 上的构建照样失败。用 git mv 后出现了 R （renamed）标记，提交后文件名才真正改过来。

### 深入原理 .git 目录里到底存了什么？

### 在 Alice 的仓库中可以亲眼看到 17.2.4 节描述的结构：

$ cat .git/HEAD ref: refs/heads/main

$ cat .git/refs/heads/main baac35062e86a6d7e6ba1ada2844b00e55e68fb6

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作 `$ git cat-file -p HEAD`

```
tree c56d61c63509ea6066a7aaf20044585665d9891cparent 8ec50b02124dc9e29becd648a45cd7c8beae57e8
author Alice <alice@example.com> 1793536236 +0800committer Alice <alice@example.com> 1793536236 +0800
```

` docs: README  `补充环境要求 `$ git cat-file -p HEAD^{tree}`

```
100644 blob 67253f30b3632914da704c61f1d8a4eddcb7e0b2    .gitattributes040000 tree 9cffc8f210cbf4195d2e4aefec3909cde0c7401e    .idea
100644 blob 84bb0d15e9baf7db23f4a5115e61019335c0e5b0    README.md100644 blob 1ed3b3953baf8aeecf36269a5bde394e0c5851c5    minimall.iml
040000 tree 6ec3d7615fb20b2644f179c0c3c02ad91b321d6b    src$ git cat-file -p HEAD~2:README.md
```

` # MiniMall  `迷你商城

《` Java  `后端开发完整自学教材》的贯穿示例项目：一个迷你电商后端。

`.git/HEAD` 只有一行 `ref: refs/heads/main` ，分支文件里只有一个提交 ID，这就是“HEAD 指向分 支、分支指向提交”的全部实现。底层命令 `git cat-file` 显示 Git 用三种对象保存历史：**blob** 保存一 个文件的内容（不含文件名）；**tree** 表示一个目录，列出每个文件名对应的 blob 和每个子目录对应的 tree；**commit** 指向一个顶层 tree（项目快照），并记录父提交、作者、提交者、时间戳和提交信息。 对象 ID 是对内容计算的哈希值，这叫**内容寻址（content-addressable）**：内容相同，ID 就相同。笔 者把整个实验从头运行了两遍，提交 ID 每次都不同（时间戳变了）， `README.md` 的 blob ID 两次都是 `84bb0d1` 。所以“每个提交都是完整快照”并不浪费空间：没变的文件直接复用已有的 blob，Git 还会 把对象打包并做增量压缩。 `HEAD~2:README.md` 这种写法可以直接读出任意历史版本中的文件。 `.git` 中 还有 `index` （暂存区）、 `config` （仓库级配置）、 `hooks/` （钩子脚本，练习 17-12）和 `logs/` （17.8.6 节 reflog 的来源）。执行 `git gc` 或克隆仓库后，部分分支指针会被合并存进 `.git/packed-` `refs` 这一个文件，这时 `refs/heads/` 下不一定找得到对应的小文件。Git 官方已计划在 Git 3.0 中把新 仓库默认的哈希算法从 SHA-1 换成 SHA-256（提交 ID 变成 64 位十六进制），并把引用的默认存储格 式换成 reftable，原理不变。 **ADVANCED**

**调试训练** **fatal: not a git repository** **现象（Symptom）**：刚打开终端输入 `git status` ，Git 直接报错。

**错误信息（Error Message）**：

```
$ git status
fatal: not a git repository (or any of the parent directories): .git
```

**可能原因（Possible Causes）**：1. 终端打开在用户主目录等不属于任何仓库的位置。2. `cd` 到了错误 的目录，例如项目的上一级。3. 项目从未执行过 `git init` ，或者是从网上下载的 zip 包（不含 `.git` ）。4. `.git` 被误删。

**排查过程（Investigation）**：1. `pwd` 确认当前目录。2. `ls -a` （PowerShell 中用 `Get-ChildItem -` `Force` ）查看有没有 `.git` 。注意报错中的 `or any of the parent directories` ：Git 会从当前目录逐级 向上寻找 `.git` ，所以在仓库的任意子目录中执行 Git 命令都没问题，一路找到磁盘根目录都没找到才会 报错。3. 在确定是仓库的目录里执行 `git rev-parse --show-toplevel` ，它会打印仓库根目录。 **根本原因（Root Cause）**：当前目录及其所有上级目录中都没有 `.git` 。

**修复（Fix）**：

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

**Shell**

cd D:/git-lab/alice/minimall _# 进入项目根目录（换成你的路径）_ git status

_# 从未纳入版本控制的新项目才执行 git init；远程已有的项目应该 git clone_

### 预防（Prevention）：使用 IDEA 自带的终端，它默认在项目根目录；留意 Git Bash 提示符末尾有没 有分支名。

| **17.5 .gitignore：哪些文件不该进仓库**  | **MUST KNOW** |
| --- | --- |
| **17.5.1 哪些文件不该提交 MUST KNOW** |  |
| Alice 用 IDEA 编译、运行了一次项目，又在本地建了 .env |  文件保存数据库密码，再看状态： |

$ git status On branch main

Changes not staged for commit: (use "git add \<file\>..." to update what will be committed) (use "git restore \<file\>..." to discard changes in working directory) modified: .idea/workspace.xml

Untracked files: (use "git add \<file\>..." to include in what will be committed) .env

 logs/ target/

no changes added to commit (use "git add" and/or "git commit -a")

| **类别** | **例子** | **为什么不提交** |
| --- | --- | --- |
| 构建产物 | target/ 、 \*.class 、 \*.jar | 可由源码重新生成；体积大，每次构建都变 |
| IDE 配置 | .idea/ 、 \*.iml | 因人而异，频繁变化，必然引发冲突 |
| 日志 | logs/ 、 \*.log | 运行时产生，与源码无关 |
| 本地环境与密钥 | .env 、本地专用配置 | 一旦提交就等于泄露（17.8 节） |
| 系统文件 | .DS\_Store 、 Thumbs.db | 操作系统自动生成 |

## 17.5.2 编写 .gitignore MUST KNOW

### 在项目根目录创建 .gitignore ，每行一条规则，匹配的未跟踪文件会被 Git 忽略：

### .gitignore

\# ===== 构建输出：Maven 编译、打包的产物（第 18 章）===== target/

\# ===== IntelliJ IDEA：个人的项目配置与模块文件 ===== .idea/

\*.iml

\# ===== 日志 ===== logs/

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

\*.log

\# ===== 本地环境变量与密钥：绝对不能提交 ===== .env

.env.\* !.env.example

\# ===== 操作系统生成的文件 ===== .DS\_Store

Thumbs.db

| **写法** | **含义** |
| --- | --- |
| # 注释 | 以 # 开头的行是注释 |
| target/ | 以 / 结尾只匹配目录，任意层级下名为 target 的目录 |
| \*.log | \* 匹配除 / 以外的任意字符 |
| /build | 以 / 开头，只匹配仓库根目录下的 build |
| docs/\*.pdf | 只匹配 docs 目录下直接存放的 pdf |
| \*\*/generated/ | \*\* 匹配任意层级的目录 |
| !.env.example | 以 ! 开头表示例外，重新包含被前面规则忽略的文件 |

### ! 有一个限制：上级目录已被忽略时，无法用 ! 把其中的文件单独加回来，因为 Git 根本不会进入被忽略的

### 目录（练习 17-9）。保存后验证， git check-ignore -v 会显示某个文件被哪个文件第几行的规则忽略：

$ git status ...（省略提示行）

 modified: .idea/workspace.xml ...（省略提示行）

 .gitignore $ git check-ignore -v target/classes/com/example/minimall/entity/OrderStatus.class \\ .env logs/minimall.log

.gitignore:2:target/ target/classes/com/example/minimall/entity/OrderStatus.class .gitignore:13:.env .env

.gitignore:9:logs/ logs/minimall.log $ git add target

The following paths are ignored by one of your .gitignore files: target

hint: Use -f if you really want to add them. hint: Disable this message with "git config set advice.addIgnoredFile false" $ git add .gitignore

$ git commit -m "chore: 添加 .gitignore" \[main 8762bdb\] chore: 添加 .gitignore

 1 file changed, 19 insertions(+) create mode 100644 .gitignore

### .env 、 logs/ 、 target/ 从未跟踪列表中消失了，误执行 git add target 也会被拒绝。 .gitignore 本身要 提交，让全队使用同一套规则。可是 modified: .idea/workspace.xml 仍然顽固地留在列表里。

## 17.5.3 已经被跟踪的文件：git rm --cached MUST KNOW

### 原因是 .gitignore 只对未跟踪的文件生效， .idea/ 在第一次提交时已经被跟踪了：

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

$ git check-ignore -v .idea/workspace.xml $ git check-ignore -v --no-index .idea/workspace.xml

.gitignore:5:.idea/ .idea/workspace.xml $ git rm -r --cached .idea minimall.iml

rm '.idea/misc.xml' rm '.idea/workspace.xml'

rm 'minimall.iml' $ git status

On branch main Changes to be committed:

 (use "git restore --staged \<file\>..." to unstage) deleted: .idea/misc.xml

 deleted: .idea/workspace.xml deleted: minimall.iml

$ git commit -m "chore: 停止跟踪 IDEA 配置文件" \[main cd769aa\] chore: 停止跟踪 IDEA 配置文件

 3 files changed, 10 deletions(-) delete mode 100644 .idea/misc.xml

 delete mode 100644 .idea/workspace.xml delete mode 100644 minimall.iml

$ git status On branch main

nothing to commit, working tree clean

### check-ignore 默认会考虑暂存区，已跟踪的文件不算被忽略，所以第一条没有输出； --no-index 只看规则

### 本身，才显示规则确实匹配。 git rm --cached 只从暂存区（Git 的跟踪记录）中删除，不删除磁盘上的文 件， -r 表示递归处理目录；提交后它们变成“未跟踪且被忽略”，状态终于干净了。历史中的旧提交仍包含 这些文件， --cached 只影响之后的提交。

### 警告 同事拉取这个提交后，Git 会删除他们本地的这些文件

### 在 Git 看来， cd769aa “删除”了 .idea/ 和 minimall.iml 。同事 git pull 拿到这个提交时，Git 会

### 把这些文件从他们的工作区中删掉，笔者用两个克隆实测确实如此；在自己的仓库里检出更早的版本再 切回来，也会发生同样的事。IDEA 的配置可以重新生成，问题不大；但如果停止跟踪的是保存了个人设 置的本地配置文件，就要提前通知同事备份。最好的办法是从一开始就写好 .gitignore 。

### 常见错误 .gitignore 写了却不生效

### 错误做法：发现 target/ 被提交了，只在 .gitignore 里加上 target/ 。

### 后果：规则对已跟踪的 target/ 无效，每次构建后 git status 都列出一大堆 .class 的修改，稍不留 神又被提交，合并时还会制造大量无意义的冲突。

### 正确做法：执行 git rm -r --cached target 并提交；用 git check-ignore -v --no-index 路径 确认

### 规则写对了。

### 最佳实践 .gitignore 的团队约定

1. **项目第一天、第一次提交之前就加 .gitignore** 。
2. **从成熟模板开始**：GitHub 官方的 gitignore 模板仓库（github/gitignore）提供 Java、Maven 等 模板；第 30 章 Spring Initializr 生成的项目也自带一份。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

3. **提交示例而不是真实配置**：仓库里放只有变量名的 .env.example ，每人复制一份 .env 填自己的 值，这就是 !.env.example 的用途。
4. **个人习惯产生的文件放全局忽略**：写进个人文件，用 git config --global core.excludesFile 文件

### 路径 设为全局忽略，不必改项目的 .gitignore 。

5. **不要随手 git add -f** 强制添加被忽略的文件。

### 17.6 分支：并行开发的基础 MUST KNOW

## 17.6.1 为什么需要分支 MUST KNOW

### Alice 正在开发“订单服务”，写到一半，测试同学报告线上有个紧急 bug。如果所有修改都直接写在 main

### 上，她要么把写了一半的代码一起交出去，要么手忙脚乱地删掉自己的修改。分支（Branch） 让每项工作在 独立的分支上进行、互不干扰， main 始终保持可运行、可发布，功能完成并评审后再合并回来。分支只是一 个指针（17.2.4 节），创建和切换几乎没有成本，所以团队里每个需求、每个 bug 修复都开一个分支。

## 17.6.2 创建与切换：git branch 与 git switch MUST KNOW

$ git branch

- main $ git switch -c feature/order-service

Switched to a new branch 'feature/order-service' $ git add src/main/java/com/example/minimall/service/OrderService.java

$ git commit -m "feat(order): 新增 OrderService 校验订单能否取消" \[feature/order-service 38b42ea\] feat(order): 新增 OrderService 校验订单能否取消

 1 file changed, 14 insertions(+) create mode 100644 src/main/java/com/example/minimall/service/OrderService.java

$ git branch -v

- feature/order-service 38b42ea feat(order): 新增 OrderService 校验订单能否取消 main cd769aa chore: 停止跟踪 IDEA 配置文件

$ git log --oneline --graph --all -3

- 38b42ea (HEAD -\> feature/order-service) feat(order): 新增 OrderService 校验订单能否取消
- cd769aa (main) chore: 停止跟踪 IDEA 配置文件
- 8762bdb chore: 添加 .gitignore

### git branch 列出本地分支， \* 标出当前分支； git switch -c 名字 基于当前提交创建新分支并切换过去。 这次提交只让 feature/order-service 前进到 38b42ea ， main 仍停在 cd769aa 。提交的文件如下：

**src/main/java/com/example/minimall/service/OrderService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.entity.OrderStatus;

_/\*\* 订单业务逻辑（第 32 章会把它放进完整的分层架构） \*/_ public class OrderService {

 _/\*\* 校验订单能否取消，不能取消时抛出异常 \*/_ public void checkCancellable(String orderNo, OrderStatus status) {

 if (!status.isCancellable()) { throw new IllegalStateException("订单不能取消");

 }

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

 } }

### 切换分支时，Git 会把工作区替换成目标分支的内容：此时 git switch main ， OrderService.java 会从工作 区消失，切回来又会出现。未提交的修改会跟着你切换；如果它们与目标分支冲突，Git 会拒绝切换（17.9 节）。分支名通常带类型前缀，团队应统一约定：

| **前缀** | **用途** | **例子** |
| --- | --- | --- |
| feature/ | 新功能 | feature/order-cancel |
| fix/ | 普通缺陷修复 | fix/stock-negative |
| hotfix/ | 线上紧急修复 | hotfix/payment-npe |
| release/ | 发布准备（部分团队使用） | release/1.2.0 |

### 其他常用操作： git branch -m 新名字 重命名当前分支， git branch -d 名字 删除已合并的分支， git branch -D 名字 强制删除未合并的分支， git switch - 回到上一个分支。

## 17.6.3 fast-forward 合并 MUST KNOW

$ git switch main Switched to branch 'main'

$ git merge feature/order-service Updating cd769aa..38b42ea

Fast-forward .../java/com/example/minimall/service/OrderService.java \| 14 ++++++++++++++

 1 file changed, 14 insertions(+) create mode 100644 src/main/java/com/example/minimall/service/OrderService.java

### git merge 分支名 把指定分支合并进当前分支。 Fast-forward （快进）说明：分支创建以来 main 没有新提

### 交， 38b42ea 就在 main 的“正前方”，Git 只需把 main 指针前移，不产生新提交：

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 合并前

### 38b42ea feature/order-service

### cd769aa

### main

### 合并后：main 直接前移

### feature/order-service

### cd769aa 38b42ea

### main

## 17.6.4 三方合并 MUST KNOW

### 更常见的情况是：你在分支上开发时， main 也在前进。Alice 新建分支开发 ProductStatus 枚举，期间又在 main 上更新了 README：

$ git switch -c feature/product-status Switched to a new branch 'feature/product-status'

$ git add . $ git commit -m "feat(product): 新增 ProductStatus 商品状态枚举" \[feature/product-status fcef67f\] feat(product): 新增 ProductStatus 商品状态枚举 1 file changed, 7 insertions(+)

 create mode 100644 src/main/java/com/example/minimall/entity/ProductStatus.java $ git switch main

Switched to branch 'main' $ git commit -am "docs: README 增加已完成功能列表"

\[main 173351f\] docs: README 增加已完成功能列表 1 file changed, 4 insertions(+)

$ git log --oneline --graph --all

- 173351f (HEAD -\> main) docs: README 增加已完成功能列表 \| \* fcef67f (feature/product-status) feat(product): 新增 ProductStatus 商品状态枚举 \|/
- 38b42ea (feature/order-service) feat(order): 新增 OrderService 校验订单能否取消 ...（以下 5 个更早的提交省略）

$ git merge --no-edit feature/product-status Merge made by the 'ort' strategy.

 src/main/java/com/example/minimall/entity/ProductStatus.java \| 7 +++++++ 1 file changed, 7 insertions(+)

 create mode 100644 src/main/java/com/example/minimall/entity/ProductStatus.java $ git log --oneline --graph --all

- 601291f (HEAD -\> main) Merge branch 'feature/product-status'

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

\|\\ \| \* fcef67f (feature/product-status) feat(product): 新增 ProductStatus 商品状态枚举

- \| 173351f docs: README 增加已完成功能列表 \|/
- 38b42ea (feature/order-service) feat(order): 新增 OrderService 校验订单能否取消 ...（以下 5 个更早的提交省略）

$ git cat-file -p HEAD tree 4bc98016f60ece01b843a6effdc603366da33e75

parent 173351ffefb012129e31dbcefd02ab8af6c6db7b parent fcef67f5e1f7d7a8c38f5e3a92c7ad4cb0c4d407

author Alice \<alice@example.com\> 1793536244 +0800 committer Alice \<alice@example.com\> 1793536244 +0800

Merge branch 'feature/product-status'

两条线各自前进了， main 已不在分支的正前方，无法快进。Git 进行**三方合并（three-way merge）**：找到 共同祖先 38b42ea （合并基础，merge base），分别比较“祖先 → main”和“祖先 → 分支”的修改，合 在一起后生成一个**合并提交（merge commit）** 601291f 。 git cat-file 显示它有**两个 parent**，这是合并 提交唯一的特殊之处：

### main

cd769aa 38b42ea

173351f README601291f 合并提交

### feature/product-status

fcef67f ProductStatus

### 'ort' 是 Git 2.34 起默认的合并策略（此前是 recursive ）。不带 --no-edit 时，Git 会打开编辑器让你确

### 认合并提交的信息，保存退出即可。两边修改了同一处时 Git 无法自动决定，就会产生冲突（17.10 节）。 git merge --no-ff 分支名 则在能快进时也强制生成合并提交，从而在历史中保留功能分支的边界，GitHub 的“Create a merge commit”就是这种效果。合并后删除分支：

$ git branch --merged feature/order-service

 feature/product-status

- main $ git branch -d feature/order-service feature/product-status

Deleted branch feature/order-service (was 38b42ea). Deleted branch feature/product-status (was fcef67f).

### 删除分支只是删除指针，提交已合并进 main ，一个也不会丢。

## 17.6.5 git checkout：一个命令，三种用途 MUST KNOW

### 在 git switch 出现之前，切换分支用的是 git checkout ，至今大量教程和老同事仍在用。它身兼数职，容

### 易误用：

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

| **目的** | **旧写法（checkout）** | **新写法** |
| --- | --- | --- |
| 切换到已有分支 | git checkout main | git switch main |
| 创建并切换到新分支 | git checkout -b feature/x | git switch -c feature/x |
| 丢弃工作区中某个文件的修改 | git checkout -- README.md | git restore README.md |
| 查看某个历史提交 | git checkout 8ec50b0 | git switch --detach 8ec50b0 |

$ git checkout -b demo/checkout Switched to a new branch 'demo/checkout'

$ git checkout main Switched to branch 'main'

$ git checkout -- README.md $ git status --short

### 第三条命令执行前，笔者故意在 README 末尾加了一行；执行后没有任何输出，修改却已消失，没有确认、 无法撤销。 -- 告诉 Git 后面是文件名而不是分支名。正因为同一个命令既能切换分支、又能悄无声息地丢弃 修改，Git 才把它拆成了职责单一的 switch 和 restore 。

### 版本说明 git switch 与 git restore

### git switch 与 git restore 在 Git 2.23（2019 年）中引入，最初标注为实验性命令，Git 2.51 正式宣 布它们不再是实验性的。Git 官方的“不兼容变更计划”文档同时明确， git checkout 仍被广泛使用， 三个命令都会长期保留。本书优先使用 switch 与 restore ，但你必须能读懂 checkout 。

### 调试训练 detached HEAD——提交“消失”了

### 现象（Symptom）：Alice 想看看 OrderStatus 早期的样子，切换到第二个提交，顺手改了 README

### 并提交；切回 main 后，那次提交在 git log 中找不到了。

### 错误信息（Error Message）： git switch 直接拒绝了，改用 git checkout 才成功，并给出了长长的 警告：

$ git switch 8ec50b0 fatal: a branch is expected, got commit '8ec50b0'

hint: If you want to detach HEAD at the commit, try again with the --detach option. $ git checkout 8ec50b0

Note: switching to '8ec50b0'.

You are in 'detached HEAD' state. You can look around, make experimental changes and commit them, and you can discard any commits you make in this

state without impacting any branches by switching back to a branch. ...（省略关于 git switch -c 的建议）

HEAD is now at 8ec50b0 feat(order): OrderStatus 新增 isCancellable 方法 $ git commit -am "test: 在旧版本上做个实验"

\[detached HEAD 2372993\] test: 在旧版本上做个实验 1 file changed, 2 insertions(+)

$ git switch main Warning: you are leaving 1 commit behind, not connected to

any of your branches:

 2372993 test: 在旧版本上做个实验

If you want to keep it by creating a new branch, this may be a good time to do so with:

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

 git branch \<new-branch-name\> 2372993 Switched to branch 'main'

**可能原因（Possible Causes）**：1. 用 git checkout 提交ID 或 git checkout 标签名 切换到了提交而 不是分支。2. 在 IDEA 的 Git 日志中对某个提交选择了 Checkout Revision。3. git rebase 停在中途 时 HEAD 也处于分离状态（17.14 节）。

**排查过程（Investigation）**：1. 当时 git status 的第一行是 HEAD detached at 8ec50b0 ，而不是 On branch 某某 。2. cat .git/HEAD 会看到里面直接是一个提交 ID，而不是 ref: refs/heads/main 。3. 切 回分支时的 Warning 列出了被留下的提交 2372993 ；警告被刷掉了也可以用 17.8.6 节的 git reflog 找到它。

**根本原因（Root Cause）**：**分离头指针（detached HEAD）** 是指 HEAD 直接指向一个提交而不是某 个分支。此时的新提交只被 HEAD 引用，HEAD 一切走就没有分支指向它， git log 自然看不到；长期 无人引用的提交最终会被 Git 的垃圾回收清理。

**修复（Fix）**：给它建一个分支就救回来了；不需要时 -d 会拒绝删除未合并的分支，要用 -D ：

$ git branch rescue/old-version 2372993 $ git branch -d rescue/old-version

error: the branch 'rescue/old-version' is not fully merged hint: If you are sure you want to delete it, run 'git branch -D rescue/old-version' hint: Disable this message with "git config set advice.forceDeleteBranch false"

$ git branch -D rescue/old-version Deleted branch rescue/old-version (was 2372993).

还没离开分离状态时，直接 git switch -c 新分支名 即可保留全部新提交。 **预防（Prevention）**：只想查看旧版本，用 git show 提交ID:文件路径 或 git log -p ，不必切过 去；要在旧版本上做实验，先 git switch -c experiment 提交ID 。 git switch 默认拒绝分离 HEAD， 这正是推荐它的原因之一。

### 17.7 远程仓库：与团队同步 MUST KNOW

到目前为止，Alice 的提交都只在她自己的电脑上。要与同事协作，需要一个大家都能访问的**远程仓库** **（Remote Repository）**。

### 17.7.1 添加远程仓库并推送：git remote 与 git push MUST KNOW

远程仓库是同一个仓库存放在别处的副本，通常托管在 GitHub、GitLab 或公司自建的服务器上。本节用 git init --bare 在本机创建一个**裸仓库（bare repository）** 模拟 GitHub：裸仓库没有工作区，只有 .git 里的内容，托管平台的服务器上存放的正是裸仓库。真实项目中，你先在 GitHub 网页上新建一个空仓 库，再把下面的本地路径换成它的地址，例如 git@github.com:minimall-team/minimall.git 。

$ git init --bare minimall.git Initialized empty Git repository in D:/git-lab/server/minimall.git/

$ git remote add origin D:/git-lab/server/minimall.git $ git remote -v

origin D:/git-lab/server/minimall.git (fetch) origin D:/git-lab/server/minimall.git (push)

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

$ git push -u origin main Enumerating objects: 59, done.

...（省略打包与传输进度） To D:/git-lab/server/minimall.git

 \* \[new branch\] main -\> main branch 'main' set up to track 'origin/main'.

$ git branch -vv

- main 601291f \[origin/main\] Merge branch 'feature/product-status'
- git remote add origin 地址 给远程仓库起一个本地名字， origin 是约定俗成的默认名； git remote - v 列出远程仓库及地址，地址错了用 git remote set-url origin 新地址 修改。
- git push -u origin main 把本地 main 推送到 origin ， \* \[new branch\] 表示远程新建了 main 分支。
- -u （ --set-upstream ）建立**跟踪关系（tracking）**：本地 main 的上游（upstream）是

### origin/main ，此后在这个分支上直接执行 git push 、 git pull 即可。 git branch -vv 中的 \[origin/main\] 就是上游， -u 每个分支只需在第一次推送时加。

## 17.7.2 同事加入：git clone MUST KNOW

### Bob 克隆仓库，并设置自己的身份。本章在同一台电脑上模拟两个人，用户级配置是 Alice 的，所以 Bob 用

### 不带 --global 的仓库级配置覆盖它（17.3.2 节）：

$ git clone D:/git-lab/server/minimall.git Cloning into 'minimall'...

done. $ cd minimall

$ git config user.name "Bob" $ git config user.email "bob@example.com"

$ git branch -a

- main remotes/origin/HEAD -\> origin/main

 remotes/origin/main

### git branch -a 同时列出本地分支和远程跟踪分支（remote-tracking branch）。 origin/main 是本地仓 库中的只读指针，记录着上一次与远程通信时远程 main 的位置； origin/HEAD 记录远程的默认分支。从 GitHub 克隆时，输出中还会多出几行 remote: 开头的传输进度。

## 17.7.3 git fetch：先看看别人改了什么 MUST KNOW

### Bob 补充了 README 的本地运行步骤并推送，远程 main 前进到 8457fa2 。Alice 这时查看状态：

$ git status On branch main

Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean $ git fetch

...（省略 remote: 开头的 4 行传输进度） From D:/git-lab/server/minimall

 601291f..8457fa2 main -\> origin/main $ git status

On branch main Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.

 (use "git pull" to update your local branch)

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作 `nothing to commit, working tree clean`

```
$ git log --oneline --graph --all -3
```

- ` 8457fa2 (origin/main, origin/HEAD) docs: README  `补充本地运行步骤

```
*   601291f (HEAD -> main) Merge branch 'feature/product-status'|\
```

` | * fcef67f feat(product):  `新增`  ProductStatus  `商品状态枚举

第一次 `git status` 说“与 `origin/main` 一致”，远程却已经有了新提交，这是初学者最容易误解的地方： `git status` **不联网**，它比较的是本地 `main` 与本地记录的 `origin/main` 。 `git fetch` 联网下载新提交，把 `origin/main` 从 `601291f` 更新到 `8457fa2` ，但**不改动你的分支和工作区**，所以永远安全。先 fetch，用 `git` `log --graph --all` 或 `git diff main origin/main` 看清别人改了什么，再决定怎样合并：

Bob 的本地仓库 远程仓库 origin Alice 的本地仓库

git push：远程 main 前进到 8457fa2

|  | git status：仍显示 up to date（没有联网）git fetch |
| --- | --- |

下载新提交，origin/main 更新为 8457fa2 git merge origin/main：main 前进（git pull 的第二步）

### 17.7.4 git pull = fetch + merge MUST KNOW

```
$ git pull
Updating 601291f..8457fa2
Fast-forward
 README.md | 5 +++++
 1 file changed, 5 insertions(+)
```

`git pull` **等于先** `git fetch` **，再把上游分支合并进当前分支**（默认用 merge）。Alice 本地没有新提交，所 以是快进；刚才已经 fetch 过，这次没有下载信息。如果双方都有新提交，第二步就需要真正的三方合并，或 者改用 rebase（17.13 节），行为由 `pull.rebase` 配置决定：

| **配置** | **本地与远程分叉时的行为** |
| --- | --- |
| `pull.rebase false` | 用 merge 合并，生成合并提交（Git for Windows 安装时的默认选择） |
| `pull.rebase true` | 用 rebase 把本地提交接到远程提交之后，历史保持直线 |
| `pull.ff only` | 只允许快进，分叉时报错，由你手动处理 |

没有任何相关配置的电脑（例如新装 Git 的 macOS、Linux）上，分叉时 `git pull` 会拒绝执行并要求你先 选择，下面的调试训练会看到。团队最好统一约定一种方式。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 调试训练 push 被拒绝：! \[rejected\] fetch first / non-fast-forward

### 现象（Symptom）：Bob 新增 CONTRIBUTING.md 并推送。Alice 不知情，在本地提交了

### ProductStatus 的修改，推送被拒绝；她先 fetch 再推，又被拒绝。

### 错误信息（Error Message）：

$ git push To D:/git-lab/server/minimall.git

 ! \[rejected\] main -\> main (fetch first) error: failed to push some refs to 'D:/git-lab/server/minimall.git' hint: Updates were rejected because the remote contains work that you do not hint: have locally. This is usually caused by another repository pushing to hint: the same ref. If you want to integrate the remote changes, use hint: 'git pull' before pushing again.

hint: See the 'Note about fast-forwards' in 'git push --help' for details. $ git fetch

...（省略传输进度） $ git push

To D:/git-lab/server/minimall.git ! \[rejected\] main -\> main (non-fast-forward)

error: failed to push some refs to 'D:/git-lab/server/minimall.git' hint: Updates were rejected because the tip of your current branch is behind hint: its remote counterpart. If you want to integrate the remote changes, ...（省略其余 2 行提示）

### 可能原因（Possible Causes）：1. 同事在你上次同步之后推送了新提交（最常见）。2. 你用 commit -

### -amend 或 reset 改写了已推送的提交。3. 有人强制推送过远程分支。

### 排查过程（Investigation）： fetch first 表示远程有你从未见过的提交；fetch 之后报错变成 non- fast-forward ，意思是远程分支不在你的分支的正后方。用 git status 与 git log --graph --all 查 看分叉：

$ git status On branch main

Your branch and 'origin/main' have diverged, and have 1 and 1 different commits each, respectively.

 (use "git pull" if you want to integrate the remote branch with yours)

nothing to commit, working tree clean $ git log --oneline --graph --all -3

- 79280fe (HEAD -\> main) feat(product): ProductStatus 增加中文描述 \| \* 18ee1b5 (origin/main, origin/HEAD) docs: 新增团队协作约定 CONTRIBUTING.md \|/
- 8457fa2 docs: README 补充本地运行步骤

### 根本原因（Root Cause）：远程 main 指向 18ee1b5 ，Alice 的 main 指向 79280fe ，两者分叉。Git 默认只接受快进式推送，即远程当前的提交必须是你推送的提交的祖先，否则接受推送就意味着丢掉 18ee1b5 。拒绝是在保护 Bob 的工作。

### 修复（Fix）：先合并远程的修改再推送。在没有配置 pull.rebase 的电脑上，pull 会先要求你选择 （节选）：

$ git pull hint: You have divergent branches and need to specify how to reconcile them. hint: git config pull.rebase false # merge

hint: git config pull.rebase true # rebase

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

hint: git config pull.ff only # fast-forward only fatal: Need to specify how to reconcile divergent branches.

### Alice 的电脑上系统级配置了 pull.rebase=false ，pull 直接用 merge 合并（ --no-edit 表示使用默认

### 合并信息、不打开编辑器），然后推送成功：

$ git pull --no-edit Merge made by the 'ort' strategy.

 CONTRIBUTING.md \| 5 +++++ 1 file changed, 5 insertions(+)

 create mode 100644 CONTRIBUTING.md $ git push

...（省略传输进度） To D:/git-lab/server/minimall.git

 18ee1b5..db7e4c1 main -\> main

### 合并时如果出现冲突，按 17.10 节解决后再推送。

### 预防（Prevention）：开始工作前和推送前都先同步；尽量在自己的功能分支上工作（17.11 节）。看

### 到 rejected 时绝对不要用 git push --force 了事，它会把同事的提交从远程删掉（练习 17-13）。

## 17.7.5 连接 GitHub：HTTPS 与 SSH Key MUST KNOW

| **方式** | **地址示例** | **认证方式** |
| --- | --- | --- |
| HTTPS | https://github.com/minimall-team/minimall.git | 浏览器登录授权，或个人访问令牌（Personal AccessToken） |
| SSH | git@github.com:minimall-team/minimall.git | SSH 密钥对 |

**HTTPS**：GitHub 早已不接受用账号密码执行 Git 操作。Git for Windows 自带 Git Credential Manager （17.3.2 节的 credential.helper=manager ），第一次推送时会打开浏览器让你登录授权，凭据保存在 Windows 凭据管理器中；没有凭据助手的环境，要在 GitHub 开发者设置中创建个人访问令牌，在提示输入 密码时粘贴令牌。

### SSH：一次配置，长期免密。第一步，生成密钥对（ed25519 是目前推荐的算法）：

$ ssh-keygen -t ed25519 -C "alice@example.com" -f D:/git-lab/misc/ssh/id\_ed25519 -N "" Generating public/private ed25519 key pair.

Your identification has been saved in D:/git-lab/misc/ssh/id\_ed25519 Your public key has been saved in D:/git-lab/misc/ssh/id\_ed25519.pub

The key fingerprint is: SHA256:jrqQAy7lRRj7ge3nio1PAgZRBfM/efEQRlZ/6ftTN2c alice@example.com

...（省略 randomart 图案） $ cat D:/git-lab/misc/ssh/id\_ed25519.pub

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIIuJaTdLRvs83mNYJ49UXv9Ibm5DAEypOoVLYMj+Xbyb alice@example.com

笔者为了演示用 -f 指定了位置、用 -N "" 设置了空口令（演示密钥事后已删除）。你在自己电脑上执行时 去掉这两个参数，按提示回车接受默认位置 ~/.ssh/id\_ed25519 ，并设置一个口令； -C 只是写在公钥末尾的 备注。第二步，复制**公钥**（ .pub 文件的全部内容），在 GitHub 头像菜单中进入 Settings → SSH and GPG keys → New SSH key，粘贴保存。第三步，执行 ssh -T git@github.com 测试：首次连接会询问是否信任 GitHub 的主机指纹，输入 yes ；看到 Hi 你的用户名! You've successfully authenticated, but GitHub

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

`does not provide shell access.` 即配置成功。之后克隆时使用 SSH 地址，已有仓库用 `git remote set-url` `origin git@github.com:minimall-team/minimall.git` 切换。

**警告** **私钥就是你的身份** 没有 `.pub` 后缀的 `id_ed25519` 是**私钥**，相当于你的 GitHub 密码：不要发给任何人，不要提交到任何 仓库，不要放进网盘。只有 `.pub` 公钥可以交给 GitHub 或服务器。怀疑私钥泄露时，立即在 GitHub 上删除对应公钥并重新生成。

### 17.8 撤销与回退 MUST KNOW

“改错了怎么办”是新手最焦虑的问题，也是面试高频题。只要先判断**改动走到了哪一步**，就不会用错命令。

### 17.8.1 先判断：改动走到了哪一步 MUST KNOW

判断：修改已经提交了吗？

没有 已提交

判断：已经 git add 了吗？ 判断：已经推送到远程了吗？

没有 已 add 没有 已推送

git commit --amend 或 git git restore 文件 git restore --staged 文件 git revert 提交

reset 丢弃工作区的修改 移出暂存区，修改保留 新增一个反向提交

改写本地历史

操作失误

git reflog 找回之前的提交

底线只有一条：**只改写自己本地、还没推送的历史；已推送、别人可能已经拉取的提交，只能用 revert 撤** **销。**

### 17.8.2 git restore：丢弃工作区或暂存区的修改 MUST KNOW

Alice 不小心把 `isCancellable()` 改成了 `return true;` ，又在 README 里写了一行还没想好的说明：

```
$ git status --short
 M src/main/java/com/example/minimall/entity/OrderStatus.java
$ git restore src/main/java/com/example/minimall/entity/OrderStatus.java$ git status --short
$ git add README.md$ git status --short
M  README.md
$ git restore --staged README.md
$ git status --short M README.md
```

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

git restore 文件 用暂存区中的版本覆盖工作区，修改被丢弃； git restore --staged 文件 用最近一次提 交覆盖暂存区，相当于撤销 git add ，工作区的修改保留（状态从 M + 空格变回空格 + M ）。 --source=提 交 可以从任意历史版本恢复文件，例如 git restore --source=HEAD~3 README.md 。注意， git restore 文 件 丢掉的是**从未提交过的修改**，Git 没有保存过它们，reflog 也救不回来，执行前先 git diff 确认。

## 17.8.3 git commit --amend：修改最后一次提交 MUST KNOW

### 刚提交就发现提交信息写错了字（“写作约定”应为“协作约定”）：

$ git commit -am "docs: 在 README 中链接写作约定" \[main ac60cf5\] docs: 在 README 中链接写作约定

 1 file changed, 2 insertions(+) $ git commit --amend -m "docs: 在 README 中链接协作约定"

\[main 9972d9b\] docs: 在 README 中链接协作约定 Date: Sun Nov 1 20:30:59 2026 +0800

 1 file changed, 2 insertions(+)

### 漏了文件，就先 git add 它，再 git commit --amend --no-edit （保留原信息）。注意提交 ID 从 ac60cf5

### 变成了 9972d9b ：amend 是用一个新提交替换原提交，所以只能用于尚未推送的提交；对已推送的提交 amend 后再推送，会遇到上面的 non-fast-forward 拒绝。

## 17.8.4 git reset：把分支指针移回过去 MUST KNOW

### git reset 目标提交 的核心动作是把当前分支的指针移到目标提交，被跳过的提交从分支历史中消失。三种

### 模式的区别在于是否顺带重置暂存区和工作区：

| **模式** | **分支指针** | **暂存区** | **工作区** | **典型用途** |
| --- | --- | --- | --- | --- |
| --soft | 移动 | 不变 | 不变 | 撤销提交，修改仍是已暂存，可立刻重新提交 |
| --mixed （默认） | 移动 | 重置 | 不变 | 撤销提交和暂存，修改留在工作区 |
| --hard | 移动 | 重置 | 重置 | 彻底丢弃提交和所有未提交的修改，危险 |

### Alice 在 experiment 分支上做了两次实验性提交，依次演示前两种模式：

$ git log --oneline -3 d6f68eb (HEAD -\> experiment) wip: 实验二

6f1848f wip: 实验一 9972d9b (main) docs: 在 README 中链接协作约定

$ git reset --soft HEAD~1 $ git status --short

M README.md $ git log --oneline -2

6f1848f (HEAD -\> experiment) wip: 实验一 9972d9b (main) docs: 在 README 中链接协作约定

$ git reset HEAD~1 Unstaged changes after reset:

M README.md $ git status --short

 M README.md

### --soft HEAD~1 后分支回到“实验一”，“实验二”的修改仍在暂存区（左列 M ）；不带参数的 git reset HEAD~1 （即 --mixed ）让分支回到 main 的位置并清空暂存区，两次实验的修改都回到工作区（右列 M ）。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

这两种模式很安全，修改都还在，常用来重新组织提交，比如把几个零碎提交合成一个。

**调试训练** **git reset --hard 之后，两个提交“不见了”** **现象（Symptom）**：Alice 想清理工作区，又执行了 `git reset --hard HEAD` 。随后她意识到，那两次 实验性提交已被前面的 reset 移出分支，现在工作区里的修改也没了， `git log` 中再也找不到它们。 **错误信息（Error Message）**：Git 没有报错，只是平静地执行了：

`$ git reset --hard HEAD` ` HEAD is now at 9972d9b docs:  `在`  README  `中链接协作约定

```
$ git status
On branch experiment
nothing to commit, working tree clean
```

**可能原因（Possible Causes）**：1. reset 的目标写错了，例如把 `HEAD~1` 写成 `HEAD~3` 。2. 以为 `--` `hard` 只影响工作区。3. 在错误的分支上执行了 reset。

**排查过程（Investigation）**： `git log` 只显示当前分支能到达的提交，所以看不到它们。改用 `git` `reflog` ，它记录了 HEAD 的每一次移动：

```
$ git reflog -6
9972d9b (HEAD -> experiment, main) HEAD@{0}: reset: moving to HEAD
9972d9b (HEAD -> experiment, main) HEAD@{1}: reset: moving to HEAD~16f1848f HEAD@{2}: reset: moving to HEAD~1
```

` d6f68eb HEAD@{3}: commit: wip:  `实验二 ` 6f1848f HEAD@{4}: commit: wip:  `实验一

```
9972d9b (HEAD -> experiment, main) HEAD@{5}: checkout: moving from main to experiment
```

从下往上读：切换到 `experiment` ，提交“实验一”“实验二”，然后是三次 reset。 `HEAD@{3}` 处的 `d6f68eb` 就是“实验二”，它包含两次实验的全部内容。

**根本原因（Root Cause）**：reset 只是移动了指针，提交对象仍在 `.git/objects` 中，只是暂时没有分 支指向它们。

**修复（Fix）**：把分支重新指回那个提交（也可以写 `git reset --hard HEAD@{3}` ）；不想移动当前分 支，可以用 `git branch rescue d6f68eb` 新建分支指向它：

`$ git reset --hard d6f68eb` ` HEAD is now at d6f68eb wip:  `实验二

`$ git log --oneline -3` ` d6f68eb (HEAD -> experiment) wip:  `实验二

` 6f1848f wip:  `实验一 ` 9972d9b (main) docs:  `在`  README  `中链接协作约定

**预防（Prevention）**：执行 `--hard` 前先 `git status` ，必要时 `git stash` 或做一个临时提交。reflog 只能找回**提交过的内容**，只存在于本地，默认保留 90 天（从任何分支都无法到达的条目默认保留 30 天），过期后提交才可能被垃圾回收删除。

### 17.8.5 git revert：安全撤销已推送的提交 MUST KNOW

Alice 推送了提交 `d38e24b` ，让“已支付”的订单也能取消。测试同学发现这违反了第 8 章的状态机规则：已 支付的订单不能取消，只能走退款（ `PAID → REFUNDED` ）。这个提交已经在远程，Bob 很可能已经拉取，所以 要用 revert：

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作 `$ git revert --no-edit d38e24b`

` [main c8505f1] Revert "feat(order):  `已支付订单也允许取消" `  Date: Sun Nov 1 20:31:06 2026 +0800 `

```
 1 file changed, 1 insertion(+), 1 deletion(-)$ git log -1
commit c8505f15ca4003337dd9d56fb6a2ce1cf3902ed5 (HEAD -> main)Author: Alice <alice@example.com>
```

`Date:   Sun Nov 1 20:31:06 2026 +0800` `     Revert "feat(order):  `已支付订单也允许取消"

```
    This reverts commit d38e24b3cb96fce48f6f31c7c46dd5cbb7701a20.$ git diff HEAD~2 HEAD
$ git push
To D:/git-lab/server/minimall.git
   d38e24b..c8505f1  main -> main
```

`git revert` 计算出目标提交的反向修改，作为一个**新提交**追加到历史末尾。 `git diff HEAD~2 HEAD` 没有输 出，说明“原提交 + 反向提交”等于什么都没改；原提交仍留在历史中，提交信息写明了撤销的是哪个提 交。历史只是向前追加，推送是普通的快进，同事 pull 时也不会有问题。不带 `--no-edit` 时 Git 会打开编辑 器，推荐写上撤销原因。撤销合并提交需要用 `-m 1` 指明保留哪一个父提交（面试题 Q14）。

| **对比项** | `git reset` | `git revert` |
| --- | --- | --- |
| 做了什么 | 把分支指针移回过去 | 新增一个反向提交 |
| 是否改写历史 | 是，被跳过的提交从分支上消失 | 否，只追加 |
| 适用对象 | 本地、尚未推送的提交 | 已推送、已共享的提交 |
| 对同事的影响 | 需要强制推送，会打乱别人的历史 | 无，正常 pull 即可 |

### 17.8.6 git reflog：最后的后悔药 MUST KNOW

**reflog（引用日志，reference log）** 记录了 HEAD 和各分支在**你这台电脑上**的每一次移动：提交、切换、 合并、reset、rebase、amend。只要一个提交曾被 HEAD 指向过，就能从 reflog 中找到它的 ID，再用 `git` `branch` 或 `git reset` 找回来； `HEAD@{2}` 表示“HEAD 两次移动之前的位置”。记住三点：reflog 是本地 的，不会推送，新克隆的仓库里只有一条 `clone: from ...` 记录，看不到原仓库中的任何移动；它只能找回 提交过的内容；条目会过期。它是兜底手段，不是放心使用 `--hard` 的理由。

**开发者思维** **为什么“改写已推送的历史”是团队协作的大忌？** Git 的同步建立在“历史只增不改”的前提上：pull 时，Git 假设远程的旧提交与你本地的旧提交是同一 批。有人用 reset 或 amend 改写已推送的提交并强制推送后，远程出现了一批 ID 不同、内容相似的提 交，其他人的本地历史与远程对不上：轻则冒出重复提交和莫名的冲突，重则有人再次强制推送，覆盖 掉别人的工作。所以规则很简单：**公共分支（main、develop）上只用 revert 撤销**，改写历史只在自 己独占、尚未共享的分支上进行，17.13 节的 rebase 也遵守这条规则。

**调试训练** **不小心提交了密码或密钥** **现象（Symptom）**：Alice 在一个新建的练习仓库（还没有 `.gitignore` ）里新增数据源配置时，把写 有本地数据库密码的 `application-dev.yml` 一起提交了，所幸还没推送。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

**错误信息（Error Message）**：没有任何报错，这正是它危险的地方：

` $ git commit -m "feat:  `添加数据源配置" ` [main b77b3e7] feat:  `添加数据源配置

```
 2 files changed, 5 insertions(+)
 create mode 100644 src/main/resources/application-dev.yml
 create mode 100644 src/main/resources/application.yml
```

**可能原因（Possible Causes）**：1. 用 `git add .` 添加了所有文件，提交前没检查。2. `.gitignore` 中 没有本地配置的规则。3. 密钥直接写在配置文件或代码里，而不是用环境变量注入（第 30 章起，本书 的配置文件使用 `${DB_PASSWORD:minimall123}` 这类占位写法，冒号后的默认值只用于本地开发）。 **排查过程（Investigation）**：1. `git show --stat HEAD` 查看最近一次提交包含哪些文件。2. `git log` ` --all --oneline --  `文件路径 检查文件出现在哪些提交中。3. `git log origin/main..HEAD` 列出尚未推 送的提交，确认敏感提交是否已经离开本机。

**根本原因（Root Cause）**：敏感文件被纳入了版本控制。一旦推送，密钥就进入了所有克隆、分支、CI 缓存，甚至别人的 fork，**删除文件的新提交并不能把它从历史中抹掉**。

**修复（Fix）**：情况一，还没推送，在本地改写最近一次提交：

```
$ git rm --cached src/main/resources/application-dev.ymlrm 'src/main/resources/application-dev.yml'
```

`$ git add .gitignore` ` $ git commit --amend -m "feat:  `添加数据源配置（本地密码改由环境变量提供）"

` [main c1c286a] feat:  `添加数据源配置（本地密码改由环境变量提供） `  Date: Sun Nov 1 20:28:15 2026 +0800 `

```
 2 files changed, 3 insertions(+) create mode 100644 .gitignore
 create mode 100644 src/main/resources/application.yml
$ git log --all --oneline -- src/main/resources/application-dev.yml
```

执行 `git add .gitignore` 前，Alice 先新建了 `.gitignore` 并写入这个文件的路径（仓库原本没有它， 所以输出中 `.gitignore` 是新文件；已有 `.gitignore` 的仓库追加一行即可）。最后一条命令没有输 出，说明所有分支的历史中都不再有这个文件（旧提交 `b77b3e7` 还在本地 reflog 里，但它从未离开这 台电脑）。敏感文件在更早的提交里时，用 `git reset --soft` 回到它之前重新整理提交。 情况二，已经推送：**第一步永远是立即作废这个密钥**，修改数据库密码、吊销令牌，因为你无法确定它 已被谁看到。然后再清理历史：用官方推荐的独立工具 `git filter-repo` （需另行安装）把文件从全部 历史中删除，强制推送，并通知所有协作者重新克隆。即使清理了历史，也要把旧密钥视为已泄露。 **预防（Prevention）**：密钥一律通过环境变量或配置中心注入（第 41、43 章）； `.gitignore` 从第一 天就包含本地配置文件；提交前做 17.4.5 节的“三看”；在 GitHub 上开启 Secret scanning 与 Push protection，推送包含常见密钥格式的内容时会被报警或拦截。

### 17.9 git stash：临时保存工作现场 MUST KNOW

Alice 正在 `feature/order-query` 分支上开发订单统计功能， `OrderService.java` 改了一半，还新建了设计草 稿 `docs/order-query.md` 。这时线上出了问题，她需要马上切回 `main` ：

```
$ git status --short
 M src/main/java/com/example/minimall/service/OrderService.java
```

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

?? docs/ $ git switch main

error: Your local changes to the following files would be overwritten by checkout: src/main/java/com/example/minimall/service/OrderService.java

Please commit your changes or stash them before you switch branches. Aborting

$ git stash push -u -m "order-query: 统计方法写了一半" Saved working directory and index state On feature/order-query: order-query: 统计方法写了一半 $ git stash list

stash@{0}: On feature/order-query: order-query: 统计方法写了一半 $ git status

On branch feature/order-query nothing to commit, working tree clean

### OrderService.java 在两个分支上内容不同，切换会覆盖未提交的修改，所以 Git 拒绝切换。 git stash （储 藏） 把工作区和暂存区的修改存进“储藏栈”，并把工作区恢复干净； -u 连未跟踪的文件（ docs/ ）一起储 藏， -m 写一句说明。接着她切到 main 修复问题并推送，再回来取回修改：

$ git switch main ...（修复并提交 9fc5185 fix(order): status 为 null 时给出明确的异常信息，推送）

$ git switch feature/order-query Switched to branch 'feature/order-query'

$ git stash pop On branch feature/order-query

Changes not staged for commit: ...（省略：OrderService.java 已修改，docs/ 未跟踪，与储藏前一致）

Dropped refs/stash@{0} (5cb3872cb8d7f836ba940ad5b404f6097f496a69)

### git stash pop 把最近一次储藏应用回工作区，成功后从储藏栈中删除它（ Dropped ）。常用命令：

| **命令** | **作用** |
| --- | --- |
| git stash push -m "说明" | 储藏已跟踪文件的修改，可简写为 git stash |
| git stash push -u | 连同未跟踪的文件一起储藏 |
| git stash list | 列出所有储藏， stash@{0} 是最新的 |
| git stash show -p stash@{1} | 查看某个储藏的具体修改 |
| git stash pop / apply stash@{1} | 应用储藏并删除 / 应用但保留 |
| git stash drop stash@{1} | 删除指定的储藏 |

### 常见错误 以为 git stash 会收起所有东西

### 错误做法：不加 -u 直接 git stash ，然后切换分支。

**后果**：笔者实测，新建的未跟踪文件不会被储藏， git stash 之后 git status --short 仍显示 ?? new.txt ，它会跟着你到别的分支，甚至被误提交。另一个意外是 git stash pop 时冲突：pop 会显示 CONFLICT ，并提示 The stash entry is kept in case you need it again. ，储藏不会被删除。 **正确做法**：有新文件时用 git stash push -u ；pop 冲突时按 17.10 节解决，确认无误后再 git stash drop 。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 开发者思维 stash 还是临时提交？

### stash 适合几分钟到几小时的临时切换，比如修一个紧急 bug、拉取一下最新代码。要离开好几天或者

### 修改量很大，更推荐在功能分支上做一个临时提交，例如 git commit -m "wip: 订单统计（未完成）" ， 回来继续开发，合并前用交互式 rebase（17.13 节）整理掉这些 wip 提交。stash 不属于任何分支、容 易被遗忘，也不会推送到远程备份；分支上的提交有名字、有历史，换一台电脑也能接着做。

### 17.10 合并冲突：为什么会发生，怎样解决 MUST KNOW

## 17.10.1 冲突从哪里来 MUST KNOW

### 三方合并时，Git 以共同祖先为基准分别比较两边的修改（17.6.4 节）。两边改的是不同地方，Git 自动合

并；**两边修改了同一处（相同或相邻的行）**，或者一边修改、另一边删除了同一个文件，Git 无法替你决定， 就停下来把决定权交给你，这就是**合并冲突（Merge Conflict）**。冲突不是错误，而是多人协作的日常。 场景：17.9 节的紧急修复 9fc5185 推送后，Bob 把 checkCancellable 中的异常信息改成带订单号的版本并 推送（ 342b360 ）；几乎同时，Alice 把同一行改成了“只有待支付的订单才能取消”（ 56e5b03 ）。Alice 提 交后执行 pull：

$ git pull --no-edit From D:/git-lab/server/minimall

 9fc5185..342b360 main -\> origin/main Auto-merging src/main/java/com/example/minimall/service/OrderService.java

CONFLICT (content): Merge conflict in src/main/java/com/example/minimall/service/OrderService.java Automatic merge failed; fix conflicts and then commit the result.

$ git status On branch main

...（省略本地与远程分叉的提示，与 17.7 节相同）

You have unmerged paths. (fix conflicts and run "git commit")

 (use "git merge --abort" to abort the merge)

Unmerged paths: (use "git add \<file\>..." to mark resolution)

 both modified: src/main/java/com/example/minimall/service/OrderService.java

no changes added to commit (use "git add" and/or "git commit -a")

### CONFLICT (content) 指出冲突在文件内容上； both modified 表示双方都改了这个文件。此时仓库处于“合 并进行中”，还没有产生提交，Git 给出了两条路：解决冲突后提交，或者 git merge --abort 放弃合并。

## 17.10.2 读懂冲突标记 MUST KNOW

### 打开冲突文件，Git 把双方的版本都写了进去（节选第 13–19 行）：

 if (!status.isCancellable()) { \<\<\<\<\<\<\< HEAD

 throw new IllegalStateException("只有待支付的订单才能取消"); =======

 throw new IllegalStateException("订单不能取消：orderNo=" + orderNo);

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

\>\>\>\>\>\>\> 342b360b837090a53c45532479d08cf0bdc90fcb }

### \<\<\<\<\<\<\< HEAD 到 ======= 之间是当前分支（ours）的版本，即 Alice 的修改； ======= 到 \>\>\>\>\>\>\> 之间是 被合并进来的一方（theirs），这里是 Bob 的提交（用 git merge 分支名 时显示分支名，pull 时显示提交 ID）；标记之外是 Git 已经处理好的部分。

### 只看两边，你不知道“原来是什么”。把冲突风格换成 zdiff3 就能同时看到共同祖先的版本，已经发生的冲 突可以用 git checkout --conflict=zdiff3 文件 重新生成标记：

$ git checkout --conflict=zdiff3 src/main/java/com/example/minimall/service/OrderService.java Recreated 1 merge conflict

（文件中的冲突区域变为） \<\<\<\<\<\<\< ours

 throw new IllegalStateException("只有待支付的订单才能取消"); \|\|\|\|\|\|\| base

 throw new IllegalStateException("订单不能取消"); =======

 throw new IllegalStateException("订单不能取消：orderNo=" + orderNo); \>\>\>\>\>\>\> theirs

### \|\|\|\|\|\|\| base 下面是原始版本。一对照就清楚了：Alice 改的是提示文字，Bob 加的是订单号，两者并不矛 盾，正确结果应同时包含双方的意图。建议执行 git config --global merge.conflictStyle zdiff3 （Git

### 2.35 起支持），让以后的冲突都带上 base。

## 17.10.3 手动解决冲突的步骤 MUST KNOW

1. **弄清双方意图**：用 git show 342b360 查看对方的提交，拿不准就直接问同事。
2. **编辑出最终版本**，并删除全部标记行：

**Java**

 if (!status.isCancellable()) { throw new IllegalStateException("只有待支付的订单才能取消：orderNo=" + orderNo); }

3. **检查**： git diff --check 会报告遗留的冲突标记（笔者实测，残留标记被报告为 leftover conflict

### marker ，命令以非零状态退出）；再编译、运行测试。Git 只保证文本合并成功，不保证逻辑正确。

4. **标记为已解决，完成合并并推送**：

$ git add src/main/java/com/example/minimall/service/OrderService.java $ git status

...（省略分叉提示） All conflicts fixed but you are still merging.

 (use "git commit" to conclude merge)

Changes to be committed: modified: src/main/java/com/example/minimall/service/OrderService.java

$ git commit \[main 60a61a8\] Merge branch 'main' of D:/git-lab/server/minimall

$ git log --oneline --graph -4

- 60a61a8 (HEAD -\> main) Merge branch 'main' of D:/git-lab/server/minimall \|\\

\| \* 342b360 (origin/main, origin/HEAD) fix(order): 不可取消时的异常信息带上订单号

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

- ` | 56e5b03 fix(order):  `完善订单不可取消时的提示 `|/`
- ` 9fc5185 fix(order): status  `为`  null  `时给出明确的异常信息 `$ git push`

```
To D:/git-lab/server/minimall.git   342b360..60a61a8  main -> main
```

对冲突文件执行 `git add` 就是告诉 Git“冲突已解决”； `git commit` 会打开编辑器，里面已写好合并提交的 信息，保存关闭即可。冲突的解决结果就保存在合并提交 `60a61a8` 中。如果合并到一半发现情况复杂， `git` `merge --abort` 会把工作区和暂存区恢复到合并之前（笔者实测，冲突文件回到了自己的版本），沟通清楚后 再合并。

### 17.10.4 用 IntelliJ IDEA 解决冲突 MUST KNOW

IDEA 中更新或合并发生冲突时，会弹出 **Conflicts** 对话框列出冲突文件（之后也可以从 Git 菜单的 Resolve Conflicts 打开）。Accept Yours、Accept Theirs 会整个文件采用某一方的版本，绝大多数情况应点击 **Merge** 打开三栏合并窗口：

- 左栏是你本地的版本，右栏是被合并进来的版本，中间是合并结果（初始为共同祖先的版本）；
- 每处修改旁有箭头按钮，点击即把这一侧的修改应用到中间，点击叉号则忽略这一侧；两侧都要时依次应 用，再在中间栏直接编辑；
- 工具栏上的魔棒按钮会自动应用所有不冲突的修改，只留下真正冲突的部分；
- 处理完后点击 Apply，IDEA 自动完成 `git add` ，之后照常提交。 不同版本的按钮文字略有差异，但“左边是我的、右边是他的、中间是结果”的布局一直没变。图形界面不会 漏删标记，还能在结果栏里直接看到语法错误。

**常见错误** **图省事“全部接受我的”或“全部接受他的”** **错误做法**：冲突一多就直接点 Accept Yours，或执行 `git checkout --ours .` 把冲突文件都换成自己的 版本。

**后果**：对方在这些文件中的修改被悄无声息地丢弃，合并提交看起来一切正常，往往到测试甚至上线后 才发现，比如同事修好的 bug 又回来了。

**正确做法**：逐个冲突理解双方意图，让结果同时体现双方合理的修改；拿不准就找对方一起看，解决后 编译、测试再提交。

**最佳实践** **从源头减少冲突**

1. **频繁同步**：每天开始工作前把最新的 `main` 合并或变基到自己的分支，冲突越早发现越小。
2. **分支短命、PR 要小**：一个功能分支存活一两天、改动几百行以内。
3. **不混入无关修改**：不要在功能提交里顺手格式化整个文件或批量重命名。
4. **统一代码风格**：统一 IDEA 的格式化设置并提交 `.editorconfig` ，避免空格、换行的差异制造冲突。
5. **提前沟通**：两个人要改同一个模块时，先商量分工和合并顺序。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 17.11 Git 与 GitHub、Feature Branch、Pull Request 与 Code Review MUST KNOW

### 17.11.1 Git 与 GitHub 的区别 MUST KNOW

| **对比项** | **Git** | **GitHub** |
| --- | --- | --- |
| 是什么 | 分布式版本控制**工具** | 基于 Git 的代码托管与协作**平台** |
| 运行在哪里 | 你的电脑上，离线也能用 | 云端网站，也有企业私有部署版本 |
| 核心能力 | 提交、分支、合并、历史 | 托管远程仓库、Pull Request、Issue、权限、GitHub Actions |
| 同类产品 | Mercurial、SVN 等版本控制工具 | GitLab、Gitee、Bitbucket，公司自建的 GitLab、Gitea |

**Pull Request 不是 Git 的功能，而是托管平台的协作功能**，GitLab 中叫 Merge Request（合并请求），含 义相同。Git 命令在任何平台上都通用，平台之间的差异主要在网页操作。

### 17.11.2 Feature Branch 工作流 MUST KNOW

**Feature Branch 工作流（功能分支工作流）** 是最普遍的团队协作方式，规则只有五条：

1. `main` 始终保持可构建、可发布，不允许直接推送。
2. 每个任务（一个需求或一个 bug）都从最新的 `main` 拉出独立分支。
3. 在自己的分支上小步提交，并经常推送到远程备份。
4. 完成后发起 Pull Request，通过自动检查和同事评审后才能合并。
5. 合并后删除这个分支，下一个任务再开新分支。

v0.1.0

main

v0.1.0 PR 11 PR 12

feature/order-timeout

支付超时判断

feature/order-cancel

新增 cancel 评审后修改 补充 README

这正是 GitHub 推荐的 GitHub Flow 的核心。另外两种常见策略：**Git Flow** 在 `main` 之外维护长期的

`develop` 分支，用 `release/` 、 `hotfix/` 分支管理发布，适合固定发版周期的项目，但流程较重；**主干开发** **（Trunk-Based Development）** 让所有人每天多次把小改动合入主干，依靠完善的自动化测试和功能开关 保证质量，对工程能力要求最高。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 17.11.3 Pull Request：请求把我的分支合进 main MUST KNOW

**Pull Request（PR，拉取请求）** 是一个“请求合并”的讨论页：你告诉团队“我在某个分支上完成了某个功 能，请评审，通过后合并进 main”。它的生命周期如下：

**开发者**

从最新 main 拉出 feature 分支，小步提交

git push -u origin feature/order-cancel

**发起 PR**

选择 base 与 compare 分支，写清楚改了什么、为什么、怎么测

**自动检查**

CI 自动编译、运行测试、检查代码风格（第 53 章）

**Code Review**

评审者逐行阅读并留言：通过、提问或要求修改

作者修改后再次 push，PR 自动更新

**合并**

满足规则后点击合并按钮

**清理**

删除远程与本地的 feature 分支，同步 main

在 GitHub 上的操作（界面文字可能随改版略有变化）：推送分支后，仓库页面顶部通常出现带 **Compare &** **pull request** 按钮的提示条，也可以在 Pull requests 标签页点击 New pull request；确认 **base**（要合并进 去的分支，通常是 `main` ）和 **compare**（你的分支），下方会列出两者之间的提交和文件差异；填写标题和 描述，描述中写 `Closes #10` 这样的关键字，PR 合并进默认分支（通常是 `main` ）时会自动关闭编号为 10 的 Issue；在右侧栏选择 Reviewers；最后点击 **Create pull request**（只想先让大家看方向，可以从下拉菜单 创建 Draft pull request）。PR 页面有 Conversation、Commits、Checks、Files changed 几个标签页。 合并按钮的下拉菜单提供三种合并方式，产生的历史不同：

| **合并方式** | **效果** | **适用场景** |
| --- | --- | --- |
| Create a mergecommit | 保留分支上的全部提交，再生成合并提交（相当于 `git merge--no-ff` ） | 想完整保留开发过程 |
| Squash and merge | 把分支上的所有修改压缩成 main 上的一个新提交 | 分支里零碎提交多，希望 main简洁 |
| Rebase and merge | 把分支上的提交逐个变基到 main 之后，不产生合并提交 | 想要一条直线的历史 |

团队通常统一选择一种。管理员还会在仓库 Settings 的 Branches 或 Rules 页面为 `main` 设置**分支保护规** **则**：禁止直接推送、必须通过 PR、至少一人批准、CI 必须通过、禁止强制推送等，让“main 始终可发布” 成为平台强制执行的制度。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 17.11.4 Code Review：评审者看什么，作者怎么回应 MUST KNOW

**代码评审（Code Review）** 是代码合并前由作者以外的工程师阅读修改并提出意见的过程。它的首要目的不 是挑错，而是尽早发现缺陷、保证代码符合规范、让至少两个人理解每一处改动，并在团队中传播知识。

| **通俗理解** | **交论文前请同学帮你通读** |
| --- | --- |
| 同学能看出你自己读了三遍都没发现的错别字和逻辑漏洞，还会问“这一段为什么这样写”。区别在 |  |
| 于，Code Review 是团队的强制流程：没有通过评审的代码进不了  | `main` 。 |

**评审者关注什么**（按重要性排序）：① 正确性：是否实现了需求，空值、并发、重复请求等边界条件是否处 理，异常有没有被吞掉；② 安全：SQL 拼接、硬编码的密码、缺失的权限校验（第 43 章）；③ 设计与可读 性：职责是否清晰、命名是否表达意图（第 55 章）；④ 测试：新逻辑有没有对应的测试（第 48、49 章）； ⑤ 一致性与性能：是否符合团队规范，有没有在循环里查数据库这类问题（第 59 章）。 **怎样写评审意见**：对事不对人；说明理由并给出建议，例如“ `orderNo` 为空时异常信息会出现 `orderNo=null` ，建议在入口处先校验”，而不是“写得不对”；区分必须修改的问题和可选建议（很多团队 用 `nit:` 前缀标注后者）；GitHub 支持在评论中插入 suggestion 代码块，作者可以一键采纳。提交评审时 有三种结论：**Comment**（只留言）、**Approve**（批准）、**Request changes**（要求修改）。 **作者怎样回应**：发起 PR 前先自己从头到尾看一遍 Files changed；逐条回复评论，改了的说明怎么改的，不 同意的给出理由；在**同一个分支**上提交修改并推送，PR 会自动更新，然后请评审者再看；评审期间尽量不要 强制推送，以免评审者看过的内容“消失”。分歧在评论区来回超过两轮，就当面或开短会讨论。

**开发者思维** **为什么 PR 越小越好？** 评审者的注意力有限：几十行的 PR 会被逐行认真阅读，一千行的 PR 往往只能“看个大概”就批准，评 审形同虚设。小 PR 冲突更少，出了问题更容易定位和 revert，也能更快合并、更早得到反馈。所以大 需求应拆成几个能独立合并的小 PR，例如先合并数据结构与接口定义，再合并业务实现，最后合并对接 部分。

### 17.12 提交规范：Conventional Commits 与好的提交信息 MUST KNOW

历史记录是写给未来的人看的，包括半年后的你自己。“update”“fix bug”“改了点东西”这样的提交信 息，追查问题时毫无帮助。**Conventional Commits（约定式提交）** 是目前最流行的提交信息规范，本章的 提交都遵循它：

```
<type>(<scope>): <subject><body>
<footer>
```

第一行称为标题，是唯一必需的部分： `type` 是提交类型， `scope` （可选）是影响的模块， `subject` （规范原 文称为 description）用一句话概括做了什么。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

| **type** | **含义** | **例子** |
| --- | --- | --- |
| `feat` | 新功能 | ` feat(order):  `新增取消订单方法`  cancel ` |
| `fix` | 修复缺陷 | ` fix(order): status  `为`  null  `时给出明确的异常信息 |
| `docs` | 只改文档 | ` docs: README  `补充本地运行步骤 |
| `refactor` | 重构，既不新增功能也不修复缺陷 | ` refactor(order):  `抽取金额计算方法 |
| `test` | 增加或修改测试 | ` test(order):  `补充取消订单的单元测试 |
| `chore` | 其他杂项，通常不改动源码和测试 | ` chore:  `添加`  .gitignore ` |
| `style` / `perf` / `build` /`ci` | 格式 / 性能 / 构建系统与外部依赖 / CI配置 | ` ci:  `增加`  GitHub Actions  `构建流程 |

规范本身只规定了 `feat` 和 `fix` 两种类型，表中其余类型来自 Angular 团队的提交约定，检查提交信息格式

的常用工具 commitlint 的默认规则集（config-conventional）采用的就是这一套，练习 17-11、17-12 中 的类型列表也与它一致。

`git revert` 自动生成的 `Revert "..."` 也被普遍接受。不兼容的变更在类型后加 ! （如 ` feat(api)!:  `订单列

表接口改为分页返回 ），或在 footer 中写 ` BREAKING CHANGE:  `说明 ，工具可以据此自动生成更新日志、推算 版本号。中文团队用中文写 subject 很常见，type 和 scope 保持英文小写，关键是全队一致。需要解释原因 时，空一行写正文，footer 关联 Issue：

` fix(order):  `取消订单前校验订单号不能为空

订单号为空时，` checkCancellable  `抛出的异常信息会出现`  orderNo=null `， 排查线上问题时无法定位到具体订单。改为在`  cancel  `入口处先校验，

抛出`  IllegalArgumentException `。

```
Closes #10
```

提交信息之外，还要注意**提交的粒度**：一个提交只做一件事（原子提交），修 bug 与重构分开、格式化与逻 辑修改分开，这样每个提交都能被单独理解、评审和 revert；每个提交都应能编译通过；完成一个可描述的 小目标就提交一次，不要攒一天的修改提交一个“今天的工作”。

**最佳实践** **好的提交信息**

1. 标题控制在约 50 个字符以内，说清楚“做了什么”，不以句号结尾。
2. 用“新增”“修复”“移除”这样的动词开头描述这个提交的作用，而不是“我改了”。
3. 正文解释**为什么**这样改以及有什么影响，“改了什么”已经在 diff 里了。
4. 关联 Issue 或需求编号，方便从代码追溯到需求。
5. 用 `commit-msg` 钩子在提交时自动检查格式（练习 17-12）。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 17.13 git rebase 与 tag SHOULD KNOW

| **17.13.1 rebase 做了什么**  | **SHOULD KNOW** |
| --- | --- |
| **变基（rebase）** 是合并之外的另一种整合分支的方式。下面用一个独立的小仓库演示： | feature/coupon 上 |
| 有两个优惠券提交，期间 main |  合入了一个金额精度修复： |

$ git log --oneline --graph --all

- 86abb12 (origin/main, main) fix(order): 修复订单金额精度问题 \| \* 0dc37f5 (HEAD -\> feature/coupon, origin/feature/coupon) feat(coupon): 校验优惠券有效期 \| \* d2caf8f feat(coupon): 新增优惠券实体

\|/

- 22cf387 feat(order): 订单基础功能
- 1f533f2 chore: 初始化项目 $ git rebase main

Successfully rebased and updated refs/heads/feature/coupon. $ git log --oneline --graph --all

- 9940530 (HEAD -\> feature/coupon) feat(coupon): 校验优惠券有效期
- 678540b feat(coupon): 新增优惠券实体
- 86abb12 (origin/main, main) fix(order): 修复订单金额精度问题 \| \* 0dc37f5 (origin/feature/coupon) feat(coupon): 校验优惠券有效期 \| \* d2caf8f feat(coupon): 新增优惠券实体

\|/

- 22cf387 feat(order): 订单基础功能
- 1f533f2 chore: 初始化项目

git rebase main 把当前分支从分叉点之后的提交，**依次重新应用到 main 的最新提交之后**。Git 逐个重放 d2caf8f 、 0dc37f5 的修改，生成改动与提交信息都相同、但父提交不同的新提交 678540b 、 9940530 ，再 把分支指针移过去。父提交变了，**提交 ID 也全部变了**；旧提交并没有被修改，只是本地分支不再引用它们 （远程的 origin/feature/coupon 仍指向旧的 0dc37f5 ）。变基前后的对比：

### main

1f533f2 22cf387

86abb12 精度修复

### feature/coupon

d2caf8f 实体 0dc37f5 有效期

### main

1f533f2 22cf387

86abb12 精度修复

### feature/coupon

678540b 实体

9940530 有效期

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

变基之后， `main` 合并这个分支可以快进，历史是一条直线。

### 17.13.2 merge 与 rebase 怎么选 SHOULD KNOW

| **对比项** | **merge** | **rebase** |
| --- | --- | --- |
| 做法 | 生成一个有两个父提交的合并提交 | 把提交重放到新基础之上 |
| 历史形状 | 保留真实的分叉与合并 | 一条直线，更易读 |
| 是否改写提交 | 否 | 是，被变基的提交 ID 全部改变 |
| 冲突处理 | 所有冲突在一次合并中处理 | 每个被重放的提交都可能单独冲突 |
| 适用场景 | 合并共享分支、保留功能分支边界 | 整理自己尚未共享的分支、同步最新 main |

常见组合是：**在自己的功能分支上用 rebase 同步最新的** `main` **，完成后通过 PR 合并进** `main` 。拉取时也可 以用 `git pull --rebase` 把本地新提交接到远程提交之后，避免产生“Merge branch 'main' of ...”这类无 意义的合并提交。

### 17.13.3 黄金法则：不要 rebase 已共享的分支 SHOULD KNOW

rebase 会改写提交，所以有一条**黄金法则：不要对已经推送、并且别人可能基于它工作的分支执行 rebase**。 上例的 `feature/coupon` 推送过，变基后再推送会被拒绝：

```
$ git push
To D:/git-lab/misc/coupon.git
```

`  ! [rejected]        feature/coupon -> feature/coupon (non-fast-forward) ` `...`（省略`  hint  `提示）

```
$ git push --force-with-leaseTo D:/git-lab/misc/coupon.git
 + 0dc37f5...9940530 feature/coupon -> feature/coupon (forced update)
```

远程指向旧的 `0dc37f5` ，本地指向新的 `9940530` ，两者不是祖先关系，只能强制推送， `forced update` 说明 远程分支被改写了。如果有同事基于旧提交开发，他的历史就和远程对不上了（17.8.6 节的“开发者思 维”）。所以只有**确认分支只有你自己在用**时才能这样做，并且用 `--force-with-lease` 代替 `--force` ：它会 先检查远程分支是否仍停在你上次看到的位置，期间有人推送了新提交就拒绝覆盖； `--force` 则无条件覆 盖。

**警告** **永远不要 rebase 或强制推送 main 这类公共分支** 对 `main` 、 `develop` 执行 rebase 再强制推送，会让所有同事的本地历史与远程分叉，还可能抹掉别人刚 推送的提交。公共分支上撤销修改只能用 `git revert` （17.8.5 节），并应在平台上开启禁止强制推送 的分支保护。

rebase 中遇到冲突，解决方法与 17.10 节相同，只是最后不执行 `git commit` ，而是 `git add` 后执行 `git` `rebase --continue` 继续重放下一个提交； `git rebase --skip` 跳过当前提交， `git rebase --abort` 放弃整 个变基。特别注意：**变基时冲突标记中的** `HEAD` **指的是新的基础**（例如 `main` ），你自己的提交在标记的下半 部分，与 merge 正好相反（17.14 节、练习 17-8）。另外， `git rebase -i HEAD~3` 可以打开**交互式变基**， 对最近 3 个提交选择保留（pick）、改信息（reword）、合并进上一个（squash、fixup）或删除

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

（drop），常用于发起 PR 前整理零碎的 wip 提交；它同样会改写历史，只用于尚未共享的提交。

**ADVANCED**

### 17.13.4 tag 与版本发布 SHOULD KNOW

**标签（tag）** 是一个**固定**指向某个提交的名字，常用来标记发布版本。分支会随提交前进，标签永远不动。 Git 有两种标签：

`$ git tag -a v0.1.0 -m "MiniMall 0.1.0`：订单状态、取消校验与商品状态" `$ git tag v0.1.0-light`

```
$ git cat-file -t v0.1.0tag
$ git cat-file -t v0.1.0-lightcommit
$ git show v0.1.0 --stattag v0.1.0
Tagger: Alice <alice@example.com>
Date:   Sun Nov 1 20:31:18 2026 +0800
```

`MiniMall 0.1.0`：订单状态、取消校验与商品状态 `commit 60a61a88836bdd430124c47ffba1a0287eee19fd (HEAD -> main, tag: v0.1.0-light,`

`     tag: v0.1.0, origin/main, origin/HEAD) ` `...`（省略提交信息与文件统计）

```
$ git tag -d v0.1.0-light
Deleted tag 'v0.1.0-light' (was 60a61a8)
$ git push origin v0.1.0
To D:/git-lab/server/minimall.git
 * [new tag]         v0.1.0 -> v0.1.0
```

**附注标签（annotated tag）** 用 `-a` 创建，是独立的 tag 对象，记录了打标签的人、时间和说明（ `cat-file` `-t` 显示 `tag` ），发布版本一律用它；**轻量标签（lightweight tag）** 只是一个指向提交的名字（显示 `commit` ），适合临时标记。版本号通常遵循**语义化版本（Semantic Versioning，SemVer）**： 主版本号.次 版本号.修订号 ，修复缺陷时增加修订号，新增向后兼容的功能时增加次版本号，出现不兼容变更时增加主版 本号， `0.x` 表示项目还在早期。这正好与 Conventional Commits 对应： `fix` 对应修订号， `feat` 对应次版 本号， ! 或 `BREAKING CHANGE` 对应主版本号。

注意两点： `git push` **默认不推送标签**，要用 ` git push origin  `标签名 （或 `--tags` 推送全部）；**已发布的** **标签不要移动或重建**，别人可能已经基于它构建部署，有问题就发布新版本号。在 GitHub 上可以基于标签创 建 Release，第 53 章会让 GitHub Actions 在推送标签时自动构建发布包。

### 17.14 真实团队开发场景演练：feature/order-cancel MUST KNOW

本节把前面的知识串成一次完整的团队协作。仓库 `minimall-team/minimall` 托管在 GitHub 上， `main` 受分 支保护，只能通过 PR 合并。Alice 领到了 Issue #10“支持取消待支付订单”，同一时间 Bob 在开发“支付 超时判断”（PR #11）。远程仓库仍由本机的裸仓库模拟；GitHub 网页上的两次“合并 PR”，笔者在一个 单独的克隆中用等价的 `git merge --no-ff` 加推送来模拟，它在远程产生的合并提交，结构与 GitHub 的 “Create a merge commit”按钮生成的相同。下面每一步都给出命令、真实输出和执行后的状态。 **第 1 步：领取任务，从最新的 main 拉出分支。**

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

$ git switch main Already on 'main'

Your branch is up to date with 'origin/main'. $ git pull

Already up to date. $ git switch -c feature/order-cancel

Switched to a new branch 'feature/order-cancel'

### 状态： feature/order-cancel 与 main 都指向 60a61a8 （即 v0.1.0 ）；远程还没有这个分支。

### 先 pull 再建分支，保证你是在最新代码上开发；分支名用 feature/ 前缀并体现任务内容。

### 第 2 步：开发，小步提交。 Alice 在 OrderService 末尾新增 cancel 方法（代码见第 4 步），再在 README 的功能列表中补一行，分两次提交：

$ git commit -am "feat(order): 新增取消订单方法 cancel" \[feature/order-cancel 6bbfa76\] feat(order): 新增取消订单方法 cancel

 1 file changed, 6 insertions(+) $ git commit -am "docs: README 补充取消订单功能"

\[feature/order-cancel 3a4ef7d\] docs: README 补充取消订单功能 1 file changed, 1 insertion(+)

### 状态：本地分支比 main 多 2 个提交，全部只在 Alice 的电脑上。

### 第 3 步：发现 main 已经前进。 推送之前先同步，这时 Bob 的 PR #11 已经合并：

$ git fetch origin ...（省略传输进度）

From D:/git-lab/server/minimall 60a61a8..377c622 main -\> origin/main

$ git log --oneline --graph --all -6

- 377c622 (origin/main, origin/HEAD) Merge pull request #11 from minimall-team/feature/order-timeout

\|\\ \| \* 372ecae feat(order): 新增支付超时判断 isPaymentTimeout

\|/ \| \* 3a4ef7d (HEAD -\> feature/order-cancel) docs: README 补充取消订单功能 \| \* 6bbfa76 feat(order): 新增取消订单方法 cancel

\|/

- 60a61a8 (tag: v0.1.0, main) Merge branch 'main' of D:/git-lab/server/minimall \|\\

\| \* 342b360 fix(order): 不可取消时的异常信息带上订单号

### 状态： origin/main 前进到 PR #11 的合并提交 377c622 ；Alice 的分支仍基于旧的 60a61a8 ，两者分

### 叉。

### 第 4 步：把最新的 main 整合进自己的分支，解决冲突。 分支还没有推送过、只有 Alice 自己在用，所以可 以用 rebase 得到一条直线的历史（17.13 节）；团队若习惯 merge，执行 git merge origin/main 也完全 可以，冲突的解决方法相同。

$ git rebase origin/main Auto-merging src/main/java/com/example/minimall/service/OrderService.java

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

CONFLICT (content): Merge conflict in src/main/java/com/example/minimall/service/OrderService.java error: could not apply 6bbfa76... feat(order): 新增取消订单方法 cancel ...（省略 5 行 hint，内容是 --continue、--skip、--abort 的用法） Could not apply 6bbfa76... # feat(order): 新增取消订单方法 cancel $ git status

interactive rebase in progress; onto 377c622 Last command done (1 command done):

 pick 6bbfa76 # feat(order): 新增取消订单方法 cancel Next command to do (1 remaining command):

 pick 3a4ef7d # docs: README 补充取消订单功能 ...（省略操作提示与 Unmerged paths 标题）

 both modified: src/main/java/com/example/minimall/service/OrderService.java

### Git 正在逐个重放 Alice 的两个提交：第一个 6bbfa76 冲突了，第二个排队等待（虽然没有使用 -i ，提示仍 写作 interactive rebase，因为普通变基与交互式变基使用同一套执行机制）。打开文件，冲突在类的末尾 （节选）：

\<\<\<\<\<\<\< HEAD /\*\* 下单后超过支付时限仍未支付，视为超时 \*/

 public boolean isPaymentTimeout(LocalDateTime createdAt, LocalDateTime now) { return now.isAfter(createdAt.plus(PAYMENT\_TIMEOUT));

======= /\*\* 取消订单：校验通过后返回新状态（第 33 章起改为更新数据库） \*/ public OrderStatus cancel(String orderNo, OrderStatus current) { checkCancellable(orderNo, current);

 return OrderStatus.CANCELLED; \>\>\>\>\>\>\> 6bbfa76 (feat(order): 新增取消订单方法 cancel)

 } }

### 注意两点。第一，rebase 时 HEAD 一侧是新的基础，也就是已经合入 main 的 Bob 的 isPaymentTimeout ，

### Alice 自己的修改在下半部分，这与 17.10 节的 merge 正好相反。第二，这次冲突并不是双方意见不一致， 而是两人在同一个位置各追加了一个方法，正确的结果是两个方法都保留。还要留意，两个方法共用的那一行 } 被 Git 放在了标记之外，删除标记后必须为第一个方法补上自己的右花括号：

**Java**

 _/\*\* 下单后超过支付时限仍未支付，视为超时 \*/_ public boolean isPaymentTimeout(LocalDateTime createdAt, LocalDateTime now) { return now.isAfter(createdAt.plus(PAYMENT\_TIMEOUT));

 }

 _/\*\* 取消订单：校验通过后返回新状态（第 33 章起改为更新数据库） \*/_ public OrderStatus cancel(String orderNo, OrderStatus current) { checkCancellable(orderNo, current);

 return OrderStatus.CANCELLED; }

}

$ git add src/main/java/com/example/minimall/service/OrderService.java $ git rebase --continue

\[detached HEAD b78a145\] feat(order): 新增取消订单方法 cancel 1 file changed, 6 insertions(+)

Successfully rebased and updated refs/heads/feature/order-cancel. $ git log --oneline --graph -5

- 0599842 (HEAD -\> feature/order-cancel) docs: README 补充取消订单功能
- b78a145 feat(order): 新增取消订单方法 cancel
- 377c622 (origin/main, origin/HEAD) Merge pull request #11 from

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

 minimall-team/feature/order-timeout \|\\

\| \* 372ecae feat(order): 新增支付超时判断 isPaymentTimeout \|/

### git rebase --continue 会打开编辑器让你确认这个提交的信息，保存退出即可；输出中的 detached HEAD 说明变基过程中 HEAD 处于分离状态（17.6.5 节），变基完成后它自动回到分支上。第二个提交没有冲突， 被自动重放。

### 状态：Alice 的两个提交变成了新的 b78a145 、 0599842 ，接在最新的 main 之后，历史是一条直线。

### 第 5 步：本地验证。 冲突解决后一定要编译、测试。当前项目还没有引入 Maven，笔者直接用 javac 编译 全部源码，没有任何错误输出；学完第 18 章后，这一步换成 mvn test ：

$ javac -encoding UTF-8 -d target/classes $(find src/main/java -name "\*.java")

### 第 6 步：推送分支，发起 PR。

$ git push -u origin feature/order-cancel ...（省略传输进度）

To D:/git-lab/server/minimall.git \* \[new branch\] feature/order-cancel -\> feature/order-cancel

branch 'feature/order-cancel' set up to track 'origin/feature/order-cancel'.

### 推送到 GitHub 时，输出中还会出现一行 remote: Create a pull request for 'feature/order-cancel' on

### GitHub by visiting: 以及一个链接，点击即可创建 PR。Alice 按 17.11.3 节填写标题 feat(order): 支持取 消待支付订单 ，描述如下，并把 Bob 设为 Reviewer：

\## 改了什么 - OrderService 新增 cancel(orderNo, current)：校验状态后返回 CANCELLED

\- README 功能列表补充“取消待支付订单”

\## 为什么 Closes #10：用户需要取消尚未支付的订单。

\## 如何验证 - 本地编译通过；PENDING\_PAYMENT 可以取消，PAID 会抛出 IllegalStateException

\- 数据库更新与库存恢复不在本 PR 范围内（第 33、39 章）

### 状态：远程有了 feature/order-cancel ，PR #12 处于等待评审状态，CI 开始自动检查（第 53 章）。

### 第 7 步：评审与修改。 Bob 在 Files changed 中对 cancel 方法留言：“ orderNo 为空时异常信息会出现 orderNo=null ，建议在入口处先校验。”并选择 Request changes。Alice 在同一个分支上修改并推送：

$ git diff ...（省略 diff 头部）

@@ -27,6 +27,9 @@ public class OrderService {

 /\*\* 取消订单：校验通过后返回新状态（第 33 章起改为更新数据库） \*/ public OrderStatus cancel(String orderNo, OrderStatus current) {

\+ if (orderNo == null \|\| orderNo.isBlank()) { + throw new IllegalArgumentException("订单号不能为空");

\+ }

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

 checkCancellable(orderNo, current); return OrderStatus.CANCELLED;

 } $ git commit -am "fix(order): 取消订单前校验订单号不能为空" \[feature/order-cancel edd0c20\] fix(order): 取消订单前校验订单号不能为空 1 file changed, 3 insertions(+)

$ git push To D:/git-lab/server/minimall.git

 0599842..edd0c20 feature/order-cancel -\> feature/order-cancel

### 这次推送是普通的快进，PR 页面自动出现了新提交。Alice 在评论下回复“已修改，见 edd0c20”，并请 Bob 重新评审；Bob 确认后选择 Approve。

### 第 8 步：合并 PR，清理分支。 Bob 点击 Merge pull request（Create a merge commit），再点击

### Delete branch 删除远程分支。Alice 回到 main 同步，并删除本地分支：

$ git switch main Switched to branch 'main'

Your branch is behind 'origin/main' by 2 commits, and can be fast-forwarded. (use "git pull" to update your local branch)

$ git pull ...（省略传输进度）

From D:/git-lab/server/minimall 377c622..6f2edff main -\> origin/main

Updating 60a61a8..6f2edff Fast-forward

 README.md \| 1 + .../com/example/minimall/service/OrderService.java \| 19 +++++++++++++++++++ 2 files changed, 20 insertions(+)

$ git branch -d feature/order-cancel Deleted branch feature/order-cancel (was edd0c20).

$ git fetch --prune From D:/git-lab/server/minimall

 - \[deleted\] (none) -\> origin/feature/order-cancel $ git log --oneline --graph -9

- 6f2edff (HEAD -\> main, origin/main, origin/HEAD) Merge pull request #12 from minimall-team/feature/order-cancel

\|\\ \| \* edd0c20 fix(order): 取消订单前校验订单号不能为空

\| \* 0599842 docs: README 补充取消订单功能 \| \* b78a145 feat(order): 新增取消订单方法 cancel

\|/

- 377c622 Merge pull request #11 from minimall-team/feature/order-timeout \|\\

\| \* 372ecae feat(order): 新增支付超时判断 isPaymentTimeout \|/

- 60a61a8 (tag: v0.1.0) Merge branch 'main' of D:/git-lab/server/minimall ...（省略更早的提交）

### git switch main 时提示“落后 2 个提交”，用的还是第 3 步 fetch 时记录的 origin/main ，pull 之后才知

### 道远程又多了 PR #12 的合并提交。合并后功能分支上的提交都已包含在 main 中， git branch -d 顺利删除 了本地分支； git fetch --prune 清理掉远程已删除分支对应的 origin/feature/order-cancel 。最终的历史 清楚地记录了两个 PR 各包含哪些提交，Issue #10 也随 PR 合并自动关闭。

### 状态： main 与 origin/main 都指向 6f2edff ；功能分支在本地和远程都已删除，Alice 可以领取下一

### 个任务，从第 1 步重新开始。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

如果团队使用 Squash and merge，功能分支上的提交不会原样出现在 `main` 中，这时 `git branch -d` 的结 果取决于本地还有没有它的远程跟踪分支： `-d` 先拿分支的上游（如 `origin/feature/order-cancel` ）判断是 否已合并，上游不存在时才拿当前分支判断。笔者在另一个小仓库中实测：像第 8 步这样在 `git fetch --` `prune` 之前删除，上游仍指向最后推送的提交，Git 给出一条以 `but not yet merged to HEAD` 结尾的 warning 后照常删除；先 prune 再删除，得到的则是 `error: the branch 'feature/order-export' is not` `fully merged` 。确认 PR 已在平台上合并后，用 `git branch -D` 删除即可。

### 17.15 本章练习

### 一、概念题

**练习 17-1**　工作区、暂存区、本地仓库、远程仓库分别是什么？ `git add` 、 `git commit` 、 `git push` 、 `git` `fetch` 分别在哪两者之间搬运数据？

**练习 17-2**　为什么说 Git 中创建分支几乎没有成本？HEAD、分支、提交三者是什么关系？什么是 detached HEAD？

**练习 17-3**　`git fetch` 与 `git pull` 有什么区别？为什么 `git status` 显示 `Your branch is up to date` `with 'origin/main'` ，远程却可能已经有了新提交？

**练习 17-4**　`git reset` 的 `--soft` 、 `--mixed` 、 `--hard` 三种模式分别影响哪些区域？为什么已经推送的提 交应该用 `git revert` 而不是 `git reset` 撤销？

**练习 17-5**　Git 与 GitHub 有什么区别？Pull Request 是 Git 的功能吗？GitHub 的三种 PR 合并方式会让 `main` 的历史分别变成什么样？

### 二、代码阅读题

**练习 17-6**　仓库中已经提交了 `a.txt` 和 `b.txt` ，工作区是干净的。依次执行下面的命令，最后一条命令输 出什么？请逐行解释。

**Shell**

```
echo a2 >> a.txtgit add a.txt
echo a3 >> a.txtrm b.txt
echo c > c.txtgit add c.txt
echo c2 >> c.txtecho d > d.txt
git status --short
```

**练习 17-7**　阅读 17.14 节第 8 步最后的 `git log --oneline --graph -9` 输出，回答：（1） `6f2edff` 有几 个父提交，分别是哪两个？（2）哪些提交是在 `feature/order-cancel` 分支上完成的？（3）执行 `git log -` `-oneline --first-parent -3` 会显示哪三个提交？这个选项有什么用？

**练习 17-8**　`Price.java` 中原来是 `int discount = 0;` 。 `main` 上把它改成了 `5` ， `feature/discount` 分支 上把它改成了 `10` （提交信息为“feat: 默认折扣改为 10”）。在 `feature/discount` 分支上执行 `git rebase`

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

main ，文件中出现了下面的冲突标记。请说明 HEAD 一侧是谁的修改；如果改为在 feature/discount 上执行 git merge main ，冲突标记的上下两部分会有什么不同？

class Price { \<\<\<\<\<\<\< HEAD

 int discount = 5; =======

 int discount = 10; \>\>\>\>\>\>\> 17603bb (feat: 默认折扣改为 10)

}

**练习 17-9**　某项目的 .gitignore 如下。请判断后面列出的 8 个文件中哪些会被忽略，并说明理由。

target/ \*.log

!important.log logs/

!logs/keep.log /build

docs/\*.pdf

待判断的文件： target/app.jar 、 app.log 、 important.log 、 logs/keep.log 、 build/out.txt 、 src/build/gen.txt 、 docs/manual.pdf 、 docs/v1/manual.pdf 。

### 三、编程练习

**练习 17-10**　为一个 Spring Boot + Maven 项目编写 .gitignore ：忽略构建输出、IDEA 与 VS Code 的 配置、日志、 .env 与 application-local.yml 、操作系统文件；同时确保 Maven Wrapper 的 mvnw 、 mvnw.cmd 和 .mvn/wrapper/maven-wrapper.properties 会被提交。再配一份合适的 .gitattributes 。用 git check-ignore -v --non-matching 验证你的规则。

**练习 17-11**　用 Java 编写 CommitMessageLinter ：判断一条提交信息的第一行是否符合 Conventional Commits（ type(scope)!: subject ，type 必须是小写的常用类型之一），subject 不超过 50 个字符且不以 句号结尾，并识别 ! 和 BREAKING CHANGE: 表示的不兼容变更；Git 自动生成的 Merge 、 Revert 提交直接放 行。用至少 8 条提交信息测试。

**练习 17-12**　编写一个 Git commit-msg 钩子脚本（shell 脚本），在提交时检查提交信息第一行是否符合 Conventional Commits，不符合则拒绝提交并给出正确示例。在一个测试仓库中验证：不合规的信息被拒 绝，合规的信息和 Merge ... 信息可以通过。

### 四、调试练习

**练习 17-13**　Alice 推送时遇到 ! \[rejected\] main -\> main (fetch first) ，她在网上搜到“加上 --force 就能推上去”，于是执行了强制推送。第二天 Bob 发现自己昨天推送的“用户注册接口”不见了。下面是当 时的输出，请分析发生了什么、怎样找回 Bob 的提交，以及团队应怎样防止再次发生。

$ git push --force To D:/git-lab/misc/fp.git

 + fef3d85...c8624e4 main -\> main (forced update) （Bob 的电脑上）

$ git fetch From D:/git-lab/misc/fp

 + fef3d85...c8624e4 main -\> origin/main (forced update)

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

$ git log --oneline --graph --all

- c8624e4 (origin/main, origin/HEAD) feat(product): Alice 的商品搜索 \| \* fef3d85 (HEAD -\> main) feat(user): Bob 的用户注册接口

\|/

- ad6f559 chore: init

### 练习 17-14　小李本地修改了 app.properties 但没有提交，执行 git pull 时报错。他该怎么办？如果他 用 git stash 处理，接下来还可能遇到什么情况？

$ git pull From D:/git-lab/misc/po

 c624ed5..9ccfee3 main -\> origin/main Updating c624ed5..9ccfee3

error: Your local changes to the following files would be overwritten by merge: app.properties

Please commit your changes or stash them before you merge. Aborting

### 练习 17-15　团队使用 GitHub 的 Squash and merge。小王的 PR 已经合并，远程分支也已删除。他在本 地同步 main 、执行 git fetch --prune 后删除功能分支，却得到了下面的错误。这说明他的修改丢了吗？应 该怎么处理？

$ git branch -d feature/order-export error: the branch 'feature/order-export' is not fully merged

hint: If you are sure you want to delete it, run 'git branch -D feature/order-export' hint: Disable this message with "git config set advice.forceDeleteBranch false"

### 练习 17-16　小张在本地 git init 并提交了项目，又在 GitHub 网页上新建仓库时勾选了“添加

### README”。他把这个 GitHub 仓库添加为 origin 后执行 pull，得到了下面的错误。请解释原因并给出两 种解决办法。

$ git pull origin main From D:/git-lab/misc/gh

 \* branch main -\> FETCH\_HEAD \* \[new branch\] main -\> origin/main

fatal: refusing to merge unrelated histories

## 五、实践任务

**练习 17-17**　在 GitHub 上完成一次真实的协作流程：注册账号并配置 SSH Key；新建一个空仓库，把你的 java-lab 练习目录（第 3 章 3.8.1 节）推送上去；从 main 拉出 feature/readme 分支修改 README，推送 并发起 PR；以评审者的身份在 Files changed 中给自己留一条评论，修改后再推送，最后用 Create a merge commit 合并并删除分支。记录每一步的命令和网页操作。

### 练习 17-18　在本机用 git init --bare 创建一个“远程仓库”，克隆出 alice 和 bob 两个目录模拟两位

同事：（1）让两人修改同一个文件的同一行并先后推送，复现 push 被拒绝，并用 merge 方式解决冲突； （2）再制造一次冲突，用 rebase 方式解决，对比两次得到的历史；（3）在 bob 中执行一次 git reset -- hard HEAD~2 ，再用 reflog 把提交找回来。最后写一份复盘笔记：每次遇到了什么输出、你怎样判断、用了什 么命令。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 17.16 迷你项目：用 Git 管理 MiniMall，完成两个功能的 PR 协作

**需求**

为你自己的 MiniMall 练习项目（可以基于本章的 `OrderStatus` 、 `OrderService` ）建立 Git 仓库并托管到

GitHub，按 Feature Branch 工作流开发两个功能，过程中人为制造一次冲突并解决，每个功能都通过 Pull Request 合并（自己评审自己），最后发布一个版本标签。完成后，这个仓库可以直接作为你简历中“熟悉 Git 团队协作”的证据（第 66 章）。

**功能清单**

1. **建库与规范**： `git init` ；提交 `.gitignore` （练习 17-10）、 `.gitattributes` 和 README；推送到 GitHub。
2. **功能一** `feature/product-search` ：新增 `ProductService` ，用内存中的 `List<Product>` 实现按名称关键字 搜索商品，至少 2 个提交。
3. **功能二** `feature/order-total` ：在 `OrderService` 中新增用 `BigDecimal` 计算订单总价的方法（第 6 章），至少 2 个提交。
4. **制造冲突**：两个功能分支都修改 README 中“已完成功能”列表的同一位置。先合并功能一的 PR，再让 功能二通过 rebase 或 merge 同步 `main` 并解决冲突。
5. **PR 与自评审**：两个 PR 都写清楚“改了什么、为什么、如何验证”；每个 PR 至少留一条评审意见，并提

交一次针对意见的修改；用 Create a merge commit 合并，合并后删除远程和本地分支。

6. **发布与撤销演练**：在 `main` 上打附注标签 `v0.2.0` 并推送；再故意推送一个错误提交，用 `git revert` 撤

销它。

**技术要求**

- 所有提交信息符合 Conventional Commits；每个提交只做一件事，并且能编译通过。
- `target/` 、 `.idea/` 、 `*.iml` 、日志与 `.env` 不得出现在仓库中。
- 禁止对 `main` 强制推送；功能分支如需在 rebase 后推送，只能使用 `--force-with-lease` 。
- 解决冲突后必须编译通过，代码中不得残留冲突标记（用 `git diff --check` 检查）。

**实现步骤提示**

1. 先在 GitHub 上新建一个**空**仓库（不要勾选添加 README，避免练习 17-16 的问题），按 17.7.5 节配置 SSH Key。
2. 本地 `git init` 后先提交 `.gitignore` 与 `.gitattributes` ，再提交源码，然后 `git remote add origin` 并 `git push -u origin main` 。
3. 两个功能可以先后开发，也可以在两个克隆中“扮演”两位同事，体验更真实。
4. 合并功能一后，在功能二的分支上执行 `git fetch` 和 `git rebase origin/main` ，按 17.14 节第 4 步解决 冲突；推送过的分支在 rebase 后需要 `git push --force-with-lease` 。
5. 用 `git log --oneline --graph --all` 随时观察历史的形状，并截图保存关键步骤。

**验收标准**

1. `git log --oneline --graph` 中能看到两个 PR 的合并提交，每个合并提交下方各有至少 2 个功能提交。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

2. 构建并运行一次项目后， `git status` 仍然显示 `working tree clean` 。
3. 至少有一次冲突被正确解决：两边的修改都得到了保留，项目能编译通过。
4. 远程仓库中存在 `v0.2.0` 标签， `main` 的历史中有一个 `Revert "..."` 提交。
5. 两个 PR 页面上都有评审意见与对应的修改提交。

**扩展挑战**

1. 在仓库设置中为 `main` 开启分支保护：必须通过 PR 合并、禁止强制推送。
2. 把练习 17-12 的 `commit-msg` 钩子放进仓库的 `.githooks/` 目录，用 `git config core.hooksPath`

`.githooks` 启用，让钩子随仓库共享。

3. 在一个功能分支上故意做几个 `wip` 提交，发起 PR 前用 `git rebase -i` 把它们整理成一个有意义的提 交。
4. 安装 GitHub CLI，尝试用 `gh pr create` 在命令行创建 PR。
5. 查阅 `git bisect` 的官方文档，在一段包含 bug 的历史中用二分法找出引入 bug 的提交。

### 17.17 面试题

### 初级 Beginner

**Q1. Git 的工作区、暂存区、本地仓库分别是什么？一次修改怎样到达远程仓库？**

**参考答案：** 工作区是能看见、能编辑的项目文件；暂存区（index）保存“下一次提交的内容”；本地仓库是 `.git` 目录中保存的全部提交历史。一次修改先在工作区产生， `git add` 放进暂存区， `git commit` 生成快照 记入本地仓库， `git push` 上传到远程仓库。暂存区的价值在于可以挑选部分修改提交，让每个提交只做一件 事。

**考察点：** 是否理解三个区域而不只是背命令；能否说出暂存区存在的意义。

**Q2. Git 和 GitHub 有什么区别？**

**参考答案：** Git 是分布式版本控制工具，运行在本地，离线也能提交、建分支、看历史；GitHub 是基于 Git 的托管与协作平台，提供远程仓库、Pull Request、Issue、权限管理和 GitHub Actions。PR 是平台功能而 不是 Git 功能，GitLab 中对应的是 Merge Request。同类平台还有 GitLab、Gitee、Bitbucket 以及公司自 建的 GitLab。

**考察点：** 能否区分工具与平台；是否了解 PR 的归属。

**Q3. git fetch 和 git pull 有什么区别？**

**参考答案：** `git fetch` 只下载远程的新提交并更新 `origin/main` 等远程跟踪分支，不改动当前分支和工作

区，永远安全； `git pull` 等于 fetch 之后再把上游分支合并（默认 merge，也可配置为 rebase）进当前分 支。稳妥的做法是先 fetch，用 `git log --graph --all` 看清差异，再决定 merge 还是 rebase。另外， `git` `status` 不联网，它比较的是本地记录的 `origin/main` ，所以不 fetch 时显示的“up to date”可能已经过 时。

**考察点：** 是否理解远程跟踪分支，以及 pull 的两个步骤。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

**Q4. 什么是分支？HEAD 又是什么？**

**参考答案：** 分支是指向某个提交的可移动指针，本质上是一个只记录提交 ID 的小文件，所以创建分支几乎没 有成本；在分支上提交时，指针自动前移到新提交。HEAD 表示当前所在的位置，通常指向一个分支 （ `.git/HEAD` 中写着 `ref: refs/heads/main` ）。HEAD 直接指向某个提交时称为 detached HEAD，此时的 新提交不属于任何分支，切走后容易“丢失”，应及时用 `git switch -c` 建分支保存。 **考察点：** 对 Git 数据模型的理解；是否知道 detached HEAD 的风险。

### 中级 Intermediate

**Q5. merge 和 rebase 有什么区别？分别在什么场景使用？**

**参考答案：** merge 保留真实的分叉历史，在两条线交汇处生成一个有两个父提交的合并提交，不改写已有提

交；rebase 把当前分支的提交逐个重放到新的基础之后，历史变成一条直线，但被重放的提交 ID 全部改 变。常见用法是：在自己尚未共享的功能分支上用 rebase 同步最新的 main，合并进 main 时通过 PR 使用 merge（或平台的 squash、rebase 方式）。黄金法则是不要 rebase 已推送且别人在用的分支；确需推送变 基后的个人分支时用 `--force-with-lease` 。

**考察点：** 是否理解 rebase 会改写历史，以及由此带来的协作风险。

**Q6. git reset 和 git revert 有什么区别？reset 的三种模式是什么？**

**参考答案：** reset 把当前分支的指针移回过去，被跳过的提交从分支历史中消失，属于改写历史，只适合尚未 推送的本地提交；revert 生成一个内容相反的新提交来抵消目标提交，历史只追加不修改，适合撤销已推送 的提交。reset 的三种模式： `--soft` 只移动指针，修改留在暂存区； `--mixed` （默认）同时重置暂存区，修 改留在工作区； `--hard` 连工作区一起重置，未提交的修改会永久丢失。

**考察点：** 能否根据“是否已推送”选择命令；是否清楚 `--hard` 的危险。

**Q7. fast-forward 合并和三方合并有什么区别？--no-ff 有什么用？**

**参考答案：** 如果当前分支在被合并分支创建后没有新提交，合并只需把指针前移，不产生新提交，这就是 fast-forward；如果两边都有新提交，Git 以共同祖先为基础比较双方的修改，生成一个合并提交，这就是三 方合并，修改重叠时会产生冲突。 `--no-ff` 强制生成合并提交，即使可以快进，从而在历史中保留“这些提 交属于同一个功能分支”的边界，GitHub 的 Create a merge commit 就是这种效果。 **考察点：** 是否理解合并基础和合并提交的结构。

**Q8. git stash 有什么用？使用时要注意什么？**

**参考答案：** stash 把工作区和暂存区的未提交修改保存到储藏栈，让工作区恢复干净，常用于临时切换分支修 紧急 bug，回来后用 `git stash pop` 恢复。注意：默认不包含未跟踪文件，要加 `-u` ；pop 时可能冲突，冲 突时储藏条目会被保留，解决后要手动 drop；储藏不属于任何分支、不会推送，不适合长期保存工作，离开 较久时应在功能分支上做一个 wip 提交。

**考察点：** 是否实际使用过 stash，是否踩过 `-u` 和 pop 冲突的坑。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 实践 Practical

**Q9. 讲讲你是怎样解决合并冲突的。** **参考答案：** 先用 `git status` 找到 `both modified` 的文件；打开文件读懂冲突标记， `<<<<<<< HEAD` 到 `=======` 是当前分支，之后是被合并的一方，我习惯开启 zdiff3 风格同时看到原始版本；然后用 `git show` 查看对方提交的意图，必要时直接沟通，编辑出同时体现双方合理修改的版本并删除标记；接着编译、跑测 试，用 `git diff --check` 确认没有遗留标记；最后 `git add` 并完成合并提交（rebase 时则是 `git rebase` `--continue` ）。IDEA 的三栏合并工具可以加快这个过程。情况复杂时可以先 `git merge --abort` 退出，沟通 后再合并。

**考察点：** 有无系统的步骤；是否意识到“文本合并成功不等于逻辑正确”。

**Q10. 介绍一下你熟悉的团队 Git 工作流和提交规范。** **参考答案：** 我熟悉 Feature Branch 工作流：main 受保护、始终可发布；每个任务从最新 main 拉出 `feature/xxx` 分支，小步提交并定期推送；开发中用 rebase 同步 main；完成后发起 PR，通过 CI 检查和至 少一人评审后合并，合并后删除分支，发布时打语义化版本的附注标签。提交信息遵循 Conventional Commits，例如 ` feat(order):  `新增取消订单方法 ，正文解释原因、footer 关联 Issue。我了解 Git Flow 适 合固定发版周期的项目，主干开发则要求很强的自动化测试。

**考察点：** 是否真的在团队中协作过，或至少完整练习过 PR 流程。

**Q11. 不小心执行了 git reset --hard，怎样找回提交？** **参考答案：** 用 `git reflog` 查看 HEAD 的移动记录，找到 reset 之前所在的提交，例如 `HEAD@{3}` 或具体的 提交 ID，再执行 ` git reset --hard  `那个提交 ，或者 ` git branch rescue  `提交`ID` 建分支保存。reflog 只存在 于本地，默认保留 90 天；它只能找回提交过的内容， `--hard` 丢弃的未提交修改无法找回，所以执行前要先 stash 或提交。

**考察点：** 是否知道 reflog；是否清楚它的能力边界。

### 场景 Scenario

**Q12. 推送时提示 rejected (non-fast-forward)，你会怎么处理？可以直接 --force 吗？** **参考答案：** 这说明远程分支上有我本地没有的提交，推送会丢掉别人的工作，所以 Git 拒绝。我会先 `git` `fetch` ，用 `git log --oneline --graph --all` 看清分叉，再 `git pull` （merge 或 rebase）整合远程修 改，有冲突就解决，编译测试后再推送。不能直接 `--force` ，它会把同事的提交从远程删掉；公共分支应该 开启“禁止强制推送”的保护。如果是自己独占的功能分支在 rebase 后需要推送，用 `--force-with-` `lease` ，它会在远程有我没见过的新提交时拒绝覆盖。

**考察点：** 安全意识；是否理解 `--force` 与 `--force-with-lease` 的区别。

**Q13. 你发现自己把数据库密码提交并推送到了 GitHub，怎么办？** **参考答案：** 第一步是立即作废密钥：修改数据库密码、吊销令牌，因为无法确定它已经被谁获取，这一步比 清理历史更紧急。然后从代码中移除密钥，改用环境变量注入，把配置文件加入 `.gitignore` ；再用 `git`

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

`filter-repo` 从全部历史中删除该文件，强制推送并通知所有协作者重新克隆。最后复盘：开启平台的密钥扫 描与推送保护，提交前检查暂存内容。即使清理了历史，也要把旧密钥视为已泄露。如果还没有推送，只需在 本地用 `git rm --cached` 加 `commit --amend` 或 reset 改写提交即可。

**考察点：** 是否把“作废密钥”放在第一位；是否知道删除文件的新提交并不能清除历史。

**Q14. 上线后发现一个已经合并的 PR 引入了严重 bug，怎样快速回滚代码？** **参考答案：** 在 main 上对该 PR 的合并提交执行 ` git revert -m 1  `合并提交`ID` （ `-m 1` 表示以 main 一侧为 准），生成一个反向提交，走正常流程推送并部署；如果是 squash 合并产生的普通提交，直接 `git revert` 提交`ID` 。不使用 reset 加强制推送，因为 main 是共享分支。之后在新的分支上修复问题并重新提交 PR。需 要注意，revert 掉的修改以后想重新合入时，要 revert 那个 revert 提交，或者重新提交修改。 **考察点：** 公共分支上的撤销方法；是否了解撤销合并提交的特殊之处。

**Q15. 你的 PR 有 2000 行改动，同事反馈评审不过来，你会怎么做？做 Code Review 时你关注什么？** **参考答案：** 把 PR 拆成几个可以独立合并的小 PR，例如先提交实体和接口定义，再提交业务实现，最后提交 测试和文档；避免在同一个 PR 中混入格式化、重命名等无关修改；在描述中写清楚背景、改动要点和验证方 法，并先自己评审一遍。做评审时，我按重要性依次关注正确性和边界条件、安全问题、设计与可读性、测试 覆盖、规范与性能；评论对事不对人，给出理由和建议，并区分必须修改的问题与可选的建议。 **考察点：** 协作意识与工程素养，而不只是 Git 命令本身。

### 17.18 本章小结

- **为什么需要版本控制**：记录每一次修改的快照、谁改的、为什么改，可以比较和回退，并支持多人并行开 发。Git 是分布式的，每个克隆都有完整历史。
- **核心概念**：工作区、暂存区、本地仓库、远程仓库四个区域；提交是项目快照，通过 parent 串成历史； 分支是指向提交的指针；HEAD 指向当前分支。
- **配置**： `user.name` 、 `user.email` 、 `init.defaultBranch main` ；配置分 system、global、local 三级，范 围越小优先级越高；换行规则用 `.gitattributes` 写进仓库。
- **基础命令**： `init` 、 `clone` 、 `status` 、 `add` 、 `commit` 、 `diff` （ `--staged` ）、 `log` （ `--oneline --graph -` `-all` ）；提交前做“三看”。
- **.gitignore**：构建产物、IDE 配置、日志、密钥不进仓库； `.gitignore` 对已跟踪文件无效，要先 `git rm` `--cached` 。
- **分支与合并**： `switch -c` 创建分支；能快进时 fast-forward，否则三方合并生成合并提交； `checkout` 的 职责已拆分为 `switch` 和 `restore` ；detached HEAD 下的提交要及时建分支保存。
- **远程协作**： `push -u` 建立跟踪关系； `fetch` 只更新远程跟踪分支， `pull = fetch + merge` ；push 被拒绝 时先整合远程修改，绝不随手 `--force` 。
- **撤销**：未暂存用 `restore` ，已暂存用 `restore --staged` ，未推送的提交用 `amend` 或 `reset` ，已推送的用 `revert` ； `reflog` 是找回提交的后悔药，但救不回未提交的修改。
- **冲突**：两边修改了同一处时产生；读懂 ours、theirs（以及 zdiff3 的 base），合并双方意图，编译测试 后 `add` 并提交；rebase 时 HEAD 一侧是新的基础。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

**团队协作**：Feature Branch + Pull Request + Code Review；PR 要小，评审对事不对人；提交信息遵循 Conventional Commits；rebase 只用于未共享的分支；用附注标签和语义化版本号标记发布。

**知识连接** **本章知识在后续章节的应用**

- **第 18 章 Maven**： `target/` 为什么必须忽略、Maven Wrapper 的 `mvnw` 与 `mvnw.cmd` 为什么要提 交（ `mvnw.cmd` 正是 17.3.4 节 `.gitattributes` 中 `*.cmd` 换行规则要保护的文件）。
- **第 30 章 Spring Boot**：Spring Initializr 生成的项目自带 `.gitignore` ，你将能读懂它的每一条规 则。
- **第 41、43 章 JWT 与 Web 安全**：密钥通过环境变量注入，绝不提交到仓库，呼应 17.8 节的密钥 泄露调试训练。
- **第 53 章 CI/CD**：PR 自动触发 GitHub Actions 构建与测试，配合分支保护让“main 始终可发 布”成为平台强制执行的规则；推送标签时自动构建发布包。
- **第 55 章 代码质量**：Code Review 中如何运用 Clean Code 与重构原则给出高质量的评审意见。
- **第 62–65 章 综合项目、第 66 章 求职准备**：LearnHub 项目全程使用本章的 Feature Branch 工作 流，最终的 GitHub 仓库就是你的作品集。

### 17.19 掌握检查清单（Mastery Checklist）

我能不看资料画出工作区、暂存区、本地仓库、远程仓库之间的流转图，并标出 `add` 、 `commit` 、 `push` 、 `fetch` 、 `pull` 的方向。

我能在一台新电脑上完成 Git 的身份、默认分支、换行符和编辑器配置，并用 `--show-origin` 查出某项 配置来自哪一级。

我能为一个 Java/Maven/IDEA 项目写出正确的 `.gitignore` ，并把已经误提交的文件停止跟踪。 我能读懂 `git status` （包括 `--short` 的两列标记）、 `git diff` 的差异块和 `git log --graph` 的分支结

构。 我能创建、切换、合并、删除分支，说出某次合并是 fast-forward 还是三方合并，并能从 detached

HEAD 中救回提交。 我能配置 SSH Key 并推送到 GitHub，解释 `origin/main` 的含义，独立处理 push 被拒绝的情况。 我能根据改动所处的阶段，在 `restore` 、 `restore --staged` 、 `commit --amend` 、 `reset` 、 `revert` 中选

出正确的命令，并说明哪些会改写历史。 误执行 `git reset --hard` 后，我能用 `git reflog` 找回提交，并说出 reflog 救不回什么。 我能用 `git stash push -u` 临时保存工作现场，并处理 `stash pop` 时的冲突。

遇到合并冲突或变基冲突时，我能读懂标记、合并双方意图、验证后完成合并，并知道 rebase 时 HEAD 一侧代表什么。

我能独立完成一次 Feature Branch + PR + Code Review 的完整流程，包括根据评审意见修改、合并后 清理分支。

我能写出符合 Conventional Commits 的提交信息，判断一个提交是否“只做了一件事”，并能给出有 理有据的评审意见。

我能说清 merge 与 rebase 的区别和黄金法则，并用附注标签与语义化版本号标记一次发布。

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

### 17.20 练习答案与解析

**练习 17-1 解答**　工作区是磁盘上能直接编辑的项目文件；暂存区（ `.git/index` ）记录下一次提交时每个文 件的内容；本地仓库是 `.git` 中保存的全部提交历史；远程仓库是托管在服务器上的另一份副本。 `git add` 把工作区的修改放进暂存区； `git commit` 把暂存区的内容做成提交存入本地仓库； `git push` 把本地仓库的 新提交上传到远程仓库； `git fetch` 反方向把远程的新提交下载到本地仓库，并更新 `origin/main` 等远程跟 踪分支，但不改动工作区。

**练习 17-2 解答**　分支在 Git 中只是一个记录提交 ID 的指针（ `.git/refs/heads/` 下的一个小文件），创建 分支就是新写一个这样的文件，不复制任何代码，所以几乎没有成本。三者的关系是：HEAD 通常指向当前 分支，分支指向它的最新提交，提交通过 parent 指向更早的提交。在分支上提交时，HEAD 所指的分支前移 到新提交。detached HEAD 是 HEAD 直接指向某个提交、而不指向任何分支的状态，通常由 `git checkout` 提交`ID` 引起；此时提交的新内容在切走后没有分支引用，需要用 `git switch -c` 或 ` git branch  `名字 提交 `ID` 保存。

**练习 17-3 解答**　`git fetch` 只下载远程的新提交并更新远程跟踪分支，不修改当前分支和工作区； `git` `pull` 在 fetch 之后还会把上游分支合并（或变基）进当前分支，可能产生合并提交或冲突。 `git status` 不 会联网，它比较的是本地分支与本地记录的 `origin/main` ，而 `origin/main` 只在 fetch、pull、push 时才会 更新。17.7.3 节中，Bob 推送后 Alice 的 `git status` 仍显示 up to date，执行 `git fetch` 后才变成 `behind 'origin/main' by 1 commit` 。

**练习 17-4 解答**　三种模式都会把当前分支指针移到目标提交： `--soft` 不改暂存区和工作区，被撤销提交的 修改处于已暂存状态； `--mixed` （默认）重置暂存区，修改回到工作区成为未暂存状态； `--hard` 同时重置暂 存区和工作区，所有未提交的修改被丢弃。已推送的提交可能已经被同事拉取，reset 会让本地历史与远程不 再连续，推送只能强制覆盖，导致同事的历史与远程分叉，甚至丢失他们的提交；revert 只是追加一个反向 提交，推送是普通的快进，对其他人没有任何影响。

**练习 17-5 解答**　Git 是版本控制工具，GitHub 是基于 Git 的托管与协作平台；PR 是平台提供的功能，不是 Git 命令。三种合并方式：Create a merge commit 保留分支上的全部提交，并在 main 上生成一个两个父 提交的合并提交，历史有分叉与合并的形状；Squash and merge 把分支上的所有修改压缩成 main 上的一 个新提交，历史线性，但分支上的原始提交不会进入 main；Rebase and merge 把分支上的每个提交变基后 逐个放到 main 之后，历史线性且保留每个提交，但提交 ID 会改变。

**练习 17-6 解答**　笔者实测输出：

```
MM a.txt D b.txt
AM c.txt?? d.txt
```

左列表示暂存区相对于最近一次提交的变化，右列表示工作区相对于暂存区的变化。 `a.txt` ：第一次修改已暂 存（左列 `M` ），之后又修改了一次未暂存（右列 `M` ），此时 `git diff` 与 `git diff --staged` 各显示一部分 修改，直接 commit 只会提交 `a2` 。 `b.txt` ：在工作区被删除，删除尚未暂存（右列 `D` ），可以用 `git rm` `b.txt` 或 `git add b.txt` 暂存删除。 `c.txt` ：新文件已加入暂存区（左列 `A` ），之后又被修改（右列 `M` ）。 `d.txt` ：从未被跟踪（ `??` ）。

**练习 17-7 解答**　（1） `6f2edff` 是合并提交，有两个父提交：第一个父提交 `377c622` 是合并时 main 所在 的位置，第二个父提交 `edd0c20` 是功能分支的最后一个提交（笔者用 `git log --format='%h %p'` 验证为

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

6f2edff 377c622 edd0c20 ）。（2） b78a145 、 0599842 、 edd0c20 是在 feature/order-cancel 上完成的， 它们画在图中第二列。（3） --first-parent 只沿每个提交的第一个父提交向回走，即 main 自身的历史， 结果是 6f2edff 、 377c622 、 60a61a8 （笔者在 Bob 的仓库中实测，依次为两个 PR 的合并提交和 v0.1.0 ）。在 PR 工作流中，它相当于一份“main 上合入了哪些 PR”的清单，适合快速浏览版本演进。 **练习 17-8 解答**　rebase 时，Git 先切换到新的基础 main ，再把 feature/discount 的提交逐个重放上去， 所以 HEAD 一侧是 main 的版本 5 ，下半部分是正在重放的你自己的提交 17603bb （值为 10 ）。如果在 feature/discount 上执行 git merge main ，HEAD 就是当前分支，笔者实测上下两部分正好对调，结尾标 记显示分支名：

\<\<\<\<\<\<\< HEAD int discount = 10;

======= int discount = 5;

\>\>\>\>\>\>\> main

### 所以 --ours 、 --theirs 以及 IDEA 中“Yours/Theirs”的含义在 rebase 时与 merge 时相反，解决冲突前 一定要先看清楚标记两侧分别是谁。

### 练习 17-9 解答　笔者用 git check-ignore -v --non-matching 验证，结论如下：被忽略的是

target/app.jar （ target/ ）、 app.log （ \*.log ）、 logs/keep.log 、 build/out.txt （ /build ）、 docs/manual.pdf （ docs/\*.pdf ）；没有被忽略的是 important.log 、 src/build/gen.txt 、 docs/v1/manual.pdf 。理由： !important.log 让 important.log 成为 \*.log 的例外； logs/ 忽略了整个目 录，Git 不会进入被忽略的目录，所以 !logs/keep.log 无效，输出显示它命中的是第 4 行 logs/ ； /build 只匹配根目录下的 build ； docs/\*.pdf 中的 \* 不能跨越 / ，所以子目录 v1 中的 pdf 不受影响。想保留 logs/keep.log ，应把规则改为 logs/\* 加 !logs/keep.log ，笔者验证后 keep.log 命中例外规则、其他日 志仍被忽略。

### 练习 17-10 解答　参考答案：

**.gitignore**

\# 构建输出（Maven） target/

\# IDE .idea/

\*.iml .vscode/

\# 日志与运行时文件 logs/

\*.log # 本地配置与密钥

.env application-local.yml

\# 操作系统文件 .DS\_Store

Thumbs.db

### .gitattributes 沿用 17.3.4 节的内容，并确保 mvnw 为 LF、 mvnw.cmd 为 CRLF（ \*.cmd text eol=crlf 已

### 覆盖后者）。笔者建立了一个包含下列典型文件的测试目录，用 git check-ignore -v --non-matching 逐个 验证： target/ 下的 class 与 jar、 .idea/misc.xml 、 minimall.iml 、

### logs/app.log 、 .env 、 .vscode/settings.json 、 src/main/resources/application-local.yml 都显示命中

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

了对应规则； mvnw 、 mvnw.cmd 、 .mvn/wrapper/maven-wrapper.properties 、 application.yml 显示 :: （未 匹配任何规则）， git status 中它们作为待提交的文件出现。Maven Wrapper 必须提交，否则同事克隆后 无法用 ./mvnw 构建（第 18 章）。 application-local.yml 只匹配文件名，在任何目录下都生效；也可以写 成完整路径以免误伤。

### 练习 17-11 解答　参考实现：

**CommitMessageLinter.java** **Java**

import java.util.List; import java.util.regex.Matcher;

import java.util.regex.Pattern;

_/\*\* 校验提交信息是否符合 Conventional Commits：type(scope)!: subject \*/_ public class CommitMessageLinter {

 private static final Pattern HEADER = Pattern.compile( "^(feat\|fix\|docs\|style\|refactor\|perf\|test\|build\|ci\|chore\|revert)" + "(?:\\\\((\[a-z0-9-\]+)\\\\))?(!)?: (\\\\S.\*)$"); private static final int MAX\_SUBJECT\_LENGTH = 50;

 record Result(boolean ok, String message) { }

 static Result lint(String commitMessage) { String header = commitMessage.lines().findFirst().orElse(""); if (header.startsWith("Merge ") \|\| header.startsWith("Revert \\"")) { return new Result(true, "Git 自动生成的提交，跳过检查"); }

 Matcher m = HEADER.matcher(header); if (!m.matches()) {

 return new Result(false, "格式应为 type(scope): subject，type 必须小写"); }

 String subject = m.group(4); int length = subject.codePointCount(0, subject.length()); if (length \> MAX\_SUBJECT\_LENGTH) {

 return new Result(false, "subject 共 " + length + " 个字符，超过上限"); }

 if (subject.endsWith("。") \|\| subject.endsWith(".")) { return new Result(false, "subject 结尾不要加句号"); }

 boolean breaking = m.group(3) != null \|\| commitMessage.contains("\\nBREAKING CHANGE: "); String scope = m.group(2) == null ? "无" : m.group(2); return new Result(true, "type=" + m.group(1) + "，scope=" + scope + (breaking ? "，含不兼容变更" : ""));

 }

 public static void main(String\[\] args) { List\<String\> messages = List.of(

 "feat(order): 新增取消订单接口", "fix: 修复库存扣减后可能为负数的问题",

 "feat(api)!: 订单列表接口改为分页返回", "refactor(order): 抽取金额计算方法\\n\\nBREAKING CHANGE: 删除旧的 calc 方法", "Fix: 修复登录问题",

 "修改了一些东西", "docs(readme): 补充本地运行步骤。",

 "Merge branch 'main' into feature/order-cancel"); for (String msg : messages) {

 Result r = lint(msg); String header = msg.lines().findFirst().orElse("");

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

 System.out.println((r.ok() ? "\[通过\] " : "\[拒绝\] ") + header); System.out.println(" " + r.message()); }

 } }

### 运行结果（JDK 21）：

\[通过\] feat(order): 新增取消订单接口 type=feat，scope=order

\[通过\] fix: 修复库存扣减后可能为负数的问题 type=fix，scope=无

\[通过\] feat(api)!: 订单列表接口改为分页返回 type=feat，scope=api，含不兼容变更

\[通过\] refactor(order): 抽取金额计算方法 type=refactor，scope=order，含不兼容变更 \[拒绝\] Fix: 修复登录问题

 格式应为 type(scope): subject，type 必须小写 \[拒绝\] 修改了一些东西

 格式应为 type(scope): subject，type 必须小写 \[拒绝\] docs(readme): 补充本地运行步骤。

 subject 结尾不要加句号 \[通过\] Merge branch 'main' into feature/order-cancel Git 自动生成的提交，跳过检查

正则中 (?:\\\\((\[a-z0-9-\]+)\\\\))? 是可选的 scope：外层 (?:...) 是不捕获的分组，内层捕获括号中的模块 名； (!)? 捕获不兼容标记； (\\\\S.\*) 要求冒号加空格之后的 subject 不以空白开头。 lines().findFirst() 只取第一行作为标题，正文中的 BREAKING CHANGE: 用 contains 检测。subject 长度用 codePointCount 统 计，中文和英文都按一个字符计算（第 6 章）。 **练习 17-12 解答**　把下面的脚本保存为仓库中的 .git/hooks/commit-msg ，并执行 chmod +x .git/hooks/commit-msg （Windows 的 Git Bash 中同样适用）：

**.git/hooks/commit-msg** **Shell**

#!/bin/sh _# commit-msg 钩子：校验提交信息的第一行是否符合 Conventional Commits_ _# Git 调用钩子时传入一个参数：保存提交信息的临时文件路径_ first\_line=$(head -n 1 "$1")

_# Git 自动生成的合并提交、回滚提交直接放行_ case "$first\_line" in

 "Merge "\*\|"Revert "\*) exit 0 ;; esac

types='feat\|fix\|docs\|style\|refactor\|perf\|test\|build\|ci\|chore\|revert' pattern="^($types)(\\(\[a-z0-9-\]+\\))?!?: .+"

if ! printf '%s\\n' "$first\_line" \| grep -Eq "$pattern"; then 

| echo | "提交被拒绝：提交信息不符合 Conventional Commits  | 规范" |  \>&2 |
| --- | --- | --- | --- |
| echo | " 当前信息：$first\_line" \>&2 |  |  |
| echo | " 正确示例：feat(order): 新增取消订单接口" \>&2 |  |  |

 exit 1 fi

### 笔者在测试仓库中的运行结果：

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作 `$ git commit -am "`修改了一些东西"

提交被拒绝：提交信息不符合`  Conventional Commits  `规范 当前信息：修改了一些东西

 正确示例：` feat(order):  `新增取消订单接口 ` $ git commit -am "Feat:  `新增取消订单"

提交被拒绝：提交信息不符合`  Conventional Commits  `规范 当前信息：` Feat:  `新增取消订单

 正确示例：` feat(order):  `新增取消订单接口 ` $ git commit -am "feat(order):  `新增取消订单接口"

` [main fe539f0] feat(order):  `新增取消订单接口 `  1 file changed, 1 insertion(+) `

Git 在生成提交前调用 `commit-msg` 钩子，脚本以非零状态退出，提交就被取消。注意两点： `.git/hooks` 不 会被提交和克隆，团队共享钩子的做法是把脚本放进仓库的 `.githooks/` 目录，再让每个人执行 `git config` `core.hooksPath .githooks` ； `git commit --no-verify` 可以跳过钩子，所以重要的规则还应在 CI 中再检查一 遍（第 53 章）。

**练习 17-13 解答**　**排查**： `+ fef3d85...c8624e4 (forced update)` 表示远程 `main` 被强制从 Bob 的 `fef3d85` 改写成了 Alice 的 `c8624e4` ，Bob 的提交不再属于远程 main 的历史。**根本原因**： `fetch first` 的意思是远 程有 Alice 没见过的提交（正是 Bob 的提交），正确做法是先整合； `--force` 无条件覆盖了远程分支。**修** **复**：Bob 的本地仓库里提交还在（图中的 `fef3d85 (HEAD -> main)` ），只要 Bob 执行 `git pull` 把 Alice 的 提交合并进来，再普通地 `git push` ，远程就同时包含两个人的工作。笔者实测，Bob 执行 `git pull --no-` `edit` 生成合并提交后推送，输出 `c8624e4..2e42d45 main -> main` ，是一次普通的快进推送。如果没有任何 人的本地仓库保留了被覆盖的提交，就很难再找回了，这正是强制推送危险的地方。**预防**：为 main 开启禁止 强制推送的分支保护；被拒绝时先 `git pull` 再推送；确需强制推送个人分支时用 `--force-with-lease` 。笔 者在同样的场景中验证， `--force-with-lease` 会以 `! [rejected] main -> main (stale info)` 拒绝推送，因 为 Alice 本地记录的 `origin/main` 已经过时。但如果她先执行了 `git fetch` 再强制推送，租约检查就会通 过，所以它不能代替“先整合再推送”的习惯。

**练习 17-14 解答**　Git 拒绝合并，是因为远程的新提交也修改了 `app.properties` ，合并会覆盖小李未提交的 修改。两种做法：如果这些修改已经完成，先提交再 pull；如果只是临时修改，用 `git stash` 收起，pull 之 后再 `git stash pop` 。笔者实测，stash 后 pull 成功快进，但 `git stash pop` 时由于双方改的是同一行，出 现了 `CONFLICT (content): Merge conflict in app.properties` ，并提示 `The stash entry is kept in case` `you need it again.` 。这时按 17.10 节解决冲突，确认结果后执行 `git stash drop` 删除那条储藏。如果本地 修改其实不需要了，也可以用 `git restore app.properties` 丢弃后再 pull。

**练习 17-15 解答**　修改没有丢。Squash and merge 会把分支上的所有修改压缩成 main 上的一个**新提交**， 分支上原来的那些提交并不在 main 的历史中。 `-d` 会先拿分支的上游（ `origin/feature/order-export` ）判 断是否已合并，上游不存在时才拿当前分支 main 判断；小王 prune 之后上游已经没有了，main 中又找不到 这些提交，所以 `git branch -d` 认为该分支“没有完全合并”而拒绝删除，这是 `-d` 的安全检查在起作用 （如果没有 prune，上游仍指向他最后推送的提交， `-d` 会给出 warning 后照常删除，见 17.14 节末尾）。 笔者用 `git merge --squash` 模拟了这一过程，得到的错误与题目完全相同。处理方法：先在 GitHub 的 PR 页面确认状态为 Merged，或者在 main 的历史中找到那个 squash 提交，然后执行 `git branch -D` `feature/order-export` 强制删除。使用 squash 方式的团队，删除本地分支时用 `-D` 是常态，但每次都应先 确认 PR 已合并。

**练习 17-16 解答**　**原因**：本地仓库与 GitHub 仓库各自有一个独立的根提交，本地的“chore: 本地初始化” 和 GitHub 自动生成的“Initial commit”之间没有任何共同祖先，Git 默认拒绝合并两段毫无关系的历史，

Java 后端开发完整自学教材 · 第一卷（下） 第 17 章 Git 版本控制与团队协作

防止误把两个不相干的项目合在一起。**解决办法一**：确认两边确实是同一个项目后，执行 `git pull origin` `main --allow-unrelated-histories` ，笔者实测输出 `Merge made by the 'ort' strategy.` ，两段历史通过一 个合并提交连接起来；如果两边都有 README，还需要解决冲突。在没有配置 `pull.rebase` 的电脑上 （17.7.4 节），这条命令会先报 `fatal: Need to specify how to reconcile divergent branches.` ，再加上 `--no-rebase` 指明用 merge 即可（笔者实测）。之后 `git push -u origin main` 。**解决办法二**：在 GitHub 上新建仓库时不要勾选任何初始化文件，保持仓库为空，本地直接 `git remote add` 加 `git push -u` ；或者先 克隆 GitHub 上的仓库，再把代码复制进去提交。对于刚建好、只有一个 README 的新仓库，也有人用强制 推送覆盖远程，但不应养成这种习惯。

**练习 17-17 解答**　这是实践任务，完成后应能确认： `ssh -T git@github.com` 显示 `successfully` `authenticated` ；GitHub 仓库页面能看到你的提交，作者头像正确（说明 `user.email` 与 GitHub 账号一 致）；PR 页面的 Files changed 中有你留下的评论，Commits 标签中能看到针对评论的修改提交；合并后 main 上出现 `Merge pull request #1 from ...` 的合并提交，远程分支已删除，本地执行 `git switch` `main` 、 `git pull` 、 `git branch -d feature/readme` 、 `git fetch --prune` 之后， `git branch -a` 中不再有这 个分支。如果头像显示为灰色默认图标，检查提交使用的邮箱是否已添加到 GitHub 账号中。 **练习 17-18 解答**　这是实践任务，参考要点：第（1）步中后推送的一方会得到 `fetch first` 拒绝， `git` `pull` 后出现 `CONFLICT (content)` ，解决后的历史中有一个两个父提交的合并提交；第（2）步用 `git pull -` `-rebase` 或 `git fetch` 加 `git rebase origin/main` ，冲突解决后执行 `git rebase --continue` ，历史是一条 直线，被重放的提交 ID 改变了，注意冲突标记中 HEAD 一侧变成了远程的版本；第（3）步执行 `git` `reflog` ，在 `reset: moving to HEAD~2` 之前的一条记录中找到原来的提交 ID，用 ` git reset --hard  `提交`ID` 恢复。复盘笔记的价值在于把“看到什么输出、据此判断出什么、采取什么命令”记录下来，这正是面试中被 问到“讲讲你怎样处理冲突”时最好的素材。

## Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

**PHASE 2 · JAVA CORE · JAVA 核心**

**第 18 章**

# Maven 项目构建与依赖管理

_Chapter 18 · Maven Build & Dependency Management_

**本章学习目标**

- 解释手动管理 jar 包会遇到的下载、版本、传递依赖和构建步骤四类问题，并说明 Maven 用“项目 对象模型 + 约定 + 仓库 + 生命周期”解决它们的思路。
- 安装 Maven 并配置 `settings.xml` （本地仓库、国内镜像、私服认证），能用 `mvn -v` 、 `-X` 与 `help:effective-settings` 验证配置是否真的生效。
- 逐行解释 `pom.xml` 中的坐标、 `packaging` 、 `properties` 、 `dependencies` 与 `build/plugins` ，区分 SNAPSHOT 与正式版本。
- 为每个依赖选择正确的范围（Scope），说出 compile、provided、runtime、test、system、 import 在编译、测试、运行和打包时是否可见。
- 读懂 `mvn dependency:tree` 的输出，用“最短路径优先、先声明优先”预测版本仲裁结果，并用 `exclusions` 或 `dependencyManagement` 修复 NoSuchMethodError。
- 描述 clean、default、site 三套生命周期以及阶段（phase）与插件目标（goal）的绑定关系，熟练 使用 `clean` 、 `compile` 、 `test` 、 `package` 、 `install` 及 `-DskipTests` 、 `-U` 、 `-o` 、 `-X` 、 `-pl` / `-am` 等参数。
- 说清 `spring-boot-starter-parent` 为你做了哪些事，搭建父子多模块项目，并逐行读懂一个 Spring Boot 3.5.16 项目的 `pom.xml` 。
- 独立排查依赖下载失败、“程序包不存在”、NoSuchMethodError、JDK 版本不匹配、测试失败导 致打包失败这五类高频构建问题。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 3 章（ `javac` 与 `java` 、类路径、 `JAVA_HOME` 、PowerShell 拆分 `-D` 参数的陷阱）； 第 7 章（包与 `javac -d out` 手动编译多个类）；第 11 章与第 15 章（ `NoClassDefFoundError` 等错 误、类加载与类路径）；第 17 章（Git 与 `.gitignore` ： `target/` 不入库， `mvnw` 要入库）。
- **本章解决的问题**：从“用命令行编译几个类”走向“用一个标准工具管理几十个依赖、几百个源文 件，一条命令完成编译—测试—打包”，并且在任何一台电脑、任何一台 CI 服务器上得到相同的结 果。
- **后续应用**：第 25 章用 runtime 范围引入 JDBC 驱动；第 28–31 章的每个 Spring 项目都是 Maven 工程，第 30 章深入 starter 与自动配置；第 33 章引入 MyBatis starter；第 48–49 章由 surefire 插件运行 JUnit 5 测试；第 51–53 章在构建 Docker 镜像时以批处理模式打包（ `mvn -B` `package` ），在 GitHub Actions 中执行 `mvn -B verify` （也可以换成 Maven Wrapper 的 `./mvnw` ）；第 58 章用 BOM 管理 Spring Cloud 版本；第 63 章搭建 LearnHub 项目骨架。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### 18.1 为什么 Java 项目需要 Maven MUST KNOW

到目前为止，你写的程序只用到了 JDK 自带的类： String 、 ArrayList 、 BigDecimal 、 LocalDateTime …… 编译时一条 javac ，运行时一条 java ，最多再加上 -d out 和 -cp out （第 7 章）。但真实的后端项目从 第一天起就离不开**第三方库（third-party library）**：处理 JSON 用 Jackson，访问数据库用 MySQL 驱动 和 MyBatis，写 Web 接口用 Spring Boot，写测试用 JUnit。

### 这些库以 jar 包（Java ARchive）的形式发布，它本质上是一个装着 .class 文件和资源文件的 zip 压缩包。 一个最普通的 Spring Boot 项目，打包后里面有 40 多个 jar（18.14 节会亲眼看到）。这么多 jar 从哪里下 载、怎么升级、怎么放进类路径，就是本节要讨论的问题。

## 18.1.1 没有构建工具：手动管理一个 jar 会怎样 MUST KNOW

### 假设 MiniMall 需要把商品对象转换成 JSON 返回给前端（第 26、31 章会看到，这正是每个接口都在做的 事），你决定使用业界最常用的 JSON 库 Jackson。没有构建工具时，流程大致是：到网上找到 jackson- databind 的 jar，下载到项目的 lib 目录，然后编译：

**src/com/example/minimall/JsonDemo.java** **Java**

package com.example.minimall;

import com.fasterxml.jackson.databind.ObjectMapper;

import java.math.BigDecimal;

public class JsonDemo { record ProductResponse(Long id, String name, BigDecimal price) { }

 public static void main(String\[\] args) throws Exception { ObjectMapper mapper = new ObjectMapper(); _// Jackson 的核心类_

 ProductResponse p = new ProductResponse(42L, "无线鼠标", new BigDecimal("99.00")); System.out.println(mapper.writeValueAsString(p)); _// 对象 -\> JSON 字符串_

 } }

### ObjectMapper 是 Jackson 中负责“对象与 JSON 互相转换”的类， writeValueAsString 把对象序列化成

### JSON 字符串。现在 lib 目录中只有一个 jackson-databind-2.21.4.jar ，编译：

**Shell**

javac -encoding UTF-8 -cp "lib/\*" -d out src/com/example/minimall/JsonDemo.java

### 运行结果（笔者在本机的真实输出，简体中文语言环境）：

src\\com\\example\\minimall\\JsonDemo.java:13: 错误: 无法访问Versioned System.out.println(mapper.writeValueAsString(p)); // 对象 -\> JSON 字符串

 ^ 找不到com.fasterxml.jackson.core.Versioned的类文件

1 个错误

### 英文环境下显示为 error: cannot access Versioned 和 class file for com.fasterxml.jackson.core.Versioned not found 。编译器的意思是： ObjectMapper 用到了

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

`com.fasterxml.jackson.core` 包中的类，而这个包并不在 `jackson-databind` 里。于是你又去下载 `jackson-` `core` ，这次编译通过了，运行却失败（ `-cp` 中 Windows 用分号分隔，macOS/Linux 用冒号）：

**Shell**

```
java -cp "out;lib/*" com.example.minimall.JsonDemo
```

运行结果（为排版，三处长行各折成两行，并省略了部分堆栈）：

```
Exception in thread "main" java.lang.NoClassDefFoundError:    com/fasterxml/jackson/annotation/JsonSerializeAs
at com.fasterxml.jackson.databind.introspect.JacksonAnnotationIntrospector.<clinit>(    JacksonAnnotationIntrospector.java:38)
at com.fasterxml.jackson.databind.ObjectMapper.<clinit>(ObjectMapper.java:403)at com.example.minimall.JsonDemo.main(JsonDemo.java:11)
Caused by: java.lang.ClassNotFoundException:
    com.fasterxml.jackson.annotation.JsonSerializeAs
```

这次缺的是第三个 jar： `jackson-annotations` 。把它也放进 `lib` 之后，终于看到了期望的结果：

`{"id":42,"name":"`无线鼠标`","price":99.00}`

回顾这次经历：为了使用一个库，你手动找了三个 jar，而且踩到了一个很隐蔽的坑——**编译通过不代表能运** **行**。 `jackson-annotations` 在编译 `JsonDemo` 时并不需要，直到运行时 JVM 初始化 `ObjectMapper` 才发现它 缺失。 `NoClassDefFoundError` 的含义正是“编译时存在、运行时却找不到这个类”，它与 `ClassNotFoundException` 的区别在第 11、15 章讲过。

### 18.1.2 手动管理依赖的四类痛点 MUST KNOW

把上面的经历推广到一个有几十个依赖的真实项目，问题会成倍放大：

| **痛点** | **手动管理时的样子** | **Maven 的做法** |
| --- | --- | --- |
| 下载 | 到处找 jar，难以确认来源可信 | 按坐标从中央仓库下载并校验 |
| 版本 | 靠文件名记版本，同事各用各的 | 版本写在 `pom.xml` 里，人人一致 |
| 传递依赖 | 依赖的依赖要自己一个个找 | 读取依赖自带的 POM，自动下载整棵树 |
| 构建步骤 | 编译、测试、打包靠手敲或脚本 | 标准生命周期，一条 `mvn package` |

其中两点值得多说一句。**版本一致**：升级 Jackson 时，三个 jar 必须配套升级，否则就会出现 18.7 节的 NoSuchMethodError；团队中每个人的 `lib` 目录很快会各不相同，“在我电脑上明明是好的”成为常态。 **传递依赖（Transitive Dependency）**：你依赖 A，A 又依赖 B 和 C，B 和 C 就是你的传递依赖；一个 Spring Boot Web 项目最终的 40 多个 jar 中，你亲手声明的只有五六个。此外，“构建”也不只是编译，还 要编译测试、运行测试、复制配置、打包，并且在开发机和 CI 服务器（第 53 章）上执行得完全一样，这是 IDE 的 Build 按钮做不到的。

### 18.1.3 Maven 是什么 MUST KNOW

**Apache Maven** 是 Java 领域使用最广泛的**构建工具（Build Tool）**，它做两件大事：**依赖管理** **（Dependency Management）**和**项目构建（Build）**。Maven 的核心是一个名为 `pom.xml` 的 XML 文

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

件，即 **POM（Project Object Model，项目对象模型）**：你在里面声明“我是谁（坐标）、我依赖谁、我 怎样构建”，剩下的工作由 Maven 完成。

**通俗理解** **pom.xml 是一张“采购清单 + 标准工序单”** 想象你在经营一家餐厅（项目）。以前每做一道菜，都要亲自跑市场买齐调料（下载 jar），还得记住 “这瓶酱油必须配那个批次的醋”（版本配套），每位厨师的做法也不一样（构建步骤不统一）。现在 你只写一张清单交给采购部：“要某品牌酱油 2.21 版”，采购部自己知道它还需要哪些配料，一起买回 来放进店里的仓库（本地仓库）；后厨则有一套标准工序：备料 → 烹饪 → 试吃 → 装盘（编译 → 测试 → 打包），谁来做都一样。

类比只用来建立直觉。准确地说：Maven 根据 `pom.xml` 中声明的**坐标**，从**仓库**中解析出完整的依赖 树，再按照**生命周期**规定的阶段顺序，调用各个**插件**完成编译、测试、打包等工作。

一次 `mvn package` 背后的大致流程如下：

**pom.xml**

声明坐标、依赖、插件与配置

mvn package

**解析依赖**

读取每个依赖自身的 POM，算出完整依赖树并仲裁版本冲突

**本地仓库**

已有的 jar 直接使用，缺少的从远程仓库下载后缓存

按生命周期依次调用插件

**编译 compile**

maven-compiler-plugin 编译 src/main/java

**测试 test**

maven-surefire-plugin 运行 src/test/java 中的测试

**打包 package**

maven-jar-plugin 生成 target 目录下的 jar

本章其余部分基本沿着这张图展开：18.2–18.4 节安装、目录结构与 POM，18.5–18.7 节仓库、依赖范围与 依赖冲突，18.8–18.10 节生命周期、命令与插件，18.11–18.14 节父 POM、BOM、多模块、Maven Wrapper 与 Spring Boot 的 `pom.xml` 。

**开发者思维** **为什么不直接把 jar 包提交到 Git 仓库？** 被依赖问题折磨时，很多人会想到这个“简单办法”：把 `lib` 目录连同 jar 一起提交。它的问题在于： 一是**只解决了分发，没有解决管理**，传递依赖和版本冲突仍然靠人眼；二是**仓库膨胀**，每升级一次依 赖，历史中就永久留下几 MB 的二进制文件；三是**无法追溯与审计**，文件名可以随意改，你无法确定 `lib/commons-xxx.jar` 到底是哪个版本。2021 年 Log4j2 爆出 Log4Shell 漏洞时，使用 Maven 的团队 用 `mvn dependency:tree` 几分钟就能查清哪些项目受影响，只有一堆 jar 文件的项目则很难排查。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

所以业界的做法是：**Git 只保存依赖清单（** `pom.xml` **），jar 由构建工具按清单获取**。反过来，什么时候 不需要 Maven？写单文件小实验时， `java Hello.java` 就够了（第 3 章）；团队已统一使用 Gradle （18.13 节）时，就跟随团队。

### 18.2 安装与配置 Maven MUST KNOW

### 18.2.1 下载、解压与配置环境变量 MUST KNOW

Maven 本身也是 Java 程序，所以先确认 JDK 21 已安装、 `JAVA_HOME` 配置正确（第 3 章）。Maven 不需要 安装程序，解压即可：

1. 在 Maven 官网（maven.apache.org）的 Download 页面下载 **Binary zip archive**，例如 `apache-` `maven-3.9.16-bin.zip` （macOS/Linux 可选 `.tar.gz` ），注意是 `bin` 而不是 `src` 源码包。本书的基线 版本是 Maven 3.9.x。
2. 解压到**不含空格和中文**的目录，例如 `C:\dev\apache-maven-3.9.16` 。
3. 新建系统变量 `MAVEN_HOME` 指向该目录（可选，以后升级只改这一处），在 `Path` 中新增 `%MAVEN_HOME%\bin` 。
4. **重新打开**终端，执行 `mvn -v` 。 macOS 用户可以执行 `brew install maven` ，SDKMAN 用户执行 `sdk install maven 3.9.16` ；Linux 用户 解压到 `/opt` ，在 `~/.bashrc` （zsh 为 `~/.zshrc` ）末尾追加两行并执行 `source` ：

**Shell**

```
export MAVEN_HOME=/opt/apache-maven-3.9.16export PATH="$MAVEN_HOME/bin:$PATH"
```

Ubuntu 等发行版的软件源中的 Maven 往往比较旧，推荐使用官网压缩包或 SDKMAN。 `mvn -v` 的运行结 果如下（笔者的 Windows 11；Maven 目录已改写为通用示例路径，本章后面所有输出中的本机路径都做了 同样的处理；第三行原文是一行，为排版折成两行）：

```
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)Maven home: C:\dev\apache-maven-3.9.16
Java version: 21.0.12.1, vendor: Eclipse Adoptium,
    runtime: C:\Program Files\Eclipse Adoptium\jdk-21.0.12.101-hotspot
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

这几行信息值得逐一读懂：**Maven home** 是当前执行的那一份 Maven；**Java version 与 runtime** 是 Maven 编译项目所用的 JDK，它由 `JAVA_HOME` 决定，而不是 PATH 中排在前面的 `java` （第 3 章 3.4.5 节）；**Default locale** 是语言环境，笔者的电脑是英文版 Windows，简体中文 Windows 上通常是 `zh_CN` ，编译错误会以中文显示；**platform encoding** 是平台默认编码，JDK 18 起为 UTF-8，但项目仍应 在 POM 中显式声明源码编码（18.4.4 节）。

**常见错误** **mvn -v 中的 Java 版本与 java -version 不一致** **现象**： `java -version` 显示 21， `mvn -v` 却显示 `Java version: 17.0.x` ，项目编译时报出 18.10 节的 “不支持发行版本 21”。另一种情况是 `JAVA_HOME` 指向了已经卸载的 JDK，笔者复现的真实输出是：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

The JAVA\_HOME environment variable is not defined correctly, this environment variable is needed to run this program.

### 原因：Maven 的启动脚本优先使用 JAVA\_HOME 中的 JDK，与你在终端里直接输入 java 时用的不是同

### 一个。

### 正确做法：让 JAVA\_HOME 与 PATH 指向同一个 JDK，PATH 中只通过 %JAVA\_HOME%\\bin 引用 JDK（第 3 章）；判断 Maven 用的是哪个 JDK，永远以 mvn -v 的输出为准。

## 18.2.2 settings.xml 与本地仓库 MUST KNOW

### Maven 的配置分两类：和项目有关的写在 pom.xml 中，随代码提交到 Git；和机器、个人有关的（本地仓库

### 位置、镜像、私服账号、网络代理）写在 settings.xml 中，不随项目提交。 settings.xml 有两个位置：

| **级别** | **位置** | **作用范围** | **建议** |
| --- | --- | --- | --- |
| 全局 global | Maven 安装目录下的 conf/settings.xml | 本机所有用户 | 保持原样，升级时会被覆盖 |
| 用户 user | ~/.m2/settings.xml | 当前用户 | 个人配置写在这里，优先于全局 |

### ~ 表示用户主目录，Windows 上就是 C:\\Users\\你的用户名 。用户级文件默认不存在，需要自己创建。也可

### 以用 mvn -s 文件路径 临时指定 settings 文件，本章的故障实验就是这样做的，不影响机器上的真实配置。 想确认 Maven 读取了哪些文件，加 -X （输出调试信息）查看开头部分（节选，路径已改写）：

\[DEBUG\] Reading global settings from C:\\dev\\apache-maven-3.9.16\\conf\\settings.xml \[DEBUG\] Reading user settings from C:\\Users\\you\\.m2\\settings.xml

\[DEBUG\] Using local repository at C:\\Users\\you\\.m2\\repository

### 最后一行的本地仓库（Local Repository） 是 Maven 在你电脑上的依赖缓存，默认位于 ~/.m2/repository ，被所有项目共享：第一个项目下载过 Jackson，第二个项目直接复用。C 盘空间紧张 时，可以用 localRepository 把它挪到别的磁盘。下面是一份适合国内开发者的用户级配置：

**~/.m2/settings.xml** **XML**

\<?xml version="1.0" encoding="UTF-8"?\> \<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0"

 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0

 https://maven.apache.org/xsd/settings-1.2.0.xsd"\> _\<!-- 可选：把本地仓库放到 D 盘；不写则使用默认的 ~/.m2/repository --\>_

 \<localRepository\>D:/maven-repo\</localRepository\>

 \<mirrors\> _\<!-- 用阿里云镜像代替中央仓库，国内下载更快 --\>_

 \<mirror\> \<id\>aliyunmaven\</id\>

 \<mirrorOf\>central\</mirrorOf\> \<name\>阿里云公共仓库\</name\>

 \<url\>https://maven.aliyun.com/repository/public\</url\> \</mirror\>

 \</mirrors\>

 \<servers\> _\<!-- 私服账号（18.5 节）：id 要与私服仓库或镜像的 id 一致，密码从环境变量读取 --\>_ \<server\>

 \<id\>minimall-nexus\</id\>

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理 \<username\>${env.NEXUS\_USERNAME}\</username\>

 \<password\>${env.NEXUS\_PASSWORD}\</password\> \</server\>

 \</servers\> \</settings\>

**镜像（Mirror）** 是某个仓库的“替身”：访问被替代仓库的请求，都改为访问镜像地址。 mirrorOf 填写被 替代仓库的 id： central 只替代中央仓库（Maven 内置的中央仓库 id 就叫 central ，18.4.6 节）； \* 替代 所有仓库； external:\* 替代除本机（localhost）仓库和文件仓库以外的所有仓库； \*,!repo1 替代除 repo1 外的全部。阿里云官方指南的示例写的是 \* ，但项目 POM 中若还声明了别的仓库（例如某些厂商自己的仓 库）， \* 会把这些请求也转给阿里云而可能找不到依赖，所以个人开发先用 central 更稳妥。 笔者用这份配置（通过 -s 指定）在一个空的本地仓库上完整构建了本章的示例项目，下载都转向了阿里云 （节选一行，为排版折行）：

\[INFO\] Downloading from aliyunmaven: https://maven.aliyun.com/repository/public/ org/apache/maven/plugins/maven-plugins/42/maven-plugins-42.pom

servers 保存需要认证的仓库账号，Maven 通过 id 把账号和仓库关联起来， ${env.NEXUS\_PASSWORD} 表示 从环境变量读取。配置是否生效，最可靠的办法是用 mvn help:effective-settings 查看合并后的结果，下 面是镜像部分的真实输出：

 \<mirrors\> \<mirror\>

 \<mirrorOf\>central\</mirrorOf\> \<name\>阿里云公共仓库\</name\>

 \<url\>https://maven.aliyun.com/repository/public\</url\> \<id\>aliyunmaven\</id\>

 \</mirror\> \<mirror\>

 \<mirrorOf\>external:http:\*\</mirrorOf\> \<name\>Pseudo repository to mirror external repositories initially using HTTP.\</name\> \<url\>http://0.0.0.0/\</url\>

 \<blocked\>true\</blocked\> \<id\>maven-default-http-blocker\</id\>

 \</mirror\>

第二个镜像不是你配置的，而是 Maven 3.8.1 起写在全局 settings.xml 中的 **HTTP 阻断器**：使用不安全的 http:// 协议的外部仓库一律被阻止，防止依赖在传输途中被篡改。18.5 节的调试训练会看到它的报错。

**警告** **不要把仓库密码写进 pom.xml，也不要把含密码的 settings.xml 提交到 Git** pom.xml 随代码进入 Git，任何能看到代码的人都能看到其中的密码； settings.xml 是个人文件，同样 不能放进项目仓库。推荐两种做法：一是用 ${env.XXX} 从环境变量读取，CI 中由密钥管理功能注入 （第 53 章）；二是使用 Maven 自带的密码加密，先用 mvn --encrypt-master-password 加密一个主密 码，把它输出的密文写进自己创建的 ~/.m2/settings-security.xml （这条命令只打印结果，不会替你 写文件），再用 mvn --encrypt-password 生成加密后的仓库密码，填进 server 的 password 中。万一 密码已被提交，除了按第 17 章的方法处理历史记录，还必须**立即更换密码**。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

**最佳实践** **settings.xml 的三条团队约定**

1. 只修改用户级的 `~/.m2/settings.xml` ，不动 Maven 安装目录下的全局文件，升级 Maven 时配置

不会丢失。

2. 公司提供统一的 `settings.xml` 模板（镜像指向私服），新同事直接复制使用。
3. 每次修改后先用 `mvn help:effective-settings` 确认生效，再开始构建。

### 18.2.3 在 IDEA 与 PowerShell 中使用 Maven MUST KNOW

**IDEA**：IDEA 内置了一份 Maven（界面中显示为 Bundled），打开包含 `pom.xml` 的目录时会自动识别为 Maven 项目。在 Settings → Build, Execution, Deployment → Build Tools → Maven 中可以设置 Maven home path、User settings file 和 Local repository，**建议都指向你自己安装的 Maven 与** `~/.m2/settings.xml` ，让 IDEA 与命令行的构建行为一致；同一页面的 Runner 子页可以设置 Maven 使用的 JRE。右侧的 Maven 工具窗口列出了 Lifecycle（生命周期）与 Plugins（插件），双击即可执行。每次修改 `pom.xml` 后，要点击编辑器右上角浮现的刷新图标或 Reload All Maven Projects，否则 IDEA 的代码提示仍 停留在旧的依赖上。

**PowerShell**：Maven 大量使用 `-D`名称=值 传递参数，这在 Windows 自带的 PowerShell 5.1 中有一个第 3 章预告过的陷阱。

**常见错误** **PowerShell 把 -Dmaven.test.skip=true 拆成了两半**

**错误写法**：在 PowerShell 5.1 中执行 `mvn package -Dmaven.test.skip=true` 。

**后果**（笔者的真实输出，长行已折行并截断）：

```
[ERROR] Unknown lifecycle phase ".test.skip=true". You must specify a valid lifecycle    phase or a goal in the format <plugin-prefix>:<goal> or ...
```

PowerShell 把以 - 开头、中间带点号的参数在点号处拆开，Maven 收到的是 `-Dmaven` 和 `.test.skip=true` 两个参数，于是把后者当成了生命周期阶段。笔者用一个打印命令行参数的小脚本确 认过：连 `-DgroupId=com.example` 也会被拆成 `-DgroupId=com` 和 `.example` 。

**正确写法**：给带点号的参数加上引号。cmd、Git Bash 以及 macOS/Linux 的 bash、zsh 都没有这个问 题。本章其余命令以 bash 写法给出，在 PowerShell 中执行时请记得加引号。

**PowerShell**

```
mvn package "-Dmaven.test.skip=true"
mvn archetype:generate "-DgroupId=com.example" "-DartifactId=hello-maven"
```

| **18.3 约定优于配置：标准目录结构**  | **MUST KNOW** |  |
| --- | --- | --- |
| **18.3.1 一个 Maven 项目长什么样 MUST KNOW** | **18.3.1 一个 Maven 项目长什么样 MUST KNOW** | **18.3.1 一个 Maven 项目长什么样 MUST KNOW** |
| 本章的主线示例是一个小型的 MiniMall 工具项目  | `minimall-demo` | ：它能生成符合全书约定的订单号，并用 |

Jackson 把订单摘要转换成 JSON。项目结构如下：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

minimall-demo/ ├── pom.xml 项目对象模型：坐标、依赖、插件

├── src/ │ ├── main/

│ │ ├── java/ 主代码，按包名分目录 │ │ │ └── com/example/minimall/

│ │ │ ├── App.java │ │ │ └── common/OrderNoGenerator.java

│ │ └── resources/ 主代码使用的配置文件等资源 │ │ └── app.properties

│ └── test/ │ ├── java/ 测试代码，包名与被测类一致

│ │ └── com/example/minimall/common/OrderNoGeneratorTest.java │ └── resources/ 测试专用的配置文件（可选）

└── target/ 构建输出目录：自动生成，不提交 Git

### 每个目录的职责和构建后的去向如下：

| **目录** | **放什么** | **构建后去哪里** |
| --- | --- | --- |
| src/main/java | 主代码 .java | 编译为 target/classes 下的 .class |
| src/main/resources | 配置、映射 XML、模板 | 复制到 target/classes |
| src/test/java | 测试代码 | 编译到 target/test-classes |
| src/test/resources | 测试配置 | 复制到 target/test-classes |
| target | 全部构建产物 | mvn clean 时整体删除 |

### 最关键的一点是： target/classes 就是类路径的根目录。 src/main/resources/app.properties 构建后位于

target/classes/app.properties ，打包后位于 jar 的根目录，所以代码用 App.class.getResourceAsStream("/app.properties") 读取，开头的 / 指类路径的根，而不是磁盘的根目 录。测试运行时， target/test-classes 和 target/classes 都在类路径上，所以测试能访问主代码，主代码 却看不到测试代码。

### 执行 mvn package （18.9 节）之后， target 目录中的内容如下（根据笔者的真实构建结果整理）：

target/ ├── classes/ 主代码的 .class 与复制过来的资源文件

├── generated-sources/ 注解处理器生成的源码（本例为空） ├── generated-test-sources/ 测试代码的注解处理器输出（本例为空）

├── maven-archiver/ 打包时记录坐标信息的 pom.properties ├── maven-status/ 编译插件做增量编译用的状态文件

├── surefire-reports/ 每个测试类的报告（.txt 与 .xml） ├── test-classes/ 测试代码的 .class

└── minimall-demo-1.0.0-SNAPSHOT.jar 最终产物

**约定优于配置（Convention over Configuration）** 指的就是这种设计：Maven 预先规定了源码、资源和 输出的位置，遵守约定， pom.xml 中一行目录配置都不用写。在 Maven 之前流行的 Ant 中，每个项目都要 在 build.xml 里自己声明这些目录，十个项目可能有十种结构。有了统一约定，任何 Java 开发者打开任何 Maven 项目都能立刻找到代码，IDEA、CI 和代码扫描工具也都认识这套结构。第 17 章的 .gitignore 忽略 target/ ，正是因为它完全可以由源码重新生成。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

**常见错误** **把配置文件放进了 src/main/java**

**错误做法**：把 `app.properties` 或 MyBatis 的 `ProductMapper.xml` （第 33 章）放进 `src/main/java` 的

某个包目录，和 Java 文件挨在一起。

**后果**：编译插件只处理 `.java` 文件，资源插件只复制 `src/main/resources` ，这些文件**根本不会进入** `target/classes` **和 jar**。笔者实测：把一个 XML 文件放进

`src/main/java/com/example/minimall/mapper/` 后执行 `mvn compile` ， `target/classes` 中并没有它。 读取它会得到 null（练习 18-15），MyBatis 则会报 `Invalid bound statement (not found)` 。 **正确做法**：非 Java 文件一律放进 `src/main/resources` ，需要分类时建立子目录，例如全书约定的 `src/main/resources/mapper/ProductMapper.xml` 。

### 18.3.2 创建 Maven 项目的三种方式 MUST KNOW

1. **命令行原型（Archetype）**。原型就是项目模板， `maven-archetype-quickstart` 是最基础的一个：

**Shell**

```
mvn archetype:generate -DgroupId=com.example -DartifactId=hello-maven \
    -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 \
    -DjavaCompilerVersion=21 -DinteractiveMode=false
```

笔者执行后得到了 `pom.xml` 、一个打印 Hello World 的 `App.java` 、测试类 `AppTest.java` 和一个 `.mvn` 目 录， `pom.xml` 中已写好 `maven.compiler.release` 为 21、JUnit 5 的 BOM 和一组固定版本的插件。 - `DinteractiveMode=false` 表示不进入交互式问答。

2. **IDEA**：New Project → 左侧选择 Java → Build system 选择 Maven → 展开 Advanced Settings 填写 GroupId 和 ArtifactId。
3. **Spring Initializr**（网址 start.spring.io，IDEA 中为 New Project → Spring Boot）：这是 Spring Boot 项目的标准起点，第 30 章会正式使用，18.14 节逐行解读的就是同款结构的 `pom.xml` 。

**开发者思维** **“约定”为什么比“配置”更好？**

约定把“每个项目都要重复做的决定”提前做好了：源码、测试、产物放在哪里，这些问题没有对错之 分，但每个项目各自决定，沟通成本和出错概率都会上升。约定也可以改，POM 中的 `sourceDirectory` 等配置能修改默认目录，但几乎从来不应该这么做：IDE、CI、代码扫描工具都假设你 使用默认结构，偏离约定就要在每个工具上额外配置一遍。

这背后是一条朴素的工程原则：**除非有充分的理由，否则跟随社区约定**。第 32 章讨论分层与分包、第 55 章讨论代码规范时，还会反复遇到它。

### 18.4 pom.xml 详解 MUST KNOW

### 18.4.1 第一个 pom.xml MUST KNOW

先看 `minimall-demo` 的完整 POM，再逐段拆解。XML 中的 `<!-- -->` 是注释：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

**minimall-demo/pom.xml** **XML**

\<?xml version="1.0" encoding="UTF-8"?\> \<project xmlns="http://maven.apache.org/POM/4.0.0"

 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd"\> \<modelVersion\>4.0.0\</modelVersion\>

 _\<!-- ① 坐标：这个项目在全世界的“身份证号” --\>_ \<groupId\>com.example\</groupId\>

 \<artifactId\>minimall-demo\</artifactId\> \<version\>1.0.0-SNAPSHOT\</version\>

 \<packaging\>jar\</packaging\>

 \<name\>minimall-demo\</name\> \<description\>第 18 章：第一个 Maven 项目\</description\>

 _\<!-- ② 属性：统一管理编译版本、编码和依赖版本号 --\>_ \<properties\>

 \<maven.compiler.release\>21\</maven.compiler.release\> \<project.build.sourceEncoding\>UTF-8\</project.build.sourceEncoding\> \<jackson.version\>2.21.4\</jackson.version\>

 \<junit.version\>5.12.2\</junit.version\> \</properties\>

 _\<!-- ③ 依赖：只写“我直接用到的库”，它们依赖的库由 Maven 自动下载 --\>_ \<dependencies\>

 \<dependency\> \<groupId\>com.fasterxml.jackson.core\</groupId\>

 \<artifactId\>jackson-databind\</artifactId\> \<version\>${jackson.version}\</version\>

 \</dependency\> \<dependency\>

 \<groupId\>org.junit.jupiter\</groupId\> \<artifactId\>junit-jupiter\</artifactId\>

 \<version\>${junit.version}\</version\> \<scope\>test\</scope\>

 \</dependency\> \</dependencies\>

\</project\>

开头的 xmlns 与 xsi:schemaLocation 声明这是一份 POM 4.0.0 格式的文档，IDEA 据此提供标签补全和校 验； modelVersion 必须写 4.0.0 ，它是 Maven 2 和 Maven 3 共同使用的 POM 模型版本。这个 POM 里 没有一行“源码在哪、输出到哪”的配置，因为这些都来自 18.3 节的约定和 18.4.6 节的 Super POM。项目 的三个 Java 文件如下：

**src/main/java/com/example/minimall/common/OrderNoGenerator.java** **Java**

package com.example.minimall.common;

import java.time.Clock; import java.time.LocalDateTime;

import java.time.format.DateTimeFormatter; import java.util.concurrent.ThreadLocalRandom;

_/\*\* 订单号 = UTC 毫秒时间 yyyyMMddHHmmssSSS（17 位）+ 6 位随机数字，共 23 位 \*/_ public class OrderNoGenerator {

 private static final DateTimeFormatter TIME = DateTimeFormatter.ofPattern("yyyyMMddHHmmssSSS");

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

 private final Clock clock;

 public OrderNoGenerator() { this(Clock.systemUTC());

 }

 public OrderNoGenerator(Clock clock) { _// 测试时可以传入一个固定的时钟_ this.clock = clock;

 }

 public String next() { String time = LocalDateTime.now(clock).format(TIME);

 int random = ThreadLocalRandom.current().nextInt(1\_000\_000); _// 0 ~ 999999_ return time + String.format("%06d", random); _// 不足 6 位左侧补 0_ }

}

**src/main/java/com/example/minimall/App.java** **Java**

package com.example.minimall;

import com.example.minimall.common.OrderNoGenerator; import com.fasterxml.jackson.databind.ObjectMapper;

import java.io.InputStream; import java.math.BigDecimal;

import java.util.Properties;

public class App { record OrderSummary(String orderNo, Long userId, BigDecimal totalAmount, String status) { }

 public static void main(String\[\] args) throws Exception { Properties props = new Properties();

 try (InputStream in = App.class.getResourceAsStream("/app.properties")) { props.load(in); _// 从类路径根目录读取配置文件_ }

 System.out.println(props.getProperty("app.name") + " " + props.getProperty("app.version"));

 String orderNo = new OrderNoGenerator().next(); OrderSummary summary = new OrderSummary(orderNo, 1001L, new BigDecimal("198.00"), "PENDING\_PAYMENT");

 System.out.println(new ObjectMapper().writeValueAsString(summary)); }

}

**src/test/java/com/example/minimall/common/OrderNoGeneratorTest.java** **Java**

package com.example.minimall.common;

import org.junit.jupiter.api.Test;

| import |  |  java.time.Clock; |
| --- | --- | --- |
| import |  |  java.time.Instant; |
| import |  |  java.time.ZoneOffset; |
| import | static org.junit.jupiter.api.Assertions.assertEquals; |  |
| import | static org.junit.jupiter.api.Assertions.assertTrue; |  |
| class |  | OrderNoGeneratorTest { |

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

 @Test void orderNoHas23Digits() {

 String orderNo = new OrderNoGenerator().next(); assertEquals(23, orderNo.length());

 assertTrue(orderNo.chars().allMatch(Character::isDigit)); }

 @Test void orderNoStartsWithUtcTime() {

 Clock fixed = Clock.fixed(Instant.parse("2026-03-01T08:30:00.123Z"), ZoneOffset.UTC);

 String orderNo = new OrderNoGenerator(fixed).next(); assertTrue(orderNo.startsWith("20260301083000123"), orderNo);

 } }

### src/main/resources/app.properties 中只有两行： app.name=MiniMall Demo 和

### app.version=${project.version} （第二行在 18.10 节开启资源过滤后才会被替换）。

代码要点： OrderNoGenerator 按全书约定生成 23 位订单号，它通过构造器接收一个 Clock （第 13 章）， 测试时传入固定时钟，结果就可以预测； App 先读取配置文件，再用 Jackson 输出订单摘要的 JSON；测试 类中， @Test 标记测试方法， assertEquals 、 assertTrue 是 JUnit 5 的断言，JUnit 的系统讲解在第 48 章，本章只需知道“断言失败，测试就失败”。在项目根目录第一次执行 mvn compile ，运行结果如下（为 排版只保留了第一条下载记录并折行；笔者在空的本地仓库上重做这一步时，这样的下载记录有 100 多 条）：

\[INFO\] Scanning for projects... \[INFO\] 

\[INFO\] ---------------------\< com.example:minimall-demo \>---------------------- \[INFO\] Building minimall-demo 1.0.0-SNAPSHOT

\[INFO\] from pom.xml \[INFO\] --------------------------------\[ jar \]--------------------------------- Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/ maven-resources-plugin/3.4.0/maven-resources-plugin-3.4.0.pom (7.9 kB at 13 kB/s) \[INFO\] 

\[INFO\] --- resources:3.4.0:resources (default-resources) @ minimall-demo --- \[INFO\] Copying 1 resource from src\\main\\resources to target\\classes

\[INFO\] \[INFO\] --- compiler:3.15.0:compile (default-compile) @ minimall-demo --- \[INFO\] Recompiling the module because of changed source code.

\[INFO\] Compiling 2 source files with javac \[debug release 21\] to target\\classes \[INFO\] ------------------------------------------------------------------------ \[INFO\] BUILD SUCCESS

\[INFO\] ------------------------------------------------------------------------ \[INFO\] Total time: 4.952 s

\[INFO\] Finished at: 2026-11-01T20:12:01+08:00

### 学会读这段日志，后面排查问题会轻松很多：

- **第一次构建会下载很多东西**。Maven 自己的插件（resources、compiler 等）也是从仓库下载的 jar，下 载后缓存在本地仓库，第二次构建只需一两秒。
- **--- resources:3.4.0:resources (default-resources) @ minimall-demo ---** 的格式是 插件前缀:插件版

### 本:目标 (执行 id) @ 模块名 ，18.8 节会解释“目标”和“执行 id”。

- **\[debug release 21\]** 表示带调试信息编译（否则断点调试时看不到变量名），并使用 --release 21 。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

- 最后的 **BUILD SUCCESS** 或 **BUILD FAILURE** 是结论；失败时，真正的原因通常在第一段 `[ERROR]` 中。

### 18.4.2 坐标：groupId、artifactId、version 与 packaging MUST KNOW

**坐标（Coordinates）** 由 `groupId` 、 `artifactId` 、 `version` 三部分组成，简称 **GAV**，它在全世界范围内唯 一标识一个**构件（artifact）**，也就是 Maven 管理的一个 jar、war 或 pom 文件，就像“出版社 + 书名 + 版次”唯一确定一本书。

- **groupId**：组织或项目群的标识，惯例是**反写的域名**，例如 `org.springframework.boot` 。本书示例统一使 用 `com.example` （ `example.com` 是专门保留给文档示例的域名）。
- **artifactId**：模块名，惯例是**小写字母加连字符**，例如 `spring-boot-starter-web` 。产物的默认文件名就 是 `artifactId-version.jar` 。
- **version**：版本号。多数开源项目遵循**语义化版本（Semantic Versioning）** 主版本.次版本.修订号 ：主 版本变化表示有不兼容的修改，次版本表示向后兼容的新功能，修订号表示问题修复。所以 Jackson 从

2.21.4 升到 2.21.5 风险很小，Spring Boot 从 3.x 升到 4.x 则需要认真迁移。

- **packaging**：打包方式，默认 `jar` 。 `war` 用于部署到外部 Web 容器的传统应用； `pom` 表示工程只有 POM、不产出代码包，用于父工程和聚合工程（18.11、18.12 节）。 `name` 、 `description` 只是说明，不 参与依赖解析。

在 Maven 的日志和依赖树中，坐标常常写成一行： `com.fasterxml.jackson.core:jackson-` `databind:jar:2.21.4:compile` ，依次是 groupId、artifactId、打包类型、版本和依赖范围。

### 18.4.3 SNAPSHOT 与正式版本 MUST KNOW

版本号以 `-SNAPSHOT` 结尾的是**快照版本**，表示“开发中、内容随时会变”；不带 `-SNAPSHOT` 的是**正式版本** **（Release）**，一旦发布，内容就**永远不再改变**。

| **对比** | **SNAPSHOT（如** `1.0.0-SNAPSHOT` **）** | **正式版（如** `1.0.0` **）** |
| --- | --- | --- |
| 含义 | 开发中的最新进展 | 已经发布的确定版本 |
| 内容可变吗 | 可以反复发布、覆盖 | 不可变，修改必须发新版本 |
| Maven 是否检查更新 | 按更新策略检查，默认每天一次 | 本地有了就不再下载 |
| 适用场景 | 团队内部联调 | 生产发布、对外提供 |

SNAPSHOT 的机制是：把 `minimall-common:1.0.0-SNAPSHOT` 发布到远程仓库时，文件名会被替换成**时间戳** **加构建序号**，例如 `minimall-common-1.0.0-20261101.121331-3.jar` ，同时更新元数据文件 `maven-` `metadata.xml` ，记录哪一个是“最新的快照”。依赖方按更新策略（updatePolicy，默认每天一次）读取元 数据、下载最新的一份，命令行加 `-U` 可以强制立即检查。 `mvn install` 到本地仓库的快照，则会在同目录 生成一个 `maven-metadata-local.xml` ，其中的 `<localCopy>true</localCopy>` 表示“这是本机构建的”。典 型的版本节奏是：开发时用 `1.0.0-SNAPSHOT` → 发布正式版 `1.0.0` → 立即改为 `1.0.1-SNAPSHOT` 开始下一轮 开发。

**常见错误** **正式发布的版本依赖了别人的 SNAPSHOT** **错误做法**：订单服务发布 `2.3.0` 正式版时， `pom.xml` 中仍然依赖着 `minimall-common:1.0.0-` `SNAPSHOT` 。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

**后果**：今天构建的 `2.3.0` 和下周重新构建的 `2.3.0` 可能包含不同的公共代码，因为那个 SNAPSHOT 在此期间被覆盖了；线上出问题时，你甚至无法还原当时用的是哪份代码。

**正确做法**：发布前把所有依赖都换成正式版本；maven-release-plugin 检测到 SNAPSHOT 依赖时会直 接拒绝发布，许多团队还在 CI 中加入同样的检查。

### 18.4.4 properties：统一管理版本与编码 MUST KNOW

`properties` 中可以定义任意属性，再用 `${`属性名} 引用，例如 `${jackson.version}` 。把版本号集中定义成 属性，升级时只需修改一处，也一眼就能看清项目用了哪些版本。除了自定义属性，常用的还有 Maven 内置 的属性：

| **属性** | **含义** |
| --- | --- |
| `${project.version}` 、 `${project.groupId}` | 当前项目的版本、groupId |
| `${project.basedir}` | 项目根目录（ `pom.xml` 所在目录） |
| `${project.build.directory}` | 构建输出目录，默认是 `target` |
| `${user.home}` 、 `${java.home}` | Java 系统属性 |
| `${env.JAVA_HOME}` | 环境变量 |

还有一类属性是**专门给插件读取的**，名字是插件约定好的，不能随意更改：

- `maven.compiler.release` ：maven-compiler-plugin 的 `release` 参数，相当于 `javac --release 21` 。
- `project.build.sourceEncoding` ：编译和复制资源时使用的编码。第 3 章说过要在 POM 中声明它，说的 就是这一行。笔者把它删掉后重新构建，Maven 立即给出了警告（两行原文各为一行，为排版折行）：

```
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources,    i.e. build is platform dependent!
[WARNING] File encoding has not been set, using platform encoding UTF-8,    i.e. build is platform dependent!
```

也就是说，现在只是恰好用了这台机器的默认编码 UTF-8，换到默认编码为 GBK 的环境（例如 JDK 17 及以 前的简体中文 Windows），同一份代码就可能报出第 3 章的“编码 GBK 的不可映射字符”。 为什么推荐 `release` ，而不是老式的 `maven.compiler.source` 与 `maven.compiler.target` ？后者只规定语法 级别和类文件版本，不限制你使用哪些 JDK API； `release` 则会对照目标版本的 API 做检查。笔者在 JDK 21 上编译一个调用了 `List.getFirst()` （Java 21 新增）的类：用 `--release 17` ，编译直接报错“找不到符 号：方法 getFirst()”；用 `-source 17 -target 17` ，只得到一个警告“未与 -source 17 一起设置系统模块 路径”就编译成功了，生成的类文件拿到 Java 17 上运行，会因为找不到这个方法而抛出 NoSuchMethodError。 `release` 把问题提前到了编译期。

### 18.4.5 dependencies 与 build MUST KNOW

`dependencies` 中的每个 `dependency` 都是一条依赖声明，常用的子元素如下：

| **元素** | **作用** | **详见** |
| --- | --- | --- |
| `groupId` 、 `artifactId` 、 `version` | 依赖的坐标 | 18.4.2 节 |

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

| **元素** | **作用** | **详见** |
| --- | --- | --- |
| scope | 依赖范围，默认 compile | 18.6 节 |
| optional | 设为 true 时不传递给依赖本项目的项目 | 18.6 节 |
| exclusions | 排除某个传递依赖 | 18.7 节 |
| type | 构件类型，默认 jar，导入 BOM 时为 pom | 18.11 节 |
| classifier | 同一版本下的变体，如源码包 sources | — |

### 注意 POM 中注释③的那句话：只声明你的代码直接使用的库， jackson-core 和 jackson-annotations 由 Maven 自动处理。

### build 元素负责“怎么构建”，常用的子元素有 finalName （产物文件名，默认 artifactId-version ）、

### resources （资源目录与过滤）、 plugins （本项目使用并配置的插件）和 pluginManagement （只统一插件 版本与配置，18.10.1、18.11.4 节）。 minimall-demo 现在还没有 build ，插件都使用默认配置，18.10 节 会补上。

## 18.4.6 Super POM 与有效 POM MUST KNOW

### 深入原理 这个 POM 为什么这么短还能工作？

Maven 内置了一个 **Super POM（超级 POM）**，**所有 POM 都隐式继承它**，就像所有 Java 类都隐式 继承 Object 。Super POM 定义了中央仓库的地址、标准目录结构、默认产物文件名等一系列默认值。 你的 POM 加上它所继承的全部内容，合并起来叫作**有效 POM（Effective POM）**，执行 mvn help:effective-pom 就能看到。下面是 minimall-demo 有效 POM 中的两个片段（笔者的真实输出，路 径已改写）：

 \<repositories\> \<repository\>

 \<snapshots\> \<enabled\>false\</enabled\>

 \</snapshots\> \<id\>central\</id\>

 \<name\>Central Repository\</name\> \<url\>https://repo.maven.apache.org/maven2\</url\>

 \</repository\> \</repositories\>

 ... \<sourceDirectory\>C:\\dev\\minimall-demo\\src\\main\\java\</sourceDirectory\>

 \<testSourceDirectory\>C:\\dev\\minimall-demo\\src\\test\\java\</testSourceDirectory\> \<outputDirectory\>C:\\dev\\minimall-demo\\target\\classes\</outputDirectory\>

 ... \<finalName\>minimall-demo-1.0.0-SNAPSHOT\</finalName\>

由此可以读出三个事实：中央仓库的 id 是 central ，所以镜像配置写 \<mirrorOf\>central\</mirrorOf\> ；中央仓库关闭了快照（ snapshots.enabled=false ），所以它只提供正 式版本； src/main/java 和 target/classes 这些“约定”，本质上就是 Super POM 中写好的默认配 置。以后遇到“某项配置到底从哪里来”的疑问，第一反应就应该是查看有效 POM。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### 18.5 坐标与仓库 MUST KNOW

**仓库（Repository）** 是按坐标组织、存放构件的地方。Maven 世界中有三种仓库：本地仓库、中央仓库和 私服，镜像则是访问它们的“替代地址”。

**通俗理解** **家里的储物柜、全国总仓、附近的分仓和公司仓库** 本地仓库像你家的储物柜，用过的东西都留一份，下次直接拿；中央仓库像全国总仓，什么都有，但离 你远；镜像像离你最近的分仓，货和总仓一模一样，只是路更近；私服像公司自己的仓库，既替员工从 总仓统一进货，又存放公司内部自己生产的东西。

回到准确的定义：对 Maven 来说，镜像和私服都只是“一个可以下载构件的地址”，区别在于它们在 网络结构中扮演的角色。

### 18.5.1 本地仓库：坐标就是目录 MUST KNOW

构件在仓库中的存放路径完全由坐标决定：**groupId 中的点换成目录分隔符，再依次接上 artifactId、** **version，最后是** `artifactId-version.`**扩展名** 。 `com.fasterxml.jackson.core:jackson-databind:2.21.4` 在 本地仓库中的目录内容如下（路径已改写）：

```
C:\Users\you\.m2\repository\com\fasterxml\jackson\core\jackson-databind\2.21.4\    _remote.repositories
    jackson-databind-2.21.4.jar
    jackson-databind-2.21.4.jar.sha1
    jackson-databind-2.21.4.pom
    jackson-databind-2.21.4.pom.sha1
```

- `.jar` 是代码本身。
- `.pom` 是这个依赖自己的 POM。Maven 正是读取它才知道 `jackson-databind` 还依赖 `jackson-core` 和 `jackson-annotations` ，这就是传递依赖的来源；其中还声明了几个 `test` 范围的依赖（JUnit 等），它们 不会传递给你（18.6 节）。
- `.sha1` 是校验和，Maven 下载时据此发现文件损坏或被篡改。笔者用 `sha1sum` 计算这个 jar，结果与文 件中的值完全一致。
- `_remote.repositories` 是解析器的内部记录，标明构件来自哪个仓库（这里是 `central` ），不要手动修 改。

### 18.5.2 中央仓库、镜像与私服 MUST KNOW

**中央仓库（Maven Central）** 由 Sonatype 运营，地址就是 Super POM 中的那一个，几乎所有开源 Java 库都在这里发布。查找坐标和版本可以使用官方搜索站点 central.sonatype.com 或第三方站点 mvnrepository.com，页面上能直接复制 `dependency` 片段。**镜像**只改变“去哪里下载”，不改变“下载什 么”：同一个坐标，从中央仓库和从阿里云镜像下载的文件应当完全相同。

**私服（Private Repository）** 是公司在内网搭建的仓库管理器，最常见的是 Sonatype Nexus Repository 和 JFrog Artifactory。公司需要它，主要因为：**加速与稳定**，团队中第一个人下载过的依赖，其他人直接从 内网获取；**共享内部构件**，公司自研的 `minimall-common` 不会发布到中央仓库，却要被多个项目使用；**管控** **与安全**，可以审核第三方库、屏蔽有漏洞的版本，不能访问外网的构建环境也有了依赖来源。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

以 Nexus 为例，它有三种仓库类型：**proxy（代理仓库）** 代理中央仓库等外部仓库并缓存结果；**hosted** **（宿主仓库）** 存放公司自己发布的构件，通常分为正式版的 maven-releases 和快照的 maven-snapshots ； **group（仓库组）** 把多个仓库组合成一个统一地址，例如 maven-public 。开发者的 settings.xml 通常把镜 像指向仓库组（ \<mirrorOf\>\*\</mirrorOf\> ），发布构件时则发往宿主仓库，地址写在项目 POM 的 distributionManagement 中：

**pom.xml（片段）** **XML**

\<distributionManagement\> \<repository\> _\<!-- 正式版发往这里 --\>_

 \<id\>minimall-releases\</id\> \<url\>https://nexus.minimall.example/repository/maven-releases/\</url\>

 \</repository\> \<snapshotRepository\> _\<!-- SNAPSHOT 发往这里 --\>_

 \<id\>minimall-snapshots\</id\> \<url\>https://nexus.minimall.example/repository/maven-snapshots/\</url\>

 \</snapshotRepository\> \</distributionManagement\>

### 这里的 id 必须与 settings.xml 中 server 的 id 相同，Maven 才能找到对应的账号密码。执行 mvn

### deploy 时，Maven 根据版本号是否以 -SNAPSHOT 结尾，自动选择发往哪个仓库。没有配置 distributionManagement 就执行 mvn deploy ，笔者得到的真实报错是（长行已折行）：

\[ERROR\] Failed to execute goal org.apache.maven.plugins:maven-deploy-plugin:3.1.4:deploy (default-deploy) on project minimall-demo: Deployment failed: repository element was not specified in the POM inside distributionManagement element or in

 -DaltDeploymentRepository=id::url parameter -\> \[Help 1\]

## 18.5.3 依赖的查找顺序 MUST KNOW

### 当构建需要某个依赖时，Maven 按下面的流程查找：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

构建需要一个依赖 例如 jackson-databind 2.21.4

本地仓库中有吗

有，但是 SNAPSHOT

到了检查更新的时间 没有

或者命令行加了 -U

是

按顺序访问远程仓库 每个仓库先经过镜像替换

有，且是正式版

否 下载成功了吗

是 否

记录失败到 .lastUpdated 文件 校验后存入本地仓库

构建失败

直接使用

需要补充三个细节：

- **远程仓库的访问顺序**：先是 `settings.xml` 中激活的 profile 声明的仓库，然后是项目 POM（及父 POM）声明的仓库，最后是 Super POM 中的中央仓库。访问每个仓库前都会检查是否有匹配的镜像。
- **正式版只下载一次**。本地已有的正式版本不会再去远程检查，这是“正式版不可变”带来的性能收益。
- **失败也会被缓存**。下载失败后，本地仓库对应目录中会留下 `.lastUpdated` 文件，更新间隔（默认一天） 到期前不会重试，这是很多“网络已经修好了，构建还是失败”的根源。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### 调试训练 依赖下载失败（网络、镜像配置与私服认证）

### 现象（Symptom）：新同事第一次构建项目就失败，日志中出现 Could not resolve dependencies 或

### could not be resolved 。

### 错误信息（Error Message）：笔者分别制造了五种常见原因（镜像与私服的实验通过 -s 指定临时

### settings 文件完成，长行已折行）。

### ① 坐标或版本写错，中央仓库中根本没有（把 Jackson 版本写成了不存在的 2.99.0）：

\[ERROR\] dependency: com.fasterxml.jackson.core:jackson-databind:jar:2.99.0 (compile) \[ERROR\] Could not find artifact com.fasterxml.jackson.core:jackson-databind:jar:2.99.0 in central (https://repo.maven.apache.org/maven2)

### ② 紧接着再构建一次，Maven 没有重新访问网络，而是直接报告“上次失败的结果已缓存”：

\[ERROR\] com.fasterxml.jackson.core:jackson-databind:jar:2.99.0 was not found in https://repo.maven.apache.org/maven2 during a previous attempt. This failure was cached in the local repository and resolution is not reattempted until the update interval of central has elapsed or updates are forced

### ③ 镜像地址无法访问（例如公司私服的域名在没连 VPN 时无法解析）：

\[ERROR\] ... Could not transfer artifact org.apache.maven.plugins:maven-resources-plugin: pom:3.4.0 from/to minimall-nexus

 (https://nexus.minimall.invalid/repository/maven-public/): No such host is known (nexus.minimall.invalid)

### ④ 私服需要认证，但没有配置账号或账号错误（笔者用一个必须认证的公共仓库地址模拟）：

\[ERROR\] ... Could not transfer artifact org.apache.maven.plugins:maven-resources-plugin: pom:3.4.0 from/to minimall-nexus (https://maven.pkg.github.com/octocat/hello-world): status code: 401, reason phrase: Unauthorized (401)

### ⑤ POM 中声明了一个使用 http:// 的老私服：

\[ERROR\] ... from/to maven-default-http-blocker (http://0.0.0.0/): Blocked mirror for repositories: \[old-nexus (http://nexus.minimall.invalid/repository/maven-public/, default, releases+snapshots)\]

### 可能原因（Possible Causes）：1. 坐标或版本拼写错误；2. 网络不通、代理或 VPN 未配置；3. 镜像

### 地址写错；4. 私服认证失败（没有配置 server ，或 server 的 id 与仓库 id 不一致）；5. 仓库使用 HTTP 被阻断；6. 之前的失败被缓存。

### 排查过程（Investigation）：1. 找到第一条 \[ERROR\] ，看清是哪个坐标、从哪个仓库（ from/to 后的

id 和地址）获取失败。2. Could not find artifact 表示“仓库能访问，但里面没有”，到 central.sonatype.com 核对坐标； Could not transfer 表示“连接或权限有问题”，再看后半句： No such host 、超时指向网络， 401 、 403 指向认证， Blocked mirror 指向 HTTP 阻断。3. 执行 mvn help:effective-settings 确认生效的镜像与 server 。4. 加 -X 重新执行，查看每次请求的地址。 **根本原因（Root Cause）**：坐标、网络、镜像、认证、协议中任何一环出错，都会让 18.5.3 节的获取 流程失败；失败结果又被本地缓存，掩盖了“问题已经修好”的事实。

### 修复（Fix）：针对原因修正坐标、网络或配置；认证失败时确认 server 的 id 与镜像（或仓库）的 id 完全一致；HTTP 仓库请管理员改为 HTTPS。修正后加 -U 忽略失败缓存、强制重新检查；实在不 行，删除本地仓库中对应的目录再构建：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理 **Shell**

```
mvn -U clean package
```

**预防（Prevention）**：团队统一 `settings.xml` 模板；新增依赖时从官方站点复制坐标，不要手打；私 服一律使用 HTTPS。

### 18.6 依赖范围 Scope MUST KNOW

第 3 章讲过，JVM 通过**类路径（classpath）**查找类。Maven 实际上为每个项目维护了几套不同的类路径： 编译主代码时用一套，编译和运行测试时用一套，运行和打包时又是一套。**依赖范围（Dependency** **Scope）** 决定一个依赖出现在哪几套类路径中。

| **Scope** | **编译主代码** | **编译与运行测试** | **运行与打包** | **会传递吗** | **典型例子** |
| --- | --- | --- | --- | --- | --- |
| compile（默认） | 是 | 是 | 是 | 是 | jackson-databind |
| provided | 是 | 是 | 否，由运行环境提供 | 否 | jakarta.servlet-api |
| runtime | 否 | 是 | 是 | 是 | mysql-connector-j |
| test | 否 | 是 | 否 | 否 | junit-jupiter |
| system | 是 | 是 | 否 | 是 | 本机磁盘上的 jar，不推荐 |
| import | 不适用 | 不适用 | 不适用 | 不适用 | 导入 BOM（18.11 节） |

逐个来看：

- **compile**：默认值，不写 `scope` 就是它，处处可用并且会传递，绝大多数依赖都是这个范围。
- **provided**：编译和测试时需要，但运行环境会提供，不需要打包。经典例子是部署到外部 Tomcat 的 war 中的 `jakarta.servlet-api` ：Tomcat 自带 Servlet API，应用再带一份反而可能冲突。特别注意， Spring Boot 的可执行 jar 默认**会**把 provided 依赖也打进 `BOOT-INF/lib` （笔者实测，把 commons- lang3 设为 provided 后它仍在打包结果中），因为内嵌 Tomcat 的应用并没有一个“外部容器”来提供 它们。
- **runtime**：编译主代码时不需要，运行和测试时需要，典型例子是 JDBC 驱动。
- **test**：只在编译和运行测试时可用，例如 JUnit 5、 `spring-boot-starter-test` 。
- **system**：与 provided 类似，但用 `systemPath` 指定本机某个 jar 的绝对路径，让项目绑定在某台机器的 目录结构上，官方已不推荐。更麻烦的是它会传递：笔者让一个库以 system 范围依赖本机的 jar，再让另 一个项目依赖这个库，依赖树中照样出现了这个 jar（范围仍是 system）；把那个文件挪走后，依赖方构 建失败，报 `Could not find artifact ... at specified path` 。厂商的 SDK 不在任何仓库中时，应该用 `mvn install:install-file -Dfile=sdk.jar -DgroupId=... -DartifactId=... -Dversion=... -` `Dpackaging=jar` 安装到本地仓库，或上传到公司私服。
- **import**：只能用在 `dependencyManagement` 中、 `type` 为 `pom` 的依赖上，用来导入 BOM（18.11 节）。 用一个实验看 runtime 范围的意义：在复制出来的示例工程中，以 runtime 范围加入 MySQL 驱动，再故意 在主代码中直接引用驱动类：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

**pom.xml（片段）** **XML**

\<dependency\> \<groupId\>com.mysql\</groupId\>

 \<artifactId\>mysql-connector-j\</artifactId\> \<version\>9.7.0\</version\>

 \<scope\>runtime\</scope\> \</dependency\>

**src/main/java/com/example/minimall/config/DriverCheck.java** **Java**

package com.example.minimall.config;

import com.mysql.cj.jdbc.Driver; _// 错误示范：直接引用 runtime 范围依赖中的类_

public class DriverCheck { public static String driverName() {

 return Driver.class.getName(); }

}

### 执行 mvn compile ，真实输出如下（路径已缩短）：

\[ERROR\] .../config/DriverCheck.java:\[3,25\] 程序包com.mysql.cj.jdbc不存在 \[ERROR\] .../config/DriverCheck.java:\[7,16\] 找不到符号

### 英文环境下为 package com.mysql.cj.jdbc does not exist 。runtime 范围的驱动在编译主代码时不在类路

### 径上。把 DriverCheck 改成只用 JDK 的 java.sql.DriverManager 列出已加载的驱动，再写一个测试调用 它， mvn test 通过，驱动列表中有 com.mysql.cj.jdbc.Driver ：运行时和测试时，驱动是存在的。此时的依 赖树是：

\[INFO\] \\- com.mysql:mysql-connector-j:jar:9.7.0:runtime \[INFO\] \\- com.google.protobuf:protobuf-java:jar:4.31.1:runtime

### 可以看到，runtime 依赖的传递依赖也是 runtime 范围。

### 开发者思维 为什么 MySQL 驱动应该是 runtime 范围？

### JDBC（第 25 章）的设计是“面向接口编程”：代码只使用 java.sql.Connection 、

PreparedStatement 等标准接口，具体的驱动在运行时根据 JDBC URL 自动加载。把驱动设为 runtime，就是**用构建工具强制执行这个设计**：谁在业务代码里直接 import com.mysql.cj.jdbc... ，编 译时就会失败，而不是等到要换成 PostgreSQL 时，才发现到处都绑死了 MySQL 的类。 这是一个很好的习惯：**能让编译器帮你守住的规则，就不要只靠代码评审去守**。Spring Initializr 生成的 pom.xml 中，MySQL 驱动默认就是 runtime 范围（18.14 节）。

### 深入原理 传递依赖的范围是怎样计算的？ ADVANCED

### A 依赖 B、B 依赖 C 时，C 对 A 来说是什么范围，由“A 对 B 的范围”和“B 对 C 的范围”共同决 定。下表中行是直接依赖的范围，列是传递依赖在 B 中的范围，“不传递”表示 C 不会进入 A 的依赖 树：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

| **直接 \\ 传递** | **compile** | **provided** | **runtime** | **test** |
| --- | --- | --- | --- | --- |
| compile | compile | 不传递 | runtime | 不传递 |
| provided | provided | 不传递 | provided | 不传递 |
| runtime | runtime | 不传递 | runtime | 不传递 |
| test | test | 不传递 | test | 不传递 |

记住两条就够了：**provided 和 test 永远不传递**；传递下来的范围不会比直接依赖“更宽”。所以 `jackson-databind` 自己 POM 中的 JUnit 依赖不会出现在你的项目中。

相关的还有 `<optional>true</optional>` ：可选依赖在本项目中正常使用，但不会传递给依赖本项目的 其他项目。它常用于“支持多种可选实现”的库，例如同时支持 MySQL 和 PostgreSQL 的工具库把两 个驱动都设为 optional，由使用者自己选择。

**调试训练** **程序包 xxx 不存在** **现象（Symptom）**： `mvn compile` 失败，或者 IDEA 中 `import` 语句一片红。

**错误信息（Error Message）**：笔者把 `minimall-demo` 中的 Jackson 依赖删掉后执行 `mvn compile` （简体中文环境，路径已缩短）：

`[ERROR] COMPILATION ERROR :` ` [ERROR] .../minimall/App.java:[4,38]  `程序包`com.fasterxml.jackson.databind`不存在

` [ERROR] .../minimall/App.java:[25,32]  `找不到符号 符号: 类`  ObjectMapper `

 位置: 类`  com.example.minimall.App `

英文环境下为 `package com.fasterxml.jackson.databind does not exist` 、 `cannot find symbol` 。另一 个真实的变体来自“测试类放错了目录”：把一个使用 JUnit 的测试类放进 `src/main/java` 后，报错为 程序包`org.junit.jupiter.api`不存在 。

**可能原因（Possible Causes）**：1. 根本没有声明这个依赖；2. 范围不对，test 或 runtime 范围的类被 主代码使用；3. 依赖下载失败，日志前面已有下载错误；4. 只是 IDEA 没有重新导入，命令行构建其实 正常；5. 包名变了，最典型的是升级到 Spring Boot 3 后 `javax.validation` 要改成 `jakarta.validation` 。

**排查过程（Investigation）**：1. 先在命令行执行 `mvn compile` ，排除 IDEA 缓存的干扰。2. 执行 `mvn` `dependency:tree` ，看这个依赖是否在树中、范围是什么。3. 向上翻日志，看有没有下载失败。4. 在本 地仓库中打开对应的 jar，确认该版本中真的有这个包。

**根本原因（Root Cause）**：编译主代码时，编译器只能看到 compile、provided、system 范围的依 赖，所需的类不在这条类路径上，就报“程序包不存在”。

**修复（Fix）**：缺什么补什么，并选对范围：

**XML**

```
<dependency>
  <groupId>com.fasterxml.jackson.core</groupId>
```

 `<artifactId>jackson-databind</artifactId>` `<version>${jackson.version}</version>` ` <!--  `_不写_`  scope `_，即_`  compile --> `

```
</dependency>
```

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

测试类则移回 src/test/java 。命令行正常而 IDEA 报错时，在 Maven 工具窗口点击 Reload All Maven Projects，仍不行再用 File → Invalidate Caches。

**预防（Prevention）**：新增依赖后立刻执行一次 mvn compile ；新建类时留意它位于哪个源码目录；升 级框架大版本前先读迁移指南。

### 18.7 传递依赖与依赖冲突 MUST KNOW

### 18.7.1 传递依赖与 dependency:tree MUST KNOW

18.1 节手动找了三个 jar，现在看看 Maven 是怎样替你找的。在 minimall-demo 中执行 mvn dependency:tree ，真实输出如下：

\[INFO\] --- dependency:3.7.0:tree (default-cli) @ minimall-demo --- \[INFO\] com.example:minimall-demo:jar:1.0.0-SNAPSHOT

\[INFO\] +- com.fasterxml.jackson.core:jackson-databind:jar:2.21.4:compile \[INFO\] \| +- com.fasterxml.jackson.core:jackson-annotations:jar:2.21:compile

\[INFO\] \| \\- com.fasterxml.jackson.core:jackson-core:jar:2.21.4:compile \[INFO\] \\- org.junit.jupiter:junit-jupiter:jar:5.12.2:test

\[INFO\] +- org.junit.jupiter:junit-jupiter-api:jar:5.12.2:test \[INFO\] \| +- org.opentest4j:opentest4j:jar:1.3.0:test

\[INFO\] \| +- org.junit.platform:junit-platform-commons:jar:1.12.2:test \[INFO\] \| \\- org.apiguardian:apiguardian-api:jar:1.1.2:test

\[INFO\] +- org.junit.jupiter:junit-jupiter-params:jar:5.12.2:test \[INFO\] \\- org.junit.jupiter:junit-jupiter-engine:jar:5.12.2:test

\[INFO\] \\- org.junit.platform:junit-platform-engine:jar:1.12.2:test

读这棵树的方法：第一行是项目本身，每一层缩进代表依赖深一层， +- 表示“下面还有兄弟节点”， \\- 表 示“这一层的最后一个”；每个节点的格式是 groupId:artifactId:类型:版本:范围 。你在 POM 中只写了 2 个依赖，Maven 却解析出 11 个：Jackson 一支正是 18.1 节手动找的三个 jar，JUnit 一支全部是 test 范 围，不会进入运行时类路径。注意 jackson-annotations 的版本是 2.21 而不是 2.21.4 ，版本号由每个项目 自己决定，这正是手动下载时容易弄错的细节。

常用参数： -Dincludes=org.apache.commons:commons-lang3 只显示与某个依赖有关的路径； -Dverbose 同时 显示被省略的节点； -DoutputFile=tree.txt 把结果写入文件，方便对比升级前后的差异。IDEA 的 Maven 工具窗口中也能打开 Dependency Analyzer（依赖分析器）搜索依赖，冲突的依赖会被标记出来。

### 18.7.2 依赖冲突与 Maven 的调解规则 MUST KNOW

当依赖树中**同一个 groupId:artifactId 以不同版本出现**时，就发生了**依赖冲突（Dependency Conflict）**。 类路径上同名的类只能有效加载一份，Maven 必须选出一个版本，这叫**依赖调解（Dependency** **Mediation）**，规则只有两条：

1. **最短路径优先（Nearest Definition）**：离项目越近（深度越小）的版本胜出，项目直接声明的依赖深度 为 1，永远最近。
2. **先声明优先（First Declaration）**：深度相同时，POM 中先声明的那条路径上的版本胜出。 注意，**Maven 不会自动选择“最高版本”**，这与很多人的直觉不同，也是它与 Gradle 的重要区别（18.13 节）。下面用一个 MiniMall 场景复现冲突。订单模块 minimall-order 要在发货后给用户发短信，它依赖两

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### 个库：

- 短信服务商提供的 SDK com.example.vendor:sms-sdk:1.2.0 ，发布得较早，依赖 commons-lang3 的 **3.4**

### 版；

- 公司自己的公共模块 com.example:minimall-common:1.0.0-SNAPSHOT ，依赖 commons-lang3 的 **3.17.0**

### 版。

### commons-lang3 是 Apache 提供的常用工具库。笔者在本机创建了这两个模块并 mvn install 到本地仓

### 库，关键代码如下：

**sms-sdk/src/main/java/com/example/vendor/sms/SmsClient.java** **Java**

_/\*\* 模拟短信服务商提供的 SDK：多年前发布，依赖 commons-lang3 3.4 \*/_ public class SmsClient {

 public String send(String phone, String content) { if (StringUtils.isAnyBlank(phone, content)) {

 throw new IllegalArgumentException("手机号和短信内容不能为空"); }

 return "SENT to " + phone + ": " + content; }

}

**minimall-common/src/main/java/com/example/minimall/common/ProductNames.java** **Java**

public final class ProductNames { private ProductNames() {

 }

 _/\*\* 商品名过长时截断并加省略号，用于短信、推送标题等长度受限的场景 \*/_ public static String shorten(String name, int maxLength) {

 return StringUtils.abbreviate(name, "…", maxLength); _// 这个三参数重载从 3.6 才有_ }

}

### minimall-order 中的 ShippingNotifier 调用 ProductNames.shorten(productName, 10) 生成短信内容，再 交给 SmsClient 发送；它的单元测试断言商品名“罗技无线蓝牙静音办公鼠标套装”被截成了“罗技无线蓝 牙静音办…”。订单模块的依赖声明如下：

**minimall-order/pom.xml（片段）** **XML**

\<dependencies\> \<dependency\>

 \<groupId\>com.example.vendor\</groupId\> \<artifactId\>sms-sdk\</artifactId\>

 \<version\>1.2.0\</version\> \</dependency\>

 \<dependency\> \<groupId\>com.example\</groupId\>

 \<artifactId\>minimall-common\</artifactId\> \<version\>1.0.0-SNAPSHOT\</version\>

 \</dependency\> _\<!-- 另有 test 范围的 junit-jupiter，省略 --\>_

\</dependencies\>

### 依赖关系如下图，两个版本的 commons-lang3 深度都是 2：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### minimall-order 订单模块

### 第 1 个声明 第 2 个声明

### minimall-common 1.0.0- sms-sdk 1.2.0

### SNAPSHOT 短信 SDK

### 公共模块

### commons-lang3 3.4 commons-lang3 3.17.0 深度 2，先声明 深度 2，后声明

### 调解结果

### 类路径上只有 3.4

### 执行 mvn dependency:tree -Dverbose -Dincludes=org.apache.commons:commons-lang3 ，真实输出证实了推

### 断：

\[INFO\] com.example:minimall-order:jar:1.0.0-SNAPSHOT \[INFO\] +- com.example.vendor:sms-sdk:jar:1.2.0:compile

\[INFO\] \| \\- org.apache.commons:commons-lang3:jar:3.4:compile \[INFO\] \\- com.example:minimall-common:jar:1.0.0-SNAPSHOT:compile

\[INFO\] \\- (org.apache.commons:commons-lang3:jar:3.17.0:compile - omitted for conflict with 3.4)

### 带括号和 omitted for conflict with 3.4 的节点，就是在调解中落败、被省略的版本；不加 -Dverbose 时

### 这一行根本不显示。笔者又做了两组对照实验：

| **写法** | **调解结果** | **依据** | **mvn test** |
| --- | ---: | --- | --- |
| 原始写法：sms-sdk 先声明 | 3.4 | 深度相同，先声明优先 | 失败：NoSuchMethodError |
| 调换顺序：minimall-common 先声明 | 3.17.0 | 深度相同，先声明优先 | 通过 |
| 直接声明 commons-lang3 3.17.0 | 3.17.0 | 深度 1，最短路径优先 | 通过 |

### 第三组的依赖树最能说明“最短路径优先”，两条深度为 2 的路径都被省略了：

\[INFO\] +- com.example.vendor:sms-sdk:jar:1.2.0:compile \[INFO\] \| \\- (org.apache.commons:commons-lang3:jar:3.4:compile - omitted for conflict with 3.17.0) \[INFO\] +- com.example:minimall-common:jar:1.0.0-SNAPSHOT:compile

\[INFO\] \| \\- (org.apache.commons:commons-lang3:jar:3.17.0:compile - omitted for duplicate) \[INFO\] \\- org.apache.commons:commons-lang3:jar:3.17.0:compile

### omitted for duplicate 表示“同一个版本已经在别处出现过”，这不是冲突，只是不重复显示。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

**面试提示** **Maven 遇到版本冲突会选最高版本吗？** 不会，这是高频陷阱题。标准回答是：先比较路径深度，**最短路径优先**；深度相同时**先声明优先**；与版 本大小无关。再补充两点体现实战经验：用 `dependencyManagement` 或直接声明来**锁定**版本，不依赖调 解规则的“运气”；用 `mvn dependency:tree -Dverbose` 查看被省略的版本。若被追问 Gradle，就说明 Gradle 默认选择最高版本。

### 18.7.3 冲突的典型症状与底层原因 MUST KNOW

依赖冲突最麻烦的地方在于：**编译通常没有问题，错误只在运行时、甚至只在某条代码路径被执行时才出现**。 常见症状如下：

| **症状** | **典型原因** |
| --- | --- |
| `NoSuchMethodError` | 代码按新版本编译，运行时却是旧版本，方法不存在或签名变了 |
| `NoClassDefFoundError` 、 `ClassNotFoundException` | 类在另一版本中被删除或移动，或依赖被错误地排除 |
| `AbstractMethodError` | 实现类与接口的版本不匹配，缺少接口新增的方法 |
| `IncompatibleClassChangeError` | 类与接口互换、静态与实例方法互换等结构性变化 |
| 没有任何报错，行为却变了 | 同名方法在不同版本中的语义不同，最危险 |

**深入原理** **为什么编译能通过，运行时却找不到方法？** 关键在于“分别编译”。 `minimall-common` 是在自己的构建中对照 commons-lang3 3.17.0 编译的，编 译器确认 `abbreviate(String, String, int)` 存在，就在字节码中写下一条**符号引用**：类 `org/apache/commons/lang3/StringUtils` 、方法名 `abbreviate` 、描述符

`(Ljava/lang/String;Ljava/lang/String;I)Ljava/lang/String;` 。字节码中没有这个方法的代码，只有 “到时候去那里找”的记录。

编译 `minimall-order` 时，编译器只检查订单模块自己的代码，它调用的 `ProductNames.shorten` 确实存 在，所以编译通过。直到运行时 JVM **第一次执行**那条调用指令，才按符号引用去解析方法（第 15 章讲 过，HotSpot 通常在指令第一次执行时才解析它用到的符号），发现 3.4 版的 `StringUtils` 中没有它， 于是抛出 `NoSuchMethodError` 。

由此得到两个实践结论：冲突可能潜伏在很少执行的代码路径中，上线几周后才爆发，所以**测试覆盖率** **很重要**；看到 `NoSuchMethodError` ，第一反应应当是“运行时的版本与编译时不一致”，而不是怀疑代 码本身。

### 18.7.4 解决冲突：exclusions、直接声明与 dependencyManagement MUST KNOW

解决冲突的思路是**明确告诉 Maven 用哪个版本**，而不是依赖调解规则碰运气。常用的三种方法： **方法一：排除（exclusions）**。在引入 sms-sdk 时，排除它带来的旧版 commons-lang3：

`minimall-order/pom.xml`**（片段）** **XML** `<dependency>`

```
  <groupId>com.example.vendor</groupId>  <artifactId>sms-sdk</artifactId>
  <version>1.2.0</version>
```

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

 \<exclusions\> _\<!-- 排除 SDK 带来的旧版 commons-lang3，统一使用 3.17.0 --\>_

 \<exclusion\> \<groupId\>org.apache.commons\</groupId\>

 \<artifactId\>commons-lang3\</artifactId\> \</exclusion\>

 \</exclusions\> \</dependency\>

### exclusion 中不写版本，表示排除所有版本。修改后依赖树中只剩 3.17.0，测试通过。敢于排除，是因为 commons-lang3 在 3.x 系列中保持向后兼容，sms-sdk 用到的 isAnyBlank 在 3.17.0 中依然存在；换成其 他库时，要先确认被排除一方在新版本下也能正常工作。

### 方法二：直接声明。在订单模块中直接声明 commons-lang3:3.17.0 ，靠“最短路径优先”胜出。缺点是订单 模块的代码并不直接使用它，这条声明的真实目的没有写在任何地方，日后容易被当作“无用依赖”删掉。 方法三：dependencyManagement。在 dependencyManagement 中统一规定版本：

**minimall-order/pom.xml（片段）** **XML**

\<dependencyManagement\> \<dependencies\>

 _\<!-- 不引入依赖，只规定：无论谁传递进来，commons-lang3 一律用 3.17.0 --\>_ \<dependency\>

 \<groupId\>org.apache.commons\</groupId\> \<artifactId\>commons-lang3\</artifactId\>

 \<version\>3.17.0\</version\> \</dependency\>

 \</dependencies\> \</dependencyManagement\>

### 真实输出中出现了新的标记 version managed from 3.4 ，表示这个版本是被管理规则改写的：

\[INFO\] +- com.example.vendor:sms-sdk:jar:1.2.0:compile \[INFO\] \| \\- org.apache.commons:commons-lang3:jar:3.17.0:compile (version managed from 3.4) \[INFO\] \\- com.example:minimall-common:jar:1.0.0-SNAPSHOT:compile

\[INFO\] \\- (org.apache.commons:commons-lang3:jar:3.17.0:compile - version managed from 3.17.0; omitted for duplicate)

| **方法** | **原理** | **适合的场景** |
| --- | --- | --- |
| exclusions | 从某条路径上剪掉一个依赖 | 不需要某个传递依赖，或要换成别的实现 |
| 直接声明 | 最短路径优先 | 你的代码本来就直接使用这个库 |
| dependencyManagement | 统一规定版本，覆盖所有传递路径 | 团队级的版本治理，**首选** |

### dependencyManagement 是 Spring Boot 管理几百个依赖版本的核心机制，18.11 节会展开。

### 调试训练 版本冲突导致 NoSuchMethodError

### 现象（Symptom）：订单模块新接入短信 SDK 后， mvn test 失败（线上则表现为某个接口一调用就

### 报 500），而这段业务代码一行都没有改过。

### 错误信息（Error Message）：笔者复现的真实输出（ NoSuchMethodError 所在行原文为一行，为排版 折行；省略了部分内容和堆栈）：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

\[ERROR\] Tests run: 1, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 0.081 s \<\<\< FAILURE! java.lang.NoSuchMethodError: 'java.lang.String org.apache.commons.lang3.StringUtils .abbreviate(java.lang.String, java.lang.String, int)'

at com.example.minimall.common.ProductNames.shorten(ProductNames.java:11) at com.example.minimall.order.ShippingNotifier.notifyShipped(ShippingNotifier.java:15) at com.example.minimall.order.ShippingNotifierTest.longProductNameIsShortened(...)

### 注意统计信息中是 Errors: 1 而不是 Failures: 1 ：断言不成立叫 Failure，测试过程中抛出了未预期

### 的异常叫 Error。

### 可能原因（Possible Causes）：1. 依赖冲突，运行时的版本比编译时的旧；2. 某个依赖被排除，由不 兼容的版本顶替；3. 同一个类存在于两个不同坐标的 jar 中（例如库改过 groupId），先被加载的那个 “赢了”。

**排查过程（Investigation）**：1. 从异常中读出缺失方法所在的类 org.apache.commons.lang3.StringUtils 。2. 执行 mvn dependency:tree -Dverbose - Dincludes=org.apache.commons:commons-lang3 ，看到 3.17.0 被 3.4 顶替。3. 用 javap -cp commons- lang3-3.4.jar org.apache.commons.lang3.StringUtils 查看旧版本的方法列表，笔者确认 3.4 中只有 (String, int) 和 (String, int, int) 两个 abbreviate 。4. 确认谁需要新版本（ minimall- common ）、谁带来了旧版本（ sms-sdk ）。

### 根本原因（Root Cause）：两个版本深度相同，sms-sdk 先声明，选中了 3.4；而 minimall-common 是对照 3.17.0 编译的，运行时找不到 3.6 才加入的方法重载。

### 修复（Fix）：首选在 dependencyManagement 中锁定 3.17.0（方法三），或在 sms-sdk 上排除旧版本

### （方法一）。修复后再次执行 dependency:tree 确认，并运行全部测试。

### 预防（Prevention）：公共库统一用 dependencyManagement 或 BOM 管理版本；引入新依赖后对比前

### 后的依赖树；在 CI 中启用下面的依赖收敛检查。

### 最佳实践 把依赖冲突消灭在构建阶段

1. **锁定版本**：公共库的版本统一写在父 POM 或 BOM 的 dependencyManagement 中，不依赖调解规 则。
2. **让构建替你发现冲突**：maven-enforcer-plugin 的 dependencyConvergence 规则要求同一个依赖只 能有一个版本。笔者对冲突中的订单模块执行 mvn org.apache.maven.plugins:maven-enforcer- plugin:3.5.0:enforce -Denforcer.rules=dependencyConvergence ，构建立即失败（节选）：

\[ERROR\] Dependency convergence error for org.apache.commons:commons-lang3:jar:3.4 paths to dependency are:

\[ERROR\] +-com.example:minimall-order:jar:1.0.0-SNAPSHOT \[ERROR\] +-com.example.vendor:sms-sdk:jar:1.2.0:compile

\[ERROR\] +-org.apache.commons:commons-lang3:jar:3.4:compile \[ERROR\] and

\[ERROR\] +-com.example:minimall-order:jar:1.0.0-SNAPSHOT \[ERROR\] +-com.example:minimall-common:jar:1.0.0-SNAPSHOT:compile

\[ERROR\] +-org.apache.commons:commons-lang3:jar:3.17.0:compile

### 加上方法三的 dependencyManagement 之后，同一条命令执行成功。练习 18-12 会把它配置到 POM 中，让每次构建都自动检查。 3. 直接使用的库要直接声明。 mvn dependency:analyze 会检查“用了却 没声明”和“声明了却没用”的依赖。笔者对 18.16 节迷你项目的 app 模块执行它，得到（节选）：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

```
[WARNING] Used undeclared dependencies found:
[WARNING]    com.fasterxml.jackson.core:jackson-core:jar:2.21.4:compile
```

### 原因是代码 `import` 了 `jackson-core` 中的 `JsonProcessingException` ，却只声明了 `jackson-`

`databind` ，靠传递依赖“碰巧”能用。这份报告也有误报，例如会把 `junit-jupiter` 这种只负责聚合其 他依赖的构件报为“声明了却没用”，同时把测试代码经它间接使用的 `junit-jupiter-api` 报为“用了 却没声明”（上面节选时省略了这一行），要结合实际判断。 4. **不要使用版本范围**。 `<version>` `[3.0,4.0)</version>` 会让同一份 POM 在不同时间解析出不同版本，构建无法重现。

### 18.8 生命周期：clean、default 与 site MUST KNOW

### 18.8.1 三套生命周期与它们的阶段 MUST KNOW

### 生命周期（Lifecycle） 是一组有固定顺序的阶段（Phase）。Maven 定义了三套相互独立的生命周期：

### clean 清理上一次构建的产物，阶段为 `pre-clean` → `clean` → `post-clean` ；default 是真正的构建过程， 从校验、编译、测试到打包、安装、发布，共 23 个阶段；site 生成项目网站与报告（ `pre-site` → `site` → `post-site` → `site-deploy` ），日常后端开发中用得很少。

### 通俗理解 生命周期是一条流水线，阶段是工位，插件目标是工人

汽车工厂的流水线上排着冲压、焊接、喷漆、总装几个工位，顺序固定，每个工位上站着干活的工人。 Maven 的生命周期就是流水线，阶段是工位，真正干活的是绑定到工位上的**插件目标**。你说“开到总装 工位”（ `mvn package` ），前面的工位就会依次完成；工位本身什么也不做，没有工人的工位直接跳 过。

### default 生命周期中需要熟悉的阶段如下：

| **阶段** | **做什么** |
| --- | --- |
| validate | 校验项目结构与 POM 是否正确 |
| compile | 编译 `src/main/java` （之前的 process-resources 复制主资源） |
| test-compile | 编译 `src/test/java` （之前的 process-test-resources 复制测试资源） |
| test | 运行单元测试 |
| package | 打包成 jar、war 等 |
| verify | 运行集成测试结果检查、质量检查 |
| install | 把产物安装到本地仓库 |
| deploy | 把产物发布到远程仓库 |

完整的 23 个阶段可以从 18.2.3 节那个 `Unknown lifecycle phase` 错误的原文中读到：它按顺序列出了三套 生命周期的全部可用阶段（从 `pre-clean` 到 `site-deploy` ），其中属于 default 的是 `validate,` `initialize, generate-sources, process-sources, generate-resources, process-resources, compile,process-classes, generate-test-sources, process-test-sources, generate-test-resources, process-`

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

test-resources, test-compile, process-test-classes, test, prepare-package, package, pre-

### integration-test, integration-test, post-integration-test, verify, install, deploy 。

### 最重要的规则是：执行某个阶段时，会先依次执行同一套生命周期中它之前的所有阶段。所以 mvn package 从 validate 一路执行到 package。不同生命周期互不影响， mvn clean install 的意思是“先执行 clean 生 命周期到 clean 阶段，再执行 default 生命周期到 install 阶段”。

## 18.8.2 阶段与插件目标 MUST KNOW

**插件（Plugin）** 是提供一个或多个**目标（Goal）** 的 jar，每个目标完成一项具体工作，例如 maven- compiler-plugin 提供 compile 和 testCompile 。**阶段本身不做任何事，干活的是绑定到阶段上的目标。** 对 于 jar 打包方式，Maven 预先做好了一组默认绑定，用 mvn help:describe -Dcmd=install 就能看到，下 面是真实输出（节选，省略号处的阶段均为 Not defined ）：

'install' is a phase corresponding to this plugin: org.apache.maven.plugins:maven-install-plugin:3.1.4:install

It is a part of the lifecycle for the POM packaging 'jar'. This lifecycle includes the following phases:

- validate: Not defined ...
- process-resources: org.apache.maven.plugins:maven-resources-plugin:3.4.0:resources
- compile: org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile ...
- process-test-resources: org.apache.maven.plugins:maven-resources-plugin:3.4.0:testResources
- test-compile: org.apache.maven.plugins:maven-compiler-plugin:3.15.0:testCompile
- process-test-classes: Not defined
- test: org.apache.maven.plugins:maven-surefire-plugin:3.5.4:test
- prepare-package: Not defined
- package: org.apache.maven.plugins:maven-jar-plugin:3.5.0:jar ...
- verify: Not defined
- install: org.apache.maven.plugins:maven-install-plugin:3.1.4:install
- deploy: org.apache.maven.plugins:maven-deploy-plugin:3.1.4:deploy

### Not defined 的阶段没有绑定任何目标，执行时会被跳过。把有绑定的阶段按顺序画出来，每个阶段后面是

### 真正干活的插件目标：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

**process-resources**

resources:resources，复制 src/main/resources

**compile**

compiler:compile，编译主代码

**process-test-resources**

resources:testResources，复制测试资源

**test-compile**

compiler:testCompile，编译测试代码

**test**

surefire:test，运行单元测试

**package**

jar:jar，打包成 jar

**install**

install:install，安装到本地仓库

**deploy**

deploy:deploy，发布到远程仓库

现在回头看日志中的 `--- compiler:3.15.0:testCompile (default-testCompile) @ minimall-demo ---` 就完 全清楚了：插件前缀 `compiler` （即 maven-compiler-plugin）、版本 3.15.0、目标 `testCompile` 、执行 id `default-testCompile` （默认绑定的执行 id 都叫 `default-`目标名 ）、模块 `minimall-demo` 。你也可以在 POM 中添加自己的执行（execution），把某个目标绑定到某个阶段，18.16 节的迷你项目就把 shade 插件 的 `shade` 目标绑定到了 package 阶段。

也可以**直接执行某个目标**，格式是 插件前缀:目标 ，例如 `mvn dependency:tree` 、 `mvn help:effective-` `pom` 。直接执行目标不会触发生命周期的其他阶段，所以 `mvn dependency:tree` 不会编译代码。插件前缀默认 在 `org.apache.maven.plugins` 和 `org.codehaus.mojo` 两个插件组以及当前 POM 声明的插件中查找；找不到 时可以写完整形式 `groupId:artifactId:version:goal` ，例如上一节的 `org.apache.maven.plugins:maven-` `enforcer-plugin:3.5.0:enforce` 。少数目标需要先完成一部分生命周期，例如 `dependency:analyze` 要先编译 代码，日志中会出现 `>>> dependency:3.7.0:analyze (default-cli) > test-compile` ，表示 Maven 先“分 叉”执行到 test-compile，再回来执行这个目标。

**开发者思维** **为什么 package 之前一定要先跑测试？** 生命周期的顺序表达了一个工程承诺：**只有通过了测试的代码，才配被打包、安装和发布**。如果打包可 以跳过测试，“仓库里的每个 jar 都通过了测试”这个前提就不成立，所有依赖它的项目都要承担风 险。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### 所以不应该习惯性地使用 -DskipTests （18.9.2 节）。真正的问题是测试太慢或不稳定时，应该优化测 试本身：把慢的集成测试交给 failsafe 插件在 verify 阶段运行（18.10 节），把不稳定的测试修好，而 不是拆掉整个安全网。

### 18.9 常用命令与参数 MUST KNOW

## 18.9.1 五个核心命令 MUST KNOW

### mvn clean ：删除整个 target 目录。真实输出的核心部分只有一行（路径已改写）：

\[INFO\] --- clean:3.2.0:clean (default-clean) @ minimall-demo --- \[INFO\] Deleting C:\\dev\\minimall-demo\\target

### mvn compile ：执行到 compile 阶段，即复制主资源并编译主代码（输出见 18.4.1 节）。

### mvn test ：执行到 test 阶段，运行测试。真实输出的关键部分：

\[INFO\] --- surefire:3.5.4:test (default-test) @ minimall-demo --- \[INFO\] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider \[INFO\] 

\[INFO\] ------------------------------------------------------- \[INFO\] T E S T S

\[INFO\] ------------------------------------------------------- \[INFO\] Running com.example.minimall.common.OrderNoGeneratorTest

\[INFO\] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.081 s -- in ... \[INFO\] 

\[INFO\] Results: \[INFO\] 

\[INFO\] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0

### surefire 自动检测到 JUnit 5（JUnit Platform），运行了 2 个测试，详细报告保存在 target/surefire- reports 中。

### mvn package ：在 test 之后多了一步 --- jar:3.5.0:jar (default-jar) @ minimall-demo --- ，日志显示 Building jar: C:\\dev\\minimall-demo\\target\\minimall-demo-1.0.0-SNAPSHOT.jar 。测试失败时，构建会停 在 test 阶段，不生成 jar。笔者故意把订单号的随机部分改成了 5 位，真实输出如下（节选）：

\[ERROR\] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.103 s \<\<\< FAILURE! \[ERROR\] com.example.minimall.common.OrderNoGeneratorTest.orderNoHas23Digits

 -- Time elapsed: 0.048 s \<\<\< FAILURE! org.opentest4j.AssertionFailedError: expected: \<23\> but was: \<22\>

at com.example.minimall.common.OrderNoGeneratorTest.orderNoHas23Digits( OrderNoGeneratorTest.java:17)

... \[INFO\] BUILD FAILURE

\[ERROR\] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.5.4:test (default-test) on project minimall-demo: There are test failures.

### 测试拦住了一个会生成 22 位订单号的 bug，这正是“package 之前先 test”的价值。

### mvn install ：执行到 install 阶段，把产物和 POM 复制到本地仓库，供本机的其他项目使用（路径已改 写）：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

\[INFO\] --- install:3.1.4:install (default-install) @ minimall-demo --- \[INFO\] Installing C:\\dev\\minimall-demo\\pom.xml to C:\\Users\\you\\.m2\\repository\\com\\example\\ minimall-demo\\1.0.0-SNAPSHOT\\minimall-demo-1.0.0-SNAPSHOT.pom

\[INFO\] Installing C:\\dev\\minimall-demo\\target\\minimall-demo-1.0.0-SNAPSHOT.jar to C:\\Users\\ you\\.m2\\repository\\com\\example\\minimall-demo\\1.0.0-SNAPSHOT\\minimall-demo-1.0.0-SNAPSHOT.jar

### 安装后，本地仓库的 com/example/minimall-demo/1.0.0-SNAPSHOT/ 目录中有 jar、pom、 maven-metadata- local.xml 和 \_remote.repositories 四个文件。

### mvn deploy ：在 install 之后把产物上传到 distributionManagement 配置的远程仓库（18.5.2 节）。install 与 deploy 是面试常问的一对：

| **对比** | **install** | **deploy** |
| --- | --- | --- |
| 目的地 | 本机的本地仓库 ~/.m2/repository | 远程仓库（通常是公司私服） |
| 谁能使用 | 只有本机的其他项目 | 所有能访问私服的人和 CI |
| 需要的配置 | 无 | distributionManagement 与 servers 账号 |
| 典型场景 | 本机多个项目联调 | 发布公共模块、版本发布 |

### 什么时候需要先 clean ？ 编译插件能做增量编译，大多数时候不 clean 也没问题，但产物中可能残留过期文

件。笔者的实验：给项目加一个类 LegacyCoupon 和一个配置文件 legacy-coupon.properties ，打包一次， 再删除这两个源文件、不 clean 重新打包。编译插件检测到源文件被删除（日志为 Recompiling the module because of added or removed source files. ），清理了 LegacyCoupon.class ；资源插件却不会删除已不存 在的资源， legacy-coupon.properties 仍在新 jar 中，执行 mvn clean package 后才消失。第 7 章还提到过 公共库中编译期常量改值、依赖它的类不重新编译就继续用旧值的问题。所以**正式打包发布前，以及遇到“改** **了却不生效”的怪现象时，一律使用 mvn clean package 或 mvn clean install** 。

### 18.9.2 常用参数 MUST KNOW

| **参数** | **作用** | **典型场景** |
| --- | --- | --- |
| -DskipTests | 编译测试代码，但不运行测试 | 临时打包，慎用 |
| -Dmaven.test.skip=true | 连测试代码都不编译 | 测试代码暂时编译不过，更危险 |
| -Dtest=类名#方法名 | 只运行指定的测试 | 反复调试一个测试 |
| -U | 强制检查 SNAPSHOT 更新，忽略失败缓存 | 18.5 节的下载问题 |
| -o | 离线模式，只使用本地仓库 | 没有网络时 |
| -X 、 -e | 输出调试日志；输出完整的异常堆栈 | 排查构建问题 |
| -q | 安静模式，只输出错误 | 脚本中 |
| -B 、 -ntp | 批处理模式；不显示下载进度 | CI 日志 |
| -pl 、 -am 、 -amd | 只构建指定模块及其上下游 | 多模块项目（18.12 节） |
| -s 文件 | 使用指定的 settings 文件 | 临时切换配置 |
| -P 名称 | 激活 POM 中定义的 profile | 按环境切换构建配置 |
| -T 1C | 每个 CPU 核心一个线程，并行构建 | 大型多模块项目 |

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

几个参数的真实效果：

- `-DskipTests` 照常编译测试代码（日志中有 `Compiling 1 source file ... to target\test-classes` ）， 在 test 阶段输出 `Tests are skipped.` ； `-Dmaven.test.skip=true` 则在 testCompile 阶段输出 `Not` `compiling test sources` 。笔者用上面那个“订单号只有 22 位”的有 bug 的版本分别执行两条命令，**都** **打包成功了**，这正是跳过测试的危险之处。
- `-Dtest='OrderNoGeneratorTest#orderNoStartsWithUtcTime'` 只运行了 1 个测试；加引号是为了防止 # 等字符被 Shell 解释。
- `-o` 离线模式下，需要的构件从未下载过就会立即失败。笔者离线执行 `help:effective-pom` 时遇到了： `Cannot access central (https://repo.maven.apache.org/maven2) in offline mode and the artifactorg.apache.maven.plugins:maven-help-plugin:jar:3.5.1 has not been downloaded from it before.`
- `-B` 与 `-ntp` 让日志更干净：本章第一次构建的日志中夹杂着大量下载进度信息，加上 `-ntp` 后就只剩必 要的内容，所以 CI 中常写成 `mvn -B -ntp verify` 。

**警告** **不要用“跳过测试”来修复失败的构建** 测试失败说明代码或测试至少有一处有问题。用 `-DskipTests` 绕过去，问题只是被推迟到了线上； - `Dmaven.test.skip=true` 更糟，连测试代码能否编译都不检查。合理的场景只有两种：本地临时打包以验 证与测试无关的事情，例如检查 jar 的结构；同一次提交的测试已经在前一步完整跑过、后一步只负责 打包，例如第 53 章的流水线先由 build 任务执行 `mvn -B verify` ，之后构建 Docker 镜像（第 51 章） 时才跳过测试。CI 中**绝不应该**用这两个参数让一个从未通过测试的提交被打包、发布（第 53 章）。测 试写错了就修正测试，测试依赖的外部服务不可用，就按第 49 章的方法隔离外部依赖。

### 18.10 插件：compiler、surefire 与 spring-boot-maven-plugin

**MUST KNOW**

### 18.10.1 插件的版本与配置 MUST KNOW

插件本身也是 Maven 构件，有坐标，也从仓库下载。POM 中没写插件版本时，Maven 使用内置的默认版 本，笔者使用的 Maven 3.9.16 默认的是 compiler 3.15.0、surefire 3.5.4、jar 3.5.0，前面的日志中都能看 到。问题在于，**默认版本会随 Maven 版本变化**，同一个项目换一个版本的 Maven 构建，用到的插件版本就 可能不同，所以正式项目应当显式锁定插件版本。

下面给 `minimall-demo` 补上 `build` 配置：开启资源过滤，锁定三个插件的版本，并配置编译参数和 jar 的主 类：

`minimall-demo/pom.xml`**（**` build  `**部分）** **XML** `<build>`

```
  <resources>    <resource>
```

 `<directory>src/main/resources</directory>` `<filtering>true</filtering>` ` <!--  `_替换资源文件中的_`  ${...}  `_占位符_`  --> `

```
    </resource>  </resources>
  <plugins>    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
```

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

 \<artifactId\>maven-compiler-plugin\</artifactId\> \<version\>3.14.1\</version\>

 \<configuration\> \<release\>21\</release\>

 \<parameters\>true\</parameters\> _\<!-- 在 .class 中保留方法参数名 --\>_ \</configuration\>

 \</plugin\> \<plugin\>

 \<groupId\>org.apache.maven.plugins\</groupId\> \<artifactId\>maven-surefire-plugin\</artifactId\>

 \<version\>3.5.6\</version\> \</plugin\>

 \<plugin\> \<groupId\>org.apache.maven.plugins\</groupId\>

 \<artifactId\>maven-jar-plugin\</artifactId\> \<version\>3.4.2\</version\>

 \<configuration\> \<archive\>

 \<manifest\> \<mainClass\>com.example.minimall.App\</mainClass\>

 \</manifest\> \</archive\>

 \</configuration\> \</plugin\>

 \</plugins\> \</build\>

### 逐段说明：

- **资源过滤（filtering）**：资源插件复制文件时，把其中的 ${project.version} 等占位符替换成实际的 值。重新打包后， app.properties 的第二行变成了 app.version=1.0.0-SNAPSHOT ，程序也打印出 MiniMall Demo 1.0.0-SNAPSHOT 。这是“让应用知道自己是哪个版本”的常用手段。
- **configuration** ：插件的参数写在这里。 release 与 18.4.4 节的 maven.compiler.release 属性是同一个

### 参数，任选一种写法。

- 笔者先故意没给 jar 插件写版本，Maven 立即发出警告（节选）：

\[WARNING\] Some problems were encountered while building the effective model for com.example:minimall-demo:jar:1.0.0-SNAPSHOT

\[WARNING\] 'build.plugins.plugin.version' for org.apache.maven.plugins:maven-jar-plugin is missing. @ line 62, column 15

\[WARNING\] It is highly recommended to fix these problems because they threaten the stability of your build.

### 补上版本后警告消失。 plugins 表示“本项目使用并配置这些插件”，而 pluginManagement 只是“统一规定

### 插件的版本和配置，谁用到谁生效”，两者的关系与 dependencies 和 dependencyManagement 完全一样。

### 最佳实践 锁定插件版本，并放在父 POM 中统一管理

1. 每个插件都写明版本，保证“今天的构建结果和半年后一样”，即**可重现构建（Reproducible** **Build）**。
2. 多个模块共用的插件版本写进父 POM 的 pluginManagement ；Spring Boot 项目由 spring-boot-

### starter-parent 代劳（18.11.4 节）。

3. 一次只升级一个插件，升级后对比构建日志和产物。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### 18.10.2 maven-compiler-plugin：用哪个版本编译 MUST KNOW

编译插件负责 compile 和 testCompile 两个目标。前面的配置让日志变成了 `Compiling 2 source files` `with javac [debug parameters release 21] to target\classes` ，其中：

- `release 21` ：对照 Java 21 的 API 检查，并生成 Java 21 的类文件（版本号 65）。
- `parameters` ：相当于 `javac -parameters` ，把方法参数名保存进类文件，否则通过反射得到的参数名是 `arg0` 、 `arg1` 。Spring Framework 6.1 起依靠它获取参数名，Spring MVC 绑定请求参数时会用到（第 31 章），Spring Boot 的父 POM 默认打开了它。
- 编码来自 `project.build.sourceEncoding` 。使用 Lombok、MapStruct 这类**注解处理器（Annotation** **Processor）**时，也在这个插件中配置 `annotationProcessorPaths` （第 30 章）。其他 javac 参数写在 `configuration` 的 `compilerArgs` 中，例如第 11 章建议开启的 `-Xlint:finally` 写成 `<compilerArgs>` `<arg>-Xlint:finally</arg></compilerArgs>` ，笔者实测， `finally` 中有 `return` 时构建日志会出现 `finally clause cannot complete normally` 警告。

编译插件最常见的报错，是项目要求的 Java 版本比 Maven 正在使用的 JDK 更新。

**调试训练** **无效的目标发行版 / 不支持发行版本（JDK 版本不匹配）** **现象（Symptom）**：同学的 IDEA 中项目运行正常，但在命令行或 CI 中执行 `mvn package` 时，编译阶 段立即失败。

**错误信息（Error Message）**：笔者电脑上只有 JDK 21，于是把项目要求的版本临时改为 25，来模拟 “项目要求 21、Maven 却用 JDK 17 编译”的情形。根据 POM 写法的不同，会出现两种措辞（简体 中文环境的真实输出，长行已折行）：

使用`  <maven.compiler.release>25</maven.compiler.release> `： `[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile` `     (default-compile) on project minimall-demo: Fatal error compiling:  `错误: 不支持发行版本`  25 `

使用`  <maven.compiler.source>25  `与`  <maven.compiler.target>25 `： ` [ERROR] ... Fatal error compiling:  `错误: 无效的目标发行版：`25`

对应的英文原文分别是 `error: release version 25 not supported` 和 `error: invalid target` `release: 25` 。在真实的 JDK 17 上编译要求 Java 21 的项目，数字就是 21；不同版本 JDK 的中文措辞 和标点可能略有差异，例如“无效的目标发行版: 21”。

**可能原因（Possible Causes）**：1. `JAVA_HOME` 指向旧版 JDK；2. IDEA 中 Maven Runner 使用的 JRE 是旧版本；3. CI 的镜像或 `setup-java` 配置的 JDK 太旧；4. 项目刚升级了 `java.version` ，团队环境没 有跟上。

**排查过程（Investigation）**：1. 执行 `mvn -v` ， `Java version` 一行就是 Maven 实际使用的 JDK。2. 执行 `echo $JAVA_HOME` （PowerShell 为 `$env:JAVA_HOME` ）对照。3. 在有效 POM 中查找 `maven.compiler.release` 、 `java.version` ，确认项目要求的版本。4. 只在 IDEA 中出错时，检查 Maven 的 Runner → JRE 设置。

**根本原因（Root Cause）**： `javac` 只能生成“不高于自己版本”的类文件，JDK 17 的编译器不认识 21。

**修复（Fix）**：让 Maven 使用正确的 JDK，而不是降低项目要求：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理 **Shell**

`export JAVA_HOME="/c/Program Files/Eclipse Adoptium/jdk-21.0.12.101-hotspot"` ` # Git Bash  `_示例_ ` mvn -v           `_# 确认_`  Java version  `_已是_`  21 `

```
mvn clean package
```

**预防（Prevention）**：在 README 中写明 JDK 版本要求；用练习 18-12 的 enforcer 规则 `requireJavaVersion` 让版本不符时给出清晰提示；CI 中明确指定 JDK 版本（第 53 章）。

### 18.10.3 maven-surefire-plugin：运行测试 MUST KNOW

surefire 插件的 `test` 目标绑定在 test 阶段，负责运行单元测试。需要知道四点：

- **它只运行符合命名规则的测试类**，默认规则是类名匹配 `Test*` 、 `*Test` 、 `*Tests` 或 `*TestCase` 。笔者在 测试目录中加了一个名为 `OrderNoGeneratorChecks` 的类，其中的测试直接调用 `fail` ：它被编译了（日志 显示编译了 2 个测试源文件），surefire 却没有运行它，构建照样成功。这种“看起来存在、其实从不执 行”的测试非常隐蔽，所以测试类一律以 `Test` 结尾（第 48 章）。
- **它自动识别测试框架**。日志中的 `Using auto detected provider ... JUnitPlatformProvider` 表示检测到 了 JUnit 5。
- **报告位于** `target/surefire-reports` ，每个测试类对应一个 `.txt` 和一个 `.xml` ，CI 系统通常读取 XML 报告。
- **集成测试交给 maven-failsafe-plugin**。以 `IT` 结尾的测试类（如 `OrderServiceIT` ）由它在 integration-test 和 verify 阶段运行：集成测试失败时，仍会先执行 post-integration-test 清理环境， 再在 verify 阶段让构建失败。第 49 章使用 Testcontainers 时会用到它。

### 18.10.4 maven-jar-plugin 与“可执行 jar” MUST KNOW

`mvn package` 默认生成的是**普通 jar（thin jar）**：只有你自己的 `.class` 和资源，没有依赖，清单中也没有 主类。直接 `java -jar` 运行，笔者得到的真实输出是：

```
no main manifest attribute, in target/minimall-demo-1.0.0-SNAPSHOT.jar
```

简体中文环境下显示为 `target/minimall-demo-1.0.0-SNAPSHOT.jar`中没有主清单属性 。**清单文件** **（Manifest）** 是 jar 中的 `META-INF/MANIFEST.MF` ， `java -jar` 从它的 `Main-Class` 得知从哪个类启动。配置 了上面的 `mainClass` 后，清单中多了 `Main-Class: com.example.minimall.App` ，程序能启动了，却在用到 Jackson 时失败：

```
MiniMall Demo 1.0.0-SNAPSHOT
Exception in thread "main" java.lang.NoClassDefFoundError:
    com/fasterxml/jackson/databind/ObjectMapperat com.example.minimall.App.main(App.java:25)
```

普通 jar 里没有 Jackson。要让一个 jar 带着依赖运行，有三种做法：

1. **清单 Class-Path + 复制依赖**：在清单中写明依赖 jar 的相对路径，再把依赖复制到 jar 旁边的 `lib` 目录 （练习 18-10）。
2. **Uber jar**：用 maven-shade-plugin 把所有依赖的 `.class` 解压后与你的代码合并进同一个 jar（18.16 节迷你项目）。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

3. **Spring Boot 的可执行 jar**：用 spring-boot-maven-plugin 把依赖 jar **原样嵌套**在一个 jar 中。

### 18.10.5 spring-boot-maven-plugin：打包可执行的 fat jar MUST KNOW

Spring Boot 项目的 `pom.xml` 中一定有 spring-boot-maven-plugin。它的 `repackage` 目标绑定在

package 阶段，在 jar 插件生成普通 jar **之后**执行，把它重新打包成可以直接 `java -jar` 运行的 **fat jar**：

**普通 jar** repackage **可执行 jar** java -jar **应用启动**

jar:jar 生成，只含自己的代码 代码与依赖都在 BOOT-INF 中 启动器调用你的 main

重新打包之后，原来的普通 jar 被改名为 `xxx.jar.original` 保留下来。fat jar 的内部结构如下：

| **位置** | **内容** |
| --- | --- |
| `BOOT-INF/classes/` | 你的 `.class` 与 `application.properties` 等资源 |
| `BOOT-INF/lib/` | compile、runtime（以及 provided）范围的依赖 jar，原样嵌套 |
| `org/springframework/boot/loader/` | Spring Boot 的启动器（Loader）代码 |
| `META-INF/MANIFEST.MF` | `Main-Class` 为启动器， `Start-Class` 为你的主类 |

开发时也可以不打包，直接用 `mvn spring-boot:run` 启动应用。18.14 节会对一个真实的 Spring Boot

3.5.16 项目打包，查看它的清单和依赖列表。

**深入原理** **java -jar 为什么能运行“jar 中的 jar”？**

Java 标准的类加载器只能从目录或普通 jar 中加载类，读不了“嵌套在 jar 中的 jar”。所以 Spring

Boot 把清单的 `Main-Class` 设为自己的启动器 `org.springframework.boot.loader.launch.JarLauncher` （3.2 起位于 `launch` 包中）。 `java -jar` 首先启动的是这个启动器：它创建一个能读取 `BOOT-INF/lib` 中嵌套 jar 的类加载器，把 `BOOT-INF/classes` 和所有嵌套 jar 加入类路径，再通过反射（第 14 章）调 用 `Start-Class` 的 `main` 方法。

第 51 章制作 Docker 镜像时，还可以利用 Spring Boot 的分层（layers）功能，把“很少变化的依 赖”和“经常变化的代码”分开，借助镜像缓存加速构建，fat jar 中的 `BOOT-INF/layers.idx` 就是为此 准备的。

### 18.11 dependencyManagement、BOM 与 parent MUST KNOW

### 18.11.1 dependencyManagement 与 dependencies 的区别 MUST KNOW

这两个元素名字相近，作用却完全不同：

| **对比** | **dependencies** | **dependencyManagement** |
| --- | --- | --- |
| 作用 | 真正引入依赖 | 只规定版本、范围、排除规则 |
| 在父 POM 中 | 所有子模块都会继承这些依赖 | 子模块不会自动获得任何依赖 |
| 使用方式 | 写完整坐标 | 使用方仍要声明依赖，但可以省略版本 |
| 对传递依赖 | 无直接影响 | 会改写传递依赖的版本（18.7.4 节） |

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

还有一个容易忽略的细节：**直接依赖上显式写出的版本，优先于 dependencyManagement**。笔者在 18.7 节的订单模块中验证过： `dependencyManagement` 规定 commons-lang3 为 3.17.0，同时又直接声明了 `commons-lang3:3.4` ，最终生效的是 3.4，测试再次因 NoSuchMethodError 失败（练习 18-6）。

**开发者思维** **dependencyManagement 为什么不直接把依赖引进来？** 设想一个有十个子模块的项目：公共模块只需要 commons-lang3，Web 模块需要 Spring Web，定时 任务模块需要 Quartz。如果父 POM 用 `dependencies` 声明所有依赖，每个模块都会背上全部依赖，产 物臃肿，依赖关系也模糊不清。

`dependencyManagement` 把“用不用”和“用哪个版本”两个决定分开了：**版本由父 POM 统一决定，是** **否使用由每个模块自己决定**，就像公司的采购目录规定了“要买笔记本电脑就买某型号”，但不会给每 个员工都发一台。这种“集中管控标准、分散决定使用”的思路，在第 58 章的微服务依赖治理中同样 适用。

**常见错误** **在子模块里写死版本，绕过了父 POM 的统一管理** **错误做法**：父 POM 已经管理了 Jackson 的版本，某个子模块却从网上复制了一段带 `<version>2.15.0</version>` 的依赖声明。

**后果**：这个模块悄悄使用了旧版本；以后统一升级时它也不会跟着升级，很可能在运行时出现 18.7 节的 冲突。IDEA 会在这个版本号上提示“覆盖了父 POM 中管理的版本”，但很容易被忽略。 **正确做法**：子模块引用受管理的依赖时**不写版本**；确实需要特殊版本时，在父 POM 中修改并写注释说 明原因。

### 18.11.2 BOM 与 import 范围 MUST KNOW

**BOM（Bill of Materials，物料清单）** 是打包方式为 `pom` 、以 `dependencyManagement` 为主体的特殊构件， 它把一组需要配套使用的库的版本列在一起，例如 `jackson-bom` 、 `junit-bom` 、Spring Boot 的 `spring-` `boot-dependencies` 、Spring Cloud 的 `spring-cloud-dependencies` （第 58 章）。使用时在 `dependencyManagement` 中以 `import` 范围引入：

`pom.xml`**（片段）** **XML** `<dependencyManagement>`

```
  <dependencies>    <dependency>
      <groupId>com.fasterxml.jackson</groupId>      <artifactId>jackson-bom</artifactId>
```

 `<version>2.21.4</version>` `<type>pom</type>` ` <!-- BOM  `_是一个_`  pom  `_类型的构件_`  --> `

 `<scope>import</scope>` ` <!--  `_把它的_`  dependencyManagement  `_合并进来_`  --> ` `</dependency>`

```
  </dependencies>
</dependencyManagement>
<dependencies>  <dependency>
```

 `<groupId>com.fasterxml.jackson.core</groupId>` `<artifactId>jackson-databind</artifactId>` ` <!--  `_不写版本，由_`  BOM  `_决定_`  --> `

```
  </dependency></dependencies>
```

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

import 相当于把 BOM 中的 dependencyManagement 整段合并到当前 POM，而且只合并这一段：有的 BOM 还带有别的内容，例如 spring-boot-dependencies 还有定义各库版本号的 properties 和 build 中锁定插 件版本的 pluginManagement ， import 时都不会被带过来（18.11.4 节末尾会看到后果）。好处是**一个版本号** **控制一整组库**：升级 Jackson 时只改 BOM 的版本，databind、core、annotations 和各种扩展模块会一起 切换到互相配套的版本，18.1 节“三个 jar 版本不配套”的问题不复存在。多个 BOM 管理了同一个依赖 时，先声明的 BOM 优先，笔者用两个 BOM 对调顺序验证过，所以要把最重要的 BOM 写在前面。 Spring Boot 的 BOM 有多大？笔者统计了 spring-boot-dependencies-3.5.16.pom ：它的 dependencyManagement 中有 411 个条目，其中 43 个又是被 import 的 BOM，例如 jackson-bom 、 spring- framework-bom 、 testcontainers-bom 。全部展开后，18.14 节项目的有效 POM 中共有 1519 个受管理的依 赖条目，这就是 starter 几乎从不写版本号的原因。

## 18.11.3 parent：继承了什么 MUST KNOW

### 子 POM 通过 parent 元素继承父 POM：

**XML**

\<parent\> \<groupId\>com.example\</groupId\>

 \<artifactId\>minimall-parent\</artifactId\> \<version\>1.0.0-SNAPSHOT\</version\>

 \<relativePath\>../pom.xml\</relativePath\> _\<!-- 默认值就是 ../pom.xml，可省略 --\>_ \</parent\>

### Maven 先按 relativePath 在磁盘上找父 POM，找不到或坐标不匹配时再去仓库查找。来自仓库的父 POM

### （如 spring-boot-starter-parent ）惯例写成空的 \<relativePath/\> ，表示“直接从仓库获取”。

被继承的内容包括： groupId 和 version （子 POM 没写时）、 properties 、 dependencies 、 dependencyManagement 、 build 中的插件配置与 pluginManagement 、仓库与发布配置，以及 url 、 licenses 、 developers 、 scm 等项目信息。 artifactId 、 name 、 packaging 等不会被继承，所以父工程是 pom ，子模块不写时仍是默认的 jar 。

## 18.11.4 spring-boot-starter-parent 到底做了什么 MUST KNOW

### 几乎每个 Spring Boot 项目的 pom.xml 都以继承 spring-boot-starter-parent 开头。与其背结论，不如打 开本地仓库中的 spring-boot-starter-parent-3.5.16.pom 看一看，下面是其中 properties 和 resources 两部分（节选，两条注释为笔者所加）：

**spring-boot-starter-parent-3.5.16.pom（节选）** **XML**

\<parent\> \<groupId\>org.springframework.boot\</groupId\>

 \<artifactId\>spring-boot-dependencies\</artifactId\> \<version\>3.5.16\</version\>

\</parent\> \<artifactId\>spring-boot-starter-parent\</artifactId\>

\<packaging\>pom\</packaging\> \<properties\>

 \<java.version\>17\</java.version\> \<resource.delimiter\>@\</resource.delimiter\>

 \<maven.compiler.release\>${java.version}\</maven.compiler.release\> \<project.build.sourceEncoding\>UTF-8\</project.build.sourceEncoding\>

 \<project.reporting.outputEncoding\>UTF-8\</project.reporting.outputEncoding\>

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

 \<spring-boot.run.main-class\>${start-class}\</spring-boot.run.main-class\> \</properties\>

\<build\> \<resources\>

 \<resource\> \<directory\>${basedir}/src/main/resources\</directory\>

 \<filtering\>true\</filtering\> \<includes\>

 \<include\>\*\*/application\*.yml\</include\> \<include\>\*\*/application\*.yaml\</include\>

 \<include\>\*\*/application\*.properties\</include\> \</includes\>

 \</resource\> _\<!-- 第二个 resource：其余资源文件原样复制，不做过滤 --\>_

 \</resources\> _\<!-- 其后是 pluginManagement，见下表 --\>_

\</build\>

### 把整个文件读完，可以归纳出它做的六件事：

| **做了什么** | **具体配置** | **给你带来的效果** |
| --- | --- | --- |
| 版本管理 | 继承 spring-boot-dependencies （BOM） | starter 和常用库都不用写版本 |
| Java 版本 | java.version 默认 17，传给 maven.compiler.release | 你只需写 java.version 为 21 |
| 编码 | 源码与报告编码都设为 UTF-8 | 不再出现编码警告 |
| 资源过滤 | 只过滤 application\*.yml/yaml/properties ，分隔符改为 @ | 可以写 @project.version@ |
| 插件管理 | 锁定插件版本，配置 compiler 的 parameters 、jar 的主类、repackage 执行等 | 开箱即用的可执行 jar |
| 原生镜像 | native 、 nativeTest 两个 profile | 为 GraalVM 原生镜像做准备**ADVANCED** |

### 插件管理的效果在构建日志中一目了然。同样执行 mvn package ，普通项目使用 Maven 3.9.16 的默认插件版

### 本，继承了 starter-parent 的项目则使用父 POM 锁定的版本（均为笔者构建日志中的真实版本号）：

| **插件** | **普通项目（Maven 默认）** | **Spring Boot 项目（父 POM 锁定）** |
| --- | ---: | ---: |
| resources | 3.4.0 | 3.3.1 |
| compiler | 3.15.0 | 3.14.1 |
| surefire | 3.5.4 | 3.5.6 |
| jar | 3.5.0 | 3.4.2 |
| dependency | 3.7.0 | 3.8.1 |

### “锁定的版本反而更旧”并不奇怪：Spring Boot 锁定的是经过它测试验证的版本，可重现比追新更重要。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

**深入原理** **为什么 Spring Boot 把过滤分隔符改成了 @？** Maven 默认的过滤占位符是 `${...}` ，而 Spring Boot 的配置文件自己也用 `${...}` 引用其他配置或环 境变量，例如 `password: ${DB_PASSWORD:minimall123}` （第 30 章）。如果沿用默认规则，构建时 Maven 就会试图替换这些本该在运行时由 Spring 解析的占位符。所以 starter-parent 把分隔符改成了 @ （ `resource.delimiter` 与 `useDefaultDelimiters=false` ），在 `application.yml` 中写 `version:` `@project.version@` ， `${...}` 则原样留给 Spring。

它还只过滤 `application*` 开头的配置文件：过滤是按文本替换的，对字体、图片、证书这类二进制文 件过滤会损坏文件，所以其余资源一律原样复制。

**覆盖受管理的版本**：因安全补丁等原因需要单独升级某个库时，在自己的 POM 中重新定义 BOM 使用的版本 属性即可。属性名可以在 `spring-boot-dependencies` 的 POM 中查到，例如 MySQL 驱动是 `mysql.version` （3.5.16 中为 9.7.0），Jackson 整组由 `jackson-bom.version` 控制。覆盖后要用 `dependency:tree` 确认并 完整运行测试，因为你改动的是 Spring Boot 验证过的组合。

**公司已经有自己的父 POM 怎么办？** 一个 POM 只能有一个 `parent` ，这时可以在 `dependencyManagement` 中 以 `import` 方式引入 `spring-boot-dependencies` ，获得同样的版本管理：

**XML**

```
<dependencyManagement>  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>      <version>3.5.16</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>  </dependencies>
</dependencyManagement>
```

代价是 starter-parent 的其余几件事都要自己做：插件版本、编码、资源过滤，以及 spring-boot-maven- plugin 的 `repackage` 执行。笔者按这种方式建了一个对照项目，必须在插件上写明版本、添加一个包含 `repackage` 目标的 `execution` ，才得到可执行 jar，而且日志显示它又变回了 Maven 的默认插件版本 （compiler 3.15.0 等）。上面“覆盖受管理的版本”的办法在这里也不再生效，因为 BOM 的 `properties` 不会被导入：笔者在这种项目中把 `mysql.version` 设为 9.6.0，有效 POM 中的驱动仍是 9.7.0。需要单独升 级某个库时，要在自己的 `dependencyManagement` 中直接写出这个依赖和版本，它优先于 BOM 导入的条目。

### 18.12 多模块项目：聚合与继承 SHOULD KNOW

### 18.12.1 为什么要拆分模块 SHOULD KNOW

订单号生成器这类公共代码，不只后台应用要用，未来的定时任务、管理端应用也要用。拆成独立模块有三个 好处：**复用**，多个应用依赖同一个公共模块，而不是复制代码；**边界清晰**， `minimall-app` 可以依赖 `minimall-common` ，反过来却不行，Maven 不允许模块之间循环依赖，这逼着你理清依赖方向；**统一构建**， 一条命令按正确的顺序构建全部模块。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### 开发者思维 什么时候不应该拆分多模块？

### 模块是有成本的：更多的 POM、更长的构建时间、更多“这段代码该放哪个模块”的讨论。刚起步、只

### 有一个应用的项目，单模块加上清晰的包结构（第 32 章）往往就足够了。

### 判断时问两个问题：这部分代码是否真的被两个以上的应用（或独立部署单元）使用？是否需要强制禁 止某种依赖方向？答案都是否定的，就先不要拆。尤其要警惕“按层拆模块”（controller、service、 mapper 各一个模块）：改一个功能要同时改三个模块，麻烦常常多于好处。

## 18.12.2 父工程与子模块 SHOULD KNOW

### 一个最小的多模块结构如下：

minimall-parent/ ├── pom.xml 父 POM：packaging 为 pom，负责聚合与统一管理 ├── minimall-common/

│ ├── pom.xml │ └── src/ OrderNoGenerator 及其测试

└── minimall-app/ ├── pom.xml 依赖 minimall-common

 └── src/ App 主类：打印一个新订单号

### 父 POM 如下（笔者构建通过的版本）：

**minimall-parent/pom.xml** **XML**

\<?xml version="1.0" encoding="UTF-8"?\> \<project xmlns="http://maven.apache.org/POM/4.0.0"

 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd"\> \<modelVersion\>4.0.0\</modelVersion\>

 \<groupId\>com.example\</groupId\> \<artifactId\>minimall-parent\</artifactId\>

 \<version\>1.0.0-SNAPSHOT\</version\> \<packaging\>pom\</packaging\> _\<!-- 父工程只有 POM，不产出 jar --\>_

 _\<!-- 聚合：一条命令构建哪些模块 --\>_ \<modules\>

 \<module\>minimall-common\</module\> \<module\>minimall-app\</module\>

 \</modules\>

 _\<!-- 以下内容都会被子模块继承 --\>_ \<properties\>

 \<maven.compiler.release\>21\</maven.compiler.release\> \<project.build.sourceEncoding\>UTF-8\</project.build.sourceEncoding\> \<junit.version\>5.12.2\</junit.version\>

 \</properties\>

 \<dependencyManagement\> \<dependencies\>

 \<dependency\> \<groupId\>com.example\</groupId\>

 \<artifactId\>minimall-common\</artifactId\> \<version\>${project.version}\</version\>

 \</dependency\>

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

 \<dependency\> _\<!-- 导入 JUnit 的 BOM --\>_ \<groupId\>org.junit\</groupId\>

 \<artifactId\>junit-bom\</artifactId\> \<version\>${junit.version}\</version\>

 \<type\>pom\</type\> \<scope\>import\</scope\>

 \</dependency\> \</dependencies\>

 \</dependencyManagement\>

 \<dependencies\> _\<!-- 每个子模块都需要的测试依赖 --\>_ \<dependency\>

 \<groupId\>org.junit.jupiter\</groupId\> \<artifactId\>junit-jupiter\</artifactId\>

 \<scope\>test\</scope\> \</dependency\>

 \</dependencies\> \</project\>

### 两个子 POM 都很短， minimall-common 的 POM 中除了 parent 只有一行 \<artifactId\>minimall-

### common\</artifactId\> ； minimall-app 的 POM 则多声明了一个依赖：

**minimall-app/pom.xml（parent 之后的部分）** **XML**

\<artifactId\>minimall-app\</artifactId\>

\<dependencies\> \<dependency\> _\<!-- 依赖兄弟模块：版本由父 POM 管理 --\>_ \<groupId\>com.example\</groupId\>

 \<artifactId\>minimall-common\</artifactId\> \</dependency\>

\</dependencies\>

### 要点有三：子模块不写 groupId 和 version ，全部继承自父 POM，保证版本一致；兄弟模块的版本在父

### POM 中用 ${project.version} 管理，发布新版本时只改一处； junit-jupiter 写在父 POM 的 dependencies 中，每个子模块都自动拥有它，而版本来自导入的 junit-bom ，18.11 节的两个机制在这里协 同工作。

## 18.12.3 聚合与继承 SHOULD KNOW

### 多模块项目中同时存在两种关系，初学者常把它们混为一谈：

| **对比** | **聚合（Aggregation）** | **继承（Inheritance）** |
| --- | --- | --- |
| 写在哪里 | 父 POM 的 modules | 子 POM 的 parent |
| 方向 | 父知道有哪些子模块 | 子知道自己的父是谁 |
| 解决的问题 | 一条命令一起构建哪些模块 | 从哪里继承配置 |

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### minimall-parent packaging = pom

| modules 聚合 | parent 继承 |
| --- | --- |
| minimall-app |  |
| modules 聚合 jar | parent 继承 |

### jar

### dependency 依赖

### minimall-common jar

### 两种关系可以单独存在：只有 modules 、不被继承的 POM 是纯粹的“聚合工程”；只被继承、不聚合模块

### 的 POM 是纯粹的“父工程”， spring-boot-starter-parent 就是后者。实践中最常见的，是同一个父 POM 同时承担两个角色。

## 18.12.4 Reactor：构建顺序与 -pl、-am SHOULD KNOW

### 在父工程目录执行 mvn clean install ，Maven 的 Reactor（反应堆） 收集所有模块、按依赖关系排序后依

### 次构建，真实输出如下（节选）：

\[INFO\] Reactor Build Order: \[INFO\] 

\[INFO\] minimall-parent \[pom\] \[INFO\] minimall-common \[jar\]

\[INFO\] minimall-app \[jar\] ...

\[INFO\] Reactor Summary for minimall-parent 1.0.0-SNAPSHOT: \[INFO\] 

\[INFO\] minimall-parent .................................... SUCCESS \[ 0.553 s\] \[INFO\] minimall-common .................................... SUCCESS \[ 4.919 s\]

\[INFO\] minimall-app ....................................... SUCCESS \[ 0.302 s\] \[INFO\] BUILD SUCCESS

### 构建顺序由依赖关系决定，而不是 modules 中的书写顺序。笔者把两个模块的顺序对调后重新执行， Reactor 的顺序依然是 parent → common → app。在同一次 Reactor 构建中，app 直接使用 common 刚 编译出来的结果，不需要先安装到本地仓库。

### 只构建部分模块时，用 -pl （指定模块）配合 -am （also make，同时构建它依赖的模块）或 -amd （also make dependents，同时构建依赖它的模块）。下面是根据两次真实构建的 Reactor Build Order 整理的对 照（左右两列分别对应两条命令）：

mvn -pl minimall-app -am package mvn -pl minimall-common -amd package minimall-parent \[pom\] minimall-common \[jar\]

minimall-common \[jar\] minimall-app \[jar\] minimall-app \[jar\]

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### 改了公共模块、想确认下游没被改坏，用 -amd ；只打包某个应用、又要保证它依赖的模块是最新的，用 - am 。多模块构建中途失败时，可以用 -rf :模块名 （resume from）从失败的模块继续。

### 常见错误 进入子模块目录单独构建，找不到兄弟模块

### 错误做法：在一个刚克隆下来的多模块项目中，直接进入 minimall-app 目录执行 mvn compile 。

### 后果（笔者的真实输出，节选）：

\[ERROR\] Failed to execute goal on project minimall-app: Could not resolve dependencies for project com.example:minimall-app:jar:1.0.0-SNAPSHOT

\[ERROR\] dependency: com.example:minimall-common:jar:1.0.0-SNAPSHOT (compile) \[ERROR\] Could not find artifact com.example:minimall-common:jar:1.0.0-SNAPSHOT

### 单独构建 minimall-app 时，Reactor 中只有它自己，Maven 只能去仓库寻找 minimall-common ，而它 从未被安装过。

### 正确做法：在父工程目录执行 mvn -pl minimall-app -am compile ；或者先在父工程目录执行一次 mvn

### install ，再单独构建某个模块。后一种做法有隐患：本地仓库中的 common 可能已经过时，构建 app 时用的就不是最新代码。

### 18.13 Maven Wrapper 与 Gradle 简介 SHOULD KNOW

## 18.13.1 Maven Wrapper：把 Maven 版本也锁定在项目中 SHOULD KNOW

### 依赖版本和插件版本都锁定了，还剩一个变量：Maven 本身的版本。同事 A 用 3.6，同事 B 用 3.9，CI 镜像

### 里又是另一个版本，默认插件和默认行为都可能不同。Maven Wrapper（Maven 包装器） 让项目带着一 段脚本，第一次运行时自动下载指定版本的 Maven，此后所有人都通过它构建。

### 在项目根目录执行 mvn wrapper:wrapper -Dmaven=3.9.16 ，真实输出如下：

\[INFO\] --- wrapper:3.3.4:wrapper (default-cli) @ minimall-demo --- \[INFO\] Unpacked only-script type wrapper distribution

 org.apache.maven.wrapper:maven-wrapper-distribution:zip:only-script:3.3.4 \[INFO\] Configuring .mvn/wrapper/maven-wrapper.properties to use Maven 3.9.16 and

 download from https://repo.maven.apache.org/maven2

### 它生成了三个文件： mvnw （macOS/Linux 的脚本）、 mvnw.cmd （Windows 的脚本）和 .mvn/wrapper/maven-wrapper.properties ，后者的内容是（第三行在文件中是一行，为排版折行）：

wrapperVersion=3.3.4 distributionType=only-script

distributionUrl=https://repo.maven.apache.org/maven2/org/apache/maven/ apache-maven/3.9.16/apache-maven-3.9.16-bin.zip

之后用 ./mvnw 代替 mvn （Windows 上是 mvnw.cmd ，PowerShell 中写作 .\\mvnw.cmd clean package ）。 第一次执行时，脚本按 distributionUrl 下载 Maven 并解压到 ~/.m2/wrapper/dists ，以后直接使用。笔 者执行 ./mvnw -v 时用环境变量 MAVEN\_USER\_HOME 把下载位置指向了临时目录，以免影响本机，下面的输出 已改写回默认位置， Maven home 正是自动下载的 3.9.16：

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5) Maven home: C:\\Users\\you\\.m2\\wrapper\\dists\\apache-maven-3.9.16\\56ba1f9f

### 使用 Wrapper 的要点：

- **mvnw** **、** **mvnw.cmd 和 .mvn 目录都要提交到 Git**，第 17 章的 .gitignore 不能忽略它们。Spring Initializr 生成的项目自带这几个文件。
- 在 Windows 上提交的 mvnw 可能丢失可执行权限，Linux 上的 CI 会报 Permission denied ，执行 git

### update-index --chmod=+x mvnw 修正。

- 公司使用私服时，可以把 distributionUrl 改成私服上的地址。
- .mvn 中还可以放 maven.config （每次构建默认附加的参数，如 -ntp ）和 jvm.config （运行 Maven

### 的 JVM 参数，如 -Xmx1g ），18.3.2 节原型生成的项目就带着这两个空文件。

## 18.13.2 Gradle 简介与对比 SHOULD KNOW

**Gradle** 是另一个主流的 Java 构建工具，Android 官方使用它，Spring Boot 自身的源码也用它构建。它的 构建脚本用 Groovy 或 Kotlin 编写的 DSL（领域专用语言）而不是 XML。与 18.14 节同一个项目对应的 Gradle 脚本，按 Spring Initializr 生成的格式写出来如下（Gradle 不在本书的工具链中，这段脚本没有实际 执行； io.spring.dependency-management 插件的版本 1.1.7，笔者从 Spring Boot 3.5.16 Gradle 插件的 POM 中核对过）：

**build.gradle** **Groovy**

plugins { id 'java'

 id 'org.springframework.boot' version '3.5.16' id 'io.spring.dependency-management' version '1.1.7'

}

group = 'com.example' version = '0.0.1-SNAPSHOT'

java { toolchain {

 languageVersion = JavaLanguageVersion.of(21) }

}

repositories { mavenCentral()

}

dependencies { implementation 'org.springframework.boot:spring-boot-starter-web'

 implementation 'org.springframework.boot:spring-boot-starter-validation' implementation 'org.mybatis.spring.boot:mybatis-spring-boot-starter:3.0.5'

 runtimeOnly 'com.mysql:mysql-connector-j' testImplementation 'org.springframework.boot:spring-boot-starter-test'

 testImplementation 'org.mybatis.spring.boot:mybatis-spring-boot-starter-test:3.0.5' testRuntimeOnly 'org.junit.platform:junit-platform-launcher'

}

tasks.named('test') { useJUnitPlatform()

}

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

概念几乎一一对应： `implementation` 相当于 compile， `runtimeOnly` 相当于 runtime， `compileOnly` 相当于 provided， `testImplementation` 相当于 test； `./gradlew build` 大致相当于 `mvn package` 加检 查， `./gradlew bootRun` 相当于 `mvn spring-boot:run` ；产物在 `build/libs` 中； `gradlew` 就是 Gradle 版的 Wrapper；依赖同样来自 Maven 中央仓库。主要区别如下：

| **对比** | **Maven** | **Gradle** |
| --- | --- | --- |
| 配置方式 | XML，声明式，结构固定 | Groovy/Kotlin 脚本，灵活可编程 |
| 构建速度 | 每次按生命周期执行，较慢 | 增量构建、构建缓存、守护进程，通常更快 |
| 版本冲突默认策略 | 最短路径优先、先声明优先 | 默认选择冲突中的最高版本 |
| 学习曲线 | 平缓，项目之间差异小 | 较陡，脚本写法因项目而异 |
| 生态与普及度 | Java 后端企业项目中最普及 | Android 标配，大型项目越来越多 |

选择哪个，首先取决于团队已经在用哪个。本书统一使用 Maven：“约定加声明”让初学者更容易看懂项目 结构，它也是国内 Java 后端招聘中最常要求的构建工具。掌握了坐标、仓库、依赖范围、传递依赖、生命周 期这些核心概念，换到 Gradle 只是换一种写法。

**版本说明** **Maven 4** Maven 社区正在推进 Maven 4，它带来新的 POM 模型版本、多模块构建的改进，以及“发布出去的 POM 与构建用的 POM 分离”等变化，大部分 Maven 3 项目可以直接构建。写作本书时企业项目的主 流仍是 Maven 3.9.x，本书以 3.9.x 为准。社区还提供了 Maven Daemon（ `mvnd` ），用常驻后台进程 加快构建，思路与 Gradle 的守护进程类似。

### 18.14 逐行读懂一个真实的 Spring Boot pom.xml MUST KNOW

### 18.14.1 一份 Spring Initializr 风格的 pom.xml MUST KNOW

在 Spring Initializr 中选择 Maven、Java 21，Name 填 `MiniMall` ，勾选 Spring Web、Validation 和 MySQL Driver。Initializr 网站目前只提供 Spring Boot 4.x，生成后要按第 30 章 30.2.3 节的步骤修改 `pom.xml` ：parent 版本改为本书使用的 3.5.16，4.x 的 `spring-boot-starter-webmvc` 换回 `spring-boot-` `starter-web` ，按技术拆分的测试 starter 换成统一的 `spring-boot-starter-test` 。Initializr 中的 MyBatis Framework 只适用于 Spring Boot 4.0.x（选 4.1.x 时无法勾选），所以与 3.5 配套的 MyBatis starter 及其 测试 starter（3.0.5）是手动加入的。这里先专注于读懂改好之后的 `pom.xml` 。为了便于讲解，笔者加上了 ①–⑥ 六条注释，其余部分保持 Initializr 生成的结构，并已在本机构建通过：

`minimall/pom.xml` **XML** `<?xml version="1.0" encoding="UTF-8"?>`

```
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
```

 ` <!-- ①  `_父_`  POM `_：继承_`  Spring Boot  `_的版本管理与插件配置_`  --> ` `<parent>`

```
    <groupId>org.springframework.boot</groupId>
```

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

 \<artifactId\>spring-boot-starter-parent\</artifactId\> \<version\>3.5.16\</version\>

 \<relativePath/\> _\<!-- lookup parent from repository --\>_ \</parent\>

 _\<!-- ② 本项目的坐标与说明 --\>_ \<groupId\>com.example\</groupId\>

 \<artifactId\>minimall\</artifactId\> \<version\>0.0.1-SNAPSHOT\</version\> \<name\>MiniMall\</name\>

 \<description\>MiniMall 迷你商城后端\</description\>

 _\<!-- ③ 空元素：阻止继承父 POM 中 Spring 项目自己的信息 --\>_ \<url/\>

 \<licenses\> \<license/\>

 \</licenses\> \<developers\>

 \<developer/\> \</developers\>

 \<scm\> \<connection/\>

 \<developerConnection/\> \<tag/\>

 \<url/\> \</scm\>

 _\<!-- ④ 属性：Java 版本，以及不受 Spring Boot 管理的第三方 starter 版本 --\>_ \<properties\>

 \<java.version\>21\</java.version\> \<mybatis-spring-boot.version\>3.0.5\</mybatis-spring-boot.version\> \</properties\>

 _\<!-- ⑤ 依赖：Spring Boot 管理的 starter 都不写版本 --\>_ \<dependencies\>

 \<dependency\> \<groupId\>org.springframework.boot\</groupId\> \<artifactId\>spring-boot-starter-web\</artifactId\> \</dependency\>

 \<dependency\> \<groupId\>org.springframework.boot\</groupId\> \<artifactId\>spring-boot-starter-validation\</artifactId\> \</dependency\>

 \<dependency\> \<groupId\>org.mybatis.spring.boot\</groupId\> \<artifactId\>mybatis-spring-boot-starter\</artifactId\> \<version\>${mybatis-spring-boot.version}\</version\> \</dependency\>

 \<dependency\> \<groupId\>com.mysql\</groupId\> \<artifactId\>mysql-connector-j\</artifactId\> \<scope\>runtime\</scope\>

 \</dependency\> \<dependency\>

 \<groupId\>org.springframework.boot\</groupId\> \<artifactId\>spring-boot-starter-test\</artifactId\> \<scope\>test\</scope\>

 \</dependency\> \<dependency\>

 \<groupId\>org.mybatis.spring.boot\</groupId\> \<artifactId\>mybatis-spring-boot-starter-test\</artifactId\>

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

 \<version\>${mybatis-spring-boot.version}\</version\> \<scope\>test\</scope\>

 \</dependency\> \</dependencies\>

 _\<!-- ⑥ 构建：启用 spring-boot-maven-plugin，版本与 repackage 执行来自父 POM --\>_ \<build\>

 \<plugins\> \<plugin\>

 \<groupId\>org.springframework.boot\</groupId\> \<artifactId\>spring-boot-maven-plugin\</artifactId\>

 \</plugin\> \</plugins\>

 \</build\> \</project\>

### 项目中还有主类 com.example.minimall.MiniMallApplication （带 @SpringBootApplication 注解，第 30 章 讲解）和 Initializr 自动生成的测试类 MiniMallApplicationTests ，后者只有一个空的 contextLoads 测试方 法，作用是检查 Spring 容器能否成功启动。

## 18.14.2 逐段解读 MUST KNOW

### ① parent：18.11.4 节的六件事全部来自这里，空的 \<relativePath/\> 表示直接从仓库获取父 POM。整个 项目的 Spring Boot 版本只在这一行，升级时原则上只改这里，所有 starter 以及 Jackson、Tomcat、 JUnit 等上百个库都会一起换成新版本验证过的组合。

### ② 坐标：决定了产物名 minimall-0.0.1-SNAPSHOT.jar 。Initializr 的默认版本 0.0.1-SNAPSHOT 表示“还没 正式发布过”。

**③ 一组空元素**：最容易让人困惑的部分。父 POM 中写着 Spring 项目自己的许可证、开发者和源码地址，而 这些信息会被继承（18.11.3 节）。笔者删掉这组空元素后查看有效 POM，项目果然“继承”了 Spring 的 身份：许可证变成 Apache License 2.0，开发者变成 Spring （组织为 VMware, Inc. ）， scm 地址变成 https://github.com/spring-projects/spring-boot/minimall 。最后这个地址还暴露了一条继承规则：URL 类元素被继承时，末尾会自动追加子模块的 artifactId 。Initializr 用空元素覆盖它们，免得你的项目“冒 用”别人的信息。

**④ properties**： java.version 经父 POM 传给 maven.compiler.release ，编译使用 --release 21 。 MyBatis 的 starter 不由 Spring Boot 管理，必须自己写版本。笔者刻意把属性取名为 mybatis-spring- boot.version ：3.0.5 是 starter 的版本，它带进来的 MyBatis 本体是 3.5.19（见下面的依赖树），属性名写 清楚可以避免误会。

**⑤ dependencies**：这里出现了 Spring Boot 最重要的概念之一 **starter（启动器）**。starter 本身没有代 码，笔者打开 spring-boot-starter-web-3.5.16.jar ，里面只有清单、许可证等 4 个文件。它的价值全在 POM 中声明的那组依赖：“做 Web 开发需要的库我都替你选好了、版本也配好了”。 mvn dependency:tree 的真实输出中， spring-boot-starter-web 一支如下（节选）：

\[INFO\] +- org.springframework.boot:spring-boot-starter-web:jar:3.5.16:compile \[INFO\] \| +- org.springframework.boot:spring-boot-starter:jar:3.5.16:compile

\[INFO\] \| \| +- org.springframework.boot:spring-boot:jar:3.5.16:compile \[INFO\] \| \| +- org.springframework.boot:spring-boot-autoconfigure:jar:3.5.16:compile \[INFO\] \| \| +- org.springframework.boot:spring-boot-starter-logging:jar:3.5.16:compile \[INFO\] \| \| +- jakarta.annotation:jakarta.annotation-api:jar:2.1.1:compile

\[INFO\] \| \| \\- org.yaml:snakeyaml:jar:2.4:compile

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

\[INFO\] \| +- org.springframework.boot:spring-boot-starter-json:jar:3.5.16:compile \[INFO\] \| \| +- com.fasterxml.jackson.core:jackson-databind:jar:2.21.4:compile

\[INFO\] \| +- org.springframework.boot:spring-boot-starter-tomcat:jar:3.5.16:compile \[INFO\] \| \| +- org.apache.tomcat.embed:tomcat-embed-core:jar:10.1.55:compile

\[INFO\] \| +- org.springframework:spring-web:jar:6.2.19:compile \[INFO\] \| \\- org.springframework:spring-webmvc:jar:6.2.19:compile

一条 starter，带来了 Spring Boot 核心与自动配置、日志、YAML 解析、Jackson、内嵌 Tomcat 10.1.55 和 Spring MVC 6.2.19。其余几个依赖也一样：Validation 带来 Hibernate Validator 8.0.3；MyBatis starter 带来 spring-boot-starter-jdbc （其中有连接池 HikariCP 6.3.3）、MyBatis 3.5.19 和 mybatis- spring 3.0.5；测试 starter 带来 JUnit 5.12.2、Mockito 5.17.0、AssertJ 3.27.7 等。MySQL 驱动是 runtime 范围（18.6 节的理由），版本 9.7.0 来自 BOM 中的 mysql.version 。

### 还有一个只有读过 BOM 才会发现的细节：18.6 节单独引入 mysql-connector-j 时，依赖树中带着

### protobuf-java ；这里却没有。原因是 spring-boot-dependencies 在管理 mysql-connector-j 的版本时，顺 便写上了排除 protobuf-java 的 exclusions ，即 dependencyManagement 不仅能统一版本，还能统一排 除规则。

### ⑥ build：只写了插件的坐标，版本、 repackage 执行和主类的配置全部来自父 POM 的 pluginManagement 。执行 mvn package 的真实日志中（节选），可以看到父 POM 锁定的插件版本，以及最 后一步的重新打包：

\[INFO\] --- compiler:3.14.1:compile (default-compile) @ minimall --- \[INFO\] --- surefire:3.5.6:test (default-test) @ minimall --- \[INFO\] --- jar:3.4.2:jar (default-jar) @ minimall --- \[INFO\] --- spring-boot:3.5.16:repackage (repackage) @ minimall --- \[INFO\] Replacing main artifact C:\\dev\\minimall\\target\\minimall-0.0.1-SNAPSHOT.jar with repackaged archive, adding nested dependencies in BOOT-INF/.

### 不过，笔者第一次执行 mvn package 时并没有这么顺利。

### 调试训练 测试失败导致 package 失败（Spring Boot 项目的 contextLoads）

### 现象（Symptom）：刚从 Initializr 生成的项目，一行代码都没写， mvn package 就失败了，直接运行 主类也同样报错。

### 错误信息（Error Message）：笔者的真实输出（节选，长行已折行）：

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* APPLICATION FAILED TO START

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

Description:

Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured.

Reason: Failed to determine a suitable driver class ...

\[ERROR\] Tests run: 1, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 3.394 s \<\<\< FAILURE! \[ERROR\] com.example.minimall.MiniMallApplicationTests.contextLoads

 -- Time elapsed: 0.033 s \<\<\< ERROR! java.lang.IllegalStateException: Failed to load ApplicationContext for ...

... \[INFO\] BUILD FAILURE

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理 `[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.5.6:test`
`     (default-test) on project minimall: `

**可能原因（Possible Causes）**：1. 引入了数据库相关的 starter，却没有配置数据库连接；2. 配置写 了，但 profile 没有激活或文件放错了位置；3. 数据库服务没有启动；4. 某个测试本身的断言失败。 **排查过程（Investigation）**：1. 不要只看最后的 `BUILD FAILURE` ，向上找第一段异常说明，Spring Boot 启动失败时打印的 `APPLICATION FAILED TO START` 和 `Description` 最有价值。2. `Failed to` `configure a DataSource` 说明有组件需要数据源：MyBatis starter 带来了 `spring-boot-starter-` `jdbc` ，Spring Boot 于是尝试自动配置数据源，而配置文件中没有 `spring.datasource.url` 。3. `Reason` 和 `Action` 进一步说明：既没有 URL，类路径上也没有 H2 这类嵌入式数据库。4. 失败发生在 test 阶 段，surefire 运行 `contextLoads` 时容器启动失败，生命周期随之停止，jar 没有生成。 **根本原因（Root Cause）**： `contextLoads` 会启动完整的 Spring 容器，而容器需要一个数据源。“测 试失败导致打包失败”是生命周期在正常工作：它拒绝打包一个连启动都会失败的应用。 **修复（Fix）**：真正的修复是第 33 章为 MiniMall 配置 MySQL 连接。在那之前，可以先让测试使用内 存数据库：在测试范围引入 H2，Spring Boot 发现类路径上有嵌入式数据库，就会为测试自动配置一 个：

**XML**

```
<dependency>
  <groupId>com.h2database</groupId>
```

 `<artifactId>h2</artifactId>` `<scope>test</scope>` ` <!--  `_只在测试时使用，不会打进最终的_`  jar --> `

```
</dependency>
```

笔者加上这个依赖后重新打包， `contextLoads` 通过（日志显示 `Started MiniMallApplicationTests in` `3.117 seconds` ），构建成功，H2 的版本同样来自 BOM（2.3.232）。但要清楚它只解决了测试：test 范围的 H2 不会进入 jar，笔者用 `java -jar` 启动打好的包，依然报出同样的 `Failed to configure a` `DataSource` ，直到配置了真实的数据库为止。

**预防（Prevention）**：每引入一个需要外部资源的 starter（数据库、Redis、RabbitMQ），都要同时 想好“测试时它从哪里来”：用内存替代品、用 Testcontainers 启动真实服务（第 49 章），或者只启 动部分容器的切片测试（如 `@WebMvcTest` ）。不要用 `-DskipTests` 把问题藏起来，那样打出的 jar 一启 动就会报同样的错误。

### 18.14.3 打包结果：可执行 jar 里有什么 MUST KNOW

构建成功后， `target` 目录中有两个文件：约 28 MB 的 `minimall-0.0.1-SNAPSHOT.jar` ，和只有约 3 KB 的 `minimall-0.0.1-SNAPSHOT.jar.original` ，后者就是被重新打包之前的普通 jar。fat jar 的清单文件内容如下 （真实输出）：

```
Manifest-Version: 1.0
Created-By: Maven JAR Plugin 3.4.2
Build-Jdk-Spec: 21
Implementation-Title: MiniMall
Implementation-Version: 0.0.1-SNAPSHOT
Main-Class: org.springframework.boot.loader.launch.JarLauncher
Start-Class: com.example.minimall.MiniMallApplicationSpring-Boot-Version: 3.5.16
Spring-Boot-Classes: BOOT-INF/classes/
```

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理 `Spring-Boot-Lib: BOOT-INF/lib/`

```
Spring-Boot-Classpath-Index: BOOT-INF/classpath.idxSpring-Boot-Layers-Index: BOOT-INF/layers.idx
```

`Main-Class` 是启动器， `Start-Class` 是你的主类（18.10.5 节）。 `BOOT-INF/lib` 中共有 42 个 jar，从 `HikariCP-6.3.3.jar` 、 `mybatis-3.5.19.jar` 、 `mysql-connector-j-9.7.0.jar` 到 `tomcat-embed-core-` `10.1.55.jar` ，基本就是依赖树中 compile 和 runtime 范围的库，test 范围的 H2、JUnit、Mockito 一个都 没有。18.1 节说“一个最普通的 Spring Boot 项目打包后有 40 多个 jar”，出处就在这里。 细心对照还会发现两处差异：Spring Boot 官方的 starter（如 `spring-boot-starter-web` ）不在其中，因为 它们的清单中标有 `Spring-Boot-Jar-Type: dependencies-starter` ，打包时被排除，反正里面也没有代码； 第三方的 `mybatis-spring-boot-starter` 没有这个标记，所以保留了下来。多出来的 `spring-boot-jarmode-` `tools-3.5.16.jar` 是插件为分层等功能附加的工具包。

**最佳实践** **升级 Spring Boot 版本的五个步骤**

1. 阅读目标版本的发布说明（Release Notes）和迁移指南，大版本升级尤其如此。
2. 执行 `mvn dependency:tree -DoutputFile=before.txt` 保存升级前的依赖树。
3. 只修改 `parent` 中的版本号；自己覆盖过的版本属性（如 `mysql.version` ）逐个确认是否还需要。
4. 再导出一份 `after.txt` ，用 diff 工具对比两棵依赖树，重点关注主版本号发生变化的库。
5. 执行 `mvn clean verify` 跑完全部测试，再在测试环境中启动验证。

**版本说明** **Spring Boot 4 的 pom.xml** 本书正文以 Spring Boot 3.5.x 为准。Spring Boot 4.0（2025 年 11 月发布）沿用了本章讲的全部 Maven 机制， `parent` 、BOM、starter、repackage 都不变，但依赖层面有几处变化：部分 starter 被 拆分或改名，例如 Web MVC 有了更明确的 `spring-boot-starter-webmvc` ；默认的 JSON 库升级到 Jackson 3，其 groupId 改为 `tools.jackson.core` ；MyBatis 的 starter 需要升级到 4.x。届时升级仍 然遵循上面的五个步骤，具体差异见附录 D。

### 18.15 本章练习

### 一、概念题

**练习 18-1**　18.1 节的实验中，为什么加入 `jackson-core` 之后编译就通过了，运行时却还报 `NoClassDefFoundError` ？Maven 是用什么机制避免这种问题的？

**练习 18-2**　同一个坐标 `com.example:minimall-common:1.0.0-SNAPSHOT` ，为什么今天和下周下载到的内容 可能不同？为什么正式发布的版本不能依赖 SNAPSHOT？

**练习 18-3**　分别说明 `mvn clean install` 、 `mvn package` 、 `mvn dependency:tree` 会执行哪些生命周期阶段 或插件目标。为什么 `mvn dependency:tree` 不会编译代码？

**练习 18-4**　`dependencyManagement` 与 `dependencies` 有什么区别？BOM 为什么只能以 `import` 范围写在 `dependencyManagement` 中？

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### 练习 18-5　本地仓库、中央仓库、镜像和私服分别是什么？一个配置了 \<mirrorOf\>\*\</mirrorOf\> 镜像的开 发者执行 mvn deploy ，构件会被发布到哪里？

## 二、代码阅读题

### 练习 18-6　沿用 18.7 节的订单模块（依赖声明顺序为 sms-sdk、minimall-common）。分别预测下面两 种情况下 commons-lang3 的最终版本，以及 ShippingNotifierTest 能否通过：（1）在 dependencyManagement 中把 commons-lang3 的版本规定为 3.12.0；（2） dependencyManagement 中规定为

| 3.17.0，同时在  | dependencies |  中直接声明了  | commons-lang3:3.4 | 。 |  |
| ---: | --- | --- | --- | --- | --- |
|  |  |  |  |  | **XML** |
| \<dependency\> |  |  | _\<!-- A --\>_ |  |  |

 \<groupId\>com.mysql\</groupId\> \<artifactId\>mysql-connector-j\</artifactId\>

\</dependency\> \<dependency\> _\<!-- B --\>_

 \<groupId\>org.junit.jupiter\</groupId\> \<artifactId\>junit-jupiter\</artifactId\>

 \<version\>5.12.2\</version\> \</dependency\>

\<dependency\> _\<!-- C --\>_ \<groupId\>org.apache.commons\</groupId\>

 \<artifactId\>commons-lang3\</artifactId\> \<scope\>test\</scope\>

\</dependency\> \<dependency\> _\<!-- D --\>_

 \<groupId\>com.example\</groupId\> \<artifactId\>pay-sdk\</artifactId\>

 \<version\>1.0\</version\> \<scope\>system\</scope\>

 \<systemPath\>D:/libs/pay-sdk-1.0.jar\</systemPath\> \</dependency\>

### 练习 18-8　下面五行都摘自本章的真实构建日志，逐行解释它们的含义。

\[INFO\] --- surefire:3.5.6:test (default-test) @ minimall --- \[INFO\] Compiling 2 source files with javac \[debug parameters release 21\] to target\\classes \[INFO\] \| \\- org.apache.commons:commons-lang3:jar:3.17.0:compile (version managed from 3.4) \[INFO\] minimall-common .................................... SUCCESS \[ 4.919 s\]

\[ERROR\] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0

## 三、编程练习

### 练习 18-9　创建一个公司内部的 BOM 工程 com.example:minimall-bom:1.0.0 ，统一管理 jackson- databind 2.21.4 和 commons-lang3 3.17.0 的版本，安装到本地仓库；再创建一个使用它的项目，在不写 任何版本号的情况下引入这两个库，并用 mvn dependency:tree 验证版本。

### 练习 18-10　不使用 fat jar，让 minimall-demo 打包后可以用 java -jar target/minimall-demo-1.0.0- SNAPSHOT.jar 直接运行。提示：maven-jar-plugin 的 addClasspath 与 classpathPrefix ，以及 maven- dependency-plugin 的 copy-dependencies 目标。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

**练习 18-11**　让 minimall-demo 启动时打印出自己的构建时间，例如 app.build-time=2026-11-01 13:29:19 。要求时间在构建时由 Maven 写入 app.properties ，而不是在运行时获取。 **练习 18-12**　在 minimall-demo 中配置 maven-enforcer-plugin，并绑定到 validate 阶段，要求：Maven 版本不低于 3.9、Java 版本不低于 21、依赖必须收敛（ dependencyConvergence ）。再把 Java 版本要求临时 改为 25，观察构建失败时的提示。

## 四、调试练习

### 练习 18-13　同事“整理”了 minimall-demo 的 POM，把 Jackson 依赖改成了下面的样子，之后构建就失 败了。找出原因并修复。

**XML**

\<dependency\> \<groupId\>com.fasterxml.jackson.core\</groupId\>

 \<artifactId\>jackson-databind\</artifactId\> \<version\>${jackson.version}\</version\>

 \<scope\>test\</scope\> \</dependency\>

\[ERROR\] .../minimall/App.java:\[4,38\] 程序包com.fasterxml.jackson.databind不存在 \[ERROR\] .../minimall/App.java:\[25,32\] 找不到符号

### 练习 18-14　为了“彻底解决”18.7 节的冲突，有人在订单模块的 sms-sdk 和 minimall-common 两个依

### 赖上都排除了 commons-lang3，结果测试报出了新的错误。解释原因并给出正确做法。

java.lang.NoClassDefFoundError: org/apache/commons/lang3/StringUtils at com.example.minimall.common.ProductNames.shorten(ProductNames.java:11)

at com.example.minimall.order.ShippingNotifier.notifyShipped(ShippingNotifier.java:15) at com.example.minimall.order.ShippingNotifierTest.longProductNameIsShortened(...)

Caused by: java.lang.ClassNotFoundException: org.apache.commons.lang3.StringUtils

### 练习 18-15　有人觉得配置文件和代码放在一起更好找，把 app.properties 移到了 src/main/java 目录

### 下， mvn package 成功了，运行时却报错。解释原因并修复。

Exception in thread "main" java.lang.NullPointerException: inStream parameter is null at java.base/java.util.Objects.requireNonNull(Objects.java:259)

at java.base/java.util.Properties.load(Properties.java:408) at com.example.minimall.App.main(App.java:17)

### 练习 18-16　在 minimall-demo 目录中执行 mvn spring-boot:run ，得到下面的错误（路径已改写，长行已

### 折行）。原因是什么？在什么情况下，一个真正的 Spring Boot 项目也会出现这个错误？

\[ERROR\] No plugin found for prefix 'spring-boot' in the current project and in the plugin groups \[org.apache.maven.plugins, org.codehaus.mojo\] available from the repositories \[local (C:\\Users\\you\\.m2\\repository), central (https://repo.maven.apache.org/maven2)\]

## 五、实践任务

### 练习 18-17　在 IDEA 中打开 minimall-demo ：（1）把 Maven home path 和 User settings file 指向你自 己安装的 Maven 与 ~/.m2/settings.xml ；（2）在 Maven 工具窗口中双击执行 test 和 package，与命令 行的输出对比；（3）在 POM 中新增 commons-lang3 依赖但不刷新，观察代码中引用 StringUtils 时的

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

提示，再执行 Reload；（4）用 Dependency Analyzer 搜索 jackson，记录它的传递路径。写一份 300 字 左右的操作记录。

**练习 18-18**　用 Spring Initializr 生成一个与 18.14 节相同选项的项目，并按 18.14.1 节的说明改成

3.5.16、手动加入 MyBatis：（1）对照 18.14 节，给它的 `pom.xml` 逐段写上中文注释；（2）执行 `./mvnw` `dependency:tree -DoutputFile=tree.txt` ，统计 compile 与 runtime 范围的依赖数量，挑出三个你不认识的 库，查清它们由哪个 starter 引入、用来做什么；（3）执行 `./mvnw package` ，用 18.14 节调试训练的方法让 构建成功。

### 18.16 迷你项目：多模块 MiniMall 订单 JSON 工具

### 18.16.1 需求

在 18.12 节多模块骨架（ `minimall-parent` + `minimall-common` + `minimall-app` ）的基础上，完成一个命令

行版的“下单”工具： `minimall-common` 提供订单号生成器等工具类； `minimall-app` 依赖 `minimall-` `common` ，并引入 Jackson，把 JSON 格式的下单请求转换成 Java 对象，计算总价、生成订单号，再把结果对 象转换成 JSON 输出。最终打成一个可以直接 `java -jar` 运行的 jar。这正是第 31 章 `POST /api/orders` 接 口在“JSON → 对象 → 业务处理 → 对象 → JSON”这条主线上的预演，只是那时 JSON 的转换由 Spring MVC 自动完成。

### 18.16.2 功能清单

1. 解析下单请求 JSON： `{"items":[{"productId":1,"quantity":2},...],"remark":"..."}` 。
2. 按内存中的价格表计算总价，金额使用 `BigDecimal` 。
3. 调用 `minimall-common` 的 `OrderNoGenerator` 生成 23 位订单号。
4. 输出格式化后的订单响应 JSON，状态为 `PENDING_PAYMENT` 。
5. 商品不存在时抛出带商品 id 的异常。
6. 支持通过命令行第一个参数传入自定义的请求 JSON。

### 18.16.3 技术要求

- Java 21、Maven 3.9.x；父 POM 的 packaging 为 `pom` ，同时负责聚合与继承。
- 父 POM 通过 `import` 引入 `jackson-bom` 与 `junit-bom` ，在 `pluginManagement` 中锁定插件版本；**子模块**

**中不出现任何依赖版本号**。

- DTO 使用 record，并与全书约定一致： `CreateOrderRequest(List<OrderItemRequest> items, String`

`remark)` 、 `OrderItemRequest(Long productId, Integer quantity)` ，响应为 `OrderResponse(String` `orderNo, String status, BigDecimal totalAmount, String remark)` 。

- 两个模块都要有 JUnit 5 测试，测试中用固定的 `Clock` 让订单号可预测。
- 用 maven-shade-plugin 生成可执行 jar。

### 18.16.4 实现步骤提示

1. 复制 18.12 节的骨架，在父 POM 中增加 `jackson.version` 属性、 `jackson-bom` 的导入和

`pluginManagement` 。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

2. 在 minimall-app 中声明对 minimall-common 和 jackson-databind 的依赖（都不写版本），编写三个 record。
3. 编写 OrderJsonService ： readValue 把 JSON 转为 CreateOrderRequest ，计算总价，

### writerWithDefaultPrettyPrinter().writeValueAsString 输出 JSON。

4. 编写 MiniMallCli 主类与 OrderJsonServiceTest 。
5. 在 minimall-app 中配置 shade 插件，把 shade 目标绑定到 package 阶段，并通过 ManifestResourceTransformer 指定主类。
6. 在父工程目录执行 mvn clean package ，再运行 java -jar minimall-app/target/minimall-app-1.0.0- SNAPSHOT.jar 。

## 18.16.5 参考实现

### 父 POM 在 18.12 节的基础上增加三处（其余不变）：

**minimall-parent/pom.xml（新增部分）** **XML**

_\<!-- properties 中增加 --\>_ \<jackson.version\>2.21.4\</jackson.version\>

_\<!-- dependencyManagement 中增加 --\>_ \<dependency\>

 \<groupId\>com.fasterxml.jackson\</groupId\> \<artifactId\>jackson-bom\</artifactId\>

 \<version\>${jackson.version}\</version\> \<type\>pom\</type\>

 \<scope\>import\</scope\> \</dependency\>

_\<!-- 与 dependencies 同级，增加 build --\>_ \<build\>

 \<pluginManagement\> _\<!-- 统一锁定插件版本；子模块真正用到时才生效 --\>_ \<plugins\>

 \<plugin\> \<groupId\>org.apache.maven.plugins\</groupId\>

 \<artifactId\>maven-compiler-plugin\</artifactId\> \<version\>3.14.1\</version\>

 \</plugin\> \<plugin\>

 \<groupId\>org.apache.maven.plugins\</groupId\> \<artifactId\>maven-surefire-plugin\</artifactId\>

 \<version\>3.5.6\</version\> \</plugin\>

 \<plugin\> \<groupId\>org.apache.maven.plugins\</groupId\>

 \<artifactId\>maven-shade-plugin\</artifactId\> \<version\>3.6.0\</version\>

 \</plugin\> \</plugins\>

 \</pluginManagement\> \</build\>

**minimall-app/pom.xml（parent 之后的部分）** **XML**

\<artifactId\>minimall-app\</artifactId\>

\<dependencies\>

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

 \<dependency\> \<groupId\>com.example\</groupId\>

 \<artifactId\>minimall-common\</artifactId\> \</dependency\>

 \<dependency\> \<groupId\>com.fasterxml.jackson.core\</groupId\> \<artifactId\>jackson-databind\</artifactId\> _\<!-- 版本由 jackson-bom 决定 --\>_ \</dependency\>

\</dependencies\>

\<build\> \<plugins\>

 \<plugin\> \<groupId\>org.apache.maven.plugins\</groupId\> \<artifactId\>maven-shade-plugin\</artifactId\> \<executions\>

 \<execution\> \<phase\>package\</phase\>

 \<goals\> \<goal\>shade\</goal\>

 \</goals\> \<configuration\>

 \<createDependencyReducedPom\>false\</createDependencyReducedPom\> \<transformers\>

 \<transformer implementation= "org.apache.maven.plugins.shade.resource.ManifestResourceTransformer"\> \<mainClass\>com.example.minimall.app.MiniMallCli\</mainClass\> \</transformer\>

 \</transformers\> \</configuration\>

 \</execution\> \</executions\>

 \</plugin\> \</plugins\>

\</build\>

### 三个 record 都只有一行，位于 com.example.minimall.app.dto 包中，定义与 18.16.3 节的技术要求完全相 同。核心的业务类如下：

**minimall-app/src/main/java/com/example/minimall/app/OrderJsonService.java** **Java**

package com.example.minimall.app;

import com.example.minimall.app.dto.CreateOrderRequest; import com.example.minimall.app.dto.OrderItemRequest; import com.example.minimall.app.dto.OrderResponse; import com.example.minimall.common.OrderNoGenerator; import com.fasterxml.jackson.core.JsonProcessingException; import com.fasterxml.jackson.databind.ObjectMapper;

| import |  java.math.BigDecimal; |
| --- | --- |
| import |  java.util.Map; |
| _/\*\* JSON 请求_ |  _-\> Java 对象 -\> 计算金额 -\> Java 对象 -\> JSON 响应 \*/_ |
| public class | OrderJsonService { |
| private | static final Map\<Long, BigDecimal\> PRICES = Map.of( _// 模拟商品价格表_ |
|  | 1L, new BigDecimal("99.00"), |
|  | 2L, new BigDecimal("199.00")); |
| private | final ObjectMapper mapper = new ObjectMapper(); |
| private | final OrderNoGenerator orderNoGenerator; |

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

 public OrderJsonService(OrderNoGenerator orderNoGenerator) { this.orderNoGenerator = orderNoGenerator;

 }

 public String createOrder(String requestJson) throws JsonProcessingException { CreateOrderRequest request =

 mapper.readValue(requestJson, CreateOrderRequest.class); BigDecimal total = BigDecimal.ZERO;

 for (OrderItemRequest item : request.items()) { BigDecimal price = PRICES.get(item.productId());

 if (price == null) { throw new IllegalArgumentException("商品不存在：id=" + item.productId()); }

 total = total.add(price.multiply(BigDecimal.valueOf(item.quantity()))); }

 OrderResponse response = new OrderResponse(orderNoGenerator.next(), "PENDING\_PAYMENT", total, request.remark());

 return mapper.writerWithDefaultPrettyPrinter().writeValueAsString(response); }

}

**minimall-app/src/main/java/com/example/minimall/app/MiniMallCli.java** **Java**

package com.example.minimall.app;

import com.example.minimall.common.OrderNoGenerator;

public class MiniMallCli { public static void main(String\[\] args) throws Exception {

 String json = args.length \> 0 ? args\[0\] : "{\\"items\\":\[{\\"productId\\":1,\\"quantity\\":2},"

 + "{\\"productId\\":2,\\"quantity\\":1}\],\\"remark\\":\\"weekend delivery\\"}"; System.out.println("request = " + json);

 String response = new OrderJsonService(new OrderNoGenerator()).createOrder(json); System.out.println("response = " + response);

 } }

### OrderJsonServiceTest 用固定时钟 Clock.fixed(Instant.parse("2026-03-01T08:30:00Z"),

### ZoneOffset.UTC) 构造服务，断言 3 件 1 号商品的总价为 297.00、订单号以 20260301083000000 开头，并断 言请求不存在的商品时抛出 IllegalArgumentException 。在父工程目录执行 mvn clean package ，四个测试 全部通过，shade 插件的日志如下（节选）：

\[INFO\] --- shade:3.6.0:shade (default) @ minimall-app --- \[INFO\] Including com.example:minimall-common:jar:1.0.0-SNAPSHOT in the shaded jar. \[INFO\] Including com.fasterxml.jackson.core:jackson-databind:jar:2.21.4 in the shaded jar. \[INFO\] Including com.fasterxml.jackson.core:jackson-annotations:jar:2.21 in the shaded jar. \[INFO\] Including com.fasterxml.jackson.core:jackson-core:jar:2.21.4 in the shaded jar. \[WARNING\] Discovered module-info.class. Shading will break its strong encapsulation. \[WARNING\] jackson-annotations-2.21.jar, jackson-core-2.21.4.jar, jackson-databind-2.21.4.jar define 2 overlapping resources:

\[WARNING\] - META-INF/LICENSE \[WARNING\] - META-INF/NOTICE

### 运行结果（第一行原文为一行，为排版折行）：

request = {"items":\[{"productId":1,"quantity":2},{"productId":2,"quantity":1}\], "remark":"weekend delivery"}

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理 `response = {`

```
  "orderNo" : "20261101132942243394953",  "status" : "PENDING_PAYMENT",
  "totalAmount" : 397.00,
  "remark" : "weekend delivery"
}
```

几点说明：

- 生成的 jar 约 2.3 MB，包含 1221 个文件；原来的普通 jar 被保留为 `original-minimall-app-1.0.0-` `SNAPSHOT.jar` 。与 Spring Boot 的“嵌套 jar”不同，shade 把所有依赖的 `.class` 解压后合并到了同一 层目录中。
- shade 的警告是这种合并方式的必然结果：几个 Jackson jar 中都有 `META-INF/LICENSE` 这样的同名文 件，合并时只能保留一份； `module-info.class` 是 Java 模块系统的描述文件，合并后失去意义。对本项 目无害，但要知道这类“同名文件覆盖”在复杂项目中可能导致配置丢失，此时需要用 shade 的 `transformers` 合并它们。
- 传入一个不存在的商品， `java -jar ... '{"items":[{"productId":99,"quantity":1}],"remark":""}'` ， 程序抛出 ` IllegalArgumentException:  `商品不存在：`id=99` （在 Windows 控制台中，需要加 - `Dstderr.encoding=UTF-8` 才能正确显示中文）。
- `OrderJsonService` 直接 `import` 了 `jackson-core` 中的 `JsonProcessingException` ，18.7.4 节 `dependency:analyze` 的警告就是针对它的。更严谨的做法是在 app 模块中再显式声明 `jackson-core` 。

### 18.16.6 验收标准

- 在父工程目录执行 `mvn clean package` 成功，Reactor 的构建顺序为 parent → common → app，全部 测试通过。
- 两个子模块的 POM 中没有出现任何依赖版本号， `mvn dependency:tree -pl minimall-app` 显示的 Jackson 版本与父 POM 中的 `jackson.version` 一致。
- `java -jar` 能直接运行，输出的订单号为 23 位数字，总价计算正确。
- 能说清：为什么在 `minimall-app` 目录中单独执行 `mvn package` 会失败，以及 `-pl minimall-app -am` 的 作用。

### 18.16.7 扩展挑战

1. 在 app 模块中显式声明 `jackson-core` ，让 `mvn dependency:analyze` 不再把它报告为“用了却没声明” 的依赖（ `junit-jupiter-api` 那一条仍会出现，原因见 18.7.4 节）。
2. 新增 `minimall-cli-test` 之类的第三个模块，依赖 app 模块做端到端测试，观察 Reactor 构建顺序的变 化。
3. 用 maven-wrapper-plugin 为项目生成 Maven Wrapper，并改用 `./mvnw` 构建。
4. 把 shade 换成练习 18-10 的“Class-Path + 复制依赖”方案，比较两种产物的结构、大小和适用场景。
5. 学完第 30 章后，把 app 模块改造成 Spring Boot 应用，用 spring-boot-maven-plugin 打包，比较 fat jar 与 uber jar 的区别。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### 18.17 面试题

### 初级 Beginner

**Q1. Maven 是什么？它解决了哪些问题？**

**参考答案：** Maven 是 Java 的构建与依赖管理工具，用 `pom.xml` 描述项目的坐标、依赖和构建方式。它解决

了四类问题：按坐标从仓库下载并校验依赖；读取每个依赖自身的 POM，自动计算传递依赖；版本写在 POM 中，团队与 CI 一致，并可用 dependencyManagement 和 BOM 集中管理；用目录约定和生命周期 把构建标准化，一条 `mvn package` 完成编译、测试、打包。

**考察点：** 是否理解 Maven 不只是“下载 jar 的工具”，能否说出依赖管理与标准化构建两条主线。

**Q2. 说说 Maven 的生命周期。执行 mvn package 时发生了什么？**

**参考答案：** Maven 有 clean、default、site 三套相互独立的生命周期，每套由有序的阶段组成。default 的 主要阶段是 validate → compile → test → package → verify → install → deploy，执行某个阶段会先执行 它之前的所有阶段。阶段本身不干活，干活的是绑定在阶段上的插件目标。 `mvn package` 依次运行 resources:resources、compiler:compile、resources:testResources、compiler:testCompile、 surefire:test 和 jar:jar，任何一步失败都会终止构建。

**考察点：** 能否区分生命周期、阶段与插件目标；是否知道“执行一个阶段会执行之前所有阶段”。

**Q3. Maven 的依赖范围有哪些？分别用在什么场景？**

**参考答案：** compile 为默认值，编译、测试、运行都可用，如 Jackson；provided 在编译和测试时可用，运

行时由容器提供，如部署到外部 Tomcat 时的 Servlet API；runtime 编译时不可用、测试和运行时可用，如 JDBC 驱动，可以防止代码依赖驱动的实现类；test 只用于测试，如 JUnit；system 指向本机文件，已不推 荐；import 只用于在 dependencyManagement 中导入 BOM。provided 与 test 不传递。注意 Spring Boot 的可执行 jar 默认也会打包 provided 依赖。

**考察点：** 是否理解范围的本质是“出现在哪条类路径上”，能否为驱动、测试框架选对范围。

### 中级 Intermediate

**Q4. SNAPSHOT 版本是什么？与正式版本有什么区别？**

**参考答案：** SNAPSHOT 是开发中的版本，可以反复覆盖；发布到远程仓库时文件名带有时间戳和构建号，依 赖方按更新策略（默认每天）或 `-U` 获取最新快照。正式版一经发布就不可变，本地有了就不再检查。所以 SNAPSHOT 只适合内部联调，正式发布的版本不能依赖 SNAPSHOT，否则同一个版本号在不同时间会构建 出不同的内容。

**考察点：** 是否理解快照的可变性与时间戳机制，是否有“发布必须可重现”的意识。

**Q5. 依赖冲突是怎么产生的？Maven 如何选择版本？怎么解决？**

**参考答案：** 不同路径引入了同一构件的不同版本，而类路径上只能有效使用一个。Maven 的调解规则是最短

路径优先，深度相同时先声明优先，与版本大小无关。解决步骤：用 `mvn dependency:tree -Dverbose -`

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

`Dincludes=...` 找出冲突路径；用 dependencyManagement 锁定版本（首选），或用 exclusions 排除不 需要的版本，或直接声明；用测试验证；再用 enforcer 的 dependencyConvergence 规则在构建中自动发 现冲突。

**考察点：** 是否知道 Maven 不选最高版本；能否给出“定位—修复—验证—预防”的完整思路。

**Q6. dependencyManagement 和 dependencies 有什么区别？BOM 是什么？** **参考答案：** dependencies 真正引入依赖，写在父 POM 中会被子模块继承；dependencyManagement 只 规定版本、范围和排除规则，使用方仍需声明依赖但可省略版本，它还会改写传递依赖的版本；直接依赖上显 式写出的版本优先于它。BOM 是只含 dependencyManagement 的 pom 类型构件，以 `type` 为 `pom` 、 `scope` 为 `import` 导入，一次统一一整组库的版本，如 `spring-boot-dependencies` 、 `jackson-bom` 。 **考察点：** 能否说清“管理版本”与“引入依赖”的区别；是否了解 BOM 与 import。

**Q7. mvn install 和 mvn deploy 有什么区别？** **参考答案：** install 把产物和 POM 复制到本机的本地仓库，只供本机的其他项目使用；deploy 在 install 之 后把产物上传到 `distributionManagement` 配置的远程仓库（通常是私服），团队和 CI 都能使用，需要在 `settings.xml` 中配置与仓库 id 对应的账号。deploy 会根据版本是否以 `-SNAPSHOT` 结尾选择快照仓库或正 式仓库。

**考察点：** 是否理解本地仓库与远程仓库的边界，以及发布需要哪些配置。

### 实践 Practical

**Q8. 线上服务出现 NoSuchMethodError，你会怎么排查？** **参考答案：** 它说明运行时类路径上的类与编译时用的版本不一致，最常见的原因是依赖冲突。先从异常中读 出缺失的方法和所在的类；找到类所属的构件，用 `dependency:tree -Dverbose -Dincludes=` 查看它被解析成 哪个版本、被谁引入、哪些版本被省略；用 `javap` 或文档确认方法从哪个版本开始存在；再用 dependencyManagement 锁定版本或排除旧版本；修复后对比依赖树并运行测试。已部署的 Spring Boot 应用还可以直接查看 fat jar 中 `BOOT-INF/lib` 的实际版本。

**考察点：** 能否把异常与依赖调解联系起来，排查是否有条理。

**Q9. -DskipTests 和 -Dmaven.test.skip=true 有什么区别？什么时候可以用？** **参考答案：** 前者照常编译测试代码但不运行；后者连测试代码都不编译。两者都会让有缺陷的代码顺利打 包。合理的用法只有两种：本地临时验证与测试无关的事情；同一次提交的测试已在前一步完整跑过、后一步 只负责打包（如第 51、53 章构建 Docker 镜像）。CI 和正式发布中绝不能用它们绕过测试。测试慢或不稳 定时，应优化测试，或把集成测试交给 failsafe 在 verify 阶段运行。在 Windows PowerShell 5.1 中，后者 还必须写成 `"-Dmaven.test.skip=true"` 。

**考察点：** 是否清楚两者的区别，是否有“测试是质量底线”的意识。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

**Q10. spring-boot-starter-parent 帮你做了什么？项目已有公司自己的 parent 时怎么办？** **参考答案：** 它继承 `spring-boot-dependencies` ，统一管理上千个依赖的版本；把 `java.version` 传给 `maven.compiler.release` ；编码设为 UTF-8；只对 `application*` 配置文件开启资源过滤，并把占位符改为 `@...@` ，避免与 Spring 的 `${...}` 冲突；在 pluginManagement 中锁定插件版本，配置 `parameters` 、jar 主类和 repackage 执行等。已有其他 parent 时，在 dependencyManagement 中以 import 引入 `spring-` `boot-dependencies` 获得版本管理，插件版本与 repackage 执行则要自己配置。

**考察点：** 是否真正了解父 POM 的内容，以及不能继承时的替代方案。

### 场景 Scenario

**Q11. 新同事克隆项目后构建失败，报依赖下载失败。你会怎样指导他排查？** **参考答案：** 先看第一条错误的关键字： `Could not find artifact` 表示仓库可达但没有这个构件，核对坐 标、版本，确认是不是只存在于私服中的内部构件； `Could not transfer` 再看后半句， `No such host` 或超 时指向网络、代理、VPN， `401` 、 `403` 指向私服认证， `Blocked mirror` 指向 HTTP 仓库。然后用 `mvn` `help:effective-settings` 确认镜像与 `server` 配置，必要时加 `-X` 。修正后加 `-U` 重试，因为失败会被缓 存。长期措施是提供统一的 settings 模板和 Maven Wrapper。

**考察点：** 是否有分层定位问题的思路，是否了解失败缓存这类实战经验。

**Q12. 单体项目中的公共代码要给多个应用复用，你会怎样设计 Maven 结构？** **参考答案：** 建一个 packaging 为 `pom` 的父工程，同时负责聚合与继承：统一 Java 版本与编码，用 dependencyManagement 和 BOM 管理第三方版本，用 pluginManagement 锁定插件版本，用 `${project.version}` 管理内部模块版本。公共代码放在 common 模块，只依赖真正需要的库；应用模块依 赖 common 且不写版本；依赖方向单向无环。在根目录构建，局部构建用 `-pl -am` ；需要跨仓库共享时再发 布到私服。同时保持克制，不按层拆出一堆模块。

**考察点：** 是否掌握聚合与继承、版本集中管理和依赖方向，以及是否懂得权衡。

### 18.18 本章小结

1. **为什么需要 Maven**：手动管理 jar 有下载、版本、传递依赖、构建步骤四类问题，而且“编译通过不代 表能运行”。Maven 用 POM 描述项目，用坐标和仓库管理依赖，用约定和生命周期统一构建。
2. **安装与配置**：Maven 以 `JAVA_HOME` 选择 JDK，以 `mvn -v` 为准；个人配置写在 `~/.m2/settings.xml` （本地仓库、阿里云等镜像、私服账号），用 `help:effective-settings` 和 `-X` 验证；PowerShell 中带 点号的 `-D` 参数要加引号。
3. **约定优于配置**： `src/main/java` 、 `src/main/resources` 、 `src/test/java` 、 `target` ； `target/classes` 是 类路径的根，非 Java 文件必须放在 resources 下。
4. **pom.xml**：GAV 坐标唯一标识构件；SNAPSHOT 可变、正式版不可变； `maven.compiler.release` 与 `project.build.sourceEncoding` 必写；只声明直接使用的依赖；有效 POM 揭示一切默认值的来源。
5. **仓库**：本地仓库按坐标存放、被所有项目共享；中央仓库、镜像与私服（proxy、hosted、group）是远 程来源；失败会被缓存，用 `-U` 强制重试。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

6. **依赖范围**：决定依赖出现在哪条类路径上；provided 和 test 不传递；JDBC 驱动用 runtime。
7. **依赖冲突**：最短路径优先、先声明优先，与版本大小无关；表现为运行时的 NoSuchMethodError 等错 误；用 `dependency:tree -Dverbose` 定位，用 dependencyManagement、exclusions 或直接声明修 复，用 enforcer 预防。
8. **生命周期与命令**：三套生命周期，阶段由插件目标完成工作；熟练使用 `clean` 、 `compile` 、 `test` 、

`package` 、 `install` 、 `deploy` 及常用参数；不要靠跳过测试修复构建。

9. **插件与父 POM**：锁定插件版本；compiler 管编译版本与参数名，surefire 只运行符合命名规则的测试， spring-boot-maven-plugin 生成 fat jar； `spring-boot-starter-parent` 提供版本管理、Java 版本、编 码、资源过滤与插件管理。

10. **多模块与 Wrapper**：父 POM 负责聚合与继承，Reactor 按依赖关系排序；Maven Wrapper 锁定 Maven 自身的版本；Gradle 概念相通，但默认选择最高版本。

**知识连接** **本章知识的后续应用**

- 第 25 章 JDBC：以 runtime 范围引入 `mysql-connector-j` ，理解驱动的自动加载。
- 第 28–31 章：每个 Spring 示例都是 Maven 工程；第 30 章深入 starter 与 `spring-boot-`

`autoconfigure` 。

- 第 33 章 MyBatis：映射文件放在 `src/main/resources/mapper` ，配置真实数据源后 `contextLoads` 不再依赖 H2。
- 第 48–49 章：surefire 与 failsafe 运行 JUnit 5、Mockito 与 Testcontainers 测试。
- 第 51–53 章：用 `maven:3.9-eclipse-temurin-21` 镜像构建，在 GitHub Actions 中执行 `mvn -B` `verify` （第 53 章也介绍了改用 `./mvnw` 的写法）。
- 第 58 章用 `spring-cloud-dependencies` BOM 管理微服务依赖；第 63 章搭建 LearnHub 的项目骨

架。

### 18.19 掌握检查清单（Mastery Checklist）

我能独立安装 Maven、配置用户级 `settings.xml` （本地仓库、阿里云镜像、私服账号），并用 `mvn -v`

和 `help:effective-settings` 证明配置生效。

我能不看资料写出包含坐标、 `properties` 、依赖和插件的 `pom.xml` ，并解释每个元素的作用。

我能说出一个构件在本地仓库中的存放路径，并解释 `.pom` 、 `.sha1` 、 `.lastUpdated` 文件的作用。

我能为 Jackson、MySQL 驱动、JUnit、Servlet API 选择正确的依赖范围，并说出选错后的具体报错。

我能读懂 `mvn dependency:tree -Dverbose` 的输出，并用调解规则预测冲突中胜出的版本。

我能独立复现并修复一次依赖冲突导致的 NoSuchMethodError，并比较三种修复方法的优缺点。

我能画出 default 生命周期主要阶段与插件目标的绑定关系，并解释 `--- compiler:3.15.0:compile` `(default-compile) @ xxx ---` 的每一部分。

我能根据场景选用 `clean` 、 `install` 、 `-DskipTests` 、 `-U` 、 `-o` 、 `-X` 、 `-pl` / `-am` ，并说清 install 与

deploy 的区别。

我能说出 `spring-boot-starter-parent` 做的六件事，并能在不继承它的情况下用 BOM 搭建 Spring Boot 项目。

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

我能搭建父子多模块项目，解释聚合与继承的区别，以及子模块单独构建失败的原因。 我能逐行解释 Spring Initializr 生成的 `pom.xml` ，并排查 `contextLoads` 导致打包失败的问题。

### 18.20 练习答案与解析

**练习 18-1 解答**　编译器只需要解析代码直接或间接引用的类型： `ObjectMapper` 继承或实现了 `jackson-` `core` 中的 `Versioned` 等类型，所以缺少 `jackson-core` 时编译失败； `jackson-annotations` 中的注解类型要 到运行时初始化 `ObjectMapper` 的注解解析器时才被加载，所以编译通过、运行失败。Maven 读取每个依赖 自己的 POM，递归计算出完整的依赖树，并把运行所需的依赖都放进类路径，不会漏掉传递依赖。 **练习 18-2 解答**　SNAPSHOT 是可变的：每次有人重新发布 `1.0.0-SNAPSHOT` ，仓库就多出一份带时间戳的 文件，元数据中的“最新快照”随之改变，依赖方检查更新时就会拿到新内容。正式版本承诺“同一版本号永 远对应同一份内容”，以便追溯和重现问题；依赖 SNAPSHOT 会打破这个承诺，所以发布前必须把依赖都换 成正式版本。

**练习 18-3 解答**　`mvn clean install` ：先执行 clean 生命周期的 pre-clean 和 clean，再执行 default 生命 周期从 validate 到 install 的全部阶段，期间运行 resources、compiler、surefire、jar、install 等插件目 标。 `mvn package` ：执行 default 生命周期到 package，不执行 install。 `mvn dependency:tree` ：直接执行一 个插件目标，不触发任何生命周期阶段，它只需要解析 POM 和依赖关系，所以不会编译代码。 **练习 18-4 解答**　`dependencies` 真正引入依赖，在父 POM 中会被子模块继承； `dependencyManagement` 只 规定版本、范围和排除规则，不引入依赖，还会改写传递依赖的版本。BOM 是一份“版本清单”， `import` 的语义是“把另一个 POM 的 dependencyManagement 合并进来”，只有写在 `dependencyManagement` 中 才有意义；写在普通 `dependencies` 中，不会产生导入版本管理的效果。

**练习 18-5 解答**　本地仓库是本机的依赖缓存，被所有项目共享；中央仓库是公共远程仓库；镜像是某个仓库 的替代访问地址；私服是公司内部的仓库管理器，既代理外部仓库，也存放内部构件。镜像只作用于**下载**， `mvn deploy` 的目标由 POM 中的 `distributionManagement` 决定，与 `mirrorOf` 无关；没有配置时 deploy 会直接报错（18.5.2 节）。

**练习 18-6 解答**　（1）最终版本为 3.12.0，测试通过。dependencyManagement 改写了所有传递路径， 笔者实测依赖树中 sms-sdk 一支显示 `3.12.0:compile (version managed from 3.4)` ；三参数的 `abbreviate` 从 3.6 起就有，所以测试通过。（2）最终版本为 3.4，测试失败。直接依赖上显式写出的版本优先于 dependencyManagement，且深度为 1，两条传递路径都显示为 `omitted for conflict with 3.4` ，测试再 次抛出 `NoSuchMethodError` 。可见 dependencyManagement 并非“绝对的”，直接写死的版本会绕过它。 **练习 18-7 解答**　A：默认为 compile，构建能通过，但业务代码可以直接引用驱动的实现类，应改为 `runtime` （版本由父 POM 管理）。B：默认为 compile，JUnit 会进入主代码的类路径并被打进 fat jar，还 绕过了父 POM 对版本的管理，应改为 `test` 并删掉版本，或直接使用 `spring-boot-starter-test` 。C：主 代码使用了 `StringUtils` ，test 范围会导致 程序包`org.apache.commons.lang3`不存在 ，应删除 `scope` 。D： 依赖本机路径，在同事电脑和 CI 上都会失败，Spring Boot 默认也不会把它打进 fat jar；应用 `mvn` `install:install-file` 安装，或上传到私服后按普通依赖引入。

**练习 18-8 解答**　第 1 行：在模块 `minimall` 上执行 surefire 插件 3.5.6 的 `test` 目标，执行 id `default-` `test` 表示这是生命周期的默认绑定。第 2 行：用 javac 编译了 2 个主代码源文件，带调试信息、保留参数 名、以 Java 21 为目标。第 3 行：commons-lang3 原本声明为 3.4，被 dependencyManagement 改写为

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

### 3.17.0。第 4 行：多模块构建的 Reactor 汇总， minimall-common 构建成功，耗时约 4.9 秒。第 5 行：共运 行 2 个测试，1 个断言失败，构建随后会以 BUILD FAILURE 结束。 练习 18-9 解答　BOM 工程的 POM 中， packaging 为 pom ，只包含 dependencyManagement ：

**XML**

\<groupId\>com.example\</groupId\> \<artifactId\>minimall-bom\</artifactId\>

\<version\>1.0.0\</version\> \<packaging\>pom\</packaging\>

\<dependencyManagement\> \<dependencies\>

 \<dependency\> \<groupId\>com.fasterxml.jackson.core\</groupId\>

 \<artifactId\>jackson-databind\</artifactId\> \<version\>2.21.4\</version\>

 \</dependency\> _\<!-- commons-lang3 3.17.0 的写法相同，省略 --\>_

 \</dependencies\> \</dependencyManagement\>

执行 mvn install 后，使用方在 dependencyManagement 中以 type 为 pom 、 scope 为 import 引入它，再 在 dependencies 中声明两个库且不写版本。笔者实测，使用方的依赖树显示 jackson- databind:jar:2.21.4:compile 与 commons-lang3:jar:3.17.0:compile 。公司内部的 BOM 通常发布到私服， 供所有项目导入。

### 练习 18-10 解答　在 build/plugins 中配置两个插件（关键部分）：

**XML**

\<plugin\> \<groupId\>org.apache.maven.plugins\</groupId\>

 \<artifactId\>maven-jar-plugin\</artifactId\> \<version\>3.4.2\</version\>

 \<configuration\> \<archive\>

 \<manifest\> \<mainClass\>com.example.minimall.App\</mainClass\>

 \<addClasspath\>true\</addClasspath\> _\<!-- 在清单中写入 Class-Path --\>_ \<classpathPrefix\>lib/\</classpathPrefix\> _\<!-- 依赖 jar 的相对目录 --\>_ \</manifest\>

 \</archive\> \</configuration\>

\</plugin\> \<plugin\>

 \<groupId\>org.apache.maven.plugins\</groupId\> \<artifactId\>maven-dependency-plugin\</artifactId\>

 \<version\>3.8.1\</version\> \<executions\>

 \<execution\> \<id\>copy-libs\</id\>

 \<phase\>package\</phase\> \<goals\>

 \<goal\>copy-dependencies\</goal\> \</goals\>

 \<configuration\> \<includeScope\>runtime\</includeScope\>

 \<outputDirectory\>${project.build.directory}/lib\</outputDirectory\> \</configuration\>

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

 \</execution\> \</executions\>

\</plugin\>

笔者实测，打包后 target/lib 中有三个 Jackson 的 jar，清单中多了 Class-Path: lib/jackson-databind- 2.21.4.jar lib/jackson-annotations-2.21.jar lib/jackson-core-2.21.4.jar ， java -jar 输出了版本号和 订单 JSON。产物是“一个 jar 加一个 lib 目录”，部署时要一起复制；好处是升级代码时可以只替换那个很 小的 jar。

**练习 18-11 解答**　Maven 内置了表示构建时间的属性 maven.build.timestamp ，格式由 maven.build.timestamp.format 指定。笔者实测，在资源文件中直接写 ${maven.build.timestamp} 也能被替 换，但结果是默认的 ISO 格式（如 2026-11-01T13:35:50Z ），并没有使用 POM 中配置的格式。想要自定义 格式，就先在 POM 中把它赋给一个自定义属性：

**XML**

\<properties\> \<build.time\>${maven.build.timestamp}\</build.time\>

 \<maven.build.timestamp.format\>yyyy-MM-dd HH:mm:ss\</maven.build.timestamp.format\> \</properties\>

### app.properties 中增加 app.build-time=${build.time} ，并保持资源过滤开启。笔者实测，构建后得到 app.build-time=2026-11-01 13:29:19 ，而当时的本地时间是东八区 21:29，说明这个时间戳使用 UTC，与全 书统一使用 UTC 的约定一致。

### 练习 18-12 解答　在 build/plugins 中加入：

**XML**

\<plugin\> \<groupId\>org.apache.maven.plugins\</groupId\>

 \<artifactId\>maven-enforcer-plugin\</artifactId\> \<version\>3.5.0\</version\>

 \<executions\> \<execution\>

 \<id\>enforce-build-env\</id\> \<goals\>

 \<goal\>enforce\</goal\> _\<!-- 默认绑定在 validate 阶段 --\>_ \</goals\>

 \<configuration\> \<rules\>

 \<requireMavenVersion\> \<version\>\[3.9,)\</version\>

 \</requireMavenVersion\> \<requireJavaVersion\>

 \<version\>\[21,)\</version\> \</requireJavaVersion\>

 \<dependencyConvergence/\> \</rules\>

 \</configuration\> \</execution\>

 \</executions\> \</plugin\>

### \[3.9,) 是区间写法，表示“不低于 3.9”。笔者执行 mvn validate ，三条规则依次显示 passed ；把 Java 要求改为 \[25,) 后，构建失败并提示 Detected JDK version 21.0.12-1 (JAVA\_HOME=...) is not in the

Java 后端开发完整自学教材 · 第一卷（下） 第 18 章 Maven 项目构建与依赖管理

`allowed range [25,).` 。这类检查放在 validate 阶段，环境不符时构建在第一步就失败，提示也比“不支持 发行版本”清楚得多。

**练习 18-13 解答**　Jackson 被改成了 test 范围，只在测试时可用，而 `App` 是主代码，编译时 Jackson 不在 类路径上，于是报 程序包`com.fasterxml.jackson.databind`不存在 。执行 `mvn dependency:tree` 可以看到这 一行变成了 `jackson-databind:jar:2.21.4:test` 。修复：删除 `<scope>test</scope>` 。预防：修改依赖范围 前，先确认主代码有没有用到它，提交前执行一次 `mvn clean package` 。

**练习 18-14 解答**　两个依赖上都排除了 commons-lang3，依赖树中再也没有任何路径提供它，笔者执行 `mvn dependency:tree -Dincludes=org.apache.commons` 时没有任何输出。代码在编译期并不需要它，所以构 建能通过；运行到 `StringUtils` 时才抛出 `NoClassDefFoundError` ，其原因 `ClassNotFoundException` 说明这 个类在类路径上根本不存在。 `exclusion` 的含义是“这条路径不要它”，而不是“换成某个版本”。正确做 法是只排除 sms-sdk 带来的 3.4，保留 3.17.0，或者干脆不排除，直接用 `dependencyManagement` 锁定 3.17.0。

**练习 18-15 解答**　`src/main/java` 中的非 Java 文件既不会被编译插件处理，也不会被资源插件复制，所以 jar 中没有 `app.properties` 。 `getResourceAsStream` 找不到资源时返回 null， `Properties.load(null)` 随即抛 出 `NullPointerException: inStream parameter is null` 。打包成功并不代表资源齐全。修复：把文件移回 `src/main/resources` 。另外，代码中最好在 `load` 之前判断 `in` 是否为 null，抛出“找不到 app.properties”这样含义明确的异常。

**练习 18-16 解答**　`spring-boot` 是插件前缀，Maven 先在当前项目声明的插件中查找，再到默认插件组 `org.apache.maven.plugins` 与 `org.codehaus.mojo` 中查找。 `minimall-demo` 没有声明 spring-boot-maven- plugin，它的 groupId `org.springframework.boot` 也不在默认插件组中，所以找不到。真正的 Spring Boot 项目出现这个错误，最常见的情况是**在多模块项目的根目录执行了命令**，而根 POM 既没有声明这个插件，也 没有继承 `spring-boot-starter-parent` 。笔者给 18.12 节的 `minimall-app` 加上 spring-boot-maven- plugin 后，在父工程目录执行 `mvn spring-boot:run` ，得到的正是同样的错误：插件前缀是按执行命令所在 目录的顶层项目（这里是父 POM）解析的。解决办法是先在根目录执行 `mvn install` ，再进入应用模块的目 录执行 `mvn spring-boot:run` ，笔者照此操作后应用正常启动并打印出了订单号。

**练习 18-17 解答**　参考要点：（1）设置位于 Settings → Build, Execution, Deployment → Build Tools → Maven，修改后 IDEA 使用你的 settings 中的镜像下载依赖。（2）Maven 工具窗口中双击 package，Run 窗口的输出与命令行几乎相同，第一行显示 IDEA 实际执行的命令与所用 JDK。（3）修改 POM 后不刷新， `StringUtils` 的 `import` 会标红；执行 Reload 后恢复，说明 IDEA 的代码提示依赖它“导入”的项目模型， 而不是实时读取 POM。（4）Dependency Analyzer 中可以看到 `jackson-core` 与 `jackson-annotations` 都经由 `jackson-databind` 引入，与 `dependency:tree` 一致。

**练习 18-18 解答**　参考要点：（1）注释可以按 18.14 节的①–⑥组织，重点解释 parent、空元素、 `java.version` 、starter 不写版本、MySQL 驱动为何是 runtime，以及插件配置的来源。（2）compile 与 runtime 依赖的数量应与 fat jar 中 `BOOT-INF/lib` 的 jar 数量接近，差异来自被排除的官方 starter 和附加的 `spring-boot-jarmode-tools` 。常见的“不认识的库”如 `HikariCP` （数据库连接池，经 `spring-boot-` `starter-jdbc` 引入）、 `classmate` （Hibernate Validator 用来解析泛型类型）、 `micrometer-observation` （Spring 的可观测性 API，经 `spring-web` 引入，第 54 章）。（3） `./mvnw package` 会因 `contextLoads` 无 法配置数据源而失败，按 18.14 节在 test 范围加入 H2，或学完第 33 章后配置真实的数据库连接。

## Java 后端开发完整自学教材 · 第一卷（下） Phase 2 阶段验收：Java 核心（Java Core）

# Phase 2 阶段验收：Java 核心（Java Core）

**阶段验收** **验收原则**

本阶段要证明你能用面向对象、集合、泛型和异常为真实业务建模，写出线程安全、可读的 Java 代码， 读懂框架依赖的注解与反射机制，并用 Git 和 Maven 组织、交付工程；通过标准是标为 MUST 的能力 全部有证据，3 个实操任务均达到 70 分且没有触发否决项。

## 能力清单

我能用类、构造器与封装为 `Product` 、 `Order` 建模并守住不变式，说清 `static` 与 `final` 的正确用法。

**MUST KNOW**

我能用“接口 + 多实现”设计可扩展的支付模块，用枚举实现订单状态流转校验，用 `record` 定义请求

对象。 **MUST KNOW**

我能按场景选择 `ArrayList` 、 `HashSet` 、 `HashMap` 、 `TreeMap` ，说出常用操作的时间复杂度。

**MUST KNOW**

我能讲清 HashMap 的 put 流程、扩容与树化条件，以及 `equals` 与 `hashCode` 必须一起重写的原因。

**MUST KNOW**

我能读懂并编写泛型类与泛型方法，解释 `? extends` 、 `? super` 与类型擦除。 **MUST KNOW**

我能设计业务异常体系（ `BusinessException` + `ErrorCode` ），正确使用 try-with-resources，并从多层 `Caused by` 中找到根因。 **MUST KNOW**

我能用 Lambda 与 Stream 完成转换、分组统计和 Top N，并判断什么时候普通循环更清楚。

**MUST KNOW**

我能正确使用 `Optional` ，区分 `LocalDateTime` 与 `Instant` ，按“存储用 UTC、展示再转换”处理时

间。 **MUST KNOW**

我能用反射读取运行时注解，说清框架“扫描 → 反射读取注解 → 执行逻辑”的工作方式。 **MUST KNOW**

我能画出 JVM 运行时数据区，解释 GC Roots 与分代回收，说出 OOM 与 `StackOverflowError` 的排查

思路。 **MUST KNOW**

我能演示并修复 `count++` 的竞态条件，说清 `volatile` 能做什么、不能做什么。 **MUST KNOW**

我能按七大参数创建线程池，用 `CompletableFuture` 并行聚合结果，并说明线程池中的 ThreadLocal 为

什么必须 `remove()` 。 **MUST KNOW**

我能用 `jstack` 定位死锁，并用固定加锁顺序或 `tryLock` 修复。 **MUST KNOW**

我能用 Git 完成分支开发、冲突解决与 PR，并用 `revert` 与 `reflog` 安全地撤销和找回提交。

**MUST KNOW**

我能读懂 Spring Boot 的 `pom.xml` ，用 `mvn dependency:tree` 定位依赖冲突并用 `<exclusions>` 解决。

**MUST KNOW**

我能用 JDK 动态代理在方法前后加日志，并说出它与 Spring AOP 的关系。 **SHOULD KNOW**

我能用 `jcmd` 、 `jstat` 或 VisualVM 判断程序是否存在内存泄漏。 **SHOULD KNOW**

Java 后端开发完整自学教材 · 第一卷（下） Phase 2 阶段验收：Java 核心（Java Core）

## 实操验收任务

### 重要说明 验收规则

- **闭卷**：只查 JDK、Git、Maven 的官方文档与命令帮助，不看本书正文、不复制旧代码、不用 AI 生 成代码。
- **计时**：限时内完成且 ≥ 70 分为“通过”；超时不超过一半且 ≥ 70 分为“合格待复测”，一周后换 题重做；否则为“未通过”。
- **否决项**：出现任意一项即判为未通过。保存代码与真实输出以便复核。

### 任务 1　内存版订单中心（限时 120 分钟）

### 任务描述：创建 Maven 工程 `minimall-core` （Java 21，基础包 `com.example.minimall` ），不使用任何框

### 架，实现内存版的商品与订单核心模块，并用 `main` 方法（或你已会用的 JUnit）演示全部验收用例。

1. `Product` 封装 `id` 、 `name` 、 `price` （ `BigDecimal` ）、 `stock` 、 `status` ，价格必须大于 0、库存不能为

### 负； `OrderStatus` 枚举用 `canTransitionTo` 只允许本书约定的流转。

2. 泛型仓储 `InMemoryRepository<T extends Identifiable<ID>, ID>` ， `findById` 返回 `Optional<T>` 。
3. `OrderService.placeOrder(Long userId, List<OrderItemRequest> items)` ：商品不存在抛

### `ProductNotFoundException` ，库存不足抛 `InsufficientStockException` ，二者继承 `BusinessException` 并携带 `ErrorCode` ； `cancel(String orderNo)` 只能取消待支付订单并恢复库存。

4. `OrderReport` 用 Stream 统计各状态订单数、已支付订单（ `PAID` 、 `SHIPPED` 、 `COMPLETED` ）的销售额、销

### 量 Top 3 商品和每个用户的消费额。

5. 判断支付超时（创建后 30 分钟未支付）的方法接收 `Instant now` 参数，便于用固定时间验证。

### 验收用例：

| **编号** | **场景** | **期望结果** |
| ---: | --- | --- |
| 1 | 正常下单 2 种商品 | 库存正确扣减，状态为 `PENDING_PAYMENT` ，金额精确到分 |
| 2 | 商品 id 不存在 | 抛 `ProductNotFoundException` ，消息包含该 id |
| 3 | 第 2 种商品库存不足 | 抛 `InsufficientStockException` ，第 1 种商品库存也不变 |
| 4 | 取消待支付订单；取消已支付订单 | 前者成功并恢复库存，后者被拒绝 |
| 5 | 生成统计报表 | 各项数字正确，销量相同时按商品 id 升序 |
| 6 | 100 个线程同时购买库存为 10 的商品 | 成功 10 次、失败 90 次、最终库存为 0 |
| 7 | 查询不存在的订单号 | 仓储返回 `Optional.empty()` ，服务层转换为业务异常 |
| 8 | 创建后第 29 分钟与第 31 分钟判断超时 | 分别返回 false 与 true |

**评分要点（满分 100）**：业务正确性 40 分（每个用例 5 分）；面向对象设计 15 分；集合、泛型与 Stream 15 分（不在 `map` 中修改外部状态）；异常设计 10 分；并发安全 10 分（锁覆盖“检查库存 + 扣减”，能说 明锁粒度的代价）；工程规范 10 分（ `mvn package` 成功，包结构与命名清晰）。**否决项**：金额使用 `double` ；用例 6 出现超卖；存在空的 `catch` 块。

Java 后端开发完整自学教材 · 第一卷（下） Phase 2 阶段验收：Java 核心（Java Core）

### 任务 2　Git 与 Maven 协作演练（限时 45 分钟）

**任务描述**：把任务 1 的工程当作团队项目。你一人扮演两名开发者，完成一次包含冲突与撤销的协作，并用 Maven 管理新依赖。

1. 初始化仓库， `.gitignore` 至少忽略 `target/` 、 `.idea/` 、 `*.iml` 、 `*.log` ，推送到 GitHub 的 `main` 。
2. 拉出 `feature/order-report` 与 `feature/order-cancel` ，都修改 `OrderService` 中同一方法附近的代码；

先后合并到 `main` ，手动解决冲突，合并后 `mvn package` 仍然成功。所有提交使用 Conventional Commits 格式。

3. 故意推送一个含假密钥的 `secret.properties` ，再取消跟踪并加入 `.gitignore` ，写出真实项目中还必须 做什么。
4. 用 `git revert` 撤销一个已推送的提交；执行一次 `git reset --hard HEAD~1` ，再用 `git reflog` 找回提

交。

5. 引入 `jackson-databind` 把报表输出为 JSON；执行 `mvn dependency:tree -`

`Dincludes=com.fasterxml.jackson.core` ，说明 `jackson-core` 由谁引入、属于什么范围。

6. 发起 Pull Request，按 Code Review 清单给自己写至少 3 条评审意见并完成修改。

**验收标准**： `git log --oneline --graph --all` 能看出两个功能分支和一次带冲突的合并；当前版本中没有 `secret.properties` ；找回的提交位于某个分支上；PR 页面有评审记录。

**评分要点（满分 100）**：分支与合并 25 分；冲突解决 20 分；撤销与找回 20 分；提交信息与 `.gitignore` 10 分；依赖分析 15 分；PR 与评审 10 分。**否决项**：对 `main` 强制推送；把 `target/` 提交进仓库。

### 任务 3　死锁诊断与修复（限时 30 分钟）

**任务描述**：写一个账户互相转账的程序，两个线程分别循环执行 A → B 与 B → A 转账，每次先锁转出账户、 再锁转入账户，直到程序卡住。然后：

1. 用 `jps -l` 找到进程号，用 `jstack <pid>` 导出线程栈，找到 `Found one Java-level deadlock` 段落，标 出两个线程各自持有和等待的锁。
2. 用“按账户 id 固定加锁顺序”修复：执行 10 万次转账不再卡住，余额总和保持不变。
3. 再用带超时的 `ReentrantLock.tryLock` 写出第二种修复，比较两种方案。

**验收标准**：提交线程栈关键片段与两种修复代码，能说明死锁的四个必要条件分别被哪种方案破坏。

**评分要点（满分 100）**：复现死锁 20 分；线程栈分析 30 分；固定顺序修复 25 分； `tryLock` 方案与比较 15 分；必要条件的解释 10 分。**否决项**：用 `Thread.sleep` 错开线程来“规避”死锁。

## 概念自测

1. 重写与重载有什么区别？把 `equals(Object o)` 写成 `equals(Order o)` 会造成什么后果？
2. 抽象类和接口应该如何选择？
3. `ArrayList` 与 `LinkedList` 的随机访问和中间插入复杂度各是多少？为什么实际几乎总选 `ArrayList` ？
4. HashMap 为什么用 `(n - 1) & hash` 计算下标？这与容量必须是 2 的幂有什么关系？
5. `List<Integer>` 能传给参数类型为 `List<Number>` 的方法吗？如果方法只读取元素求和，签名应该怎么 写？

Java 后端开发完整自学教材 · 第一卷（下） Phase 2 阶段验收：Java 核心（Java Core）

6. checked 异常与 unchecked 异常有什么区别？为什么业务异常通常继承 RuntimeException ？
7. orElse 与 orElseGet 有什么区别？什么时候这个差别会造成 bug？
8. 用 @Retention(RetentionPolicy.SOURCE) 声明的注解，运行时能通过反射读到吗？
9. volatile 能保证 count++ 线程安全吗？为什么？

10. 向 ThreadPoolExecutor 提交任务时，核心线程、工作队列、最大线程与拒绝策略按什么顺序起作用？为 什么不推荐 Executors.newFixedThreadPool ？
11. LocalDateTime 与 Instant 有什么区别？为什么建议存储和传输统一使用 UTC？
12. git reset --hard 与 git revert 有什么区别？已推送到共享分支的提交该用哪个撤销？
13. Maven 遇到同一依赖的多个版本时按什么规则仲裁？ \<dependencyManagement\> 与 \<dependencies\> 有什

### 么区别？

# 调试自测

### 每题先写出排查思路（可能原因 → 验证方法 → 根本原因 → 修复），再对照参考答案。

## 调试自测 1　清理购物车时抛出 ConcurrentModificationException

**CartCleaner.java** **Java**

import java.util.ArrayList; import java.util.List;

public class CartCleaner { record CartItem(long productId, String name, int quantity) { }

 public static void main(String\[\] args) { List\<CartItem\> items = new ArrayList\<\>(List.of(

 new CartItem(1001L, "机械键盘", 0), new CartItem(1002L, "USB-C 数据线", 3),

 new CartItem(1003L, "鼠标垫", 2))); removeEmpty(items);

 System.out.println(items); }

 static void removeEmpty(List\<CartItem\> items) { for (CartItem item : items) {

 if (item.quantity() == 0) { items.remove(item);

 } }

 } }

Exception in thread "main" java.util.ConcurrentModificationException at java.base/java.util.ArrayList$Itr.checkForComodification(ArrayList.java:1095) at java.base/java.util.ArrayList$Itr.next(ArrayList.java:1049) at CartCleaner.removeEmpty(CartCleaner.java:17)

at CartCleaner.main(CartCleaner.java:12)

| Java 后端开发完整自学教材 · 第一卷（下） | Phase 2 阶段验收：Java 核心（Java Core） |
| --- | --- |
| **调试自测 2　建立商品索引时报 Duplicate key** |  |
| **ProductIndex.java** | **Java** |

import java.util.List; import java.util.Map;

import java.util.stream.Collectors;

public class ProductIndex { record Product(Long id, String name) { }

 public static void main(String\[\] args) { List\<Product\> products = List.of(

 new Product(1001L, "机械键盘"), new Product(1002L, "鼠标垫"),

 new Product(1001L, "机械键盘（新款）")); Map\<Long, String\> names = products.stream()

 .collect(Collectors.toMap(Product::id, Product::name)); System.out.println(names);

 } }

Exception in thread "main" java.lang.IllegalStateException: Duplicate key 1001 (attempted merging values 机 械键盘 and 机械键盘（新款）)

at java.base/java.util.stream.Collectors.duplicateKeyException(Collectors.java:135) at java.base/java.util.stream.Collectors.lambda$uniqKeysMapAccumulator$1(Collectors.java:182) ...

at java.base/java.util.stream.ReferencePipeline.collect(ReferencePipeline.java:682) at ProductIndex.main(ProductIndex.java:14)

## 调试自测 3　推送代码被拒绝

### 现象：在 main 上提交后执行 git push origin main ，输出如下。

To github.com:yourname/minimall-core.git ! \[rejected\] main -\> main (fetch first)

error: failed to push some refs to 'github.com:yourname/minimall-core.git' hint: Updates were rejected because the remote contains work that you do not hint: have locally. This is usually caused by another repository pushing to hint: the same ref. If you want to integrate the remote changes, use hint: 'git pull' before pushing again.

hint: See the 'Note about fast-forwards' in 'git push --help' for details.

# 自评量表

| **能力维度** | **入门（1 分）** | **合格（2 分）** | **熟练（3 分）** |
| --- | --- | --- | --- |
| 面向对象建模 | 能写类和 getter/setter | 能用封装、接口、枚举、record 表达规则 | 能权衡继承与组合，设计易扩展的模块 |
| 集合与泛型 | 会用 List 与 Map 常用方法 | 能按复杂度选集合，正确实现equals/hashCode | 能讲清 HashMap 原理，读懂框架泛型签名 |
| 异常、空值与时间 | 能写 try-catch | 能设计业务异常，正确使用 Optional与 java.time | 能从多层 Caused by 定位根因 |

Java 后端开发完整自学教材 · 第一卷（下） Phase 2 阶段验收：Java 核心（Java Core）

| **能力维度** | **入门（1 分）** | **合格（2 分）** | **熟练（3 分）** |
| --- | --- | --- | --- |
| 函数式与Stream | 能看懂 Lambda | 能用 Stream 完成转换、分组与统计 | 能判断何时不用 Stream |
| 注解、反射与JVM | 知道注解是什么 | 能用反射读注解，画出 JVM 内存区域 | 能用 JDK 工具分析内存与线程问题 |
| 并发 | 知道线程是什么 | 能修复竞态条件，正确配置线程池 | 能定位死锁，解释 CAS 与ThreadLocal 风险 |
| Git 与 Maven | 会 commit、push、mvnpackage | 能处理分支、冲突与 PR，读懂pom.xml | 能安全撤销与找回提交，排查依赖冲突 |

### 打分方法：每个维度记 1～3 分，“合格”和“熟练”必须有证据；7 个维度都不低于 2 分即达到本阶段要 求。

## 未通过怎么办

| **常见短板** | **回到哪里** | **补救练习** |
| --- | --- | --- |
| 封装与不变式薄弱 | 第 7 章 7.4、7.10 | 重写 `Product` 与 `Cart` ，为每个不变式写一个触发异常的演示 |
| 多态与接口用不好 | 第 8 章 8.3、8.5、8.11 | 重做第 8 章迷你项目，新增支付方式只允许新增一个类 |
| HashMap 原理讲不清 | 第 9 章 9.8、9.9 | 手画 put 流程；把只重写 equals 的对象放入 HashSet 观察结果 |
| 泛型签名看不懂 | 第 10 章 10.6、10.7 | 为仓储增加 `saveAll(Collection<? extends T>)` 并解释签名 |
| 异常处理混乱 | 第 11 章 11.7–11.10 | 为每个异常写出“谁抛出、谁处理、用户看到什么” |
| Stream 写不出或滥用 | 第 12 章 12.7、12.12 | 用循环和 Stream 各写一遍订单报表，比较可读性 |
| 时间或空值出错 | 第 13 章 13.3、13.11 | 重做第 13 章迷你项目，用固定的 `Instant` 验证结果 |
| 注解、反射或JVM 讲不清 | 第 14 章 14.6、14.7、14.10；第 15 章 15.4、15.6、15.8 | 重做第 14 章迷你 IoC 容器和第 15 章“最近浏览”内存泄漏侦探，边做边讲“扫描 → 反射读注解 → 执行”与 GC Roots |
| 并发概念模糊 | 第 16 章 16.4、16.9、16.11 | 重做第 16 章抢购模拟器，再用 jstack 分析一次死锁 |
| Git 或 Maven 不熟 | 第 17 章 17.14；第 18 章18.7、18.14 | 按 17.14 的命令序列完整演练；为 pom.xml 每一段写注释 |

## 进入下一阶段的条件

1. 能力清单中 15 条 MUST 全部打勾，且每条都有证据。
2. 3 个实操任务均为“通过”，或“合格待复测”且已完成复测。
3. 概念自测 13 题至少答对 11 题，答错的题回到对应章节重学后重答。
4. 调试自测 3 题都能写出完整的排查思路，自评量表中没有 1 分的维度。

Java 后端开发完整自学教材 · 第一卷（下） Phase 2 阶段验收：Java 核心（Java Core）

**知识连接** **与 Phase 3 的知识连接**

- 集合与 Stream 的分组统计 → 第 20、21 章用 `GROUP BY` 与 `JOIN` 在数据库中完成同样的工作。
- 异常链与 try-with-resources → 第 25 章 JDBC 的资源管理与 `SQLException` 转换。
- 竞态条件与锁 → 第 23 章事务、隔离级别与“丢失更新”。

数据持久化与协议**Phase 3 数据库与 Web 基础** 框架化 **Phase 2 Java 核心**

表设计、SQL、索引、事务、JDBC、 对象、集合、异常、并发与工程工具

HTTP、REST

**Phase 4 Spring 后端开发**

IoC、Spring Boot、MyBatis、REST API

## 参考答案

### 概念自测答案

1. 重写是子类重新实现父类中签名相同的方法，运行时动态绑定；重载是方法名相同、参数不同，编译期选 择。 `equals(Order o)` 是重载， `HashSet` 调用的仍是 `equals(Object)` ，去重失效；加上 `@Override` 能让 编译器发现错误。
2. 需要共享字段、部分实现或流程骨架时用抽象类；表达“能做什么”的契约、需要多实现时用接口，默认 优先接口。
3. ArrayList 随机访问 O(1)、中间插入 O(n)；LinkedList 随机访问 O(n)，插入虽是 O(1) 但定位要 O(n)。 ArrayList 内存连续、缓存友好，而后端以遍历和按下标读取为主。
4. 容量是 2 的幂时， `n - 1` 是低位全 1 的掩码， `(n - 1) & hash` 相当于对 n 取模但更快，结果总在 0 到 `n - 1` 之间（hash 为负时 `hash % n` 会得到负数）；hash 的每个低位都参与运算，每个桶都可能被用 到，分布更均匀；扩容翻倍时元素要么原位不动，要么移到“原位置 + 旧容量”。
5. 不能，泛型不是协变的，否则可以往其中放入 `Double` 。只读求和应写成 `List<? extends Number>` （PECS：生产者用 extends）。
6. checked 异常必须在编译期显式处理，unchecked 异常不强制。业务异常通常无法就地恢复，用 unchecked 可以直接传到统一处理的边界（第 35 章）；Spring 事务默认也只对 RuntimeException 和 Error 回滚（第 39 章）。
7. `orElse(x)` 的参数总会先被计算， `orElseGet` 只在为空时调用。参数是查数据库、发短信这类调用时， `orElse` 会让它在有值时也执行。
8. 不能。SOURCE 级注解编译后即被丢弃，运行时只能读到 `RUNTIME` 级注解。
9. 不能。 `volatile` 只保证可见性和有序性， `count++` 是“读 → 改 → 写”三步，仍可能丢失更新；需要 `synchronized` 、 `AtomicInteger` 或 `LongAdder` 。

10. 先用核心线程，满了进入队列，队列满了再创建非核心线程，都满了执行拒绝策略。 `newFixedThreadPool` 使用无界队列，任务堆积会耗尽内存。
11. `LocalDateTime` 不带时区，不能确定时间线上的一个点； `Instant` 是 UTC 时间线上的瞬间。统一用 UTC 可避免各方时区不同造成的“差 8 小时”，展示时再转换。

Java 后端开发完整自学教材 · 第一卷（下） Phase 2 阶段验收：Java 核心（Java Core）

12. `reset --hard` 移动分支指针并丢弃之后的提交，会改写历史； `revert` 新建一个反向提交，不改写历史。 共享分支用 `revert` ；误用 `reset --hard` 后可从 `reflog` 找回。
13. 路径最短者优先，路径相同时先声明者优先。 `<dependencyManagement>` 只声明版本，不引入依赖；

`<dependencies>` 中的依赖才会加入类路径。

### 调试自测答案

**调试自测 1**

**可能原因（Possible Causes）**：1. 增强 for 循环遍历时直接调用了集合的 `remove` ；2. 另一个线程同时修改 了集合。

**排查过程（Investigation）**：栈顶的 `ArrayList$Itr.next` 与 `checkForComodification` 说明异常发生在迭

代器取下一个元素时；第一行自己的代码 `CartCleaner.java:17` 是 for 语句，循环体中有 `items.remove(item)` 。

**根本原因（Root Cause）**：增强 for 底层使用迭代器。 `remove` 修改了集合的 `modCount` ，迭代器的 `expectedModCount` 没有同步，下一次 `next()` 检测到不一致后快速失败。

**修复（Fix）**：

**Java**

```
static void removeEmpty(List<CartItem> items) {    items.removeIf(item -> item.quantity() == 0);
}
```

**预防（Prevention）**：遍历时用 `removeIf` 或 `Iterator.remove()` 删除元素。注意这个 bug 很隐蔽：如果 被删的恰好是倒数第二个元素，循环会提前结束而不报错，最后一个元素根本没被检查。

**调试自测 2**

**可能原因（Possible Causes）**：数据中存在重复 key，而两参数的 `toMap` 不允许重复。

**排查过程（Investigation）**：消息已给出冲突的 key 与两个值；第一行自己的代码 `ProductIndex.java:14` 是 `toMap` 调用。再检查数据源，确认重复来自重复导入、JOIN 产生的重复行，还是同一商品的新旧版本。 **根本原因（Root Cause）**：代码假设 id 唯一，数据却不满足这个假设。

**修复（Fix）**：脏数据应在源头去重；如果业务允许重复且以后者为准，就显式给出合并函数：

**Java**

```
Map<Long, String> names = products.stream()
    .collect(Collectors.toMap(Product::id, Product::name, (oldName, newName) -> newName));
```

**预防（Prevention）**：使用 `toMap` 前确认 key 唯一；需要“一对多”时改用 `groupingBy` 。

**调试自测 3**

**可能原因（Possible Causes）**：同事已向远程 `main` 推送了新提交，本地分支落后于远程。

**排查过程（Investigation）**： `git fetch origin` 后用 `git status` 或 `git log --oneline --graph --all`

查看本地与 `origin/main` 是否分叉，用 `git log HEAD..origin/main` 查看远程多出的提交。

Java 后端开发完整自学教材 · 第一卷（下） Phase 2 阶段验收：Java 核心（Java Core）

**根本原因（Root Cause）**：推送默认只允许快进。直接推送会覆盖别人的工作，所以被拒绝。

**修复（Fix）**： `git pull --rebase origin main` （或 `git pull` 产生合并提交），解决冲突并确认构建通过后

再推送。

**预防（Prevention）**：开始工作前和推送前先同步；在功能分支上开发并通过 PR 合并；不要用 `git push -` `-force` 覆盖共享分支。

---

[^7]: 

[^8]: 

[^9]: 

[^11]: 

[^16]: 

[^19]: 

[^22]: 

[^23]: 

[^27]: 

[^28]: 

[^30]: 

[^31]: 

[^36]: 

[^38]: 

[^39]: 

[^41]: 

[^43]: 

[^44]: 

[^46]: 

[^50]: 

[^51]: 

[^56]: 

[^60]: 

[^61]: 

[^62]: 

[^63]: 

[^64]: 

[^65]: 

[^66]: 

[^202]: `6-01-31`

[^202]: `6-03-28 2026-03-31`

[^202]: `5-02-28`

[^28]: 

[^202]: `7-01-01T00:00` `0`

[^67]: 

[^68]: 

[^69]: 

[^70]: 

[^71]: 

[^72]: 

[^73]: 

[^75]: 

[^77]: 

[^78]: 

[^80]: 

[^82]: 

[^83]: 

[^85]: 

[^86]: 

[^87]: 

[^88]: 

[^91]: 

[^93]: 

[^94]: 

[^101]: 

[^102]: 

[^106]: 

[^110]: 

[^115]: 

[^117]: 

[^123]: 

[^131]: 

[^133]: 

[^134]: 

[^135]: 

[^136]: 

[^137]: 

[^138]: 

[^142]: 

[^144]: 

[^145]: 

[^146]: 

[^147]: 

[^149]: 

[^151]: 

[^154]: 

[^155]: 

[^156]: 

[^157]: 

[^158]: 

[^159]: 

[^160]: 

[^161]: 

[^162]: 

[^163]: 

[^164]: 

[^165]: 

[^169]: 

[^171]: 

[^176]: 

[^177]: 

[^178]: 

[^20]: `:14:44    RecentViewLeakApp.lambda$recordView$0(Long)                           18.5 s     3.8 MB`

[^20]: `:14:59    RecentViewLeakApp.main(String[])                                      4.00 s    63.0 MB`

[^20]: `:14:59    RecentViewLeakApp.recordView(Long, Long)                              3.49 s    63.0 MB`

[^185]: 

[^186]: 

[^187]: 

[^189]: 

[^196]: 

[^197]: 

[^198]: 

[^199]: 

[^200]: 

[^201]: 

[^205]: 

[^206]: 

[^207]: 

[^209]: 

[^212]: 

[^215]: 

[^219]: 

[^220]: 

[^221]: 

[^223]: 

[^224]: 

[^227]: 

[^228]: 

[^231]: 

[^232]: 

[^233]: 

[^238]: 

[^240]: 

[^241]: 

[^242]: 

[^245]: 

[^246]: 

[^252]: 

[^258]: 

[^259]: 

[^262]: 

[^263]: 

[^265]: 

[^268]: 

[^276]: 

[^280]: 

[^281]: 

[^282]: 

[^283]: 

[^284]: 

[^285]: 

[^286]: 

[^287]: 

[^288]: 

[^292]: 

[^293]: 

[^294]: 

[^295]: 

[^296]: 

[^297]: 

[^23]: ffd0f 8ec50b0 baac350 chore: 初始化 parent feat(order): parent docs: README 分支 main HEAD MiniMall 项目 新增 isCancellable 补充环境要求

[^298]: 

[^299]: 

[^301]: 

[^302]: 

[^309]: 

[^318]: 

[^320]: 

[^323]: 

[^325]: 

[^326]: 

[^327]: 

[^331]: 

[^332]: 

[^333]: 

[^334]: 

[^335]: 

[^337]: 

[^338]: 

[^343]: 

[^344]: 

[^346]: 

[^347]: 

[^348]: 

[^349]: 

[^350]: 

[^351]: 

[^352]: 

[^356]: 

[^357]: 

[^358]: 

[^360]: 

[^361]: 

[^362]: 

[^364]: 

[^365]: 

[^367]: 

[^371]: 

[^372]: 

[^374]: 

[^376]: 

[^378]: 

[^380]: 

[^381]: 

[^384]: 

[^389]: 

[^392]: 

[^394]: 

[^395]: 

[^396]: 

[^397]: 

[^400]: 

[^406]: 

[^410]: 

[^411]: 

[^414]: 

[^418]: 

[^419]: 

[^420]: 

[^421]: 

[^422]: 

[^423]: 

[^426]: 

[^427]: 

[^429]: 

[^433]: 

[^434]: 

[^435]: 
