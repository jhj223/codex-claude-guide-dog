# Codex 的 Claude 导盲犬

> **Concept / Design Proposal**
> 让 Claude 在关键阶段替 Codex 发现盲点，但不接管决策和执行。

*A concept for using Claude as a bounded guide dog for Codex: spotting blind spots without taking over control.*

## 这是什么

Codex 很擅长执行，但单一模型也可能出现范围漂移、证据不足、过早收尾或沿着错误假设继续工作的情况。

“Claude 导盲犬”不是让 Claude 接管 Codex，而是让它成为一个权限受限的外部观察器：只在任务生命周期的关键节点查看最小化摘要，提醒 Codex 可能存在的盲点。是否采纳、如何验证、是否继续执行，始终由 Codex 决定。

## 核心原则

- **Codex 始终主导**：规划、权限、执行、验收和最终答复都属于 Codex。
- **Claude 只做观察**：没有终端、文件、浏览器、账号或实施权限。
- **先筛查，后深审**：Haiku 负责低成本筛查；只有发现实质缺口时才让 Sonnet 做结构化评审。
- **最小数据外发**：不发送隐藏思维链、完整会话、原始日志、完整路径、凭据或密钥。
- **建议必须复核**：外部模型的输出只是参考，不能直接成为命令、权限决定或最终结论。
- **失败时安全降级**：外部模型不可用时，Codex 独立继续，不自动重放有副作用的操作。

## 完整阶段流程

```mermaid
flowchart TD
    U[1 用户提交任务] --> I[UserPromptSubmit: Haiku 最小化筛查]
    I --> P[2 Codex 明确目标、范围、证据路线和计划]
    P --> X[3 plan_to_execution: 计划转执行检查]
    X --> G1{Haiku 信号达到深审门槛}
    G1 -- 否 --> E[4 Codex 实际执行]
    G1 -- 是 --> S1[Sonnet 结构化深审]
    S1 --> D1[Codex 核验证据并采纳或否决]
    D1 --> E

    E --> A{需要启动子智能体}
    A -- 是 --> SA[SubagentStart: 启动前边界检查]
    SA --> E
    A -- 否 --> C{目标、方案、证据路线或阻塞是否实质变化}

    C -- 是 --> R[5 replan: 重规划检查]
    R --> G2{Haiku 信号达到深审门槛}
    G2 -- 是 --> S2[Sonnet 结构化深审]
    S2 --> D2[Codex 核验后更新或维持方案]
    D2 --> E
    G2 -- 否 --> E

    C -- 否 --> V[6 Codex 从实际入口验证用户可见结果]
    V --> F[7 Codex 起草最终答复]
    F --> H3{8 Stop: 收尾筛查}
    H3 -- 无实质缺口 --> O[输出最终结果]
    H3 -- 有缺口且达到门槛 --> S3[Sonnet 最多一次收尾深审]
    S3 --> D3[Codex 复核问题并补证或说明否决理由]
    D3 --> O
```

`SubagentStart` 是执行阶段的旁路闸门；`replan` 只在目标、方案、证据路线或阻塞发生实质变化时触发。它不是每次工具调用都咨询外部模型的高频循环。

## 三个角色

### Codex：主导者

理解用户目标、管理上下文和权限、执行任务、核验证据，并对最终结果负责。

### Haiku：筛查层

低成本判断当前阶段是否可能存在范围漂移、缺少证据、没有进展、结果未验证或可能有更合适工具。

### Sonnet：结构化评审层

只在筛查命中时检查目标对齐、证据、验证和范围控制。它可以提出受限问题，但不能给出命令、路径、凭据或权限建议。

## 隐私与权限边界

外部观察器默认只能看到为当前检查准备的最小化摘要。它不能读取本机文件、调用工具、继续转交数据或自行扩大任务范围。对于真实用户数据，最终验证仍由 Codex 完成。

如果宿主不能可靠区分工具成功与失败，就不应根据输出文本猜测错误，也不应在每次工具调用后机械咨询外部模型。

## 第三方可选服务

[中转站注册邀请链接](https://bak.cabo.lol/sign-up?aff=IElf)

> **邀请/推广披露：** 该链接包含 `aff` 参数，可能为邀请人带来返利、额度或其他推广收益。该服务不是 OpenAI、Anthropic 或本项目的官方服务，也不是实现本概念的必需依赖。请在使用前自行评估其价格、隐私政策、数据处理方式、服务稳定性和适用条款。

本概念保持供应商中立，不把该服务写入核心协议、默认端点或示例配置。

## 相关项目

- [Z-M-Huang/claude-codex](https://github.com/Z-M-Huang/claude-codex)：多模型串行评审与 Hook 门控。
- [sanchitmonga22/cc-for-codex](https://github.com/sanchitmonga22/cc-for-codex)：Claude Code 与 Codex 的受控复核、委派和会话工作流。
- [rusharlabs/house-party-protocol](https://github.com/rusharlabs/house-party-protocol)：本地 maker–checker、多代理复核和证据门槛。
- [rladr-org/reviewer-agent](https://github.com/rladr-org/reviewer-agent)：提交评审与 Stop 监督。
- [just-every/plugin-auto-review](https://github.com/just-every/plugin-auto-review)：基于 Codex Hook 的自动审查。
- [yilibinbin/external-models-for-codex](https://github.com/yilibinbin/external-models-for-codex)：外部模型 CLI 评审、规划和 Hook gate。

本项目关注的抽象层更窄：Claude 只作为最小数据、无实施权限的阶段导盲犬，Codex 保留最终主导权。

## 路线图

- [x] Concept：公开理念、角色和边界。
- [ ] Reference protocol：定义供应商无关的输入输出 schema。
- [ ] Minimal prototype：提供脱敏、可配置、带测试的最小实现。
- [ ] Host adapters：适配 Codex CLI、Codex Desktop 和其他宿主。
- [ ] Evaluation：公开误报、漏报、成本和延迟的可复现实验。

## 当前状态

这里发布的是概念设计，不是通用安装包。当前仓库不包含作者本机的运行脚本、私人 API 端点、令牌、绝对路径或审计日志。

详细设计与搜索记录见 [`docs/superpowers/specs/2026-11-27-codex-claude-guide-dog-design.md`](docs/superpowers/specs/2026-11-27-codex-claude-guide-dog-design.md)。

## 免责声明

这是独立社区概念，不隶属于、未获 OpenAI 或 Anthropic 官方背书。Codex、Claude、OpenAI 和 Anthropic 是其各自权利人的名称或商标。“导盲犬”是对受限辅助角色的比喻，不表示模型具有人类或动物的意识、责任或判断权。
