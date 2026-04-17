> **📦 This skill has been merged into [vedic-astro-skills](https://github.com/CNWU16/vedic-astro-skills) — a unified toolkit with Core engine + Career + Love analysis. The latest version lives there.**

# 💘 Vedic Love Skill

> An AI-powered Vedic astrology love & relationship timing analysis engine. Feed it a Jagannatha Hora birth chart → get a personalized love timeline and partner profile.
>
> Works with **Antigravity** and **Claude Code**.

[中文说明](#中文说明) | [English](#english)

---

## English

### What It Does

This skill analyzes Vedic birth charts to predict love timing, relationship quality, and partner compatibility. It uses a rigorous 3-step methodology:

| Step | Name | Purpose |
|------|------|---------|
| 1 | **Soul & Pattern Analysis** | Decode your innate love style via 5th/7th house + D9 audit |
| 2 | **Dynamic Timing** | Find resonance between Vimsottari (psychology) and Jaimini Chara Dasha (environment) |
| 3 | **Transits & Nature** | Classify each window: casual dating, serious relationship, or official commitment |

### Key Distinctions

This skill carefully separates three layers that most analyses confuse:
- 💭 **Crush / Attraction** — heart flutters, not necessarily real
- 🔥 **Passion / Physical** — intense but possibly short-lived
- 💎 **Deep Relationship** — soul-level connection with staying power

### Input

- A **Jagannatha Hora** exported PDF or 4 screenshots:
  1. Planetary table (Page 1, top-right)
  2. D9/Navamsa chart (Page 1, middle-right)
  3. Vimsottari Dasha table (Page 1, bottom)
  4. Jaimini Chara Dasha table (Page 4, top)
- **Gender** (male/female) — affects which Karakas to check

### Output

A 2-part Markdown report:
- **Part 1:** Love personality profile + 3-year timeline with rated windows
- **Part 2:** Modern dating advice + risk warnings + data reference

---

### Installation

#### Option A: Antigravity

```bash
mkdir -p ~/.gemini/antigravity/skills/vedic-love/
cp SKILL.md ~/.gemini/antigravity/skills/vedic-love/
```

Auto-triggers on keywords like "love timing", "恋爱运势", "桃花时机", etc.

#### Option B: Claude Code

```bash
mkdir -p .claude/commands/
cp claude-code/.claude/commands/vedic-love.md .claude/commands/
```

Then use `/vedic-love` slash command.

---

### Usage

**Antigravity:**
```
Here's my birth chart. Analyze my love prospects. I'm female.
```

**Claude Code:**
```
/vedic-love [attach PDF + specify gender]
```

### Requirements

- Python with `PyMuPDF` (`pip install pymupdf`) for PDF text extraction

---

## 中文说明

### 功能简介

**吠陀占星恋爱时机分析引擎**，输入星盘PDF + 性别，自动执行3步分析，输出恋爱体质报告和未来3年桃花时间轴。

### 核心区分

本工具严格区分三个容易混淆的层次：
- 💭 **心动机会** — 心动但不一定是真的
- 🔥 **肉体激情** — 强烈但可能短暂
- 💎 **深度关系** — 灵魂层面的真正连接

### 分析流程

| 步骤 | 名称 | 内容 |
|------|------|------|
| 第一步 | 原盘情感代码解析 | 5宫/7宫审计 + D9灵魂质量评估 |
| 第二步 | 多维时机锁定 | Vimsottari(心理意愿) × Jaimini(环境机会) 共振 |
| 第三步 | 流年与性质定性 | 判定: 纯恋爱/落地关系/官宣时刻 |

### 安装

#### 方案A：Antigravity
```bash
mkdir -p ~/.gemini/antigravity/skills/vedic-love/
cp SKILL.md ~/.gemini/antigravity/skills/vedic-love/
```

#### 方案B：Claude Code
```bash
mkdir -p .claude/commands/
cp claude-code/.claude/commands/vedic-love.md .claude/commands/
```
使用 `/vedic-love` 命令触发。

### 使用

发送星盘PDF或截图 + 性别，然后说：
```
分析这个星盘的恋爱运势，女生
```

### 项目结构

```
vedic-love-skill/
├── README.md
├── SKILL.md                               # Antigravity 技能文件
├── LICENSE
├── claude-code/
│   └── .claude/commands/
│       └── vedic-love.md                  # Claude Code 自定义命令
└── examples/
    └── (sample reports)
```

### 相关项目

- 🔱 [vedic-career-skill](https://github.com/CNWU16/vedic-career-skill) — 吠陀职业分析引擎

---

## License

MIT License - feel free to use, modify, and share.
