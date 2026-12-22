[⬅️ 模拟卷一](mock-exam-01-secure-resilient.md) | [🏠 返回目录](../README.md) | [📖 赴日 AWS 术语表](../cheatsheets/japan-it-aws-glossary.md)

# SAA-C03 全真模拟卷二：高性能架构（Domain 3）+ 成本优化（Domain 4）+ 综合难题

> [!IMPORTANT]
> **模拟考试规则与达标线**
> - **题量与构成**：共 **30 题**（25 道单选题 + 5 道多选题），重点覆盖 **Domain 3 高性能架构（24%，第 1～15 题）** 与 **Domain 4 成本优化及跨领域综合架构（20%，第 16～30 题）**。
> - **建议计时**：**60 分钟**（严格控制平均每题 2 分钟）。
> - **目标分数**：**24 / 30 题以上（正确率 80%+）**。如果卷一和卷二均稳定达到 24/30 以上，你已具备一次性通过 SAA-C03 真实考试的实力！
> - **审题铁律**：Domain 3 题盯着 **「亚毫秒 / 百万并发 / 高 IOPS / 低延迟 / 无服务器 / 解耦」**；Domain 4 题盯着 **「最具成本效益（Most cost-effective）/ 最低运营成本 / 无固定承诺 / 可容忍中断」**。

---

## 第一部分：Domain 3 高性能架构设计（第 1～15 题）

### 第 1 题（单选）
一家金融机构在 EC2 实例上自建核心高频清算数据库（OLTP），要求底层块存储必须持续提供 **120,000 IOPS**、**亚毫秒级读写延迟（Sub-millisecond latency）**，并且支持持久化数据存储与定期 EBS 快照备份。架构师应选择哪种 Amazon EBS 卷类型？

- A. General Purpose SSD（`gp3`）
- B. Provisioned IOPS SSD（`io2 Block Express`）
- C. Throughput Optimized HDD（`st1`）
- D. Cold HDD（`sc1`）

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`核心 OLTP 数据库`、`120,000 IOPS`、`亚毫秒级延迟`、`持久快照`
- **解析与逐项排除**：
  - **B 正确**：**EBS `io2 Block Express`** 专为极端高性能关键任务数据库（SAP HANA、Oracle、高频 OLTP）设计，单卷最高支持 **256,000 IOPS**、4,000 MB/s 吞吐、**亚毫秒级延迟**和 99.999% 持久性，且支持标准 EBS 快照。
  - **A 错误**：`gp3` 单卷上限仅为 **16,000 IOPS**（远低于 120,000 IOPS），适合通用型启动盘和常规中小型数据库。
  - **C 错误**：`st1` 是吞吐优化型机械硬盘（HDD），最高仅 500 IOPS，适合大数据顺序吞吐（Kafka/日志），绝不适合高随机 IOPS 的 OLTP 数据库。
  - **D 错误**：`sc1` 是冷数据 HDD，IOPS 上限更低（250 IOPS），仅用于极少访问的大容量顺序归档数据。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

### 第 2 题（单选）
某实时量化风控计算引擎运行在一组无状态的计算型 EC2 实例上。计算过程中每个节点需要频繁读写大量临时中间矩阵数据（Scratch Data），要求**极致的本地随机读写 IOPS 和最低磁盘延迟**；同时业务明确表示，若 EC2 实例重启、停止或硬件故障，这些临时中间数据丢失完全无所谓（可由上游重新计算）。从性能与成本平衡角度，应使用哪种存储？

- A. Amazon EFS（Max I/O 模式）
- B. Amazon EBS `io2` 预置高 IOPS 卷
- C. Amazon EC2 Instance Store（实例存储，本地物理 NVMe SSD）
- D. Amazon S3 Standard 通过 S3 Mountpoint 挂载

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**C**
- **题干秒杀关键词**：`临时中间缓存/Scratch Data`、`极致本地 IOPS 和最低延迟`、`停机/故障数据丢失无所谓`
- **解析与逐项排除**：
  - **C 正确**：**EC2 Instance Store** 直接物理附着在宿主机服务器上（NVMe SSD），不走网络，提供**百万级超低延迟 IOPS** 且包含在对应实例费用内，完美契合「临时缓存、缓冲区、Scratch 数据、无状态可重算数据」。唯一限制是**易失性（Ephemeral）**——实例 Stop/Terminate 或底层硬件故障会清空数据，而题干恰好允许丢失！
  - **A 错误**：EFS 是基于网络的 NFS 文件共享存储，网络往返延迟远高于本地 NVMe 盘。
  - **B 错误**：EBS 是网络块存储（走存储网络），延迟高于本地直连 Instance Store，且购买同等高 IOPS `io2` 的成本极其昂贵。
  - **D 错误**：S3 是对象存储而非低延迟本地随机读写块盘。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

### 第 3 题（单选）
一家自动驾驶研发公司的 AI 团队将数百 TB 的车载传感器训练数据集存放在 Amazon S3 中。现在需要在数百台 GPU EC2 实例上运行大规模分布式深度学习训练和高性能计算（HPC），要求所有计算节点能够以**亚毫秒级延迟、每秒数百 GB 的超高吞吐**并发读取这些 POSIX 文件，且训练结果能自动写回 S3 持久化。架构师应选择哪种托管存储服务？

- A. Amazon EFS Standard
- B. Amazon FSx for Lustre（关联到目标 Amazon S3 数据存储库）
- C. Amazon FSx for Windows File Server
- D. AWS Storage Gateway 文件网关（Amazon S3 File Gateway）

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`大规模 ML 深度学习 / HPC`、`数百 GB/s 超高吞吐 + 亚毫秒延迟`、`原生双向集成 S3`
- **解析与逐项排除**：
  - **B 正确**：看到 **`HPC（高性能计算）/ 机器学习训练 / 基因测序 / 金融仿真 + 每秒数百 GB 吞吐 + 与 S3 原生集成`**，闭眼秒选 **Amazon FSx for Lustre**！它把 S3 对象像本地高速 POSIX 文件一样呈现给计算集群，计算完可一键写回 S3。
  - **A 错误**：Amazon EFS 适合通用 Web/CMS/容器共享 Linux 文件，吞吐与亚毫秒级 HPC 性能远不及 FSx for Lustre，且不具备原生透明联动 S3 数据湖的能力。
  - **C 错误**：FSx for Windows File Server 是面向 Windows 生态和 SMB 协议的，不用于 Linux HPC/ML 高速计算。
  - **D 错误**：Storage Gateway 主要用于**本地机房（On-Premises）**混合云访问云端 S3，而非云内大规模 HPC 集群。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

### 第 4 题（单选）
一家传统日企正在将总部办公系统的多台 Windows Server 应用迁移至 AWS。这些应用高度依赖 **SMB 协议**、完整的 **NTFS 文件权限控制**、以及与企业 **Microsoft Active Directory（AD）** 域控的深度集成，同时要求跨可用区高可用且尽量免去自建 Windows 文件服务器集群的运维工作。架构师应选用哪项服务？

- A. Amazon EFS
- B. Amazon FSx for Windows File Server（Multi-AZ 部署）
- C. Amazon FSx for Lustre
- D. Amazon S3 配合 EC2 上的第三方 SMB 挂载插件

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`Windows Server`、`SMB 协议 + NTFS 权限`、`Microsoft Active Directory 集成`、`Multi-AZ`
- **解析与逐项排除**：
  - **B 正确**：看到 **`Windows + SMB + NTFS + Active Directory`**，秒选 **Amazon FSx for Windows File Server**！它是全托管的原生 Windows 文件系统，支持 Multi-AZ 自动故障转移和 DFS 命名空间。
  - **A 错误**：Amazon EFS 使用的是 **Linux NFSv4 协议**，**不支持 Windows EC2 实例**，也不支持 SMB/NTFS/AD。
  - **C 错误**：FSx for Lustre 面向 Linux HPC 高速计算，不提供 Windows SMB/NTFS 特性。
  - **D 错误**：S3 并非原生 SMB/NTFS 文件服务器，靠第三方插件既不稳定又不支持完整的 Windows 权限与 AD 域控。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

### 第 5 题（单选）
一家航空制造公司在 AWS 上运行紧耦合（Tightly Coupled）的计算流体动力学（CFD）并行仿真集群，包含 32 台支持增强联网的高配 EC2 实例。节点之间每秒需要交换巨量 MPI 通信数据包，业务要求**节点间网络延迟达到物理最低极限、实现高达 100 Gbps 的无阻塞低跳数互联**。架构师应将这批 EC2 启动在哪种放置组（Placement Group）中？

