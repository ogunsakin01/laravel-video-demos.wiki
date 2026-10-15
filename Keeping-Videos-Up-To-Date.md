# Keeping Videos Up To Date

A video shows your app as it was when it was recorded. After a change, three things keep it right: a check that finds the videos the change broke, editing a plan by hand, and recording again.

## Find the videos a change broke

```bash
php artisan video-demo:verify
```

This plays each published video's steps in a browser, as fast as they go, without recording anything and without asking the AI. It lists the videos that no longer work, with the step, the version (desktop, mobile…) and the error, such as `Could not find a visible element with role "button", name "Post job"`. It exits non-zero when a video is broken.

| Option | What it does |
| --- | --- |
| `<slug> …` | Only these videos |
| `--all` | Every video with a plan, not only published ones |
| `--changed=origin/main` | Only the videos made from code that differs from that git ref, including changes not committed yet |
| `--fix` | For each broken video, ask the AI for a new plan, record it, and publish it again if it was published. This costs what a new plan costs. |
| `--json` | Print the result as JSON |

`--changed` knows which code a video depends on: each new plan notes the files the AI read while planning, and the controllers or route files behind the pages the video opens. Videos planned before v0.17.0 have no list yet, so they are always checked; planning them again gives them one.

The check signs in through the studio, so it runs where the studio is enabled, with the app running at `APP_URL`. Videos on [sample data](Sample-Data) are checked on a fresh copy of the sample database, with the records the AI added for them.

On the video's page in the studio, **Does it still work?** runs the same check for one video. A broken one shows the step, the error and a picture of the page when it failed, with **Fix with a new plan**. The videos page marks broken videos.

From code, `VideoDemo::verify($video)` returns the result, and the `Ogunsakin01\VideoDemo\Events\VideoBroke` event fires for each broken video, so you can send yourself a message.

## In CI

Check the videos a pull request may break before it is merged. The workflow needs PHP, Node and the app running:

```yaml
name: Videos

on: pull_request

jobs:
  verify:
    runs-on: ubuntu-latest
    env:
      APP_ENV: local
      APP_URL: http://127.0.0.1:8000
      VIDEO_DEMO_STUDIO: true
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # so git can compare with main
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - run: composer install --no-interaction --prefer-dist
      - run: cp .env.example .env && php artisan key:generate
      - run: php artisan video-demo:install
      - run: php artisan serve --port=8000 &
      - run: php artisan video-demo:verify --changed=origin/main --json
```

The studio's database (the `video_demo_videos` table) must hold the videos, so CI needs a copy of it: commit a SQLite database for the studio, or point CI at a shared one. Without it there is nothing to check.

## Edit a plan by hand

Most breaks are small: a button renamed from "Post job" to "Publish job", a caption with a typo, a voice-over line you'd say differently. On the video's page, open **Plan**:

- Each step's words can be edited: a caption's or title card's heading and sentence, the page a step opens, the text typed or the option picked, and the voice-over line.
- **More** shows the element a step uses (role and name, field label, placeholder, text, CSS selector, or the iframe it is in), the chapter it starts, how long it shows, and the versions it runs on.
- Steps can be moved up and down or removed, and captions, title cards and pauses added at the end.

**Save and record it again** records the edited plan for free. Only voice-over lines you changed are spoken again. A plan that can't be recorded, such as a click with no element, is refused with the reason, and your edits stay on the form.

When you later ask the AI for a new plan, it starts from your edits and keeps them where they still fit.

From code: `VideoDemo::updatePlan($video, ['steps' => [...]])`, then `VideoDemo::rerecord($video)`.

## Record again

After a redesign where every step still works but looks different, record the videos again from their plans, at no AI cost:

```bash
php artisan video-demo:refresh
```

See [The Library](The-Library#after-a-redesign).
