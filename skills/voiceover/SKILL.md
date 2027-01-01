---
name: voiceover
description: Create Algerian Darija narration and integrate Natiq audio into Remotion, motion graphics, or ffmpeg video projects. Use when a video needs Algerian voiceover or existing narration needs revision.
---

Use the connected Natiq MCP tools and follow the server's instructions for
catalogue discovery, billing, asynchronous jobs and download URLs. If the server
is unavailable, explain the connection problem; never pretend audio was generated.

Keep the narration conversational Algerian Darija, with short spoken sentences
(or Arabic Fusha `country: "msa"`, or French `fr` / English `en` with an
Algerian accent when requested; `country` defaults to `dz` and `speed` accepts
`slow`, `normal`, or `fast`). When drafting or revising Algerian Darija
(`country: "dz"`), invoke the companion `natiq-darija:algerian-darija` skill if
installed to enforce authentic Algerian wording, zero Moroccan/Fusha leaks, and
TTS-ready pricing before calling `generate_speech`. Check `max_text_length` from
`check_balance` so each scene stays within your account's per-clip character
limit.
Preserve product names and intentional French words. For high-stakes copy or
uncertain regional phrasing, ask for a native-speaker review. Do not claim perfect
Darija. Keep each scene independently editable, and keep one voice for the whole
video unless a character change is intentional.

Direct the performance, scene by scene:

- **Set `purpose` on every clip, by the mood of the scene and not by the platform.**
  Left out, everything is read like an ad (unless `acting_note` is provided, in which
  case `purpose` defaults to `other`). `commercial_ad` is lively, also for
  announcements and funny or surprising texts. `story_telling` is calm and warm, for
  stories, sad texts, documentaries and tutorials. `social_reel` is quick, informal
  chat to camera. `other` is a plain neutral read — or pair it with `acting_note` for
  custom scene-by-scene acting. One video can use several styles with one voice.
- **Use `acting_note` when a line needs specific acting** (up to 280 characters,
  never read aloud) — e.g. `"Exhausted, polite, his voice nearly breaks. Slow."` or
  `"Quietly angry, restrained tension, low firm voice."`. Keep it short and concrete:
  tone, emotion, and pacing only. The Algerian accent instruction always stays first,
  and on premium voices the note is converted automatically into inline delivery cues
  without changing a single word of the script. Leave `acting_note` out when a preset
  purpose already fits.
- **Choose a voice that suits the script** from the `description`, `suits` and
  `is_recommended` fields of `list_voices`. Say which one you chose and give its
  preview link, so the user can ask for another.
- **Put the emotion in the words.** The voice acts on what the sentence says, so an
  angry or sad line needs no tag. When the user gave the text, keep their words.
- **Use tags only for what words cannot do**, right before the words they belong to,
  two at most in a clip: `[laughs]` or `[giggles]` in a funny text, `[gasp]` for a
  shock, `[long pause]` just before the word you reveal (`...` is a short wait).
  Add `[sigh]` or `[crying]` only if asked for. `[whispers]`, `[tired]` and
  `[sarcastic]` last until the clip ends, so give a whispered line its own clip.
  Other tags, such as `[happy]` or `[angry]`, and emojis do little. Ads need no
  tags, and neither do voices with `adds_emotion_itself`.
- **Leave tags out of captions.** They are for the voice, not for the viewer.

Example: `دخل للحانوت باش يشري الخبز، [laughs] وخرج بلا صباطو.`

Before generation, create a scene manifest in the user's video project containing
scene ID, narration, voice, purpose, country, speed, job ID, local audio path and
measured duration. Save the job ID as soon as a submit returns. Compare narration
AND voice/performance settings before reusing audio. If only visuals change, keep
the audio. If the requested runtime is too short after generation, explain the
tradeoff and shorten the script or extend the scene; do not silently cut speech.

Download successful clips into `public/audio/` for Remotion (or the project's
existing asset directory). Use stable names such as `scene-01.wav`. Signed URLs
are temporary: store local paths and job IDs in the manifest, not signed URLs.
Do not forward the API key to the audio host. Example, substituting the returned URL:

```bash
mkdir -p public/audio
curl --fail --location --output public/audio/scene-01.wav 'RETURNED_AUDIO_URL'
```

Use the existing project's frame rate. Round each scene up to whole frames and
add any deliberate pause separately. For example, with `scenes` from the manifest:

```tsx
import {Html5Audio, Series, staticFile, useVideoConfig} from 'remotion';

export const Narration = ({scenes}) => {
  const {fps} = useVideoConfig();
  return <Series>{scenes.map(scene => (
    <Series.Sequence key={scene.id}
      durationInFrames={Math.ceil(scene.duration_seconds * fps) + scene.pauseFrames}>
      <Html5Audio src={staticFile(scene.audio)} />
      {/* Put the scene's visuals here, inside the same Sequence. */}
    </Series.Sequence>
  ))}</Series>;
};
```

Set the composition duration to the sum of those exact frame counts. `scene.audio`
is relative to `public/`, for example `audio/scene-01.wav`. For ffmpeg, likewise
derive each visual segment's length from the successful audio duration and any
explicit pause. Listen to transitions and check the final frame for clipped words.

Natiq has no word timestamps. Prefer scene-level captions. For captions timed to
the actual speech, transcribe the final narration with the subtitles skill: its
segments carry approximate start and end times per sentence. Otherwise label
proportional caption timings as **estimated** and manually review them. Use a
separate forced alignment tool if the user needs accurate word highlighting. Render a preview,
check Arabic shaping/RTL text, voice/music balance, pacing and pronunciation, then
render the requested output. Refer to the README example for a minimal Remotion
composition and render command.
