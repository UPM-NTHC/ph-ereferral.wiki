Short answer: **GitHub Issues support a maximum child hierarchy depth of 8 levels.**

Here are the precise, documented limits and what they mean in practice.

***

## Worked example: PH eReferral issue hierarchy

The two object diagrams below apply the sub-issue model to a concrete slice of the PH eReferral backlog: a parent user-story issue (`I101`) with child task issues covering test data, tests, and conformance artefacts.

* [`diagrams/child-issues-simple.puml`](diagrams/child-issues-simple.puml) — repository-scoped only: issues, labels, and the parent/child links between them.

  ![PH eReferral issue hierarchy — repository scope only](diagrams/child-issues-simple.png)

* [`diagrams/child-issues.puml`](diagrams/child-issues.puml) — the same hierarchy extended with the Project-scope objects (`Project`, `ProjectItem`, `Status` field values), showing how each issue is also tracked as a project item with its own board status.

  ![PH eReferral issue hierarchy with Project tracking](diagrams/child-issues.png)

Both diagrams use bold green arrows for the parent/child relationship, matching the convention in the [core domain model](issue-tracking) diagram.

***

## Maximum depth: **8 levels**

GitHub explicitly documents that:

*   An issue can have sub‑issues
*   Sub‑issues can themselves have sub‑issues
*   **The maximum nesting depth is eight (8) levels**

This is stated directly in the official GitHub Docs for sub‑issues:

> “You can add up to 100 sub‑issues per parent issue and create up to **eight levels of nested sub‑issues**.” [\[docs.github.com\]](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/adding-sub-issues)

This same depth limit is reiterated in GitHub’s public preview and GA announcements for sub‑issues. [\[github.com\]](https://github.com/orgs/community/discussions/139932)

***

## Breadth limit: **100 children per parent**

In addition to depth, GitHub also enforces a **fan‑out limit**:

*   Each issue can have **up to 100 direct sub‑issues**

This is independent of depth and applies at every level. [\[docs.github.com\]](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/adding-sub-issues)

***

## Visualisation vs. data model

It’s useful to distinguish between **what the data model allows** and **what the UI shows**:

### Issue pages

*   You can **navigate through all levels** of sub‑issues by expanding them recursively on the issue page. [\[docs.github.com\]](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/browsing-sub-issues)

### GitHub Projects (Hierarchy view)

*   The **Hierarchy View** in Projects can **expand and collapse sub‑issues up to eight levels deep**, matching the underlying limit. [\[github.blog\]](https://github.blog/changelog/2026-01-15-hierarchy-view-now-available-in-github-projects/)

There is no deeper hierarchy available “behind the scenes”; the UI limit reflects the actual model constraint.

***

## Structural constraints (important semantics)

GitHub enforces a **strict tree**, not a graph:

*   ✅ An issue can have **exactly one parent**
*   ✅ An issue can have many children (≤100)
*   ❌ An issue **cannot have multiple parents**
*   ❌ Cycles are impossible

This is confirmed in the sub‑issues design and API documentation. [\[github.com\]](https://github.com/orgs/community/discussions/139932)

***

## Summary table

| Constraint                | Limit             |
| ------------------------- | ----------------- |
| Max hierarchy depth       | **8 levels**      |
| Max sub‑issues per parent | **100**           |
| Parents per issue         | **1**             |
| Structure type            | **Tree (no DAG)** |

***

## Practical interpretation (engineering perspective)

Eight levels is intentionally **deep enough to model**:

*   Epic  
    → Feature  
    → Capability  
    → Story  
    → Task  
    → Sub‑task  
    → Implementation step  
    → Verification step

…but shallow enough to discourage:

*   Over‑decomposition
*   Jira‑style infinite nesting
*   Hard‑to‑reason hierarchies

This aligns with GitHub’s design goal of **lightweight planning + strong traceability**, rather than heavyweight workflow engines.

***

If you’d like, I can:

*   Overlay this hierarchy onto the **PlantUML diagram** we already drew
*   Compare this limit with **Jira / Azure DevOps**
*   Show how **Projects fields (Status, Iteration)** interact with deep hierarchies

Just say which direction you want to go.
