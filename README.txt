AVON COSBA SALES REPORT - GITHUB PAGES UPLOAD

1. On GitHub, click New repository. Name it (for example) Avon-COSBA-sales-report. Set it to Public.
2. Click "uploading an existing file" and upload ALL files in this folder (index.html, sw.js,
   manifest.webmanifest and the 4 icon .png files). index.html must be at the top level.
3. Settings > Pages > Source: Deploy from a branch > main > / (root) > Save.
4. After a minute your link appears: https://YOUR-ACCOUNT.github.io/REPOSITORY-NAME/
   Make a QR code from that link and send it to the BAs.

UPDATING LATER: upload the new files over the old ones and change the version in sw.js
(cosba-sales-v1.0 -> cosba-sales-v1.1). The link and QR code stay the same.

This app uses its own storage name (avon_cosba_sales_v1) and cache (cosba-sales), so it will not
mix data with the other BA Sales app, even on the same github.io address.

TO CHANGE LISTS: outlets = STORES list and products/shades/prices = PM list near the top of the
script in index.html (send me the new Excel and I will rebuild it).
