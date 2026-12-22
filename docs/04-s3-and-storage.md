[⬅️ 上一章：03. EC2、ELB 与 ASG](03-ec2-elb-asg.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：05. 数据库与缓存](05-databases-and-caching.md) | [🔬 配套实验 3：S3 与 CloudFront 静态站](../labs/lab03-s3-cloudfront-static-site.md)

# 第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx

> [!IMPORTANT]
> **SAA-C03 存储选型核心心法**
> 云存储题是 SAA-C03 中最“稳拿分”的题型！只要你彻底分清 **对象存储（S3）**、**块存储（EBS / Instance Store）** 和 **共享文件存储（EFS / FSx）** 的物理本质，并背熟 **S3 七大存储类别的最小计费天数与取回时间**，至少能稳稳拿下 8～12 道高分题！

---

## 一、Amazon S3（Simple Storage Service）核心概念

**Java 工程师秒懂类比**：Amazon S3 就是阿里云 OSS、MinIO 的鼻祖——它是全球规模最大的 **对象存储（Object Storage / オブジェクトストレージ）**。本质上是一个无限容量的 **扁平 Key-Value 文件仓库**（你在控制台看到的“文件夹”其实只是 Key 名字里的 `/` 前缀，并非真正的 POSIX 操作系统目录；**不能把 S3 当成磁盘去安装 Linux 或跑 MySQL 数据库！**）。

### 1. S3 必记硬指标
* **Bucket 命名全球唯一**：虽然你在东京区域创建 Bucket（数据物理只存在东京区域），但整个 AWS 全球所有账号共享一套 Bucket 命名空间，不能和别人重名。
* **无限总容量 & 单对象上限 5 TB**：单个文件最大支持 **5 TB**；但单次直接 `PUT` 上传最大只能 **5 GB**，超过必须分段上传。
* **11 个 9 持久性（99.999999999%）**：数据默认自动冗余存储在同一 Region 内的 **至少 3 个 AZ**（One Zone-IA 除外），几乎不可能丢数据。
* **强读写一致性（Strong Read-After-Write Consistency）**：新上传、覆盖或删除任何对象后，立刻发 `GET` 或 `LIST` 请求，**100% 立即读到最新结果**，无需担心“读到旧缓存”！

### 2. S3 性能优化四板斧（Domain 3 必考）
1. **Prefix 高并发吞吐**：S3 按前缀（Prefix）自动水平扩展——**每个前缀支持每秒 3,500 次 `PUT/COPY/POST/DELETE` 写入 和 5,500 次 `GET/HEAD` 读取**！且前缀数量没有上限，只需把海量文件分散到不同前缀（例如按用户 ID 哈希前缀）即可轻松实现每秒数十万 QPS。
2. **Multipart Upload（分段上传）**：文件 **大于 100 MB 强烈推荐**，**大于 5 GB 强制必须使用**！把大文件切块并行上传，显著提速且支持断点续传（注意：配生命周期规则定期清理未完成的残片，防止默默扣存储费！）。
3. **S3 Transfer Acceleration（传输加速）**：用户上传文件不是跨越半个地球直连东京 S3，而是就近接入离用户最近的 **AWS Edge Location（边缘站点）**，再走 AWS 内部私有高速骨干网送达目标 S3 Bucket！考题看到 **“全球分散的海外分支/摄影师向单一 Region S3 上传 GB 级大文件很慢”**，秒选它！
4. **S3 Byte-Range Fetches（字节范围分段下载）**：并行拉取大文件的不同字节区间加快下载，或只读取大文件头部元数据节省带宽。

### 3. Java 后端开发最常用的两大 S3 能力
* **Presigned URL（预签名 URL / 署名付き URL，高频必考！）**：
  * **传统痛点**：前端上传 500 MB 视频先传给你的 Spring Boot EC2，EC2 再转传 S3，不仅占满后端内存和带宽，还得付双倍流量费！
  * **云原生标准解**：前端向 Spring Boot 申请上传 -> Java 代码在本地用 AWS SDK 调用 S3 签名算法（毫秒级、零网络开销）生成一个**带过期时间（如 5 分钟有效）的临时 HTTPS 签名链接** -> 前端拿到 Presigned URL **直接将文件传给私有 S3 Bucket**！整个过程 S3 依然保持私有不公开，且彻底卸载了应用服务器带宽压力！
  * **考坑**：Presigned URL 继承的是**签发该链接的 IAM Role/User 的权限**，如果该 Role 后来被撤权或临时凭证过期，链接也会提前失效！
