# scottgoldin.com

Static one-page portfolio. No build step: `index.html` is the whole site.

## Deploy on GitHub Pages
1. Create a public repo named `scogold.github.io` (or any name) under github.com/scogold.
2. Upload `index.html`, `CNAME` and `.nojekyll` to the `main` branch root.
3. Repo Settings > Pages: Source = Deploy from a branch, `main`, `/ (root)`.
4. Custom domain: `scottgoldin.com`, Save. Tick Enforce HTTPS once it unlocks.
5. Recommended: verify the domain under your GitHub profile Settings > Pages first.

## DNS at Porkbun (scottgoldin.com > DNS)
Delete the default records that point to pixie.porkbun.com (ALIAS on the root and CNAME on `*`), then add:

| Type  | Host | Answer |
|-------|------|--------|
| A     | (blank) | 185.199.108.153 |
| A     | (blank) | 185.199.109.153 |
| A     | (blank) | 185.199.110.153 |
| A     | (blank) | 185.199.111.153 |
| AAAA  | (blank) | 2606:50c0:8000::153 |
| AAAA  | (blank) | 2606:50c0:8001::153 |
| AAAA  | (blank) | 2606:50c0:8002::153 |
| AAAA  | (blank) | 2606:50c0:8003::153 |
| CNAME | www | scogold.github.io |

Don't add a wildcard (`*`) record. Changes can take up to 24 hours.
