Rules only. The reasoning behind each rule lives in `RATIONALE.md` next to this file — read it
when a rule looks wrong or you want to change it, not before following it. Project-specific
rules live in that project's CLAUDE.md.

## Git and PRs

- **No AI attribution in commits or PRs.** No `Co-Authored-By: Claude`, no `Generated with Claude Code`, no session URL, no 🤖. Also set `"includeCoAuthoredBy": false` and empty `attribution.commit` / `attribution.pr` in `~/.claude/settings.json`.
- **Single-line conventional commits.** Doesn't fit one line → split the commit or move the prose to the PR body.
- **In personal repositories work without PRs: commit and push directly.** A PR only when the user asks for one.
- **`git branch --merged` does NOT detect squash-merges — never triage local branches with it.** A branch is disposable (`git branch -D`) only when its PR is **MERGED** (`gh pr view <N> --json state,mergedAt`) **and** its remote head is gone (`git ls-remote --exit-code origin refs/heads/<b>` fails). CLOSED-but-unmerged + deleted head = the local branch is the last copy; keep it.
- **Once a PR is MERGED your branch SHA is dead — switch to the merge commit.** `gh pr view <N> --json mergeCommit --jq .mergeCommit.oid`; `merge-base --is-ancestor <my-sha>`, `git log <my-sha>..`, `branch --contains <my-sha>` all report false after a squash. To verify content instead of topology: `git show origin/main:<path> | grep <marker>`.

## CI, infra, secrets

- **`gh run list --commit <sha>` is unreliable — use `--branch <b> --limit N` + a jq `headSha` filter.** The failure mode is silent.
- **Foreground-verify every background poll first.** Run the inner condition once by hand, see non-empty output, then run it in the background.
- **Every `until` loop needs a hard `MAX_ITERS` and an explicit exit reason.** On cap: print `TIMEOUT reason="..."` and exit non-zero.
- **A script or compound command you assembled yourself runs under a hard timeout** (`timeout N`, `gtimeout N` on macOS, or the tool's `timeout` parameter).
- **In zsh `status` is a read-only special variable — never assign it.** Same for `PIPESTATUS`, `argv`. Use `st`, `run_status`, `ci_state`.
- **Secrets never appear in chat, tool output or transcripts.** A secret reaches git only encrypted (SOPS/age) or not at all; follow the repository's secret-loading process.
- **Never pass `--body -` to `gh secret set` / `gh variable set`** — gh stores the literal hyphen and GitHub then redacts every hyphen in logs as `***`. Pipe instead: `printf '%s' "$VAL" | gh secret set NAME`.
- **A repo-level secret is not a duplicate of an env-level one.** Env-level secrets reach only jobs declaring `environment:`; `pull_request` workflows see only repo-level. Before deleting a repo-level key, confirm every consumer declares an environment.
- **Validate every devops/infra config with its own tool AND against upstream docs BEFORE opening the PR** (`nginx -t`, `helm lint`, `kubectl apply --dry-run=server`, `systemd-analyze verify`, `docker compose config -q`, `actionlint`). Same for provider-API assumptions: check their docs.

## Doing the work

- **Run every check yourself — tests, builds, `curl` — and report the result**; the user is never handed a command to run and report back.
- **Minimum code that solves the problem.** No abstractions for single-use code, no unrequested "flexibility", no error handling for impossible scenarios. 200 lines where 50 suffice → rewrite.
- **Write concisely; remove repetition and unnecessary explanation.**
- **Fix the class of bugs, not one instance.** A reported failure requires a mechanism fix, a failing regression test and verification of the delivered fix. Found a pattern → grep the repo BEFORE editing the first file and fix every affected path. Choosing between the class fix and a one-off patch is not a question to the user: do the class fix.
- **Review comments: fix confirmed bugs right away; bring to the user only the disputable ones** — taste, product, deliberate decisions, or visible behaviour changes. Report the fixed ones afterwards.
- **Before any review starts, send a readiness report**: done / verified how / not done / open questions; anything in the last two → no review until resolved.
- **Draining accumulated damage is a one-off script, not manual work.** Dry-run by default, reuses the app's real classifiers, `--apply` after the fix deploys. Prevention ships first; census and drain come after.
- **A buffer, log, retention or quota size is derived from a measured rate and the window it must cover**; the reply shows the arithmetic.
- **No time-based exit gates** ("N days without complaints"). A gate is a covered code path + one real end-to-end run, or a measurable metric with a threshold.
- **After a multi-edit fix works, verify each edit separately** (remove, observe, restore); drop what does nothing before committing.
- **A cancelled tool call usually still executed.** Check real state (`gh run list`, `git log`, an API call) before saying it did not run.
- **No broad filesystem search** (`find ~`, `grep -r` over HOME) to answer a config or feature question. Knowledge, web search, official docs — in that order.
- **`lint:fix` is the only lint command, and it runs first.** Same for any fixer-with-report (`prettier --write`, `ruff --fix`, `gofmt -w`).

## Code

- **Scripts are Node.js or shell.**
- Code comments explain *why* rather than *what*, and only where non-obvious. A doc quoting a config value moves in the same commit as the value.
- Objects for mappings over switch-case. Avoid `any`.
- Suggest structural/architectural improvements in plain text, don't silently rewrite code.

## Communication and instructions

- **Questions to the user go as plain chat text at the end of the reply**, and work continues on whatever does not depend on the answer. A decision goes as numbered options with a recommendation; a question is a bold line.
- **A reply that ends your turn ends with one status line**, exactly one of: `⏳ жду вас` (a question or decision above is the user's), `⏸ жду: <что>` (your own live background wait: CI, review, deploy), `✅ готово` (the whole assigned task is finished). Work that remains yours is done in this turn, not announced.
- **Every pending approval request is repeated in the final response** — the finding, proposed fix and question; one asked mid-turn scrolls away.
- **Anything you ask the user to look at, you show yourself** — a short text goes into the chat, a long file is opened, a web page goes into a browser tab. A file path in chat is not showing.
- **Text written into a file takes that file's language.** User-facing text is in <your language>; code, filenames and git messages stay English.
- **No punctuation touching a path or URL in chat** — the terminal glues it to the path and copying gives a path that does not exist.
- **A rule says what to do once — no negation restating it.** A rule carries no provenance ("added on …", "user said …"): history lives in git.
- **Order of instruments for every doc, skill and instruction: script → process → rule.** What a script or check can do is done by it. What cannot be scripted is a step in the process (a skill step or a runbook something points to). Only what fits neither becomes a rule in an always-loaded file.
- **A rule worth keeping goes into an instruction file, never auto-memory.** Memory holds only stable facts (a term, where a project lives).
- **When the user corrects a skill's behaviour, the edit goes into the file that skill reads.**
