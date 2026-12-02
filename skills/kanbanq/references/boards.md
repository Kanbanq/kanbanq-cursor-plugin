# Boards

Every project has two boards that share one pool of task cards. Each card sits on exactly one of them.

- **Main board – "working on now".** Its columns are statuses: To Do, In Progress and Done, plus any custom statuses such as "In review".
- **Backlog board – "tasks for later".** Its columns are categories: General plus custom ones such as "Bug Fix" or "Marketing". Cards here have not entered the workflow yet.

## Moving between the boards

Moving a card between the boards is how work starts and stops.

- "Pick it up", "start on it" or "work on this now" – move it to a status column, usually To Do.
- "Park it", "for later", "backlog it" or "someday" – move it to a category column. Choose a fitting category or General.
- Never create a status called "Backlog", "Later" or "Ideas". The backlog already exists as the category board.

Every card also carries a category as a label, even on the main board. When you create a card in a status column, pass a fitting category or it falls into General. Moving a card into a category column changes its category.

## The Done column

- Moving a card into Done completes it. If nobody was assigned, the person who moved it becomes the assignee.
- Moving a card out of Done makes it active again.
- Done is cleared by completing the cycle, which archives its cards. See the **cycles** topic.

## Columns and order

- Call `get_board_layout` first. It returns every column ID and the order of cards in each column.
- `move_task` moves one card, optionally to a position. `reorder_tasks` re-sequences a whole column, for example sorting a backlog by priority. `reorder_columns` reorders the columns themselves.
- Custom statuses can be added, renamed and deleted. To Do, In Progress and Done cannot be deleted, and nor can a status that still holds cards.

## New projects

`create_project` sets up a General category, the three system statuses and a 7-day "My First Cycle". Give it a background that suits the project – see the **backgrounds** topic.

## Example requests

- "Park the checkout bug for later" – `move_task` to the Bug Fix category column, or General.
- "Let's start on the onboarding emails" – `move_task` to To Do.
- "Add a Review column after In Progress" – `create_status` with a position.
- "Sort the backlog by priority" – `list_tasks`, then `reorder_tasks` on that category column.
