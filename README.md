# AWS SAA-C03 零云基础 6～8 周拿证实战教程（Java 开发 / 赴日 IT 专属版）

> **面向人群**：Java 后端开发者、零云基础新手，计划用 **6～8 周**（每天 1～2 小时）系统打牢网络/Linux 基础并一次性拿下 **AWS Certified Solutions Architect – Associate (`SAA-C03`)**，同时为日本 IT（SES / SIer / Web 系）求职做好 AWS 架构与术语准备。

> [!IMPORTANT]
> **拿到 AWS 新账号第一天，请先做防扣费设置！**
> 在启动任何服务器或数据库前，请先阅读 [第 0 章：账号安全、防扣费与基础补课](docs/00-prep-account-and-basics.md) 并完成 [实验 1：开启 MFA 与 1 美元预算告警](labs/lab01-account-security-and-budget.md)。**每次做完实验务必按文末清理清单删除资源**，避免忘记关机产生意外账单。

---

## 一、SAA-C03 官方考试全景

| 项目 | 官方标准 | 备考建议 |
| :--- | :--- | :--- |
| **考试代码** | **SAA-C03** | AWS 助理级含金量与日本职场认可度最高的首选认证 |
| **题量与时长** | **65 题**（单选 + 多选，含 15 道不计分测试题），**130 分钟** | 平均每题 2 分钟；母语非英语考生预约前可申请 **ESL +30 分钟** |
| **及格分数** | **720 / 1000**（标准分） | 平时模考稳定达到 **80%+** 即可稳过 |
| **报名费用** | **150 美元** | 考过任意一门 AWS 认证后会送一张 **50% 折扣券**，方便后续顺手考 DVA |
| **考试语言** | 支持 **简体中文 / 英语 / 日语** | 建议选 **简体中文**（考试中可随时点击切换查看英文原题，防止翻译歧义） |

### 四大考纲权重分布

```mermaid
flowchart LR
    SAA["AWS SAA-C03 考纲四大模块"] --> D1["Domain 1: 安全架构设计 (30%)"]
    SAA --> D2["Domain 2: 弹性架构设计 (26%)"]
    SAA --> D3["Domain 3: 高性能架构设计 (24%)"]
    SAA --> D4["Domain 4: 成本优化架构设计 (20%)"]
```

- **Domain 1 安全架构（30%，占比最高）**：IAM 最小权限、Role 临时凭证、VPC 隔离、SG vs NACL、KMS 加密、Secrets Manager、WAF/Shield、GuardDuty/Macie
- **Domain 2 弹性架构（26%）**：多 AZ 高可用、ELB + ASG 自愈、RDS Multi-AZ vs 只读副本、SQS/SNS 异步解耦、Route 53 故障转移、四大灾备策略（DR）
- **Domain 3 高性能架构（24%）**：存储选型（S3/EBS/EFS/FSx）、数据库选型（Aurora/DynamoDB/ElastiCache）、CloudFront CDN、Global Accelerator、Lambda 与容器（ECS/Fargate）
- **Domain 4 成本优化（20%）**：EC2 五大计费（Savings Plans / Spot）、S3 存储类别与生命周期、NAT 网关省钱（Gateway Endpoint）、Serverless 按量计费

---

## 二、6～8 周零基础打卡学习路线图

你可以把本仓库 Fork 或 Clone 下来，每完成一项就把 `[ ]` 改成 `[x]`：

### 第 0 周：安全起航与零云基础补课（第 1～4 天）
- [ ] 阅读 [第 0 章：新账号防扣费、Linux/SSH 与计算机网络核心补课](docs/00-prep-account-and-basics.md)
- [ ] 实操 [实验 1：账号安全加固（MFA + IAM 管理员 + 1 美元预算告警 + AWS CLI）](labs/lab01-account-security-and-budget.md)

### 第 1 周：权限地基与网络核心（第 5～11 天）
- [ ] 阅读 [第 1 章：AWS 全球基础设施与 IAM 权限体系](docs/01-iam-and-global-infrastructure.md)（含 6 道自测题）
- [ ] 阅读 [第 2 章：VPC 虚拟私有云与网络架构全解](docs/02-vpc-networking.md)（全书最难核心，务必手画一遍路由表！）
- [ ] 实操 [实验 2：从零手建双 AZ VPC + 公私有子网 + EC2 上线访问](labs/lab02-vpc-and-ec2-web.md)

