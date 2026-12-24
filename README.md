# midnightshift.sg

Placeholder. The homepage reads "Something building…" and nothing else is
published.

```
index.html                  Placeholder homepage (self-contained, inline CSS)
404.html                    Same placeholder, for any missing URL
assets/favicon.svg          Favicon
CNAME                       Binds midnightshift.sg — deleting it unbinds the domain
.nojekyll                   Serves files verbatim, no Jekyll processing
google069d08b692c31b33.html Google Search Console ownership proof — Google
                            re-checks it, so it must stay reachable at the root
```

## Hosting

GitHub Pages, served from `main` at the repository root. Every push to `main`
republishes automatically; there is no build step. The repository is public
because GitHub Pages requires it on the free plan.

DNS lives at GoDaddy: apex `A` records to `185.199.108–111.153`, `www` as a
`CNAME` to `jeral-midnightstrategies.github.io`. Enforce HTTPS is on; the
certificate covers the apex and `www` and renews automatically.

## Restoring the previous site

The full 12-page Property Lead Conversion System site — homepage, how-it-works,
telemarketing, CRM, lead qualification, appointment setting, FAQ, book-demo,
privacy policy, terms and DNC/data handling, plus its stylesheet and JS — is
intact in git history. The last commit before it was taken down:

```bash
git checkout 8c38e9c -- .   # restores every file from that commit into the working tree
```

Positioning guardrails that applied to that site, if it comes back: it was sold
as a **Property Lead Conversion System**, not a call centre, and it made **no
guaranteed income, appointment, conversion or sales claims** anywhere. Keep it
that way.
