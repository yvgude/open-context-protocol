# ADR-0001: The protocol/product boundary

Status: accepted · 2026-06-11 · Decides what is in OCP v0.1 and why
everything else is not. This is the answer to every future
"why is X not in the spec" question.

## Decision rule

A surface goes into OCP iff **all three** hold:

1. **Exchanged across system boundaries** — two parties that don't share a
   codebase need to agree on it (auditor↔engine, dashboard↔engine,
   engine↔engine).
2. **Implementation-neutral** — describable without reference to how a
   specific engine produces it; a second implementation is plausible.
3. **Stability-bearing** — the reference implementation has frozen or
   stabilized it (we never standardize what we still expect to churn).

What makes an implementation *good* — compression algorithms, ranking,
routing heuristics, ML models, caching — is the product. The spec defines
**what is exchanged**, never **how it is produced well**. This is the
open-core cut at the protocol level: opening the formats converts
competitors into implementers of our standard while the five-year head
start stays in the engine.

## Classification of the reference implementation's contracts

Source: `lean-ctx/docs/contracts/` (status per the engine's contract
registry; "frozen" = immutable surface, drift-tested in CI).

### Protocol-eligible → OCP v0.1

| Contract | Status | OCP Part | Rationale |
|---|---|---|---|
| `context-ir-v1` | frozen | Part 1 | The "what entered context" record is the artifact auditors and dashboards consume; fully serde-typed, bounded, implementation-neutral. |
| `capabilities-contract-v1` | stable | Part 2 | Capability *names and semantics* are vocabulary; enforcement stays product. Additive-by-design contract maps to an additive registry. |
| `context-policy-packs-v1` | stable | Part 3 | Declarative pack format (name/version/extends/context/redaction) is the unit a compliance team writes once and applies to any engine. Resolution semantics (child-wins scalars, additive denials) are normative; the enforcement engine is not. |
| `workflow-evidence-ledger-v1` + audit hash chain | stable | Part 4 | Hash-chain construction + Ed25519 signing + offline verification is precisely the cross-party surface (auditor has neither our code nor our runtime). |
| Harness event vocabulary (engine `EventKind`) | stable subset | Part 5 | Only the 7 governance-relevant kinds; the other ~80 engine event variants are product telemetry and stay out. |

### Deliberately product-internal (the moat)

| Contract / surface | Why not in spec |
|---|---|
| `attention-layout-driver-v1`, `autonomy-drivers-v1`, `degradation-policy-v1`, `intent-route-v1`, `quality-loop-v1`, `adaptive*` | *How* context is selected, laid out, degraded, routed — the quality differentiator. Standardizing it would freeze our own ability to improve and hand competitors the recipe. |
| `extractors-v1`, `tokenizer-translation-driver-v1`, compression strategies | Production techniques, not exchange formats. |
| `gotchas-reminders-contract-v1`, `memory-boundary-contract-v1`, `persona-spec-v1`, `ccp-session-bundle-v1`, `handoff-transfer-bundle-v1` | Session/memory internals between our own components; no third party consumes them. Handoff/A2A may graduate to a future OCP part once a second implementation wants interop (v0.2+ candidate). |
| `wasm-abi-v1` | Plugin ABI binds to our runtime; an ABI is an implementation surface, not a protocol. |
| `provider-framework-contract-v1`, `graph-reproducibility-contract-v1` | Internal pipeline contracts. Graph reproducibility is provenance-adjacent — revisit for v0.2 if federation needs it. |

### Platform / commercial planes (separate concerns, not OCP)

| Contract | Why not in spec |
|---|---|
| `billing-plane-v1/v2/v3` | Commercial catalog of one vendor; standardizing prices/entitlements is meaningless. |
| `team-server-contract-v1/v2`, `team-invite-links-v1`, `org-sso-oidc-v1`, `org-audit-log-v1` | Our hosted product's API. The *evidence format* inside the audit log is Part 4; the org service around it is product. |
| `hosted-personal-index-v1`, `personal-cloud-encryption-v1`, `cloud-files`, `email-digest-v1`, `wrapped-permalink-v1`, `device-overview-v1` | Hosted-plane features. |
| `ctxpkg-registry-v1`, `extension-trust-v1` | Registry/distribution ecosystem around the product. Extension-trust's signature scheme deliberately mirrors Part 4 primitives, so interop needs no extra spec. |

### Mixed — referenced, not duplicated

| Contract | Treatment in OCP |
|---|---|
| `http-mcp-contract-v1` (frozen) | Transport. OCP is payload-only and explicitly transport-agnostic; the spec's "Relationship to MCP" section states how OCP objects ride MCP. We neither fork nor wrap MCP. |
| `conformance-v1` | Our SDK conformance kit is product; its *approach* (golden vectors, negative vectors) becomes the standalone OCP conformance suite (separate deliverable). |
| `local-free-invariant-v1`, `oss-plane-separation-v1` (frozen) | Governance promises of the reference implementation, not protocol objects. Cited in Security Considerations as deployment context. |
| `a2a-contract-v1` | Agent-to-agent envelope; candidate for OCP v0.2 (Part 6: context handoff) once the federation trust model (separate RFC) settles identity semantics. |

## Consequences

- OCP v0.1 ships five parts with five schemas; nothing in it reveals
  selection/compression/routing logic.
- The engine gains an **export adapter** (`core/ocp.rs`) where internal
  serialization and wire format differ (today: event-kind tags); internal
  formats stay free to evolve, the adapter is the compatibility boundary
  and CI validates adapter output against the schemas in this repo.
- Registries (capabilities, source kinds, event types) grow via RFC, so
  vocabulary can expand without breaking consumers (`x-` escape hatch for
  experiments).
- Revisit triggers for v0.2: federation identity (graph provenance,
  a2a/handoff), a second implementation requesting a part we classified
  internal, or an auditor requiring a field the IR lacks.
