[⬅️ 上一章：05. 数据库与缓存](05-databases-and-caching.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：07. 无服务器与容器](07-serverless-and-containers.md)

---

# 第 6 章：全球加速（Route 53 / CloudFront）与微服务异步解耦（SQS / SNS / EventBridge）

> **SAA-C03 考纲定位**：本章覆盖两大架构支柱——**边缘网络与全球路由（Route 53 / CloudFront / Global Accelerator）** 以及 **微服务异步解耦与事件流（SQS / SNS / MQ / EventBridge / Kinesis）**，直接对应 **Domain 2（高弹性解耦架构 26%）** 与 **Domain 3（高性能网络架构 24%）**。
>
> **Java 开发者快速映射**：如果你用过域名解析、Nginx/CDN、**RabbitMQ / RocketMQ / Kafka**，本章学起来会非常亲切！在日本云原生项目中，「**疎結合（松耦合）**」「**非同期処理（异步处理）**」「**エッジキャッシュ（边缘缓存）**」几乎是架构设计评审里的必谈关键词。

---

## 6.1 Amazon Route 53：高可用云端 DNS 服务

**Amazon Route 53** 是 AWS 提供的高可用、可扩展的权威 DNS 服务（**AWS 唯一提供 100% 可用性 SLA 的服务**），兼具域名注册、DNS 解析路由与健康检查（Health Check）三大能力。

### Public Hosted Zone vs Private Hosted Zone

- **Public Hosted Zone（公网托管区）**：决定互联网上的公网用户如何解析你的域名（如 `api.myapp.jp` -> ALB / CloudFront）。
- **Private Hosted Zone（私有托管区）**：仅在一个或多个关联的 **VPC 内网** 生效！非常适合微服务内部服务发现（例如 Java 应用通过 `db.internal.corp` 访问私有 RDS，以后换实例只需改解析记录，无需重新打包部署代码）。

### 常见记录类型与 TTL

- `A`（IPv4）、`AAAA`（IPv6）、`CNAME`（指向另一个域名）、`NS`（权威名称服务器）、`MX`（邮件）、`TXT`（域名校验/SPF）。
- **TTL（Time to Live）**：客户端和递归 DNS 缓存解析结果的秒数。TTL 越长，查询 Route 53 次数越少（省钱），但故障切换或变更 IP 时生效越慢；变更前通常会提前调低 TTL（如 60 秒）。

### Alias 记录 vs CNAME 记录（SAA 必考对比表！）

| 对比维度 | **Alias 记录（AWS 专属扩展）** | **CNAME 记录（标准 DNS）** |
| :--- | :--- | :--- |
| **根域名（Zone Apex，如 `example.com`）** | **支持！** 根域名指向 ALB/CloudFront **必须用 Alias** | **不支持！** DNS 协议禁止在根域名配置 CNAME |
| **可指向的目标** | 仅限特定 **AWS 资源**（ALB/NLB、CloudFront、S3 静态网站、API Gateway、Elastic Beanstalk、Global Accelerator、VPC Endpoint、同区记录） | 任意公网域名（含第三方非 AWS 域名） |
| **能否指向 EC2 公网 DNS 名称** | **不能！** | 可以 |
| **查询费用** | 指向 AWS 资源时 **完全免费** | 按 DNS 查询次数收费 |
| **健康检查与 IP 变动** | 原生支持健康检查；底层 ALB/CloudFront 扩容换 IP 时自动透明跟随 | 需手动维护目标链路 |
| **TTL 设置** | 不可手动设置（由 AWS 自动管理） | 可自定义 TTL |

### Route 53 七大路由策略全景表（必背！）

