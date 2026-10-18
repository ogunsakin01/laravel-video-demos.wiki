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

`--changed` knows which code a video depends on: each new plan notes the files the AI read while planning, and the controllers or route files behind the pages the video opens. Videos planned before v0.17.0 have no list yet, so they are matched on the controllers and route files behind their pages, or always checked when none are known; planning them again gives them the full list, views included.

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
      # The local voice's model, kept between runs so it is downloaded once.
      - uses: actions/cache@v4
        with:
          path: ~/.cache/video-demo
          key: video-demo-voice-1
      - run: composer install --no-interaction --prefer-dist
      - run: cp .env.example .env && php artisan key:generate
      # Also installs the local voice when your videos or styles use one.
      - run: php artisan video-demo:install
      - run: php artisan serve --port=8000 &
      - run: php artisan video-demo:verify --changed=origin/main --json
```

The studio's database (the `video_demo_videos` table) must hold the videos, so CI needs a copy of it: commit a SQLite database for the studio, or point CI at a shared one. Without it there is nothing to check.

## On pull requests

Let reviewers see how each how-to video looks with a change, and which no longer works, before it is merged:

```bash
php artisan video-demo:preview --changed=<the pull request's base> --out=video-demo-previews
```

It records the published videos made from code the change touched, from their saved plans, into the folder: an MP4, a poster and a GIF for each, and `summary.md`, a table to post on the pull request saying which still work and where any broke. Nothing is published, no video is changed, and no AI is used. Previews are silent. It exits non-zero when a video no longer works. With a [separate frontend](Separate-Frontend), add `--frontend-changed=<ref>` for changes in its repository.

A GitHub Actions workflow that runs on each pull request, uploads the previews, and posts the summary (it needs the same database, app and settings as the [deploy workflow](#on-deploy) below, but no AI key and no storage disk):

```yaml
name: Video previews

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  previews:
    runs-on: ubuntu-latest
    timeout-minutes: 60
    env:
      APP_ENV: local
      APP_URL: http://127.0.0.1:8000
      VIDEO_DEMO_STUDIO: true
      # The studio's database, to read the videos and their plans.
      DB_CONNECTION: mysql
      DB_HOST: ${{ secrets.STUDIO_DB_HOST }}
      DB_DATABASE: ${{ secrets.STUDIO_DB_DATABASE }}
      DB_USERNAME: ${{ secrets.STUDIO_DB_USERNAME }}
      DB_PASSWORD: ${{ secrets.STUDIO_DB_PASSWORD }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # so git can compare with the base
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      - run: sudo apt-get update && sudo apt-get install -y ffmpeg
      - run: composer install --no-interaction --prefer-dist
      - run: cp .env.example .env && php artisan key:generate
      - run: php artisan video-demo:install
      - run: php artisan serve --port=8000 &
      - name: Record the videos this change touches
        run: php artisan video-demo:preview --changed=${{ github.event.pull_request.base.sha }} --out=video-demo-previews
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: video-demo-previews
          path: video-demo-previews
      - name: Post the summary
        if: always()
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          echo "" >> video-demo-previews/summary.md
          echo "Watch them: [previews for this run](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}#artifacts)" >> video-demo-previews/summary.md
          gh pr comment ${{ github.event.pull_request.number }} --body-file video-demo-previews/summary.md --edit-last || gh pr comment ${{ github.event.pull_request.number }} --body-file video-demo-previews/summary.md
```

GitHub doesn't show files from a run inside a comment, so the comment links to the run's previews. Pull requests from forks don't get your repository's secrets, so the job can't run for them.

## On deploy

Keep the library in step with the app by recording again the videos a change touched, each time you deploy:

```bash
php artisan video-demo:refresh --changed=<the commit deployed before> --fix --json
```

- `--changed` records only the published videos made from code that changed since that commit. They're recorded again from their plans, at no AI cost, and published again.
- A video whose code isn't known at all is skipped, saying so, rather than recorded after every change. That's a video planned before v0.17.0 whose pages have no controller or route file. Record it once with `video-demo:refresh <slug>`, or plan it again to note its code.
- `--fix` handles a video whose plan no longer works, such as when a button was renamed. The AI makes it a new plan, and it is recorded and published. This costs what a new plan costs, within each video's spending limit (`VIDEO_DEMO_MAX_COST`).
- It exits non-zero when a video still can't be made, so the job fails and you hear about it. Open that video in the studio to fix it.

A GitHub Actions workflow that runs after each push to `main`:

```yaml
name: Update videos

on:
  push:
    branches: [main]

concurrency: videos   # one run at a time; a newer push waits

jobs:
  videos:
    runs-on: ubuntu-latest
    timeout-minutes: 120
    env:
      APP_ENV: local
      APP_URL: http://127.0.0.1:8000
      VIDEO_DEMO_STUDIO: true
      # The studio's database: shared, so the new versions are kept.
      DB_CONNECTION: mysql
      DB_HOST: ${{ secrets.STUDIO_DB_HOST }}
      DB_DATABASE: ${{ secrets.STUDIO_DB_DATABASE }}
      DB_USERNAME: ${{ secrets.STUDIO_DB_USERNAME }}
      DB_PASSWORD: ${{ secrets.STUDIO_DB_PASSWORD }}
      # The disk production plays the videos from.
      VIDEO_DEMO_DISK: s3
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
      AWS_DEFAULT_REGION: ${{ secrets.AWS_DEFAULT_REGION }}
      AWS_BUCKET: ${{ secrets.AWS_BUCKET }}
      # Only used by --fix and suggest.
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      # Only if your videos use their voices.
      OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
      ELEVENLABS_API_KEY: ${{ secrets.ELEVENLABS_API_KEY }}
      VIDEO_DEMO_MAX_COST: 0.50
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # so git can compare with the commit before
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
      # The local voice's model, kept between runs so it is downloaded once.
      - uses: actions/cache@v4
        with:
          path: ~/.cache/video-demo
          key: video-demo-voice-1
      - run: composer install --no-interaction --prefer-dist
      - run: cp .env.example .env && php artisan key:generate
      # Also installs the local voice when your videos or styles use one.
      - run: php artisan video-demo:install
      - run: php artisan serve --port=8000 &
      - run: php artisan video-demo:refresh --changed=${{ github.event.before }} --fix --json
      # Optional: ideas for videos worth making, such as for new pages.
      - run: php artisan video-demo:suggest --json
```

What the job needs:

- **The studio's database**, shared with where you make videos, such as a small hosted MySQL or Postgres database. A SQLite file committed to the repository works for checks, but the job's new versions would be lost when it ends.
- **The disk production reads**, such as S3 or R2 (see [The Library](The-Library#publishing-to-production)), so republished videos reach your users.
- **An AI key**, only for `--fix` and `suggest`. Without one, leave out `--fix`: broken videos then fail the job instead of being planned again.
- **The app running**, on [sample data](Sample-Data) or the job's own database, as when you make videos locally. With a [separate frontend](Separate-Frontend), the frontend running too, at `VIDEO_DEMO_FRONTEND_URL`, built from its own repository.
- **The voices your videos use.** `video-demo:install` adds the free local voice when a video or style uses it, and the cache step keeps its model between runs. For OpenAI, Gemini or ElevenLabs voices, add that key. A video whose voice isn't available fails the job, saying how to get it, rather than being published without its voice. A computer's own voice, such as macOS "Samantha", isn't on the runner: choose a local or cloud voice for those videos.

To record after your deploy job instead, add `needs: deploy` to the job. A push that changed no video's code records nothing and costs nothing. On a branch's first push GitHub has no commit before it; use `--changed=HEAD~1` there, or leave `--changed` out to record every published video.

**New videos** for new pages or flows aren't made on their own, as each one costs money and is yours to choose. The optional `suggest` step adds ideas to the studio's **Ideas** page for a few cents, from your app's routes and the videos you already have; make the ones you want from there.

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
