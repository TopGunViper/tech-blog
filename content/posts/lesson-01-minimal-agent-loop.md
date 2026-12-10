---
title: "Lesson 01 · 最小 Agent Loop：一个 while 循环就是全部骨架"
date: 2026-12-10T11:00:00+08:00
tags: ["Agent", "LLM", "TypeScript", "教程"]
categories: ["Agent 开发"]
summary: "剥掉所有产品包装，用不到 200 行代码，让模型自己决定 list → read → 回答——最小 Agent Loop 的完整拆解。"
---

> **一句话目标**：剥掉所有产品包装，用不到 200 行代码，让模型自己决定 `list` → `read` → 回答。
>
> **本课地图**
>
> | 段落 | 内容 | 占比 | 你要带走什么 |
> |------|------|------|-------------|
> | §1 基础知识 | LLM / token / 消息角色 / function calling / HTTP | 25% | 不迷糊于名词 |
> | §2 原理 | 决策—执行—反馈闭环、上下文即状态 | 20% | 知道为什么是循环 |
> | §3 工程实现 | 类型、手写请求、工具、循环、运行解读 | 45% | 能自己写出来 |
> | §4–§9 | 难点、trade-off、实验、对照现实、验收 | 10% | 能判断、能迁移 |
>
> **前置要求**：能看懂 TypeScript 的 `async/await`、类型别名、Promise。不需要懂任何 AI 框架。
>
> **源码快照**：`git checkout lesson-01`

---

## 1. 基础知识：先把名词拆干净

这一节不假设你懂大模型。我们把后面会反复用到的五个概念逐个说清。

### 1.1 大语言模型到底在做什么

抛开"智能"这类词，一个 LLM 在做的事情非常朴素：**给定一段文本，预测下一个 token 是什么**，然后把自己刚生成的 token 接到文本末尾，再预测下一个，如此反复。

```
输入: "今天天气"     → 模型给出概率分布 → 采样得到 "真"
输入: "今天天气真"   → 采样得到 "好"
输入: "今天天气真好" → 采样得到 "<结束>"
```

这叫**自回归生成**。有两个直接推论，决定了 Agent 的全部工程形态：

- **模型是无状态的**：它不记得上次跟你说了什么。每次调用，你都得把"到目前为止的全部对话"重新发一遍。这就是 `messages` 数组存在的根本原因。
- **模型只能输出文本**：它本身不能读文件、不能发请求、不能改数据库。要让它的输出"作用到世界"，必须有人替它执行——这就是工具。

### 1.2 Token 与上下文窗口

**token** 是模型处理文本的基本单位，不是字符也不是单词。英文里大约 4 个字符 ≈ 1 token，中文一个汉字常常占 1–2 token。

**上下文窗口**是模型一次能"看到"的 token 上限（比如 128K）。输入 + 输出加起来不能超过它。超了会怎样？请求直接报错，或者被截断。

于是有一条贯穿全课的约束：

> **上下文是有限、昂贵、且每轮都要重新付费的资源。**

Lesson 04 的压缩、Lesson 09 的成本统计，都是这条约束的直接产物。

### 1.3 消息与四种角色

模型看到的不是"一段话"，而是一个**带标签的消息数组**。OpenAI 兼容协议定义了四种角色：

| 角色 | 谁产生的 | 作用 |
|------|---------|------|
| `system` | 开发者 | 设定行为准则、语气、可用能力（优先级最高） |
| `user` | 用户 | 任务、提问、以及**工具执行后的结果以外的**人类输入 |
| `assistant` | 模型 | 文本回答，或工具调用请求 |
| `tool` | 我们的代码 | 工具执行结果，必须带 `tool_call_id` 指明回应哪次调用 |

一个典型的 Agent 上下文长这样：

