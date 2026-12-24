# BEAT user guide

## Find music
1. Open Search.
2. Enter a song, artist or album.
3. Browse catalog results supplied by the public iTunes Search API.
4. Use Preview when a short preview is available, or open the official store page.
5. Use the Spotify, SoundCloud or YouTube search links to continue in those services.
Catalog previews are samples and may not be available for every result.

## Import your own media
1. Open Downloads.
2. Choose audio or video from the iPhone Files picker.
3. BEAT stores imported files in local IndexedDB storage on that device.
4. Open an item from Downloads or Library to play it.
Only import media that you own or are authorized to use.

## Play music
Use the compact player dock to pause or resume. Open the expanded player to seek, skip tracks, toggle shuffle and repeat, or mark the current track as liked. Media Session controls are available only where supported by the iOS WebView.

## Favorites and playlists
Use the heart control to add or remove a track from favorites. Create playlists from Library and add available library items to them. Favorites, playlists and recent history are stored locally on the current device.

## Spotify and other streaming services
BEAT can recognize a valid Spotify link and open the official Spotify page. It does not download or extract protected Spotify audio. YouTube and SoundCloud are opened through their official services; follow each service's terms and permitted download/playback options.

## Privacy and availability
BEAT currently has no user account or cloud synchronization. Imported files and collections remain on the device and may be lost if local app data is removed or the app is reinstalled. Back up original media files separately.

The iOS workflow produces an unsigned IPA. It must be signed with a compatible Apple certificate and provisioning profile before installation.