- A. Cluster Placement Group（集群放置组）
- B. Spread Placement Group（分散放置组）
- C. Partition Placement Group（分区放置组）
- D. 跨三个不同可用区均匀分布，不加入任何放置组

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A**
- **题干秒杀关键词**：`紧耦合 HPC / MPI 并行仿真`、`极致低网络延迟 + 100 Gbps 高吞吐`
- **解析与逐项排除**：
  - **A 正确**：**Cluster Placement Group** 将所有实例紧密部署在**同一个可用区（Single AZ）的同一物理机架附近**，实现最低网络延迟和最高 100 Gbps 无阻塞带宽，专为 HPC 和低延迟节点互联设计。（代价：物理机架级故障风险较高，不适合做高可用隔离。）
  - **B 错误**：**Spread Placement Group** 把每台实例强行隔离到不同的底层物理硬件机架以最大化防单点故障，但**每个 AZ 最多只能放 7 台实例**（远不够 32 台），且网络延迟高于 Cluster 组。
  - **C 错误**：**Partition Placement Group** 将实例分成多个互不共享底层硬件的逻辑分区，适合 Hadoop、Kafka、Cassandra、HBase 等具备分区感知的大数据分布式集群，而非低延迟紧耦合 HPC。
  - **D 错误**：跨可用区会引入跨机房光纤网络延迟，还会产生跨 AZ 数据传输费，严重拖慢紧耦合 MPI 仿真速度。
- **对应章节回看**：[第 3 章：EC2 计费选型、负载均衡 ELB 与弹性伸缩 ASG](../docs/03-ec2-elb-asg.md)

</details>

---

### 第 6 题（单选）
某证券高频行情推送服务使用**自定义二进制 TCP 和 UDP 协议**（非 HTTP/HTTPS），需支持每秒数百万级突发性并发连接与超低延迟转发。同时，合作的券商客户端防火墙强制要求将服务端的**固定静态公网 IP 地址**加入白名单。架构师应选择哪种负载均衡器？

- A. Application Load Balancer（ALB）
- B. Network Load Balancer（NLB），并在每个可用区绑定固定的 Elastic IP
- C. Gateway Load Balancer（GWLB）
- D. Classic Load Balancer（CLB）

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`自定义二进制 TCP/UDP 协议`、`每秒百万级并发 + 超低延迟`、`固定静态 IP（白名单）`
- **解析与逐项排除**：
  - **B 正确**：**Network Load Balancer（NLB）** 工作在第 4 层（传输层），支持 **TCP / UDP / TLS**，天生支持每秒数百万级请求与极低延迟，并且为每个可用区提供**固定静态 IP（支持绑定自带 Elastic IP）**，完美满足客户防火墙 IP 白名单要求。
  - **A 错误**：ALB 工作在第 7 层，**只支持 HTTP / HTTPS / gRPC**，不支持原始 TCP/UDP，且 ALB 自身没有静态公网 IP（除非前面再套一层 Global Accelerator）。
  - **C 错误**：GWLB 工作在第 3 层（IP/GENEVE 协议），专门用于部署和扩展第三方虚拟安全设备（如防火墙、入侵检测系统 IDS/IPS）。
  - **D 错误**：CLB 已被淘汰，不支持 UDP、不支持静态 IP，性能和功能均落后。
- **对应章节回看**：[第 3 章：EC2 计费选型、负载均衡 ELB 与弹性伸缩 ASG](../docs/03-ec2-elb-asg.md)

</details>

---

### 第 7 题（单选）
一家日本游戏厂商在全球发行一款实时竞技类手游，后端游戏战斗服务器分别部署在东京、新加坡和美东区域的 NLB 后方，使用 **UDP 和自定义 TCP 协议**进行实时对战通信（内容完全动态、无法缓存）。厂商希望全球玩家接入时具备以下特性：
1. 只需配置 **2 个全球固定的 Anycast 静态公网 IP**；
2. 玩家流量就近接入 AWS 边缘节点后，全程走 **AWS 私有全球骨干网**路由至最优区域以大幅降低抖动和丢包；
3. 当某个区域战斗服故障时，实现 **30 秒内快速跨区域切流**，不受本地运营商 DNS TTL 缓存失效慢的影响。

架构师应选用哪项服务？

- A. Amazon CloudFront
- B. AWS Global Accelerator
- C. Amazon Route 53 延迟路由策略
- D. Amazon S3 Transfer Acceleration

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`非 HTTP 的 UDP/TCP 实时游戏（不可缓存）`、`2 个全球固定 Anycast 静态 IP`、`走 AWS 骨干网`、`避开 DNS TTL 缓存实现秒级跨区域故障转移`
- **解析与逐项排除**：
  - **B 正确**：这是 **AWS Global Accelerator vs CloudFront** 的终极标准考题！看到 **`非 HTTP/UDP/TCP` + `2 个全球 Anycast 静态 IP` + `消除 DNS 缓存实现快速跨区故障切换`**，百分之百秒选 **AWS Global Accelerator**！
  - **A 错误**：**CloudFront** 专注第 7 层 HTTP/HTTPS 内容加速与边缘缓存（静态资源、视频流、动态 API），**不支持非 HTTP 的原始 UDP/TCP 游戏协议**，也不提供专属 2 个固定 Anycast IP。
  - **C 错误**：Route 53 属于 DNS 层面路由，客户端和 ISP 往往会顽固缓存 DNS TTL 导致切换缓慢，且无法让后续流量走 AWS 私有骨干网直通后端。
  - **D 错误**：S3 Transfer Acceleration 仅用于加速对象上传到 S3 存储桶。
- **对应章节回看**：[第 6 章：Route 53、CloudFront 与微服务解耦（SQS / SNS / EventBridge）](../docs/06-dns-cdn-and-decoupling.md)

</details>

---

### 第 8 题（多选，选两项）
一家全球社交 App 使用 Amazon DynamoDB 存储用户资料与热点动态。随着海外用户暴增，架构面临两个紧迫的性能瓶颈：
1. 东京、法兰克福和弗吉尼亚三地用户都需要**本地毫秒级低延迟读写**同一套用户资料表（多区域双活 Multi-Region Active-Active）；
2. 热门明星主页的读请求（`GetItem` / `Query`）在高峰期爆发，需要将数据读取响应时间从几毫秒进一步优化到**微秒级（Microseconds）**，且尽量不修改现有 DynamoDB API 调用逻辑。

架构师应启用以下哪**两项** DynamoDB 特性？（请选择两项）

- A. 开启 **Amazon DynamoDB Global Tables（全局表）**，在三个区域之间实现全托管的多主双向自动同步
- B. 部署 **Amazon DynamoDB Accelerator（DAX）** 内存缓存集群，为热点读请求提供微秒级缓存加速且 API 完全兼容
- C. 开启 DynamoDB Streams 并手写 Lambda 函数在三个区域之间循环双向写数据
- D. 在 DynamoDB 前部署 Amazon CloudFront 缓存所有 `PutItem` 写请求
- E. 为 DynamoDB 表手动添加 10 个本地二级索引（LSI）来把读取延迟降到微秒级

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A、B**
- **题干秒杀关键词**：`DynamoDB 多区域低延迟本地读写（Active-Active）` + `微秒级（Microseconds）热点读加速 + API 兼容`
- **解析与逐项排除**：
  - **A 正确**：**DynamoDB Global Tables** 是全托管、无服务器的多区域多活（Active-Active）复制方案，通常在 1 秒内完成跨区异步同步，满足全球本地低延迟读写。
  - **B 正确**：看到 **`DynamoDB + 微秒级（Microseconds）读延迟 + 最小代码改动`**，秒选 **DynamoDB Accelerator（DAX）**！它与 DynamoDB API 原生兼容，专门把毫秒读压到微秒级（注意：DAX 仅缓存 `GetItem`/`Query`/`Scan`，不适合极度写密集或强一致性读取场景）。
  - **C 错误**：手写 Lambda 双向复制既容易引发无限循环写冲突，又增加大量维护成本，完全没必要重复造轮子。
  - **D 错误**：CloudFront 无法缓存数据库的实时写操作（`PutItem`），且不是针对 DynamoDB 的微秒级数据库缓存。
  - **E 错误**：LSI 用于支持不同的排序键查询模式（且每表最多只能建 5 个 LSI），不能把 DynamoDB 毫秒级磁盘读变成微秒级内存读。
