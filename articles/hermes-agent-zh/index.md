# Hermes Agent 安装指南（2026）：设置、记忆与插件

> 用一条 curl 命令在 Linux、macOS 或 WSL2 上安装 Hermes Agent，运行 hermes setup，然后设置它的内置记忆和 Hindsight 插件。内容来自官方文档，2026-11-10 核对。

Source: https://aiagentmemory.org/articles/hermes-agent-zh/ · Updated 2026-12-12 · aiagentmemory.org


**Hermes Agent** 是 Nous Research 开发的开源 AI Agent。它在终端里运行，也能接入 Telegram、Discord、Slack 等聊天应用。你可以用一条命令切换模型，它还会把过去工作中的技能和笔记保存下来。它的内置记忆是两个很小的文本文件，加上一份可以搜索的历史会话记录。如果需要更大的记忆层，可以再接入外部提供商，比如 [Hindsight](https://github.com/vectorize-io/hindsight)。

本指南介绍安装、首次运行、消息网关和记忆。官方文档在 [hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs/)。内容于 2026 年 12 月 11 日核对，最新稳定版本为 v1.0.1（GitHub 上 2026 年 12 月 11 日 00:41 UTC 发布，补丁版本，发布说明未提及记忆）。v1.0.0 于 2026 年 12 月 8 日发布。英文版有更完整的版本表，这里只同步了部分内容。

## 什么是 Hermes Agent？

**Hermes Agent 是一个会自我改进的 Agent，你可以把它运行在自己的电脑或服务器上。** 它有终端界面（`hermes` 命令）、消息网关，以及一套技能系统：完成复杂任务后，它会写出可以复用的技能。它支持很多模型提供商，包括 Nous Portal、OpenRouter、OpenAI 和你自己的接口地址。官方 README 称，你可以"无需改代码、无锁定"地切换模型。

| 组成部分 | 作用 | 运行位置 |
|---|---|---|
| 终端界面 | 用 `hermes` 在终端里聊天 | 你的电脑 |
| 消息网关 | 一个进程，同时服务 Telegram、Discord、Slack、WhatsApp、Signal 和邮件 | 你的电脑或 VPS |
| 终端后端 | 命令在哪里执行：本地、Docker、SSH、Modal、Daytona、Vercel Sandbox | 本地或远程 |
| 桌面应用 | 基于同一份状态的原生应用，见 [Hermes Agent 桌面版](/articles/hermes-agent-desktop/) | 你的电脑 |

## 如何安装 Hermes Agent？

只需运行一条命令。安装程序会装好 Hermes 需要的 Python、Node.js 和其他工具。

1. **Linux、macOS 或 WSL2：** `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash`。README 用的是这个地址；安装文档（2026 年 12 月 9 日读取）给的是 `https://hermesagent.com/install.sh`。两个地址当天都能返回安装脚本。
2. **原生 Windows：** 运行安装页面上的 PowerShell 一行命令。文件放在 `%LOCALAPPDATA%\hermes` 下。WSL2 安装使用 `~/.hermes`，和 Linux 相同。
3. **Android（Termux）：** 使用 Termux 指南和 APT 包，不用桌面脚本。
4. **运行设置向导：** `hermes setup` 一次完成所有配置。如果只想改模型，运行 `hermes model`。
5. **开始聊天：** 运行 `hermes`。要使用聊天应用，先运行 `hermes gateway setup`，再运行 `hermes gateway start`，然后给机器人发消息。

安装后常用的命令：`hermes tools`（开启或关闭工具）、`hermes config set` 和 `hermes config get`（读写单个设置），以及 `hermes gateway`（启动消息网关）。

## Hermes 把状态存在哪里？

所有内容都在 `~/.hermes` 下，包括配置文件（`config.yaml`）、API 密钥、技能、记忆文件和会话数据库。在桌面应用里开始的会话，可以在终端里接着继续，因为两者读的是同一个文件夹。

Hermes 还能从其他 Agent 导入内容。运行 `hermes setup` 时，它会查找 `~/.openclaw`、`~/.claude`、`~/.codex` 和 `~/.cursor`。它可以复制设置、记忆和技能，并且会先给你看预览。对 OpenClaw，它还能复制 API 密钥，但只有你同意时才会复制。

## Hermes Agent 的记忆是怎么工作的？

Hermes 有两层内置记忆，以及一层可选的外部记忆。

| 层 | 保存为 | 大小限制 | 使用方式 |
|---|---|---|---|
| Agent 笔记 | `~/.hermes/memories/MEMORY.md` | 2,200 个字符（约 800 个 token） | 每次会话开始时加载进系统提示词 |
| 用户资料 | `~/.hermes/memories/USER.md` | 1,375 个字符（约 500 个 token） | 同上，用来保存你的偏好 |
| 过去的会话 | `~/.hermes/state.db`，全文搜索（FTS5） | 没有固定限制 | Agent 需要历史时，用 `session_search` 搜索 |
| 外部提供商 | 如 Hindsight 等插件 | 由提供商决定 | 在每轮对话之前或期间回忆 |

字符限制是真实存在的。如果一次写入会超过限制，记忆工具会返回错误，Agent 必须先缩短一条内容。记忆不会自己压缩。Hermes 会自动写这些文件，Agent 在工作中也会整理它们。

文档还提醒了一个常见的设置错误：不要让两个 Agent 进程指向同一个 Hermes 主目录。它们的记忆写入会混在一起。如果需要第二个 Agent，请给它单独的 profile，或者使用外部记忆提供商。

关于内置文件的细节和调整方法，见 [Hermes Agent 记忆](/articles/hermes-agent-memory/)。

## 该选哪个模型提供商？

Hermes 第一次设置时会问你想怎样为它提供模型。Nous Portal 是免配置的选择：一次 OAuth 登录，就有 300 多个模型和 Tool Gateway 工具，计入同一个订阅。其他提供商都通过 `hermes model` 设置，它会列出每家的登录方式。下表来自 Hermes 快速开始文档（2026 年 12 月 6 日核对）：

| 提供商 | 设置方式（依据 Hermes 快速开始） |
|---|---|
| **Nous Portal** | 通过 `hermes model` 做 OAuth 登录，或 `hermes setup --portal` |
| **OpenAI Codex** | ChatGPT 或 Codex 订阅，通过 `hermes model` 做设备码认证 |
| **Anthropic** | Max 套餐加额外用量额度（通过 `hermes model` 做 OAuth），或 Anthropic API key |
| **OpenRouter** | 填入你的 OpenRouter API key |
| **Google AI Studio** | 设置 `GOOGLE_API_KEY` 或 `GEMINI_API_KEY` |
| **xAI** | 设置 `XAI_API_KEY`，或用 xAI Grok OAuth（需要 SuperGrok 或 Premium+ 套餐） |

快速开始的完整表格还有二十多个提供商，包括 Fireworks AI、Z.AI、Kimi、MiniMax、阿里云、Hugging Face 和 AWS Bedrock，每个都有自己的密钥变量名。随时可以用 `hermes model` 换提供商。如果回复是空的或乱的，快速开始给的第一个办法是再运行一次 `hermes model`，检查提供商、模型和认证。

## 如何为 Hermes Agent 添加 Hindsight？

Hindsight 是一个独立的记忆系统。Hermes 有对应的插件，这个插件在 Hermes 的插件目录里。

1. 安装插件：`hermes plugins install hindsight`。Hermes 已于 2026 年 9 月 23 日移除其自带的副本，因此请按名字从插件目录安装；目录里的插件读取同一份配置，你的记忆仍保存在记忆库中（Hindsight 的 Hermes 文档，2026 年 10 月 21 日读取）。请先把 Hermes 更新到 v0.23.1（2026 年 11 月 10 日）。在 v0.23.0 及更早版本上，插件目录超过了客户端 2 MiB 的上限，所以安装可能会退回到某个插件的旧固定版本，而这个插件是在你上次更新后才新增的。v0.23.1 把这个上限提高到了 16 MiB。
2. 在 `~/.hermes/hindsight/config.json` 中选择模式：
   - `cloud`（默认）使用 Hindsight 云账号。
   - `local_embedded` 运行一个本地守护进程，带自己的 Postgres。它需要一个 LLM 密钥，闲置 5 分钟后停止。
   - `local_external` 连接你自己运行的 Hindsight 服务器。
3. 选择 `memory_mode`：`hybrid`（默认）自动添加记忆上下文，并提供工具；`context` 只添加上下文；`tools` 只提供工具。
4. Agent 会得到三个工具：`hindsight_retain`（保存）、`hindsight_recall`（搜索）和 `hindsight_reflect`（根据记忆给出综合回答）。
5. 要为每个项目或 profile 设置单独的记忆库，使用 `bank_id_template`，例如加上 `{profile}` 或 `{project}`。插件选择记忆库的顺序是：`chats` 设置里每个聊天的 `bank_id`，然后是受信任仓库里的 `.hindsight/config.toml`，然后是 `bank_id_template`，最后是 `HINDSIGHT_BANK_ID` 或 `bank_id`。Hindsight 的 Hermes 文档（2026 年 12 月 7 日查阅）列出了这个顺序；读取多个记忆库时结果会合并，但 reflect 只用主记忆库。
6. 以后更新插件，运行 `hermes plugins update hindsight`。再次运行安装命令并不会更新它。

**Hindsight 适合什么场景：** 内置记忆很小，并且每次都会加载，所以适合放几条关键事实。Hindsight 保存的是更大的记忆库，Agent 按需搜索，适合跨多个项目、时间很长的历史。插件的 `recall_max_tokens` 默认值是 4,096 个 token，所以每次回忆都会增加提示词成本。如果你在意 token 用量，请把这个值调低。**Hindsight 的优势（来自它自己和 Mem0 的页面，都是厂商测试）：** Hermes 提供方文档（2026 年 12 月 9 日读取）说，`hindsight_reflect` 工具“提供其他提供方都没有的跨记忆综合”。在长历史的 BEAM 测试中，Hindsight 报告 1M token 时为 73.9、10M 时为 64.1；Mem0 对比页给出 Mem0 同两项测试为 64.1 和 48.6。

**需要注意的限制：**
- 根据 v1.2.0 插件的发布说明，保存失败后的重试只保存在内存里。如果 Hindsight 服务器宕机，同时 Hermes 崩溃，这些内容会丢失。
- 同一份发布说明指出，看板工作进程（kanban workers）和 `delegate_task` 创建的子 Agent 不会被保存到记忆中。
- Hindsight 不会替代内置文件，两者并行运行。
- 返回的上下文更多：按 Mem0 的测量，Hindsight 在 LongMemEval 上返回 23.9K token，Mem0 在同一测试上为 6.7K token（相差 3.6 倍）；在 BEAM 1M 上 Hindsight 为 43.6K token。如果提示词放不下，请调低 `recall_max_tokens`。Hermes 自己的记忆文档（2026 年 12 月 12 日读取）说，外部插件默认返回它预取到的完整上下文，上限是 `hooks.output_spill.max_chars` 的 10 倍（至少 100,000 个字符），并建议优先使用插件自己的召回预算。
- Hindsight 的设置放在它自己的文件里：`~/.hermes/hindsight/config.json`（以及 `.env` 里的 `HINDSIGHT_*` 变量）。它不读取 `config.yaml` 里的 `memory.hindsight` 段，写在那里的键会被忽略。来源：Hermes 提供方文档，2026 年 12 月 6 日读取。

关于 Hermes 和 OpenClaw 在记忆上的完整对比，见 [OpenClaw 与 Hermes Agent 记忆对比](/articles/openclaw-vs-hermes-agent-memory/)。关于插件，见 [Hermes Agent 插件](/articles/hermes-agent-plugins/)。

## Hermes 和技能、MCP 有什么关系？

技能是可复用的说明。Hermes 可以在完成复杂任务后写出技能，并在之后的使用中不断改进。技能遵循开放的 [agentskills.io](https://agentskills.io) 标准。你可以用 `/skills` 浏览技能，用 `/<技能名>` 运行某个技能。见 [Hermes Agent 技能](/articles/hermes-agent-skills/)。

Hermes 也能连接 MCP 服务器，把外部工具加进 Agent。MCP 的设置方法见官方文档的 MCP Integration 部分。定时任务的设置方式类似：它们按计划运行任务，并把结果发到聊天平台。

如需对比 Hermes Agent 与其他开源个人 AI agent 的 GitHub 星标，请看[开源个人 AI agent 统计](/articles/personal-ai-agent-statistics/)（英文）。

## 先检查这几件事

1. 运行 `hermes setup`，用一个简短问题确认模型能正常回答。
2. 用 `hermes tools` 只开启你需要的工具。工具越少，提示词越短。
3. 保持内置记忆开启。只有当你需要一个能跨多个会话搜索的存储时，再添加 Hindsight。
4. 时不时打开 `~/.hermes/memories/MEMORY.md` 看看。它是纯文本，错误的条目可以手动修改。
5. 每次 Hermes 发布新版本后，都检查一下插件，因为插件和 Agent 会一起变化。

常见问题速览：

- **如何安装 Hermes Agent？** 运行适合你系统的安装脚本，然后运行 `hermes setup`。
- **记忆在哪里？** 在 `~/.hermes/memories/` 中，过去的会话在 `~/.hermes/state.db` 中。
- **能和 Hindsight 一起用吗？** 可以，通过 Hindsight 插件实现，需要 Hindsight 云账号或你自己的服务器。


## FAQ

### Hermes Agent 是什么？

Hermes Agent 是 Nous Research 开发的开源（MIT）智能体，运行在你自己的电脑或廉价服务器上。你可以在终端里和它对话，也可以通过 Telegram、Discord、Slack、WhatsApp、Signal 或 CLI 与它交流，用 hermes model 切换模型。其 README（2026 年 12 月 7 日读取）描述的是一个能从经验中创建技能、并检索过去对话的智能体。

### 如何安装 Hermes Agent？

在 Linux、macOS 或 WSL2 上运行 curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash。原生 Windows 请使用 Hermes 文档中的 PowerShell 一行命令。然后运行 hermes setup 打开完整的设置向导，或运行 hermes model 选择模型提供商。

### Hermes Agent 有 memory_notifications 设置吗？

有。Hermes 记忆文档（2026 年 12 月 9 日读取）说明 display.memory_notifications 可设为 off（不显示提示，记忆仍会写入）、on（默认，在聊天中显示一行简短的 💾 Memory updated）或 verbose（附带变更预览）。示例的 memory 部分有 nudge_interval，示例设为 10，表示每 10 个用户回合提醒 agent 考虑保存记忆，设为 0 关闭。display 部分有 suppress_warning_notifications，用来隐藏压缩、重试等自动警告。

### 如何在第二台电脑上运行 Hermes Agent，或设置远程 gateway？

可以，通过 gateway。按 Hermes 文档（2026 年 12 月 5 日读取），如果你把那台机器上运行的 `hermes serve` 后端 URL 告诉 Hermes Desktop，它就能驱动另一台机器上的 gateway。v0.23.0 的发行说明写道，一个 gateway 负责每个 profile 的会话，所以 CLI、Desktop、机器人和定时任务都接入它，而不是各自运行一个 agent。

### Telegram 和终端会共用同一个 Hermes Agent 会话吗？

不会共用同一个实时对话。每个消息平台上的聊天都有自己的会话存储，终端会话也会单独保存。Hermes 的会话文档（2026 年 12 月 10 日读取）说明，每次对话，无论来自 CLI 还是任何平台（Telegram、Discord、Slack、WhatsApp、Signal、Matrix、Teams），都会保存为一个带完整历史的会话。要继续旧会话，用 /resume 列出会话，/resume <名称或编号> 打开一个，或用 /resume search <关键词> 搜索。我们没有找到文档说终端和 Telegram 共享同一个实时会话，所以不要依赖这一点。

### Hermes v0.23.1 对插件安装做了什么改动？

它把插件目录的大小上限从 2 MiB 提高到 16 MiB（PR #151860），所以 `hermes plugins install` 又能读取最新目录。在此之前，安装会悄悄退回到一个固定版本，漏掉你上次更新后新增的插件。来源：GitHub 上的 v0.23.1 发行说明，2026 年 11 月 10 日发布，2026 年 12 月 6 日读取。

### Hermes Agent 把记忆存在哪里？

内置记忆是两个纯文本文件：MEMORY.md（Agent 的笔记，约 2,200 个字符）和 USER.md（用户资料，约 1,375 个字符），都在 ~/.hermes/memories/ 下。每一次 CLI 和消息会话也会保存到 ~/.hermes/state.db，并支持全文搜索。

### hermes setup 第一步问什么？以后怎么换模型？

hermes setup 第一步会问：你想怎样为 Hermes 提供模型？选项有：免费立即开始（无需账号或 API key，仅在可用时显示）、用 OAuth 登录 Nous Portal（300 多个模型，加上 Tool Gateway 工具）、用自己的 API key 或订阅（通过 hermes model 选择）、完整设置（每个选项都问），以及 Blank Slate。Blank Slate 会关闭记忆保存，以及网页、浏览器和代码工具，所以如果你要记忆，请选其他选项。以后用 hermes model 换模型，用 hermes setup gateway 添加消息网关。来源：Hermes 快速开始文档，2026 年 12 月 8 日核对。

### Hermes Agent 有 memory.md 插件吗？

没有这个名字的插件。Hermes 的内置记忆是文件 ~/.hermes/memories/MEMORY.md，由 agent 自己写入，另有 USER.md。Hermes 仓库在 v1.0.0 的 plugins 目录里没有 memory.md 插件（2026 年 12 月 8 日在 GitHub 上核对）。要接外部存储，请按名字安装记忆提供方，例如 hermes plugins install hindsight。这样做时，内置文件保持不变。

### Hermes Agent 能和 Hindsight 一起用吗？

可以。Hermes 有 Hindsight 插件，用 hermes plugins install hindsight 安装。它会增加 hindsight_retain、hindsight_recall 和 hindsight_reflect 三个工具，并能自动保存和回忆记忆。它有三种模式：Hindsight 云（默认，需要 API key）、带内嵌 Postgres 的本地守护进程（local_embedded，需要 LLM key，闲置 5 分钟后停止），或你自己运行的 Hindsight 服务器（local_external）。来源：Hindsight 的 Hermes 集成文档（hindsight-docs/docs-integrations/hermes.md），2026 年 12 月 8 日读取。

