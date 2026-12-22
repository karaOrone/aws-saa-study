[⬅️ 上一个实验：实验 1](lab01-account-security-and-budget.md) | [🏠 返回目录](../README.md) | [📖 对应第 2 章](../docs/02-vpc-networking.md) | [➡️ 下一个实验：实验 3](lab03-s3-cloudfront-static-site.md)

# 实验 2：从零手建双 AZ VPC 网络 + 安全组 + EC2 上线与 SSM 无密钥登录

> ⏱️ **预计耗时**：50–60 分钟 | 🎯 **对应考点**：Domain 1（网络安全）& Domain 2（多可用区高可用）| 🌏 **实验区域**：亚太地区（东京 / `ap-northeast-1`）

## 0. 费用与防扣费评估

| 资源 | Free Tier 免费情况说明 | 本实验费用 |
| --- | --- | --- |
| VPC、子网、路由表、Internet Gateway、安全组、NACL | AWS 网络基础组件永久免费 | **0 美元** |
| EC2 实例（1 台标注 `Free tier eligible` 的 `t2.micro` 或 `t3.micro`） | 免费套餐额度内（老账号 12 个月每月 750 小时；新套餐抵扣额度内） | **0 美元** |
| EBS 根卷（8 GB `gp3`） | 免费套餐包含 30 GB EBS 额度 | **0 美元** |
| 公有子网自动分配的临时公网 IPv4 | 随免费套餐 EC2 运行（750 小时/月免费额度内） | **0 美元** |
| IAM Role + Systems Manager Session Manager | 标准托管实例免费 | **0 美元** |
| **本实验总计费用** | **严格按步骤做完并在实验结束后清理** | **0 美元（Free Tier）** |

> [!WARNING]
> **防扣费核心避坑（必读！）**：
> 1. **本实验故意不创建 NAT Gateway！** 因为 NAT Gateway 不在免费套餐内，东京区每小时约 `0.062 美元`（一个月哪怕没跑流量也会扣 ~45 美元）。本实验用 **0 美元** 带你完整练透双 AZ 公私有子网、IGW、路由表、SG、NACL 与 SSM Session Manager！
> 2. **不要手动申请未绑定的 Elastic IP（弹性公网 IP）**。未绑定到运行中实例的 EIP 按 `0.005 美元/小时` 计费。
> 3. 启动 EC2 时，务必认准实例类型旁边带有 **`Free tier eligible`（符合免费套餐条件）** 标签的型号（东京区通常是 `t2.micro` 或 `t3.micro`）。

---

## 1. 实验网络架构图

这是日企和 AWS 生产项目中最标准的「双可用区（Multi-AZ / `マルチAZ`）公私有隔离」VPC 骨架。注意：**东京区（`ap-northeast-1`）面向新账号提供的常用可用区是 `ap-northeast-1a`、`ap-northeast-1c`、`ap-northeast-1d`**（没有 `1b`）。

```mermaid
flowchart TD
    User["你的电脑 / 浏览器 (HTTP 80 / SSH 22 / SSM)"]
    IGW["Internet Gateway: lab02-igw"]

    subgraph VPC["VPC: lab02-vpc (10.0.0.0/16)"]
        PubRT["公有路由表: lab02-public-rt (0.0.0.0/0 → lab02-igw)"]
        PriRT["私有路由表: lab02-private-rt (仅 10.0.0.0/16 → local)"]

        subgraph AZA["可用区 ap-northeast-1a"]
            PubA["公有子网 lab02-public-a (10.0.1.0/24)"]
            EC2["EC2: lab02-web-server (Nginx + web-sg + ec2-ssm-role)"]
            PriA["私有子网 lab02-private-a (10.0.11.0/24 / 预留给 RDS)"]
        end

        subgraph AZC["可用区 ap-northeast-1c"]
            PubB["公有子网 lab02-public-b (10.0.2.0/24)"]
            PriB["私有子网 lab02-private-b (10.0.12.0/24 / 预留给 RDS 备库)"]
        end
    end

    User --> IGW
    IGW --> PubRT
    PubRT --> PubA
    PubRT --> PubB
    PubA --> EC2
    PriRT --> PriA
    PriRT --> PriB
```

