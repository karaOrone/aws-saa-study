[⬅️ 上一章：00. 账号安全与基础补课](00-prep-account-and-basics.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：02. VPC 虚拟私有云](02-vpc-networking.md)

# 第 1 章：AWS 全球基础设施与 IAM 身份权限体系

> [!IMPORTANT]
> **SAA-C03 考试权重提示**
> **Domain 1（设计安全架构 / Design Secure Architectures）占 SAA-C03 总分的 30%，是四大领域中权重最高的一块！** 而 IAM、责任共担模型与 AWS Organizations 则是整个安全架构的绝对基石，几乎每套真题都会出现 6～10 道直接或间接考察本章知识点的情景题。

---

## 一、AWS 全球基础设施（Global Infrastructure）

很多初学者容易把 Region（区域）、AZ（可用区）和 Edge Location（边缘站点）混为一谈。用一句直观的话区分：**Region 是城市级机房群，AZ 是同一城市里物理隔离的独立机房，Edge Location 是铺在全球各地离用户最近的加速缓存点。**

### 1. 核心层级拆解

* **Region（区域 / リージョン）**：
  * AWS 在世界各地设立的地理集群，每个 Region 之间完全物理隔离，**数据默认绝对不会自动跨 Region 复制**（满足数据合规要求）。
  * **日本 IT 职场必记双区域**：
    * **东京区域（`ap-northeast-1` / 東京リージョン）**：拥有 4 个物理可用区（新账号通常默认可见 3 个），是日本企业绝对的主力生产区，服务最全、生态最完善，也是本教程所有实验的首选区。
    * **大阪区域（`ap-northeast-3` / 大阪リージョン）**：拥有 3 个可用区，距东京约 400 公里。日企应对地震等自然灾害（BCP / 災害対策 DR）时，经典架构就是 **“东京为主区 + 大阪为异地灾备区”**，数据全程不离开日本国境！
* **Availability Zone（可用区 / AZ / アベイラビリティゾーン）**：
  * 每个 Region 通常包含 **3 个及以上**的 AZ（如 `ap-northeast-1a`、`ap-northeast-1c`、`ap-northeast-1d`）。
  * 每个 AZ 由一个或多个独立的数据中心组成，拥有**独立的供电、制冷和物理安全**，AZ 之间相隔数公里至数十公里（防单一火灾/断电/局部洪水同时波及），同时通过**超低延迟（通常 < 2ms）冗余专用光纤**互联，使得跨 AZ 同步复制数据库（如 RDS Multi-AZ）几乎无感知。
  * **小细节**：不同 AWS 账号看到的 `ap-northeast-1a` 对应的物理机房可能不同（AWS 通过 AZ ID 如 `apne1-az1` 随机映射以均衡负载）。
* **Edge Location（边缘站点 / エッジロケーション）**：
  * 全球超过 600 个接入点（远多于 Region 数量），主要服务于 **Amazon CloudFront（CDN）**、**Route 53（DNS）**、**AWS Global Accelerator** 和 **S3 Transfer Acceleration**，让全球用户就近接入 AWS 骨干网。
* **Local Zones & AWS Outposts（延伸基础设施）**：
  * **AWS Local Zones**：将部分计算/存储延伸到没有完整 Region 的大都市人口中心，实现**个位数毫秒（Single-digit millisecond）**超低延迟（如实时在线游戏、直播渲染、高频交易）。
  * **AWS Outposts**：直接把 AWS 官方硬件机柜运到**客户自己的本地机房（On-Premises）**安装运行，依然用同一套 AWS 控制台和 API 管理，满足极其严苛的本地数据驻留与超低本地延迟要求。

### 2. 架构选型：如何选择 AWS Region？（SAA 四大考量维度）

当题目询问“应该将业务部署在哪个 Region”时，围绕这四个维度作答：
1. **合规与数据治理（Compliance & Data Residency）**：最硬的约束！例如日本客户数据受 APPI 要求留存日本境内，必须选东京/大阪；欧洲用户数据受 GDPR 约束留在法兰克福/爱尔兰。
2. **用户物理距离（Latency / Proximity）**：离终端用户越近，网络往返延迟越低。
3. **服务与实例可用性（Available Services）**：并非所有 Region 都第一时间上线最新服务或最新 GPU 实例（如 `us-east-1` 永远最先上新，部分边缘小 Region 服务较少）。
4. **成本定价（Pricing）**：同一项服务在不同 Region 单价不同（通常 `us-east-1` 最便宜，东京区略高约 10%–25%，圣保罗区最贵）。

