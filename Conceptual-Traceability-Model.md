# Conceptual Traceability Model: User Story → Tests → Data → Implementation → Conformance

This page documents the conceptual model used to keep a user story traceable all the way through to conformance validation. It complements the [GitHub issue/project domain model](issue-tracking) — where that diagram shows how work is *tracked* (Issues, Projects, fields), this one shows how the *content* of the IG is meant to hang together: from an initial narrative down to the constraints that get validated in CI.

Source: [`diagrams/conceptual-tracking.puml`](diagrams/conceptual-tracking.puml)

![Conceptual model: User Story to Tests to Data to Implementation to Conformance](diagrams/conceptual-tracking.png)

## How to read it

* **`UserStory`** captures intent (narrative + acceptance criteria) and motivates one or more `TestDescription`s.
* **`TestDescription` → `TestCase`** refines an intent-level description into concrete, executable test cases.
* **`TestCase` → `TestDataSet`** — each test case uses a data set, which is itself hierarchical (`TestDataSet` contains `TestDataItem`s, which are composed of `TestDataElement`s — the FHIR resources/paths/values used in the example).
* **`TestCase` → `TestImplementation`** — a test case is executed by a concrete implementation (technology + location, e.g. a script under `analysis/` or a CI step).
* **`ConformanceResource` → `Constraint` → `TestCase`** — conformance resources (profiles, ValueSets, CapabilityStatements) declare constraints, and those constraints are validated by test cases, which in turn verify the conformance resources. This closes the loop: a user story should be traceable to the conformance rules that were written to satisfy it, and to the tests that prove those rules hold.

## Why this matters

When a PH eReferral issue is raised (see the [issue tracking](issue-tracking) and [issue hierarchy](issues-children) pages), it should be possible to place it on this diagram: is it adding a user story, a test description, test data, a test implementation, or a conformance resource/constraint? Keeping that mapping explicit is what lets the Sprint Plan's "Coverage Map" (see [sprints](sprints)) stay meaningful sprint over sprint.
