# Calculator Pro PWA (Chrome)

This folder is the installable web/PWA version for Chrome. Publish the contents of this folder to an HTTPS static host (GitHub Pages works), then open its URL in Chrome and choose **Install app** / **Add to Home screen**.

PWA installation requires HTTPS (or localhost). It cannot be installed as a PWA by opening the HTML directly with `file://`. After the first successful load, the service worker caches the app for offline use.

The Android APK is a separate offline WebView app and does not require hosting.
