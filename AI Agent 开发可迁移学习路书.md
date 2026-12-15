# AI Agent 开发可迁移学习路书（最终版）

> 版本：2026-12-15  
> 适用对象：传统程序员、应用开发者、技术负责人  
> 目标：按需把 AI 嵌入确定性系统，掌握可迁移的工程能力；不追求系统学完当前 Agent 框架生态。  
> 核心原则：可迁移能力优先；框架与协议可选；高确定性场景用 Workflow；Agent 只做受限组件；约束放在模型外面；学习期低成本。

## 0. 使用说明与图例

### 0.1 标识

- **[M] 可迁移**：不随 Agent 框架、协议、平台形态变化而报废的工程能力，优先学。
- **[S] 半迁移**：思想可迁移，但具体组件/API 易变，按需学。
- **[X] 易过时/可选**：框架 API、协议细节、低代码平台操作等，除非岗位需要，否则不系统学。

### 0.2 总路线

| 阶段 | 定位 | 核心产出 | 时间盒 | 建议 |
|---|---|---|---|---|
| 阶段 0 | 架构判断 | 能画出“确定性/LLM/人工”决策边界 | 1–2 天 | 必学 [M] |
| 阶段 1 | LLM 调用工程最小集 | 结构化输出 + 校验 + 重试 + 降级 + 预算 + 日志 | 1 周 | 必学 [M] |
| 阶段 2 | 确定性骨架 + 受限 AI 节点 | 状态机/DAG 掌舵，工具白名单、审批、审计、沙箱门控 | 2–3 周 | 必学 [M] |
| 阶段 3 | 检索与记忆最小闭环 | 权限过滤、引用溯源、拒答、召回评估、上下文约束固定 | 1 周 | 按需 [S] |
| 阶段 4 | 生产治理 | 可观测、评估 CI、成本熔断、变更管理、人机协同 | 2 周 | 按需深入 [M] |
| 阶段 5 | Agent 形态与框架 | 手搓一次 ReAct，理解框架替你做了什么 | 按需 | 可选 [X] |

### 0.3 资源获取方式

- GitHub 资源：用“GitHub 搜索：仓库名/关键词”获取，优先选单文件、可运行示例、最近仍有维护的项目。
- 官方文章/课程：直接搜索标题。
- 同一知识点并列多个教程时，**先跑通一个最小练习，再用第二个做对照**，不要全部通读。

---

## 1. 阶段 0：架构判断——Workflow 与 Agent 的边界

### 目标

能回答三个问题：

1. 下一步由代码决定，还是由 LLM 动态决定？
2. 哪些节点必须确定性，哪些节点可以交给 LLM，哪些写操作必须人工审批？
3. 如果“把 Agent 关进笼子”的成本高于收益，是否干脆不用 Agent？

### 知识点与并列教程

| 知识点 | 标识 | 并列教程/资源 | 最小练习/验收 | 易过时点 |
|---|---|---|---|---|
| 控制流归属：Workflow vs Agent | [M] | Anthropic 官方文章《Building effective agents》；`awesome-agent-tutorial` 第 1 章；`microsoft/ai-agents-for-beginners` 第 1–2 课；`datawhalechina/hello-agents` 基础认知部分 | 用自己的话解释：为什么“单次 LLM 调用”不是 Agent；为什么 Workflow 的路径由代码决定 | 某框架的 Agent 模式命名 |
| 决策权光谱：确定性优先 | [M] | `hello-agent-system` 架构与边界章节；`awesome-agent-tutorial` 第 1 章；Anthropic《Building effective agents》 | 拿一个现有业务流程，标出“必须确定性 / 可交给 LLM / 必须人工审批”三类节点 | 某低代码平台的“智能体”标签 |
| 笼子成本收益判断 | [M] | `hello-agent-system` 安全与可靠性章节；OpenAI 指南《Building governed AI agents》；`awesome-agent-tutorial` 治理相关章节 | 写出一个“不该用 Agent”的场景，并说明 Workflow 或规则引擎为什么更合适 | 某平台“全自主 Agent”宣传 |

