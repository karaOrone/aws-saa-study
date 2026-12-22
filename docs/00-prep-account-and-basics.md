[🏠 返回目录](../README.md) | [➡️ 下一章：01. 全球基础设施与 IAM](01-iam-and-global-infrastructure.md) | [🔬 配套实验 1：账号安全与防扣费](../labs/lab01-account-security-and-budget.md)

# 第 0 章：新账号安全防扣费 + Linux/SSH 与计算机网络零基础补课

> [!NOTE]
> **本章写给谁？**
> 如果你是一名平时在本地 Windows/Mac 上用 IntelliJ IDEA 写 Spring Boot、连本地 MySQL，却几乎没在 Linux 线上服务器排过错、没手算过 CIDR 子网、也没用过云平台的 **Java 后端开发者**，本章就是你进入 AWS 世界的“地基强化班”。吃透这一章，后面看 VPC、EC2、安全组和负载均衡将彻底消除“天书感”。

---

## 一、AWS 新账号安全与防扣费铁律

很多零基础同学在学 AWS 时最怕两件事：**一是账号被盗刷挖矿，二是忘了关资源收到天价账单**。在创建任何一台云服务器之前，请务必按顺序完成以下五道防线（完整控制台点击步骤见 [🔬 实验 1：账号安全与防扣费](../labs/lab01-account-security-and-budget.md)）。

### 1. Root 账号铁律与日常管理员分离
* **Root User（根用户 / ルートユーザー）**：用注册邮箱登录的超级管理员，拥有删除账号、修改账单、取消支持计划等最高权限。
* **铁律 1**：注册完第一时间给 Root User 开启 **MFA（多因素认证 / 多要素認証）**（推荐手机安装 Google Authenticator / Microsoft Authenticator / Authy）。
* **铁律 2**：**绝对不要**为 Root User 创建 Access Key（AK/SK），也**不要**用 Root User 做日常实验。
* **铁律 3**：立即进入 IAM 创建一个拥有 `AdministratorAccess` 权限的日常 **IAM 管理员账号**（或配置 IAM Identity Center），日常登录与实操全部使用该 IAM 账号，并同样开启 MFA。

### 2. 看懂 AWS Free Tier（免费套餐）的分类与新版规则
AWS 的免费资源并非“全免费”，而是分为三类：

| 免费类型 | 有效期 | 典型服务示例 | 避坑提醒 |
| :--- | :--- | :--- | :--- |
| **12 个月免费（12 Months Free）** | 自账号注册起 12 个月 | EC2 `t2.micro` / `t3.micro` 每月 750 小时、EBS 30 GB、S3 Standard 5 GB、RDS 单 AZ `db.t3.micro` / `db.t4g.micro` 750 小时 | 750 小时是**所有符合条件实例的累计小时数**；开 2 台同时跑 1 个月就是 1440 小时，超出部分直接计费！ |
| **永久免费（Always Free）** | 长期有效 | Lambda 每月 100 万次请求、DynamoDB 25 GB 存储、SQS/SNS 100 万次请求、CloudWatch 10 个自定义指标 | 仅限规定额度内，注意连带产生的公网出流量（Data Transfer Out）仍可能计费 |
| **短期试用（Short-term Trials）** | 通常 30 天或按用量 | Amazon GuardDuty 30 天、Amazon Inspector 15 天、Amazon Macie 30 天 | 试用期满后会自动转按量付费，实验完务必关闭！ |

> [!IMPORTANT]
> **2025/2026 新账号套餐提醒**：自 2025 年 7 月起，AWS 对新注册账号推出了新版免费额度机制（注册时可选 Free Plan / Paid Plan，含基础信用额度及完成新手任务可获最高 200 美元抵扣金）。无论你的账号属于传统 12 个月免费套餐还是新版信用额度模式，一切都以 **Billing and Cost Management 控制台中的 Free Tier / Credits 页面** 实时显示的剩余额度为准，**永远不要凭印象猜测是否免费**。

### 3. 新手必避的“五大账单刺客”

以下 5 个组件是新手做实验时最容易忘记删除、一觉醒来扣掉几十甚至上百美元的“刺客”：

