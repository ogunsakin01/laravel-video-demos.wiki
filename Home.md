# Laravel Video Demos

Describe a flow in your Laravel app and get a recorded how-to video of it.

An AI model reads your app's code and plans the walkthrough. Claude is the default; OpenAI, Gemini, local models and others also work. Playwright then records it in a real browser against your local copy of the app, with a cursor, captions and title cards. You choose the length, the style and the screens (desktop, TV, tablet, mobile), and you see the cost before anything is spent.

Videos are made on your machine and published to any Laravel disk. Your production app shows them in a ready-made help library, or inside your own pages with a Blade component.

```bash
composer require ogunsakin01/laravel-video-demos
php artisan video-demo:install
```

## See it

[![Laravel Video Demos in dark mode: describe a flow, and the AI plans and records it](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/promo.gif?v=c0742c2)](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/social/laravel-video-demos-promo.mp4?v=c0742c2)

[Full video (MP4, about three minutes)](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/social/laravel-video-demos-promo.mp4?v=c0742c2): describing a video, the cost, sample data, checking that videos still work, editing a plan, help on each page, other languages, downloads, your logo and watch counts.

The studio, where you make them:

[![The studio: describe a video, choose its screens, style and spending limit, then review and publish it](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/studio-tour.gif?v=5616e73)](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/studio-tour.mp4?v=5616e73)

The library, where your users watch them:

| Desktop | Mobile |
| --- | --- |
| [![The library on desktop](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/library-tour.gif?v=5616e73)](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/library-tour.mp4?v=5616e73) | [![The library on mobile](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/library-tour-mobile.gif?v=5616e73)](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/library-tour-mobile.mp4?v=5616e73) |

## Where to start

| If you want to… | Read |
| --- | --- |
| Install it, and check it's set up properly | [Setup Checklist](Setup-Checklist) · [Installation](Installation) |
| Update it | [Upgrading](Upgrading) |
| Make your first video | [The Studio](The-Studio) |
| Record without your own data, as any type of user | [Sample Data](Sample-Data) |
| Choose how videos look and which screens they cover | [Styles and Screens](Styles-and-Screens) |
| Add a narrator and background music | [Voice-over and Music](Voice-Over-and-Music) |
| Show videos to your users | [The Library](The-Library) |
| Record a Vue, React or other frontend that uses your Laravel app as its API | [Separate Frontend](Separate-Frontend) |
| Make videos from scripts, CI or an AI agent | [Command Line](Command-Line) |
| Build your own screens on top of it | [Using It From Code](Using-It-From-Code) |
| Use another AI provider, or keep costs down | [AI Providers and Costs](AI-Providers-and-Costs) |
| Change a setting | [Configuration](Configuration) |
| Fix an error | [Troubleshooting](Troubleshooting) · [FAQ](FAQ) |
| Know what is sent where | [Security](Security) |

## How a video is made

1. **You describe the video** in the studio. A few words are enough: **Complete with AI** turns them into a full description with a title, start page and length.
2. **A sample database is prepared.** A copy of a database built from your migrations and seeders, with a user of the type you chose. Your own data isn't used. See [Sample Data](Sample-Data).
3. **The AI reads your code.** It gets your route list and read-only access to the folders you allow, never `.env`, with anything that looks like a secret hidden. It works out what the pages need, adds that data, and writes a step-by-step plan: go to a page, click a button, type into a field, show a caption. When the code doesn't settle a label (a translation key, a component, text from the database), it looks at the page instead of guessing.
4. **Pages are checked and the plan is rehearsed** in a browser before any recording, at no AI cost. The rehearsal plays the plan as fast as it goes, on a copy of the sample database, so a step that doesn't work goes back to the AI before anything is recorded.
5. **Playwright records the plan** once per screen you chose. If a step still fails, the AI gets the error and the page, fixes the plan, and the recorder tries again.
6. **ffmpeg encodes** each recording to MP4 with a poster image.
7. **You watch it and publish it** to your storage disk, where your production app's library reads it.

The plan is stored with the video, so after your app's design changes you can record it again at no AI cost.

## Requirements

- PHP 8.3+ and Laravel 12 or 13
- Node.js 18+ and ffmpeg on the machine where you make videos (not in production)
- An [Anthropic API key](https://console.anthropic.com/), or another provider's key through Prism

## Links

- [Package on Packagist](https://packagist.org/packages/ogunsakin01/laravel-video-demos)
- [README](https://github.com/ogunsakin01/laravel-video-demos#readme)
- [Changelog](https://github.com/ogunsakin01/laravel-video-demos/blob/main/CHANGELOG.md)
- [Report a bug or ask for a feature](https://github.com/ogunsakin01/laravel-video-demos/issues)
