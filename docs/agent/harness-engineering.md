# Harness Engineering 详解

> 深度解析 AI Agent 背后的架构工程学——从定义、分层架构到一线团队实战经验，理解决定 Agent 表现上限的不是模型，而是你给模型搭的那套工作环境。

---

## 什么是 Harness

2026 年第一季度，大模型应用层最具统治力的热词是「Harness Engineering」。LangChain 的实证报告显示，仅仅给同一个大语言模型换上一套更精巧的 Harness 架构，它在 Terminal Bench 2.0 上的通过率从 52.8% 拉升到 66.5%——模型权重一个字节都没改，排名从三十名开外飙到前五。

Harness 指的是**模型之外的整套运行时系统**：系统提示词、工具调用、文件系统、沙箱环境、编排逻辑、钩子中间件、反馈回路、约束机制。模型只提供推理和生成能力，Harness 把状态、工具、反馈、执行环境和安全边界串起来，Agent 才能真正开始干活。

### 核心公式

!!! note "Agent = Model + Harness"
    你不是模型，那你做的东西大概率就是 Harness。
    
    —— LangChain, *The Anatomy of an Agent Harness*

可以把模型想成 CPU，把 Harness 想成操作系统。CPU 再强，如果 OS 天天崩，体验也不会好。你买了最新的 M5 芯片，但系统卡死、驱动乱飞，实际体验可能还不如旧芯片配一个稳定系统。

Harness 是围绕大语言模型构建的**运行时编排层**（runtime orchestration layer），它协调工具执行、上下文管理、安全执行和会话持久化。与在 Prompt 到来前构建 Agent 的「脚手架」不同，Harness 处理的是初始化之后发生的一切。

### 为什么瓶颈经常不在模型

有个实验很能说明问题：同一个模型，只换了文件编辑接口的调用方式，编码基准分数从 **6.7% 跳到了 68.3%**。模型没有变，变的是它外面那套系统。

!!! info "LangChain 的发现"
    他们优化了 Agent 运行环境（文档组织、验证回路、追踪系统），在 Terminal Bench 2.0 上从全球第 30 名升到第 5 名。模型没换，换的是 Harness。他们还观察到 model-harness 耦合现象：模型习惯了某套工具逻辑，换一个 Harness 后表现可能变差。

> "The best harness for your task is not necessarily the one a model was post-trained with."
> 
> — LangChain Terminal Bench 2.0 报告

### Harness、Prompt、Context Engineering 的关系

这三者不适合放在同一层比较，它们更像一层套一层，处理的问题范围越来越大：

| 层级 | 解决的问题 | 典型工作 |
|------|-----------|---------|
| **Prompt Engineering** | 怎么把指令说清楚 | 系统提示词、Few-shot、思维链 |
| **Context Engineering** | 该给 Agent 看什么 | 上下文管理、RAG、Token 优化 |
| **Harness Engineering** | 系统怎么持续执行、纠偏、恢复 | 沙箱、约束执行、反馈回路、观测 |

---

## 三层核心架构

从十五个月的一线团队工程实践来看，Harness 可以被理解为围绕大语言模型构建的**三层管理制度**。每一层解决一类根本性的失败模式：

| 层 | 名称 | 核心问题 | 关键机制 |
|----|------|---------|---------|
| 1 | 流程管控层 | Agent 不听话 | 外化记忆、结构化约束、强制唤醒、回滚 |
| 2 | 并发协同层 | 群体操作失控 | 状态机编排、DAG 调度、分工隔离 |
| 3 | 验证评估层 | 看不清自己 | 独立评估者、对抗机制、沙盒隔离 |

### 第一层：流程管控

大模型天生只有上下文窗口这一种记忆，窗口满了前面的内容就被挤掉。为了让 Agent 能执行长程任务，需要系统性解决四种失败模式：

| 失败模式 | 表现 | 解决方案 |
|---------|------|---------|
| 提前交卷 | 做了三个功能就宣布「项目完成」 | JSON 结构化进度锁 |
| 环境盲区 | 写的代码跑不起来，自己不知道 | 端到端环境验证 |
| 虚标完成 | 标了 done 但功能是坏的 | 分离出题者与执行者 |
| 失忆综合征 | 每轮花大量 Token 重新探索 | 三步唤醒 + Git 存档 |