| 账单刺客 | 为什么容易踩坑？ | 大致费率（以东京区参考） | 防坑铁律 |
| :--- | :--- | :--- | :--- |
| **1. NAT Gateway** | VPC 控制台向导默认勾选自动创建；**不在任何免费额度内** | 约 0.062 美元/小时（约 45 美元/月/个）+ 流量处理费 | 实验完**第一时间删除 NAT Gateway**，并顺手释放它绑定的 Elastic IP！ |
| **2. 未绑定的 Elastic IP & 公网 IPv4** | 停掉或销毁 EC2 后，静态弹性 IP（EIP）不会自动释放 | 未绑定 EIP 约 0.005 美元/小时（约 3.6 美元/月）；自 2024 年 2 月起所有公网 IPv4 均计费（Free Tier 含 750 小时 EC2 公网 IPv4 抵扣） | 销毁 EC2 / NAT GW 后，立即到 `VPC -> Elastic IPs` 检查并 **Release（释放）** |
| **3. ALB / NLB 负载均衡器** | 免费套餐仅覆盖有限小时/LCU，多建几个或超期即持续扣费 | 约 0.0243 美元/小时（约 18 美元/月/个）+ LCU 费用 | 做完负载均衡实验立刻删除 ALB，再删 Target Group |
| **4. RDS Multi-AZ / Aurora** | 开启 Multi-AZ（多可用区高可用）后**不在免费套餐内**，且费用直接翻倍 | `db.t3.micro` Multi-AZ 约 35–40 美元/月起；Aurora 无长期免费层 | 学习阶段 RDS 选单 AZ + `db.t3.micro`/`db.t4g.micro`；用完删库时**取消勾选创建最终快照（Final Snapshot）** |
| **5. KMS CMK / OpenSearch / Redshift** | 自建 KMS 密钥按把按月收费；OpenSearch/Redshift 节点每小时单价高 | KMS 客户托管密钥 1 美元/月/把；OpenSearch/Redshift 节点常为数十～上百美元/月 | 删除 KMS 密钥至少需 7 天等待期，不要随手批量建 CMK；大数据类服务用完立即删集群 |

### 4. 配置双保险防扣费告警
1. **AWS Budgets（预算告警）**：
   * 建一个 **Zero-Spend Budget**（消费超过 0.01 美元即发邮件，第一时间感知是否触发非免费项）。
   * 再建一个 **Monthly Cost Budget**：设置月预算 **5 美元**，分别在 **实际支出达到 20%（1 美元）**、**实际支出 80%（4 美元）** 以及 **预测支出（Forecasted）达到 100%（5 美元）** 时发邮件告警。
2. **AWS Cost Anomaly Detection（成本异常检测）**：
   * 免费开启！利用机器学习监测每日消费突增（例如账号泄露被人半夜开了几十台 GPU 实例挖矿），只要单日偏离阈值（如 2 美元）立即发邮件通知。

### 5. 安装配置 AWS CLI v2 与 Access Key 安全红线

作为 Java 开发者，日常除了点网页控制台，用命令行工具 **AWS CLI v2** 查资源、传文件到 S3 会极大提升效率。

```bash
# macOS 使用 Homebrew 安装 AWS CLI v2
brew install awscli

# 验证安装版本（确认是 aws-cli/2.x）
aws --version

# 配置本地凭证（建议指定常用默认区域：东京 ap-northeast-1）
aws configure
# AWS Access Key ID [None]: <你的 IAM 用户 AK>
# AWS Secret Access Key [None]: <你的 IAM 用户 SK>
# Default region name [None]: ap-northeast-1
# Default output format [None]: json

# 验证当前身份（非常常用的排错命令，查看自己现在是谁）
aws sts get-caller-identity
```

> [!CAUTION]
> **Access Key（AK/SK）最高安全红线——每年都有无数新人因此被盗刷上万美元！**
> 1. **绝对禁止**把 `AKIA...` 开头的 Access Key 写进 Java 代码、`application.yml`、`application.properties` 或 Dockerfile 中！
> 2. **绝对禁止**将包含凭证的文件提交到 GitHub（哪怕是私有仓库，甚至提交后再删历史 commit 也会被全网扫描机器人 10 秒内抓走）！
> 3. **AWS 生产环境铁律**：代码部署在 EC2 / ECS / Lambda 上时，**永远不要配置 AK/SK**，而是给计算资源绑定 **IAM Role**，AWS Java SDK v2 的 `DefaultCredentialsProvider` 会自动获取临时轮换凭证！

