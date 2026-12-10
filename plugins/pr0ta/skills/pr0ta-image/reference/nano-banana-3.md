# Nano Banana 3

Use the exact Fal route and query `models_get_defaults` before submission. The provider bills by token usage. Quote the actual inputs, resolution, reasoning level, and requested outputs before a large batch.

| Need | Fal endpoint | PR0TA entry point |
|---|---|---|
| New still, typography, transparent insert | `google/nano-banana-3` | Image Generation, `txt_to_img` |
| Edit a plate, combine references, change a masked region | `google/nano-banana-3/edit` | Image Edit or Inpaint, `edit_img`, `img_to_img`, or `ref_to_img` |
| New still informed by footage | `google/nano-banana-3/video-to-image` | Image Edit or Hybrid Shot Studio → Still from footage, `edit_img` |
| Separate an existing plate into registered raster layers | `google/nano-banana-3/layer-decomposition` | Image Edit or Hybrid Shot Studio → Layers, cutouts & maps, `edit_img` |
| Extract named objects as transparent PNGs | `google/nano-banana-3/segment` | Image Edit, Background Removal, or Hybrid Shot Studio → Layers, cutouts & maps. Use `edit_img` in unified generation. |
| Generate instance segmentation, depth, or normals | `google/nano-banana-3/dense-perception` | Image Edit or Hybrid Shot Studio → Layers, cutouts & maps, `edit_img` |
| Editable vector groups and live text | `google/nano-banana-3/svg-layering` | Image Edit, `edit_img`, optional image references |
| Enlarge an approved image | `google/nano-banana-3/upsample` | Image Editor → Upscale, `POST /api/upscale_image` with `image_url`, `projectId`, `model_id`, `resolution`, and `queue: true`. Add up to 13 more inputs in `image_urls`. |

All unified routes use `generator: "image"`. Use project asset IDs for base images, ordered still references, and source video. Send route-specific settings in `parameters` when they lack an equivalent top-level field.

## Edit and generate

- Work at 1K or 2K to establish composition, palette, and lighting. Finish an approved still with Upsample at 2K, 4K, or 8K. Fal's generation tiers are based on area and the resulting dimensions depend on the aspect ratio. Check actual dimensions and fine detail before delivery.
- Write one visible change per iteration. Start each request from the last **approved** frame and reuse the original face, product, or wardrobe references as necessary. Name each image by position and role. State the lighting, perspective, expression, or lettering that should carry through. Compare the result with the approved anchor every few turns.
- For copy, quote the exact text and specify its position, type style, color, and hierarchy. Give exact hex colors where appropriate and inspect the rendered lettering. Use Layered SVG when the designer needs editable text and groups.
- For masked edits, use a lossless black-and-white PNG at the EXIF-oriented dimensions of the first image. White is editable. Send it as top-level `mask_url` through unified generation. Compare outside the mask with the original. Composite the changed region back onto the plate when the untouched region must match pixel for pixel.
- For isolated inserts, set `background: "transparent"` with `output_format: "png"`. Inspect hair and semitransparent edges over light and dark backgrounds. Use the Segment route when extracting existing objects.
- Use `thinking_level: "minimal"` for quick look exploration, `medium` for ordinary edits, and `high` for complex layouts or ambiguous visual tasks. Enable web or image grounding only when the route supports it and the brief needs real-world visual facts.
- Edit accepts an optional PDF or video as context. Fal's direct files are capped at 15 MB for each of those inputs. Video can also be a YouTube URL. Use the dedicated Video to Image route when the clip is the main input.

## Hybrid outputs

- **Still from footage.** Give the clip a clear role and identify the moment by visible action or timestamp. State the intended framing and which references own appearance. The result is a newly synthesized still. Extract an actual frame for frame-accurate continuity or when matching plate photography exactly.
- **Layer decomposition.** Request 3–6 full-canvas layers. If you name them through `parameters.layers`, list the clean inpainted background first, then transparent foregrounds in back-to-front order. Inspect hidden-region reconstruction and recomposition against the source. `result_refs.layers` lists the ordered project assets. Open **Edit layers** on a result to reorder, move, hide, or adjust opacity and save a composite.
- **Object cutouts.** Give `parameters.objects` up to ten clear object descriptions. With similar subjects, provide a marked copy through the top-level `marked_image_url` and say what each mark indicates. `placement: "original"` keeps the objects in place for compositing. Use `"centered"` for reusable inserts.
- **Depth and normal passes.** Set `parameters.task` to `metric_depth`, `surface_normals`, or `instance_segmentation`. Provide `parameters.target` to narrow instance segmentation. These are aligned PNG passes. Depth is color encoded, normals are camera-space RGB, and instance masks use flat colors. Treat them as estimated guides. Verify registration, occlusion edges, and camera scale before using a pass to drive layout or relighting.
- **Layered SVG.** Ask for separate groups and live text by name. The editor shows a rasterized preview and the asset's **Download editable SVG** action when the companion is available. The task exposes `svg_asset_id` and `svg_url` for the editable file and `preview_asset_id` and `preview_url` when Fal supplies a separate flattened preview. Inspect grouping, lettering, and effects in your vector editor before delivery.

See [Google's launch notes](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/), [Fal's edit contract](https://fal.ai/models/google/nano-banana-3/edit/api), and [Fal's footage-to-still contract](https://fal.ai/models/google/nano-banana-3/video-to-image/api).
