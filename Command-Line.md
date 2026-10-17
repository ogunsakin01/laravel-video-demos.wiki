# Command Line

Everything the studio does is also a command, so scripts, CI and AI agents can make videos too. Add `--json` for output a program can read.

| Command | What it does |
| --- | --- |
| `video-demo:install` | Set up or upgrade: config, migrations, the recorder's browser, the sample database. See [Installation](Installation). |
| `video-demo:generate "<description>"` | Make a video. Waits for it, printing an estimated cost first; exits non-zero if it fails. |
| `video-demo:suggest` | Ideas for the videos worth making first (`--replace` starts over) |
| `video-demo:work` | Make several videos at once: runs that many workers for the package's queue (`--workers=N`, 2 by default; `--stop-when-empty`) |
| `video-demo:list` | Every video, with its status and cost |
| `video-demo:publish <slug>` | Publish to the library (`--unpublish` takes it out) |
| `video-demo:refresh` | Record published videos again from their plans, at no AI cost (`--changed=<ref>` only those made from changed code, `--fix` a new plan when one no longer works, `--json`). See [On deploy](Keeping-Videos-Up-To-Date#on-deploy) |
| `video-demo:verify` | Check that videos still work after a change, without recording them or using AI (`--changed=origin/main`, `--fix`). See [Keeping Videos Up To Date](Keeping-Videos-Up-To-Date). |
| `video-demo:translate <slug> <languages…>` | Make a video in other languages from its plan (`--voice=`, `--publish`, `--queue`). See [Other Languages](Other-Languages). |
| `video-demo:export <slug>` | A GIF, square or vertical copy (`--format=gif\|square\|vertical`, `--device=`, `--out=`). See [Styles and Screens](Styles-and-Screens#gif-square-and-vertical-copies). |
| `video-demo:sample-database` | Build the [sample database](Sample-Data) now (`--fresh` to rebuild) |
| `video-demo:install-voice` | Install the free local voice for [voice-overs](Voice-Over-and-Music) |
| `video-demo:clean` | Free disk space (`--dry-run` to see what would go, `--browser` to remove Playwright too) |

## Disk space

The package itself is about 500 KB; the example videos stream from GitHub. What takes space is on the machine that makes videos: the recorder's browser (a few hundred MB, shared with other projects that use Playwright), each video's finished MP4s, raw recordings left by runs that stopped early, and sample databases.

```bash
php artisan video-demo:clean --dry-run   # what would be removed, and how much it frees
php artisan video-demo:clean             # raw recordings, temporary files, files of deleted videos, old sample databases
php artisan video-demo:clean --browser   # also the Playwright install (video-demo:install puts it back)
```

Finished videos, their copies (GIF, square, vertical) and "Where to put it" pictures, the current sample database and the library are never touched, nor is anything a video is using while it's being made, checked or placed. Production needs only the published videos on the storage disk.

## `video-demo:generate`

```bash
php artisan video-demo:generate "How a recruiter posts a job, from the jobs page to a live listing" \
    --length=60 --style=clean --devices=desktop,mobile

# An ad-style video, published when it's ready
php artisan video-demo:generate "Show off posting a job" --style=ad --publish
```

| Option | What it does |
| --- | --- |
| `--title=` | The video's title (the AI suggests one otherwise) |
| `--length=` | Target length in seconds |
| `--style=` | `clean`, `quick`, `detailed`, `showcase`, `ad`, `spotlight`, `promo`, or a style of your own |
| `--devices=` | `desktop`, `tv`, `tablet`, `mobile`, comma-separated |
| `--model=`, `--effort=` | The AI model, and its effort (Claude only) |
| `--start=` | The page to start on, such as `/jobs` |
| `--as=` | A user type such as `admin` or `member`, `guest`, or a user id or email |
| `--own-data` | Record on your own local data instead of [sample data](Sample-Data) |
| `--voice=` | A voice-over, such as `kokoro:af_heart`; `none` for no voice |
| `--language=` | The language of the titles, captions and voice-over, such as `fr` or `pt-BR`; the language of your app's pages when left out |
| `--music=` | A background music track's key; `none` for no music |
| `--max-cost=` | The spending limit in dollars, such as `0.50` |
| `--max-steps=` | The most steps the plan may have |
| `--speed=` | Playback speed, from 0.25 to 4 |
| `--private` | List it in the private library only |
| `--publish` | Publish it when it's ready |
| `--queue` | Queue it and return straight away, instead of waiting |
| `--json` | Print the result as JSON |

With `--json`, the result has the video's `id`, `slug`, `status`, `error`, `cost`, length and links, and any broken pages found before recording under `issues`. An agent can read it, fix what failed and run the command again.

## For AI agents

- The package ships [Laravel Boost](https://laravel.com/docs/boost) guidelines and a `laravel-video-demos` agent skill: run `php artisan boost:install` and tick the package. The skill is loaded only when the agent works on videos.
- [llms.txt](https://github.com/ogunsakin01/laravel-video-demos/blob/main/llms.txt) is a short summary of the package for AI models.
