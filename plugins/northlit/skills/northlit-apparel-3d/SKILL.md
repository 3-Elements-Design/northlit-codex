---
name: northlit-apparel-3d
description: Turn a garment design into a production-ready 3D model with Northlit — true to the artwork, or clean with recolourable pieces for a configurator
---

Make a production 3D garment with Northlit:

(the user's request)

Call `whoami` for the current balance and project. For each new task or project switch, recheck `list_projects`. Use `current`, including a selected shared project, unless the task specifies another project. Verify any supplied ID and name together. Never infer a choice from list order. If the destination is ambiguous or view-only, resolve it before spending.

Continue an existing board by its runId. For new work, pass the chosen projectId when supported. Call `get_project_context` for that runId or projectId and follow its standing rules. With project access, use `get_agent_brief` when available to check decisions and relevant handoffs. Report missing tools and respect access denials. Skip the context read if no project exists yet. Report where the work landed.

Use `record_context` for decisions and a handoff in that same project when authorized to write. Skip writes for read-only requests.

Read `get_skill` with name `apparel-3d` and follow it — it carries every step, the checks, the files you'll need and the limits. This needs Blender on this machine (`blender --version`; on macOS it is usually `/Applications/Blender.app/Contents/MacOS/Blender`). If it isn't installed, say so and stop before any billable step.

Before generating, ask which finish they want (skip if they already said): *true to the image* — keeps folds, wrinkles and printed detail — or *clean for a configurator* — a smoothed rebuild with separate recolourable pieces and flat pattern UVs for graphics; folds and printed artwork are not carried over.

Put the finished model on the canvas: `create_upload` for the local .glb, `curl` the bytes to its upload link, then `create_scene` (`uploadId`, `runId`, `opId`). A fixed model goes onto the same card with `replace_scene_model`. Say what the renders and UV image show and which limits apply — a clean script run is not a correct model.
