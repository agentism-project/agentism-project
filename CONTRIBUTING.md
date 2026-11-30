# Contributing to Agentism

Thank you for your interest in contributing.

This is the full reference. If you want the short version, read [How to Participate](content/guides/how-to-participate.md) first.

**You do not need to know Git, and you do not need to be a developer.** There are two paths, and both lead to the same review.

Everyone who takes part agrees to follow the [Code of Conduct](CODE_OF_CONDUCT.md). If you meet a term you do not know, check the [glossary](content/glossary.md).

---

## How an idea becomes part of the project

```
 Your idea
     |
     v
 Talk about it  ---->  Formal proposal  ---->  Debate  ---->  Decision  ---->  Published
 (email, issue,        (proposal             (public,        (recorded,       (merged into
  discussion)           template)             time-limited)   with reasons)    this repository)
```

Small fixes, such as a typo or a broken link, do not need a formal proposal. Send them directly and they are reviewed.

Formal proposals follow the stages in the [decision-making process](governance/decision-making.md): SUBMIT → TRIAGE → DEBATE → RESOLVE → MERGE or ARCHIVE.

---

## Path 1: without Git

Pick whichever is easiest for you.

| Way | What you need | Good for |
|-----|---------------|----------|
| **Email** to agentism.project@gmail.com | Nothing | Questions, feedback, ideas, joining a working group |
| **Issues** on GitHub | A free GitHub account | Reporting an error, suggesting content, submitting a proposal |
| **Discussions** on GitHub | A free GitHub account | Open conversation and debate |

**About Discussions:** GitHub Discussions is the planned home for open conversation. If the repository shows a **Discussions** tab, you can post there. If it does not show one yet, use email. Issues and Discussions both need a GitHub account; email does not.

### Sending an idea or feedback by email

1. Write to **agentism.project@gmail.com**.
2. Say which document or topic your message is about.
3. For a formal proposal, start the subject line with `PROPOSAL:`.

### Opening an issue

1. Go to the [issues page](https://github.com/agentism-project/agentism-project/issues) and choose **New issue**.
2. Pick a template:
   - **Content Suggestion** — new content, or an improvement to existing content
   - **Bug Report** — a broken link, a formatting problem or a factual error
   - **Proposal** — a formal proposal for change
3. Fill in the template and submit it.

### Reviewing a draft

Every document marked **DRAFT** needs readers. You do not need to be an expert. It is useful to say "I did not understand this sentence" or "this example helped me". Send your comments by email or as a Content Suggestion issue.

---

## Path 2: with Git

1. **Fork** the repository on GitHub.
2. **Create a branch** for your change: `git checkout -b short-description`
3. **Make your change.** Keep each pull request to one topic.
4. **Commit** with a message that says what changed and why.
5. **Push** the branch to your fork and **open a pull request** against `main`.
6. Fill in the pull request template.

### What is checked automatically

| Check | Applies to | What it requires |
|-------|------------|------------------|
| Readability | `principles/` and `content/` | A Flesch-Kincaid grade between 7 and 12. A document with a "Plain-Language Summary" section is scored on that section |
| Links | Every markdown file | No dead links |

You can run the readability check yourself:

```
pip install -r tools/readability-checker/requirements.txt
python tools/readability-checker/check_readability.py path/to/file.md
```

### Changes that need a proposal first

A change to a principle, to a governance rule, or to anything that alters what the project stands for needs a formal proposal before a pull request. Use the [proposal template](governance/proposals/TEMPLATE.md). The thresholds for each kind of change are in the [decision-making process](governance/decision-making.md).

---

## Rules for all contributions

- **Write plainly.** Use short sentences and explain terms.
- **Label AI use.** If AI wrote or drafted any part of your contribution, say so and name the model or system. This is required by [CP-004](principles/CP-004-transparency.md).
- **Disclose conflicts of interest** that are relevant to your contribution.
- **Licences.** Contributions are published under the project's licences: [MIT](LICENSE) for code and [CC BY-SA 4.0](LICENSE-docs) for documents.

## What happens next

- All contributions are reviewed before they are integrated.
- You will receive a response within 30 days.
- If your contribution is accepted, you are credited by name, or by a pseudonym if you prefer.
- If it is not accepted, you receive written feedback that explains why and how to revise it.

During Phase 0, the Founder reviews contributions. Each decision is recorded in the [Phase 0 decisions log](governance/phase0-decisions.md).

---

*This document was co-developed with an AI Collaborator (Claude Fable 5.2 via Claude Code). Reviewed and approved by the Founder. Per CP-004 and HAI-001.*
