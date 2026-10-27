# Troubleshooting

Run `php artisan video-demo:doctor` first. It checks everything making videos needs (the AI key, the app's address, Node, Playwright, ffmpeg, the queue and a worker, the user to record as…) and says how to fix what isn't right.

Each video's page shows its progress log and, when something fails, what went wrong. Start there.

**View full error** under "What went wrong" opens everything behind it, laid out like Laravel's error page:

- the exception and its stack trace, with the code around each of your app's frames
- for a step that failed while recording: a screenshot of the page, the step, Playwright's full message, the browser's console errors and failed requests, and the page structure the recorder saw
- on sample data, any exception your app threw while it was recorded, with its own stack trace
- the video's settings and your PHP, Laravel and package versions

**Copy as Markdown** copies it all, ready to paste into an issue or an AI chat.

A step that waits for something which never appears, right after a click, often means the click didn't do what the plan expected. Check the screenshot and the failed requests. A form that is sent twice (two scripts both handling its submit), for example, undoes a toggle.

## A page in your app has a problem, so the video wasn't recorded

The page check opened a page as the chosen user and it failed: an HTTP error such as 403, a redirect to sign-in, a JavaScript error, or no response.

- **On your own data**, it usually means your local user doesn't have what the page needs, such as a role, a permission or a finished profile. Press **Try again on sample data**: the AI reads the page's middleware and policies and adds what is missing. See [Sample Data](Sample-Data).
- **On sample data**, the AI has already tried. The detail under the page (Laravel's error message, such as "Add your photo to meet people here") says what blocked it. Say in the description what the user needs, or add it to `ai.notes`.
- **A 500 error** is a bug in the page itself. Open it in your browser as that user and fix it.

## page.goto: Timeout 30000ms exceeded

The page didn't arrive in time. From 0.9.1 the recorder waits up to a minute for the page itself and doesn't wait for slow images or scripts from other sites, which caused most of these. If you still see it:

- Open the page in your browser. If it's slow there too, the recorder will be too.
- Check the app is running at `APP_URL` or `VIDEO_DEMO_BASE_URL`.
- With `php artisan serve`, set `PHP_CLI_SERVER_WORKERS=4`.

## Building the sample database every time

The base database is rebuilt only when the contents of a migration, seeder or factory change. Versions before 0.9.1 also rebuilt it after every `composer update`; update the package to fix that. A video waiting for a rebuild says "Building the sample database" in its progress; later videos copy it in under a second.

## Your migrations could not run on SQLite

Sample data uses SQLite. A migration with MySQL-only SQL (a raw `ALTER TABLE … MODIFY`, a fulltext index on old SQLite) stops the build. Guard it:

```php
if (DB::getDriverName() === 'mysql') {
    DB::statement('...');
}
```

Or record on your own data: untick **Record on sample data**, or set `VIDEO_DEMO_SAMPLE_DATA=false`.

## Object of class Closure could not be converted to string

Fixed in 0.7.1. It happened in apps whose controllers add middleware with `$this->middleware(function ...)`. Update the package.

## database is locked

Your app keeps its data in SQLite, and the video's progress, the queue, sessions and cache all write to that one file. Since v0.18.4 a video's save that finds the file locked tries again, but the app's own writes can still fail. Let SQLite take turns: in `config/database.php`, give the `sqlite` connection

```php
'busy_timeout' => 5000,
'journal_mode' => 'wal',
```

`php artisan video-demo:doctor` checks this. A video that failed this way has its plan kept: **Record the same plan again** records it at no AI cost.

## The video was made by the old version after I updated

A running queue worker keeps the code it started with. Run `php artisan video-demo:install` (it restarts workers), then make sure `php artisan queue:work video-demo` is running.

## The video is started twice, or the queue says the job timed out

Your queue connection's `retry_after` is shorter than the video takes. Leave `VIDEO_DEMO_QUEUE_CONNECTION` empty to use the package's own connection, or raise `retry_after` to at least 1800.

## Nothing happens after I press Generate

No worker is running for the package's queue:

```bash
php artisan queue:work video-demo
```

## ffmpeg could not be run / signal 6

Install ffmpeg, or point `VIDEO_DEMO_FFMPEG` at a copy. Bundled builds, such as Remotion's, may need a wrapper script; see [Installation](Installation#ffmpeg-that-isnt-on-your-path).

## Playwright is not installed

Run `php artisan video-demo:install`. If you removed it with `video-demo:clean --browser`, the install puts it back.

## Videos in my app don't play in the recording

Playwright's Chromium can't play MP4. Set `VIDEO_DEMO_BROWSER_CHANNEL=chrome`.

## The voice-over couldn't be made

The video is still made, silent, and the log says why. "The local voice is not installed": run `php artisan video-demo:install-voice`. `video-demo:refresh` stops instead, so a deploy never publishes a video without its voice. The voice list only offers voices that work on your machine, so pick one from it again after moving a project.

## Play sample or Play shows an error

Samples are spoken in the web request. If your `VIDEO_DEMO_FFMPEG` is a wrapper script that uses `$HOME`, note that web servers often don't set `HOME`; use full paths in the script. Videos themselves are made by the queue worker.

## Could not find a visible element

A step's button or field wasn't on the page as the plan expected. On sample data this is usually found by the rehearsal, before anything is recorded ("Rehearsal: Step 4 failed…"). The AI gets the page as it was and fixes the plan, up to the repair limit (`limits.max_repairs`). If it keeps failing, make the description more precise, give a start page, or name the exact labels in the description.

## The AI couldn't find this in the app

"The AI couldn't find this in the app, so nothing was recorded: …" means the video asked for a flow the app doesn't have. The AI says what it looked for and what the app has that is closest. Nothing is recorded, rather than a video of title cards describing a feature that isn't there. Describe a flow the app has, or give the start page where it is.

A flow the app has in another form, such as a step-by-step wizard that is now one page, is recorded as the app does it now, with the difference in the plan's summary. Before v1.0.2 it was refused this way: update the package and use **Try again**.

Two other messages stop such a video early:

- "The start page /… isn't one of the app's pages": it answers 404 and no route matches it, so no AI was spent. Choose a start page the app has. A page whose route exists but whose record is missing (`/jobs/42`) still goes to the AI, which can add the record on sample data.
- "The plan has only cards, captions and pauses": a plan, from the AI or edited by hand, has to show the app. Add the steps that do.

## The database has no users table

The video records as a type of user, but the app's database has no table for its users, so none can be found or made:

- **On your own data**: "The user [admin@example.com] to record as can't be found: the database has no [users] table." Run the app's migrations, or record the video as a guest.
- **On sample data**: the sample database "has no [users] table, as the app's migrations don't make one." Add a migration that makes the table, or record the video as a guest.

`php artisan video-demo:doctor` warns about it, and about types of user no user has yet: fine on sample data, where one is made for each video, but needed on your own data.

## The app refused a request

A step failed with "The app refused a request: POST /api/jobs returned HTTP 422: The location field is required." With a [separate frontend](Separate-Frontend), a change a step sends (POST, PUT, PATCH or DELETE) that the app refuses with a 4xx fails that step, with Laravel's message, so a video isn't made showing the error.

- **422:** the plan left a field empty or typed a value the validation rejects. The AI gets the message and fixes the plan.
- **419 (CSRF token mismatch):** with Sanctum's cookie sign-in, the frontend doesn't send Laravel's CSRF token to the API's address. With axios, set `axios.defaults.withCredentials = true` and `axios.defaults.withXSRFToken = true`.
- **403:** the video's user may not do it. Record as another type of user.

## Signing the recorder in failed (separate frontend)

The error says why:

- "No JWT package was found": `VIDEO_DEMO_SIGN_IN=jwt` without jwt-auth installed.
- "The user model has no createToken()": `sanctum-token` without `HasApiTokens` on the user model.
- "no VideoDemo::signInUsing() callback is registered": `custom` without the callback.
- "isn't a way to sign in": `VIDEO_DEMO_SIGN_IN` isn't one of `session`, `sanctum-token`, `jwt` or `custom`.
- "Signing in failed with HTTP 404": the studio isn't enabled where the Laravel app runs, or the user to record as wasn't found.
- A connection error: the Laravel app isn't running at `VIDEO_DEMO_BASE_URL` (`APP_URL` when that isn't set).

See [Separate Frontend](Separate-Frontend#signing-in).

## Published videos are missing from the studio

The studio keeps its videos in your app's database, and the library keeps published ones on the storage disk. If the database is reset (`migrate:fresh`, a new machine, a restored backup), published videos keep playing but the studio no longer lists them.

Run `php artisan video-demo:install`, or press **Bring them back** on the studio's videos page. Each published video comes back with its plan, style, voice and recordings, saved next to its files when it was published. Videos published before v0.17.11 come back from what the library lists, without their plan: ask for a new plan to record them again.
