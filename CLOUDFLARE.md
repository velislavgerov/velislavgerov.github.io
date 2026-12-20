# Hosting gerov.dev

Cloudflare Pages project `gerov-dev` serves [gerov.dev](https://gerov.dev/). Namecheap remains the registrar. Cloudflare became authoritative on 20 December 2026.

- Cloudflare builds `master` from `velislavgerov/velislavgerov.github.io` with `python3 scripts/build-site.py` and publishes `dist`. The build excludes Worker source, notes, scripts and Git metadata.
- Compare the [production alias](https://gerov-dev.pages.dev/) with the custom domain after deployment. Cloudflare strips the `email_off` comments around the contact link on the custom domain. The link should work without JavaScript.
- The proxied apex points to `gerov-dev.pages.dev`. The proxied `www` alias points to `gerov.dev`. A Cloudflare redirect rule returns a permanent redirect to HTTPS on the apex and preserves the path and query string.

## Migration checks

The custom domain and certificate became active. Both Cloudflare IPv4 addresses served the homepage, experiments, résumé, stylesheet, icons and verification file from the Pages build. The `.html` verification URL redirects to the extensionless path. The HTTP and HTTPS redirects from `www` preserved paths and query strings.

Subprojects retain their existing hosts. Keep their DNS records separate from the portfolio. Preserve the `pozdravi` redirect, ownership records and Cloudflare Email Routing. The domain has one combined SPF record for Google and Cloudflare.

## Website rollback

Prefer a previous successful production deployment in Cloudflare Pages. The GitHub Pages fallback can be refreshed manually from `master` using GitHub Actions. Before routing traffic there, verify the fallback content, custom domain and certificate. The prior DNS-only apex records were `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`. The prior `www` CNAME pointed to `velislavgerov.github.io`. Keep DNS delegation, mail and subproject records in place during a website rollback.
