# Open Context Protocol — v0.1-draft

Status: **draft** (pre-review). This document uses RFC 2119 key words:
**MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, **MAY**.

All wire objects are JSON (RFC 8259), UTF-8. Machine-readable JSON Schemas
(draft 2020-12) in [`schemas/`](schemas/) are normative; where prose and
schema disagree, the schema wins. Timestamps are RFC 3339 strings in UTC.
Producers MUST emit all REQUIRED fields; consumers MUST ignore unknown
fields (forward compatibility) except where a schema sets
`additionalProperties: false`, which marks a closed governance surface.

Terminology:

- **Pipeline** — any system that assembles context for a model: retrieval
  layer, compression proxy, memory system, agent harness.
- **Producer / Consumer** — the pipeline emitting an OCP object / the party
  reading it (auditor, dashboard, another pipeline).
- **Engine identity** — the keypair a pipeline signs evidence with (Part 4).

---

## Part 1 — Context-IR

*Schema: [`schemas/context-ir.schema.json`](schemas/context-ir.schema.json)*

The Context Intermediate Representation answers: **what entered the model's
context?** It is an observability artifact — bounded, redacted, hashable —
not a context cache. One IR document describes one session or window.

### 1.1 Document

| Field | Type | Req | Semantics |
|---|---|---|---|
| `schema_version` | integer | MUST | `1` for this Part |
| `created_at` / `updated_at` | RFC 3339 | MUST | document lifecycle |
| `next_seq` | integer ≥ 1 | MUST | next item sequence number |
| `totals` | object | MUST | monotonic counters: `items_recorded`, `input_tokens`, `output_tokens`, `tokens_saved` |
| `items` | array | MUST | the recorded context items, ascending `seq` |

### 1.2 Item

Each item records one context-producing operation:

- `seq` (integer, MUST): strictly increasing within a document. Consumers
  MUST treat gaps as eviction (1.4), not tampering.
- `created_at` (RFC 3339, MUST).
- `source` (object, MUST): `kind` — one of the **Source-Kind registry**
  (§R2); `tool` (string, MUST): producer-scoped tool name; optional
  `client_name`, `agent_id`, `path`, `command`, `pattern`.
- `input_tokens` / `output_tokens` (integers, MUST): tokens entering the
  pipeline step vs. tokens forwarded to the model.
- `duration_us` (integer, MUST), `compression_ratio` (number, MUST;
  producers MUST emit `1.0` when `input_tokens` is `0`).
- `content_excerpt` (string, MUST; MAY be empty) + `truncated` (boolean,
  MUST): a bounded excerpt of forwarded content.
- `safety` (object, MUST): `redacted` (boolean) — whether redaction ran
  over stored text; optional `boundary_mode` (string hint).
- `verification` (object, MUST): optional `content_md5` — hash of the
  *stored excerpt* (after redaction/truncation), for excerpt integrity.

### 1.3 Bounds

IR documents MUST be bounded. Reference limits (implementations MAY be
stricter, MUST NOT be unbounded): ≤ 128 items, ≤ 4 096 characters per
excerpt, ≤ 65 536 excerpt characters per document. On overflow producers
MUST evict oldest-first and keep `totals` monotonic (totals describe
everything ever recorded, not what is currently retained).

### 1.4 Security considerations

Excerpts are the exfiltration surface: producers MUST apply their redaction
pipeline *before* storing excerpts and MUST set `safety.redacted`
accordingly. `content_md5` proves excerpt integrity only — it intentionally
cannot prove what the model saw beyond the excerpt. Consumers MUST NOT
treat the IR as a complete transcript; completeness claims require the
evidence chain (Part 4).

---

## Part 2 — Capability Vocabulary

*Schema: [`schemas/capabilities.schema.json`](schemas/capabilities.schema.json)*

A shared vocabulary for **what a pipeline (or a role inside it) may do**.
OCP standardizes the identifiers and their meaning — *enforcement is
implementation business*.

### 2.1 Identifiers

A capability is a string from the **Capability registry** (§R1), shaped
`namespace:action` (lowercase, `_` inside words). v0.1 namespaces: `fs`,
`net`, `exec`, `knowledge`, `config`, `agent`, plus the namespace-free
`cross_project`.

