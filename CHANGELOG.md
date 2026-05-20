# Changelog

All notable changes to this skill are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this skill follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **Phase 3 generalization check (Step 1.5):** Before presenting the dimension proposal to the user, the agent answers three questions about whether the dimensions depend on source-set artifacts vs. capture audience structure, and what would falsify them. Closes the F0 Process Gate 5 (Generalization Check) gap identified in the post-implementation audit.
- **Cell rationale now requires the differentiating reasoning move.** Each cell rationale answers what the cell captures, why it matters, *and* what in the sources made the cell visible as distinct from its neighbors. Updated in both `PHASE_3_DESIGN.md` Step 5 and the `audience-matrix.md` template.
- **Diversified load-trigger examples across domains** (donor fundraising, sports league launch, institutional partnership, donor stewardship) to prevent single-domain anchoring identified in the audit. Updated in `PHASE_3_DESIGN.md` and `audience-matrix.md`.
- Initial skill implementation
  - Three-session architecture matching `building-context-libraries`: Setup + Comprehend Pass 1 → Comprehend Pass 2 + Design → Build, with mandatory session breaks
  - Four source classes: direct audience research (A), competitive/sector research (B), internal strategy documents (C), and LLM-modeled audience knowledge (D) with F0-compliant testing discipline
  - Two-pass comprehension structure (recognition with sources loaded → synthesis with sources mostly out of context) to prevent collapse toward sector-applicable rather than organization-specific dimensions
  - Suggested-default dimension pairs (engagement stage × relationship type; decision authority × motivation orientation; channel × information appetite; proximity × stake) offered as Phase 3 starter scaffolding, replaceable by source-driven derivation
  - Matrix-with-activatable-modules output shape: cells classified as substantive / thin / modeled-only / intentionally empty / coverage gap, each substantive cell linked to a sub-profile metaprompt with `load_when:` triggers
  - Per-module Runtime Frame Set and Substantive Source Surface gates to prevent persona-shape leakage and build-perspective contamination
  - Downstream handoff format for `building-context-libraries` consumption (matrix, modules, source-index, process-log)
  - Templates for build-state, process-log, source-index, audience-matrix, sub-profile-module, per-source-note, signal-log, modeled-data-picture, and suggested-default-dimensions

---

[Unreleased]: https://github.com/WeMakeGood/generating-audience-profiles/compare/HEAD
