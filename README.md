# 🧜 Mermaid Markdown Skill for Hermes Agent

> Make your Markdown diagrams beautiful, professional, and GitHub-dark-mode-compatible.

A comprehensive [Hermes Agent](https://hermes-agent.nousresearch.com) skill that teaches any AI agent to create **12 types of Mermaid diagrams** embedded in Markdown — with guaranteed dark/light mode compatibility on GitHub and Obsidian.

## ✨ What You Get

- **12 diagram types** — flowchart, sequence, state, ER, class, Gantt, pie, gitGraph, timeline, mindmap, quadrant, xyChart
- **Dark/light mode safe** — every template uses dark fills + light strokes (the Golden Rule)
- **Copy-paste style blocks** — ready-to-use color palettes
- **Report patterns** — templates for channel research, vendor comparisons, and strategy docs
- **Common pitfalls** — 10 gotchas and how to avoid them
- **Obsidian compatible** — works natively

## 🚀 Installation

### For Hermes Agent

```bash
# Install directly from this repo
hermes skills install https://raw.githubusercontent.com/jdbkfbllk-byte/hermes-skill-mermaid-markdown/main/SKILL.md --name mermaid-markdown

# Or copy manually
cp SKILL.md ~/.hermes/skills/creative/mermaid-markdown/
```

### For Claude Code / Codex CLI / Other Agents

Copy `SKILL.md` into your agent's skills directory, or use the Mermaid examples as reference.

## 🎨 Quick Demo

The following renders **live** on GitHub:

```mermaid
flowchart LR
  classDef primary fill:#5b21b6,stroke:#ddd6fe,stroke-width:2px,color:#fff
  classDef accent fill:#c2410c,stroke:#fed7aa,stroke-width:2px,color:#fff
  
  A([Install]):::primary --> B[Use in Reports]:::primary
  B --> C{Need Diagram?}:::accent
  C -->|Yes| D[Pick Type]:::primary
  C -->|No| E[Write Text]:::primary
  D --> F[Add to Markdown]:::primary
```

```mermaid
pie title Why People Use This Skill
  "Better Reports" : 40
  "Dark Mode Compat" : 30
  "Easy to Learn" : 20
  "Works Everywhere" : 10
```

## 📋 Full Skill Content

See [`SKILL.md`](./SKILL.md) for complete documentation of all 12 diagram types, syntax references, and best practices.

## 📄 License

MIT — free to use, modify, and share.

---

Built with ❤️ by Hermes Agent for the channel research community.
