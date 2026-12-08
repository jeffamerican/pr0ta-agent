# Edited stills, rough composites, and synthetic coverage

Start with the approved source, shot intent, and deliverable. Resolve the route
in `models_list`, read `models_get_defaults`, and quote against the project
asset and exact controls. Editor availability can differ by platform version.

| What you already have | What you need | Route to look up |
|---|---|---|
| A keeper shot and a precise visual change | Carry a color, wardrobe, prop, or look change through the shot | LTX 2.5 Shot Edit |
| A moving rough composite with the foreground, background, and camera already placed | Unify lighting, edges, reflections and contact shadows | LTX 2.5 Compositing |
| One source frame, a layout sketch, or approved appearance references | Author a still to review before spending on a video pass | FLUX 3.1, Ideogram 4.6 Edit, or Fal Nano Banana 3 Edit |
| A horizontal cut approved for social adaptation | Reframe to a new vertical take with optional styled captions | VEED Reframe |
| A new synthetic shot that needs bolder motion and contrast | Generate with text, an opening frame, or role-bound references | MuAPI Wan 3.0 Spicy, if that exact workflow is available |

## Shot Edit

Probe the source and trim at editorial cuts. The Fal contract accepts constant
20–30 fps, up to 241 frames, a 1920-pixel long side, a 1080-pixel short side
and a 200 MB source. Choose a readable frame where the target is visible and
edit it at the source aspect ratio. Add another only to clarify an occluded
object, a turn, or a lighting change the first still cannot show. Each of the
1–10 images needs a distinct time in seconds from the start of the submitted
clip. The provider rounds to source frames and requires the still ratio within
1% of the clip. If the cut starts 18 seconds into a longer clip, a still at
20 seconds in that original belongs at 2 seconds in the trimmed submission.

Describe the change shown in the edited still and name what the shot keeps.
For example, change the coat material to matte olive cotton while keeping its
fit, the actor's movement, and the light direction. Start with the default
strength, then use a lower setting when a reviewed result affects surrounding
detail. Compare early, late and occluded frames to the source. Verify actual
timing and audio streams before replacing a take. Keep the approved production
sound on a separate track while evaluating the result.

## Compositing

Assemble the rough shot first. Position the layers, solve tracking and
occlusion, and establish motion, scale and perspective. Export the rough
composite with its intended timing. The endpoint takes that video and returns a
cohesion pass. Review contact shadows, edges, texture and reflections in motion,
and compare timing and audio with the rough. Keep exact graphics, QR codes,
small UI and contractual product labels in an editable overlay for final
placement after the generative pass.

Trim the rough to at most 20 seconds and 100 MB. Use constant 20–60 fps and
check the provider's resolution-specific frame ceiling. For example, at 2160p
the 185-frame limit is more restrictive than the 20-second limit.

## Still authoring and synthetic shots

Use [Nano Banana 3](../../pr0ta-image/reference/nano-banana-3.md) for
footage-guided look stills, masked plate corrections, clean backgrounds, and
transparent foreground inserts. Start with an extracted source frame for
precise alignment. Give a rendered structure pass framing and geometry
authority and a photographic plate appearance authority. For layer
decomposition, inspect contact shadows, occlusion edges, and newly revealed
backgrounds before recompositing.

- Use FLUX 3.1 layout regions for previs, storyboard frames, key art, or look
  plates when placements matter. Label objects and refer to the labels in the
  prompt. Use the source and target regions for a move and the source region
  alone for removal. Reuse the same approved face, wardrobe and prop images
  through sequential coverage. Compare neutral faces, silhouettes, logos and
  continuity landmarks between approved frames.
- Use Ideogram 4.6 Edit for a small targeted repair with a mask. High precision
  with an automatic context window derives the region from that mask; account
  for seams and shadows when drawing it. Supply a matching-size mask with black
  for the edit and white for preservation. With a mask, attach up to three
  extra references. Review the protected area as well as the repair.
- Use Fal Nano Banana 3 Edit when a short source clip or design PDF supplies
  useful visual context for key art, where that input is exposed. Check visible
  details against the source and leave the background plate matched to the
  source lens and perspective.
