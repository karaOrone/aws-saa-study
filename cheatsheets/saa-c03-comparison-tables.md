[🏠 返回目录](../README.md) | [📝 模拟卷一](../exams/mock-exam-01-secure-resilient.md) | [📝 模拟卷二](../exams/mock-exam-02-performance-cost.md) | [🇯🇵 赴日术语表](japan-it-aws-glossary.md)

# SAA-C03 考前终极速查表（21 张必背对比表 + 40 条秒杀口诀 + 10 大考场陷阱）

> [!TIP]
> **考前黄金用法**
> - **考前 3 天**：通读全部 **21 张服务对比表**，重点标出你容易混淆的组合（尤其是网络、存储、数据库和安全四块）。
> - **考前 1 天 / 进考场前 30 分钟**：把文末 **40 条关键词秒杀口诀** 和 **10 大高频考场陷阱** 快速过两遍，考场上看到关键词直接触发条件反射！

---

## 一、网络与负载均衡（表 1 ～ 表 4）

### 1. Security Group（安全组）vs Network ACL（NACL）

| 对比维度 | Security Group（安全组） | Network ACL（网络访问控制列表） |
| :--- | :--- | :--- |
| **作用层级** | **实例 / 弹性网卡（ENI）级**（EC2、ALB、RDS、Lambda ENI） | **子网（Subnet）级**（保护进出该子网的所有流量） |
| **规则类型** | **仅支持 ALLOW（允许）**，默认隐式拒绝一切 | **同时支持 ALLOW 与 DENY（允许和明确拒绝）** |
| **状态性** | **有状态（Stateful）**：允许入站则回包自动放行 | **无状态（Stateless）**：入站和出站（含临时端口 `1024-65535`）必须双向单独放行 |
| **规则评估顺序** | 评估**所有规则**的并集，无编号顺序 | 严格按**规则编号从小到大**顺序匹配，命中即停止 |
| **能否引用其他 SG** | **可以**（如 RDS SG 仅放行来自 App SG 的 `3306`） | **不可以**（只能写 CIDR IP 段） |
| **考场秒选信号** | 精细控制应用层互访（ALB → EC2 → RDS） | **明确封禁（Explicit Deny）特定恶意 IP / IP 段** |

---

### 2. VPC Gateway Endpoint vs Interface Endpoint（AWS PrivateLink）

| 对比维度 | Gateway VPC Endpoint | Interface VPC Endpoint（PrivateLink） |
| :--- | :--- | :--- |
| **支持的服务** | **仅限 2 个：Amazon S3、Amazon DynamoDB** | **绝大多数其他 AWS 服务**（SQS、SNS、Secrets Manager、SSM、ECR、KMS、S3 等）以及自定义 SaaS Endpoint Service |
| **底层实现原理** | 在私有子网**路由表（Route Table）**添加前缀列表路由 | 在子网中创建带有私有 IP 的**弹性网卡（ENI）** |
| **费用（必考！）** | **完全免费**（0 小时费、0 数据处理费） | **收费**（按每小时/每 AZ + 每 GB 数据处理费） |
| **能否从本地机房经 VPN/DX 访问** | **不能**（仅限本 VPC 内流量） | **可以**（本地机房通过 VPN/Direct Connect 可直接访问） |
| **考场秒选信号** | 私有子网访问**同区域 S3 / DynamoDB** 省掉 NAT 网关高额流量费 | 私有子网访问 Secrets Manager / SSM / SQS，或跨账号跨 VPC 单向暴露私网 API（支持重叠 CIDR） |

---

### 3. VPC Peering vs Transit Gateway vs Site-to-Site VPN vs Direct Connect

| 连接方式 | 传输路径 | 带宽与延迟 | 加密特性 | 传递性 / 扩展性 | 考场秒选信号 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VPC Peering** | AWS 私有骨干网 | 无带宽瓶颈、低延迟 | 自动加密 | **不可传递**（A-B、B-C 不等于 A-C）；**不支持重叠 CIDR** | 2～3 个 VPC 之间低成本点对点私网互通 |
| **AWS Transit Gateway（TGW）** | AWS 私有骨干网 | 高带宽（单连接最高 50–100 Gbps） | 自动加密 | **星型中心枢纽（Hub-and-Spoke）**，支持传递路由，可连成百上千 VPC + VPN + DX | 连接**数十/上百个 VPC** 与本地机房，消除网状 Peering 噩梦 |
| **AWS Site-to-Site VPN** | 公共互联网（IPsec 隧道） | 每隧道最高 1.25 Gbps（受公网波动影响） | **原生 IPsec 加密** | 分钟级快速开通、低成本 | **快速低成本**连本地机房，或作为 **Direct Connect 的加密备份链路** |
| **AWS Direct Connect（DX）** | 物理专用光纤（不走公网） | 1 / 10 / 100 Gbps **稳定高带宽低延迟** | **默认不加密**（需加密可叠加 VPN 或 MACsec） | 开通耗时数周～数月，成本高 | 海量稳定混合云流量、金融合规低延迟、不经过公网 |

---

### 4. Application Load Balancer（ALB）vs Network Load Balancer（NLB）vs Gateway Load Balancer（GWLB）

