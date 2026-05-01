# `src/query.ts` 中 `queryLoop(...)` 的运作解析

## 1. 先给结论

`queryLoop` 不是“调一次模型然后返回”的普通函数，而是整个主对话回合的**异步生成器状态机**。

它同时承担这几件事：

1. 准备本轮真正发给模型的上下文。
2. 在流式返回过程中持续 `yield` UI/SDK 事件和消息。
3. 发现 `tool_use` 后执行工具，并把 `tool_result`、附件、记忆、队列命令再拼回上下文。
4. 根据不同异常和边界条件决定“结束”还是“继续下一轮”。

所以一个用户输入，`queryLoop` 可能会在内部跑很多轮：

- 第 1 轮：模型先输出分析 + `tool_use`
- 工具执行完成
- 第 2 轮：把 `tool_result` 再喂回模型
- 如果又有 `tool_use`，继续第 3 轮
- 直到模型不再要求 follow-up，或者被异常/限制中断

主入口位置：

- `query()` 包装器：`src/query.ts:219-239`
- `queryLoop()` 主体：`src/query.ts:241-1729`

---

## 2. 函数签名说明

源码：

```ts
async function* queryLoop(
  params: QueryParams,
  consumedCommandUuids: string[],
)
```

位置：`src/query.ts:241-250`

这说明它有两个关键特征：

### 2.1 `async function*`

它是**异步生成器**，所以既能：

- `await` 异步操作，比如调用模型、执行工具、做 compact；
- `yield` 流式事件，比如 assistant message、tool_result、attachment、tombstone。

### 2.2 它有“流式产出”和“最终返回值”两层语义

它在执行过程中会不断产出：

- `StreamEvent`
- `RequestStartEvent`
- `Message`
- `TombstoneMessage`
- `ToolUseSummaryMessage`

最终还会 `return Terminal`。从 `queryLoop` 里的 `return { reason: ... }` 可以看出，结束原因包括：

- `completed`
- `blocking_limit`
- `prompt_too_long`
- `image_error`
- `model_error`
- `aborted_streaming`
- `aborted_tools`
- `stop_hook_prevented`
- `hook_stopped`
- `max_turns`

外层 `query()` 在 `yield* queryLoop(...)` 正常结束后，会把本次消费掉的队列命令标记为 `completed`，位置在 `src/query.ts:229-237`。

---

## 3. 这个函数维护了哪些核心状态

### 3.1 不会变化的输入

一进函数就把 `params` 里相对稳定的字段解构出来：

位置：`src/query.ts:252-263`

- `systemPrompt`
- `userContext`
- `systemContext`
- `canUseTool`
- `fallbackModel`
- `querySource`
- `maxTurns`
- `skipCacheWrite`

依赖对象来自：

- `productionDeps()`：`src/query/deps.ts:33-40`
- `QueryDeps` 定义：`src/query/deps.ts:21-31`

它把少数 I/O 能力抽成可替换依赖：

- `callModel`
- `microcompact`
- `autocompact`
- `uuid`

这样测试里可以注入 fake。

### 3.2 每轮之间持续携带的 `state`

定义位置：

- `State` 类型：`src/query.ts:190-216`
- 初始化：`src/query.ts:268-279`

它是整个循环的“跨轮状态”：

| 字段 | 作用 |
| --- | --- |
| `messages` | 下一轮的完整历史输入基线 |
| `toolUseContext` | 工具执行上下文，可被工具更新 |
| `autoCompactTracking` | 自动 compact 的连续状态 |
| `maxOutputTokensRecoveryCount` | `max_output_tokens` 恢复次数 |
| `hasAttemptedReactiveCompact` | 是否已经做过 reactive compact |
| `maxOutputTokensOverride` | 是否临时把输出 token 上限抬高 |
| `pendingToolUseSummary` | 上一轮异步生成、下一轮再 `yield` 的工具摘要 |
| `stopHookActive` | 是否处于 stop hook 触发后的重试路径 |
| `turnCount` | 当前已进入第几轮 API 往返 |
| `transition` | 上一次 `continue` 的原因 |

### 3.3 另外三个很容易混淆的消息集合

在每次 `while (true)` 迭代中，有 4 组消息要区分：

