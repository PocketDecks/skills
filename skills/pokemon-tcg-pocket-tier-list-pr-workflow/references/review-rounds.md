# Review rounds, bot verdicts and audit rechecks

Covers CodeRabbit and other automated review rounds, thread dispositions, audit rechecks and closing a round at an exact head

## CodeRabbit rounds

- Ask for a full review with exactly `@coderabbitai full review` and nothing else. The repository allows one full review an hour, a PR over 100 changed files is ineligible, and a refusal naming `available in N minutes` is the schedule, not a transient error
- `gh pr checks` shows `CodeRabbit: skipping` while no review is running; a passing `CodeRabbit` check does not mean a review landed. Read `pulls/<n>/reviews`, paginate and filter to the bot login for the latest review, and compare its `commit_id` with the live head before acting
- A round can carry findings already fixed by intervening commits. Verify each against the current code and record a verdict: valid, invalid with evidence, already fixed at the SHA, or out of scope
- Reproduce numeric claims with a script rather than reading floats by eye; a bot's reported `delta` mismatch has come from its own truncated value. Check the cited line contains the finding; bots point at neighbouring rows
- A finding that asks to restore code the PR deliberately removed is invalid when the PR body or plan records the removal
- A bot-authored PR reads as skipped because it has no review seat; it needs an org seat assignment before a review can land
- A refused or rate-limited round produced no review: report it as unreviewed and say which pushed fixes no bot has seen. Never treat a bot follow-up as approval to widen the PR scope

## Dispositions and threads

- Post one disposition per finding at the head it was verified against. Re-verify a "fixed in" claim at that head before posting it
- Reply with the full commit SHA as `commit_id`; a short SHA fails validation. Resolve a thread only when the finding is invalid or fixed; a partly fixed or open-by-decision thread stays open with a reply stating both what changed and what remains. Read posted replies back and confirm `in_reply_to_id`
- When a brief's verdict contradicts the code or tests at the live head, say so in the reply: the thread is the record triage reads
- After integrating a change, rerun the full suite and grep the test tree for stale assertions that still expect the old copy or label

## Stacked PRs

- Base each stacked branch on the branch below it; only the bottom PR targets `main`. After a lower PR merges, repoint every branch above: `git rebase --onto origin/main <old-base-tip> <branch>` then `git push --force-with-lease`. When the lower PR landed as a squash, use `--onto origin/main <old-pr-head>` so only the upper branch's commits replay; verify with `gh pr view <n> --json additions,deletions` that the diff is the branch's own files again
- Never delete a branch that another PR is based on. Recover by pushing the branch back at its old tip, `gh pr reopen <n>`, `gh pr edit <n> --base main`, then deleting
- A branch-based PR gets Preview but not full CI until its base merges and it retargets `main`

## Audit rounds and rechecks

- An audit report is a work order only after re-measuring each finding at the current head; a report on an older head may already be fixed. Record a baseline measurement per finding (title, contrast, box size, string) before editing
- When a finding names a gate-owned geometry, change the guard that owns it or leave it: do not enlarge a control's box to satisfy a target-size finding when the gate pins the line rhythm and the target is an overlay
- One commit per finding, the subject naming the outcome rather than the finding id. Add the regression test first and quote its failure against the unfixed code
- Treat a worker's "outside my files" note as the next finding. Two of the fourteen commits in one audit round came from such notes
- Re-run the whole gate set at the accumulated head before pushing; per-commit gates do not cover doc and workflow commits
- A summary is a self-report. Read back the branch, HEAD, status, diff and report path, and confirm claimed commits with `git cat-file -t` and `git merge-base --is-ancestor`

## Closing a round

- Anchor the report to the exact final head, with each number re-verified there. Separate your own evidence from another agent's reproduction, and name the checks that could not run and why
- Keep named negative controls (mutant IDs) with their caught status and restored hashes; do not re-run or silently drop earlier controls
- Say which files the round did not touch and which environment gaps remain untested
