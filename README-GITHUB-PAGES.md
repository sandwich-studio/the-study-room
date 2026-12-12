# THE STUDY ROOM - GitHub Pages migration

This branch prepares the existing THE STUDY ROOM app to run as a first-party GitHub Pages site.

## Safety
- The existing Apps Script deployment and the `apps-script-primary-integration` branch are not changed.
- Personal records remain in this browser's IndexedDB.
- Keep using Export Backup regularly. Browser storage can still be cleared or evicted by the device/browser.
- Google Drive backup/sync remains optional and user-authorized.

## GitHub Pages setup
1. Open the repository Settings.
2. Open Pages.
3. Under Build and deployment, choose Deploy from a branch.
4. Select branch `migration/github-pages-storage` and folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Expected address: `https://sandwich-studio.github.io/the-study-room/`.

## Google OAuth setup
The Google Drive connection uses a browser OAuth client ID in the front-end. In the Google Cloud Console, open the OAuth 2.0 Web application client used by this app and add this Authorized JavaScript origin:
`https://sandwich-studio.github.io`

Do not add a client secret to this repository. A browser OAuth client ID is public; a client secret must never be placed in front-end code.

## Daily Text service
The Pages version requests Daily Text through the existing Apps Script JSONP endpoint. The Apps Script project remains the source of the Daily Text data and should remain deployed. The Pages app does not use `google.script.run`.

## Before using it as the main app
- Open the Pages URL in Safari (not the Apps Script /exec URL).
- Test creating a note, refreshing, closing Safari, and reopening the Pages URL.
- Test Export Backup and verify the exported JSON contains the note.
- Test Daily Text in Tagalog, Iloko, and English.
- Test Google Drive connection only after the OAuth origin has been authorized.
- Import the latest backup only if local records are missing. Do not clear Safari website data during testing.

The service worker caches the app shell for offline opening. Daily Text refresh and Google Drive sync require internet access.