| 变量 | 含义 |
| --- | --- |
| `state.messages` | 跨轮保存的完整历史 |
| `messagesForQuery` | 当前这一轮真正要送去模型的消息切片 |
| `assistantMessages` | 当前这次模型流式返回产生的 assistant 消息 |
| `toolResults` | 当前这轮工具执行/附件注入后得到的 user/attachment 消息 |

最关键的理解是：

- `messagesForQuery` 是当前轮的“输入快照”；
- `assistantMessages` 和 `toolResults` 是当前轮新产生的增量；
- 轮结束后，它们会合并回 `state.messages`，形成下一轮输入。

---

## 4. 外围配置和一次性准备

### 4.1 配置快照

`buildQueryConfig()` 在 query 入口只取一次快照，位置：

- 调用点：`src/query.ts:293-295`
- 定义：`src/query/config.ts:29-46`

它抓取几个运行期开关：

- `streamingToolExecution`
- `emitToolUseSummaries`
- `isAnt`
- `fastModeEnabled`

注意这里故意**不**把 `feature()` 宏做成配置对象，因为那会影响 tree-shaking。

### 4.2 记忆预取

`startRelevantMemoryPrefetch(...)` 只在整个用户回合入口触发一次：

- 调用点：`src/query.ts:301-304`
- 定义：`src/utils/attachments.ts:2361-2408`

它的设计是：

- 从最近真实用户消息里提取文本；
- 异步搜索相关记忆；
- 在本轮或后续轮次合适的时候再消费结果；
- 用 `using` 绑定生命周期，保证退出时释放。

这是一个“提前并发做、稍后按需注入”的优化。

---

## 5. 主流程图

```mermaid
flowchart TD
    A[进入 queryLoop] --> B[初始化 state / config / memory prefetch]
    B --> C[while true 开始一轮]
    C --> D[从 state 解构本轮状态]
    D --> E[构造 messagesForQuery]
    E --> F[tool result budget]
    F --> G[snip compact]
    G --> H[microcompact]
    H --> I[context collapse]
    I --> J[autocompact]
    J --> K[更新 toolUseContext.messages]
    K --> L[准备 assistantMessages / toolResults / toolUseBlocks]
    L --> M[选择模型并进入流式 callModel]
    M --> N{流中是否出现 tool_use}
    N -->|是| O[收集 toolUseBlocks]
    O --> P[流式或批量执行工具]
    P --> Q[注入 attachments / memory / skill discovery / queued commands]
    Q --> R{达到 maxTurns?}
    R -->|否| S[合并 messages + assistantMessages + toolResults]
    S --> T[state = next; continue 下一轮]
    R -->|是| U[返回 max_turns]
    N -->|否| V[处理恢复逻辑: 413 / media / max_output_tokens]
    V --> W[执行 stop hooks]
    W --> X{需要继续吗?}
    X -->|stop hook blocking| T
    X -->|token budget continue| T
    X -->|不用继续| Y[return completed 或其他终止原因]
```

这个图里真正的核心点只有一句：

> `queryLoop` 的每一轮，要么“结束”，要么构造一个新的 `state` 然后 `continue`。

---

## 6. 一轮迭代的详细拆解

## 6.1 轮开始：拿到上轮状态，建立 query tracking

位置：`src/query.ts:307-363`

每轮开始做几件事：

1. 从 `state` 解构本轮使用的数据。
2. 启动一次本轮级别的 skill discovery prefetch。
3. `yield { type: 'stream_request_start' }`，通知外部“准备发起请求”。
4. 生成或递增 `queryTracking`：
   - 第一次进来时创建 `chainId`
   - 后续轮次只增加 `depth`

这意味着同一个用户输入里的多轮模型往返，会被当成一个 query chain 来追踪。

---

## 6.2 先把当前轮“真实要发给模型的上下文”整理出来

位置：`src/query.ts:365-549`

### 6.2.0 `messagesForQuery` 的拆建总图

这里的“构建”其实更接近“从 `state.messages` 派生一个当前轮可发送版本”。

```mermaid
flowchart LR
    A[state.messages] --> B[getMessagesAfterCompactBoundary]
    B --> C[applyToolResultBudget]
    C --> D[snipCompactIfNeeded]
    D --> E[microcompactMessages]
    E --> F[contextCollapse.applyCollapsesIfNeeded]
    F --> G[autoCompactIfNeeded]
    G --> H{是否 compact 成功}
    H -->|否| I[保留当前 messagesForQuery]
    H -->|是| J[buildPostCompactMessages]
    J --> K[用 postCompactMessages 替换]
    I --> L[得到本轮 messagesForQuery]
    K --> L
```

