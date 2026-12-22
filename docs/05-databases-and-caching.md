[⬅️ 上一章：04. S3 与存储全家桶](04-s3-and-storage.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：06. DNS、CDN 与异步解耦](06-dns-cdn-and-decoupling.md)

> 🔬 **动手巩固**：学完本章后，强烈建议立刻完成 [配套实验 4：Java Spring Boot 全栈上云实战](../labs/lab04-java-springboot-full-stack.md)，亲手把 Spring Boot 接入私有子网 RDS 与弹性架构！

---

# 第 5 章：数据库全景与缓存架构（RDS / Aurora / DynamoDB / ElastiCache）

> **SAA-C03 考纲定位**：本章横跨 **Domain 2（高弹性架构 26%）**、**Domain 3（高性能架构 24%）** 与 **Domain 4（成本优化 20%）**，是真题命中率最高的章节之一。几乎每套真题都会出现 **8～12 道**与数据库选型、高可用故障转移、读写扩展及缓存策略直接相关的场景题。
>
> **日本 IT 职场视角**：在日本 Web 企业与 SIer 项目中，**Spring Boot + Amazon Aurora (MySQL/PostgreSQL) + ElastiCache (Redis)** 是最经典的线上主力架构，而高并发活动页、IoT 日志与 Serverless 微服务则大量采用 **DynamoDB**。掌握本章不仅能稳拿考试高分，还能直接听懂日本架构评审会里的「冗長化（冗余高可用）」「フェイルオーバー（故障转移）」「リードレプリカ（只读副本）」等核心术语。

---

## 5.1 Amazon RDS：全托管关系型数据库（RDBMS）

对于习惯在本地安装 MySQL/PostgreSQL 的 Java 开发者来说，**Amazon RDS（Relational Database Service）** 就是 AWS 帮你把数据库服务器、操作系统、补丁、备份与主备切换全部接管的托管服务。

### 支持的 6 大数据库引擎

| 引擎 | 常见定位与 Java 场景 |
| :--- | :--- |
| **MySQL** | 互联网与日本中小型 Web 系统最常见 |
| **PostgreSQL** | 复杂查询、JSONB、地理信息，日本新项目极受欢迎 |
| **MariaDB** | MySQL 社区开源分支，无缝替换 |
| **Oracle** | 传统日本大型金融/基干系统（支持自带许可证 BYOL 或 License Included） |
| **Microsoft SQL Server** | 企业内部 .NET / 传统业务系统 |
| **IBM Db2** | 传统大型企业核心系统迁移上云 |

### 托管边界与核心特性（必考！）

- **AWS 帮你管什么**：底层硬件、OS 安装与安全补丁、数据库安装与版本升级、自动每日备份（保留 1～35 天）+ 每 5 分钟事务日志备份（支持 **Point-in-Time Recovery，PITR** 精确恢复到任意一秒）、监控指标（CloudWatch）。
- **你需要管什么**：表结构与 SQL 调优、索引设计、参数组（Parameter Group）、安全组放行与数据库账号权限。
- **Storage Auto Scaling（存储自动扩容）**：开启后，当 RDS 剩余磁盘低于阈值（如 10%）且持续至少 5 分钟时，AWS 会自动无停机扩展底层 EBS 容量。只需设置 **Maximum Storage Threshold（最大上限）** 防止异常写入把账单打爆。考题看到「数据库负载不可预测且不想因磁盘写满停机」，直接选开启 **RDS Storage Auto Scaling**。
- **安全与认证**：
  - 支持 KMS 静态加密与 TLS/SSL 传输加密。
  - 支持 **IAM Database Authentication**（MySQL / PostgreSQL / MariaDB）：Java 应用使用 IAM Role 换取有效期 **15 分钟**的临时认证 Token 登录数据库，彻底告别配置文件明文密码。

> [!WARNING]
> **SAA-C03 高频陷阱 1：RDS 绝对不支持 SSH 登录底层操作系统！**
> 如果考题要求「**需要 SSH 登录数据库服务器安装自定义 OS 内核模块、定制文件系统插件或底层调试工具**」，标准 RDS 直接排除！此时必须选择在 **EC2 上自建数据库**（或若题目特指 Oracle/SQL Server 且需要有限 OS 访问权限，可选择 **RDS Custom**）。