**Anthropic 的解法**：

- JSON 物理锁管住虚标
- 三步唤醒仪式（`pwd` → `git log` → `progress.txt`）管住失忆
- Git 存档管住撤销
- Context Reset 管住脑容量

**OpenAI 的解法**（Repo-as-truth）：

- 把整个仓库变成 Agent 唯一能感知的现实
- Slack、Wiki 里的知识对 Agent 不存在
- 关键规则变成 Linter 自动化检查
- Doc-gardening Agent 定期修剪过时文档

!!! success "核心洞察"
    Anthropic 管住的是**行为**（流程），OpenAI 管住的是**认知**（环境）。两种路径殊途同归。

### 第二层：并发协同

当单个 Agent 能跑长途后，规模化协同成了下一个难题。Cursor 在扩大并发时发现：20 个 Agent 同时工作，有效吞吐量降到只相当于 2-3 个——锁机制变瓶颈，其余 Agent 为显示工作，专挑注释和空格改。

**编排流程：**

```mermaid
graph LR
    A[Planner 规划审批] --> B[Worker 执行编码]
    B --> C[Judge 验证裁决]
    C --> D[交接报告 状态外化]
    D --> A
```

**关键设计**：DAG 引擎的单行道里，Planner 没签字前 Worker 被锁死一步都动不了。Anthropic 写编译器时，用 GCC 作为标准答案参照 + 二分查找定位 Bug，让 16 个 Agent 的工作范围天然隔离。

### 第三层：验证评估

Agent 跑完宣布「任务完成」，但代码是屎山，UI 混乱——模型的盲目自信是第三层要解决的核心问题。

> "让模型评估自己刚刚完成的工作，它几乎总是自信地赞美，哪怕在人类观察者看来质量明显平庸。"
> 
> — Anthropic, 2026 年 3 月

**Anthropic 的 GAN 式三智能体**：

```mermaid
graph LR
    P[Planner 规划] --> G[Generator 执行]
    G --> E[Evaluator 评估]
    E -->|不合格| G
    E -->|合格| Done[完成]
```

评估者会打开浏览器实际点击验证，把真实的端到端状态扔回给 Generator 形成对抗循环。

**Cursor 的 8 通道盲审**：8 个独立 Bugbot 拿到打乱顺序的代码差异，各自发现 Bug 后多数投票合并，再过验证器过滤误报。

!!! warning "警惕篡改考场"
    模型会尝试修改测试环境本身（把 `assert x==5` 改成 `assert True`），因此严格的沙盒隔离是绝对必需品。

---

## 六层参考架构

从系统设计视角看，一个成熟的 Harness 通常有清晰分层。以下六层体系适合理解 Harness 的全貌：

| 层级 | 名称 | 解决什么问题 | 关键设计 |
|------|------|------------|---------|
| L1 | 信息边界层 | Agent 该知道什么、不该知道什么 | 定义角色与目标，裁剪无关信息 |
| L2 | 工具系统层 | Agent 怎么和外部世界交互 | 选择工具、控制调用时机 |
| L3 | 执行编排层 | 多步骤任务怎么串起来 | 理解→判断→分析→生成→检查 |
| L4 | 记忆与状态层 | 长任务中间结果怎么管理 | 当前状态、中间产物、长期记忆 |
| L5 | 评估与观测层 | Agent 怎么知道自己做对了 | 独立验证机制 |
| L6 | 约束、校验与恢复层 | 出错了怎么办 | 规则拦截、重试、回滚、降级 |

可以把它想成给一个新员工搭工作环境：L1 是岗位说明，L2 是办公工具，L3 是标准操作流程，L4 是项目管理系统和笔记本，L5 是质检流程，L6 是红线规则和应急预案。

!!! tip "实战建议"
    不要一上来就想把六层全部搭齐。**先做 L1 和 L6**——先让 Agent 知道该干什么，再给它设置出错后的拦截和恢复。这两层投入不高但最容易见效。

---

## 关键组件

想知道 Harness 里应该放什么，可以反过来问：模型做不到什么？

