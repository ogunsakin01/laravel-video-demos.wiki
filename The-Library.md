# The Library


| Desktop | Mobile |
| --- | --- |
| [![The library on desktop](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/library-tour.gif?v=5616e73)](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/library-tour.mp4?v=5616e73) | [![The library on mobile](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/library-tour-mobile.gif?v=5616e73)](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/library-tour-mobile.mp4?v=5616e73) |

The tour shows videos inside your app, help on each page, searching, each screen size, a video in French, and asking for a video that is missing. Click a preview for the full MP4.

Your users watch videos in the library:

| Library | Address | Shows |
| --- | --- | --- |
| Public | `/help/videos` | Videos marked public |
| Private | `/admin/videos` | All published videos, plus the videos users asked for. Behind `auth`. |

Both prefixes, their middleware and their domains are in the config (`library.public`, `library.private`). The private library uses Laravel's `auth` middleware, which sends signed-out visitors to your `login` route; if your app signs people in another way, change `library.private.middleware`.

The library reads the published manifest, so production needs only the storage disk, not the studio or its database.

## In your own pages

```blade
{{-- Plays the version that suits the viewer's screen --}}
<x-video-demo::player slug="post-a-job" />

{{-- Always the mobile version --}}
<x-video-demo::player slug="post-a-job" device="mobile" />

{{-- A slim "How-to video" bar that opens into the video and minimises again --}}
<x-video-demo::player slug="post-a-job" collapsible />

{{-- A search box that opens the library --}}
<x-video-demo::search placeholder="How do I…" />
```

`collapsible` suits a video placed inside a page, such as above a form: it starts minimised (add `open` to start it open), takes its colours from your page so it fits light and dark designs, and remembers whether each viewer keeps it open. It needs no JavaScript to open and close.

Each published video's page in the studio has this code ready to copy, plus a plain HTML `<video>` tag for pages outside your app.

A video made in [other languages](Other-Languages) plays in the page's language when there is a version in it. `language="fr"` picks one, and `:language="false"` always plays the video named.

## Videos for this page

Put this in your layout once, and every page shows the videos made of it:

```blade
<x-video-demo::help />
```

It shows a **Videos for this page** button that opens into the list, each ready to play. Pages no video shows render nothing. Pages are matched by route, so a video that opens `/jobs/7` is listed on `/jobs/42` too, and videos that start on the page come first.

| Attribute | What it does |
| --- | --- |
| `route="jobs.create"` or `route="/jobs/create"` | List another page's videos |
| `area="private"` | Include private videos |
| `label="Help with this page"` | The button's words |
| `:open="true"` | Start it open |

It takes its font from your page, and its colours follow light and dark mode. `VideoDemo::forPage('jobs.create')` gives the same list for a menu of your own. Videos published before v0.17.0 don't know their pages yet: publish them again (or run `video-demo:refresh`) to list them.

To restyle the library pages, publish the views:

```bash
php artisan vendor:publish --tag=video-demo-views
```

## Videos users ask for

When a search finds nothing, users can ask for a video. Requests are stored in production. To see them in your local studio, set the same `VIDEO_DEMO_REQUESTS_TOKEN` in both environments and `VIDEO_DEMO_PRODUCTION_URL` locally.

## How videos are watched

Set `VIDEO_DEMO_STATS=true` in production to count:

- **Plays**, and how many viewers reach a quarter, half, three quarters and the end of each video. The player sends these as the video plays, once per page view.
- **Searches that found nothing**, by their words.

Only daily totals are kept, in the `video_demo_stats` table: no cookies, IP addresses or user ids. With the requests token set (above), the studio reads them from production:

- A published video's page shows its plays, how many watched to the end, and where most viewers stop, such as "between 25% and 50%, around 0:23, in 'Fill in the details'".
- The videos page lists searches that found nothing, each a link to start a video.
- **Ideas** puts what users asked for and searched for first.

## Publishing to production

Videos are made locally but watched in production, so both must reach the same files. Use a shared disk, such as S3 or R2:

```dotenv
VIDEO_DEMO_DISK=s3
```

- Videos on a local disk (such as `public`) are linked by path, `/storage/video-demo/…`, so they play at whatever address the app is opened at.
- Disks on another host, such as S3 or a CDN, keep their full address.
- Private videos get temporary links on disks that support them. On a public disk, anyone with a private video's address can open it, so use a private bucket for private videos.

## After a redesign

Plans are stored with the videos, so after your app's look changes, record them again at no AI cost:

```bash
php artisan video-demo:refresh     # every published video
```

Or use **Record the same plan again** on one video.
