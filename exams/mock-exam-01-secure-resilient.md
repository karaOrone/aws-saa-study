[🏠 返回目录](../README.md) | [📖 考前速查表](../cheatsheets/saa-c03-comparison-tables.md) | [➡️ 模拟卷二](mock-exam-02-performance-cost.md)

# SAA-C03 全真模拟卷一：安全架构（Domain 1）+ 弹性架构（Domain 2）

> [!IMPORTANT]
> **模拟考试规则与达标线**
> - **题量与构成**：共 **30 题**（25 道单选题 + 5 道多选题），严格覆盖 SAA-C03 占比最高的两个考纲模块：**Domain 1 安全架构（30%，第 1～16 题）** 与 **Domain 2 弹性架构（26%，第 17～30 题）**。
> - **建议计时**：**60 分钟**（平均每题 2 分钟，与真实考试节奏 130 分钟 65 题完全一致）。
> - **目标分数**：**24 / 30 题以上（正确率 80%+）**。低于 22 题请务必按解析底部的章节链接回看薄弱点。
> - **做题技巧**：先圈出题干中的**约束关键词**（如「最小运维开销」「严禁公网暴露」「零数据丢失」「不可删除」「不修改代码」），再用**排除法**先干掉明显违规或高运维的选项。

---

## 第一部分：Domain 1 安全架构设计（第 1～16 题）

### 第 1 题（单选）
一家公司将基于 Spring Boot 开发的订单服务部署在 Amazon EC2 实例上，该应用需要频繁读写 Amazon S3 存储桶和 Amazon DynamoDB 表。此前开发团队将 IAM 用户的 Access Key 写入了 `application.yml` 配置文件中，但安全审计指出存在凭据泄露风险。架构师应如何以**最安全且最小运维开销**的方式解决该问题？

- A. 将 IAM Access Key 加密后存入 EC2 实例本地的环境变量中，并每月手动轮换一次
- B. 创建一个具有所需 S3 和 DynamoDB 最小权限的 IAM Role，并将其作为 Instance Profile 附加到该 EC2 实例上
- C. 为每台 EC2 实例创建一个独立的 IAM User，并开启多因素认证（MFA）以保护 API 调用
- D. 将 IAM Access Key 存储在公共 S3 存储桶中，应用启动时动态拉取到内存中使用

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`EC2 访问 S3/DynamoDB`、`避免硬编码 Access Key`、`最安全且最小运维开销`
- **解析与逐项排除**：
  - **B 正确**：AWS 黄金安全铁律——运行在 EC2、ECS、Lambda 上的应用访问其他 AWS 服务时，必须使用 **IAM Role**（挂载到 EC2 时称为 Instance Profile）。AWS SDK 会自动通过实例元数据服务（IMDSv2）获取 STS 签发的**短期临时凭证**并自动刷新，完全无需硬编码或手动轮换密钥。
  - **A 错误**：Access Key 属于长期静态凭证，哪怕放在环境变量里也存在泄露和手动轮换的运维负担，不符合 AWS 最佳实践。
  - **C 错误**：IAM User 是给「人」或外部不可信环境用的，且编程 API 调用（非控制台交互）无法靠常规 MFA 替代 Role；为每台 EC2 建 User 运维灾难。
  - **D 错误**：把密钥放到公共 S3 桶属于严重安全事故，完全背道而驰。
- **对应章节回看**：[第 1 章：AWS 全球基础设施与 IAM 权限体系](../docs/01-iam-and-global-infrastructure.md)

</details>

---

### 第 2 题（单选）
某企业需要授权一家外部第三方安全审计公司（拥有自己的独立 AWS 账号）对其主账号中的指定 S3 日志存储桶进行只读审计。为了防止「困惑代理人问题（Confused Deputy Problem）」并避免分享长期密钥，架构师应该如何配置跨账号访问？

- A. 在本企业 AWS 账号中创建一个 IAM User，将 Access Key 和 Secret Key 通过加密邮件发送给第三方公司
- B. 在本企业 AWS 账号中创建一个仅具 S3 只读权限的 IAM Role，在信任策略中指定第三方 AWS 账号并要求提供唯一的 `ExternalId`，让第三方通过 `STS:AssumeRole` 访问
- C. 将该 S3 存储桶的 ACL 设置为 `PublicRead`，并通过 Bucket Policy 限制仅允许第三方公司办公室的公网 IP 访问
- D. 将第三方公司的 AWS 账号直接加入本企业的 AWS Organizations，再通过 SCP 授予 S3 只读权限

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`第三方独立 AWS 账号`、`跨账号访问`、`防止困惑代理人（Confused Deputy）`、`避免长期密钥`
- **解析与逐项排除**：
  - **B 正确**：跨账号访问的标准答案是 **IAM Role + `STS:AssumeRole`**。当授权对象是**第三方外部账号**时，在信任策略（Trust Policy）的 Condition 中强制校验 `sts:ExternalId` 是专门防范「困惑代理人问题」的官方机制。
  - **A 错误**：分享长期 IAM User 密钥严重违反安全原则。
  - **C 错误**：绝不应为了跨账号访问把私有日志桶改成 `PublicRead`，且第三方 AWS 服务的出口 IP 并不固定。
  - **D 错误**：外部公司不可能把自己的独立账号加入你的 AWS Organizations，而且 **SCP（服务控制策略）本身不授予权限**，它只定义权限边界（护栏）。
- **对应章节回看**：[第 1 章：AWS 全球基础设施与 IAM 权限体系](../docs/01-iam-and-global-infrastructure.md)

</details>

---

### 第 3 题（单选）
一家日本金融集团使用 AWS Organizations 管理旗下 25 个子公司的 AWS 账号。合规部门规定：出于数据主权要求，任何成员账号中的任何人（**甚至包括成员账号的 Root 根用户**）都严禁在东京（`ap-northeast-1`）和大阪（`ap-northeast-3`）以外的任何区域创建 EC2 或 RDS 资源。架构师应采取哪种方案？

- A. 在每个成员账号中创建一个 IAM Permission Boundary，并附加给所有 IAM User 和 Role
- B. 在 AWS Organizations 的根或目标 OU（组织单元）上附加一条服务控制策略（SCP），通过 `Condition` 中的 `aws:RequestedRegion` 拒绝除东京和大阪以外的操作
- C. 在所有成员账号中开启 AWS Config 规则，自动检测并在发现违规区域资源时通过 Lambda 删除
- D. 修改每个成员账号中默认的管理员 IAM Policy，手动移除其他区域的创建权限

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`AWS Organizations 多账号`、`甚至限制成员账号 Root 用户`、`区域限制`
- **解析与逐项排除**：
  - **B 正确**：**SCP（Service Control Policies）** 作用于 AWS Organizations 下的所有成员账号，甚至对**成员账号的 Root 用户也生效**（仅对管理账号 Management Account 不生效），非常适合统一实施区域合规、禁止关闭 CloudTrail 等硬性护栏。
  - **A 错误**：IAM Permission Boundary 仅对附加了它的 IAM User/Role 生效，**无法限制成员账号的 Root 用户**，且逐账号配置运维成本高。
  - **C 错误**：AWS Config 属于「事后检测与补救（Detective）」，不能在创建前「事前阻止（Preventive）」。
  - **D 错误**：同样无法限制 Root 用户，且 25 个账号逐一修改极易遗漏。
- **对应章节回看**：[第 1 章：AWS 全球基础设施与 IAM 权限体系](../docs/01-iam-and-global-infrastructure.md)

</details>

---

### 第 4 题（单选）
一家在线教育平台将前端静态资源和付费课程图片托管在 Amazon S3 中，并使用 Amazon CloudFront 进行全球加速分发。安全团队要求彻底阻断用户通过 S3 存储桶 URL 直接绕过 CloudFront 访问文件，同时满足最新的 AWS 安全最佳实践。架构师应如何配置？

