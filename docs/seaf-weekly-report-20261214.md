# 🌐 Seaf 竞品周报 | 2026-12-14（第 51 期）

> 统计周期：2026-12-08 ~ 2026-12-14 ｜ 关注：ToC 智能体助手 / ToB 智能体工厂 / GitHub & arXiv 前沿

---

## 【ToC 智能体助手】

📌 **豆包（字节跳动）** — 本周无新模型或版本发布，延续「豆包工作」与 Seedance 视频能力；值得关注的是其组织化路线：AI 同事可进企业通讯录、按权限走审批、在飞书群内被 @ 接任务，个人助手正在变成「团队可共用的数字同事」。

📌 **通义千问（阿里）** — 12/13 阿里云上线 **Qwen4-Max**：强化专业工具调用、长程任务执行与成果交付，编程与 Agentic 能力再升级；12/12 **Qwen-SVG** 出圈，以纯代码统一生成视觉、语言与音频，不调用外部音视频模型即可「Coding」出有声视频。

📌 **Kimi（月之暗面）** — 本周无新版本；**K3.1 Pro**（2.8 万亿参数、1M 上下文、多模态理解 + Tool Calling）仍是主力，官方继续主推复杂编程、3D 模型构建与深度金融研究场景。

📌 **DeepSeek** — 官方本周无新模型发布；社区把 **DeepSeek V4.1-Flash** 改造成 Loop Transformer（编码器 18 层循环 8 次），每 Token 全局 KV 占用降至传统方案的 **1/36.8**，4 张 GB200 即可承载 128K 长上下文高并发，循环架构成为推理降本新方向。

📌 **ChatGPT / OpenAI** — 12/13 发布 **GPT-6.3 Astra**：主打编程、视觉设计与专业工作，单任务最长可连续思考 **24 小时**；在 Terminal-Bench 4.1 上超过 Gemini 4 Neon（61.2%）、Claude Opus 5.5（65.8%）与 Fable 5.2（65.8%）。同期 OpenAI 还放出黎曼猜想及 π、e 代数独立的短篇证明，基础研究声量明显回升。

📌 **Claude / Anthropic** — 12/11 **Claude Duet** 全量开放（Research Preview）：Opus 5.5 原生，自带云端独立电脑与远程浏览器，可 7×24 盯邮箱、日历和工作群，用户离开后仍主动推进任务；Personal Agent 赛道再添一名强对手。

📌 **其他值得关注** — 商汤开源实时交互数字人模型 **SenseNova Realita**，支持边生成边改动作、长时直播级稳定输出；京东 Personal Agent 公测，打通零售、物流、外卖、酒旅、家政等生态，可跨平台订票订房并代打电话；信通院 12 月「方升」评测中，**MiniMax M4** 是唯一进入综合前十的国产模型。

---

## 【ToB 智能体工厂】

📌 **Dify — v1.21.0（12/11），本周 ToB 侧最重要的版本**
- **Dify MCP Server**：工作区直接暴露为 MCP Server，Claude Code、Codex、WorkBuddy 等个人 Agent 可发现并端到端操作 Dify；支持长任务异步轮询/取消，以及本地文件传入与生成结果回传。
- **External Agents（BYOA，可选开启）**：接入 **A2A 1.0** 外部 Agent，支持能力与凭据校验、Agent Card 刷新、带完整 trace 的按需测试，并可作为异步步骤编排进 Workflow / Chatflow。
- **Agent 可控性增强**：Chatflow 内 New Agent 默认可用；可按轮控制是否继承会话记忆与工作文件；可为单个工具设置单次运行调用上限，防止工具死循环烧预算；Agent 支持标签分组与推理过程日志。
- **日志与交付**：Chatflow / Chatbot / Workflow / Agent 日志可导出 CSV（控制台异步导出 + `flask export-app-logs` CLI），支持按时间、状态、终端用户筛选。
- **App Builder（Alpha）**：用自然语言描述目标，先审计划再流式生成可编辑的 Workflow / Chatflow 草稿。
- **破坏性变更**：`DIFY_AGENT_API_TOKEN` 改为 fail-closed（未配置直接 503）；MySQL 隔离级别固定 `READ COMMITTED`；移除 `flask export-app-messages` 与 `NEXT_PUBLIC_ENABLE_AGENT_V2_IN_CHATFLOW`。

🔗 https://github.com/langgenius/dify/releases/tag/1.21.0

📌 **FastGPT — v4.18.1（12/10），以性能与安全收尾**
- 多模态媒体走本实例签名短链直接读对象存储，减少 HTTP 回环，并避免内网部署/未配公开域名时被 SSRF 防护拦截。
- PostgreSQL 18 向量检索与多库 HNSW 联合召回优化：集合白名单过滤改用 `BooleanTest` 阻止 B-tree Skip Scan 回表，召回事务内关闭 LLVM JIT，降低高并发延迟与内存开销。
- 伴生插件服务升级 **v1.3.1**，同步 DeepSeek、火山方舟、百灵、通义千问、Meta、MiniMax 等预设模型与结构化输出配置。
- 安全修复：`iframe.js` 外嵌脚本只允许 http/https 与受控图片协议；浏览器插件 `fastUID` 改用 `crypto.getRandomValues`。
- 承接上周 v4.18.0 的大改：工作流原生 MCP/HTTP 工具节点、Skill 包与 OpenSandbox 打通、Agent 组合化、MongoDB 向量库与全文检索。

