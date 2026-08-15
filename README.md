# Claude Work OS — Template

A minimal, portable workspace for working with Claude on real work. Open this folder in Claude Code (or attach it to a Claude chat/project) and Claude walks you through setup automatically.

## How it works

- **`CLAUDE.md`** is the entry point. Claude reads it first, every session. On the very first run it interviews you — who you are, your role, your company, what you're working on — and uses your answers to fill in the folders below. After that, it just uses what's there.
- **`context/`** — background about you: role, company, preferences, goals. Things like a company website or one-pager, a strategy doc, an OKR doc, or who's on your team all belong here. Claude reads this when producing a deliverable or when a request needs that background to answer well.
- **`projects/`** — one folder per active initiative — a client or account, a feature, a class deliverable, a personal venture, whatever you're actually driving forward, not just your job. What it is, current status, next steps.
- **`inputs/`** — drop raw material here: meeting notes, research, data, transcripts, docs. Claude treats anything new as something to read and act on.

## Repo structure

```
.
├── CLAUDE.md              # entry point — Claude reads this first, every session
├── context/               # durable background about you (role, company, preferences)
├── projects/              # one folder per active initiative
├── inputs/                # raw material to process (meeting notes, docs, data...)
└── .claude/
    └── skills/
        └── onboarding/    # first-time setup conversation, run automatically
```

Each of `context/`, `projects/`, and `inputs/` has its own `README.md` with more detail on what belongs there and how it's structured — start with the top-level `CLAUDE.md` and drill into those as needed.

## Setup

**Claude Code:** download or clone this folder, open it in Claude Code, and say hello. Claude reads `CLAUDE.md` automatically and starts the onboarding conversation.

**Cowork:** attach this folder as project knowledge, then tell Claude to read `CLAUDE.md` first before doing anything else. Same onboarding flow from there.

Either way, the first thing that happens is a short conversation — who you are, what you're working on, what you usually work from — and Claude uses your answers to fill in `context/` and `projects/` for you.

## A starting place, not a fixed system

This template is a minimal skeleton, not a finished tool. The three folders and their structure are a starting point — how they fill in, and whether you add more (new subfolders in `inputs/`, new skills under `.claude/skills/`, a different shape for project briefs) depends entirely on how you work. Let it grow and change with you rather than treating the current layout as fixed.
