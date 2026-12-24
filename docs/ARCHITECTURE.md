# BEAT architecture

## Overview
BEAT is a single-page web application wrapped for iOS with Capacitor. The current UI and client logic live in www/index.html. There is no application backend or separate frontend build pipeline at present.

    iPhone / iOS
      └─ Capacitor WebView (com.beat.music)
           └─ www/index.html
                ├─ Home / Search / Downloads / Library panels
                ├─ iTunes Search API (catalog metadata and preview URLs)
                ├─ Official-service links (Spotify, SoundCloud, YouTube)
                ├─ HTMLAudioElement player + Media Session handlers
                ├─ IndexedDB: imported media blobs
                └─ localStorage: likes, playlists, recent history

## Main areas
### Navigation and discovery
- show(id) switches the visible Home, Search, Downloads or Library panel.
- searchMusic() queries the public iTunes Search API for songs, with a limit of 20 results.
- Catalog results show title, artist, collection and artwork.
- Preview playback uses previewUrl when the catalog provides one.
- Search handoff opens official Spotify, SoundCloud and YouTube search pages.
- Spotify link lookup validates HTTPS and the Spotify host before opening the official page and requesting oEmbed metadata.

### Playback
The player uses an HTML audio element and an in-memory JavaScript queue. The compact dock and expanded player expose play/pause, seeking, previous/next, shuffle and repeat. Media Session action handlers are registered when navigator.mediaSession is available.

The queue and playback position are not persisted across app restarts. Media Session support does not guarantee reliable background audio or lock-screen behavior on every iOS version.

### Imported media
Imported files are stored as Blob records in IndexedDB:
- Database: beat-local-library
- Object store: media
- Fields: generated id, name, MIME type, blob and addedAt timestamp
On startup, saved records are loaded and temporary object URLs are created for playback. The Blob in IndexedDB is the persistent copy; object URLs are runtime references.

### User collections
| localStorage key | Purpose |
| --- | --- |
| beat-liked | Array of stable track keys |
| beat-playlists | Playlist names and track keys |
| beat-recent | Recent track keys, capped at 20 |
These collections are local to the current app installation and are not synchronized across devices.

## External services and trust boundaries
- iTunes Search API supplies public catalog metadata and preview URLs; availability and rights are controlled by the service.
- Spotify oEmbed and official links provide metadata/navigation only; protected audio is not extracted.
- SoundCloud and YouTube are opened through official service search URLs.
- A direct media URL is opened in the browser. BEAT does not proxy it or guarantee a download.
Treat remote metadata and URLs as untrusted input. Validate URL schemes and hosts before opening or embedding. Prefer DOM APIs and textContent over injecting remote strings with innerHTML.

## Current architectural limitations
1. The application is a large HTML file with inline CSS and JavaScript; splitting it into modules would improve maintainability.
2. There is no backend, account system, cloud database or cross-device synchronization.
3. The npm build script is a placeholder; no bundler/minifier step is configured.
4. The iOS workflow creates an unsigned IPA only.
5. Runtime behavior, audio lifecycle, IndexedDB recovery and iOS background playback require physical-device testing.