可以把它写成一段接近真实代码的数据流：

```ts
messagesForQuery =
  state.messages
  -> getMessagesAfterCompactBoundary()
  -> applyToolResultBudget()
  -> snipCompactIfNeeded()? 
  -> microcompactMessages()
  -> contextCollapse.applyCollapsesIfNeeded()?
  -> autoCompactIfNeeded()

if (compactionResult) {
  messagesForQuery = buildPostCompactMessages(compactionResult)
}
```

### 6.2.1 每一步到底做什么，是否调用大模型

| 步骤 | 调用位置 | 主要作用 | 是否调用大模型 |
| --- | --- | --- | --- |
| compact 边界切片 | `src/query.ts:365` | 只取最近一次 compact boundary 后的消息 | 否 |
| `applyToolResultBudget` | `src/query.ts:379-394` | 把超大 tool result 持久化成磁盘文件引用，减少上下文体积 | 否 |
| `snipCompactIfNeeded` | `src/query.ts:401-409` | 对旧历史做更激进的局部裁剪 | 当前仓库快照缺少实现，按调用面看没有直接模型参数，无法 100% 确认 |
| `microcompactMessages` | `src/query.ts:413-426` | 清理旧 tool result，优先走 time-based / cached microcompact | 否 |
| `contextCollapse.applyCollapsesIfNeeded` | `src/query.ts:440-446` | 把历史投影成 collapse 后视图 | 当前仓库快照缺少实现，只能按调用面解释 |
| `autoCompactIfNeeded` | `src/query.ts:453-467` | 超阈值时进入真正 compact | 有可能，取决于走到哪条子路径 |
| `buildPostCompactMessages` | `src/query.ts:528-535` | 把 compact 结果重建成新的消息序列 | 否 |

### 6.2.2 最关键的判断：哪些步骤只是“本地改数组”，哪些步骤真的会走模型

#### 只做本地处理，不调用大模型

- `getMessagesAfterCompactBoundary(...)`
- `applyToolResultBudget(...)`
- `microcompactMessages(...)`
- `buildPostCompactMessages(...)`

#### 可能调用大模型

- `autoCompactIfNeeded(...)`

#### 当前仓库快照缺少实现，无法完全确认

- `snipCompactIfNeeded(...)`
- `contextCollapse.applyCollapsesIfNeeded(...)`

这两个模块在 `query.ts` 里是通过 `require('./services/compact/snipCompact.js')` 和 `require('./services/contextCollapse/index.js')` 动态加载的，但当前工作区里看不到对应源码文件，所以只能根据调用面和注释推断，不能像其他步骤一样 100% 展开内部逻辑。

### 第一步：从最后一次 compact 边界之后取消息

```ts
let messagesForQuery = [...getMessagesAfterCompactBoundary(messages)]
```

位置：

- 调用点：`src/query.ts:365`
- 定义：`src/utils/messages.ts:4643-4655`

`getMessagesAfterCompactBoundary()` 会：

- 只保留最近一次 compact boundary 之后的消息；
- 在启用 `HISTORY_SNIP` 时默认过滤已 snip 的历史。

所以 `state.messages` 可能很长，但真正送模型的 `messagesForQuery` 是一个更干净的“当前可见上下文”。

这一步是纯本地切片，不调用模型。定义在 `src/utils/messages.ts:4643-4655`，本质是：

- 先找最后一个 compact boundary；
- 再对消息数组做 `slice`；
- 如果 `HISTORY_SNIP` 开着，再套一层 snip projection。

### 第二步：给 tool result 做预算裁剪

位置：`src/query.ts:369-394`

这里会调用 `applyToolResultBudget(...)`，防止某些工具结果过大，直接把上下文撑爆。

这一步也不调用模型。它的核心实现是：

- 入口：`src/utils/toolResultStorage.ts:924-936`
- 真正执行预算裁剪：`src/utils/toolResultStorage.ts:769-936`
- 大结果落盘：`src/utils/toolResultStorage.ts:137-184`

它做的不是“摘要”，而是：

1. 先扫描每个 API 级 user message 里的 `tool_result` 候选块。
2. 算这一条 message 中所有 tool result 的总大小。
3. 如果超出预算，只挑“新出现的、最大的”结果去替换。
4. 被替换的原始结果写到磁盘文件。
5. 消息里保留一个短 preview 和文件路径引用。

