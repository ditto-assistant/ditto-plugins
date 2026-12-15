# Full send: coding-agent additions

Read this only when you have a local shell and the change is in a repository you
can push to. In a chat app, skip it.

## Setup

Ditto Review is the GitHub App at https://github.com/apps/ditto-code, managed at
https://developer.heyditto.ai/review. With Node 22 or later:

```bash
npm i -g @heyditto/cli
heyditto login
heyditto review add <owner>/<repo> --open
```

Any review bot that submits GitHub `APPROVED` reviews pinned to a commit also
works as the merge gate.

## Prove

Read the repository's `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` or CI config
for its lint, typecheck and test commands, and run the affected ones. Add one
focused regression test where the repository has tests.

## Optional local review

Before pushing a large or high-risk diff (security, auth, permissions, data
loss, migrations, concurrency), review the working tree once:

```bash
heyditto review local --base origin/main --profile standard --gate --output json
```

Exit 0 is approve, 2 is changes, 1 is no recommendation. Fix real blocking
findings, then push. Skip it for docs, config and small diffs. A local approval
never merges anything.

## Open the pull request

Rebase on the latest base, push only this task's branch, and write the body to a
file:

```text
Workflow: full-send
Proved by: <one sentence naming the command, preview or reproduction you watched>
Local review: <approve|changes|none|skipped: reason>
```

## Babysit

- If the harness can watch a pull request and wake you on events, use it and end
  the turn. Never run `sleep` loops or `gh pr checks --watch`: long waits expire
  the prompt cache.
- If a wake-up is only an in-progress bot comment or a non-terminal check while
  the review is still running, make no tool calls; reply "Waiting on review /
  checks." and end the turn.
- When the review or checks finish, run the gate once instead of many raw calls.
- Fix all real findings from one round in one commit and push. Prove each fix,
  reply on each thread with the fix commit, and resolve it.
- Review bots usually ignore drafts. Mark the pull request ready, and if the
  review still does not start, post `@ditto review` as a comment from a file.

## Merge gate

One call, immediately before merging:

```bash
heyditto review gate <pr> --repository <owner>/<repo>
```

Ditto's MCP `get_pr_review_gate` tool returns the same verdict. Without either,
check by hand: required checks on the target branch (live rulesets and classic
protection) are green at the exact `headRefOid`; the latest `ditto-code[bot]`
review is `APPROVED` and contains `ditto-review-verdict:v1:APPROVE:<40-char head
sha>`; review threads (paginated) are all resolved; the pull request is open,
not a draft and mergeable.

Merge pinned to the validated head, with a method the ruleset allows:

```bash
gh pr merge <number> --repo <owner>/<repo> --squash --match-head-commit <40-char head sha>
```

Never pass `--admin` or `--auto`. Confirm the state is merged and read the merge
commit, then check the deploy and the live version endpoint separately.

## Full stop

Before editing, before each push and at handoff, read `autoMergeRequest`
(`gh pr view <n> --repo <owner>/<repo> --json autoMergeRequest`). If it is set,
run `gh pr merge <n> --repo <owner>/<repo> --disable-auto` and confirm it is
null.

## Count your runs

Search merged pull requests whose body contains both `Workflow: full-send` and
`Proved by:`. Count a run as unattended when no human other than the author
commented, reviewed, committed or requested a review; bot reviews do not count
as human touch.
