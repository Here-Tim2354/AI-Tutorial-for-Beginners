# 什么是 Codemode：底座“大脑”与执行“双手”的分离及编排

- **来源**：Armin Ronacher 技术博客（Flask 框架作者、Earendil 联合创始人、Pi 1.0 核心构建者）
- **作者**：Armin Ronacher
- **发布日期**：2026-10-06
- **原文链接**：https://lucumr.pocoo.org/2026/10/6/codemode/

---

一年多以前，我曾在博客上连续写了几篇文章，建议大家不要把大量自定义工具（或 MCP 服务器）直接塞进大模型的上下文窗口里，而应该多用脚本。当时我最核心的观点是“代码就是你所需要的全部（Code Is All You Need）”以及“MCP 需要代码”。

随着 **Pi 1.0** 的发布，我们通过 **Codemode** 正式加入了对 MCP 的支持。在某种程度上这是水到渠成，但对另一些熟悉我们极简理念的人来说可能有点意外。因此，我想在这篇博客里分享关于 Codemode 真正含义的最新思考。

---

## 工具到底是什么（What Are Tools）？

当像 Pi 这样的智能体底座（Harness）向大语言模型提供可调用的工具时，它实际上是把工具定义（Tool definitions）发给服务端，转换成特定的 Token 结构。模型是否倾向于调用某个工具，取决于它在强化学习（RL）阶段接受了怎样的训练。

过去我们之所以强烈偏爱 CLI（命令行工具）和 `bash`，是因为命令行天然支持轻松组合多次调用（管道、重定向、脚本），而且大模型在预训练阶段早就彻底摸透了文件系统是如何工作的——当模型调用 `echo foo > /tmp/test.txt` 时，它心知肚明在这条命令执行完后，`/tmp` 目录下就会多出一个叫 `test.txt` 的文件。

然而，**`bash` 有一个根本性的局限：它只能组合那些作为外部程序运行的东西。** 而在智能体系统中，有相当一部分核心能力并不是外部可执行程序，而是智能体底座的**原生工具（Native tools）**——并且它们在架构上也只能作为底座原生工具存在：

1. **多模态读取（如 `read` 或 `view_image`）**：如果一个多模态大模型需要查看一张图片，它不能在 `bash` 里跑 `cat image.png`，因为外围底座必须把真正的图像二进制载荷按照大模型协议格式注入到对话上下文中。
2. **子智能体编排（Sub-agents）**：为了派生（Spawn）和编排子智能体，你很难绕开底座本身提供的控制接口。更关键的问题在于：**代码究竟运行在哪里？**

---

## 大脑 vs. 双手（Brains vs. Hands）：底座与执行环境的信任边界分离

为了真正理解 Codemode，我们必须先想清楚智能体系统的各个部分究竟运行在哪里。在现代智能体架构中，通常存在**两个截然不同的系统**：

1. **大脑（The Brain —— 即 Harness 底座）**：它运行在宿主机上，是**受信任的（Trusted）**控制中心。
2. **双手（The Hands —— 即 Execution Environment 执行环境）**：这是 `bash` 命令和外部工具真正落地执行的目标环境（Target environment）。

```mermaid
flowchart LR
    subgraph 宿主机受信任区 ["1. 大脑：Harness 底座层 (受信任宿主)"]
        LLM[LLM 推理流] <--> CM[Codemode 沙盒<br/>QuickJS in WASM<br/>无网络 / 无文件系统 / 仅编排工具与模型]
        CM <--> Store[会话持久化状态<br/>store / load]
        CM <--> Models[内部非 LLM 模型 API<br/>图像生成 / 分类器]
    end
    subgraph 隔离执行区 ["2. 双手：Execution Environment (目标执行环境)"]
        Bash[Bash / 命令行与文件系统沙盒]
    end
    CM -->|跨边界受控调用| Bash
```

在底座“大脑”与运行 `bash` 的目标“双手”之间划出一条清晰的分界线，会带来极其重要的架构后果：

