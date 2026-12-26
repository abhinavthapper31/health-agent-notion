# Quickstart — set this up in your own Notion

About 20 minutes. You need a Notion workspace and an AI agent that can read
and write Notion (any agent with a Notion connector or MCP server).

## 1. Create the two databases

Create them exactly as in [schema.md](schema.md):

- **Meal Log** — one row per meal
- **Fasting & Macro Log** — one row per day, with rollups from Meal Log

Link them with the `Day` relation on Meal Log. Sample rows you can import to
check the shape: [`samples/meal-log-sample.csv`](../samples/meal-log-sample.csv)
and [`samples/fasting-macro-log-sample.csv`](../samples/fasting-macro-log-sample.csv).

## 2. Give your agent the logging contract

Paste [agent-instructions.md](agent-instructions.md) into your agent's
standing instructions, and set your own targets in place of the examples
(calories, protein, fast length). The contract is the product: duplicate
checks, day-row creation, assumptions recorded on every estimate, and
read-back verification before any total is reported.

## 3. Log your first meal

Say or type what you ate, with quantities where you know them:

> "Log 350g chicken tikka, 1 katori dal, 1 roti."

You should get back the item breakdown, the meal total, today's total, and
what is left of your calorie and protein budget. Correct it in plain words
("the roti was makki, not wheat") — the row updates in place.

## 4. Track fasts the same way

> "Start my fast." / "Broke my fast at 3pm."

The agent records the duration on the break day's row and marks the goal
met or missed. Missed is data, not failure.

## 5. Dashboard and backups (optional)

The dashboard is a generated view over the two databases: remaining budget
on top, calories vs target band, protein vs goal, fasting vs goal, 7/30/90-day
and custom ranges. [rebuild-guide.md](rebuild-guide.md) describes how to
regenerate it from a spec, and the monthly CSV export that keeps your data
yours even if you drop the agent entirely.

## Honest limits

- Estimates are estimates. Packaged food uses label values; restaurant and
  home food uses typical values with the assumptions written into the entry.
  Same accuracy ceiling as a calorie app, less false precision.
- The agent can still misparse a meal. The duplicate check, read-back
  verification, and one-message corrections exist because of that.