> [!NOTE]
> **Java 开发者类比理解**：
> - **VPC** = 公司机房里给你划出来的专属私有局域网（`10.0.0.0/16` 共 65,536 个私网 IP）。
> - **Public Subnet（公有子网）** = 接了路由器出口（`IGW`）的 DMZ 区，适合放负载均衡 ALB 或跳板机。
> - **Private Subnet（私有子网）** = 彻底断绝公网入站的内网区，生产环境放 Spring Boot 容器和 MySQL 数据库。
> - **Security Group（`セキュリティグループ`）** = 绑定在服务器网卡上的**有状态防火墙**（类似 `firewalld`），放行入站后回程响应自动放行。

---

## 2. 分步操作指南

> 先确认：你已使用 **`dev-admin`** 登录控制台，且右上角区域为 **亚太地区（东京）`ap-northeast-1`**！

### 步骤 1：手动创建 VPC（拒绝一键向导，彻底吃透每一根网线）

1. 顶部搜索框输入 **`VPC`** 并进入 VPC 控制台。
2. 左侧点击 **Your VPCs（您的 VPC）** -> 点击右上角 **Create VPC（创建 VPC）**。
3. 顶部选择 **VPC only（仅 VPC）**（注意：不要选 `VPC and more`，手动建一次你就能永远记住路由表怎么连！）。
4. 填写参数：
   - **Name tag**：`lab02-vpc`
   - **IPv4 CIDR block**：`IPv4 CIDR manual input` -> 输入 `10.0.0.0/16`
   - **IPv6 CIDR block**：`No IPv6 CIDR block`
   - **Tenancy（租户）**：`Default`（千万别选 Dedicated，专享主机极贵！）
5. 点击 **Create VPC**。
6. **开启 DNS 主机名（重要）**：选中刚创建的 `lab02-vpc` -> 点击右上角 **Actions（操作）** -> **Edit VPC settings（编辑 VPC 设置）** -> 勾选 **Enable DNS hostnames（启用 DNS 主机名）** -> 点击 **Save**。
   - *说明*：开启后，EC2 才会有自动分配的公网 DNS 域名，后续实验 4 的 RDS 也强依赖此设置。

---

### 步骤 2：跨双 AZ 创建 4 个子网（2 公 + 2 私）

1. 左侧点击 **Subnets（子网）** -> 点击 **Create subnet（创建子网）**。
2. **VPC ID** 下拉选择 `lab02-vpc`。
3. 依次点击 **Add new subnet**，一次性按如下规划填写 4 个子网：

| 子网名称（Subnet name） | 可用区（Availability Zone） | IPv4 CIDR 块 | 用途 |
| --- | --- | --- | --- |
| `lab02-public-a` | `ap-northeast-1a` | `10.0.1.0/24` | 公有子网 A（放本实验 EC2） |
| `lab02-public-b` | `ap-northeast-1c` | `10.0.2.0/24` | 公有子网 B（高可用双 AZ 冗余） |
| `lab02-private-a` | `ap-northeast-1a` | `10.0.11.0/24` | 私有子网 A（无公网路由） |
| `lab02-private-b` | `ap-northeast-1c` | `10.0.12.0/24` | 私有子网 B（无公网路由） |

4. 点击 **Create subnet** 完成创建。
5. **为两个公有子网开启「自动分配公网 IPv4」**：
   - 分别勾选 `lab02-public-a` -> 点击 **Actions** -> **Edit subnet settings** -> 勾选 **Enable auto-assign public IPv4 address** -> **Save**。
   - 对 `lab02-public-b` 重复同样操作。
   - *两个私有子网不要勾选！*

> [!TIP]
> **SAA-C03 经典数字题**：每个 `/24` 子网共有 256 个 IP，但 AWS 控制台里显示「可用 IPv4 地址」是 **`251` 个**，因为 AWS 在每个子网固定保留 **5 个 IP**（网络地址 `.0`、VPC 路由器 `.1`、DNS `.2`、未来预留 `.3`、广播地址 `.255`）。

---

### 步骤 3：配置 Internet Gateway（IGW）与公私有路由表

