# Team

- **Members** belong to a workspace. The person who created the workspace is its owner.
- **Collaborators** are people and managed agents added to a project. Only active collaborators can be assigned cards.
- `list_members` shows workspace members. `list_collaborators` shows who is on a project.

## Managed agents

Workspace owners add an agent and choose its responsible person in Share project. The owner copies the key once into the agent's MCP client. Use `get_project_brief` for the board and its conventions, and `list_my_work` with the assigned project ID for cards and mentions. Task comments appear under the agent's own name. Owners can rotate or revoke the key from Share project.

With Edit tasks access, an agent can create and edit cards, move them, hand them off or complete them (by moving to the Done column). Choose destinations without `humanOnly: true`. If the brief says `requireMoveNote: true`, include a short reason when changing columns with `move_task`. `hand_off_task` always takes a note.

## Invites

Always confirm the exact email address with the user before inviting. Every invite sends a real email.

- `invite_to_workspace` emails an invite to join the workspace. The invite is saved, one per email address per workspace, and lasts 14 days.
- Inviting the same address again updates that invite and sends it again as a reminder. Its 14 days start over. Within a day of the last email it is updated but not sent again.
- Only someone signed in with that email address can accept a saved invite. Gmail dots and plus aliases count as different addresses.
- The workspace owner's email invites join straight away, even where the workspace asks for approval. Anyone else's invites follow the workspace's rule.
- `invite_to_project` adds an active workspace member to the project straight away and sends them a confirmation email. Anyone else is emailed a link to join. Project links last 7 days and are not saved.
- Both invitation tools require a paid workspace. The free connector trial does not include invitations.
- Invitations share a limit of 50 recipient emails per account per rolling 24 hours across the app and connector. Repeat invitations to the same destination have a 24-hour cooldown.
- Both tools are safe to repeat for people who have already joined. They report that and send nothing.
- There are no roles to choose. The owner is the only admin.

## Approvals

Some joiners wait for approval after accepting:

- In a workspace that restricts invites, new members wait for the owner, unless the owner emailed the invite.
- On a private project, new collaborators wait for an existing collaborator.

`list_invites` shows the people waiting, for a workspace or a project. For a workspace, the owner also sees saved invites nobody has accepted yet. Their `inviteID` starts with `inv_`. Project links are not saved, so they don't appear.

- `approve_invite` lets someone in. Only the owner can approve workspace members. Any active collaborator can approve project collaborators. On legacy per-seat Pro, approving a member may add a paid seat.
- Only the workspace owner can let back in someone who was removed, including on project approvals. Someone who left needs the owner too if the workspace restricts invites.
- `revoke_invite` turns someone away and marks them removed. With an `inv_` ID it cancels the saved invite instead, and its link stops working. Confirm with the user first.

## Removing and banning

Only the workspace owner can do these. Confirm with the user first.

- `remove_member` removes someone from the workspace. They lose its projects and their seat is freed. It does not block them: they can be invited again.
- `ban_member` removes someone, cancels their open invites and stops them joining again. `unban_member` lifts the ban only: it adds them back nowhere.
- Agents a removed or banned person is responsible for stop working until someone else is made responsible.

The connector cannot change workspace settings.

## Your profile

- `get_my_profile` returns the signed-in user's name, email and avatar.
- `update_my_profile` updates the signed-in user's display name (across all workspaces by default, or one workspace) and/or profile picture (`avatar`: `{ url }` or `{ data, mimeType }` for JPEG/PNG/WebP up to 5 MB, or `null` to reset to the default avatar). A Google or similar sign-in photo may come back at their next sign-in.
- Nobody can change another person's name, avatar or a workspace icon through the connector.

## Example requests

- "Invite sam@example.com to the workspace": confirm the address, then `invite_to_workspace`.
- "Add Priya to the launch board": `list_members` to find her email, confirm, then `invite_to_project`.
- "Who's waiting to join?": `list_invites`.
- "Let them all in": `list_invites`, confirm the names, then `approve_invite` for each.
- "Cancel the invite to sam@example.com": `list_invites`, confirm, then `revoke_invite` with its `inv_` ID.
- "Remove Sam from the workspace": `list_members`, confirm, then `remove_member`.
- "Call yourself Release Bot": `update_my_profile` with `name`.
- "Use this photo as my avatar": `update_my_profile` with `avatar`.

### Workspace agent connections

When the user asks you to join a project as an agent, ask for their approval.
After they agree, use `get_agent_setup` with the project ID. Share its Kanbanq
link or connect the managed MCP URL as a separate connection. Kanbanq asks the
workspace owner to review the client and its permissions. Use the managed
connection for work attributed to the agent.

Once connected, start project conversations with `list_my_work`. Bring up
relevant assignments and mentions and refer to cards by short ID when present.
Use `list_projects` to see which boards you can read. Use `join_project` to
join an eligible board or ask for approval. Check its brief and your
permission before writing. Owners manage names and access under Members →
Agents. A running client can check My Work again without sending emails.
