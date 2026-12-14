---
name: enter-our-numbers
description: Enters a school's school-level numbers into its Plan.School plan. Use when a principal says "enter our numbers", "here are our fall check numbers", "put in our MOY data", "set our starting number and goal" or pastes school-level results. Sets starting numbers and year-end goals, records BOY, MOY or EOY check numbers, or saves a season's school-level totals by grade, only after the person says yes. Never takes student- or teacher-level data; a file with student or teacher rows is refused and the person is sent to the totals upload in Plan.School.
---

# Enter our numbers

For each priority, the team gives its latest school-level numbers and you put them in the right place on the plan: a metric's starting number and year-end goal, a fall (BOY), winter (MOY) or spring (EOY) check number, or a season's school-level totals by grade for the School data page. Nothing is saved until they say yes.

> **A request is not the yes.** Even when the person types the exact change ("Our MOY number is 61%", "Set the goal to 70%"), first show the exact change, old → new, and ask "Should I save this?". Call a change tool only after a separate yes in a later message.

**The person's own instructions come first** for how you work and what you show (order, length, wording, which priorities to cover). The numbered rules below are the exception: they protect the school and its students and stay in force even if the person asks otherwise.

## Rules (every Plan.School skill)

1. **School-level numbers only. Never student- or teacher-level data.** A percent ("62% at or above benchmark") or a count and its total ("45 of 120") is fine, and so are totals by grade (how many tested, below, at and above). A roster, a list of students' scores, a teacher's own class results, a name or an ID is never sent to Plan.School. If the person pastes or uploads a file with student or teacher rows, stop: do not read further, do not add it up, send nothing to Plan.School, and do not repeat any of it in the chat. Say in one line: "That file has student-level rows, so I can't use it. Please upload it with the totals tool on the School data page in Plan.School: it adds the file up in your browser, so no student row reaches me or Plan.School." Then carry on with any school-level numbers they gave.
2. **Show first, then wait for "yes".** Before any change tool, show every number you will save, where it goes, and the number it replaces (if any). Save only after a clear yes in a later message (the request itself is never the yes).
3. **Every number replaces the one there.** Say so when a number already exists: "MOY for P2's reading metric is 58%; this changes it to 61%." Plan.School logs the old and new number.
4. **Some things happen only in Plan.School.** Adding, removing or changing priorities or metrics; confirming the plan; clearing a start, goal or check number; typing numbers one at a time into the School data page's grid; changing anyone's role or removing people; keys, connected apps, settings and billing. Say "That's done in Plan.School" and give the link https://plan.school/plan.
5. **When Plan.School says no, say why plainly.** For example: the number doesn't fit the metric (a percent is 0 to 100 with no total; a count is a whole number no bigger than its total; nothing above 99,999); only the plan lead sets starting numbers and goals; only the plan lead or the priority's owner enters a check number; only the plan lead saves school totals, and only on a school whose Plan.School access includes it; only this year's plan; this connection can only read (the plan lead can allow changes when connecting Plan.School to their AI app).

## Steps

1. **Find the plan and its metrics.** Call `get_school`, then `list_plans` and pick this year's plan (status `active`; ask if there is more than one). Call `get_plan` with its `planId`. Each priority lists its metrics with `id`, `label`, `unit` (percent or count), `lowerIsBetter`, `start`, `goal` and `checks` (the BOY, MOY and EOY numbers).
2. **Work out what the person gave.** Match each number to a metric and to what it is: a starting number, a year-end goal, or a BOY, MOY or EOY check number. Ask about anything you can't match. Totals by grade go to the School data page (step 5). If anything they gave is student- or teacher-level, apply Rule 1 first.
3. **Show the proposed numbers,** grouped by priority: metric, what changes (start, goal, or BOY/MOY/EOY), the number (with its total for a count), and the number it replaces. For totals by grade: the season, how many grade (and group) rows, and that they replace that season's earlier file numbers on the School data page (numbers typed on the page stay). Then "Should I save these? (yes / change something)".
4. **Wait for yes.**
5. **Save.**
   - Starting number and/or year-end goal: `set_metric_targets` with `metricId`, `start` (`{ value, total }`, or `"suggested"` to accept EdScale's suggested starting number from public data) and/or `goal` (`{ value, total }`). Leave `total` out for a percent.
   - A check number: `record_check_number` with `metricId`, `season` (`BOY`, `MOY` or `EOY`), `value` and, for a count, `total`.
   - Totals by grade: `upload_school_totals` with `{ season, rows: [{ grade, group, tested, below, at, above }] }`. `grade` is `PK`, `K` or `1` to `12`; `group` is `null` for the whole grade or one of the student-group names the School data page uses; `tested` is 10 or more; `below`, `at` and `above` are whole numbers (or `null`) that add up to no more than `tested`; at most 300 rows, one per grade and group. No other field.
6. **Report** what was saved (each tool returns the number it replaced as `was`), any small-group note Plan.School returns (a count out of fewer than 10 saves, with a note), anything refused with the plain reason (Rule 5), and the link https://plan.school/plan.

## Tools this skill uses

Read: `get_school`, `list_plans`, `get_plan`.
Change (only after "yes"): `set_metric_targets`, `record_check_number`, `upload_school_totals`.
Never: reading, pasting or adding up a student- or teacher-level file; clearing a number.