```json
[
  { "role": "user",      "content": "读一下 a.txt" },
  { "role": "assistant", "content": null, "tool_calls": [{"id":"c1", ...}] },
  { "role": "tool",      "tool_call_id": "c1", "content": "文件内容..." },
  { "role": "assistant", "content": "a.txt 里写的是..." }
]
```

注意第 2、3 条都是**我们和模型之间的内部通信**，用户看不到。它们是 Agent 的"工作记忆"。

### 1.4 Function Calling（工具调用）协议

模型怎么"请求"执行工具？不是靠自然语言说"请帮我读文件"，而是靠 API 的一个专门字段。

我们请求模型时，附上工具清单：

```json
{
  "tools": [{
    "type": "function",
    "function": {
      "name": "read",
      "description": "读取一个文本文件的内容",
      "parameters": { "type": "object", "properties": { "path": {"type":"string"} }, "required": ["path"] }
    }
  }]
}
```

模型如果决定调用，返回的不是文本，而是结构化请求：

```json
{
  "role": "assistant",
  "content": null,
  "tool_calls": [{
    "id": "call_abc123",
    "type": "function",
    "function": { "name": "read", "arguments": "{\"path\":\"a.txt\"}" }
  }]
}
```

**三个必须记住的细节**（都是真实踩坑点）：

1. `arguments` 是 **JSON 字符串**，不是对象。要 `JSON.parse` 才能用。
2. `id` 是这次调用的唯一标识。回填结果时必须原样带回，否则模型不知道结果对应哪个请求。
3. `content` 常常是 `null`。别假设 assistant 消息一定有文本。

模型"会不会调工具"是它自己决定的（由 `tool_choice: "auto"` 控制）。所以循环必须处理两种情况：有工具调用就执行，没有就说明任务结束。

### 1.5 一次 HTTP 请求就够了

所谓"模型决策"，在网络层面就是一次 `POST`：

```
POST {baseURL}/chat/completions
Authorization: Bearer <API_KEY>
Content-Type: application/json

{ "model": "...", "messages": [...], "tools": [...], "tool_choice": "auto" }
```

响应里取 `choices[0].message`。为什么用 OpenAI 兼容格式？因为它几乎是事实标准——OpenAI、DeepSeek、Qwen、Kimi、以及大量本地推理服务都兼容。换模型通常只改 `baseURL` 和 `model` 两个值。

---

## 2. 原理：为什么是"循环"

### 2.1 决策—执行—反馈闭环

把 Agent 抽象成控制论里的闭环：

```mermaid
flowchart TD
    S[上下文 messages<br/>系统当前状态] --> M[模型决策]
    M -->|文本回答| END[终止]
    M -->|工具调用请求| E[执行器作用于环境]
    E --> R[得到结果]
    R -->|追加为 tool 消息| S
    S -.超过 maxTurns.-> END2[兜底终止]
```

- **模型**是决策器：它只知道上下文里的信息，不知道文件系统此刻的真实状态。
- **工具**是效应器：它把决策变成真实副作用（读、写、列目录）。
- **回填**是反馈通道：把环境的最新状态送回决策器。

没有反馈通道，模型永远不知道 `read` 读到了什么，也就无法回答"文件里写了什么"。**"把结果喂回模型"这一步，是 Agent 与普通聊天机器人的分界线。**

### 2.2 上下文即状态

Agent 没有数据库、没有内部变量表。它的全部状态就是 `messages` 数组：

- 想知道之前发生了什么 → 看 messages
- 想让模型知道新信息 → 往 messages 追加
- 想恢复一次崩溃的会话 → 重建 messages（Lesson 03）
- 想从某个历史点分叉 → 重建一条不同的 messages 路径（Lesson 07）

这个设计简单到近乎粗暴，但极其强大：**状态是可序列化的、可检查的、可重放的**。整门课后面所有的复杂度，本质上都是在给这个数组加"外挂"。

### 2.3 三个终止条件

循环不能无条件跑下去。有三种退出方式：

