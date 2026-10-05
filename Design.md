# 在线购物系统（MVP）设计文档

| 项目 | 内容 |
|------|------|
| 文档名称 | 在线购物系统（最小可行产品）设计文档 |
| 版本 | V1.1 |
| 日期 | 2026-10-05 |
| 上游文档 | 《在线购物系统（MVP）需求分析文档 V2.2》《需求规格说明书 V3.1》 |
| 技术栈 | Python 3 + Flask；数据持久化：JSON 文件；前端：原生 HTML/CSS/JavaScript（无框架）；开发环境：VS Code |

**修订记录（V1.0 → V1.1）**
1. 按课程工具要求调整技术栈声明：编程语言 **Python**、集成开发环境 **VS Code**（新增 §2.4 开发工具表）。
2. 后端框架由 Express 调整为 **Flask**；密码哈希、口令码生成、原子写盘等机制改用 Python 标准库等价实现（`hashlib.scrypt`、`secrets`、`os.replace`）。
3. 业务设计不变：架构分层、模块划分、数据结构、API、状态机、队列与口令码机制与 V1.0 完全一致，仅实现语言切换。

---

## 1. 引言

### 1.1 编写目的
本文档依据《需求分析文档 V2.2》与《需求规格说明书 V3.1》给出系统的技术设计方案，覆盖架构、模块、数据、接口、核心机制与界面设计，作为编码实现与评审的依据。文中所有设计均可向上追溯到需求文档的功能编号（FR）、业务规则（BR）与非功能需求（NFR），追溯关系见第 9 节。

### 1.2 设计约束
- 单商品、单卖家、买家免注册；线下交易，无支付/物流。
- 交付形态为**单机可运行的课程作业**：一个 Python 进程同时托管静态页面与 API，数据落本地文件，无需安装数据库。
- 商品五态状态机（在售/冻结/交易失败/恢复在售/下架）与"提交不冻结、先到先得、失败自动递补、口令码贯穿买家侧"是本期设计核心。

---

## 2. 总体设计

### 2.1 架构概述
四层单体架构，单进程运行（见架构图）：

| 层 | 组成 | 职责 |
|----|------|------|
| 页面层 | 买家首页 `index.html`、口令码管理（首页内视图）、卖家后台 `admin.html` | 原生 HTML/JS，通过 fetch 调 API，无前端框架 |
| API 层 | Flask 路由 | 参数校验、鉴权、调用服务层、统一错误格式 |
| 服务层 | 认证服务、商品状态机服务、意向服务 | 全部业务规则的唯一落点（状态机、队列、口令码、递补） |
| 持久层 | `data.json` + `uploads/` | JSON 原子写盘；图片文件存储 |

### 2.2 关键技术决策

| 决策点 | 选择 | 理由 |
|--------|------|------|
| 数据库 | 不引入，JSON 文件持久化 | 数据量极小（单商品）；零安装；满足 NFR-02 持久性 |
| 写盘方式 | 先写 `data.json.tmp` 再 `os.replace` 覆盖 | 原子替换，写盘中途断电不损坏原文件 |
| 并发控制 | 以单线程模式运行 Flask（`threaded=False`）：每个请求的状态校验与状态变更在同一线程内顺序完成后再写盘 | 请求间无交错执行，满足 NFR-01"防一货两卖"，无需锁与数据库事务 |
| 密码哈希 | 标准库 `hashlib.scrypt`（随机盐） | 零第三方依赖，满足 BR-18 加密存储 |
| 口令码 | 标准库 `secrets` 生成 8 位字母数字（去除易混淆字符 0/O、1/I） | 空间约 32⁸ ≈ 2⁴⁰，唯一且不可枚举（NFR-03） |
| 会话 | 内存字典 + HttpOnly Cookie | 简单；重启后重新登录即可（买家本无会话） |
| 价格存储 | 整数"分"（如 ¥9.90 存 990） | 避免浮点误差；入参校验 >0 且最多两位小数，展示层格式化 |

