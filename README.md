<p align="center">
  <h1 align="center">📖 Novel Framework · 小说框架搭建</h1>
  <p align="center">
    <strong>A Claude Code Skill for building novel frameworks with Mermaid mindmaps</strong>
    <br/>
    一个帮助作者系统性搭建小说创作框架的 Claude Code Skill，输出 Mermaid 思维导图
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-Skill-6C4DFF?style=flat-square" alt="Claude Code Skill" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License MIT" />
  <img src="https://img.shields.io/badge/Language-中文-red?style=flat-square" alt="Language Chinese" />
  <img src="https://img.shields.io/badge/Benchmark-100%25-brightgreen?style=flat-square" alt="Benchmark 100%" />
</p>

---

## 📋 Table of Contents / 目录

- [What is this? / 这是什么？](#what-is-this--这是什么)
- [Features / 核心功能](#features--核心功能)
- [Installation / 安装](#installation--安装)
- [Usage / 使用方式](#usage--使用方式)
- [Framework Modules / 框架模块](#framework-modules--框架模块)
- [Examples / 示例](#examples--示例)
- [Benchmark / 评测数据](#benchmark--评测数据)
- [Skill Structure / 文件结构](#skill-structure--文件结构)
- [Development / 开发相关](#development--开发相关)
- [License / 许可](#license--许可)

---

## What is this? / 这是什么？

**Novel Framework** is a [Claude Code Skill](https://docs.claude.com/en/docs/claude-code/skills) that helps authors systematically build novel writing frameworks. It guides Claude through eight core modules — from character design to ending structure — and outputs the result as a **Mermaid mindmap** for visual clarity.

**小说框架搭建** 是一个 Claude Code Skill，帮助作者系统性地搭建小说创作框架。它会引导 Claude 逐步完成八大模块——从人物设计到结局结构——并以 **Mermaid 思维导图** 的形式可视化输出。

### Why use this? / 为什么用它？

| Without Skill / 不用 Skill | With Skill / 用 Skill |
|---|---|
| 可能遗漏关键模块（如内容增减） | 100% 覆盖八大模块 |
| 输出格式不统一 | 标准化 Mermaid mindmap |
| 需要手动追问每个维度 | 循序渐进引导，不遗漏 |
| 结构随机，依赖 prompt 质量 | 稳定可预测的高质量输出 |

---

## Features / 核心功能

- 🧑‍🤝‍🧑 **主要人物设计** — 性格特质、内在欲望 vs 外在目标、人物弧光、关系网络
- 📅 **时间轴搭建** — 总跨度、阶段划分、关键节点、倒叙/插叙标注
- 🎯 **情节节点规划** — 三幕式/起承转合、激励事件、转折点、高潮设计
- 📈 **起伏事件管理** — 情绪曲线、节奏控制、冲突爆发点
- 🔮 **伏笔系统** — 浅层/深层伏笔、伏笔-回收对照表
- 🎭 **结局开放式分层** — 表层结局、深层结局、开放式留白、多方向选择
- 🎨 **风格选择** — 叙事视角、语言风格、节奏偏好、氛围基调
- ✂️ **内容管理** — 可扩展支线、可精简区域、灵活性建议

---

## Installation / 安装

### Option 1: Install via .skill file / 通过 .skill 文件安装

1. Download `novel-framework.skill` from the [Releases](https://github.com/YOUR_USERNAME/novel-framework/releases) page
2. In Claude Code, install it:
   ```bash
   claude skills install novel-framework.skill
   ```

### Option 2: Manual install / 手动安装

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/novel-framework.git

# Copy to Claude Code skills directory
cp -r novel-framework ~/.claude/skills/novel-framework
```

### Option 3: Install in Claude.ai / 在 Claude.ai 中安装

Upload the `.skill` file in Claude.ai's skill manager, or copy the `SKILL.md` content as a custom instruction.

---

## Usage / 使用方式

Once installed, the skill triggers automatically when you mention novel writing, story planning, or framework building. You don't need to explicitly invoke it — just talk naturally:

安装后，当你提到写小说、构思故事或搭建框架时，skill 会自动触发，无需手动调用：

### Trigger examples / 触发示例

```
✅ "我想写一个都市悬疑小说，主角是个退役警察，帮我搭框架"
✅ "构思了一个奇幻故事，有四个主角和多条时间线，帮我用思维导图梳理"
✅ "修仙小说写到30万字卡住了，帮我重新理一下结构"
✅ "帮我看看这个小说的伏笔有没有遗漏"
✅ "给我的故事做一个完整的故事大纲"
```

### What happens / 触发后会发生什么

1. Claude 会先了解你的创作现状（模糊想法 / 已有设定 / 写作卡点）
2. 逐模块引导你完善框架，一次聚焦一个模块
3. 最终输出完整的 **Mermaid 思维导图**（可在 GitHub、Obsidian、VS Code 等支持 Mermaid 的编辑器中渲染）

---

## Framework Modules / 框架模块

The skill builds frameworks across **8 interconnected modules**, output as a Mermaid mindmap:

```
root((小说标题))
  主要人物        ← 性格、动机、弧光、关系
  时间轴          ← 阶段、节点、时间技巧
  情节节点        ← 三幕式、转折、高潮
  起伏事件        ← 情绪曲线、节奏、冲突
  伏笔节点        ← 浅层/深层伏笔、回收对照
  结局分层        ← 表层/深层/留白、可选方向
  风格选择        ← 视角、语言、节奏、氛围
  内容管理        ← 可扩展、可精简、灵活性
```

Each module is explained in detail in [SKILL.md](SKILL.md).

---

## Examples / 示例

Three real test cases with their outputs. Each prompt was run **with the skill** and produced a complete Mermaid mindmap framework.

三个真实测试用例及其输出，均使用 skill 生成完整的 Mermaid 思维导图框架。

### Example 1: 都市悬疑 (Urban Suspense)

**Prompt**: 退役警察主角，十年前误杀同事后退休，十年后相似案件出现，发现自己是棋子...

[→ 查看完整输出](examples/example-1-urban-suspense.md)

```
📊 产出: 7 个角色设计、10 个伏笔（5浅/5深）、3 套结局方案、
       四幕结构、完整情绪曲线
```

### Example 2: 奇幻多线 (Fantasy Multi-POV)

**Prompt**: 灵气复苏世界观，四个主角（废柴少年/天才女修/程序员/老怪物附身高中生）四条线交汇...

[→ 查看完整输出](examples/example-2-fantasy-multi-pov.md)

```
📊 产出: 4 主角完整弧光、4 个渐进交汇点、跨线伏笔体系、
       时间轴对照表、四象阵设定
```

### Example 3: 修仙重构 (Cultivation Restructure)

**Prompt**: 30 万字修仙小说卡住了，前期太慢后期太快，伏笔忘了回收，需要诊断和重构...

[→ 查看完整输出](examples/example-3-cultivation-restructure.md)

```
📊 产出: 诊断报告（节奏+伏笔）、量化调整方案（砍60%杂役、扩展追杀线）、
       10 个伏笔的回收追踪表、即刻行动建议
```

---

## Benchmark / 评测数据

Tested across 3 diverse scenarios with 17 structural assertions. Full benchmark: [benchmark.md](benchmark/benchmark.md)

| Configuration | Pass Rate | Avg Time | Avg Tokens |
|---|---|---|---|
| **With Skill** | **100.0%** (17/17) | 403.1s | 23,347 |
| Without Skill | 94.1% (16/17) | 192.6s | 15,417 |
| **Delta** | **+5.9%** | +210.5s | +7,930 |

**Key finding**: The only discriminating assertion was "covers all 8 modules" — without the skill, the baseline missed the Content Management module in the urban suspense scenario. The skill also provides significantly richer output (more characters, more foreshadowing pairs, more ending layers).

---

## Skill Structure / 文件结构

```
novel-framework/
├── README.md                         ← You are here
├── SKILL.md                          ← Skill definition (triggers + workflow)
├── LICENSE                           ← MIT License
├── evals/
│   └── evals.json                    ← Test case definitions
├── examples/
│   ├── example-1-urban-suspense.md   ← 都市悬疑 example output
│   ├── example-2-fantasy-multi-pov.md ← 奇幻多线 example output
│   └── example-3-cultivation-restructure.md ← 修仙重构 example output
└── benchmark/
    └── benchmark.md                  ← Benchmark results
```

---

## Development / 开发相关

### Running tests / 运行测试

The skill was developed using the [skill-creator](https://docs.claude.com/en/docs/claude-code/skills) framework:

```bash
# The evals are run using Claude Code subagents
# See evals/evals.json for test case definitions
# See benchmark/benchmark.md for results
```

### Modifying the skill / 修改 Skill

1. Edit `SKILL.md` — the description controls triggering, the body controls behavior
2. Run test cases to verify changes
3. Iterate based on output quality

### Packaging / 打包

```bash
python -m scripts.package_skill /path/to/novel-framework ./dist
```

---

## FAQ

**Q: Does this work for any genre? / 适用于所有类型吗？**
A: Yes. The skill is genre-agnostic — it works for web novels, traditional literature, suspense, romance, sci-fi, xianxia, and more.

**Q: Can I use this if I've already started writing? / 我已经开始写了还能用吗？**
A: Absolutely. Module 3 (cultivation restructure) was specifically tested on a 300k-character novel stuck mid-way. The skill includes diagnostic and restructuring capabilities.

**Q: What's a Mermaid mindmap? / Mermaid 思维导图是什么？**
A: [Mermaid](https://mermaid.js.org/) is a text-based diagramming tool. The mindmap renders as a visual tree in any Mermaid-compatible viewer (GitHub, Obsidian, VS Code, Typora, etc.).

**Q: Does this guarantee a good novel? / 这能保证写出好小说吗？**
A: No tool can guarantee a good novel. This skill provides a **structured framework** — it ensures you don't miss critical elements, but the creativity and execution are still yours.

---

## License / 许可

MIT © 2026

---

<p align="center">
  <sub>Built with Claude Code Skill Creator · 由 Claude Code Skill Creator 构建</sub>
</p>
