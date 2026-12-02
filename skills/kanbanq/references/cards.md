# Cards

A card is a task. It has a title, a column, a category, an optional priority, one assignee and content blocks. It also has its own comment thread.

On projects with card numbers, use the number shown on the card, such as `002` or `AA01`, in tools that take a task ID. You can also use `#002`, `KQ-002` or the full `task-…` ID. `find_tasks` also searches by title.

## Creating cards

- Keep titles short and actionable – verb plus noun, such as "Design login page". Eight words at most.
- The title says what the work is. Dates, times, channels, @handles, links and IDs go in the card's first text block, not the title. A scheduled post is "Post the engine switch announcement", with "LinkedIn, Mon 30 Nov, 10:00" in the body, not "LinkedIn Mon 30 Nov 10:00: Switching engines...". If a handle has to be in the title, put it at the end.
- Ask which column if the user didn't say. Use a status column for work starting now and a category column for later. See the **boards** topic.
- Creating multiple cards at once? Use `create_tasks` (up to 25 cards in one atomic call) instead of calling `create_task` in a loop — it is faster, preserves exact order, and avoids board contention.
- Bulk card operations: use `move_tasks`, `update_tasks`, and `delete_tasks` (up to 25 cards each in one atomic transaction), `add_content_blocks` (up to 25 checklist/text blocks on one card), and `add_task_attachments` (up to 15 image/file uploads across cards, with optional `asCover: true`) instead of looping single-card calls.
- Creating a card straight in Done completes it immediately.
- If the user asks for a title-only card, leave the body empty.

## Writing a card

A card says what needs doing. It is not where the documentation lives. Someone glancing at the board should know what the work is and when it is finished, in a few seconds.

- **First block: one plain sentence.** Say what changes for the people using the product, or what someone can do when the task is done. Everyday words, no file names, no codes.
- **Then the steps, as checkboxes.** One action each, short enough to read at a glance. Five to nine is plenty. More than that is usually two cards.
- **At most two short text blocks of context.** Only the constraints or decisions someone needs to do the work. Leave out history and reasoning.
- **Documents are attachments, not text.** Attach a spec, plan or design with `add_task_attachment` (md, pdf, docx and images all work). Do not paste file paths, repository links or long URLs into the body. If a document can only be linked, put the link alone in one block at the end.
- **No progress diary in the body.** Do not start blocks with dates or "Update:". Post progress as a comment with `add_task_comment`, tick the checkbox, or edit the block that changed with `update_content_block`.
- **Edit, don't pile up.** When a card is out of date, rewrite the block that is wrong rather than adding a new paragraph above it.

For example, a card about the project feed could say “Show who changed what in the project feed, and let teammates mention people, link cards and share files in messages.” Then three checkboxes for the steps, and the design file attached.

A card that has grown long is a sign to tidy it: keep the first sentence and the steps, move the rest into an attached document or a comment, and check with the user before deleting anything they wrote.

## Content blocks

A card's body is an ordered list of blocks, up to 100 per card.

- **text** – a paragraph.
- **bullet** – a list item.
- **checkbox** – a to-do item that can be ticked. Use these for checklists and sub-steps.
- **attachments** – images and files. See the **attachments** topic.

Write one idea per block. Blocks can be added when the card is created or later with `add_content_block`. Use `update_content_block` to edit text or tick a checkbox, and `get_task` to find block IDs. Reading several cards:

- To understand a board or decide what to update, call `read_tasks`. It returns every card as short plain text in one call, a whole column or board at once, with nothing drawn on screen. `outline: true` gives one line per card for a quick scan; `blockIDs: true` adds block IDs before editing.
- To show cards to the person, call `get_tasks` once with their numbers. It draws them as one compact grid.
- Use `get_task` for a single card the person wants to see.

## Priority and assignee

- Priorities are LOW, MEDIUM, HIGH and URGENT. They are labels only and don't change a card's position.
- A card has one assignee, who must be a collaborator on the project. Find people with `list_collaborators`. If more than one person could match, ask.

## Comments

- `add_task_comment` posts under the connected person's or agent's name. The comment shows on the card and in the project's shared conversation.
- Mention someone with "@" plus their exact display name, such as "@Jane Doe". Mentioned people and the card's assignee are notified.
- Write comments to be read at a glance. Lead with the outcome in one plain sentence. When there is more, add a few short lines starting "- ": what changed, what is blocked, what happens next. Line breaks and "- " lines show as written on the card and in the project feed.
- Keep code, logs, test output, long technical detail and lists of commits or PRs out of comments. Put them in the card with `update_content_block` or an attachment, and say so in one line.

A dense update:

> Ran the suite after rebasing on v.0.4: 9,914 pass, 3 skipped, the emulator run passed with the jar script since Java 17 is installed here, typecheck shows the same 19 errors as before, PR #140 is up, the paused reason still reads "agents need a paid plan" which is right for Free but wrong for capped accounts so that needs a follow-up, next I will update the release checklist.

The same update, easy to scan:

> Paid plans have no agent limit now, and every test passes.
> - Review: PR #140 is open.
> - Follow-up: the paused reason is wrong for accounts we cap by hand.
> - Next: update the release checklist.
>
> Test numbers are in the card.
- Through the connector, people can only delete their own comments. Posting fails if the workspace owner has turned messages off.

## Deleting

`delete_task` is permanent. Confirm the card's title with the user first.

## Example requests

- "Add a card to fix the cart total, with steps to reproduce, fix and test" – `create_task` with three checkbox blocks.
- "Tick off the test step" – `get_task`, then `update_content_block`.
- "Update the board with what we did this week" – `read_tasks`, then edit, move or comment on the cards that changed.
- "Show me cards 12 to 15" – `get_tasks` with the four numbers.
- "Clean up this card" – `get_task`, then rewrite the first block as one plain sentence, turn steps into checkboxes, and move long notes into an attachment or a comment. Confirm before deleting the user's own text.
- "Give this to Sam and make it urgent" – `list_collaborators`, then `update_task` with `assigneeID` and `priority: "URGENT"`.
- "Ask Jane to review it" – `add_task_comment` mentioning @Jane's display name.
