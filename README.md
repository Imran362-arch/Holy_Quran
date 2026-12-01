# Qur’an Tajweed Offline Player — PWA deployment

## Important: why the downloaded HTML failed
Android opened it as `content://downloads/...`. This file origin can deny network API requests and IndexedDB. The app needs to run from HTTPS (or localhost) for predictable browser storage and service-worker installation.

## Deploy free using GitHub Pages
1. Create a new GitHub repository (for example `quran-tajweed-pwa`).
2. Upload the **contents** of this folder to the repository root: `index.html`, `manifest.json`, `sw.js`, and `assets/`.
3. In repository **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the HTTPS address.
5. Open that HTTPS address in Chrome on Android. Use Chrome menu → **Install app** or **Add to Home screen**.
6. First use requires internet. Choose Surah + reciter, then download. The downloaded text/audio is stored by the browser on that device; keep sufficient free storage.

## Playback modes
- Ayah-by-ayah download: downloads each ayah audio file (may take longer and use more storage).
- Full Surah download: saves one continuous audio track. The player plays the complete track.

## Notes
- This is a PWA web project, not an APK file.
- App shell is cached by the service worker. Qur’an text and recitation are stored through the app's IndexedDB downloads.
- Clear site data or browser storage can remove offline downloads. Use the same installed app/browser profile to access them.
- Text/audio provider: Quran.com / Quran Foundation API and recitation audio endpoints; reciter attribution is displayed in the player.
