# Fotor TikTok Bio Landing Page

Static single-file redirect and Safari breakout guide for TikTok bio links (`index.html`).

## Behavior

- **TikTok iOS WebView** (`musical_ly`, `TikTok`, `BytedanceWebview`, `trill`): Displays an instructional overlay prompting the user to tap `...` -> `Open in browser` (Safari) instead of triggering TikTok's blocked `apps.apple.com` / `itms-apps*://` navigation.
- **External Browsers (Safari / Chrome / Android / Desktop)**: Immediately redirects to `https://app.adjust.com/1sbt9t4g_1skjnuad?campaign=tiktok-ai-tutorial` with Adjust attribution preserved.

## Supported Query Parameters

- `campaign` (optional, default: `tiktok-ai-tutorial`)
- `adgroup` (optional)
- `creative` (optional)
- `preview=tiktok` (forces the TikTok iOS guide view on desktop for UI review)

## Self-Hosting on Company Domain

Deploy `index.html` as a static file under any path (for example `https://www.fotor.com/go/tiktok/`). No build step or external assets required.
