# Seedance 2.6

Choose the current 2.6 tier for text, keyframe, omni reference, edit and
extension workflows. Check `models_get_defaults` for the exact provider ID.
Keep a saved 2.5 draft on its original route when finishing it. Use the
2.5 guide for 480p, 2.5 Flash and saved 2.5 workflows.

The current 2.6 routes render directly. A 720p take has no native draft ID.
Generating at 1080p or 4K costs another render and can change the take.
For a draft you can finish later, choose a Seedance 2.5 route whose
`models_get_defaults` response includes `draft_mode` before generating.

| Provider | Workflows | Contract |
| --- | --- | --- |
| Fal | `bytedance/seedance-2.6/text-to-video`, `image-to-video` and `reference-to-video` | 720p, 1080p, 4K. 4–30 seconds or auto. The image route accepts an optional ending frame. The reference route uses `task` to choose reference, editing or extension. Up to 30 images, 10 clips and 10 audio references, 50 total. |
| BytePlus ModelArk | `byteplus/seedance-2.6-*` for text, first frame, first/last, reference, edit and extend | 720p, 1080p, 4K. 4–30 seconds or model-selected duration. Typed references include up to 30 images, 10 videos and 10 audio clips, 50 total. First/last frame, edit and extension inherit the source aspect ratio. |
| MuAPI | `muapi/seedance-2.6-*` in standard, Intl and Spicy tiers | 720p, 1080p, 4K. 4–30 seconds for generated takes. The live reference schema allows 10 images, 5 clips and 5 audio references. The source-based modes have their own separate IDs. Use Spicy when explicitly selected for the job. |

## Write the shot

Order the direction by subject, visible action, environment, look, camera and
sound. Give multi-shot beats time ranges that fit the selected duration. A
one-shot prompt can omit the time ranges. Describe an observable final state
and specify the camera behavior at changes of scale or angle. Give each
speaker a short quoted line, an action cue, and an audible tone. Set
`generate_audio` on routes that expose it. Specify room tone and effects in
the shot direction.

- **Text**
  Start with who is present and the key action. Stage each beat with
  framing, blocking and light source. End on a specific composition.
- **First frame or first/last**
  Attach the approved anchors in sequence.
  Describe the subject and camera moving from the opening toward the final
  composition. Reserve explicit dialogue for a beat with enough screen time.
- **Omni**
  Bind each attachment after final ordering. Fal and MuAPI document
  one-based `@Image1`, `@Video1`, and `@Audio1` references. Assign a clear
  job per attachment. For example, `@Image1` supplies wardrobe, `@Video1`
  supplies pan timing, and `@Audio1` supplies vocal delivery. On ModelArk,
  give each attachment its typed role and identify it by media type and order.
- **Edit**
  Name the source and exactly what changes. State the framing,
  acting, timing, and any audible details that must hold. Place changes at
  specific moments when needed. The output uses the source timing on the
  documented edit routes. Review the resulting picture and sound against the
  plate before cutting it in.
- **Extend**
  Describe the next action from the last frame and the next
  camera beat. Name the specific visual or audio anchors that continue.
  Inspect the join and verify whether the chosen route returns the new
  segment or a combined clip before placing it on the timeline.

An 8-second reference shot could read as follows.

> @Image1 supplies the courier's indigo coat and satchel. @Video1 supplies
> the slow lateral camera move. 0–4s: Follow the courier left to right under
> the covered market as daylight flickers through the slats. 4–8s: She stops
> at the closed florist's stall, takes one breath, and says, "They moved it
> again." Hold the medium profile as the satchel settles. Sound is footsteps,
> market ventilation and the spoken line.

## Diagnose the take

- For drift across a long take, restate subject, screen direction and set at any intended cut. For one continuous shot, describe where the camera starts, what subjects cross its path, how it follows them and where it stops. Put a timestamp on a cut only when the cut is intentional.
- For cross-contamination between references, simplify to the essential identity, motion and sound anchors. Say which aspect of the driving clip should transfer and what the still owns. Keep the total reference counts for the chosen provider.
- For uncontrolled edits, use a short source segment and time-box one change. Specify the plate's visible relationships and audible events to preserve. If picture timing must be frame-exact, compare the result to the plate and composite the edited region when necessary.
- For extension, prompt the new beat at the cut point and tell the model what the subject is already doing. Give room tone and movement sound a continuous tail. Compare the last source frames and the head of the returned segment before assembly.
- For a final pass, establish duration and aspect ratio at 720p or 1080p, then send the approved brief and anchors at 4K. A new generation can vary. Review identity, action, fine type, lip sync, and aspect-specific delivery dimensions. For ModelArk, choose the documented MOV workflow when continuity or post requires its codec and chroma handling.

[ModelArk tutorial](https://ai.byteplus.com/ark/region%3Aap-southeast-1/docs/seedance-2-5-and-2-6),
[ModelArk linked prompt-writing guide](https://ai.byteplus.com/ark/region%3Aap-southeast-1/docs/seedance-2-5-prompt-guide),
[Fal reference API](https://fal.ai/models/bytedance/seedance-2.6/reference-to-video/api),
[MuAPI workflow guide](https://muapi.ai/seedance-2.6),
[MuAPI OpenAPI](https://api.muapi.ai/docs).
