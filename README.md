# AZHAR MED 2008
Independent student resource portal for human medicine, Al-Azhar University – Gaza.

Cloudflare Pages: use the repository root as the output directory, no build command. Advanced mode `_worker.js` serves the API. Bind a private R2 bucket as `LIBRARY`. Configure Cloudflare Access for `/admin*` and `/api/admin/*` and set `ACCESS_TEAM_DOMAIN` (https://your-team.cloudflareaccess.com) and `ACCESS_AUD`. Use the same Access application audience for both paths. Restrict Access policy to authorized administrators. Public library downloads are intended only for materials permitted for sharing. No university endorsement is implied.

GitHub Pages can serve the static UI but cannot execute the Worker or store uploads.

## GitHub Pages (standalone, no Cloudflare)
Use Settings > Pages > Deploy from a branch > main > /docs > Save. The docs directory contains only the public portal and a local JSON catalog; no admin or worker code is deployed. To publish authorized PDFs, add files under docs/resources with simple ASCII names, and append records to docs/library.json (id, title, course, type, url e.g. resources/lecture-01.pdf). Manage content through GitHub repository permissions. No server-side upload, private storage, or authentication is provided by GitHub Pages. Do not publish private student data or unauthorized material.

## Course resource sections
Every course has four deep-linkable sections. Add catalog entries to `docs/library.json` with `id`, `title`, `course`, `section`, `type`, and `url`. Section keys: `lectures`, `slides-books`, `exams`, `external`. URLs may be HTTPS links or local resources under docs/resources (PDF, PPTX, DOCX, MP4, MP3; ASCII filenames). Only share authorized material. Example: {"id":"physics-lecture-01","title":"Lecture 01","course":"physics","section":"lectures","type":"محاضرة","url":"resources/physics/lecture-01.pdf"}.

## V11 — accessibility, security and offline features
Native browser PDF iframe with open/download fallback; only catalog-listed relative PDFs. Optional Cache Storage copies: 20 MiB/file, five files, 60 MiB total per portal cache. PWA caches local pages/assets/catalog, not arbitrary third-party content. Meta CSP cannot enforce server-only security headers such as HSTS or frame-ancestors. No WCAG certification or independent penetration test is claimed. External HTTPS resources are not automatically vetted. All published materials are public.
