# Architecture Decision Records

> ℹ️ **Generated page.** This wiki mirrors `docs/` on the `main` branch of the repository. Edits made here are overwritten on the next publish — raise a pull request against `main` instead.


Each ADR records a decision that was contested, its context, the options considered, the decision
taken, and its consequences — including the bad ones. An ADR is immutable once accepted; a change of
mind produces a new ADR that supersedes it.

| ADR | Title | Status | Supersedes |
|---|---|---|---|
| [ADR-001](ADR-001-Scrivener-Boundary) | The scrivener boundary — no legal advice, enforced in code | Accepted | — |
| [ADR-002](ADR-002-No-E-Filing) | No electronic filing | Accepted | — |
| [ADR-003](ADR-003-Form-Fidelity) | Fill the agency's own AcroForm; never redraw a form | Accepted | — |
| [ADR-004](ADR-004-Backend-Runtime) | .NET 9 for the core, Python for the AI and processing planes | Accepted | — |
| [ADR-005](ADR-005-Compute-Platform) | Azure Container Apps, not AKS | Accepted | — |
| [ADR-006](ADR-006-Polyglot-Persistence) | Azure SQL as the only system of record; Cosmos for derived data | Accepted | — |
| [ADR-007](ADR-007-Household-Trust-Boundaries) | Per-person trust boundaries within a folder | Accepted | — |
| [ADR-008](ADR-008-Agent-Capability-Boundary) | Untrusted-reading agents hold no tools | Accepted | — |
| [ADR-009](ADR-009-Durable-Orchestration) | Durable workflow orchestration, not an LLM planner | Accepted | — |
| [ADR-010](ADR-010-Confidence-Banding) | Three confidence bands from measurable signals, never model self-report | Accepted | — |
| [ADR-011](ADR-011-Passkeys-No-SMS) | Passkeys primary; SMS never offered as a factor | Accepted | — |
| [ADR-012](ADR-012-No-Third-Party-Client-SDKs) | No third-party SDKs in the client | Accepted | — |
| [ADR-013](https://github.com/HybridCloudWorks/PEN-lapluma_app/blob/main/docs/adr/ADR-013-alpha-02-platform-boundaries.md) | Alpha 0.2 platform and form-processing boundaries | Accepted | Clarifies ADR-003–009 |
| [ADR-014](https://github.com/HybridCloudWorks/PEN-lapluma_app/blob/main/docs/adr/ADR-014-delivery-anchored-retention.md) | Delivery-anchored case retention | Proposed | Pending approval to supersede conflicting retention rules |
| [ADR-015](https://github.com/HybridCloudWorks/PEN-lapluma_app/blob/main/docs/adr/ADR-015-lapluma-name-and-repository-boundary.md) | LaPluma identity and two-repository boundary | Accepted | — |

## Template

```
# ADR-NNN — Title
Status · Date · Deciders · Consulted
## Context
## Options considered
## Decision
## Consequences (positive, negative, neutral)
## Compliance and enforcement
## Revisit triggers
```
