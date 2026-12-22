[⬅️ 上一个实验：实验 4](lab04-java-springboot-full-stack.md) | [🏠 返回目录](../README.md) | [📖 对应第 7 章](../docs/07-serverless-and-containers.md) | [➡️ 模拟卷一](../exams/mock-exam-01-secure-resilient.md)

# 实验 5：Serverless 异步解耦实战（API Gateway + Lambda + SQS + DynamoDB）

> ⏱️ **预计耗时**：50–65 分钟 | 🎯 **对应考点**：Domain 2（松耦合容错 & 死信队列 DLQ）& Domain 3（Serverless 高弹性架构）| 🌏 **实验区域**：亚太地区（东京 / `ap-northeast-1`）

## 0. 费用与防扣费评估

| 服务 | 免费套餐额度说明 | 本实验费用 |
| --- | --- | --- |
| Amazon API Gateway (HTTP API) | Free Tier 每月 100 万次请求 | **0 美元** |
| AWS Lambda | **永久免费（Always Free）**：每月 100 万次请求 + 40 万 GB-秒计算时间 | **0 美元** |
| Amazon SQS（主队列 + DLQ） | **永久免费（Always Free）**：每月 100 万次请求 | **0 美元** |
| Amazon DynamoDB（`Orders` 表） | 本实验仅写入不足 20 条测试记录（On-Demand 百万次写仅 1.25 美元，20 次写约 0.000025 美元，实际计费为 0.00 美元；注：Always Free 25 GB + 25 WCU/RCU 适用于 Provisioned 模式） | **0 美元** |
| Amazon CloudWatch Logs | **永久免费（Always Free）**：每月 5 GB 日志摄取 | **0 美元** |
| **本实验总计费用** | **全 Serverless 按量架构，无任何闲置小时费** | **0 美元（永久免费额度内）** |

> [!TIP]
> **Java 开发者的思维跃迁**：传统 Spring Boot + RabbitMQ + MySQL 架构，哪怕凌晨 3 点一个请求都没有，你也要为 EC2、MQ 集群和 RDS 持续付费。而本实验搭建的 **100% Serverless 异步解耦（`疎結合`）架构**，没人访问时一分钱不花，双十一瞬间涌入 1 万并发订单时自动扩容削峰填谷，处理失败的消息还能自动转入 **死信队列（DLQ / `デッドレターキュー`）** 防止数据丢失！

---

## 1. Serverless 异步解耦架构图

```mermaid
flowchart LR
    Client["客户端 (curl POST /orders)"]
    APIGW["HTTP API Gateway (POST /orders)"]
    Prod["Producer Lambda (order-producer-fn)"]
    SQS["SQS Standard: order-queue (Long Polling 20s / MaxReceive=3)"]
    DLQ["SQS 死信队列: order-dlq (存放毒丸失败消息)"]
    Cons["Consumer Lambda (order-consumer-fn / BatchSize=5)"]
    DDB["DynamoDB 表: Orders (PK: orderId / On-Demand)"]
    CW["CloudWatch Logs (全链路日志追踪)"]

    Client -->|"1. 同步提交订单"| APIGW
    APIGW --> Prod
    Prod -->|"2. 快速入队并返回 202 Accepted"| SQS
    SQS -->|"3. Event Source Mapping 批量拉取"| Cons
    Cons -->|"4a. 正常订单: PutItem 落库"| DDB
    SQS -.->|"4b. 消费异常重试 3 次后自动转移"| DLQ
    Prod -.->|"日志"| CW
    Cons -.->|"日志与异常堆栈"| CW
```

---

## 2. 分步操作指南

> 先确认右上角区域为 **亚太地区（东京）`ap-northeast-1`**！

### 步骤 1：创建 DynamoDB 表 `Orders`

1. 顶部搜索进入 **DynamoDB** -> 点击 **Create table（创建表）**。
2. 填写参数：
   - **Table name**：`Orders`
   - **Partition key（分区键）**：`orderId`，类型选 **`String`**
   - **Sort key**：留空
   - **Table settings**：选择 **`Customize settings`** -> 在 **Read/write capacity settings** 确认选 **`On-demand`（按需容量模式）**。
3. 其余保持默认，点击 **Create table**，等待状态变为 **`Active`**。

> [!NOTE]
> **SAA-C03 考点辨析（DynamoDB On-Demand vs Provisioned）**：
> - **On-Demand（按需模式）**：适合**流量不可预测、突发尖峰（Spiky）、全新上线业务**，完全免去预估读写容量的烦恼。
> - **Provisioned（预置模式 + Auto Scaling）**：适合**流量稳定可预测**的高吞吐业务，长期成本比 On-Demand 低，且支持预留容量（Reserved Capacity）与永久免费 25 WCU/RCU。