### 2.2 Grants and checks

Two wire objects:

- **Grant set** — `{ "subject": string, "capabilities": [string] }`:
  capabilities granted to a subject (role, agent identity, pipeline).
- **Check result** — `{ "allowed": boolean, "missing": [string] }`:
  outcome of "may subject X perform operation Y". `missing` MUST list the
  capabilities whose absence caused denial; it MUST be empty when
  `allowed` is `true`.

Consumers MUST treat any capability not present in a grant set as denied
(default-deny). Producers MUST NOT invent identifiers outside the registry;
extensions use `x-` prefixed namespaces (§R0).

### 2.3 Security considerations

Capability names are coarse by design — they classify *power*, not
*targets* (path- or host-level scoping stays implementation-specific).
`exec:unrestricted` and `config:write` are escalation-equivalent: any
subject holding either MUST be considered able to obtain all other
capabilities; UIs and auditors SHOULD flag them.

---

## Part 3 — Policy Packs

*Schema: [`schemas/policy-pack.schema.json`](schemas/policy-pack.schema.json)*

A declarative, versionable, signable unit of context governance: what a
pipeline must redact, which tools it may use, how much context it may
spend, how long evidence is retained.

### 3.1 Pack object

| Field | Type | Req | Semantics |
|---|---|---|---|
| `name` | string | MUST | `^[a-z][a-z0-9-]*$`, stable identifier |
| `version` | string | MUST | SemVer of the pack |
| `description` | string | MUST | one line, human |
| `extends` | string | MAY | parent pack name (single inheritance) |
| `context` | object | MAY | governance rules (3.2) |
| `redaction` | object | MAY | named patterns: name → regex applied to content **before** it enters model context |

Packs are closed objects: unknown keys MUST be rejected (a typo like
`alow_tools` must fail loudly, not weaken policy silently).

### 3.2 Context rules

All optional; absent means "engine default":

- `default_read_mode` (string): expected read/compression mode.
- `allow_tools` (array): when present, only these tools may be called.
- `deny_tools` (array): always-denied tools.
- `max_context_tokens` (integer): per-assembly token ceiling.
- `audit_retention_days` (integer): evidence retention expectation.

### 3.3 Resolution

With `extends`, the chain MUST resolve child-wins for scalar fields, while
`deny_tools` and `redaction` are **additive down the chain** — a child MUST
NOT be able to remove a parent's denial or redaction pattern. Cycles MUST
be rejected. The resolved view (`{name, version, chain[], rules,
redaction}`) is itself a wire object consumers MAY exchange.

### 3.4 Security considerations

Packs are code-adjacent: regexes can be weaponized (ReDoS) — consumers
MUST bound regex execution. Pack distribution MUST be integrity-protected
(signature or pinned hash); an attacker who can edit a pack owns the
redaction layer. Additivity of denials down the chain is the central
invariant — implementations MUST test it.

---

## Part 4 — Evidence Chain

*Schema: [`schemas/evidence-entry.schema.json`](schemas/evidence-entry.schema.json)*

Tamper-evident, independently verifiable records of governance-relevant
actions. This is the artifact an auditor consumes — designed for **offline
verification without the producing engine**.

### 4.1 Entry

| Field | Type | Req | Semantics |
|---|---|---|---|
| `timestamp` | RFC 3339 | MUST | |
| `agent_id` | string | MUST | acting identity |
| `tool` | string | MUST | operation performed |
| `action` | string\|null | MAY | sub-action |
| `input_hash` | string | MUST | SHA-256 hex of canonical input |
| `output_tokens` | integer | MUST | |
| `role` | string | MUST | active role at execution |
| `event_type` | string | MUST | **Evidence-Event registry** (§R3) |
| `prev_hash` | string | MUST | `entry_hash` of predecessor; `"genesis"` for the first entry |
| `entry_hash` | string | MUST | see 4.2 |
| `signature` | string | MAY | hex Ed25519 over `entry_hash` bytes |

### 4.2 Chain construction

```
entry_hash = SHA256( prev_hash_utf8 ‖ data_json_utf8 )
```

