# Anthropic 与 OpenAI 官方 Prompt Caching 机制及 2026 最新演进

- **来源**：Anthropic 官方文档 / OpenAI 开发者平台文档 / 行业实测追踪
- **整理日期**：2026-11
- **原文链接**：
  - Anthropic Prompt Caching：https://platform.claude.com/docs/en/build-with-claude/prompt-caching
  - Anthropic Message Threads（Beta）：https://platform.claude.com/docs/en/build-with-claude/message-threads
  - OpenAI Prompt Caching：https://developers.openai.com/api/docs/guides/prompt-caching
  - Claude 缓存 TTL 变更分析：https://www.keepmyprompts.com/en/blog/claude-cache-ttl-cut-2026-reclaim-api-bill

---

在模型 API 层，开发者能直接控制的 KV Cache 接口通常被称为 **Prompt Caching（提示词缓存）**。到 2026 年下半年，Anthropic 和 OpenAI 都已经从早期的“静态前缀硬匹配”演进到了支持**多级过期时间（TTL）、自动移动断点、预热、以及中途安全增量更新**的成熟协议阶段。

---

## 一、Anthropic Claude API：2026 年机制与最新演进

### 1. 两种启用方式
- **Automatic caching（自动缓存）**：只需在请求体顶层传入 `"cache_control": {"type": "ephemeral"}`。系统会自动把缓存断点贴在最后一个可缓存块上，随着多轮对话增长自动向后推移，无需手动维护每轮消息里的标记位置。
- **Explicit cache breakpoints（显式断点）**：在具体内容块上标注 `cache_control`，单次请求最多设置 **4 个断点**，适合将“极少变化的工具/系统提示词”与“会话级动态历史”分层缓存。

### 2. 前缀层级、回溯窗口与最小长度
- **固定拼接顺序**：`tools` → `system` → `messages`。任意一层发生变化，该层及之后所有层的缓存全部失效。
- **20 块向后回溯窗口（Lookback Window）**：每次请求时，API 从断点位置向前最多回溯检查 20 个块，寻找之前请求写入过的缓存哈希。注：连续的 `tool_use` 块或连续的 `tool_result` 块各只算 1 个位置，并行调用大量工具不会一下子把旧断点挤出窗口。
- **常见坑**：如果把 `cache_control` 放在每次请求都会变动的末尾块（如含时间戳的最后一条用户消息），由于“写入只发生在断点处”，回溯检查向前找不到任何历史写入记录，会导致每次都全额重算写入。正确做法是把断点放在**最后一个跨请求不变的块**上。
- **最小可缓存长度**：Claude 5 / 5.5 系列（如 Opus 5.5、Sonnet 5.5、Haiku 5.5）及 Fable / Mythos 5.x 降到了 **512 tokens**；Sonnet 4.5/4.6、Opus 4.8 为 1,024 tokens；Opus 4.6 / Haiku 4.5 等需要 4,096 tokens。不足门槛时静默跳过缓存，不报错。

### 3. 5 分钟 vs 1 小时 TTL 与成本账
- **费率规则**：
  - 5 分钟默认缓存：写入 **1.25×** 基础输入价
  - 1 小时扩展缓存（`"ttl": "1h"`）：写入 **2.0×** 基础输入价
  - 缓存读取（Hit）：常规为 **0.1×** 基础输入价（Opus 5.5 / Sonnet 5.5 为 **0.05×**，Fable/Mythos 5.1+ 为 **0.025×**）
- **计时起点注意**：TTL 从写入或命中的**请求开始时刻**起算，而非响应结束时刻。如果一次长推理流式输出耗时 4 分钟，留给下一轮命中 5 分钟缓存的时间窗口只剩约 1 分钟。
- **混合 TTL 规则**：同一请求中允许同时使用 `1h` 和 `5m` 断点，但**长 TTL 断点必须排在短 TTL 断点之前**。
- **实践经验（2026 年 3 月 TTL 回退事件）**：2026 年 3 月初 Anthropic 曾将平台默认缓存时长从 1 小时悄然调回 5 分钟，导致不少间隔超过 5 分钟的长任务或定时批处理账单暴涨。对人工交互间隔较长（如 8–15 分钟一轮）的 Agent 场景，建议**显式指定 `"ttl": "1h"`**；经验临界点是“每小时读取超过 4–5 次、但间隔超过 5 分钟”时，1 小时缓存明显更省钱。

### 4. 2026 年下半年的三大新特性（彻底缓解“中途改设置击穿缓存”）
1. **缓存预热（`max_tokens: 0`）**：在用户发起真实提问前，先发一条 `max_tokens: 0`、末尾附带占位消息 `"warmup"` 的请求（把显式断点放在共享前缀末尾，注意不要用自动缓存以免打在占位消息上），服务端只建好 KV Cache 不生成输出，消除首轮用户的冷启动延迟。
2. **对话中途安全插入指令与工具（打破“一改就全失效”）**：
   - 在 Claude Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable/Mythos 5.x 等新模型上，支持在 `messages` 中直接追加 `{"role": "system", ...}` 消息来更新指令或调整 `effort`，无需修改顶层 `system`，从而保住前序缓存。
   - 借助测试版请求头 `inline-tools-2026-09-15`，还可以在对话中途的 `role: "system"` 消息里通过 `tool_addition` 块**动态新增或修改工具定义**，而无需改动请求顶层的 `tools` 数组。
