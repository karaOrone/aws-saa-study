[⬅️ 上一个实验：实验 3](lab03-s3-cloudfront-static-site.md) | [🏠 返回目录](../README.md) | [📖 对应第 5 章](../docs/05-databases-and-caching.md) | [➡️ 下一个实验：实验 5](lab05-serverless-lambda-sqs-dynamodb.md)

# 实验 4（Java 开发专属综合实战）：Spring Boot + RDS MySQL + S3 + IAM Role 全栈上云

> ⏱️ **预计耗时**：70–90 分钟 | 🎯 **对应考点**：Domain 1（安全组互引 & 无密钥 IAM Role）、Domain 2（私有子网数据库）、Domain 3（托管关系型数据库）| 🌏 **实验区域**：亚太地区（东京 / `ap-northeast-1`）

## 0. 费用与防扣费评估

| 资源 | 免费套餐配置要求 | 本实验费用 |
| --- | --- | --- |
| VPC / 子网 / IGW / 路由表 / 安全组 / DB Subnet Group | 基础网络组件永久免费（**本实验不创建 NAT Gateway**） | **0 美元** |
| EC2（1 台标注 `Free tier eligible` 的 `t2.micro` 或 `t3.micro`） | Free Tier 额度内（每月 750 小时） | **0 美元** |
| RDS MySQL（**必须选 `Free tier` 模板**、`db.t3.micro` 或 `db.t4g.micro`、单 AZ、20 GiB 存储） | Free Tier 额度内（每月 750 小时 + 20 GB 存储） | **0 美元** |
| 私有 S3 存储桶 + IAM Role | Free Tier 额度内（5 GB 存储） | **0 美元** |
| **本实验总计费用** | **严格按下方避坑选项创建，并在实验完立刻删除 RDS 与 EC2** | **0 美元（Free Tier）** |

> [!CAUTION]
> **RDS 防扣费五条红线（创建 RDS 时务必逐项核对！）**：
> 1. **模板必须选 `Free tier`**：切勿手滑点到 `Production` 或 `Dev/Test`，否则默认开启高配机型和多可用区！
> 2. **必须是 Single-AZ（单可用区）**：Multi-AZ 会额外起一台热备库，不在免费套餐内。
> 3. **取消勾选 `Enable storage autoscaling`（关闭存储自动扩展）**，存储固定填 `20 GiB`。
> 4. **关闭 `Performance Insights` / `Enhanced monitoring`（关闭增强监控）**，避免产生额外监控与 CloudWatch 费用。
> 5. **实验结束后必须彻底 `Delete` RDS（不是 Stop！）**：RDS 暂停（Stop）7 天后 AWS 会**自动帮你重启**并开始计费；删除时务必**取消勾选 `Create final snapshot`** 和 **`Retain automated backups`**，否则残留快照会按 GB 持续扣存储费！

---

## 1. 全栈架构图（Java 后端上云标准姿势）

本实验直接打通 Java 工程师在日企/云原生面试中最常被追问的三大核心设计：
1. **数据库绝不暴露公网**：RDS MySQL 部署在私有子网（`Public access = No`），公网黑客连端口都扫不到。
2. **安全组引用安全组（SG-to-SG）**：RDS 的 `3306` 端口不写死某台 EC2 的 IP，而是直接放行 `springboot-sg`——未来 EC2 自动扩缩容（Auto Scaling）换多少 IP 都能无缝连通！
3. **代码里零 AK/SK（Zero Hardcoded Credentials）**：Spring Boot 使用 AWS SDK v2 默认凭证链，自动从 EC2 挂载的 `springboot-ec2-role` 换取短期 STS 凭证操作 S3，彻底杜绝密钥泄露！

```mermaid
flowchart LR
    Client["开发者电脑 (curl / Postman)"]
    IGW["Internet Gateway"]

    subgraph VPC["VPC: lab04-vpc (10.10.0.0/16 / ap-northeast-1)"]
        subgraph PubSub["公有子网 ap-northeast-1a (10.10.1.0/24)"]
            EC2["EC2: Spring Boot 3 + Corretto 17 (springboot-sg / 8080)"]
            Role["IAM Role: springboot-ec2-role (仅授 S3 指定桶最小权限)"]
        end

        subgraph PriSub["私有子网 (跨 1a & 1c DB Subnet Group)"]
            RDS["RDS MySQL 8.0 Single-AZ (rds-mysql-sg / Public Access = No)"]
        end
    end

    S3["私有 S3 存储桶 (Block All Public Access = ON)"]

    Client -->|"HTTP 8080 / SSH 22"| IGW
    IGW --> EC2
    EC2 -.->|"IMDSv2 自动获取临时凭证"| Role
    EC2 -->|"MySQL 3306 (Source 填 springboot-sg)"| RDS
    EC2 -->|"HTTPS 443 (AWS SDK v2 无 AK/SK)"| S3
```

