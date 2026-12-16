# REPORT.md
# Express.js – The Codebase Detective

## Q1. Explain the difference between Claude understanding code vs pattern matching against training data.

Claude understands code by examining the actual files, functions, logic and relationships between different modules. Pattern matching means generating answers based on patterns learned during training, which may not always match the actual codebase.

During my Express.js exploration, Claude initially assumed that "Fix the bug" referred to the buttons in the interactive visualization. Later, by inspecting the actual HTML and CSS and testing with real Chromium, it identified the CSS overlay as the root cause. This showed why checking actual source code and testing results is more reliable than simply trusting an AI-generated answer.

## Q2. What happened when the context window filled up during your session?

During my Express.js exploration, I worked with Claude on repository analysis, architecture diagrams, bug verification and HTML visualization. I did not observe a confirmed context-window-full warning during the session. However, I learned that long conversations can make it harder for an AI tool to maintain all previous details accurately. Using `/clear`, narrowing the task to a specific file and breaking large tasks into smaller steps can help manage context. These strategies make responses more focused and easier to verify.

## Q3. Describe a specific hallucination you detected. What caused it, and how could you have prevented it with a better prompt?

During my Express.js exploration, Claude initially made an incorrect assumption about the bug when I used the vague prompt "Fix the bug."

It assumed that the issue was related to the buttons in the interactive visualization without first identifying the exact root cause.

I treated this as an example of an unsupported assumption rather than a confirmed factual hallucination.

The problem was caused by an unclear prompt that did not specify the affected file, expected behavior or testing method.

A better prompt would be:

"Inspect docs/visualization/index.html and identify why the interactive buttons are not responding to real mouse clicks. Examine the HTML, CSS and JavaScript, reproduce the issue using a real browser, identify the exact root cause, and report the evidence before making changes."

This experiment demonstrated that vague prompts can lead to incorrect assumptions. Providing specific instructions and verifying answers against actual source code helps improve reliability.

## Q4. Compare your vague vs. structured prompts side-by-side. What specific elements made the structured version more reliable?

The vague prompt was "Fix the bug." It did not explain the location, cause or expected behavior of the problem.

The structured prompt was: "Continue testing the interactive HTML visualization. Identify why the buttons are not working when clicked using real Chromium and Playwright. Inspect the actual HTML, CSS and JavaScript. Find the root cause, fix the issue, and test every button again using real mouse clicks."

The structured prompt provided a clear task, testing method and expected result. Claude identified the CSS overlay problem and fixed it. Finally, all 123 real Chromium checks passed. This demonstrated that specific instructions produce more reliable results.

## Q5. How accurate were Claude's bug findings? What percentage were real vs. hallucinated?

The bug audit identified 2 Medium severity findings, 10 Low severity findings, and 2 Code Quality issues.

Out of these, only the 2 Medium severity findings were manually reproduced and confirmed:

1. Typed Array Handling in `res.send()` — confirmed using `Float32Array` and `Uint16Array`.
2. View Path Resolution in `res.render()` — confirmed using an outside template file and an untrusted view name.

The 10 Low severity findings and 2 Code Quality issues are not yet verified. Therefore, they should not be counted as confirmed bugs.

**Confirmed findings: 2.** A real-vs-hallucinated percentage cannot be calculated from the available verification data because the remaining findings have not been tested.

## Q6. What did your CLAUDE.md contain, and how did it change Claude's behavior when you loaded it? Would you use /init again?

My CLAUDE.md file contained project-specific information and instructions for the Express.js repository.

It included:

1. **Project Overview:** Introduction to Express.js as a Node.js web application framework.
2. **Tech Stack:** Node.js, JavaScript, Express.js and npm.
3. **Project Structure:** Information about important directories such as lib/, test/, examples/ and docs/.
4. **Development Guidelines:** Instructions to follow existing coding styles, keep changes small and focused, write tests and verify changes.
5. **Documentation:** Locations of project diagrams and exploration notes.
6. **Important Instructions:** Read relevant files before making changes, verify APIs instead of making assumptions, follow project conventions and explain code changes clearly.

These instructions provided Claude Code with consistent project context and helped guide its repository exploration and development tasks.

I would use `/init` again because it provides a useful starting point for generating project documentation and helps establish project-specific instructions for future sessions.

## Q7. If you had to onboard a new team member to this codebase, which 3 Claude Code prompts would you give them first? Why?

**Prompt 1: Repository Overview**

