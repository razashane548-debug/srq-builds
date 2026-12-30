# Release rules for this repository

Standing rules, agreed 23 December 2026 after the public-surface audit. They apply to every release of every
SR Studio app that lives here.

1. **One version number everywhere.** The release tag, the release title, the release body, the README, the
   download page, version.json and the APK's own versionName must agree. If they disagree, the release is not done.
2. **One maturity label per build.** Pick one of test build, pre-release or public release and use that same
   label in the release, the README, the site and the in-app text. Never two labels for one build.
3. **Test builds are never public.** A build that has not passed the owner's phone test stays a draft. Drafts are
   invisible to the public; a pre-release is not. Publishing a test build as a pre-release still publishes it.
4. **One privacy notice.** The canonical policy is https://sr-studio.pages.dev/privacy/. Mirror pages link to it;
   they do not restate it, because a restatement drifts and then contradicts the app.
5. **The stated download source must match the href.** If a page says the APK comes from this site, the button
   must point at this site. If it points at GitHub Releases, the page says GitHub Releases.
6. **Nothing in this public repository that is not the app.** No reels, no music masters, no photos, no other
   app's builds. Personal media goes to Drive, not to the app's public release list.
7. **A token is for a batch of work, not for a task, and it is revoked the same day.** No 30-day classic tokens
   left behind on the owner's account.
8. **Check the published file, not the build log.** After uploading, download the file back from the public URL,
   hash it, and compare it with what CI produced.
9. **Say the limits in the release body.** A release that cannot state its own test status is not ready.
10. **The mirror is not a second site.** This repository's GitHub Pages copy exists only because the in-app
    updater reads `reshu/version.json`. Every other page redirects to the canonical site.

## Tokens that exist on the account and were not created here

Two classic personal access tokens predate this cleanup and are still live on razashane548-debug's account. They
are recorded so the next audit does not rediscover them as a surprise. Neither was created by the automation that
maintains this repository, and neither value is known to it.

| Token name | Created | Scope, as far as it is known |
| --- | --- | --- |
| CI security replacement 2026-10-28 | 28 October 2026 | repository access for the CI replacement work |
| reshhub-bridge Worker dispatch+read 2026-10-17 | 17 October 2026 | dispatch and read access for the Reshhub bridge Worker |

Removing them is the owner's decision, not the automation's. Rule 7 above still holds for everything created
from now on: a token is for a batch of work, revoked the same day.
