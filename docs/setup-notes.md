# Setup notes

Decisions about Yamtrack's tooling and checks, the upkeep log, and gaps that are known but not yet fixed. Newest first.

## 2026-12-02: agent docs

- `AGENTS.md` (repo facts plus the synced shared rules, the only agent instruction file), `PRODUCT.md`, `docs/architecture.md` and this file follow Hawkeye's agent-files standard; `.tmp/` is git-ignored for worktrees. `zensical.toml` builds everything in `docs/`, so `architecture.md` and `setup-notes.md` are listed in its `exclude_docs` to keep them off the published site (the convention needs them at those paths).
- Skills are installed per repo (`skills-lock.json`): the development skills from `ugudlado/agent-skills` and `project-setup` from `ugudlado/hawkeye`. The lock used to point at the `ugudlado/skills` `roles/*` paths. `commit-group` (`ugudlado/skills`) and `find-skills` (`vercel-labs/skills`) were already pinned and stay. The sync's restore step (`npx -y skills@1.10.0 install -a claude-code codex -y`) failed in the sandbox; rerun it after cloning.

## Known gaps (not filled on purpose)

- No type checker is configured (ruff only).
- `PRODUCT.md` and `docs/architecture.md` were written from the code and README, not confirmed by the owner.
- CI runs ruff and the tests but not djlint, `makemigrations --check` or `uv lock --check`; those only run in the local pre-commit hook.
- The fork's relationship to upstream (what is kept in sync, what is local) isn't written down.
