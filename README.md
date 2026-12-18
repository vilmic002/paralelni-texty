# Parallels

Song lyrics next to their English translation, side by side or interlinear. Connects to Spotify, so the lyrics follow whatever is playing.

Not an official Spotify app.

https://vilmic002.github.io/paralelni-texty/

The whole tool is in `index.html`. No lyrics are stored in this repository; the page loads them on demand from LRCLIB and lyrics.ovh. Translation is by Google Translate, with MyMemory as a fallback.

## Connecting Spotify

1. Create an app at https://developer.spotify.com/dashboard and tick Web API.
2. Add `https://vilmic002.github.io/paralelni-texty/` to Redirect URIs.
3. Paste the Client ID into the library panel on the page. The Client Secret is not needed.

Spotify Premium is required. The login is stored only in your browser.

## Versions

| Version | Date | Change |
|---|---|---|
| 4.6 | 18 December 2026 | Adjustable lyrics timing per song, toolbar folds into one button |
| 4.5 | 18 December 2026 | Lyrics follow Spotify playback; click a line to play the song from there |
| 4.4 | 18 December 2026 | Timed lyrics running on their own clock, click a line to align |
| 4.3 | 18 December 2026 | English interface |
| 4.2 | 18 December 2026 | Black and green palette |
| 4.1 | 18 December 2026 | Renamed to Parallels, fixed the lyrics button in the player |
| 4.0 | 18 December 2026 | New layout and look, animations, home page, song lists |
| 3.0 | 18 December 2026 | Library and playlists, player, devices, saving songs, queue |
| 2.4 | 18 December 2026 | Spotify connection, first version on the web |
