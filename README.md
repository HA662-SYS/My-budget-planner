# My Budget — GitHub Pages package

This folder is ready to upload to a GitHub repository and publish with GitHub Pages.

## Publish using your Android phone

1. Download and extract `My_Budget_GitHub_Ready.zip` on your phone.
2. Open GitHub in Chrome and sign in.
3. Create a **new repository** named `my-budget`. Set it to **Public**.
4. Open the repository → **Add file** → **Upload files**.
5. Upload the CONTENTS of this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, and `README.md`. Do not upload the ZIP itself.
6. Scroll down and tap **Commit changes**.
7. Open repository **Settings** → **Pages**.
8. Under **Build and deployment**, choose **Deploy from a branch**.
9. Select branch **main** and folder **/(root)**, then tap **Save**.
10. Wait a minute or two. In Settings → Pages, open the published URL. It will look like `https://YOUR-USERNAME.github.io/my-budget/`.
11. Open that URL in Chrome. Use the browser menu → **Add to Home screen** or **Install app**.

## Included

- Income and expense records with categories and dates
- Total balance, income and expense totals
- Monthly spending limit and progress bar
- Editable 50/30/20 budget split
- Savings goals with progress
- Loan balance tracker
- Monthly category report and chart
- CSV export and JSON backup/restore
- Light/dark theme
- Basic optional local PIN lock
- PWA manifest and offline service-worker cache

## Important limitations

- Full Sinhala and Tamil translations are not implemented yet; the language selector currently displays a notice.
- PIN is a simple local convenience lock, not strong encryption or bank-grade security.
- Data is saved in this browser on this device. Clearing browser data can erase it. Keep backups.
- This is a personal budgeting prototype, not audited financial software.
- The service worker/offline install works after the site is opened successfully over HTTPS at least once.
