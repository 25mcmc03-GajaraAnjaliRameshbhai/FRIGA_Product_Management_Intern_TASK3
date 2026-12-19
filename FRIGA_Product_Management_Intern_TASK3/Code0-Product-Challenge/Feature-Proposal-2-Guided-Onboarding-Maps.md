# Feature Proposal 2: Guided Codebase Onboarding Maps

## 1. Problem Statement

When developers open an unfamiliar or large repository, they often don’t know what to ask an AI assistant. A blank chat box creates “prompt paralysis”: users need context to ask good questions, but they need good questions to gain context.

Current code-understanding workflows also produce ephemeral answers. Even when Code0 explains the repo well, the knowledge is not organized into a reusable onboarding path. This makes onboarding slow, inconsistent across teammates, and repetitive for maintainers.

## 2. Target Users

| Persona | Context | Pain |
|---|---|---|
| New hire | First days/weeks in a new codebase | Doesn’t know where to start or what matters |
| Contractor / rotating engineer | Short-term project onboarding | Needs fast, role-specific understanding |
| Open-source contributor | First contribution to unfamiliar repo | Needs entry points, conventions, and safe areas to change |
| Tech lead / maintainer | Onboarding others repeatedly | Repeats the same explanations; lacks shareable artifact |

## 3. Proposed Solution

Add a **Guided Codebase Onboarding Map** feature that generates a structured, clickable learning path for the opened workspace.

### Core capabilities
- **Auto-scan & map:** Detect entry points, key folders, core modules, and config/build/test files.
- **Role-based paths:** “Backend”, “Frontend”, “Bug fix”, “Code review”, “New contributor” (user selects).
- **Guided questions:** Suggested prompts per node (e.g., “Trace request lifecycle”, “How is config loaded?”).
- **Progress tracking:** Check off nodes as explored; “resume onboarding” across sessions.
- **Clickable navigation:** Each node opens the relevant file/symbol in VS Code.
- **Export/share:** Export map as Markdown for team onboarding docs.

### Example onboarding map (Express)

1. **Start here:** `package.json`, `index.js`, `lib/express.js`
2. **App creation & config:** `lib/application.js` (`app.init`, `app.set`, `app.listen`)
3. **Request lifecycle:** `lib/application.js` → `lib/router/index.js` → `lib/middleware/init.js`
4. **Routing internals:** `lib/router/route.js`, `lib/router/layer.js`
5. **Request/response extensions:** `lib/request.js`, `lib/response.js`
6. **Tests & examples:** `test/`, `examples/`

## 4. User Workflow

1. User opens a repository in VS Code and launches Code0.
2. Code0 detects “new workspace” (or user clicks “Generate onboarding map”).
3. User chooses a goal/persona (e.g., “Fix a bug”).
4. Code0 generates a map with nodes, recommended reading order, and suggested questions.
5. User clicks a node → file opens; Code0 shows a short explanation + next steps.
6. User asks follow-up questions from the node context.
7. Progress is saved locally; user can export/share the map.

### Workflow Diagram

```mermaid
flowchart TD
    A[Open repo in VS Code] --> B[Start Code0 Onboarding Map]
    B --> C[Select goal/persona]
    C --> D[Scan repo: entry points, modules, tests, docs]
    D --> E[Generate onboarding map + reading order]
    E --> F[User clicks a node]
    F --> G[Open file/symbol in editor]
    G --> H[Code0 explains node + suggests next question]
    H --> I{User continues?}
    I -- Yes --> F
    I -- No --> J[Save progress / Export Markdown]
```

## 5. Expected Benefits

| Benefit | Impact |
|---|---|
| Faster onboarding | Reduces time-to-first-meaningful-contribution |
| Lower cognitive load | Gives structure instead of a blank prompt |
| Consistent team onboarding | Shareable, repeatable learning path |
| Better Code0 adoption | Clear first-run value for new users |
| Deeper exploration | Guided prompts lead to better questions and coverage |

## 6. Technical Considerations & Dependencies

### Technical approach
- **Repo signals:** README, manifests (`package.json`, `pom.xml`, etc.), entry points, folder conventions, tests, examples.
- **Graph generation:** Build a lightweight module graph (imports/requires + key symbols) to identify central nodes.
- **Persona templates:** Prompt templates that tailor the map to user goals.
- **UI:** Webview panel with a map/tree view, progress state, and “Open in editor” actions.
- **Persistence:** Store map/progress in `.code0/onboarding-map.json` (workspace) or extension global storage.

### Dependencies
- VS Code APIs (workspace files, tree/webview, commands).
- Code0 LLM/context layer for summaries and suggested questions.
- Optional git integration for “recently changed areas”.

### Risks & mitigations
| Risk | Mitigation |
|---|---|
| Map is too generic/inaccurate | Ground nodes in real files/symbols; allow user edits and regeneration |
| Large repos produce noisy maps | Limit to top-N core nodes; progressive “expand” |
| Stale map after code changes | Show “generated at” timestamp; re-scan on demand |
| Privacy concerns for shared exports | Export only local file references/content user approves |

## 7. Success Metrics

- Time from install/open repo to first meaningful action (file opened / question asked).
- % of users who complete 3+ onboarding nodes.
- Onboarding map reuse/export count.
- Reduction in repeated “where do I start?” prompts.
- User satisfaction (CSAT) for onboarding.

## 8. MVP Scope

**MVP:** generate a basic map (entry points, core modules, tests), clickable nodes, 3 persona templates, local progress save.  
**V2:** team-shared maps, auto-refresh, architecture diagram view, PR-based “what changed since you last onboarded”.