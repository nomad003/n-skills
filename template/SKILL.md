---
name: your-skill-name
description: 一句话说明这个 Skill 做什么，以及何时应被触发。Write what this skill does and when to use it.
license: MIT
---

# Skill 标题 / Skill Title

复制本文件到 `skills/<skill-name>/SKILL.md` 后，将 frontmatter 中的 `name` 改成与目录名一致，并替换下方占位内容。

Copy this file to `skills/<skill-name>/SKILL.md`, set `name` to match the directory, and replace the placeholders below.

## 硬约束 / Rules

1. **必须遵守的约束**：说明不可违反的原则、证据要求或禁止事项。
2. **范围边界**：写清做什么、不做什么，以及何时应停止并询问用户。

## 执行流程 / Workflow

### Step 1：明确目标 / Clarify the goal
- 确认输入、输出与成功标准。
- 收集完成任务所需的最小上下文。

### Step 2：执行任务 / Do the work
- 按可复现的步骤推进。
- 关键判断给出依据，不要猜测未验证的事实。

### Step 3：核对结果 / Check the result
- 对照硬约束与成功标准复查。
- 标出未覆盖范围与剩余风险。

## 输出规范 / Output Format

- 先给结论，再给依据。
- 使用稳定的小节结构，便于复用和对比。
- 需要用户决策时，给出明确选项后停下等待。
