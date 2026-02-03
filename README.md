# Senior Architect Expert

> Complete toolkit for senior architects with modern tools and best practices.

[![Antigravity Skill](https://img.shields.io/badge/Antigravity-Skill-blueviolet)](https://github.com/topics/antigravity-skill)
[![Claude Code](https://img.shields.io/badge/Claude-Code-orange)](https://github.com/topics/claude-code)
[![Gemini CLI](https://img.shields.io/badge/Gemini-CLI-blue)](https://github.com/topics/gemini-cli)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

This skill provides powerful CLI tools for senior architects:

- **Architecture Diagram Generator** - Create Mermaid.js diagrams from templates
- **Project Architect** - Analyze project health and architecture with framework best practices
- **Dependency Analyzer** - Security, licensing, and optimization analysis
- **AI API Cost Auditor** - Calculate monthly burn for OpenAI, Anthropic, Google, DeepSeek, Mistral, Meta

**Compatible with:** Antigravity, Claude Code, Gemini CLI, OpenCode, Cursor, Codex

---

## Installation

### Quick Install (skills.sh)

```bash
npx skills add https://github.com/iammuhammadasimofficial/senior-architect-expert --skill senior-architect
```

### Global Installation (Antigravity)

```bash
# Clone to global skills directory
git clone https://github.com/iammuhammadasimofficial/senior-architect-expert.git ~/.gemini/antigravity/skills/senior-architect-expert

# Install dependencies
cd ~/.gemini/antigravity/skills/senior-architect-expert
npm install
```

### Claude Code / Cursor / Gemini CLI

```bash
# Add to your project
git clone https://github.com/iammuhammadasimofficial/senior-architect-expert.git .claude/skills/senior-architect-expert

# Or as submodule
git submodule add https://github.com/iammuhammadasimofficial/senior-architect-expert.git .claude/skills/senior-architect-expert
```

### Per-Project Installation

```bash
# Clone to .gemini directory
git clone https://github.com/iammuhammadasimofficial/senior-architect-expert.git .gemini/skills/senior-architect-expert
cd .gemini/skills/senior-architect-expert && npm install
```

---

## Quick Start

```bash
# Install dependencies
npm install

# Generate architecture diagram
npm run arch-diagram -- --template microservices

# Analyze project
npm run project-architect -- ./your-project

# Check dependencies
npm run dep-analyzer -- ./your-project

# Calculate AI API costs
npm run cost-auditor -- 2000 50000 gpt-4o
```

---

## CLI Tools

### 1. Architecture Diagram Generator

Generate Mermaid.js diagrams from 6 built-in templates:

```bash
# List templates
npx tsx scripts/architecture-diagram-generator.ts --list

# Available templates:
# - microservices
# - event-driven
# - layered
# - hexagonal
# - saas-multi-tenant
# - cicd

# Generate diagram
npx tsx scripts/architecture-diagram-generator.ts --template microservices --output arch.md

# Auto-detect from project
npx tsx scripts/architecture-diagram-generator.ts --project ./my-app
```

### 2. Project Architect

Analyze project structure with health scoring:

```bash
npx tsx scripts/project-architect.ts ./my-project

# Output:
# 🏗️  PROJECT ARCHITECTURE ANALYSIS
# ═══════════════════════════════
# 🟢 Overall Health Score: 85/100
#
# 🟢 Project Structure: 90/100
# 🟡 Dependencies: 75/100
# 🟢 Architecture Patterns: 85/100
# 🟢 Security: 95/100
# 🟢 Maintainability: 80/100
```

### 3. Dependency Analyzer

Comprehensive dependency analysis:

```bash
npx tsx scripts/dependency-analyzer.ts ./my-project

# Features:
# - Risk assessment (high/medium/low)
# - Circular dependency detection
# - Duplicate functionality detection
# - Package categorization
# - Optimization recommendations
```

### 4. AI API Cost Auditor

Calculate monthly AI API costs with latest 2026 pricing:

```bash
node scripts/cost-auditor.js <tokens> <requests> <model>

# 15 Models Available:
# OpenAI:    gpt-4.5, gpt-4o, gpt-4o-mini, o1, o1-mini
# Anthropic: claude-4, claude-3.5, claude-3.5-haiku
# Google:    gemini-2.0-pro, gemini-flash, gemini-flash-lite
# DeepSeek:  deepseek-v3, deepseek-r1
# Mistral:   mistral-large, mistral-medium
# Meta:      llama-3.3-70b, llama-3.2-8b

# Example:
node scripts/cost-auditor.js 2000 50000 gpt-4o
# Output: Monthly burn report with cost comparison across all models
```

---

## Reference Documentation

| Document | Description |
|----------|-------------|
| [architecture_patterns.md](references/architecture_patterns.md) | Microservices, DDD, CQRS, Event Sourcing |
| [system_design_workflows.md](references/system_design_workflows.md) | Design interviews, capacity planning |
| [tech_decision_guide.md](references/tech_decision_guide.md) | Stack selection, security, cloud platforms |
| [monorepo-patterns.md](references/monorepo-patterns.md) | Turborepo + Vite for 140+ packages |

---

## Project Structure

```
senior-architect-expert/
├── SKILL.md                              # Skill definition
├── README.md                             # This file
├── package.json                          # npm package
├── tsconfig.json                         # TypeScript config
├── scripts/
│   ├── architecture-diagram-generator.ts # Diagram generator
│   ├── project-architect.ts              # Project analyzer
│   ├── dependency-analyzer.ts            # Dependency analyzer
│   └── cost-auditor.js                   # AI API cost auditor
└── references/
    ├── architecture_patterns.md          # Architecture patterns
    ├── system_design_workflows.md        # Design workflows
    ├── tech_decision_guide.md            # Tech decisions
    └── monorepo-patterns.md              # Monorepo guide
```

---

## Publishing to GitHub

### 1. Initialize Repository

```bash
cd senior-architect-expert
git init
git add .
git commit -m "Initial commit: Senior Architect Expert skill"
```

### 2. Create GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. Name: `senior-architect-expert`
3. Description: "Complete toolkit for senior architects - Antigravity/Claude/Gemini skill"
4. Set to **Public**

### 3. Push and Tag

```bash
git branch -M main
git remote add origin https://github.com/iammuhammadasimofficial/senior-architect-expert.git
git push -u origin main

# Create release
git tag -a v1.0.0 -m "Initial release"
git push origin v1.0.0
```

### 4. Add Repository Topics

Add these topics for discoverability:
- `antigravity-skill`
- `claude-code`
- `gemini-cli`
- `cursor`
- `codex`
- `ai-architect`
- `system-design`

---

## Verification

### Test CLI Tools

```bash
# Test all scripts
npm run arch-diagram -- --help
npm run project-architect -- --help
npm run dep-analyzer -- --help
node scripts/cost-auditor.js --help

# Run analysis on this project
npm run project-architect -- .
npm run dep-analyzer -- .
```

### Verify Skill Loading

In Antigravity/Claude:
```
"Help me design a microservices architecture"
"Analyze my project structure"
"What's the best database for my use case?"
```

---

## License

MIT License - See [LICENSE](LICENSE) for details.

---

## Author

**Muhammad Asim**  
Engineering Leader & AI Solutions Architect  
13+ years of experience in scalable system design

---

*Built for AI coding assistants - Antigravity, Claude Code, Gemini CLI, OpenCode, Cursor, Codex*
