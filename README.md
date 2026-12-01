# Translated Captions

A Claude skill that subtitles a video in another language. Give Claude a video, tell it what language is spoken and what language you want, and you get the video back with translated captions burned in. You also get the paper trail an editor needs to check the work.

![Word-highlighted English captions over Spanish speech](docs/example-word-highlight.jpg)

## What it does

- **Transcribes** the speech locally with [faster-whisper](https://github.com/SYSTRAN/faster-whisper), with word-level timestamps.
- **Translates** meaning and tone, not word order. Claude does the translation itself, merging cues when the target language needs it and noting every judgment call.
- **Translates on-screen text** in the source language, such as interview question cards, lower thirds and chapter titles, and places it beneath the original.
- **Highlights each word as it is spoken** (optional). In a translation, the highlighted word is the translated word that matches what is being said at that moment.
- **Lets you size and place the captions**: bigger or smaller, and bottom, lower third, center, top or any height you choose.
- **Hands over a review trail**: SRTs for any editor, plus a review sheet listing every caption next to the words it came from, with ASR confidence, reading speed and flags.

![On-screen text translated beneath the original title card](docs/example-on-screen-text.jpg)

## What you get back

| File | What it is |
|---|---|
| `<name>_<lang>-captions.mp4` | The video with translated captions burned in, or a switchable subtitle track if you ask for soft subs |
| `<name>_original_<src>.srt` | Timestamped transcript in the spoken language |
| `<name>_translated_<lang>.srt` | Timestamped translation, exactly the captions on screen |
| `<name>_screen-text_<lang>.srt` | Translations of on-screen text, when there is any |
| `<name>_translated_<lang>.ass` | The styled, word-timed captions, when word highlighting is on |
| `<name>_review_<src>-<lang>.csv` | Side-by-side review sheet with confidence, reading speed, flags and translator notes |

The SRT files import straight into Premiere Pro, DaVinci Resolve, Final Cut Pro and YouTube.

## Install

### Claude apps (claude.ai, desktop, mobile)

1. Download `translated-captions.zip` from the [latest release](../../releases/latest).
2. Open **Customize → Skills**, click **+**, choose **Create skill → Upload a skill**, and pick the zip.
3. Code execution must be on. On individual plans that's **Settings → Capabilities → Code execution and file creation**. On Team and Enterprise plans, an owner enables skills under **Organization settings**.

### Claude Code: install as a plugin

```bash
claude plugin marketplace add YOUR-GITHUB-USERNAME/translated-captions-skill
```

```bash
claude plugin install translated-captions@translated-captions-skill
```

### Claude Code: copy the skill folder

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/translated-captions-skill.git
```

```bash
mkdir -p ~/.claude/skills && cp -r translated-captions-skill/plugins/translated-captions/skills/translated-captions ~/.claude/skills/
```

## Requirements

The skill installs its Python packages itself (`faster-whisper`, `pillow`). The machine it runs on needs:

- **ffmpeg** built with **libass**, for burned-in captions. Without libass it falls back to soft subtitles.
- **Network access to Hugging Face** (`huggingface.co` and its CDN) the first time, to download the Whisper model. If that host is blocked, you can supply an existing transcript (SRT) instead.
- A few minutes of CPU time: the default `large-v3-turbo` model runs at roughly real time to 2× real time on a 2–4 core CPU.

## Usage

Just ask, in your own words:

> Here's an interview in Spanish. Add English captions.

> Subtitle this French video in German, word-by-word highlighted captions, a bit bigger and higher up than normal.

> Translate this Japanese clip into English as a switchable subtitle track, not burned in.

Claude asks for the spoken language or the target language if you leave either out. It never guesses the spoken language.

### Caption style options

| You say | What it sets |
|---|---|
| "highlight each word", "karaoke", "TikTok-style" | `--highlight word` (or `fill`, where words stay coloured once said), `--highlight-color` |
| "bigger" / "smaller" / "72 px" | `--size 1.3` / `--size 0.85` / `--size 72px` |
| "higher up", "centered", "at the top" | `--position 25` / `center` / `top` (or `bottom`, `lower`, any percent from the bottom) |
| "boxed captions" | `--box`, a translucent background behind the text |
| "don't burn them in" | `--soft`, switchable subtitle tracks (no highlighting) |

## How it works

1. **Transcribe** with Whisper, forcing the language you named and checking that the audio really is that language.
2. **Cue**: cut the transcript into caption-sized pieces at sentence breaks and pauses. Anything doubtful is flagged.
3. **Translate**: Claude reads the whole transcript first, then translates cue by cue. For word highlighting, it records which source words each translated word stands for.
4. **On-screen text**: scan the video for cuts and text, read each card at full resolution, translate it and record where it sits.
5. **Build and burn**: line-break, time for reading speed, size from the real resolution, then render with ffmpeg/libass.

The instructions Claude follows are in [`SKILL.md`](plugins/translated-captions/skills/translated-captions/SKILL.md), and all the mechanics live in one Python script, [`scripts/subtool.py`](plugins/translated-captions/skills/translated-captions/scripts/subtool.py), which also runs on its own (`python3 subtool.py -h`).

## Limits

- Overlapping speech: Whisper usually transcribes only the louder speaker.
- Heavy music, noise or distant microphones lower accuracy. Those captions are flagged for review.
- Translation works from the transcript, so an ASR error can carry into it. The review sheet exists to catch exactly that.
- On-screen text can't be removed from the picture. It can only be translated alongside it or covered with a panel.

## License

MIT. See [LICENSE](LICENSE). The skill downloads and runs third-party tools under their own licenses: faster-whisper (MIT), the OpenAI Whisper model weights (MIT), Pillow (MIT-CMU), and ffmpeg (LGPL/GPL, not bundled).
