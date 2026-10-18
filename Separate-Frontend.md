# Separate Frontend

For apps whose pages are a Vue, React or other frontend on its own address, using the Laravel app as its API, such as a Vite app at `http://localhost:5173` talking to Laravel at `http://localhost:8000`. The package goes in the Laravel app as usual; the studio runs there too.

```dotenv
APP_URL=http://localhost:8000                  # the Laravel app (the API)
VIDEO_DEMO_FRONTEND_URL=http://localhost:5173  # where videos are recorded
VIDEO_DEMO_SIGN_IN=sanctum-token               # how the recorder signs in (below)
VIDEO_DEMO_TOKEN_KEY=token                     # the localStorage key the frontend reads its token from
```

Run both while you make videos. Without `VIDEO_DEMO_FRONTEND_URL`, nothing changes.

## Signing in

The recorder doesn't type a password. The Laravel app, which knows how its own sign-in works, makes what the browser needs for the user a video is recorded as, and the recorder puts it in place before the first page opens.

| `VIDEO_DEMO_SIGN_IN` | For | What the browser gets |
|---|---|---|
| `session` (default) | Sanctum's cookie-based SPA sign-in, with the frontend on the same site | The app's login session |
| `sanctum-token` | Sanctum API tokens | A token for an hour, in `localStorage` under `VIDEO_DEMO_TOKEN_KEY`. The user model needs `HasApiTokens`. |
| `jwt` | `php-open-source-saver/jwt-auth` or `tymon/jwt-auth` | A JWT, in `localStorage` under `VIDEO_DEMO_TOKEN_KEY` |
| `custom` | Anything else | Whatever your callback returns |

With `custom`, register the callback in a service provider:

```php
use Ogunsakin01\VideoDemo\Facades\VideoDemo;
use Ogunsakin01\VideoDemo\Recording\SignIn;

// Passport, sent as a header on every request to the API
VideoDemo::signInUsing(fn ($user) => SignIn::header('Authorization', 'Bearer '.$user->createToken('video-demo')->accessToken));  // see Tokens below

// A token the frontend keeps in sessionStorage, plus a cookie
VideoDemo::signInUsing(fn ($user) => SignIn::sessionStorage('auth', $user->createToken('video-demo')->plainTextToken)->withCookie('team', (string) $user->team_id));
```

`SignIn` takes any mix of `cookie()` (sent to the API), `localStorage()` and `sessionStorage()` (on the frontend) and `header()` (on every request to the API), each with a `with…()` form to add more.

**SSO** (Google, Microsoft, Okta, SAML): after the identity provider, most apps create their own session or token. Make that one in the callback, as above, and the recorder never goes through the identity provider: no third-party pages, MFA or real passwords.

Sign-in comes from a signed link that lasts ten minutes and only exists while the studio is enabled, so never in production. Tokens never appear in logs, results or anything sent to the AI.

## Sample data

Videos record on [sample data](Sample-Data) as usual. The recorder adds a signed header to the frontend's requests to the API, so they reach the video's own database, and tokens are made in that database for its user. The browser never sees the header, so your CORS settings don't need to change.

The header goes on requests to `APP_URL` (or `VIDEO_DEMO_BASE_URL`) and to the frontend's own address, so a dev server that passes `/api` on to Laravel (Vite's proxy, say) works too. Requests to any other address don't get it, and would reach your own database: if `APP_URL` says `127.0.0.1`, the frontend shouldn't call `localhost`. With `session` sign-in through a proxy, the session cookie belongs to the API's address, so use a token sign-in there.

## Page checks and refused requests

Before any AI is spent, each page the video uses is opened and checked. For a separate frontend, a page is also reported when a request it makes to the API fails with a server error, or is refused (401, 403) for the video's user, with Laravel's message (`GET /api/reports returned HTTP 500: Undefined variable $total`), or when the frontend sends the browser to its own sign-in page. Other answers, such as an optional endpoint's 404, are the frontend's to handle.

While recording, a change a step sends (POST, PUT, PATCH or DELETE) that the app refuses with a 4xx fails that step with Laravel's message (`POST /api/jobs returned HTTP 422: The location field is required.`), and the AI fixes the plan. Laravel Precognition's live validation, broadcasting sign-in and a guest's 401 are left alone. So a video of a separate frontend can't show a change being refused on purpose yet. When a step fails after a server error from the API, the error says so, with Laravel's message.

With Sanctum's cookie sign-in, Laravel refuses changes without its CSRF token (419). Axios sends it to another address only with `axios.defaults.withCredentials = true` and `axios.defaults.withXSRFToken = true`.

## Tokens

Each recording, rehearsal, page check and look signs in again. With `sanctum-token`, tokens last an hour and the recorder's expired ones are removed when it signs in. On sample data they go with the video's database. For your own tokens in `custom`, give them a short life too, or run `php artisan sanctum:prune-expired`.

## The frontend's code

Set the frontend's repository, and the AI reads its router and components as it reads the Laravel code:

```dotenv
VIDEO_DEMO_FRONTEND_PATH=../web   # from the Laravel app's root, or a full path
```

Its files are read under `frontend/`, from the folders in `frontend.code` (`src` by default) only, never files matching `ai.code.deny` (such as `.env`), and with secrets hidden as in code. Without it, the AI [looks at the frontend's pages](The-Studio#the-ai-can-look-at-a-page) for their labels instead, and the [rehearsal](The-Studio#the-plan-is-rehearsed-before-it-is-recorded) catches the rest.

The files it read are noted on the video, so a change in the frontend's repository flags it too:

```bash
php artisan video-demo:verify --changed=origin/main --frontend-changed=origin/main
php artisan video-demo:refresh --changed=<before> --frontend-changed=<frontend before> --fix
php artisan video-demo:preview --frontend-changed=<base>
```

## Videos inside the frontend

```html
<script src="https://your-app.com/help/videos/embed.js" defer></script>

<video-demo-player slug="post-a-job"></video-demo-player>   <!-- one video -->
<video-demo-help></video-demo-help>                          <!-- the videos for this page -->
```

See [The Library](The-Library#in-any-frontend-vue-react). A separate frontend's videos are matched to its pages by their paths, so publish them (again) after setting `VIDEO_DEMO_FRONTEND_URL`.

## Not yet
- The studio's start-page list (`VideoDemo::pages()` too) is empty, as Laravel's routes are the API here: type the start path. Video ideas are still made from those routes, so an idea may name an API path as its start page; change it to the frontend's.
- A page with an id in its path (`/jobs/42`) is matched by that exact path, not as a pattern.
