# BEAT

BEAT is an iPhone-first music companion with a clean, minimal white interface, built with Capacitor.

## Current features
- Home, Search, Downloads and Library screens.
- In-app music discovery using the public iTunes Search API, with track, artist, album artwork and official store links.
- Short catalog previews when a preview URL is provided by the catalog; these are previews, not full-track streaming.
- Search handoff to Spotify, SoundCloud and YouTube official services.
- Spotify URL recognition through Spotify oEmbed metadata and official link opening.
- Import audio and video files from the iPhone Files picker.
- Imported files are stored locally in IndexedDB so they remain available after the app is closed and reopened.
- Audio player with play/pause, seek, next/previous, shuffle, repeat and an expanded now-playing view.
- Favorites, user-created playlists and recent listening history stored locally on the device.
- Media Session controls where supported by iOS/WebKit.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Development and release guide](docs/DEVELOPMENT.md)
- [User guide](docs/USER_GUIDE.md)

## Important limitations
- BEAT does not bypass DRM, paywalls, access controls, or platform restrictions.
- Spotify links are identified and opened in Spotify; protected Spotify tracks are not extracted or downloaded.
- YouTube and other services must be used through their official permitted playback/download options.
- Catalog previews are short previews supplied by the public catalog API. Full songs require the appropriate official service or licensed catalog integration.
- Favorites, playlists, history and imported files are currently local to one device. Account sign-in and cloud sync are not implemented yet.

## Build iOS IPA
Open GitHub Actions and run **Build BEAT iOS IPA**. Relevant pushes to `main` also trigger the workflow. It creates an unsigned IPA artifact named `BEAT-unsigned-IPA` for signing with ESign and a compatible certificate/profile.

An unsigned IPA is not installable until it is signed. Never upload private signing keys or passwords to this repository.