"Analyze this Express.js repository and explain its technology stack, architecture, main entry points and important directories."

**Prompt 2: Architecture Mapping**

"Create a Mermaid architecture diagram showing the main components of Express.js and explain how they interact."

**Prompt 3: Request Tracing**

"Trace an HTTP request through Express.js from the entry point to middleware, router, handler and response. Include actual file paths and line numbers."

These three prompts help a new developer understand the project step by step. First, they learn the overall structure, then the architecture and finally the request lifecycle.

## Q8. List the 5 tools Claude Code used most during your exploration. Which was most valuable and why?

During my Express.js codebase exploration, I worked with the following five important Claude Code tools:

1. **Glob:** Used to find files and directories in the repository.
2. **Grep:** Used to search for specific text, functions and patterns.
3. **Read:** Used to inspect source code and understand implementation details.
4. **Bash:** Used to execute terminal commands and run tests.
5. **LSP:** Used for code intelligence, navigation and understanding code references.

Among these tools, Read was the most valuable because it helped examine the actual Express.js source code and verify how different functions and modules worked.

The exact usage counts of these tools were not recorded, so I cannot confirm their precise frequency ranking.

## Q9. Write the exact prompt that produced your best architecture diagram. Why did this prompt work well?

During my Express.js repository exploration, I created three Mermaid diagrams:

1. architecture.mmd
2. request-sequence.mmd
3. state-diagram.mmd

The architecture diagram was created to explain the main components and structure of the Express.js repository.

However, the exact original prompt used to generate the architecture diagram was not preserved in my exploration log. Therefore, I cannot provide it as an exact quotation.

The architecture mapping task was useful because it helped organize the repository components and understand their relationships visually.

I learned that keeping a record of important prompts is essential for documenting and reproducing AI-assisted development work.

## Q10. Show a before/after prompt pair where the after was significantly more reliable.

**Before Prompt:**

"Fix the bug."

**After Prompt:**

"Continue testing the interactive HTML visualization. Identify why the buttons are not working when clicked using real Chromium and Playwright. Inspect the actual HTML, CSS and JavaScript. Find the root cause, fix the issue, and test every button again using real mouse clicks. Do not change unrelated code. Report the exact files modified and the test results."

**Comparison:**

The before prompt was unclear and did not specify the problem location or testing method. The after prompt clearly explained the visualization, testing environment and expected outcome.

Claude identified the CSS overlay issue in `docs/visualization/index.html` and corrected the responsive CSS rule. The final result was 123/123 successful real Chromium checks.

## Q11. What was the deepest call chain you traced? How many files did Claude need to read to answer?

The deepest call chain I traced was the Express.js request-response lifecycle for an actual HTTP request:

`GET /hello?name=Ada`

The captured execution flow was:

1. Node.js HTTP parser receives the request.
2. `Server.app` in `lib/express.js` calls the Express application.
3. `app.handle()` in `lib/application.js` prepares the request and response objects.
4. `this.router.handle()` passes control to the external router.
5. `Layer.handleRequest()` executes the middleware.
6. The middleware calls `next()`.
7. `Route.dispatch()` processes the matching route.
8. `Layer.handleRequest()` executes the route handler.
9. `req.query` in `lib/request.js` parses the query string.
10. `res.json()` in `lib/response.js` converts the response object into JSON.
11. `res.send()` prepares the headers and response body.
12. `this.end()` sends the final HTTP response.

The trace involved seven identified source files across Express and its external router dependency:

- `lib/express.js`
- `lib/application.js`
- `lib/request.js`
- `lib/response.js`
- `router/index.js`
- `router/lib/layer.js`
- `router/lib/route.js`

The exact total number of files Claude read during the session was not recorded, but these seven source files were identified in the request trace.

The client received a successful `200 OK` response containing `{"hello":"Ada"}` with the JSON content type.

This experiment helped me understand how Express connects its application, middleware, router, route handler and response modules.

## Q12. Describe one case where Claude's answer was correct but not useful, and one case where it was wrong but the error was instructive.

One example of a correct but initially not useful answer occurred when Claude used simulated-browser testing. The tests passed, but they did not reproduce the real mouse-click problem in the visualization. Later, real Chromium testing revealed that the explanation panel covered some clickable stations on narrow screens.

The incorrect assumption was that the vague prompt "Fix the bug" clearly identified the problem. This was instructive because it showed that AI tools need precise instructions and real-world verification. I learned that an AI-generated answer should always be checked against actual source code and testing results.
