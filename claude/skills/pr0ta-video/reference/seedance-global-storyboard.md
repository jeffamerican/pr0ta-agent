# Seedance Global Visual Bible + Storyboard Chunk Workflow

Use this for reference-heavy Seedance 2.0 Omni productions where one global style/continuity reference is reused across many 4-15 second story chunks, and each chunk also gets its own dense chronological storyboard reference sheet, character, location, prop, audio, or motion references.

This is not a replacement for PR0TA prep. First call `production_context_get` and reuse approved casting, contact sheets, production-design looks, stylist looks, props, and shotlist/storyboard data. Build new references only for missing pieces.

## Pattern

Seedance responds well when the reference stack has clear roles:

| Token | Role |
|---|---|
| `@image1` | Global visual bible: approved world, cast lineup, style, palette, wardrobe, locations, key props |
| `@image2` | Primary character or hero subject for this chunk |
| `@image3` | Location or set reference |
| `@image4` | Prop, wardrobe, vehicle, creature, or object reference |
| `@imageN` | Storyboard frames or one generated storyboard reference sheet for this 4-15 second chunk |
| `@video1` | Optional motion/camera/reference clip |
| `@audio1` | Optional narration, dialogue, music, or rhythm reference |

The global bible keeps the production world coherent. The chunk storyboard sheet tells Seedance what happens now and in what order. Treat the sheet as the visual ordering map, not just mood art.

`@imageN` is not literal. It means: build the final `reference_image_asset_ids` order first, then calculate the storyboard sheet token from its one-based position in that array. If the array is `[global_bible, character, storyboard_sheet]`, the sheet is `@image3`. If it is `[global_bible, character, location, prop, storyboard_sheet]`, the sheet is `@image5`. Never write `@image5` unless the sheet is actually the fifth image reference.

## MCP Storyboard Sheet Workflow

Use the MCP tools for agent workflows.

### 1. List Beat Chunks

```json
storyboard_chunks_list({
  "project_id": "project-uuid-or-slug",
  "scene_number": 12,
  "scene_range_end": 12,
  "max_duration_seconds": 15
})
```

Each returned chunk includes `id`, `duration_seconds`, `panel_count`, `source_scene_ids`, `source_shot_ids`, `screenplay_beat`, `reference_summary`, `missing_references`, `reference_image_urls`, `storyboard_sheet_prompt`, `seedance_prompt`, `omni_reference_prompt`, and `motion_continuity_prompt`.

### 2. Generate Storyboard Reference Sheets

```json
storyboard_reference_sheet_generate({
  "project_id": "project-uuid-or-slug",
  "chunk_id": "scene-12-chunk-3",
  "variation_count": 4,
  "model": "<model_id from models_preferred(modality=\"image_edit_model\")>",
  "reference_asset_ids": ["asset-character", "asset-location"],
  "reference_image_urls": [],
  "include_chunk_reference_urls": true
})
```

Use approved PR0TA cast, set, prop, wardrobe, and style assets as `reference_asset_ids` whenever possible. Pass `model` resolved with `models_preferred(modality="image_edit_model")` when references are attached, or `image_model` when none are; the tool's built-in fallback applies only when `model` is omitted. Pass `quality` to set a quality level explicitly. The tool returns a task; poll with `tasks_get`.

### 3. Select the Approved Sheet

```json
storyboard_reference_sheets_list({
  "project_id": "project-uuid-or-slug",
  "chunk_id": "scene-12-chunk-3",
  "include_download": true
})
```

Generated sheet assets are registered with `reference_type: "seedance_storyboard_sheet"`, `asset_category: "storyboard"`, `operation: "seedance_storyboard_sheet"`, `chunk_id`, `panel_count`, `source_scene_ids`, and `source_shot_ids`.

### REST Mirrors

Use REST only when MCP is unavailable or for external automation:

```http
GET /api/v2/projects/{project_id}/storyboard/chunks?scene_number=12&max_duration_seconds=15
POST /api/v2/projects/{project_id}/storyboard/reference-sheets/generate
GET /api/v2/projects/{project_id}/storyboard/reference-sheets?chunk_id=scene-12-chunk-3&include_download=true
```

## Build The Global Visual Bible

Create one high-density still or contact sheet for the whole production. It should contain only approved references:

