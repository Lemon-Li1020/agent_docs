# 🌐 Seaf 竞品周报 | 2026-11-23（第 48 期）

> 本期主线：ToC 侧竞争从「模型能力」进一步转向「Agent 能不能替用户把事办完」——OpenAI 用 GPT-6.2 双模型压成本，Google 让 Gemini 直接打电话、付账单、进日历；ToB 侧 Dify 1.20.0 把人工审批、可观测、文件安全一次性做成平台能力，FastGPT 则继续处于版本静默期。GitHub Trending 本周几乎被 Skills / MCP 工具链占据。

---

## 【ToC 智能体助手】

📌 **OpenAI（ChatGPT / Codex）— 本周双发：GPT-6.2 Astra 与 Sol**
- **11/17 发布**：Astra 面向高难度专业工作，Sol 面向日常高频任务；API 定价 **$8 输入 / $0.40 缓存输入 / $40 输出**（每百万 token），比 GPT-6 Astra 低 20%，缓存输入 6 折。
- 官方 benchmark：Agents' Last Exam 比 GPT-6 Astra **+5.2 分**且成本不到 1/3；比 Claude Fable 5.2 **+5.5 分**且成本仅 5%；Terminal-Bench-Science 0.1 **+9pp**；GDPval v2 **+6.2pp** 且输出 token 少 22%；Harvey LAB-AA 法律任务通过率约为 Fable 5.2 的 2 倍。
- **Sol 的性价比**：FrontierCode 2.0 仅落后 Astra 0.5 分、成本约 1/5；LifeVal 日常任务超过 GPT-6 Astra、成本约 1/7。
- **11/17 ChatGPT for Sales**：上线 Sales 插件 + 30 多个合作插件，覆盖线索研究、提案准备、CRM 更新。
- **11/19 企业安全组合**：Codex Security Plugin、PR scans、Daybreak Blue/Red 参考架构；Codex sandbox 明确文件系统与网络边界。

📌 **Google Gemini — 从「回答」走到「代办」，并把工具检索做进 API**
- **11/17 Tasks in Gemini 免费开放**（美/日/韩/加/澳/印），基于 **Gemini 4 Hydrogen**：可代打电话预约、付账单、写日历、接 Workspace；商家可 opt-out，通话会主动披露 AI 身份。
- **11/19 Gemini API 上线 Tool Retrieval**（Interactions API 预览）：用 `tool_search` + `defer_loading` 只加载当前任务需要的 schema；支持远程 MCP server 整包按需加载，且对 prefix caching 友好。
- **11/18** Gemini app 下探低内存 Android 机型，继续抢入口。

📌 **Anthropic — 本周主角是 IPO，不是模型**
- **11/18 定价、11/20 交割**：$83/股、11.27 亿股（含 1.47 亿超额配售），募资约 **935 亿美元**，为 AI 公司史上最大规模 IPO 之一。
- 产品侧本周无新模型，Claude Fable 5.2 / Mythos 5.2 仍是当前基线；Agent Skills 捐给 Linux Foundation 旗下 AAIF 是 10/22 的旧闻，但生态影响仍在发酵。

📌 **DeepSeek — 无新模型，应用级 API 全量开放仍在消化**
- 最新 changelog 仍是 **11/13**：web search、深度思考搜索、文件输入、URL 读取、模型安全、ASR/TTS 全量开放；DeepSeek Harness 处于开发者预览。
- 定位稳定：「做 Agent 的模型供应商」，官方继续引导 Claude Code / Copilot / OpenCode 把 DeepSeek 当后端。

📌 **Kimi（月之暗面）— 无新模型/论文**
- 研究博客最新仍是 **Kimi K3.1 Pro（10/24）**；本周无新发布，Hosted Agents 仍是其差异化卖点。
- 产品侧 Kimi Work / Kimi Code / Agent 集群持续迭代，但本周无官方版本公告。

📌 **豆包 / 字节 Seed — 本周无新模型**
- Seed 最新公开为 **11/09 Seedream 5.5**（图像生成/编辑），本周无新版本；火山方舟模型清单未见新增条目。

📌 **通义千问 Qwen — 模型静默，Qwen Code 高频迭代**
- 模型侧本周无新发布；**Qwen Code Desktop 11/22 发 v0.28.4**：Web Shell 增加 workspace 产物库与共享 ChatSurface，内置 Gemini 4 reasoning 默认配置，本地运行时权限收紧。
- 观察：阿里正把「coding agent 桌面端」当作模型分发入口，更新节奏已到每周多版。