### 2.3 部署与运行
- 目录：`app.py`、`data.json`、`uploads/`、`public/`（静态页面）。
- 启动：`python app.py`，监听 `localhost:5000`；买家访问 `/`，卖家访问 `/admin.html`。
- 第三方依赖仅 `flask` 一个包（`pip install flask`）。

### 2.4 开发工具（按课程要求声明）

| 类别 | 工具 | 说明 |
|------|------|------|
| 编程语言 | **Python** | 后端业务与 API；前端为浏览器原生 HTML/CSS/JavaScript |
| 集成开发环境 | **VS Code** | 全部编码、调试与运行均在 VS Code 中完成 |
| 构建工具 | 不使用 | Python 项目无构建环节（不使用 Maven / Ant / Docker） |
| 持续集成 | 不使用 | MVP 规模未引入 Jenkins |
| 数据库 | 不使用 | JSON 文件持久化，满足数据需求（不使用 SQLite / MySQL） |
| 测试工具 | 不使用 | 以手工测试 + 自写脚本按 SRS 第 8 章验收（未使用 JUnit / Selenium / JMeter） |

---

## 3. 模块设计

### 3.1 模块划分

| 模块 | 职责 | 对应需求 |
|------|------|----------|
| `auth` | 登录校验、会话签发与校验、修改密码（验原密码、强度校验、scrypt 哈希） | FR-S-01、FR-S-09 |
| `product` | 发布商品（含图片上传校验）、查询当前商品、手动冻结/解冻、历史列表 | FR-S-02、FR-S-05、FR-S-08、FR-B-01 |
| `trade` | 开始交易（强制取队首）、标记成功、标记失败（作废/重新排队 + 自动递补） | FR-S-04、FR-S-06、FR-S-07 |
| `intent` | 提交意向（发口令码）、口令码查询/修改/撤销、队列与位次计算 | FR-B-02~05、FR-S-03 |
| `store` | `load_db()` 启动加载、`save_db()` 原子写盘、ID 发号 | NFR-02 |
| 装饰器 `require_auth` | 拦截未登录的后台请求 | FR-S-01 |

### 3.2 设计原则
- **状态变更只走服务层**：API 路由不直接改数据，所有状态转移经"状态机转移函数"统一入口，前置校验非法即拒绝（返回 409），保证 BR 不被绕过。
- **业务规则集中**：先到先得、冻结停收意向、失败自动递补、口令码失效判定等只在服务层出现一次，前端不做规则判断、只做展示。

---

## 4. 数据设计

### 4.1 `data.json` 结构

```json
{
  "seller": {
    "username": "admin",
    "passwordHash": "scrypt:<salt>:<hash>",
    "passwordChangedAt": "2026-10-02T09:00:00.000Z"
  },
  "products": [
    {
      "id": 1,
      "name": "商品名称",
      "description": "商品描述",
      "image": "/uploads/p<时间戳>-<随机>.jpg",
      "priceCents": 990,
      "status": "active",
      "tradingIntentId": null,
      "createdAt": "...",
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
      "submittedAt": "...",
      "stage": "queued",
      "outcome": null
    }
  ],
  "nextProductId": 2,
  "nextIntentId": 2
}
```

字段说明：`status` 取 `active` 在售 / `frozen` 冻结 / `resumed` 恢复在售 / `sold` 下架；`stage` 取 `queued` 排队中 / `trading` 交易中 / `closed` 已结束；`outcome` 取 `success` 成功 / `voided` 作废 / `requeued` 重新排队 / `cancelled` 撤销 / `unsold` 未成交。价格以"分"存储（BR-17），密码只存哈希（BR-18），各时间戳字段满足 BR-19。

### 4.2 设计说明