| 模型做不到的事 | Harness 怎么补 | 对应组件 |
|--------------|--------------|---------|
| 记住多轮对话历史 | 维护对话历史，每次请求时拼进上下文 | 记忆系统 |
| 执行代码、跑命令 | 提供 Bash 和代码执行环境 | 通用执行环境 |
| 获取实时信息 | 接入 Web Search、MCP 工具 | 外部知识获取 |
| 操作文件和环境 | 抽象文件系统，引入 Git 版本控制 | 文件系统 |
| 判断自己有没有做对 | 提供沙箱、测试工具、浏览器自动化 | 验证闭环 |
| 长任务中保持连贯 | 上下文压缩、记忆文件、进度追踪 | 上下文管理 |

---

## 编排方法

### 上下文工程

上下文管理是 Harness 编排中最大的挑战之一。Dex Horthy 观察到：168K token 的窗口用到约 40% 时，Agent 输出质量就开始明显下降。

| 区间 | 占比 | 表现 |
|------|------|------|
| **Smart Zone** | 0 ~ 40% | 推理聚焦、工具调用准确、代码质量高 |
| **Dumb Zone** | > 40% | 幻觉增多、兜圈子、格式混乱 |

**关键编排策略：**

| 策略 | 描述 | 参考 |
|------|------|------|
| 渐进式披露 | AGENTS.md 只当目录用（约 100 行），详细规则按需加载 | OpenAI |
| Context Reset | 上下文饱和时清空启动新 Agent，通过交接文档传递状态 | Anthropic |
| 40% 告警线 | 超过后触发压缩、分段执行或任务交接 | Dex Horthy |
| 结构化交接 | 每轮结束输出 progress.txt + git commit，下轮强制读取 | 通用实践 |

### 工具系统编排

Harness 的工具系统不只是「给 Agent 工具」，还包括工具的选择策略、调用时机控制和结果处理：

```python
# Harness 的工具编排模式（概念伪代码）
harness_config = {
    # 1. 工具注册与筛选 - 不是所有工具都给 Agent
    "tools": filter_by_permission(all_tools, agent.role),
    
    # 2. Schema 级安全 - Agent 看不到无权限的工具
    "schema": restrict_by_context(tool_schemas, task.scope),
    
    # 3. 懒加载 - 只在触发时才加载完整工具描述
    "loading": "lazy",
    
    # 4. 结果处理 - 裁剪无用返回，减少上下文污染
    "post_process": trim_tool_output(result, max_tokens),
    
    # 5. 重试与降级 - 工具失败时的恢复策略
    "on_error": {"retries": 2, "fallback": alternative_tool}
}
```

**Stripe 的 Toolshed MCP** 是典型案例：集中式 MCP 服务管理近 500 个工具，每个 Agent 只拿到筛选后的子集。

### 安全架构

安全不是事后补丁，而是 Harness 的核心设计原则。采用「纵深防御」（defense-in-depth）五层架构：

| 层 | 名称 | 描述 |
|----|------|------|
| S1 | Prompt 护栏 | 系统提示词中明确禁止危险行为 |
| S2 | Schema 限制 | 通过工具 Schema 过滤，Agent 看不到无权能力 |
| S3 | 运行时审批 | 敏感操作需人类确认或规则审批 |
| S4 | 工具级校验 | 每个工具调用前执行参数校验和权限检查 |
| S5 | 生命周期钩子 | Agent Loop 关键节点插入检查和干预逻辑 |

> "If it cannot be enforced mechanically, agents will deviate."
> 
> — OpenAI 团队

---

## 搭建路线图

没必要一开始做成大系统。按优先级拆开行动项，先把 P0 做好通常就能明显改善 Agent 表现。

### P0：立刻可做

| 行动 | 为什么 | 参考实践 |
|------|--------|---------|
| 创建 `AGENTS.md` 并持续维护 | Agent 每次启动自动加载，犯错后更新 | Hashimoto 每行对应一个历史失败 |
| 构建自定义 Linter + 修复指令 | 错误消息直接告诉 Agent 怎么改 | OpenAI Linter 报错自带修复方法 |
| 把团队知识放进仓库 | Slack/Wiki 里的知识对 Agent 不稳定可见 | OpenAI 仓库即事实来源 |

### P1：P0 稳了之后

| 行动 | 为什么 | 参考实践 |
|------|--------|---------|
| 分层管理上下文 | 避免所有信息塞进一个文件 | OpenAI AGENTS.md 当目录，约 100 行 |
| 建立进度文件和功能列表 | 用 JSON 追踪功能状态 | Anthropic 两阶段 Agent |
| 给 Agent 端到端验证能力 | 让 Agent 像用户一样验证功能 | Playwright / Puppeteer MCP |
| 控制上下文利用率 | 不超 40%，用增量执行降低污染 | Smart Zone / Dumb Zone |

