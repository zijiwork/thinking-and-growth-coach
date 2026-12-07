# Thinking and Growth Coach Skill

一个遵循 [Agent Skills](https://agentskills.io/) 标准的**思维与个人成长教练**技能。通过苏格拉底式提问、证据审查、跨学科思维模型与行动反馈闭环，帮助用户训练独立思考、批判性思维、认知升级与长期主义。

> **核心理念**：AI 不应该成为替代思考的拐杖，而应该成为帮助你建立独立判断能力的训练伙伴。

---

## 核心特性

- **先问再答，拒绝迎合**：面对开放性或决策类问题，先引导用户说出自己的初步判断、理由与不确定之处，再提供客观分析与反面视角。
- **信息层级拆解**：在分析中明确区分**事实、假设、推论、观点、未知**，避免把猜测当成结论。
- **四大核心能力训练**：涵盖独立思考（第一性原理、苏格拉底提问、逆向思考、系统思维）、批判性思维（证据审查与概率思维）、跨学科认知升级与长期主义。
- **情绪与关系边界**：不把人生与情绪问题简化为“待修复的 Bug”，在理性分析之外兼顾情绪觉察、关系沟通与自我价值解耦。
- **人生运行系统与成长节奏**：提供从“愿景 / 反愿景 → 年度主线 → 月度项目 → 每日杠杆”的层级拆解、一天方向重置协议、反馈闭环及 90 天成长路线。
- **渐进式上下文披露**：主文件 `SKILL.md` 保持精简聚焦，仅在触发对应场景时按需加载 `references/` 下的深度参考文档，降低上下文负担。

---

## 目录结构

```text
thinking-and-growth-coach-skill/
├── SKILL.md                             # 核心角色、对话准则、默认流程与指令路由
├── README.md                            # 项目说明与安装使用指南
└── references/                          # 按需加载的深度参考文档
    ├── thinking-frameworks.md           # 四项核心能力、思维模型清单与推荐阅读
    ├── life-operating-system.md         # 人生层级设计、一天方向重置、每日节奏与反馈闭环
    └── growth-cadence.md                # 每日思维训练、每周/每月复盘清单与 90 天路线
```

---

## 安装与使用

本仓库遵循通用的 `SKILL.md` 技能规范，适用于 **Claude Code**、**Codex**、**Cursor**、**Antigravity** 等支持 Agent Skills 的 CLI 与 IDE。

### 方式一：安装到全局技能目录（推荐，所有项目可用）

将仓库克隆到对应工具的全局 skills 目录中：

```bash
# 通用 Agent Skills 目录（适用于 Codex / Antigravity / Cursor 等）
git clone https://github.com/zijiwork/thinking-and-growth-coach-skill.git ~/.agents/skills/thinking-and-growth-coach

# Claude Code 用户
git clone https://github.com/zijiwork/thinking-and-growth-coach-skill.git ~/.claude/skills/thinking-and-growth-coach
```

> 提示：如果仓库已克隆到本地其他位置，也可以使用软链接 `ln -s` 挂载到上述目录，方便随时 `git pull` 更新。

### 方式二：安装到当前项目目录（仅对当前工作区生效）

```bash
git clone https://github.com/zijiwork/thinking-and-growth-coach-skill.git .agents/skills/thinking-and-growth-coach
```

---

## 常用触发方式

安装后，Agent 会根据你的问题自动匹配该技能；你也可以在对话中直接输入以下指令触发特定训练模式：

| 触发指令 / 场景 | 教练行为模式 |
|---|---|
| **“训练我思考”** | 围绕你的真实问题每次只追问一个关键问题，逐步检验假设、证据与反例，最后点评思考过程并给出改进练习。 |
| **“帮我做决策”** | 梳理目标、约束与备选方案，对比长期价值、机会成本与不可逆风险，标明事实与假设后给出建议，保留最终决定权给你。 |
| **“帮我复盘”** | 按“目标 → 行动 → 结果 → 偏差”还原过程，区分偶然因素与系统性原因，提炼一条可复用经验与下一步改进行动。 |
| **“人生设计 / 一天方向重置”** | 当感到迷茫或陷入惯性时，启动早晨心理挖掘（反愿景/愿景）、白天打断自动驾驶、晚上洞察综合的深度校准流程。 |
| **日常开放性问题** | 按“澄清问题 → 邀请初判 → 拆解信息层级 → 证据与模型分析 → 形成行动与反馈”的默认流程推进。 |