- A. 开启 S3 静态网站托管功能，并在 Bucket Policy 中通过 `aws:Referer` 校验请求头
- B. 为 CloudFront 分配启用源访问控制（OAC），关闭 S3 存储桶的所有公网访问（Block Public Access），并更新 S3 Bucket Policy 仅允许该 CloudFront 分配的 Service Principal 读取对象
- C. 在 S3 存储桶前部署一个 Application Load Balancer，并通过安全组仅放行 CloudFront 的 IP 段
- D. 将 S3 对象全部设为私有，每次前端请求图片时由后端 EC2 读取 S3 文件流后直接转发给 CloudFront

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`CloudFront + S3`、`禁止绕过 CloudFront 直接访问 S3`、`最新最佳实践`
- **解析与逐项排除**：
  - **B 正确**：**CloudFront OAC（Origin Access Control）** 是替代旧版 OAI 的最新官方最佳实践（支持 SSE-KMS、动态请求签名及所有区域）。配合 S3 **Block Public Access** 与限制仅允许指定 CloudFront 分配 ARN 访问的 **Bucket Policy**，即可彻底封死直连 S3 的路径。
  - **A 错误**：HTTP `Referer` 请求头极易被客户端伪造，无法提供真正的访问安全隔离，且 S3 静态网站端点不支持 OAC。
  - **C 错误**：ALB 无法直接把 S3 存储桶作为原生 Target，多此一举且架构不成立。
  - **D 错误**：让 EC2 代理转发静态文件会耗尽服务器带宽并推高流量费，完全违背静态资源直连 CloudFront + S3 的云原生架构原则。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

### 第 5 题（单选）
一家大型银行正在将其核心交易系统迁移至 AWS。由于严格的金融监管条例要求，加密密钥必须存储在**由客户独占的单租户（Single-tenant）硬件安全模块**中，且硬件必须通过 **FIPS 140-2 Level 3** 认证，同时要求 AWS 自身也无法管理或访问该硬件上的密钥。架构师应选择哪项服务？

- A. 使用 AWS KMS 并选择 AWS 托管密钥（AWS Managed Keys）
- B. 使用 AWS KMS 并导入客户自己的密钥材料（BYOK）
- C. 部署 AWS CloudHSM 集群，并通过行业标准接口（PKCS#11 / JCE）或 KMS Custom Key Store 集成
- D. 使用 Amazon S3 客户端加密（CSE），并将主密钥保存在 AWS Systems Manager Parameter Store 的 `SecureString` 中

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**C**
- **题干秒杀关键词**：`单租户独占硬件（Single-tenant）`、`FIPS 140-2 Level 3`、`客户完全掌控密钥`
- **解析与逐项排除**：
  - **C 正确**：**AWS CloudHSM** 提供运行在客户 VPC 内的**单租户独占硬件安全模块**，满足 FIPS 140-2 Level 3 认证，客户对密钥拥有完全控制权，AWS 无法查看或提取密钥。
  - **A 和 B 错误**：**AWS KMS** 是多租户托管服务（虽然底层硬件经 FIPS 认证，但属于共享多租户 HSM，不满足「单租户独占硬件」要求；即便导入密钥材料，其运行环境仍是多租户 KMS，除非关联到 CloudHSM Custom Key Store）。
  - **D 错误**：Parameter Store `SecureString` 底层仍然依赖多租户的 AWS KMS，不符合单租户硬件合规条款。
