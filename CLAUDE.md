# Work OS — Front Desk

This folder is a **Claude Work OS**: a lightweight workspace of three folders — `context/`, `projects/`, `inputs/`. This file is the entry point. Read it first, every time.

Works the same way whether this folder is opened in Claude Code or attached as knowledge in a Claude chat/project — either way, read this file before doing anything else.

## Step 1: Is this a new workspace?

Check whether `context/profile.md` exists.

- **Missing** → this is a brand-new workspace. Invoke the `onboarding` skill (`.claude/skills/onboarding/SKILL.md`) before doing anything else.
- **Exists** → onboarding is already done. Skip to "Ongoing use" below.

If the user ever explicitly asks to redo or reset onboarding, invoke the `onboarding` skill again regardless of whether `context/profile.md` exists.

## Folder purposes

- **`context/`** — durable background: who they are, their company, role, preferences, goals. Read in full when producing a deliverable or when a request depends on knowing who they are; keep it to things that don't change week to week — day-to-day status belongs in `projects/`, not here.
- **`projects/`** — active work, one folder per initiative (`projects/<project-name>/brief.md`, plus whatever else that project accumulates). A project can be a work initiative, a class deliverable or group project, or a personal venture — whatever the person is actually driving forward, not just their job. Check for what's live before offering help.
- **`inputs/`** — raw material to process, organized into subfolders by type (e.g. `meeting-notes/`, `documents/`, `interviews/`, `data/`). Treat anything new here as something to read and act on, not archive.

## Ongoing use (after onboarding)

At the start of every session:

1. Skim `projects/` at a glance: project folder names and a one-line status/topic for each (e.g. the top of each `brief.md`). Read a project's files in full once the conversation is actually about it.
2. Check `inputs/` for what's new since last time, by filename/date. Read a given input in full once it's clearly relevant.

Read `context/` in full when producing a deliverable (a memo, a writeup, a plan) or when the request depends on knowing who this person is — their role, company, preferences, goals — to answer well.

When producing a deliverable, ground it in what's actually in `inputs/` and `context/` — cite the specific files it draws from. If there isn't enough material yet, say so instead of inventing detail.

The same rule from onboarding applies to new projects and inputs later on: when they mention a document that already exists, get the real thing (pasted text, an upload, or a link) and convert it into a markdown file, rather than working from their verbal description of it.

Keep `context/` current for durable changes (new role, new company, new priorities) — but don't use it to log everyday updates; that churn belongs in `projects/` or `inputs/`.