| 路由策略 | 核心机制 | 高频考题与日本业务落地场景 |
| :--- | :--- | :--- |
| **Simple（简单路由）** | 单个域名对应单个资源，或返回多个 IP 由客户端随机挑选 | 最普通单站解析；**不支持挂接 Health Check** |
| **Weighted（加权路由）** | 按自定义权重百分比分配流量（如 90% 老版本 / 10% 新版本；权重设 `0` 停止引流） | **蓝绿发布、金丝雀灰度测试（Canary）、A/B 测试** |
| **Latency（延迟路由）** | 自动将用户路由到网络延迟最低的 AWS Region | 全球业务（东京 + 新加坡 + 弗吉尼亚），追求**最低网络延迟** |
| **Failover（故障转移路由）** | **主备模式（Active-Passive）**，**必须关联 Health Check**；主站故障时自动把流量切至灾备站或 S3 静态维护页 | **跨区灾备切换、优雅降级展示维护页** |
| **Geolocation（地理位置路由）** | 严格根据用户所在的**国家、大洲或州**进行精确路由（建议配置 `Default` 默认记录兜底） | **法律合规（数据驻留）、版权地区限制、日本/欧美本地化语言页面** |
| **Geoproximity（地理邻近路由）** | 按用户与资源的物理距离路由，并可通过 **Bias（偏移值 -99 到 +99）** 人为扩大或缩小某区域覆盖范围 | 按地理边界精细微调跨区负载分布（需通过 Traffic Flow 配置） |
| **Multivalue Answer（多值应答）** | 最多返回 **8 条健康记录的 IP**，客户端随机选一个连接 | 带健康检查的轻量客户端负载均衡（**注意：不能替代真正意义上的 ELB！**） |

> [!IMPORTANT]
> **SAA 高频考坑：如何对“私有子网内部无公网 IP 的资源”做 Route 53 健康检查？**
> Route 53 健康检查器位于 AWS 外部公网，无法直接 ping 通你的私有子网服务器！标准解法：**先创建 CloudWatch Metric + CloudWatch Alarm 监控私有资源，再让 Route 53 Health Check 去监控这个 CloudWatch Alarm 的状态！**

---

## 6.2 Amazon CloudFront vs AWS Global Accelerator（超高频易混对决！）

很多初学者一看到“全球加速”就分不清 **CloudFront** 和 **Global Accelerator**。其实两者的本质区别一句话就能说透：**CloudFront 是内容缓存型 CDN（仅限 HTTP/HTTPS），而 Global Accelerator 不缓存任何数据，是靠 2 个固定 Anycast 公网 IP + AWS 私有骨干网加速 TCP/UDP 全球传输！**

### Amazon CloudFront（全球 CDN）核心必考点

- **原理**：利用全球 600+ 边缘节点（Edge Locations）就近缓存静态文件（JS/CSS/图片/视频）并优化动态 API 路由，大幅降低延迟并减少源站（Origin）压力。
- **三大安全与控制利器**：
  1. **OAC（Origin Access Control，取代旧版 OAI）**：生产环境把 **S3 桶设为完全私有（Block All Public Access）**，通过 S3 Bucket Policy 仅允许指定 CloudFront 分发凭借 OAC 读取对象，彻底杜绝用户绕过 CDN 直接访问 S3 原始 URL！
  2. **Signed URL vs Signed Cookies（保护付费私有内容）**：
     - **Signed URL（签名 URL）**：针对**单个文件**（如发放一个 10 分钟有效的付费 PDF 或单集视频下载链接）。
     - **Signed Cookies（签名 Cookie）**：针对**多个文件或整站付费内容**（如在线课程整套 HLS 视频切片或付费会员站点，无需重写页面内成百上千个 URL！）。
     - *(区分：S3 Pre-Signed URL 仅限直连 S3 桶且无全球边缘缓存；CloudFront Signed URL 支持任意源站、走全球 CDN 且可限制客户端 IP 与有效期。)*
  3. **Geo Restriction（地理封禁）**：直接在边缘层按国家配置白名单/黑名单，拦住非授权地区访问（常用于视频版权保护）。
- **边缘计算选型：CloudFront Functions vs Lambda@Edge**：
  - **CloudFront Functions**：轻量级 JavaScript，**亚毫秒级执行**、百万级并发、极便宜；只运行在 Viewer Request/Response 阶段；适合改写 URL、增删 HTTP Header、轻量 JWT 校验。
  - **Lambda@Edge**：完整 Node.js / Python 运行时，支持更长执行时间（5～30 秒）、可发起外部网络调用、支持操作 Origin Request/Response 阶段，适合复杂边缘逻辑。
