# Google Gemini Omni Flash 1.2 on Fal

Use the 1.2 routes for new work. Version 1.1 is deprecated. Check the selected route with `models_get_defaults` before submitting.

| Fal model ID | PR0TA workflow | Fal inputs and limits |
|---|---|---|
| `google/gemini-omni-flash/v1.2/text-to-video` | `txt_to_vid` | `prompt`, 3–15 seconds |
| `google/gemini-omni-flash/v1.2/image-to-video` | `ref_to_vid` | `prompt` and `image_url`, 3–15 seconds or at most 10 with `end_image_url` |
| `google/gemini-omni-flash/v1.2/reference-to-video` | `ref_to_vid` | `prompt` plus at least one reference in PR0TA. Up to 10 `image_urls` and 3 `reference_video_urls`, each video at most 15 seconds. Output is 3–15 seconds. |
| `google/gemini-omni-flash/v1.2/edit` | `video_to_video` | `prompt` and `video_url` of at most 15 seconds. Output duration follows the source. |
| `google/gemini-omni-flash/v1.2/extend` | `extend_video` | `prompt` and `video_url`. Uses the final 10 seconds of the source and appends 3–10 seconds. |
| `google/gemini-omni-flash/v1.2/upscale` | Video Upscale | `video_url` of at most 15 seconds. Choose `720p`, `1080p`, or `4k` above the source resolution. |

Text, image and reference generation default to 8 seconds at `720p`, accept `360p`, `720p`, `1080p`, and `4k` at `16:9` or `9:16`, and produce native audio. Edit accepts `resolution` and exposes no duration, aspect-ratio, reference-image or audio controls. Upscale defaults to `1080p`.

Use canonical project asset IDs for media already in PR0TA. Send `start_image_asset_id` and optional `end_image_asset_id` for image animation, ordered `reference_image_asset_ids` and `reference_video_asset_ids` for reference generation, or `video_asset_id` for a source clip. PR0TA resolves these assets to signed URLs. Use direct URL fields for externally hosted media that Fal can access.

## Prompting

Write the shot in playback order. Start with framing and setting, then describe subject motion, camera, dialogue and physical sound, and the end state.

For image animation, let the opening image establish composition and appearance. Describe the motion after frame zero and how the shot reaches the supplied closing image.

For reference generation, settle the order of the arrays first. Bind each image or video with a zero-based `<IMAGE_REF_N>` or `<VIDEO_REF_N>` tag. For example, `<IMAGE_REF_0>` supplies the costume and `<VIDEO_REF_0>` supplies the camera movement. The route accepts image and video references.

For Edit, use the verified source clip. Describe the approved color, placement or material in the prompt. Request one change, locate it in space and time, and state what to preserve in the source performance. If Google declines a request, preserve the provider receipt and its stated reason.

Inspect duration, resolution, reference adherence, dialogue, and sync before editorial use. Index speech-bearing results using the `pr0ta-audio` workflow.

Fal API schemas [Text to Video](https://fal.ai/models/google/gemini-omni-flash/v1.2/text-to-video/api), [Image to Video](https://fal.ai/models/google/gemini-omni-flash/v1.2/image-to-video/api), [Reference to Video](https://fal.ai/models/google/gemini-omni-flash/v1.2/reference-to-video/api), [Edit](https://fal.ai/models/google/gemini-omni-flash/v1.2/edit/api), [Extend](https://fal.ai/models/google/gemini-omni-flash/v1.2/extend/api), and [Upscale](https://fal.ai/models/google/gemini-omni-flash/v1.2/upscale/api).
