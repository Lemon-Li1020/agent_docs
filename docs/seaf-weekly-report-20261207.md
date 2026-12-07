# 🌐 Seaf 竞品周报 | 2026-12-07（第 50 期）

> 统计周期：2026-12-01 ~ 2026-12-07 ｜ 关注：ToC 智能体助手 / ToB 智能体工厂 / GitHub & arXiv 前沿

---

## 【ToC 智能体助手】

📌 **豆包（字节跳动）** — Seedance 2.5 在火山引擎上线并接入豆包/即梦：单条视频最长 30 秒、原生音频直出（自带声音），从「生成片段」走向「一次成片」；豆包端继续以「工作」场景（PPT、文档表格、定时任务、文件整理）为拉新主入口。

📌 **通义千问（阿里）** — 阿里云百炼本周上线 **Qwen-Audio-3.1-TTS-Flash** 实时语音合成模型（多语言/方言、指令遵循 + 细粒度标签控制），语音链路补齐「低延迟 + 可控情感」；千问 App 侧同步强化深度思考、AI 生图、文档与代码场景。

📌 **Kimi（月之暗面）** — 本周重点仍是 **K3.1 Pro** 的放量与场景渗透：2.8 万亿参数、1M Token 上下文、多模态理解与 Tool Calling，官方主打复杂编程项目、3D 模型构建与深度金融研究。

📌 **DeepSeek** — 本周无新模型发布；延续 **DeepSeek-V4 / V4-Pro** 服务（缓存命中 0.025 元、未命中 3 元、输出 6 元每百万 tokens），差异化卖点是自动缓存与「Harness 插件化」扩展形态。

📌 **ChatGPT / OpenAI** — 本周最大动作是 **dots 向更多用户开放**：dots 是可长期驻留、主动干活的个人 Agent（跨邮件/Slack/Teams/日历持续跟踪承诺与账单、发现降价自动申请退款、会前准备好提案与 Demo，关键动作前先征求同意）；12/1 与 AWS 在 re:Invent 扩大合作；12/2 与 Salesforce 扩大合作，把 Salesforce 工作流接进 ChatGPT 与 dots；12/3 发布《How we measure alignment》；12/4 向加州州与地方政府开放 ChatGPT Enterprise。

📌 **Claude / Anthropic** — 12/5 与 OpenAI 联合发布**密码学进展声明**（指出部分在线密码学实现存在弱点、支持加速迁移到 NIST 后量子标准）；同时把 **Agent Skills** 规范捐赠给 Agentic AI Foundation，抢占 Agent 技能标准的话语权。

📌 **Gemini / Google** — 12/3 Gemini API 支持**对话中途指令（mid-conversation instructions）**，可在多轮会话里动态改变角色/约束而不必重开上下文；11/30 官方发文《How agents are reshaping software engineering》，把 Agent 定位为工程流程重构而非补全工具。

---

## 【ToB 智能体工厂】

📌 **Dify — 本周无新 Release，v1.20.0（11/18）仍为最新稳定版**
- 本周无版本更新，社区讨论集中在 1.20 引入的 **HITL 审批（邮箱 + Slack/飞书/Teams/钉钉/企微）**、**OpenTelemetry 全量导出**、**知识库上传恶意文件扫描**与 **Agent v2 in Chatflow 实时工具调用可视化**。
- 观察点：Dify 已连续三周走「企业可控性」路线（审批、可观测、安全），功能密度下降但落地深度提升。

🔗 https://github.com/langgenius/dify/releases/tag/1.20.0

📌 **FastGPT — v4.18.0（12/5）＋ v4.17.7（12/4），本周最重的一次架构升级**
- **工作流原生 MCP / HTTP 工具节点**：无需先建独立工具应用，工作流内直接配置 MCP 与 HTTP 工具集，支持子工具描述、鉴权与逐个调试，运行时读取远端最新工具定义。
- **Skill 包与沙盒打通**：支持发布任意目录层级的 `SKILL.md`，一个包可含多个技能；调试对话可上传任意类型文件并同步写入沙盒 `user_files`。
- **Agent 组合化**：工作流 Agent 节点可作为工具被其他 Agent 调用，独立 ChatAgent 可作为子应用被引用并支持传文件与交互续跑。
- **多模态闭环**：FastAgent 开启视觉后，可把 MCP/HTTP/工作流工具与沙盒返回的图片带入下一轮推理（每次最多 4 张）。
- **检索层大改**：新增可选 MongoDB 向量库；PG / OceanBase / SeekDB / openGauss / MongoDB 增加原生全文检索；PG 与 openGauss 支持按知识库粒度的局部 HNSW 索引（>1 万条才建，<5000 条自动回收）。
- **破坏性变更**：`config.json` 移除改为后台「系统配置」；沙盒统一升级为 OpenSandbox，下线 sealosdevbox 与 piAgent 引擎，统一用 fastAgent；默认模板切 RustFS + MongoDB 8.3.17 / PG 18，不支持与 4.17.x 混跑。

🔗 https://github.com/labring/FastGPT/releases/tag/v4.18.0

---

## 【GitHub Trending AI 类（本周）】

💻 **obra/superpowers** ⭐ 333,905 ｜ ⬆️ +5,642
Agentic Skills 框架与软件开发方法论：把「技能 + 流程」固化成可复用资产，长期霸榜说明 Skill 工程化已成共识。

