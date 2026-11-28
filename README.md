# Campus Broker · 校园经纪人 Agent（v2）

[![Original](https://img.shields.io/badge/Original-campus--broker-lightgrey?style=for-the-badge)](https://github.com/qingjiao12300-commits/campus-broker)
[![Demo](https://img.shields.io/badge/Demo-在线演示-blue?style=for-the-badge)](https://qingjiao12300-commits.github.io/campus-broker-v2/demo/)

**这是 [campus-broker](https://github.com/qingjiao12300-commits/campus-broker) 的升级版（v2）**：重新梳理的文档结构 + 一个可直接打开的在线演示页。原仓库保持原样存档，撮合脚本与规则未改动。

一句话：**一个跑在聊天窗口里的校园代课撮合经纪人。** 同学把代课需求发给经纪人，经纪人转给 Agent，Agent 提取条件、在接单人库存里撮合、创建订单、生成给双方的通知文案，并一路跟进到达、离开与结算。

**Agent 无关**：原型最初接在 QClaw（已停运）上，但核心是本地 Node.js 脚本 + 一份 Skill 说明，同样的流程可以跑在 OpenClaw、Muse 或任何能调用本地脚本的 Agent 上。

## 在线演示

打开 [demo/](demo/index.html)（或上方 Demo 徽章）：选时段、签到与性别 → 一键撮合 → 推进订单到达 → 离开 → 结算，全流程纯前端模拟，报价规则与真实脚本一致。

## 撮合流程

```mermaid
flowchart LR
  A[下单同学<br/>微信发需求] --> B[经纪人转发给 Agent]
  B --> C[Agent 提取条件<br/>时段 / 签到 / 性别]
  C --> D{库存撮合<br/>match}
  D -- 无人符合 --> A
  D -- 命中 --> E[创建订单 matched<br/>占用库存]
  E --> F[生成双方通知文案]
  F --> G[arrive 到达] --> H[leave 离开] --> I[settle 结算<br/>抽成 10%]
```

## 报价规则

| 规则 | 金额 |
| --- | --- |
| 早八基础价 | 40 元 |
| 下午 / 晚课基础价 | 50 元 |
| 当天加急 | +10 元 |
| 回答问题 / 做课堂作业 | 每项 +5 元 |
| 平台抽成 | 总价的 10%（向下取整），其余为接单人实收 |

## 技术架构

主流程以 Node.js 运行，仅用内置 `fs`/`path` 读写本地 JSON。`database.json` 中 `supply` 保存接单人及可用信息，`orders` 保存订单明细、履约状态与结算金额。命令行脚本可脱离任何 Agent 单独运行。

| 文件 | 用途 |
| --- | --- |
| [`booking-bot/prompt.md`](booking-bot/prompt.md) | Agent 订单操作指令和消息模板 |
| [`booking-bot/order_manager.js`](booking-bot/order_manager.js) | 订单与接单人库存管理，输出 JSON |
| [`booking-bot/database.json`](booking-bot/database.json) | 本地接单人与订单数据 |
| [`skills/campus-broker/SKILL.md`](skills/campus-broker/SKILL.md) | 自然语言触发、信息提取与调用撮合的说明 |
| [`booking-bot/match.js`](booking-bot/match.js)、[`booking-bot/match.py`](booking-bot/match.py) | 独立撮合脚本，按课程、时间、预算、签到匹配 |
| [`demo/index.html`](demo/index.html) | 纯静态演示页（无构建步骤） |

## 本地演示（CLI）

安装 Node.js，在仓库根目录运行（演示会修改 `booking-bot/database.json`，请在副本中运行）：

```powershell
node booking-bot/order_manager.js list_supply
node booking-bot/order_manager.js add_supply "演示接单人" "明天早八" true "不限"

$order = node booking-bot/order_manager.js match "明天早八" true "不限" "明天早八，需要签到" "演示下单人" | ConvertFrom-Json
if (-not $order.success) { throw $order.message }
$orderId = $order.order_id

node booking-bot/order_manager.js arrive $orderId
node booking-bot/order_manager.js leave $orderId
node booking-bot/order_manager.js extra $orderId "回答问题"
node booking-bot/order_manager.js settle $orderId
node booking-bot/order_manager.js query $orderId
```

> 2026-11-28 实测：以上全流程在副本上跑通（match → arrive → leave → settle → query；40 元订单抽成 4 元、接单人实收 36 元）。`match` 按库存顺序取首个符合条件者，已有库存时可能选到其他接单人，属预期行为。

## 订单命令

| 命令 | 行为 |
| --- | --- |
| `match 时间 是否签到 性别 完整消息 [下单人昵称]` | 按时段、签到、性别选人，创建 `matched` 订单并占用库存 |
| `arrive 订单号` | 记录到达，进入 `arrived` |
| `leave 订单号` | 记录离开并标记 `completed` |
| `extra 订单号 加价原因` | 记录一项加价，总价 +5 元 |
| `settle 订单号` | 标记 `settled`，记录平台抽成与接单人实收 |
| `query 订单号` | 查看履约进度、报价与结算 |
| `add_supply 姓名 可用时间 是否签到 性别` | 添加接单人记录 |
| `list_supply` | 查看接单人库存与占用状态 |

## 项目状态与 Roadmap

**状态**：可运行原型，未正式上线。撮合、订单状态机与结算已实测跑通；通知与付款在仓库之外（经纪人在微信中转发文案）。

<details>
<summary>已知边界与后续改进方向（点击展开）</summary>

- **撮合时间粒度**：订单管理入口只比较早八/下午/晚课三个时段，可能选到不同日期的库存；独立撮合脚本条件更细，但要求供给记录包含 `course_type` 与 `expected_price`，而 `add_supply` 写入的记录暂缺这两个字段。
- **订单确认环节**：微信工作流包含双方回复确认，当前 `match` 创建订单即占用库存，尚无「确认/拒绝」命令与预留超时释放。
- **数据写入**：脚本整份读写 JSON，并发命令可能互相覆盖；重复 `extra` 会重复加价。
- **改进方向**：统一两个入口的撮合规则并按实际日期+时段匹配；补齐确认、拒绝与超时释放；单机试运营可用 SQLite 替换 JSON，并把档期预留与建单放进同一事务，约束同一档期最多一个有效占用。
</details>
