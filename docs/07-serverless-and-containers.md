[⬅️ 上一章：06. DNS、CDN 与异步解耦](06-dns-cdn-and-decoupling.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：08. 安全、监控、灾备与成本](08-security-monitoring-dr-cost.md)

> 🔬 **动手巩固**：学完本章后，立刻动手完成 [配套实验 5：Serverless 无服务器实战（Lambda + SQS + DynamoDB）](../labs/lab05-serverless-lambda-sqs-dynamodb.md)，亲眼见证零服务器运维的事件驱动架构！

---

# 第 7 章：无服务器架构（Lambda / API Gateway）与容器编排（ECS / Fargate / EKS）

> **SAA-C03 考纲定位**：现代云原生架构的两大王牌——**Serverless 无服务器（サーバーレス）** 与 **容器编排（コンテナオーケストレーション）**，横跨 **Domain 2（高弹性 26%）**、**Domain 3（高性能 24%）** 与 **Domain 4（成本优化 20%）**。只要题目出现「**最小化运维开销（Least Operational Overhead）**」「**按实际用量付费**」「**免管理底层 EC2 宿主机**」，答案往往就藏在本章！
>
> **日本 IT 职场现实**：如今日本东京的互联网大厂、SaaS 初创与现代化 SIer 项目中，**Spring Boot 打包 Docker 跑在 Amazon ECS Fargate 上 + 周边异步胶水逻辑用 AWS Lambda** 已经绝对取代传统 EC2 手工部署 Tomcat，成为简历上含金量最高的主流生产栈！

---

## 7.1 AWS Lambda：无服务器计算核心

**AWS Lambda** 让你只管上传业务代码（Java / Python / Node.js / Go / .NET / 自定义运行时或 Docker 镜像），完全不用创建、配置、打补丁或扩缩容任何服务器。有事件触发就执行，**没请求一分钱不花**！

### 计费模型与核心硬限制表（必背！真题快速排错神器）

- **计费方式**：按 **调用次数（Requests）** + **执行时长（毫秒级）× 分配内存（GB-Seconds）** 计费（Free Tier 永久免费每月 100 万次请求 + 40 万 GB-秒！）。

| 硬性限制项 | AWS 官方上限 | SAA-C03 必考解题直觉 |
| :--- | :--- | :--- |
| **单次最大超时（Timeout）** | **15 分钟（900 秒）** | 题目说某批处理/ETL 任务需连续跑 **30 分钟或 2 小时**？立刻**排除 Lambda**，改选 **ECS Fargate / AWS Batch / EC2**，或拆成 **Step Functions** 多步执行！ |
| **内存配置（Memory）** | **128 MB ～ 10,240 MB（10 GB）** | **CPU 算力与网络带宽随内存线性正比提升**（1,769 MB 约等于 1 颗完整 vCPU）！考题问「**Lambda 计算太慢遇到 CPU 瓶颈如何加速**」-> **直接调大 Memory**！ |
| **临时磁盘 `/tmp`** | **512 MB ～ 10 GB** | 需要处理更大文件？流式读写 **S3**，或挂载 **Amazon EFS** 持久化共享文件系统！ |
| **部署包体积** | Zip 压缩 **50 MB** / 解压 **250 MB** | 依赖超重（如机器学习模型或大型 Java 依赖）？改用 **容器镜像部署（最高支持 10 GB！）**，或把公共依赖抽成 **Lambda Layers** |
| **并发执行数（Concurrency）** | 账号默认区域上限 **1,000**（可工单提额） | 突发高并发需配 Reserved / Provisioned Concurrency |

### 三大调用模式对比（极其重要！）