所以这是“持久化 + 引用替换”，不是 LLM 摘要。

### 第三步：snip compact

位置：`src/query.ts:396-410`

如果启用了 `HISTORY_SNIP`，会先做更轻量的历史裁剪，并记录 `snipTokensFreed`，后面给 autocompact 参考。

但当前工作区里缺少 `snipCompact.js` 源码，所以我只能根据调用面判断：

- 这一层在 `queryLoop` 中没有传入 model、system prompt、query 等 LLM 参数；
- 从返回值形态看，它像是本地消息裁剪器：`{ messages, tokensFreed, boundaryMessage }`；
- 因此我倾向于它是本地处理，但这里不能像别的步骤一样给出 100% 确认。

### 第四步：microcompact

位置：`src/query.ts:412-426`

调用依赖：

- 调用点：`src/query.ts:414-418`
- 依赖定义：`src/query/deps.ts:21-40`

这一步比 autocompact 更轻，主要用于“先压一压上下文”，避免过早进入更重的 compact。

在当前仓库里，这一步明确**不调用大模型**。实现入口：

- `src/services/compact/microCompact.ts:253-293`

它有两条主要路径：

1. `maybeTimeBasedMicrocompact(...)`
   位置：`src/services/compact/microCompact.ts:446-520`
   做法是：
   - 看距离上一次 assistant 消息过去了多久；
   - 找出可 compact 的旧 `tool_result`；
   - 直接把旧内容替换成固定文案 `[Old tool result content cleared]`。

2. `cachedMicrocompactPath(...)`
   位置：`src/services/compact/microCompact.ts:305-380`
   做法是：
   - 注册哪些 tool result 可以删；
   - 生成 `cache_edits` 元数据；
   - 返回时**消息内容本地不改**，只是让后续 API 请求层去带 cache edit。

所以 microcompact 的本质是：

- 不是摘要；
- 不起 side query；
- 不额外发模型请求；
- 只是局部清理或缓存编辑准备。

### 第五步：context collapse

位置：`src/query.ts:428-447`

这个步骤的目的不是直接把摘要消息插进当前消息数组，而是先把“塌缩视图”投影出来。如果 collapse 已经足够降到阈值以下，就不一定还需要 autocompact。

但和 snip 一样，当前工作区里看不到 `src/services/contextCollapse/*` 源码，所以只能从 `query.ts` 里的调用和注释解释：

- 它返回的是新的 `messages` 视图；
- `query.ts` 注释强调这是“project the collapsed context view”；
- 没有在调用点传入任何需要做独立 LLM 调用的参数。

因此从调用面看，它更像本地视图投影/提交机制；但因为实现缺失，这里只能标记为“无法完全确认”。

### 第六步：autocompact

位置：`src/query.ts:453-543`

如果 autocompact 成功：

1. 记录 compact 成功埋点。
2. 必要时更新 `taskBudgetRemaining`。
3. 重置 compact 跟踪状态。
4. 调用 `buildPostCompactMessages(...)` 构造 compact 后消息。
5. `yield` 这些 compact 结果消息。
6. 让 `messagesForQuery = postCompactMessages`。

`buildPostCompactMessages(...)` 的定义很直白：

- `src/services/compact/compact.ts:330-337`

它会拼出：

1. `boundaryMarker`
2. `summaryMessages`
3. `messagesToKeep`
4. `attachments`
5. `hookResults`

所以 compact 不是“原地改数组”，而是重建一个新的后 compact 消息序列。

这一步要拆成两层来看：

#### 6.2.6.1 `autoCompactIfNeeded(...)` 入口判断阶段

实现：`src/services/compact/autoCompact.ts:241-351`

入口阶段本身不调用模型，它先做：

1. 环境开关判断。
2. 连续失败熔断判断。
3. `shouldAutoCompact(...)` 阈值判断。

`shouldAutoCompact(...)` 也只是本地 token 估算：

- 位置：`src/services/compact/autoCompact.ts:160-239`
- 基于 `tokenCountWithEstimation(messages)` 和阈值比较。

#### 6.2.6.2 真正 compact 时，是否调用大模型

这里有两条子路径：