| 条件 | 触发时机 | 语义 |
|------|---------|------|
| 模型不再请求工具 | 每轮检查 `tool_calls` | 正常完成 |
| 达到 `maxTurns` | 循环计数 | 兜底，防止失控 |
| 抛出异常 | 模型 HTTP 失败等 | 致命错误，向上抛 |

注意：工具执行失败**不是**终止条件。它回填成一条错误消息，让模型决定下一步。这是整门课反复出现的"错误即数据"原则。

---

## 3. 工程实现（主体）

### 3.1 模块清单与职责

这一节讲的是**分层**，不是某一种语言的目录结构。下表“参考文件”一列取自 TypeScript 参考实现；换成 Go、Python、Java 时文件名和惯用法会变，但模块职责与依赖方向不变（仓库 `langs/` 下目前有 TypeScript 和 Go 的对照版本）。

| 模块   | 参考文件                     | 行数级别 | 职责                                              |
| ---- | ------------------------ | ---- | ----------------------------------------------- |
| 共享类型 | `src/core/types.ts`      | ~60  | 定义 `Message` / `ToolCall` / `ToolDef` / `Usage` |
| 模型接入 | `src/model/openai.ts`    | ~140 | 手写 HTTP 请求，协议编解码，边界处理                           |
| 工具   | `src/tools/builtin.ts`   | ~100 | list / read / write 三个真实工具 + 路径安全               |
| 循环   | `src/core/agent.ts`      | ~95  | while 循环本体 + 默认执行器                              |
| 示例   | `examples/lesson-01.ts`  | ~65  | 离线 demo，打印完整消息序列                                |
| 测试   | `test/lesson-01.test.ts` | ~135 | 8 个测试                                           |

分层意图：依赖方向始终向内——循环依赖模型与工具，模型和工具不反向依赖循环。`core` 放与任何具体实现无关的东西，`model` 放模型接入，`tools` 放副作用。后面加模块时都往对应层里放，**循环本身不动**。

### 3.2 类型系统：先把形状钉死

`src/core/types.ts` 里最值得细看的是 `Message`：

```ts
export interface Message {
  role: Role;
  content: string | null;
  tool_calls?: ToolCall[];   // 仅 assistant 且模型要调工具时
  tool_call_id?: string;     // 仅 tool
  name?: string;
}
```

为什么用可选字段而不是联合类型？因为协议本身就是这样定义的，且我们要把 messages 直接序列化成 JSON 发给模型。**内部形状与 wire 形状尽量一致，能省掉一层容易写错的转换**。

`Generation` 把"消息 + 用量 + 结束原因"打包，是为了让循环能顺手累计 token（Lesson 09 会正式用它）：

```ts
export interface Generation {
  message: Message;
  usage?: Usage;
  finishReason?: string;
}
```

### 3.3 手写模型请求：逐段看

`src/model/openai.ts` 的 `generate()` 是唯一"智能入口"，其余都是工程。

**① 配置与环境**

```ts
const {
  baseURL = process.env.OPENAI_BASE_URL ?? 'https://api.openai.com/v1',
  apiKey  = process.env.OPENAI_API_KEY ?? '',
  model   = process.env.OPENAI_MODEL ?? 'gpt-4o-mini',
  fetchImpl = globalThis.fetch,
  timeoutMs = 60_000,
} = config;

// 没有 key 又没注入假 fetch 时直接报错，避免带着空 key 发请求
if (!apiKey && !config.fetchImpl) {
  throw new Error('缺少 OPENAI_API_KEY。Lesson 01 需要真实 API；没有 key 时请用离线 demo。');
}
```

`fetchImpl` 是**整节课唯一的缝**：测试注入假 fetch 就能离线跑（离线 demo 会同时传 `fetchImpl` 和占位的 `apiKey`）。它不是正式的抽象层——那要等 Lesson 02 有第二种模型实现时才长出来。

**② 编码请求体**

