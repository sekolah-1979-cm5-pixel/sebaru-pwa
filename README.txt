SEBARU PWA - GITHUB PAGES PACKAGE
================================

WHAT THIS PACKAGE DOES
- Hosts an installable PWA shell on GitHub Pages.
- Uses the supplied SEBARU app icons.
- Opens the existing Google Apps Script web app inside the shell.
- Leaves the existing Apps Script Index.html and Code.gs backend unchanged.

IMPORTANT LIMITATION
The app shell can be installed, but the actual reporting interface still loads
from Google Apps Script and requires an internet connection. The service worker
caches only the public shell files; it does NOT cache reports, admin records,
submissions, PDFs or Google Drive content.

PUBLISH WITH GITHUB PAGES
1. Sign in at https://github.com
2. Create a new repository named: sebaru-pwa
3. Choose Public if using GitHub Free for a simple Pages setup.
4. Upload the CONTENTS of this folder (not the outer folder) to the repository root.
   The root must contain index.html, manifest.json, sw.js, README.txt and icons/.
5. Open repository Settings > Pages.
6. Under Build and deployment, choose "Deploy from a branch".
7. Choose branch "main" and folder "/ (root)", then Save.
8. Wait for GitHub Pages to finish publishing. The URL will look like:
   https://YOUR-GITHUB-USERNAME.github.io/sebaru-pwa/

INSTALL
Android Chrome:
- Open the published GitHub Pages URL in Chrome.
- Use the browser menu and choose Install app or Add to Home screen, if offered.

iPhone Safari:
- Open the published GitHub Pages URL in Safari.
- Tap Share > Add to Home Screen > Add.

TEST BEFORE SHARING
- Test report form display on iPhone and Android.
- Test report submission and PDF generation.
- Test admin dashboard while signed in with the authorised Google account.
- If the admin identity is not detected inside the embedded frame, use the
  "Buka penuh" link in the header to open the original Apps Script app directly.

SECURITY
GitHub Pages content is publicly accessible. Do not upload private teacher data,
spreadsheet exports, Drive PDFs, credentials, API keys or private source files.
Only the PWA shell and public icons belong in this repository.

EXISTING BACKEND
The Apps Script project remains the source of truth for all reports and storage.
Do not replace its Index.html or Code.gs with files from this package.
