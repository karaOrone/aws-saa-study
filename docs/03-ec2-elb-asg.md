[⬅️ 上一章：02. VPC 虚拟私有云](02-vpc-networking.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：04. S3 与存储全家桶](04-s3-and-storage.md)

# 第 3 章：计算核心 EC2、负载均衡 ELB 与弹性伸缩 ASG

> [!NOTE]
> **Java 工程师视角速通本章**
> 把传统的本地部署搬上 AWS，这一章的三个服务正好对应你最熟悉的铁三角：
> * **EC2** = 跑 Spring Boot / Tomcat 的 Linux 云服务器
> * **ELB（ALB / NLB）** = AWS 全托管、永不宕机的超级 Nginx / LVS 负载均衡器（ロードバランサー）
> * **ASG（Auto Scaling Group）** = 流量来了自动多开几台 Tomcat、半夜流量跌了自动关掉省钱的“全自动弹性调度大管家”（オートスケーリング）

---

## 一、Amazon EC2 核心基础

### 1. 秒懂 EC2 实例命名规则（以 `m6i.large` 为例）

看到 `m6i.large` 或 `c7g.2xlarge` 时，不用死记硬背，拆成 4 段立刻明白它的硬件配置：
* **`m`（实例家族 / Family）**：决定 CPU 与内存比例及用途（如 `m` 通用、`c` 计算、`r` 内存）。
* **`6`（代数 / Generation）**：数字越大越新，通常性价比更高、性能更强（比如能选 `m7i`/`m6i` 就别选老旧的 `m4`）。
* **`i`（附加特性 / Capabilities）**：
  * `i` = Intel 处理器；`a` = AMD 处理器；**`g` = AWS 自研 Graviton ARM 处理器**（同等性能通常比 x86 **便宜约 20% 且更省电**，Java 应用因为跨平台 JVM 天然极度友好，是现代日企降本最爱！）
  * `n` = 增强网络带宽；`d` = 带本地 NVMe 实例存储盘。
* **`large`（实例规格 / Size）**：决定 vCPU 和内存大小（`nano` -> `micro` -> `small` -> `medium` -> `large` -> `xlarge` -> `2xlarge` ... -> `metal` 裸金属）。

### 2. 常见实例家族选型速查表（Domain 3 高性能架构常考）

| 家族前缀 | 类型定位 | 典型硬件特征 | 适用场景（考题识别词） |
| :---: | :--- | :--- | :--- |
| **`T`**（如 `t3`/`t4g`） | 突发性能型（Burstable） | 平时低基准 CPU，攒 **CPU Credits（积分）** 应对突发峰值 | 开发测试、低流量网站、微服务小节点（注意开启 Unlimited 防止积分用光被限速） |
| **`M`**（如 `m6i`/`m7g`） | 通用均衡型（General Purpose） | CPU、内存、网络均衡 | **Java Spring Boot Web 应用默认首选**、中小数据库 |
| **`C`**（如 `c6i`/`c7g`） | 计算优化型（Compute Optimized） | 高性价比高频 CPU（低内存比） | 高并发无状态 API、批处理、科学计算、视频转码、游戏服务器 |
| **`R` / `X`**（如 `r6i`/`r7g`） | 内存优化型（Memory Optimized） | 超大内存容量比 | **Redis/Memcached 缓存、Elasticsearch、大堆内存 JVM、内存数据库（SAP HANA）** |
| **`I` / `D`**（如 `i4i`/`d3`） | 存储优化型（Storage Optimized） | 极高本地 NVMe 顺序读写与百万 IOPS | NoSQL（Cassandra/MongoDB）、Hadoop/Spark 大数据、实时日志分析 |
| **`P` / `G` / `Inf`** | 加速计算型（GPU / AI） | NVIDIA GPU 或 AWS Inferentia 芯片 | 机器学习训练（`P`/`Trn`）、AI 推理（`Inf`/`G`）、3D 图形渲染 |

