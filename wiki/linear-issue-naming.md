# Linear issue naming: Qimono initiatives

**Status:** active standard  
**Applies to:** all new and renamed Linear issues created for Qimono initiatives  
**Owner:** Qimono

## Canonical format

`QI-BORSO-NNN-NNN`

- `QI` means **Qimono**, the startup.
- `BORSO` is the initiative identifier.
- The final six digits are a sequential issue number, split into two groups of three for readability.
- The first valid number is `000-001`; the final valid number is `999-999`.

Examples:

- `QI-BORSO-000-001`
- `QI-BORSO-000-002`
- `QI-BORSO-001-000`
- `QI-BORSO-999-999`

## Allocation rules

1. Allocate numbers monotonically within the initiative. The next issue receives the next unused number.
2. Never recycle an allocated number, including when an issue is canceled, archived, or deleted.
3. Do not derive the sequence from Linear's issue number, GitHub issue number, project number, or creation timestamp.
4. Keep a single sequence across frontend, backend, interface, infrastructure, research, and testing work. The number identifies the issue, not its layer.
5. Reserve a number as part of issue creation and record it in the issue title immediately.
6. When an existing issue is adopted into this convention, preserve its Linear record and history, and assign it the next canonical number. Do not delete/recreate merely to change its title.
7. Record every allocated canonical ID in the relevant Linear issue title. The Linear identifier remains available as the platform-native secondary identifier.

## Linear title convention and platform limitation

Use the canonical ID at the beginning of every issue title:

`QI-BORSO-000-001 — Short, action-oriented issue title`

Linear generates its own identifiers from the team's configured key (currently `QIM`). The Linear connector does not allow a caller to set an issue's native identifier to an arbitrary value. Therefore:

- **Canonical Qimono issue identity:** the `QI-BORSO-NNN-NNN` title prefix.
- **Native Linear identity:** the generated `QIM-N` identifier, retained for Linear URLs, integrations, and GitHub synchronization.
- Do not change the workspace/team key just to imitate the canonical title format; that key is shared by unrelated Qimono work.

When referring to an issue in project documentation, use the canonical ID first and include the native Linear ID when it helps locate the record.

## Scope and future initiatives

This standard is initiative-scoped. For another initiative, retain the `QI-` startup prefix and replace `BORSO` with that initiative's canonical name. Each initiative has its own monotonic six-digit sequence unless a future Qimono-wide registry explicitly supersedes this rule.

## Current Borso allocation

The initial Borso Watch Companion issue set adopts the sequence beginning at `QI-BORSO-000-001`. See the [Borso Watch Companion issue index](borso-watch-issue-index.md) for the canonical-to-Linear mapping. Do not allocate a second number to an existing issue.
