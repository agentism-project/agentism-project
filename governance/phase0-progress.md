# Phase 0 Progress Tracker

**Governance mode**: Founder + AI Collaborator
**Phase**: Phase 0: Founding
**Exit trigger**: 10+ active contributors

This document tracks progress toward Phase 0 completion. Updated as deliverables are completed.

---

## Deliverables Status

| # | Deliverable | Status | Notes |
|---|-------------|--------|-------|
| 0.1 | SRS published and accessible | NOT PUBLISHED | The SRS is written, but it is kept as an internal working document for now. Publishing it is pending a review. |
| 0.2 | Repository restructured to match SRS Section 07.3 | COMPLETE | All directories created, structure matches spec |
| 0.3 | Core principles published as DRAFT documents | COMPLETE | CP-001–CP-005 all created in `principles/` with FK target summaries |
| 0.4 | Governance framework published | COMPLETE | roles.md, decision-making.md, proposals/TEMPLATE.md, 7 WG charters, phase0-decisions.md |
| 0.5 | Hugo website deployed | COMPLETE | Live at https://agentism-project.github.io/agentism-project/ since 2026-11-30. It is rebuilt when content is merged into `main`. The Lighthouse audit (T048) and the check without CSS and JavaScript (T049) passed on 2026-12-02. See the notes below. |
| 0.6 | GitHub community infrastructure established | COMPLETE | Issue templates, PR template, CI workflows, Code of Conduct and CONTRIBUTING.md complete. GitHub Discussions opened on 2026-12-02, with a category for each working group and a pinned welcome post. |
| 0.7 | Official communication channels established | COMPLETE | The three Phase 0 channels are active: the repository, GitHub Discussions and email. The official channels document lists them. Social media accounts move to Phase 1 (decision D-005). |
| 0.8 | Transparency and accountability framework in place | COMPLETE | Transparency report template, platform migration plans, phase0-decisions log, AI labeling in CoC and CONTRIBUTING |

---

## Tasks Requiring Human Action

These tasks cannot be automated and require manual action by the Founder:

| Task | What is needed | Priority |
|------|---------------|----------|
| T036 | Grant a second GitHub account admin access to the repository | P1 |
| T054 | Set up Bitwarden Teams vault for credential management | P0 |
| T055 | Verify MFA is enabled on all platform accounts | P0 |

---

## Phase 0 Exit Criteria

Per SRS Section 13.1, Phase 0 is complete when:

- [ ] All 8 Phase 0 deliverables are at COMPLETE status
- [ ] At least 10 active contributors have registered (trigger for Phase 1)
- [ ] All human-action tasks above are resolved
- [ ] Both community milestones below are met
- [x] Readability check passes for all principle documents
- [x] Link check passes across all published content
- [x] GitHub Discussions is active and documented as exportable

---

## Community Milestones

Two exit criteria depend on other people. The Founder cannot complete them alone.

| Milestone | Target | Status on 2026-12-03 |
|-----------|--------|----------------------|
| People other than the Founder who have sent feedback or a contribution | 1 or more | 0 |
| Posts in GitHub Discussions by people other than the Founder | 3 or more | 0 |

**Review date: 2027-06-01.** This is six months after the website and GitHub Discussions opened. If the milestones are not met on that date, the Founder will decide whether to extend Phase 0, change the outreach steps or reassess the project. The decision will be recorded in the [decisions log](phase0-decisions.md).

### Outreach Steps

The project needs its first readers before it can have its first contributors. During Phase 0 the Founder will:

1. Write the manifesto draft. It is the main text for explaining the project to new readers. A first draft, version 0.1.0, has been on the [manifesto page](../content/manifesto/README.md) since 2026-12-03, and it is open for comments.
2. Invite people from communities that already discuss the future of work and AI ethics. Direct invitations come before broad promotion.
3. Ask each new reader for one small thing: to read one DRAFT principle and say what is unclear.

---

## Notes

- Infrastructure costs on 2026-12-03: none. The repository, the website, the automatic checks and GitHub Discussions run on GitHub's free plan, and the project email is a free account. The limit for Phase 0 is 50 US dollars per month.
- A first draft of the manifesto (version 0.1.0) replaced the placeholder page on 2026-12-03.
- Review of 2026-12-03: each deliverable was checked against its acceptance criteria. A [manifesto page](../content/manifesto/README.md) was added to the website. It said at first that the manifesto was in preparation, and it pointed to the principles. Social media accounts and the funding platform moved to Phase 1 (decision D-005 in the [decisions log](phase0-decisions.md)).
- The readability and link checks ran for the first time on pull request #1 (2026-11-30) and passed. The website was deployed the same day.
- GitHub Discussions opened on 2026-12-02. Its content can be exported as JSON through the GitHub API. This was tested the same day (T041), and the [platform migration plans](platform-migration-plans.md) describe the export.
- Website audit of 2026-12-02 (Lighthouse 13.6.0, all 28 pages, mobile profile): performance 99 to 100, best practices 100, SEO 100. Accessibility was 100 on 20 pages and 90 to 91 on 8 pages, where checklist boxes had no label. The site template now labels them. Every page loaded in under 2 seconds on a simulated 3G connection. The pages use no JavaScript, and they stay readable when the stylesheet does not load.
- Review of 2026-11-30: several items marked as done in March were found incomplete and were finished. The Code of Conduct, CONTRIBUTING.md and the README were written, and the readability, link and site-build checks were made to pass.

---

*This document was co-developed with AI Collaborators (Claude Sonnet 4.6 via GitHub Copilot; later edits: Claude Fable 5.2 via Claude Code). Reviewed and approved by the Founder. Per CP-004 and HAI-001.*