---

## 二、零云基础补课 A：Java 开发者必会 Linux & SSH 核心 20 条

在云上运行 Spring Boot，不再是点击 IDEA 右上角的绿色小三角，而是把打包好的 `.jar` 文件传到一台没有图形界面的 **Amazon Linux 2023 / Ubuntu** 云服务器上运行。掌握下面这 20 条命令，足以应对 95% 的云端部署与排错场景。

### 1. SSH 密钥登录与权限（第 1–4 条）

AWS EC2 默认**禁止账号密码登录**，只允许使用非对称加密密钥对（Key Pair：AWS 存公钥，你下载 `.pem` 私钥文件）。

```bash
# 1. 修改私钥文件权限为“仅当前用户只读”（必须！否则 SSH 客户端会直接报错拒绝连接）
chmod 400 ~/Downloads/my-tokyo-key.pem

# 2. SSH 登录 Amazon Linux 2023（默认用户名 ec2-user；Ubuntu 默认用户名 ubuntu）
ssh -i ~/Downloads/my-tokyo-key.pem ec2-user@<EC2公网IP>

# 3. 上传本地 Maven 打好的 Spring Boot jar 包到云端服务器
scp -i ~/Downloads/my-tokyo-key.pem target/demo-0.0.1.jar ec2-user@<EC2公网IP>:/home/ec2-user/

# 4. 临时提权执行管理员命令（类似 Windows 管理员身份运行）
sudo dnf update -y          # Amazon Linux 2023 使用 dnf 包管理器
sudo -i                     # 切换到 root 交互环境（用完 exit 退出）
```

> [!TIP]
> **为什么必须 `chmod 400`？**
> Linux 权限三位数字分别代表 **所有者（User）- 同组人（Group）- 其他人（Other）**，读 `r=4`、写 `w=2`、执行 `x=1`。`400` 意味着只有你自己能读、任何人都不能改且外人无权偷看。如果私钥权限是 `644`，OpenSSH 会直接抛出 `Permissions 0644 are too open` 并拒绝登录。

### 2. 文件目录与权限排查（第 5–7 条）

```bash
# 5. 查看文件详细权限、所属用户和大小
ls -lah /opt/myapp/

# 6. 修改目录归属用户（比如把应用目录交给专门的 spring 用户运行，遵循最小权限）
sudo chown -R ec2-user:ec2-user /opt/myapp

# 7. 给部署脚本赋予可执行权限（755 = rwxr-xr-x）
chmod 755 /opt/myapp/start.sh
```

### 3. Java 进程、端口监听与环境变量（第 8–12 条）

当浏览器打不开你的 Spring Boot 接口时，第一时间登录服务器用这几条命令确认“进程活着吗？端口监听了吗？”：

```bash
# 8. 查看当前正在运行的 Java 进程及其启动参数（JVM 堆内存、Profile 等）
ps aux | grep java

# 9. 查看服务器正在监听的所有 TCP 端口与对应进程（重点看 0.0.0.0:8080 还是 127.0.0.1:8080！）
sudo ss -tlnp

# 10. 精准查看占用 8080 端口的进程 PID
sudo lsof -i :8080

# 11. 优雅停机（发送 SIGTERM 触发 Spring Boot 优雅关闭释放数据库连接）vs 强制杀死
kill -15 <PID>     # 推荐：优雅停机
kill -9 <PID>      # 仅在进程完全卡死时使用

# 12. 环境变量配置（云原生十二要素应用推荐用环境变量注入配置，而非硬编码）
export SPRING_PROFILES_ACTIVE=prod
env | grep SPRING
```

> [!WARNING]
> **新手高频排查坑：`127.0.0.1:8080` vs `0.0.0.0:8080`**
> 如果 `ss -tlnp` 显示应用只监听在 `127.0.0.1:8080`，说明它只接受本机回环请求，外部流量（哪怕安全组放行了 8080）也**绝对连不进来**！确保 Spring Boot 监听 `0.0.0.0`（默认即是 `0.0.0.0`）。

### 4. 用 `systemd` 托管 Java 后台服务（第 13–15 条）

