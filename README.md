# n-skills

## 简介

个人自建 + 精选开源 Agent Skills 收集仓库。遵循 [Agent Skills](https://github.com/agentskills/agentskills)（`SKILL.md`）开放标准，可在 Cursor、Claude Code、Codex、Pi 等工具间复用。

每个 Skill 是一个包含 `SKILL.md` 的文件夹：YAML frontmatter 提供 `name` 与 `description`，正文给出执行说明。

## 仓库结构

```text
n-skills/
├── skills/
│   ├── source-code-breakdown/
│   │   └── SKILL.md
│   └── speak-human/
│       └── SKILL.md
├── template/
│   └── SKILL.md
├── LICENSE
└── README.md
```

- `skills/`：本仓库自建 Skills
- `template/SKILL.md`：新增自建 Skill 的起始模板
- `LICENSE`：MIT

## 一、自建 Skills

| Skill | 说明 |
| --- | --- |
| [`source-code-breakdown`](skills/source-code-breakdown/SKILL.md) | 快速吃透开源项目、代码模块、框架原理或技术方案。按问题定位、核心架构、主调用链、设计取舍、分阶段最小可运行实现（mini 版）五步拆解，严格以源码为依据。 |
| [`speak-human`](skills/speak-human/SKILL.md) | 发 X 帖子、写评论回复、整理技术笔记或做日常中文文字输出时，把文字写成自然、直接、克制、无 AI 味的普通工程师口吻。 |

## 二、精选开源 Skills 收集

以下仓库不随本仓库分发，按需前往原仓库安装或复制对应 Skill 文件夹。

| 仓库 | 定位 | 推荐优先装 |
| --- | --- | --- |
| [obra/superpowers](https://github.com/obra/superpowers) | 工程开发全套方法论 | `brainstorming`、`writing-plans`、`test-driven-development`、`systematic-debugging`、`verification-before-completion` |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 需求拷打与架构梳理 | `grill-me`、`improve-codebase-architecture` |
| [anthropics/skills](https://github.com/anthropics/skills) | 官方示范包 | `skill-creator`、`frontend-design`、`pdf` / `docx` / `xlsx` / `pptx` |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | 面向 Agent 的浏览器自动化 CLI | — |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Web / 前端规范 | `web-design-guidelines`、`vercel-react-best-practices` |

## 三、在各工具中使用

把需要的 Skill 文件夹复制到对应工具的 Skills 目录即可。每个 Skill 必须是包含 `SKILL.md` 的独立文件夹。

| 工具 | 项目级目录 | 用户级目录 |
| --- | --- | --- |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex / 通用 | `.agents/skills/` | `~/.agents/skills/` |

示例：将 `skills/source-code-breakdown/` 复制到项目的 `.cursor/skills/source-code-breakdown/`、`.claude/skills/source-code-breakdown/` 或 `.agents/skills/source-code-breakdown/`。

Pi 同样识别 `.agents/skills/`。若要在多个工具间复用，优先放到 `.agents/skills/`。

### 新增自建 Skill

1. 复制 `template/SKILL.md` 到 `skills/<skill-name>/SKILL.md`
2. 将 frontmatter 中的 `name` 改成与目录名一致
3. 填写 `description`（做什么、何时使用），并替换正文中的硬约束、执行流程与输出规范

`name` 仅使用小写字母、数字和连字符，且需与父目录名一致。

## License

[MIT](LICENSE)
