# Week 11 - 30 November to 6 December

## Meeting with the supervisors

- [x] Reviewed the work done in the two previous week, specially the execution flow diagram that had been requested to plan better the full development
- [x] Their feedback on the execution flow diagram, first by email:
  - Whether the second quality gate can fail the build should be configurable, maybe with a WARNING state that doesn't fail it, and a PR comment with the scores of each analysis and a short summary
- [x] In the meeting, they asked for a smaller architecture that works first:
  - No repository diff and no splitting into subtasks for now: the site is checked as a whole
  - An orchestrator-workers pattern
  - A configuration file with what to check and the site's personas
  - A traceability matrix from each persona to what gets checked

## LangGraph

- [x] Port the fleet to LangGraph: the orchestrator plans once from the request, and an executor graph runs the plan, with checkpoints saved in SQLite
- [x] Each agent run on a part of a page is its own branch of the graph, repeated items are removed before they are sent out, and a stopped run can be resumed from its last checkpoint
- [x] The first home page run took 78 minutes, 76 of them in Ollama, about the same as the last run before the port, so LangGraph adds no real time
- [x] Switch the tracing from Logfire to a self-hosted Langfuse, so the traces stay on the machine

## Model evaluation

- [x] Write down the expected answer to every question on the home page, save every answer with what the agent was shown, and score the saved runs against the expected answers
- [x] Try other SLMs, one agent at a time on the home page:
  - Links: `qwen3.5:4b` found 10 of 12, with 3 false fails, in 46 minutes, against 7 of 12, with 7–8 false fails, in 60 minutes for `qwen3:4b-instruct`
  - Images: `inkling-2-mini` found all 4, with no false fails, but took 2–3 times as long
  - Page: `qwen3:4b-instruct` is still the best
  - `qwen3.5` breaks the JSON of its answers on the page and image agents, and clearer error messages didn't change that

## One skill per problem

- [x] A planted problem failed every skill of its link with the same reason, so each problem now has a single skill that can fail it:
  - The link agent has one skill, `destination`, which merges soft 404s, redirects and text mismatches
  - Link purpose is its own agent, and it doesn't see the links' URLs or statuses
  - The axe-review agent is removed, and the `axe-core` results that need review go to the report as such
  - Each answer is keyed by its item only, so qwen can no longer nest the answers by skill
- [x] Compare with Agentic QE: it has no link checks, and its accessibility work is one large agent whose model mostly writes the fixes
- [x] First runs on the home page: destinations 9 of 10 with no false fails, link purpose 1 of 2 with 1 false fail

## ua.pt

- [x] Crawl the university's site: only 1 page and no links, because its links are added by JavaScript. The crawler and the link tools now read the pages in Chromium

## Site file and persona plan

- [x] Plan the smaller architecture, then build it:
  - A site file per site: its description, what to check, the accessibility level required, 3 to 5 personas, how many pages to check per area, and the rules that fail the run
  - The orchestrator divides the site into areas and builds the traceability matrix: for each persona, the areas it uses, which of them are critical for it, and why
  - The tasks come from the matrix
  - The static checks (link checker and `axe-core`) are the first tool call of the agent that owns them
  - Each run ends with PASS, WARNING, FAIL or ERROR, and the report shows the results by persona
  - Optionally, the run stops at the first fail
- [x] First run on the test site, one page per area (5 pages), in 73 minutes:
  - Home page: 17 of 19, with 2 false fails, the best qwen score so far
  - The run failed only on `axe-core` results: the link checker's problems have no impact, so a broken link can't fail the run
- [x] Stopping at the first fail works: the run stopped at the home page's `axe-core` result after about 80 seconds
- [x] The plan now places every page: each area lists all its pages and the ones to check, and the plan is sent back if a page has no place
- [x] Start rating the impact of the link checker's problems with the local link agent, so broken links can fail the run. First test: the unreachable booking page was rated critical, as it should be, but a missing print stylesheet was rated critical too
