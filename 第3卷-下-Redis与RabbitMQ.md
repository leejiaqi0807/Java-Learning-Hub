### JAVA BACKEND DEVELOPMENT

# Java 后端开发完整自学教材

## 从 0 到 1 · 系统 · 深入 · 就业导向

## 第三卷 · 下册　VOLUME 3-B

# 中间件：Redis 与 RabbitMQ

### _Middleware: Redis & RabbitMQ_

### 本卷内容：Redis 数据结构 · 缓存设计与缓存问题 · 分布式锁 · RabbitMQ 模型 · 可靠投递、

### 重试、死信与幂等

**Client · Browser / App**

**Controller · Spring MVC**

**Service · Business Logic**

**Mapper · MyBatis**

**MySQL · Redis · RabbitMQ**

JDK 21 · Spring Boot 3.5 · MySQL 8.4 · Redis 7.4 · RabbitMQ 4.1 · Docker 2026 版

# Java 后端开发完整自学教材 · 第三卷（下） 目录

# [目录](#java-后端开发完整自学教材--第三卷下-目录)

| [**全书总目录（全五卷结构）**](#java-后端开发完整自学教材--第三卷下-全书总目录) | [**4**](#java-后端开发完整自学教材--第三卷下-全书总目录) |
| --- | ---: |
| [**PHASE 6 · 中间件（Middleware）**](#phase-6) | [**7**](#phase-6) |
| [**第 44 章　Redis 基础：数据结构与核心原理**](#第-44-章) | [**8**](#第-44-章) |
| [44.1 Redis 是什么](#441-redis-是什么-must-know) | [9](#441-redis-是什么-must-know) |
| [44.2 Redis 为什么快](#442-redis-为什么快-must-know) | [11](#442-redis-为什么快-must-know) |
| [44.3 安装与连接](#443-安装与连接-must-know) | [14](#443-安装与连接-must-know) |
| [44.4 通用命令](#4434-图形化客户端-should-know) | [16](#4434-图形化客户端-should-know) |
| [44.5 String：字符串](#4444-其他常用通用命令-should-know) | [18](#4444-其他常用通用命令-should-know) |
| [44.6 Hash：哈希](#446-hash哈希-must-know) | [23](#446-hash哈希-must-know) |
| [44.7 List：列表](#修复fix详情缓存保持-minimallproduct15-不变统计功能按-4410-节的规范加上表示用途的-一段并统一由-rediskeys-生成) | [27](#修复fix详情缓存保持-minimallproduct15-不变统计功能按-4410-节的规范加上表示用途的-一段并统一由-rediskeys-生成) |
| [44.8 Set：集合](#4473-简单队列及其局限-should-know) | [28](#4473-简单队列及其局限-should-know) |
| [44.9 Sorted Set：有序集合](#4483-底层编码intsetlistpack-与-hashtable-advanced) | [30](#4483-底层编码intsetlistpack-与-hashtable-advanced) |
| [44.10 Key 设计规范](#4494-底层编码listpack-与跳表-advanced) | [32](#4494-底层编码listpack-与跳表-advanced) |
| 44.11 过期与淘汰 | 35 |
| [44.12 持久化：RDB 与 AOF](#4412-持久化rdb-与-aof-should-know) | [37](#4412-持久化rdb-与-aof-should-know) |
| [44.13 高可用简介：主从、哨兵与集群](#4413-高可用简介主从哨兵与集群-advanced) | [39](#4413-高可用简介主从哨兵与集群-advanced) |
| [44.14 其他能力](#4414-其他能力-should-know) | [41](#4414-其他能力-should-know) |
| [44.15 Spring Boot 整合 Redis](#4415-spring-boot-整合-redis-must-know) | [45](#4415-spring-boot-整合-redis-must-know) |
| [44.16 后端实战：验证码、浏览计数与热销榜](#4416-后端实战验证码浏览计数与热销榜-must-know) | [53](#4416-后端实战验证码浏览计数与热销榜-must-know) |

| [本章练习 59](#4417-本章练习) · [迷你项目 61](#五实践任务) · [面试题 63](#4419-面试题) · [本章小结 66](#4420-本章小结) · | [掌握检查清单 67](#4421-掌握检查清单mastery-checklist) · [练习答案与解析 67](#4421-掌握检查清单mastery-checklist) |  |
| --- | --- | ---: |
| [**第 45 章　Redis 实战：缓存设计、缓存问题与分布式锁**](#第-45-章) |  | [**71**](#第-45-章) |
| [45.1 为什么 MySQL 和 Redis 一起使用](#451-为什么-mysql-和-redis-一起使用-must-know) |  | [72](#451-为什么-mysql-和-redis-一起使用-must-know) |
| [45.2 缓存读写流程](#452-缓存读写流程-must-know) |  | [74](#452-缓存读写流程-must-know) |
| [45.3 Cache Aside 模式](#453-cache-aside-模式-must-know) |  | [75](#453-cache-aside-模式-must-know) |
| [45.4 TTL 设计与缓存失效](#redis-不认识你的表结构无法替你读穿或写穿-mysql所以这个组合几乎总是-cache-asidewrite) |  | [79](#redis-不认识你的表结构无法替你读穿或写穿-mysql所以这个组合几乎总是-cache-asidewrite) |
| [45.5 Spring Cache 抽象](#455-spring-cache-抽象-must-know) |  | [82](#455-spring-cache-抽象-must-know) |
| [45.6 手写 Cache Aside 与 @Cacheable 的取舍](#456-手写-cache-aside-与-cacheable-的取舍-must-know) |  | [89](#456-手写-cache-aside-与-cacheable-的取舍-must-know) |
| [45.7 缓存穿透 Cache Penetration](#457-缓存穿透-cache-penetration-must-know) |  | [90](#457-缓存穿透-cache-penetration-must-know) |
| [45.8 缓存击穿 Cache Breakdown](#458-缓存击穿-cache-breakdown-must-know) |  | [93](#458-缓存击穿-cache-breakdown-must-know) |
| [45.9 缓存雪崩 Cache Avalanche](#459-缓存雪崩-cache-avalanche-must-know) |  | [97](#459-缓存雪崩-cache-avalanche-must-know) |
| [45.10 缓存与数据库的一致性](#4510-缓存与数据库的一致性-must-know) |  | [98](#4510-缓存与数据库的一致性-must-know) |
| [45.11 分布式锁](#4511-分布式锁-must-know) |  | [102](#4511-分布式锁-must-know) |
| [45.12 基于 Redis 的限流](#4512-基于-redis-的限流-should-know) |  | [111](#4512-基于-redis-的限流-should-know) |
| [45.13 Redis 挂了怎么办](#45123-限流放在哪里) |  | [113](#45123-限流放在哪里) |
| [45.14 Spring Boot + Redis 实战：商品详情与库存预扣](#控-redis-的延迟错误率与内存第-54-章redis-恢复后缓存是冷的要预热逐步放开限流否则恢复-的那一刻又是一次雪崩) |  | [116](#控-redis-的延迟错误率与内存第-54-章redis-恢复后缓存是冷的要预热逐步放开限流否则恢复-的那一刻又是一次雪崩) |
| [45.15 多级缓存：Caffeine + Redis](#两点必须牢记mysql-的条件更新仍然是最终的扣减redis-只是挡在前面的筛子redis-中的库存可能因-为宕机主从切换或归还失败而与数据库不一致所以要有定时对账以数据库为准修正-redis第-60-章的-秒杀系统设计会继续展开) |  | [121](#两点必须牢记mysql-的条件更新仍然是最终的扣减redis-只是挡在前面的筛子redis-中的库存可能因-为宕机主从切换或归还失败而与数据库不一致所以要有定时对账以数据库为准修正-redis第-60-章的-秒杀系统设计会继续展开) |
| [本章练习 123](#4516-本章练习) · [迷你项目 125](#五实践任务-1) · [面试题 128](#实现步骤提示-1) · [本章小结 132](#4519-本章小结) · | [掌握检查清单 133](#4520-掌握检查清单mastery-checklist) · [练习答案与解析](#4520-掌握检查清单mastery-checklist) | [ 133](#4520-掌握检查清单mastery-checklist) |
| [**第 46 章　RabbitMQ 基础：消息队列模型与交换机**](#第-46-章) |  | [**137**](#第-46-章) |
| [46.1 为什么需要消息队列](#461-为什么需要消息队列-must-know) |  | [138](#461-为什么需要消息队列-must-know) |
| [46.2 消息队列的三大作用与代价](#462-消息队列的三大作用与代价-must-know) |  | [142](#462-消息队列的三大作用与代价-must-know) |
| [46.3 AMQP 模型：一条消息怎样从生产者走到消费者](#4632-核心角色从生产者到消费者-must-know) |  | [145](#4632-核心角色从生产者到消费者-must-know) |
| [46.4 安装 RabbitMQ 与管理界面](#464-安装-rabbitmq-与管理界面-must-know) |  | [149](#464-安装-rabbitmq-与管理界面-must-know) |
| [46.5 四种交换机](#465-四种交换机-must-know) |  | [155](#465-四种交换机-must-know) |

| Java 后端开发完整自学教材 · 第三卷（下） | 目录 |
| --- | ---: |
| [46.6 Spring Boot 整合 RabbitMQ](#466-spring-boot-整合-rabbitmq-must-know) | [160](#466-spring-boot-整合-rabbitmq-must-know) |
| [46.7 四种消息模型](#467-四种消息模型-must-know) | [169](#467-四种消息模型-must-know) |
| [46.8 消息设计](#468-消息设计-must-know) | [175](#468-消息设计-must-know) |
| [46.9 RabbitMQ、Kafka 与 RocketMQ](#后果实体的所有字段包括-updatedat-这类内部字段以及以后为了别的需求加上的字段都成了对-外契约任何一次重构实体都可能让所有消费者出错消费者还得引用订单服务的实体类这和第-32-章-327-节不要把实体直接返回给前端是同一个道理) | [178](#后果实体的所有字段包括-updatedat-这类内部字段以及以后为了别的需求加上的字段都成了对-外契约任何一次重构实体都可能让所有消费者出错消费者还得引用订单服务的实体类这和第-32-章-327-节不要把实体直接返回给前端是同一个道理) |
| [46.10 后端实战：订单创建事件 → 通知与积分](#4610-后端实战订单创建事件--通知与积分-must-know) | [179](#4610-后端实战订单创建事件--通知与积分-must-know) |
| [本章练习 184](#4611-本章练习) · [迷你项目 186](#五实践任务-2) · [面试题 188](#4613-面试题) · [本章小结 191](#4614-本章小结) · [掌握检查清单 192](#4615-掌握检查清单mastery-checklist) · [练习答案与解析](#4616-练习答案与解析) | [ 193](#4616-练习答案与解析) |
| [**第 47 章　RabbitMQ 实战：可靠投递、重试、死信与幂等消费**](#第-47-章) | [**197**](#第-47-章) |
| [47.1 消息可能在哪里丢失](#471-消息可能在哪里丢失-must-know) | [198](#471-消息可能在哪里丢失-must-know) |
| [47.2 生产者确认：Publisher Confirms 与 Returns](#472-生产者确认publisher-confirms-与-returns-must-know) | [200](#472-生产者确认publisher-confirms-与-returns-must-know) |
| [47.3 消息持久化：durable、persistent 与 quorum 队列](#473-消息持久化durablepersistent-与-quorum-队列-must-know) | [204](#473-消息持久化durablepersistent-与-quorum-队列-must-know) |
| [47.4 消费者确认：ACK 的三种结局](#474-消费者确认ack-的三种结局-must-know) | [207](#474-消费者确认ack-的三种结局-must-know) |
| [47.5 重试：本地重试与重新入队](#475-重试本地重试与重新入队-must-know) | [212](#475-重试本地重试与重新入队-must-know) |
| [47.6 死信队列 DLQ](#4755-只重试值得重试的错误) | [215](#4755-只重试值得重试的错误) |
| [47.7 延迟消息：订单 30 分钟未支付自动取消](#477-延迟消息订单-30-分钟未支付自动取消-must-know) | [221](#477-延迟消息订单-30-分钟未支付自动取消-must-know) |
| [47.8 重复消息与幂等消费](#4775-延迟消息插件简介与局限) | [225](#4775-延迟消息插件简介与局限) |
| [47.9 消息顺序性](#479-消息顺序性-should-know) | [230](#479-消息顺序性-should-know) |
| [47.10 事务与消息的一致性：AFTER\_COMMIT 与本地消息表](#4710-事务与消息的一致性after_commit-与本地消息表) | [231](#4710-事务与消息的一致性after_commit-与本地消息表) |
| [47.11 消息积压](#4711-消息积压-should-know) | [235](#4711-消息积压-should-know) |
| [47.12 失败处理全景：决策树与毒消息](#4712-失败处理全景决策树与毒消息-must-know) | [236](#4712-失败处理全景决策树与毒消息-must-know) |
| [47.13 Spring Boot 实战：订单超时取消与支付成功加积分](#4713-spring-boot-实战订单超时取消与支付成功加积分-must-know) | [238](#4713-spring-boot-实战订单超时取消与支付成功加积分-must-know) |
| [本章练习 244](#4714-本章练习) · [迷你项目 247](#五实践任务-3) · [面试题 249](#4716-面试题) · [本章小结 252](#场景-scenario-3) · [掌握检查清单 253](#4718-掌握检查清单mastery-checklist) · [练习答案与解析](#4719-练习答案与解析) | [ 254](#4719-练习答案与解析) |
| [**Phase 6 阶段验收：中间件（Middleware）**](#java-后端开发完整自学教材--第三卷下-phase-6-阶段验收中间件middleware) | [**259**](#java-后端开发完整自学教材--第三卷下-phase-6-阶段验收中间件middleware) |

# Java 后端开发完整自学教材 · 第三卷（下） 全书总目录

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

Java 后端开发完整自学教材 · 第三卷（下） 全书总目录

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

Java 后端开发完整自学教材 · 第三卷（下） 全书总目录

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

Java 后端开发完整自学教材 · 第三卷（下） Phase 6 · 中间件

# PHASE 6

# Phase 6　中间件

### _Middleware_

学习 Redis 缓存与分布式锁、RabbitMQ 消息队列，理解它们分别解决什么问题、如何与 MySQL 协同，以

及如何保证可靠性与一致性。

| **第 44 章** | Redis 基础：数据结构与核心原理 |
| --- | --- |
| **第 45 章** | Redis 实战：缓存设计、缓存问题与分布式锁 |
| **第 46 章** | RabbitMQ 基础：消息队列模型与交换机 |
| **第 47 章** | RabbitMQ 实战：可靠投递、重试、死信与幂等消费 |
| **验收** | Phase 6 阶段验收（Mastery Checkpoint） |

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**PHASE 6 · MIDDLEWARE · 中间件**

## 第 44 章

# Redis 基础：数据结构与核心原理

_Chapter 44 · Redis Fundamentals_

**本章学习目标**

- 解释 Redis 是什么、它与 MySQL 的分工，并能判断一个后端需求该不该引入 Redis。
- 说出 Redis“快”的四个原因，准确解释“单线程”的含义、Redis 6 引入的 I/O 线程，以及一条慢 命令为什么会拖慢所有客户端。
- 用 Docker 启动 Redis 7.4，用 redis-cli 熟练操作通用命令与 String、Hash、List、Set、Sorted Set 五种结构，并为验证码、计数、购物车、最新动态、标签、排行榜等场景选出合适的结构。
- 按“业务:对象:标识”设计 key，为每类 key 制定 TTL，识别大 key 与热 key；说出生产环境禁用 `KEYS` 的原因并改用 `SCAN` 。
- 解释过期删除、内存淘汰、RDB 与 AOF 持久化，以及主从复制、哨兵、集群各自解决什么问题。
- 比较 Pipeline、事务、Lua 脚本、Pub/Sub、Stream、Bitmap、HyperLogLog 的适用场景与局 限。
- 在 Spring Boot 3.5 中正确使用 `StringRedisTemplate` 与 `RedisTemplate` ，配置可读的序列化方 式，并独立排查连接失败、 `NOAUTH` 、 `WRONGTYPE` 、乱码 key、反序列化 `ClassCastException` 、key 不过期等故障。
- 实现并用 Mockito 测试短信验证码（过期与频率限制）、商品浏览计数和每日热销排行榜。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 3 章（内存与磁盘的速度差异）；第 9 章（哈希表、链表等数据结构）；第 14 章（序

列化：原生序列化的魔数 `AC ED` ，JSON 与“目标类型由谁决定”）；第 16 章（原子性与竞态条 件）；第 24 章（Cache Aside 预告：先优化 SQL，再用缓存锦上添花）；第 30–35 章（Spring Boot、Spring MVC 与统一异常处理）。

- **本章解决的问题**：当 MySQL 扛不住高频读写、多台服务器需要共享计数和临时状态、需要毫秒级的 排行榜时，后端应该用什么、怎么用，用错了会出什么事故。
- **后续应用**：第 45 章在本章基础上讲缓存设计、缓存穿透/击穿/雪崩、分布式锁与限流；回头看，第 41、42 章提到的 Token 黑名单与权限缓存也都建立在本章的 String + TTL 之上；第 47 章用 Redis 做消息去重；第 49 章用 Mockito 与 Testcontainers 测试 Redis 代码；第 51 章用 Docker Compose 编排 Redis；第 64 章 LearnHub 的课程缓存、热门排行与登录限流。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

### 44.1 Redis 是什么 MUST KNOW

### 44.1.1 一句话定义 MUST KNOW

Redis（Remote Dictionary Server，远程字典服务）是一个**把数据放在内存中的键值数据库（In-memory** **Key-Value Store）**。它作为一个独立的服务进程 `redis-server` 运行，默认监听 TCP 端口 6379；客户端 （命令行工具 `redis-cli` 、Java 程序里的 Lettuce 客户端）通过网络把命令发给它，它执行后把结果返回。 “键值”的意思是：每一份数据都有一个名字，叫键（key），通过 key 直接找到对应的值（value）。和第 9 章的 `HashMap` 很像，区别在于 Redis 的 value 不只是字符串，还可以是哈希表、列表、集合、有序集合等 **数据结构**，并且 Redis 为每种结构提供了专门的命令。所以 Redis 也常被称为“数据结构服务器（Data Structure Server）”。

**通俗理解** **收银台旁边的快取货架** MySQL 像商场的大仓库：什么都有、账目清楚，但每次取货都要走一趟。Redis 像收银台旁边的小货 架：只放最常被拿的东西，伸手就有；货架空间有限，店员下班断电时，货架上的东西会不会丢，要看 你有没有做“拍照存档”（持久化，44.12 节）。

回到技术上：Redis 把数据放在内存里，用 key 直接定位，单条命令在服务器内部通常只要微秒级；代 价是内存贵、容量有限，所以 Redis 里放的应该是热点数据、可以重建的数据，或者天生就适合放在内 存里的临时数据。

### 44.1.2 为什么后端需要 Redis MUST KNOW

先看 MiniMall 在用户量增长后会遇到的几个真实问题：

1. **MySQL 读压力过大**。商品详情页每秒被打开几千次，每次都执行同样的 SQL，同样的几百行数据被反复 读取。第 24 章说过，SQL 优化到位以后，下一步就是把结果放进内存缓存，这是第 45 章的主题。
2. **高频计数**。每打开一次商品详情就让浏览量加 1。如果写成 `UPDATE products SET views = views + 1` `WHERE id = 15` ，每次都要写日志、加行锁（第 23 章），热门商品的这一行会成为锁竞争的热点。Redis 的 `INCR` 是原子操作，微秒级完成。
3. **排行榜**。“今日热销前 10 名”如果每次都 `GROUP BY` 再 `ORDER BY` 销量，数据量一大就很慢。Redis 的 有序集合在写入时就按分数排好序，取前 10 名几乎不花时间。
4. **带有效期的临时数据**。短信验证码 5 分钟后作废、登录失败次数 15 分钟后清零、退出登录的 Token 在剩 余有效期内拉黑。放在 MySQL 里要自己写定时任务清理；Redis 的每个 key 都可以设置**过期时间** **（TTL，Time To Live）**，到期自动删除。
5. **多台服务器共享状态**。第 7、16 章强调过：静态变量和 `AtomicLong` 只在一个 JVM 里有效。MiniMall 部 署 3 个实例时，需要一个所有实例都能访问、读写又足够快的“公共内存”。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

Redis MiniMall 实例 1 验证码 · 计数 · 排行 · 缓存

客户端 负载均衡

浏览器 / App MiniMall 实例 2 MySQL

订单 · 商品 · 用户（真相来源）

这张图是本章的基本架构：每个应用实例都无状态，需要共享的、高频的、临时的数据放 Redis，必须长期可 靠保存的数据放 MySQL。

### 44.1.3 Redis 与 MySQL：分工而不是替代 MUST KNOW

| **对比项** | **MySQL** | **Redis** |
| --- | --- | --- |
| 数据位置 | 磁盘为主，Buffer Pool 缓存热点页 | 内存为主，可选持久化到磁盘 |
| 数据模型 | 表、行、列，用 SQL 查询 | key → 数据结构，用命令操作 |
| 查询能力 | 任意条件、JOIN、聚合 | 只能按 key 访问，没有 SQL |
| 事务 | 完整 ACID | 单条命令原子；事务不能回滚 |
| 容量 | 可到 TB 级 | 受内存限制，通常 GB 级 |
| 典型延迟 | 毫秒级 | 亚毫秒级，主要是网络往返 |
| 适合的数据 | 订单、账户、商品等核心数据 | 热点数据、计数、排行、临时状态 |

一句话总结：**MySQL 是真相来源（Source of Truth），Redis 是加速器和协调者**。订单写进 MySQL 才算 真正成立；Redis 里的数据即使开启了持久化，也可能因为宕机或主从切换丢失最近一小段写入（44.12、

44.13 节）。

**开发者思维** **什么时候不该引入 Redis？**

- **数据必须绝对可靠**：订单、支付流水、账户余额以 MySQL 为准，不能只存在 Redis 里。
- **访问量很小**：一个日活几百人的内部系统，MySQL 完全够用。多一个 Redis，就多一个要部署、监 控、备份、排障的组件，还要处理两边数据不一致的问题。
- **慢的根因是 SQL**：缺索引、写法差的 SQL 应该回到第 22–24 章解决。缓存只是把慢查询藏起来， 缓存过期的那一刻问题会原样出现。
- **只想要一个本地缓存**：单实例部署、数据量小、允许多个实例之间短暂不一致时，进程内缓存（如 Caffeine，第 45 章）更简单，也没有网络开销。

引入任何中间件之前，先回答三个问题：它解决的具体问题是什么？不用它的代价是什么？它挂了系统 会怎样？第 45 章会把第三个问题展开成完整的降级方案。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

### 44.2 Redis 为什么快 MUST KNOW

在普通的服务器上，单个 Redis 实例处理 `GET` 、 `SET` 这类简单命令，吞吐量可以达到每秒十万次的量级（具 体数字取决于硬件、网络、命令类型和是否使用 Pipeline）。面试几乎必问“Redis 为什么快”，标准答案由 四部分组成，下面逐一展开。

### 44.2.1 原因一：数据在内存中 MUST KNOW

回忆第 3 章的速度表：读一次内存约 100 纳秒，SSD 随机读一次要 20–100 微秒，相差几百倍。MySQL 的 数据最终在磁盘上，一旦缓冲池没有命中就要读盘；Redis 的全部数据都在内存里，命令在服务器内部的执行 时间通常是微秒级。所以客户端感受到的 Redis 延迟，大头其实是同机房的一次网络往返（约 0.2–0.5 毫 秒）。

### 44.2.2 原因二：为场景设计的数据结构 MUST KNOW

Redis 用哈希表按 key 定位，平均时间复杂度 O(1)；有序集合用跳表，插入和按排名查找都是 O(log N)；计 数器的值直接按整数存储， `INCR` 不需要解析字符串。元素少的时候，它还会换用紧凑的编码（例如 listpack），节省内存并提高 CPU 缓存命中率（44.5.6、44.6.4 节）。

### 44.2.3 原因三：单线程执行命令 MUST KNOW

Redis 用**一个主线程**依次执行所有客户端的命令：同一时刻只有一条命令在执行，执行完再处理下一条。这带 来两个好处：

- **不需要锁**。第 16 章里，多线程修改共享数据必须加锁，加锁意味着竞争、等待和线程切换。Redis 的数 据只被一个线程修改，这些开销全都不存在。
- **单条命令天然是原子的**。两台服务器同时执行 `INCR minimall:product:views:15` ，Redis 会一条一条地执 行，结果一定是加了 2，不会出现第 16 章那种“读到同一个旧值、各自加 1、互相覆盖”的丢失更新。

你可能会问：只用一个线程，不浪费多核 CPU 吗？对 Redis 来说，内存操作极快，瓶颈通常是网络和内存带 宽，而不是 CPU。需要更多吞吐量时，常见做法是部署多个 Redis 实例或使用集群（44.13 节），而不是在 一个实例里加线程。

### 44.2.4 原因四：I/O 多路复用 MUST KNOW

单线程要同时服务成千上万个连接，靠的是 **I/O 多路复用（I/O Multiplexing）**。回想第 31 章的 Tomcat：默认“一个请求一个线程”，同时有 10000 个请求在处理，就需要 10000 个线程。Redis 的做法 是让一个线程通过操作系统提供的机制（Linux 上是 `epoll` ，macOS 上是 `kqueue` ）一次性询问：“这一大 批连接里，哪些已经有数据可读、哪些可以写了？”然后只处理已经就绪的那些，绝不在某个连接上傻等。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

等待事件 epoll\_wait 哪些连接已就绪

| 读取请求 | 后台线程 | 子进程 |
| --- | --- | --- |
|  | 关闭文件 · AOF 刷盘 · 异步释放 |  |
| 解析 RESP 协议 | 内存 | RDB 快照 · AOF 重写 |

内存

执行命令 主线程，一次一条

写回结果 放入输出缓冲区

这个循环叫**事件循环（Event Loop）**。图中的 RESP（REdis Serialization Protocol）是 Redis 的通信协

议：客户端把命令编码成“数组 + 字符串”的简单文本格式发送，服务端用同样的协议返回结果。第 15 章 提到的 Netty（Lettuce 客户端的底层）在客户端一侧使用的也是同样的思想。

**通俗理解** **只有一个柜员的银行，配了一台叫号机**

叫号机（I/O 多路复用）负责告诉柜员“下一位已经准备好了”，柜员（主线程）一次只办一位客户的 业务。因为每笔业务只要几秒钟（内存操作），队伍走得飞快，而且不会出现两个柜员同时改同一个账 户的混乱。可一旦有人要办一笔一小时的业务（慢命令），后面所有人都得干等。

回到技术上：Redis 的高吞吐来自“每条命令都很快 + 不在任何连接上等待”，它的弱点也正在这里： **任何一条慢命令都会阻塞所有客户端**。

### 44.2.5 “单线程”的准确含义 MUST KNOW

“Redis 是单线程的”这句话只说对了一半。准确的说法是：**Redis 用一个主线程执行命令，但 Redis 进程** **里并不只有一个线程**。

- **后台线程**：关闭大文件、AOF 文件刷盘、异步释放大对象的内存（Redis 4.0 引入的 `UNLINK` 、 `FLUSHALL`

`ASYNC` ），交给后台线程完成，避免阻塞主线程。

- **子进程**：生成 RDB 快照（ `BGSAVE` ）和重写 AOF 文件（ `BGREWRITEAOF` ）时，Redis 会 `fork` 一个子进程 去做（44.12 节）。
- **I/O 线程**：Redis 6.0 引入了 I/O 多线程，用多个线程并行地读取请求、解析协议、写回结果，**命令本身** **仍由主线程逐条执行**。所以开启 I/O 线程不会改变“单条命令原子执行”的语义。

I/O 线程在 Redis 7.4 中默认关闭（ `io-threads 1` ）。只有在多核机器上、网络读写确实成为瓶颈时才值得开

启：

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**INI**

`# redis.conf`_（节选）：开启_`  4  `_个_`  I/O  `_线程，并让读取与解析也使用多线程_ `io-threads 4`

```
io-threads-do-reads yes
```

大多数业务系统的 Redis 远没有到达这个瓶颈，保持默认即可。

**版本说明** **Redis 6、7.4 与 8**

- Redis 6.0（2020）引入 I/O 线程、ACL 访问控制和 RESP3 协议；Redis 7.0（2022）引入 Functions、Multi-Part AOF，并用 listpack 全面替代 ziplist；Redis 7.4（2024）支持为 Hash 的 单个字段设置过期时间。本书以 Redis 7.4 为准，Docker 镜像为 `redis:7.4` 。
- Redis 8.0（2025）重新实现了 I/O 线程，并把 JSON、搜索、时间序列等原本属于模块的能力内置 进来，但“命令由主线程逐条执行”的模型没有变。
- 许可证变化：Redis 7.4 起从 BSD 改为 RSALv2/SSPLv1 双许可，Linux 基金会随后基于 Redis 7.2 分叉出开源的 Valkey；Redis 8.0 又增加了 AGPLv3 选项。对学习和一般业务开发影响不大，但选型 时（尤其是云服务）你会见到 Valkey 这个名字，它与 Redis 7.2 的命令兼容。

### 44.2.6 阻塞风险：一条慢命令拖慢所有人 MUST KNOW

既然命令是一条接一条执行的，一条执行 2 秒的命令就会让所有客户端等待 2 秒，表现为大量请求同时超 时。下面这些操作在数据量大时尤其危险：

| **操作** | **为什么慢** | **替代做法** |
| --- | --- | --- |
| `KEYS pattern` | 遍历整个键空间，O(N) | `SCAN` 分批遍历（44.4.3 节） |
| 对大集合执行 `HGETALL` 、 `SMEMBERS` 、 `LRANGE 0 -1` | 一次返回全部元素 | `HSCAN` 、 `SSCAN` 、分页 `LRANGE` |
| `DEL` 一个上百万元素的集合 | 主线程同步释放内存 | `UNLINK` （后台线程释放） |
| `FLUSHALL` 、 `FLUSHDB` | 同步清空整个库 | 生产环境禁用 |
| 复杂、循环很多次的 Lua 脚本 | 脚本执行期间不处理其他命令 | 控制脚本规模（44.14.3 节） |
| 超大集合的 `SORT` 、 `ZUNIONSTORE` | O(N log N) | 控制参与运算的数据量 |

排查慢命令的第一工具是**慢查询日志（Slow Log）**。执行时间超过 `slowlog-log-slower-than` （默认 10000 微秒，即 10 毫秒）的命令会被记录下来。示例输出：

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

每条记录依次是：日志编号、Unix 时间戳（这里是 2026-03-15 10:00 北京时间）、**执行耗时（微秒）**、命 令及参数、客户端地址、客户端名称。这条 `KEYS minimall:*` 执行了约 1.5 秒，在这 1.5 秒里，所有业务请 求都在排队。注意 Slow Log 只统计命令的执行时间，不包括排队和网络时间，所以“应用侧很慢、Slow Log 却是空的”时，要转而怀疑网络、连接数或客户端本身。

### 44.3 安装与连接 MUST KNOW

### 44.3.1 用 Docker 启动 Redis 7.4（推荐） MUST KNOW

本章推荐用 Docker 启动 Redis（第 51 章会系统学习）；如果你在第 20 章 20.1.3 节用 Docker 启动过 MySQL（当时是可选的安装方式），下面的命令会很眼熟。现在只需要理解两个概念：**镜像（Image）**是一 个打包好的、只读的软件模板， `redis:7.4` 就是官方做好的 Redis 7.4 镜像；**容器（Container）**是用镜像启 动起来的一个隔离的进程。Windows 和 macOS 上安装 Docker Desktop（Windows 选择 WSL2 后端）， Linux 上安装 Docker Engine 即可。Docker 的安装见第 51 章 51.3 节，基本用法见 51.4–51.6 节；还没学 到也没关系，可以照着本节命令运行，或使用本机安装的 Redis（44.3.2 节）。

**Shell**

```
docker run -d --name redis -p 127.0.0.1:6379:6379 redis:7.4docker ps --filter name=redis
docker exec -it redis redis-cli
```

- `docker run -d` ：在后台运行容器； `--name redis` 给容器起名，之后用名字管理它。
- `-p 127.0.0.1:6379:6379` ：端口映射，格式是“宿主机地址:宿主机端口:容器端口”。有了它，你电脑上 的程序访问 `localhost:6379` 才能到达容器里的 Redis。前面的 `127.0.0.1` 表示只把端口发布到本机的回 环地址，只有本机能连接；如果只写 `-p 6379:6379` ，端口会发布到本机的所有网卡，同一局域网里的其 他电脑也能连上这个没有密码的 Redis（见下面的警告框）。第 20 章 20.1.3 节启动 MySQL 时也是这样 写的，原理在第 51 章 51.6 节详解。
- `redis:7.4` ：镜像名和标签（tag），本地没有时 Docker 会自动下载。
- `docker exec -it redis redis-cli` ：在容器里运行 Redis 自带的命令行客户端， `-it` 表示交互式终端。 进入 redis-cli 后输入 `PING` ，服务正常时返回 `PONG` 。几个常用的管理命令： `docker logs redis` 查看 Redis 的启动日志， `docker stop redis` 和 `docker start redis` 停止与启动， `docker rm -f redis` 删除容器（之 后重新创建的容器看不到原来的数据，44.12 节会讲怎样用数据卷持久化）。

`docker logs redis` 的开头几行（示例输出，节选）：

（长行按页面宽度折行。） `Ready to accept connections` 表示启动成功； `no config file specified` 说明 官方镜像默认不使用配置文件，所有参数都取默认值，需要修改时可以在 `docker run` 的末尾追加 `redis-` `server --`参数名 值 （44.11、44.12 节会用到）。第一行的 `WARNING` 在 Linux 宿主机上很常见：它提醒你内 核参数 `vm.overcommit_memory` 没有设置为 1，内存紧张时 `fork` 子进程（做 RDB 快照）可能失败。本地学

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

习可以忽略；生产服务器上应当按日志的提示，在宿主机上执行 `sysctl vm.overcommit_memory=1` ，并把 `vm.overcommit_memory = 1` 写入 `/etc/sysctl.conf` ，让它在重启后仍然生效。

**警告** **不要把没有密码的 Redis 暴露到公网** 官方 Docker 镜像为了方便容器之间通信，关闭了 Redis 的保护模式（protected-mode），所以上面 的命令启动的 Redis **没有密码**，谁能连上这个端口，谁就能读写全部数据。上面的命令只把端口发布到 `127.0.0.1` ，只有本机能连；如果像很多资料那样写成 `-p 6379:6379` ，并在有公网 IP 的云服务器上运 行，几分钟内就可能被自动化脚本扫到。“Redis 未授权访问”是真实而常见的入侵方式：攻击者可以 读走、清空全部数据；在 Redis 6 及更早的版本上，还能用 `CONFIG SET` 修改数据文件的目录和文件 名，把内容写进系统目录，进一步控制服务器。Redis 7.0 起 `dir` 、 `dbfilename` 这类配置默认不允许在 运行时修改（ `enable-protected-configs no` ），但这只堵住了其中一种手法，没有密码的实例照样可以 被任意读写。

防护措施：端口只发布到本机（ `-p 127.0.0.1:6379:6379` ），部署到服务器时干脆不映射端口（第 51 章）；设置强密码或 ACL 用户（ `redis-server --requirepass ...` ，44.15.5 节）；用防火墙和云安全 组限制来源 IP；用 ACL 禁止业务账号执行 `CONFIG` 、 `FLUSHALL` 、 `KEYS` 等危险命令。

### 44.3.2 在 WSL 或 Linux 上安装 SHOULD KNOW

不想用 Docker 时，可以在 WSL2（Windows 上的 Linux 子系统）或 Linux 服务器中用包管理器安装：

**Shell**

```
sudo apt update
sudo apt install redis-server
redis-server --version
sudo service redis-server start
redis-cli ping
```

要注意 Linux 发行版自带软件源中的版本往往比较旧（例如 Ubuntu 24.04 提供的是 7.0.x）。需要 7.4 时， 按 Redis 官方文档“Install Redis on Linux”添加官方软件源，或者直接用 Docker。用包管理器安装的 Redis 默认 `bind 127.0.0.1 -::1` 、开启保护模式，只接受本机连接，这比 Docker 默认配置更安全，但也是 “其他机器连不上”的常见原因（44.15.5 节）。

Redis 官方不支持 Windows 原生运行。网上流传的 Windows 版 Redis 3.x 是多年前的非官方移植，早已停 止维护，不要使用。

### 44.3.3 redis-cli 的基本用法 MUST KNOW

**Shell**

` redis-cli                           `_# 连接_`  127.0.0.1:6379 ` ` redis-cli -h 10.0.0.12 -p 6380      `_# 指定主机和端口_

` redis-cli -n 1                      `_# 使用_`  1  `_号数据库（默认_`  0  `_号）_ ` redis-cli --raw GET minimall:demo:name    `_# 不进入交互模式，直接执行一条命令_

交互模式下，提示符 `127.0.0.1:6379>` 表示已连接；连不上时提示符变成 `not connected>` ，同时打印 `Could` `not connect to Redis at 127.0.0.1:6379: Connection refused` 。返回值有几种固定格式，读懂它们是使用 Redis 的第一步：

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

| **显示形式** | **含义** | **例子** |
| --- | --- | --- |
| `OK` 、 `PONG` 、 `string` | 状态回复 | `SET` 成功、 `TYPE` 的结果 |
| `"385912"` | 字符串回复（带双引号） | `GET` 的结果 |
| `(integer) 1` | 整数回复 | `INCR` 、 `EXISTS` 、 `TTL` |
| `(nil)` | 空回复：key 或元素不存在 | `GET` 一个不存在的 key |
| `1) ... 2) ...` | 数组回复 | `LRANGE` 、 `KEYS` 、 `SCAN` |
| `(error) ...` | 错误回复，第一个单词是错误类型 | `(error) WRONGTYPE ...` |

本章的 redis-cli 交互都标注为“示例输出”：作者的验证环境中没有 Redis 服务器，这些输出按 Redis 7.4 官方文档的命令语义整理， `TTL` 剩余秒数、时间戳这类随时间变化的数字，在你的环境中会不同。Java 部分 标注“运行结果”的输出都是真实运行得到的。

有一个显示细节经常让初学者误以为“乱码”。示例输出：

`127.0.0.1:6379> SET minimall:demo:name "`机械键盘`  K87  `红轴" `OK`

```
127.0.0.1:6379> GET minimall:demo:name
"\xe6\x9c\xba\xe6\xa2\xb0\xe9\x94\xae\xe7\x9b\x98 K87 \xe7\xba\xa2\xe8\xbd\xb4"
```

数据没有坏。redis-cli 在交互模式下会把非 ASCII 字节转义成 `\xNN` 显示，这些正是“机械键盘”等汉字的 UTF-8 编码（第 3 章）： 机 的 UTF-8 编码是 `E6 9C BA` 。加上 `--raw` 参数启动 redis-cli，就会按原始字节 输出，终端是 UTF-8 时能直接看到中文。真正的乱码是 44.15.3 节那种以 `\xac\xed` 开头的 key，它来自 Java 原生序列化，与显示方式无关。

### 44.3.4 图形化客户端 SHOULD KNOW

命令行之外，也可以用图形化客户端浏览数据：Redis 官方的 **RedisInsight**（免费，能按 : 把 key 组织成 树、查看类型、TTL、内存占用和慢日志）、开源的 **Another Redis Desktop Manager**，以及 IntelliJ IDEA Ultimate 的 Database 工具。图形化工具适合开发和排查；连接生产环境时要使用只读权限的账号，并 留意工具在加载 key 列表时会持续执行 `SCAN` ，不要在高峰期对大库做“全量加载”。

### 44.4 通用命令 MUST KNOW

通用命令作用于“key 本身”，与 value 是哪种数据结构无关。Redis 的命令名不区分大小写（ `get` 和 `GET` 一样），**key 区分大小写**。

### 44.4.1 key 的生命周期：SET、GET、EXISTS、TYPE、DEL MUST KNOW

示例输出：

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础 `string`

```
127.0.0.1:6379> DEL minimall:product:views:15(integer) 1
127.0.0.1:6379> GET minimall:product:views:15(nil)
```

- `EXISTS` 可以一次检查多个 key，返回**存在的个数**，所以这里是 1 而不是“真/假”。
- `TYPE` 返回 value 的类型： `string` 、 `hash` 、 `list` 、 `set` 、 `zset` 、 `stream` ，key 不存在时返回 `none` 。
- `DEL` 返回实际删除的 key 个数，删除不存在的 key 返回 0，不会报错。 Redis 默认有 16 个逻辑数据库（编号 0–15），用 `SELECT 1` 切换， `DBSIZE` 返回当前库的 key 数量。它们 共用同一个实例的内存和主线程，并不是真正的隔离；集群模式（44.13 节）也只支持 0 号库。所以**实际项目** **通常只用 0 号库，用 key 前缀区分业务**，而不是用多个库。

### 44.4.2 过期时间：EXPIRE、TTL、PERSIST MUST KNOW

给 key 设置过期时间后，到期的 key 会被自动删除。示例输出：

```
127.0.0.1:6379> SET minimall:demo:ttl helloOK
127.0.0.1:6379> EXPIRE minimall:demo:ttl 120(integer) 1
127.0.0.1:6379> TTL minimall:demo:ttl(integer) 117
127.0.0.1:6379> PERSIST minimall:demo:ttl(integer) 1
127.0.0.1:6379> TTL minimall:demo:ttl(integer) -1
127.0.0.1:6379> DEL minimall:demo:ttl(integer) 1
127.0.0.1:6379> TTL minimall:demo:ttl(integer) -2
```

`TTL` 的返回值必须记牢，排查“key 为什么没过期”时天天要用：

| `TTL` **返回值** | **含义** |
| ---: | --- |
| 大于等于 0 的整数 | 剩余的秒数 |
| `-1` | key 存在，但没有设置过期时间（永不过期） |
| `-2` | key 不存在（从未写入，或者已经过期被删除） |

- ` EXPIRE key  `秒数 成功返回 1；key 不存在时返回 0。 `PEXPIRE` 、 `PTTL` 是毫秒版本。
- `PERSIST` 移除过期时间，让 key 永久保存。
- Redis 7.0 起 `EXPIRE` 支持 `NX` （只在 key 还没有过期时间时设置）、 `XX` （只在已有过期时间时设置）、 `GT` （新的过期时间更晚时才设置）、 `LT` （新的过期时间更早时才设置）选项；条件不满足时不做修改， 同样返回 0。

### 44.4.3 KEYS 与 SCAN：遍历 key 的两种方式 MUST KNOW

`KEYS pattern` 返回所有匹配的 key，pattern 支持 \* （任意多个字符）、 ? （一个字符）、 `[abc]` （其中之 一）。 `SCAN` 用**游标（cursor）**分批遍历：每次调用返回“下一次从哪里继续”的游标和这一批 key，游标回

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

到 `0` 表示遍历结束。示例输出：

```
127.0.0.1:6379> KEYS minimall:sms:*
1) "minimall:sms:code:13800000001"
2) "minimall:sms:cooldown:13800000001"
127.0.0.1:6379> SCAN 0 MATCH minimall:sms:* COUNT 100
1) "0"
2) 1) "minimall:sms:cooldown:13800000001"   2) "minimall:sms:code:13800000001"
```

结果一样，代价天差地别。 `KEYS` 在一次命令里遍历整个键空间，O(N)；库里有一千万个 key 时，它可能执 行好几秒，这段时间里主线程不处理任何其他命令（44.2.6 节）。 `SCAN` 每次只遍历一小部分，两次调用之间 Redis 可以处理别的请求。使用 `SCAN` 要知道它的几个特点：

- `COUNT` 只是“每次大约做多少工作”的提示，不保证返回多少个；配合 `MATCH` 时，某一批返回空列表而 游标不为 0 是正常的，要继续扫描。
- 遍历期间一直存在的 key 一定会被返回，但**可能返回重复的 key**，调用方需要自己去重；遍历期间新增或 删除的 key 可能出现，也可能不出现。
- 只想按类型遍历时可以加 `TYPE` 选项，例如 `SCAN 0 MATCH minimall:* TYPE zset` 。
- 命令行里可以直接用 `redis-cli --scan --pattern 'minimall:sms:*'` ，它会自动循环游标。

**警告** **不要在生产环境使用 KEYS** `KEYS` 会遍历整个键空间。库越大，它阻塞主线程的时间越长，阻塞期间所有业务请求都会排队甚至超 时，这是 Redis 线上事故最常见的原因之一。生产环境一律使用 `SCAN` （Java 中是

`RedisTemplate.scan` ，44.15.2 节）；即使用 `SCAN` 做批量删除，也要分批进行、控制速度。很多团队 会通过 ACL 禁止业务账号执行 `KEYS` 、 `FLUSHALL` 这类危险命令，老版本则用 `rename-command` 把它们改 名或禁用。

### 44.4.4 其他常用通用命令 SHOULD KNOW

| **命令** | **作用** | **说明** |
| --- | --- | --- |
| `UNLINK key` | 删除 key，内存由后台线程异步回收 | 删除大 key 时代替 `DEL` （Redis 4.0+） |
| `RENAME key newkey` | 改名，过期时间跟着走 | newkey 已存在时会被覆盖 |
| `OBJECT ENCODING key` | 查看 value 的底层编码 | 44.5.6、44.6.4 节使用 |
| `MEMORY USAGE key` | 估算这个 key 占用的字节数 | 排查大 key |
| `DBSIZE` | 当前库的 key 数量 | O(1) |
| `FLUSHDB` / `FLUSHALL` | 清空当前库 / 所有库 | 只在本地开发环境使用 |

### 44.5 String：字符串 MUST KNOW

String 是最基础的类型：一个 key 对应一个字符串值。这里的“字符串”是**二进制安全（binary-safe）**的字 节序列，可以是文本、数字，也可以是图片或序列化后的对象，最大 512 MB（实际使用中应当控制在 10 KB 以内，44.10 节）。

| Java 后端开发完整自学教材 · 第三卷（下） | 第 44 章 Redis 基础 |
| --- | --- |
| **44.5.1 基本命令与 SET 的选项**  | **MUST KNOW** |
| `SET` 是 String 最重要的命令，它的选项决定了写入的语义： |  |

` SET key value [NX | XX] [GET] [EX  `秒`  | PX  `毫秒`  | EXAT  `时间戳`  | PXAT  `毫秒时间戳`  | KEEPTTL] `

| **选项** | **含义** | **典型用途** |
| --- | --- | --- |
| `EX 300` | 写入的同时设置 300 秒过期 | 验证码、临时标记 |
| `NX` | 只在 key **不存在**时写入，否则返回 `(nil)` | 发送冷却、去重、分布式锁（第 45 章） |
| `XX` | 只在 key **已存在**时写入 | 只更新、不新建 |
| `KEEPTTL` | 保留原有的过期时间（Redis 6.0+） | 修改值但不想重置倒计时 |
| `GET` | 返回旧值（Redis 6.2+） | 读取并替换 |

### 早期版本里常见的 `SETNX` 、 `SETEX` 命令，官方文档已经标注为可以被 `SET` 的选项替代，新代码直接用 `SET` `... NX EX ...` 。

### 44.5.2 计数器：INCR 为什么不会丢 MUST KNOW

### `INCR key` 把 key 中的整数加 1 并返回新值；key 不存在时先当作 0。 `INCRBY key 5` 、 `DECR` 、 `DECRBY` 同 理， `INCRBYFLOAT` 用于小数。值必须是 64 位有符号整数范围内的整数文本，否则报 `(error) ERR value is` `not an integer or out of range` 。示例输出：

```
127.0.0.1:6379> INCR minimall:product:views:15(integer) 1
127.0.0.1:6379> INCRBY minimall:product:views:15 10(integer) 11
127.0.0.1:6379> GET minimall:product:views:15"11"
```

### 为什么不在 Java 里先 `GET` 、加 1、再 `SET` ？因为“读—改—写”分成了三步，两台服务器交错执行时会丢

### 失更新（Lost Update），这和第 16 章多线程 `count++` 的问题一模一样，只是发生在多个进程之间：

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

实例 1 Redis 实例 2

GET views（返回 100）

| SET views 101 | GET views（返回 100） |
| --- | --- |
| SET views 101 | SET views 101 |
| 两次浏览只加了 1，丢失更新INCR views | SET views 101 |
| 两次浏览只加了 1，丢失更新INCR views | INCR views |
| 102INCR 在 Redis 内部一次完成“读-加-写” | INCR views |
| 102INCR 在 Redis 内部一次完成“读-加-写” | 103 |

`INCR` 在 Redis 的主线程里一次完成读取、加 1、写回，中间不会插入其他命令，所以无论多少个实例同时调 用都不会少算。这就是第 16 章说的“需要全局计数时改用 Redis 的 `INCR` ”。

### 44.5.3 SET NX EX：只在不存在时写入 MUST KNOW

“60 秒内只能发送一次验证码”可以用一条命令实现：写入一个 60 秒过期的标记，写入成功说明 60 秒内没 发过。示例输出：

第二次返回 `(nil)` ，表示 key 已存在、没有写入。“检查是否存在”和“写入并设置过期”在一条命令里原 子完成，两个请求同时到达也只有一个能成功。如果写成先 `EXISTS` 再 `SET` 两条命令，就又回到了“先检查 后执行”的竞态。这个模式是幂等去重（第 47 章）和分布式锁（第 45 章）的基础。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

### 44.5.4 批量读写与存 JSON MUST KNOW

`MSET k1 v1 k2 v2` 一次写入多个 key， `MGET k1 k2` 一次读取多个 key，不存在的位置返回 `(nil)` 。一次 `MGET` 只有一次网络往返，比循环执行 N 次 `GET` 快得多，44.16.2 节批量查询浏览量就用它。示例输出：

```
127.0.0.1:6379> MGET minimall:product:views:15 minimall:product:views:10
1) "11"
2) (nil)
```

String 也常用来保存整个对象的 JSON，例如第 45 章的商品详情缓存 `minimall:product:15` ：

```
127.0.0.1:6379> SET minimall:product:15 "{\"id\":15,\"price\":459.00}" EX 1800OK
```

整体读写一个对象时这很方便；但如果经常只修改其中一个字段，就要读出、反序列化、修改、整体写回，并 发时还会互相覆盖。这种场景更适合下一节的 Hash。

### 44.5.5 验证码与“INCR + EXPIRE”的原子性缺口 MUST KNOW

保存短信验证码只需要一条带过期时间的 `SET` 。示例输出：

```
127.0.0.1:6379> SET minimall:sms:code:13800000001 385912 EX 300OK
127.0.0.1:6379> TTL minimall:sms:code:13800000001(integer) 296
```

“每个手机号每天最多发送 10 条”需要一个计数器，并且计数器要在第二天自动失效。本书的约定是 `INCR` + `EXPIRE` ：第一次计数时（ `INCR` 返回 1）设置过期时间。示例输出：

```
127.0.0.1:6379> INCR minimall:sms:count:13800000001:20260315(integer) 1
127.0.0.1:6379> EXPIRE minimall:sms:count:13800000001:20260315 86400(integer) 1
```

问题在于这是两条命令。如果应用在两条命令之间崩溃、被重启，或者 `EXPIRE` 因为网络超时没有执行，这个 计数器就**永远不会过期**。对按日期命名的 key，后果是内存里留下一堆垃圾；对“每 15 分钟最多登录失败 5 次”这类没有日期的 key，后果是用户被永久锁死。有三种补救办法：

1. 用 Lua 脚本把两步放进一个原子操作（44.14.3 节），这是本章实战采用的做法。
2. 调换顺序：先 `SET key 0 EX 86400 NX` （不存在时创建并带上过期时间），再 `INCR key` 。 `INCR` 修改值时 不会清除已有的过期时间，所以即使两步之间崩溃，key 也一定带着过期时间。
3. 每次计数后检查 `TTL` 是否为 -1，是则补上 `EXPIRE` ，代价是多一次网络往返。

还要记住一条与之相关的规则： `SET` **不带过期选项时，会清除 key 原有的过期时间**；而 `INCR` 、 `APPEND` 这类

“修改值”的命令会保留它。下面的调试训练就是这条规则造成的事故。

**调试训练** **验证码“永不过期”**

**现象（Symptom）**：测试同学反馈，昨天收到的验证码今天还能登录，而验证码的有效期应该只有 5 分钟。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**错误信息（Error Message）**：应用没有任何异常。在 redis-cli 中查看这个 key 的剩余时间，示例输 出：

```
127.0.0.1:6379> TTL minimall:sms:code:13800000001(integer) -1
```

**可能原因（Possible Causes）**：1. 某条代码路径用不带过期时间的 `SET` 覆盖了验证码，清除了原来的 TTL；2. 代码先 `SET` 再单独 `EXPIRE` ，而 `EXPIRE` 没有执行成功或者 key 名写错（ `EXPIRE` 对不存在的 key 返回 0）；3. 有人执行了 `PERSIST` 。

**排查过程（Investigation）**：1. 在开发环境用 `MONITOR` 观察真实发出的命令（它会输出每一条命令， 严重影响性能，生产环境不要使用），点击“重新发送验证码”后看到 `"SET"`

`"minimall:sms:code:13800000001" "604198"` ，没有 `EX` 参数；2. 在代码中搜索写这个 key 的地方，找 到“重新发送”方法：

**Java**

```
public void resend(String phone) {    String code = newCode();
```

`     redis.opsForValue().set(RedisKeys.smsCode(phone), code);    `` //  `_漏掉了过期时间_ `     smsSender.send(phone, code); `

```
}
```

**根本原因（Root Cause）**：首次发送用的是 `set(key, code, Duration)` （ `SET ... EX 300` ），重新发 送用了两个参数的 `set(key, code)` ，对应不带选项的 `SET` ，它覆盖值的同时清除了 TTL。 **修复（Fix）**：

**Java**

```
redis.opsForValue().set(RedisKeys.smsCode(phone), code, CODE_TTL);  // SET ... EX 300
```

并且删除重复的“重新发送”逻辑，让所有路径都调用同一个 `send` 方法（44.16.1 节）。 **预防（Prevention）**：写入“必须过期”的 key 时只使用带 `Duration` 参数的方法；用单元测试断言写 入时带了过期时间（44.16.4 节的 `verify(ops).set(eq(CODE_KEY), code.capture(),` `eq(Duration.ofMinutes(5)))` ）；定期用 `INFO keyspace` 对比 `keys` 与 `expires` 两个数字，二者之差就 是没有过期时间的 key 数量，异常增长时要排查。

### 44.5.6 底层编码：int、embstr 与 raw ADVANCED

同样是 String，Redis 内部会按内容选择不同的**编码（encoding）**，用 `OBJECT ENCODING` 可以看到。示例输 出：

`012345` 虽然全是数字，但带前导零，转成整数再转回来会变成 `12345` ，所以 Redis 不会把它编码成整数。这 也提醒你：**验证码要按字符串比较**，不能转成数字（ `012345` 会变成 `12345` ）。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**深入原理** **一个 String 在内存中长什么样 ADVANCED** Redis 中的每个 value 都包装在一个 `redisObject` 结构里：记录类型（type）、编码（encoding）、 用于淘汰的访问时间或频率（lru，44.11 节）、引用计数和指向实际数据的指针。字符串数据本身用 **SDS（Simple Dynamic String，简单动态字符串）**保存，它在字节数组前面记录了长度和已分配空 间，所以 `STRLEN` 是 O(1)，并且可以存放包含 `\0` 的二进制数据，这是 C 语言原生字符串做不到的。 `redisObject`（` 16  `字节）`           SDS `（` sdshdr8 +  `数据）

```
+------+--------+-----+-----+  +-----+-------+-------+-----------------+----+| type |encoding| lru |ref  |  | len | alloc | flags | "385912..."     | \0 |
```

` | 4bit |  4bit  |24bit|count|  |  1  |   1   |   1   |  `实际内容`         |  1 | ` `+------+--------+-----+-----+  +-----+-------+-------+-----------------+----+`

` |  ptr ---------------------->  `指向`  SDS  `的数据部分

三种编码的规则：值是可以无损转换为 64 位整数的文本（不超过 20 个字符、没有前导零）时，用 **int** 编码，直接把整数存在指针的位置，连 SDS 都不需要；不超过 44 字节的字符串用 **embstr**， `redisObject` 和 SDS 一次分配在同一块连续内存中（16 + 3 + 44 + 1 = 64 字节，正好是内存分配器 jemalloc 的一个规格），只需要一次内存分配；更长的字符串用 **raw**，两者分开分配。 `APPEND` 等修改 操作会把 embstr 转为 raw。

这些细节对写业务代码影响不大，但能解释两个现象：一是计数器很省内存；二是大量短小的 key- value 时，每个 key 本身的结构开销（几十字节）可能比数据还大，这正是 44.6.4 节“用 Hash 打包小 对象”能省内存的原因。

### 44.6 Hash：哈希 MUST KNOW

Hash 的 value 本身是一个“字段（field）→ 值”的映射，可以理解为 Redis 里的一个小 `HashMap<String,` `String>` 。它适合表示**一个对象的多个属性**，并且可以单独读写其中的某个字段。

### 44.6.1 常用命令 MUST KNOW

| **命令** | **作用** | **复杂度** |
| --- | --- | --- |
| `HSET key f1 v1 [f2 v2 ...]` | 设置一个或多个字段，返回新增字段数 | O(1)/字段 |
| `HGET key f` / `HMGET key f1 f2` | 读一个 / 多个字段 | O(1)/字段 |
| `HGETALL key` | 读全部字段和值 | O(N) |
| `HINCRBY key f n` | 字段值原子加 n | O(1) |
| `HDEL key f1 [f2 ...]` | 删除字段 | O(1)/字段 |
| `HEXISTS` 、 `HLEN` 、 `HKEYS` 、 `HVALS` | 是否存在、字段数、所有字段名、所有值 | — |
| `HSCAN key cursor` | 分批遍历大 Hash | 每次 O(1) |

`HMSET` 是旧命令，Redis 4.0 起 `HSET` 本身就支持多个字段。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

## 44.6.2 存对象：Hash 还是 String + JSON MUST KNOW

| **对比项** | **String 存整段 JSON** | **Hash 每个属性一个字段** |
| --- | --- | --- |
| 读取 | 一次 GET 拿到整个对象 | HGET 取单个字段， HGETALL 取全部 |
| 修改一个属性 | 读出、改、整体写回，并发时会互相覆盖 | HSET 、 HINCRBY 原子地改这一项 |
| 嵌套结构 | 支持任意嵌套 | 只有一层，字段值只能是字符串 |
| 过期时间 | 整个 key | 整个 key（Redis 7.4 起可给单个字段设置） |
| 典型用途 | 缓存的查询结果（第 45 章商品详情） | 购物车、计数集合、用户会话 |

### 判断标准很简单：整体读写选 String，按字段读写选 Hash。

## 44.6.3 购物车：一个用户一个 Hash MUST KNOW

### MiniMall 的购物车按用户存储：key 为 minimall:cart:{userId} ，字段是商品 ID，值是数量。示例输出：

127.0.0.1:6379\> HSET minimall:cart:1 15 1 10 2 (integer) 2

127.0.0.1:6379\> HINCRBY minimall:cart:1 15 2 (integer) 3

127.0.0.1:6379\> HGETALL minimall:cart:1

1. "15"
2. "3"
3. "10"
4. "2" 127.0.0.1:6379\> HDEL minimall:cart:1 10

(integer) 1 127.0.0.1:6379\> HLEN minimall:cart:1

(integer) 1 127.0.0.1:6379\> EXPIRE minimall:cart:1 2592000

(integer) 1

### 用户 1 先加入 1 件商品 15、2 件商品 10，再把商品 15 增加 2 件， HINCRBY 直接返回累加后的数量 3。

### HGETALL 的结果是“字段、值、字段、值……”交替排列的数组。最后给整个购物车设置 30 天（2592000 秒）过期，长期不用的购物车会被自动清理。Java 版本如下（ StringRedisTemplate 在 44.15 节详细介绍， 这里先关注命令与方法的对应关系）：

**src/main/java/com/example/minimall/service/CartService.java** **Java**

package com.example.minimall.service;

import com.example.minimall.cache.RedisKeys; import org.springframework.data.redis.core.HashOperations;

import org.springframework.data.redis.core.StringRedisTemplate; import org.springframework.stereotype.Service;

import java.time.Duration; import java.util.Map;

import java.util.TreeMap;

_/\*\* 购物车：Hash，key 为 minimall:cart:{userId}，field 为商品 ID，value 为数量 \*/_ @Service

public class CartService {

 static final Duration CART\_TTL = Duration.ofDays(30); _// 30 天没动过就自动清理_

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

 private final StringRedisTemplate redis;

 public CartService(StringRedisTemplate redis) { this.redis = redis;

 }

 _/\*\* 加入购物车：HINCRBY 原子累加，字段不存在时从 0 开始 \*/_ public long addItem(Long userId, Long productId, int quantity) { String key = RedisKeys.cart(userId);

 Long total = hash().increment(key, productId.toString(), quantity); redis.expire(key, CART\_TTL); _// 每次操作都把有效期顺延_ return total == null ? 0L : total;

 }

 _/\*\* 修改数量：HSET；数量小于等于 0 视为删除 \*/_ public void changeQuantity(Long userId, Long productId, int quantity) { String key = RedisKeys.cart(userId);

 if (quantity \<= 0) { hash().delete(key, productId.toString()); _// HDEL_ return;

 } hash().put(key, productId.toString(), String.valueOf(quantity)); redis.expire(key, CART\_TTL);

 }

 _/\*\* 整个购物车：HGETALL。业务上会限制商品种类数（例如 100 种），不会成为大 key \*/_ public Map\<Long, Integer\> items(Long userId) {

 Map\<String, String\> entries = hash().entries(RedisKeys.cart(userId)); Map\<Long, Integer\> result = new TreeMap\<\>();

 entries.forEach((field, value) -\> result.put(Long.valueOf(field), Integer.valueOf(value))); return result;

 }

 private HashOperations\<String, String, String\> hash() { return redis.opsForHash();

 } }

### 几个设计要点：

- **加购用 HINCRBY 而不是“读出数量 + 1 再写回”**，理由与 44.5.2 节相同：用户在手机和电脑上同时加 购，也不会丢失数量。
- **每次写操作都顺延过期时间**。这叫“滑动过期”：只要用户还在用购物车，它就不会被清理。
- **Redis 里只存“商品 ID → 数量”**，商品名称和价格展示时再从商品服务查询。价格会变，购物车里存价 格快照反而会造成不一致，下单时以数据库中的最新价格为准（第 39 章）。
- opsForHash() 是泛型方法，这里通过返回类型把字段和值都声明为 String 。key 的拼接集中在 RedisKeys 类里（44.10 节）。

### 版本说明 Redis 7.4 的 Hash 字段过期

### Redis 7.4 新增了 HEXPIRE 、 HTTL 、 HPERSIST 等命令，可以为 Hash 中的单个字段设置过期时间，例 如 HEXPIRE minimall:cart:1 3600 FIELDS 1 15 让商品 15 在一小时后从购物车中消失。Spring Data

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

Redis 3.5 的 `HashOperations` 也提供了对应的 `expire(key, Duration, fields)` 方法。在此之前，过期 时间只能设置在整个 key 上，老版本 Redis 不支持这些命令。

### 44.6.4 底层编码：listpack 与 hashtable ADVANCED

字段较少、值较短时，Hash 使用紧凑的 **listpack** 编码：所有字段和值依次排列在一块连续内存中，查找时 顺序比较，没有指针开销；字段数超过 `hash-max-listpack-entries` （默认 512）或某个字段名、值的长度超 过 `hash-max-listpack-value` （默认 64 字节）时，转换为 **hashtable**。示例输出：

```
127.0.0.1:6379> OBJECT ENCODING minimall:cart:1"listpack"
```

元素不多时，顺序比较几百项的成本也微不足道，却能省下大量的指针和结构体内存。Redis 的 hashtable 与第 9 章的 `HashMap` 思路相同（数组 + 链表解决冲突），一个重要区别是**渐进式 rehash（Incremental** **Rehashing）**：扩容时不一次性把所有元素搬到新数组，而是同时保留新旧两张表，之后每次读写顺带搬一 小部分，避免一次大扩容阻塞主线程。

由于 key 本身也有固定的结构开销，海量的小对象（例如几千万个只有一个数字的 key）可以按 ID 分桶打包 进 Hash，例如把商品 15 的浏览量放进 `minimall:product:views:bucket:0` 的字段 `15` ，让每个 Hash 保持 在 listpack 编码范围内，内存能节省数倍。代价是失去了单个 key 的过期时间和直观性，只在内存成为瓶颈 时才值得这样做。

**调试训练** **WRONGTYPE Operation against a key holding the wrong kind of value** **现象（Symptom）**：新上线的“商品统计”功能用 Hash 记录每个商品的浏览、收藏次数，调用时 500，原有的商品详情缓存功能正常。

**错误信息（Error Message）**：应用日志（作者用测试替身服务端复现，客户端异常链为真实输出，第 二行按页面宽度折行）：

```
org.springframework.data.redis.RedisSystemException: Error in execution
Caused by: io.lettuce.core.RedisCommandExecutionException: WRONGTYPE Operation against    a key holding the wrong kind of value
```

在 redis-cli 中执行同样的命令，示例输出：

```
127.0.0.1:6379> HINCRBY minimall:product:15 views 1
(error) WRONGTYPE Operation against a key holding the wrong kind of value
```

**可能原因（Possible Causes）**：1. 两个功能使用了同一个 key 名，但数据结构不同；2. 数据结构升级 （例如 String 改为 Hash）时，旧格式的 key 还在；3. 用错了命令，例如对 Sorted Set 执行 `INCR` 。 **排查过程（Investigation）**：1. 从异常中取出命令和 key，用 `TYPE` 查看它的实际类型，结果是 `string` ；2. 全局搜索 `minimall:product:` 的拼接位置，发现商品详情缓存（String，存 JSON）早已使 用 `"minimall:product:" + id` ，新的统计功能（Hash）在自己的类里又手写了一遍同样的拼接。 **根本原因（Root Cause）**：Redis 中每个 key 只能有一种类型，对 String 类型的 key 执行 Hash 命令 会被拒绝。新功能复用了详情缓存的 key 名，两个业务撞名。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

### 修复（Fix）：详情缓存保持 `minimall:product:15` 不变；统计功能按 44.10 节的规范加上表示用途的 一段，并统一由 `RedisKeys` 生成：

**Java**

```
public static String productStats(Long id) {
    return PREFIX + "product:stats:" + id;          // minimall:product:stats:15}
```

### 如果是数据结构升级（例如 String 改为 Hash），旧格式的 key 可以等待自然过期；不能等待时，用 `SCAN` 找出旧 key 分批删除。

### 预防（Prevention）：所有 key 只能通过 `RedisKeys` 生成，代码评审时检查新前缀是否与已有前缀冲 突；一个对象需要多种结构时，在对象名后面加一段用途；数据结构变更视同表结构变更，要规划迁 移，必要时在 key 中加入版本号（如 `minimall:cart:v2:1` ）。

### 44.7 List：列表 MUST KNOW

### List 是按插入顺序排列的字符串列表，两端都可以快速插入和弹出，相当于一个双端队列（第 9 章的 `Deque` ）。

## 44.7.1 常用命令 MUST KNOW

| **命令** | **作用** | **复杂度** |
| --- | --- | --- |
| `LPUSH key v1 [v2 ...]` / `RPUSH` | 从左端（头）/ 右端（尾）插入，返回插入后的长度 | O(1)/元素 |
| `LPOP key [count]` / `RPOP` | 从左端 / 右端弹出 | O(1)/元素 |
| `LRANGE key start stop` | 取下标区间，包含两端； `-1` 表示最后一个 | O(S+N) |
| `LTRIM key start stop` | 只保留区间内的元素，其余删除 | O(N) |
| `LLEN key` 、 `LINDEX key i` | 长度、按下标取元素 | O(1)、O(N) |
| `LREM key count value` | 删除等于 value 的元素，count 为 0 表示全部 | O(N) |
| `BLPOP` / ` BRPOP key  `超时秒数 | 阻塞式弹出：列表为空时等待 | O(1) |

## 44.7.2 最近浏览与最新动态：LPUSH + LTRIM MUST KNOW

### “我最近浏览过的 20 件商品”是 List 的典型用法：新浏览的商品放到最左边，已经看过的先移除再放到最前 面，然后只保留前 20 个。示例输出：

```
127.0.0.1:6379> LPUSH minimall:history:1 15(integer) 1
127.0.0.1:6379> LPUSH minimall:history:1 10(integer) 2
127.0.0.1:6379> LPUSH minimall:history:1 6(integer) 3
127.0.0.1:6379> LREM minimall:history:1 0 15(integer) 1
127.0.0.1:6379> LPUSH minimall:history:1 15(integer) 3
127.0.0.1:6379> LTRIM minimall:history:1 0 19
```

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础 `OK`

```
127.0.0.1:6379> LRANGE minimall:history:1 0 -1
1) "15"
2) "6"
3) "10"
```

用户依次看了商品 15、10、6，又回头看了 15，于是 15 被移到最前面。 `LTRIM 0 19` 保证列表最多 20 个元 素，这一步不能省，否则列表会无限增长，最终变成大 key（44.10.4 节）；每次写入后再用 `EXPIRE` 把有效 期顺延 30 天，长期不登录的用户的记录会自动清理。“订单动态”“系统消息”这类“只关心最新 N 条” 的数据都可以这样存。

`LREM` 、 `LPUSH` 、 `LTRIM` 、 `EXPIRE` 这几条命令之间并不是原子的。同一个用户几乎不会并发浏览，偶尔顺序错 乱也无伤大雅，所以这里接受这个不完美；如果业务要求严格，可以把它们放进 Lua 脚本（44.14.3 节）。

### 44.7.3 简单队列及其局限 SHOULD KNOW

生产者 `LPUSH` ，消费者 `BRPOP` ，就是一个最简单的消息队列。 `BRPOP key 5` 在列表为空时最多等待 5 秒，有 元素进来就立即返回。示例输出：

```
127.0.0.1:6379> LPUSH minimall:queue:email "{\"orderNo\":\"20260315020000123456789\"}"(integer) 1
127.0.0.1:6379> BRPOP minimall:queue:email 5
1) "minimall:queue:email"
2) "{\"orderNo\":\"20260315020000123456789\"}"
```

它的局限决定了它只适合“丢一两条也没关系”的场景：

- **没有确认机制**：消息被 `BRPOP` 取走后，如果消费者在处理过程中崩溃，这条消息就永远消失了。可以用 `LMOVE` 把消息原子地移到“处理中”列表，处理完再删除，但重试、超时回收都要自己写。
- **没有消费组**：多个消费者只能“抢”消息，无法让“发邮件”和“加积分”两个服务各自完整地收到每一 条消息。
- **没有重试、死信、积压监控**。 需要可靠消息时，用 Redis Stream（44.14.5 节）或专业的消息队列 RabbitMQ（第 46、47 章）。

### 44.7.4 底层编码：listpack 与 quicklist ADVANCED

第 9 章比较过 `ArrayList` 与 `LinkedList` ：链表每个元素都要额外存前后指针，内存碎片多，CPU 缓存也不 友好。Redis 的 List 采用折中方案 **quicklist**：外层是双向链表，每个节点是一个 listpack（一小段连续内 存，里面紧凑地存放多个元素）。每个节点的大小由 `list-max-listpack-size` 控制，默认 `-2` 表示每个节点 不超过 8 KB； `list-compress-depth` 还可以把两端以外的节点压缩，进一步省内存。Redis 7.2 起，元素很少 的列表直接用一个 listpack 存储， `OBJECT ENCODING` 显示为 `listpack` ，变长后才转为 `quicklist` 。

### 44.8 Set：集合 MUST KNOW

Set 是**无序、元素不重复**的字符串集合，相当于第 9 章的 `HashSet` ，并且提供了交集、并集、差集运算。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

## 44.8.1 常用命令 MUST KNOW

| **命令** | **作用** | **复杂度** |
| --- | --- | --- |
| SADD key m1 \[m2 ...\] | 添加元素，返回**新增**的个数（已存在的不算） | O(1)/元素 |
| SREM key m1 \[m2 ...\] | 删除元素 | O(1)/元素 |
| SISMEMBER key m / SMISMEMBER | 是否包含某个 / 某些元素 | O(1)/元素 |
| SMEMBERS key | 返回全部元素 | O(N) |
| SCARD key | 元素个数 | O(1) |
| SINTER 、 SUNION 、 SDIFF | 交集、并集、差集，带 STORE 后缀的版本把结果存到新key | 与集合大小相关 |
| SRANDMEMBER key \[count\] / SPOP key\[count\] | 随机取元素（不删除）/ 随机弹出（删除） | O(count) |
| SSCAN key cursor | 分批遍历大集合 | 每次 O(1) |

## 44.8.2 标签、去重、共同关注与抽奖 MUST KNOW

### 商品标签： minimall:product:tags:15 存放商品 15 的标签， SISMEMBER 判断是否带某个标签。

### 去重：“每个用户每天只能领一次优惠券”。 SADD 的返回值本身就是答案：返回 1 表示第一次加入，返回 0 表示已经领过，判断和记录在一条命令里原子完成。示例输出：

127.0.0.1:6379\> SADD minimall:coupon:claimed:20260315 1 (integer) 1

127.0.0.1:6379\> SADD minimall:coupon:claimed:20260315 1 (integer) 0

### 共同关注：用户 1 关注了商家 4、7、9，用户 2 关注了 7、9、12，交集就是共同关注。示例输出：

127.0.0.1:6379\> SADD minimall:user:follow:1 4 7 9 (integer) 3

127.0.0.1:6379\> SADD minimall:user:follow:2 7 9 12 (integer) 3

127.0.0.1:6379\> SINTER minimall:user:follow:1 minimall:user:follow:2

1. "7"
2. "9"

### 抽奖：把参与者放进集合， SPOP key 2 随机抽出 2 人并从集合中移除，保证同一个人不会中两次；

### SRANDMEMBER 只抽取不移除，适合“可以重复中奖”的场景。示例输出（ SPOP 的结果是随机的）：

127.0.0.1:6379\> SADD minimall:lottery:202603 1 2 3 4 5 6 7 8 (integer) 8

127.0.0.1:6379\> SPOP minimall:lottery:202603 2

1. "3"
2. "6" 127.0.0.1:6379\> SCARD minimall:lottery:202603

(integer) 6

### 常见错误 用 Set 统计海量用户，或对大集合直接 SMEMBERS

### 错误写法：用一个 Set 记录“今天访问过首页的所有用户 ID”，再用 SMEMBERS 取出来统计。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**后果**：一千万个用户 ID 的 Set 占用几百 MB 内存； `SMEMBERS` 一次返回一千万个元素，主线程被阻塞， 网络带宽被打满。

**正确写法**：只需要人数时用 HyperLogLog（12 KB 以内，误差约 0.81%）；用户 ID 是连续整数、需要 判断“某人是否访问过”时用 Bitmap（44.14 节）；确实要遍历时用 `SSCAN` 分批取。

### 44.8.3 底层编码：intset、listpack 与 hashtable ADVANCED

元素全部是整数且不超过 `set-max-intset-entries` （默认 512）个时，Set 用 **intset**：一个有序的整数数 组，用二分查找判断元素是否存在，内存极省；元素是短字符串且不多时（默认不超过 128 个、每个不超过 64 字节，Redis 7.2+）用 **listpack**；否则转为 **hashtable**，只用 key、不用 value。上面的 `minimall:user:follow:1` 全是整数， `OBJECT ENCODING` 会显示 `intset` 。

### 44.9 Sorted Set：有序集合 MUST KNOW

Sorted Set（也叫 ZSet）在 Set 的基础上给每个元素（member）关联了一个**分数（score）**，Redis 始终 按分数从小到大维护元素的顺序。元素不重复，分数可以重复。它是排行榜、按时间排序、带权重的队列等场 景的首选。

### 44.9.1 常用命令 MUST KNOW

| **命令** | **作用** | **复杂度** |
| --- | --- | --- |
| `ZADD key score member [...]` | 添加元素或更新分数；支持 `NX` 、 `XX` 、`GT` 、 `LT` | O(log N) |
| `ZINCRBY key n member` | 分数加 n，返回新分数 | O(log N) |
| `ZSCORE key member` | 查询分数 | O(1) |
| `ZREVRANGE key start stop [WITHSCORES]` | 按分数从高到低取名次区间 | O(log N + M) |
| `ZRANGE key min max BYSCORE [LIMIT off n]` | 按分数区间取元素（Redis 6.2+ 的统一写法） | O(log N + M) |
| `ZRANK` / `ZREVRANK key member` | 正序 / 倒序名次，从 0 开始 | O(log N) |
| `ZCARD` 、 `ZCOUNT key min max` | 元素个数、分数区间内的个数 | O(1)、O(log N) |
| `ZREM key member` 、 `ZREMRANGEBYRANK key startstop` | 删除元素、按名次区间删除 | O(log N)、O(log N +M) |
| `ZUNIONSTORE dest n k1 k2 ...` | 多个有序集合求并集，分数默认相加 | 与集合大小相关 |

### 44.9.2 排行榜：每日热销 MUST KNOW

每当订单支付成功，就把商品当天的销量加上购买数量；查询时取分数最高的前 N 名。示例输出：

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础 `"1"`

```
127.0.0.1:6379> ZINCRBY minimall:rank:sales:20260315 4 15"6"
127.0.0.1:6379> ZREVRANGE minimall:rank:sales:20260315 0 2 WITHSCORES
1) "15"
2) "6"
3) "10"
4) "5"
5) "6"
6) "1"
127.0.0.1:6379> ZREVRANK minimall:rank:sales:20260315 10
(integer) 1
```

- `ZINCRBY` 的参数顺序是“key、增量、元素”，元素不存在时从 0 开始，这一点很容易写反。
- `ZREVRANGE 0 2 WITHSCORES` 取前 3 名，结果是“元素、分数”交替排列：商品 15 卖了 6 件排第一，商 品 10 卖了 5 件，商品 6 卖了 1 件。
- `ZREVRANK` 返回从 0 开始的名次，展示给用户时要加 1。
- 写入是 O(log N)，取前 M 名是 O(log N + M)，无论一天有多少订单，查询榜单都几乎不花时间。对比 在 MySQL 中每次 `GROUP BY` 再排序，差距非常明显。

分数相同的元素按**元素字符串的字典序**排列（ `ZREVRANGE` 中是字典序的倒序）。字典序里 `"9"` 大于 `"15"` ， 所以并列时谁排前面看起来是随意的。如果业务要求“先达到这个销量的排前面”，可以把时间编码进分数的 小数部分，但要注意分数是 double 类型，只有 15–16 位有效数字，整数部分越大，小数部分能放的精度就 越少。

**版本说明** **ZRANGE 的统一写法（Redis 6.2+）** Redis 6.2 起， `ZRANGE` 通过 `REV` 、 `BYSCORE` 、 `BYLEX` 、 `LIMIT` 选项统一了多个命令： `ZRANGE key 0 2` `REV WITHSCORES` 等价于 `ZREVRANGE key 0 2 WITHSCORES` ； `ZRANGE key -inf 100 BYSCORE LIMIT 0 10` 等价于 `ZRANGEBYSCORE key -inf 100 LIMIT 0 10` 。官方文档把 `ZREVRANGE` 、 `ZRANGEBYSCORE` 等标记为 “可以被替代”，但它们仍然完全可用。网上资料和 Spring Data Redis 的方法名

（ `reverseRangeWithScores` ）大多沿用旧命令的叫法，两种写法你都要认识。

### 44.9.3 延迟任务：分数就是执行时间 SHOULD KNOW

把分数设为任务的执行时间（毫秒时间戳），就得到一个按时间排序的任务表。例如“订单 30 分钟未支付自 动取消”：下单时把订单号加入有序集合，分数为下单时间加 30 分钟。示例输出：

后台每秒用 `BYSCORE` 查询“执行时间已到”的任务，逐个 `ZREM` ：多个实例同时轮询时，只有 `ZREM` 返回 1 的那个实例真正“抢到”了任务，再去执行取消。这个方案简单，但要自己处理轮询间隔、实例崩溃导致任务 丢失、失败重试等问题。本书在第 47 章用 RabbitMQ 的 TTL + 死信交换机实现同样的需求，它在可靠性上 更完整。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

### 44.9.4 底层编码：listpack 与跳表 ADVANCED

元素不超过 `zset-max-listpack-entries` （默认 128）个、每个元素不超过 `zset-max-listpack-value` （默认 64 字节）时，有序集合用 listpack 按分数顺序紧凑存放；超过后转换为 **跳表（Skip List）+ 哈希表** 的组 合：哈希表负责 `member → score` 的 O(1) 查询（ `ZSCORE` ），跳表负责按分数排序和范围查询。

**深入原理** **跳表如何做到 O(log N) ADVANCED** 跳表是在有序链表上加了多层“快速通道”。最底层包含所有节点；每个节点以一定概率（Redis 中是 1/4）出现在更高一层，层数越高节点越稀疏，最多 32 层。查找时从最高层开始向右走，下一个节点的 分数超过目标就下降一层继续，像坐地铁时先乘快线、快到站再换慢线：

```
L3: head ----------------------------------------> [15:6] ----> NULLL2: head ------------> [6:1] --------------------> [15:6] ----> NULL
```

`L1: head ------------> [6:1] ------> [10:5] -----> [15:6] ----> NULL` （节点写作`  [member:score] `，按分数从小到大排列）

Redis 还在每个指针上记录了“跨度（span）”，即这一步跨过了多少个节点，所以沿路径把跨度加起 来就得到名次， `ZRANK` 同样是 O(log N)。

为什么不用平衡树（如红黑树）？跳表的实现和调试简单得多；范围查询只需找到起点后沿底层链表顺 序前进；通过调整“升层概率”还能在内存与速度之间取舍。Redis 的命令在单线程中执行，平衡树在 并发方面的优势在这里也用不上。

### 44.10 Key 设计规范 MUST KNOW

key 是 Redis 中唯一的“索引”：你只能按 key 找数据，没有 SQL 可以兜底。key 设计得好，数据好找、好 管理、好清理；设计得随意，就会出现 44.6 节那样的撞名事故，或者线上满是没人认领、永不过期的垃圾。

### 44.10.1 命名格式：业务:对象:标识 MUST KNOW

本书统一使用小写字母和冒号分隔的层级格式： **业务:对象:标识** ，需要时再加用途或维度，例如 `minimall:product:1001` 表示 MiniMall 中 ID 为 1001 的商品（第 45 章的商品详情缓存就用这种格式）。 冒号是社区约定，RedisInsight 等工具会按冒号把 key 组织成树形目录。本章用到的 key 汇总如下：

| **key 示例** | **类型** | **过期时间** | **说明** |
| --- | --- | --- | --- |
| `minimall:sms:code:13800000001` | String | 5 分钟 | 短信验证码 |
| `minimall:sms:cooldown:13800000001` | String | 60 秒 | 发送冷却标记 |
| `minimall:sms:count:13800000001:20260315` | String | 1 天 | 当天发送次数 |
| `minimall:sms:fail:13800000001` | String | 5 分钟 | 验证码输错次数 |
| `minimall:cart:1` | Hash | 30 天（滑动） | 用户 1 的购物车 |
| `minimall:history:1` | List | 30 天 | 最近浏览，最多 20 个 |
| `minimall:product:views:15` | String | 不过期 | 商品 15 的累计浏览量 |
| `minimall:rank:sales:20260315` | ZSet | 8 天 | 当天热销榜 |

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

### 44.10.2 可读性、长度与集中管理 MUST KNOW

key 越长越容易读懂，但每个 key 都实实在在地占内存。一亿个 key，每个多出 20 字节，就是 2 GB。经验 是：**优先保证可读，规模极大时再缩写**，缩写也要整个团队统一（例如 `minimall:p:v:15` ），不要各写各的。 key 的拼接不能散落在各个类里，否则迟早有人拼错或撞名。第 7 章用常量类保存 key 前缀，本章更进一 步，用静态工厂方法集中生成完整的 key：

`src/main/java/com/example/minimall/cache/RedisKeys.java`**（节选）** **Java** `public` `final` `class` `RedisKeys` {

 `private` `static` `final` `String PREFIX = "minimall:"`; ` /**  `_日期格式_`  yyyyMMdd `_，例如_`  20260315 */ `

```
    private static final DateTimeFormatter DAY = DateTimeFormatter.BASIC_ISO_DATE;    private RedisKeys() {
```

 } ` /**  `_短信验证码：_`String`_，_` TTL 5  `_分钟_`  */ `

```
    public static String smsCode(String phone) {        return PREFIX + "sms:code:" + phone;
```

 } ` /**  `_每日销量榜：_`Sorted Set`_，_` member  `_为商品_`  ID `_，_` score  `_为当天销量_`  */ `

```
    public static String dailySalesRank(LocalDate day) {        return PREFIX + "rank:sales:" + day.format(DAY);
```

 } `// ……`_其余方法见配套源码_

```
}
```

每个方法的注释写明了数据结构和过期时间，这份类本身就是“Redis 数据字典”。另外三条规则：

- **value 的格式变化时，key 也要变**。例如购物车从 String 改为 Hash 时使用 `minimall:cart:v2:1` ，新旧 数据互不干扰，旧 key 自然过期（44.6.4 节的调试训练）。
- **不要把敏感信息明文写进 key**。key 会出现在 `SCAN` 结果、慢日志、监控和图形化工具里。本章为了直观 使用了手机号；对安全要求高的系统，可以用手机号的 HMAC 值代替（迷你项目扩展挑战）。
- **不要在 key 中随意使用** `{}` ，它在集群模式下有特殊含义（44.13.3 节）。

### 44.10.3 每类 key 都要有过期策略 MUST KNOW

上表中，除了浏览量，每个 key 都有过期时间。这不是偶然：**Redis 的内存是有限的，没有过期时间的 key** **会一直占着内存，直到有人手动删除它**，而通常没有人会记得。

**开发者思维** **所有 key 都必须设置过期时间吗？** 要先区分 key 里存的是什么：

- **缓存（数据库中有一份完整的副本）**：必须设置过期时间。即使删除缓存的代码出了 bug，过期时 间也能保证脏数据最终消失。第 45 章还会给过期时间加上随机值，避免大量缓存同时失效。
- **临时状态（验证码、冷却标记、计数窗口）**：过期时间就是业务规则本身，必须设置。
- **只存在于 Redis 中的数据（浏览量计数）**：不能随便设置过期时间，否则过期即丢失。这类数据要 有“落地”方案，例如定时同步到 MySQL（第 57 章定时任务），并且要估算它的总量：每件商品 一个计数器，一百万件商品也只占几十 MB，可以接受。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

所以规则是：**每一类 key 都要有明确的生命周期，并写在** `RedisKeys` **的注释里**；“不过期”也必须是 经过思考的决定，而不是忘了。

### 44.10.4 大 key 与热 key MUST KNOW

**大 key（Big Key）**指 value 太大的 key。常见的经验标准是：String 超过 10 KB，或者集合类型的元素超过

5000 个（各公司的标准略有不同）。它的危害包括：读写一次就占用大量网络带宽； `HGETALL` 、 `DEL` 这类 O(N) 命令阻塞主线程；在集群中造成各节点内存不均衡；主从复制和数据迁移变慢。

| **排查手段** | **说明** |
| --- | --- |
| `redis-cli --bigkeys` | 用 `SCAN` 遍历全库，报告每种类型中元素最多的 key |
| `redis-cli --memkeys` | 同上，但按内存占用统计 |
| `MEMORY USAGE key` | 估算单个 key 的内存 |

处理办法：**拆分**（例如把一个巨大的 Hash 按 ID 取模拆成 100 个小 Hash）、**只存必要字段**、**压缩**，以及用 `UNLINK` 或 `HSCAN` + `HDEL` 分批删除，避免一次 `DEL` 阻塞。

**热 key（Hot Key）**指访问量远高于其他 key 的 key，例如秒杀商品的详情缓存。所有请求都落到它所在的 那一个 Redis 节点，即使集群有 10 个节点也帮不上忙。排查可以用 `redis-cli --hotkeys` （要求淘汰策略是 LFU，44.11.2 节），或者在客户端统计访问频率。处理办法：在应用内加一层本地缓存（第 45 章的多级缓 存）；把热 key 复制成多份（如 `...:15:0` 到 `...:15:9` ），读取时随机挑一份；读请求分摊到从节点 （44.13 节）。

**常见错误** **把一整张表塞进一个 key**

**错误写法**：为了“方便”，把所有商品放进一个 Hash： `HSET minimall:products 1 "{...}" 2 "{...}"`

`...` ，商品列表页直接 `HGETALL minimall:products` 。

**后果**：商品增长到几十万件时，这个 key 有几百 MB；每次 `HGETALL` 都阻塞主线程并占满带宽，删除它 时 Redis 卡顿数秒；集群中所有请求都打到同一个节点。

**正确写法**：一个对象一个 key（ `minimall:product:1001` ），按需 `MGET` 批量读取；列表、分页、筛选这 类查询交给 MySQL（第 38 章），Redis 只缓存单个对象或小而稳定的结果集。

**最佳实践** **key 设计清单**

1. 格式统一： 业务:对象:标识`[:`用途或维度\] ，全部小写，冒号分隔。
2. 集中生成：所有 key 只能通过 `RedisKeys` 这样的类生成，注释写明数据结构和过期时间。
3. 生命周期明确：缓存和临时状态必须设置过期时间；不过期的数据要有落地方案和容量估算。
4. 控制大小：String 不超过 10 KB，集合元素不超过数千个，列表一定配合 `LTRIM` 。
5. 可演进：value 格式变化时换 key（加版本号），不要原地改变数据结构。
6. 保护隐私：key 中不放明文的密码、Token、身份证号等敏感数据。

| Java 后端开发完整自学教材 · 第三卷（下） |  | 第 44 章 Redis 基础 |
| --- | --- | --- |
| **44.11 过期与淘汰 SHOULD KNOW** | **44.11 过期与淘汰 SHOULD KNOW** | **44.11 过期与淘汰 SHOULD KNOW** |
| **44.11.1 过期的 key 是怎样被删除的**  | **SHOULD KNOW** |  |

设置了过期时间的 key，Redis 会把它的到期时刻（毫秒时间戳）记在一张单独的“过期字典”里。到期的 key 并不是在那一毫秒被删掉的，Redis 同时使用两种策略：

- **惰性删除（Lazy Expiration）**：任何命令访问一个 key 之前，先检查它是否已经到期；到期了就当场删 除，并当作 key 不存在处理。
- **定期删除（Active Expiration）**：后台定时任务每秒执行若干次（由配置 `hz` 决定，默认 10），每次在 限定的时间内抽查一批设置了过期时间的 key，删除其中已到期的；如果这一批中到期的比例较高，说明 还有很多过期 key，就继续清理，否则结束本轮。

定时任务 客户端访问 key

每秒约 10 次

在时间限额内 已经到期？

抽查一批带过期时间的 key

| 否 | 是 |  |  |
| --- | --- | --- | --- |
|  | 删除 key |  |  |
| 正常执行命令 | 按不存在处理 | 删除已到期的 key | 是 |

按不存在处理

到期比例高？

否

本轮结束

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

为什么不在到期瞬间精确删除？给每个 key 设一个定时器的开销太大；只靠惰性删除，那些再也没人访问的 过期 key 会永远占着内存；而一次性扫描全部 key 又会阻塞主线程。两者结合，是用很小的 CPU 开销换取 “过期 key 最终都会被清理”。由此带来两个你需要知道的现象：过期的 key 可能还会在内存中停留一小段 时间（但读不到它）；从节点（44.13 节）不会自己删除过期 key，而是等待主节点同步过来的删除命令，不 过从节点上读取已到期的 key 同样返回空。

### 44.11.2 内存满了怎么办：maxmemory 与淘汰策略 SHOULD KNOW

`maxmemory` 设置 Redis 最多使用多少内存。它的默认值是 0，在 64 位系统上表示**不限制**，官方 Docker 镜像 也是如此：Redis 会一直增长，直到被操作系统或容器的内存限制强制杀掉。生产环境必须显式设置，并为 `fork` 时的写时复制（44.12.1 节）和各种缓冲区留出余量，通常设为可用内存的 70% 左右。 内存达到上限后，再执行需要更多内存的写命令时，Redis 按 **淘汰策略（Eviction Policy）** `maxmemory-` `policy` 决定怎么办：

| **策略** | **淘汰范围** | **淘汰规则** |
| --- | --- | --- |
| `noeviction` （默认） | 不淘汰 | 写命令直接报错，读命令正常 |
| `allkeys-lru` | 所有 key | 最近最少使用（Least Recently Used） |
| `allkeys-lfu` | 所有 key | 使用频率最低（Least Frequently Used，Redis4.0+） |
| `allkeys-random` | 所有 key | 随机 |
| `volatile-lru` / `volatile-lfu` /`volatile-random` | 只淘汰设置了过期时间的key | 同上 |
| `volatile-ttl` | 只淘汰设置了过期时间的key | 剩余时间最短的先淘汰 |

`noeviction` 下写入失败的报错是： `(error) OOM command not allowed when used memory > 'maxmemory'.` 。 在 Java 中它会以 `RedisSystemException` 的形式出现。

Redis 的 LRU 是**近似 LRU**：它不维护一条全局的访问顺序链表（那要给每个 key 额外加两个指针），而是每 次随机抽取若干个 key（ `maxmemory-samples` ，默认 5），淘汰其中最久没被访问的。LFU 则为每个 key 维护 一个按对数增长、随时间衰减的访问计数，更能识别“长期热门”的数据，不会因为一次偶然的批量扫描就把 热点挤出去。

官方镜像没有配置文件，可以在启动参数中设置，也可以运行时修改。示例输出：

`CONFIG SET` 立即生效，但只存在于内存中，重启就丢了；没有配置文件时 `CONFIG REWRITE` 也无法把它写回 去。所以要把参数写进启动命令： `docker run ... redis:7.4 redis-server --maxmemory 256mb --` `maxmemory-policy allkeys-lru` 。运行中用 `INFO memory` 查看 `used_memory_human` 、 `maxmemory_human` 、

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

`maxmemory_policy` ，用 `INFO stats` 查看 `expired_keys` （过期删除数）和 `evicted_keys` （被淘汰数）。 `evicted_keys` 持续增长，说明内存不够用了。

**开发者思维** **缓存和“不能丢的数据”能放在同一个 Redis 里吗？** 假设 MiniMall 把商品缓存和短信验证码放在同一个实例里，并配置了 `allkeys-lru` 。大促期间缓存暴 涨，内存打满，Redis 开始淘汰“最近最少使用”的 key，刚发出去还没被读取的验证码恰好符合条 件，用户输入正确的验证码却被告知“已过期”。换成 `noeviction` 呢？内存满时缓存写不进去还能 忍，验证码也发不出去了。

`volatile-*` 策略看起来是折中：给缓存设置过期时间，给要保护的数据不设置。但验证码本身就必须有 过期时间，这条路走不通。更清晰的做法是**按用途拆分实例**：缓存实例用 `allkeys-lru` 或 `allkeys-` `lfu` ，允许淘汰；存放验证码、计数、排行等数据的实例用 `noeviction` ，配合容量规划和 `used_memory` 监控告警，保证永远不会走到淘汰那一步。

### 44.12 持久化：RDB 与 AOF SHOULD KNOW

内存中的数据，进程一退出就没了。**持久化（Persistence）**就是把内存中的数据保存到磁盘，让 Redis 重启 后能恢复。Redis 提供两种机制。

**通俗理解** **给仓库拍照，还是记流水账** RDB 像每隔一段时间给整个仓库拍一张照片：照片小、看一眼就知道全貌，但两次拍照之间进出的货， 照片上没有。AOF 像记流水账：每进出一件货就记一笔，什么都不会漏，但账本越记越厚，恢复时要从 头核对一遍。回到技术上：RDB 是某一时刻的全量快照，AOF 是写命令日志，两者的取舍是“恢复速 度、文件大小”与“丢失多少数据”之间的权衡。

### 44.12.1 RDB：定时拍快照 SHOULD KNOW

**RDB（Redis Database）**在某个时间点把全部数据写成一个紧凑的二进制文件 `dump.rdb` 。手动执行 `SAVE` 会在主线程中生成快照，期间阻塞所有命令，生产环境不要使用； `BGSAVE` 则 `fork` 一个子进程来写文件，主 进程继续服务。没有配置文件时，Redis 7.4 默认的自动快照规则是 `save 3600 1 300 100 60 10000` ，含义是 “3600 秒内至少 1 次修改，或 300 秒内至少 100 次修改，或 60 秒内至少 10000 次修改”时自动执行 `BGSAVE` 。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

客户端 Redis 主进程 子进程 磁盘

BGSAVE（或满足 save 条件）

| Background saving startedloop \[子进程写快照期间\]SET、INCR 等写命令 | fork，父子进程共享同一份内存页 | 写入临时 RDB 文件 |
| --- | --- | --- |
| Background saving startedloop \[子进程写快照期间\]SET、INCR 等写命令 | 被修改的页先复制一份再写（写时复制） | 写入临时 RDB 文件 |
|  | 被修改的页先复制一份再写（写时复制） | 写入临时 RDB 文件 |
|  | 被修改的页先复制一份再写（写时复制） | 写完后替换 dump.rdb |

完成后退出

`fork` 之后，父子进程共享同一份物理内存，只有被修改的内存页才会复制一份，这叫**写时复制（Copy-On-** **Write）**。子进程看到的是 `fork` 那一刻的数据，所以快照是一致的。代价有两个： `fork` 本身需要复制页 表，内存越大耗时越长，可能让主线程停顿几十到上百毫秒；快照期间写入越多，被复制的页越多，内存占用 最多可能接近翻倍。这就是 44.11.2 节要给 `maxmemory` 留余量、44.3.1 节日志提醒设置 `vm.overcommit_memory` 的原因。

RDB 文件小、恢复快，适合做备份和灾难恢复；缺点是两次快照之间的写入，在宕机时全部丢失。

### 44.12.2 AOF：记录每一条写命令 SHOULD KNOW

**AOF（Append Only File）**把每一条写命令追加到日志文件中，重启时按顺序重放这些命令来恢复数据，默 认关闭（ `appendonly no` ）。写日志之后多久刷到磁盘，由 `appendfsync` 决定：

| `appendfsync` | **行为** | **宕机时最多丢失** | **性能** |
| --- | --- | --- | --- |
| `always` | 每条写命令都刷盘 | 几乎不丢 | 最慢 |
| `everysec` （默认） | 后台线程每秒刷盘一次 | 约 1 秒（极端情况下略多） | 接近不开 AOF |
| `no` | 由操作系统决定何时刷盘 | 可能几十秒 | 最快 |

日志会越写越大（对同一个计数器 `INCR` 一万次，就有一万条记录），所以 Redis 会在文件增长到一定程度

后执行 **AOF 重写（Rewrite）**：由子进程根据当前数据生成一份等价的最小命令集，替换旧日志。Redis 7.0 起 AOF 采用多文件（Multi-Part AOF）格式，存放在 `appendonlydir` 目录中：一个基础文件、若干增量文 件和一个清单文件。

### 44.12.3 混合持久化与重启恢复 SHOULD KNOW

`aof-use-rdb-preamble yes` （默认开启）让 AOF 重写时把基础文件写成 RDB 格式，之后的增量仍是命令日

志。这样既有 RDB 的加载速度，又有 AOF 的低丢失量，称为**混合持久化**。重启时，如果开启了 AOF，

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

Redis 从 AOF 恢复（它的数据更完整），否则从 RDB 恢复。 用 Docker 开启 AOF，并把数据目录挂载到 Docker 卷上，删除容器后数据也不会丢（如果 44.3.1 节的同名 容器 `redis` 还在，先用 `docker rm -f redis` 删除它，否则 `docker run` 会因为容器名冲突而失败）：

**Shell**

```
docker run -d --name redis -p 127.0.0.1:6379:6379 -v minimall-redis-data:/data \  redis:7.4 redis-server --appendonly yes
docker exec redis ls /data/appendonlydir
```

示例输出：

```
appendonly.aof.1.base.rdbappendonly.aof.1.incr.aof
appendonly.aof.manifest
```

`base.rdb` 后缀说明基础文件是 RDB 格式，这就是混合持久化。

| **对比项** | **RDB** | **AOF** |
| --- | --- | --- |
| 内容 | 某一时刻的全量快照 | 写命令日志 |
| 丢失量 | 上次快照之后的全部写入 | `everysec` 下约 1 秒 |
| 文件大小与恢复速度 | 小、快 | 大、慢（混合持久化后改善） |
| 主要开销 | 定期 `fork` | 持续写日志、定期重写 |
| 适合 | 备份、灾难恢复、可以接受丢失的缓存 | 不想丢数据的计数、排行、会话等 |

**警告** **Redis 不是“丢了也无所谓”的东西** “Redis 只是缓存，丢了从数据库重建就好”这句话只对纯缓存成立。本章的浏览量、热销榜、验证 码、购物车，只存在于 Redis 中：没有持久化时，一次重启就会让所有用户的购物车清空、浏览量归 零。即使只放缓存，Redis 重启后缓存全部失效，所有请求瞬间打到 MySQL，也可能把数据库压垮（第 45 章的缓存雪崩）。

所以：不想丢的数据开启 AOF（ `everysec` ），并定期把 RDB 文件复制到其他机器做备份；同时记住 Redis 的持久化并不等于 MySQL 级别的可靠， `everysec` 会丢约 1 秒的数据，主从切换也可能丢失最近 的写入。真正不能丢的数据（订单、支付），必须以 MySQL 为准。

### 44.13 高可用简介：主从、哨兵与集群 ADVANCED

一台 Redis 是一个**单点故障（Single Point of Failure）**：它宕机时，验证码发不出去、购物车打不开，缓 存全部失效。高可用（High Availability）方案解决“挂了怎么办”，分片方案解决“一台装不下、扛不住怎 么办”。实际工作中多数团队直接使用云厂商托管的 Redis，但你需要理解这三种架构的原理，才能读懂它们 的配置和故障报告。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

### 44.13.1 主从复制 ADVANCED

在从节点上执行 ` REPLICAOF  `主节点地址 端口 （旧名 `SLAVEOF` ），它就会复制主节点的数据：第一次连接时， 主节点生成 RDB 快照发送给从节点（全量同步），之后把每一条写命令持续发送过去；短暂断线重连后，可 以从复制积压缓冲区中补发缺失的部分（部分重同步）。从节点默认只读，可以分担读请求。 复制是**异步**的：主节点执行完写命令就返回给客户端，不等从节点确认。所以从节点的数据可能稍微落后（复 制延迟），刚写入就去从节点读，可能读到旧值；主节点在命令同步出去之前宕机，这部分写入就丢了。

### 44.13.2 哨兵 Sentinel ADVANCED

主从复制本身不会自动切换：主节点宕机后，需要有人把一个从节点提升为新的主节点，并通知所有客户端。 **哨兵（Sentinel）**就是负责这件事的独立进程：多个哨兵持续监控主从节点，当足够多的哨兵（达到法定人数 quorum）都认为主节点不可用时，选出一个从节点提升为主节点，并让其他从节点改为复制它。客户端不再 直接配置主节点地址，而是问哨兵“现在的主节点是谁”。

MiniMall 应用 向哨兵询问主节点地址

哨兵 1 哨兵 2 哨兵 3

监控 监控 监控

主节点 读写

异步复制 异步复制

从节点 1 从节点 2 只读 只读

哨兵至少部署 3 个，并分散在不同的机器上，避免单个哨兵误判或者哨兵自身成为单点。Spring Boot 中改 用 `spring.data.redis.sentinel.master` （主节点组的名字）和 `spring.data.redis.sentinel.nodes` （哨兵地 址列表）配置，Lettuce 会自动发现并跟随新的主节点。

### 44.13.3 集群 Cluster ADVANCED

主从加哨兵解决了“挂了怎么办”，但所有数据仍在一个主节点上，内存和写入能力受单机限制。**Redis** **Cluster** 把数据分片到多个主节点上：整个键空间被划分为 **16384 个哈希槽（Hash Slot）**，每个 key 按 `CRC16(key) mod 16384` 落到一个槽，每个主节点负责一部分槽，并且各自带有从节点做故障切换。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

- 客户端连到任意节点执行命令，如果 key 不归这个节点管，节点返回 ` MOVED  `槽号 正确节点地址 重定向， 智能客户端（Lettuce 就是）会缓存槽与节点的对应关系，之后直接发往正确的节点。用 redis-cli 连接集 群要加 `-c` 参数，让它自动跟随重定向。
- 一条命令涉及多个 key 时（ `MGET` 、 `SINTER` 、事务、Lua 脚本），这些 key 必须在同一个槽中，否则报 `CROSSSLOT Keys in request don't hash to the same slot` 。解决办法是**哈希标签（Hash Tag）**：key 中 `{}` 内的部分才参与计算槽，例如 `minimall:{user:1}:cart` 与 `minimall:{user:1}:history` 一定在同 一个槽。
- 集群只支持 0 号数据库。Spring Boot 中用 `spring.data.redis.cluster.nodes` 配置节点列表。

| **方案** | **解决的问题** | **没有解决的问题** |
| --- | --- | --- |
| 主从复制 | 数据冗余、读扩展 | 主节点宕机需要人工切换 |
| 主从 + 哨兵 | 自动故障切换 | 容量和写入能力仍受单机限制 |
| 集群 | 数据分片、水平扩展，并自带故障切换 | 多 key 操作受槽位限制，运维更复杂 |

无论哪种方案，复制都是异步的，故障切换时都可能丢失最近的少量写入。这一点会在第 45 章讨论分布式锁 的可靠性时再次出现。

### 44.14 其他能力 SHOULD KNOW

### 44.14.1 Pipeline：减少网络往返 SHOULD KNOW

逐条发送 100 条命令，就有 100 次网络往返（RTT）。如果一次往返 0.5 毫秒，光等网络就要 50 毫秒，而 Redis 执行它们可能总共只需要 0.1 毫秒。**Pipeline（管道）**让客户端把多条命令一次性发出去，再一次性读 取全部结果，100 次往返变成 1 次。Spring Data Redis 中这样写：

**Java**

`/** Pipeline`_：一次网络往返发出多条命令，返回值按命令顺序排列_`  */ ` `List<Object> pipeline(List<Long> productIds) {`

```
    return redis.executePipelined((RedisCallback<Object>) connection -> {        StringRedisConnection conn = (StringRedisConnection) connection;
        for (Long id : productIds) {
            conn.incr(RedisKeys.productViews(id));
```

 } `return` `null`; ` //  `_结果由_`  executePipelined  `_收集_

```
    });}
```

`StringRedisTemplate` 传进回调的连接实际上是 `StringRedisConnection` ，可以直接用字符串作参数；回调中 每条命令的结果都暂时拿不到（它们还没执行），必须返回 `null` ，所有结果按顺序出现在 `executePipelined` 的返回列表里。要注意：**Pipeline 不是原子的**，其他客户端的命令可能插在中间执行；一 批不要太大（几百到上千条为宜），否则客户端和服务端都要缓存大量的请求与结果。 `MGET` 、 `MSET` 本身就 是一条命令，能用它们时优先用它们。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

## 44.14.2 事务 MULTI/EXEC：不是 ACID SHOULD KNOW

### MULTI 开始一个事务，之后的命令只进入队列（返回 QUEUED ）， EXEC 时一次性按顺序执行，执行期间不会 插入其他客户端的命令。但它与第 23 章 MySQL 的事务有本质区别：没有回滚。示例输出：

127.0.0.1:6379\> MULTI OK

127.0.0.1:6379(TX)\> INCR minimall:stat:orders:20260315 QUEUED

127.0.0.1:6379(TX)\> HSET minimall:stat:orders:20260315 paid 1 QUEUED

127.0.0.1:6379(TX)\> INCR minimall:stat:paid:20260315 QUEUED

127.0.0.1:6379(TX)\> EXEC

1. (integer) 1
2. (error) WRONGTYPE Operation against a key holding the wrong kind of value
3. (integer) 1

第 2 条命令在执行时出错，第 1、3 条照样生效，已经执行的不会撤销。只有在入队阶段就能发现的错误（命 令不存在、参数个数不对）才会让整个事务被放弃， EXEC 返回 (error) EXECABORT Transaction discarded because of previous errors. 。 WATCH key 可以实现乐观锁： EXEC 之前被监视的 key 被其他客户端修改 过，整个事务就不执行， EXEC 返回空，由客户端重试。在 Spring 中，事务的几条命令必须在同一个连接上 执行，所以要用 SessionCallback （见配套源码 RedisApiSnippets ）。实际开发中，“多条命令要原子执 行”的需求更常用下一节的 Lua 脚本来满足。

## 44.14.3 Lua 脚本：把多条命令变成一个原子操作 MUST KNOW

### Redis 内置了 Lua 解释器。 EVAL 执行一段 Lua 脚本，整个脚本执行期间不会插入任何其他命令，相当于一

### 条自定义的原子命令。脚本通过 KEYS 数组接收 key、通过 ARGV 数组接收其他参数，用 redis.call 执行 Redis 命令。44.5.5 节的“INCR + EXPIRE”缺口，用脚本就能补上。示例输出：

127.0.0.1:6379\> EVAL "local c = redis.call('INCR', KEYS\[1\]) if c == 1 then redis.call('EXPIRE', KEYS\[1\], ARGV\[1\]) end return c" 1 minimall:sms:count:demo 86400

(integer) 1 127.0.0.1:6379\> TTL minimall:sms:count:demo

(integer) 86398

### （ EVAL 命令实际输入时写在一行，这里按页面宽度折行。） EVAL 后面依次是脚本、key 的个数（1）、 key、其他参数。在 Spring 中把脚本定义为 RedisScript 常量，交给 execute 执行，这是本章实战使用的 计数器组件：

**src/main/java/com/example/minimall/cache/RedisCounter.java** **Java**

package com.example.minimall.cache;

import org.springframework.data.redis.core.StringRedisTemplate; import org.springframework.data.redis.core.script.RedisScript;

import org.springframework.stereotype.Component;

import java.time.Duration; import java.util.List;

_/\*\* 带过期时间的计数器：INCR + EXPIRE 放进同一个 Lua 脚本，两步一起成功（44.14.3 节） \*/_ @Component

public class RedisCounter {

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

 static final RedisScript\<Long\> INCR\_WITH\_TTL = RedisScript.of(""" local count = redis.call('INCR', KEYS\[1\])

 if count == 1 then redis.call('EXPIRE', KEYS\[1\], ARGV\[1\])

 end return count

 """, Long.class);

 private final StringRedisTemplate redis;

 public RedisCounter(StringRedisTemplate redis) { this.redis = redis;

 }

 _/\*\* 计数加 1 并返回新值；第一次计数时为 key 设置 ttl \*/_ public long incrementWithTtl(String key, Duration ttl) {

 Long count = redis.execute(INCR\_WITH\_TTL, List.of(key), String.valueOf(ttl.toSeconds()));

 if (count == null) { _// 只有在 pipeline 或事务中执行时才会是 null_ throw new IllegalStateException("counter script returned null, key=" + key); }

 return count; }

}

### RedisScript.of(脚本, Long.class) 声明返回类型：Lua 的整数返回给 Java 时是 Long 。Spring 执行脚本时

先用 EVALSHA 按脚本的 SHA1 摘要执行，Redis 还没缓存这段脚本时再退回 EVAL ，避免每次都传输脚本全 文。参数用 StringRedisTemplate 的字符串序列化器传递，所以秒数要先转成字符串。 使用 Lua 的三条纪律：**脚本要短**，它执行期间所有客户端都在等待，超过 busy-reply-threshold （默认 5 秒）后其他客户端会收到 BUSY 错误；**脚本访问的 key 都要通过 KEYS 传入**，不要在脚本里拼接 key，集群 模式下这些 key 还必须在同一个槽中；**脚本中不要使用随机数、当前时间这类不确定的值**做写入判断。Redis

### 7.0 还引入了 Functions（ FUNCTION LOAD 、 FCALL ），可以把脚本作为“库”持久地加载到服务器中。

## 44.14.4 Pub/Sub：发布与订阅 ADVANCED

### SUBSCRIBE channel 订阅一个频道， PUBLISH channel message 向频道发送消息，所有此刻在线的订阅者都会

### 收到。在一个终端订阅、另一个终端发布，示例输出：

127.0.0.1:6379\> SUBSCRIBE minimall:channel:product-changed

1. "subscribe"
2. "minimall:channel:product-changed"
3. (integer) 1

<div></div>

1. "message"
2. "minimall:channel:product-changed"
3. "15"

前三行是订阅成功的确认，后三行是收到的一条消息。等待消息期间，Redis 7.4 的 redis-cli 会在最后一行显 示提示 Reading messages... (press Ctrl-C to quit or any key to type command) ，收到消息时这行提示 会被擦掉；按 Ctrl-C 退出订阅。另一个终端执行 PUBLISH minimall:channel:product-changed 15 ，返回 (integer) 1 ，表示有 1 个订阅者收到了。Pub/Sub 是“发完即忘”的：消息不落盘、没有确认，订阅者不 在线时消息直接丢失。它适合“丢了也能容忍”的通知，例如商品价格变更后通知各个实例清理本地缓存（第

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

### 45 章多级缓存）；需要可靠投递的业务消息应该交给 RabbitMQ（第 46 章）。Java 中发布消息用 redis.convertAndSend(channel, message) ，订阅需要配置 RedisMessageListenerContainer 。

## 44.14.5 Stream：持久化的消息流 ADVANCED

### Redis 5.0 引入的 Stream 是一个只追加的消息日志：消息会被保存，支持消费组（Consumer Group）、消 息确认和未确认消息列表（PEL），弥补了 List 队列和 Pub/Sub 的缺陷。示例输出：

127.0.0.1:6379\> XADD minimall:stream:order-paid \* orderNo 20260315020000123456789 amount 459 "1773540000123-0"

127.0.0.1:6379\> XGROUP CREATE minimall:stream:order-paid points 0 OK

127.0.0.1:6379\> XREADGROUP GROUP points c1 COUNT 10 STREAMS minimall:stream:order-paid \>

1. 1\) "minimall:stream:order-paid" 2) 1) 1) "1773540000123-0"

 2) 1) "orderNo" 2) "20260315020000123456789"

 3) "amount" 4) "459"

127.0.0.1:6379\> XACK minimall:stream:order-paid points 1773540000123-0 (integer) 1

- 表示由 Redis 生成消息 ID（毫秒时间戳加序号）； XGROUP CREATE ... 0 创建消费组 points 并从头开始 消费； XREADGROUP 中的 \> 表示“读取还没分配给本组任何消费者的新消息”；处理完用 XACK 确认，没有 确认的消息留在 PEL 中，可以被重新认领。Stream 适合已经有 Redis、消息量不大、不想再引入一个中间件 的场景；但它受内存容量限制，持久化保证也弱于专业的消息队列。本书的可靠消息方案使用 RabbitMQ （第 46、47 章）。

## 44.14.6 Bitmap 与 HyperLogLog ADVANCED

### Bitmap（位图）不是一种独立的类型，而是把 String 当成一串二进制位来操作： SETBIT key 偏移量 1 、

### GETBIT 、 BITCOUNT （统计 1 的个数）。用户每月签到只需要 31 个二进制位，用户 1 在 2026 年 3 月 15 日 签到，就把偏移量 14 置为 1。示例输出：

127.0.0.1:6379\> SETBIT minimall:sign:1:202603 14 1 (integer) 0

127.0.0.1:6379\> GETBIT minimall:sign:1:202603 14 (integer) 1

127.0.0.1:6379\> BITCOUNT minimall:sign:1:202603 (integer) 1

### SETBIT 返回的是这一位原来的值。Bitmap 也可以用用户 ID 作为偏移量，记录“今天哪些用户活跃过”，一 千万用户只需约 1.2 MB；但 ID 很大且稀疏时会浪费空间（偏移量为一亿就要分配约 12 MB）。 HyperLogLog 用于基数统计（统计不重复元素的个数），例如商品详情页的每日独立访客数（UV）：

127.0.0.1:6379\> PFADD minimall:uv:product:15:20260315 user:1 user:2 user:1 (integer) 1

127.0.0.1:6379\> PFCOUNT minimall:uv:product:15:20260315 (integer) 2

### 无论加入多少个元素，一个 HyperLogLog 最多只占 12 KB，代价是结果是估算值，标准误差约 0.81%，并 且无法取出具体有哪些元素。 PFMERGE 可以合并多天的数据求“一周 UV”。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

| **能力** | **解决的问题** | **局限** |
| --- | --- | --- |
| Pipeline | 批量命令减少网络往返 | 不是原子的 |
| MULTI/EXEC | 多条命令按顺序执行，不被插入 | 不能回滚 |
| Lua 脚本 | 自定义原子操作（判断 + 写入） | 脚本过长会阻塞所有客户端 |
| Pub/Sub | 实时广播通知 | 不持久化，离线即丢失 |
| Stream | 持久化消息、消费组、确认 | 受内存限制，可靠性弱于专业 MQ |
| Bitmap | 海量布尔状态（签到、活跃） | ID 稀疏时浪费空间 |
| HyperLogLog | 海量去重计数（UV） | 结果有误差，不能列出元素 |

### 44.15 Spring Boot 整合 Redis MUST KNOW

## 44.15.1 依赖与配置 MUST KNOW

**pom.xml（片段）** **XML**

\<dependency\> \<groupId\>org.springframework.boot\</groupId\>

 \<artifactId\>spring-boot-starter-data-redis\</artifactId\> \</dependency\>

### 用 mvn dependency:tree 查看它带来了什么，运行结果（节选）：

\[INFO\] +- org.springframework.boot:spring-boot-starter-data-redis:jar:3.5.16:compile \[INFO\] \| +- io.lettuce:lettuce-core:jar:6.6.0.RELEASE:compile

\[INFO\] \| \| +- io.netty:netty-handler:jar:4.1.135.Final:compile \[INFO\] \| \| \\- io.projectreactor:reactor-core:jar:3.7.19:compile

\[INFO\] \| \\- org.springframework.data:spring-data-redis:jar:3.5.13:compile

这种分层与第 25 章“JDBC 接口 + MySQL 驱动”的关系类似：**Spring Data Redis** 提供模板类 （ RedisTemplate ）、序列化器和异常转换；**Lettuce** 是真正负责网络通信的客户端，基于 Netty，一个连接 可以被多个线程安全地共享，所以大多数应用不需要连接池。另一个常见客户端 Jedis 是阻塞式的，每个线程 要从连接池借用一个连接，需要时可以通过 spring.data.redis.client-type 切换。

**src/main/resources/application.yml（节选）** **YAML**

spring: application:

 name: minimall data:

 redis: host: ${REDIS\_HOST:localhost}

 port: ${REDIS\_PORT:6379} 

| password: ${REDIS\_PASSWORD:} | _#_  | _本地 Docker 默认无密码；生产必须设置_ |
| --- | --- | --- |
| database: 0 |  |  |
| connect-timeout: 500ms | _#_  | _建立连接的超时_ |

 _秒_

### 一定要设置超时。Lettuce 的默认命令超时是 60 秒、连接超时是 10 秒：Redis 卡住或网络不通时，每个请 求线程都会被挂起几十秒，Tomcat 的线程很快耗尽，整个应用跟着瘫痪。缓存类操作一般设置几百毫秒到 1

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

秒，宁可快速失败再降级（第 45 章）。 REDIS\_PASSWORD: 冒号后为空，表示默认没有密码，只适用于本地开 发（第 30 章的占位符语法）。

Lettuce 是**懒连接**的：应用启动时并不连接 Redis，第一次执行命令时才建立连接。作者在没有 Redis 的机器 上运行本章工程的 @SpringBootTest ，应用照常启动（日志中的 Started RedisConfigTest in 1.116 seconds ），直到第一条命令才报错（44.15.5 节）。这意味着“应用启动成功”不代表 Redis 可用，要靠健 康检查（第 54 章的 Actuator /actuator/health 会包含 Redis 的状态）来确认。

**版本说明** **配置前缀与 Spring Boot 4**

- Spring Boot 2.x 的配置前缀是 spring.redis.\* ，Spring Boot 3 起改为 spring.data.redis.\* 。照

抄旧文章的 spring.redis.host 不会报错，但也不会生效，应用会悄悄连接默认的 localhost:6379 。

- Spring Boot 4（Spring Data Redis 4.x）仍使用 spring.data.redis.\* ；JSON 序列化改为基于

Jackson 3 的 GenericJacksonJsonRedisSerializer 与 JacksonJsonRedisSerializer ，本章使用的 Jackson 2 版本 GenericJackson2JsonRedisSerializer 被标记为弃用并计划移除（作者查看 Spring Data Redis 4.0.8 与 4.1.2 的 jar 确认，均为 @Deprecated(since = "4.0", forRemoval = true) ）。 本章代码以 Boot 3.5 为准。

### 44.15.2 自动配置的 Bean 与常用 API MUST KNOW

引入 starter 后，Spring Boot 自动配置了三个 Bean：

- LettuceConnectionFactory ：按 spring.data.redis.\* 创建连接。
- RedisTemplate\<Object, Object\> ，名字是 redisTemplate ：key 和 value 都可以是任意对象，**默认使用** **JDK 序列化**。只有当容器中没有名为 redisTemplate 的 Bean 时才会创建它，所以你可以定义同名的 Bean 替换它（44.15.4 节）。
- StringRedisTemplate ：key 和 value 都是 String ，用 UTF-8 编码，写进 Redis 的就是你看到的文本。

模板类按数据结构分组提供操作，方法名与命令大体对应：

| **Redis 命令** | **Spring Data Redis 方法** |
| --- | --- |
| SET key v EX 300 、 SET key v NX EX 60 | opsForValue().set(k, v, Duration) 、 setIfAbsent(k, v, Duration) |
| GET 、 MGET 、 INCR | opsForValue().get(k) 、 multiGet(keys) 、 increment(k) |
| HSET 、 HGETALL 、 HINCRBY 、 HDEL | opsForHash().put 、 entries 、 increment 、 delete |
| LPUSH 、 LRANGE 、 LTRIM | opsForList().leftPush 、 range 、 trim |
| SADD 、 SISMEMBER 、 SINTER | opsForSet().add 、 isMember 、 intersect |
| ZINCRBY 、 ZREVRANGE ... WITHSCORES 、ZREVRANK | opsForZSet().incrementScore 、 reverseRangeWithScores 、reverseRank |
| DEL 、 UNLINK 、 EXISTS 、 EXPIRE 、 TTL | delete 、 unlink 、 hasKey 、 expire(k, Duration) 、 getExpire(k) |
| SCAN | scan(ScanOptions) ，返回需要关闭的 Cursor |

SCAN 的 Java 写法如下， Cursor 持有连接资源，必须用 try-with-resources 关闭（第 11 章）：

|  | Java 后端开发完整自学教材 · 第三卷（下） | 第 44 章 Redis 基础 |
| --- | --- | --- |
|  |  | **Java** |
| long | countKeys(String pattern) { |  |

 ScanOptions options = ScanOptions.scanOptions().match(pattern).count(500).build(); long count = 0;

 try (Cursor\<String\> cursor = redis.scan(options)) { while (cursor.hasNext()) {

 cursor.next(); count++;

 } }

 return count; }

### 本章正文和练习答案中的模板代码片段都放在配套源码的 RedisApiSnippets 类中，经过编译验证。

## 44.15.3 序列化：默认的 RedisTemplate 为什么写出乱码 MUST KNOW

### Redis 只认识字节。模板类在发送命令前，用序列化器（RedisSerializer）把 Java 的 key 和 value 转成 byte\[\] ；读取时再用同一个序列化器转回来。key、value、Hash 的字段名、Hash 的字段值，各有一个序列 化器：

### Java 对象 RedisSerializer.serialize byte\[\] RESP 协议 Redis

key、value、hashKey、hashValue 序列化器决定字节长什么样 只保存和比较字节

### 自动配置的 redisTemplate 没有指定序列化器，于是四个位置都使用 JdkSerializationRedisSerializer ， 也就是第 14 章的 Java 原生序列化。作者直接调用序列化器，把结果按 redis-cli 的转义规则打印出来，运行 结果：

\[1\] JDK key: 26 bytes -\> "\\xac\\xed\\x00\\x05t\\x00\\x13minimall:product:15" \[1\] String key: 19 bytes -\> "minimall:product:15"

\[3\] JDK 序列化的 Long 1 (82 bytes): "\\xac\\xed\\x00\\x05sr\\x00\\x0ejava.lang.Long;\\x8b\\xe4 \\x90\\xcc\\x8f#\\xdf\\x02\\x00\\x01J\\x00\\x05valuexr\\x00\\x10java.lang.Number\\x86\\xac\\x95\\x1d \\x0b\\x94\\xe0\\x8b\\x02\\x00\\x00xp\\x00\\x00\\x00\\x00\\x00\\x00\\x00\\x01"

### （第三条按页面宽度折行。）逐个字节解读第一行： \\xac\\xed 是原生序列化的魔数， \\x00\\x05 是协议版

本， t 是字节 0x74 （表示“接下来是一个字符串”）， \\x00\\x13 是字符串长度 19，后面才是真正的 key。 数字 1 更夸张：82 个字节里装着类名、字段名和类型描述。这样存进去的 key，在 redis-cli 里用 minimall:product:15 根本查不到；对这个 value 执行 INCR ，Redis 会报 ERR value is not an integer or out of range 。如果反过来，先用 INCR 创建计数器（Redis 中的值是文本 "1" ），再用 JDK 序列化器读 取，运行结果是（长行已折行）：

\[3\] read "1": org.springframework.data.redis.serializer.SerializationException: Cannot deserialize

Caused by: org.springframework.core.serializer.support.SerializationFailedException: Failed to deserialize payload. Is the byte array a result of corresponding serialization for DefaultDeserializer?

Caused by: java.io.EOFException: null

### 另外，没有实现 Serializable 的 record（如 ProductResponse ）根本存不进去，运行结果： DefaultSerializer requires a Serializable payload but received an object of type \[com.example.minimall.dto.ProductResponse\] 。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**调试训练** **redis-cli 里找不到 Java 写入的 key** **现象（Symptom）**：Java 代码 `redisTemplate.opsForValue().set("minimall:product:15", json)` 执 行成功，也能用 `get` 读回来；但运维在 redis-cli 中执行 `GET minimall:product:15` 返回 `(nil)` ，按前 缀批量清理缓存的脚本也清不掉它。

**错误信息（Error Message）**：没有异常。用 `SCAN` 查看，示例输出：

```
127.0.0.1:6379> SCAN 0 MATCH *product:15* COUNT 1000
1) "0"
2) 1) "\xac\xed\x00\x05t\x00\x13minimall:product:15"
```

**可能原因（Possible Causes）**：1. 注入的是自动配置的 `RedisTemplate<Object, Object>` ，key 被 JDK 序列化；2. 自定义的 `RedisTemplate` 只设置了 value 序列化器，忘了 key（或 Hash 的 key）；3. 写入和读取用了不同的模板。

**排查过程（Investigation）**：1. key 以 `\xac\xed\x00\x05` 开头，可以断定是 Java 原生序列化（第 14 章）；2. 在 IDEA 中查看注入点，字段类型是 `RedisTemplate` ，打断点查看它的 `keySerializer` ，是 `JdkSerializationRedisSerializer` 。

**根本原因（Root Cause）**：自动配置的 `redisTemplate` 对 key 和 value 都使用 JDK 序列化，Redis 中 存的是带魔数和长度前缀的字节，与字符串 `minimall:product:15` 是两个不同的 key。 **修复（Fix）**：字符串和计数类数据改用 `StringRedisTemplate` ；需要存对象时，按 44.15.4 节定义自己 的 `redisTemplate` Bean，key 使用 `RedisSerializer.string()` 。旧数据不会自动改变，要在 redis-cli 中用 `SCAN 0 MATCH "\xac\xed*"` 找出来（redis-cli 会把双引号中的 `\xNN` 解析成字节），确认后分批 删除。

**预防（Prevention）**：项目中禁止直接注入未配置序列化器的 `RedisTemplate` ；为序列化配置写一个 “写入后检查字节”的测试（配套源码 `RedisConfigTest` ）；新功能上线前，在 redis-cli 中检查一遍 key 和 value 是否可读。

### 44.15.4 选择 JSON 序列化器 MUST KNOW

| **序列化器** | **写入 Redis 的内容** | **读取时如何确定类型** | **适合** |
| --- | --- | --- | --- |
| `StringRedisSerializer` | UTF-8 文本 | 不需要，就是`String` | key、计数、验证码、自己转好的JSON |
| `JdkSerializationRedisSerializer` | 原生序列化字节 | 字节中记录的类名 | 不推荐使用 |
| `Jackson2JsonRedisSerializer<T>` | 普通 JSON | 构造时指定的类型`T` | 一个模板只存一种类型 |
| `GenericJackson2JsonRedisSerializer` | 带 `@class` 的JSON | JSON 中记录的类名 | 一个模板存多种对象 |

本章工程用名为 `redisTemplate` 的 Bean 替换自动配置的版本：key 用字符串，value 用 `GenericJackson2JsonRedisSerializer` ：

`src/main/java/com/example/minimall/config/RedisConfig.java` **Java** `package com.example.minimall.config;`

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

import com.fasterxml.jackson.databind.ObjectMapper; import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration; import org.springframework.data.redis.connection.RedisConnectionFactory; import org.springframework.data.redis.core.RedisTemplate;

import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer; import org.springframework.data.redis.serializer.RedisSerializer;

_/\*\*_  _\* StringRedisTemplate 由 Spring Boot 自动配置，业务代码优先使用它。_  _\* 这里定义一个名为 redisTemplate 的 Bean，替换掉默认的 JDK 序列化版本：_  _\* key 用字符串，value 用带类型信息的 JSON。_

 _\*/_ @Configuration

| public class |  | RedisConfig { |  |
| --- | --- | --- | --- |
| @Bean |  |  |  |
| public |  | RedisTemplate | \<String, Object\> redisTemplate(RedisConnectionFactory factory, |

 ObjectMapper objectMapper) { _// copy()：复制一份再开启类型信息，不影响 Spring MVC 正在使用的 ObjectMapper_ GenericJackson2JsonRedisSerializer json =

 GenericJackson2JsonRedisSerializer.builder() .objectMapper(objectMapper.copy())

 .defaultTyping(true) .build();

 RedisTemplate\<String, Object\> template = new RedisTemplate\<\>(); template.setConnectionFactory(factory);

 template.setKeySerializer(RedisSerializer.string()); template.setHashKeySerializer(RedisSerializer.string()); template.setValueSerializer(json);

 template.setHashValueSerializer(json); return template;

 } }

- 方法名 redisTemplate 就是 Bean 的名字，自动配置检测到同名 Bean 后不再创建默认版本。
- 注入 Spring Boot 配置好的 ObjectMapper ，是为了沿用它对 LocalDateTime 等 java.time 类型的支持 （第 31 章）； copy() 的原因见下面的“常见错误”。
- defaultTyping(true) 让 JSON 中带上类名，读取时不用告诉序列化器目标类型。四个序列化器都要设 置，漏掉 setHashKeySerializer 时，Hash 的字段名仍是 JDK 序列化的乱码。

### RedisConfigTest 启动完整的 Spring 上下文（不需要 Redis），检查最终生效的 Bean 和写出的字节，运行 结果：

\[ctx\] bean redisTemplate -\> RedisTemplate, key=StringRedisSerializer, value=GenericJackson2JsonRedisSerializer

\[ctx\] bean stringRedisTemplate -\> StringRedisTemplate, key=StringRedisSerializer, value=StringRedisSerializer

\[ctx\] redisTemplate value: {"@class":"com.example.minimall.dto.ProductResponse","id":15, "categoryId":5,"merchantId":4,"name":"机械键盘 K87 红轴","description":null, "price":\["java.math.BigDecimal",459.00\],"stock":80,"status":"ON\_SALE", "createdAt":"2025-11-23T13:00:00"}

\[ctx\] Spring MVC JSON : {"id":15,"categoryId":5,"merchantId":4,"name":"机械键盘 K87 红轴", "description":null,"price":459.00,"stock":80,"status":"ON\_SALE", "createdAt":"2025-11-23T13:00:00"}

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

（按页面宽度折行。）value 是可读的 JSON， @class 记录了类名， BigDecimal 也被包成了带类型的数组； 而 Spring MVC 返回给前端的 JSON 不受影响。读取时直接 get 就能得到 ProductResponse ，作者的测试 验证了 equals 为 true 。

**常见错误** **直接 new 一个 GenericJackson2JsonRedisSerializer** **错误写法**： template.setValueSerializer(new GenericJackson2JsonRedisSerializer()); **后果**：无参构造器内部新建了一个“裸”的 ObjectMapper ，它不认识 java.time 类型。存入带 LocalDateTime createdAt 的 ProductResponse 时，运行结果：

org.springframework.data.redis.serializer.SerializationException: Could not write JSON: Java 8 date/time type \`java.time.LocalDateTime\` not supported by default: add Module "com.fasterxml.jackson.datatype:jackson-datatype-jsr310" to enable handling ...

**正确写法**：像 RedisConfig 那样用 builder().objectMapper(objectMapper.copy()) ，复用 Spring Boot 已经注册好 JavaTimeModule 的 ObjectMapper 。

**常见错误** **把 Spring MVC 的 ObjectMapper 直接交给序列化器** **错误写法**：

GenericJackson2JsonRedisSerializer.builder().objectMapper(objectMapper).defaultTyping(true).bu ild() ，少了 copy() 。

**后果**： build() 会在传入的 ObjectMapper 上开启默认类型信息，而这个对象正是 Spring MVC 用来生 成接口响应的那一个。作者用一个刚创建、还没序列化过 ProductResponse 的 ObjectMapper （应用刚 启动时就是这种状态）复现，之后它生成的“接口 JSON”变成了（运行结果，节选）：

\[6b\] MVC JSON : {"@class":"com.example.minimall.dto.ProductResponse","id":15,..., "price":\["java.math.BigDecimal",459.00\],...}

所有接口响应都多了 @class ，价格变成了数组，前端解析全部出错，还向外暴露了内部类名。 **正确写法**：交给 Redis 的永远是副本 objectMapper.copy() ，同一个测试中使用副本时，接口 JSON 保 持原样。

**调试训练** **ClassCastException: LinkedHashMap cannot be cast to ProductResponse** **现象（Symptom）**：同事为了“去掉 JSON 里的 @class ”，把 value 序列化器换成了 new Jackson2JsonRedisSerializer\<\>(objectMapper, Object.class) 。写入正常，读取缓存时报错。 **错误信息（Error Message）**：运行结果：

\[7\] deserialize -\> java.util.LinkedHashMap java.lang.ClassCastException: class java.util.LinkedHashMap cannot be cast to class com.example.minimall.dto.ProductResponse (java.util.LinkedHashMap is in module java.base of loader 'bootstrap'; com.example.minimall.dto.ProductResponse is in unnamed module of loader 'app')

**可能原因（Possible Causes）**：1. JSON 中没有类型信息，序列化器的目标类型又是 Object ；2. 用 GenericJackson2JsonRedisSerializer 读取了其他程序写入的、不带 @class 的 JSON；3. 写入与读取 使用了不同配置的模板。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**排查过程（Investigation）**：1. redis-cli 中查看 value，是不带 `@class` 的普通 JSON；2. 在读取处打 断点， `get` 的返回值类型是 `LinkedHashMap` ；3. 查看序列化器的构造参数，目标类型是 `Object.class` 。

**根本原因（Root Cause）**：Jackson 把 JSON 反序列化成 `Object` 时，只能按 JSON 本身的结构还 原：对象变成 `LinkedHashMap` ，数组变成 `ArrayList` 。强制转换为 `ProductResponse` 必然失败。 **修复（Fix）**：三选一。（1）恢复 `GenericJackson2JsonRedisSerializer` ；（2）为这类缓存使用指定 类型的 `Jackson2JsonRedisSerializer<>(objectMapper, ProductResponse.class)` ；（3）改用 `StringRedisTemplate` ，在代码中显式转换，目标类型由调用方决定：

**Java**

```
String json = stringRedisTemplate.opsForValue().get(RedisKeys.productDetail(id));ProductResponse product = objectMapper.readValue(json, ProductResponse.class);
```

**预防（Prevention）**：为每类缓存写“写入后读回并比较”的测试；一个模板对应一种明确的序列化约 定，不要在不同模块中混用。

带类型信息的 JSON 用起来最省事，但它有代价。作者把 JSON 中的类名改成一个不存在的类（相当于“类 被重命名或移动了包”），再读取旧缓存，运行结果：

```
[10] org.springframework.data.redis.serializer.SerializationException: Could not read JSON:    Failed to parse type 'com.example.minimall.dto.ProductDTO' (remaining: ''): Cannot locate    class 'com.example.minimall.dto.ProductDTO', problem: com.example.minimall.dto.ProductDTO
```

另一个陷阱在数字上：用 `GenericJackson2JsonRedisSerializer` 存入 `1001L` ，Redis 中是 `"1001"` ，读回来 却是 `java.lang.Integer` ，强转 `Long` 会抛出 `ClassCastException` （练习 44-14）。

**开发者思维** **业务代码为什么优先用 StringRedisTemplate** 回忆第 14 章 14.4.4 节的“JSON 就一定安全吗”：风险的根源是“由数据决定创建哪个类”。 `@class` 正是这种设计：读取时由 Redis 中的数据告诉 Jackson 去创建哪个类。只要攻击者有办法写入你的 Redis（例如 44.3.1 节暴露在公网的实例），这就是一个反序列化攻击入口；即使没有攻击者，类名也 把缓存和代码结构绑在了一起，重构一次包名，旧缓存全部读不出来。

所以本书的建议是：计数、验证码、排行榜、标记类数据直接用 `StringRedisTemplate` ；缓存对象时， 也优先用 `StringRedisTemplate` + `ObjectMapper` 显式转换，目标类型由代码决定，第 64 章 LearnHub 的课程缓存就是这样做的。 `RedisTemplate<String, Object>` + `GenericJackson2JsonRedisSerializer` 适合内部、可信、对象种类多的场景，用它时要保护好 Redis 的访问权限，并在类结构变化时更换 key 的版本号。

### 44.15.5 连接与认证问题排查 MUST KNOW

**调试训练** **第一次访问 Redis 就报 Connection refused** **现象（Symptom）**：应用启动成功，调用 `GET /api/products/15/views` 返回 503，日志中出现 Redis 连接失败。

**错误信息（Error Message）**：作者在没有 Redis 的机器上运行 `RedisConfigTest` 得到的真实异常链 （Windows，长行已折行；Linux 上最后一行是 `java.net.ConnectException: Connection`

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

### refused ）：

org.springframework.data.redis.RedisConnectionFailureException: Unable to connect to Redis Caused by: io.lettuce.core.RedisConnectionException: Unable to connect to

 localhost/\<unresolved\>:6379 Caused by: io.netty.channel.AbstractChannel$AnnotatedConnectException: Connection refused: getsockopt: localhost/127.0.0.1:6379

Caused by: java.net.ConnectException: Connection refused: getsockopt

### 可能原因（Possible Causes）：1. Redis 没有启动（电脑重启后容器没有自动启动）；2. 端口不对， 或者 docker run 时漏了 -p 127.0.0.1:6379:6379 这样的端口映射；3. 应用本身运行在容器里， localhost 指向的是应用自己的容器；4. 远程服务器上的 Redis 只监听 127.0.0.1 ，或被防火墙拦截；

5. 配置写成了旧前缀 spring.redis.host ，实际连接的是默认的 localhost 。

### 排查过程（Investigation）：1. docker ps 确认容器在运行， docker logs redis 确认有 Ready to

### accept connections ；2. 在应用所在的机器上执行 redis-cli -h 主机 -p 端口 ping ，Windows 上也 可以用 PowerShell 的 Test-NetConnection localhost -Port 6379 ；3. 对照异常中的地址 localhost/127.0.0.1:6379 ，确认应用实际连接的主机和端口是否符合预期。

### 根本原因（Root Cause）：本例中 Redis 容器在电脑重启后处于停止状态，6379 端口上没有进程监 听，操作系统直接拒绝了连接。

### 修复（Fix）： docker start redis ；本地开发可以让容器随 Docker 自动启动： docker run -d --name

### redis --restart unless-stopped -p 127.0.0.1:6379:6379 redis:7.4 。

### 预防（Prevention）：用 Docker Compose 统一启动依赖并配置健康检查（第 51 章）；监控 /actuator/health 中的 Redis 状态；设置较短的超时，并让非核心功能在 Redis 故障时降级（44.16.2 节的浏览计数）。

### 调试训练 NOAUTH HELLO must be called with the client already authenticated

### 现象（Symptom）：测试环境的 Redis 加上了密码（ redis-server --requirepass ... ），应用的所 有 Redis 操作都失败。

### 错误信息（Error Message）：应用日志（作者用按 Redis 7.4 错误文本应答的测试替身服务端复现， 客户端异常链为真实输出，地址已替换为 localhost:6379 ，长行已折行）：

org.springframework.data.redis.RedisConnectionFailureException: Unable to connect to Redis Caused by: io.lettuce.core.RedisConnectionException: Unable to connect to

 localhost/\<unresolved\>:6379 Caused by: io.lettuce.core.RedisCommandExecutionException: NOAUTH HELLO must be called with the client already authenticated, otherwise the HELLO \<proto\> AUTH \<user\> \<pass\> option can be used to authenticate the client and select the RESP protocol version at the same time

### 在 redis-cli 中不带密码执行命令，示例输出：

127.0.0.1:6379\> GET minimall:product:views:15 (error) NOAUTH Authentication required.

127.0.0.1:6379\> AUTH wrong-password (error) WRONGPASS invalid username-password pair or user is disabled.

### 可能原因（Possible Causes）：1. 应用没有配置密码；2. 密码配置了但写错（报错变成 WRONGPASS ）；3. Redis 使用了 ACL 用户，应用只配置了密码、没有配置用户名；4. 环境变量没有注入

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

到运行环境中。 **排查过程（Investigation）**：1. 异常中出现 `HELLO` ，是因为 Lettuce 6 建立连接时先发送 `HELLO 3` 握 手协商 RESP3 协议，这时就需要认证；2. 检查实际生效的配置，确认 `spring.data.redis.password` 是 否为空（不要把密码打印到日志里）；3. 用 redis-cli 的 `AUTH` 验证密码本身是否正确。 **根本原因（Root Cause）**：服务端开启了密码认证，应用的 `spring.data.redis.password` 为空，握手 阶段就被拒绝。

**修复（Fix）**：通过环境变量提供密码，配置文件中只写占位符：

**YAML**

```
spring:  data:
    redis:
      password: ${REDIS_PASSWORD}
```

 `username:` `${REDIS_USERNAME:}` _# 使用_`  ACL  `_用户时才需要_

**预防（Prevention）**：密码绝不写进代码和 Git（第 43 章）；各环境用同一套占位符、由部署平台注 入；redis-cli 中用 `AUTH` 或环境变量 `REDISCLI_AUTH` 认证，避免用 ` -a  `密码 ，后者会出现在命令历史和 进程列表中，redis-cli 也会对它打印安全警告。

最后一种常见故障是**超时**：Redis 卡住（例如正在执行 `KEYS` ）或网络丢包时，命令迟迟没有响应。作者用一 个“永不回复”的测试替身服务端、配合 `timeout: 500ms` 复现，537 毫秒后得到：

```
org.springframework.dao.QueryTimeoutException: Redis command timed out
Caused by: io.lettuce.core.RedisCommandTimeoutException: Command timed out after
    500 millisecond(s)
```

注意异常类型的区别：连不上是 `RedisConnectionFailureException` ，超时是 `QueryTimeoutException` ，命令 本身出错（如 `WRONGTYPE` ）是 `RedisSystemException` 。它们都继承自 Spring 的 `DataAccessException` （第 33 章），本章的 `GlobalExceptionHandler` 把前两种翻译为 503 `SERVICE_UNAVAILABLE` ：这是依赖故障，不 是客户端的错，也不是笼统的 500。

### 44.16 后端实战：验证码、浏览计数与热销榜 MUST KNOW

本节把前面的知识组合成 MiniMall 的三个真实功能，完整工程见 配套源码/章节示例`/ch44-redis-basics/` （需要 Redis 才能运行，单元测试不需要）。

| **接口** | **说明** | **用到的结构** |
| --- | --- | --- |
| `POST /api/auth/sms-code` | 发送验证码：5 分钟有效、60 秒冷却、每天最多 10 条，成功返回 204 | String、Lua |
| `POST /api/auth/sms-code/verify` | 校验验证码：一次性、最多输错 5 次，失败返回 400`SMS_CODE_INVALID` | String |
| `GET /api/products/{id}` | 商品详情，同时浏览量加 1 | String 计数器 |
| `GET /api/products/{id}/views` | 查询累计浏览量 | String |

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

| **接口** | **说明** | **用到的结构** |
| --- | --- | --- |
| GET /api/products/hot?top=10&date=2026-03-15 | 每日热销榜，默认当天、前 10 名 | Sorted Set |

## 44.16.1 短信验证码 MUST KNOW

客户端 SmsCodeService Redis 短信平台

发送验证码（手机号）

| 校验验证码（手机号、验证码） | SET cooldown 1 NX EX 60 |  |
| --- | --- | --- |
| 校验验证码（手机号、验证码） | 写入失败则返回 429Lua 脚本 INCR + EXPIRE 当天计数 |  |
| 校验验证码（手机号、验证码） | 超过 10 则返回 429SET code 6 位数字 EX 300 |  |
| 校验验证码（手机号、验证码） | 发送短信 |  |
| 校验验证码（手机号、验证码） | GET code，比较 |  |
|  | GET code，比较 |  |
|  | DEL code，删除成功才算通过 |  |

**src/main/java/com/example/minimall/service/SmsCodeService.java（省略 import）** **Java**

package com.example.minimall.service;

_/\*\* 短信验证码：5 分钟有效、60 秒冷却、每天最多 10 条、最多输错 5 次 \*/_ @Service

public class SmsCodeService {

 private static final Logger log = LoggerFactory.getLogger(SmsCodeService.class);

 static final Duration CODE\_TTL = Duration.ofMinutes(5); static final Duration COOLDOWN = Duration.ofSeconds(60); static final int DAILY\_LIMIT = 10;

 static final int MAX\_FAILURES = 5;

 private final StringRedisTemplate redis; private final RedisCounter counter;

 private final SmsSender smsSender; private final Clock clock;

 private final SecureRandom random = new SecureRandom();

 public SmsCodeService(StringRedisTemplate redis, RedisCounter counter, SmsSender smsSender, Clock clock) { this.redis = redis;

 this.counter = counter; this.smsSender = smsSender;

 this.clock = clock;

|  | Java 后端开发完整自学教材 · 第三卷（下） | 第 44 章 Redis 基础 |
| --- | --- | --- |
|  } |  |  |
| public | void | send(String phone) { |

 _// 1. 冷却：SET key 1 NX EX 60，只有 key 原本不存在时才写入成功_ Boolean firstInWindow = redis.opsForValue()

 .setIfAbsent(RedisKeys.smsCooldown(phone), "1", COOLDOWN); if (!Boolean.TRUE.equals(firstInWindow)) {

 throw new BusinessException(ErrorCode.TOO\_MANY\_REQUESTS, "验证码发送过于频繁，请 60 秒后再试"); }

 _// 2. 每日上限：INCR + EXPIRE（Lua 脚本保证两步一起执行）_ String countKey = RedisKeys.smsDailyCount(phone, LocalDate.now(clock)); long sentToday = counter.incrementWithTtl(countKey, Duration.ofDays(1)); if (sentToday \> DAILY\_LIMIT) {

 throw new BusinessException(ErrorCode.TOO\_MANY\_REQUESTS, "今日验证码发送次数已达上限");

 } _// 3. 保存新验证码（覆盖旧的），并清零失败次数_

 String code = String.format("%06d", random.nextInt(1\_000\_000)); redis.opsForValue().set(RedisKeys.smsCode(phone), code, CODE\_TTL); redis.delete(RedisKeys.smsFailCount(phone));

 _// 4. 发送短信；验证码只交给短信通道，绝不写进日志_ try {

 smsSender.send(phone, code); } catch (RuntimeException ex) {

 redis.delete(RedisKeys.smsCooldown(phone)); _// 没发出去，不该让用户等 60 秒_ throw ex;

 } log.info("sms code issued, phone={}, sentToday={}", mask(phone), sentToday); }

 public void verify(String phone, String inputCode) { String codeKey = RedisKeys.smsCode(phone);

 String expected = redis.opsForValue().get(codeKey); if (expected == null) { _// 不存在：从没发过，或已过期_ throw new BusinessException(ErrorCode.SMS\_CODE\_INVALID); }

 if (!MessageDigest.isEqual(expected.getBytes(StandardCharsets.UTF\_8), inputCode.getBytes(StandardCharsets.UTF\_8))) { String failKey = RedisKeys.smsFailCount(phone); long failures = counter.incrementWithTtl(failKey, CODE\_TTL); if (failures \>= MAX\_FAILURES) { _// 错太多次：作废，防止穷举_ redis.delete(List.of(codeKey, failKey));

 log.warn("sms code revoked after {} failures, phone={}", failures, mask(phone));

 } throw new BusinessException(ErrorCode.SMS\_CODE\_INVALID); }

 _// 一次性使用：只有真正删掉 key 的那个请求才算通过，并发的第二个请求会失败_ if (!Boolean.TRUE.equals(redis.delete(codeKey))) { throw new BusinessException(ErrorCode.SMS\_CODE\_INVALID); }

 redis.delete(RedisKeys.smsFailCount(phone)); }

| static | String mask(String phone) { |
| --- | --- |
| if (phone.length() !=  | 11) { |
|  | return "\*\*\*"; |

 } return phone.substring(0, 3) + "\*\*\*\*" + phone.substring(7);

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

 } }

### 每一行背后都是一个设计决定：

- **冷却与每日上限是两道独立的防线**。冷却防止用户狂点按钮，每日上限防止有人用脚本轮换时间批量“刷 短信”（每条短信都要花钱）。两者都返回 429 TOO\_MANY\_REQUESTS （第 27 章约定）。
- **6 位验证码只有一百万种可能**，所以必须限制输错次数：最多 5 次，猜中的概率只有百万分之五；超过就 作废验证码，要求重新获取。 SecureRandom 生成不可预测的验证码（第 41 章生成 Refresh Token 也用 它）。
- **MessageDigest.isEqual 做恒定时间比较**，比较耗时与“前面有几位相同”无关，避免通过响应时间逐位

### 猜测。

- **一次性使用靠 DEL 的返回值**。两个请求带着同一个正确的验证码同时到达，都能通过比较，但只有一个 能删除成功，另一个返回 false 并被拒绝。只看 GET 的比较结果就放行，会让同一个验证码被用两次；检 查 DEL 的返回值就补上了这个漏洞，又不需要 Lua 脚本。
- **验证码不存在和错误返回同一个错误码**，不告诉调用方“过期了”还是“输错了”，减少信息泄露。验证 码不写进日志，手机号脱敏（第 36 章）。本地开发时，可以用 redis-cli GET

### minimall:sms:code:13800000001 查看验证码。

- **发送失败时删除冷却标记**，让用户可以立即重试。

## 44.16.2 商品浏览计数 MUST KNOW

**src/main/java/com/example/minimall/service/ProductViewService.java（节选）** **Java**

_/\*\* 记录一次浏览。计数只是锦上添花：Redis 故障时记一条 WARN，不影响商品详情页 \*/_ public void recordView(Long productId) {

 try { redis.opsForValue().increment(RedisKeys.productViews(productId));

 } catch (DataAccessException ex) { log.warn("view not counted, productId={}, error={}", productId, ex.getMessage()); }

}

_/\*\* 批量查询：一次 MGET 代替 N 次 GET，返回顺序与参数顺序一致 \*/_ public Map\<Long, Long\> getViews(List\<Long\> productIds) {

 List\<String\> keys = productIds.stream().map(RedisKeys::productViews).toList(); List\<String\> values = redis.opsForValue().multiGet(keys);

 Map\<Long, Long\> result = new LinkedHashMap\<\>(); for (int i = 0; i \< productIds.size(); i++) {

 String value = values == null ? null : values.get(i); result.put(productIds.get(i), value == null ? 0L : Long.parseLong(value));

 } return result;

}

### ProductController.getById 先查商品（不存在时 404，不计数），再调用 recordView 。这里的关键是区分

**核心功能与附属功能**：浏览量少记几次没有人会发现，详情页打不开却是事故，所以 recordView 捕获 DataAccessException 后只记 WARN；而验证码离开 Redis 就无法工作， SmsCodeService 不捕获异常，交 给全局异常处理器返回 503。累计浏览量只存在于 Redis 中，生产环境要开启 AOF，并定期汇总到 MySQL （第 57 章定时任务）。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

## 44.16.3 每日热销排行榜 MUST KNOW

**src/main/java/com/example/minimall/service/SalesRankingService.java（节选）** **Java**

_/\*\* 订单支付成功后调用：ZINCRBY key quantity productId \*/_ public void recordSale(Long productId, int quantity) {

 String key = RedisKeys.dailySalesRank(LocalDate.now(clock)); redis.opsForZSet().incrementScore(key, productId.toString(), quantity);

 redis.expire(key, RANK\_TTL); _// RANK\_TTL 为 8 天_ }

_/\*\* 当天（或指定日期）销量前 top 名：ZREVRANGE key 0 top-1 WITHSCORES \*/_ public List\<HotProductResponse\> hotProducts(LocalDate day, int top) {

 LocalDate target = day != null ? day : LocalDate.now(clock); Set\<TypedTuple\<String\>\> tuples = redis.opsForZSet()

 .reverseRangeWithScores(RedisKeys.dailySalesRank(target), 0, top - 1); if (tuples == null \|\| tuples.isEmpty()) {

 return List.of(); }

 _// Redis 只存 ID 和分数，商品名称、价格再批量查一次（不要在循环里逐个查）_ List\<Long\> ids = tuples.stream().map(t -\> Long.valueOf(t.getValue())).toList(); Map\<Long, ProductResponse\> products = productService.findByIds(ids);

 List\<HotProductResponse\> result = new ArrayList\<\>(tuples.size()); for (TypedTuple\<String\> tuple : tuples) {

 ProductResponse p = products.get(Long.valueOf(tuple.getValue())); if (p == null) {

 continue; _// 商品已被删除：跳过，名次顺延_ }

 long sales = tuple.getScore() == null ? 0L : tuple.getScore().longValue(); result.add(new HotProductResponse(result.size() + 1, p.id(), p.name(),

 p.price(), sales)); }

 return result; }

- reverseRangeWithScores 返回的 Set 是有序的（ LinkedHashSet ），遍历顺序就是名次。
- 榜单里只有商品 ID，名称和价格用一次批量查询补齐，避免第 38 章的 N+1 问题。商品下架或删除时，

### Redis 中的 ID 不会自动消失，所以要容忍“查不到”的情况。

- Controller 中 top 用 @Min(1) @Max(100) 限制， date 用 @DateTimeFormat(iso =

### DateTimeFormat.ISO.DATE) 接收 2026-03-15 格式；字面路径 /hot 优先于 /{id} （第 31 章），不会被 当成商品 ID。

### 开发者思维 “今天”是哪一天？

### LocalDate.now() 使用服务器的默认时区。第 13 章约定存储和服务器时间统一使用 UTC，并通过注入

Clock 获取当前时间。但是北京时间 3 月 15 日早上 7 点，UTC 还是 3 月 14 日，如果按 UTC 切分， 用户看到的“今日热销”要到早上 8 点才会刷新。“每天最多发送 10 条验证码”也有同样的问题。 所以本章注入了一个 Clock Bean： Clock.system(ZoneId.of("Asia/Shanghai")) ，专门用来计算“业务 日”，时间戳的存储和传输仍然用 UTC。注入 Clock 还有一个好处：测试中可以用 Clock.fixed(...) 把“现在”固定下来， SalesRankingServiceTest 就把时间固定在 UTC 2026-03-14 16:30，验证它写 入的是 minimall:rank:sales:20260315 。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

## 44.16.4 用 Mockito 验证每一个分支 MUST KNOW

### 本机没有 Redis 也能测试业务逻辑：把 StringRedisTemplate 和它返回的 ValueOperations 、 ZSetOperations 换成 Mockito 的模拟对象（第 49 章系统讲解），预设它们的返回值，再验证 Service 发出 了哪些命令：

**src/test/java/com/example/minimall/service/SmsCodeServiceTest.java（节选）** **Java**

@BeforeEach void setUp() {

 _// 北京时间 2026-03-15 10:00，即 UTC 02:00_ Clock clock = Clock.fixed(Instant.parse("2026-03-15T02:00:00Z"), ZoneId.of("Asia/Shanghai"));

 service = new SmsCodeService(redis, counter, smsSender, clock); when(redis.opsForValue()).thenReturn(ops);

}

@Test void sendStoresSixDigitCodeForFiveMinutes() {

 when(ops.setIfAbsent(COOLDOWN\_KEY, "1", Duration.ofSeconds(60))).thenReturn(true); when(counter.incrementWithTtl(COUNT\_KEY, Duration.ofDays(1))).thenReturn(1L);

 service.send(PHONE);

 ArgumentCaptor\<String\> code = ArgumentCaptor.forClass(String.class); verify(ops).set(eq(CODE\_KEY), code.capture(), eq(Duration.ofMinutes(5))); assertThat(code.getValue()).matches("\\\\d{6}");

 verify(redis).delete(FAIL\_KEY); _// 新验证码，失败次数清零_ verify(smsSender).send(PHONE, code.getValue()); _// 发出去的就是存进去的_ }

@Test void concurrentReuseLosesTheRace() {

 when(ops.get(CODE\_KEY)).thenReturn("123456"); when(redis.delete(CODE\_KEY)).thenReturn(false); _// 另一个请求已经删掉了_

 assertThatThrownBy(() -\> service.verify(PHONE, "123456")) .extracting(ex -\> ((BusinessException) ex).getErrorCode()) .isEqualTo(ErrorCode.SMS\_CODE\_INVALID);

}

第一个测试同时验证了三件事：验证码是 6 位数字、过期时间正好 5 分钟（44.5.5 节调试训练的预防措 施）、发给用户的就是存进 Redis 的那一个。第二个测试用 delete 返回 false 模拟“并发的另一个请求先删 掉了验证码”，这种时序在真实环境中很难稳定复现，模拟对象却能精确地制造出来。整个工程运行 mvn test 的结果（节选，长行已折行）：

\[INFO\] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.147 s -- in com.example.minimall.service.ProductViewServiceTest \[INFO\] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.304 s -- in com.example.minimall.service.SalesRankingServiceTest \[INFO\] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.241 s -- in com.example.minimall.service.SmsCodeServiceTest

... \[INFO\] Tests run: 50, Failures: 0, Errors: 0, Skipped: 0

\[INFO\] BUILD SUCCESS

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

Mockito 测试证明的是“业务分支正确、发出了预期的命令”，不能证明 Lua 脚本在真实 Redis 中的行为、 过期时间是否真的生效。后者需要连接真实的 Redis：第 49 章会介绍用 Testcontainers 自动启动一个 `redis:7.4` 容器的写法，你可以用它为这些代码编写集成测试（44.18 节扩展挑战 6）。

**最佳实践** **用 Redis 实现临时状态的检查清单**

1. 每个“判断 + 写入”都用一条原子命令完成： `SET NX EX` 、 `INCR` 、 `SADD` 的返回值、 `DEL` 的返回 值，或者 Lua 脚本，不要拆成“先查再写”。
2. 过期时间与写入在同一条命令中设置；计数器使用 `INCR` + `EXPIRE` 时用 Lua 保证原子性。
3. 区分核心依赖与附属功能：附属功能捕获 `DataAccessException` 降级，核心功能返回 503。
4. 时间相关的逻辑注入 `Clock` ，用固定时间测试跨天、跨时区的边界。
5. 用 Mockito 覆盖每个分支，用 redis-cli 检查 key、TTL 与 value 是否可读，用 Testcontainers 验 证真实行为。

### 44.17 本章练习

### 一、概念题

| **练习 44-1** | 　有人说“Redis 是单线程的，所以它只能用一个 CPU 核心，而且所有操作都是原子的”。这句 |
| ---: | --- |
| 话有哪些不准确的地方？请准确描述 Redis 的线程模型。 |  |
| **练习 44-2** | 　分别说出下列需求最适合的 Redis 数据结构和核心命令：（1）用户最近浏览的 20 件商品； |

（2）每个用户每天只能领一次的优惠券；（3）每日热销前 10 名；（4）用户购物车；（5）手机号 60 秒内 只能发送一次验证码；（6）商品详情页的每日独立访客数。

| **练习 44-3** | 　解释 Redis 的过期删除策略，并说明内存达到  | `maxmemory` |  时， | `noeviction` | 、 | `allkeys-lru` | 、 |
| ---: | --- | --- | --- | --- | --- | --- | --- |
| `volatile-ttl` |  三种策略的行为有什么不同。 |  |  |  |  |  |  |
| **练习 44-4** | 　RDB 与 AOF 各有什么优缺点？为什么说“开启了 AOF 的 Redis 也不能替代 MySQL 保存订 |  |  |  |  |  |  |

单”？

### 二、代码阅读题

**练习 44-5**　依次执行下面的命令，写出每条命令的返回值，并解释最后两条的结果。

```
SET minimall:sms:code:13800000002 120938 EX 300TTL minimall:sms:code:13800000002
SET minimall:sms:code:13800000002 554201TTL minimall:sms:code:13800000002
INCR minimall:sms:code:13800000002TTL minimall:sms:code:13800000002
```

**练习 44-6**　某服务注入了 Spring Boot 自动配置的 `RedisTemplate<Object, Object>` ，执行下面的代码。

说出第 2 行的结果，以及运维在 redis-cli 中执行 `GET minimall:stat:pv` 会看到什么。

**Java**

```
redisTemplate.opsForValue().set("minimall:stat:pv", 0L);redisTemplate.opsForValue().increment("minimall:stat:pv");
```

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

### 练习 44-7　阅读下面的事务，写出 EXEC 的返回结果，以及执行后 minimall:demo:a 与 minimall:demo:b 的值（执行前两个 key 都不存在， minimall:demo:list 是一个 List）。

MULTI INCR minimall:demo:a

INCR minimall:demo:list INCR minimall:demo:b

EXEC

### 练习 44-8　分别对下面三个 ZINCRBY 之后的有序集合执行 ZREVRANGE minimall:rank:demo 0 -1

### WITHSCORES ，写出结果并解释顺序： ZINCRBY minimall:rank:demo 3 9 、 ZINCRBY minimall:rank:demo 3 15 、 ZINCRBY minimall:rank:demo 5 6 。

## 三、编程练习

### 练习 44-9　改造 ProductViewService.recordView(productId, userId) ：同一用户 10 分钟内重复浏览同一

### 商品只计一次。要求不出现“先检查再写入”的竞态。

### 练习 44-10　在 SalesRankingService 中增加 weeklyTop(LocalDate today, int n) ：返回含今天在内近 7

### 天的销量前 n 名。

### 练习 44-11　用 Bitmap 实现签到功能： sign(userId, date) 、 hasSigned(userId, date) 、 countThisMonth(userId, date) 。写出 key 的设计和核心代码。

## 四、调试练习

### 练习 44-12　登录失败限流的代码如下，上线一周后，部分用户反映“密码输对了也提示失败次数过多”， 而且再也解不开。redis-cli 中看到 TTL minimall:login:fail:alice 返回 -1 。请找出原因并修复。

**Java**

public void recordFailure(String username) { String key = "minimall:login:fail:" + username;

 Long count = redis.opsForValue().increment(key); if (count != null && count == 1) {

 redis.expire(key, Duration.ofMinutes(15)); }

}

### 练习 44-13　同事写了下面的配置，启动后发现 value 是 JSON，但 Hash 的字段名仍然是

### \\xac\\xed\\x00\\x05t\\x00\\x02... 这样的乱码。请指出问题并修复。

**Java**

template.setKeySerializer(RedisSerializer.string()); template.setValueSerializer(json);

template.setHashValueSerializer(json);

### 练习 44-14　使用 44.15.4 节的 redisTemplate （ GenericJackson2JsonRedisSerializer ）保存浏览量，读

### 取时报错。请解释原因并给出两种修复方式。

**Java**

redisTemplate.opsForValue().set("minimall:product:views:15", 1001L); Long views = (Long) redisTemplate.opsForValue().get("minimall:product:views:15");

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

```
java.lang.ClassCastException: class java.lang.Integer cannot be cast to class
    java.lang.Long (java.lang.Integer and java.lang.Long are in module java.base of
    loader 'bootstrap')
```

## 五、实践任务

### 练习 44-15　用 Docker 启动 `redis:7.4` ，在 redis-cli 中为五种数据结构各完成一个本章的场景；然后向

### 一个 Hash 写入 513 个字段，观察 `OBJECT ENCODING` 在第 512 个和第 513 个字段前后的变化，并解释原 因。

### 练习 44-16　用挂载数据卷并开启 AOF 的方式启动 Redis，写入一些计数器和购物车数据后执行 `docker rm`

### `-f redis` ，再用相同的数据卷重新创建容器，验证数据仍在；再用不挂载数据卷、不开启 AOF 的方式重复一 次，比较结果，并查看 `/data/appendonlydir` 中的文件。

### 44.18 迷你项目：商品浏览量计数 + 每日热销排行榜 + 验证码服务

## 需求

### 为 MiniMall 实现三个基于 Redis 的功能：商品详情的浏览量计数、按北京时间自然日统计的热销排行榜、带 频率限制的短信验证码。商品数据暂时用内存中的商品目录代替（取自共享种子数据），MySQL 部分在第 45 章与缓存一起接入。

## 功能清单

| **接口** | **规则** | **失败时** |
| --- | --- | --- |
| `POST/api/auth/sms-code` | 请求体 `{"phone": "..."}` ；60 秒冷却；每天最多 10 条；验证码 6 位、5 分钟有效 | 400 `VALIDATION_FAILED` ；429`TOO_MANY_REQUESTS` ；Redis 不可用 503 |
| `POST/api/auth/sms-code/verify` | 请求体 `{"phone": "...", "code": "..."}` ；一次性；最多输错 5 次 | 400 `SMS_CODE_INVALID` |
| `GET/api/products/{id`} | 返回商品详情，浏览量加 1；Redis 故障不影响详情 | 404 `PRODUCT_NOT_FOUND` |
| `GET/api/products/{id}/views` | 返回 `{"productId": 15, "views": 42}` | 404；Redis 不可用 503 |
| `GET/api/products/hot` | `top` 为 1～100（默认 10）， `date` 为 ISO 日期（默认今天） | 400 `VALIDATION_FAILED` （ `top` 越界）；400`MALFORMED_REQUEST` （ `date` 格式错误） |
| `POST/api/demo/sales` | 演示用：模拟“商品卖出 quantity 件”，写入当天榜单 | 400；404 |

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

### 技术要求

- 业务代码只使用 `StringRedisTemplate` ； `redisTemplate` Bean 按 44.15.4 节配置，用于演示对象序列 化。
- 所有 key 由 `RedisKeys` 生成，每个方法注释写明结构与过期时间； `INCR` + `EXPIRE` 通过 Lua 脚本原子执

行。

- 注入 `Clock` 计算业务日（ `Asia/Shanghai` ）。
- 配置 `spring.data.redis.timeout` 与 `connect-timeout` ； `GlobalExceptionHandler` 把 Redis 连接失败和

超时翻译成 503。

- 测试：用 Mockito 覆盖 Service 的每个分支，用 `@WebMvcTest` + `@MockitoBean` 覆盖接口的状态码与错

误码；直接调用序列化器，验证写入 Redis 的字节可读。

### 实现步骤提示

1. 复制第 30 章的工程骨架，加入 `spring-boot-starter-data-redis` ，按 44.15.1 节编写 `application.yml` ；用 `docker run -d --name redis -p 127.0.0.1:6379:6379 redis:7.4` 启动 Redis （44.3.1 节）。
2. 编写 `RedisKeys` 、 `RedisCounter` （44.14.3 节）和 `ClockConfig` 。
3. 编写 `SmsCodeService` 与 `SmsSender` 接口，本地实现 `LoggingSmsSender` 只打印脱敏后的手机号 （44.16.1 节）。
4. 编写 `ProductViewService` 与 `SalesRankingService` （44.16.2、44.16.3 节），在 `ProductController` 中 组合。
5. 编写 `ErrorCode` （新增 `SMS_CODE_INVALID` ）、 `BusinessException` 和 `GlobalExceptionHandler` 。
6. 先写 Mockito 测试，再用 curl 与 redis-cli 联调。参考实现见 配套源码/章节示例`/ch44-redis-basics/` 。

### 验收标准

- `mvn test` 全部通过（参考实现共 50 个测试，不需要 Redis 服务器）。
- 连续两次调用发送接口，第二次返回 429；redis-cli 中 `TTL minimall:sms:code:13800000001` 在 1～300

之间， `GET` 能看到 6 位验证码，应用日志中搜索不到这个验证码。

- 输错 5 次后，正确的验证码也无法通过；验证成功一次后，再用同一个验证码返回 400。
- 访问商品 15 的详情 3 次后， `GET minimall:product:views:15` 返回 `"3"` ； `docker stop redis` 后详情接

口仍返回 200，日志中有 WARN， `/views` 返回 503。

- 调用演示接口制造销量后， `/api/products/hot` 的顺序与 `ZREVRANGE minimall:rank:sales:`当天日期`  0 -1 ` `WITHSCORES` 一致， `TTL` 约为 8 天。
- redis-cli 中所有 key 和 value 都可读，没有 `\xac\xed` 开头的内容；全程没有使用 `KEYS` 。

### 扩展挑战

1. 实现练习 44-9、44-10：同一用户 10 分钟内只计一次浏览；近 7 日热销榜。
2. 用 HyperLogLog 增加“商品每日独立访客数”，并与浏览量一起返回。
3. 把手机号换成 HMAC-SHA256 摘要后再放进 key（密钥来自环境变量），思考换密钥时旧 key 怎么办。
4. 429 响应增加 `Retry-After` 响应头（第 27 章），值为冷却 key 的剩余秒数。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

5. 每 5 分钟把浏览量的增量汇总写入 MySQL 的统计表，思考如何做到“不丢、不重复”（第 57 章定时任 务）。
6. 阅读第 49 章后，用 Testcontainers 启动 `redis:7.4` ，为 `RedisCounter` 的 Lua 脚本编写真实的集成测 试。

### 44.19 面试题

### 初级 Beginner

**Q1. Redis 是什么？它和 MySQL 有什么区别？后端一般用它做什么？**

**参考答案：** Redis 是基于内存的键值数据库，value 可以是 String、Hash、List、Set、Sorted Set 等数据结 构，单条命令通常在微秒级完成。与 MySQL 相比：MySQL 数据在磁盘上，支持 SQL、JOIN 和完整的 ACID 事务，是业务数据的真相来源；Redis 数据在内存中，只能按 key 访问，容量受内存限制，持久化也可 能丢失最近的写入。后端常用它做缓存、计数器、排行榜、验证码与 Token 黑名单等带过期时间的临时数 据、多实例共享状态、限流和分布式锁。订单、支付这类不能丢的数据必须以 MySQL 为准。 **考察点：** 是否理解两者是分工而不是替代；能否说出具体场景，并知道 Redis 的边界。

**Q2. Redis 的五种基本数据结构各适合什么场景？**

**参考答案：** String：缓存的 JSON、计数器（ `INCR` ）、验证码与标记（ `SET NX EX` ）。Hash：对象的多个属

性、购物车（ `HINCRBY` ），适合按字段读写。List：最近浏览、最新动态（ `LPUSH` + `LTRIM` ），简单队列（没 有确认机制）。Set：标签、去重（ `SADD` 的返回值）、共同关注（ `SINTER` ）、抽奖（ `SPOP` ）。Sorted Set：排行榜（ `ZINCRBY` 、 `ZREVRANGE ... WITHSCORES` ）、按时间排序、延迟任务。另外还有 Bitmap（签 到）、HyperLogLog（UV 统计）、Stream（消息流）等扩展类型。

**考察点：** 能否把结构与场景、命令对应起来，而不是只背名字。

**Q3. 为什么生产环境禁止使用 KEYS？用什么代替？**

**参考答案：** `KEYS` 一次遍历整个键空间，时间复杂度 O(N)，Redis 又是单线程执行命令，key 很多时它会阻 塞主线程几百毫秒甚至几秒，期间所有请求排队或超时。替代方案是 `SCAN` 游标分批遍历，每次只做少量工 作；使用时要注意 `COUNT` 只是提示、结果可能重复（需要去重）、遍历期间新增的 key 不一定返回。更根本 的做法是不依赖“按模式查找 key”的设计，并通过 ACL 禁止业务账号执行 `KEYS` 。

**考察点：** 是否把 `KEYS` 的危害与单线程模型联系起来；是否真正用过 `SCAN` 并知道它的语义。

### 中级 Intermediate

**Q4. Redis 为什么快？“单线程”是什么意思？Redis 6 的多线程又是怎么回事？**

**参考答案：** 四个原因：数据在内存中；为场景设计的数据结构（哈希表 O(1)、跳表 O(log N)、小对象的紧 凑编码）；单线程执行命令，没有锁竞争和线程切换，单条命令天然原子；I/O 多路复用（epoll 等）让一个 线程同时服务大量连接。“单线程”准确地说是“命令由一个主线程逐条执行”，进程中还有后台线程（关闭 文件、AOF 刷盘、 `UNLINK` 异步释放内存），RDB 和 AOF 重写由子进程完成。Redis 6.0 引入的 I/O 线程只

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

负责网络读写和协议解析，命令仍由主线程执行，默认关闭。单线程的代价是任何慢命令都会阻塞所有客户 端。

**考察点：** 能否准确区分“命令执行单线程”与“进程单线程”；是否知道单线程的风险。

**Q5. Redis 的过期 key 是怎么删除的？内存满了会发生什么？** **参考答案：** 惰性删除加定期删除：访问 key 时检查是否到期，到期就删除；后台任务每秒执行若干次（ `hz` 默认 10），在时间限额内抽查带过期时间的 key 并删除到期的，到期比例高就继续。所以过期 key 可能短暂 占用内存。内存达到 `maxmemory` 时按 `maxmemory-policy` 处理：默认 `noeviction` 拒绝写入并返回 OOM 错 误； `allkeys-lru` 、 `allkeys-lfu` 在所有 key 中淘汰最近最少使用或最不常用的，适合纯缓存； `volatile-*` 只淘汰设置了过期时间的 key； `volatile-ttl` 淘汰剩余时间最短的。Redis 的 LRU 是采样近似实现。 **考察点：** 过期与淘汰是两个不同的机制；能否根据数据性质选择策略。

**Q6. RDB 和 AOF 有什么区别？生产环境怎么选？** **参考答案：** RDB 定期把全部数据写成二进制快照， `BGSAVE` 通过 `fork` 子进程和写时复制完成，文件小、恢 复快，但会丢失上次快照后的写入， `fork` 在大内存时有停顿和内存放大。AOF 记录每条写命令， `appendfsync everysec` 时最多丢失约 1 秒，文件大，需要后台重写压缩。Redis 4.0 起支持混合持久化 （AOF 重写时基础部分用 RDB 格式），兼顾加载速度和数据完整性。纯缓存可以只用 RDB 甚至不持久化； 计数、排行、会话等只存在于 Redis 的数据应开启 AOF，并定期备份 RDB 到其他机器。无论哪种都不能替 代数据库。

**考察点：** 是否理解丢失量、恢复速度、 `fork` 开销的权衡，以及持久化的局限。

**Q7. StringRedisTemplate 和 RedisTemplate 有什么区别？为什么 redis-cli 里会看到** `\xac\xed` **开头的** **key？**

**参考答案：** `StringRedisTemplate` 的 key 和 value 都用 UTF-8 字符串序列化，写入的就是可读文本。 Spring Boot 自动配置的 `RedisTemplate<Object, Object>` 没有指定序列化器，默认使用 JDK 原生序列化， key 和 value 都带魔数 `AC ED 00 05` 和类型描述，所以 redis-cli 中看到 `\xac\xed\x00\x05t...` ，用原来的 字符串查不到，计数器也无法 `INCR` 。解决方法：计数和字符串用 `StringRedisTemplate` ；需要存对象时定义 名为 `redisTemplate` 的 Bean，key 用 `StringRedisSerializer` 、value 用 JSON 序列化器，并且四个序列化 器都要设置。

**考察点：** 是否踩过序列化的坑；能否把现象（乱码 key）与原理（第 14 章的原生序列化格式）联系起来。

### 实践 Practical

**Q8. 如何用 Redis 设计一个短信验证码服务？** **参考答案：** 验证码用 `SET minimall:sms:code:{phone} code EX 300` 保存，覆盖旧码；发送前用 `SET` `minimall:sms:cooldown:{phone} 1 NX EX 60` 实现 60 秒冷却，写入失败返回 429；用当天日期作为 key 的一 部分， `INCR` + `EXPIRE` （Lua 保证原子）限制每天最多 10 条。校验时 `GET` 后做恒定时间比较；输错用计数 器记录，达到 5 次删除验证码，防止穷举一百万种组合；正确时以 `DEL` 的返回值为准，只有删除成功的请求 才算通过，保证一次性使用。验证码用 `SecureRandom` 生成，不写日志；短信发送失败时删除冷却标记。 Redis 不可用时返回 503，不能降级跳过。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**考察点：** 原子性（每个判断 + 写入一条命令完成）、防刷与防暴力破解的安全意识、细节完整度。

**Q9. 如何实现商品销量排行榜？分数相同时怎么排？如何得到周榜？** **参考答案：** 每天一个 Sorted Set，key 如 `minimall:rank:sales:20260315` ，支付成功后 ` ZINCRBY key  `数量 商品`ID` ，查询前 N 名用 `ZREVRANGE key 0 N-1 WITHSCORES` ，名次用 `ZREVRANK` 加 1，再用一次批量查询补齐 商品名称价格。key 设置 8 天左右的过期时间。分数相同时 Redis 按 member 的字典序排列，如果需要“先 到先得”，可以把时间编码进分数的小数部分，但要注意 double 的精度。周榜用 `ZUNIONSTORE` 把 7 个日榜 合并到一个临时 key（分数默认相加）并设置短过期时间，按需缓存结果。“今天”按业务时区计算，通过注 入 `Clock` 测试跨天边界。

**考察点：** 命令熟练度、key 的时间维度设计、并列与时区等边界意识。

**Q10. 用 INCR 和 EXPIRE 实现限流计数时有什么问题？怎么解决？** **参考答案：** 两条命令不是原子的： `INCR` 成功后，如果应用崩溃、重启或 `EXPIRE` 超时失败，key 就没有过期 时间，计数永不归零，用户被永久限制；而且之后 `INCR` 不再返回 1，代码也不会再补设过期时间。解决：用 Lua 脚本把 `INCR` 和“计数为 1 时 `EXPIRE` ”放进一个原子操作；或者先 `SET key 0 EX ttl NX` 再 `INCR` （ `INCR` 不会清除已有的过期时间）；或者每次检查 `TTL` 为 -1 时补设。上线后还要清理已经存在的无过期时 间的 key。

**考察点：** 对多命令原子性的理解；是否知道 Lua 的用途与 `INCR` 保留 TTL 的细节。

### 场景 Scenario

**Q11. 线上 Redis 的请求突然大面积超时，你会怎么排查？** **参考答案：** 先确认范围：所有命令都慢还是部分 key 慢，应用侧异常是 `QueryTimeoutException` 还是连接失 败。然后在 Redis 侧依次检查： `SLOWLOG GET` 看是否有 `KEYS` 、大集合的 `HGETALL` 、大 key 的 `DEL` 、复杂 Lua 等慢命令； `INFO` 看 `used_memory` 是否接近 `maxmemory` 、 `evicted_keys` 是否暴涨、 `connected_clients` 是否异常； `INFO persistence` 看是否正在 `BGSAVE` 或 AOF 重写（大内存 `fork` 会停顿）； `redis-cli --` `bigkeys` 、 `--hotkeys` 找大 key 和热 key；最后排查网络和宿主机资源。止血：停止或回滚问题代码，用 `UNLINK` 分批处理大 key，热 key 加本地缓存。长期：禁用危险命令、设置合理超时并降级、监控慢日志与内 存。

**考察点：** 是否有从现象到工具的系统排查思路，并能把单线程模型、持久化 `fork` 、大 key 等知识串起来。

**Q12. 公司的 Redis 内存使用率持续上涨，已经到了 90%，你怎么处理？** **参考答案：** 先止损：确认 `maxmemory` 与淘汰策略，避免被操作系统杀掉；纯缓存实例可以临时扩容或切换为 `allkeys-lru` 。再定位：用 `INFO keyspace` 对比 `keys` 与 `expires` ，找出大量没有过期时间的 key；用 `--` `bigkeys` 、 `--memkeys` 、 `MEMORY USAGE` 找大 key；用 `SCAN` 按前缀抽样统计，找出增长最快的业务。常见根 因：缓存没设 TTL、List 没有 `LTRIM` 、计数器的 `EXPIRE` 丢失、把整表塞进一个 key。根治：按前缀补设 TTL 或清理，拆分大 key，修复代码，缓存与重要数据分实例部署，配置内存告警。

**考察点：** 能否先保可用再找根因；对 key 生命周期管理的理解。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**Q13. 新版本发布后，读取 Redis 缓存时大量报错，回滚后正常。可能是什么原因？如何避免？** **参考答案：** 很可能是缓存数据与新代码不兼容。使用 JDK 序列化时，类结构变化导致 `serialVersionUID` 不 一致，抛出 `InvalidClassException` ；使用 `GenericJackson2JsonRedisSerializer` 时，类被重命名或移动包 后 `@class` 指向的类不存在，抛出 `Could not read JSON: ... Cannot locate class` ；字段类型变化也会导致 反序列化失败。止血：读取缓存失败时当作未命中，查数据库并回填；或者批量删除受影响的 key。预防：缓 存使用不依赖类名的 JSON（ `StringRedisTemplate` + `ObjectMapper` ）；结构不兼容时更换 key 的版本号； 发布前演练“新代码读旧缓存”。

**考察点：** 能否从序列化原理推断故障原因；是否有“缓存读取失败应降级”的工程意识。

### 44.20 本章小结

- **定位**：Redis 是内存中的键值数据库，value 是各种数据结构。它与 MySQL 分工合作：MySQL 是真相来 源，Redis 负责热点数据、计数、排行、带过期时间的临时状态和多实例共享状态。访问量小、强一致、 复杂查询的场景不需要它。
- **为什么快**：数据在内存中、数据结构高效、单线程执行命令（无锁、单条命令原子）、I/O 多路复用。 “单线程”指命令由主线程逐条执行；后台线程、子进程和 Redis 6 的 I/O 线程负责其他工作。任何慢命 令都会阻塞所有客户端，用 `SLOWLOG` 排查。
- **通用命令**：牢记 `TTL` 的 -1 与 -2； `SET` 不带过期选项会清除原有的 TTL， `INCR` 会保留；生产禁用 `KEYS` ，用 `SCAN` ；删除大 key 用 `UNLINK` 。
- **五种结构**：String（缓存、计数、 `SET NX EX` ）、Hash（购物车、按字段更新）、List（最新 N 条，配合 `LTRIM` ）、Set（标签、去重、交集、抽奖）、Sorted Set（排行榜、延迟任务）。“判断 + 写入”要用 一条原子命令完成。
- **key 设计**： 业务:对象:标识 ，由 `RedisKeys` 集中生成；每类 key 都有明确的生命周期；控制大 key，分 散热 key；格式变化时换 key。
- **过期与淘汰**：惰性删除 + 定期删除； `maxmemory` 默认不限制，必须显式设置；淘汰策略按数据性质选 择，缓存与不能丢的数据最好分实例。
- **持久化与高可用**：RDB 快照小而快、会丢最近的写入， `fork` 有开销；AOF `everysec` 约丢 1 秒；混合持 久化兼顾两者。主从复制是异步的，哨兵负责自动切换，集群用 16384 个哈希槽分片。Redis 的持久化不 等于数据库级别的可靠。
- **其他能力**：Pipeline 减少往返但不原子； `MULTI/EXEC` 不回滚；Lua 脚本实现自定义原子操作但要短； Pub/Sub 不持久化；Stream 支持消费组；Bitmap 存海量布尔状态；HyperLogLog 以约 0.81% 的误差 做基数统计。
- **Spring Boot**： `spring.data.redis.*` 配置，Lettuce 懒连接、默认超时 60 秒，必须设置短超时。自动 配置的 `RedisTemplate` 使用 JDK 序列化，会写出 `\xac\xed` 开头的乱码；业务代码优先用 `StringRedisTemplate` ，存对象时配置 JSON 序列化器并 `copy()` 一份 `ObjectMapper` 。连不上、认证失 败、超时、命令错误分别对应不同的异常类型。
- **实战**：验证码用冷却、每日上限、失败次数和“以 DEL 结果为准”的一次性使用保证安全；浏览计数在 Redis 故障时降级；排行榜按业务日分 key，批量补齐商品信息；用 Mockito 验证每个分支，注入 `Clock` 固定时间。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**知识连接** **本章知识的后续应用**

- 第 45 章：在本章的 String、TTL、 `SET NX` 、Lua 基础上实现 Cache Aside、缓存穿透/击穿/雪崩的

防护、分布式锁和基于 Redis 的限流。

- 第 47 章：用 `SET NX EX` 实现消息去重；对比 Redis Stream 与 RabbitMQ。
- 第 49 章：用 Mockito 与 Testcontainers 测试 Redis 相关代码；第 51 章：用 Docker Compose 编排 Redis 并配置健康检查。
- 第 54 章：通过 Actuator 监控 Redis 健康状态；第 59、60 章：热点数据、读写分离与缓存架构设 计。
- 第 64 章：LearnHub 的课程缓存、热门课程排行与登录限流，完整复用本章的模式。

### 44.21 掌握检查清单（Mastery Checklist）

我能向同学解释 Redis 与 MySQL 的分工，并针对一个需求判断该不该引入 Redis。

我能准确说出 Redis 为什么快、“单线程”的含义以及 I/O 线程的作用，并能举出三种会阻塞 Redis 的 命令。

我能用 Docker 启动 `redis:7.4` ，在 redis-cli 中读懂各种回复格式，并说出 `TTL` 返回 -1 与 -2 的区别。

我能为验证码、计数、购物车、最近浏览、去重、排行榜各选出合适的数据结构并写出命令。

我能解释为什么生产环境禁用 `KEYS` ，并用 `SCAN` （redis-cli 与 Java 两种方式）完成遍历。

我能按规范为一个新功能设计 key 和过期策略，并识别大 key、热 key 及其处理方法。

我能说明过期删除与内存淘汰的区别，并为纯缓存和重要数据分别选择淘汰策略。

我能比较 RDB 与 AOF，用 Docker 开启 AOF 并验证数据在容器重建后仍然存在。

我能说出 Pipeline、事务、Lua 脚本各自能否保证原子性，并用 Lua 把 `INCR` + `EXPIRE` 变成原子操作。

我能在 Spring Boot 中配置 Redis 连接与超时，区分 `StringRedisTemplate` 与 `RedisTemplate` ，并正确 配置四个序列化器。

看到 `\xac\xed` 开头的 key、 `LinkedHashMap` 的 `ClassCastException` 、 `NOAUTH` 、 `WRONGTYPE` 、 `Connection refused` 时，我能独立定位原因并修复。

我能独立实现带冷却、每日上限、防暴力破解和一次性使用的验证码服务，并用 Mockito 测试它的每个

分支。

### 44.22 练习答案与解析

**练习 44-1 解答**　三处不准确。第一，Redis 进程不只有一个线程：命令由主线程执行，但还有后台线程（关

闭文件、AOF 刷盘、异步释放内存），RDB 快照和 AOF 重写由 `fork` 出的子进程完成，Redis 6.0 起还可以 开启 I/O 线程处理网络读写。第二，执行命令只占用一个核心，但其他工作会用到更多核心；需要更高吞吐 时通常部署多个实例或集群。第三，只有**单条命令**是原子的：多条命令之间可能插入其他客户端的命令， Pipeline 不是原子的， `MULTI/EXEC` 不能回滚，应用中“先 GET 再 SET”的读改写也不是原子的，需要原子 组合时用 Lua 脚本。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**练习 44-2 解答**　（1）List： `LREM` 去掉旧位置、 `LPUSH` 放到最前、 `LTRIM 0 19` 保留 20 个。（2）Set： `SADD minimall:coupon:claimed:`日期 用户`ID` ，返回 1 表示首次领取、0 表示已领过，判断和记录一步完成。 （3）Sorted Set： `ZINCRBY` 累加销量， `ZREVRANGE key 0 9 WITHSCORES` 取前 10。（4）Hash： `HINCRBY` 加 购、 `HDEL` 删除、 `HGETALL` 列出。（5）String： `SET cooldown-key 1 NX EX 60` ，写入失败说明 60 秒内发 过。（6）HyperLogLog： `PFADD` 记录用户、 `PFCOUNT` 估算人数，只占 12 KB。

**练习 44-3 解答**　过期删除是惰性删除（访问时检查并删除）加定期删除（每秒约 10 次在时间限额内抽查并 删除到期的 key），所以过期 key 可能短暂占用内存。淘汰发生在内存达到 `maxmemory` 时： `noeviction` 不 删除任何数据，需要内存的写命令返回 OOM 错误，读命令正常； `allkeys-lru` 在全部 key 中用采样近似 LRU 淘汰最近最少使用的； `volatile-ttl` 只在设置了过期时间的 key 中淘汰剩余时间最短的，如果没有这样 的 key 可淘汰，写命令同样报错。

**练习 44-4 解答**　RDB 是全量快照，文件小、恢复快，但会丢失上次快照后的写入， `fork` 有停顿和内存放 大；AOF 记录写命令， `everysec` 约丢 1 秒，文件大、恢复慢，需要重写。订单不能只放在 Redis 中： `everysec` 仍可能丢数据，主从复制是异步的，故障切换会丢失最近的写入；Redis 没有 SQL、约束、外键和 可回滚的事务，无法保证订单与明细、库存之间的一致性；容量还受内存限制。MySQL 的 redo log、事务和 约束（第 23 章）才是订单需要的可靠性保证。

**练习 44-5 解答**　依次返回： `OK` 、 `(integer) 300` （或略小于 300）、 `OK` 、 `(integer) -1` 、 `(integer)` `554202` 、 `(integer) -1` 。第二次 `SET` 没有带 `EX` ，覆盖值的同时清除了过期时间，验证码从此永不过期 （44.5.5 节的调试训练）；值 `554201` 是整数文本，所以 `INCR` 能成功执行，而 `INCR` 不会改变过期时间， 它仍是 -1。这也提醒你：验证码这类“看起来像数字”的字符串要按字符串处理。

**练习 44-6 解答**　自动配置的模板对 key 和 value 都使用 JDK 序列化：key 实际是 `\xac\xed\x00\x05t\x00\x10minimall:stat:pv` （长度 16 即 `\x10` ），value 是 82 字节的序列化 `Long` （44.15.3 节的运行结果）。第 2 行对这个 key 执行 `INCR` ，而 value 不是整数文本，Redis 返回 `ERR value` `is not an integer or out of range` ，Java 中表现为 `RedisSystemException: Error in execution` ，原因是 `RedisCommandExecutionException` 。redis-cli 中 `GET minimall:stat:pv` 返回 `(nil)` ，因为字符串 key 与 JDK 序列化后的 key 不是同一个。改用 `StringRedisTemplate` ，并且不需要预先 `set` 为 0，直接 `increment` 即可。

**练习 44-7 解答**　`EXEC` 返回 `1) (integer) 1` 、 `2) (error) WRONGTYPE Operation against a key holding` `the wrong kind of value` 、 `3) (integer) 1` 。执行后 `minimall:demo:a` 和 `minimall:demo:b` 的值都是 `"1"` 。第 2 条命令在执行阶段才出错，Redis 事务没有回滚，其余命令照常执行；只有入队阶段就能发现的错 误才会让整个事务以 `EXECABORT` 放弃。

**练习 44-8 解答**　结果为 `1) "6"` 、 `2) "5"` 、 `3) "9"` 、 `4) "3"` 、 `5) "15"` 、 `6) "3"` 。商品 6 分数最高排第 一；9 和 15 分数都是 3，并列时按 member 字符串的字典序排列， `ZREVRANGE` 取字典序的倒序，而字符串 比较时 `"9"` 大于 `"15"` （首字符 `9` 大于 `1` ），所以 9 排在 15 前面。这不是“数字大小”的顺序，需要稳定 的并列规则时要把规则编码进分数。

**练习 44-9 解答**　用 `SET NX EX` 做 10 分钟的去重标记，写入成功才计数（代码见配套源码 `RedisApiSnippets` ）：

**Java**

```
void recordUniqueView(Long productId, Long userId) {
    String dedupKey = "minimall:product:viewed:" + productId + ":" + userId;
    Boolean first = redis.opsForValue()
```

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

 .setIfAbsent(dedupKey, "1", Duration.ofMinutes(10)); if (Boolean.TRUE.equals(first)) {

 redis.opsForValue().increment(RedisKeys.productViews(productId)); }

}

### “是否浏览过”和“记录浏览”由 SET NX 一次完成，同一用户的并发请求只有一个能写入成功，不存在先检 查后写入的竞态。去重标记的数量等于 10 分钟内活跃的“用户 × 商品”组合数，到期自动清理。正式代码 中把 key 的拼接加进 RedisKeys 。

### 练习 44-10 解答　用 ZUNIONSTORE 把今天和前 6 天的日榜合并到一个临时 key，分数默认相加，不存在的 日榜按空集合处理：

**Java**

List\<String\> previous = IntStream.rangeClosed(1, 6) .mapToObj(i -\> RedisKeys.dailySalesRank(today.minusDays(i))).toList();

String dest = "minimall:rank:sales:7d:" + today.format(DateTimeFormatter.BASIC\_ISO\_DATE); redis.opsForZSet().unionAndStore(RedisKeys.dailySalesRank(today), previous, dest);

redis.expire(dest, Duration.ofMinutes(10)); _// 汇总结果只是临时数据_ Set\<TypedTuple\<String\>\> top = redis.opsForZSet().reverseRangeWithScores(dest, 0, n - 1);

日榜保留 8 天，正好够用。合并的成本与元素数量有关，所以结果缓存 10 分钟，10 分钟内直接读 dest 。 集群模式下这 8 个 key 必须在同一个槽，可以使用哈希标签，例如 minimall:rank:{sales}:20260315 。 **练习 44-11 解答**　key 为 minimall:sign:{userId}:{yyyyMM} ，偏移量为“日期减 1”，每个用户每月只占 4 字节：

**Java**

String key = "minimall:sign:" + userId + ":" + date.format(DateTimeFormatter.ofPattern("yyyyMM")); _// 202603_

long offset = date.getDayOfMonth() - 1; _// 15 日 → 偏移量 14_ redis.opsForValue().setBit(key, offset, true); _// 签到：SETBIT_

Boolean signed = redis.opsForValue().getBit(key, offset); _// 是否签到：GETBIT_ Long days = redis.execute((RedisCallback\<Long\>) c -\> _// 本月天数：BITCOUNT_ c.stringCommands().bitCount(key.getBytes(StandardCharsets.UTF\_8)));

### StringRedisTemplate 没有直接的 bitCount 方法，所以通过底层连接执行 BITCOUNT 。签到数据通常要保留 较长时间，可以设置一年左右的过期时间；“连续签到天数”可以用 BITFIELD 一次取出整月的位再在 Java 中计算。

**练习 44-12 解答**　排查： TTL 为 -1 说明 key 没有过期时间；查看日志，这些用户第一次登录失败的时刻附 近有 QueryTimeoutException 。根本原因： INCR 与 EXPIRE 是两条命令，第一次计数时 INCR 成功、 EXPIRE 因网络超时（或应用恰好重启）没有执行，key 永不过期；之后 INCR 不再返回 1，代码再也不会补 设过期时间，失败次数只增不减，用户被永久锁定。修复：改用 44.14.3 节的

### RedisCounter.incrementWithTtl(key, Duration.ofMinutes(15)) ，让两步在 Lua 中原子执行；同时用 SCAN

### 遍历 minimall:login:fail:\* ，对 TTL 为 -1 的 key 补设过期时间或直接删除，解锁受影响的用户。

**练习 44-13 解答**　缺少 template.setHashKeySerializer(RedisSerializer.string()) 。 RedisTemplate 初始 化时，凡是没有显式设置的序列化器都使用默认的 JDK 序列化器，所以 Hash 的字段名被序列化成 \\xac\\xed\\x00\\x05t\\x00\\x02... （ \\x02 是字段名长度）。修复：四个序列化器全部设置，并补一个测试断言 template.getHashKeySerializer() 是 StringRedisSerializer （参考 RedisConfigTest ）；已经写入的乱码 字段要清理。

Java 后端开发完整自学教材 · 第三卷（下） 第 44 章 Redis 基础

**练习 44-14 解答**　GenericJackson2JsonRedisSerializer 只为非基本类型的对象写入类型信息， Long 这类 包装类型不写，Redis 中存的就是 "1001" 。读取时目标类型是 Object ，Jackson 遇到较小的整数会创建 Integer ，作者的测试运行结果为 1001L -\> "1001" -\> java.lang.Integer ，强转 Long 时抛出 ClassCastException 。修复一：计数类数据改用 StringRedisTemplate ，用 increment 写、 Long.parseLong 读（推荐，也能直接用 INCR ）。修复二：读取后按数字处理： ((Number) value).longValue() 。 **练习 44-15 解答**　参考命令： for i in $(seq 1 512); do docker exec redis redis-cli HSET minimall:demo:h f$i v \> /dev/null; done ，此时 OBJECT ENCODING minimall:demo:h 返回 "listpack" ；再 执行 HSET minimall:demo:h f513 v ，返回 "hashtable" 。原因是字段数超过了 hash-max-listpack-entries （默认 512）。删除字段让数量回到 512 以下，编码也不会自动转回 listpack。如果某个字段的值超过 64 字 节（ hash-max-listpack-value ），即使字段很少也会立即转换。五种结构的场景命令可以直接复用 44.5–

### 44.9 节的示例。

### 练习 44-16 解答　参考命令： docker run -d --name redis -p 127.0.0.1:6379:6379 -v minimall-redis-

data:/data redis:7.4 redis-server --appendonly yes ，写入数据后 docker rm -f redis ，再用同一条命令 重建，数据仍在， docker exec redis ls /data/appendonlydir 能看到 .base.rdb 、 .incr.aof 和 .manifest 三类文件。不挂载命名数据卷时，官方镜像会为 /data 自动创建一个匿名卷； docker rm -f redis 不会删除它，但新建的容器会拿到另一个全新的匿名卷，看不到旧数据（旧卷成了没人使用的孤儿卷， 可以用 docker volume ls 看到， docker volume prune 清理），所以重建后数据同样“丢了”，开不开 AOF 都一样。另外， docker rm -f 直接杀死进程，Redis 来不及做退出前的快照； docker stop 先发送 SIGTERM（请求进程正常退出的信号），在配置了 RDB 自动快照规则时，Redis 会在退出前保存一次 RDB。这说明持久化取决于两件事：数据有没有写到磁盘，磁盘上的文件是否比容器活得更久。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**PHASE 6 · MIDDLEWARE · 中间件**

## 第 45 章

# Redis 实战：缓存设计、缓存问题与分布式锁

_Chapter 45 · Redis in Practice: Caching & Distributed Locks_

**本章学习目标**

- 解释 MySQL 与 Redis 搭配使用时各自的分工，判断一类数据该不该缓存、TTL 该设多长。
- 画出 Cache Aside 的读写流程，并用并发时序图说明写操作为什么要“先更新数据库、再删除缓 存”，以及删除为什么必须放在事务提交之后。
- 使用 Spring Cache（ `@Cacheable` 、 `@CachePut` 、 `@CacheEvict` ）与 `RedisCacheManager` ，配置 TTL、JSON 序列化、key 前缀与空值策略，排查注解不生效、key 冲突、反序列化失败等问题。
- 区分缓存穿透、击穿、雪崩，分别选用参数校验、空值缓存、布隆过滤器、互斥重建、逻辑过期、随 机 TTL、多级缓存、限流降级加以防护。
- 说清缓存与数据库不一致的几种时序，比较延迟双删、订阅 binlog 与“接受最终一致”的取舍。
- 用 `SET NX PX` 、唯一令牌和 Lua 脚本实现分布式锁，解释锁过期、看门狗、主从切换丢锁与 Redlock 争议，并判断何时改用数据库乐观锁或唯一约束。
- 用 Redis 实现固定窗口与滑动窗口限流，设计“Redis 挂了”时的超时、降级与熔断方案。
- 在 Spring Boot 中实现带空值缓存、随机 TTL、互斥重建与故障降级的商品详情缓存，用 Lua 预扣 库存，并用 Mockito 验证每一个分支。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 16 章（竞态条件、synchronized、多实例下 JVM 锁失效）；第 23 章（事务、 MVCC、乐观锁与库存条件更新）；第 24 章（先优化 SQL，再用缓存）；第 29 章（AOP 代理与自 调用）；第 39 章（ `@Transactional` 与 `@TransactionalEventListener` ）；第 44 章（Redis 数据结 构、 `SET NX EX` 、Lua 脚本、 `RedisKeys` 与序列化配置）。
- **本章解决的问题**：怎样用 Redis 给 MySQL 减压而不引入脏数据；缓存过期、被恶意请求、整体宕 机时怎样保护数据库；部署多个实例时，怎样让一段逻辑互斥执行、让限流计数全局共享。
- **后续应用**：第 46 章用 fanout 广播通知各实例清理本地缓存，第 46、47 章的可靠投递、重试与幂 等消费可以用来把本章秒杀里的内存队列换成 RabbitMQ、让缓存删除失败时可靠重试；第 49 章介 绍用 Testcontainers 启动真实 Redis 做集成测试的方法；第 54 章的指标与告警可以用来监控缓存 命中率；第 57 章幂等设计与并发控制选型；第 58 章熔断降级；第 59、60 章性能优化与秒杀系统 设计；第 64 章 LearnHub 的课程缓存与登录限流。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 45.1 为什么 MySQL 和 Redis 一起使用 MUST KNOW

### 45.1.1 从“商品详情页变慢”说起

MiniMall 做了一次大促。监控显示：商品详情接口 `GET /api/products/{id}` 的请求量从平时的每秒 200 次

涨到了每秒 5000 次，平均耗时从 8 毫秒涨到 300 毫秒，数据库 CPU 长时间 90% 以上。可是那条 SQL 明 明是按主键查询， `EXPLAIN` 显示 `type = const` ，单独执行只要不到 1 毫秒。

问题不在单条 SQL，而在**总量**。每个请求都要从连接池借连接（第 25 章，HikariCP 默认只有 10 个连 接）、把 SQL 发给 MySQL、等它执行完再传回结果，而绝大多数请求查的是首页推荐的那几十件热门商 品。数据库又是最难扩容的部分：应用实例可以加机器，数据库却要承担所有写入和事务，不能简单地复制十 份。

解决思路是：把这些“反复被读、很少变化”的数据复制一份到更快、所有实例都能共享的地方，大部分读请 求在那里得到答案。这个地方就是**缓存（Cache）**，第 44 章的 Redis 正是后端最常用的缓存。

**重要说明** **先优化 SQL，再加缓存**

这是第 24 章强调过的顺序。缓存解决的是“同样的数据被反复读”，不是“这条 SQL 本身很慢”；一 条要 2 秒的查询，在缓存失效的那一刻照样会拖垮数据库（45.8、45.9 节）。

### 45.1.2 缓存、命中与命中率

缓存是一份数据在更快存储中的**副本**。读取时先找缓存：找到了叫**命中（Cache Hit）**，找不到叫**未命中** **（Cache Miss）**。衡量缓存效果的核心指标是**命中率（Hit Ratio）**：

命中率 = 命中次数 ÷（命中次数 + 未命中次数）

回到上面的例子：每秒 5000 次请求，命中率 95% 时，只有 5%，也就是每秒 250 次请求会落到 MySQL，

数据库压力降到原来的二十分之一；命中率掉到 50%，数据库就要承担每秒 2500 次查询。所以设计缓存 时，你关心的不只是“快”，更是“能不能让大多数请求命中”。

MySQL 与 Redis 在缓存体系里的分工是：

| **对比项** | **MySQL** | **Redis（作为缓存）** |
| --- | --- | --- |
| 角色 | 真相来源（Source of Truth） | 数据的副本，可以随时删除重建 |
| 数据是否完整 | 完整 | 只有热点数据，可能缺失、可能过期 |
| 访问方式 | SQL，任意条件查询 | 只能按 key 访问 |
| 一次读取的代价 | 毫秒级，占用数据库连接 | 亚毫秒级，主要是一次网络往返 |
| 丢了会怎样 | 业务数据丢失，是事故 | 重新从 MySQL 加载，只是变慢 |

最后一行是理解本章的关键：**缓存里的数据丢了只是变慢，数据库里的数据丢了才是事故**。所以凡是“缓存和 数据库哪个说了算”的问题，答案永远是数据库。

### 45.1.3 缓存放在哪一层

从用户的浏览器到数据库的磁盘，一路上有好几层都可以缓存，越靠近用户越快，也越难及时更新：

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**浏览器与 HTTP 缓存** Cache-Control、ETag（第 26 章），连请求都省掉

**CDN 与 Nginx** 静态资源、可公开的页面片段（第 52 章）

**应用本地缓存** Caffeine，进程内访问，每个实例各一份（45.15 节）

**分布式缓存 Redis** 所有实例共享一份，亚毫秒级（本章主角）

**MySQL Buffer Pool** 数据库自己缓存的数据页（第 22、24 章）

**磁盘上的数据文件** 真相来源的最终落点

本章讨论应用层的 Redis 缓存，代码写在 **Service 层**：Controller 只负责 HTTP 的输入输出；Mapper 层的 缓存（第 38 章的 MyBatis 二级缓存）只认识 SQL 和命名空间，不知道商品改名后哪些关联查询也该失效； 只有 Service 层既知道缓存的是哪个业务对象，又知道哪些写操作会让它过时。

### 45.1.4 什么数据适合缓存

判断一类数据适不适合缓存，看五个特征：读多写少；能容忍短暂的不一致；查询或计算的代价高；访问集中 在少数热点上（大促时 20% 的商品承担了 80% 以上的访问）；数据量可控，放得进内存。对照 MiniMall：

| **数据** | **适合缓存吗** | **理由** |
| --- | --- | --- |
| 商品详情 | 适合 | 读远多于写；价格晚几秒更新可以接受，下单时以数据库为准（第39 章） |
| 分类列表 | 非常适合 | 几十条、极少修改，可以整体缓存 1 小时 |
| 角色的权限列表 | 适合，修改时必须删除 | 每个请求都要用，第 42 章已经用过 |
| 详情页展示的库存数字 | 可以，TTL 要短 | 展示允许略有偏差；**扣减库存绝不能读缓存** |
| 账户余额、支付状态 | 不适合 | 要求强一致，读错一次就是资金事故 |
| 每个用户都不同的个性化结果 | 视情况 | key 太分散，命中率低，缓存的收益很小 |

**开发者思维** **缓存里的库存能拿来判断“能不能买”吗？**

不能。缓存里的库存是某一时刻的快照，几百毫秒前它是 1，现在可能已经是 0。详情页显示“有货” 只是提示，真正下单时仍要靠第 23 章的条件更新 `UPDATE products SET stock = stock - ? WHERE id =` `? AND stock >= ?` 在数据库里原子地判断和扣减。

推广开来：**缓存可以用来“展示”和“快速拒绝”，不能用来做最终的业务判断**。45.14.4 节在 Redis 里预扣库存，也只是在数据库前面挡掉注定失败的请求。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 45.2 缓存读写流程 MUST KNOW

先从全局看一次商品详情的读和写，后面各节都是在这张图的某个环节上做文章：

客户端

PUT /api/products/15

GET /api/products/15

ProductService.getById 更新 MySQL 并提交事务

Redis 中有 删除缓存

minimall:product:15 吗？ DEL minimall:product:15

未命中

查询 MySQL 命中

按主键 SELECT

回填 Redis 反序列化 JSON

SET key json EX 1800

返回商品详情

- **命中路径**：一次 Redis 网络往返（同机房约 0.2–0.5 毫秒），加上 JSON 反序列化，完全不碰数据库。
- **未命中路径**：先访问 Redis 扑空，再查 MySQL，再把结果写回 Redis。它比“根本没有缓存”还多了两 次 Redis 访问，所以命中率低的缓存反而会让系统变慢。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**写路径**：更新数据库，再删除缓存，下一次读取时重建。写路径的细节恰恰是缓存设计里最容易出错的地 方，45.3 节专门讨论。

key 沿用第 44 章 44.10 节的规范：商品详情缓存是 String 类型，key 为 `minimall:product:{id}` ，value 是 `ProductResponse` 的 JSON，所有 key 都由 `RedisKeys` 生成。

**通俗理解** **图书馆前台的热门书架** 图书馆的书库（MySQL）什么书都有，但取一次书要走很远。于是前台放了一个热门书架（Redis）， 放着最常被借的书的复印件。读者先看书架（查缓存），有就直接拿走（命中）；没有就去书库取书， 顺手复印一份放上书架（未命中并回填）。某本书出了新版时，管理员撤下书架上的旧复印件（删除缓 存），而不是拿着新书一页页去改复印件；下一个读者来借时，自然会从书库拿到新版并复印。 回到技术上：书架上的东西永远只是副本，书库才算数；副本可以随时撤掉重建，所以“撤下”比“修 改”简单可靠。这正是下一节 Cache Aside 写操作的核心思想。

### 45.3 Cache Aside 模式 MUST KNOW

**Cache Aside（旁路缓存）** 是 Redis + MySQL 组合中最常用的缓存模式：缓存放在一旁，由应用代码自己 决定什么时候读缓存、什么时候查数据库、什么时候让缓存失效，Redis 本身并不知道数据库的存在。

### 45.3.1 读：先查缓存，未命中再查库并回填

读操作的骨架只有四步：

**Java**

```
public ProductResponse getById(Long id) {
    String key = RedisKeys.productDetail(id);             // minimall:product:15
```

 ` String json = redis.opsForValue().get(key);            `` // ①  `_先查缓存_ `if (json != null) {`

 ` return fromJson(json);                             `` // ②  `_命中：直接返回_ }

 ` ProductResponse product = loadFromDb(id);              `` // ③  `_未命中：查数据库_ `     redis.opsForValue().set(key, toJson(product), TTL);    `` // ④  `_回填，同时设置过期时间_

```
    return product;}
```

这里沿用第 44 章 44.15.4 节的建议：业务代码用 `StringRedisTemplate` ，由 `ObjectMapper` 显式地在 JSON 和 `ProductResponse` 之间转换，目标类型由代码决定，不依赖 JSON 里的类名。第 ④ 步的 TTL 必不可少， 它是所有失效逻辑出 bug 时的最后一道保险。这个骨架还缺少空值缓存、随机 TTL、互斥重建和故障降级，

45.14 节会把它补成生产可用的版本。

### 45.3.2 写：先更新数据库，再删除缓存

写操作同样简单：**先更新数据库，再删除缓存**。这句话包含两个决定，每一个都有反面的写法，而反面写法在 并发下都会产生脏数据：

1. 为什么是**删除**缓存，而不是把新值**更新**进缓存？
2. 为什么是**先**更新数据库、**后**删除缓存，而不是反过来？

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 45.3.3 为什么删除而不是更新缓存

第一个理由是**并发写入的顺序无法保证**。两个管理员几乎同时修改 15 号商品的价格，A 改成 399，B 改成 429。如果写操作是“更新数据库，再把新值 SET 进缓存”，可能出现下面的交错：

写请求 A（改为 399） MySQL Redis 写请求 B（改为 429）

UPDATE price = 399

UPDATE price = 429

SET 缓存为 429

SET 缓存为 399（A 在这之前卡顿了一下）

数据库是 429，缓存是 399，直到 TTL 到期

数据库里最后生效的是 B 的修改，缓存里留下的却是 A 的值。两次更新各自都“正确”，组合起来就错了，

因为“写数据库”和“写缓存”是两个独立的动作，两个请求的这两步可以任意交错。改成删除就没有这个问 题：无论谁先删、谁后删，缓存里都没有值，下一次读取只会从数据库拿到最终结果 429。 第二个理由是**浪费**。一个商品一分钟内被修改了 10 次、只被读了 1 次，更新缓存的写法要构造 10 次 JSON、写 10 次 Redis；删除的写法什么都不用算，等真正有人读时才加载一次。这是一种**懒加载（Lazy** **Loading）**。缓存的值越是由多张表拼出来的（例如商品详情里含分类名、商家名），这个差距越大。 第三个理由是**简单**。缓存里是为读取设计的 DTO，写操作手里却只有请求参数；在写路径里拼出一份和读路 径一致的缓存值，等于把读的逻辑再写一遍。删除只需要知道 key。

删除的代价是：删除之后的第一次读取一定未命中，要查一次数据库。对普通商品这无所谓；对每秒被访问几 千次的热点商品，“删除后的第一次读取”可能是几百个请求同时扑空，这就是 45.8 节的缓存击穿。

### 45.3.4 为什么不先删缓存再更新数据库

直觉上“先把旧缓存删掉，再改数据库”似乎更保险。看看它在并发读取下会发生什么：

写请求（改为 399） Redis MySQL 读请求

DEL minimall:product:15

GET，未命中

SELECT price，读到 459（旧值）

SET 缓存为 459

UPDATE price = 399

缓存 459，数据库 399，脏数据一直留到 TTL 到期

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 写请求删掉缓存之后、更新数据库之前，有一段时间窗口。这段时间里到达的读请求会扑空，去数据库读到旧 值，再把旧值写回缓存。等写请求终于更新了数据库，缓存里已经躺着一份旧数据，之后所有读请求都会命中 它，直到过期。

### 这个窗口等于更新数据库所花的时间：开启事务、执行 UPDATE、可能等待行锁（第 23 章）、提交，通常几 毫秒到几十毫秒；而一次“未命中 + 主键查询 + 回填”只要一两毫秒。热点数据上，这个窗口里几乎一定会 有读请求钻进来，这是大概率事件。

### 反过来，先更新数据库再删缓存时，最坏的情况是：数据库已经更新、缓存还没删的那一小段时间里，读请求

### 命中了旧缓存，读到一次旧值。缓存一被删除，下一次读取就会拿到新值，问题自动消失，不会留下长期的脏 数据。

## 45.3.5 动手验证：用程序复现两种顺序

### 光看时序图不够直观，下面用一个程序把两种顺序真实地跑一遍。程序用 ConcurrentHashMap 模拟 Redis， 数据存在真实的 MySQL 中；用第 16 章的 CountDownLatch 控制读线程和写线程的先后，让上面时序图中的 交错每次都稳定出现。

### 与第 23 章一样，为了不影响 minimall 库，先准备一个练习库：

**本节练习库初始化（在 mysql 客户端中执行）** **SQL**

CREATE DATABASE book\_ch45 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4\_0900\_ai\_ci; USE book\_ch45;

SOURCE D:/minimall/minimall-seed.sql GRANT ALL PRIVILEGES ON book\_ch45.\* TO 'minimall'@'%';

### 程序的核心是“读”的写法和第一个场景（完整代码见配套源码 demo/CacheAsideRaceDemo.java ，共四个场 景）：

**src/test/java/com/example/minimall/demo/CacheAsideRaceDemo.java（节选）** **Java**

static final Map\<Long, BigDecimal\> cache = new ConcurrentHashMap\<\>(); _// 模拟 Redis_

_/\*\* Cache Aside 的读：先查缓存，未命中再查库并回填 \*/_ static BigDecimal read(String who, String step) throws SQLException {

 BigDecimal cached = cache.get(ID); if (cached != null) {

 log(who, step + " 命中缓存 price=" + cached); return cached;

 } BigDecimal price = queryPrice(); _// SELECT price FROM products ..._ cache.put(ID, price);

 log(who, step + " 缓存未命中，查数据库得到 price=" + price + "，回填缓存"); return price;

}

_/\*\* A：写线程先删缓存；在它更新数据库之前，读线程未命中，把旧值写回了缓存 \*/_

| static void | deleteThenUpdate() throws Exception { |
| --- | --- |
| CountDownLatch |  deleted = new CountDownLatch(1); |
| CountDownLatch |  readerDone = new CountDownLatch(1); |

 Thread writer = start("写线程", () -\> { cache.remove(ID);

 log("写线程", "1. 删除缓存"); deleted.countDown();

 readerDone.await(); _// 模拟写线程在这里慢了一拍_ updatePrice(NEW); _// UPDATE products SET price = ..._

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

`         log( `"写线程", ` "3.  `更新数据库`  price=" + NEW); ` `     }); `

 `Thread reader = start(`"读线程"`, () -> {` `         deleted.await(); `

`         read( `"读线程", `"2.");` `         readerDone.countDown(); `

```
    });
    writer.join();
    reader.join();}
```

### 两个 `CountDownLatch` 起到“红绿灯”的作用：读线程必须等写线程删完缓存才出发，写线程必须等读线程回 填完才去更新数据库，于是时序图中那种最坏的交错每次都会发生。用 Maven 运行（ `exec:java` 默认使用主 代码的类路径，演示程序在 test 目录下，所以要加 `-Dexec.classpathScope=test` ）：

**Shell**

```
mvn -q test-compile exec:java -Dexec.classpathScope=test \
    -Dexec.mainClass=com.example.minimall.demo.CacheAsideRaceDemo
```

### 运行结果（前三个场景，作者在 MySQL 8.4 上运行；第四个场景在 45.10 节讨论）：

` ==== A.  `先删缓存，再更新数据库（初始：数据库`  459.00 `，缓存`  459.00 `） \[写线程` ] 1.  `删除缓存

 \[读线程` ] 2.  `缓存未命中，查数据库得到`  price=459.00 `，回填缓存 \[写线程` ] 3.  `更新数据库`  price=399.00 `

结果：数据库`  399.00 `，缓存`  459.00  →  `不一致（脏数据）

` ==== B.  `先更新数据库，再删缓存（`Cache Aside`）（初始：数据库`  459.00 `，缓存`  459.00 `） \[写线程` ] 1.  `更新数据库`  price=399.00 `

 \[读线程` ] 2.  `命中缓存`  price=459.00 ` \[写线程` ] 3.  `删除缓存

 \[读线程` ] 4.  `缓存未命中，查数据库得到`  price=399.00 `，回填缓存 结果：数据库`  399.00 `，缓存`  399.00  →  `一致

` ==== C.  `在事务提交之前删缓存（初始：数据库`  459.00 `，缓存`  459.00 `） \[写线程` ] 1.  `事务中`  UPDATE price=399.00 `（尚未提交）

 \[写线程` ] 2.  `删除缓存 \[读线程` ] 3.  `缓存未命中，查数据库得到`  price=459.00 `，回填缓存

 \[写线程`] 4. COMMIT` 结果：数据库`  399.00 `，缓存`  459.00  →  `不一致（脏数据）

### 场景 A 与 B 正好对应两张时序图：A 留下了长期的脏数据；B 中读线程在第 2 步读到了一次旧值，但第 3 步

### 删除之后，第 4 步就拿到了新值，最终一致。

场景 C 更值得注意：代码顺序看起来是“先更新、后删除”，结果却和 A 一样。UPDATE 还没有提交，第 23 章的 MVCC 保证其他连接看不到未提交的修改，读线程查到的仍是 459。**对其他请求而言，事务提交的那** **一刻才算“更新了数据库”**，在 `@Transactional` 方法里直接删缓存，等价于“先删缓存、后更新数据库”。 正确做法是提交之后再删除，见 45.4.2 节。

## 45.3.6 其他缓存模式简介 SHOULD KNOW

### 除了 Cache Aside，你还会在资料里见到另外两类模式：

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

| **模式** | **做法** | **优点** | **代价** | **典型例子** |
| --- | --- | --- | --- | --- |
| Cache Aside 旁路缓存 | 应用自己读写缓存和数据库 | 简单、可控，缓存挂了还能读库 | 一致性要靠应用自己保证 | Redis + MySQL 的绝大多数场景 |
| Read/Write Through读穿 / 写穿 | 应用只和缓存打交道，缓存组件负责读写数据库 | 应用代码简单 | 需要缓存组件支持加载与回写 | Caffeine 的 `LoadingCache` |
| Write Behind 写回 | 先写缓存，由后台批量、异步地写入数据库 | 写入性能极高 | 缓存宕机会丢数据 | 第 44 章浏览量先记在Redis、定时汇总到 MySQL |

### Redis 不认识你的表结构，无法替你读穿或写穿 MySQL，所以这个组合几乎总是 Cache Aside。Write

### Behind 只适合丢一点也能接受的数据，订单、库存绝对不能这样写。

### 45.4 TTL 设计与缓存失效 MUST KNOW

### 缓存失效（Cache Invalidation） 指让缓存中过时的数据不再被读到，有两种方式：被动失效，等 TTL 到期

### 由 Redis 自动删除（第 44 章 44.11.1 节）；主动失效，数据修改时由代码删除对应的 key。生产系统两者都 要有：主动失效保证“改了马上生效”，TTL 保证“万一漏删了，脏数据也不会永远留着”。

### 45.4.1 按数据特征定 TTL

### TTL 越短，数据越新，但命中率越低；越长，命中率越高，但漏删时脏数据停留得越久。决定 TTL 的是业务 能接受多旧的数据，要和产品经理一起确认。MiniMall 的设定如下：

| **缓存** | **TTL** | **主动失效** | **理由** |
| --- | --- | --- | --- |
| 商品详情`minimall:product:{id}` | 30 分钟 + 随机 0～5分钟 | 修改后删除 | 有主动删除，TTL 只是兜底；随机部分防雪崩（45.9 节） |
| 不存在的商品（空值占位） | 2 分钟 | 新建商品时删除 | 防穿透，但不能太长（45.7 节） |
| 分类列表 | 1 小时 | 分类改名时清空 | 几十条数据，极少修改 |
| 角色权限 | 30 分钟 | 修改角色权限时删除 | 第 42 章的做法 |
| 首页推荐、热销榜结果 | 1～5 分钟 | 不主动删除 | 允许延迟，到期自然刷新 |
| 热点商品（逻辑过期） | 不设 TTL | 后台定时刷新 | 过期时刻写在值里（45.8.3 节） |

### 常见错误 缓存写入时忘了设置过期时间

### 错误写法： `redis.opsForValue().set(key, json);` ，或者在 Spring Cache 中使用 `RedisCacheConfiguration.defaultCacheConfig()` 而没有调用 `entryTtl(...)` ，它的默认值是永不过 期。

### 后果：只要某一次修改漏删了缓存（代码 bug、删除时 Redis 超时），这条脏数据就会永远存在；没有 人访问的冷数据也一直占着内存，最终触发淘汰甚至写入失败（第 44 章 44.11.2 节）。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 正确写法：缓存的写入一律带上过期时间， set(key, json, ttl) 对应一条 SET key value EX 秒数 ； Spring Cache 显式配置 entryTtl 。用 INFO keyspace 对比 keys 与 expires 的数量，二者之差就是 没有过期时间的 key。

## 45.4.2 主动失效：事务提交之后再删除

### 45.3.5 节的场景 C 说明，删除缓存必须发生在事务提交之后。第 39 章 39.9.3 节介绍的 @TransactionalEventListener 正好提供这个时机：在事务中发布事件，监听器等提交成功才执行，回滚则根 本不执行。

### 第一步，定义事件，并在 ProductService.update 中更新数据库之后发布它：

**src/main/java/com/example/minimall/event/ProductChangedEvent.java** **Java**

_/\*\* 商品数据已修改：在事务中发布，事务提交后由监听器删除缓存 \*/_ public record ProductChangedEvent(Long productId) {

}

**src/main/java/com/example/minimall/service/ProductService.java（节选）** **Java**

@Transactional public ProductResponse update(Long id, UpdateProductRequest request) { Product product = productMapper.findById(id) _// 返回 Optional（第 33 章）_ .orElseThrow(() -\> notFound(id));

 product.setPrice(request.price()); _// 其余字段的赋值省略_ productMapper.update(product); _// ① 先更新数据库_ events.publishEvent(new ProductChangedEvent(id)); _// ② 提交后再删缓存_ return ProductResponse.from(product);

}

### 第二步，在监听器中删除缓存：

**src/main/java/com/example/minimall/cache/ProductCacheEvictListener.java（节选）** **Java**

@Component public class ProductCacheEvictListener implements DisposableBean {

 _// ……日志、构造器、关闭调度器的 destroy 方法省略；_ _// secondDeleteDelay 用于 45.10.3 节的延迟双删，默认 0_

 _/\*\*_  _\* 事务提交之后才执行，回滚则不执行（第 39 章 39.9.3 节）；_

 _\* fallbackExecution：在事务之外发布的事件也立即执行，否则会被静默跳过（45.10 节）_  _\*/_

 @TransactionalEventListener(phase = TransactionPhase.AFTER\_COMMIT, fallbackExecution = true)

 public void onProductChanged(ProductChangedEvent event) { evict(event.productId());

 if (!secondDeleteDelay.isZero()) { _// 可选：延迟双删（45.10.3 节）_ delayer.schedule(() -\> evict(event.productId()),

 secondDeleteDelay.toMillis(), TimeUnit.MILLISECONDS); }

 }

 void evict(Long productId) { String key = RedisKeys.productDetail(productId);

 try { redis.delete(key);

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战 `             redis.convertAndSend(RedisKeys.PRODUCT_CHANGED_CHANNEL, productId.toString()); `
 } `catch (DataAccessException ex) {`

 ` //  `_数据库已提交，不能再让请求失败：记录下来，靠_`  TTL  `_兜底或重试（_` 45.10.5  `_节）_ `             log.error("cache evict failed, key={}, error={}", key, ex.getMessage()); `

```
        }    }
}
```

几个设计要点：

- `ProductService` **不直接删除缓存**，只表达“商品变了”。以后增加本地缓存、搜索索引等副本时，多写 一个监听器即可，业务方法不用改。
- **删除失败只记录日志**。此时数据库已经提交，抛出异常也无法回滚。在事务中发布的事件，Spring 会接住 AFTER\_COMMIT 监听器抛出的异常，只记一条 ERROR（第 39 章 39.9.4 节）；但没有事务、靠 `fallbackExecution` 立即执行时，异常会直接抛给调用方，让已经成功的修改看起来失败了。所以监听器 自己捕获异常，并记下是哪个 key 没删掉。补救靠 TTL 与 45.10.5 节的重试。
- `convertAndSend` 通过 Redis 的发布订阅通知其他实例清理本地缓存（45.15 节）。 监听器真的只在提交之后执行吗？配套源码的 `ProductUpdateAfterCommitTest` 用 H2 内存数据库和真实的 `DataSourceTransactionManager` 搭了一个最小容器，Mapper 和 Redis 换成模拟对象，在事务管理器的提 交、回滚方法里各打印一行。运行结果：

```
[tx] UPDATE products SET price = 399.00 WHERE id = 15[tx] COMMIT
[tx] DEL minimall:product:15
```

`DEL` 出现在 `COMMIT` 之后。另一个测试让外层事务在调用 `update` 之后、同一事务中的下一步失败，运行结 果：

```
[tx] UPDATE products SET price = 399.00 WHERE id = 15[tx] next step in the same transaction fails
[tx] ROLLBACK
```

事务回滚了，监听器没有执行：数据库没变，缓存就不该动。

### 45.4.3 批量失效

有时一次修改会影响很多缓存。例如分类“键盘鼠标”改名，如果商品详情里带着分类名，这个分类下的商品 缓存都过时了。常见的处理方式有三种：

1. **精确删除**：从数据库查出受影响的商品 ID，拼出 key 后分批删除，例如每 500 个调用一次 `redis.unlink(keys)` 。 `UNLINK` 在后台线程释放内存（第 44 章 44.4.4 节）。这是最推荐的方式。
2. **按模式扫描删除**：用 `SCAN` 配合 `MATCH` 分批找出 key 再删除，适合运维清理整个命名空间，绝不能用 `KEYS` 。
3. **版本号命名空间**：把版本号放进 key，例如 `minimall:product:v2:15` ，整体失效时把配置中的版本号改为 v3，旧 key 等 TTL 到期自己消失。切换的那一刻所有请求同时未命中，要配合预热，避免雪崩。

**警告** **按前缀批量删除可能误删不是缓存的数据** `SCAN 0 MATCH minimall:product:*` 不仅会匹配商品详情缓存 `minimall:product:15` ，也会匹配第 44 章 的浏览量计数器 `minimall:product:views:15` ，以及本章的预扣库存 `minimall:product:stock:5` 。浏览

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

量只存在于 Redis 中，删掉就永远找不回来了。

所以：缓存 key 要能和“只存在于 Redis 的数据”区分开。Spring Cache 管理的缓存统一使用 `minimall:cache:` 前缀（45.5.4 节）；手写的缓存优先精确删除；必须按模式删除时，先用同样的 `SCAN` 只统计、抽样查看，确认匹配范围后再执行删除。

**最佳实践** **缓存失效的检查清单**

1. 每个缓存都有明确的 TTL，并写在 `RedisKeys` 的注释里；TTL 由业务能接受的延迟决定。
2. 写操作“先更新数据库，再删除缓存”，删除放在事务提交之后（ `@TransactionalEventListener` 或 Spring Cache 的 `transactionAware()` ）。
3. 删除失败不影响主流程，但要有日志和告警，必要时重试。
4. 批量失效优先精确删除，按模式删除要确认前缀只覆盖缓存。
5. 新建数据时，记得删除可能存在的空值占位（45.7.3 节）。

### 45.5 Spring Cache 抽象 MUST KNOW

### 45.5.1 它是什么

每个方法都像 45.3.1 节那样手写“查缓存、查库、回填”，样板代码会很多。**Spring Cache 抽象（Spring** **Cache Abstraction）** 把这套流程变成注解：你声明“结果缓存在哪里、key 是什么”，Spring 在方法调用 前后自动完成读写。

注解只依赖 `Cache` 与 `CacheManager` 两个接口，背后可以是 `ConcurrentHashMap` 、Caffeine 或 Redis，换实 现只需换一个 `CacheManager` Bean。它的工作方式和第 39 章的 `@Transactional` 如出一辙：Spring 为 Bean 创建代理（第 29 章），调用经过代理里的 `CacheInterceptor` ，由它决定是否真的执行你的方法。

| **注解** | **作用** |
| --- | --- |
| `@EnableCaching` | 开启缓存注解的处理，放在配置类上 |
| `@Cacheable` | 先查缓存，命中则**不执行方法**直接返回；未命中执行方法并缓存结果 |
| `@CachePut` | **总是执行**方法，并把返回值写入缓存 |
| `@CacheEvict` | 删除缓存， `allEntries = true` 时清空整个缓存名下的所有条目 |
| `@Caching` | 在一个方法上组合多个上述注解 |
| `@CacheConfig` | 类级别的公共设置，例如统一的 `cacheNames` |

### 45.5.2 第一个例子：缓存分类

分类数据读多写少、几十条、允许短暂不一致，是使用注解的理想对象（第 19 章提到分类数据可以整体缓 存）。引入 `spring-boot-starter-cache` 后， `CategoryService` 写成这样：

`src/main/java/com/example/minimall/service/CategoryService.java`**（省略**`  import  `**与**`  45.5.5  `**节的反例方法）** **Java**

```
@Service
public class CategoryService {
```

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

 private final CategoryMapper categoryMapper;

 public CategoryService(CategoryMapper categoryMapper) { this.categoryMapper = categoryMapper;

 }

 _/\*\* 缓存名 category、key 为 id：Redis 中的 key 是 minimall:cache:category:5 \*/_ @Cacheable(cacheNames = "category", key = "#id")

 public CategoryResponse getById(Long id) { return categoryMapper.findById(id) _// 返回 Optional（第 33 章）_ .map(CategoryResponse::from)

 .orElseThrow(() -\> notFound(id)); _// 抛出异常时不会写缓存；不要返回 null_ }

 _/\*\* 全部分类作为一个缓存项（只有几十条、很少变化），key 是固定字符串 'all' \*/_ @Cacheable(cacheNames = "categoryList", key = "'all'")

 public List\<CategoryResponse\> findAll() { _// 收集成 ArrayList，不要用 stream().toList()：原因见 45.5.4 节的“常见错误”_ return categoryMapper.findAll().stream()

 .map(CategoryResponse::from) .collect(Collectors.toCollection(ArrayList::new));

 }

 _/\*\* 改名：删除这个分类的缓存，同时清空“全部分类”（列表里也有它的名字） \*/_ @Caching(evict = {

 @CacheEvict(cacheNames = "category", key = "#id"), @CacheEvict(cacheNames = "categoryList", allEntries = true)})

 @Transactional public CategoryResponse rename(Long id, String newName) {

 if (categoryMapper.updateName(id, newName) == 0) { throw notFound(id);

 } return categoryMapper.findById(id)

 .map(CategoryResponse::from) .orElseThrow(() -\> notFound(id));

 }

 private static BusinessException notFound(Long id) { return new BusinessException(ErrorCode.CATEGORY\_NOT\_FOUND, "分类不存在：id=" + id); }

}

cacheNames 是缓存的名字，可以理解为命名空间； key 是一个 **SpEL 表达式**（Spring Expression Language）： #id 取名为 id 的参数， #p0 取第一个参数， 'all' 是字符串常量， #root.methodName 是方 法名。 condition 在方法执行前判断要不要走缓存，例如 condition = "#id \> 0" ； unless 在执行后判断要 不要写缓存，可以引用返回值，例如 unless = "#result == null" 。 #id 能取到参数名，是因为 Spring Boot 的父 POM 让编译器带上了 -parameters ；没有使用它的工程要自己配置，或改用 #p0 。 本机没有 Redis，怎样观察注解到底写了什么？配套源码的测试中有一个 InMemoryRedisCacheWriter ，它实 现 RedisCacheManager 底层的 RedisCacheWriter 接口，把发给 Redis 的读写换成内存 Map；key 前缀、 JSON 序列化、TTL 的计算仍是 Spring 的真实代码。连续调用两次 getById(5L) ，运行结果（单独运行这个 测试类；和其他测试在同一个 JVM 中运行时，代理类名末尾的序号可能是 1）：

\[cache\] proxy class : CategoryService$$SpringCGLIB$$0 \[cache\] minimall:cache:category:5 ttl=PT30M value={"@class":"com.example.minimall.dto. CategoryResponse","id":5,"name":"键盘鼠标","parentId":3,"sortOrder":1}

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### （长行按页面宽度折行。）测试同时断言 categoryMapper.findById 只被调用了一次：第二次调用根本没有 进入方法体。注入的 CategoryService 是一个 CGLIB 代理类，缓存逻辑就在代理里。调用 findAll() 的结 果是一个带类型信息的列表，TTL 是单独配置的 1 小时：

\[list\] ttl=PT1H value=\["java.util.ArrayList",\[{"@class": "com.example.minimall.dto.CategoryResponse","id":4,"name":"耳机音响","parentId":1,

"sortOrder":3},{"@class":"com.example.minimall.dto.CategoryResponse","id":5, "name":"键盘鼠标","parentId":3,"sortOrder":1}\]\]

### 先调用 getById(5L) 和 findAll() ，再调用 rename(5L, ...) ，运行结果 \[evict\] keys after rename:

### \[\] ：两个缓存项都被删除了。

## 45.5.3 @CachePut 与 @CacheEvict

### @CachePut 每次都执行方法，并用返回值覆盖缓存。用它在“更新商品后放入新值”，恰恰是 45.3.3 节的

### “更新缓存而不是删除缓存”，并发写入时会留下旧值。所以修改数据优先用 @CacheEvict ， @CachePut 只 用于没有并发写的场景，例如新建记录后放入缓存。

### @CacheEvict 有两个容易忽略的属性： allEntries = true 清空整个缓存名下的条目，需要先找出所有带这

个前缀的 key 再删除，条目很多时是个重操作，而且默认实现找 key 用的是 KEYS （45.5.4 节改为 SCAN ）； beforeInvocation 默认 false ，方法**正常返回之后**才删除，抛出异常时不删除，改成 true 就回到了“先删 缓存再改库”，一般不要这样用。方法上同时有 @CacheEvict 和 @Transactional 时，删除与提交的先后取 决于两个拦截器的顺序，45.5.4 节的 transactionAware() 把事务进行中的 put 与 evict 推迟到提交之后， 解决了这个问题。

## 45.5.4 配置 RedisCacheManager

### 如果没有定义 CacheManager ，Spring Boot 会按 spring.cache.redis.\* 自动配置一个：value 使用 JDK 原 生序列化（第 44 章 44.15.3 节：不可读、record 存不进去），没有设置 spring.cache.redis.time-to-live 时永不过期，key 的格式是 category::5 。所以项目里通常自己定义：

**src/main/java/com/example/minimall/config/CacheConfig.java（省略 import）** **Java**

@Configuration @EnableCaching

public class CacheConfig implements CachingConfigurer {

 _/\*\* 所有缓存共用的默认配置：TTL、不缓存 null、key 前缀、序列化方式 \*/_ public static RedisCacheConfiguration defaults(ObjectMapper objectMapper) {

 var json = GenericJackson2JsonRedisSerializer.builder() .objectMapper(objectMapper.copy()) _// 复制一份再开启类型信息（第 44 章）_ .defaultTyping(true) _// 写入 @class，读回时还原成原来的类型_ .build();

 return RedisCacheConfiguration.defaultCacheConfig() .entryTtl(Duration.ofMinutes(30))

 .disableCachingNullValues() .computePrefixWith(cacheName -\> "minimall:cache:" + cacheName + ":")

 .serializeKeysWith(SerializationPair.fromSerializer(RedisSerializer.string())) .serializeValuesWith(SerializationPair.fromSerializer(json));

 }

 @Bean public RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory,

 ObjectMapper objectMapper) {

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

 RedisCacheConfiguration defaults = defaults(objectMapper); _// 清空缓存（allEntries = true）时用 SCAN 分批找 key；默认策略用的是 KEYS_

 RedisCacheWriter writer = RedisCacheWriter.nonLockingRedisCacheWriter( connectionFactory, BatchStrategies.scan(1000));

 return RedisCacheManager.builder(writer) .cacheDefaults(defaults)

 .withCacheConfiguration("categoryList", defaults.entryTtl(Duration.ofHours(1))) _// 这个缓存单独设 1 小时_ .transactionAware() _// put、evict 推迟到事务提交之后_ .build();

 }

 _/\*\* 读写缓存出错（例如 Redis 宕机）时只记录日志，当作未命中，让业务方法照常执行 \*/_ @Override

 public CacheErrorHandler errorHandler() { return new LoggingCacheErrorHandler();

 } }

### 逐项说明：

- **entryTtl** ：默认过期时间。 RedisCacheConfiguration 是不可变对象， withCacheConfiguration 中的

### entryTtl(...) 返回新对象，不影响 defaults 。

- **disableCachingNullValues()** ：不缓存 null。45.7 节会用自己设计的空值占位来防穿透。
- **computePrefixWith** ：把默认的 category:: 改成符合第 44 章规范的 minimall:cache:category: ，让注 解管理的缓存都落在 minimall:cache: 之下，与手写缓存、计数器分开（45.4.3 节的警告）。
- **序列化**：key 用字符串，value 用带类型信息的 JSON。各方法的返回类型不同， CacheManager 不知道该

### 还原成什么类型，所以注解场景需要 @class ；代价是类改名或移动包后旧缓存读不出来，要换 key 的版 本或清空缓存（第 44 章）。

- **BatchStrategies.scan(1000)** ： builder(connectionFactory) 创建的默认写入器在清空缓存时用 KEYS 查 找 key，正是第 44 章禁止在生产环境使用的命令。作者用模拟连接记录 clear() 发出的命令，运行结 果：默认为 \[KEYS, DEL\] ，换成 SCAN 策略后为 \[SCAN\] 。有没有 DEL 只是模拟对象造成的差别： KEYS 返回的模拟集合不报告“为空”，于是接着发出了 DEL ； SCAN 的模拟游标一个 key 也没有返回，所以没 有 DEL 。在真实的 Redis 上，两种策略都是找到 key 之后才删除，区别在于用 KEYS 一次找出全部 key，还是用 SCAN 分批查找。
- **transactionAware()** ：缓存被包装成 TransactionAwareCacheDecorator ，事务中的写入和删除注册为事 务同步，提交后才执行，回滚则丢弃。
- **errorHandler()** ：默认的处理器把缓存异常直接抛给调用方，Redis 一挂，所有 @Cacheable 接口都报

### 错； LoggingCacheErrorHandler 只记一条 WARN，然后当作未命中执行方法。让底层写入器抛出 RedisConnectionFailureException ，运行结果：

WARN org.springframework.cache.interceptor.LoggingCacheErrorHandler -- Cache 'category' failed to get entry with key '4'

WARN org.springframework.cache.interceptor.LoggingCacheErrorHandler -- Cache 'category' failed to put entry with key '4'

\[down\] result from db: CategoryResponse\[id=4, name=耳机音响, parentId=1, sortOrder=3\]

### （日志行的时间与线程部分已省略，长行已折行。）读缓存失败、写缓存也失败，但方法照常从数据库返回了 结果。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 一旦定义了自己的 RedisCacheManager Bean，Spring Boot 的自动配置就会退让， application.yml 里的 spring.cache.redis.time-to-live 等配置不再生效，这是“改了配置却没反应”的常见原因。

### 常见错误 缓存方法返回 null 或 stream().toList()

### 错误写法一：查不到数据时返回 null ，而缓存配置了 disableCachingNullValues() 。没有自定义错误 处理器时，运行结果：

java.lang.IllegalArgumentException: Cache 'category' does not allow 'null' values; Avoid storing null via '@Cacheable(unless="#result == null")' or configure RedisCache to allow 'null' via RedisCacheConfiguration

### 配置了 LoggingCacheErrorHandler 时，异常被吞掉，只留下一条 failed to put entry with key '99' 的 WARN，同样的请求每次都会查数据库。

### 错误写法二：返回 stream().toList() 的结果。第一次调用写缓存成功，第二次读缓存时，运行结果：

org.springframework.data.redis.serializer.SerializationException: Could not read JSON: Unexpected token (START\_OBJECT), expected VALUE\_STRING: need String, Number of Boolean value that contains type id (for subtype of java.lang.Object)

### 原因藏在写入的 JSON 里。 stream().toList() 返回的是 java.util.ImmutableCollections$ListN ，

GenericJackson2JsonRedisSerializer 不会为 java 包下的 final 类写类型信息，于是写进 Redis 的是 一个裸数组 \[{"@class":...},...\] ；读取时它期望先看到列表本身的类型，结果看到的是一个对象。 ArrayList 不是 final 类，写入的是 \["java.util.ArrayList",\[...\]\] ，读取正常。 List.of(...) 也有 同样的问题。

### 正确写法：查不到时抛出业务异常（异常不会被缓存），或加 unless = "#result == null" ；需要缓存 列表时返回 ArrayList 。写完缓存方法后，至少测一次“写入再读回”。

### 版本说明 Spring Boot 4 中的缓存配置

Spring Boot 4（Spring Data Redis 4.x）中， GenericJackson2JsonRedisSerializer 被标记为将要移 除，基于 Jackson 3 的替代类是 GenericJacksonJsonRedisSerializer ，用它的 builder 写入类型信息 时，需要显式配置允许反序列化的类型白名单（附录 D 实测：白名单缺少 java.math. 时，读取 BigDecimal 会被拒绝）。如果你用 RedisCacheManagerBuilderCustomizer 定制 Spring Boot 自动配置 的缓存管理器，它的包名从 org.springframework.boot.autoconfigure.cache 改为 org.springframework.boot.cache.autoconfigure 。本章代码以 Boot 3.5 为准。

### 45.5.5 原理：代理、CacheInterceptor 与自调用

### 一次 @Cacheable 调用的完整过程：

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

目标对象 调用方 CGLIB 代理 CacheInterceptor RedisCache

CategoryService

getById(5)

|  | 进入缓存拦截器 | 用 SpEL 计算 key = 5get（GET minimall:cache:category:5） | \[命中\] |
| --- | --- | --- | --- |
|  | 返回结果 | 用 SpEL 计算 key = 5get（GET minimall:cache:category:5） | \[命中\] |
|  | 返回结果 | alt 反序列化后的CategoryResponse\[未命中\]调用真正的 getById(5) | \[命中\] |
|  | 返回结果 | 返回值put（SET ...PX 1800000） |  |
|  | 返回结果 |  |  |

既然缓存逻辑在代理里，那么**不经过代理的调用就没有缓存**。这和第 29 章 29.7.1 节、第 39 章 39.8.1 节的 自调用问题完全相同。

**调试训练** **@Cacheable 加上了，数据库却每次都被查询** **现象（Symptom）**：分类列表页调用 `categoryService.getByIds(List.of(5L, 5L, 5L))` ，开启 SQL 日志后发现，每次请求都执行了 3 次 `SELECT ... FROM categories WHERE id = ?` ， `redis-cli` 中也找 不到 `minimall:cache:category:5` 。

**错误信息（Error Message）**：没有异常。测试中复现，运行结果：

```
[self] getByIds x3 -> findById called 3 times, keys=[]
```

**可能原因（Possible Causes）**：1. 没有 `@EnableCaching` ，注解根本没有被处理；2. 同一个类的方法通 过 `this` 调用了 `@Cacheable` 方法；3. 方法是 `private` 、 `final` 或 `static` ，CGLIB 无法拦截；4. 对象 是自己 `new` 出来的，不是 Spring 管理的 Bean；5. 在 `@PostConstruct` 中调用，此时代理还没有生 效。

**排查过程（Investigation）**：按第 29 章 29.7.5 节的排查路线图：1. 打印 `categoryService.getClass()` ，结果是 `CategoryService$$SpringCGLIB$$0` ，说明代理存在，排除原因 1 和 4；2. 查看调用链， `getByIds` 内部是 `ids.stream().map(this::getById)` ，调用发生在目标对象内 部，绕过了代理。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 根本原因（Root Cause）：自调用。外部调用 getByIds 时经过了代理，但 getByIds 本身没有缓存注 解；它内部的 this.getById 是目标对象直接调用自己的方法， CacheInterceptor 根本没有机会执行。 修复（Fix）：把批量查询放到另一个 Bean 中，通过注入的 CategoryService （代理）调用：

**Java**

@Service public class CategoryQueryService {

 private final CategoryService categoryService; _// 注入的是代理_

 public CategoryQueryService(CategoryService categoryService) { this.categoryService = categoryService;

 }

 public List\<CategoryResponse\> getByIds(List\<Long\> ids) { return ids.stream().map(categoryService::getById).toList(); _// 每次都经过代理_ }

}

### 预防（Prevention）：缓存注解只加在被外部调用的 public 方法上；为每个缓存方法写一个“调用两 次，数据库只查一次”的测试（配套源码 CategoryServiceCacheTest ）。

@Cacheable 的 sync = true 常被介绍为“防击穿”手段：同一个 key 并发未命中时只让一个线程执行方 法。但它只是把加载交给 Cache.get(key, valueLoader) ，是否同步取决于缓存实现。作者用模拟的 Redis 连 接（GET 永远返回空）在 Spring Data Redis 3.5.13 上实测。模拟连接不保存写入的值，即使加载被串行 化，方法也会执行 10 次，所以测试还统计了“同一时刻有几个线程在方法里”，运行结果（长行已折行）：

\[sync\] @Cacheable(sync = true), 10 threads -\> method called 10 times, at most 10 at the same time

### 10 个线程同时进入了方法。默认的 RedisCacheManager 使用不加锁的 RedisCacheWriter ，

### RedisCache.get(key, valueLoader) 把“查询、加载、写回”整个交给它，中间没有任何锁（作者查看了

### 3.5.13 的字节码），所以 sync = true 并没有让 10 个并发请求只执行一次方法。改用

### RedisCacheWriter.lockingRedisCacheWriter(...) 会在 Redis 中用一个名为 缓存名~lock 的 key 加锁，但 这把锁锁住的是整个缓存名下的所有写入，热点场景下代价很大。所以热点 key 的防击穿，本章用 45.8 节手 写的互斥重建；Caffeine 等本地缓存则天然保证同一个 key 只加载一次（45.15 节实测）。

### 调试训练 读缓存时报 ClassCastException

### 现象（Symptom）：商品摘要功能上线后，只要某个商品的详情先被访问过，它的摘要接口就报 500；反过来先访问摘要，详情接口又会报错。另一个项目的分类接口在缓存序列化器“优化”之后， 每个分类的第二次访问都报 500。

### 错误信息（Error Message）：两个运行结果（测试中复现，测试类的包名用 ... 省略）：

java.lang.ClassCastException: class ...ProductDetail cannot be cast to class ...ProductSummary (...ProductDetail and ...ProductSummary are in unnamed module of loader 'app')

java.lang.ClassCastException: class java.util.LinkedHashMap cannot be cast to class com.example.minimall.dto.CategoryResponse (java.util.LinkedHashMap is in module java.base of loader 'bootstrap'; ... in unnamed module of loader 'app')

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**可能原因（Possible Causes）**：1. 两个返回类型不同的方法使用了相同的缓存名和 key；2. value 序 列化器不写类型信息，读回来只能是 `LinkedHashMap` ；3. 类结构变化后读到了旧格式的缓存。 **排查过程（Investigation）**：先读异常信息里的“谁不能转成谁”。第一条是两个业务类之间转换，说 明缓存里放的是另一个方法的结果：全局搜索 `cacheNames = "product"` ，找到 `detail(Long id)` 和 `summary(Long id)` 两个方法都写了 `key = "#id"` ，Redis 中只有一个 key

`minimall:cache:product:15` 。第二条是 `LinkedHashMap` ，说明 JSON 被还原成了通用的 Map：查看缓 存值，是没有 `@class` 的普通 JSON，序列化器被换成了 `new Jackson2JsonRedisSerializer<>` `(objectMapper, Object.class)` 。

**根本原因（Root Cause）**：第一种是 **key 冲突**。默认的 key 只由参数决定，不包含方法名， `detail(15)` 和 `summary(15)` 算出同一个 key，谁先写入，另一个方法就会读到不属于自己的类型。第 二种是**缺少类型信息**，与第 44 章 44.15.4 节的调试训练同理。

**修复（Fix）**：每个方法使用自己的缓存名：

**Java**

```
@Cacheable(cacheNames = "productDetail", key = "#id")public ProductDetail detail(Long id) { /* ... */ }
@Cacheable(cacheNames = "productSummary", key = "#id")public ProductSummary summary(Long id) { /* ... */ }
```

序列化器恢复为 45.5.4 节带类型信息的配置，并清理已经写入的错误数据（ `minimall:cache:` 前缀让清 理范围很明确）。

**预防（Prevention）**：一个缓存名只存一种类型；缓存名在类上用 `@CacheConfig` 统一声明；为每个缓 存方法写“写入再读回”的测试。

### 45.6 手写 Cache Aside 与 @Cacheable 的取舍 MUST KNOW

同样是缓存，什么时候用注解，什么时候像 45.3.1 节那样用 `StringRedisTemplate` 手写？对比如下：

| **维度** | **手写 Cache Aside** | `@Cacheable` |
| --- | --- | --- |
| 代码量 | 多，每个方法几十行 | 一个注解 |
| 空值缓存 | 自定义占位值和单独的短 TTL | 要么全局允许 null，要么禁止 |
| 随机 TTL | 随意计算 | 要用 `entryTtl(TtlFunction)` 自定义 |
| 互斥重建防击穿 | 可以精确控制 | `sync = true` 对默认 `RedisCacheManager` 无效 |
| Redis 故障降级 | 自己捕获异常、限流查库 | 错误处理器统一当作未命中 |
| 提交后删除 | 事件监听器 | `transactionAware()` |
| 可观察性 | 命中、未命中、重建耗时都能打点 | 需要开启统计并接入监控 |
| 序列化 | 显式转换，目标类型由代码决定 | 通常是带 `@class` 的 JSON |

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**开发者思维** **先用注解，遇到边界再手写**

注解的价值在于“简单的事情简单做”。分类、字典、配置、权限这类读多写少、对延迟不敏感的数

据，加一行 `@Cacheable` 就够了。商品详情这类**热点、核心、需要精细控制**的数据，需要空值占位、随 机 TTL、互斥重建、故障降级，注解表达不了，就应该手写，并把逻辑集中在一个类里。 两种方式可以并存，但**同一类数据只用一种方式**：注解写的 JSON 带 `@class` ，手写的不带，让它们读 写同一个 key 必然互相读不懂。这也是注解缓存统一使用 `minimall:cache:` 前缀的另一个原因。

### 45.7 缓存穿透 Cache Penetration MUST KNOW

缓存帮我们挡住了大部分请求，但有三类情况会让请求成群结队地越过缓存、直接压到数据库上，它们就是面

试中常说的缓存穿透、缓存击穿与缓存雪崩。先用一个类比把三者区分开。

**通俗理解** **商场问询台前的三种麻烦**

商场门口有个问询台（Redis），桌上摆着热门商品的价目牌，问询员答不上来时才去仓库（MySQL） 查。

- **穿透**：有人每隔一秒就来问一次“你们卖火箭吗”。仓库里根本没有火箭，桌上永远不会有这块价目 牌，于是每一次都得跑一趟仓库。
- **击穿**：最畅销的那款手机的价目牌刚好到期被撤下，门口排队的几百人同时问这款手机，问询员们一 起冲进了仓库。
- **雪崩**：桌上所有的价目牌在同一时刻全部到期（或者问询台干脆关门了），所有顾客都直接涌向仓 库。

回到技术上：三者的区别在于**数据存不存在**、**涉及一个还是大量 key**、**是什么让缓存失去了作用**，对策

也因此各不相同。

### 45.7.1 什么是缓存穿透

**缓存穿透（Cache Penetration）** 指查询的数据在数据库中根本不存在，缓存无从回填，同样的请求每次都 穿过缓存去查数据库。偶尔查一次无所谓，麻烦在于它可以被大量制造：

**攻击脚本**

每秒上万次请求随机的、不存在的商品 ID

GET /api/products/98765431

**Redis**

永远未命中：数据库里也没有，无从回填

每一次都穿过缓存

**MySQL**

承担全部查询，连接池与 CPU 被打满

除了恶意攻击，代码 bug 也会造成穿透，例如前端在 ID 未初始化时请求了 `/api/products/0` 。对付穿透有 三道防线，由近及远。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 45.7.2 第一道防线：参数校验

最便宜的防御是根本不让非法请求进入业务逻辑。商品 ID 是正整数，Controller 上一个 `@Positive` （第 34 章）就能挡住 0 和负数：

**Java**

```
@GetMapping("/{id}")
public ProductResponse getById(@PathVariable @Positive Long id) {
```

 ` return localProductCache.get(id);        ``// Caffeine → Redis → MySQL`_（_` 45.15  `_节）_ }

配套源码的 `ProductControllerTest` 断言：请求 `/api/products/0` 返回 400 `VALIDATION_FAILED` ，并且缓存 层一次都没有被调用。格式固定的标识（例如 23 位数字的订单号）也应当先校验格式。参数校验挡不住“格 式正确但不存在”的 ID，这需要下面两道防线，并配合 45.12 节按 IP 限流。

### 45.7.3 第二道防线：缓存空值

数据库查不到时，也往缓存里写一个值，表示“这个商品不存在”。下一次同样的请求命中这个**空值占位**，直 接返回 404，不再查库。 `ProductService` 中相关的两段代码：

**Java**

`static` `final` `String NULL_VALUE = ""`; ` //  `_空值占位：商品不存在_ `static` `final` ` Duration NULL_TTL = Duration.ofMinutes(2);        `` //  `_空值只缓存_`  2  `_分钟_

` //  `_查库后：不存在也缓存，只是_`  TTL  `_短得多（_` findById  `_返回_`  Optional `_，第_`  33  `_章）_ `Optional<Product> found = productMapper.findById(id);`

```
if (found.isEmpty()) {
    writeQuietly(key, NULL_VALUE, NULL_TTL);                  // SET key "" EX 120
    throw notFound(id);}
```

` //  `_读缓存时：命中空值，直接_`  404 ` `if (NULL_VALUE.equals(cached)) {`

```
    throw notFound(id);}
```

合法的商品 JSON 不可能是空串，所以空串可以做占位； `StringRedisTemplate` 对空串返回 `""` 、对不存在的 key 返回 `null` ，“记着不存在”与“什么都没有”就区分开了。第 42 章 42.11 节把“没有权限”缓存成空 字符串，是同一个思路。Mockito 测试验证了两个分支：数据库查不到（ `findById` 返回空的 `Optional` ）时 执行了 `set("minimall:product:15", "", Duration.ofMinutes(2))` ；缓存中已是 `""` 时直接抛出 `PRODUCT_NOT_FOUND` ， `ProductMapper` 一次都没被调用。

**常见错误** **空值缓存得太久，或者新建商品时忘了删除** **错误写法**：空值占位和正常数据使用同样的 30 分钟 TTL；商家新建商品时只写数据库。 **后果**：有人在商品上架前访问过它的 ID（例如运营提前分享了链接），上架后 30 分钟内所有人看到的 都是 404；攻击者用海量随机 ID 请求时，每个 ID 都留下一个占位 key，TTL 越长越占内存。 **正确写法**：空值的 TTL 远短于正常数据（本章为 2 分钟）；新建商品的事务提交后同样发布 `ProductChangedEvent` ，删除可能存在的占位；大规模随机 ID 攻击要配合限流与布隆过滤器。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 45.7.4 第三道防线：布隆过滤器

空值缓存要求同一个 ID 至少查过一次数据库；攻击者每次都换一个没出现过的 ID，它就无能为力了。这时需 要一个足够省内存、能回答“这个 ID 有没有可能存在”的结构。

**布隆过滤器（Bloom Filter）** 是一个长度为 m 的位数组加上 k 个哈希函数。加入元素时，把 k 个哈希值对 应的位都置为 1；查询时只要有一位是 0，元素**一定不存在**；全是 1，只能说它**可能存在**，因为这些位可能是 被别的元素凑巧置成 1 的。

位数组（`m = 16`） 下标`  0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 ` 加入`  ID 15 `：` 3  `个哈希值为`  3 `、`7`、` 12   →  `把第`  3 `、`7`、` 12  `位置为`  1 `

加入`  ID 6  `：` 3  `个哈希值为`  1 `、`7`、` 14   →  `把第`  1 `、`7`、` 14  `位置为`  1 ` 查询`  ID 99 `：` 3  `个哈希值为`  3 `、`9`、` 14   →  `第`  9  `位是`  0 `：一定不存在，直接返回`  404 `

查询`  ID 42 `：` 3  `个哈希值为`  1 `、`3`、` 12   →  `三位都是`  1 `：“可能存在”，其实是误判

由此得出三个特点：**不会漏判**，存在的元素一定被判为“可能存在”；**会误判**，少量不存在的元素也被判为 “可能存在”，它们继续走空值缓存和数据库，危害只是多查一次；**不能删除**，一个位可能被多个元素共用， 清零会让别的元素被误判为不存在，只能定期重建。

**深入原理** **位数组要多大、哈希函数要几个 ADVANCED** 设预计加入 n 个元素、能接受的误判率为 p，那么位数组长度和哈希函数个数的最优取值是：

```
m = -n × ln(p) / (ln 2)²        k = (m / n) × ln 2
```

n = 10 万、p = 1% 时，m 约为 95.9 万位（约 117 KB），k 约为 7。作者按这两个公式写了一个最小 的布隆过滤器（配套源码 `demo/BloomFilterDemo.java` ），核心只有两个方法：

**Java**

```
void add(long id) {
    for (int i = 0; i < k; i++) {
```

`         bits.set(index(id, i));               `` //  `_把_`  k  `_个位置都置为_`  1 ` }

```
}
boolean mightContain(long id) {
    for (int i = 0; i < k; i++) {
        if (!bits.get(index(id, i))) {
```

 `return` `false`; ` //  `_有一位是_`  0 `_：一定不存在_ }

```
    }
```

|  | `return` | `true` | ;  | ` // k  ` | _位全是_`  1 ` | _：可能存在_ |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| } | } | } | } | } | } | } | } |
|  | `index(id, i)` |  用“双重哈希”从两个基础哈希值组合出 k 个位置： |  |  |  |  | `(h1 + i × h2) mod m` ，省去了实现 |

k 个独立哈希函数的麻烦。加入 ID 1～100000，再用 100001～200000 这 10 万个不存在的 ID 去查 询，运行结果：

位数组`  m = 958506  `位（约`  117 KB `），哈希函数`  k = 7 ` 存在的`  100000  `个`  ID  `中，被判为“不存在”的：`0`

不存在的`  100000  `个`  ID  `中，被误判为“可能存在”的：`987`（`0.99%`）

实测误判率与设定的 1% 吻合，没有任何漏判。同样 10 万个 `Long` 放进 `HashSet` ，要付出对象头、包 装对象和哈希表节点的开销（第 9 章），内存是它的几十倍。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

在 MiniMall 中使用时：启动或定时任务把全部商品 ID 加入过滤器，新建商品时加入新 ID， `getById` 查缓存 之前先问 `mightContain(id)` ，“一定不存在”就直接 404。多个实例要共享同一个过滤器，通常把位数组放 在 Redis 中，例如 Redisson 的 `RBloomFilter` （Redisson 见 45.11.5 节）：

**Java**

`RBloomFilter<Long> filter = redisson.getBloomFilter("minimall:bloom:product-ids");` `filter.tryInit(1_000_000`, ` 0.01);        `` //  `_预计_`  100  `_万个元素、误判率_`  1% `_；已初始化则跳过_ `filter.add(15L);`

` boolean mightExist = filter.contains(99L);     ``// false`_：一定不存在_

**版本说明** **Redis 内置的布隆过滤器** Redisson 的 `RBloomFilter` 在客户端计算哈希，用 Redis 的 Bitmap 存放位数组，适用于任何版本的 Redis。Redis 8 起，布隆过滤器成为内置的数据结构，可以直接使用 `BF.RESERVE` 、 `BF.ADD` 、 `BF.EXISTS` 等命令；在 Redis 7.4 上要使用这些命令，需要加载 RedisBloom 模块（例如使用 Redis Stack 镜像）。

三道防线的对比：

| **方案** | **能挡住什么** | **代价** | **适合** |
| --- | --- | --- | --- |
| 参数校验 | 格式非法的请求 | 几乎为零 | 所有接口都应该做 |
| 缓存空值 | 重复查询同一个不存在的 ID | 占位 key 占内存；新建数据时要删除 | 大多数业务的主力方案 |
| 布隆过滤器 | 从未见过的随机 ID | 误判、不能删除、需要与数据库同步 | key 空间巨大且确实遭到攻击时 |

**开发者思维** **MiniMall 需要布隆过滤器吗？** MiniMall 的商品 ID 是自增的，总量在十万级，参数校验、空值缓存加上按 IP 限流（45.12 节）已经能 挡住绝大多数穿透。布隆过滤器又是一份要和数据库保持同步的数据：新建时要加入，删除时无法移 除，要定期重建且不能漏掉新商品。

所以它是“按需启用”的方案：监控显示存在大规模随机 ID 攻击、空值占位已占用可观内存时再上。还 要先评估更简单的替代：ID 连续自增时，判断 ` id <=  `当前最大`  ID ` 也能挡住大部分随机 ID。不要因为 面试常考就默认引入。

### 45.8 缓存击穿 Cache Breakdown MUST KNOW

### 45.8.1 什么是缓存击穿

**缓存击穿（Cache Breakdown）** 指一个**热点 key** 在过期或被删除的瞬间，大量并发请求同时未命中，同时 去数据库查询同一行数据。与穿透不同，数据真实存在；与雪崩不同，只涉及一个 key，但访问量极大。秒杀 商品的详情每秒被访问几千次，缓存一过期，随后几十毫秒内的几百个请求都会扑空。 配套源码的 `ProductServiceConcurrencyTest` 用内存 Map 模拟 Redis，Mapper 每次查询耗时 200 毫秒， 100 个线程在起跑线上就位后同时请求同一个已过期的商品。用 45.3.1 节没有任何保护的写法，运行结果：

```
[breakdown] naive cache aside : 100 concurrent misses -> 100 db queries
```

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 100 个请求，100 次数据库查询，缓存在最需要它的时刻完全失效了。

## 45.8.2 方案一：互斥锁重建

### 思路是：同一个 key 同一时刻只允许一个请求去数据库重建缓存，其余请求稍等片刻再读缓存。

### 请求 1 请求 2～100 Redis MySQL

### GET 未命中

|  | GET 未命中 |  |
| --- | --- | --- |
|  | SET 重建锁 NX，成功 |  |
|  | SET 重建锁 NX，失败 |  |
|  | 再 GET 一次（双重检查），仍未命中 |  |
|  | SELECT（只有这一次） |  |
|  | SET 商品 JSON EX 1800 |  |
|  | 释放锁（Lua 比较并删除） |  |
|  | 等待 50 毫秒 GET 命中 |  |

### ProductService 中的实现（锁由 45.11 节的 RedisLock 提供， tryLock 不等待，成功时返回本次加锁的令 牌）：

**src/main/java/com/example/minimall/service/ProductService.java（节选）** **Java**

_/\*\* 同一个商品同一时刻只有一个请求查库回填，其余请求稍等后再读缓存（防击穿） \*/_ private ProductResponse rebuildWithMutex(Long id, String key) {

 String lockKey = RedisKeys.productRebuildLock(id); _// minimall:lock:product:15_ for (int round = 0; round \< MAX\_WAIT\_ROUNDS; round++) {

 String token = redisLock.tryLock(lockKey, LOCK\_TTL); if (token != null) { _// 抢到锁：由我重建_ try {

 String cached = redis.opsForValue().get(key); _// 双重检查_ if (cached != null) {

 return fromCache(id, key, cached); }

 return loadAndCache(id, key); } finally {

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

 redisLock.unlock(lockKey, token); }

 } sleep(WAIT\_MILLIS); _// 没抢到：等一会儿_ String cached = redis.opsForValue().get(key);

 if (cached != null) { return fromCache(id, key, cached);

 } }

 log.warn("cache rebuild wait timeout, productId={}", id); return loadFromDbLimited(id); _// 等太久：限流查库_ }

### 几个关键决定：

- **锁的粒度是一个商品**，重建 15 号商品不会挡住 16 号商品。
- **抢到锁后再查一次缓存**。“第一次未命中”与“抢到锁”之间，别的请求可能已经完成了重建，这叫双重 检查（Double Check），与第 56 章的双重检查单例同一个思路。
- **等待有上限**。最多 20 轮、每轮 50 毫秒，约 1 秒。重建者崩溃时锁要 10 秒才过期，其他请求不能陪着 等，超时后改为直接查库，并用信号量限制并发（45.13 节）。
- **锁的过期时间要远大于一次重建的耗时**，否则重建未完成锁就过期，又放进第二个重建者。
- **释放锁放在 finally 中**，且只释放自己的锁（45.11 节）。

### 同样 100 个并发请求，换成 ProductService 之后，运行结果：

\[breakdown\] ProductService : 100 concurrent misses -\> 1 db query, 100 responses

### 数据库只被查询了一次，100 个请求全部拿到了正确结果，代价是其余 99 个请求要等重建完成（这里约 200 毫秒，查询越快等得越短）。

## 45.8.3 方案二：逻辑过期

### 有些场景连这一点等待都不想付出，宁可返回稍旧的数据，这时可以用逻辑过期（Logical Expiration）： key 不设置 TTL，过期时刻写在 value 里。读取时发现“逻辑上过期了”，由一个请求在后台异步重建，所有 请求（包括它自己）都立即返回旧数据。

**src/main/java/com/example/minimall/cache/HotProductCache.java（节选）** **Java**

_/\*\* 缓存的值 = 数据 + 逻辑过期时刻 \*/_ record Entry(ProductResponse data, Instant expireAt) {

}

_/\*\* 返回空表示它不是预热过的热点商品，调用方应走普通的缓存流程 \*/_ public Optional\<ProductResponse\> get(Long id) {

 String json = redis.opsForValue().get(RedisKeys.hotProduct(id)); if (json == null) {

 return Optional.empty(); }

 Entry entry = read(json); if (clock.instant().isBefore(entry.expireAt())) {

 return Optional.of(entry.data()); _// 逻辑上未过期：直接返回_ }

 String lockKey = RedisKeys.hotProductLock(id); String token = redisLock.tryLock(lockKey, LOCK\_TTL);

 if (token != null) { _// 只有一个请求负责重建_

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战 `try` {

```
            rebuildExecutor.execute(() -> {                try {
```

`                     refresh(id);                           `` //  `_查库，写入新的逻辑过期时刻_ } `finally` {

```
                    redisLock.unlock(lockKey, token);                }
```

`             }); ` } ` catch (RejectedExecutionException ex) {          `` //  `_线程池满：这次不重建了_

```
            redisLock.unlock(lockKey, token);        }
```

 } ` return Optional.of(entry.data());                      `` //  `_不等待，先返回旧数据_

```
}
```

`rebuildExecutor` 是线程数和队列都有上限的线程池（第 16 章 16.11 节），满了就放弃这一次重建，绝不能 为重建缓存无限制地创建线程。Mockito 测试中把线程池换成“先收集任务、由测试决定何时执行”的 `Executor` ，验证了：逻辑过期后 `get` 立刻返回旧值，此时还没有查库；执行收集到的任务后，Redis 中写入 了新值，其中 `"expireAt":"2026-03-15T02:10:00Z"` 正好是固定时钟加 10 分钟；没抢到锁的请求同样返回旧 值，不会提交任务。

逻辑过期的前提是**数据必须事先放进缓存**，否则无从“返回旧值”，所以热点商品要提前预热，并由定时任务 定期刷新（45.11.5 节的 `HotProductRefreshJob` ）。也因为 key 不过期，它只适用于数量有限、事先知道的 热点数据。

### 45.8.4 方案三：热点数据不过期

已知的少量热点数据（首页 Banner、秒杀商品）可以干脆不设过期时间，修改时主动更新或删除，再由定时 任务兜底刷新。逻辑过期可以看作它的改进版：value 中带着过期时刻，读取方能判断数据是否陈旧。

| **方案** | **一致性** | **请求是否等待** | **实现复杂度** | **适合** |
| --- | --- | --- | --- | --- |
| 互斥锁重建 | 较好，重建后即是最新值 | 未抢到锁的请求等待重建完成 | 中 | 绝大多数热点数据 |
| 逻辑过期 | 过期后的一小段时间返回旧值 | 不等待 | 较高，需要预热和后台线程 | 宁可旧、不能慢的极热数据 |
| 热点不过期 | 依赖主动更新，漏更新就一直旧 | 不等待 | 低 | 数量很少、修改很少的数据 |

**开发者思维** **一致性与可用性，你选哪一个？** 互斥锁与逻辑过期的差别，本质上是“宁可让用户等一等，也要给最新数据”与“宁可给稍旧的数据， 也不能让用户等”的取舍。价格在下单时还会以数据库为准，详情页晚几秒显示新价格通常比卡顿更容 易接受，所以秒杀商品详情适合逻辑过期；“我的订单状态”这类刚操作完就要看到结果的数据，宁可 多查一次数据库。

还有第三个维度：**实例数**。每个实例再加一层本地缓存（45.15 节），同一个 key 在每个实例内最多一 个请求去加载，打到下游的并发就被压到了“实例个数”这一级。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 45.9 缓存雪崩 Cache Avalanche MUST KNOW

### 45.9.1 什么是缓存雪崩

**缓存雪崩（Cache Avalanche）** 指**大量** key 同时失效或 Redis 整体不可用，请求像雪崩一样压向数据库： 数据库变慢，应用线程被慢查询占满，上游超时重试，故障层层蔓延。两种典型成因：

1. **大量 key 同时过期**。预热任务在 8:00 把 1 万件商品写入缓存，TTL 都是 30 分钟，8:30 它们同时过期。
2. **Redis 宕机或重启**。缓存整体消失；没有持久化的 Redis 重启后是空的（第 44 章 44.12 节），要一段时

间才能重新填满。

### 45.9.2 应对：错开、分层、保底

|  | **一、随机 TTL，把过期时间错开。** |  |  在基础 TTL 上加一个随机值，同一批写入的 key 就会在一段时间内陆续过 |
| --- | --- | --- | --- |
|  | 期，而不是同时过期。 |  | `ProductService` 中的实现： |
|  |  |  | **Java** |
| `static` | `Duration` | `randomTtl` | `() {` |

 ` long jitter = ThreadLocalRandom.current().nextLong(TTL_JITTER_SECONDS);   ``// 0`_～_` 299  `_秒_ ` return PRODUCT_TTL.plusSeconds(jitter);                                   `` // 30  `_分钟起_ }

测试中调用 1000 次，结果都在 30 分钟到 34 分 59 秒之间，运行结果 `[ttl] 1000 samples, distinct`

`values = 290` （随机结果，每次运行略有不同）：过期时刻被分散到约 290 个不同的秒数上。 `ThreadLocalRandom` 在多线程下没有竞争（第 16 章）。Spring Cache 可以用 `entryTtl` 接受函数的重载版 本做同样的事：

**Java**

```
RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()        .entryTtl((key, value) -> Duration.ofMinutes(30)
                .plusSeconds(ThreadLocalRandom.current().nextLong(300)));
```

**二、多级缓存。** 每个实例内再放一层本地缓存（45.15 节），Redis 短暂不可用时热点数据仍能从本地返回。

**三、Redis 高可用。** 哨兵或集群（第 44 章 44.13 节）让单节点故障时自动切换，持久化让重启后的 Redis

不是空的。高可用解决“Redis 挂了”，解决不了“key 同时过期”，两者要一起做。

**四、限流与降级，给数据库留一条命。** 打到数据库的请求不能超过它的承受能力，超出的部分快速失败 （503），而不是排队等待。 `ProductService` 用信号量限制每个实例直接查库的并发数（45.13 节）。 **五、预热。** 大促、秒杀开始前把热点数据写入缓存，并配合随机 TTL，不要等流量高峰到来才从零填充。 三个问题放在一起对比：

| **问题** | **触发条件** | **数据库里有没有** | **涉及的 key** | **主要对策** |
| --- | --- | --- | --- | --- |
| 穿透 | 查询不存在的数据 | 没有 | 大量随机key | 参数校验、空值缓存、布隆过滤器 |
| 击穿 | 热点 key 过期或被删除 | 有 | 一个热点key | 互斥重建、逻辑过期、热点不过期 |

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

| **问题** | **触发条件** | **数据库里有没有** | **涉及的 key** | **主要对策** |
| --- | --- | --- | --- | --- |
| 雪崩 | 大量 key 同时过期或 Redis 宕机 | 有 | 大量 key | 随机 TTL、多级缓存、高可用、限流降级、预热 |

**最佳实践** **缓存防护的默认配置**

1. 所有缓存都设置 TTL，并加上随机偏移；空值占位使用单独的短 TTL。
2. 入口参数一律校验，公开接口按 IP 或用户限流。
3. 已知的热点数据提前预热，并选择互斥重建或逻辑过期之一保护起来。
4. Redis 操作设置几百毫秒的超时；Redis 不可用时降级查库，查库的并发必须受限。
5. 监控命中率、Redis 延迟与数据库 QPS，命中率骤降或数据库 QPS 骤升时告警（第 54 章）。

### 45.10 缓存与数据库的一致性 MUST KNOW

### 45.10.1 为什么天然存在不一致的窗口

MySQL 和 Redis 是两个独立的系统，没有一个事务能同时覆盖它们。写操作总要分成“改数据库”和“处理 缓存”两步，两步之间就存在一个窗口。第 39 章 39.12 节的分布式事务理论上能把两者绑在一起，但为缓存 付出这样的代价不值得：缓存本来就是为了快。

所以目标不是“永远一致”，而是**让不一致的窗口尽量短、并且一定会结束**，这叫**最终一致性（Eventual**

**Consistency）**：不再有新的写入时，经过有限的时间，所有读取都会得到最新值。“一定会结束”靠两样东 西：写后删除缓存，以及兜底的 TTL。

### 45.10.2 Cache Aside 下仍然存在的不一致

“先更新数据库，再删除缓存”已经是最好的顺序，但它仍有三种不一致的可能。

**情况一：读请求的回填落在删除之后。** 缓存恰好过期，读请求查到旧值后被耽搁了（Full GC、网络抖动）， 这期间写请求完成了更新与删除，读请求最后把旧值写回缓存：

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

读请求 Redis MySQL 写请求（改为 399）

GET，未命中（缓存刚好过期）

| SELECT price，读到 459 |  | UPDATE price = 399 并提交 |
| --- | --- | --- |
| 读请求被耽搁 SET 缓存为 459 |  | UPDATE price = 399 并提交 |
| 读请求被耽搁 SET 缓存为 459 |  | DEL（缓存本来就是空的） |
| 读请求被耽搁 SET 缓存为 459 | 缓存 459，数据库 399 |  |
|  | 缓存 459，数据库 399 |  |

它要求读请求“查库 + 回填”这一段，比写请求“更新 + 提交 + 删除”整段还慢。写通常比读慢得多，所以 概率很低，但不是零。45.3.5 节演示程序的第四个场景用 `CountDownLatch` 制造了这种交错，运行结果见下一 节。

**情况二：删除失败。** 事务已经提交，删除缓存时 Redis 恰好超时或网络中断，旧缓存一直留到 TTL 到期。 **情况三：主从延迟。** 读写分离的架构中（第 60 章），读请求查的是 MySQL 从库。写请求在主库更新并删除 缓存后，从库可能还没有同步这次修改，读请求从从库读到旧值并回填缓存。

### 45.10.3 延迟双删

**延迟双删（Delayed Double Delete）** 针对的是情况一和情况三：写请求删除缓存之后，过一段时间**再删除** **一次**，把这段时间内被回填的旧值清掉。演示程序的第四个场景，运行结果：

` ==== D. Cache Aside  `的小概率窗口 + 延迟双删（初始：数据库`  459.00 `，缓存 空） \[读线程` ] 1.  `缓存未命中，查数据库得到`  price=459.00 `

 \[写线程` ] 2.  `更新数据库`  price=399.00 ` \[写线程` ] 3.  `删除缓存（此时缓存本来就是空的）

 \[读线程` ] 4.  `回填缓存`  price=459.00 `（已经是旧值） \[写线程` ] 5.  `延迟`  500  `毫秒后第二次删除缓存

 \[读线程` ] 6.  `缓存未命中，查数据库得到`  price=399.00 `，回填缓存 结果：数据库`  399.00 `，缓存`  399.00  →  `一致

第 4 步之后，缓存与数据库已经不一致了；如果没有第 5 步，这条脏数据会一直留到 TTL 到期。第 5 步的第 二次删除把它清掉，第 6 步的读取拿到了新值。

`ProductCacheEvictListener` 内置了这个能力：配置 `minimall.cache.second-delete-delay: 500ms` 后，由一 个单线程调度器在 500 毫秒后执行第二次删除。第二次删除必须**异步调度**，绝不能在请求线程里 `Thread.sleep(500)` 。 `ProductCacheEvictListenerTest` 验证了延迟为 200 毫秒时，1 秒内 `delete` 被调用了 两次。

延迟双删并不完美：延迟是经验值，要比“一次查库加回填”长，读写分离时还要比主从延迟长；它只缩小窗 口，不能消除窗口，也解决不了删除失败。所以它是按需开启的补充手段，本章默认关闭。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 45.10.4 订阅 binlog 异步删除 ADVANCED

前面的方案都需要业务代码在写完数据库之后“记得”处理缓存。漏掉一处（例如 DBA 手工执行的修复 SQL、另一个服务直接改了表），缓存就不会更新。更彻底的做法是让数据库自己“告诉”我们什么变了：

**业务代码**

只更新 MySQL，不再关心缓存

**MySQL**

提交后把行的变更写入 binlog（ROW 格式）

伪装成从库，拉取 binlog

**Canal**

解析出“products 表 id=15 被修改”

投递变更事件

**消息队列**

持久保存事件，消费失败可以重试

**缓存清理服务**

DEL minimall:product:15，失败则重试直到成功

**binlog** 是 MySQL 记录所有数据变更的二进制日志，主从复制就靠它（第 60 章）。**Canal** 是阿里巴巴开源

的 binlog 订阅组件，它把自己伪装成一个 MySQL 从库，用复制协议接收 binlog，解析出“哪张表的哪一行 变成了什么”；同类工具还有 Debezium。MySQL 8.4 的 `binlog_format` 默认就是 `ROW` ，记录的是每一行 的变化，正适合这种用途。

它的优点是业务代码与缓存彻底解耦、所有渠道的修改都能被捕获、删除失败可以可靠重试；代价是多了两个 要运维的组件，从提交到删除有几十到几百毫秒的延迟。它适合数据被多个系统修改的大型项目；MiniMall 这样的单体应用，提交后删除加 TTL 已经足够。

### 45.10.5 删除失败的重试与兜底

删除缓存失败时，按可靠程度从低到高有三种补救：

1. **本地重试**：捕获异常后按递增间隔重试几次。实现简单，但应用如果在重试期间重启，重试也就丢了。
2. **消息队列重试**：把“删除某个 key”作为一条消息发出去，消费者删除失败就让消息重新投递，直到成 功。可靠消息的做法是第 47 章的主题。
3. **binlog 订阅**：如上一节，删除动作本身就由可重试的消费者完成。

无论选哪一种，TTL 都是最后的保险：即使所有重试都失败了，脏数据最多存活一个 TTL。这也是本章坚持

“每个缓存都必须设置 TTL”的原因。

### 45.10.6 接受最终一致性，并把它设计清楚

缓存一致性没有银弹，可行的做法是**按数据分级，明确每一类数据能接受多长的不一致**：

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

| **数据** | **可接受的不一致** | **做法** |
| --- | --- | --- |
| 商品名称、描述、图片 | 几秒到几分钟 | 提交后删除 + TTL |
| 详情页展示的价格、库存 | 几秒 | 提交后删除 + TTL；下单时以数据库为准 |
| 用户权限、账号状态 | 秒级，安全相关 | 提交后删除 + 较短 TTL（第 42 章） |
| 下单扣库存、支付金额 | 不能接受 | 不读缓存，直接在数据库中判断 |

**开发者思维** **产品经理要求“缓存必须和数据库强一致”，怎么办？** 先追问这个要求落在哪个环节。用户看到的详情页晚一秒更新价格，几乎没人在意；真正不能错的是 “按什么价格扣款”，而这一步本来就以数据库为准。绝大多数“强一致”的需求，在细化之后都变成 了“关键交易环节读数据库，展示环节允许短暂延迟”。

如果某个读取场景确实要求每次都是最新值，最直接的做法就是**这个场景不读缓存**。为了“强一致的缓 存”而让每次读写都加分布式锁，等于把缓存变成了一个更慢的数据库，得不偿失。能把“哪些数据允 许多旧”说清楚并写进设计文档，比追求不存在的完美一致更有工程价值。

**调试训练** **改了价格，详情页却一直显示旧价格** **现象（Symptom）**：运营通过新上线的“批量导入价格”功能把 15 号商品从 459 改为 399，导入接 口返回成功，数据库里也已经是 399，但商品详情接口过了十几分钟仍然返回 459。通过后台单个修改 的商品则立即生效。

**错误信息（Error Message）**：应用没有异常。在 redis-cli 中检查，示例输出：

```
127.0.0.1:6379> GET minimall:product:15"{\"id\":15,...,\"price\":459.00,...}"
127.0.0.1:6379> TTL minimall:product:15(integer) 1031
```

把 `org.springframework.transaction.event` 的日志级别调到 DEBUG 后复现（测试中的真实日志，节 选、折行）：

```
DEBUG org.springframework.transaction.event.TransactionalApplicationListenerMethodAdapter    -- No transaction is active - skipping
    org.springframework.context.PayloadApplicationEvent[...]
```

**可能原因（Possible Causes）**：1. 新代码路径根本没有删除缓存；2. 删除了，但顺序是“先删缓存、 后更新数据库”；3. 删除发生在事务提交之前；4. 删除时 Redis 出错，日志里有 `cache evict` `failed` ；5. 删除的 key 拼错了；6. 本地缓存（45.15 节）没有失效。

**排查过程（Investigation）**：1. 对比数据库与缓存，确认是缓存里的旧值，并且 TTL 还很长，排除 “刚刚回填的正常窗口”；2. 搜索日志，没有 `cache evict failed` ，排除原因 4；3. 阅读批量导入的代 码，它在更新之后确实发布了 `ProductChangedEvent` ，但整个方法没有 `@Transactional` ，每条 UPDATE 都是自动提交；4. 开启 DEBUG 日志，看到监听器打印 `No transaction is active - skipping` 。 **根本原因（Root Cause）**： `@TransactionalEventListener` 只在事务中发布的事件上工作；在没有事务 的地方发布事件，它默认**静默跳过**（第 39 章 39.9.3 节）。后台修改单个商品走的是带 `@Transactional` 的 `ProductService.update` ，所以正常；新功能绕开了它，事件被丢弃，缓存一直没 删。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**修复（Fix）**：缓存删除这类“提交之后做、没有事务也应该做”的监听器，加上 `fallbackExecution =` `true` ：

**Java**

```
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT,                            fallbackExecution = true)
public void onProductChanged(ProductChangedEvent event) {    // ...
}
```

同时让批量导入复用 `ProductService` 的修改方法。修复后同一个测试中 `DEL minimall:product:15` 被 执行。

**预防（Prevention）**：所有修改商品的入口都经过同一个 Service 方法；为“修改后缓存被删除”写测 试，覆盖有事务和无事务两种调用方式；删除失败与跳过都要能在日志中看到。

### 45.11 分布式锁 MUST KNOW

### 45.11.1 为什么多实例下 synchronized 会失效

第 16 章 16.17.7 节已经看到： `synchronized` 、 `ReentrantLock` 的作用范围只是一个 JVM。MiniMall 部署三 个实例时，三个进程里各有各的锁对象，彼此毫不知情。下面这个场景更能说明问题：一个每天凌晨 2 点运 行的对账任务，用 `@Scheduled` 写在 MiniMall 里，三个实例到点后都会执行它。

02:00 对账任务 @Scheduled

实例 A 实例 B 实例 C synchronized 锁对象 A synchronized 锁对象 B synchronized 锁对象 C

Redis MySQL

SET lock NX：只有一个实例成 同一批数据被处理三次

功

要让三个实例互斥，锁必须放在三个实例都能访问的地方，这就是**分布式锁（Distributed Lock）**：借助一 个共享的外部系统（Redis、ZooKeeper、数据库）实现的、跨进程的互斥机制。后端常见的使用场景有：定 时任务只允许一个实例执行；45.8.2 节的缓存重建互斥；无法用一条 SQL 表达的“读—判断—写”（例如先 调用第三方接口，再根据结果写库）。

一把合格的分布式锁要满足：**互斥**，同一时刻只有一个持有者；**不会死锁**，持有者崩溃了锁也能自动释放；**谁** **加的锁谁来解**，不能释放别人的锁；最好还能**可重入**、能**等待**，加锁和解锁本身要快、要可靠。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 通俗理解 共享会议室门口的预约牌

### 公司只有一间会议室，三个部门（三个实例）都想用。规则是：谁先在门口挂上“使用中”的牌子谁就

### 能进（ SET NX ），牌子背面写着自己的名字（唯一令牌）；牌子上标着最晚使用到几点（过期时间）， 防止有人开完会忘了摘牌，会议室永远被占；会议超时了要去前台续时（续期）；散会时只能摘写着自 己名字的那块牌子（比较并删除），不能把别人刚挂上的牌子摘掉。

### 回到技术上：门牌挂在所有人都能看到的地方（Redis），而不是各部门自己的白板上（JVM 内的

### 锁），这才是“分布式”锁的关键。

### 下面一步步用 Redis 实现它。

## 45.11.2 加锁：SET key value NX PX

### 第 44 章 44.5.3 节的 SET ... NX EX 已经具备“只有一个人能写入成功”的能力，这正是互斥。示例输出：

127.0.0.1:6379\> SET minimall:lock:product:15 9f6c1d2e-...-a NX PX 10000 OK

127.0.0.1:6379\> SET minimall:lock:product:15 4b0e7a31-...-b NX PX 10000 (nil)

127.0.0.1:6379\> PTTL minimall:lock:product:15 (integer) 8421

### 第一个客户端写入成功，拿到了锁；第二个返回 (nil) ，加锁失败。 PX 10000 让锁 10 秒后自动过期，持有

### 者即使崩溃，锁也不会永远占着，这满足了“不会死锁”。

为什么不用早期教程里的 SETNX key value 加一条 EXPIRE key 10 ？因为那是两条命令。 SETNX 成功后，应 用如果恰好在发送 EXPIRE 之前崩溃或超时，这把锁就永远没有过期时间，所有实例都再也拿不到它，这和第 44 章 44.5.5 节“INCR + EXPIRE 的原子性缺口”是同一个问题。 SET key value NX PX 毫秒数 一条命令同 时完成“不存在才写入”和“设置过期时间”，没有缺口。

### Spring Data Redis 中对应的是带 Duration 的 setIfAbsent ，它会被翻译成一条带 NX 的 SET 命令：

### Duration 是整秒时使用 EX ，带毫秒时使用 PX ，两者语义相同。本章的锁组件：

**src/main/java/com/example/minimall/cache/RedisLock.java（省略 import，续期方法见 45.11.4 节）** **Java**

_/\*\* 手写的 Redis 分布式锁：SET NX + 过期时间加锁，Lua 脚本校验持有者后释放 \*/_ @Component

public class RedisLock {

 private static final Logger log = LoggerFactory.getLogger(RedisLock.class);

 _/\*\* 比较并删除：GET 与 DEL 放进同一个脚本，中间不会插入其他客户端的命令 \*/_ static final RedisScript\<Long\> UNLOCK\_SCRIPT =

 RedisScript.of(new ClassPathResource("lua/unlock.lua"), Long.class);

 private final StringRedisTemplate redis;

 public RedisLock(StringRedisTemplate redis) { this.redis = redis;

 }

 _/\*\* 尝试加锁，不等待：成功返回本次加锁的令牌，失败返回 null \*/_ public String tryLock(String key, Duration ttl) {

 String token = UUID.randomUUID().toString(); _// 每次加锁都用一个新令牌_

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战 ` Boolean ok = redis.opsForValue().setIfAbsent(key, token, ttl);    `` // SET NX +  `_过期_ `return Boolean.TRUE.equals(ok) ? token : null`;

 } ` /**  `_释放锁：只有_`  Redis  `_中的值仍是自己的令牌才删除；返回是否真的释放了_`  */ `

```
    public boolean unlock(String key, String token) {
        Long deleted = redis.execute(UNLOCK_SCRIPT, List.of(key), token);
    }}
```

| `if` |  | `  (deleted ==  ` | `null || deleted == 0L) {` |
| --- | --- | --- | --- |
| `             log.warn( ` |  |  | `"lock not released: expired or held by another owner, key={}", key);` |
|  | `return` |  | `false`; |
|  } |  |  |  |
| `return` |  | `true` | ; |

`RedisScript.of(Resource, Class)` 从 classpath 加载 `src/main/resources/lua/unlock.lua` ，和第 44 章把 脚本写成字符串常量相比，单独的 `.lua` 文件更容易阅读和测试。

### 45.11.3 释放：唯一令牌 + Lua 脚本

加锁时写入的值为什么是一个随机的 UUID，而不是随便一个 `"1"` ？因为释放锁时必须确认“这把锁还是我 的”。想象这样的时序：A 加锁，业务执行得太久，锁过期了；B 加锁成功，开始执行；A 终于执行完，直接 `DEL` 锁。A 删掉的其实是 B 的锁，C 随即也能加锁成功，B 和 C 同时在“互斥”区里运行。 所以释放锁要分两步：先 `GET` 比较值是不是自己的令牌，是才 `DEL` 。但如果在 Java 中分两条命令执行， `GET` 比较通过之后、 `DEL` 执行之前，锁仍然可能恰好过期并被别人拿到，A 又一次删掉了别人的锁。“比 较”和“删除”必须是一个原子操作，第 44 章 44.14.3 节的 Lua 脚本正是为此而生：

`src/main/resources/lua/unlock.lua` **Lua** ` --  `_释放锁：_` KEYS[1]  `_锁的_`  key `_，_` ARGV[1]  `_加锁时写入的令牌_

` --  `_返回_`  1  `_表示释放成功；_` 0  `_表示锁已过期或已被别人持有，什么也不做_ `if redis.call('GET', KEYS[1]) == ARGV[1`\] `then`

```
    return redis.call('DEL', KEYS[1])end
return 0
```

逐行解释：

- 前两行以 `--` 开头，是 Lua 的注释，说明脚本的参数与返回值约定。 `KEYS[1]` 和 `ARGV[1]` 是 Java 端 `execute(UNLOCK_SCRIPT, List.of(key), token)` 传进来的 key 和参数，Lua 数组的下标从 1 开始。
- `redis.call('GET', KEYS[1])` 在脚本里执行一条 Redis 命令。key 存在时返回它的值（字符串）；key 不 存在时，Redis 把空回复转换成 Lua 的 `false` 。 `== ARGV[1]` 比较它是否等于自己的令牌， `false` 与任何 字符串比较都不相等，所以“锁已经过期消失”也会走到最后一行。
- 相等时执行 `DEL` 并把它的返回值（删除的 key 个数，即 1）作为脚本的结果返回。
- `end` 结束 `if` 语句块；最后的 `return 0` 表示“不是自己的锁，什么也没做”。
- 整个脚本在 Redis 主线程中一次执行完， `GET` 与 `DEL` 之间不会插入任何其他客户端的命令，这就是“原 子”的含义。

本机没有 Redis，怎样确认这段脚本的语法和逻辑是对的？配套源码的测试使用 LuaJ（一个用 Java 实现的 Lua 解释器）执行脚本， `redis.call` 由一个内存中的测试替身应答，并按 Redis 的规则转换类型（不存在的

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

值返回 `false` ，整数回复是 Lua 数字）。先把锁的值设为 `token-A` ，再分别用 B 和 A 的令牌释放，运行结 果：

```
[unlock] B releases A's lock -> 0, value=token-A[unlock] A releases its own lock -> 1, value=null
```

B 释放失败，A 的锁原封不动；A 释放成功，锁被删除。Redis 内置的是 Lua 5.1，LuaJ 实现的是 Lua 5.2， 本章的脚本只用到两个版本共有的语法。这种测试能证明语法和分支逻辑正确，但不能代替真实 Redis 上的 集成测试：可以用第 49 章介绍的 Testcontainers 启动 `redis:7.4` 容器，再验证一遍。

**调试训练** **锁被其他请求释放了** **现象（Symptom）**：每天凌晨的对账报表任务加了 Redis 锁，三个实例中应该只有一个执行，但报表 数据偶尔出现重复。日志显示，同一天有两个实例都执行了报表生成，时间上有重叠。 **错误信息（Error Message）**：没有异常。作者用一个按真实时间过期的模拟程序复现（配套源码 `demo/LockPitfallDemo.java` ：锁 300 毫秒过期，业务要做 450 毫秒，相当于按比例缩小的“锁 30 秒、业务 45 秒”），运行结果（时间按 50 毫秒取整；线程调度有快有慢，你运行时的时间点可能相差 几十毫秒）：

` ==== 1.  `释放时直接`  DEL `，不校验持有者 `   t≈   0ms [A]  `加锁成功

`   t≈ 350ms [B]  `加锁成功 `   t≈ 350ms [B]  `进入临界区时，里面已经有`  1  `个请求！

`   t≈ 450ms [A] DEL  `锁`——`删掉的其实是`  B  `的锁！ `   t≈ 550ms [C]  `加锁成功

`   t≈ 550ms [C]  `进入临界区时，里面已经有`  1  `个请求！ `   t≈ 800ms [B] DEL  `锁`——`删掉的其实是`  C  `的锁！

`   t≈1050ms [C] DEL  `锁 结果：同一时刻临界区内最多有`  2  `个请求

**可能原因（Possible Causes）**：1. 释放锁时没有校验持有者；2. 锁的过期时间比业务执行时间短；3. 加锁用了 `SETNX` + `EXPIRE` 两条命令；4. 不同实例使用的锁 key 不一致。

**排查过程（Investigation）**：1. 查看加锁代码，key 是固定的 `minimall:lock:job:report` ，排除原因 4；2. 查看释放代码：

**Java**

```
Boolean ok = redis.opsForValue().setIfAbsent(key, "1", Duration.ofSeconds(30));if (Boolean.TRUE.equals(ok)) {
```

 `try` { `         generateReport();                     `` //  `_数据多的日子要跑_`  45  `_秒_

 } `finally` { `         redis.delete(key);                    `` //  `_不管锁是不是自己的，直接删_

```
    }}
```

3. 对照任务日志中的耗时，报表生成最长要 45 秒，而锁只有 30 秒。 **根本原因（Root Cause）**：两个问题叠加。锁在业务完成前过期，让第二个实例拿到了锁；第一个实例 结束时用 `DEL` 删掉了第二个实例的锁，又让第三个实例进入。模拟程序的输出中 A 删掉了 B 的锁、B 又删掉了 C 的锁，就是这条连锁反应。

**修复（Fix）**：加锁写入唯一令牌，释放时用 `unlock.lua` 比较并删除，即本节的 `RedisLock` 。修复后再 运行模拟程序的第二个场景：

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战 ` ==== 2.  `唯一令牌 + 比较并删除（`Lua`）

`   t≈   0ms [A]  `加锁成功 `   t≈ 350ms [B]  `加锁成功

`   t≈ 350ms [B]  `进入临界区时，里面已经有`  1  `个请求！ `   t≈ 450ms [A]  `释放失败：锁已过期或属于别人，什么也没删

`   t≈ 700ms [C]  `加锁成功 `   t≈ 700ms [C]  `进入临界区时，里面已经有`  1  `个请求！

`   t≈ 850ms [B]  `释放失败：锁已过期或属于别人，什么也没删 `   t≈1150ms [C]  `释放失败：锁已过期或属于别人，什么也没删

结果：同一时刻临界区内最多有`  2  `个请求

A 不再删除 B 的锁，C 也不再是被“放进来”的。但临界区里仍然出现了两个请求：锁还是在业务完成 前就过期了。这是第二个问题，修复见下一节的续期。

**预防（Prevention）**：分布式锁统一封装成一个组件，禁止在业务代码中手写 `setIfAbsent` 与 `delete` ；锁的值必须是每次加锁唯一的令牌；记录每次任务的执行耗时，并与锁的过期时间对比告警。

### 45.11.4 锁过期而业务还没做完：续期与看门狗 SHOULD KNOW

锁的过期时间是个两难：设短了，业务没做完锁就过期；设长了，持有者崩溃后别人要白等很久。而业务时长 往往无法预测，一次 Full GC、一条突然变慢的 SQL 都可能让它超出预期。

解决办法是**续期（Lease Renewal）**：锁只设一个不长的过期时间（例如 30 秒），同时启动后台任务，业务 还在执行就每隔三分之一的过期时间把它重新延长到 30 秒，释放锁时停止。持有者进程崩溃，续期也随之停 止，锁最多 30 秒后自动过期。这个后台任务被形象地称为**看门狗（Watchdog）**。续期同样必须校验持有 者，否则可能把别人的锁“救活”，脚本与释放脚本几乎一样，只是把 `DEL` 换成了 `PEXPIRE` ：

`src/main/resources/lua/renew.lua` **Lua** ` --  `_续期：_` KEYS[1]  `_锁的_`  key `_，_` ARGV[1]  `_自己的令牌，_` ARGV[2]  `_新的过期时间（毫秒）_

` --  `_只给自己持有的锁续期：返回_`  1  `_续期成功，_` 0  `_锁已不属于自己（不能“救活”别人的锁）_ `if redis.call('GET', KEYS[1]) == ARGV[1`\] `then`

```
    return redis.call('PEXPIRE', KEYS[1], ARGV[2])end
return 0
```

`RedisLock` 中对应的方法：

**Java**

` /**  `_续期：返回_`  false  `_表示锁已经过期或属于别人，调用方应停止续期并尽快结束_`  */ ` `public` `boolean` `renew(String key, String token, Duration ttl) {`

```
    Long renewed = redis.execute(RENEW_SCRIPT, List.of(key), token,            String.valueOf(ttl.toMillis()));
    return Long.valueOf(1L).equals(renewed);}
```

用 LuaJ 执行，锁当前属于 B，运行结果 `[renew] A renews B's lock -> 0, B renews own lock -> 1,` `ttl=30000` ：A 无法给 B 的锁续期，B 续期后回到 30 秒。自己维护续期线程还要处理线程何时结束、续期失 败怎么办、重复加锁怎么办等细节，生产项目通常直接使用 Redisson。

**调试训练** **两个请求同时进入了“加锁”的代码** **现象（Symptom）**：45.11.3 节的调试训练修复之后，报表任务不再互删对方的锁，但仍有极少数日子 出现重复数据，这些日子的数据量都特别大。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**错误信息（Error Message）**：这些日子的日志中，都出现了 `RedisLock` 的警告（下面是测试中真实打 印的同一条日志，测试用的是商品重建锁的 key）：

```
WARN com.example.minimall.cache.RedisLock -- lock not released: expired or held by another    owner, key=minimall:lock:product:15
```

**可能原因（Possible Causes）**：1. 锁的过期时间短于业务执行时间；2. 持有锁的进程发生了长时间停 顿（Full GC）；3. Redis 主从切换丢失了锁（45.11.7 节）。

**排查过程（Investigation）**：1. 这条警告的含义是：释放锁时，Redis 中的值已经不是自己的令牌，说 明锁在业务执行期间就已经过期了；2. 对照任务日志的耗时，数据量大的日子执行了 45 秒，而锁只有 30 秒；3. 模拟程序的第二个场景（45.11.3 节）也印证了这一点：B 和 C 都在业务完成之前失去了锁， C 最后连释放自己的锁都失败了。

**根本原因（Root Cause）**：锁的有效期是固定的，业务时长却不是。锁一过期，Redis 就允许另一个实 例加锁，两个实例同时执行了临界区。

**修复（Fix）**：为锁续期。使用 Redisson 的看门狗（下一节），或在自己的锁组件中定时调用 `renew` 。 模拟程序的第三个场景加入了每 100 毫秒一次的续期，运行结果：

` ==== 3.  `令牌 + 比较并删除 + 看门狗续期 `   t≈   0ms [A]  `加锁成功

`   t≈ 450ms [A]  `释放锁 `   t≈ 500ms [B]  `加锁成功

`   t≈ 950ms [B]  `释放锁 `   t≈1000ms [C]  `加锁成功

`   t≈1450ms [C]  `释放锁 结果：同一时刻临界区内最多有`  1  `个请求

A 执行了 450 毫秒，锁始终有效，B 和 C 依次排队进入，没有任何重叠。 **预防（Prevention）**：需要锁住“执行时间不确定”的逻辑时，一律使用带看门狗的锁；对 `lock not` `released` 警告配置告警，它意味着互斥已经被打破过；对正确性要求极高的场景，再加一层数据库约束 兜底（45.11.8 节）。

### 45.11.5 Redisson 的 RLock SHOULD KNOW

**Redisson** 是一个功能丰富的 Redis Java 客户端，提供了一整套“分布式对象”：可重入锁、公平锁、读写 锁、布隆过滤器、限流器等。它的 `RLock` 实现了 `java.util.concurrent.locks.Lock` 接口，用起来和第 16 章的 `ReentrantLock` 几乎一样。

本章只引入 Redisson 的核心库 `org.redisson:redisson:3.52.0` ，手动创建 `RedissonClient` ：

`src/main/java/com/example/minimall/config/RedissonConfig.java`**（省略**`  import `**）** **Java** ` /**  `_手动创建_`  RedissonClient `_，只用它做分布式锁；_` StringRedisTemplate  `_仍然走_`  Lettuce */ ` `@Configuration`

| `public` | `class` |  | `RedissonConfig` |  { |  |
| --- | --- | --- | --- | --- | --- |
| `@Bean(destroyMethod = "shutdown")` |  |  |  |  |  |
| `public` |  |  | `RedissonClient` |  | `redissonClient(RedisProperties redis) {` |

```
        Duration timeout =
                Objects.requireNonNullElse(redis.getTimeout(), Duration.ofSeconds(3));        Config config = new Config();
```

`         config.setLockWatchdogTimeout(30_000);    `` //  `_看门狗：锁_`  30  `_秒，每_`  10  `_秒续期一次_ `SingleServerConfig server = config.useSingleServer()`

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

 .setAddress("redis://" + redis.getHost() + ":" + redis.getPort()) .setDatabase(redis.getDatabase())

 .setTimeout((int) timeout.toMillis()) .setConnectTimeout((int) timeout.toMillis());

 if (StringUtils.hasText(redis.getPassword())) { server.setPassword(redis.getPassword());

 } return Redisson.create(config); _// 会立即连接 Redis，连不上则启动失败_ }

}

RedisProperties 是 Spring Boot 绑定 spring.data.redis.\* 的配置类，复用它让 Redisson 与 Lettuce 连 接同一个 Redis。为什么不用更省事的 redisson-spring-boot-starter ？作者查看了它 3.52.0 版的自动配置 类：它会注册一个 RedissonConnectionFactory 作为 RedisConnectionFactory ，并先于 Spring Boot 的 Redis 自动配置执行，于是 StringRedisTemplate 也改走 Redisson。只用 Redisson 做锁时，手动创建客户 端更清楚。注意 Redisson.create 会立即连接 Redis，与 Lettuce 的懒连接（第 44 章 44.15.1 节）不同。

### 版本说明 Spring Boot 4 中的 RedisProperties

### Spring Boot 4 把这个配置类改名为 DataRedisProperties ，包名从

org.springframework.boot.autoconfigure.data.redis 改为 org.springframework.boot.data.redis.autoconfigure 。它仍然绑定 spring.data.redis.\* ， getHost() 、 getPort() 、 getTimeout() 等方法都还在， RedissonConfig 只需改参数类型和 import； Redisson 核心库不依赖 Spring Boot，版本不必跟着更换（附录 D“Redis 序列化器与缓存”一节实 测）。

### 45.8.3 节的逻辑过期需要一个定时刷新热点商品的任务，部署多个实例时只应该有一个实例在刷：

**src/main/java/com/example/minimall/job/HotProductRefreshJob.java（节选）** **Java**

@Scheduled(initialDelayString = "${minimall.cache.hot-refresh-delay:60s}", fixedDelayString = "${minimall.cache.hot-refresh-delay:60s}")

public void refreshHotProducts() { RLock lock = redisson.getLock(RedisKeys.jobLock("hot-product-refresh"));

 boolean locked; try {

 locked = lock.tryLock(0, TimeUnit.SECONDS); _// 不等待；不指定租期 → 看门狗续期_ } catch (InterruptedException ex) {

 Thread.currentThread().interrupt(); return;

 } if (!locked) {

 log.debug("hot product refresh is running on another instance, skip"); return;

 } try {

 hotProductIds.forEach(hotProductCache::refresh); log.info("hot products refreshed, count={}", hotProductIds.size());

 } finally { lock.unlock(); _// 只有持有者才能释放_

 } }

### 这段代码遵循 Lock 的标准写法（第 16 章 16.8.1 节）：加锁成功后才进入 try ， unlock 放在 finally 中，没拿到锁就直接返回。Redisson 的 unlock 会校验持有者，当前线程不持有锁时抛出

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

`IllegalMonitorStateException` ，提示 `attempt to unlock lock, not locked by current thread by node` `id: ...` 。 `HotProductRefreshJobTest` 用 Mockito 模拟 `RLock` 验证了三个分支：拿到锁时刷新并释放；没拿 到锁时既不刷新也不释放；刷新抛出异常时锁仍被释放。

`RLock` 常用方法的区别主要在“等不等”和“是否启用看门狗”：

| **方法** | **拿不到锁时** | **看门狗** |
| --- | --- | --- |
| `lock()` | 一直阻塞等待 | 启用，默认 30 秒、每 10 秒续期 |
| `lock(leaseTime, unit)` | 一直阻塞等待 | **不启用**，到期即释放 |
| `tryLock(waitTime, unit)` | 最多等 waitTime，返回 false | 启用 |
| `tryLock(waitTime, leaseTime, unit)` | 最多等 waitTime，返回 false | **不启用** |
| `isHeldByCurrentThread()` | 判断当前线程是否持有 | — |

最容易踩的坑是：为了“保险”给 `tryLock` 传了 `leaseTime` ，结果看门狗被关掉了，业务一旦超过 leaseTime，又回到了上一个调试训练的问题。除非你能确定业务一定在租期内完成，否则不要传 `leaseTime` 。

**深入原理** **Redisson 的锁在 Redis 里长什么样 ADVANCED** Redisson 的可重入锁不是 String，而是一个 **Hash**：field 是“客户端实例的 UUID + 冒号 + 线程 ID”，value 是这个线程的重入次数。作者从 3.52.0 的 class 文件中取出了加锁脚本，整理后是这样 的：

**Lua**

```
if ((redis.call('exists', KEYS[1]) == 0)
        or (redis.call('hexists', KEYS[1], ARGV[2]) == 1)) then
    redis.call('hincrby', KEYS[1], ARGV[2], 1);    redis.call('pexpire', KEYS[1], ARGV[1]);
    return nil;end;
return redis.call('pttl', KEYS[1]);
```

- 锁不存在，或者锁的持有者就是自己（ `hexists` ），就把自己的计数加 1、刷新过期时间，返回 `nil` 表示成功。同一个线程再次加锁时计数变为 2，这就是**可重入**。
- 否则返回锁的剩余毫秒数，客户端据此决定等多久。等待中的线程订阅一个与锁相关的频道，持有者 释放时会发布消息唤醒它们，而不是不停地轮询。
- 释放时把计数减 1，减到 0 才删除整个 key 并发布“已释放”的消息。
- 看门狗的默认时长 `lockWatchdogTimeout` 为 30000 毫秒，续期任务每隔它的三分之一（10 秒）执 行一次，这两个数字都可以在 class 文件中看到。

从中可以理解它比手写版多做了什么：可重入、等待通知、自动续期，以及“只有持有者能释放”。

### 45.11.6 锁的范围必须包住事务 SHOULD KNOW

第 29 章 29.9.3 节提到过：锁要在事务**外层**。如果在 `@Transactional` 方法内部加锁、内部释放，释放发生在 事务提交之前，下一个拿到锁的请求读到的仍是提交前的旧数据，互斥就形同虚设：

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**Java**

`@Transactional` ` //  `_错误：锁在事务里面_ `public` `void` `adjustStock(Long productId, int delta) {`

```
    RLock lock = redisson.getLock("minimall:lock:stock:" + productId);    lock.lock();
```

 `try` { ` // SELECT  `_库存 → 计算_`  → UPDATE `

 } `finally` { `         lock.unlock();                            `` //  `_此时事务还没提交_

```
    }}
```

正确的做法是先加锁、再开启事务、提交之后才释放锁：把加锁放在调用方（或一个 `@Order` 更靠外的切面， 第 29 章 29.9.3 节的 `LockAspect` ），事务方法放在另一个 Bean 中，就像迷你项目中 `SeckillService` 调用 `SeckillOrderCreator` 那样。

### 45.11.7 风险：Redis 锁并不绝对可靠 ADVANCED

即使用上了令牌、Lua 和看门狗，基于 Redis 的锁仍然有几种失效的可能，面试中经常被追问：

- **主从切换丢锁**。第 44 章 44.13 节说过，Redis 的主从复制是异步的。A 在主节点加锁成功，这条写入还 没同步到从节点，主节点就宕机了；哨兵把从节点提升为新主节点，新主节点上没有这把锁，B 随即加锁 成功，A 和 B 同时持有“同一把锁”。
- **进程停顿**。A 拿到锁后遇到一次长时间的 Full GC，停顿期间看门狗线程也无法运行，锁过期，B 加锁成 功；A 醒来后并不知道自己已经失去了锁，继续执行写操作。
- **时钟问题**。锁的过期依赖时间的流逝，服务器时钟被大幅调整时，锁可能提前或推迟过期。 **Redlock** 是 Redis 作者提出的改进算法：同时向 5 个相互独立的主节点加锁，在有效期内拿到多数（至少 3 个）才算成功，以避免单个主节点故障丢锁。分布式系统研究者 Martin Kleppmann 撰文指出，它仍依赖 “网络延迟、进程停顿、时钟漂移都有上限”这类时间假设；Redis 作者随后发文回应。争论没有结论，但工 程界形成了共识：**需要绝对正确的互斥时，不能只依赖锁本身**。Redisson 3.52.0 中的 `RedissonRedLock` 已被 标记为弃用。

Kleppmann 给出的方案是**防护令牌（Fencing Token）**：每次加锁时得到一个单调递增的编号，写数据时把 编号一起交给存储系统，存储系统拒绝比已见过的编号更小的写入。A 停顿醒来后带着旧编号去写，就会被拒 绝。Redisson 提供了 `RFencedLock` ，它的 `lockAndGetToken()` 在加锁时返回这样的编号；在 MySQL 里，编 号可以作为条件更新的一部分，例如 `UPDATE ... SET ..., fence = ? WHERE id = ? AND fence < ?` 。

### 45.11.8 什么时候不该用分布式锁 MUST KNOW

分布式锁不是保证正确性的首选工具。如果数据最终落在 MySQL 中，数据库本身的机制往往更简单、更可 靠：

| **需求** | **更好的做法** | **理由** |
| --- | --- | --- |
| 扣库存不超卖 | 条件更新 `WHERE stock >= ?` （第 23 章） | 一条 SQL 原子完成判断与扣减，行锁由数据库管理 |
| 防止并发修改互相覆盖 | 乐观锁 `version` 字段（第 23 章） | 冲突时影响行数为 0，由调用方重试或提示 |

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

| **需求** | **更好的做法** | **理由** |
| --- | --- | --- |
| 一人一单、防重复提交 | 唯一索引（迷你项目的`uk_seckill_orders_user_product` ） | 数据库保证永远不会出现两条记录 |
| 消息重复消费 | 去重表或业务状态机（第 47 章） | 幂等比互斥更可靠 |
| 定时任务只在一个实例执行 | 分布式锁，或调度框架自带的集群模式（第 57章） | 这里确实没有天然的数据库约束 |
| 缓存重建互斥 | 分布式锁（45.8.2 节） | 锁偶尔失效只会多查一次数据库，可以接受 |

**开发者思维** **锁失效时会发生什么？** 选择方案之前，先问自己：**如果这把锁偶尔失效，会造成什么后果？** 缓存重建的锁失效，最多多查一次 数据库；定时任务的锁失效，可能重复生成一份报表，可以通过“生成前先检查是否已存在”补救；而 扣库存、扣余额的锁失效，就是超卖和资金损失。

所以分布式锁更适合做“效率”上的优化（避免重复劳动、削减并发），而“正确性”最好交给数据库 的事务、条件更新和唯一约束来保证。两者也可以叠加：先用 Redis 锁挡住绝大多数并发，再由数据库 约束兜底，迷你项目的秒杀就是这样设计的。

### 45.12 基于 Redis 的限流 SHOULD KNOW

第 43 章 43.12 节讲过限流的思想，并指出：多实例部署时，各实例在自己内存里计数的限流会被稀释，N 个 实例就放过 N 倍的请求。把计数放到 Redis，所有实例读写同一份，限流才是全局的。

### 45.12.1 固定窗口：INCR + PEXPIRE MUST KNOW

**固定窗口（Fixed Window）** 把时间切成固定长度的窗口，每个窗口一个计数器，超过上限就拒绝。本书约 定用 `INCR` + `EXPIRE` 实现计数类限流，并用 Lua 保证两步的原子性（第 44 章 44.5.5 节）：

`src/main/resources/lua/fixed_window.lua` **Lua** ` --  `_固定窗口计数：_` KEYS[1]  `_计数_`  key `_，_` ARGV[1]  `_窗口长度（毫秒）_

` --  `_返回本窗口内的第几次请求；第一次计数时设置过期时间，窗口结束_`  key  `_自动消失_ `local count = redis.call('INCR', KEYS[1])`

```
if count == 1 then
    redis.call('PEXPIRE', KEYS[1], ARGV[1])
end
return count
```

`INCR` 在 key 不存在时从 0 开始，返回加 1 之后的值；只有返回 1，也就是窗口内的第一次请求，才设置过 期时间，窗口长度到了 key 自动消失，下一次请求开启新的窗口。用 PEXPIRE（毫秒）而不是 EXPIRE （秒），是为了支持不足一秒的窗口。Java 端只比较返回值与上限：

**Java**

` /**  `_固定窗口：每个窗口内最多_`  limit  `_次（_`INCR`_，第一次计数时_`  PEXPIRE `_）_`  */ ` `public` `boolean` `tryAcquireFixed(String key, int limit, Duration window) {`

```
    Long count = redis.execute(FIXED_WINDOW, List.of(key),            String.valueOf(window.toMillis()));
```

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战 return count != null && count \<= limit;

}

key 由 RedisKeys.rateLimit(场景, 对象) 生成，例如 minimall:ratelimit:seckill:7 表示用户 7 的秒杀请 求。用 LuaJ 连续执行三次，记录下脚本发出的命令，运行结果：

\[fixed\] commands: \[INCR minimall:ratelimit:seckill:7, PEXPIRE minimall:ratelimit:seckill:7 10000, INCR minimall:ratelimit:seckill:7, INCR minimall:ratelimit:seckill:7\]

（长行已折行。） PEXPIRE 只在第一次出现，之后的 INCR 不会重置过期时间，窗口不会被“续命”。 固定窗口的缺点在窗口的**边界**。设上限为每 10 秒 5 次：用户在第 9.9 秒发出 5 次请求，第 10.1 秒又发出 5 次，两次都没有超过各自窗口的上限，但 0.2 秒内实际通过了 10 次，是上限的两倍。

### 45.12.2 滑动窗口：用 ZSet 记录每次请求

**滑动窗口（Sliding Window）** 统计的是“从现在往前推一个窗口长度”这段时间内的请求数，窗口随时间 连续滑动，没有边界问题。用第 44 章的 Sorted Set 实现：每次请求作为一个成员，分数是请求的时间戳。

**src/main/resources/lua/sliding\_window.lua** **Lua** _-- 滑动窗口：KEYS\[1\] ZSet key；ARGV\[1\] 当前毫秒时间；ARGV\[2\] 窗口长度（毫秒）；_

_-- ARGV\[3\] 窗口内允许的次数；ARGV\[4\] 本次请求的唯一成员。返回 1 放行，0 拒绝_ local now = tonumber(ARGV\[1\])

local window = tonumber(ARGV\[2\]) redis.call('ZREMRANGEBYSCORE', KEYS\[1\], '-inf', now - window)

if redis.call('ZCARD', KEYS\[1\]) \>= tonumber(ARGV\[3\]) then return 0

end redis.call('ZADD', KEYS\[1\], now, ARGV\[4\])

redis.call('PEXPIRE', KEYS\[1\], window) return 1

逐行解释：

- tonumber(ARGV\[1\]) ：脚本收到的参数都是字符串，要先转成数字才能做减法。
- ZREMRANGEBYSCORE （范围是 -inf 到 now - window ）：删掉分数不超过“现在减窗口长度”的成员（范 围包含两端），也就是已经滑出窗口的旧请求。
- ZCARD ：数一数窗口内还剩多少次请求，达到上限就返回 0 拒绝。注意被拒绝的请求**不会被记录**，否则持 续被拒的客户端会让自己的窗口永远满着。
- ZADD key now member ：记录本次请求。成员必须唯一，所以 Java 端传入“时间戳 + UUID”，同一毫秒 内的两次请求不会互相覆盖。
- PEXPIRE ：整个 ZSet 在一个窗口长度内没有新请求就自动删除，不会留下垃圾。 设上限为 1000 毫秒内 3 次，在不同的时刻依次调用，运行结果：

\[sliding\] limit 3 per 1000ms: t=0 pass t=100 pass t=200 pass t=300 reject t=999 reject t=1001 pass t=1201 pass

第 300 和 999 毫秒时窗口内已有 3 次请求，被拒绝；到第 1001 毫秒，第 0 毫秒的那次请求滑出了窗口，再 次放行；第 1201 毫秒时，100 和 200 毫秒的请求也已滑出，又可以通过。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

滑动窗口更精确，代价是每次请求都占一个成员，上限很大时内存开销明显，这时固定窗口或令牌桶更合适。 时间戳由应用传入，各实例的时钟要同步（NTP），也可以在脚本里调用 `TIME` 统一使用 Redis 的时钟。

### 45.12.3 限流放在哪里

| **位置** | **例子** | **说明** |
| --- | --- | --- |
| 网关、Nginx | 按 IP 限制每秒请求数 | 挡在最外层，最便宜（第 52、58 章） |
| 应用层 + Redis | 按用户、手机号、用户名限流 | 能理解业务含义：登录失败、发验证码、秒杀 |
| 应用内存 | 降级查库时的信号量 | 保护本实例的下游资源 |

被限流的请求返回 429 `TOO_MANY_REQUESTS` （第 27 章约定），最好带上 `Retry-After` 响应头告诉客户端多 久之后再试；固定窗口的剩余时间可以用 `PTTL` 读到。Redisson 的 `RRateLimiter` 提供了基于 Redis 的令牌 桶，第 43 章提到的 Bucket4j 也有 Redis 后端，需要令牌桶时不必自己写。

### 45.13 Redis 挂了怎么办 MUST KNOW

这是面试中几乎必问的问题，也是真实的生产事故。回答它的前提是：你的系统在设计时就假设过“Redis 会 挂”。

### 45.13.1 先保证“挂得快”：超时

Redis 故障有两种表现：**连不上**（ `RedisConnectionFailureException` ，通常立即失败）和**不响应** （ `QueryTimeoutException` ，要等到超时，第 44 章 44.15.5 节）。后一种更危险：Lettuce 默认的命令超时 是 60 秒，如果不修改，每个请求线程都会被挂起 60 秒，Tomcat 的 200 个工作线程（第 31 章）很快耗 尽，连不依赖 Redis 的接口也无法响应。所以第一件事是把超时设短：

**YAML**

```
spring:  data:
```

 `redis:` `timeout:` `500ms` _# 缓存类操作几百毫秒足够，宁可快速失败再降级_

```
      connect-timeout: 500ms
```

### 45.13.2 再决定“挂了之后做什么”：按业务分级降级

**降级（Degradation）** 指依赖出故障时，用一个功能更弱但可用的方案代替原方案。不同的功能，降级方式 完全不同：

| **功能** | **Redis 不可用时** | **理由** |
| --- | --- | --- |
| 商品详情缓存 | 直接查数据库，但限制并发 | 缓存只是加速，数据库才是真相 |
| 浏览量计数（第 44 章） | 跳过，记 WARN | 附属功能，少记几次没人发现 |
| 验证码、Token 黑名单 | 返回 503，不能跳过 | 跳过等于关掉安全检查 |
| 定时任务的分布式锁 | 本次不执行，等下次 | 宁可晚一次，不能重复执行 |
| 秒杀资格判断 | 返回 503，暂停活动 | 绕过 Redis 直接压数据库，正是要避免的场景 |

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

| **功能** | **Redis 不可用时** | **理由** |
| --- | --- | --- |
| 登录限流 | 退回到实例内存限流 | 安全与可用性之间取折中 |

| “直接查数据库”必须带着限流，否则就是主动制造一场雪崩。 |  | ProductService 的做法： |
| --- | --- | --- |
|  |  | **Java** |
| public | ProductResponse | getById(Long id) { |

 String key = RedisKeys.productDetail(id); String cached;

 try { cached = redis.opsForValue().get(key); _// ① 先查缓存_

 } catch (DataAccessException ex) { _// Redis 故障：降级_ log.warn("redis unavailable, read db directly, key={}, error={}",

 key, ex.getMessage()); return loadFromDbLimited(id);

 } _// ……命中、未命中的处理见 45.14 节_

}

_/\*\* 不经过缓存直接查库，但每个实例同一时刻最多 N 个请求，保护数据库 \*/_ private ProductResponse loadFromDbLimited(Long id) {

 if (!dbFallbackPermits.tryAcquire()) { throw new BusinessException(ErrorCode.SERVICE\_UNAVAILABLE, "系统繁忙，请稍后重试"); }

 try { _// ……按主键查询并转换为 ProductResponse_

 } finally { dbFallbackPermits.release();

 } }

dbFallbackPermits 是第 16 章的 Semaphore ，许可数由 minimall.cache.db-fallback-permits 配置（默认 20）。 tryAcquire() 拿不到许可立即返回 false，超出的请求快速得到 503，而不是在数据库前堆积。这是 **每个实例**的上限，3 个实例就是 60，要按数据库能承受的总并发设定。测试中把许可数设为 0，验证了 Redis 故障时直接返回 SERVICE\_UNAVAILABLE ，没有查库。

## 45.13.3 熔断：别让每个请求都去撞墙

### 即使超时设成 500 毫秒，Redis 完全不可用时每个请求仍要先等 500 毫秒。熔断器（Circuit Breaker） 的 思路是：连续失败达到阈值后“断开”，一段时间内所有请求直接走降级，不再访问 Redis；之后放少量请求 试探，成功了再“闭合”恢复，就像家里的保险丝。Resilience4j 等库提供了现成的熔断器（第 58 章）。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

请求商品详情

熔断器断开了吗？

否

访问 Redis 超时 500ms

是 成功 失败或超时

记录一次失败 正常处理

连续失败过多则断开

直接降级

拿到查库许可了吗？

是 否

返回 503

直接查 MySQL

系统繁忙

### 45.13.4 最根本的：不让缓存成为单点

更重要的是让它尽量不挂、挂了影响有限：哨兵或集群高可用（第 44 章 44.13 节）；开启持久化；缓存与验 证码、计数等不能丢的数据分开部署（第 44 章 44.11.2 节）；Redis 前面加一层本地缓存（45.15 节）；监

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 控 Redis 的延迟、错误率与内存（第 54 章）。Redis 恢复后缓存是冷的，要预热、逐步放开限流，否则恢复 的那一刻又是一次雪崩。

### 面试提示 “Redis 挂了怎么办”的回答框架

### 按时间顺序回答，层次清楚：

1. **事前预防**：哨兵或集群高可用、持久化、容量规划与监控告警；缓存与核心数据分实例部署。
2. **发生时止损**：短超时让故障快速暴露；熔断避免每个请求都等超时；按业务分级降级：缓存类查库 （必须限流），附属功能跳过，安全相关功能返回 503。
3. **恢复后**：预热热点数据，逐步放开流量，防止恢复瞬间的雪崩。
4. **复盘改进**：分析根因（内存打满、慢命令、网络），补齐监控与演练。

### 最好再举一个具体例子，比如“我们的商品详情在 Redis 不可用时降级查库，每个实例最多 20 个并 发，超出返回 503”，比泛泛而谈更有说服力。

### 45.14 Spring Boot + Redis 实战：商品详情与库存预扣 MUST KNOW

### 本节把前面各节的策略组合成 MiniMall 的完整实现。工程见 配套源码/章节示例`/ch45-redis-cache/` ，运行 应用需要 Redis 与 MySQL，单元测试两者都不需要。

## 45.14.1 工程结构与 key 设计

| **位置** | **内容** | **对应章节** |
| --- | --- | ---: |
| `cache/RedisKeys` | 集中生成本章所有 key | 45.2 |
| `service/ProductService` | 商品详情：Cache Aside 及全部防护 | 45.3–45.13 |
| `cache/ProductCacheEvictListener` | 提交后删除缓存、可选延迟双删、广播 | 45.4.2、45.10.3 |
| `config/CacheConfig` 、 `service/CategoryService` | Spring Cache 与 `RedisCacheManager` | 45.5 |
| `cache/RedisLock` 、 `job/HotProductRefreshJob` | 手写锁与 Redisson 锁 | 45.11 |
| `cache/HotProductCache` 、 `cache/LocalProductCache` | 逻辑过期、Caffeine 本地缓存 | 45.8.3、45.15 |
| `cache/RedisRateLimiter` 、 `resources/lua/*.lua` | 限流与全部 Lua 脚本 | 45.12 |
| `service/StockReservationService` 、 `seckill/*` | 库存预扣、迷你项目秒杀 | 45.14.4、45.17 |

### 本章新增的 key（第 44 章的 key 不再列出）：

| **key 示例** | **类型** | **过期时间** | **说明** |
| --- | --- | --- | --- |
| `minimall:product:15` | String | 30 分钟 + 随机 0～5 分钟 | 商品详情 JSON；空值占位 `""` 为2 分钟 |
| `minimall:lock:product:15` | String | 10 秒 | 详情重建锁，值为令牌 |
| `minimall:product:hot:15` | String | 不过期 | 逻辑过期的热点商品 |
| `minimall:lock:product:hot:15` | String | 10 秒 | 热点商品的异步重建锁，值为令牌 |
| `minimall:cache:category:5` | String | 30 分钟 | Spring Cache 管理的缓存 |

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

| **key 示例** | **类型** | **过期时间** | **说明** |
| --- | --- | --- | --- |
| minimall:product:stock:5 | String | 活动结束后删除 | 预扣库存 |
| minimall:ratelimit:seckill:7 | String /ZSet | 一个窗口 | 限流计数 |
| minimall:lock:job:hot-product-refresh | Hash | 看门狗续期 | Redisson 锁 |
| minimall:seckill:{5}:stock 、minimall:seckill:{5}:buyers | String、Set | 不过期，预热时重置 | 迷你项目的秒杀库存与已购用户（45.17 节） |

## 45.14.2 商品详情：把策略组合起来

### ProductService.getById 的主干如下，互斥重建（ rebuildWithMutex ）和限流查库（ loadFromDbLimited ） 已在 45.8.2、45.13.2 节给出：

**src/main/java/com/example/minimall/service/ProductService.java（节选）** **Java**

static final String NULL\_VALUE = ""; _// 空值占位：商品不存在_ static final Duration PRODUCT\_TTL = Duration.ofMinutes(30); _// 基础 TTL_ static final long TTL\_JITTER\_SECONDS = 300; _// 再随机加 0～299 秒_ static final Duration NULL\_TTL = Duration.ofMinutes(2); _// 空值只缓存 2 分钟_ static final Duration LOCK\_TTL = Duration.ofSeconds(10); _// 重建锁的过期时间_

public ProductResponse getById(Long id) { String key = RedisKeys.productDetail(id);

 String cached; try {

 cached = redis.opsForValue().get(key); _// ① 先查缓存_ } catch (DataAccessException ex) { _// Redis 故障：降级_ log.warn("redis unavailable, read db directly, key={}, error={}", key, ex.getMessage());

 return loadFromDbLimited(id); }

 if (cached != null) { return fromCache(id, key, cached); _// ② 命中（含空值）_ }

 return rebuildWithMutex(id, key); _// ③ 未命中：互斥重建_ }

private ProductResponse loadAndCache(Long id, String key) { Optional\<Product\> found = productMapper.findById(id);

 if (found.isEmpty()) { writeQuietly(key, NULL\_VALUE, NULL\_TTL); _// 空值缓存：防穿透_ throw notFound(id);

 } ProductResponse response = ProductResponse.from(found.get()); writeQuietly(key, toJson(response), randomTtl()); _// 随机 TTL：防雪崩_ return response;

}

private ProductResponse fromCache(Long id, String key, String cached) { if (NULL\_VALUE.equals(cached)) {

 throw notFound(id); _// 命中空值：直接 404_ }

 try { return objectMapper.readValue(cached, ProductResponse.class); } catch (JsonProcessingException ex) { _// 旧格式或损坏：当作未命中_ log.warn("bad cache value, evict it, key={}, error={}",

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

 key, ex.getOriginalMessage()); deleteQuietly(key);

 return loadFromDbLimited(id); }

}

### 一次请求最多经过这些关卡：Controller 的 @Positive 校验（45.7.2）；Redis 故障时限流查库 （45.13.2）；命中空值直接 404（45.7.3）；未命中时互斥重建，抢到锁的请求双重检查后查库 （45.8.2）；查不到写入 2 分钟的空值，查到写入随机 TTL 的 JSON（45.9.2）。还有两个细节：

- **写缓存失败不影响返回**。 writeQuietly 捕获 DataAccessException 只记 WARN：数据已经从数据库拿到 了，缓存写不进去只是下次再查一次。
- **读到无法解析的缓存当作未命中**。类结构调整后可能读到旧格式的 JSON（第 44 章面试题 Q13），删除 它并直接查库，而不是让接口报 500。

### 修改走 45.4.2 节的路径： update 在事务中更新数据库并发布 ProductChangedEvent ，监听器在提交后删除

### 缓存并广播。

## 45.14.3 用 Mockito 验证每个分支

### 本机没有 Redis， ProductServiceTest 把 StringRedisTemplate 、 ValueOperations 、 RedisLock 都换成模 拟对象，逐个验证分支。最关键的两个测试：

**src/test/java/com/example/minimall/service/ProductServiceTest.java（节选）** **Java**

@Test void missLoadsFromDbAndBackfillsWithRandomTtl() {

 when(ops.get(KEY)).thenReturn(null); _// 未命中，双重检查仍为空_ when(redisLock.tryLock(LOCK\_KEY, Duration.ofSeconds(10))).thenReturn("token-1"); when(productMapper.findById(15L)).thenReturn(Optional.of(product()));

 ProductResponse result = service.getById(15L);

 assertThat(result.price()).isEqualByComparingTo("459.00"); ArgumentCaptor\<String\> json = ArgumentCaptor.forClass(String.class);

 ArgumentCaptor\<Duration\> ttl = ArgumentCaptor.forClass(Duration.class); verify(ops).set(eq(KEY), json.capture(), ttl.capture());

 assertThat(json.getValue()).contains("\\"id\\":15").doesNotContain("@class"); assertThat(ttl.getValue())

 .isBetween(Duration.ofMinutes(30), Duration.ofMinutes(35)); verify(redisLock).unlock(LOCK\_KEY, "token-1"); _// 用完一定释放_ }

@Test void loserWaitsThenReadsTheRebuiltValue() throws Exception {

 String json = objectMapper.writeValueAsString(response()); when(ops.get(KEY)).thenReturn(null, json); _// 等一轮后缓存已就绪_ when(redisLock.tryLock(LOCK\_KEY, Duration.ofSeconds(10))).thenReturn(null);

 assertThat(service.getById(15L).id()).isEqualTo(15L);

 verify(redisLock, never()).unlock(anyString(), anyString()); _// 没加锁就不能解锁_ verifyNoInteractions(productMapper);

}

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 第一个测试同时验证了：写入的是不带 @class 的普通 JSON、TTL 落在 30～35 分钟之间、锁被释放。测试 打印出了实际写入的内容，运行结果：

\[backfill\] SET minimall:product:15 {"id":15,"categoryId":5,"merchantId":4, "name":"机械键盘 K87 红轴","description":"87 键，热插拔","price":459.00,"stock":80,

"status":"ON\_SALE","createdAt":"2025-11-23T13:00:00"} EX 2048

（长行已折行。）JSON 的格式与第 44 章 44.15.4 节 Spring MVC 输出的接口 JSON 一致，TTL 为 2048 秒，即 30 分钟加 248 秒的随机偏移（随机值，每次运行不同）。其余测试覆盖了：命中时不查库、不加 锁；命中空值直接 404；查不到时写入 2 分钟空值；拿到锁后双重检查命中；等待超时后限流查库；Redis 故障时直接查库；降级许可耗尽时返回 503；缓存值损坏时删除并查库； update 先写库再发事件；随机 TTL 的分布。整个工程运行 mvn test ，运行结果（节选，长行已折行）：

\[INFO\] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.253 s -- in com.example.minimall.lua.LuaScriptTest

... \[INFO\] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.408 s

 -- in com.example.minimall.service.ProductServiceTest \[INFO\] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.610 s

 -- in com.example.minimall.service.ProductUpdateAfterCommitTest ...

\[INFO\] Tests run: 75, Failures: 0, Errors: 0, Skipped: 0 \[INFO\] BUILD SUCCESS

## 45.14.4 库存预扣：Lua 脚本 ADVANCED

### 大促时，热门商品的下单请求远多于库存。如果每个请求都进入数据库事务，用条件更新去“试一试”，绝大

多数请求只是在行锁上排队、然后失败。**库存预扣**的思路是：活动开始前把库存同步到 Redis，下单时先在 Redis 里扣减，扣不到的请求立即返回“库存不足”，只有扣到的请求才进入数据库。 为什么不直接用 DECRBY ？它会把库存扣成负数，扣完之后还得判断、再加回去，两步之间别的请求会看到负 数。“判断够不够”和“扣减”必须在一个原子操作里完成：

**src/main/resources/lua/stock\_reserve.lua** **Lua**

_-- 预扣库存：KEYS\[1\] 库存 key，ARGV\[1\] 扣减数量_ _-- 返回 1 扣减成功；0 库存不足；-1 库存未预热（key 不存在）_

local stock = tonumber(redis.call('GET', KEYS\[1\])) if stock == nil then

 return -1 end

local quantity = tonumber(ARGV\[1\]) if stock \< quantity then

 return 0 end

redis.call('DECRBY', KEYS\[1\], quantity) return 1

### 逐行解释： redis.call('GET', ...) 在 key 不存在时返回 false ， tonumber(false) 得到 nil ，于是返回

### -1，表示还没预热，调用方不能把它当成“卖完了”； tonumber(ARGV\[1\]) 把字符串参数转成数字；库存不够 时返回 0，不做任何修改；够的话 DECRBY 扣减并返回 1。三种返回值在 Java 中翻译成枚举：

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**src/main/java/com/example/minimall/service/StockReservationService.java（节选）** **Java**

public ReserveResult reserve(Long productId, int quantity) { Long code = redis.execute(RESERVE\_SCRIPT,

 List.of(RedisKeys.productStock(productId)), String.valueOf(quantity)); if (code == null) {

 throw new IllegalStateException("stock script returned null, id=" + productId); }

 return switch (code.intValue()) { case 1 -\> ReserveResult.RESERVED;

 case 0 -\> ReserveResult.INSUFFICIENT; case -1 -\> ReserveResult.NOT\_WARMED\_UP;

 default -\> throw new IllegalStateException("unexpected script result: " + code); };

}

### 用 LuaJ 执行：未预热时预扣 1 件，库存设为 2 后依次预扣 1 件、2 件、1 件、1 件，运行结果：

\[reserve\] not warmed=-1, 1 of 2=1, 2 of 1=0, 1 of 1=1, 1 of 0=0, stock=0

### 库存只剩 1 件时要 2 件被拒绝，库存原样保留；最后库存停在 0，永远不会变成负数。完整的下单流程如

### 下：

### 下单请求 OrderService Redis MySQL

### 下单 5 号商品 1 件

### stock\_reserve.lua

### alt \[返回 0：库存不足\]

### 0

### 409，不进入数据库

### \[返回 1：预扣成功\]

### 1

### 事务：条件扣减 stock 并写订单

### 影响行数 1，提交

### 201 下单成功

### 数据库失败时 INCRBY 归还预扣的库存

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 两点必须牢记：MySQL 的条件更新仍然是最终的扣减，Redis 只是挡在前面的筛子；Redis 中的库存可能因 为宕机、主从切换或归还失败而与数据库不一致，所以要有定时对账，以数据库为准修正 Redis。第 60 章的 秒杀系统设计会继续展开。

### 45.15 多级缓存：Caffeine + Redis ADVANCED

## 45.15.1 为什么 Redis 前面还要一层

Redis 已经很快，但每次访问仍是一次网络往返（0.2～0.5 毫秒），而 JVM 内的一次 Map 查询只要几十纳 秒。更重要的是第 44 章 44.10.4 节的**热 key**：秒杀商品的详情缓存位于 Redis 集群的某一个节点上，所有实 例的请求都打到这个节点，加节点也分摊不了。在每个实例里再放一层**本地缓存（Local Cache）**，热点数据 大多在本地就命中了：

### 一级缓存 Caffeine 每个实例一份，进程内访问，容量 1 万、只存 30 秒

### 二级缓存 Redis 所有实例共享，30 分钟 + 随机偏移

### MySQL 真相来源，只承担两级缓存都未命中的请求

### Caffeine 是 Java 生态中性能最好的本地缓存库之一，Spring Boot 管理了它的版本。第 9 章用 `LinkedHashMap` 实现过一个 LRU 缓存，Caffeine 相比之下支持并发访问、过期时间、容量上限和更好的淘汰 算法。

## 45.15.2 实现：LocalProductCache

`src/main/java/com/example/minimall/cache/LocalProductCache.java`**（省略**`  import  `**与**`  stats  `**方法）** **Java**

` /**  `_一级缓存：每个实例_`  JVM  `_内的_`  Caffeine `_；未命中再走_`  Redis  `_与_`  MySQL */ ` `@Component`

```
public class LocalProductCache implements MessageListener {
    private static final Logger log = LoggerFactory.getLogger(LocalProductCache.class);
```

 `private` `final` `Cache<Long, ProductResponse> local = Caffeine.newBuilder()` `             .maximumSize(10_000 `) ` //  `_容量上限，超过后自动淘汰_

`             .expireAfterWrite(Duration.ofSeconds(30))     `` //  `_只放_`  30  `_秒：漏收广播时的兜底_ `             .recordStats()                                `` //  `_记录命中率等统计_

```
            .build();
    private final ProductService productService;
    public LocalProductCache(ProductService productService) {        this.productService = productService;
    }
```

 `public` `ProductResponse` `get(Long id) {` ` //  `_同一个_`  key  `_并发未命中时，只有一个线程执行加载，其他线程等待它的结果_

```
        return local.get(id, productService::getById);    }
```

 ` /**  `_收到“商品已修改”的广播：清理本实例中的副本_`  */ `

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

 @Override public void onMessage(Message message, byte\[\] pattern) {

 Long id = Long.valueOf(new String(message.getBody(), StandardCharsets.UTF\_8)); local.invalidate(id);

 log.debug("local cache invalidated, productId={}", id); }

}

ProductController.getById 调用的就是 localProductCache.get(id) 。 local.get(id, loader) 未命中时调 用 productService.getById ，它内部再走 Redis 和 MySQL；加载抛出的异常（例如 404 的 BusinessException ）原样抛给调用方，不会被缓存。Caffeine 保证同一个 key 的加载函数同一时刻只执行 一次：测试中 20 个线程同时请求同一个商品，加载函数耗时 100 毫秒，运行结果：

\[caffeine\] 20 concurrent gets -\> loads=1, stats=CacheStats{hitCount=19, missCount=1, loadSuccessCount=1, loadFailureCount=0, totalLoadTime=102876100, evictionCount=0,

evictionWeight=0}

### 20 个请求只加载了一次，其余 19 个等待同一个结果。这正是 45.5.5 节所说的：本地缓存天然具备“单实例 内防击穿”的能力。

## 45.15.3 本地缓存的一致性

### 多级缓存最大的麻烦是：N 个实例就有 N 份副本。45.4.2 节的监听器删除了 Redis 中的缓存，但各实例本地 的那份还在。本章用两道防线：

1. **广播失效**。监听器删除 Redis 缓存之后，执行 convertAndSend("minimall:channel:product-changed",

### "15") ；每个实例都通过 RedisMessageListenerContainer 订阅这个频道，收到消息就 invalidate 本地 副本。测试中先连续读取两次（第二次命中本地缓存），再模拟收到一条广播，第三次读取时重新加载了 数据。

2. **短 TTL 兜底**。Pub/Sub 是“发完即忘”的（第 44 章 44.14.4 节），实例与 Redis 断线期间的消息会丢

### 失，所以本地缓存只保存 30 秒，这也是本地副本最长的不一致时间。需要可靠通知时，可以改用 RabbitMQ 的广播交换机（第 46 章）。

### 订阅的配置只有几行：

**src/main/java/com/example/minimall/config/RedisListenerConfig.java（节选）** **Java**

@Bean public RedisMessageListenerContainer redisMessageListenerContainer(

 RedisConnectionFactory connectionFactory, LocalProductCache localCache) { RedisMessageListenerContainer container = new RedisMessageListenerContainer();

 container.setConnectionFactory(connectionFactory); container.addMessageListener(localCache,

 new ChannelTopic(RedisKeys.PRODUCT\_CHANGED\_CHANNEL)); return container;

}

### 常见错误 修改了从本地缓存取出的对象

### 错误写法：本地缓存里存的是可变对象，例如 List\<String\> 的标签列表；某个调用方拿到之后，为了 自己的展示需要顺手 add 了一项。

### 后果：本地缓存返回的是同一个对象的引用，而不是副本（Redis 每次都反序列化出新对象，所以没有 这个问题）。测试中第一个调用方往列表里加了“限时特价”，运行结果：

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战 `[pollute] second reader sees: [`机械键盘, 热插拔, 限时特价\]

之后所有读取这个商品的请求都看到了不属于自己的数据，这正是第 5 章预告的“缓存被污染”。 **正确写法**：放进本地缓存的对象应当不可变。 `ProductResponse` 是 record，字段不可重新赋值；含有集 合的值用 `List.copyOf` 构造（第 7、9 章）；调用方需要修改时，先复制一份再改。

**开发者思维** **什么时候不该加本地缓存？** 本地缓存让一致性问题从“一份副本”变成“N+1 份副本”，还要占用每个实例的堆内存。只有同时满 足这些条件时才值得引入：数据是热点、体积小、允许几十秒的延迟；Redis 的访问量或热 key 已经成 为瓶颈。普通商品、用户私有数据、要求“改完立刻生效”的数据，都不应该放进本地缓存。先用好 Redis，再按监控数据决定要不要加这一层。

### 45.16 本章练习

### 一、概念题

**练习 45-1**　Cache Aside 的写操作是“先更新数据库，再删除缓存”。请分别说明：为什么是删除而不是 更新缓存？为什么不是先删除缓存？在 `@Transactional` 方法中，“删除缓存”应该发生在什么时刻？ **练习 45-2**　判断下列情况分别属于缓存穿透、击穿还是雪崩，并各给出一种对策：（1）爬虫用递增的超大 ID 扫描 `/api/products/{id}` ；（2）首页秒杀商品的缓存在 10:00 整准时过期，此时并发最高；（3）凌晨 的预热任务把 5 万件商品写入缓存，TTL 统一为 1 小时；（4）Redis 主节点宕机，哨兵切换期间缓存不可 用。

**练习 45-3**　布隆过滤器为什么会误判？为什么不能删除元素？在 45.7 节的商品查询中，一次误判会造成什 么后果？

**练习 45-4**　一把合格的分布式锁需要满足哪些性质？下面三种写法分别违反了哪一条：（1） `SETNX` 之后再 执行 `EXPIRE` ；（2）锁的值固定为 `"1"` ，释放时直接 `DEL` ；（3）在 Java 中先 `GET` 比较令牌，相等再 `DEL` 。

### 二、代码阅读题

**练习 45-5**　指出下面代码中至少四个问题（ `ProductQueryService` 是一个普通的 `@Service` ，缓存配置同

45.5.4 节）。

**Java**

```
@Cacheable(cacheNames = "product", key = "#id")public ProductResponse detail(Long id) {
    return productMapper.findById(id).map(ProductResponse::from).orElse(null);}
@Cacheable(cacheNames = "product", key = "#id")public List<String> tags(Long id) {
    return productMapper.findTags(id).stream().toList();}
public ProductResponse detailForAdmin(Long id) {
```

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战 return this.detail(id);

}

**练习 45-6**　下面的改价方法在并发读取下会留下脏数据。请说出两个原因，并写出修正后的写法。

**Java**

@Transactional public void changePrice(Long id, BigDecimal price) {

 redis.delete(RedisKeys.productDetail(id)); _// 先把旧缓存删掉_ productMapper.updatePrice(id, price);

 auditLogMapper.insert(new AuditLog("change-price", id)); }

**练习 45-7**　用 45.12.2 节的 sliding\_window.lua 限流，窗口 1000 毫秒、上限 2 次。在 t = 0、400、 800、1000、1500 毫秒各请求一次，写出每次的结果，以及最后 ZSet 中剩下哪些成员。

### 三、编程练习

**练习 45-8**　把 CategoryService.findAll() 改为手写的 Cache Aside：使用 StringRedisTemplate 与 ObjectMapper ，key 为 minimall:category:list ，TTL 为 1 小时加 0～5 分钟的随机偏移；分类改名的事务 提交之后删除这个 key。

**练习 45-9**　用 RedisRateLimiter 为登录接口增加限制：同一用户名 15 分钟内最多失败 5 次，超过后返回 429 TOO\_MANY\_REQUESTS ，并在响应头 Retry-After 中给出剩余秒数。登录成功后清除失败计数。 **练习 45-10**　实现第 29 章预告的分布式锁注解 @DistributedLock(key = "...") ：切面用 SpEL 从方法参数 计算锁的 key，用 Redisson 的 tryLock(0, TimeUnit.SECONDS) 加锁，拿不到锁时抛出 DUPLICATE\_REQUEST ；切面必须位于事务的外层。

### 四、调试练习

**练习 45-11**　运营 09:59 在群里提前分享了 31 号商品的链接，10:00 才在后台点击“发布”创建商品。部 分用户 10:00～10:02 打开链接仍看到“商品不存在”，之后恢复正常。日志中有：

WARN c.e.m.exception.GlobalExceptionHandler : business error, code=PRODUCT\_NOT\_FOUND, message=商品不存在：id=31

请找出原因并修复。 **练习 45-12**　库存对账任务改用 Redisson 后，偶尔仍会两个实例同时执行，并且执行结束时报错。代码与 报错如下，请解释两个现象并修复。

**Java**

RLock lock = redisson.getLock(RedisKeys.jobLock("stock-reconcile")); if (lock.tryLock(3, 10, TimeUnit.SECONDS)) {

 try { reconcile(); _// 数据多时需要 25 秒_

 } finally { lock.unlock();

 } }

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

```
java.lang.IllegalMonitorStateException: attempt to unlock lock, not locked by current    thread by node id: ...
```

**练习 45-13**　测试环境的 Redis 维护重启了 2 分钟，这期间所有带 `@Cacheable` 的接口都返回 500，而手写 缓存的商品详情接口正常。日志中有 `RedisConnectionFailureException: Unable to connect to Redis` 。请 解释原因并给出修复。

### 五、实践任务

**练习 45-14**　用 Docker 启动 `redis:7.4` 并运行本章工程。在 redis-cli 中执行 `MONITOR` ，依次请求两次 `GET /api/products/15` 、一次 `PUT /api/products/15` 、再一次 `GET` ，记录并解释看到的命令序列。 （ `MONITOR` 会严重影响性能，只在本地使用。）

**练习 45-15**　把第 42 章的“角色 → 权限”缓存改造成本章的标准写法：空字符串表示“没有权限”、随机 TTL、修改角色权限的事务提交后删除并广播；用 Mockito 测试命中、未命中、空值与删除四个分支。

### 45.17 迷你项目：秒杀简化版

### 需求

MiniMall 要在 3 月 15 日 10:00 限量发售 8 台“折叠屏 Fold 2”（5 号商品，库存 8），每人限购一台。预 计瞬间会有上万次请求。目标是：不超卖、一人一单、恶意刷接口的请求被限流、数据库只承受“抢到资格” 的那几个请求。

### 功能清单

| **接口** | **规则** | **结果** |
| --- | --- | --- |
| `POST/api/admin/seckill/{productId}/warm-up` | 活动开始前把 MySQL 库存写入 Redis，清空已购用户 | 204 |
| `POST/api/seckill/{productId`} ，请求头 `X-User-Id` | 限流 → Lua 判断资格并预扣→ 异步创建订单 | 202 `{"orderNo":"...","status":"QUEUED"}` |
| 失败情况 | 太频繁 / 售罄 / 重复购买 /未开始 / 排队已满 | 429 `TOO_MANY_REQUESTS` / 409 `INSUFFICIENT_STOCK` / 409`DUPLICATE_REQUEST` / 409 `SECKILL_NOT_STARTED` （本章新增）/ 503 |

整个请求链路是一个层层收窄的漏斗：

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 上万次请求

每个用户 10 秒内最多 5 次（固定窗口限流）

通过限流

### Lua 脚本

活动是否开始、是否买过、库存是否充足，判断并预扣，一次原子完成

只有 8 个请求拿到资格

### 内存队列

立即返回 202 与订单号；学完第 46、47 章可换成 RabbitMQ

后台线程逐个处理

### MySQL 事务

条件扣减库存 + 写订单；唯一索引保证一人一单

## 技术要求

- 秒杀的库存与已购用户放在 Redis： minimall:seckill:{5}:stock （String）与 minimall:seckill: {5}:buyers （Set）。 {5} 是哈希标签（第 44 章 44.13.3 节），保证集群模式下脚本访问的两个 key 在 同一个槽。
- 判断与预扣必须在一个 Lua 脚本中完成；订单创建失败时用另一个脚本归还资格，重复调用也只归还一

### 次。

- 订单表是本项目专用的简化表， (user\_id, product\_id) 唯一索引是一人一单的最后一道防线：

**SQL**

CREATE TABLE seckill\_orders (

|  id BIGINT | NOT NULL AUTO\_INCREMENT PRIMARY KEY, |
| --- | --- |
|  order\_no VARCHAR(32)  | NOT NULL, |
|  user\_id BIGINT | NOT NULL, |
|  product\_id BIGINT | NOT NULL, |
|  created\_at DATETIME  | NOT NULL DEFAULT CURRENT\_TIMESTAMP, |

 UNIQUE KEY uk\_seckill\_orders\_order\_no (order\_no), UNIQUE KEY uk\_seckill\_orders\_user\_product (user\_id, product\_id)

);

### 作者在 MySQL 8.4 上为用户 7 插入第二条 5 号商品的订单，运行结果（长行已折行）：

ERROR 1062 (23000) at line 1: Duplicate entry '7-5' for key 'seckill\_orders.uk\_seckill\_orders\_user\_product'

- 订单号沿用本书约定的 23 位格式（第 39 章的 OrderNoGenerator ）；创建订单的方法放在独立的 Bean 中， @Transactional 才能生效。
- 用 Mockito 覆盖每个分支，用 LuaJ 执行两个 Lua 脚本。

## 关键实现

**src/main/resources/lua/seckill.lua** **Lua**

_-- 秒杀资格：KEYS\[1\] 库存 key，KEYS\[2\] 已购用户集合，ARGV\[1\] 用户 ID_ _-- 返回 0 成功；1 库存不足；2 重复购买；3 活动未开始（库存未预热）_

local stock = tonumber(redis.call('GET', KEYS\[1\])) if stock == nil then

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

 return 3 end

if redis.call('SISMEMBER', KEYS\[2\], ARGV\[1\]) == 1 then return 2

end if stock \<= 0 then

 return 1 end

redis.call('DECR', KEYS\[1\]) redis.call('SADD', KEYS\[2\], ARGV\[1\])

return 0

### 先判断“是否买过”再判断库存，已经买到的用户再次点击时得到的是“每人限购一件”，提示更准确。 DECR 与 SADD 在同一个脚本里，不会出现“扣了库存却没记下用户”的中间状态。 SeckillService.purchase 的主干：

**src/main/java/com/example/minimall/seckill/SeckillService.java（节选）** **Java**

public SeckillResponse purchase(Long userId, Long productId) { _// ① 限流：同一用户一个窗口内最多 rateLimit 次，挡住脚本刷接口_ String limitKey = RedisKeys.rateLimit("seckill", userId.toString()); if (!rateLimiter.tryAcquireFixed(limitKey, rateLimit, rateWindow)) { throw new BusinessException(ErrorCode.TOO\_MANY\_REQUESTS); }

 _// ② Lua：活动是否开始、是否买过、库存是否充足，判断并预扣，一次原子完成_ Long code = redis.execute(SECKILL\_SCRIPT, keys(productId), userId.toString()); switch (code == null ? -1 : code.intValue()) {

| case | 0 -\> { }  |  |  | _// 抢到资格_ |
| --- | --- | --- | --- | --- |
| case | 1 |  -\> throw | new | BusinessException(ErrorCode.INSUFFICIENT\_STOCK, "已售罄"); |
| case | 2 |  -\> throw | new | BusinessException(ErrorCode.DUPLICATE\_REQUEST, "每人限购一件"); |
| case | 3 |  -\> throw | new | BusinessException(ErrorCode.SECKILL\_NOT\_STARTED); |
| default |  |  -\> throw | new | IllegalStateException("unexpected seckill result: " + code); |

 }

 _// ③ 异步创建订单：立即返回订单号，由后台线程写数据库_ SeckillOrderTask task = new SeckillOrderTask(OrderNoGenerator.next(clock), userId, productId);

 try { orderExecutor.execute(() -\> createOrder(task));

 } catch (RejectedExecutionException ex) { _// 队列满：归还资格_ rollback(task);

 throw new BusinessException(ErrorCode.SERVICE\_UNAVAILABLE, "排队人数过多，请稍后重试");

 } return new SeckillResponse(task.orderNo(), "QUEUED");

}

后台线程中的 createOrder 调用 SeckillOrderCreator.create （一个事务： decreaseStock(productId, 1) 返回 0 就抛出库存不足，否则写入 seckill\_orders ），并按失败原因区别处理 Redis 中的资格：唯一索引冲 突说明这个用户在数据库里已经有订单（例如 Redis 数据丢失后又放行了一次），只归还库存；MySQL 库存 先于 Redis 耗尽，说明两边数据不一致，不归还并告警对账；数据库不可用等其他故障，用回滚脚本完整归 还，让用户可以重试。用 LuaJ 执行两个脚本，库存预热为 1，运行结果：

\[seckill\] not started=3, user7=0, user7 again=2, user8=1, stock=0, buyers=\[7\] \[rollback\] first=1, second=0, stock=1, buyers=\[\]

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 实现步骤提示

1. 在第 44 章工程的基础上加入 MyBatis、MySQL 驱动与本章的 `RedisKeys` 、 `RedisRateLimiter` ；在练习 库中执行上面的建表语句。
2. 编写两个 Lua 脚本，先用 LuaJ 测试覆盖“未开始、成功、重复、售罄、回滚两次”这些分支。
3. 编写 `SeckillOrderCreator` （事务）与 `SeckillService` （限流、脚本、投递任务），把订单线程池定义 为有界队列的 `ThreadPoolExecutor` 。
4. 编写 `SeckillController` ，用 `@WebMvcTest` 验证 202、400、409、429 的映射。
5. 启动 Redis 与应用，预热后用多个用户 ID 并发请求，检查 Redis 与 MySQL 中的结果。参考实现见配套 源码。

### 验收标准

- `mvn test` 全部通过，不需要 Redis 与 MySQL。
- 预热后，100 个不同用户并发抢购 8 件库存：恰好 8 个请求得到 202， `seckill_orders` 中恰好 8 行，

`products.stock` 为 0，Redis 中库存为 0、已购集合有 8 个成员。

- 同一用户重复请求得到 409 `DUPLICATE_REQUEST` ；10 秒内第 6 次请求得到 429；未预热时得到 409 `SECKILL_NOT_STARTED` 。
- 在订单线程中模拟一次数据库故障，对应用户的资格被归还，库存回到正确的数量。

### 扩展挑战

1. 增加 `GET /api/seckill/orders/{orderNo}` 查询排队结果（排队中、成功、失败），思考结果存在哪里、

存多久。

2. 用 Redisson 的 `RRateLimiter` （令牌桶）替换固定窗口，并比较两者在边界时刻的表现。
3. 学完第 46、47 章后，把内存队列换成 RabbitMQ，保证应用重启时已受理的请求不会丢失。
4. 写一个定时对账任务，比较 Redis 中的预扣数量与 `seckill_orders` 的行数，发现不一致时告警。

### 45.18 面试题

### 初级 Beginner

**Q1. 为什么要在 MySQL 前面加 Redis 缓存？什么数据适合缓存？**

**参考答案：** 数据库是最难扩容的组件，而大量读请求反复查询同样的热点数据。把这些数据的副本放进内存 中、所有实例共享的 Redis，大部分请求在亚毫秒内命中，数据库只承担未命中的部分，命中率 95% 时数据 库压力约降到二十分之一。适合缓存的数据：读多写少、能容忍短暂不一致、查询代价高、访问集中、数据量 可控，例如商品详情、分类、权限。不适合：余额、支付状态这类强一致数据，写多读少的数据，以及命中率 很低的个性化数据。缓存是副本，数据库才是真相来源；慢 SQL 应先优化，不能用缓存掩盖。 **考察点：** 是否理解缓存的收益来自命中率，能否说出“该不该缓存”的判断标准。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**Q2. 什么是 Cache Aside？读写流程是怎样的？** **参考答案：** 旁路缓存，由应用代码自己维护缓存。读：先查缓存，命中直接返回；未命中查数据库，把结果 写回缓存并设置 TTL。写：先更新数据库，再删除缓存，下一次读取时重建。删除应放在事务提交之后，例如 用 `@TransactionalEventListener(AFTER_COMMIT)` 或 Spring Cache 的 `transactionAware()` 。Redis 不认识 数据库的表结构，无法替应用读穿或写穿，所以 Redis + MySQL 的组合基本都用 Cache Aside。 **考察点：** 读写两条路径是否完整，是否知道删除的时机与事务有关。

**Q3. 缓存穿透、击穿、雪崩分别是什么？怎么解决？** **参考答案：** 穿透：查询数据库中不存在的数据，缓存无从回填，每次都打到数据库，常见于恶意的随机 ID； 对策是参数校验、缓存空值（短 TTL）、布隆过滤器、按 IP 限流。击穿：一个热点 key 过期或被删除的瞬 间，大量并发请求同时查库；对策是互斥锁重建（只让一个请求查库，其余等待后读缓存）、逻辑过期（返回 旧值、异步重建）、热点数据不过期。雪崩：大量 key 同时过期或 Redis 整体宕机；对策是随机 TTL、多级 缓存、Redis 高可用、限流降级、提前预热。区分三者看两点：数据存不存在，涉及一个还是大量 key。 **考察点：** 概念能否准确区分，对策是否和成因对应，而不是背一串名词。

### 中级 Intermediate

**Q4. 更新数据时，为什么删除缓存而不是更新缓存？为什么先更新数据库再删缓存？这样就一定一致吗？** **参考答案：** 不更新缓存的原因：两个并发写请求“写库、写缓存”的两步可能交错，缓存最终留下较旧的 值；写多读少时每次更新都重建缓存是浪费；缓存值可能由多张表拼成，写路径很难拼出同样的结果。不先删 缓存的原因：删除之后、数据库更新提交之前，读请求会把旧值回填进缓存，并且一直留到 TTL 到期，这个 窗口等于一次数据库更新的耗时，概率很高。先改库再删也不是绝对一致：缓存恰好过期时，读请求查到旧值 后被耽搁，回填落在删除之后，仍会留下脏数据；删除可能失败；读从库时有主从延迟。这些情况概率低，靠 延迟双删、重试和 TTL 兜底。

**考察点：** 能否用并发时序把原因讲清楚，是否知道 Cache Aside 剩余的不一致场景。

**Q5. 如何保证缓存与数据库的一致性？** **参考答案：** 先明确目标：两个系统没有共同的事务，只能做到最终一致，并控制不一致窗口的长短。基础做 法是事务提交后删除缓存，所有缓存设置 TTL 兜底。在此基础上按需增强：延迟双删，在删除之后再延迟删 除一次，清掉窗口内被回填的旧值，适合读写分离有主从延迟的场景；删除失败时通过消息队列重试；订阅 binlog（Canal、Debezium），由独立的消费者根据数据变更删除缓存，业务代码与缓存解耦，也能捕获其 他渠道的修改。对强一致的环节（下单、扣款）不读缓存，直接以数据库为准。

**考察点：** 是否认识到“强一致缓存”不现实，能否按数据分级给出可落地的方案。

**Q6. @Cacheable 的原理是什么？哪些情况下会不生效？** **参考答案：** `@EnableCaching` 让 Spring 为带缓存注解的 Bean 创建代理，调用经过 `CacheInterceptor` ：用 SpEL 计算 key，从 `CacheManager` 取出对应的 `Cache` 查询，命中就直接返回，不执行方法；未命中执行方法 并写入缓存。 `RedisCacheManager` 负责 key 前缀、序列化与 TTL。不生效的情况与 `@Transactional` 相同：同 类内部的 `this` 自调用、方法是 `private` / `final` / `static` 、对象不是 Spring 管理的 Bean、缺少

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

`@EnableCaching` 。此外还有配置层面的问题：两个方法共用缓存名和 key 导致 `ClassCastException` ；序列化 器不写类型信息时读回 `LinkedHashMap` ；默认配置使用 JDK 序列化、永不过期， `allEntries = true` 清空时 用的是 `KEYS` ； `sync = true` 在默认的 `RedisCacheManager` 上并不能阻止并发加载（作者在 Spring Data Redis 3.5 上实测）。

**考察点：** 是否理解注解背后的代理机制，以及在真实项目中踩过哪些坑。

**Q7. 如何用 Redis 实现分布式锁？需要注意什么？** **参考答案：** 加锁用一条命令 ` SET key  `唯一令牌`  NX PX  `过期时间 ： `NX` 保证互斥，过期时间保证持有者崩溃后 不会死锁，两者必须原子，不能拆成 `SETNX` + `EXPIRE` 。令牌每次加锁唯一生成，释放时用 Lua 脚本“GET 比较令牌，相等才 DEL”，防止删掉别人的锁，比较与删除必须原子。业务时长不确定时需要续期（看门 狗），续期同样要校验持有者。使用时把 `unlock` 放在 `finally` 中，只有加锁成功才释放；锁的范围要包住 事务；生产中通常直接使用 Redisson 的 `RLock` ，它提供可重入、等待通知和看门狗。

**考察点：** 能否说出每一步“为什么”，尤其是唯一值与 Lua 释放、过期与续期。

**Q8. Redisson 的看门狗是什么？Redis 分布式锁绝对可靠吗？** **参考答案：** 不指定租期加锁时，Redisson 默认把锁设为 30 秒，并启动后台任务每 10 秒检查一次，持有者 仍在就续期到 30 秒；进程崩溃后续期停止，锁自然过期。指定了 `leaseTime` 就不会续期。锁本身是一个 Hash，field 为客户端 UUID 加线程 ID，value 为重入次数。Redis 锁并不绝对可靠：主从复制是异步的，主 节点宕机前锁没同步到从节点，切换后别人能再次加锁；长时间 GC 停顿可能让锁在持有者不知情时过期。 Redlock 用多个独立主节点多数派加锁缓解单点问题，但仍依赖时间假设，存在争议。需要绝对正确时，应 使用防护令牌，或由数据库的条件更新、唯一约束兜底。

**考察点：** 是否理解看门狗的机制和关闭条件，能否客观说明 Redis 锁的边界。

### 实践 Practical

**Q9. 让你设计商品详情的缓存，你会怎么做？** **参考答案：** key 用 `minimall:product:{id}` ，String 存 JSON，用 `StringRedisTemplate` + `ObjectMapper` 显式转换。读：参数校验，查缓存；命中空值占位直接 404；未命中时对这个商品加互斥锁，抢到锁的请求双 重检查后查库，查不到写入 2 分钟的空值，查到写入“30 分钟 + 随机 0～5 分钟”的 TTL；没抢到锁的请求 短暂等待后重读，等待超时就限流查库。写：事务中更新数据库并发布事件，提交后删除缓存，必要时延迟双 删，删除失败记录告警。Redis 故障时降级查库，用信号量限制并发。极热商品可以再加 Caffeine 本地缓 存，通过 Pub/Sub 广播失效，本地只存几十秒。用 Mockito 覆盖每个分支，并监控命中率。 **考察点：** 能否把穿透、击穿、雪崩、一致性、降级这些点整合成一个完整方案。

**Q10. 如何用 Redis 实现限流？固定窗口和滑动窗口有什么区别？** **参考答案：** 固定窗口：key 中带上限流对象， `INCR` 计数，第一次计数时 `PEXPIRE` 设置窗口长度，两步放进 Lua 保证原子，计数超过上限就拒绝。缺点是窗口边界附近可能在很短时间内通过两倍的请求。滑动窗口：用 ZSet 记录每次请求的时间戳，每次先 `ZREMRANGEBYSCORE` 删除窗口外的记录，再 `ZCARD` 计数，未超限才 `ZADD` ，整个过程放在一个 Lua 脚本里；它没有边界问题，但每次请求占一个成员，上限很大时耗内存。也可 以用令牌桶（Redisson `RRateLimiter` ）。被限流时返回 429，并带上 `Retry-After` 。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**考察点：** 原子性、边界问题与内存代价的权衡。

**Q11. 秒杀场景中 Redis 起什么作用？如何防止超卖和一人多单？** **参考答案：** Redis 是挡在数据库前面的筛子：活动前把库存预热到 Redis；请求先限流，再执行一个 Lua 脚 本，在里面判断活动是否开始、用户是否在已购集合中、库存是否大于 0，满足条件才 `DECR` 库存并 `SADD` 用 户，判断与扣减原子完成，不会超卖。拿到资格的请求立即返回订单号，订单由后台（消息队列）异步创建。 数据库仍是最终保证：条件更新 `stock >= 1` 扣减库存， `(user_id, product_id)` 唯一索引保证一人一单。订 单创建失败时归还 Redis 中的资格，并定期对账。

**考察点：** 是否知道 Redis 只是加速与筛选，最终一致性仍由数据库约束保证。

### 场景 Scenario

**Q12. 如果 Redis 挂了，你的系统会怎样？怎么设计？** **参考答案：** 事前：哨兵或集群保证高可用，开启持久化，缓存与验证码等关键数据分实例部署，配置监控告 警。故障时：命令超时设为几百毫秒，避免 Lettuce 默认 60 秒拖垮线程池；连续失败时熔断，直接走降级； 按业务分级降级：缓存类数据查库，但每个实例用信号量限制并发，超出返回 503；浏览计数等附属功能跳 过；验证码、秒杀等依赖 Redis 正确性的功能返回 503；分布式锁保护的定时任务本次跳过。注解缓存配置 `LoggingCacheErrorHandler` ，把缓存异常当作未命中。恢复后预热热点数据、逐步放量，避免恢复瞬间的雪 崩。

**考察点：** 是否有“事前、事中、事后”的完整思路，是否知道降级必须配合限流。

**Q13. 线上反馈“商品改价后详情页还是旧价格”，你会怎么排查？** **参考答案：** 先确认现象：对比数据库与 Redis 中的值，查看 key 的 TTL，判断是正常的短暂窗口还是长期脏 数据；再确认是不是本地缓存或 CDN 的问题。然后检查写路径：这个改价入口有没有删除缓存，顺序是否 “先改库后删除”，删除是否在事务提交之后； `@TransactionalEventListener` 在没有事务时默认会跳过；日 志中有没有删除失败的记录；删除的 key 与读取的 key 是否一致。止血可以手动删除受影响的 key。修复后 统一修改入口、补测试，并评估是否需要延迟双删或 binlog 订阅。

**考察点：** 是否有从现象到根因的系统排查路径，能否联想到事务与事件的细节。

**Q14. 分布式锁、数据库乐观锁、唯一约束，你如何选择？** **参考答案：** 先问锁失效的后果。数据落在数据库时，优先用数据库机制保证正确性：扣库存用条件更新，并 发修改用 `version` 乐观锁，一人一单、防重复用唯一索引，它们由数据库保证，不存在锁过期、主从切换的 问题。分布式锁适合没有天然数据库约束、或者主要目的是减少重复劳动的场景：定时任务只在一个实例执 行、缓存重建互斥、调用外部系统前的串行化。高并发场景常把两者叠加：Redis 锁或 Lua 先挡住大部分并 发，数据库约束做最后兜底。

**考察点：** 是否理解“效率”与“正确性”的区别，能否根据失效后果选型。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 45.19 本章小结

- **分工**：MySQL 是真相来源，Redis 缓存是可以随时删除重建的副本。缓存读多写少、能容忍短暂不一 致、访问集中的数据；强一致的交易环节以数据库为准。缓存的效果取决于命中率。
- **Cache Aside**：读时先查缓存，未命中查库并带 TTL 回填；写时先更新数据库、再删除缓存。删除而不更 新，是为了避免并发写入的乱序与无谓的重建；不先删缓存，是为了避免读请求在更新前回填旧值；删除 必须在事务提交之后，否则其他连接看不到未提交的修改（演示程序的场景 C）。
- **TTL 与失效**：TTL 由业务能接受的延迟决定，是所有失效逻辑的兜底；主动失效用 `@TransactionalEventListener(AFTER_COMMIT)` ，没有事务的入口要加 `fallbackExecution = true` ；批量 失效优先精确删除，按模式删除要防止误删非缓存数据。
- **Spring Cache**： `@Cacheable` 、 `@CachePut` 、 `@CacheEvict` 基于代理与 `CacheInterceptor` ； `RedisCacheManager` 要显式配置 TTL、JSON 序列化、 `minimall:cache:` 前缀、不缓存 null、SCAN 清空 策略（默认是 `KEYS` ）、 `transactionAware()` 与容错的错误处理器。常见问题：自调用不生效、同名缓存 的 key 冲突、缺类型信息读回 `LinkedHashMap` 、 `toList()` 结果读不回来、 `sync = true` 对默认实现无 效。简单数据用注解，热点核心数据手写。
- **三大问题**：穿透用参数校验、空值缓存、布隆过滤器；击穿用互斥重建（双重检查、限时等待、超时兜 底）或逻辑过期；雪崩用随机 TTL、多级缓存、高可用、限流降级与预热。
- **一致性**：两个系统只能做到最终一致。Cache Aside 仍有小概率的回填竞争、删除失败与主从延迟；延迟 双删、消息重试、binlog 订阅逐步增强，TTL 永远兜底；强一致的环节不读缓存。
- **分布式锁**： ` SET key  `令牌`  NX PX ` 加锁，Lua 比较并删除释放，看门狗续期；生产用 Redisson `RLock` ，不 传 `leaseTime` 才有看门狗；锁要包住事务。主从切换、进程停顿会让 Redis 锁失效，正确性优先交给条 件更新、乐观锁和唯一约束，必要时用防护令牌。
- **限流与降级**：固定窗口（ `INCR` + `PEXPIRE` ）简单但有边界突刺，滑动窗口（ZSet）精确但耗内存；Redis 故障时短超时、熔断、按业务分级降级，降级查库必须限流。
- **实战**：商品详情集成了上述所有策略并用 Mockito 验证分支；Lua 预扣库存挡住注定失败的请求， MySQL 条件更新仍是最终扣减；Caffeine 本地缓存配合广播失效与短 TTL，存放的对象必须不可变。

**知识连接** **本章知识的后续应用**

- 第 46、47 章：fanout 广播（本地缓存的失效通知）、可靠投递、重试与幂等消费；学完后可以把 秒杀的内存队列换成 RabbitMQ，让缓存删除失败时可靠重试。
- 第 49 章：Testcontainers 可以启动真实的 `redis:7.4` ，用来为本章的 Lua 脚本、TTL 与锁编写集 成测试。
- 第 54 章：用 Micrometer 指标与告警观察缓存命中率、Redis 延迟与数据库 QPS；第 57 章：幂等 设计与定时任务的集群互斥；第 58 章：Resilience4j 熔断降级。
- 第 59、60 章：热点数据、读写分离与秒杀系统的整体设计；第 64 章：LearnHub 的课程缓存与登 录限流。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 45.20 掌握检查清单（Mastery Checklist）

我能画出 Cache Aside 的读写流程，并用并发时序图解释“删除而不更新”“先改库后删除”“提交后 再删除”三个决定。

我能为一类新数据判断该不该缓存，并给出 key、TTL 与主动失效的方案。 我能用 `@Cacheable` 、 `@CacheEvict` 和自定义的 `RedisCacheManager` 缓存数据，并排查自调用、key 冲

突、反序列化失败等问题。 我能说清穿透、击穿、雪崩的区别，并实现空值缓存、互斥重建、随机 TTL 与限流查库。 我能解释 Cache Aside 剩余的不一致场景，以及延迟双删、消息重试、binlog 订阅各自的适用范围。 我能写出 `SET NX PX` 加锁与 Lua 释放锁的完整代码，逐行解释脚本，并说明续期为什么也要校验持有

者。 我能正确使用 Redisson 的 `RLock` ，说出看门狗的工作方式与失效条件，并判断何时应改用乐观锁或唯一

约束。 我能用 Lua 实现固定窗口与滑动窗口限流，并解释两者的边界问题与内存代价。

我能为“Redis 挂了”设计超时、熔断、分级降级与恢复方案，并在面试中有条理地讲出来。 我能用 Mockito 验证缓存与锁的每个分支，用 LuaJ 或 Testcontainers 验证 Lua 脚本。

### 45.21 练习答案与解析

**练习 45-1 解答**　删除而不更新：两个并发写请求“写库、写缓存”的两步可以交错，缓存最终可能留下较旧 的值；写多读少时每次都重建缓存是浪费；缓存值往往由多张表拼成，写路径很难拼出完全一样的结果，而删 除只需要 key。不先删缓存：删除之后、数据库更新提交之前，读请求会把旧值回填并长期保留，这个窗口等 于一次数据库更新的耗时，概率很高。在 `@Transactional` 方法中，删除必须发生在事务提交之后，因为未提 交的修改对其他连接不可见（第 23 章 MVCC），事务内删除等价于“先删缓存后改库”，45.3.5 节的场景 C 复现了这一点。做法是发布事件并用 `@TransactionalEventListener(phase = AFTER_COMMIT)` 删除，或使用 `transactionAware()` 的缓存管理器。

**练习 45-2 解答**　（1）穿透：ID 在数据库中不存在。对策：参数校验，判断 ID 是否超过当前最大 ID，缓存 空值，按 IP 限流；规模很大时用布隆过滤器。（2）击穿：单个热点 key 在并发最高时过期。对策：互斥锁 重建，或改用逻辑过期并提前预热。（3）雪崩：大量 key 同时过期。对策：TTL 加随机偏移。（4）雪崩： Redis 整体不可用。对策：多级缓存、降级查库并限流、提升 Redis 的高可用。

**练习 45-3 解答**　误判的原因：查询的 k 个位可能都被其他元素置成了 1，于是一个从未加入的元素也被判 为“可能存在”。不能删除：一个位可能被多个元素共用，清零会让其他元素被判为“不存在”，造成漏判， 所以只能定期重建。在商品查询中，误判只意味着这个请求继续走空值缓存或数据库，多查一次而已；由于布 隆过滤器不会漏判，真实存在的商品永远不会被错误地返回 404。

**练习 45-4 解答**　性质：互斥；不会死锁（持有者崩溃也能释放）；谁加的锁谁来释放；最好还能可重入、能 等待，加解锁快速可靠。（1） `SETNX` 与 `EXPIRE` 之间崩溃会留下没有过期时间的锁，违反“不会死锁”，应 改为一条 `SET key token NX PX ms` 。（2）值固定为 `"1"` 无法区分持有者，锁过期后会删掉别人的锁，违反 “谁加谁解”。（3） `GET` 比较与 `DEL` 是两条命令，中间锁可能过期并被他人获得，同样会误删，必须用 Lua 脚本把两步合成一个原子操作。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

**练习 45-5 解答**　（1） detail 查不到时返回 null，而缓存禁止 null：默认错误处理器下抛出 IllegalArgumentException: Cache 'product' does not allow 'null' values ，配置了 LoggingCacheErrorHandler 时只记 WARN，但每次都查库，形成穿透。应抛出 PRODUCT\_NOT\_FOUND ，或加 unless = "#result == null" ，更好的是改用手写缓存的空值占位。（2） detail 与 tags 使用相同的缓存 名和 key，后调用的一方会读到另一方的值，抛出 ClassCastException ，应各用各的缓存名。（3） tags 返 回 stream().toList() ，写入时没有列表的类型信息，读取时报 SerializationException ，应返回 ArrayList 。（4） detailForAdmin 通过 this 调用 detail ，不经过代理，缓存不生效，应通过另一个 Bean 调用。

### 练习 45-6 解答　原因一：先删缓存后更新，删除与提交之间的读请求会把旧值回填。原因二：删除发生在事

### 务中，即使挪到更新之后，提交前其他连接仍看不到新值，效果一样。修正：

**Java**

@Transactional public void changePrice(Long id, BigDecimal price) {

 productMapper.updatePrice(id, price); _// ① 先更新数据库_ auditLogMapper.insert(new AuditLog("change-price", id));

 events.publishEvent(new ProductChangedEvent(id)); _// ② 提交后由监听器删除缓存_ }

### 监听器即 45.4.2 节的 ProductCacheEvictListener ；对主从延迟敏感的系统可以再开启延迟双删。

### 练习 45-7 解答　t=0：清理后为空，计数 0，放行，成员为 {0}。t=400：删除分数不超过 -600 的成员（没

有），计数 1，放行，{0, 400}。t=800：删除不超过 -200 的成员（没有），计数 2，达到上限，**拒绝**，且不 记录。t=1000：删除不超过 0 的成员，移除 0，计数 1，放行，{400, 1000}。t=1500：删除不超过 500 的 成员，移除 400，计数 1，放行。最后剩下 t=1000 和 t=1500 两次请求对应的成员。注意 t=800 被拒绝的 请求没有被写入，否则窗口会被拒绝的请求填满。

### 练习 45-8 解答　参考实现（配套源码 ch45snippets/CategoryListCache.java ，只参与编译）：

**Java**

public List\<CategoryResponse\> findAll() throws JsonProcessingException { String json = redis.opsForValue().get(KEY); _// minimall:category:list_

 if (json != null) { return objectMapper.readValue(json, LIST); _// 目标类型由代码决定_

 } List\<CategoryResponse\> all = categoryMapper.findAll().stream()

 .map(CategoryResponse::from).toList(); _// 不写类型信息，toList() 也无妨_ Duration ttl = Duration.ofHours(1)

 .plusSeconds(ThreadLocalRandom.current().nextLong(300)); redis.opsForValue().set(KEY, objectMapper.writeValueAsString(all), ttl);

 return all; }

@TransactionalEventListener(phase = TransactionPhase.AFTER\_COMMIT, fallbackExecution = true)

public void onCategoryChanged(CategoryChangedEvent event) { redis.delete(KEY);

}

### LIST 是 new TypeReference\<List\<CategoryResponse\>\>() { } ，告诉 Jackson 目标类型，JSON 中不需要 @class ，所以 toList() 不会再出问题； rename 在事务中发布 CategoryChangedEvent 。和 @Cacheable 版 本相比，代码多了，但序列化格式、TTL 与失效时机都由自己掌控。

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

### 练习 45-9 解答　参考实现（ ch45snippets/LoginAttemptService.java ）：

**Java**

public void checkAllowed(String username) { _// 校验密码之前调用_ String key = RedisKeys.rateLimit("login-fail", username);

 String failures = redis.opsForValue().get(key); if (failures != null && Long.parseLong(failures) \>= MAX\_FAILURES) { Long seconds = redis.getExpire(key, TimeUnit.SECONDS); _// TTL 命令_ throw new RetryLaterException(seconds == null \|\| seconds \< 0 ? WINDOW.toSeconds() : seconds);

 } }

public void onFailure(String username) { _// 密码错误时调用_ rateLimiter.tryAcquireFixed(RedisKeys.rateLimit("login-fail", username), MAX\_FAILURES, WINDOW);

}

public void onSuccess(String username) { _// 登录成功清零_ redis.delete(RedisKeys.rateLimit("login-fail", username));

}

RetryLaterException 继承 BusinessException ，错误码为 TOO\_MANY\_REQUESTS ，并携带剩余秒数；在 GlobalExceptionHandler 中为它单独写一个处理方法，在 ResponseEntity 上加 .header(HttpHeaders.RETRY\_AFTER, ...) 。计数复用固定窗口脚本，第一次失败时开始 15 分钟的窗口。按 用户名限流会被攻击者用来故意锁住别人的账号，所以还应按 IP 限流，并避免泄露“用户名是否存在”（第 43 章）。

### 练习 45-10 解答　参考实现（ ch45snippets/LockAspect.java ）：

**Java**

@Aspect @Component

@Order(Ordered.HIGHEST\_PRECEDENCE) _// 比事务拦截器（最低优先级）更靠外_ public class LockAspect {

 _// ……构造器注入 RedissonClient；parser 为 SpelExpressionParser，names 为参数名解析器_

 @Around("@annotation(distributedLock)") public Object lock(ProceedingJoinPoint pjp, DistributedLock distributedLock) throws Throwable {

 Method method = ((MethodSignature) pjp.getSignature()).getMethod(); EvaluationContext context =

 new MethodBasedEvaluationContext(null, method, pjp.getArgs(), names); String key = parser.parseExpression(distributedLock.key()) .getValue(context, String.class);

 RLock lock = redisson.getLock(key); if (!lock.tryLock(0, TimeUnit.SECONDS)) { _// 不等待，启用看门狗_ throw new BusinessException(ErrorCode.DUPLICATE\_REQUEST, "操作进行中，请勿重复提交");

 } try {

 return pjp.proceed(); _// 事务在这里面开始和提交_ } finally {

 lock.unlock(); }

 } }

Java 后端开发完整自学教材 · 第三卷（下） 第 45 章 Redis 实战

用法： `@DistributedLock(key = "'minimall:lock:stock:' + #productId")` 。 `MethodBasedEvaluationContext` 让 SpEL 能用参数名取值（依赖 `-parameters` ）； `@Order(Ordered.HIGHEST_PRECEDENCE)` 写在切面类上，使 锁位于事务拦截器之外，提交之后才释放（第 29 章 29.9.3 节）；工程需要 `spring-boot-starter-aop` 。 **练习 45-11 解答**　排查：数据库中商品存在，Redis 中 `GET minimall:product:31` 是空字符串， `TTL` 在 0～ 120 之间。原因：运营提前分享了链接，有人在商品创建之前点开， `ProductService` 查不到数据，按防穿透 的设计写入了 2 分钟的空值占位；新建商品时没有删除这个占位，于是直到占位过期前，所有人都命中“商 品不存在”。修复：新建商品的事务中同样发布 `ProductChangedEvent` ，提交后由监听器删除 `minimall:product:31` ；空值的 TTL 保持远短于正常数据。预防：所有会让“不存在”变成“存在”的写操作 （新建、恢复上架）都要删除空值占位，并为此写测试。

**练习 45-12 解答**　第一个现象： `tryLock(3, 10, SECONDS)` 指定了 10 秒的租期，看门狗不会启用，任务执 行 25 秒，第 10 秒锁就过期了，另一个实例随即加锁成功。第二个现象：任务结束时锁早已不属于当前线 程，Redisson 的 `unlock` 校验持有者失败，抛出 `IllegalMonitorStateException` 。修复：改为 `lock.tryLock(3, TimeUnit.SECONDS)` ，不传租期，由看门狗续期；释放前判断

`lock.isHeldByCurrentThread()` ，避免掩盖原本的业务异常；对账逻辑本身做成幂等的（先检查当天是否已对 账），即使锁失效也不会产生重复数据。

**练习 45-13 解答**　手写缓存的 `ProductService` 捕获了 `DataAccessException` 并降级查库；而 Spring Cache 默认的 `SimpleCacheErrorHandler` 会把缓存读写的异常直接抛给调用方，

`RedisConnectionFailureException` 一路传到全局异常处理器，所有 `@Cacheable` 接口都失败了。修复：在 `CachingConfigurer` 中返回 `LoggingCacheErrorHandler` （45.5.4 节），缓存异常只记 WARN、当作未命中； 同时确认 Redis 超时设置得足够短，否则每个请求都要先等超时；注解缓存降级后数据库压力会上升，读多 的接口要评估是否需要限流。

**练习 45-14 解答**　第一次 `GET` 请求：本地缓存未命中，进入 `ProductService` ，依次看到读取商品 key 的 `GET` 、带 `NX` 的 `SET` （加重建锁）、再一次 `GET` （双重检查）、带过期时间的 `SET` （回填 JSON），以及释 放锁的 `EVALSHA` （第一次可能先返回 `NOSCRIPT` ，Spring 随即改用 `EVAL` 发送脚本全文，第 44 章 44.14.3 节）。第二次 `GET` ：30 秒内由 Caffeine 本地缓存直接返回， `MONITOR` 中看不到任何命令，这正是多级缓存 的效果。 `PUT` ：事务提交后出现 `DEL minimall:product:15` 和 `PUBLISH minimall:channel:product-changed` `15` 。再次 `GET` ：本地副本已被广播清理，Redis 中也没有，又是一轮完整的重建。 `MONITOR` 中还会夹杂一些 与这几次请求无关的命令： `HotProductRefreshJob` 每分钟用 Redisson 锁刷新 5、15 号热点商品（加锁、解 锁脚本与 `SET minimall:product:hot:5` 等），Redisson 默认每 30 秒向自己的连接发送一次 `PING` ，分析时 把它们区分开。

**练习 45-15 解答**　要点：key 为 `minimall:perm:role:{roleCode}` ，值为逗号分隔的权限码，USER 这类没 有权限的角色缓存为 `""` （空值占位，防穿透）；TTL 为 30 分钟加随机偏移；修改角色权限的方法在事务中 发布 `RolePermissionChangedEvent` ，监听器提交后删除 key，并通过 `convertAndSend` 通知各实例清理本地 缓存。测试用 Mockito 模拟 `StringRedisTemplate` ：命中时不调用 `RoleMapper` ；未命中时查库并 `set(key,` `value, ttl)` ，断言 TTL 的范围；查到空列表时写入 `""` ；删除测试直接调用监听器方法，验证 `delete` 与 `convertAndSend` 的参数。与第 42 章相比，变化在于删除时机挪到了提交之后，并补上了随机 TTL 与广播。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

**PHASE 6 · MIDDLEWARE · 中间件**

## 第 46 章

# RabbitMQ 基础：消息队列模型与交换机

_Chapter 46 · RabbitMQ Fundamentals_

**本章学习目标**

- 用同步调用的代码与时序图解释“慢、耦合、失败传播”三个问题，说出消息队列的三大作用、引入 它的代价，并判断一个需求该不该用消息队列。
- 画出 AMQP 模型：Producer → Exchange →（Binding / Routing Key）→ Queue → Consumer，解释 Connection、Channel、Virtual Host、Broker 与默认交换机各自的职责。
- 用 Docker 启动 RabbitMQ 4.1，熟练使用管理界面、 `rabbitmqctl` 与 HTTP API 观察交换机、队 列、绑定、连接和消息。
- 比较 Direct、Fanout、Topic、Headers 四种交换机，能准确判断一条 routing key 会进入哪些队 列（包括 \* 与 # 的边界情况）。
- 在 Spring Boot 3.5 中声明交换机、队列与绑定，用 `RabbitTemplate` 发送、 `@RabbitListener` 消 费，并用 `Jackson2JsonMessageConverter` 收发 record 事件。
- 实现 Work Queue、发布订阅、路由、主题四种消息模型，用真实数据解释 prefetch 如何影响分 发。
- 设计事件消息：区分事件与命令，决定 eventId、发生时间、版本、业务 ID 与快照字段，并比较 RabbitMQ、Kafka、RocketMQ 的定位。
- 独立排查端口混淆、 `ACCESS_REFUSED` 、消息无法路由、监听器不消费、JSON 转换失败等常见故 障。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 9、16 章（队列与 `BlockingQueue` ：同一个进程内的“生产者-消费者”）；第 14 章 （序列化、JSON 与 Java 原生序列化的 `AC ED` ）；第 2 章（ `localhost` 可能解析成 `::1` 与 `127.0.0.1` 两个地址）；第 30–35 章（Spring Boot 自动配置、统一异常处理）；第 39 章 （ `@TransactionalEventListener(AFTER_COMMIT)` ：当时用日志模拟通知，本章换成 RabbitMQ）； 第 44 章（Redis Pub/Sub 不持久化、不确认）；第 45 章（多级缓存用 Redis Pub/Sub 通知各实 例清理本地缓存，46.7.2 节改用 RabbitMQ 的 fanout 广播；秒杀迷你项目先返回“排队中”、再 异步创建订单）。
- **本章解决的问题**：下单之后要发短信、加积分、通知仓库，全部同步调用会让接口变慢、模块互相绑 死、任何一个下游故障都拖垮下单。消息队列让订单服务只“宣布发生了什么”，其他服务各自按自 己的节奏处理。
- **后续应用**：第 47 章在本章基础上解决可靠性（确认、持久化、重试、死信、幂等、延迟消息）；第 49 章用 Testcontainers 测试 RabbitMQ；第 51 章用 Docker Compose 编排 RabbitMQ；第

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

56、57 章比较进程内事件与 MQ；第 58–60 章讨论微服务间的异步通信与架构演进；第 64 章 LearnHub 的 Stage 8。

本章的运行结果都来自真实运行：验证机器上安装的是 **RabbitMQ 4.1.8**（Erlang 27），Spring Boot 3.5.16、Spring AMQP 3.2.12、RabbitMQ Java 客户端 amqp-client 5.25.0。为了不与其他项目互相干 扰，验证时使用了独立的 virtual host `book_ch46` 、应用端口 18046，所以少数输出中会出现这两个值；正文 命令一律按读者环境书写：Docker 镜像 `rabbitmq:4.1-management` 、 `localhost:5672` 、默认 virtual host / 、应用端口 8080。日志时间是本机时区（UTC+8），JSON 与订单号中的时间是 UTC。另外，验证机器上 的 RabbitMQ 只监听 IPv4 回环地址 `127.0.0.1` ，这一点会在 46.4 节的两个调试训练中派上用场。

### 46.1 为什么需要消息队列 MUST KNOW

### 46.1.1 下单之后，还要做多少事 MUST KNOW

第 39 章的 `OrderService.createOrder` 在一个事务里完成三件事：扣库存、写订单、写明细。可真实的电商 下单远不止这些。订单创建成功之后，产品经理还提出了几条需求：

1. 给用户发一条“下单成功”的短信；
2. 按实付金额给用户加积分（每 1 元积 1 分）；
3. 通知仓储系统准备备货。

| 最直接的写法，是在 `createOrder` |  的最后依次调用三个下游服务的客户端： |
| --- | --- |
| **同步调用的写法（节选，仅用于说明问题）** | **Java** |
| `@Transactional` |  |
| `public` `OrderResponse` `createOrder` | `(Long userId, CreateOrderRequest request) {` |

 `// ……`_扣库存、写订单、写明细（第_`  39  `_章）_ `     smsClient.sendOrderCreated(userId, order.getOrderNo());    `` //  `_短信平台，约_`  300 ms `

`     pointsClient.addPoints(userId, total);                     `` //  `_积分服务，约_`  200 ms ` `     warehouseClient.notifyNewOrder(order.getId());             `` //  `_仓储系统，约_`  400 ms `

```
    return OrderResponse.from(order, lines, request.remark());}
```

这段代码能工作，测试也能通过。但它把四件性质完全不同的事情绑在了一起：扣库存和写订单是**核心步骤**， 必须成功、必须立刻知道结果；发短信、加积分、通知仓库是**下单之后的反应**，晚几秒完成用户根本察觉不 到。把它们画成时序图：

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

用户 订单服务 MySQL 短信平台 积分服务 仓储系统

POST /api/orders

|  | 扣库存、写订单与明细 |  |  |  |
| --- | --- | --- | --- | --- |
|  | 发送下单短信（300 ms） |  |  |  |
|  |  | 成功增加积分（200 ms） |  |  |
|  |  | 成功通知备货（400 ms） |  |  |

成功

201 Created （约 1 秒后）

### 用户点下“提交订单”之后，要等订单服务把三个下游挨个调用完，才能看到结果。

## 46.1.2 用一个小程序看清三个问题 MUST KNOW

### 下面的程序用 Thread.sleep 模拟各步骤的耗时，第二个场景模拟积分服务故障：它没有立即报错，而是让调

### 用方一直等到 3 秒超时。这是真实系统中最常见的故障形态。

**SyncCheckoutDemo.java** **Java**

import java.util.ArrayList; import java.util.List;

_/\*\* 46.1 节：同步下单。写完订单后，依次调用短信、积分、仓储三个下游服务 \*/_ public class SyncCheckoutDemo {

 static boolean pointsServiceDown = false; _// 模拟积分服务故障_ static final List\<String\> sentSms = new ArrayList\<\>();

 public static void main(String\[\] args) { System.out.println("== 场景一：一切正常");

 checkout("20260315023000123456789"); System.out.println("== 场景二：积分服务故障（3 秒后超时）"); pointsServiceDown = true;

 checkout("20260315023100456123789"); System.out.println("已经发出的短信：" + sentSms); }

 static void checkout(String orderNo) { long start = System.nanoTime();

 try { call("保存订单", 30); _// 本地数据库_ call("发送短信", 300); _// 短信平台_ sentSms.add(orderNo);

 if (pointsServiceDown) { call("增加积分", 3000); _// 一直等到超时_ throw new IllegalStateException("积分服务调用超时");

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

 } `             call( `"增加积分", ` 200);                       `` //  `_积分服务_

`             call( `"通知仓库", ` 400);                       `` //  `_仓储系统_ `             System.out.printf( `"下单成功，接口耗时`  %d ms%n", elapsed(start)); `

 } `catch (RuntimeException e) {` ` //  `_真实项目里订单会随事务回滚，可短信已经发出去了，收不回来_

`             System.out.printf( `"下单失败：`%s`，接口耗时`  %d ms%n", e.getMessage(), elapsed(start)); ` }

```
    }
    static void call(String step, long millis) {        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();        }
```

`         System.out.printf("  %s `（`%d ms`）`%n", step, millis);` }

```
    static long elapsed(long startNanos) {
        return (System.nanoTime() - startNanos) / 1_000_000;
    }}
```

### 用 `java SyncCheckoutDemo.java` 直接运行（源文件模式，第 3 章 3.5.3 节），运行结果：

` ==  `场景一：一切正常 保存订单（`30 ms`）

 发送短信（`300 ms`） 增加积分（`200 ms`）

 通知仓库（`400 ms`） 下单成功，接口耗时`  978 ms `

` ==  `场景二：积分服务故障（` 3  `秒后超时） 保存订单（`30 ms`）

 发送短信（`300 ms`） 增加积分（`3000 ms`）

下单失败：积分服务调用超时，接口耗时`  3368 ms ` 已经发出的短信：`[20260315023000123456789, 20260315023100456123789]`

### 从这两段输出里，可以读出同步调用的三个问题。

### 问题一：慢。 接口耗时是所有步骤耗时的总和：30 + 300 + 200 + 400 = 930 ms，再加上线程调度与打印 的开销，实测 978 ms。真正属于下单本身的只有 30 ms，其余约 97% 的时间花在用户并不关心的事情上。 以后每增加一个下游（发优惠券、更新推荐模型、写数据仓库），接口就再慢一截。

**问题二：失败传播。** 积分服务出了问题，下单就跟着失败，而且用户白等了 3 秒多。更糟的是最后一行：第 二笔订单失败了，下单成功的短信却已经发了出去。数据库事务可以回滚，**已经调用出去的外部系统回滚不** **了**。另外，可用性是相乘的：如果订单服务和三个下游各自都有 99.9% 的可用性，整条同步链路的可用性只 有 0.999⁴ ≈ 99.6%，一年的不可用时间约 35 个小时，是单个服务（约 8.8 小时）的 4 倍。 **问题三：耦合。** `OrderService` 必须认识短信、积分、仓储三个系统：知道它们的地址、接口、参数和错误 码。营销部门想加一个“下单送优惠券”，就得改订单服务的代码、重新测试、重新发布。订单团队成了所有 下游团队的瓶颈，而订单恰恰是最不应该频繁改动的核心模块。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

**开发者思维** **吞掉异常、改用线程池，能不能解决问题？** 有人会想：把三个调用包进 `try-catch` ，失败了只记日志，不就不影响下单了吗？这样确实阻止了失败 传播，但接口依然慢，而且失败的通知被**悄悄丢掉了**，没有任何机制补发。

再进一步，用线程池或 `@Async` 把三个调用丢到后台线程（第 16、57 章）。接口变快了，可新的问题 出现了：任务只存在于 JVM 内存中，应用重启或宕机时，还没执行的任务全部丢失；积分服务长时间不 可用时，任务在内存中越堆越多；订单服务仍然要认识所有下游。

我们真正需要的是一个**独立于应用进程之外**、能把“要处理的事情”可靠地存起来、并允许多方各取所 需的中间人。这就是消息队列。

### 46.1.3 换一种思路：只宣布“发生了什么” MUST KNOW

**消息队列（Message Queue，MQ）** 是一种在应用之间传递消息的中间件：发送方把消息交给它，它把消 息暂存起来，接收方在自己方便的时候取走处理。发送消息的一方叫**生产者（Producer）**，接收处理的一方 叫**消费者（Consumer）**，中间负责存储和转发的服务叫**消息代理（Message Broker）**。本章使用的 RabbitMQ 就是一个消息代理。

**通俗理解** **挨个打电话，还是在各部门的收件箱里放一份通知** 同步调用像公司行政挨个打电话通知“下周一开会”：打完最后一个才能去干别的事；有一个人没接， 就得一直等；新来一个部门，行政还得把它加进自己的通讯录。

消息队列像行政把通知放进一个收发室，收发室按规则往每个相关部门的收件箱里各放一份。行政放下 通知就可以走了；各部门有空时自己去收件箱取；某个部门今天放假，通知就在它的收件箱里等着，明 天上班照样能看到；新增一个部门，只需要告诉收发室“以后会议通知也给我一份”。 回到技术上：收发室就是 RabbitMQ 中的**交换机（Exchange）**，收件箱是**队列（Queue）**，“以后也 给我一份”是**绑定（Binding）**。订单服务只负责宣布“订单 21 已创建”，至于谁关心、关心之后做什 么，由消费者自己决定。

改造之后，订单服务的职责变成“写好订单，然后宣布一个事件”：

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

用户 订单服务 MySQL RabbitMQ 通知服务 积分服务

POST /api/orders

| 201 Created | 扣库存、写订单与明细，提交事务 |  | 投递到通知队列 | 发送短信（300 ms） |
| --- | --- | --- | --- | --- |
| 201 Created | 发布 OrderCreatedEvent（几毫秒） |  | 投递到通知队列 | 发送短信（300 ms） |
| 201 Created |  |  | 投递到通知队列 | 发送短信（300 ms） |
| 201 Created |  |  | 投递到积分队列 | 发送短信（300 ms） |

增加积分

接口只等待“写数据库 + 把消息交给 RabbitMQ”，46.10 节的真实运行中，下单接口耗时约 15 ms，而短 信在大约 300 ms 之后才发出。短信平台、积分服务各自从自己的队列中取消息，谁慢谁快、谁临时故障，都 不会影响下单。

### 46.2 消息队列的三大作用与代价 MUST KNOW

消息队列的价值通常概括为三个词：**异步、解耦、削峰**。理解它们各自解决什么问题，才能判断一个场景该不 该用 MQ。

### 46.2.1 异步：把非核心的慢操作移出主流程 MUST KNOW

**异步（Asynchronous）** 指调用方发出请求后不等待结果，直接继续往下执行，结果由别人在之后完成。在 下单场景中：

- **核心步骤**（扣库存、写订单）仍然同步执行，并且在同一个数据库事务里（第 39 章）。它们决定“下单 成没成功”，用户必须立刻知道。
- **非核心步骤**（短信、积分、仓储通知）变成消息，由消费者异步处理。用户感受到的响应时间，只取决于 核心步骤。

判断一个步骤能不能异步，只问一句：**用户（或调用方）需要立刻拿到它的结果吗？** 不需要，就可以异步。

### 46.2.2 解耦：生产者不知道消费者是谁 MUST KNOW

**解耦（Decoupling）** 有三层含义：

1. **代码解耦**。订单服务只知道两件事：把消息发到哪个交换机、使用哪个 routing key（46.3 节解释这两个 概念）。它不知道、也不需要知道谁在消费。营销部门想加“下单送优惠券”，只需要自己建一个队列、 绑定到交换机上，订单服务一行代码都不用改。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

2. **时间解耦**。生产者发送时，消费者可以不在线。消息留在队列中，消费者恢复后继续处理。46.6.5 节的调 试训练中，通知服务因为配置错误没有消费任何消息，订单期间产生的 2 条消息一直留在队列里；修正配 置、重新启动之后，这 2 条消息在 1 秒之内就被处理完了。
3. **故障隔离**。积分服务宕机时，只有积分队列中的消息暂时积压，下单与短信照常进行。

### 46.2.3 削峰填谷：让消费者按自己的节奏处理 MUST KNOW

**削峰填谷（Peak Shaving and Valley Filling）** 指用队列作为缓冲区，吸收突发流量。设想一场限时秒杀：

开始后的 10 秒内每秒涌入 1 万个下单请求，而后端处理订单（扣库存、写库、调用支付风控）每秒最多 500 笔。

**秒杀流量**

开始后 10 秒内，每秒 1 万个请求

只做最轻的校验

**下单接口**

校验资格、预扣库存（第 45 章的 Lua 脚本），把下单请求写入队列，立即返回“排队中”

消息在队列中排队

**RabbitMQ 队列**

峰值期间积压，像水库一样把洪峰蓄起来

每秒稳定取 500 条

**订单消费者**

按数据库承受得住的速度创建订单

**MySQL**

写入压力始终平稳

流量高峰被“削”平，存进队列；高峰过后的低谷期，消费者继续把积压处理完，这就是“填谷”。代价是用 户不能立刻知道最终结果，前端需要“排队中 → 下单成功”的交互（第 45 章迷你项目的秒杀接口先返回 202 与 `QUEUED` 、再异步创建订单，用的正是这个思路）。

**警告** **消息队列不是性能银弹**

MQ 并没有减少系统要做的总工作量，它只是把工作**挪到了别处、挪到了以后**。如果消费者的处理能力 长期低于生产速度，积压会无限增长：消息越堆越多，延迟从几秒变成几小时，最后耗尽 Broker 的内存 或磁盘。削峰的前提是“峰值是短暂的”，持续的高负载只能靠扩容消费者、优化处理逻辑来解决（第 47 章讨论消息积压）。

### 46.2.4 代价：引入消息队列之后的新问题 MUST KNOW

每引入一个中间件，系统就多一个可能出错的环节。下面这些问题在同步调用中不存在或不明显，用了 MQ 之后必须面对：

| **新问题** | **具体表现** | **在哪里解决** |
| --- | --- | --- |
| 系统复杂度 | 多一个需要部署、监控、升级、扩容的服务；链路从一段变成多段 | 第 51、54 章 |

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

| **新问题** | **具体表现** | **在哪里解决** |
| --- | --- | --- |
| 最终一致性 | 下单成功的那一刻，积分还没到账；用户刷新页面可能看到旧数据 | 本章 46.8 节、第 47 章 |
| 消息丢失 | 发送失败、Broker 重启、消费者处理到一半崩溃 | 第 47 章 |
| 重复消费 | 网络抖动导致确认丢失，同一条消息被投递两次，积分加了两次 | 第 47 章（幂等） |
| 顺序问题 | “订单已支付”比“订单已创建”先被处理 | 第 47 章 |
| 消息积压 | 消费者变慢或宕机，队列越来越长 | 第 47 章 |
| 排查困难 | 一个请求被拆成多段异步处理，日志散落在多个服务里 | 本章 46.8 节（eventId）、第 54 章 |

### 最终一致性（Eventual Consistency） 值得多说一句：同步调用时，接口返回意味着所有步骤都已完成；异 步之后，接口返回只意味着“核心步骤完成、其余步骤已安排”。系统会在一段时间之后达到一致，但不是立 刻。业务方必须能接受这个时间差，界面上也要据此设计，例如积分页面提示“积分将在几分钟内到账”。

### 46.2.5 什么时候不该用消息队列 MUST KNOW

| **场景** | **用 MQ 吗** | **理由** |
| --- | --- | --- |
| 下单时扣减库存 | 不用 | 必须与写订单在同一事务中成功或失败（第 39 章） |
| 支付结果返回给用户 | 不用 | 用户需要立即看到结果，调用方需要返回值 |
| 查询商品详情 | 不用 | 读操作需要返回数据；变慢应该优化 SQL 或加缓存（第 24、45 章） |
| 下单后发短信、加积分、通知仓库 | 用 | 非核心、可延迟、有多个下游且还会增加 |
| 秒杀、抢购的下单请求 | 用 | 削峰，保护数据库 |
| 多台实例同时清理本地缓存 | 用（广播） | 一条消息要送达每个实例（46.7.2 节） |
| 只有一个下游、调用很快、流量很低的内部小系统 | 通常不用 | 引入中间件的复杂度大于收益，普通方法调用或 `@Async` 即可（第 57 章） |

### 开发者思维 判断要不要用 MQ 的三个问题

1. **调用方需要立刻拿到结果吗？** 需要（查询、扣款、校验），就同步调用；不需要，才考虑异步。
2. **业务能接受最终一致吗？** 积分晚 2 秒到账可以接受；扣库存和写订单必须同时成功，不能接受。
3. **下游有多个、会继续增加，或者流量有明显的峰谷吗？** 是，MQ 的解耦和削峰才有价值；只有一个 固定下游、流量平稳时，MQ 带来的复杂度往往得不偿失。

### 三个问题都指向“适合”，再引入 MQ。“别的公司都在用”不是理由，这正是第 32 章介绍过的 YAGNI（You Aren't Gonna Need It）原则。

| Java 后端开发完整自学教材 · 第三卷（下） | 第 46 章 RabbitMQ 基础 |
| --- | --- |
| **46.3 AMQP 模型：一条消息怎样从生产者走到消费者**  | **MUST KNOW** |
| **46.3.1 RabbitMQ 与 AMQP MUST KNOW** |  |

**RabbitMQ** 是一个开源的消息代理，用 Erlang 语言编写（Erlang 天生擅长高并发、长连接和容错，这也是 RabbitMQ 稳定的原因之一）。应用与 RabbitMQ 之间按照 **AMQP（Advanced Message Queuing** **Protocol，高级消息队列协议）** 通信。AMQP 规定了消息的格式、客户端与服务端之间的对话方式，以及交 换机、队列、绑定这一整套模型。

AMQP 有两个差别很大的版本：RabbitMQ 一直以来的核心协议是 **AMQP 0-9-1**，它定义了本章的交换机 模型；RabbitMQ 4.0 起又把 **AMQP 1.0** 作为原生协议支持。Spring Boot 3.5 的 `spring-boot-starter-` `amqp` 底层使用的 Java 客户端 `com.rabbitmq:amqp-client` 讲的是 AMQP 0-9-1，所以本章（以及第 47 章） 的概念都以 0-9-1 为准。

### 46.3.2 核心角色：从生产者到消费者 MUST KNOW

先看一张总图，再逐个解释：

Producer 生产者 订单服务

publish routing key = order.created

Broker：RabbitMQ 节点 Virtual Host：/

Exchange 交换机 minimall.events（topic）

Binding Binding binding key = order.created binding key = order.created

Queue 队列 Queue 队列 minimall.notification.queue minimall.points.queue

Consumer 消费者 Consumer 消费者 通知服务 积分服务

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

| **角色** | **是什么** | **在 MiniMall 中** |
| --- | --- | --- |
| 生产者（Producer） | 创建并发送消息的应用 | 订单服务 |
| 消费者（Consumer） | 订阅队列、接收并处理消息的应用 | 通知服务、积分服务 |
| 消息代理（Broker） | 接收、路由、存储、投递消息的服务器 | 一个 RabbitMQ 节点 |
| 消息（Message） | 属性（Properties）+ 消息体（Body，字节数组） | 一个 JSON 格式的`OrderCreatedEvent` |
| 交换机（Exchange） | 接收生产者的消息，按规则转发给队列；**自己不存储消息** | `minimall.events` |
| 队列（Queue） | 存储消息的缓冲区，消息在这里等待消费者 | 每个消费者各一个 |
| 绑定（Binding） | 交换机与队列之间的路由规则 | “ `order.created` 的消息给我一份” |

这张表里最容易混淆的是两个“key”：

- **Routing Key（路由键）**：生产者发送每条消息时附带的一个字符串，描述“这条消息是什么”，例如 `order.created` 。
- **Binding Key（绑定键）**：创建绑定时指定的字符串，描述“这个队列想要什么样的消息”，例如 `order.created` 或 `order.*` 。

交换机收到消息后，用消息的 routing key 去匹配各个绑定的 binding key，匹配成功就把消息**复制一份**放进 对应的队列。怎样才算“匹配”，由交换机的类型决定（46.5 节）。在 Spring AMQP 的 API 中，这两个概 念都写作 `routingKey` （例如 `BindingBuilder...with("order.created")` ），但它们分属发送方和绑定方，面 试中常被问到。

由此可以得出 AMQP 模型最重要的一条规则：**生产者从不直接把消息放进队列，它只把消息交给交换机**。交 换机找不到任何匹配的队列时，消息默认被**直接丢弃**，生产者对此一无所知（46.7.4 节的调试训练会真实复 现）。

消息由两部分组成。消息体只是一串字节，RabbitMQ 不关心它是 JSON、文本还是图片；属性则是 AMQP 规定的一组元数据，常用的有：

| **属性** | **含义** |
| --- | --- |
| `content_type` / `content_encoding` | 消息体的格式与编码，例如 `application/json` 、 `UTF-8` |
| `delivery_mode` | 1 表示非持久，2 表示持久（第 47 章） |
| `message_id` | 消息的唯一标识（46.8.2 节） |
| `headers` | 自定义键值对，Spring 用它存放类型信息 `__TypeId__` |
| `correlation_id` 、 `reply_to` | 请求-响应模式中用于关联回复 |
| `expiration` 、 `priority` 、 `timestamp` | 过期时间、优先级、时间戳 |

### 46.3.3 Connection 与 Channel MUST KNOW

**连接（Connection）** 是应用与 Broker 之间的一条 TCP 连接。建立它的代价不小：TCP 三次握手、AMQP 协议协商、用户名密码认证、参数协商，还要在 Broker 上占用若干个 Erlang 进程和相应的内存。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

**信道（Channel）** 是建立在一条连接之上的“虚拟连接”。一条 TCP 连接中可以同时存在很多个信道，每个 信道有自己的编号，彼此独立。声明队列、发送消息、订阅队列、确认消息，这些 AMQP 操作都是在某个信 道上完成的。

为什么要多一层信道？因为一个应用往往需要很多并发的“会话”：几个监听器各自订阅一个队列，几个业务 线程同时发送消息。如果每个会话都开一条 TCP 连接，Broker 很快就会被成千上万条连接拖垮；用信道在一 条连接上**多路复用（Multiplexing）**，既隔离了会话，又节省了连接。

在 46.10 节的应用运行时，用 `rabbitmqctl` 看一眼它在 Broker 上的连接与信道（只保留了本应用的行）：

```
$ rabbitmqctl list_connections name user vhost channels
127.0.0.1:53245 -> 127.0.0.1:5672 minimall book_ch46 3
$ rabbitmqctl list_channels name number consumer_count messages_unacknowledged prefetch_count127.0.0.1:53245 -> 127.0.0.1:5672 (1) 1 1 0 250
127.0.0.1:53245 -> 127.0.0.1:5672 (2) 2 1 0 250127.0.0.1:53245 -> 127.0.0.1:5672 (3) 3 0 0 0
```

整个应用只有 **1 条连接、3 个信道**：信道 1、2 各有一个消费者（通知监听器、积分监听器），信道 3 没有消 费者，是发送消息时 `RabbitTemplate` 使用的信道。 `prefetch_count` 是每个消费者的预取上限，46.7.1 节专 门讨论。

MiniMall 应用进程 1 条 TCP 连接：127.0.0.1:53245 → 5672

通知监听器

Channel 1 RabbitMQ Broker

basic.consume CachingConnectionFactory

缓存连接与信道

Channel 2 积分监听器

basic.consume

Channel 3 RabbitTemplate

basic.publish

Spring 用 `CachingConnectionFactory` 管理这一切：所有组件共享一条连接，信道用完后放回缓存，下次直 接复用（默认最多缓存 25 个空闲信道，验证时用 `getChannelCacheSize()` 读到的值）。

**常见错误** **每发一条消息就新建一条连接，或者在多个线程之间共享一个信道** **错误写法**：直接使用原生客户端，在业务方法里 `factory.newConnection()` 、发送、 `close()` ；或者为 了“复用”，把一个 `Channel` 对象保存在单例字段里给所有线程用。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

**后果**：前者每条消息都要经历完整的建连与认证，吞吐量很低，Broker 上的连接数剧烈波动；后者更隐 蔽，RabbitMQ Java 客户端的 `Channel` **不是线程安全的**，多个线程同时在一个信道上发送，帧可能交 错，导致信道被 Broker 以协议错误关闭。

**正确写法**：在 Spring 中使用 `RabbitTemplate` 与 `@RabbitListener` ，由 `CachingConnectionFactory` 负 责“一个应用一条长连接、每个线程从缓存中借用信道”。确实需要使用原生客户端时，也应遵循同样 的原则：连接长期复用，信道每个线程一个。

### 46.3.4 Virtual Host：一个 Broker 里的多个“房间” MUST KNOW

**虚拟主机（Virtual Host，简称 vhost）** 是 Broker 内部的逻辑隔离单位。每个 vhost 有自己独立的交换 机、队列、绑定和权限，不同 vhost 中可以存在同名的队列，彼此完全看不见。RabbitMQ 安装后自带一个 名为 / 的默认 vhost。

客户端在建立连接时指定要进入哪个 vhost，一条连接只能属于一个 vhost。用户的权限也是**按 vhost 授予** 的，分为 configure（声明、删除交换机和队列）、write（向交换机发布消息）、read（从队列消费消息） 三类，每一类用一个正则表达式限定可以操作的资源名称；创建绑定同时用到后两类：需要交换机的 read 权 限和队列的 write 权限。本章验证时就是这样隔离的：创建 `book_ch46` 后，只给 `minimall` 用户授权这一个 vhost：

**Shell**

```
rabbitmqctl add_vhost book_ch46
rabbitmqctl set_permissions -p book_ch46 minimall ".*" ".*" ".*"
```

在实际工作中，vhost 常用来在同一套 RabbitMQ 上隔离不同的系统或环境（例如 `minimall` 、 `learnhub` ， 或者测试环境的 `test` ）。不过，生产环境与测试环境通常连 Broker 都是分开部署的，不要只靠 vhost 隔离 生产数据。

### 46.3.5 默认交换机：为什么“直接发到队列”也能工作 MUST KNOW

你也许在一些示例中见过“直接把消息发给某个队列”的写法，这似乎和“生产者只能发给交换机”矛盾。秘 密在于**默认交换机（Default Exchange）**：每个 vhost 都有一个名字为空字符串 `""` 的 direct 类型交换 机，RabbitMQ 自动把**每一个队列都以队列名作为 binding key 绑定到它上面**。所以，向默认交换机发送一 条 routing key 为 `minimall.points.queue` 的消息，效果就是“直接发给这个队列”。 在 `rabbitmqctl list_bindings` 的输出中可以看到这些自动绑定，第一列（交换机名）为空的就是：

```
$ rabbitmqctl list_bindings source_name destination_name routing_keyminimall.notification.queue minimall.notification.queue
minimall.points.queue minimall.points.queue
minimall.events minimall.notification.queue order.created
minimall.events minimall.points.queue order.created
```

默认交换机上的绑定由 RabbitMQ 自动维护，不能手工添加或删除。它适合“一个任务只交给一个队列”的 场景，46.7.1 节的 Work Queue 就用它发送任务。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

**深入原理** **AMQP 0-9-1 的一次完整对话 ADVANCED**

AMQP 0-9-1 把通信切成一个个**帧（Frame）**，每个帧要么是一个**方法（Method）**，要么是消息的属

性头或消息体的一段。方法名的格式是“类.方法”，例如 `queue.declare` 。一个应用从启动到收到消 息，大致经历这样的对话：

1. 建立 TCP 连接后，客户端先发送 8 个字节的协议头 `AMQP 0 0 9 1` ，声明自己要说 0-9-1。
2. `connection.start` / `start-ok` ：服务端列出支持的认证机制，客户端用 PLAIN 机制提交用户名和 密码； `connection.tune` / `tune-ok` 协商最大帧大小、心跳间隔； `connection.open` 指定 vhost。
3. `channel.open` 打开一个信道，之后的操作都带着信道编号。
4. `exchange.declare` 、 `queue.declare` 、 `queue.bind` 声明拓扑。
5. 发送： `basic.publish` （携带交换机名和 routing key），紧跟一个属性帧和若干消息体帧。
6. 消费： `basic.qos` 设置预取数量， `basic.consume` 订阅队列；Broker 用 `basic.deliver` 推送消息； 客户端处理完后回复 `basic.ack` 。
7. 无法路由且设置了 mandatory 的消息，Broker 用 `basic.return` 退回给生产者。

出错时，Broker 用 `channel.close` 或 `connection.close` 关闭信道或连接，并附上**回复码（reply** **code）**以及出错的“类编号、方法编号”。本章的报错中会反复看到它们：

| **回复码** | **文本** | **级别** | **本章出现的场景** |
| ---: | --- | --- | --- |
| 312 | NO\_ROUTE | 退回 | 消息无法路由（46.7.4 节） |
| 403 | ACCESS\_REFUSED | 连接 | 用户名或密码错误（46.4.4 节） |
| 404 | NOT\_FOUND | 信道 | 订阅不存在的队列（46.6.5 节） |
| 406 | PRECONDITION\_FAILED | 信道 | 重复声明的队列参数不一致（练习 46-12） |
| 530 | NOT\_ALLOWED | 连接 | vhost 不存在或没有权限（练习 46-13） |

例如 `#method<channel.close>(reply-code=404, ..., class-id=50, method-id=10)` 中，类 50 是 `queue` ，方法 10 是 `declare` ，意思是“声明（或被动检查）队列时出错”；类 10 是 `connection` ，方 法 40 是 `open` ，出现在 vhost 不存在的报错里。信道级错误只关闭当前信道，同一连接上的其他信道不 受影响；连接级错误会断开整条连接。

### 46.4 安装 RabbitMQ 与管理界面 MUST KNOW

### 46.4.1 用 Docker 启动 RabbitMQ 4.1 MUST KNOW

推荐用 Docker 运行 RabbitMQ（第 51 章系统讲解 Docker）。Docker 的安装见第 51 章 51.3 节，基本用 法见 51.4–51.6 节；还没学到也没关系，可以照着本节命令运行，或使用本机安装的 RabbitMQ（安装步骤 以 RabbitMQ 官方文档为准；本书使用的 `minimall` 账号需要自己用 `rabbitmqctl add_user` 创建并授 权）。官方镜像的 `-management` 版本预装并启用了管理插件，带图形界面：

**Shell**

```
docker run -d --name rabbitmq --hostname minimall-rabbit \  -p 127.0.0.1:5672:5672 -p 127.0.0.1:15672:15672 \
  -e RABBITMQ_DEFAULT_USER=minimall \
```

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础 -e RABBITMQ\_DEFAULT\_PASS=minimall123 \\

 rabbitmq:4.1-management

- -p 127.0.0.1:5672:5672 ：AMQP 端口，应用程序连接这里； -p 127.0.0.1:15672:15672 ：管理界面与 HTTP API。前面的 127.0.0.1 表示只把端口发布到本机的回环地址，只有本机能连接；如果只写 -p 5672:5672 ，端口会发布到本机的所有网卡，同一局域网里的其他电脑也能连上这个用简单密码保护的 Broker。第 20 章 20.1.3 节启动 MySQL 时也是这样写的，原理在第 51 章 51.6 节详解。
- RABBITMQ\_DEFAULT\_USER / RABBITMQ\_DEFAULT\_PASS ：首次启动时创建的管理员账号，本书统一使用 minimall / minimall123 （只用于本地开发）。设置了它们，就**不会**再创建默认的 guest 账号。
- --hostname ：RabbitMQ 的数据目录按节点名（默认 rabbit@主机名 ）组织。容器的主机名默认是随机 的容器 ID，重建容器后主机名变了，即使挂载了同一个数据卷，也会像是“数据全丢了”。固定主机名可 以避免这个问题。

启动后执行 docker logs rabbitmq ，看到 Server startup complete 即表示就绪；也可以用 docker exec rabbitmq rabbitmq-diagnostics -q ping 检查。长期使用时，推荐写成 Compose 文件：

**compose.yaml** **YAML** services:

 rabbitmq: image: rabbitmq:4.1-management

 hostname: minimall-rabbit ports:

 - "127.0.0.1:5672:5672" - "127.0.0.1:15672:15672"

 environment: RABBITMQ\_DEFAULT\_USER: minimall

 RABBITMQ\_DEFAULT\_PASS: minimall123 volumes:

 - rabbitmq-data:/var/lib/rabbitmq healthcheck:

| test: \[ | "CMD", "rabbitmq-diagnostics", "-q", "ping"\] |
| --- | --- |
| interval: | 10s |
| timeout: | 5s |
| retries: | 5 |

volumes: rabbitmq-data:

docker compose up -d 启动。第 51 章会把它与 MySQL、Redis、应用放进同一个 Compose 文件，用健康 检查控制启动顺序。

**常见错误** **改了环境变量里的密码，登录却还是旧密码** **错误写法**：容器已经运行过一次（数据卷里有数据），之后把 RABBITMQ\_DEFAULT\_PASS 改成新值，重新 docker compose up -d 。

**后果**：仍然只能用旧密码登录，新密码报认证失败。默认用户只在**数据库首次初始化**时创建一次，之后 RabbitMQ 读取的是数据卷中已有的用户数据，环境变量不再起作用。

**正确写法**：已有数据时用 rabbitmqctl change\_password minimall 新密码 修改；本地开发环境不需要 保留数据时，可以 docker compose down -v 删除数据卷后重新创建。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

## 46.4.2 两个端口：5672 与 15672 MUST KNOW

### RabbitMQ 会同时监听好几个端口，初学者最容易混淆的是前两个：

| **端口** | **协议** | **谁来连接** |
| ---: | --- | --- |
| 5672 | AMQP | 应用程序（ spring.rabbitmq.port ） |
| 15672 | HTTP | 浏览器打开管理界面， curl 调用 HTTP API |
| 25672 | Erlang 分布式通信 | 集群中的其他节点、 rabbitmqctl 等命令行工具 |
| 4369 | epmd（Erlang 端口映射） | 集群节点之间互相发现 |
| 15692 | HTTP（Prometheus 指标） | 监控系统抓取指标（启用 rabbitmq\_prometheus 插件后，第 54 章） |

### 验证机器上 GET /api/overview 返回的 listeners 字段也印证了这一点（从 JSON 中提取了协议与地址）：

amqp 127.0.0.1:5672 clustering 127.0.0.1:25672

http 127.0.0.1:15672

### 调试训练 应用连上了 15672，启动慢了 30 多秒，消息却一条也收不到

### 现象（Symptom）：同学把 spring.rabbitmq.port 写成了 15672（“管理界面就是这个端口

### 啊”）。应用最终显示启动成功，但用了 40 多秒；下单接口正常返回，消费者却始终没有日志。

### 错误信息（Error Message）：验证时把端口改为 15672、主机改为 127.0.0.1 后的真实日志（节 选，删除了大部分栈帧）：

10:00:53.985 INFO \[main\] CachingConnectionFactory - Attempting to connect to: \[127.0.0.1:15672\] 10:00:59.008 INFO \[main\] SimpleMessageListenerContainer - Broker not available; cannot force queue declarations during start: java.io.IOException

10:00:59.016 INFO \[notification-1\] CachingConnectionFactory - Attempting to connect to: \[127.0.0.1:15672\]

10:01:04.026 ERROR \[notification-1\] SimpleMessageListenerContainer - Failed to check/redeclare auto-delete queue(s).

org.springframework.amqp.AmqpIOException: java.io.IOException Caused by: java.io.IOException

at com.rabbitmq.client.impl.AMQConnection.start(AMQConnection.java:406) Caused by: com.rabbitmq.client.ShutdownSignalException: connection error

Caused by: java.io.EOFException at com.rabbitmq.client.impl.Frame.readFrom(Frame.java:91)

……（每隔 5 秒重复，points、notification 两个监听容器轮流尝试） 10:01:29.090 INFO \[main\] MiniMallApplication - Started MiniMallApplication in 40.901 seconds

### 反过来，用 curl 访问 5672 端口：

$ curl -v http://localhost:5672/

- Received HTTP/0.9 when not allowed \< AMQP closing connection #0

$ curl -s --http0.9 http://127.0.0.1:5672/ \| od -A d -t c 0000000 A M Q P 003 001 \\0 \\0

**可能原因（Possible Causes）**：1. 端口写错，把 HTTP 端口当成了 AMQP 端口；2. Broker 没有启动 或者端口映射缺失（那样会是 Connection refused ）；3. 中间有代理或防火墙截断连接。 **排查过程（Investigation）**：1. 先看日志中的 Attempting to connect to: \[127.0.0.1:15672\] ，这一 行直接告诉你应用连接的是哪个地址和端口。2. 注意时间间隔：每次尝试都恰好等了约 5 秒才失败，说

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

明 TCP 连接**建立成功了**，对方却迟迟不按 AMQP 协议回应，这与“没人监听”的立即拒绝完全不同。

3. 异常链最底层是 `EOFException` ：客户端发出 AMQP 协议头后，读到的是连接被对方关闭。15672 上 运行的是 HTTP 服务器，它把 `AMQP 0 0 9 1` 这 8 个字节当成一个不完整的 HTTP 请求行，等待超时后 断开。客户端这边也有一个计时器：amqp-client 等待服务端 `connection.start` 的时间是握手超时 （默认 10 秒）的一半，同样是 5 秒，两边几乎同时放弃，所以重新运行时异常链的最底层也可能是 `java.util.concurrent.TimeoutException` （另一次运行就得到了它），结论不变。4. 反方向的 `curl` 输 出同样说明问题：5672 上的 RabbitMQ 收到了它不认识的 HTTP 请求，回了 8 个字节 `AMQP 3 1 0 0` 就关闭了连接。这是 AMQP 1.0 的协议头（3 表示 SASL 安全层，1 0 0 是版本号），意思是“我说的 是 AMQP，你说的我听不懂”。

**根本原因（Root Cause）**：应用的 AMQP 客户端连接到了管理界面的 HTTP 端口，两边协议不同，握 手永远无法完成。监听容器在后台不断重试，所以应用能“启动成功”，但没有任何消费者。 **修复（Fix）**：

**YAML**

```
spring:
  rabbitmq:
```

 `port:` `5672` `# AMQP`_；浏览器访问的管理界面才是_`  15672 `

**预防（Prevention）**：配置旁边写注释说明两个端口的用途（46.6.1 节的 `application.yml` ）；不要只 看“应用启动成功”，启动后到管理界面的 Connections 页确认连接存在、Queues and Streams 页确 认消费者数量不为 0；第 54 章的健康检查会把 RabbitMQ 连接状态暴露出来。

### 46.4.3 管理界面导览 MUST KNOW

浏览器打开 `http://localhost:15672` ，用 `minimall` / `minimall123` 登录。RabbitMQ 4.1 的管理界面顶部 有六个标签页：

| **标签页** | **能看到什么** | **常用操作** |
| --- | --- | --- |
| Overview | 版本、节点状态、消息总量与速率、监听端口 | 确认 Broker 健康 |
| Connections | 每条连接的客户端地址、用户、vhost、信道数 | 确认应用连上了、连的是哪个 vhost |
| Channels | 每个信道的消费者数、未确认消息数、预取数 | 排查消费卡住 |
| Exchanges | 所有交换机及其类型 | 查看绑定、手工发布测试消息（Publish message） |
| Queues andStreams | 所有队列的消息数、消费者数、速率 | 查看消息（Get messages）、清空队列（PurgeMessages） |
| Admin | 用户、虚拟主机、策略、限额 | 创建用户与 vhost、分配权限 |

队列详情页最常用的三个功能：

- **Get messages**：查看队列中的消息内容与属性。它的 Ack Mode 默认是 `Nack message requeue true` ， 看完之后消息放回队列；如果选择 `Automatic ack` ，消息会被**取走并删除**。
- **Publish message**：在交换机或队列页面手工发送一条消息，联调时可以替代生产者。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### Purge Messages：清空队列中所有就绪的消息，不可恢复。

### 警告 生产环境慎用 Get messages 与 Purge

### Get messages 选错 Ack Mode 等于偷偷消费掉了真实的业务消息； Purge Messages 会把积压的订单事

### 件全部删除，没有回收站。生产环境的管理界面应该只给少数人开放写权限，查看消息优先用默认的 “放回队列”模式，或者在测试环境复现问题。

## 46.4.4 命令行与 HTTP API SHOULD KNOW

### 管理界面适合人来看，脚本和自动化检查更适合命令行与 HTTP API。在 Docker 中运行命令行工具：

**Shell**

docker exec rabbitmq rabbitmqctl list\_queues name messages consumers docker exec rabbitmq rabbitmqctl list\_exchanges name type

docker exec rabbitmq rabbitmqctl list\_bindings source\_name destination\_name routing\_key docker exec rabbitmq rabbitmqctl list\_consumers queue\_name prefetch\_count

### 管理插件同时提供了一套 HTTP API，管理界面本身就是调用它实现的。用 curl 加上 Basic 认证即可访

### 问，默认 vhost / 在 URL 中要编码为 %2F ：

**Shell**

curl -s -u minimall:minimall123 http://localhost:15672/api/overview curl -s -u minimall:minimall123 \\

 "http://localhost:15672/api/queues/%2F?columns=name,messages,consumers"

### /api/overview 返回的 JSON 很长，开头一段（真实输出， ... 是笔者省略的部分）：

{"management\_version":"4.1.8","rates\_mode":"basic","sample\_retention\_policies":{...}, "exchange\_types":\[{"name":"direct",...},{"name":"fanout",...},{"name":"headers",...}, {"name":"topic",...}, ...\], ...}

### 下一节会用 HTTP API 创建交换机、队列、绑定并发送消息，亲手验证四种交换机的路由规则。

### 最佳实践 用 HTTP API 做可重复的检查

### 排查问题时，把“队列有多少消息、多少消费者、绑定了哪些 key”写成几条 curl 命令保存下来，每

### 次都能得到一致、可对比的结果，也方便贴进工单或聊天记录。注意 HTTP API 中的消息计数与速率由 统计模块定期刷新（默认 5 秒一次），刚发完消息立刻查询可能还是旧值；需要精确的当前值时用 rabbitmqctl list\_queues 。

### 调试训练 ACCESS\_REFUSED，应用直接启动失败

### 现象（Symptom）：本地 Docker 中的 RabbitMQ 按 46.4.1 节创建了 minimall 用户，另一位同学拉

### 取项目后，在自己的配置里写了旧密码（主机写的是 127.0.0.1 ；写 localhost 时的情况见本训练末 尾）。应用一启动到连接 RabbitMQ 的阶段就退出了，控制台显示 Application run failed 。 错误信息（Error Message）：验证时用错误密码、主机 127.0.0.1 得到的真实日志（节选）：

09:28:30.257 INFO \[main\] CachingConnectionFactory - Attempting to connect to: \[127.0.0.1:5672\] 09:28:30.485 INFO \[main\] SimpleMessageListenerContainer - Broker not available; cannot force queue declarations during start: com.rabbitmq.client.AuthenticationFailureException:

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础 ACCESS\_REFUSED - Login was refused using authentication mechanism PLAIN. For details see the broker logfile.

09:28:30.544 ERROR \[notification-1\] SimpleMessageListenerContainer - Consumer received fatal exception on startup

org.springframework.amqp.rabbit.listener.exception.FatalListenerStartupException: Authentication failure

09:28:30.742 ERROR \[main\] SpringApplication - Application run failed org.springframework.context.ApplicationContextException: Failed to start bean

 'org.springframework.amqp.rabbit.config.internalRabbitListenerEndpointRegistry'

按提示去看 Broker 的日志（Docker 中执行 docker logs rabbitmq ），真实内容：

\[error\] \<0.2312.0\> Error on AMQP connection \<0.2312.0\> (127.0.0.1:63043 -\> 127.0.0.1:5672, state: starting):

\[error\] \<0.2312.0\> PLAIN login refused: user 'minimall' - invalid credentials

把用户名密码改成 Spring Boot 的默认值 guest / guest 再试，Broker 日志变成 PLAIN login refused: user 'guest' - invalid credentials ：设置了 RABBITMQ\_DEFAULT\_USER 的容器里根本没有 guest 用户。

**可能原因（Possible Causes）**：1. 密码错误；2. 用户不存在，最常见的是没有配置 spring.rabbitmq.username ，Spring Boot 默认使用 guest ；3. 使用 guest 账号从**其他机器**连接： RabbitMQ 默认只允许 guest 通过本机回环地址登录（配置项 loopback\_users ），远程连接同样报 ACCESS\_REFUSED ，Broker 日志会说明 guest 只能从 localhost 连接；官方 Docker 镜像为了方便放开 了这一限制，但原生安装在服务器上的 RabbitMQ 保持默认。

**排查过程（Investigation）**：1. 客户端异常只说“登录被拒绝”，出于安全考虑不会告诉你是用户不存 在还是密码错误，所以要按提示查看 Broker 日志。2. Broker 日志中的 user 'minimall' - invalid credentials 指明了是哪个用户、什么原因。3. 在管理界面 Admin → Users 中确认用户存在；用 rabbitmqctl authenticate\_user minimall 密码 可以直接验证一组用户名和密码。 **根本原因（Root Cause）**：配置中的密码与 Broker 中的不一致。认证失败属于“重试也不会好”的致 命错误，所以监听容器抛出 FatalListenerStartupException ，Spring 让整个应用启动失败。这和上一 个调试训练中“连不上就在后台不断重试”的行为不同。

**修复（Fix）**：

**YAML**

spring: rabbitmq:

 username: ${RABBITMQ\_USERNAME:minimall} password: ${RABBITMQ\_PASSWORD:minimall123} _# 默认值只用于本地开发，生产环境由环境变量注入_

**预防（Prevention）**：每个应用使用独立的用户，只授予它需要的 vhost 权限，不要在任何环境中使用 guest ；密码通过环境变量或密钥管理系统注入，不写进代码仓库（第 43 章）。 还有一个容易误判的陷阱：主机名写 localhost ，而 Broker 只能通过 IPv4 的 127.0.0.1 访问时（验 证机器正是如此；按 46.4.1 节把端口只发布到 127.0.0.1 的 Docker 容器也一样），客户端会依次尝 试 localhost 解析出的 127.0.0.1 和 ::1 （第 2 章）。验证时用 localhost 重复本实验，第一个地址 认证失败，第二个地址被拒绝连接，日志最后报出的是 Connection refused ，真正的 ACCESS\_REFUSED 被掩盖了，应用甚至“启动成功”并在后台不断重试。遇到看起来自相矛盾的连接错误时，把主机换成 127.0.0.1 再试一次。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### 46.5 四种交换机 MUST KNOW

交换机的类型决定了“routing key 与 binding key 怎样才算匹配”。RabbitMQ 内置四种类型：**Direct** **（直连）**、**Fanout（扇出）**、**Topic（主题）**、**Headers（头部）**。本节不写 Java 代码，直接用 HTTP API 创建交换机、队列和绑定，发送消息后数一数每个队列里有几条，规则就一目了然了：路由是 Broker 的行 为，与语言和框架无关。

### 先在 Git Bash（或 Linux、macOS 终端）中定义三个小函数，后面的命令会简短很多：

**Shell**

API=http://localhost:15672/api AUTH=minimall:minimall123

V=%2F _# 默认 vhost "/" 的 URL 编码_ put() { curl -s -u $AUTH -X PUT -H "content-type: application/json" "$API/$1" -d "$2"; } post() { curl -s -u $AUTH -X POST -H "content-type: application/json" "$API/$1" -d "$2"; echo; } pub() { _# pub 交换机 routing\_key 消息内容 \[消息头JSON\]_

 local h=${4:-{\\}} local body="{\\"properties\\":{\\"headers\\":$h},\\"routing\_key\\":\\"$2\\","

 body+="\\"payload\\":\\"$3\\",\\"payload\_encoding\\":\\"string\\"}" post "exchanges/$V/$1/publish" "$body"

}

### PUT /api/exchanges/{vhost}/{name} 声明交换机， PUT /api/queues/{vhost}/{name} 声明队列， POST

/api/bindings/{vhost}/e/{交换机}/q/{队列} 创建绑定， POST /api/exchanges/{vhost}/{name}/publish 发 送一条消息。发送接口的返回值 {"routed":true} 表示这条消息至少进入了一个队列， false 表示没有任何 队列接收它，非常适合做路由实验。下面的输出都是在验证机器上真实执行得到的（验证时 V 是 book\_ch46 ）。

## 46.5.1 Direct：routing key 与 binding key 完全相等 MUST KNOW

### Direct 交换机的规则最简单：routing key 与 binding key 逐字符相等才投递。场景：按通知渠道分发，短 信队列只要 sms ，邮件队列只要 email ；系统公告两个渠道都要，于是两个队列都再绑定一个 all 。

### sms demo.direct.sms

### all

### demo.direct

### 生产者 routing key

### direct 交换机

### email demo.direct.email

### all

**Shell**

put exchanges/$V/demo.direct '{"type":"direct","durable":true}' put queues/$V/demo.direct.sms '{"durable":true}'

put queues/$V/demo.direct.email '{"durable":true}' post bindings/$V/e/demo.direct/q/demo.direct.sms '{"routing\_key":"sms"}'

post bindings/$V/e/demo.direct/q/demo.direct.email '{"routing\_key":"email"}' post bindings/$V/e/demo.direct/q/demo.direct.sms '{"routing\_key":"all"}'

post bindings/$V/e/demo.direct/q/demo.direct.email '{"routing\_key":"all"}' for rk in sms email all wechat SMS; do printf '%-8s' $rk; pub demo.direct $rk "hello"; done

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

运行结果（发送部分）：

```
sms     {"routed":true}email   {"routed":true}
all     {"routed":true}wechat  {"routed":false}
SMS     {"routed":false}
```

随后两个队列中各有 2 条消息： `demo.direct.sms` 收到了 `sms` 与 `all` ， `demo.direct.email` 收到了 `email` 与 `all` 。从结果中可以得出三个结论：

1. **一条消息可以进入多个队列**：只要多个绑定的 binding key 相同。“direct 只能一对一”是常见的误解。
2. **没有匹配就丢弃**： `wechat` 没有任何绑定， `routed` 为 `false` 。
3. **区分大小写**： `SMS` 与 `sms` 不相等。

### 46.5.2 Fanout：忽略 routing key，广播给所有绑定的队列 MUST KNOW

**Fanout 交换机**把收到的每一条消息复制给**所有**绑定到它的队列，routing key 和 binding key 都被忽略。场

景：商品价格变了，所有应用实例都要清理自己的本地缓存；同时搜索索引、推荐系统也想知道。

- demo.fanout.a

demo.fanout 生产者 routing key 被忽略 demo.fanout.b

fanout 交换机

- demo.fanout.c

**Shell**

```
put exchanges/$V/demo.fanout '{"type":"fanout","durable":true}'
for q in a b c; do put queues/$V/demo.fanout.$q '{"durable":true}'; done
for q in a b c; do post bindings/$V/e/demo.fanout/q/demo.fanout.$q '{"routing_key":""}'; donepub demo.fanout whatever "price changed"
```

发送返回 `{"routed":true}` ，三个队列各有 1 条消息。routing key 写成 `whatever` 还是空字符串，结果完全

一样。

### 46.5.3 Topic：按“单词”做模式匹配 MUST KNOW

**Topic 交换机**是业务事件最常用的类型。它把 routing key 看成用点号 . 分隔的若干个**单词**，例如 `order.created` 是两个单词， `payment.alipay.refunded` 是三个单词。binding key 中可以使用两个通配符：

- \* （星号）：**恰好匹配一个**单词；
- \# （井号）：匹配**零个或多个**单词。

设计四个队列来验证（图中的 ＃ 就是 # ）：

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### order.＃ demo.topic.all-orders

### order.created demo.topic.created

### demo.topic 生产者

### topic 交换机

### order.\* demo.topic.single

### ＃.cancelled demo.topic.cancelled

**Shell**

put exchanges/$V/demo.topic '{"type":"topic","durable":true}' for q in all-orders created single cancelled; do

 put queues/$V/demo.topic.$q '{"durable":true}' done

post bindings/$V/e/demo.topic/q/demo.topic.all-orders '{"routing\_key":"order.#"}' post bindings/$V/e/demo.topic/q/demo.topic.created '{"routing\_key":"order.created"}' post bindings/$V/e/demo.topic/q/demo.topic.single '{"routing\_key":"order.\*"}' post bindings/$V/e/demo.topic/q/demo.topic.cancelled '{"routing\_key":"#.cancelled"}' for rk in order.created order.paid order.created.vip order order.cancelled \\ refund.order.cancelled user.registered; do

 printf '%-24s' $rk; pub demo.topic $rk "x" done

### 运行结果：

order.created {"routed":true} order.paid {"routed":true}

order.created.vip {"routed":true} order {"routed":true}

order.cancelled {"routed":true} refund.order.cancelled {"routed":true}

user.registered {"routed":false}

### 再用 HTTP API 逐个读出队列中的消息（ POST /api/queues/{vhost}/{name}/get ， ackmode 为 ack\_requeue\_true ，看完放回），整理出每个队列收到了哪些 routing key：

| **队列（binding key）** | **收到的消息** |
| --- | --- |
| demo.topic.all-orders （ order.# ） | order.created 、 order.paid 、 order.created.vip 、 order 、order.cancelled |
| demo.topic.created（ order.created ） | order.created |
| demo.topic.single （ order.\* ） | order.created 、 order.paid 、 order.cancelled |
| demo.topic.cancelled（ #.cancelled ） | order.cancelled 、 refund.order.cancelled |

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### 几个边界情况值得记住：

- order 只有一个单词，却匹配了 order.# ，因为 # 可以匹配**零个**单词；它不匹配 order.\* ，因为 \* 必

### 须恰好匹配一个。

- order.created.vip 有三个单词，匹配 order.# ，不匹配 order.\* 。
- refund.order.cancelled 以 cancelled 结尾，匹配 #.cancelled 。
- user.registered 不匹配任何绑定， routed 为 false 。
- 两个特殊写法：binding key 为单独一个 # 时匹配所有消息，效果等同于 fanout；不含任何通配符时，

### 效果等同于 direct。

### 一条消息进入一个队列只看“是否至少有一个绑定匹配”。同一个队列即使有多个绑定都匹配了同一条消息， 队列里也只会有一份。

## 46.5.4 Headers：按消息头匹配 SHOULD KNOW

### Headers 交换机不看 routing key，而是看消息属性中的 headers 。绑定时给出一组键值对，并用特殊参数

### x-match 指定匹配方式： all 表示所有键值都必须相等， any 表示至少一个相等。

x-match = all

demo.headers.pdf-report

format = pdf，type = report 生产者 demo.headers

headers：format、type headers 交换机 x-match = any

demo.headers.zip-or-log format = zip，type = log

**Shell**

put exchanges/$V/demo.headers '{"type":"headers","durable":true}' put queues/$V/demo.headers.pdf-report '{"durable":true}'

put queues/$V/demo.headers.zip-or-log '{"durable":true}' post bindings/$V/e/demo.headers/q/demo.headers.pdf-report \\

 '{"routing\_key":"","arguments":{"x-match":"all","format":"pdf","type":"report"}}' post bindings/$V/e/demo.headers/q/demo.headers.zip-or-log \\

 '{"routing\_key":"","arguments":{"x-match":"any","format":"zip","type":"log"}}' pub demo.headers ignored h1 '{"format":"pdf","type":"report"}'

pub demo.headers ignored h2 '{"format":"pdf","type":"log"}' pub demo.headers ignored h3 '{"format":"zip"}'

pub demo.headers ignored h4 '{"format":"pdf"}' pub demo.headers ignored h5 '{"format":"png","type":"image"}'

### 五次发送依次返回 true 、 true 、 true 、 false 、 false 。 pdf-report 队列只收到 h1（两个条件都满 足）； zip-or-log 队列收到 h2（ type 是 log ）和 h3（ format 是 zip ）；h4 只满足 format=pdf 一半， 两个绑定都不匹配。

### Headers 交换机能表达“多个维度的组合条件”，但匹配开销比 topic 大，也不如 routing key 直观，实际 项目中很少使用。大多数需求把维度编码进 routing key（例如 report.pdf ），用 topic 交换机就能满足。

## 46.5.5 怎样选择交换机 MUST KNOW

### 实验结束时，用 HTTP API 查看各队列的消息数（ GET /api/queues/{vhost}?columns=name,messages ，真实

### 输出整理）：

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

demo.direct.email 2 demo.direct.sms 2

demo.fanout.a 1 demo.fanout.b 1

demo.fanout.c 1 demo.headers.pdf-report 1

demo.headers.zip-or-log 2 demo.topic.all-orders 5

demo.topic.cancelled 2 demo.topic.created 1

demo.topic.single 3

### rabbitmqctl list\_bindings 能看到全部绑定，headers 绑定的参数显示在最后一列（节选）：

demo.direct demo.direct.email all \[\] demo.direct demo.direct.sms sms \[\]

demo.fanout demo.fanout.a \[\] demo.headers demo.headers.pdf-report \[{"format","pdf"},{"type","report"},{"x-match","all"}\] demo.topic demo.topic.all-orders order.# \[\]

demo.topic demo.topic.single order.\* \[\]

| **类型** | **匹配规则** | **典型场景** |
| --- | --- | --- |
| Direct | routing key 与 binding key 完全相等 | 按类别分发：通知渠道、日志级别、任务类型 |
| Fanout | 忽略 key，发给所有绑定的队列 | 广播：多实例缓存失效、配置刷新 |
| Topic | 按单词匹配， \* 一个、 # 零个或多个 | 业务事件： order.created 、 order.paid ，订阅者按需订阅 |
| Headers | 按消息头键值匹配， x-match 为 all / any | 多维度组合条件，较少使用 |

### MiniMall 的业务事件统一发到一个 topic 交换机 minimall.events ：今天通知与积分服务只订阅

### order.created ，明天审计服务可以订阅 order.# ，退款服务可以订阅 order.cancelled ，生产者无需任何改 动。这也是第 64 章 LearnHub learnhub.events 的设计。

### 常见错误 对路由规则的三个误解

### 误解一：“direct 交换机只能把消息发给一个队列。” 实验中 all 同时进入了两个队列。Direct 只是

### 要求“相等”，并不限制有几个绑定相等。

### 误解二：“ order.\* 能匹配所有订单事件。” \* 只匹配一个单词， order.created.vip 不匹配。想覆 盖任意层级，用 order.# 。

### 误解三：“消息发送成功，就一定进了队列。” basic.publish 本身不报告路由结果， routed: false 是 HTTP API 额外提供的信息。用 Java 客户端发送时，无法路由的消息默认被静默丢弃，要靠 46.7.4 节的 mandatory 与 ReturnsCallback 才能发现。

### 实验完成后，记得删除这些 demo.\* 队列和交换机（ curl -u ... -X DELETE $API/queues/$V/队列名 ，或在 管理界面中删除），以免干扰后面的实验。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### 46.6 Spring Boot 整合 RabbitMQ MUST KNOW

从这一节开始写 Java 代码。完整工程见 配套源码/章节示例/ch46-rabbitmq-basics/ ，它沿用第 39 章的下单 逻辑。为了让工程只依赖 RabbitMQ 一个外部服务，订单数据保存在 H2 内存数据库（MySQL 兼容模式， 表结构与第 19 章 19.12 节的标准表一致）；换成 MySQL 只需要修改数据源配置（第 33 章）。

### 46.6.1 依赖与连接配置 MUST KNOW

在 pom.xml 中加入 AMQP 起步依赖，它会引入 Spring AMQP（ spring-rabbit ）与 RabbitMQ Java 客户 端（ amqp-client ）：

**pom.xml（节选）** **XML** \<dependency\>

 \<groupId\>org.springframework.boot\</groupId\> \<artifactId\>spring-boot-starter-amqp\</artifactId\>

\</dependency\>

连接配置写在 spring.rabbitmq 前缀下：

**src/main/resources/application.yml（节选）** **YAML** spring:

 rabbitmq: host: ${RABBITMQ\_HOST:localhost}

 port: ${RABBITMQ\_PORT:5672} _# AMQP 端口；15672 是管理界面_ username: ${RABBITMQ\_USERNAME:minimall}

 password: ${RABBITMQ\_PASSWORD:minimall123} _# 默认值只用于本地开发_ virtual-host: ${RABBITMQ\_VHOST:/}

 publisher-returns: true _# 开启“退回”：无法路由的消息交还给生产者_ template:

 mandatory: true _# 发送时设置 mandatory 标志_

- host 、 port 、 username 、 password 、 virtual-host ：连接哪台 Broker、用哪个身份、进入哪个 vhost。Spring Boot 的默认值分别是 localhost 、 5672 、 guest 、 guest 、 / ，用户名密码的默认值在

46.4.4 节已经“坑”过我们一次，所以显式配置。

- ${RABBITMQ\_PASSWORD:minimall123} ：先读环境变量，没有时使用冒号后的默认值（第 30 章），生产环 境由部署平台注入真实密码。
- 连接集群时用 spring.rabbitmq.addresses: host1:5672,host2:5672 代替 host 与 port 。
- publisher-returns 与 template.mandatory 让“无法路由的消息”不再悄悄消失，46.7.4 节的调试训练 会演示它们的作用。

### 46.6.2 自动配置做了什么 MUST KNOW

RabbitAutoConfiguration 根据上面的配置创建了一组 Bean，我们直接注入使用即可：

| **Bean** | **作用** |
| --- | --- |
| CachingConnectionFactory | 管理到 Broker 的连接，缓存并复用信道（46.3.3 节） |
| RabbitTemplate | 发送消息（也可以同步拉取消息）的模板类 |
| RabbitAdmin （ AmqpAdmin ） | 把容器中所有 Exchange 、 Queue 、 Binding Bean 声明到 Broker 上 |

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

| **Bean** | **作用** |
| --- | --- |
| SimpleRabbitListenerContainerFactory | 为每个 @RabbitListener 创建监听容器 |
| RabbitMessagingTemplate | 基于 Spring Messaging 抽象的发送模板，较少使用 |

### 有两个行为初学者经常感到意外：

1. **连接是懒创建的。** 应用启动时并不立刻连接 Broker，而是等到第一次真正需要时（监听容器启动，或第 一次发送消息）。
2. **声明发生在连接建立的那一刻。** RabbitAdmin 注册了一个连接监听器，每当新连接建立（包括断线重连之

### 后），就把所有交换机、队列、绑定声明一遍。

### 验证时用 --spring.rabbitmq.listener.simple.auto-startup=false 关闭监听容器的自动启动，再调用一次 下单接口，日志清楚地显示：连接是在 HTTP 请求线程第一次发送消息时才建立的（真实日志，节选）：

09:25:14.891 INFO \[http-nio-18046-exec-1\] OrderService - order created, orderNo=20261102012514779801101, total=12999.00

09:25:14.948 INFO \[http-nio-18046-exec-1\] CachingConnectionFactory - Attempting to connect to: \[localhost:5672\]

09:25:15.101 INFO \[http-nio-18046-exec-1\] CachingConnectionFactory - Created new connection: rabbitConnectionFactory#5cc1bf20:0/SimpleConnection@2e83d037

 \[delegate=amqp://minimall@127.0.0.1:5672/book\_ch46, localPort=49993\] 09:25:15.186 INFO \[http-nio-18046-exec-1\] OrderEventRelay - event published,

 routingKey=order.created, eventId=4fa20cbf-..., orderNo=20261102012514779801101

### 正常启动（监听容器自动启动）时，这两行 CachingConnectionFactory 日志出现在 Tomcat started 之后、 Started MiniMallApplication 之前：

### 应用启动

创建 CachingConnectionFactory、RabbitTemplate、RabbitAdmin，此时还没有连接

监听容器启动（SmartLifecycle）

### 建立第一条连接

日志：Attempting to connect / Created new connection

连接监听器回调

### RabbitAdmin 声明拓扑

exchange.declare、queue.declare、queue.bind

每个监听容器打开自己的信道

### 开始消费

basic.qos 设置预取数量，basic.consume 订阅队列

## 46.6.3 声明交换机、队列与绑定 MUST KNOW

### 把交换机、队列、绑定声明为 Bean， RabbitAdmin 会在连接建立时自动创建它们：

**src/main/java/com/example/minimall/config/RabbitMqConfig.java（声明部分）** **Java**

@Configuration public class RabbitMqConfig {

 public static final String EVENTS\_EXCHANGE = "minimall.events"; public static final String NOTIFICATION\_QUEUE = "minimall.notification.queue";

 public static final String POINTS\_QUEUE = "minimall.points.queue";

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

 @Bean public TopicExchange eventsExchange() {

 return ExchangeBuilder.topicExchange(EVENTS\_EXCHANGE).durable(true).build(); }

 @Bean public Queue notificationQueue() {

 return QueueBuilder.durable(NOTIFICATION\_QUEUE).build(); }

 @Bean public Queue pointsQueue() {

 return QueueBuilder.durable(POINTS\_QUEUE).build(); }

 @Bean public Binding notificationBinding() {

 return BindingBuilder.bind(notificationQueue()).to(eventsExchange()) .with(OrderCreatedEvent.ROUTING\_KEY);

 }

 @Bean public Binding pointsBinding() {

 return BindingBuilder.bind(pointsQueue()).to(eventsExchange()) .with(OrderCreatedEvent.ROUTING\_KEY);

 } _// ... 消息转换器与退回回调见 46.6.6、46.7.4 节_

}

### 逐个解释：

- **名字定义成常量**。交换机名、队列名会在声明、发送、监听三个地方出现，任何一处拼错都会导致消息 “消失”（46.6.5 节的调试训练），用常量让编译器帮你检查。
- **ExchangeBuilder.topicExchange(...).durable(true)** ：持久化（durable）的交换机在 Broker 重启后依 然存在。类似地还有 directExchange 、 fanoutExchange 、 headersExchange 。
- **QueueBuilder.durable(name)** ：持久化的队列，非独占、不自动删除。对应的

### QueueBuilder.nonDurable(name) 创建的队列在 Broker 重启后消失。队列持久化只保证“队列还在”， 消息能否保留还取决于消息本身是否持久化（第 47 章）。

- **BindingBuilder.bind(队列).to(交换机).with(binding key)** ：创建绑定。绑定 fanout 交换机时没有 .with(...) 。
- **在 @Bean 方法中直接调用 notificationQueue()** 不会创建第二个队列对象： @Configuration 类被 CGLIB

### 代理，方法调用会被拦截并返回容器中的同一个单例（第 28 章）。

- 需要一次声明很多对象时，可以返回一个 Declarables （把多个 Queue 、 Binding 放进一个 Bean），第

### 64 章 LearnHub 就是这样做的。

### 应用启动后，到 Broker 中确认声明的结果（真实输出，省略了 amq.\* 内置交换机）：

$ rabbitmqctl list\_exchanges name type durable minimall.events topic true

direct true $ rabbitmqctl list\_queues name durable messages consumers

minimall.notification.queue true 0 1 minimall.points.queue true 0 1

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

名字为空、类型为 direct 的那一行就是默认交换机（46.3.5 节）。两个队列各有 1 个消费者，就是下面要写 的两个监听器。

**开发者思维** **拓扑写在代码里，还是由运维在管理界面里建？**

写在代码里的好处是：新环境（同事的电脑、测试环境、CI）启动应用就能得到完全一致的拓扑，拓扑

变更也随代码一起评审、一起回滚。AMQP 的声明是**幂等**的：对象已存在且参数相同，什么也不发生。

代价是：参数一旦与 Broker 中已有的对象不一致（例如有人在管理界面里把队列建成了非持久化的）， 声明就会失败，报 `PRECONDITION_FAILED` （练习 46-12 会真实复现它带来的诡异故障）。另外，有些公 司的生产环境不给应用 configure 权限，拓扑统一由运维创建，这时可以设置

`spring.rabbitmq.dynamic=false` 让 Spring Boot 不创建 `RabbitAdmin` ，代码只负责收发。无论采用哪 种方式，都要保证“一份拓扑定义、所有环境一致”。

### 46.6.4 发送消息：RabbitTemplate MUST KNOW

发送只需要一行：

**Java**

```
rabbitTemplate.convertAndSend(RabbitMqConfig.EVENTS_EXCHANGE, OrderCreatedEvent.ROUTING_KEY, event);
```

`convertAndSend(exchange, routingKey, object)` 做了三件事：用**消息转换器（MessageConverter）** 把

Java 对象转换成 `Message` （消息体字节 + 属性）；从 `CachingConnectionFactory` 借一个信道；执行 `basic.publish` ，把消息交给指定交换机。方法正常返回只表示“消息已经交给了客户端去发送”，不表示消 息已经到达队列，更不表示已经被消费。

常用的重载方法：

| **方法** | **说明** |
| --- | --- |
| `convertAndSend(exchange, routingKey, object)` | 最常用，三个参数都显式给出 |
| `convertAndSend(exchange, routingKey, object,postProcessor)` | 转换之后、发送之前再修改消息，例如设置 `message_id`（46.8.2 节） |
| `convertAndSend(routingKey, object)` | **两个参数**：发到模板的默认交换机（未配置时就是 `""` ） |
| `send(exchange, routingKey, message)` | 自己构造 `Message` ，不经过转换器 |

**常见错误** **把交换机名当成两个参数版本的第一个参数**

**错误写法**：

**Java**

` rabbitTemplate.convertAndSend("minimall.events", event);    `` //  `_以为第一个参数是交换机_

**后果**：两个参数的重载中，第一个参数是 **routing key**，消息被发往默认交换机，routing key 是 `minimall.events` 。默认交换机上没有叫这个名字的队列，消息被丢弃。验证时开启了退回回调，得到 的真实日志是：

```
ERROR [rabbitConnectionFactory1] RabbitMqConfig - message returned, exchange=,    routingKey=minimall.demo.events, replyCode=312, replyText=NO_ROUTE
```

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### （验证用的交换机名是 minimall.demo.events ，注意 exchange= 后面是空的。）

### 正确写法：发送业务事件时始终使用三个参数的版本，交换机名与 routing key 都用常量。

## 46.6.5 接收消息：@RabbitListener MUST KNOW

### 通知服务的消费者：

**src/main/java/com/example/minimall/mq/NotificationListener.java** **Java**

@Component public class NotificationListener {

 private static final Logger log = LoggerFactory.getLogger(NotificationListener.class);

 private final NotificationService notificationService;

 public NotificationListener(NotificationService notificationService) { this.notificationService = notificationService;

 }

 @RabbitListener(id = "notification", queues = RabbitMqConfig.NOTIFICATION\_QUEUE) public void onOrderCreated(OrderCreatedEvent event) {

 log.info("received OrderCreatedEvent, eventId={}, orderNo={}", event.eventId(), event.orderNo());

 notificationService.sendOrderCreatedSms(event); }

}

### 积分服务的 PointsListener 结构相同，监听 minimall.points.queue ，调用 PointsService.addForOrder(event) 。一个 @RabbitListener 背后发生了这些事：

1. 启动时，Spring 为每个 @RabbitListener 方法创建一个**监听容器** **（SimpleMessageListenerContainer）**。 id 是容器的名字，也是消费者线程名的前缀，日志里的 \[notification-1\] 就来自这里；不写 id 时线程名形如

### org.springframework.amqp.rabbit.RabbitListenerEndpointContainer#0-1 ，很难分辨。

2. 容器打开一个信道，先发 basic.qos 设置预取数量（默认 250），再发 basic.consume 订阅队列。
3. Broker 推送消息后，容器用消息转换器把消息体转换成**方法参数的类型**（这里是 OrderCreatedEvent ），

### 然后调用方法。

4. 方法正常返回，容器向 Broker 发送 basic.ack ，Broker 删除这条消息。这是 Spring 默认的 AUTO 确认

### 模式。

5. 方法抛出异常，容器默认拒绝消息并让它重新入队，消息会被再次投递。这里的细节（重试次数、死信、

### 手动确认）是第 47 章的重点。

### 在 HTTP API 中查看消费者（ GET /api/consumers/{vhost} ，真实输出，提取了关键字段）：

minimall.notification.queue amq.ctag-zLNNzwcYpKLHB1OUqYyC8g prefetch\_count=250 ack\_required=true minimall.points.queue amq.ctag-wTs8ebheIhCpBzhXmwgndA prefetch\_count=250 ack\_required=true

### ack\_required=true 说明 Broker 在等待消费者确认，消息处理完之前一直处于“未确认（Unacked）”状 态，消费者崩溃时这些消息会重新投递给其他消费者。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### 调试训练 通知服务一条消息都没处理，积分却到账了

### 现象（Symptom）：通知团队把监听器改成了自己声明队列的写法，部署后没有任何报错。用户反馈

### “收不到下单短信”，积分却一分不少。管理界面的 Queues and Streams 页中， minimall.notification.queue 的 Ready 消息数一直在涨。

### 错误信息（Error Message）：没有任何错误日志。 rabbitmqctl 的真实输出：

$ rabbitmqctl list\_queues name messages\_ready messages\_unacknowledged consumers minimall.notification.queue 2 0 0

minimall.points.queue 0 0 1 minimall.notifcation.queue 0 0 1

$ rabbitmqctl list\_bindings source\_name destination\_name routing\_key minimall.notifcation.queue minimall.notifcation.queue

minimall.events minimall.notification.queue order.created minimall.events minimall.points.queue order.created

### 可能原因（Possible Causes）：1. 监听器监听的队列名与绑定到交换机的队列名不一致；2. 监听容器 没有启动（ auto-startup: false ，或者监听器类没有被 Spring 扫描到）；3. 消费者在处理中卡住（那 样会有 Unacked 消息，而不是 Ready）。

**排查过程（Investigation）**：1. minimall.notification.queue 有 2 条 Ready 消息但**消费者为 0**：消 息到了，没人取，排除原因 3。2. 列表里多了一个陌生的队列 minimall.notifcation.queue （少了一个 字母 i），它有 1 个消费者、0 条消息。3. 绑定列表中，它只有默认交换机的自动绑定，没有绑定到 minimall.events ，所以永远收不到订单事件。4. 回到代码，找到这一行：

**Java**

@RabbitListener(id = "notification", queuesToDeclare = @Queue("minimall.notifcation.queue"))

### 根本原因（Root Cause）： queuesToDeclare 会在队列不存在时自动创建它。队列名拼错之后，监听器

### 开开心心地监听着一个自己创建的、没有任何绑定的空队列，真正的队列没人消费。

### 修复（Fix）：使用常量，并且只监听已经声明好的队列：

**Java**

@RabbitListener(id = "notification", queues = RabbitMqConfig.NOTIFICATION\_QUEUE)

### 重新部署后，积压的 2 条消息在应用启动后 1 秒之内就被处理完了（时间解耦的真实体现）。最后在管

### 理界面中删除多余的 minimall.notifcation.queue 。

### 预防（Prevention）：队列名只在一处定义；上线后检查“每个业务队列的消费者数大于 0”，并对 Ready 消息数设置告警（第 54 章）。

### 对比一下：如果写的是 queues = "minimall.notifcation.queue" （监听一个不存在的队列，又不让它自

### 动创建），Spring Boot 默认的 missing-queues-fatal: true 会让问题在启动时就暴露。验证时的真实 日志（节选）：容器每 5 秒重试一次，3 次之后放弃，应用启动失败。

WARN BlockingQueueConsumer - Failed to declare queue: minimall.notifcation.queue WARN BlockingQueueConsumer - Queue declaration failed; retries left=3

Caused by: com.rabbitmq.client.ShutdownSignalException: channel error; protocol method: #method\<channel.close\>(reply-code=404, reply-text=NOT\_FOUND - no queue

 'minimall.notifcation.queue' in vhost 'book\_ch46', class-id=50, method-id=10) ERROR SimpleMessageListenerContainer - Consumer threw missing queues exception, fatal=true ERROR SpringApplication - Application run failed

Caused by: org.springframework.amqp.rabbit.listener.QueuesNotAvailableException: Cannot

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

 prepare queue for listener. Either the queue doesn't exist or the broker will not allow us to use it.

### 启动失败看起来更“吓人”，但它比悄无声息地不消费好得多：尽早、响亮地失败，是设计健壮系统的 重要原则。

## 46.6.6 消息转换器：Java 对象怎样变成字节 MUST KNOW

### 消息体只是字节数组， OrderCreatedEvent 对象要变成字节、再从字节变回对象，靠的是

### MessageConverter 。不做任何配置时，Spring 使用 SimpleMessageConverter ：

- String → 文本字节， content\_type 为 text/plain ；
- byte\[\] → 原样发送；
- 实现了 Serializable 的对象 → **Java 原生序列化**， content\_type 为 application/x-java-serialized-

### object ；

- 其他对象 → 直接抛出异常。

### Java 原生序列化在第 14 章已经分析过：二进制格式在管理界面里不可读，只有 Java 程序能解析，类结构稍 有变化就可能反序列化失败，还存在反序列化漏洞的风险。Spring AMQP 因此默认不信任任何类，反序列化 时报 SecurityException （练习 46-15）。跨服务传递的消息应该使用 JSON。

### 配置 JSON 转换器只需要声明一个 MessageConverter Bean，Spring Boot 会把它同时用于 RabbitTemplate （发送）和所有监听容器（接收）：

**RabbitMqConfig.java（续）** **Java**

_/\*\* JSON 消息转换器：复用 Spring Boot 配置好的 ObjectMapper，只信任事件所在的包 \*/_ @Bean

public MessageConverter jsonMessageConverter(ObjectMapper objectMapper) { return new Jackson2JsonMessageConverter(objectMapper, "com.example.minimall.event"); }

### 两个参数都有讲究：

1. **传入 Spring Boot 自动配置的 ObjectMapper** ，而不是使用无参构造器。测试 OrderCreatedEventJsonTest 对比了两种写法（真实输出，节选）：

new Jackson2JsonMessageConverter() body = {"eventId":"5f0c7a8e-...","schemaVersion":1, "occurredAt":1773541800.000000000,"orderId":21,...}

contentType = application/json \_\_TypeId\_\_ = com.example.minimall.event.OrderCreatedEvent

body = {"eventId":"5f0c7a8e-3d1b-4c55-9a77-2b1e8d9c4f10","schemaVersion":1, "occurredAt":"2026-03-15T02:30:00Z","orderId":21,"orderNo":"20260315023000123456789", "userId":7,"totalAmount":12999.00}

fromMessage = OrderCreatedEvent\[eventId=5f0c7a8e-3d1b-4c55-9a77-2b1e8d9c4f10, schemaVersion=1, occurredAt=2026-03-15T02:30:00Z, orderId=21, ...\]

无参构造器内部的 ObjectMapper 把 Instant 写成了秒数 1773541800.000000000 ；Boot 的 ObjectMapper 写成 ISO-8601 字符串，与全书 REST API 的 JSON 风格一致（第 31 章），其他语言的消费者也更容易解 析。 2. **受信任的包（trusted packages）**。转换器在消息头 \_\_TypeId\_\_ 中写入了类的全名。消费者在无法 从方法参数推断类型时（例如类级 @RabbitListener 配合多个 @RabbitHandler 方法，一个队列里有多种消

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

息），会按这个头部创建对象；如果不加限制，伪造的消息可以让消费者实例化任意类。只信任事件所在的 包，包外的类型被拒绝（测试中的真实输出）：

java.lang.IllegalArgumentException: The class 'com.example.minimall.dto.OrderResponse' is not in the trusted packages: \[java.util, java.lang, com.example.minimall.event\]. ...

那么消费者到底按什么类型反序列化？规则是：**能从监听器方法的参数推断出类型时，以参数类型为准，忽略** **\_\_TypeId\_\_** （参数写成 Map 时得到的是一个 LinkedHashMap ；写成 Object 时 Spring 不做转换，方法收到 的是原始的 Message 对象）；推断不出来时，才使用 \_\_TypeId\_\_ 头并检查受信任的包。这意味着通知服务 和订单服务可以各自定义自己的事件类，包名不同也没关系，46.8.4 节会利用这一点。 最后看看这条消息在 Broker 里的真实样子。关闭监听容器后下单，在管理界面的 Get messages 中（或 HTTP API）读取 minimall.points.queue 中的消息：

exchange minimall.events routing\_key order.created

properties message\_id = 9b83b6c9-3e4b-47fd-a8d0-665388ca848d delivery\_mode = 2, priority = 0

 content\_type = application/json, content\_encoding = UTF-8 headers = {\_\_TypeId\_\_: com.example.minimall.event.OrderCreatedEvent,

 spring\_listener\_return\_correlation: 3ec9eaff-...} payload {"eventId":"9b83b6c9-3e4b-47fd-a8d0-665388ca848d","schemaVersion":1,

 "occurredAt":"2026-11-02T01:51:23.903466Z","orderId":1, "orderNo":"20261102015123819554653","userId":7,"totalAmount":12999.00}

delivery\_mode = 2 表示持久化消息（Spring AMQP 默认如此，第 47 章）； message\_id 来自 46.8.2 节； spring\_listener\_return\_correlation 是开启退回功能后 Spring 自动加上的头，用于把退回的消息与发送请 求对应起来。

**版本说明** **Spring Boot 4 / Spring AMQP 4 的变化**

- Spring Boot 4 基于 Jackson 3， Jackson2JsonMessageConverter 被标记为将要移除，对应的新类是 JacksonJsonMessageConverter ；受信任包的报错文本相同。附录 D 的实测还发现，两者对 LocalDateTime 的默认写法不同（3.5 为数组 \[2026,3,15,10,0\] ，4.x 为 ISO 字符串），这也是本 书事件中的时间统一使用 Instant 、并且显式传入 Boot 的 ObjectMapper 的原因之一。
- 自动配置类拆分到了独立模块： RabbitTemplateCustomizer 的包名从 org.springframework.boot.autoconfigure.amqp 变为

org.springframework.boot.amqp.autoconfigure （模块 spring-boot-amqp ）。起步依赖仍叫 spring-boot-starter-amqp 。

- 监听器重试的配置项 spring.rabbitmq.listener.simple.retry.max-attempts 在 Boot 4 中改为 max-retries ，第 47 章详细说明。

**调试训练** **生产者发的是 JSON，消费者却说 Cannot convert from \[\[B\]** **现象（Symptom）**：一次重构中，有人把 RabbitMqConfig 里的 jsonMessageConverter Bean 当成 “没用的代码”删掉了。新版本上线后，队列里积压的旧消息瞬间清零，却一条短信也没发出；之后的 新订单，连消息都没有发出去，下单接口却一切正常。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### 错误信息（Error Message）：去掉 jsonMessageConverter Bean 之后真实运行的日志（节选）。消费 端：

WARN \[notification-1\] ConditionalRejectingErrorHandler - Execution of Rabbit message listener failed.

Caused by: org.springframework.messaging.converter.MessageConversionException: Cannot convert from \[\[B\] to \[com.example.minimall.event.OrderCreatedEvent\] for GenericMessage \[payload=byte\[193\], headers={..., contentType=application/json,

 \_\_TypeId\_\_=com.example.minimall.event.OrderCreatedEvent, ...}\] WARN \[notification-1\] ConditionalRejectingErrorHandler$DefaultExceptionStrategy - Fatal message conversion error; message rejected; it will be dropped or routed to a dead letter exchange, if so configured: (Body:'\[B@4e88713b(byte\[193\])' ...

### 生产端（下单接口仍返回 201）：

ERROR \[http-nio-18046-exec-2\] TransactionSynchronizationUtils - TransactionSynchronization .afterCompletion threw exception

java.lang.IllegalArgumentException: SimpleMessageConverter only supports String, byte\[\] and Serializable payloads, received: com.example.minimall.event.OrderCreatedEvent

at org.springframework.amqp.support.converter.SimpleMessageConverter.createMessage(...) at org.springframework.amqp.rabbit.core.RabbitTemplate.convertAndSend(...)

at com.example.minimall.mq.OrderEventRelay.onOrderCreated(OrderEventRelay.java:27)

### 可能原因（Possible Causes）：1. 一端配置了 JSON 转换器，另一端没有；2. 自定义了 RabbitTemplate 或监听容器工厂 Bean，却没有给它设置转换器；3. 生产者与消费者的 JSON 字段不兼 容（那样报的是 Jackson 的异常，而不是 \[\[B\] ）。

**排查过程（Investigation）**：1. Cannot convert from \[\[B\] 中的 \[B 是 byte\[\] 在 JVM 中的类型名 称（第 5 章介绍过 \[I 表示 int 数组），意思是“我手里只有原始字节，不知道怎样变成 OrderCreatedEvent ”，说明消费端没有能处理 application/json 的转换器。2. 日志中消息头明明写着 contentType=application/json ，消费端的 SimpleMessageConverter 却不认识它。3. 生产端的异常同 样指向 SimpleMessageConverter 。4. 检查配置类， MessageConverter Bean 不存在。 **根本原因（Root Cause）**：缺少 Jackson2JsonMessageConverter 。消费端：转换失败被 Spring 视为 “重试多少次也不会成功”的致命错误，消息被**拒绝且不重新入队**，没有配置死信交换机时直接丢弃， 所以队列清零而没有任何业务效果。生产端：record 没有实现 Serializable ，

### SimpleMessageConverter 拒绝转换；异常从 AFTER\_COMMIT 监听器中抛出，被事务同步机制记录为 ERROR 后吞掉（第 39 章 39.9.4 节），订单照常创建，消息却没有发出。

### 修复（Fix）：两端都声明 46.6.6 节的 jsonMessageConverter Bean；自定义了 RabbitTemplate 或

### SimpleRabbitListenerContainerFactory 时，记得调用 setMessageConverter(...) 。

### 预防（Prevention）：用单元测试锁定消息契约（ OrderCreatedEventJsonTest 直接调用转换器，不需

### 要 Broker）；为消费队列配置死信交换机，让转换失败的消息留下来等待排查，而不是被丢弃（第 47 章）。

### 最佳实践 把消息格式当成接口契约来测试

### 消息是服务之间的接口，和 REST API 一样需要契约测试。 OrderCreatedEventJsonTest 的四个用例覆盖 了：record 能往返转换、时间格式是 ISO-8601、生产者新增字段时旧消费者不报错、包外类型被拒 绝。这类测试运行只要几秒、不需要 RabbitMQ，却能在提交代码之前发现大部分序列化问题。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### 46.7 四种消息模型 MUST KNOW

### 交换机类型是 Broker 提供的“积木”，把积木组合起来，就得到了四种最常用的消息模型：Work Queue （工作队列）、Publish/Subscribe（发布订阅）、Routing（路由）、Topics（主题）。本节在 Spring Boot 中逐一实现，每种模型都用一个 Spring profile 隔离，启动参数见配套源码的 README。

## 46.7.1 Work Queue：多个消费者竞争同一个队列 MUST KNOW

### 工作队列（Work Queue） 模型中，多个消费者监听同一个队列，每条消息只会交给其中一个消费者。它用 来把耗时任务分摊给多个工作者，例如生成发票 PDF、给图片打水印。

fast-worker

prefetch

100 ms / 条

| TaskDemoController | 默认交换机 |  |
| --- | --- | --- |
|  |  | minimall.demo.task.queue |
| 发送 task-1 … task-20 | routing key = 队列名 |  |

slow-worker

prefetch

500 ms / 条

### 为了看清分发规则，故意让两个消费者的速度相差 5 倍（比如一台新机器和一台旧机器）：

**src/main/java/com/example/minimall/demo/workqueue/TaskWorkers.java（节选）** **Java**

@RabbitListener(id = "fast-worker", queues = WorkQueueDemoConfig.TASK\_QUEUE) public void fastWorker(String task) throws InterruptedException {

 Thread.sleep(100); finish("fast", fastCount, task); _// 计数并打印日志，全部完成时打印总耗时_

}

@RabbitListener(id = "slow-worker", queues = WorkQueueDemoConfig.TASK\_QUEUE) public void slowWorker(String task) throws InterruptedException {

 Thread.sleep(500); finish("slow", slowCount, task);

}

### 发送端一次发出 20 个任务，交换机写空字符串，发给默认交换机：

**Java**

for (int i = 1; i \<= count; i++) { rabbitTemplate.convertAndSend("", WorkQueueDemoConfig.TASK\_QUEUE, "task-" + i); }

### 先用 Spring 的默认设置运行（真实日志，节选）：

09:36:31.557 INFO \[fast-worker-1\] TaskWorkers - fast done task-2 (total 1) 09:36:31.680 INFO \[fast-worker-1\] TaskWorkers - fast done task-4 (total 2)

09:36:31.949 INFO \[slow-worker-1\] TaskWorkers - slow done task-1 (total 1) ……

09:36:32.561 INFO \[fast-worker-1\] TaskWorkers - fast done task-20 (total 10) 09:36:32.966 INFO \[slow-worker-1\] TaskWorkers - slow done task-5 (total 3)

…… 09:36:36.535 INFO \[slow-worker-1\] TaskWorkers - slow done task-19 (total 10)

09:36:36.535 INFO \[slow-worker-1\] TaskWorkers - all 20 tasks done in 5152 ms: fast=10, slow=10

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

两个消费者**各拿了 10 个**：快的拿走所有偶数号，慢的拿走所有奇数号。快的在 1 秒内做完，然后闲着；慢的 又干了 4 秒。这就是 RabbitMQ 的默认分发方式**轮询（Round-robin）**：按顺序把消息轮流推给每个消费 者，不管它忙不忙。

问题出在**预取（Prefetch）**。消费者订阅时用 `basic.qos` 告诉 Broker：“我最多可以同时持有 N 条还没确 认的消息。”Spring AMQP 的默认值是 **250**

（ `AbstractMessageListenerContainer.DEFAULT_PREFETCH_COUNT` ），在 20 条消息面前等于没有限制，于是消 息一到达就被平均推给了两个消费者，慢消费者的本地缓冲里压着 10 条，快消费者想帮忙也拿不到。 把预取改成 1：

**Shell**

```
java -jar target/ch46-rabbitmq-basics-0.0.1-SNAPSHOT.jar \
  --spring.profiles.active=work-queue --spring.rabbitmq.listener.simple.prefetch=1
```

再发 20 个任务（真实日志，节选）：

```
09:37:50.392  INFO [fast-worker-1] TaskWorkers - fast done task-2 (total 1)09:37:50.535  INFO [fast-worker-1] TaskWorkers - fast done task-3 (total 2)
09:37:50.783  INFO [slow-worker-1] TaskWorkers - slow done task-1 (total 1)……
09:37:52.214  INFO [fast-worker-1] TaskWorkers - fast done task-20 (total 16)09:37:52.353  INFO [slow-worker-1] TaskWorkers - slow done task-17 (total 4)
09:37:52.354  INFO [slow-worker-1] TaskWorkers - all 20 tasks done in 2161 ms: fast=16, slow=4
```

每个消费者手里最多只有 1 条未确认的消息，处理完、确认之后才能拿下一条。快的消费者确认得快，自然 拿得多：16 比 4，总耗时从 5152 ms 降到 2161 ms。这种“谁有空谁来”的分发方式叫**公平分发（Fair** **Dispatch）**。

处理过程中用 `rabbitmqctl list_queues name messages_ready messages_unacknowledged` 拍一张“快照” （各发 100 个任务，在发送后两三秒时查看，真实输出）更能说明预取的含义：

| **预取** | **就绪（Ready）** | **未确认（Unacked）** | **全部完成耗时** | **fast / slow** |
| ---: | ---: | ---: | --- | --- |
| 250（默认） | 0 | 65 | 25749 ms | 50 / 50 |
| 1 | 74 | 2 | 9229 ms | 82 / 18 |

预取为 250 时，消息几乎全部离开了队列，压在两个消费者的本地缓冲中（Unacked）；预取为 1 时，绝大 多数消息留在队列里（Ready），每个消费者只拿着正在处理的那 1 条。

**通俗理解** **食堂打饭的两种排法** 预取 250 像开饭前就把 100 份盒饭平均分给两个打饭窗口：A 窗口阿姨手快，早早发完就闲着；B 窗口 阿姨手慢，前面排着长队，A 窗口却帮不上忙。

预取 1 像所有盒饭放在中间的保温柜里，每个窗口一次只拿一份，发完再去柜子里拿下一份。手快的窗 口自然发得多，柜子里的盒饭也不会被提前“占住”。

回到技术上：保温柜是队列（Ready 消息），窗口手里的盒饭是未确认消息（Unacked），“一次最多 拿几份”就是 prefetch。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

预取不是越小越好。每处理完一条消息都要等确认送达、Broker 再推下一条，预取为 1 时消费者在两条消息 之间总有一个网络往返的空档。处理每条消息只需要几毫秒的场景，这个空档会明显降低吞吐量。

**最佳实践** **按任务特点设置 prefetch 与并发**

- **处理快、耗时均匀**（每条几毫秒）：保留默认值 250，或者设置几十到几百，减少网络往返。
- **处理慢、耗时差异大**（每条几百毫秒以上，调用外部接口、生成文件）：设置 1 到 10，让消息留在 队列中按需分配；扩容实例时新实例立刻能分到活干。
- **需要更多并发**：先调 spring.rabbitmq.listener.simple.concurrency （每个监听器的消费者线程 数，默认 1）与 max-concurrency ，再考虑增加应用实例。
- 无论怎样调整，都要监控队列的 Ready 与 Unacked 数量，它们是判断“消费跟不跟得上”的最直 接指标（第 47、54 章）。

### 46.7.2 发布订阅：每个订阅者都收到一份 MUST KNOW

**发布订阅（Publish/Subscribe）** 模型中，一条消息要送达**每一个**订阅者。用 fanout 交换机，每个订阅者 绑定**自己的**队列。

典型场景来自第 45 章的多级缓存：每台 MiniMall 实例在本地内存中缓存了商品详情，商品被修改后，**所有** 实例都要清理自己的本地缓存。每个实例需要一个只属于自己的队列，而且实例下线后这个队列应该自动消

| 失。Spring AMQP 的  | AnonymousQueue |  正好满足： |
| --- | --- | --- |
| @Bean |  |  |
| public FanoutExchange | cacheFanout() { |  |

**（节选）** **Java**

 return ExchangeBuilder.fanoutExchange(CACHE\_FANOUT).durable(true).build(); }

_/\*\* 每个实例一个匿名队列：名字随机、独占、断开连接后自动删除 \*/_ @Bean

public Queue instanceQueue() { return new AnonymousQueue();

} @Bean

public Binding instanceBinding() { return BindingBuilder.bind(instanceQueue()).to(cacheFanout());

}

监听器用 SpEL 表达式 #{instanceQueue.name} 取出匿名队列运行时生成的名字：

**Java**

@RabbitListener(id = "cache-evict", queues = "#{instanceQueue.name}") public void onProductChanged(Long productId) {

 log.info("instance {} evicts local cache: minimall:product:{}", instance, productId); }

启动两个实例（第二个用 --server.port=0 随机端口， --demo.instance-name=B ），调用一次 POST /api/demo/products/15/changed ，两个实例**同时**收到了（真实日志，来自两个进程）：

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

09:40:27.644 INFO \[cache-evict-1\] CacheBroadcastDemo - instance B evicts local cache: minimall:product:15

| Broker 中多了两个以 spring.gen- |  |  开头的队列（真实输出）： |  |  |
| --- | --- | --- | --- | --- |
| $ rabbitmqctl list\_queues name durable exclusive auto\_delete consumers |  |  |  |  |
| spring.gen-X\_PoEvd\_ShKNfKWx\_lnIGQ | false | true | true | 1 |
| spring.gen-N7bQzoM\_SUqFvLwJby9RvQ | false | true | true | 1 |

### 非持久、独占（Exclusive）、自动删除（Auto-delete）：独占队列只能被创建它的那条连接使用，连接断

### 开时随之删除。停止两个实例后再查询，这两个队列已经不见了。

### 匿名队列适合“错过了也无所谓”的广播：实例下线期间的缓存失效消息，重启后本地缓存本来就是空的。业 务事件则不同：积分服务重启期间的订单事件必须保留，所以每个订阅服务都要有一个持久化、有固定名字的 队列，46.10 节的通知队列与积分队列就是这样。

### 常见错误 所有实例共用一个有名字的队列来做广播

### 错误写法：把 new AnonymousQueue() 换成 QueueBuilder.durable("minimall.cache.evict.queue").build() ，以为“大家都监听这个队列就都能收 到”。

### 后果：多个实例监听同一个队列，就变成了 46.7.1 节的 Work Queue，每条消息只有一个实例收到。 练习 46-8 中的真实运行结果是：4 次商品变更，A、B 两个实例轮流各清理了 2 次，另外一半实例上的 缓存一直是旧的。

### 正确写法：广播时“一个订阅者一个队列”。按实例广播用 AnonymousQueue ；按服务订阅用“服务名 +

### 用途”命名的持久化队列，同一服务的多个实例共享这个队列（它们之间是竞争关系，这正是我们想要 的）。

## 46.7.3 路由：direct 交换机按类别投递 MUST KNOW

### 路由（Routing） 模型用 direct 交换机，按 routing key 把消息投递给不同的队列。这一次换一种声明方 式：在 @RabbitListener 的 bindings 属性中用 @QueueBinding 同时声明队列、交换机和绑定：

**src/main/java/com/example/minimall/demo/routing/RoutingDemoListeners.java（节选）** **Java**

@RabbitListener(id = "sms-sender", bindings = @QueueBinding( value = @Queue(name = "minimall.demo.sms.queue"),

 exchange = @Exchange(name = NOTIFY\_EXCHANGE, type = ExchangeTypes.DIRECT), key = {"sms", "all"}))

public void sms(String content, @Header(AmqpHeaders.RECEIVED\_ROUTING\_KEY) String key) { log.info("\[sms\] key={}, content={}", key, content);

} _// email-sender 与之相同，key = {"email", "all"}，队列为 minimall.demo.email.queue_

### @Header(AmqpHeaders.RECEIVED\_ROUTING\_KEY) 把消息到达时的 routing key 注入为方法参数，方便观察。启 动后依次发送 sms 、 email 、 all 、 wechat 四条消息（真实日志，节选，省略了时间与级别）：

\[main\] RoutingDemoRunner - send exchange=minimall.demo.notify, routingKey=sms \[sms-sender-1\] RoutingDemoListeners - \[sms\] key=sms, content=验证码 120938

\[main\] RoutingDemoRunner - send exchange=minimall.demo.notify, routingKey=email \[email-sender-1\] RoutingDemoListeners - \[email\] key=email, content=电子发票已开具

\[main\] RoutingDemoRunner - send exchange=minimall.demo.notify, routingKey=all

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

\[sms-sender-1\] RoutingDemoListeners - \[sms\] key=all, content=系统将于 2:00 维护 \[email-sender-1\] RoutingDemoListeners - \[email\] key=all, content=系统将于 2:00 维护

\[main\] RoutingDemoRunner - send exchange=minimall.demo.notify, routingKey=wechat \[rabbitConnectionFactory1\] RabbitMqConfig - message returned, exchange=minimall.demo.notify, routingKey=wechat, replyCode=312, replyText=NO\_ROUTE

### 结果与 46.5.1 节用 HTTP API 做的实验完全一致；不同的是， wechat 这条无人接收的消息被 Broker 退回 了，ReturnsCallback 记录了一条 ERROR（46.7.4 节解释）。

### 两种声明方式怎样选？ @QueueBinding 把“我要什么消息”写在消费者旁边，一目了然，适合消费者自己拥

### 有的队列； @Bean 方式把整个拓扑集中在一个配置类里，适合需要统一管理、带复杂参数（死信、TTL、 quorum，第 47 章）的场景。同一个交换机或队列被两处声明时，参数必须完全一致。

## 46.7.4 主题：topic 交换机按模式订阅 MUST KNOW

### 主题（Topics） 模型用 topic 交换机，让订阅者按模式选择消息。在演示交换机 minimall.demo.events

### 上，审计服务订阅所有订单事件，退款服务只关心取消与退款：

**Java**

@RabbitListener(id = "audit", bindings = @QueueBinding( value = @Queue(name = "minimall.demo.audit.queue"),

 exchange = @Exchange(name = EVENTS\_EXCHANGE, type = ExchangeTypes.TOPIC), key = "order.#"))

public void audit(String body, @Header(AmqpHeaders.RECEIVED\_ROUTING\_KEY) String key) { ... }

@RabbitListener(id = "refund", bindings = @QueueBinding( value = @Queue(name = "minimall.demo.refund.queue"),

 exchange = @Exchange(name = EVENTS\_EXCHANGE, type = ExchangeTypes.TOPIC), key = {"order.cancelled", "payment.\*.refunded"}))

public void refund(String body, @Header(AmqpHeaders.RECEIVED\_ROUTING\_KEY) String key) { ... }

### 真实日志（节选，省略了时间、线程与部分前缀）：

send ... routingKey=order.created \[audit-1\] \[audit order.#\] key=order.created, body=订单 21 已创建

send ... routingKey=order.cancelled \[audit-1\] \[audit order.#\] key=order.cancelled, body=订单 21 已取消

\[refund-1\] \[refund\] key=order.cancelled, body=订单 21 已取消 send ... routingKey=payment.alipay.refunded

\[refund-1\] \[refund\] key=payment.alipay.refunded, body=退款 459.00 send ... routingKey=user.registered

ERROR RabbitMqConfig - message returned, exchange=minimall.demo.events, routingKey=user.registered, replyCode=312, replyText=NO\_ROUTE

### order.cancelled 同时进入了两个队列； payment.\*.refunded 中的 \* 匹配了支付渠道 alipay ，以后增加

### payment.wechat.refunded ，退款服务不用改任何配置。

### routing key 的命名决定了订阅的灵活性。建议遵循三条约定：用小写单词和点号；从大到小排列（ 领域.子 类.动作 ，例如 payment.alipay.refunded ）；动作用过去式描述已经发生的事实（ created 、 paid 、 cancelled ）。

### 调试训练 日志说消息已发送，积分服务却什么也没收到

### 现象（Symptom）：重构 OrderEventRelay 时，routing key 被手误写成了 "order.create" 。测试环

### 境下单成功，订单服务日志显示 event published ，但通知和积分两个服务都没有任何日志，也没有任

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

何报错。 **错误信息（Error Message）**：关闭退回功能（ publisher-returns: false 、 template.mandatory: false ）时，**没有任何错误**，订单服务的真实日志：

INFO \[http-nio-18046-exec-3\] OrderService - order created, orderNo=20261102013456482834201, ... INFO \[http-nio-18046-exec-3\] OrderEventRelay - event published, routingKey=order.create, ...

两个队列的消息数都是 0。查看交换机的统计（ GET /api/exchanges/{vhost}/minimall.events ），下单 前后：

publish\_in=7 publish\_out=12 publish\_in=8 publish\_out=12

开启退回功能后再下单，多了一行真实的 ERROR 日志：

ERROR \[rabbitConnectionFactory1\] RabbitMqConfig - message returned, exchange=minimall.events, routingKey=order.create, replyCode=312, replyText=NO\_ROUTE

**可能原因（Possible Causes）**：1. routing key 与 binding key 不匹配；2. 交换机名写错（发到了一 个不存在的交换机，那样信道会被关闭并报 404）；3. 队列没有绑定到交换机（46.6.5 节的调试训 练）；4. vhost 不同，生产者和消费者根本不在同一个“房间”。

**排查过程（Investigation）**：沿着消息的路径逐段检查。1. **生产者**：日志显示发送成功，routing key 是 order.create 。2. **交换机**： publish\_in 增加了 1，说明消息进了交换机； publish\_out 没有变化， 说明它**没有被路由到任何队列**。3. **绑定**： rabbitmqctl list\_bindings 显示两个队列绑定的都是 order.created 。4. 对比之下，少了一个字母 d。

**根本原因（Root Cause）**：routing key 拼写错误，交换机找不到匹配的绑定。AMQP 的默认行为是 **直接丢弃无法路由的消息**，而 basic.publish 不返回任何结果，所以生产者毫不知情。 **修复（Fix）**：routing key 使用事件类中的常量 OrderCreatedEvent.ROUTING\_KEY 。同时保留退回功 能： publisher-returns: true 让连接工厂处理 Broker 退回的消息， template.mandatory: true 在每 次发送时设置 mandatory 标志，告诉 Broker“如果没有队列接收，请把消息还给我”；再给 RabbitTemplate 设置一个 ReturnsCallback：

**RabbitMqConfig.java（续）** **Java** @Bean

public RabbitTemplateCustomizer returnsCallbackCustomizer() { return template -\> template.setReturnsCallback(returned -\> log.error(

 "message returned, exchange={}, routingKey={}, replyCode={}, replyText={}", returned.getExchange(), returned.getRoutingKey(),

 returned.getReplyCode(), returned.getReplyText())); }

**预防（Prevention）**：交换机名、routing key 只在一处定义；生产环境始终开启 mandatory 与退回 回调，并对 message returned 日志告警。注意退回是**异步**的：日志中 event published 先出现， message returned 随后由连接线程 rabbitConnectionFactory1 打印，所以不能在 convertAndSend 返 回之后立刻判断成败。“消息到底有没有到达 Broker”还需要发布确认（Publisher Confirms），这是 第 47 章的内容。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### 46.8 消息设计 MUST KNOW

拓扑搭好了，代码也能收发了，接下来要回答一个更重要的问题：**消息里应该放什么？** 消息一旦发出，就会 被多个团队、多个服务依赖，改起来比改代码难得多。

### 46.8.1 事件与命令 MUST KNOW

在消息驱动的系统中，消息分为两类：

- **事件（Event）**：陈述一件**已经发生**的事实，用过去式命名，例如 `OrderCreatedEvent` （订单已创建）、

`PaymentSucceededEvent` （支付已成功）。生产者不知道、也不关心谁会处理它，可以有零个、一个或多 个消费者。

- **命令（Command）**：请求某个服务**去做**一件事，用祈使语气命名，例如 `SendSmsCommand` （发送短 信）、 `GenerateInvoiceCommand` （生成发票）。命令有一个明确的处理者，发送方期待它被执行。

| **对比项** | **事件** | **命令** |
| --- | --- | --- |
| 含义 | 发生了什么 | 要求做什么 |
| 命名 | 过去式： `OrderCreated` | 祈使句： `SendSms` |
| 接收方 | 零到多个，生产者不知道是谁 | 恰好一个，发送方知道是谁 |
| 契约归属 | 由生产者定义 | 由处理者（命令的接收方）定义 |
| 常用交换机 | topic（订阅者按需订阅） | direct 或默认交换机（发到指定队列） |

**通俗理解** **广播通知与派工单**

事件像学校广播：“三年级二班在运动会上获得了第一名。”广播员不管谁在听：班主任记录荣誉，食

堂准备庆功加餐，宣传部写新闻稿，各做各的。

命令像派工单：“请后勤部周五前修好二班的窗户。”工单写明了交给谁、做什么，后勤部必须处理， 并且通常要反馈结果。

回到技术上：订单服务发布 `OrderCreatedEvent` ，通知、积分、仓储服务各自决定怎样反应；如果订单

服务发的是“给用户 7 加 12999 分”的命令，它就又得知道积分规则，回到了 46.1 节的耦合。

**开发者思维** **为什么 MiniMall 的订单服务发事件，而不是发命令？**

如果订单服务发送 `AddPointsCommand(userId, points)` ，它就必须知道“积分怎么算”：每 1 元积 1 分？会员加倍？活动期间三倍？这些是积分团队的业务规则，却被写进了订单服务。积分规则一变，订 单服务就要跟着改。

发布 `OrderCreatedEvent` 时，订单服务只陈述事实：谁、在什么时候、下了哪个订单、付了多少钱。积

分规则完全留在积分服务内部。判断标准是：**消息里包含的是“发生了什么”，还是“对方该怎么** **做”**。后者往往意味着职责放错了地方。命令并非不能用，当一个服务明确要委托另一个服务完成某项 工作时（例如“生成这份发票”），命令更清晰。

### 46.8.2 一条事件消息应该包含什么 MUST KNOW

本章的 `OrderCreatedEvent` 是在第 39 章同名 record 的基础上扩展而来的：

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础 `src/main/java/com/example/minimall/event/OrderCreatedEvent.java` **Java** `public` `record` `OrderCreatedEvent`(

`         String eventId,          //  `事件唯一`  ID `（`UUID`）：排查与去重（第`  47  `章）都靠它 ` int schemaVersion,       //  `消息结构版本：结构发生不兼容变化时递增

`         Instant occurredAt,      //  `事件发生时间（`UTC`） `         Long orderId,            //  `业务`  ID `：需要更多数据时，消费者用它回查订单服务

```
        String orderNo,        Long userId,
```

`         BigDecimal totalAmount) {  `` //  `_必要的快照：下单那一刻的实付金额_ ` /**  `_发到_`  topic  `_交换机时使用的_`  routing key `_：实体.动作（过去式）_`  */ `

```
    public static final String ROUTING_KEY = "order.created";    public static final int CURRENT_SCHEMA_VERSION = 1;
}
```

每个字段都有它存在的理由：

- `eventId` **：事件的唯一标识**，用 `UUID.randomUUID()` 生成。它不能用订单 ID 代替：同一个订单会先后产 生“已创建”“已支付”“已发货”多个事件，消费者需要区分的是“这一条事件”。第 47 章的幂等消 费就是按 `eventId` 去重的。

| ▪ | `schemaVersion` **：消息结构的版本号**，46.8.4 节讨论怎样使用。 |  |  |
| --- | --- | --- | --- |
|  | 久。类型用 `Instant` （时间线上的一个绝对时刻，JSON 中是带  | `Z` |  的 UTC 字符串），避免 |
|  | `LocalDateTime` 不带时区、跨服务含义不明的问题。 |  |  |

- **业务 ID**： `orderId` 、 `orderNo` 、 `userId` 。消费者需要更多信息时，可以用它们回查。
- **必要的快照**： `totalAmount` 是“下单那一刻”的实付金额，通知短信和积分计算都要用它。 同样重要的是**不放什么**：手机号、邮箱、收货地址这类个人信息不进入消息。消息会经过 Broker，出现在管 理界面的 Get messages、日志和死信队列里，看到它的人远比看到数据库的人多（第 43 章 43.9 节的敏感 数据暴露）。短信服务需要手机号时，应该用 `userId` 去用户服务查询。密码、Token 更是绝对不能出现。 `eventId` 除了放在消息体里，还可以写进 AMQP 的 `message_id` 属性，这样管理界面、日志工具不解析 JSON 也能定位消息。46.10 节的 `OrderEventRelay` 用 `MessagePostProcessor` 在发送前设置它：

**Java**

```
rabbitTemplate.convertAndSend(RabbitMqConfig.EVENTS_EXCHANGE,        OrderCreatedEvent.ROUTING_KEY, event, message -> {
            message.getMessageProperties().setMessageId(event.eventId());            return message;
        });
```

| 46.6.6 节在 Broker 中看到的  |  | `message_id = 9b83b6c9-...` 与消息体中的 `eventId` 完全相同，就是这几行代 |
| --- | --- | --- |
| 码的效果。 |  |  |
| **46.8.3 只传 ID，还是传完整数据**  |  | **MUST KNOW** |

消息体的“胖瘦”是事件设计中最常被讨论的问题：

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

| **方案** | **消息体** | **优点** | **缺点** |
| --- | --- | --- | --- |
| 只传 ID（瘦事件） | `{"orderId": 21}` | 消息小；不会泄露多余数据；结构几乎不用演进 | 每个消费者都要回查订单服务，增加负载与依赖；订单服务故障时消费者也做不了事；回查到的是“现在”的数据，不是事件发生时的 |
| 完整数据（胖事件） | 订单、明细、收货地址全部带上 | 消费者自给自足 | 消息大；包含敏感信息；任何字段的修改都可能影响所有消费者 |
| ID + 必要快照（折中） | 业务 ID + 多数消费者都需要、且以事件发生时为准的字段 | 兼顾两者 | 需要判断哪些字段算“必要” |

“回查到的是现在的数据”是只传 ID 最容易被忽视的问题。设想用户下单后立刻修改了收货地址，或者商品 下单后被调价，消费者处理延迟了 10 秒，再去回查，拿到的已经不是事件发生时的值。订单金额、下单时的 商品价格这类**以事件发生时为准**的数据，必须作为快照放进事件。

MiniMall 采用折中方案：业务 ID + 实付金额。判断一个字段该不该放进事件，可以问三个问题：大多数消 费者都需要它吗？它必须以事件发生时的值为准吗？它是否敏感？前两个是“是”、第三个是“否”，就放进 去。

### 46.8.4 版本与兼容：消息结构怎样演进 MUST KNOW

消息发出去之后，生产者和消费者往往由不同团队维护、在不同时间升级。演进时遵循几条规则：

1. **只增加字段，不删除、不改名、不改类型**。增加字段是向后兼容的，前提是消费者**忽略不认识的字段**。 Spring Boot 自动配置的 `ObjectMapper` 默认关闭了 `FAIL_ON_UNKNOWN_PROPERTIES` 。 `OrderCreatedEventJsonTest` 模拟新版本生产者多发了一个 `couponId` 字段，旧消费者照常解析（真实输 出）：

```
read = OrderCreatedEvent[eventId=e-2, schemaVersion=1, occurredAt=2026-03-15T02:31:00Z,    orderId=22, orderNo=20260315023100456123789, userId=8, totalAmount=459.00]
```

2. **消费者可以只定义自己需要的字段**。46.6.6 节说过，有参数类型可推断时转换器以参数类型为准。验证 时，消费者用自己的 `OrderCreatedMessage(String eventId, String orderNo, Long userId)` 接收订单服 务的完整 JSON， `__TypeId__` 写的是另一个服务的类名，转换依然成功；但如果它自己 `new` 了一个默认 配置的 `JsonMapper` 交给转换器，就会因为不认识 `schemaVersion` 等字段而失败（真实输出，节选）：

```
inferred, boot-like mapper  -> OrderCreatedMessage[eventId=e-1,    orderNo=20260315023000123456789, userId=7]
inferred, plain JsonMapper  -> UnrecognizedPropertyException: Unrecognized field    "schemaVersion" (class ...$OrderCreatedMessage), not marked as ignorable
```

3. **不兼容的变化发布成新版本**。必须删除或修改字段时，递增 `schemaVersion` （或者发布一个新的事件类 型、新的 routing key），在一段时间内同时发送新旧两种消息，等所有消费者都迁移之后，再停止旧 的。消费者读到自己不支持的 `schemaVersion` 时，应该记录告警，而不是猜测着处理。
4. **升级顺序：先消费者，后生产者**。先让消费者能处理新字段（或新版本），再让生产者开始发送。

**常见错误** **把实体类直接当成消息发出去** **错误写法**： `rabbitTemplate.convertAndSend(exchange, key, order)` ，其中 `order` 是 MyBatis 的 `Order` 实体（第 33 章）。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### 后果：实体的所有字段（包括 `updatedAt` 这类内部字段，以及以后为了别的需求加上的字段）都成了对 外契约，任何一次重构实体都可能让所有消费者出错；消费者还得引用订单服务的实体类。这和第 32 章 32.7 节“不要把实体直接返回给前端”是同一个道理。

### 正确写法：为每个事件定义专门的 record，只包含对外承诺的字段；实体、DTO、事件三者各司其职。

### 46.8.5 命名约定 SHOULD KNOW

### 一个系统中的交换机、队列、routing key 越来越多时，统一的命名能省去大量沟通成本。本书的约定（与第 64 章 LearnHub 一致）：

| **对象** | **格式** | **MiniMall 示例** |
| --- | --- | --- |
| 业务事件交换机 | 系统`.events` （topic） | `minimall.events` |
| routing key | 领域.动作 （过去式），必要时中间加子类 | `order.created` 、 `payment.alipay.refunded` |
| 消费者队列 | 系统.消费者`.queue` | `minimall.notification.queue` 、 `minimall.points.queue` |
| 事件类 | 领域 + 动作`  + Event ` | `OrderCreatedEvent` |
| 监听容器 id | 消费者的简称 | `notification` 、 `points` |

### 46.9 RabbitMQ、Kafka 与 RocketMQ SHOULD KNOW

### 面试和技术选型中，RabbitMQ 常被拿来与 Kafka、RocketMQ 比较。三者都叫“消息队列”，设计出发点

### 却相当不同：

| **对比项** | **RabbitMQ** | **Kafka** | **RocketMQ** |
| --- | --- | --- | --- |
| 核心模型 | 交换机 + 队列；消息确认后从队列删除 | 分区日志（Partition Log）；消息按保留策略存放，不因消费而删除 | Topic + 队列；消息按保留时间存放 |
| 消费方式 | Broker 推送，逐条确认 | 消费者拉取，提交消费位移（offset） | 长轮询拉取（客户端可封装成推送风格），提交消费位点 |
| 回放历史消息 | 普通队列不支持（RabbitMQStreams 支持） | 支持，重置 offset 即可 | 支持按时间回溯 |
| 路由能力 | 最灵活：四种交换机、绑定规则 | 只有 topic 与分区 | topic + tag 过滤，也支持按属性过滤 |
| 顺序保证 | 单队列、单消费者时有序 | 同一分区内有序 | 同一队列内有序（顺序消息） |
| 吞吐与延迟 | 吞吐中高、延迟低 | 吞吐极高，适合海量数据 | 吞吐高、延迟低 |
| 特色功能 | 灵活路由、优先级、TTL、死信 | 流处理生态（Kafka Streams、KafkaConnect） | 事务消息、定时/延迟消息、消息轨迹 |
| 典型场景 | 业务消息、任务队列、服务间通知 | 日志收集、埋点、数据管道、流式计算 | 电商交易链路、金融业务消息 |

### 几个关键差异需要理解，而不只是背表格：

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

- **“队列”与“日志”**。RabbitMQ 的队列像收件箱，消息被确认就删除，每个消费者服务需要自己的一份 拷贝（一个队列）；Kafka 的分区像一本只能追加的账本，消息写进去之后按时间或大小保留，不同的**消** **费者组**各自记录读到了第几页，所以同一份数据可以被任意多个系统反复读取、回放。这也是 Kafka 擅长 数据管道与流计算的根本原因。
- **聪明的 Broker 与简单的 Broker**。RabbitMQ 的 Broker 负责复杂的路由、逐条确认、重新投递；Kafka

的 Broker 主要负责顺序写日志，消费到哪里由消费者自己提交位移。前者灵活，后者把顺序读写做到了 极致，更适合海量数据的高吞吐场景。

- **RocketMQ** 起源于阿里巴巴，现在是 Apache 顶级项目，在国内电商与金融领域使用广泛。它的**事务消** **息**（先发送“半消息”，本地事务提交后再确认投递，Broker 还会回查事务状态）直接解决了“写数据库 与发消息的一致性”问题，这个问题在 RabbitMQ 中需要第 47 章的本地消息表来解决。

版本方面，Kafka 4.0（2025 年发布）起完全移除了 ZooKeeper，只使用内置的 KRaft 模式管理元数据；

RabbitMQ 4.0 起移除了经典镜像队列，推荐使用 quorum 队列实现高可用（第 47 章）。

**开发者思维** **选型时先问业务，再比参数**

1. **传的是业务消息，还是数据流？** “订单已创建，请各服务处理”是业务消息，关心路由、确认、重 试、死信，RabbitMQ 很合适；“每秒几十万条用户点击日志要进入数据仓库”是数据流，关心吞 吐量与回放，选 Kafka。
2. **需要回放历史吗？** 新上线的推荐系统想“从上个月的所有订单事件开始计算”，Kafka 天然支持； RabbitMQ 的普通队列做不到。
3. **团队与公司已有什么？** 已有成熟运维体系的那一个，往往就是最好的选择。

一个公司同时使用两种 MQ 很常见：业务服务之间用 RabbitMQ 或 RocketMQ，数据平台用 Kafka。 初学时先把一种 MQ 的模型、可靠性与排错学扎实，再去理解其他产品与它的差异。

### 46.10 后端实战：订单创建事件 → 通知与积分 MUST KNOW

### 46.10.1 需求与拓扑 MUST KNOW

把本章的知识组装起来，为 MiniMall 实现“下单异步通知”：

- 下单接口 `POST /api/orders` 在事务中扣库存、写订单与明细，**事务提交之后**发布 `OrderCreatedEvent` ；
- 通知服务给用户发送下单成功短信（模拟，耗时 300 ms）；
- 积分服务按实付金额每 1 元积 1 分；
- 两个消费者互不影响：一个慢、一个快，一个故障、另一个照常工作；
- 下单失败（例如库存不足）时，不发出任何消息。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

客户端

POST /api/orders

OrderService @Transactional

publishEvent

OrderEventRelay AFTER\_COMMIT

order.created

minimall.events

topic

| order.created | order.created |
| --- | --- |
| minimall.notification.queue | minimall.points.queue |
| NotificationListener | PointsListener |
| 发短信 | 加积分 |

| **文件** | **职责** |
| --- | --- |
| `event/OrderCreatedEvent` | 事件 record（46.8.2 节） |
| `config/RabbitMqConfig` | 交换机、队列、绑定、JSON 转换器、退回回调（46.6、46.7.4节） |
| `service/OrderService` | 下单事务，事务中发布 Spring 事件 |
| `mq/OrderEventRelay` | 事务提交后把事件发送到 RabbitMQ |
| `mq/NotificationListener` 、 `mq/PointsListener` | 两个消费者，各自监听自己的队列 |
| `service/NotificationService` 、`service/PointsService` | 发短信、加积分的业务逻辑 |

| Java 后端开发完整自学教材 · 第三卷（下） |  | 第 46 章 RabbitMQ 基础 |
| --- | --- | --- |
| **46.10.2 在事务提交之后发送**  | **MUST KNOW** |  |
| 与 occurredAt ： |  |  |

**src/main/java/com/example/minimall/service/OrderService.java（节选）** **Java**

orderMapper.insert(order); orderItemMapper.insertBatch(order.getId(), lines);

_// 发布进程内事件；OrderEventRelay 在事务提交之后才把它发到 RabbitMQ_ eventPublisher.publishEvent(new OrderCreatedEvent(UUID.randomUUID().toString(),

 OrderCreatedEvent.CURRENT\_SCHEMA\_VERSION, clock.instant(), order.getId(), order.getOrderNo(), userId, total));

### 第 39 章的 NotificationSender 只打印一行日志，现在由 OrderEventRelay 把事件“搬运”到 RabbitMQ：

**src/main/java/com/example/minimall/mq/OrderEventRelay.java** **Java**

@Component public class OrderEventRelay {

 private static final Logger log = LoggerFactory.getLogger(OrderEventRelay.class);

 private final RabbitTemplate rabbitTemplate;

 public OrderEventRelay(RabbitTemplate rabbitTemplate) { this.rabbitTemplate = rabbitTemplate;

 }

 @TransactionalEventListener(phase = TransactionPhase.AFTER\_COMMIT) public void onOrderCreated(OrderCreatedEvent event) {

 try { rabbitTemplate.convertAndSend(RabbitMqConfig.EVENTS\_EXCHANGE,

 OrderCreatedEvent.ROUTING\_KEY, event, message -\> { _// 把 eventId 同时写进 AMQP 的 message\_id 属性：不解析消息体也能定位消息_ message.getMessageProperties().setMessageId(event.eventId()); return message;

 }); log.info("event published, routingKey={}, eventId={}, orderNo={}",

 OrderCreatedEvent.ROUTING\_KEY, event.eventId(), event.orderNo()); } catch (AmqpException e) {

 _// 订单已经提交，不能因为通知发不出去就让下单失败；可靠投递见第 47 章_ log.error("event publish failed, eventId={}, orderNo={}",

 event.eventId(), event.orderNo(), e); }

 } }

### 设计要点：

- **为什么不在 createOrder 里直接调用 rabbitTemplate** **？** 消息一旦发出就收不回来，而事务还可能在之后 回滚（例如提交时违反唯一约束）。直接发送会让消费者处理一个根本不存在的订单。 AFTER\_COMMIT 保 证“只有提交成功的订单才会被宣布”，这正是第 39 章 39.9.3 节的结论。
- **为什么捕获 AmqpException** **？** 走到这里时订单已经提交，RabbitMQ 连接失败（ AmqpConnectException

### 等）不应该变成下单接口的 500。捕获后记录 ERROR，并把 eventId 、订单号写进日志，方便事后补 发。这只是“不让故障扩散”，并不是可靠投递：进程恰好在提交之后崩溃，或者 Broker 长时间不可 用，消息仍会丢失。第 47 章用发布确认与本地消息表解决。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### 为什么要有单独的 Relay，而不是在 Service 里注册事务回调？ OrderService 只表达业务（“订单创建 了”），不知道 RabbitMQ 的存在。换成 Kafka、或者增加一个写审计日志的监听器， OrderService 都 不用改。

### OrderServiceTest 用 @MockitoBean 替换 RabbitTemplate ，不需要 Broker 就能验证这两条规则：成功下单

### 后 convertAndSend("minimall.events", "order.created", 事件, ...) 被调用一次，事件中的订单号是 23 位、金额正确；库存不足回滚时， verifyNoInteractions(rabbitTemplate) 证明没有发出任何消息。

## 46.10.3 两个消费者 MUST KNOW

### 通知消费者在 46.6.5 节已经写过。积分服务把事件中的实付金额向下取整作为积分：

**src/main/java/com/example/minimall/service/PointsService.java（节选）** **Java**

public void addForOrder(OrderCreatedEvent event) { long points = event.totalAmount().setScale(0, RoundingMode.DOWN).longValueExact(); long balance = balances.merge(event.userId(), points, Long::sum);

 log.info("points added, userId={}, orderNo={}, +{}, balance={}", event.userId(), event.orderNo(), points, balance);

}

### 为了让读者专注于消息流转，积分暂时保存在内存的 ConcurrentHashMap 中，并提供 GET /api/users/{userId}/points 观察结果。真实的积分服务会把每一笔积分写进积分流水表，并以 eventId 加 唯一索引防止重复加分（第 47 章）。

### 最佳实践 每个消费服务一个队列，绝不共享

### 通知和积分订阅的是同一个 routing key，却各有自己的队列。如果它们共用一个队列，就会互相“抢” 消息（46.7.1 节），每条订单事件只会被其中一个服务处理。各自一个队列还带来了隔离：通知队列积 压不影响积分；积分服务需要调整预取、增加实例或者暂停消费，都只影响自己的队列。

## 46.10.4 运行与观察 MUST KNOW

### 启动 RabbitMQ（46.4.1 节）与应用，下单（真实响应）：

$ curl -i -X POST http://localhost:8080/api/orders -H "Content-Type: application/json" \\ -H "X-User-Id: 7" -d '{"items":\[{"productId":5,"quantity":1}\],"remark":"工作日送货"}' HTTP/1.1 201

Location: /api/orders/1

{"id":1,"orderNo":"20261102015153893893135","userId":7,"status":"PENDING\_PAYMENT", "totalAmount":12999.00,"remark":"工作日送货","items":\[{"productId":5,

 "productName":"折叠屏 Fold 2","unitPrice":12999.00,"quantity":1,"subtotal":12999.00}\], "createdAt":"2026-11-02T01:51:53","paidAt":null,"cancelledAt":null}

### 紧接着再下两单（每单 2 个机械键盘 + 1 副耳机，共 1817.00 元），后两次请求的耗时分别是 15.7 ms 与

### 16.1 ms（ curl -w "%{time\_total}" ）。应用日志（真实输出，节选：省略了日志级别，订单号只保留末尾

### 6 位，长行已折行）：

09:51:53.966 \[http-nio-18046-exec-1\] OrderService - order created, orderNo=...893135, total=12999.00

09:51:54.021 \[http-nio-18046-exec-1\] OrderEventRelay - event published, routingKey=order.created, eventId=a3b3e2e7-4e21-4896-9a8d-2b192408babc, orderNo=...893135

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

09:51:54.057 \[points-1\] PointsListener - received OrderCreatedEvent, eventId=a3b3e2e7-... 09:51:54.057 \[notification-1\] NotificationListener - received OrderCreatedEvent,

 eventId=a3b3e2e7-... 09:51:54.057 \[points-1\] PointsService - points added, userId=7, orderNo=...893135,

 +12999, balance=12999 09:51:54.359 \[notification-1\] NotificationService - SMS sent, userId=7:

 您的订单 ...893135 已创建，金额 12999.00 元 09:51:55.283 \[http-nio-18046-exec-2\] OrderService - order created, orderNo=...125602, total=1817.00

09:51:55.289 \[points-1\] PointsService - points added, userId=7, orderNo=...125602, +1817, balance=14816

09:51:55.407 \[http-nio-18046-exec-4\] OrderService - order created, orderNo=...207175, total=1817.00

09:51:55.413 \[points-1\] PointsService - points added, userId=7, orderNo=...207175, +1817, balance=16633

09:51:55.604 \[notification-1\] NotificationService - SMS sent, ... ...125602 ... 09:51:55.917 \[notification-1\] NotificationService - SMS sent, ... ...207175 ...

### 这段日志值得逐行品味：

1. 同一个 eventId 出现在 OrderEventRelay 与两个监听器中：**一条消息被复制成了两份**，分别进入两个队

### 列。

2. 三类线程各司其职：HTTP 线程只负责下单和发送， points-1 、 notification-1 是两个监听容器的消费 者线程。
3. 第三笔订单的积分在 55.413 就加好了，它的短信却等到 55.917 才发出：通知消费者每条要花 300 ms， 消息在自己的队列里排队，**积分服务完全不受它拖累**。
4. HTTP 请求只用了十几毫秒，没有等待任何短信。

### curl http://localhost:8080/api/users/7/points 返回 {"userId":7,"points":16633} （12999 + 1817 + 1817）。管理 HTTP API 中两个队列与交换机的统计（真实输出）：

minimall.notification.queue messages=0 consumers=1 publish=3 deliver\_get=3 ack=3 minimall.points.queue messages=0 consumers=1 publish=3 deliver\_get=3 ack=3

minimall.events topic publish\_in=3 publish\_out=6

### 交换机进来 3 条、出去 6 条；每个队列收到 3 条、投递 3 条、确认 3 条，没有积压。最后验证失败场景：商 品 5 只剩 7 件，购买 9 件（真实响应）：

{"status":409,"code":"INSUFFICIENT\_STOCK","message":"商品【折叠屏 Fold 2】库存不足：剩余 7 件，需要 9 件", "path":"/api/orders","timestamp":"2026-11-02T01:52:11.841335100Z","errors":\[\]}

### 此后交换机统计仍是 publish\_in=3 publish\_out=6 ：回滚的订单没有发出任何消息。

### 警告 这个方案还不能用于生产

### 本节的实现故意停在“基础”层面，它至少还有这些漏洞：

1. 事务提交与发送消息之间存在时间窗口，进程恰好在此时崩溃，消息永远丢失；RabbitMQ 不可用 时，失败的消息只留下了一行日志。
2. 没有开启发布确认，不知道消息是否真的被 Broker 收下并持久化。
3. 消费者抛出异常时，默认会重新入队并立即重投，一条“毒消息”可能让消费者陷入无限循环。
4. 同一条消息可能被投递多次，积分会被加两次。
5. 积分保存在内存中，重启即丢。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

第 47 章会逐一解决它们：发布确认、持久化与 quorum 队列、消费重试、死信队列、幂等消费、延迟 消息与本地消息表。

### 46.11 本章练习

### 一、概念题

**练习 46-1**　用自己的话解释异步、解耦、削峰三个作用，并分别为“适合用 MQ”和“不适合用 MQ”各 举一个 MiniMall 中的例子，说明理由。

**练习 46-2**　Routing Key 与 Binding Key 有什么区别？一条消息发到 direct 交换机，能否同时进入两个队 列？发到 topic 交换机、没有任何绑定匹配时会发生什么？

**练习 46-3**　Connection 与 Channel 是什么关系？为什么不为每条消息建立一条连接？为什么不能让多个 线程共享同一个 Channel？Spring 是怎样处理这两个问题的？

**练习 46-4**　判断下列消息是事件还是命令，并说明理由与合适的交换机类型： `OrderPaidEvent` 、 `GenerateInvoiceCommand` 、 `StockReservedEvent` 、“请给用户 7 发送一条营销短信”、 `ProductPriceChangedEvent` 。

### 二、代码阅读题

**练习 46-5**　topic 交换机上有四个绑定：Q1 `order.*` 、Q2 `order.#` 、Q3 `*.paid` 、Q4 # 。分别写出下列 routing key 会进入哪些队列： `order.paid` 、 `order.paid.alipay` 、 `order` 、 `payment.paid` 、 `Order.paid` 、 `order..paid` （两个点号之间是空单词）。

**练习 46-6**　阅读下面的配置与代码，说出积分服务能否收到消息，以及开启了 46.6.1 节的退回配置时，日 志中会出现什么。

**Java**

```
@Bean
public Binding pointsBinding() {
    return BindingBuilder.bind(pointsQueue()).to(eventsExchange()).with("order.created");}
```

` //  `_发送方_ `rabbitTemplate.convertAndSend("minimall.events"`, `"order.paid", event);`

**练习 46-7**　某同学把 `spring.rabbitmq.listener.simple.prefetch` 设为 1，又把通知监听器的 `concurrency` 设为 3，然后连续下了 10 单。说出通知队列的 Ready 与 Unacked 消息数在处理过程中大约是 多少，并解释原因（每条短信耗时 300 ms）。

**练习 46-8**　两个应用实例都使用下面的配置，监听器打印“实例 X 清理本地缓存”。依次发送 4 次商品变 更消息（商品 15、16、17、18），两个实例分别会打印什么？

**Java**

```
@Bean
public Queue instanceQueue() {
    return QueueBuilder.durable("minimall.cache.evict.queue").build();}
@Bean
```

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

public Binding instanceBinding() { return BindingBuilder.bind(instanceQueue()).to(cacheFanout());

}

## 三、编程练习

### 练习 46-9　MiniMall 决定改为“支付成功后才发放积分”。新增 OrderPaidEvent （routing key

### order.paid ），修改积分服务的绑定与监听器，让积分服务只处理支付事件，通知服务仍然处理下单事件。 写出事件类、绑定声明与监听器的关键代码，并说明订单服务需要改动哪些地方。

### 练习 46-10　用 direct 交换机实现“按用户偏好选择通知渠道”：交换机 minimall.notify ，routing key

### 为 sms 、 email 、 app ，三个渠道各一个队列。用 @QueueBinding 写出三个监听器，以及根据用户偏好发送 消息的代码。

### 练习 46-11　为 OrderCreatedEvent 编写一个契约测试：断言 JSON 中恰好包含 eventId 、

### schemaVersion 、 occurredAt 、 orderId 、 orderNo 、 userId 、 totalAmount 七个字段， occurredAt 是以 Z 结尾的字符串， totalAmount 是数字。

## 四、调试练习

### 练习 46-12　有人在管理界面里删掉了 minimall.points.queue ，又手工建了一个同名队列，Durability 选

### 成了 Transient。之后重启应用，应用比平时多花了十几秒才启动成功，下单正常、短信正常，积分却再也不 增加。管理界面显示积分队列有 1 个消费者、0 条消息。启动日志中反复出现（真实日志，节选）：

ERROR \[AMQP Connection 127.0.0.1:5672\] CachingConnectionFactory - Shutdown Signal: channel error; protocol method: #method\<channel.close\>(reply-code=406, reply-text=

 PRECONDITION\_FAILED - inequivalent arg 'durable' for queue 'minimall.points.queue' in vhost 'book\_ch46': received 'true' but current is 'false', class-id=50, method-id=10) INFO \[main\] SimpleMessageListenerContainer - Broker not available; cannot force queue declarations during start: java.io.IOException

### 找出积分不增加的原因并修复。

### 练习 46-13　新同事的配置如下，应用能启动，日志里却每隔几秒出现一次错误，消费者从不工作。真实的 错误信息是 reply-code=530, reply-text=NOT\_ALLOWED - vhost minimall not found, class-id=10, method- id=40 。找出原因并修复。

**YAML**

spring: rabbitmq:

 host: 127.0.0.1 port: 5672

 username: minimall password: minimall123

 virtual-host: minimall _# 以为这里填应用名_

### 练习 46-14　订单服务与通知服务是两个独立的工程，各自定义了事件类：订单服务的在

com.example.order.event 包，通知服务的在 com.example.notify.event 包，两端都配置了 Jackson2JsonMessageConverter 。通知服务要在同一个队列中处理“已创建”“已支付”两种事件，于是写成 了类级 @RabbitListener 加两个 @RabbitHandler 方法。结果每条消息都转换失败： The class 'com.example.order.event.OrderCreatedEvent' is not in the trusted packages 。同事把受信任包改成 \*

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

之后，报错变成了 failed to resolve class name. Class not found \[com.example.order.event.OrderCreatedEvent\] 。解释两次报错的原因，并给出两种修复方法。 **练习 46-15**　有同学说：“不配 JSON 转换器也行，让事件类实现 Serializable 就好了。”他照做之后， 消费者报错。真实的测试输出如下，解释原因，并说明为什么不推荐他的方案。

contentType = application/x-java-serialized-object first bytes = aced000573720030

java.lang.SecurityException: Attempt to deserialize unauthorized class com.example.minimall.SerializationProbeTest$Ping; add allowed class name patterns to the message converter or, if you trust the message originator, set environment variable 'SPRING\_AMQP\_DESERIALIZATION\_TRUST\_ALL' or system property

 'spring.amqp.deserialization.trust.all' to true

### 五、实践任务

**练习 46-16**　只用管理界面完成一次 topic 路由实验：创建交换机 practice.topic ，创建三个队列并分别 以 order.\* 、 order.# 、 #.cancelled 绑定；在交换机页面用 Publish message 发送 5 条不同 routing key 的消息；用每个队列的 Get messages 核对结果。记录每条消息进入了哪些队列，与 46.5.3 节的规则对照。 **练习 46-17**　运行配套工程，完成“消费者下线”实验：用 --spring.rabbitmq.listener.simple.auto- startup=false 启动应用，连续下 3 单；观察两个队列的 Ready 数；然后去掉该参数重启应用，观察消息被 处理的过程与积分结果。写下你看到的现象，并解释它体现了 MQ 的哪个作用。

### 46.12 迷你项目：下单异步通知系统

### 需求

为 MiniMall 实现下单后的异步通知：订单服务在事务提交后发布 OrderCreatedEvent ，通知服务与积分服务 各自消费；在管理界面中观察消息的流转。参考实现见 配套源码/章节示例/ch46-rabbitmq-basics/ 。

### 功能清单

| **功能** | **规则** |
| --- | --- |
| POST /api/orders | 请求头 X-User-Id ，请求体为 CreateOrderRequest ；成功返回 201 与 Location ；库存不足 409INSUFFICIENT\_STOCK 、商品不存在 404、已下架 409、参数错误 400 |
| 发布事件 | 事务提交后发送到 minimall.events ，routing key order.created ， message\_id 等于 eventId ；回滚时不发送 |
| 通知服务 | 监听 minimall.notification.queue ，打印模拟短信，不打印手机号 |
| 积分服务 | 监听 minimall.points.queue ，每 1 元积 1 分（向下取整） |
| GET/api/users/{userId}/points | 返回 {"userId": 7, "points": 16633} |

### 技术要求

交换机、队列、绑定以 @Bean 声明，名字与 routing key 定义为常量；队列与交换机都是 durable。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

- 使用 `Jackson2JsonMessageConverter` 并传入 Spring Boot 的 `ObjectMapper` ，受信任包只包含事件所在 的包。
- 开启 `publisher-returns` 与 `template.mandatory` ，ReturnsCallback 记录 ERROR。
- 监听器设置 `id` ，日志能看出是哪个消费者线程。
- 连接参数全部来自 `${`环境变量:默认值} ，端口写 5672 并注释 15672 的用途。
- 测试：消息转换的契约测试；用 `@MockitoBean RabbitTemplate` 验证“提交后发送、回滚不发送”。 `mvn` `test` 不需要 RabbitMQ。

### 实现步骤提示

1. 用 46.4.1 节的命令启动 RabbitMQ，登录管理界面确认 `minimall` 用户可用。
2. 从第 39 章的工程复制下单相关代码，加入 `spring-boot-starter-amqp` ，按 46.6.1 节编写配置。
3. 编写 `OrderCreatedEvent` 、 `RabbitMqConfig` ，启动应用，用 `rabbitmqctl list_bindings` 确认拓扑。
4. 编写 `OrderEventRelay` ，下单后在管理界面的 Get messages 中查看消息（可以先用 `auto-` `startup=false` 关闭消费者）。
5. 编写两个监听器与服务，再次下单，对照 46.10.4 节的日志。
6. 补齐两个测试，最后完成练习 46-17 的“消费者下线”实验。

### 验收标准

- `mvn test` 全部通过（参考实现共 6 个测试）。
- 连续下 3 单后，两个队列的 `publish` 、 `deliver_get` 、 `ack` 都是 3， `messages` 为 0；交换机 `publish_in=3` 、 `publish_out=6` 。
- 日志中同一个 `eventId` 恰好出现在一次发送和两个监听器中；积分接口返回的值与订单金额之和一致。
- 库存不足时返回 409，交换机的 `publish_in` 不变。
- 把发送的 routing key 临时改成 `order.create` ，日志出现 `replyCode=312, replyText=NO_ROUTE` 。
- 停止应用的消费者后下单，Ready 消息数增加；恢复后积压在几秒内清零。

### 扩展挑战

1. 完成练习 46-9：积分改为支付成功后发放，体会“只改消费者的绑定”。
2. 增加一个审计消费者，绑定 `order.#` ，把所有订单事件追加写入日志文件。
3. 用 `@Async` 或独立线程池执行 `OrderEventRelay` 中的发送，比较下单接口耗时，并思考这样做会带来什么 新问题（第 57 章）。
4. 让通知服务在发送短信前，用 `userId` 调用一个模拟的用户服务查询手机号（脱敏后打印），体会“事件

中不放敏感信息”的代价与收益。

5. 阅读第 47 章后，为两个队列加上死信队列，让转换失败的消息不再被丢弃。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

### 46.13 面试题

### 初级 Beginner

**Q1. 为什么要使用消息队列？它有什么缺点？** **参考答案：** 三个作用：异步，把发短信、加积分这类非核心的慢操作移出主流程，接口只等核心步骤；解 耦，生产者只把事件发到交换机，不知道谁在消费，新增消费者不用改生产者，消费者下线时消息在队列中等 待；削峰，用队列缓冲突发流量，消费者按数据库承受得住的速度处理。缺点是系统多了一个要运维的组件， 链路更长、排查更难；数据变成最终一致；还要处理消息丢失、重复消费、顺序和积压问题。所以只有在“调 用方不需要立刻拿到结果、业务能接受最终一致”时才使用，扣库存、查询商品这类操作仍然同步完成。 **考察点：** 能否既说出好处又说出代价，并给出“什么时候不该用”的判断标准，而不是背三个词。

**Q2. RabbitMQ 中的 Exchange、Queue、Binding、Routing Key 分别是什么？一条消息是怎样到达消** **费者的？**

**参考答案：** 生产者把消息连同 routing key 发给交换机（Exchange）；交换机不存储消息，只按类型和绑定 （Binding）规则，用 routing key 去匹配每个绑定的 binding key，把消息复制到匹配的队列（Queue）； 队列存储消息，消费者订阅队列，Broker 把消息推送给消费者，消费者处理后确认（ack），Broker 删除消 息。生产者从不直接写队列，看起来“直接发到队列”的写法其实是发给了默认交换机，它把每个队列以队列 名自动绑定。没有任何队列匹配时，消息默认被丢弃。

**考察点：** 是否理解“生产者 → 交换机 → 绑定 → 队列 → 消费者”的完整路径，以及默认交换机和无法路由 时的行为。

**Q3. RabbitMQ 有哪几种交换机？Topic 交换机中的 \* 和 # 有什么区别？** **参考答案：** Direct 要求 routing key 与 binding key 完全相等，多个绑定 key 相同时一条消息也能进入多个 队列；Fanout 忽略 key，广播给所有绑定的队列；Topic 把 key 按点号分成单词做模式匹配；Headers 按消 息头键值匹配，用 `x-match` 指定 all 或 any，较少使用。Topic 中 \* 恰好匹配一个单词， # 匹配零个或多个 单词： `order.*` 匹配 `order.paid` ，不匹配 `order.paid.alipay` 和 `order` ； `order.#` 三者都匹配。单独的 # 等价于 fanout，不含通配符时等价于 direct。

**考察点：** 四种类型的规则与场景，尤其是 # 能匹配零个单词这一边界。

### 中级 Intermediate

**Q4. Connection 和 Channel 有什么区别？为什么需要 Channel？** **参考答案：** Connection 是一条 TCP 连接，建立时要握手、认证、协商参数，开销大；Channel 是在一条连 接上多路复用的虚拟连接，声明、发送、消费、确认都在信道上完成。一个应用需要很多并发会话，如果每个 会话一条 TCP 连接，Broker 会被连接数拖垮，所以“一条长连接 + 多个信道”。Java 客户端的 Channel 不 是线程安全的，不能多个线程共用。Spring 的 `CachingConnectionFactory` 让整个应用共享一条连接、缓存 信道（默认 25 个），每个监听容器的消费者占用一个信道， `RabbitTemplate` 发送时从缓存借用。我在实验 中看到一个应用只有 1 条连接、3 个信道：两个消费者各一个，发送用一个。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

**考察点：** 是否理解多路复用的意义与线程安全问题，能否结合 Spring 的实现回答。

**Q5. 什么是 Work Queue？prefetch 是什么，应该怎样设置？** **参考答案：** Work Queue 是多个消费者监听同一个队列，每条消息只交给其中一个，用来分摊耗时任务。 RabbitMQ 默认按轮询推送；prefetch 通过 `basic.qos` 限制每个消费者最多持有多少条未确认消息。Spring AMQP 默认 250，消息会被提前平均分给各消费者，慢的消费者压着一堆消息，快的闲着。我实测过：两个 消费者分别 100 ms 和 500 ms 一条，20 个任务在 prefetch 250 时各处理 10 个、耗时约 5.2 秒；prefetch 改成 1 后变成 16 比 4、约 2.2 秒。设置原则：处理快且均匀时用较大的值减少往返；处理慢、耗时不均时用 1 到 10，并通过 `concurrency` 或增加实例扩容。

**考察点：** 能否解释轮询与公平分发的区别，以及 prefetch 大小的权衡，有实验数据更加分。

**Q6. Routing Key 和 Binding Key 有什么区别？** **参考答案：** Routing Key 是生产者发送每条消息时附带的字符串，描述“这条消息是什么”，例如 `order.created` ；Binding Key 是创建绑定时给出的字符串，描述“这个队列想要什么”，可以包含 topic 通 配符，例如 `order.*` 。交换机用前者去匹配后者。Spring AMQP 的 API 中两者都叫 `routingKey` ，容易混 淆。Fanout 交换机两者都忽略，Headers 交换机看的是消息头而不是 key。

**考察点：** 概念是否清晰，是否知道不同交换机对 key 的处理差异。

**Q7. RabbitMQ 和 Kafka 有什么区别？分别适合什么场景？** **参考答案：** RabbitMQ 是交换机加队列的模型，Broker 负责灵活路由、逐条推送和确认，消息确认后删除， 延迟低，适合业务消息、任务队列、服务之间的通知。Kafka 是分区日志模型，消息按保留策略留存、不因消 费而删除，消费者自己拉取并提交位移，不同消费者组可以独立读取、回放历史，吞吐量极高，适合日志收 集、埋点、数据管道和流计算。顺序上，RabbitMQ 在单队列单消费者时有序，Kafka 在单分区内有序。国 内电商还常用 RocketMQ，它的事务消息和定时消息对交易场景很友好。选型先看业务：是业务消息还是数 据流、要不要回放、团队已有什么。

**考察点：** 是否理解“队列”与“日志”两种模型的本质差异，而不只是比较吞吐量数字。

### 实践 Practical

**Q8. 在 Spring Boot 中怎样收发 JSON 消息？为什么不用默认的消息转换器？** **参考答案：** 声明一个 `Jackson2JsonMessageConverter` Bean，构造时传入 Spring Boot 自动配置的 `ObjectMapper` 和受信任的包，Boot 会把它同时用于 `RabbitTemplate` 和所有监听容器。发送用 `convertAndSend(exchange, routingKey, event)` ，接收的 `@RabbitListener` 方法参数直接写事件 record。默 认的 `SimpleMessageConverter` 只支持 String、byte\[\] 和 Serializable：record 不实现 Serializable 时直接报 错；实现了也是 Java 原生序列化，管理界面里不可读、只有 Java 能解析、类一改就可能失败，Spring AMQP 还默认拒绝反序列化未授权的类。传 Boot 的 `ObjectMapper` 是为了时间写成 ISO-8601 字符串、忽 略未知字段，与 REST API 保持一致；受信任包是为了防止伪造的 `__TypeId__` 让消费者实例化任意类。 **考察点：** 是否知道转换器的作用、默认转换器的问题，以及 `ObjectMapper` 与受信任包这两个细节。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

**Q9. 怎样保证“订单提交成功之后才发消息”？这样做可靠吗？** **参考答案：** 在事务中用 `ApplicationEventPublisher` 发布 Spring 事件，用

`@TransactionalEventListener(phase = AFTER_COMMIT)` 的监听器调用 `RabbitTemplate` 发送。这样回滚的订 单不会发出消息，消费者不会处理不存在的订单。不能在事务内直接发送，因为消息发出后收不回来，事务却 可能在提交时失败。但它不是可靠投递：提交与发送之间进程崩溃、或者 RabbitMQ 不可用时，消息就丢 了，监听器里的异常也不会影响已提交的事务。对必须送达的消息，要用本地消息表（Outbox）：在同一个 事务里把待发送消息写进数据库，再由后台任务投递并配合发布确认，这是第 47 章的内容。 **考察点：** 是否理解先提交后发送的理由，以及 AFTER\_COMMIT 的可靠性缺口和改进方向。

**Q10. 事件消息里应该放什么？只传 ID 还是传完整数据？** **参考答案：** 一条事件至少包含：全局唯一的 eventId（排查和幂等去重用，不能用订单 ID 代替，因为一个订 单会有多个事件）、事件发生时间（UTC 的 Instant）、结构版本号、业务 ID，以及必要的快照。只传 ID 消 息小、不泄露数据，但每个消费者都要回查，增加负载和依赖，而且回查到的是“现在”的数据而非事件发生 时的；传完整数据消息大、容易泄露敏感信息、改动影响面大。我通常用折中方案：业务 ID 加上多数消费者 都需要、必须以事件发生时为准的字段（例如实付金额），手机号、地址这类敏感信息不放，需要时用 userId 回查。演进时只增不删，消费者忽略未知字段，不兼容变化发布新版本。

**考察点：** 是否有消息契约意识：唯一 ID、时间、版本、快照与敏感信息的取舍。

### 场景 Scenario

**Q11. 下单接口很慢，里面同步调用了短信、积分、仓储三个服务。你会怎样改造？哪些步骤不能改成异步？** **参考答案：** 先区分核心与非核心：扣库存、写订单、写明细必须同步，并且在同一个事务中，用户必须立刻 知道下单成没成功；短信、积分、仓储通知是下单之后的反应，可以异步。改造方案：事务提交后发布 `OrderCreatedEvent` 到 topic 交换机，三个下游各自建队列、绑定 `order.created` 、独立消费。实测改造后 下单接口约 15 ms，短信 300 ms 之后才发出，积分服务也不受短信拖累。同时要告诉业务方积分是最终一 致的，并规划好消息丢失与重复的处理（发布确认、幂等消费）。

**考察点：** 能否先做核心/非核心的划分，而不是“全部丢进 MQ”，以及是否意识到引入 MQ 后的配套工 作。

**Q12. 积分服务说没收到订单事件，你怎样排查？** **参考答案：** 沿着消息路径分段排查。一是生产者：日志里有没有发送成功的记录，routing key 是什么，有没 有 `message returned ... NO_ROUTE` 或发送异常。二是交换机：管理界面或 HTTP API 中 `minimall.events` 的 `publish_in` 是否增加、 `publish_out` 是否跟着增加，只进不出说明没路由到任何队列。三是绑定：积分队 列有没有绑定、binding key 是否与 routing key 匹配，注意大小写和拼写。四是队列：Ready 消息数在涨 说明消息到了没人取，再看消费者数是否为 0；Unacked 高说明消费者卡住了。五是消费者：监听的队列 名、vhost 是否正确，日志中有没有转换失败（ `Cannot convert from [[B]` ）之类被丢弃的消息。routing key 拼错、监听器声明了拼错的空队列、队列参数冲突导致绑定缺失，按这个顺序都能很快定位。 **考察点：** 是否有分段定位的排查方法，以及对管理界面各项指标的理解。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

**Q13. 多台实例的本地缓存需要在商品修改后同时失效，用 RabbitMQ 怎么做？为什么不能让所有实例监听** **同一个队列？**

**参考答案：** 用 fanout 交换机广播，每个实例声明一个自己的匿名队列（ `AnonymousQueue` ：名字随机、独 占、断开连接自动删除）绑定到交换机，商品修改后发一条消息，每个实例都收到一份并清理本地缓存。实例 下线期间错过的消息无所谓，因为重启后本地缓存本来就是空的。如果所有实例监听同一个有名字的队列，就 变成了 Work Queue，每条消息只有一个实例收到，我实测过 4 条消息被两个实例轮流各处理 2 条，另一半 实例的缓存一直是旧的。业务事件则相反：每个服务一个持久化队列，同一服务的多个实例共享它、竞争消 费。

**考察点：** 能否区分“广播到每个实例”和“每个服务处理一次”两种需求，并选对队列设计。

**Q14. 大促时流量是平时的 20 倍，怎样用 MQ 削峰？消费者跟不上怎么办？** **参考答案：** 下单接口只做最轻的工作：校验资格、在 Redis 中预扣库存，然后把下单请求写入队列，立即返 回“排队中”；订单消费者按数据库能承受的速度创建订单，前端轮询或接收通知得到最终结果。队列像水库 一样吸收峰值，高峰过后继续消化积压。前提是峰值是短暂的。消费者跟不上时：先看队列 Ready 数和消费 速率，判断积压会不会在可接受时间内消化；扩容消费者实例、调大 `concurrency` ，处理慢的任务用较小的 prefetch 让新实例马上分到消息；优化消费逻辑，例如批量写库；同时为队列设置长度上限或告警，防止 Broker 内存、磁盘被撑爆，必要时在入口限流（第 43、45 章）。

**考察点：** 是否理解削峰的前提和代价，以及积压时的扩容、限流与监控手段。

### 46.14 本章小结

- **为什么需要 MQ**：同步调用让接口耗时等于所有步骤之和，任何下游故障都会传播到主流程，订单服务还 要认识所有下游。消息队列让生产者只宣布“发生了什么”，带来异步、解耦（代码、时间、故障）与削 峰；代价是复杂度、最终一致性，以及丢失、重复、顺序、积压问题。调用方需要立刻拿到结果、或者必 须强一致的步骤，不用 MQ。
- **AMQP 模型**：生产者把消息和 routing key 交给交换机，交换机按类型用 routing key 匹配绑定的 binding key，把消息复制到队列，消费者从队列取消息并确认。生产者从不直接写队列；默认交换机以 队列名自动绑定每个队列；无法路由的消息默认被丢弃。一个应用一条连接、多个信道，信道不是线程安 全的；vhost 隔离交换机、队列与权限。
- **安装与工具**：Docker 镜像 `rabbitmq:4.1-management` ，5672 给应用、15672 给浏览器与 HTTP API；默 认用户只在首次初始化时创建，固定 hostname 才能保留数据。管理界面、 `rabbitmqctl` 、HTTP API 三 种工具互相补充。
- **四种交换机**：Direct 完全相等（也能一对多），Fanout 广播，Topic 按单词匹配（ \* 一个、 # 零个或多 个），Headers 按消息头匹配。业务事件用一个 topic 交换机，订阅者各自绑定。
- **Spring Boot 整合**：自动配置连接工厂、 `RabbitTemplate` 、 `RabbitAdmin` 与监听容器；连接懒创建， `RabbitAdmin` 在连接建立时声明所有拓扑 Bean。 `convertAndSend` 的两参数版本第一个参数是 routing key； `@RabbitListener` 方法正常返回即确认。
- **消息转换**：默认转换器只支持 String、byte\[\]、Serializable；用 `Jackson2JsonMessageConverter` 并传入 Boot 的 `ObjectMapper` 与受信任包。能从参数推断类型时以参数为准，否则按 `__TypeId__` 。转换失败的 消息被拒绝且不重新入队。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

- **四种模型**：Work Queue 竞争消费，prefetch 决定是提前平均分配还是按能力分配；发布订阅用 fanout + 每个订阅者一个队列（实例级广播用匿名队列）；路由用 direct；主题用 topic。mandatory + ReturnsCallback 让无法路由的消息不再静默消失。
- **消息设计**：区分事件（过去式、生产者定义契约、一对多）与命令（祈使、处理者定义契约、一对一）； 事件包含 eventId、发生时间、版本、业务 ID 与必要快照，不放敏感信息；只增不删，消费者忽略未知 字段，不兼容变化发布新版本。
- **实战**：订单事务提交后由 `OrderEventRelay` 发送 `OrderCreatedEvent` ，通知与积分服务各有持久化队列、 独立消费；回滚不发送，慢消费者不拖累其他消费者。可靠性缺口留给第 47 章。

**知识连接** **本章知识的后续应用**

- 第 47 章：发布确认、持久化与 quorum 队列、消费确认与重试、死信队列、TTL 延迟消息、幂等 消费、本地消息表，把本章的“下单异步通知”变成生产级的可靠管道。
- 回看第 45 章：多级缓存中本地缓存的失效通知可以从 Redis Pub/Sub 换成本章 46.7.2 节的 fanout 广播。
- 第 49 章：用 Testcontainers 启动真实的 RabbitMQ 做集成测试；第 51 章：用 Docker Compose 编排 RabbitMQ 与健康检查；第 54 章：监控队列积压与消费者状态。
- 第 56、57 章：进程内事件（观察者模式、 `@Async` ）与 MQ 的对比；第 58–60 章：微服务之间同 步调用与异步消息的选择、架构演进中引入 MQ 的时机。
- 第 64 章：LearnHub Stage 8 的事件设计、死信与幂等消费；第 67 章：RabbitMQ 高频面试题。

### 46.15 掌握检查清单（Mastery Checklist）

我能用代码和时序图向同学说明同步调用的“慢、失败传播、耦合”三个问题，并对一个具体需求判断该 不该引入 MQ。

我能不看资料画出 Producer → Exchange → Binding → Queue → Consumer 的模型，解释 Routing Key 与 Binding Key、Connection 与 Channel、vhost 与默认交换机。

我能用 Docker 启动 RabbitMQ 4.1，在管理界面中找到某个队列的消费者数、Ready 与 Unacked 消息 数，并用 Get messages 查看消息属性。

给出一组绑定与 routing key，我能准确说出每条消息进入哪些队列，包括 # 匹配零个单词、大小写、 空单词等边界情况。

我能在 Spring Boot 中声明 topic 交换机、队列与绑定，用 `RabbitTemplate` 发送 record 事件、 `@RabbitListener` 接收，并说清楚转换器的选择理由。

我能实现 Work Queue，并用 prefetch 实验说明轮询与公平分发的区别，为一类任务选择合适的 prefetch 与并发。

我能区分“每个实例都要收到”与“每个服务处理一次”两类需求，分别用匿名队列和持久化命名队列实 现。

我能为一个新事件设计字段（eventId、发生时间、版本、业务 ID、快照），说明为什么不放敏感信息， 并制定兼容演进的规则。

我能在事务提交之后发送消息，并说出这种做法在可靠性上还缺什么。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

看到 15672 端口、 `ACCESS_REFUSED` 、 `NOT_ALLOWED - vhost ... not found` 、 `NO_ROUTE` 、 `NOT_FOUND -` `no queue` 、 `PRECONDITION_FAILED` 、 `Cannot convert from [[B]` 时，我能独立定位原因并修复。

### 46.16 练习答案与解析

**练习 46-1 解答**　异步：调用方不等待非核心步骤完成，接口只做必须立即完成的事；解耦：生产者只知道交 换机和 routing key，新增消费者不改生产者，消费者离线时消息在队列中等待，一个消费者故障不影响其他 消费者；削峰：队列吸收突发流量，消费者按稳定速度处理。适合的例子：下单后发短信、加积分、通知仓库 （非核心、可以延迟、下游多且会增加），或者秒杀下单（削峰保护数据库）。不适合的例子：下单时扣库存 （必须与写订单在同一事务中强一致），查询商品详情、返回支付结果（调用方需要立刻拿到结果）。判断依 据就是 46.2.5 节的三个问题。

**练习 46-2 解答**　Routing Key 是生产者给每条消息附带的属性，描述“消息是什么”；Binding Key 是绑 定的属性，描述“队列要什么”，交换机用前者匹配后者。Direct 交换机可以把一条消息放进多个队列，只 要多个绑定的 binding key 都等于这个 routing key（46.5.1 节的 `all` ）。Topic 交换机没有任何绑定匹配 时，消息被直接丢弃；生产者设置了 mandatory 时，Broker 用 `basic.return` 退回，回复码 312 `NO_ROUTE` ，Spring 的 ReturnsCallback 能收到；用 HTTP API 发送时返回 `{"routed":false}` 。 **练习 46-3 解答**　一条 Connection 上可以有多个 Channel，信道是在 TCP 连接上多路复用的虚拟连接。建 连要经历 TCP 握手、AMQP 协商、认证，还占用 Broker 资源，每条消息建一次连接会严重拖慢吞吐并给 Broker 造成负担。Channel 不是线程安全的，多个线程同时使用一个信道，帧会交错，Broker 会以协议错误 关闭信道。Spring 的 `CachingConnectionFactory` 让整个应用共享一条连接，信道放在缓存中（默认 25 个）， `RabbitTemplate` 每次发送借用一个、用完归还；每个监听容器的消费者线程使用自己的信道。46.3.3 节的实测是 1 条连接、3 个信道。

**练习 46-4 解答**　`OrderPaidEvent` ：事件，陈述“订单已支付”的事实，积分、发货、通知都可能关心，发 到 topic 交换机。 `GenerateInvoiceCommand` ：命令，明确交给发票服务执行，契约由发票服务定义，发到 direct 交换机或直接发到发票服务的队列。 `StockReservedEvent` ：事件，库存服务宣布“库存已预留”，订 单服务等据此推进流程，topic。“请给用户 7 发送一条营销短信”：命令（例如

`SendMarketingSmsCommand` ），处理者是通知服务，direct。 `ProductPriceChangedEvent` ：事件，各实例的缓 存、搜索索引、推荐系统都可能订阅，用 topic，需要每个实例都收到时配合 46.7.2 节的匿名队列。判断依 据：陈述事实还是请求动作、接收方是不确定的多个还是确定的一个。

**练习 46-5 解答**　用 HTTP API 实际验证的结果： `order.paid` → Q1、Q2、Q3、Q4； `order.paid.alipay` → Q2、Q4（三个单词， \* 只能匹配一个）； `order` → Q2、Q4（ # 可以匹配零个单词， \* 不行）； `payment.paid` → Q3、Q4； `Order.paid` → Q3、Q4（大小写敏感， `order.*` 与 `order.#` 不匹配， `*.paid` 中的 \* 匹配 `Order` ）； `order..paid` → Q2、Q4（被拆成 `order` 、空单词、 `paid` 三个单词， `order.*` 和 `*.paid` 都要求恰好两个单词）。Q4 的 # 匹配一切。实际项目中应避免出现大写和空单词。 **练习 46-6 解答**　收不到。积分队列与通知队列绑定的都是 `order.created` ，routing key `order.paid` 不匹 配任何绑定，消息无法路由，默认被丢弃， `convertAndSend` 也不会报错。开启了 `publisher-returns` 与 `template.mandatory` 时，日志中会出现 ReturnsCallback 记录的 ERROR： `message returned,` `exchange=minimall.events, routingKey=order.paid, replyCode=312, replyText=NO_ROUTE` 。修复方法取决于 需求：如果积分服务应该处理支付事件，就给积分队列增加 `order.paid` 绑定（练习 46-9）；如果是发送方 写错了，就改用事件类中的常量。

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

**练习 46-7 解答**　concurrency 为 3 时，通知监听容器有 3 个消费者，各占一个信道，每个最多持有 1 条未 确认消息。10 条消息刚到时，3 条被推给 3 个消费者（Unacked 约为 3），其余 7 条留在队列中（Ready 约为 7）；之后大约每 300 ms 有 3 条处理完、确认，再推送 3 条，Ready 依次约为 7、4、1、0，最后一 轮 Unacked 为 1，总耗时约 1.2 秒，而单个消费者需要约 3 秒。注意两点：

### spring.rabbitmq.listener.simple.concurrency 作用于所有监听容器，只想调整一个监听器时写

### @RabbitListener(concurrency = "3") ；多个消费者并发处理意味着消息不再按顺序处理，监听器代码必须线 程安全。

### 练习 46-8 解答　两个实例共用一个有名字的队列，它们是竞争消费者，每条消息只交给其中一个。验证时的 真实运行结果（省略了日志级别， ... 代表 local cache）：

09:44:18.016 \[cache-evict-1\] CacheBroadcastDemo - instance A evicts ...: minimall:product:15 09:44:18.149 \[cache-evict-1\] CacheBroadcastDemo - instance B evicts ...: minimall:product:16 09:44:18.211 \[cache-evict-1\] CacheBroadcastDemo - instance A evicts ...: minimall:product:17 09:44:18.299 \[cache-evict-1\] CacheBroadcastDemo - instance B evicts ...: minimall:product:18

### rabbitmqctl list\_queues 显示 minimall.cache.evict.queue 有 2 个消费者。实例 A 上商品 16、18 的本地

### 缓存，实例 B 上商品 15、17 的本地缓存都没有被清理。广播应该让每个实例使用自己的 AnonymousQueue （46.7.2 节）。

### 练习 46-9 解答　新增事件与绑定（关键部分）：

**Java**

public record OrderPaidEvent(String eventId, int schemaVersion, Instant occurredAt, Long orderId, String orderNo, Long userId, BigDecimal paidAmount) { public static final String ROUTING\_KEY = "order.paid";

}

@Bean public Binding pointsBinding() { _// 积分队列改为订阅支付事件_

 return BindingBuilder.bind(pointsQueue()).to(eventsExchange()) .with(OrderPaidEvent.ROUTING\_KEY);

}

@RabbitListener(id = "points", queues = RabbitMqConfig.POINTS\_QUEUE) public void onOrderPaid(OrderPaidEvent event) {

 pointsService.addForPayment(event); _// 按 paidAmount 计算积分_ }

订单服务（准确说是处理支付结果的服务）只需要在支付事务提交后，用与 OrderEventRelay 相同的方式发 布 OrderPaidEvent ；通知服务不用任何改动。有一个容易忽略的坑： RabbitAdmin 只会**声明**，从不删除。 Broker 上积分队列原有的 order.created 绑定仍然存在，积分服务会继续收到下单事件，并把它按 OrderPaidEvent 解析（缺少的 paidAmount 为 null ）。上线时要在管理界面的队列详情页中 Unbind 旧绑 定，或者调用 rabbitAdmin.removeBinding(...) 。

### 练习 46-10 解答　三个监听器结构相同，以短信为例：

**Java**

@RabbitListener(id = "sms-channel", bindings = @QueueBinding( value = @Queue(name = "minimall.notify.sms.queue"),

 exchange = @Exchange(name = "minimall.notify", type = ExchangeTypes.DIRECT), key = "sms"))

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

public void sms(NotifyMessage message) { smsSender.send(message); } _// email-channel、app-channel 的 key 分别为 "email"、"app"_

### 发送方：

**Java**

public record NotifyMessage(String messageId, Long userId, String title, String content) { }

public void notifyUser(Long userId, String title, String content) { String channel = preferenceService.channelOf(userId); _// "sms" / "email" / "app"_ rabbitTemplate.convertAndSend("minimall.notify", channel,

 new NotifyMessage(UUID.randomUUID().toString(), userId, title, content)); }

### 这里发送的是命令式的“通知请求”，所以用 direct 交换机按渠道精确投递。偏好值必须限定在三种渠道之 内（枚举更好），否则拼错的渠道会触发 NO\_ROUTE 退回。

### 练习 46-11 解答　在 @JsonTest 中注入 Boot 的 ObjectMapper ，先转换成消息，再把消息体解析成 JsonNode 检查（已在验证工程中运行通过，打印 fields = \[eventId, schemaVersion, occurredAt, orderId, orderNo, userId, totalAmount\] ）：

**Java**

Message message = converter.toMessage(event, new MessageProperties()); JsonNode json = objectMapper.readTree(message.getBody());

List\<String\> names = new ArrayList\<\>(); json.fieldNames().forEachRemaining(names::add);

assertThat(names).containsExactlyInAnyOrder("eventId", "schemaVersion", "occurredAt", "orderId", "orderNo", "userId", "totalAmount");

assertThat(json.get("occurredAt").isTextual()).isTrue(); assertThat(json.get("occurredAt").asText()).endsWith("Z");

assertThat(json.get("totalAmount").isNumber()).isTrue();

### 用 containsExactlyInAnyOrder 而不是 contains ，是为了在有人无意中增加、删除或改名字段时立刻失败，

### 迫使他思考这次变化是否兼容（46.8.4 节）。

**练习 46-12 解答**　根本原因在启动日志里：手工创建的队列是非持久化的，应用声明的是持久化的，参数不 一致，Broker 以 406 PRECONDITION\_FAILED 关闭信道。 RabbitAdmin 用同一个信道依次声明交换机、队列和 绑定，信道被关闭后，**排在后面的积分队列绑定没有被创建**； RabbitAdmin 还会重试几次，所以启动慢了十 几秒。积分监听器照常启动，因为同名队列确实存在，但这个队列只有默认交换机的绑定，永远收不到订单事 件。验证时 rabbitmqctl list\_queues 显示 minimall.points.queue false 0 1 ， list\_bindings 中只剩通 知队列的绑定。修复：删除这个队列（管理界面或 rabbitmqctl delete\_queue minimall.points.queue ），重 启应用让它按代码重新声明，验证时重启后两个绑定都恢复了。生产环境中队列里可能有消息，更稳妥的做法 是声明一个新名字的队列并绑定，切换消费者后再删除旧队列。预防：应用拥有的拓扑只由代码声明，部署后 检查绑定。

**练习 46-13 解答**　virtual-host 是 Broker 中虚拟主机的名字，不是应用名。Broker 中没有名为 minimall 的 vhost，客户端在 connection.open （类 10、方法 40）时被拒绝，回复码 530 NOT\_ALLOWED 。这类错误不 被视为致命，监听容器在后台不断重试，所以应用能启动、日志周期性报错。如果主机写的是 localhost ， 而 Broker 只能通过 127.0.0.1 访问，这个 530 会像 46.4.4 节末尾说的那样被 Connection refused 掩盖。 修复：使用默认的 / （ virtual-host: / ，或者不配置）；确实需要独立 vhost 时，先创建并授权： rabbitmqctl add\_vhost minimall 与 rabbitmqctl set\_permissions -p minimall minimall ".\*" ".\*"

Java 后端开发完整自学教材 · 第三卷（下） 第 46 章 RabbitMQ 基础

`".*"` （Docker 中也可以在首次启动时用环境变量 `RABBITMQ_DEFAULT_VHOST` 创建）。另外注意 `/minimall` 与 `minimall` 是两个不同的名字。

**练习 46-14 解答**　类级 `@RabbitListener` 配合多个 `@RabbitHandler` 时，容器必须先把消息转换成对象，才 能决定调用哪个方法，所以无法用方法参数推断类型，转换器只能读 `__TypeId__` 头。生产者写进去的是**订单** **服务的类名** `com.example.order.event.OrderCreatedEvent` ：第一次报错是因为它不在受信任的包中；改成 \* 之后，受信任检查通过了，可通知服务的类路径上根本没有这个类，于是报“Class not found”（验证工程 中的真实输出： `MessageConversionException: failed to resolve class name. Class not found` `[com.example.order.event.OrderCreatedEvent]` ）。修复方法一：每种事件一个队列、一个监听方法，参数写 具体类型，转换器以参数类型为准，完全不看 `__TypeId__` （46.6.6 节）。方法二：两端约定逻辑类型名，在 `DefaultJackson2JavaTypeMapper` 上 ` setIdClassMapping(Map.of("orderCreated",  `各自的类`.class))` ，生产 者写出的 `__TypeId__` 变成 `orderCreated` ，消费者把它映射到自己的类（验证输出： `mapped __TypeId__ =` `orderCreated` ， `consumer reads -> ConsumerOrderCreated[...]` ）。一个队列确实要承载多种事件时选方法 二，逻辑类型名本身就是稳定的契约；任何情况下都不要用 \* 关闭受信任检查。

**练习 46-15 解答**　事件类实现 `Serializable` 后， `SimpleMessageConverter` 使用 Java 原生序列化： `content_type` 是 `application/x-java-serialized-object` ，消息体以 `aced0005` 开头（第 14 章介绍过的魔 数）。为了防范反序列化漏洞，Spring AMQP 默认不允许反序列化任何未授权的类，于是抛出 `SecurityException` 。虽然调用 `addAllowedListPatterns("com.example.minimall.*")` 之后能读回对象（验证 时输出 `after allow list = Ping[text=hi]` ），仍然不推荐：消息在管理界面中不可读；只有 Java、并且拥 有同一个类的程序才能解析；类结构变化（字段、 `serialVersionUID` ）容易导致旧消息无法读取；反序列化 本身是安全风险；体积也更大，一个只有一个字段的 record 就有 102 字节。跨服务消息应使用 JSON （46.6.6 节）。

**练习 46-16 解答**　参考步骤：Exchanges 页底部 Add a new exchange（Type 选 topic）；Queues and Streams 页添加三个队列；在交换机详情页的 Bindings 区域依次添加三个绑定；在同一页的 Publish message 中填写 Routing key 和 Payload 发送。建议的 5 条 routing key 与预期结果： `order.created` 进 入 `order.*` 与 `order.#` ； `order.created.vip` 只进入 `order.#` ； `order` 只进入 `order.#` ； `order.cancelled` 三个队列都进入； `refund.cancelled` 只进入 `#.cancelled` 。在每个队列的 Get messages 中（保持默认的 Nack message requeue true）可以看到每条消息的 Routing Key 与 Payload。

**练习 46-17 解答**　关闭消费者后连续下 3 单，两个队列的 Ready 都变成 3、消费者数为 0，下单接口照常返 回 201。重启应用（去掉参数）后，监听容器一连上 Broker，积分消费者立刻处理完 3 条，通知消费者每条 约 300 ms、1 秒左右处理完，Ready 回到 0，积分接口返回 3 单金额之和。46.6.5 节调试训练中的真实记录 与此一致：积压的 2 条消息在应用启动后 1 秒之内处理完毕。有一个现象值得注意：H2 是内存数据库，重启 后订单数据已经没了，消息却还在队列里，说明消息的生命周期独立于生产者进程。这体现了 MQ 的时间解 耦与缓冲作用：消费者暂时不在，生产者不受影响，消息不会丢失，恢复后自动补上。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

**PHASE 6 · MIDDLEWARE · 中间件**

## 第 47 章

# RabbitMQ 实战：可靠投递、重试、死信与幂等 消费

_Chapter 47 · RabbitMQ in Practice: Reliability_

**本章学习目标**

- 画出一条消息从生产者到消费者的完整路径，指出三段中每一个可能丢失消息的位置，并为每一处说 出对策。
- 配置并解释 Publisher Confirms 与 Returns，区分 ack、nack 与“被退回却仍然 ack”三种结果， 写出发送失败后的补偿逻辑。
- 解释 durable、persistent 与 quorum 队列各自保证什么，说出 RabbitMQ 4 中 quorum 队列与 经典队列的区别（包括默认投递上限 20）。
- 比较 Spring 的 none / auto / manual 三种确认模式，正确使用 `basicAck` 、 `basicNack` 、 `basicReject` ，独立排查 Unacked 堆积与无限重投。
- 配置本地重试与死信队列，读懂 `x-death` 消息头，完成“告警 → 排查 → 修复 → 重放”的死信处 理流程。
- 用 TTL + 死信实现“订单 30 分钟未支付自动取消”，说明延迟插件的适用场景与局限。
- 解释 at-least-once 为什么一定会产生重复消息，分别用去重表唯一索引、Redis `SET NX EX` 、状态 机条件更新实现幂等消费。
- 用本地消息表（Outbox）保证“数据库提交”与“消息发送”的最终一致，并能完整回答“如何保 证消息不丢失”“重复消费怎么办”“消息积压怎么办”。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 23 章（事务、行锁、唯一索引上的并发插入）；第 39 章（ `@Transactional` 、 `@TransactionalEventListener(AFTER_COMMIT)` 与本地消息表的思想）；第 44 章（ `SET NX EX` 、用 ZSet 做延迟任务）；第 46 章（AMQP 模型、交换机与绑定、 `RabbitTemplate` 、 `@RabbitListener` 、 `OrderCreatedEvent` 与 `OrderEventRelay` ）。
- **本章解决的问题**：第 46 章的消息“能发能收”，但网络抖一下、Broker 重启一次、消费者抛一个 异常，消息就可能丢失、无限重投或者被处理两次。本章把这些风险逐一找出来，并给出生产环境可 用的解决方案。
- **后续应用**：第 48、49 章用 JUnit、Mockito 与 Testcontainers 测试消息代码；第 51 章用 Docker Compose 编排 RabbitMQ；第 54 章的指标与告警规则（可用来监控队列深度、为死信队列告 警）；第 57 章的幂等设计与定时任务兜底；第 58 章微服务中的分布式事务；第 60 章秒杀系统的 削峰；第 64 章 LearnHub 的事件、延迟取消与幂等消费。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

第 46 章结束时，MiniMall 已经能在下单后发布 `OrderCreatedEvent` ，通知服务和积分服务各自从自己的队 列里消费。那个版本在“一切正常”时工作得很好，可生产环境从来不会一切正常。本章的目标只有一个：**让** **每一条重要的消息，要么最终被正确处理一次，要么停在一个人能看到的地方**——绝不悄悄消失，也不无限 循环。

本章延续第 46 章的订单事件：仍然是 topic 交换机 `minimall.events` 、事件 record `OrderCreatedEvent` （带 `eventId` 与 `schemaVersion` ）、 `Jackson2JsonMessageConverter` 与积分队列 `minimall.points.queue` ， 在此基础上增加死信交换机 `minimall.dlx` 、每个业务队列的死信队列（ `minimall.xxx.dlq` ）、延迟队列 `minimall.order.delay.queue` ，以及一个新事件 `OrderPaidEvent` （routing key `order.paid` ）。第 46 章

46.10 节末尾列出的五个漏洞，分别在本章解决：提交与发送之间的窗口（47.10 节）、不知道 Broker 是否 收下（47.2 节）、毒消息无限重投（47.4–47.6 节）、积分被加两次（47.8 节）、积分只存在内存中（47.13 节）。

**重要说明** **本章的实验环境** 本章所有日志、 `rabbitmqctl` 与管理 HTTP API 的输出，都来自笔者在一台真实 RabbitMQ 4.1.8 （Erlang 27）上的实测，应用为 Spring Boot 3.5.16，数据库为 MySQL 8.4。为了不与其他实验互相 干扰，笔者使用了独立的 virtual host `book_ch47` ；你在自己电脑上用第 46 章的 Docker 容器 （ `rabbitmq:4.1-management` ， `localhost:5672` ，管理界面 `15672` ）时，vhost 是默认的 / ，在 HTTP API 的路径里写成 `%2F` ， `rabbitmqctl` 命令也不需要 `-p book_ch47` 。配套工程连接 RabbitMQ 的主机 写的是 `localhost` ，而 46.4.1 节的容器只把端口发布到了 `127.0.0.1` ：连接正常时没有影响（客户端先 尝试的就是 `127.0.0.1` ），但密码错误、vhost 不存在这类连接错误，会被随后尝试 `::1` 得到的 `Connection refused` 掩盖，应用甚至照常启动（46.4.4 节末尾）；排查连接问题时，先把主机换成 `127.0.0.1` 。日志时间统一为 UTC；引用日志时去掉了 logger 名后面用于对齐的空格，过长的行按页 宽折行，省略的部分用 `...` 标出。

配套工程是 配套源码/章节示例`/ch47-rabbitmq-reliability/` 。除了业务代码，它还有一个只在 `lab` profile 下生效的 `lab` 包，里面是本章各种“错误示范”的监听器和实验接口，用来复现每一个故障现 场。

### 47.1 消息可能在哪里丢失 MUST KNOW

### 47.1.1 一条消息的完整旅程

讨论“可靠”之前，先把消息走过的路画出来。以“下单后 30 分钟未支付自动取消”为例，订单事件从产生 到被处理，要经过三段路：

订单服务 第一段 交换机 队列 第三段 消费者 事务提交 发送与路由 minimall.events 第二段：存储 投递与确认 处理后 ack

图中的三段分别是：**第一段**，生产者把消息交给 Broker（发送 + 路由）；**第二段**，消息在 Broker 内部等待 （存储）；**第三段**，Broker 把消息交给消费者，直到消费者确认处理完毕。每一段都有自己的丢失方式，也 有自己的对策，后面的小节就按这个顺序展开。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

### 47.1.2 第一段：生产者到 Broker

1. **提交了事务，消息却没发出去**。第 46 章的 `OrderEventRelay` 在 `AFTER_COMMIT` 阶段发送。如果事务提交 之后、发送之前进程崩溃，或者恰好 RabbitMQ 连不上，订单已经存在，消息却永远不会再有人发 （47.10 节）。
2. **以为发出去了，其实没有**。AMQP 的发布命令 `basic.publish` 没有应答， `convertAndSend` 正常返回只代

表数据写进了本机的网络缓冲区，Broker 可能根本没收到（47.2 节）。

3. **交换机不存在**。发到一个不存在的交换机，Broker 关闭这个通道，消息被丢弃。
4. **路由不到任何队列**。routing key 写错、绑定漏了，交换机找不到匹配的队列，默认**静默丢弃**——不报 错、不告警，这是最隐蔽的一种丢失。

### 47.1.3 第二段：Broker 内部

1. **没有持久化**。非持久化的队列在 Broker 重启后消失；持久化队列中的非持久化消息，重启后同样消失 （47.3 节）。
2. **单点故障**。只有一个节点，磁盘坏了，所有消息都没了。需要复制的队列（RabbitMQ 4 中是 quorum 队列）。
3. **被 Broker 主动丢弃**。队列达到长度上限时默认丢弃队头的消息；消息 TTL 过期；quorum 队列中的消息 投递失败超过 20 次（47.4 节的实测）。如果没有配置死信交换机，这些消息都会直接消失（47.6 节）。

### 47.1.4 第三段：Broker 到消费者

1. **自动确认**。AMQP 的 autoAck 模式（Spring 的 `none` ）下，消息一发出就被 Broker 删除，消费者处理 到一半崩溃，消息就丢了（47.4 节）。
2. **先确认、后处理**。手动确认时如果先 `basicAck` 再处理，处理失败也找不回来了。
3. **失败后被丢弃**。处理失败、拒绝且不重新入队，队列又没有死信交换机，消息直接消失。

还有两种情况不是“丢失”，却同样危险：消费者**忘记确认**，消息永远卡在 Unacked 状态；消费者**失败后无**

**条件重新入队**，一条消息在队列和消费者之间无限循环。它们分别是 47.4 节两个调试训练的主角。

把三段的风险与本章的对策放在一起：

| **位置** | **典型风险** | **对策** | **小节** |
| --- | --- | --- | ---: |
| 提交后、发送前 | 进程崩溃、Broker 不可用 | 本地消息表 + 定时投递 | 47.10 |
| 生产者到交换机 | 网络失败、交换机不存在 | Publisher Confirms + 重试 | 47.2 |
| 交换机到队列 | 无法路由 | mandatory + Returns | 47.2 |
| Broker 内部 | 重启、单点、溢出、过期 | durable + persistent + quorum + 死信 | 47.3、47.6 |
| Broker 到消费者 | 自动确认、失败丢弃 | 手动或 auto 确认 + 重试 + 死信 | 47.4–47.6 |
| 消费者 | 重复投递 | 幂等消费 | 47.8 |

**通俗理解** **寄一份重要合同**

你要把一份合同寄给客户。第一段，你把文件交给快递员：要拿到**寄件回执**（Publisher Confirm），如 果地址写错了快递员要**退回给你**（Return），而不是随手扔掉。第二段，文件在快递公司的仓库里：仓 库要防火防盗（持久化），重要的件最好存两三份（quorum 队列）。第三段，派送给客户：要客户**签**

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

**收**（ack），没人签收就再派一次（重新投递）；派了多次都失败的件放进“问题件”货架（死信队 列），由专人处理。客户可能收到两份同样的合同，所以合同上要有编号，客户按编号判断是不是看过 了（幂等）。

回到技术：可靠性是端到端的，要在三段上分别设防，并且在消费端接受“可能重复”这个事实。

**开发者思维** **“不丢消息”是一条链，不是一个开关**

很多人以为打开 Publisher Confirms 就“可靠”了。其实上表的每一行都是这条链上的一环：确认了发 送、却用了非持久化队列，Broker 一重启就丢；队列持久化了、消费者却是自动确认，崩溃时照样丢。 **任何一环缺失，整条链的保证就退化为“尽力而为”**。

反过来，也不是所有消息都值得付出全部代价。“订单超时取消”“支付成功发积分”丢了会造成资损 或客诉，要做全套；“商品浏览量 +1”丢几条无所谓，用最简单的方式发送即可，甚至不必经过消息队 列。设计时先问：这条消息丢了、重复了，分别会发生什么？

### 47.2 生产者确认：Publisher Confirms 与 Returns MUST KNOW

### 47.2.1 convertAndSend 返回了，消息就到了吗

第 46 章的 `RabbitTemplate.convertAndSend` 调用一返回，代码就继续往下走了。可是 AMQP 中的 `basic.publish` 是一条**单向命令**：客户端把它写进 TCP 连接就算完成，Broker 不会回复任何东西。下面这些 情况， `convertAndSend` 都不会抛出异常：

- 消息在网络上丢了，或者 Broker 收到之后、写盘之前崩溃了；
- routing key 匹配不到任何队列，消息被交换机丢弃；
- 交换机不存在——Broker 会异步地关闭通道，但这时方法早已返回。

要知道“Broker 到底收没收到”，需要 Broker 回信。RabbitMQ 提供了两种回信机制。

### 47.2.2 Confirm 回答“收到没有”，Return 回答“送进队列没有”

**发布确认（Publisher Confirms）**：通道进入确认模式后，Broker 为通道上发布的每一条消息回复一个确 认： `basic.ack` 表示 Broker 已经接管了这条消息（对持久化消息来说，已经写入了队列的存储）， `basic.nack` 表示 Broker 无法处理它（例如队列已满并且拒绝新消息）。

**退回（Returns）**：发布时带上 `mandatory` 标志，如果交换机找不到任何匹配的队列，Broker 不再静默丢

弃，而是用 `basic.return` 把消息原样退回给生产者，并附上原因（ `312 NO_ROUTE` ）。

两者回答的是不同的问题，缺一不可：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

生产者 交换机 队列

basic.publish（mandatory=true）

| \[能路由\] | 写入队列（持久化） |
| --- | --- |

alt

basic.ack

\[无法路由\]

basic.return 312 NO\_ROUTE

basic.ack（Broker 已处理完这条消息）

\[交换机不存在\]

channel.close 404 NOT\_FOUND

未确认的消息由 Spring 回调 ack=false

### 注意中间那条分支：无法路由的消息，Broker 先退回、再 ack。ack 的含义是“这条消息我处理完了”，而 “处理”的结果恰恰是“没有队列要它”。只看 ack 不看退回，会把这种消息当成发送成功。 在 Spring Boot 中开启两者只需要配置（完整文件见 47.13 节）：

**src/main/resources/application.yml（节选）** **YAML**

spring: rabbitmq:

 publisher-confirm-type: correlated _# 发布确认：异步回调，并能关联到具体消息_ publisher-returns: true _# 开启退回_

 template: mandatory: true _# 发送时带 mandatory 标志_

publisher-confirm-type 有三个取值： none （默认，不开启）、 correlated （Broker 的确认通过回调送 回，并能用 CorrelationData 对应到某一条消息）、 simple （需要在 RabbitTemplate.invoke 中调用 waitForConfirms 同步等待，适合批量发送后统一等待的场景）。业务代码几乎总是用 correlated 。 template.mandatory 不写时，Spring Boot 会让它跟随 publisher-returns 的值（笔者查看了 3.5.16 中 RabbitTemplateConfigurer 的实现）；显式写出来，读配置的人一眼就能看懂。

### 回调在 RabbitTemplateCustomizer 中注册，它会作用于 Spring Boot 自动配置的那个 RabbitTemplate ：

**src/main/java/com/example/minimall/config/RabbitMqConfig.java（节选）** **Java**

@Bean public RabbitTemplateCustomizer reliablePublishingCustomizer() {

 return template -\> { template.setConfirmCallback((correlation, ack, cause) -\> {

 String id = correlation == null ? null : correlation.getId(); if (ack) {

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

 log.debug("broker ack, correlationId={}", id); } else {

 log.error("broker NACK, correlationId={}, cause={}", id, cause); }

 }); template.setReturnsCallback(returned -\> log.error(

 "message returned, replyCode={}, replyText={}, exchange={}, " + "routingKey={}", returned.getReplyCode(),

 returned.getReplyText(), returned.getExchange(), returned.getRoutingKey()));

 }; }

- ConfirmCallback 的三个参数：发送时传入的 CorrelationData （没传就是 null ）、是否 ack、nack 的 原因。
- ReturnsCallback 收到的 ReturnedMessage 包含被退回的消息、退回码、原因、交换机和 routing key。
- 一个 RabbitTemplate 只能设置一个 ConfirmCallback 和一个 ReturnsCallback ，再次设置会抛出

### IllegalStateException 。所以全局回调只做“记录”，某一条消息的处理结果用 CorrelationData 的 Future 去等（下面的实验和 47.10 节的投递任务都这样做）。

## 47.2.3 实测：ack、退回与 nack

### 配套工程的 lab profile 提供了一个实验接口：发送一条消息，同步等待 Broker 的确认，把结果返回给调用

### 者。核心代码：

**src/main/java/com/example/minimall/lab/LabController.java（节选）** **Java**

CorrelationData correlation = new CorrelationData(id); rabbitTemplate.convertAndSend(exchange, routingKey, "hello " + id, correlation);

CorrelationData.Confirm confirm = correlation.getFuture().get(5, TimeUnit.SECONDS); ReturnedMessage returned = correlation.getReturned(); _// 被退回时不为 null_

### 依次发送 6 条消息：c-1 发往 minimall.events ，routing key lab.confirm 绑定了一个实验队列；c-2 的

### routing key lab.unknown 没有任何绑定；c-3 发往一个不存在的交换机；m-1 到 m-3 通过默认交换机发往 lab.maxlen.queue ，这个队列声明了 x-max-length=2 与 x-overflow=reject-publish （满了就拒绝新消 息）。接口的返回值（运行结果，c-3 的长行已折行）：

POST /lab/publish?exchange=minimall.events&routingKey=lab.confirm&id=c-1 {"id":"c-1","ack":true,"reason":null,"returned":null}

POST /lab/publish?exchange=minimall.events&routingKey=lab.unknown&id=c-2 {"id":"c-2","ack":true,"reason":null,"returned":"312 NO\_ROUTE"}

POST /lab/publish?exchange=minimall.no-such-exchange&routingKey=lab.confirm&id=c-3 {"id":"c-3","ack":false,"reason":"channel error; protocol method: #method\<channel.close\> (reply-code=404, reply-text=NOT\_FOUND - no exchange 'minimall.no-such-exchange' in vhost 'book\_ch47', class-id=60, method-id=40)","returned":null}

POST /lab/publish?exchange=&routingKey=lab.maxlen.queue&id=m-1 {"id":"m-1","ack":true,"reason":null,"returned":null}

POST /lab/publish?exchange=&routingKey=lab.maxlen.queue&id=m-2 {"id":"m-2","ack":true,"reason":null,"returned":null}

POST /lab/publish?exchange=&routingKey=lab.maxlen.queue&id=m-3 {"id":"m-3","ack":false,"reason":null,"returned":null}

### 同一时间的应用日志（去掉了 logger 名后面用于对齐的空格；长行已折行，第三行重复的错误原因用 ...

### 代替）：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战 `01:56:53.842 ERROR [nectionFactory2] RabbitMqConfig : message returned, replyCode=312,`
`     replyText=NO_ROUTE, exchange=minimall.events, routingKey=lab.unknown `

```
01:56:53.955 ERROR [ 127.0.0.1:5672] ingConnectionFactory : Shutdown Signal: channel    error; protocol method: #method<channel.close>(reply-code=404, reply-text=NOT_FOUND    - no exchange 'minimall.no-such-exchange' in vhost 'book_ch47', class-id=60,
    method-id=40)
01:56:53.956 ERROR [nectionFactory1] RabbitMqConfig : broker NACK, correlationId=c-3,    cause=channel error; protocol method: #method<channel.close>(reply-code=404, ...)01:56:54.258 ERROR [nectionFactory1] RabbitMqConfig : broker NACK, correlationId=m-3,    cause=null
```

四种结果对应四种情况：

- **c-1：ack**。消息进入了队列，这是唯一真正“成功”的情况。
- **c-2：ack + 退回**。 `ack` 为 `true` ， `returned` 却是 `312 NO_ROUTE` ， `ReturnsCallback` 也记录了 ERROR。**判断发送成功必须同时满足“ack 且没有被退回”**。
- **c-3：ack 为 false**。交换机不存在，Broker 用 404 关闭了通道。严格地说 Broker 并没有发出 `basic.nack` ，是 Spring 发现通道关闭时，把这个通道上所有还没确认的消息都以 `ack=false` 回调，原 因就是关闭通道的那条错误。
- **m-3：真正的 nack**。队列已满且设置了 `reject-publish` ，Broker 回复 `basic.nack` ，原因为 `null` 。前 两条消息都 ack 了，说明 nack 是逐条发生的。

**深入原理** **确认机制的底层：序号、批量确认与“什么时候才 ack”** **ADVANCED** 通道执行 `confirm.select` 进入确认模式后，客户端和 Broker 都从 1 开始为这个通道上发布的消息编 号。Broker 回复的 `basic.ack` 携带这个序号，并可能带上 `multiple=true` ，表示“这个序号及之前的 所有消息都确认了”——Broker 用批量确认减少网络往返。Java 客户端维护“已发送、未确认”的序 号集合，Spring AMQP 再把序号映射回你传入的 `CorrelationData` ，完成它的 `Future` ，并调用 `ConfirmCallback` 。

ack 的时机由队列决定：持久化消息进入经典队列，要在消息写入磁盘之后才确认；进入 quorum 队 列，要等多数副本都写入日志之后才确认。这就是开启确认后发送延迟变大的原因，也是“确认”能提 供可靠性保证的原因。路由到多个队列的消息，要所有队列都接管之后才 ack；无法路由的 mandatory 消息， `basic.return` 一定先于 `basic.ack` 到达，所以 Spring 能在完成 `Future` 之前把 `getReturned()` 准备好。

### 47.2.4 发送失败之后怎么办

知道了失败，还要决定怎么处理。常见的三种做法：

1. **同步等待确认，失败就重试**。用 `correlation.getFuture().get(`超时) 等结果，nack、退回或超时就按退 避间隔重试几次。简单，但每条消息都要等一个网络往返，吞吐量受限。
2. **异步回调，失败就记录**。发送后立即返回，在 `ConfirmCallback` 中把失败的消息记下来，由补偿任务重 发。吞吐量高，但要自己维护“已发送未确认”的消息，进程重启时这些内存数据也会丢失。
3. **先写数据库，再由投递任务发送**。消息先随业务数据一起写入本地消息表，投递任务按方式 1 发送并在确 认后标记“已发送”。这就是 47.10 节的 Outbox，也是本章配套工程采用的方案。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

**常见错误** **以为 template.retry 能处理 nack** **错误写法**：配置了 `spring.rabbitmq.template.retry.enabled=true` ，认为“发送失败会自动重试”。 **后果**： `template.retry` 只在发送**抛出异常**时重试，例如连接被拒绝（ `AmqpConnectException` ）。 nack、退回和“一直没有确认”都不是异常，它们通过回调异步到达， `template.retry` 完全感知不 到。消息照样丢。

**正确写法**：把“是否 ack、是否退回、有没有超时”作为发送结果来检查，失败时由业务代码决定重试 或落库（47.10 节的 `OutboxRelay` ）。 `template.retry` 可以保留，用来应对短暂的连接中断。

**开发者思维** **被退回的消息该重试吗？** 网络抖动导致的失败，重试几次通常就好了；可“无法路由”多半是配置错误——绑定漏了、routing key 拼错了、消费者的队列还没部署。立刻重试一百次，结果也是一百次退回。更合理的做法是：记录 ERROR 并告警，按较长的间隔重试，超过次数后标记为失败等待人工处理。47.6.5 节会看到，在一次 “升级时绑定没有声明上”的事故中，正是这样的退避重试让被退回的支付事件一直留在本地消息表 里，绑定补上之后自动送达；而同一次事故里被旧绑定“接收”了的订单事件，因为没有被退回，反而 没人发现它去错了地方。

### 47.3 消息持久化：durable、persistent 与 quorum 队列 MUST KNOW

### 47.3.1 三个“持久”缺一不可

Broker 重启（升级、宕机、运维误操作）之后，哪些东西还在？取决于三个设置：

| **对象** | **设置** | **不设置的后果** | **Spring AMQP 的默认** |
| --- | --- | --- | --- |
| 交换机 | durable | 重启后交换机消失，生产者发送时报 404 | `ExchangeBuilder` 默认 durable |
| 队列 | durable | 重启后队列连同其中所有消息一起消失 | `QueueBuilder.durable(...)` 、 `new Queue(name)`都是 durable |
| 消息 | persistent（ `delivery_mode=2` ） | 队列还在，消息没了 | `MessageProperties` 默认 `PERSISTENT` |

三者是“与”的关系：持久化队列里的非持久化消息，重启后照样丢失；持久化消息发进非持久化队列，队列 都没了，消息自然也没了。Spring AMQP 的默认值已经替你选对了，你要警惕的是两种“手动改坏”的写 法： `QueueBuilder.nonDurable(...)` ，以及为了“提速”把消息设成

`MessageDeliveryMode.NON_PERSISTENT` 。47.6.3 节用管理 API 查看死信消息时会看到 `"delivery_mode": 2` ， 那就是持久化消息的标志。

持久化解决的是“重启”，不是“硬盘坏了”。单节点的 RabbitMQ 磁盘损坏、虚拟机被销毁，持久化的消 息一样会丢。要扛住单个节点的故障，消息必须**复制**到多个节点上，这就是 quorum 队列。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

### 47.3.2 经典队列与 quorum 队列

RabbitMQ 3.8 引入了**仲裁队列（Quorum Queue）**：一个队列在多个节点上各有一个副本，副本之间用 Raft 共识算法同步，一条消息被**多数副本**写入日志后才算提交，这时 Broker 才向生产者确认。3 个节点的集 群可以容忍 1 个节点故障，5 个节点可以容忍 2 个。RabbitMQ 4.0 移除了经典队列的镜像功能（Classic Mirrored Queues），需要复制的队列只能使用 quorum 队列（或者面向海量数据回放的 Stream）。

| **对比项** | **经典队列（classic）** | **quorum 队列** |
| --- | --- | --- |
| 复制 | 不复制，所在节点故障即不可用 | Raft 复制，多数派存活即可用 |
| 持久性 | 可以 durable，也可以临时 | 只能 durable，消息总是写盘 |
| exclusive / auto-delete | 支持 | 不支持 |
| 毒消息保护 | 无 | 投递次数上限，4.x 默认 20 |
| 适合 | 临时队列、回复队列、可丢弃的广播 | 订单、支付、积分等业务队列 |

单节点环境也能声明 quorum 队列（只有一个副本，不提供复制），所以开发环境与生产环境可以使用同一 套声明代码，生产环境部署 3 节点集群时副本自动分布。

**通俗理解** **重要文件存三份** 经典队列像只存在一台电脑上的文件，电脑一坏就没了；quorum 队列像同时存在三个人手里的文件， 修改时要至少两个人确认“我记下了”才算数。坏掉一台，剩下两份还能对上账；修改有点慢（要等多 数人确认），换来的是“确认过的内容不会丢”。

回到技术：quorum 队列的“多数派写入后才确认”与 47.2 节的 Publisher Confirms 组合起来，生产 者收到 ack 时，消息已经安全地存在多个节点上。

### 47.3.3 声明 quorum 队列

在 `QueueBuilder` 上调用 `.quorum()` ，它会加上参数 `x-queue-type=quorum` ：

`src/main/java/com/example/minimall/config/RabbitMqConfig.java`**（节选）** **Java** `Queue pointsQueue = QueueBuilder.durable(POINTS_QUEUE)`

`         .quorum()                                    ``// x-queue-type = quorum` `         .deadLetterExchange(DEAD_LETTER_EXCHANGE)    `` // 47.6  `_节：处理失败的去处_

```
        .deadLetterRoutingKey(POINTS_FAILED_KEY)        .build();
```

应用启动后，Spring Boot 自动配置的 `RabbitAdmin` 会在第一次建立连接时声明容器中所有的交换机、队列 和绑定。用管理 HTTP API 看看 Broker 里实际有什么。读者环境的命令是：

**Shell**

```
curl -s -u minimall:minimall123 http://localhost:15672/api/queues/%2F
```

笔者的 vhost 是 `book_ch47` ，返回的 JSON 很长，下面用 Node.js 提取了每个队列的类型、持久性、消费者 数、副本信息与参数，只保留 3 个业务队列和 1 个实验用的经典队列（运行结果； `x-message-ttl` 为 10000 是因为实验时把支付超时缩短成了 10 秒，47.7 节）：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

lab.requeue.queue type=classic durable=true consumers=1 x-queue-type = "classic"

minimall.order.delay.queue type=quorum durable=true consumers=0 leader=rabbit@localhost members=\["rabbit@localhost"\] delivery\_limit=20

 x-dead-letter-exchange = "minimall.events" x-dead-letter-routing-key = "order.timeout"

 x-message-ttl = 10000 x-queue-type = "quorum"

minimall.order.timeout.queue type=quorum durable=true consumers=1 leader=rabbit@localhost members=\["rabbit@localhost"\] delivery\_limit=20

 x-dead-letter-exchange = "minimall.dlx" x-dead-letter-routing-key = "order.timeout.failed"

 x-queue-type = "quorum" minimall.points.queue type=quorum durable=true consumers=1

 leader=rabbit@localhost members=\["rabbit@localhost"\] delivery\_limit=20 x-dead-letter-exchange = "minimall.dlx"

 x-dead-letter-routing-key = "points.failed" x-queue-type = "quorum"

### 几个值得注意的地方：

- quorum 队列多了 leader 与 members 两个字段：单节点上只有一个成员，它自己就是 leader。生产集

### 群中 members 会列出三个节点。

- 经典队列也有参数 x-queue-type = "classic" ：笔者用 HTTP API 创建一个不带任何参数的队列再读回 来，同样能看到这一项，说明它是 RabbitMQ 4.1 自己记录的队列类型。
- 每个 quorum 队列都有 delivery\_limit=20 ——声明时并没有指定，这是 RabbitMQ 4.x 为 quorum 队 列设置的默认投递次数上限，47.4.6 节会看到它的实际效果。

### 队列的类型和参数在第一次声明时就固定了。把一个已经存在的经典队列改声明为 quorum，Broker 会拒绝 （笔者用 HTTP API 尝试的真实返回）：

{"error":"bad\_request","reason":"inequivalent arg 'x-queue-type' for queue 'lab.confirm.queue' in vhost 'book\_ch47': received 'quorum' but current is 'classic'"}

### 在应用里，同样的问题表现为启动时的 PRECONDITION\_FAILED ，47.6 节的调试训练会完整地排查一次。

### 警告 持久化不是“不丢”的全部

### 持久化 + 单节点，扛不住磁盘损坏；持久化 + quorum，但生产者不开启确认，Broker 在写入之前崩 溃时生产者毫不知情；持久化 + 确认，消费者却用自动确认，消息在消费端丢失。47.1 节那张表的每一 行都要做到，“消息不丢”才成立。

### 最佳实践 业务队列的默认配置

1. 交换机与队列都 durable，消息使用默认的持久化模式。
2. 承载业务事件的队列一律声明为 quorum 队列，并配置死信交换机（47.6 节）。
3. 生产环境部署 3 个节点的集群，客户端配置多个地址（ spring.rabbitmq.addresses ）。
4. 只有临时性的队列（例如每个实例一个的缓存失效广播队列，第 46 章）才使用 exclusive、auto- delete 的经典队列。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

### 47.4 消费者确认：ACK 的三种结局 MUST KNOW

### 47.4.1 投递不等于处理完

Broker 把消息推送给消费者，只是“投递”；消费者可能处理到一半就崩溃、可能处理失败、也可能处理成 功。所以 RabbitMQ 让消费者**显式告诉它结果**：在收到确认之前，消息处于 **Unacked（已投递、未确认）** 状态，仍然由 Broker 保管；一旦这个消费者的通道或连接断开，所有 Unacked 的消息会自动回到队列，标 记为 `redelivered=true` ，再投递给其他消费者。

这条规则带来两个直接推论：一、只要不确认，消息就不会丢；二、消息可能被投递不止一次（第一次处理成 功了，确认还没送达连接就断了）。第二条是 47.8 节幂等的起点。

### 47.4.2 AMQP 的三个动作

| **方法** | **含义** | **能否批量** | **能否重新入队** |
| --- | --- | --- | --- |
| `basicAck(deliveryTag,multiple)` | 处理成功，删除消息 | `multiple=true` 时确认该序号及之前的所有消息 | — |
| `basicNack(deliveryTag,multiple, requeue)` | 处理失败 | 可以 | `requeue=true` 放回队列；`false` 丢弃或进入死信 |
| `basicReject(deliveryTag,requeue)` | 处理失败（AMQP 原生命令） | 不可以 | 同上 |

`deliveryTag` 是 Broker 在**一个通道内**为每次投递分配的递增序号，从 1 开始。它只在投递它的那个通道上有 意义：用另一个通道去确认，或者对同一个序号确认两次，Broker 会以 `PRECONDITION_FAILED - unknown` `delivery tag` 关闭通道（练习 47-12 的现场）。

### 47.4.3 Spring 的三种 acknowledge-mode

Spring AMQP 在 AMQP 之上包了一层，由 `spring.rabbitmq.listener.simple.acknowledge-mode` 选择：

| **模式** | **AMQP 层面** | **谁发确认** | **风险** |
| --- | --- | --- | --- |
| `none` | autoAck=true，投递即删除 | 没有人 | 消费者崩溃或抛异常，消息直接丢失 |
| `auto` （默认） | 需要确认 | 容器：方法正常返回发 ack，抛异常发reject | 默认会把失败的消息重新入队 |
| `manual` | 需要确认 | 你的代码调用 `Channel` 的方法 | 忘记确认、重复确认、抛异常却没有 nack |

特别注意：**Spring 的** `auto` **不是 AMQP 的 autoAck**。 `auto` 模式下 Broker 仍然在等待确认，只是这个确 认由容器代你发送。用 `rabbitmqctl` 查看本章应用的两个业务消费者（运行结果）：

```
$ rabbitmqctl list_consumers -p book_ch47 queue_name ack_required prefetch_countqueue_name ack_required prefetch_count
minimall.order.timeout.queue true 10minimall.points.queue true 10
```

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

超时队列的消费者是 `auto` 模式，积分队列的消费者是 `manual` 模式，两者的 `ack_required` 都是 `true` ； `prefetch_count` 为 10 来自配置 `prefetch: 10` ，表示每个消费者最多同时持有 10 条未确认的消息（不配置 时 Spring AMQP 默认是 250）。

`auto` 模式下，监听方法抛出异常之后的走向由异常类型和一个开关共同决定：

监听方法执行完

正常返回 抛出异常

basicAck 异常类型

其他异常

AmqpRejectAndDontRequeueException default-requeue-rejected ImmediateRequeueAmqpException

或消息转换失败等致命错误

false true（Spring 的默认值）

reject，不重新入队 reject，重新入队

有死信交换机则进入死信

`default-requeue-rejected` 在 Spring Boot 中没有默认值，容器自己的默认值是 `true` 。也就是说，**什么都** **不配置时，一个总是抛异常的监听器会让同一条消息无限循环**。47.5 节的重试会在异常到达这张图之前先拦 截它：重试耗尽后抛出的异常以 `AmqpRejectAndDontRequeueException` 为 cause（容器会沿着 cause 链查找 它），于是消息走左边的分支进入死信。

### 47.4.4 手动确认的基本写法

`manual` 模式可以在全局配置，也可以只对某个监听器开启： `@RabbitListener(ackMode = "MANUAL")` 。监听 方法声明 `Channel` 参数，Spring 会传入投递这条消息的通道：

**Java**

```
@RabbitListener(queues = "minimall.points.queue", ackMode = "MANUAL")
public void onMessage(Message message, Channel channel) throws IOException {
    long tag = message.getMessageProperties().getDeliveryTag();    try {
```

`         handle(message);                          `` //  `_业务处理（必须幂等，_` 47.8  `_节）_ `         channel.basicAck(tag, false);             `` //  `_处理成功之后才确认_

 } `catch (Exception ex) {` `         channel.basicNack(tag, false `, ` false);     `` //  `_失败：不重新入队，交给死信队列_

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战 }

```
}
```

三条规则：**处理成功之后**才 ack；每一条消息**恰好**确认一次；任何异常路径都要有明确的结局（ack、nack 或 reject）。47.13 节的 `PointsListener` 在这个骨架上加入了重试与去重。

**常见错误** **manual 模式下抛出异常，以为容器会 nack** **错误写法**：监听器声明了 `ackMode = "MANUAL"` ，成功时调用 `basicAck` ，失败时直接把异常抛出去， “反正有重试和死信”。

**后果**：笔者用实验队列 `lab.manual-throw.queue` 复现：全局重试照常生效，监听方法共被调用了 3 次 （06.080、07.085、09.093，即第一次加重试 2 次），然后打印 `Retries exhausted` ，看起来消息已经 进了死信。可是查看队列：

```
name messages_ready messages_unacknowledged consumerslab.manual-throw.queue 0 1 1
```

消息一直处于 Unacked。原因是 manual 模式下容器**不会替你发送任何确认**，重试耗尽后抛出的 `AmqpRejectAndDontRequeueException` 也只在构造参数 `rejectManual` 为 `true` 时才会让容器拒绝消息， 而默认的恢复器创建的异常不满足这个条件（笔者反编译 Spring AMQP 3.2.12 的 `BlockingQueueConsumer` 确认了这一点）。直到应用重启、通道关闭，这条消息才回到 Ready。 **正确写法**：manual 模式下在监听器内部捕获所有异常，自己决定 ack 还是 nack（上面的骨架）；不想 自己处理时，就使用 `auto` 模式。

### 47.4.5 实测：忘记 ack 导致 Unacked 堆积

**调试训练** **消费者“卡住”了，队列里的消息越积越多** **现象（Symptom）**：给新写的消费者发了 30 条测试消息，日志显示它处理了 10 条，之后再也没有动 静；应用没有任何报错。

**错误信息（Error Message）**：没有任何异常。应用日志的最后几行（运行结果，节选）：

```
01:36:41.997  INFO [ntContainer#5-1] LabListeners : forget-ack processed body=msg-1, deliveryTag=101:36:41.997  INFO [ntContainer#5-1] LabListeners : forget-ack processed body=msg-2, deliveryTag=2...
```

**可能原因（Possible Causes）**：1. 消费者线程被阻塞（死锁、等待外部接口）；2. 消息没有被确认， 达到了 prefetch 上限；3. 消费者已经断开。

**排查过程（Investigation）**：1. 看队列的三个数字（读者环境用 `docker exec rabbitmq rabbitmqctl` `list_queues ...` ）：

```
$ rabbitmqctl list_queues -p book_ch47 name messages_ready messages_unacknowledged consumerslab.forget-ack.queue 20 10 1
$ rabbitmqctl list_consumers -p book_ch47 queue_name ack_required prefetch_countlab.forget-ack.queue true 10
```

消费者还在（ `consumers` 为 1），排除原因 3；10 条 Unacked、20 条 Ready，Unacked 的数量恰好 等于 prefetch——Broker 认为这个消费者手上已经有 10 条没处理完，不再给它推送新消息。2. 管理

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

HTTP API GET /api/queues/%2F/lab.forget-ack.queue 给出同样的结论（节选）： "messages": 30, "messages\_ready": 20, "messages\_unacknowledged": 10, "consumers": 1 。3. 如果 Unacked 远小于 prefetch 却不再消费，才需要怀疑线程阻塞，用 jstack（第 15 章）查看消费者线程的栈；这里 “Unacked = prefetch”已经指向了确认环节。4. 看代码：

**Java**

@RabbitListener(queues = LabRabbitConfig.FORGET\_ACK\_QUEUE, ackMode = "MANUAL") public void forgetAck(String body, @Header(AmqpHeaders.DELIVERY\_TAG) long deliveryTag) { log.info("forget-ack processed body={}, deliveryTag={}", body, deliveryTag); _// 缺少 channel.basicAck(deliveryTag, false);_

}

**根本原因（Root Cause）**：manual 模式下处理完没有调用 basicAck 。消息既没有丢，也不会再被处 理，一直占着 prefetch 的名额。停止应用之后再看，10 条 Unacked 全部回到了 Ready（ lab.forget- ack.queue 30 0 0 ），下次启动会被重新投递——如果消费者不幂等，前 10 条就会被处理第二次。 **修复（Fix）**：

**Java**

@RabbitListener(queues = LabRabbitConfig.FORGET\_ACK\_QUEUE, ackMode = "MANUAL") public void handle(String body, Channel channel,

 @Header(AmqpHeaders.DELIVERY\_TAG) long deliveryTag) throws IOException { process(body);

 channel.basicAck(deliveryTag, false); }

### 预防（Prevention）：没有特殊需要就使用 auto 模式；必须用 manual 时，用 47.13 节的 Mockito

### 测试覆盖“成功、失败、重复”每一个分支都发出了确认；为 messages\_unacknowledged 配置监控告警 （告警规则的写法见第 54 章）。

## 47.4.6 实测：异常 + 重新入队导致无限重投

### 调试训练 一条消息让日志刷屏，消费者原地打转

### 现象（Symptom）：一个消费者在处理某条消息时抛出异常。几秒钟内，日志文件涨到了十几 MB，

### 同样的异常栈刷个不停。这样的循环会一直占用消费者线程、网络带宽与 Broker 的处理能力，同一队列 中排在后面的消息也得不到处理。

### 错误信息（Error Message）：笔者用实验队列 lab.requeue.queue （经典队列）复现，容器工厂模拟 “什么都没配置”：auto 确认、没有重试、 defaultRequeueRejected 保持默认的 true 。只发送了 1 条消息，日志开头（运行结果，省略了异常栈）：

01:37:02.588 WARN \[ntContainer#1-1\] LabListeners : requeue-loop delivery #1, redelivered=false

01:37:02.590 WARN \[ntContainer#1-1\] ejectingErrorHandler : Execution of Rabbit message listener failed.

org.springframework.amqp.rabbit.support.ListenerExecutionFailedException: Listener method 'public void com.example.minimall.lab.LabListeners.requeueLoop(org.springframework.amqp .core.Message)' threw exception

Caused by: java.lang.IllegalStateException: 模拟消费失败 #1 01:37:02.594 WARN \[ntContainer#1-1\] LabListeners : requeue-loop delivery #2,

 redelivered=true

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战 `01:37:02.597  WARN [ntContainer#1-1] LabListeners : requeue-loop delivery #3,`

```
    redelivered=true
```

5.3 秒后查询监听器的计数器： `{"requeueDeliveries":3709}` 。从发送消息到结束实验（约 6 秒），日 志增加了 107,300 行，日志文件涨到了约 15 MB。

**可能原因（Possible Causes）**：1. 生产者重复发送了大量消息；2. 同一条消息被反复投递；3. 有多个 消费者实例在处理。

**排查过程（Investigation）**：1. 队列里 `messages` 只有 0 或 1，说明不是消息多，排除原因 1。2. 日志 中第 2 次之后的投递全部是 `redelivered=true` ：同一条消息被 Broker 一次又一次地重新投递，大约每 秒 700 次。3. 对照 47.4.3 节的流程图：普通异常 + `defaultRequeueRejected=true` → reject 并重新入 队 → 立即再次投递 → 再次失败。4. 把同样的监听器挂到 quorum 队列 `lab.requeue.quorum.queue` 上 对比：

```
01:37:43.805  WARN [ntContainer#2-1] LabListeners : quorum delivery #1,    redelivered=false, x-delivery-count=null
01:37:43.811  WARN [ntContainer#2-1] LabListeners : quorum delivery #2,    redelivered=true, x-delivery-count=1
...
01:37:43.940  WARN [ntContainer#2-1] LabListeners : quorum delivery #21,
    redelivered=true, x-delivery-count=20
```

quorum 队列在消息头 `x-delivery-count` 中记录重新投递的次数，第 21 次投递之后消息**从队列中消失** **了**（ `messages` 为 0），循环自己停了下来——这就是 47.3.3 节看到的 `delivery_limit=20` 。 **根本原因（Root Cause）**：失败的消息被无条件地重新入队。这样的消息叫**毒消息（Poison** **Message）**：无论处理多少次都会失败，却不断地回到队列。

**修复（Fix）**：

**YAML**

```
spring:
  rabbitmq:
    listener:      simple:
```

| `default-requeue-rejected:` | `false` | _#_  | _失败的消息不重新入队_ |  |
| --- | --- | --- | --- | --- |
| `retry:` |  |  |  |  |
| `enabled:` `true` |  | _#_  | _先在本地重试几次（_` 47.5  ` | _节）_ |

同时为队列配置死信交换机，让最终失败的消息进入死信队列（47.6 节）。 **预防（Prevention）**：永远不要让“失败后重新入队”成为没有上限的默认行为；在测试环境中故意制 造一次消费异常，观察消息的最终去向。

**警告** **RabbitMQ 4 的 quorum 队列：投递 20 次后，消息可能被静默丢弃** 上面的 quorum 对照实验里，第 21 次投递后消息没有进入任何地方——这个实验队列没有死信交换 机，超过投递上限的消息就被丢弃了，而且没有任何错误日志。投递上限保护了 Broker 和消费者，却也 可能让一条重要的消息无声无息地消失。所以 quorum 业务队列**一定要配置死信交换机**，此时超限的消 息会以原因 `delivery_limit` 进入死信队列。笔者另建了一个带死信交换机的 quorum 队列，用管理 API 的 get（ `ackmode` 为 `reject_requeue_true` ，取出后拒绝并重新入队）反复取同一条消息：第 21 次

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

取到时 `x-delivery-count` 为 20，第 22 次队列已空，死信队列中这条消息的 `x-death` 原因正是 `"reason":"delivery_limit"` 。上限本身可以用队列参数 `x-delivery-limit` 或 policy 调整。

### 47.5 重试：本地重试与重新入队 MUST KNOW

### 47.5.1 两种“再试一次”

消费失败的原因大致分两类：一类是**暂时性的**，例如数据库锁等待超时、下游接口短暂超时、网络抖动，过一 会儿再试大概率就成功了；另一类是**永久性的**，例如消息字段缺失、违反数据库约束、业务规则不允许，再试 多少次结果都一样。对前一类，“再试一次”很有价值，但怎么试大有讲究：

| **对比项** | **重新入队（requeue）** | **本地重试（Spring Retry 拦截器）** |
| --- | --- | --- |
| 消息在哪里 | 回到 Broker，再次投递 | 一直在消费者手里（Unacked） |
| 间隔 | 几乎没有，立即重投 | 可配置，支持指数退避 |
| 次数 | 经典队列无上限；quorum 默认 20 次 | 可配置，默认共尝试 3 次 |
| 代价 | 网络与 Broker 压力，日志刷屏 | 占用消费者线程，等待期间不处理别的消息 |
| 耗尽之后 | 没有“耗尽”这个概念 | 交给 `MessageRecoverer` 决定去向 |

所以生产环境的标准组合是：**本地重试几次应对暂时性错误 → 仍然失败就拒绝且不重新入队 → 死信队列**。

47.4.6 节那种无条件的重新入队，只是“重试”的一种错误实现。

### 47.5.2 配置本地重试

`src/main/resources/application.yml`**（节选；**` stateless  `**取默认值，工程中没有写出）** **YAML** `spring:`

```
  rabbitmq:
    listener:
      simple:
        acknowledge-mode: auto
```

| `default-requeue-rejected:` | `false` |
| --- | --- |
| `retry:` |  |
| `enabled:` `true` _#_  | _默认_`  false ` |
| `max-attempts:` `3` _#_  | _总共尝试_`  3  `_次（含第一次），默认_`  3 ` |
| `initial-interval:` `1s` _#_  | _第_`  1  `_次与第_`  2  `_次之间的间隔，默认_`  1000ms ` |
| `multiplier:` `2` _#_  | _每次间隔乘以_`  2 `_，默认_`  1 `_（固定间隔）_ |
| `max-interval:` `10s` _#_  | _间隔的上限，默认_`  10000ms ` |
| `stateless:` `true` _#_  | _无状态重试，默认_`  true ` |

按这份配置，一条总是失败的消息会在第 0 秒、第 1 秒、第 3 秒被尝试三次（间隔 1 秒、2 秒），然后进入 恢复阶段。各项默认值来自 Spring Boot 3.5.16 的配置元数据，可以在 IDE 中按住 Ctrl 点击属性名查看。 `stateless` 决定重试状态保存在哪里。无状态重试在**同一次投递**中、在消费者线程里直接循环调用监听方 法，消息不离开消费者，这是 Spring Boot 的默认值，也是绝大多数场景的正确选择。有状态重试 （ `stateless: false` ）每次失败都把消息退回 Broker 再投递，靠 `messageId` 识别“这是第几次”，只在监 听方法运行在外部事务中、必须回滚之后才能重试时使用，消息必须带 `messageId` 。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

**版本说明** **Spring Boot 4 中 max-attempts 改名为 max-retries** 附录 D 在真实 RabbitMQ 4.1.8 上对比了两个版本（监听器总是抛异常，统计调用次数）：

| **配置** | **Boot 3.5.16** | **Boot 4.1.2** |
| --- | --- | --- |
| 只写 `retry.enabled: true` | 3 次 | 4 次 |
| `max-attempts: 3` | 3 次 | 4 次（属性已失效，按默认值执行） |
| `max-retries: 2` | 不存在的属性 | 3 次 |

Boot 4 把这一项改成了 `max-retries` ，含义是“第一次之后**再**重试几次”，默认值为 3，所以与 3.5 的 `max-attempts: 3` 等价的写法是 `max-retries: 2` 。旧的 `max-attempts` 在 4.x 中不会报错，只是悄悄失 效； `spring-boot-properties-migrator` 会把它映射成 `max-retries` ，但数值原样照搬，结果同样是 4 次。按照 4.x 的配置元数据， `spring.rabbitmq.template.retry.max-attempts` 也做了同样的改名（这一 项附录 D 没有运行验证）。升级时要逐项核对重试次数，不要只看应用能否启动。

### 47.5.3 重试耗尽之后：MessageRecoverer

重试次数用完，消息交给 `MessageRecoverer` （消息恢复器）。开启重试而没有自定义恢复器时，Spring Boot 使用 `RejectAndDontRequeueRecoverer` ：它打印一条 `Retries exhausted` 警告，然后抛出一个以 `AmqpRejectAndDontRequeueException` 为 cause 的 `ListenerExecutionFailedException` （47.5.4 节日志的末 尾），容器在 cause 链中找到它，据此拒绝消息且不重新入队——有死信交换机就进入死信队列。Spring AMQP 还提供另外两种：

| **恢复器** | **行为** | **适用** |
| --- | --- | --- |
| `RejectAndDontRequeueRecoverer` | 拒绝、不重新入队 → 死信 | 默认选择，配合死信交换机 |
| `RepublishMessageRecoverer` | 把消息重新发布到指定的交换机，并在消息头中附上异常信息与栈 | 希望死信消息自带“病因” |
| `ImmediateRequeueMessageRecoverer` | 立即重新入队 | 极少使用，容易回到无限循环 |

替换默认恢复器只需要声明一个 `MessageRecoverer` Bean，Spring Boot 会把它装配到监听容器的重试拦截 器中（下面的代码在练习工程中编译通过）：

**Java**

```
@Bean
public MessageRecoverer messageRecoverer(RabbitTemplate rabbitTemplate) {
```

 ` //  `_失败消息连同异常栈（消息头_`  x-exception-stacktrace  `_等）发到死信交换机_ `return` `new` `RepublishMessageRecoverer(rabbitTemplate, "minimall.dlx"`,

```
            "order.timeout.failed");}
```

`RepublishMessageRecoverer` 发布成功后，容器会确认原消息，所以原队列上的死信参数不再起作用，失败消 息的去向完全由恢复器决定。两种方式选一种即可，本章的配套工程使用默认的

`RejectAndDontRequeueRecoverer` + 死信交换机。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

## 47.5.4 实测：锁等待超时 → 尝试 3 次 → 死信队列

用一个真实的暂时性错误来观察重试。订单超时消费者 OrderTimeoutListener （auto 模式，使用上面的全局 重试配置）会执行条件更新取消订单。实验时把支付超时缩短为 10 秒、把锁等待超时缩短为 2 秒（ lab profile 中的 connection-init-sql: SET SESSION innodb\_lock\_wait\_timeout = 2 ），然后在下单后用另一个 MySQL 会话锁住这一行订单 30 秒：

**SQL**

_-- 会话 B（01:42:46 开始，01:43:17 提交）_ START TRANSACTION;

SELECT id, status FROM orders WHERE id = 26 FOR UPDATE; DO SLEEP(30);

COMMIT;

### 10 秒后超时消息到达，消费者的 UPDATE 被行锁挡住（第 23 章）。打开 RetryTemplate 的 DEBUG 日志 后，应用日志如下（运行结果；异常栈只保留了 Caused by 行， RetryTemplate 日志末尾很长的方法名与 Retries exhausted 后面的消息详情用 ... 省略）：

01:42:47.053 INFO \[ scheduling-1\] OutboxRelay : outbox event sent, id=8, eventId=998f1e93-ed5e-4fd3-85af-d29ab6e9e547, routingKey=order.created

01:42:57.061 DEBUG \[ntContainer#6-1\] RetryTemplate : Retry: count=0; for: '...invokeListener' 01:43:00.726 DEBUG \[ntContainer#6-1\] RetryTemplate : Checking for rethrow: count=1; ... 01:43:00.727 DEBUG \[ntContainer#6-1\] RetryTemplate : Retry: count=1; for: '...invokeListener' 01:43:04.791 DEBUG \[ntContainer#6-1\] RetryTemplate : Checking for rethrow: count=2; ... 01:43:04.792 DEBUG \[ntContainer#6-1\] RetryTemplate : Retry: count=2; for: '...invokeListener' 01:43:06.840 DEBUG \[ntContainer#6-1\] RetryTemplate : Checking for rethrow: count=3; ... 01:43:06.841 DEBUG \[ntContainer#6-1\] RetryTemplate : Retry failed last attempt: count=3; ... 01:43:06.859 WARN \[ntContainer#6-1\] DontRequeueRecoverer : Retries exhausted for message ... Caused by: org.springframework.dao.CannotAcquireLockException:

\### Error updating database. Cause: com.mysql.cj.jdbc.exceptions.MySQLTransactionRollbackException: Lock wait timeout

 exceeded; try restarting transaction 01:43:06.870 WARN \[ntContainer#6-1\] ejectingErrorHandler : Execution of Rabbit message listener failed.

org.springframework.amqp.rabbit.support.ListenerExecutionFailedException: Retry Policy Exhausted

Caused by: org.springframework.amqp.AmqpRejectAndDontRequeueException

### 读这段日志：

- 消息 47.053 发出，57.061 到达，正好 10 秒（延迟消息，47.7 节）。
- 三次尝试分别开始于 57.061、00.727、04.792。每次都先被行锁挡住，直到锁等待超时（设置为 2 秒， 从日志推算实际每次等了 2～3 秒）；前两次失败后分别退避 1 秒、2 秒（ Checking for rethrow 打印于 退避之后）；第三次失败后不再退避， Retries exhausted 。
- 根因是 CannotAcquireLockException ：Spring 把 MySQL 的锁等待超时（错误码 1205）翻译成了这个异

### 常，它属于 TransientDataAccessException ——典型的暂时性错误。

- 最后一行 AmqpRejectAndDontRequeueException 由 RejectAndDontRequeueRecoverer 抛出，消息被拒绝且 不重新入队。

### 查看队列（运行结果）：

$ rabbitmqctl list\_queues -p book\_ch47 name messages\_ready messages\_unacknowledged consumers minimall.order.delay.queue 0 0 0

| Java 后端开发完整自学教材 · 第三卷（下） |  |  | 第 47 章 RabbitMQ 实战 |
| --- | --- | --- | --- |
| `minimall.order.timeout.queue` | `0` | `0` `1` |  |
| `minimall.order.timeout.dlq` `1` | `0` | `0` |  |
| 消息进入了死信队列，订单仍然是  |  | `PENDING_PAYMENT` | 。它在死信队列里留下了什么、之后怎样处理，是 47.6 |

节的内容。

### 47.5.5 只重试值得重试的错误

上面的配置有一个问题：它对**所有**异常一视同仁。消息里缺了 `userId` ，插入积分流水时违反 `NOT NULL` 约 束，再试两次也不会成功，白白占用消费者线程 3 秒。Spring Boot 的配置项不支持按异常类型区分，需要 通过 `RabbitRetryTemplateCustomizer` 修改监听器重试使用的 `RetryTemplate` ：

**Java**

```
@Bean
public RabbitRetryTemplateCustomizer listenerRetryCustomizer() {
    return (target, retryTemplate) -> {
        if (target == RabbitRetryTemplateCustomizer.Target.LISTENER) {
```

 ` //  `_只重试暂时性数据库错误；第三个参数_`  true `_：沿着异常的_`  cause  `_链查找_ `             retryTemplate.setRetryPolicy(new ` `SimpleRetryPolicy`(`3`,

```
                    Map.of(TransientDataAccessException.class, true), true));        }
    };}
```

第三个参数 `traverseCauses` 必须是 `true` ：监听方法抛出的异常会被容器包装成 `ListenerExecutionFailedException` ，只有沿着 cause 链往下找，才能看到真正的

`CannotAcquireLockException` 。笔者用单元测试验证了这个定制器：包装后的 `CannotAcquireLockException` 被尝试 3 次，包装后的 `DataIntegrityViolationException` 只尝试 1 次。

**常见错误** **重试次数和间隔配得太大** **错误写法**：“多重试几次总没坏处”，于是 `max-attempts: 10` 、 `max-interval: 60s` 。 **后果**：无状态重试在消费者线程里同步等待。一条毒消息要占用这个线程好几分钟，而它身后 prefetch 范围内的消息全部陪着等；消费者线程只有一两个时，整个队列看上去就像停止了消费。 **正确写法**：本地重试只用来吸收**秒级**的抖动，3 次左右、总时长控制在几秒之内；需要等几分钟才可能 恢复的故障（下游系统维护、限流），让消息进入死信队列或者“延迟重试队列”（练习 47-15），由 时间而不是线程来等待。

### 47.6 死信队列 DLQ MUST KNOW

### 47.6.1 什么是死信

**死信（Dead Letter）**是 Broker 不再按正常流程处理的消息。给队列配置了**死信交换机（Dead Letter** **Exchange，DLX）**后，Broker 不会丢弃这些消息，而是把它们重新发布到死信交换机，再由死信交换机路 由到**死信队列（Dead Letter Queue，DLQ）**。消息成为死信有四种原因，它们会写在消息头 `x-death` 的 `reason` 字段中：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

| **reason** | **什么时候发生** | **本章的实测** |
| --- | --- | --- |
| rejected | 被 basicNack / basicReject 拒绝且 requeue=false | 积分毒消息、重试耗尽（47.5.4） |
| expired | 消息 TTL 到期 | 延迟队列中的订单事件（47.7） |
| maxlen | 队列超过长度上限，溢出策略为默认的 drop-head （或经典队列的reject-publish-dlx ） | — |
| delivery\_limit | quorum 队列中的消息投递次数超过上限 | 47.4.6 节的对照实验 |

### maxlen 对应默认的溢出策略 drop-head ：队列满了，被挤出队头的旧消息成为死信。47.2 节的 reject-

### publish 策略则直接拒绝新消息，生产者收到 nack，消息根本没有进入队列。经典队列还有一种 reject- publish-dlx ：同样拒绝新消息，但会把被拒绝的这条新消息转发到死信交换机，原因同样记为 maxlen （笔 者在经典队列上实测）。

## 47.6.2 配置死信交换机

### 死信交换机就是一个普通的交换机，本章用一个 direct 交换机 minimall.dlx 承接所有业务队列的死信，再 用不同的 routing key 分到各自的死信队列：

**src/main/java/com/example/minimall/config/RabbitMqConfig.java（节选）** **Java**

Queue pointsQueue = QueueBuilder.durable(POINTS\_QUEUE) .quorum()

 .deadLetterExchange(DEAD\_LETTER\_EXCHANGE) _// x-dead-letter-exchange_ .deadLetterRoutingKey(POINTS\_FAILED\_KEY) _// x-dead-letter-routing-key_

 .build(); Queue pointsDlq = QueueBuilder.durable(POINTS\_DLQ).quorum().build();

_// ..._ BindingBuilder.bind(pointsDlq).to(deadLetterExchange).with(POINTS\_FAILED\_KEY);

- x-dead-letter-exchange ：死信发到哪个交换机。
- x-dead-letter-routing-key ：可选。不设置时死信保留原来的 routing key；设置后统一改写，于是一个

### 死信交换机就能区分来自不同业务队列的死信。

- 死信队列本身没有消费者（也可以有一个只负责告警的消费者），消息在这里等待人处理。

### 整个处理流程：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

业务队列 minimall.points.queue

rejected / expired maxlen / delivery\_limit

死信交换机 minimall.dlx

points.failed

死信队列 minimall.points.dlq

重放

告警 队列深度大于 0

排查 x-death 与日志

确认无用

修复

记录后删除

代码、数据或配置

除了在声明队列时写参数，RabbitMQ 官方更推荐用 **policy** 设置死信交换机与 TTL，因为 policy 可以随时

修改、对已存在的队列立即生效，不需要删除重建：

**Shell**

```
rabbitmqctl set_policy points-dlx "^minimall\.points\.queue$" \
  '{"dead-letter-exchange":"minimall.dlx","dead-letter-routing-key":"points.failed"}' \  --apply-to queues
```

死信交换机在队列参数和 policy 中都设置时，以队列参数为准。本章的配套工程为了让拓扑完全由代码声 明，选择了队列参数，代价就是 47.6.5 节的那个坑。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

## 47.6.3 读懂 x-death

### 47.5.4 节那条进入死信队列的超时消息，用管理 API 的 get 查看（ ackmode 为 ack\_requeue\_true ，只看不 取走；读者环境的地址是 POST

### http://localhost:15672/api/queues/%2F/minimall.order.timeout.dlq/get ，请求体 {"count":1,"ackmode":"ack\_requeue\_true","encoding":"auto"} ）。运行结果（只保留了与死信有关的字 段， x-death 的每一项合并成一行，消息体中间用 ... 省略）：

**JSON**

{ "routing\_key": "order.timeout.failed",

 "properties": { "message\_id": "998f1e93-ed5e-4fd3-85af-d29ab6e9e547",

 "delivery\_mode": 2, "headers": {

 "x-death": \[ {"count": 1, "exchange": "minimall.events", "queue": "minimall.order.timeout.queue", "reason": "rejected", "routing-keys": \["order.timeout"\], "time": 1793583786},

 {"count": 1, "exchange": "minimall.events", "queue": "minimall.order.delay.queue", "reason": "expired", "routing-keys": \["order.created"\], "time": 1793583777}

 \], "x-first-death-reason": "expired",

 "x-first-death-queue": "minimall.order.delay.queue", "x-last-death-reason": "rejected",

 "x-last-death-queue": "minimall.order.timeout.queue" }

 }, "payload": "{\\"eventId\\":\\"998f1e93-...\\",\\"orderId\\":26,...}"

}

x-death 是一份“病历”，最近的一次死亡排在最前面：这条消息**第一次**死于延迟队列（ expired ，TTL 到 期，这正是延迟取消的设计），被转发到超时队列；**第二次**死于超时队列（ rejected ，重试耗尽后被拒 绝），被转发到死信队列。两个 time 是 Unix 时间戳，分别对应 01:42:57 与 01:43:06，与 47.5.4 节的日志 吻合。排查时先看 x-first-death-\* 与 x-last-death-\* 这几个汇总字段，再按 message\_id 到应用日志里 搜索。

## 47.6.4 处理死信：告警、排查、修复、重放

1. **告警**。死信队列的消息数大于 0 就应该有人知道。最简单的是定时检查管理 API 中 DLQ 的 messages ， 正式环境用 RabbitMQ 的 Prometheus 指标配合告警规则（第 54 章）。
2. **排查**。按 x-death 判断死因，按 message\_id 在日志中找到当时的异常。上例的死因是“订单行被一个长 事务锁住”（会话 B），属于暂时性问题，现在已经恢复。
3. **修复**。暂时性问题已经消失就直接下一步；如果是代码缺陷，先发布修复；如果是数据问题，先修正数 据。
4. **重放**。把消息重新投递回业务队列。开发与测试环境可以直接用管理 API：先取出消息（ ackmode 改为 ack\_requeue\_false ，并保存好返回的内容），再按原来的 message\_id 和消息体发布到业务交换机：

**Shell**

curl -s -u minimall:minimall123 -H 'content-type: application/json' \\ -d '{"properties":{"message\_id":"998f1e93-ed5e-4fd3-85af-d29ab6e9e547",

 "content\_type":"application/json","delivery\_mode":2},

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

 "routing\_key":"order.timeout","payload":"\<取出的消息体\>","payload\_encoding":"string"}' \\ http://localhost:15672/api/exchanges/%2F/minimall.events/publish

### 笔者在会话 B 提交之后重放，返回 {"routed":true} ，两秒内消费者就处理了它（运行结果）：

01:43:51.587 INFO \[ntContainer#6-1\] OrderTimeoutListener : order cancelled by timeout, orderNo=20261102014246359848927, messageId=998f1e93-ed5e-4fd3-85af-d29ab6e9e547

### 数据库中订单 26 变为 CANCELLED ，商品 6 的库存从 59 回到 60。重放之所以安全，是因为消费者是幂等的

### （47.8 节）：即使这条消息曾经被部分处理过，再处理一次也不会出错。

### 最佳实践 把死信当成需要关闭的工单

1. 每个业务队列都有自己的 DLQ，死信 routing key 能看出来源（ points.failed 、 order.timeout.failed ）。
2. DLQ 的深度必须监控告警；不监控的死信队列等于另一个“静默丢弃”。
3. 毒消息（数据本身有问题）不要原样重放，先修数据或修代码；重放前确认消费者幂等。
4. 生产环境批量重放用官方的 Shovel 插件（管理界面的 “Move messages” 功能就基于它，需要启 用 rabbitmq\_shovel 与 rabbitmq\_shovel\_management ）或者自己编写带发布确认的重放工具，并记 录谁、在什么时候、重放了哪些消息。用管理 API 逐条手工取出再发布，适合开发环境和少量消 息。

## 47.6.5 调试训练：升级之后启动报 PRECONDITION\_FAILED

### 调试训练 PRECONDITION\_FAILED - inequivalent arg 'x-dead-letter-exchange'

### 现象（Symptom）：读者在同一个 RabbitMQ 上先运行过第 46 章的工程，再启动本章的工程。应用

### 最终启动成功了，但用了 21 秒（平时约 7 秒），日志里有一串 ERROR；之后支付成功的订单迟迟没有 加积分。

### 错误信息（Error Message）（运行结果；同样的 ERROR 在 34.592、36.614、40.642、45.658 又出 现了 4 次）：

01:55:33.551 ERROR \[ 127.0.0.1:5672\] ingConnectionFactory : Shutdown Signal: channel error; protocol method: #method\<channel.close\>(reply-code=406, reply-text=

 PRECONDITION\_FAILED - inequivalent arg 'x-dead-letter-exchange' for queue 'minimall.points.queue' in vhost 'book\_ch47': received the value 'minimall.dlx' of type 'longstr' but current is none, class-id=50, method-id=10)

01:55:45.660 INFO \[ main\] ageListenerContainer : Broker not available; cannot force queue declarations during start: java.io.IOException

01:55:45.791 INFO \[ main\] MiniMallApplication : Started MiniMallApplication in 21.202 seconds

### 可能原因（Possible Causes）：1. 账号没有声明队列的权限；2. 同名队列已经以不同的参数存在；3. Broker 不可用。

### 排查过程（Investigation）：1. reply-code 406 与 inequivalent arg 已经指明了原因 2：应用要声

### 明带死信参数的 minimall.points.queue ，Broker 中同名队列的这个参数是 none 。第 46 章的积分队 列是一个没有任何参数的经典队列。2. “Broker not available” 是误导性的措辞：连接是好的，是声 明被拒绝了；声明一共尝试了 5 次，间隔依次约为 1、2、4、5 秒，之后放弃并继续启动，启动因此慢

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

了十几秒。能继续启动，是因为两个业务监听器要监听的队列此时都已存在；如果某个监听器的队列还 不存在，监听容器会自己再声明一次，同样被拒绝，并以 FatalListenerStartupException: Mismatched queues 让应用直接启动失败（笔者用 lab profile 复现过：实验队列排在积分队列之后，一个也没有建 出来）。3. 更严重的是后果。查看绑定（运行结果，省略了每个队列在默认交换机上的那一条绑定）：

$ rabbitmqctl list\_bindings -p book\_ch47 source\_name destination\_name routing\_key minimall.events minimall.notification.queue order.created

minimall.events minimall.points.queue order.created

本章的绑定**一条也没有**创建出来， order.paid → minimall.points.queue 自然也不存在。原因在 RabbitAdmin 的声明顺序：一轮声明先声明全部交换机，再声明全部队列，最后才声明绑定；积分队列 的声明失败，这一轮就此中止——排在它前面的延迟队列、超时队列虽然已经建好，它们的绑定也没有 机会创建。剩下的只有第 46 章留下的两条 order.created 绑定。下单并支付一笔订单，日志出现了两 个问题：

01:56:05.195 ERROR \[ points-1\] PointsListener : order.paid rejected to DLQ, messageId=350a2024-0762-4d04-b207-e739a6d5b4f3, error=java.lang.NullPointerException: Cannot invoke "java.math.BigDecimal.setScale(int, java.math.RoundingMode)" because ... 01:56:06.175 ERROR \[nectionFactory1\] RabbitMqConfig : message returned, replyCode=312, replyText=NO\_ROUTE, exchange=minimall.events, routingKey=order.paid

01:56:06.181 WARN \[ scheduling-1\] OutboxRelay : outbox event not sent, attempts=1, nextAttemptAt=2026-11-02T01:56:08, id=13, error=returned: 312 NO\_ROUTE

第一行：旧绑定把**订单创建**事件送进了积分队列，积分消费者把它当成支付事件解析， paidAmount 为 null ，于是 nack——日志写着 “rejected to DLQ”，可这个旧队列没有死信参数，消息被直接丢弃 了。后两行：支付事件无法路由，被退回；幸好投递任务把“退回”当作失败，按 2、4、8 秒的间隔重 试，事件仍然安全地躺在本地消息表里。

还有一个日志里看不出来的后果：这笔订单的 order.created 被第 46 章的两个旧队列接收了，Broker 照常 ack，投递任务把它标记为 SENT ，可它并没有进入延迟队列（ minimall.order.delay.queue 的消 息数为 0）。如果这笔订单没有支付，它永远不会被自动取消。发布确认与退回只能证明“有队列收下 了”，证明不了“收下它的是对的队列”。

**根本原因（Root Cause）**：队列的参数（类型、死信、TTL、长度上限）在第一次声明时就固定了，不 能通过“用新参数再声明一次”来修改；声明失败又让这一轮的绑定一条也没有创建。 **修复（Fix）**：确认旧队列中的消息可以丢弃（或先把它们消费、转移掉），停止应用，删除旧队列，再 启动：

$ rabbitmqctl delete\_queue --vhost book\_ch47 minimall.points.queue Deleting queue 'minimall.points.queue' on vhost 'book\_ch47' ...

Queue was successfully deleted with 0 ready messages

### 重新启动只用了 6.5 秒，本章的绑定全部创建出来，之前被退回的支付事件在第 5 次尝试时发送成功，

### 积分到账（运行结果）：

01:56:38.908 INFO \[ main\] MiniMallApplication : Started MiniMallApplication in 6.482 seconds

01:56:39.021 INFO \[ scheduling-1\] OutboxRelay : outbox event sent, id=13, eventId=34913f12-4676-4f95-963c-9145959cb435, routingKey=order.paid

01:56:39.136 INFO \[ points-1\] PointsService : points added, userId=1, orderNo=20261102015604804437322, points=119

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

删除队列会连同它的绑定一起删除，所以积分队列上旧的 `order.created` 绑定也消失了。另一种做法是 给新队列换一个名字（例如加上版本号 `minimall.points.v2.queue` ），新旧并存一段时间，等旧队列消 费完再删除。善后还有两件事：第 46 章的通知队列 `minimall.notification.queue` 和它的绑定还在， 它没有消费者，订单事件会在里面越积越多，本章不使用它，确认无用后同样删除（要保留通知功能， 见练习 47-9）；事故期间下单、仍未支付的订单没有进入延迟队列，要为它们补发超时事件（做法见练 习 47-13 解答的第 ④ 步）。

**预防（Prevention）**：把“修改队列参数”列为需要迁移步骤的发布变更；可以随时调整的参数（死 信、TTL、长度上限）优先用 policy 设置；启动日志中出现 `PRECONDITION_FAILED` 一律视为发布失败， 不要因为“应用启动成功了”就放行。

### 47.7 延迟消息：订单 30 分钟未支付自动取消 MUST KNOW

### 47.7.1 需求与可选方案

第 27 章的接口契约规定：待支付的订单 30 分钟后自动取消，并归还库存。“30 分钟后做某件事”有好几种 实现：

| **方案** | **做法** | **优点** | **缺点** |
| --- | --- | --- | --- |
| 定时扫描（第57 章） | 每分钟查一次超时的待支付订单 | 最简单，不依赖 MQ | 有扫描间隔的误差；订单多时数据库压力大 |
| Redis ZSet（第44 章） | score 为到期时间，轮询取出到期的成员 | 精度高 | 并发消费、失败重试、持久化都要自己处理 |
| TTL + 死信（本节） | 消息在没有消费者的队列中“过期”，被转发给真正的消费者 | 不需要插件，消息持久化，失败可重试、可进死信 | 一个队列只适合一种固定的延迟时长 |
| 延迟消息插件 | 交换机把消息暂存，到时间再路由 | 每条消息可以有不同的延迟 | 社区插件，有容量与高可用的限制（47.7.5） |

MiniMall 所有订单的超时时间都是 30 分钟，固定时长正是 TTL + 死信最擅长的场景。

### 47.7.2 TTL + 死信：一个没有消费者的“等待室”

**TTL（Time To Live）**是消息的存活时间。RabbitMQ 有两种设置方式：队列参数 `x-message-ttl` ，对进入 这个队列的所有消息生效；消息属性 `expiration` ，只对这一条消息生效。消息过期后，如果队列配置了死信 交换机，它会以原因 `expired` 被转发出去。把这两件事组合起来，就得到一个延迟队列：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

### 下单事务提交

写入订单与 order.created 事件（本地消息表，47.10 节）

OutboxRelay 发送到 minimall.events，routing key 为 order.created

### minimall.order.delay.queue

队列 TTL 30 分钟，没有任何消费者，消息在这里等待

TTL 到期，消息成为死信（reason = expired）

### 死信转发

x-dead-letter-exchange 为 minimall.events，routing key 改写为 order.timeout

### minimall.order.timeout.queue

OrderTimeoutListener 消费，共尝试 3 次仍失败则进入 minimall.order.timeout.dlq

### OrderService.cancelIfTimedOut

UPDATE ... WHERE status = 'PENDING\_PAYMENT' AND created\_at \<= 截止时间

### 拓扑的声明（ orderProperties.paymentTimeout() 默认 30 分钟）：

**src/main/java/com/example/minimall/config/RabbitMqConfig.java（节选）** **Java**

Queue delayQueue = QueueBuilder.durable(ORDER\_DELAY\_QUEUE) .quorum()

 .ttl(Math.toIntExact(orderProperties.paymentTimeout().toMillis())) .deadLetterExchange(EVENTS\_EXCHANGE) _// 过期后回到业务交换机_

 .deadLetterRoutingKey(ORDER\_TIMEOUT\_KEY) _// 并把 routing key 改成 order.timeout_ .build();

Queue timeoutQueue = QueueBuilder.durable(ORDER\_TIMEOUT\_QUEUE) .quorum()

 .deadLetterExchange(DEAD\_LETTER\_EXCHANGE) .deadLetterRoutingKey(ORDER\_TIMEOUT\_FAILED\_KEY)

 .build(); _// 绑定：delayQueue ← order.created；timeoutQueue ← order.timeout；timeoutDlq ← order.timeout.failed_

### 延迟队列的死信交换机就是业务交换机本身，只是换了一个 routing key：同一个 minimall.events 先把 order.created 送进等待室，30 分钟后又把 order.timeout 送到超时队列。消费者只做一件事：

**src/main/java/com/example/minimall/mq/OrderTimeoutListener.java（节选）** **Java**

@RabbitListener(queues = RabbitMqConfig.ORDER\_TIMEOUT\_QUEUE) public void onOrderTimeout(OrderCreatedEvent event,

 @Header(name = AmqpHeaders.MESSAGE\_ID, required = false) String messageId) {

 if (orderService.cancelIfTimedOut(event.orderId())) { log.info("order cancelled by timeout, orderNo={}, messageId={}",

 event.orderNo(), messageId); } else {

 log.info("timeout ignored (paid, cancelled or not due), orderNo={}, messageId={}", event.orderNo(), messageId);

 } }

### 真正的判断在数据库里，用条件更新完成（第 23、39 章）：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

**src/main/java/com/example/minimall/service/OrderService.java（节选）** **Java**

@Transactional public boolean cancelIfTimedOut(Long orderId) {

 LocalDateTime now = Times.nowSeconds(clock); LocalDateTime deadline = now.minus(orderProperties.paymentTimeout());

 if (orderMapper.cancelIfTimedOut(orderId, deadline, now) == 0) { return false; _// 已支付、已取消或尚未到期_

 } for (OrderItem item : orderItemMapper.findByOrderId(orderId)) {

 productMapper.increaseStock(item.getProductId(), item.getQuantity()); }

 return true; }

**SQL**

UPDATE orders SET status = 'CANCELLED', cancelled\_at = #{now}, updated\_at = #{now} WHERE id = #{id} AND status = 'PENDING\_PAYMENT' AND created\_at \<= #{deadline}

### status = 'PENDING\_PAYMENT' 让已支付、已取消、重复投递的情况都影响 0 行； created\_at \<= deadline 让

### “提前到达”的消息也影响 0 行。只有条件更新成功的那一次才归还库存，所以库存不会被归还两次。

## 47.7.3 实测：10 秒后自动取消

### 30 分钟等不起， lab profile 把 minimall.order.payment-timeout 改成 10 秒（延迟队列的 x-message-ttl 随之变为 10000，47.3.3 节的输出），生产配置保持 30 分钟。下单（运行结果）：

01:41:29 POST /api/orders

| {"id":24,"orderNo":"20261102014130303501539","userId":3,"totalAmount":5898.00, |  |  |  |
| --- | --- | --- | --- |
|  "status":"PENDING\_PAYMENT","createdAt":"2026-11-02T01:41:30","paidAt":null,"cancelledAt":null} |  |  |  |
| 每隔几秒查看三个订单队列（ |  | messages\_ready | 、 messages\_unacknowledged 、 consumers 三列）： |
| -- 01:41:33 |  |  |  |
| minimall.order.delay.queue 1 | 0 | 0 |  |
| minimall.order.timeout.queue-- 01:41:39 | 0 | 0 | 1 |
| minimall.order.delay.queue 1 | 0 | 0 |  |
| minimall.order.timeout.queue-- 01:41:44 | 0 | 0 | 1 |
| minimall.order.delay.queue 0 | 0 | 0 |  |
| minimall.order.timeout.queue | 0 | 0 | 1 |

### 消息在没有消费者的延迟队列里待了 10 秒，然后消失。应用日志（运行结果）：

01:41:30.413 INFO \[io-18047-exec-1\] OrderService : order created, orderNo=20261102014130303501539, total=5898.00, eventId=125af811-...

01:41:31.134 INFO \[ scheduling-1\] OutboxRelay : outbox event sent, id=5, eventId=125af811-5b70-4e91-9208-2e2e53bbc8b6, routingKey=order.created

01:41:41.177 INFO \[ntContainer#6-1\] OrderTimeoutListener : order cancelled by timeout, orderNo=20261102014130303501539, messageId=125af811-5b70-4e91-9208-2e2e53bbc8b6

### 发送在 31.134，取消在 41.177，相差 10.04 秒。数据库中订单变为 CANCELLED （ cancelled\_at 为

### 01:41:41），两件商品的库存回到了 200 和 60。 messageId 就是本地消息表中的 event\_id ，从下单到取消 可以用它一路追踪。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

再下一单并在 10 秒内支付，然后重复回调一次（支付平台常见的行为）：

01:42:12.041 INFO \[io-18047-exec-2\] OrderService : order created, orderNo=20261102014212034859869, total=1798.00, eventId=54e59588-...

01:42:15.617 INFO \[io-18047-exec-4\] PaymentService : order paid, orderNo=20261102014212034859869, eventId=0e506051-...

01:42:15.774 WARN \[io-18047-exec-6\] PaymentService : payment callback ignored, orderNo=20261102014212034859869, currentStatus=PAID

01:42:22.660 INFO \[ntContainer#6-1\] OrderTimeoutListener : timeout ignored (paid, cancelled or not due), orderNo=20261102014212034859869, messageId=54e59588-...

重复回调被条件更新挡住（第 27 章的契约：仍然返回 204）；10 秒后超时消息照常到达，条件更新影响 0 行，订单保持 PAID ，库存不变。

**常见错误** **DATETIME 的小数秒被四舍五入，“到期”的订单取消不了** **错误写法**： order.setCreatedAt(LocalDateTime.now(clock)) ，把带纳秒的时间直接写进 DATETIME 列。 **后果**：笔者第一次实验时，下单接口返回的 createdAt 是 2026-11-02T01:33:27.8430646 ，数据库里的 created\_at 却是 2026-11-02 01:33:28 ——MySQL 把多余的小数秒**四舍五入**到了秒（不是截断），订 单在库里“晚生”了 0.16 秒。截止时间等于“消息到达时刻减去 10 秒”，只要超时消息在 01:33:38 之前到达（事件在提交后立刻发出时就会这样），截止时间就早于 01:33:28，条件 created\_at \<= deadline 不成立，订单不会被取消，而之后再也没有第二条超时消息。这个问题只在“小数部分大于

0.5 秒、消息又几乎准时到达”时出现，随机而难以复现。 **正确写法**：在 Java 端截断到秒再写库（配套工程的 Times.nowSeconds(clock) ），或者把列定义成 DATETIME(3) 保存毫秒，并让所有比较使用同样的精度。

**开发者思维** **为什么消费者还要再判断一次是否到期？** 延迟由 RabbitMQ 的 TTL 决定，截止时间由数据库里的 created\_at 决定，两者并不总是一致：修改了 payment-timeout 而旧的延迟队列还保留着旧 TTL（练习 47-13 的真实现场：配置是 30 分钟，消息 10 秒就到了）；或者 Broker 故障期间订单的事件晚了几十秒才发出（47.10.4 节的实测中，取消比预期晚 了 35 秒）。

“消息晚到”无害——无非晚几秒取消，支付接口也会同步检查状态；“消息早到”却可能取消一笔用 户正在支付的订单。所以**把“是否到期”的最终判断交给数据库**，消息只负责“提醒该检查了”。如果 担心延迟消息彻底丢失，再用一个低频的定时扫描兜底（第 57 章）：异步机制可能失败，关键路径上 要有同步的检查或补偿。

### 47.7.4 每条消息不同 TTL 时的队头阻塞

既然消息可以单独设置 expiration ，能不能用一个队列实现任意延迟？做个实验：在一个经典队列和一个 quorum 队列（都配置了死信交换机、没有消费者）中，先发布 A（ expiration=10000 ），再发布 B （ expiration=2000 ），每隔一秒多查看一次两个死信队列（运行结果）：

t=0 01:49:39.527: 依次发布 A（expiration=10000）、B（expiration=2000） t=1794ms classic.dlq=\[-\] quorum.dlq=\[-\]

t=3394ms classic.dlq=\[-\] quorum.dlq=\[-\] t=5021ms classic.dlq=\[-\] quorum.dlq=\[-\]

t=6762ms classic.dlq=\[-\] quorum.dlq=\[-\]

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战 `t=8455ms  classic.dlq=[-]  quorum.dlq=[-]`

```
t=10546ms  classic.dlq=[A,B]  quorum.dlq=[A,B]
```

（之后的 7 次轮询结果相同，省略。）B 的 TTL 只有 2 秒，却和 A 一起在第 10 秒才成为死信，而且排在 A 后面。原因是 RabbitMQ **只检查队头的消息是否过期**：A 排在前面，没到期，后面已经过期的 B 只能等着。 两种队列类型的表现相同。所以 per-message TTL 不适合做“任意延迟”；不同的延迟时长应该使用不同的 队列（例如 5 秒、30 秒、5 分钟各一个），每个队列内部 TTL 相同、先进先出，就不存在队头阻塞。

### 47.7.5 延迟消息插件：简介与局限

社区插件 `rabbitmq_delayed_message_exchange` 提供了一种新的交换机类型 `x-delayed-message` ：声明时用参 数 `x-delayed-type` 指定它“本质上”是 direct、topic 还是其他类型；发布消息时在消息头 `x-delay` 中写上 毫秒数，交换机先把消息暂存起来，到时间再按正常规则路由。Spring AMQP 对它有直接的支持： `ExchangeBuilder` 的 `.delayed()` 声明这种交换机， `MessageProperties.setDelayLong(...)` 设置延迟。 它解决了“每条消息不同延迟”的问题，但根据插件仓库的 README，使用前要清楚它的局限（以你所用版 本的 README 为准）：

- **不是 RabbitMQ 核心的一部分**：需要单独下载、在集群的每个节点上安装，并与 RabbitMQ 版本匹配； 官方 Docker 镜像中没有它（笔者实验用的 RabbitMQ 4.1.8 插件列表中同样没有）。
- **暂存的消息没有副本**：延迟中的消息保存在节点本地，不像 quorum 队列那样复制，节点故障时可能丢 失。
- **不适合海量延迟消息**：数十万、上百万条延迟消息时性能明显下降。
- **路由发生在延迟之后**：发布时消息还没有进入任何队列， `mandatory` 退回不能像普通交换机那样立即告诉 你“路由不到”。

所以 MiniMall 的订单超时使用 TTL + 死信；只有当业务确实需要大量不同的延迟时长（例如用户自定义提 醒时间），才考虑插件，或者干脆使用定时任务与数据库（第 57 章）。

**版本说明** **延迟消息插件已不再维护（2026 年 11 月核对）** 插件仓库的 README 现在写明官方已不再维护它、仓库已归档，原因是它依赖的 Mnesia 存储正在从 RabbitMQ 中移除。README 给出的替代方案是 TTL + 死信，或者 RabbitMQ 4.4（2026 年 10 月发 布）起 quorum 队列原生支持的延迟投递（消息头 `x-opt-delivery-time` ，值为以毫秒计的 Unix 时间 戳）。本书的基线是 RabbitMQ 4.1，这项新功能没有在本书的环境中验证。新项目不建议再引入这个 插件。

### 47.8 重复消息与幂等消费 MUST KNOW

### 47.8.1 为什么重复是必然的

消息系统的投递语义有三种：**至多一次（at-most-once）**，可能丢、不会重；**至少一次（at-least-** **once）**，不会丢、可能重；**恰好一次（exactly-once）**，不丢不重。本章前六节做的所有事——确认、持久 化、重试、死信——都是为了“不丢”，代价就是“可能重复”。重复从这些地方来：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

1. **消费者处理完了，ack 没送到**。连接恰好在这时断开，Broker 只能认为消息没处理过，重新投递 （ redelivered=true ）。
2. **消费者重启时手里有 Unacked 消息**。47.4.5 节停止应用后，10 条 Unacked 全部回到了 Ready。
3. **重试时上一次已经产生了副作用**。例如第一次调用了短信接口才失败，重试又发了一次。
4. **生产者重发**。等待确认超时，消息其实已经到达，生产者又发了一次；本地消息表的投递任务在“发送成 功”与“标记已发送”之间崩溃，重启后再发一次。
5. **人工重放**。从死信队列重放的消息，可能曾经被部分处理过。
6. **上游本身重复**。支付平台没收到 2xx 就会重复回调（第 27 章）。

### 在分布式系统里，网络中断时发送方无法区分“对方没收到”和“对方收到了但回复丢了”，所以端到端的恰 好一次只能用“至少一次 + 幂等消费”来实现：消息可以来很多次，效果只发生一次。

### 通俗理解 按单号签收

### 快递公司系统卡顿，把同一个包裹的派送短信给你发了两次。你不会签收两个包裹：你看的是快递单 号，签收过的单号再来一次直接忽略。

### 回到技术： messageId （本章中就是事件的 eventId ）是单号，消费去重表是签收记录本，唯一索引保 证同一个单号只能登记一次；而“登记”和“把包裹拿进门”（写业务数据）必须在同一个事务里同时 完成。

### 幂等（Idempotent）：同一个操作执行一次和执行多次，对系统产生的影响相同。“把订单状态改为已取 消”天然幂等；“给用户加 100 积分”天然不幂等，必须借助额外的手段。下面是四种常用手段。

## 47.8.2 方案一：消费去重表 + 唯一索引

**src/main/resources/db/ch47-schema.sql（节选）** **SQL**

CREATE TABLE IF NOT EXISTS consumed\_messages ( id BIGINT NOT NULL AUTO\_INCREMENT PRIMARY KEY,

 message\_id VARCHAR(64) NOT NULL, consumer VARCHAR(50) NOT NULL,

 consumed\_at DATETIME NOT NULL DEFAULT CURRENT\_TIMESTAMP, UNIQUE KEY uk\_consumed\_messages\_message\_consumer (message\_id, consumer)

);

### 唯一索引建在 (message\_id, consumer) 上：同一条消息可以被积分、通知等不同的消费者各处理一次，同一 个消费者只能处理一次。积分服务的核心：

**src/main/java/com/example/minimall/service/PointsService.java（节选）** **Java**

@Transactional public boolean addForPaidOrder(String messageId, OrderPaidEvent event) {

 Objects.requireNonNull(messageId, "messageId must not be null"); int points = event.paidAmount().setScale(0, RoundingMode.DOWN).intValueExact();

 try { consumedMessageMapper.insert(messageId, CONSUMER); _// ① 先登记_

 pointsLedgerMapper.insert(event.userId(), event.orderNo(), points); _// ② 再发放_ } catch (DuplicateKeyException ex) {

 log.info("duplicate message skipped, messageId={}, cause={}", messageId, ex.getMostSpecificCause().getMessage());

 return false; }

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

 log.info("points added, userId={}, orderNo={}, points={}", event.userId(), event.orderNo(), points);

 return true; }

- **先登记、后发放，并且在同一个事务里**。重复消息在第①步就撞上唯一索引， DuplicateKeyException 被 捕获，方法返回 false ，消费者照常 ack。第②步失败时，第①步的登记一起回滚，这条消息修复后还能 被处理—— OrderFlowTest.dedupRecordRollsBackTogetherWithFailedBusinessWrite 验证了这一点，

### 47.13 节的积分毒消息在 MySQL 中也是如此： SELECT COUNT(\*) FROM consumed\_messages WHERE message\_id = 'poison-0001' 的结果为 0。

- **捕获的是 DuplicateKeyException** **，不是所有异常**。其他异常（例如 userId 为空）必须抛出去，交给

### 47.13 节的消费者去重试或送进死信。

- **积分流水的 order\_no 上还有一个唯一索引**，它是业务层面的第二道防线：上游因为 bug 为同一笔支付发 出了两个**不同** eventId 的事件，第①步拦不住，第②步能拦住。

### 实测：把同一条消息再投递一次。网络抖动造成的重复很难按需复现，笔者的做法是：支付一笔订单，从本地

### 消息表取出 order.paid 事件的 event\_id 与消息体，原样组装成请求，通过管理 API 再发布一次（读者环 境的地址是 http://localhost:15672/api/exchanges/%2F/minimall.events/publish ）。请求体：

**JSON**

{ "properties": {

 "message\_id": "aa06d9d1-bf84-4d25-bc4c-72ed73834c64", "content\_type": "application/json",

 "delivery\_mode": 2 },

 "routing\_key": "order.paid", "payload": "{\\"eventId\\":\\"aa06d9d1-bf84-4d25-bc4c-72ed73834c64\\",\\"schemaVersion\\":1,...}", "payload\_encoding": "string"

}

### （ payload 中间用 ... 省略，实际发送的是完整的事件 JSON。）返回 {"routed":true} 。应用日志（运行 结果）：

01:57:07.397 INFO \[ points-1\] PointsService : points added, userId=7, orderNo=20261102015706638616243, points=337

01:57:07.399 INFO \[ points-1\] PointsListener : order.paid acked, messageId=aa06d9d1-bf84-4d25-bc4c-72ed73834c64, added=true, redelivered=false

01:57:10.912 INFO \[ points-1\] PointsService : duplicate message skipped, messageId=aa06d9d1-bf84-4d25-bc4c-72ed73834c64, cause=Duplicate entry

 'aa06d9d1-bf84-4d25-bc4c-72ed73834c64-points' for key 'consumed\_messages.uk\_consumed\_messages\_message\_consumer'

01:57:10.915 INFO \[ points-1\] PointsListener : order.paid acked, messageId=aa06d9d1-bf84-4d25-bc4c-72ed73834c64, added=false, redelivered=false

### 第二次投递撞上了唯一索引 uk\_consumed\_messages\_message\_consumer ，积分没有再发；消息仍然被 ack，不 会反复投递。随后查询， consumed\_messages 中这个 message\_id 只有 1 行， points\_ledger 中这笔订单只 有 1 行 337 分。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

**深入原理** **两条重复消息同时到达，唯一索引怎样保证只成功一个 ADVANCED** 设想消费者有两个线程（或两个实例），同一条消息的两次投递被同时处理：事务 A 插入了 `(aa06...,` `points)` ，尚未提交；事务 B 插入同样的值。InnoDB 在唯一索引上发现冲突的记录属于一个未提交的事 务，B 不会立即报错，而是**等待** A 在这条索引记录上的锁（第 23 章）：A 提交，B 得到重复键错误， 跳过；A 回滚（例如写流水失败），B 的插入成功，接替完成处理。无论哪种结果，积分都只发一次。 这就是唯一约束比“先查一下有没有处理过，再处理”可靠的原因：先查后写在并发下两个线程都会查 到“没有”。它也比单独使用 Redis 去重可靠：Redis 与 MySQL 不在同一个事务里（47.8.3 节）。

### 47.8.3 方案二：Redis SET NX EX

第 44 章的 `SET key value NX EX seconds` 是原子的“不存在才写入”。用它做去重，可以挡住大部分重复， 而且不占用数据库（下面的类在练习工程中编译通过）：

`RedisIdempotencyGuard.java`**（节选）** **Java** `public` `boolean` `tryAcquire(String consumer, String messageId, Duration ttl) {`

```
    Boolean first = redis.opsForValue()
            .setIfAbsent(KEY_PREFIX + consumer + ":" + messageId, "1", ttl);
```

 ` return Boolean.TRUE.equals(first);    ``// false`_：处理中或已处理_ }

`public` `void` `release(String consumer, String messageId) {` `     redis.delete(KEY_PREFIX + consumer + ":" + messageId);   `` //  `_处理失败时删除标记_

```
}
```

它的弱点在于 Redis 与业务数据库**不在同一个事务里**：

- 先 `SET NX` 再处理：处理失败时如果忘了 `release` （或者进程直接崩溃），这条消息在 TTL 内的所有重投 都会被当成重复跳过——相当于丢了。
- 先处理再 `SET NX` ：处理成功、写标记之前崩溃，重投时会再处理一次。
- TTL 必须覆盖所有可能的重投窗口：死信队列中放了三天的消息被重放时，标记早已过期。 所以 Redis 去重适合“重复一次只是浪费”的场景（推送通知、刷新缓存），或者作为数据库去重之前的一 层过滤；涉及金额、积分、库存的消费，最终要靠数据库的唯一约束或条件更新。

**重要说明** **Redis Stream 也能做消息队列，为什么还要 RabbitMQ** 第 44 章介绍过 Redis Stream： `XADD` 追加消息，消费者组用 `XREADGROUP` 读取、 `XACK` 确认，未确认的 消息留在待处理列表（PEL）中，可以用 `XAUTOCLAIM` 转交给其他消费者。它确实提供了“至少一次”的 消费语义。与 RabbitMQ 相比：Stream 没有交换机与路由规则、没有内置的死信与 TTL 延迟，持久化 依赖 RDB/AOF（ `appendfsync everysec` 时宕机可能丢失约 1 秒的写入），消息堆积受内存限制。已经 有 Redis、消息量不大、路由简单的场景可以用它；需要路由、死信、延迟和复制队列的业务事件， RabbitMQ 更合适。

### 47.8.4 方案三：状态机条件更新

很多业务操作本身就是“状态迁移”，条件更新让它们天然幂等：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

**SQL**

```
UPDATE orders SET status = 'CANCELLED', ... WHERE id = ? AND status = 'PENDING_PAYMENT' ...UPDATE orders SET status = 'PAID', ...      WHERE id = ? AND status = 'PENDING_PAYMENT' ...
```

第一次执行影响 1 行，之后的重复执行影响 0 行；“影响 0 行”的含义是“状态已经不是待支付”，对消费 者来说这是**成功**而不是失败，应该 ack，不能抛异常（否则会被重试、进死信）。47.7.3 节的超时取消和重复 支付回调用的都是这个方案，不需要去重表。

### 47.8.5 方案四：业务唯一约束

如果业务数据本身有天然唯一的编号，直接给它建唯一索引：积分流水的 `order_no` 、支付流水的 `transaction_id` （第 27 章）、一个用户对一门课只能有一条报名记录（第 64 章）。重复的消息在插入业务 数据时就失败了。

| **方案** | **原理** | **优点** | **局限** | **适合** |
| --- | --- | --- | --- | --- |
| 去重表 + 唯一索引 | 登记 messageId，与业务同事务 | 通用、可靠 | 多一次写入；表需要定期清理 | 加积分、发券等不幂等的操作 |
| Redis SET NXEX | 原子写入标记 | 快，不占数据库 | 与业务不在同一事务 | 重复只是浪费的操作 |
| 状态机条件更新 | ` WHERE status =  `旧状态 | 无额外存储 | 只适用于状态迁移 | 取消、支付、发货 |
| 业务唯一约束 | 业务编号唯一 | 最自然 | 需要天然唯一的业务键 | 流水、记录类数据 |

**调试训练** **同一条消息被处理两次，用户多得了积分** **现象（Symptom）**：客服反馈，用户 2 的一笔 459 元订单得到了 918 积分。

**错误信息（Error Message）**：没有任何异常。笔者在 MySQL 中建了一张“只写流水、不去重、没有 唯一约束”的积分表 `points_ledger_v1` ，把同一个订单写入两次后执行对账查询：

**SQL** `SELECT order_no, COUNT(*) AS times, SUM(points) AS total`

```
FROM points_ledger_v1 GROUP BY order_no HAVING COUNT(*) > 1;
```

运行结果：

```
+-------------------------+-------+-------+| order_no                | times | total |
+-------------------------+-------+-------+| 20261102014754192335984 |     2 |   918 |
+-------------------------+-------+-------+
```

**可能原因（Possible Causes）**：1. 支付平台重复回调，生产者发了两条事件；2. 消费者处理成功后 ack 丢失，消息被重新投递；3. 消费者重启时有 Unacked 消息；4. 有人从死信队列重放了消息。 **排查过程（Investigation）**：1. 用上面的 SQL 找出所有重复发放的订单，确认影响范围。2. 按订单号 查本地消息表：只有一条 `order.paid` 事件，排除原因 1（支付回调已经用条件更新去重）。3. 按事件 的 `eventId` 搜索消费者日志：如果同一个 `messageId` 出现两次、第二次 `redelivered=true` ，前后有消 费者重启或连接中断的记录，就是原因 2 或 3；如果第二次投递的消息头里带着 `x-death` ，就是从死信 队列重放的（原因 4）——前提是重放时保留了原来的消息头，像 47.6.4 节那样只带 `message_id` 重新

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

发布的消息不会有 `x-death` ，要查重放记录。4. 不管是哪一种，结论相同：这些都是 at-least-once 的 正常现象，问题在消费者不幂等。

**根本原因（Root Cause）**：消费者假设“每条消息只来一次”，“加积分”这个不幂等的操作没有任何 去重手段。

**修复（Fix）**：使用 47.8.2 节的去重表与 `order_no` 唯一索引。注意先清理历史重复数据：在已有重复 的表上直接加唯一索引会失败（运行结果）：

**SQL**

```
ALTER TABLE points_ledger_v1 ADD UNIQUE KEY uk_points_ledger_v1_order_no (order_no);
ERROR 1062 (23000) at line 6: Duplicate entry '20261102014754192335984' for key'points_ledger_v1.uk_points_ledger_v1_order_no'
```

（笔者用 `mysql -e` 批量执行，所以错误信息里带着行号。）

**预防（Prevention）**：评审每一个消费者时都问一句“这条消息来两次会怎样”；用测试覆盖“同一条 消息处理两次”（ `OrderFlowTest.pointsAreAwardedOnlyOnceForTheSameMessageId` ）；定期运行上面的 对账 SQL（第 19 章的对账思路）。

### 47.9 消息顺序性 SHOULD KNOW

### 47.9.1 什么时候需要顺序

大部分消息不需要顺序：“订单已支付”的积分发放、“商品已更新”的缓存清理，先处理哪一条都一样； “销量 +1”这类累加操作满足交换律，乱序也不影响结果（第 19 章的统计冗余）。真正需要顺序的，是**同** **一个业务对象的多次状态变化**：同一个订单先后产生 `order.created` 、 `order.paid` 、 `order.shipped` ，如果 下游的物流系统先收到“已发货”再收到“已创建”，它维护的状态就乱了。注意这里需要的是**同一个订单内** 的顺序，而不是全局顺序。

### 47.9.2 RabbitMQ 保证了什么

RabbitMQ 保证：同一个通道发布到同一个队列的消息，按发布的顺序入队；只有一个消费者、一次只处理 一条时，按入队的顺序处理。下面任何一个条件都会打破顺序：

- 一个队列有多个消费者（或 `concurrency` 大于 1），消息被并行处理，后到的可能先处理完；
- 处理失败的消息被重新入队，或者进入死信队列后再重放，它就排到了后来的消息后面；
- 多个生产者实例同时发送同一个订单的事件，入队顺序本身就不确定；
- 本地消息表的投递任务重试失败的事件时，后面的事件可能已经先发出去了。

### 47.9.3 三种做法

**做法一：单队列单消费者。**把 `concurrency` 设为 1。简单，但吞吐量受限，而且多实例部署时每个实例都有

一个消费者，又变成了多个。RabbitMQ 的**单活跃消费者（Single Active Consumer）**解决了后一个问 题：队列参数 `x-single-active-consumer=true` （ `QueueBuilder` 的 `.singleActiveConsumer()` ）时，同一时 刻只有一个消费者在接收消息，其他消费者待命，活跃的消费者断开后自动切换。笔者在实验队列上用

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

`concurrency = "2"` 注册了两个消费者，发送 4 条消息，日志中 4 条全部由同一个线程 `ntContainer#0-2` 处 理；管理 API `GET /api/consumers/{vhost}` 中两个消费者的状态（运行结果，节选）：

```
lab.sac.queue amq.ctag-WXNRxIzsmdqfSep2xuFCMA active=false activity_status=waiting
lab.sac.queue amq.ctag-maAhg39h3WpyjnfrrqcCHw active=true activity_status=single_active
```

**做法二：按业务键分区。**准备 N 个队列，生产者按 `orderId % N` 选择 routing key（例如 `order.p0` 到 `order.p3` ），同一个订单的事件总是进入同一个队列；每个队列开启单活跃消费者。不同订单之间并行，同 一个订单内部有序。RabbitMQ 自带的 `rabbitmq_consistent_hash_exchange` 插件（默认未启用）可以按 routing key 的哈希值自动分配队列，免去自己计算。

**做法三：让消费者不依赖顺序。**这往往是最好的办法：事件携带版本号或发生时间，消费者用条件更新只接受 “更新的状态”，例如 `UPDATE ... SET status = ?, version = ? WHERE id = ? AND version < ?` ；或者像 本章的超时取消一样，用 `WHERE status = 'PENDING_PAYMENT'` 让过时的事件自然失效。消费者也可以只把事 件当作“提醒”，收到后回查订单服务的最新状态。

**开发者思维** **先问能不能不要顺序** 保证顺序的代价是并行度：单队列单消费者的吞吐量就是一个线程的处理速度。很多“需要顺序”的需 求，换一种建模方式就不需要了——用状态机拒绝非法的迁移，用版本号丢弃过时的事件。设计消息 时，优先让每个消费者对乱序、重复都具有容忍能力，只在确实无法避免时才使用分区与单活跃消费 者。

### 47.10 事务与消息的一致性：AFTER\_COMMIT 与本地消息表

**SHOULD KNOW**

### 47.10.1 双写问题

下单要做两件事：提交数据库事务，发送 `order.created` 消息。它们分别属于 MySQL 和 RabbitMQ，没有 办法放进同一个原子操作里，这叫**双写问题（Dual Write）**。按发送的时机，有四种写法：

| **写法** | **问题** |
| --- | --- |
| 在事务中、提交之前发送 | 事务回滚了，消息却已发出，消费者处理一个不存在的订单；网络调用还拉长了事务（第 39 章） |
| 提交之后发送（ `AFTER_COMMIT` ） | 提交成功、发送之前进程崩溃或 Broker 不可用，消息永久丢失 |
| RabbitMQ 事务（ `txSelect` ）或与数据库事务同步 | 只是“尽力而为”的两次提交，仍然不是原子的；AMQP 事务还会让发送慢很多，官方建议用发布确认代替 |
| 本地消息表（Outbox） | 业务数据与“待发送消息”在同一个本地事务中提交，之后由投递任务可靠地发送 |

第 46 章的 `OrderEventRelay` 是第二种：用 `@TransactionalEventListener(phase = AFTER_COMMIT)` 在提交后 发送，发送失败只记录 ERROR。第 39 章的警告框已经指出了它的窗口；对“丢了也能接受”的通知，这是 合理的简单方案（第 64 章的 LearnHub 通知就这样做）；对“订单超时取消”“支付成功加积分”这种丢了 会造成资损的消息，需要第四种。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

## 47.10.2 本地消息表的结构

**src/main/resources/db/ch47-schema.sql（节选）** **SQL**

CREATE TABLE IF NOT EXISTS outbox\_events ( id BIGINT NOT NULL AUTO\_INCREMENT PRIMARY KEY,

 event\_id VARCHAR(64) NOT NULL, _-- 投递时的 messageId_ event\_type VARCHAR(50) NOT NULL, _-- OrderCreated / OrderPaid_ routing\_key VARCHAR(100) NOT NULL,

 payload TEXT NOT NULL, _-- 事件 JSON_ status VARCHAR(20) NOT NULL DEFAULT 'NEW', _-- NEW / SENT / FAILED_

 attempts INT NOT NULL DEFAULT 0, next\_attempt\_at DATETIME NOT NULL,

 last\_error VARCHAR(500) NULL, created\_at DATETIME NOT NULL,

 sent\_at DATETIME NULL, UNIQUE KEY uk\_outbox\_events\_event\_id (event\_id),

 KEY idx\_outbox\_events\_status\_next (status, next\_attempt\_at) );

### 写入在业务事务之内。 OutboxService.append 用 Propagation.MANDATORY 声明“必须在一个已有的事务中调 用”，从机制上防止有人在事务之外写事件：

**src/main/java/com/example/minimall/service/OutboxService.java（节选）** **Java**

@Transactional(propagation = Propagation.MANDATORY) public void append(String eventId, String eventType, String routingKey, Object event) { OutboxEvent row = new OutboxEvent();

 row.setEventId(eventId); row.setEventType(eventType);

 row.setRoutingKey(routingKey); row.setPayload(toJson(event)); _// 用 Spring Boot 的 ObjectMapper 序列化_ LocalDateTime now = Times.nowSeconds(clock);

 row.setCreatedAt(now); row.setNextAttemptAt(now); _// 立即可投递_

 outboxMapper.insert(row); }

OrderService.createOrder （ @Transactional ）在扣库存、写订单与明细之后调用它；任何一步失败，整个 事务回滚，事件也不存在。两条测试验证了这两点： failedOrderLeavesNeitherStockChangeNorOutboxEvent （库存不足时已扣的库存与事件一起回滚）， outboxAppendOutsideTransactionIsRejected （在事务外调用得 到 IllegalTransactionStateException: No existing transaction found for transaction marked with propagation 'mandatory' ）。

## 47.10.3 投递任务

**src/main/java/com/example/minimall/mq/OutboxRelay.java（节选）** **Java**

@Scheduled(fixedDelayString = "${minimall.outbox.poll-interval-ms:1000}") public void relayDueEvents() {

 List\<OutboxEvent\> batch = outboxMapper.findDue(Times.nowSeconds(clock), properties.batchSize());

 for (OutboxEvent event : batch) { publish(event);

 } }

void publish(OutboxEvent event) {

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

 Message message = MessageBuilder .withBody(event.getPayload().getBytes(StandardCharsets.UTF\_8)) .setContentType(MessageProperties.CONTENT\_TYPE\_JSON)

 .setContentEncoding(StandardCharsets.UTF\_8.name()) .setMessageId(event.getEventId()) _// 消费者用它去重_ .setType(event.getEventType())

 .setDeliveryMode(MessageDeliveryMode.PERSISTENT) .build();

 CorrelationData correlation = new CorrelationData(event.getEventId()); try {

 rabbitTemplate.send(RabbitMqConfig.EVENTS\_EXCHANGE, event.getRoutingKey(), message, correlation);

 CorrelationData.Confirm confirm = correlation.getFuture() .get(properties.confirmTimeout().toMillis(), TimeUnit.MILLISECONDS); ReturnedMessage returned = correlation.getReturned();

 if (returned != null) { _// 到达了交换机却没有任何队列接收：多半是绑定或 routing key 配错_ retryLater(event, "returned: " + returned.getReplyCode() + " " + returned.getReplyText());

 } else if (confirm.isAck()) { outboxMapper.markSent(event.getId(), Times.nowSeconds(clock)); _// ... 记录 INFO 日志：outbox event sent_

 } else { retryLater(event, "nack: " + confirm.getReason());

 } } catch (InterruptedException ex) {

 Thread.currentThread().interrupt(); retryLater(event, "interrupted");

 } catch (Exception ex) { _// 连接失败、等待确认超时……_ retryLater(event, ex.getClass().getSimpleName() + ": " + ex.getMessage()); }

}

### retryLater 把 attempts 加 1，按 2、4、8……最多 60 秒的间隔设置 next\_attempt\_at ；达到 max- attempts （默认 10）后把状态改为 FAILED 并记录 ERROR，等待人工处理。几个关键点：

- **只有“ack 且没有被退回”才算成功**，这就是 47.2.3 节实验的直接应用。确认结果用 CorrelationData

### 的 Future 同步等待，超时（ confirm-timeout: 5s ）也算失败。

- **事件在写入时就序列化好了**，投递任务只搬运字节，不需要知道事件的类型； messageId 取 event\_id ， 消费者靠它去重。
- **重复投递不可避免**：发送成功、 markSent 之前进程崩溃，重启后同一个事件会再发一次。所以 Outbox 只能提供 at-least-once，消费者必须幂等（47.8 节）。
- OutboxRelayTest 用 Mockito 模拟 RabbitTemplate ，覆盖了 ack、nack、退回、连接失败、确认超时、

### 次数用尽 6 种结局。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

OrderService MySQL OutboxRelay RabbitMQ

一个事务：扣库存、写订单、 写 outbox\_events（NEW）

| COMMIT | loop查询到期的 NEW 事件 | \[每秒一次\]发送（messageId = event\_id） |
| --- | --- | --- |
| COMMIT | 标记 SENT | \[每秒一次\]发送（messageId = event\_id） |
| COMMIT | 标记 SENT | ack，且没有退回nack、退回、超时或异常时，attempts 加 1，按退避时间稍后再试 |
| COMMIT |  | ack，且没有退回nack、退回、超时或异常时，attempts 加 1，按退避时间稍后再试 |

## 47.10.4 实测：RabbitMQ 不可用时下单

### 把应用的 RabbitMQ 端口指向一个没有程序监听的 5699 再启动（模拟 Broker 故障），然后下单。接口照 常返回 201，日志（运行结果）：

01:44:15.468 INFO \[io-18047-exec-1\] OrderService : order created, orderNo=20261102014415356113542, total=349.00, eventId=6302f16c-...

01:44:15.895 WARN \[ scheduling-1\] OutboxRelay : outbox event not sent, attempts=1, nextAttemptAt=2026-11-02T01:44:17, id=9, error=AmqpConnectException:

 java.net.ConnectException: Connection refused: getsockopt 01:44:17.927 WARN \[ scheduling-1\] OutboxRelay : outbox event not sent, attempts=2, nextAttemptAt=2026-11-02T01:44:21, ...

01:44:21.981 WARN \[ scheduling-1\] OutboxRelay : outbox event not sent, attempts=3, nextAttemptAt=2026-11-02T01:44:29, ...

01:44:29.074 WARN \[ scheduling-1\] OutboxRelay : outbox event not sent, attempts=4, nextAttemptAt=2026-11-02T01:44:45, ...

### 重试间隔依次是 2、4、8、16 秒。此时本地消息表中的这一行：

id event\_type status attempts next\_attempt\_at last\_error 9 OrderCreated NEW 4 2026-11-02 01:44:45 AmqpConnectException: java.net.ConnectException: Connection refused: getsockopt

### 停止应用，把端口改回 5672 重新启动（模拟 Broker 恢复）：

01:44:50.492 INFO \[ main\] MiniMallApplication : Started MiniMallApplication in 8.214 seconds

01:44:50.638 INFO \[ scheduling-1\] OutboxRelay : outbox event sent, id=9, eventId=6302f16c-b925-488c-ab32-604dcb1f1142, routingKey=order.created

01:45:00.791 INFO \[ntContainer#6-1\] OrderTimeoutListener : order cancelled by timeout, orderNo=20261102014415356113542, messageId=6302f16c-b925-488c-ab32-604dcb1f1142

### 启动 0.15 秒后事件就发了出去（第 5 次尝试， status 变为 SENT ），10 秒后订单被取消。对照第 46 章的 OrderEventRelay ：同样的故障下， AFTER\_COMMIT 的发送失败只能记一行 ERROR，事件就此丢失。这里事件

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

一条没丢，代价是取消比预期晚了 35 秒（下单 01:44:15，取消 01:45:00）——这正是 47.7.3 节“消息晚到 无害、早到有害”的设计所能容忍的。

**最佳实践** **让本地消息表长期可用**

1. **多实例部署**时，多个投递任务会取到同一批事件。最简单的办法是只让一个实例运行投递任务（分布 式锁或 ShedLock，第 57 章）；也可以在 MySQL 8 中用 `SELECT ... FOR UPDATE SKIP LOCKED` 让 各实例取不同的行。即使偶尔重复发送，消费者的幂等也能兜住。
2. **定期清理**： `SENT` 的行保留几天用于排查，然后分批删除（第 38 章的批量操作）。
3. **监控** `FAILED` **与积压的** `NEW` ： `NEW` 的最早 `created_at` 距今太久，说明投递停滞了。
4. 事件量很大、不想轮询数据库时，可以用订阅 binlog 的 CDC 工具（如 Debezium、Canal）代替轮 询，原理不变：数据库是事实的来源，消息是它的副产品。

### 47.11 消息积压 SHOULD KNOW

### 47.11.1 什么是积压，怎样发现

**消息积压（Backlog）**指队列中待处理的消息持续增长、消费速度长期赶不上生产速度。判断积压看三个指 标： `messages_ready` （等待投递的消息数）持续上升；管理界面中的发布速率（publish）大于确认速率 （ack）；消费者容量（管理界面中的 Consumer capacity，HTTP API 中的 `consumer_capacity` / `consumer_utilisation` ）明显低于 100%。这个指标表示“Broker 能立即把消息推给消费者的时间比例”： 100% 说明消费者随时能接收，低于 100% 说明消费者手里的未确认消息经常已达 prefetch 上限，Broker 只能等——消费者跟不上了。命令行：

**Shell**

```
rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers \  consumer_utilisation
```

笔者在 RabbitMQ 4.1.8 上实测， `rabbitmqctl` 对 quorum 队列的 `consumer_utilisation` 一列是空的，只 对经典队列显示数值；quorum 业务队列的这个指标要看管理界面或 HTTP API（ `GET`

`/api/queues/{vhost}/{name}` ）。作为对照，47.4.5 节那个 Unacked 卡在 prefetch 上的经典队列，这个值 只有 0.07（它是一段时间内的平均值，刚卡住时仍接近 1，卡得越久越接近 0）。

另一种“假积压”要先排除： `consumers` 为 0（消费者挂了，或者队列声明失败、监听容器没有启动），或者 `messages_unacknowledged` 等于 prefetch × 消费者数却不再减少（47.4.5 节的忘记 ack）。这两种情况扩容 消费者毫无用处，要先修复消费者本身。

### 47.11.2 原因与处理

积压的原因只有三类：**消费变慢**（慢 SQL、外部接口超时、本地重试占住线程、日志刷屏）、**消费者变少** （实例宕机、发布失败、消费者卡住）、**生产变多**（促销、秒杀、上游补发历史数据，第 60 章）。处理按 “先止血、再提速、后预防”的顺序：

1. **找到并修复根因**。消费者日志里的异常、jstack 看线程在等什么、数据库慢查询日志（第 24 章）。根因 不解决，加多少消费者都是在放大问题——消费变慢常常是因为数据库扛不住，这时增加消费者只会让数

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

据库更慢。

2. **扩容消费者**。调大 `spring.rabbitmq.listener.simple.concurrency` 与 `max-concurrency` （每个实例的消 费者线程数），或者增加应用实例，同一个队列的多个消费者会自动分担消息。代价是失去顺序（47.9 节）。
3. **调整 prefetch**。prefetch 太小，消费者每处理一条都要等 Broker 推送下一条；太大，消息集中在少数 消费者手里，新扩容的消费者分不到。Spring AMQP 默认 250，本章的配置为 10；处理耗时长的消息用 较小的值，处理很快的消息用较大的值，以压测结果为准。
4. **批量处理**。开启 `consumer-batch-enabled: true` 并设置 `batch-size` （Spring AMQP 3.2 中这会同时把 容器设为批量监听器），监听方法的参数声明为 `List` ，一次处理一批，配合批量写库（第 38 章）可以 成倍提升吞吐量。
5. **临时分流**。积压已经很大、短时间内消费不完时，可以临时写一个“搬运”消费者，只负责把积压队列中 的消息快速转发到若干个临时队列，再部署更多实例并行消费临时队列；处理完后删除临时队列。这是应 急手段，要注意幂等与顺序。
6. **降级**。对可以丢弃的消息（例如过时的价格变动通知），设置 TTL 或长度上限，让过期的消息自然淘汰。

**警告** **不要让积压压垮 Broker** 消息堆积会占用 Broker 的内存和磁盘。达到内存或磁盘的水位线时，RabbitMQ 会触发告警并**阻塞所** **有发布者**（流控），整个系统的生产端都会卡住，而不只是积压的那一个业务。对非关键的队列设置 `x-` `max-length` 与 `overflow=reject-publish` ，让生产者尽早收到 nack（47.2.3 节的 m-3），比拖垮整个 Broker 好得多。

### 47.12 失败处理全景：决策树与毒消息 MUST KNOW

把前面的知识合起来，消费者遇到一条处理失败的消息时，应该按下面的顺序思考：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

消息处理失败

消息能解析吗

能

处理过了吗 幂等检查

处理过 不能 没有

ack，跳过 错误类型

暂时性 业务规则不允许 数据错误或代码缺陷

锁超时、网络、下游超时 订单已取消、已支付

| 本地重试 | 毒消息 | 记录后 ack |
| --- | --- | --- |
| 3 次左右，指数退避 | 不重试，拒绝且不重新入队 | 这不是故障 |
| 成功 仍然失败 |  |  |
| ack | 死信队列 |  |

告警、排查、修复后重放

| **错误类别** | **例子** | **是否重试** | **去向** |
| --- | --- | --- | --- |
| 消息无法解析 | JSON 格式错误、缺少必要字段 | 否 | 死信队列 |
| 暂时性错误 | 锁等待超时、死锁、连接超时、下游返回 503 | 是，本地重试 | 重试耗尽后进入死信队列 |
| 业务上的“不需要” | 订单已支付，超时消息到达 | 否 | 直接 ack |

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

| **错误类别** | **例子** | **是否重试** | **去向** |
| --- | --- | --- | --- |
| 数据错误、代码缺陷 | 违反非空约束、空指针 | 否 | 死信队列，修复后重放 |
| 下游长时间不可用 | 第三方系统维护数小时 | 本地重试无意义 | 死信队列或延迟重试队列 |

**毒消息（Poison Message）**是“无论处理多少次都会失败”的消息。识别它的线索： `redelivered=true` 、 `x-delivery-count` 不断增大（quorum 队列）、 `x-death` 中某一项的 `count` 大于 1（消息在 Broker 内部的 死信循环里转了多圈，例如练习 47-15 的延迟重试队列）。注意，人工从死信队列取出再发布的消息不会累 加 `count` ：笔者把一条毒消息连同它原来的 `x-death` 消息头原样重新发布，它再次进入死信队列后， `count` 仍然是 1，只有 `time` 变了（练习 47-14）。人工重放了几次，要自己记录。处理毒消息的唯一正确方式是**让** **它离开主队列**，进入死信队列等待人处理；让它留在主队列里重试，只会拖慢甚至堵死后面所有正常的消息 （47.4.6 节）。

Spring AMQP 已经替你做了一部分：监听容器默认的 `ConditionalRejectingErrorHandler` 把消息转换失败 （ `MessageConversionException` ）、方法参数无法解析（ `MethodArgumentResolutionException` ）、 `ClassCastException` 等视为**致命错误**，直接拒绝且不重新入队，不受 `default-requeue-rejected` 影响。但 要注意，错误处理器排在重试拦截器之后：开启了本地重试（47.5 节）时，转换失败也会先被重试，笔者实 测一条无法解析的消息被尝试了 3 次才被拒绝，manual 模式下重试耗尽后还会卡在 Unacked（47.4.4 节）。剩下的分类——哪些异常是暂时性的——要靠你自己定义，47.5.5 节的

`RabbitRetryTemplateCustomizer` 就是做这件事的：只重试暂时性错误，转换失败也就不会再被重试。

**最佳实践** **处理失败的五条原则**

1. **每条消息都要有明确的结局**：ack、进入死信，二者必居其一；不允许“卡住”或“无限循环”。
2. **只重试暂时性错误**，并且有次数上限和退避间隔。
3. **业务上的“不需要”不是失败**：条件更新影响 0 行时 ack，不要抛异常。
4. **死信队列必须有人看**：深度告警、按 `x-death` 排查、修复后重放。
5. **所有消费者都幂等**：重试、重放、重复投递都不应该产生额外的副作用。

### 47.13 Spring Boot 实战：订单超时取消与支付成功加积分 MUST KNOW

### 47.13.1 全景：拓扑与交付物

本节把前面的知识装配成配套工程 `ch47-rabbitmq-reliability` （它也是 47.15 节迷你项目的参考实现）。消 息拓扑在第 46 章的 `minimall.events` 之上，增加了延迟、超时与死信：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

OutboxRelay 读本地消息表

minimall.events topic

| 过期，改写为 order.timeout | order.timeout order.paid |  |
| --- | --- | --- |
| order.delay.queue | order.timeout.queue points.queue |  |
| TTL，无消费者 |  |  |
|  | 重试耗尽 | nack |
| OrderTimeoutListener | PointsListener | minimall.dlx |
| auto + 重试 | manual + 重试 | direct |

order.timeout.dlq points.dlq

### （图中队列名省略了 `minimall.` 前缀。）与第 46 章相比， `minimall.events` 、 `minimall.points.queue` 与

### `PointsListener` 的名字都没有变，积分队列改为订阅 `order.paid` 并加上了死信；第 46 章的通知队列 `minimall.notification.queue` 与 `NotificationListener` 本章不再重复，为它们加上死信与幂等是练习 47- 9、47-10。主要的类与职责：

| **位置** | **职责** | **小节** |
| --- | --- | ---: |
| `config/RabbitMqConfig` | 交换机、quorum 队列、死信、JSON 转换器、确认与退回回调 | 47.2、47.3、47.6 |
| `service/OutboxService` 、 `mq/OutboxRelay` | 本地消息表的写入与投递 | 47.10 |
| `service/OrderService` 、`mq/OrderTimeoutListener` | 下单、超时取消与归还库存 | 47.7 |
| `service/PaymentService` | 支付回调：条件更新为 PAID，写入 `order.paid` 事件 | 47.8.4 |
| `service/PointsService` 、`mq/PointsListener` | 幂等地发放积分；手动确认、重试与死信 | 47.4、47.8 |
| `lab` 包（ `lab` profile） | 本章的“错误示范”与实验接口 | 47.2、47.4 |

### 完整的监听器配置：

`src/main/resources/application.yml`**（节选）** **YAML**

```
spring:
  rabbitmq:
```

| `host:` | `${RABBITMQ_HOST:localhost}` |
| --- | --- |
| `port:` | `${RABBITMQ_PORT:5672}` |
| `username:` | `${RABBITMQ_USERNAME:minimall}` |

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

 password: ${RABBITMQ\_PASSWORD:minimall123} _# 默认值只用于本地开发_ virtual-host: ${RABBITMQ\_VHOST:/}

 publisher-confirm-type: correlated publisher-returns: true

 template: mandatory: true

 listener: simple:

 acknowledge-mode: auto prefetch: 10

 default-requeue-rejected: false retry:

 enabled: true max-attempts: 3

 initial-interval: 1s multiplier: 2

 max-interval: 10s

minimall: order:

 payment-timeout: 30m _# 延迟队列的 TTL；修改后要删除旧的延迟队列_ outbox:

 poll-interval-ms: 1000 batch-size: 50

 confirm-timeout: 5s max-attempts: 10

## 47.13.2 实战一：订单超时取消

链路已经在前面逐段讲过：下单事务写入 order.created 事件（47.10.2）→ 投递任务在 Broker 确认后标记 已发送（47.10.3）→ 消息在延迟队列中等待 30 分钟（47.7.2）→ 超时消费者用条件更新取消并归还库存 （47.7.2）→ 数据库暂时性故障时本地重试，仍失败进入死信队列，修复后重放（47.5.4、47.6.4）。真实 RabbitMQ 上的实测见 47.7.3（准时取消、已支付则忽略）与 47.10.4（Broker 故障期间下单）。 剩下的问题是：**怎样在不等 30 分钟的情况下测试“到期”这件事？**第 13 章 13.11.6 节说过，依赖时间的逻 辑应该注入 Clock ，在单元测试中换成可控的时钟来验证。测试类注册一个可以“拨快”的时钟替换 TimeConfig 中的 Clock ：

**src/test/java/com/example/minimall/service/OrderFlowTest.java（节选）** **Java**

@TestConfiguration static class ClockConfig {

 @Bean @Primary

 MutableClock testClock() { return new MutableClock(Instant.parse("2026-03-15T08:00:00Z"));

 } }

@Test void timeoutCancellationRespectsDeadlineAndIsIdempotent() {

 OrderResponse order = orderService.createOrder(7L, request(1L, 3));

 assertThat(orderService.cancelIfTimedOut(order.id())).isFalse(); _// 消息提前到达：不取消_ clock.advance(Duration.ofMinutes(31));

 assertThat(orderService.cancelIfTimedOut(order.id())).isTrue(); _// 第一次投递：取消_ assertThat(orderService.cancelIfTimedOut(order.id())).isFalse(); _// 重复投递：0 行_

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

 assertThat(orderService.getOrder(order.id()).status()).isEqualTo("CANCELLED"); assertThat(productMapper.findStock(1L)).isEqualTo(10); _// 库存只归还了一次_ }

MutableClock 是测试目录下一个继承 java.time.Clock 的小类， advance 把当前时间往后拨。一个测试同 时覆盖了“提前到达”“正常到期”“重复投递”三种情况；同一个测试类中还有“已支付的订单不会被迟到 的超时消息取消”“重复的支付回调只写一个 order.paid 事件”等用例。测试使用 H2 的 MySQL 兼容模 式，不需要外部数据库，也不需要 RabbitMQ：测试配置关闭了监听容器的自动启动

### （ spring.rabbitmq.listener.simple.auto-startup: false ）与投递任务，直接调用 Service。

## 47.13.3 实战二：支付成功通知积分服务

### 支付回调（ POST /api/payments/callback ）在一个事务中把订单条件更新为 PAID 并写入 order.paid 事

件；投递任务把事件发往 minimall.events ；积分服务的队列 minimall.points.queue 通过绑定收到它。这 里的“通知”是一次**可靠投递**：本地消息表 + 发布确认保证事件一定发出，quorum 队列保证 Broker 内部 不丢，手动确认保证消费者处理完才删除，重试与死信保证失败的消息有明确的去处，去重表保证重复投递不 会重复发放积分。

### 第 46 章的 PointsListener 在下单时就加积分，那是为了演示；真实业务中订单可能被取消，积分应该在支 付成功后发放。本章的版本订阅 order.paid ：

**src/main/java/com/example/minimall/mq/PointsListener.java（省略了 package、import 与类注释）** **Java**

@Component public class PointsListener {

 private static final Logger log = LoggerFactory.getLogger(PointsListener.class);

 private final PointsService pointsService; private final ObjectMapper objectMapper;

 private final RetryTemplate retryTemplate;

 public PointsListener(PointsService pointsService, ObjectMapper objectMapper, RetryTemplate pointsRetryTemplate) {

 this.pointsService = pointsService; this.objectMapper = objectMapper;

 this.retryTemplate = pointsRetryTemplate; }

 @RabbitListener(id = "points", queues = RabbitMqConfig.POINTS\_QUEUE, ackMode = "MANUAL") public void onOrderPaid(Message message, Channel channel) throws IOException {

 MessageProperties props = message.getMessageProperties(); long tag = props.getDeliveryTag();

 String messageId = props.getMessageId(); try {

 _// 自己反序列化：消息体损坏时也会进入下面的 catch，而不是卡在 Unacked_ OrderPaidEvent event =

 objectMapper.readValue(message.getBody(), OrderPaidEvent.class); boolean added = retryTemplate.execute(

 context -\> pointsService.addForPaidOrder(messageId, event)); channel.basicAck(tag, false);

 log.info("order.paid acked, messageId={}, added={}, redelivered={}", messageId, added, props.getRedelivered());

 } catch (Exception ex) { log.error("order.paid rejected to DLQ, messageId={}, error={}",

 messageId, ex.toString()); channel.basicNack(tag, false, false); _// requeue=false：交给死信队列_

 }

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

 } }

### 重试策略单独声明成 Bean，只重试暂时性的数据库错误：

| **src/main/java/com/example/minimall/config/ConsumerRetryConfig.java** |  | **（节选）** **Java** |
| --- | --- | --- |
| @Bean |  |  |
| public | RetryTemplate | pointsRetryTemplate() { |

 return RetryTemplate.builder() .maxAttempts(3)

 .exponentialBackoff(1000, 2, 10000) _// 1 秒、2 秒，最长 10 秒_ .retryOn(TransientDataAccessException.class)

 .traversingCauses() .build();

}

### 逐条解释设计上的选择：

- **为什么用 manual 而不是 auto**： auto 模式更简单，也是更常见的选择（超时消费者就是）。这里用

### manual，是为了让“每条消息的结局”在一个方法里一目了然：成功与重复 → basicAck ，其他一切 → basicNack(requeue=false) 。代价是必须自己保证每条路径都确认一次，47.4.4 节的三条规则在这里全部 体现。

- **为什么参数是 Message 而不是 OrderPaidEvent** ：如果让 Spring 转换参数，消息体损坏时异常发生在进

### 入方法之前，方法里的 catch 根本没有机会执行；在本工程开启了全局重试的配置下，转换会先被尝试 3 次，之后没有人发送确认，消息卡在 Unacked（47.4.4 节的常见错误，笔者实测）。自己调用 objectMapper.readValue ，解析失败也能走到 catch 。

- **重试在方法内部完成**： RetryTemplate 只重试 TransientDataAccessException （及以它为 cause 的异 常）， userId 为空这类数据错误第一次失败就进入死信。重试期间消息保持 Unacked，不会被投递给别 人。
- **重复也要 ack**： addForPaidOrder 返回 false 表示重复消息，此时 ack 才能让 Broker 删除它；如果不

### ack，它会在下次重连时再来一次。

### 用 Mockito 模拟 Channel ，可以不依赖 Broker 验证每一个分支发出的确认（47.4 节的预防措施）：

**src/test/java/com/example/minimall/mq/PointsListenerTest.java（节选）** **Java**

@BeforeEach void setUp() {

 pointsService = mock(PointsService.class); channel = mock(Channel.class);

 _// 使用与生产相同的重试配置：最多 3 次，间隔 1 秒、2 秒_ listener = new PointsListener(pointsService, objectMapper,

 new ConsumerRetryConfig().pointsRetryTemplate()); }

@Test void transientErrorExhaustsRetriesThenGoesToDeadLetter() throws Exception {

 when(pointsService.addForPaidOrder(eq("m-1"), any())) .thenThrow(new CannotAcquireLockException("Lock wait timeout exceeded"));

 listener.onOrderPaid(message("m-1", validJson()), channel);

 verify(pointsService, times(3)).addForPaidOrder(eq("m-1"), any()); verify(channel).basicNack(TAG, false, false);

 verify(channel, never()).basicAck(anyLong(), anyBoolean());

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

}

@Test void nonRetryableErrorGoesToDeadLetterImmediately() throws Exception {

 when(pointsService.addForPaidOrder(eq("m-1"), any())) .thenThrow(new DataIntegrityViolationException("Column 'user\_id' cannot be null"));

 listener.onOrderPaid(message("m-1", validJson()), channel);

 verify(pointsService, times(1)).addForPaidOrder(eq("m-1"), any()); verify(channel).basicNack(TAG, false, false);

}

这个测试类的 6 个用例覆盖了：成功 → ack；重复 → ack；暂时性错误一次后成功 → 调用 2 次、ack；暂时 性错误耗尽 → 调用 3 次、nack；不可重试错误 → 调用 1 次、nack；消息体损坏 → 不调用服务、nack。 **真实 Broker 上的毒消息**。47.8.2 节已经实测了重复投递被去重表挡住；再用管理 API 发布一条 userId 为 null 的 order.paid 事件（ message\_id 为 poison-0001 ）。日志与队列状态（运行结果）：

01:57:23.218 ERROR \[ points-1\] PointsListener : order.paid rejected to DLQ, messageId=poison-0001, error=org.springframework.dao.DataIntegrityViolationException: ### Error updating database. Cause: java.sql.SQLIntegrityConstraintViolationException: Column 'user\_id' cannot be null

$ rabbitmqctl list\_queues -p book\_ch47 name messages\_ready messages\_unacknowledged consumers minimall.points.queue 0 0 1

minimall.points.dlq 1 0 0

DataIntegrityViolationException 不是暂时性错误，所以没有重试，直接 nack 进入死信队列。死信队列中 这条消息的 x-death 只有一项： "queue": "minimall.points.queue" 、 "reason": "rejected" 、 "routing- keys": \["order.paid"\] ，消息的 routing key 已被改写为 points.failed 。在 MySQL 中查询 consumed\_messages ， poison-0001 的记录数为 0：去重登记随着事务一起回滚了，修复数据之后重放，这条 消息还能被正常处理。

## 47.13.4 验收：单元测试与真实 Broker 上的端到端测试

**Shell**

mvn test

### 运行结果（节选）：

\[INFO\] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.minimall.exception.GlobalExceptionHandlerTest

\[INFO\] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.minimall.mq.OrderTimeoutListenerTest

\[INFO\] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.minimall.mq.OutboxRelayTest

\[INFO\] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.minimall.mq.PointsListenerTest

\[WARNING\] Tests run: 3, Failures: 0, Errors: 0, Skipped: 3 -- in com.example.minimall.RealBrokerFlowTest

\[INFO\] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.minimall.service.OrderFlowTest

\[INFO\] Tests run: 26, Failures: 0, Errors: 0, Skipped: 3 \[INFO\] BUILD SUCCESS

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

（每行中的 `Time elapsed` 已删去，长行已折行。） `GlobalExceptionHandlerTest` 确认请求本身有问题时 （参数类型错误、缺少请求头、JSON 格式错误、路径不存在、方法或 Content-Type 不支持）返回 400、 404、405、415，而不是落入兜底处理变成 500（第 35 章）。跳过的 3 个用例在 `RealBrokerFlowTest` 中， 它们连接**真实的 RabbitMQ**（数据库仍用 H2），默认关闭，用系统属性打开：

**Shell**

```
mvn test -Dtest=RealBrokerFlowTest -Drabbit.it=true
```

三个用例分别验证：未支付的订单在延迟消息到达后被取消、库存归还、事件标记为 `SENT` ；支付后积分只发 放一次，即使同一条消息被再次投递；毒消息进入死信队列， `x-first-death-reason` 为 `rejected` 。笔者在 RabbitMQ 4.1.8 上的运行结果：

```
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 22.75 s    -- in com.example.minimall.RealBrokerFlowTest
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0[INFO] BUILD SUCCESS
```

这个测试会声明本章的交换机与队列，并把支付超时设为 10 秒，运行时不要同时启动应用。第 49 章会用 Testcontainers 的 `RabbitMQContainer` 让这类测试自动启动一个临时的 RabbitMQ，不再依赖本机环境。

**阶段验收** **这条管道经得起哪些故障**

- Broker 不可用时下单：接口成功，事件留在本地消息表中按退避间隔重试，恢复后自动发送 （47.10.4）。
- 路由配置错误：事件被退回，不会标记为已发送（47.6.5）。
- 消费时数据库被锁：本地重试（共尝试 3 次），仍失败进入死信队列，修复后重放成功（47.5.4、 47.6.4）。
- 消息体有缺陷：不重试，直接进入死信队列，去重登记一起回滚（47.13.3）。
- 同一条消息投递两次：只发放一次积分，第二次照常 ack（47.8.2）。
- 超时消息早到、晚到、重复到达，或订单已支付：条件更新只在真正到期且待支付时生效（47.7、 47.13.2）。

### 47.14 本章练习

### 一、概念题

**练习 47-1**　开启了 Publisher Confirms 之后，消息仍然可能在哪些环节丢失？至少说出三种，并分别给出 对策。

**练习 47-2**　一条消息的 `ConfirmCallback` 收到了 `ack=true` ，它一定进入了某个队列吗？在 Spring AMQP 中应该怎样判断“发送成功”？

**练习 47-3**　Spring 的 `acknowledge-mode: auto` 与 AMQP 的 autoAck 有什么区别？ `auto` 模式下监听方 法抛出一个普通的 `RuntimeException` ，在没有任何其他配置时消息会怎样？

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

### 练习 47-4　比较“重新入队”“本地重试”“延迟重试队列”三种重试方式：消息在哪里、间隔与次数如 何控制、各自适合什么样的错误。

### 练习 47-5　为什么不能用“每条消息设置不同的 expiration ”在一个队列里实现任意时长的延迟？应该怎

### 样做？

## 二、代码阅读题

### 练习 47-6　某个消费者的配置与代码如下。队列 minimall.coupon.queue 是经典队列，没有配置死信交换 机。一条消息到达后，监听方法每次都抛出 IllegalStateException 。说出这条消息的完整经历和最终结局。

**YAML**

spring: rabbitmq:

 listener: simple:

 acknowledge-mode: auto retry:

 enabled: true max-attempts: 3

**Java**

@RabbitListener(queues = "minimall.coupon.queue") public void onOrderPaid(OrderPaidEvent event) {

 couponService.grant(event.userId()); _// 总是抛出 IllegalStateException_ }

### 练习 47-7　下面的手动确认代码能正常工作，但在生产环境中有一个隐患。指出它，并说明在什么情况下 会出问题。

**Java**

@RabbitListener(queues = "minimall.points.queue", ackMode = "MANUAL") public void onMessage(Message message, Channel channel) throws IOException {

 channel.basicAck(message.getMessageProperties().getDeliveryTag(), false); OrderPaidEvent event = objectMapper.readValue(message.getBody(), OrderPaidEvent.class); pointsService.addForPaidOrder(message.getMessageProperties().getMessageId(), event); }

### 练习 47-8　同事用“先查后写”实现幂等。在单线程测试中它完全正确，指出它在生产环境中的两个问

### 题。

**Java**

@Transactional public void addPoints(String messageId, OrderPaidEvent event) {

 if (consumedMessageMapper.countByMessageId(messageId) \> 0) { return; _// 处理过了_

 } pointsLedgerMapper.insert(event.userId(), event.orderNo(), points(event));

 consumedMessageMapper.insert(messageId, "points"); _// 表上没有唯一索引_ }

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

## 三、编程练习

**练习 47-9**　为 MiniMall 增加“支付成功通知”消费者的拓扑：一个 quorum 队列 minimall.notification.queue ，绑定 minimall.events 的 order.paid ；死信进入 minimall.dlx ，routing key 为 notification.failed ，再路由到 minimall.notification.dlq 。用一个 Declarables Bean 写出来。 **练习 47-10**　实现上题的消费者 NotificationListener （ auto 模式，使用全局的重试配置）与 NotificationService.notifyPaid(messageId, event) ：复用 consumed\_messages 表做去重（ consumer 为 notification ），重复消息直接返回。写出一个 H2 上的测试，证明同一个 messageId 处理两次只产生一条 通知记录。

### 练习 47-11　本地消息表会越来越大。为它增加一个清理任务：每天凌晨 3 点删除 7 天前已经 SENT 的事 件，每批最多 500 行，直到删完为止。写出 Mapper 方法与定时任务。

## 四、调试练习

### 练习 47-12　某消费者使用默认的 auto 确认模式，开发者“为了保险”又在方法里手动确认了一次。上线

### 后日志反复出现下面的错误，并且有的消息被处理了两次。分析原因并修复。

**Java**

@RabbitListener(queues = LabRabbitConfig.DOUBLE\_ACK\_QUEUE) public void doubleAck(String body, Channel channel,

 @Header(AmqpHeaders.DELIVERY\_TAG) long deliveryTag) throws IOException { log.info("double-ack received body={}, deliveryTag={}", body, deliveryTag);

 channel.basicAck(deliveryTag, false); }

### 笔者发送 2 条消息后的真实日志（节选）：

01:38:27.689 INFO \[ntContainer#4-1\] LabListeners : double-ack received body=msg-1, deliveryTag=1 01:38:27.689 INFO \[ntContainer#4-1\] LabListeners : double-ack received body=msg-2, deliveryTag=2 01:38:27.691 ERROR \[ 127.0.0.1:5672\] ingConnectionFactory : Shutdown Signal: channel error; protocol method: #method\<channel.close\>(reply-code=406, reply-text=PRECONDITION\_FAILED - unknown delivery tag 1, class-id=60, method-id=80)

01:38:28.699 WARN \[ntContainer#4-1\] ageListenerContainer : Consumer raised exception, processing can restart if the connection factory supports it

01:38:28.710 INFO \[ntContainer#4-1\] ageListenerContainer : Restarting Consumer@39f4a7c4: ... 01:38:28.718 INFO \[ntContainer#4-2\] LabListeners : double-ack received body=msg-2, deliveryTag=1

### 练习 47-13　运维把配置中的支付超时从实验用的 10 秒改回了生产的 30 分钟，重启应用。之后发现：新 订单下单 10 秒后就收到了超时消息，却没有被取消，过了 30 分钟也没有被取消。真实日志如下，分析原因 并给出修复步骤。

02:19:19.587 INFO \[ main\] ageListenerContainer : Broker not available; cannot force queue declarations during start: java.io.IOException

02:19:19.658 INFO \[ main\] MiniMallApplication : Started MiniMallApplication in 19.68 seconds

02:19:20.769 INFO \[ scheduling-1\] OutboxRelay : outbox event sent, id=16, eventId=1ec0aeb7-6f95-4687-85a6-bcaeed352042, routingKey=order.created

02:19:30.811 INFO \[ntContainer#0-1\] OrderTimeoutListener : timeout ignored (paid, cancelled or not due), orderNo=20261102021920425260537, messageId=1ec0aeb7-...

### 启动日志中更早的位置，同一条 ERROR 出现了 5 次，其中的原因是：

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战 `reply-text=PRECONDITION_FAILED - inequivalent arg 'x-message-ttl' for queue`

```
'minimall.order.delay.queue' in vhost 'book_ch47': received '1800000' but current is'10000', class-id=50, method-id=10
```

**练习 47-14**　值班同学收到积分死信队列的告警，看了一眼报错是“数据库约束错误”，以为是数据库抖 动，就把消息从死信队列取出、原样重新发布到 `minimall.events` 。两秒后告警再次出现。查看死信队列中的 消息， `x-death` 是：

**JSON**

```
[{"count": 1, "exchange": "minimall.events", "queue": "minimall.points.queue",  "reason": "rejected", "routing-keys": ["order.paid"], "time": 1793585992}]
```

重放前这条消息的 `x-death` 中 `time` 是 1793585990， `count` 同样是 1。日志中两次都是 `order.paid` `rejected to DLQ, messageId=poison-0002,`

`error=org.springframework.dao.DataIntegrityViolationException` 。请解释发生了什么，为什么 `count` 没 有变成 2，以及正确的处理流程。

### 五、实践任务

**练习 47-15**　实现一个“延迟重试队列”：积分消费失败时不在线程里等待，而是把消息 nack 到一个 TTL 为 30 秒的重试队列，30 秒后自动回到积分队列；同一条消息最多重试 3 次，之后进入死信队列。画出拓 扑，写出队列声明，并说明消费者怎样判断“这是第几次”。

**练习 47-16**　在自己的环境中（Docker 中的 RabbitMQ，vhost / ）依次复现本章的三个故障：忘记 ack 导致 Unacked 堆积（47.4.5）、异常 + 重新入队导致无限重投（47.4.6）、队列参数不一致导致 `PRECONDITION_FAILED` （47.6.5）。为每个故障写一页排查手册：现象、用哪条命令确认、根因、恢复步骤、 预防措施。

### 47.15 迷你项目：可靠的订单事件处理管道

### 需求

为 MiniMall 构建一条“丢不了、不重复、出了问题能找到”的订单事件处理管道：下单与支付成功的事件必 须可靠地送达下游；30 分钟未支付的订单自动取消并归还库存；支付成功后积分服务发放积分，同一条消息 无论投递多少次只发放一次；任何处理失败的消息最终都停在可以被人看到、可以重放的地方。

### 功能清单

1. `POST /api/orders` 下单：条件扣减库存、写订单与明细，并在同一个事务中写入 `order.created` 事件到 本地消息表。
2. `POST /api/payments/callback` 支付回调：核对金额，条件更新为 `PAID` ，同一事务中写入 `order.paid` 事件；重复回调返回 204 且不产生新事件。
3. 投递任务：每秒扫描到期的 `NEW` 事件发送到 `minimall.events` ；只有“Broker 确认且没有被退回”才标 记 `SENT` ；失败按指数退避重试，累计失败 10 次后标记 `FAILED` 。
4. 延迟取消： `order.created` 进入 TTL 为 30 分钟的延迟队列，过期后转到超时队列；超时消费者用条件更 新取消订单并归还库存。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

5. 积分发放：订阅 `order.paid` ，手动确认；暂时性数据库错误在本地最多尝试 3 次；不可重试的错误直接 进入死信队列；用去重表保证幂等。
6. 每个业务队列都是 quorum 队列，并有自己的死信队列。

### 技术要求

- Spring Boot 3.5、Spring AMQP、MyBatis、MySQL 8.4（测试可用 H2 的 MySQL 兼容模式）、

RabbitMQ 4.1。

- 发布确认使用 `correlated` 模式，开启 Returns 与 mandatory。
- 时间统一使用 UTC 并通过 `Clock` 注入；写入 `DATETIME` 前截断到秒。
- 支付超时、投递批量、确认超时、最大投递次数都可配置（ `@ConfigurationProperties` ）。

### 实现步骤提示

1. 先写拓扑（47.13.1 的图），用管理 API 或 `rabbitmqctl list_queues name type arguments` 确认队列类 型与参数。
2. 实现 `OutboxService.append` （ `Propagation.MANDATORY` ）与 `OutboxRelay` ，用 Mockito 模拟 `RabbitTemplate` 测试 ack、nack、退回、超时四种结局。
3. 实现下单、支付回调与超时取消，用可拨动的 `Clock` 测试“提前到达、正常到期、重复投递、已支付”

四种情况。

4. 实现积分消费者，用 Mockito 模拟 `Channel` 测试每个分支发出的确认。
5. 在真实 RabbitMQ 上把支付超时临时改为 10 秒（先删除旧的延迟队列），走一遍下单不支付、下单后支 付、重复投递、毒消息四条路径。

### 验收标准

- `mvn test` 全部通过，至少覆盖：事件随业务回滚、事务外写事件被拒绝、超时取消幂等、重复回调只写 一个事件、积分只发一次、去重记录随失败回滚、投递任务的各种结局、积分消费者的各个确认分支。
- 在真实 Broker 上：未支付订单在 TTL 后被取消且库存归还；同一条 `order.paid` 投递两次只产生一条积 分流水；毒消息出现在 `minimall.points.dlq` ， `x-death` 的 `reason` 为 `rejected` 。
- 把 RabbitMQ 端口指向一个不存在的端口后下单，接口仍返回 201；恢复后事件自动发出。
- 管理界面中，所有业务队列在正常运行时 `messages_unacknowledged` 不会持续增长。

### 扩展挑战

1. 实现一个带发布确认的死信重放接口 `POST /admin/dlq/{queue}/replay?max=10` ：逐条取出、按原

routing key 发布、确认后再删除，并记录重放日志。

2. 把积分消费者的本地重试改成练习 47-15 的延迟重试队列，对比两种方式在“下游长时间不可用”时的表

现。

3. 部署两个应用实例，用 `SELECT ... FOR UPDATE SKIP LOCKED` 或 ShedLock 让投递任务不重复发送，并用

测试证明。

4. 用第 49 章的 Testcontainers 改写 `RealBrokerFlowTest` ，让它在任何有 Docker 的机器上都能运行。

参考实现见 配套源码/章节示例`/ch47-rabbitmq-reliability/` （扩展挑战留给你自己完成）。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

### 47.16 面试题

### 初级 Beginner

**Q1. RabbitMQ 如何保证消息不丢失？** **参考答案：** 按消息经过的三段分别保证，任何一段缺失，整体就退化为“尽力而为”。① 生产者到 Broker： 开启 Publisher Confirms（ `publisher-confirm-type: correlated` ），收到 ack 才算 Broker 接管；开启 Returns 与 mandatory，路由不到队列的消息会被退回而不是静默丢弃；判断成功的条件是“ack 且没有被 退回”，失败要重试或落库补偿。如果“数据库提交”与“发送消息”必须一致，用本地消息表 （Outbox）：消息随业务数据在同一个事务中写入，由投递任务发送并在确认后标记。② Broker 内部：交 换机、队列 durable，消息 persistent；RabbitMQ 4 中业务队列使用 quorum 队列，在多个节点间复制； 配置死信交换机，让过期、被拒绝、超过投递上限的消息有去处。③ Broker 到消费者：不用自动确认，用 Spring 的 `auto` 或 `manual` ，处理成功后才 ack；失败先本地重试，耗尽后进入死信队列；死信队列要告警、 排查、修复后重放。最后，因为“不丢”的代价是“可能重复”，消费者必须幂等。

**考察点：** 能否按链路完整地分段回答，而不是只说“开启确认”；是否知道 Returns、Outbox、quorum 队 列与幂等这几个容易遗漏的环节。

**Q2. 什么是死信队列？消息在什么情况下会成为死信？** **参考答案：** 死信是 Broker 不再按正常流程处理的消息。给队列配置 `x-dead-letter-exchange` （可选 `x-` `dead-letter-routing-key` ）后，这些消息会被转发到死信交换机，再路由到死信队列。四种原因：被消费者 拒绝且不重新入队（ `rejected` ）、TTL 过期（ `expired` ）、队列超过长度上限被挤出（ `maxlen` ）、quorum 队列中投递次数超过上限（ `delivery_limit` ，RabbitMQ 4.x 默认 20 次）。消息头 `x-death` 记录了每一次 “死亡”的队列、原因、次数与时间。没有配置死信交换机时，这些消息会被直接丢弃。 **考察点：** 四种来源是否说全；是否知道 `x-death` 的用途；是否意识到“不配置死信就会静默丢失”。

**Q3. Spring AMQP 的 acknowledge-mode 有哪几种？auto 模式下监听方法抛出异常会怎样？** **参考答案：** 三种： `none` 对应 AMQP 的 autoAck，消息投递即删除，消费失败就丢； `auto` （默认）由容器 在方法正常返回后 ack、抛出异常后 reject； `manual` 由业务代码通过 `Channel` 调用

`basicAck` / `basicNack` / `basicReject` 。 `auto` 模式下抛出普通异常时，是否重新入队取决于 `default-requeue-` `rejected` ，它的默认值是 `true` ，于是没有重试配置时会无限重投； `AmqpRejectAndDontRequeueException` 与 消息转换失败等致命错误总是不重新入队。生产环境通常配置本地重试 + `default-requeue-rejected: false` + 死信交换机。

**考察点：** 能否区分 Spring 的 auto 与 AMQP 的 autoAck；是否知道默认重新入队的陷阱。

**Q4. durable、persistent 和 quorum 队列分别保证什么？** **参考答案：** durable 交换机与队列在 Broker 重启后仍然存在；persistent 消息（ `delivery_mode=2` ）会写入 磁盘，重启后仍然存在——三者缺一不可，Spring AMQP 的默认值都是持久化。它们只解决“重启”，不解 决“节点损坏”。quorum 队列基于 Raft 在多个节点间复制，多数副本写入后才确认，3 个节点可容忍 1 个

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

故障；它只能是 durable 的，不支持 exclusive/auto-delete，并提供投递次数上限。RabbitMQ 4.0 移除了 经典镜像队列，需要复制的业务队列应使用 quorum 队列。

**考察点：** 是否理解持久化与复制的区别；是否了解 RabbitMQ 4 的队列类型变化。

### 中级 Intermediate

**Q5. 消息重复消费怎么办？** **参考答案：** 先接受“重复不可避免”：可靠投递的语义是至少一次，ack 丢失、消费者重启、本地重试、生 产者重发、死信重放都会产生重复。解决办法是让消费者幂等，常用四种：① 消费去重表：以 `(messageId,` `consumer)` 建唯一索引，登记与业务写入放在同一个本地事务中，重复消息在登记时就撞上唯一约束；② 状 态机条件更新： `UPDATE ... WHERE status = 'PENDING_PAYMENT'` ，重复执行影响 0 行，视为成功；③ 业务唯 一约束：积分流水的订单号、支付流水号唯一；④ Redis `SET NX EX` ：快，但与数据库不在同一个事务里，适 合重复只是浪费的场景。不要用“先查后写”，并发时两个线程都会查到“没有”。重复的消息照常 ack，否 则它会再来。

**考察点：** 是否理解重复的根源；方案是否落到数据库层面的原子性；是否注意到去重记录与业务写入的事务 边界。

**Q6. Publisher Confirms 和 Returns 有什么区别？一条消息 ack 了，就一定进入队列了吗？** **参考答案：** Confirm 回答“Broker 收没收到”：ack 表示 Broker 已接管（持久化消息已写入队列存储， quorum 队列已被多数副本写入），nack 表示 Broker 无法处理（例如队列满且 `reject-publish` ）。Return 回答“有没有队列要它”：带 mandatory 发布、交换机找不到匹配的队列时，消息被 `basic.return` 退回 （312 NO\_ROUTE）。不一定进入了队列：无法路由的消息会**先被退回、再被 ack**，因为对 Broker 来说它 已经处理完了。所以判断成功要同时检查“ack 且没有被退回”，在 Spring 中就是 `CorrelationData` 的 `Future` 返回 ack 且 `getReturned()` 为 `null` 。

**考察点：** 是否真正做过实验；是否知道退回与确认的先后关系。

**Q7. 怎样用 RabbitMQ 实现延迟消息？TTL + 死信方案有什么问题？** **参考答案：** 不装插件时用 TTL + 死信：声明一个没有消费者的延迟队列，设置 `x-message-ttl` 和死信交换 机，消息过期后被转发给真正的消费者。问题有三：一是 RabbitMQ 只检查队头消息是否过期，每条消息 TTL 不同时会队头阻塞，所以一个队列只适合一种固定延迟，多种延迟就用多个队列；二是队列参数创建后不 能修改，改 TTL 要删除重建，否则启动时 `PRECONDITION_FAILED` ；三是延迟从发送时刻算起，生产者发送晚 了，处理也会晚。另一种是社区插件 `rabbitmq_delayed_message_exchange` ，消息头 `x-delay` 指定延迟，支 持任意时长，但需要在每个节点安装，暂存的消息不复制，大量延迟消息时性能下降。无论哪种，消费者都要 在执行时重新检查业务条件（例如订单是否真的到期且未支付）。

**考察点：** 是否知道队头阻塞与参数不可变；能否说出插件的局限；是否有“消费时再检查”的意识。

**Q8. 如何保证消息的顺序？** **参考答案：** 先确认需要的是“同一个业务对象内的顺序”，而不是全局顺序。RabbitMQ 只保证同一队列、 单一消费者时按入队顺序处理；多消费者、并发、重新入队、死信重放都会打乱顺序。做法：单队列单消费 者，或者单活跃消费者（ `x-single-active-consumer` ）在保留故障切换的同时保证同一时刻只有一个消费

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

者；吞吐量不够时按业务键分区，同一订单的事件路由到同一个队列；更好的办法是让消费者不依赖顺序，用 版本号或状态机条件更新丢弃过时的事件。

**考察点：** 是否理解顺序与并行度的取舍；是否知道单活跃消费者；是否会从业务建模上消除对顺序的依赖。

### 实践 Practical

**Q9. 消费失败时，你会怎样设计重试？** **参考答案：** 先区分错误类型：暂时性错误（锁等待超时、网络、下游超时）值得重试，数据错误与代码缺陷 不值得。暂时性错误用本地重试：3 次左右，指数退避，总时长控制在几秒内（Spring Boot 3.5 的 `listener.simple.retry.*` ，Boot 4 中 `max-attempts` 改名为 `max-retries` ，语义变成“额外重试次数”）； 按异常类型分类可以用 `RabbitRetryTemplateCustomizer` 配置 `SimpleRetryPolicy` 。重试耗尽由 `RejectAndDontRequeueRecoverer` 拒绝且不重新入队，进入死信队列；需要等待几分钟才能恢复的故障，用 TTL 重试队列代替线程内等待。绝不能让失败的消息无条件重新入队。另外，重试的前提是消费者幂等，因为 上一次尝试可能已经产生了部分副作用。

**考察点：** 是否有错误分类的意识；是否了解本地重试的代价（占用线程）；是否知道版本差异。

**Q10. 如何保证“数据库操作”和“发送消息”的一致性？** **参考答案：** 两者无法放进同一个原子操作。在事务中发送，回滚后消息无法撤回；提交后发送 （ `@TransactionalEventListener(AFTER_COMMIT)` ），提交与发送之间进程崩溃或 Broker 不可用，消息就丢 了；RabbitMQ 事务或与数据库事务同步只是尽力而为。标准答案是本地消息表（Outbox）：在业务事务中 把待发送的事件写入同一个库的 `outbox_events` 表，与业务数据同生共死；后台投递任务扫描 `NEW` 的事件发 送，收到 Broker 的确认（且没有被退回）后标记 `SENT` ，失败按退避间隔重试，超过次数标记 `FAILED` 告 警。它提供的是至少一次，所以消费者必须幂等。多实例部署时用分布式锁或 `SKIP LOCKED` 避免重复投递， `SENT` 的数据定期清理。

**考察点：** 能否说清双写问题的每一种错误写法；Outbox 的实现细节与代价。

**Q11. 用户投诉“支付成功了，积分没到账”，你怎样排查消息是不是丢了？** **参考答案：** 沿着消息的链路逐段确认：① 本地消息表：这笔订单有没有 `order.paid` 事件，状态是 `NEW` 、 `SENT` 还是 `FAILED` ， `last_error` 是什么（退回、连接失败、确认超时）；② 用 `event_id` 作为 `messageId` 搜索日志：投递任务何时发送、是否被退回；③ Broker：积分队列与它的死信队列中有没有积压 （ `rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers` ），消费者是否在 线，绑定是否存在（ `list_bindings` ）；④ 死信队列中如果有这条消息，看 `x-death` 的原因与来源队列；⑤ 消费者日志中按 `messageId` 查找处理结果，是被当作重复跳过、重试耗尽还是从未收到；⑥ 去重表中有没有 这个 `messageId` 的记录。定位到环节后再修复并重放或补发。

**考察点：** 是否有端到端的排查思路；是否知道 messageId 贯穿全链路的价值；是否会用 Broker 的命令确认 队列与绑定状态。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

### 场景 Scenario

**Q12. 线上一个队列积压了几百万条消息，你怎么处理？** **参考答案：** 先确认是真积压还是假积压：消费者数为 0、Unacked 等于 prefetch 却不再变化，说明消费者 挂了或卡住了，要先恢复消费者而不是扩容。真积压时：① 定位消费变慢的根因（慢 SQL、下游接口超时、 重试占线程、毒消息循环），不解决根因，扩容只会把数据库压垮；② 根因解决后扩容消费者：增加 `concurrency` 、增加实例，适当调整 prefetch；③ 能批量处理的开启批量消费，配合批量写库；④ 积压量巨 大时，临时增加一个“搬运”消费者，把消息快速分流到多个临时队列，再用更多实例并行消费；⑤ 对可以 丢弃的过时消息设置 TTL 或直接清理；⑥ 关注 Broker 的内存与磁盘水位，防止触发流控阻塞所有生产者。 事后补充监控告警（队列深度、消费速率），做容量评估与压测。扩容会破坏顺序，消费者也必须幂等，因为 扩容与重启期间会出现重复投递。

**考察点：** 是否先排除假积压；是否先找根因再扩容；是否考虑顺序、幂等与 Broker 的自我保护。

**Q13. 订单 30 分钟未支付自动取消。用户在第 29 分 59 秒支付成功，几乎同时超时消息到达，怎样保证不** **出错？**

**参考答案：** 把冲突交给数据库裁决。支付回调执行 `UPDATE orders SET status = 'PAID' ... WHERE id = ?` `AND status = 'PENDING_PAYMENT'` ，超时取消执行 `UPDATE orders SET status = 'CANCELLED' ... WHERE id =` ` ? AND status = 'PENDING_PAYMENT' AND created_at <=  `截止时间 。两条语句作用于同一行，InnoDB 的行锁 让它们串行执行，只有先执行的那一条影响 1 行：支付先到，订单变成 `PAID` ，取消影响 0 行，消费者记录 后 ack；取消先到，订单变成 `CANCELLED` 并归还库存，支付回调影响 0 行，返回 204 并触发退款和告警（第 57 章）。超时判断以数据库中的 `created_at` 为准，而不是以“消息到了”为准，这样消息早到也不会误取 消；归还库存只在取消成功时执行，所以重复的超时消息不会多还库存。

**考察点：** 是否用条件更新而不是“先查再改”；是否考虑了消息早到、重复与退款。

**Q14. 线上一个正在使用的队列需要增加死信交换机（或修改 TTL），你会怎么做？** **参考答案：** 队列参数在第一次声明时就固定了，用新参数重新声明会得到 `PRECONDITION_FAILED -` `inequivalent arg` ，而且 Spring 的这一轮声明会就此中止，所有绑定都没有创建（绑定排在队列之后声 明）。可选的做法：① 改用 policy 设置死信交换机与 TTL（ `rabbitmqctl set_policy ... --apply-to` `queues` ），对已存在的队列立即生效，不需要重建，这是首选；② 新建一个带版本号的队列（ `...v2` ），绑 定到同一个交换机，部署新版本消费新队列，旧队列消费完后解绑删除；③ 停机窗口内先把旧队列中的消息 消费或转移掉，删除队列后由新版本重新声明。无论哪种，都要把“队列参数变更”写进发布流程，并在启动 日志出现 `PRECONDITION_FAILED` 时视为发布失败。

**考察点：** 是否知道参数不可变及其连锁后果；是否了解 policy 的价值；是否有不停机迁移的思路。

### 47.17 本章小结

**可靠性是端到端的一条链**。消息要经过“生产者到 Broker、Broker 内部、Broker 到消费者”三段，每段 都有自己的丢失方式：Publisher Confirms + Returns 管第一段，durable + persistent + quorum 队列 + 死信管第二段，正确的确认、重试与死信管第三段；数据库提交与发送之间的窗口用本地消息表封住。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

- **ack 不等于进入了队列**。无法路由的 mandatory 消息先被退回、再被 ack；判断发送成功要看“ack 且 没有被退回”。nack 来自 Broker 无法处理（如 `reject-publish` ），通道因 404 关闭时 Spring 也会以 `ack=false` 回调。
- **RabbitMQ 4 的 quorum 队列**通过 Raft 复制，只能 durable，并默认在投递失败超过 20 次后（实测共 投递 21 次）把消息丢弃或送进死信——没有死信交换机时会静默消失。
- **Spring 的 auto 不是 AMQP 的 autoAck**。auto 模式下普通异常默认重新入队，什么都不配置就会无限 重投；manual 模式下容器不会替你确认，抛出异常的消息会卡在 Unacked，忘记 ack 的消息会占满 prefetch。
- **重试只针对暂时性错误**：本地重试几次、指数退避，耗尽后 `RejectAndDontRequeueRecoverer` 拒绝且不重 新入队，进入死信队列。Boot 4 中 `max-attempts` 改名为 `max-retries` ，语义变为“额外重试次数”。
- **死信队列是需要关闭的工单**：读 `x-death` 判断死因与来源，修复后重放；队列参数创建后不可修改，改动 要走 policy、换队列名或删除重建。
- **TTL + 死信实现固定时长的延迟**，per-message TTL 会队头阻塞；最终是否执行由数据库中的业务状态 决定，消息只是提醒。
- **至少一次 + 幂等 = 效果上的恰好一次**：去重表唯一索引（与业务同事务）、状态机条件更新、业务唯一 约束、Redis `SET NX EX` （不在同一事务，慎用）。
- 顺序、积压、失败分类都没有万能开关：能不依赖顺序就不依赖；积压先找根因再扩容；每条消息都必须 有明确的结局。

**知识连接** **本章知识的后续应用**

- 第 48、49 章：用 JUnit 5、Mockito 与 Testcontainers（ `RabbitMQContainer` ）测试本章的消费者 与投递任务。
- 第 51 章：用 Docker Compose 编排 MySQL 与 RabbitMQ，并配置健康检查。
- 第 54 章：Prometheus 指标与告警规则，可以用来为队列深度、Unacked 数量与死信队列告警 （这些队列指标由 RabbitMQ 自带的 Prometheus 插件提供）。
- 第 57 章：幂等设计、定时任务兜底与分布式锁（投递任务的多实例问题）。
- 第 58 章：微服务中的分布式事务，Outbox 与 Saga 的配合。
- 第 60 章：秒杀系统中用消息队列削峰。
- 第 64 章：LearnHub 的事件、延迟取消、死信与幂等消费，是本章知识在另一个领域的完整应用。

### 47.18 掌握检查清单（Mastery Checklist）

我能不看资料画出消息的三段旅程，并在每一段标出至少两种丢失方式与对应的对策。 我能配置 Publisher Confirms 与 Returns，并用 `CorrelationData` 判断一条消息是 ack、nack 还是

“被退回却 ack”。 我能解释 durable、persistent、quorum 队列各自解决的问题，并用 `rabbitmqctl` 或管理 API 确认一

个队列的类型、参数与投递上限。 我能说出 none、auto、manual 三种确认模式在成功、抛异常、忘记确认时的行为，并能从

`messages_unacknowledged` 与 prefetch 的关系判断消费者是否忘记了 ack。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

我能配置本地重试与死信交换机，从日志的时间戳中读出每次重试的间隔，并解释重试耗尽后消息为什么 会进入死信队列。

我能读懂 `x-death` ，并按“告警、排查、修复、重放”的流程处理一条死信。 我能独立排查 `PRECONDITION_FAILED - inequivalent arg` ，说出它的连锁后果，并给出不丢消息的迁移方

案。 我能用 TTL + 死信实现订单超时取消，用可控的 `Clock` 测试“提前到达、到期、重复投递、已支付”四

种情况。 我能说出至少五种产生重复消息的原因，并为“加积分”这样的非幂等操作实现基于唯一索引的去重。 我能实现本地消息表与投递任务，解释它为什么只能提供至少一次，以及多实例部署时要注意什么。 我能面对“消息积压”先区分真假积压，再给出按优先级排列的处理步骤。

### 47.19 练习答案与解析

**练习 47-1 解答**　发布确认只覆盖“Broker 有没有接管”，下面这些环节它管不到：① **路由失败**：路由不到 任何队列的消息照样 ack，要开启 Returns 与 mandatory，并把“被退回”当作失败；② **提交后、发送前**： 事务提交之后进程崩溃或 Broker 不可用，消息根本没有发出，要用本地消息表；③ **Broker 内部**：非持久化 的队列或消息在重启后丢失、单节点磁盘损坏，要 durable + persistent + quorum 队列；④ **消费端**：自动 确认（Spring 的 `none` ）或“先 ack 后处理”，处理失败就丢了，要处理成功后才确认；⑤ **失败的消息被丢** **弃**：拒绝且不重新入队、TTL 过期、quorum 投递超限，而队列没有死信交换机，要为每个业务队列配置死 信；⑥ **确认结果没人处理**：只在回调里打日志，nack 的消息并没有被重发，要重试或落库补偿。 **练习 47-2 解答**　不一定。带 mandatory 发布的消息路由不到任何队列时，Broker 先发 `basic.return` （312 NO\_ROUTE）再发 `basic.ack` ——47.2.3 节的 c-2 就是 `"ack":true,"returned":"312 NO_ROUTE"` ； 不带 mandatory 时，它会被直接丢弃，同样 ack。所以 ack 只表示“Broker 处理完了这条消息”。Spring AMQP 中判断成功的条件是： `CorrelationData.getFuture()` 返回的 `Confirm.isAck()` 为 `true` ，并且 `getReturned()` 为 `null` （Broker 保证退回先于确认到达，Spring 在完成 `Future` 之前就设置好了它）。 **练习 47-3 解答**　AMQP 的 autoAck（Spring 中对应 `none` ）表示 Broker 发出消息就认为它被确认了，立 即删除；Spring 的 `auto` 仍然要求确认（ `list_consumers` 中 `ack_required` 为 `true` ），只是由容器在方法 返回后发送 ack、抛出异常后发送 reject。没有其他配置时， `default-requeue-rejected` 采用容器的默认值 `true` ，普通异常导致 reject 并重新入队，消息立即被再次投递：47.4.6 节的经典队列在 5.3 秒内投递了 3,709 次；quorum 队列在第 21 次投递后，因为没有死信交换机，消息被丢弃。

**练习 47-4 解答**　**重新入队**：消息回到 Broker 立即重投，没有间隔，经典队列没有次数上限，只适合“换一 个消费者也许就好了”的极少数情况，一般不要使用。**本地重试**：消息留在消费者手里（Unacked），在线 程内按退避间隔重试，次数与间隔可配置，耗尽后交给 `MessageRecoverer` ；适合秒级就能恢复的暂时性错 误，代价是重试期间占用线程。**延迟重试队列**：失败时把消息 nack 到一个带 TTL 的重试队列，过期后回到 原队列，次数可以从 `x-death` 的 `count` 得到；不占用线程，适合需要等待几十秒到几分钟才可能恢复的错误 （下游限流、维护），代价是拓扑更复杂、处理顺序被打乱（练习 47-15）。

**练习 47-5 解答**　RabbitMQ 只在消息到达队头时检查它是否过期。47.7.4 节的实验中，先发布的 A（10 秒）挡住了后发布的 B（2 秒），B 在第 10 秒才和 A 一起成为死信，经典队列与 quorum 队列都是如此。 所以 per-message TTL 只适合“同一个队列中所有消息的 TTL 相同”的情况。需要多种固定延迟时，为每种

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

时长建一个队列（5 秒、30 秒、5 分钟……）；需要任意延迟时，考虑延迟插件（注意 47.7.5 节的局限）， 或者用数据库 + 定时任务、Redis ZSet 实现。

**练习 47-6 解答**　① 第一次调用抛出异常，重试拦截器在消费者线程内等待 1 秒后再试（ `multiplier` 默认 为 1，所以两次间隔都是 1 秒），共调用 3 次；② 第 3 次失败后，默认的 `RejectAndDontRequeueRecoverer` 打印 `Retries exhausted` 警告，并抛出以 `AmqpRejectAndDontRequeueException` 为 cause 的异常（47.5.3 节）；③ 容器在 cause 链中找到它，据此 reject 且不重新入队——这个异常不受 `default-requeue-` `rejected` 的影响；④ 队列没有死信交换机，**消息被 Broker 直接丢弃**。唯一的痕迹是那条 WARN 日志，发 券就这样悄悄丢了。修复：为队列配置死信交换机与 DLQ（经典队列不能改参数，要按练习 47-13、Q14 的 方法迁移，顺便改成 quorum 队列），为 DLQ 配置告警；如果 `IllegalStateException` 代表的是业务上 “不需要发券”，应该在业务代码中判断并正常返回，而不是抛异常。

**练习 47-7 解答**　它在处理**之前**就 ack 了。之后只要反序列化失败、 `addForPaidOrder` 抛出异常、或者进程 在处理途中崩溃，Broker 都已经删除了这条消息，积分永远不会发放，也不会进入死信队列。正确的顺序是 先处理、成功后再 ack，失败时 nack 进入死信（47.4.4 节的骨架）。另外，manual 模式下方法抛出的异常 不会触发容器的 nack，所以 `catch` 分支必须自己调用 `basicNack` 。

**练习 47-8 解答**　① **并发下失效**：同一条消息的两次投递被两个线程（或两个实例）同时处理，两个事务都 执行 `countByMessageId` ，都读到 0（对方的插入还没有提交，普通的 `SELECT` 看不到），于是都发放了积 分。② **没有唯一索引，就没有最终的裁判**：即使把查询改成 `SELECT ... FOR UPDATE` ，记录不存在时锁住的 是间隙，两个事务随后的插入还可能互相等待而死锁（第 23 章 23.10.4 节）。正确写法是给 `(message_id,` `consumer)` 建唯一索引，**先插入登记、再写业务数据**，捕获 `DuplicateKeyException` 视为重复（47.8.2 节）；数据库会让并发的第二个插入等待第一个事务的结果，保证只有一个成功。

**练习 47-9 解答**　

**Java**

```
@Bean
public Declarables notificationTopology(TopicExchange eventsExchange,
                                        DirectExchange deadLetterExchange) {    Queue queue = QueueBuilder.durable("minimall.notification.queue")
            .quorum()
            .deadLetterExchange(RabbitMqConfig.DEAD_LETTER_EXCHANGE)
            .deadLetterRoutingKey("notification.failed")            .build();
    Queue dlq = QueueBuilder.durable("minimall.notification.dlq").quorum().build();    return new Declarables(queue, dlq,
            BindingBuilder.bind(queue).to(eventsExchange).with(OrderPaidEvent.ROUTING_KEY),            BindingBuilder.bind(dlq).to(deadLetterExchange).with("notification.failed"));}
```

同一个 `order.paid` 事件会被复制到积分队列与通知队列，两个消费者互不影响。注意：如果第 46 章已经创 建过没有死信参数的 `minimall.notification.queue` ，启动时会遇到 47.6.5 节的 `PRECONDITION_FAILED` ，先 按那里的方法处理旧队列。

**练习 47-10 解答**　思路与积分服务相同，只是 `consumer` 不同，所以同一条 `order.paid` 消息可以被积分和 通知各处理一次（关键部分，假设已有 `notifications` 表与对应的 Mapper）：

**Java**

```
@Transactional
public boolean notifyPaid(String messageId, OrderPaidEvent event) {
```

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

 try { consumedMessageMapper.insert(messageId, "notification");

 } catch (DuplicateKeyException ex) { return false; _// 重复消息_

 } notificationMapper.insert(event.userId(), "订单 " + event.orderNo() + " 支付成功"); return true;

}

@RabbitListener(queues = "minimall.notification.queue") _// auto 模式 + 全局重试_ public void onOrderPaid(OrderPaidEvent event,

 @Header(AmqpHeaders.MESSAGE\_ID) String messageId) { notificationService.notifyPaid(messageId, event);

}

测试（沿用 OrderFlowTest 的 H2 环境）：调用两次 notifyPaid("m-1", event) ，断言第一次返回 true 、 第二次返回 false ， notifications 表中只有 1 行， consumed\_messages 中 consumer = 'notification' 的 记录只有 1 行。再用同一个 messageId 调用 pointsService.addForPaidOrder ，断言它返回 true ——证明 consumer 列让两个消费者互不干扰。

### 练习 47-11 解答　MySQL 支持带 LIMIT 的 DELETE ，分批删除可以避免一次删除大量行造成的长事务与锁 （第 23 章）：

**Java**

@Delete(""" DELETE FROM outbox\_events

 WHERE status = 'SENT' AND sent\_at \< #{before} LIMIT #{limit}""")

int deleteSentBefore(@Param("before") LocalDateTime before, @Param("limit") int limit);

**Java**

@Scheduled(cron = "0 0 3 \* \* \*", zone = "UTC") public void purgeSentEvents() {

 LocalDateTime before = Times.nowSeconds(clock).minusDays(7); int deleted;

 do { deleted = outboxMapper.deleteSentBefore(before, 500); _// 每批一个短事务_

 } while (deleted == 500); }

### 为这条查询加一个 (status, sent\_at) 索引，否则每批都要扫描全表。多实例部署时，清理任务同样只需要

### 一个实例执行（ShedLock，第 57 章）；即使重复执行也无害，因为删除条件是幂等的。

**练习 47-12 解答**　**根本原因**： auto 模式下，容器会在方法返回后自动发送 ack。方法里又手动 ack 了一 次，同一个 deliveryTag 被确认两次，Broker 以 406 PRECONDITION\_FAILED - unknown delivery tag 1 关闭 了通道。msg-2 已经投递到这个通道上，通道一关闭，它的确认（手动的和容器的）都不再被 Broker 接受， 它回到队列，在新通道上以 deliveryTag=1 再次投递——日志最后一行就是 msg-2 被**第二次**处理。**排查要** **点**： unknown delivery tag 几乎总是“确认了两次”或“在另一个通道上确认”；看监听器的确认模式与代 码里有没有手动 ack。**修复**：二选一——删掉手动的 basicAck ，使用 auto ；或者声明 ackMode = "MANUAL" ，由代码确认且只确认一次。**预防**：团队约定每个监听器的确认模式，manual 监听器必须有覆盖每 个分支的 Mockito 测试（47.13.3 节）。

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

**练习 47-13 解答**　**根本原因**：延迟队列是在 10 秒的实验配置下创建的，队列参数不能修改，应用以 1800000 毫秒重新声明时被拒绝（ `inequivalent arg 'x-message-ttl'` ），启动时花了将近 20 秒重试声明 后放弃，旧队列保持 10 秒的 TTL。于是超时消息 10 秒就到了，消费者计算截止时间“当前时间减 30 分 钟”， `created_at <= deadline` 不成立，条件更新影响 0 行——这是 47.7 节特意设计的保护：**消息早到时** **绝不误取消**。但之后不会再有第二条超时消息，这笔订单会一直停留在 `PENDING_PAYMENT` （笔者在一分钟后查 询，订单 31 仍是待支付）。**修复步骤**：① 停止应用；② 删除旧的延迟队列（其中的消息都是“早到”的提 醒，可以丢弃）；③ 启动新版本，延迟队列以 30 分钟重新创建；④ 为在此期间下单、仍未支付的订单补发 超时事件（例如为它们写入新的 `order.created` 事件到本地消息表），或者依靠定时扫描兜底（第 57 章）。**预防**：TTL 用 policy 设置；修改延迟时长时换一个队列名并行过渡；启动日志出现 `PRECONDITION_FAILED` 即视为发布失败。

**练习 47-14 解答**　**发生了什么**：死信的原因是“数据库约束错误”（ `DataIntegrityViolationException` ， 消息中的 `userId` 为空），这是数据错误而不是暂时性故障，原样重放只会再失败一次，所以两秒后它又回到 了死信队列。**为什么 count 还是 1**：笔者重放时把原来的消息头（包括 `x-death` ）原样带了回去， RabbitMQ 4.1 并没有在它的基础上累加，而是重新记录了这一次死亡，所以 `count` 仍为 1、 `time` 从 1793585990 变成了 1793585992。 `x-death` 的 `count` 只在消息于 Broker 内部的死信循环中流转时才会累 加（练习 47-15），不能用它判断“人工重放了几次”。**正确流程**：① 按 `x-death` 的 `reason` 与日志中的异 常判断死因；② 数据错误要先修复数据——找出生产者为什么发出了没有 `userId` 的事件并修复，必要时根 据订单表补全消息内容；③ 确认消费者幂等后再重放；④ 重放工具自己记录重放次数与操作人（例如写一张 重放记录表，或者加一个自定义消息头），反复失败的消息转人工处理，不要循环重放。 **练习 47-15 解答**　拓扑：积分队列的死信不再直接进 DLQ，而是先进重试队列；重试队列没有消费者，TTL 30 秒，过期后通过死信交换机回到**积分队列**（不能回到 `minimall.events` ，否则 `order.paid` 会被重新复制 给所有订阅者）：

**Java**

```
Queue points = QueueBuilder.durable(POINTS_QUEUE).quorum()
        .deadLetterExchange(DEAD_LETTER_EXCHANGE).deadLetterRoutingKey("points.retry")        .build();
Queue retry = QueueBuilder.durable("minimall.points.retry.queue").quorum()        .ttl(30_000)
        .deadLetterExchange(DEAD_LETTER_EXCHANGE).deadLetterRoutingKey("points.retry.back")        .build();
```

` //  `_绑定（_`minimall.dlx`_）：_` points.retry → retry  `_队列；_` points.retry.back →  `_积分队列_ ` // minimall.points.dlq  `_仍然存在，但只由消费者主动发送“彻底失败”的消息_

消费者失败时：从消息头 `x-death` 中找到 `queue` 为积分队列、 `reason` 为 `rejected` 的那一项，它的 `count` 就是已经失败的次数。小于 3 时 `basicNack(tag, false, false)` ，消息进入重试队列，30 秒后回来；达到 3 时，把消息发送到 `minimall.points.dlq` （带上失败原因），确认发送成功后再 `basicAck` 原消息。笔者在实 验队列上验证过这种循环：每转一圈， `x-death` 中两项的 `count` 都加 1（第二圈为 `rejected` 1 次、 `expired` 1 次，第三圈都变成 2 次）。代价：一条消息最多要 90 秒才进入 DLQ；消息回到队尾，顺序被打 乱；拓扑多了一个队列与两条绑定。

**练习 47-16 解答**　每一页排查手册可以按这个模板组织（以“忘记 ack”为例）：**现象**——消费者在线、 CPU 空闲，但队列持续增长，日志停在处理了 prefetch 条之后。**确认命令**—— `rabbitmqctl list_queues` `name messages_ready messages_unacknowledged consumers` 中 Unacked 恒等于 prefetch × 消费者数； `list_consumers ... ack_required prefetch_count` 中 `ack_required` 为 `true` 。**根因**——manual 模式下某

Java 后端开发完整自学教材 · 第三卷（下） 第 47 章 RabbitMQ 实战

个分支没有调用 `basicAck` 。**恢复步骤**——修复代码后重启消费者，Unacked 的消息会回到 Ready 并被重新 投递（确认消费者幂等）。**预防**——优先使用 auto；manual 监听器的每个分支都有测试；为 Unacked 数 量配置告警。“无限重投”的确认依据是日志中同一条消息反复出现且 `redelivered=true` 、日志量暴增，恢 复时先设置 `default-requeue-rejected: false` 与死信交换机； `PRECONDITION_FAILED` 的确认依据是启动日志 中的 406 与 `list_queues name arguments` 的对比，恢复步骤见 47.6.5 节。写手册的目的不是复述本章，而 是让你在凌晨三点被叫醒时，五分钟内知道该敲哪条命令。

## Java 后端开发完整自学教材 · 第三卷（下） Phase 6 阶段验收：中间件（Middleware）

# Phase 6 阶段验收：中间件（Middleware）

**阶段验收** **验收原则**

本阶段要证明你能判断何时该引入 Redis 与 RabbitMQ，正确实现缓存（Cache Aside、三大缓存问题 防护、一致性取舍）与分布式锁，搭建确认、重试、死信、延迟与幂等齐全的消息链路，并在中间件故 障时给出降级方案；通过标准是标为 MUST 的能力全部有证据，3 个实操任务均达到 70 分且没有触发 否决项。

## 能力清单

我能说清 Redis 为什么快、“单线程”的准确含义，以及为什么生产环境禁用 `KEYS` 。 **MUST KNOW**

我能为五种数据结构各举一个后端场景并写出命令（验证码、购物车、最新动态、标签、排行榜）。

**MUST KNOW**

我能按 业务:对象`:id` 设计 key，为每类 key 设定 TTL，并避免大 key 与热 key。 **MUST KNOW**

我能在 Spring Boot 中正确配置 Redis 序列化，解释 `\xac\xed` 开头的乱码键从何而来。 **MUST KNOW**

我能手写 Cache Aside，并用时序图说明为什么“先更新数据库，再删除缓存”。 **MUST KNOW**

我能分别用空值缓存、互斥重建、随机 TTL 应对缓存穿透、击穿与雪崩。 **MUST KNOW**

我能使用 `@Cacheable` 、 `@CacheEvict` 并配置 `RedisCacheManager` 的 TTL 与 JSON 序列化，知道它在自 调用时失效。 **MUST KNOW**

我能用 `SET NX PX` + 唯一值 + Lua 实现安全释放的分布式锁，说出锁过期与主从切换的风险，并判断何 时用数据库条件更新代替它。 **MUST KNOW**

我能说出 Redis 宕机时的降级方案（超时、降级查库并限流、熔断）。 **MUST KNOW**

我能说清 MQ 的异步、解耦、削峰作用与代价，并判断什么时候不该用 MQ。 **MUST KNOW**

我能画出 Exchange → Binding → Queue 模型，按场景选择 Direct、Fanout、Topic 交换机，并在 Spring Boot 中声明与收发消息。 **MUST KNOW**

我能分析消息丢失的三个环节，配置 Publisher Confirms、Returns、持久化与消费确认。 **MUST KNOW**

我能配置消费重试与死信队列，用 TTL + 死信交换机实现订单 30 分钟超时取消。 **MUST KNOW**

我能用唯一 messageId 去重表或状态机条件更新实现幂等消费。 **MUST KNOW**

我能解释 RDB 与 AOF 的区别，以及 RabbitMQ 与 Kafka 的定位差异。 **SHOULD KNOW**

我能分析消息积压的原因并给出处理办法。 **SHOULD KNOW**

## 实操验收任务

**重要说明** **验收规则**

**闭卷**：只查 Redis、RabbitMQ 与 Spring 的官方文档，不看本书正文、不复制旧代码、不用 AI 生 成代码。

Java 后端开发完整自学教材 · 第三卷（下） Phase 6 阶段验收：中间件（Middleware）

- **计时**：限时内完成且 ≥ 70 分为“通过”；超时不超过一半且 ≥ 70 分为“合格待复测”，一周后换 题重做；否则为“未通过”。
- **否决项**：出现任意一项即判为未通过。保存代码、 `redis-cli` 输出与日志。

### 任务 1　商品详情缓存与热销排行（限时 60 分钟）

1. `GET /api/products/{id}` 使用 Cache Aside：key 为 `minimall:product:{id}` ，TTL 为 30 分钟加 0～5 分钟随机值；不存在的 id 缓存空值标记 2 分钟；未命中时用 `SET minimall:lock:product:{id} <uuid>` `NX PX 10000` 互斥重建，用 Lua 脚本校验持有者后释放。
2. `PUT /api/products/{id}` 先更新数据库，再删除缓存。
3. 在 `redis-cli` 中键名与值都可读（不能出现 JDK 序列化的乱码）。
4. 订单支付后执行 `ZINCRBY minimall:rank:sales:{yyyyMMdd} {quantity} {productId}` ； `GET` `/api/products/hot?top=10` 用 `ZREVRANGE ... WITHSCORES` 返回当天热销榜。
5. 设置 `spring.data.redis.timeout=500ms` ；Redis 不可用时详情接口降级为直接查库，仍返回 200 并记录 WARN。

**验收标准**：第一次请求日志为 cache miss、第二次为 hit， `TTL` 在 1800～2100 秒之间；更新后缓存键被删 除；不存在的 id 返回 404，2 分钟内不再查库；50 个并发请求同时访问一个缓存失效的热点商品，数据库只 被查询 1 次；排行与销量一致；停止 Redis 后详情接口仍为 200。

**评分要点（满分 100）**：Cache Aside 25 分；穿透、击穿、雪崩防护 25 分；锁的正确性 15 分；序列化与 key 设计 10 分；排行榜 10 分；降级 15 分。**否决项**：代码中使用 `KEYS` ；释放锁时不校验持有者；缓存不设 TTL。

### 任务 2　订单事件、超时取消与幂等消费（限时 90 分钟）

1. 声明 Topic 交换机 `minimall.events` ；订单事务提交之后发布 `OrderCreatedEvent(eventId,` `schemaVersion, occurredAt, orderId, orderNo, userId, totalAmount)` ，路由键为 `order.created` ，并 把 `eventId` 写入消息的 `message_id` 属性。
2. 通知队列 `minimall.notification.queue` 与积分队列 `minimall.points.queue` 分别绑定该交换机，各自消 费；消息使用 JSON 转换器。
3. 开启 Publisher Confirms 与 Returns；队列持久化（推荐 quorum queue）；消费失败时最多尝试 3 次 （Spring Boot 3.5 写作 `max-attempts: 3` ，Boot 4 中改为 `max-retries: 2` ；指数退避），耗尽后进入 各自的死信队列。
4. 积分消费者在同一个事务中先向 `consumed_messages` （ `(message_id, consumer)` 唯一）插入记录、再发放 积分；重复消息撞上唯一索引后直接确认并跳过。
5. 下单时向延迟队列发送消息（TTL 30 分钟，测试环境配置为 10 秒），到期后经死信交换机进入取消队 列；消费者用 `WHERE status = 'PENDING_PAYMENT'` 条件更新取消订单并恢复库存。

**验收标准**：两个消费者各处理一次事件；在管理界面重发同一条消息，积分只增加一次；让积分消费者抛异 常，尝试 3 次后消息进入死信队列；10 秒内支付的订单不被取消，未支付的订单被取消且库存恢复；停掉消 费者再重启，期间的消息不丢失。

**评分要点（满分 100）**：事件设计与提交后发送 15 分；交换机、队列与绑定 15 分；可靠投递 20 分；重试 与死信 15 分；幂等 20 分；延迟取消 15 分。**否决项**：事务回滚后消息仍被发出并消费；异常消息被无限重

Java 后端开发完整自学教材 · 第三卷（下） Phase 6 阶段验收：中间件（Middleware）

新入队。

### 任务 3　故障演练与口述答辩（限时 30 分钟）

在运行中的系统上依次停止 Redis 与 RabbitMQ，记录各接口的行为与日志；然后录音口述三个问题，每题 不超过 3 分钟：“Redis 挂了怎么办”“消息重复消费怎么办”“缓存与数据库不一致怎么办”。 **评分要点（满分 100）**：故障现象记录 30 分；每段口述 20 分（结论先行、方案分层、讲清权衡），共 60 分；时间控制 10 分。

## 概念自测

1. Redis 是单线程的吗？怎样准确地描述它的线程模型？
2. 为什么生产环境禁用 `KEYS` ？应该用什么替代？
3. 排行榜适合用哪种数据结构？取前 10 名的命令是什么？
4. 过期键是怎样被删除的？内存达到 `maxmemory` 后会发生什么？
5. RDB 与 AOF 各有什么优缺点？
6. Cache Aside 的写操作为什么是“删除缓存”而不是“更新缓存”？为什么要先更新数据库？
7. 缓存穿透、击穿、雪崩分别是什么？各用什么办法应对？
8. 分布式锁为什么要写入唯一值并用 Lua 脚本释放？锁过期而业务还没执行完怎么办？
9. 为什么应用部署多个实例后， `synchronized` 无法防止超卖？

10. Routing Key 与 Binding Key 是什么关系？Topic 交换机中 \* 与 # 有什么区别？
11. 消息可能在哪三个环节丢失？分别靠什么手段保障？
12. 消息在哪些情况下会成为死信？
13. 为什么说消费端必须做幂等？

## 调试自测

每题先写出排查思路（可能原因 → 验证方法 → 根本原因 → 修复），再对照参考答案。

### 调试自测 1　购物车接口报 WRONGTYPE

新版本把购物车从 String（整段 JSON）改为 Hash 存储，上线后部分用户的请求失败：

### 调试自测 2　读取缓存时报 ClassCastException

`RedisTemplate<String, Object>` 的 value 序列化器配置为 `new Jackson2JsonRedisSerializer<>`

`(objectMapper, Object.class)` （ `objectMapper` 是 Spring Boot 配置好的那一个），读取代码为 `ProductResponse cached = (ProductResponse) redisTemplate.opsForValue().get(key);` ，在 IDEA 中运行 时报错：

Java 后端开发完整自学教材 · 第三卷（下） Phase 6 阶段验收：中间件（Middleware）

```
java.lang.ClassCastException: class java.util.LinkedHashMap cannot be cast to class 
com.example.minimall.dto.ProductResponse (java.util.LinkedHashMap is in module java.base of loader 'bootstrap'; com.example.minimall.dto.ProductResponse is in unnamed module of loader 'app')
```

### 调试自测 3　给队列加上死信配置后，应用启动报错

```
Shutdown Signal: channel error; protocol method: #method<channel.close>(reply-code=406, reply-
text=PRECONDITION_FAILED - inequivalent arg 'x-dead-letter-exchange' for queue 'minimall.points.queue' in vhost '/': received the value 'minimall.dlx' of type 'longstr' but current is none, class-id=50, method-id=10)
```

## 自评量表

| **能力维度** | **入门（1 分）** | **合格（2 分）** | **熟练（3 分）** |
| --- | --- | --- | --- |
| Redis 基础 | 会 SET 与 GET | 能按场景选数据结构并设计 key 与 TTL | 能解释线程模型、淘汰与持久化 |
| 缓存设计 | 知道缓存能加速 | 能实现 Cache Aside 并处理三大问题 | 能分析不一致窗口并设计降级 |
| 分布式锁 | 知道 SETNX | 能实现带唯一值与 Lua 的锁 | 能说清锁的风险并选择替代方案 |
| MQ 模型 | 知道生产者和消费者 | 能声明交换机、队列与绑定并收发 JSON | 能判断何时不用 MQ，设计事件内容 |
| 消息可靠性 | 知道 ACK | 能配置确认、重试、死信与延迟消息 | 能设计提交后发送与本地消息表 |
| 幂等与故障 | 听说过幂等 | 能实现去重表或状态机条件更新 | 能完成故障演练并清楚地讲出方案 |

### 打分方法：每个维度记 1～3 分，“合格”和“熟练”必须有证据；6 个维度都不低于 2 分即达到本阶段要 求。

## 未通过怎么办

| **常见短板** | **回到哪里** | **补救练习** |
| --- | --- | --- |
| 数据结构选错 | 第 44 章 44.5–44.10 | 用 `redis-cli` 为每种结构完成一个场景，并解释选择理由 |
| 序列化与乱码 | 第 44 章 44.15 | 分别用 JDK 与 JSON 序列化写入同一个对象，在 `redis-cli` 中对比 |
| 缓存逻辑出错 | 第 45 章 45.3–45.10 | 画出“先删缓存再更新数据库”的并发时序图，找出不一致窗口 |
| 锁写得不安全 | 第 45 章 45.11 | 模拟“锁过期后被别人获得”的场景，验证 Lua 校验的必要性 |
| 消息收不到 | 第 46 章 46.5–46.7 | 在管理界面逐一检查交换机、绑定与路由键 |
| 可靠性与幂等不完整 | 第 47 章 47.1–47.8、47.12 | 按 47.12 的失败处理决策树为每类异常写出处理方式 |

## 进入下一阶段的条件

1. 能力清单中 14 条 MUST 全部打勾，且每条都有证据。
2. 3 个实操任务均为“通过”，或“合格待复测”且已完成复测。
3. 概念自测 13 题至少答对 11 题，答错的题回到对应章节重学后重答。

Java 后端开发完整自学教材 · 第三卷（下） Phase 6 阶段验收：中间件（Middleware）

4. 调试自测 3 题都能写出完整的排查思路，自评量表中没有 1 分的维度。

**知识连接** **与 Phase 7 的知识连接**

- 缓存命中、未命中、空值、互斥重建等分支 → 第 44、45 章已经用 Mockito 替换 Redis 逐一验证 （44.16.4、45.14.3 节），第 49 章系统讲解 Mockito 的打桩、验证与“该 mock 什么”。
- 幂等消费与 ACK 分支 → 第 47 章用 mock 的 `Channel` 验证（47.13.3 节）；第 49 章讲清哪些依赖 该替换、哪些必须用真实组件。
- 真实的 Redis 与 RabbitMQ 行为 → 第 49 章 49.13 节介绍用 Testcontainers 启动真实容器做集成 测试。

用测试保护 **Phase 7 测试** 交付上线

**Phase 6 中间件** **Phase 8 运维与部署**

JUnit 5、Mockito、Spring Boot

缓存、分布式锁、可靠消息 Linux、Docker、CI/CD、监控

Test

## 参考答案

### 概念自测答案

1. 执行命令的核心逻辑是单线程的，配合 I/O 多路复用处理大量连接，避免了锁竞争；Redis 6 起可以用多 线程处理网络读写，持久化由子进程或后台线程完成。一条慢命令会阻塞所有请求。
2. `KEYS` 会遍历整个键空间，长时间阻塞主线程；用 `SCAN` 分批遍历。
3. Sorted Set， `ZREVRANGE key 0 9 WITHSCORES` 。
4. 惰性删除加定期抽样删除。达到 `maxmemory` 后按淘汰策略处理，如 `allkeys-lru` ； `noeviction` 下写命令 直接报错。
5. RDB 定期生成快照，恢复快但可能丢失最后一次快照后的数据；AOF 记录写命令，数据更完整但文件更 大、恢复更慢。生产中常用混合持久化。
6. 并发写时更新缓存容易让旧值覆盖新值，写入的值也未必会被读到；删除后由下一次读取回填。先删缓存 再更新数据库时，并发读可能在数据库更新前把旧值写回缓存。
7. 穿透是查询不存在的数据，用空值缓存、参数校验或布隆过滤器；击穿是热点 key 过期瞬间大量请求查 库，用互斥重建或逻辑过期；雪崩是大量 key 同时过期或 Redis 宕机，用随机 TTL、高可用、限流与降 级。
8. 唯一值保证只有加锁者能释放；“比较值 + 删除”必须原子执行，所以用 Lua。业务可能超过锁的有效期 时需要续期（如 Redisson 看门狗），并让业务幂等或用数据库约束兜底。
9. `synchronized` 只在单个 JVM 内互斥，多个实例的锁彼此看不见。需要数据库条件更新、唯一约束或分布 式锁。

10. 消息携带 Routing Key，绑定使用 Binding Key，Direct 与 Topic 交换机比较两者决定路由（Fanout 忽 略 Routing Key）。Topic 中 \* 匹配一个单词， # 匹配零个或多个单词。
11. 生产者到 Broker 靠 Confirms 与 Returns（加重发或落库补偿）；Broker 内部靠持久化的交换机、队列 与消息；Broker 到消费者靠处理成功后才确认。
12. 四种，对应 `x-death` 中的 `reason` ：消息被拒绝且不重新入队（ `rejected` ）；消息 TTL 过期 （ `expired` ）；队列超过长度上限，队头的旧消息被挤出（ `maxlen` ）；quorum 队列中消息的投递次数超

Java 后端开发完整自学教材 · 第三卷（下） Phase 6 阶段验收：中间件（Middleware）

过上限（ `delivery_limit` ）。

13. RabbitMQ 提供“至少一次”投递，确认丢失、重试、生产者重发都会造成重复；消费端不幂等就会重复 扣款、重复加积分。

### 调试自测答案

**调试自测 1**

**可能原因（Possible Causes）**：同一个 key 仍是旧版本写入的 String 类型，新代码却用 Hash 命令操作 它。

**排查过程（Investigation）**：执行 `TYPE minimall:cart:1001` ，返回 `string` ；对比新旧版本的写入代码，

确认数据结构变更没有配套迁移。

**根本原因（Root Cause）**：Redis 的每个 key 只有一种类型，对 String 执行 Hash 命令会报 WRONGTYPE。

**修复（Fix）**：变更数据结构时同时变更 key 名（如加上版本号 `minimall:cart:v2:1001` ），旧 key 等待过

期；或写迁移脚本用 `SCAN` 找出旧 key 转换后删除。

**预防（Prevention）**：数据结构变更视同表结构变更，必须有迁移方案；key 命名中预留版本号。

**调试自测 2**

**可能原因（Possible Causes）**：序列化后的 JSON 中没有类型信息，反序列化时只能得到通用的

`LinkedHashMap` 。

**排查过程（Investigation）**：在 `redis-cli` 中查看值，只有业务字段，没有类型信息；断点查看 `get` 的返

回值类型为 `LinkedHashMap` 。

**根本原因（Root Cause）**：构造序列化器时传入的目标类型是 `Object.class` ，Jackson 只能按 JSON 本身 的结构还原，JSON 对象变成 `LinkedHashMap` ，强制转换为 `ProductResponse` 时失败。 **修复（Fix）**：读取后用 `ObjectMapper.convertValue` 转为目标类型；或为该缓存使用指定类型的序列化器 `new Jackson2JsonRedisSerializer<>(objectMapper, ProductResponse.class)` ；或改用 `StringRedisTemplate` ，自己控制 JSON 与对象的转换。不要省略 `objectMapper` 参数：只传类型的构造器内 部用的是一个不认识 `java.time` 的 `ObjectMapper` ，写入带 `LocalDateTime createdAt` 的 `ProductResponse` 时就会抛出 `SerializationException` （Java 8 date/time type ... not supported by default）。 **预防（Prevention）**：为每类缓存明确序列化方式，并写一个“写入后读出”的测试。

**调试自测 3**

**可能原因（Possible Causes）**：队列 `minimall.points.queue` 已经以不带死信参数的方式在 Broker 上存

在，应用这次声明时带上了 `x-dead-letter-exchange` 。

**排查过程（Investigation）**：在管理界面查看该队列的 Arguments，确认没有死信参数；回复码 406 与 `inequivalent arg` 说明是声明参数不一致。

**根本原因（Root Cause）**：RabbitMQ 不允许用不同的参数重新声明同名队列，也不会自动修改已存在队列 的参数。

Java 后端开发完整自学教材 · 第三卷（下） Phase 6 阶段验收：中间件（Middleware）

**修复（Fix）**：开发环境可以先删除旧队列再重新声明；生产环境用新名称（如 `minimall.points.queue.v2` ） 声明新队列，切换消费者并处理完旧队列中的消息后再删除旧队列。死信等可变设置也可以改用 policy 配 置。

**预防（Prevention）**：把队列参数视为契约，变更时提前规划迁移步骤。

---

[^7]: 

[^8]: 

[^9]: 

[^10]: 

[^11]: 

[^12]: 

[^127]: `0.0.1:6379> CONFIG GET slowlog-log-slower-than`

[^1]: `"slowlog-log-slower-than"`

[^2]: `"10000"`

[^127]: `0.0.1:6379> SLOWLOG GET 1`

[^1]: `1) (integer) 14`

[^2]: `2) (integer) 1773540000`

[^3]: `3) (integer) 1532871`

[^4]: `4) 1) "KEYS"`

[^2]: `    2) "minimall:*" `

[^5]: `5) "172.17.0.1:52814"`

[^6]: `6) ""`

[^13]: 

[^1]: `:C 15 Mar 2026 02:00:00.000 # WARNING Memory overcommit must be enabled! Without it,` `a background save or replication may fail under low memory condition. ...`

[^1]: `:C 15 Mar 2026 02:00:00.000 # Warning: no config file specified, using the default` `config. In order to specify a config file use redis-server /path/to/redis.conf`

[^1]: `:M 15 Mar 2026 02:00:00.003 * Server initialized`

[^1]: `:M 15 Mar 2026 02:00:00.003 * Ready to accept connections tcp`

[^14]: 

[^15]: 

[^127]: `0.0.1:6379> SET minimall:product:views:15 0` `OK`

[^127]: `0.0.1:6379> GET minimall:product:views:15` `"0"`

[^127]: `0.0.1:6379> EXISTS minimall:product:views:15 minimall:product:views:999` `(integer) 1`

[^127]: `0.0.1:6379> TYPE minimall:product:views:15`

[^16]: 

[^17]: 

[^18]: 

[^127]: `0.0.1:6379> SET minimall:sms:cooldown:13800000001 1 NX EX 60` `OK`

[^127]: `0.0.1:6379> SET minimall:sms:cooldown:13800000001 1 NX EX 60` `(nil)`

[^127]: `0.0.1:6379> TTL minimall:sms:cooldown:13800000001` `(integer) 52`

[^20]: 

[^21]: 

[^127]: `0.0.1:6379> SET minimall:product:views:15 42` `OK`

[^127]: `0.0.1:6379> OBJECT ENCODING minimall:product:views:15` `"int"`

[^127]: `0.0.1:6379> SET minimall:demo:code 012345` `OK`

[^127]: `0.0.1:6379> OBJECT ENCODING minimall:demo:code` `"embstr"`

[^22]: 

[^23]: 

[^127]: `0.0.1:6379> TYPE minimall:product:15` `string`

[^26]: 

[^28]: 

[^127]: `0.0.1:6379> ZINCRBY minimall:rank:sales:20260315 2 15` `"2"`

[^127]: `0.0.1:6379> ZINCRBY minimall:rank:sales:20260315 5 10` `"5"`

[^127]: `0.0.1:6379> ZINCRBY minimall:rank:sales:20260315 1 6`

[^30]: 

[^127]: `0.0.1:6379> ZADD minimall:delay:order-cancel 1773541800123 20260315020000123456789` `(integer) 1`

[^127]: `0.0.1:6379> ZRANGE minimall:delay:order-cancel -inf 1773541801000 BYSCORE LIMIT 0 100`

[^1]: `"20260315020000123456789"`

[^127]: `0.0.1:6379> ZREM minimall:delay:order-cancel 20260315020000123456789` `(integer) 1`

[^31]: 

[^32]: 

[^33]: 

[^34]: 

[^35]: 

[^127]: `0.0.1:6379> CONFIG SET maxmemory 256mb` `OK`

[^127]: `0.0.1:6379> CONFIG SET maxmemory-policy allkeys-lru` `OK`

[^127]: `0.0.1:6379> CONFIG REWRITE` `(error) ERR The server is running without a config file`

[^36]: 

[^37]: 

[^38]: 

[^39]: 

[^40]: 

[^41]: 

[^46]: 

[^48]: 

[^50]: 

[^51]: 

[^53]: 

[^59]: 

[^62]: 

[^63]: 

[^64]: 

[^65]: 

[^66]: 

[^67]: 

[^68]: 

[^71]: 

[^72]: 

[^73]: 

[^74]: 

[^75]: 

[^76]: 

[^81]: 

[^82]: 

[^87]: 

[^89]: 

[^90]: 

[^91]: 

[^92]: 

[^93]: 

[^96]: 

[^97]: 

[^98]: 

[^99]: 

[^100]: 

[^101]: 

[^102]: 

[^104]: 

[^105]: 

[^106]: 

[^107]: 

[^109]: 

[^110]: 

[^111]: 

[^112]: 

[^113]: 

[^115]: 

[^123]: 

[^124]: 

[^125]: 

[^128]: 

[^129]: 

[^130]: 

[^131]: 

[^132]: 

[^133]: 

[^136]: 

[^137]: 

[^138]: 

[^141]: 

[^142]: 

[^143]: 

[^145]: 

[^146]: 

[^147]: 

[^148]: 

[^149]: 

[^150]: 

[^152]: 

[^154]: 

[^156]: 

[^160]: 

[^163]: 

[^167]: 

[^170]: 

[^9]: `:40:27.644  INFO [cache-evict-1] CacheBroadcastDemo - instance A evicts local cache:` `     minimall:product:15 `

[^171]: 

[^174]: 

[^175]: 

[^176]: 

[^177]: 

[^179]: 

[^180]: 

[^184]: 

[^186]: 

[^187]: 

[^188]: 

[^189]: 

[^190]: 

[^191]: 

[^192]: 

[^193]: 

[^196]: 

[^197]: 

[^198]: 

[^199]: 

[^200]: 

[^203]: 

[^204]: 

[^205]: 

[^207]: 

[^1]: `:36:42.005  INFO [ntContainer#5-1] LabListeners : forget-ack processed body=msg-10, deliveryTag=10`

[^209]: 

[^211]: 

[^212]: 

[^213]: 

[^215]: 

[^217]: 

[^221]: 

[^224]: 

[^225]: 

[^228]: 

[^229]: 

[^230]: 

[^231]: 

[^235]: 

[^236]: 

[^238]: 

[^244]: 

[^247]: 

[^248]: 

[^249]: 

[^250]: 

[^251]: 

[^252]: 

[^253]: 

[^254]: 

[^255]: 

[^257]: 

[^258]: 

[^259]: 

[^260]: 

[^127]: `0.0.1:6379> HGETALL minimall:cart:1001` `(error) WRONGTYPE Operation against a key holding the wrong kind of value`

[^261]: 

[^263]: 

[^264]: 

[^265]: 