* **S3 Event Notifications（事件通知）**：当桶里发生 `ObjectCreated`（上传完成）或 `ObjectRemoved` 时，自动异步触发 **AWS Lambda、SQS、SNS 或 Amazon EventBridge**（例如：用户上传原图到 S3 -> 自动触发 Lambda 压缩生成缩略图写回另一个桶）。

---

## 二、S3 存储类别与生命周期（SAA-C03 必背超级大表！）

考试几乎必考 2～4 道“根据访问频率、取回延迟、最小保存天数选出**最省钱**的 S3 存储类别”计算题。请务必把这张表刻进脑海：

| 存储类别 | 跨 AZ 冗余 | **最小计费天数** | 取回速度 | 取回费 | 核心适用场景与考题秒杀词 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **S3 Standard** | ≥3 AZ | 无 | 毫秒级 | 无 | 活跃热数据、静态网站、高频读写（99.99% 可用性） |
| **S3 Intelligent-Tiering** | ≥3 AZ | 无 | 毫秒级（归档层可选） | **无取回费！** | **访问模式未知、不可预测或频繁波动！** 收极少量月度监控费，自动帮你降层省钱，考题看到 **“unpredictable / changing access patterns”** 闭眼秒选！ |
| **S3 Standard-IA** | ≥3 AZ | **30 天** | 毫秒级 | 按 GB 收费 | 不常访问（如每月 1 次），但一旦查就要**立刻毫秒级响应**的关键备份数据 |
| **S3 One Zone-IA** | **仅 1 个 AZ！** | **30 天** | 毫秒级 | 按 GB 收费 | 比 Standard-IA **便宜 20%**，但单 AZ 灾难会丢数据（可用性 99.5%）；仅适合**可随时重新生成的次要数据（缩略图、二级灾备副本）**！ |
| **S3 Glacier Instant Retrieval** | ≥3 AZ | **90 天** | **毫秒级** | 按 GB 收费 | 极少访问（如**每季度 1 次**）的医疗影像、新闻素材，但要求**毫秒级即时展示**！ |
| **S3 Glacier Flexible Retrieval** | ≥3 AZ | **90 天** | **加急 1–5 分钟**<br>**标准 3–5 小时**<br>**批量 5–12 小时（免费）** | 按请求+GB | 年度审计、离线归档，可接受几分钟到几小时等待 |
| **S3 Glacier Deep Archive** | ≥3 AZ | **180 天** | **标准 12 小时**<br>**批量 48 小时** | 按请求+GB | **全 AWS 最便宜的长期合规归档**（金融/税务保存 7～10 年），允许等 12～48 小时！ |

> [!TIP]
> **S3 Lifecycle Rules（生命周期规则）两大必考用法**
> 1. **Transition Actions（自动降级）**：如“日志上传 30 天后自动转 Standard-IA，90 天后转 Glacier Flexible Retrieval，365 天后转 Deep Archive”。注意只能按瀑布流向更冷的层级流转，且要满足上一层的最小天数要求！
> 2. **Expiration Actions（自动过期清理）**：自动删除超过 N 天的旧对象、清理开启 Versioning 后积累的**历史非当前版本（Noncurrent Versions）**，以及定期自动终止残余的 **Abort Incomplete Multipart Uploads（清理未完成分段上传，高频省钱考法！）**。
> * 不知道到底多少天转冷层合适？先开启 **S3 Storage Class Analysis** 观察 24–48 小时以上分析访问热度报告！

---

## 三、S3 安全、加密、版本控制与金融合规（WORM）

