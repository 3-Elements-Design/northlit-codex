---
name: northlit-image
description: Generate one image on an editable Northlit canvas
---

Generate a single image with Northlit (no direction board):

(the user's request)

Call `whoami` for the current balance and project. For each new task or project switch, recheck `list_projects`. Use `current`, including a selected shared project, unless the task specifies another project. Verify any supplied ID and name together. Never infer a choice from list order. If the destination is ambiguous or view-only, resolve it before spending.

Continue an existing board by its runId. For new work, pass the chosen projectId when supported. Call `get_project_context` for that runId or projectId and follow its standing rules. With project access, use `get_agent_brief` when available to check decisions and relevant handoffs. Report missing tools and respect access denials. Skip the context read if no project exists yet. Report where the work landed.

Use `record_context` for decisions and a handoff in that same project when authorized to write. Skip writes for read-only requests.

1. Call `generate_image` once with the prompt. It's billed, hosted, and lands on its own editable canvas. For an exact size (an ad slot like 300x250 or 728x90) pass `width` + `height`.
   Making a SET — several ads, a series? Pass the `runId` from the first result on every later call so they all land on ONE canvas.
   An ad under a locked brand? Pass `brandId` and the ad's words in `copy` (headline, subhead, cta) — they're drawn in the brand's real font as a lettering reference, so the type matches the brand.
   Showing the brand's own product? Pass `product` — its name from the DNA's Products section, or an https URL of an official photo. Its photos ride as references and the product is drawn in one pass, lit by the scene, from a view the photos cover — close, not pixel-exact. If the result's `productCheck` lists differences, regenerate on the same canvas. Describe the scene, never the product. For a pixel-exact packshot, add `productMode: "exact"`.
2. Share the returned openUrl. In ChatGPT show the result with `present_images` using its displayUrl. In other clients use `view_image`.
3. Iterate on the SAME canvas: `generate_variations` makes children of this image. Don't create a new exploration for a tweak.

If the ask is really a design exploration — multiple directions, a brand, a whole page — use the northlit-explore skill instead.
