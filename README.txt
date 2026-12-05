# Kettlebell A/B — Android-installable PWA

This is a static Progressive Web App. It does not require a Play Store listing, but Android installation through Chrome requires the files to be served from an HTTPS website.

## Included
- `index.html` — the workout app
- `manifest.webmanifest` — install metadata
- `sw.js` — offline app-shell caching
- `icon.svg`, `icon-192.png`, `icon-512.png` — app icons

## Easiest hosting route: GitHub Pages
1. On GitHub, create a new public repository, for example `kettlebell-ab`.
2. Upload the contents of this folder (not the enclosing ZIP) to the repository's root.
3. Open the repository's **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. It will provide an HTTPS address.
6. Open that address in Chrome on your Android phone.
7. Use Chrome's menu (⋮) → **Install app** or **Add to Home screen**.

The first visit needs internet access. After the service worker has cached the app shell, the main app interface can load offline.

## Important notes
- This is a PWA, not an APK. It installs from Chrome and appears like an app on your home screen.
- Android may suspend timers/audio when the app is backgrounded or the screen is locked. For reliable workout cues, keep the app open and the screen awake.
- Workout B's single-kettlebell complex is explicitly marked provisional in the interface. Confirm the exact sequence before treating it as a finalized prescription.
- The checklist is currently session-local; it does not yet save training history across app restarts.