### 3. 四大高频功能与安全考点

* **AMI（Amazon Machine Image，镜像）**：包含操作系统、JDK、应用依赖的模板。**AMI 是 Region 级别资源**，但可以复制到其他 Region。**高弹性优化考法**：把 JDK、CloudWatch Agent 和常用依赖提前打进 **Golden AMI（黄金镜像）**，大幅缩短 Auto Scaling 弹出新实例的冷启动时间！
* **EC2 User Data（用户数据）**：实例**仅在第一次启动时**以 **`root` 权限** 自动执行的 Shell 初始化脚本（例如自动 `dnf install java-17`、从 S3 拉 jar 包并启动）。实例 Stop 再 Start 默认不会再次运行。
* **Instance Metadata Service（IMDS 实例元数据，安全必考！）**：
  * 在 EC2 内部访问特殊链路本地地址 **`http://169.254.169.254/latest/meta-data/`**，即可查到本机实例 ID、所在 AZ、内网 IP 以及绑定 IAM Role 的临时凭证（注意：User Data 在 `.../latest/user-data`）。
  * **SAA 必考安全升级：IMDSv2**！早期 IMDSv1 只要一个普通 `GET` 请求就能读出 IAM 凭证，如果 Java Web 服务存在 **SSRF（服务端请求伪造）漏洞**，黑客诱骗服务器请求 `169.254.169.254` 就能偷走整个云账号权限！**IMDSv2 强制要求先发一个带 TTL 的 `PUT` 请求换取 Session Token，再在 Header 里携带 Token 发 `GET`**，从而彻底封死绝大部分 SSRF 攻击！考题看到 **“防止 SSRF 窃取 EC2 IAM 临时凭证”**，秒选 **强制启用 IMDSv2**！
* **EC2 Hibernate（休眠）**：把当前 **内存（RAM）中的全部状态加密写入根 EBS 卷** 后关机；下次开机时直接把内存原样加载回来，**跳过耗时的操作系统启动和 JVM / 大型缓存预热**！
  * 硬性前提：根 EBS 卷**必须已加密**，且剩余空间**必须大于等于实例内存大小**；最长休眠 60 天。

---

## 二、EC2 五大计费模式与成本优化（Domain 4 必考！）

SAA-C03 有 20% 专门考察 **成本优化（Cost-Optimized Architectures）**，而 EC2 选对付费模式是最容易省下 60%～90% 账单的抓手！

| 计费模式 | 最高折扣 | 承诺期限 | 核心特点与适用场景 | SAA 考题一眼识别词 |
| :--- | :---: | :---: | :--- | :--- |
| **On-Demand（按需）** | 原价 | 无 | Linux 按秒计费（最低 60 秒），随开随关 | 短期实验、流量完全不可预测、绝不允许中断的新上线业务 |
| **Compute Savings Plans** | **最高省 66%** | 1 年 / 3 年 | 承诺每小时消费金额，**最灵活！** 自动跨 **实例家族、大小、OS、Region**，甚至无缝覆盖 **ECS Fargate 和 AWS Lambda**！ | “长期稳定基线负载 + 未来计划把 EC2 改造成容器 Fargate 或换机型/换区 + **最大灵活性**” |
| **EC2 Instance Savings Plans** | **最高省 72%** | 1 年 / 3 年 | 承诺特定 Region + 特定实例家族（如东京 `m6i`），可自由换大小（`large` 换 `2xlarge`）和 OS | “长期固定区域与实例家族 + 追求比 Compute SP 更高折扣” |
| **Reserved Instances (RI)** | **最高省 72%** | 1 年 / 3 年 | **Standard RI**（折扣最高，不可换家族但可上 Marketplace 转售）；**Convertible RI**（省 66%，可换家族）；**Zonal RI**（可预留特定 AZ 容量） | “传统长期稳定负载 + 需要跨账号共享折扣（Organizations）” |
| **Spot Instances（竞价实例）** | **最高省 90%** | 无 | 捡漏 AWS 闲置算力，便宜到极致！但 AWS 回收时会发 **2 分钟中断警告**（IMDS / EventBridge） | **容错、无状态、可随时中断重试的批处理、CI/CD 构建、大数据分析、渲染、弹性扩容峰值层**（**严禁放数据库！**） |
| **Dedicated Hosts（专用宿主机）** | 按整台物理机 | 按需/1/3年 | 你独享整台物理服务器，能看到物理 **Sockets（插槽）和 Cores（核心）** | **BYOL（自带按物理核数/插槽授权的商业软件如 Oracle / Windows Server / SQL Server）** 或强金融物理隔离合规！ |