---

## 【ToB 智能体工厂】

📌 **Dify — v1.20.0（2026-11-18）｜本周 ToB 最重要更新**
- **New HITL：审批进入企业 IM**。支持 Slack、飞书/Lark、Microsoft Teams、钉钉、企业微信 + 邮件；新增共享联系人、通知模板、验证式审批表单；审批人可直接在 IM 卡片或独立表单里通过/拒绝；默认开启（`NEXT_PUBLIC_ENABLE_HITL_IM=true`），旧 Human Input 节点需 opt-in 迁移。
- **可观测性**：新增 **OpenTelemetry provider**，可把 app / Agent trace 导出到任意 OTLP/HTTP collector；Langfuse 支持 v4 与新版 Cloud ingestion（旧 endpoint 已于 11/16 退役）。
- **知识库安全**：上传文件先做恶意软件扫描（Cloudmersive、Scanii、OPSWAT MetaDefender、自定义端点），按知识库配置策略，扫描失败默认阻断。
- **Agent 体验**：Chatflow 里 Agent v2 工具调用实时可见；Personal Access Token 可限定 workspace/资源范围，`OPENAPI_ENABLED` 默认改为 true；GitHub 知识源支持树状选择。
- **工程侧**：`shared.env` 退役、public URL 配置拆分、新增 `human_input_delivery` / `human_input_contact_sync` Celery 队列、6 个 DB migration，升级需按指南执行。
- 🔗 https://github.com/langgenius/dify/releases/tag/1.20.0

📌 **FastGPT — 无新版本，最新仍为 v4.17.4（2026-11-05）**
- 已连续 **18 天**无新版；当前基线仍是 11 月初的 v4.17.4（免登录分享鉴权、工作流工具运行时被过滤、JSON Schema 不规范、分页重复请求等修复）。
- 观察：Dify 这周把 HITL / 可观测 / 文件安全做成平台能力，FastGPT 仍在消化 4.17 的商业化与配额改造，两家发布节奏差正在拉大。
- 🔗 https://github.com/labring/FastGPT/releases/tag/v4.17.4

---

## 【GitHub Trending AI 类 · 本周】

💻 **dream-num/univer** ⭐31,263 | ⬆️ +6,436 | 可嵌入的 AI Office SDK：编辑、计算、协作、文件处理，面向人和 Agent
💻 **mvanhorn/last30days-skill** ⭐72,705 | ⬆️ +4,731 | 跨 Reddit/X/YouTube/HN/Polymarket 的研究型 Agent Skill，输出有出处的综述
💻 **kajisho5/ffmpeg-skill** ⭐9,712 | ⬆️ +3,748 | 给 coding agent 的本地视频编辑：42 个 FFmpeg 工具 + MCP server
💻 **alibaba/open-code-review** ⭐55,413 | ⬆️ +3,700 | 阿里大规模验证的代码评审：确定性流水线 + LLM Agent，行级评论
💻 **meta/astryx** ⭐32,219 | ⬆️ +3,626 | 完全可定制、agent ready 的开源设计系统
💻 **ag-ui-protocol/ag-ui** ⭐21,189 | ⬆️ +3,620 | AG-UI：把 Agent 接进前端应用的交互协议
💻 **GoogleChrome/modern-web-guidance-src** ⭐10,205 | ⬆️ +3,575 | 让 coding agent 跟上前端最佳实践的技能库
💻 **backnotprop/plannotator** ⭐14,427 | ⬆️ +2,815 | Agent 协作工作台：塑形、决策、计划、标注、Review、一键回灌
💻 **google-labs-code/stitch-skills** ⭐11,914 | ⬆️ +2,683 | 面向 Stitch MCP server 的 Agent Skills 库，遵循 Agent Skills 开放标准
💻 **tradermonty/claude-trading-skills** ⭐7,790 | ⬆️ +2,616 | 给股票投资者的 Claude Code 技能：行情、技术图表、经济日历、选股
💻 **ChromeDevTools/chrome-devtools-mcp** ⭐58,840 | ⬆️ +2,268 | 把 Chrome DevTools 暴露给 coding agent 的 MCP server

> 趋势：①**Skills 已从「提示词」变成「可分发的工程资产」**，且开始按行业垂直化（金融、视频、前端）；②**MCP 是默认连接层**，DevTools、FFmpeg、Stitch 都在用 MCP 暴露能力；③**Agent 前端交互协议**（AG-UI）与**人环工具**（plannotator）同时升温，说明「可控地协作」比「全自动」更受关注。

