---
title: KoL Requirements Rubric
---

# KoL Requirements Rubric

**What this is:** the rubric used to review a spec for a KoLmafia contribution **before any code is written**. A reviewer (human or AI) scores the spec against it, and the spec is revised until it passes. Every pull request links the exact version of this file it was scored against.

**How it differs from a general-purpose requirements rubric** (revised 2026-12-01):
- A 10th dimension, **Upstream Fit & Stewardship**, so the total is **/50** and the block threshold is **39** (the same 78% bar as 35/45).
- **Pass/fail gates (G1–G8)** that block regardless of score.
- KoLmafia-specific red flags.
- An **applicability** step: the new dimension and gates depend on where the work is going.

**Where the rules come from:** KoLmafia's `CONTRIBUTING.md`, `AGENTS.md` and `.github/CODEOWNERS` (r29430), plus a look at the last 500 pull requests to `kolmafia/kolmafia` (2026-05-27 to 2026-12-01). See *Evidence* at the end.

---

## Step 0: decide applicability

Before scoring, say which kind of deliverable the spec describes:

| Kind | Example | Dimension 10 | Gates | Total / block below |
|---|---|---|---|---|
| **Upstream** | a pull request to `kolmafia/kolmafia` | full | G1–G8 | /50, block < 39 |
| **Community script** | an ASH/JS script or relay override others install (for example QuestMap) | adapted: "maintainers" means the script's users and any repo it joins; forum thread means the script's kolmafia.us thread or README | G2, G5, G6, G8 | /50, block < 39 |
| **Personal tool** | the author's own login scripts and tools | not scored | G8 only | /45, block < 35 |

If the kind is unclear, ask before reviewing.

---

## Evaluation Rubric

Score each dimension 1–5.

| Score | Meaning |
|-------|---------|
| 1 | Missing or unusable |
| 2 | Incomplete — significant gaps |
| 3 | Adequate — covers basics, misses edge cases |
| 4 | Good — thorough with minor gaps |
| 5 | Excellent — comprehensive and unambiguous |

### 1. Clarity & Precision (Weight: High)
- Requirements stated in clear, unambiguous language?
- Technical terms defined or referenced?
- Consistent terminology throughout?
- Vague words (should, may, might) avoided or qualified?

### 2. Completeness (Weight: High)
- All functional requirements specified?
- Non-functional requirements addressed (performance, security, scalability)?
- Edge cases and error conditions documented?
- All user roles/personas and their needs covered?
- Data requirements (formats, validation, storage) specified?
- **Architectural constraints specified?** An autonomous agent will only follow constraints that are written down. The spec must constrain:
  - **Separation of concerns** — which logic belongs in which module/layer? Are boundaries explicit?
  - **Business rule isolation** — are business rules sequestered from infrastructure, I/O, and presentation? Can they be tested independently?
  - **Single responsibility** — does each task/module have one reason to change?
  - **Dependency direction** — do dependencies point inward? Are circular dependencies prohibited? *(KoLmafia: engine packages must not gain new `swingui` / `javax.swing` imports; see Dimension 10.)*
  - **Interface stability** — are public interfaces/contracts defined so parallel agents can work against stable boundaries?
  - **Open/closed compliance** — can the design be extended without modifying existing working code? Are extension points specified?
  - **Failure and rollback** — are failure modes, partial-failure states, and rollback procedures specified for each operation?
  - **State management** — is it clear what is mutable, who owns state transitions, and what atomicity guarantees are required?
  - **Substitutability** — does the spec isolate interfaces so a swapped component doesn't cascade?
  - **Function size constraints** — functions target ~100 lines or fewer; over 300 lines is blocking. This must be stated to implementing agents.

### 3. Testability (Weight: High)
- Each requirement verifiable through testing?
- Acceptance criteria defined for each feature?
- Expected inputs and outputs specified?
- Boundary conditions documented?
- Success/failure criteria measurable?

### 4. Consistency (Weight: Medium)
- No conflicting requirements?
- All sections align with stated goals?
- Level of detail consistent throughout?
- Referenced components exist and align? *(For KoLmafia, spot-check cited files and line numbers against the reference copy.)*

