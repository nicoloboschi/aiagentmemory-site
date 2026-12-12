# OpenClaw 指南：安装、入门引导、Gateway 与记忆

> 如何安装 OpenClaw、完成入门引导、打开控制界面并连接聊天应用，以及它的记忆存在哪里、Hindsight 插件如何工作。内容来自 OpenClaw README 和官方文档。

Source: https://aiagentmemory.org/articles/openclaw-guide-zh/ · Updated 2026-12-12 · aiagentmemory.org


**OpenClaw** 是一个开源 AI 助手，运行在你自己的电脑上，通过 Telegram、Discord、Slack、WhatsApp 等聊天应用和你交流。一个叫 Gateway 的进程负责运行会话、工具和聊天连接。它的记忆是 agent 工作区里的纯 Markdown 文件。如果需要几个月的历史记录，可以再接入 [Hindsight](https://github.com/vectorize-io/hindsight) 这样的外部记忆插件。

**安装速览：** 在 macOS、Linux 或 WSL2 上运行 `curl -fsSL https://openclaw.ai/install.sh | bash`；Windows 上推荐原生的 Windows Hub 应用，命令行方式是 openclaw.ai 提供的 PowerShell 安装脚本，两者之后都会启动入门引导。如果你已自己管理 Node.js，安装包后运行 `openclaw onboard --install-daemon`。README 的安装命令于 2026 年 12 月 9 日核对。

本指南涵盖安装、首次运行、Gateway 和记忆。官方文档在 [docs.openclaw.ai](https://docs.openclaw.ai)。内容核对于 2026 年 12 月 10 日，最新稳定版为 v2026.12.8（2026 年 12 月 10 日 22:41 UTC 发布）；最新的测试版 2026.12.9-beta.2 和 beta.3（12 月 9 日和 10 日）新增了 llama.cpp 本地记忆的设置，并让记忆搜索在嵌入不可用时说明原因。这些是测试版，不是稳定版。

## OpenClaw 是什么？

**OpenClaw 是一个你自己托管的个人 AI 助手，没有付费版，也没有托管服务。** 它的 README 说，状态、记忆和凭证都留在你的硬件上；项目由 OpenClaw Foundation 维护，这是一家独立的 501(c)(3) 非营利组织（README，2026 年 12 月 7 日读取）。模型和 agent 框架（比如 Claude、Codex 或本地模型）都是插件，可以替换，不需要改动其他设置。

| 组成部分 | 作用 | 运行位置 |
|---|---|---|
| Gateway | 管理会话、工具、事件和聊天连接的控制中心 | 你的机器或服务器 |
| 控制界面、CLI、TUI | 和 Gateway 对话、管理它的方式 | 你的机器 |
| 频道（Channels） | WhatsApp、Telegram、Slack、Discord、Signal、iMessage 等聊天应用 | 连接到 Gateway |
| 应用和节点 | 在支持的平台上提供语音、摄像头、屏幕和设备操作 | 手机、电脑 |

## 如何安装 OpenClaw？

安装脚本支持 macOS、Linux、WSL2 和 Windows。需要时，它会安装受支持的 Node.js 版本。

1. **macOS、Linux 或 WSL2：** `curl -fsSL https://openclaw.ai/install.sh | bash`
2. **Windows：** 安装文档推荐原生的 Windows Hub 应用（签名安装包，带设置、托盘状态和聊天）。命令行方式是 PowerShell：`iwr -useb https://openclaw.ai/install.ps1 | iex`
3. **如果你自己管理 Node.js：** `npm install -g openclaw@latest --allow-scripts=openclaw`。README 要求 24.x 系列使用 Node 24.16.0 或更新版本，或者 26.1.0 或更新版本；为了安全修复，它推荐 24.22.1+ 或 26.12.1+。这个参数适用于 npm 12 或 npm 11.16 及更新版本；如果是 npm 11.15 或更旧的版本，请不要加它。
4. **完成入门引导：** 安装脚本会自动启动它。通过包管理器安装后，运行 `openclaw onboard --install-daemon`。入门引导会检查模型访问、创建工作区并设置 Gateway。
5. **检查并打开界面：** 运行 `openclaw gateway status`，然后运行 `openclaw dashboard`。在控制界面发一条消息，确认助手会回复。

Docker、Nix 和其他安装方式，请看[安装指南](https://docs.openclaw.ai/install)。

## 如何连接聊天应用？

每个聊天服务就是一个频道。按照[频道指南](https://docs.openclaw.ai/channels)里的步骤设置，然后就可以在该应用里给助手发消息。

默认情况下，OpenClaw 不信任你不认识的聊天发送者。在私聊频道里，每个新发送者出现时，OpenClaw 会要求你用 `openclaw pairing approve <channel> <code>` 批准。除非你知道谁能联系到这个机器人，否则请保持这个设置。

除非你开启沙箱，主会话的工具会直接在宿主机上运行。在你把别人接进来或通过网络暴露 Gateway 之前，请先读[安全指南](https://docs.openclaw.ai/gateway/security)。

## OpenClaw 会通过网络发送什么？

你的提示词会发送给你配置的模型提供商和聊天平台。每日更新检查默认开启；更新服务会记录版本和平台信息，并根据请求推算大致位置。匿名功能统计需要你主动开启。没有标识符的安装数量和更新结果，在接收方表示支持时，可以在未开启统计的情况下发送。设置 `update.checkOnStart: false` 会停止 Gateway 的更新遥测和自动更新。以上是 README 的说法（2026 年 12 月 5 日核对）。

## OpenClaw 的记忆如何工作？

OpenClaw 把记忆保存为可以阅读和编辑的文件。默认工作区是 `~/.openclaw/workspace`。

| 层级 | 保存形式 | 使用方式 |
|---|---|---|
| 长期事实 | `MEMORY.md` | 每次会话开始时加载 |
| 偏好 | `USER.md` | 每次会话开始时加载 |
| 每日笔记 | `memory/` 下按日期命名的文件 | 建立索引，通过 `memory_search` 工具查找 |
| 记忆插件 | 插件的存储，例如 Hindsight | 通过插件自己的工具和设置回忆 |
| Dreaming（默认开启） | 梦境日记 `DREAMS.md`；被提升的事实写入 `MEMORY.md` | 每天 03:00 运行一次完整扫描（cron `0 3 * * *`），把每日笔记整理成长期事实 |

Dreaming 是 OpenClaw 内置的后台整理功能（文档 concepts/dreaming，2026 年 12 月 7 日读取）。它分三个阶段：Light、REM 和 Deep。只有 Deep 阶段会写入 `MEMORY.md`，而且只写入通过评分和回忆次数门槛的内容。交互式会话会参与其中；cron、心跳和子 agent 会话不会。要关闭它，把 `plugins.entries.memory-core.config.dreaming.enabled` 设为 `false`。

`MEMORY.md` 在会话开始时有大小上限。超过上限后，文件在磁盘上保持完整，但注入上下文的只是一部分。文档建议只在 `MEMORY.md` 保留持久摘要，把详细内容移到 `memory/*.md`。`/context list` 和 `openclaw doctor` 可以显示原始大小和注入大小。

要导入其他助手的记忆，在控制界面打开 **Settings → Import Memory**，选择 Codex、Claude Code 或 Hermes。OpenClaw 只复制 Markdown 记忆文件，放进 `memory/imports/`，不并入 `MEMORY.md`，源文件保持不变。

OpenClaw 还自带一个 Memory Wiki。它是放在记忆插件旁边的知识库，会为每条论断保存依据，并追踪相互矛盾的内容和信息是否过时；它不能替代记忆插件。2026.12.6 的第一个预发布版 beta.1（2026 年 12 月 5 日）根据其发行说明，新增了对 Knowledge 记录（来自 Memory Wiki）的搜索和浏览功能。这是测试版，不是稳定版，依赖前请先查看发行说明。发行说明在 [GitHub](https://github.com/openclaw/openclaw/releases)（英文）。

搜索每日笔记时可以使用嵌入模型。设置了嵌入提供商时，搜索会把向量相似度和关键词匹配结合起来。OpenClaw 默认使用 OpenAI 的嵌入；设置 `memory.search.provider` 可以换成其他提供商或本地模型。它的记忆文档还说明了只用关键词的模式，设置 `memory.search.provider: "none"` 即可。详细内容请看 [OpenClaw 记忆：文件、搜索与嵌入模型](/articles/openclaw-ai-agent-memory/)（英文）。

OpenClaw 的文档也说明，这些文件里的记忆只是给模型的参考，不是硬性规则。必须成立的规则，请用审批和沙箱设置来保证。

### OpenClaw 文档列出的记忆引擎

OpenClaw 的记忆概览（docs.openclaw.ai，2026 年 12 月 8 日读取）列出了三个记忆引擎。其文档还介绍了 Knowledge（一个占用记忆插槽、替代内置引擎的插件，`plugins.slots.memory: "knowledge"`）和 Active memory（回复前运行的召回步骤）。Hindsight 不在这些列表里，它是以插件形式接入的。下表说明每个引擎把数据存在哪里。

| 引擎 | 是否为插件 | 作用 | 来源 |
|---|---|---|---|
| Builtin（默认） | 否 | 基于 SQLite，支持关键词、向量和混合搜索；无需额外依赖 | 记忆概览，“Memory engines” |
| Honcho | 是 | 跨会话记忆，包含用户建模、语义搜索和多 agent 感知 | 记忆概览，“Memory engines” |
| LanceDB | 是 | 通过任意兼容 OpenAI 的接口生成嵌入，支持自动回忆、自动捕获和本地 Ollama 嵌入 | 记忆概览，“Memory engines” |
| Hindsight | 是：npm 包 `@vectorize-io/hindsight-openclaw` | 使用自己的存储：Hindsight 云、你自己的服务器或本地守护进程。工具：`hindsight_retain`、`hindsight_recall`、`hindsight_reflect` | npm 上的插件 README，2026 年 12 月 7 日读取 |

## 如何给 OpenClaw 添加 Hindsight？

[Hindsight](https://github.com/vectorize-io/hindsight) 是一个开源记忆服务器，使用 MIT 许可证。完整的服务器都在开源版本中，包括图召回、整合和 reflect。

1. 安装插件：在 OpenClaw 2026.11 及更新版本上运行 `openclaw plugins install npm:@vectorize-io/hindsight-openclaw --force`。插件的 README 使用这种写法；`npm:` 前缀会阻止 OpenClaw 去 ClawHub 查找这个名字。旧版本请用 `openclaw plugins install @vectorize-io/hindsight-openclaw`。
2. 选择它的运行位置：Hindsight 云服务、你自己的 Hindsight 服务器，或本地嵌入式守护进程。守护进程的 LLM 可以是 Ollama（npm 上的插件 README，2026 年 12 月 9 日读取）。
3. 选择 `memoryMode`：`hybrid`（默认）会自动加入记忆上下文，并给 agent 提供工具；`context` 只加入上下文；`tools` 只提供工具。
4. Agent 会获得 `hindsight_retain`、`hindsight_recall` 和 `hindsight_reflect`。从 v1.2.0（2026 年 11 月 3 日）起，它们的名称和参数与 Hermes 插件相同。
5. 默认会跳过定时任务、心跳和子 agent 会话。如果你希望它们也使用记忆，请设置 `skipOperationalSessions: false`。

**Hindsight 适合哪里：** OpenClaw 的文件记忆容易阅读，但搜索效果取决于嵌入设置。当 agent 运行几个月、笔记装不下时，Hindsight 会保存一个更大的存储，agent 需要时再去搜索。在长历史基准 BEAM 上，Hindsight 报告的分数是：1M token 时 73.9（Mem0 为 64.1），10M token 时 64.1（Mem0 为 48.6）。这些对比来自 Mem0 自己的网站，所以请把它当作厂商自己跑出的结果。其他厂商在各自的设置下报告了更高的 BEAM 分数（Cognee 的 README，以及 past.dev 的 1M 测试），因此这并不表示 Hindsight 在 BEAM 的每个规模上都第一。

**需要注意的限制：**
- 每次保存都会调用一次 LLM，所以写入比文件笔记更贵。
- 每次召回都会增加上下文。默认情况下，Hindsight 每次召回返回的内容比 Mem0 多。如果提示词成本重要，请把 `max_tokens` 调低。
- 保存失败的内容会暂存在内存里，所以如果服务器宕机时进程崩溃，这些内容会丢失。
- OpenClaw 插件的删除工具只有在 `allowKnowledgeDelete: true` 时才能使用。
- Memory Defense 是 Hindsight 的可选功能，每次保存时用 45 种密钥和个人信息模式扫描，然后打码或拒绝保存。它只作用于存入 Hindsight 的内容，不作用于磁盘上的 Markdown 文件。Hindsight 的定价页把它列在 Enterprise 下（2026 年 12 月 10 日读取）。

关于如何添加 skill（从 ClawHub 安装、编写 SKILL.md、安装前检查），请看 [OpenClaw Skills](/articles/openclaw-skills-zh/)。关于 OpenClaw 和 Hermes 在记忆方面的比较，请看 [OpenClaw 与 Hermes Agent 记忆对比](/articles/openclaw-vs-hermes-agent-memory/)（英文）。Hermes 这一侧，请看 [Hermes Agent 指南](/articles/hermes-agent-zh/)。

如需对比 OpenClaw 与其他开源个人 AI agent 的 GitHub 星标和 npm 下载量，请看[开源个人 AI agent 统计](/articles/personal-ai-agent-statistics/)（英文）。

## README 怎么说（2026 年 12 月 6 日核对）

本页的安装和费用说法来自 [OpenClaw README](https://github.com/openclaw/openclaw)，2026 年 12 月 6 日读取。每一行对应 README 中的一句话。

| 问题 | README 的说法 | 核对日期 |
|---|---|---|
| 在 macOS、Linux 或 WSL2 上安装 | `curl -fsSL https://openclaw.ai/install.sh` 命令，通过管道交给 bash | 2026 年 12 月 6 日 |
| 包安装所需的 Node.js 版本 | 24.x 系列需 24.16.0 或更新，或 26.1.0 或更新；为安全起见推荐 24.22.1+ 或 26.12.1+ | 2026 年 12 月 12 日 |
| npm 参数 | npm 12 和 npm 11.16 及更新版本使用 `--allow-scripts=openclaw`；npm 11.15 及更旧版本省略该参数 | 2026 年 12 月 6 日 |
| 包安装后的引导 | `openclaw onboard --install-daemon` | 2026 年 12 月 6 日 |
| 付费版本 | 没有：“no paid tier, hosted service, or token”（没有付费版、托管服务或代币） | 2026 年 12 月 6 日 |
| 许可证 | MIT（LICENSE 文件，© OpenClaw Foundation） | 2026 年 12 月 6 日 |
| 更新检查 | 默认开启；`update.checkOnStart: false` 会停止更新遥测和自动更新 | 2026 年 12 月 6 日 |

## 如何更新 OpenClaw？

运行 `openclaw update`，然后运行 `openclaw update status`，查看它选中的版本。更新程序会把新版本准备在正在运行的版本旁边，而不是覆盖它。更新后，运行 `openclaw gateway restart` 和 `openclaw health`。

做重大更新前，先创建经过验证的备份。更新文档说，自动的配置副本不是完整状态备份。要退回较旧的版本，运行 `openclaw update --tag <version>`；文档把它称为明确的降级。先读发行说明：2026.12.6 的说明（2026 年 12 月 9 日）改动了记忆搜索和 `USER.md`，见上文。

来源：OpenClaw 的更新文档（docs.openclaw.ai/install/updating），2026 年 12 月 9 日阅读。该文档还涵盖由其他账户运行的 Linux 系统服务，以及更新后的后台命令通知，本指南不重复这些内容。

## 先检查什么

1. 运行 `openclaw gateway status`，然后在控制界面发一条消息。
2. 只配对你信任的聊天发送者。
3. 时不时看看 `~/.openclaw/workspace` 里的文件。它们是纯 Markdown，所以你可以手动修正错误的笔记。
4. 只有当文件记忆不够用时，再添加 Hindsight。先在你的笔记副本上测试。
5. OpenClaw 和 Hindsight 插件各自按自己的节奏更新。请查看发布说明，因为 2026.10 和 2026.11 版本改动过记忆行为。

常见问题速查：

- **如何安装 OpenClaw？** 运行适合你系统的安装脚本，安装后会启动入门引导。
- **记忆在哪里？** 在 `~/.openclaw/workspace`：`MEMORY.md`、`USER.md`，以及 `memory/` 下的每日笔记。
- **能和 Hindsight 一起用吗？** 可以。安装 `@vectorize-io/hindsight-openclaw`，并选择 Hindsight 服务器或云账号。


## FAQ

### OpenClaw 和 Hermes Agent 有什么不同？

两者都是 MIT 许可、运行在你自己电脑上的智能体，记忆都保存在普通文件里。OpenClaw 的核心是 Gateway，它负责会话、工具和聊天渠道；它的记忆是智能体工作区里的 Markdown 文件（MEMORY.md、USER.md 和每日笔记）。Hermes Agent 的 README 描述的是一个能从经验中创建技能、并检索过去对话的学习循环；其内置记忆是两个小文本文件加一个会话数据库。两者的 README 均于 2026 年 12 月 7 日核对。记忆方面的比较见《OpenClaw vs Hermes Agent 记忆》。

### OpenClaw 记忆用哪个嵌入提供商？能不花 API 费用运行吗？

默认是 OpenAI。设置 memory.search.provider 可切换到 Gemini、Voyage、Mistral、Bedrock、DeepInfra、本地 GGUF 模型、Ollama、LM Studio、GitHub Copilot 或兼容 OpenAI 的接口。本地选项在你自己的机器上运行，因此避免了按次计费的嵌入费用；记忆文档没有给出这些选项的价格，这是我们的理解。memory.search.provider: "none" 可开启仅关键词搜索。来源：OpenClaw 记忆文档，2026 年 12 月 7 日读取。

### 如何安装 OpenClaw？

在 macOS、Linux 或 WSL2 上运行 curl -fsSL https://openclaw.ai/install.sh | bash。在 Windows 上，安装文档推荐原生的 Windows Hub 应用（签名安装包）；openclaw.ai 提供的 PowerShell 安装脚本是命令行方式。安装脚本会在缺少 Node.js 时自动安装它，然后启动入门引导。如果你自己管理 Node.js，运行 npm install -g openclaw@latest，然后运行 openclaw onboard --install-daemon。

### OpenClaw 需要哪个 Node.js 版本？

用包安装（npm、pnpm 或 Bun）时，需要 24.x 系列的 Node.js 24.16.0 或更新版本，或者 26.1.0 或更新版本。README 强烈建议为了安全修复使用 24.22.1 或更新版本，或 26.12.1 或更新版本。一行安装脚本在缺少 Node.js 时会自动安装受支持的版本。2026 年 12 月 12 日对照 GitHub 上的 OpenClaw README 核对。

### OpenClaw 把记忆存在哪里？

存在 agent 工作区里，默认是 ~/.openclaw/workspace。MEMORY.md 和 USER.md 会在每次会话开始时加载，memory/ 下按日期命名的每日笔记则通过 memory_search 工具搜索。默认开启的 Dreaming 每天 03:00 运行一次，把持久事实从每日笔记提升到 MEMORY.md。除非模型提供商或聊天平台收到你的提示词，所有内容都留在你自己的机器上。2026 年 12 月 7 日对照 OpenClaw 记忆和 Dreaming 文档核对。

### 如何更新 OpenClaw，能退回旧版本吗？

运行 openclaw update，然后运行 openclaw update status。对于 Git 安装，以及 npm、pnpm 或 Bun 全局安装，新版本会准备在正在运行的版本旁边，而不是覆盖它。做重大更新前，先创建经过验证的备份：更新文档说，自动的配置副本不是完整状态备份。要退回较旧的版本，运行 openclaw update --tag <version>。之后用 openclaw gateway restart 和 openclaw health 检查。来源：OpenClaw 的更新文档（docs.openclaw.ai/install/updating），2026 年 12 月 9 日阅读。

### OpenClaw 会自己整理记忆吗？怎么关掉？

默认会。Dreaming 是 OpenClaw 在后台做的记忆整理：完整扫描按 dreaming.frequency 的周期运行，默认是 0 3 * * *（每天 03:00）。只有它的 Deep 阶段会写入 MEMORY.md，而且只写通过评分和召回阈值的候选内容。关闭方法：把 plugins.entries.memory-core.config.dreaming.enabled 设为 false。来源：OpenClaw dreaming 和记忆文档，2026 年 12 月 10 日查阅（英文原文为准）。

### 如何删除 OpenClaw 记住的内容？

使用 openclaw memory forget。它会删除所选会话产生的记忆条目及相关产物，并把这些会话记为已遗忘，之后的摄入不会再把它们恢复。请先加 --dry-run 预览，因为不加该参数时会立即删除。它不会删除原始会话记录、所有手动编辑过的记忆，也不会删除记忆存储之外的副本。准入策略是另一个控制项：它把匹配的会话挡在之后的 dreaming 和回填之外。两者都属于自带的 memory-core 插件。来源：OpenClaw 的记忆来源与删除文档（docs.openclaw.ai/concepts/memory-provenance），2026 年 12 月 8 日读取。

### OpenClaw 能和 Hindsight 一起用吗？

可以。在 OpenClaw 2026.11 及更新版本上，运行 openclaw plugins install npm:@vectorize-io/hindsight-openclaw --force 安装插件。`npm:` 前缀很重要，否则名字会去 ClawHub 查找，而官方插件不在那里。从 Hindsight v1.2.0（2026 年 11 月 3 日）起，它给 OpenClaw 提供和 Hermes 插件相同的 hindsight_retain、hindsight_recall 和 hindsight_reflect 工具。它需要 Hindsight 云服务、你自己的 Hindsight 服务器，或本地嵌入式守护进程。

