# Test Website

Static website hosted through GitHub Pages.

- Repository: https://github.com/atulkamble/test-website
- Custom domain: https://atulkamble.run.place
- Source: `main` branch, `/ (root)`

## Enable GitHub Pages

1. Open https://github.com/atulkamble/test-website/settings/pages.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select **main** and **/(root)**, then **Save**.
4. Under **Custom domain**, enter `atulkamble.run.place`, then **Save**.
5. When DNS checks and HTTPS certificate provisioning finish, enable **Enforce HTTPS**.

## FreeDomain.One DNS

The current A record `103.226.205.211` must be removed. Replace it with four A records for the exact host `atulkamble.run.place`:

| Type | Host | Value |
| --- | --- | --- |
| A | atulkamble.run.place | 185.199.108.153 |
| A | atulkamble.run.place | 185.199.109.153 |
| A | atulkamble.run.place | 185.199.110.153 |
| A | atulkamble.run.place | 185.199.111.153 |
| CNAME | www.atulkamble.run.place | atulkamble.github.io |

The current www CNAME pointing back to atulkamble.run.place should be replaced with the CNAME above. Do not append `/test-website` to DNS values. FreeDomain.One displays an additional requirement to link back to its provider when using free DNS; follow the provider's link and verification instructions.

## Test from a terminal

```bash
dig @8.8.8.8 atulkamble.run.place A +short
dig @8.8.8.8 www.atulkamble.run.place CNAME +short
curl -IL https://atulkamble.run.place
```

GitHub Pages supports static HTML, CSS and JavaScript. Server-side languages require a different hosting platform.

Reference: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
