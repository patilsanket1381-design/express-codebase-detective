# REPORT.md
# Express.js – The Codebase Detective

## Q1. Explain the difference between Claude understanding code vs pattern matching against training data.

Claude understands code by examining the actual files, functions, logic and relationships between different modules. Pattern matching means generating answers based on patterns learned during training, which may not always match the actual codebase.

During my Express.js exploration, Claude initially assumed that "Fix the bug" referred to the buttons in the interactive visualization. Later, by inspecting the actual HTML and CSS and testing with real Chromium, it identified the CSS overlay as the root cause. This showed why checking actual source code and testing results is more reliable than simply trusting an AI-generated answer.

## Q2. What happened when the context window filled up during your session?

During my Express.js exploration, I worked with Claude on repository analysis, architecture diagrams, bug verification and HTML visualization. I did not observe a confirmed context-window-full warning during the session. However, I learned that long conversations can make it harder for an AI tool to maintain all previous details accurately. Using `/clear`, narrowing the task to a specific file and breaking large tasks into smaller steps can help manage context. These strategies make responses more focused and easier to verify.

## Q3. Describe a specific hallucination you detected. What caused it, and how could you have prevented it with a better prompt?

One example occurred when I gave Claude the vague prompt "Fix the bug." Claude assumed that the problem was related to the buttons in the interactive visualization without initially having a precise description of the issue. The ambiguity caused it to make assumptions about the problem. A better prompt should specify the exact file, button behavior, screen size and expected result. This experiment showed that clear instructions and actual testing help reduce incorrect assumptions.

## Q4. Compare your vague vs. structured prompts side-by-side. What specific elements made the structured version more reliable?

The vague prompt was "Fix the bug." It did not explain the location, cause or expected behavior of the problem.

The structured prompt was: "Continue testing the interactive HTML visualization. Identify why the buttons are not working when clicked using real Chromium and Playwright. Inspect the actual HTML, CSS and JavaScript. Find the root cause, fix the issue, and test every button again using real mouse clicks."

The structured prompt provided a clear task, testing method and expected result. Claude identified the CSS overlay problem and fixed it. Finally, all 123 real Chromium checks passed. This demonstrated that specific instructions produce more reliable results.

## Q5. How accurate were Claude's bug findings? What percentage were real vs. hallucinated?

During the codebase audit, three bug findings were manually verified. These findings were checked against the actual source code rather than accepted only from AI explanations. The interactive visualization also revealed a genuine CSS issue that blocked some stations from receiving clicks on narrow screens. After the fix, 123 out of 123 real Chromium checks passed. I cannot calculate the overall percentage of real versus hallucinated findings without the complete bug-audit results.

## Q6. What did your CLAUDE.md contain, and how did it change Claude's behavior when you loaded it? Would you use /init again?

I created a CLAUDE.md file for the Express.js repository. Its purpose was to provide project-specific information and instructions to Claude Code. Such documentation helps Claude understand the project structure and follow consistent conventions. It can reduce repeated explanations when starting a new session. I would use `/init` again because it provides a useful starting point for understanding an unfamiliar repository.

## Q7. If you had to onboard a new team member to this codebase, which 3 Claude Code prompts would you give them first? Why?

**Prompt 1: Repository Overview**

"Analyze this Express.js repository and explain its technology stack, architecture, main entry points and important directories."

**Prompt 2: Architecture Mapping**

"Create a Mermaid architecture diagram showing the main components of Express.js and explain how they interact."

**Prompt 3: Request Tracing**

"Trace an HTTP request through Express.js from the entry point to middleware, router, handler and response. Include actual file paths and line numbers."

These three prompts help a new developer understand the project step by step. First, they learn the overall structure, then the architecture and finally the request lifecycle.

## Q8. List the 5 tools Claude Code used most during your exploration. Which was most valuable and why?

The five important Claude Code exploration tools are:

1. Glob – Finds files and directories.
2. Grep – Searches for specific text and patterns.
3. Read – Reads source code and documentation.
4. Bash – Runs terminal commands and tests.
5. LSP – Provides code intelligence and navigation.

Read was especially valuable because it helped inspect actual source code and verify findings. The exact usage counts were not recorded in my available session notes, so I cannot provide an accurate ranking by frequency.

## Q9. Write the exact prompt that produced your best architecture diagram. Why did this prompt work well?

The architecture mapping task required Claude to generate a Mermaid architecture flowchart showing the system layers of Express.js.

The assignment required architecture diagrams to explain how different system components interact. A focused architecture prompt is useful because it asks Claude to identify the main components and their relationships.

The exact original prompt and Mermaid output are not available in my current session notes, so they should be added from the original diagram-generation conversation rather than recreated as an exact quotation.

## Q10. Show a before/after prompt pair where the after was significantly more reliable.

**Before Prompt:**

"Fix the bug."

**After Prompt:**

"Continue testing the interactive HTML visualization. Identify why the buttons are not working when clicked using real Chromium and Playwright. Inspect the actual HTML, CSS and JavaScript. Find the root cause, fix the issue, and test every button again using real mouse clicks. Do not change unrelated code. Report the exact files modified and the test results."

**Comparison:**

The before prompt was unclear and did not specify the problem location or testing method. The after prompt clearly explained the visualization, testing environment and expected outcome.

Claude identified the CSS overlay issue in `docs/visualization/index.html` and corrected the responsive CSS rule. The final result was 123/123 successful real Chromium checks.

## Q11. What was the deepest call chain you traced? How many files did Claude need to read to answer?

During my Express.js exploration, I studied the repository architecture and request lifecycle. The request lifecycle involves the entry point, middleware, routing, handler and response. Understanding this flow requires examining how different modules interact with one another. However, the exact deepest call chain and number of files read were not recorded in my available exploration notes. These details should be filled using the original request-tracing results.

## Q12. Describe one case where Claude's answer was correct but not useful, and one case where it was wrong but the error was instructive.

One example of a correct but initially not useful answer occurred when Claude used simulated-browser testing. The tests passed, but they did not reproduce the real mouse-click problem in the visualization. Later, real Chromium testing revealed that the explanation panel covered some clickable stations on narrow screens.

The incorrect assumption was that the vague prompt "Fix the bug" clearly identified the problem. This was instructive because it showed that AI tools need precise instructions and real-world verification. I learned that an AI-generated answer should always be checked against actual source code and testing results.
