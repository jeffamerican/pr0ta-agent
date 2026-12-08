# HappyWan on Fal

HappyWan is an economical choice for audiovisual drafts, last-frame landings, and longer single-pass clips. Seedance 2.5 stays ahead in the curated pin order. Prefer the best fit for the shot and quote the exact request before choosing between them.

| Need | `alibaba/happy-wan/` suffix | Unified mode |
|---|---|---|
| New clip from text | `text-to-video` | `txt_to_vid` |
| Animate a first frame, land on a last frame, or use both | `image-to-video` | `ref_to_vid` |
| Bind images, video, and audio by role | `reference-to-video` | `ref_to_vid` |
| Change an existing clip at its source duration | `edit-video` | `video_to_video` |
| Continue an existing clip and receive the new segment | `extend-video` | `extend_video` |

Use `generator: "video"` and query `models_get_defaults` for the selected endpoint. Prefer project asset IDs for source media. For frame anchors use `start_image_asset_id` and `end_image_asset_id`. For numbered references use `reference_image_asset_ids`, `reference_video_asset_ids`, and `reference_audio_asset_ids` as the route allows. For edit and extend use `video_asset_id` for the source. Set `generate_audio: false` for silent output. Keep an original production audio track separately when it must survive unchanged.

## Plan the shot

- Draft at 480p with 4–8 seconds to check blocking, camera, and sound. Move to 720p or 1080p and a longer duration after approving the direction. Generative routes accept 2–45 whole seconds. Use a fixed duration when an edit or quote depends on exact length. Auto lets Fal pick the output duration.
- Write actions in sequence. For a longer take, state which action starts the shot, how the camera follows it, and what ends the shot. Give dialogue to named speakers and place sound cues against visible action.
- In reference mode say `Image 1`, `Video 1`, and `Audio 1` to bind list order. Assign a single role to each attachment. The reference route accepts up to 50 images, 10 videos and 10 audio clips. Video references total at most 45 seconds. Audio references are WAV or MP3 and also total at most 45 seconds.
- In Hybrid Shot Studio choose **Video edit** and HappyWan for an economical plate-guided pass. The foreground clip is `Video 1`; the plate is an appearance reference. Say which parts of the performance, timing and camera must carry through. Inspect the returned take before replacing the source in Post.
- In edit and extend the source is `Video 1`, with up to nine extra clips numbered from `Video 2`. Count the source in the 45-second combined video input limit. Fal's extend route takes video references. Use a short tail when possible, and place the returned segment after the source in Post. Check the join for repeated motion, an audio gap, or a change in framing.

## Budget

Fal prices by resolution. Text and first/last-frame routes bill output seconds. Reference, edit, and extend also bill their input video seconds at the output resolution. A five-second continuation from a four-second source bills nine seconds before any extra video references. Quote through `generation_submit(quote_only=true)` or `GET /api/crew/model_pricing?model_id={model_id}` for the current model rates, especially before long passes or a large batch.

See [Fal's HappyWan launch and endpoints](https://fal.ai/happy-wan), [reference schema](https://fal.ai/models/alibaba/happy-wan/reference-to-video/api), [edit schema](https://fal.ai/models/alibaba/happy-wan/edit-video/api), and [extend schema](https://fal.ai/models/alibaba/happy-wan/extend-video/api).