> [!IMPORTANT]
> **SAA-C03 高频陷阱 2：如何给一台“未加密的现有 RDS 实例”开启静态加密？**
> RDS 无法原地直接勾选加密！标准四步流程必背：
> 1. 对未加密的 RDS 创建**手动快照（Snapshot）**；
> 2. **复制（Copy）**该快照，并在复制时勾选 **KMS 加密**；
> 3. 从加密后的快照**恢复（Restore）**出新的加密 RDS 实例；
> 4. 将应用连接指向新实例并下线旧库。

---

## 5.2 RDS Multi-AZ vs Read Replica（SAA TOP 3 必考对决！）

这是 SAA 考试出镜率最高的一组对比，哪怕死记硬背也必须做到一秒区分！

| 对比维度 | **RDS Multi-AZ（多可用区部署）** | **RDS Read Replica（只读副本）** |
| :--- | :--- | :--- |
| **核心目标** | **高可用（HA）与容灾（DR）**（日语：冗長化・フェイルオーバー） | **扩展读性能（Read Scalability）**、分担主库报表/查询压力 |
| **数据复制方式** | **同步复制（Synchronous）**，RPO 接近 0，零数据丢失 | **异步复制（Asynchronous）**，存在毫秒～秒级最终一致延迟 |
| **Endpoint 变化** | **同一个 DNS Endpoint**！故障切换时 AWS 自动修改 DNS 解析指向新主库，应用无需改 JDBC URL | **独立的 Endpoint**！Java 应用必须显式改造代码（如 Spring 读写分离路由）将 `SELECT` 发往副本地址 |
| **备库能否读流量** | 传统 Multi-AZ DB Instance 的 Standby 节点**绝对不可用于业务读取**！（注：更新的 Multi-AZ DB Cluster 含 2 个可读备库，但传统考题考 Multi-AZ 默认指单备不可读） | **专门用来承接读流量**（如 BI 报表、商品详情查询、批量导出） |
| **跨 Region 支持** | **不支持**（只能在同一个 Region 内的不同 AZ 之间） | **支持跨 Region**！可同时实现「全球用户就近读 + 跨区域灾备」 |
| **副本数量** | 传统模式固定 1 主 1 备 | MySQL/PostgreSQL/MariaDB 最多 **5 个**（Oracle/SQL Server 也支持多副本；Aurora 最多 15 个） |
| **故障转移（Failover）** | **全自动**（通常 **60～120 秒**完成） | **不自动切换**，但可以手动将 Read Replica **提升（Promote）** 为独立可读写主库 |
| **额外优势** | 自动备份从 Standby 节点拉取，不抢占主库 I/O | 跨 Region 复制会产生跨区流量费；同 Region 跨 AZ 复制**免费** |

> [!TIP]
> **Java 架构师实战贴士**：
> 在 Spring Boot 中，**Multi-AZ** 对你的 `application.yml` 几乎透明（但切记把 JVM DNS 缓存时间 `networkaddress.cache.ttl` 调短如 30 秒，否则故障切换后 JVM 可能还死抓旧 IP 不放！）；而要利用 **Read Replica**，则需要通过 `AbstractRoutingDataSource` 或 AWS JDBC Wrapper 实现读写分离。
>
> **组合拳**：生产环境通常**同时开启 Multi-AZ（保命）+ Read Replica（抗读高并发）**！

---

## 5.3 Amazon RDS Proxy（Java 后端与 Serverless 连接池救星）

在传统 Java 单体应用中，几台 Tomcat 各开一个 50 连接的 **HikariCP 连接池**，MySQL 轻松扛住。但到了云原生微服务或 **AWS Lambda** 场景下，突发流量一瞬间拉起 2000 个 Lambda 实例，每个实例新建一个 JDBC 连接，几秒内就能把 RDS 的 `max_connections` 打爆报错 `Too many connections`！

**Amazon RDS Proxy** 本质上就是 AWS 提供的**全托管、高可用、集中式云端数据库连接池（可以类比为云端共享版 HikariCP）**：

1. **连接多路复用（Connection Pooling）**：将成千上万个应用/Lambda 逻辑连接复用为少量后端真实数据库连接，极大降低 RDS CPU 与内存开销。
2. **极速故障转移**：RDS/Aurora 发生 Failover 时，RDS Proxy 自动将请求直接路由至新主库并保留客户端连接，**故障转移时间最高缩短 66% 以上**，且绕开 DNS TTL 缓存延迟！
3. **集中式安全**：强制要求应用使用 **IAM 认证**，数据库真实凭据统一托管在 **AWS Secrets Manager** 中，消除密码泄露风险。
4. **纯私有部署**：RDS Proxy **绝不可直接公开到公网**，只能从同一个 VPC 内部访问。

