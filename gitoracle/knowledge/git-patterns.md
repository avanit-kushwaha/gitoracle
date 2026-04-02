# Git Patterns Reference

This knowledge base helps GitOracle recognize and interpret common patterns in git history.

## Commit Message Patterns

### Crisis Commits
Keywords: `hotfix`, `urgent`, `CRITICAL`, `fix broken`, `emergency`, `prod down`, `outage`
Meaning: Code written under acute pressure. High probability of technical debt. Check if cleanup commits followed within 1-2 weeks.

### Deadline Commits  
Keywords: `temp`, `quick`, `WIP`, `for now`, `TODO`, `hack`, `workaround`, `just to ship`
Meaning: Developer was aware of the shortcut and flagged it. These are the "honorable debts" — acknowledged but not yet paid.

### Regret Commits
Keywords: `revert`, `undo`, `rollback`, `oops`, `whoops`, `mistake`, `wrong`
Meaning: A decision was reversed. High value for counterfactual analysis. Always investigate the original commit AND what replaced it.

### Architectural Shifts
Keywords: `refactor`, `redesign`, `rethink`, `migrate`, `replace X with Y`, `moving to`, `switching from`
Meaning: A deliberate direction change. These are the most valuable commits for decision history — read the full message carefully.

### Knowledge Transfer Commits
Keywords: `docs`, `document`, `README`, `explain`, `clarify`, `comment`
Meaning: Someone felt the code needed explanation — often a sign that the original author anticipated they wouldn't be around to answer questions.

## Churn Risk Thresholds

| Commits per year | Risk Level | Meaning |
|-----------------|------------|---------|
| 1-5 | Low | Stable, low-touch module |
| 6-20 | Medium | Active development, normal |
| 21-50 | High | Frequent changes — complexity or instability |
| 50+ | Critical | This file is a battlefield — investigate immediately |

## Knowledge Concentration Risk Matrix

| Single-author % | Last commit age | Risk |
|----------------|----------------|------|
| <50% | Any | Low |
| 50-70% | <6 months | Medium |
| 70-90% | <6 months | High |
| >90% | Any | Critical |
| 50-90% | >12 months | Critical |

## The Boomerang Pattern

A feature that was added → deleted → re-added indicates architectural indecision. 
Look for: file creation commit → `git log --diff-filter=D` showing deletion → new file with similar name/purpose.
This pattern often means the team never resolved the underlying design question.

## The Silent Module

A module with zero commits in 12+ months is not necessarily stable — it may be:
1. Truly stable and well-designed (positive)
2. Feared by the team (nobody touches it because it breaks) — check if it's referenced in "hotfix" commits for OTHER modules
3. Forgotten and bit-rotting (check if its dependencies are still current)