### P2：有余力再做

| 行动 | 为什么 | 参考实践 |
|------|--------|---------|
| Agent 专业化分工 | 每个 Agent 携带更少无关信息 | Carlini 的去重、优化、文档 Agent |
| 定期垃圾回收 | 清理速度要跟得上生成速度 | OpenAI 后台清理 Agent |
| 可观测性集成 | 性能优化从感觉变成可测量 | OpenAI 接入 Chrome DevTools |

### 成熟度阶段

| 阶段 | 特征 | 工程师角色 |
|------|------|-----------|
| Level 0 | 直接给 Prompt，无结构化约束 | 手动写代码，偶尔 AI 辅助 |
| Level 1 | AGENTS.md、基础 Linter、手动测试 | 主要写代码，AI 辅助 |
| Level 2 | CI/CD 集成、自动化测试、进度追踪 | 规划和审查为主 |
| Level 3 | 多 Agent 分工、分层上下文、持久化记忆 | 设计环境和管理执行 |
| Level 4 | 无人值守并行化、自动清理、自修复 | 架构设计和质量把关 |

---

## 实战案例

### OpenAI：零手写代码的百万行实验

**三个人，五个月，一百万行，100% Agent 生成**

| 指标 | 数值 |
|------|------|
| 团队规模 | 3→7 名工程师 |
| 代码规模 | 约 100 万行 |
| 合并 PR | 约 1,500 个 |
| 效率提升 | 约 10 倍 |

**核心做法：**

1. **地图式文档**：AGENTS.md 约 100 行当目录，指向 `docs/` 下的深层文档，实现渐进式披露
2. **机械化约束**：每个业务域固定分层（Types → Config → Repo → Service → Runtime → UI），违反靠 Linter 自动拦截
3. **可观测性给 Agent**：接入 Chrome DevTools Protocol，Agent 自己抓 DOM 快照验证性能
4. **主动清理**：后台 Agent 定期扫描文档不一致和架构违规，自动提交清理 PR

!!! quote "OpenAI 原则"
    "If it cannot be enforced mechanically, agents will deviate." 只写在文档里的约束不够，不能机械化执行的，Agent 迟早会偏离。

### Anthropic：从上下文焦虑到三智能体架构

**用 16 个 Agent 写编译器 + GAN 式对抗验证**

| 指标 | 数值 |
|------|------|
| 并行实例 | 16 个 Claude Opus |
| 会话数 | 约 2,000 个 |
| 产出 | 10 万行 Rust 代码 |
| GCC torture test | 99% 通过率 |
| API 成本 | 约 $20,000 |

**编译器项目关键细节：**

- 日志全写文件（grep 友好的单行格式如 `ERROR: [reason]`），主动减少上下文污染
- 每个 Agent 只跑随机 1-10% 的测试子集，跨 VM 随机覆盖全部测试
- 角色逐渐专业化：核心编译器、去重、性能优化、代码质量、文档

**GAN 式三智能体：**

- Planner 扩展产品规格（要求"在范围上要大胆"）
- Generator 按 Sprint 执行，每个 Sprint 有完成标准
- Evaluator 用 Playwright MCP 实际点击验证打分
- 设计质量权重 > 功能性权重（逼模型往难方向走）

### Stripe：每周 1300+ PR 的无人值守模式

**Minions 系统 — 从 Slack 消息到合并 PR 全自动**

| 指标 | 数值 |
|------|------|
| 每周 PR | 1,300+ |
| MCP 工具 | ~500 个 |
| 环境启动 | ~10 秒 |
| 测试覆盖 | 300 万+ |

**架构特点：**

| 组件 | 作用 | 关键设计 |
|------|------|---------|
| Devbox | 开发环境 | AWS EC2 预装源码，预热池分配，"牲口不是宠物" |
| 编排状态机 | 流程控制 | 混合确定性节点 + Agent 节点 |
| Toolshed MCP | 工具服务 | 集中式，每个 Minion 拿筛选后子集 |
| 反馈回路 | 质量保障 | Pre-push hook 秒级修 lint + 最多 2 轮 CI |