> **核心概念**：一个子网叫不叫「公有子网」，**不取决于它的名字里带不带 `public`**，而取决于它关联的路由表里**有没有指向 IGW 的默认路由 `0.0.0.0/0`**！

#### 3.1 创建并挂载 Internet Gateway

1. 左侧点击 **Internet gateways（互联网网关）** -> 点击 **Create internet gateway**。
2. **Name tag**：输入 `lab02-igw` -> 点击 **Create internet gateway**。
3. 创建完成后，点击顶部绿色提示栏的 **Attach to a VPC（附加到 VPC）**（或通过 Actions -> Attach to VPC）。
4. 选择 `lab02-vpc` -> 点击 **Attach internet gateway**。

#### 3.2 创建公有路由表 `lab02-public-rt`

1. 左侧点击 **Route tables（路由表）** -> 点击 **Create route table**。
2. **Name**：`lab02-public-rt`，**VPC**：选 `lab02-vpc` -> 点击 **Create route table**。
3. 进入 `lab02-public-rt` 详情页：
   - 切换到 **Routes（路由）** 标签页 -> 点击 **Edit routes** -> 点击 **Add route**：
     - **Destination**：`0.0.0.0/0`
     - **Target**：选择 `Internet Gateway` -> 选中 `lab02-igw`
     - 点击 **Save changes**。
   - 切换到 **Subnet associations（子网关联）** 标签页 -> 在 **Explicit subnet associations** 点击 **Edit subnet associations**：
     - 勾选 `lab02-public-a` 和 `lab02-public-b` -> 点击 **Save associations**。

#### 3.3 确认私有路由表 `lab02-private-rt`

1. 回到 **Route tables** 列表，找到 `lab02-vpc` 自动生成的那个 **Main（主路由表）**，把它的名称（铅笔图标）改为 `lab02-private-rt`。
2. 点进它的 **Routes** 标签页确认：**只有一条 `10.0.0.0/16 -> local`**（表示只能在 VPC 内部互通，彻底断绝外网直连）。
3. 切换到 **Subnet associations** -> **Edit subnet associations** -> 显式勾选 `lab02-private-a` 和 `lab02-private-b` -> **Save associations**。

---

### 步骤 4：创建有状态安全组 `web-sg`

1. 在 VPC 左侧点击 **Security groups（安全组）** -> 点击 **Create security group**。
2. 填写基础信息：
   - **Security group name**：`web-sg`
   - **Description**：`Allow SSH from My IP and HTTP for Lab02 Web Server`
   - **VPC**：先点 `x` 删除默认的 Default VPC，再下拉选择 **`lab02-vpc`**！（新手最常踩坑：忘了换 VPC！）
3. 配置 **Inbound rules（入站规则）**，点击 **Add rule** 添加 2 条：
   - **规则 1**：Type 选 `SSH`（端口 22），Source 选 **`My IP`**（只允许你当前公网 IP 连接 SSH，最小权限原则！）。
   - **规则 2**：Type 选 `HTTP`（端口 80），Source 选 `Anywhere-IPv4`（`0.0.0.0/0`）或 `My IP`。
4. 查看 **Outbound rules（出站规则）**：默认 `All traffic -> 0.0.0.0/0` 保持不动。
   - *有状态特性*：即使你把出站规则全删掉，已经从 80 端口进来的浏览器请求，其 HTTP 响应包**依然能自动放行回去**！（而 EC2 主动发往外网 `dnf install` 下载 Nginx 则需要出站放行，所以保持默认出站即可。）
5. 点击 **Create security group**。

---

### 步骤 5：创建 IAM Role（用于 SSM 无密钥运维）并启动 EC2

#### 5.1 创建 `ec2-ssm-role`

1. 顶部搜索进入 **IAM** -> 左侧 **Roles（角色）** -> 点击 **Create role（创建角色）**。
2. **Trusted entity type**：选 `AWS service`。
3. **Use case**：选 **`EC2`** -> 点击 **Next**。
4. 在权限策略搜索框输入 `AmazonSSMManagedInstanceCore`，勾选 **`AmazonSSMManagedInstanceCore`** -> 点击 **Next**。
5. **Role name**：输入 `ec2-ssm-role` -> 点击 **Create role**。