---

## 2. 实验前置准备

本地电脑需要安装：
- **JDK 17+**（本地编译打包用）与 **Maven 3.8+**（执行 `java -version` 和 `mvn -version` 确认）。
- 已完成实验 1，持有 `dev-admin` 账号和配置好的 AWS CLI v2。

---

## 3. 分步操作指南

> 先确认右上角区域为 **亚太地区（东京）`ap-northeast-1`**！

### 步骤 1：准备双 AZ VPC 与「安全组互引」规则

#### 1.1 快速创建双 AZ VPC（禁用 NAT Gateway，0 费用）

既然你在实验 2 已经亲手连过每一条路由表，这里我们可以用向导 1 分钟搭好同款双 AZ 网络：

1. 进入 **VPC -> Create VPC** -> 顶部选择 **`VPC and more`**。
2. 逐项检查（**特别注意 NAT Gateways 选 None！**）：
   - **Name tag auto-generation**：输入 `lab04`
   - **IPv4 CIDR block**：`10.10.0.0/16`
   - **Number of Availability Zones (AZs)**：`2`（确保跨 `ap-northeast-1a` 和 `ap-northeast-1c`）
   - **Number of public subnets**：`2`
   - **Number of private subnets**：`2`
   - **NAT gateways**：⚠️ **必须选 `None`！（选了立刻按小时扣费！）**
   - **VPC endpoints**：选 **`None`**
   - **DNS options**：勾选 **`Enable DNS hostnames`** 和 **`Enable DNS resolution`**
3. 点击 **Create VPC**，等待几秒自动创建完成。
4. 进入 **VPC -> Subnets**，选中生成的两个公有子网（`lab04-subnet-public1-...` 和 `lab04-subnet-public2-...`），分别点击 **Actions -> Edit subnet settings**，勾选 **`Enable auto-assign public IPv4 address`** -> **Save**。

#### 1.2 创建 RDS DB Subnet Group（双 AZ 私有子网组）

> **SAA-C03 考点**：即使创建 Single-AZ 单节点 RDS，AWS 也**强制要求** DB Subnet Group 至少覆盖 **2 个可用区**（方便未来一键升级 Multi-AZ）。

1. 顶部搜索进入 **RDS** -> 左侧点击 **Subnet groups（子网组）** -> 点击 **Create DB subnet group**。
2. 填写参数：
   - **Name**：`lab04-rds-subnet-group`
   - **Description**：`Private subnets across 2 AZs for Lab04 RDS`
   - **VPC**：选择 `lab04-vpc`
   - **Availability Zones**：勾选 `ap-northeast-1a` 和 `ap-northeast-1c`
   - **Subnets**：⚠️ **只勾选那 2 个 `private` 私有子网**（不要选 public 子网！）。
3. 点击 **Create**。

#### 1.3 创建两个安全组（核心最佳实践：SG-to-SG 引用）

进入 **VPC -> Security groups -> Create security group**：

1. **安全组 A：`springboot-sg`**（给 EC2 应用服务器用）
   - **VPC**：选 `lab04-vpc`
   - **Inbound rules**：
     - `SSH (22)` -> Source 选 **`My IP`**
     - `Custom TCP` -> 端口 **`8080`** -> Source 选 **`My IP`**（只允许你自己电脑测接口）
   - 点击 **Create security group**，记下它的 ID（形如 `sg-0abc1234...`）。

2. **安全组 B：`rds-mysql-sg`**（给私有 RDS MySQL 用）
   - **VPC**：选 `lab04-vpc`
   - **Inbound rules**：点击 **Add rule**
     - **Type**：选择 **`MYSQL/Aurora`**（端口自动填 `3306`）
     - **Source**：先选 `Custom`，在输入框里**直接搜索并选中刚才创建的 `springboot-sg`（`sg-0abc1234...`）！**
     - *绝不填 `0.0.0.0/0`，也不填具体 IP！*
   - 点击 **Create security group**。

