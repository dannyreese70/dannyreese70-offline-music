# DANNYREESE70 Offline Music

A free, installable music player for listening to 24 DANNYREESE70 outlaw country rock and truck driver songs with or without internet. by [DANNYREESE70](https://dannyreese70.com)

**Use the live app:** https://dannyreese70.com/offline-music/

## How to use it

### Search
1. Tap **Find Songs**.
2. Search by song name, artist, genre, or a few words of lyrics. Choose a genre to filter the results.
3. DANNYREESE70 songs appear first, followed by free music from Internet Archive. If LRCLIB identifies another song that isn't free to download, the app shows links to search for it on YouTube, Spotify, and Apple Music.

### Download songs
- Tap **Download** on a search result, or **Save Offline** on a song in the Songs list.
- Tap **Download All** to save all DANNYREESE70 songs. If you've saved some already, the button changes to **Download the rest for offline**.
- Use **Remove** or **Remove all** to free up space. Removing all DANNYREESE70 downloads keeps songs you added yourself.
- Use **Add Songs** to import your own audio files. Imported files stay on your device. You can also create playlists.

### Listen offline
Open the app once while online and download the songs you want. After that, saved songs play without internet, and the app itself will reopen offline. Each phone or computer keeps its own saved songs and playlists.

### Install on Android
1. Open the live app in **Google Chrome**.
2. Tap **Install app on Android**.
3. If the button doesn't open the installer, tap Chrome's **⋮** menu, then **Install app** or **Add to Home screen**.

### Install on iPhone
1. Open the live app in **Safari**.
2. Tap **Share**.
3. Tap **Add to Home Screen**, then tap **Add**.
4. Open the new DANNYREESE70 icon and download your songs.

## Self-hosting

No build step or paid service is needed. The app uses relative paths, so it works at the root of a static host or in a subfolder.

### GitHub Pages
1. Click **Fork** at the top of this repository to create your own copy on GitHub.
2. In your fork, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the **main** branch and the **/(root)** folder, then click **Save**.
5. Wait for GitHub Pages to publish, then open https://YOUR-USERNAME.github.io/REPOSITORY-NAME/.

### Any static host
1. Download the [ZIP file](https://github.com/dannyreese70/dannyreese70-offline-music/archive/refs/heads/main.zip) and unzip it.
2. Upload **all** the files, keeping index.html, sw.js, songs/, and img/ together in the same folders, to any HTTPS static web host.
3. Open that host's URL. The app also works if you upload everything into a subfolder, such as https://example.com/music/.
4. When you change files, update VERSION in sw.js so returning visitors receive the new version.

Offline mode and installation require HTTPS.

### Run on your computer
Open a terminal in the unzipped folder and run:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000/. Don't open index.html directly as a file, because the browser won't allow all of the app's features that way.

## Optional Jamendo integration

Jamendo is disabled by default. To enable it in your own copy, open app.js, find jamendoAdapter, set clientId to your own Jamendo API client ID, and set enabled to true. Anything placed in a browser app is visible to its visitors, so leave clientId empty when sharing your copy.

## Licenses

- Code: [MIT License](LICENSE)
- DANNYREESE70 music, lyrics, and artwork: [Music and Cover Art License](MUSIC-LICENSE.md)

---
by [DANNYREESE70](https://dannyreese70.com)