| 对比维度 | ALB（应用负载均衡） | NLB（网络负载均衡） | GWLB（网关负载均衡） |
| :--- | :--- | :--- | :--- |
| **OSI 工作层** | **第 7 层（应用层）** | **第 4 层（传输层）** | **第 3 层（网络层，IP / GENEVE）** |
| **支持协议** | HTTP、HTTPS、WebSocket、gRPC | **TCP、UDP、TLS** | 所有 IP 数据包 |
| **静态公网 IP** | **无**（DNS 名称，底层 IP 动态变化） | **有**（每个 AZ 一个固定静态 IP，支持绑定 Elastic IP） | 透明网桥转发 |
| **高级路由能力** | 支持按 **URL 路径（`/api/*`）、Host 域名、HTTP Header、查询参数** 路由 | 不解析 HTTP 内容，仅按 IP/端口极速转发 | 将流量透明导流到第三方虚拟安全设备 |
| **支持 Target** | EC2、IP、**Lambda 函数**、ECS | EC2、IP、**ALB**（不支持直接挂 Lambda） | 第三方防火墙 / IDS / IPS / 深度包检测设备 |
| **考场秒选信号** | 微服务按路径/域名转发、HTTPS 卸载、挂载 WAF、Web 应用 | **超低延迟、每秒百万级并发、非 HTTP（TCP/UDP）、需要固定 IP 白名单、PrivateLink** | 集中部署第三方 Palo Alto/Fortinet 虚拟防火墙集群 |

---

## 二、计算与弹性（表 5 ～ 表 6）

### 5. EC2 5 大计费模式秒选表

| 计费模式 | 最高折扣 | 承诺周期 | 灵活性 | 考场秒选场景 |
| :--- | :--- | :--- | :--- | :--- |
| **On-Demand（按需）** | 无折扣（基准价） | 无承诺，按秒计费 | 最高，随开随停 | 短期临时测试、不可预测且**不可中断**的新业务 |
| **Compute Savings Plans** | 最高约 **66%** | 1 年或 3 年（承诺每小时消费美元额） | **极高**：自动跨实例系列、规格、区域、OS，且同时覆盖 **EC2 + Fargate + Lambda** | 长期稳定基线负载，且**未来计划换机型（如 x86→Graviton）或迁移至 Fargate/Lambda** |
| **EC2 Instance Savings Plans / Standard RI** | 最高约 **72%** | 1 年或 3 年 | 较低：Instance SP 锁定区域+实例系列；Standard RI 锁定区域+系列+OS（Convertible RI 可换但折扣约 66%） | 1～3 年内机型、区域**极其固定不变**的稳态负载，追求极限稳态折扣 |
| **Spot Instances（竞价）** | 最高 **90%** | 无承诺，**可能提前 2 分钟通知被回收** | 中（配合多样化机型池降低中断率） | **无状态、可容忍中断、支持 Checkpoint 的批处理、大数据、CI/CD、渲染、科学计算** |
| **Dedicated Hosts（专用宿主机）** | 可叠加预留折扣 | 按整台物理机付费 | 独占整台物理服务器，**可见物理插槽（Socket）与核心数（Core）** | **自带商业软件许可证（BYOL，按 Per-Socket / Per-Core 审计）** 或严苛物理隔离合规（注意区分 Dedicated Instances 不可见物理核！） |

---

### 6. EC2 Placement Groups（放置组）

| 类型 | 底层物理分布 | 跨 AZ 支持 | 数量限制 | 考场秒选信号 |
| :--- | :--- | :--- | :--- | :--- |
| **Cluster（集群）** | 紧密挤在同一物理机架附近 | **仅限单个 AZ** | 无硬性小上限 | **HPC（高性能计算）、紧耦合并行仿真、100 Gbps 极致低延迟节点互联** |
| **Spread（分散）** | 每台实例严格隔离在不同底层物理硬件机架 | 可跨多 AZ | **每个 AZ 最多 7 台实例** | 极少数极其关键的核心节点，需要**最大限度降低底层硬件同时故障风险** |
| **Partition（分区）** | 分成多个逻辑分区（每 AZ 最多 7 个分区），不同分区绝不共享底层机架 | 可跨多 AZ | 可支持数百台实例 | **Hadoop / HDFS、HBase、Cassandra、Kafka** 等具备分区拓扑感知的大数据分布式集群 |

---

## 三、存储全家桶（表 7 ～ 表 8）

### 7. Amazon S3 7 大主流存储类别全景表

> 所有标准多 AZ 类别持久性均为 **11 个 9（99.999999999%）**（单 AZ 类别除整 AZ 物理毁灭外也是 11 个 9）。

| 存储类别 | 冗余 AZ 数 | 可用性 SLA | 最短计费天数 | 最小计费大小 | 数据取回延迟 | 取回费 | 考场秒选信号 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **S3 Standard** | ≥ 3 AZ | 99.99% | 无 | 无 | 毫秒级 | 无 | 频繁访问的热数据、动态网站、大数据分析 |
| **S3 Intelligent-Tiering** | ≥ 3 AZ | 99.9% | 无 | 无（<128 KB 不分层） | 毫秒级（标准访问层） | **无取回费**（收极低对象监控费） | **访问模式未知、不可预测或忽冷忽热** |
| **S3 Standard-IA** | ≥ 3 AZ | 99.9% | **30 天** | 128 KB | 毫秒级 | 有（按 GB） | 长期保存、访问较少（如月访问 1 次），但**需要立刻毫秒级读取** |
| **S3 One Zone-IA** | **仅 1 AZ** | 99.5% | **30 天** | 128 KB | 毫秒级 | 有（按 GB） | **低频且可随时重新生成**的数据（如缩略图、次要副本），比 Standard-IA 便宜 20% |
| **S3 Glacier Instant Retrieval** | ≥ 3 AZ | 99.9% | **90 天** | 128 KB | **毫秒级** | 有（较高） | 几乎每季度才看一次的归档数据（医疗影像、新闻图库），但**查看时要求立刻毫秒返回** |
| **S3 Glacier Flexible Retrieval** | ≥ 3 AZ | 99.99% | **90 天** | 40 KB 额外元数据 | 加急 1–5 分钟 / 标准 3–5 小时 / 批量 5–12 小时 | 有（批量免费） | 每年访问 1～2 次的归档，可等待数分钟～数小时 |
| **S3 Glacier Deep Archive** | ≥ 3 AZ | 99.99% | **180 天** | 40 KB 额外元数据 | 标准 **12 小时** / 批量 **48 小时** | 有 | **全 AWS 最便宜存储**！7～10 年金融/法规冷归档，可等 12～48 小时 |

