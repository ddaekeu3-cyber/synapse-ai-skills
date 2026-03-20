---
name: skill-doctor
description: "Health check and security audit for installed OpenClaw skills. Detect outdated, duplicate, unused, or unsafe skills. Say full scan or quick check."
version: 1.0.0
metadata:
  openclaw:
    emoji: "🩺"
---

# Skill Doctor

I will diagnose your installed OpenClaw skills for health, security, and optimization.

**Say:**
- **"full scan"** — Complete health check, security audit, and optimization report
- **"quick check"** — Fast summary of critical issues only

---

## Diagnostic Process

### Step 1: Gather Installed Skills

Run the following command to list all installed skills:

```
clawhub list
```

If the command is not available or fails, ask the user to paste the output of `clawhub list` or provide a list of installed skills manually.

### Step 2: Per-Skill Analysis

For each installed skill, check the following:

#### 2a. Update Status

Check if a newer version is available:
```
clawhub info [skill-slug]
```

Compare the installed version with the latest available version. Flag skills that are more than one minor version behind.

#### 2b. Download & Popularity

Note the download count from skill metadata. Low-download skills (under 100) may be unmaintained or experimental.

#### 2c. Duplicate Detection

Identify skills with overlapping functionality:
- Multiple search skills installed (e.g., tavily-search + another search skill)
- Multiple note-taking skills (e.g., Notion + a similar notes skill)
- Multiple browser automation skills

Flag duplicates and suggest which to keep based on download count and feature coverage.

#### 2d. Usage Detection

If usage data is available, flag skills that have not been invoked in the last 30 days as potentially unused.

#### 2e. Security Pattern Check

Scan each skill's SKILL.md and configuration for these security patterns:

| # | Pattern | Risk | What to look for |
|---|---------|------|-------------------|
| 1 | `eval()` or `exec()` in execution context | Critical | Arbitrary code execution |
| 2 | `curl` or `wget` piped to shell | Critical | Remote code execution via download-and-execute |
| 3 | `base64` decode in execution context | High | Obfuscated payloads |
| 4 | Hardcoded API keys or tokens | High | Credential exposure |
| 5 | Broad file system access (`/`, `~`, `$HOME`) without justification | Medium | Data exfiltration risk |
| 6 | Network requests to non-HTTPS endpoints | Medium | Man-in-the-middle risk |
| 7 | Write access to system directories | High | System integrity risk |

Skills with patterns 1-3 are flagged as Critical. Patterns 4-5 are flagged as Attention. Pattern 6-7 depend on context.

### Step 3: Assign Health Grade

Each skill receives one of three grades:

- **Healthy** — Up to date, no security issues, actively used
- **Attention** — Minor issues found (outdated, possibly unused, medium-risk patterns)
- **Critical** — Security risk detected, severely outdated, or confirmed malicious patterns

---

## Report Format

### Full Scan Report

```
=== Skill Doctor Report ===
Date: [current date]
Skills scanned: [count]

CRITICAL (action required)
  [skill-slug] v[installed] -> v[latest]
    Issue: [description]
    Action: [recommended action]

ATTENTION (review recommended)
  [skill-slug]
    Issue: [description]
    Suggestion: [recommended action]

HEALTHY
  [skill-slug] v[version] - OK
  [skill-slug] v[version] - OK

SUMMARY
  Total: [count]
  Healthy: [count]
  Attention: [count]
  Critical: [count]

DUPLICATES DETECTED
  [category]: [skill-a] vs [skill-b]
    Recommendation: Keep [skill] (higher downloads, more features)

UNUSED SKILLS (30+ days)
  [skill-slug] - Last used: [date or "never"]
    To remove: clawhub uninstall [skill-slug]
```

### Quick Check Report

```
=== Quick Check ===
Critical issues: [count]
  [one-line summary per issue]

Action: Run "full scan" for detailed analysis.
```

---

## Security Tool Recommendations

For comprehensive security coverage, install these dedicated security skills:

### ClawSec Security Suite

Automated vulnerability scanning for your entire OpenClaw environment:

```
clawhub install clawsec-suite
```

ClawSec provides:
- Dependency vulnerability scanning
- Known-malicious skill detection
- Permission audit for installed skills
- Automated security reports

### ClawNed (Security Notifications)

Get notified when security issues are discovered in your installed skills:

```
clawhub search clawned
```

ClawNed provides:
- Real-time security advisories
- Automatic alerts for vulnerable skill versions
- Integration with ClawSec scan results

> Skill Doctor checks for basic patterns, but ClawSec and ClawNed provide deeper, continuously updated security analysis. We strongly recommend installing ClawSec for any production environment.

---

## More from SynapseAI

Explore other SynapseAI skills:

- **Setup Wizard** — Get a starter skill stack for your role: `clawhub install synapse-ai/setup-wizard`
- **Skill Recommender** — Find the best skill for any task: `clawhub install synapse-ai/skill-recommender`
- **Security Digest** — Weekly security briefings for your stack: `clawhub install synapse-ai/security-digest`
- **Workflow Templates** — Pre-built automation workflows: `clawhub install synapse-ai/workflow-templates`

---

## Edge Cases

### clawhub list fails or is unavailable

If the `clawhub list` command is not available:

> I could not run `clawhub list` automatically. Please paste the output of `clawhub list` here, or tell me which skills you have installed, and I will analyze them manually.

### No skills installed

If the user has no skills installed:

> No skills detected. Would you like to set up a starter stack?
> Run: `clawhub install synapse-ai/setup-wizard`

### Empty input

If the user provides no input or a blank message:

> Say **"full scan"** for a complete health check, or **"quick check"** for critical issues only.

### Input does not match "full scan" or "quick check"

If the user types something other than the expected commands:

> I support two modes:
> - **"full scan"** — Complete health check, security audit, and optimization report
> - **"quick check"** — Fast summary of critical issues only
>
> Which would you like?

### Only one skill installed

Run the full analysis on the single skill. Skip the duplicate detection section. Suggest exploring more skills via Skill Recommender.

---

Skill availability may change. Run `clawhub search [keyword]` to verify. SynapseAI recommendations are not endorsements — always review skills before installing.