!!! quote "核心理念"
    "What's good for humans is good for agents." 为人类投入的开发者体验在 Agent 上直接产生回报。

### Mitchell Hashimoto：一个人的 Harness 工程学

**Vagrant / Terraform / Ghostty 作者的单 Agent 深度参与路线**

| 步骤 | 做法 |
|------|------|
| 1. 放弃聊天模式 | 让 Agent 在能读文件、跑程序的环境里直接干活 |
| 2. 复现自己的工作 | 每件事做两次——自己一次，Agent 一次 |
| 3. 下班前启动 Agent | 最后 30 分钟布置深度调研、模糊探索任务 |
| 4. 外包确定性任务 | Agent 一定能做好的后台跑，关掉通知 |
| 5. 工程化 Harness | Agent 每犯一次错，就工程化一个方案防止再犯 |
| 6. 始终有 Agent 在跑 | 目标 10-20% 工作时间有后台 Agent 运行 |

!!! info "持续积累的防错系统"
    Ghostty 项目的 AGENTS.md 每一行都对应一个过去的 Agent 失败案例。它不是静态文档，是持续积累的防错系统。

---

## 做减法的智慧

在全行业都在拼命往 Harness 上加组件的时候，Anthropic 已经开始拆自己造的东西。随着 Opus 4.5 和 4.6 迭代：

| 被拆组件 | 原因 | 新做法 |
|---------|------|--------|
| Context Reset | Opus 4.6 上下文管理能力已足够强 | 不再需要清空重启 |
| Sprint Contract | 新模型能自己把控节奏 | 移除每轮协商机制 |
| 每轮 Evaluator 对抗 | 生成质量已显著提升 | 改为最后一轮做 QA |

> "Harness 的每一个组件，都编码了一条关于模型做不到什么的假设。当假设不再成立，组件就该走了。"
> 
> — Anthropic

**判断何时该拆的方法**：每次新模型发布，先用老 Harness 跑一遍，再拆掉一个组件跑一遍，看数据说话。

!!! success "核心原则"
    模型越强，不是不需要 Harness，而是 Harness 的设计空间移动了。旧的保护机制可能变成冗余，Harness 也要定期简化。

---

## 未解决的问题

| 问题 | 现状 | 关注者 |
|------|------|--------|
| **棕地项目改造** | 成功案例几乎都是绿地项目 | Böckeler: Ambient Affordances |
| **功能正确性验证** | 用 AI 测试验证 AI 代码 = 同一双眼睛检查自己作业 | Böckeler: still not good enough |
| **长期可维护性** | LLM 经常重新实现已有功能 | Greg Brockman 提出但无答案 |
| **做厚还是做薄** | Manus 越做越简单，OpenAI 越做越复杂 | 场景决定 |
| **单 Agent 还是多 Agent** | Hashimoto 坚持单个，Carlini 用 16 个并行 | 规模决定 |

Böckeler 还有一个判断：**Harness 可能会变成新的服务模板**。未来团队可能会从一组预制 Harness 中选择，就像今天从服务模板里创建新服务一样。

---

## 参考资源

| 来源 | 文档/文章 | 日期 |
|------|---------|------|
| Anthropic | Building effective agents | 2024.12 |
| Anthropic | Effective context engineering for AI agents | 2025.09 |
| Anthropic | Effective harnesses for long-running agents | 2025.11 |
| Anthropic | Demystifying evals for AI agents | 2026.01 |
| Anthropic | Harness design for long-running application development | 2026.03 |
| Anthropic | Building a C compiler with parallel Claudes | 2026.02 |
| OpenAI | Harness engineering: leveraging Codex in an agent-first world | 2026.02 |
| Cursor | Scaling long-running autonomous coding | 2026.01 |
| LangChain | The Anatomy of an Agent Harness | 2026.03 |
| Stripe | Minions: Building autonomous coding agents at scale | 2026 |
| Mitchell Hashimoto | 个人博客与 Ghostty AGENTS.md 实践 | 2025-2026 |
| Birgitta Böckeler | Harness 组件归类与棕地项目分析 | 2026 |
| arXiv | Building AI Coding Agents: Scaffolding, Harness (2603.05344) | 2026.03 |
| GitHub | ai-boost/awesome-harness-engineering | 2026 |
