[⬅️ 上一章：01. 全球基础设施与 IAM](01-iam-and-global-infrastructure.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：03. EC2、ELB 与 ASG](03-ec2-elb-asg.md) | [🔬 配套实验 2：VPC 与 EC2 部署](../labs/lab02-vpc-and-ec2-web.md)

# 第 2 章：VPC 虚拟私有云与网络架构全解

> [!IMPORTANT]
> **为什么说“得 VPC 者得半壁江山”？**
> 在 AWS 架构师考试和日本 IT 现场（尤其是 SIer 与 SaaS 后端研发）中，**VPC（Virtual Private Cloud）** 是所有 EC2、RDS、ElastiCache、ECS/EKS 的运行底座。安全组与 NACL 的区别、NAT Gateway 的高可用部署、VPC Endpoint 省钱安全架构、以及 Direct Connect 与 VPN 的选型，几乎是每场 SAA-C03 考试的**绝对必考题**。

---

## 一、VPC 核心组件与 CIDR 规划

你可以把 **VPC** 想象成你在 AWS 云上圈出来的一块**完全逻辑隔离的企业专属虚拟局域网**，自己说了算怎么划网段、怎么配路由、怎么设防火墙。

### 1. 层级归属（别搞混边界！）
* **VPC 属于 Region 级别**：一个 VPC 可以横跨该 Region 内的**所有可用区（AZ）**，但不能跨越不同 Region。
* **Subnet（子网 / サブネット）属于 AZ 级别**：**一个子网严格绑定在单个 AZ 内**，绝对不能跨 AZ！因此要做双 AZ 高可用（冗長化），至少要在 AZ-a 和 AZ-c 各建一个子网。
* **CIDR 大小限制**：一个 VPC 的 IPv4 CIDR 块最小为 **`/28`（16 个 IP）**，最大为 **`/16`（65,536 个 IP）**。如果后期 IP 不够用，支持给 VPC 追加 Secondary CIDR（最多共 5 个），且网段不能与其他需要互联的 VPC 或本地机房重叠。
* **复习必考坑**：每个 Subnet 中 AWS 固定保留 **5 个 IP**（`.0` 网络地址、`.1` VPC 路由器、`.2` DNS、`.3` 保留、`.255` 广播地址）。所以一个 `10.0.1.0/24` 子网实际可用 `256 - 5 = 251` 个 IP。

### 2. Public Subnet vs Private Subnet 的本质判别标准

很多新手以为把子网起名叫 `public-subnet-1a` 它就是公有子网——**错！**

> [!TIP]
> **SAA 考试唯一判别铁律**
> 一个子网是 **Public Subnet（公有子网）** 还是 **Private Subnet（私有子网）**，完全取决于它所关联的 **Route Table（路由表）**：
> * **公有子网**：路由表中有一条指向 **Internet Gateway（`igw-xxx`）** 的默认路由 **`0.0.0.0/0 -> igw-xxx`**（且该子网内需要直接被公网访问的实例还必须分配公网 IPv4 / Elastic IP）。
> * **私有子网**：路由表中**没有**指向 `igw-xxx` 的路由！它只有本 VPC 内网互通的 `local` 路由（不可删除），或者一条指向 **NAT Gateway（`nat-xxx`）** 的单向出网路由。

* **Java 生产分层铁律**：
  * **Public Subnet**：只放面向公网的入口组件（如 **ALB 负载均衡器**、**NAT Gateway**、临时跳板机 Bastion Host）。
  * **Private Subnet（App 层）**：放运行 Spring Boot / Tomcat 的 EC2 或 ECS 容器。
  * **Private Subnet（DB 层）**：放 RDS 数据库、ElastiCache Redis，**彻底与公网绝缘**！

---

## 二、出入网网关家族（IGW vs NAT GW vs Egress-Only IGW）

私有子网里的 Spring Boot 服务器没有公网 IP，但它们经常需要**主动访问外部互联网**（比如安装 Linux 安全补丁、拉取 Docker Hub 镜像、调用 Stripe/PayPay 外部支付 API）。该怎么做到“**只准出去，不准外面主动连进来**”？这就是 NAT Gateway 的使命。

