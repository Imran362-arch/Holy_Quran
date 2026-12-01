# Qur'an Tajweed & Offline PWA — repair build

This repair build addresses the observed startup/storage and data-loading failures:
- waits for IndexedDB initialization and gives a more specific storage error;
- raises the IndexedDB initialization timeout from 2.5 to 15 seconds;
- tries Quran.com Tajweed text first, then AlQuran.cloud Uthmani text if the first provider fails;
- adds Alafasy audio CDN fallback for ayah and complete-surah playback/download when Quran.com recitation requests fail;
- increments the service-worker cache version so clients receive the updated app.

## Deploy
Copy the contents of this ZIP (index.html, manifest.json, sw.js, assets/) to the repository root, commit and push to `main`. GitHub Pages is already configured for `main` / root.

Open the HTTPS Pages URL in Chrome, reload after deployment, and test Surah 1 text/audio and one download. This code has passed JavaScript syntax validation, but final playback/storage behavior must still be confirmed on the user's Android browser and network.

## Important limits
- First-time Qur'an data/audio download requires internet.
- Offline downloads are stored in that browser's IndexedDB. Clearing site data removes them.
- Alafasy is the fallback reciter when the Quran.com audio endpoint is unavailable; other reciters rely on Quran.com.
- The fallback Arabic text is standard Uthmani script. Quran.com is preferred for its Tajweed text.