---

### 步骤 2：在私有子网创建 Free Tier RDS MySQL 8.0

1. 进入 **RDS -> Databases -> Create database（创建数据库）**。
2. 严格按以下清单配置（每一步都关系到 **0 美元账单**）：
   - **Choose a database creation method**：`Standard create`
   - **Engine options**：选择 **`MySQL`**（版本选默认 8.0.x 即可）
   - **Templates**：⚠️ **务必点选 `Free tier`（免费套餐）！**
   - **DB instance identifier**：`lab04-mysql`
   - **Master username**：`admin`
   - **Credentials management**：选 `Self managed`，设置 Master password，例如 `JavaSaaLab2026!`（记好，稍后配置环境变量用）
   - **Instance configuration**：选 Burstable classes 下的 **`db.t3.micro`** 或 **`db.t4g.micro`**（控制台选了 Free tier 后会自动过滤出免费型号）
   - **Storage**：
     - Storage type：`gp2` 或 `gp3`，Allocated storage：**`20` GiB**
     - ⚠️ 展开 Storage autoscaling，**取消勾选 `Enable storage autoscaling`**
   - **Connectivity（网络与隔离）**：
     - **Virtual private cloud (VPC)**：选择 **`lab04-vpc`**
     - **DB subnet group**：选择 **`lab04-rds-subnet-group`**
     - **Public access**：选择 **`No`**（彻底隐藏在私有子网！）
     - **VPC security group**：选择 `Choose existing`，**点 `x` 删掉 `default`**，下拉选中 **`rds-mysql-sg`**！
   - **Monitoring / Database Insights**：
     - ⚠️ 确认 **Turn off / 取消勾选** `Performance Insights` 和 `Enhanced monitoring`
   - 展开最底部的 **Additional configuration（其他配置）**：
     - **Initial database name（初始数据库名称）**：填入 **`demo_db`**（⚠️ 必填！否则 Spring Boot 启动连库会报 `Unknown database 'demo_db'`）
     - **Automated backups**：取消勾选 `Enable automated backups`（或 Retention period 选 `0 days`，避免实验删除后残留备份存储）
     - **Deletion protection**：确保**未勾选**（方便实验后一键清理）
3. 页面最底部查看 **Estimated monthly costs**，确认显示符合 Free Tier 条件后点击 **Create database**。
4. 创建约需 **5–8 分钟**。趁着等待时间，我们先去完成步骤 3 和步骤 4！

---

### 步骤 3：创建私有 S3 存储桶与最小权限 IAM Role

#### 3.1 创建私有 S3 桶

1. 进入 **S3 -> Create bucket**（区域 `ap-northeast-1`）。
2. **Bucket name**：`saa-lab04-app-<你的名字拼音>-2026`（全局唯一）。
3. 保持 **Block all public access = ON** -> 点击 **Create bucket**。

#### 3.2 创建最小权限 IAM Role：`springboot-ec2-role`

1. 进入 **IAM -> Roles -> Create role**。
2. Trusted entity：`AWS service` -> Use case：**`EC2`** -> 点击 **Next**。
3. 在权限策略页先勾选两个托管策略（方便运维与监控）：
   - **`AmazonSSMManagedInstanceCore`**（支持 Session Manager 登录）
   - **`CloudWatchAgentServerPolicy`**（演示运维日志与监控策略）