#### 5.2 启动 EC2 实例并注入 User Data（含 IMDSv2 元数据调用）

1. 顶部搜索进入 **EC2**（确认右上角是 `ap-northeast-1`！）-> 点击 **Launch instance（启动实例）**。
2. 逐项配置：
   - **Name**：`lab02-web-server`
   - **AMI**：保持默认 **Amazon Linux 2023 AMI**（标注 `Free tier eligible`）
   - **Instance type**：选择标注 **`Free tier eligible`** 的 **`t2.micro`** 或 **`t3.micro`**
   - **Key pair (login)**：点击 **Create new key pair** -> 名称 `lab02-key` -> 类型 `RSA` -> 格式 `.pem`（Mac/Win10+ OpenSSH 通用）-> 点击 **Create key pair**（自动下载 `lab02-key.pem`，妥善放好）。
   - **Network settings（点击右上角 Edit）**：
     - **VPC**：选择 `lab02-vpc`
     - **Subnet**：选择 `lab02-public-a`
     - **Auto-assign public IP**：确认是 **`Enable`**
     - **Firewall (security groups)**：选择 **Select existing security group** -> 选中 **`web-sg`**
   - **Configure storage**：保持默认 `8 GiB gp3`（免费套餐内）。
   - 展开最底部的 **Advanced details（高级详细信息）**：
     - **IAM instance profile**：下拉选择 **`ec2-ssm-role`**！
     - 滚动到最底部的 **User data（用户数据）**，完整粘贴下方 Shell 脚本：

```bash
#!/bin/bash
dnf update -y
dnf install -y nginx
systemctl enable nginx
systemctl start nginx

# 使用 SAA-C03 推荐的安全方式 IMDSv2 (先获取 Token 再查元数据)
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
INSTANCE_ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)
LOCAL_IP=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/local-ipv4)

cat <<EOF > /usr/share/nginx/html/index.html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>AWS Lab 02 - EC2 Web Server</title>
  <style>
    body { font-family: -apple-system, sans-serif; max-width: 680px; margin: 60px auto; padding: 24px; background: #f5f7fa; }
    .card { background: #fff; border-radius: 12px; padding: 28px; box-shadow: 0 4px 16px rgba(0,0,0,0.08); }
    h1 { color: #ff9900; margin-top: 0; }
    code { background: #eef2f7; padding: 3px 8px; border-radius: 4px; color: #1f2937; }
  </style>
</head>
<body>
  <div class="card">
    <h1>🎉 恭喜！你的第一台 AWS EC2 网页上线成功</h1>
    <p><strong>实例 ID (Instance ID):</strong> <code>${INSTANCE_ID}</code></p>
    <p><strong>所在可用区 (Availability Zone):</strong> <code>${AZ}</code></p>
    <p><strong>VPC 内网 IP (Private IPv4):</strong> <code>${LOCAL_IP}</code></p>
    <p>本页面由 EC2 User Data 自动安装 Nginx 并调用 IMDSv2 元数据接口生成。</p>
  </div>
</body>
</html>
EOF
```

3. 点击右侧 **Launch instance**，等待约 1–2 分钟，直到实例状态变为 **`Running`** 且 **Status check** 显示 `2/2 checks passed`（或 `3/3`）。

> [!TIP]
> **SAA-C03 考点植入**：为什么上面的脚本没有直接 `curl http://169.254.169.254/latest/meta-data/...`，而是多了一步 `PUT /latest/api/token`？因为 Amazon Linux 2023 默认强制启用 **IMDSv2**（基于 Session Token），能有效防御 SSRF（服务端请求伪造）漏洞窃取 IAM Role 临时凭证！考试中遇到「保护 EC2 元数据防 SSRF」，秒选 **Enforce IMDSv2**！

---

### 步骤 6：验证网页访问 + 两种远程登录方式（SSH vs SSM）

#### 6.1 浏览器访问 Web 页面

