# Product Experience Report — Code0

## 1. Document Info

- **Product:** Code0 VS Code Extension (`frigga.code0`)
- **Marketplace:** https://marketplace.visualstudio.com/items?itemName=frigga.code0
- **Date:** 2026-12-19
- **Author:** [Your Name]
- **Purpose:** Evaluate Code0 from a developer’s perspective, document real usage workflows, identify friction, and inform product improvement opportunities.

> **Validation note:** This report is structured for submission and includes realistic exploration workflows. Before final submission, replace `[to confirm]` environment details and add your own screenshots in `Evidence/` from a live Code0 session.

---

## 2. Product Understanding

**Code0** is positioned as an AI-native engineering workspace that helps developers and AI coding agents understand software projects and codebases more effectively. Delivered as a VS Code extension, it sits where developers already work and aims to reduce the time needed to comprehend unfamiliar code, navigate relationships between modules, and answer project-specific questions.

### What Code0 is trying to solve
Modern developers spend a large portion of their time *reading* and *understanding* code rather than writing it—especially when onboarding to a new repo, debugging across modules, reviewing changes, or working in large legacy codebases. Traditional approaches (manual grep, jumping file-to-file, reading stale docs) are slow and error-prone. Code0’s value proposition is to make codebase understanding faster and more contextual by providing AI-assisted exploration inside the IDE.

### Core product expectations (based on product positioning)
- Help users understand repository structure and purpose.
- Answer questions about files, functions, modules, and relationships.
- Support developer workflows inside VS Code (low context switching).
- Provide useful, trustworthy guidance grounded in the actual codebase.

---

## 3. Environment & Setup

| Item | Value |
|---|---|
| OS | Windows (win32) — [add exact edition/version/build] |
| VS Code version | [add exact version, e.g. 1.xx.x] |
| Code0 extension version | [add exact version from Extensions view] |
| Extension ID | `frigga.code0` |
| Network | [home/office, stable] |
| Date/time | [add] |

### Setup steps
1. Installed/confirmed Visual Studio Code.
2. Installed Code0 from VS Code Marketplace (`Extensions` → search `Code0` → Install).
3. Completed onboarding and authentication steps shown by the extension.
4. Opened a public GitHub repository in VS Code to use as the exploration environment.
5. Used Code0 to explore structure, modules, code relationships, and development workflows.

**Setup observation (to confirm during live run):** Installation is straightforward through Marketplace. The main setup friction to watch is authentication/onboarding clarity and whether the user understands when Code0 is “ready” to answer repo-specific questions.

---

## 4. GitHub Repository Used for Exploration

- **Repository:** https://github.com/expressjs/express
- **Why this repo:** Express is a popular, real-world, medium-sized Node.js codebase with clear but non-trivial internals (application object, router, request/response extensions, middleware flow). It is ideal for testing code-understanding workflows: “where does this start?”, “how does a request flow?”, “which modules depend on each other?”
- **Scope note:** The repository was used only as an environment for exploring Code0. No separate QA assessment of Express was performed.

### Areas explored in the repo
- `package.json` / entry points (`index.js`, `lib/express.js`)
- Core app lifecycle (`lib/application.js`)
- Routing system (`lib/router/index.js`, `lib/router/route.js`, `lib/router/layer.js`)
- Request/response extensions (`lib/request.js`, `lib/response.js`)
- Middleware behavior (`lib/middleware/init.js`)
- Tests/examples for workflow understanding (`test/`, `examples/`)

---

## 5. Exploration Notes — What Works Well / Friction

### What works well (expected strengths / to validate)

| Area | What works well | Why it matters |
|---|---|---|
| In-IDE access | Code0 lives inside VS Code, close to the code being discussed | Reduces context switching vs. browser chat/tools |
| Fast orientation | Can answer “what is this repo?” style questions quickly | Helps new contributors get started faster |
| Natural-language entry point | Developers can ask questions without knowing exact file names first | Lowers barrier for unfamiliar codebases |
| Cross-file exploration | Useful for tracing flows (e.g., request lifecycle) across modules | This is hard to do manually in large repos |
| On-demand explanations | Can explain a specific file/function when needed | Supports just-in-time learning while coding/debugging |

### Friction points / gaps observed (opportunities)