- **Origin Failover（源站组故障转移）**：配置主 S3 桶 + 备 S3 桶（或主备 ALB），主源站返回 5xx/4xx 时 CloudFront 自动无缝切换至备用源站。

### AWS Global Accelerator 核心必考点

- **工作原理**：为你分配 **2 个全球唯一的静态 Anycast 公网 IP**。无论用户在东京、伦敦还是纽约，流量都在离他最近的 AWS 边缘节点直接进入 **AWS 私有高速骨干网**（避开拥堵的公网 BGP 跳转），直达后端 ALB / NLB / EC2 / Elastic IP。
- **极速故障切换**：不依赖 DNS 缓存（彻底摆脱客户侧 DNS TTL 滞后），后端区域故障时 **几秒内** 自动把全球流量切至健康 Region！
- **秒杀考题的两大黄金关键词**：
  1. **非 HTTP/HTTPS 协议**（如基于 **TCP/UDP** 的联机游戏、IoT MQTT、VoIP 语音、高频实时交易）；
  2. **企业客户防火墙要求配置固定的静态白名单 IP（Static IP Whitelisting）**，且需要全球低抖动访问与秒级跨区容灾。

### 终极对比表

| 对比维度 | **Amazon CloudFront（CDN）** | **AWS Global Accelerator** |
| :--- | :--- | :--- |
| **是否缓存内容** | **缓存！**（静态内容直接从边缘节点返回） | **不缓存！**（纯网络层路由加速直达源站） |
| **支持协议** | 仅 **HTTP / HTTPS**（含 WebSocket） | **任意 TCP / UDP**（含非 HTTP 游戏/IoT/VoIP） |
| **公网 IP 特性** | 边缘节点 IP 动态变化（不适合防火墙固定 IP 白名单） | 提供 **2 个全球固定 Anycast 静态公网 IP** |
| **典型后端源站** | S3（配 OAC）、ALB、EC2、API Gateway、外部 HTTP | ALB、NLB、EC2、Elastic IP（仅限 AWS 端点） |
| **故障切换速度** | 支持 Origin Failover | **极速秒级切换**，完全不受客户端 DNS TTL 缓存限制 |
| **防攻击集成** | 原生支持 **AWS WAF** + Shield | 原生支持 Shield（注意：**Global Accelerator 不能直接绑 WAF**，需绑在后端 ALB 上） |

```mermaid
flowchart LR
    User["全球用户浏览器"] --> CF["Amazon CloudFront 边缘缓存"]
    CF -->|"OAC 安全签名验证"| S3["私有 Amazon S3 静态桶 (禁止公开访问)"]
    CF -->|"动态 API 回源"| ALB["Application Load Balancer"]

    GameUser["全球游戏/IoT客户端 (UDP/TCP)"] --> GA["AWS Global Accelerator (2个固定 Anycast IP)"]
    GA -->|"AWS 私有骨干网直达"| NLB["Network Load Balancer (东京 / 欧美 Region)"]
```

---

## 6.3 微服务异步解耦全家桶（SQS / SNS / MQ / EventBridge）

在传统单体或强耦合微服务中，订单服务同步 HTTP 调用库存、积分、邮件和风控服务——只要发邮件服务卡住 10 秒，整个下单链路就会雪崩！对于熟悉 **RabbitMQ / RocketMQ / Kafka** 的 Java 开发者来说，AWS 提供了更加免运维的云原生解耦家族。

### 1. Amazon SQS（Simple Queue Service，全托管消息队列）

SQS 是 AWS 历史最悠久的全托管队列，用来实现**生产者与消费者的完全解耦**以及**流量削峰填谷**。

#### Standard Queue vs FIFO Queue 核心对比（必背！）