### 5. Traceability (Weight: Medium)
- Requirements uniquely identifiable?
- Clear linkage to objectives?
- Dependencies between requirements and tasks documented?
- Priority/importance indicated?

### 6. Feasibility (Weight: Medium)
- Technical constraints acknowledged?
- Resource/time implications realistic?
- External dependencies identified?
- Assumptions explicitly stated?

### 7. User Experience (Weight: Medium)
- User workflows documented?
- UI/UX requirements specified where applicable?
- Accessibility requirements addressed (keyboard access, readable widths, no reliance on hover alone)?

### 8. Security & Compliance (Weight: High where applicable)
- Security requirements specified?
- Data privacy considerations addressed? *(KoL: account passwords, kmail contents, anything sent to kolmafia.us or other players.)*
- Authentication/authorization requirements clear?
- Injection surfaces (Swing HTML, relay pages, ASH `visit_url`) handled?

### 9. Maintainability (Weight: Low–Medium)
- Document well-organized and navigable?
- Versioning/change history maintained?
- Future extensibility considerations noted?

### 10. Upstream Fit & Stewardship (Weight: High)

The contributor is a newcomer to a community project about 15 years old, built on a game that is 23. The spec is judged on whether the maintainers would want it and whether it leaves their work intact.

- **Forum first.** Does the plan open a kolmafia.us thread **before** the pull request, stating the questions for maintainers? (`CONTRIBUTING.md`: "Before creating a PR, we strongly recommend creating a bug in the KoLmafia forums … to discuss whether the change is a good idea.")
- **Worth its upkeep.** Is the benefit broad, and is the code added proportional to it? `CONTRIBUTING.md`: "A patch that changes a lot of code to implement a feature of at best niche interest is unlikely to be accepted." Is every helper justified, with no code added for later? (See PR #3612.)
- **Add, don't rewrite.** Are the changes to existing files listed as named hook points with line counts? No restructuring of existing classes, no edits to maintainer-written tables, labels or layouts, no reformatting or "while I'm here" cleanups.
- **Opt in for visible change.** Is any change to default behavior or appearance off by default, or agreed with maintainers first? (`CONTRIBUTING.md`: "A patch that changes an existing feature will need some discussion.")
- **Fail back to today, defensively and idempotently.** Do missing, stale or broken parts of ours leave KoLmafia behaving exactly as without them? Does our code check before it acts (guard clauses, `try`/`catch` at the hook, null checks on lookups) rather than assume? Is it **idempotent**: does running the hook again, rebuilding a page, or turning the feature off and on give the same result as running it once, never stacking changes or leaving a half-changed state?
- **Drift fails the build, not the user.** Do tests catch upstream renames or removals of what we depend on (setting names, data files, hook methods)?
- **House patterns.** Does it follow existing conventions instead of inventing new ones?
  - **Data files:** versioned, read through `FileUtilities.getVersionedReader`, with a `KoLConstants` version constant and an entry in `DataFileMechanicsTest` (precedent: PR #3549, `cup_of_13s.txt`).
  - **Readers:** small `*Database` classes in `persistence`.
  - **Layering:** Swing code in `swingui`, matching the current engine/Swing split (PRs #3964, #3972, #3976, #3980).
  - **Reuse:** existing utilities before new ones (for example `CharacterEntities.escape`, `PreferenceListenerRegistry` with `unregisterListener`, `PreferenceButtonGroup`).
  - **New patterns flagged:** anything KoLmafia doesn't do yet (for example custom annotations; there's no `@interface` in `src/main/java`) is raised as a question, with a fallback that uses an existing pattern.
- **Lifecycle hygiene.** Does anything registered with KoLmafia (listeners, components) have a defined unregister/dispose point (window closed, look-and-feel change, character switch via `Preferences.reset`)?
- **Small, reversible PRs.** One thing per pull request, each revertible alone. Large work is sent as a series, with any enforcement or check added last (maintainer guidance on PR #3905).
- **Their test style.**
  - **Framework:** JUnit 5 with Hamcrest `assertThat`.
  - **Layout:** test paths mirror source paths, and new tests go at the bottom of existing test files or in a `@Nested` class.
  - **Helpers:** `Player.withXxx` for setup, `Cleanups` for teardown, and fixtures in `src/test/root`.
  - **Settings tests:** `KoLCharacter.reset("<TestClass>")` in `@BeforeAll`, or settings writes silently no-op (`AGENTS.md`).
- **Their format.** `./gradlew spotlessApply` (Google Java Style) and `./gradlew check` pass.
- **AI disclosure.** Does the PR plan include the full **PR disclosure block** (see Gates): the AI-assistance statement with the author's background, the pinned rubric link, and the rubric copy? `AGENTS.md` asks for the model name and version.
- **Review responsiveness.** Does the plan expect replies to review within a few days? Unanswered reviews are closed at about 7 days (PR #3788).
- **Current upstream checked.** Does the spec name the revision it was built against, and has the recent history of every touched file been checked for in-flight work?

---

## Gates (pass/fail; any failure blocks regardless of score)

| Gate | Fails when |
|---|---|
| **G1 Forum first** | A user-visible change or a new pattern has no planned kolmafia.us thread before the PR. |
| **G2 Disclosure block** | The PR plan lacks any part of the **PR disclosure block** below: the AI-assistance statement (model name and version, plus the author's background), the link to the published rubric at a fixed revision, or the rubric's `.md` copy. |
| **G3 Hook points** | Existing code is changed outside the listed hook points, or existing classes are restructured, without maintainer agreement recorded in the spec. |
| **G4 Opt-in** | Default behavior or appearance changes without being opt-in, and without recorded maintainer agreement. |
| **G5 Tests** | No tests are planned, or they don't follow the house style above. |
| **G6 Dependencies** | A new library or plugin is added. (KoLmafia already ships FlatLaf and SwingX; use those. Anything new needs the secure-installer check, the 7-day release-age rule, and maintainer agreement.) |
| **G7 Stale base** | The spec cites no upstream revision, or the touched files' recent history wasn't checked. |
| **G8 Wiki politeness** | Research or tooling fetches wiki.kingdomofloathing.com in bursts, in parallel, with retries, or with a faked browser user-agent. One page at a time, offline archive first. Requests identify themselves honestly; no browser user-agent is sent. |

### PR disclosure block (required by G2)

Every pull request description (and the Task 0 forum post) carries these three parts:

1. **The AI-assistance statement**, in these words, with the model filled in:

> This change was written with AI assistance (Claude, model and version stated) under the direction of the human author, a professional software developer of legacy WPF and .NET desktop applications dating back as far as 2003. This isn't vibe coding: the change was specified first, scored against a written requirements rubric (linked below, with a copy attached), and reviewed by the author before submission.

2. **A link to the published rubric,** pinned to the exact revision the change was scored against (a commit link, not a moving branch link).
3. **A copy of the rubric as `.md`,** inside a collapsible `<details>` section of the PR description. It is **not** committed to KoLmafia's repository, because that would be a file outside the hook points (G3).

**Don't report scores publicly.** The score and gate results stay in our own review notes. They are not posted in forum threads or PR descriptions (a maintainer gently teased the first post that did, 2026-12-01).

---

## Review Process

1. **Applicability:** state the kind of deliverable (Step 0).
2. **Read** the entire document to understand scope and context.
3. **Analyse** each section against the relevant dimensions.
4. **Check the gates** that apply; quote the evidence for each pass or fail.
5. **Identify** gaps with specific location references.
6. **Cross-check** internal consistency and cited KoLmafia sources (spot-check, don't audit everything).
7. **Score** each dimension with justification.
8. **Recommend** prioritized, actionable improvements.

---

## Output Format

```markdown
# Requirements Review: [Document Name]

## Executive Summary
- Deliverable kind: Upstream | Community script | Personal tool
- Overall Readiness: Ready | Needs Minor Revisions | Needs Major Revisions | Not Ready
- Overall Score: X/50 (or X/45 for personal tools)
- Gates: all pass | failed: [list]
- Critical Issues: [count]
- Key Strengths: [brief list]
- Primary Gaps: [brief list]

## Detailed Scores

| Dimension | Score (1–5) | Justification |
|-----------|-------------|---------------|
| Clarity & Precision | X | ... |
| Completeness | X | ... |
| Testability | X | ... |
| Consistency | X | ... |
| Traceability | X | ... |
| Feasibility | X | ... |
| User Experience | X | ... |
| Security & Compliance | X | ... |
| Maintainability | X | ... |
| Upstream Fit & Stewardship | X or n/a | ... |

## Gates

| Gate | Result | Evidence |
|------|--------|----------|

## Critical Issues (Must Fix Before Implementation)
## Major Recommendations (Should Fix)
## Minor Suggestions (Nice to Have)
## Missing Sections / Elements
## Open Questions Requiring Clarification
```

If the caller asks for a compact report, keep: score, readiness, gate results, then issues ranked by severity.

---

## Red Flags

The user-level red flags, plus these for KoLmafia work:

- "Simple", "easy", "just" — complexity-hiding words.
- No failure or rollback plan; business logic mixed with UI; no module boundaries.
- Task scope implies a function over 300 lines.
- "Clean up", "tidy", "modernize" or "refactor" applied to code the contributor didn't write.
- One big pull request where a series would do.
- A new abstraction (framework, annotation system, registry) where a data file or an existing helper would do.
- Engine code (`request`, `session`, `persistence`, `preferences`) gaining Swing imports.
- A visible change that is on by default.
- Listeners or components registered with no unregister point.
- No plan for how the PR text explains the change to a maintainer reading it cold.
- Settings, item or monster names hard-coded in several places with nothing that fails if upstream renames them.
- Wiki facts used without a citation, or fetched live when the offline archive would do.

---

## When to Block

Recommend NOT READY if:
- The score is below the threshold for the deliverable kind (39/50 upstream and community; 35/45 personal).
- Any dimension scores 1.
- Any applicable gate fails.
- Critical security requirements are missing.
- The data model or API contracts are undefined.
- There are no architectural constraints on module boundaries.
- There's no failure or rollback specification for destructive operations.
- Function size constraints aren't communicated to implementing agents.

---

## Behavioural Guidelines

- **Be specific:** reference exact sections, IDs, or quotes.
- **Be constructive:** frame feedback as improvements.
- **Prioritize ruthlessly:** separate blocking issues from nice-to-haves.
- **Consider context:** a phase marked "proposal for a later PR" is judged as a proposal, but the gates still apply to it.
- **Ask first:** if the deliverable kind or context is unclear, ask before reviewing.

---

## Self-Check Before Finalizing

- [ ] Deliverable kind stated
- [ ] All applicable dimensions scored with justification
- [ ] Every applicable gate marked pass or fail with evidence
- [ ] Critical issues are truly blocking
- [ ] Recommendations are actionable and specific
- [ ] Executive summary matches detailed findings
- [ ] No contradictions within the review

---

## Evidence (snapshot 2026-12-01, `kolmafia/kolmafia`, last 500 PRs)

| Fact | Value |
|---|---|
| Merged / closed without merging | 467 / 28 (94% merged) |
| Time to merge | median about 6 h; 90% within about 40 h |
| Authors with 3 or fewer PRs | 21 decided PRs, 15 merged |
| Review requirement | every PR assigned to `@kolmafia/staff` (`CODEOWNERS`), at least one core-dev review (`CONTRIBUTING.md`) |

Pull requests whose outcomes shaped specific rules:
- **#3612:** closed by its author during review (scope of helpers).
- **#3788:** closed after review went unanswered for 7 days, with an invitation to reopen (review responsiveness).
- **#3564:** closed by its author, later continued by a maintainer (contested design).
- **#3905:** split into a series at the maintainers' request, with the enforcement part last (PR slicing).
- **#3549:** a new data file with a small reader (house pattern for data files).

Refresh these figures if this file is more than about 6 months old.

---

License: BSD 3-Clause, the same as KoLmafia. Feedback is welcome on kolmafia.us, in the thread for each proposal.
