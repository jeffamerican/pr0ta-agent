# Meshy T3, Seed3D 3.0, SAM 3D Objects and Pixelcut Expand

- **Meshy T3 Preview**
  For text to 3D, name the individual prop, its
  silhouette, scale, construction and material boundaries. For image to 3D,
  attach a clean view with the whole asset visible. Use the separate
  `texture_prompt` for material detail and `topology` for the intended
  mesh. Use a neutral pose when planning to rig a humanoid. Check faces,
  surface normals, texture seams and optional rig output before export.
  [Fal Meshy T3 API](https://fal.ai/models/meshy/t3-preview/image-to-3d/api)
- **Seed3D 3.0**
  Attach a clear front view. Add registered back, left,
  right, top or bottom views to improve hidden-side geometry. Use the same
  subject and proportions across views. Choose geometry detail for the
  intended framing and 4K or 8K PBR textures for delivery. For retexture,
  attach the source mesh and a look image. Enable `preserve_uv` when the
  existing UV layout matters.
  [Fal Seed3D guide](https://fal.ai/seed3d-3.0)
- **SAM 3D Objects**
  Point the model at the intended object using a short
  identifying phrase, box, point, or mask. Pick the surface or silhouette
  belonging to the asset, especially when neighboring objects touch.
  Request the textured GLB for an editable mesh and check that the extracted
  object matches the intended target.
  [Fal SAM 3D guide](https://fal.ai/learn/tools/how-to-generate-3d-models-from-images-with-ai)
- **Pixelcut Expand**
  Submit an image and explicit left, top, right and
  bottom padding. Use zeros on sides that should stay fixed. The route has
  no prompt. Review the filled border for scene and lighting continuity.
  [Fal Pixelcut Expand API](https://fal.ai/models/pixelcut/expand/api)

**Bria Upscale Exact** uses either a scale factor or an explicit width and
height. Supply both output dimensions when you need a delivery size. Match
their ratio to the source and review any labels or fine edges at 100%.
[Fal Bria Upscale Exact API](https://fal.ai/models/bria/upscale/image/exact/api)
