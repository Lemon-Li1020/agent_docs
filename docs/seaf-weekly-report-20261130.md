# 🌐 Seaf 竞品周报 | 2026-11-30（第 49 期）

> 统计周期：2026-11-24 ~ 2026-11-30 ｜ 关注：ToC 智能体助手 / ToB 智能体工厂 / GitHub & arXiv 前沿

---

## 【ToC 智能体助手】

📌 **豆包（字节跳动）** — 桌面端「豆包工作」主打任务拆解、操控本地/云端电脑、搭建并部署网页应用、定时执行；Seedance 2.0 视频生成模型已全面接入豆包并开放免费使用，AI 办公助手形态进一步落地。

📌 **通义千问（阿里）** — Qwen4-Max 正式版（11/16 发布，2.4T 总参 / 71B 激活、1M 上下文）继续向千问办公、Qoder 等入口渗透；本周官方辟谣「周昊离职」传闻并表示将起诉相关自媒体。

📌 **Kimi（月之暗面）** — 11/28 上线 **Kimi K3.1 Pro**，官方定位为编程与智能体任务全面升级：复杂编程项目、3D 模型构建、深度金融研究，API 侧提供 1M Token 上下文、多模态理解与 Tool Calling。

📌 **DeepSeek** — 本周无新模型发布；延续 11/13 开放的全套应用 API（联网搜索、深度思考搜索、文件输入、URL 读取、语音），`deepseek-flash` 继续以「性能-成本帕累托」为主打。

📌 **ChatGPT / OpenAI** — 11/24 展示 GPT-6 模型的蛋白结构/序列设计能力（5 个靶点出现结合证据）；Codex + Astra 协助业余天文学家在 Kepler/TESS 公开数据中寻找系外行星；11/23 与 Cisco 开源 Linux 运行时 **Shirudo**，用于补丁滚动期间保护运行系统。

📌 **Claude / Anthropic** — 11/25 披露将 Messages API 迁移至 Rust；11/27 曝出内部工具 **Claude Ship**，三个月内 PR 合并量翻倍、回滚比例下降超 40%。

📌 **Gemini / Google** — 11/24 发起 **Humanity's First Exam**（544 条提示，测试 LLM 可靠性）并配套 Kaggle 黑客松；Gemini 4 Neon 的开发者案例与 Golden State 球队合作同步落地。

---

## 【ToB 智能体工厂】

📌 **Dify — v1.20.0（11/18，本周无新 Release）**
- **New HITL**：把人工审批接入邮箱与 IM（Slack / 飞书 / Teams / 钉钉 / 企业微信），支持共享联系人、通知模板、卡片/表单审批与投递记录，默认开启。
- **OpenTelemetry 导出**：应用与 Agent 执行链可导出到任意 OTel Collector；同时适配 Langfuse v4 与新版 Cloud ingestion。
- **知识库文件安全扫描**：上传即扫描恶意文件（Cloudmersive / Scanii / OPSWAT / 自定义端点），覆盖经典知识库、RAG Pipeline 本地文件与 Agent 知识库上传。
- **Agent v2 in Chatflow**：Chatflow 中可实时看到 Agent 调用了哪些工具及入参/返回；新增个人访问令牌（PAT）供脚本/CI 调用 OpenAPI。
- 其他：插件守护进程升级至 0.6.15-local。

🔗 https://github.com/langgenius/dify/releases/tag/1.20.0

📌 **FastGPT — v4.17.6（11/26）＋ v4.17.5（11/23）**
- **MCP 代理与 SSRF 加固**：修复配置 HTTP(S)_PROXY 时 MCP 服务无法连接的问题；固定已校验 IP，防止代理侧重新解析域名绕过 SSRF 防护，并完善超时、取消与资源清理。
- **企业微信 SSO**：修复未开启 `sso.autoLogin` 时误跳转非企微 SSO；自动跳转改由 `sso.autoLogin` + `WECOM_LOGIN_AUTO_REDIRECT` 组合控制。
- **知识库同步**：修复 API 知识库部分目录同步时，接入方不支持查询目录详情导致已导入目录/文件被误删。
- **安全修复（v4.17.5）**：对话 HTML 新标签页预览隔离、应用/知识库/技能/知识库集合根目录移动权限校验遗漏。
- **插件与工具**：修复插件重跑后输入字段残留旧值；工作流工具运行期被错误过滤、工具参数 JSON Schema 不规范导致模型请求失败。

🔗 https://github.com/labring/FastGPT/releases/tag/v4.17.6

---

## 【GitHub Trending AI 类（本周）】

💻 **mvanhorn/last30days-skill** ⭐ 77,466 ｜ ⬆️ +4,898
跨 Reddit / X / YouTube / HN / Polymarket / Web 做主题研究并合成有据可查的摘要，Agent Skill 形态继续霸榜。

