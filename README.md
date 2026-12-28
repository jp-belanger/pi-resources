# pi-resources

A personal Pi package with extensions, skills, and prompt templates.
Extensions add tools and terminal features. Skills guide the model's work.
Prompt templates define reusable tasks.

## Extensions

The extension documents contain requirements, usage instructions, and limits.

| Extension | Purpose | Source |
| --- | --- | --- |
| [Subagent](extensions/subagent/README.md) | Runs persistent Pi workers in parallel through tmux. | [`subagent.ts`](extensions/subagent.ts) |
| [tmux agent status](extensions/tmux-agent-status.ts) | Reports agent state to tmux and sends terminal bell notifications. | [`tmux-agent-status.ts`](extensions/tmux-agent-status.ts) |

## Skills

Each skill file defines its scope and instructions.

| Skill | Purpose |
| --- | --- |
| [engineering](skills/engineering/SKILL.md) | Guides software design, implementation, and verification. |
| [gardening](skills/gardening/SKILL.md) | Finds and fixes the highest-leverage design flaw, duplication, or complexity in a codebase. |
| [show-me](skills/show-me/SKILL.md) | Explains topics with diagrams, code examples, and HTML documents. |

## Prompt templates

| Template | Purpose |
| --- | --- |
| [/commit](prompts/commit.md) | Creates a Git commit for selected changes without pushing. |
| [/discuss](prompts/discuss.md) | Turns an idea into a plan without implementation. |
| [/make-pr](prompts/make-pr.md) | Opens a GitHub PR with `gh`, using a show-me style visual description. |
| [/say-again](prompts/say-again.md) | Restates the last response in plain language. |
| [/simplify](prompts/simplify.md) | Simplifies a diff so it results in net less code. |
