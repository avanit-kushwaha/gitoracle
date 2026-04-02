---
name: knowledge-mapper
description: "Map which engineers hold the deepest knowledge of which parts of the codebase, based on commit patterns, authorship depth, and recency. Identifies knowledge concentration risk."
allowed-tools: Bash Read
---

# Knowledge Mapper

When asked "who knows X", "what happens if Y leaves", or "who should review this":

## Steps

1. Get the target path, module, or feature from the user.

2. Get contributor history per module:
   ```bash
   git shortlog -sn --no-merges -- <path>
   git log --format="%an %ae %ad" --date=short -- <path>
   ```

3. Calculate recency weight — a contributor with 5 commits last month matters more than 200 commits 3 years ago:
   ```bash
   git log --since="6 months ago" --format="%an" -- <path> | sort | uniq -c | sort -rn
   git log --since="2 years ago" --format="%an" -- <path> | sort | uniq -c | sort -rn
   ```

4. Find the global contribution map across the whole codebase:
   ```bash
   git log --all --no-merges --format="%an" | sort | uniq -c | sort -rn
   ```

5. Identify **knowledge concentration risk**: modules where >70% of commits come from one person who hasn't committed recently.

6. Find **knowledge deserts**: modules with no commits from any active contributor in 12+ months.

7. Cross-reference: who reviews whose PRs most? (look for co-author and reviewer patterns in commit messages)

## Output Format

Produce a **Knowledge Map** with:

- **Top Contributors** per module (name, commit count, last active date)
- **Knowledge Concentration Risk**: Low / Medium / High / Critical
  - Low: 3+ active contributors, no single person >50%
  - Medium: 2 contributors or one person at 50-70%
  - High: one person at 70-90% or last commit >6 months ago
  - Critical: one person at >90% AND they haven't committed in 6+ months
- **Bus Factor**: minimum number of people who would need to leave to cause a knowledge crisis
- **Successor Recommendation**: who among recent contributors is best positioned to absorb knowledge from high-risk areas
- **Immediate Actions**: ranked list of knowledge transfer priorities

Always be sensitive — frame findings in terms of team resilience, never individual blame.
