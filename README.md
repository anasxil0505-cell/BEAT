# BEAT

BEAT is an iPhone-first music companion with a clean, minimal white interface.

## Current MVP
- Mobile-first Home, Search, Downloads and Library screens.
- Import and play audio/video files selected from iPhone.
- Search Spotify, SoundCloud and YouTube through their official catalogs.
- Paste a Spotify URL to identify the linked item through Spotify oEmbed when available and open it in Spotify.
- Hand off direct media file URLs only when the source permits downloading.

## Source and copyright limits
BEAT does not bypass DRM, paywalls, access controls, or platform restrictions. Spotify links are identified and opened in Spotify; protected tracks are not extracted into downloadable files. YouTube and other services must be used through their official permitted playback/download options. Direct downloads are intended only for files the user owns or is authorized to download.

## Build iOS IPA
Open GitHub Actions and run **Build BEAT iOS IPA**. The workflow also starts on relevant pushes to `main`. It creates an unsigned IPA artifact named `BEAT-unsigned-IPA` for signing with ESign and a compatible certificate/profile.

Never upload private signing keys or passwords to this repository.