- **对应章节回看**：[第 5 章：数据库全景（RDS / Aurora / DynamoDB / ElastiCache）](../docs/05-databases-and-caching.md)

</details>

---

### 第 9 题（单选）
一家手游公司需要构建一个全球实时排行榜（Leaderboard），实时计算并展示前 100 名玩家的积分排名，同时还需要用同一个内存缓存集群存储玩家会话状态。系统要求：**支持有序集合（Sorted Sets）等高级数据结构、支持 Multi-AZ 主从自动故障转移、且支持定期备份持久化以防缓存重启全量丢失**。应选择哪种托管缓存引擎？

- A. Amazon ElastiCache for Memcached
- B. Amazon ElastiCache for Redis（开启 Multi-AZ 与自动故障转移）
- C. Amazon DynamoDB Accelerator（DAX）
- D. Amazon RDS Read Replica

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`实时游戏排行榜（Sorted Sets）`、`高级数据结构`、`Multi-AZ 自动故障转移`、`数据持久化备份`
- **解析与逐项排除**：
  - **B 正确**：**ElastiCache for Redis**（以及兼容的 Valkey）全面支持 Sorted Sets（排行榜神器）、Hashes、Lists、Pub/Sub、**Multi-AZ 自动故障转移**、只读副本以及 **RDB/AOF 持久化快照**。Java 后端直接用 Spring Data Redis / Redisson 即可无缝对接！
  - **A 错误**：**ElastiCache for Memcached** 仅支持简单键值字符串，优势是多线程横向分片扩展简单，但**不支持复杂数据结构（无 Sorted Sets）、不支持 Multi-AZ 复制/故障转移、不支持磁盘持久化**！
  - **C 错误**：DAX 仅作为 DynamoDB 的专属透明缓存层，不具备独立排行榜 Sorted Sets 数据结构能力。
  - **D 错误**：在关系型数据库上高频 `ORDER BY score DESC LIMIT 100` 做实时排行榜性能极差，不是高并发排行榜首选方案。
- **对应章节回看**：[第 5 章：数据库全景（RDS / Aurora / DynamoDB / ElastiCache）](../docs/05-databases-and-caching.md)

</details>

---

### 第 10 题（单选）
某团队使用 API Gateway + **AWS Lambda** 构建高并发 Serverless 后端，底层数据库使用 **Amazon RDS for PostgreSQL**。每次大促营销活动推送后，Lambda 会在数秒内并发拉起 2,000 个执行实例并各自建立新的数据库连接，导致 RDS 迅速报 `FATAL: remaining connection slots are reserved`（数据库连接数打满）且 CPU 因频繁 TCP/TLS 握手飙升至 100%。架构师应以**最小代码改动**引入哪项服务彻底解决该问题？

- A. 为每个 Lambda 函数增大内存配置至 10 GB
- B. 在 AWS Lambda 与 Amazon RDS 之间部署 **Amazon RDS Proxy**，将 Lambda 的数据库连接端点改为指向 RDS Proxy
- C. 将 RDS 实例类型临时升级为最大内存规格，关闭连接超时回收
- D. 在 Lambda 函数外部创建 Amazon ElastiCache 用来托管 PostgreSQL 的 JDBC 连接池

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`AWS Lambda 高并发突增`、`打满 RDS 数据库连接数`、`连接池复用 + 最小代码改动`
- **解析与逐项排除**：
  - **B 正确**：**Java 开发者秒懂类比**：Lambda 每次冷启动扩容都是独立进程，无法像单体 Spring Boot 那样共享一个本地 HikariCP 连接池；而 **Amazon RDS Proxy** 就是 AWS 提供的**全托管云端共享数据库连接池**！它能把数千个 Lambda 并发请求复用到少量稳定的数据库物理连接上，显著降低 RDS 内存与 CPU 消耗，还能将 RDS Multi-AZ 故障转移时间缩短最多 66%！
  - **A 错误**：给 Lambda 加内存只会让 Lambda 跑得更快、建连接更猛，完全无法减少到 RDS 的总连接数。
  - **C 错误**：盲目垂直升级 RDS 成本飙升且治标不治本，高并发 Serverless 突刺依然能打爆连接上限。
  - **D 错误**：ElastiCache 是内存数据缓存，根本无法代理或复用 PostgreSQL TCP 连接池。
- **对应章节回看**：[第 5 章：数据库全景（RDS / Aurora / DynamoDB / ElastiCache）](../docs/05-databases-and-caching.md)

</details>

---

### 第 11 题（单选）
一家 B2B SaaS 平台托管了数百家中小企业的审批与报销系统（基于 MySQL 协议）。业务流量高度不可预测：工作日月末结账日 9:00–10:00 流量会在几秒内暴涨 30 倍，而夜间与周末几乎处于闲置状态。架构师希望数据库能够**按极细粒度在几百毫秒内自动无缝扩缩计算容量（ACU），避免人工预估规格与切换实例导致的连接中断，同时在空闲期大幅省钱**。最合适的数据库服务是？

- A. 标准 Amazon RDS for MySQL 开启存储自动扩展（Storage Autoscaling）
- B. Amazon Aurora Serverless v2（MySQL 兼容版）
- C. 在 EC2 Auto Scaling Group 中自建 MySQL 集群
- D. Amazon Redshift 预置 RA3 集群

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`MySQL 兼容`、`高度不可预测的突刺流量（30 倍暴涨 + 夜间闲置）`、`细粒度瞬时自动扩缩计算容量且不断连`
- **解析与逐项排除**：
  - **B 正确**：**Amazon Aurora Serverless v2** 可以在**亚秒级（几百毫秒）**以 0.5 ACU 为细粒度实时自动扩缩计算和内存容量，无需重启实例也不会中断现有数据库连接，完美适配剧烈波动、不可预测或周期性极强的工作负载。
  - **A 错误**：RDS Storage Autoscaling 只能自动扩展**磁盘存储空间**，无法自动伸缩 CPU/内存计算规格；修改 RDS 计算规格会引起停机或主备切换。
  - **C 错误**：在 EC2 ASG 里自建关系型数据库几乎无法安全地动态水平伸缩主库写入，运维和一致性风险极高。
  - **D 错误**：Redshift 是面向 PB 级数据仓库的分析型（OLAP）服务，不适合高并发在线审批交易（OLTP）且不兼容 MySQL 协议。
- **对应章节回看**：[第 5 章：数据库全景（RDS / Aurora / DynamoDB / ElastiCache）](../docs/05-databases-and-caching.md)

</details>

---

### 第 12 题（单选）
一家大型电商网站的 App 每秒产生数万条用户点击流 JSON 日志。数据团队希望构建一条**完全无服务器、零分片容量管理开销**的数据摄入管道：将实时点击流数据做简单的格式转换为 **Apache Parquet 列式格式**并压缩后，按分钟近实时批量（Near Real-Time）落盘到 Amazon S3 数据湖中以便后续分析。架构师应选择哪项服务？

- A. Amazon Kinesis Data Streams（预置模式）配合自建 EC2 消费者程序转换格式并写入 S3
- B. Amazon Data Firehose（原 Amazon Kinesis Data Firehose），开启内置的 JSON 转 Parquet 格式转换并直接投递至 Amazon S3
- C. Amazon SQS FIFO 队列配合每小时执行一次的定时 Lambda 拉取任务
- D. AWS DMS 持续复制任务

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`近实时批量（Near Real-Time）`、`零分片容量管理`、`自动转换为 Parquet 落盘到 S3`
- **解析与逐项排除**：
  - **B 正确**：**Amazon Data Firehose** 专为「免运维近实时流数据投递」而生！它完全自动扩展（无需管理 Shard 分片数量），内置直接对接 **S3 / Redshift / OpenSearch / Snowflake**，还原生支持**自动格式转换（JSON → Parquet/ORC）与 GZIP/Snappy 压缩**！（区别：**Kinesis Data Streams** 用于需要亚秒级真正实时处理、多消费者独立回放、或自定义复杂流计算如 Flink 的场景。）
  - **A 错误**：预置模式 Kinesis Data Streams 需要管理 Shard 容量，而且自建 EC2 消费者做格式转换和写入带来沉重的运维开销。
  - **C 错误**：SQS FIFO 有吞吐上限且主要用于微服务业务消息解耦，不适合海量流式日志批量转换 Parquet 落盘。
  - **D 错误**：DMS 是数据库迁移与表级 CDC 同步工具，不是日志点击流摄入管道。
