# Voice-over and Music

Videos are silent unless you choose a voice or music for them. Both are chosen per video, on the New video form and in **Make it again**, and a style can set defaults for them.

## Voices

The voice list only shows voices that work on your machine right now:

| Voices | When they show up | Cost |
| --- | --- | --- |
| **Local voices** (Kokoro): ten natural English voices, US and UK | After `php artisan video-demo:install-voice` | Free, on your machine |
| **This computer's voice**: Samantha, Daniel and others on a Mac; Windows speech; `espeak-ng` on Linux | When your computer has one | Free, meant for drafts |
| **OpenAI** (`gpt-4o-mini-tts`): Marin, Cedar, Coral, Sage and others | `OPENAI_API_KEY` is set | About $0.015 a minute |
| **Gemini** (`gemini-3.8-flash-tts`): Kore, Puck, Charon, Sulafat and others | `GEMINI_API_KEY` is set | About $0.014 a minute |
| **ElevenLabs**: the voices in your account, including your own cloned voices | `ELEVENLABS_API_KEY` is set | About $0.07 a minute |

Cloud voices speak in a tone that matches the style's pace (calm, warm or upbeat). What they cost is added to the video's cost and counts toward its spending limit: a voice that would take a video past its limit is left out, and the log says so. Prices are estimates from October 2026, set per provider in `voice.providers.*.price_per_1k_chars`; check your provider's price list. Keys set in Prism's config work too.

Your AI provider doesn't matter: Claude (or another model) writes the lines, and the voice speaks them. Anthropic has no speech output, so with only an Anthropic key you narrate with the free local voices; an OpenAI, Gemini or ElevenLabs key adds theirs.

**Play sample** next to the list speaks a short line in that voice, in its language.

### Languages

A video is written and spoken in the language of your app's pages: the `lang` attribute of the start page, read when the pages are checked before planning (as the user the video is recorded as, so a per-user locale counts), or `app.locale` when there is none. The titles, captions, title cards, chapters and voice-over are all in it. Choose another one per video with the **Language** field, `'language' => 'fr'` in `VideoDemo::make()`, or `--language=fr`. Changing the language in **Make it again** makes a new plan, as the old plan's words are in the old language.

The voice list shows only the voices that speak the chosen language:

| Voices | Languages |
| --- | --- |
| Local voices (Kokoro) | English only |
| This computer's voice | Its own: a Mac has voices for about 40 languages, Windows the ones you installed, espeak-ng many |
| OpenAI, Gemini | Nearly any |
| ElevenLabs | Nearly any with a multilingual model (the default, `eleven_multilingual_v2`); English with `eleven_turbo_v2` or `eleven_flash_v2` |

A voice that doesn't speak the chosen language is refused. When the language is only found while the video is made (the pages turn out to be in French, say, and the voice speaks English), the video is made without a voice-over and the log says why.

### Installing the local voice

```bash
php artisan video-demo:install-voice        # or: php artisan video-demo:install --with-voice
```

It installs the voice next to the recorder's Playwright (about 150 MB, kept out of git) and downloads its model once (about 330 MB, the full model: the compressed one sounds more robotic) into your user cache folder, outside every project and shared by them. On a teammate's machine or in CI, `video-demo:install` adds it by itself once your videos or styles use a local voice. `php artisan video-demo:clean --voice` removes both.

## How a narrated video is made

1. **The lines.** While planning, the AI writes one short spoken line for the steps that matter, in the style's tone, the way a colleague talks you through a screen: contractions, varied lengths, no stock phrases, each line following on from the last, and silence where nothing needs saying. OpenAI and ElevenLabs voices hear the lines around each one, so the narration flows as one, and every line is levelled to the same loudness. If you add a voice to a video that already has a plan, a single cheaper request writes the lines for that plan instead.
2. **The clips.** Each line is spoken before recording, so its exact length is known. Clips are saved by voice and text: recording the same plan again doesn't speak them again.
3. **The recording.** Each step waits until its line is finished, at any playback speed. A narrated video can come out a little longer than its target.
4. **The sound track.** Each clip is placed where its step starts. The music loops or is trimmed to the video's length, fades in and out, and drops to a quarter of its volume while the voice speaks.
5. **Subtitles.** The spoken lines become WebVTT subtitles, so the library player gets a CC button.

The mixing is done by the package itself; ffmpeg only converts audio and adds the track to the MP4, so a stripped-down ffmpeg works.

## Music

Four **built-in tracks** are always there: Calm, Upbeat, Corporate and Cinematic. They were composed for the package and are free to use in any video, commercial or not, without credit (CC0). Each is downloaded the first time a video uses it (under 1 MB) and kept; they aren't part of the Composer download. Turn them off with `VIDEO_DEMO_BUILT_IN_MUSIC=false`.

Add your own tracks (MP3, WAV, M4A, OGG or FLAC, up to 50 MB) in the **Music** section of the Styles page, or list files in the config:

```php
'music' => [
    'tracks' => ['brand' => storage_path('music/brand-theme.mp3')],
],
```

Then choose a track per video, with a volume slider, or as a style's default. Use music you have the right to publish.

## If something goes wrong

A voice or music never stops a video from being made:

- **The voice fails** (not installed any more, a crash): the video is made without a voice, and its log says why.
- **The music file is missing**: the video is made without music, and the log names the track.
- **Mixing or adding the sound fails**: that version is kept silent, with the reason in the log.

## Settings

| Setting | `.env` | What it does |
| --- | --- | --- |
| `voice.default` | `VIDEO_DEMO_VOICE` | The voice new videos start with, such as `kokoro:af_heart`. Empty for none. |
| `voice.cache_path` | `VIDEO_DEMO_VOICE_CACHE` | Where the local voice model is kept (your user cache folder by default) |
| `voice.kokoro_voices` | | The local voices offered, id => label |
| `music.default` | `VIDEO_DEMO_MUSIC` | The track new videos start with. Empty for none. |
| `music.volume` | | How loud music is, from 0 to 1 (0.25) |
| `music.tracks` | | Your own tracks, key => file |
| `music.builtin` | `VIDEO_DEMO_BUILT_IN_MUSIC` | Offer the four built-in tracks (yes) |
| `voice.providers.*` | `OPENAI_API_KEY`, `GEMINI_API_KEY`, `ELEVENLABS_API_KEY`, `ELEVENLABS_MODEL` | Cloud voices: key, model, price and voices |

From code: `VideoDemo::make('…', ['voice' => 'kokoro:af_heart', 'music' => 'brand', 'music_volume' => 0.3])`, with `VideoDemo::voices()` and `VideoDemo::music()` listing what can be chosen. From the command line: `video-demo:generate "…" --voice=kokoro:af_heart --music=brand` (`none` for either turns it off).
