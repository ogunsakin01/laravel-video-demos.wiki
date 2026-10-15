# Other Languages

A video is written and spoken in the language of your app's pages, or one you choose when you make it (see [The Studio](The-Studio)). Once it is made, you can make the same video in more languages from its plan, without planning it again.

## Make a video in another language

On a finished video's page, under **Other languages**, pick the language and a voice that speaks it, then press **Make it in this language**. From the command line:

```bash
php artisan video-demo:translate post-a-job fr es pt-BR --publish
```

For each language:

1. **The AI translates the words**: the title, summary, captions, title cards, chapters, voice-over lines and the sample text typed into fields. It costs about a cent, and counts toward the video's spending limit.
2. **The steps are checked with your app in that language.** If your app translates its own labels, a button called "Post job" may now be "Publier l'offre". A step whose element isn't found goes back to the AI with the page as it is, and it finds the element again. It tries a few times; if a step still fails, the video stops with the step, and you can [edit the plan](Keeping-Videos-Up-To-Date#edit-a-plan-by-hand) yourself.
3. **It is recorded**, with your app in that language.

Each language is a video of its own, linked to the original, with its own page in the studio, so you can publish, edit and record it again like any other. Its slug is the original's with the language added, such as `post-a-job-fr`.

## Your app in another language

While it records a video in another language, the recorder sets the browser's language and sends a `video_demo_locale` cookie. Where the studio is enabled, the package reads it and sets the app's locale, so `__()` and `@lang` show that language. If your app chooses its locale in its own middleware, from the user's settings or the session say, that wins: set the sample user's language in your seeder, or read the cookie in your middleware too.

Apps in one language need nothing: their pages stay as they are, and only the video's words are translated.

## Who sees which

- `<x-video-demo::player slug="post-a-job" />` plays the version in the page's language (the app's locale) when there is one, and the original otherwise. `language="fr"` picks one; `:language="false"` always plays the video named.
- The library lists each video once, in the viewer's language where there is a version in it. A video's page lists its languages, each in its own name ("Français", "Español").
- `<x-video-demo::help />` and `VideoDemo::forPage()` list originals; the player in them picks the language.

## From code

```php
$french = VideoDemo::translate($video, 'fr');                       // queued
$spanish = VideoDemo::translate($video, 'es', ['voice' => 'openai:marin', 'queue' => false]);
```

The voice must speak the language: the cloud voices speak nearly any, a Mac's own voices about 40, and the local Kokoro voices English only. When you don't choose one, the original's voice is used if it speaks the language, and no voice otherwise.
