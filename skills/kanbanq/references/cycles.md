# Cycles

A cycle is a time-boxed stretch of work, like a sprint. A project has at most one active cycle at a time. New projects start with a 7-day cycle called "My First Cycle".

## Completing a cycle clears Done

Completing the active cycle is how the Done column gets cleared. `complete_cycle` does all of this in one step, exactly like the complete button in the app:

1. Marks the cycle as completed and records a snapshot of the board.
2. Archives every card in the Done column and empties it.
3. Starts the next cycle straight away, with the same length, named "Unnamed cycle".

There is no separate tool for clearing Done. Before you complete a cycle, tell the user how many done cards will be archived and wait for a clear yes. Afterwards, offer to rename the new cycle with `update_cycle`.

## Starting a cycle

`start_cycle` needs a planned end date. The start date defaults to now. It only works when no other cycle is active. Keep titles short, such as "Sprint 12" or "July polish week".

## History and summaries

- `list_cycles` lists active and completed cycles with their dates.
- `get_cycle` on the active cycle shows how much of the board is done: cards in Done against every card on the board, split by category and by person, and the day the cycle is on. It gives no end date, because a cycle can be completed at any time.
- `get_cycle` on a completed cycle shows what it finished: the counts, the overall summary, and each category with its own summary and the cards it closed.
- Summaries are written by the Kanbanq app when someone opens the completed cycle there. Straight after completing a cycle through the connector they are empty. If the cycle was still "Unnamed cycle", the app gives it a generated title at that point too.
- When the assistant is off for the Space, there are no summaries and no generated title.
- Archived cards stay readable. Use `list_tasks` with status ARCHIVED, or ALL.

## Example requests

- "Wrap up this sprint" – `get_board_layout` to count done cards, confirm with the user, then `complete_cycle`.
- "Call the new cycle Launch week" – `update_cycle`.
- "What did we finish last cycle?" – `list_cycles`, then `get_cycle` or `list_tasks` with ARCHIVED.
- "Start a two-week cycle" – `start_cycle` with an end date two weeks out, once no cycle is active.
