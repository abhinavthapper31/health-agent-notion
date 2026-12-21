# Rebuild guide

If the agent session, dashboard, or vendor disappears, the system rebuilds from
this spec plus the Notion data. Losing the code loses no meal records.

## Layers and durability

| Layer | Lives in | Survives |
|---|---|---|
| Meal/fasting data | Notion workspace | Agent/session/vendor loss |
| Dashboard code | Agent-hosted space | Nothing — rebuildable from spec |
| Logging workflow | Agent instructions | Re-creatable from docs/agent-instructions.md |
| Backups | Monthly CSV export + this guide | Notion account loss (restore from CSV) |

## Rebuild steps

1. Create the two Notion databases per docs/schema.md (or restore rows from the
   latest CSV backup).
2. Connect an agent with Notion read/write access; give it
   docs/agent-instructions.md and your targets.
3. Regenerate the dashboard from the feature spec: remaining budget pinned,
   calories vs band, protein vs goal, fasting vs goal, stacked macros,
   7/30/90-day + all-time + custom range views, weekly/monthly averaging on
   long ranges, per-day meal drill-down linked to Notion pages.
4. Schedule: daily dashboard refresh; monthly CSV backup of both databases.

## Volume

~3 meals + 1 fasting row/day ≈ 1,460 rows/year. A decade ≈ 15k rows — no
practical issue for Notion or CSV restore.