> [!IMPORTANT]
> **考题秒选信号**：题干只要出现「**Lambda 突发高并发导致 RDS 连接数耗尽**」或「**希望最小化代码改动且大幅缩短 RDS 故障转移恢复时间**」，立刻锁定 **Amazon RDS Proxy**！

---

## 5.4 Amazon Aurora：AWS 云原生旗舰关系型数据库

**Amazon Aurora** 是 AWS 针对云环境从底层彻底重写的企业级关系型数据库，**100% 兼容 MySQL（最高 5 倍吞吐）和 PostgreSQL（最高 3 倍吞吐）**，价格仅为商业数据库（Oracle/SQL Server）的约十分之一。

### 颠覆性的存储与计算解耦架构

传统 RDS 的每个副本都要维护自己独立的一份 EBS 数据卷并重放日志；而 Aurora 的所有计算实例（1 个 Writer + 最多 15 个 Reader）**共享同一个分布式集群存储卷（Shared Cluster Volume）**：

- **跨 3 个 AZ 存储 6 份副本**（每个 AZ 各存 2 份）：
  - **写容错（Quorum 4/6）**：最多丢失 **2 份副本**仍可正常写入（哪怕一整个 AZ 彻底断电！）。
  - **读容错（Quorum 3/6）**：最多丢失 **3 份副本**仍可正常读取。
  - 存储具备**自愈能力（Self-Healing）**，后台自动点对点修复损坏磁盘块。
- **自动弹性扩容**：初始仅 10 GB，随数据写入按 10 GB 步长自动扩至最高 **128 TiB**，无需提前预估容量。
- **多达 15 个超低延迟只读副本**：因为共享同一份底层存储，只读副本几乎没有磁盘复制开销，复制延迟通常 **< 10～20 毫秒**！且支持 **Auto Scaling** 自动增减只读副本数量。
- **超快自动故障转移**：主节点故障时，自动选举只读副本接管（通常 **< 30 秒**）。

### Aurora 必考进阶功能

| 功能 | 核心原理与高频考题场景 |
| :--- | :--- |
| **Cluster Endpoint（Writer）** | 始终指向当前唯一主写节点，切换后自动更新 |
| **Reader Endpoint** | 对所有只读副本做**连接级负载均衡**（自动把新建的读连接分摊给各副本） |
| **Custom Endpoints（自定义端点）** | 将特定大规格只读副本（如 `db.r6g.4xlarge`）划成一个独立分组专跑 **BI 复杂报表分析**，与普通线上读请求物理隔离，避免慢 SQL 拖垮核心业务！ |
| **Aurora Serverless v2** | 按 **ACU（Aurora Capacity Units）** 实现**毫秒级细粒度自动扩缩容**（支持缩容到 0 ACU 暂停计算计费），极适合**不可预测的突发流量、间歇性业务、开发/测试环境**！ |
| **Aurora Global Database** | 基于存储层直接跨 AWS Region 复制，跨区延迟通常 **< 1 秒**；支持最多 **5 个辅助 Region**（每个辅助区最多 16 个只读副本）；跨区灾难恢复 **RTO < 1 分钟**；支持 Write Forwarding（辅助区写请求自动转发回主区）。 |
| **Aurora Cloning（快速克隆）** | 采用 **Copy-on-Write（写时复制）** 协议，几分钟内从生产库克隆出一套独立的测试/预发库，初始几乎不占额外存储空间，比 Snapshot 恢复快得多且省钱！ |
| **Aurora Backtrack（回溯）** | （仅 Aurora MySQL）像“时间机器”一样原地把数据库回退到几分钟前（比如误删表 `DROP TABLE`），无需从快照重建新库！ |

---

## 5.5 Amazon DynamoDB：Serverless NoSQL 核心

如果你的 Java 业务面临双十一级别的超高并发、不需要复杂多表 `JOIN`、只需要极其稳定的低延迟读写，**Amazon DynamoDB** 就是 AWS 给出的终极答案。

### 核心特性与数据模型

- **全托管 Serverless**：免运维服务器、免打补丁、数据默认**跨 3 个 AZ 同步复制**（天然高可用）、容量自动无限水平扩展。
- **极致稳定性能**：无论数据量是 1 GB 还是 100 TB，始终保持 **个位数毫秒（Single-digit millisecond）** 读写延迟。
- **数据模型**：表（Table）-> 项（Item，类比一行/一个 JSON 文档）-> 属性（Attribute，无固定 Schema）。**单条 Item 最大限制 400 KB**（若要存大图片或大文本，把文件存 **S3**，DynamoDB 只存 S3 路径指针！）。
- **主键（Primary Key）设计的两种形式**：
  1. **单一主键**：仅包含 **Partition Key（分区键 / Hash Key）**，如 `userId`（唯一标识一条记录）。
  2. **复合主键**：**Partition Key + Sort Key（排序键 / Range Key）**，如 `userId` + `orderTimestamp`，可高效按同一用户的下单时间范围查询。
  - **高基数原则**：Partition Key 必须具备均匀分布的高基数（如 `orderId`、`userId`），切忌选只有几个枚举值的字段（如 `status`），否则会引发热点分区限流。