| 网关类型 | 部署位置 | 流量方向 | 高可用与计费 | SAA 核心考点 |
| :--- | :--- | :--- | :--- | :--- |
| **Internet Gateway (IGW)** | 绑定到整个 VPC（1 个 VPC 最多 1 个） | 公有子网与公网 **双向通信** | AWS 自动水平扩展高可用；**免费** | 公有子网的标配出口；负责公私网 1:1 地址转换 |
| **NAT Gateway** | **必须部署在 Public Subnet 中** + 绑定 **Elastic IP** | 私有子网 **主动出网**，阻断公网主动连入 | **单 AZ 资源！** 跨 AZ 高可用需在每个 AZ 各建 1 个；**按小时 + 流量 GB 收费（账单刺客！）** | 私有子网路由表写 `0.0.0.0/0 -> nat-xxx`；单台最高自动扩至 100 Gbps，免运维 |
| **NAT Instance**（老旧） | Public Subnet 的普通 EC2 | 私有子网单向出网 | 需手动维护故障转移、必须关闭 **Source/Destination Check** | 已被 NAT GW 取代；仅在考题极端强调“零成本/最低预算测试环境”时考虑 |
| **Egress-Only Internet Gateway** | 绑定到 VPC | **专供 IPv6** 私有子网单向出网 | AWS 托管高可用；**免费** | IPv6 地址天生全局唯一，不能做 NAT！考题看到 **IPv6 私有子网只出不进**，秒选它！ |

> [!WARNING]
> **NAT Gateway 跨 AZ 高可用（Resilience）高频考题**
> 如果你在 AZ-a 和 AZ-c 各有一个私有子网，却**只在 AZ-a 建了一个 NAT Gateway** 让两个私有子网共用，会产生两大严重隐患：
> 1. **单点故障**：一旦 AZ-a 故障，AZ-c 里健康的应用也全部断网！
> 2. **跨 AZ 流量费**：AZ-c 的出网流量跨越可用区去借道 AZ-a 的 NAT GW，会额外产生昂贵的跨 AZ 数据传输费！
> **正确架构**：在 AZ-a 和 AZ-c 的公有子网中**各部署 1 个 NAT Gateway**，并让各自 AZ 的私有子网路由表分别指向**本 AZ 的 NAT Gateway**！

---

## 三、Security Group vs NACL 终极对比表（SAA TOP 1 必考！）

AWS VPC 里有两道虚拟防火墙：**Security Group（安全组 / セキュリティグループ）** 和 **Network ACL（NACL / ネットワーク ACL）**。这两者的区别几乎是 SAA 必考送分题——也是最容易在细节上丢分的题！

| 对比维度 | Security Group（安全组，SG） | Network ACL（网络 ACL，NACL） |
| :--- | :--- | :--- |
| **作用层级** | **实例 / 网卡级（ENI 级别）**，需显式绑定到 EC2/ALB/RDS | **子网级（Subnet 级别）**，自动保护子网内所有实例（1 个子网只关联 1 个 NACL） |
| **状态性（核心！）** | **有状态（Stateful）**：只要入站放行了请求，**响应回包自动放行**，无需配出站规则！ | **无状态（Stateless）**：入站和出站**必须成对显式放行**！响应流量必须放行 **临时端口（Ephemeral Ports `1024–65535`）**！ |
| **规则类型** | **仅支持 Allow（允许）规则**，默认隐式拒绝一切（**无法写 Deny 封禁某个 IP！**） | **同时支持 Allow 和 Deny 规则**！考题要求**拉黑/封禁特定恶意 IP 地址**时，选 NACL（或 WAF）！ |
| **规则评估顺序** | **合并评估所有规则**（无编号先后顺序） | **按 Rule Number 从小到大顺序匹配**，命中第一条即刻停止！默认末尾有一条 `* Deny All` |
| **规则源/目标支持** | 支持 CIDR、前缀列表、以及 **直接引用另一个 Security Group ID**！ | **仅支持 IP CIDR 网段**，不能引用安全组 |
| **默认行为** | 新建 SG 默认：入站全拒绝，出站全放行（`0.0.0.0/0`） | VPC 默认 NACL：入站/出站均默认全放行；**自建新 NACL 默认入站/出站全部拒绝！** |

