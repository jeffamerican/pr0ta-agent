# Suno Speech for one-off spoken material

Resolve `muapi/suno-speech` with `models_list` and `models_get_defaults` before
booking an audition. Use `generation_submit` with `generator: audio`,
`mode: txt_to_speech`, and the selected model. Send the script as `text` with
`parameters.custom_mode: true`. PR0TA sends MuAPI's `V6_1` speech model.
Keep it under 5,000 characters and put performance direction in
`parameters.tone`. For example, give an off-screen station announcement a calm
delivery with a short pause before the destination. Use `custom_mode: false`
with a scene description in `text` (up to 3,000 characters) when the model can
write the lines. Review those generated words against the scene brief.

Start with a dry take for dialogue under a project score. Use background
music when the combined speech and music are meant to stay together, such as
an in-world radio spot. Treat the output as one audio asset. Suno generates
its own voice each time. Use the approved Casting model for a voice-locked
speaker, exact voice match, or continuing lines across shots.

Listen for pronunciation, sense, cadence, unwanted music, and pickup timing.
Transcribe the selected take, align cue points against picture, and preserve
the approved words and take ID. For translation or picture ADR, see
`reference/seed-audio.md` for available routes and their deliverables.

[MuAPI Suno Speech API](https://muapi.ai/playground/suno-speech/api)
