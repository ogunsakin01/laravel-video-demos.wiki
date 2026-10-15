# Voice-over and Music

Videos are silent unless you choose a voice or music for them. Both are chosen per video, on the New video form and in **Make it again**, and a style can set defaults for them.

## Voices

The voice list only shows voices that work on your machine right now:

| Voices | When they show up | Cost |
| --- | --- | --- |
| **Local voices** (Kokoro): ten natural English voices, US and UK | After `php artisan video-demo:install-voice` | Free, on your machine |
| **This computer's voice**: Samantha, Daniel and others on a Mac; Windows speech; `espeak-ng` on Linux | When your computer has one | Free, meant for drafts |

Your AI provider doesn't matter: Claude (or another model) writes the lines, and the voice speaks them. With only an Anthropic key you can still narrate videos, for free, with the local voices.

**Play sample** next to the list speaks a short line in that voice.

### Installing the local voice

```bash
php artisan video-demo:install-voice        # or: php artisan video-demo:install --with-voice
```

It installs the voice next to the recorder's Playwright (about 150 MB, kept out of git) and downloads its model once (about 100 MB) into your user cache folder, outside every project and shared by them. `php artisan video-demo:clean --voice` removes both.

## How a narrated video is made

1. **The lines.** While planning, the AI writes one short spoken line for the steps that matter, in the style's tone, adding to what is on screen rather than reading captions out. If you add a voice to a video that already has a plan, a single cheaper request writes the lines for that plan instead.
2. **The clips.** Each line is spoken before recording, so its exact length is known. Clips are saved by voice and text: recording the same plan again doesn't speak them again.
3. **The recording.** Each step waits until its line is finished, at any playback speed. A narrated video can come out a little longer than its target.
4. **The sound track.** Each clip is placed where its step starts. The music loops or is trimmed to the video's length, fades in and out, and drops to a quarter of its volume while the voice speaks.
5. **Subtitles.** The spoken lines become WebVTT subtitles, so the library player gets a CC button.

The mixing is done by the package itself; ffmpeg only converts audio and adds the track to the MP4, so a stripped-down ffmpeg works.

## Music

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

From code: `VideoDemo::make('…', ['voice' => 'kokoro:af_heart', 'music' => 'brand', 'music_volume' => 0.3])`, with `VideoDemo::voices()` and `VideoDemo::music()` listing what can be chosen. From the command line: `video-demo:generate "…" --voice=kokoro:af_heart --music=brand` (`none` for either turns it off).