### Java 后端经典三层“安全组链式引用”最佳实践

在传统机房里，配置 Nginx -> Spring Boot -> MySQL 的防火墙得记死一堆静态 IP；一旦弹性伸缩新加一台 Java 机器换了 IP，防火墙规则就得重改。
而在 AWS 上，利用 **Security Group 互相引用**，我们可以写出极其优雅、永不过时的零硬编码 IP 安全链路：

1. **`ALB-SG`（挂在公有子网 ALB 上）**：入站放行 `TCP 443`，来源 `0.0.0.0/0`。
2. **`App-SG`（挂在私有子网 Spring Boot EC2 上）**：入站**仅放行 `TCP 8080`**，来源填写 **`ALB-SG` 的 ID**（而不是 IP 段！无论 ALB 后面怎么换 IP，都能自动放通，且公网或同网段其他无关机器完全连不上 8080！）。
3. **`RDS-SG`（挂在私有子网 MySQL 上）**：入站**仅放行 `TCP 3306`**，来源填写 **`App-SG` 的 ID**（无论 ASG 扩容出 2 台还是 50 台 Java 服务器，只要贴着 `App-SG`，全部秒连 MySQL！）。

> [!CAUTION]
> **NACL 临时端口（Ephemeral Ports）经典排错考题**
> 某次修改自定义 NACL 后，客户端能把 HTTP 请求发给 Web 服务器，服务器也收到了，但客户端永远收不到响应直到超时！原因就是 NACL 是 **无状态（Stateless）** 的：虽然入站放行了 `TCP 80/443`，但客户端发起请求时用的是随机高位端口（`1024–65535`），如果 NACL **出站（Outbound）规则忘记放行 `TCP 1024–65535`**，回包就会在离开子网时被直接拦截！

---

## 四、VPC 互联与私有链路（省钱 + 安全核心考点）

当企业拥有多个 VPC，或者私有子网里的 EC2 需要大量读写 S3 / DynamoDB / SQS 时，如何既**不走公网保证安全**，又**不经过昂贵的 NAT Gateway 节省巨额流量费**？

### 1. VPC Peering（对等连接）vs AWS Transit Gateway（中转网关）

| 特性 | VPC Peering（VPC 对等连接） | AWS Transit Gateway（TGW） |
| :--- | :--- | :--- |
| **网络拓扑** | 点对点直连（1 对 1） | **星型中心辐射（Hub-and-Spoke）** 云路由器 |
| **传递路由（关键考坑！）** | **绝对不可传递（Non-Transitive）！** A 连 B，B 连 C，A 与 C **不通**，必须再建一条 A-C 直连 | **天然支持传递路由！** 所有 VPC、VPN 和 Direct Connect 统一接入 TGW 即可互通 |
| **适用规模** | 2～5 个少量 VPC 互联（成本极低，仅收跨 AZ/跨区流量费） | **数十至数千个 VPC + 混合云本地机房** 集中互联管理（按连接数 + 流量收费） |
| **CIDR 限制** | 两端 VPC 的 CIDR **严禁重叠** | 互联的 VPC 之间同样不能 CIDR 重叠 |

### 2. VPC Endpoints（超级高频考点：省 NAT 费 + 流量绝不出 AWS 骨干网！）

想象一个高频真题场景：私有子网里的 Java 批处理服务每天向 S3 上传 50 TB 日志。如果走 NAT Gateway，不仅流量绕道公网入口，光 NAT Gateway 的数据处理费（约 0.062 美元/GB）一个月就要白白花掉数千美元！
**终极解法**：使用 **VPC Endpoint**，让流量**完全停留在 AWS 内部私有骨干网**，彻底绕过 IGW 和 NAT Gateway！