---

## 二、责任共担模型（Shared Responsibility Model，SAA 必考！）

AWS 与客户在云安全上不是“全权托管”关系，而是清晰的契约分工，核心口诀只有一句话：
* **AWS 负责云本身的安全（Security OF the Cloud）**：物理机房保安、门禁、服务器硬件、网络布线、虚拟化层（Hypervisor）以及托管服务底层设施。
* **客户负责云内部的安全（Security IN the Cloud）**：客户数据、身份权限（IAM）、操作系统补丁（在 EC2 上）、应用代码安全、防火墙（安全组/NACL）、以及决定是否开启数据加密。

> [!WARNING]
> **SAA 考试最爱考的“边界移动”陷阱**
> 随着服务抽象程度提高（IaaS -> PaaS -> Serverless），AWS 承担的责任越来越多，但 **客户数据本身的安全与 IAM 访问控制永远是客户负责**！请务必对比下表：

| 安全责任项 | EC2（IaaS 虚拟机） | RDS（PaaS 托管数据库） | S3 / DynamoDB / Lambda（抽象/无服务器） |
| :--- | :---: | :---: | :---: |
| 物理机房、硬件销毁、虚拟化层 | AWS | AWS | AWS |
| 底层操作系统（OS）补丁与维护 | **客户负责** | **AWS 负责** | **AWS 负责** |
| 数据库引擎版本小升级/底层运维 | **客户负责**（自建 MySQL） | **AWS 负责**（在维护窗口执行） | **AWS 负责** |
| 防火墙配置（安全组 / NACL） | **客户负责** | **客户负责** | AWS 管理平台网络（资源策略由客户管） |
| **客户数据加密、分类、IAM 权限** | **客户负责** | **客户负责** | **客户负责** |

* **记忆技巧**：考题问“在 EC2 上运行的 Linux 出现高危内核漏洞，谁负责打补丁？” -> **客户**！考题问“RDS MySQL 底层宿主机操作系统需要打安全补丁，谁负责？” -> **AWS**！但如果是“RDS 里开启加密、配置数据库表权限、配置安全组端口”，则依然是 **客户**！

---

## 三、IAM 核心架构（Java Spring Security 类比）

**AWS IAM（Identity and Access Management）** 是 AWS 的身份认证与授权中心。
* **全局服务（Global Service）**：打开 IAM 控制台你会发现右上角区域自动变成 `Global`，创建的 IAM 用户、角色和策略在所有 Region 通用。
* **Java 工程师秒懂类比**：
  * **IAM User** ≈ 数据库里的 `sys_user`（固定登录账号）
  * **IAM Group** ≈ 部门/岗位分组（方便批量绑权限）
  * **IAM Policy** ≈ Spring Security 的 `GrantedAuthority` / RBAC 权限规则 JSON
  * **IAM Role** ≈ 临时签发的 OAuth2 / JWT `Service Account` 令牌（无固定密码，按需颁发、自动过期轮换）

### 1. 四大核心实体与最佳实践

| 实体 | 本质 | 核心规则与高频考坑 |
| :--- | :--- | :--- |
| **Users（用户）** | 代表一个人或外部长期程序 | 遵循“一人一账号”，必须开启 MFA；长期人类登录在企业中逐渐被 IAM Identity Center 取代 |
| **Groups（用户组）** | 只用于批量授权的容器 | **高频考坑**：Group 里面**只能放 User，不能嵌套其他 Group**！一个 User 可以同时属于多个 Group |
| **Roles（角色）** | **可被“扮演”的临时身份** | **没有长期密码或固定 AK/SK！** 通过 AWS STS 动态获取短期凭证。三大核心场景：<br>1. **EC2 Instance Profile**（让跑在 EC2 上的 Java 程序免 AK/SK 访问 S3/SQS/DynamoDB）<br>2. **Lambda / ECS Execution Role**（让无服务器/容器代码合法调用其他 AWS API）<br>3. **Cross-Account Role**（跨账号安全委派访问，无需创建多余 IAM User） |
| **Policies（策略）** | JSON 格式的权限声明文档 | 分为 **AWS Managed Policy**（官方预置）、**Customer Managed Policy**（企业自定义可复用，推荐）和 **Inline Policy**（强绑定单一实体，随实体销毁而消失） |

### 2. 读懂 IAM Policy JSON（五要素拆解）