1. `trySessionMemoryCompaction(...)`
   位置：`src/services/compact/autoCompact.ts:287-310`
   实现：`src/services/compact/sessionMemoryCompact.ts:514-630`
   这一条**不调用大模型**。它是：
   - 读取现有 session memory 文件；
   - 计算从哪里开始保留消息；
   - 直接构造一个 `CompactionResult`。

2. `compactConversation(...)`
   位置：`src/services/compact/autoCompact.ts:312-333`
   实现：`src/services/compact/compact.ts:387-763`
   这一条**会调用大模型**，因为它要生成 conversation summary。

`compactConversation(...)` 内部真正的模型调用发生在：

- `streamCompactSummary(...)`：`src/services/compact/compact.ts:1136-1345`

它又分两种调用方式：

1. `runForkedAgent(...)` 路径  
   位置：`src/services/compact/compact.ts:1179-1230`  
   本质还是另起一个 agent 做摘要。

2. `queryModelWithStreaming(...)` 路径  
   位置：`src/services/compact/compact.ts:1292-1326`  
   直接流式请求模型总结对话。

所以，严格讲：

- `autocompact` 不总是调用大模型；
- 只有落到 `compactConversation()` 这条路径时，才真的会走 LLM 摘要。

---

## 6.3 设置本轮模型调用环境

位置：`src/query.ts:545-648`

做的事主要有：

1. 把 `toolUseContext.messages` 更新为最新的 `messagesForQuery`。
2. 初始化三个本轮增量集合：
   - `assistantMessages`
   - `toolResults`
   - `toolUseBlocks`
3. 决定是否使用 `StreamingToolExecutor`。
4. 根据权限模式和上下文窗口挑选实际模型：
   - `getRuntimeMainLoopModel(...)`
5. 创建 ant 专用的 `dumpPromptsFetch`。
6. 在某些条件下先检查 blocking limit，必要时直接返回 `prompt too long` 类错误。

这里有一个很关键的设计：

> 真正“本轮是否结束”不是靠 `stop_reason === 'tool_use'`，而是靠流式过程中有没有观察到 `tool_use` block。

对应注释在 `src/query.ts:553-558`。

---

## 6.4 进入模型流式循环

位置：`src/query.ts:650-997`

这一段是整个函数最核心的部分。

### 6.4.1 调用模型

调用点：`src/query.ts:659-708`

底层实际依赖是：

- `deps.callModel`
- 默认实现是 `queryModelWithStreaming`
- 定义映射在 `src/query/deps.ts:33-40`

传给模型的关键输入：

- `messages: prependUserContext(messagesForQuery, userContext)`
- `systemPrompt: fullSystemPrompt`
- `thinkingConfig`
- `tools`
- `signal`
- 一大组 `options`

其中 `taskBudget.remaining` 也是在这里被带入请求参数的，位置 `src/query.ts:699-705`。

### 6.4.2 处理中途 fallback

位置：`src/query.ts:712-740` 和 `src/query.ts:893-950`

有两层 fallback：

1. **streaming fallback**：流式过程中切模型
2. **FallbackTriggeredError**：内部抛错后重试

共同点都是要避免“上一模型已经吐出半截消息/半截工具调用，下一模型再来一套”造成上下文污染。

所以它会：

- 给旧 assistant 消息发 `tombstone`，位置 `src/query.ts:716-718`
- 清空 `assistantMessages/toolResults/toolUseBlocks`
- `streamingToolExecutor.discard()`
- 必要时 strip thinking signatures

其中 tombstone 的意义是：把 UI 和 transcript 里的孤儿消息撤掉，避免后续 API 因 thinking signature 不匹配报错。

### 6.4.3 为什么有些错误消息会被“先藏起来”

位置：`src/query.ts:788-825`

这里会暂时不 `yield` 某些 assistant error message：

- prompt too long
- media size error
- max_output_tokens

原因是：这些错误**可能还能恢复**。如果你先把错误抛给上层 UI，UI 可能就把这次会话判死了，但内部其实还想继续做：

- collapse drain retry
- reactive compact retry
- max output token recovery retry

所以它先把消息塞进 `assistantMessages`，但暂时不向外发。

### 6.4.4 如何发现工具调用

位置：`src/query.ts:826-845`

每条 assistant message 到达时，会：

1. 存进 `assistantMessages`
2. 过滤出 `tool_use` block
3. 追加进 `toolUseBlocks`
4. 把 `needsFollowUp` 置为 `true`

如果开启流式工具执行，还会立刻：