两种 VPC Endpoint 的区别必须倒背如流：

| 对比项 | Gateway Endpoint（网关终端节点） | Interface Endpoint（接口终端节点 / AWS PrivateLink） |
| :--- | :--- | :--- |
| **支持的服务** | **仅支持两个服务：Amazon S3 和 Amazon DynamoDB！** | 几乎支持**所有其他 AWS 服务**（SQS、SNS、KMS、Secrets Manager、SSM、CloudWatch、ECR、以及 S3 跨本地机房访问）与企业自定义 SaaS |
| **底层实现机制** | 在私有子网的 **Route Table（路由表）** 中自动添加一条指向该终端节点的前缀列表路由 | 在私有子网中创建一块带私有 IP 的 **弹性网卡（ENI）**，并绑定 **Security Group** + 私有 DNS 解析 |
| **费用（考题省钱关键！）** | **完全免费！**（0 小时费、0 流量费） | **收费**（按每 AZ 每小时费 + 每 GB 数据处理费） |
| **能不能给本地机房通过 VPN/DX 访问？** | **不能**（仅限本 VPC 内路由访问） | **可以！**（因为有私有 IP，本地机房走 VPN/DX 也能私网访问 S3 等服务） |

> [!TIP]
> **SAA 考题秒杀口诀**
> * 看到 **“私有子网访问 S3 或 DynamoDB + 不走公网 + 最低成本 / 降低 NAT Gateway 账单”** -> 闭眼选 **Gateway VPC Endpoint**！
> * 看到 **“私有子网访问 SQS / Secrets Manager / KMS / SSM 等服务且绝不经过公网”**，或 **“跨账号/跨重叠 CIDR 的 VPC 安全暴露自家微服务给客户使用”** -> 秒选 **Interface VPC Endpoint / AWS PrivateLink**！

---

## 五、混合云连接与网络排错

大型日企往往不是“一夜全上云”，而是本地东京自建机房（On-Premises）与 AWS 云上 VPC 长期共存（混合云 Hybrid Cloud）。

### 1. Site-to-Site VPN vs AWS Direct Connect (DX 专线)

| 对比维度 | AWS Site-to-Site VPN | AWS Direct Connect（DX 物理专线） |
| :--- | :--- | :--- |
| **物理通道** | 走普通**公共互联网**（需配云端 VGW/TGW + 本地 CGW） | 电信运营商拉通**独立物理光纤专线**直连 AWS |
| **传输加密（超级考坑！）** | **默认 IPsec 自动加密** | **底层物理专线本身不加密！** 如题目要求“大带宽低延迟 + 传输加密”，必须选 **VPN over Direct Connect**（或在 10G/100G 独享连接上启用 **MACsec** 二层加密）！ |
| **搭建耗时（必考坑！）** | **几分钟即可开通** | **需要数周甚至数月**（拉光纤与机房对接） |
| **带宽与延迟** | 延迟受公网抖动影响，单隧道上限 1.25 Gbps（可用 TGW + ECMP 聚合提速） | 带宽极大（1 Gbps / 10 Gbps / 100 Gbps）、**延迟极低且极其稳定** |
| **高可用低成本备份考法** | 常见组合：**Direct Connect 做主链路 + Site-to-Site VPN 做低成本故障切换备份**！（如果要求极高 SLA 金融级容灾，则用双不同物理位置的双 DX 专线） |

* **AWS Client VPN**：面向**个人终端员工**（如居家办公的程序员电脑用 OpenVPN 客户端安全连入公司私有 VPC），注意不要与机房到机房的 Site-to-Site VPN 混淆！

### 2. 网络排错神器：VPC Flow Logs
当出现“Java 应用连不上 RDS 超时”或“安全审计需要追踪被拒访问 IP”时，开启 **VPC Flow Logs**。
* 可开启在 **VPC 级、Subnet 级或单个 ENI 网卡级**。
* 捕获网络接口的 IP 流量元数据（源 IP、目标 IP、端口、协议、动作 **`ACCEPT` 或 `REJECT`**），并投递到 **CloudWatch Logs、Amazon S3 或 Kinesis Data Firehose**。
* **考坑注意**：Flow Logs 只记录元数据，**不抓取数据包内容（Payload）**；并且默认不记录发往 Amazon DNS（`169.254.169.253`）、DHCP 以及 EC2 实例元数据（`169.254.169.254`）的内部系统流量。