| 调用模式 | 典型事件源 | 失败重试与错误处理机制 |
| :--- | :--- | :--- |
| **1. 同步调用（Synchronous）** | API Gateway、ALB、CloudFront、CLI/SDK 直接调用 | 客户端同步等待执行结果；**Lambda 不做自动重试**，由调用方自己处理重试与异常 |
| **2. 异步调用（Asynchronous）** | S3 对象上传事件、SNS、EventBridge | Lambda 先把事件放入内部队列立即返回 202；执行失败后**自动重试 2 次**（共 3 次）；**最佳实践是配置 Lambda Destinations**（可把失败或成功事件路由到 SQS/SNS/EventBridge/另一 Lambda），也可配传统 DLQ |
| **3. 事件源映射（Event Source Mapping / Poll）** | **SQS、Kinesis Data Streams、DynamoDB Streams** | 由 Lambda 服务主动**轮询拉取**一批记录（Batch）并同步触发你的函数；支持 Partial Batch Response（部分失败只重投失败的那几条，避免整批重复消费！） |

### Java 开发者专享深水区：冷启动（Cold Start）与优化

用 Java 写 Lambda 最常被面试官和真题问到的痛点就是 **冷启动（Cold Start）**——当新实例被拉起时，除了分配微虚拟机，JVM 启动与 Spring 上下文扫描可能需要数秒延迟。

- **4 大优化王牌**：
  1. **Handler 外初始化**：把 `S3Client`、数据库连接客户端等耗时对象定义为 `static` 成员变量（放在 Handler 方法之外），后续热调用（Warm Start）可直接复用！
  2. **AWS Lambda SnapStart（Java 专属加速神器！）**：发布新版本时，AWS 预先初始化你的 Java 函数并拍摄加密的内存与磁盘快照缓存起来；高并发冷启动时直接从快照恢复，**冷启动时间骤降高达 90%（降至百毫秒级），且无需像预置并发那样为闲置实例付高额待机费！**
  3. **Provisioned Concurrency（预置并发）**：提前保持指定数量的实例永远处于热机就绪状态，实现**稳定的两位数毫秒响应**（跨语言通用，支持配合 Auto Scaling 动态调整，但需按预热时长持续计费）。
  4. **精简框架**：Serverless 轻量接口优先用纯 Java / Quarkus / Micronaut 替代臃肿的全家桶 Spring Boot。

### 并发保护与 VPC 访问避坑指南（超高频！）

- **Reserved Concurrency（保留并发）**：为某个函数划定专属并发配额。它有两个作用：① 保证核心函数不被同账号其他函数抢光配额；② **充当硬性上限限流器**！例如下游 RDS 最多扛 50 个连接，给消费 Lambda 设 `Reserved Concurrency = 50`（再配合 **RDS Proxy**），就能彻底防止流量洪峰打挂数据库！

> [!CAUTION]
> **SAA-C03 经典排错陷阱：Lambda 放进 VPC 访问私有 RDS 后，突然连不上 S3 和公网第三方 API 了！**
> - 默认情况下，Lambda 运行在 AWS 托管的共享 VPC 里，天然可以访问公网和 S3/DynamoDB。
> - 一旦你为了访问**私有子网中的 RDS / ElastiCache** 而将 Lambda 关联到自己的私有 VPC（通过 Hyperplane ENI 接入私有子网），Lambda **默认没有公网 IP，会瞬间失去访问互联网以及公网 AWS 服务（如 S3、Secrets Manager）的能力！**
> - **标准解法**：
>   1. 若需要访问外网第三方 API -> 把 Lambda 放进私有子网，路由表指向公有子网中的 **NAT Gateway**；
>   2. 若只需访问 **S3 / DynamoDB** -> 直接配置免费的 **VPC Gateway Endpoint**（最安全、最省钱，不花 NAT 流量费！）；访问 Secrets Manager / SQS 等则配置 **VPC Interface Endpoint**。

---

## 7.2 Amazon API Gateway：无服务器 API 入口网关

如果说 Lambda 是无服务器后端代码，**Amazon API Gateway** 就是站在 Lambda 前面负责 HTTPS 接入、路由、鉴权、限流与文档管理的全托管大门（类比 **Spring Cloud Gateway + Nginx**）。

### 三大 API 类型对比表（必背！）