* **补充易混概念**：
  * **Dedicated Instances（专用实例）** vs **Dedicated Hosts（专用宿主机）**：两者都不跟别人共享物理机，但 Dedicated Instances 你看不到物理机插槽/核心数，重启后可能换宿主机；**只要考题提 BYOL 软件许可证合规，必选 Dedicated Hosts！**
  * **On-Demand Capacity Reservations**：只帮你锁定某个 AZ 的“确定性开机名额”（防止大促时热门机型缺货开不出来），**本身不打折**，可与 Regional RI 或 Savings Plans 叠加享受折扣。

---

## 三、Placement Groups（放置组，高频考区分！）

默认情况下 AWS 会尽量把你的 EC2 分散放以防故障，但某些特殊架构要求对物理机架摆放有明确控制，共有 3 种策略：

| 策略类型 | 物理摆放方式 | 核心优点 | 限制与风险 | 考题秒杀关键词 |
| :--- | :--- | :--- | :--- | :--- |
| **Cluster（集群）** | **同一个 AZ、同一机架紧挨着** | 超低网络延迟、最高 10 Gbps+ 单流高速互联 | 一旦该机架断电/宕机，整组一起挂 | **HPC 高性能计算、低延迟金融高频交易、紧密耦合并行计算** |
| **Spread（分散）** | **严格分散在完全不同的底层物理硬件上** | 极致容错隔离，绝不同生共死 | **硬性限制：每个 AZ 最多只能放 7 台运行实例！**（可跨多 AZ） | **少量核心关键节点**、要求最高单机硬件隔离防同时故障 |
| **Partition（分区）** | 划分为多个逻辑分区（**每 AZ 最多 7 个分区**），每个分区独享独立机架，每个分区内可放几十上百台实例 | 支持**数百台大规模集群**的机架级容错（通过 Metadata 告知应用自己所在分区号） | 需要分布式软件自身感知拓扑分区 | **HDFS、HBase、Cassandra、Apache Kafka** 等分布式大数据/消息集群 |

---

## 四、Elastic Load Balancing (ELB) 深度选型

在 Java 架构里，单台 EC2 既扛不住高并发又存在单点故障。**ELB** 是 AWS 提供的全托管高可用负载均衡器，按网络层分为三兄弟：