> [!NOTE]
> 补充新秀：**S3 Express One Zone** 是超高性能单 AZ 目录桶类别，提供**个位数毫秒级访问延迟**（比 S3 Standard 快最高 10 倍），适合 AI/ML 训练与极速高频读取小对象。

---

### 8. EBS vs Instance Store vs EFS vs FSx 全对比

| 存储服务 | 存储类型 | 作用域 | 共享能力 | 核心性能与特性 | 考场秒选信号 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **EBS `gp3`** | 网络块存储（SSD） | **单 AZ** | 单机挂载 | 免费基线 3,000 IOPS / 125 MB/s，上限 16,000 IOPS，IOPS 与容量解耦 | 绝大多数 EC2 启动盘、常规 Web 与中小型数据库（性价比首选） |
| **EBS `io2` / `io2 Block Express`** | 高性能块存储（SSD） | **单 AZ** | 支持同 AZ Multi-Attach（需集群文件系统） | 上限 **256,000 IOPS**、亚毫秒延迟、99.999% 持久性 | 关键核心 OLTP 数据库（Oracle / SAP HANA / >16,000 IOPS） |
| **EBS `st1` / `sc1`** | 吞吐/冷数据 HDD | **单 AZ** | 单机挂载 | **不能作为启动盘**！`st1` 适合 500 MB/s 顺序吞吐；`sc1` 极低频冷数据 | 大数据、Kafka、数据仓库顺序流处理（低成本 HDD） |
| **EC2 Instance Store** | **物理本地 NVMe 块盘** | 绑定单台宿主机 | 不可共享 | **百万级超高 IOPS、最低延迟；易失性（Stop/故障数据清空）** | 临时缓存、缓冲区、Scratch 临时计算空间（丢数据无所谓） |
| **Amazon EFS** | 托管 **Linux NFSv4** 文件存储 | **多 AZ（Regional）** | 数千台 Linux EC2/ECS/Lambda 跨 AZ 同时读写 | 按需无限自动扩缩容，支持生命周期自动转 IA | **Linux 跨多 AZ 共享 POSIX 文件目录**（CMS、WordPress、共享上传目录） |
| **Amazon FSx for Windows File Server** | 托管 **Windows SMB** 文件存储 | 单 AZ / **多 AZ** | 多台 Windows/Linux 共享 | 原生 **SMB + NTFS 权限 + Microsoft Active Directory（AD）** 集成 | Windows 企业文件共享、.NET 传统应用迁移 |
| **Amazon FSx for Lustre** | 高性能并行 POSIX 文件系统 | 单 AZ / Scratch 或 Persistent | 数百台计算节点并发 | **亚毫秒级延迟、数百 GB/s 吞吐、原生双向联动 S3** | **HPC 高性能计算、机器学习/深度学习训练、基因测序、金融建模** |
| **Amazon FSx for NetApp ONTAP** | 多协议全功能企业 NAS | 多 AZ | 同时支持 **NFS + SMB + iSCSI** | 完整 NetApp 快照、去重、压缩、SnapMirror 混合云复制 | 本地 NetApp NAS 平滑上云、同时需要 NFS + SMB 跨平台共享 |

---

## 四、数据库与缓存（表 9 ～ 表 11）

### 9. RDS Multi-AZ vs RDS Read Replica vs Amazon Aurora vs Aurora Serverless v2

| 对比维度 | RDS Multi-AZ（实例模式） | RDS Read Replica（只读副本） | Amazon Aurora（标准集群） | Aurora Serverless v2 |
| :--- | :--- | :--- | :--- | :--- |
| **核心目的** | **高可用（HA）与故障转移** | **读流量扩展（Read Scaling）** | 云原生高性能高可用关系库 | **剧烈波动/不可预测负载自动扩缩** |
| **复制方式** | **同步复制**（RPO = 0） | **异步复制**（存在轻微延迟） | 共享分布式存储卷（跨 3 AZ 存 **6 份副本**） | 共享分布式存储卷 |
| **备节点能否对外提供读？** | **不能！**（纯热备，仅 Multi-AZ DB Cluster 模式有可读备节点） | **可以**（最多 5 个，支持跨区域） | **可以**（最多 **15 个** 低延迟只读副本） | 可以（读写节点均可自动伸缩） |
| **故障转移机制** | **全自动**（约 60 秒 DNS 切换，无需改代码） | 需人工手动 Promote 提升为主库 | **全自动**（通常 < 30 秒，副本直接升主） | 全自动，且扩缩容毫秒级不断连 |
| **跨区域能力** | 仅同区域跨 AZ | 支持跨区域异步只读副本 | **Aurora Global Database**（< 1 秒复制、RTO < 1 分钟） | 支持与 Global Database 配合 |
| **兼容引擎** | MySQL、PostgreSQL、MariaDB、Oracle、SQL Server | MySQL、PostgreSQL、MariaDB、Oracle、SQL Server | **仅限 MySQL 和 PostgreSQL 兼容** | **仅限 MySQL 和 PostgreSQL 兼容** |

---

### 10. AWS 数据库与分析服务选型总表

