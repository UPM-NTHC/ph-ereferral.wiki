<!-----



Conversion time: 6.538 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs™ to Markdown version 2.0β2
* Mon Mar 09 2026 16:26:10 GMT-0700 (Pacific Daylight Time)
* Source doc: Sprint Planning Toward Connectathon Readiness
----->


**  PeReF Sprint Plan (Simple) — Pure Iteration from Small IG Slice → Full IG**

**NTHC FHIR IG Team delivers each sprint + CDG/TDG review gates + PO approval + decision hygiene**

**Sprint windows (2-week cadence)**



* **Sprint 0:** Feb 7–Feb 20, 2026
* **Sprint 1:** Feb 21–Mar 6, 2026
* **Sprint 2:** Mar 7–Mar 20, 2026
* **Sprint 3:** Mar 21–Apr 3, 2026
* **Sprint 4:** Apr 4–Apr 17, 2026
* **Sprint 5:** Apr 18–May 1, 2026
* **Sprint 6:** May 2–May 15, 2026

**Rest time after every sprint (built-in, simple)**



* **Cooldown/Rest = the last day of every sprint** (the end date above).
    * No new scope. No big merges expected.
    * Only: rest, light admin, Decision Log tidy-up, backlog grooming, and handover prep for next sprint.

**How it works (same for every sprint)**



* **NTHC FHIR IG Team** iterates on the **same IG** each sprint (add, refine, tighten).
* **End-of-sprint gate:** NTHC demo → **CDG (clinical)** + **TDG (technical)** review/decisions → **PO** approves/sends back → **Decision Log** updated.
* Next sprint starts by implementing the **Feedback Pack** (issues/PRs), then expanding IG coverage a bit more.
* Testing evolves **by-hand → automated**, stays **state-based + multi-participant** (and multi-server where feasible).

**Three minimal artifacts (updated every sprint)**



1. **IG Coverage Map** *(owner: NTHC)* — Narrative / Profile / Example / Test evidence
2. **Demo Pack** *(owner: NTHC; pre-check by PO)* — IG preview + changes + test evidence + decision asks
3. **Feedback Pack** *(compiled by NTHC; finalized by PO)* — Decisions / Change requests / Clarifications → GitHub issues linked to PRs

**Responsibility rule (simple)**



* **NTHC FHIR IG Team:** delivery (IG text, profiles, examples, CI, tests, guides), Coverage Map, Demo Pack
* **CDG:** clinical decisions; not responsible for delivery
* **TDG:** technical/FHIR decisions; not responsible for delivery
* **IG Product Owner (PO):** review outputs, approve/send back, resolve trade-offs, maintain Decision Log

**Sprint Plan (2-week sprints)**

**Sprint 0 — Starter kit + test-by-hand baseline (Feb 7–Feb 20)**

**Rest/Cooldown:** Feb 20



* **Goal:** Establish the smallest runnable baseline to start building the IG end-to-end.
* **NTHC deliverables (added to the IG):**
    * IG repo + CI skeleton builds
    * By-hand end-to-end test script (create → send → receive → outcome → close)
    * Draft workflow v0 + minimum outcomes (accept/redirect/reject + closure)
    * 5–10 minimum concepts list + v0.1 scope notes
    * **IG Coverage Map v0** (stub is fine)
* **CDG/TDG review (what they review/decide):**
    * **CDG:** confirm workflow meaning + outcome semantics; confirm minimum concepts + scope boundary
    * **TDG:** confirm technical direction for stateful workflow testing (high-level)
* **Done when (DoD):**
    * IG skeleton builds successfully in CI
    * By-hand script is clear and agreed
    * Demo Pack posted; PO updates Decision Log; Feedback Pack issues created/linked

**Sprint 1 — IG v0.1 small slice (end-to-end works) (Feb 21–Mar 6)**

**Rest/Cooldown:** Mar 6



* **Goal:** Publish a small IG slice that runs (build + examples validate) and matches Sprint 0 agreements.
* **NTHC deliverables (added to the IG):**
    * Minimal profiles + examples for the agreed baseline slice (per Coverage Map)
    * Validation passes (build + examples)
    * Start automation: **at least 1 runnable workflow/state check** (basic is fine)
    * Short “how to test” page aligned to the by-hand script
    * Coverage Map updated
* **CDG/TDG review:**
    * **CDG:** fit-for-purpose review vs agreed workflow + concepts
    * **TDG:** confirm technical design choices are consistent and implementable
* **Done when (DoD):**
    * IG builds in CI and all new examples validate
    * 1 runnable workflow/state check runs in CI
    * Coverage Map updated; PO updates Decision Log; Feedback Pack issues created/linked

**Sprint 2 — Expand coverage (same workflow, more completeness) (Mar 7–Mar 20)**

