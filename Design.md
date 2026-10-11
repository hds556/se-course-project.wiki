# 在线购物系统（MVP）设计文档

| 项目 | 内容 |
|------|------|
| 文档名称 | 在线购物系统（最小可行产品）设计文档 |
| 版本 | V2.0（Java 重构版） |
| 日期 | 2026-10-11 |
| 上游文档 | 《在线购物系统（MVP）需求分析文档 V2.2》《需求规格说明书 V3.1》 |
| 技术栈 | Java 17、Spring Boot 3.4.5、Maven；前端为原生 HTML/CSS/JavaScript；本地 JSON 文件持久化 |

## 1. 引言

### 1.1 编写目的

本文档说明 `se-course-project` Java 重构版的架构、模块、数据、接口、安全机制、界面和运行方式，作为编码实现、测试和评审依据。系统仍遵循原需求中的单商品、买家免注册、卖家按队列处理交易、交易线下完成等业务约束。

### 1.2 设计范围与约束

- 系统同一时间只允许一件未售出商品。
- 买家无需注册，通过一次性口令码查询和管理自己的购买意向。
- 卖家需要登录；系统不处理支付、物流和线上聊天。
- 商品状态包含在售、冻结、交易失败后的恢复在售和下架；“交易失败”在一次请求中完成处置，不作为长期持久化状态。
- 保留原有前端页面、`/api/*` 路径和 JSON 响应结构，原有 `data.json` 可以继续使用。

---

## 2. 总体设计

### 2.1 架构概述

系统采用 Spring Boot 单体架构。一个 JVM 进程同时提供页面、静态资源和 REST API，业务数据写入本地 JSON 文件，上传图片写入本地目录。

| 层 | 组成 | 职责 |
|----|------|------|
| 页面层 | `public/index.html`、`public/admin.html`、`app.js`、`admin.js`、`style.css` | 原生浏览器页面，通过 `fetch` 调用 API |
| Web/API 层 | `ShoppingController` | 页面和静态文件返回、请求参数接收、Cookie 读取、HTTP 状态码和统一错误响应 |
| 业务层 | `ShoppingService` | 登录、商品、意向、队列、交易状态转移、图片/价格校验和持久化 |
| 文件持久层 | `data.json`、`uploads/` | 保存卖家、商品、意向、序列号和图片文件 |
| 启动层 | `ShoppingApplication` | Spring Boot 应用入口，启动嵌入式 Web 服务器 |

当前实现将业务服务集中在 `ShoppingService`，尚未拆分为独立的 Repository、Entity 或多个 Service 包；这是课程作业规模下的有意简化。

### 2.2 关键技术决策

| 决策点 | 实现 | 理由 |
|--------|------|------|
| Web 框架 | Spring Boot Web 3.4.5 + `@RestController` | 提供嵌入式服务器、REST 映射和统一异常处理 |
| Java 版本 | Java 17 | 与 Maven `java.version` 一致，使用 record、NIO 等标准能力 |
| 构建工具 | Maven + Spring Boot Maven Plugin | 统一依赖解析、测试和可执行 JAR 打包 |
| 数据库 | 不引入数据库，使用 `data.json` | 满足单商品课程作业的低数据量和零外部服务约束 |
| 并发控制 | `ShoppingService` 的写操作使用 `synchronized` | 将“校验队列 + 修改状态 + 写文件”串行化，避免同一商品被重复处理 |
| 文件写入 | 临时文件写入后 `ATOMIC_MOVE`/替换目标文件 | 降低写入中断造成 JSON 损坏的风险 |
| 密码 | Spring Security Crypto 的 `SCryptPasswordEncoder`；兼容旧 `scrypt:salt:hash` 格式 | 新密码使用标准编码，旧数据无需立即迁移 |
| 会话 | `ConcurrentHashMap` 保存会话 token，HttpOnly、SameSite=Strict Cookie | 无需数据库会话；应用重启后会话失效，需重新登录 |
| 价格 | 以整数分 `priceCents` 保存 | 避免浮点误差，并限制在 JavaScript 安全整数范围内 |
| 图片 | `MultipartFile` + MIME、大小和 `ImageIO` 内容校验 | 限制 JPG/PNG、最大 5 MB，避免仅信任文件扩展名 |

