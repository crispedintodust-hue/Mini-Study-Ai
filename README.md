# Mini Study

A study assistant for school students. Math, science, English help and study tools, running a small AI model on your device.

## Files

- `index.html`: the app.
- `manifest.webmanifest`, `sw.js`, `icons/`: make it installable and usable offline.
- `.nojekyll`: lets GitHub Pages serve the files as they are.

## Put it on GitHub Pages

1. Create a public repository named `mini-study`.
2. Upload all the files, keeping the `icons` folder.
3. In **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Open `https://<your-username>.github.io/mini-study/` in Safari or Chrome.

## Make an Android app (APK)

1. Go to https://www.pwabuilder.com and paste your GitHub Pages address.
2. Click **Package for stores → Android**, then **Generate**.
3. Download the zip. It contains an `.apk` you can install and an `.aab` for Google Play.
4. On your phone, allow installs from your browser, then open the `.apk` to install it.

Keep the signing file PWABuilder gives you somewhere safe. You need it for future updates.

## Notes

- The AI model needs WebGPU. Recent Android phones with Chrome 121 or later usually have it. Older phones show a message explaining why it can't load.
- The first **Download model** needs internet. After that, the model works offline.
- Math step-by-step works without the model.
