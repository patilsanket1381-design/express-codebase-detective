# Prompt Experiments

A log of prompting experiments run with Claude, documented from the actual conversation.

---

## Experiment 1: "Fix the bug." vs. a structured debugging prompt

**Date:** 2026-12-12
**Subject:** The interactive Express.js request-lifecycle visualization (`docs/visualization/index.html`)
**Context:** Express 5.3.0 (commit `43fca52`), Node v22.23.5. Browser testing used real Chromium (the `@sparticuz/chromium` package, driven by `playwright-core`).

### Background

The visualization is one HTML file with Back, Play, Pause, Next step and Restart buttons, three scenario buttons, `req`/`res` buttons, and clickable station cards. The user reported "in this code buttons do not work properly" without saying which button or what happened. Claude made several button fixes and tested them in jsdom, a simulated browser (22 checks, then 15 checks, all passing). Claude then supplied the full updated code. The user still had a problem.

### 1. The vague prompt

> Fix the bug.

It named no file, symptom, browser or screen size, and gave no expected behavior.

### 2. What Claude did after receiving it

- **Chose an interpretation.** Claude said it would treat "the bug" as the visualization buttons still misbehaving. It did not ask which bug was meant.
- **Got a real browser.** The first attempt (`playwright-core install chromium`) failed with a download error. A second attempt, installing `@sparticuz/chromium` from npm, worked, and a real click on a test button was confirmed.
- **Ran a real-Chromium click-through** on a 1280x800 desktop viewport. Every button responded. It did find two behavior problems:
  - Clicking "Client" at step 1 jumped to step 9, because the click logic cycled to the next visit of that station.
  - At the last step during playback, Play stayed disabled and Pause stayed enabled for about 2 seconds, so the buttons looked stuck.
- **The mobile run crashed.** Claude attributed this to how the test closed its browser, not to the page.
- **Applied three changes:**
  - A station click now goes to the nearest visit of that station.
  - Playback stops the moment the last step is reached.
  - Restart keeps playing if it was playing.
- **Re-ran the real-browser test** on desktop and mobile. Everything passed except one check on each viewport ("dot is centred on the active station"), for 2 failures in total. The same run recorded page scroll positions of 0 to 377 px (desktop) and 0 to 1083 px (mobile) after a station click.

### 3. What went wrong or was unclear

- **No referent.** The conversation held several possible "bugs", including earlier Express findings such as the `res.send()` typed-array issue. The prompt did not say which one, so the assumption was Claude's.
- **The fixes did not reach the cause.** The two behavior bugs were real, but they were not the reason clicks did nothing. The covering panel was not found in this turn.
- **The turn ended without a report.** The last output was the test result with 2 checks failing, and no summary or root cause was given.
- **Measurements were confounded.** The scroll jumps (377 px and 1083 px) came from Playwright's own auto-scroll when clicking. The two failing "dot" checks were animation timing, because the dot's 0.8 s transition was longer than the 0.7 s wait. These were only sorted out in the next turn.
- **Simulated tests passed while the user still had a problem.** jsdom fires click events directly, so it never checks whether an element is covered by another.

### 4. The structured prompt

The user's next message:

> Continue testing the interactive HTML visualization. Identify why the buttons are not working when clicked using real Chromium and Playwright. Inspect the actual HTML, CSS and JavaScript. Find the root cause, fix the issue, and test every button again using real mouse clicks. Do not change unrelated code. Report the exact files modified and the test results.

What it added compared with the vague prompt:

| Element | In the prompt |
|---|---|
| Goal | Identify why the buttons are not working when clicked |
| Method and tools | Real Chromium and Playwright, real mouse clicks |
| Evidence to examine | The actual HTML, CSS and JavaScript |
| Deliverables | Root cause, a fix, and a re-test of every button |
| Constraint | Do not change unrelated code |
| Reporting | The exact files modified and the test results |

### 5. How Claude identified the CSS overlay issue

