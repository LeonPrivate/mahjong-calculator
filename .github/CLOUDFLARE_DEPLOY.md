# Cloudflare Pages deployment

The `Deploy Mahjong calculator to Cloudflare Pages` workflow publishes the static web version from `index.html` and `assets/mahjong/*.svg`. It creates the Pages project `mahjong-calculator` on its first run and deploys to `https://mahjong-calculator.pages.dev/`.

Before the workflow can deploy, add these repository Actions secrets under **Settings → Secrets and variables → Actions**:

- `CLOUDFLARE_API_TOKEN`: a Cloudflare API token with Pages Write permission.
- `CLOUDFLARE_ACCOUNT_ID`: the Cloudflare account ID that owns the Pages project.

Push a change to the web page or tile SVGs on `main`, or run the workflow manually from the Actions tab. The WeChat Mini Program files are not included in the deployed site.

