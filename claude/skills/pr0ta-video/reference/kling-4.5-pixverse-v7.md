# Kling 4.5 Preview and PixVerse V7

## Kling 4.5 Preview

Use Fal `kling/v4.5-preview/*` or MuAPI `muapi/kling-4.5-*` for text and
first/last-frame generation. Start from a clear subject, plausible sequential
action and one motivated camera movement per beat. With a frame anchor,
describe the change and how the take lands. Quote short lines with a speaker
and specify the desired ambient cues. Use elapsed times for a long scene and
leave room for the subject's actions and lines to play.

For [Fal Kling 4.5 reference video](https://fal.ai/models/kling/v4.5-preview/reference-to-video/api),
select `kling/v4.5-preview/reference-to-video` with `ref_to_vid`. Send one to nine images in
`image_urls` and assign each a role in order, such as “@Image1 crosses the courtyard in @Image2.”
Use 3–45 whole seconds. Each side must be at least 300 pixels, with ratios from 2:5
through 5:2 and at most 30 MB per file. Respect the returned `draft_expires_at` deadline.

Choose 480p to review a reusable draft. Finish the accepted take at 1080p
within 14 days. Use PR0TA's finish operation on the saved draft asset.
Fal requires its returned `draft_id`; MuAPI requires its original
`request_id`. The finish uses the accepted take and takes no new prompt.
An edit to the creative direction calls for a fresh draft.

[Fal Kling 4.5 guide](https://fal.ai/kling-4.5),
[MuAPI Kling 4.5 API](https://muapi.ai/kling-4.5).

## PixVerse V7

Use MuAPI `pixverse-v7-text-to-video` to stage an original shot,
`pixverse-v7-image-to-video` to animate one frame, and
`pixverse-v7-reference-to-video` for a mixed-reference scene. Set 3–60 seconds
and 480p, 720p, 1080p or 2K as delivery fields. I2V takes its aspect ratio
from the image.

Describe the subject, motion, camera and atmosphere. On the reference route,
bind the ordered `@Image1`, `@Video1`, and `@Audio1` attachments to
individual jobs. The limits are 30 images, 5 videos and 5 audio clips. Quote
dialogue and state the sound perspective when native audio is requested
(`generate_audio_switch`). Reference video adds billable input duration.

[MuAPI PixVerse V7 API](https://muapi.ai/pixverse-v7).
