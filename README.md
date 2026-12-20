# Martha

A kitchen manager that runs in Safari and can be added to the iPhone Home Screen. It tracks what's in the fridge, freezer and pantry, keeps a recipe binder, plans meals for the week, and keeps a grocery list that fills itself.

- **No account or sign-in.** Everything is saved on the phone, in the browser. Use **Settings → Save backup file** now and then.
- **Optional Claude features** (receipt scanning, recipe import, Ask Martha) need a Claude API key from console.anthropic.com, entered once in Settings. The key stays on the phone and is sent only to Anthropic.
- **Works offline** after the first visit, except for the Claude features.

## Install on iPhone
Open the site in Safari, tap **Share → Add to Home Screen**, and open Martha from its icon from then on.

## Files
- `index.html`: the whole app
- `vendor/anthropic.mjs`: Anthropic TypeScript SDK 1.17.0, bundled for the browser with esbuild
- `sw.js`, `manifest.webmanifest`, `icon-*.png`: offline support and Home Screen icon
