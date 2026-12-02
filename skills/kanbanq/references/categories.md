# Categories

Categories are the columns of the backlog board. Use them as themes for work that is waiting, such as "Bug Fix", "Marketing" or "Frontend". Every project has a General category, which cannot be deleted.

Every card carries a category, even while it sits on the main status board. So a category is both a backlog column and a label. See the **boards** topic.

## Creating categories

- Keep names to one to three words.
- Give each category a colour from the Kanbanq palette and a Phosphor icon that fits its theme. Vary them so the columns are easy to tell apart.
- If you leave colour and icon out, well-known names get preset looks. "Frontend", for example, gets a browser icon. Other names get a random palette colour.
- `update_category` changes the title, colour, icon or description. Only pass what should change.
- Creating multiple categories? Pass `categories` (and optional `statuses`) directly to `create_project` when setting up a new board, or use `create_categories` (up to 15 in one call) on an existing board instead of calling `create_category` repeatedly.

## Recategorising cards

- On a card in a status column, `update_task` with `categoryID` only changes the label.
- On a card in a category column (the "tasks for later" board), `update_task` with `categoryID` also moves it to the new category's column, because there the category is where it sits. Tell the user it will move.
- Moving a card into a category column with `move_task` also sets its category.

## Deleting categories

`delete_category` refuses while any card is in the category's column or carries that category on the main board. Ask the user where those cards should go, then pass that category as `moveTasksTo`: the cards move there and the category is deleted in one step, as the app's Move and delete does. Only `category_ID` changes, so a card on the main board stays where it is and a completed card stays completed. Completed cycle history keeps the old category.

## Column order

`reorder_columns` with the categories view sets the order of the backlog columns. Pass every category column ID in the new order.

## Example requests

- "Set up categories for design, bugs and marketing" – `create_category` three times, with distinct colours and icons.
- "Make the Bug Fix column red with a bug icon" – `update_category` with a red palette colour and the Bug icon.
- "Tag the In Progress login card as marketing" – `update_task` with `categoryID`. It stays in In Progress and only its label changes.
- "We don't need the Ideas category any more": ask where its cards go, confirm, then `delete_category` with `moveTasksTo`.