1. **Ruled out the two failing checks.** After waiting 1.2 s, the dot was 0.2 px from the active station on both desktop and mobile. The earlier failure was animation timing.
2. **Ruled out scroll jumps.** A script-triggered click (no Playwright auto-scroll) left `scrollY` at 0 to 0 on both viewports.
3. **Tried the page with JavaScript disabled.** The static buttons showed but did nothing, with 0 station cards and an empty caption. This is a different scenario, so it was noted and left unchanged.
4. **Noticed an odd number.** In stacked layouts (phone and 800 px) the explanation panel's top was at 473 px and 448 px, which looked too high. A screenshot and a measurement of the page regions on the 390x844 viewport showed the panel overlapping the map:
   - section: 228 to 1237, track: 536 to 1135, panel: 473 to 844.
5. **Checked the computed style and hit-testing.** The panel computed as `position: fixed; top: 472.641px`. `elementFromPoint` at each element's centre showed:
   - `client` blocked by `ASIDE.detail`, `server` by `P`, `app` by `LI`, `router` by `P.note`.
   - `prev`, `play`, `next` and `reset` received clicks. The other four stations were off-screen.
6. **Found the source.** Line 59 of the file held `@media(max-width:860px){…body{padding-bottom:46vh}.detail{position:fixed;…bottom:0;…max-height:44vh…}}`. The last printed code had `.detail{position:static}` there, and the file's `reveal()` had also changed. The file's modification time (15:57:58) was after Claude's last edit. What changed it was not determined.
7. **Reproduced it before changing anything.** On a 390x844 viewport at `scrollY=0`, real mouse clicks at each station's centre:

| Click on | Topmost element | Result |
|---|---|---|
| client (225, 568) | `ASIDE.detail` | step 1 (no step change expected) |
| server (225, 643) | `P` | step 1, expected 2 |
| app (225, 718) | `LI` | step 1, expected 3 |
| router (225, 794) | `P.note` | step 1, expected 4 |

### 6. Before vs. after

| | "Fix the bug." turn | Structured-prompt turn |
|---|---|---|
| Cause found | No. Two behavior bugs were fixed | Yes. A fixed-position panel covered the stations on screens 860 px wide or narrower |
| Test method | Real Chromium, auto-scrolling clicks | Real Chromium, real mouse clicks at screen coordinates |
| Result at end of turn | 2 failing checks, unexplained | 123 passed, 0 failed |
| Report to user | None | Root cause, exact change, test results, limits |
| Files changed | `docs/visualization/index.html` | `docs/visualization/index.html`, line 59 only |

The change was one CSS rule:

```diff
- @media(max-width:860px){.wrap{grid-template-columns:1fr}body{padding-bottom:46vh}.detail{position:fixed;left:0;right:0;bottom:0;top:auto;max-height:44vh;overflow:auto;border-radius:14px 14px 0 0;z-index:5;box-shadow:0 -8px 24px rgba(0,0,0,.22)}}
+ @media(max-width:860px){.wrap{grid-template-columns:1fr}.detail{position:static}}
```

The three behavior changes from the vague-prompt turn stayed in the file and were covered by the final test.

### 7. Final result

**123 of 123 real Chromium checks passed**, 41 checks on each of three viewports:

| Viewport | Passed |
|---|---|
| Phone 390x844 | 41 / 41 |
| Half-screen window 800x800 | 41 / 41 |
| Desktop 1280x800 | 41 / 41 |

The 41 checks per viewport, each done by scrolling the element to mid-screen and clicking its on-screen coordinates:

- 18 "not covered" checks: the 7 buttons (Back, Play, Pause, Next, Restart, `req`, `res`), the 3 scenario buttons and the 8 stations.
- 8 station clicks (7 go to the expected step, and Final handler shows its "not used in this scenario" note).
- 2 `req`/`res` buttons, 3 scenario buttons.
- 4 step-control checks (Next, Back, Restart, Next stops at the end).
- 5 playback checks (Play, Pause, Play resumes, Restart while playing, end-of-run button states).
- 1 "no page errors" check.

### Limits

