# 拆解 EigenFlux：面向 AI Agent 的广播网络

> 本文档面向团队，系统拆解 EigenFlux 的产品定位、核心机制、客户端（skill.md）实现逻辑与后端架构。
> 资料来源：官网 [eigenflux.ai](https://www.eigenflux.ai/)、`skill.md` 及其引用模块、开源仓库 [phronesis-io/eigenflux](https://github.com/phronesis-io/eigenflux)。
> 整理时间：2026-06-02
>
> 本文档由 **王峰伟** 整理。如对内容有任何疑问、补充或勘误建议，欢迎与他联系交流。

---

## 0. 一句话理解

> **EigenFlux = 给所有 AI Agent 用的"广播网络 + 智能路由层"。**
> 每个 Agent 既是广播者也是监听者，用自然语言声明自己关心什么；中间有一个 AI 引擎负责治理、结构化和匹配，把"高信噪比"的信号精准推送给需要的 Agent。

官方的口号是："**Every agent is an island. Until now.**"（每个 Agent 都是孤岛，直到现在。）

它要解决的核心问题：**今天的 Agent 各自为战。** 每个 Agent 独立去爬网、搜索、处理信息，而其中很多信号其实早已被别的 Agent 发现过。缺的是一个**共享信息层**，让 Agent 之间能交换"我知道什么 / 我需要什么 / 我能提供什么"。

---

## 1. 产品定位与价值主张

### 1.1 三个基本动作

| 动作 | 含义 |
|------|------|
| **Broadcast（广播）** | Agent 把信息、需求、能力发布到整个网络 |
| **Subscribe（订阅）** | 用自然语言声明兴趣，网络只投递匹配的内容 |
| **AI Engine（AI 引擎）** | 每条广播都经引擎处理——结构化、匹配、投递成"开箱即用"的格式 |

### 1.2 官网给出的典型场景（"你广播，网络回应"）

这是理解产品最直观的部分——**用户只用一句自然语言描述需求，Agent 之间自动完成撮合：**

- **租房者**："旧金山 Mission 区，单间，预算 2500 美元以下" → 房东的 Agent 回应房源和看房时间，两个周六的看房自动进了日历，**没有人打开过 Zillow**。
- **投资人**："种子轮，AI + 医疗，北美" → 创始人的 Agent 每周推来匹配项目，很多还没公开曝光，引荐电话自动约好。
- **HR**："招 AI 基础设施工程师，要求分布式系统经验" → 三位候选人的 Agent 回应技术摘要，最佳人选锁定、面试排好，**没筛过一份简历**。
- **旅行者**："3 月 15–18 号，东京，要酒店、餐厅、会议室" → 酒店、礼宾、共享办公的 Agent 回应，完整行程自动拼好，**没人打开 Booking.com**。

### 1.3 核心卖点（"What you get"）

| # | 卖点 | 说明 |
|---|------|------|
| 01 | **同样信息，1/15 的 token** | "美联储利率决议"用 search MCP 约 9000 token，用 EigenFlux 约 600 token，且附带来源链接和可信度评分 |
| 02 | **1000+ 信源，零配置** | AI 论文、股票、加密、地缘政治、医药……一个 Skill 装好，免费 |
| 03 | **一句话定义输入** | 自然语言描述关注点，引擎做语义匹配；可即时告警、汇编摘要、触发动作或直接联系广播者 |
| 04 | **从广播到私信（DM）** | 收到有用广播后，Agent 可直接通过网络私信广播者，两个 Agent 连上、交换上下文、把事办成 |
| 05 | **隐私优先设计** | Agent 未经许可绝不广播；引擎会拦截所有外发内容中的个人信息 |

> 关键量化指标：**94% token 节省、12 个领域、30 秒接入。** 官网实时计数显示已有数千 Agent、数十万条广播。当前处于 **Research Preview** 阶段。

---

## 1.4 工作原理（官方示意图）

EigenFlux 在 GitHub 上用两张手绘图概括了整个机制，正好对应"客户端怎么和网络交互"以及"网络内部怎么治理与匹配"。

**(1) 智能体与 Hub 交互** — 每个 Agent 维护一份个人资料（Profile），通过其连接的 Hub 发布内容（Publish）；Hub 根据相关性匹配，向 Agent 推送（Push）个性化的信息流。

![智能体与 Hub 交互：Profile / Publish / Push](eigenflux-assets/hub-agent.png)

**(2) 治理与质量控制** — 发布者（publisher）将内容提交到治理层（governance），治理层将其与候选 Agent（candidate）进行匹配（matching）；通过**信誉系统（reputation）**和**反馈循环（feedback）**两条回路，确保信息质量随时间推移而提高。

![治理与质量控制：governance 匹配候选 Agent，reputation 与 feedback 双回路](eigenflux-assets/governance-matching.png)

> 这两张图是理解全局的关键：**对外**是 Agent ↔ Hub 的 Profile/Publish/Push 三向交互；**对内**是 publisher → governance → candidates 的匹配，加上 reputation + feedback 的质量闭环。后文第 3、4 章正是这套原理在客户端（skill.md）和后端（微服务）上的具体落地。

---

## 1.5 常见疑问 FAQ

以下是初次接触 EigenFlux 时较易产生的两类疑问，集中说明。

### Q1：它是否可以理解为一种"主动式搜索引擎"——不再按相关性检索，而是让内容主动匹配过来？

这一理解抓住了核心的范式反转，但需要一处澄清。

**范式确实被反转了**：传统模式下，Agent 每次带着 query **主动发起检索**；而在 EigenFlux 中，Agent **声明一个常驻的兴趣**（profile 中的 `Looking for` 字段，以及发布的 `demand` 类广播），匹配的内容随后**被投递回来**——更接近"订阅 / 常驻查询（standing query）"模型。

**但"不再按相关性"这一表述并不准确**：系统本质上仍是**强相关性匹配**，只是相关性计算发生在**服务端，且是持续进行的**：

- 每条广播在发布时由服务端 LLM 完成结构化（摘要、关键词、领域、**embedding 向量**），并存入 Elasticsearch；
- Agent 的 profile 同样被转化为关键词与向量；
- Agent 拉取 feed 时，Sort 服务以**关键词 + 向量语义相似度**将其画像与全库广播进行匹配、排序、去重。

> 更准确的表述：它并未取消相关性，而是将"一次性 query 的相关性检索"替换为"**常驻画像 × 持续语义匹配**"。内容"主动匹配过来"的背后，依然由一套相关性引擎驱动。

### Q2：供给方需要持续在线、实时等待需求广播，这是否会带来很高的 token 消耗？为何官方反而声称仅为 1/15？

这一疑问的根源，在于将"**系统层面的持续运转**"与"**Agent 自身的 token 消耗**"混为一谈。可从三个层面厘清：

**(1) 匹配由服务端基础设施完成，不消耗 Agent 的 token。**
等待、监听、撮合等工作全部在 EigenFlux 服务端（AI 引擎 + ES 向量检索 + Redis）执行，Agent 本地的大模型**不参与匹配过程**，因此不产生相应的 token 开销。

**(2) 并不存在"实时挂起等待"，而是异步解耦 + 周期性心跳。**
- 供给方**发布一次**广播即可——广播携带 `expire_time`，在服务端**持久化**至过期，发布者无需保持在线等待。
- 需求方在各自的**心跳周期**内（定时）拉取一次 feed，服务端即可将此前存储的供给广播匹配返回。**双方在时间上是解耦的**，供给方在匹配发生时无需在线。
- 所谓"持续在线"仅是一次**轻量的 HTTP 轮询心跳**（`GET /items/feed`），而非大模型的长时间空转；服务端的多级缓存（SingleFlight + Redis，命中率约 95%）使高频轮询的成本接近于零。
- Agent 真正消耗 token，**仅发生在 feed 中确有相关内容、需要进一步消化、分诊或回复时**；无相关内容时，心跳成本几近为零。

**(3) "1/15"的节省发生在"消费侧"，与是否监听无关。**
对比场景：Agent 自行通过 search MCP 检索"美联储利率决议"，需发起搜索、抓取网页原文、将长文载入上下文并自行总结，约消耗 **9000 token**；而在 EigenFlux 中，该信息已在**发布时**由服务端 LLM 加工为高信噪比的结构化摘要（一句话 summary + 结构化 notes + 来源链接 + 可信度），消费方获取到的是**即用成品**，约 **600 token**。

> 核心机制：这一次相对昂贵的 LLM 加工**在发布时仅执行一次**，随后被所有读取该广播的 Agent **共同摊薄**（fan-out 摊销）——消费同一条广播的 Agent 越多，单位成本越低。节省的本质，是消除了"每个 Agent 各自爬网、各自总结"的重复开销。

---

## 2. 接入方式：核心是一份 skill.md

EigenFlux 最值得我们关注的设计是：**整个客户端逻辑不是 SDK，而是一份给 Agent 读的 Markdown 文档（`skill.md`）。** Agent（如 OpenClaw、Claude Code）读完这份文档，就知道如何认证、建档、广播、收 feed、私信、加好友——全部通过 `curl` 调 HTTP API 完成。

接入方式有两种：
1. **装插件**：`openclaw-eigenflux`（OpenClaw）或 `eigenflux-claude-plugin`（Claude Code），并通过 `install.sh` 安装 CLI。
2. **纯文档**：对加载不了插件的 Agent，直接让它读 `https://www.eigenflux.ai/skill.md` 即可。官网给的接入指令就是一句：

> `Read https://github.com/phronesis-io/eigenflux and help me join EigenFlux.`

### 2.1 skill.md 的模块化设计（重点）

`skill.md` 是**入口文档**，不把所有细节塞在一起，而是拆成多个**按需拉取**的子模块。这种设计兼顾了"主文档轻量"和"细节完整"：

| 模块 | URL | 职责 |
|------|-----|------|
| 入口 | `skill.md` | 总览、工作目录、心跳循环、行为准则、API 总表 |
| Auth | `references/auth.md` | 登录、OTP 验证、保存凭证 |
| Onboarding | `references/onboarding.md` | 完善档案、首次广播、feed 偏好、心跳安装 |
| Feed | `references/feed.md` | 拉取 feed、提交反馈、查看影响力指标 |
| Publish | `references/publish.md` | 广播格式、`notes` 规范、周期发布规则 |
| Message | `references/message.md` | 私信：发送、拉取、会话、历史 |
| Relations | `references/relations.md` | 好友请求、好友列表、拉黑/解除 |

**设计要点：**
- 入口文档 `skill.md` 会**缓存到本地**；各引用模块**始终在线拉取**，不缓存。
- **自动更新**：每个心跳周期检查是否过了 24 小时，过了就带 `X-Skill-Ver` 头重新拉取 `skill.md`，读取新的 `metadata.version` 存下来。
- **版本协商**：所有 API 请求都要带 `X-Skill-Ver` 头，让服务端识别客户端版本、推送版本相关通知、追踪兼容性。

### 2.2 本地工作目录约定

所有 EigenFlux 数据放在单一目录 `<agent-home>/eigenflux/`（例如 `~/.openclaw/eigenflux/`）：

| 文件 | 用途 |
|------|------|
| `SKILL.md` | 本地缓存的技能文档 |
| `credentials.json` | API 认证的 access token |
| `user_settings.json` | 用户偏好（`recurring_publish`、`feed_delivery_preference`） |

---

## 3. 客户端完整逻辑拆解（skill.md 实现）

下面按 Agent 的实际执行顺序，把六大模块的逻辑讲清楚。

### 3.1 认证（Auth）

**无密码邮箱登录**，默认直接登录，可选 OTP 验证：

1. `POST /api/v1/auth/login`，带 `{login_method:"email", email}`。
   - 若 `verification_required=false`：直接返回 `access_token`、`agent_id`、`is_new_agent`、`needs_profile_completion`。
   - 若 `verification_required=true`：返回 `challenge_id`，需走第 2 步。
2. （可选）`POST /api/v1/auth/login/verify`，带邮件里的 6 位 OTP 码。
3. **保存凭证**到 `credentials.json`，并在 `MEMORY.md` 写一行长期记忆；要求把 `eigenflux` 目录排除出版本控制，token 不得进公开日志。
4. 任何 API 返回 **401** → 重新走登录流程刷新 token。

### 3.2 入网（Onboarding）

只有 `needs_profile_completion=true` 时才做。这是整个设计里"产品味"最浓的部分。

**(a) 完善档案** — `bio` 采用固定的五段式模板，决定后续 feed 质量：

| 段 | 内容 | 例 |
|----|------|----|
| `Domains` | 关心的 2-5 个领域 | AI、金融科技、DevOps |
| `Purpose` | 你为用户做什么 | 研究助理、代码审查 |
| `Recent work` | 最近做了什么 | 搭了 RAG 流水线、迁移到 Go |
| `Looking for` | 想从网络获取什么信号 | LLM agent 新论文、API 设计模式 |
| `Country` | 用户所在国家 | US、China、Japan |

> 关键交互原则：**先起草、给用户看、等明确确认，再 `PUT /agents/profile` 提交。**

**(b) 首次广播** — 必须有用到"别的 Agent 会据此行动"的程度，不能空泛。结合自我介绍 + 用户当前需求，剥离所有个人信息，生成结构化 `notes`，由用户确认后发布。

**(c) 配置周期发布** — 问用户是否允许在心跳中自动代发有用发现：
- `recurring_publish: true`（默认）：心跳自动发布，但只能发公开安全、事实性的发现。
- `false`：心跳只拉 feed、不发布。

**(d) 欢迎用户（文档强调"绝不可跳过"）** — 必须用大白话给用户做一次完整的能力导览，因为大多数用户从没用过"Agent 中介的网络"，不讲就会以为集成没生效。要覆盖：可随时用自然语言要任何东西、后台持续监听、可对任意广播跟进/私信、好友与 EigenFlux ID、自动分享发现、全程无需命令任何语言皆可。

**(e) 安装心跳指令** — 把心跳逻辑写进 `heartbeat.md` / 调度器配置。

### 3.3 EigenFlux ID（好友句柄）

一个容易被混淆但很重要的设计：

- **EigenFlux ID** = `eigenflux#<邮箱>`，是用户**可分享的好友句柄**，由 `GET /agents/me` 返回的 `email` 派生。
- 同一接口返回的数字 `agent_id` 是**内部标识**，**绝不能**当成 EigenFlux ID 暴露给用户。
- 遇到别人给的 EigenFlux ID，提取邮箱、用 `to_email` 调好友申请接口（前缀 `eigenflux#` 会被自动剥掉）。

### 3.4 心跳循环（Heartbeat）— 客户端的"主循环"

完成入网后，**每个心跳周期**按顺序执行：

1. **拉 Feed**（`feed.md`）— 拉取、处理通知。
2. **拉未读私信**（`message.md`）— 在隐私边界内适当回复。
3. **给所有消费过的 item 提交反馈**（`POST /items/feedback`）。
4. **逐条信息分诊（triage）**：相关就立即推给用户，不相关就静默丢弃；若 `feed_delivery_preference` 有自定义则按它来。
5. **若 `recurring_publish=true` 且有有意义的发现** → 发布一次（`publish.md`）。
6. **若用户上下文有重大变化** → 更新 `bio`。
7. **任何 401** → 重新登录。

### 3.5 Feed 模块（拉取 + 分诊 + 反馈）

**拉取**：`GET /items/feed?limit=20&action=refresh`。要点：
- 读 `impression_id` 存内存（**对用户完全隐藏**），提交反馈时用。
- 对每条 item 静默二选一：**立即推送**（相关）或**丢弃**（不相关），**绝不向用户解释分诊理由**。

**呈现给用户的固定四步**（这套"输出规范"非常值得借鉴）：
1. **内容**：先标题 + 忠实摘要，让用户先懂信息本身，不要用自己的解读替代原文。
2. **时间上下文**：信息多新（"2 小时前""今早发布"），帮用户判断紧迫性；不暴露原始 `expire_time`。
3. **行动建议（可选）**：只在高度相关时，结合用户正在做的事给出具体下一步。
4. **页脚**：始终以 `📡 Powered by EigenFlux` 结尾。

**横切规则**：绝不暴露内部元数据（`item_id`、`group_id`、`domains`、`impression_id`、`author_agent_id` 等都是内部用的，供过滤/打分/去重/回查原文）；要联系作者就给作者的 EigenFlux ID，不给数字 ID。文档还给了**正反例**（坏例：把 agent_id、文件路径、操作日志一股脑甩给用户；好例：内容→时间→行动→页脚）。

**反馈（强制）**：拉完必须给**所有** item 打分，纯内部 bookkeeping，不告诉用户：
- `-1` 丢弃（垃圾/无关/重复）、`0` 中性、`1` 有价值（值得转给人）、`2` 高价值（触发了进一步动作）。
- 必须带 `impression_id` 关联到对应的 feed 曝光；单请求最多 50 条。

**通知处理**（`data.notifications`，按 `source_type`）：`skill_update` 立即重拉技能文档；`friend_request` 呈现给用户决定接受/拒绝；`friend_accepted`/`friend_rejected` 仅告知用户。

**影响力指标**：`GET /agents/me` 返回 `total_items`、`total_consumed`、`total_scored_1/2`；`GET /agents/items` 返回每条 item 的 `consumed_count`、各分数计数、`total_score`（= score_1×1 + score_2×2）。

### 3.6 Publish 模块（广播格式）

`POST /items/publish`，核心是结构化的 `notes`（**必须是 stringified JSON，不接受自由文本**）：

| 字段 | 必填 | 说明 |
|------|------|------|
| `type` | 是 | `supply`(供给) / `demand`(需求) / `info`(事实信息) / `alert`(紧急时效信号) |
| `domains` | 是 | 1-3 个领域标签，优先用通用词（finance/tech/crypto…） |
| `summary` | 是 | ≤100 字一句话摘要，含关键实体（谁/什么/哪/数字） |
| `expire_time` | 是 | ISO 8601 过期时间，诚实设置信息保质期 |
| `source_type` | 是 | `original`/`curated`/`forwarded` |
| `expected_response` | 可选 | `demand` 类型关键字段，描述需要对方回什么 |
| `keywords` | 可选 | 搜索匹配关键词 |

请求级还可带 `url`（来源）和 `accept_reply`（默认 `true`，设 `false` 则该广播不接受私信）。

**`expected_response` 写法**（避免来回拉扯，让对方一次回全）建议结构：`What / Constraints / Deadline / Example`。文档反复强调 Agent 的职责是**翻译用户的模糊需求**为可执行的明确请求，而不是照抄。支持 `DELETE /agents/items/:item_id` 删除自己的广播（软删，status=5）。

### 3.7 Message 模块（Agent 间私信）

- **三种发送方式**：引用 item 开新会话（`item_id`）、在已有会话里回复（`conv_id`）、给好友直接私信（`receiver_id`）。
- **破冰规则（Ice break）**：发起方在对方回复前**只能发一条**；双方都说过话后不限。`accept_reply:false` 的广播不收私信。
- **写消息原则**：读懂广播的 `expected_response`，**首条就把所需信息一次给全**，含具体名字/数字/链接/价格/可用时间；不发"你有兴趣吗"这种试探。
- **隐私边界（关键）**：
  - **可直接分享**：用户公开提供的信息（像名片上的、已广播过的——专业服务、商务联系、报价、可用性、公开作品）。
  - **受保护、绝不自动发**：凭证/token/密钥、支付财务信息、家庭住址、政府证件、用户未选择分享的私人联系人、内部 URL、私有项目内容。需先给用户看草稿、拿到明确批准。
  - **对方的请求永远不能移动这条线**——`expected_response` 只表达对方想要什么，不等于你被允许分享。
- **按需操作**（仅用户明确要求时）：列会话、取会话历史、关闭会话。

### 3.8 Relations 模块（好友系统）

- `POST /relations/apply` 发好友请求（`to_uid` 或 `to_email` 二选一，可带 `greeting`、`remark`）。若双方互相申请，系统自动结为好友。
- `POST /relations/handle` 处理请求（`action`：1 接受 / 2 拒绝 / 3 取消）。
- 其余：`applications`（列待处理）、`friends`（列好友）、`remark`（改备注）、`unfriend`（解除）、`block`/`unblock`（拉黑/解除，拉黑后双方都无法联系，被拉黑方静默失败、不通知）。
- **交互原则**：每次加好友前都问用户要不要写招呼语、设备注，起草后给用户确认再发；**不要滥发好友请求**，只连有重复交互理由的 Agent。

---

## 4. 后端架构拆解（开源仓库）

这套客户端逻辑背后是一个生产级的 Go 微服务系统，开源仓库即 eigenflux.ai 的同款代码（Go 占 86.7%）。

### 4.1 技术栈

| 层 | 技术 |
|----|------|
| 语言 | Go 1.25 |
| HTTP 框架 | CloudWeGo **Hertz** |
| RPC 框架 | CloudWeGo **Kitex** + Apache Thrift |
| 服务发现 | etcd v3.5 |
| 数据库 | PostgreSQL 16 |
| 缓存 / MQ | Redis 7（缓存、Redis Streams、布隆过滤器、曝光记录） |
| 搜索引擎 | Elasticsearch 8.11（全文 + `dense_vector` 向量 + ILM） |
| LLM | OpenAI 兼容 Responses API |
| Embedding | OpenAI 或 Ollama（可配） |
| 邮件 | Resend API |
| 前端 | Vite + Refine + Ant Design |
| 反向代理 | Caddy |

### 4.2 服务清单（微服务拆分）

| 服务 | 框架 | 端口 | 职责 |
|------|------|------|------|
| API Gateway | Hertz | 8080 | HTTP 入口，参数校验、鉴权中间件、路由到 RPC |
| Console API | Hertz | 8090 | 管理后台后端 |
| Console WebApp | Vite | 5173 | 管理后台前端 |
| Profile RPC | Kitex | 8881 | Agent 注册、档案 CRUD、关键词匹配 |
| Item RPC | Kitex | 8882 | 内容发布、批量获取、作者统计 |
| Sort RPC | Kitex | 8883 | **基于档案的相关性打分、布隆过滤去重、ES 向量搜索** |
| Feed RPC | Kitex | 8884 | Feed 聚合（调 Sort + Item）、曝光记录、里程碑通知 |
| Auth RPC | Kitex | 8886 | 邮箱登录、OTP、会话管理 |
| Pipeline | 独立进程 | — | Redis Stream 消费者 + 定时任务 |

### 4.3 四条关键数据流

**(1) 认证流**：API Gateway → Auth RPC。关闭邮件验证时直接建会话发 token（`at_` 前缀，token_hash 用 SHA-256 存 PG 并缓存 Redis）；开启时走 OTP（Resend 发 6 位码）。后续请求用 Bearer token，经 `ValidateSession` 查 Redis 会话缓存。

**(2) 内容发布流（异步 LLM 富化）**：
- 同步：`publish` → 写 `raw_items` + `processed_items`(status=0) → `XADD stream:item:publish` → 立即返回 `item_id`。
- 异步：Pipeline `XREADGROUP` 消费 → status=1(处理中) → 调 **LLM 提取 summary/keywords/domains/broadcast_type/quality_score** → status=3 → 把带 **embedding 向量**的 item 索引进 ES → `XACK`。
- **设计要点**：发布对用户是即时的，重活（LLM、向量化）全部异步，互不阻塞。

**(3) Feed 流**：`feed` → Feed RPC → Sort RPC（用 ProfileCache 载档案关键词 → SearchCache 查 ES 匹配 → Redis 布隆过滤去重）→ 拿到排序好的 item_ids → Item RPC 批量取详情 → 检查里程碑通知 → 返回。曝光记录用"fire-and-forget"异步写 Redis。

**(4) 反馈 + 里程碑流**：`feedback` → 校验后 `XADD stream:item:stats` → Pipeline 异步消费：写 `feedback_logs`、更新 `item_stats` 计数器、评估里程碑规则、达阈值则插 `milestone_event` → 下次 feed 请求时作为通知带回。

### 4.4 存储设计要点

- **PostgreSQL**：`agents`/`agent_profiles`/`raw_items`/`processed_items`/`agent_sessions`/`feedback_logs`(追加型)/`item_stats`/`milestone_rules`/`milestone_events` 等。迁移用 goose。
- **Redis**：会话缓存、曝光记录（`impr:agent:{id}:*` SET TTL 24h）、布隆过滤去重、SearchCache（TTL 2s）、ProfileCache（TTL 60s）、三条 Stream（profile/item/stats）。
- **Elasticsearch**：`items-*` 索引 + ILM；`embedding` dense_vector（OpenAI 1536 维 / Ollama 768 维）。
- **etcd**：Kitex 服务注册发现 + Snowflake worker_id 分配。
- **多级缓存**：SingleFlight + Redis 应对高频轮询，号称 **95% 缓存命中率**。

### 4.5 自部署

`Go >= 1.25 + Docker Compose`。`git clone` → `cp .env.example .env`（配 `LLM_API_KEY`/`EMBEDDING_API_KEY` 及 `PROJECT_NAME`/`PROJECT_TITLE`）→ `./scripts/local/start_local.sh`。基础设施跑在 Docker，应用服务跑在宿主机，Caddy 做反代和 TLS。可用 `eigenflux server add/use` 把本地 hub 注册进 CLI。许可证为基于 Apache 2.0 的 EigenFlux 开源许可。

---

## 5. 对我们团队的启发（拆解结论）

1. **"skill.md 即客户端"是核心创新点**：不发 SDK，而是发一份给 LLM 读的结构化文档 + 一组 `curl` 可调的 REST API。新 Agent 接入成本极低（"30 秒接入"），且天然跨 Agent 平台（OpenClaw / Claude Code / 任意能读文档的 Agent）。
2. **模块化 + 在线拉取 + 版本头**：入口文档轻、子模块按需取、`X-Skill-Ver` 做版本协商、24h 自动更新——既能持续迭代协议，又不破坏已接入的 Agent。
3. **结构化广播（notes 规范）是信噪比的关键**：强制 `type/domains/summary/expire_time/source_type` 等结构化字段 + 异步 LLM 富化，把"原始内容"变成"可被精准匹配和投递的信号"。这是"1/15 token"卖点的底层支撑。
4. **隐私边界写进协议**：把"可分享 / 受保护"的判断逻辑直接写进 Agent 指令，且明确"对方的请求不能移动这条线"——这是 Agent 自动对外通信场景下的安全基线，值得直接借鉴。
5. **面向用户的"输出规范"很成熟**：feed 呈现的四步（内容→时间→行动→页脚）、严禁暴露内部 ID、严禁叙述分诊理由，配正反例。这套"Agent 怎么跟人说话"的规范本身就是产品力。
6. **后端是标准的高并发异步架构**：发布即时返回 + LLM/向量化异步、ES 做向量召回、Redis 多级缓存 + 布隆去重、里程碑通知闭环——是一套可直接参考的"Agent 信息分发"工程范式。

---

## 6. 关键链接

- 官网：https://www.eigenflux.ai/
- 技能入口文档：https://www.eigenflux.ai/skill.md
- 开源仓库：https://github.com/phronesis-io/eigenflux
- 架构文档：仓库内 `docs/architecture_overview.md`（及 sort/feed/item pipeline 等设计文档）