- **对应章节回看**：[第 6 章：Route 53、CloudFront 与微服务解耦（SQS / SNS / EventBridge）](../docs/06-dns-cdn-and-decoupling.md)

</details>

---

### 第 13 题（单选）
一家仅有 5 名 Java 后端开发者的创业公司，已经将 8 个 Spring Boot 微服务全部打包成了标准 Docker 容器镜像并推送到了 Amazon ECR。团队没有专职运维或 Kubernetes 管理员，希望以**最低运维复杂度、完全无需管理底层 EC2 操作系统补丁或集群扩缩容**的方式在 AWS 上稳定运行这些容器，并与 ALB、IAM Role、CloudWatch Logs 原生集成。架构师应推荐哪种容器方案？

- A. 部署 Amazon EKS（Elastic Kubernetes Service）并自行管理底层 EC2 Worker 节点组
- B. 部署 **Amazon ECS 搭配 AWS Fargate 启动类型（Serverless 容器）**
- C. 部署 Amazon ECS 搭配 EC2 启动类型，手动维护 EC2 实例的操作系统安全补丁和容量规划
- D. 在单台大规格 EC2 实例上安装 Docker Compose 运行全部 8 个微服务

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`Docker 容器镜像（ECR）`、`小团队无 K8s 经验`、`零底层 EC2 补丁与集群容量运维`、`原生集成 AWS`
- **解析与逐项排除**：
  - **B 正确**：**Amazon ECS + AWS Fargate** 是 AWS 原生无服务器容器的黄金组合！只需定义 Task Definition（指定镜像、CPU/内存、IAM Task Role），Fargate 全自动托管底层服务器、打补丁和弹性伸缩，按任务实际使用的 vCPU 和内存秒级计费，且没有 EKS 集群每小时的控制平面管理费！
  - **A 错误**：EKS 需要掌握复杂的 Kubernetes 生态（YAML、Ingress、版本升级），且管理 EC2 节点组仍有运维负担，还要多交控制平面管理费（约 USD 0.10/小时/集群）。只有题干明确提到「团队已有 K8s 技能 / 多云混合云可移植性」时才首选 EKS。
  - **C 错误**：ECS on EC2 需要自己管底层 EC2 操作系统升级、补丁与集群装箱扩容，不符合「完全无需管理底层 EC2」。
  - **D 错误**：单台 EC2 跑 Docker Compose 存在严重单点故障，毫无生产级高可用和弹性可言。
- **对应章节回看**：[第 7 章：无服务器（Lambda / API Gateway）与容器（ECS / Fargate / EKS）](../docs/07-serverless-and-containers.md)

</details>

---

### 第 14 题（多选，选两项）
一家广告科技公司每天向 Amazon S3 写入约 1 TB 的未压缩 JSON 广告曝光日志，目前 S3 中已积累 50 TB 历史数据。数据分析师每天需要运行数十次临时交互式 SQL 查询（仅分析最近 7 天中的 3 个关键字段），目前直接用 Amazon Athena 扫描原始 JSON 不仅查询耗时长达数分钟，而且每月的 Athena 扫描账单极其高昂。架构师希望在**保持全无服务器零运维架构**的前提下，**同时大幅加快查询速度并降低 80% 以上的 Athena 查询费用**，应采取哪**两项**优化措施？（请选择两项）

- A. 使用 AWS Glue ETL（或 Data Firehose）将原始 JSON 文件转换为压缩的**列式存储格式（如 Apache Parquet 或 ORC）**
- B. 按照时间维度对 S3 目录结构进行**分区（Partitioning，如 `year=2026/month=12/day=22/`）**，并在 SQL 查询的 `WHERE` 条件中使用分区字段裁剪扫描范围
- C. 启动一个常年运行的 16 节点 Amazon Redshift 集群把全部 50 TB 历史日志导入其中，仅用于每天几十次临时查询
- D. 将所有 JSON 文件合并成一个 50 TB 的超大单一未压缩文件以减少 S3 LIST 次数
- E. 将这些日志迁移到 Amazon RDS for MySQL 的 JSON 字段列中进行全文扫描

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A、B**
- **题干秒杀关键词**：`Amazon Athena 查询 S3 原始 JSON`、`仅查最近 7 天 + 少数 3 个字段`、`同时提速 + 大幅降本 + 保持无服务器`
- **解析与逐项排除**：
  - **A 正确**：Athena 是**按实际扫描数据量计费（每扫描 1 TB 约 5 美元）**！JSON 是行式文本，查 3 个字段也要把整行 50 个字段全扫一遍；转换为 **Parquet / ORC 列式压缩格式**后，Athena 只读你 `SELECT` 的那 3 列，数据扫描量和查询耗时常可锐减 80%～95%！
  - **B 正确**：**S3 分区（Partitioning）** 让 Athena 只扫描 `最近 7 天` 的对应文件夹，直接跳过另外数百天的数据目录，再次大幅削减扫描字节数和等待时间。
  - **C 错误**：每天仅运行几十次临时 Ad-hoc SQL 查询，养一个 16 节点常驻 Redshift 集群不仅成本极高，也违背「全无服务器」前提。
  - **D 错误**：单一超大未压缩文件会彻底破坏 Athena 并行分片读取效率，而且 S3 单对象上限是 5 TB，根本存不下 50 TB 单文件！
  - **E 错误**：把 50 TB 日志塞进关系型 RDS 里做分析查询既昂贵又极慢，完全选错数据库类型。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md) 与 [第 5 章：数据库全景](../docs/05-databases-and-caching.md)

</details>

---

### 第 15 题（多选，选两项）
一家国际新闻社的总部位于东京，所有新闻视频素材均汇总至东京区域（`ap-northeast-1`）的 Amazon S3 存储桶。派驻在美洲、欧洲和非洲的记者需要通过跨国公网经常上传单个大小为 **5 GB ～ 20 GB** 的高清原始视频。目前记者普遍反映跨洋直传速度极慢，且一旦中途网络抖动断连就必须从 0% 重新上传。架构师应采取哪**两项** S3 最佳实践来显著提速并实现断点续传？（请选择两项）

- A. 在目标 S3 存储桶上启用 **Amazon S3 Transfer Acceleration（传输加速）**，利用 AWS 全球边缘节点与私有骨干网加速跨国长距离上传
- B. 在客户端上传工具中使用 **Amazon S3 Multipart Upload（分段上传）API**，将大视频切分并行上传，某一片段失败时仅重传该片段
- C. 在全球各地部署 AWS Direct Connect 物理专线连接到记者的酒店网络
- D. 启用 Amazon S3 Cross-Region Replication（CRR）加速记者上传到东京的速度
- E. 将 S3 存储类别修改为 S3 One Zone-IA 以提高单文件公网上传带宽

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A、B**
- **题干秒杀关键词**：`全球跨洋长距离上传到单一区域 S3`、`单文件 5 GB ～ 20 GB`、`提速 + 防中断重传`
- **解析与逐项排除**：
  - **A 正确**：**S3 Transfer Acceleration** 让海外记者就近上传到当地的 CloudFront 边缘节点，再通过优化后的 AWS 全球私有骨干网高速直达东京 S3 桶，专门解决跨国长距离公网上传慢的问题。
  - **B 正确**：AWS 规定单次 PUT 请求最大仅支持 **5 GB**，超过 5 GB **必须**使用 **S3 Multipart Upload（分段上传）**（官方推荐文件 > 100 MB 就应启用）；分段上传既能多线程并发大幅提速，又支持单片段失败重传（天然断点续传）。
  - **C 错误**：记者流动性极强，不可能往全球酒店和新闻现场拉物理 Direct Connect 专线。
  - **D 错误**：CRR 是对象**上传到 S3 之后**在桶间异步复制，不能加快客户端的上传过程。
  - **E 错误**：存储类别只影响存储成本、冗余度与取回费，不提升公网上传带宽，且单 AZ 冗余度更低。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

## 第二部分：Domain 4 成本优化架构 + 综合难题（第 16～30 题）

