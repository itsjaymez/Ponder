# Ponder: installable web app

This folder is the complete Ponder app. It works offline once it has loaded, and your data stays on the device. Use **Toolbox → Back up my data** now and then.

## Put it online (free, about 5 minutes)
1. Go to https://app.netlify.com/drop and sign in.
2. Drag this whole `ponder-app` folder onto the page.
3. Netlify gives you a link like `https://something.netlify.app`. Rename it in Site settings if you like.

(GitHub Pages or Cloudflare Pages work too.)

## Install it on your Android phone
1. Open your link in Chrome on the phone.
2. Tap ⋮ → **Install app** (or **Add to Home screen**).
3. Ponder now opens full-screen from its own icon, even offline.

## Turn it into a Play Store app (optional)
1. Go to https://www.pwabuilder.com and paste your link.
2. Choose **Package for stores → Android**. You'll get a signed `.aab` and `.apk`, plus an `assetlinks.json` file.
3. Put `assetlinks.json` in a folder called `.well-known` inside this folder and upload again. This removes the browser bar.
4. Upload the `.aab` in the Google Play Console.

## Updating
After changing any file, bump `VERSION` in `sw.js` (for example to `ponder-v2`) so phones pick up the new build.

## Copyright
© 2026 Jaymez. All rights reserved. See `LICENSE`. The code, design, logo and prompts may not be copied, republished or reused without permission.
