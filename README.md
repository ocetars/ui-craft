# ui-craft

一个帮 AI Coding Agent 去掉界面“AI 味 / 廉价感”的开源 [Agent Skill](https://agentskills.io)。

AI 写界面很快，但往往不是配色不行，而是忽略了视觉克制、文案直白度、交互层级、加载稳定性和成熟产品常识。本 Skill 将 **10 条高频交互细节**沉淀为 Agent 在设计、编码和交付前自检时可直接执行的规则与工程范式。

---

## 核心覆盖的 10 条细则

| 维度 | # | 规则 | 核心做法 |
| :--- | :-: | :--- | :--- |
| **视觉克制** | 1 | 别给每行加彩色左边框 | 去掉循环装饰彩条，用左缘对齐、`1px` 淡分割线与字重层级区分 |
| | 5 | 审视一遍，再砍一半 | 砍掉无用问候语、装饰 emoji、凑数 KPI 卡片、过早筛选栏与冗余日志 |
| | 6 | 标签只留给异常状态 | 正常状态降噪为中性纯文本，仅异常/风险/阻塞态保留彩色标签 |
| **界面文案** | 2 | 删掉多余的解释文案 | 标题和控件已自解释时，删除导语和常识科普；仅保留防错/风险短提示 |
| | 4 | 用大白话，别写鸡汤 | 导航、标题与按钮直呼其名、直述动作，拒绝文艺隐喻和营销口号 |
| **交互常识** | 3 | 千万别弹窗套弹窗 | 严格控制弹窗深度 ≤ 1，次级选择/新建改用内联控件、同容器切换或抽屉 |
| | 8 | 让整行都能直接点击 | 单主操作列表去掉重复 `[查看]` 按钮，改为整行可点 + hover 反馈 + `>` |
| | 9 | 多参考真实成熟产品 | 动笔前对标 2–3 个成熟产品，让关键决策信息（如实付金额）紧邻主按钮 |
| **加载体验** | 7 | 别让页面加载时乱跳 | 图片与异步区块提前锁定 `aspect-ratio`/尺寸占位，避免布局偏移（CLS） |
| | 10 | 骨架屏要和真实结构一致 | 1:1 复刻真实 DOM 的布局方向、头像形状、文本行宽与间距 |

---

## 快速安装

本仓库遵循开放 [Agent Skills 规范](https://agentskills.io)，兼容 Antigravity、Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot、OpenCode 等主流 Agent。

### 方式一：使用 `skills` CLI 一键安装（推荐）

```bash
npx skills add ocetars/ui-craft
```

安装完成后，CLI 会自动把 `ui-craft` 写入你所使用的 Agent 技能目录。

### 方式二：手动克隆到对应 Agent 技能目录

**Antigravity（全局生效）**

```bash
git clone https://github.com/ocetars/ui-craft.git ~/.gemini/config/skills/ui-craft
```

**通用 `.agents/skills`（支持多种 Agent 全局发现）**

```bash
git clone https://github.com/ocetars/ui-craft.git ~/.agents/skills/ui-craft
```

**Claude Code（全局）**

```bash
git clone https://github.com/ocetars/ui-craft.git ~/.claude/skills/ui-craft
```

**单项目集成（团队共享）**

```bash
git clone https://github.com/ocetars/ui-craft.git .agents/skills/ui-craft
```

---

## 使用方式

安装后无需每次手动贴规范——当你的指令涉及**新建页面/组件、改写 UI 文案、设计弹窗/表单交互、编写骨架屏或审查前端界面**时，Agent 会根据 `SKILL.md` 的触发描述自动按需加载，并在交付前执行 10 项自检清单。

你也可以显式点名调用，例如：

- “按 `ui-craft` 帮我设计一个订单管理列表页和新建订单交互”
- “用 `ui-craft` 审查当前前端页面，指出所有有 AI 廉价感的地方并直接重构”

---

## 仓库结构

采用渐进式披露（Progressive Disclosure）结构，平时仅加载极简元信息，激活后再按需读取完整案例，避免浪费上下文窗口：

```text
ui-craft/
├── SKILL.md                              # 核心指令：执行流程、10 条铁律、边界例外与交付自检清单
├── references/
│   └── before-after-examples.md          # 10 组具体 Before/After 场景对比与 React/Tailwind 落地代码
├── README.md
└── LICENSE
```

---

## 灵感来源

本 Skill 的 10 条核心细则整理并提炼自 B 站 UP 主 **满脑的思绪呀** 的视频作品《如何去掉 UI 里的 AI 味 · 第 1 期》，并在此基础上补充了适用边界、工程落地代码与 Agent 交付自检流程。

## License

[MIT](./LICENSE)