---

## 【前沿论文速览 · arXiv cs.AI】

📄 **How Much Should an Agent Remember?**（2611.26361）— Agent 记忆不是越多越好，最优量取决于模型：DeepSeek-V3.2 用满 191 条 guideline 提升 +9.5 分，而 gpt-oss-120b 用约 29 条子集（55.4%）反而优于全量 199 条（51.2%）
📄 **Context as a Resource**（2611.26346）— 提出 ClonAct 无路由上下文虚拟化：真实冲突合并从 33.3% 提到 63.3%，prompt token 少 45.9%，避免小模型 router 崩溃
📄 **Seer: Guiding Small Deep-Research Agents with Shared Decision Models**（2611.26423）— 用共享的工具响应模拟器 + 价值估计器给本地小模型做推理时指导，Qwen3.5-4B 在 GAIA 上从 13.6% 提到 41.7%
📄 **Generalist Meets Specialists**（2611.25868）— StarTV-Agent 做持久化工具编排与工作流复用，三个基准最高 +8.0%，token 消耗最多 -52.1%
📄 **Validation-driven Deployment of LLM Inference Platforms**（2611.25905）— Agent 负载上线验证：trace 回放能稳定复现每会话负载（P95 1.18x）， live 重跑则达 4.98x；MoE 模型在捕获负载上只跑到约 60% 吞吐
📄 **The Price of an Explanation**（2611.25896）— 要求模型交付可验证程序，ARC-AGI-2 从 77% 降到 57%；瓶颈不是找解释，而是找能泛化的解释；对已采样程序做短进化搜索可低成本补回 +9.2 题
📄 **TwinLab-Bench**（2611.26248）— 用真实实验室的「数字孪生」评 AI 科学家，52 个任务、100+ 实验动作；最强模型 Claude Fable 5.2 平均仅 45.0 分

> 趋势：①**记忆/上下文的「量」要让位于「选」**，按模型能力做子集路由比全量塞入更有效；②**工具编排开始强调复用与成本**，不是每步都重新规划；③**评测正在从静态 benchmark 转向真实环境与可验证交付**。

---

## 【Seaf 机会点】

💡 **1｜把 HITL 从「发布审核」延伸到「运行时审批」**
Dify 1.20 把人工审批做成了完整链路：IM 卡片、共享联系人、通知模板、验证表单、投递记录。Seaf 已有 MCP/Skill 的发布-审核流程，建议直接复用这套交互：高风险工具调用（写操作、资金、外发、删除）在执行前推送企业微信/飞书/钉钉卡片，审批人可在卡片内通过、拒绝或补充参数，审批结果写回执行链与日志回放。差异化在于 Seaf 的三平台架构——可以把「谁能审批哪类工具」放进管理平台统一做策略，而不是让每个应用自己配。

💡 **2｜做 MCP 工具治理层：Tool Retrieval + 权限过滤 + Schema 懒加载**
Gemini 本周的 Tool Retrieval 说明「几百个工具」已经是常态：`defer_loading` 只加载当前任务需要的 schema，还支持远程 MCP server 整包按需加载。Seaf 的 MCP 网关建议补三件事：①工具/服务器级索引与语义检索；②按用户/空间/角色做工具可见性过滤，且过滤发生在检索前而不是调用时；③schema 懒加载并对 prefix cache 友好。这样既降 token 与延迟，也把「工具治理」做成企业卖点。

💡 **3｜用「标准可观测 + 内容安全」补齐企业 POC 的合规清单**
Dify 这周的两张牌——OTel 任意 collector 导出、知识库上传恶意文件扫描——都是企业采购会逐条勾选的项。Seaf 已有调用日志、日志回放、Langfuse 执行链，建议：①增加标准 OTLP 导出，避免被单一 vendor 绑定；②知识库接入文件扫描（可先做 ClamAV + 自定义 HTTP 端点，策略按知识库配置）；③把扫描、审批、导出都写进审计日志。这两项不追求技术领先，但能显著减少 POC 卡点。

---

*数据来源：GitHub Releases（Dify v1.20.0 / FastGPT v4.17.4，GitHub API 校验发布时间）/ GitHub Trending weekly / arXiv cs.AI recent（2026-11-23 批次）/ OpenAI Newsroom / Google Blog / Anthropic Newsroom / DeepSeek API Docs / Kimi 研究博客 / 字节 Seed / Qwen GitHub | 2026-11-23*