---

### 步骤 2：创建 SQS 死信队列 `order-dlq` 与主队列 `order-queue`

先建死信队列（因为主队列需要绑定它的 ARN）：

#### 2.1 创建死信队列 `order-dlq`

1. 顶部搜索进入 **Simple Queue Service (SQS)** -> 点击 **Create queue（创建队列）**。
2. **Type**：选择 **`Standard`**（标准队列：近乎无限吞吐、至少一次投递）。
3. **Name**：输入 **`order-dlq`**。
4. **Message retention period**：保持默认 `4 Days`（生产可设最长 `14 Days` 给运维留足排查时间）。
5. 其余保持默认，点击 **Create queue**。

#### 2.2 创建主队列 `order-queue`（开启长轮询 + 绑定 DLQ）

1. 返回 SQS 队列列表，再次点击 **Create queue**。
2. 填写核心参数：
   - **Type**：**`Standard`**
   - **Name**：**`order-queue`**
   - **Visibility timeout（可见性超时）**：填写 **`30` Seconds**
     - *说明*：实验里为了方便 1–2 分钟内亲眼见证重试 3 次进 DLQ，这里先设为 `30` 秒（配合后面 Consumer Lambda 超时 `5` 秒，正好满足 **AWS 官方推荐 `Visibility Timeout >= 6 x Lambda Timeout`** 的黄金法则！）。
   - **Receive message wait time（接收消息等待时间 / 长轮询）**：填写 **`20` Seconds**！
     - *SAA-C03 必考*：将等待时间设为 `1–20` 秒即开启 **Long Polling（长轮询）**，避免空轮询浪费 SQS 请求次数并降低延迟！
   - 展开 **Dead-letter queue（死信队列）**：
     - 选择 **`Enabled`**
     - **Choose queue**：下拉选中 **`order-dlq`**
     - **Maximum receives（最大接收次数）**：填写 **`3`**（同一条消息消费失败被投递 3 次后，自动打入 `order-dlq`！）。
3. 点击 **Create queue**。
4. 点进 `order-queue` 详情页，复制并记下它的 **URL** 和 **ARN**，稍后给 Producer 和 Consumer 使用。

---

### 步骤 3：创建 Producer Lambda（`order-producer-fn`）

> [!TIP]
> **为什么这里用 Python 3.12 写 Lambda，而不是 Java？**
> Python 3.12 可以直接在 AWS 控制台的在线代码编辑器里即写即测，免去本地打 Fat JAR / 配置 SAM 的等待，让你把 100% 精力集中在 **Serverless 解耦架构与权限流转** 上！
> **Java 生产实战补充**：在日企或 Java 团队做生产级 Lambda 时，通常配合 **AWS SAM / Spring Cloud Function**，并开启 **AWS Lambda SnapStart（支持 Java 17/21，通过 Firecracker 内存快照将 Java 冷启动从几秒压低到百毫秒级！）**——这也是 SAA-C03 与面试的热门加分点！

#### 3.1 创建函数

1. 顶部搜索进入 **Lambda** -> 点击 **Create function（创建函数）**。
2. 选择 **Author from scratch**：
   - **Function name**：`order-producer-fn`
   - **Runtime**：选择 **`Python 3.12`**
   - **Architecture**：`x86_64`（或 `arm64` Graviton 性价比更高）
   - **Execution role**：保持 `Create a new role with basic Lambda permissions`
3. 点击 **Create function**。

#### 3.2 配置环境变量与最小权限 IAM 策略

1. 在 `order-producer-fn` 页面，切换到 **Configuration（配置） -> Environment variables（环境变量）** -> 点击 **Edit -> Add environment variable**：
   - **Key**：`QUEUE_URL`
   - **Value**：粘贴步骤 2 记下的 `order-queue` **URL**（形如 `https://sqs.ap-northeast-1.amazonaws.com/123456789012/order-queue`）
   - 点击 **Save**。
2. 切换到 **Configuration -> Permissions（权限）** -> 点击 **Role name** 下的角色链接（新标签页会跳到 IAM Role 页面）：
   - 点击 **Add permissions -> Create inline policy -> JSON**，粘贴最小权限策略（替换 `<你的order-queue的ARN>`）：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowSendToOrderQueue",
            "Effect": "Allow",
            "Action": "sqs:SendMessage",
            "Resource": "<你的order-queue的ARN>"
        }
    ]
}
```

   - 命名 `allow-send-order-sqs` -> 点击 **Create policy**。

#### 3.3 贴入 Producer 代码并部署

回到 `order-producer-fn` 的 **Code（代码）** 标签页，将 `lambda_function.py` 替换为以下完整代码，然后点击 **Deploy（部署）**：

```python
import json
import os
import uuid
from datetime import datetime, timezone
import boto3