| 维度 | **ALB (Application LB)** | **NLB (Network LB)** | **GWLB (Gateway LB)** |
| :--- | :--- | :--- | :--- |
| **工作层级** | **L7 应用层**（HTTP / HTTPS / gRPC / WebSocket） | **L4 传输层**（TCP / UDP / TLS） | **L3 网络层**（IP 数据包，GENEVE 协议 6081 端口） |
| **路由能力** | **极其强大**：按 URL 路径（`/api/order/*`）、Host 域名、HTTP Header、Query 参数智能转发到不同微服务组 | 只看 IP 和端口转发，不解析 HTTP 内容 | 透明串联流量至第三方虚拟网络设备集群 |
| **性能与延迟** | 满足绝大多数 Web / 微服务高并发需求 | **每秒数百万级请求（Millions RPS）、超低微秒级延迟** | 高吞吐透明流量检测与清洗 |
| **固定静态 IP** | ❌ DNS 背后 IP 动态变化（需要静态 IP 得套 Global Accelerator） | ✅ **支持每个 AZ 绑定 1 个固定静态 Elastic IP！** | — |
| **支持目标 Target** | EC2、IP、**AWS Lambda**、ECS 容器 | EC2、IP、**ALB**（可以 NLB 套 ALB 实现静态 IP + L7 路由！） | 第三方防火墙 / IDS / IPS 设备 |
| **获取客户端真实 IP** | 后端读取 HTTP 头 **`X-Forwarded-For`** | 天然保留原始源 IP（Client IP Preservation） | — |
| **典型考题场景** | **微服务 REST API、Spring Boot 集群、WebSocket、按路径拆分前后端** | **极致性能、UDP/TCP 游戏、IoT、企业客户要求提供固定 IP 加防火墙白名单** | **部署 Palo Alto / Fortinet 等第三方深度包检测、IDS/IPS 安全设备** |

### ELB 四大高频进阶考点
1. **Sticky Sessions（会话粘性）**：ALB 通过下发 Cookie 把同一用户的请求固定粘在同一台 EC2 上。但 **AWS 云原生最佳实践**：Java 微服务应把 Session 存入 **Amazon ElastiCache (Redis)** 或 DynamoDB 保持无状态（Stateless），避免粘性导致的负载不均和单机宕机掉登录！
2. **Cross-Zone Load Balancing（跨可用区负载均衡）**：让所有 AZ 里的负载均衡节点均匀把流量分发到所有 AZ 的后端 EC2（防止某 AZ 有 2 台、另一 AZ 有 8 台导致负载失衡）。
   * **考坑**：**ALB 默认开启且跨 AZ 流量免费**；**NLB 默认关闭**，且开启后会产生跨 AZ 数据传输费！
3. **SSL/TLS 证书卸载与 SNI**：将 **AWS Certificate Manager (ACM)** 免费申请的 HTTPS 证书挂在 ALB 上，由 ALB 统一完成 TLS 加解密。如果**一台 ALB 需要同时托管多个不同域名的 HTTPS 证书**（如 `shop.example.jp` 和 `admin.example.jp`），依赖 **SNI（Server Name Indication）** 技术自动识别！
4. **Deregistration Delay（旧称 Connection Draining，优雅下线）**：当缩容或发布新版本需要摘除某台 Spring Boot 实例时，ALB 停止派发新请求，但在设定的等待期内（默认 300 秒）**等待正在处理的旧请求平滑执行完毕再切断连接**，避免线上大量 `502 Bad Gateway`！

---

## 五、Auto Scaling Group (ASG) 弹性伸缩全解

ELB 负责“分流”，而 **ASG** 负责“根据流量自动生机器和杀机器”，同时一旦某台实例宕机，ASG 会自动按模板拉起一台全新实例实现 **自愈（Self-Healing）**。

### 1. 核心配置三要素
* **Launch Template（启动模板）**：定义新弹出来的 EC2 长什么样（AMI、机型、密钥、安全组、IAM Role、User Data）。**强烈推荐 Launch Template**（支持多版本迭代、支持混部 Spot 实例，取代老旧的 Launch Configuration）。
* **容量边界**：**Minimum（保底最少台数）**、**Desired（当前期望台数）**、**Maximum（封顶最多台数，防 DDoS 攻击把账单撑爆的最后护栏！）**。
* **健康检查考坑（极其高频！）**：
  * ASG 默认开启的是 **EC2 Health Check**——它只检查宿主机和底层虚拟机有没有死机。**如果 Linux 活着，但你的 Spring Boot 进程因为 OOM 崩溃了，EC2 检查依然显示 Healthy，ASG 不会替换它！**
  * **正确做法**：将 ASG 挂载到 ALB 后，**务必开启 ELB Health Check**（配置 ALB 定期 `GET /actuator/health` 返回 HTTP 200），一旦 Java 进程挂掉，ALB 立刻摘流并通知 ASG 销毁旧机、拉起新机！

