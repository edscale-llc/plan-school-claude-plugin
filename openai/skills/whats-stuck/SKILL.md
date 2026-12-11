---
name: whats-stuck
description: Shows where a school's Plan.School improvement plan is behind, read only. Use when a principal or plan team member asks "what's stuck?", "where are we behind?", "what's overdue on our plan?", "which steps haven't moved?" or "what should we talk about at the next team meeting?". Lists overdue and not-yet-done action steps by priority, with the latest rating. Never changes anything.
---

# What's stuck?

A quick, honest read of where the plan is behind, by priority. This skill only reads. It never calls a change tool, even if asked partway through.

**The person's own instructions come first** for how you work and what you show (order, length, wording, which priorities to cover). The numbered rules below are the exception: they protect the school and its students and stay in force even if the person asks otherwise.

## Rules (every Plan.School skill)

1. **Read only.** Do not call any tool that changes the plan. If the person wants to change something ("mark it done", "move that date"), say you can do that as a separate request, for example "update the plan from today's meeting", where you will show the changes first and wait for their yes.
2. **No student-level detail, ever.** Do not bring up or repeat a student's name, ID, score or any detail about one student, even if the person mentions one. Talk about the school's steps and school-level numbers only.
3. **Some things happen only in Plan.School.** Adding, removing, reordering or rewording priorities; confirming the plan; changing anyone's role or removing people; keys, connected apps, settings and billing; sending the agenda or notes email. For any of these, say "That's done in Plan.School" and give the link https://plan.school/plan.
4. **Stick to what Plan.School shows.** Do not guess why a step is stuck. If the plan does not say, ask the person or suggest it as a question for the team.

## Steps

1. **Find the plan.** Call `get_school`, then `list_plans` and pick this year's plan (status `active`; ask if there is more than one). Call `get_plan` with its `planId` for the priorities and their metrics.
2. **Read the steps.** Call `list_steps` for this year's plan. Call `list_team` to turn `ownerId` and `priorityOwnerId` into names.
3. **Read the latest ratings.** Call `get_progress` (no input, all priorities) for each priority's ratings by season and the current season.
4. **Sort what is stuck.** Using today's date:
   - **Overdue:** a due date before today and the answer is not `done`.
   - **Not yet:** answered `not_yet`, whatever the date.
   - **No answer yet, due soon:** no answer and due in the next 14 days.
   - **Undated:** no due date and not done (mention the count, not every step, unless asked).
5. **Show it by priority.** For each priority with anything stuck: the priority's number and title, its latest rating label and season (from `get_progress`, if rated), then its stuck steps with owner and due date, oldest first. Say "nothing stuck" for priorities that are clear, in one line. Keep it short: a principal should read it in under a minute.
6. **Close with up to three questions for the team.** For example: "P2 has three overdue steps with Mr. Chen. Is the date still right, or is something in the way?" Offer: "Want me to turn this into an agenda item, or update the plan? I'll show you the changes first."

## Tools this skill uses

Read only: `get_school`, `list_plans`, `get_plan`, `list_steps`, `list_team`, `get_progress`. Optional: `get_meeting` (no input) to name the date of the next team meeting.
Never: any change tool.
