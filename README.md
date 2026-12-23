# LANCXU by Qimono (TM)

LANCXU is the launch pad of the Qimono (TM) startup: the place where we run
Getting Things Done (GTD). Everything new enters here, gets clarified, waits in
the incubator or launches as a first next step into one of our projects.

**Name.** Esperanto *lanĉu*, "launch!" (the imperative of *lanĉi*, to launch),
written with the X-system: ĉ → `cx`. Read it **LAHN-choo**: *ĉ* is the "ch" of
"church" (Polish *cz*), and the stress falls on the second-to-last syllable.
It is a sibling of FORGXU and TROVU.

**Mascot (proposed).** A kangaroo: the pouch is the incubator, the leap is the
launch.

## Where LANCXU sits

Qimono (TM) reads GTD as concentric circles, from the core outwards:

![How Qimono (TM) applies GTD](assets/gtd-concentric-circles.svg)

| Circle | What lives there | Where |
|---|---|---|
| FUNDAMENTO | why, rules, reference | [qimono-repos/fundamento](https://github.com/qimono-repos/fundamento) |
| **LANCXU** | capture, clarify, review, first next steps | this repository + Linear Triage |
| Next actions | the issues to do now | Linear, team QIM |
| Projects doing now | active, time-boxed outcomes | Linear projects in the group monorepos |
| Urgent projects | deadline-driven, queued | Linear projects |
| Waiting for | delegated or blocked | Linear, Blocked status |
| Maybe later | someday/maybe | [incubator/](incubator/) |
| Incubator | raw ideas, not yet clarified | [incubator/](incubator/) |

The full picture lives in FUNDAMENTO: `wiki/concepts/gtd-at-qimono.md`.

## The five GTD steps here

1. **Capture.** Linear Triage is the one inbox: the Linear app, Slack, email,
   and every issue opened in this repository (two-way issue sync). When there is
   no Linear at hand, drop a markdown note in [inbox/](inbox/).
2. **Clarify.** Is it actionable? Under two minutes: do it. Otherwise make it a
   next action in a project, move it to [incubator/](incubator/), or close it.
3. **Organize.** Next actions and projects live in Linear. Ideas live here as
   markdown, so they cost nothing against the Linear issue limit.
4. **Reflect.** Once per week, non-negotiable; which day is negotiable, by who
   is available. A holiday moves the day, never skips the week. The review writes a note in [reviews/](reviews/): inbox
   to zero, every active project has a next action, the incubator is re-read.
5. **Engage.** Work from Linear's next actions, not from whatever shouts.

## Links

- Linear project: [LANCXU (P-QIM-15)](https://linear.app/qimono-workspace/project/lancxu-8b310dab279d)
- Linear team QIM: two-way issue sync with this repository
- Rules: [FUNDAMENTO](https://github.com/qimono-repos/fundamento), policy P13 (project management)
- Agents: [AGENTS.md](AGENTS.md)

## Layout

| Path | Holds |
|---|---|
| `inbox/` | quick captures as markdown, emptied at every review |
| `incubator/` | someday/maybe ideas, one file each (the *kovejo*) |
| `reviews/` | one weekly review note per week, `YYYY-Www.md` |
| `skills/` | roles any LLM can take, such as the [master of ceremonies](skills/mc__as__scrum-master.md) |
| `wiki/` | LLM wiki for this repository (P12) |
| `assets/` | pictures |