```ts
streamingToolExecutor.addTool(toolBlock, message)
```

位置：`src/query.ts:837-843`

对应实现：

- 类定义：`src/services/tools/StreamingToolExecutor.ts:40-519`
- `addTool(...)`：`src/services/tools/StreamingToolExecutor.ts:76-124`

### 6.4.5 为什么流里还能先吐出部分工具结果

位置：`src/query.ts:847-861`

如果用了 `StreamingToolExecutor`，模型还在 streaming 时，已经完成的工具结果可以先被拉出来：

```ts
for (const result of streamingToolExecutor.getCompletedResults()) { ... }
```

实现位置：

- `getCompletedResults()`：`src/services/tools/StreamingToolExecutor.ts:412-440`

这个设计能减少“模型流完了才统一等工具”的空档时间。

---

## 7. 如果这一轮没有工具调用，会怎么收尾

这条分支从 `if (!needsFollowUp)` 开始：

- 起点：`src/query.ts:1062`
- 终点：`src/query.ts:1357`

也就是说，**模型这轮没有发出新的 `tool_use`**，函数会尝试把这个回合收尾。

## 7.1 先处理三类“可恢复错误”

### 7.1.1 Prompt too long

位置：`src/query.ts:1065-1182`

恢复顺序是：

1. 先尝试 `contextCollapse.recoverFromOverflow(...)`
2. 再尝试 `reactiveCompact.tryReactiveCompact(...)`
3. 还不行，就真正把错误 `yield` 出去并返回

这里还会用 `state.transition?.reason !== 'collapse_drain_retry'` 防止无穷重复 drain。

### 7.1.2 Media size error

位置：`src/query.ts:1074-1175`

这类错误不走 collapse drain，而是直接走 reactive compact 的 strip-retry 路线。

### 7.1.3 `max_output_tokens`

位置：`src/query.ts:1185-1255`

恢复策略分两层：

1. 如果之前还没显式 override，就先把输出上限抬到 `ESCALATED_MAX_TOKENS` 再重试；
2. 如果还不够，就插入一条 meta user message，要求模型“Resume directly”，最多试 `MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3` 次。

这几次重试的状态都不是递归调用，而是：

- 构造一个新的 `state`
- `continue`

所以它本质上还是状态机循环。

## 7.2 再执行 stop hooks

位置：`src/query.ts:1258-1305`

调用点：

- `src/query.ts:1267-1276`

实现：

- `src/query/stopHooks.ts:52-240`

stop hooks 可能带来两个结果：

1. `preventContinuation`，直接终止；
2. 产生 `blockingErrors`，把这些错误消息拼回历史，再 `continue` 一轮。

这一段最重要的点是：

> stop hook 失败不是抛异常，而是把“阻塞消息”写进上下文，让下一轮模型自己修正。

## 7.3 最后检查 token budget

位置：`src/query.ts:1308-1354`

调用：

- `checkTokenBudget(...)`：`src/query.ts:1309-1314`
- 定义：`src/query/tokenBudget.ts:33-77`

如果预算策略判断应该继续，它会：

1. 生成一条 meta user message（nudge）
2. 把它 append 到消息尾部
3. `continue` 再来一轮

如果不需要继续，就 `return { reason: 'completed' }`。

---

## 8. 如果这一轮有工具调用，会怎么继续

这条分支从 `src/query.ts:1360` 开始。

整体思路是：

1. 执行工具
2. 收集工具结果
3. 再补附件/记忆/队列命令
4. 合并成下一轮输入
5. `continue`

## 8.1 执行工具

位置：`src/query.ts:1363-1409`

执行器有两种：

### 路径 A：流式工具执行

```ts
const toolUpdates = streamingToolExecutor.getRemainingResults()
```

位置：`src/query.ts:1380-1381`

它对应的类是 `StreamingToolExecutor`，关键行为：

- 收到 `tool_use` 就能 `addTool(...)` 入队，`src/services/tools/StreamingToolExecutor.ts:76-124`
- 已完成结果可被非阻塞取出，`src/services/tools/StreamingToolExecutor.ts:412-440`
- 收尾阶段等剩余结果，`src/services/tools/StreamingToolExecutor.ts:453-490`

### 路径 B：普通批量工具执行

```ts
runTools(toolUseBlocks, assistantMessages, canUseTool, toolUseContext)
```

位置：`src/query.ts:1382`

