# dougcirillo-redirect

GitHub Pages redirect host for **dougcirillo.com**.

Every request (apex and www, http and https, any path) redirects to
**https://douglascirillo.com/**, preserving the path, query string, and
fragment.

This replaces Hover domain forwarding, which answers HTTP only and leaves
HTTPS requests to time out. GitHub Pages serves a real certificate for the
custom domain, so both schemes work.

Files:

- `CNAME` — the custom domain, `dougcirillo.com`. With this set, GitHub
  Pages also redirects `www.dougcirillo.com` to the apex automatically.
- `index.html` — the redirect page served at the root.
- `404.html` — the same redirect, served for any other path so deep links
  redirect instead of 404ing.
- `.nojekyll` — serve the files as-is, no Jekyll build.

DNS for this domain lives at Hover; the change sheet is in
`../dns-and-pages-change-sheet.md` in the pages-redirects workspace folder.
Do not edit the redirect target here without updating that sheet.