| 对比维度 | **Standard Queue（标准队列）** | **FIFO Queue（先进先出队列）** |
| :--- | :--- | :--- |
| **吞吐量** | **近乎无限**（每秒几乎无上限） | 常规 **300 TPS**；开启批处理可达 **3000 TPS**（高吞吐模式更高） |
| **顺序保证** | 尽力顺序（Best-Effort），可能乱序 | **严格先进先出（FIFO）**（配合 `MessageGroupId` 保证同组严格有序） |
| **交付语义** | **At-Least-Once（至少一次）**，偶尔重复，Java 消费者必须做**幂等处理**！ | **Exactly-Once（精确一次处理）**，内置 5 分钟去重窗口（Deduplication ID） |
| **命名规范** | 任意合法名称 | 队列名称**必须以 `.fifo` 结尾** |
| **典型场景** | 视频转码、图片缩略图、日志异步落库、高并发订单削峰 | 银行扣款流水、严格按序执行的电商状态机 |

#### SQS 必考五大核心参数与技巧

1. **Visibility Timeout（可见性超时，默认 30 秒，范围 0 秒～12 小时）**：
   - 消费者拉取（`ReceiveMessage`）一条消息后，该消息对其他消费者暂时“隐身”。消费者处理完毕后必须调用 `DeleteMessage` 删除它；如果超过 Visibility Timeout 还没删，消息会重新变为可见并被其他消费者**重复消费**！
   - 若某任务耗时可能超预期，消费者可动态调用 `ChangeMessageVisibility` API 延长超时。
2. **Long Polling（长轮询，`WaitTimeSeconds` = 1～20 秒）**：
   - 默认短轮询（`0` 秒）在队列为空时会立即返回空结果，导致海量无意义的空请求、白白烧钱！
   - **考题秒杀口诀**：看到「**降低 SQS API 调用成本、减少空响应、缩短消息到达延迟**」，立刻选开启 **Long Polling（将 `WaitTimeSeconds` 设为 1～20 秒，常用 20 秒）**！
3. **Dead-Letter Queue（DLQ，死信队列）**：
   - 设置 `maxReceiveCount`（如 3 次）：如果一条“毒丸消息”反复被消费失败超过 3 次，自动转入 DLQ 隔离，防止阻塞正常业务并触发 CloudWatch Alarm 通知开发排查。（注意：Standard 队列的 DLQ 必须是 Standard，FIFO 的 DLQ 必须是 FIFO！）
4. **Delay Queue（延迟队列）**：消息投递后延迟 0 秒～15 分钟才对消费者可见（默认 0 秒）。
5. **消息大小上限与超大消息处理**：
   - 单条消息最大 **256 KB**，默认保留 **4 天**（可调 1 分钟～14 天）。
   - **必考陷阱**：如果要通过 SQS 传递 5 MB 的 PDF 发票或视频文件怎么办？**把大文件存到 S3，SQS 消息体里只传 S3 对象路径指针**（Java 项目可直接使用官方 **Amazon SQS Extended Client Library for Java** 自动封装）！

> [!TIP]
> **SAA 王炸架构组合：SQS + Auto Scaling Group（按队列积压动态扩缩容！）**
> 当消费端是 EC2/ECS 视频转码或报表集群时，光看 CPU 扩缩往往滞后。标准最佳实践是监控 CloudWatch 指标 **`ApproximateNumberOfMessagesVisible`**（甚至自定义指标「每台实例平均积压消息数 Backlog per Instance」）来驱动 ASG 自动增减消费者实例！

---

### 2. Amazon SNS（Simple Notification Service，发布/订阅广播）

SQS 是「点对点单播（一条消息只被一个消费者处理）」，而 **SNS 是「1 对多 Pub/Sub 主题广播」**：生产者往 SNS Topic 发一条消息，SNS 瞬间推送给所有订阅者（支持 **SQS、AWS Lambda、HTTP/HTTPS 回调、Email、SMS 短信、移动端推送**）。

- **经典 Fan-out（扇出）架构模式（SAA 必考架构！）**：
  - 痛点：用户下单后，需要同时通知「库存服务」「发票服务」「邮件通知」「大数据分析」。如果业务直接连 4 个下游，极其耦合；直接推 HTTP 又怕某个下游宕机丢消息。
  - 完美解法：**订单服务 -> 1 个 SNS Topic -> 扇出到 4 个独立的 SQS Queue -> 各自微服务独立异步消费！**
  - 优势：零耦合、完全持久化不丢消息、每个下游按自身节奏消费和独立扩缩容、轻松新增第 5 个订阅者无需改动订单服务代码！