定义在：

- `src/services/tools/toolOrchestration.ts:19-82`

它会先按 `isConcurrencySafe` 分批：

- 只读/可并发的工具尽量并发跑
- 非并发安全工具串行跑

分批逻辑在 `src/services/tools/toolOrchestration.ts:91-116`。

## 8.2 工具执行过程中怎么回写上下文

位置：`src/query.ts:1384-1407`

每条工具 update 可能有两类产物：

1. `message`
2. `newContext`

其中 `newContext` 会更新 `updatedToolUseContext`，这意味着工具不仅能产出文本结果，也能改变后续轮次的执行环境。

同时，工具消息会经过：

```ts
normalizeMessagesForAPI([update.message], toolUseContext.options.tools)
```

位置：`src/query.ts:1395-1400`

定义：

- `src/utils/messages.ts:1989-2065`

它的职责之一是把可展示消息变成真正 API 可吃的 `user/assistant` 消息，并处理 tool_result 配对、附件重排等问题。

## 8.3 生成 tool use summary，但不阻塞下一轮

位置：`src/query.ts:1411-1482`

设计上它是一个后台 promise：

- 当前轮只发起 `generateToolUseSummary(...)`
- 结果存在 `nextPendingToolUseSummary`
- 到下一轮开始后，再在 `src/query.ts:1054-1059` 把摘要真正 `yield` 出去

所以它不会卡住当前轮向下一轮推进。

对应消息构造函数：

- `createToolUseSummaryMessage(...)`：`src/utils/messages.ts:5105-5115`

---

## 9. 工具执行完之后，为什么还会继续补附件

位置：`src/query.ts:1535-1643`

这是 `queryLoop` 一个很容易忽略、但非常关键的设计点：

> 工具跑完不代表上下文已经准备好进入下一轮，函数还会继续把“当前轮新增环境信息”补齐。

## 9.1 队列命令转附件

位置：`src/query.ts:1566-1643`

它会从全局命令队列里取出本 agent 当前应该消费的命令：

- `getCommandsByMaxPriority(...)`
- 过滤 slash command
- 主线程和 subagent 按 `agentId` 隔离

随后交给：

- `getAttachmentMessages(...)`
- 定义：`src/utils/attachments.ts:2937-2969`

这些附件会 `yield` 出去，同时也进 `toolResults`，这样下一轮模型能看到。

### 一个细节：`consumedCommandUuids`

这里会把被真正消费掉的命令 UUID 推进 `consumedCommandUuids`：

- `src/query.ts:1635-1642`

然后外层 `query()` 在正常结束后统一标记为 `completed`：

- `src/query.ts:229-237`

这就是 `queryLoop` 第二个参数存在的原因。

## 9.2 消费 memory prefetch

位置：`src/query.ts:1592-1614`

如果入口时启动的 memory prefetch 已经完成，而且之前没消费过：

1. 先 `await pendingMemoryPrefetch.promise`
2. 用 `filterDuplicateMemoryAttachments(...)` 去重
3. 再转成 attachment message

相关定义：

- 预取启动：`src/utils/attachments.ts:2361-2408`
- 去重：`src/utils/attachments.ts:2520-2541`

## 9.3 注入 skill discovery 结果

位置：`src/query.ts:1617-1628`

这也是一个典型的“前面并发做，后面合流注入”的结构。

---

## 10. 最终是怎样进入下一轮的

位置：`src/query.ts:1659-1727`

收尾动作依次是：

1. 如果 MCP 工具集变了，就刷新 `tools`。
2. 计算 `nextTurnCount = turnCount + 1`。
3. 必要时触发任务摘要。
4. 检查 `maxTurns`。
5. 组装新的 `state`：

```ts
const next: State = {
  messages: [...messagesForQuery, ...assistantMessages, ...toolResults],
  toolUseContext: toolUseContextWithQueryTracking,
  autoCompactTracking: tracking,
  turnCount: nextTurnCount,
  maxOutputTokensRecoveryCount: 0,
  hasAttemptedReactiveCompact: false,
  pendingToolUseSummary: nextPendingToolUseSummary,
  maxOutputTokensOverride: undefined,
  stopHookActive,
  transition: { reason: 'next_turn' },
}
state = next
```

也就是说，下一轮模型看到的上下文不是简单的“旧消息 + tool_result”，而是：