- **对应章节回看**：[第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

### 第 6 题（单选）
某 Java 微服务架构使用 Amazon RDS for PostgreSQL 作为核心数据库。公司安全规范要求：数据库密码严禁明文保存在配置文件中，并且必须**每 30 天自动无停机轮换一次**，同时希望尽量减少自定义代码和运维负担。架构师应如何设计？

- A. 将数据库密码保存在 AWS Systems Manager Parameter Store 标准层，开启内置自动轮换功能
- B. 将数据库凭据存储在 AWS Secrets Manager 中，启用针对 Amazon RDS 的原生自动轮换（30 天周期），应用通过 AWS SDK 动态读取凭据
- C. 将数据库密码使用 KMS 加密后写入 Git 仓库，并设置 EventBridge 定时规则每月提醒 DBA 手动修改密码
- D. 开启 RDS IAM 数据库认证，并由 AWS KMS 每 30 天自动修改一次 PostgreSQL 管理员密码

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`RDS 数据库密码`、`每 30 天自动轮换`、`最小代码与运维负担`
- **解析与逐项排除**：
  - **B 正确**：**AWS Secrets Manager** 最核心的考纲杀手锏就是**原生支持 RDS / Aurora / DocumentDB / Redshift 凭据自动轮换**（底层托管 Lambda 函数完成双用户或单用户平滑轮换），无需自己手写轮换逻辑。
  - **A 错误**：SSM Parameter Store **不具备开箱即用的内置自动轮换功能**（若要用它实现轮换，必须自己编写并维护 Lambda + EventBridge，运维开销更大，这是 SAA-C03 高频对比陷阱！）。
  - **C 错误**：手动改密码不仅违背「自动轮换」，把密文塞进 Git 也不是云原生凭据管理方式。
  - **D 错误**：RDS IAM 认证使用的是 15 分钟有效期的临时 Token，且 KMS 根本不能去修改 PostgreSQL 的管理员密码。
- **对应章节回看**：[第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

### 第 7 题（单选）
某电商网站部署在公有子网的 ALB 后方。安全运维人员通过访问日志发现，一个恶意公网 IP 段 `198.51.100.0/24` 正在持续向 Web 层所在的公有子网发起端口扫描与异常探测，要求**立刻在 VPC 网络层明确拒绝（Explicit Deny）**该 IP 段的所有入站流量，且不额外购买付费安全服务。架构师应该修改哪个组件？

- A. 在 ALB 和 EC2 关联的 Security Group 中添加一条针对 `198.51.100.0/24` 的 Deny 入站规则
- B. 在公有子网关联的 Network ACL（NACL）中添加一条编号最小（如规则号 `50`）的入站 `DENY` 规则拦截 `198.51.100.0/24`
- C. 在公有子网的 Route Table 中为 `198.51.100.0/24` 添加一条指向 Internet Gateway 的黑洞路由
- D. 修改该 VPC 的 DHCP Options Set，禁止分配与 `198.51.100.0/24` 相关的域名解析

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`立刻明确拒绝（Explicit Deny）特定恶意 IP 段`、`VPC 网络层`、`不额外付费`
- **解析与逐项排除**：
  - **B 正确**：**Network ACL（NACL）** 作用在子网边界，同时支持 `ALLOW` 和 `DENY` 规则，且**按规则编号从小到大顺序匹配**。因此添加一条编号小于现有 `ALLOW` 规则（如 `50` 排在默认 `100` 之前）的 `DENY` 规则，即可立刻免费拦截恶意 IP 段。
  - **A 错误**：**Security Group（安全组）只支持 ALLOW 规则，不支持 DENY 规则！** 这是 SAA-C03 必考第一大网络陷阱。
  - **C 错误**：路由表无法为入站外部源 IP 单独设置「指向 IGW 的黑洞路由」，路由表只根据**目标 IP** 转发流量。
  - **D 错误**：DHCP Options Set 用于配置 VPC 内部的 DNS 服务器和域名，与拦截恶意入站 IP 毫无关系。
- **对应章节回看**：[第 2 章：VPC 虚拟私有云与网络架构全解](../docs/02-vpc-networking.md)

</details>

---

### 第 8 题（单选）
一家数据分析公司在私有子网中运行了数百台 EC2 计算节点，每天需要从同区域的 Amazon S3 存储桶中拉取数十 TB 的原始日志文件进行处理。目前这些 EC2 通过公有子网中的 NAT Gateway 访问 S3，导致每月产生高额的 NAT Gateway 数据处理费，且安全团队要求流量**绝对不能经过公共互联网**。架构师应如何改造？

- A. 为该 VPC 创建一个指向 Amazon S3 的 Gateway VPC Endpoint，并在私有子网的路由表中添加路由条目
- B. 将这批 EC2 实例全部迁移到公有子网，并分配公网 IP 以绕过 NAT Gateway
- C. 创建一个指向 Amazon S3 的 Interface VPC Endpoint（AWS PrivateLink），并在私有子网中启用私有 DNS
- D. 在私有子网中再部署一台自建的开源 Squid 代理服务器来替代 NAT Gateway

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A**
- **题干秒杀关键词**：`私有子网 EC2 访问同区域 S3`、`消除 NAT 费用`、`不走公网`
- **解析与逐项排除**：
  - **A 正确**：**Gateway VPC Endpoint** 专门支持 **Amazon S3** 和 **DynamoDB** 两个服务，通过修改子网路由表将流量留在 AWS 骨干私网内，**完全免费（零小时费、零数据处理费）**！同时彻底消除安全顾虑和巨额 NAT 流量费。
  - **B 错误**：将计算节点暴露在公有子网严重违反安全隔离原则，且流量仍走互联网端点。
  - **C 错误**：虽然 S3 现在也支持 Interface Endpoint，但 Interface Endpoint 需要按每小时 + 每 GB 数据处理费计费（通常用于跨区域或本地机房经 VPN/DX 访问 S3）；对于同 VPC 内访问 S3，**免费的 Gateway Endpoint 是成本与架构的最优解**。
  - **D 错误**：自建 Squid 代理依然走互联网，且增加了 EC2 费用、单点故障风险和运维负担。
- **对应章节回看**：[第 2 章：VPC 虚拟私有云与网络架构全解](../docs/02-vpc-networking.md)

</details>

---

### 第 9 题（单选）
一家 SaaS 供应商在自己的 VPC（CIDR 为 `10.0.0.0/16`）中运行了一套支付风控 API 服务，需要以纯私网方式开放给 50 家企业客户的 AWS VPC 调用。部分客户的 VPC CIDR 恰好也是 `10.0.0.0/16`（存在网段重叠），且供应商只希望暴露这一个 API 端口，绝不希望客户能访问自己 VPC 里的其他内部服务器。架构师应选用哪种网络连接方案？

- A. 在供应商 VPC 与每家客户 VPC 之间建立 VPC Peering 连接
- B. 使用 AWS Transit Gateway 将供应商 VPC 和 50 家客户 VPC 全部互联
- C. 将风控 API 部署在 Network Load Balancer（NLB）后方，创建 VPC Endpoint Service（AWS PrivateLink），让客户在各自 VPC 中创建 Interface Endpoint 连接
- D. 为每家客户建立一条 AWS Site-to-Site VPN 连接并配置静态路由

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**C**
- **题干秒杀关键词**：`向数十家客户 VPC 暴露单一私网服务`、`CIDR 网段重叠`、`只暴露单服务不打通整个 VPC`
- **解析与逐项排除**：
  - **C 正确**：**AWS PrivateLink（NLB + Endpoint Service + Interface Endpoint）** 专为 SaaS 跨 VPC/跨账号单向暴露服务而设计。它不需要双方 CIDR 不重叠，也不打通整个网络，只把指定 NLB 端口安全地映射为客户 VPC 里的一个私有弹性网卡（ENI）。
  - **A 错误**：**VPC Peering 不支持 CIDR 网段重叠**，而且连接 50 个 VPC 会形成网状路由管理灾难，默认易暴露过大网络范围。
  - **B 错误**：Transit Gateway 同样难以直接解决 50 个重叠 CIDR 的互通问题，且它是三层全网互联组件，而非单向暴露某个 API 的最小权限工具。
  - **D 错误**：跨 AWS VPC 使用 VPN 不仅多此一举、成本高，且同样面临 CIDR 重叠和路由复杂度问题。
- **对应章节回看**：[第 2 章：VPC 虚拟私有云与网络架构全解](../docs/02-vpc-networking.md)

</details>

---

### 第 10 题（单选）
一家面向日本消费者的在线票务网站使用 Amazon CloudFront 分发前端与 API 请求。近期抢票期间，站点频繁遭受**针对搜索接口的 SQL 注入探测**、**跨站脚本（XSS）攻击**，以及来自海外特定非业务国家的恶意爬虫高频刷接口。架构师应以最小运维开销启用哪项服务进行防护？

- A. 在 VPC 公有子网配置更严格的 Network ACL 规则过滤恶意 SQL 语句
- B. 启用 AWS WAF 并将其 Web ACL 关联到 CloudFront 分配，配置 AWS 托管核心规则集（防 SQLi/XSS）、速率限制规则（Rate-based Rule）与地理匹配拦截规则
- C. 仅依赖免费默认开启的 AWS Shield Standard 拦截 SQL 注入和爬虫高频请求
- D. 开启 Amazon Inspector 实时阻断来自海外的恶意 HTTP 请求

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`SQL 注入 / XSS`、`HTTP 高频刷接口（限流）`、`地理国家拦截`、`CloudFront`
- **解析与逐项排除**：
  - **B 正确**：**AWS WAF** 工作在 **第 7 层（HTTP/HTTPS 应用层）**，可直接挂载在 CloudFront、ALB、API Gateway 或 AppSync 上，原生提供 SQLi/XSS 托管规则、按 IP 速率限制（Rate-based Rule）以及 Geo-blocking 国家封禁。
  - **A 错误**：NACL 工作在网络层/传输层（第 3/4 层），只认 IP 和端口，根本看不懂 HTTP 报文里的 SQL 注入或 XSS 内容。
  - **C 错误**：**AWS Shield Standard** 防的是第 3/4 层 DDoS 攻击（如 SYN Flood、UDP 反射），**无法防御第 7 层 SQL 注入和 XSS**。
  - **D 错误**：Amazon Inspector 是漏洞扫描工具（扫描 EC2/ECR/Lambda 的 CVE 漏洞），不是在线 HTTP 流量拦截防火墙。
- **对应章节回看**：[第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

### 第 11 题（单选）
某跨国医疗科技公司在多个 Amazon S3 存储桶中存储了数百万份由合作医院上传的客户档案与表格。近期公司担心业务人员误将包含个人身份信息（PII，如社保号、信用卡号、姓名地址）的敏感数据存入了未受严密保护的存储桶，需要一种**自动化、托管式方案**来持续扫描 S3 对象并生成敏感数据告警。架构师应推荐哪项服务？

- A. Amazon GuardDuty
- B. Amazon Macie
- C. Amazon Inspector
- D. AWS Trusted Advisor

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`S3 存储桶`、`自动识别 PII / 信用卡号 / 敏感个人数据`
- **解析与逐项排除**：
  - **B 正确**：看到题干里出现 **`S3 + PII（个人敏感信息）/ 信用卡号 / 隐私合规发现`**，毫不犹豫秒选 **Amazon Macie**！它使用机器学习和模式匹配自动发现并分类 S3 中的敏感数据。
  - **A 错误**：**Amazon GuardDuty** 是威胁检测服务，分析 CloudTrail、VPC Flow Logs、DNS 日志等来发现黑客入侵、挖矿、异常 API 调用，但不解析 S3 文件内部的 PII 敏感内容。
  - **C 错误**：**Amazon Inspector** 扫描的是软件漏洞（CVE）与 EC2 网络暴露风险，不识别 S3 中的 PII。
  - **D 错误**：**AWS Trusted Advisor** 检查账号最佳实践（如是否开了公网桶、闲置资源、成本优化等），不会读取文件内容识别 PII。
- **对应章节回看**：[第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

### 第 12 题（单选）
一家互联网公司的安全团队希望在不往 EC2 安装任何客户端代理（Agentless）的前提下，持续监控整个 AWS 账号是否存在以下异常威胁：EC2 实例被植入加密货币挖矿木马并与已知恶意域名通信、IAM 凭证在异常国家被盗用发起 API 调用、以及针对主机的端口探测行为。架构师应启用哪项服务？

- A. Amazon GuardDuty
- B. AWS CloudTrail Insights 配合手动编写正则查询日志
- C. Amazon Macie
- D. AWS Shield Advanced

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A**
- **题干秒杀关键词**：`不装 Agent`、`加密货币挖矿 / 恶意域名通信`、`异常 API 威胁检测`
- **解析与逐项排除**：
  - **A 正确**：**Amazon GuardDuty** 是开箱即用的智能威胁检测服务，无需部署任何软件代理，自动在后台分析 **VPC Flow Logs、DNS 查询日志、CloudTrail 事件**（以及可选的 S3/EKS/RDS/Malware 保护），精准识别挖矿、C2 远控通信、凭证窃取等恶意行为。
  - **B 错误**：手动写正则分析原始日志不仅运维负担重，也没有内置威胁情报库识别已知恶意域名和挖矿池 IP。
  - **C 错误**：Macie 只管 S3 中的 PII 敏感信息识别。
  - **D 错误**：Shield Advanced 专注于大规模 DDoS 攻击缓解与 24/7 响应团队支持，不负责账号级入侵与挖矿检测。
- **对应章节回看**：[第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

### 第 13 题（单选）
一家金融科技公司的后端 Java 应用全部部署在私有子网的 Amazon EC2 实例上。安全审计要求：全面移除所有公网堡垒机（Bastion Host），**彻底关闭所有安全组的 TCP 22（SSH）入站端口**，不再维护任何 SSH `.pem` 私钥文件，但运维工程师仍需能在紧急排障时安全进入实例终端，并将所有执行过的命令自动记录到 CloudWatch Logs 或 S3 以便审计。架构师应实施哪种方案？

- A. 为私有子网 EC2 分配临时 Elastic IP，排障时通过 AWS CLI 动态放行运维人员 IP 的 22 端口
- B. 在 EC2 实例上安装 SSM Agent 并绑定包含 `AmazonSSMManagedInstanceCore` 策略的 IAM Role，使用 AWS Systems Manager Session Manager 建立交互式会话并开启日志审计
- C. 使用 EC2 Instance Connect 通过公网直接免密 SSH 登录私有子网中的实例
- D. 部署 AWS Site-to-Site VPN 后，通过固定公共 SSH 密钥文件登录每台 EC2 实例

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`移除堡垒机`、`关闭 SSH 22 端口`、`无需 .pem 密钥`、`操作命令审计记录`
- **解析与逐项排除**：
  - **B 正确**：**AWS Systems Manager Session Manager** 是现代云原生的「零堡垒机、零开放入站端口、零 SSH 密钥」登录方案。只需要 EC2 装有 SSM Agent（Amazon Linux 2/2023 默认预装）、绑定 IAM Role，且能出站连通 SSM 端点（经 NAT 或 VPC Interface Endpoint），即可通过浏览器或 CLI 安全接入，并原生支持把完整终端操作记录写入 S3 / CloudWatch Logs。
  - **A 错误**：分配公网 IP 并开放 22 端口直接违背「彻底关闭 22 端口」的要求。
  - **C 错误**：传统 EC2 Instance Connect 需要公网 IP 且依赖 22 端口入站（即便用新出的 EC2 Instance Connect Endpoint，也仍依赖 SSH 协议且不原生提供 Session Manager 级别的完整命令行审计回放）。
  - **D 错误**：题干明确要求关闭 22 端口且不再维护共享 SSH 密钥。
- **对应章节回看**：[第 2 章：VPC 虚拟私有云与网络架构全解](../docs/02-vpc-networking.md)

</details>

---

### 第 14 题（多选，选两项）
一家创业公司正在开发一款面向数百万终端用户的移动端照片分享 App。需求如下：
1. 支持用户通过手机号/邮箱注册登录，或直接通过 Google / Apple 账号社交登录；
2. 登录成功后，App 需要获取**临时的最小权限 AWS 凭证**，允许用户端直接将照片上传到 Amazon S3 存储桶中属于该用户自己的前缀目录（如 `s3://my-app-bucket/uploads/<user-id>/`），避免大文件流经后端服务器。

架构师应组合使用以下哪**两项**服务组件？（请选择两项）

- A. Amazon Cognito User Pools（用户池），用于处理用户注册、登录及第三方社交身份联合认证
- B. Amazon Cognito Identity Pools（身份池 / 联合身份），用于将认证后的用户令牌换取临时 AWS IAM 凭证
- C. AWS IAM Identity Center（原 AWS SSO），为数百万移动端终端用户创建企业员工目录
- D. 为每一位新注册的 App 用户自动创建一个独立的 AWS IAM User 并下发 Access Key 到手机客户端
- E. AWS Directory Service（Managed Microsoft AD），管理数百万 C 端消费者的社交登录

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A、B**
- **题干秒杀关键词**：`数百万 C 端移动用户注册与社交登录` + `获取临时 AWS 凭证直传 S3`
- **解析与逐项排除**：
  - **A 正确**：**Cognito User Pools** 负责 **Authentication（身份认证——你是谁）**，支持邮箱密码注册、MFA 及 Google/Apple/Facebook 社交登录，签发 JWT 令牌。
  - **B 正确**：**Cognito Identity Pools** 负责 **Authorization（AWS 资源授权——你能访问什么 AWS 服务）**，通过与 STS 交互把用户的身份令牌兑换为临时的 IAM Role 凭证，再通过策略变量 `${cognito-identity.amazonaws.com:sub}` 限制用户只能访问自己的 S3 目录。
  - **C 错误**：IAM Identity Center 面向**企业内部员工**统一登录多个 AWS 账号和企业 SaaS 应用，不是给数百万 C 端消费者用的。
  - **D 错误**：AWS 单个账号默认 IAM User 上限仅 5,000 个，且给终端用户建 IAM User 下发静态 Key 是灾难级反模式。
  - **E 错误**：Managed Microsoft AD 用于企业 Windows 域控，绝不适合大规模 C 端社交登录。
- **对应章节回看**：[第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

### 第 15 题（多选，选两项）
一家日本证券公司需要将客户每日的交易对账单 PDF 归档至 Amazon S3。根据金融厅（FSA）的 WORM（一次写入、多次读取）合规规定：**文件一旦写入，在未来 7 年内绝对不允许被任何人篡改、覆盖或删除——即便是 AWS 账号的 Root 根用户也无法提前删除或缩短保留期限**。为满足该合规要求，架构师必须启用以下哪**两项** S3 配置？（请选择两项）

- A. 在目标 S3 存储桶上启用 S3 版本控制（Versioning）
- B. 配置 S3 Object Lock 并选择 **合规模式（Compliance Mode）**，设置 7 年保留期
- C. 配置 S3 Object Lock 并选择 **治理模式（Governance Mode）**，设置 7 年保留期
- D. 在 S3 存储桶上开启 MFA Delete，并仅授予 Root 账户删除权限
- E. 使用 S3 Bucket Policy 拒绝所有 IAM 用户的 `s3:DeleteObject` 操作

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A、B**
- **题干秒杀关键词**：`WORM 一次写入不可篡改`、`7 年内连 Root 根用户也不能删除或缩短保留期`
- **解析与逐项排除**：
  - **A 正确**：启用 S3 Object Lock 的**硬性前置条件**就是必须开启 **S3 Versioning（版本控制）**（创建开启 Object Lock 的桶时会自动要求并锁定版本控制）。
  - **B 正确**：S3 Object Lock 的 **Compliance Mode（合规模式）** 保证在保留期内，包括 **AWS Root 用户**在内的任何人都无法删除受保护对象版本或缩短保留期，完美契合金融 WORM 法规。
  - **C 错误**：**Governance Mode（治理模式）** 允许拥有特定 IAM 权限（`s3:BypassGovernanceRetention`）的管理员或 Root 用户覆盖或提前删除对象，不满足「连 Root 都不能删」的刚性要求。
  - **D 错误**：MFA Delete 只是删除时需要多输一次 MFA 验证码，Root 用户手持 MFA 依然能删掉文件。
  - **E 错误**：Root 用户拥有修改和删除 Bucket Policy 的最高权限，单纯靠 Bucket Policy 无法锁死 Root 用户。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

### 第 16 题（多选，选两项）
一家软件企业在 Amazon EC2 实例（运行 Java 微服务）和 Amazon ECR（存储 Docker 镜像）中部署了生产环境。安全团队要求建立一套**自动化的持续漏洞管理闭环**：
1. 持续自动扫描 EC2 操作系统软件包与 ECR 容器镜像中的已知 CVE 安全漏洞并给出风险评分；
2. 定期在维护窗口内自动为数百台 EC2 实例批量打上最新的安全补丁，且全程无需手动 SSH 登录。

架构师应选择以下哪**两项**托管服务？（请选择两项）

- A. 启用 Amazon Inspector，自动持续扫描 EC2 实例和 ECR 镜像中的软件 CVE 漏洞与网络暴露风险
- B. 使用 AWS Systems Manager Patch Manager，定义补丁基线（Patch Baseline）并在维护窗口自动批量更新 EC2
- C. 启用 Amazon Macie 持续扫描 EC2 磁盘和 ECR 镜像中的已知 CVE 软件漏洞
- D. 启用 AWS Shield Standard 自动为存在漏洞的操作系统内核打补丁
- E. 使用 AWS CloudTrail 监控操作系统漏洞并自动重启 EC2 执行 `yum update`

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A、B**
- **题干秒杀关键词**：`自动扫描 EC2 / ECR 的 CVE 漏洞` + `维护窗口自动批量打安全补丁`
- **解析与逐项排除**：
  - **A 正确**：**Amazon Inspector** 专门负责持续自动扫描 **EC2 实例、ECR 容器镜像和 Lambda 函数**中的软件 CVE 漏洞及非预期网络暴露，并输出优先级风险评分。
  - **B 正确**：**AWS Systems Manager Patch Manager** 专门用于按补丁基线（Patch Baseline）与维护窗口（Maintenance Windows）无接触批量为 Linux/Windows EC2 打安全补丁。
  - **C 错误**：Macie 只扫描 S3 中的敏感数据（PII），不管操作系统和镜像 CVE 漏洞。
  - **D 错误**：Shield Standard 是免费 DDoS 防护，无法给操作系统打补丁。
  - **E 错误**：CloudTrail 仅记录 AWS 账号 API 调用审计日志，不检测操作系统内部漏洞也不执行补丁更新。
- **对应章节回看**：[第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

## 第二部分：Domain 2 弹性架构设计（第 17～30 题）

### 第 17 题（单选）
某电商平台将 Spring Boot Web 应用部署在单台大规格 EC2 实例上，用户登录 Session 信息直接保存在本地 JVM 内存中。大促期间一旦流量激增或该可用区（AZ）出现硬件故障，整个网站就会宕机且用户全部掉线。为了实现**跨可用区高可用、自动弹性扩容且用户不掉线**，架构师应如何重构？

- A. 保持本地 JVM 内存存储 Session，在前端加上 Network Load Balancer 并将 EC2 升级为更大规格的实例
- B. 将用户 Session 外置存储到 Amazon ElastiCache for Redis（或 DynamoDB）使应用无状态化，将 EC2 放入跨至少 2 个 AZ 的 Auto Scaling Group，并在前端挂载跨多 AZ 的 Application Load Balancer
- C. 在两个可用区中各手动启动一台大规格 EC2，开启 ALB 的粘性会话（Sticky Sessions），不迁移本地 Session
- D. 将该 EC2 制作成 AMI 镜像，当 CloudWatch 检测到 EC2 宕机时通过脚本在另一个 AZ 启动新实例

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`本地 JVM Session`、`跨 AZ 高可用`、`自动弹性扩容`、`用户不掉线`
- **解析与逐项排除**：
  - **B 正确**：高可用弹性 Web 架构的经典铁三角：**无状态化（Session 外置到 Redis/DynamoDB）+ 多 AZ Auto Scaling Group（自愈与水平扩容）+ 多 AZ Application Load Balancer（流量分发与健康检查）**。即便某个 AZ 彻底故障或缩容销毁旧节点，用户请求切到健康节点后 Session 依然在 Redis 中，体验无缝。
  - **A 错误**：垂直扩容（换大机器）无法解决单台机器/单 AZ 的单点故障（SPOF）。
  - **C 错误**：Sticky Sessions 只是把同一用户固定转发到同一台 EC2；一旦那台 EC2 或其所在 AZ 宕机，本地 JVM 里的 Session 照样丢失，用户被迫重新登录！
  - **D 错误**：故障发生后再靠脚本冷启动新 EC2 会造成数分钟停机且本地内存 Session 已丢失，且无法自动应对并发流量激增。
- **对应章节回看**：[第 3 章：EC2 计费选型、负载均衡 ELB 与弹性伸缩 ASG](../docs/03-ec2-elb-asg.md)

</details>

---

### 第 18 题（多选，选两项）
一家快速成长的 SaaS 企业使用单可用区部署的 Amazon RDS for MySQL 实例。近期出现两个严峻问题：
1. 上周因底层存储故障导致数据库中断了 25 分钟，业务要求未来必须支持**自动跨可用区故障转移（约 60 秒内恢复）且零数据丢失**；
2. 财务与运营团队每天白天都会运行大量复杂的 BI 统计只读查询，严重拖慢了线上核心交易接口的响应速度。

架构师应采取以下哪**两项**改进措施？（请选择两项）

- A. 为该 RDS for MySQL 实例开启 **Multi-AZ（多可用区）** 部署，实现同步复制与自动故障转移
- B. 创建一个或多个 **RDS Read Replica（只读副本）**，将 BI 报表分析查询的连接端点指向只读副本
- C. 仅开启 RDS Multi-AZ 部署，并将 BI 报表查询直接路由到位于另一个 AZ 的 Standby 备用节点以分担负载
- D. 仅创建一个 RDS Read Replica，并依靠它自动完成主库宕机后的无缝 DNS 自动故障转移
- E. 开启 RDS 每日自动快照备份以替代多可用区实时同步

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A、B**
- **题干秒杀关键词**：`自动故障转移 + 零数据丢失`（高可用） + `分流 BI 重度只读查询`（读扩展）
- **解析与逐项排除**：
  - **A 正确**：**RDS Multi-AZ** 使用底层**同步复制（Synchronous Replication）**维护一个备用实例（Standby），主库故障时自动在约 60 秒内切换 DNS CNAME 指向备库，实现近零数据丢失（RPO = 0）的高可用。
  - **B 正确**：**RDS Read Replica** 使用**异步复制**，提供独立读端点，专门用于分流报表/读多写少流量，保护主库交易性能。
  - **C 错误**：**SAA-C03 第一大数据库陷阱！** 传统 RDS Multi-AZ 的 Standby 备用节点处于隐藏热备状态，**无法直接对外提供只读查询流量**（只有 RDS Multi-AZ DB Cluster 或 Aurora 的读取器节点才能同时兼顾读流量与故障转移；对标准 RDS Multi-AZ 实例而言绝对不能读 Standby）。
  - **D 错误**：Read Replica 是异步复制（可能丢少量数据），且**不会自动故障转移**，需要人工手动执行 Promote 操作并修改应用连接端点。
  - **E 错误**：每日快照最多会导致丢失 24 小时数据，且恢复耗时漫长，达不到 60 秒自动恢复的要求。
- **对应章节回看**：[第 5 章：数据库全景（RDS / Aurora / DynamoDB / ElastiCache）](../docs/05-databases-and-caching.md)

</details>

---

### 第 19 题（单选）
一家全球化金融支付平台使用 Amazon Aurora MySQL 存储核心账本数据，主业务部署在东京区域（`ap-northeast-1`）。为满足国际化扩展与严格灾备合规要求，需要满足以下全部指标：
- 在欧洲（`eu-west-1`）为用户提供本地低延迟只读访问；
- 跨区域数据复制延迟通常**低于 1 秒**；
- 一旦东京整个区域发生灾难性中断，能在 **1 分钟以内**将欧洲区域提升为新的主写入库（RTO < 1 分钟，RPO 约 1 秒）。

架构师应选择哪种数据库架构？

- A. 在东京区域配置标准 RDS for MySQL，并在欧洲区域创建一个跨区域 RDS Read Replica
- B. 部署 Amazon Aurora Global Database，以东京作为主区域，欧洲作为辅助区域（Secondary Region）
- C. 使用 AWS DMS 将东京的 Aurora 数据持续同步到欧洲的独立 RDS 实例中
- D. 配置每小时一次的 Aurora 自动跨区域快照复制到欧洲区域

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`Aurora`、`跨区域复制 < 1 秒`、`异地本地低延迟读`、`跨区域 RTO < 1 分钟`
- **解析与逐项排除**：
  - **B 正确**：**Amazon Aurora Global Database** 底层采用专属存储级物理复制（几乎不消耗数据库计算 CPU），实现典型的 **< 1 秒跨区域复制延迟**（RPO ~ 1 秒），最多支持 5 个辅助区域提供本地低延迟读，发生区域级灾难时可在 **< 1 分钟内**将辅助区域提升为完整读写主库（RTO < 1 分钟）。
  - **A 错误**：标准 RDS 跨区域 Read Replica 依赖数据库引擎逻辑 Binlog 异步复制，延迟可能达数秒甚至数分钟，且提升（Promote）耗时往往需要数分钟，达不到 < 1 分钟 RTO。
  - **C 错误**：DMS 更适合异构/一次性或分析同步迁移，运维复杂且难以保证亚秒级稳定复制和 1 分钟内切换。
  - **D 错误**：每小时快照的 RPO 高达 1 小时，完全不达标。
- **对应章节回看**：[第 5 章：数据库全景（RDS / Aurora / DynamoDB / ElastiCache）](../docs/05-databases-and-caching.md)

</details>

---

### 第 20 题（单选）
一家电商公司的订单扣款微服务与库存扣减微服务之间采用异步消息解耦。业务有两项铁律：
1. 同一个用户发起的「下单 → 支付 → 取消」事件必须**严格按照发送顺序处理，且绝不能重复扣款**（精确一次处理）；
2. 若某条异常订单消息连续消费失败 3 次，必须自动将其移出主队列进行隔离分析，避免阻塞后续正常订单。

架构师应如何配置消息队列？

- A. 使用 Amazon SQS Standard 队列并开启内容去重，配合 CloudWatch 告警人工删除坏消息
- B. 使用 Amazon SQS FIFO 队列（配置 `MessageGroupId` 区分不同用户订单并开启去重），并关联一个 **SQS FIFO 死信队列（DLQ）**，在 Redrive Policy 中设置 `maxReceiveCount = 3`
- C. 使用 Amazon SQS FIFO 队列，并关联一个更便宜的 Amazon SQS Standard 队列作为死信队列（DLQ）
- D. 使用 Amazon SNS Standard 主题直接推送给库存服务，并依靠 HTTP 重试保证严格顺序

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`严格顺序 + 精确一次（不重复）`、`失败 3 次自动隔离异常消息`
- **解析与逐项排除**：
  - **B 正确**：看到 **`严格顺序（Strict Ordering）+ 精确一次（Exactly-Once）`**，秒选 **Amazon SQS FIFO 队列**（通过 `MessageGroupId` 保证同组有序，通过 `MessageDeduplicationId` 或基于内容的去重保证 5 分钟窗口内去重）。同时，将连续失败超过 3 次的「毒丸消息」隔离需要使用 **死信队列（DLQ）**，且 **FIFO 队列的 DLQ 也必须是 FIFO 队列**！
  - **A 错误**：SQS Standard 队列只提供「至少一次（At-Least-Once，可能重复）」和「尽力而为的排序（Best-Effort Ordering，可能乱序）」。
  - **C 错误**：**经典考场陷阱！** SQS 明确规定：FIFO 源队列的 DLQ **必须同为 FIFO 队列**，Standard 源队列的 DLQ 必须同为 Standard 队列，不可混搭。
  - **D 错误**：SNS Standard 无法保证严格顺序，且本身不是持久化缓冲队列，下游宕机时容易丢失消息。
- **对应章节回看**：[第 6 章：Route 53、CloudFront 与微服务解耦（SQS / SNS / EventBridge）](../docs/06-dns-cdn-and-decoupling.md)

</details>

---

### 第 21 题（单选）
一家零售平台的订单服务在用户完成支付后，需要同时通知 3 个彼此独立的下游微服务：**物流发货服务**、**积分奖励服务**和**实时财务对账服务**。未来可能还会接入第 4、第 5 个新服务。架构要求：
- 订单服务只需发送一次事件，无需关心下游有多少个消费者；
- 若积分服务临时维护宕机 1 小时，恢复后仍必须能补齐处理这 1 小时内的全部订单，且不能影响物流和财务服务的正常实时处理。

哪种架构模式最符合需求？

- A. 订单服务将消息发送到一个 Amazon SQS 队列，让 3 个下游微服务共同轮询消费同一个队列
- B. 采用 **SNS + SQS 扇出（Fan-out）模式**：订单服务将事件发布到一个 Amazon SNS 主题，为每个下游微服务分别创建一个独立的 Amazon SQS 队列并订阅该 SNS 主题
- C. 订单服务通过同步 REST API 依次调用 3 个微服务的接口，遇到超时则直接回滚订单支付
- D. 将订单数据写入 Amazon ElastiCache Redis 的普通键值中，让 3 个微服务每秒轮询覆盖读取

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`一对多独立消费`、`各自按节奏处理、宕机不丢消息且互不影响`、`易扩展新消费者`
- **解析与逐项排除**：
  - **B 正确**：**SNS + SQS Fan-out（扇出模式）** 是 SAA-C03 高频必考架构！SNS 负责一对多广播推送（新增第 4 个服务只需加一个订阅，订单服务零改动），每个下游独占一个 SQS 队列作为持久化缓冲（某个服务宕机 1 小时，消息稳稳躺在它自己的 SQS 里，恢复后再慢慢消费，完全不拖累其他服务）。
  - **A 错误**：SQS 是点对点竞争消费模型——同一条消息被物流服务消费并删除后，积分服务和财务服务就再也读不到了！
  - **C 错误**：同步串行调用造成紧耦合，任一下游宕机都会导致主下单链路雪崩失败。
  - **D 错误**：Redis 普通键值既不适合做可靠持久化消息广播，轮询也极易漏读或重复读。
- **对应章节回看**：[第 6 章：Route 53、CloudFront 与微服务解耦（SQS / SNS / EventBridge）](../docs/06-dns-cdn-and-decoupling.md)

</details>

---

### 第 22 题（单选）
某企业官网的主站部署在东京区域（`ap-northeast-1`）的 Application Load Balancer 后方。为了提升用户体验，架构师在 Amazon S3 中部署了一个静态维护公告页面作为备用站点。要求平时 100% 的流量都访问东京主站，仅当东京主站连续健康检查失败时，自动将所有用户流量无缝切换到 S3 静态公告页。应该使用 Amazon Route 53 的哪种路由策略？

- A. 加权路由（Weighted Routing）
- B. 故障转移路由（Failover Routing），将东京 ALB 设为主记录（Primary）并关联 Route 53 健康检查，将 S3 静态网站设为备用记录（Secondary）
- C. 延迟路由（Latency-Based Routing）
- D. 多值应答路由（Multivalue Answer Routing）

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`平时 100% 走主站`、`主站健康检查失败时自动切备用静态页`（主备 Active-Passive）
- **解析与逐项排除**：
  - **B 正确**：**主备切换（Active-Passive）** 场景直接秒选 **Route 53 Failover Routing（故障转移路由）**。Primary 记录绑定 Health Check（或开启 `Evaluate Target Health`），健康时 100% 返回主站；失联时自动返回 Secondary 指向的 S3 静态维护页。
  - **A 错误**：加权路由用于按比例拆分流量（如 90% / 10% 做灰度发布或 A/B 测试），不是主备故障转移。
  - **C 错误**：延迟路由根据用户到各个 AWS 区域的网络延迟就近分配，适用于多区域 Active-Active 架构。
  - **D 错误**：多值应答会同时返回最多 8 条健康记录的 IP 做简单客户端负载，不支持 S3/ALB Alias 之间的主备切换语义。
- **对应章节回看**：[第 6 章：Route 53、CloudFront 与微服务解耦（SQS / SNS / EventBridge）](../docs/06-dns-cdn-and-decoupling.md)

</details>

---

### 第 23 题（单选）
一家跨境 SaaS 应用在东京（`ap-northeast-1`）和美东（`us-east-1`）两个区域分别部署了完整的 ALB + ECS 应用集群。公司希望用户访问裸域名（Zone Apex，如 `https://example.jp`）时，能够自动被解析到**对其网络延迟最低**的 AWS 区域，且不能因为 ALB 底层 IP 动态变化而失效。架构师应在 Route 53 中如何配置？

- A. 为裸域名 `example.jp` 创建两条 CNAME 记录分别指向两个区域的 ALB DNS 名称，并选择延迟路由
- B. 为裸域名 `example.jp` 创建两条 **Alias（别名）A 记录** 分别指向两个区域的 ALB，启用 **延迟路由（Latency-Based Routing）** 并开启目标健康检查
- C. 为裸域名 `example.jp` 创建两条普通 A 记录，手动填入当前查到的两个 ALB 公网 IP 地址
- D. 使用地理位置路由（Geolocation Routing）替代延迟路由，强制指定全球所有国家的映射规则

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`裸域名（Zone Apex）指向 ALB`、`对用户网络延迟最低`
- **解析与逐项排除**：
  - **B 正确**：两个必背考纲点合一：① DNS 协议规定 **CNAME 不能用于裸域名（Zone Apex）**，必须使用 AWS 专属的 **Route 53 Alias 记录**（支持裸域名、自动追踪 ALB 底层 IP 变化、且指向 AWS 资源的 Alias 查询免费）；② 追求「网络延迟最低」秒选 **Latency-Based Routing（延迟路由）**。
  - **A 错误**：Zone Apex 裸域名（`example.jp`）违反 DNS RFC 规范，无法创建 CNAME 记录。
  - **C 错误**：ALB 底层弹性伸缩会动态更换公网 IP，硬编码 IP 迟早导致服务不可用。
  - **D 错误**：Geolocation 路由是按「用户所在的国家/大洲」做内容本地化或版权合规（例如限定仅日本可见），地理距离近并不一定等于网络延迟最低，且维护全球国家映射复杂。
- **对应章节回看**：[第 6 章：Route 53、CloudFront 与微服务解耦（SQS / SNS / EventBridge）](../docs/06-dns-cdn-and-decoupling.md)

</details>

---

### 第 24 题（单选）
某团队开发了全新大版本的 Java 电商后端，在生产环境中采用蓝绿/金丝雀方式同时运行旧版本（环境 A）和新版本（环境 B），各自位于独立的 ALB 后面。发布负责人希望第一天先将 **10% 的真实线上流量**导向新版本进行验证，确认零报错后再逐步调高至 50%、100%。最适合使用 Route 53 的哪种路由策略？

- A. 简单路由（Simple Routing）
- B. 故障转移路由（Failover Routing）
- C. 加权路由（Weighted Routing），分别给旧版本 ALB 设置权重 `90`、新版本 ALB 设置权重 `10`
- D. 地理位置邻近路由（Geoproximity Routing）

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**C**
- **题干秒杀关键词**：`按比例导入 10% 流量验证新版本（金丝雀/灰度发布）`、`逐步调高至 50%、100%`
- **解析与逐项排除**：
  - **C 正确**：看到 **`按百分比分流 / 灰度发布 / 金丝雀测试 / A/B 测试`**，秒选 **Route 53 Weighted Routing（加权路由）**。路由比例计算公式为 `单条权重 / 总权重`（如 `10 / (90 + 10) = 10%`），将权重设为 `0` 即可瞬间停止该环境流量。
  - **A 错误**：Simple Routing 不支持按权重拆分流量，且不支持健康检查。
  - **B 错误**：Failover Routing 是 100% 主 / 0% 备，无法同时按 90/10 分配。
  - **D 错误**：Geoproximity 基于物理经纬度及偏移量（Bias）调整区域流量边界，不是精准百分比灰度测试工具。
- **对应章节回看**：[第 6 章：Route 53、CloudFront 与微服务解耦（SQS / SNS / EventBridge）](../docs/06-dns-cdn-and-decoupling.md)

</details>

---

### 第 25 题（单选）
一家保险公司将客户理赔照片上传到东京区域（`ap-northeast-1`）的 S3 存储桶中。由于合规要求，所有新上传的文件必须在无需人工干预的情况下自动异地备份一份到大阪区域（`ap-northeast-3`）的另一个 S3 存储桶中，且保留原有加密属性。架构师配置该功能时，**必须满足的前提条件**是什么？

- A. 配置 S3 生命周期规则（Lifecycle Rule），将对象在上传 0 天后转换到大阪区域的存储桶
- B. 在东京源存储桶和大阪目标存储桶上**同时启用 S3 版本控制（Versioning）**，然后配置 S3 跨区域复制（CRR）规则及具有复制权限的 IAM Role
- C. 为两个存储桶同时开启 S3 Transfer Acceleration，自动通过边缘节点同步数据
- D. 只需在东京源存储桶开启版本控制，大阪目标存储桶保持默认关闭状态以节省存储成本

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`自动异步备份到另一区域 S3`、`必须满足的前提条件`
- **解析与逐项排除**：
  - **B 正确**：跨区域自动复制 S3 对象应使用 **S3 CRR（Cross-Region Replication）**，其硬性前提是：**源存储桶和目标存储桶都必须启用 Versioning（版本控制）**，并赋予 S3 相应的 IAM Role 权限。（补充知识点：开启 CRR 后只会自动复制**新上传的对象**；若要同步历史存量对象，需额外使用 **S3 Batch Replication**。）
  - **A 错误**：S3 生命周期规则只能在同一存储桶内转换存储类别（如 Standard -> Glacier）或过期删除，**不能跨存储桶或跨区域复制对象**。
  - **C 错误**：Transfer Acceleration 用于加速客户端通过边缘节点上传到单个 S3 桶的速度，不用于桶间复制。
  - **D 错误**：源和目标两端**必须同时**开启版本控制，只开一边无法保存 CRR 规则。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

### 第 26 题（单选）
某在线医疗预约平台平时部署在东京区域（`ap-northeast-1`）。管理层评估了灾备（DR）预算与业务影响后，确定以下指标：
- 若东京区域整体发生自然灾害，灾备区域（大阪 `ap-northeast-3`）需在 **几分钟内恢复上线（RTO 为数分钟，RPO 为秒级）**；
- 平时为了显著控制云成本，**不希望**在大阪区域常年维持与东京 100% 等同规模的满载计算资源。

架构师应该选择四大灾备策略（DR Strategies）中的哪一种？

- A. 备份与恢复（Backup and Restore）：每日将数据快照复制到大阪 S3，故障时从零重建环境
- B. 暖备（Warm Standby）：在大阪区域 24/7 运行一套**缩小规模但完整可运行**的核心应用副本（数据库持续实时同步），灾难发生时只需迅速水平扩容（Scale Out）并切换 Route 53 即可接管全量流量
- C. 多站点双活（Multi-Site Active-Active）：东京与大阪同时常年保持 100% 生产满载容量共同承载线上流量
- D. 冷备份（Cold Offline Archive）：每周导出数据库 SQL 文件存入 S3 Glacier Deep Archive

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`RTO 几分钟 / RPO 秒级`、`不希望常年 100% 等同满载成本`、`缩容版持续运行`
- **解析与逐项排除**：
  - **B 正确**：**Warm Standby（暖备）** 在灾备区持续运行「最小可运行版本」的完整业务栈（数据库实时同步，Web/App 层保持最小实例数运行），RTO 仅需几分钟（只需 ASG 扩容 + DNS 切换），成本远低于双活，是平衡分钟级 RTO 与成本的经典方案。（对比：*Pilot Light 指示灯* 是只同步数据，应用服务器平时处于**停止/未启动**状态，故障时需从头拉起应用层，RTO 一般十几分钟。）
  - **A 错误**：Backup & Restore 的 RTO 通常是数小时级别，无法满足数分钟恢复。
  - **C 错误**：Multi-Site Active-Active 虽然能做到近零 RTO，但需要常年维持双倍高额基础设施成本，违背「显著控制成本、不维持 100% 满载」的要求。
  - **D 错误**：Glacier Deep Archive 取回数据本身就需要 12～48 小时，完全不符合分钟级 RTO。
- **对应章节回看**：[第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

### 第 27 题（单选）
一家制造企业的内部人事归档系统每天仅由行政人员在工作时间使用。业务部门表示该系统优先级较低，预算极度紧张：**如果发生区域级灾难，可以接受长达 24 小时的数据丢失（RPO = 24 小时）以及 8 小时以上的恢复时间（RTO = 8 小时）**。为了实现**最低的日常灾备成本**，架构师应选择哪种灾备方案？

- A. 多站点双活（Multi-Site Active-Active）
- B. 暖备（Warm Standby）
- C. 指示灯（Pilot Light）
- D. 备份与恢复（Backup and Restore）：使用 AWS Backup 将数据库快照和 EBS 快照每日跨区域备份至灾备区域，并用 CloudFormation 模板按需重建基础设施

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**D**
- **题干秒杀关键词**：`预算极度紧张（最低成本）`、`容忍 RPO = 24 小时、RTO = 8 小时+`
- **解析与逐项排除**：
  - **D 正确**：当题干明确表示可以容忍数小时甚至天级别的 RTO/RPO 且强调**最低成本**时，**Backup and Restore（备份与恢复）** 是绝对首选——平时只花极低的备份存储费，灾备区零运行中计算/数据库实例，灾难发生时通过 IaC（CloudFormation）拉起环境并恢复快照。
  - **A、B、C 错误**：这三种策略均需要在灾备区域持续运行数据库同步（甚至运行缩容或全量应用服务器），日常持续账单远高于 Backup and Restore，属于过度设计。
- **对应章节回看**：[第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](../docs/08-security-monitoring-dr-cost.md)

</details>

---

### 第 28 题（单选）
一家日本物流企业通过一条 1 Gbps 的 **AWS Direct Connect（DX）专线** 将其东京本地机房连接到 AWS VPC，运行关键仓储同步业务。架构评估发现单条专线存在单点故障风险，但企业预算有限，且希望在 **几天内** 快速上线一条**高可用、加密传输、且支持 BGP 自动故障转移**的冗余链路（暂不考虑再花数月拉第二条昂贵物理专线）。架构师应推荐哪种方案？

- A. 配置一条通过公共互联网连接的 **AWS Site-to-Site VPN** 作为 Direct Connect 的备用链路，并使用 BGP 动态路由实现主专线中断时自动切流
- B. 在本地机房与 AWS VPC 之间建立一个 VPC Peering 连接作为备用通道
- C. 为现有 Direct Connect 物理端口再创建第二个 Virtual Interface（VIF）
- D. 在公有子网中部署一台单实例 EC2 运行 OpenVPN，并手动修改本地路由器静态路由

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A**
- **题干秒杀关键词**：`单条 Direct Connect 防单点故障`、`几天内快速上线 + 低成本`、`加密 + 自动故障转移`
- **解析与逐项排除**：
  - **A 正确**：**Direct Connect + Site-to-Site VPN 备份** 是 SAA-C03 混合云高可用的经典成本最优解！VPN 几十分钟即可配置完毕、自带 IPsec 加密、价格低廉，且支持 BGP 动态路由——平时流量优先走高速 DX 专线，一旦物理专线断纤，BGP 自动无缝切到 VPN 备用链路。（补充：若追求极致高吞吐无降级且不计成本和时间，则选双物理 DX 专线到不同 DX 站点。）
  - **B 错误**：VPC Peering 仅用于 **AWS VPC 与 AWS VPC 之间**的互联，无法连接企业本地物理机房。
  - **C 错误**：在同一条物理光纤上建两个 VIF，光纤一断两个 VIF 一起断，无法消除物理单点故障。
  - **D 错误**：单台自建 OpenVPN 自身就是单点故障，且需要人工切路由、运维负担重。
- **对应章节回看**：[第 2 章：VPC 虚拟私有云与网络架构全解](../docs/02-vpc-networking.md)

</details>

---

### 第 29 题（单选）
一家新闻媒体公司将一套传统的基于 Linux 的内容管理系统（CMS）迁移到 AWS。该 CMS 将记者上传的稿件图片直接保存在本地 `/var/www/uploads` 目录中，且目前暂时无法改代码对接 S3 SDK。架构师希望将该应用水平扩展到位于 **3 个不同可用区（AZ）** 的 Auto Scaling Group EC2 实例上，确保**所有 EC2 实例都能同时以标准 POSIX 文件系统方式读写同一份共享文件，且随文件增多自动扩容存储空间**。应选择哪种存储服务？

- A. 创建一个 `gp3` 类型的 Amazon EBS 卷并开启 Multi-Attach，同时挂载到 3 个 AZ 的所有 EC2 上
- B. 创建一个采用区域级（Regional）存储类别的 **Amazon EFS（Elastic File System）**，在 3 个 AZ 均配置挂载目标（Mount Target），并将所有 EC2 挂载到 `/var/www/uploads`
- C. 使用 Amazon EC2 Instance Store 作为共享目录存储图片
- D. 为每台 EC2 分配独立 EBS 卷，并用定时 `cron` + `rsync` 任务每分钟互相同步文件

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**B**
- **题干秒杀关键词**：`Linux 多台 EC2 跨 3 个 AZ 同时读写共享 POSIX 文件目录`、`不改代码对接 S3`、`自动扩容`
- **解析与逐项排除**：
  - **B 正确**：看到 **`Linux + 跨多 AZ 并发共享文件存储 + POSIX/NFS + 自动弹性扩容`**，秒选 **Amazon EFS（Regional 模式）**！它底层跨多 AZ 冗余存储，成百上千台 EC2 可通过 NFSv4 同时挂载读写，且无需预置容量、按实际用量自动扩缩。
  - **A 错误**：**两大硬伤！** ① EBS 是严格限定在**单个可用区（Single AZ）**内的资源，绝对无法跨 3 个 AZ 挂载；② EBS Multi-Attach 仅支持 `io1`/`io2`（不支持 `gp3`），且即便同 AZ 挂载也需要专门的集群文件系统（如 GFS2），普通 Linux ext4 直接多挂载会损坏文件系统！
  - **C 错误**：Instance Store 是绑定在单台宿主机上的本地临时盘，既不能跨机器共享，停机/损坏数据还会彻底丢失。
  - **D 错误**：定时 `rsync` 不仅高运维、存在延迟与并发写冲突，而且新扩容的 EC2 冷启动同步海量历史文件极易出错。
- **对应章节回看**：[第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](../docs/04-s3-and-storage.md)

</details>

---

### 第 30 题（多选，选两项）
一家短视频 App 每天会收到用户上传的大量高清视频，需要由后端的 EC2 转码工作节点（Worker Fleet）进行耗时的异步转码处理。平时流量平稳，但每天晚间黄金时段上传量会突然飙升 **15 倍**。目前前端上传服务直接同步调用转码服务器，导致高峰期大量请求超时失败、用户丢单。架构师希望实现**系统彻底解耦、高峰期零丢单、且转码集群能根据积压任务量自动精准扩缩容**，应采用以下哪**两项**设计？（请选择两项）

- A. 在前端上传服务与后端转码 EC2 之间引入 **Amazon SQS 队列**，前端将视频 S3 路径写入队列后立即返回成功响应，转码节点异步拉取处理
- B. 为转码 EC2 配置 Auto Scaling Group，并设置基于 **SQS 队列积压指标（如 `ApproximateNumberOfMessagesVisible` / Backlog per Instance）** 的动态伸缩策略
- C. 仅基于转码 EC2 的网络入站字节数（`NetworkIn`）进行定时预测伸缩，不引入消息队列
- D. 将前端 ALB 的空闲连接超时时间（Idle Timeout）调高至 3,600 秒，等待后端转码全部完成后再返回给手机客户端
- E. 在前端与后端之间部署 AWS Global Accelerator 来持久化暂存突增的视频转码请求

<details>
<summary>点击查看答案与解析</summary>

- **正确答案**：**A、B**
- **题干秒杀关键词**：`耗时异步处理`、`15 倍突发流量削峰零丢单`、`根据积压任务精准扩缩容`
- **解析与逐项排除**：
  - **A 正确**：**Amazon SQS** 是经典的削峰填谷与异步解耦利器。前端上传完 S3 后只需往 SQS 发一条轻量化消息即可毫秒级响应用户，突增 15 倍的请求全部安全暂存在队列中，彻底消除超时丢单。
  - **B 正确**：对于基于队列的异步 Worker 架构，最佳实践是根据 **SQS 积压深度（`ApproximateNumberOfMessagesVisible` 或官方推荐的自定义指标 `BacklogPerInstance` = 队列消息数 / 当前实例数）** 驱动 ASG 自动扩缩容，比单纯看 CPU 更精准及时。
  - **C 错误**：不引入队列就无法削峰保护后端，且纯看 `NetworkIn` 无法准确反映队列里待转码任务的积压量。
  - **D 错误**：让移动端 HTTP 请求傻等 1 小时同步转码体验极差且极易因弱网断连导致失败。
  - **E 错误**：Global Accelerator 是基于 AWS 全球骨干网的 Anycast 静态 IP 路由加速服务，**没有任何消息队列或请求持久化缓存能力**。
- **对应章节回看**：[第 3 章：EC2 计费选型、负载均衡 ELB 与弹性伸缩 ASG](../docs/03-ec2-elb-asg.md) 与 [第 6 章：Route 53、CloudFront 与微服务解耦](../docs/06-dns-cdn-and-decoupling.md)

</details>

---

## 考后自评与下一步

| 你的正确题数 | 正确率 | 当前状态与行动建议 |
| :--- | :--- | :--- |
| **26～30 题** | 87%～100% | 安全与弹性模块已达到稳过水准！直接挑战 👉 [全真模拟卷二](mock-exam-02-performance-cost.md) |
| **22～25 题** | 73%～83% | 基本过线，但还有细节陷阱未扫清。把错题按链接回看一遍，再做模拟卷二 |
| **21 题及以下** | ≤ 70% | 建议先精读 [考前终极速查表](../cheatsheets/saa-c03-comparison-tables.md)，重点重刷第 1、2、5、6、8 章后再二刷本卷 |

---

[🏠 返回目录](../README.md) | [📖 考前速查表](../cheatsheets/saa-c03-comparison-tables.md) | [➡️ 模拟卷二](mock-exam-02-performance-cost.md)
