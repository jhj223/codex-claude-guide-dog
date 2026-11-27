# 「Codex 的 Claude 导盲犬」概念仓库设计

日期：2026-11-27
状态：已获用户批准，待公开发布

## 1. 目标

建立一个公开的 GitHub 概念仓库，说明如何让 Claude 作为 Codex 的受限外部观察器，在关键阶段发现盲点、证据缺口和范围漂移，同时保持 Codex 对规划、权限、执行、验收和最终答复的完整主导权。

仓库英文名为 `codex-claude-guide-dog`，展示标题为「Codex 的 Claude 导盲犬」。首版只发布理念，不发布本机运行代码。

## 2. 一句话定位

让 Claude 在关键阶段替 Codex 发现盲点，但不接管决策和执行。

英文副标题：

> A concept for using Claude as a bounded guide dog for Codex: spotting blind spots without taking over control.

## 3. 受众

- 想为 Codex 增加跨模型复核、但不希望外部模型接管任务的个人用户。
- 关注代理主导权、最小数据外发和可审计验证的开发者。
- 希望研究 evaluator–optimizer、maker–checker 或阶段检查模式的工具作者。

## 4. 首版发布范围

公开仓库首版包含：

- `README.md`：理念、角色分工、阶段流程、隐私边界、失败处理和路线图。
- `LICENSE`：MIT License。
- `.gitignore`：排除环境变量、密钥、本地配置、日志和临时文件。
- 本设计文档：保留公开设计依据和检索记录。

首版明确标记为 `Concept / Design Proposal`，不声称已经提供通用安装包、可复制脚本或跨平台实现。

## 5. 非目标

- 不上传当前机器上的 Haiku/Sonnet 运行脚本。
- 不上传私人 API 端点、令牌、凭据读取配置、绝对路径或审计日志。
- 不把 Claude 描述成 Codex 的上级、调度器或最终裁判。
- 不承诺自动修复、自动授权、自动执行命令或自动发布。
- 不宣称适用于所有模型供应商、操作系统或 Codex 版本。

## 6. 角色与主导权

### Codex

- 唯一主导方。
- 负责理解用户目标、拆解任务、管理上下文与权限。
- 负责选择是否采纳外部建议。
- 负责实际执行、证据核验和最终答复。

### Haiku

- 低成本筛查层。
- 只返回有限枚举信号，例如挑战、重规划或验证。
- 不获得工具、文件、浏览器、终端或账号权限。

### Sonnet

- 只在筛查命中时提供结构化深审。
- 检查目标对齐、证据、验证和范围控制。
- 输出受限问题清单，不给命令、路径、凭据或权限建议。

## 7. 建议的阶段流程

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

这不是只有开始和结束两个检查点，而是覆盖完整生命周期：任务接收、计划转执行、执行、子智能体启动、实质重规划、结果验证和Stop收尾。`SubagentStart` 是执行阶段的旁路闸门；`replan` 是条件触发的循环闸门，不要求每次小步修改都调用。

子智能体启动检查只评估任务边界和上下文范围，不把子任务正文或用户真实数据默认发给外部模型。执行阶段不按每次工具调用机械咨询外部模型；如果宿主不能可靠区分工具成功与失败，就不根据输出文本猜测错误，以免制造噪声和误报。

## 8. 最小数据原则

- 只发送完成当前检查所必需的摘要。
- 不发送隐藏思维链、完整会话、原始日志、cwd、完整路径、凭据或密钥。
- 外部模型的自由文本不能直接成为工具参数或权限决定。
- 外部建议必须由 Codex 对照本地证据重新判断。
- 失败时安全降级为 Codex 独立继续，而不是自动跨模型重放有副作用的动作。

## 9. 失败与冲突处理

- Haiku 或 Sonnet 超时、不可用或输出不合规：记录失败，Codex 继续，不阻断用户任务。
- 外部建议与用户当前明确指令冲突：Codex 说明冲突并以用户指令为准。
- 外部建议要求额外权限或扩大范围：不执行，由 Codex 重新判断并按原授权边界处理。
- Stop 阶段发现问题：最多续跑一次，避免无限评审循环。
- 外部评审误报：Codex应明确给出否决理由，而不是机械服从。

