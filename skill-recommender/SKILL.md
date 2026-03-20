---
name: skill-recommender
description: "Find the best ClawHub skills for a specific task. Suggests combos for email, research, code review, content, or any workflow. Use when you need skills for a new task."
version: 1.0.0
metadata:
  openclaw:
    emoji: "🎯"
---

# Skill Recommender

Tell me what you want to do, and I will recommend the best ClawHub skills for the job.

**Example inputs:**
- "I need to automate code reviews"
- "Help me research academic papers"
- "I want to manage my Google Docs and Sheets"
- "Find a skill for web scraping"

---

## Task-to-Skill Mapping

### 1. Code Review & GitHub Workflow

**Best pick:** GitHub CLI (`clawhub install steipete/github`)

Manage pull requests, issues, and repositories from the terminal. Pair with Summarize to auto-generate PR summaries.

**Combo:** GitHub CLI + Summarize
```
clawhub install steipete/github
clawhub install steipete/summarize
```

---

### 2. Web Research & Search

**Best pick:** Tavily Web Search (`clawhub install tavily-search`)

Fast, AI-optimized web search. Returns structured results with relevance ranking. Best for factual lookups, documentation, and trend research.

**Combo:** Tavily + Summarize (search and condense)
```
clawhub install tavily-search
clawhub install steipete/summarize
```

---

### 3. Academic Research & Paper Tracking

**Best pick:** ArXiv Watcher (`clawhub install arxiv-watcher`)

Monitor new papers in specific research areas. Set up keyword alerts and get daily digests.

**Combo:** ArXiv Watcher + Tavily + Summarize
```
clawhub install arxiv-watcher
clawhub install tavily-search
clawhub install steipete/summarize
```

---

### 4. Google Workspace (Docs, Sheets, Drive)

**Best pick:** Gog (`clawhub install steipete/gog`)

Read, create, and edit Google Docs, Sheets, and Drive files. Best for document automation, report generation, and spreadsheet analysis.

---

### 5. Note-Taking & Project Management

**Best pick:** Notion (`clawhub install steipete/notion`)

Manage Notion pages, databases, and tasks. Best for content calendars, knowledge bases, and project tracking.

**Alternative:** Gog (if you prefer Google Docs for notes)

| Feature | Notion | Gog |
|---------|--------|-----|
| Structured databases | Yes | Sheets only |
| Rich text pages | Yes | Google Docs |
| Task management | Built-in | Manual |
| Offline access | Limited | Google Drive |
| Best for | Knowledge bases, wikis | Document-heavy workflows |

---

### 6. Client Communication

**Best pick:** Wacli (`clawhub install steipete/wacli`)

Send and manage WhatsApp messages from the terminal. Best for client updates, quick replies, and broadcast messages.

---

### 7. Web Browsing & Automation

**Best pick:** Agent Browser (`clawhub install TheSethRose/agent-browser`)

Automate browser interactions: fill forms, extract data, navigate pages. Best for scraping, testing, and web automation tasks.

**Combo:** Agent Browser + Tavily (browse + search)
```
clawhub install TheSethRose/agent-browser
clawhub install tavily-search
```

---

### 8. Database & SQL Queries

**Best pick:** SQL Toolkit (`clawhub install sql-toolkit`)

Connect to databases and run SQL queries directly. Best for data analysis, reporting, and database management.

**Combo:** SQL Toolkit + Gog (query data, export to Sheets)
```
clawhub install sql-toolkit
clawhub install steipete/gog
```

---

### 9. Content Summarization & Digesting

**Best pick:** Summarize (`clawhub install steipete/summarize`)

Condense long documents, articles, code, and conversations. Works with any text input. Pairs well with nearly every other skill.

---

### 10. Security & Auditing

**Best pick:** ClawSec Security Suite (`clawhub install clawsec-suite`)

Scan installed skills, dependencies, and code for vulnerabilities. Every workspace should have this installed.

**Combo:** ClawSec + Skill Doctor (audit + ongoing health monitoring)
```
clawhub install clawsec-suite
clawhub install synapse-ai/skill-doctor
```

---

## Skill Comparison: Search Skills

| Feature | Tavily Web Search | Agent Browser |
|---------|-------------------|---------------|
| Speed | Fast (API-based) | Slower (browser rendering) |
| Structured results | Yes | Raw HTML |
| JavaScript pages | No | Yes |
| Form interaction | No | Yes |
| Best for | Quick factual searches | Complex web interactions |

## Skill Comparison: Note/Doc Skills

| Feature | Notion | Gog (Google Workspace) |
|---------|--------|------------------------|
| Databases | Native | Sheets-based |
| Collaboration | Real-time | Real-time |
| API depth | Deep | Deep |
| Ecosystem | Notion-only | Google suite |
| Best for | Structured knowledge | Document workflows |

## Skill Comparison: Communication Skills

| Feature | Wacli (WhatsApp) | Gog (Gmail via Google) |
|---------|-------------------|------------------------|
| Channel | WhatsApp | Email |
| Real-time | Yes | No |
| Rich media | Yes | Attachments |
| Best for | Quick client chats | Formal communication |

---

## No Match Found

If your task does not match any of the above categories:

1. **Search ClawHub directly:**
   ```
   clawhub search [keyword]
   ```

2. **Browse community-curated lists:**
   Check [awesome-openclaw-skills](https://github.com/awesome-openclaw-skills) for community-maintained skill directories.

3. **Ask again with more detail:**
   Tell me the specific action you want to automate, the platform you use, or the output you expect. I will narrow down the best options.

---

## More from SynapseAI

Explore other SynapseAI skills:

- **Setup Wizard** — Get a full starter stack for your role: `clawhub install synapse-ai/setup-wizard`
- **Skill Doctor** — Audit your installed skills for issues: `clawhub install synapse-ai/skill-doctor`
- **Gog Guide** — Deep guide for Google Workspace skill: `clawhub install synapse-ai/guide-gog`
- **GitHub Guide** — Deep guide for GitHub CLI skill: `clawhub install synapse-ai/guide-github`
- **Tavily Guide** — Deep guide for Tavily search skill: `clawhub install synapse-ai/guide-tavily`
- **Summarize Guide** — Deep guide for Summarize skill: `clawhub install synapse-ai/guide-summarize`
- **Notion Guide** — Deep guide for Notion skill: `clawhub install synapse-ai/guide-notion`
- **Workflow Templates** — Pre-built automation workflows: `clawhub install synapse-ai/workflow-templates`
- **Security Digest** — Weekly security briefings: `clawhub install synapse-ai/security-digest`

---

## Edge Cases

### Input is too vague

If the input is something like "help" or "I need a skill":

> Could you be more specific? Tell me:
> - What task do you want to automate? (e.g., "send emails", "search the web", "manage GitHub PRs")
> - What platform or service do you use? (e.g., Google Docs, Notion, WhatsApp)
>
> I will find the best skill for your workflow.

### Empty input

If the user provides no input or a blank message:

> Tell me what you want to do, and I will recommend the best ClawHub skills for the job.
>
> Examples:
> - "I need to automate code reviews"
> - "Help me research academic papers"
> - "I want to manage my Google Docs and Sheets"

### Multiple tasks mentioned

If the user mentions several tasks at once, address each one separately with its recommended skill, then suggest a combined install command.

---

Skill availability may change. Run `clawhub search [keyword]` to verify. SynapseAI recommendations are not endorsements — always review skills before installing.