sqs = boto3.client("sqs")
QUEUE_URL = os.environ["QUEUE_URL"]


def lambda_handler(event, context):
    print("Received API Gateway event:", json.dumps(event))

    try:
        raw_body = event.get("body") or "{}"
        body = json.loads(raw_body) if isinstance(raw_body, str) else raw_body
    except json.JSONDecodeError:
        return {
            "statusCode": 400,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({"error": "Invalid JSON body"})
        }

    order_payload = {
        "orderId": body.get("orderId") or f"ORD-{uuid.uuid4().hex[:8].upper()}",
        "item": body.get("item", "AWS-SAA-Book"),
        "amount": body.get("amount", 1000),
        "fail": bool(body.get("fail", False)),
        "createdAt": datetime.now(timezone.utc).isoformat()
    }

    resp = sqs.send_message(
        QueueUrl=QUEUE_URL,
        MessageBody=json.dumps(order_payload)
    )

    print(f"Enqueued order {order_payload['orderId']} with SQS MessageId={resp['MessageId']}")

    # 异步削峰标准 HTTP 状态码：202 Accepted（请求已接收排队，尚未落库）
    return {
        "statusCode": 202,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({
            "message": "Order accepted and queued asynchronously",
            "orderId": order_payload["orderId"],
            "sqsMessageId": resp["MessageId"]
        })
    }
```

---

### 步骤 4：创建 HTTP API Gateway 暴露 `POST /orders`

1. 顶部搜索进入 **API Gateway** -> 点击 **Create API**。
2. 在 **HTTP API** 卡片点击 **Build（构建）**（⚠️ 选 **HTTP API**，不要选昂贵的 REST API——HTTP API 便宜约 70% 且延迟更低，是 SAA-C03 高频考点！）。
3. **Add integration**：点击 **Add integration** -> 类型选 **`Lambda`** -> Lambda function 选 **`order-producer-fn`** -> **API name** 填 `lab05-order-api` -> 点击 **Next**。
4. **Configure routes**：
   - **Method**：选 **`POST`**
   - **Resource path**：填 **`/orders`**
   - **Integration target**：确认选 `order-producer-fn` -> 点击 **Next**。
5. **Define stages**：保持默认 `$default` 且 **Auto-deploy = Enabled** -> 点击 **Next** -> 点击 **Create**。
6. 创建完成后，复制详情页里的 **Invoke URL**（形如 `https://abc123xyz.execute-api.ap-northeast-1.amazonaws.com`）。

---

### 步骤 5：创建 Consumer Lambda（`order-consumer-fn`）并绑定 SQS 触发器

#### 5.1 创建函数与超时设置

1. 进入 **Lambda -> Create function** -> **Author from scratch**：
   - **Function name**：`order-consumer-fn`
   - **Runtime**：**`Python 3.12`**
   - **Execution role**：`Create a new role with basic Lambda permissions` -> 点击 **Create function**。
2. 调整超时与环境变量：
   - 进入 **Configuration -> General configuration -> Edit** -> 将 **Timeout** 改为 **`5` sec**（与 SQS `30s` 可见性超时构成 1:6 标准比例！）-> **Save**。
   - 进入 **Configuration -> Environment variables -> Edit** -> 添加：
     - **Key**：`TABLE_NAME`，**Value**：`Orders` -> **Save**。

#### 5.2 配置 Consumer 最小权限（读 SQS + 写 DynamoDB）

进入 **Configuration -> Permissions** -> 点开该函数的 Execution Role -> **Add permissions -> Create inline policy -> JSON**，粘贴以下策略（替换 `<你的order-queue的ARN>` 和 `<你的Orders表ARN>`，表 ARN 形如 `arn:aws:dynamodb:ap-northeast-1:<你的12位账号ID>:table/Orders`）：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowConsumeOrderQueue",
            "Effect": "Allow",
            "Action": [
                "sqs:ReceiveMessage",
                "sqs:DeleteMessage",
                "sqs:GetQueueAttributes"
            ],
            "Resource": "<你的order-queue的ARN>"
        },
        {
            "Sid": "AllowWriteOrdersTable",
            "Effect": "Allow",
            "Action": "dynamodb:PutItem",
            "Resource": "<你的Orders表ARN>"
        }
    ]
}
```

命名 `allow-sqs-to-dynamodb` -> 点击 **Create policy**。

#### 5.3 贴入 Consumer 代码（含毒丸异常触发测试）并部署

回到 `order-consumer-fn` 的 **Code** 标签页，替换为下方代码并点击 **Deploy**：

```python
import json
import os
from datetime import datetime, timezone
import boto3

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table(os.environ["TABLE_NAME"])