| 对比维度 | **HTTP API** | **REST API** | **WebSocket API** |
| :--- | :--- | :--- | :--- |
| **定价与延迟** | **便宜高达 70%，延迟更低！** | 较贵，但企业级功能最全 | 按连接时长与消息数计费 |
| **核心定位** | 绝大多数现代无服务器 REST 微服务代理首选 | 需要高级网关治理能力的复杂企业级 API | 双向实时持久连接（在线聊天、行情推送、多人协作） |
| **API 响应缓存（Caching）** | 不支持 | **支持**（内置 TTL 缓存减少后端 Lambda/DB 压力） | 不支持 |
| **Usage Plans + API Keys** | 不支持 | **支持**（为不同付费客户分配调用限额与配额变现！） | 不支持 |
| **AWS WAF 防护集成** | 不支持（需前置 CloudFront 绑 WAF） | **原生直接绑定 AWS WAF！** | 不支持 |
| **请求校验与 VTL 模板映射** | 简化 | **完整支持**（在网关层直接拦截非法 JSON，或无代码直写 SQS/DynamoDB！） | 支持 |
| **原生鉴权** | JWT / OIDC、IAM、Lambda Authorizer | IAM、Cognito User Pools、Lambda Authorizer、Resource Policy | IAM、Lambda Authorizer |

### 三种 Endpoint 类型与三大鉴权方案

- **三种 Endpoint 类型**：
  1. **Edge-Optimized（默认）**：流量自动经过 AWS 托管的 CloudFront 边缘节点接入，适合**全球分布客户端**。
  2. **Regional**：直接接入本 Region，适合**客户端集中在同一地区**（如纯日本用户连东京区），或希望**挂载自己精细配置的 CloudFront 分发**。
  3. **Private（私有 API）**：**仅允许通过 VPC Interface Endpoint 从指定 VPC 内部访问**（配合 Resource Policy 限制来源 VPC），彻底不暴露在公网上！考题说「构建纯公司内网 Serverless API」秒选 **Private API Gateway + Interface VPC Endpoint**！
- **三大安全鉴权方式**：
  1. **IAM 认证（SigV4 签名）**：适合 AWS 内部微服务调用、跨账号 B2B 后端调用。
  2. **Amazon Cognito User Pools**：直接验证前端传来的 Cognito JWT Token，**零代码实现 ToC 用户鉴权**！
  3. **Lambda Authorizer（原 Custom Authorizer）**：自定义一个 Lambda 验证外部 OAuth2 / SAML / 自建 JWT / Redis Session，并把生成的 IAM 策略缓存在网关层。
- **必备运维特性**：**Throttling（限流防刷）**、**Stages（dev/staging/prod 多环境阶段 + Canary 灰度发布）**、浏览器跨域需正确配置 **CORS** 响应头。

---

## 7.3 AWS Step Functions：无服务器工作流编排

当一个复杂业务（例如“电商订单履约：锁库存 -> 扣信用卡 -> 若金额超 10 万日元挂起等待人工风控审批 -> 通知发货 -> 失败则自动触发 Saga 补偿退款”）不能靠单个 Lambda 搞定时，千万不要写“Lambda A 同步调用 Lambda B 再调用 Lambda C”这种脆弱链条！

**AWS Step Functions** 是全托管可视化状态机编排服务（使用 JSON 格式的 ASL 定义），支持**顺序执行、条件分支（Choice）、并行执行（Parallel）、海量批处理（Distributed Map）、指数退避重试（Retry/Catch）**以及**人工审批等待回调（Wait for Callback Task Token）**——并且能直接零代码原生集成 220+ 种 AWS 服务（DynamoDB、SQS、ECS、Glue、SNS 等）！

### Standard Workflow vs Express Workflow 对比表

