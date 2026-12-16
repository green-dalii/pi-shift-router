# 故障排查

> 适用版本 pi-shift-router v1.10.0 · 最近校对 2026-12 · [English](TROUBLESHOOTING.md)

## Judge 解析失败

- **推理模型 token 不够** —— DeepSeek Reasoner 等把推理放在 `reasoning_content`、JSON 放在 `content`。默认 `max_tokens: 4000`；极长 prompt 可能不足。`/router verbose` 看原始响应。
- **Provider 不支持 JSON mode** —— 部分自定义 OpenAI 兼容端点忽略 `response_format`。

## `⚠ judge unavailable` 的两个原因

该警告末尾只有两种原因，含义不同：

- **`⚠ judge unavailable (no judge endpoint configured)`** —— 没有任何 judge 端点被解析出来（默认 `fast-chain` 模式下就是 Fast 链）。此时没有发起请求。检查 `/router config` → `🧭 Judge` 和 provider 的鉴权。
- **`⚠ judge unavailable (every judge endpoint failed)`** —— 端点解析出来了，但每次尝试都失败：HTTP 错误（包括 401/403）、网络/超时，或 200 但无法解析。路由器保持原档位，不猜。

完整提示还会带上 `— routing is off this turn: no model switch, no orchestration.`。`/router verbose` 会说明是哪个端点、为什么失败。key 被拒请看下一节。

## 401 / 403：API key 无效或缺失

打开 `/router verbose` 后，key 被拒会记录为 `[ShiftRouter] Judge API error 401 from <url>: <body>`（403 同形）；整条 judge 链都失败后，用户看到的则是 `⚠ judge unavailable (every judge endpoint failed)`。401/403 是鉴权问题，不是瞬时故障：它**不属于** failover 签名，路由器不会冷却该端点，等下去也没用。检查 pi 的 `auth.json` / 环境变量 / `models.json` 里的 provider key 以及 model id，再重试。它绝不会显示为 "Judge 解析失败" —— 后者是 200 响应但 body 里读不出 JSON。

## "Judge fetch failed for … : TypeError: Cannot read 'slice' of undefined"

v0.8.0 修复（commit `de6073a`+）。根因：`JSON.stringify(undefined)` 返回的是 `undefined`（不是字符串 `"undefined"`）。当 Judge 端点返回 200 但 body 没有 `choices[]`（如某些 Provider 的错误结构），verbose 日志会在 `content.slice(...)` 崩溃。修复方式：`jsonStr()` 包装器对 undefined 返回 `"undefined"`。

如果你在旧版本仍看到，重新安装：`pi remove pi-shift-router && pi install <path-to-this-repo>`（例如在仓库根目录跑 `pi install .`）。

## 用 OpenCode（Go / Zen）时每轮都提示 judge unavailable

症状：每轮都出现 `⚠ judge unavailable (every judge endpoint failed)`，路由器始终不切模型——但同一个模型在普通对话里完全正常。

**v1.7.1 之前**，路由器自己发出的 judge / audit 请求没有带上 OpenCode 要求的会话头（`400 MissingSessionID`）。该状态码不属于 failover 签名，于是路由器既不冷却该端点也不恢复：每轮重新走完整条 judge 链，并且一直不路由。judge 链里只要有一个 OpenCode 模型就会触发，包括默认的 `fast-chain`（它复用 Fast 链）。

已修复：这些请求现在会带上 pi 自己发送的归属头（`x-opencode-session`）。升级到 v1.7.1 即可——执行 `pi update`，或重装该包。

## `/router config` 打开要等好几秒（v1.7.2 已修复）

**v1.7.2 之前**，配置向导会等待 pi 的完整 provider 可用性检查——逐个 provider 抓取模型列表并校验凭据（并发执行，因此耗时取决于最慢的那个：实测 0.19–4.31 秒，报告者的机器上是 4.3 秒）。而配置文件本身只需约 1.4 ms 读取，所以不是你的配置有问题。

升级到 v1.7.2（`pi update`，或重装本包）：菜单现在约 4 ms 就出现，provider 目录改为后台校正。若你手改过 `models.json` 且新模型没出现，用向导菜单里的 `🔄 Model catalog — refresh now`——它会**故意**等待，并显示进度指示。

## 向导“找不到模型”

模型目录现在来自 pi 自己的 registry（`ctx.modelRegistry.getAvailable()`）——与 `/model` 同一份列表，只包含 pi 能完成鉴权的 provider（auth.json、环境变量、`models.json`、运行时登录）。`models-store.json` 只在没有 registry 时作为兜底。三种提示，三种原因：

- **`No models match your search`** —— 向导的 "Search all models" 搜索框没有找到 id 或 provider 包含该关键词的模型。没有东西坏掉，换个更宽的关键词。
- **`No authenticated providers — run /login for a provider before configuring tiers`** —— 模型库里有模型，但没有一个通过 pi 的鉴权检查。运行 `/login`，或在环境变量 / `models.json` 里配置该 provider 的 key。
- **`No models found in models-store.json`** —— pi 的 registry 与兜底模型库都拿不出任何可用模型。先配置 provider 及其鉴权。

如果你刚往 `models.json` 加了模型却没出现，用向导菜单里的 `🔄 Model catalog — refresh now`。它会执行 pi 的 registry 刷新，等待期间显示 `⏳ refreshing model catalog…`，结束后报告新的模型数量。

## 状态栏一直显示 ⛔

路由器被禁用：`/router on`。若 config 里 `enabled: true` 仍显示 ⛔，看 `/router status` 的 `Config:` 行确认读取的配置路径。

## "Model not found" 警告

配置的 model ID 在 Provider 中不存在。更新 ID 或重跑 `/router config`（向导只会列出真实存在的模型）。