1. **五态与落库**："交易失败"是过渡状态、不停留（V2.2 §3.1），在标记失败的**同一次请求内**完成意向处置与分流，因此**不落库**；持久化的状态枚举为 `active / frozen / resumed / sold` 四值。`resumed` 与 `active` 行为等价，单列只为保留"失败后重新上架"的来历。
2. **交易中判定**：`status=frozen` 且 `tradingIntentId≠null` → 自动冻结（交易中）；`tradingIntentId=null` → 手动冻结。同一时刻至多一条 `stage=trading` 的意向（NFR-01）。
3. **队列与位次**：不存位次字段。某意向位次 = 同商品下 `stage=queued` 且 `submittedAt` 更早的意向数 + 1；队首 = 其中 `submittedAt` 最小者。
4. **重新排队落库**（V2.2 §9-1）：旧意向置 `stage=closed, outcome=requeued`，旧口令码随之失效；新建意向记录（复制最终姓名/电话、新口令码、`submittedAt=当前时间`）自然排到队尾，新口令码由卖家线下告知买家。
5. **历史留痕边界**（BR-16）：意向记录只在修改时**覆盖写**姓名/电话，不留旧值；意向无修改/撤销时间戳字段；商品与账号仅保留 4.1 列出的时间戳字段。
6. **会话不持久化**：登录会话存内存字典，重启失效需重新登录（范围外功能"退出登录"不做）。
7. **图片**：随机文件名防覆盖与猜测；商品删除不存在，图片随历史永久保留。

---

## 5. 接口设计

统一约定：JSON 请求/响应；错误返回 `{ "error": "<错误码>" }`；状态冲突返回 HTTP 409，参数错误 400，未登录 401，口令码无效 403。

### 5.1 买家侧 API（免登录）

| 方法 | 路径 | 请求体 | 成功响应 | 关键规则 |
|------|------|--------|----------|----------|
| GET | `/api/product` | — | 当前商品（名称/描述/图片/价格）+ `status` + `buyable` | 冻结时也返回（前端置灰并标识）；无未售出商品返回 `{ "product": null }` |
| POST | `/api/intents` | `{name, phone}` | `{passcode}` | 仅 `buyable`（active/resumed）时接受，否则 409；两项必填；生成独立记录+口令码 |
| POST | `/api/intents/query` | `{passcode}` | `{stage, position}` | 位次按 4.2-3 计算；`trading` 时返回"交易中"；意向 closed 或商品 sold → 403 口令码已失效 |
| PUT | `/api/intents` | `{passcode, name, phone}` | `{ok:true}` | 仅口令码有效且意向未结束；只改两项、不动 `submittedAt`（BR-12） |
| POST | `/api/intents/cancel` | `{passcode}` | `{ok:true}` | 置 `closed/cancelled`，位次前移自动成立；**不改商品状态**（BR-09） |

### 5.2 卖家侧 API（除登录外均需 `require_auth`）

| 方法 | 路径 | 请求体 | 成功响应 | 关键规则 |
|------|------|--------|----------|----------|
| POST | `/api/auth/login` | `{username, password}` | 种 Cookie | scrypt 校验 |
| POST | `/api/auth/password` | `{oldPassword, newPassword}` | `{ok:true}` | 验原密码；新密码 ≥8 位且含字母+数字，否则 400；更新 `passwordChangedAt` |
| POST | `/api/products` | multipart：name/description/price/image | `{id}` | 前置：无未售出商品，否则 409；图片仅 JPG/PNG ≤5MB 一张；价格 >0 两位小数转分；`status=active` |
| GET | `/api/admin/product` | — | 当前商品 + 交易中意向详情 | 供后台仪表盘 |
| GET | `/api/admin/intents` | — | 当前商品队列（位次/姓名/电话/提交时间/stage），含已撤销交易中买家的标记 | FR-S-03 |
| POST | `/api/admin/freeze` | — | `{ok:true}` | active/resumed→frozen（`tradingIntentId=null`） |
| POST | `/api/admin/unfreeze` | — | `{ok:true}` | frozen→active；**不动任何意向**（BR-06） |
| POST | `/api/admin/trade/start` | — | `{intentId, name, phone}` | 系统**强制取队首**，不可指定；商品→frozen 且绑定 `tradingIntentId`；队列空则 409 |
| POST | `/api/admin/trade/success` | — | `{ok:true}` | 需存在 trading 意向；商品→sold；trading 意向→success；其余未结束意向→`closed/unsold`；全部口令码因 closed/sold 自然失效；**不可撤销**，前端二次确认 |
| POST | `/api/admin/trade/fail` | `{disposition:"void"\|"requeue"}` | `{ok:true}`，requeue 时附 `{newPasscode}` | 处置当前 trading 意向；随后队列非空→队首自动转 trading（自动递补）、商品保持 frozen 并更新 `frozenAt`；队空→商品 `resumed`；记 `resultAt`；若当前 trading 意向已被买家撤销，按 void 处理 |
| GET | `/api/admin/history` | — | sold 商品列表，各附完整意向名单（姓名/电话/提交时间/outcome） | FR-S-08、BR-15 |