def lambda_handler(event, context):
    records = event.get("Records", [])
    print(f"Polling batch of {len(records)} message(s) from SQS")

    for record in records:
        msg_id = record["messageId"]
        receive_count = record.get("attributes", {}).get("ApproximateReceiveCount", "1")
        order = json.loads(record["body"])

        print(f"Processing orderId={order['orderId']} (MsgId={msg_id}, ReceiveCount={receive_count})")

        # 故意模拟业务处理失败（毒丸消息），用于验证重试 3 次后自动进入 DLQ
        if order.get("fail") is True:
            raise RuntimeError(
                f"Simulated processing failure for poison-pill order {order['orderId']} "
                f"(attempt #{receive_count})"
            )

        # 正常订单写入 DynamoDB Orders 表
        table.put_item(
            Item={
                "orderId": order["orderId"],
                "item": order["item"],
                "amount": int(order["amount"]),
                "status": "PROCESSED",
                "createdAt": order["createdAt"],
                "processedAt": datetime.now(timezone.utc).isoformat()
            }
        )
        print(f"Successfully saved order {order['orderId']} to DynamoDB!")

    return {"processed": len(records)}
```

> [!TIP]
> **进阶考点（Partial Batch Failure）**：在生产环境中如果 `Batch size = 5` 且第 4 条失败，直接 `raise` 会导致同批前 3 条也重投（要求下游具备幂等性，本例 `put_item` 按 `orderId` 覆盖本身天然幂等！）。更高阶的做法是在 SQS Trigger 中勾选 **Report batch item failures**，并在代码里返回 `{"batchItemFailures": [{"itemIdentifier": failed_msg_id}]}`，只重投失败的那 1 条！

#### 5.4 添加 SQS Event Source Mapping 触发器

1. 在 `order-consumer-fn` 顶部架构图点击 **+ Add trigger（添加触发器）**。
2. 选择源：**`SQS`**。
3. **SQS queue**：下拉选中 **`order-queue`**。
4. **Batch size（批处理大小）**：填 **`5`**。
5. 保持 **Activate trigger** 勾选 -> 点击 **Add**。

---

### 步骤 6：端到端压测 + 亲眼见证死信队列（DLQ）容错！

#### 6.1 连续发送 5 笔正常订单，验证异步落库

在本地终端运行（将 `API_URL` 替换为你步骤 4 复制的 Invoke URL）：

```bash
export API_URL="https://<你的API_ID>.execute-api.ap-northeast-1.amazonaws.com"

for i in 1 2 3 4 5; do
  echo "--- Sending Order #${i} ---"
  curl -s -X POST "${API_URL}/orders" \
    -H "Content-Type: application/json" \
    -d "{\"orderId\":\"ORD-2026-00${i}\",\"item\":\"Tokyo-Coffee-${i}\",\"amount\":$((i * 500))}"
  echo ""
done
```

1. 你会看到 5 个请求全部毫秒级返回 `202 Accepted`（Producer 根本不等数据库，直接入队返回！）。
2. 等待约 3 秒，用 CLI 或去 **DynamoDB -> Tables -> `Orders` -> Explore table items** 查看落库结果：

```bash
aws dynamodb scan --table-name Orders --output table
```

5 笔订单全部出现，且状态均为 `PROCESSED`！

#### 6.2 发送 1 笔毒丸订单（`"fail": true`），亲眼见证 3 次重试进 DLQ！

在本地终端执行：

```bash
curl -s -X POST "${API_URL}/orders" \
  -H "Content-Type: application/json" \
  -d '{"orderId":"ORD-POISON-999","item":"Broken-Item","amount":9999,"fail":true}'
echo ""
```

接下来观察 AWS 的容错机制自动运转（约需 **90 秒**，因为 `30s 可见性超时 x 3 次接收`）：

1. 打开 **CloudWatch -> Log groups -> `/aws/lambda/order-consumer-fn`**，点进最新日志流：
   - 你会清晰看到 `ORD-POISON-999` 依次以 `attempt #1`、`attempt #2`、`attempt #3` 连续抛出 `RuntimeError`！
