# OpenClaw Helper

[English](README.md) | [中文](README_CN.md)

> 帮助你理解和使用 OpenClaw 项目的 Claude Code Skill - 一个可自托管的个人 AI 助手。

---

## 痛点分析

OpenClaw 是一个强大的开源项目，但新用户经常面临以下挑战：

| 挑战 | 描述 |
|------|------|
| 概念复杂 | Gateway、Agent、Channel、Skill - 它们是什么意思？ |
| 配置困难 | 如何连接 WhatsApp、Telegram、Discord？ |
| 入门迷茫 | 安装后第一步该做什么？ |
| 定制需求 | 如何创建自己的 Skill？ |

---

## 解决方案

本 Skill 为 OpenClaw 用户提供即时指导：

```
用户提问
  ↓ 上下文分析
  ↓ 概念解释
  ↓ 步骤指引
可操作的答案
```

### 核心特性

- **概念解释**：清晰定义 Gateway、Agent、Channel、Skill、Memory
- **快速导航**：常用命令触手可及
- **流程指引**：常见任务的分步说明
- **非技术友好**：为 vibe coder 和非开发者设计

---

## 环境要求

| 要求 | 说明 |
|------|------|
| Claude Code | [claude.ai/code](https://claude.ai/code) |
| OpenClaw | `npm install -g openclaw` |

---

## 安装方式

### 方式一：Git Clone（推荐）

```bash
git clone https://github.com/sapcn/openclaw-helper-skill.git
cp -r openclaw-helper-skill/skills/openclaw-helper ~/.claude/skills/
```

### 方式二：插件市场

```
/plugin marketplace add sapcn/openclaw-helper-skill
/plugin install openclaw-helper@sapcn/openclaw-helper-skill
```

---

## 使用方法

### 自然语言

```
OpenClaw 是什么？
```

```
帮我理解 OpenClaw gateway
```

```
如何创建 OpenClaw skill？
```

### Skill 命令

```
/openclaw-helper
```

---

## 工作流程

```
[1/4] 询问 OpenClaw 相关问题
      → "OpenClaw 是什么" 或 "OpenClaw 入门"

[2/4] 获取概念解释
      → Gateway、Agent、Channel、Skill 定义

[3/4] 收到分步指引
      → 安装、配置或定制化

[4/4] 执行命令
      → ✅ 复制并运行建议的命令
```

---

## 核心概念

| 概念 | 说明 |
|------|------|
| **Gateway (网关)** | 运行在后台的服务，处理 AI 模型调用和工具执行 |
| **Agent (智能体)** | AI 助手实例，可以执行任务、使用工具 |
| **Channel (渠道)** | 消息来源：WhatsApp、Telegram、Discord、Signal 等 |
| **Skill (技能)** | 可扩展的功能模块 |
| **Memory (记忆)** | AI 的长期记忆存储系统 |

---

## 项目结构

```
openclaw-helper-skill/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── openclaw-helper/
│       └── SKILL.md
├── README.md
├── README_CN.md
└── LICENSE
```

---

## 常见问题

**Q: 使用这个 Skill 需要先安装 OpenClaw 吗？**
A: 不需要，这个 Skill 帮助你理解 OpenClaw 概念。但要实际使用 OpenClaw，需要先安装。

**Q: OpenClaw 是免费的吗？**
A: 是的，OpenClaw 是开源免费的，你在自己的设备上运行。

**Q: 这个 Skill 支持 Windows 吗？**
A: 支持！本 Skill 可在 macOS、Windows 和 Linux 上使用。

---

## 许可证

MIT License - 见 [LICENSE](LICENSE)

## 作者

[sapcn](https://github.com/sapcn)

---

## 贡献

- **Issues**：报告 Bug 或提出功能建议
- **PR**：欢迎贡献代码
