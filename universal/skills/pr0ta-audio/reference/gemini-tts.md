# Gemini TTS on PR0TA

Use the Gemini 3.8 Flash or Flash Lite TTS routes listed by `models_preferred`.
Fal uses `google/gemini-3.8-flash-tts` and `google/gemini-3.8-flash-lite-tts`.
Direct Google uses `gemini-3.8-flash-tts` and `gemini-3.8-flash-lite-tts`.
The [Gemini model and modality guide](../../pr0ta-prompting/reference/model-modality-guides.md)
covers prompt structure. Confirm request fields with `models_get_defaults(model_id)`.

## Request fields

Send the spoken transcript as `text` on `generation_submit` with
`generator: "audio"` and `mode: "txt_to_speech"`.

- **Single speaker** Use a voice from `voices_list`. Include the selected
  voice's ID in the request and write tone, pace, accent and emotion in
  `style_instructions`. Inline cues such as `<laugh>` go in the transcript.
- **Fal dialogue** Set exactly two distinct `{speaker_id, voice}` entries.
  Write lines as `speaker_id: line` or use ordered `dialogue_turns` with
  delivery cues. PR0TA translates the lines into provider turns. Fal returns
  WAV and accepts up to 8,192 input tokens.
- **Direct Google dialogue** Follow the native schema for speaker settings and
  write the transcript in the target language.

[Fal Gemini 3.8 Flash TTS](https://fal.ai/models/google/gemini-3.8-flash-tts/api)
[Google Gemini speech generation](https://ai.google.dev/gemini-api/docs/speech-generation)

## Writing the text

Separate direction from the words. A narration request:

```json
{
  "project_id": "<project>",
  "request": {
    "generator": "audio",
    "mode": "txt_to_speech",
    "model": "<model_id from models_preferred>",
    "text": "AUDIO PROFILE\nWarm documentary narrator, close-mic studio recording, natural conversational delivery, no music, no sound effects.\n\nSCENE\nA 45-second voiceover explaining a scientific idea to a curious general audience.\n\nDIRECTOR'S NOTES\nPace around 145 words per minute. Authority without sounding like an announcer. Pause briefly after the first sentence. Lightly emphasize the named concepts.\n\nTRANSCRIPT\nThe city had changed since I last saw it, but then again, so had I.",
    "voice": "<selection.voice_settings.voice>",
    "style_instructions": "Warm, reflective, measured, conversational delivery."
  }
}
```

- Give narration an audio profile and scene before the transcript; punctuation
  alone does not set pacing.
- For dialogue, label every line with a speaker name that matches `speakers`.
- For long narration, split on paragraph or scene boundaries and reuse the same
  profile, notes, voice and `style_instructions` in every part.
- Write the transcript in the target language.
- Choose a voice whose natural character fits the performance; direction
  shifts a voice, it does not replace it.
- Listen to the take and read its transcript. Regenerate when names, acronyms,
  years or emphasis land wrong.
