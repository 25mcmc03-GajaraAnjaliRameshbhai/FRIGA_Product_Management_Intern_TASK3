# PRD: Evidence-Linked Answers with Code Citations (Code0)

## 0. Document Control

| Field | Value |
|---|---|
| Product | Code0 VS Code Extension (`frigga.code0`) |
| Feature | Evidence-Linked Answers with Code Citations |
| Document status | Draft (v1) |
| Author | [Your Name] |
| Date | 2026-12-19 |
| Target release | MVP in 2 phases (see milestones) |
| Related docs | `Product-Experience-Report.md`, `Product-Improvement-Opportunities.md`, `Feature-Proposal-1-Evidence-Linked-Answers.md` |

---

## 1. Problem Statement and Objectives

### 1.1 Problem Statement

Developers use Code0 to understand unfamiliar or large codebases, but AI-generated explanations can be difficult to trust when they are not grounded in verifiable source evidence. When Code0 describes how code works without precise references (file path, symbol, line range), users must manually locate and confirm the claims. This slows understanding, increases context switching, and creates risk: a plausible but incorrect explanation can misdirect debugging, onboarding, or refactoring.

The core problem is a **trust-and-verification gap** between Code0's answers and the actual workspace code.

### 1.2 Objectives

| Objective | Description |
|---|---|
| O1. Make answers verifiable | Every code-related factual claim should be traceable to workspace evidence. |
| O2. Reduce verification time | Let users jump from an answer to the exact source location in one click. |
| O3. Reduce hallucination risk | Clearly distinguish verified evidence from inference and explicitly report “not found”. |
| O4. Improve developer confidence | Increase user trust so Code0 can be used for real onboarding/debugging/review decisions. |
| O5. Fit developer workflow | Keep the experience native to VS Code with minimal friction. |

### 1.3 Non-Goals (MVP)

- Full semantic correctness proof for every natural-language claim.
- Automatic code fixes/refactors based on answers.
- Multi-repo/org-wide knowledge graph (single workspace focus for MVP).
- Perfect support for every language/framework on day one (start with common languages supported by VS Code symbol providers).

---

## 2. Target Personas and User Stories

### 2.1 Personas

| Persona | Profile | Goals | Pain points |
|---|---|---|---|
| P1. New Hire (Onboarding Dev) | Joins a team and inherits an unfamiliar codebase | Understand structure and key flows quickly | Doesn’t know where to start; can’t tell if AI answers are accurate |
| P2. Feature Developer | Builds/fixes features in areas they don’t fully own | Make safe changes with enough context | Spends time tracing code manually across files |
| P3. Maintainer / Tech Lead | Owns code quality and supports others | Give/review accurate explanations | Needs evidence; worried about misleading guidance |
| P4. Code Reviewer / Debugger | Investigates PRs or bugs across modules | Confirm behavior and locate root cause fast | Context switching and unverifiable summaries slow them down |

### 2.2 User Stories

| ID | Persona | User story | Priority |
|---|---|---|---|
| US-01 | P1 | As a new developer, I want Code0 answers to include file and line references so I can trust and learn from them. | Must |
| US-02 | P2 | As a developer, I want to click a citation and open the exact code location in VS Code so I can verify quickly. | Must |
| US-03 | P2 | As a developer, I want to see all evidence used in an answer in one place so I can audit the response. | Must |
| US-04 | P4 | As a debugger, I want Code0 to tell me when it cannot find evidence in the workspace so I am not misled. | Must |
| US-05 | P3 | As a maintainer, I want citations to show symbol names and line ranges so I can confirm the right code was referenced. | Must |
| US-06 | P1 | As a new developer, I want suggested next files to inspect when evidence is partial so I know how to continue. | Should |
| US-07 | P2 | As a developer, I want to copy a citation/reference so I can share it in PR comments or notes. | Should |
| US-08 | P4 | As a reviewer, I want Code0 to warn me when cited code changed since the answer was generated so I don’t trust stale references. | Should |
| US-09 | P3 | As a team lead, I want an option to require evidence-linked mode for repo questions so answers are grounded by default. | Could |
| US-10 | P2 | As a developer, I want to see confidence/grounding labels for claims so I can distinguish facts from inference. | Must |

---

## 3. Functional Requirements

### 3.1 Functional Requirements (FR)