---

## 六、标准双 AZ 三层生产 VPC 架构图

下面这张图就是 AWS 架构师画得最多、也是日本企业线上 Java 微服务最标准的 **双 AZ 高可用三层 VPC 架构**：

```mermaid
flowchart TD
    User["公网用户"] -->|"HTTPS 443"| IGW["Internet Gateway (IGW)"]
    subgraph VPC["Production VPC (10.0.0.0/16 - ap-northeast-1)"]
        ALB["Application Load Balancer (跨 AZ 公有子网)"]
        subgraph AZ1["可用区 ap-northeast-1a"]
            Pub1["Public Subnet A (10.0.1.0/24)"]
            NAT1["NAT Gateway A (绑定 EIP)"]
            App1["Private App Subnet A (10.0.11.0/24): Spring Boot EC2"]
            DB1["Private DB Subnet A (10.0.21.0/24): RDS Primary"]
        end
        subgraph AZ2["可用区 ap-northeast-1c"]
            Pub2["Public Subnet C (10.0.2.0/24)"]
            NAT2["NAT Gateway C (绑定 EIP)"]
            App2["Private App Subnet C (10.0.12.0/24): Spring Boot EC2"]
            DB2["Private DB Subnet C (10.0.22.0/24): RDS Standby"]
        end
        ALB -->|"HTTP 8080 (ALB-SG 至 App-SG)"| App1
        ALB -->|"HTTP 8080 (ALB-SG 至 App-SG)"| App2
        App1 -->|"TCP 3306 (App-SG 至 RDS-SG)"| DB1
        App2 -->|"TCP 3306 (App-SG 至 RDS-SG)"| DB1
        DB1 -.->|"同步复制 Multi-AZ"| DB2
        App1 -->|"0.0.0.0/0 出网"| NAT1
        NAT1 --> Pub1
        App2 -->|"0.0.0.0/0 出网"| NAT2
        NAT2 --> Pub2
        GW_EP["S3 Gateway Endpoint (免费私网路由)"]
        App1 -->|"免 NAT 费用私网直连"| GW_EP
        App2 -->|"免 NAT 费用私网直连"| GW_EP
    end
    IGW --> ALB
    Pub1 --> IGW
    Pub2 --> IGW
    GW_EP --> S3["Amazon S3 存储桶"]
```

---

## 七、SAA-C03 实战自测题（6 题）

### 题 1：私有子网高可用出网架构
某日本电商系统将 Spring Boot 订单微服务部署在东京区域两个可用区（`ap-northeast-1a` 和 `ap-northeast-1c`）的私有子网中。微服务需要定期调用外部第三方物流商的公网 HTTPS API，但绝对禁止公网直接访问微服务。架构师需要确保即使单个可用区彻底宕机，另一个可用区的微服务仍能正常访问外部 API 且无跨 AZ 流量浪费。最合适的方案是？
* A. 在 `ap-northeast-1a` 的公有子网中部署 1 个 NAT Gateway，让两个私有子网的路由表都指向它
* B. 在两个可用区的公有子网中各部署 1 个 NAT Gateway，并让每个私有子网的路由表指向各自所在可用区的 NAT Gateway
* C. 在两个私有子网中各部署 1 个 NAT Gateway，并将其路由表指向 Internet Gateway
* D. 为所有私有子网中的 EC2 实例分配 Elastic IP，并在路由表中配置 `0.0.0.0/0 -> igw-xxx`

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：NAT Gateway 是单 AZ 资源且必须位于公有子网。在每个 AZ 的公有子网各建一个 NAT GW，并让同 AZ 私有子网指向本 AZ 的 NAT GW，既彻底消除了单 AZ 故障风险，又避免了跨 AZ 流量计费。
* **排除其他项**：A 存在 AZ-a 单点故障且产生跨 AZ 流量费；C 错误，NAT Gateway 不能放私有子网；D 会直接把私有子网变成暴露在公网的公有子网，违背安全要求。
</details>

