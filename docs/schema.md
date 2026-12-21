# Notion schema

Two linked databases. No proprietary format — plain Notion properties, so the
data exports cleanly to CSV/Markdown at any time.

## Meal Log (one row per meal)

| Property | Type | Notes |
|---|---|---|
| Meal | Title | e.g. "Lunch: chicken and rice" |
| Meal type | Select | Post-gym meal / Lunch / Snack / Dinner / Other |
| Date | Date (with time) | When eaten |
| Calories | Number | kcal |
| Protein g | Number | |
| Carbs g | Number | |
| Fat g | Number | |
| Foods | Text | Items + estimation assumptions, e.g. "assumed no added oil" |
| Day | Relation | -> Fasting & Macro Log row for that date |

## Fasting & Macro Log (one row per day)

| Property | Type | Notes |
|---|---|---|
| Day | Title | e.g. "Mon 21 Dec 2026" |
| Date | Date | |
| Fast hours | Number | Duration of the fast ending that day |
| Fast goal met | Checkbox | vs personal goal (e.g. 15h) |
| Calories / Protein / Carbs / Fat | Rollups | Summed from linked meals |

## Targets (personal, configurable)

Example: 1,900-2,000 kcal/day, 120 g protein, 15 h fast. Targets live in the
agent instructions and dashboard config, not hardcoded in the data.
