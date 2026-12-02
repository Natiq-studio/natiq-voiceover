---
name: subtitles
description: Transcribe Algerian Darija audio or video with Natiq and add subtitles (SRT or timed captions) to Remotion, motion graphics or ffmpeg projects. Use when a video needs Darija captions, a recording needs a transcript, or a Natiq voiceover needs captions timed to the actual speech.
---

Use the connected Natiq MCP tools and follow the server's instructions for
uploads, billing and polling. If the server is unavailable, explain the
connection problem; never invent or paraphrase a transcript.

**Prepare the audio.** Natiq accepts WAV, MP3, OGG/Opus, FLAC or AIFF, up to 10
minutes and 25 MB, and the upload must finish within about 30 seconds. For a
video, or any other format, extract a compact mono track first:

```bash
mkdir -p transcribe
ffmpeg -i input.mp4 -vn -ac 1 -ar 16000 -b:a 48k transcribe/audio.mp3
```

Split recordings longer than 10 minutes (`-ss` and `-t`) and add each part's
start offset to its segment times afterwards.

**Transcribe.** Check the balance first: transcription costs tokens per started
minute of audio, spent when the file is uploaded, and refunded if it fails or no
speech is found. Call `start_transcription`, then upload the file ONCE with the
returned `upload_command`, replacing the example path. Do not add an
Authorization header: the link is the permission, it works once and it expires
after 15 minutes. Save the transcription ID from the upload response at once. If
that response is lost, call `list_transcriptions` before uploading again. Poll
`get_transcription` about every 3 seconds until `success` or `failed`; on success,
ask for `format: "srt"` to get subtitles as well as the segments.

**What comes back.** The transcript is Darija in Arabic letters, with French and
other Latin-script words kept in Latin letters as they were said (maximum, la
réclamation): not translated and not rewritten into Fusha. Each segment has
`start`, `end` (seconds, approximate) and `text`, one subtitle-sized sentence. It
is not word-level timing. Review names, numbers and timings before publishing,
and ask a native speaker to check high-stakes copy.

Save the SRT (for example `subtitles/video.srt`) and the segments
(`transcript.json`) in the project. Never save the upload URL, and keep private
speech out of public repositories.

**Remotion.** Convert seconds to frames at the composition's frame rate and show
each segment for its own duration. Arabic needs `direction: 'rtl'` and an
Arabic-capable font; Latin words stay inline.

```tsx
import {AbsoluteFill, Sequence, useVideoConfig} from 'remotion';
import transcript from '../transcript.json';

export const Captions = () => {
  const {fps} = useVideoConfig();
  return <>{transcript.segments.map((s, i) => (
    <Sequence key={i} from={Math.round(s.start * fps)}
      durationInFrames={Math.max(1, Math.round((s.end - s.start) * fps))}>
      <AbsoluteFill style={{justifyContent: 'flex-end', alignItems: 'center',
        paddingBottom: 140, direction: 'rtl', textAlign: 'center',
        fontSize: 54, color: 'white'}}>{s.text}</AbsoluteFill>
    </Sequence>
  ))}</>;
};
```

**ffmpeg.** Burn the SRT in with an Arabic font that libass can find, then check
the letter shaping on a few frames:

```bash
ffmpeg -i input.mp4 -vf "subtitles=subtitles/video.srt:force_style='FontName=Noto Sans Arabic,FontSize=22'" -c:a copy out.mp4
```

**Captions for a Natiq voiceover.** Transcribe the final narration file (after
any edits) rather than estimating from the script; the segment times then follow
the actual speech. Karaoke word highlighting still needs a separate forced
alignment tool.

The uploaded audio is deleted once the transcript is ready; the text stays in
the user's Natiq history until they delete it.
