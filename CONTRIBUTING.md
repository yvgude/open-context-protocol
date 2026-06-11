# Contributing

OCP is in **v0.1-draft**: the most valuable contribution is adversarial
review — places where the spec is ambiguous, unimplementable, or
accidentally leaks implementation detail.

- **Spec bugs / ambiguity** → open an issue with the section number and a
  concrete failing interpretation.
- **New fields, registry entries, parts** → RFC process, see
  [GOVERNANCE.md](GOVERNANCE.md). Issues first; PRs that change normative
  text without an accepted RFC are closed.
- **Editorial fixes** (typos, broken links, non-normative clarity) → PR
  directly.
- **Schemas are normative**: any schema change is a spec change and goes
  through the RFC process. Schema PRs must keep `additionalProperties`
  semantics intact — closed objects stay closed.

By contributing you license text under CC-BY 4.0 and schemas under
Apache-2.0 (the repository licenses).
