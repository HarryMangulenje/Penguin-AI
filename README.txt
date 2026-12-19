PENGUIN AI  (version 2026.12.12)

UPLOAD: put every file in this folder together on your web host (Netlify Drop, GitHub Pages or similar).
Do not upload penguin-backup-setup.sql. It is only for the optional online backup.
Open the https link in Chrome on Android and tap the install icon in the app, or use pwabuilder.com for an APK.

FILES THAT WORK TOGETHER
  index.html           the app (its version number is APP_VERSION near the top of the script)
  sw.js                offline cache. Its cache name carries the same version number, so every release refreshes it
  manifest.json        app name, id, icons, screenshots and shortcuts
  icon-*.png, apple-touch-icon.png, favicon-32.png     icons (sizes match the manifest and the index)
  screenshot-*.png     store screenshots (sizes match the manifest)
  docx.js, pdf-lib.min.js, jszip.min.js, pdf.min.mjs, pdf.worker.min.mjs     libraries for Word, PDF, ZIP and PDF reading
  penguin-backup-setup.sql     run once in Supabase if you want online backup of accounts and projects

FIRST SET-UP (in the app, Settings)
  Gemini API keys (free keys work for Gemini 2.5 Flash), optional Groq keys, optional Gemini image keys for Nano Banana,
  optional Piston token, optional backup server URL and key. Then open Python > Check all connections.

WHEN YOU CHANGE ANY FILE: raise APP_VERSION in index.html and the version in the cache name in sw.js to the same number.
