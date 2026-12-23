# Plan.School for Claude

Plan.School is EdScale's app for running a school improvement plan through the year: a few priorities, the action steps under each one, a weekly team meeting, and a rating for each priority in the fall, winter and spring. This plugin lets a principal or plan team member do that work by talking to Claude.

## What it does

It connects Claude to your school's Plan.School plan (at `https://plan.school/mcp`) and adds sixteen skills:

| Skill | Say something like | What Claude does |
|---|---|---|
| After the team meeting | "Update the plan from today's meeting" (and paste your notes) | Matches your notes to the plan's action steps, shows you the changes (the meeting held, steps done or not yet, new steps, moved dates, meeting notes, agenda and action items, an action item turned into a step) and saves them after you say yes. |
| What's stuck? | "Where are we behind?" | Lists overdue and not-yet-done steps by priority, with each priority's latest rating. Read only: it never changes anything. |
| Load my plan | "Load my plan" (and paste or upload your school improvement plan) | Turns your plan into Plan.School's priorities, steps and measures in your own words, shows you a preview, and loads it as a draft after the plan lead says yes. The plan lead then confirms it in Plan.School. It never loads over a plan you have already confirmed or edited. |
| Enter our numbers | "Here are our MOY numbers" | Puts school-level numbers in the right place: starting numbers and year-end goals, fall, winter and spring check numbers, and monthly numbers. Adds, changes or deletes a metric when you ask. Shows each number and the one it replaces, and saves after you say yes. It never reads a file with student or teacher rows: for a student file it sends you to Metrics and targets in Plan.School, and for a teacher file it asks for school totals. |
| Rate this season | "Complete our progress ratings" or "Rate my priority" (and attach your data) | For one priority lead, several or the whole plan: reads your data and last season, drafts a rating, next steps and reflections with every number checked, and saves them after you say yes. Fixes or deletes a saved reflection when you ask. Then it makes a file of the finished ratings for the plan lead to add to your Documents. |
| Analyze our data | "Get us ready for our progress meeting" | Puts your numbers next to your walkthroughs, surveys and notes: what moved, what didn't, what might explain it and one next step per priority. Every point is checked against its source. |
| Write the staff memo, board memo, families update or grant update (four skills) | "Write the board memo" | Plan.School drafts it from your plan; Claude checks the claims, edits the writing and saves the changes after you say yes. Memos that leave the school are confirmed by the plan lead in Plan.School. |
| Write the plan report or the Year in review (two skills) | "Sum up our year" | Drafts or improves the written parts, checked, shows old and new text, and saves each part after the plan lead says yes. |
| Check our claims | "Fact-check this" | Traces every number and statement to its source, redoes the math and flags what it can't back up. Read only. |
| Check our writing | "Is this ready to send?" | Plain words, right length, right tone for the reader, and nothing that shouldn't leave the school. |
| Plan my steps | "Help me plan the steps for our reading priority" | Asks you one question at a time, each with a suggested answer, about one priority. Checks EdScale's research library to show 2-3 options with their evidence ratings and sources, marks a pick, then drafts 4-8 dated steps with owners and adds them after you say yes. This school year only. Free through the 2026-27 school year. |
| Plan.School basics | "Make Ms. Park the plan lead", "Add a fourth priority", "Invite our new coach", "Upload our logo" | Covers any other Plan.School request: reword a priority before the plan is confirmed; invite a teammate; set when the team meets; read step comments; see required dates and mark them done; work through the stop list; open or close the staff survey; set the logo; put back a removed step. Shows each change and saves it after you say yes. For things done only in the app, it gives the https://plan.school/plan link. |

## How to use it

1. Add the plugin to Claude.
2. Connect Plan.School when Claude asks. You sign in to Plan.School, pick your school, and choose whether Claude may make changes. Only the plan lead can allow changes; otherwise Claude can only read.
3. Ask in your own words, like the examples above.

Claude always shows proposed changes and waits for your "yes" before it saves anything, even when you typed the exact change you want: asking for a change is not the yes. Anything that removes something for good takes a second yes: Claude shows what goes with it first. Some things stay in Plan.School itself: adding, removing or reordering priorities once a plan is loaded, naming a priority's owner, confirming the plan, confirming memos that leave the school, changing roles or removing people, keys, connected apps, settings and billing, scheduling a one-on-one, counting a student file, and sending emails to your team. Claude will point you to https://plan.school/plan for those. If your meeting notes name someone new, Claude can invite them, but only when the plan lead says yes.

## What data it sends

The plugin itself is only instructions for Claude; it holds no code, no keys and no data. When you use it, Claude reads your school's plan from Plan.School (priorities, metrics, action steps, team names and roles, ratings, reflections, meeting agendas and notes, survey totals, and the files in your Documents when a skill needs them), reads short excerpts from EdScale's research library when you plan steps, and, with your yes, sends back the changes you approved. Every change is logged in Plan.School as made through the AI.

Plan.School holds school-level information only. It never takes student-level data: no student names, IDs, scores or records. If notes or a plan you paste include any, Claude leaves them out of what it saves and tells you. If you offer a file with student or teacher rows, Claude does not read it or add it up. For a student file, use "Fill in from a student file" on Metrics and targets in Plan.School: your own browser counts the file, and only the total is saved. For a teacher file, give Claude the school totals.

Privacy policy: https://plan.school/privacy

## Made by

EdScale, LLC. MIT license (see LICENSE).
