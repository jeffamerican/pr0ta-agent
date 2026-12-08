---
name: pr0ta-hybrid
description: "PR0TA hybrid production: keep real live-action footage or a 3D world and regenerate the rest. Background replacement, set extension, sky and time-of-day swaps, and relighting of plates with Seedance 2.5 edits that keep the actors' performances or with Beeble SwitchX; green screen and mattes (BiRefNet, alpha); angle-matched reference plates; Marble 3D worlds, scans, and camera takes as structure; Hybrid Studio shots and edited hybrid sequences in Post. Read when a shot starts from a plate, footage, a matte, or a world."
---

# PR0TA Hybrid Production

Hybrid production keeps something real and regenerates the rest. The plate's performance, the scan's geometry, or the Marble world's layout stays authoritative; a model paints the background, the lighting, or the missing angle around it. This is a different discipline from the generative workflows in `pr0ta-video` and `pr0ta-image`: the inputs are plates, mattes, and passes, the risk is identity and edge drift instead of prompt adherence, and the QC gate is a frame-by-frame compare against the source.

Read `pr0ta` first for the production hub, then this skill for any shot that starts from footage or a world. Fully generative shots stay in `pr0ta-video`; this skill covers the plate-based exceptions.

**Seedance 2.5 Omni Reference is a first-class hybridization route.** Properly
prompted, it is fully capable of maintaining actor identities and performances,
including gestures, camera movement, timing and cuts. Use the source edit for
performance, and bind each appearance reference to its role. Review the native
draft before finishing it at delivery resolution. Keep the user's chosen route. Read
`reference/route-selection.md` → "Sequence-Source Omni Reference".

## When to Use This Skill

- A live-action or previously generated clip must keep its performance while the background, sky, set extension, props, wardrobe, or time of day changes.
- A plate must be relit to match a new environment, or an environment must be relit to match a plate.
- A single frame must become an angle-matched reference plate before a video pass.
- Recurring locations must stay geometrically consistent across shots by anchoring generation to a Marble world, a scan, or a collider mesh.
- A recorded camera performance must drive a previs or structure reference.
- A green-screen or blue-screen plate needs a clean matte and a new background.
- A real QR code, screen UI, sign, label or logo must sit on a flat surface in a generated shot.

If none of these apply, stay in `pr0ta-video` or `pr0ta-image`.

## Tools

- **Generation:** `generation_submit` (SwitchX, BiRefNet mattes, Seedance edits, look-plate edits), polled with `tasks_get`. Resolve any model the route table leaves open with `models_preferred` (`video_to_video_model`, `image_edit_model`).
- **Hybrid Studio shots:** `hybrid_generation_capabilities` (operations, models, reference roles), `hybrid_shots_create`, `hybrid_shots_list`, `hybrid_shots_get`, `hybrid_shots_update`, `hybrid_shot_generate`. Read `reference/hybrid-shot-studio.md`.
- **Edited sequences in Post:** `hybrid_sequences_list`, `hybrid_sequences_get`, `hybrid_sequences_create`, `hybrid_sequences_update`, `hybrid_sequences_job`, `hybrid_sequences_apply_setup`, `hybrid_sequences_approve`, `hybrid_sequences_generate`. Read `reference/hybrid-sequences.md`.
- **Worlds and sets:** `world_generation_submit` (Marble worlds), `set_environments_get`, `set_environment_collider_materialize`, `set_environment_asset_link`, `blender_job_submit`.
- **Existing 3D models and scans:** a real object that already has a model (a museum statue scan, a product CAD export) comes in with `assets_import_url` or an upload, not image-to-3D. STL, OBJ, PLY and glTF are converted to a GLB that `blender_job_submit` opens as a source or a `scene_plan.objects` prop. Read `pr0ta-api` → `reference/asset-management.md` ("Bring In an Existing 3D Model or Scan") for formats, units and scale.
- **Recover a source camera:** `camera_solve_submit`, `camera_solve_get`, `camera_solve_place`. Native Blender tracking, original-file lens metadata first, then focal hypotheses. Read `reference/camera-solving.md`; relative motion needs explicit virtual-set alignment and review.

## Mandatory Steps

**Honor the user's chosen route first.** A named model, sequence-source workflow,
or native-draft/finish plan takes precedence over the default route ladder.
For a Seedance 2.5 Omni Reference sequence-source workflow,
read `reference/route-selection.md` → "Sequence-Source Omni Reference".
Do not replace it with per-shot SwitchX, mattes or dedicated video-edit work.

For relighting, weather or element changes, read `reference/route-selection.md`
→ "Explicit source-to-target changes": name what the source lacks and what to add.

