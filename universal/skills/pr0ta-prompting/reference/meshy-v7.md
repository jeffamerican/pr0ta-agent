# Meshy v7

Meshy image-to-3D is input-authority work more than prose prompting. The optional `texture_prompt` describes materials and surface appearance; it does not repair weak geometry references.

| Operation | Input/prompt order | Critical rule |
|---|---|---|
| Single image | whole unobstructed object → front or three-quarter view → plain background → neutral light → optional texture/material description | The silhouette must be legible. Use pose controls only for clearly humanoid subjects. |
| Multi-image | same subject → 2–4 distinct 45–90° views → consistent scale/style/detail → neutral light/background → optional texture/material description | Keep the object centered and identical across views; prefer front, side, three-quarter, and rear coverage. |

Use sharp references around 1040×1040 or larger when available. Avoid cropping, occlusion, duplicate angles, cluttered backgrounds, specular glare, inconsistent scale, or views of different objects. Use `texture_prompt` only when `should_texture` is enabled; describe the desired material directly and do not invent a negative-prompt field.

Official sources: [Meshy Image to 3D](https://help.meshy.ai/en/articles/9996860-how-to-use-meshy-image-to-3d), [Meshy Multi-View](https://help.meshy.ai/en/articles/12634481-how-to-use-multi-view), [Meshy texture prompting](https://help.meshy.ai/en/articles/12127474-revamping-model-texture-with-text-prompt-or-image-upload).