| 对比维度 | **Standard Workflow（标准工作流）** | **Express Workflow（快速工作流）** |
| :--- | :--- | :--- |
| **最长运行时间** | 长达 **1 年**！ | 最长 **5 分钟** |
| **执行语义** | **Exactly-Once（精确一次）**，绝不重复扣款 | At-Least-Once（异步）或 At-Most-Once（同步） |
| **启动吞吐率** | 约 2,000 次/秒 | **高达 100,000+ 次/秒** |
| **计费方式** | 按状态转换次数计费（较贵） | 按执行次数 + 执行时长与内存计费（高频下极便宜！） |
| **可视化历史审计** | 控制台保留 90 天图形化完整执行轨迹 | 仅输出日志至 CloudWatch Logs |
| **典型考题场景** | **订单支付履约、人工审批回调、跨多天等待、长时间 ETL 编排** | **高并发 IoT 流式数据清洗、微服务高频短链路聚合** |

---

## 7.4 容器全家桶（日本 Java 微服务项目主流生产架构！）

虽然 Lambda 非常优雅，但对于大多数已经成熟的 **Java Spring Boot 微服务**（常驻内存、高吞吐长连接、无冷启动容忍、本地 Docker 开发环境一致），AWS 容器全家桶才是绝对主力！

### 1. Amazon ECR（Elastic Container Registry）

- AWS 全托管的私有/公有 Docker & OCI 镜像仓库（对标 Docker Hub / Harbor）。
- **核心考点**：原生 IAM 细粒度权限控制、支持集成 **Amazon Inspector 自动镜像 CVE 漏洞扫描**、通过 **Lifecycle Policy 自动清理陈旧未标记镜像以节省存储成本**、支持跨 Region / 跨账号镜像自动复制。

### 2. Amazon ECS（Elastic Container Service）

**Amazon ECS** 是 AWS 原生打造的容器编排服务，概念极其简洁，Java 开发者对照 Docker Compose 一看就懂：

- **Cluster（集群）**：逻辑资源池。
- **Task Definition（任务定义）**：类似 `docker-compose.yml`，声明镜像地址（ECR）、CPU/内存、环境变量、端口映射、日志配置与 IAM 角色。
- **Task（任务）**：Task Definition 的一个具体运行实例（包含 1 个或多个紧密协同的容器）。
- **Service（服务）**：确保始终有期望数量（Desired Count）的 Task 在多 AZ 健康运行，自动绑定 **ALB / NLB** 做负载均衡，支持滚动更新、蓝绿部署（搭配 CodeDeploy）与 **Service Auto Scaling**（按 CPU / 内存 / ALB 单目标请求数 / SQS 队列积压自动扩缩 Task 数量）。

#### ECS 两大启动模式终极对比：EC2 Launch Type vs AWS Fargate（高频必考！）

| 对比维度 | **EC2 Launch Type（自管宿主机模式）** | **AWS Fargate（无服务器容器模式）** |
| :--- | :--- | :--- |
| **底层服务器管理** | 需自行规划、创建、打补丁、扩容 EC2 宿主机（配合 Capacity Providers） | **完全无服务器！零 EC2 运维**，只管声明每个 Task 要几核几 GB 内存 |
| **计费模式** | 按底层 EC2 实例计费（配合 Savings Plans / RI / Spot 在超大规模固定负载下最省钱） | 按每个 Task 实际申请的 **vCPU 与内存按秒计费**（支持 **Fargate Spot** 最高省 70%！） |
| **安全隔离** | 同宿主机多容器共享 OS 内核 | 每个 Task 拥有独立隔离的计算内核边界（更安全） |
| **特殊硬件支持** | 支持 GPU 实例、Windows 特殊定制、本地 NVMe 盘 | 仅支持通用 vCPU/内存规格（不支持 GPU） |
| **考题秒杀口诀** | 追求极致大批量底价、需要 **GPU 推理**、或需精细控制底层宿主机 OS | **题目要求“以最小运维开销（Least Operational Overhead）运行 Docker 容器” -> 秒选 ECS Fargate！** |