### 2. 四种扩容策略选型（SAA 必考对应场景！）

| 扩容策略 | 工作机制 | 考题秒杀关键词 |
| :--- | :--- | :--- |
| **Target Tracking Scaling（目标跟踪）** | 最简单首选！只需定个目标值（如“保持集群平均 CPU 维持在 60%”或“每台机器 ALB 请求数维持在 1000”），ASG 自动算要加几台 | “保持平均 CPU / 请求数稳定在某个阈值，配置最简单” |
| **Step / Simple Scaling（步进/简单）** | 配合 CloudWatch Alarm 阶梯触发（如 CPU > 70% 加 2 台，CPU > 90% 加 5 台） | “需要按不同严重程度分阶梯精准增减实例数量” |
| **Scheduled Scaling（定时计划）** | 按已知时间表提前扩容（如日本职场每周一早 8:50 提前扩到 20 台，晚 20:00 缩回 4 台） | **“可预测的固定时间规律流量高峰（每周/每日早高峰/预定大促）”** |
| **Predictive Scaling（预测性伸缩）** | AWS 利用**机器学习分析历史流量曲线**，自动预测未来波动并提前预热启动机器 | **“存在周期性规律但时间点非完全固定、希望提前预热避免冷启动延迟”** |

* **防震荡与降本组合拳**：
  * **Scaling Cooldown（冷却期，默认 300 秒）**：刚扩/缩完机器后冷静一会，等新机器启动完成拉低指标后再评估，防止疯狂反复加减机器。
  * **Mixed Instances Policy（混合实例降本王牌）**：在一个 ASG 里设置“底仓 4 台使用 **On-Demand / Savings Plans** 保证基础 SLA，超出底仓的弹性峰值流量自动用多种机型的 **Spot Instances** 扛（搭配 `price-capacity-optimized` 策略大幅降低中断概率）”，兼顾高可用与极致省钱！

---

## 六、标准 Multi-AZ ALB + ASG 弹性架构图

```mermaid
flowchart TD
    Clients["互联网客户端"]
    subgraph VPC["VPC (ap-northeast-1)"]
        ALB["Application Load Balancer (跨 AZ 公有子网)"]
        subgraph ASG["Auto Scaling Group (Min=2, Desired=4, Max=10)"]
            subgraph AZ1["Private Subnet A (1a)"]
                EC2_1["Java App EC2 A1 (On-Demand)"]
                EC2_2["Java App EC2 A2 (Spot)"]
            end
            subgraph AZ2["Private Subnet C (1c)"]
                EC2_3["Java App EC2 C1 (On-Demand)"]
                EC2_4["Java App EC2 C2 (Spot)"]
            end
        end
        ALB -->|"HTTP 8080 + /actuator/health 检查"| EC2_1
        ALB -->|"HTTP 8080 + /actuator/health 检查"| EC2_2
        ALB -->|"HTTP 8080 + /actuator/health 检查"| EC2_3
        ALB -->|"HTTP 8080 + /actuator/health 检查"| EC2_4
    end
    Clients -->|"HTTPS 443 (ACM + SNI)"| ALB
    CW["CloudWatch 指标 (平均 CPU / ALB 请求数)"] -->|"触发 Target Tracking 策略"| ASG
    LT["Launch Template (Golden AMI + IMDSv2 + IAM Role)"] -.->|"按模板弹出新实例"| ASG
```

---

## 七、SAA-C03 实战自测题（6 题）

