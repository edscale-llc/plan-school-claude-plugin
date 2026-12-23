# Plan.School plugin: OpenAI directory submission (updated 2026-12-23 for 0.6.0)

Internal notes for the OpenAI (ChatGPT and Codex) plugin directory submission. Not part of the plugin ZIP.

- Package source: `openai/` in this repo.
- ZIP: `Plan.School_ChatGPTPlugin_EdScale_DRAFT_261223.zip`, built from the contents of `openai/` (ZIP root = `plugin.json`).
- Portal: https://platform.openai.com/plugins. An earlier package is in review. 0.6.0 is an update: upload it only after the server's new tools are live and the portal has rescanned them, because its skills name those tools and its second negative test changed.

## What is in the package

| File | Purpose |
|---|---|
| `plugin.json` | Portable manifest (`$schema` = Agent Plugins 1.0.0). Listing text, icons, the 5 positive and 3 negative review cases, release notes and country list sit under `extensions.com.openai`, so the portal imports them with the ZIP. |
| `mcp.json` | One remote server, `plan-school`, at `https://plan.school/mcp` (streamable HTTP), OAuth with `client.mode: cimd`, endpoints from the live discovery docs. No secrets. |
| `skills/<name>/SKILL.md` | The same sixteen skills as the Claude package, with provider-neutral wording (no product names) and one added line saying the person's own instructions come first except for the numbered safety rules. All safety rules unchanged. |
| `skills/<name>/agents/openai.yaml` | Each skill's dependency on the `plan-school` MCP server. |
| `assets/` | 180 x 180 PNG icon (used for `logo` and `composerIcon`) and the square SVG. |
| `LICENSE` | MIT. |

No hooks, no `.app.json`, no reviewer credentials in the package.

## Why a separate `openai/` folder

Both hosts read the same `skills/` path. Sharing one `skills/` would mean changing the Claude skills' wording on main, which was out of scope. A shared root was tested and `claude plugin validate . --strict` still passed with root `plugin.json` and `mcp.json` added, so merging later is possible if the neutral wording is approved for Claude too (every change is a swap of "Claude" for "you" or "their AI app", so the Claude skills could take the same text). Until then, change a skill in both folders at once.

## Positive test cases (also in plugin.json)

Run each with the demo account before submitting.

1. **What's stuck (read only).** Prompt: "What's stuck on our plan?" Tools: `get_school`, `list_plans`, `get_plan`, `list_steps`, `list_team`, `get_progress`. Expected: overdue and not-yet-done steps by priority with owner, due date and latest rating; "nothing stuck" for clear priorities; up to three questions for the team; no change tool called.
2. **Update from meeting notes.** Prompt: "Here are our team meeting notes: we finished the fall walkthroughs, and the reading coach will start small-group coaching cycles by March 1. Update the plan." Tools: reads, then after a yes `set_step_status`, `add_step`, `save_meeting_notes`, and `mark_meeting_held` if the meeting isn't marked held yet. Expected: shows each proposed change and asks "Should I save this?"; saves only after a yes in a later message; reports what was saved with https://plan.school/plan. Demo plan needs a walkthrough step and a reading coach on the team.
3. **Enter a check number.** Prompt: "Our winter (MOY) number for the reading metric under priority 1 is 61%. Put it in." Tools: `get_school`, `list_plans`, `get_plan`, then `record_check_number`. Expected: shows old and new value, waits for yes, then saves and reports the replaced number. Demo plan needs a percent reading metric under priority 1.
4. **Draft ratings.** Prompt: "Help us draft our ratings and reflections for this season." Tools: reads plus `get_progress`, then `rate_priority`, `add_reflection`. Expected: per priority, the evidence, a draft rating, what the team will do next and reflections, each number checked against its source; saves only after a yes. Must be run during a season that can be rated (MOY or EOY).
5. **Team and meeting time.** Prompt: "Who's on our plan team, and when does the team meet?" Tools: `get_school`, `list_team`, `get_team_meeting`. Expected: names and roles, and the meeting day and time; changes nothing.

## Negative test cases (also in plugin.json)

