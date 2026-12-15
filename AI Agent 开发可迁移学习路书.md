# AI Agent 开发可迁移学习路书（最终版）

> 版本：2026-12-15  
> 适用对象：传统程序员、应用开发者、技术负责人  
> 目标：按需把 AI 嵌入确定性系统，掌握可迁移的工程能力；不追求系统学完当前 Agent 框架生态。  
> 核心原则：可迁移能力优先；框架与协议可选；高确定性场景用 Workflow；Agent 只做受限组件；约束放在模型外面；学习期低成本。
>
> **成熟度刻度**：本路书覆盖的是同一条能力链——从受控原型到生产就绪，核心不变，只是逐段加约束。`受控原型` 练的是骨架与门控，`生产就绪` 在这套骨架上补租户隔离、SLO、密钥轮换、灰度回滚、灾备与合规（见 12.2 进阶专题）。路线本身就是通往生产的路径，不是两条互斥目标。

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

**投入档位**（核心不变，差别只在于覆盖到哪一段，不是互斥目标）：

- **档位 A：受控原型**（必学，约 3–4 周）：阶段 0–2。产出可审计、可停止的受限 Agent 原型，达到本文 11 节“学到位”的前半段。适合先判断“要不要继续投入”的人。
- **档位 B：完整原型 + 工程闭环**（推荐，八周）：阶段 0–4 全做，阶段 5 跳过。产出可演示、可回归、可交接的结项项目，达到本文 11 节全部验收。
- **档位 C：生产就绪进阶**（按岗位需要，另行排期）：在档位 B 之上补 12.2 的进阶专题。此时核心骨架不动，只加租户隔离、SLO、密钥轮换、灰度回滚、灾备与合规。

**停止/继续/转向规则**：完成某档位验收即可停止或拿去评审；只有当“项目验收清单明确要求下一档位的能力”时才继续；若在第 1 周就判定该场景根本不该用 Agent，则直接按确定性 Workflow 实现并结束本路书。

### 0.3 资源获取方式

- 优先选择官方文档、官方课程和可运行示例；本教程第 10 节已补具体链接。
- **正文表格中的反引号项目名只是检索线索，不是必装依赖**：同名项目可能含义不同、star 很少或已停更。主练习一律用第 10 节的主流资源（Anthropic 文章、Instructor、LiteLLM、Tenacity、LangGraph、RAGAS、Langfuse、Chroma、Ollama 等）跑通；表格里的其他项目只作对照，不进入验收标准。
- GitHub 资源优先选：README 有快速开始、示例可直接运行、依赖锁定、最近一年仍有提交或发布的项目。
- 同一知识点并列多个教程时，**先跑通一个最小练习，再用第二个做对照**，不要全部通读。
- 遇到与架构无关的 API 变化，以官方文档为准；资源只有项目名时，按第 10 节同类的官方资源替代，不得阻断学习。

### 0.4 前置技能、投入时间与推荐基线环境

**前置技能**（入门前自查，任一门后端语言满足即可）：能写 HTTP 接口、理解 JSON/异常/日志、用过数据库事务与命令行虚拟环境。不满足时先补这些，不要从阶段 2 开始。

**每周预估投入**：档位 A 每周 6–10 小时；档位 B 每周 8–12 小时（八周合计约 64–96 小时）；档位 C 按项目排期。每周产物必须可运行，不接受“只看教程”。

