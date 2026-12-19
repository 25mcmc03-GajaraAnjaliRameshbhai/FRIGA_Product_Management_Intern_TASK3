# Feature Proposal 3: Change Impact Analysis ("What Breaks If I Change This?")

## 1. Problem Statement

Understanding what code does is only half the job. When developers modify unfamiliar code, their real fear is: **“What else will this break?”** In large codebases, dependencies are often implicit (shared utilities, middleware contracts, route handlers, side effects, tests). Missing one dependent can cause regressions.

Today, developers piece this together manually using search, “find references”, test runs, and tribal knowledge. This is slow and error-prone, especially for new contributors or during urgent bug fixes.

## 2. Target Users

| Persona | Context | Pain |
|---|---|---|
| Feature developer | Modifying existing modules | Needs to know affected call sites and contracts |
| Bug-fixing developer | Making targeted fixes quickly | Needs confidence they won’t cause regressions |
| Maintainer / code owner | Reviewing risky changes | Needs blast-radius visibility |
| QA-minded developer | Planning verification | Needs to know what tests/flows to run |

## 3. Proposed Solution

Add a **Change Impact Analysis** feature in Code0 that analyzes a selected file/symbol and produces a practical impact report.

### Core capabilities
- **Impact summary:** “If you change X, these areas may be affected.”
- **Dependency view:** Callers/callees, imports/references, related routes/middleware/config (where detectable).
- **Test mapping:** Related test files/cases likely covering the symbol/module.
- **Risk rating:** Low/Medium/High based on dependency count, centrality, and test coverage hints.
- **Verification checklist:** Suggested tests/manual checks before merging.
- **Diff-aware mode (V2):** Analyze uncommitted changes or a PR diff.

### Example (Express)

Selecting `lib/router/index.js` (`router.handle`) could show:
- **Direct dependents:** `lib/application.js` (app.handle delegates to router)
- **Related modules:** `lib/router/layer.js`, `lib/router/route.js`, `lib/middleware/init.js`
- **Related tests:** router/middleware routing tests under `test/`
- **Risk:** High (central request-dispatch path)
- **Checks:** run routing tests, middleware error-handling tests, method-routing tests

## 4. User Workflow

1. Developer selects a function/file in VS Code (or right-clicks a symbol).
2. Runs command: **“Code0: Analyze Change Impact”**.
3. Code0 identifies references/imports/usages and related tests.
4. Code0 displays an Impact Report panel with:
   - affected files/symbols
   - risk level
   - suggested verification checklist
5. Developer clicks items to open code locations.
6. Developer makes change and uses the checklist before commit/PR.

### Workflow Diagram

```mermaid
flowchart TD
    A[Select symbol/file in VS Code] --> B[Run 'Code0: Analyze Change Impact']
    B --> C[Collect references/imports/call sites]
    C --> D[Map related tests and configs]
    D --> E[Score risk: Low/Med/High]
    E --> F[Show Impact Report]
    F --> G[Open affected code locations]
    F --> H[Follow verification checklist]
    G --> I[Make change safely]
    H --> I
```

## 5. Expected Benefits

| Benefit | Impact |
|---|---|
| Fewer regressions | Developers see blast radius before changing code |
| Faster debugging/refactoring | Less manual reference hunting |
| Better PR confidence | Clear checklist of what to verify |
| Safer onboarding | New contributors avoid accidental breakage |
| Stronger product value | Moves Code0 from “explain code” to “change code safely” |

## 6. Technical Considerations & Dependencies

### Technical approach
- **Static analysis signals:** VS Code reference/definition providers, import graph parsing, text/symbol search.
- **Heuristics:** Name/path matching to map source files to tests (`foo.js` ↔ `foo.test.js`, feature-based test folders).
- **Risk scoring model (MVP):**
  - High: many inbound references / core entrypoint / low test signal
  - Medium: moderate refs or partial test mapping
  - Low: isolated module with clear tests
- **UI:** Impact Report webview/panel with sections (Dependents, Dependencies, Tests, Checklist).
- **Optional AI layer:** Summarize impact in plain language, but keep evidence links to actual references.

### Dependencies
- VS Code language services / symbol providers for the workspace language.
- Workspace indexing for fast reference lookup.
- Git integration for diff-aware mode (V2).
- Test runner conventions (project-specific; heuristic initially).

### Risks & mitigations
| Risk | Mitigation |
|---|---|
| Static analysis misses dynamic usages | Mark confidence; include “possible dynamic usages” and search-based fallback |
| False positives (too many references) | Rank by relevance (direct imports/call sites first), group by module |
| Language-specific accuracy varies | Start with JS/TS/Python/Go common cases; show unsupported-language fallback |
| Performance on large repos | Cache graphs, incremental updates, scoped analysis |

## 7. Success Metrics

- % of impact analyses that return at least one dependent/test suggestion.
- User-reported “helped me avoid a miss” rate.
- Reduction in PR rework/bugfix follow-ups (directional).
- Time saved vs manual “find references” workflow (self-reported).
- Feature adoption/retention (weekly active users of impact analysis).

## 8. MVP Scope

**MVP:** symbol/file reference list, direct dependents/dependencies, basic test-file suggestions, risk score, checklist, click-to-open.  
**V2:** diff-aware analysis, runtime/framework-specific insights (routes/middleware), CI/test history integration, team-shared checklists.