考试经常直接给你一段 JSON 让你判断“这个用户到底能不能访问这个 S3 桶？”。看懂下面 5 个核心字段就能一秒破题：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowJavaAppReadOnlySpecificBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::tokyo-order-files",
        "arn:aws:s3:::tokyo-order-files/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "true"
        }
      }
    }
  ]
}
```

* **`Effect`**：`Allow`（允许）或 `Deny`（拒绝）。
* **`Principal`**：**谁**被授权？
  * 贴在用户/组/角色上的 **Identity-based Policy** 中**不需要写 `Principal`**（因为策略贴在谁身上，主体就是谁）。
  * 贴在 S3 桶、KMS 密钥、SQS 队列上的 **Resource-based Policy** 中**必须写 `Principal`**（声明允许哪个账号/角色来访问本资源）。
* **`Action`**：允许或拒绝哪些 API 操作（`服务名:操作名`，支持通配符 `*`）。
* **`Resource`**：作用的资源 **ARN（Amazon Resource Name）**。
  * **经典 S3 ARN 细节**：`arn:aws:s3:::bucket-name` 代表**桶本身**（供 `s3:ListBucket` 用）；`arn:aws:s3:::bucket-name/*` 代表**桶里的对象**（供 `s3:GetObject` / `PutObject` 用），两者缺一不可！
* **`Condition`（条件，安全加固高频考点）**：只有满足条件才生效，常见考法：
  * `"aws:SecureTransport": "true"`：强制只能走 HTTPS，拒绝明文 HTTP。
  * `"aws:MultiFactorAuthPresent": "true"`：强制用户开启 MFA 后才能执行敏感操作（如删除生产实例）。
  * `"aws:SourceIp"`：限制只允许公司固定出口 IP 访问。
  * `"aws:RequestedRegion"`：限制只能在 `ap-northeast-1`（东京）创建资源。

---

## 四、IAM 策略评估逻辑（SAA 高频夺命连环坑！）

当一个请求发给 AWS API 时，可能同时存在 IAM Policy、S3 Bucket Policy、Permission Boundary 以及 Organizations SCP。AWS 究竟听谁的？牢记这一条**终极铁律**：

> [!CAUTION]
> **IAM 评估最高法则：Explicit Deny（显式拒绝）永远一票否决 > Explicit Allow（显式允许） > Implicit Deny（默认隐式拒绝）！**
> 只要**任何一层**策略（SCP、Resource Policy、Identity Policy、Permission Boundary）中有一条匹配了 `Effect: "Deny"`，无论其他地方写了多少个 `AdministratorAccess` 显式允许，结果永远是 **DENY（拒绝）**！

下面这张 Mermaid 流程图展示了单账号与跨账号场景下的完整决策逻辑：

```mermaid
flowchart TD
    Req["发起 AWS API 请求"] --> CheckDeny{"任意策略中是否存在 Explicit Deny?"}
    CheckDeny -->|"是 (一票否决)"| FinalDeny["最终结果: DENY 拒绝"]
    CheckDeny -->|"否"| CheckSCP{"所在账号受 Organizations SCP 约束?"}
    CheckSCP -->|"是，且 SCP 未显式 Allow"| FinalDeny
    CheckSCP -->|"否 / SCP 已 Allow"| CheckPB{"实体绑定了 Permission Boundary?"}
    CheckPB -->|"是，且边界未 Allow"| FinalDeny
    CheckPB -->|"否 / 边界已 Allow"| CheckCross{"是同账号访问还是跨账号访问?"}
    CheckCross -->|"同账号访问"| SameAcc{"Identity Policy 或 Resource Policy 至少一方 Allow?"}
    SameAcc -->|"是"| FinalAllow["最终结果: ALLOW 放行"]
    SameAcc -->|"否 (默认隐式拒绝)"| FinalDeny
    CheckCross -->|"跨账号访问"| CrossAcc{"Identity Policy 与 Resource Policy 双方同时 Allow?"}
    CrossAcc -->|"是"| FinalAllow
    CrossAcc -->|"否"| FinalDeny
```

### 三个必考进阶知识点对比

1. **Identity-based Policy vs Resource-based Policy（S3 Bucket Policy）**：
   * **同账号内**：只要 Identity Policy（用户/角色策略）**或** Resource Policy（S3 桶策略）**任意一方**给了 Allow（且无 Explicit Deny），就能访问！
   * **跨账号访问**（账号 A 的角色访问账号 B 的 S3 桶）：必须**双方都明确 Allow**（账号 A 的角色策略允许访问，且账号 B 的 S3 Bucket Policy 也允许账号 A 的该角色），否则默认拒绝！
   * **小技巧**：使用 Resource-based Policy 跨账号访问 S3 时，用户**不需要切换身份（不用 `AssumeRole`）**，依然保留原本账号的所有权限，非常方便做跨账号数据拷贝！
2. **Permission Boundaries（权限边界）**：
   * **仅可附加到 IAM User 和 IAM Role**（不能附加到 Group）。
   * **核心作用**：定义“权限天花板”，**本身不授予任何权限**！实体最终生效权限 = `Identity Policy ∩ Permission Boundary`（取交集）。
   * **典型考题场景**：公司希望允许业务团队的初级管理员自己创建新的 IAM Role 给 Lambda 用，但防止他给新 Role 绑定 `AdministratorAccess` 实现**权限提升（Privilege Escalation）**。解法：在策略的 `Condition` 中要求他创建角色时**必须附加指定的 Permission Boundary**！

---

## 五、企业级多账号治理与单点登录

中大型日本企业（如金融、电商、SaaS 厂商）绝不会把开发、测试、生产全塞进同一个 AWS 账号里，而是采用 **Multi-Account（多账号隔离）** 战略。这就引出了三大必考服务：

### 1. AWS STS（Security Token Service）
* 当一个身份去“扮演”某个 IAM Role 时，底层调用的就是 **`sts:AssumeRole`** API。
* STS 会返回一组**临时安全凭证**（包含 `AccessKeyId`、`SecretAccessKey` 和 **`SessionToken`**），默认有效期 1 小时（可配置 15 分钟～12 小时），到期自动失效，从根本上杜绝长期密钥泄露风险。

### 2. IAM Identity Center（原 AWS SSO）
* **考题关键词**：“公司已有本地 Active Directory / Okta / Microsoft Entra ID (Azure AD)，希望几百名员工使用同一套公司账号密码单点登录多个 AWS 账号与第三方 SaaS 应用，且不想在每个 AWS 账号单独维护 IAM User”。
* **标准答案**：**AWS IAM Identity Center**！它与 AWS Organizations 深度集成，集中管理员工对所有子账号的权限集（Permission Sets）。

### 3. AWS Organizations（多账号治理核心，必考！）

AWS Organizations 用树状结构统一管理企业的几十甚至上百个 AWS 账号：**Management Account（主管理账号）** -> **OU（组织单元，如 Dev OU、Prod OU、Security OU）** -> **Member Accounts（成员子账号）**。

两大核心考试考点：
1. **Consolidated Billing（合并计费）**：
   * 所有成员账号的账单汇总到 Management Account 统一支付。
   * **省钱核心考点**：所有成员账号的用量合并计算，**共享阶梯批量折扣（Volume Discounts，如 S3/出流量总量越大单价越低）**，并且自动跨账号共享 **Reserved Instances（预留实例）** 与 **Savings Plans** 折扣！
2. **SCP（Service Control Policies，服务控制策略）**：
   * 挂在 Organization Root、OU 或 Member Account 上的 JSON 策略，用于给整个子账号设定“安全护栏”（Guardrails），例如：“禁止开发 OU 里的任何人在非东京区域启动实例”、“禁止任何子账号关闭 CloudTrail 审计日志”。

> [!CAUTION]
> **SCP 三大夺命考坑（几乎必考！）**
> 1. **SCP 绝对不会限制 Management Account（管理账号）！** 即使你把一条 `Deny *` 挂在 Root 节点，Management Account 依然不受影响（所以生产业务不要跑在 Management Account 里）。
> 2. **SCP 本身不授予任何权限！** 它只定义“最大允许范围”。即使 SCP 允许了 S3，成员账号里的 IAM User 依然需要自己账号内的 IAM Policy 显式 Allow 才能访问 S3。
> 3. **SCP 可以限制成员账号的 Root User！** 这是限制子账号 Root 失控的唯一利器。

---

## 六、IAM 安全审计与最小权限工具

当你接手一个历史遗留账号，想收紧权限满足 **最小权限原则（Principle of Least Privilege / 最小権限の原則）** 时，AWS 提供了三个对应工具，注意区分它们的用途：

| 工具名称 | 作用范围 | 核心功能与考题识别词 |
| :--- | :--- | :--- |
| **IAM Access Analyzer** | 跨账号/公网共享审计 + 策略生成 | 1. 扫描哪些资源（S3 桶、IAM Role、KMS 密钥、SQS、Lambda、Secrets Manager）被**意外共享给外部账号或公网**；<br>2. 分析 CloudTrail 历史日志，**自动生成精准的最小权限 IAM Policy**！ |
| **IAM Credentials Report** | **账号级（Account-level）** | 一键导出 CSV 报表，盘点**全账号所有 IAM 用户**的密码最后修改时间、是否开启 MFA、Access Key 创建天数及最后使用时间（适合合规巡检定期轮换密钥） |
| **IAM Access Advisor** | **用户/角色级（User/Role-level）** | 查看某一个特定用户/角色在过去（最多 400 天）**实际访问过哪些 AWS 服务**，帮你大胆删掉“分配了但从没用过”的多余权限 |

---

## 七、SAA-C03 实战自测题（6 题）

### 题 1：责任共担模型
一家日本金融科技公司将其核心 Java 订单系统迁移至 AWS，架构包含部署在私有子网中的 Amazon EC2（运行自建 Redis 缓存）和 Amazon RDS for PostgreSQL。根据 AWS 责任共担模型，以下哪两项安全任务由 **客户** 负责？（选择两项）
* A. 为 Amazon RDS 底层宿主机操作系统安装安全补丁
* B. 为部署了自建 Redis 的 EC2 实例操作系统安装 Linux 内核安全补丁
* C. 销毁 AWS 东京数据中心中发生故障的物理硬盘
* D. 配置 Amazon RDS 数据库实例的安全组入站规则以及启用静态数据加密
* E. 维护 EC2 宿主机底层 Nitro 虚拟化层（Hypervisor）的安全性

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B、D**
* **解析**：
  * **B 正确**：EC2 属于 IaaS，客户对 Guest OS 拥有完全控制权，因此 Linux 补丁及自建软件（Redis）维护由客户负责。
  * **D 正确**：虽然 RDS 是托管数据库，但“云内安全”包括网络防火墙（安全组）、数据库加密开关以及数据访问控制，依然由客户负责。
* **排除其他项**：A（RDS 底层 OS 补丁）、C（物理硬件销毁）、E（底层虚拟化层安全）均属于“云本身的安全（Security OF the Cloud）”，由 AWS 负责。
</details>

### 题 2：EC2 访问 S3 的安全架构
某开发团队在 EC2 上运行一个 Spring Boot 定时批处理程序，该程序需要每天从 S3 存储桶读取交易报表并将结果写入 DynamoDB。目前团队在 EC2 环境变量里配置了一个 IAM 用户的长期 Access Key，安全审计要求消除长期凭证泄露风险。最符合最佳实践且运维成本最低的改造方案是？
* A. 将 Access Key 加密后写入 EC2 的 `/etc/profile` 文件中，每周通过 cron 脚本提醒运维手动轮换
* B. 创建一个拥有对应 S3 读取和 DynamoDB 写入权限的 IAM Role，将其附加为该 EC2 实例的 Instance Profile，并移除硬编码凭证
* C. 将 S3 存储桶和 DynamoDB 表权限修改为允许该 EC2 的公网 IP 免认证直接访问
* D. 使用 Root 账号生成临时 Token 并硬编码进 Java 应用配置文件中

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：EC2 上运行的应用程序访问 AWS 服务时，**IAM Role（Instance Profile）** 是绝对标准答案。EC2 元数据服务会自动向 AWS Java SDK 提供短期自动轮换的 STS 临时凭证，零人工轮换成本且无密钥落盘风险。
* **排除其他项**：A 仍存在长期密钥与人工运维负担；C 极大降低安全性且 DynamoDB 不支持匿名公网 IP 放行；D 严重违背 Root 安全红线且临时 Token 很快过期会导致业务中断。
</details>

### 题 3：IAM 策略评估冲突
某开发工程师属于 `Developers` 组和 `ReadOnlyAudit` 组。`Developers` 组附加了 `AmazonS3FullAccess` 托管策略；同时，该工程师账号本身额外绑定了一条 Inline Policy，其中包含一条规则：`Effect: Deny, Action: s3:DeleteObject, Resource: arn:aws:s3:::prod-ledger/*`。此外，存储桶 `prod-ledger` 的 Bucket Policy 显式允许整个 AWS 账号执行所有 `s3:*` 操作。请问该工程师尝试删除 `prod-ledger` 桶里的文件时结果如何？
* A. 允许删除，因为 Bucket Policy 优先级高于用户 Inline Policy
* B. 允许删除，因为 `Developers` 组的托管策略赋予了 `AmazonS3FullAccess`
* C. 拒绝删除，因为 Explicit Deny（显式拒绝）永远优先于任何显式允许
* D. 取决于他在控制台中是否开启了 MFA

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**
* **解析**：无论资源策略或组策略给了多少 `Allow`，只要在评估链路的任意位置命中了一条 **Explicit Deny（显式拒绝）**，最终结果必然是 **DENY**。
* **排除其他项**：A、B 均忽略了显式拒绝一票否决铁律；D 题目中并未设置 MFA 条件判断。
</details>

### 题 4：AWS Organizations 与 SCP 陷阱
一家企业使用 AWS Organizations 管理 20 个账号，包含 1 个 Management Account 和 19 个 Member Accounts。安全团队为了控制成本，在 Organization Root 节点挂载了一条 SCP，明确 `Deny` 掉除东京（`ap-northeast-1`）和大阪（`ap-northeast-3`）之外的所有区域的资源创建权限。结果发现有一名管理员依然成功在 `us-east-1` 启动了一台昂贵的 GPU EC2 实例。最可能的原因是什么？
* A. SCP 需要 24 小时才能在全球所有区域生效
* B. 该管理员是在某成员账号内使用了 Root User 登录，SCP 无法限制成员账号的 Root User
* C. 该管理员是在 AWS Organizations 的 **Management Account（管理账号）** 中启动了该 EC2 实例
* D. SCP 只能控制 S3 和 IAM 服务，无法限制 EC2 启动

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**
* **解析**：**SCP 对 Management Account 完全无效！** 这是 AWS Organizations 防止自我锁死的机制，也是 SAA 高频陷阱。因此最佳实践是不在 Management Account 里跑业务或给日常开发者授权。
* **排除其他项**：A 错误，SCP 近乎实时生效；B 错误，SCP **可以**限制成员账号的 Root User；D 错误，SCP 可以按区域条件限制包括 EC2 在内的几乎所有服务。
</details>

### 题 5：防止权限提升（Permission Boundaries）
公司希望授权给团队 Tech Lead 在生产账号中为新微服务创建 IAM Role 的权限，但安全部门严格要求：Tech Lead 创建出来的任何 Role 都绝对不能拥有删除 RDS 数据库或修改 IAM 的权限，也不能通过创建高权限 Role 给自己提权。应采用哪种方案？
* A. 将 Tech Lead 加入一个包含 `IAMFullAccess` 的 IAM Group
* B. 使用 Permission Boundaries 定义允许的最大权限边界，并在 Tech Lead 的 IAM Policy 中添加条件，强制其创建新 Role 时必须附加该权限边界
* C. 为 Tech Lead 开启 IAM Credentials Report，每天人工审查他新建的角色
* D. 给 Tech Lead 分配一个没有绑定任何策略的 IAM Role

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：**“委托他人创建 IAM Role，同时防止权限提升（Privilege Escalation）”** 是 **IAM Permission Boundaries（权限边界）** 的教科书级经典考题！
* **排除其他项**：A 导致完全失控，可直接提权；C 是事后审计而非事前预防，不能阻止违规创建；D 毫无权限，无法完成创建 Role 的工作需求。
</details>

### 题 6：发现外部暴露资源与收紧最小权限
安全审计团队接管了一个运行 3 年的历史 AWS 账号，需要快速完成两件事：（1）立刻找出账号中是否有哪些 S3 存储桶、KMS 密钥或 IAM Role 被意外共享给了第三方外部 AWS 账号；（2）根据过去 60 天的实际运行日志，为一个权限过大的 Java 批处理角色自动生成最小权限策略。应该使用哪项 AWS 服务？
* A. AWS Trusted Advisor
* B. Amazon Inspector
* C. IAM Access Analyzer
* D. AWS Shield

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**
* **解析**：**IAM Access Analyzer** 完美同时涵盖两大核心能力：① 识别向外部实体/公网共享资源的策略风险；② 基于 CloudTrail 活动历史自动生成最小权限 IAM 策略（Policy Generation）。
* **排除其他项**：A 是通用最佳实践检查顾问，不做基于 CloudTrail 的最小权限 JSON 策略生成；B 扫描 EC2/ECR/Lambda 的软件 CVE 漏洞；D 是 DDoS 防护服务。
</details>

---

[⬅️ 上一章：00. 账号安全与基础补课](00-prep-account-and-basics.md) | [🏠 返回目录](../README.md) | [➡️ 下一章：02. VPC 虚拟私有云](02-vpc-networking.md)