### 阶段验收

- 能画出一张流程图：主流程由状态机/DAG 控制，LLM 只出现在局部节点。
- 能明确说出：高确定性场景为什么不能让自主规划 Agent 掌舵。

---

## 2. 阶段 1：LLM 调用工程最小集

### 目标

把 LLM 当成“不可靠的外部依赖”接入系统：有契约、有校验、有重试、有降级、有预算、有日志。

### 知识点与并列教程

| 知识点 | 标识 | 并列教程/资源 | 最小练习/验收 | 易过时点 |
|---|---|---|---|---|
| 适配层与依赖解耦 | [M] | 腾讯云文章《把大模型接入做成稳定边界：契约、适配器与可切换网关实践》；LiteLLM 官方文档；`agentprod`；`brix-protocol` | 定义 `ModelRequest/ModelResponse` 内部契约；业务代码不直接依赖某家 SDK；换模型只改适配器 | 某家 SDK 参数、某模型价格 |
| 结构化输出契约 + 校验 + 重试 + fallback | [M] | `ai-assert`；`llm-output-guard`；`outputguard`；Instructor（Pydantic + 重试）；`agentprod` | 封装 `invokeStructured(schema)`：调用 → 校验 → 失败带错误信息重试 → 仍失败走 fallback；记录 attempts | 某提示词模板、某 JSON 修复技巧 |
| 超时、重试退避、降级 | [M] | `tenacity` 文档；`agentprod` 的 `retry_call/retry_async`；`brix-protocol` 的 RetryGuard；LiteLLM fallback 文档 | 给调用加超时、指数退避 + jitter、最大重试次数；失败时走确定性 fallback | 某 SDK 异常类名 |
| 预算与步数熔断 | [M] | `brix-protocol` 的 `BudgetGuard` / `RateLimitGuard`；`iterion` 成本控制；`agentprod`；`maida-ai` 的 step_count 门禁示例 | 设置 `max_cost_usd`、最大步数、最大 token；超限直接熔断并记录原因 | 某平台配额面板 |
| 基础日志与成本记录 | [M] | Langfuse 官方文档；Arize Phoenix 官方文档；OpenTelemetry 文档；`agentlens-toolkit` | 记录请求、响应、延迟、token、错误、关联 ID；能按一次任务追踪完整调用链 | 某可观测平台 UI |

### 阶段验收

- 有一个可复用的 LLM 调用封装：换模型不改业务代码；结构化输出失败可重试；超预算会停。
- 能展示一次任务的调用日志：输入、输出、token、延迟、错误、fallback 路径。

---

## 3. 阶段 2：确定性骨架 + 受限 AI 节点

### 目标

主流程由代码/状态机/DAG 控制；LLM 只在局部节点拥有有限裁量权；工具调用有白名单、最小权限、审计、人工审批、沙箱门控。

### 知识点与并列教程

