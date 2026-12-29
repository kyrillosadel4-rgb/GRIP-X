GRIP X — PWA package

Contents:
- index.html: complete Arabic RTL app
- manifest.webmanifest: install metadata and Android icon definitions
- sw.js: offline cache for the app shell
- icons/: app icons

Run locally:
Open index.html in a modern browser. Local file mode supports the app UI and localStorage; service-worker offline caching and browser installation require HTTPS hosting or localhost.

Install on Android:
1. Publish this folder as a static website over HTTPS.
2. Open the HTTPS URL in Chrome on Android.
3. Use the browser menu > Install app / Add to Home screen.
4. Chrome may create a WebAPK on supported Android devices.

For a distributable standalone APK:
The PWA must first be hosted at a public HTTPS URL. Then package it as an Android Trusted Web Activity using PWABuilder/Bubblewrap, configure the package ID and signing key, and test the generated APK on-device. The APK itself is not included because this build environment has no Android SDK and the app has not yet been published to an HTTPS origin.

Privacy:
Training data is stored locally in this browser's localStorage. Export a JSON backup before clearing browser data or changing devices.

Training note:
This is a conservative general tracking tool, not medical advice. Stop if pain, numbness, swelling, or joint discomfort occurs. Seek qualified guidance for injuries or medical concerns.