1. 当前轮实际发给模型的 `messagesForQuery`
2. 当前轮模型输出的 `assistantMessages`
3. 当前轮工具和附件产生的 `toolResults`

三者拼起来的完整历史。

---

## 11. `continue` 状态转移表

这是理解 `queryLoop` 的关键表。

| 转移原因 | 位置 | 含义 |
| --- | --- | --- |
| `collapse_drain_retry` | `src/query.ts:1099-1115` | 413 后先尝试 drain staged collapse，再重新来一轮 |
| `reactive_compact_retry` | `src/query.ts:1152-1165` | reactive compact 成功后，用 compact 后上下文重试 |
| `max_output_tokens_escalate` | `src/query.ts:1207-1220` | 先把输出上限抬高，再重试同一请求 |
| `max_output_tokens_recovery` | `src/query.ts:1231-1251` | 注入“Resume directly”元消息，让模型续写 |
| `stop_hook_blocking` | `src/query.ts:1283-1305` | stop hook 产出阻塞错误，要求模型下一轮修正 |
| `token_budget_continuation` | `src/query.ts:1321-1340` | 预算策略允许继续，再推一轮 |
| `next_turn` | `src/query.ts:1715-1725` | 正常的工具回灌后进入下一轮 |

你可以把整个函数理解成：

> `state + 事件 -> 决定 return，或者构造 next state 后 continue`

---

## 12. 为什么这个实现要做成“循环状态机”，而不是递归

从代码风格上看，它本来很像递归 agent loop，但实际用了 `while (true) + state = next + continue`。

这样做的好处有三个：

1. **恢复路径统一**  
   不管是 tool follow-up、prompt-too-long、max_output_tokens、stop hook blocking，本质都是“准备一个新状态然后继续”。

2. **跨轮状态集中管理**  
   `state` 把所有恢复计数器、hook 状态、compact 跟踪都放在一个对象里，避免递归参数越来越长。

3. **流式输出更自然**  
   `async function*` 可以在一轮内部随时 `yield`，同时又能跨很多轮保持一个连续流。

---

## 13. 读这段代码时最容易误解的 5 个点

### 13.1 `turnCount` 不是“用户发了几条消息”

它是**当前一次 query 内部已经跑了几轮模型-工具往返**。

### 13.2 `needsFollowUp` 不是“模型还有没有话说”

它只表示：**这一轮 assistant 输出里是否出现了 `tool_use`**。

### 13.3 `assistantMessages` 不是全历史

它只保存**当前 API 请求**流式返回出来的 assistant 消息。

### 13.4 有些错误不是立刻对外可见

`prompt_too_long`、media size error、`max_output_tokens` 都可能先被 withheld，等恢复策略失败才真正 `yield`。

### 13.5 结束“没有工具调用”的一轮，不一定真的结束整个 query

因为 stop hook 和 token budget 还能继续把它推进下一轮。

---

## 14. 建议的阅读顺序

如果你要继续深挖这段代码，我建议按这个顺序看：

1. `src/query.ts:241-1729`  
   先把 `queryLoop` 主体读通。

2. `src/query/config.ts:15-46`  
   看清楚哪些是 query 入口时固定下来的 gate。

3. `src/query/deps.ts:21-40`  
   知道哪些 I/O 被抽象成依赖。

4. `src/services/tools/StreamingToolExecutor.ts:40-519`  
   理解为什么流式工具执行能边流边跑。

5. `src/services/tools/toolOrchestration.ts:19-116`  
   理解非流式工具执行如何按并发安全分批。

6. `src/query/stopHooks.ts:52-240`  
   理解 stop hook 为什么会导致继续一轮。

7. `src/utils/messages.ts:1989-2065` 和 `src/utils/messages.ts:4643-4655`  
   理解消息是怎么变成 API 输入的。

---

## 15. 一句话总结

`queryLoop` 本质上是一个**带流式输出能力的 agent 主循环状态机**：

- 每轮先压缩/整理上下文，
- 再流式请求模型，
- 如果模型要求工具，就执行工具并把结果补回上下文，
- 如果遇到可恢复错误，就改写状态后重试，
- 如果没有后续动作了，再跑 stop hooks / budget 判定，
- 最后决定结束还是继续下一轮。

如果只用一句最贴近源码结构的话来描述它，就是：

> “不断把 `state` 变成下一个 `state`，并在这个过程中持续向外 `yield` 消息。”
