---
name: debt-detector
description: "Surface technical debt hidden in git history — not static analysis, but debt patterns revealed by how code changed over time. Finds acknowledged debt, hidden churn debt, and architectural debt."
allowed-tools: Bash Read
---

# Debt Detector

Technical debt has a git signature. Static analysis finds what the code looks like. Git history finds what the code *has been through*. These are different.

## Steps

1. Find **acknowledged debt** — debt the team knew about:
   ```bash
   git log --all --grep="TODO\|FIXME\|HACK\|temp\|quick fix\|hotfix\|workaround\|kludge" --oneline
   ```

2. Find **churn debt** — files that change constantly (high churn = hidden complexity or instability):
   ```bash
   git log --all --no-merges --name-only --format="" | grep -v "^$" | sort | uniq -c | sort -rn | head -20
   ```
   Files in the top 10% of churn that aren't config or auto-generated are your highest-risk modules.

3. Find **revert debt** — decisions that were reversed and may signal systemic instability:
   ```bash
   git log --all --grep="revert\|rollback\|undo" --oneline
   ```

4. Find **the boomerang** — features added, removed, then re-added (architectural indecision):
   ```bash
   git log --all --diff-filter=D --summary --oneline | grep "delete mode"
   ```
   Then check if those files or their equivalents were later re-created.

5. Find **crisis debt** — code written during obvious emergencies that was never cleaned up:
   ```bash
   git log --all --grep="urgent\|emergency\|critical\|broken\|down\|outage" --oneline
   ```
   Check: were these commits followed by cleanup commits? Or did the hack become permanent?

6. Find **deadline debt** — patterns around release tags and crunch periods:
   ```bash
   git log --all --tags --simplify-by-decoration --pretty="format:%d %ad %s" --date=short
   ```
   Look for a spike in commit volume and hotfix language around each release.

## Output Format

Produce a **Debt Registry**:

For each debt item:
- **Module/File**: what is affected
- **Debt Type**: Acknowledged / Churn / Architectural / Crisis / Deadline
- **Evidence**: specific commit hashes that prove it
- **Age**: how long has this debt existed?
- **Trajectory**: getting better, stable, or getting worse?
- **Risk Level**: Low / Medium / High / Critical
- **Suggested Priority**: when this should be addressed

End with a **Debt Summary**: overall codebase health score based on distribution of debt types and ages.