### 题 1：EC2 计费模式选型（灵活性与跨服务）
一家 SaaS 公司目前在东京区域长期稳定运行着 40 台 `m6i.xlarge` EC2 实例承载 Java 单体应用。技术团队计划在未来 6 个月内，逐步将该系统拆分为容器微服务迁移至 **AWS Fargate**，并可能会把部分计算节点切换为性价比更高的 Graviton（`m7g`）实例。财务团队要求在**保留最大架构演进灵活性的前提下显著降低计算成本**，应购买哪种方案？
* A. 1 年期 Standard Reserved Instances（`m6i.xlarge`）
* B. 1 年期 EC2 Instance Savings Plans（东京 `m6i` 家族）
* C. 1 年期 Compute Savings Plans
* D. 全部替换为 Spot Instances

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**
* **解析**：**Compute Savings Plans** 不仅能无缝跨 EC2 实例家族（从 `m6i` 换到 `m7g`）、跨大小和跨 Region 自动生效，还是唯一能同时自动覆盖 **ECS Fargate 和 AWS Lambda** 的折扣计划，完美契合未来的容器化演进路线！
* **排除其他项**：A 和 B 都锁定了 EC2 实例家族，既不能换到 `m7g` 也无法抵扣未来 Fargate 的费用；D Spot 实例存在随时 2 分钟被中断的风险，不适合承载长期稳定的核心业务基线。
</details>

### 题 2：BYOL 许可证合规与物理隔离
一家传统日本金融企业要将核心报表系统从本地机房迁移到 AWS，该系统依赖一款昂贵的商业数据库软件，软件厂商的既有授权协议（**BYOL**）明确规定必须**按物理服务器的 CPU 插槽（Sockets）与物理核心数（Cores）计费**，且严禁与其他租户共享底层物理硬件。架构师应选择哪种 EC2 购买选项？
* A. Dedicated Instances（专用实例）
* B. Dedicated Hosts（专用宿主机）
* C. On-Demand Capacity Reservations
* D. Cluster Placement Group

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：**Dedicated Hosts（专用宿主机）** 提供物理级别的独享宿主机，并向客户暴露底层物理 Sockets 和 Cores 信息，是满足 **BYOL（按插槽/核数授权合规）** 的唯一标准答案。
* **排除其他项**：A Dedicated Instances 虽然不共享硬件，但看不到物理插槽/核心数，也不支持绑定特定物理机以满足 BYOL 合规审计；C 仅预留容量不保证独享物理机；D 是网络延迟优化放置策略，与物理授权隔离无关。
</details>

### 题 3：ELB 选型（固定 IP + 超高并发 TCP）
一家 IoT 物联网平台需要接收全球数百万台智能硬件设备发来的自定义 **TCP/UDP 协议** 心跳数据包，要求单区域承载每秒数百万级突发请求、亚毫秒级延迟，并且电信运营商要求提供 **固定不变的静态公网 IP 地址** 用于配置 SIM 卡专线白名单。最适合的负载均衡器是？
* A. Application Load Balancer（ALB）
* B. Network Load Balancer（NLB）
* C. Gateway Load Balancer（GWLB）
* D. Classic Load Balancer（CLB）

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：**TCP/UDP 协议 + 每秒数百万请求 + 极低延迟 + 静态固定 IP（每 AZ 一个 Elastic IP）**，四项特征全部直指 **Network Load Balancer（NLB）**！
* **排除其他项**：A ALB 仅支持 L7 HTTP/HTTPS/gRPC，不支持原始 TCP/UDP 且本身不提供固定静态 IP；C GWLB 用于串联第三方网络防火墙设备；D CLB 是早已淘汰的老一代均衡器，既不支持 UDP 也无静态 IP 和百万级吞吐。
</details>