4. 点击 **Next** -> **Role name**：`springboot-ec2-role` -> 点击 **Create role**。
5. 点进刚建好的 `springboot-ec2-role` -> 在 **Permissions policies** 点击 **Add permissions -> Create inline policy（创建内联策略）** -> 切换到 **JSON** 标签页，粘贴以下**严格限定到单桶的最小权限策略**（把 `<你的桶名>` 替换为实际桶名！）：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowLab04BucketObjectRW",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject"
            ],
            "Resource": "arn:aws:s3:::<你的桶名>/*"
        },
        {
            "Sid": "AllowLab04BucketList",
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::<你的桶名>"
        }
    ]
}
```

6. 点击 **Next** -> Policy name 填 `lab04-s3-least-privilege` -> 点击 **Create policy**。

> [!IMPORTANT]
> **面试加分点（最小权限原则 / `最小権限の原則`）**：面试官问「Java 应用如何访问 S3」，千万别答「挂一个 `AmazonS3FullAccess` 策略」或「把 AK/SK 放进配置文件」，标准答案是：**给计算节点（EC2/ECS Task）绑定 IAM Role，并在 Policy 中把 `Resource` 精确限定到目标 Bucket ARN 及所需的 `PutObject/GetObject` 动作！**

---

### 步骤 4：编写极简 Spring Boot 3 (Java 17) 全栈演示程序

在本地电脑新建目录 `aws-springboot-demo`，目录结构如下：

```text
aws-springboot-demo/
├── pom.xml
└── src/main/
    ├── java/com/example/awsdemo/
    │   ├── AwsDemoApplication.java
    │   ├── Note.java
    │   ├── NoteRepository.java
    │   └── DemoController.java
    └── resources/
        └── application-prod.yml
```

#### 4.1 `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.5</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>aws-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>aws-demo</name>

    <properties>
        <java.version>17</java.version>
        <aws-sdk.version>2.29.12</aws-sdk.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>software.amazon.awssdk</groupId>
                <artifactId>bom</artifactId>
                <version>${aws-sdk.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>
        <!-- AWS SDK v2 for S3：自动通过 EC2 IAM Role 获取短期凭证，无需 AK/SK -->
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>s3</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

#### 4.2 `src/main/resources/application-prod.yml`

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://${DB_HOST}:3306/demo_db?useSSL=true&requireSSL=false&allowPublicKeyRetrieval=true&serverTimezone=Asia/Tokyo
    username: ${DB_USER}
    password: ${DB_PASS}
    hikari:
      maximum-pool-size: 5
      minimum-idle: 2
      connection-timeout: 10000
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true

aws:
  s3:
    bucket: ${S3_BUCKET}
```

#### 4.3 启动类与实体类

**`AwsDemoApplication.java`**

```java
package com.example.awsdemo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class AwsDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(AwsDemoApplication.class, args);
    }
}
```

**`Note.java`**

```java
package com.example.awsdemo;

import jakarta.persistence.*;
import java.time.Instant;

@Entity
@Table(name = "notes")
public class Note {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 120)
    private String title;

    @Column(nullable = false, length = 500)
    private String content;

    private Instant createdAt = Instant.now();

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public String getContent() { return content; }
    public void setContent(String content) { this.content = content; }
    public Instant getCreatedAt() { return createdAt; }
}
```

**`NoteRepository.java`**

```java
package com.example.awsdemo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface NoteRepository extends JpaRepository<Note, Long> {
}
```

#### 4.4 核心控制器：`DemoController.java`

重点看 `S3Client.builder().region(Region.AP_NORTHEAST_1).build()` —— **一行密码和密钥都没写！**

```java
package com.example.awsdemo;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.*;
import software.amazon.awssdk.core.sync.RequestBody;
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.s3.S3Client;
import software.amazon.awssdk.services.s3.model.PutObjectRequest;

import java.nio.charset.StandardCharsets;
import java.time.Instant;
import java.util.List;
import java.util.Map;

@RestController
@RequestMapping("/api")
public class DemoController {

    private final NoteRepository noteRepository;
    private final S3Client s3Client;

    @Value("${aws.s3.bucket}")
    private String bucketName;

    public DemoController(NoteRepository noteRepository) {
        this.noteRepository = noteRepository;
        // 关键点：不传入任何 AccessKey/SecretKey！
        // AWS SDK v2 DefaultCredentialsProvider 会自动调用 EC2 IMDSv2 获取 IAM Role 临时凭证
        this.s3Client = S3Client.builder()
                .region(Region.AP_NORTHEAST_1)
                .build();
    }

    @GetMapping("/health")
    public Map<String, Object> health() {
        return Map.of("status", "UP", "region", "ap-northeast-1", "timestamp", Instant.now().toString());
    }

    // 接口 1：向私有子网的 RDS MySQL 写入一条记录
    @PostMapping("/notes")
    public Note createNote(@RequestBody Note note) {
        return noteRepository.save(note);
    }

    // 接口 2：从 RDS MySQL 查询所有记录
    @GetMapping("/notes")
    public List<Note> listNotes() {
        return noteRepository.findAll();
    }