💻 **stablyai/orca** ⭐ 160,167 ｜ ⬆️ +15,240
本周增速第一：用你自己的订阅（Claude Code / Codex / Grok 等）编排一支 Bot 舰队，桌面 + 移动 + 远程运行时三端统一。

💻 **VoltAgent/awesome-design-md** ⭐ 135,777 ｜ ⬆️ +5,939
品牌设计系统的 `DESIGN.md` 集合，丢进项目让编码 Agent 直接产出风格一致的 UI——「给 Agent 写规范」正在替代「给 Agent 写提示词」。

💻 **mvanhorn/last30days-skill** ⭐ 81,447 ｜ ⬆️ +4,233
跨 Reddit / X / YouTube / TikTok / HN / Polymarket 等 15+ 源做主题研究并合成带引用的摘要，Agent Skill 形态的深度搜索。

💻 **p-e-w/heretic** ⭐ 46,028 ｜ ⬆️ +2,057
免训练的模型行为改造：去除审查、抑制套话、降低谄媚——「后训练之外的行为调控」成为独立赛道。

💻 **elementalsouls/Claude-BugHunter** ⭐ 35,902 ｜ ⬆️ +7,983
面向外部红队/漏洞挖掘的 Claude Code 技能包：85 个技能、16 个 slash 命令、681 条已披露报告模式，覆盖 24 类漏洞与企业身份/基础设施攻击矩阵。

💻 **zhouxiaoka/autoclip** ⭐ 22,641 ｜ ⬆️ +4,162
开源版 OpusClip：本地优先的长视频自动切片 + 字幕封面文案，自带 MCP Server，适配抖音/小红书/TikTok/Reels/Shorts。

💻 **thesysdev/openui** ⭐ 19,284 ｜ ⬆️ +3,232
生成式 UI 的开放标准：让 Agent 直接输出可交互界面而非纯文本，Agent 前端交互协议化的又一信号。

💻 **google-labs-code/stitch-skills** ⭐ 16,966 ｜ ⬆️ +2,853
适配 Stitch MCP Server 的 Agent Skills 库，遵循 Agent Skills 开放标准，兼容 Antigravity / Gemini CLI / Claude Code / Cursor。

---

## 【arXiv 前沿（cs.AI / Agent / MCP）】

📄 **FireAnt: Efficient on-device agentic phone control**（arXiv:2612.06285）
把「手机 Agent 效率」从只优化策略模型，扩展到整个系统：端侧小模型 + 结构化动作空间，减少对截图与大型 VLM 的依赖，让手机端 Agent 可离线、低成本运行。

📄 **Waiting for Gödel: Do Self-Improving Agents Improve at Improving?**（arXiv:2612.06167）
区分自我改进中的「编辑者」与「被修改目标」两种角色，指出看基准分数加速会误判 RSI；用同一目标对比初始 Agent 与自我修改后的 Agent 作为编辑者的能力，给出更严谨的递归自我改进度量。

📄 **HarnessTax: How Much Does the Harness Matter for Coding Agents?**（arXiv:2612.05657）
首个系统性研究：8 个模型 × 3 套生产级 harness（Claude Code / Codex / Pi）× 4 个基准（SWE-bench Lite、Terminal-Bench 2.0/4.0、Terminal-Bench Science）。结论是——同一模型换 harness 对成功率影响很小，但对成本影响很大，这部分额外成本被命名为 **harness tax**。

📄 **CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows**（arXiv:2612.06015）
端到端机械工程 Agent 基准：闭集重建 + 开放式结构设计优化，任务提供带 3D 渲染与求解器的交互沙盒，由独立的规则化验证器校验真实尺度几何与未公开载荷工况，替代「模型当裁判」。

---

## 【Seaf 机会点】

💡 **1. 把 Skill / MCP 升格为工作流「一等公民」**
FastGPT v4.18 允许在工作流内直接建 MCP 与 HTTP 工具节点、运行时拉取远端最新工具定义、逐工具鉴权与调试，并支持多技能 `SKILL.md` 发布进沙盒；Trending 榜也被 Agent Skills 与 MCP Server 占据。Seaf 若仍要求「先建工具应用 → 再在工作流引用」，会在组合效率上落后。建议：工作流内联工具节点 + 远端工具定义热更新 + Skill 版本回滚 + 一键安装进沙盒。

💡 **2. 补「常驻型 Agent」能力，别只做会话型**
OpenAI dots 的核心不是更强模型，而是**长期驻留 + 主动触发 + 关键动作前审批**（盯账单、盯降价、盯承诺、晨间简报）。Seaf 现有能力偏「用户发起 → 单次执行」。建议把定时/事件触发、跨源状态跟踪、审批闸门做成平台级原语，让 ToC 侧也能交付「会自己找活干」的智能体，而不是对话框。

💡 **3. 评测体系加入「harness tax」维度**
HarnessTax 证明：同一模型换 harness，成功率变化有限但成本差异显著。Seaf 的 Agent 评测与模型路由应把「模型 × harness」当作组合来评，输出「成功率-单任务成本」双指标曲线，并在控制台做成本归因（上下文膨胀、工具重试、沙盒开销）。这既是差异化卖点，也能直接回答企业客户最关心的「为什么这么贵」。

---

*数据来源：GitHub Releases / GitHub Trending / arXiv cs.AI / OpenAI News / Google Blog / Anthropic News / 阿里云百炼 / 火山引擎 | 2026-12-07*