### 第 2 周：计算弹性与负载均衡（第 12～18 天）
- [ ] 阅读 [第 3 章：EC2 计费选型、负载均衡 ELB 与弹性伸缩 ASG](docs/03-ec2-elb-asg.md)（含 6 道自测题）
- [ ] 复盘：对比 `ALB` vs `NLB`、EC2 五大计费模式、Spot 实例适用边界

### 第 3 周：存储全家桶与静态加速（第 19～25 天）
- [ ] 阅读 [第 4 章：对象存储 S3、块存储 EBS 与文件存储 EFS/FSx](docs/04-s3-and-storage.md)（含 6 道自测题）
- [ ] 实操 [实验 3：S3 私有桶 + 生命周期 + 预签名 URL + CloudFront OAC 加速站点](labs/lab03-s3-cloudfront-static-site.md)

### 第 4 周：数据库、缓存、DNS 与异步解耦（第 26～32 天）
- [ ] 阅读 [第 5 章：数据库全景（RDS / Aurora / DynamoDB / ElastiCache）](docs/05-databases-and-caching.md)（含 6 道自测题）
- [ ] 阅读 [第 6 章：Route 53、CloudFront 与微服务解耦（SQS / SNS / EventBridge）](docs/06-dns-cdn-and-decoupling.md)（含 6 道自测题）
- [ ] 实操 [实验 4（Java 专属综合实战）：Spring Boot + RDS MySQL + S3 + IAM Role 全栈上云](labs/lab04-java-springboot-full-stack.md)

### 第 5 周：无服务器、容器、安全与运维成本闭环（第 33～40 天）
- [ ] 阅读 [第 7 章：无服务器（Lambda / API Gateway）与容器（ECS / Fargate / EKS）](docs/07-serverless-and-containers.md)（含 6 道自测题）
- [ ] 阅读 [第 8 章：安全加密、监控审计、灾备 DR、IaC 与成本优化](docs/08-security-monitoring-dr-cost.md)（含 6 道自测题）
- [ ] 实操 [实验 5：Serverless 异步解耦（API Gateway + Lambda + SQS + DynamoDB）](labs/lab05-serverless-lambda-sqs-dynamodb.md)

### 第 6～8 周：真题冲刺、错题复盘与赴日面试准备（第 41～56 天）
- [ ] 通背 [SAA-C03 考前终极速查表（20+ 对比表 + 关键词秒杀口诀）](cheatsheets/saa-c03-comparison-tables.md)
- [ ] 限时模考 [全真模拟卷一：Domain 1 安全架构 + Domain 2 弹性架构（30 题）](exams/mock-exam-01-secure-resilient.md)
- [ ] 限时模考 [全真模拟卷二：Domain 3 高性能 + Domain 4 成本优化（30 题）](exams/mock-exam-02-performance-cost.md)
- [ ] 面试加分 [赴日 Java / AWS 开发面试高频术语对照表（中 / 英 / 日片假名）](cheatsheets/japan-it-aws-glossary.md)
- [ ] 考前冲刺：二刷所有错题（要求能说出「为什么选对，且另外三个选项错在哪」），预约 Pearson VUE 线下或线上考试！

---

## 三、完整目录索引