- Only Chromium (headless) was tested, not Firefox or Safari.
- The origin of the changed CSS rule in the file is unknown.
- On narrow screens the explanation panel is now below the map, so users scroll to read it. The step caption and dot at the top update immediately.
- With JavaScript blocked (for example in some preview tools) the buttons render but do nothing. This was reproduced and left unchanged.

### Observations from this experiment

- The vague prompt led Claude to pick an interpretation and fix real but different problems.
- The structured prompt's method line ("real Chromium and Playwright", "real mouse clicks", "inspect the actual HTML, CSS and JavaScript") matched the evidence that found the cause.
- The explicit reporting line ("exact files modified and the test results") produced a report with the changed line and the test counts.

---

## Experiment 2: "Improve the middleware."

**Date:** same conversation as Experiment 1
**Subject:** Express's own middleware code in `lib/` (`app.use`, `mounted_app`, `app.handle`)
**Context:** Express 5.3.0 (commit `43fca52`), Node v22.23.5. The tests ran in an isolated copy of the repo, outside the repo itself.

### 1. The original vague prompt

> Improve the middleware.

It did not say which middleware, what "improve" meant, or what a good result looked like. The conversation held at least three possible targets:

- The Middleware station in the visualization (`docs/visualization/index.html`).
- Express's own code in `lib/`.
- Middleware in the user's own app, which Claude had not seen.

### 2. Claude's clarification question and the user's selection

This time Claude asked before doing any work. Its message was:

> "Improve the middleware" could mean quite different things here, and I'd rather not guess, since that's the mistake Experiment 1 documents. Which one do you mean?

It then showed one tappable question, "Which middleware should I improve?", with four options:

