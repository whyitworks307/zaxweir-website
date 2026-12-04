# ZAXWEIR — Privacy-first website analytics (live)

Status: **TOKEN CONFIGURED / LIVE ON MAIN** since November 6, 2026 (merged in PR #11). The beacon is active on zaxweir.com only, hostname-scoped, and fails closed without a valid token.

## Scope
- Count approximate visits/page views and see popular pages / aggregate website performance.
- No advertising trackers, cookie-based analytics, user accounts, IP logging in site code, individual visitor profiles, local storage, or fingerprinting.
- Keep GitHub Pages, existing domain DNS, mail routing, and site appearance unchanged.
- Cloudflare receives beacon requests when the integration is enabled; see the updated privacy notice. Visitors can block analytics; counts are approximate and not historical.
- $0 personal spend. Cloudflare Web Analytics offers a free tier.

## Cloudflare setup — completed on November 6, 2026
1. **COMPLETED:** In Cloudflare, open https://dash.cloudflare.com/ and choose **Web Analytics**.
2. **COMPLETED:** Select **Add a site** and enter `zaxweir.com`. It is hosted by GitHub Pages and is **not proxied through Cloudflare**. No DNS or nameserver change is required.
3. **COMPLETED:** Under **Manage site**, copy the **JavaScript beacon site token** (normally 32 hexadecimal characters), or the complete provided snippet. This is a public, hostname-scoped Web Analytics site token, **not** a Cloudflare API key or access credential. Never paste Cloudflare API tokens/secrets into GitHub.
4. **COMPLETED:** Change only the blank `CLOUDFLARE_WEB_ANALYTICS_TOKEN` in `assets/site.js` to the issued site token. The beacon loader fails closed if missing/invalid and restricts loading to `zaxweir.com` and `www.zaxweir.com`.
5. **COMPLETED:** The owner approved the merge (PR #11, November 6, 2026). The token is live on the production branch and the beacon is active on zaxweir.com.

## Verification
- `python -m unittest discover -s tests -p 'test_*.py' -v`
- `node --check assets/site.js` (if Node is installed).
- Test local staging (localhost) and GitHub preview: no Cloudflare beacon request.
- After owner-approved merge, open `https://zaxweir.com/` and `https://zaxweir.com/products.html`; in browser Developer Tools → Network, look for `https://static.cloudflareinsights.com/beacon.min.js` and a successful analytics beacon request. Make sure no cookies/local storage are created by this feature.
- Confirm the Cloudflare Web Analytics dashboard shows aggregate visits/page views (allow a little time for reporting). Never claim the data is historical or exactly counts people.
- Test privacy link, menus, navigation, page visuals, HTTPS, and contact email path unchanged.
- If the snippet is blocked or broken, first remove the token (disable beacon) via reviewed change. Do not modify DNS.

## Current known deployment
- Website repository: `whyitworks307/zaxweir-website`, GitHub Pages.
- Domain `zaxweir.com` currently resolves directly to GitHub Pages addresses, not a Cloudflare-proxied origin.
- Privacy notice is updated to describe conditional aggregate analytics before activation.
- **The site token is live on the production branch (main) since November 6, 2026. The analytics beacon is active on zaxweir.com; no analytics are collected from local staging or other hosts.**

Cloudflare official setup reference:
https://developers.cloudflare.com/web-analytics/get-started/