千万不要直接敲 `java -jar app.jar` 跑生产服务——一旦你关闭 SSH 终端，进程就跟着挂了！在 Linux 服务器上，标准做法是注册为 **`systemd` 服务**（类似 Windows 服务管理器，支持开机自启、崩溃自动拉起）：

```bash
# 13. 启动 / 重启 / 查看服务运行状态
sudo systemctl start myapp
sudo systemctl restart myapp
sudo systemctl status myapp

# 14. 设置开机自启（EC2 重启或 AMI 启动新实例后自动拉起 Java 应用）
sudo systemctl enable myapp

# 15. 实时追踪 systemd 托管服务的标准输出日志（排查 Spring 启动报错神器）
sudo journalctl -u myapp -f --lines=100
```

### 5. 日志追踪、网络测试与机器资源排查（第 16–20 条）

```bash
# 16. 实时滚动查看应用日志文件 + 按关键字搜索上下文 5 行
tail -f /var/log/myapp/app.log
grep -n -C 5 "NullPointerException" /var/log/myapp/app.log

# 17. 本机模拟 HTTP 请求并打印详细握手/响应头（排查负载均衡健康检查必用）
curl -v http://localhost:8080/actuator/health

# 18. 测试到远程数据库端口的网络连通性（无需安装 mysql 客户端也能测通不通！）
nc -zv mydb.xxxxxxxx.ap-northeast-1.rds.amazonaws.com 3306

# 19. 查看磁盘空间使用率（线上常见故障：日志打满 100% 导致应用写入失败）
df -h

# 20. 查看内存与 Swap 使用情况（t2.micro 只有 1 GB 内存，启动 Spring Boot 记得限制 -Xmx512m 防 OOM Killer！）
free -m
```

---

## 三、零云基础补课 B：计算机网络核心（看懂 VPC 的钥匙）

AWS SAA 考试中，网络（VPC、子网、路由表、安全组、ALB、CloudFront、Route 53）占比极高。只要打通下面 7 个底层网络概念，第 2 章 VPC 几乎可以一遍看懂。

### 1. IPv4 与 CIDR 网段手算实战（SAA 必考！）

* **IPv4 地址**：由 **32 位二进制** 组成，每 8 位一组写成十进制，例如 `10.0.1.0`。
* **CIDR（无类别域间路由）**：写法为 `IP地址/前缀长度`，例如 `10.0.0.0/16`。
  * `/N` 表示**前 N 位固定不变（网络位）**，剩下的 **`32 - N` 位可以自由变化（主机位）**。
  * **总 IP 数量速算公式**：`总 IP 数 = 2 的 (32 - N) 次方`。

| CIDR 掩码 | 固定网络位 | 可变主机位 | 理论总 IP 数 | **AWS 子网实际可用 IP 数** | 典型用途 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`/16`** | 16 位 | 16 位 | 65,536 | （通常用于整个 VPC） | 一个 VPC 允许的最大 IPv4 网段 |
| **`/20`** | 20 位 | 12 位 | 4,096 | 4,091 | 大型生产微服务/EKS 子网 |
| **`/24`** | 24 位 | 8 位 | 256 | **251** | 最常用的标准子网大小（如 `10.0.1.0/24`） |
| **`/26`** | 26 位 | 6 位 | 64 | **59** | 小型子网（如专用 DB/管理子网） |
| **`/28`** | 28 位 | 4 位 | 16 | **11** | AWS 子网允许的最小网段 |

> [!CAUTION]
> **SAA-C03 高频必考坑：AWS 每个子网固定保留 5 个 IP 地址！**
> 哪怕你划了一个 `10.0.1.0/24`（共 256 个地址：`10.0.1.0` ~ `10.0.1.255`），AWS 都会扣掉以下 **5 个** 不能分配给 EC2：
> 1. `10.0.1.0`：网络地址（Network Address）
> 2. `10.0.1.1`：VPC 路由器保留（VPC Router）
> 3. `10.0.1.2`：AWS DNS 服务器保留（Amazon-provided DNS）
> 4. `10.0.1.3`：AWS 保留供未来使用（Future Use）
> 5. `10.0.1.255`：网络广播地址（Broadcast，虽然 VPC 内不支持广播但依然保留）
>
> **考题秒杀口诀**：题目问“某业务需要放置 50 台实例，最小应选多大的子网掩码？”——算出 `/27` 共 32 个不够，`/26` 共 `64 - 5 = 59` 个刚好够！如果题目问需要 **14 台**实例，千万别掉进 `/28`（16 个）的坑，因为 `16 - 5 = 11 < 14`，必须选 `/27`（`32 - 5 = 27` 个）！

