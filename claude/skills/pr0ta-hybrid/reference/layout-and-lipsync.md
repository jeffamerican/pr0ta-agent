# Layout rendering and dialogue replacement

**LTX 2.5 Layout to Render** takes a clay render or playblast, one look still,
and up to three timestamped keyframes. Keep the layout's camera and blocking
as your spatial ground truth. Describe visible materials, light direction,
weather or atmosphere, and the intended action. Choose keyframes at changes
in lighting, set dressing or appearance. Each needs a different source
frame. Match the look image's composition to the framing where practical,
since the endpoint crops it to the layout. Review camera motion, blocking
and timing against the playblast. [Fal Layout to Render API](https://fal.ai/models/lightricks/ltx-2.5/layout-to-render/api)

**LTX 2.5 AlphaGen** takes the plate and optionally timestamped matte
guidance. Choose the clearest frame to identify the subject, then use
additional keyframes for occlusion or a major silhouette change. Review
fine edges, spill and motion across the matte and cutout.
[Fal AlphaGen API](https://fal.ai/models/lightricks/ltx-2.5/alpha-gen/api)

**Descript Lip Sync v2.5** takes a source video and recorded speech with a
clearly trackable face of at least 64 px. It has no prompt. Match durations
before submitting when preserving the edit is important. Choose `cut_off`
to end at the shorter input, `silence` to pad shorter audio, `loop` or
`bounce` to repeat video for longer audio, and `remap` only when the
video can be retimed within the documented range. The new speech replaces
the source audio. Check sync on consonants and the shot's ending before
placing the result. [Fal Descript Lip Sync API](https://fal.ai/models/descript/lipsync/v2.5/api)

## Finishing controls

- **HappyWan Prime**
  Use the main [HappyWan prompt guide](../../pr0ta-video/reference/happywan.md)
  for scene and reference direction. For HDR delivery, select 4K and set
  `hdr` explicitly. Verify the exported asset's color and transfer metadata
  before grading. Reference clips add billed input time.
  [Fal HappyWan Prime API](https://fal.ai/models/alibaba/happy-wan/prime/reference-to-video/api)
- **Topaz**
  On generative upscale, choose the Starlight model and begin
  with modest sharpness for a clean plate. Check edges, grain and fine
  detail across the shot. Precision and generative upscale offer 10-bit
  output. SDR-to-HDR has a separate Hyperion model choice.
  [Fal Topaz Generative API](https://fal.ai/models/topaz/upscale/video/generative/api)
  [Fal Topaz SDR-to-HDR API](https://fal.ai/models/topaz/sdr-to-hdr/video/api)
- **ByteDance Video Upscaler**
  Choose delivery resolution, frame rate and
  bit depth in the controls. Select the codec for delivery before setting
  bitrate. The bitrate target applies to the documented compressed formats.
  [Fal ByteDance Upscaler API](https://fal.ai/models/fal-ai/bytedance-upscaler/upscale/video/api)