2. 约 90 秒后，打开 **SQS -> Queues**：
   - `order-queue` 的 `Messages available` 归零。
   - **`order-dlq`** 的 **`Messages available`** 变成了 **`1`**！
3. 点进 **`order-dlq`** -> 点击右上角 **Send and receive messages** -> 点击 **Poll for messages** -> 点开那条消息，就能看到完整的失败订单 JSON `ORD-POISON-999`！
   - *运维实战*：现实中修好 Consumer Bug 上线后，只需在 `order-dlq` 点击右上角 **Start DLQ redrive**，AWS 就能把积压在死信队列里的订单一键重新灌回 `order-queue` 重新消费，**一单不丢**！

---

## 3. 常见报错与排障指南 (Troubleshooting)

| 报错现象 | 常见原因 | 解决方案 |
| --- | --- | --- |
| `curl` 返回 `500 Internal Server Error` | Producer Lambda 的 Role 没配 `sqs:SendMessage` 或 `QUEUE_URL` 环境变量拼错 | 查看 CloudWatch `/aws/lambda/order-producer-fn` 日志精准定位报错 |
| API 返回 `202`，但 DynamoDB 一直没数据 | Consumer Lambda 的 Role 缺 `dynamodb:PutItem` 权限，或 SQS 触发器未启用 | 检查 `order-consumer-fn` 的 Configuration -> Triggers 是否 `Enabled`，并查看其 CloudWatch 日志 |
| 绑定 SQS 触发器时报错 `Cannot access SQS queue` | 还没给 Consumer Role 添加 `sqs:ReceiveMessage/DeleteMessage/GetQueueAttributes` 权限 | 先按步骤 5.2 保存完内联策略，等 5 秒 IAM 生效后再点 Add trigger |
| 毒丸订单等了很久还没进 `order-dlq` | `order-queue` 的 Visibility Timeout 设太大（例如默认 30s 需等约 90s，若设 5 分钟就要等 15 分钟） | 检查队列的 Visibility Timeout 与 Redrive Policy 的 Max receives 是否为 `3` |

---

## 4. 必做：彻底清理资源（防扣费检查清单）

虽然 Serverless 静置不收费，但保持账号干净、防止意外触发仍是好习惯，请按逆向顺序清理：

- [ ] **1. 删除 HTTP API Gateway**：进入 **API Gateway** -> 选中 `lab05-order-api` -> **Delete**。
- [ ] **2. 删除两个 Lambda 函数（会自动解绑 Event Source Mapping）**：
  - 进入 **Lambda -> Functions** -> 勾选 `order-producer-fn` 和 `order-consumer-fn` -> **Actions -> Delete**。
- [ ] **3. 删除两个 SQS 队列**：
  - 进入 **SQS -> Queues** -> 依次删除 `order-queue` 和 `order-dlq`。
- [ ] **4. 删除 DynamoDB 表**：
  - 进入 **DynamoDB -> Tables** -> 勾选 `Orders` -> 点击 **Delete**（确保不勾选 Create backup）。
- [ ] **5. 清理 CloudWatch 日志组**：
  - 进入 **CloudWatch -> Log groups** -> 勾选 `/aws/lambda/order-producer-fn` 和 `/aws/lambda/order-consumer-fn` -> **Actions -> Delete log group(s)**。
- [ ] **6. 清理两个自动生成的 IAM Role**：
  - 进入 **IAM -> Roles** -> 搜索 `order-producer-fn-role` 和 `order-consumer-fn-role` -> 删除。
- [ ] **7. 最终账单复查**：
  - 进入 **Billing and Cost Management -> Bills**（或 **Free Tier** 仪表板），核对目前整个 5 大实验系列完成后的总账单仍为 **`0.00 USD`**！

---

🎉 **恭喜你通关全部 5 个 AWS SAA-C03 零基础到全栈实战实验！** 你现在不仅懂架构图，还亲手跑通了 VPC 双 AZ 网络、CloudFront OAC、Spring Boot + 私有 RDS + IAM Role 全栈上云，以及 Serverless 异步解耦与死信队列容错。接下来，直接挑战 **[模拟卷一：安全与弹性架构](../exams/mock-exam-01-secure-resilient.md)** 检验你的真题战力吧！

[⬅️ 上一个实验：实验 4](lab04-java-springboot-full-stack.md) | [🏠 返回目录](../README.md) | [📖 对应第 7 章](../docs/07-serverless-and-containers.md) | [➡️ 模拟卷一](../exams/mock-exam-01-secure-resilient.md)