### 5.3 交易核心时序（标记失败为例）

1. 校验：商品 frozen 且存在 trading 意向，否则 409。
2. 处置：`void` → 该意向 `closed/voided`；`requeue` → 该意向 `closed/requeued`，新建记录发新口令码。
3. 分流：取新队首——存在 → 转 `trading`、商品保持 `frozen`；不存在 → 商品 `resumed`。
4. 记 `resultAt`，`save_db()` 原子落盘，一次性返回结果。

第 2~4 步在同一请求处理过程内顺序完成，是"交易失败"过渡态的实现形态（4.2-1）。

---

## 6. 核心机制设计

### 6.1 状态机实现
- 单一转移函数 `transition(product, event, payload)`：内部分支校验"当前状态 × 事件"合法性，非法即抛 409；合法则修改状态、联动意向、写时间戳、落盘。
- 事件集：`PUBLISH / SUBMIT_INTENT / START_TRADE / FREEZE / UNFREEZE / MARK_SUCCESS / MARK_FAIL / CANCEL_INTENT`。
- `SUBMIT_INTENT`、`CANCEL_INTENT` 不改变商品状态（BR-01、BR-09），仅操作意向表。

### 6.2 先到先得与自动递补
- "开始交易"接口**不接受指定买家参数**，从数据源上杜绝跳选（BR-04）。
- 递补与"开始交易"复用同一段"取队首并绑定"逻辑，保证两种入口行为一致（BR-05）。

### 6.3 口令码
- 生成：`secrets` 模块映射到 32 字符字母表取 8 位，生成后查重（BR 唯一性）。
- 失效判定不集中维护：查询/修改/撤销时实时检查"意向 closed 或所属商品 sold"即拒绝，自然覆盖 BR-13 全部失效时机（成功/作废/撤销/未成交/下架/重新排队）。
- 页面只展示一次（提交成功页），响应中不回显队列里他人的任何信息（NFR-03）。

### 6.4 防一货两卖（NFR-01）
- 至多一件未售出商品：发布前置校验 + 售出后才允许再发布。
- 至多一条 trading：绑定前校验当前无 trading。
- 所有"校验 + 变更"在同一请求处理内顺序完成，单线程运行下无交错执行，无需数据库事务。

### 6.5 持久化
- 启动 `load_db()`：无 `data.json` 则以默认卖家账号初始化。
- 每次成功写操作后 `save_db()`：序列化 → 写 `data.json.tmp` → `os.replace` 覆盖。
- 重启后商品、意向、口令码、历史全部恢复；仅会话需重新登录。

---

## 7. 界面设计

### 7.1 买家首页（`/`）
三个视图区域：
1. **商品区**：主图、名称、描述、价格（¥xx.xx）。
   - 在售/恢复在售：显示"我要购买"表单（姓名、联系电话，均必填）。
   - 冻结：商品正常展示 + "已被预定/暂停接受意向"标识，表单隐藏（V2.2 §9-4）。
   - 无商品：提示"暂无在售商品"。
2. **提交成功区**：大号展示口令码 + "请立即保存，遗失无法找回"提示；提供"复制"按钮。
3. **口令码管理区**：输入口令码 → 显示排队位次或"交易中"；提供修改姓名/电话表单与"撤销意向"按钮（撤销前弹确认）。