For reference packets and output verification, read `reference/hybrid-reference-checks.md`.

**Edited sequence with cuts:** read `reference/hybrid-sequences.md`. Import, review
cuts/coverage/states, then materialize shots for the per-shot route. Omni Reference
sequence-source work instead keeps the edit inside contiguous model-sized chunks;
chunks are not editorial shots. Use "Angle reference memory" in that reference:
keep an approved anchor and latest usable frame per angle/state alongside the
previous accepted video chunk; retrieve matching references before submission.
Never chain a last frame across a cut into a different angle. Generative chunks
of one continuous shot run sequentially, carrying motion as `pr0ta-video` →
"Continuity Workflows" describes; a still carries appearance, not motion.
Dedicated video-edit and Omni `edit` operations keep each source as their only
video, earlier-take continuity as a still, and recorded speech as recorded
(`reference/route-selection.md` → "Seedance Edits of Recorded Footage: Input Rules").

1. **Read project memory first.** Call `memory_context_pack` for the scene, location, and shot. Approved location plates, set environments, and world decisions are the source of truth for what may change and what must stay.
2. **Probe the plate before you plan.** Inspect the source asset's duration, frame rate, pixel dimensions, and codec. SwitchX accepts at most 240 frames and 2,770,000 pixels in one generation and needs a constant frame rate. PR0TA chunks a longer plate automatically: one Beeble job per chunk, each billed on its own, stitched back into one render and one alpha. The plan lives in `metadata.switchx_chunks`; PR0TA feeds the final rendered frame of each chunk to the next as its look reference and records that lineage under `reference_chain`. Keep `chain_chunk_references` on unless you are running a controlled comparison; a long evolving background can still benefit from a motivated edit.
3. **For a matte-based route, decide the matte before the look.** Choose `auto`, `fill`, `select`, or `custom` from `reference/matte-and-alpha.md`. A wrong matte cannot be fixed by a better prompt. `auto` locks onto the subject in the first frames, so a plate that opens on an empty frame, a prop, or an occluded actor, and any plate PR0TA will chunk, needs a `custom` matte from BiRefNet. On a chunked plate `auto` can replace the subjects: it has regenerated the couple as different people in a first chunk that a BiRefNet matte kept intact. An Omni Reference request does not need matte preparation.
4. **Author the look as a plate, not a sentence.** For any background swap, build or approve a reference image that matches the plate's lens, horizon, camera height, and subject scale, then let the prompt describe lighting and mood. When a 3D world is available, select it in Previs, keep the shot camera fixed, use World registration plus the frame-zero plate blend to reposition the world, and choose Render first-frame BG. Use that image as `reference_image_asset_ids[0]`. Read `reference/reference-plate-authoring.md`.
5. **Keep structure and appearance authorities separate.** A splat, collider, depth pass, or clay render controls geometry and camera only. Approved location plates control palette, material, light, and atmosphere. Never let a grayscale or neutral pass carry appearance authority. Read `reference/world-anchored-references.md`.
6. **Review every output against the source.** Compare faces, hands, hair edges, contact shadows, and camera motion. First check whether a suspected departure was already present in the source or explicitly written into the submitted prompt. Disclose findings for the user's decision. A QC flag alone does not authorize a repair, regeneration or route change; retain an accepted take and its findings. For a flagged still, pause dependent work for review; using a flagged take as a new generation reference requires explicit approval.
7. **Record the decision.** After a take is approved, call `memory_record_decision` with the plate, matte, and reference asset IDs so later shots reuse the same authorities.

## Route Selection

See `reference/shot-edits-and-compositing.md` for edited stills, rough composites, and synthetic coverage.

Seedance 2.5 edits are a first-class choice for keeping faces, performance and timing when the prompt locks them. Choose SwitchX when plate pixels must pass through exactly or Seedance attempts failed. Compare `reference/route-selection.md` → "Keep a Performance: Seedance Edit or SwitchX".

In Hybrid Shot Studio's **Video edit** menu, HappyWan is a lower-cost option for plate-guided drafts. Use 480p to check the foreground performance and the photographic look before finishing at 1080p. HappyWan redraws the source at its original duration and bills both source and output seconds. Compare the take against the original for timing, faces, edges and sound. See `pr0ta-video/reference/happywan.md`.

For edited-sequence reconstruction, Omni Reference with a clear source-performance
contract and native drafts is also a first-class choice; it does not require
per-shot mattes or a dedicated edit operation.

