# Wall Bypass Build

The published extension does **not** include the old Reddit login-wall bypass. This page documents the separate local build for people who understand the risks and want to compile it themselves.

## What it is

Logged-out visitors to `old.reddit.com` are redirected to `/login/?reason=lor2&dest=…`. Reddit still serves the old UI to some crawler user-agents, so the wall-bypass build sends requests to `old.reddit.com` with a crawler user-agent instead of the browser's own. It also adds a prompt on the login wall and an option in **Settings → Advanced**.

The feature is off by default and only works on the old Reddit UI (v1).

## Why it is not published

- **Reddit's User Agreement** prohibits circumventing restrictions Reddit places on the service. Reddit may treat this as a breach and may act on the account or the traffic.
- **Chrome Web Store and Microsoft Edge Add-ons** policies prohibit circumventing login restrictions or paywalls. Shipping the feature would put the listings at risk.
- It relies on Reddit continuing to serve the old UI to a specific crawler user-agent. That can change at any time, without notice.

The code is kept behind a build flag so the published extension contains no trace of the ruleset, the manifest entry, the setting, the prompt or its translations.

## Build it

From `src-webpack/`:

```bash
npm i

# Production
npm run build-c-wall-bypass   # dist/chrome
npm run build-f-wall-bypass   # dist/firefox
```

Load the output folder as an unpacked extension, the same way as a normal development build:

- **Chromium-based browsers:** `chrome://extensions` → Developer mode → Load unpacked → `dist/chrome`
- **Firefox (temporary):** `about:debugging#/runtime/this-firefox` → Load Temporary Add-on → `dist/firefox/manifest.json`

### Installing in Firefox permanently

A temporary add-on is removed when Firefox closes. To keep it installed, use **about:addons** → the gear menu → **Install Add-on From File…** and pick an `.xpi` file.

1. Build the Firefox dist folder (`npm run build-f-wall-bypass`) and zip the *contents* of `dist/firefox/` into a `.xpi` (the `manifest.json` must be at the root of the archive, not inside a subfolder). Rename the `.zip` to `wall-bypass.xpi`.
2. Open `about:addons`, click the gear icon, choose **Install Add-on From File…**, and select the `.xpi`.
3. Confirm the install prompt.

Standard release Firefox only installs signed add-ons, so an unsigned local build is rejected there. Use Firefox Developer Edition, Nightly or ESR and set `xpinstall.signatures.required` to `false` in `about:config` first. It may still be removed on update unless you keep that setting.


## What the build adds

- `rv1_ua_ruleset` - a `declarativeNetRequest` ruleset that sets the `User-Agent` header on `main_frame` and `xmlhttprequest` requests to `old.reddit.com`, with a higher-priority `allow` rule for login, register, password, verification and OAuth paths. Those paths must keep the normal user-agent so the real login form and sign-in flow still work.
- The ruleset registration in `manifest.json`.
- The **Settings → Advanced** toggle (`bypassOldRedditLoginWall`).
- The prompt shown on `old.reddit.com/login/?reason=lor2`, with **Open without logging in** (enables the ruleset and reopens the original page with a `re_bypass` cache-buster) and **Go to reddit.com** (switches to v3 with `re_v3=1`).
- A guard that turns the bypass off automatically as soon as a logged-in old Reddit page is seen, so authenticated requests are not sent with the crawler user-agent and the account's session cookie.

The normal `npm run build-c` / `npm run build-f` commands run `build/verify_no_wall_bypass.js` after webpack and fail if any bypass string is found in `dist/`. That includes `FeedFetcher`, `rv1_ua_ruleset`, `bypassOldRedditLoginWall`, the locale keys and the prompt strings.

The two `re_v3=1` allow rules in `rv1_ruleset.json` and `rv1_www_ruleset.json` are kept in the normal build as a generic escape hatch, so they are not part of the stripped feature.

## Risks and behaviour

- **Account risk.** The ruleset is independent of any login state. The guard disables it once a logged-in page loads, but requests made before that happens still carry the crawler user-agent together with the session cookie. Log out before enabling it if that matters to you.
- **Rate limits.** Reddit rate-limits crawler user-agents. A page can return `HTTP 429`; the limit usually resets within a minute. Each prompt click adds a fresh `re_bypass` value, so the retry is not served the cached error.
- **Cached redirects.** The wall's `302` is cached (`private, max-age=3600`), so the original URL can keep redirecting to the wall for up to an hour. The `re_bypass` parameter is deliberately left in the URL because removing it makes a reload fall back to the cached redirect.
- **Breakage.** Reddit can change the wall, the user-agent allowlist or the old Reddit markup at any time. The build can stop working without any change on our side.

## How the flag works

`INCLUDE_WALL_BYPASS` is set by the `*-wall-bypass` npm scripts and injected by webpack's `DefinePlugin`. Every bypass entry point sits inside `if (INCLUDE_WALL_BYPASS) { … }`, and the feature's modules are pulled in with `require()` inside that block rather than a top-level `import`. Webpack removes the dead branch when the flag is false, so the default build's module graph does not contain the bypass modules at all.

Build-time helpers:

- `build/strip_wall_bypass_locales.js` removes the bypass keys from every `messages.json`, both in the copied `_locales/` folder and in the bundled popup/content locale resources.
- `build/add_wall_bypass_manifest.js` adds `rv1_ua_ruleset` to the copied manifest only in the bypass build.
- `build/verify_no_wall_bypass.js` checks a production `dist/` folder for leftover references.