### 1. 权限防泄露与跨域
* **S3 Block Public Access**：账号级/Bucket 级公开访问总开关（默认全开），哪怕有人误配了允许公开的 Bucket Policy，只要总开关开着，依然绝对挡住公网泄露！
* **Bucket Policy 经典安全考法**：强制只允许 HTTPS 访问（加一条 `Effect: Deny`，`Condition: {"Bool": {"aws:SecureTransport": "false"}}`）。
* **CORS（跨域资源共享）**：当前端域名 `https://shop.example.jp` 浏览器通过 AJAX/Fetch 直接请求 S3 桶 `https://assets-bucket.s3.ap-northeast-1.amazonaws.com` 的资源时，**必须在目标 S3 Bucket 上配置 CORS 规则**放行源域名！
* **Requester Pays（请求方付费）**：共享超大公开数据集时，开启后由**下载方（Requester）承担流量费与请求费**；注意：**请求方必须已通过 AWS 身份认证（不能匿名访问）**，否则 AWS 不知道找谁扣钱！

### 2. S3 服务端加密对比（SSE-S3 vs SSE-KMS vs SSE-C）

| 加密方式 | 密钥管理者 | 核心区别与 SAA 考题触发词 |
| :--- | :--- | :--- |
| **SSE-S3** | AWS 全托管（AES-256） | **所有新上传对象的默认强制加密**，零额外费用、零配置运维 |
| **SSE-KMS** | **AWS KMS（支持客户托管密钥 CMK）** | 考题需要以下任意一项就必选它：① **在 CloudTrail 中审计谁在什么时候解密了文件**；② **细粒度控制密钥轮换周期**；③ **要求数据读取权限与密钥解密权限分离（双重授权控制）**！<br>**降本考坑**：高并发读写会触发 KMS API 费用与配额限制，务必开启 **S3 Bucket Keys**（可降低高达 **99%** 的 KMS API 调用次数与费用！） |
| **SSE-C** | **客户完全自己管理** | 客户在每次上传/下载请求的 HTTP Header 里自带密钥，AWS 用完立刻从内存销毁不留存（**必须走 HTTPS**） |
| **Client-Side Encryption** | 客户在本地应用端 | 数据离开本地服务器上传前就已由客户自己加密完毕 |

### 3. Versioning、Replication 与 Object Lock（WORM 合规必考！）

* **S3 Versioning（版本控制）**：开启后每次覆盖都会保留旧版本，删除文件只是贴上一个 **Delete Marker（删除标记）**，轻松防误删防勒索！注意：**开启后无法彻底关闭，只能暂停（Suspend）**。搭配 **MFA Delete**（仅允许 Root 账号通过 AWS CLI 开启）可要求删除历史版本必须输入 MFA 验证码。
* **S3 Replication（CRR 跨区复制 / SRR 同区复制）**：
  * **前置硬条件**：源 Bucket 和目标 Bucket **都必须先开启 Versioning**，且配置有读写权限的 IAM Role。
  * **三大高频考坑**：
    1. 配置完成后，**默认只自动复制新上传的对象！** 要把配置之前已有的历史老文件同步过去，必须使用 **S3 Batch Replication**！
    2. **默认不复制 Delete Marker**（防止误删传染给灾备区，可在规则中按需勾选复制），且永久删除特定版本 ID 永远不会复制。
    3. **不支持链式传递**：A 复制到 B、B 复制到 C，传到 A 的对象不会自动跑到 C。
* **S3 Object Lock（WORM：一次写入、多次读取，金融审计必考！）**：前提需开启 Versioning，保护对象在指定保留期（Retention Period）内不可被修改或删除：
  * **Governance Mode（治理模式）**：大多数人（含普通管理员）不能删或缩短保留期，但**拥有特定 IAM 权限（`s3:BypassGovernanceRetention`）的高级管理员可以绕过覆盖**（适合内部测试或留后门保护）。
  * **Compliance Mode（合规模式）**：**核弹级不可篡改锁定！在保留期到期前，包括 AWS Root User 在内的全世界任何人都绝对无法删除、覆盖或缩短保留期！**（考题看到 **SEC / FINRA / 金融法规严格禁止连 Root 管理员也删不掉**，闭眼秒选 **Compliance Mode**！）。
  * **Legal Hold（法律保留）**：没有到期时间的无限期冻结开关（打官司/监管调查期间随时开启/关闭）。

