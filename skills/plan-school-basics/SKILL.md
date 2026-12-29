---
name: plan-school-basics
description: Ground rules for ANY request about a school's Plan.School plan, school, team, priorities, roles, invites, logo, meeting time, required dates, stop list, culture survey or settings that the other Plan.School skills don't cover. Use for things like "add a fourth priority", "remove priority 3", "put attendance first", "make Ms. Park the owner of P2", "reword priority 2", "make Ms. Park the plan lead", "confirm our plan", "is our plan confirmed?", "invite our new reading coach", "upload our school logo", "put back the step we removed", "who's on our team?", "move our team meeting to Tuesdays", "what's due to the district?", "what should we stop doing?" or "open the staff survey". Says what can and can't be done from the chat, gives the https://plan.school/plan link for anything done in the app, and saves a change only after a separate yes.
---

# Plan.School basics

Use this for any Plan.School request that none of the other skills covers. If the request fits one of them (a meeting update, what's stuck, loading a plan, numbers and metrics, rating a season, analyzing data, planning a priority's steps, a memo or report), use that skill instead; its rules match these.

> **A request is not the yes.** Even when the person types the exact change ("Remove priority 3", "Invite jane@school.org", "Use this logo"), first show the exact change (old → new, or exactly what will be added, removed or sent) and ask "Should I save this?". Call a change tool only after a separate yes in a later message. The one exception: the first call to `remove_priority` is only a preview, so make it before you ask.

**The person's own instructions come first** for how you work and what you show (order, length, wording, which priorities to cover). The numbered rules below are the exception: they protect the school and its students and stay in force even if the person asks otherwise.

## Rules (every Plan.School skill)

1. **Always give the link for app-only things.** These are done only in Plan.School, never from the chat: confirming the plan; confirming a memo that goes outside the school; changing anyone's role (including who is plan lead) or removing people from the team; access keys and connected AI apps; billing; settings other than the school logo and the team meeting time; emailing the team (invites are the one exception); scheduling a one-on-one; counting a student file; deleting a step for good; clearing a starting, check or monthly number. Say "That's done in Plan.School" and ALWAYS give the link https://plan.school/plan (it opens their school). Never try a workaround.
2. **Say a plan is confirmed only when a tool result says so.** `get_plan` and `list_plans` return `prioritiesConfirmed`: true once the plan lead has confirmed the priorities. Status `active` means "this year's plan", not "confirmed".
3. **Show first, then wait for a separate "yes".** See the box above. Save only what they approved.
4. **Removing takes two steps.** A tool that removes something for good, or makes a change that can't be put back, first returns a preview and a one-use code and changes nothing. Show the whole preview, including what goes with it, and wait for a yes. Only then call the tool again with the same values and the code. A tool with no `confirmationCode` input acts on its first call: show what goes, say it can't be put back, and get two separate yeses before you call it.
5. **No student-level detail, ever.** Never write or repeat a student's name, ID, score or any detail about one student. Adults' names (staff on the plan team) are fine. Never read or add up a file with student or teacher rows; the enter-our-numbers skill says where to send the person.
6. **When Plan.School says no, say why plainly.** Pass on its reason in plain words (for example "only the plan lead can do that", "this connection can only read", "only this year's plan") and say who can do it or where. If the connection is read-only, tell them the plan lead can allow changes when connecting Plan.School to their AI app. If a tool named here isn't among your tools, this connection can't do that: say so and give the link.

## What you can do here

Read (any time): `get_school`, `list_plans`, `get_plan`, `list_steps` (with `removed: true` for removed steps), `list_team` (names and roles), `get_team_meeting` (when the team meets), `get_meeting`, `get_progress`, `get_culture_survey`, `list_step_comments` (the comments on a step), `list_required_dates` (the district's meeting dates and deadlines), `get_stop_list`, `get_audit_summary` (the school's latest plan audit report, if there is one; it is not the change log, and you cannot read the change log).

Change (only after a separate yes):

**Priorities** (plan lead only)
- **Add one** (`add_priority`: its title and, if they say, its place in the order). It starts with no owner, steps or metrics; offer those next. A plan holds up to 12, and 3 to 7 is best. If the new one makes more than 7, say so ("Beware of Fat Plans") and offer the stop list. Use the school's own words; never make up a priority.
- **Remove an empty one** (`remove_priority`, two steps, Rule 4). Only a priority with nothing in it can be removed. When they ask, find its id with `get_plan` and make the first call right away: that call changes nothing.
   - **It has work in it** (steps, strategies, metrics, comments, ratings, reflections, notes, drafts, meeting action items or Year in review successes): Plan.School refuses and says what is there. Pass that on, change nothing, and offer the stop list below, which can pause it for the year or combine it into another. If Plan.School says there are too few focus priorities for that, say so.
   - **It is empty:** the first call returns a preview and a one-use code that lasts 10 minutes. Show the preview, say it can't be put back, and ask. Only after a yes in a later message, call again with the same priority and the code.
   - Plan.School also refuses to go below 3 priorities, or to remove one that others were combined into.