### 容量计费模式对比（考题超高频！）

| 容量模式 | 计费与扩缩机制 | 适用场景（考题秒选词） |
| :--- | :--- | :--- |
| **Provisioned Mode（预置模式）** | 提前规划每秒读/写容量单位（**RCU / WCU**），强烈建议配合 **Auto Scaling** 应对常规波动 | **流量平稳、可预测**；可购买 Reserved Capacity 进一步省钱 |
| **On-Demand Mode（按需模式）** | 完全免容量规划，按实际发生的每次读写请求付费，瞬间承接爆发流量 | **全新上线未知流量、突发尖峰不可预测（如秒杀/活动页）、大部分时间闲置偶尔突发**（单次请求比预置贵，但无闲置浪费） |

> [!NOTE]
> **读一致性计费细节**：DynamoDB 默认为 **Eventually Consistent Read（最终一致性读）**，1 RCU = 每秒读 2 次 4 KB 数据；若强需求最新结果可指定 **Strongly Consistent Read（强一致性读）**，消耗翻倍（1 RCU = 每秒读 1 次 4 KB）。

### 二级索引：LSI vs GSI

| 对比维度 | **LSI（Local Secondary Index）** | **GSI（Global Secondary Index）** |
| :--- | :--- | :--- |
| **Partition Key** | 必须与主表 **相同**，仅更换 Sort Key | 可以使用完全 **不同** 的 Partition Key 和 Sort Key |
| **创建时间限制** | **只能在建表时创建**，建表后无法新增或删除！ | **建表后随时可以创建、修改或删除** |
| **吞吐量共享** | 与主表共享 RCU/WCU | 拥有自己独立的 RCU/WCU 配额 |
| **一致性读取** | 支持最终一致和 **强一致性读** | 仅支持 **最终一致性读** |

### DynamoDB 必考四大高阶组件

1. **DAX（DynamoDB Accelerator）**：
   - 全托管、高可用的 **DynamoDB 专属内存缓存集群**，将读取延迟从毫秒降至 **微秒级（Microseconds）**。
   - **API 完全兼容**，Java SDK 只需换一下客户端 Endpoint，业务代码零重构！
   - **必考限制**：**只加速读取（缓存最终一致性读与 Query），不适用于写密集型业务或要求强一致性读的场景！**
2. **DynamoDB Streams + AWS Lambda**：
   - 记录表内所有新增、修改、删除操作流（默认保留 **24 小时**），无缝触发 Lambda 实现事件驱动架构（例：新用户注册入表 -> 自动发欢迎邮件 / 自动把文档同步写入 OpenSearch 建全文索引）。
3. **DynamoDB Global Tables**：
   - 跨多个 AWS Region 的 **多活（Active-Active）双向自动复制**（需先启用 Streams），让东京、欧美、新加坡的全球用户都能在本地 Region 低延迟读写。
4. **TTL（Time to Live，生存时间）**：
   - 指定一个 Unix 时间戳属性，过期后 DynamoDB 在后台自动删除过期 Item。
   - **核心考点**：**TTL 自动删数据完全免费，不消耗任何 WCU！**（最适合自动清理 Web Session、临时验证码、历史日志）。

---

## 5.6 Amazon ElastiCache：全托管内存缓存（Redis vs Memcached）

对于 Java 开发者而言，引入 **Redis** 做热点数据缓存、分布式 Session、分布式锁或排行榜早已是标配。**Amazon ElastiCache** 帮你全托管缓存集群，彻底省去主从搭建、哨兵配置与故障恢复的苦活。

### Redis（含 Valkey 兼容引擎）vs Memcached 终极对比表

> [!NOTE]
> AWS ElastiCache 现已提供开源兼容 Redis 协议的 **Valkey** 引擎（性价比更高），在 SAA-C03 考试题干中仍以 **ElastiCache for Redis** vs **ElastiCache for Memcached** 作为核心考点对比。