```ts
body: JSON.stringify({
  model,
  messages: messages.map(toWireMessage),
  tools: tools.map(toWireTool),
  tool_choice: 'auto',
})
```

`toWireMessage` 处理一个容易忽略的细节：assistant 消息里的 `tool_calls` 必须重新嵌套成 `{ type:'function', function:{ name, arguments } }` 的 wire 形状，而 `tool` 消息要带 `tool_call_id`。**历史消息也要转换**，因为下一轮模型要看到完整的工具调用记录。

**③ 解码响应**

```ts
const raw = choice.message;
return {
  message: {
    role: 'assistant',
    content: raw.content ?? null,
    ...(raw.tool_calls?.length ? { tool_calls: raw.tool_calls.map(normalizeToolCall) } : {}),
  },
  usage: normalizeUsage(data.usage),
  finishReason: choice.finish_reason,
};
```

`normalizeToolCall` 把 `raw.function.name/arguments` 提到顶层，让循环内部用起来更顺手。这层"协议形状 → 内部形状"的适配，是每个 Agent 框架都有的东西。

**④ 边界处理**：非 2xx 抛带状态码和响应片段（前 300 字符）的错误、缺 `choices[0].message` 抛明确错误、`AbortController` 做超时、`finally` 里清 timer。这些都是 SDK 会替你做、但你该亲眼看过的事。

### 3.4 工具：真实副作用 + 路径安全

`createBuiltinTools(root)` 返回三个工具，全部绑定到一个根目录：

```ts
export function resolveWithin(root: string, input: string): string {
  const rootAbs = path.resolve(root);
  const target = path.resolve(rootAbs, input);
  if (target !== rootAbs && !target.startsWith(rootAbs + path.sep)) {
    throw new Error(`路径越界：${input} 不在 ${rootAbs} 之内`);
  }
  return target;
}
```

注意 `startsWith(rootAbs + path.sep)` 里的 `path.sep`——如果只写 `startsWith(rootAbs)`，`/tmp/foo` 会误放行 `/tmp/foobar`。这是路径校验的经典坑。

三个工具的共同约定：

- **返回字符串**，不是对象。因为 tool 消息的 `content` 就是字符串。
- **失败也返回字符串**（`读取失败: ...`），不抛异常。开发时我们就踩过一次：`read` 把 `resolveWithin` 放在 `try` 外面，越界时直接抛，破坏了"错误即数据"的一致性，后来改成放进 try。
- `read` 做了 20K 字符截断——一个巨大文件足以撑爆上下文，这是 Lesson 04 系统化解决前的临时防线。

### 3.5 主循环：逐行读

```ts
const usage = { promptTokens: 0, completionTokens: 0 };
let turns = 0;

for (let turn = 0; turn < maxTurns; turn++) {
  turns = turn + 1;

  // ① 决策
  const generation = await generate(messages, tools, modelConfig);
  if (generation.usage) {
    usage.promptTokens += generation.usage.promptTokens;
    usage.completionTokens += generation.usage.completionTokens;
  }
  messages.push(generation.message);          // 先把模型输出记进历史

  // ② 终止
  if (!generation.message.tool_calls?.length) {
    return { messages, turns, usage, stopReason: 'no_tool_calls' };
  }

  // ③ 执行 + ④ 回填
  for (const call of generation.message.tool_calls) {
    const result = await executeTool(call, tools);
    messages.push({
      role: 'tool',
      tool_call_id: call.id,                  // 严格对齐
      name: call.name,
      content: result,
    });
  }
}

// 兜底退出：防止模型陷入无限工具调用
return { messages, turns, usage, stopReason: 'max_turns' };
```

五个细节：

