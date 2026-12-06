# Seed Audio 1.5 on PR0TA

Seed Audio renders scripted dialogue, reactions, room tone, music and effects as one
continuous performance. Resolve the endpoint and its fields with `models_get_defaults`.
The Audio Generator lists scene generation under Dialogue and picture dubbing,
translation and stem separation under Audio Post. Prefer native BytePlus on a
production with ModelArk access. Explicit Fal endpoints are available for
comparison and fallback.

| Job | Native ModelArk model | PR0TA tool |
|---|---|---|
| Generate a scripted audio scene, narration, or still-guided sound scene | `byteplus/seed-audio-1.5/text-to-audio` | `generation_submit` with `mode: txt_to_speech`, or the Performances page for whole-scene takes |
| Score a source video or re-perform its exact dialogue | `byteplus/seed-audio-1.5/video-to-audio` | `audio_stem_separate` with the video asset and complete script in `prompt` |
| Translate and dub English or Chinese source speech | `byteplus/seed-audio-1.5/video-translation` | `audio_stem_separate` with the video asset and `options.target_language` |
| Split a scene mix for post | `byteplus/seed-audio-1.5/stem-separation` | `audio_stem_separate` with the mixed audio asset and optional stem directions |

For translation, ModelArk accepts `options.custom_subtitle`. Fal and MuAPI accept `options.subtitle_url`.
Use an SRT when exact translated dialogue and timing are already approved. For machine translation,
use `options.glossaries` to preserve specific terms. Supply one of these options per job.

## MuAPI routes

Resolve the exact endpoint and quote against the project media before booking
audio work. Use the same PR0TA tools in the table above.

| Deliverable | MuAPI model | Workflow |
|---|---|---|
| One continuous scene cue | `muapi/seed-audio-1.5-text-to-audio` | Set duration and use approved voice references in speaking order. Make separate speech and effects if the editor needs independent levels or timings. |
| Picture-aligned new performance | `muapi/seed-audio-1.5-video-dubbing` | Supply the lines with performance and timing directions. Compare cadence and cue points to the original picture. |
| Localized video, take, and subtitles | `muapi/seed-audio-1.5-video-translation` | Start from English or Chinese speech. Check pronunciation, line endings, and subtitle placement before using the localized cut. |
| Separated tracks from a single mix | `muapi/seed-audio-1.5-stem-separation` | Listen to identify tracks with neutral labels and check bleed and alignment before remixing. |

MuAPI bills separation, dubbing, and translation by input duration. Quote
scene audio by requested duration. [MuAPI Seed Audio contracts and prices](https://muapi.ai/seed-audio)

## Prepare and prompt a scene

Get the approved Casting voices and keep one consistent reference per recurring
speaker. A scene render uses the first reference clip per speaker. Seed Audio
generates from reference audio rather than a reusable preset or clone ID. In
Casting an audition is generated from a voice brief or clean reference and can
be approved as the character's recording. Use 10–30 seconds of clean single
speaker audio as the PR0TA reference target. Use the approved clip or a clean
source the production can use, with the reference roles fixed before submitting.

Write the space, mic perspective, language and voice traits. Give the exact
spoken words in quotes. Put performance, ambience, music, effects, relative
levels and timing outside the quotes. When timing matters, use windows like
`[0s:5s]`. Target a readable brief with a few salient sounds. Allow time for
pauses and reactions. A window guides performance and must be checked against
the delivered audio before editing.

```text
English dialogue, close-miked inside a stalled van at night. MARA matches
@Audio1, JONAS matches @Audio2. Steady rain on the roof under both voices.

[0s:3s] MARA, low and urgent: "They're already inside."
[3s:5s] A door scrapes open outside. Both speakers pause.
[5s:8s] JONAS, controlled: "Then we go out the back."
Let the rain carry the tail. No music.
```

- Use sequential reference tokens `@Audio1` through `@Audio6`, in the final
  attachment order. For `generation_submit`, pass project asset IDs in
  `reference_audio_asset_ids` or URLs in `voice_settings.audio_urls`.
- Use either up to six audio clips or one `voice_settings.image_url`.
  A reference image establishes the environment. Describe its observable
  actions and their sound. On BytePlus, set
  `voice_settings.speaker_id` for a fixed ModelArk voice and refer to it as
  `@Audio 1`. Use the voice lock when the character already has a Casting
  approval. For provider IDs available on this integration, use BytePlus's
  supported speaker list. The Fal endpoint accepts recordings and written
  voice direction.
- Native ModelArk exposes `voice_settings.speech_rate`,
  `loudness_rate`, `pitch_rate`, and `include_subtitles`; use its schema
  for ranges. Fal uses `speed` and `volume` multipliers and pitch semitones. Leave them neutral for an approved voice unless the scene calls
  for adjustment. Pick WAV for post. Request a planned length for pricing
  via `duration` on `generation_submit` and include timing in the prompt.
- PR0TA caps the prompt at 10,000 characters. The model's output limit is six
  minutes per request. Performances keeps coached beats together where they
  fit and assembles a take from segments when needed.
- For Operator missions, use a self-contained dialogue brief for a mixed scene
  without locked speakers. For recurring cast, generate the approved characters' lines
  individually or use the Performances page for a continuous cast scene. Use `character_name` for a single recurring speaker and follow the
  approved voice lock. For instrumental score or effects-only jobs, use the
  dedicated music or SFX generator.

## Post to picture

- For a native soundtrack pass, describe what should be audible against the
  source picture. Explicitly say there is no speech if the source is silent
  and only effects or ambience are requested.
- For ADR, give the complete script verbatim. Time the lines to the source
  clip and leave headroom for pauses and breaths. A four-second to six-minute
  MP4/MOV is required. If needed, send up to six ordered clean reference
  clips via `options.audio_urls` and identify the corresponding speakers.
  This returns a separate audio asset. Compare it to picture and spot-check
  every speech sync point.
- For translation, pass an English or Chinese source video and a target
  language such as `fr` or `es-MX`. The result includes dubbed audio, dubbed
  video and any returned SRTs. On BytePlus, use `options.glossaries` with
  `{source, target?}` entries for proper names, or `options.custom_subtitle`
  with a UTF-8 target-language SRT URL for approved dialogue and cue timing.
  `options.dialogue_enhancement` reduces masking from the background.
  Check names, intent, timing and mouth sync
  before replacing anything in the timeline.
- For stems, pass a two-second to six-minute WAV or MP3. Start with dialogue,
  effects and music, and specify distinct speakers only when needed. Check
  bleed, ambience gaps and level changes before rebuilding the mix.
- Wait for `tasks_get`. Read `result_refs.stems` for audio, and `video`,
  `subtitles`, and `source_subtitles` for a translated clip when returned.
  Transcribe generated dialogue for word-level cuts. Use a dedicated lip-sync
  operation if the new dialogue requires changes to the mouth performance.

[BytePlus prompting guide](https://docs.byteplus.com/en/docs/modelark/seed-audio-1-5-prompt-guide)
[BytePlus Audio Generation API](https://docs.byteplus.com/en/docs/modelark/generate-audio-api)
[fal endpoint guide](https://fal.ai/seed-audio-1.5)
