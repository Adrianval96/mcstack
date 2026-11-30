# Pull request rules

These rules apply to Developer and Debugger when they open a PR, and to Reviewer when it checks one. A PR is read by a human who decides whether to merge. Write for that person: they haven't seen the brief, the conversation or your session.

## Before you open it

- **The work is complete and the brief asked for a PR.** Never open one to save progress.
- **It's one vertical slice.** If the body would have to explain why new code has no callers, it's a layer PR. Stop and report instead of opening it.
- **It's at most 300 changed lines,** unless it's a step that can't be split any thinner (see Size and stacking). Over 200 needs a reason.
- **A migration was run locally** (up, down, then up again) against a real database, and the app still loads. If you couldn't run it, don't open the PR; report why.
- **Tests, type-check and lint pass** with the project's commands, in this session.

## Size and stacking

**No PR goes over 300 changed lines; over 200 is a warning.** Count the added lines in `git diff --numstat <base>...HEAD`, where the base is the branch the PR targets. Tests and CSS count. Migrations, generated files and lockfiles don't. Measure each PR before you open it, not after. A PR of 201 to 300 lines opens, and its How to review says why it can't be thinner. Over 300, it doesn't open: deliver it as a stack, unless it's a step that can't be split any thinner (step 4).

**Plan the PRs before you write any code.** If the slice won't fit under the cap, it's still one dispatch: you build all of it in one pass, but deliver it as a stack of PRs.

1. **Write the step plan first.** Each step is a thinner vertical slice of the same capability that works end to end on its own (see `delivery.md`): if only that step merges, the default branch is at least as good as before, and nothing that works today stops working or loses content. For example: an empty page at its route, then the gallery on it, then the frame numbering. Never split by layer.
   Replacing something that works is different. If the replacement can't fit under the cap, build it behind the project's feature flag, off by default. The top step switches it on and deletes the old version and the flag. New functionality follows the flag rule in `engineering.md`.
2. **One branch per step,** each cut from the branch below it. Use the brief's branch name with a `-<n>` step suffix.
3. **Open each PR on the branch below:** `gh pr create --base <branch below>`. The bottom PR targets the default branch.
4. **If one step can't be split any thinner and still work end to end,** that one PR goes over the cap. Never split it by layer to get under. In How to review, say what the smallest working piece is and why nothing thinner works on its own.

**Stack only the steps of one slice.** Every other PR branches from the default branch, even when its slice builds on one that hasn't merged yet: wait for that merge instead. Repos squash-merge, and a PR stacked on another slice's branch has to be conflict-merged every time something below it lands, which makes it impossible to review.

**A stack merges bottom up, once every PR in it has been reviewed and approved.** Squash-merge the bottom PR into the default branch, and GitHub retargets the next PR to it. The squash rewrites the history under the PRs above, so before you merge the next one, rebase it onto the default branch (`git rebase --onto origin/<default> <old base> <branch>`, then `git push --force-with-lease`). Repeat up the stack.

## Title

Follow the format of the repo's recent merged PRs (run `gh pr list --state merged --limit 10`). With no history, use `<type>: <the change, in user terms>`. Name what changes for the user, not the files touched.

**End the title with the task from the brief's Slice line, in parentheses:** the ID in full (`(SHOP-09k-b)`, never `(09k-b)`), or the task name when there's no ID. A bug logged as an issue uses its number (`(#123)`), and the body says `Fixes #123` so the merge closes it. Every PR carries one, so the reviewer can trace it to the plan and anyone can find it by searching the ID.

> [Change] Hide variants Printful never confirmed from the shop (SHOP-09k-b)

In a stack, add the step and the stack size after the task, so every PR in the stack stays traceable: `(SHOP-09k-b, 2/3)`. The title names what this step adds.

## Body

Use these sections, in this order. Leave a section out only when it would say nothing; write "none" where the absence is information (no migration, nothing left out).

```markdown
## Stack
<Only in a stacked PR. First line: "Stacked on #<n>: merge that first", or "Bottom of the stack" for the first PR. Then every step, bottom first, with its PR number and one line on what it adds, marking this one.>

## Why
<The same task as the title (ID in full, or the task name) and what breaks or changes for the user without this. One or two sentences.>

## What changed
<The behaviour first, then the mechanism. Group by concern, not by file. Name a file only where the reviewer needs to find it.>
- Migration: <yes, and what it does / none>
- Config, env vars, feature flags, dependencies: <each change / none>

## Definition of done
- [ ] <each item, copied from the brief. Tick only what you checked yourself, and say how. In a stack, mark the items a later step delivers with that step's PR.>

## How to review
<Where to start reading, and the one or two places where a mistake would hide. For a wide mechanical change, the command that proves the pattern holds everywhere.>

## How to test
<Steps a person can follow on the preview: the page or URL, what to do, what they should see. A table when there are several cases. Any flag, data or account the test needs.>

## Tests
<The cases you added, as behaviour: what each one covers, including edge cases and error paths. Then what no test covers, and why.>

## Not verified
- [ ] <each thing you couldn't check, and what it would mean if it fails. "If X, don't merge" when it's a merge risk.>

## Left out
<The brief's exclusions, plus anything you noticed and deliberately didn't do.>
```

## Writing

- **Lead with the answer.** The first sentence of each section says the thing; no "this PR aims to".
- **Prose for reasons, lists for enumerable things.** No trailing summary, no marketing words, no emoji.
- **Label every claim.** Say what you measured, what you inferred and what you're guessing. "Inference, not proven" is a useful sentence.
- **Put merge risks where they'll be seen.** Anything unverified that could break production goes in Not verified, never inside a list of things that passed.
- **Write the PR as a description of the change, not as the user speaking.** Replies, review requests and mentions stay off-limits (see `delivery.md`).

## After a fix round

Rewrite the sections the fix changed so the body matches the diff as it is now. Don't append a changelog of rounds. Tick or untick Definition of done items to match what you checked on the final diff.

In a stack, fix the lowest PR the finding touches, then rebase each branch above onto the one below it, push with `git push --force-with-lease`, and measure them again.