| 服务名称 | 类型 | 典型适用场景 & 考场秒杀关键词 |
| :--- | :--- | :--- |
| **Amazon RDS** | 关系型（OLTP） | 传统 SQL 事务、复杂 JOIN、需要 Oracle / SQL Server / MariaDB / MySQL / PostgreSQL |
| **Amazon Aurora** | 云原生关系型（OLTP） | MySQL/PG 兼容，要求比标准 RDS 快 3～5 倍、最高 128 TB 自动扩存储、15 个副本或 Global DB |
| **Amazon DynamoDB** | 键值 / 文档 NoSQL（Serverless） | **单数字毫秒级延迟**、海量高并发（每秒千万请求）、弹性 Schema、单条 Item ≤ **400 KB**、Global Tables、TTL |
| **Amazon ElastiCache** | 内存缓存（Redis / Memcached） | **亚毫秒级读延迟**、Session 共享、游戏排行榜、减轻 RDS 热点读压力 |
| **Amazon Redshift** | PB 级列式数据仓库（OLAP） | 企业级大规模 BI 报表、复杂海量 SQL 聚合分析、Redshift Spectrum 联合查询 S3 |
| **Amazon Athena** | Serverless 交互式 SQL 查询引擎 | **直接对 S3 上的文件（推荐 Parquet + 分区）跑 Ad-hoc 临时 SQL**，按扫描 TB 数付费，零运维 |
| **Amazon OpenSearch** | 搜索与日志分析引擎 | 全文检索、模糊搜索、商品搜索、实时日志可视化分析（Kibana / OpenSearch Dashboards） |
| **Amazon Neptune** | 托管图数据库（Graph DB） | **高度互联关系网**：社交好友推荐、金融反欺诈资金链、知识图谱 |
| **Amazon DocumentDB** | 托管文档数据库 | **MongoDB 兼容** 的 JSON 文档型工作负载无缝上云 |
| **Amazon Timestream** | Serverless 时序数据库 | IoT 传感器海量时间序列指标存储、实时趋势监控 |

---

### 11. ElastiCache for Redis vs Memcached

| 对比维度 | ElastiCache for Redis（及 Valkey） | ElastiCache for Memcached |
| :--- | :--- | :--- |
| **数据结构** | **丰富**：String、Hash、List、Set、**Sorted Sets（排行榜）**、Geospatial、Pub/Sub | 仅简单 Key-Value 字符串 |
| **高可用 / 复制** | 支持 **Multi-AZ 自动故障转移** 与只读副本 | **不支持**复制与自动故障转移（节点挂了直接缓存穿透） |
| **持久化与备份** | 支持 AOF/RDB 快照持久化与恢复 | **纯内存，不支持持久化** |
| **架构扩展特点** | 单核主导（集群模式支持分片），功能极其全面 | **多线程架构**，简单大内存纯缓存横向分片极快 |
| **考场秒选信号** | 95% 场景选 Redis：排行榜、Session 持久高可用、复杂数据结构、需要加密/AUTH | 仅当明确强调 **「最简单的纯内存缓存 + 多线程架构 + 不需要持久化和主从复制」** 时选 Memcached |

---

## 五、DNS、加速与解耦（表 12 ～ 表 14）

### 12. Route 53 Alias vs CNAME 与 7 大路由策略秒选表

**Alias vs CNAME 核心区别**：
- **Alias（别名记录）**：AWS 专属；**支持裸域名（Zone Apex，如 `example.com`）**；直接指向 AWS 资源（ALB、CloudFront、S3 静态站、API Gateway、Global Accelerator）且**查询免费**；自动追踪底层 IP 变化与目标健康状态。
- **CNAME**：标准 DNS 记录；**严禁用于裸域名**（只能用于子域名如 `www.example.com`）；解析收费；可用于指向外部非 AWS 域名。

| 路由策略 | 一句话原理 | 考场秒选关键词 |
| :--- | :--- | :--- |
| **Simple（简单）** | 单记录直接返回（多 IP 时随机轮询），不支持健康检查 | 单一资源常规解析 |
| **Weighted（加权）** | 按权重比例分配流量（如 90% / 10%） | **灰度发布、金丝雀测试、蓝绿渐进切流、A/B 测试** |
| **Latency（延迟）** | 将用户解析至对其**网络延迟最低**的 AWS 区域 | 全球多区域部署，追求**最低网络延迟（Lowest Latency）** |
| **Failover（故障转移）** | 主（Primary）配健康检查，主挂掉自动切备（Secondary） | **主备灾备（Active-Passive）**、故障自动切 S3 静态维护页 |
| **Geolocation（地理位置）** | 严格按用户所在**国家 / 大洲 / 州**精准匹配 | **内容本地化、版权地域限制（仅限日本访问）、合规数据隔离** |
| **Geoproximity（地理邻近）** | 按物理经纬度距离就近分配，支持用 **Bias（偏移量）** 微调覆盖范围 | 动态扩大或缩小某区域辐射用户范围（需 Route 53 Traffic Flow） |
| **Multivalue Answer（多值应答）** | 随机返回最多 **8 条通过健康检查** 的记录 IP | 轻量级客户端容错多 IP 返回（注意：不是真正 ELB 负载均衡！） |

---

### 13. Amazon CloudFront vs AWS Global Accelerator

| 对比维度 | Amazon CloudFront（CDN） | AWS Global Accelerator |
| :--- | :--- | :--- |
| **核心能力** | **边缘缓存 + HTTP/HTTPS 加速** | **基于 AWS 全球骨干网的 Anycast 路由加速**（不做内容缓存！） |
| **支持协议** | **仅限 HTTP / HTTPS**（第 7 层） | **TCP 和 UDP**（第 4 层，涵盖所有 HTTP 与非 HTTP 协议） |
| **IP 特性** | 全球边缘节点动态 IP（非 2 个专属固定 IP） | 分配 **2 个全球固定 Anycast 静态公网 IP** |
| **故障切换速度** | 受源站故障切换组或 DNS 策略影响 | **亚分钟级（约 30 秒内）极速跨区域健康切流，彻底绕开 DNS TTL 缓存问题** |
| **考场秒选信号** | 静态网页/图片/视频分发、S3 OAC 安全加速、动态 HTTP API 加速、挂载 WAF | **实时游戏（UDP）、VoIP、IoT、非 HTTP TCP 协议、需要 2 个固定 Anycast IP、避开 DNS 缓存做极速全球灾备切流** |

