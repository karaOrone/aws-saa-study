[🏠 返回目录](../README.md) | [📖 对应第 0 章](../docs/00-prep-account-and-basics.md) | [➡️ 下一个实验：实验 2](lab02-vpc-and-ec2-web.md)

# 实验 1：AWS 新账号安全加固、MFA、1 美元预算告警与 CLI 配置

> ⏱️ **预计耗时**：30–40 分钟 | 🎯 **对应考点**：Domain 1（安全架构 30%）& Domain 4（成本优化 20%）| 🌏 **推荐区域**：亚太地区（东京 / `ap-northeast-1` / `東京リージョン`）

## 0. 费用与防扣费评估

| 项目 | 计费说明 | 预计费用 |
| --- | --- | --- |
| IAM 用户、用户组、角色、MFA | AWS 永久免费核心安全服务 | **0 美元** |
| Billing Preferences（账单与免费套餐提醒） | 永久免费 | **0 美元** |
| AWS Budgets（仅邮件告警的成本预算） | 不配置自动动作（Budget Actions）的纯通知预算免费 | **0 美元** |
| AWS CLI v2 与 `sts get-caller-identity` | 工具与身份验证 API 永久免费 | **0 美元** |
| **本实验总计费用** | **不创建任何计算、存储或网络收费资源** | **0 美元（完全免费）** |

> [!CAUTION]
> **零基础入门第一铁律**：在启动第一台 EC2 服务器之前，**必须**先完成本实验的「Root MFA 锁定 + 预算告警 + 切换 IAM 日常管理员」三件事！这就像你拿到一台生产 Linux 服务器的 `root` 密码和公司信用卡后，第一件事不是直接跑 `java -jar`，而是配好防火墙、短信消费提醒和普通运维账号。

---

## 1. 实验目标与安全架构图

作为 Java 后端开发者，你可以这样理解本实验建立的安全体系：
- **Root 根账号（ルートユーザー）**：相当于 Linux `root` + MySQL `SUPER` + 公司财务最高权限的合体，**平时必须锁进保险箱，绝不用于日常开发，更绝不生成 Access Key**。
- **IAM 管理员用户 `dev-admin`**：相当于你日常开发的 `sudo` 账号，通过加入 `Admins` 用户组（类似 Spring Security 的 `ROLE_ADMIN`）继承权限。
- **AWS Budgets（予算アラート）**：相当于信用卡的「消费超 1 美元立刻发邮件提醒」功能，防止忘记删资源导致账单爆炸。

```mermaid
flowchart TD
    Root["Root 根账号 (最高权限 / 仅应急使用)"]
    MFA1["虚拟 MFA (Google / MS Authenticator)"]
    Billing["Billing & AWS Budgets (零支出 + 1 美元告警)"]
    Group["IAM 用户组: Admins (AdministratorAccess)"]
    User["IAM 日常账号: dev-admin + 虚拟 MFA"]
    Console["AWS 控制台登录 (通过自定义 Account Alias)"]
    CLI["本地 Mac / Windows: AWS CLI v2 (~/.aws/credentials)"]

    Root --> MFA1
    Root --> Billing
    Root --> Group
    Group --> User
    User --> Console
    User --> CLI
```

---

## 2. 实验前置准备

1. 已注册并激活一个 AWS 账号（可正常登录 AWS Management Console）。
2. 手机上安装任意一款 TOTP 动态口令 App：
   - **Google Authenticator** / **Microsoft Authenticator** / **1Password** / **Authy** 均可。
3. 一台可联网的 Mac 或 Windows 电脑（用于步骤 6 安装配置 AWS CLI v2）。

---

## 3. 分步操作指南

### 步骤 1：切换区域至亚太（东京 `ap-northeast-1`）并区分全球与区域服务