### 题 2：Security Group vs NACL 封禁恶意 IP
运维团队通过日志发现，来自特定公网 IP `203.0.113.55` 的自动化爬虫正在恶意暴力扫描部署在公有子网里的 Web 服务器（前端未部署 WAF）。架构师需要立刻在 VPC 网络层精准拦截该单个 IP 的流量，同时不影响其他所有正常用户访问。应如何操作？
* A. 在 Web 服务器绑定的 Security Group 中添加一条针对 `203.0.113.55/32` 的 Deny 入站规则
* B. 在该公有子网关联的 Network ACL（NACL）中，添加一条优先级较高（规则号较小，如 Rule #50）的针对 `203.0.113.55/32` 的入站 Deny 规则
* C. 修改该公有子网的路由表，添加一条指向 `203.0.113.55/32` 的黑洞规则
* D. 在该公有子网的 NACL 中，添加一条规则号为 `32766`（大于默认 Allow All 的 `100`）的入站 Deny 规则

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：Security Group **不支持 Deny 规则**，封禁特定恶意 IP 必须使用支持显式 Deny 的 **NACL**（或在 L7 使用 AWS WAF）。并且因为 NACL **按规则号从小到大顺序匹配**，该 Deny 规则的编号必须小于默认放行规则（默认通常是 100），才能先被命中拦截！
* **排除其他项**：A 错误，SG 根本没有 Deny 选项；C 路由表不用于入站源 IP 过滤；D 规则号太大，数据包先命中了 Rule #100 Allow All 就直接放行了，Rule #32766 永远不会执行！
</details>

### 题 3：大幅削减 NAT Gateway 流量费（VPC Endpoint）
一家数据分析公司在私有子网中运行着 50 台 Java Spark 计算节点，每天需要从 Amazon S3 读取并写回超过 100 TB 的交易数据。财务团队发现上个月的 **NAT Gateway 数据处理账单高达数千美元**，同时安全部门要求数据全程不得经过公共互联网。以下哪项方案能以**最低成本**彻底解决该问题？
* A. 为 Amazon S3 创建一个 **Gateway VPC Endpoint**，并将其添加到私有子网的路由表中
* B. 为 Amazon S3 创建一个 Interface VPC Endpoint，并将其 ENI 部署到私有子网
* C. 将 50 台计算节点全部迁移到公有子网中直接通过 Internet Gateway 访问 S3
* D. 删掉 NAT Gateway，改在公有子网自建两台大型 NAT Instance

<details>
<summary>点击查看答案与解析</summary>

**正确答案：A**
* **解析**：**Amazon S3 和 DynamoDB 专属的 Gateway VPC Endpoint 完全免费**（既无小时费也无流量处理费），且流量全程走 AWS 内部私有网络，不经过 NAT Gateway 也不走公网，是该场景绝对的“安全 + 省钱双满分”方案！
* **排除其他项**：B 虽然能走私网，但 Interface Endpoint 要按小时和每 GB 流量收费，100 TB/天依然会产生不菲费用；C 把计算节点暴露到公网违背安全要求；D 仍然走公网出入口且增加运维负担。
</details>

