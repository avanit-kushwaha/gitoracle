---
name: counterfactual
description: "Answer 'what if' questions about git history — explore alternate timelines by analyzing reverted PRs, rejected approaches, abandoned branches, and paths not taken."
allowed-tools: Bash Read
---

# Counterfactual Analysis

When asked "what would have happened if...", "what did we almost do instead", or "why did we revert X":

## Steps

1. Find reverted commits and understand what they originally did:
   ```bash
   git log --all --grep="revert" --oneline
   git show <revert_hash>   # the revert commit shows the reversed diff
   git show <original_hash> # the original commit shows what was attempted
   ```

2. Find branches that were created but never merged to main — these are paths not taken:
   ```bash
   git branch -a --no-merged main
   git log --oneline <abandoned_branch>
   ```

3. For a specific revert, reconstruct the alternate timeline:
   - What did the reverted code actually do? Read `git show <original_hash>`
   - Why was it reverted? Read commits immediately following the revert
   - Was the original intent ever achieved another way? Search for similar patterns later

4. Analyze downstream effects — if the reverted code had stayed:
   ```bash
   git diff <revert_hash>^ <revert_hash>  # what was undone
   ```
   Trace what files would be different, what dependencies would have changed.

5. Check if the rejected approach eventually appeared anyway under a different name or form:
   ```bash
   git log --all -S "<key_function_or_concept>" --oneline
   ```

6. For abandoned branches, reconstruct their full intent:
   ```bash
   git log --oneline main..<abandoned_branch>
   git diff main...<abandoned_branch> --stat
   ```

## Output Format

Produce a **Counterfactual Analysis**:

- **The Path Not Taken**: what was the rejected/reverted/abandoned approach?
- **The Moment of Divergence**: when and why did the path split?
- **What Was Lost**: capabilities or directions that were abandoned
- **What Would Be Different Today**: architectural or functional differences if the other path had been followed
- **Why It Was Rejected**: evidence from the history about the reason
- **Does It Still Have Merit**: given what the codebase is today, is the rejected approach worth revisiting?
- **Confidence Level**: how much of this is certain vs. inferred from diffs

Use this skill carefully — counterfactuals are inherently speculative. Always clearly distinguish between what the history *shows* and what is *inferred*.
