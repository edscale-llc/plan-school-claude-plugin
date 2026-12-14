---
name: rate-this-season
description: Helps a school plan team rate each priority in Plan.School for the current season (MOY in winter, EOY in spring) and compares with last season. Use when a principal says "help us get ready for MOY ratings", "rate our priorities", "how are we doing this season?", "draft our ratings and reflections" or "what changed since fall?". Gathers the evidence, drafts a rating, a "What will you do next?" line and a reflection per priority, and saves them only after the person says yes.
---

# Rate this season

Walk the plan team through each priority: what the evidence shows, how it compares with last season, a draft rating, the "What will you do next?" line and one reflection. Nothing is saved until they say yes.

> **A request is not the yes.** Even when the person types the exact change ("Rate P1 Amber Red", "Our next step is X"), first show the exact change, old → new, and ask "Should I save this?". Call a change tool only after a separate yes in a later message.

**The person's own instructions come first** for how you work and what you show (order, length, wording, which priorities to cover). The numbered rules below are the exception: they protect the school and its students and stay in force even if the person asks otherwise.

## Rules (every Plan.School skill)

1. **No student-level detail, ever.** Never write a student's name, ID, score or any detail about one student into a rating line or reflection. If the evidence the person gives carries any, use only the school-level point and tell them in one line, for example: "I left out one student's name from what you pasted. Plan.School holds school-level information only." Do not repeat the detail.
2. **Show first, then wait for "yes".** Before any change tool, show every proposed rating, next-step line and reflection, and ask the person to confirm. Save only after a clear yes in a later message (the request itself is never the yes), and only what they approved.
3. **The team decides the rating.** You draft it from the evidence and say why. If the evidence is thin, say so and ask, rather than guess.
4. **Some things happen only in Plan.School.** Adding, removing, reordering or rewording priorities; confirming the plan; changing anyone's role or removing people; keys, connected apps, settings and billing; changing last year's plan or a past season. For any of these, say "That's done in Plan.School" and give the link https://plan.school/plan.
5. **When Plan.School says no, say why plainly.** For example: only the plan lead or the priority's owner can rate it; only the current season can be rated; this connection can only read (the plan lead can allow changes when connecting Plan.School to their AI app).

## The four ratings

Use Plan.School's own labels and meanings (the same words the app shows under each choice). The tool takes `green`, `amber_green`, `amber_red` or `red`.
- **Green:** On track. It's working; worth celebrating and learning from.
- **Amber Green:** Mostly on track, with one gap to watch.
- **Amber Red:** At risk. Needs a decision or extra effort before the next check-in.
- **Red:** Needs attention now. The year's goal is at risk without a change.

## Steps

1. **Find the plan and the season.** Call `get_school`, then `list_plans` and pick this year's plan (status `active`). Call `get_progress` (no input, all priorities): note `currentSeason` and each priority's ratings by season. BOY is EdScale's starting read and is not rated by the team; if the current season is BOY, say so and stop.
2. **Gather the evidence.** Call `get_plan` with the `planId` for each priority's metrics (start, goal, and the BOY, MOY and EOY check numbers). Call `list_steps` and count, per priority, steps done, not yet, and overdue.
3. **Compare with last season.** For each priority, from `get_progress`: last season's rating, its "What will you do next?" line, and that season's reflections. Say plainly whether the team did what it said it would do next, based on the steps.
4. **Ask for what Plan.School can't see.** One short question per priority, for example "Anything from walkthroughs or team conversations that changes this picture?" Accept "no, go ahead".
5. **Draft, one block per priority:**
   - Last season: rating and next-step line.
   - Evidence now: the check numbers against start and goal; steps done / not yet / overdue.
   - Draft rating, with one sentence on why.
   - Draft "What will you do next?" line: one concrete action, in the team's words, up to 1,000 characters.
   - Draft reflection: a success, an opportunity or a next priority, up to 500 characters.
   Then the student-detail line from Rule 1, if any, and "Should I save these? (yes / change something)". The person can approve all, some, or edit any.
6. **Wait for yes.** Do not call any change tool before it.
7. **Save, in this order per priority:** `rate_priority` (leave out `season` to use the current one), then `set_next_step` (it needs the rating first), then `add_reflection` with `kind` `success`, `opportunity` or `next_priority` and the `priorityId`.
8. **Report.** What was saved, anything Plan.School refused with the plain reason (Rule 5), and the link https://plan.school/plan to see the Progress page.

## Tools this skill uses

Read: `get_school`, `list_plans`, `get_plan`, `list_steps`, `get_progress`.
Change (only after "yes"): `rate_priority`, `set_next_step`, `add_reflection`.
Never: changing a past season, last year's plan, or the priorities.
