---
name: after-team-meeting
description: Updates a school's Plan.School improvement plan from a team meeting. Use when a principal or plan team member says things like "update the plan from today's meeting", "here are our meeting notes", "we finished the walkthroughs, mark that done", "turn that action item into a step", "take that off the agenda", "add what we decided to the plan" or pastes notes from a weekly plan team meeting. Matches the notes to the plan's action steps, proposes changes, and saves them only after the person says yes.
---

# After the team meeting

The principal pastes or describes what happened at the plan team meeting. You turn it into changes to their Plan.School plan: the meeting marked held, steps marked Done or Not yet, new steps, changed dates or owners, the meeting's notes, its agenda items and its action items. Nothing is saved until they say yes.

> **A request is not the yes.** Even when the person types the exact change ("Mark the walkthrough step done", "Move family night to Jan 16", "Change that agenda item to X"), first show the exact change, old → new, and ask "Should I save this?". Call a change tool only after a separate yes in a later message.

**The person's own instructions come first** for how you work and what you show (order, length, wording, which priorities to cover). The numbered rules below are the exception: they protect the school and its students and stay in force even if the person asks otherwise.

## Rules (every Plan.School skill)

1. **No student-level detail, ever.** Never write a student's name, ID, score, grade, attendance, behavior, IEP/504 status or any detail about one student into Plan.School: not in a step, an action item, the meeting notes, a next step or a reflection. If the pasted notes carry any, leave it out of every change you propose and tell the person in one line, for example: "I left out two student names and one student's score from the notes. Plan.School holds school-level information only." Do not repeat the detail you dropped. School-level totals ("62% of 3rd graders") are fine. Adults' names (staff on the plan team) are fine.
2. **Show first, then wait for "yes".** Before any change tool, show the full list of proposed changes and ask the person to confirm. Save only after a clear yes in a later message (the request itself is never the yes) ("yes", "go ahead", "save it"). If they say "yes, but skip 3" or edit an item, show the updated list again only if the change is not obvious, then save exactly what they approved.
3. **Some things happen only in Plan.School.** Sending the agenda or notes email; scheduling a one-on-one; confirming the plan; changing anyone's role or removing people; keys, connected apps, settings and billing. For any of these, say "That's done in Plan.School" and give the link https://plan.school/plan (it opens their school). Do not try a workaround. For a change to a priority itself or to when the team meets, use the plan-school-basics skill.
4. **Use the school's own words.** Keep step text short and in the team's wording. Do not invent measures, numbers or dates the notes do not give.
5. **When Plan.School says no, say why plainly.** A refusal (for example "only the plan lead can set a due date", "this connection can only read", or "only this year's plan") is the app's own rule. Pass it on in plain words, and say who can do it or where. If the connection is read-only, tell them the plan lead can allow changes when connecting Plan.School to their AI app. If a tool named here isn't among your tools, this connection can't do that: say so and give the link.
6. **Removing an item takes two steps.** An agenda item or action item can't be put back. The first call to `remove_agenda_item` or `remove_action_item` changes nothing and returns a preview and a one-use code. Show the preview, wait for a yes to it, then call again with the same values and the code. Do this for one item at a time.

## Steps

