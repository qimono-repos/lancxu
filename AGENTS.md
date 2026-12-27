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
  If it needs its own repository, follow "New repositories" below.
- **Review:** once per ISO week, non-negotiable; the day is negotiable by the
  members' availability, and late beats skipped. The weekly review writes `reviews/YYYY-Www.md` from
  [the template](reviews/_template.md).

## New repositories

An idea that launches may need a repository. **It is born with `trunk` as its
default branch, no exceptions.**

1. First check that it does not belong in an existing group monorepo (FIDI,
   Kad-VANTEJO, BORSO, MARKO, TROVU). Then it is a folder, not a repository.
2. Create it with the
   [`new-repo` script](https://github.com/qimono-repos/dotfiles/tree/trunk/scripts/new-repo)
   from dotfiles, never by hand.
3. Do not mark the idea `launched` until GitHub answers `trunk` to
   `gh api repos/qimono-repos/NAME --jq .default_branch`.

The full steps are in FUNDAMENTO:
[create a repository](https://github.com/qimono-repos/fundamento/blob/trunk/wiki/knowledge-transfer/create-a-repository.md).

## Rules

1. Never commit secrets or personal data. LANCXU is a public board, and its
   issues sync two-way with Linear.
2. Commit author for Claude: `Claude_at_Qimono <claude@qimono.vip>`.
   Always commit, always push (P4).
3. Pull requests that finish an issue say `Fixes QIM-n`.
4. Use "startup", not "company", for Qimono (TM).
5. End substantial work with a HANDOFF (FUNDAMENTO `wiki/templates/handoff.md`).