### 2.3 部署与运行

项目目录为 `se-course-project`，主要运行文件如下：

```text
se-course-project/
├─ pom.xml
├─ src/main/java/com/coursewise/shopping/
│  ├─ ShoppingApplication.java
│  ├─ ShoppingController.java
│  └─ ShoppingService.java
├─ src/main/resources/application.properties
├─ public/
├─ data.json
└─ uploads/
```

Windows PowerShell 中运行：

```powershell
mvn clean package
java -jar target\shopping-system-1.0.0.jar
```

开发运行：

```powershell
mvn spring-boot:run
```

默认访问地址：

- 买家页面：`http://localhost:3000/`
- 卖家后台：`http://localhost:3000/admin.html`

默认卖家账号为 `admin`，初始密码为 `admin1234`。首次创建 `data.json` 时可通过 `DEFAULT_SELLER_PASSWORD` 设置初始密码；密码随后保存在哈希值中。

### 2.4 配置项

配置位于 `src/main/resources/application.properties`，支持环境变量覆盖：

| 配置 | 默认值 | 作用 |
|------|--------|------|
| `HOST` | `127.0.0.1` | Web 服务器监听地址 |
| `PORT` | `3000` | Web 服务器端口 |
| `SHOP_DATA_FILE` | `./data.json` | JSON 数据文件路径 |
| `SHOP_UPLOAD_DIR` | `./uploads` | 上传图片目录 |
| `DEFAULT_SELLER_PASSWORD` | `admin1234` | 仅首次初始化数据文件时使用 |

`spring.servlet.multipart.max-file-size=5MB` 和 `max-request-size=10MB` 负责请求层大小限制；业务层还会再次校验单张图片大小和实际图片内容。

### 2.5 依赖与开发工具

| 依赖/工具 | 用途 |
|-----------|------|
| `spring-boot-starter-web` | Web 服务、REST 控制器、Jackson JSON |
| `spring-security-crypto` | `SCryptPasswordEncoder` |
| `bcprov-jdk18on` 1.80 | 兼容已有 scrypt 数据格式 |
| `spring-boot-starter-test` | 测试依赖 |
| `spring-boot-devtools` | 开发期自动重启 |
| Maven | 编译、测试、打包和运行 |
| VS Code/Java IDE | 源码编辑与调试 |

---

## 3. 模块设计

### 3.1 Java 类职责

| 类/文件 | 职责 |
|---------|------|
| `ShoppingApplication` | `@SpringBootApplication` 入口，调用 `SpringApplication.run` |
| `ShoppingController` | 页面、静态资源和全部 API 路由；读取 Cookie 并调用服务；将 `ResponseStatusException` 转为 `{ "error": "..." }` |
| `ShoppingService` | 唯一业务服务；维护 JSON 树、会话集合、商品/意向状态、队列、文件保存和输入校验 |
| `application.properties` | 服务器、上传大小、静态目录、数据文件和上传目录配置 |
| `public/*` | 买家和卖家界面及浏览器端交互逻辑 |

### 3.2 业务职责

`ShoppingService` 内部按以下职责组织：

- **认证**：登录、会话 token 校验、修改密码。
- **商品**：发布、查询、手动冻结/解冻、图片保存、历史商品查询。
- **意向**：提交、口令码查询、信息修改、撤销和队位计算。
- **交易**：队首开始交易、成功结案、失败作废/重新排队、撤销后的自动递补。
- **持久化**：启动加载或初始化 JSON；每次成功写操作后原子保存。
- **校验**：姓名/电话、密码、价格、图片和状态前置条件。

