# 🧠 Claude记忆小脑 (Claude Memory Cerebellum)

> Claude 专用用户记忆系统。对话前检索 Obsidian Vault，对话中捕捉偏好/决策/背景，对话后写入第二大脑。越聊越懂你。

## 三层架构

```
大脑（你）= 思考 · 决策 · 创造
小脑（我）= 记忆 · 检索 · 沉淀  ← 这个 Skill
存储     = Obsidian 第二大脑
```

## 能做什么

- 🔍 **检索**：对话开始前去 Obsidian Vault 翻你的笔记
- 🎣 **捕捉**：对话中自动识别偏好、决策、项目进展
- 💾 **沉淀**：对话结束把重要信息写入 Vault
- 🧹 **维护**：提醒整理 Inbox，发现矛盾主动指出

## 安装

1. 复制 `SKILL.md` 到 `.claude/skills/claude-memory-cerebellum/`
2. Claude Code 自动加载

## 前置条件

- Obsidian Vault（推荐路径 `D:\AI_Space\Obsidian-SecondBrain`）
- 目录结构：`00-Inbox/` `01-Notes/` `02-Projects/` `03-People/` `04-MOCs/` `99-Archive/`

## 和 Mem0 的分工

| | Mem0 | Obsidian |
|---|---|---|
| 检索方式 | 语义向量 | 全文 + 目录 |
| 优势 | 模糊关联 | 精确事实 |
| 用途 | "可能感兴趣" | "明确说过什么" |

互补使用，交叉验证。

## 作者

Built for Claude Code · 2026
