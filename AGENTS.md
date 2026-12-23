# AGENTS.md

LANCXU is the GTD launch pad of the Qimono (TM) startup. Follow the startup-wide
rules in [FUNDAMENTO](https://github.com/qimono-repos/fundamento) (AGENTS.md and
`wiki/policies/`); this file only adds what is special here.

> **TS first.** If the human says "TS" or "troubleshooting", follow FUNDAMENTO P10.

## What agents do here

- **Capture:** a new item from chat goes to Linear Triage (team QIM). Without
  Linear, write `inbox/YYYY-MM-DD-short-slug.md`.
- **Clarify:** propose, for each inbox item, one of: next action (which project),
  incubator, reference (which FUNDAMENTO page), or trash. Albert Gruning decides.
- **Incubate:** an idea that is not a commitment becomes
  `incubator/short-slug.md` from [the template](incubator/_template.md). Do not
  open a Linear issue for it: the Free plan has 250 issues.
- **Launch:** when an idea becomes real, open its first next action in Linear,
  link it in the idea file, and set the file's `status: launched`.
- **Review:** once per ISO week, non-negotiable; the day is negotiable by the
  members' availability, and late beats skipped. The weekly review writes `reviews/YYYY-Www.md` from
  [the template](reviews/_template.md).

## Rules

1. Never commit secrets or personal data. LANCXU is a public board, and its
   issues sync two-way with Linear.
2. Commit author for Claude: `Claude_at_Qimono <claude@qimono.vip>`.
   Always commit, always push (P4).
3. Pull requests that finish an issue say `Fixes QIM-n`.
4. Use "startup", not "company", for Qimono (TM).
5. End substantial work with a HANDOFF (FUNDAMENTO `wiki/templates/handoff.md`).
