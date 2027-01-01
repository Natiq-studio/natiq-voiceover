# Natiq voiceover

Algerian Darija voiceovers and subtitles inside Claude Code for Remotion, motion
graphics and ffmpeg projects. The plugin adds two video workflow skills, one to
narrate and one to transcribe and caption, and connects to
[Natiq Studio](https://natiq.studio)'s remote MCP server. No local speech model or
server is needed. The plugin is MIT licensed; Natiq voiceovers and transcriptions
are a paid service using your account's tokens and
[API terms and pricing](https://natiq.studio/api/docs/).

## Availability

The remote MCP server is live at `https://natiq.studio/mcp`. Follow the
[Connect to Claude guide](https://natiq.studio/claude/code/) or use the install
steps below. A Natiq account, write-scoped API key and token balance are required.

## Install

1. Sign in and create a **write-scoped** API key at
   [natiq.studio/api/keys](https://natiq.studio/api/keys/). A read-only key can browse
   voices and balance, but cannot generate audio.
2. In Claude Code, run this command:

   ```text
   /plugin install natiq-voiceover --marketplace Natiq-studio/natiq-voiceover
   ```

   Confirm the marketplace and choose **User** to enable it across your projects.

3. Paste your key into the plugin's **Natiq API key** configuration prompt.
   Claude masks the input and saves it in your platform's secure credential store.
   No environment variable or configuration file editing is needed. Approve the
   MCP connection if prompted, then use `/mcp` to check it is connected.

Use a current Claude Code release (`claude update`). If the prompt does not appear,
open `/plugin`, select the installed Natiq plugin, and choose **Configure options**. Reload with
`/reload-plugins` if the tools have not appeared. Paste keys only into the
configuration prompt, never into a chat message or a repository.

Use `/natiq-voiceover:voiceover` or ask for an Algerian voiceover in a video task,
and `/natiq-voiceover:subtitles` or ask for Darija subtitles or a transcript.
If `/mcp` reports 401, check that the configured key has not expired or been revoked.
A 403 may mean the key is read-only. Respect rate-limit delays.

### Recommended companion skill: authentic Algerian Darija writing

For better Algerian Darija scripts (especially e-commerce ads, Reels/TikTok UGC,
and avoiding Moroccan/Fusha drift before calling `generate_speech`), install the
free open-source companion skill [`Natiq-studio/natiq-darija`](https://github.com/Natiq-studio/natiq-darija):

```bash
claude plugin marketplace add Natiq-studio/natiq-darija
claude plugin install natiq-darija@natiq-darija
```

When installed, `/natiq-voiceover:voiceover` automatically defers Algerian
Darija (`country: "dz"`) script drafting and auditing to
`/natiq-darija:algerian-darija` before generating audio.

### Upgrading to 1.5

Version 1.5 replaces free-text acting notes with 12 curated, accent-safe vocal moods (`mood` on `generate_speech`: `tired`, `whispering`, `proud`, `angry_quiet`, `heartfelt`, `suspense`, `warm_narrator`, `playful`, `friendly_advice`, `excited`, `urgent_news`, `documentary`). Update the marketplace and plugin through `/plugin`; your saved key keeps working.

### Upgrading to 1.3

Version 1.3 teaches the voiceover skill how a clip is performed: a delivery style
for each scene, voices that suit the script, and the few tags that work, such as
`[laughs]` and `[whispers]`. Update the marketplace and plugin through `/plugin`;
your saved key keeps working.

### Upgrading to 1.2

Version 1.2 adds speech to text: three MCP tools and the subtitles skill. Update
the marketplace and plugin through `/plugin`; your saved key keeps working.

### Upgrading from 1.0

Update the marketplace and plugin through `/plugin`, then enter your existing key
in the configuration prompt once. Version 1.1 uses saved plugin configuration
instead of the `NATIQ_API_KEY` environment variable.

### Direct MCP connection (without the plugin)

For clients that use environment variables, this configuration remains supported:

```json
{
  "mcpServers": {
    "natiq": {
      "type": "http",
      "url": "https://natiq.studio/mcp",
      "headers": {"Authorization": "Bearer ${NATIQ_API_KEY}"}
    }
  }
}
```

Set `NATIQ_API_KEY` in the environment that launches your client. Alternatively,
use the direct CLI command in the [connection guide](https://natiq.studio/claude/code/).
Install either connection to avoid duplicate Natiq tools.

To test a local clone: `claude --plugin-dir /path/to/natiq-voiceover`.

## Tools and behavior

| Tool | Purpose |
| --- | --- |
| `list_voices` | Discover current voice IDs, previews and what each voice suits |
| `list_purposes` | Discover delivery styles and what each one is for |
| `check_balance` | Read remaining tokens, TTS/STT pricing and your account's `max_text_length` per clip |
| `generate_speech` | Submit one scene (`purpose`: a delivery style; `mood`: optional curated vocal mood; `country`: `dz`, `msa`, `fr`, `en`; `speed`: `slow`, `normal`, `fast`); spends tokens once per call |
| `get_speech` | Poll an owned job and refresh its audio URL |
| `list_speech` | Recover recent jobs after an interrupted response |
| `start_transcription` | Get a one-time link to upload one Darija recording; spends tokens per started minute on upload |
| `get_transcription` | Poll an owned transcription; `format: "srt"` adds subtitles |
| `list_transcriptions` | Recover recent transcriptions after an interrupted upload |

Generation is asynchronous. Save the returned `speech_...` ID and poll until
`success` or `failed`, waiting at least the returned `poll_after_seconds`.
Never submit again just because the job is pending. A lost submit response is
ambiguous: inspect recent jobs before deciding whether another paid call is needed.
There is no automatic deduplication or idempotency key. Reuse downloaded clips
when narration and performance settings have not changed.

## Delivery styles and tags

A clip is performed from three things: its words, its `purpose` and the tags inside
the text. If you do not name a style, Claude chooses one from the mood of the scene.

| `purpose` | Best for |
| --- | --- |
| `commercial_ad` (default) | Ads, announcements, funny or surprising texts |
| `social_reel` | Vlogs and reels where somebody talks to the camera |
| `story_telling` | Stories, sad or tender texts, documentaries, tutorials |
| `other` | Phone messages and neutral information, or paired with a curated `mood` |

For a specific vocal tone, pass `mood` using one of the 12 curated IDs (`tired`, `whispering`, `proud`, `angry_quiet`, `heartfelt`, `suspense`, `warm_narrator`, `playful`, `friendly_advice`, `excited`, `urgent_news`, `documentary`). When `mood` is provided without `purpose`, `purpose` defaults to `other` so the default ad energy does not fight a quiet or dramatic read. Only curated moods are accepted so the Algerian accent stays consistent across every voice.

You can ask for a laugh, a whisper or a pause in your own words. Claude writes the
tag in the text, right before the words it belongs to:

```text
دخل للحانوت باش يشري الخبز، [laughs] وخرج بلا صباطو.
```

These work on most voices: `[laughs]`, `[giggles]`, `[sigh]`, `[gasp]`, `[crying]`,
`[whispers]`, `[tired]`, `[sarcastic]`, `[short pause]` and `[long pause]`. One or
two in a clip are enough. Joy, anger and sadness come from the words, so tags such
as `[happy]` or `[angry]` add little.

## Speech to text and subtitles

`start_transcription` returns a one-time upload link and a ready `curl` command.
Claude uploads the local file once, with no Authorization header (the link is the
permission and expires after 15 minutes), then polls `get_transcription` about
every 3 seconds until `success` or `failed`. The server accepts WAV, MP3,
OGG/Opus, FLAC or AIFF up to 10 minutes and 25 MB; extract or convert anything
else first, for example a video's audio:

```bash
ffmpeg -i input.mp4 -vn -ac 1 -ar 16000 -b:a 48k transcribe/audio.mp3
```

The transcript is Darija in Arabic letters, with French and other Latin-script
words kept in Latin letters as they were said (maximum, la réclamation). It
comes as text, as segments with approximate start and end times in seconds,
and, with `format: "srt"`, as subtitles. Timing is per sentence, not per word.
Tokens are spent per started minute of audio and refunded when a transcription
fails or finds no speech. The uploaded audio is deleted once the transcript is
ready.

## Example: request to rendered video

In a Remotion project, ask:

> /natiq-voiceover:voiceover Make a two-scene vertical promo for a local delivery
> service in conversational Algerian Darija. Use a consistent voice, check my
> balance, save the clips in public/audio, and time the video to the actual audio.
> Show scene captions; label their timing as estimated. Render out/promo.mp4.

Claude discovers the catalogue and balance, writes the narration, then calls
`generate_speech` once per scene with the returned voice ID. For example:

```json
{"text":"راك حاب توصّل طلباتك بلا ما تتقلّق؟","voice":"VOICE_ID_FROM_LIST_VOICES","purpose":"commercial_ad"}
```

For each returned ID it calls `get_speech` with `{"speech_id":"RETURNED_JOB_ID"}`.
After success, it downloads the returned URL without any authorization header:

```bash
mkdir -p public/audio
curl --fail --location --output public/audio/scene-01.wav 'RETURNED_AUDIO_URL'
```

Download scene 2 the same way. Save `scenes.json` at the project root with the
**actual** durations and text from the results. This is an illustrative shape;
the numbers below are examples, not measured Natiq output:

```json
[
  {"id":"scene-01","text":"راك حاب توصّل طلباتك بلا ما تتقلّق؟","audio":"audio/scene-01.wav","duration_seconds":3.42,"pauseFrames":6},
  {"id":"scene-02","text":"خلّي التوصيل علينا، وركّز على خدمتك.","audio":"audio/scene-02.wav","duration_seconds":3.81,"pauseFrames":6}
]
```

Also preserve the job IDs and generation settings in your working scene manifest.
Keep keys and temporary signed URLs out of both files. In an existing Remotion 4
project, this minimal `src/index.tsx` demonstrates the complete timing chain:

```tsx
import React from 'react';
import {AbsoluteFill, Composition, Html5Audio, Series, registerRoot, staticFile} from 'remotion';
import scenes from '../scenes.json';

const fps = 30;
const frames = (s: typeof scenes[number]) => Math.ceil(s.duration_seconds * fps) + s.pauseFrames;
const Promo: React.FC = () => <Series>{scenes.map(s => (
  <Series.Sequence key={s.id} durationInFrames={frames(s)}>
    <AbsoluteFill style={{backgroundColor: '#162b25', color: 'white',
      justifyContent: 'center', alignItems: 'center', padding: 80, fontSize: 60,
      direction: 'rtl', textAlign: 'center'}}>{s.text}</AbsoluteFill>
    <Html5Audio src={staticFile(s.audio)} />
  </Series.Sequence>
))}</Series>;

const Root: React.FC = () => <Composition id="Promo" component={Promo}
  width={1080} height={1920} fps={fps}
  durationInFrames={scenes.reduce((sum, s) => sum + frames(s), 0)} />;
registerRoot(Root);
```

Keep your existing entry point and compositions when integrating this example.
Preview, listen for cut-off words, check Arabic shaping and music balance, then:

```bash
npx remotion render src/index.tsx Promo out/promo.mp4
```

For a new project, first follow [Remotion's setup guide](https://www.remotion.dev/docs/).
The sample assumes the existing project's Remotion/React dependencies and an
Arabic-capable font. Caption display is scene-level and **estimated**, not word
alignment. Natiq provides total clip duration, not word timestamps. For captions
timed to the actual speech, transcribe the final narration with the subtitles
skill and use its segments; accurate karaoke highlighting still needs a separate
alignment step.

## Privacy and contributions

Your narration, generation settings and any audio you transcribe are sent to
Natiq. Audio URLs and upload links may grant
temporary access to private audio; download locally before rendering and do not
commit those URLs. The remote server cannot write files on your machine.

New video workflow skills can live in `skills/<name>/SKILL.md`; the `natiq-tools`
marketplace can list additional plugins later. Algerian Darija writing and
humanizer coaching lives in the separate companion plugin
[`Natiq-studio/natiq-darija`](https://github.com/Natiq-studio/natiq-darija).

Validate changes with `claude plugin validate .` and
`claude plugin validate .claude-plugin/plugin.json`. Format follows the official
[plugin reference](https://code.claude.com/docs/en/plugins-reference),
[marketplace guide](https://code.claude.com/docs/en/plugin-marketplaces), and
[MCP configuration docs](https://code.claude.com/docs/en/mcp).
