# Health Agent — voice meal logging into Notion

In the big calorie apps, voice/AI logging and long-range trend charts are
premium features, and your history lives in their database. This project replaces that with an AI agent workflow:
say what you ate, the agent logs it into Notion, verifies the write, refreshes a
dashboard, and tells you what is left of today's budget.

> "Log 100 grams of fruit yogurt."
> → label values looked up, row written to the Meal Log, linked to today's
> fasting entry, dashboard refreshed, remaining budget reported.

## Why this exists

Logging is the product in every calorie app, and logging is miserable: search a
food database, pick from forty near-identical entries, adjust a serving slider.
The parts that would make it bearable — logging by voice instead of searching,
trends beyond a week, fasting stats — sit behind a paywall.

An agent with write access to a system of record removes the friction and keeps
the data mine.

![Dashboard: today's remaining budget, calories and protein vs target](docs/images/dashboard-today.jpg)

![Dashboard: calorie and protein trends over a custom range](docs/images/dashboard-calories-protein.jpg)

![Dashboard: fasting duration and macro split](docs/images/dashboard-fasting-macros.jpg)

## Quickstart

Set it up in your own Notion in about 20 minutes: [docs/quickstart.md](docs/quickstart.md).
Two databases, one logging contract for your agent, then log by voice or text.

## Real usage

This is not a demo dataset — it is my actual daily logging, started
December 2026 while losing weight from 92 kg toward 72–73 kg. One honest
week, 19–25 December 2026 (holiday week at home, the hardest logging
conditions): every meal and fast logged by voice/text, averaging
~2,236 kcal/day against a 1,900–2,000 target and ~135 g protein/day against
a 120 g goal, with fasts mostly 15h+. Over target on calories, on target on
protein and fasting — and visible as numbers, which is the point. A system
you only use on good weeks is a demo; this one logged Christmas dinner too.

## Architecture

```
chat (voice / text)
  -> AI agent (parse, look up labels, estimate with stated assumptions)
  -> Notion (Meal Log + Fasting & Macro Log — system of record)
  -> dashboard (remaining budget, trends, custom date ranges)
  -> scheduled jobs (daily refresh, monthly CSV backup + rebuild guide)
```

Three layers, deliberately boring:

1. **Data in Notion, in a schema I designed.** Two linked databases
   ([schema](docs/schema.md)). Exportable to CSV anytime; independent of any
   chat session.
2. **The agent does the logging.** Packaged products use label values;
   everything else is estimated from typical values with assumptions written
   into the entry ("assumed no added oil", "dressing ~1 tbsp"). Corrections are
   one message. The agent also handles bookkeeping: creating today's fasting
   row, linking meals to the right day, duplicate checks, and verifying writes
   before reporting totals. See [agent instructions](docs/agent-instructions.md).
3. **A dashboard asked for in plain English.** Today's remaining budget pinned
   on top; calories vs target band, protein vs goal, fasting vs goal, stacked
   macros; 7/30/90-day, all-time and custom from/to views; weekly/monthly
   averaging on long ranges; tap a day to see its meals.

## Design decisions

- **Estimates are labelled, not hidden.** A restaurant meal logged at 800 kcal
  might be 700 or 850 — equally true inside a calorie app, unless you weigh
  everything. The difference: assumptions are recorded in the entry, and exact
  weights/labels are used when given. Same accuracy ceiling, less false
  precision.
- **Verify before reporting.** Totals are only reported after the write is read
  back from Notion. A claimed log that didn't land is worse than no log.
- **Data ownership over convenience.** Rows live in my Notion workspace, in my
  schema. The dashboard code is rebuildable from a spec; losing the agent
  session loses no meal records.
- **Backups are automated.** A monthly job exports both databases to CSV with
  a written rebuild guide ([docs/rebuild-guide.md](docs/rebuild-guide.md)).

## Prerequisites

- An AI agent that can read and write Notion (Muse, Claude, Codex, or similar
  with a Notion connector/MCP)
- A Notion workspace

Free tiers of both are enough for the MVP; paid tiers are an optional extension.

## What this demonstrates

A small, real agent workflow: natural-language input, tool use with writes to a
system of record, verification before reporting, a generated UI on top,
scheduled jobs for refresh and backup, and a human who only makes decisions.
That is the shape of most useful agent deployments — not a chatbot demo, just
friction removed from something done three times a day.

## Status

Write-up: [Calorie apps charge for this. My AI agent does it by voice, into Notion, for free.](https://dev.to/abhinavthapper31/calorie-apps-charge-for-this-my-ai-agent-does-it-by-voice-into-notion-for-free-h1l)

## Roadmap

Meal logging is the first module. The same pattern — Notion database + agent
instructions + dashboard panel — extends to a broader health agent:

- [ ] **Weight tracking** — voice weigh-ins, trend chart with 7-day average,
      closing the loop between intake and outcome
- [ ] **Workout logging** — completion first ("done Push day, 55 min"), then
      sets/reps/weights by voice
- [ ] **Weekly review** — agent summarises adherence across meals, fasts,
      weight and workouts; suggests target adjustments
- [ ] **Sleep & activity sync** — pull from phone health data into Notion
- [ ] **Meal planning** — suggestions and grocery lists from remaining macros
- [ ] **Proactive nudges** — context-aware prompts when protein or steps lag