- main characters with names
- recurring locations and set dressing
- hero props and wardrobe
- color palette, lighting, lens/texture notes
- the scene's style world (its look line is added to every generation)

Store it as a normal PR0TA asset and annotate it so future agents can find it:

```json
{
  "reference_type": "global_visual_bible",
  "category": "production_bible",
  "tags": ["reference", "global", "approved"],
  "notes": "Use as @image1 for Seedance 2.0 Omni storyboard chunks."
}
```

If a casting-director contact sheet, production-design board, or script-breakdown reference board already exists, start from it instead of creating a new parallel artifact.

## Build Storyboard Chunks

Chunk the story into 4-15 second narrative units. Each chunk should cover one clean beat of action, not an arbitrary duration bucket.

For each chunk, prepare or retrieve through `storyboard_chunks_list`:

- `chunk_id` and target duration
- transcript or screenplay excerpt
- one approved chronological storyboard reference sheet showing the major visual beats in strict order
- required character, location, prop, and wardrobe references
- audio reference if motion should follow narration, music, or timing
- a short shot list with exact action progression
- `seedance_prompt`, `omni_reference_prompt`, and `motion_continuity_prompt` from the chunk response

Annotate storyboard frames with:

```json
{
  "reference_type": "storyboard_chunk_frame",
  "chunk_id": "chunk_012",
  "tags": ["storyboard", "reference", "approved"]
}
```

Do not submit several independent storyboard or shot-frame images to the final generation. Generate variations during Prep, approve one sheet, and exclude the others so the temporal authority is unambiguous.

## Department-Owned Prompt Assembly

For agentic Seedance 2.0 assembly, call `agent_chat_orchestrate_prompt` with `prompt_profile: "seedance_storyboard_sequence"`. Supported Seedance 2.0 Omni targets select it automatically. Seedance 2.5 must omit this profile and use the model-aware natural-language reference path; its current routes do not support the 2.0 positional or trained-character token grammar.


The positional-token specialist contract below applies to Seedance 2.0. Seedance 2.5 uses the generic Director → Casting → Production Designer → Stylist → Propmaster → Storyboarder → Cinematographer production-prompt path by default. Generic Casting, Stylist, and Propmaster stages return provider-neutral `promptCasting`, `promptStyling`, and `promptProps`, recommend references only by exact submitted natural-language role, and use `not_applicable` when appropriate. Its Storyboarder must return a typed `proposedShotlist` preserving the Director's shot structure and intent alongside the executable `proposedPrompt`; caller-selected references retain their declared natural-language roles.

This route is a prompt compiler, not a general agent loop. It freezes the brief,
resolved references, target, and authority/memory packet; disables department
tools; runs one structured call per role; and permits only one repair or one
retry of the same Settings-configured runtime. Stylist and Propmaster run in
parallel after their shared prerequisites. A `prompt_assessment` is returned for explicit review
rather than triggering recursive clarification calls. Exhausted attempts omit a
resume token; resume only when the failure explicitly supplies one.

The role boundary is:

1. Director chooses the generatable shot count, pacing, and camera structure from the frozen
   target model, duration, story, style, and reference authority. Prompt-directed Seedance plans
   may use a sustained take or rapid cuts; do not impose a generic one-to-three-shot limit.
2. Stylist contributes only visible wardrobe, hair, and makeup facts, or `not_applicable`.
3. Propmaster contributes only visible prop identity and state facts, or `not_applicable`.
4. Storyboarder selects or excludes every submitted reference and binds approved character aliases and reference tokens to the exact shots where they appear.
5. Cinematographer renders and validates the final compact prompt.

Keep every bound character/reference token inside its active `SHOT` block; a token glossary at the top does not establish shot-level control. Keep action, camera, performance, and audio detail proportional to each shot's duration: short cuts stay focused, while a longer take may carry a coherent progression. Separate shots with `HARD CUT`. Do not request instantaneous, one-frame transformations from a video model; frame-exact transitions belong on the Editor timeline.

Casting is the authority for active Omni character resources. Stylist and Propmaster may recommend the correct approved references but cannot invent provider tokens. The generation receipt exposes all validated inline tokens in `omni_character_plan`; PR0TA retains no more than three in the separate structured `character_ids` field.

## Prompt Template

Use explicit token role assignment at the top. Do not rely on implicit order. Derive every `@image` token from the final `reference_image_asset_ids` order.

