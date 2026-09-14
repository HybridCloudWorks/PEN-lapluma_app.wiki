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
| [ADR-005](ADR-005-Compute-Platform) | Azure Container Apps, not AKS | Superseded target | ADR-019 |
| [ADR-006](ADR-006-Polyglot-Persistence) | Azure SQL as the only system of record; Cosmos for derived data | Superseded target | ADR-019 |
| [ADR-007](ADR-007-Household-Trust-Boundaries) | Per-person trust boundaries within a folder | Accepted | — |
| [ADR-008](ADR-008-Agent-Capability-Boundary) | Untrusted-reading agents hold no tools | Accepted | — |
| [ADR-009](ADR-009-Durable-Orchestration) | Durable workflow orchestration, not an LLM planner | Accepted | — |
| [ADR-010](ADR-010-Confidence-Banding) | Three confidence bands from measurable signals, never model self-report | Accepted | — |
| [ADR-011](ADR-011-Passkeys-No-SMS) | Passkeys primary; SMS never offered as a factor | Accepted | — |
| [ADR-012](ADR-012-No-Third-Party-Client-SDKs) | No third-party SDKs in the client | Accepted | — |
| [ADR-013](ADR-013-Alpha-02-Platform-Boundaries) | Alpha 0.2 platform and form-processing boundaries | Accepted | Clarifies ADR-003–009 |
| [ADR-014](ADR-014-Delivery-Anchored-Retention) | Delivery-anchored case retention | Proposed | Pending approval to supersede conflicting retention rules |
| [ADR-015](ADR-015-LaPluma-Name-And-Repository-Boundary) | LaPluma identity and two-repository boundary | Accepted | — |
| [ADR-016](ADR-016-Role-Adaptive-Platform-Boundaries) | Role-adaptive platform boundaries | Accepted | — |
| [ADR-017](ADR-017-Isolated-Demo-Tenancy) | Isolated demo tenancy | Accepted | — |
| [ADR-018](ADR-018-Public-Evidence-Relay-Capability) | Public evidence relay as an upload-only capability | Accepted | — |
| [ADR-019](ADR-019-Lean-GCP-Document-Library) | Lean GCP and reusable Document Library | Accepted target; implementation planned | Supersedes ADR-005/006 placement and conflicting cloud assumptions |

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
