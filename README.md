# Offline Music Player

A phone-friendly music player that runs as an installable web app (PWA).

- Import audio files from your device (mp3, m4a, wav, flac, ogg, aac)
- Optional conversion to MP3 (192 kbps) on import, done in the browser
- Add from a direct audio link (.mp3, .m4a…) when the site allows downloads
- Songs are stored on the device (IndexedDB) and play with no connection
- Playlists, artists, albums, search, shuffle, repeat
- Lock-screen and Control Center controls through the Media Session API
- No server, no tracking, no build step

## Not included

- **YouTube links.** YouTube's terms forbid downloading, and a browser can't fetch or convert YouTube audio without a server. Use audio you own or have the right to use.
- **M4A conversion.** Browsers have no built-in AAC/M4A encoder that works everywhere. MP3 is supported.

## Deploy with GitHub Pages

1. Create a new GitHub repository and push these files to the `main` branch.
2. In the repo go to **Settings > Pages** and set **Source** to **GitHub Actions**.
3. Push again (or run the workflow from the Actions tab). Your app appears at `https://<user>.github.io/<repo>/`.

Service workers need HTTPS, which GitHub Pages provides.

## Install on your phone

- **iPhone:** open the Pages URL in Safari, tap Share, then **Add to Home Screen**.
- **Android:** open it in Chrome, then menu > **Install app**.

Open the installed app once while online so it caches itself. After that it opens offline.

## Optional: bundle the MP3 encoder

The app loads the MP3 encoder from `vendor/lame.min.js`, and falls back to a CDN. To make it fully self-contained, download
`https://cdnjs.cloudflare.com/ajax/libs/lamejs/1.2.1/lame.min.js` into the `vendor/` folder and commit it.

## Run locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Notes and limits

- Songs live in the browser's storage for that site. Clearing site data deletes them, and iOS may clear storage for sites you don't use for a long time. Keep your originals.
- Background playback depends on the OS. It works best when the app is installed to the home screen.
- Converting long files uses a lot of memory, so convert a few at a time.