## `[ShiftRouter] Model switch FAILED: …`

切换路径打出的控制台警告：`pi.setModel` 对解析出的模型返回了 false，通常是因为 pi 运行时里该 provider 没有配置鉴权。档位保持不变。检查 `~/.pi/agent/models.json` + `auth.json` 里的 provider，然后重试或用 `/router config` 重选。若是抛出的异常，则记录为小写的 `[ShiftRouter] Model switch failed: …`。

## Provider 返回 402 / "Insufficient Balance"，但路由器不切换

症状：每轮都死在同一个模型上，报错类似
`Error: 402: {"message":"Insufficient Balance", ...}` ——路由器一直
重试已耗尽的账户，而不是链上下一个模型。**v1.4.1 已修复**：检测层
现在识别 HTTP 402 与关键字 `insufficient balance` / `余额不足`
（v1.4.1 之前状态码列表只覆盖 429 + 5xx，余额耗尽错误被静默忽略，
坏模型永远钉死）。

若你还在旧版本上看到这个错误，升级到 **pi-shift-router ≥ 1.4.1**
（`npm install -g pi-shift-router@latest` 或 `pi install npm:pi-shift-router`）。
失败模型会进入 16m 冷却（同 4xx 桶，与 429 相同处理），路由器自动选
同一档的下一个健康模型。

### Codex 每轮都报 `The usage limit has been reached`

Codex 把订阅额度耗尽报成
`The usage limit has been reached` / `usage_limit_reached` —— 纯文字措辞，
没有 HTTP 429 状态码。**v1.4.3 已修复**：检测层现在把
`usage limit` 视为 429 类 failover 签名，耗尽的 Codex 模型进入 16m 冷却，
同档下一个模型自动接管。旧版本请升级到 **pi-shift-router ≥ 1.4.3**。

## verbose 日志写到哪了？（以及为什么不打印到控制台）

打开 verbose（`/router verbose` 或 `ux.routerLogVerbose`）后，路由器把每次决策、
Judge 调用与每轮诊断追加写入 **`~/.pi/agent/logs/shift-router.log`**，另开终端 tail 即可：

```bash
tail -f ~/.pi/agent/logs/shift-router.log
```

诊断刻意不写控制台：终端由 pi 独占，杂散写入落在 TUI 帧之间会让渲染器丢失
行号记账——助手自己的消息（例如 CTO 总结）会被日志行从句子中间截断、折行重叠。
你之前看到的正是这个现象。路径可用 `PI_SHIFT_ROUTER_LOG` 覆盖。

## 总是被降级到 Fast

Judge 误分类（`/router verbose` 查看）或 θ 定得太高。调高 R = `economics.reworkPenalty`：θ = 1/R，R 越大，Smart 的门槛越低。

```json
"routing": { "economics": { "reworkPenalty": 5 }, "window": { "size": 5, "minConfidence": 0.5 } }
```

`/router sport` 是 R 5（θ 0.2，更激进），`/router eco` 是 R 2（θ 0.5，更保守）；命名预设 `economics.mode` 会覆盖 `reworkPenalty`。旧版 `window.threshold` 只要不是已失效的默认值 `0.6` 仍会直接覆盖 θ——删掉它，交给 `economics` 决定。

---

## 编排一直不触发（看不到 `🪄`）

编排（SPEC §9.3）需要同时满足以下条件：

1. **`/router status` 显示 `orchestration: 🪄 auto, idle`**（运行中显示 `, ACTIVE`）—— 若显示 `orchestration: 🪄 off, idle`，运行 `/router orchestrate auto`（或改配置文件 `orchestration.mode`）。
2. **已安装 pi-subagents** —— 必须有 `subagent` 工具。检查 `~/.pi/agent/settings.json` 里是否有 `npm:pi-subagents`，或 `pi list`。没有它，复杂任务直接在 Smart 档运行（不派发）——这是设计内的降级，不是 bug。
3. **该轮被判为 `smart`** —— 编排只在复杂任务上触发。`fast` 判定意味着普通路由，这是设计。试一个真正复杂的请求（架构设计、多步规划、以审核为交付物），并用 `/router verbose` 看是否出现 `judge: smart`。
4. **Smart 模型可解析** —— Smart 档至少要有一个 pi 能找到的模型（不在冷却、在 pi 的模型目录中）。若 `requireSmartModel` 为 true（默认）且模型不可解析，编排被跳过。

用 `/router verbose` 逐步验证：

```
[ShiftRouter] judge: smart (llm) …
[ShiftRouter] 🪄 orchestrating: judge=smart, injecting orchestrator prompt (N chars)
[ShiftRouter] 🪄 orchestration turn ended — exited orchestrator state
```

若看到 `judge: smart` 但没有 `🪄 orchestrating` 行，说明上面某个门没通过——检查 1–4。若在状态栏看到 `🧭 judging`（路由器会让后面的点动起来）但 judge 返回 `fast`，说明模型判定该任务属例行——这是 Judge 在干活，不是路由 bug。

## 编排轮次没有实际派发

编排指令告诉 Smart 用 `subagent` 工具，但派不派发是 LLM 的判断。如果它自己实现了任务，要么任务比判定时想的简单，要么该模型对派发引导不够上心。这不阻塞：工作还是以 Smart 质量完成了。调试可检查编排 prompt（已注入 system prompt，verbose 模式可见）和轮次末尾的 CTO 总结。

## 相关文档

- [README](../README.zh-CN.md) —— 安装、快速上手与功能总览。
- [配置与调参参考](CONFIG.zh-CN.md) —— Judge 模式、经济学（θ / `reworkPenalty`）与全部配置项。
- [模型选型目录](MODELS.zh-CN.md) —— 怎么挑 Fast/Smart 模型、编程套餐与本地模型。