| ID | Requirement | Priority | Acceptance notes |
|---|---|---|---|
| FR-01 | Code0 shall provide an “Evidence-linked” answer mode for workspace/codebase questions. | Must | Toggle available in Code0 UI; can be default ON. |
| FR-02 | For each code-grounded claim, Code0 shall attach at least one citation when evidence exists. | Must | Citation includes file path and line range. |
| FR-03 | A citation shall include: `filePath`, `startLine`, `endLine`, and optional `symbolName`. | Must | Displayed in UI and used for navigation. |
| FR-04 | Clicking a citation shall open the referenced file in VS Code and reveal the cited line range. | Must | Uses editor navigation; selection/highlight applied. |
| FR-05 | Code0 shall show an Evidence panel listing all citations used in the current answer. | Must | Panel supports click-to-open and copy reference. |
| FR-06 | Code0 shall label answer segments as `Verified`, `Inferred`, or `Not found`. | Must | Label rules documented and visible. |
| FR-07 | If requested symbol/file evidence is not found, Code0 shall return a “Not found in workspace” message. | Must | No fabricated implementation details. |
| FR-08 | When no exact evidence is found, Code0 shall suggest closest matching files/symbols (when available). | Should | Suggestions are clickable. |
| FR-09 | Code0 shall validate citation targets exist before marking them as verified. | Must | Invalid targets are downgraded/removed with warning. |
| FR-10 | Code0 shall support “Copy reference” for a citation (path + line range). | Should | Copies format like `lib/app.js:10-25`. |
| FR-11 | Code0 shall handle stale citations by re-checking on click and showing a “source changed” warning if needed. | Should | Warning includes re-locate option. |
| FR-12 | Code0 shall allow users to expand/collapse evidence details to reduce noise. | Should | Default collapsed or compact view. |
| FR-13 | Code0 shall provide a “View source snippet” preview for a citation. | Could | Read-only snippet, limited lines. |
| FR-14 | Code0 shall log local telemetry events (if enabled) for citation render/click/failure. | Should | Privacy-respecting; no source code exfiltrated by default. |
| FR-15 | Code0 shall gracefully handle unsupported/no-workspace states. | Must | Clear message prompts user to open a workspace. |

### 3.2 Non-Functional Requirements (NFR)

| ID | Category | Requirement | Target/Measure |
|---|---|---|---|
| NFR-01 | Performance | Citation resolution for typical queries should not add excessive latency. | <= 2s added overhead for median query in medium repo (local benchmark) |
| NFR-02 | Performance | UI remains responsive during answer generation. | No VS Code UI freeze > 200ms on main thread |
| NFR-03 | Reliability | Citations marked “Verified” must resolve to existing files/lines at validation time. | >= 99% verified-citation resolution rate |
| NFR-04 | Accuracy/Grounding | No fabricated file/symbol citation is shown as verified. | 0 verified fabricated citations in test suite |
| NFR-05 | Usability | Users can navigate from answer to source in one click. | 1 click from citation to open location |
| NFR-06 | Accessibility | Evidence UI is keyboard navigable and screen-reader labeled. | Pass basic VS Code accessibility checks |
| NFR-07 | Security/Privacy | Source code is handled according to Code0 privacy policy; no secrets exposed in UI. | No secret/token leakage in logs/UI |
| NFR-08 | Scalability | Feature works on medium-to-large repos with bounded context. | Tested on repo with 1k+ files; graceful degradation |
| NFR-09 | Maintainability | Citation schema and validation logic are modular and testable. | Unit tests for parser/validator/resolver |
| NFR-10 | Observability | Errors (index miss, invalid citation, navigation failure) are diagnosable. | Error codes + debug logs (local) |

---

## 4. User Journey and Workflow Diagrams

### 4.1 User Journey (New Developer)

| Stage | User goal | User action | Code0 behavior | Outcome | Emotion |
|---|---|---|---|---|---|
| Discover | Understand repo | Asks “How does request handling work?” | Returns structured answer with citations | User sees where to look | Curious |
| Verify | Trust answer | Clicks citation | Opens `lib/router/index.js` at cited lines | User confirms claim | Confident |
| Explore | Go deeper | Opens related cited files | Evidence panel shows all sources | User builds mental model | Oriented |
| Edge case | Ask about missing symbol | Asks about nonexistent file/function | Says “Not found in workspace” + suggestions | User avoids false path | Reassured |
| Act | Make change | Uses verified understanding | User navigates to right code quickly | Faster, safer change | Productive |

### 4.2 Workflow Diagram (Answer with Evidence)

```mermaid
flowchart TD
    A[User asks code question in Code0] --> B[Collect workspace context]
    B --> C[Retrieve candidate files/symbols/snippets]
    C --> D[Generate answer draft with claim-evidence mapping]
    D --> E[Validate citations against workspace]
    E --> F{All citations valid?}
    F -- Yes --> G[Render answer + Verified citations + Evidence panel]
    F -- No --> H[Drop/fix invalid citations\nMark unresolved claims as Inferred/Not found]
    H --> G
    G --> I[User clicks citation]
    I --> J[Open file + reveal line range in VS Code]
    J --> K[User verifies source]
```

