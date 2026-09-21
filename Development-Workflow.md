# Development Workflow: Global and Local Process

This page documents the two PlantUML activity diagrams under `diagrams/` that describe how work moves from a persona/user story through to a merged change, and what a contributor does locally along the way. Unlike the [domain model](issue-tracking) and [conceptual traceability model](Conceptual-Traceability-Model) pages, these are **process (activity) diagrams**, not class diagrams — they show the sequence of steps and gates, not the data structures.

## Global workflow (governance-driven)

Source: [`diagrams/global_process.puml`](diagrams/global_process.puml)

![Global workflow: Persona to Story to Issue to Branch to Dev to Review to Squash-merge](diagrams/global_process.png)

End-to-end path from a persona/user story to a squash-merged change:

1. **Product/Domain** — pick a persona from the IG's domain and write a user story (`As a <persona>, I want <goal>, so that <outcome>`).
2. **Repository (GitHub)** — open a GitHub Issue/Discussion for the story, notify contributors, and iterate until it meets the **Definition of Ready** (examples, test plan, documentation notes called out).
3. **Development** *(Issue → Branch → PR cycle, highlighted in purple)* — branch from the issue, implement, and push regular commits.
4. **CI/Integration** *(same cycle)* — rebase against `main`, run CI (build, lint, SUSHI, IG Publisher, tests), fix and repeat until green and mergeable.
5. **Reviewers/Maintainers** *(same cycle)* — open the PR, review/discuss, either rework per feedback or abandon with rationale, until approved.
6. **Repository (GitHub)** — squash-merge with a commit message referencing the issue.

The 🔔 markers on the diagram indicate points where a notification fires (labels/status changes, CI pass/fail, approval) — useful if you're configuring GitHub Actions or a chat integration (see [Best ways to integrate Zulip and GitHub](Best-ways-to-integrate-Zulip-and-GitHub)).

## Local workflow (edit → validate → QA → push)

Source: [`diagrams/local_process.puml`](diagrams/local_process.puml)

![Local workflow: Edit, Validate, QA, Commit and Push](diagrams/local_process.png)

The "Development" step above expands, at the individual contributor level, into:

1. **Edit** FSH/IG files, with immediate feedback from the editor (syntax highlighting, linting, quick-fixes).
2. **Run local validation builds** (`sushi .`, IG Publisher) and loop until the build and validation are clean.
3. **Spot-check** the served local site and review the QA report (`output/qa.html`) until it's clean (no errors; acceptable warnings).
4. **Version Control** — write a clear commit message and push; the push is what triggers the CI/Integration stage of the global workflow above.

## How the two fit together

`global_process.puml` is the governance view (who reviews, what gates apply); `local_process.puml` is what happens inside the "Development" partition of that same diagram, on a contributor's own machine, before anything is pushed.
