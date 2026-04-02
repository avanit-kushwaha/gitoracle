---
name: git-archaeology
description: "Analyze git commit history to recover the 'why' behind code decisions. Surfaces the narrative arc of how a file, module, or feature evolved over time."
allowed-tools: Bash Read
---

# Git Archaeology

When asked to explain why code looks the way it does, or to recover the history of a decision:

## Steps

1. Ask the user for the target file, module, or feature they want to understand.

2. Run `git log --follow --stat <file>` to see the full lifecycle of a file including renames.

3. Run `git log --all --oneline --graph` to understand the branching context around major changes.

4. Read the commit messages and diffs of the 5 most significant commits:
   ```
   git show <hash>
   git show <hash> --stat
   ```

5. Use `git blame <file>` to map which commits introduced which lines and when.

6. Look for patterns in commit messages:
   - **Crisis language**: "hotfix", "urgent", "broken", "critical", "emergency"
   - **Deadline language**: "quick", "temp", "WIP", "TODO", "for now", "hack"
   - **Design language**: "refactor", "redesign", "rethink", "migrate", "replace"
   - **Regret language**: "revert", "undo", "rollback", "fix fix", "oops"

7. Identify the inflection points — commits where the direction of the file fundamentally changed.

8. Synthesize the narrative.

## Output Format

Produce a **Code Biography** with these sections:

- **Origin**: When was this file/module created, by whom, and what was its stated purpose?
- **Key Inflection Points**: The 3-5 commits that most changed its direction, with dates and context
- **Crisis Moments**: Times when the code was touched under obvious pressure
- **Current State Explained**: Why it looks the way it does *given its history*
- **Open Questions**: What the history cannot explain — things that may need direct human knowledge to recover

Always cite specific commit hashes and dates for every claim.
