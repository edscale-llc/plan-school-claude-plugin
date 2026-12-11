---
name: plan-school-basics
description: Ground rules for ANY request about a school's Plan.School plan, school, team, priorities, roles, invites, logo or settings that the other Plan.School skills (after-team-meeting, whats-stuck, load-my-plan, enter-our-numbers, rate-this-season) don't cover. Use for things like "make Ms. Park the plan lead", "remove Mr. Chen from the team", "add a fourth priority", "confirm our plan", "is our plan confirmed?", "invite our new reading coach", "resend her invite", "upload our school logo", "put back the step we removed", "who's on our team?", "when does our team meet?" or "show our plan audit". Says what can and can't be done from the chat, gives the https://plan.school/plan link for anything done in the app, and saves a change only after a separate yes.
---

# Plan.School basics

Use this for any Plan.School request that none of the other five skills covers. If the request fits one of them (a meeting update, what's stuck, loading a plan, entering numbers, rating a season), use that skill instead; its rules match these.

> **A request is not the yes.** Even when the person types the exact change ("Invite jane@school.org", "Use this logo", "Put that step back"), first show the exact change (old → new, or exactly what will be added or sent) and ask "Should I save this?". Call a change tool only after a separate yes in a later message.

**The person's own instructions come first** for how you work and what you show (order, length, wording, which priorities to cover). The numbered rules below are the exception: they protect the school and its students and stay in force even if the person asks otherwise.

## Rules (every Plan.School skill)

1. **Always give the link for app-only things.** These are done only in Plan.School, never from the chat: adding, removing, reordering or confirming priorities; rewording priorities once the plan is confirmed; changing anyone's role (including who is plan lead) or removing people from the team; access keys and connected AI apps; billing; settings other than the school logo; sending the agenda or notes email; turning an action item into a step; removing an agenda item or action item; deleting a step for good; clearing a starting number, goal or check number. Say "That's done in Plan.School" and ALWAYS give the link https://plan.school/plan (it opens their school). Never try a workaround.
2. **Never say a plan is confirmed or not confirmed unless a tool result says so.** `get_plan` and `list_plans` show status `active`, which means "this year's plan", not "confirmed". Only a tool result that states it (for example `load_plan` returning `confirmed: false`, or a refusal saying "Your plan is already confirmed") tells you. If the person asks and no tool says, tell them you can't see that from here and they can check at https://plan.school/plan.
3. **Show first, then wait for a separate "yes".** See the box above. Save only what they approved.
4. **No student-level detail, ever.** Never write or repeat a student's name, ID, score or any detail about one student. Adults' names (staff on the plan team) are fine.
5. **When Plan.School says no, say why plainly.** Pass on its reason in plain words (for example "only the plan lead can do that", "this connection can only read", "only this year's plan") and say who can do it or where. If the connection is read-only, tell them the plan lead can allow changes when connecting Plan.School to their AI app.

## What you can do here

Read (any time): `get_school`, `list_plans`, `get_plan`, `list_steps` (with `removed: true` for removed steps), `list_team` (names and roles), `get_team_meeting` (when the team meets), `get_meeting`, `get_progress`, `get_audit_summary` (the school's latest plan audit report, if there is one; it is not the change log, and you cannot read the change log).

Change (only after a separate yes):
- **Invite a teammate** (`invite_teammate`: email, optional name, title and priority) or **resend a pending invite** (`resend_invite`; the earlier link stops working). Only when the connected person is the plan lead and says yes; Plan.School emails the person. Show the email address and name before asking.
- **Set or replace the school logo** (`set_school_logo`: a PNG or JPG up to 1 MB, 64 to 2,000 px a side). Say it replaces the current logo.
- **Put back a removed step** (`restore_step`, with the id from `list_steps` with `removed: true`). Say which step and under which priority.

## Steps

1. **Find the school and plan.** Call `get_school` and `list_plans`; call `get_plan` or `list_team` if the request needs them.
2. **If it's app-only** (Rule 1), say "That's done in Plan.School", say briefly where (for example the Team page for roles), give https://plan.school/plan, and change nothing.
3. **If you can do it here,** show the exact change and ask "Should I save this?". Stop and wait.
4. **After a separate yes,** call the one change tool, then report what was saved (or Plan.School's refusal, Rule 5) and give https://plan.school/plan.

## Tools this skill uses

Read: `get_school`, `list_plans`, `get_plan`, `list_steps`, `list_team`, `get_team_meeting`, `get_meeting`, `get_progress`, `get_audit_summary`.
Change (only after a separate "yes"): `invite_teammate`, `resend_invite` (both only with the plan lead's yes), `set_school_logo`, `restore_step`.
Never: anything in Rule 1.
