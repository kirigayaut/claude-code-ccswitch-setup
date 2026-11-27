# CCSwitch 直连模式下的几个发现（2026-11-27）

> **先看这里：** 本仓库其余部分（`SKILL.md`、`templates/`、`references/`）是按 CCSwitch **聚合模式**写的。如果你用的是**直连模式**，照着那些做会碰到下面第 2 条的 503。在仓库其余部分更新之前，请以这篇为准。

把 CCSwitch 从聚合模式切回直连之后，我们查了一下午，记录在这里。每条都标了是**已验证**（有日志或实测输出）还是**推断**。

**测试环境**
- Windows 10 Enterprise 22H2
- Claude Code 2.1.332（VS Code 扩展自带的程序）
- CCSwitch 4.0.32
- 一个第三方 Anthropic 兼容中转站，下文统一写作 `https://your-relay.example.com`

不同版本的 Claude Code 行为可能不一样，下面关于分类器的结论只对 2.1.332 核对过。

---

## 1. auto mode 权限分类器：第一次检查失败，整个会话都会降级成主模型

### 现象

用 auto mode 时，偶尔有工具调用报错：

```
claude-opus-5-5[1M] is temporarily unavailable (timed out), so auto mode cannot determine the safety of PowerShell right now. ...
```

报错里的模型是**主会话模型**（opus），不是文档里说的 Sonnet 5。同一个会话里，前一条普通命令等了 76 秒才跑完，下一条在 60 秒处超时。

切直连之前（聚合模式），同类报错里的模型一直是 `claude-sonnet-5[1m]`。

### 原因