## 10. 命名与免责声明

仓库标题使用「Codex 的 Claude 导盲犬」，英文 slug 为 `codex-claude-guide-dog`。

README 必须说明：

- 这是独立社区概念，不隶属于、未获 OpenAI 或 Anthropic 官方背书。
- Codex、Claude、OpenAI 和 Anthropic 是其各自权利人的名称或商标。
- “导盲犬”是对受限辅助角色的比喻，不表示模型具有人类或动物的意识、责任或判断权。

### 第三方可选服务与邀请披露

README 可以提供下列第三方中转站注册链接：

- [中转站注册邀请链接](https://bak.cabo.lol/sign-up?aff=IElf)

该链接包含 `aff` 邀请参数，可能为邀请人带来返利、额度或其他推广收益，必须在链接旁明确披露。该服务不是 OpenAI、Anthropic 或本项目的官方服务，也不是实现本概念的必需依赖。用户应自行核对其价格、隐私政策、数据处理方式、服务稳定性和适用条款，再决定是否使用。本项目的架构与协议保持供应商中立，不把该链接写进核心流程、示例配置或默认端点。

## 11. 参考与搜索记录

检索日期：2026-11-27。使用 GitHub 官方搜索，按 stars 降序；命名检索与机制检索分开。

### 精确命名层

- 查询：`codex-claude-guide-dog in:name`
- 结果：0 个仓库。
- 结论：当前英文 slug 未发现精确同名占用。

### 广义代理/复核层

查询：`codex claude reviewer in:name,description,readme stars:>0`

实际前三名：

1. `affaan-m/ECC`：311370★。
2. `msitarzewski/agency-agents`：170481★。
3. `garrytan/gstack`：142751★。

这些仓库采用率高，但范围是综合代理工具、技能或团队角色，不能直接证明“受限外部阶段导盲”已有同类实现。

### 贴合机制层

查询：`codex review hook plugin in:name,description stars:0..100`

按 stars 的实际前三名：

1. `Z-M-Huang/claude-codex`：26★；多模型串行评审和 Hook 强制门控。
2. `rusharlabs/house-party-protocol`：7★；本地 maker–checker、多代理复核和证据门槛。
3. `just-every/plugin-auto-review`：5★；Codex Hook 自动审查。

补充精确候选：

- `sanchitmonga22/cc-for-codex`：8★；把 Claude Code 作为 Codex 的受控复核和委派入口。
- `rladr-org/reviewer-agent`：6★；提交评审和 Stop 监督。
- `yilibinbin/external-models-for-codex`：1★；外部模型 CLI 评审、规划和 Hook gate。

选择当前概念的理由不是 star 数领先，而是角色边界更窄：Claude 仅接收最小化摘要、没有实施权限，Codex 必须独立复核并保留最终主导权。

## 12. 发布验收标准

- GitHub 仓库为公开状态，所有者为用户当前账号。
- 仓库名精确为 `codex-claude-guide-dog`。
- README 首屏显示中文标题、一句话定位和 Concept 标识。
- README 包含流程图、主导权、隐私边界、失败处理、路线图和免责声明。
- README 的第三方邀请链接旁明确标注推广属性、非官方身份和非必需性。
- 仓库没有私人端点、令牌、绝对路径、审计日志或本机代码。
- LICENSE 为 MIT。
- 本地提交前执行秘密模式扫描并检查暂存差异。
- 发布后从 GitHub 公开读取 README，核对可见性、默认分支和最新提交。

## 13. 后续路线图

1. Concept：公开理念与边界。
2. Reference protocol：定义供应商无关的输入输出 schema。
3. Minimal prototype：提供脱敏、可配置、带测试的最小实现。
4. Host adapters：分别适配 Codex CLI、Codex Desktop 和其他宿主。
5. Evaluation：公开误报、漏报、成本和延迟的可复现实验。

首版只完成第 1 项。
