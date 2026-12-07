# Draft to Final

Some video models can render a cheap **draft** first and then **finish** that exact draft at full quality. The final keeps the draft's composition, motion, prompt, references, seed, duration and aspect ratio; only the resolution goes up. Use drafts to iterate on prompts and references at a fraction of the final cost, and pay the full rate only for shots someone has approved.

## Does the resolved model offer drafts?

Resolve the model the usual way (`models_preferred` for the shot's modality), then call `models_get_defaults` with that model id. If the response has a `draft_mode` block, the model supports drafts:

```json
"draft_mode": {
  "draft_resolution": "480p",
  "final_resolution": "1080p",
  "final_resolutions": ["1080p", "4k"],
  "expires_after_days": 14,
  "unsupported_tasks": ["edit", "extend"],
  "draft_request": {"draft": true},
  "finalize_request": {"generator": "video", "mode": "finalize_draft", "draft_asset_id": "<draft video asset id>"}
}
```

BytePlus ModelArk Seedance 2.5 and fal Seedance 2.5 (standard and US) support native 1080p or 4K completion. New fal drafts expire after 14 days. ModelArk drafts created on or after 2026-10-28 02:00 UTC have 14 days; older drafts keep their original deadline. MuAPI completes drafts at 1080p or 4K on resolution-selectable routes within seven days. Send the saved draft ID and the requested resolution on the original endpoint. [MuAPI Omni Reference API](https://muapi.ai/playground/seedance-2.5-omni-reference/api) Always use the saved asset's `draft_expires_at`.

For a native 4K finish, submit `{"generator":"video","mode":"finalize_draft","draft_asset_id":"<asset>","resolution":"4k"}`. Keep the original provider/model; PR0TA resolves its saved provider draft state. Fal's opaque `draft_id` is not its queue request ID. Native completion reuses the draft, without an upscale job. 1080p and 4K have separate finish claims and prices; retries of the same resolution join existing work. BytePlus 4K stays available with unknown pricing: the person approves each exact paid request; no zero or guessed price is substituted.

No `draft_mode` block means no drafts: generate normally. Never send `draft: true` to a model without the block; the request is rejected with a 400.

### Standalone previews are separate generations

A `-480p` model or `resolution: "480p"` alone does not make a native draft.
Call it a **480p preview**, not a draft you can finish. `models_get_defaults`
returns `preview_mode` for PR0TA's fixed 480p Seedance routes, including whether
there is a native draft alternative. For reference generation intended for
finishing, select that alternative and explicitly send `draft: true`; edits and
extends cannot use it. Keep an explicitly selected preview route unless the
person chooses to change workflows.

Check `tasks_get` → `metadata.provider_request`: `model_id` and `endpoint`
identify PR0TA's submitted route even if the provider's receipt says `unknown`;
`render_workflow.kind` distinguishes `native_draft`, `standalone_preview`,
`draft_finalize`, and `direct`. Only `native_draft` is finishable. Confirm the
completed asset's draft labels and provider task id before promising a finish.

## When to draft

Drafting is the default way to explore. On a model that offers drafts, draft first whenever any of these hold (the Video editor's Draft toggle likewise starts on for every draft-capable model, and the Production Queue drafts first on them):

- The shot is new, or its prompt or references changed since the last approved take.
- You expect more than one attempt (blocking, camera move, performance, continuity with neighbouring shots).
- The user wants to see options before spending on finals.

Generate the final directly, without a draft, when the shot is already approved in substance and one attempt will do, or when the task is a video **edit** or **extend** (drafts do not cover those).

Rule of thumb: a draft plus its final costs a little more than a single direct final, so drafting pays off as soon as a shot takes two or more attempts.

## Step 1: generate the draft

Send the normal generation request with `draft: true`. Everything else is the same as a normal request: prompt, references, duration, aspect ratio, seed.

```json
{
  "generator": "video",
  "mode": "ref_to_vid",
  "model": "<resolved model id>",
  "prompt": "...",
  "reference_image_asset_ids": ["..."],
  "duration": 5,
  "aspect_ratio": "16:9",
  "draft": true
}
```

- The platform renders at the model's `draft_resolution` (480p) regardless of any `resolution` you send.
- The resulting video asset is labelled `draft: true`, tagged `DRAFT`, and carries `draft_expires_at` (ISO time).
- Asset-list summaries may omit a long opaque provider draft ID. The saved draft markers and asset ID still support finishing: the server loads the original provider state. Do not regenerate just because a summary omits that ID.
- Get the draft's asset id from the finished task's `result_refs.asset_id` (`tasks_get`).

## Step 2: review the draft

Treat a draft as a proposal, not a deliverable.

- Show it to the user, or check it against the shot's intent: framing, blocking, continuity with adjacent shots, performance, the reference identities.
- If a correction is requested, change the prompt or references and make a **new draft** within that authority. QC findings alone do not authorize a new generation or repair.
- A user can accept a flagged working draft and request its native finish. Finish that exact accepted take, disclose the remaining findings, and retain their acceptance. Finish approval does not by itself approve final delivery.
- Never finish a draft the user has not accepted when the user asked to review takes.
- Drafts are low resolution: judge composition, motion and performance, not fine texture or text legibility.

## Step 3: finish the approved draft

```json
{
  "generator": "video",
  "mode": "finalize_draft",
  "draft_asset_id": "<approved draft asset id>"
}
```

- Send nothing else about the shot. The final reuses the draft's model, prompt, references, seed, duration and aspect ratio. Sending `prompt`, `duration`, `aspect_ratio`, `seed`, `resolution` or any reference field is rejected with a 400. To change any of them, make a new draft.
- `model` is optional; if present it must match the draft's model.
- `output_format` may be set when the model's schema offers it (for example `mov`).
- The final renders at the requested supported `resolution`, or the asset's saved `final_resolution` and is labelled `finalized_from_draft_asset_id`.
- A draft is finished once, whichever path asks. A second finish request joins the one under way: its task comes back with `deduplicated: true` and `draft_finish: "rendering"`. If the final already exists, the response is `draft_finish: "finished"` with its `final_asset_id`. Neither is billed again.

## Finishing the cut

Drafts are for iterating; what ships is finished. Only the drafts that play in the final cut are finished; alternates and outtakes stay drafts.

- The project setting **Finish drafts at full quality** (Settings → General) is on by default; a mission can override it in its settings drawer. `post_drafts_list` reports it as `finish_drafts`.
- Before you present a cut as final, call `post_drafts_list(sequence_id)`. Each draft clip has a `state`: `to_finish` (with its `credits`), `rendering`, `finished` (a final exists but the cut still plays the draft) or `expired`. `credits` is the price of finishing every `to_finish` draft. `slow_motion` lists clips whose slow motion was made from a draft and is made again from its final, each with its price; `total_credits` is both together.
- Setting on, drafts remain: ask once for the whole cut. In a mission, save a checkpoint draft with `requires_review: true` and `finishes_drafts_in_sequence` set to the sequence id. The server lists and prices the drafts and titles the card "Finish N drafts at 1080p — X credits"; approving it finishes them and swaps each final into the cut in place. Its outcome is on the card as `finish_drafts_result`. Do not also call `post_drafts_finish`.
- Outside a mission, show the price and, once the user accepts, call `post_drafts_finish(sequence_id, confirm_credits)` with `total_credits`. Without `confirm_credits` at or above it, nothing runs and the quote comes back. The call returns once the finishes are submitted; finals already made are swapped in right after. Inside a mission the tool refuses: the card is the approval.
- Setting off: present the cut with the drafts it still plays listed. To have them finished, the user turns the setting on (for one mission, in its settings drawer).
- The swap keeps each clip's timing, in and out points, links and an approved cut's approval. Finals swap in as each render finishes. While the cut is open in the editor, the swap waits until it closes.
- The clip's production audio switches to the final's audio; the audio clip keeps its timing, in and out points, gain and links. Audio the user replaced stays. If the final's audio cannot be extracted yet, the draft's audio plays until it can (retried, the reason in the swap result).
- Slow motion made from the draft is made again from the final. Its price is in the card's or quote's total, and it is billed to the person who approved it, never above that price. It attaches when ready and the cut stays approved; if the cut is open in the editor then, it attaches once the editor closes. The swap result lists it under `slow_motion`.
- Drafts on hidden tracks are not in the cut.
- A draft already finished (by the Production Queue's Finish button, the Video editor or the expiry finish below) is swapped in without paying again.
- Expired drafts cannot be finished: make a new draft of that shot and replace the clip.

**Before expiry.** With the project setting on, the take selected for a shot in the Production Queue is finished automatically about a day before its draft expires, so its saved final-resolution version is never lost. This follows the project setting only: a mission that keeps its drafts does not stop it. The person who made the draft is billed while still on the project, otherwise the project owner. A finish that cannot start or render (credits, provider) shows once as a failed task and is retried every few hours until the draft expires.

## Limits and errors

| Situation | Result |
|---|---|
| Model has no `draft_mode` | 400 on `draft: true`; generate normally |
| Draft of an edit or extend task | 400; generate without `draft` |
| Finish request resends shot fields | 400 naming the fields |
| Draft asset in another project or deleted | 404 |
| Asset is not a draft | 409 |
| Draft past its saved `draft_expires_at` | 410; make a new draft with the same prompt and references |

- The final is always the model's `final_resolution`; a draft cannot be finished at a different resolution. For other resolutions, generate directly.
- A draft can only be finished by the account that made it, before its saved provider deadline.
- The final matches the draft closely but is a new render: re-check it before delivery, especially faces and fine detail that 480p could not show.

## Costs

Pricing is per model; check the estimate the platform returns. As an order of magnitude, a draft costs the model's 480p rate and the final its selected resolution's rate for the same duration, so a 480p draft is roughly a fifth of the final's cost. Iterate at draft cost; spend the final rate once per approved shot.

## REST equivalents

The same requests go to `POST /api/v2/projects/{project_id}/generate`. The draft capability is also listed per model in `GET /api/v2/models` as `draft_mode`.

## Unknown BytePlus 4K pricing

BytePlus 4K stays available without published/account rates. Post the exact prepared request as a review card, disclose that this is paid work with an unknown final charge, and offer **Generate** (`approves_spend: true`) and **Hold** (`false`). Keep the pricing disclosure in the card body. The person must approve the card in PR0TA; Full access and a mission allowance are not consent to unknown pricing. Approval covers that exact request once. Existing exhausted allowances still stop new work. An unknown amount cannot be reserved against the allowance and its final charge may exceed the remaining allowance. Independent work can continue while billing is pending; confirmed charges count toward subsequent allowance checks.

For a direct authenticated API request, send `accept_unknown_pricing: true` only after explicit approval of this one request. It is an application consent field, never a provider parameter or a saved preference. An approved Operator action supplies the consent server-side. Unknown totals remain null, not zero. A 480p draft and a 1080p finish keep their verified prices.

Provider token usage is saved for reconciliation. Historical 4K estimates use only confirmed USD charges for the same provider model, input-video class and draft/direct operation, and are labelled estimates with a sample count. Usage tokens alone are not a dollar charge. Until a confirmed charge is available, settlement stays pending; neither a fallback zero nor an estimated charge is recorded as actual.
