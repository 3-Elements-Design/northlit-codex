---
name: northlit-explore
description: Start a Northlit exploration — a board of design direction mocks from a brief
---

Run a Northlit design exploration for this brief:

(the user's request)

Call `whoami` for the current balance and project. For each new task or project switch, recheck `list_projects`. Use `current`, including a selected shared project, unless the task specifies another project. Verify any supplied ID and name together. Never infer a choice from list order. If the destination is ambiguous or view-only, resolve it before spending.

Continue an existing board by its runId. For new work, pass the chosen projectId when supported. Call `get_project_context` for that runId or projectId and follow its standing rules. With project access, use `get_agent_brief` when available to check decisions and relevant handoffs. Report missing tools and respect access denials. Skip the context read if no project exists yet. Report where the work landed.

Use `record_context` for decisions and a handoff in that same project when authorized to write. Skip writes for read-only requests.

1. Call `create_exploration` ONCE with the full brief and `spread: "vary"` — an exploration is for options that differ. Pass reference image URLs via referenceImageUrls (for local files, `upload_reference_image` first), style presets via styleIds, and the chosen projectId if one exists. Leave `mode` out unless the user said what to make: the brief decides (website/app screens when it names one, otherwise rendered as written).
2. Poll `check_progress` every 10–20 seconds until phase "ready" — never block.
3. When mocks land, call `list_directions` and share the board's openUrl. In ChatGPT use `present_images` with displayUrl values for previews. In other clients use `view_mock` for a closer look.

House rules:

- ONE exploration per brief. Keep the designRunId for follow-ups on that board. Use `add_directions` for more takes, `generate_variations` to iterate one card into children. A new exploration is only for a genuinely new brief.
- Billable tools consume existing account credits. Explain entitlement refusals without promoting plans, upgrades or credit purchases, and do not retry past them.
