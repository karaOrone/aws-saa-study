[⬅️ 上一个实验：实验 2](lab02-vpc-and-ec2-web.md) | [🏠 返回目录](../README.md) | [📖 对应第 4 章](../docs/04-s3-and-storage.md) | [➡️ 下一个实验：实验 4](lab04-java-springboot-full-stack.md)

# 实验 3：S3 私有存储桶 + 生命周期 + 预签名 URL + CloudFront OAC 全球加速站

> ⏱️ **预计耗时**：45–55 分钟 | 🎯 **对应考点**：Domain 1（安全访问控制）、Domain 3（全球边缘加速）& Domain 4（存储生命周期降本）| 🌏 **存储桶区域**：亚太地区（东京 / `ap-northeast-1`）

## 0. 费用与防扣费评估

| 服务 | 免费套餐说明 | 本实验费用 |
| --- | --- | --- |
| Amazon S3 存储与请求 | Free Tier 含 5 GB 标准存储 + 20,000 次 GET + 2,000 次 PUT | **0 美元** |
| S3 预签名 URL & 生命周期策略配置 | 策略配置与生成签名 URL 本身免费 | **0 美元** |
| Amazon CloudFront 分发 + OAC | **永久免费（Always Free）**：每月 1 TB 出站流量 + 1,000 万次 HTTP/HTTPS 请求 | **0 美元** |
| CloudFront 缓存刷新（Invalidation） | 每月前 1,000 条刷新路径永久免费 | **0 美元** |
| **本实验总计费用** | **不启用 AWS WAF 的前提下全程 0 费用** | **0 美元（完全免费）** |

> [!CAUTION]
> **创建 CloudFront 时的唯一付费陷阱！**
> 在创建 CloudFront Distribution 页面中，有一个 **Web Application Firewall (WAF)** 选项，AWS 有时会默认推荐开启安全保护——**务必选择 `Do not enable security protections`（不启用安全保护）！** 因为 AWS WAF 不在免费套餐内（每条 Web ACL 约 5 美元/月 + 每条规则 1 美元/月）。

---

## 1. 实验架构图与 SAA-C03 核心考点

在现代云架构（以及 SAA-C03 考试）中，托管前端 SPA（React/Vue）或静态资源，**绝不应该把 S3 桶设为公开可读**，标准答案永远是：**私有 S3（Block All Public Access = ON）+ CloudFront + OAC（Origin Access Control）**！

```mermaid
flowchart LR
    User["全球用户浏览器"]
    CF["CloudFront 边缘节点 (HTTPS + 缓存)"]
    OAC["OAC (SigV4 签名认证)"]
    S3["私有 S3 存储桶 (ap-northeast-1 / Block All Public Access = ON)"]
    Policy["S3 Bucket Policy (仅放行指定 CloudFront Distribution ARN)"]
    Direct["绕过 CDN 直接访问 S3 URL"]

    User -->|"HTTPS (HTTP 自动跳转)"| CF
    CF --> OAC
    OAC -->|"带签名的私密回源请求"| Policy
    Policy --> S3
    Direct -->|"403 AccessDenied 拦截"| S3
```

> [!NOTE]
> **Java 开发者类比理解**：
> - **S3 私有桶 + CloudFront OAC** = 把静态文件藏在内网文件服务器里禁止直连，只允许前置的全球分布式 Nginx CDN 节点带着 HMAC 签名（`SigV4`）回源拉取并缓存。
> - **Presigned URL（预签名 URL）** = 类似 Java 后端生成的带过期时间的 JWT 临时下载令牌，前端拿到后直接去 S3 下载大文件，**不占 Spring Boot 一丝带宽和内存**！

---

## 2. 分步操作指南

### 步骤 1：创建严格私有的 S3 存储桶（开启版本控制与默认加密）