### 第 16 题（单选）
一家企业有 40 台持续 24/7 运行的核心 Java 后端 EC2 实例（目前为东京区域的 `m6i.xlarge`），未来 3 年内业务基线负载高度稳定。不过技术架构团队计划在明年将部分服务从 x86 实例逐步重构迁移到性价比更高的 **Graviton ARM（`c7g`）实例**，并把其中几个微服务容器化迁移至 **AWS Fargate**。为了在保持上述架构演进灵活性的前提下获得**最大幅度的成本折扣**，财务与架构师应购买哪种 EC2 计费方案？

- A. 3 年期 **Compute Savings Plans（计算节省计划）**
- B. 3 年期 **EC2 Instance Savings Plans**
- C. 3 年期 **Standard Reserved Instances（标准预留实例）**
- D. 全部保持按需实例（On-Demand）以保留灵活性

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A**
- **题干秒杀关键词**：`3 年稳定基线`、`未来跨实例系列（m6i -> c7g）`、`且跨服务迁移到 AWS Fargate`、`灵活 + 高折扣`
- **解析与逐项排除**：
  - **A 正确**：**Compute Savings Plans** 提供最高约 **66%** 的折扣，并且具备最高灵活性：自动跨 **EC2 实例系列、规格、区域、操作系统、租户模式** 生效，而且**同时覆盖 AWS Fargate 和 AWS Lambda**！完美契合「m6i → c7g → Fargate」的演进路线。
  - **B 错误**：**EC2 Instance Savings Plans** 绑定了**特定区域 + 特定实例系列**（例如锁定东京的 `m6i` 系列），无法自动覆盖更换到 `c7g` 系列，更不能覆盖 Fargate！
  - **C 错误**：**Standard RI** 锁定区域、实例系列和操作系统，最缺乏灵活性，不支持跨系列换 `c7g` 也不支持 Fargate。
  - **D 错误**：3 年稳定基线一直用 On-Demand 会多花两三倍冤枉钱，严重违背成本优化原则。
- **对应章节回看**：[第 3 章：EC2 计费选型、负载均衡 ELB 与弹性伸缩 ASG](../docs/03-ec2-elb-asg.md)

</details>

---

### 第 17 题（单选）
一家大型传统企业准备将一套昂贵的商业数据库与中间件软件迁移至 Amazon EC2。该商业软件厂商的 **自带许可证（BYOL）合同** 严格要求：许可证必须按**底层物理服务器的 CPU 插槽数（Per-Socket）和物理核心数（Per-Core）**进行计量与审计，且软件必须持续固定绑定在同一台可见物理宿主机上。架构师应选择哪种 EC2 购买/租户模式？

- A. On-Demand Shared Instances（共享租户按需实例）
- B. EC2 Dedicated Instances（专用实例）
- C. **EC2 Dedicated Hosts（专用宿主机）**
- D. EC2 Spot Instances

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**C**
- **题干秒杀关键词**：`BYOL 自带商业许可证`、`按物理插槽数（Per-Socket）/ 物理核心数（Per-Core）合规审计`、`绑定同一台可见物理宿主机`
- **解析与逐项排除**：
  - **C 正确**：**Dedicated Host vs Dedicated Instance 是 SAA-C03 高频必考易错点！** 只要题干出现 **`BYOL 商业软件许可证 + 按物理 Socket / Core 计费 + 物理硬件可见性/固定亲和性`**，无条件秒选 **EC2 Dedicated Hosts（专用宿主机）**！
  - **B 错误**：**Dedicated Instances** 虽然也独占物理服务器不与其他客户共享，但 AWS **不向你暴露底层物理插槽/核心信息**，且实例 Stop 再 Start 后可能被漂移到另一台物理机上，**不满足 Per-Socket/Per-Core BYOL 合规审计**！
  - **A 和 D 错误**：共享租户实例和其他 AWS 客户共用物理宿主机，完全不满足商业软件 BYOL 物理核授权条款。
- **对应章节回看**：[第 3 章：EC2 计费选型、负载均衡 ELB 与弹性伸缩 ASG](../docs/03-ec2-elb-asg.md)

</details>

---

### 第 18 题（单选）
一家内容社区平台在 Amazon S3 中保存了数千万张用户上传的高清图片（单张均在 500 KB ～ 5 MB 之间）。这些图片的访问模式**完全不可预测**：大部分图片发布几天后几乎没人看，但某些几年前的老图可能会因为突然上了社交热搜而在一天内被高频访问数百万次，且用户打开时不能出现任何取回等待延迟。为了实现**自动最优成本且无取回费用与无运维开销**，应选用哪种 S3 存储类别？

- A. S3 Standard
- B. **Amazon S3 Intelligent-Tiering（智能分层）**
- C. S3 Standard-IA 配合手动脚本按月统计热度迁移
- D. S3 Glacier Flexible Retrieval

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`访问模式完全不可预测 / 未知（Unknown or Changing）`、`无取回延迟`、`自动最优成本 + 无取回费用`
- **解析与逐项排除**：
  - **B 正确**：看到 **`访问模式未知 / 不可预测 / 忽冷忽热（Unknown or unpredictable access patterns）`**，秒选 **S3 Intelligent-Tiering**！它按极低的对象监控费自动监测访问热度，在高频层、低频层和即时归档层之间全自动迁移，**没有任何数据取回费（Zero Retrieval Fees）**，且老图突然爆火时毫秒级即时响应并自动升回高频层。
  - **A 错误**：所有冷图永远按最贵的 S3 Standard 计费，严重浪费预算。
  - **C 错误**：Standard-IA 每次访问都会收取按 GB 计的**数据取回费**，一旦老图上热搜被刷几百万次会产生天价取回账单，且自写脚本运维高。
  - **D 错误**：Glacier Flexible Retrieval 取回需要数分钟到数小时，无法做到用户点开图片即时展示。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

### 第 19 题（单选）
一家会计师事务所的审计底稿存放在 Amazon S3 中：前 30 天内审计团队需要高频查阅；30 天后基本不再日常读取，但法规要求必须保存满 **10 年**；若极少数情况下监管机构抽查历史底稿，事务所可以在 **24 小时内**提供文件即可。为了达成**最低总体存储成本**，架构师应如何配置 S3 Lifecycle（生命周期）规则？

- A. 始终保留在 S3 Standard-IA 中，10 年后过期删除
- B. 0～30 天存放在 S3 Standard，30 天后通过生命周期规则转换至 **S3 Glacier Deep Archive**，10 年（3,650 天）后自动过期删除
- C. 0～30 天存放在 S3 Standard，30 天后转换至 S3 Glacier Instant Retrieval
- D. 0～30 天存放在 S3 Standard，30 天后转换至 S3 One Zone-IA

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`前 30 天高频`、`保存 10 年极少访问`、`可接受 24 小时取回时间`、`最低存储成本`
- **解析与逐项排除**：
  - **B 正确**：**S3 Glacier Deep Archive** 是 AWS 全家族**最便宜**的存储类别（约每 GB 每月 0.00099 美元），标准取回时间 12 小时（批量 48 小时），完全满足「24 小时内提供」的要求，且保存 10 年远超其 180 天最短计费时长，长期归档性价比无敌！
  - **A、C、D 错误**：Standard-IA、Glacier Instant Retrieval 和 One Zone-IA 都主打毫秒级即时读取，单价远高于 Glacier Deep Archive，对于能等 24 小时的 10 年冷归档属于严重过度消费（且 One Zone-IA 仅单 AZ 存储，存在整区灾难丢审计底稿的风险）。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

### 第 20 题（单选）
某团队月末查看 AWS Cost Explorer 时大吃一惊：账单中排名第一的居然是 **NAT Gateway Data Processing（NAT 网关数据处理费）**，单月高达数千美元！排查发现，原因在于私有子网中的上百个 ECS Fargate 任务每天都要高频向**同区域**的 Amazon S3 和 Amazon DynamoDB 传输数十 TB 数据，目前全部经过公有子网的 NAT Gateway 绕行公网。如何在**不降低安全性且不改业务代码**的情况下立刻消除这笔巨额费用？

