# SH Avatar Studio
Private, standalone photo-to-portrait PWA and Capacitor Android project. No Scoring Heroes code or live feed dependencies. The production integration is opt-in: the only writable external path is a reviewed PNG in `ashscoreline-alt/sh-scoreline:/public/avatars/players/<shPlayerId>.png` on `main`.

## Run the Studio server
Requires Node.js 22 or later. The site and API can run on the same host.

```sh
npm ci
npm test
npm run build
cp .env.example .env
npm start
```

Set these values in `.env` or your hosting provider's secret settings before starting:
- `STUDIO_ACCESS_CODE`: a randomly generated private password, at least 24 characters. Enter this access code in the app, **never** your provider keys.
- `GEMINI_API_KEY`: key for your authorized Google Gemini project. Live generation may use paid quota; a single click submits one request. `GEMINI_IMAGE_MODEL` defaults to the Gemini 2.5 Flash Image REST model and can be set to another supported Gemini image model.
- `GITHUB_TOKEN`: optional fine-grained token restricted to **only** `ashscoreline-alt/sh-scoreline`, with **Contents: Read and write**. Do not grant access to Scoring Heroes. Leave this unset to disable GitHub export.
- For hosting, set `BIND_HOST=0.0.0.0` and use an HTTPS hostname. By default the server listens only on `127.0.0.1:8787`. Only add separate hosted PWA origins to `STUDIO_ORIGINS` when necessary.

Never commit `.env`, include these provider keys in a web build or APK, or paste them into the app UI or chat. The client holds the Studio access code only in memory for the current page. Photos are sent to Gemini on Generate; only the approved PNG is sent to GitHub on Commit. The server and the service worker do not archive photos. Use only photos and kit references you have permission to process and publish; keep any required attribution and license terms with the published artwork.

## Capture, generate, review
1. Open the Studio URL and connect. For a phone, open the deployed HTTPS address and install the web app using your browser’s install menu.
2. Pick a single photo or take a photo. For a 4×4 contact sheet, choose **Input is a 4×4 sheet** and then a cell. The bottom-right cell is excluded unless enabled. Input cells are cut directly, not inferred by face matching.
3. Search the supplied roster by name, team, country or exact ID. Select the correct player again for each sheet cell; the app never guesses an identity from grid order. Select a country palette or enter a state/team and colors. Kit names are style guides, not claims of exact official graphics.
4. Generate and compare before/after. The model is instructed to preserve facial details, but likeness and kit fidelity are not guaranteed. Only approve a result you visually recognize and have permission to publish. Download creates a `<shPlayerId>.png`; Android opens the share sheet. Commit requires a separate confirmation. Replacement is opt-in and uses the existing GitHub file SHA. The APK never holds the GitHub token.

The included roster snapshot contains 2,441 senior **IDs**, not necessarily 2,441 unique people, from previously sourced public squads and the Scoreline registry. No reference photographs, generated player portraits, or credentials are bundled. See [roster credits](data/ROSTER-SOURCES.md). Use `STUDIO_ROSTER` for the current authoritative Scoreline JSON array, preserving the exact `id`, `name`, `country`, and optional `team` fields; do not rename IDs to match display names.

## Compile the Android APK
Install [Android Studio and the SDK](https://capacitorjs.com/docs/v8/getting-started/environment-setup); this project uses compile SDK **36** and the included Gradle Wrapper. Use Android Studio’s compatible JDK (JDK 21). The Android application ID is `com.shscoreline.avatarstudio`, separate from any other SH app.

```sh
npm ci
npm run android:sync
cd android
./gradlew assembleDebug
```

On Windows the last line is `gradlew.bat assembleDebug`. Android Studio can alternatively build the APK via **Build → Generate App Bundles or APKs → Generate APKs**. The resulting file is `android/app/build/outputs/apk/debug/app-debug.apk`. Install on a trusted Android device from Android Studio or `adb install -r <apk path>`. Enter your Studio server’s HTTPS URL when connecting. Optionally set `VITE_STUDIO_API_URL` at build time to prefill that public URL; nothing private belongs in a `VITE_` value. The Studio access code, internet, and configured server are required for Gemini generation and GitHub export in both the PWA and APK.

## What the tests cover
Exact square grid coordinates and blank cell, roster ID/path validation, authorization, explicit image rights, Gemini request/provider response processing and canonical PNG output, reviewed GitHub commit/replacement, and rejection of invalid asset data. Tests stub provider responses; they do not access or charge Google or write to GitHub.

References: [Gemini image API](https://ai.google.dev/gemini-api/docs/image-generation), [GitHub Contents API](https://docs.github.com/en/rest/repos/contents#create-or-update-file-contents), [Capacitor Android](https://capacitorjs.com/docs/v8/android).
