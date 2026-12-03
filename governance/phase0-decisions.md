# Phase 0 Decisions Log

**Governance Mode**: Founder + AI Collaborator
**Phase**: Phase 0: Founding
**Review Status**: Subject to retroactive community review when Phase 1 begins (10+ active contributors)

This file documents all decisions made during Phase 0. In accordance with [GV-021](decision-making.md), all Phase 0 decisions are logged here and will be subject to retroactive community review during Phase 1.

---

## Decision Log

### D-001 — Constitution Ratified

**Date**: 2026-03-05
**Decision**: The Agentism Constitution v1.0.0 is ratified, establishing the five Core Principles (CP-001–CP-005), the Three-Layer Flexibility Architecture, Human-AI Collaboration Standards, and the bootstrapping governance structure.
**Rationale**: The project requires a stable foundational document before any community recruitment. A founder-drafted constitution is standard bootstrapping practice; it will be retroactively reviewable and amendable through Phase 1 governance.
**Dissent**: None recorded (sole decision-maker at this phase).
**Made by**: Founder

---

### D-002 — Phase 0 Deliverables Defined

**Date**: 2026-03-05
**Decision**: Phase 0 deliverables are defined as: (1) SRS published, (2) repository structure aligned with SRS Section 07.3, (3) core principles published as DRAFT documents, (4) governance framework published, (5) Hugo website deployed, (6) GitHub community infrastructure established, (7) official communication channels established, (8) transparency and accountability framework in place.
**Rationale**: Clear deliverables define the conditions for Phase 0 exit and Phase 1 entry. These deliverables were designed to be completable by the Founder alone, without requiring community participation.
**Dissent**: None recorded.
**Made by**: Founder

---

### D-003 — Technology Stack Selected

**Date**: 2026-03-05
**Decision**: 
- Static site generator: Hugo (single binary, built-in i18n, zero-JS output by default)
- Readability tool: Python / textstat (Flesch-Kincaid scoring)
- Credential management: Bitwarden Teams

**Rationale**: Hugo selected over alternatives (Gatsby, Jekyll, Next.js) for zero-dependency deployment, strong multilingual support, and no JavaScript requirement. Textstat selected as the simplest library providing validated FK Grade scoring. Bitwarden selected for open-source credential management with team features.
**Dissent**: None recorded.
**Made by**: Founder, with AI Collaborator research support (Claude Sonnet 4.6 via GitHub Copilot)

---

### D-004 — AI Collaboration Disclosed

**Date**: 2026-03-05
**Decision**: Phase 0 documentation (SRS, constitution, spec, plan, tasks, and all deliverable files) was co-developed with an AI Collaborator (Claude Sonnet 4.6 via GitHub Copilot). This is disclosed in accordance with CP-004 and the Human-AI Collaboration Standards in the constitution.
**Scope**: AI assistance included: requirements analysis, spec drafting, content generation, structure design, and code generation. All content reviewed and approved by the Founder.
**AI does not vote**: This disclosure does not grant the AI Collaborator any governance rights.
**Made by**: Founder
**Correction (2026-11-30)**: A review of the tool records showed that a second model, Claude Opus 4.6 (via GitHub Copilot), was also used during Phase 0. It was used for the SRS, the constitution and the specification, and later for `TRADEMARK.md` and the brand documents. Claude Sonnet 4.6 (via GitHub Copilot) wrote the first version of the other deliverable files. The label at the end of each document names the model used for it.

---

### D-005 — Social Media Accounts and Funding Platform Moved to Phase 1

**Date**: 2026-12-03
**Decision**: The official social media accounts and the funding platform (Open Collective) will be set up in Phase 1, not in Phase 0. During Phase 0 the official channels are the GitHub repository, GitHub Discussions and the project email address.
**Rationale**: The project has no contributors yet. These channels would have no audience to serve, and no second person to help run them. A funding platform should also have two administrators, and the project has one person until a Core Maintainer joins.
**Effect**: The [progress tracker](phase0-progress.md) no longer lists these two items as Phase 0 tasks. The [official channels](../content/official-channels.md) page lists both as planned for Phase 1.
**Dissent**: None recorded (sole decision-maker at this phase).
**Made by**: Founder

---

*This log will be expanded as Phase 0 continues. When Phase 1 begins, this entire log will be opened for community review and any decision may be challenged through the standard proposal process.*

---

*This document was co-developed with AI Collaborators (Claude Sonnet 4.6 via GitHub Copilot; later edits: Claude Fable 5.2 via Claude Code). Reviewed and approved by the Founder. Per CP-004 and HAI-001.*
