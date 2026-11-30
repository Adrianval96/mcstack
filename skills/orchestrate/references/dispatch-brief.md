# Dispatch brief template

The brief must stand on its own. The subagent hasn't seen this conversation.

```markdown
## Goal
<the user's goal in one or two sentences: who it is for, and what changes for them>

## Slice
<ID in full and capability; for work with no ID, a short task name>. Approved by the user on <date>.

**PR size:** at most 300 changed lines per PR; over 200 needs a reason in How to review (rules/pull-requests.md).
**Steps:** <one PR, or the stack you expect: each step a thinner vertical that works on its own. The developer confirms or revises it before writing code>

## Definition of done (observable)
<copied verbatim from the slice>

## Excludes
<copied verbatim from the slice>

## Starting state (verified <date>)
<what exists today, with file paths and PR numbers. Only facts you checked in step 1>

## Approach
<files to touch, the shape of the change, and the tests expected. Leave out anything the developer can decide>

## Conventions
- Project instructions: <path to the repo's CLAUDE.md or AGENTS.md>
- Rules: <absolute paths to rules/delivery.md, rules/engineering.md, rules/testing.md and rules/pull-requests.md>
- Branch: <name matching the project's branch convention>
- Test command: <the project's agreed command, exactly>

## Project guidelines
<the rules from step 2 that apply to this slice, quoted as written, each with the note or file it came from. Or "none: follow the repo's CLAUDE.md">

## Prior rounds
<for a fix round: the earlier briefs, every directive since, and the previous report. Otherwise "none">

## Report back
Use the Report format in your agent definition.
```