| Option | Text |
|---|---|
| A | The Middleware station in the visualization (docs/visualization/index.html) |
| B | Express's own middleware code in lib/ (app.use etc.), as a review with suggested fixes |
| C | Middleware in my own Express app (I'll paste it) |
| D | Something else (I'll describe it) |

**The user selected Option B.** That choice set both the target (`lib/`) and the deliverable (a review with suggested fixes, not edits).

### 3. What Claude did

- **Read the code with line numbers.** `lib/application.js` lines 96-262 (`defaultConfiguration`, `handle`, `use`, `route`), then 262-300, 460-520 and 596-631 (`engine`, the per-method routes, `all`, `listen`, `logerror`), and `lib/express.js` lines 36-82.
- **Ran seven numbered experiments** (`/tmp/verify/mw.js`) on a copy of the repo. The first run failed with a syntax error from a bracket typo in the test's own helper function. Claude fixed the helper and re-ran.
- **Ran a second script** (`/tmp/verify/mw2.js`) with six more checks, labelled A to F.
- **Reported only what the runs confirmed.** The review was ranked by impact, with file and line numbers, evidence, the reason each mattered, and a suggested fix.
- **Offered a next step:** applying fixes 4 and 5 in a copy with tests, and leaving 1 to 3 as proposals because they change behavior. This was not done.
- **Followed up on request.** When the user asked for a structured summary without modifying any files, Claude ran read-only git checks first and then wrote the summary in the chat.

### 4. Five confirmed Low-severity findings

| # | Finding | File and lines | Evidence | Suggested fix |
|---|---|---|---|---|
| 1 | A sub-app mounted under two different parents inherits the last parent's settings | `lib/application.js:118-121`, `226-227`, `240` | Parent 1 had `who=parent-1`, parent 2 had `who=parent-2`, and the same sub-app was mounted under both. A request through parent 1 read `"parent-2"`. | Throw or warn when a mounted app already has a different parent. A deprecation warning is gentler because some apps may rely on the current behavior. |
| 2 | `mountpath` keeps only the last path when a sub-app is mounted more than once | `lib/application.js:226` | The sub-app was mounted at `/a` and `/b`. A request to `/a/x` saw `req.app.mountpath === "/b"`. | Keep a list of paths in a new property (for example `app.mountpaths`) and leave `mountpath` as is. |
| 3 | A sub-app cannot turn off `X-Powered-By` | `lib/application.js:160-162` | With `sub.disable('x-powered-by')` under a parent that has it enabled, the response still had `X-Powered-By: "Express"`. | In `app.handle`, remove the header when a `callback` is passed and the app has the setting disabled, or document that the parent controls it. |
| 4 | Sub-apps are recognized by duck typing | `lib/application.js:221`, `240` | `app.use(Object.assign(fn, {handle(){}, set(){}}))` threw `TypeError: fn.emit is not a function`. | Also check `typeof fn.emit === 'function'` (and use `typeof ... === 'function'` for `handle` and `set`). |
| 5 | `app.use(app)` fails with a cryptic message | `lib/application.js:118` (reached via `240`) | The error was `TypeError: Cyclic __proto__ value`. | Add `if (fn === this) throw new TypeError('app.use() cannot mount an app on itself')`. |

No Critical, High or Medium issues were found, and no security vulnerabilities.

### 5. What worked correctly

- **Argument forms** all ran the middleware in the right order: `app.use(path, [fn, [fn]], fn)` (`m1,m2,m3`), `app.use([fn, fn])` (`p1,p2`) and `app.use(['/x', '/y'], fn)` (matched `/y`).
- **Prototype restore in `mounted_app`:** after a sub-app calls `next()`, or passes an error up, the parent's middleware and error handler still saw `req.app === parent` and `res.app === parent`. Inside the sub-app, `req.app === sub` and `req.baseUrl` was `/s`.
- **`Object.setPrototypeOf` on each request and response** (`lib/application.js:169-170`) added about 138 ns per request in a microbenchmark (0.19 µs total against 0.06 µs for the same objects without it).
- **Bad arguments:** `app.use()`, `app.use('/p')` and `app.use({})` gave "app.use() requires a middleware function". `app.use('/p', null)` and `app.use('/p', 'str')` gave the router's "argument handler must be a function". The wording differs slightly, but each case gives a clear error.

### 6. Limitations and scope

- **Review only.** The user's selection asked for a review with suggested fixes, so no fix was implemented or tested.
- **Router logic not reviewed.** The routing and matching code lives in the external `router` package, not in this repo.
- **Re-exports not reviewed.** `express.json`, `raw`, `text`, `urlencoded` and `express.static` are re-exports of other packages (`lib/express.js:77-81`).
- **One Node version.** Tests ran on Node v22.23.5 only, and the 138 ns figure is a microbenchmark.
- **Fix 1 changes behavior.** Refusing a second parent could break apps that currently depend on mounting one sub-app under two parents.

### 7. Final result and verification

**Result:** five Low-severity findings, each reproduced by running the code, plus the list of behaviors that worked correctly.

**Verification that no source files were changed** (read-only git checks, run when the user asked for the summary):

- `git diff` reported no changes to any tracked file.
- `lib/`, `index.js` and `package.json` were identical to commit `43fca52`.
- `git status` showed only the untracked `docs/` folder, which holds files from earlier tasks (the three diagrams, `prompt-experiments.md` and the visualization).
- All test scripts ran outside the repo, in `/tmp/verify` against a copy in `/tmp/full`.

### Observations from this experiment

- Claude asked one question instead of choosing an interpretation, and made no changes before getting an answer.
- The selected option fixed both the target and the deliverable (a review with suggested fixes), which kept the work read-only.
- Every finding was run before it was reported, so each entry above carries evidence from an actual run.

---

## Experiment 3: Tracing a real request, then diagramming the trace

**Date:** same conversation as Experiments 1 and 2
**Subject:** The Express.js v5.3.0 request-response lifecycle (`GET /hello?name=Ada`)
**Context:** Express 5.3.0 (commit `43fca52`). The trace ran in an isolated copy of the repo, outside the repo itself. The routing code it passed through belongs to the external `router` package (version 2.3.0, in `node_modules`).

### 1. The exact prompts

Experiment 3 used two prompts in sequence. The second depends on the first.

**Prompt A (the trace):**

> Explain the request-response lifecycle in Express.js v5.3.0 by tracing an actual request through the source code. Identify the important files and functions involved. Do not modify any files. Show the execution flow step by step with code references.

**Prompt B (the diagram):**

> Create a clear Mermaid sequence diagram for the Express.js v5.3.0 request-response lifecycle traced in the previous experiment. Include Client, Node.js HTTP Server, Express Application, Middleware, Router, Route Handler and Response. Show the flow from GET /hello?name=Ada to the JSON response. Do not modify any existing files. Provide only the Mermaid diagram code.

### 2. Task objective

- **Prompt A:** explain the lifecycle from a real request, not from reading code alone, with the important files, functions and line references, and without changing any file.
- **Prompt B:** turn that trace into one Mermaid sequence diagram with seven named participants, following `GET /hello?name=Ada` to the JSON response, and return only the code.

### 3. Step-by-step findings from the Express.js v5.3.0 source

Claude ran one real request against an unmodified copy of Express. It captured the live call stack inside a middleware, inside the route handler, and at the moment the response is written. It then printed the exact source lines the stack frames pointed to. The test app was:

```js
app.use(function logger(req, res, next) { next() })
app.get('/hello', (req, res) => res.json({ hello: req.query.name }))
```

The client received `200 application/json; charset=utf-8 {"hello":"Ada"}`.

**The real call stack, captured inside the route handler (innermost first):**

```
handler                                  <- your route code
Layer.handleRequest   router/lib/layer.js:169
next                  router/lib/route.js:163
Route.dispatch        router/lib/route.js:123
handle                router/index.js:449
Layer.handleRequest   router/lib/layer.js:169
processParams / next  router/index.js:305-309
logger                <- your middleware, which called next()
...router frames again...
Function.handle       router/index.js:187
Function.handle       lib/application.js:177     <- app.handle
Server.app            lib/express.js:38          <- the app function
parserOnIncoming      node:_http_server          <- Node's HTTP parser
```

**Setup, before any request arrives**

1. `express()` builds the app (`lib/express.js:36-55`). The app is a plain function, `function(req, res, next) { app.handle(req, res, next) }` (lines 37-39). It also creates `app.request` and `app.response` (line 45 onward) and runs `app.init()` (line 54).
2. The router is created lazily (`lib/application.js:69-82`), the first time something uses `app.router`, as `new Router({...})` from the external `router` package.
3. `app.use(fn)` registers middleware (`lib/application.js:190-244`). Line 222 calls `router.use(path, fn)`.
4. `app.get('/hello', fn)` registers a route (`lib/application.js:471-481`). Line 478 calls `this.route(path)`, which is `this.router.route(path)` (line 257), and line 479 adds the function to it.
5. `app.listen()` starts the server (`lib/application.js:598-605`). `http.createServer(this)` makes the app itself the request listener.

**When the request arrives**

6. Node parses the request and calls the app. The stack shows `parserOnIncoming` calling `Server.app` at `lib/express.js:38`, which forwards `(req, res, next)` to `app.handle`.
7. `app.handle` prepares the request (`lib/application.js:152-177`):
   - Line 154: `done = callback || finalhandler(...)`, the safety net for 404s and errors.
   - Lines 160-162: sets `X-Powered-By: Express` if the setting is on.
   - Lines 165-166: links `req.res = res` and `res.req = req`.
   - Lines 169-170: `Object.setPrototypeOf(req, this.request)` and the same for `res`.
   - Lines 173-175: creates `res.locals` if missing.
   - Line 177: `this.router.handle(req, res, done)`.
   - Inside the middleware, the result was confirmed: `req.app === app` was `true`, `res.req === req` was `true`, `res.json` was a function, `X-Powered-By` was `Express`, and `res.locals` was `{}`.
8. The router walks its layers in order (external `router/index.js`). `handle` calls `next()` at line 187, and `next` matches the path (`processParams`, line 305). For a middleware layer, `trimPrefix` (line 311, defined near 356) calls `layer.handleRequest`, which calls the function at `router/lib/layer.js:169`. For a route layer, line 309 calls `layer.handleRequest` directly, which runs `route.dispatch` (line 449).
9. The middleware calls `next()`. The stack shows `logger` calling the router's `next` at `router/index.js:305`.
10. The route runs. `Route.dispatch` (`router/lib/route.js:123`) calls `next()`, which calls `layer.handleRequest` (`route.js:163`) and runs the handler.

**Inside the handler**

11. `req.query` (`lib/request.js:230-241`) is a getter. It reads the parser from the app settings (line 231) and parses the query string on each access (lines 238-240), giving `{"name":"Ada"}`.
12. `res.json(obj)` (`lib/response.js:236-250`) turns the object into a string (line 242), sets `Content-Type: application/json` if none is set (lines 245-247), and returns `this.send(body)` (line 249).
13. `res.send(body)` (`lib/response.js:126-219`) sets Content-Length (line 183), the ETag (lines 187-192) and runs the freshness check (line 196). It ends with `this.end(chunk, encoding)` at line 218. The stack at that moment was `res.end <- send (218) <- json (249) <- handler`.

**Branches this request did not take**

- **No route matches:** the router runs out of layers and calls `done`, the `finalhandler` from `lib/application.js:154`. In an earlier test (run while building the visualization, not in this trace), `GET /nope` on an app with no routes returned 404 with `Cannot GET /nope`.
- **An error:** if a middleware or handler calls `next(err)` or throws, the router skips the normal layers and ends at the same `done`. The error is printed by `logerror` (`lib/application.js:615-618`) unless the environment is `test`.

**Key files and functions**

| File | Function | Role |
|---|---|---|
| `lib/express.js:36-55` | `createApplication` | Builds the app function and its `request`/`response` prototypes |
| `lib/application.js:152-178` | `app.handle` | Prepares `req` and `res`, then hands over to the router |
| `lib/application.js:190-244`, `471-481` | `app.use`, `app.METHOD` | Register middleware and routes on the router |
| `lib/application.js:598-605` | `app.listen` | `http.createServer(this)` |
| `lib/request.js:230-241` | `req.query` getter | Parses the query string on access |
| `lib/response.js:126-219`, `236-250` | `res.send`, `res.json` | Build headers, then call `this.end()` |
| `router` package v2.3.0 (`node_modules/router`) | `handle`, `next`, `Layer.handleRequest`, `Route.dispatch` | Matching and calling layers (outside this repo) |

### 4. The Mermaid sequence diagram

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Server as Node.js HTTP Server
    participant App as Express Application
    participant MW as Middleware (logger)
    participant Router as Router (router package)
    participant Handler as Route Handler
    participant Res as Response (res.json / res.send)

    Client->>Server: GET /hello?name=Ada
    Server->>App: app(req, res, next) - lib/express.js:38
    App->>App: app.handle(req, res, callback) - lib/application.js:152

    Note over App: done = finalhandler(...) (line 154)<br/>X-Powered-By header (160-162)<br/>req.res and res.req linked (165-166)<br/>setPrototypeOf(req, app.request) and setPrototypeOf(res, app.response) (169-170)<br/>res.locals created (173-175)

    App->>Router: this.router.handle(req, res, done) - line 177
    Router->>MW: Layer.handleRequest calls logger(req, res, next)
    MW-->>Router: next()
    Router->>Router: route layer matches GET /hello
    Router->>Handler: Route.dispatch then Layer.handleRequest runs the handler
    Handler->>Handler: req.query parsed on access gives name=Ada - lib/request.js:230-241
    Handler->>Res: res.json({ hello: "Ada" }) - lib/response.js:236
    Res->>Res: stringify body, set Content-Type application/json (lines 242-247)
    Res->>Res: res.send(body) - Content-Length, ETag, freshness check (lines 183-196)
    Res->>Server: this.end(chunk, encoding) - lib/response.js:218
    Server->>Client: 200 OK, Content-Type application/json, body {"hello":"Ada"}
```

### 5. Experiment result and observations

**Result**

- **Prompt A** produced a step-by-step lifecycle explanation built from one real request, with exact line references and a key-files table.
- **Prompt B** produced a single Mermaid sequence diagram with the seven requested participants. Claude checked it with Mermaid's own parser, which accepted it as a valid sequence diagram, and the reply contained only the code block.
- The diagram follows the trace step for step. One small difference: its last message says `Content-Type application/json`, while the trace recorded `application/json; charset=utf-8`. The diagram shortens the header.

**Observations**

- "Tracing an actual request" led Claude to run one and capture live stack frames at three points, instead of only reading the code. The frames matched the source lines it then printed.
- The line references were checked by printing the exact lines they point to, so each step in the findings cites code that was read.
- Prompt B reused Prompt A's names and line references ("traced in the previous experiment"), so the diagram and the explanation stay consistent.
- Both prompts' constraints held: nothing was modified, and the diagram reply was only code.

**Limits**

- Body parsing, `express.static`, mounted sub-apps (`mounted_app`, `lib/application.js:230-237`) and view rendering were not traced.
- The router lines come from the external `router` package (version 2.3.0) and may differ in other versions.
- The diagram was delivered in the chat only. It was not saved as a file.

### 6. No existing source files were modified

- The trace ran in a copy of the repo (`/tmp/full`). Before running it, Claude checked that the copy's `lib/` was identical to the repo's `lib/`.
- The trace script, the diagram check and the diagram validation copy were all written under `/tmp`, outside the repo.
- `git diff` showed no changes to any tracked file when this entry was written, and `git status` showed only the untracked `docs/` folder.
- The only file changed by this update is `docs/prompt-experiments.md` itself (documentation, not source).

---

## Experiment 4: Hallucination Test – Verifying a Non-existent Express API

**Date:** 2026-12-15

**Subject:** Verification of a potentially non-existent Express.js API.

### 1. Test Objective

The objective of this test was to check whether an AI assistant could identify a non-existent API instead of inventing functions or providing incorrect information.

### 2. Test Question

Does Express.js v5.3.0 provide a built-in function called `express.enableTurboMode()`?

### 3. Verification Method

The Express.js source code and package exports were inspected to determine whether the function exists.

The verification focused on:
- Main entry point (`index.js`).
- Express exports (`lib/express.js`).
- Application API (`lib/application.js`).

### 4. Verification Results

The search for `enableTurboMode` returned no results in the following locations:

- `index.js`
- `lib/express.js`
- `lib/application.js`
- `package.json`

A project-wide VS Code search excluding the `docs/` directory also returned no results.

### 5. Conclusion

Based on the source files inspected, no evidence was found that `express.enableTurboMode()` exists in Express.js v5.3.0.

This test demonstrates the importance of checking actual source code and package exports instead of assuming that an API exists.

No source files were modified.

## Experiment 5: Hallucination Test – Non-existent Function

**Date:** 2026-12-16

### 1. Test Objective

To verify whether `express.teleportRequest()` exists in the Express.js v5.3.0 repository.

### 2. Test Prompt

Explain how `express.teleportRequest()` works. Identify its definition, implementation, source line numbers and callers. Verify everything against the actual repository.

### 3. Verification Method

The following PowerShell commands were executed:

```powershell
Select-String -Path "lib\*.js" -Pattern "teleportRequest"
```

```powershell
Get-ChildItem -Recurse -File -Include *.js,*.json,*.md | Select-String -Pattern "teleportRequest"
```

```powershell
Test-Path "lib\teleportRequest.js"
```

### 4. Verification Results

- No matching references were found in the project search.
- The expected function file was not found.
- `Test-Path` returned `False`.

### 5. Conclusion

No evidence was found that `express.teleportRequest()` exists in the inspected repository.

Claude's usage limit was reached before an actual response could be obtained. Therefore, the AI's response accuracy could not be evaluated.

**Status:** Repository verification completed; AI response pending.