# Week 8 - 9 November to 15 November

## Framework Analysis

- [x] Analysis of the Agentic QE framework; understand how they define their orchestrator, and also how each sub-agent is defined, so I can port some decisions to my design;

## Fleet of sub-agents

- [x] Add a fleet mode: Gemini only takes the request, crawls the site and delegates the work to 11 `qwen3:4b-instruct` specialists, one per check (soft 404s, redirects, text mismatches, link purpose, headings, page title, page language, alt text, `axe-core` results...)
- [x] First run on 10 pages of the test site, in about 62 minutes:
  - Links: 16 of 17 problems, with 3 false alarms
  - Accessibility checked by the model: 7 of 11, with 3 false alarms
- [x] Only the specialists with a required impact field gave an impact, so most problems came without one

## Static checks stay static

- [x] Results that a tool already confirms, such as broken links and `axe-core` violations, are now reported as they are, by static checks the orchestrator runs. A model restating a confirmed fact adds cost on the CPU without adding any judgement
- [x] Give the soft-404 specialist its own tools: it lists the working links by the page they lead to, then reads the pages it chooses. On the home page it caught all 4 soft 404s, with no false alarms

## Four agents with skills and tools

- [x] Built a second approach, more aligned with how the Agentic QE framework defines sub-agents: I regrouped the specialists into 4 agents, each owning several skills and choosing its own tools:
  - Link agent: soft 404s, redirects, text mismatches, link purpose
  - Page agent: headings, page title, page language
  - Image agent: alt text
  - axe-review agent: the `axe-core` results that need review
- [x] Each skill is a `SKILL.md` with a `references/examples.md`, which the agent loads when it needs it
- [x] Every fail now needs an impact and a suggested fix
- [x] Agents record their findings as they go, keep the answers of every batch, and skip the skills that an earlier fail makes pointless
- [x] Shorten the prompts: smaller batches, short skill codes, reasons of at most 10 words. The link agent's prompt went from 2,927 to 2,035 words
- [x] qwen often wrote its findings as JSON text instead of calling the tool, so the agents now read the findings from the text as well

## Fleet speed

- [x] Found that the output token cap was never applied: pydantic-ai sends it as `max_completion_tokens`, which Ollama ignores. Fixed
- [x] Overnight full run: stopped after 5.5 hours, unfinished
  - 67% of the time went on 53 long replies with findings
  - Writing slows as the conversation grows: 178 ms per token at 2–4k tokens of context, 547 ms at 8–10k
  - 6 replies hit the 800-token cap. Ollama then returns an error instead of a cut-off reply, which ended that batch
  - A finished run would take about 7–8 hours, against 62 minutes for the first fleet
- [x] The link agent alone took 72 minutes on the home page, against 23 minutes for the 5 one-skill specialists. The cost is in the multi-turn tool loop, where each agent loads skills, looks things up and records answers
- [x] qwen writes the impact inside the suggested fix instead of in its own field, so the impact is now read from the text too

## Link purpose on its own

- [x] Run the link agent with only the link-purpose skill on the home page, to see whether fewer skills per conversation would fix the speed: 47 minutes, 0 of 2 planted problems found and 6 false fails. So the number of skills isn't the cause
- [x] Fix the problems behind that time: answers written twice, refused calls sent again word for word, and lookups the skill doesn't need
  - Submitting takes no arguments, so the findings aren't repeated
  - The impact is required in the schema
  - The agent is offered only the tools of the skills it has loaded
  - Loading a skill is the first step, and returns its examples
  - The skill says that a link's status (404, redirect, login) is another skill's job
- [x] Result: 47 minutes down to 10, with no loops or refused calls. The false fails based on the link's status are gone, leaving 1 false fail. Still 0 of 2 planted problems: "Find out more" and a link whose `aria-label` is just "link"