| Need | Route | Why |
|---|---|---|
| Preserve actor identities and performances across an edited sequence while transforming its world | Seedance 2.5 Omni Reference, `omni_reference_task_type: "reference"`, source sequence plus role-bound appearance references | Retains the supplied edit inside provider-length chunks; native drafts support useful review before finishing the accepted draft |
| Keep the performance pixels exactly, change background, lighting, props, or wardrobe | `beeble/switchx` (`video_to_video`), `custom` matte for actors | Source pixels drive the output; the masked region is regenerated and the kept subject is relit to the reference |
| Angle-matched reference plate from one frame | `beeble/switchx-image` (`edit_img`) | Same engine on a still; fast iteration before a video pass |
| Keep the performance and likeness, change the world, light, wardrobe or style | Seedance 2.5 Video Edit, or Omni with `omni_reference_task_type: "edit"`, the plate as the only video | Every pixel redrawn; faces, performance and timing hold when the prompt locks them (check against the source). Only the Video Edit route keeps the source's sound (`generate_audio: false`); MuAPI Omni always generates it |
| Natural-language change with no reference image | A prompt-only edit route from `video_to_video_model` (Gemini Omni Flash 1.1 Edit is one) | Prompt-only source edit; inspect the result near the five-second mark |
| Replace the subject as well as the background | Kling O3 Pro V2V edit, Pixverse swap | Element and reference driven replacement; not pixel-preserving |
| Relight only, no background change | LightX relight, Topaz video relight, or SwitchX `fill` | Illumination change without a new plate |
| Clean matte from footage | `fal-ai/birefnet/v2/video` (`video_to_video`, no prompt) with `output_mask` | Returns a grayscale matte video PR0TA registers as a matte asset and exposes as `matte_asset_id` |

Rules:

- SwitchX passes the kept pixels through; a Seedance edit redraws the whole frame and keeps the performance when the prompt locks it. On a generative edit with reference stills, say what each input controls: the source video owns performance, camera path, timing and framing; setting or lighting stills guide appearance without imposing their own composition.
- SwitchX infers camera motion only from the pixels it keeps. A lateral pan or tracking shot with little parallax in the kept region can drift; keep some foreground unmasked, move to a Seedance edit of the plate, or generate the background as its own plate and composite.
- Query `models_get_defaults` or `GET /api/crew/model_defaults?model_id={model_id}` before production calls; alpha fields and resolution caps are model-specific.

## SwitchX Contract

For SwitchX 2.0, native 4K, 10-bit MOV, longer shots, or Finish requests, read
`reference/switchx-2.md` first. Beeble's 2.0 cloud release does not establish
availability through PR0TA's developer API integration. The limits below
describe that integration, including Resolve and Premiere.

Prefer MCP. Submit with `generation_submit`, poll with `tasks_get`, and inspect the finished asset before editorial use. Video uses `generator: "video"`, `mode: "video_to_video"`, `model: "beeble/switchx"`; a still reference plate uses `generator: "image"`, `mode: "edit_img"`, `model: "beeble/switchx-image"`. Full payloads for each alpha mode and for stills: `reference/switchx.md` → "Payloads by Alpha Mode" and "Still-Image Edits".

Field rules:

- `video_asset_id` (or `video_url`) is the plate. `image_asset_id` is the plate for stills. At least one of `prompt` or a reference image is required.
- `reference_image_asset_ids[0]` is the look reference. Only the first reference is used. For a world composite, pass the asset produced by Previs → Render first-frame BG after registering the world against the source plate.
- `alpha_mode` is `auto` (detect and track the main subject), `fill` (keep the whole frame and relight it), `select` (one grayscale keyframe image that Beeble propagates), or `custom` (a full-length grayscale matte video). Stills treat `select` as `custom`.
- `alpha_asset_id` is a project matte asset; PR0TA resolves it to a signed `alpha_uri`, infers `alpha_media_kind` from the asset, and conforms it to the prepared source. Pass `alpha_uri` only for media that is not a project asset.
- `max_resolution` is `720` or `1080`. PR0TA downscales the source to fit both the cap and the pixel budget.
- `chain_chunk_references` defaults to `true` for long plates. If continuity-frame extraction, preservation, or upload fails, PR0TA stops before submitting the next billed chunk rather than falling back to the original look reference.
- The render is `result.asset_id`; Beeble's own matte (`alpha_asset_id`) and the preprocessed source (`source_asset_id`) are in `result_refs`. Reuse `alpha_asset_id` as the `custom` matte on later takes of the same plate.

