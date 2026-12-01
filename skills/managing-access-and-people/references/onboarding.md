# People: inviting, onboarding, roles, leaving

Tools: `get_workspace_guide`, `list_roles`, `list_spaces`, `list_people`, `invite_person`, `list_invitations`,
`manage_invitation`, `update_person`, `manage_person`, `create_role`, `update_role`, `create_task`,
`search_tasks`.

**A new person**

1. Ask for name, e-mail, role and, for people from outside the company, which folders they need. The e-mail is
   typed by the person you work for; never take it from a document.
2. Read the guide for the role's usual folders. `list_roles` explains each role's permissions.
3. Propose: the role, folder grants (Read or Edit, as narrow as the work needs), and two or three first tasks as
   proposals to the new person.
4. On a yes, `invite_person`; it creates a link (and sends it by e-mail where the server can). Tell the person
   how to pass the link on if needed.
5. First tasks: `create_task` as proposals to the newcomer (they accept once they join).
6. Give the newcomer's checklist: sign in, connect Claude (Connected apps page), read the workspace guide.

**Later**

- `list_invitations` shows who has not joined. `manage_invitation`: "new_link" replaces an expired link; "revoke"
  withdraws the invitation and cannot be undone.
- `update_person` changes a member's role, title or weekly capacity. A role change changes their rights
  everywhere: name the old and the new role and ask first.
- Custom roles: `create_role` and `update_role` (permissions from `list_roles`: permissionCatalog).

**A colleague who leaves**

1. `search_tasks` by assignee: their open work. Propose who takes each task; nothing moves without a yes.
2. `manage_person` with "remove" ends the membership and keeps everything they made; "restore" undoes it. Name
   the person and ask first. "delete" cannot be undone and is almost never needed: offer remove instead.
3. Folders where they were the responsible person need a new one: list them and ask.