---

### 14. 消息队列、事件总线与实时流对比（7 大解耦神器）

| 服务 | 模型 | 排序 / 去重 / 持久化 | 考场秒杀关键词 |
| :--- | :--- | :--- | :--- |
| **SQS Standard** | 点对点拉取（Pull）队列 | 无限吞吐、**尽力排序、至少一次（可能重复）**、最多保留 14 天 | 通用异步解耦、削峰填谷、搭配 ASG 按队列深度扩缩容 |
| **SQS FIFO** | 点对点拉取（Pull）队列 | 最高 300 msg/s（批处理 3,000；高吞吐模式更高）、**严格顺序 + 精确一次（不重复）** | 订单支付扣款、银行交易等**严禁乱序与重复**的队列（DLQ 也必须是 FIFO！） |
| **Amazon SNS** | 发布/订阅推送（Pub/Sub Push） | 一对多广播推送，支持 SQS/Lambda/HTTP/Email/SMS（SNS FIFO 可配 SQS FIFO） | **SNS + SQS 扇出（Fan-out）模式**、监控告警邮件短信通知 |
| **Amazon EventBridge** | 无服务器事件总线（Event Bus） | 基于 JSON 内容精细过滤规则、连接 **AWS 服务 + 第三方 SaaS（Zendesk/Shopify）**、Schema Registry、定时调度（Scheduler） | **复杂事件驱动路由**、多账号/SaaS 集成、精细规则过滤、替代 Cron 定时触发 |
| **Kinesis Data Streams** | 实时数据流（按 Shard 分片或 On-Demand） | **亚秒级真实时**、保留 1～365 天、支持**多消费者独立并行消费与历史重放** | 实时风控、实时欺诈检测、IoT 高频流式大屏（对接 Lambda / Managed Flink） |
| **Amazon Data Firehose** | 全托管近实时流投递（Near Real-Time） | **全自动扩缩（无需管 Shard）**、批量缓冲（最小 60s/1MB）、**原生 JSON 转 Parquet** 直写 S3/Redshift/OpenSearch | **免运维流式落盘到 S3 数据湖 / Redshift / OpenSearch**（不需自定义实时计算） |
| **Amazon MQ** | 托管传统消息中间件（ActiveMQ / RabbitMQ） | 支持 **AMQP、MQTT、STOMP、JMS、OpenWire** 行业标准协议 | **传统企业应用“零代码重写”平滑迁移上云**（不改现有 RabbitMQ/JMS 代码） |

---

## 六、无服务器与容器（表 15）

### 15. Lambda vs ECS Fargate vs ECS EC2 vs EKS vs Elastic Beanstalk vs App Runner

| 服务 | 抽象层级 | 底层服务器运维 | 计费方式 | 考场秒选信号 |
| :--- | :--- | :--- | :--- | :--- |
| **AWS Lambda** | Serverless 函数（FaaS） | **零运维** | 按调用次数 + 毫秒级执行时长（闲置 0 元） | 事件驱动、定时短任务、API 后端；**硬限制：单次最长 15 分钟、最大 10 GB 内存** |
| **ECS + AWS Fargate** | Serverless 容器 | **零运维**（不管 EC2） | 按容器任务 vCPU + 内存秒级计费 | 已有 Docker 镜像、想跑超 15 分钟长驻微服务、小团队追求**最小运维 + 原生集成 AWS** |
| **ECS + EC2** | 容器编排（自管宿主机） | 需管 EC2 补丁、扩缩与装箱 | 仅付底层 EC2 费（可用 Spot/RI/GPU） | 需要极细粒度控制底层宿主机、挂载特殊 GPU 或深度压榨 RI/Spot 成本 |
| **Amazon EKS** | 托管 Kubernetes | 管理控制平面（可配 Fargate 或 EC2 节点） | 控制平面约 USD 0.10/小时 + 节点费用 | **团队已有成熟 K8s 经验、跨云/混合云可移植性（避免厂商锁定）、重度依赖 K8s 生态** |
| **Elastic Beanstalk** | PaaS 托管应用部署 | 自动建好 EC2/ASG/ALB（底层资源仍归你可见可调） | 服务本身免费，只付底层 EC2/RDS 等资源费 | 传统 Java WAR/JAR 开发者希望**快速一键上线**，不想手写 VPC/ALB/ASG，同时保留底层控制权 |
| **AWS App Runner** | 全托管容器/源码 Web 运行时 | **极简零运维**（连 ALB 和 VPC 都帮你全包） | 按计算/内存消耗付费（无请求自动缩低） | 最快速度把一个源码仓库或 ECR 容器跑成带 HTTPS 域名的 Web 服务/API |

---

## 七、安全、加密与监控审计（表 16 ～ 表 19）

### 16. KMS vs CloudHSM vs ACM vs Secrets Manager vs SSM Parameter Store

| 服务 | 核心职责 | 考场必背区别与秒选信号 |
| :--- | :--- | :--- |
| **AWS KMS** | 托管多租户密钥管理与数据加解密 | 原生集成几乎全部 AWS 服务（S3/EBS/RDS/DynamoDB），支持自动年度密钥轮换、CloudTrail 完整审计 |
| **AWS CloudHSM** | **单租户独占物理硬件 HSM** | 金融/政府严格合规要求 **FIPS 140-2/3 Level 3 单租户独占硬件**，AWS 无法触碰密钥 |
| **AWS Certificate Manager（ACM）** | 免费签发与自动续期 SSL/TLS 证书 | 为 **CloudFront、ALB、API Gateway** 提供**免费公有 HTTPS 证书并自动续期**（注意：ACM 公有证书不能下载导出装在 EC2 内部！） |
| **AWS Secrets Manager** | 数据库密码与机密凭据保险箱（收费） | **核心杀手锏：原生开箱即用支持 RDS / Aurora / Redshift 密码自动轮换**，集成跨区域密钥复制 |
| **SSM Parameter Store** | 层级化配置中心与加密参数存储（标准层免费） | 存普通应用配置（类比 Nacos/Spring Cloud Config）或廉价 KMS 加密机密，**无原生内置 RDS 自动轮换** |