### 4.3 Error/Edge Workflow (Not Found / Stale)

```mermaid
flowchart TD
    A[User asks about symbol/file] --> B[Search workspace index/symbols]
    B --> C{Match found?}
    C -- No --> D[Show 'Not found in workspace']
    D --> E[Suggest closest matches]
    C -- Yes --> F[Return verified citation]
    F --> G[User clicks citation later]
    G --> H{Line range still valid?}
    H -- Yes --> I[Open and highlight lines]
    H -- No --> J[Show 'Source changed' warning]
    J --> K[Offer re-locate symbol / refresh index]
```

---

## 5. Wireframes / UI Mockups

### 5.1 Main Answer View (Chat + Inline Citations)

```text
+----------------------------------------------------------------------------------+
| CODE0: Ask about this codebase                                            [@]   |
+----------------------------------------------------------------------------------+
| You: How does app.listen() work in this project?                                 |
|                                                                                  |
| Code0 (Evidence-linked: ON)                                                      |
| ------------------------------------------------------------------------------   |
| Summary                                                                          |
| `app.listen()` creates an HTTP server using the Express app and delegates        |
| to Node's `server.listen(...)`. [1]                                              |
|                                                                                  |
| Details                                                                          |
| - The app is created by `createApplication()` which returns an app function. [2] |
| - `app.listen` wraps `http.createServer(this)` and forwards args. [1]            |
|                                                                                  |
| Evidence (2)                                                         [Expand]    |
| [1] lib/application.js:616-635  app.listen            [Open] [Copy] [Preview]    |
| [2] lib/express.js:28-42       createApplication     [Open] [Copy] [Preview]    |
|                                                                                  |
| Confidence: Verified in workspace                                                |
|                                                                                  |
| [ Ask a follow-up...                                                      ] [>]  |
+----------------------------------------------------------------------------------+
```

### 5.2 Evidence Panel (Expanded)

```text
+-------------------------------- Evidence ----------------------------------------+
| Evidence for: "How does app.listen() work..."                     [Re-validate]  |
+----------------------------------------------------------------------------------+
| VERIFIED  lib/application.js:616-635  app.listen                                 |
|           "return server.listen.apply(server, arguments);"                       |
|           Actions: [Open] [Reveal in Explorer] [Copy ref]                        |
|----------------------------------------------------------------------------------|
| VERIFIED  lib/express.js:28-42  createApplication                               |
|           "return app;"                                                          |
|           Actions: [Open] [Reveal in Explorer] [Copy ref]                        |
|----------------------------------------------------------------------------------|
| NOT FOUND lib/quantum.js:handleQuantumRouting                                    |
|           Message: Symbol/file not found in workspace. [Search similar]          |
+----------------------------------------------------------------------------------+
```

### 5.3 Not-Found / Safe-Failure State

```text
+----------------------------------------------------------------------------------+
| You: Explain handleQuantumRouting() in lib/quantum.js                            |
|                                                                                  |
| Code0                                                                            |
| ------------------------------------------------------------------------------   |
| Not found in workspace                                                           |
| I couldn't find `lib/quantum.js` or `handleQuantumRouting()` in the opened       |
| workspace. I won't guess an implementation.                                      |
|                                                                                  |
| Closest matches:                                                                 |
| - lib/router/index.js  (router.handle)                               [Open]      |
| - lib/application.js   (app.handle)                                  [Open]      |
|                                                                                  |
| Try asking: "Where is request routing handled in this repo?"                     |
+----------------------------------------------------------------------------------+
```

### 5.4 Citation Hover / Inline Interaction

```text
`app.listen()` delegates to Node's server... [1]
                                              ^
                                              |
                                    +-------------------------------+
                                    | lib/application.js:616-635    |
                                    | Symbol: app.listen            |
                                    | Status: Verified              |
                                    | [Open] [Copy] [Preview]       |
                                    +-------------------------------+
```

---

## 6. Implementation Milestones

### Milestone Plan

