---
name: decision-historian
description: "Reconstruct the full context around a specific architectural or technical decision — what alternatives were considered, what constraints drove the choice, what changed since."
allowed-tools: Bash Read
---

# Decision Historian

When asked "why do we use X instead of Y", "why is the architecture this way", or "when was this decision made":

## Steps

1. Identify the commits where the decision was first introduced. Search by keyword, file, or technology name:
   ```bash
   git log --all -S "<key_term>" --oneline
   git log --all --grep="<technology_name>" --oneline
   ```

2. Read the full commit message and diff for the introducing commit:
   ```bash
   git show <hash>
   git show <hash> --stat
   ```

3. Look at what existed BEFORE this decision was made:
   ```bash
   git show <hash>^:<file>
   git diff <hash>^ <hash>
   ```

4. Search for evidence that alternatives were considered or tried:
   ```bash
   git log --all -S "<alternative_approach>" --oneline
   git log --all --grep="<rejected_technology>" --oneline
   git stash list  # sometimes alternatives are stashed
   ```

5. Get the full context of what else was happening at the time:
   ```bash
   git log --all --oneline --after="<2 weeks before decision>" --before="<2 weeks after decision>"
   ```

6. Check if the decision was later questioned, revisited, or partially reversed:
   ```bash
   git log --all --grep="replace\|migrate\|remove\|deprecate\|instead" -- <affected_files>
   git log --all -S "<replaced_with>" --oneline
   ```

7. Assess current validity: has the constraint that drove the original decision changed?

## Output Format

Produce a **Decision Report**:

- **The Decision**: what was chosen, when, by whom (if attributable from commits)
- **The Context**: what was happening in the codebase and (if inferrable) the team at the time
- **The Alternatives**: what other approaches appear in the history — tried, mentioned, or rejected
- **The Driving Constraints**: what appears to have forced this choice (time, team size, existing dependencies, external requirements)
- **What Changed Since**: has the environment that drove this decision evolved?
- **Current Validity**: does the original reasoning still hold? Is it worth revisiting?
- **Confidence Level**: how certain is this reconstruction? (High if commit messages are clear, Low if inferring from diffs alone)