1. 确认已用 `dev-admin` 登录，右上角区域选择 **亚太地区（东京）`ap-northeast-1`**。
2. 顶部搜索进入 **S3** -> 点击 **Create bucket（创建存储桶）**。
3. 填写参数：
   - **AWS Region**：确认 `ap-northeast-1`
   - **Bucket type**：`General purpose`（通用桶）
   - **Bucket name**：全局必须唯一（全小写、数字、短横线），例如：`saa-lab03-static-<你的名字拼音>-2026`
   - **Object Ownership**：保持默认 `ACLs disabled (recommended)`（AWS 最佳实践：用 Bucket Policy 替代旧版 ACL）
   - **Block Public Access settings for this bucket**：**保持全部勾选 `Block all public access`（阻止所有公开访问）！**
   - **Bucket Versioning（存储桶版本控制）**：选择 **`Enable`（启用）**（后续配合生命周期规则和防误删）
   - **Default encryption（默认加密）**：保持默认 **SSE-S3 (`Amazon S3 managed keys`)**，Bucket Key 保持 `Enable`。
4. 点击 **Create bucket**。

---

### 步骤 2：准备并上传静态文件，验证公网直连被拦截

#### 2.1 在本地创建测试网页和 SVG 图片

在本地新建一个临时目录 `lab03-site`，放入以下两个文件：