    // 接口 3：通过 EC2 IAM Role 免密钥向私有 S3 桶上传文件
    @PostMapping("/files")
    public Map<String, String> uploadTextFile(
            @RequestParam(defaultValue = "hello.txt") String name,
            @RequestBody String body) {

        String objectKey = "uploads/" + System.currentTimeMillis() + "-" + name;
        PutObjectRequest request = PutObjectRequest.builder()
                .bucket(bucketName)
                .key(objectKey)
                .contentType("text/plain; charset=utf-8")
                .build();

        s3Client.putObject(request, RequestBody.fromString(body, StandardCharsets.UTF_8));
        return Map.of(
                "message", "Uploaded to private S3 via EC2 IAM Role (No AK/SK!)",
                "bucket", bucketName,
                "key", objectKey
        );
    }
}
```

#### 4.5 本地打包 JAR

在 `aws-springboot-demo` 目录执行：

```bash
mvn clean package -DskipTests
ls -lh target/aws-demo-0.0.1-SNAPSHOT.jar
```

---

### 步骤 5：启动 EC2、安装 Corretto 17 并用 `systemd` 托管运行

#### 5.1 启动 EC2 实例

1. 进入 **EC2 -> Launch instance**：
   - **Name**：`lab04-springboot-ec2`
   - **AMI**：Amazon Linux 2023（Free tier eligible）
   - **Instance type**：标注 **`Free tier eligible`** 的 **`t2.micro`** 或 **`t3.micro`**
   - **Key pair**：新建 `lab04-key.pem`（下载到本地并 `chmod 400 lab04-key.pem`）
   - **Network settings（点击 Edit）**：
     - VPC：**`lab04-vpc`**
     - Subnet：**`lab04-subnet-public1-ap-northeast-1a`**（公有子网）
     - Auto-assign public IP：**`Enable`**
     - Security group：Select existing -> **`springboot-sg`**
   - **Advanced details**：
     - **IAM instance profile**：⚠️ **务必选择 `springboot-ec2-role`！**
2. 点击 **Launch instance**，记下实例分配的 **Public IPv4 address**。
3. 此时顺便去 **RDS -> Databases -> `lab04-mysql`** 查看状态是否变为 **`Available`**，复制下方的 **Endpoint**（形如 `lab04-mysql.xxxxxxxxxxxx.ap-northeast-1.rds.amazonaws.com`）。

#### 5.2 上传 JAR 并配置运行环境

在本地终端上传打包好的 JAR 到 EC2：

```bash
scp -i lab04-key.pem target/aws-demo-0.0.1-SNAPSHOT.jar ec2-user@<EC2公网IP>:/home/ec2-user/app.jar
```

SSH 登录 EC2 安装 **Amazon Corretto 17**（AWS 官方维护、免费且经过生产优化的 OpenJDK 发行版）：

```bash
ssh -i lab04-key.pem ec2-user@<EC2公网IP>

# 安装 Amazon Corretto 17 JDK
sudo dnf update -y
sudo dnf install -y java-17-amazon-corretto-headless
java -version
```

#### 5.3 注入环境变量并配置 `systemd` 开机自启

1. 创建仅 root 可读的环境变量文件 `/etc/aws-demo.env`（将下面尖括号内容替换为你自己的真实值）：

```bash
sudo tee /etc/aws-demo.env > /dev/null <<'EOF'
SPRING_PROFILES_ACTIVE=prod
DB_HOST=<你的RDS_Endpoint>
DB_USER=admin
DB_PASS=<你的RDS密码>
S3_BUCKET=<你的S3桶名称>
EOF

sudo chmod 600 /etc/aws-demo.env
```

> [!WARNING]
> **生产安全升级提醒（SAA-C03 必考！）**：
> 本实验为了 0 费用演示，暂时将数据库密码写在 EC2 本地权限 `600` 的环境变量文件中。在真实生产环境（以及 SAA-C03 考题中），**数据库密码严禁明文放配置文件或环境变量**，必须托管到 **AWS Secrets Manager**（支持 RDS 密码自动轮换，按秘钥 0.40 美元/月）或 **SSM Parameter Store (SecureString)**（标准参数免费）中，由应用启动时通过 IAM Role 动态拉取！

2. 创建 `systemd` 服务单元 `/etc/systemd/system/springboot-demo.service`：

> [!TIP]
> **Java 跑在 `t2.micro` / `t3.micro`（仅 1 GB 内存）防 OOM 必杀技**：必须显式加上 `-Xms256m -Xmx512m` 限制堆内存上限，避免 JVM 吃光内存被 Linux OOM Killer 强杀！

```bash
sudo tee /etc/systemd/system/springboot-demo.service > /dev/null <<'EOF'
[Unit]
Description=Spring Boot 3 AWS Full-Stack Demo
After=network.target

