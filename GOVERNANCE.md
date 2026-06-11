# OCP Governance

## Phase 1 — Maintainer-led (current)

The LeanCTX maintainers steward the spec. All changes are public:
issue → RFC → review → merge. Maintainers decide, in the open, with
written rationale. This is honest about where the project is — a draft
spec with one reference implementation — instead of simulating a
committee that doesn't exist yet.

## Phase 2 trigger — shared governance

When **two or more independent implementations** (different codebases,
different organizations) pass the conformance suite, governance moves to a
steering group: one seat per conforming implementation plus one maintainer
seat, decisions by lazy consensus, escalation by majority. This trigger is
a commitment, not an aspiration — it is the point where the spec stops
being ours.

## RFC process

1. Open an issue describing the problem (not the solution).
2. Submit an RFC: motivation, design, alternatives considered, migration
   impact, security considerations.
3. Stages: `draft` → `review` (≥ 14 days public) → `accepted`/`rejected`.
4. Accepted RFCs land in the spec with a registry/changelog entry.

## Versioning

- Within a major version: additive only (new optional fields, new registry
  entries). Registry entries are never removed, only deprecated.
- Breaking changes require a major version and a written migration path.
- `-draft` versions carry no stability promise.

## Conformance and the name

"OCP-conformant" may only be claimed for implementations passing the
public conformance suite for the version in question. The OCP name and any
future badge are reserved for that use.