| 知识点 | 标识 | 并列教程/资源 | 最小练习/验收 | 易过时点 |
|---|---|---|---|---|
| 状态机 / DAG 编排 | [M] | `fsm-to-skill`；`iterion`；`ShadowQuill/langchain-langgraph-tutorial`；`llm-graph-kit`；`@ellyco/agentic`；LangGraph 官方文档 | 做一个工单/订单流程：主流程状态机控制，LLM 只做意图分类和字段抽取 | LangGraph 具体 API、某工作流 DSL |
| 状态持久化与恢复 | [M] | `hello-agent-system` 可靠性章节；LangGraph checkpoint 文档；Temporal 官方文档；`iterion` 会话/暂停能力 | 流程中途失败后可从 checkpoint 恢复；状态不只存在消息历史里 | 某框架 checkpoint 实现 |
| 幂等、补偿、回滚 | [M] | `hello-agent-system` 可靠性章节；Temporal 文档；工作流引擎补偿示例；`agentprod` | 写操作带幂等键；失败可补偿/回滚；重复执行不产生重复副作用 | 某工作流引擎 DSL |
| 工具白名单与最小权限 | [M] | `leash`；`agent-airlock`；`mcp-rbac-gateway`；`Certus`；NVIDIA OpenShell | 配置“读操作 allow、写操作 deny、关键写操作需审批”；工具调用前过策略检查 | MCP 协议细节、某网关实现 |
| 工具调用审计与参数级控制 | [M] | `mcp-rbac-gateway`；`Certus`；`Symbiont`；`agent-airlock` | 记录谁在什么任务里调用了什么工具、什么参数、结果如何；敏感参数脱敏 | 某审计平台 UI |
| 人工审批 / HITL | [M] | `Certus` 的 `requires_approval`；`iterion` HITL；LangGraph `interrupt`/HITL 文档；OpenAI《Building governed AI agents》 | 给 `charge_payment/transfer_funds` 这类高危动作加人工审批节点；未批准不执行 | 某框架 interrupt API |
| 不可信输入隔离与沙箱门控 | [M] | `agent-airlock`；`SentinelGate`；`agent-safety-box`；OpenAI 沙箱/隔离实践文章；NVIDIA OpenShell | 模型输出和外部数据不直接进高权限工具链；网络 deny-by-default；沙箱内执行 | 某护栏产品功能名 |
| 上下文约束固定（Pinning） | [M] | `agentium` 的 PinStore + compaction guard；`context-engineering-core` 的 `memory.pin`；`hermes-memlock`；`constraint-vault` | 长会话摘要压缩后，安全约束仍在；检测丢失 pin 并恢复 | 某记忆框架 API |

### 阶段验收

- 系统主流程不依赖 LLM 自觉：LLM 只在局部节点输出结构化结果，由代码校验后决定是否执行。
- 写操作有白名单、权限、幂等、审计、人工审批；越权调用在模型外被拦截。
- 长会话中安全约束不会被摘要压缩吃掉。

---

## 4. 阶段 3：检索与记忆最小闭环

### 目标

按需实现最小 RAG 与记忆：权限过滤先于检索、引用可溯源、证据不足可拒答、召回可评估、上下文有预算。

### 知识点与并列教程

| 知识点 | 标识 | 并列教程/资源 | 最小练习/验收 | 易过时点 |
|---|---|---|---|---|
| 数据契约与权限过滤 | [M] | `RAG Foundations`（GitHub 搜索 `NightLemon/about-llm`）；`reliable-rag`；`tracerag`；LlamaIndex 权限/元数据文档 | 检索前做权限过滤；文档带来源、版本、权限元数据；回答能指回来源 | 某向量库 API |
| 分块、召回与评估 | [M] | `reliable-rag` 的 RAGAS 离线评估；RAGAS 官方文档；`RAG Foundations` 的可手算 walkthrough；LlamaIndex evaluation 文档 | 准备 20 条评估问题，测召回率、引用准确性、拒答率；不靠“感觉搜得准” | embedding 模型选型、向量库参数 |
| 引用溯源与拒答 | [M] | `reliable-rag` 的 Grade/Verify/Trace；`tracerag`；`RAG Foundations` | 生成必须带可核对引用；引用无法指向不存在的来源；证据不足明确拒答 | 某生成模板 |
| 上下文预算与记忆策略 | [M] | `context-engineering-core`；`agentium`；`datawhalechina/hello-agents` Memory 章节；LangGraph memory 文档 | 长会话摘要不能吃掉安全约束；记忆读写有策略、过期和权限；关键约束 pinning | 某记忆框架产品 |
| 低成本本地闭环 | [S] | 腾讯云 RAG 低成本实践文章；Chroma 文档；Ollama 文档；`bge-small-zh` ONNX INT8 量化示例 | 4C8G 或现有电脑：Chroma/SQLite + 本地量化 embedding + 小模型兜底；不租 GPU、不买向量库服务 | 具体模型版本、硬件价格 |