[Service]
User=ec2-user
WorkingDirectory=/home/ec2-user
EnvironmentFile=/etc/aws-demo.env
ExecStart=/usr/bin/java -Xms256m -Xmx512m -jar /home/ec2-user/app.jar
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable springboot-demo
sudo systemctl start springboot-demo

# 实时查看启动日志，看到 Started AwsDemoApplication 即成功！
sudo journalctl -u springboot-demo -f
```

按 `Ctrl + C` 退出日志跟踪，输入 `exit` 返回本地电脑终端。

---

### 步骤 6：端到端全栈联调验证

在**本地电脑终端**运行以下 `curl` 命令（替换 `<EC2公网IP>` 与 `<你的S3桶名称>`）：

```bash
export EC2_IP="<EC2公网IP>"
export S3_BUCKET="<你的S3桶名称>"

# 1. 健康检查
curl -s http://${EC2_IP}:8080/api/health
echo ""

# 2. 向私有子网的 RDS MySQL 写入两条笔记
curl -s -X POST http://${EC2_IP}:8080/api/notes \
  -H "Content-Type: application/json" \
  -d '{"title":"SAA-C03 Note 1","content":"Spring Boot connected to Private RDS via SG-to-SG!"}'
echo ""

curl -s -X POST http://${EC2_IP}:8080/api/notes \
  -H "Content-Type: application/json" \
  -d '{"title":"Tokyo IT Prep","content":"Zero hardcoded AWS credentials using EC2 IAM Role!"}'
echo ""

# 3. 从 RDS MySQL 查回所有记录
curl -s http://${EC2_IP}:8080/api/notes
echo ""

# 4. 通过 EC2 IAM Role 无密钥上传文件到私有 S3 存储桶
curl -s -X POST "http://${EC2_IP}:8080/api/files?name=saa-demo.txt" \
  -H "Content-Type: text/plain" \
  -d "Hello Tokyo! Uploaded from Spring Boot 3 via EC2 Instance Profile without AK/SK."
echo ""

