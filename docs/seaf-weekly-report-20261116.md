🌐 Seaf 竞品周报 | 2026-11-16（第 47 期）

> 本期聚焦：ToC 侧竞争从「模型能力」转向「Agent 能不能替用户把事办完」——OpenAI 用 ChatGPT Wallet 把 Agent 拉到支付环节，并同步发布商务接入规范（Web Bot Auth / WebMCP）；ToB 侧 Dify 与 FastGPT 本周均无新版本发布，进入 11 月初版本后的消化期，社区热度转向 Skills 生态与 Agent 专用基础设施。arXiv 侧「Agent 记忆 / 技能路由 / 写操作安全」三条线同时升温。

---

## 【ToC 智能体助手】

📌 **ChatGPT（OpenAI）— 本周最重磅：Agent 支付落地**
- **11/13 ChatGPT Wallet**：宣称是「第一个让 Agent 代付但不接触用户真实卡号」的钱包。用户一次绑卡、每笔购买用 Face ID / 指纹确认，支付网络下发替代卡号的 payment token，商家/Agent 都拿不到真实卡信息，同时保留原有卡权益与争议处理。首发与 American Express / Mastercard / Visa 合作，仅限美国 ChatGPT Pro（18+）在 dots 中使用，属限量灰度。
- **配套商务规范**：同期发布 Commerce Partner Playbook —— 商家需 ①在 ChatGPT 认领企业并上传商品 feed ②让 CDN/WAF 识别 Web Bot Auth 签名请求、别误拦 Agent ③与支付/风控方对齐「Agent 发起的合法交易」④可开发插件，**或直接在站点加 WebMCP tools** 让 Agent 查库存/管购物车。
- **11/10 Businesses in ChatGPT**（企业认领入口上线）、**11/9 ChatGPT Enterprise 上架 AWS Marketplace**（采购路径渠道化）。
- 观察：Agent 商业化第一次出现「协议层」动作（Web Bot Auth + WebMCP + payment token 三件套），这比功能本身更值得跟踪。

📌 **Claude（Anthropic）** — 据机器之心 Week 46 会员通讯，本周发布同底模双版本 **Claude Fable 5.2 与 Mythos 5.2**（一条底座、两个产品人格/档位），延续「同底模多版本」的产品切分策略。⚠️ 官方原文本期未取到，待下周核实细节与定价。

📌 **Gemini / Google DeepMind** — 同一来源显示 DeepMind 接连发布 **Robotics 2.5、Decision 1、Hydrogen** 三款模型：机器人操作、决策、以及（据命名推测）面向能效/科学计算的模型线。⚠️ 同上，细节待官方渠道确认。

📌 **DeepSeek（深度求索）** — 无新版本，主线仍是 **DeepSeek-V4.1-Flash-1017**（承接 deepseek-flash，旧 v4-flash / v4-flash-vision-exp 已退役，按 Flash 价计费）；**DeepSeek Harness** 仍处开发者预览，官方持续引导 Claude Code / Copilot / OpenCode 把 DeepSeek 当后端模型用 ——「做 Agent 的模型供应商」定位稳定。

📌 **Kimi（月之暗面）** — 研究博客最新仍是 **Kimi K3.1 Pro（2026-10-24）**，本周无新模型/新论文；上期发布的 Hosted Agents 仍是其当前主打差异点。

📌 **通义千问（阿里 / 百炼）** — 官方博客本期无新增（仍为 Qwen3Guard、Qwen-Image-Edit/GSPO 等存量条目），百炼产品动态页无可解析更新；维持「模型货架 + 安全护栏」组合，无 Agent 平台层动作。

📌 **豆包（字节 / 火山方舟）** — 本期公开渠道未捕获版本更新（Seed 博客与方舟模型清单均无新增可解析条目），建议下周继续盯方舟的 doubao-seed 系列版本号。

---

## 【ToB 智能体工厂】

📌 **Dify — 无新版本，最新仍为 v1.19.0（2026-11-04）｜本期补充上期未展开的部分**
- **difyctl 的 Skill 命令组（OpenAPI + CLI 双通道）**：`get skill`（按关键词/标签列）、`describe skill`（含 draft hash 与最新发布版本）、`get skill version`、`export skill`（导出草稿或指定发布版为 ZIP）、`import skill --files <dir>`、`publish skill`。**import 不自动发布**，覆盖已有 Skill 属破坏性操作，操作目录区分 read / write / destructive —— 这是「Skill 作为可版本化资产」的工程化底座。
- **Skill Hub 自动化** + Agent 配置文件多选并行上传（原子批量绑定、并发保存保留最新文件、Prompt 上传保持光标位置）；PDF 可直接内联预览、源码高亮预览、超长文本截断提示。
- **部署门槛提高**：Docker Compose 需 ≥ 2.35.0；tracing 队列拆分为 `ops_trace_v2`，滚动升级必须新旧消费者隔离；App 包格式统一 v2（旧 importer 可能拒收）。
- 🔗 https://github.com/langgenius/dify/releases/tag/1.19.0

