# Muse Video 2

Use Muse Video 2 for audiovisual scenes, dialogue, continuity from approved
stills, clip edits and continuations. Fal uses `meta/muse-video-2/*`. MuAPI
offers equivalent creation modes and lower-priced text/reference routes.
Check the selected route's settings. Both providers document 720p video with
sound. The generation routes support 4–30 seconds.

Fal accepts up to 31,964 prompt characters for Image to Video and 32,000
for Text to Video, Reference to Video, Edit, and Continue. Keep a scene brief
as short as the action and sound allow. [Fal Image to Video API](https://fal.ai/models/meta/muse-video-2/image-to-video/api)

- **Text to video**
  Brief the scene with cast, setting, blocking, texture,
  camera and sound. For multiple shots, give each a time span and call out
  the cut. Quote the speech verbatim and name the speaker. Specify audible
  details, including when the scene calls for room tone and effects only.
- **Image to video**
  The attached frame supplies opening composition and
  appearance. Write a compact direction for action, evolving light, camera,
  sound and the intended ending.
- **Reference to video**
  Bind approved images as `@Image1`, `@Image2` in
  upload order. Assign a specific job to each. The Fal route accepts up to
  20 images and 5 audio references. Use `@Audio1` to identify a voice, piece
  of music or literal audio segment. Say whether it supplies voice qualities
  or exact recorded content. For an opening-frame anchor inside a mixed
  reference request, explicitly identify the first frame.
- **Edit**
  Identify the source in Fal's ordered `@Video1` list and the look
  references separately. Choose a well-defined clip-wide change and spell out
  what carries through. Restore the original audio in post if it must match
  exactly. Check source format and frame rate against the Fal API.
- **Continue**
  Prompt the action beginning at the source's final frame. Use
  an explicit cut and establish the next location when changing scenes. Fal
  returns the new segment. Repeat the approved identity and voice references
  on follow-on clips. Lay one continuous score in the edit when extending a
  sequence across several generations.

A prompt could read as follows.

> 0–4s: Medium handheld shot of the ceramic restorer from @Image1 at her
> worktable. She rotates a chipped bowl toward the lamp. The fan hums and a
> brush touches the bench. 4–8s: Hard cut to a close-up of the crack. The
> restorer says once, "That's the original seam," in the voice from @Audio1.
> Finish as she lowers the bowl into the foam cradle.

[Fal Muse guide](https://fal.ai/learn/devs/muse-image-2-and-muse-video-2),
[Meta Model API](https://dev.meta.ai/docs/muse-video),
[MuAPI workflow guide](https://muapi.ai/muse-video).
