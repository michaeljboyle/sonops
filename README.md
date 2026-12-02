# sonops

Marketing website for SonOps.

- **Framework:** [Astro](https://astro.build) — static output today; can add server routes / DB later via an adapter.
- **Hosting:** GitHub Pages, deployed by `.github/workflows/deploy.yml` on every push to `main`.
- **Domain:** GoDaddy DNS → GitHub Pages (see below). Email stays on Google Workspace (MX records untouched).

## Develop

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs to dist/
```

## Custom domain (one-time)

1. Add `public/CNAME` containing the domain (e.g. `sonops.com`).
2. In GoDaddy DNS for the domain:
   - Delete any existing `A` records on `@` (GoDaddy "parked" records).
   - Add four `A` records on `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Add/replace `CNAME` on `www` → `<github-user>.github.io`
   - **Do not touch MX/TXT records** (Google Workspace email + verification).
3. Repo Settings → Pages: set custom domain, then tick **Enforce HTTPS** once the cert is issued.

## Future: app features / database

When we need server logic or a DB, move hosting to Cloudflare Pages/Workers (D1/KV) or Vercel (+ Postgres) by adding the matching Astro adapter; the site code doesn't change, only the DNS records above.