### 阶段验收

- 能跑通一个最小 RAG：权限过滤 → 检索 → 重排/装箱 → 带引用生成 → 证据不足拒答。
- 有 20 条评估问题，能说清召回和引用是否达标。
- 学习期不依赖 GPU 和独立向量数据库集群。

---

## 5. 阶段 4：生产治理

### 目标

让系统可观测、可评估、可回归、可熔断、可变更管理。约束和治理是模型之外的独立层。

### 知识点与并列教程

| 知识点 | 标识 | 并列教程/资源 | 最小练习/验收 | 易过时点 |
|---|---|---|---|---|
| 可观测性：trace/span、工具链、成本 | [M] | Langfuse 文档；Arize Phoenix 文档；OpenTelemetry 文档；`AI-Agents-from-scratch` Tutorial 15；`agentlens-toolkit` | 给阶段 2 系统接 tracing：agent → tool → retrieval 嵌套 span；记录 token、延迟、成本；PII 脱敏 | 某平台 UI |
| 评估集与 CI 回归 | [M] | `model-evaluation-engineer-learning` 的 `mod-110-production-eval-regression`；`AI-Agents-from-scratch` Tutorial 15；Judgeval；AgentCompass；`regress-ai` | 10 条回归断言进 CI；改 prompt/换模型自动跑；确定性 grader 优先于 LLM judge | 某评估库指标实现 |
| 容量、限流、成本熔断 | [M] | `brix-protocol` BudgetGuard；`iterion` 成本控制；LiteLLM budgets；腾讯云适配层文章；`agentprod` | 限流、舱壁、缓存、小模型兜底、预算熔断；超限可降级 | 某平台配额 |
| 变更管理：prompt/配置版本化 | [M] | `model-evaluation-engineer-learning` 回归门禁；`agentlens-toolkit` 在变差 PR 上失败；`regress-ai`；OpenAI《Building governed AI agents》 | prompt/配置版本化、评审、灰度/影子流量；坏变更能被 CI 拦住 | 某 prompt 管理平台 |
| 人机协同与最终熔断 | [M] | OpenAI《Building governed AI agents》；`Certus` 审批；`hello-agent-system` 安全章节；确定性 Governor/熔断方案文章 | 高危动作人工审批；失控路径有独立于模型的熔断/关停；停止权不交给可能失控的一方 | 某低代码平台操作 |

### 阶段验收

- 能展示一次任务的完整 trace：每一步输入输出、工具调用、token、延迟、成本。
- 有评估集和 CI 门禁；改 prompt 或换模型能发现退化。
- 有预算熔断、限流、人工审批、独立关停路径。

---

## 6. 阶段 5：Agent 形态与框架（可选）

> 这一阶段 [X] 易过时成分最高。目的不是记住框架 API，而是验证阶段 2 的“状态机/DAG/门控”在具体框架里对应什么。

| 知识点 | 标识 | 并列教程/资源 | 最小练习/验收 | 易过时点 |
|---|---|---|---|---|
| 手搓一次 ReAct 循环 | [S] | `datawhalechina/hello-agents`；`agent-study`；`awesome-ai-agent-learning`；`microsoft/ai-agents-for-beginners` | 纯 Python 无框架写一个 ReAct 循环；能说出框架替你做了什么 | 某 ReAct 写法 |
| 图编排框架 | [X] | `ShadowQuill/langchain-langgraph-tutorial`；LangGraph 官方文档；`iterion`；`llm-graph-kit` | 用 StateGraph 实现“主流程确定性 + 局部 LLM 节点 + HITL + checkpoint” | LangGraph 具体 API |
| 工具协议 | [X] | MCP 官方文档；A2A 官方文档；`agent-study` 协议章；`datawhalechina/hello-agents` 协议章 | 能解释 MCP 解决什么问题；不必背 JSON-RPC 细节 | 协议版本细节 |
| 多 Agent 协作 | [X] | `microsoft/ai-agents-for-beginners` 多 Agent 设计模式；AutoGen 文档；LangGraph multi-agent 文档；`agent-study` | 只做概念对照；除非岗位需要，不系统学 | 多 Agent 框架生态 |
| Anthropic Skills / 上下文工程 | [S] | `anthropics/courses`；`datawhalechina/agent-skills-with-anthropic`；`context-engineering-core` | 理解 Skill、MCP、上下文工程的关系；不绑死 Claude Code 操作 | 某产品操作界面 |

