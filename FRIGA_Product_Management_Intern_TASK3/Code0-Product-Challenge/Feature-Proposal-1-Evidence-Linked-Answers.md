# Feature Proposal 1: Evidence-Linked Answers with Code Citations

## 1. Problem Statement

When developers use Code0 to understand an unfamiliar codebase, they often receive explanations that are plausible but difficult to verify. If an answer mentions “the router handles this” without pointing to the exact file, symbol, and line range, the developer must manually search the repo to confirm it. This creates two problems:

- **Trust gap:** Developers hesitate to rely on AI answers for real decisions (bug fixes, refactors, reviews).
- **Wasted time:** Verification requires extra navigation and context switching, reducing the value of AI-assisted understanding.

In large/unfamiliar repositories, an incorrect or vague answer can misdirect debugging and lead to faulty changes.

## 2. Target Users

| Persona | Context | Pain |
|---|---|---|
| New hire / onboarding developer | First weeks in a large codebase | Needs to trust explanations while learning quickly |
| Maintainer / senior dev | Answers deep-dive questions, reviews changes | Needs verifiable claims, not generic summaries |
| Bug-fixing developer | Tracing behavior across modules | Needs to jump from explanation to exact code |
| Code reviewer | Evaluating unfamiliar areas of a PR | Needs evidence to confirm AI-assisted understanding |

## 3. Proposed Solution

Add an **Evidence-Linked Answers** mode to Code0 responses. Every factual code claim is backed by clickable citations to the workspace source.

### Core capabilities
- **Inline citations:** File path + symbol name + line range (e.g., `lib/router/index.js:136-180`, `router.handle`).
- **Evidence panel:** A side panel/list showing all sources used in the response.
- **Jump-to-code actions:** “Open”, “Reveal in Explorer”, “Copy reference”.
- **Confidence/grounding labels:** `Verified in workspace` / `Inferred` / `Not found in workspace`.
- **Safe failure behavior:** If a symbol/file is not found, Code0 explicitly says so and suggests closest matches.
- **Answer structure:** “Summary” + “Evidence” + “What to inspect next”.

### Example response format

> **Answer:** `app.listen()` creates an HTTP server and delegates to Node’s server listen.
>
> **Evidence:**
> - `lib/application.js:616-635` — `app.listen` creates `http.createServer(this)` and returns `server.listen(...)`.
> - `lib/express.js:28-42` — `createApplication()` returns the app function used by the server.
>
> **Not found:** No `listen` override in `lib/router/index.js`.

## 4. User Workflow

1. Developer opens a repo in VS Code (e.g., `expressjs/express`) and asks Code0 a question.
2. Code0 retrieves relevant code context from the workspace index/search.
3. Code0 generates an answer with inline citation markers.
4. User clicks a citation → VS Code opens the exact file/line.
5. User can expand “Evidence” to see all referenced files/symbols.
6. If Code0 cannot find evidence, it returns a “Not found in workspace” response with search suggestions.
7. User optionally saves the verified answer to a session note.

### Workflow Diagram

```mermaid
flowchart TD
    A[Developer asks question in Code0] --> B[Code0 resolves workspace context]
    B --> C[Locate relevant files/symbols]
    C --> D{Evidence found?}
    D -- Yes --> E[Generate answer + citations]
    E --> F[Show inline citations + Evidence panel]
    F --> G[User clicks citation]
    G --> H[VS Code opens file/line range]
    D -- No --> I[Return 'Not found in workspace']
    I --> J[Suggest closest symbols/files]
    H --> K[User verifies and continues]
    J --> K
```

## 5. Expected Benefits

| Benefit | Impact |
|---|---|
| Higher trust in Code0 answers | Developers can verify claims in one click |
| Faster code understanding | Less manual searching for referenced code |
| Reduced hallucination risk | “Not found” behavior prevents confident guesses |
| Better onboarding | Newcomers learn with real code references |
| Better review/debug decisions | Evidence supports safer actions |

## 6. Technical Considerations & Dependencies

### Technical approach
- **Workspace indexing/search:** Use VS Code workspace search, symbol providers, and/or a lightweight local index for file/symbol lookup.
- **Citation object model:** `{ filePath, startLine, endLine, symbolName, snippetHash, confidence }`.
- **Prompt/response contract:** Require the model to emit claims with evidence references; post-validate references exist.
- **UI:** Render citations as clickable links in the chat response and a collapsible Evidence panel (VS Code webview/sidebar).
- **Navigation:** Use VS Code APIs (`vscode.workspace.openTextDocument`, `showTextDocument`, `SymbolInformation`, `executeDefinitionProvider`).

### Dependencies
- VS Code Extension API (webview, commands, editor navigation).
- Access to workspace files and symbol providers.
- Code0 backend/model layer for answer generation (if used).
- Local storage for cached index/session metadata.

### Risks & mitigations
| Risk | Mitigation |
|---|---|
| Citations point to wrong lines after edits | Re-validate line ranges at click time; show “source changed” warning |
| Slower responses due to retrieval/validation | Incremental indexing, cached symbol map, progressive rendering |
| Large repos degrade performance | Scope to workspace, limit context, rank relevant files |
| Model fabricates citations | Post-validate every citation against workspace before rendering as “verified” |

## 7. Success Metrics

- % of answers containing at least 1 verified citation.
- Citation click-through rate.
- % of citations that resolve successfully.
- Reduction in follow-up “where is this?” questions.
- User-rated trust/usefulness score (thumbs up/down).

## 8. MVP Scope

**MVP (must have):** file+line citations, click-to-open, evidence list, not-found safe response.  
**V2:** symbol-level anchors, freshness checks, shareable evidence links, confidence scoring.