### 1. 核心知识精讲（`docs/`）
| 章节 | 内容重点 | Java 开发者类比视角 |
| :--- | :--- | :--- |
| [00. 账号安全与基础补课](docs/00-prep-account-and-basics.md) | MFA、防扣费、AWS Budgets、Linux/SSH、IP/CIDR/DNS/HTTP | 从本地 IDEA 过渡到云端 Linux 与网络 |
| [01. 全球基础设施与 IAM](docs/01-iam-and-global-infrastructure.md) | Region/AZ、责任共担、IAM User/Role/Policy、STS、Organizations/SCP | Spring Security + RBAC + 临时 Token |
| [02. VPC 虚拟私有云](docs/02-vpc-networking.md) | 公私网子网、IGW/NAT GW、SG vs NACL、Peering/TGW、VPC Endpoint | 公司机房内网隔离与防火墙规则 |
| [03. 计算 EC2、ELB 与 ASG](docs/03-ec2-elb-asg.md) | 实例选型、五大计费、Placement Group、ALB/NLB、自动伸缩 | 云主机 + Nginx 反向代理 + 集群扩容 |
| [04. 存储 S3、EBS 与 EFS/FSx](docs/04-s3-and-storage.md) | S3 类别/生命周期/加密/Presigned URL、EBS/EFS/FSx 选型 | OSS 文件服务 + 本地硬盘 + NFS 共享盘 |
| [05. 数据库与缓存](docs/05-databases-and-caching.md) | RDS Multi-AZ vs 只读副本、Aurora、DynamoDB、ElastiCache、DMS | MySQL 主从/读写分离 + HikariCP + Redis |
| [06. DNS、CDN 与异步解耦](docs/06-dns-cdn-and-decoupling.md) | Route 53 7 大策略、CloudFront OAC、Global Accelerator、SQS/SNS/Kinesis | 域名解析 + CDN + RabbitMQ/Kafka 削峰 |
| [07. 无服务器与容器](docs/07-serverless-and-containers.md) | Lambda、API Gateway、Step Functions、ECR/ECS/Fargate/EKS | FaaS 函数 + Docker/K8s 部署 Spring Boot |
| [08. 安全、监控、灾备与成本](docs/08-security-monitoring-dr-cost.md) | KMS、Secrets Manager、WAF/GuardDuty/Macie、CloudWatch/Trail/Config、DR | 加解密中心 + 统一配置 + 链路监控与审计 |

### 2. 动手实操手册（`labs/`，全部按 Free Tier 友好设计）
1. [实验 1：账号安全加固、MFA、1 美元预算告警与 AWS CLI 配置](labs/lab01-account-security-and-budget.md)（免费）
2. [实验 2：从零手建双 AZ VPC 网络 + EC2 部署与安全登录](labs/lab02-vpc-and-ec2-web.md)（免费）
3. [实验 3：S3 私有存储桶 + 生命周期 + 预签名 URL + CloudFront OAC 静态站](labs/lab03-s3-cloudfront-static-site.md)（免费）
4. [实验 4：Java Spring Boot + RDS MySQL + S3 + IAM Role 全栈上云实战](labs/lab04-java-springboot-full-stack.md)（免费套餐内，做完即删）
5. [实验 5：Serverless 异步解耦（API Gateway + Lambda + SQS + DynamoDB）](labs/lab05-serverless-lambda-sqs-dynamodb.md)（永久免费额度内）

### 3. 全真模拟题与考前速查（`exams/` & `cheatsheets/`）
- [全真模拟卷一：安全架构 + 弹性架构（30 题含折叠详解）](exams/mock-exam-01-secure-resilient.md)
- [全真模拟卷二：高性能架构 + 成本优化 + 综合难题（30 题含折叠详解）](exams/mock-exam-02-performance-cost.md)
- [SAA-C03 考前终极速查表（服务对比 + 关键词秒杀口诀）](cheatsheets/saa-c03-comparison-tables.md)
- [赴日 Java / AWS 工程师面试高频术语表（中 / 英 / 日片假名）](cheatsheets/japan-it-aws-glossary.md)

---

## 四、给零云基础学习者的 4 条黄金建议

1. **实验优先选东京区域 `ap-northeast-1`（Tokyo）**：延迟低、且日本现场项目 90% 以上都部署在东京区域（灾备常用大阪 `ap-northeast-3`），从第一天就习惯东京区域控制台。
2. **绝不把 Access Key 写进 Java 代码或上传到 GitHub**：本地调试用 `aws configure`，部署到 EC2/ECS/Lambda 一律绑定 **IAM Role**（这也是 SAA-C03 的必考铁律）。
3. **警惕四大“账单刺客”**：`NAT Gateway`、`未绑定的 Elastic IP`、`RDS Multi-AZ / 大规格实例`、`遗忘的 ALB / EBS 卷`。每天做完实验去 **Billing -> Bills** 或 **Resource Groups & Tag Editor** 巡检一次。
4. **刷题重在“排除法”**：SAA-C03 都是长场景题，先划出题干里的约束词（如 *最低成本 / 最小运维开销 / 无服务器 / 不可公网暴露 / 毫秒级延迟*），往往一眼就能排掉 2～3 个错误选项。

---

> 准备好了吗？直接点开 👉 **[第 0 章：账号安全、防扣费与零基础补课](docs/00-prep-account-and-basics.md)** 开启第 0 周学习！
