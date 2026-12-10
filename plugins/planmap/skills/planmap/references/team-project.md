# Workflow: organise a team project

The user wants a plan that several people work on: a launch, an onboarding path, a shared
roadmap.

## Steps

1. **Find out where it lives.** Ask whether it is the user's own plan shared with a few people,
   or an organization's plan. Look for `organization_list` to see the organizations they belong
   to.
2. **Check the key you have.** A personal key lists the user's personal plans; organization
   plans are listed with an **organization key** (see "Organization plans" below). If tools
   answer `Forbidden` or `Unauthorized` while others work, you may have the wrong kind of key:
   say so plainly.
3. **Build or extend the plan** with `references/plan-a-goal.md`. New plans made over MCP are
   personal; an organization plan is created in the PlanMap app first. For a team, also:
   - name each goal so anyone can tell when it is done;
   - give goals complete-by dates where there are deadlines (`completeBy`, `YYYY-MM-DD`);
   - put shared material on the plan or goal as resources (look for `resource_add`);
   - make a large workstream a Linked plan of its own.
4. **Share it** only as the user asks; see the two cases below.
5. **Report back** with the plan's links (`public_urls_get`) and who has access now.

## A personal plan shared with people

- Read who has access (look for `plan_members_list` and `plan_access_get`).
- To add someone, create an **invite link** (look for `plan_invite_create`) with a role:
  **View** (reads the plan and its shared progress), **Progress** (also completes goals on the
  shared progress) or **Admin** (also edits the plan and manages people and access). Each link
  works once, for 14 days. Give the link to the user to send; you cannot email it.
- To change who can open the plan at all (Private, LinkOnly, Public, a link password), look for
  `plan_access_set`. This changes what strangers can see: confirm the exact setting first.
- Changing a role or removing someone (`plan_member_update`, `plan_member_remove`) needs the
  user's explicit request.

## Organization plans

- An organization's **members, roles (Admin, Creator, Member), guests and invitations** are
  managed in the PlanMap app, not over MCP.
- **Creating** an organization plan happens in the PlanMap app (the one exception over MCP is a
  plan generated from a GitHub repository, which takes an organization id). Ask the user to
  create it in the app, then work on it.
- An organization Admin or Creator can create an **organization key** in the organization's
  admin settings (Organization API keys). It is sent in the `X-Organization-API-Key` header
  instead of `X-API-Key`, so it needs its own MCP server entry (see the setup guide:
  https://planmap.com/agents/setup.md). Never ask for it in the chat.
- With an organization key you can list the organization's plans and read and edit them: plan
  settings, goals, the route and goal order. You cannot create or delete plans, manage groups,
  read anyone's progress, comment, use files or notes, change sharing or members, or use Trash,
  archive, search or activity.
- With a personal key, an Admin or Creator of the organization can read and edit an
  organization plan by its id (it never shows in the personal plan lists).
- Organization plans keep the organization's sharing; the personal sharing and invite tools
  refuse them.
- Deleting an organization plan moves it to the organization's Trash for 30 days (restored in
  the app); organization keys cannot delete plans. Confirm first.

## Confirm with the user

- Whether the plan is personal or belongs to an organization, before creating anything.
- Every sharing change, invite, role change or removal, with the names and roles involved.
- Comments that will notify other people.