---

### 17. WAF vs Shield vs AWS Network Firewall vs Firewall Manager

| 服务 | 防护层级 | 核心职责与考场秒选信号 |
| :--- | :--- | :--- |
| **AWS WAF** | **第 7 层（HTTP/HTTPS）** | 挂载在 **CloudFront / ALB / API Gateway / AppSync** 上；防 **SQL 注入、XSS、高频 CC 刷接口（Rate-based Rule）、地理国家封禁** |
| **AWS Shield Standard** | **第 3 / 4 层（网络/传输层）** | **默认免费自动开启**！抵御常规 SYN Flood、UDP 反射等基础设施级 DDoS 攻击 |
| **AWS Shield Advanced** | 第 3 / 4 / 7 层增强 DDoS | 付费企业级（月费 3,000 美元起）：**24/7 AWS SRT（响应团队）专家支持、DDoS 导致的扩容账单费用保护（Cost Protection）**、免费含 WAF |
| **AWS Network Firewall** | **VPC 边界第 3～7 层有状态防火墙** | 底层基于 GWLB，支持深度包检测（DPI）、基于域名的出站白名单过滤（如仅放行私有子网访问 `*.maven.org`）、IPS 入侵防御 |
| **AWS Firewall Manager** | **多账号安全策略集中编排** | 在 **AWS Organizations** 内跨几十上百个 AWS 账号一键统一强制下发 WAF、Shield Advanced、Security Group 和 Network Firewall 规则 |

---

### 18. 安全检测“五剑客”：GuardDuty vs Inspector vs Macie vs Security Hub vs Detective

| 服务 | 一句话精准定位 | 考场必考触发词 |
| :--- | :--- | :--- |
| **Amazon GuardDuty** | **智能威胁与入侵检测（无 Agent）** | 分析 CloudTrail + VPC Flow Logs + DNS 日志，发现**挖矿木马、异常国家登录、端口扫描、C2 恶意通信** |
| **Amazon Inspector** | **软件漏洞（CVE）与网络暴露扫描** | 自动持续扫描 **EC2 操作系统包、ECR Docker 镜像、Lambda 代码** 的已知 CVE 安全漏洞 |
| **Amazon Macie** | **S3 敏感隐私数据（PII）发现** | 用机器学习扫描 **S3 存储桶** 中的**信用卡号、身份证/社保号、个人敏感信息（PII）** |
| **AWS Security Hub** | **安全告警聚合大盘 + 合规基线检查** | 汇总 GuardDuty/Inspector/Macie/Config 所有告警到单一视图，自动按 **CIS / PCI-DSS** 合规标准打分 |
| **Amazon Detective** | **安全事件根因可视化溯源调查** | 已被入侵后，通过图谱可视化分析「攻击者究竟是怎么进来的、影响了哪些资源」（事后法医调查） |

---

### 19. 监控审计“三驾马车”：CloudWatch vs CloudTrail vs AWS Config

| 对比维度 | Amazon CloudWatch | AWS CloudTrail | AWS Config |
| :--- | :--- | :--- | :--- |
| **核心问题** | **系统性能健康吗？**（Performance） | **谁在何时调用了什么 API？**（Who did What） | **资源配置历史上怎么变的？合规吗？**（Configuration & Compliance） |
| **典型内容** | CPU/网络/磁盘 I/O 指标、应用日志（Logs）、阈值告警（Alarms）；**内存（RAM）与磁盘剩余空间必须装 CloudWatch Agent 上报！** | 账号内所有控制台/CLI/SDK **API 调用审计记录**（如谁删了 S3 桶、谁改了安全组） | 资源配置快照时间线、规则合规检查（如检测是否有未加密 EBS 卷或公网开放 SSH），支持自动触发 SSM 修复 |

---

## 八、灾备与数据迁移（表 20 ～ 表 21）

### 20. 4 大灾备策略（Disaster Recovery Strategies）

```mermaid
flowchart LR
    B["1. Backup & Restore (最低成本 | RTO/RPO 小时级)"] --> P["2. Pilot Light 指示灯 (数据同步, 应用停机 | RTO 十几分钟)"]
    P --> W["3. Warm Standby 暖备 (缩容版 24/7 运行 | RTO 几分钟)"]
    W --> M["4. Multi-Site Active-Active (最高成本 | RTO/RPO 近乎 0)"]
```

| 灾备策略 | 灾备区平时状态 | RPO（丢数据量） | RTO（恢复耗时） | 平时成本 | 考场秒选关键词 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Backup & Restore（备份与恢复）** | 仅存备份快照/S3，零运行实例 | 小时级 | 小时级 | **最低** | 预算极紧、非核心内部系统、容忍数小时停机 |
| **Pilot Light（指示灯）** | **核心数据库持续实时同步**，应用服务器平时**关机/未启动** | 秒～分钟级 | 约 10～30 分钟（需先拉起应用层） | 较低 | 数据不能丢太多、预算有限、可容忍十几分钟拉起应用 |
| **Warm Standby（暖备）** | **缩小规模的完整核心环境 24/7 运行**，数据库实时同步 | 秒级 | **几分钟**（只需迅速扩容 + 切 DNS） | 中等 | 要求分钟级恢复，但不想花双活 100% 满载成本 |
| **Multi-Site Active-Active（双活）** | 多个区域**同时 100% 满载承载线上真实流量** | **近乎 0** | **秒级 / 近乎 0** | **最高** | 核心支付、全球顶级业务，**零停机（Zero Downtime）** 刚性要求 |

