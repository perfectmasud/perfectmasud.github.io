# APK download update (portfolio)

Stable download URLs (never change these links):
- BTEB Result BD: https://btebresultbd.com/downloads/bteb-result-bd.apk
- Jinnah School BD: https://btebresultbd.com/downloads/jinnah-school-bd.apk

Current versions are in `apk-manifest.json` in this repo; the portfolio
buttons read that file and show the version automatically.

When a new APK is built:
1. Replace `~/workspace/bteb-result-bd/site/downloads/bteb-result-bd.apk`
   and/or `jinnah-school-bd.apk` with the new signed APK (same filename).
2. Update version/bytes/sha256 in both copies of `apk-manifest.json`
   (this repo and `bteb-result-bd/site/downloads/apk-manifest.json`),
   and the fallback version text in `index.html`.
3. Redeploy BTEB (`python3 deploy_pages.py` in `~/workspace/bteb-result-bd`)
   and push this portfolio repo. Verify both download URLs return the
   new file size.
