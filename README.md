# GenSan Projects setup
1. Supabase: create a project. In setup.sql change CHANGE-ME (in the insert line only) to your secret, then run it in SQL Editor.
2. Put your Project URL and publishable (anon) key in config.js and extension/config.js. Put the secret only in extension/config.js.
3. GitHub: create a repository and upload ONLY index.html, about.html, config.js and logo.png. Settings > Pages > Deploy from a branch > main.
4. Chrome: chrome://extensions > Developer mode > Load unpacked > choose the extension folder.
5. Open the portal's General Santos search (all result pages), then each project. A box at bottom left confirms each save.
6. PDFs: download from the portal, then Supabase > Storage > docs > Upload. Keep the original names.
7. Map pins: Supabase > Table Editor > projects > fill lat and lng (from the Geotagged Photos PDF).