### 题 4：防止 SSRF 攻击窃取 EC2 凭证
安全团队在对部署在 EC2 上的 Java 电商应用做渗透测试时，发现一个图片抓取接口存在 SSRF（服务端请求伪造）漏洞。测试人员利用该漏洞诱使后端访问 `http://169.254.169.254/latest/meta-data/iam/security-credentials/`，成功窃取了该 EC2 实例关联的 IAM Role 临时凭证。除了修复应用代码外，架构师应该在 EC2 基础设施层采取哪项最直接有效的防御加固措施？
* A. 在安全组中禁止所有指向 `169.254.169.254` 的出站流量
* B. 强制要求所有 EC2 实例仅使用 **IMDSv2（Instance Metadata Service Version 2）**，并禁用 IMDSv1
* C. 移除 EC2 的 IAM Role，改为将长期 IAM Access Key 写入 `/etc/environment`
* D. 将 EC2 从公有子网迁移至私有子网

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：**IMDSv2** 强制采用基于会话的验证机制（先 `PUT` 请求获取带 TTL 的 Token，再在 Header 中带 Token 发 `GET`），能有效阻止绝大多数只支持普通 GET 跳转的 SSRF 漏洞窃取元数据凭证！
* **排除其他项**：A 链路本地元数据流量不经过安全组规则过滤；C 把临时凭证退化成长期明文 AK/SK 极其危险；D 私有子网中的 EC2 只要存在应用层 SSRF 漏洞，本机照样能访问 `169.254.169.254`。
</details>

### 题 5：ASG 健康检查失效排错
某网站使用 ALB + Auto Scaling Group 部署了 4 台运行 Spring Boot 的 EC2 实例。某天深夜，其中一台 EC2 上的 JVM 因为内存溢出（OutOfMemoryError）彻底退出了，但操作系统本身依然正常。运维第二天发现 ALB 已经不再往这台机器转发流量，但 **Auto Scaling Group 却一整夜都没有销毁并替换这台坏掉的实例**。最可能的原因及修复方法是什么？
* A. ASG 的冷却期（Cooldown）设置过长，应将冷却期改为 0 秒
* B. ASG 仅启用了默认的 **EC2 Health Check**，应将其健康检查类型启用为 **ELB Health Check**
* C. Launch Template 中忘记配置 User Data，应重写 User Data
* D. ALB 未开启 Sticky Sessions（会话粘性），导致无法识别实例故障

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：ASG 默认的 **EC2 Health Check** 只检查底层硬件与虚拟机状态，无法感知上层 Tomcat/Java 进程是否存活。开启 **ELB Health Check** 后，只要 ALB 探测到 Spring Boot 健康接口失败，就会把状态同步给 ASG，触发自动销毁与重建！
* **排除其他项**：A 冷却期只影响伸缩策略频率，不影响健康检查替换；C User Data 是首次开机初始化用，不负责运行期应用崩溃检测；D Sticky Sessions 与故障替换毫无关系。
</details>

### 题 6：Placement Group 分布式集群选型
一家广告科技公司准备在 AWS 东京区域的 EC2 上自建一个由 **60 台节点** 组成的 **Apache Kafka** 高吞吐实时日志集群。架构要求尽量降低单个底层物理机架故障对整个集群的冲击，同时让 Kafka 能够感知节点的硬件分组来分布副本（Replicas）。应采用哪种放置组？
* A. Cluster Placement Group
* B. Spread Placement Group
* C. Partition Placement Group
* D. 不使用任何放置组，并全部放入单个可用区的默认子网

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**
* **解析**：**60 台节点（远超 Spread 每 AZ 7 台限制）+ 大数据/消息中间件 Kafka + 硬件机架分区隔离 + 应用感知拓扑**，这是 **Partition Placement Group（分区放置组）** 的满分标准场景！
* **排除其他项**：A Cluster 把机器全挤在同机架，单机架挂了整个 Kafka 全挂；B Spread 每个 AZ 硬性上限仅 7 台运行实例，放不下 60 台；D 默认放置无法保证底层严格隔离且不能暴露 Partition 号给 Kafka 做机架感知副本分配。
</details>

---

[⬅️ 上一章：02. VPC 虚拟私有云](02-vpc-networking.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：04. S3 与存储全家桶](04-s3-and-storage.md)