**官方文档**（[permission-modes](https://code.claude.com/docs/en/permission-modes)、[env-vars](https://code.claude.com/docs/en/env-vars)）：

- 分类器默认用 Sonnet 5：*"By default, classifier requests go to Claude Sonnet 5."*
- 如果设了 `ANTHROPIC_DEFAULT_SONNET_MODEL`，就用它的值。值是 Sonnet 5.5 或 Opus 5.5 时不用，仍然用 Sonnet 5。
- Sonnet 5 不可用时，回退到会话模型：*"If Sonnet 5 or the model in `ANTHROPIC_DEFAULT_SONNET_MODEL` is unavailable from your provider ... Claude Code uses a fallback model. That's your session's model"*
- 可以用 env `CLAUDE_CODE_AUTO_MODE_MODEL` 单独指定分类器模型，要求 v2.1.302 及以上。

**在 2.1.332 上观察到的具体行为**（来自 `--debug` 日志和本机程序的实现）：

1. 没设 `CLAUDE_CODE_AUTO_MODE_MODEL` 时，每个 Claude Code 进程的**第一次**分类器调用相当于一次 Sonnet 5 试探。
2. 这次试探**只要失败一次**，这个进程之后的所有分类器调用都改用主会话模型。超时也算失败，只有 HTTP 401 例外。新开会话或 resume 后，状态才会重置。
3. 分类器单次超时约 60 秒。上下文越长，超时时间越长，最多 120 秒。没找到能配置超时的 env，文档里也没有。

所以真正的问题是：上游偶尔变慢，第一次检查就超时了，整个会话随后被降级到 opus。opus 当分类器更慢，更容易再次超时。这跟直连模式本身无关，只是聚合模式下主模型名带 `ccs-...--` 前缀，不会走到这条降级路径。

- **已验证：** 用 `--debug` 跑了一次现状配置，第一次分类器调用是 `model=claude-sonnet-5[1M]`、`outcome=ok`，说明直连下 Sonnet 5 本身可用。所以这次降级不是因为"Sonnet 5 不可用"。
- **推断：** 出问题的那个会话没开 debug 日志，"第一次超时导致降级"是从时间线推出来的（76 秒，然后在 60 秒处超时）。不过它和程序逻辑完全对得上。

### 解决

在 CCSwitch 供应商编辑页的「配置 JSON」里，往 `env` 加一行：

```json
"CLAUDE_CODE_AUTO_MODE_MODEL": "claude-sonnet-5[1M]"
```

- 要写在 CCSwitch 里，不要直接改 `~/.claude/settings.json`。CCSwitch 每次切换都会重写 `env`。
- 指定以后就不再试探，也就不会降级。
- 这个 env **不能**填 `claude-sonnet-5-5`、`claude-opus-5-5`、`claude-opus-5`，填了会被忽略，回到默认逻辑。
- 带 `[1M]` 后缀的写法可以用（已验证）。

**验证结果（已验证）：** 加上之后跑了两轮 `--debug`，一共 10 次分类器请求，全部是 `model=claude-sonnet-5[1M]`、`outcome=ok`，每次 3 到 17 秒。日志里没有 `ignoring CLAUDE_CODE_AUTO_MODE_MODEL`，也没有降级相关的行。

还会剩下一个问题：上游偶尔会慢，所以单次检查仍可能超时。区别是现在只有那一次失败，重发即可，不会把整个会话拖到 opus 上。

### 附带的好处：Sonnet 档可以放心用 5.5 了

本仓库 `references/pitfalls.md` 里写过"SONNET 档不能用 `claude-sonnet-5-5`，分类器会 400"。在 2.1.332 上，SONNET 档填 5.5 时分类器会直接忽略它，改用 Sonnet 5。再加上上面的 env，分类器和 Sonnet 档就完全分开了。

**已验证：** SONNET 档设为 `claude-sonnet-5-5[1M]`、加上 env 后，用 `--model sonnet` 跑了一次，主模型是 `claude-sonnet-5-5`，分类器是 `claude-sonnet-5[1M]`，没有 400。旧版本上那个 400 问题我们没有复验。

### 自己排查

```bash
claude -p --permission-mode auto --debug-file /tmp/clf.log "执行一条会被分类器检查的命令"
grep -E 'classifier_request_(started|finished)|ignoring CLAUDE_CODE_AUTO_MODE_MODEL' /tmp/clf.log
```

`classifier_request_started` 行里的 `model=` 就是实际用的分类器模型，`finished` 行有 `outcome` 和 `durationMs`。

只装了 VS Code 扩展、`claude` 不在 PATH 上的话，可以用扩展自带的程序：

- Windows：`%USERPROFILE%\.vscode\extensions\anthropic.claude-code-<版本>-win32-x64\resources\native-binary\claude.exe`
- macOS：在 `~/.vscode/extensions/anthropic.claude-code-*/resources/native-binary/` 下

不开 debug 也能数历史超时：在会话记录 `~/.claude/projects/**/*.jsonl` 里搜 `"type":"tool_result","content":"<模型名> is temporarily unavailable`。注意要搜所有模型名，不要只搜 sonnet，降级后报错里写的是主模型。带转义的命中是以前搜索或讨论时留下的文字，不算真正的超时。

---

## 2. 直连模式下，worker 的模型 ID 不能带 `ccs-` 前缀

### 现象

子代理 worker 文件里写的是聚合模式的 ID，比如 `model: ccs-claude-<stack key>--claude-haiku-5-5[1M]`。切到直连后派这个 worker，报错：

```
API Error: 503 No available channel for model ccs-claude-<stack key>--claude-haiku-5-5 under group ...
```

### 原因和解决

`ccs-claude-<stack key>--` 前缀只有 CCSwitch 聚合模式的本地代理认识。直连时 Claude Code 直接请求中转站，前缀会原样发过去。改成不带前缀的完整 ID 就行：

```yaml
model: claude-haiku-5-5[1M]
```

- `[1M]` 后缀可以保留。它是客户端标记，不会发给上游。报错里实际发出的 ID 已经去掉了 `[1M]`，可以印证这一点。
- **worker 文件在会话启动时读取。** 会话进行中改了 worker 文件，同一个会话里重测还是会发旧 ID，要开新会话才生效（已验证：同会话重测仍报带前缀的 503，新会话正常）。

### 直连后别名也正常了

聚合模式下，Agent 工具的 `model: haiku/sonnet/opus` 别名全部指向主模型。直连后，它们分别对应 settings.json 里的 `ANTHROPIC_DEFAULT_*_MODEL`。

- **已验证：** 4 个模型都从子代理会话记录的响应 `model` 字段核对过：`claude-haiku-5-5`、`claude-sonnet-5-5`、`claude-opus-5-5`、`claude-sonnet-5`。

---

## 3. 1M 上下文在直连下是真实生效的

**方法：** 生成一个大文本文件，在开头、中间、结尾各埋一个随机暗号，让子代理一次读完再回答。三个暗号都答对，说明整份文件确实进了上下文。然后从会话记录里取每次请求的输入 token 数，确认确实超过了 20 万。

| 模型 | 单次最大输入 token | 结果 |
|---|---|---|
| `claude-haiku-5-5` | 447,410 | 正常返回 |
| `claude-sonnet-5-5` | 249,702 | 正常返回，三个暗号全对 |
| `claude-opus-5-5` | 249,708 | 正常返回，三个暗号全对 |
| `claude-sonnet-5` | 248,206 | 正常返回，三个暗号全对 |

超过 20 万 token 的请求都没报错，所以中转站确实按 1M 服务（已验证）。

如果 settings.json 里设了 `autoCompactWindow`（我们设的是 500000），上下文到 45 万左右就会自动压缩，实际可用的上下文大约就是这个值，不是 1M。

---

## 4. 子代理 `claude-code-guide` 有时交不回报告

**现象（已验证）：** 派内置的 `claude-code-guide` 查文档，它查完了，任务却以 *"The subagent ended without delivering a report"* 结束。用 SendMessage 让它补交，结果还是一样。

**它自己的说法（未核实）：** 从它的会话记录看，交报告用的工具被拒了，理由大意是"只有 auto mode 分类器能放行，当前不在 auto mode"。可主会话当时确实开着 auto mode，原因不明。

**变通办法：** 报告内容其实还留在它的会话记录里。到 `~/.claude/projects/<项目>/<会话 ID>/subagents/agent-<id>.jsonl` 里取最后一段 assistant 文本就能拿到。

---

## 5. CCSwitch 界面字段和环境变量的对应关系

| 界面上的位置 | 对应的 env | 说明 |
|---|---|---|
| 「关闭 auto mode 服务端检查」 | `CLAUDE_CODE_AUTO_MODE_SERVER=0` | 界面提示里写明了。第三方中转站不支持服务端检查，勾上就直接用本机分类器，省掉每个会话一次的"不符合条件"提示。用官方端点时不要勾。和上面的超时问题无关，勾不勾都走本机分类器。 |
| 「默认兜底模型」 | `ANTHROPIC_MODEL` | 界面提示里写明了。这是启动时用的主模型，也是分类器降级时会用到的模型。不建议为了分类器去改它。 |
| 模型映射里的 Subagent 栏 | 应该是 `CLAUDE_CODE_SUBAGENT_MODEL`（推断，未验证） | 没写 `model:` 的子代理才会用到。worker 自己写了完整 ID 的话，这栏留空就行。 |

**另外（已验证）：** CCSwitch 开着的时候，直接改它的 SQLite 数据库（`providers.settings_config`），之后在编辑页里能看到改动。保存一次，就会写进 settings.json。改之前请先用 `VACUUM INTO` 备份。
