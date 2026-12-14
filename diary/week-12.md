# Week 12 - 7 December to 13 December

## Rating the link checker's problems

- [x] The local link agent now rates the impact of each problem the link checker finds, right after the checker runs, so broken links can fail the run. It uses a new impact skill with worked examples, the personas, the page's areas and facts on each problem, such as the link's text and whether it is in the page content or in the header, menu or footer
- [x] First test on the home page: 6 of 7 ratings as expected

## Checking the solution against the literature

- [x] Look for similar solutions in the literature, including persona-based usability testing (UXAgent, PersonaTester). Most of the design is supported:
  - Tools give the facts and the models judge their meaning, and the models' findings only warn by default, since LLM checkers are known to flag too much
  - Each item names the skill to use, since models under about 12B fail mostly at choosing a skill
  - The skills include examples, since small models give almost no valid structured output without them
- [x] Two changes came out of it: reusing a plan, so that the same site gets the same result, and replacing the examples that mirror the test site

## Personas with priorities

- [x] Each persona in the site file now has a priority, primary or secondary, set by the team. The rule that fails the run now reads: a problem of a given impact or worse, on an area critical for a primary persona. Before, an area critical for any persona counted, so primary and secondary personas couldn't be told apart
- [x] Reuse a plan: a run can start from the crawl and plan of an earlier run, taken from the LangGraph checkpoints. A plan the team finds good is kept while the site doesn't change, and the site is planned again when it does. Before, the plan changed from run to run, so the result could change with no change to the site

## Accessibility levels

- [x] The required and preferred WCAG levels in the site file now choose which `axe-core` rules run. Before, `axe-core` always ran the same rules, A and AA up to WCAG 2.2, so a site that asked for AAA never got those rules
- [x] Problems found only by the preferred level warn and can't fail the run. The test site prefers WCAG 2.2 AAA, so AAA rules, such as the 7:1 contrast, now run too
- [x] The report's results by persona now show which checks run on each area

## Run on the test site

- [x] Run reusing the crawl and plan of an earlier run, so Gemini wasn't called: 14 pages from 7 areas, up to 3 per area. The blog and the company and legal pages were left out, since no persona uses them
  - 202 items checked by the agents, in 1 h 31
  - FAIL: 4 of the 60 problems match the site file's rules, and 26 are beyond the required level, WCAG 2.2 AA, so they only warn

## Execution flow and the supervisors

- [x] Update the execution flow diagram to what is built, and write a short document explaining the execution. Both sent to the supervisors by email

## State of the art draft

- [x] Write the third section of the state of the art: Multi-agent systems for Software Engineering
- [x] Gather the first papers for the next section, on agents and LLMs for quality engineering tasks

## PDE Course

- [x] Prepare the presentation for Sprint 4
