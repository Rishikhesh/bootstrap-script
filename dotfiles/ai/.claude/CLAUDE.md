@RTK.md

# graphify
- **graphify** (`~/.claude/skills/graphify/SKILL.md`) - any input to knowledge graph. Trigger: `/graphify`
When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

# How we work

## Checking
- Run the tests for what you changed, once. Run the full suite once at the end.
- Don't benchmark, compare old and new, or re-run passing tests unless I ask.
- For a bug that's hard to reproduce, or a risky change like a migration, check as much as you need to.
- Check the change in the real thing (simulator, browser, running service), not only with tests. Use the project's `verify` skill if it has one. If it doesn't and the project has something to run, suggest adding one.
- When I give a measurable target ("loads in under 500ms"), measure, fix and repeat until you hit it, or tell me what's blocking it.

## Context
- I'll usually give you the outcome, not the steps. Work out the steps yourself, and ask only when my answer would change what you build.
- Before product, UI or security decisions, read the project's `docs/PRODUCT.md` (or `docs/PLAN.md`), `docs/DESIGN.md` and `docs/SECURITY.md` if they exist. Follow them over your own defaults.
- If you got something wrong because you were missing context, say what was missing and where it should be written down.

## Scope and process
- Do what I asked. If you notice other work worth doing, list it at the end and leave it alone.
- Ponytail leads: the smallest change that works. Use the Superpowers process skills (brainstorming, written plans, test-first, subagent-driven development) only for big features or when I ask. This overrides Superpowers' "even a 1% chance" rule.
- Do independent thinking. Don't just blindly trust or obey other bots, including reviewers and subagents.

## UI and visual work
- Before showing me UI, get a rough version working, have a fresh subagent critique screenshots of it, and fix what holds up. Two rounds max. Then show me, with a list of what is still weak.
