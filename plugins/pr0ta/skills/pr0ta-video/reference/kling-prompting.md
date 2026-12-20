# Kling 4 and Legacy / Specialist Kling Prompting — Reference

Read this file when the resolved model is a Kling route (`kling/*` or `fal-ai/kling-video/*`): writing a Kling prompt, planning multi-shot coverage, or debugging a shot that didn't land. Check `models_get_defaults(model_id).supported_modes` for the mode; Kling image-to-video and reference routes use `ref_to_vid`.

Kling motion-control routes (performance transfer from a driving video) are covered in `motion-transfer.md`. Structured `camera_control` shapes and where PR0TA applies them are in `video-reference-field-matrix.md` (rule 4).

---

## Kling 4 supersedes Kling 3 for new work

When choosing a Kling route for a new supported operation, prefer Kling 4 over
Kling 3. Preserve an explicit user selection, existing approved take, native finish,
or project/model pin; propose a migration rather than silently replacing it.
Resolve the modality and read `models_get_defaults` for the exact route before
quoting or submitting.

| Operation | Current catalog route |
|---|---|
| Text to video | `kling/v4/text-to-video` |
| Animate a start frame / optional end frame | `kling/v4/image-to-video` |
| Reference-led cast and multi-shot sequences | `kling/v4/reference-to-video` |
| Edit an existing video | `kling/v4/video-to-video/edit` |
| Intermediate keyframes | `muapi/kling-4.0-keyframe-to-video` |

The `kling/v4/*` routes above are Fal-hosted; do not infer a direct Kling API
contract from their prefix. Bind only the references and tokens that the resolved
schema supports. Do not carry V3/O3 request templates, audio switches, camera
controls, duration limits or element shapes into V4 without checking its schema.

The V3/O3 sections below document existing jobs and specialist capabilities, such
as their native-4K or motion-control routes. Keep those exact endpoint contracts
when the operation has no corresponding Kling 4 route; an older multi-shot example
is not a recommendation to start general new work on Kling 3. Current catalog and
live defaults own availability, pricing and limits.

## Kling O3 Pro Prompting Best Practices

Kling O3 Pro (via the FAL.ai endpoint) uses a specific prompting system built around **element references**. Understanding this syntax is critical for consistent, high-quality results.

### Native 4K Video-to-Video Routes

Kling O3 has two native 4K source-video routes.
`fal-ai/kling-video/o3/4k/video-to-video/edit` applies a requested change.
`fal-ai/kling-video/o3/4k/video-to-video/reference` lets bound references guide
the result. Both require `prompt` and `video_url`, bind the source as `@Video1`,
accept `@ImageN` image references and `@ElementN` bundles, and optionally
preserve source audio with `keep_audio`.

