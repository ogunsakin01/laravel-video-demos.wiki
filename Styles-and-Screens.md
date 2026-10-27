# Styles and Screens

## Styles

A style sets how the AI writes a video (its "direction") and how title cards and captions look. Each video keeps a copy of its style, so editing a style later doesn't change videos already made.

| Style | Feel |
| --- | --- |
| Clean walkthrough | Calm and clear. A title card, a short caption for each part, a closing card. An outline shows what is being used. |
| Quick tip | As short as it can be. No title cards. An outline shows what is being used. |
| Detailed tutorial | Explains each step and why, with an outline around what is being used. |
| Product showcase | Shows off what the app does: two-line captions naming what the viewer gains, the camera on each step, an outline around what is being used, and the Corporate track. |
| Promo ad | Short, punchy, in light mode, with abstract line art that draws itself on, words that rise into place, the camera on each step, an outline around what is being used, and the Upbeat track. |
| Spotlight | Dark mode, the camera zooming in on each step, and an outline around what is being used. A polished feature reel, with two-line captions naming the benefit. |
| Promo reel | Like the package's own promo: big two-line headlines (a bold claim, then a muted line) under a numbered label, the app in dark mode with the camera on each step, a brisk pace and upbeat music. |

The **Examples** page in the studio shows the same video in each style.

### Style settings

On the studio's **Styles** page you can edit these or add your own:

- **Direction**: what you tell the AI about tone and pacing.
- **Theme** of cards and captions: light or dark. **Accent** colour. Captions at the **top** or **bottom**. **Pace**.
- **Art**: none, abstract line art on title cards, or **bold headlines**: cards and captions as big two-line headlines under a numbered label, like a product promo.
- **App appearance**: record the app in light or dark mode, for apps that follow the device's setting.
- **Zoom**: the camera eases in on each button and field as it is used, and pulls back out for captions, title cards and new pages. It is added after recording, so clicks and typing behave exactly as without it.
- **Highlight**: an outline around what is being used, with the rest of the page dimmed.
- **Logo**: your logo (PNG, JPG, WebP or SVG, up to 1 MB) in a corner of every frame, title cards included.
- **End card**: a title card after the last step, such as "Try it at example.com", with an optional sentence under it. It is added when recording, so it never shows in the plan.
- **Voice-over** and **background music** that new videos in the style start with.

A video keeps a copy of its style, so a logo or end card added later reaches videos already made when you choose the style again under **Make it again**.

The built-in styles come from `config/video-demo.php` and are copied into the database the first time.

## Versions for each screen

| Version | Size | Notes |
| --- | --- | --- |
| Desktop | 1280×800 | On by default |
| TV | 1920×1080 | |
| Tablet | 820×1180 | Touch: taps instead of a cursor |
| Mobile | 390×844 | Touch, with the page's mobile layout |

The AI writes one plan for all of them. Where a layout differs, such as navigation behind a menu button on small screens, it adds steps for just those screens. Each extra version only adds recording time on your machine, not AI cost.

The library's player picks the version that suits the viewer's screen. Sizes and defaults are in `devices` and `default_devices`.

### Several screens at once

A video made for more than one screen (desktop, TV, tablet, mobile) is rehearsed and recorded on all of them at the same time, up to 4, so it takes about as long as a video for one. Since v1.1.0 this is the default; in v1.0.x they went one after another unless you asked.

To record them one after another, on a machine too busy to record several in real time, set in `.env`:

```dotenv
VIDEO_DEMO_PARALLEL_VERSIONS=1   # or false; 2 or 3 for that many at once
```

This is `recorder.parallel_versions` in `config/video-demo.php`. It never runs more than the video has.

What stays the same:

- Each screen is rehearsed and recorded on its own copy of the sample data, so what one screen saves (a job posted, a goal set) doesn't change what the next one shows.
- The first screen that fails stops the others. The plan goes back to the AI, and its fix is rehearsed on every screen again before anything is recorded.
- **Stop** ends every screen that is running.
- Encoding goes one screen at a time, as ffmpeg already uses every core.

For example, a 38-second video on desktop, TV, tablet and mobile, on an Apple M5 Pro, took 3 min 29 s one screen at a time, 1 min 50 s two at a time and 1 min 7 s all four at once. Each screen's video had the same length and the same frames either way. Planning takes as long as before, and a video for one screen is unchanged.

Your app must answer several browsers at once. Herd, Valet, Sail and Octane do. With `php artisan serve`, set `PHP_CLI_SERVER_WORKERS=8` or more: `php artisan video-demo:work` makes 2 videos at once, each opening a browser for each of its screens.

A finished video's log ends with how long it took and each stage, such as "Made in 1 min 15 s: checking pages 2 s; rehearsal 9 s; recording 52 s; encoding 12 s", so you can see where the time goes.

## GIF, square and vertical copies

**Downloads** on a finished video's page makes copies for places that don't play the video as it is:

| Copy | For | What it is |
| --- | --- | --- |
| GIF | READMEs, changelogs, emails, chat | 800 pixels wide at 12 frames a second; videos over 45 seconds get 640 pixels and 8 frames, to stay small |
| Square | Social feeds | 1080×1080 MP4 with the title above the app |
| Vertical | Stories, Reels, Shorts | 1080×1920 MP4 with the title above the app and your site's address below |

In the square and vertical copies, the app is cropped to fit and the picture follows each step as it happens. They keep the video's sound. All are made on your machine, with any ffmpeg build, at no AI cost.

```bash
php artisan video-demo:export post-a-job --format=gif --out=docs/post-a-job.gif
php artisan video-demo:export post-a-job --format=vertical --device=mobile
```

Downloads also has the video's steps as a [Pest browser test](The-Studio#a-pest-test-from-each-video).

Videos recorded before v0.17.0 don't know where each step happened, so their square and vertical copies stay centred; recording them again fixes that.

## Speed

Videos play faster than they were recorded, which makes clicks, typing and page changes snappy. Captions, title cards and pauses are held longer while recording, so they stay up long enough to read.

Choose 1× (real time), 1.25×, 1.5×, 2× or 3× for each video: in the form, with `--speed=1.5`, or when you record the same plan again, which costs nothing. New videos start at `VIDEO_DEMO_SPEED`, 1× unless you change it. At 1× the cursor, typing and scrolling move at a person's pace. Time spent waiting on your app (pages loading, the network settling after a click) is cut out at any speed, except while the voice-over is speaking, so a click goes straight to its result.
