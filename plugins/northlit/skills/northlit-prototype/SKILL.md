---
name: northlit-prototype
description: Build a direction into a working HTML prototype
---

Build a Northlit prototype:

(the user's request)

Call `whoami` for the current balance and project. For each new task or project switch, recheck `list_projects`. Use `current`, including a selected shared project, unless the task specifies another project. Verify any supplied ID and name together. Never infer a choice from list order. If the destination is ambiguous or view-only, resolve it before spending.

Continue an existing board by its runId. For new work, pass the chosen projectId when supported. Call `get_project_context` for that runId or projectId and follow its standing rules. With project access, use `get_agent_brief` when available to check decisions and relevant handoffs. Report missing tools and respect access denials. Skip the context read if no project exists yet. Report where the work landed.

Use `record_context` for decisions and a handoff in that same project when authorized to write. Skip writes for read-only requests.

1. Locate the board: the session's designRunId, or `list_runs` if the user means an earlier exploration.
2. `list_directions`, and confirm WHICH direction to build if it's ambiguous — a build takes minutes and spends real credits.
3. `build_prototype`, then keep polling `check_progress`.
4. Inspect with `read_prototype` / `read_prototype_html`.
5. Iterate with `edit_prototype` — ONE focused change per call; each lands as a saved version. `list_prototype_versions` + `revert_prototype` are the undo stack.
6. `publish_prototype` only when the user wants it live (it creates a PUBLIC URL). `get_build_link` hands the build to any coding agent as tokenized markdown.