所有公共业务方法均为 `synchronized`，控制器本身不直接修改数据。

---

## 4. 数据设计

### 4.1 `data.json` 结构

```json
{
  "seller": {
    "username": "admin",
    "passwordHash": "scrypt:<salt>:<hash>",
    "passwordChangedAt": null
  },
  "products": [
    {
      "id": 1,
      "name": "商品名称",
      "description": "商品描述",
      "image": "/uploads/p-<时间戳>-<随机>.jpg",
      "priceCents": 990,
      "status": "active",
      "tradingIntentId": null,
      "createdAt": "2026-10-11T05:00:00Z",
      "frozenAt": null,
      "result": null,
      "resultAt": null
    }
  ],
  "intents": [
    {
      "id": 1,
      "productId": 1,
      "name": "买家姓名",
      "phone": "联系电话",
      "passcode": "K7M3X9Q2",
      "submittedAt": "2026-10-11T05:01:00Z",
      "stage": "queued",
      "outcome": null
    }
  ],
  "nextProductId": 2,
  "nextIntentId": 2
}
```

### 4.2 字段和状态

- `product.status`：`active`（在售）、`frozen`（冻结/交易中）、`resumed`（失败后恢复在售）、`sold`（已售出）。
- `intent.stage`：`queued`（排队中）、`trading`（交易中）、`closed`（已结束）。
- `intent.outcome`：`success`、`voided`、`requeued`、`cancelled` 或 `unsold`。
- `priceCents` 为整数分；输入价格必须大于 0、最多两位小数，且不超过 `(2^53)-1` 分，即 `90071992547409.91` 元。
- 时间使用 `Instant` 和 ISO-8601 UTC 字符串。
- 位次不落库，按同一商品中 `stage=queued` 且 `submittedAt` 更早的记录动态计算。
- 重新排队时，旧意向关闭并标记 `requeued`，再复制姓名和电话创建新意向、生成新口令码并排到队尾。
- 口令码查询到已关闭意向或已售商品时统一返回 403；口令码不会在买家侧回显队列中其他人的信息。

### 4.3 文件持久化

`ShoppingService` 启动时创建上传目录；数据文件不存在时初始化默认卖家、空商品列表和空意向列表。保存流程为：

1. 在数据文件所在目录创建临时文件。
2. 使用 Jackson 格式化序列化当前 JSON 树。
3. 写入临时文件。
4. 使用 `StandardCopyOption.ATOMIC_MOVE` 和替换操作更新目标文件。

保存失败抛出服务端错误，不返回成功响应。发布商品时如果 JSON 保存失败，已写入的图片也会尝试删除，避免留下孤立文件。

---

## 5. 接口设计

统一约定：请求和成功响应使用 JSON；上传商品使用 `multipart/form-data`；错误响应为 `{ "error": "<错误信息>" }`。未登录后台接口返回 401，业务状态冲突返回 409，输入或图片无效返回 400，失效口令返回 403。

### 5.1 买家接口（免登录）

| 方法 | 路径 | 请求 | 成功结果 |
|------|------|------|----------|
| GET | `/api/product` | 无 | 当前商品及 `status`、`buyable`；无商品时 `product=null` |
| POST | `/api/intents` | `{name, phone}` | 201，返回 `{passcode}`；仅在 `active/resumed` 时接受 |
| POST | `/api/intents/query` | `{passcode}` | 返回 `{stage, position}`；交易中 `position=null` |
| PUT | `/api/intents` | `{passcode, name, phone}` | `{ok:true}`，不改变提交时间 |
| POST | `/api/intents/cancel` | `{passcode}` | `{ok:true}`，意向变为 `closed/cancelled` |

### 5.2 卖家接口

除登录接口外均通过 `seller_session` HttpOnly Cookie 校验会话。

