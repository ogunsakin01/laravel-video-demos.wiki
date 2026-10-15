# The Library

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

To restyle the library pages, publish the views:

```bash
php artisan vendor:publish --tag=video-demo-views
```

## Videos users ask for

When a search finds nothing, users can ask for a video. Requests are stored in production. To see them in your local studio, set the same `VIDEO_DEMO_REQUESTS_TOKEN` in both environments and `VIDEO_DEMO_PRODUCTION_URL` locally.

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
