# AZHAR MED 2008
Independent student resource portal for human medicine, Al-Azhar University – Gaza.

Cloudflare Pages: use the repository root as the output directory, no build command. Advanced mode `_worker.js` serves the API. Bind a private R2 bucket as `LIBRARY`. Configure Cloudflare Access for `/admin*` and `/api/admin/*` and set `ACCESS_TEAM_DOMAIN` (https://your-team.cloudflareaccess.com) and `ACCESS_AUD`. Use the same Access application audience for both paths. Restrict Access policy to authorized administrators. Public library downloads are intended only for materials permitted for sharing. No university endorsement is implied.

GitHub Pages can serve the static UI but cannot execute the Worker or store uploads.
