# APK download update (portfolio)

Stable download URLs (never change these links):
- BTEB Result BD: https://masud-apk-downloads.agrimasud-bd.workers.dev/bteb-result-bd.apk
- Jinnah School BD: https://masud-apk-downloads.agrimasud-bd.workers.dev/jinnah-school-bd.apk

Why workers.dev: `btebresultbd.com` is claimed by the BTEB app's
Android App Link (autoVerify), so linking straight to
`btebresultbd.com/downloads/*.apk` opens the installed app's blank
WebView instead of downloading — for BOTH APKs. The
`masud-apk-downloads` Worker (`bteb-result-bd/worker/apk-downloads.js`)
proxies the current files from `site/downloads/` with attachment
headers on an unclaimed host. Never point portfolio APK buttons back
at btebresultbd.com, btebresultbd.pages.dev, or jinnahschoolbd domains.

Current versions: BTEB Result BD v1.0.8; Jinnah School BD v1.0.10.
They are recorded in `apk-manifest.json` in this repo; the portfolio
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