where `data_json` is the JSON serialization of exactly the seven fields
`{agent_id, tool, action, input_hash, output_tokens, role, event_type}` in
that key order. Producers MUST serialize deterministically (stable key
order, no insignificant whitespace). The hex digest is lowercase.

### 4.3 Verification

A verifier, given the log and optionally the engine's public key, MUST:

1. replay the chain from `"genesis"`, recomputing every `entry_hash`;
2. reject on the first link whose `prev_hash` or recomputed hash mismatches;
3. when a public key is supplied, verify each present `signature` over the
   `entry_hash` bytes (Ed25519, RFC 8032).

Result: `{ total_entries, valid, first_invalid_at }`. A missing signature
on individual entries (early boot) degrades provenance, not chain
integrity; verifiers SHOULD report unsigned spans.

### 4.4 Security considerations

The chain proves *order and integrity after the fact*, not real-time
completeness: a malicious producer can omit events before writing —
mitigations (counter-signing, periodic anchoring of head hashes to an
external timestamping authority) are deployment concerns, signaled but not
mandated in v0.1. Key management determines signature value: engine keys
SHOULD be rotated and the rotation itself recorded as an entry.

---

## Part 5 — Event Vocabulary

*Schema: [`schemas/event.schema.json`](schemas/event.schema.json)*

A shared vocabulary for governance-relevant runtime events so dashboards,
SIEMs and policy engines can consume any OCP pipeline without bespoke
adapters. Wire shape:

```json
{ "id": 412, "timestamp": "2026-06-11T07:00:00Z",
  "kind": { "type": "policy_violation", "role": "reviewer",
            "tool": "ctx_shell", "reason": "tool denied by pack finance-eu" } }
```

`kind.type` is the discriminator from the **Event-Type registry** (§R4).
v0.1 standardizes the governance core: `tool_call`, `agent_action`,
`knowledge_update`, `budget_warning`, `budget_exhausted`,
`policy_violation`, `role_changed`. Producers MAY emit additional
implementation-specific types prefixed `x-`; consumers MUST ignore unknown
types rather than fail.

Security: events are telemetry, not evidence — they carry no chain or
signature. Anything with accountability weight MUST also be recorded in
Part 4. Producers MUST redact payload fields (`reason`, `key`, paths) like
any other emitted text.

---

## Registries

Extension rule (§R0): identifiers not in these registries MUST use an
`x-` prefix. Registry additions happen via the RFC process
([GOVERNANCE.md](../GOVERNANCE.md)); entries are never removed within a
major version, only deprecated.

**R1 — Capabilities (v0.1):** `fs:read`, `fs:write`, `fs:delete`,
`net:outbound`, `exec:sandbox`, `exec:unrestricted`, `knowledge:read`,
`knowledge:write`, `cross_project`, `config:write`, `agent:manage`.

**R2 — Source kinds (v0.1):** `read`, `shell`, `search`, `provider`,
`other`.

**R3 — Evidence event types (v0.1):** `tool_call`, `tool_denied`,
`path_jail_violation`, `budget_exceeded`, `cross_project_access`,
`rate_limited`, `security_violation`, `role_changed`, `secret_detected`,
`agent_registered`, `agent_suspended`, `agent_resumed`,
`agent_decommissioned` (agent identity lifecycle — every registered
agent identity has a human owner; suspension and decommissioning MUST be
recorded in the evidence chain).

**R4 — Event types (v0.1):** `tool_call`, `agent_action`,
`knowledge_update`, `budget_warning`, `budget_exhausted`,
`policy_violation`, `role_changed`.

## Versioning

The spec versions as a whole (v0.1, v0.2, …); each Part carries an integer
`schema_version` where its objects are self-describing. Within a major
version: additive evolution only — new optional fields, new registry
entries. Field removal/retyping or registry semantics changes require a
major version. Drafts (`-draft`) carry no stability promise.

## Relationship to MCP

OCP objects are payloads, not a transport. A pipeline exposing tools over
MCP SHOULD surface OCP objects in tool results and resources unchanged
(e.g. an IR document as an MCP resource, a check result in a tool error).
Nothing in OCP assumes or replaces MCP.
