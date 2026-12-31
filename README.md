# SDIS app launcher

An installable app (PWA) for the Schools Division Information System. It is a small launcher that opens your Google Apps Script web app full screen, with its own icon. No data is stored here.

## Put it online with GitHub Pages
1. Create a GitHub repository (for example `sdis-app`) and upload every file in this folder (including the `icons` folder and `.nojekyll`).
2. Repository > Settings > Pages > Build and deployment > Source: **Deploy from a branch** > Branch: `main`, folder `/ (root)` > Save.
3. After a minute the app is at `https://<your-username>.github.io/<repo-name>/`.

## Link it to SDIS
Either edit `config.js` and put your web app URL (the one ending in `/exec`) between the quotes, or leave it empty: the app asks for the URL once on each device.

## Install on a device
- **Android / Chrome, Windows / Edge or Chrome:** open the GitHub Pages link, then press **Install app** (or the install icon in the address bar).
- **iPhone / iPad (Safari):** open the link, tap Share > **Add to Home Screen**.

## After you update SDIS code
Deploy a new version of the Apps Script web app (Manage deployments > Edit > New version). The URL stays the same, so the installed app shows the update the next time it opens.

## Notes
- The Apps Script deployment must be **Execute as: Me** and **Who has access: Anyone**, as in the setup guide.
- If sign-in does not stay on some phones (some browsers block storage inside embedded pages), use the same link directly in the browser instead.