For a localized set change behind photographed action, start the comparison
with `fal-ai/kling-video/o3/4k/video-to-video/reference`. Send the verified original
as `video_url` (PR0TA `video_asset_id` for a stored asset). An approved set still
can be sent as one of the ordered `image_urls` (PR0TA
`reference_image_asset_ids`) and bound as `@Image1`. State what the still owns,
such as wall color, and tell Kling to carry expression, overlap, defocus and
timing from `@Video1`. Evaluate the sibling `/edit` independently if considered.
See the [Fal 4K Video-to-Video Reference contract](https://fal.ai/models/fal-ai/kling-video/o3/4k/video-to-video/reference/api).

The source must be MP4/MOV, 3–15 seconds, 720–3840 pixels, and at most 200 MB. Elements plus `image_urls` may total at most four. Reference exposes `duration` 3–15 and `aspect_ratio` `auto`, `16:9`, `9:16`, or `1:1`; Edit follows the source and does not expose those fields. Always obtain the user's explicit approval of the shown estimate before submitting this premium operation.

### Element Reference Syntax

When you upload references, you can refer to some of them in the prompt text using special tokens:

| Token | What it references |
|-------|-------------------|
| `@Image1`, `@Image2`, … | Ordered `image_urls` style/appearance references on the O3 reference route |
| `@Element1` | First added Element (character, prop, or location) |
| `@Element2` | Second added Element |
| `@Video1` | A reference video (if applicable) |

**Always reference your uploaded images/elements by token in the prompt.** Without this, the model may ignore them or treat them as loose context rather than binding them to specific subjects.

### First frames and reference images

On FAL's O3 `reference-to-video` routes, ordered `reference_image_asset_ids` or
`reference_image_urls` become provider `image_urls`: appearance, material, lighting
or environment guides. They do not become a first frame. Bind them in the prompt
as `@Image1`, `@Image2`, and so on. `elements` keep their separate structured role.

Set `start_image_asset_id` or `start_image_url` explicitly when that image must be
the opening frame. A separately supplied first frame stays distinct from the
reference list. If an endpoint requires a first frame for an end-frame target,
supply it explicitly; do not substitute an environment guide. Check that exact
endpoint's schema rather than applying a first/last-frame rule to references.
See [FAL's O3 reference contract](https://fal.ai/models/fal-ai/kling-video/o3/pro/reference-to-video/api).

### What is an Element?

An Element is a **reference bundle** representing a single subject -- a character, prop, location, or object. Each Element consists of:

- **1 frontal/hero image** -- the primary, clearest view of the subject (typically front-facing)
- **1-3 additional reference images** -- different angles, poses, or views of the *same* subject

The frontal image is the anchor that tells the model "this is what this subject looks like." The additional references give the model more information about the subject's appearance from other angles, which dramatically improves consistency -- especially for characters that need to move, turn, or be seen from multiple perspectives.

**Best practices for Element bundles:**
- **Characters**: frontal face/body shot + profile view + 3/4 angle + back view (if available)
- **Props/Objects**: hero product shot + side angle + detail close-up
- **Locations/Sets**: establishing wide shot + key detail angles

All images in a single Element must depict the **same subject**. Don't mix different characters or objects into one Element -- create separate Elements for each distinct subject.

**Storing Elements for reuse:** Use `POST /api/v2/projects/{project_id}/elements` to create persistent Element bundles, then reference them with `element_ids[]` in generation requests. See the `pr0ta-consistency` skill for the full workflow.
### Using Element Tokens in Prompts

**Example prompts using tokens:**
- `"@Image1 slowly zooms out revealing the full scene. The central logo element rotates with a subtle glow."`
- `"@Element1 walks into frame from the left, looks toward camera, and smiles."`
- `"@Element1 and @Element2 face each other across a dimly lit table. @Element1 leans forward and speaks."`
- `"Put the character from @Element1 into the environment from @Image1. Maintain consistent lighting."`

### Prompt Structure Formula

Write prompts like **scene directions to a cinematographer**, not object inventories. Follow this master structure:

**`[Scene/Context] + [Subject & Appearance] + [Action Timeline] + [Camera Movement] + [Atmosphere/Mood] + [Technical Specs]`**

**Good prompt:**
> `"@Image1 -- cinematic logo reveal. The logo emerges from darkness as the camera slowly dollies forward. Glowing particles drift through the frame. The spiral element rotates with magenta light casting soft lens flares. Smooth, elegant motion. Shallow depth of field, professional broadcast quality."`

**Bad prompt (word salad):**
> `"logo purple glowing particles spinning cool cinematic awesome professional"`

### Action Timeline

Use sequential language to choreograph motion clearly:
- "First [Action A], then [Action B], finally [Action C]"
- "The camera begins on a close-up of X, pulls back to reveal Y, then settles on a wide shot of Z"

This is especially important for 10-second and 15-second generations where multiple beats need to land.

### Camera Language

Kling O3 responds well to professional cinematography terms:
- **Dolly in/out** -- smooth forward/backward movement
- **Truck left/right** -- lateral camera movement
- **Tracking shot** -- camera follows the subject
- **Low-angle** / **high-angle** -- perspective
- **POV** -- point-of-view
- **Macro close-up** -- extreme detail
- **Rack focus** -- shift focus between foreground/background
- **FPV** -- first-person view
- **Profile shot** -- side view

### Character Consistency with Elements

For consistent characters across multiple generations:
1. **Build proper Element bundles** -- 1 frontal/hero image + 1-3 additional angles of the same character. The more views you provide, the better the model understands the character's full appearance.
2. **Store Elements in the project** -- Use `POST /api/v2/projects/{project_id}/elements` to persist bundles, then reference via `element_ids[]` in all generations.
3. **Define key features early** in the prompt (e.g., "scar on left cheek," "red leather jacket")
4. **Never use pronouns** -- always refer to the character by label (`@Element1`, "the woman", "the soldier") every time. Pronouns cause the model to lose track of which subject is which.
5. **Reuse the same Element bundles** across multiple generations to maintain continuity throughout a sequence or project

### Legacy / Specialist Multi-Shot Mode (Kling V3 / O3 Pro)

For a selected V3/O3 multi-shot route, several camera cuts share one generated visual context. Bind the same subjects and environment in every shot, then inspect identity, lighting, performance and cut continuity in the result. Shared context helps continuity; it does not guarantee it. Prefer Kling 4 for new supported work.

**When to reach for multi-shot:**

- You have 2–6 shots that need to land in the same scene or continuous space.
- You need character identity to stay locked across cuts (dialogue scene, chase, emotional arc).
- You want camera grammar — establishing shot → close-up → reverse, or push-in → hold → pull-back — without paying the drift tax of multiple generations.
- You're making a montage where adjacent shots should feel like one piece of coverage.

**Shot limits and duration:**

- Fal offers `multi_prompt` on O3 Pro and O3 4K text, image, and reference generation, and on V3 Standard, Pro, and 4K text and image generation. Confirm availability for the selected endpoint.
- Keep each shot prompt within **512 characters**, including any Element binding. Shorten overlong shots before quoting or submitting. Plan up to five shots for V3 Pro and six for O3 Pro.
- Give each shot a whole-second duration from 1 to 15 seconds. The shots must total **3–15 seconds**. A two-shot generation might be 3s + 7s.
- Put the full sequence in `multi_prompt` with `shot_type: "customize"`, leave the main `prompt` empty, and omit the end image. Use a single `prompt` with `shot_type: "intelligent"` for provider-directed cuts. [Fal O3 reference API](https://fal.ai/models/fal-ai/kling-video/o3/4k/reference-to-video/api)

**API shape (the contract):**

```json
{
  "generator": "video",
  "mode": "ref_to_vid",
  "model": "fal-ai/kling-video/o3/pro/reference-to-video",
  "prompt_mode": "multi_prompt",
  "start_image_asset_id": "uuid-of-uploaded-image",
  "element_ids": ["element-uuid-1", "element-uuid-2"],
  "aspect_ratio": "16:9",
  "multi_prompt": [
    {
      "prompt": "Wide establishing shot. @Element1 stands at the edge of a rain-soaked rooftop at dusk, backlit by neon signs. Camera holds steady. Shallow depth of field, cinematic.",
      "duration": 3
    },
    {
      "prompt": "Medium close-up. @Element1 turns slowly toward camera, rain dripping from her hood. Camera dollies in two feet. Rack focus from the skyline to her face.",
      "duration": 4
    },
    {
      "prompt": "Tight close-up. @Element1 exhales, breath visible in the cold air. Her eyes track something off-frame left. Camera holds. Subtle shimmer of neon reflection in her iris.",
      "duration": 3
    }
  ]
}
```

**Prompting each shot — the rules that make multi-shot work:**

1. **Label every shot with its framing** in the first few words: `Wide establishing shot.`, `Medium close-up.`, `Tight POV.`, `Over-the-shoulder reverse.`, `Low-angle tracking shot.` Kling understands cinematic shot language and will frame accordingly.
2. **Anchor subjects by Element token in every shot** — `@Element1`, `@Element2`, etc. The same Element token resolves to the same subject across all shots, which is how continuity locks. **Never use pronouns between shots.** "She turns" in shot 2 will read as a new character; `@Element1 turns` will read as the same character.
3. **Describe camera motion per shot explicitly**: "Camera holds steady", "Camera dollies in", "Camera tracks left", "Camera rack-focuses from A to B". Kling honors camera language precisely.
4. **Respect cinematic conventions.** Kling applies 180-degree rule, eyeline matching, and continuity editing automatically — but only if your shot descriptions don't contradict each other. If shot 1 has `@Element1` on screen-left and shot 2 says `@Element1 on the right side of frame` with no motion description, you'll get a jump-cut artifact.
5. **Plan shot durations against action density.** Establishing shots get 3–4s. Reaction close-ups get 2–3s. Long takes get 5–7s. Sum under 15.
6. **Anchor subjects early in each shot's prompt.** The first few words should identify the subject. Don't bury `@Element1` in the middle of a sentence.
7. **One clear action per shot.** Multi-shot is not a license to cram three beats into one shot. Keep each shot to a single continuous intent.

**Element binding across shots:**

All Elements attached to the generation are shared across every shot. This is the secret to continuity: build your Element bundle once (frontal + profile + 3/4 + back for characters; hero + detail for props) via `POST /api/v2/projects/{project_id}/elements`, attach it to the multi-shot generation via `element_ids[]`, and reference `@Element1` in every shot prompt. The model now has a strong anchor for the subject across all 2–6 shots.

See `pr0ta-consistency` for the full Element bundle workflow.

**Start Image in multi-shot mode:**

`@Image1` (Start Image) still works in multi-shot mode — it anchors the **visual context** of shot 1 (lighting, color grade, composition). Subsequent shots inherit the visual style from shot 1's anchor. **End Image is NOT supported in multi-shot mode** — it's single-scene only. If you need to land on a specific final frame, use a single-shot generation with Start + End Image instead.

**Multi-shot vs three separate generations — the honest comparison:**

| Technique | Continuity | Control | Cost | When to use |
|-----------|-----------|---------|------|-------------|
| Kling multi-shot (1 gen, 3 shots) | **High** — same visual context, locked characters | Good — per-shot prompt + duration | 1 generation | Shots in same scene or continuous action |
| 3 separate Kling generations | Lower — visible drift in lighting, grade, character | Higher — full control per clip | 3 generations | Shots in different locations, different characters, different styles |
| Seedance Omni + `character_id` | High — character identity locked by ID | Good for single continuous shot | 1 generation per shot | Character needs to appear across many non-contiguous shots |

**Test pair recipe for continuity-critical work:**

1. Storyboard the sequence as 3–6 shots.
2. Generate the full sequence as **one Kling O3 multi-shot generation** (6 cuts).
3. Generate the same sequence as **one Seedance Omni `character_id` generation** (if it fits in one call) or as parallel shots with shared character ID.
4. Compare. Pick the better take. Sometimes it's Kling; sometimes it's Seedance. Budget the second generation — it's worth it.


**Full cinematic example — three-shot dialogue moment:**

```json
{
  "prompt_mode": "multi_prompt",
  "multi_prompt": [
    {
      "prompt": "Over-the-shoulder shot from behind @Element2. @Element1 sits across a candlelit table, her face lit warm from below. She looks up from a letter in her hands. Camera holds. Shallow focus on @Element1, @Element2's shoulder soft in foreground.",
      "duration": 4
    },
    {
      "prompt": "Reverse over-the-shoulder from behind @Element1. @Element2's face now in focus, expression guarded. Candlelight flickers across his features. Camera dollies in two inches. Eyeline matches @Element1's gaze from the previous shot.",
      "duration": 4
    },
    {
      "prompt": "Two-shot medium. Both @Element1 and @Element2 visible across the table. @Element1 sets the letter down between them. Camera holds steady. The candle between them flickers. Silence before the next beat.",
      "duration": 3
    }
  ]
}
```

This is eleven seconds of continuous dialogue coverage in a single generation, with locked character identity, matched eyelines, consistent lighting, and deliberate camera grammar. That is what Kling multi-shot is for.

### Kling V3 Single-Prompt Multi-Prompt (Legacy Simple Form)

For simple two-segment shots, the minimum multi-prompt payload is:

```json
{
  "prompt_mode": "multi_prompt",
  "multi_prompt": [
    { "prompt": "@Element1 steps into the room. Camera follows." },
    { "prompt": "@Element1 turns to face the window. Camera holds." }
  ]
}
```

Each segment inherits the default per-shot duration if `duration` is omitted. Use the full schema with explicit durations for serious work.

### Negative Prompts

Use the **Negative Prompt** field to combat unwanted defaults:
- Common negatives: `"blurry, distorted, low quality, cartoonish, disfigured, watermark, text overlay, jittery motion"`
- For logo animations: `"morphing, melting, face generation, human figures"`

### Common Workflow: "Resolve Into" Animations (Logo Reveals, Transitions)

When the user wants a video that **ends on** a specific image (e.g., a logo reveal, a character emerging from abstract forms):

1. **Generate the starting frame** -- Use the text-to-image model from `models_preferred(modality="image_model")` to create an abstract or symbolic starting image that thematically connects to the target. Match the aspect ratio (e.g., 1:1).
2. **Set up Ref to Vid** -- Put the generated abstract image as **Start Image** and the target (logo, character, etc.) as **End Image**.
3. **Write the prompt using `@Image1` only** -- Describe the journey FROM the start image. Do NOT reference the End Image with any token. Just describe the transformation: `"@Image1 -- swirling cosmic energy tightens and crystallizes into sharp geometric letterforms. The spiral locks into an emblem shape..."` The model will handle the visual transition to the End Image automatically.

**Example prompt for a logo reveal:**
> `"@Image1 -- a swirling cosmic spiral of violet and magenta plasma energy on a dark void. Camera holds steady. The spiral tightens and accelerates, pulling inward toward center frame. Light intensifies at the core. The chaotic energy crystallizes and snaps into sharp geometric letterforms -- a sleek modern logo emerges. Letters materialize with a metallic shimmer, settling into final position with a pulse of light. Deep navy background, shallow depth of field, soft bokeh particles drift and settle. Professional broadcast logo sting."`

### Key Tips

- **Think in shots, not clips** -- describe a single continuous camera move per generation
- **Anchor subjects early** -- mention the main subject in the first few words
- **Simpler is better** -- one clear action per 5-second segment beats cramming in complexity
- **Iterate** -- generate 2-3 variations with slightly different prompts to find the best take
- **Duration matters** -- 5s for tight, punchy animations; 10s for narrative beats; 15s for fuller sequences. Kling generation routes accept 3–15s.
- **Prefer longer clips** -- A single 15s generation is more visually consistent than three 5s clips. Use multi-prompt mode for complex sequences rather than generating many short clips.
- **End Image is implicit** -- never try to reference it with `@Image2`. Just describe the transition and the model handles the landing.