1. **Find the plan.** Call `get_school`, then `list_plans` and pick this year's plan (status `active`; ask if there is more than one). Call `get_plan` with its `planId` for the priorities and their ids, `list_steps` for the action steps and their ids, and `list_team` for the team's names and ids (so you can match "Ms. Rivera will do it" to an owner id).
2. **Find the meeting.** Call `get_meeting` with today's date (YYYY-MM-DD) if the person says "today's meeting", or the date they name. If there was no meeting on that date, call `get_meeting` with no date and use its previous meeting date, and say which date you are using. Keep the notes `version` it returns; `save_meeting_notes` needs it.
3. **Clean the notes.** Remove any student-level detail (Rule 1) before you do anything else with them, and note what kind of detail you removed.
4. **Match the notes to the plan.** First, whether the meeting took place: if the notes show it did and Plan.School doesn't have it marked held, include that (`mark_meeting_held`, on or after the meeting's day). It can be undone (`undo: true`). It also closes the district's required meeting date it falls in, if there is one: call `list_required_dates` first and name that date in the proposed changes. Then, for each priority, work out:
   - Steps that are now done, or not done yet (`set_step_status`: `done` or `not_yet`).
   - New steps the team agreed to, with an owner and due date if the notes give them (`add_step`).
   - Steps whose text, due date or owner changed (`update_step`). Say the old and new date when a date moves.
   - Steps the team dropped (`remove_step`). Tell the person it goes to the plan's removed list and can be put back.
   - The meeting record: attendees (adults only), a short summary and the decisions (`save_meeting_notes`).
   - To-dos that are not ready to be plan steps (`add_action_item`, under a priority), or changes to an action item already there (`update_action_item`: text, priority, due date or owner). To take one out, `remove_action_item` (Rule 6), while it is not yet a step: the person who added it, or the plan lead.
   - An action item that is ready to be a plan step (`make_step_from_action_item`). It keeps its words, owner and due date, it works once per item, and only the plan lead can do it. Use this instead of adding the same step again with `add_step`.
   - Agenda items for this or a later meeting: a new one (`add_agenda_item`), or a change to the wording of one already on the agenda (`update_agenda_item` with `itemId` = the item's `addedItemId` from `get_meeting`, and the new `text`). A person can change their own items; the plan lead can change anyone's. Say the old and new wording. To take one off, `remove_agenda_item` with the same id (Rule 6): the person who added it, or the plan lead.
   - Someone the notes name as an owner who is not on the team in `list_team`: say so. If the plan lead is the one connected and says yes, you can invite them by email (`invite_teammate`) or resend a pending invite (`resend_invite`); otherwise the plan lead does it on the Team page in Plan.School. Do not offer this unless the notes name someone new.
   Leave out anything you cannot match with confidence and list it under "Not sure where this goes" with a question.
5. **Show the proposed changes.** One list, grouped by priority (P1, P2, ...), each line saying what changes, for example:
   - P2 · Mark Done: "Walk every K-2 classroom once in November"
   - P2 · New step: "Share walkthrough trends at the Dec 12 staff meeting" · owner Ms. Rivera · due 2026-12-12
   - P3 · Move due date: "Family literacy night" from 2026-12-05 to 2027-01-16
   - Agenda for 2026-12-16 · Change item: "Walkthrough data" to "Walkthrough trends, K-2"
   - P3 · Make a step from the action item: "Order the family night books" · owner Mr. Chen · due 2027-01-08
   - Agenda for 2026-12-16 · Take off: "Old business" (I'll ask once more before it goes)
   - Meeting on 2026-12-09: mark it held (also closes the district's "Winter progress meeting" date)
   - Meeting notes for 2026-12-09: attendees, summary, 2 decisions
   Then the student-detail line from Rule 1, if any, and "Should I save these? (yes / change something)".
6. **Wait for yes.** Do not call any change tool before it.
7. **Save.** Call the tools for the approved changes only: `mark_meeting_held`, `set_step_status`, `add_step`, `update_step`, `remove_step`, `save_meeting_notes` (with the `version` from step 2), `add_action_item`, `update_action_item`, `make_step_from_action_item`, `add_agenda_item`, `update_agenda_item`, the removals last (Rule 6), and `invite_teammate` or `resend_invite` only if the plan lead said yes to that invite. If someone else saved the meeting notes in the meantime, `save_meeting_notes` refuses: call `get_meeting` again, show what changed, and ask again before saving.
8. **Report.** List what was saved and anything Plan.School refused, with the plain reason (Rule 5). End with the link https://plan.school/plan so they can check it.

## Tools this skill uses

Read: `get_school`, `list_plans`, `get_plan`, `list_steps`, `list_team`, `get_meeting`, `list_required_dates`.
Change (only after "yes"): `mark_meeting_held`, `set_step_status`, `add_step`, `update_step`, `remove_step`, `save_meeting_notes`, `add_action_item`, `update_action_item`, `remove_action_item`, `make_step_from_action_item`, `add_agenda_item`, `update_agenda_item`, `remove_agenda_item`; `invite_teammate` and `resend_invite` only with the plan lead's yes.
Never: emailing the agenda or notes, or deleting a step for good.