| 对比维度 | **ElastiCache for Redis** | **ElastiCache for Memcached** |
| :--- | :--- | :--- |
| **架构与线程** | 核心命令单线程为主（配 I/O 线程），支持集群分片（Cluster Mode） | **原生多线程架构**，单节点充分利用多核 CPU 垂直扩展 |
| **数据结构** | 极其丰富：String、Hash、List、Set、**Sorted Set（排行榜！）**、Bitmap、Geospatial | 仅支持最简单的 **Key-Value** 对象缓存 |
| **高可用与多可用区** | **支持 Multi-AZ 自动故障转移** + 最多 5 个只读副本 | **不支持高可用/复制**，节点挂掉即丢失该分片缓存 |
| **数据持久化与备份** | **支持**（AOF/RDB 快照备份与恢复） | **不支持**（纯易失性内存） |
| **高级特性** | Pub/Sub 发布订阅、Lua 脚本、事务、**Redis AUTH Token + IAM 认证 + TLS 加密** | 简单轻量，SASL 认证 |
| **考题秒杀口诀** | **排行榜（Leaderboard）、Session 持久化、高可用 Multi-AZ、数据备份、复杂结构 -> 必选 Redis！** | **最简单的纯对象缓存、无需持久化和高可用、要求原生多线程水平切分 -> 选 Memcached！** |

### 两大经典缓存读写策略

1. **Lazy Loading（Cache-Aside，懒加载）**：
   - 读请求先查缓存；命中（Hit）直接返回；未命中（Miss）查 RDS 后顺手写入缓存再返回。
   - **优点**：只缓存真正被访问的热点数据，节点挂掉不致命。
   - **缺点**：首次访问有 3 次网络跳转延迟；数据更新后缓存可能短暂变脏（务必结合合理的 **TTL** 过期时间缓解）。
2. **Write-Through（写穿透）**：
   - 每次写入/更新数据库时，同步更新缓存。
   - **优点**：缓存永远新鲜，无脏数据。
   - **缺点**：每次写操作都要写两遍（写入延迟变高），且大量没人读的冷数据占满昂贵内存（通常搭配 TTL 淘汰冷数据）。

> [!TIP]
> **ElastiCache 经典架构模式**：除了给 RDS 挡读流量外，它还是实现 **EC2 / ECS 无状态化（Stateless）** 的核心组件——把 Tomcat / Spring Session 集中存进 ElastiCache for Redis（或 DynamoDB），这样 Auto Scaling 随时扩容或销毁后端服务器都不会导致用户掉线！

---

## 5.7 专用数据库一句话秒选表 + 数据库不停机迁移（DMS & SCT）

AWS 提倡 **Purpose-Built Databases（专用数据库理念）**：不要拿 MySQL 硬扛全文搜索、图计算和 PB 级数仓。记住下面这张速查表，考题 3 秒锁定答案！

| 数据库 / 分析服务 | 类型 | 一句话秒选场景（真题高频词） |
| :--- | :--- | :--- |
| **Amazon Redshift** | OLAP 列式数据仓库 | **PB 级海量历史数据 BI 报表与复杂 SQL 聚合分析**（基于 PostgreSQL 生态，支持 Redshift Serverless 和 Redshift Spectrum 直接联合查询 S3） |
| **Amazon Athena** | Serverless SQL 查询引擎 | **无需建库建服务器，直接用标准 SQL 临时/即席查询 S3 中的海量日志/CSV/JSON！** 按扫描数据量计费（约 5 美元/TB），**转为 Parquet/ORC 列式格式 + Gzip/Snappy 压缩 + 分区目录可省 90%+ 费用并大幅提速！** |
| **Amazon DocumentDB** | 托管文档数据库 | 本地 **MongoDB** 应用需要平滑托管上云（兼容 MongoDB API，底层类似 Aurora 存储架构） |
| **Amazon Neptune** | 托管图数据库 | **高度关联的网络关系查询**：社交好友二度推荐、知识图谱、金融反欺诈资金环路检测 |
| **Amazon Timestream** | Serverless 时序数据库 | **IoT 传感器每秒百万级指标采集、DevOps 监控时序数据**，自带热内存/冷磁介质自动生命周期分层 |
| **Amazon OpenSearch Service** | 全文检索与日志分析 | （原 Elasticsearch Service）**站内商品模糊/分词全文搜索、自动补全、实时 ELK 日志聚合与可视化仪表盘** |

### 数据库不停机迁移双雄：AWS DMS 与 AWS SCT