- **Message Filtering（消息过滤策略）**：按消息的 JSON 属性（如 `{"orderType": ["VIP"]}`）过滤，让不同订阅队列只收自己关心的事件，避免消费端写大量无用判断。
- **有序广播**：支持 **SNS FIFO Topic -> SQS FIFO Queue**，实现既广播又严格保序。

```mermaid
flowchart LR
    OrderSvc["Java 订单微服务 (Spring Boot)"] -->|"发布 OrderCreated 事件"| SNS["Amazon SNS Topic (Fan-out 扇出)"]
    SNS -->|"过滤: 全部订单"| Q1["SQS 队列: 库存扣减"]
    SNS -->|"过滤: 全部订单"| Q2["SQS 队列: 发票生成"]
    SNS -->|"过滤: 仅 VIP 订单"| Q3["SQS 队列: 专属客服通知"]
    Q1 --> W1["库存消费者 (ECS / Lambda)"]
    Q2 --> W2["发票消费者 (EC2 ASG)"]
    Q2 -.->|"失败超 3 次隔离"| DLQ["死信队列 DLQ"]
    Q3 --> W3["通知消费者 (Lambda)"]
```

---

### 3. Amazon MQ（传统 Java 中间件零改造迁云）

**Amazon MQ** 是 AWS 托管的开源 **Apache ActiveMQ** 和 **RabbitMQ** 服务。

- **何时选 Amazon MQ vs SQS/SNS？（一秒定胜负！）**
  - **选 Amazon MQ**：题目明确表示「**将本地传统 Java 应用迁移上云，不想重写代码，且必须兼容开源标准协议（JMS / AMQP / MQTT / STOMP / OpenWire）**」。
  - **选 SQS + SNS**：全新的云原生设计，追求无限弹性扩展、无服务器按量付费、免维护 Broker 节点。
  - *(注：Amazon MQ 运行在服务器实例上，无法无限自动扩展；高可用需配置跨 AZ 的 **Active/Standby Broker** + EFS 共享存储。)*

---

### 4. Amazon EventBridge（现代事件驱动总线）

**Amazon EventBridge**（前身 CloudWatch Events）是比 SNS 更强大的无服务器**事件路由器**：

- **四大核心超能力**：
  1. **原生集成超广**：直接捕获 **200+ AWS 服务状态变更事件**（如 EC2 状态变更、CodeBuild 完成、S3 上传）、**第三方 SaaS 事件**（如 Shopify、Zendesk、Datadog）以及你的自定义业务事件。
  2. **按 JSON 内容精细规则路由**：无需额外写属性标签，直接按事件正文字段内容匹配路由到 Lambda、SQS、SNS、Step Functions、ECS Task 等 20+ 目标。
  3. **EventBridge Scheduler（云端分布式 Cron）**：替代 Linux Crontab 或 Spring `@Scheduled`，高精度定时触发任务。
  4. **Archive & Replay（事件归档与重放）+ Schema Registry**：把历史事件归档保存，一旦新上线微服务出 Bug 修复后，可一键**重放历史事件**重新处理！Schema Registry 还能自动推导事件结构并**一键生成 Java POJO 代码**！

---

## 6.4 实时流数据全家桶：Kinesis vs Firehose vs MSK

如果考题不是“单个订单事件解耦”，而是**每秒数十万条 IoT 传感器遥测、点击流日志或金融行情实时流处理**（Java 生态中对标 **Apache Kafka**），就轮到 Kinesis 家族登场了！