- A. 在 VPC 中为 Amazon S3 和 Amazon DynamoDB 分别创建 **Gateway VPC Endpoint**，并将其路由关联到私有子网的路由表
- B. 删除 NAT Gateway，为所有私有子网的 ECS Fargate 任务直接分配公网 IP 访问互联网
- C. 将 NAT Gateway 替换为自己搭建的高配 EC2 NAT 实例
- D. 为 S3 和 DynamoDB 创建付费的 Interface VPC Endpoint 以完全消除按 GB 数据处理费

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A**
- **题干秒杀关键词**：`NAT Gateway 数据处理费暴涨`、`私有子网访问同区域 S3 和 DynamoDB`、`不降安全 + 零改代码 + 立刻省钱`
- **解析与逐项排除**：
  - **A 正确**：**SAA-C03 成本优化必考经典题！** NAT Gateway 每 GB 处理费约 0.045 美元（东京约 0.062 美元），几十 TB 瞬间几千美元！而 **Gateway VPC Endpoint** 原生且**专门支持 S3 和 DynamoDB**，**零小时费、零数据处理费（完全免费！）**，直接通过私网路由绕过 NAT Gateway，瞬间省下数千美元，同时更安全！
  - **B 错误**：给私有业务容器配公网 IP 直接破坏了内网隔离安全基线。
  - **C 错误**：自建 NAT Instance 既要付 EC2 钱、又有带宽瓶颈和单点故障风险，依然是绕公网。
  - **D 错误**：Interface Endpoint 需要收小时费 + 按 GB 处理费（且 DynamoDB 不需要用它来省钱），绝对不如完全免费的 Gateway Endpoint。
- **对应章节回看**：[第 2 章：VPC 虚拟私有云与网络架构全解](../docs/02-vpc-networking.md)

</details>

---

### 第 21 题（多选，选两项）
一家物联网初创公司刚上线一款全新智能家居设备，将设备心跳与临时状态日志写入 Amazon DynamoDB。业务面临两大特点：
1. 新产品上市初期用户增长曲线和触发时段**完全不可预测**——大部分小时几乎没有请求，但新品发布会或推送固件升级时会瞬间飙升百倍流量；
2. 超过 30 天的历史心跳记录不再需要，要求**自动定期清理释放存储空间，且删除操作不能消耗付费的写入容量单位（WCU）**。

架构师应配置以下哪**两项** DynamoDB 设置来实现最低运维和成本优化？（请选择两项）

- A. 将 DynamoDB 表的容量模式设置为 **On-Demand（按需模式）**，按实际读写请求付费，无需预估容量
- B. 在表上启用 **DynamoDB Time to Live（TTL）**，为每条记录设置 30 天后的 Unix 过期时间戳，由系统免费自动异步删除过期项
- C. 将容量模式设置为固定 Provisioned（预置模式）并始终按百倍峰值预留高额 WCU/RCU
- D. 编写每日定时 Lambda 函数执行 `Scan` 全表扫描并逐条调用 `DeleteItem` 清理 30 天前的数据
- E. 开启 DynamoDB Streams 将过期数据转发到 SQS 后再手动删除

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A、B**
- **题干秒杀关键词**：`流量完全不可预测（平时闲置 + 突发百倍）` + `30 天后自动免费删除（不消耗 WCU）`
- **解析与逐项排除**：
  - **A 正确**：**DynamoDB On-Demand 模式**专为「全新业务、流量不可预测、长时间空闲 + 突发高尖峰」设计，按实际发生读写次数付费，闲置时计算容量费为 0，突发时瞬时承载不限流。（相反，流量平稳可预测的大规模业务选 Provisioned + Auto Scaling + Reserved Capacity 更便宜。）
  - **B 正确**：**DynamoDB TTL（Time to Live）** 在后台自动删除过期条目，**完全免费、不消耗任何 WCU**！还能直接降低存储费用。
  - **C 错误**：长期按峰值预置容量会导致 95% 的闲置时间白白烧钱。
  - **D 错误**：`Scan` 全表扫描 + 逐条 `DeleteItem` 会疯狂消耗大量 RCU 和 WCU，不仅账单暴涨还会抢占线上正常吞吐！
  - **E 错误**：DynamoDB Streams 是用于捕获变更事件（甚至捕获 TTL 删除事件做归档），本身并不会自动删除表数据。
- **对应章节回看**：[第 5 章：数据库全景（RDS / Aurora / DynamoDB / ElastiCache）](../docs/05-databases-and-caching.md)

</details>

---

### 第 22 题（单选）
一家企业在 AWS 上运行了超过 300 台 EC2 实例、500 个 EBS 卷和大量 Lambda 函数。财务审计发现大量资源存在「过度配置（Over-provisioned）」现象（例如 8 核 32 GB 的 EC2 平均 CPU 和内存利用率都不到 5%）。FinOps 团队需要借助 AWS 原生的**机器学习分析工具**，自动基于历史 CloudWatch 指标给出精确的实例降配（Right-sizing）推荐与预期节省测算（包括是否应该迁移到 Graviton 实例）。应使用哪项服务？

- A. AWS Compute Optimizer
- B. AWS CloudTrail
- C. Amazon Inspector
- D. AWS Organizations SCP

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A**
- **题干秒杀关键词**：`大量资源过度配置（Over-provisioned）`、`基于历史利用率的 ML 精确降配建议（Right-sizing）`、`覆盖 EC2 / EBS / Lambda`
- **解析与逐项排除**：
  - **A 正确**：看到 **`Right-sizing（规格调优/降配推荐）+ 基于机器学习分析历史利用率 + 覆盖 EC2/ASG/EBS/Lambda/ECS`**，秒选 **AWS Compute Optimizer**！（小技巧：在 EC2 安装 CloudWatch Agent 上报内存指标后，Compute Optimizer 给出的降配建议会更精准。）
  - **B 错误**：CloudTrail 记录的是 API 操作审计日志，不做资源规格优化分析。
  - **C 错误**：Inspector 是安全漏洞 CVE 扫描工具，与成本降配无关。
  - **D 错误**：SCP 是多账号权限边界控制策略，不提供机器学习利用率优化建议。
