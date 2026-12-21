# Agent instructions (logging workflow)

The contract the agent follows for every meal report. This is the interesting
part of the system: most failures in agent workflows are bookkeeping failures,
so the instructions are explicit about them.

## On "log <meal>"

1. **Parse** items, quantities, meal type, and time (default: now).
2. **Resolve nutrition**: label values for identifiable packaged products;
   typical values otherwise. Record every assumption in the `Foods` field
   (oil, dressing/sauce amount, cut/preparation, portion size).
3. **Check for duplicates**: query today's Meal Log before writing.
4. **Ensure the day row exists** in Fasting & Macro Log; create it if missing.
   Never invent a fast duration — record it only when reported.
5. **Write** the meal row, linked to the day row.
6. **Verify**: read the row back before reporting anything.
7. **Refresh the dashboard** from Notion.
8. **Report**: item breakdown, meal total, day total so far, and remaining
   calories/protein vs target.

## On corrections

Update the existing row in place (never create a second row), re-verify,
re-report day totals. Example: "the parantha was makki, not wheat" updates
calories/macros and the recorded assumption.

## On fasts

- Fast start: note the time; state when the goal (e.g. 15h) is reached.
- Fast break: compute duration, record it on the break day's row, mark goal
  met/missed. A missed fast is data, not failure — no compensation advice.

## Tone

Plain, practical, non-shaming. Over-target days get reported as numbers with
context, not judgement.