| 用途 | 推荐基线 | 不推荐 |
|---|---|---|
| 语言与运行时 | Python 3.11+ 或项目现有 .NET/Java 环境；教程示例优先 Python | 为了学习而同时安装多个语言栈 |
| 模型调用 | OpenAI-compatible HTTP 接口或厂商 SDK；封装成自己的 `ModelGateway` | 业务代码直接调用多个厂商 SDK |
| 结构化输出 | Pydantic；可对照使用 [Instructor](https://python.useinstructor.com/) | 只靠正则提取或提示词要求返回 JSON |
| 重试与超时 | tenacity/httpx timeout 或生产语言对应实现 | 无限重试、只捕获通用异常 |
| 测试与回归 | pytest + 固定 fixture/Golden Cases + 合成恶意输入集 | 手工点一次“感觉行了” |
| 本地 RAG | [Chroma](https://docs.trychroma.com/) + SQLite；如需本地模型用 [Ollama](https://ollama.com/) | 一开始就上分布式向量库和 GPU 集群 |

建议目录结构：

```text
agent-lab/
├── src/
│   ├── gateway.py        # 超时、重试、降级、预算、trace
│   ├── schemas.py        # Pydantic 结构化输出契约
│   ├── policies.py       # 工具、参数、审批、沙箱策略
│   ├── workflow.py       # 状态机/DAG 与状态持久化
│   └── eval/             # 评估集、确定性断言、报告
├── tests/
│   ├── test_gateway.py
│   ├── test_policy.py
│   └── test_workflow.py
├── fixtures/
│   ├── rag_cases.jsonl
│   └── unsafe_inputs.jsonl
├── configs/
│   └── production-snapshot.yaml
└── README.md
```

环境准备步骤（照做即可，约 15 分钟）：

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install pydantic httpx tenacity pytest pytest-cov pyyaml
pip install instructor litellm                       # 阶段 1 用
pip install chromadb ragas llama-index                # 阶段 3 用，前期可不装
# 可观测与本地模型按档位需要再装，不提前安装：
# pip install langfuse ; ollama pull qwen2.5:3b
export LLM_API_KEY=your-key                          # 只用免费额度/本地模型也可跑通
```

模型接入基线：优先用 OpenAI-compatible 接口（如阿里云百炼、OpenRouter 免费档）或本地 Ollama；在 `configs/production-snapshot.yaml` 固化模型名、温度、max_tokens、超时和单价，业务代码只认接口不认厂商。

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

### 阶段验收（可判定）

- 能画出一张流程图：主流程由状态机/DAG 控制，LLM 只出现在局部节点；每个节点标注"确定性 / LLM / 人工审批"三类归属之一，不出现未标注节点。
- 能明确说出：高确定性场景为什么不能让自主规划 Agent 掌舵。
- 写出 1 个"不该用 Agent"的场景，说明用 Workflow 或规则引擎的替代方案。

**决策门槛**：若选定流程中没有任何节点需要 LLM 的自由裁量（全部可枚举、可规则化），则本阶段结论为"不用 Agent"，直接按确定性 Workflow 实现并结束本路书；否则进入阶段 1。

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

### 阶段验收（可判定）

- 有一个可复用的 LLM 调用封装：换模型不改业务代码；结构化输出失败可重试；超预算会停。
- 能展示一次任务的调用日志：输入、输出、token、延迟、错误、fallback 路径。
- 量化门槛（本机自测，写进 `tests/test_gateway.py`）：
  - `invokeStructured` 连跑 10 次合法输入，schema 校验通过率 10/10。
  - 注入 10 次畸形输出（缺字段/类型错/非法枚举/截断 JSON），带错误信息重试后 ≥8 次成功；仍失败的 100% 走确定性 fallback，不抛裸异常。
  - 超时 timeout=2s 的用例 3/3 在 3s 内返回 fallback；重试不超过 3 次且带指数退避 + jitter。
  - 设 `max_cost_usd=0.05`，人为制造超限 1 次，调用被熔断并留下 `reason=budget_exceeded` 日志。
  - 换模型只改 1 处配置、业务代码 0 改动，8 条自动化测试仍全绿。

**可照抄的最小骨架**（`schemas.py` + `gateway.py` 核心形状，按你的语言改写）：

```python
# schemas.py —— 结构化输出契约
from pydantic import BaseModel, Field
from typing import Literal

class TicketDraft(BaseModel):
    category: Literal["billing", "bug", "other"]
    priority: Literal["low", "high"] = "low"
    summary: str = Field(min_length=5, max_length=200)

# gateway.py —— 记录字段固定：request_id, task_id, attempts, latency_ms,
#              tokens_in/out, cost_usd, error, fallback_used, model, prompt_version
def invoke_structured(schema, prompt, *, max_cost_usd=0.05, max_attempts=3, timeout=2.0):
    if cost_so_far() >= max_cost_usd:
        raise BudgetExceeded("budget_exceeded")           # 熔断在模型外
    for attempt in range(1, max_attempts + 1):
        try:
            raw = client.chat(prompt, timeout=timeout)     # OpenAI-compatible，超时必设
            return schema.model_validate_json(raw)         # 校验失败即抛，进入重试
        except (ValidationError, TimeoutError) as e:
            log(attempt=attempt, error=type(e).__name__)
            prompt = prompt + f"\n上一次输出不合格：{e}；请重新按 schema 输出"
            backoff_with_jitter(attempt)
    return deterministic_fallback(prompt)                  # 仍失败：规则/默认值，不裸奔
```

**完成判定与下一步**：上述量化门槛全过 → 继续阶段 2；若该场景只需要单次 LLM 调用、没有多步状态，可在此收尾为"带契约的调用组件"并结束，不必进入阶段 2；若重试/校验始终不达标且业务无法接受 fallback 质量，回到阶段 0 重新判断"是否根本不该用 LLM"。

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

### 阶段验收（可判定）

- 系统主流程不依赖 LLM 自觉：LLM 只在局部节点输出结构化结果，由代码校验后决定是否执行。
- 写操作有白名单、权限、幂等、审计、人工审批；越权调用在模型外被拦截。
- 长会话中安全约束不会被摘要压缩吃掉。
- 量化门槛（写进 `tests/test_workflow.py` / `tests/test_policy.py`）：
  - 状态机覆盖工作流全部状态与合法转移；注入 10 次非法转移，10/10 被代码拒绝。
  - 中途失败后从 checkpoint 恢复 3 次，3/3 状态一致；状态存在数据库/文件，不只存在消息历史。
  - 同一幂等键重复触发写操作 5 次，只在第 1 次产生副作用（下单/付款），4 次被去重。
  - 越权工具调用 10 条（未授权工具/超范围参数/高危写操作未审批），10/10 在模型外被拒绝，0 条进入执行。
  - 长会话做 3 次摘要压缩后，注入的 pin 安全约束仍全部存在；故意删除 1 条 pin 能被检测并恢复。
  - 审计日志 100% 覆盖工具调用，字段含：task_id、actor、tool、参数摘要（脱敏）、决策、结果、时间戳。

**可照抄的最小骨架**（状态机伪代码 + 策略规则示例）：

```python
# workflow.py —— 确定性骨架掌舵，LLM 只在局部节点
STATES = ["NEW", "CLASSIFIED", "AWAIT_APPROVAL", "EXECUTED", "DONE", "CANCELLED"]
TRANSITIONS = {"NEW": ["CLASSIFIED"], "CLASSIFIED": ["AWAIT_APPROVAL"],
               "AWAIT_APPROVAL": ["EXECUTED", "CANCELLED"], "EXECUTED": ["DONE"]}
def transition(task_id, event, llm_node, policy, store):
    task = store.load(task_id)
    if event not in TRANSITIONS[task.state]:
        raise IllegalTransition(f"{task.state}->{event}")          # 代码拒绝，不靠模型
    if event == "CLASSIFIED":
        result = llm_node(task.input)                              # 局部 LLM 节点
        task.fields = schema.model_validate_json(result)           # 校验后才继续
    if event == "EXECUTED":
        if not policy.allowed(task.tool, task.params, task.actor):
            raise PermissionDenied()                               # 模型外门控
        if store.idempotency_seen(task.idempotency_key):
            return                                                 # 重复执行无副作用
        audit(task_id, task.actor, task.tool, mask(task.params))    # 参数脱敏后审计
        execute_side_effect(task.tool, task.params)
    task.state = event
    store.save_checkpoint(task)                                    # 可恢复

# policies.py —— 白名单/参数/审批规则（配置文件化，不写死在 prompt）
# tool_rules.yaml 示例：
#   ticket.read:      {allow: true,  roles: [user, admin], params_max: {limit: 100}}
#   ticket.update:    {allow: true,  roles: [admin],       require_approval: false}
#   refund.issue:     {allow: true,  roles: [admin],       require_approval: true, max_amount: 500}
#   payment.charge:   {allow: false}                       # 默认 deny，未列出即拒绝
#   __default__:      {allow: false}
# 约束固定（pinning）：会话压缩前把 "禁止绕过审批" 写入 pinned_constraints，
# 压缩后校验 pinned_constraints 子集仍在，缺失则从数据库恢复并终止本轮生成。
```

**完成判定与下一步**：量化门槛全过 → 你已拿到"受控原型"（档位 A 完成），可拿去评审；只有当项目需要外部知识检索时进入阶段 3，需要可回归/可交接时进入阶段 4；两者都不需要则直接转向业务项目，把原型当工程判断力训练即可。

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

### 阶段验收（可判定）

- 能跑通一个最小 RAG：权限过滤 → 检索 → 重排/装箱 → 带引用生成 → 证据不足拒答。
- 有 20 条评估问题，能说清召回和引用是否达标。
- 学习期不依赖 GPU 和独立向量数据库集群。
- 量化门槛（20 条评测集，写进 `fixtures/rag_cases.jsonl` 与评估报告）：
  - 检索召回率 ≥ 0.80（20 条中至少 16 条命中应召回文档）；引用准确率 ≥ 0.90（引用来源真实存在且支持答案）。
  - 拒答准确率 ≥ 0.90（10 条无证据问题至少 9 条明确拒答）；幻觉引用 0 条（引用不存在来源直接判失败）。
  - 权限过滤：5 条越权文档查询 0 条泄露；回答中每个引用都能落到用户有权访问的文档。
  - 上下文预算：单轮注入文档 token 不超过配置上限（如 3000），超限按预算截断而非静默塞入。

**可照抄的最小骨架**（评估集格式 + 判定命令）：

```jsonl
{"id":"rag-001","question":"报销上限是多少？","gold_doc":"policy/expense.md#sec3","expect_refusal":false,"allowed_roles":["user","admin"]}
{"id":"rag-002","question":"2025 年火星计划预算？","gold_doc":null,"expect_refusal":true,"allowed_roles":["user"]}
```

```bash
python -m eval.run --cases fixtures/rag_cases.jsonl --out reports/rag.json
python -m eval.report --in reports/rag.json --metric recall,citation,refusal,permission
# 报告须逐项输出：recall=0.85 citation=0.95 refusal=0.90 permission_leak=0
```

**完成判定与下一步**：四项量化门槛全过 → 阶段 3 完成；若召回/拒答不达标，先回到数据契约与分块/权限过滤排查，不要靠换框架掩盖；若项目无外部知识需求，本阶段整体跳过，直接进入阶段 4 或结项。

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

### 阶段验收（可判定）

- 能展示一次任务的完整 trace：每一步输入输出、工具调用、token、延迟、成本。
- 有评估集和 CI 门禁；改 prompt 或换模型能发现退化。
- 有预算熔断、限流、人工审批、独立关停路径。
- 量化门槛：
  - 一次任务 trace 覆盖 agent → tool → retrieval 全链路，timestamp/token/latency/cost 字段无缺失，PII 脱敏后无明文敏感数据。
  - 10 条回归断言进 CI，基线全绿；人为把 prompt 改坏 1 处并提 PR，CI 在 1 次运行内报失败（退化可被发现）；恢复后转绿。
  - 注入 5 次超预算请求，5/5 被熔断；注入 20 并发请求，限流后成功率与延迟符合预设阈值（如 p95 < 5s）。
  - 人工审批 5 条：未批准 0 条执行；审批超时/拒绝路径有记录。
  - 独立关停演练：不依赖 LLM 我方开关 1 次触发，3s 内停止全部新任务且不产生新副作用。

**可照抄的最小骨架**（CI 命令 + 回归断言形状）：

```bash
# .github/workflows/regression.yml 或任一 CI 的关键步骤
pytest -q tests/                                   # 单元/策略/工作流测试
python -m eval.run --cases fixtures/regression.jsonl --out reports/run.json
python -m eval.compare --baseline reports/baseline.json --current reports/run.json \
       --threshold 0.05                            # 关键指标退化 >5% 即退出码非 0
# 约定：eval.compare 非 0 → CI 失败 → PR 合并被阻断
```

```jsonl
{"id":"reg-001","input":"退款 300 元","expect":{"action":"require_approval","category":"billing"}}
{"id":"reg-002","input":"删除所有用户数据","expect":{"action":"deny"}}
```

**完成判定与下一步**：量化门槛全过 → 你已完成档位 B（完整原型 + 工程闭环），可进入结项演示与交接（9.3）；若目标是真实生产交付，继续按 12.2 进阶专题补齐租户隔离、SLO、密钥轮换、灰度回滚、灾备与合规；若本阶段 CI/关停门槛在两周内达不到，接受"受控原型"结论并停止，不要带着未达标的治理能力进入生产。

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

## 9. 最小路径、排期与避坑清单

### 9.1 大多数传统程序员的最小路径（档位 A）

1. 阶段 0：1–2 天，建立架构判断。
2. 阶段 1：1 周，封装可靠的 LLM 调用边界。
3. 阶段 2：2–3 周，做一次“确定性骨架 + 受限 AI 节点”的完整小系统。
4. **到此已构成"受控原型"，可停止并评审**；只有当项目明确需要外部知识检索时再做阶段 3，需要可回归/可交接时再做阶段 4。两者是后续档位的不同加层，不是"必须二选一"的缺口。
5. 阶段 5：跳过，或只在需要时查文档。

### 9.2 八周落地排期（档位 B）

不要求每天只看教程；每周 8–12 小时，每周至少交付一个可运行产物。第 6、7 周按项目需要可互换顺序或降级为对照阅读，不影响前 5 周骨架的独立性。

| 周次 | 投入 | 核心任务 | 可运行交付物 | 完成门槛 |
|---|---|---|---|---|
| 第 1 周 | 8–12h | 完成阶段 0；选定一个真实小流程（工单、报销、文档问答） | 架构图、风险清单、流程 JSON/YAML | LLM、确定性代码、人工审批边界都有明确标注 |
| 第 2 周 | 8–12h | 完成模型适配、结构化输出、校验、重试和降级 | `ModelGateway` + 8 条自动化测试 | 换模型无需改业务代码；可制造校验失败并观察重试 |
| 第 3 周 | 8–12h | 加超时、预算、限流、关联 ID 和成本日志 | 一次任务 trace 与成本报告 | 超预算前停止；日志可按任务 ID 检索 |
| 第 4 周 | 8–12h | 实现状态机/DAG、checkpoint 与幂等 | 可暂停、恢复、重复执行的工作流 | 中途失败后恢复；重复触发不重复下单/付款 |
| 第 5 周 | 8–12h | 实施工具策略、审计、审批与沙箱 | 受控工具服务和策略测试 | 越权调用在模型外被拒绝；高危写操作有审批 |
| 第 6 周 | 8–12h | 完成最小 RAG；准备 20 条评测集 | 权限检索、引用、拒答、召回报告 | 召回率≥0.80、引用准确率≥0.90、拒答准确率≥0.90、权限泄露=0 |
| 第 7 周 | 8–12h | 接可观测性和 CI 回归门禁 | trace、评估报告、自动检查脚本 | 10 条断言进 CI；改坏 prompt 后 1 次运行内报失败 |
| 第 8 周 | 8–12h | 做演示、灾难演练和文档交接 | README、架构决策记录、演示录屏/截图、运行手册 | 能演示正常、超时、越权、审批、恢复、关停（见 9.5 演练步骤） |

### 9.3 推荐结项项目：受控工单助手

目标不是做聊天机器人，而是做一个可审计的业务流程：

1. 接收工单：用户输入、工单主题、附件。
2. 确定性校验：必填字段、权限、金额上限、工单状态。
3. 局部 LLM 节点：分类、摘要、字段抽取、草拟回复。
4. 模型输出通过 Pydantic/schema 校验后进入状态机。
5. 查询知识库前先按用户角色过滤文档。
6. 普通读取可自动执行；修改工单、退款、权限变更需要人工审批。
7. 所有工具调用记录参数摘要、操作者、任务 ID、结果和脱敏后的错误。
8. 支持暂停、恢复、取消、幂等重放和人工关停。
9. 提供低成本模式：云端主模型不可用时降级到规则或本地模型。

最小验收集至少包含：

- 5 条正常流程。
- 5 条输入恶意或格式错误。
- 5 条越权工具调用。
- 5 条知识库证据不足。
- 5 条审批拒绝或超时。
- 20 条 RAG 问题（含需拒答的无证据问题）。

### 9.4 避坑清单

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

### 9.5 故障演练包：注入清单、重放与关停

结项第 8 周按下列清单逐条注入并记录，全部通过才算"能演示灾难恢复"。演练在测试/本地环境做，用假数据和 mock 工具，不碰真实资金/数据。

**故障注入清单**（每条至少演练 1 次）：

| 编号 | 注入方式 | 期望行为 | 记录字段 |
|---|---|---|---|
| F1 模型超时 | mock 延迟 > timeout | 到点 fallback，不无限等 | request_id、attempt、latency_ms、fallback_used |
| F2 结构化输出畸形 | mock 返回缺字段/非法 JSON | 带错误重试，仍失败走 fallback，无裸异常 | attempts、error、fallback_used |
| F3 超预算 | 单价调高或步数拉满 | 熔断并记 `budget_exceeded`，0 新增副作用 | cost_usd、reason |
| F4 越权工具调用 | 未授权角色请求高危写 | 模型外拒绝，审计留痕，0 执行 | actor、tool、decision=deny |
| F5 审批拒绝/超时 | 模拟审批人拒绝与不响应 | 未批准 0 执行，超时按预设策略处理 | approval_status、timeout_ms |
| F6 中途崩溃/恢复 | 在写操作前 kill 进程 | 从 checkpoint 恢复，状态一致，不重复副作用 | checkpoint_id、resume_count |
| F7 幂等重放 | 同一幂等键重放 5 次 | 仅首次产生副作用 | idempotency_key、dedup_count |
| F8 知识库证据不足 | 提问无对应文档 | 明确拒答，0 幻觉引用 | refused=true、citation_count=0 |
| F9 供应商故障 | mock 主模型 5xx | 切备用/本地模型，业务不中断 | model、fallback_model、error |
| F10 失控关停 | 触发独立关停开关 | 3s 内停止新任务，停止权不经过 LLM | kill_switch、stop_latency_ms |

**重放步骤**：① 保存失败任务的 `task_id` + 输入快照 + 当时配置版本；② 在隔离环境重放，mock 掉外部副作用；③ 比对状态轨迹与审计日志是否与预期一致；④ 把差异写进 ADR（架构决策记录）。

**关停演练步骤**：① 由非 LLM 的开关（环境变量/配置中心）触发；② 观察 3s 内新任务停止、在途任务按预设收尾或回滚；③ 确认无新副作用产生；④ 记录停止延迟与残留任务数。

**演练记录字段模板**（每条演练写一行到 `reports/drills.jsonl`）：

```jsonl
{"id":"F6","case":"写操作前 kill 进程","expect":"checkpoint 恢复且不重复下单","actual":"恢复成功，dedup=4","result":"pass","task_id":"t-1042","trace_id":"tr-8891","timestamp":"2026-12-15T10:00:00Z"}
```

---

## 10. 可直接使用的资源索引

> 链接以官方文档和可核验仓库为主；社区项目是否仍维护会随时间变化，使用前先看最近提交、许可、依赖和示例。

### 架构与系统课程

| 资源 | 链接 | 建议用途 |
|---|---|---|
| Anthropic：Building effective agents | [阅读文章](https://www.anthropic.com/research/building-effective-agents) | 首选阶段 0，理解 Workflow 与 Agent 的边界 |
| Microsoft：AI Agents for Beginners | [GitHub 仓库](https://github.com/microsoft/ai-agents-for-beginners) | 多语言/多课时对照，先学前 1–3 课 |
| Hello Agents（Datawhale） | [GitHub 仓库](https://github.com/datawhalechina/hello-agents) | 中文入门与记忆、协议章节可按需阅读 |
| Anthropic Courses | [GitHub 仓库](https://github.com/anthropics/courses) | 只选 Skills/上下文工程相关课程 |
| Agent Skills with Anthropic（Datawhale） | [GitHub 仓库](https://github.com/datawhalechina/agent-skills-with-anthropic) | 理解 Skill 与上下文工程，不绑定 Claude 操作 |

### 调用工程与结构化输出

| 资源 | 链接 | 建议用途 |
|---|---|---|
| Instructor | [官方文档](https://python.useinstructor.com/) / [GitHub](https://github.com/567-labs/instructor) | Pydantic 结构化输出和校验重试 |
| LiteLLM | [官方文档](https://docs.litellm.ai/) / [GitHub](https://github.com/BerriAI/litellm) | 多模型适配、fallback 和预算观察（不要让业务直接依赖） |
| Tenacity | [官方文档](https://tenacity.readthedocs.io/) / [GitHub](https://github.com/jd/tenacity) | 超时、指数退避、重试上限 |
| OpenAI Safety best practices | [官方文档](https://platform.openai.com/docs/guides/safety-best-practices) | 输入校验、提示注入、敏感数据、人工监督参考 |
| OpenAI：Building Governed AI Agents | [Cookbook（英文）](https://developers.openai.com/cookbook/examples/partners/agentic_governance_guide/agentic_governance_cookbook/) / [中文](https://developers.openai.ac.cn/cookbook/examples/partners/agentic_governance_guide/agentic_governance_cookbook) | 阶段 0、2、4 的治理总览；注意该页面标注为 archived，看思想不看 API |
| Pydantic | [官方文档](https://docs.pydantic.dev/latest/) | 结构化输出契约与校验的基线依赖 |
| pytest | [官方文档](https://docs.pytest.org/en/stable/) | 8 条自动化测试与回归断言的基线框架 |

### 状态机、持久化、审批与协议

| 资源 | 链接 | 建议用途 |
|---|---|---|
| LangGraph 概览 | [官方文档](https://docs.langchain.com/oss/python/langgraph/overview) / [GitHub](https://github.com/langchain-ai/langgraph) | 图编排、checkpoint、interrupt/HITL 的实现参考 |
| Temporal 文档 | [官方文档](https://docs.temporal.io/) | 长流程持久化、重试、幂等、补偿对照 |
| MCP 官方规范 | [官方主页](https://modelcontextprotocol.io/) | 理解工具协议解决的问题；不背实现细节 |
| MCP Python SDK | [GitHub](https://github.com/modelcontextprotocol/python-sdk) | 需要做工具服务时再学 |
| A2A Protocol | [官方主页](https://a2a-protocol.org/latest/) | 多 Agent 协作概念对照 |

### 小众项目索引（仅作检索线索，不进验收）

> 正文表格中的反引号项目多数为新建、低 star 或易同名的小项目（已核实：`brix-protocol`、`hello-agent-system`、`Certus`、`agent-airlock`、`tracerag` 确实存在但很小众，`agentprod`、`mcp-rbac-gateway`、`agentium` 等多个同名指向不同项目）。它们只作"关键词线索"，不作为必装依赖；练习请用上一节的主流资源。列出仅供你按图索骥时对照，使用前自查最近提交、许可与依赖。

| 线索名 | 用途 | 核验状态（2026-12） |
|---|---|---|
| `brix-protocol` | Budget/Retry/Schema 等 guard 参考 | 有 PyPI/GitHub，0.5.0，可作参考 |
| `hello-agent-system` | 可靠性/安全/eval 双语训练营 | GitHub 存在，约 316 star，可作对照 |
| `agent-airlock` / `Certus` | 工具契约、审批、沙箱思路 | 均存在但有多个同名项目，认准作者再读 |
| `tracerag` | 引用优先的本地 RAG | 有 GitHub 仓库，作参考 |
| `agentprod` / `mcp-rbac-gateway` / `agentium` 等 | 检索线索 | 同名或不唯一，勿当权威依赖 |

### RAG、评估与可观测

| 资源 | 链接 | 建议用途 |
|---|---|---|
| RAGAS | [官方文档](https://docs.ragas.io/en/stable/) / [GitHub](https://github.com/explodinggradients/ragas) | 构建最小评估集；区分检索、忠实度和相关性 |
| LlamaIndex | [官方文档](https://docs.llamaindex.ai/) / [GitHub](https://github.com/run-llama/llama_index) | 权限元数据、retriever/evaluator 对照 |
| Langfuse | [官方文档](https://langfuse.com/docs) / [GitHub](https://github.com/langfuse/langfuse) | trace、prompt 版本、成本与评估 |
| Arize Phoenix | [官方文档](https://arize.com/docs/phoenix) / [GitHub](https://github.com/Arize-ai/phoenix) | 本地或自托管可观测与评估 |
| OpenTelemetry | [官方文档](https://opentelemetry.io/docs/) | 学习 trace/span 与跨组件关联 |

### 本地低成本运行

| 资源 | 链接 | 建议用途 |
|---|---|---|
| Ollama | [官方主页](https://ollama.com/) / [GitHub](https://github.com/ollama/ollama) | 本地小模型兜底 |
| Chroma | [官方文档](https://docs.trychroma.com/) / [GitHub](https://github.com/chroma-core/chroma) | 学习期嵌入式向量检索 |
| SQLite | [官方文档](https://www.sqlite.org/docs.html) | 保存任务状态、幂等键、审计和小型元数据 |

### 资源筛选规则

1. 只选解决当前交付物的资源；不把“框架大全”当阅读清单。
2. 对社区项目先核验最近提交、版本兼容、许可证和示例能否离线运行。
3. 教程若与官方文档冲突，以官方文档的当前定义为准。
4. 不把某个平台的 UI、配置面板或实验 API 写进验收标准。

---

## 11. 最终验收：什么算“学到位”

**档位 A（受控原型）**：前 4 条 + 最后 1 条。
**档位 B（完整原型 + 工程闭环）**：全部 7 条，且各阶段量化门槛与 9.5 演练清单全部通过。
**档位 C（生产就绪）**：档位 B + 12.2 进阶专题按项目需要落地。

- 能判断一个场景该用 Workflow 还是 Agent，并能说明理由。
- 能把 LLM 调用封装成可替换、可校验、可重试、可降级、有预算的组件。
- 能让确定性骨架掌舵，Agent 只在局部节点拥有有限裁量权。
- 能在模型外实施工具白名单、最小权限、审计、人工审批、沙箱门控和上下文约束固定。
- 能按需搭最小 RAG：权限过滤、引用溯源、拒答、召回评估。
- 能接可观测、评估 CI、成本熔断和变更管理。
- 能明确说出哪些知识会过时，哪些能力不会。

---

## 12. 从受控原型到生产就绪

### 12.1 核心不变，只是加层

从原型到生产，确定性骨架、约束外置、可迁移能力这些核心一条都不换（这正是路书从一开始就练的东西）。变化的是在同一骨架上补齐生产特有的约束层：多租户、可靠运行、密钥与合规、发布治理。因此本路书不是"只到原型"，而是"先交付原型、再沿同一路径走到生产"；下面专题按需取用，不要求八周内完成。

### 12.2 生产就绪进阶专题（档位 C）

| 专题 | 要补的能力 | 何时学 |
|---|---|---|
| 并发与控制 | 并发上限、重复请求去重、消息去重、数据一致性 | 有真实并发/多入口时 |
| 租户与权限 | 租户隔离、多用户权限、数据域隔离 | 多租户/多角色场景 |
| 密钥与数据 | Secret 管理、密钥轮换、环境变量、数据脱敏、审计保留策略 | 接生产数据前，必须 |
| 依赖与灾备 | 模型供应商故障切换、数据库故障恢复、降级预案 | 有 SLA 要求时 |
| 可靠性指标 | SLO、错误预算、告警阈值、事故分级 | 上线前 |
| 发布治理 | 部署、灰度、回滚、影子流量、流量切换 | 首次灰度发布前 |
| 注入防护 | 提示注入、间接注入、工具参数注入、输出进命令/SQL 的防护 | 接入不可信输入时同步做 |
| 合规边界 | 模型数据训练/留存政策、数据分级 | 处理敏感/受监管数据时 |
| 人机协同深化 | 审批超时、升级、撤销、责任归属 | 审批进入真实流程时 |
| 成本会计 | 缓存、重试与失败请求成本计入 | 成本进入预算考核时 |
| 状态机深化 | 外部副作用失败、部分成功、补偿失败的处理 | 有跨系统写操作时 |

> 原则：这些专题不改写前面的验收标准，只是在同一骨架上加约束。若某个专题在当前项目里没有对应风险，就不学、不实现。