### 2. 公网 IP vs 私网 IP（RFC 1918）

互联网 IPv4 地址早已枯竭，国际标准 **RFC 1918** 划出了三段**永久免费的私有 IP 段**，仅用于公司局域网或云上 VPC 内部通信，不能直接在公网路由：

* **`10.0.0.0/8`**（`10.0.0.0` ~ `10.255.255.255`）—— **AWS VPC 最推荐规划段**（如生产 VPC 用 `10.0.0.0/16`，测试 VPC 用 `10.1.0.0/16`）
* **`172.16.0.0/12`**（`172.16.0.0` ~ `172.31.255.255`）—— AWS 默认 VPC（Default VPC）用的就是 `172.31.0.0/16`
* **`192.168.0.0/16`**（`192.168.0.0` ~ `192.168.255.255`）—— 家用路由器常见段

> [!TIP]
> **架构师规范**：规划企业多套 VPC（开发/测试/生产）以及与本地机房打通时，**切忌 CIDR 网段重叠**（例如两边都用 `10.0.0.0/16`），否则后续做 VPC Peering 或 VPN 专线互联会直接冲突！

### 3. 路由表（Route Table）与 `0.0.0.0/0`

路由表就像快递分拣中心的“派件规则表”，决定数据包发往某个目标 IP 时该交给哪一跳（Target）：
* **`0.0.0.0/0`**：代表**所有 IPv4 地址（即整个公网 / 默认路由）**。
* **最长前缀匹配原则（Longest Prefix Match）**：当目标 IP 同时命中多条路由时，**掩码越精确（数字越大）越优先**！
  * 例：路由表有 `10.0.0.0/16 -> local` 和 `0.0.0.0/0 -> igw-12345`。访问内部数据库 `10.0.2.50` 时，同时匹配两条，但 `/16` 比 `/0` 更具体，所以优先走内网 `local`；访问 `github.com` 只匹配 `/0`，于是走互联网网关 `igw-12345`。

### 4. DNS 域名解析基础（Route 53 的前置知识）

DNS 是互联网的电话簿，负责把人类好记的域名（`api.example.jp`）翻译成机器认识的 IP 地址。常见记录类型：
* **A 记录**：域名 -> **IPv4 地址**（如 `example.jp -> 54.238.1.10`）
* **AAAA 记录**：域名 -> **IPv6 地址**
* **CNAME 记录**：域名 -> **另一个域名别名**（如 `www.example.jp -> my-alb-123.ap-northeast-1.elb.amazonaws.com`，注意标准 DNS 协议不允许在根域名 `example.jp` 上建 CNAME，AWS Route 53 为此专门提供了 **Alias 记录**！）
* **TXT 记录**：文本验证记录（常用于验证域名所有权、邮件防伪 SPF/DKIM）

### 5. Java 开发者必须倒背如流的 TCP/UDP 常见端口表

配置 AWS 安全组（Security Group）时，几乎每天都要填端口号：

| 端口 | 协议 | 用途 | 云上安全配置原则 |
| :---: | :---: | :--- | :--- |
| **22** | TCP | SSH 远程登录 Linux | **严禁对 `0.0.0.0/0` 开放！** 仅限自己 IP 或直接改用 SSM Session Manager 零端口登录 |
| **53** | TCP/UDP | DNS 域名解析 | UDP 用于常规查询，TCP 用于大数据包/区域传送 |
| **80** | TCP | HTTP 明文网页流量 | 仅放在公网负载均衡 ALB 上，且建议直接 301 重定向到 443 |
| **443** | TCP | HTTPS 加密网页/API 流量 | 生产对外暴露的唯一推荐业务端口 |
| **3306** | TCP | MySQL / Amazon Aurora MySQL | **绝对不能暴露公网！** 仅对后端应用服务器所在安全组开放 |
| **5432** | TCP | PostgreSQL / Aurora PostgreSQL | 同上，仅放行私网应用层来源 |
| **6379** | TCP | Redis / ElastiCache | 同上，仅放行私网应用层来源 |
| **8080** | TCP | Spring Boot / Tomcat 默认端口 | 藏在私有子网中，仅允许前端 Nginx / ALB 转发进入 |
| **3389** | TCP | RDP Windows 远程桌面 | 同 SSH，严禁暴露给公网 |