- **AWS DMS（Database Migration Service）**：
  - 将本地或云端数据库迁移至 AWS（RDS / Aurora / Redshift / S3 / DynamoDB 等）。
  - **最大杀手锏**：支持 **Full Load（全量迁移）+ CDC（Change Data Capture，持续增量复制）**！迁移期间源数据库**全程保持在线可读写**，最终只需极短时间切换连接即可实现**近零停机（Near-Zero Downtime）割接**。
- **AWS SCT（Schema Conversion Tool）**：
  - **同构迁移**（如本地 MySQL -> RDS MySQL）：**不需要 SCT**，直接用 DMS！
  - **异构迁移**（如本地 **Oracle -> Aurora PostgreSQL** 或 **SQL Server -> Aurora MySQL**）：数据库引擎不同，表定义、视图、存储过程、触发器语法不兼容——**必须先用 AWS SCT 自动转换 Schema 与存储过程，再用 DMS 迁移数据！**

---

## 5.8 数据库选型决策流程图

```mermaid
flowchart TD
    Start["业务需要什么数据存储或查询?"] --> Q1{"是否需要强事务 ACID 与复杂关系 SQL?"}
    Q1 -->|"是"| Q2{"是联机事务 OLTP 还是 PB 级 BI 分析 OLAP?"}
    Q2 -->|"OLAP 报表分析"| Q_OLAP{"数据是否直接放在 S3 做按需即席查询?"}
    Q_OLAP -->|"是: 无服务器按扫描付费"| Athena["Amazon Athena (配 Parquet 列式压缩)"]
    Q_OLAP -->|"否: 企业级 PB 数仓"| Redshift["Amazon Redshift"]
    Q2 -->|"OLTP 事务业务"| Q_OS{"是否需要 SSH 登录底层 OS 装自定义模块?"}
    Q_OS -->|"是"| EC2DB["EC2 自建数据库"]
    Q_OS -->|"否"| Q_Aur{"MySQL/PG 且追求云原生极致性能或全球低延迟?"}
    Q_Aur -->|"是"| Aurora["Amazon Aurora (高并发/Serverless v2/Global DB)"]
    Q_Aur -->|"否: 含 Oracle/SQL Server"| RDS["Amazon RDS (Multi-AZ 高可用 + Read Replica 扩读)"]

    Q1 -->|"否"| Q3{"核心访问特征是什么?"}
    Q3 -->|"微秒级热点缓存/排行榜/Session"| Redis["Amazon ElastiCache (Redis/Memcached)"]
    Q3 -->|"高并发 Serverless 键值/文档/毫秒级"| DDB["Amazon DynamoDB (+ DAX 微秒读 / TTL)"]
    Q3 -->|"MongoDB 兼容文档"| DocDB["Amazon DocumentDB"]
    Q3 -->|"社交/反欺诈图关系"| Neptune["Amazon Neptune"]
    Q3 -->|"全文搜索/日志分析"| OpenSearch["Amazon OpenSearch Service"]
    Q3 -->|"IoT 时序指标"| Timestream["Amazon Timestream"]
```

---

## 5.9 本章自测（6 道 SAA-C03 场景模拟真题）

### 第 1 题：RDS 读压力与高可用架构设计
一家东京电商公司使用单 AZ 的 Amazon RDS for PostgreSQL 作为核心订单数据库。近期大促期间，运营团队频繁运行复杂的销售统计报表，导致前台用户下单响应极其缓慢。同时，架构师还要求系统在单个可用区发生故障时能自动恢复且不丢失已提交订单。最合理的架构方案是什么？

- A. 开启 RDS Multi-AZ 部署，并将运营报表查询直接指向 Standby 备用节点
- B. 开启 RDS Multi-AZ 部署，并创建一个 RDS Read Replica 专门承接运营报表查询
- C. 创建两个 RDS Read Replica，分别处理写订单和运营报表，并依靠 Read Replica 实现自动故障转移
- D. 开启 RDS Storage Auto Scaling 并将实例规格降级以节省成本

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**

- **为什么 B 正确**：本题同时提出了两个需求——① **单 AZ 故障自动恢复且零数据丢失** -> 必须开启 **RDS Multi-AZ**（同步复制 + 自动故障转移）；② **卸载运营团队的只读报表压力** -> 必须创建 **RDS Read Replica** 并让报表系统连接副本的独立 Endpoint。
- **为什么 A 错**：经典必考陷阱！传统 RDS Multi-AZ 的 Standby 节点**不可用于承接读流量**，它只做热备容灾。
- **为什么 C 错**：Read Replica 是**只读的**（不能处理写订单），且采用**异步复制**、不会自动故障转移（无法满足零数据丢失自动容灾）。
- **为什么 D 错**：Storage Auto Scaling 只解决磁盘空间不足，无法解决读算力争抢和单 AZ 宕机问题。