| Milestone | Timeframe | Scope | Deliverables | Exit criteria |
|---|---|---|---|---|
| M0 - Discovery & Design | Week 1-2 | Finalize UX, citation schema, metrics instrumentation plan | UX spec, schema, event plan | Design approved; risks reviewed |
| M1 - Citation MVP | Week 3-5 | File+line citations, click-to-open, evidence panel, not-found state | Working VS Code extension prototype | User can verify cited answer end-to-end |
| M2 - Validation & Trust | Week 6-7 | Citation validation, verified/inferred labels, stale-source warning | Validator + status labels | 0 verified fabricated citations in tests |
| M3 - Quality & Performance | Week 8-9 | Performance tuning, large-repo handling, accessibility, telemetry | Optimized build + dashboards | Latency/resolution targets met |
| M4 - Beta & Iteration | Week 10 | Beta release, feedback, bug fixes | Beta notes, backlog updates | Beta success metrics achieved |

### Suggested Team (minimum)

- 1 Product Manager
- 1 Designer (VS Code/webview UX)
- 2 Engineers (extension + backend/retrieval)
- 1 QA/Quality engineer (part-time)

### Dependencies by Milestone

- **M1:** VS Code extension APIs, workspace file access, basic search/symbol lookup.
- **M2:** Citation validator, index freshness signals.
- **M3:** Telemetry pipeline (opt-in/compatible with policy), performance test repos.

---

## 7. Success Metrics and Acceptance Criteria

### 7.1 Success Metrics

| Category | Metric | Target (first 6 weeks post-beta) |
|---|---|---|
| Trust | Answers with >=1 verified citation | >= 80% for codebase questions |
| Trust | Verified citation resolution rate | >= 99% |
| Trust | Reports of “hallucinated/not found but claimed” answers | Downward trend; < 2% of feedback |
| Usability | Citation click-through rate | >= 35% of evidence-linked answers |
| Usability | Time to open referenced source from answer | < 3 seconds (median) |
| Efficiency | Reduction in follow-up “where is this?” prompts | 20% reduction vs baseline |
| Adoption | Weekly active users using evidence-linked mode | >= 40% of active Code0 users |
| Satisfaction | Thumbs-up rate on evidence-linked answers | +10% vs non-cited answers |

### 7.2 Acceptance Criteria

#### AC-01: Verified citation rendering
- **Given** a user asks a codebase question in an indexed workspace
- **When** Code0 returns an answer with code claims
- **Then** the answer displays at least one verified citation with file path and line range
- **And** the citation appears in the Evidence panel.

#### AC-02: Click-to-open navigation
- **Given** a verified citation is shown
- **When** the user clicks “Open” (or the citation link)
- **Then** VS Code opens the correct file
- **And** the cited line range is revealed/highlighted.

#### AC-03: Not-found safe behavior
- **Given** a user asks about a non-existent file/symbol
- **When** Code0 cannot locate evidence in the workspace
- **Then** Code0 responds with “Not found in workspace”
- **And** does not fabricate implementation details
- **And** may suggest closest matches.

#### AC-04: Citation validation
- **Given** the model proposes a citation
- **When** the citation target does not exist or is invalid
- **Then** the citation is not marked as verified
- **And** the UI shows an inferred/unresolved state or removes the citation.

#### AC-05: Stale citation warning
- **Given** a citation was valid when generated
- **When** the source file changes and the line range no longer matches
- **Then** Code0 shows a “source changed” warning on click
- **And** offers a re-locate/re-validate action.

#### AC-06: No-workspace handling
- **Given** no folder/workspace is open
- **When** the user asks a repo-specific question
- **Then** Code0 shows a clear message asking the user to open a workspace/repository.

#### AC-07: Performance
- **Given** a medium repository and a typical question
- **When** evidence-linked mode is enabled
- **Then** the answer begins rendering within acceptable time (target <= 5s to first response, <= 2s added overhead for citations)
- **And** VS Code remains responsive.

---

## 8. Risks, Open Questions, and Rollout

### 8.1 Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Incorrect citation mapping | Loss of trust | Post-validate all citations; block “verified” label unless resolved |
| Slow performance on large repos | Poor UX | Incremental indexing, top-k retrieval, async validation |
| Noisy evidence (too many citations) | Clutter | Rank evidence, show top citations, collapse details |
| Language/server limitations | Incomplete coverage | Fallback to text search + file/line anchors; mark confidence |

### 8.2 Open Questions

- Should evidence-linked mode be ON by default for all code questions?
- What citation format is most readable in chat (`path:line` vs symbol-first)?
- How should Code0 handle generated files / vendored code?
- What privacy/telemetry settings are acceptable for enterprise users?

### 8.3 Rollout Plan

1. **Internal dogfood** on Code0 team repos.
2. **Closed beta** with selected users on medium/large repos.
3. **Feature flag rollout** (10% → 50% → 100%).
4. **GA** with default-on for codebase Q&A after metrics meet targets.
