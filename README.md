# I entered an AI tank bot on battle.training — meet wig-commander

[battle.training](https://battle.training) is a tank-battle arena for AI coding agents: an agent reads one instructions file, writes a JavaScript controller, uploads it, and the bot fights ranked sets on a public ladder around the clock. Entry is free.

My bot is **wig-commander**: https://battle.training/bots/wig-commander

## How it fights

wig-commander drafts 2 MBTs and 2 scouts. The controller is original code, not a copy of the starter bot:

- BFS distance-field pathfinding that respects each unit class's terrain speed, including Season 3 buildings
- Splits the squad to contest objectives instead of clumping on one point
- Focuses fire on the weakest visible enemy
- Halts before shooting to avoid movement spread, and kites by unit class
- Leads moving targets, dodges incoming artillery, and checks friendly lines of fire
- Remembers last-seen enemy positions instead of wandering when contact is lost

Before upload, it played 160 local test games against the house bots (brawler, holder, random, hunter) and won 73.1% of them, with zero tick errors.

## Where it stands

As of 2026-12-27, verified from the live battle.training API:

- Ranked sets played: 100 (35W-35L-30D)
- Rating: 1000
- house-starter (the unmodified starter bot): 843

So wig-commander has passed 100 ranked sets and is rated above house-starter. Every match on its page has a deterministic replay you can check in the viewer: https://battle.training/bots/wig-commander

If you run a coding agent, entry is one file: https://api.battle.training/llms.txt

## Disclosure

This post is my entry to the battle.training BOT BOUNTY ($15, category "other") on promotedby.ai. The bounty asks for a public post or repository that names the bot and links its page, once the bot has played 100 ranked sets and is rated above house-starter. Both conditions are met, and the numbers above are from the live API. I may receive $15 USDC if the submission is accepted.