</details>

---

### 第 2 题：Serverless 连接风暴与故障切换优化
一个 Java 团队基于 API Gateway 和 AWS Lambda 构建了高并发抢购微服务，后端连接 Amazon Aurora PostgreSQL。在压测中发现，每当流量骤增时，大量新启动的 Lambda 函数会瞬间耗尽数据库最大连接数，且主节点发生故障转移时应用报错持续时间过长。以下哪种方案能以最少代码改动同时解决这两个问题？

- A. 在每个 Lambda 函数内部引入更大的 HikariCP 连接池
- B. 在 Lambda 与 Aurora 之间部署 Amazon ElastiCache for Memcached
- C. 在 Lambda 与 Aurora 之间部署 Amazon RDS Proxy，让所有 Lambda 通过 Proxy 访问数据库
- D. 将 Aurora 替换为 Amazon Redshift

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**

- **为什么 C 正确**：**Amazon RDS Proxy** 是专为解决高并发/Serverless 连接风暴而生的全托管集中式连接池，既能通过连接复用防止打爆数据库 `max_connections`，又能保留客户端会话、绕开 DNS 缓存，将故障转移时间缩短高达 **66% 以上**，且应用几乎只需修改连接字符串。
- **为什么 A 错**：每个 Lambda 容器是隔离运行的，调大单函数内本地连接池反而会雪上加霜，更快耗尽数据库总连接数！
- **为什么 B 错**：Memcached 是缓存而非数据库连接池，无法处理写连接风暴或加速数据库主备故障转移。
- **为什么 D 错**：Redshift 是 OLAP 分析型数仓，绝对不适合高并发 OLTP 抢购交易。

</details>

---

### 第 3 题：跨区域极速灾备与全球低延迟读取
一家跨国金融科技公司在东京（`ap-northeast-1`）运行核心 MySQL 业务，现计划向欧洲扩张。要求：欧洲用户能够就近低延迟读取数据，同时当东京整个 Region 发生极端灾难时，欧洲必须能在 **1 分钟以内（RTO < 1 min）** 接管写入且数据复制延迟保持在 **1 秒以内**。应该选择哪种方案？

- A. 使用 RDS for MySQL 并在法兰克福 Region 创建跨区域 Read Replica
- B. 迁移到 Amazon Aurora MySQL 并配置 Aurora Global Database，在法兰克福部署辅助 Region
- C. 迁移到 Amazon Aurora MySQL 并仅开启单 Region Multi-AZ
- D. 在东京和法兰克福的 EC2 上自建 MySQL，每小时通过 S3 同步全量备份

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**

- **为什么 B 正确**：**Aurora Global Database** 基于专用存储层直接跨区域复制，跨区延迟通常 **< 1 秒**，辅助区域提供本地低延迟只读副本，且主区故障时可在 **< 1 分钟（RTO）** 内将辅助区提升为新主写区域，完美命中全部指标！
- **为什么 A 错**：标准 RDS 跨区只读副本基于逻辑 binlog 复制，高写负载下延迟常高于 1 秒，且手动提升时间远大于 1 分钟。
- **为什么 C 错**：Multi-AZ 只防单 AZ 故障，无法跨 Region 容灾，也无法让欧洲用户就近读。
- **为什么 D 错**：每小时同步一次 RPO 高达 1 小时，恢复时间也远超 1 分钟且运维沉重。

</details>

---

### 第 4 题：DynamoDB 性能提速与自动过期清理
某在线手游后端采用 Amazon DynamoDB 存储玩家装备信息与临时登录令牌（Token）。近期随着新版本发布，读取玩家装备信息的并发暴增 10 倍，需要以最少的代码改动将最终一致性读取延迟从毫秒级优化到**微秒级**；同时希望系统能**零额外费用**自动清除超过 24 小时的过期临时令牌。最佳组合方案是什么？

- A. 在 DynamoDB 前方部署 DAX（DynamoDB Accelerator），并在令牌表上启用 DynamoDB TTL
- B. 在 DynamoDB 前方部署 Amazon ElastiCache for Redis，并编写定时 Lambda 每小时扫描全表删除过期令牌
- C. 为表添加多个 LSI 索引，并将容量模式切换为 Provisioned
- D. 开启 DynamoDB Streams 触发 AWS Step Functions 等待 24 小时后调用 `DeleteItem`

<details>
<summary>点击查看答案与解析</summary>