**文件 1：`index.html`**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>AWS SAA Lab 03 - S3 + CloudFront OAC</title>
  <style>
    body { font-family: -apple-system, BlinkMacSystemFont, sans-serif; max-width: 720px; margin: 48px auto; padding: 24px; background: #0f172a; color: #f8fafc; }
    .box { background: #1e293b; border: 1px solid #334155; border-radius: 14px; padding: 32px; }
    .badge { display: inline-block; background: #f59e0b; color: #0f172a; font-weight: bold; padding: 4px 12px; border-radius: 999px; font-size: 13px; }
    h1 { margin-top: 16px; color: #38bdf8; }
    img { max-width: 100%; border-radius: 8px; margin-top: 16px; background: #fff; padding: 12px; }
  </style>
</head>
<body>
  <div class="box">
    <span class="badge">版本 v1.0 · Tokyo ap-northeast-1</span>
    <h1>🚀 S3 私有桶 + CloudFront OAC 全球加速站</h1>
    <p>如果你看到这个页面且浏览器地址栏有 HTTPS 小锁，说明：</p>
    <ul>
      <li>S3 存储桶保持 100% 私有（Block All Public Access = ON）</li>
      <li>CloudFront 通过 OAC (SigV4) 安全回源并完成了全球边缘缓存</li>
    </ul>
    <img src="./aws-arch.svg" alt="CloudFront OAC 架构示意图" />
  </div>
</body>
</html>
```

**文件 2：`aws-arch.svg`**

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="600" height="140" viewBox="0 0 600 140">
  <rect width="600" height="140" rx="10" fill="#f8fafc"/>
  <rect x="25" y="40" width="140" height="60" rx="8" fill="#0ea5e9"/>
  <text x="95" y="75" font-size="15" fill="#fff" text-anchor="middle" font-family="sans-serif">User (HTTPS)</text>
  <line x1="165" y1="70" x2="225" y2="70" stroke="#334155" stroke-width="2"/>
  <rect x="225" y="40" width="150" height="60" rx="8" fill="#8b5cf6"/>
  <text x="300" y="67" font-size="14" fill="#fff" text-anchor="middle" font-family="sans-serif">CloudFront Edge</text>
  <text x="300" y="86" font-size="12" fill="#e2e8f0" text-anchor="middle" font-family="sans-serif">+ OAC (SigV4)</text>
  <line x1="375" y1="70" x2="435" y2="70" stroke="#334155" stroke-width="2"/>
  <rect x="435" y="40" width="140" height="60" rx="8" fill="#16a34a"/>
  <text x="505" y="67" font-size="14" fill="#fff" text-anchor="middle" font-family="sans-serif">Private S3</text>
  <text x="505" y="86" font-size="11" fill="#dcfce7" text-anchor="middle" font-family="sans-serif">Public Blocked</text>
</svg>
```

#### 2.2 上传文件（控制台或 CLI 任选）

用我们在实验 1 配好的 AWS CLI 一键上传更痛快：

```bash
# 替换为你自己的桶名称
export BUCKET_NAME="saa-lab03-static-<你的名字拼音>-2026"

aws s3 cp ./index.html s3://${BUCKET_NAME}/index.html --content-type "text/html; charset=utf-8"
aws s3 cp ./aws-arch.svg s3://${BUCKET_NAME}/aws-arch.svg --content-type "image/svg+xml"
aws s3 ls s3://${BUCKET_NAME}/
```

#### 2.3 验证私有隔离生效

1. 在 S3 控制台点进你的桶 -> 点击 `index.html` -> 复制 **Object URL**（形如 `https://<bucket>.s3.ap-northeast-1.amazonaws.com/index.html`）。
2. 粘贴到浏览器打开：你会看到 XML 报错 **`<Code>AccessDenied</Code>`**！
   - 这证明我们的桶非常安全，公网绝对无法直接偷窥里面的文件。

---

### 步骤 3：体验 S3 预签名 URL（Presigned URL）限时授权

> **真实 Java 业务场景**：你的 Spring Boot 系统里，付费会员要下载一份私有 PDF 合同或私有视频。如果让文件流经 Java 服务器转发，宽带费和 JVM 内存都会爆炸。正确架构是：Spring Boot 校验会员登录态后，用 AWS SDK 算一个有效期 5 分钟的 **Presigned URL** 返回给前端，前端直连 S3 下载！

在终端运行：

```bash
aws s3 presign s3://${BUCKET_NAME}/index.html --expires-in 300 --region ap-northeast-1
```

1. 终端会输出一条带有 `X-Amz-Signature=...&X-Amz-Expires=300` 的超长 URL。
2. 复制到浏览器打开：你会发现 `index.html` 居然能打开了！（注：页面里的 `aws-arch.svg` 会裂开，因为预签名 URL 是**针对单个对象**精确授权的，绝不会把整个桶暴露出去！）
3. 你可以试着生成一个 `--expires-in 15`（15 秒过期）的链接，等 20 秒再刷新，就能亲眼看到 **`Request has expired`**！

> [!TIP]
> **SAA-C03 考点**：预签名 URL 继承的是**生成它的 IAM 身份的权限**。如果使用 EC2 IAM Role 生成预签名 URL，且该 Role 的临时凭证提前过期，即使 URL 设定了 7 天有效期也会提前失效！

---

### 步骤 4：配置 S3 生命周期规则（Lifecycle）实现自动降本

假设我们希望冷数据自动归档省钱，并清理旧版本避免存储费暗涨：

1. 在 S3 存储桶详情页，切换到 **Management（管理）** 标签页。
2. 在 **Lifecycle rules（生命周期规则）** 区域点击 **Create lifecycle rule**。
3. 填写配置：
   - **Lifecycle rule name**：`archive-and-cleanup`
   - **Rule scope**：选择 **Apply to all objects in the bucket**，勾选下方确认复选框。
   - **Lifecycle rule actions（勾选以下 3 项）**：
     1. ✅ **Move current versions of objects between storage classes**
     2. ✅ **Permanently delete noncurrent versions of objects**
     3. ✅ **Delete expired object delete markers or incomplete multipart uploads**
4. 填写对应天数：
   - **Transition current versions**：
     - 规则 1：选择 **`Standard-IA`** -> 天数输入 **`30`**（SAA 考点：Standard-IA 最短计费周期 30 天，且小于 128 KB 的小文件不适合转 IA，勾选确认框即可）
     - 点击 **Add transition**：选择 **`Glacier Flexible Retrieval`** -> 天数输入 **`90`**
   - **Permanently delete noncurrent versions**：天数输入 **`30`**（历史旧版本保留 30 天后自动清理，防止版本控制无限吃存储！）
   - **Delete incomplete multipart uploads**：勾选 **Delete incomplete multipart uploads**，天数输入 **`7`**（SAA-C03 高频省钱考点：自动清理大文件断点续传失败残留的碎片！）。
5. 查看页面底部的 **Timeline summary（时间线预览）**，点击 **Create rule**。

---

### 步骤 5：创建 CloudFront Distribution + OAC 绑定私有 S3

1. 顶部搜索进入 **CloudFront**（注意右上角变成 **Global**）-> 点击 **Create distribution（创建分配）**。
2. **Origin（源站）配置**：
   - **Origin domain**：点击输入框，下拉选中你的 S3 存储桶（形如 `<bucket>.s3.ap-northeast-1.amazonaws.com`）。
   - **Origin access（源访问控制）**：选择 **`Origin access control settings (recommended)`**！
   - 点击 **Create new OAC（创建新 OAC）** -> 名称默认即可 -> Signing behavior 保持 **`Sign requests (recommended)`** -> 点击 **Create**。
   - （注意下方会出现黄色提示：`You must update the S3 bucket policy`，创建完 Distribution 后我们会一键复制过去！）
3. **Default cache behavior（默认缓存行为）**：
   - **Viewer protocol policy**：选择 **`Redirect HTTP to HTTPS`**（强制全站 HTTPS！）。
   - **Allowed HTTP methods**：保持 `GET, HEAD`。
   - **Cache key and origin requests**：保持默认 `CachingOptimized`。
4. **Web Application Firewall (WAF)**：
   - ⚠️ **务必选择 `Do not enable security protections`（不启用安全保护）！防止扣费！**
5. **Settings（设置）**：
   - **Default root object（默认根对象）**：输入 **`index.html`**！（⚠️ 非常关键！如果不填，访问根域名会报 `AccessDenied`！）
   - 其余保持默认即可。
6. 点击最下方 **Create distribution**。

#### 5.1 将自动生成的 OAC Bucket Policy 贴入 S3

1. 创建后页面顶部会立刻出现一个提示横幅：**`The S3 bucket policy needs to be updated`**，点击里面的 **`Copy policy`** 按钮！
2. 点击横幅里的链接（或自己打开 S3 控制台）回到你的存储桶 -> 切换到 **Permissions（权限）** 标签页。
3. 找到 **Bucket policy（存储桶策略）** -> 点击 **Edit** -> 粘贴刚才复制的 JSON，看起来应该类似下面这样：

```json
{
    "Version": "2008-10-17",
    "Id": "PolicyForCloudFrontPrivateContent",
    "Statement": [
        {
            "Sid": "AllowCloudFrontServicePrincipal",
            "Effect": "Allow",
            "Principal": {
                "Service": "cloudfront.amazonaws.com"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::你的桶名称/*",
            "Condition": {
                "StringEquals": {
                    "AWS:SourceArn": "arn:aws:cloudfront::你的12位账号ID:distribution/你的分配ID"
                }
            }
        }
    ]
}
```

4. 点击 **Save changes**。
   - **读懂策略考点**：`Condition` 里的 `AWS:SourceArn` 防止了「混淆代理人攻击（Confused Deputy）」，确保**只有你自己的这个 CloudFront Distribution** 能读取桶内文件，别人的 CloudFront 即使知道你的桶名也读不到！

---

### 步骤 6：验证 HTTPS 加速访问与缓存刷新（Invalidation）

#### 6.1 访问全球加速站

1. 回到 CloudFront 控制台，等待你的 Distribution 的 **Last modified** 从 `Deploying` 变为具体日期时间（约 2–4 分钟）。
2. 复制 **Distribution domain name**（例如 `d1234abcd5678.cloudfront.net`）。
3. 在浏览器打开 `http://d1234abcd5678.cloudfront.net`：
   - 观察地址栏自动从 `http://` 跳转成 **`https://`**！
   - 页面和 `aws-arch.svg` 图片完整呈现，显示 **`版本 v1.0`**！
4. 用命令行验证缓存命中状态（连续运行两次）：

```bash
curl -I https://你的域名.cloudfront.net/
```

查看响应头中的 `x-cache`：
- 第一次请求：`x-cache: Miss from cloudfront`（边缘节点回源拉取 S3）
- 第二次请求：`x-cache: Hit from cloudfront`（直接由东京边缘节点毫秒级返回！）

#### 6.2 更新文件并演示 Invalidation（缓存失效刷新）

1. 修改本地 `index.html`，把 `版本 v1.0` 改成 **`版本 v2.0 (缓存已刷新!)`**，重新上传覆盖：

```bash
aws s3 cp ./index.html s3://${BUCKET_NAME}/index.html --content-type "text/html; charset=utf-8"
```

2. 此时在浏览器强刷 `https://你的域名.cloudfront.net/`：你会发现显示的**依然是 `版本 v1.0`**！因为 CloudFront 边缘节点还在使用旧缓存（默认 TTL 24 小时）。
3. 在 CloudFront 控制台点进你的 Distribution -> 切换到 **Invalidations（失效）** 标签页 -> 点击 **Create invalidation**。
4. 在 **Add object paths** 输入：

```text
/index.html
```

5. 点击 **Create invalidation**，等待约 20–30 秒状态变为 `Completed`。
6. 再次刷新浏览器：立刻看到 **`版本 v2.0 (缓存已刷新!)`**！

> [!TIP]
> **SAA-C03 性能优化技巧**：虽然每月前 1,000 次 Invalidation 免费，但在高频发版的前端项目里，最佳实践是给静态资源加**版本号/哈希文件名**（例如 `app.8f3a1c.js`），只对 `index.html` 做短缓存或 Invalidation，既省刷新费又秒级生效！

---

## 3. 常见报错与排障指南 (Troubleshooting)

| 报错现象 | 原因 | 解决方法 |
| --- | --- | --- |
| 访问 `https://xxx.cloudfront.net/` 报 `403 AccessDenied` | 1. 忘了设置 `Default root object = index.html`；2. 忘了把 OAC Policy 贴到 S3 Bucket Policy | 检查 CloudFront **General -> Settings -> Default root object**，并核对 S3 Bucket Policy 里的桶名与 Distribution ARN |
| 访问 `https://xxx.cloudfront.net/` 出现下载弹窗而不是渲染网页 | 上传 `index.html` 时 Content-Type 成了 `binary/octet-stream` | 上传时带 `--content-type "text/html; charset=utf-8"`，并在 CloudFront 刷新 `/index.html` |
| 删除 S3 桶时报错 `The bucket you tried to delete is not empty`，明明里面看不到文件 | 开启了 **Versioning（版本控制）**，桶里还藏着非当前版本和删除标记（Delete Markers） | 先点 S3 列表顶部的 **Empty（清空）** 按钮，或打开右上角 **Show versions** 开关把隐藏版本全删干净 |

---

## 4. 必做：彻底清理资源（防扣费检查清单）

> [!IMPORTANT]
> CloudFront 必须先 **Disable（禁用）** 并等待部署完成后，才能 **Delete（删除）**。

- [ ] **1. 禁用并删除 CloudFront Distribution**：
  - 进入 **CloudFront -> Distributions** -> 勾选你的分发 -> 点击 **Disable**。
  - 等待约 3–5 分钟，直到状态变为 `Disabled` 且 `Last modified` 不再显示 `Deploying`。
  - 再次勾选 -> 点击 **Delete** 彻底删除。
- [ ] **2. 删除 OAC（可选，保持整洁）**：
  - 在 CloudFront 左侧点击 **Origin access** -> 勾选刚才新建的 OAC -> 点击 **Delete**。
- [ ] **3. 清空含历史版本的 S3 存储桶**：
  - 进入 **S3 -> Buckets** -> 选中 `saa-lab03-static-...` -> 点击右上角 **Empty（清空）** -> 输入 `permanently delete` 确认清空（此操作会自动清空所有当前版本、历史版本和删除标记）。
- [ ] **4. 删除 S3 存储桶**：
  - 返回桶列表 -> 选中该桶 -> 点击 **Delete** -> 输入桶名确认删除。
- [ ] **5. 最终复核**：
  - 确认 **CloudFront -> Distributions** 列表为空（或不含本实验分发）。
  - 确认 **AWS WAF** 未创建任何 Web ACL。

[⬅️ 上一个实验：实验 2](lab02-vpc-and-ec2-web.md) | [🏠 返回目录](../README.md) | [📖 对应第 4 章](../docs/04-s3-and-storage.md) | [➡️ 下一个实验：实验 4](lab04-java-springboot-full-stack.md)
