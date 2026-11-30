# Why the rules are the way they are

This file is not loaded automatically: the agent reads it when a rule looks wrong or someone wants to change it. That keeps the main file short and cheap in context.

## Why everything the agent reads is in English

Every always-loaded file is resent with every request. Cyrillic costs more tokens than English for the same meaning (measured on this file: see README), so the rules, this rationale and the interview prompt are in English. The agent still answers in the user's language — that is a rule inside the file, not the file's language.

## Leak gate before every commit

Agents leak more readily than people. They paste a token from the chat into a config "to make it work", commit `.env` together with everything else, copy a real hostname or a colleague's name into an example, or read "publish my rules" as "publish my whole config". The agent does not notice — it did what it understood. A pre-commit check catches this regardless of who made the commit: gitleaks finds secrets by pattern, and the private word list catches names, hosts and paths no pattern knows. A secret that reached a public repository is compromised even after deletion: it stays in forks, caches and history.

## Single-line commits, no AI attribution

Agents generate text too easily, and later they read it back: every `git log`, `git show` and `gh pr view` lands in some agent's context. A multi-paragraph commit body or a signature block on every commit is noise the next session wades through to find the one line that matters. Keep the history dense: one line per commit, the reasoning in the PR body or project docs, read only when needed. For the signature the rule alone is not enough: the same setting is in `settings.json`, and a git hook strips it if it slips through.

## Squash-merge and dead SHAs

With squash-merge the branch's commits never land in `main` verbatim, the branch stays in `--no-merged` forever, and ancestry checks after the merge say "no" for a change that shipped perfectly. The agent reads it as "my commit was dropped" and raises a false alarm.

## `gh run list --commit`

The `--commit` filter returns nothing for runs that exist. The failure is silent, hence the unconditional ban. The reliable form:

```bash
gh run list --branch main --limit 30 --json status,conclusion,workflowName,headSha \
  --jq '[.[] | select(.headSha==$sha)] | .[]'
```

## Verify a background wait by hand first

A broken background wait loop burns time invisibly — you notice an hour later. So no loop goes to the background until its condition has worked once by hand, and every loop has an iteration cap.

## zsh `status`

A script with `status=$(...)` dies with `read-only variable: status`, and in the background that looks like "CI failed" while CI passed.

## `--body -` in `gh secret set`

GitHub masks every occurrence of a secret's value in logs. A secret whose value is `-` turns every hyphen into `***`: command arguments break, step outputs arrive empty, and the errors point anywhere but the cause. One such case blocked all deploys for about 12 hours.

## Repo-level vs environment secrets

Deleting a "duplicate" repo-level secret breaks checks on every open PR, and it does not look related to the deletion.

## Validate infra configs before the PR

A config error caught on deploy after merge costs a whole extra review cycle. `nginx -t` catches it in a second.

## One-off script instead of manual cleanup

Manual repair does not scale, is not reviewable and silently skips rows: the moment you write "then manually…", write a script. A permanent "cleaner" built into the app for an old bug becomes legacy the day the fix ships. A census of the damage taken before the fix ships is stale at once and delays the fix itself.

## Verify each edit separately

"Five edits, it worked after the fifth" does not mean all five are needed. Unverified leftovers are crutches that complicate the system and mislead future debugging.

## No broad disk search

It has never produced a useful result: slow and noisy.

## `lint:fix` first

The fixer fixes and reports the rest in one pass. Running the linter before it spends a run on errors the fixer would remove silently.

## No time-based gates

"Seven days without complaints" with one user proves nothing: what does not work now will not work in a week. A gate is a covered code path plus one real run, or a metric.

## Punctuation next to paths

The terminal glues a period to the path, and the copied path does not exist. The trap is a final line like "Done — path.".

## Script → process → rule

Every rule in an always-loaded file costs context in every session and is still sometimes broken. A script does not forget; a process step is read only at the moment it is needed. Only what fits neither goes into the file.