---

## 四、块存储（EBS & Instance Store）vs 文件存储（EFS & FSx）

走出对象存储 S3，当我们回到 EC2 服务器需要“挂载一块本地硬盘”或者“多台服务器共享同一个目录”时，就需要精准区分 **块存储（Block）** 与 **文件存储（File）**！

### 1. Amazon EBS（Elastic Block Store）—— EC2 的云硬盘
* **本质**：通过 AWS 内部高速网络挂载给 EC2 的持久化块存储卷（类比插在服务器上的 SATA/NVMe 硬盘）。数据生命周期独立于 EC2（除非勾选了 Delete on Termination）。
* **绝对死穴（必考！）**：**EBS 卷强绑定在单个 AZ 内！** 你在 `ap-northeast-1a` 建的 EBS 盘，绝对不能直接挂给 `ap-northeast-1c` 的 EC2！
* **怎么把 EBS 盘搬到另一个 AZ 或另一个 Region？（必考标准步骤！）**：
  1. 对原 EBS 卷创建 **EBS Snapshot（增量快照，底层自动存入 S3）**；
  2. （如果跨 Region，先将 Snapshot 复制到目标 Region）；
  3. 在目标 AZ 中，从该 Snapshot **恢复创建一块新的 EBS 卷**，再挂载给目标 EC2！
  * **加速考法**：从快照新建的大盘首次读取块数据时会有从 S3 懒加载延迟，若要求开盘立刻满血零预热延迟，启用 **EBS Fast Snapshot Restore (FSR)**（费用较贵）；防误删快照开启 **Recycle Bin（回收站）**；定时自动打快照用 **Amazon Data Lifecycle Manager (DLM)**！

#### EBS 四大主力卷类型选型表

| 卷类型 | 介质 | 最高性能特征 | 能做启动盘吗？ | 典型适用场景与考点 |
| :--- | :---: | :--- | :---: | :--- |
| **`gp3`**（推荐默认） | SSD | 免费送 **3,000 IOPS + 125 MB/s** 基线，最高可独立扩至 **16,000 IOPS / 1,000 MB/s** | ✅ 可以 | **性价比之王！** 比老旧 `gp2` 便宜 20%，且 **IOPS 与容量彻底解耦**（不用为了提 IOPS 买巨型硬盘）！ |
| **`io2` / `io2 Block Express`** | 高性能 SSD | **最高 256,000 IOPS / 4,000 MB/s**，持久性高达 **99.999%（5 个 9）** | ✅ 可以 | 关键交易数据库（Oracle / SAP / 超高 IOPS MySQL）；**支持 EBS Multi-Attach**（同一 AZ 内最多 16 台 Nitro EC2 同时挂同一块盘，但**必须配合集群感知文件系统**防数据撕裂！） |
| **`st1`**（吞吐优化） | HDD | 顺序吞吐最高 **500 MB/s**（低成本大吞吐） | ❌ **不行！** | 大数据、数据仓库、Kafka、顺序日志流写入 |
| **`sc1`**（冷存储） | HDD | 最高 250 MB/s，**EBS 最便宜卷类型** | ❌ **不行！** | 极低频访问的大体积归档块数据 |

### 2. EC2 Instance Store（实例存储）
* **本质**：直接焊在 EC2 物理宿主机主板上的本地高速 NVMe 物理盘（不是网络盘！）。
* **优势**：**百万级超高 IOPS、极低硬件延迟**。
* **致命局限（必考！）**：属于 **临时存储（Ephemeral）**！一旦 EC2 **Stop（停止）、Terminate（终止）或底层物理宿主机故障，数据瞬间彻底清零！**（注意：操作系统内 `Reboot` 重启不丢数据）。
* **适用场景**：本地高速缓存、临时运算目录（Scratch Space）、自带集群副本冗余的分布式数据库（如 Cassandra / Elasticsearch 节点）。

