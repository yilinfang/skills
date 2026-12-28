# to-tickets

Split a plan too big for one agent into self-contained tracer-bullet tickets under .scratch/<feature-slug>/issues/, one per fresh agent.

## Usage

Settle a plan with an agent, then run `/to-tickets` in the same session, where the plan is the conversation or a plan file it wrote. To split a plan file from elsewhere, run `/to-tickets <path to the plan>`. Give each ticket on the frontier (every ticket whose blockers are all done) to its own fresh agent: `Solve the ticket at <path>`.

## Source

Adapted from [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md). The issue-tracker branch and its setup command are removed; tickets are local files that carry their own context.

- Author: mattpocock
- License: MIT
