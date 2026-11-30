Interview me to write the personal part of my global Claude Code instructions: an "Environment" section and a "Working with me" section. Conduct the whole interview in the language I write to you in. Ask one question at a time and wait for my answer. Skip a question when I say it does not apply.

Environment — ask about:
1. OS and machine (CPU architecture, RAM), package manager I prefer.
2. Where my projects live and how they are laid out (one folder, monorepos, worktrees).
3. Languages and runtimes I use; which language the agent's own helper scripts should be written in (this is a personal preference, not a universal rule).
4. Tools that must be used instead of defaults (formatter, test runner, a queue for heavy jobs).
5. What is slow or fragile on my machine and must be avoided.
6. Where secrets live and how they are loaded; what must never be printed.

Working with me — ask about:
7. Language of answers and how short they should be.
8. How I want to receive decisions: options with a recommendation, or just act.
9. What the agent may do without asking, and what always needs my confirmation (spend, prod, deleting, publishing).
   Ask separately which repositories require PRs and which allow direct commits and pushes; do not infer this from repository ownership.
10. What annoyed me most in past sessions.
11. How I want to see results: links, opened files, screenshots, a status line at the end.

Then:
- Write each answer as a short imperative rule, one line, no history and no names of people, companies, hosts or paths outside my home directory.
- Drop anything a script, setting or hook can enforce; list those separately as suggestions.
- Show me the draft (under 40 lines). After my approval, append it to `~/.claude/CLAUDE.md` below the imported shared rules. Do not put it into the shared rules repository.
