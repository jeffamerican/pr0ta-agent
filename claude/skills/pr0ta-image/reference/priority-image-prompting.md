# Prompting Nano Banana, GPT Image, H3 Image and Seedream

Resolve the exact generator or editor first. For a new image, give the deliverable and its use, then subject, composition, lighting, material and exact text. For edits, identify the base image, each reference's role, the visible change and the details to preserve. Keep size, mask, transparency, output format and sample count in their request fields when available.

## Nano Banana 3 and Nano Banana Pro

For Nano Banana 3, use the [route guide](nano-banana-3.md) for masks, transparent PNG, SVG layers, and stills from footage. Work in deliberate steps. Establish composition in a base image, then apply one change per turn. For a text-heavy design, quote every line, describe reading order and spacing, and specify separate text and object groups for editable SVG. Review rendered copy visually, including diacritics and small labels.

For Nano Banana Pro, build a coherent art direction brief with the intended visual hierarchy, viewpoint, material, and lighting. When editing, attach the approved plate first and describe how each other image contributes. Hold geometry, perspective, branding and lighting explicitly. The Fal Pro edit route accepts high thinking and 1K/2K/4K tiers. Use conversation history only when the integration exposes the intact provider history, otherwise attach the current approved image.

> Create a vertical transit exhibition poster. Use the brass station clock from Image 1 and the graphite crosshatch texture from Image 2. The clock fills the center third. The heading reads “LAST TRAIN” in condensed cream type, once, at the top. Leave clear breathing room below it. Maintain the clock's lettering and proportions.

[Google Nano Banana 3 best practices](https://docs.cloud.google.com/gemini/platform/models/capabilities/gemini-image-generation-best-practices) · [Google Nano Banana Pro prompting](https://blog.google/products-and-platforms/products/gemini/prompting-tips-nano-banana-pro/) · [Fal Pro edit](https://fal.ai/models/fal-ai/nano-banana-pro/edit/api)

## Nano Banana 2.1 Edit on Fal

Name the edit plate and identify each attachment by its role. Use an optional PDF for specific pages, layouts or brand rules and an optional video for a particular moment or visual detail. Still images are optional when either context input is present. Fal accepts one PDF and one video of up to 15 MB each, with a separate YouTube URL option for video. Specify which details to carry through from the plate or context and name the single visual deliverable.

Put durable style and output constraints in `system_prompt` and the requested change in `prompt`. Each supports up to 50,000 characters. Start with `thinking_level: "medium"` and compare `"high"` on a crowded composition or a reference reconciliation problem. Set `num_images` from 1 to 4, and use `limit_generations` to restrict each round of prompting to one result. Inspect the returned `usage` for input, reasoning/text output, image output, and USD list price. [Fal Nano Banana 2.1 Edit](https://fal.ai/models/google/nano-banana-2.1/edit/api)

> Use the uploaded still as the composition. Repaint only the sign above the entrance using the type and palette on page 3 of the PDF. Match the baseline to the existing sign. Preserve the glass reflections and the storefront lettering.

## GPT Image 2.6 Flare and Sunburst

Compare Flare for fast look exploration and Sunburst for difficult layout, detail or edits. Hold prompt, dimensions, references and render quality fixed when comparing variants. In Fal's API, `reasoning_effort` controls planning and `quality` controls rendering detail. Hold render quality fixed when diagnosing layout, and hold reasoning fixed when diagnosing texture or small type. Use a numbered object-and-label list and stated spatial relationships for diagrams. Ground a graphic in literal labels and shapes.

For a surgical edit, identify the first image as the plate and the exact part to change. Use supported transparent markup to point at the target or indicate the new location, and describe what the annotation means. Select the distinct mask control when you need an editable region. Verify the unchanged area against the plate before accepting.

> In Image 1, replace only the scratched acrylic faceplate with clear matte glass from Image 2. Retain the four screw holes, brand mark, camera angle and warm reflection. Keep the lower-right service sticker legible.

[OpenAI 2.6 prompting guide](https://developers.openai.com/api/docs/guides/image-prompting?model=gpt-image-2.6) · [Fal Sunburst edit contract](https://fal.ai/models/openai/gpt-image-2.6/sunburst/edit/api)

## MiniMax H3 Image and Seedream 5.5

**MiniMax H3 Image.** Use concrete photographic or design language: viewpoint, subject placement, light, color and surface. On an exact art-directed T2I brief, compare a pass without optional expansion when layout or copy drifts. Inspect the expanded prompt if the route returns it. For edits, describe the base plate and each donor image in order. Keep performance or lens instructions in the video brief when animating the approved still with H3 Max. [Fal H3 Image](https://fal.ai/minimax-h3-image) · [Fal H3 Image edit](https://fal.ai/models/minimax/h3-image/edit/api)

**Seedream 5.5.** Start with the primary goal as one sentence. In an edit, say where the change happens and name concrete components to hold. For blends, state which image provides identity, composition, surface or light. On ModelArk, use a marker only when the selected operation supports interactive editing. For separate layers, name the clean background and the visible objects to isolate, then check occluded regions and recomposition. Use the route's size contract. MuAPI's edit guide specifies up to 3K and a fixed ratio at 3K. [ModelArk image tutorial](https://ai.byteplus.com/ark/region%3Aap-southeast-1/docs/image-generation-tutorial) · [MuAPI Seedream edit](https://muapi.ai/playground/seedream-5.5-edit) · [Fal Seedream edit](https://fal.ai/models/bytedance/seedream/v5.5/edit/api)

> Use Image 1 as the composition. Swap only the fabric on the left chair for the rust-colored weave from Image 2. Follow the original folds and seams. Preserve the window lighting, the far chair and the floor shadows.

For all four families, review exact text, identity, composition, texture and unintended edits at delivery size. For transparent results, inspect the alpha edge over light and dark. Use the approved reference to reset if repeated edits drift.