| 对比维度 | **Amazon Kinesis Data Streams (KDS)** | **Amazon Data Firehose**（原 Kinesis Firehose） | **Amazon MSK** |
| :--- | :--- | :--- | :--- |
| **核心定位** | **实时流采集与多消费者并行计算**（对标 Kafka） | **全托管近实时数据投递管道（ETL 落盘神器）** | **全托管 Apache Kafka 集群** |
| **延迟特性** | **实时**（~70ms～200ms） | **近实时（Near Real-Time）**（按缓冲大小/时间，默认 60 秒批量落盘） | **实时** |
| **运维与扩展** | 按 **Shard（分片）** 计费（1 Shard = 写 1MB/s 或 1000 条/s，读 2MB/s），支持 **On-Demand 模式** 自动扩缩分片 | **完全 Serverless 零运维**，自动无限扩展，免管分片 | 需管理 Broker 实例与 Topic 分区 |
| **数据保留与重放** | 保留 **1～365 天**，支持多消费者并行读取与历史重放 | **无数据保留**，流过即投递目标（支持失败备份 S3） | 按磁盘/分层存储自定义保留 |
| **原生内置功能** | 需自行编写消费者（Lambda / KCL / Managed Flink） | **零代码直写 S3 / Redshift / OpenSearch / Splunk**；可挂 **Lambda 实时数据清洗** 并 **内置自动转 Parquet/ORC 格式！** | 100% 兼容现有 Kafka 客户端生态 |
| **考题秒选词** | 多个实时消费者并行分析、按 Partition Key 严格有序、需保留多天支持重放 | **最简零代码、近实时把流数据批量写入 S3/Redshift/OpenSearch 并转为 Parquet** | 现有本地 **Apache Kafka** 业务零代码改造迁移上云 |

---

## 6.5 本章自测（6 道 SAA-C03 场景模拟真题）

### 第 1 题：Route 53 根域名解析与法律合规路由
一家跨国流媒体公司在 AWS 上部署了面向全球的 Web 应用，前端接入 Amazon CloudFront。法律合规部门要求：来自日本的用户必须强制访问东京合规版本站点，来自欧洲的用户访问法兰克福版本，其余地区访问美国默认站点；同时要求主域名 `streamcorp.com`（根域名）能以最低费用指向 CloudFront。应如何配置 Route 53？

- A. 为 `streamcorp.com` 创建 CNAME 记录，并使用 Latency 路由策略
- B. 为 `streamcorp.com` 创建 Alias 记录，并使用 Geolocation 路由策略（含 Default 默认记录）
- C. 为 `streamcorp.com` 创建 Alias 记录，并使用 Geoproximity 路由策略
- D. 为 `streamcorp.com` 创建 A 记录写死 CloudFront IP，并使用 Weighted 路由策略

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**

- **为什么 B 正确**：① 根域名（Zone Apex `streamcorp.com`）指向 AWS CloudFront 必须使用 **Alias 记录**（CNAME 在根域名非法，且 Alias 指向 AWS 资源免费）；② 根据用户所属**国家/大洲满足法律合规**路由必须选 **Geolocation 路由策略**，配 Default 记录确保未列举地区也能正常访问。
- **为什么 A 错**：根域名禁止配置 CNAME；Latency 路由只看网络快慢，无法保证严格的法律地区归属。
- **为什么 C 错**：Geoproximity 按物理距离+偏移量计算，无法按明确国家边界做合规隔离。
- **为什么 D 错**：CloudFront 边缘 IP 动态变化不能写死；Weighted 是按比例分流，与地区无关。

</details>

---

### 第 2 题：S3 私有视频网站防绕过与整站付费访问
一家在线教育平台将数千个付费教学视频切片（HLS `.ts` 文件）存放在 Amazon S3 中，并通过 Amazon CloudFront 向付费学员分发。安全团队提出两项要求：① 禁止任何人绕过 CloudFront 直接通过 S3 公开链接下载视频；② 学员登录会员后，无需逐个修改视频切片 URL 即可流畅观看全站数百个付费课程。最佳架构是什么？

- A. 关闭 S3 公共访问，配置 CloudFront **OAC（Origin Access Control）** 授权仅允许该 CloudFront 访问 S3，并使用 **CloudFront Signed Cookies** 控制付费权限
- B. 开启 S3 静态网站托管并将桶设为公开读，使用 S3 Pre-Signed URL 授权每个视频切片
- C. 配置 CloudFront OAC，并为每一个 `.ts` 视频切片单独签发 CloudFront Signed URL
- D. 在 S3 前方部署 AWS Global Accelerator 并开启防火墙白名单

