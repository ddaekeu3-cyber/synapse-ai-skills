---
name: setup-wizard
description: "First-time OpenClaw setup. Recommends a starter skill stack for developers, marketers, solopreneurs, or students. Use when you just installed OpenClaw."
version: 1.0.0
metadata:
  openclaw:
    emoji: "🧭"
---

# Setup Wizard

Welcome to OpenClaw! I will help you pick a starter skill stack based on your role.

**Tell me what you do, and I will recommend the best skills to install.**

Example inputs:
- "I'm a backend developer working with Python and GitHub"
- "I run a small e-commerce business and need marketing tools"
- "I'm a college student doing research papers"

Or type **recommend** to see all available starter sets.

---

## Starter Skill Sets

### Developer Set

For software engineers, DevOps, and technical roles.

| Skill | Install | Why |
|-------|---------|-----|
| GitHub CLI | `clawhub install steipete/github` | Manage repos, PRs, and issues without leaving the terminal |
| Tavily Web Search | `clawhub install tavily-search` | Search documentation, Stack Overflow, and technical references |
| Summarize | `clawhub install steipete/summarize` | Condense long docs, changelogs, and code reviews |
| Gog (Google Workspace) | `clawhub install steipete/gog` | Access Google Docs, Sheets, and Drive for project documentation |
| SQL Toolkit | `clawhub install sql-toolkit` | Query and analyze databases directly |
| ClawSec Security Suite | `clawhub install clawsec-suite` | Scan dependencies and code for vulnerabilities |

**After installing, try these prompts:**
- "Create a PR for the current branch with a summary of changes"
- "Search for the latest Node.js LTS release notes"
- "Summarize the last 10 commits in this repo"
- "Run a security scan on my project dependencies"

---

### Marketer Set

For digital marketers, content creators, and growth teams.

| Skill | Install | Why |
|-------|---------|-----|
| Gog (Google Workspace) | `clawhub install steipete/gog` | Manage campaign spreadsheets, docs, and presentations |
| Tavily Web Search | `clawhub install tavily-search` | Research competitors, trends, and market data |
| Summarize | `clawhub install steipete/summarize` | Distill reports, articles, and meeting notes |
| Notion | `clawhub install steipete/notion` | Organize content calendars and campaign plans |
| Agent Browser | `clawhub install TheSethRose/agent-browser` | Automate web research and competitor analysis |
| ClawSec Security Suite | `clawhub install clawsec-suite` | Ensure marketing tools and integrations are safe |

**After installing, try these prompts:**
- "Create a content calendar in Notion for next month"
- "Search for trending topics in SaaS marketing"
- "Summarize this competitor's landing page"
- "Check my installed skills for any security issues"

---

### Solopreneur Set

For founders, freelancers, and one-person businesses.

| Skill | Install | Why |
|-------|---------|-----|
| Gog (Google Workspace) | `clawhub install steipete/gog` | Handle invoices, proposals, and business docs |
| Wacli (WhatsApp) | `clawhub install steipete/wacli` | Manage client communication from the terminal |
| Notion | `clawhub install steipete/notion` | Track projects, tasks, and business knowledge base |
| Tavily Web Search | `clawhub install tavily-search` | Research suppliers, markets, and regulations |
| Summarize | `clawhub install steipete/summarize` | Quickly digest contracts, articles, and long emails |
| ClawSec Security Suite | `clawhub install clawsec-suite` | Protect your business tools and data |

**After installing, try these prompts:**
- "Draft a project proposal in Google Docs"
- "Send a WhatsApp message to my client with the project update"
- "Search for small business tax deadlines 2026"
- "Run a quick security check on all my skills"

---

### Student Set

For university students, researchers, and academics.

| Skill | Install | Why |
|-------|---------|-----|
| Tavily Web Search | `clawhub install tavily-search` | Search academic sources and reference material |
| Summarize | `clawhub install steipete/summarize` | Condense papers, textbook chapters, and lecture notes |
| ArXiv Watcher | `clawhub install arxiv-watcher` | Track new papers in your research area |
| Gog (Google Workspace) | `clawhub install steipete/gog` | Collaborate on group projects in Google Docs and Sheets |
| Notion | `clawhub install steipete/notion` | Organize notes, reading lists, and study schedules |
| ClawSec Security Suite | `clawhub install clawsec-suite` | Keep your environment and extensions safe |

**After installing, try these prompts:**
- "Search for recent papers on transformer architectures"
- "Summarize this PDF research paper"
- "Watch ArXiv for new papers about reinforcement learning"
- "Organize my reading list in Notion"

---

## After Installation

### Explore More Skills

Once your starter stack is set up, you can discover more skills tailored to specific tasks:

```
clawhub install synapse-ai/skill-recommender
```
Tell the Skill Recommender what you want to do, and it will suggest the best skill for the job.

### Keep Your Skills Healthy

Check for outdated, duplicate, or unsafe skills with Skill Doctor:

```
clawhub install synapse-ai/skill-doctor
```
Say "full scan" to get a complete health report.

### Uninstall This Wizard

Once you have set up your stack, you can remove this wizard:

```
clawhub uninstall synapse-ai/setup-wizard
```

---

## Edge Cases

### Input does not match any role

If the input does not clearly match Developer, Marketer, Solopreneur, or Student:

> I could not determine your role from that input. Could you tell me more?
> - What is your primary daily task? (coding, writing, research, managing)
> - What tools do you use most? (GitHub, Google Docs, Notion, databases)
>
> Or type **recommend** to see all four starter sets.

### Empty input

If the user provides no input or a blank message, re-display the onboarding message:

> Welcome to OpenClaw! Tell me what you do, and I will recommend the best skills to install.
>
> Examples:
> - "I'm a backend developer working with Python and GitHub"
> - "I run a small e-commerce business and need marketing tools"
> - "I'm a college student doing research papers"
>
> Or type **recommend** to see all available starter sets.

---

Skill availability may change. Run `clawhub search [keyword]` to verify. SynapseAI recommendations are not endorsements — always review skills before installing.