- 它们可以运行在**完全不同的文件系统**上（例如底座跑在你的笔记本上，而 `bash` 执行环境跑在远程服务器、Docker 容器或像 Gondolin 这样的沙盒里）；
- 它们拥有**截然不同的信任等级（Levels of trust）**：你的 `bash` 执行环境可以被严密地关进沙盒，但底座本身掌控着会话状态、API 密钥与子智能体调度。

---

## 编排底座（Orchestrating The Harness）：Codemode 真正做的事

这就引出了 **Codemode** 的真正定位：**它是大语言模型用来在“底座侧（Harness side）”——而非目标执行环境侧——表达和编排复杂操作的机制。**

在 Pi 中，Codemode 运行在底座自身内部的一个专属微型沙盒里：具体而言，它运行在一个编译为 WebAssembly (WASM) 的 **QuickJS** 引擎中，并带有刻意设定的严格限制：**没有网络访问、没有文件系统访问、没有定时器、内存严格受限。它唯一能与外界交互的方式，就是调用底座暴露给它的工具（`tools.*`）与模型接口（`models.*`）。**

（“Codemode”这个名字要归功于我们在 Cloudflare 的朋友们，是他们率先造出了这个词。）

相比于传统的单步工具调用，Codemode 赋予了智能体四项核心能力：

1. **在进入上下文窗口前以结构化方式处理海量输出**：如果模型直接发起普通 `bash` 工具调用，为了防止撑爆上下文，底座只能截取最后 2,000 行文本塞回给模型；但如果模型通过 Codemode 发起调用，JavaScript 代码可以直接拿到完整的结构化返回对象，在代码里过滤、切片、排序后，只把最终几十行的结论返回给大模型。
2. **原生表达并发与探测工作流**：因为 Codemode 就是标准的 JavaScript，智能体现在形成了一种非常自然的探索习惯——先写几行代码探测前 5–10 条数据的结构长什么样，摸清规律后，紧接着写一段使用 `Promise.all` 的 Codemode 脚本一次性并发处理后续上百条数据（Pi 底座在底层会自动将并发工具执行队列限制在安全阈值内）。
3. **将会话状态持久化写入对话记录（`store` & `load`）**：一次 Codemode 调用可以通过 `store(key, value)` 把清洗好的结构化数据直接存进当前会话记录中，供后续的 Codemode 调用通过 `load(key)` 随时读取，而且这一切都安全地发生在底座宿主侧。
4. **零上下文污染地调用非主模型能力（图像生成与分类器）**：在 Pi 核心 SDK 中，我们内置了图像生成模型（Image models）和高速单次分类器模型（Classifier models，如 Jev）。如果把它们做成普通工具长期挂在系统提示词里，平时纯属浪费 Token；而通过将其暴露在 Codemode 的 `models.*` 命名空间下，智能体可以在需要时直接写几行代码调用它们！

---

## 真实会话中的 Codemode 实战案例

下面展示几段取自真实 Pi 会话的 Codemode 代码（100% 由智能体自主编写生成）：

### 案例 1：调用内部图像模型生成图片并同时注入上下文与磁盘

```javascript
const [painter] = await models.getAvailableOfType("image");
const result = await models.generateImages(painter, {
  input: [{ type: "text", text: "A cute little puppy sitting on a grassy lawn, soft natural light, photorealistic" }],
});
if (result.stopReason !== "stop") return result.errorMessage;

for (const block of result.output) {
  if (block.type === "image") image(block);
  else text(block.text);
}
```

注意这里的 `image(block)` 调用：底座一方面会将生成的图片作为多模态图像块直接传回给大模型，让模型亲眼看到自己画了什么；另一方面会自动将其保存为临时磁盘文件并返回路径，方便模型后续在 `bash` 中继续处理这张图片。

### 案例 2：拉取 100 个 GitHub Issues 并并发调用轻量分类器做情绪打分

在这个例子里，智能体先用 `bash` 调 `gh` 拉取了 100 个 Issue，然后用 `Promise.all` 并发调用高速分类器模型 `jev` 对每个 Issue 的情绪（正面/中性/负面）、挫败感分数与类别进行结构化打分，把全量结果存入 `store("sentiment_results", results)`，最后只向主大模型返回挫败感最高的前 12 个 Issue：