### 3. Amazon EFS（Elastic File System）—— 跨多 AZ 的 Linux 共享网盘
* **Java 场景类比**：你部署了 10 台 Spring Boot / WordPress EC2 横跨 3 个 AZ，遗留代码强依赖把用户上传的模板文件写进本地 `/mnt/shared-data` 目录，且 10 台机器必须实时看到同一份文件！EBS 既跨不了 AZ 也不能随便共享读写，这时候 **Amazon EFS** 就是救星！
* **核心特性**：
  * 完全托管的 POSIX 兼容 **NFSv4.1** 共享文件系统，容量随存随涨无须预分配（PB 级扩展）。
  * **核心卖点：支持跨多个 AZ 被成百上千台 Linux EC2（以及 ECS / EKS / Lambda）同时读写挂载！**
  * **必考禁忌**：**EFS 仅支持 Linux，绝对不支持 Windows！**
  * **吞吐模式**：Elastic Throughput（默认弹性推荐，按实际读写计费免调优）、Bursting、Provisioned（固定高吞吐）。
  * **降本策略**：开启 **EFS Lifecycle Management** 将超过 30 天未访问的文件自动沉降到 **EFS-IA（低频层，省高达 92% 存储费）**；测试环境可选 **EFS One Zone** 进一步省钱。

### 4. Amazon FSx 全家桶（考题按操作系统与场景秒杀！）

当题目需要共享文件系统，但明确提到了 **Windows、SMB、Active Directory、HPC/机器学习、NetApp 或 ZFS** 时，不要选 EFS，闭眼从 **Amazon FSx** 四兄弟里对号入座：

| FSx 服务 | 核心协议与生态 | 性能与特点 | SAA-C03 秒杀关键词 |
| :--- | :--- | :--- | :--- |
| **FSx for Windows File Server** | **SMB 协议 + NTFS + Microsoft Active Directory** | 原生 Windows 文件服务器，支持 **Multi-AZ** 高可用、DFS 命名空间、卷影副本 | **Windows EC2 共享文件盘、SMB、AD 权限集成** |
| **FSx for Lustre** | 高性能并行 POSIX 文件系统 | **数百 GB/s 吞吐、亚毫秒级延迟**；**能直接与 Amazon S3 双向无缝同步数据！** | **HPC 高性能计算、机器学习训练、视频渲染、基因测序 + S3 数据湖高速计算** |
| **FSx for NetApp ONTAP** | 同时兼容 **NFS + SMB + iSCSI** | 支持秒级快照克隆、去重压缩、多协议跨 Linux/Windows/macOS 共享 | **本地机房用了 NetApp 存储想零改造平滑上云** |
| **FSx for OpenZFS** | **NFS**（最高 100 万 IOPS、<0.5ms 延迟） | 基于开源 OpenZFS，秒级快照 | **本地自建 Linux ZFS 文件服务器高 IOPS 平滑迁移** |

---

## 五、混合云存储与海量数据迁移三剑客

企业把本地机房里几十 TB 甚至 PB 级的老数据搬上 AWS，或让本地老系统无缝读写云端存储，靠以下三类服务区分：

| 服务名称 | 定位与工作方式 | 典型场景与考题触发词 |
| :--- | :--- | :--- |
| **AWS Storage Gateway** | 在本地机房部署一台虚拟设备（VM/硬件），作为**混合云存储桥梁**提供低延迟本地缓存 | • **S3 File Gateway**：本地服务器通过 NFS/SMB 写文件，自动变成云端 S3 对象，热数据缓存在本地！<br>• **FSx File Gateway**：本地 Windows 办公室低延迟缓存访问云端 FSx for Windows。<br>• **Volume Gateway**：通过 iSCSI 给本地提供块卷（Cached 模式全存云端热缓本地；Stored 模式全存本地异步备份快照到 S3）。<br>• **Tape Gateway**：虚拟磁带库（VTL），无痛替代传统物理磁带备份直接归档至 S3 Glacier！ |
| **AWS DataSync** | **在线高速自动化迁移工具**（专用加速协议比开源 `rsync` 快 10 倍，完整保留文件权限元数据） | **有良好网络带宽（公网/Direct Connect）**，需要一次性或**按计划定时同步**本地 NFS/SMB/HDFS 数据到 **S3 / EFS / FSx**（也能跨云/跨 S3 同步）！ |
| **AWS Snow Family** | **离线物理快递硬盘盒子**（AWS 邮寄抗震加密设备到你机房，拷完再寄回 AWS 机房导入 S3） | **网络带宽太差、断网现场（远洋船舶/矿区/偏远工厂）、或数据量太大用网线传需要超过 1 周以上！**<br>• **Snowcone**（8 TB HDD / 14 TB SSD，小巧便携可边缘计算）<br>• **Snowball Edge**（Storage Optimized 约 80–210 TB 离线搬运；Compute Optimized 支持断网边缘运行 EC2/Lambda） |

