# Configuration

Everything is in the package's `config/video-demo.php`, with comments, and most of it can be set in `.env`. To change more, publish it with `php artisan vendor:publish --tag=video-demo-config` and keep only what you change, or all of it.

Your copy is laid over the package's config: every setting in it wins, and anything it doesn't have comes from the package. So styles, models and devices added in an upgrade reach your app without touching your copy. Plain lists, such as middleware, are yours alone. To turn off a built-in style, model or device, set it to `false`:

```php
'styles' => [
    'promo' => false,
],
```

Older versions of `video-demo:install` made a copy in every app. Install now removes such a copy when nobody edited it, and says so.

## The settings you are most likely to change

| Setting | `.env` | What it does |
| --- | --- | --- |
| `ai.model`, `ai.effort` | `VIDEO_DEMO_MODEL` | Defaults for new videos |
| `ai.models` | | The models offered, their provider and prices |
| `ai.api_key` | `ANTHROPIC_API_KEY` | The Anthropic key |
| `ai.code.paths`, `ai.code.deny` | | What the AI may read, and files it never sees |
| `ai.code.redact`, `ai.code.redact_patterns` | | Hiding secrets before code is sent |
| `ai.notes` | | Anything the AI should know that the code doesn't say, such as test card numbers |
| `recorder.base_url` | `VIDEO_DEMO_BASE_URL` | Where your local app is served, if not `APP_URL` |
| `recorder.login_as` | `VIDEO_DEMO_LOGIN_AS` | The user to record as by default, on your own data |
| `recorder.user_types` | | The types of user to record as, when they can't be found from your roles |
| `recorder.check_pages` | | Check pages before planning and recording (on by default) |
| `recorder.channel` | `VIDEO_DEMO_BROWSER_CHANNEL` | `chrome` to record with installed Chrome, for apps that play MP4 |
| `recorder.ffmpeg` | `VIDEO_DEMO_FFMPEG` | The ffmpeg to run |
| `recorder.speed` | `VIDEO_DEMO_SPEED` | How much faster videos play than they were recorded (1) |
| `sample_data.default` | `VIDEO_DEMO_SAMPLE_DATA` | Whether new videos record on [sample data](Sample-Data) (yes) |
| `sample_data.seeders` | | The seeders that fill the sample database |
| `queue.connection`, `queue.retry_after` | `VIDEO_DEMO_QUEUE_CONNECTION` | The queue videos run on; empty uses the package's own |
| `storage.disk` | `VIDEO_DEMO_DISK` | Where published videos go |
| `studio.enabled` | `VIDEO_DEMO_STUDIO` | Turn the studio on outside `local` |
| `studio.gate` | | Who may use the studio outside local |
| `library.public`, `library.private` | | The library's prefixes, middleware and domains |
| `library.stats` | `VIDEO_DEMO_STATS` | Count plays, how far viewers get, and searches that found nothing (off); see [The Library](The-Library#how-videos-are-watched) |
| `limits.max_cost_per_video` | `VIDEO_DEMO_MAX_COST` | Each new video's spending limit ($0.50) |
| `limits` | | Request and repair limits per video |
| `styles` | | The styles offered at first |
| `devices`, `default_devices` | | Screen sizes, and which are switched on |
| `voice.default`, `music.default` | `VIDEO_DEMO_VOICE`, `VIDEO_DEMO_MUSIC` | The voice-over and music new videos start with; see [Voice-over and Music](Voice-Over-and-Music) |
| `music.volume`, `music.tracks` | | Music's volume, and your own tracks |
| `ui.name` | `VIDEO_DEMO_NAME` | The name on the studio and library pages |
| `ui.accent`, `ui.logo`, `ui.font_url` | | The look of the studio and library |
| `ui.favicon` | `VIDEO_DEMO_FAVICON` | The tab icon: the package's own, `app` for your app's favicon, or an image URL |
| `ui.examples` | `VIDEO_DEMO_EXAMPLES` | The Examples page (`false` hides it) |

## What the AI may read

By default the AI reads `app`, `routes`, `resources/views`, `resources/js` and `lang`, never files matching `ai.code.deny` (such as `.env` and keys). Paths outside the allowed folders, including `../` tricks, are refused. Anything that looks like a secret is replaced with `[redacted: …]` before it is sent. Add your own patterns with `ai.code.redact_patterns`.