# 5. 用 AWS CLI 验证文件真的躺在了私有 S3 存储桶里！
aws s3 ls s3://${S3_BUCKET}/uploads/
```

如果第 3 步返回了带自增 `id` 的 JSON 数组，且第 5 步在 S3 列出了 `uploads/...-saa-demo.txt`，恭喜你：**你已经跑通了标准的 AWS Java 云原生全栈闭环！**

---

## 4. 架构升级思考：如何演进到日本企业生产级？

面试中如果你把本实验写成个人项目，面试官大概率会追问：**「如果这是线上高并发系统，你现在的架构还有哪些单点故障和安全短板？怎么改？」** 直接用下面这张表降维打击：

| 当前实验架构（0 美元 Free Tier 教学版） | 日本企业生产级架构（高可用 / 安全 / 可观测） | 对应 SAA-C03 核心考点 |
| --- | --- | --- |
| EC2 放公有子网，直曝 8080 端口 | **ALB + ACM HTTPS 证书** 放公有子网；应用迁入 **私有子网**（ECS Fargate 或 EC2 ASG） | Domain 1 & 2（纵深防御 + 多 AZ 弹性） |
| 单台 EC2 跑 JAR 包 | 打包 Docker 镜像推送到 **ECR**，由 **ECS Fargate + Auto Scaling** 跨 2–3 个 AZ 自动伸缩 | Domain 2 & 3（无服务器容器运维） |
| RDS Single-AZ 单实例 | 升级 **RDS Multi-AZ（同步复制自动故障转移）** + 读多写少加 **Read Replica** | Domain 2 & 3（高可用 vs 读扩展区别） |
| 数据库密码放 `/etc/aws-demo.env` | 托管到 **AWS Secrets Manager** 并开启 30 天自动轮换密码；高频连接加 **RDS Proxy** 防连接数打满 | Domain 1 & 3（凭证轮换 + 连接池代理） |
| 无缓存、日志仅在本地 `journalctl` | 热点读加 **ElastiCache for Redis**；日志推 **CloudWatch Logs** + 链路追踪 **AWS X-Ray** | Domain 3（微秒级缓存与可观测性） |

---

## 5. 常见报错与排障指南 (Troubleshooting)

| 报错现象 | 常见原因 | 解决方案 |
| --- | --- | --- |
| Spring Boot 启动卡住 10 秒后报 `Communications link failure` | 1. `rds-mysql-sg` 的 3306 入站没引用 `springboot-sg`；2. RDS 还没 `Available`；3. `DB_HOST` 填错 | 检查 `rds-mysql-sg` 入站规则 Source 是否精确等于 EC2 挂载的安全组 ID |
| 启动报错 `Unknown database 'demo_db'` | 创建 RDS 时漏填了 Additional configuration 里的 `Initial database name` | 在 EC2 上安装 `mariadb105` 客户端连进 RDS 执行 `CREATE DATABASE demo_db;` |
| 调用 `/api/files` 报 `403 AccessDenied` | 1. 启动 EC2 忘了挂 `springboot-ec2-role`；2. Inline Policy 里的桶名拼写有误或漏了 `/*` | 在 EC2 -> Actions -> Security -> Modify IAM role 补挂角色；核对策略里对象权限带 `/*` |
| `springboot-demo` 服务刚起几秒就挂了 (`OOMKilled`) | 没加 `-Xmx512m` 导致 1 GB 内存耗尽 | 确保 `ExecStart` 带 `-Xms256m -Xmx512m` 并重启服务 |

---

## 6. 必做：彻底清理资源（防扣费检查清单）

> [!CAUTION]
> **请严格按以下逆向顺序在实验完成后立刻清理，尤其是 RDS MySQL！**

- [ ] **1. 彻底删除 RDS MySQL（最先删，耗时约 5 分钟）**：
  - 进入 **RDS -> Databases** -> 勾选 `lab04-mysql` -> **Actions -> Delete**。
  - ⚠️ **取消勾选 `Create final snapshot?`**
  - ⚠️ **取消勾选 `Retain automated backups`**
  - 勾选下方确认框并输入 `delete me` -> 点击 **Delete**。
- [ ] **2. 终止 EC2 实例**：
  - 进入 **EC2 -> Instances** -> 勾选 `lab04-springboot-ec2` -> **Instance state -> Terminate (delete) instance** -> 等待状态变为 `Terminated`。
- [ ] **3. 清空并删除 S3 存储桶**：
  - 进入 **S3 -> Buckets** -> 选中 `saa-lab04-app-...` -> 点击 **Empty** -> 确认清空 -> 返回列表点击 **Delete**。
- [ ] **4. 删除安全组（待 RDS 与 EC2 彻底消失后执行）**：
  - 进入 **VPC -> Security groups** -> 先删除 **`rds-mysql-sg`**（因为它引用了 `springboot-sg`），再删除 **`springboot-sg`**。
- [ ] **5. 删除 RDS DB Subnet Group**：
  - 进入 **RDS -> Subnet groups** -> 勾选 `lab04-rds-subnet-group` -> 点击 **Delete**。
- [ ] **6. 删除 VPC**：
  - 进入 **VPC -> Your VPCs** -> 勾选 `lab04-vpc` -> **Actions -> Delete VPC**（新控制台会自动一并清理关联的 IGW、子网和路由表；如提示残留，先删子网/IGW 再删 VPC）。
- [ ] **7. 清理辅助资源**：
  - 删除 IAM Role `springboot-ec2-role` 和 EC2 Key Pair `lab04-key`。
- [ ] **8. 最终防扣费复核（每一项都必须是 `0`！）**：
  - **RDS -> Databases** = **`0`**
  - **RDS -> Snapshots** = **`0`**
  - **RDS -> Automated backups** = **`0`**
  - **EC2 -> Instances (running)** = **`0`**，**Volumes** = **`0`**，**Elastic IPs** = **`0`**
  - **VPC -> NAT gateways** = **`0`**

[⬅️ 上一个实验：实验 3](lab03-s3-cloudfront-static-site.md) | [🏠 返回目录](../README.md) | [📖 对应第 5 章](../docs/05-databases-and-caching.md) | [➡️ 下一个实验：实验 5](lab05-serverless-lambda-sqs-dynamodb.md)