1. **先 push assistant 消息，再判断终止**。否则模型发的工具调用请求不会进入历史，下一轮它就"忘了自己要干嘛"。
2. **`tool_call_id` 必须等于 `call.id`**。模型一次可能发多个调用，这是唯一的配对依据。
3. **工具顺序执行**。多工具并发会在 Lesson 08 引入，届时要处理"完成顺序 ≠ 回填顺序"的问题。
4. **返回完整 messages**，不只是最终文本。调用方可能要持久化、要展示、要调试。
5. **顺手累计 token 用量**。每轮把 `generation.usage` 加进总数，循环结束时随结果一起返回——这是 Lesson 09 成本统计的种子。

`defaultExecuteTool` 承担全部错误兜底：未知工具 → 提示可用工具列表；非法 JSON → 提示解析失败；`arguments` 是数组或字符串 → 提示必须是对象；执行抛异常 → 包成 `工具执行失败: ...`。**每一条都变成可回填的字符串。**

### 3.6 运行示例与输出解读

```bash
npx tsx examples/lesson-01.ts      # 无 key，离线脚本模型
```

输出的消息序列（这就是上下文的全部状态）：

```
 0. [user     ] 这个目录里有什么？读一下 notes.txt 并总结。
 1. [assistant] 请求工具 → list({"path":"."})
 2. [tool     ] [file] README.md ⏎ [file] notes.txt
 3. [assistant] 请求工具 → read({"path":"notes.txt"})
 4. [tool     ] Agent 的核心是一个循环：模型决策、执行工具、结果回填。 ⏎ ...
 5. [assistant] 「<root>/fixtures」里有 README.md 和 notes.txt。notes.txt 讲的是 Agent 循环、上下文压缩、事件系统、策略层和树形会话。
```

读法：奇数步都是模型决策，偶数步是环境反馈。第 2 步的 `list` 结果让模型知道有 `notes.txt`，于是第 3 步才能发出 `read`。**没有第 2、4 步的回填，模型永远走不到第 5 步。**

结尾的元信息（`轮次: 3 | 停止原因: no_tool_calls`，下一行 `token: 输入 360 / 输出 90`）是后面可观测性课程的种子。

### 3.7 常见坑清单

| 坑 | 症状 | 原因 |
|----|------|------|
| `call.arguments.path` 是 `undefined` | 工具收到 undefined | arguments 是 JSON 字符串，忘了 parse |
| 模型反复调用同一工具 | 循环停不下来 | 忘了 push tool 消息，或 `tool_call_id` 没对齐 |
| 模型"忘了自己要读文件" | 第二轮直接给文本 | 忘了 push assistant 的工具调用消息 |
| 路径越界没拦住 | 读到沙箱外文件 | `startsWith(root)` 少了 `path.sep` |
| 一个文件撑爆上下文 | 请求报 context length | 工具返回没截断 |

---

## 4. 难点与解决

**难点 1：多个工具调用的配对。** 模型一次可能返回 3 个 `tool_calls`，结果回填必须一一对应。解法是 `id` 贯穿始终，且回填顺序与请求顺序一致（Lesson 08 并发时仍要保序）。

**难点 2：错误不能终止循环。** 解法是把所有失败路径收敛成字符串，作为 tool 消息回填。模型看到"未知工具，可用工具: list, read, write"后会自己改用正确工具。测试 `错误即数据` 覆盖了三类输入错误。

**难点 3：模型无状态。** 每轮都要把全部历史重发。这既是正确性要求，也是成本来源——Lesson 03/04 会分别解决"丢历史"和"历史太长"。

**难点 4：无限循环。** `maxTurns` 兜底。生产里还要叠加 token 预算、超时、取消（Lesson 08）。

---

## 5. 工程 Trade-off

