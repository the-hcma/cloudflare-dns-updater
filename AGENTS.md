# AGENTS.md — Ground Rules for cloudflare-dns-updater

This file defines the standards for all contributors (human or AI) working on this codebase. Every change must comply with these rules before it is considered complete.

---

## Project

Python CLI (`cloudflare-dns-updater`) that discovers external IPv4/IPv6 addresses and upserts Cloudflare A/AAAA records.

- Package import path: `dns_updater` under `src/` (repo name is `cloudflare-dns-updater`).
- Console command: `cloudflare-dns-updater` (hyphens).
- Config env: `CLOUDFLARE_DNS_UPDATER_CONFIG`; token env: `CLOUDFLARE_API_TOKEN`.
- Do not commit `config.json` or API tokens.

---

## Session Startup

- At the **start of every agent session**, before acting from assumed conventions, read this `AGENTS.md` in full, then read every `alwaysApply: true` rule under `.agents/rules/*.md` (plus any whose `globs` match files you will touch) — `AGENTS.md` and `.agents/rules/` together are the contract (`.cursor/rules/*.mdc` are Cursor injection shims only). `CLAUDE.md` (a `@AGENTS.md` import), `.github/copilot-instructions.md` and `.github/instructions/agents-rules.instructions.md` are thin shims so Claude Code and Copilot reach the same guidance.
- Markdown files you commit, this one included, use one physical line per paragraph, list item and blockquote, with no hard line breaks (see `.agents/rules/github-content-formatting.md`).

