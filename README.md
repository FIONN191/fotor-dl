# Fotor Bio Landing Page (Safari Breakout + Adjust Attribution)

Static single-file redirect and Safari breakout guide (`index.html`) for TikTok / Instagram bio links without a verified Business Account App button.

## Behavior

- **TikTok iOS WebView** (`musical_ly`, `TikTok`, `BytedanceWebview`, `trill`): Displays an instructional overlay prompting the user to tap `...` -> `Open in browser` (Safari), avoiding TikTok's blocked `apps.apple.com` / `itms-apps*://` navigation.
- **External Browsers / Android / Desktop**: Redirects to the target Adjust tracking link while preserving campaign attribution parameters.

## Whitelisted Adjust Tokens & Parameters

- `token` (optional, whitelisted):
  - `1sbt9t4g_1skjnuad` (default, `official_social_media`, default campaign `tiktok-ai-tutorial`)
  - `234aeaf7_2354kku9` (`inhouse_promotion`, default campaign `inhouse_bio`)
- `campaign` (optional, overrides default campaign)
- `adgroup` (optional, e.g. account handle like `RosieDiary`)
- `creative` (optional)
- `preview=tiktok` (forces the TikTok iOS guide view on desktop for UI review)

### Examples

- Default (`official_social_media`):
  `https://fionn191.github.io/fotor-dl/?campaign=tiktok_acc1`
- In-house matrix account (`inhouse_promotion`):
  `https://fionn191.github.io/fotor-dl/?token=234aeaf7_2354kku9&campaign=inhouse_bio&adgroup=RosieDiary`

## Enabling Click & Source Analytics

Edit `CONFIG` at the top of the `<script>` in `index.html`:

- Set `GA4_MEASUREMENT_ID` (e.g. `G-XXXXXXXXXX`) to log `bio_breakout_guide`, `bio_store_redirect`, and `bio_manual_click` events with `adjust_token`, `adjust_campaign`, `adjust_adgroup`, `source_app`, and `device_os`.
- Or set `CLOUDFLARE_BEACON_TOKEN` for Cloudflare Web Analytics.
- When either is set, external redirects wait 220 ms so beacons flush reliably.

## Self-Hosting on Company Domain

Deploy `index.html` as a static file under any path (for example `https://www.fotor.com/go/tiktok/`). No build step or external assets required.
