# Live Smart Dokandary — GitHub setup

## Repository upload
1. Extract this ZIP on your device or computer.
2. Upload the CONTENTS of the extracted folder to the ROOT of your GitHub repository (not the ZIP itself).
3. Keep the `.github` folder, including `.github/workflows`, at the repository root.
4. Commit the uploaded files to the `main` branch.

## Web app (PWA)
- The website files are in `www/`.
- The `Deploy installable web app to GitHub Pages` workflow publishes `www/` to GitHub Pages.
- In repository Settings → Pages, set Build and deployment Source to **GitHub Actions**.
- After a successful workflow, the site URL is `https://USERNAME.github.io/REPOSITORY/`.
- Android Chrome: open the HTTPS link and choose Install app / Add to Home screen.
- Desktop Chrome or Edge: open the link and choose Install.
- Sharing a link on Facebook shares the website link; recipients open it and install from their browser.

## Android APK and Windows installer
- Run `Build Android APK` in the Actions tab. The workflow creates a debug APK artifact.
- Run `Build Windows installer` in the Actions tab. The workflow creates a Windows installer artifact.
- These workflows have not been verified by a remote GitHub build in this package; check the Actions logs and test generated installers before distribution.

## Important notes
- A ZIP uploaded to GitHub is only a downloadable file. GitHub Actions workflows and Pages require the extracted repository files at the paths shown above.
- The Android workflow currently produces a debug APK, not a Play Store-signed release APK.
- Review Supabase project settings, database policies, and authentication before public production use. Never put a Supabase service-role key in browser code.