> [!CAUTION]
> **SAA-C03 超高频失分坑：ECS `Task Role` vs `Task Execution Role`！**
> 在 ECS Task Definition 中有两个名字极其相似的 IAM Role，无数考生在这里丢分，请务必刻进 DNA：
> - **`Task Execution Role`（任务执行角色）**：给 **ECS Agent / Fargate 平台底层** 用的！用于：**① 从 ECR 拉取 Docker 镜像；② 把容器标准输出日志发往 CloudWatch Logs；③ 容器启动时从 Secrets Manager / SSM Parameter Store 读取数据库密码并注入环境变量**。
> - **`Task Role`（任务角色）**：给 **容器内部运行的 Java 业务代码（AWS SDK）** 用的！例如你的 Spring Boot 代码运行期间要读写 **S3**、发消息到 **SQS**、查询 **DynamoDB**，必须把相应权限授给 **Task Role**！（绝不能把 Access Key 打包进 Docker 镜像！）

#### ECS 两大高频生产架构能力

1. **ALB 动态主机端口映射（Dynamic Host Port Mapping）**：在 EC2 启动模式下，将 Task Definition 的 `hostPort` 设为 `0`，ECS 会自动分配随机宿主端口并注册给 ALB Target Group，从而在一台 EC2 上并行跑多个相同 Spring Boot 8080 端口容器而绝不冲突！（Fargate 使用 `awsvpc` 网络模式，每个 Task 拥有独立私有 IP ENI，天然无端口冲突。）
2. **ECS / Fargate 挂载 Amazon EFS**：容器本身磁盘是临时的，销毁即丢。只要在 Task Definition 中声明 **EFS Volume**，就能让**跨多个 AZ 的多个 ECS / Fargate Task 同时读写同一份持久化共享文件**！（SAA 考题超高频组合：**ECS Fargate + Amazon EFS**！）

---

### 3. Amazon EKS（Elastic Kubernetes Service）与 AWS App Runner

- **Amazon EKS**：全托管标准 **Kubernetes（K8s）** 控制平面（Control Plane 自动跨 3 AZ 高可用），数据平面支持 **Managed Node Groups（EC2）** 或 **EKS on Fargate（无服务器 Pod）**。
  - **ECS vs EKS 一句话选型金律**：
    - 题目明确提到「**团队已具备 Kubernetes 经验 / 现有本地 K8s 与 Helm Chart 迁移上云 / 要求云中立多云避免厂商锁定**」 -> **必选 Amazon EKS**！
    - 否则，新建 AWS 原生微服务架构且追求**最简架构、最低运维学习成本、最深原生集成** -> **首选 Amazon ECS on Fargate**！
- **AWS App Runner**：比 ECS Fargate 更极致的 PaaS 全托管 Web 容器平台！开发者只需关联 **GitHub 源码仓库** 或 **ECR 镜像**，App Runner 全自动完成构建、分配 HTTPS 域名、负载均衡与基于并发的自动扩缩容——连 VPC、ALB、Target Group 都不用你手动配！最适合中小型团队极速上线无状态 Web API。

---

## 7.5 生产级 Java 微服务云原生架构全景图

下图展示了一套日本东京互联网企业最标准的 **高可用、无服务器容器 + 事件驱动** 生产级 Java 架构（整合了第 1～7 章核心组件！）：

```mermaid
flowchart TD
    Client["用户浏览器 / 移动端"] --> R53["Amazon Route 53 (Alias DNS)"]
    R53 --> CF["Amazon CloudFront + AWS WAF"]
    CF -->|"静态资源 (OAC)"| S3Static["私有 Amazon S3 (前端 SPA)"]
    CF -->|"动态 API"| ALB["Application Load Balancer (公有子网 Multi-AZ)"]

    subgraph VPC["Production VPC (ap-northeast-1 东京多可用区)"]
        ALB --> ECS1["ECS Fargate Task - AZ 1a (Spring Boot)"]
        ALB --> ECS2["ECS Fargate Task - AZ 1c (Spring Boot)"]

        ECS1 --> Redis["ElastiCache for Redis (Multi-AZ 缓存/Session)"]
        ECS2 --> Redis
        ECS1 --> Aurora["Amazon Aurora PostgreSQL (Writer + Reader)"]
        ECS2 --> Aurora

        ECS1 -->|"异步下单解耦"| SQS["Amazon SQS 队列"]
        SQS --> Lambda["AWS Lambda (SnapStart 异步发发票/通知)"]
        Lambda --> S3Data["Amazon S3 (发票 PDF 归档)"]
    end
```

