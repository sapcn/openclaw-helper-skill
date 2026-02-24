# OpenClaw Helper

[English](README.md) | [中文](README_CN.md)

> A Claude Code Skill that helps you understand and use OpenClaw - a self-hosted personal AI assistant.

---

## The Problem

OpenClaw is a powerful open-source project, but new users often face challenges:

| Challenge | Description |
|-----------|-------------|
| Complex Concepts | Gateway, Agent, Channel, Skill - what do they mean? |
| Configuration | How to connect WhatsApp, Telegram, Discord? |
| Getting Started | What's the first step after installation? |
| Customization | How to create your own Skills? |

---

## The Solution

This Skill provides instant guidance for OpenClaw users:

```
User Question
  ↓ Context Analysis
  ↓ Concept Explanation
  ↓ Step-by-step Guide
Actionable Answer
```

### Key Features

- **Concept Explanation**: Clear definitions of Gateway, Agent, Channel, Skill, Memory
- **Quick Navigation**: Common commands at your fingertips
- **Workflow Guidance**: Step-by-step instructions for common tasks
- **Non-technical Friendly**: Designed for vibe coders and non-developers

---

## Requirements

| Requirement | Details |
|-------------|---------|
| Claude Code | [claude.ai/code](https://claude.ai/code) |
| OpenClaw | `npm install -g openclaw` |

---

## Installation

### Method 1: Git Clone (Recommended)

```bash
git clone https://github.com/sapcn/openclaw-helper-skill.git
cp -r openclaw-helper-skill/skills/openclaw-helper ~/.claude/skills/
```

### Method 2: Plugin Marketplace

```
/plugin marketplace add sapcn/openclaw-helper-skill
/plugin install openclaw-helper@sapcn/openclaw-helper-skill
```

---

## Usage

### Natural Language

```
What is OpenClaw?
```

```
Help me understand OpenClaw gateway
```

```
How do I create an OpenClaw skill?
```

### Skill Command

```
/openclaw-helper
```

---

## Workflow

```
[1/4] Ask about OpenClaw
      → "What is OpenClaw?" or "OpenClaw 入门"

[2/4] Get Concept Explanation
      → Gateway, Agent, Channel, Skill definitions

[3/4] Receive Step-by-step Guide
      → Installation, configuration, or customization

[4/4] Follow Commands
      → ✅ Copy and run suggested commands
```

---

## Core Concepts

| Concept | Description |
|---------|-------------|
| **Gateway** | Background service handling AI model calls and tool execution |
| **Agent** | AI assistant instance that can execute tasks and use tools |
| **Channel** | Message source: WhatsApp, Telegram, Discord, Signal, etc. |
| **Skill** | Extensible functionality module |
| **Memory** | AI's long-term memory storage system |

---

## Project Structure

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

## FAQ

**Q: Do I need to have OpenClaw installed to use this Skill?**
A: No, this Skill helps you understand OpenClaw concepts. But to actually use OpenClaw, you'll need to install it.

**Q: Is OpenClaw free?**
A: Yes, OpenClaw is open-source and free to use. You run it on your own device.

**Q: Can I use this Skill on Windows?**
A: Yes! This Skill works on macOS, Windows, and Linux.

---

## License

MIT License - see [LICENSE](LICENSE)

## Author

[sapcn](https://github.com/sapcn)

---

## Contributing

- **Issues**: Report bugs or request features
- **PRs**: Welcome!