📌 **FastGPT — 无新版本，最新为 v4.17.4（2026-11-05）｜上期版本仍是当前基线**
- v4.17.3（11-01）的核心增量：**商业版工作流辅助生成**（自然语言出方案 → 同一 Agent 连续搭建/校验/修复 → 交付候选版本，可断点续跑）、**Agent 沙盒系统级 + 团队级配额**（`AGENT_SANDBOX_MAX` / `AGENT_SANDBOX_MAX_PER_TEAM`，OpenSandbox 支持 CPU/内存超卖倍率）、**团队成员专属模型与渠道**、**Token 计价迁移到「每百万」单位**、MCP/外部渠道统一 QPM 限流。
- v4.17.4（11-05）以修复为主：免登录分享对话的鉴权/变量泄露问题、**工作流工具「编辑器能配、运行时被过滤」**、工具参数 JSON Schema 不规范导致模型请求失败、列表分页重复请求。
- 观察：FastGPT 把「辅助生成 + 沙盒配额 + 计费口径」一起做，说明其商业化（按量/按席位）已进入精细化阶段。
- 🔗 https://github.com/labring/FastGPT/releases/tag/v4.17.4

> 观察：两大开源工厂连续两周无新版，是少见的窗口期 —— 功能节奏让位于稳定性与商业化打磨（Dify 补 CLI/资产化、FastGPT 补计费/配额）。

---

## 【GitHub Trending AI 类 · 本周】

💻 **meta/astryx** ⭐28,855 | ⬆️ +13,501 | 完全可定制、**agent ready** 的开源设计系统 —— 本周增速第一，AI 生成 UI 的「设计约束层」
💻 **sherlock-project/sherlock** ⭐112,478 | ⬆️ +10,412 | 跨社交网络按用户名溯源（非 AI 原生，但被 Agent 情报类工作流大量调用）
💻 **milind-soni/OpenMausBot** ⭐23,395 | ⬆️ +5,463 | 开源 Grok Bot 替代品，给 Bot 配一台可操作的虚拟机
💻 **google/elephant-goldfish-model** ⭐19,760 | ⬆️ +5,060 | 用 Agent 设计与评审软件的 Google 开源插件 —— 大厂开始把「Agent 参与软件工程」做成标准件
💻 **we-promise/sure** ⭐15,710 | ⬆️ +4,556 | 「人人可用的个人财务应用」（Ruby），社区共建型项目
💻 **ZhuLinsen/daily_stock_analysis** ⭐72,502 | ⬆️ +4,548 | LLM 驱动的多市场股票分析：多源行情 + 实时新闻 + 决策看板 + 定时推送（零成本运行）
💻 **vercel-labs/agent-browser** ⭐51,618 | ⬆️ +4,217 | 面向 AI Agent 的浏览器自动化 CLI（Rust），Agent 基础设施常客
💻 **addyosmani/agent-skills** ⭐117,944 | ⬆️ +3,889 | 「生产级」编码 Agent 技能集，Skills 生态里 star 最高的工程实践库
💻 **anthropics/skills** | 官方 Agent Skills 公共仓库（持续在榜，未展示增量）
💻 **backnotprop/plannotator** ⭐11,827 | ⬆️ +1,719 | Agent 协作工作台：塑形、决策、计划、标注、Review、一键把反馈回灌给 Agent
💻 **google-deepmind/mujoco** ⭐18,071 | ⬆️ +1,922 | 通用物理仿真器，机器人/具身智能的底座

> 趋势：①**Skills 已成独立生态品类**（anthropics/skills、addyosmani/agent-skills 双双高位在榜），且从「写提示词」转向「可复用工程资产」；②**Agent 的物理与执行环境**（VM、浏览器、仿真器）持续升温；③**「人在环路」的工具化**（plannotator 的标注-回灌闭环）正在填补 Agent 自主性与可控性之间的缝。

---

## 【前沿论文速览 · arXiv cs.AI】

