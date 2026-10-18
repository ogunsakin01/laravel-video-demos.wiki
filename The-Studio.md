# The Studio

The studio is where videos are made, at `/video-demo/studio`. It is only registered when `APP_ENV` is `local` (or `VIDEO_DEMO_STUDIO=true`), and never in production unless you set `studio.allow_in_production`. When it is off, its routes, including the recorder's signed sign-in link, don't exist.

On a developer's machine the studio is open. Anywhere else it is enabled, such as a staging server, only users your `viewVideoDemoStudio` gate allows can use it; without the gate it is closed:

```php
Gate::define('viewVideoDemoStudio', fn ($user) => $user->isAdmin());
```

[![The studio: describe a video, choose its screens, style and spending limit, then review and publish it](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/studio-tour.gif?v=5616e73)](https://raw.githubusercontent.com/ogunsakin01/laravel-video-demos/main/docs/studio-tour.mp4?v=5616e73)

The tour shows describing a video, choosing its screens, style and spending limit, then reviewing the plan and publishing it. Click the preview for the full MP4.

## New video

Describe the flow, or type a few words and press **Complete with AI** (about a cent). Then choose:

| Field | What it does |
| --- | --- |
| **Length** | A target in seconds. Captions and pauses stretch or shrink to fit. |
| **Versions** | Desktop, TV, tablet, mobile. One plan is recorded on each; extra versions cost no AI. See [Styles and Screens](Styles-and-Screens). |
| **Style** | How the AI writes the video and how cards and captions look. |
| **Voice-over** and **Background music** | A narrator and a track, with Play buttons to hear them. None by default. See [Voice-over and Music](Voice-Over-and-Music). |
| **Record as** | The type of user the video shows the app as, such as Admin or Member, or a guest (signed out). Types come from your roles: spatie/laravel-permission, Laratrust, Bouncer, a `role_id` or `role`/`type` column, or an `is_admin` flag. Otherwise list them in `recorder.user_types`. |
| **Record on sample data** | On by default. Records against a copy of a database built for videos, instead of your own data. See [Sample Data](Sample-Data). |
| **Start page** | Search the pages that type of user can open, by title or address, or type any path (`/jobs/5`). |
| **Model and effort** | Which AI model plans the video, and how hard it thinks (Claude only). |
| **Spending limit** | The most this video may cost: $0.50 unless you change it here, or for every video with `VIDEO_DEMO_MAX_COST`. The AI is told its budget and stops before going over. |
| **Max steps** | The most steps the plan may have. Fewer steps make a shorter, cheaper plan. |
| **Playback speed** | 1× (real time) to 3×. |

The estimated cost updates as you change things, and stays in view as you scroll.

## The videos page

When something the [doctor](Command-Line) checks fails, such as the AI key, Node, Playwright or ffmpeg, the videos page and the New video page say what to fix, each with how, and **Check again** checks now. The checks are kept for ten minutes.

Lists every video with its status, length and cost, and the total spent on AI. The total counts every AI request as it happens, including Complete with AI, Improve with AI and ideas, and stays the same when a video is deleted. While a video is being made, the page keeps the total and each row up to date without reloading.

## The video page

Watch each version, read the plan, follow the progress and see what the video actually cost.

The sections below the video fold to their title and a one-line summary, such as "3 places suggested, all fit" or "Step 10 no longer works", so the page stays short. Open the ones you need; the page remembers which you opened. A section that needs you opens by itself: while it's working, when it failed, or when its form has an error.

While a video is being made, a bar at the top shows how far along it is and about how long is left. It's an estimate from the video's stage, length and versions, and counts down as it goes.

- **Stop** a video while it is being made: at once if it is still queued, otherwise before its next AI request or by closing the recording browser. You pay only for what was used.
- **View full error** on a failed video: the stack trace with code, a screenshot of the page the recording stopped on, the browser's errors and failed requests, and your app's own exceptions on sample data. See [Troubleshooting](Troubleshooting).
- **Try again**: with a new plan, or record the same plan again at no AI cost.
- **Make it again**: the same fields as the New video form, and one button. **Improve with AI** rewrites the description from how the video went (its plan, the steps that failed, its length), and from what you say should be better, if anything. It lists each change and why, and only fills in the form. With **Ask the AI for a new plan** off, the same plan is recorded again for free, with your new style, versions, speed or limit. Turn it on for a new plan; it turns on by itself when you change the description, length, user, start page, data or model.
- **Delete…**, at the top next to Unpublish and Publish (or Try again), first shows where the video is used: in the library, and every page in your code that shows it, by file and line. Those pages show nothing once it's gone; unpublish instead to keep the recording.
- **Publish** or **Unpublish** to the library, and copy the **Embed** code once published.
- **Plan**: every step, editable. Reword a caption or a voice-over line, fix a button's name, reorder or remove steps, then **Save and record it again** for free. See [Keeping Videos Up To Date](Keeping-Videos-Up-To-Date#edit-a-plan-by-hand).
- **Does it still work?** plays the video's steps in your app without recording them, at no AI cost, and shows the step that broke with a picture of the page. See [Keeping Videos Up To Date](Keeping-Videos-Up-To-Date).
- **Downloads**: each version's MP4, and copies made on request: a GIF, and square and vertical MP4s for social posts. See [Styles and Screens](Styles-and-Screens#gif-square-and-vertical-copies).
- **Other languages** makes the video in another language from its plan. See [Other Languages](Other-Languages).
- **Watching**, on a published video, shows how it is watched when the app counts it. See [The Library](The-Library#how-videos-are-watched).

### Where to put it

Once a video is ready, **Suggest where to put it** finds places in your app where people doing that task would see it. It opens the pages the video visits, as the same user and on the same sample data, lists their sections, and the AI picks two or three: the top of the form the video teaches, an empty state the task fills, a help panel beside it. It's one short request, about a cent, added to the video's cost.

It suggests the collapsible player, `<x-video-demo::player slug="…" collapsible />`: a slim "How-to video" bar people can open and minimise again, so it sits in a page without taking it over.

**Every spot is checked to fit.** The real player is put into the page, minimised and open, on a desktop and a phone screen, and the page is compared with how it was: it mustn't make the page scroll sideways, squeeze or push aside what's beside it (as dropping it into a row of cards would), or be clipped or covered. If one position fails (above the section, at its top inside it, or below it), the others are tried; a spot that can't fit anywhere is marked **May upset the layout**, with what the check found.

Each spot shows:

- **Pictures** of the page with the video in place and outlined: switch between desktop and phone, minimised and open.
- **Why** it fits, in one sentence, and whether it **fits** on desktop and phone.
- **How to add it**, in three steps: open the view at its line (with a button to copy the path), paste the tag (with the lines of code around it and the tag shown in place), and publish the video. The line is worked out from the section's opening tag in your view; for a page's whole content it's the first line inside your layout. When the section's text comes from the database or a translation, it can't be traced to a line, and the panel says so.

The tag shows nothing until the video is published. With no AI key set, or once the video has reached its spending limit, it suggests the top of the page the video starts on. The AI's cost shows with the spots and is added to the video's cost and to the total on the videos page. Nothing in your code is changed.

While it works, the panel shows a progress bar, the stage it's on and the time left. If no queue worker is running, the videos page, the new-video form and the video's page say so, with the command to start one; the warning goes away by itself once a worker starts.

### Pages are checked first

Before planning, the start page is opened as the chosen user; before recording, every page in the plan is. This costs no AI.

- **On sample data**, a page that fails (a 403, a redirect to sign-in, an error) goes back to the AI with the reason, since it usually means data is missing, such as a permission or a profile photo, which it can add.
- **On your own data**, a failing page stops the video with the problem listed at the top, including Laravel's error message, and a **Try again on sample data** button.

### The plan is rehearsed before it is recorded

Once the pages pass, the plan is played on every screen you chose, as fast as it goes and without recording, on a copy of the sample database (so the recording starts from the same data). A step that doesn't work, such as a field the AI named "Title" when the page says "Job title", goes back to the AI with the page as it was, and the fixed plan is rehearsed again. The progress shows **Rehearsing the plan**. A failed rehearsal counts as one of the video's repairs (`limits.max_repairs`, 2). It costs no AI and takes a few seconds; set `VIDEO_DEMO_REHEARSE=false` to skip it. Videos recorded on your own data aren't rehearsed, as it would make every change twice. A plan recorded again as it was (**Record the same plan again**, `video-demo:refresh`) is rehearsed too: no AI fixes it then, but a step that no longer works stops the video in seconds, before the voice-over or any recording, and **Try again with a new plan** lets the AI fix it.

Each version (desktop, mobile…) is recorded on its own fresh copy of the sample database, as it was rehearsed, so what one version saves, such as a goal set or a job posted, doesn't change what the next one shows.

### Signing in partway through

A video can start signed out and sign in where its flow needs an account: "a visitor browses the jobs, joins, and looks around the member area". Record it as a guest; the AI adds a **sign in** step where the member pages start, which signs in out of view as a ready-made user of a type (or the default user, `VIDEO_DEMO_LOGIN_AS`) and opens the next page as them. A video recorded as one type can switch to another the same way. On sample data the user is the one made for that type.

An account made during the video, by filling in the sign-up form, usually can't go further: email verification needs an inbox, and a CAPTCHA can't be solved. So a video about joining shows the sign-up form, then signs in as a member to show what members get. A page that sends the video to sign in or to verify an email, or that answers 403 or another 4xx (a "complete your profile to see members" gate, say), fails its step and goes back to the AI, rather than the video carrying on over the wrong page. On sample data the AI gives the user a sign-in step uses what those pages check for, such as a finished profile and a photo, and the video says so ("Once your profile is complete, you can message other members"). In the plan editor, the step has the page to open and the type of user.

### Cookie banners

The recorder accepts your app's cookie or consent banner before recording starts, out of view, by clicking its accept button ("Accept all", "Accept", "Allow all", "I agree"…, only inside something about cookies), so it shows on no page of the video. Set `VIDEO_DEMO_COOKIE_BANNER=leave` to show it, or to the button's CSS selector (such as `#cookie-accept`) when it isn't found.

### The AI can look at a page

While planning, the AI reads your code. When the code doesn't settle what a page shows (a label from a translation key, a component or the database, or a [separate frontend](Separate-Frontend) whose code it can't read), it can open the page as the video's user and see its headings, links, buttons and field labels, with secrets hidden. Each look costs about as much as reading a long file, roughly a cent, so it looks only when needed and at most three times per video (`VIDEO_DEMO_PAGE_LOOKS`, 0 turns it off). The progress shows **Looked at /jobs/create**.

### A Pest test from each video

**Downloads** on a video's page has **Pest browser test**: the video's plan as a test for [Pest's browser plugin](https://pestphp.com/docs/browser-testing), made at no AI cost. Every help video is then also a test that the flow still works.

```php
test('Post a job', function () {
    $page = visit('/jobs');

    $page
        ->click('Post a job')
        ->type('Job title', 'Head of Support')
        ->select('Contract', 'Full time')
        ->check('Remote friendly')
        ->click('Publish job')
        ->assertSee('Head of Support')
        ->assertNoJavaScriptErrors();
});
```

Elements are found the way Pest finds them: by label, name or exact text, which is what the plan uses; by placeholder or CSS where that is all it has. Captions, cards and pauses are left out. A step Pest can't be pointed at the same way, such as a button with only an icon, gets a comment saying so. From the command line: `php artisan video-demo:export post-a-job --format=pest --out=tests/Browser/PostAJobTest.php`.

To run it, install the plugin (`composer require pestphp/pest-plugin-browser --dev`, then `npm install playwright` and `npx playwright install`), and let `tests/Pest.php` give the Browser folder your app's test case: `->in('Feature', 'Browser')`. The video ran on sample data, so give the test the records its pages need, with factories or seeders, The test signs in as the kind of user the video was recorded as: a factory user given the role from spatie/laravel-permission, a role column or an admin flag, or, for types set up another way, a factory user with a comment saying which type to make.

## Payments and other services

- **Embedded fields**, such as Stripe Elements or PayPal buttons, sit in iframes. Plan steps can reach into them, and when a step fails the AI is shown each iframe and what's inside it.
- **Hosted pages on another site**, such as Stripe Checkout, are reached by clicking through from your app.
- **Test mode only.** Put the provider's test card numbers or test accounts in `ai.notes` (for Stripe, `4242 4242 4242 4242`). Never use real payment details.
- **Things that arrive later**, such as a payment webhook, only work if your local app receives them, for example with `stripe listen --forward-to` your local address. The plan's `wait` step then waits for the result.
- **Can't be automated:** CAPTCHAs, "Sign in with Google" and similar logins, codes sent by SMS, and email links. Sign the recorder in directly, or turn these off locally.

## Other pages

- **Videos**: every video with its status, length and cost. Tick several to publish, unpublish or delete them together. Deleting shows where each is used first.
- **Ideas**: the AI reads your routes and suggests the videos your users most need, each for the type of user who does it (from your roles and the routes' middleware). **Make this video** fills in the form, including who it is recorded as. Ideas are saved; **Suggest more** adds to them, **Replace all** starts over. About a cent or two.
- **Examples**: the same short video in each built-in style, to compare them. Streamed from GitHub; turn the page off with `VIDEO_DEMO_EXAMPLES=false`.
- **Styles**: edit the built-in styles or add your own. See [Styles and Screens](Styles-and-Screens).
- **Requested by users**: searches in your library that found nothing. Click one to start a video.
