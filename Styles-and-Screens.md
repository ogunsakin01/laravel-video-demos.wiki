# Styles and Screens

## Styles

A style sets how the AI writes a video (its "direction") and how title cards and captions look. Each video keeps a copy of its style, so editing a style later doesn't change videos already made.

| Style | Feel |
| --- | --- |
| Clean walkthrough | Calm and clear. A title card, a short caption for each part, a closing card. |
| Quick tip | As short as it can be. No title cards. |
| Detailed tutorial | Explains each step and why. |
| Product showcase | Shows off what the app does. |
| Promo ad | Short, punchy, with abstract line art that draws itself on, and words that rise into place. |
| Spotlight | Dark mode, the camera zooming in on each step, and an outline around what is being used. A polished feature reel. |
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

## Speed

Videos play faster than they were recorded, which makes clicks, typing and page changes snappy. Captions, title cards and pauses are held longer while recording, so they stay up long enough to read.

Choose 1× (real time), 1.25×, 1.5×, 2× or 3× for each video: in the form, with `--speed=1.5`, or when you record the same plan again, which costs nothing. New videos start at `VIDEO_DEMO_SPEED`, 1× unless you change it. At 1× the cursor, typing and scrolling move at a person's pace. Time spent waiting on your app (pages loading, the network settling after a click) is cut out at any speed, except while the voice-over is speaking, so a click goes straight to its result.