---

## 7.6 本章自测（6 道 SAA-C03 场景模拟真题）

### 第 1 题：Lambda 超时限制与 CPU 算力调优
某媒体公司编写了一个图像处理 AWS Lambda 函数用于批量生成高分辨率渲染图。测试中发现了两个场景：
- **场景 A**：单张高清图片处理耗时 45 秒，CloudWatch 日志显示内存仅用了一半，但 CPU 满载，客户希望进一步缩短单次处理耗时。
- **场景 B**：新增一个大型 4K 视频转码需求，单个视频完整转码预计需要持续运行 **45 分钟**。

以下架构调整方案最合理的是？

- A. 场景 A 调大 Lambda 的 Memory 配置以同步提升分配的 vCPU 算力；场景 B 改用 Amazon ECS Fargate（或 AWS Batch）运行转码容器
- B. 场景 A 单独调高 Lambda 的 CPU 核数保持内存不变；场景 B 把 Lambda 超时时间调大到 60 分钟
- C. 场景 A 保持内存不变开启 Multi-AZ；场景 B 改用 API Gateway 同步触发 Lambda
- D. 两个场景都改用 AWS Step Functions Express Workflow 运行

<details>
<summary>点击查看答案与解析</summary>

**正确答案：A**

- **为什么 A 正确**：① AWS Lambda **不支持单独调整 CPU**，CPU 算力随 **Memory 配置线性增加**，因此遇到 CPU 瓶颈调大内存即可立竿见影提速；② Lambda 单次最大超时硬上限为 **15 分钟**，需要连续跑 45 分钟的视频转码必须移出 Lambda，交给无服务器容器 **ECS Fargate**（或批处理 AWS Batch）。
- **为什么 B 错**：Lambda 不能单独调 CPU，且最大超时不可超过 15 分钟（无法设为 60 分钟）。
- **为什么 C 错**：Lambda 默认多 AZ 运行无需手动开 Multi-AZ；API Gateway 最大集成超时甚至只有约 29 秒，远不够 45 分钟。
- **为什么 D 错**：Step Functions Express Workflow 最长执行时间仅 **5 分钟**。

</details>

---

### 第 2 题：Lambda 接入 VPC 后的网络故障排查
一个 Java 团队部署了 AWS Lambda 函数，原本运行在默认环境中可以正常读写 Amazon S3。后来业务新增需求，要求该 Lambda 直接写入私有子网中的 Amazon RDS PostgreSQL，于是开发者将 Lambda 配置加入了该 VPC 的私有子网并配置好安全组。部署后，Lambda 成功写入了 RDS，但随后调用 S3 上传文件时每次都发生连接超时！最省钱且最安全的修复方案是什么？

- A. 为该 Lambda 函数分配一个公网 Elastic IP 地址
- B. 将该 Lambda 函数移动到公有子网中，即可自动获得公网访问能力
- C. 在该 VPC 中为 Amazon S3 创建一个 **VPC Gateway Endpoint**，并关联 Lambda 所在私有子网的路由表
- D. 取消 RDS 的私有子网限制，把 RDS 改成公开可访问并移除 Lambda 的 VPC 配置

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**