1. 使用你的 **Root user（根用户）** 邮箱和密码登录 [AWS Management Console](https://console.aws.amazon.com/)。
2. 点击页面右上角的 **区域选择器**（默认可能是 `N. Virginia / us-east-1`）。
3. 选择 **Asia Pacific (Tokyo) `ap-northeast-1`**（亚太地区（东京））。

> [!TIP]
> **为什么选东京 `ap-northeast-1`？**
> 1. 面向日本 IT 岗位（日企、乐天、Mercari、外资驻日团队等），东京区是最常用的生产区域，简历与面试中常被称为 **`東京リージョン`（Tokyo Region）**。
> 2. 从中国大陆或日本访问延迟低，后续搭建 EC2、RDS 演示站响应极快。
> 3. **SAA-C03 考点辨析**：当你进入 **IAM** 或 **Billing** 页面时，会发现右上角区域自动变成 **Global（全局）**——因为 IAM、CloudFront、Route 53、AWS Organizations 属于**全球服务**，而 EC2、VPC、RDS、Lambda 属于**区域服务（Regional）**。以后切记：创建和排查资源时，先看一眼右上角是不是 `ap-northeast-1`！

---

### 步骤 2：为 Root 根账号开启虚拟 MFA（多因素认证）

1. 在控制台顶部搜索框输入 **`IAM`** 并点击进入 **IAM** 服务页面。
2. 在 IAM 仪表板顶部，通常能直接看到安全建议卡片 **Add MFA for root user（为根用户添加 MFA）**；如果没有看到，点击右上角你的账号名 -> **Security credentials（安全凭证）**。
3. 找到 **Multi-factor authentication (MFA)** 区域，点击 **Assign MFA device（分配 MFA 设备）**。
4. 填写设备名称，例如 `root-phone-mfa`，设备类型选择 **Authenticator app（身份验证器应用）**，点击 **Next**。
5. 点击 **Show QR code（显示二维码）**，用手机上的 Authenticator App 扫码添加。
6. 连续输入 App 上生成的 **两个连续的 6 位动态验证码**（输完第 1 个等 30 秒刷新出第 2 个再输入），点击 **Add MFA**。

> [!IMPORTANT]
> **安全铁律检查**：顺手检查该页面的 **Access keys（访问密钥）** 区域，确认 Root 用户名下 **没有任何 Access Key（0 个）**。SAA-C03 考题中只要看到「给 Root 账号创建 Access Key」，直接判错！

---

### 步骤 3：开启账单提醒与允许 IAM 用户查看账单

1. 点击页面右上角的 **账号名称** -> 点击 **Account（账户）**。
2. 向下滚动找到 **IAM User and Role Access to Billing Information（IAM 用户和角色对账单信息的访问权限）**，点击右侧 **Edit（编辑）**：
   - 勾选 **Activate IAM Access（激活 IAM 访问权限）**。
   - 点击 **Update（更新）**。
   - *说明*：如果不勾选这一项，即便你后面给 `dev-admin` 赋了 `AdministratorAccess`，它也看不到账单页面！这是 AWS 默认的权限隔离设计。
3. 在左侧菜单点击 **Billing preferences（账单首选项）**，依次点击 **Edit** 并开启以下告警：
   - **Alert preferences（告警首选项）**：
     - 勾选 **Receive AWS Free Tier alerts（接收 AWS 免费套餐提醒）**，填写你常用的邮箱（免费额度用到 85% 时会自动发邮件提醒）。
     - 勾选 **Receive CloudWatch billing alerts（接收 CloudWatch 账单告警）**，点击 **Save preferences（保存首选项）**。

---

### 步骤 4：配置 AWS Budgets（零支出 + 1 美元月度成本告警）

下面我们配置两道保险（均为纯邮件通知，**0 费用**）：

#### 4.1 创建「零支出预算（Zero spend budget）」—— 一旦产生 0.01 美元立刻报警

1. 在 **Billing and Cost Management（账单和成本管理）** 左侧菜单中，点击 **Budgets（预算）**。
2. 点击右上角 **Create budget（创建预算）**。
3. 在 **Budget setup（预算设置）** 选择 **Use a template (simplified)（使用模板）**。
4. 在 **Templates** 中选择 **Zero spend budget（零支出预算）**。
5. 填写 **Budget name**：`lab-zero-spend-alert`。
6. 在 **Email recipients（电子邮件收件人）** 中输入你的邮箱地址。
7. 点击 **Create budget** 完成！只要当月费用超过 0.01 美元，AWS 就会第一时间发邮件给你。

#### 4.2 创建「1 美元月度成本预算（Monthly cost budget）」—— 掌握自定义阈值

1. 再次点击 **Create budget（创建预算）**。
2. 选择 **Customize (advanced)（自定义）** -> 选择 **Cost budget - Recommended（成本预算）** -> 点击 **Next**。
3. 填写参数：
   - **Budget name**：`lab-monthly-1usd-budget`
   - **Period（周期）**：`Monthly`（每月）
   - **Budget renewal type**：`Recurring budget`（循环预算）
   - **Budgeting method**：`Fixed`（固定金额）
   - **Enter your budgeted amount**：输入 `1`（即每月 1 美元）
   - 其余筛选范围保持默认（All AWS services），点击 **Next**。
4. 在 **Configure alerts（配置告警）** 页面，点击 **Add an alert threshold（添加告警阈值）**，添加 3 条经典规则：
   - **阈值 1**：触发条件 `80%` of budgeted amount，触发基准选 **Actual（实际费用）**，填入你的邮箱。
   - **阈值 2**：点击 **Add an alert threshold**，触发条件 `100%` of budgeted amount，触发基准选 **Actual（实际费用）**，填入你的邮箱。
   - **阈值 3**：点击 **Add an alert threshold**，触发条件 `100%` of budgeted amount，触发基准选 **Forecasted（预测费用）**，填入你的邮箱。
5. 点击 **Next** -> **Attach actions（附加操作）** 直接跳过（保持为空，避免产生操作费）-> 点击 **Next** -> 确认无误后点击 **Create budget**。

> [!TIP]
> **SAA-C03 高频对比**：
> - **AWS Budgets**：用来设置**成本/用量阈值并触发告警或预算操作**（支持实际值与预测值）。
> - **AWS Cost Explorer（コストエクスプローラー）**：用来**可视化分析历史消费趋势与预测未来 12 个月账单**。
> - **Cost and Usage Report (CUR)**：最细粒度（小时级）的账单明细，导出到 S3 后可用 Athena 做 SQL 分析。

---

### 步骤 5：创建日常 IAM 管理员用户并彻底告别 Root 登录

#### 5.1 创建用户组 `Admins`

1. 顶部搜索框进入 **IAM** -> 左侧点击 **User groups（用户组）** -> 点击 **Create group（创建组）**。
2. **User group name**：输入 `Admins`。
3. 在 **Attach permissions policies（附加权限策略）** 搜索框输入 `AdministratorAccess`，勾选 **`AdministratorAccess`**（AWS 托管策略）。
4. 点击 **Create user group**。

> [!NOTE]
> **Java 视角类比**：在 Spring Security 或 RBAC 模型里，我们总是把权限赋给 `Role/Group` 再把用户放进组，而不是直接把一堆零散权限硬挂到单个用户上。AWS IAM 最佳实践完全一致：**通过 Group 管理人类用户权限**。

#### 5.2 创建日常用户 `dev-admin`

1. 在 IAM 左侧点击 **Users（用户）** -> 点击 **Create user（创建用户）**。
2. **User name**：输入 `dev-admin`。
3. 勾选 **Provide user access to the AWS Management Console（提供对 AWS 管理控制台的用户访问权限）**：
   - 勾选 **I want to create an IAM user（我想创建一个 IAM 用户）**（注：如果是企业多账号场景，AWS 推荐使用 IAM Identity Center / SSO，个人学习账号用 IAM User 即可）。
   - **Console password**：选择 **Custom password（自定义密码）**，设置一个强密码。
   - 取消勾选 *Users must create a new password at next sign-in*（自己用可以不强迫首次重置）。
4. 点击 **Next** -> 在权限页选择 **Add user to group（将用户添加到组）** -> 勾选 **`Admins`** -> 点击 **Next** -> 点击 **Create user**。
5. **保存登录信息**：下载 `.csv` 文件或记下 **Console sign-in URL**。

#### 5.3 配置账户别名（Account Alias）

1. 在 IAM 左侧点击 **Dashboard（仪表板）**。
2. 在右侧 **AWS Account** 卡片中，找到 **Account Alias（账户别名）**，点击 **Create（创建）**。
3. 输入一个全球唯一的英文别名，例如 `java-saa-你的名字拼音-2026`，点击 **Save changes**。
4. 现在你会得到一个更好记的登录地址：`https://<你的别名>.signin.aws.amazon.com/console`。

#### 5.4 退出 Root，改用 `dev-admin` 登录并开启 MFA

1. 点击右上角账号名 -> **Sign out（注销）**。
2. 打开刚才的 **Account Alias 登录地址**（或在登录页选择 **IAM user**，填入你的 12 位 Account ID 或别名）。
3. 使用用户名 `dev-admin` 和你设置的密码登录！
4. 登录后确认右上角区域是 **`ap-northeast-1`（东京）**。
5. 进入 **IAM -> Users -> `dev-admin` -> Security credentials（安全凭证）** -> 点击 **Assign MFA device**，同样用手机 Authenticator App 给 `dev-admin` 绑定虚拟 MFA（设备名 `dev-admin-mfa`）。

---

### 步骤 6：安装 AWS CLI v2 并配置本地身份验证

接下来的 4 个实验以及日常工作都会用到 AWS CLI（命令行工具）。

#### 6.1 安装 AWS CLI v2

- **macOS（推荐 Homebrew）**：

```bash
brew install awscli
aws --version
```

- **Windows（PowerShell 使用 winget）**：

```powershell
winget install Amazon.AWSCLI
# 安装后重新打开一个 PowerShell 窗口执行：
aws --version
```

预期输出类似：`aws-cli/2.x.x Python/3.x.x ...`

#### 6.2 为 `dev-admin` 生成 Access Key

1. 使用 `dev-admin` 在控制台进入 **IAM -> Users -> `dev-admin` -> Security credentials**。
2. 向下滚动到 **Access keys**，点击 **Create access key（创建访问密钥）**。
3. 使用场景选择 **Command Line Interface (CLI)**，勾选下方确认复选框，点击 **Next** -> 可选填写描述 `local-mac-cli` -> 点击 **Create access key**。
4. 页面会展示 **Access key ID** 和 **Secret access key**（注意：Secret key 关闭页面后无法再查看，但不要明文截图发到网盘或微信！）。

> [!CAUTION]
> **Java 开发者防泄密红线**：
> - **绝对不要**把 `Access key ID` 和 `Secret access key` 写进 `application.yml`、Java 代码或提交到 GitHub 公开仓库！
> - 黑客有自动化爬虫实时扫描 GitHub，公开的 AWS Key 通常在 **5 分钟内** 就会被盗去开几百台 GPU 实例挖矿，一夜欠费上万美元！
> - 在云端 EC2 / Lambda / ECS 运行的代码，后续实验 2、4、5 会教你用 **IAM Role（无需任何 Key）** 访问 AWS。

#### 6.3 配置并验证 AWS CLI

在终端执行：

```bash
aws configure
```

按提示依次输入：

```text
AWS Access Key ID [None]: AKIAxxxxxxxxxxxxxxxx
AWS Secret Access Key [None]: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Default region name [None]: ap-northeast-1
Default output format [None]: json
```

运行以下两条命令验证配置成功（完全免费）：

```bash
# 1. 验证当前 CLI 身份（类似 Linux 的 whoami）
aws sts get-caller-identity

# 2. 查看 AWS 区域列表（验证网络与权限正常）
aws ec2 describe-regions --output table
```

预期 `aws sts get-caller-identity` 返回类似 JSON：

```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/dev-admin"
}
```

> [!TIP]
> **加固本地凭证文件权限（macOS / Linux）**：执行 `chmod 600 ~/.aws/credentials ~/.aws/config`，确保只有当前系统用户可读。

---

## 4. 常见报错与排障指南 (Troubleshooting)

| 现象 / 报错信息 | 常见原因 | 解决方案 |
| --- | --- | --- |
| 用 `dev-admin` 登录打不开 Billing 页面，提示 `You need permissions` | 忘记在 Root 账号开启「允许 IAM 访问账单」 | 临时切回 Root 登录 -> 右上角 **Account** -> 开启 **Activate IAM Access** -> 重新用 `dev-admin` 登录 |
| 绑定 MFA 时提示验证码无效 | 手机系统时间与网络时间不同步，或两次输入了同一个 6 位码 | 将手机时钟设为「自动同步网络时间」，等待 30 秒刷新出第二个不同的 6 位码再提交 |
| `aws sts get-caller-identity` 报 `InvalidClientTokenId` | Access Key 粘贴时多出空格或换行 | 重新执行 `aws configure` 粘贴，或检查 `~/.aws/credentials` |
| `aws` 命令提示 `command not found` | 安装 CLI 后未刷新 Shell 环境变量 | 关闭终端重开；macOS Apple Silicon 检查 `/opt/homebrew/bin` 是否在 `PATH` 中 |

---

## 5. 必做：安全复查与防扣费检查清单

本实验未创建任何收费资源，无需删除操作，但请逐项完成以下**安全落地核验**，再进入实验 2：

- [ ] **已退出 Root 账号**，此后所有实验均使用 `dev-admin` 登录操作。
- [ ] **Root 账号与 `dev-admin` 均已绑定虚拟 MFA**，且 Root 账号名下 Access Key 数量为 `0`。
- [ ] **Billing Preferences** 中已勾选 `Receive AWS Free Tier alerts` 和 `Receive CloudWatch billing alerts`。
- [ ] **AWS Budgets** 中已创建 `lab-zero-spend-alert` 和 `lab-monthly-1usd-budget`，且邮箱填写无误。
- [ ] 本地终端执行 `aws sts get-caller-identity` 成功返回 `user/dev-admin`，且默认区域为 `ap-northeast-1`。
- [ ] 已确认没有任何 AK/SK 保存在 Git 仓库或云笔记公开目录中。

[🏠 返回目录](../README.md) | [📖 对应第 0 章](../docs/00-prep-account-and-basics.md) | [➡️ 下一个实验：实验 2](lab02-vpc-and-ec2-web.md)
