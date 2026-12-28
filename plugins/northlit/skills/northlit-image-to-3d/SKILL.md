---
name: northlit-image-to-3d
description: Turn a photo, product shot or sketch into a 3D model (GLB) with Northlit — view and render it in Northlit, or refine it in Blender
---

Turn an image into a 3D model with Northlit:

(the user's request)

Call `whoami` for the current balance and project. For each new task or project switch, recheck `list_projects`. Use `current`, including a selected shared project, unless the task specifies another project. Verify any supplied ID and name together. Never infer a choice from list order. If the destination is ambiguous or view-only, resolve it before spending.

Continue an existing board by its runId. For new work, pass the chosen projectId when supported. Call `get_project_context` for that runId or projectId and follow its standing rules. With project access, use `get_agent_brief` when available to check decisions and relevant handoffs. Report missing tools and respect access denials. Skip the context read if no project exists yet. Report where the work landed.

Use `record_context` for decisions and a handoff in that same project when authorized to write. Skip writes for read-only requests.

Read `get_skill` with name `image-to-3d` — it has the questions, view tips, the Northlit viewing steps and the Blender path.

1. **Ask in one short message** (skip what the user already said):
   - materials: PBR (colour + metallic, roughness, normal maps) or colour only;
   - detail: draft, standard, high or max;
   - topology: triangles or quads (quads are easier to edit in Blender);
   - surface: textured or untextured (for painting or 3D print).
   Ask what it's for when that isn't clear; it settles most of these.
2. **Views:** one clean image of a single object on a plain background works. Front, right, back and left as separate
   images is much better. Cut a turnaround sheet into views first. Local files go in as data URLs or through
   `import_image`.
3. **Generate:** `image_to_3d` with `imageUrls` (front first) and the choices. Pass `runId` to land on an
   existing canvas. It costs about 11 credits and takes a few minutes. If the call times out, don't re-run: the model still
   lands on the canvas; find it with `check_progress`.
4. **Show it in Northlit:**
   - `create_scene` with `fromGlbUrl` and the `runId`. Look at the contact sheet and say what it shows,
     including any detail that was simplified.
   - Offer `render_scene` (final stills and a turntable) and `generate_scene_angles` (a photoreal
     product shot). Share the canvas link.
5. **Blender (optional):** offer it for clean-up, real-world sizing, a lighter mesh, a printable solid or other
   formats. It needs Blender installed (`blender --version`; on macOS usually
   `/Applications/Blender.app/Contents/MacOS/Blender`); if it isn't, say so and link https://www.blender.org/download/.
   - Download the refine script from the signed link in the skill and run it with the options the skill lists.
   - Read `out/report.json`, then open `out/model.blend` for hand edits.

Don't name or guess which engine made the model. One generation unless the result has a real fault and the user
agrees to pay for another.