### 6. HTTP / HTTPS 与 TLS 证书

* **HTTP** 是明文传输，中间网络节点可随意窃听或篡改数据（包括 Cookie 和 JWT Token）。
* **HTTPS = HTTP + TLS 加密层**：通过非对称加密安全交换对称密钥，再用高效的对称加密传输业务数据，同时通过权威 CA 颁发的 **SSL/TLS 证书** 验证服务器身份防冒充。
* **云上最佳实践（TLS 卸载 / SSL Termination）**：在 AWS 中，我们通常不在 Spring Boot Tomcat 里费劲配 `.jks` 证书，而是直接用 **AWS Certificate Manager (ACM)** 免费申请并自动续期 HTTPS 证书，挂在 **ALB（负载均衡器）或 CloudFront** 上完成解密，ALB 到私有子网内的 Java 服务之间再走内网转发！

### 7. 正向代理 vs 反向代理 & 负载均衡

* **正向代理（Forward Proxy）**：站在**客户端**这一边，替客户端出去访问外部世界（例如公司内网统一代理、翻墙代理；在 AWS 中私有子网访问公网的 **NAT Gateway** 扮演类似角色）。目标服务器不知道背后真正的客户端是谁。
* **反向代理 / 负载均衡（Reverse Proxy / Load Balancer / ロードバランサー）**：站在**服务端**这一边，替后端多台 Java 机器统一接收外部请求，并按轮询/最少连接等算法分发流量、做健康检查和 HTTPS 解密（类比 Java 圈熟悉的 **Nginx**，在 AWS 中就是 **ALB / NLB**）。客户端只看到负载均衡器，完全不知道后端私有子网里有几台 Tomcat。

下面这张图串联了你在本地写的代码放到云上后，一次完整 HTTPS 请求所经过的全部网络路径：

```mermaid
flowchart LR
    Client["用户浏览器 / App"] -->|"1. DNS 查询 A/Alias 记录"| DNS["DNS 域名解析 (Route 53)"]
    Client -->|"2. HTTPS :443 (公网 IP)"| RP["反向代理 / 负载均衡 (ALB / Nginx)"]
    subgraph PrivateNet["私网区域 (RFC 1918: 10.0.0.0/16)"]
        App1["Java 应用节点 1 (10.0.10.11)"]
        App2["Java 应用节点 2 (10.0.11.12)"]
        DB["私有数据库 MySQL (10.0.20.10)"]
        App1 -->|"4. TCP :3306 (私网直连)"| DB
        App2 -->|"4. TCP :3306 (私网直连)"| DB
    end
    RP -->|"3. HTTP :8080 (内网分发)"| App1
    RP -->|"3. HTTP :8080 (内网分发)"| App2
```

---

## 四、本章基础自测题（5 题）

请先独立思考每道题，再点开折叠块核对解析。

### 题 1：新账号安全与凭证管理
某 Java 开发工程师刚刚在 AWS 创建了一个测试账号，并准备将 Spring Boot 应用部署到 EC2 上访问 S3 存储桶。以下哪项操作符合 AWS 安全最佳实践？
* A. 直接使用 Root 账号创建一对 Access Key，并写入 `application-prod.yml` 提交到公司私有 Git 仓库
* B. 为 Root 账号开启 MFA 并封存，创建日常 IAM 管理员账号进行管理；EC2 上的 Java 应用通过绑定 IAM Role 获取临时凭证访问 S3
* C. 在本地生成 Access Key 后，将私钥文件上传到 S3 公共桶中供 EC2 启动时自动下载
* D. 关闭 Root 账号密码登录，所有团队成员共用一个具备管理员权限的 IAM User 账号

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：Root 账号必须开启 MFA 并避免日常使用；在 EC2 上运行的应用程序绝不应硬编码长期 Access Key，而应附加 IAM Role 由 AWS 自动轮换临时凭证。
* **排除其他项**：A 违反了 Root 不用 AK、代码不硬编码密钥、密钥不入 Git 三条红线；C 把密钥放公网 S3 极度危险；D 违反了“一人一账号、可审计追踪”的安全原则。
</details>

