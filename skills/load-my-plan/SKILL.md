---
name: load-my-plan
description: Loads a school's improvement plan into Plan.School from a pasted or uploaded plan. Use when a principal says "load my plan", "put our school improvement plan into Plan.School", "here's our SIP" or pastes or uploads their plan document, or asks to fix a priority's title or the aim. Always shows a preview of the priorities, steps and measures first, loads it only after the plan lead says yes, and leaves it as a draft the plan lead confirms in Plan.School. Never loads over a plan the school has already confirmed or edited.
---

# Load my plan

The plan lead gives you their school improvement plan. You turn it into Plan.School's plan file, preview the load, and after a yes load it as a draft that is not yet confirmed. The plan lead then checks and confirms it in Plan.School. Nothing is loaded until they say yes.

> **A request is not the yes.** Even when the person types the exact change ("Change priority 3's title to X", "Fix the aim to say Y"), first show the exact change, old → new, and ask "Should I save this?". Call a change tool only after a separate yes in a later message.

**The person's own instructions come first** for how you work and what you show (order, length, wording, which priorities to cover). The numbered rules below are the exception: they protect the school and its students and stay in force even if the person asks otherwise.

## Rules (every Plan.School skill)

1. **The school's own words.** Copy each priority's title as written. Do not invent priorities, steps, measures, targets, starting numbers or dates the plan does not give: leave them out. Keep each step to 300 characters (with its owner, see step 3); if a step is longer, ask the person how to split or shorten it rather than cutting it yourself.
2. **No student- or teacher-level detail, ever.** If the plan document carries a student's or teacher's name with a score, a student ID or any record about one person, leave it out and tell the person in one line, without repeating it. School-level numbers (starting numbers, goals) and the adults who own steps are fine.
3. **Preview first, then wait for "yes".** Always call `load_plan` as a preview first (`dry_run: true`, which saves nothing), show the result, and load for real (`dry_run: false`) only after a clear yes from the plan lead.
4. **Never over a confirmed or edited plan.** Plan.School refuses to load over a plan the school has confirmed or edited, or over last year's plan. If it refuses, say so plainly: a new plan can't be loaded over it. For a confirmed or edited plan from this year, its priorities, steps and numbers can still be changed one at a time, with the matching skill or at https://plan.school/plan. A draft that nobody has confirmed or edited yet (for example an earlier load) is replaced by the new load: the preview says "replace" when that will happen, and you must tell the person before they say yes.
5. **Confirming happens in Plan.School.** The plan loads as a draft. Tell the plan lead to open https://plan.school/plan, check the priorities and confirm. You never confirm the plan. After the load, you may fix a priority's title or the plan's aim, and a priority's description until the plan is confirmed, when the plan lead asks: show the old and new wording, wait for a separate yes, then call `update_priority_wording` (if it refuses, pass on its reason and give the link). To add or reorder priorities, or remove an empty one, after the load, use the plan-school-basics skill.
6. **Some things happen only in Plan.School.** Confirming the plan; changing anyone's role or removing people; keys, connected apps, settings and billing. Say "That's done in Plan.School" and give the link https://plan.school/plan.
7. **Say the plan is confirmed only when a tool result says so.** `get_plan` and `list_plans` return `prioritiesConfirmed`: until it is true, the plan is a draft. Status `active` means "this year's plan", not "confirmed".
8. **When Plan.School says no, say why plainly.** For example: only the plan lead can load a plan; only this year's plan; the plan is already confirmed or edited; a field in the file doesn't fit (Plan.School names each one); this connection can only read (the plan lead can allow changes when connecting Plan.School to their AI app).

## Steps

1. **Find the school.** Call `get_school` (its `name` goes into the plan file exactly as given) and `list_plans` (which school year is this year's).
2. **Read the plan.** From the pasted text or file, find: the aim; the priorities, in the school's order; each priority's action steps (text, owner as written, due date or season, done or not yet); and each priority's measures (label, percent or count, year-end goal, starting number and where it came from).
   - **Priorities: 1 to 12.** Plan.School refuses a 13th. If the plan has more than 12, stop and ask the person which ones to merge in their own plan; never drop one yourself. More than 7 loads with a "Beware of Fat Plans" warning (3 to 7 is the advice), and fewer than 3 with a note; say so.
   - **Measures: up to 5 per priority.** A sixth is refused; ask which five to keep.
3. **Build the plan file** (`plan-school-plan/v1`), with only these fields (any other field is refused):
   - `format`: `"plan-school-plan/v1"`; `school_name`: exactly `get_school`'s name; `school_year`: this year, for example `"2026-27"`; `plan_title` (optional, up to 200 characters); `aim` (optional, up to 300).
   - `priorities[]`: `title` (verbatim, up to 200), `description` (optional, up to 2,000), `mode` (`maintain` only for work the plan says the school is just keeping up; leave it out for `focus`), `steps[]` and `measures[]`.
   - `steps[]`: `text` (1 to 300 characters), `owner_text` (as written; it is kept in the step as "— Owner: name", and the text plus that must fit in 300), `season` (`summer`, `fall`, `winter` or `spring`) or `due_date` (`YYYY-MM-DD` inside the plan year), and if the plan says so, `status` (`done` or `not_yet`) with `status_at` (the date it was marked; required with `status`).
   - `measures[]`: `label`, `kind` (`year_end_goal` or `check_along_way`), `unit` (`percent`, `count` or `number`), `direction` (`up`, or `down` when going down is good), `starred` (`true` to show it on the plan page), and if the plan gives them, `target` (`{ value, total }`) and `baseline` (`{ value, total, origin: "school" or "public_data", source, year }`; `public_data` needs `source` and `year`). A percent is 0 to 100 with no total; a count needs its total; a number is a whole number with no total.
   - No student IDs or anything that looks like one: a run of 7 or more digits, or the words "student ID", SASID, LASID, date of birth or DOB, refuses the whole file.
4. **Preview.** Call `load_plan` with `{ plan, dry_run: true }`. Show the person what would happen: create or replace (Rule 4), each priority with its number of steps by season, done steps, measures and starting numbers, the totals, owners kept as text, and every warning. If Plan.School refuses the file, show each refused field it names, fix the file with the person (never by inventing content), and preview again.
5. **Wait for yes** from the plan lead.
6. **Load.** Call `load_plan` again with the same file and `dry_run: false`. If it says another load finished first, preview again before asking for a new yes.
7. **Report** what loaded, and tell the plan lead to check and confirm the priorities at https://plan.school/plan. Call it a draft that is not yet confirmed because `load_plan` returned `confirmed: false` (Rule 7).
8. **Wording fixes.** If the plan lead asks to change a priority's title, its description (only until the plan is confirmed) or the aim, even word for word ("Change priority 3's title to X"): call `get_plan` for the current wording, show `P3 title: "old" → "new"`, ask "Should I save this?" and STOP. Only after a separate yes in a later message, call `update_priority_wording` with `priorityId` (from `get_plan`), `title`, `description` and/or `aim`. Then report and give https://plan.school/plan.

## Tools this skill uses

Read: `get_school`, `list_plans`, `get_plan`.
Change (only after "yes"): `load_plan` (always `dry_run: true` first), `update_priority_wording`.
Never: confirming the plan, or loading over a confirmed or edited plan.