🔗 https://github.com/labring/FastGPT/releases/tag/v4.18.1

---

## 【GitHub Trending AI 类（本周）】

💻 **stablyai/orca** ⭐ 179,655 ｜ ⬆️ +19,830
用你自己的订阅（Claude Code / Codex / Grok 等）编排一支 Bot 舰队，桌面、移动与远程运行时三端统一。本周增速第一，「多 Agent 舰队 + 订阅复用」是最强流量入口。

💻 **Niko1221/Strata** ⭐ 62,563 ｜ ⬆️ +9,653
消费级硬件上的大模型推理引擎，Windows / Linux / Mac 一键安装，覆盖 Intel、AMD、NVIDIA、Apple 全硬件。「本地跑大模型」继续下沉。

💻 **magnitudedev/magnitude** ⭐ 19,018 ｜ ⬆️ +8,800
开源推理引擎，把模型权重分散到 GPU、内存与 SSD，让普通 Mac / PC 也能跑大模型，支持 Apple Silicon、NVIDIA、AMD、Intel 与纯 CPU。

💻 **hindsightai/hindsight** ⭐ 72,560 ｜ ⬆️ +7,709
「会学习的 Agent 记忆」：把记忆从被动检索升级为可训练、可迭代的能力层，直指长期运行 Agent 的上下文与经验复用问题。

💻 **langbot-app/LangBot** ⭐ 24,411 ｜ ⬆️ +4,981
让 AI Agent 直接在聊天软件里干活：工作流、知识库、插件，覆盖 Discord / Slack / Telegram / 企业微信 / 飞书 / 钉钉 / QQ / WhatsApp，并可对接 Dify、n8n、Coze、Claude、Gemini 等。

💻 **thesysdev/openui** ⭐ 23,398 ｜ ⬆️ +4,643
生成式 UI 的开放标准，让 Agent 输出可交互界面而不只是文本，前端形态开始为 Agent 原生设计。

💻 **mksglu/context-mode** ⭐ 39,044 ｜ ⬆️ +3,596
把工具输出挡在编码 Agent 上下文之外的本地插件：沙箱 + SQLite FTS5 检索，号称上下文字节数减少 99%，兼容 Claude Code、Codex、Gemini CLI、Copilot CLI 等十余种 Agent。

---

## 【arXiv 前沿速览（cs.AI 近期）】

📄 **Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?** — 让 Agent 端到端做 AI 研究并从头训练语言模型，评估「AI 自动化科研」的真实边界。

📄 **Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents** — 用类型化计划替代自由文本计划，配合轻量 judge 做工具调用验证，直指 Agent 计划可执行性。

📄 **RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems** — 多 Agent 场景下按角色归属记忆，并保留协作轨迹，解决共享记忆污染与责任追溯。

📄 **Reliability Must Be A Protocol-Level Requirement of the Agentic Web** — 提出 Agentic Web 的可靠性必须是协议级要求，而非应用层补丁，与 MCP / A2A 的治理方向高度呼应。

📄 **StackEvolve: Autonomous Optimization of AI Systems with Coding Agents** — 用编码 Agent 自主演进 AI 系统栈，把「Agent 优化 Agent」变成可复现流程。

---

## 【Seaf 机会点】

💡 **把 MCP / A2A 做成双向能力，而不是单向接入。** Dify 1.21 已将工作区暴露为 MCP Server，并支持 A2A 外部 Agent 编排。Seaf 的 MCP 发布/下架/审核流程可进一步补齐「被外部 Agent 调用」的服务端能力：统一 Agent Card、鉴权、异步任务轮询与取消、文件双向传输，让 Seaf 上的智能体既能「用工具」，也能「被当工具用」。

💡 **管理平台强化 Agent 运行治理，直接对标 Dify 的「可控性」叙事。** 单工具调用上限、按轮记忆开关、Agent 标签、CSV 审计导出、fail-closed 鉴权，都是企业采购时的硬指标。Seaf 已有调用日志、日志回放与 Langfuse 执行链，可把这些能力产品化为「配额 + 审计 + 回放」三件套，形成对 Dify 的差异化优势。

💡 **补上「长时任务 + 上下文工程」两块短板。** OpenAI 已把单任务连续思考拉到 24 小时，Claude Duet 用云电脑做 7×24 主动执行，而 context-mode 这类项目说明上下文膨胀已是 Agent 落地的第一瓶颈。Seaf 用户平台可优先支持长任务断点续跑、失败重试与人工接管；开发平台则可引入工具输出压缩/外置检索，降低长会话的 Token 成本。

---

*数据来源：GitHub Releases / GitHub Trending / arXiv cs.AI / 量子位 / 阿里云公开页面 | 2026-12-14*
