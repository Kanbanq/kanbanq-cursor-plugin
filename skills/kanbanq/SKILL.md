---
name: kanbanq
description: "How Kanbanq works – the status and backlog boards, cycles, cards, attachments and covers, categories, backgrounds and team invites. Use when reading or changing someone's Kanbanq workspaces, projects or tasks."
---

# Kanbanq

## Before you start

The tools named in this guide come from Kanbanq's connector (an MCP server). When those tools are available, such as `list_workspaces`, use them. The connector also has `get_kanbanq_guide`, which returns any detailed topic guide on demand.

If the tools are not available, ask the user to add the Kanbanq connector: https://mcp.kanbanq.app/mcp

Kanbanq is a kanban app. Workspaces hold projects and the people who work on them. Each project is a board of task cards.

Topics:

- **boards** – the main status board and the backlog category board, and moving cards between them.
- **cycles** – time-boxed cycles, and how completing one clears the Done column.
- **cards** – titles, checklists and other content blocks, priorities, assignees and comments.
- **attachments** – files and images on cards, and how the card cover works.
- **categories** – categories as backlog themes, with their colours and icons.
- **backgrounds** – project backgrounds: colours, gradients and Unsplash photos.
- **team** – members, collaborators, invites, approvals and your own profile.

## Good to know

- With a person's connection, making changes needs a paid workspace or an active seven-day connector trial. Start with `list_workspaces`, then `list_projects` and `get_board_layout`.
- With a managed agent key, use the project ID in the connection instructions. Start with `get_project_brief` and `list_my_work` for assignments, mentions and follow-ups. The owner chooses what the key can do in that project. Use the tools available to this connection.
- Ask instead of guessing when a column, person or title is unclear.
- Confirm before anything that cannot be undone, such as deleting a task, completing a cycle or sending an invite.

## Core workflow

- **Two boards per project:** **Status columns** (To Do, In Progress, Done, plus custom stages) are work happening now; **Category columns** (General, Bug Fix, Art, etc.) are the **Later** backlog board. Never create a status column named "Backlog" or "Later".
- **Start fast:** For a person's connection, call `list_workspaces` → `list_projects` → `get_board_layout` (or `get_project_brief`). For a managed agent, start with `get_project_brief` and `list_my_work`.
- **Prefer atomic bulk calls:** Pass `categories` and `statuses` directly to `create_project` when setting up a new board. Use `create_tasks`, `move_tasks`, `update_tasks`, `create_categories`, `add_content_blocks`, and `add_task_attachments` (supports `asCover: true`) for 1 or many items in a single call instead of looping.
- **Keep cards crisp:** Verb + noun titles (≤80 chars), plain-language outcome first in content blocks, progress updates in `add_task_comment`.

## Confirmation guards (always confirm with the user first)

Never execute irreversible, high-impact, or external actions without explicit user confirmation first:

- **`delete_tasks`**: Permanently deletes cards and sweeps their attachment files. State the exact count and card titles and get confirmation first.
- **`delete_content_block`** / **`delete_task_comment`**: Cannot be undone. Confirm before removing meaningful content or a comment.
- **`delete_category`** / **`delete_status`** / **`delete_project_folder`**: Confirm before removing columns or folders. For non-empty categories, ask which category cards should move to (`moveTasksTo`).
- **`archive_project`**: Hides the project from the workspace (soft delete). Confirm before archiving.
- **`complete_cycle`**: Archives **every** card in the Done column, clears Done, and starts the next cycle. Tell the user the exact Done card count (from `get_board_layout`) and get an explicit yes before calling.
- **`invite_to_workspace`** / **`invite_to_project`**: Sends a real email that cannot be taken back. Confirm the exact email address(es) with the user first.
- **`revoke_invite`**: Declines someone waiting for approval (marking them removed) or cancels a saved `inv_...` email invite so its link stops working. Confirm with the user first.
- **`remove_member`**: Workspace owner only. Removes someone from a Space or the whole Workspace, transfers boards they created to the Space owner, cancels open invites when removed everywhere, and stops agents they are responsible for. Confirm the person and scope with the user first.
- **`ban_member`** / **`unban_member`**: Workspace owner only. `ban_member` removes someone from the entire Workspace, cancels their open invites, and blocks them from rejoining until `unban_member` lifts the block. Confirm with the user first.

## Detailed topic guides

Read the relevant reference file (or call `get_kanbanq_guide` with the topic name) when you need full rules and examples:

- [references/boards.md](references/boards.md) – Main status board vs Later (category) board, moving cards, column order, and project setup
- [references/cycles.md](references/cycles.md) – Active vs completed cycles, completing a cycle to clear Done, and summaries
- [references/cards.md](references/cards.md) – Card titles, checklists/content blocks, priorities, assignees, comments, and bulk task operations
- [references/attachments.md](references/attachments.md) – Uploading images/files to cards or Project Files, covers, supported file types, and limits
- [references/categories.md](references/categories.md) – Category columns, palette colours, Phosphor icons, re-tagging, and Move & delete
- [references/backgrounds.md](references/backgrounds.md) – Solid colours, linear/mesh gradients, Unsplash search, and custom uploaded WebP backgrounds
- [references/team.md](references/team.md) – Workspace members, project collaborators, email invites, approvals, removal/banning, and profiles