- **为什么 C 正确**：Lambda 接入私有 VPC 后会失去默认外网路由，因此无法访问公网 S3 端点。由于本题只需访问 **Amazon S3**，创建 **VPC Gateway Endpoint** **完全免费**、流量不走公网最安全，也免去了 NAT Gateway 的每小时与流量费用！
- **为什么 A 错**：Lambda 函数不支持绑定公网 Elastic IP。
- **为什么 B 错**：即使把 Lambda 放进公有子网，AWS 也不会给 Lambda 的 ENI 分配公网 IP，所以依然无法直接通过 IGW 上公网！（必须走 NAT GW 或 VPC Endpoint！）
- **为什么 D 错**：把生产 RDS 暴露到公网严重违背安全最佳实践。

</details>

---

### 第 3 题：API Gateway 选型与企业纯内网 API
一家日本金融公司计划推出两套基于 Lambda 的无服务器 API：
- **对外商业 API**：面向第三方合作伙伴开放，必须提供 **API Key + Usage Plan（按付费套餐限制每日调用次数）**、开启网关层**响应缓存**，并直接挂载 **AWS WAF** 拦截恶意攻击。
- **对内风控 API**：只能由公司指定私有 VPC 内的 Spring Boot 微服务访问，严禁暴露在互联网上。

应如何配置 API Gateway？

- A. 两套均采用 HTTP API，通过 Security Group 屏蔽公网
- B. 对外采用 **REST API**（配置 Usage Plans、API Caching 与 AWS WAF）；对内采用 **Private REST API** 搭配 **VPC Interface Endpoint** 与 Resource Policy
- C. 对外采用 WebSocket API；对内采用 Edge-Optimized HTTP API
- D. 对外采用 HTTP API 挂载 AWS WAF；对内采用 VPC Gateway Endpoint 访问 API Gateway

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**

- **为什么 B 正确**：① **Usage Plans / API Keys、响应缓存、原生直接挂载 AWS WAF** 均是 **REST API** 的专属能力（HTTP API 不支持！）；② 纯内网不可公网访问的 API 必须使用 **Private Endpoint 类型的 REST API + VPC Interface Endpoint**！
- **为什么 A 错**：HTTP API 不支持 Usage Plan、缓存、直接绑 WAF 和 Private Endpoint。
- **为什么 C 错**：WebSocket 用于双向长连接；Edge-Optimized 是公网暴露端点。
- **为什么 D 错**：HTTP API 不能直接挂载 AWS WAF；且 VPC Gateway Endpoint 仅支持 **S3 和 DynamoDB**，API Gateway 必须用 Interface Endpoint！

</details>

---

### 第 4 题：跨多天人工审批工作流编排
某企业报销审批系统采用全无服务器架构：员工提交报销单 -> 自动 OCR 识别发票 -> 若金额大于 50,000 日元，流程需要暂停等待部门经理在 7 天内点击邮件中的批准链接（外部回调）-> 批准后自动调用打款接口并记账。整个流程要求精确执行一次（绝不能重复打款）且可追溯完整执行历史。最合适的编排服务是？

- A. AWS Step Functions Standard Workflow（使用 Wait for Callback Task Token 模式）
- B. AWS Step Functions Express Workflow
- C. 单个 AWS Lambda 函数内部循环 `Thread.sleep()` 等待经理审批
- D. Amazon SQS Delay Queue

<details>
<summary>点击查看答案与解析</summary>

**正确答案：A**

- **为什么 A 正确**：**Step Functions Standard Workflow** 最长支持运行 **1 年**、保证 **Exactly-Once（精确一次不重复打款）**、自带完整可视化审计历史，且原生支持 **Callback Task Token** 挂起等待人工外部回调！
- **为什么 B 错**：Express Workflow 最长只支持 **5 分钟**，且不保证精确一次。
- **为什么 C 错**：Lambda 最大超时 15 分钟且空等休眠白白烧钱。
- **为什么 D 错**：SQS Delay Queue 最大延迟只有 **15 分钟**，无法支持 7 天人工审批。

</details>

---