---

## 六、一张图终结所有 AWS 存储选型题

```mermaid
flowchart TD
    Start["业务需要什么类型的云存储?"] --> Type{"数据结构与访问方式"}
    Type -->|"HTTP API 读写图片/视频/日志/静态资源/归档"| S3["Amazon S3 对象存储"]
    S3 --> S3Mode{"访问规律?"}
    S3Mode -->|"未知或波动大"| S3IT["S3 Intelligent-Tiering"]
    S3Mode -->|"热数据高频"| S3Std["S3 Standard"]
    S3Mode -->|"低频但毫秒即时访问"| S3IA["Standard-IA / Glacier Instant"]
    S3Mode -->|"合规归档可等数小时"| S3Deep["Glacier Flexible / Deep Archive"]

    Type -->|"单台 EC2 挂载本地硬盘 (块存储)"| Block{"重启/关机后数据必须持久化吗?"}
    Block -->|"不需要，追求百万 IOPS 极致临时性能"| Inst["EC2 Instance Store (本地 NVMe)"]
    Block -->|"需要持久保存 (单 AZ)"| EBS{"工作负载类型?"}
    EBS -->|"通用系统盘/业务盘 (默认)"| GP3["EBS gp3 (SSD)"]
    EBS -->|"极高 IOPS 数据库 / Multi-Attach"| IO2["EBS io2 / io2 Block Express"]
    EBS -->|"顺序大吞吐大数据/日志"| ST1["EBS st1 (HDD)"]

    Type -->|"多台服务器同时共享读写目录 (文件存储)"| File{"操作系统与场景?"}
    File -->|"多 AZ Linux 共享 (NFS)"| EFS["Amazon EFS (可配 EFS-IA 省钱)"]
    File -->|"Windows 共享 (SMB + AD)"| FSxW["Amazon FSx for Windows File Server"]
    File -->|"HPC / 机器学习 + 无缝对接 S3"| FSxL["Amazon FSx for Lustre"]
    File -->|"本地 NetApp 迁移 / 多协议"| FSxN["Amazon FSx for NetApp ONTAP"]
```

---

## 七、SAA-C03 实战自测题（6 题）

### 题 1：S3 预签名 URL 卸载后端压力
一家日本在线教育平台运行着部署在 EC2 上的 Java Spring Boot 服务。目前每天有数万名学员上传平均 300 MB 的作业视频：视频先上传到 EC2，再由 EC2 转存到私有 S3 Bucket。大促开学季期间，EC2 的网络带宽和内存频繁打满导致系统崩溃。架构师希望在**保持 S3 Bucket 绝对私有且仅允许已登录学员上传**的前提下，彻底消除 EC2 的文件转发瓶颈。最佳改造方案是？
* A. 将 S3 Bucket 设置为完全公开可写（Public Read/Write），让前端直接 `PUT` 上传
* B. 改造 Spring Boot 后端接口：鉴权通过后，使用 AWS SDK 为该学员生成一个限时有效的 **S3 Presigned URL（预签名 URL）**，由客户端浏览器直接将视频分段上传至 S3
* C. 为 EC2 升级到网络优化型 `c6in.16xlarge` 实例并挂载更大的 EBS 卷做本地缓冲
* D. 在 EC2 前面挂载一台 NLB 替代 ALB

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：**S3 Presigned URL** 完美解决“后端做鉴权 + 客户端直传私有 S3 + 零应用服务器带宽开销”三大核心需求，再配合前端 Multipart Upload 传 300 MB 视频稳健高效！
* **排除其他项**：A 公开可写 S3 会导致严重的恶意刷存储账单和数据泄露漏洞；C 和 D 治标不治本，仍然让大文件流量穿过后端 EC2 浪费巨额计算与流量成本。
</details>

