# oss-web

The website for **Open SubSpace** — [osubspace.com](https://osubspace.com).

Open SubSpace is the 1997 space shooter SubSpace written again in Rust, from the wire
protocol up. The code lives in three repositories; this one is only the website, kept in
the open so that you can see exactly what it serves.

| Repository | What it is |
|---|---|
| [oss-client](https://github.com/DangerMouseUK/oss-client) | The game client |
| [oss-server](https://github.com/DangerMouseUK/oss-server) | The zone server |
| [oss-core](https://github.com/DangerMouseUK/oss-core) | Shared protocol, transport, formats, physics and conformance suite |
| **oss-web** — you are here | This website |

## What is in it

A hand-written static site with no build step, no framework, no third-party scripts, fonts
or trackers, and no cookies.

```
public/            everything that is served, exactly as committed
  index.html       the page
  404.html         the not-found page
  styles.css
  site.js          copy buttons, the current section in the header, sections
                   easing in, full-size screenshots; the page works without it
  favicon.svg      the site mark: the Javelin, ship two, seen from above
  favicon.ico      the same mark at 16, 32 and 48 px, for browsers that ask for a .ico
  apple-touch-icon.png
  images/          screenshots, taken from the client and server repositories' docs
  robots.txt
  sitemap.xml
  .well-known/
    security.txt   where to report a security problem, in RFC 9116 form
.do/app.yaml       the DigitalOcean App Platform spec
```

**`security.txt` has an expiry date and an expired one is worse than none.** RFC 9116 makes
`Expires` a required field, and a researcher who finds a stale file has been told the contact
is no longer maintained. Renew it before the date in the file, moving it no more than a year
ahead. The route it points at is [`SECURITY.md`](SECURITY.md), which is this site's policy
only — the client, the server and the shared crates each have their own, and the file names
them.

The screenshots show Continuum's own graphics, which are not this project's work; see the
[client's asset notes](https://github.com/DangerMouseUK/oss-client/blob/main/assets/classic/README.md).

The site mark is the Javelin — ship two, the gold one, a 1997 nod to the F-14 Tomcat. It is
an original drawing, not a lift of Continuum's sprite: the outline was measured off the
sprite row by row and redrawn as vectors on a 64-unit grid, and the golds were sampled from
it, so the ship is recognisably the Javelin while the artwork is this repository's own.

## Preview locally

Any static file server pointed at `public/` will do:

```sh
python -m http.server 8000 --directory public
```

Then open <http://localhost:8000>.

## Deploy

The site is a **static site component on DigitalOcean App Platform**, built from this
repository's `main` branch, with `public/` as its source directory. There is nothing to
build: App Platform serves `public/` as it is and redeploys on every push. [`.do/app.yaml`](.do/app.yaml) is the spec.

**So a push to `main` is a publication, and a correction is not instant.** There is no staging
step and no approval in the path — `deploy_on_push: true` in the spec means the commit is live
within minutes — and Cloudflare is in front of it, so a mistake keeps being served from the edge
until the cache expires or is purged. Read the change before pushing it, not after.

**First time:**

1. Create the app — either `doctl apps create --spec .do/app.yaml`, or in the control panel
   *Create App → GitHub → DangerMouseUK/oss-web → main* with **Source directories** set to
   `public`. App Platform detects a static site only from an `index.html` at the root of the
   source directory, so left blank it reports *"No components detected"*. It should then
   offer a **Static Site** with no build command.
2. Check the app's default `*.ondigitalocean.app` address serves the page.
3. Add the custom domain `osubspace.com` to the app (the spec already lists it) and choose
   *"I'll manage my domain"*: DNS is at Cloudflare, not DigitalOcean. The spec also lists
   `ossubspace.com`, the site's first address, which is kept and redirected.
4. Add App Platform redirect rules on the app sending `www.osubspace.com`, `ossubspace.com`
   and `www.ossubspace.com` straight to `https://osubspace.com` (301, HTTPS, path and query
   kept), so there is one canonical address and no chain of redirects. They are set in the
   control panel, not in the spec. `ossubspace.com` was the address the site was first
   announced at; keep the domain renewed so those links keep working.

**Cloudflare** (registrar, DNS and proxy):

1. In DNS, add `CNAME  @  <app>.ondigitalocean.app` (Cloudflare flattens a CNAME at the apex)
   and `CNAME  www  <app>.ondigitalocean.app`.
2. Leave both **DNS only (grey cloud)** until App Platform shows the domain as *Active* with
   its certificate issued — it cannot validate the domain while Cloudflare is answering for
   it. Then switch both to **Proxied (orange cloud)**.
3. SSL/TLS mode: **Full (strict)**. App Platform has a valid certificate for the domain, so
   strict works, and anything weaker invites redirect loops or an unverified hop.
4. No Redirect Rules here: the redirects are App Platform rules on the app (above). A
   Cloudflare rule as well would add a second hop, or fight the app's.
5. Optional: *Always Use HTTPS* on, and HSTS once you are sure HTTPS is staying.

**Purge the cache after replacing a file in place.** A proxied response leaves Cloudflare
with a 24-hour edge TTL, so when a deploy changes a file that keeps its path — `favicon.svg`,
`styles.css`, a screenshot — the edge goes on serving the old bytes long after App Platform
has the new ones. The page's HTML updates and the asset it points at does not, which looks
like a deploy that half worked. *Caching → Configuration → Purge Cache → Custom Purge*, with
the full URL: `https://osubspace.com/favicon.svg`. A file at a path that did not exist
before needs no purge, there being nothing cached to serve. Browsers that already hold the
old copy keep it for up to four hours on top of that, so hard-reload to check your own.

**Bump `?v=` when you change `styles.css` or `site.js`.** Both pages link them with a version
query — `/styles.css?v=1` — because purging Cloudflare does nothing about the copy a visitor
already holds. A browser revalidates the page's HTML far more readily than the files that
page links, so within those four hours a returning visitor can get today's HTML alongside
yesterday's stylesheet, which does not look stale, it looks broken. Changing the number makes
it a URL they have never fetched. Bump only the file you changed, everywhere it is linked:
`styles.css` in both `index.html` and `404.html`, `site.js` in `index.html` alone.

## Rules for this repository

- **Nothing secret goes in here, ever.** No tokens, keys, account or app IDs, internal
  addresses, private repository names, local paths or personal details — in files, commit
  messages or the app spec. The repository is public and so is its history; a secret
  committed and then deleted is still published.
- Claims on the site come from the public repositories' own READMEs and docs, and link to
  them. When those change, the site follows; it does not get ahead of them.
- No third-party requests from the page. The Content-Security-Policy in each page's `<head>`
  enforces it: anything not served from this site is blocked.

## Licence

This repository's own work — the HTML, CSS and JavaScript under `public/`, the site mark,
and the app spec — is **MIT**. See [`LICENSE`](LICENSE).

**The screenshots in `public/images/` are not covered by it.** `arena.png`,
`bundled-zone.png`, `spectating.png` and `zone-browser.png` show Continuum's own graphics,
which are not this project's work. The MIT licence applies to this repository's own files;
it does not apply to those four images, and nothing here relicenses them or makes any claim
about what their licence is. The client's
[asset notes](https://github.com/DangerMouseUK/oss-client/blob/main/assets/classic/README.md)
say the same about the same artwork.

---

SubSpace and Continuum are the names of the original games. Open SubSpace is an independent,
compatible implementation and is not affiliated with their authors.