### 第 5 题：ECS Fargate 权限排错与跨容器共享文件
一个 Java 开发团队将 Spring Boot 微服务打包成 Docker 镜像推送至 Amazon ECR，准备部署到 **Amazon ECS on Fargate**（跨 2 个可用区运行 4 个 Task）。架构面临两项需求：
1. 容器启动时需拉取 ECR 镜像并输出日志到 CloudWatch，运行后 Java 代码需向一个加密的 S3 桶上传生成的 Excel 报表。
2. 4 个跨 AZ 运行的容器需要共同读写同一个持久化共享目录来暂存报表模板。

以下配置方案完全正确的是？

- A. 给 `Task Execution Role` 授予 ECR 拉取和 CloudWatch 写日志权限；给 `Task Role` 授予 S3 读写权限；为 ECS Task 挂载 **Amazon EFS** 共享卷
- B. 给 `Task Role` 授予 ECR 拉取权限；给 `Task Execution Role` 授予 S3 读写权限；为 ECS Task 挂载同一块 **Amazon EBS** 卷
- C. 将 IAM Access Key 写入 Dockerfile 环境变量访问 S3；在 Fargate 中直接挂载 S3 桶作为 POSIX 文件系统
- D. 改为 EC2 启动模式并将所有容器强制调度在同一台 EC2 本地磁盘共享文件

<details>
<summary>点击查看答案与解析</summary>

**正确答案：A**

- **为什么 A 正确**：① **`Task Execution Role`** 负责平台侧拉 ECR 镜像与写 CloudWatch Logs；② **`Task Role`** 负责容器内 Java 代码调用 S3 API；③ **Amazon EFS** 是跨 AZ、多容器同时挂载读写的全托管 NFS 共享文件系统，与 ECS Fargate 天作之合！
- **为什么 B 错**：两个角色完全搞反！而且常规 EBS 卷只能单 AZ 挂载，无法跨 AZ 让多个 Fargate Task 共享读写。
- **为什么 C 错**：在 Docker 镜像/环境变量中硬编码 IAM 密钥是极其严重的安全反模式！
- **为什么 D 错**：把所有容器绑死在单台 EC2 上会引入单点故障，违背跨 AZ 高可用需求。

</details>

---

### 第 6 题：容器编排平台选型（ECS Fargate vs EKS）
一家大型跨国车企正在将本地数据中心已经稳定运行 3 年的 40 个 Java 微服务迁移到 AWS。这些服务目前全部部署在本地 **Kubernetes** 集群中，深度依赖 **Helm Charts**、自定义 K8s Operators 以及 Istio 服务网格。CTO 要求未来仍保持跨云可移植性（避免深度云厂商锁定），同时希望 AWS 帮他们托管 K8s 控制平面以减轻运维负担。应首选哪项服务？

- A. Amazon ECS on Fargate
- B. Amazon EKS（Elastic Kubernetes Service）
- C. AWS App Runner
- D. AWS Elastic Beanstalk

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**

- **为什么 B 正确**：本题同时触发了所有选择 **Amazon EKS** 的黄金关键词——**现有本地 Kubernetes 资产迁移**、**重度依赖 Helm Charts / Operators**、**跨云可移植性 / 避免厂商锁定**、且需要 AWS 托管 K8s 控制平面！
- **为什么 A 错**：ECS 是 AWS 专有容器编排方案，不兼容 Kubernetes YAML、Helm Charts 或自定义 K8s Operators，迁移改造成本巨大且不满足跨云移植需求。
- **为什么 C 错**：App Runner 是极简 Web 容器 PaaS，不支持 K8s 生态与复杂服务网格。
- **为什么 D 错**：Elastic Beanstalk 是传统 PaaS 应用托管，不支持 Kubernetes 集群编排。

</details>

---

[⬅️ 上一章：06. DNS、CDN 与异步解耦](06-dns-cdn-and-decoupling.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：08. 安全、监控、灾备与成本](08-security-monitoring-dr-cost.md) | [🔬 配套实验 5：Serverless 实战](../labs/lab05-serverless-lambda-sqs-dynamodb.md)
