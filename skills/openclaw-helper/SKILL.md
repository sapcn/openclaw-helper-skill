# OpenClaw 项目助手

一个帮助你理解和使用 OpenClaw 项目的 Claude Skill。

## 项目概述

OpenClaw 是一个**可运行在自己设备上的个人 AI 助手**，与云服务不同，它强调：

- **数据隐私**：所有数据存储在你自己的设备上
- **本地优先**：核心功能本地运行，无需联网
- **多渠道接入**：支持 WhatsApp、Telegram、Discord、Signal 等多种消息平台
- **高度可定制**：通过 Skills 系统扩展功能

## 快速导航

### 安装 OpenClaw

```bash
npm install -g openclaw
openclaw onboard
```

### 核心概念

| 概念 | 说明 |
|------|------|
| **Gateway (网关)** | 运行在后台的服务，处理 AI 模型调用和工具执行 |
| **Agent (智能体)** | AI 助手实例，可以执行任务、使用工具 |
| **Channel (渠道)** | 消息来源：WhatsApp、Telegram、Discord 等 |
| **Skill (技能)** | 可扩展的功能模块 |
| **Memory (记忆)** | AI 的长期记忆存储系统 |

### 常用命令

```bash
# 启动向导
openclaw onboard

# 运行网关
openclaw gateway run

# 直接对话
openclaw agent --message "帮我查一下天气"

# 查看渠道状态
openclaw channels status

# 查看日志
openclaw logs --follow
```

## 项目结构

```
openclaw/
├── src/                 # 核心源代码
│   ├── cli/            # CLI 命令
│   ├── agents/         # Agent 系统
│   ├── channels/       # 消息渠道
│   ├── gateway/        # 网关服务
│   └── skills/         # 技能系统
├── extensions/         # 渠道扩展插件
├── skills/            # 内置技能集合
└── docs/              # 文档
```

## 适合你的工作方向

作为非技术型构建者，你可以：

1. **创建自定义 Skill** - 扩展 AI 的能力，让 OpenClaw 帮你完成特定任务
2. **配置渠道** - 连接你常用的消息平台（如 WhatsApp、微信）
3. **使用现成技能** - 探索 `skills/` 目录下已有的功能

## 触发词

- "解读 OpenClaw 项目"
- "OpenClaw 是什么"
- "帮我理解 OpenClaw"
- "OpenClaw 入门"
- "创建 OpenClaw skill"
- "配置 OpenClaw 渠道"

## 使用方式

当你说出触发词时，我会：
1. 解释 OpenClaw 的相关概念
2. 根据你的目标提供具体步骤
3. 帮你创建或修改配置
4. 指引你完成你想做的事情
