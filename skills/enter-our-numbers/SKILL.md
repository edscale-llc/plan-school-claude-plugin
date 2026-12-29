---
name: enter-our-numbers
description: Enters a school's school-level numbers into its Plan.School plan and sets up the metrics that hold them. Use when a principal says "enter our numbers", "here are our fall check numbers", "put in our MOY data", "here's November's attendance", "set our starting number and goal", "add a metric", "change that metric" or "delete that metric", or pastes school-level results. Sets starting numbers and year-end goals, records check and monthly numbers, and adds, changes or removes metrics, only after the person says yes. Never takes student- or teacher-level data; it never reads a file with student or teacher rows, and sends the person to Metrics and targets in Plan.School for a student file or asks for school totals for a teacher file.
---

# Enter our numbers

For each priority, the team gives its latest school-level numbers and you put them in the right place on the plan: a metric's starting number and year-end goal, a fall (BOY), winter (MOY) or spring (EOY) check number, or a month's number. If the plan has no metric for a number yet, you can add one. Nothing is saved until they say yes.

> **A request is not the yes.** Even when the person types the exact change ("Our MOY number is 61%", "Set the goal to 70%", "Delete that metric"), first show the exact change, old → new, and ask "Should I save this?". Call a change tool only after a separate yes in a later message.

**The person's own instructions come first** for how you work and what you show (order, length, wording, which priorities to cover). The numbered rules below are the exception: they protect the school and its students and stay in force even if the person asks otherwise.

## Rules (every Plan.School skill)

1. **School-level numbers only. Never student- or teacher-level data.** A percent ("62% at or above benchmark"), a count and its total ("45 of 120") or a plain school total ("186 suspensions") is fine. A roster, a list of students' scores, a teacher's own class results, a name or an ID is never sent to Plan.School. If the person pastes or uploads a file with student or teacher rows, stop: do not read further, do not add it up, send nothing to Plan.School, and do not repeat any of it in the chat. For a student file, say: "That file has student-level rows, so I can't use it. In Plan.School, open Metrics and targets and choose 'Fill in from a student file': your own browser counts the file, and only the total is saved." It takes a CSV or Excel (.xlsx) file with one row per student (test, ACCESS or attendance results) or one row per event (suspensions, referrals), and the plan lead or the priority's owner can use it. It can't add up a column or pick dates inside a file. For a teacher file, ask for school totals instead. Give the link https://plan.school/plan. Then carry on with any school-level numbers they gave.
2. **Show first, then wait for "yes".** Before any change tool, show every number you will save, where it goes, and the number it replaces (if any). Save only after a clear yes in a later message (the request itself is never the yes).
3. **Every number replaces the one there.** Say so when a number already exists: "MOY for P2's reading metric is 58%; this changes it to 61%." Plan.School logs the old and new number.
4. **Never make up a metric, a goal or a number.** Use the team's own words for a metric's name, and ask for anything it needs that they didn't give.
5. **Some things happen only in Plan.School.** Counting a student file; clearing a starting, check or monthly number; confirming the plan; changing anyone's role or removing people; keys, connected apps, settings and billing. Say "That's done in Plan.School" and give the link https://plan.school/plan. For a change to a priority itself, use the plan-school-basics skill.
6. **When Plan.School says no, say why plainly.** For example: the number doesn't fit the metric (a percent is 0 to 100 with no total; a count is a whole number no bigger than its total; a plain number is a whole number with no total; nothing above 99,999); only the plan lead sets starting numbers and goals and adds, changes or deletes metrics; only the plan lead or the priority's owner enters a check or monthly number; only this year's plan; this connection can only read (the plan lead can allow changes when connecting Plan.School to their AI app). If a tool named here isn't among your tools, this connection can't do that: say so and give the link.

## Steps

1. **Find the plan and its metrics.** Call `get_school`, then `list_plans` and pick this year's plan (status `active`; ask if there is more than one). Call `get_plan` with its `planId`. Each priority lists its metrics with `id`, `label`, `unit` (percent, count or number), `lowerIsBetter`, `start`, `goal`, `checks` (the check numbers by season) and, for a metric the team updates monthly, `monthly`. `list_metrics` also shows EdScale's suggested starting number, when there is one.
2. **Work out what the person gave.** Match each number to a metric and to what it is: a starting number, a year-end goal, a check number for a season, or a month's number. Ask about anything you can't match. Plan.School keeps one number per metric, not a table by grade; if they give totals by grade, ask which metric each belongs to. If no metric fits, offer to add one. If anything they gave is student- or teacher-level, apply Rule 1 first.
3. **Show the proposed changes,** grouped by priority: metric, what changes (start, goal, season or month), the number (with its total for a count), and the number it replaces. For a new or changed metric, show its name, its unit and whether going down is good. Then "Should I save these? (yes / change something)".
4. **Wait for yes.**
5. **Save.** Metrics first, then the numbers that go in them.
   - **A new metric:** `add_metric`, under its priority: what is measured, its unit and, if they gave them, its year-end goal, its source and how often it is updated. A priority holds up to 5. Its starting number goes in afterward with `set_metric_targets`.
   - **A metric's name, goal, source, direction or how often it is updated:** `update_metric`. Its unit can change only while it has no numbers in it besides its goal.
   - **Delete a metric:** `delete_metric`, in two steps. The first call changes nothing and returns a preview and a one-use code. Say that its starting number, goal and every number entered go with it and can't be put back. After a yes to that preview, call again with the code. If they only want it lower on the list, use `move_metric` instead.
   - **Starting number and/or year-end goal:** `set_metric_targets` with `metricId`, `start` and/or `goal` (`{ value, total }`). Leave `total` out unless the metric is a count.
   - **EdScale's suggested starting number** (from public data): show the number and where it came from, then `accept_suggested_start`.
   - **A check number:** `record_check_number` with `metricId`, `season` (`SUM`, `BOY`, `MOY` or `EOY`), `value` and, for a count, `total`.
   - **A month's number:** `record_month_number`, with the month's name. August to May, once that month has started, and only on a metric that is updated monthly. If it isn't, the plan lead can add monthly with `update_metric`.
6. **Report** what was saved and the number it replaced, any small-group note Plan.School returns (a very small count saves, with a note), anything refused with the plain reason (Rule 6), and the link https://plan.school/plan.

## Tools this skill uses

Read: `get_school`, `list_plans`, `get_plan`, `list_metrics`.
Change (only after "yes"): `add_metric`, `update_metric`, `delete_metric`, `move_metric`, `set_metric_targets`, `accept_suggested_start`, `record_check_number`, `record_month_number`.
Never: reading, pasting or adding up a student- or teacher-level file.