<details>
<summary>点击查看答案与解析</summary>

**正确答案：A**

- **为什么 A 正确**：① **CloudFront OAC + 私有 S3 Bucket Policy** 是防止用户绕过 CDN 直连 S3 的官方黄金标准；② **CloudFront Signed Cookies** 专为“一次授权即可访问多个文件/整站付费切片且不修改 URL”而设计！
- **为什么 B 错**：公开桶直接违反安全要求；S3 Pre-Signed URL 无法利用 CloudFront 边缘缓存且需逐文件签名。
- **为什么 C 错**：Signed URL 适合单个受限文件下载；对 HLS 视频成百上千个切片逐一改写 Signed URL 运维极复杂，明确违背题干“无需逐个修改 URL”的要求。
- **为什么 D 错**：Global Accelerator 不缓存静态视频内容，也不支持 S3 源站与 OAC。

</details>

---

### 第 3 题：全球实时联机游戏与企业固定 IP 白名单
一家日本游戏厂商推出面向全球玩家的实时动作手游，客户端通过 **UDP** 协议与部署在东京和弗吉尼亚的后端集群通信。此外，部分合作网吧要求防火墙只放行 **2 个固定的静态公网 IP**，且当某个区域后端异常时需在数秒内完成全球切换，不能受制于 DNS 缓存。应选哪项服务？

- A. Amazon CloudFront 配合 Origin Failover
- B. Amazon Route 53 Latency 路由配合 Health Check
- C. AWS Global Accelerator
- D. 在两个 Region 各部署一个 Application Load Balancer

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**

- **为什么 C 正确**：**AWS Global Accelerator** 完美命中全部三大题眼：① 原生支持 **UDP/TCP 非 HTTP 协议**；② 提供全球唯一的 **2 个固定 Anycast 静态公网 IP** 供防火墙白名单；③ 流量走 AWS 私有骨干网，后端故障时**秒级自动切换且完全绕开客户端 DNS TTL 缓存**！
- **为什么 A 错**：CloudFront 仅支持 HTTP/HTTPS（不支持 UDP），且不提供固定静态 IP。
- **为什么 B 错**：Route 53 切换受制于客户端与运营商 DNS TTL 缓存，无法保证全网数秒内切换，也不提供固定静态 IP。
- **为什么 D 错**：ALB 仅工作在第 7 层（HTTP/HTTPS），不支持 UDP，且公网 IP 会动态变化。

</details>

---

### 第 4 题：SQS 降本优化与大文件异步处理
某保险公司的 Java 索赔系统使用 Amazon SQS Standard 队列解耦上传服务与后端理赔审核集群（EC2 Auto Scaling Group）。目前遇到三个问题：① 夜间队列为空时 SQS 账单居高不下；② 偶尔需要传递高达 8 MB 的理赔扫描 PDF；③ 高峰期审核太慢，希望自动扩容审核服务器。以下哪套改进方案最完整合理？

- A. 开启 SQS Short Polling，将 PDF 转成 Base64 直接放进 SQS，并按 EC2 磁盘使用率扩容
- B. 开启 SQS **Long Polling（`WaitTimeSeconds=20`）**；将 PDF 存入 **Amazon S3** 并在 SQS 消息中仅传递 S3 对象指针（或用 SQS Extended Client Library）；基于 SQS `ApproximateNumberOfMessagesVisible` 指标驱动 ASG 扩缩容
- C. 将队列改为 SQS FIFO 以自动支持 10 MB 消息，并开启加密消除空轮询费用
- D. 放弃 SQS，改为由上传服务直接通过同步 HTTP 轮询调用后端 EC2

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**

