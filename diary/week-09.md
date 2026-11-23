# Week 9 - 16 November to 22 November

## Planning

- [x] Meet with the supervisors to outline the next steps, validate the work done so far and resolve some questions

## Literature review

- [x] Read "Small Language Models for Efficient Agentic Tool Calling: Outperforming Large Models with Targeted Fine-tuning"
- [x] Read "The Rise of Small Language Models"

## Framework analysis

- [x] Analyse which frameworks could be worth adding to the project:
  - Pydantic AI: kept, since its typed outputs with validation retries get usable structured results from small models
  - LangGraph (LangChain): will run the execution plan as a state graph of deterministic steps and SLM sub-agents, with retries and checkpoints
  - Langfuse: traces latency and token use on-premises, so the source code never leaves the machine
  - DeepEval: benchmarks each sub-agent and the planning, to catch regressions and flaky results
  - effGen: built for small models and worth citing, but it is a small project, changes fast and the used benchmarks are not entirely related to the project
  - Google ADK: the best fit for Gemini, but it reaches Ollama only through LiteLLM, which has a known tool-calling bug
  - CrewAI: wraps the prompts in its own templates (keeping prompt control is vital in this project, since it can affect how the SLMs behave), and its manager mode is widely reported as unreliable
  - Microsoft Agent Framework: adds nothing over Pydantic AI, but its Magentic manager could be a baseline for the orchestrator

## SLM vs LLM

- [x] Start a table of use cases saying for each one whether an SLM and an LLM can handle it and why, backed by the papers read: tool calling, removing false positives, checking a short list of candidates, a large search space, long context, orchestration, classifying an item against a rule, error recovery and answering in a fixed format

## Fixes for the small model's quirks

- [x] Found that Ollama ran qwen at temperature 1.0 instead of its recommended 0.7, since none was sent. It now sends 0.7
- [x] A reply cut off at the output cap no longer ends the batch: the agent is asked to send its answers again in smaller calls
- [x] When answers are refused, the agent is told which ones and why, instead of the answers being dropped silently
- [x] When the agent passes and fails the same item at once, it is asked once to settle it. On the home page, text mismatches found all 3 planted problems with no false fails, the first clean run of that skill
- [x] Each item's skills are now answered together in one call, with a single answer type for every agent
- [x] The orchestrator now has to send the agents to every page. Before, it checked only the home page or a few "representative pages", reasoning that one page covered the shared header and footer

## Why the agents got less accurate

- [x] Look into why accuracy fell after regrouping into agents with several skills: an item's pass or fail is decided by where the agent puts it, before any reason is written, and the many verdicts in one reply copy each other
- [x] Try one item per reply on the page agent: every reason now agreed with its verdict, but the score stayed at 3 of 5 and the run took 1.5 times as long, so it was kept on a separate branch

## Full runs

- [x] Three full runs with qwen on the same 10 pages:
  - 16 November: 11 of 21, with 51 false fails, in 2 h 45
  - 19 November: 14 of 21, with 50 false fails, in 7 h 20
  - 20 November: 14 of 21, with 13 false fails, in 2 h 27. Links got 9 of 10, the best qwen score so far
- [x] In the last run the page agent left most of its items unanswered on 4 of 7 pages: qwen grouped its answers by skill instead of by item, and kept sending them that way after being told. Part of the drop in false fails comes from those unanswered items

## Sprint 3

- [x] Draw a initial version of the target architecture
- [x] Prepare the slides for the Sprint 3 presentation