💻 **kajisho5/ffmpeg-skill** ⭐ 12,653 ｜ ⬆️ +3,016
面向编码 Agent 的本地视频编辑 Skill：42 个 FFmpeg 工具 + 机器可读契约 + MCP Server，无需云与 API Key。

💻 **google-labs-code/stitch-skills** ⭐ 14,289 ｜ ⬆️ +2,387
适配 Stitch MCP Server 的 Agent Skills 库，遵循 Agent Skills 开放标准，兼容 Antigravity / Gemini CLI / Claude Code / Cursor。

💻 **n8n-io/nod** ⭐ 5,248 ｜ ⬆️ +2,065
n8n 出品的开源个人 Agent，拥有自己的「电脑」，可追发票、准备通话、取消订阅，行动前询问，本地运行、自选模型。

💻 **alibaba/open-code-review** ⭐ 57,237 ｜ ⬆️ +1,958
阿里规模化实战的混合架构代码审查：确定性流水线 + LLM Agent，行级精确评论，内置 NPE/线程安全/XSS/SQL 注入规则集。

💻 **backnotprop/plannotator** ⭐ 15,696 ｜ ⬆️ +1,370
与 Agent 保持同步的工作空间：规划、决策、标注、Review 代码，一键把反馈发回 Agent 并共享给团队。

💻 **ag-ui-protocol/ag-ui** ⭐ 22,165 ｜ ⬆️ +1,035
AG-UI：Agent-User Interaction Protocol，把 Agent 接入前端应用，Agent 前端交互协议化趋势明显。

💻 **ChromeDevTools/chrome-devtools-mcp** ⭐ 59,826 ｜ ⬆️ +1,061
把 Chrome DevTools 交给编码 Agent，浏览器调试/自动化成为 Agent 工具链标配。

💻 **obsidianmd/obsidian-skills** ⭐ 55,038 ｜ ⬆️ +1,465
教 Agent 使用 Obsidian 与开放格式（Markdown / Bases / JSON Canvas），知识管理场景 Skill 化。

---

## 【arXiv 前沿（cs.AI / Agent / MCP）】

📄 **The Detour Is the Danger: Preserving Security During LLM Agent Recovery**（arXiv:2611.33605，11/25）
提出「工作流安全降级」：Agent 失败后自主重规划可能保住任务功能、却丢掉原有安全约束；在 MCP/Skill 环境注入故障评测 7 个 LLM，并给出 ARGUS 义务保持恢复框架。

📄 **Connecting AI Agents to Live Discrete Element Simulations via MCP**（arXiv:2611.33926，11/25）
用 MCP Server 让通用 Agent 在仿真运行中读取/修改/停止离散元模型，人在控制台操作、Agent 同步感知；开源 itasca-mcp 与 yade-mcp。

📄 **LimoBench: How Street Smart Are Large Language Models?**（arXiv:2611.31682，11/23）
街道级空间查询基准（82 条查询、7 类空间操作）；无工具时 GPT-6 Luna 仅 3.1% 准确率，经 MCP 接入 PostGIS 工具后升至 99.3%，量化了 MCP grounding 的价值。

📄 **How Much Do Coding Agents Over-Edit, and Why?**（arXiv:2611.34875，11/25）
用 Delta Residue Attribution 回放 7,660 条 Copilot CLI 轨迹：Agent patch 确实更大，但多出的多为测试/文档；SWE-bench Verified 上 11% 代码单元仍属多余，建议基准同时报告「代码必要性」。

---

## 【Seaf 机会点】

💡 **1. MCP 出站安全要产品化**
FastGPT v4.17.6 把 MCP 代理的 SSRF、DNS 重绑定与 IP 固定做成修复重点；arXiv ARGUS 又指出 Agent 恢复过程会「降级安全」。Seaf 的 MCP 发布/审核流程可直接补上「域名白名单 + 出站代理 + 恢复期安全义务保持」，把安全审核从上线前延伸到运行时。

💡 **2. 审批与可观测性对标 Dify 1.20**
Dify 把 HITL 审批推进到飞书/钉钉/企微/Teams/Slack，并支持 OTel 全量导出。Seaf 已有日志回放 + Langfuse 执行链，下一步应补齐「IM 内审批卡片 + OTel Collector 导出 + 投递记录」，这是企业侧最易感知的差异化。

💡 **3. Skill / MCP 市场进入「安装即用」竞争**
本周 Trending 被 Agent Skills（last30days、stitch-skills、ffmpeg-skill、obsidian-skills）与 MCP Server（chrome-devtools-mcp）占据，AG-UI 又把 Agent 前端交互协议化。Seaf 应把 Skill/MCP 上架、审核、一键安装、版本回滚做成闭环，并提供 AG-UI 兼容的用户侧嵌入方式，避免只做「能发布」而做不到「易消费」。

---

*数据来源：GitHub Releases / GitHub Trending / arXiv cs.AI / OpenAI News / Google Blog / Anthropic News / IT之家 / 雷锋网 | 2026-11-30*