📄 **AgentSSL: Can MLE Agents Leverage Unlabeled Data?**（2611.17323）— 把半监督学习当作程序搜索问题；指出「程序选择」是瓶颈（按 Agent 自评指标选程序，性能最多掉 47%），并发布 ProgramSelectBench（16,977 个程序）
📄 **CapLite: Prompt-Injection Defense for SLM Agents**（2611.17115）—  Enforcement 类防御（CaMeL/Progent 等）依赖「让模型自己写安全策略」，在 1.7B–12B 小模型上普遍失守；CapLite 改为**从工具 Schema 推导策略 + 读工具结果前先提交写调用 + 写操作参数必须来自用户原话**，13,935 个被攻击 episode 零成功
📄 **Skill Adapter: Personalized Modification and Online Routing of General-Purpose Skills**（2611.17007）— 通用技能 + 用户本地 Adapter，路由 Agent 按子任务/执行进度在线选技能；三个基准平均提分 11.43pt，技能池扩到 1000 仍保持优势
📄 **Discovering Effective Agent Memory Designs through Program Evolution**（2611.17068）— 用程序进化搜「记忆程序」，比手工设计最高 +12% 准确率、服务成本仅 35%；两条可复用模式：保留原始对话作可检索证据 + 按查询意图组织证据
📄 **CoReMem: Cost-Internalizing Memory for Successive Coding Tasks**（2611.17316）— 把「写记忆/读记忆的成本」纳入记忆选择，ChainSWE 上 27B 模型解决率 21.0%→25.7%，步数 -17%、token -11%
📄 **From Delegation to Coordination: LEAD-RL**（2611.17041）— 多 Agent 深度研究里「按贡献分配信用」，BrowseComp 准确率 +2.49pt、关键路径成本 -24.5%
📄 **LiveGeo: Benchmarking Geographic Agents in Continuously Evolving Worlds**（2611.17267）— 世界会自己演化，Agent 必须验证「旧证据是否仍成立」；结论：静态表现强 ≠ 动态可靠
📄 **Actor, Judge, or Teacher? Decision Models in Long-Horizon Agents**（2611.17167）— 「差演员可以当好老师」：事后判分比事前行动更能揭示因果，JEV 作 teacher 把 1.5B 策略从 72.8% 拉到 82.9%
📄 **When Both Sides Adapt: Evaluating Interactive LLM Systems**（2611.17239）— 用户会因模型输出改变提问分布，离线基准与线上 A/B 度量的其实是两个量，可能给出相反的模型排序
📄 **Designing Institutions for Autonomous AI**（2611.17114）— 提出 7 条「AI 制度设计」原则，把治理从「对齐单个模型」推进到「设计 Agent 群体交互规则」

> 趋势：①**写操作安全**（CapLite 的 write integrity）比「过滤输入」更工程可落地；②**技能/记忆的在线路由与成本内化**取代「全量塞上下文」；③**评测的可靠性**本身成为研究热点（动态世界、用户自适应、事后判分）。

---

## 【Seaf 机会点】

💡 **1｜把「MCP 写操作」做成平台级安全策略，而不是交给 Agent 自觉**
CapLite 的结论对平台方极具参考价值：小模型写的安全策略基本不可信，真正有效的是**从工具 Schema 反推权限、在读取任何工具结果之前锁定写调用、写操作的关键参数（收款方/金额/对象/目的地）必须能在用户原话里找到出处**。Seaf 已有 MCP/Skill 发布-审核流程，建议在审核环节加三件套：①工具 Schema 必填「影响面」声明（读/写/资金/外发）②运行时写操作需参数溯源 ③高风险写操作默认二次确认。这既能直接回应企业客户对 Agent 越权调用 MCP 的顾虑，也是竞品目前没有的治理能力，且可与现有日志/回放模块打通做审计证据。

💡 **2｜抢「Agent 商务接入」的标准位：Web Bot Auth + WebMCP 的工具化封装**
OpenAI 本周把 Agent 支付拆成三件事：身份（Web Bot Auth 签名请求）、能力（站点用 WebMCP 暴露工具）、资金（payment token）。对 Seaf 最现实的切口是**中间那层**：企业客户的站点/内部系统要「被 Agent 安全调用」，缺的是把现有 API 一键包装成 MCP / WebMCP 工具、并带上身份与额度约束的能力。建议评估做一个「企业系统 → MCP 工具」的向导式接入（含鉴权模板、频率/额度、调用审计），把 Seaf 从「搭 Agent 的地方」推进到「企业 Agent 能力网关」。支付链路本身暂不建议碰，合规成本过高。

💡 **3｜用「资产包」吃掉 Dify/FastGPT 的迁移痛，趁两周发布空窗抢节奏**
Dify 已把 Workflow Tool 的底层工作流按绑定版本打进 .ifpkg（含传递依赖），FastGPT 这轮修复集中在「工具运行时被过滤 / JSON Schema 不规范 / 分页与鉴权」—— 都是**跨环境迁移后才暴露的运行期坑**。同时 Skills 生态（anthropics/skills、agent-skills）正在形成事实标准，Dify 已提供 `import/export skill` 的 CLI。建议 Seaf 做两件事：①把「应用包」升级为「资产包」（Agent + Skill + MCP 连接 + 知识库 + 模型/环境变量 + 版本锁，导入做依赖解析与冲突预检）②支持从 Dify/Claude Skills 目录**导入 Skill**，降低迁移摩擦。窗口期就在这两周 —— 两家都没发新版，谁先把「可搬运 + 可治理」讲清楚，谁在 Q4 的 POC 里占位。

---

*数据来源：GitHub Releases（Dify v1.19.0 / FastGPT v4.17.4，GitHub API 校验发布时间）/ GitHub Trending weekly / arXiv cs.AI recent（2026-11-12 批次）/ OpenAI Newsroom / DeepSeek API Docs / Kimi 研究博客 / 机器之心 Week 46 通讯 | 2026-11-16*
