# .claude/skills/

- **`onboarding/`** — the first-time setup conversation. `CLAUDE.md` invokes it automatically when `context/profile.md` doesn't exist yet.

If you want to add more later (e.g. `/new-project`, `/process-inputs`), create them as `skills/<command-name>/SKILL.md`. This is the current recommended format — it's what both Claude Code and Cowork's plugin system read, unlike the older single-file `.claude/commands/*.md` convention.
