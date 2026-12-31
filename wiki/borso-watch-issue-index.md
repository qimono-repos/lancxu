# Borso Watch Companion issue index

Canonical initiative: **BORSO** (`I-3`)  
Linear project: **THE-PORKETO** (`P-QIM-6`)  
Parent issue: [QI-BORSO-000-001](https://linear.app/qimono-workspace/issue/QIM-83/borso-watch-companion-portfolio-charts-for-galaxy-watch-and) (`QIM-83`)

All canonical IDs follow [the Qimono Linear issue naming standard](linear-issue-naming.md). Linear's native `QIM-N` identifier remains the platform reference; the `QI-BORSO-NNN-NNN` prefix is the canonical Qimono identity.

## Existing work adopted into the standard

| Canonical ID | Linear ID | Work |
|---|---|---|
| QI-BORSO-000-001 | QIM-83 | Borso Watch Companion parent |
| QI-BORSO-000-002 | QIM-84 | MongoDB portfolio data inventory |
| QI-BORSO-000-003 | QIM-85 | Canonical portfolio snapshot contract |
| QI-BORSO-000-004 | QIM-86 | Borso MCP interface specification |
| QI-BORSO-000-005 | QIM-87 | MCP authentication and read-only authorization |
| QI-BORSO-000-006 | QIM-88 | MCP portfolio snapshot resource |
| QI-BORSO-000-007 | QIM-89 | Watch refresh, cache, and offline behavior |
| QI-BORSO-000-008 | QIM-90 | Rig integration on Galaxy Watch 5 |
| QI-BORSO-000-009 | QIM-91 | Apple Watch feasibility |
| QI-BORSO-000-010 | QIM-92 | Vertical portfolio dashboards |
| QI-BORSO-000-011 | QIM-93 | Explore flow |

## New implementation work

| Canonical ID | Linear ID | Work |
|---|---|---|
| QI-BORSO-000-012 | QIM-94 | Reuse Fidi/Baza foundation in Rig |
| QI-BORSO-000-013 | QIM-95 | Four-direction swipe navigation |
| QI-BORSO-000-014 | QIM-96 | Home allocation donut |
| QI-BORSO-000-015 | QIM-97 | Six right-swipe asset charts |
| QI-BORSO-000-016 | QIM-98 | Monte Carlo and QAOA screen |
| QI-BORSO-000-017 | QIM-99 | MongoDB event replay for positions and cash |
| QI-BORSO-000-018 | QIM-100 | Instrument identity and timestamped valuation |
| QI-BORSO-000-019 | QIM-101 | GraphQL schema and portfolio resolvers |
| QI-BORSO-000-020 | QIM-102 | GraphQL server and local workflow |
| QI-BORSO-000-021 | QIM-103 | Shared domain boundary for GraphQL and MCP |
| QI-BORSO-000-022 | QIM-104 | MCP resources and tools over shared services |
| QI-BORSO-000-023 | QIM-105 | Explore-interest event capture |
| QI-BORSO-000-024 | QIM-106 | Simulation request/result contracts |
| QI-BORSO-000-025 | QIM-107 | GraphQL and MCP VPS deployment |
| QI-BORSO-000-026 | QIM-108 | MongoDB migration to the VPS |
| QI-BORSO-000-027 | QIM-109 | Cross-interface contract and end-to-end tests |
| QI-BORSO-000-028 | QIM-110 | Verified 24-hour market-price series |
| QI-BORSO-000-029 | QIM-111 | GraphQL authentication and client authorization |

## Layer view

- **Frontend:** 007–016, including swipe shell, home donut, asset screens, simulations, and vertical dashboards.
- **Backend/domain/data:** 002, 017–018, 023–024, 026, 028.
- **Interface/API:** 003–006, 019–022, 029.
- **Integration and verification:** 008–009, 013, 027.
- **Infrastructure:** 025–026.

The parent issue coordinates the complete outcome. Child issues are the executable work packages. Preserve their history and relationships; do not delete/recreate an issue merely to rename it.