Before creating any branch or writing code, initialize the session from the repository root using [repository-helpers](https://github.com/the-hcma/repository-helpers):

```bash
~/work/ai/repository-helpers/scripts/dev/start-development --refresh
~/work/ai/repository-helpers/scripts/dev/start-development --worktree <stack-name> --no-interactive
```

- **`--refresh`** (first): syncs `main` (`gh stack sync`), prunes merged worktrees and branches, pulls latest `main`, then exits.
- **plain / `--worktree`** (second): repeats sync/cleanup, then creates or resumes a worktree under `.worktrees/<stack-name>-wt`.
- AI agents must always pass **`--no-interactive`** and an explicit **`--worktree`** name.
- Do not manually create worktrees or run `gh stack sync` separately — `start-development` is the single entry point for new work.

---

## Language & Runtime

- **Python ≥ 3.12** (`.python-version`, `requires-python = ">=3.12"`).
- Use **modern typing**: `list[str]`, `str | None`, not `List[str]` / `Optional[str]`.
- Every new module starts with `from __future__ import annotations`.
- Every public function and method has complete type annotations. **mypy** (`strict = true`) enforces this.
- **Only `uv`** for Python dependency management. Never `pip` directly.
- The lock file (`uv.lock`) must always be committed.
- **Remote timeouts and bounded retries:** `.cursor/rules/remote-timeouts-retries.mdc` (`alwaysApply`, org rule — template sync [repository-helpers#570](https://github.com/the-hcma/repository-helpers/issues/570)). Every `requests` call and the `Cloudflare` SDK client sets an explicit finite timeout; the SDK's bounded `max_retries` cap stays in place; any hand-rolled retry is capped/budgeted, backed off, transient-only, and never re-sends a non-idempotent write.

---

## Development

```bash
uv sync --group dev
uv run ruff check .
uv run ruff format .
uv run mypy src/dns_updater
uv run pytest
```

Hermetic tests (CI default):

```bash
uv run pytest -m "not integration"
```

---

## Commits, Stacking & Pull Requests

> See [`.agents/skills/gh-stack/SKILL.md`](https://github.com/the-hcma/repository-helpers/blob/main/.agents/skills/gh-stack/SKILL.md) in repository-helpers for the full stacking workflow, and `.agents/rules/stacking-tool.md` for the marker contract.

- This project stacks branches with **GitHub Stacked PRs** (`gh stack`), as declared in `.github/stacking-tool`.
- **Worktree-per-stack.** Every new stack is created via `start-development --worktree <name> --no-interactive`.
- Never work directly on `main`. Create stacked branches with `gh stack init <stack>/<description>` / `gh stack add`.
- Keep each branch focused on one logical change.
- Submit with `scripts/dev/submit-stack` (or `gh stack submit --auto --open --remote origin`); PRs are published, not drafts.
- Merge only after the user explicitly confirms, and only with `${REPOSITORY_HELPERS_DIR:-$HOME/work/ai/repository-helpers}/scripts/dev/merge-stack --pr <n>` from the PR's worktree: it picks the right command for the repository's merge setup (`gh stack merge` for a stacked PR, the merge queue or auto-merge otherwise) and confirms the enqueue. For a PR in a gh stack, pass the top PR's number and run it from that stack's worktree: it refuses a lower layer, and it lands the top PR and every open PR below it, so name those PRs and get confirmation for the whole stack first. Do not call `gh pr merge` or `gh stack merge` by hand, do not add the `merge-it` label, and do not pipe the command through `tail` or `head`: read its exit status and output.
- Follow **Conventional Commits**: `feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`.
- PR descriptions must include **Summary** and **Test plan** at minimum.

---

## Repository Practices

Run from [repository-helpers](https://github.com/the-hcma/repository-helpers):

```bash
scripts/check-repo-practices --repo the-hcma/cloudflare-dns-updater --suggest
```

---

## CI Checks (all must pass)

CI lives in `.github/workflows/ci.yml`:

```
uv run ruff check .
uv run ruff format --check .
uv run mypy src/dns_updater
uv run pytest -m "not integration"
```

No PR may be merged with a failing CI check.

---

## Pre-Commit Checklist

- [ ] `uv run ruff check .` and `uv run ruff format .`
- [ ] `uv run mypy src/dns_updater`
- [ ] `uv run pytest -m "not integration"`
- [ ] No secrets or `config.json` in the diff
- [ ] Commit message follows Conventional Commits

## Review workflow

Ship a PR with the repository-helpers tools, never with hand-rolled `gh` calls (`rh="${REPOSITORY_HELPERS_DIR:-$HOME/work/ai/repository-helpers}"`):

1. Before each push batch run `"${rh}/scripts/dev/pre-pr-checks"` from your stack worktree and require exit 0. Submit with `"${rh}/scripts/dev/submit-stack"`.
2. After CI is green run `"${rh}/scripts/wait-for-agent-review" loop --pr <n>`. On exit 3 it prints the exact `reply-thread` / `reply-comment` and `resolve-thread` / `resolve-comment` command for each pending item: fix all of them, run `pre-pr-checks` and push once for the whole round (every push starts a CodeRabbit review and its hourly allowance is small), then reply to each item with that command and resolve it. Never resolve without replying, and reply with those commands, not `gh pr comment` or `gh api graphql`: a top-level PR comment is only linked to its feedback by the `(In reply to <url>)` text `reply-comment` writes, so a hand-rolled reply leaves the loop exiting 3 on the same item. Exit 3 ends the loop, and replying and resolving does not restart it: after you push the fixes, run `loop --pr <n>` again and repeat until it ends with exit 0 on the current head. A round-cap or silent-reviewer completion note only gives the reason it stopped waiting: it never replaces exit 0, so a non-zero exit with such a note is a failure to report, not a completion.
3. Once the loop has completed on the current head, merge only with `"${rh}/scripts/dev/merge-stack" --pr <n>`, and only after the user says to merge. Never run `gh pr merge` or `gh stack merge` by hand: `merge-stack` refuses a PR with any unresolved review thread, answered or not.
4. The canonical playbook is `${rh}/.agents/skills/ship-and-review/SKILL.md`; when this block and the playbook disagree, follow the playbook.

## Git commit identity

Follow `.agents/rules/git-commit-identity.md`. Do not add a `Co-authored-by:` trailer or other agent attribution. Before committing, verify commit signing (`commit.gpgsign` / `user.signingkey`) and that `~/.cursor/cli-config.json` has `attributeCommitsToAgent` and `attributePRsToAgent` set to false.
