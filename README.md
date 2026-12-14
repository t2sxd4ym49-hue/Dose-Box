# Dose Box

EMS medication dose calculator built on San Joaquin County EMS Policy 5700,
ALS Treatment Protocols v1.9.2.1 (effective May 1, 2026). Works offline once
it has been opened one time with signal.

> Doses and concentrations must be checked against current SJ County
> protocols, your agency's stock and medical direction before use.

## Put it online (GitHub Pages, free)

1. Sign in at github.com and click **New repository**. Name it `dosebox`,
   set it to **Public**, and click **Create repository**.
2. On the new repo page, click **uploading an existing file**. Drag in
   everything from this folder (index.html, sw.js, manifest.webmanifest,
   .nojekyll, README.md, and the `fonts` and `icons` folders). Click
   **Commit changes**.
3. Go to **Settings → Pages**. Under "Branch", pick `main` and `/ (root)`,
   then **Save**.
4. After about a minute the site is live at
   `https://YOUR-USERNAME.github.io/dosebox/`.

## Install on a phone

- **iPhone:** open the link in Safari → Share → **Add to Home Screen**.
- **Android:** open the link in Chrome → ⋮ menu → **Add to Home screen** /
  **Install app**.

Open it once with signal. After that it works with no connection.

## Releasing an update

1. Make your changes to `index.html`.
2. Bump the version in **two** places so phones pick it up:
   - `APP_VERSION` near the top of the script in `index.html`
   - `VERSION` at the top of `sw.js`
3. If you changed any built-in doses (the `DEFAULTS` list), also bump
   `DEFAULTS_VERSION` in `index.html` and update `PROTOCOL_NAME` if the
   protocol version changed.
4. Upload the changed files to the repo and commit.

Phones see a **"new version ready"** banner the next time they open the app
with signal. If `DEFAULTS_VERSION` changed, they also see **"Updated San
Joaquin County doses are available."** Updating keeps each user's own
concentrations, their custom meds, and anything they deleted.

## Feedback

"Send feedback" at the bottom of the app opens an email to the address in
`FEEDBACK_EMAIL` near the top of the script in `index.html`, with the app
version filled in.

## First visit

On a phone that hasn't installed the app yet, Dose Box shows a one-time
"Add to your home screen" guide with the steps for that phone (iPhone, Android,
or a note to open the link in Safari/Chrome when it was opened inside another
app). "Add to home screen" at the bottom of the app shows it again.

## Where data lives

Everything is stored on each phone (browser local storage). Nothing is sent
anywhere. Clearing the browser's site data resets the app to the SJ County
defaults.

## Credits

Fonts: Barlow and Barlow Condensed by Jeremy Tribby, SIL Open Font License
(see `fonts/OFL.txt`). Pediatric vital sign ranges: AHA PALS values via the
American Red Cross PALS guidelines.
