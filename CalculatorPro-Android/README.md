# Calculator Pro — Android + Chrome PWA

This repository contains two delivery options:

## 1. Android APK (offline, no hosting)
Open this project in Android Studio, or push it to GitHub and run the workflow under **Actions**. The workflow builds a debug APK; download the `Calculator-Pro-APK` artifact.

## 2. Chrome standalone / PWA
The `web-pwa/` folder contains `index.html`, `manifest.webmanifest`, `sw.js`, and app icons. Publish the **contents** of `web-pwa/` to an HTTPS static host (GitHub Pages is suitable). Open the HTTPS URL in Chrome and choose **Install app** or **Add to Home screen**. After the first successful load, it can work offline from its service-worker cache.

**Important:** Chrome PWA installation requires HTTPS (or localhost). Opening an HTML file directly with `file://` does not install it as a PWA. The Android APK works offline without hosting.