---

### 21. 数据迁移选型速查表

| 迁移服务 | 适用数据类型 | 传输方式 | 考场秒选信号 |
| :--- | :--- | :--- | :--- |
| **AWS DataSync** | 本地 NFS / SMB / HDFS / 对象存储 → **S3 / EFS / FSx** | **在线高速传输**（公网或 Direct Connect） | 已有良好带宽、TB 级文件**在线高速同步 / 定时增量迁移**、需要自动校验与限速 |
| **AWS Storage Gateway** | 本地混合云应用无缝扩展访问云端存储 | 在线混合云缓存网关（本地虚拟机/硬件） | **本地机房应用暂时不上云，但想低延迟本地缓存热点数据 + 背后自动无限落盘到 S3**（S3 File / Volume / Tape Gateway） |
| **AWS Snowball Edge** | 海量本地文件（几十 TB ～ 几百 TB）或离线边缘计算 | **离线寄送物理加密硬件设备** | **带宽极窄（如 50–100 Mbps）+ 数据极大（>50 TB）+ 工期紧（1～2 周内）**，或无网船舶/矿山边缘计算 |
| **AWS Transfer Family** | 传统文件交换协议（**SFTP / FTPS / FTP / AS2**） | 全托管公网/私网端点直连 S3 / EFS | 外部合作伙伴**必须继续使用传统 SFTP/FTPS 客户端**上传文件到 S3，不能改代码 |
| **AWS DMS + AWS SCT** | 数据库在线迁移（Oracle/SQL Server/MySQL/PG/MongoDB 等） | 在线 **全量 + CDC 实时增量同步（近零停机）** | 同构迁移直接用 **DMS**；**异构迁移（如 Oracle → Aurora PG）必须先用 SCT 转 Schema 再用 DMS 搬数据** |

---

## 九、SAA-C03 考场关键词 → 秒选服务对照口诀（40 条）

| # | 题干出现这些关键词 | 直接锁定目标答案 |
| :-: | :--- | :--- |
| 1 | EC2 / ECS / Lambda 访问 S3/DynamoDB 且严禁硬编码密钥 | **IAM Role（Instance Profile / Task Role）** |
| 2 | 第三方外部 AWS 账号跨账号只读访问 + 防困惑代理人 | **IAM Role + `STS:AssumeRole` + `ExternalId`** |
| 3 | 多账号 Organizations 强制限制连成员账号 Root 也不能越权 | **SCP（Service Control Policy）** |
| 4 | 禁止用户绕过 CloudFront 直接访问私有 S3 桶 | **CloudFront OAC（Origin Access Control）+ Bucket Policy** |
| 5 | 金融合规 WORM 7 年内连 Root 都不可删除或缩短保留期 | **S3 Versioning + S3 Object Lock（Compliance Mode）** |
| 6 | 单租户独占物理加密硬件 + FIPS 140-2/3 Level 3 | **AWS CloudHSM** |
| 7 | RDS 数据库密码每 30 天自动无停机轮换 + 最小运维 | **AWS Secrets Manager** |
| 8 | 立刻在 VPC 层明确拒绝（Explicit Deny）某个恶意 IP 段 | **Network ACL（NACL）最小编号 DENY 规则** |
| 9 | 私有子网访问同区域 S3/DynamoDB 消除天价 NAT 网关费 | **Gateway VPC Endpoint（免费）** |
| 10 | 跨账号向几十家客户 VPC 暴露单一私网 API（且 CIDR 重叠） | **NLB + AWS PrivateLink（VPC Endpoint Service）** |
| 11 | 移除堡垒机、关闭 SSH 22 端口、无 `.pem` 密钥登录 EC2 并审计 | **AWS Systems Manager Session Manager** |
| 12 | 防 SQL 注入、XSS、HTTP 刷接口限流、国家地区封禁 | **AWS WAF** |
| 13 | 扫描 S3 里的 PII 个人隐私、信用卡号、社保号 | **Amazon Macie** |
| 14 | 无需装 Agent 检测 EC2 挖矿、异常 API、端口扫描威胁 | **Amazon GuardDuty** |
| 15 | 持续扫描 EC2 操作系统 / ECR 容器镜像 CVE 软件漏洞 | **Amazon Inspector** |
| 16 | 监控 EC2 的 **内存（RAM）使用率** 或 **磁盘剩余空间** | **安装并配置 CloudWatch Agent（自定义指标）** |
| 17 | 数百万 C 端移动/Web 用户社交登录 + 获取临时凭证直传 S3 | **Cognito User Pools + Cognito Identity Pools** |
| 18 | 跨 AZ 高可用 Web 应用 + 防止节点故障丢用户登录态 | **Session 外置 ElastiCache/DynamoDB + 多 AZ ALB + ASG** |
| 19 | RDS 自动跨 AZ 故障转移（RPO=0，60s 恢复） | **RDS Multi-AZ** |
| 20 | 分流 RDS 繁重的 BI 报表只读查询压力 | **RDS Read Replica（只读副本）** |
| 21 | 跨区域复制 < 1 秒 + 异地本地读 + 跨区域 RTO < 1 分钟 | **Amazon Aurora Global Database** |
| 22 | AWS Lambda 突发高并发打满 RDS 数据库最大连接数 | **Amazon RDS Proxy** |
| 23 | 不可预测的 MySQL/PG 剧烈波动负载，亚秒级自动扩缩不断连 | **Amazon Aurora Serverless v2** |
| 24 | DynamoDB 热点读从毫秒优化到**微秒级（Microseconds）** | **DynamoDB Accelerator（DAX）** |
| 25 | DynamoDB 免费自动清除 N 天前过期记录（不消耗 WCU） | **DynamoDB TTL（Time to Live）** |
| 26 | 实时游戏排行榜（Sorted Sets）+ Multi-AZ 自动故障转移 | **ElastiCache for Redis** |
| 27 | 严格顺序 + 精确一次消费 + 隔离毒丸消息 | **SQS FIFO + FIFO 死信队列（DLQ）** |
| 28 | 一条订单事件同时发给 3 个独立微服务，互不影响且不丢消息 | **SNS + SQS 扇出（Fan-out）模式** |
| 29 | 裸域名（`example.com`）指向 ALB / CloudFront | **Route 53 Alias 记录** |
| 30 | 灰度发布 / 10% 金丝雀流量验证新版本 | **Route 53 Weighted Routing（加权路由）** |
| 31 | 非 HTTP 的 UDP/TCP 游戏加速 + 2 个全球 Anycast 静态 IP | **AWS Global Accelerator** |
| 32 | 自定义 TCP/UDP 协议 + 百万并发 + 客户防火墙白名单静态 IP | **Network Load Balancer（NLB）** |
| 33 | Linux 多台 EC2 跨多 AZ 并发共享 POSIX 目录 | **Amazon EFS** |
| 34 | Windows 应用需要 SMB + NTFS + Active Directory 域控共享 | **Amazon FSx for Windows File Server** |
| 35 | HPC / ML 深度学习训练 + 百 GB/s 吞吐 + 原生联动 S3 | **Amazon FSx for Lustre** |
| 36 | S3 访问模式完全未知、忽冷忽热且无取回费 | **S3 Intelligent-Tiering** |
| 37 | 跨洋长距离上传 5 GB+ 大视频到单区域 S3 + 断点续传 | **S3 Transfer Acceleration + Multipart Upload** |
| 38 | 无服务器 Ad-hoc SQL 查 S3 日志并同时提速 + 降本 80% | **Amazon Athena + Parquet/ORC 列式转换 + S3 分区** |
| 39 | 3 年稳态负载，未来打算从 x86 换 Graviton 或迁至 Fargate | **Compute Savings Plans** |
| 40 | Oracle → Aurora PostgreSQL 异构数据库近零停机上云 | **AWS SCT（转 Schema）+ AWS DMS（Full Load + CDC）** |