- **对应章节回看**：[第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

### 第 23 题（单选）
一家公司将「电商」「物流」「金融」三个独立事业部的 AWS 资源放在同一个 AWS 账号中管理。财务总监提出两项需求：
1. 每月账单需要能清晰拆解并统计出这三个事业部各自花了多少钱；
2. 只要系统**预测（Forecast）**某个事业部本月的云支出将超过预算上限的 80%，就必须第一时间通过 SNS/邮件自动告警通知对应部门负责人。

架构师应如何组合配置 AWS 计费工具？

- A. 为所有资源打上 `Department` 标签，在计费控制台激活为 **成本分配标签（Cost Allocation Tags）**，并配置按该标签过滤的 **AWS Budgets** 预测成本告警（Forecasted Spend > 80%）
- B. 仅开启 AWS CloudWatch Billing 指标告警，自动按事业部细分并做月度消费趋势预测
- C. 仅在 IAM 中为三个事业部分别建 IAM Group，账单就会自动按 IAM Group 拆分费用
- D. 每月月底人工导出 S3 中的原始 VPC Flow Logs 来估算各部门费用

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A**
- **题干秒杀关键词**：`同账号按事业部拆分账单` + `预测（Forecast）超 80% 自动告警`
- **解析与逐项排除**：
  - **A 正确**：拆分部门账单的核心机制是 **资源标签（Tags）+ 在 Billing 控制台激活为 Cost Allocation Tags**（激活后才能在 Cost Explorer / CUR / Budgets 中按部门聚合）；而实现「实际或**预测（Forecasted）**费用超阈值告警」的标准工具就是 **AWS Budgets**！
  - **B 错误**：传统 CloudWatch Billing Alarm 仅支持基于**实际已发生**的总金额触发告警，**不支持预测（Forecast）告警**，也无法原生按业务部门标签细分预算。
  - **C 错误**：AWS 账单按资源维度而非 IAM Group 维度计费，建 IAM Group 不会自动拆分费用。
  - **D 错误**：VPC Flow Logs 只记录网络 IP 包头流信息，里面根本没有账单价格数据。
- **对应章节回看**：[第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

### 第 24 题（单选）
一家生物医药研发公司每天夜间都需要执行大规模基因序列批处理渲染任务，通常需要 200 核计算力运行约 4 小时。该批处理程序已经做了完善改造：**每 5 分钟会自动将计算进度检查点（Checkpoint）保存到 Amazon S3**，即便某台计算节点在收到 2 分钟通知后突然被回收中断，新节点拉起后只需从最近检查点继续算即可，完全不影响最终结果。为了实现**高达 70%～90% 的极致计算成本节省**，应采用哪种计算架构？

- A. 购买 3 年期 Standard Reserved Instances 全天候运行该集群
- B. 使用 **EC2 Spot Instances**（搭配 Auto Scaling Group 或 AWS Batch 的多样化多实例类型池与 `price-capacity-optimized` 分配策略）
- C. 使用 EC2 Dedicated Hosts 夜间手动开机、白天手动关机
- D. 将所有单次长达 4 小时的计算逻辑原封不动直接塞进单个 AWS Lambda 函数中同步运行

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`批处理任务`、`支持 S3 检查点（Checkpoint）`、`可容忍 2 分钟通知中断`、`极致省钱（高达 90%）`
- **解析与逐项排除**：
  - **B 正确**：看到 **`容错批处理 / 渲染 / 基因分析 / 无状态可中断 + Checkpoint 保存进度 + 最低成本`**，直接秒选 **EC2 Spot Instances**！它利用 AWS 闲置算力提供最高 **90% 折扣**，配合多种机型池（Instance Diversification）能进一步大幅降低被回收频率。
  - **A 错误**：每天只跑 4 小时的夜间批处理，买 24/7 的 3 年预留实例极其浪费，且折扣也不如 Spot。
  - **C 错误**：Dedicated Host 是最贵的模式之一，专为合规或 BYOL 准备。
  - **D 错误**：**AWS Lambda 单次调用最大超时上限严格限制为 15 分钟（900 秒）**，绝不可能把 4 小时的连续计算直接塞进单个 Lambda 里！
- **对应章节回看**：[第 3 章：EC2 计费选型、负载均衡 ELB 与弹性伸缩 ASG](../docs/03-ec2-elb-asg.md)

</details>

---

### 第 25 题（单选）
某团队开发了一套面向全球客户端的高并发公开查询 API（每月超过 5 亿次请求），后端全部采用 AWS Lambda 函数，前端使用 Cognito 签发的标准 JWT 令牌鉴权。该 API **不需要** API Gateway 响应缓存、**不需要**按客户分发 API Key / Usage Plan，也无需使用请求模板转换（VTL）。团队希望尽可能**降低 API Gateway 的每月巨额账单并进一步降低 API 转发延迟**，应该选择哪种 API Gateway 类型？

- A. Amazon API Gateway **HTTP API**
- B. Amazon API Gateway **REST API**（Edge-Optimized）
- C. Amazon API Gateway **WebSocket API**
- D. 在每个可用区自建多台高配 EC2 运行开源 Kong 网关并自行运维

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A**
- **题干秒杀关键词**：`高并发 Lambda 后端 + JWT 鉴权`、`不需要缓存 / Usage Plan / VTL`、`最低 API Gateway 成本 + 更低延迟`
- **解析与逐项排除**：
  - **A 正确**：**API Gateway HTTP API vs REST API 是 SAA-C03 高频成本考点！** HTTP API 专为低延迟、高性价比的 Serverless 代理和 JWT/OIDC 认证设计，比传统 REST API **便宜高达 70%** 且延迟更低！（注意：如果题干明确要求「Usage Plan / API Key 限流、API 响应缓存、直接关联 AWS WAF、私有端点 Private API」，则必须选 REST API。）
  - **B 错误**：REST API 单价约为 HTTP API 的 3.5 倍（每百万次约 3.50 美元 vs 1.00 美元），在不需要高级企业特性时纯属多花冤枉钱。
  - **C 错误**：WebSocket API 用于聊天室、实时推送等双向长连接场景，而非普通请求/响应查询 API。
  - **D 错误**：自建高可用 Kong 网关集群不仅带来持续 EC2 与 ALB 费用，还引入沉重的运维负担。
- **对应章节回看**：[第 7 章：无服务器（Lambda / API Gateway）与容器（ECS / Fargate / EKS）](../docs/07-serverless-and-containers.md)

</details>

---

### 第 26 题（单选）
一家零售企业的财务对账脚本目前部署在一台 24/7 开机的 `m6i.large` EC2 实例上，通过 Linux `crontab` 在**每天凌晨 2:00 运行一次**，每次执行耗时仅 **3 分钟**（读取 S3 账单 CSV，汇总写入 DynamoDB），其余 23 小时 57 分钟服务器完全处于 0% 负载的空转状态。架构师希望以**最低总体成本与最小运维开销**改造这个定时任务，应选用哪种方案？

- A. 为这台 `m6i.large` EC2 购买 1 年期 Savings Plan
- B. 将对账脚本重构为 **AWS Lambda 函数**，并使用 **Amazon EventBridge Scheduler** 配置每天凌晨 2:00 定时触发，彻底下线该 EC2 实例
- C. 保持 EC2 运行，但每天凌晨 1:55 用手动脚本开机、2:10 关机
- D. 将脚本打包进容器，部署在常年运行的 Amazon EKS 集群中

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`每天只跑 3 分钟（< 15 分钟上限）`、`其余 23 小时 57 分钟完全闲置`、`最低成本 + 最小运维`
- **解析与逐项排除**：
  - **B 正确**：执行时间在 15 分钟以内、偶发或定时运行的轻量化任务是 **AWS Lambda + EventBridge Scheduler** 的教科书级主场！只在真正执行的 3 分钟内按毫秒计费（基本落入永久免费额度，月费接近 0 美元），闲置时间为零成本、零运维！
  - **A 错误**：买了 Savings Plan 依然是在为每天闲置 23.95 小时的机器付钱，性价比远不如 Serverless。
  - **C 错误**：开关机期间依然要持续支付 EBS 磁盘费用，且还要维护 EC2 操作系统补丁和开关机调度脚本。
  - **D 错误**：为了每天 3 分钟的小脚本养一个 EKS 集群（单控制平面每月就超 70 美元）属于严重过度设计和资金浪费。
- **对应章节回看**：[第 7 章：无服务器（Lambda / API Gateway）与容器（ECS / Fargate / EKS）](../docs/07-serverless-and-containers.md)

</details>

---

### 第 27 题（单选）
一家企业决定告别高昂的商业数据库授权费，计划将本地数据中心中一套 2 TB 的 **Oracle 数据库** 迁移至云端的 **Amazon Aurora PostgreSQL**（跨数据库引擎异构迁移）。迁移期间要求**核心业务停机时间最短（近零停机）**，且原 Oracle 中包含大量视图与存储过程需要转换。架构师应选用哪套官方迁移工具组合？

- A. 仅使用 AWS Database Migration Service（DMS）一次性导出再导入，无需转换 Schema
- B. 先使用 **AWS Schema Conversion Tool（AWS SCT）** 将 Oracle 的表结构、视图与存储过程自动转换为 PostgreSQL 兼容语法，再使用 **AWS DMS** 执行「全量加载 + 持续变更数据捕获（Full Load + CDC）」实现近零停机切换
- C. 使用 Oracle Data Pump 导出 `.dmp` 文件后直接导入 Amazon Aurora PostgreSQL
- D. 使用 AWS DataSync 将本地 Oracle 数据文件目录直接同步到 Aurora 底层磁盘

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`Oracle → Aurora PostgreSQL（异构数据库迁移）`、`存储过程/表结构转换`、`近零停机`
- **解析与逐项排除**：
  - **B 正确**：**异构数据库迁移（Heterogeneous Migration，如 Oracle → PostgreSQL / SQL Server → MySQL）的黄金组合 = AWS SCT + AWS DMS（Full Load + CDC）**！SCT 负责把不同数据库引擎的 Schema、索引、PL/SQL 存储过程转成目标语法；DMS 负责在线全量搬迁并实时追平增量日志（CDC），等两边数据完全追平后只需几秒钟切换连接串即可上线！
  - **A 错误**：DMS 本身主要搬运基础表数据，无法自动把复杂的 Oracle 存储过程、视图和特有数据类型完美转换为 PostgreSQL，**异构迁移必须先用 SCT**！
  - **C 错误**：Oracle 原生 `.dmp` 文件无法直接被 PostgreSQL 引擎解析导入。
  - **D 错误**：DataSync 搬运的是文件（NFS/SMB/S3），无法理解和迁移数据库引擎内部表结构与事务日志，而且用户无权访问 Aurora 底层磁盘。
- **对应章节回看**：[第 5 章：数据库全景（RDS / Aurora / DynamoDB / ElastiCache）](../docs/05-databases-and-caching.md)

</details>

---

### 第 28 题（单选）
一家影视制作公司在偏远拍摄基地的本地 NAS 中积攒了 **150 TB** 的历史电影母带文件，需要一次性全部迁移到东京区域的 Amazon S3 存储桶进行长期归档。该拍摄基地只有一条带宽为 **50 Mbps** 的普通商业宽带（且白天还要供办公室日常使用），公司要求**必须在 2 周内完成全部数据入云**。最具可行性且最具成本效益的迁移方案是？

- A. 使用 AWS DataSync 通过现有 50 Mbps 公网宽带 24 小时连续上传
- B. 订购多台 **AWS Snowball Edge Storage Optimized** 离线物理传输设备，在本地局域网高速拷入数据后寄回 AWS 数据中心导入 S3
- C. 申请拉一条 10 Gbps 的 AWS Direct Connect 物理专线并立刻开始传输
- D. 启用 S3 Transfer Acceleration 后用多线程 CLI 通过 50 Mbps 宽带直传

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`150 TB 大体量一次性搬迁`、`仅 50 Mbps 窄带宽`、`2 周内必须完成`
- **解析与逐项排除**：
  - **B 正确**：考场必会简单算术估算：`50 Mbps` 理论极限约 `6.25 MB/s`，每天满载仅能传约 `0.5 TB`，传完 **150 TB** 至少需要 **300 天**（将近一年！），远超 2 周期限！只要出现 **「数十 TB ～ PB 级数据 + 低带宽 / 短工期（1～2 周内）」**，秒选 **AWS Snowball Edge Storage Optimized**（单台可用容量约 80 TB / 210 TB，可并行订购 1～2 台轻松在一周多内搞定！注：PB 级几十上百 PB 才选 Snowmobile，如今 AWS 已主推多台 Snowball Edge）。
  - **A 和 D 错误**：无论 DataSync 还是 S3 Transfer Acceleration 都无法突破本地 50 Mbps 物理出口带宽的天花板，300 天根本赶不上 2 周死线。
  - **C 错误**：申请并铺设物理 Direct Connect 专线通常需要数周甚至数月施工周期，且为了「一次性归档迁移」拉 10 Gbps 专线成本极其荒谬。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md) 与 [第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

### 第 29 题（单选）
一家设计院已经通过一条 **10 Gbps AWS Direct Connect** 专线连接到了 AWS。院里希望将本地数据中心 NFS 文件服务器上持续活跃更新的 **20 TB** 设计图纸，在接下来的一个月内**高速、自动化、定时增量同步**迁移到云端的 Amazon EFS 中，要求全程传输加密、自动做数据完整性校验、且能限速避免白天占满专线带宽。架构师应选用哪项服务？

- A. AWS Snowball Edge
- B. **AWS DataSync**（在本地部署 DataSync Agent，配置计划同步与带宽限流）
- C. AWS DMS
- D. 在本地服务器编写自定义 `scp` Shell 脚本

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`已有高速 10 Gbps Direct Connect 专线`、`本地 NFS → 云端 EFS 持续增量迁移`、`自动校验 + 带宽限速 + 加密`
- **解析与逐项排除**：
  - **B 正确**：看到 **`在线高速搬迁文件数据（NFS / SMB / HDFS → S3 / EFS / FSx）+ 定时增量同步 + 自动校验 + 带宽限流`**，秒选 **AWS DataSync**！10 Gbps 专线（约 1 GB/s）传 20 TB 在线仅需几小时，且 DataSync 专为持续增量同步与大吞吐在线传输优化。
  - **A 错误**：Snowball Edge 适合无高速网络/离线海量迁移，对于已有 10 Gbps 专线且需要**持续增量同步**的场景并不适用。
  - **C 错误**：DMS 用于关系型/NoSQL **数据库**迁移，不搬运 NFS 文件系统。
  - **D 错误**：手写 `scp` 既缺乏托管式并发加速、自动完整性校验和精细化限速调度，又运维成本高。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

### 第 30 题（多选，选两项）
某企业接手了一套历史遗留的 Java 合同管理系统，目前云账单居高不下且高峰期响应缓慢。架构排查发现了以下严重反模式：
1. 系统把数百万份大型 PDF 合同文件（单个 50～200 MB）直接以 `BLOB` 二进制字段存入了 **Amazon RDS for MySQL** 中，导致 RDS 磁盘费用暴涨、快照极慢、数据库 I/O 长期打满；
2. 网站前端静态图片/JS/CSS 全部由过度配置的 EC2 实例（关联昂贵的 `io2` EBS 卷）直接对外响应输出，EC2 长期 24/7 运行且实际 IOPS 需求不足 2,000。

为了**同时大幅降低云账单并全面提升系统性能**，架构师应优先执行以下哪**两项**重构？（请选择两项）

- A. 将所有 PDF 合同大文件与前端静态资源全部剥离至 **Amazon S3** 存储，数据库 RDS 中仅保存对应的 S3 对象键（URI / 元数据），并在静态资源与热点分发前配置 **Amazon CloudFront**
- B. 将过度配置的 EC2 与 `io2` EBS 卷降配（Right-sizing）为匹配实际负载的 **`gp3` 通用 SSD 卷**，并对稳定运行的基线计算资源购买 **Compute Savings Plans**
- C. 将 RDS 实例垂直升级至最大规格并开启 5 个跨区域 Read Replica 以承载更多 PDF `BLOB` 下载
- D. 把所有 200 MB 的 PDF 合同文件全部存入 Amazon DynamoDB 单条记录中以降低数据库存储成本
- E. 把前端静态图片和 JS 文件全部放进 Amazon ElastiCache for Redis 内存中供外部浏览器直连下载

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A、B**
- **题干秒杀关键词**：`RDS 存大 PDF BLOB 导致贵且慢` + `EC2 过度配置 + 低 IOPS 却用昂贵 io2` + `降本增效综合重构`
- **解析与逐项排除**：
  - **A 正确**：**云原生架构第一铁律**——绝不要把大型二进制文件（图片、视频、PDF）作为 BLOB 塞进关系型数据库！剥离到极其便宜且无限扩展的 **Amazon S3**（搭配 **CloudFront** 加速分发），数据库里只存 S3 路径元数据，瞬间解放 RDS 存储费用与 I/O 压力，系统性能飙升！
  - **B 正确**：实际 IOPS 需求不足 2,000 时，免费自带 3,000 基线 IOPS 的 **`gp3`** 完全够用且比昂贵的 `io2` 便宜数倍；再对 EC2 规格降配并叠加 **Compute Savings Plans**，可再砍掉 50%～66% 的常驻计算账单。
  - **C 错误**：继续往 RDS 堆硬件和只读副本存储 BLOB 属于越错越远、疯狂烧钱。
  - **D 错误**：**DynamoDB 单条记录（Item）大小硬上限仅为 400 KB**！根本存不下 200 MB 的 PDF 文件！
  - **E 错误**：Redis 内存极其昂贵，专门缓存热点小数据/Session，绝不能当静态文件服务器用，且 ElastiCache 位于私有 VPC 内不能让公网浏览器直连下载。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md) 与 [第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

## 全真模拟总复盘指南

完成卷一（30 题）与卷二（30 题）共计 **60 道场景题** 后，请按以下标准检查你的备考状态：

- **总分 50～60 题（83%+）**：恭喜！你对 SAA-C03 四大考纲的架构判断已经非常稳健，考前两天通读一遍 [SAA-C03 考前终极速查表](../cheatsheets/saa-c03-comparison-tables.md) 即可自信约考！
- **总分 43～49 题（72%～82%）**：处于及格线边缘。请将两套卷子的**所有错题**整理出来，用自己的话讲清楚「**为什么正确选项满足约束，且其余 3 个干扰项各自违背了哪条 AWS 规则**」，隔 2 天后再二刷一遍！
- **总分 42 题以下（< 70%）**：核心服务边界还有混淆（例如 `SG vs NACL`、`Multi-AZ vs Read Replica`、`Gateway vs Interface Endpoint`、`CloudFront vs Global Accelerator`）。务必回到速查表与对应精讲章节逐块攻破！

---

[⬅️ 模拟卷一](mock-exam-01-secure-resilient.md) | [🏠 返回目录](../README.md) | [📖 赴日 AWS 术语表](../cheatsheets/japan-it-aws-glossary.md)
