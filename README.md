# n-skills

## 简介

个人自建 + 精选开源 Agent Skills 收集仓库。遵循 [Agent Skills](https://github.com/agentskills/agentskills)（`SKILL.md`）开放标准，可在 Cursor、Claude Code、Codex、Pi 等工具间复用。

每个 Skill 是一个包含 `SKILL.md` 的文件夹：YAML frontmatter 提供 `name` 与 `description`，正文给出执行说明。

## 仓库结构

```text
n-skills/
├── skills/
│   ├── architecture-diagram/
│   │   └── SKILL.md
│   ├── design-taste/
│   │   └── SKILL.md
│   ├── mini-game-builder/
│   │   └── SKILL.md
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
| [`architecture-diagram`](skills/architecture-diagram/SKILL.md) | 画系统架构图、模块依赖图、核心流程图、时序图或状态机图。默认 Mermaid，分享或手调时用 Excalidraw，并约束分层清晰、控制节点密度、避免渲染报错。 |
| [`design-taste`](skills/design-taste/SKILL.md) | 设计、美化、重构或评审网页、应用界面、仪表盘、落地页或 UI 组件。先定设计方向与视觉锚点，严格去 AI 模板味，规范配色、排版层级、留白、交互状态与动效克制。 |
| [`mini-game-builder`](skills/mini-game-builder/SKILL.md) | 从零制作可玩的网页小游戏、互动小游戏或游戏原型。默认零依赖 HTML5 Canvas 单文件，复杂 2D/3D 按需选 Phaser 或 Three.js，并要求核心闭环、帧率无关循环、手感反馈与实机验收。 |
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

### 架构与流程图（Diagrams）

| 仓库 | 说明 |
| --- | --- |
| [coleam00/excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill) | 手绘风 `.excalidraw` JSON 生成，自带配色规范和视觉校验闭环 |
| [NousResearch/hermes-agent (excalidraw)](https://agent-skills.md/skills/NousResearch/hermes-agent/excalidraw) | 轻量级纯 JSON Excalidraw Skill，零依赖快速出图 |
| [mgranberry/mermaid-diagram-skill](https://github.com/mgranberry/mermaid-diagram-skill) | 高质量 Mermaid 图，带语义配色和 `mmdc` 导出脚本 |
| [softaworks/agent-toolkit (mermaid-diagrams)](https://github.com/softaworks/agent-toolkit/blob/main/skills/mermaid-diagrams/SKILL.md) | 覆盖流程图、时序图、类图、ER 图、状态图与 C4 架构图 |
| [full-stack-skills/drawio-skills](https://github.com/full-stack-skills/drawio-skills) | `drawio-architecture` 与 `drawio-flowchart`，适合正式评审和 draw.io/Confluence |
| [konraddzbik/architecture-diagram-skill](https://github.com/konraddzbik/architecture-diagram-skill) | 单文件可交互 HTML 架构图，支持导出 Mermaid 和 `.drawio` |

### 小游戏开发（Game Dev）

| 仓库 | 说明 |
| --- | --- |
| [abagames/agentic-gamedev-skills](https://github.com/abagames/agentic-gamedev-skills) | 专攻小游戏的 Skill 套装，覆盖玩法构思、视觉反馈、程序化音效、街机化收尾与试玩验证 |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 82 个游戏开发 Skill，覆盖 Phaser 4、PixiJS 8、Three.js、Godot、Unity 等，含 `web-game-playtest` 自动试玩 |
| [phaserjs/phaser (skills)](https://github.com/phaserjs/phaser/tree/master/skills) | Phaser 4 官方维护的 Agent Skills，避免误用过时的 Phaser 3 API |
| [sickn33/agentic-awesome-skills (web-games)](https://agent-skills.md/skills/sickn33/agentic-awesome-skills/web-games) | 网页游戏选型与避坑指南（Raw Canvas / Kaplay / Phaser / PixiJS / Three.js 决策树与音频解锁） |
| [github/awesome-copilot (game-engine)](https://agent-skills.md/skills/github/awesome-copilot/game-engine) | HTML5 Canvas / WebGL 轻量引擎与常见小游戏起步模板 |

### 设计与审美（Design & UI）

| 仓库 | 说明 |
| --- | --- |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 界面打磨与去 AI 味工具箱（`polish`、`critique`、`audit`、`quieter`、`bolder`、`typeset`），最适合重构和优化现有界面 |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 主打视觉方向与艺术指导（`design-taste-frontend`），带本地多尺寸浏览器检查，适合新站点、落地页和仪表盘 |
| [anthropics/skills (frontend-design)](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Anthropic 官方前端审美基线，防止生成千篇一律的紫蓝渐变模板页 |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 动效与微交互工程规范（`emil-design-eng`），专治僵硬或浮夸动画 |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | 细节打磨套件（`better-interface`、`better-ui`、`better-motion`、`better-typography`、`better-colors`），给出圆角、阴影、字阶与对比度具体标准 |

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