**Rest/Cooldown:** Mar 20



* **Goal:** Grow coverage beyond the initial slice while keeping the IG runnable and test-evidenced.
* **NTHC deliverables (added to the IG):**
    * Implement Sprint 1 Feedback Pack items (linked issues/PRs)
    * Add profiles/examples to cover more minimum concepts (per Coverage Map)
    * Clarify outcome/state expectations in IG text + reflect in examples
    * Expand automated checks (more steps/assertions; still ok if simple)
    * Coverage Map updated
* **CDG/TDG review:**
    * **CDG:** confirm outcome behavior and state transitions match intent
    * **TDG:** confirm state/testing direction remains coherent
    * Confirm Feedback Pack closures (or explicitly defer)
* **Done when (DoD):**
    * IG builds in CI; new/changed examples validate
    * Automated checks run in CI and cover more workflow/state expectations
    * Coverage Map updated; PO updates Decision Log; Feedback Pack status recorded

**Sprint 3 — Tighten consistency + multi-participant realism (Mar 21–Apr 3)**

**Rest/Cooldown:** Apr 3



* **Goal:** Improve implementer realism: consistent conformance + stronger multi-participant stateful test evidence.
* **NTHC deliverables (added to the IG):**
    * Implement Sprint 2 Feedback Pack items
    * Conformance tightening (MUST/SHOULD/MAY) aligned across text + profiles + examples
    * Tests improved toward **multi-participant** behavior (and multi-server where feasible)
    * Consistency pass completed (narrative ↔ profiles ↔ examples ↔ tests)
    * Coverage Map updated
* **CDG/TDG review:**
    * **CDG:** confirm conformance intent is clear and safe for implementers
    * **TDG:** confirm multi-participant/stateful testing approach is sound
* **Done when (DoD):**
    * IG builds in CI; examples validate
    * Tests demonstrate state transitions in a multi-participant workflow (minimum viable)
    * Coverage Map updated; PO updates Decision Log; Feedback Pack updated

**Sprint 4 — Implementer test pack + “how to run” clarity (Apr 4–Apr 17)**

**Rest/Cooldown:** Apr 17



* **Goal:** Make the IG easy for others to try: clear instructions + reproducible validation/tests.
* **NTHC deliverables (added to the IG):**
    * Implement Sprint 3 Feedback Pack items
    * Implementer “how to run” guide (by-hand + automated)
    * Test data pack + steps (minimal, repeatable)
    * Known limitations/known issues section (explicit)
    * Coverage Map updated
* **CDG/TDG review:**
    * **CDG:** confirm test steps reflect intended workflow meaning
    * **TDG:** confirm approach is realistic for connectathon/pilot execution
    * Agree what “ready for external testing” means
* **Done when (DoD):**
    * A new person can run build + validation + tests using the guide
    * Issues tracked/triaged; Coverage Map updated; Decision Log + Feedback Pack updated

**Sprint 5 — Hardening + release candidate shape (Apr 18–May 1)**

**Rest/Cooldown:** May 1



* **Goal:** Stabilize and reduce rework risk before v0.1 release.
* **NTHC deliverables (added to the IG):**
    * Implement Sprint 4 Feedback Pack items
    * Fix validation/test failures; remove ambiguity flagged by CDG/TDG
    * Tighten MUST/SHOULD/MAY **only where evidenced** by examples/tests
    * Improve terminology/bindings as much as possible (flag remaining gaps clearly)
    * Release notes draft + explicit scope statement (in/out) + explicit deferred list
    * Coverage Map updated
* **CDG/TDG review:**
    * **CDG:** confirm major clinical decisions acceptable for v0.1
    * **TDG:** confirm major technical decisions acceptable for v0.1
    * **PO:** approves RC scope (in/out) and resolves trade-offs
* **Done when (DoD):**
    * Builds/tests are green in CI
    * RC scope agreed and logged (including deferred list)
    * Coverage Map updated; Decision Log + Feedback Pack updated

**Sprint 6 — v0.1 release + connectathon readiness (May 2–May 15)**

**Rest/Cooldown:** May 15



* **Goal:** Ship v0.1 with clear instructions and test evidence.
* **NTHC deliverables (added to the IG):**
    * Implement Sprint 5 Feedback Pack items (must-fix only)
    * Release tag + published IG
    * Quick-start “how to implement + test”
    * Test evidence summary (what ran, pass/fail)
    * Coverage Map reflects v0.1 final coverage
* **CDG/TDG review:**
    * Final sign-off for v0.1 (clinical + technical)
    * Agree post-release change control (how updates happen)
* **Done when (DoD):**
    * IG is published and reproducible from the release tag (build + tests)
    * Quick-start exists
    * Decision Log + Change Log complete
    * Coverage Map matches the released content

 