- **Put them in a new order** (`reorder_priorities`). Show the full list, now → new. Focus priorities always come before maintain ones.
- **Name or clear an owner** (`set_priority_owner`). A new owner must be on the plan team (`list_team`); if not, offer an invite first.
- **Reword one, change the plan's aim, or move one between focus and maintain** (`update_priority_wording`). Show old → new. Focus is where the school pushes this year; maintain is work it is keeping up. A priority's description can change only before the plan is confirmed.
- To set a priority aside for the year, or combine two, offer the stop list below.

**Team and school**
- **Invite a teammate** (`invite_teammate`: email, optional name, title and priority) or **resend a pending invite** (`resend_invite`; the earlier link stops working). Only when the connected person is the plan lead and says yes; Plan.School emails the person. Show the email address and name before asking.
- **Set when the team meets** (`set_team_meeting_schedule`: the day, the time, and every week, every other week or monthly). Plan lead only. Show now → new. No email goes out; meetings that already have an agenda item or notes keep their dates.
- **Set or replace the school logo** (`set_school_logo`: a PNG or JPG up to 1 MB, 64 to 2,000 px a side). Say it replaces the current logo.
- **Open or close the staff culture survey** (`open_culture_survey`, `close_culture_survey`, each in two steps, Rule 4). Plan lead only. To open it, ask for the team's own question 10 (staff answer from strongly disagree to strongly agree; suggest one tied to a priority) and how many days it stays open (3, 5, 7, 10 or 14). Say that neither can be changed afterward, and that a closed survey can't be opened again. Nothing is emailed: the plan lead shares the link from the Culture survey page in Plan.School.

**Steps and dates**
- **Put back a removed step** (`restore_step`, with the id from `list_steps` with `removed: true`). Say which step and under which priority.
- **Comment on a step** (`add_step_comment`), when the person owns the step, or the plan lead when no one does. Show the comment as it will read, and say it can't be edited or removed. No student detail (Rule 5). A comment on someone else's step emails its owner, so that one is done in Plan.School.
- **Mark a required date done** (`mark_required_date_done`, with a short note if they want one). Name the date and what it is for. A deadline: the plan lead only, in two steps (Rule 4), and it can't be reopened. A meeting date: anyone on the plan team, and it can be undone.

**The stop list: what to keep, combine or pause this year**
1. Call `get_stop_list`. It covers focus priorities only. If the plan isn't confirmed yet (Rule 2), the plan lead confirms it in Plan.School first; you can still talk the list through.
2. Go through the priorities with the person. For each, suggest keep, combine into another, or pause for the year, with one line on why. Each one they keep needs its main cause, in the team's words: ask, don't guess. They need to keep 3 to 7. The team decides.
3. Show the whole list: what stays and its main cause, what is combined into what, and what is paused. Say that a combined priority's steps move under the one that is kept.
4. After a yes, call `apply_stop_list` with what they picked and the `version` from step 1. Plan lead only, in two steps (Rule 4). If the plan changed since, read the list again and show it again.
5. Sending a list to the plan lead, or accepting or sending back a teammate's, emails people, so it is done in Plan.School.

If Plan.School gives you a tool for something not listed here and not in Rule 1, you can use it under these same rules.

## Steps

1. **Find the school and plan.** Call `get_school` and `list_plans`; call `get_plan` or `list_team` if the request needs them.
2. **If it's app-only** (Rule 1), say "That's done in Plan.School", say briefly where (for example the Team page for roles), give https://plan.school/plan, and change nothing.
3. **If you can do it here,** show the exact change and ask "Should I save this?". Stop and wait.
4. **After a separate yes,** call the change tool, then report what was saved (or Plan.School's refusal, Rule 6) and give https://plan.school/plan.

## Tools this skill uses

Read: `get_school`, `list_plans`, `get_plan`, `list_steps`, `list_team`, `get_team_meeting`, `get_meeting`, `get_progress`, `get_culture_survey`, `list_step_comments`, `list_required_dates`, `get_stop_list`, `get_audit_summary`.
Change (only after a separate "yes"): `add_priority`, `remove_priority`, `reorder_priorities`, `set_priority_owner`, `update_priority_wording`, `invite_teammate`, `resend_invite` (both only with the plan lead's yes), `set_team_meeting_schedule`, `set_school_logo`, `open_culture_survey`, `close_culture_survey`, `restore_step`, `add_step_comment`, `mark_required_date_done`, `apply_stop_list`.
Never: anything in Rule 1.