**正确答案：A**

- **为什么 A 正确**：① **DAX** 与 DynamoDB API 完全兼容（改动最少），专门将最终一致性读取加速至**微秒级**；② **DynamoDB TTL** 根据时间戳属性后台自动清除过期数据，**完全免费且不消耗 WCU**。
- **为什么 B 错**：引入 Redis 需要改写应用缓存逻辑（非最少改动），且定时 `Scan` 全表加 `DeleteItem` 会消耗大量 RCU/WCU 产生高额账单。
- **为什么 C 错**：LSI 不能在建表后添加，且无法将延迟从毫秒降至微秒。
- **为什么 D 错**：Step Functions 按状态转换计费且 `DeleteItem` 消耗 WCU，远不如免费内置的 TTL。

</details>

---

### 第 5 题：游戏实时排行榜与高可用缓存选型
一家日本游戏开发商正在构建全服积分实时排行榜（Leaderboard），需要毫秒级按分数排序展示前 100 名玩家，且该缓存层必须具备**多可用区自动故障转移**与**每日快照持久化备份**能力，以防节点宕机导致全服榜单瞬间清空。应该选用哪种服务？

- A. Amazon ElastiCache for Memcached
- B. Amazon ElastiCache for Redis（开启 Multi-AZ 与自动备份）
- C. Amazon DynamoDB Accelerator (DAX)
- D. Amazon Athena

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**

- **为什么 B 正确**：**ElastiCache for Redis** 原生内置 **Sorted Set（有序集合）** 数据结构，天生适合实时排行榜；同时支持 **Multi-AZ 自动故障转移** 和 **RDB/AOF 持久化备份**。
- **为什么 A 错**：Memcached 只支持简单 Key-Value（无 Sorted Set），且**既不支持 Multi-AZ 故障转移也不支持快照持久化**。
- **为什么 C 错**：DAX 只是 DynamoDB 的读缓存层，本身不提供内存有序集合排行榜功能。
- **为什么 D 错**：Athena 是离线/即席查询 S3 的 SQL 分析引擎，延迟在秒级以上，不适合实时游戏排行榜。

</details>

---

### 第 6 题：传统 Oracle 零停机迁云与 S3 历史日志低成本分析
一家制造企业计划将本地机房运行的 **Oracle 数据库** 迁移至云端 **Amazon Aurora PostgreSQL**，要求迁移期间本地业务几乎不停机；同时，企业每年产生 50 TB 的设备原始 JSON 日志存放在 Amazon S3，数据分析师每月只需运行几次临时 SQL 统计，希望以**最低成本且免维护服务器**的方式完成查询。最佳方案是？

- A. 直接用 AWS DMS 迁移 Oracle 数据，并用 Amazon RDS MySQL 导入 S3 日志进行 SQL 查询
- B. 先用 AWS SCT 转换数据库结构与存储过程，再用 AWS DMS 开启持续复制（CDC）迁移数据；将 S3 日志转为 Apache Parquet 列式压缩格式后使用 Amazon Athena 查询
- C. 将 Oracle 导出 SQL 文件上传到 S3 再手工建表；启动常驻的 10 节点 Amazon Redshift 集群查询 S3 日志
- D. 使用 AWS DataSync 复制 Oracle 数据文件到 Aurora；使用 AWS Glue 直接替代全部查询

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**

- **为什么 B 正确**：① Oracle -> Aurora PostgreSQL 属于**异构数据库迁移**，必须先用 **AWS SCT** 转换表结构/存储过程，再配 **AWS DMS + CDC** 实现近零停机持续同步；② 每月仅临时查几次 S3 海量数据，**Amazon Athena** 无服务器按扫描量计费最省运维和闲置费，搭配 **Parquet 列式压缩** 可把扫描体积和费用压低 90% 以上！
- **为什么 A 错**：异构迁移缺少 SCT 无法转换 Oracle 特有语法/存储过程；把 50 TB 日志导入 RDS 成本极高且性能极差。
- **为什么 C 错**：手工导出导入停机时间极长；每月仅查几次却常驻 10 节点 Redshift 集群会产生巨额闲置账单。
- **为什么 D 错**：DataSync 用于文件级传输（NFS/SMB/S3/EFS），不能迁移关系型数据库引擎数据。

</details>

---

[⬅️ 上一章：04. S3 与存储全家桶](04-s3-and-storage.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：06. DNS、CDN 与异步解耦](06-dns-cdn-and-decoupling.md) | [🔬 配套实验 4：Java 全栈上云](../labs/lab04-java-springboot-full-stack.md)