| 方法 | 路径 | 请求 | 成功结果 |
|------|------|------|----------|
| POST | `/api/auth/login` | `{username,password}` | 设置会话 Cookie，返回 `{ok:true}` |
| POST | `/api/auth/password` | `{oldPassword,newPassword}` | 修改密码，返回 `{ok:true}` |
| POST | `/api/products` | `name`、`description`、`price`、`image` multipart | 201，返回商品 `id` |
| GET | `/api/admin/product` | 无 | 当前商品和 `tradingIntent` |
| GET | `/api/admin/intents` | 无 | 当前商品意向、动态位次和状态 |
| POST | `/api/admin/freeze` | 无 | 手动冻结商品，不绑定交易意向 |
| POST | `/api/admin/unfreeze` | 无 | 手动冻结状态恢复为 `active` |
| POST | `/api/admin/trade/start` | 无 | 强制取队首，返回交易意向信息 |
| POST | `/api/admin/trade/success` | 无 | 商品变为 `sold`，当前意向成功，其余意向 `unsold` |
| POST | `/api/admin/trade/fail` | `{disposition:"void"\|"requeue"}` | 失败处置；必要时返回 `newPasscode` 和 `nextIntentId` |
| POST | `/api/admin/trade/advance` | 无 | 处理已撤销的交易意向并递补 |
| GET | `/api/admin/history` | 无 | 已售商品及完整意向历史 |

### 5.3 静态资源接口

`ShoppingController` 显式提供 `/`、`/admin.html`、`/style.css`、`/app.js`、`/admin.js` 和 `/uploads/{filename}`。服务端会将请求规范化并限制在 `public/` 或 `uploads/` 根目录内，防止路径越界。

---

## 6. 核心机制设计

### 6.1 状态转移

控制器只负责 HTTP 层工作，状态变更由服务方法完成：

- `createIntent`：校验商品可购买后追加 `queued` 意向。
- `freeze`/`unfreeze`：只允许手动冻结和解冻，不改变意向。
- `startTrade`：按提交时间取队首，商品置 `frozen`，意向置 `trading`。
- `tradeSuccess`：当前意向标记成功，其余未结束意向标记 `unsold`，商品置 `sold`。
- `tradeFail`：当前意向作废或关闭后重新排队；随后调用同一队首选择逻辑递补，队列为空则置 `resumed`。
- `advanceCancelled`：交易中的买家已经撤销时，由卖家确认后执行递补。

非法状态组合统一抛出 `ResponseStatusException(HttpStatus.CONFLICT, ...)`。

### 6.2 先到先得与并发

队首由 `submittedAt` 排序确定，开始交易接口不接收买家 ID，因此不能跳过队首。`ShoppingService` 的公共业务操作均为 `synchronized`，使状态检查、状态修改和保存按请求串行执行，满足防一货两卖和至多一条交易中意向的要求。

### 6.3 认证与口令码

- 登录成功后生成 UUID token，放入 `seller_session` Cookie；token 只保存在内存集合中。
- Cookie 使用 HttpOnly、SameSite=Strict 和根路径 `/`。
- 新密码使用 `SCryptPasswordEncoder`；读取数据时仍兼容旧的 `scrypt:<salt>:<hash>` 格式。
- 口令码使用排除易混淆字符的 32 字符表生成 8 位字符串并查重。
- 口令码仅在提交成功或重新排队响应中返回；失效口令统一按 403 处理。

### 6.4 图片和价格校验

发布商品前依次检查登录状态、当前是否已有未售出商品、图片大小和 MIME 类型、`ImageIO` 是否能解码图片、商品字段和价格格式。图片使用时间戳加随机十六进制后缀命名，并以 `CREATE_NEW` 防止覆盖。价格转换为分时使用整数运算，溢出或超出安全范围返回 400。

---

## 7. 界面设计

### 7.1 买家页面

`index.html` 展示商品、价格、描述和图片。商品在售时显示姓名/电话意向表单；冻结时显示暂停接受意向；提交成功时只显示一次口令码并提供复制操作。买家还可以输入口令码查询位次、修改姓名/电话或撤销意向。