### 题 2：账单防扣费陷阱
一位新手在东京区域做完 VPC 与数据库实验后，关闭（Stop）了免费套餐的 `t3.micro` EC2 实例，但月底仍然收到了约 50 美元的账单。以下哪项最可能是罪魁祸首？
* A. 创建了一个未上传任何文件的空 S3 Bucket
* B. 创建了一个 VPC 和两张路由表
* C. 实验期间在公有子网创建了一个 NAT Gateway 且实验结束后未删除
* D. 创建了两个 IAM User 和三个安全组

<details>
<summary>点击查看答案与解析</summary>

**正确答案：C**
* **解析**：NAT Gateway **不在 AWS 免费套餐内**，只要存在就按小时持续计费（东京区约 0.062 美元/小时，一个月约 45 美元以上，加上绑定的 Elastic IP 很容易达到 50 美元）。
* **排除其他项**：空 S3 Bucket、VPC、路由表、IAM 用户和安全组本身全部都是**免费**的。
</details>

### 题 3：Linux & SSH 排查
你在本机执行 `ssh -i tokyo-key.pem ec2-user@54.238.10.20` 连接新开的 EC2 时，终端报错 `WARNING: UNPROTECTED PRIVATE KEY FILE! Permissions 0644 for 'tokyo-key.pem' are too open.` 并拒绝连接。正确的修复命令是？
* A. `chmod 777 tokyo-key.pem`
* B. `chmod 400 tokyo-key.pem`
* C. `sudo systemctl restart sshd`
* D. `scp -i tokyo-key.pem ec2-user@54.238.10.20`

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：OpenSSH 客户端强制要求私钥文件不能被同组或其他用户读取。`chmod 400` 将权限收紧为“仅所有者只读”，即可立即正常连接。
* **排除其他项**：A 会把权限放得更宽（所有人可读写执行），报错更严重；C 是在连不上的远端重启服务，无济于事；D 是文件复制命令而非权限修复。
</details>

### 题 4：CIDR 与 AWS 子网保留 IP 实战
架构师正在规划一个用于部署高可用微服务集群的私有子网。业务峰值需要在这个子网内同时运行 **25 台** EC2 实例。为了尽可能节省 IP 地址空间，应选择的最小 CIDR 掩码是多少？
* A. `/28`
* B. `/27`
* C. `/26`
* D. `/24`

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：逐个套用公式 `可用 IP = 2^(32 - N) - 5`（AWS 每子网保留 5 个 IP）：
  * `/28`：`16 - 5 = 11` 个（不够 25 台）
  * **`/27`**：`32 - 5 = 27` 个（`27 >= 25`，刚好满足且最节省 IP！）
  * `/26`：`64 - 5 = 59` 个（够用但不是最小）
  * `/24`：`256 - 5 = 251` 个（过大）
</details>

### 题 5：路由表最长前缀匹配
某子网路由表包含三条规则：`10.0.0.0/16 -> local`、`10.0.2.0/24 -> peering-abc`、`0.0.0.0/0 -> igw-xyz`。当该子网中一台服务器向 IP 地址 `10.0.2.15` 发送数据包时，数据包会被路由到哪里？
* A. 走 `local`
* B. 走 `peering-abc`
* C. 走 `igw-xyz`
* D. 路由冲突，数据包被直接丢弃

<details>
<summary>点击查看答案与解析</summary>

**正确答案：B**
* **解析**：路由表采用**最长前缀匹配（Longest Prefix Match）**原则。目标地址 `10.0.2.15` 同时落在 `/0`、`/16` 和 `/24` 三个网段内，因为 `/24` 的网络前缀最长、匹配最精确，因此优先命中 `10.0.2.0/24 -> peering-abc`（注意：在真实 AWS VPC 路由表中，本地 `local` 路由通常不可被更精细路由覆盖成无关目标，但标准路由匹配原理中，更长前缀永远比更短前缀优先，理解这一原则对后续看懂 VPC Endpoint / Transit Gateway 路由至关重要）。
</details>

---

[🏠 返回目录](../README.md) | [➡️ 下一章：01. 全球基础设施与 IAM](01-iam-and-global-infrastructure.md) | [🔬 配套实验 1：账号安全与防扣费](../labs/lab01-account-security-and-budget.md)