---

## 7. 可迁移能力矩阵

| 可迁移能力 | 路书落点 | 最小练习 | 对应易过时内容 |
|---|---|---|---|
| 决策权边界判断 [M] | 阶段 0 | 画流程标确定性/LLM/人工节点 | 某框架 Agent 模式 |
| 适配层与依赖解耦 [M] | 阶段 1 | LLM 调用封装成可替换接口 | 某家 SDK 绑定 |
| 结构化输出契约与校验 [M] | 阶段 1 | schema 校验 + 重试 + fallback | 某提示词模板 |
| 超时/重试/降级/预算 [M] | 阶段 1、4 | 最大步数 + token/金额预算熔断 | 某平台配额面板 |
| 状态机/DAG/checkpoint [M] | 阶段 2 | 可恢复的工单流程 | LangGraph 具体 API |
| 幂等/补偿/回滚 [M] | 阶段 2 | 写操作幂等键 + 补偿 | 某工作流引擎 DSL |
| 工具白名单/最小权限/审计 [M] | 阶段 2 | 写操作审批 + 审计日志 | MCP 协议细节 |
| 不可信输入隔离/门控 [M] | 阶段 2、4 | 模型外门控拦截越权调用 | 某护栏产品 |
| 上下文约束固定 [M] | 阶段 2、3 | 长会话 pin 安全约束 | 某记忆框架 |
| 检索评估与引用溯源 [M] | 阶段 3 | 20 条问题测召回/引用/拒答 | 向量库 API、embedding 选型 |
| 可观测与成本指标 [M] | 阶段 4 | trace + token/延迟/成本记录 | 某平台 UI |
| 评估集与 CI 回归 [M] | 阶段 4 | 10 条断言进 CI | 某评估库指标实现 |
| 变更管理 [M] | 阶段 4 | prompt/配置版本化 + 评审 + 灰度 | 某 prompt 平台 |
| 人机协同与熔断关停 [M] | 阶段 2、4 | 审批节点 + 独立熔断 | 某低代码平台操作 |

---

## 8. 学习成本策略

### 8.1 Token 成本

- 学习期优先用免费额度：阿里云百炼新用户常见 7000 万 Token 额度；OpenRouter 有常设免费档；具体以平台当期规则为准。
- 学习期是“高频、小量、反复试错”，不是“持续运行的生产 Agent”；月度现金成本可压在几十元以内，甚至零。
- 真正出现“月烧几百上千”的是长会话、多步循环、无人值守的生产 Agent；那是生产预算，不是学习预算。

### 8.2 机器成本

- 阶段 0–2：现有电脑即可，不买 GPU。
- 阶段 3：4C8G 或现有电脑；Chroma/SQLite 嵌入式向量库；`bge-small-zh` ONNX INT8 在 CPU 推理；小模型本地兜底，复杂推理走云端 fallback。
- 阶段 4：才考虑自托管 Langfuse/Phoenix 等可观测组件；仍然不必为学习租 GPU。
- 原则：不要为“学习 Agent 开发”买机器；需要 GPU 时，通常已经进入生产或性能优化阶段。

### 8.3 资源使用策略