```text
@image1 is the global visual bible for the entire film: preserve its cast identity, wardrobe logic, locations, props, palette, lens style, and production design.
[character_token] is [primary character/subject] for this chunk, if included.
[location_token] is [location/set] for this chunk, if included.
[prop_token] is [prop/wardrobe/object] for this chunk, if included.
[storyboard_sheet_token] is the chronological storyboard reference sheet for this chunk. It controls panel order, action progression, staging, composition, and final state.

Generate a [duration]-second continuous Seedance 2.0 Omni video chunk.
Story chunk: [one-sentence narrative purpose].
Timeline:
0.0-3.0s: [first action beat]
3.0-7.0s: [second action beat]
7.0-12.0s: [third action beat]

Critical instruction: animate the storyboard sheet in [storyboard_sheet_token] in strict chronological panel order. Start with Panel 1, pass through every panel exactly once in sequence, and end on the final panel state.

Maintain the global visual bible from @image1 throughout. Follow the storyboard sheet for composition and blocking, but keep the motion cinematic and continuous. Preserve character identity, set geometry, wardrobe, prop design, color palette, and lens texture. The output contains only the approved characters, props, locations, logos, and text named above.
```

## Payload Sketch

Use the existing unified generation fields. If richer role metadata is not available on the live API, keep roles in the prompt and asset annotations. Build `reference_image_asset_ids` first, then substitute the correct one-based Seedance tokens into the prompt. Do not keep the placeholder token names in the final request.

```json
{
  "generator": "video",
  "mode": "ref_to_vid",
  "model": "muapi/seedance-2-vip-omni-reference",
  "prompt": "@image1 is the global visual bible... [storyboard_sheet_token] is the chronological storyboard reference sheet...",
  "reference_image_asset_ids": [
    "global-bible-asset-id",
    "primary-character-asset-id",
    "location-asset-id",
    "prop-asset-id",
    "storyboard-sheet-asset-id"
  ],
  "duration": 12,
  "aspect_ratio": "9:16"
}
```

If a chunk does not include a location or prop reference, remove that asset from `reference_image_asset_ids` and renumber the prompt tokens before submission. Token correctness is part of the prompt, not a cosmetic detail.

## Failure Modes

- Too many references can conflict. Remove lower-priority references before rewriting the core prompt.
- If Seedance copies the global bible layout literally, make `@image1` role-only in the prompt and move composition control to the storyboard frames.
- If the storyboard sheet becomes frozen slides, add explicit motion and camera progression per time range and use `motion_continuity_prompt` from the chunk response.
- If the action happens out of order, strengthen the "strict chronological panel order" instruction and reduce lower-priority references before changing the approved sheet.
- If character locking conflicts with references, use one stored Seedance character lock for the primary character and keep supporting characters as image references unless the API confirms multi-character locks for that model/request.
- Text-heavy cards may use a premium video endpoint with verified typography capability, but this Seedance storyboard path does not itself guarantee exact copy. Inspect every frame; use a verified still and deterministic timeline animation when the selected result drifts.

## Long generations and patch renders

- **Long generations over piece by piece:** a scene's run of shots renders as one multi-shot generation (Seedance 2.5 up to 30 s in one generation; the Queue's sequence item) wherever the model allows: continuity across the cuts is better, and short shots do not hit per-shot minimums. A longer scene or continuous shot continues in the next generation, submitted once the previous take returns, with that take as its continuity reference video, not in small fragments; an ending still carries appearance, not motion. Queue sequence items attach the previous take themselves, so add no continuity video of your own; on a direct submission pass a short tail of it, within the route's reference-video limits (check `models_get_defaults`), cut with `assets_trim`. Fix afterwards, not by pre-splitting: trim the long take, replace one weak shot with a patch render (it takes the footage before it as its continuity reference: the Queue attaches the previous shot's take, or trim the sequence take to just before the shot and pass it in `reference_video_asset_ids`), or inpaint/edit a region. Split only when a shot needs a different model. A sequence item's references come from its shots (approved first frames, the shot list's cast); to set its exact packet (e.g. drop an off-screen character's portrait), send `sequence_reference_asset_ids` in order to `production_queue_asset_update`: it replaces the packet, while `reference_image_asset_ids` only adds.