### 7.2 卖家后台

`admin.html` 提供登录、商品发布、当前商品状态、队列、交易操作、历史商品和修改密码。交易开始始终取队首；失败操作选择“作废”或“重新排队”；成功操作前端二次确认并提示不可撤销。页面通过 `admin.js` 使用 Cookie 会话调用后台 API。

---

## 8. 安全设计

| 威胁 | 对策 |
|------|------|
| 密码泄露 | scrypt 哈希和随机盐，不保存明文；登录失败统一提示 |
| 未授权后台操作 | 每个后台服务方法调用 `requireSession`；会话 Cookie 为 HttpOnly |
| 口令码枚举 | 随机 8 位码、查重、精确匹配，失效和不存在统一 403 |
| 买家信息泄露 | 买家接口只返回自己的阶段/位次，姓名和电话只在卖家后台返回 |
| 恶意上传 | 请求大小限制、JPG/PNG MIME 白名单、`ImageIO` 内容校验、随机文件名和路径规范化 |
| 路径穿越 | 静态文件请求规范化后必须位于 `public/` 或 `uploads/` 根目录下 |
| 并发重复交易 | 服务层同步方法串行化“校验+变更+保存” |
| 意向灌入 | 当前需求未要求限流，作为已知范围外风险记录 |

---

## 9. 需求-设计追踪矩阵

| 需求 | 设计落点 |
|------|----------|
| FR-B-01 浏览商品 | `/api/product`、买家页面（§5.1、§7.1） |
| FR-B-02 提交意向 | `/api/intents`、口令码生成（§6.3） |
| FR-B-03/04/05 查/改/撤 | 查询、PUT、cancel 接口和失效判定（§5.1、§6.3） |
| FR-S-01 登录 | `/api/auth/login`、`seller_session`、`requireSession` |
| FR-S-02 发布商品 | `/api/products`、图片和价格校验（§5.2、§6.4） |
| FR-S-03 查看队列 | `/api/admin/intents`、动态位次计算 |
| FR-S-04 开始交易 | `/api/admin/trade/start`、队首选择 |
| FR-S-05 手动冻结/解冻 | `/api/admin/freeze`、`/api/admin/unfreeze` |
| FR-S-06 标记成功 | `/api/admin/trade/success`、`sold/unsold` 结案 |
| FR-S-07 标记失败 | `/api/admin/trade/fail`、作废/重排/递补 |
| FR-S-08 历史商品 | `/api/admin/history`、`sold` 商品查询 |
| FR-S-09 修改密码 | `/api/auth/password`、密码强度和 scrypt |
| BR-01~19 | `ShoppingService` 的状态校验、队列和交易方法 |
| NFR-01 防一货两卖 | 服务方法 `synchronized`、商品和交易状态检查 |
| NFR-02 持久化 | Jackson + 临时文件 + 原子移动（§4.3） |
| NFR-03 安全 | 会话、口令码、上传和路径安全（§8） |
| NFR-04 可用性 | 买家免注册流程、卖家三页面操作 |

---

## 10. 重构说明

本版本由原有脚本式实现重构为 Java 17 + Spring Boot 单体应用。重构保留了原有前端、业务数据结构、API 路径和主要响应字段，因此 `data.json` 和买家/卖家交互流程保持兼容。实现层由 Java 类承担：

- 启动入口由 `ShoppingApplication` 替代脚本入口；
- HTTP 路由、静态资源和统一错误处理由 `ShoppingController` 负责；
- 认证、状态机、队列、文件校验和持久化由 `ShoppingService` 负责；
- Maven `pom.xml` 负责依赖、编译、测试和可执行 JAR 打包；
- `application.properties` 负责端口、监听地址和本地存储位置配置。

因此，设计中的“单体、无数据库、本地文件持久化、原生前端和线下交易”仍然成立，但不再依赖 Python、Flask、`load_db()`、`save_db()` 或 `os.replace` 等旧实现表述。