- 每个知识点最多选 2 个教程：一个主跑，一个对照。
- 优先单文件、可运行、最近有维护的示例。
- 不囤课、不追框架版本、不把低代码平台操作当核心知识。

---

## 9. 最小路径与避坑清单

### 9.1 大多数传统程序员的最小路径

1. 阶段 0：1–2 天，建立架构判断。
2. 阶段 1：1 周，封装可靠的 LLM 调用边界。
3. 阶段 2：2–3 周，做一次“确定性骨架 + 受限 AI 节点”的完整小系统。
4. 阶段 3 或阶段 4：按项目需要选一个深入；不必两个都系统学。
5. 阶段 5：跳过，或只在需要时查文档。

### 9.2 避坑清单

- 不要把提示词当强制约束；强制必须在模型外。
- 不要在高确定性场景让自主规划 Agent 掌舵。
- 不要为学习租 GPU、买向量数据库服务。
- 不要先学多 Agent、协议细节、低代码平台。
- 不要让业务代码绑死某家 SDK。
- 不要把教学代码直接部署生产。
- 不要只测“感觉还行”；至少要有小评估集和 CI 回归。
- 不要忽略长会话上下文压缩会吃掉安全约束。
- 不要用另一个 LLM 做唯一监督/熔断；停止权要独立。
- 不要追求“最自主”，要追求“最清楚不该做什么”。

---

## 10. 资源索引（搜索关键词）

### 官方/系统课程

- `microsoft/ai-agents-for-beginners`
- `datawhalechina/hello-agents`
- `hello-agent-system`
- `awesome-agent-tutorial`
- `agent-study`
- `awesome-ai-agent-learning`
- `ShadowQuill/langchain-langgraph-tutorial`
- `anthropics/courses`
- `datawhalechina/agent-skills-with-anthropic`
- Anthropic 官方文章《Building effective agents》
- OpenAI 指南《Building governed AI agents》

### 调用工程与结构化输出

- `ai-assert`
- `llm-output-guard`
- `outputguard`
- Instructor
- `brix-protocol`
- `agentprod`
- `tenacity`
- LiteLLM 文档
- 腾讯云文章《把大模型接入做成稳定边界：契约、适配器与可切换网关实践》

### 状态机、工具治理与安全

- `fsm-to-skill`
- `iterion`
- `llm-graph-kit`
- `@ellyco/agentic`
- `leash`
- `agent-airlock`
- `mcp-rbac-gateway`
- `Certus`
- `Symbiont`
- NVIDIA OpenShell
- `SentinelGate`
- `agent-safety-box`
- `agentium`
- `context-engineering-core`
- `hermes-memlock`
- `constraint-vault`

### RAG 与评估

- `RAG Foundations`（GitHub 搜索 `NightLemon/about-llm`）
- `reliable-rag`
- `tracerag`
- RAGAS
- `model-evaluation-engineer-learning`
- `AI-Agents-from-scratch`
- `agentlens-toolkit`
- `regress-ai`
- `maida-ai`
- Judgeval
- AgentCompass

### 可观测与平台

- Langfuse
- Arize Phoenix
- OpenTelemetry
- LangGraph 文档
- MCP 官方文档
- A2A 官方文档
- Temporal 文档
- Chroma 文档
- Ollama 文档

---

## 11. 最终验收：什么算“学到位”

- 能判断一个场景该用 Workflow 还是 Agent，并能说明理由。
- 能把 LLM 调用封装成可替换、可校验、可重试、可降级、有预算的组件。
- 能让确定性骨架掌舵，Agent 只在局部节点拥有有限裁量权。
- 能在模型外实施工具白名单、最小权限、审计、人工审批、沙箱门控和上下文约束固定。
- 能按需搭最小 RAG：权限过滤、引用溯源、拒答、召回评估。
- 能接可观测、评估 CI、成本熔断和变更管理。
- 能明确说出哪些知识会过时，哪些能力不会。