1. 在 EC2 实例列表中选中 `lab02-web-server`，复制下方的 **Public IPv4 address**。
2. 在浏览器地址栏手动输入 **`http://<你的公网IP>`**（⚠️ 注意是 **`http://`**，不是 `https://`，因为我们还没配 443 证书！）。
3. 你将看到橙色标题的欢迎页，展示该 EC2 的 Instance ID、`ap-northeast-1a` 和 `10.0.1.x` 内网 IP！

#### 6.2 方式一：传统 SSH 密钥登录

在本地终端进入存放 `lab02-key.pem` 的目录并执行：

```bash
chmod 400 lab02-key.pem
ssh -i lab02-key.pem ec2-user@<你的EC2公网IP>

# 登录后检查 Nginx 状态与本机路由
systemctl status nginx --no-pager
ip addr show
exit
```

#### 6.3 方式二：AWS Systems Manager Session Manager 无密钥安全登录（SAA 必考！）

1. 回到 EC2 控制台，选中 `lab02-web-server` -> 点击右上角 **Connect（连接）**。
2. 切换到 **Session Manager** 标签页（Amazon Linux 2023 已预装 SSM Agent，且我们挂载了 `ec2-ssm-role`，约 2 分钟后按钮会变亮）。
3. 点击 **Connect（连接）** -> 浏览器直接弹出一个纯 Web 终端！
4. 在 Web 终端里执行：

```bash
whoami
curl -s http://localhost | grep -E "Instance ID|Availability Zone"
```

> [!IMPORTANT]
> **为什么日企与 SAA-C03 强烈推崇 Session Manager？**
> 1. **彻底关闭 22 端口**：无需在安全组暴露 SSH 端口，也不需要花钱维护 Bastion Host（跳板机）。
> 2. **无需分发 `.pem` 私钥**：避免员工离职私钥外泄，全部通过 IAM 权限控制。
> 3. **操作审计合规**：所有敲过的命令都可以自动记录到 CloudWatch Logs 或 S3，满足金融/日企审计要求！

#### 6.4 用 AWS CLI 验证实例信息

在本地终端运行：

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=lab02-web-server" "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].{ID:InstanceId,AZ:Placement.AvailabilityZone,PrivateIP:PrivateIpAddress,PublicIP:PublicIpAddress}" \
  --output table
```

---

### 步骤 7：进阶排障小实验（亲眼体会 SG 有状态 vs NACL 无状态）

做完这两个 3 分钟小测试，你做 SAA-C03 网络题绝对不再犹豫！

#### 小测试 A：删掉安全组 80 端口，体验「静默丢包」

1. 进入 **VPC -> Security groups -> `web-sg` -> Inbound rules -> Edit inbound rules**。
2. 删除 `HTTP (80)` 这条规则并点击 **Save rules**。
3. 刷新浏览器 `http://<公网IP>`：你会发现浏览器一直在转圈（超时 Timeout），**不会立刻报错 Connection Refused**——因为安全组拒绝流量时是静默丢包（Drop），避免暴露端口信息。
4. **恢复**：重新把 `HTTP (80)` 规则加回来，刷新浏览器立即恢复！
5. *顺手验证 SSM 的威力*：你也可以把 `SSH (22)` 删掉，发现本地 `ssh` 连不上了，但控制台的 **Session Manager 依然能正常连上**（因为 SSM Agent 是 EC2 主动走 443 出站连 AWS 端点，不需要任何入站端口！）。

#### 小测试 B：用 NACL 显式拒绝（Explicit Deny）封禁自己 IP

1. 进入 **VPC -> Network ACLs（网络 ACL）**，找到关联着 `lab02-vpc` 的默认 NACL。
2. 点击 **Inbound rules -> Edit inbound rules -> Add new rule**：
   - **Rule number**：`50`（必须小于默认放行规则 `100`！）
   - **Type**：`HTTP (80)`
   - **Source**：填入 `<你当前的公网IP>/32`（可在 `https://checkip.amazonaws.com` 查到）
   - **Allow / Deny**：选 **`Deny`**
   - 点击 **Save changes**。