```javascript
const jev = await models.getModelOfType("classifier", "typesafe", "jev-latest");
const r = await tools.bash({
  command: "gh issue list --state open --limit 100 --json number,title,body,comments",
});
const issues = JSON.parse(r.output);

const results = await Promise.all(issues.map(async (issue) => {
  const res = await models.classify(jev, {
    state: {
      title: issue.title,
      body: (issue.body || "").slice(0, 4000),
      comments: issue.comments.slice(-5).map(c => c.body.slice(0, 800)),
    },
    questions: {
      sentiment: {
        type: "choice",
        instructions: "What is the overall sentiment of the author towards pi?",
        criteria: {
          positive: "Appreciative, happy, constructive praise",
          neutral: "Matter-of-fact report or request without emotion",
          negative: "Frustrated, annoyed, upset, or angry",
        },
      },
      frustration: {
        type: "score",
        instructions: "How frustrated is the reporter?",
        criteria: ["not at all", "mildly", "clearly frustrated", "very angry"],
      },
    },
  });
  if (res.stopReason !== "stop") {
    return { n: issue.number, title: issue.title, error: res.errorMessage };
  }
  return { n: issue.number, title: issue.title, ...res.answers };
}));

store("sentiment_results", results);
return results
  .filter(r => !r.error)
  .sort((a, b) => b.frustration.score - a.frustration.score)
  .slice(0, 12)
  .map(r => `#${r.n} ${r.frustration.score.toFixed(2)} ${r.title}`);
```

### 案例 3：渐进式发现与并发调用 MCP 服务器

由于我们绝不会把庞大的 MCP 工具列表直接倾倒进主模型的上下文中，智能体在 Codemode 中可以先通过内置的工具搜索接口（`searchTools` / `describeTool`）按需发现已连接 MCP 服务器上的工具，然后直接用 `Promise.allSettled` 并发查询所有组织的全部项目：

```javascript
const orgs = await tools.mcp__sentry__find_organizations({});
const { organizations } = orgs.structuredContent;
const results = await Promise.allSettled(organizations.map(org =>
  tools.mcp__sentry__find_projects({
    organizationSlug: org.slug,
    regionUrl: org.regionUrl,
  })
));
return organizations.map((org, i) => {
  const r = results[i];
  if (r.status !== "fulfilled") return { org: org.slug, error: String(r.reason) };
  return {
    org: org.slug,
    projects: r.value.structuredContent.projects.map(p => p.slug),
  };
});
```

---

## 当前 MCP 生态的痛点与对未来的建议

目前 Codemode 配合 MCP 使用时最大的痛点，在于许多旧的 MCP 服务器在编写时还没考虑到底座会用 Codemode 来调它们（甚至有些服务器自己在内部又套了一层 Codemode，导致出现“在 JavaScript 字符串里拼装转义另一段 JavaScript”的套娃惨剧）。为了让 MCP 在 Codemode 时代真正发挥威力，MCP 服务端应当遵循四项改进：

1. **必须返回结构化内容（Structured content）**：利用 MCP 的 `outputSchema` 返回干净、强类型的 JSON，而非只适合人眼阅读的拼装文本。
2. **保持返回结构的一致性（Consistent results）**：不要根据结果条数动态改变返回 JSON 的字段结构（否则智能体先取 5 条探测出的解析代码，在批量跑 100 条时就会直接报错）。
3. **补齐大体积二进制数据支持**；
4. **支持跨服务器的组合式工具搜索（Composable tool search）**。

总而言之，Codemode 绝非对我一年前“拥抱 CLI 与代码”主张的反转；恰恰相反，整个行业终于殊途同归地意识到了**“代码才是最好的工具粘合剂”**。而 Codemode 更进一步，在受信任的智能体底座内部，为智能体打开了一扇安全、高并发、零上下文污染地编排万物的大门。
