# Adobe AEP/AJO/RTCDP Training Kit

Everything needed to learn **Adobe Experience Platform (AEP)**, **Adobe Journey Optimizer (AJO)**,
**Real-Time CDP (RTCDP)**, and **Customer Journey Analytics (CJA)** inside Claude Code, from zero —
plus a structured, official **GDC Commerce Team DX Enablement** training path that walks you through
it one topic at a time.

Two pieces work together:

- **`training/`** — the guided learning path (Foundation → Profile → AJO Segmentation). Each topic
  has a plain-English primer, a link to the official Adobe Experience League tutorial, notes space,
  and self-check questions. Driven by the `/adobe-training` command.
- **`skill/` + `commands/`** — a Claude Code skill and slash commands (`/aep`, `/ajo`, `/cja`,
  `/rtcdp`, `/aep-learn`, `/aep-explain`, `/aep-quiz`, `/aep-simulate`) that teach the same ecosystem
  with deeper explanations, Mermaid diagrams, and a running example. The `training/` READMEs
  cross-link into these modules as an optional companion.

## Setup

From inside this cloned repo, run:

```bash
mkdir -p ~/.claude/skills ~/.claude/commands
cp -R skill ~/.claude/skills/adobe-experience-masterclass
cp -R commands/. ~/.claude/commands/
cp -R training ~/adobe-training
```

That's it — no dependencies, no build step. These are just markdown files Claude Code reads.

- `skill/` **must** land at `~/.claude/skills/adobe-experience-masterclass` (that exact name) — the
  slash commands reference it by that path.
- `training/` **must** land at `~/adobe-training` — the `/adobe-training` command reads it from
  there.
- If you already have other Claude Code skills/commands installed, the `cp -R commands/.` step won't
  touch anything unrelated — it only adds these files.

## Using it

Open Claude Code anywhere and run:

- **`/adobe-training`** — the easiest on-ramp. No prior Adobe knowledge assumed. Walks you through
  the official training path one topic at a time, checks you understood it, and tracks your
  progress in `~/adobe-training/LEARNING-PLAN.md`.
- **`/aep`**, **`/ajo`**, **`/cja`**, **`/rtcdp`** — jump straight into the masterclass skill for a
  specific application.
- **`/aep-learn <topic>`**, **`/aep-explain <term>`**, **`/aep-quiz <topic>`**,
  **`/aep-simulate <scenario>`** — targeted teaching, glossary lookups, quizzes, and an end-to-end
  data walkthrough.

If you're completely new, just start with `/adobe-training` and follow its lead.

## What's inside

```
training/     GDC Commerce Team DX Enablement path (Foundation, Profile, AJO Segmentation tracks)
skill/        AEP/AJO/CJA masterclass — 11 modules, glossary, running example, learning path
commands/     Slash commands wiring the skill + training path into Claude Code
```