| 决策 | 选择 | 代价 | 为什么值得 |
|------|------|------|-----------|
| 手写 fetch vs SDK | 手写 | 多 ~80 行、自己处理边界 | 看清协议本质，换模型/SDK 不慌 |
| 内部形状贴近 wire | 可选字段扁平结构 | 类型不够严格 | 少一层转换，减少写错的机会 |
| 顺序执行工具 | for 循环 | 多工具时慢 | 本节只要骨架正确，并发留给 L08 |
| 错误回填 vs 抛异常 | 回填 | 错误文本进上下文 | 循环存活，模型有机会自我修正 |
| 返回完整 messages | 不只是文本 | 调用方要自己取 `.at(-1)` | 为持久化/调试留全量状态 |
| 工具绑死 root | 路径沙箱 | 灵活度下降 | 安全底线，不能等到 L06 才补 |

---

## 6. 动手实验

> 建议真的动手改，跑 `npm test` 看变化。参考思路写在每题后面。

**实验 1（基础）**：把 `maxTurns` 改成 1，观察输出和 `stopReason`。你会看到循环在工具执行完就被兜底截断，模型没机会给最终回答。
→ *参考*：`stopReason` 会变成 `max_turns`，messages 里最后一条是 tool 消息而不是 assistant。

**实验 2（原理）**：在 `runAgent` 里注释掉 `messages.push(generation.message)`，再跑离线 demo。预测会发生什么？
→ *参考*：模型第二轮看不到自己发过的工具调用，但会看到一条孤立的 tool 消息；协议上不合法，真实 API 会报错。这说明"先 push 再判断"不是可有可无。

**实验 3（工程）**：给 `createBuiltinTools` 加一个 `grep` 工具：接收 `pattern` 和 `path`，返回包含该模式的行。写完后在 `test/` 加一个测试。
→ *参考*：`resolveWithin` → `readFile` → `split('\n').filter(l => l.includes(pattern))`。注意失败也要返回字符串。

**实验 4（思考）**：如果模型返回一个不存在的工具名，此时应该终止循环吗？为什么"让模型自己修正"比"直接报错退出"更好？
→ *参考*：不终止。工具名可能是拼写错误或幻觉，给一次自我修正机会成本极低（一轮 token），而直接退出会浪费之前所有轮次的开销。

---

## 7. 对照现实

真实框架（Pi、Claude Code、各类 Harness）的循环骨架和这里几乎一模一样，差别在四周长出的"肉"：

| 本课 | 真实框架 |
|------|---------|
| 手写 `fetch` | 统一 provider 抽象，支持多家模型（L02） |
| 三个工具 + 简单路径检查 | 完整权限系统、沙箱、审计（L06） |
| `messages` 内存数组 | JSONL 落盘、压缩、树形分叉（L03/04/07） |
| 打印到终端 | 事件总线驱动 UI、日志、遥测（L05/09） |

**但那个十几行的循环，一行都没变。** 这就是骨架的意义：认出它，你就不会被任何框架的 API 规模吓住。

---

## 8. 验收

```bash
npm test                          # 8 个测试：完整循环 / 终止 / 兜底 / 错误即数据 / usage / wire 编码 / 真实工具 / HTTP 错误
npm run typecheck                 # tsc --noEmit，零错误
npx tsx examples/lesson-01.ts     # 离线跑通 list → read → 回答
OPENAI_API_KEY=sk-... npx tsx examples/lesson-01.ts   # 可选：真实模型
```

**通过标准**：能看懂输出的 6 条消息序列为什么是这个顺序，并解释"如果去掉第 2 条会怎样"。

---

## 9. 小结与下一节

- Agent 的本质 = **决策 → 执行 → 回填** 的闭环；模型只输出文本，工具才改变世界。
- 上下文 `messages` 就是全部状态；`tool_call_id` 是多工具配对的生命线。
- 失败要变成数据回填，不能变成异常终止循环。
- 循环外的东西（持久化、压缩、事件、策略）都是补丁，不是内核。

**下一节预告**：现在想离线反复跑、想换模型、想让工具参数被严格校验——一个 `fetchImpl` 参数已经装不下这些需求了。`ModelClient` 接口会被真实约束逼出来，MockModel 会成为一等公民。
