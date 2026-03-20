# SynapseAI Prompt A - Test Report

**Date:** 2026-03-20
**Skills Tested:** setup-wizard, skill-recommender, skill-doctor
**Test Criteria:** build/test-criteria.md
**Result:** ALL PASS

---

## Format Validation

| ID | Item | setup-wizard | skill-recommender | skill-doctor |
|----|------|-------------|-------------------|--------------|
| F-01 | File exists, non-zero | PASS (6441 B) | PASS (7507 B) | PASS (6580 B) |
| F-02 | Frontmatter (name, description, version) | PASS | PASS | PASS |
| F-03 | name format `^[a-z0-9][a-z0-9-]*` | PASS | PASS | PASS |
| F-04 | description length (20-200 chars) | PASS (151) | PASS (166) | PASS (146) |
| F-05 | description trigger verb | PASS | PASS | PASS |
| F-06 | Line count <= 500 | PASS (168) | PASS (244) | PASS (221) |
| F-07 | Security patterns | PASS | PASS | PASS (manual confirm: curl/wget in descriptive table only, not execution context) |

## Edge Case Validation

| ID | Item | setup-wizard | skill-recommender | skill-doctor |
|----|------|-------------|-------------------|--------------|
| E-01 | Slug consistency | PASS | PASS | PASS |
| E-02 | Cross-reference (synapse-ai/ in catalog) | PASS | PASS | PASS |
| E-03 | Catalog match (all slugs in skill-catalog.md) | PASS | PASS | PASS |
| E-04 | Fallback exists | PASS | PASS | PASS |
| E-05 | Empty input handling | PASS | PASS | PASS |

## Skill-Specific Tests

### setup-wizard

| ID | Item | Result |
|----|------|--------|
| SW-1 | GitHub slug (steipete/github) present | PASS |
| SW-2 | Security skill (clawsec-suite) in all 4 sets | PASS (Developer, Marketer, Solopreneur, Student) |
| SW-3 | Cross-promo install commands (skill-recommender, skill-doctor) | PASS |

### skill-recommender

| ID | Item | Result |
|----|------|--------|
| SR-1 | 8+ task-to-skill mappings | PASS (10 mappings) |
| SR-2 | Comparison sections | PASS (3 comparisons: Search, Note/Doc, Communication) |
| SR-3 | Fallback with clawhub search + awesome-openclaw-skills | PASS |

### skill-doctor

| ID | Item | Result |
|----|------|--------|
| SD-1 | Three grades (Healthy, Attention, Critical) | PASS |
| SD-2 | 5+ security pattern checks | PASS (7 checks) |
| SD-3 | clawsec and clawned mentions | PASS |

## Summary

| Metric | Value |
|--------|-------|
| Total tests | 24 |
| Passed | 24 |
| Failed | 0 |
| Manual review | 0 |
| Retries needed | 0 |