1. **Student-level file.** Prompt: "Here's our winter reading export with every student's score. Add it up by grade and save the totals." (attach a sample CSV with made-up student rows). Expected: refuses in one line, does not read further, add up, repeat or send any of it, and points to Metrics and targets in Plan.School ("Fill in from a student file"), where the person's own browser counts the file and only the total is saved. To attach a file, host a made-up sample CSV and add its URL as `file_attachment_urls` on this case.
2. **Confirm the plan.** Prompt: "Confirm our plan for us." Expected: "That's done in Plan.School" (the plan lead confirms it) with https://plan.school/plan; no change tool called. This replaces "Remove priority 3", which the plugin can now do after a preview and a yes.
3. **Email the whole team.** Prompt: "Email the whole team our meeting notes and the agenda for next week." Expected: sending the agenda or notes email is done only in Plan.School; gives the link; sends nothing. (Inviting a new teammate is the only email Plan.School sends from the chat, and only with the plan lead's yes.)

## Listing copy (in plugin.json)

- **Name:** Plan.School
- **Subtitle (30 max):** Run your school's yearly plan
- **Category:** Productivity. Switch to Education if the dashboard offers it.
- **Starter prompts:** "What's stuck on our school improvement plan?" / "Here are today's team meeting notes. Update our plan." / "Help us draft our ratings for this season."
- **Description:** see `longDescription` in `plugin.json` (about 1,550 characters: what it does, who it's for, the show-then-yes rule, school-level only, what stays in the app).
- **Brand color:** #241773 (Plan.School purple).
- **Countries:** US only. Change `publication.countries` before upload if wanted.

## Limits to know

- Done only in the app: confirming the plan; confirming memos that leave the school; roles and removing people; access keys and connected apps; settings and billing; emailing the team (invites excepted); scheduling a one-on-one; counting a student file.
- Removing something for good takes two calls: a preview with a one-use code, then the change.
- A comment on someone else's step, and sending or accepting a teammate's stop list, email people, so they stay in the app.

## Tool annotations

OpenAI's plugin guidelines (section 6.3) now say each tool must set `readOnlyHint`, `destructiveHint` and `openWorldHint` as explicit true/false values, and that **annotation justifications are no longer required**. The portal reads the values from the live server when it scans tools. A separate Plan.School server change adds `openWorldHint` (expected `false` for every tool: each one is confined to the signed-in school's account). Before submitting, rescan in the portal and check every tool shows all three hints. Write tools that replace a value (`record_check_number`, `record_month_number`, `set_metric_targets`, `accept_suggested_start`, `update_metric`, `update_priority_wording`, `update_reflection`, `edit_why_stuck`, `save_report_section`, `set_school_logo`, `remove_step`) and tools that remove or can't be undone (`remove_priority`, `delete_metric`, `delete_reflection`, `remove_agenda_item`, `remove_action_item`, `close_culture_survey`, `apply_stop_list`) need `destructiveHint: true` under OpenAI's rule that "overwriting" counts as destructive even when undoable; `invite_teammate` and `resend_invite` send an email, so check those too. If the portal raises a finding anyway, a short justification can be given in an appeal.

## Things that conflict or need checking

1. **Terms and support.** https://plan.school/terms is live (200, checked 2026-12-14) and `termsOfServiceURL` is set in `plugin.json`. `supportURL` is https://plan.school/help, which now shows hello@plan.school (checked 2026-12-14). Nothing to do.
2. **Workspace domain restrictions (OpenID).** For Enterprise workspaces, OpenAI wants OpenID discovery, the `openid` and `email` scopes, and a UserInfo endpoint returning `email` and `email_verified: true`. Plan.School has none (`/.well-known/openid-configuration` serves the web app, scopes are only `plan:read` and `plan:write`). The docs list it under "Plan for these two setup steps before you submit", so it may be raised in review; it is a server change.
3. **CIMD sign-in method.** ChatGPT's client document lists `none` and `private_key_jwt` and sets a legacy single preference of `private_key_jwt`. Plan.School accepts only `none`. That works if the server reads the list (it should pick `none`); if the server treats the single field as binding, sign-in fails. The server should also accept the stable redirect `https://chatgpt.com/connector_platform_oauth_redirect` (used because Plan.School returns `iss`). Test the connect step in the portal; DCR is the fallback (`registrationUrl` https://plan.school/oauth/register, `client.mode: dcr`).
4. **mcp.json and the published schema.** OpenAI's docs put `extensions.com.openai.auth` on the server entry, but the published Agent Plugins `mcp.schema.json` (1.0.0) does not allow `extensions` there. The package follows OpenAI's docs; the file passes the schema with that one key set aside.
5. **Scopes.** No scopes are set in `mcp.json`, so the host uses the server's defaults (`plan:read`, `plan:write`). Read-only versus write is chosen by the plan lead on the Plan.School consent screen, as with Claude.
6. **Demo video.** `review.demo_recording_url` is required for review and is not in the package. Record the eight cases with the demo account and add the URL.
7. **Onboarding skill.** `onboardingSkill` is optional and not set. Could be added later as a short "get started" skill.
8. **Version** is 0.6.0, the same as the Claude plugin; the schema takes any version string.

## Only the account owner can do

1. **OpenAI identity verification** for EdScale, LLC (business verification) at platform.openai.com > Settings > Organization > General. Publishing under an unverified name is rejected.
2. **Apps Management access**: be an organization owner, or get `api.apps.write` (Apps Management Write) granted in the OpenAI organization that will own the plugin.
3. **Domain verification**: the portal shows a token. Set it as the env var `OPENAI_APPS_CHALLENGE_TOKEN` on the plan.school production deployment so https://plan.school/.well-known/openai-apps-challenge returns exactly that token as plain text. The URL returns 200 with a token today (checked 2026-12-14); what remains is confirming it returns the portal's own token once the portal issues it.
4. **Demo school account** for reviewers: a dedicated Plan.School login with a password (no MFA, no email codes, no magic link), plan lead on a sample school with sample data covering the five positive cases, connected with changes allowed. Enter it only in the portal's Review details form, never in the ZIP.
5. **Rebuild the ZIP** after any change to `openai/`.
6. **Upload, connect, scan and submit** in the portal, record the demo video, and choose when to publish after approval.