### 题 2：S3 存储类别精准选型（访问模式 + 最小天数 + 取回延迟）
一家大型医疗影像公司将患者的历史 CT 扫描影像存储在 Amazon S3 中。根据业务统计：新影像上传后的前 30 天会被医生高频查看；第 31 天到第 365 天期间，**平均每季度才偶尔被调阅一次，但一旦调阅，医生必须在几毫秒内立即在网页端看到高清影像**；超过 1 年后影像仍需合规留存 7 年，极少查询且允许最多等待 24 小时调档。为了实现**最低总体存储成本**，S3 生命周期规则应如何设计？
* A. 上传至 S3 Standard -> 30 天后转 S3 One Zone-IA -> 365 天后转 S3 Glacier Flexible Retrieval
* B. 上传至 S3 Standard -> 30 天后转 **S3 Glacier Instant Retrieval** -> 365 天后转 **S3 Glacier Deep Archive**
* C. 上传至 S3 Standard -> 30 天后转 S3 Glacier Flexible Retrieval -> 365 天后转 S3 Standard-IA
* D. 全程放在 S3 Standard，7 年后自动过期删除

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：逐段精准匹配关键词：
  * 前 30 天高频 -> **S3 Standard**；
  * 第 31–365 天（长达 335 天远超 90 天最小计费期）每季度偶发一次 + **毫秒级即时取回** + 医疗影像不可丢（不能用单 AZ 的 One Zone-IA！） -> **S3 Glacier Instant Retrieval**（比 Standard-IA 便宜高达 68%！）；
  * 第 1–7 年合规归档 + 允许等 24 小时（Deep Archive 标准取回 12 小时） -> 最便宜的 **S3 Glacier Deep Archive**！
* **排除其他项**：A 用了 One Zone-IA 存在单 AZ 丢失医疗影像的风险且 1 年后没用最便宜的 Deep Archive；C 在第 31 天就转 Flexible Retrieval 无法满足医生“毫秒级立刻查看”的要求；D 成本最高。
</details>

### 题 3：S3 WORM 合规（连 Root 也删不掉）
一家东京持牌证券交易所需要将所有每日委托交易审计日志保存在 Amazon S3 中长达 5 年。金融厅（FSA）监管条例明确规定：日志一旦写入，在 5 年保留期内**绝对禁止被任何用户——包括企业的 AWS Root 管理员——删除、覆盖或缩短保留期限**。架构师应如何配置？
* A. 开启 S3 Versioning 和 MFA Delete，并在 IAM 中撤销所有开发者的 `s3:DeleteObject` 权限
* B. 在 S3 Bucket 上开启 Versioning 和 **S3 Object Lock**，并将默认保留模式设为 **Compliance Mode（合规模式）**、保留期 5 年
* C. 在 S3 Bucket 上开启 Versioning 和 S3 Object Lock，并将默认保留模式设为 Governance Mode（治理模式）、保留期 5 年
* D. 配置一条 Bucket Policy 显式 `Deny` 所有人的 `s3:DeleteObject` 权限

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：**S3 Object Lock 的 Compliance Mode（合规模式）** 是 AWS 中唯一能够保证在保留期满前**连 AWS 账号 Root User 都无法删除或修改保留期**的 WORM 合规功能！
* **排除其他项**：A 拥有 MFA 的 Root User 依然可以删除对象；C Governance Mode 允许具备 `s3:BypassGovernanceRetention` 权限的管理员绕过删除；D Root User 可以随时修改或删掉 Bucket Policy，无法满足强监管要求。
</details>

