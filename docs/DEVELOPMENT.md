# BEAT development and release guide

## Prerequisites
- Node.js 22 (the CI workflow uses Node 22).
- npm.
- macOS with Xcode for local iOS builds.
- An Apple signing certificate and provisioning profile for signed installation.

## Repository layout
| Path | Responsibility |
| --- | --- |
| www/index.html | Current app UI, styles and client-side behavior |
| package.json | Capacitor dependencies and npm scripts |
| capacitor.config.ts | Capacitor app ID, app name and web directory |
| .github/workflows/build-ios.yml | CI workflow for unsigned iOS IPA |

## Install and run
Run: npm install
Serve the static web source using a local HTTP server rather than a file URL. IndexedDB and media APIs should be tested on a supported local/secure origin.

The current npm run build command only prints a message. It is not a production build and does not minify or bundle www/index.html.

## iOS platform
On macOS, run:
    npx cap add ios
    npx cap sync ios
    npx cap open ios

The GitHub Actions workflow performs platform setup in a clean macOS runner, archives with code signing disabled and packages BEAT-unsigned.ipa.

## GitHub Actions release
Workflow: .github/workflows/build-ios.yml
Triggers: relevant pushes to main and manual workflow_dispatch.
Artifact name: BEAT-unsigned-IPA
File: BEAT-unsigned.ipa
Retention: 14 days
A successful workflow means the unsigned archive was packaged. It does not mean the IPA is signed or installable. Keep signing material outside the repository and use protected GitHub Actions secrets if signing is automated later.

## Recommended verification checklist
### Discovery
- [ ] Search for a known artist and track.
- [ ] Verify empty results and network/API failure messages.
- [ ] Confirm artwork and metadata render when available.
- [ ] Confirm results without preview URLs cannot be played as though a store webpage were an audio file.
- [ ] Confirm official-service links open the expected destination.

### Local files and persistence
- [ ] Import one audio file and one video file.
- [ ] Close and reopen the app; confirm imported files still appear.
- [ ] Play, pause and seek an imported audio file.
- [ ] Confirm unsupported or corrupt files fail gracefully.
- [ ] Import several large files and observe memory and storage behavior.

### Player and collections
- [ ] Test play/pause, previous/next, seek, shuffle and repeat.
- [ ] Test favorites, playlist creation, add/open/delete and recent history.
- [ ] Verify behavior when a playlist contains an unavailable item.
- [ ] Test backgrounding, screen lock, audio interruption and app resume on a physical iPhone.

### iOS release
- [ ] Confirm the Actions run completed successfully.
- [ ] Download and inspect the artifact.
- [ ] Sign the IPA with the intended certificate and provisioning profile.
- [ ] Install and launch the signed app on a test iPhone.

## Known follow-up engineering work
- Replace the placeholder npm build script with a reproducible production build or document the intentionally static build.
- Add automated tests for URL validation, catalog items, persistence and player queue behavior.
- Prevent catalog entries without preview URLs from being passed to the audio player with a store-page URL.
- Add robust parsing and recovery for malformed localStorage values.
- Revoke object URLs when no longer needed and avoid duplicate media elements.
- Split UI, catalog, persistence and playback code into maintainable modules.
- Evaluate native iOS audio-session/background-mode support before promising lock-screen/background playback.
- Add account authentication and cloud sync only after an explicit backend and security design.