3. 刷新浏览器 `http://<公网IP>`：立即无法访问！
   - **考点核心**：**安全组（SG）只支持 Allow 规则，不能拉黑单个 IP；需要封禁恶意 IP 必须用 NACL（子网级）或 AWS WAF（应用层）！** NACL 按规则编号**从小到大**匹配，命中 `50` 就直接拒绝，不再看 `100`。
4. **恢复**：删除刚加的 `50` 号 Deny 规则并保存。

---

## 3. 常见报错与排障指南 (Troubleshooting)

| 现象 | 排查方向 | 解决办法 |
| --- | --- | --- |
| 浏览器访问 `http://<公网IP>` 一直转圈超时 | 1. 误用了 `https://`；2. `web-sg` 没开 80；3. 路由表没加 `0.0.0.0/0 -> igw` | 逐一核对协议头、安全组入站、公有子网是否关联了 `lab02-public-rt` |
| Session Manager 按钮灰掉不可点击 | 1. 启动未满 2 分钟；2. 没挂载 `ec2-ssm-role`；3. EC2 无法出站访问公网 | 等待 2 分钟刷新；若忘记挂 Role，可在 EC2 -> Actions -> Security -> Modify IAM role 补挂后重启实例 |
| `ssh` 报错 `Permissions 0644 for 'lab02-key.pem' are too open` | 私钥文件权限太宽，OpenSSH 拒绝使用 | Mac/Linux 执行 `chmod 400 lab02-key.pem` |
| 页面显示 Nginx 默认页而不是我们的卡片 | User Data 还在执行中（约需 60 秒） | 登录 EC2 查看执行日志：`sudo cat /var/log/cloud-init-output.log` |

---

## 4. 必做：彻底清理资源（防扣费检查清单）

> [!CAUTION]
> **请严格按照以下逆向依赖顺序清理！** VPC 里只要还残留 EC2 或自定义安全组/IGW，删除 VPC 时就会报错依赖冲突。

- [ ] **1. 终止 EC2 实例**：进入 **EC2 -> Instances** -> 勾选 `lab02-web-server` -> **Instance state -> Terminate (delete) instance** -> 等待约 1 分钟直到状态变为 **`Terminated`**（注意不是 `Stopped`！Stop 仍会保留 EBS 卷）。
- [ ] **2. 删除安全组**：进入 **VPC -> Security groups** -> 勾选 `web-sg` -> **Actions -> Delete security groups**（注：VPC 的 `default` 安全组随 VPC 一起自动删，不用手动删）。
- [ ] **3. 分离并删除 Internet Gateway**：进入 **VPC -> Internet gateways** -> 勾选 `lab02-igw` -> **Actions -> Detach from VPC** -> 再点 **Actions -> Delete internet gateway**。
- [ ] **4. 删除子网**：进入 **VPC -> Subnets** -> 勾选 `lab02-public-a`、`lab02-public-b`、`lab02-private-a`、`lab02-private-b` -> **Actions -> Delete subnet**。
- [ ] **5. 删除自定义路由表**：进入 **VPC -> Route tables** -> 勾选 `lab02-public-rt` -> **Actions -> Delete route table**（主路由表 `lab02-private-rt` 会随 VPC 一同删除）。
- [ ] **6. 删除 VPC**：进入 **VPC -> Your VPCs** -> 勾选 `lab02-vpc` -> **Actions -> Delete VPC**。
- [ ] **7. 清理辅助资源（可选，0 费用但保持账号整洁）**：
  - 删除 EC2 Key Pair `lab02-key`（并删掉本地 `lab02-key.pem`）。
  - 删除 IAM Role `ec2-ssm-role`（如短期内还要练可保留）。
- [ ] **8. 最终防扣费复核（最关键一步！）**：
  - 确认 **EC2 -> Instances (running)** = **`0`**
  - 确认 **EC2 -> Volumes** = **`0`**
  - 确认 **EC2 -> Elastic IPs** = **`0`**
  - 确认 **VPC -> NAT gateways** = **`0`**

[⬅️ 上一个实验：实验 1](lab01-account-security-and-budget.md) | [🏠 返回目录](../README.md) | [📖 对应第 2 章](../docs/02-vpc-networking.md) | [➡️ 下一个实验：实验 3](lab03-s3-cloudfront-static-site.md)