### 题 4：EBS 跨可用区迁移考法
某开发团队在 `ap-northeast-1a` 运行着一台安装有重要数据卷的 EC2，其上挂载了一块 500 GB 的 `gp3` EBS 卷。由于架构调整，需要将这块 EBS 卷中的数据完整转移并挂载到位于 **`ap-northeast-1c`** 的另一台更高配 EC2 上。正确的操作流程是？
* A. 先从原 EC2 卸载（Detach）该 EBS 卷，然后直接挂载（Attach）到 `ap-northeast-1c` 的 EC2 上
* B. 在控制台中直接修改该 EBS 卷的 Availability Zone 属性为 `ap-northeast-1c`
* C. 为该 EBS 卷创建一个 **EBS Snapshot（快照）**，随后从该快照在 **`ap-northeast-1c`** 创建一块新的 EBS 卷，并将其挂载到目标 EC2
* D. 启用该 EBS 卷的 Multi-Attach 功能，同时挂载到 `1a` 和 `1c` 的两台 EC2

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**
* **解析**：**EBS 卷严格绑定在单个 AZ 内**，既无法直接修改 AZ，也不能直接跨 AZ 挂载（哪怕是 Multi-Attach 也仅限同 AZ 内！）。**通过 EBS Snapshot 在目标 AZ 重建新卷**是跨 AZ / 跨 Region 迁移 EBS 的唯一标准路径。
* **排除其他项**：A、B、D 均违背 EBS 的单 AZ 架构限制，控制台不允许操作。
</details>

### 题 5：共享文件存储选型（Windows vs Linux vs HPC）
一家动画制作公司在 AWS 上运行着一个由 40 台 **Windows Server EC2** 组成的跨多可用区分布式协作平台，需要为所有节点提供一个共享文件存储系统，要求支持原生 **SMB 协议、Windows NTFS 权限控制、与公司现有的 Microsoft Active Directory 集成**，且具备跨 AZ 高可用能力。应选择哪项存储服务？
* A. Amazon EFS（Standard 存储类）
* B. Amazon EBS `io2` 开启 Multi-Attach
* C. Amazon FSx for Windows File Server（Multi-AZ 部署）
* D. Amazon FSx for Lustre

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**
* **解析**：看到 **Windows Server + SMB 协议 + NTFS + Microsoft Active Directory + Multi-AZ 共享**，100% 精准命中 **Amazon FSx for Windows File Server（Multi-AZ）**！
* **排除其他项**：A Amazon EFS 走 NFSv4 协议，**根本不支持 Windows**；B EBS Multi-Attach 局限于单个 AZ、不支持 SMB/NTFS 且最多支持 16 台 Nitro 实例；D FSx for Lustre 面向 Linux HPC / 机器学习，不支持 Windows SMB 和 AD。
</details>

### 题 6：海量离线迁移 vs 在线迁移选型
一家位于偏远山区的科研测绘中心积累了 **150 TB** 的历史地质影像数据需要一次性迁移至 Amazon S3 进行长期分析。该机构目前的互联网上传带宽仅有 **50 Mbps**（理论满速全天候上传需要超过 270 天），且要求在 **两周内** 完成全部数据上云，同时确保传输全程加密。最具成本效益且可行的迁移方案是？
* A. 部署 AWS DataSync Agent，通过现有 50 Mbps 公网链路加密上传至 S3
* B. 开启 S3 Transfer Acceleration 并使用 AWS CLI 多线程上传
* C. 订购多台 **AWS Snowball Edge Storage Optimized** 物理设备，在本地加密拷贝数据后快递寄回 AWS 导入 S3
* D. 申请一条 10 Gbps AWS Direct Connect 物理专线并立即开始迁移

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**
* **解析**：50 Mbps 传 150 TB 需要大半年，而项目要求 **两周内完成**！这是典型的 **网络带宽瓶颈 + 海量一次性迁移** 场景，**AWS Snowball Edge（Storage Optimized）** 默认使用 KMS 256 位硬件加密，快递往返加拷贝可在 1～2 周内稳稳落地，是最佳方案！
* **排除其他项**：A 和 B 再怎么优化协议，也绝不可能突破物理出口 50 Mbps 的带宽上限；D 拉通一条偏远地区的 Direct Connect 物理光纤专线需要数月施工且造价高昂，完全赶不上两周工期。
</details>

---

[⬅️ 上一章：03. EC2、ELB 与 ASG](03-ec2-elb-asg.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：05. 数据库与缓存](05-databases-and-caching.md) | [🔬 配套实验 3：S3 与 CloudFront 静态站](../labs/lab03-s3-cloudfront-static-site.md)
