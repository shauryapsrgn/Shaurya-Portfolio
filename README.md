# shauryapratapsingh.info

Static site, no build step. Files:
- index.html (page, styles and page script)
- assets/common.css, assets/common.js (essay reader and image viewer)
- assets/data.js (roles, designs, honours: edit text here)
- assets/essays.js (the nine essays and Amicus Curiae links)
- assets/img (all images)
- CNAME (tells GitHub Pages which domain to answer to)

## Going live on shauryapratapsingh.info (GoDaddy domain + free GitHub Pages hosting)

1. If the old repository (shauryapsrgn.github.io) has shauryapratapsingh.info set as its custom domain,
   remove it there first: Settings > Pages > Custom domain > Remove.
2. Create a new public repository (for example "portfolio"). Do not add a README.
3. "uploading an existing file": drag in the CONTENTS of this folder (index.html, CNAME, README.md
   and the assets folder), not the folder itself. Commit to main.
4. Settings > Pages: Source "Deploy from a branch", branch main, folder / (root), Save.
   Custom domain: shauryapratapsingh.info, Save.
5. GoDaddy > My Products > shauryapratapsingh.info > DNS:
   - four A records named @: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME named www pointing to shauryapsrgn.github.io
   - Domain Forwarding off
6. Wait for the DNS check in Settings > Pages to pass, then tick "Enforce HTTPS".

## Updating later
Open the repository, "Add file > Upload files", drag in only the changed files (keep the same folder
path, for example assets/data.js goes into the assets folder) and commit. GitHub replaces them.