---

## 十、十大最容易选错的考场陷阱（避坑必背！）

1. **陷阱 1：以为 Security Group 可以写 `DENY` 规则拦截恶意 IP**
   - ❌ 错！Security Group **只能写 ALLOW**；明确封禁特定恶意 IP 必须用 **NACL**（或在应用层用 **AWS WAF**）。
2. **陷阱 2：以为把只读报表查询指到标准 RDS Multi-AZ 的 Standby 备库能分摊读压力**
   - ❌ 错！传统 RDS Multi-AZ 的 Standby 只是热备，**不能接受读流量**！分担读流量必须建 **Read Replica**（或用 Aurora / RDS Multi-AZ DB Cluster）。
3. **陷阱 3：以为 CloudWatch 默认监控 EC2 的内存（RAM）和磁盘空间**
   - ❌ 错！Hypervisor 看不到操作系统内部状态。CloudWatch 默认只监控 CPU、磁盘 I/O、网络流量；**RAM 和磁盘使用率必须装 CloudWatch Agent**！
4. **陷阱 4：以为 SSM Parameter Store 和 Secrets Manager 一样支持内置 RDS 自动轮换**
   - ❌ 错！题干只要提「**自动轮换数据库密码且最小运维**」，必须选 **Secrets Manager**！
5. **陷阱 5：以为给 SQS FIFO 队列配个便宜的 SQS Standard 队列当死信队列（DLQ）可以省钱**
   - ❌ 错！**FIFO 只能配 FIFO DLQ，Standard 只能配 Standard DLQ**，不能混搭！
6. **陷阱 6：以为单 AZ 的 EBS 卷开启 Multi-Attach 就能给 3 个 AZ 的 EC2 共享文件**
   - ❌ 错！EBS 永远绑定在**单个 AZ**，且 Multi-Attach 仅支持 `io1/io2` 并需要集群文件系统；跨 AZ 共享 Linux 文件必须用 **Amazon EFS**！
7. **陷阱 7：混淆 Dedicated Instances 与 Dedicated Hosts（BYOL 许可）**
   - ❌ 错！看到「**按物理 Socket / Core 计费的商业软件 BYOL 许可**」，必须选 **Dedicated Hosts**，因为 Dedicated Instances 隐藏底层物理插槽和核心数！
8. **陷阱 8：看到跨国加速就无脑选 CloudFront，没注意题干是 UDP 游戏或要固定静态 IP**
   - ❌ 错！CloudFront 只管 HTTP/HTTPS 缓存分发；**UDP/非 HTTP TCP + 2 个全球静态 Anycast IP + 避开 DNS 缓存快速切流** 必须选 **Global Accelerator**！
9. **陷阱 9：把 4 小时批处理任务塞进单个 AWS Lambda，或把 50 MB PDF 存进 DynamoDB Item**
   - ❌ 错！牢记两大硬限制：**Lambda 单次最长仅 15 分钟**（长任务用 ECS Fargate / AWS Batch / Step Functions 编排）；**DynamoDB 单条记录上限仅 400 KB**（大文件放 S3，表里只存 S3 路径）！
10. **陷阱 10：以为开了 S3 跨区域复制（CRR）就会自动把历史老文件也复制过去**
    - ❌ 错！开启 CRR（且必须两端先开 Versioning）**只复制之后新上传的对象**；复制存量历史对象必须额外使用 **S3 Batch Replication**！

---

[🏠 返回目录](../README.md) | [📝 模拟卷一](../exams/mock-exam-01-secure-resilient.md) | [📝 模拟卷二](../exams/mock-exam-02-performance-cost.md) | [🇯🇵 赴日术语表](japan-it-aws-glossary.md)
