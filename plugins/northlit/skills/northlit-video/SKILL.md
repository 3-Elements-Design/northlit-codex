---
name: northlit-video
description: Animate an image into a video clip with Northlit
---

Create a video clip with Northlit:

(the user's request)

Call `whoami` for the current balance and project. For each new task or project switch, recheck `list_projects`. Use `current`, including a selected shared project, unless the task specifies another project. Verify any supplied ID and name together. Never infer a choice from list order. If the destination is ambiguous or view-only, resolve it before spending.

Continue an existing board by its runId. For new work, pass the chosen projectId when supported. Call `get_project_context` for that runId or projectId and follow its standing rules. With project access, use `get_agent_brief` when available to check decisions and relevant handoffs. Report missing tools and respect access denials. Skip the context read if no project exists yet. Report where the work landed.

Use `record_context` for decisions and a handoff in that same project when authorized to write. Skip writes for read-only requests.

1. For an existing card, find its `runId`, `directionId`, and raw `imageUrl` with `list_directions` or `view_mock`. Preserve any `variationId` for a refined card. For a standalone image, use its hosted URL. If the user wants a new image, use the northlit-image skill first.
2. Check `video_options` for supported settings. H3 Max uses `h3-max`. For a seamless loop, verify the requested registry model in `list_models`. Use `image_to_prompt` with video scope only if motion direction is needed.
3. Submit once with `generate_video`. Pass the source runId when available, imageUrl, motion prompt, model, duration and resolution. If access or credits are refused, explain the error and stop.
4. Poll `check_video_status` serially every 10–15 seconds. Pass the returned requestId, statusUrl and responseUrl verbatim. Keep the same runId, model, duration, resolution and audio settings. Completion bills the clip. A pending job needs another poll, never a second submission. On FAILED, report the returned error and stop.
5. On COMPLETED, call `save_video` once with videoUrl, the original runId and directionId, any variationId, the source image as posterUrl and the same render settings. If no target card exists, give the temporary link and explain that saving needs a destination. Confirm the saved card before reporting success. Check existing results before retrying an uncertain save.