- Use Wan text-to-video for a standalone synthetic shot, image-to-video to
  lock the opening composition, and reference-to-video when the shot needs
  approved identities or other reference media. Describe what each reference
  controls in its submitted order. Review a motion test before committing to
  expensive coverage, especially for fine hand action or continuity-critical
  performances. Choose native audio deliberately and check it before placing
  the shot under the approved mix.

## Build a reusable object from references

For a synthetic prop or an element to insert into a real plate, start with
Hunyuan 3D v3.6 Image to 3D when you have an approved front image. Add any
matching angles by name. Use stills of the same object, with consistent
silhouette and materials. Use **From a description** in the 3D editor or
`generation_submit` with `mode: text_to_3d` for early shape exploration
when no approved look plate exists. Use geometry-only for a blockout and a
textured PBR mesh when it has to take a new light. Inspect the imported GLB
under a neutral light, check real-world scale and floor contact, then render
it through the matched shot camera before it goes into the rough composite.

If the imported prop needs articulated motion, use Hyper3D Rigging on the
approved mesh. Choose the body template from its anatomy and request one
compatible stock motion to audition. In Previs, browse motions by body type
and name. For an agent submission use `generation_submit` with `generator: 3d`,
`mode: animate_3d`, model `hyper3d/rigging`, and `model_asset_id`. Pass the
template and selected `animation_presets` in `parameters`, or omit clips for
a rig-only GLB. Inspect joints, silhouette, floor contact, and any looping
root position before using the animated take to guide a hybrid shot.

## Finish the chosen take

For a vertical derivative, look up VEED Reframe in `video_reframe_model`.
Use an export of the approved horizontal cut. Check speaker changes, the crop
at cuts, and space for captions and overlays. Turn provider captions off when
Post will author captions on a track. Keep the approved sequence for later versions.

For restoration, quote FlashVSR+ against the source dimensions and cadence.
Try Turbo on a short section, then compare Base on the same frames when edges
or fine detail matter. Start with 2× and enable audio preservation if the take
needs its audio. Lower temporal compression only when motion breaks up and the
comparison warrants the higher quote. Inspect specular highlights, faces,
lettering, motion at cuts, and the rendered clip's actual audio and duration.

For an EXR finishing pipeline, use **Interpolate an OpenEXR sequence** in
Video Upscale. Upload one shot of flat ACES2065-1 or ACEScg RGB(A) frames with
matching data windows, verify playback order, and choose one to four inserted
frames. Choose the known color space for untagged ACEScg frames. The ZIP
contains the original files, inserted EXRs, and a manifest marking each frame.
Check alpha edges, speculars, and motion on the inserted frames through the
same display transform. Assemble the sequence at the intended delivery rate
and line up the approved audio in Post. Use the loop option only when the
first and last frames are meant to be neighbors.

Sources: [Fal Shot Edit](https://fal.ai/models/lightricks/ltx-2.5/shot-edit/api),
[Fal Compositing](https://fal.ai/models/lightricks/ltx-2.5/compositing/api),
[Black Forest Labs FLUX 3.1](https://bfl.ai/blog/flux-3-1),
[Fal FLUX Edit](https://fal.ai/models/blackforestlabs/flux-3.1/edit-image/api),
[Fal Ideogram Edit](https://fal.ai/models/ideogram/v4.6/edit/api),
[Fal Nano Banana Edit](https://fal.ai/models/google/nano-banana-2.1/edit/api),
[MuAPI Wan Spicy](https://muapi.ai/wan-spicy),
[Fal Hunyuan 3D v3.6](https://fal.ai/models/hunyuan-3d/v3.6/image-to-3d/api),
[Fal Hyper3D Rigging](https://fal.ai/models/hyper3d/rigging/api),
[Fal FlashVSR+](https://fal.ai/models/openimaginglab/flashvsr-plus/api),
[Fal RIFE for EXR](https://fal.ai/models/fal-ai/rife/exr/api).