- **为什么 B 正确**：一箭三雕！① **Long Polling** 消除空轮询空响应，大幅削减 SQS API 账单；② SQS 单条消息硬上限为 **256 KB**，超过 256 KB 的大文件（8 MB PDF）标准解法就是**存 S3 + SQS 传指针（或用 Java SQS Extended Client Library）**；③ 按队列可见积压消息数触发 **ASG 自动扩容** 是最精准的弹性削峰设计。
- **为什么 A 错**：Short Polling 正是导致空轮询高账单的元凶；8 MB 转 Base64 会膨胀超 10 MB，远超 256 KB 报错。
- **为什么 C 错**：FIFO 队列单条上限同样是 256 KB，加密也不会降低空轮询次数。
- **为什么 D 错**：退回同步强耦合架构，高峰期会直接打垮审核集群并丢失索赔请求。

</details>

---

### 第 5 题：SNS Fan-out 解耦 vs 传统 RabbitMQ 迁云
某零售集团正在推进两项并行项目：
- **项目甲（全新云原生系统）**：电商订单创建后，需同时异步驱动库存扣减、积分累计、财务对账三个独立微服务，未来还会增加更多订阅方，要求零丢消息、独立扩容且免维护中间件服务器。
- **项目乙（老旧系统快速迁云）**：一套运行 10 年的本地 Java ERP 系统重度依赖 **RabbitMQ（AMQP 协议）**，团队没有时间改造业务代码，要求最快以托管方式迁移到 AWS。

两个项目应分别选用什么服务？

- A. 项目甲选 Amazon MQ；项目乙选 SQS + SNS
- B. 项目甲选 Amazon SNS Topic 扇出（Fan-out）至多个独立 SQS 队列；项目乙选 Amazon MQ（RabbitMQ 引擎）
- C. 两个项目都选 Amazon SQS Standard 队列直接广播
- D. 两个项目都选 AWS Step Functions

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**

- **为什么 B 正确**：① 项目甲是教科书级的 **SNS + 多 SQS Fan-out 扇出模式**——一次发布多方可靠持久化订阅，完全 Serverless 免维护；② 项目乙要求**不改代码且保留 AMQP/RabbitMQ 协议**迁移传统 Java 系统，正是 **Amazon MQ** 的唯一主场！
- **为什么 A 错**：刚好完全选反了。
- **为什么 C 错**：单个 SQS 队列是竞争消费（一条消息只被一个消费者拿走），无法直接给多个独立服务同时广播；且 SQS 不兼容 AMQP 协议。
- **为什么 D 错**：Step Functions 是状态机工作流编排工具，既不是发布订阅消息总线也不兼容 RabbitMQ/AMQP。

</details>

---

### 第 6 题：实时点击流免运维转 Parquet 写入 S3
一家大型资讯网站每秒产生数万条用户点击流 JSON 日志，架构师希望以**最少的开发与运维工作量**将这些日志近实时（延迟 1～2 分钟可接受）持续汇聚到 Amazon S3 数据湖中，并在写入 S3 之前自动将数据转换为 **Apache Parquet** 列式格式以方便后续 Athena 低成本查询。首选哪项服务？

- A. Amazon Kinesis Data Streams 搭配自建 EC2 集群运行 Java 程序消费并转换格式
- B. Amazon Data Firehose（原 Kinesis Data Firehose），直接配置目标为 S3 并开启内置 Parquet 格式转换
- C. Amazon SQS FIFO 队列搭配 AWS DMS 写入 S3
- D. Amazon MSK 集群搭配手动编写定时脚本批量上传 S3

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**

- **为什么 B 正确**：题干关键词是「**最少开发运维量**」「**近实时（1～2 分钟可接受）**」「**直写 S3**」「**自动转 Apache Parquet**」——**Amazon Data Firehose** 全部原生内置，完全 Serverless 免管分片、零代码直接把流数据转成 Parquet 落盘 S3！
- **为什么 A 错**：KDS 需要管分片容量，且自建 EC2 写转换程序运维和开发量都很高。
- **为什么 C 错**：SQS FIFO 有吞吐限制且不适合大数据流 ETL；DMS 用于数据库迁移，不消费 SQS。
- **为什么 D 错**：MSK 托管 Kafka 运维重且还需自写消费者与上传脚本。

</details>

---

[⬅️ 上一章：05. 数据库与缓存](05-databases-and-caching.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：07. 无服务器与容器](07-serverless-and-containers.md)
