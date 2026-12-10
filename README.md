# Plan.School for Claude

Plan.School is EdScale's app for running a school improvement plan through the year: a few priorities, the action steps under each one, a weekly team meeting, and a rating for each priority in the fall, winter and spring. This plugin lets a principal or plan team member do that work by talking to Claude.

## What it does

It connects Claude to your school's Plan.School plan (at `https://plan.school/mcp`) and adds seven skills:

| Skill | Say something like | What Claude does |
|---|---|---|
| After the team meeting | "Update the plan from today's meeting" (and paste your notes) | Matches your notes to the plan's action steps, shows you the changes (steps done or not yet, new steps, moved dates, meeting notes, action items) and saves them after you say yes. |
| What's stuck? | "Where are we behind?" | Lists overdue and not-yet-done steps by priority, with each priority's latest rating. Read only: it never changes anything. |
| Load my plan | "Load my plan" (and paste or upload your school improvement plan) | Turns your plan into Plan.School's priorities, steps and measures in your own words, shows you a preview, and loads it as a draft after the plan lead says yes. The plan lead then confirms it in Plan.School. It never loads over a plan you have already confirmed or edited. |
| Enter our numbers | "Here are our MOY numbers" | Puts school-level numbers in the right place: starting numbers and year-end goals, fall, winter and spring check numbers, and a season's totals by grade. Shows each number and the one it replaces, and saves after you say yes. It never takes a file with student or teacher rows; it sends you to the totals upload on the School data page instead. |
| Rate this season | "Help us get ready for MOY ratings" | Compares each priority with last season, drafts a rating, a "What will you do next?" line and a reflection, and saves them after you say yes. |
| Plan my steps | "Help me plan the steps for our reading priority" | Asks you one question at a time, each with a suggested answer, about one priority. Checks EdScale's research library to show 2-3 options with their evidence ratings and sources, marks a pick, then drafts 4-8 dated steps with owners and adds them after you say yes. This school year only. Research is part of Plan.School trial and paid plans. |
| Plan.School basics | "Make Ms. Park the plan lead", "Add a fourth priority", "Invite our new coach", "Upload our logo" | Covers any other Plan.School request: says what Claude can and can't do, gives the https://plan.school/plan link for things done in the app, and for the few things it can do (invite or re-invite a teammate with the plan lead's yes, set the school logo, put back a removed step) shows the change and saves it after you say yes. |

## How to use it

1. Add the plugin to Claude.
2. Connect Plan.School when Claude asks. You sign in to Plan.School, pick your school, and choose whether Claude may make changes. Only the plan lead can allow changes; otherwise Claude can only read.
3. Ask in your own words, like the examples above.

Claude always shows proposed changes and waits for your "yes" before it saves anything, even when you typed the exact change you want: asking for a change is not the yes. Some things stay in Plan.School itself: adding, removing or reordering priorities once a plan is loaded, confirming the plan, changing roles or removing people, keys, settings and billing, and sending emails to your team. If your meeting notes name someone new, Claude can invite them, but only when the plan lead says yes. Claude will point you to https://plan.school/plan for those.

## What data it sends

The plugin itself is only instructions for Claude; it holds no code, no keys and no data. When you use it, Claude reads your school's plan from Plan.School (priorities, metrics, action steps, team names and roles, ratings, reflections, meeting agendas and notes), reads short excerpts from EdScale's research library when you plan steps, and, with your yes, sends back the changes you approved. Every change is logged in Plan.School as made through the AI.

Plan.School holds school-level information only. It never takes student-level data: no student names, IDs, scores or records. If notes or a plan you paste include any, Claude leaves them out of what it saves and tells you. If you offer a file with student or teacher rows, Claude does not read or add it up; use the totals upload on the School data page in Plan.School, which adds it up in your browser.

Privacy policy: https://plan.school/privacy

## Made by

EdScale, LLC. MIT license (see LICENSE).
