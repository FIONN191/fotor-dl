# Fotor Bio Landing Page (Safari Breakout + Adjust + Cloudflare Web Analytics)

Static single-file redirect and Safari breakout guide (`index.html`) for TikTok / Instagram bio links without a verified Business Account App button.

## Analytics Configured

- **Cloudflare Web Analytics** is pre-configured for `fionn191.github.io` (`token: e04eca5c9096423bb26137a9eb4b6b28`).
- Because Cloudflare Web Analytics strips query strings, `index.html` temporarily records a virtual path before loading `beacon.min.js` (`spa: false`), then restores the original URL:
  - `/fotor-dl/v/<source_app>/<device_os>/<campaign>[/<adgroup>]`
  - Example: `/fotor-dl/v/tiktok/ios/inhouse_bio/RosieDiary` (TikTok iOS guide shown) vs `/fotor-dl/v/external/ios/inhouse_bio/RosieDiary` (Safari breakout completed and redirecting to Adjust).

## Whitelisted Adjust Tokens & Parameters

- `token` (optional, whitelisted):
  - `1sbt9t4g_1skjnuad` (default, `official_social_media`, default campaign `tiktok-ai-tutorial`)
  - `234aeaf7_2354kku9` (`inhouse_promotion`, default campaign `inhouse_bio`)
- `campaign` (optional, overrides default campaign)
- `adgroup` (optional, e.g. account handle like `RosieDiary`)
- `creative` (optional)
- `preview=tiktok` (forces the TikTok iOS guide view on desktop without firing analytics)

## Self-Hosting on Company Domain

Deploy `index.html` as a static file under any path (for example `https://www.fotor.com/go/tiktok/`) and update `CONFIG.CLOUDFLARE_BEACON_TOKEN` or `CONFIG.GA4_MEASUREMENT_ID` if moving to a different Cloudflare site/domain.