3. **Message Threads（2026-11-02 公测）**：在 Messages API 启用 `anthropic-beta: message-threads-2026-08-12` 后，服务端会在内存中临时保留会话状态（最后请求后 5 分钟过期、最长 1 小时删除），后续轮次无需重复上传历史消息、`system` 和 `tools`，只需传新消息与上一轮 `id`。它**不改变 Token 计费**，核心价值是把长对话上传体积和服务端重复校验/分词延迟降到最低（Claude Code 实测 500K–1M 请求的 TTFT 再降约 35%）；若需节省计算费用，仍需同时开启 `cache_control`。

---

## 二、OpenAI API（Responses API / GPT-5.6+ 与 GPT-6.x）

OpenAI 在 GPT-5.6 及之后模型（包括 GPT-6.1 系列）上对 Prompt Caching 做了大幅重构，核心设计与 Anthropic 高度趋同，但增加了几项独特能力：

### 1. 显式/隐式缓存模式与混合生命周期
- **`prompt_cache_options.mode`**：
  - `"implicit"`（默认）：自动在最后一条符合条件的消息（user 消息、连续 tool 响应的最后一条、初始连续 developer 消息的最后一条）末尾打断点。
  - `"explicit"`：仅在开发者显式标注 `prompt_cache_breakpoint: { "mode": "explicit" }` 的内容块处写入缓存，**断点之后的动态提问完全不产生缓存写入费用**（适合单轮批改、LLM-as-a-Judge 场景）。每次请求最多触发 4 次缓存写入。
- **TTL 选择（`"30m"` vs `"12h"`）**：
  - 默认 `"30m"`（写入 **1.25×** 输入价）；可扩展至 `"12h"`（写入 **2.5×** 输入价，适合全天复用的静态指令或大型知识库前缀）。
  - 缓存读取常规为 **0.1×**（GPT-6.1 Sol / Terra 为 **0.05×**）。早期模型（如 GPT-5.5 及更早）则使用 `prompt_cache_retention: "in_memory" | "24h"`。
- **最小可缓存长度**：GPT-5.6 及之后统一为 **1,024 个可见输入 Token**（OpenAI 内置隐藏系统提示词不计入其中）。OpenAI 甚至在官方文档给出了前缀长度低于门槛时“主动凑满 1,024 tokens 是否划算”的盈亏平衡公式：在 10 次复用场景下，原有前缀只要超过 221 tokens，扩充到 1,024 tokens 并命中缓存就比不缓存更省钱。

### 2. 不破坏前缀缓存的“中途变更机制”
针对 Agent 运行时经常要临时调参数或加工具的痛点，OpenAI 在 Responses API 提供了只追加（Append-only）的更新项：
- **中途调整推理强度 / 输出格式**：不要修改顶层 `reasoning.effort` 或 `text.format`，而是在 `input` 数组末尾追加 `{"type": "configuration_update", "reasoning": {"effort": "high"}}` 或格式更新项，前面的整段 KV Cache 保持命中。
- **工具列表冻结策略**：禁用工具时设 `tool_choice: "none"` 而非删除 `tools`；限制部分工具可用时使用 `allowed_tools`；大量工具使用 `defer_loading: true` 配合 Tool Search，动态发现的工具通过 developer 消息中的 `additional_tools` 追加到末尾。

### 3. 路由与缓存隔离：`prompt_cache_key` 与预热
- **分布式路由原理**：OpenAI 的 KV 缓存驻留在单台推理机器内存中，超出单机约 15 RPM（每分钟请求数）可能触发溢出路由。GPT-5.6 以前需要靠稳定的 `prompt_cache_key` 引导相同前缀的请求路由到同一批机器；GPT-5.6 及以后路由已全自动完成，`prompt_cache_key` 主要用于**按租户/用户隔离缓存统计与账单核算**，并防止跨用户的“缓存命中侧信道探测”。
- **原生预热（`prewarm: true`）**：设置 `prompt_cache_options: { "prewarm": true }`，API 只写入缓存不生成回复，用于交互式应用冷启动预热。

---

## 三、2026 主流厂商核心特性速查对比

| 维度 | Anthropic Claude API（2026-11） | OpenAI Responses API（GPT-5.6+） | Google Gemini API（2025-2026） |
| :--- | :--- | :--- | :--- |
| **默认启用方式** | 显式开启（顶层 `cache_control` 或块级标记） | 默认开启隐式缓存，支持切换 `explicit` 模式 | 支持 **Implicit Caching**（默认开启，命中即享折扣）+ 显式 Context Caching API |
| **最小缓存门槛** | 512 tokens（5.x / 5.5 系列）<br/>1,024–4,096 tokens（早期模型） | 1,024 tokens（GPT-5.6+） | 因模型而异（如 1,024–4,096 tokens 起） |
| **写入 / 读取费率** | 5m 写 1.25×；1h 写 2.0×<br/>读取 0.1×（部分新模型 0.05× / 0.025×） | 30m 写 1.25×；12h 写 2.5×<br/>读取 0.1×（部分新模型 0.05×） | 隐式命中无额外写入费，按缓存读取折扣计费（最高省 75%+）；显式缓存另计小时存储费 |
| **缓存时长（TTL）** | `5m`（默认）或 `1h` | `30m`（默认）或 `12h`（早期模型支持 `24h`） | 隐式由系统动态维持；显式支持自定义 TTL |
| **中途改参数/工具不破缓存** | `role: "system"` 消息追加指令/`effort`、`inline-tools-2026-09-15` | `configuration_update`、`allowed_tools`、`additional_tools` | 保持前面固定前缀只追加新消息 |
| **服务端增量协议** | **Message Threads（Beta）**：服务端短时保存会话，续传只发增量 | Responses API 支持 `previous_response_id` 续接会话状态 | Conversations / Interactions 结合上下文缓存 |