Read `reference/switchx.md` for the alpha-mode semantics, camera-motion caveats, timing rules, output handling, and failure repairs. Use REST only when MCP is unavailable: `POST /api/v2/projects/{project_id}/generate` with the same request body, documented in `pr0ta-api/reference/unified-generation.md`.

## Matte Sourcing

A matte is a grayscale video or image where white keeps the source and black is regenerated. Sources, in order of preference:

1. Beeble's own alpha from a previous SwitchX take (`result_refs.alpha_asset_id`).
2. BiRefNet v2 video with `output_mask` enabled, submitted through `generation_submit` with no prompt. PR0TA registers the matte as a second asset with `labels.role = "matte"` and returns `matte_asset_id` and `plate_asset_id` in `result_refs`.
3. A ProRes 4444 alpha channel from the plate itself, which the Resolve plugin extracts automatically.
4. A single grayscale keyframe painted or segmented from the first frame, submitted as `select`.

Matte from a plate:

```json
{
  "project_id": "project-uuid-or-slug",
  "request": {
    "generator": "video",
    "mode": "video_to_video",
    "model": "fal-ai/birefnet/v2/video",
    "video_asset_id": "plate-asset-id",
    "parameters": {"model": "Matting", "output_mask": true, "refine_foreground": true}
  }
}
```

`parameters.model` is BiRefNet's own model enum (`Matting` for hair and soft edges), not an endpoint id; `output_mask` defaults on. Feed `matte_asset_id` to SwitchX as `alpha_asset_id` with `alpha_mode: "custom"`. SAM 3 returns a segmented video with the mask applied, not a matte; use it to find and track objects, then derive the matte with BiRefNet or a keyframe. Read `reference/matte-and-alpha.md` for timing rules and edge hygiene.

## Nano Banana 3 for Hybrid Production

In Hybrid Shot Studio, choose **Plate edit** to carry an approved
photographic look onto a wider structure guide, or **Inpaint** to correct a
painted region of a plate. **Still from footage** uses the foreground clip as
context for a new still. **Layers, cutouts & maps** prepares a photographic
plate for compositing, including a reconstructed background, transparent
foregrounds, and depth or normal passes. Review and approve the still outputs
before using them as references in a video pass.

Keep geometry, appearance, and performance authorities explicit. Start with a
matched frame, draw a mask for localized repairs, and compare the accepted
still with the source plate at full size. Use the video routes in Route Selection for a
moving composite that carries the original performance. See
`pr0ta-image/reference/nano-banana-3.md` for contracts and recipes.

## Reference Plate Authoring

The reference image is the look authority for the masked region and the relighting authority for the kept subject. Extract the plate's first frame, edit it into the target world while holding lens, horizon, camera height, and subject scale, fan out three to five candidates, and pick one. Where the world already exists as a Marble environment, shoot the reference from the matching camera in the world viewer so structure comes from the world and appearance comes from an approved plate. Read `reference/reference-plate-authoring.md`.

## World-Anchored References

Recurring locations stay consistent when every shot draws geometry from the same world and appearance from the same approved plates. PR0TA gives you four anchors:

- **Collider to structure passes:** `set_environment_collider_materialize` turns a Marble world's collider mesh into a Blender source, and `blender_job_submit` with `source_world_asset_id` renders `flat_structural` and `depth_normalized` passes from the shot camera for the designed-world prompt profile.
- **World-only previs guide:** the previs stage can render the Marble world alone along the camera path, tagged `guide_role: world_structure_reference`, for use as a clay-render video reference with zero appearance authority.
- **Registered first-frame background:** the previs stage stores a persistent world translation, orientation, and uniform scale while leaving the plate camera fixed. Render first-frame BG produces an image tagged `guide_role: world_first_frame_background`; use it as the single look reference accepted by SwitchX or another reference-image workflow.
- **Pose-bearing captures:** a reference shot from a splat, pano, or mesh view stores its camera pose, lens, and world identity in `world_capture` labels so the same view can be re-rendered as a structure pass.
- **Camera-take import:** a recorded camera-performance take can drive the previs camera, so a real camera move produces the structure guide.

Read `reference/world-anchored-references.md` for the recipes and the authority rules.

## Real Inserts on Flat Surfaces

Models cannot render a scannable QR code, legible small screen UI or an exact logo; put the real thing on a flat surface afterwards.