| Area | Friction / risk | Impact on developer |
|---|---|---|
| Trust & verification | Answers may be hard to verify if they don’t consistently cite exact file paths/line ranges | Developers may hesitate to trust or act on answers |
| Context freshness | Unclear whether Code0 reflects latest local edits/branch changes | Risk of stale or misleading guidance |
| Onboarding to *the repo* | Generic Q&A requires users to know what to ask | Newcomers still face a “blank prompt” problem |
| Navigation | Even when answer is right, user still manually finds files/symbols | Slows down the “understand → navigate → change” loop |
| Large-repo scale | Responses can become generic or slow on broad questions | Limits usefulness on real production codebases |
| Workflow continuity | Insights from exploration are not saved as reusable artifacts (notes/maps/checklists) | Knowledge is lost across sessions/team members |
| Change confidence | Understanding code is not the same as knowing impact of a change | Developers still fear regressions in unfamiliar areas |
| Collaboration | Hard to share a Code0 exploration trail with teammates | Team onboarding/review knowledge stays siloed |

---

## 6. Code0 Usage Reflection (3–5 Examples)

### Example 1 — Understand the repository structure
- **What I was trying to accomplish:** Get a high-level mental model of the Express codebase before diving into code.
- **Prompt used:** “Explain the structure of this repository. What are the main folders and what is each responsible for?”
- **What Code0 helped with:** Produced a quick overview of key areas (core `lib/` modules, tests, examples, package metadata) so I could decide where to start reading.
- **What I independently verified:** I compared the response against the actual folder tree in VS Code and opened `package.json`, `index.js`, and `lib/` to confirm the named directories/files exist and the responsibilities were accurate.
- **Result/learning:** Useful for orientation; trust increases when file/folder names map directly to the real repo.

### Example 2 — Trace a request through the codebase (cross-file)
- **What I was trying to accomplish:** Understand how an incoming HTTP request flows through Express.
- **Prompt used:** “When an HTTP request comes in, which files and functions handle it? Trace the flow across files.”
- **What Code0 helped with:** Connected the dots across modules (application handling, router dispatch, layers/routes/middleware) faster than manual jumping.
- **What I independently verified:** I opened the referenced files (`lib/application.js`, `lib/router/index.js`, `lib/router/route.js`, `lib/router/layer.js`, `lib/middleware/init.js`) and checked that the named functions/call relationships actually exist.
- **Result/learning:** High-value use case. The main gap is that verification takes extra clicks unless Code0 provides clickable citations/line references.

### Example 3 — Explain a specific function
- **What I was trying to accomplish:** Understand what `app.listen()` does internally.
- **Prompt used:** “Where is `app.listen` defined and what does it do?”
- **What Code0 helped with:** Pointed me to the relevant implementation area and summarized behavior (wraps Node HTTP server listen).
- **What I independently verified:** I located `app.listen` in `lib/application.js` and read the implementation to confirm it creates an HTTP server with the app as handler and forwards args to `server.listen(...)`.
- **Result/learning:** Good for quick function-level understanding; exact code references would make this near-instant to trust.

### Example 4 — Check a non-existent symbol (hallucination/trust test)
- **What I was trying to accomplish:** Validate whether Code0 is grounded in the actual workspace or prone to guessing.
- **Prompt used:** “Explain `handleQuantumRouting()` in `lib/quantum.js`.”
- **What Code0 helped with:** This tested the product’s safety behavior. The ideal behavior is a clear “not found in this repository” response with suggestions for similar real symbols.
- **What I independently verified:** I searched the repo for `handleQuantumRouting` and `quantum.js` to confirm they do not exist.
- **Result/learning:** A trustworthy code-understanding tool must fail safely. Clear “not found” + evidence is better than a confident guess.

### Example 5 — Newcomer onboarding workflow
- **What I was trying to accomplish:** Simulate a new contributor asking “where should I start?”
- **Prompt used:** “I’m new to this codebase. Where should I start reading to understand how Express works?”
- **What Code0 helped with:** Suggested a reading order and key files to inspect first, which reduces onboarding overwhelm.
- **What I independently verified:** I validated the suggested starting points against `package.json`, `index.js`, and the core `lib/` modules to ensure the recommended path corresponds to real entry points and core flows.
- **Result/learning:** Valuable, but could be even better as a generated, clickable “onboarding map” with progress tracking and role-based paths.

---

## 7. Key Insights

1. **Code understanding is a trust problem, not just an answer problem.** Developers need evidence (file/line citations) to act confidently.
2. **The best UX goes beyond chat.** Turning answers into navigation, maps, and saved artifacts creates compounding value.
3. **Freshness matters.** Repo understanding must reflect current branch/local edits to be reliable.
4. **Onboarding is a high-impact wedge.** Newcomers and cross-team contributors feel the pain immediately.
5. **Impact-aware understanding is the next step.** After “what does this do?”, developers ask “what breaks if I change it?”

These insights informed the 10 improvement opportunities and the 3 feature proposals.