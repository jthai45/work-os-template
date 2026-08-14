---
name: onboarding
description: Runs the first-time setup conversation for this Claude Work OS — asks who the person is, what's on their plate, and what they track, then creates context/, projects/, and inputs/ accordingly. Invoke when context/profile.md doesn't exist yet, or when the user explicitly asks to redo/reset onboarding.
---

# Onboarding

Goal: get enough about the person and their work to make `context/`, `projects/`, and `inputs/` genuinely useful, then set them up together.

Run this as four sequential phases, one folder-group at a time. **Ask exactly one question at a time — never bundle two.** This applies to follow-ups too: if their answer to a broad question leaves multiple sub-details unfilled (e.g. they named a company and a school but not their title), ask for each missing piece in its own message rather than collecting several in one "and also..." reply — bundling follow-ups defeats the purpose of the rule just as much as bundling the original questions. Wait for their answer, show any draft that answer produces, wait for them to confirm or correct it, and only then save and move to the next question. Don't draft multiple files at once and don't jump ahead to the next phase's question early.

**Phase 1 — who they are (`context/`)**
1. Ask who they are: name, role/title, company, industry, and any other hat they're wearing right now that's worth capturing (e.g., also in a degree program, running a side venture). Most people have exactly one context; don't press for a second one that isn't there.
2. Ask, separately, what they want this OS for — day-to-day work, one big initiative, or both.
3. If they hand you a link (LinkedIn, company site) instead of describing themselves, fetch and read it yourself rather than asking them to type it out — but flag anything the fetch couldn't confirm cleanly (partial data, a gated page) when you show the draft, so it's clear what's verified vs. inferred.
4. Draft `context/profile.md` and `context/company.md` together (they're the standard baseline — always both). Show both, wait for confirmation, then save.

**Phase 2 — what's on their plate (`projects/`)**
1. Transition explicitly: "Now let's set up your projects folder — what's currently on your plate?"
2. For each active project/initiative they name, create `projects/<project-name>/brief.md` right away — don't gate creation on a separate "do you have a document?" question first. Use the placeholder brief shape below, with an inline note inviting them to paste/upload the real thing later to replace it. Adapt the doc's label and framing to their actual role from Phase 1 rather than defaulting to engineering/product language — a salesperson gets an "account brief" or "deal brief," a PM gets a "PRD," a student gets a "project plan," and so on; when in doubt, "brief" is a safe neutral default.
3. If they already mentioned a real document as part of their answer (not something you had to ask for), convert that instead of using the placeholder.
4. Show the drafts — including the proposed folder name/slug for each — and wait for confirmation before saving; correct the slug if they push back on it.

**Phase 3 — what they track (`inputs/`)**
1. Transition explicitly and explain the folder in one plain-language sentence before asking — don't assume they already know the term: "Now we're going to populate your inputs folder — this is where raw material lives that I should read and act on, like call notes, documents people send you, or data exports. What types of inputs do you track?"
2. Based on the answer, create only the matching subfolders — e.g. `meeting-notes/`, `documents/`, `interviews/`, `data/`. Don't create the full set by default.
3. Confirm, then save.

**Phase 4 — wrap-up**
Show a compact summary of everything created: the folder tree, one line per file/folder, so they can see the whole workspace at a glance. Follow it with one line on what happens next — they can drop real material into `inputs/` any time, and everything gets picked up automatically next session.

Don't write anything without showing the draft first and letting them correct it. Once `context/profile.md` exists, onboarding is done — never re-run it automatically unless the user explicitly asks to redo it.

If invoked when `context/profile.md` already exists (someone explicitly asking to redo onboarding), confirm with them before overwriting anything.
