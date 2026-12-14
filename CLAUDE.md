# Tabata Core privacy and terms

The public privacy policy and terms of use for the Tabata Core Android app, on GitHub Pages:

- Privacy: https://tasosstyl1984.github.io/tabata-core-privacy/ (`index.html`)
- Terms: https://tasosstyl1984.github.io/tabata-core-privacy/terms.html (`terms.html`)

Both URLs are registered in Google Play Console. Do not rename or move these files.
Static HTML only: no build, no scripts, no tracking. Keep it that way.

## Readers

These pages are for app users and for Google Play review, not for developers. Write plain, accurate sentences about what the app does today. No marketing words and no promises the app does not keep.

## Keep in sync

- `../TabataCore/tabata-core-privacy/` holds a copy of `index.html` and `terms.html`. The two copies must stay identical: change both in the same task.
- When the text changes, update the **Last updated** date at the top of the page that changed. Leave the **Effective date** alone unless asked.
- If what the app collects or shares changes, the Google Play **Data safety** form may need the same change. Tell the user; it is edited in Play Console, not here.
- The contact email is in `index.html` and `terms.html`. Change it in both pages, in both repos, only when asked.

## Checking a claim against the app

Before you write or confirm that the app does or does not do something, check TabataCore:

- Permissions: `android/app/src/main/AndroidManifest.xml`.
- Dependencies (analytics, crash reporting, ads, pickers, sharing): `pubspec.yaml` and `android/app/build.gradle.kts`.
- Feature code in `lib/`. For example, Garmin appears only for heart-rate strap pairing, so the pages correctly say nothing about a Garmin file export.
- Plans and catalog downloads come from `raw.githubusercontent.com` (the tabataCoreDrills repo), which is why GitHub's privacy statement is linked.

## Git

- `main` is the live site: GitHub Pages deploys from `main`, root folder. **Never delete `main`.**
- Without an explicit request: no push to `main`, no force-push, no history rewrite.
- Flow: branch (`docs/...`) → push → `gh pr create` into `main`. Commit only when asked.

## Working rules

- Change text only when the user asks for that change. Report findings otherwise.
- `README.md` still shows the old OneDrive path in its first-push steps. The repo now lives at `C:\github\tabata-core-privacy`.