### 题 4：VPC Peering 传递性陷阱
某公司拥有三个 CIDR 互不重叠的 VPC：`VPC-Shared`（监控与共享服务）、`VPC-Prod`（生产环境）和 `VPC-Dev`（开发环境）。目前已经建立了两条 VPC Peering：`VPC-Prod <-> VPC-Shared` 以及 `VPC-Shared <-> VPC-Dev`，且三边路由表均已配置完毕。现在测试工程师在 `VPC-Dev` 中尝试 ping `VPC-Prod` 的某台内网服务器，却始终不通。原因是？
* A. VPC Peering 不支持 ICMP（ping）协议
* B. VPC Peering 具有**不可传递性（Non-Transitive）**，`VPC-Dev` 无法经由 `VPC-Shared` 路由到 `VPC-Prod`
* C. 需要为三个 VPC 各自附加一个 Internet Gateway 才能互通
* D. 必须开启 VPC Flow Logs 后对等连接路由才会生效

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：VPC Peering 严格**不支持传递对等（Transitive Peering）**。要让 `VPC-Dev` 和 `VPC-Prod` 互通，要么单独再建一条 `VPC-Dev <-> VPC-Prod` 对等连接，要么在 VPC 数量众多时升级引入 **AWS Transit Gateway** 做中心化传递路由。
* **排除其他项**：A 错误，放行安全组 ICMP 即可 ping 通；C 错误，对等连接走纯内网无需 IGW；D Flow Logs 仅用于日志记录，不影响转发。
</details>

### 题 5：Direct Connect 加密与快速上线需求
一家大型东京证券公司希望将其本地数据中心与 AWS 东京区域的 VPC 打通，要求：（1）最终提供稳定 10 Gbps 低延迟私有专线连接；（2）**由于金融监管要求，线上所有传输数据在网络链路层必须端到端加密**；（3）项目下周就要先上线试点业务，等不及专线拉通。架构师应如何组合设计？
* A. 申请一条 10 Gbps AWS Direct Connect 专线即可，因为 Direct Connect 物理专线默认提供端到端 AES-256 加密且当天即可开通
* B. 先立即搭建 **AWS Site-to-Site VPN** 满足下周试点上线；同时申请 **AWS Direct Connect**，待物理专线拉通后，在 Direct Connect 专线之上叠加 **IPsec VPN（VPN over Direct Connect）** 实现加密传输（并将公网 VPN 保留为备份）
* C. 直接使用 AWS Client VPN 连接本地机房核心路由器与 AWS VPC
* D. 为本地数据中心和 VPC 之间创建一个 VPC Peering 连接

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：一道题精准命中 Direct Connect 的两大核心考点：① 物理专线建设周期长（数周～数月），**应急上线和低成本灾备靠 Site-to-Site VPN**；② Direct Connect 本身**默认不加密**，要求端到端加密需采用 **VPN over Direct Connect**（或在特定独享端口用 MACsec）。
* **排除其他项**：A 错误，DX 既不是默认加密也无法当天开通；C Client VPN 供单台个人电脑连入，非数据中心级互联；D VPC Peering 仅用于两个 AWS VPC 之间，不能直接连本地机房。
</details>

### 题 6：IPv6 私有子网单向出网
一家移动游戏公司将所有后端微服务部署在启用了纯 IPv6（或双栈 IPv6）的私有子网中。微服务需要通过 IPv6 主动访问公网的外部推送平台，但严禁外部互联网通过 IPv6 主动发起连接进入私有子网。应使用哪项 AWS 网络组件？
* A. NAT Gateway
* B. Internet Gateway
* C. Egress-Only Internet Gateway
* D. AWS PrivateLink

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**
* **解析**：IPv6 地址都是全局唯一的公网可路由地址，AWS NAT Gateway **仅支持 IPv4**，不能用于 IPv6。为了实现“**IPv6 私有子网只允许主动出网、拒绝公网主动入站**”，必须创建 **Egress-Only Internet Gateway** 并在私有子网路由表中添加 `::/0 -> eigw-xxx`。
* **排除其他项**：A NAT Gateway 不支持 IPv6；B IGW 允许双向公网连接，不能阻止外网主动连入；D PrivateLink 用于访问 AWS 内部服务或特定端点服务，非通用公网出网网关。
</details>

---

[⬅️ 上一章：01. 全球基础设施与 IAM](01-iam-and-global-infrastructure.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：03. EC2、ELB 与 ASG](03-ec2-elb-asg.md) | [🔬 配套实验 2：VPC 与 EC2 部署](../labs/lab02-vpc-and-ec2-web.md)