### 7.2 卖家后台（`/admin.html`）
- **登录视图**：用户名 + 密码；失败提示不区分账号错还是密码错。
- **仪表盘**（登录后）：
  - 当前商品卡片：信息 + 状态徽章（在售/冻结-交易中/冻结-手动/恢复在售）+ 按状态显示的操作按钮（发布/开始交易/手动冻结/手动解冻/标记成功/标记失败）。
  - "标记失败"弹出二选一：作废 / 重新排队；选重新排队则结果页**显著展示新口令码**，提示卖家线下转交买家。
  - "标记成功"二次确认弹窗，文案明示"不可撤销"（FR-S-06）。
  - 交易中买家若已自行撤销，队列中该行置灰标记"买家已撤销"。
  - **意向队列表**：位次、姓名、电话、提交时间、状态。
  - **历史商品**：可展开列表，每个商品附完整意向名单（姓名/电话/提交时间/结局）。
  - **修改密码**表单：原密码 + 两遍新密码，前端先做强度预校验（≥8 位、含字母数字）。

---

## 8. 安全设计

| 威胁 | 对策 | 对应需求 |
|------|------|----------|
| 密码泄露 | scrypt + 随机盐，只存哈希；登录失败不透露具体原因 | BR-18 |
| 弱密码 | 改密强制 ≥8 位且字母+数字（前后端双重校验） | FR-S-09 |
| 未授权访问后台 | 全部 `/api/admin/*`、`/api/auth/password`、`/api/products` 经 `require_auth`；Cookie HttpOnly | FR-S-01 |
| 口令码被枚举 | 32⁸ 随机空间 + 全匹配查询 + 无效/失效统一 403 不区分 | NFR-03 |
| 买家信息泄露 | 队列与联系方式仅后台接口返回；买家侧接口按口令码只返回本人的位次与阶段 | NFR-03 |
| 恶意上传 | 服务端限制单文件 ≤5MB、MIME 白名单 JPG/PNG、随机文件名 | BR-17 |
| 恶意灌意向 | 本版本按需求方口径**不做限制**，仅在此登记为已知风险 | V2.2 §8 范围外 |

---

## 9. 需求-设计追踪矩阵

| 需求 | 设计落点 |
|------|----------|
| FR-B-01 浏览商品 | GET /api/product；买家首页三态展示（§7.1） |
| FR-B-02 提交意向 | POST /api/intents；口令码生成（§6.3） |
| FR-B-03/04/05 查/改/撤 | intents query/PUT/cancel；失效判定（§6.3） |
| FR-S-01 登录 | auth 模块 + require_auth（§8） |
| FR-S-02 发布商品 | POST /api/products；图片/价格校验（§5.2） |
| FR-S-03 查看队列 | GET /api/admin/intents；位次计算（§4.2-3） |
| FR-S-04 开始交易 | trade/start 强制取队首（§6.2） |
| FR-S-05 手动冻结/解冻 | freeze/unfreeze；不碰意向（§5.2） |
| FR-S-06 标记成功 | trade/success；不可逆 + 落选者 unsold（§5.2） |
| FR-S-07 标记失败 | trade/fail；作废/重新排队 + 自动递补（§5.3） |
| FR-S-08 历史商品 | GET /api/admin/history（BR-15/16） |
| FR-S-09 修改密码 | auth/password；强度规则（§8） |
| BR-01~19 | 状态机转移函数（§6.1）+ 各接口"关键规则"列（§5） |
| NFR-01 防一货两卖 | 单线程顺序处理 + 状态校验（§6.4） |
| NFR-02 持久化 | tmp+`os.replace` 原子写（§6.5） |
| NFR-03 安全 | §8 全表 |
| NFR-04 可用性 | 免注册三页面流程（§7） |

---

## 10. 与既有实现的关系

早期原型 `shop-mvp` 与组员实现 `se-course-project` 均为 Node.js/Express 技术栈的"提交即冻结"旧模型验证版本。按课程工具要求，本设计采用 **Python + Flask** 技术栈；数据层结构（§4.1）与接口设计（§5）与语言无关、保持不变，实现时按 §3 模块划分在 Python 中重写服务层，前端按 §7 实现（前端技术不变）。
