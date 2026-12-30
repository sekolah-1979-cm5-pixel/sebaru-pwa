SEBARU PWA – ICON PATH FIX

This version matches the current GitHub repository layout where all seven
files are uploaded directly to the repository root (not inside an icons folder).

Upload/replace these files at the repository root:
- index.html
- manifest.json
- sw.js
- apple-touch-icon.png
- icon-192.png
- icon-512.png

README.txt is optional.

After committing:
1. Wait for GitHub Pages to deploy.
2. Reload the PWA with a hard refresh (Cmd+Shift+R on Mac).
3. If the installed app still shows the old broken icon, close it completely
   and reopen it. The service-worker cache has been versioned to v2.
4. Verify the small logo in the navy header and the browser/app icon.

The Google Apps Script backend and reporting interface are unchanged.
