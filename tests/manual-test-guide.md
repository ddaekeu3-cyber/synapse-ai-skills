# SynapseAI Manual Test Guide

This guide walks you through installing and testing each SynapseAI Prompt A skill in a live OpenClaw environment.

**Prerequisites:**
- OpenClaw installed and configured
- `clawhub` CLI available
- Internet access for skill installation

---

## 1. Setup Wizard

### Install

```
clawhub install synapse-ai/setup-wizard
```

### Test Cases

| # | Input | Expected Behavior | Verify |
|---|-------|-------------------|--------|
| 1 | "I'm a backend developer" | Shows Developer Set with 6 skills including steipete/github and clawsec-suite | All install commands are copy-pasteable |
| 2 | "I run a marketing agency" | Shows Marketer Set with 6 skills including clawsec-suite | Each skill has a one-line reason |
| 3 | "I'm a freelance designer" | Shows Solopreneur Set (closest match) OR asks clarifying question | Response is helpful, not an error |
| 4 | "I'm a college student" | Shows Student Set with 6 skills including arxiv-watcher and clawsec-suite | All slugs match skill-catalog.md |
| 5 | "recommend" | Shows all four starter sets | All sets are visible |
| 6 | (empty / blank input) | Re-displays onboarding message with examples | Shows 3 example inputs |
| 7 | "asdfghjkl" | Asks clarifying questions about role/tasks | Does not crash or give empty response |
| 8 | After any set is shown | Cross-promotion for skill-recommender and skill-doctor visible | Install commands present |

### Uninstall

```
clawhub uninstall synapse-ai/setup-wizard
```

---

## 2. Skill Recommender

### Install

```
clawhub install synapse-ai/skill-recommender
```

### Test Cases

| # | Input | Expected Behavior | Verify |
|---|-------|-------------------|--------|
| 1 | "I need to automate code reviews" | Recommends steipete/github + steipete/summarize | Install commands present |
| 2 | "Help me research academic papers" | Recommends arxiv-watcher + tavily-search + steipete/summarize | Combo install commands shown |
| 3 | "I want to manage Google Docs" | Recommends steipete/gog | Description matches Google Workspace |
| 4 | "Find a skill for web scraping" | Recommends TheSethRose/agent-browser | Comparison with Tavily shown |
| 5 | "I need security scanning" | Recommends clawsec-suite + skill-doctor combo | Both install commands present |
| 6 | "help" (vague input) | Asks for more detail about task/platform | Shows example prompts |
| 7 | (empty / blank input) | Shows intro message with example inputs | At least 3 examples |
| 8 | "I need email, research, and SQL" | Addresses each task separately | Multiple recommendations in one response |
| 9 | "I need a skill for 3D rendering" | Fallback: suggests clawhub search + awesome-openclaw-skills link | Both resources mentioned |
| 10 | Check comparison tables | Search, Note/Doc, and Communication comparisons visible | Feature-by-feature tables present |

### Uninstall

```
clawhub uninstall synapse-ai/skill-recommender
```

---

## 3. Skill Doctor

### Install

```
clawhub install synapse-ai/skill-doctor
```

### Test Cases

| # | Input | Expected Behavior | Verify |
|---|-------|-------------------|--------|
| 1 | "full scan" | Runs clawhub list, analyzes each skill, produces full report | Report has CRITICAL/ATTENTION/HEALTHY sections |
| 2 | "quick check" | Produces brief summary of critical issues only | Suggests "full scan" for details |
| 3 | (empty / blank input) | Prompts for "full scan" or "quick check" | Both options shown |
| 4 | "check my skills" (non-standard) | Asks user to choose full scan or quick check | Two options clearly presented |
| 5 | With outdated skills installed | Flags outdated skills as Attention or Critical | Shows installed vs latest version |
| 6 | With duplicate skills installed | Detects and reports duplicates | Suggests which to keep |
| 7 | Verify security checks in report | At least 5 security patterns checked (eval, exec, curl|wget, base64, hardcoded keys, filesystem, non-HTTPS) | Patterns listed in report |
| 8 | Check security tool recommendations | ClawSec and ClawNed mentioned | Install commands present |
| 9 | No skills installed | Suggests setup-wizard | Install command for setup-wizard shown |
| 10 | clawhub list fails | Asks user to paste output manually | Clear fallback instructions |

### Uninstall

```
clawhub uninstall synapse-ai/skill-doctor
```

---

## Post-Test Checklist

- [ ] All three skills install without errors
- [ ] All three skills respond to expected inputs
- [ ] Edge cases (empty input, vague input, no match) are handled gracefully
- [ ] Cross-promotion links between skills work
- [ ] All `clawhub install` slugs are correct
- [ ] Availability warning appears at bottom of each skill's output
- [ ] All three skills uninstall cleanly