1. Mark the surface on a clear frame: 4 corners (top-left, top-right, bottom-right, bottom-left), in pixels or 0..1 fractions.
2. Optionally `planar_track` (`preview: true`) and check `summary.lost_ranges`. For a screen whose picture changes, use `track_region: "around"`.
3. `planar_composite` with `insert_asset_id` (image, or video for a moving screen) or `qr_data`. `surface: "screen"` for displays; `fit: "contain"` with `fill` blanks a label first; `fade_in_frames` for a reveal. Tone, shading, blur, motion blur and grain are matched.
4. Report `qr_check` as it is ("decodes on N of M frames"); never call a partial or failed code working. Fixes: bigger quad, `margin` 0, less blur, a steadier `start_time`/`end_time`.

Free; the result is a new asset and the source is untouched. Limits: 60 s, 4096×2160. Nothing crossing in front of the surface is kept (no occlusion matte).

## Pricing

Prices change independently of this skill. For price-sensitive choices, query `models_list`, then `GET /api/crew/model_pricing?model_id={model_id}` for each exact candidate and requested output configuration. Do not infer live cost from this document. SwitchX bills each Beeble job in 30-frame blocks, rounded up per job (a chunked plate rounds up per chunk), at the resolution PR0TA sends (720 whenever the plate renders at 720 or less anyway); 720p costs a third of 1080p, and a still is one block. The quote reads the plate's length, frame rate and size (with a one-block-per-job margin until the worker counts the frames), so quote with the real `video_asset_id`, and explore at 720 before a 1080 final. A failed job is not charged, but a rejected upload still consumes preparation time, so probe plates before submitting.

## QC Gate

Before an output enters the timeline:

- Faces, hands, and hair edges match the source across the whole clip, not just the first frame.
- Contact shadows and reflections agree with the new light direction in the reference.
- Camera motion in the regenerated region agrees with the kept region; look for sliding backgrounds on pans. On a generative edit, compare the whole returned camera move with the source before calling it preserved.
- Check source timing and dimensions. For cadence repair, see `pr0ta-video` → "Automatic QC of Every Take".
- Before joining clips or generating a source-guided continuation, establish where they correspond: word-timed transcripts (clips are indexed automatically, a joined render with `transcription_start`; `pr0ta-audio`), `audio_align` over several speech windows for offset and drift, repeated or missing words at the join, then action and camera in pictures (`video_chunks_assemble` measures and joins a chunked take this way). Transcript timing is approximate; regenerated audio leaves `audio_align` inconclusive, which is an answer, not a pass.
- Restoring the original soundtrack and matching it back to itself verifies audio placement only. Check visible mouth closures, gesture landmarks and internal cuts against source pictures at mapped times; report audio alignment and picture/sound synchronization separately. Leave mouth sync unverified when evidence is insufficient.
- Inspect actor lighting separately from the environment. Bright hair, warm colour or leaf shadows on a wall do not establish hard sunlight on faces or clothing. State persistent lighting requirements in relevant beats and verify them at the opening, transitions, close views and ending; repetition is useful direction, not proof of adherence.

On a failed check, compare with the source and disclose the finding before proposing
the next action. Keep flagged video and its findings for the user's decision; do
not automatically regenerate, repair, re-edit or change routes. If the user requests
a correction, adjust the input or prompt that controls the observed problem.

## Cross-Skill Pointers

- **Generating the look reference?** Resolve the edit model with `models_preferred(modality: "image_edit_model")`; read `pr0ta-image` for edit modes and `pr0ta-prompting` for the designed-world contract.
- **Choosing a Seedance or other generative edit route?** Read `pr0ta-video` → `reference/seedance-2.5.md`, `reference/gemini-omni-flash-1.1.md`, `reference/hailuo-h3.md`, and `reference/kling-prompting.md`. For a world swap around live action, write it with `pr0ta-video/reference/seedance-2.5-prompt-craft.md` → "Replace the World Around Live Action".
- **Writing any prompt here?** Grade it with `pr0ta-prompting/reference/prompt-rubric.md` before submitting; send only an A.
- **Building the Marble world?** Read `pr0ta-prompting` → `reference/marble-world-generation.md`.
- **Recurring locations across shots?** Read `pr0ta-consistency` for the continuity rules; this skill owns the mechanics.
- **Placing the result?** Read `pr0ta-timeline`; plate-based clips must keep their native frame rate on the sequence.
- **Raw endpoint contracts?** Read `pr0ta-api/reference/unified-generation.md` and `reference/mcp-server.md`.

## Deep References

Sequences: `reference/hybrid-sequences.md`. Studio shots: `reference/hybrid-shot-studio.md`. SwitchX: `reference/switchx.md`, `reference/switchx-2.md`. Mattes: `reference/matte-and-alpha.md`. Look plates: `reference/reference-plate-authoring.md`. Worlds and Atlas: `reference/world-anchored-references.md`. Routes: `reference/route-selection.md`.
