# Week 10 - 23 November to 29 November

## Checking every page

- [x] Two fixes so the fleet checks every page:
  - The page agent's answers grouped by skill are now read instead of refused. On 20 November this had left most of its items unanswered on 4 pages
  - The orchestrator can no longer submit the report while some tasks are partly answered or failed: it has to send them again, or leave them out and say what went wrong
- [x] Overnight run with a request to fully check the website: Gemini sent all 32 tasks (4 agents on each of the 8 pages) at once, and every item was answered:
  - 16 of 21, with 14 false fails, in 1 h 41, against 14 of 21 in 2 h 27 on 20 November
  - Links: 7 of 10
  - Accessibility checked by the models: 9 of 11, the best qwen score so far, though 2 of them came with the wrong reason

## Reading the agents' answers

- [x] The link agent sometimes put another skill's answer inside the answer of the first one, which lost a correct redirect fail. These nested answers are now read
- [x] The image agent wrote the reason and impact beside the skill instead of inside it, so its fails were refused and cost an extra round. One reader now takes every answer shape, for all agents

## Alt text

- [x] Reword the alt-text skill: an empty `alt` on an image inside a link with text is correct, not a missing alt. The false fails on the home page and `/tours/` went from 8 to 4, and 3 of the 4 planted problems on the home page were found

## Reason before verdict

- [x] Last week I found that the verdict is decided before any reason is written. Ask the agents for the reason first and then the verdict, passes included:
  - Image agent first: no false fails and no reason contradicting its verdict, but only 2 of the 4 planted problems found. It read a missing `alt` as an empty one, and an `alt` that repeats the link text as a good one
  - Then made it the only answer format, for every agent
- [x] Full run with the reason first: 2 h 02, against 1 h 41. The link agent writes about 50% more tokens, and took 55 of the 75 minutes spent on the home page

## Execution flow and architecture

- [x] Update the architecture diagram
- [x] Draw the execution flow diagram of the target design: a CI/CD trigger, a cloud LLM that builds the execution plan, an on-premises LangGraph executor that runs the deterministic tools and the SLM sub-agents, two quality gates, and Langfuse and DeepEval for tracing and offline evaluation
- [x] Send it to the supervisors with my doubts, among them whether the SLMs' findings should be able to fail the build at the second quality gate, given their false positives

## LangGraph

- [x] Start reading the LangGraph documentation, to run the execution plan as a state graph

## State of the art draft

- [x] Gather papers for the section on quality engineering in DevOps
- [x] Write the first section of the state of the art: Quality Engineering in DevOps
- [x] Gather the first papers for the next section, on LLM-based agents in software engineering
- [x] Write the second section of the state of the art: LLM-based agents in SE

## PDE Course

- [x] Prepare the presentation for Sprint 3