# speechtotext.tech — static site

Plain HTML and CSS. No build step, no JavaScript required. Upload the contents of this folder to the domain root (for example `public_html/`) over FTP or the host’s file manager.

## After DNS exists

1. Point `speechtotext.tech` (and optionally `www`) at the shared host. The domain was registered at GoDaddy; as of 2 December 2026 public DNS still returned NXDOMAIN until a zone is published.
2. If Cloudflare sits in front (as on techlara.se), set the SSL mode so that origin HTTPS or Flexible/Full does not loop. `.htaccess` only redirects to HTTPS when `X-Forwarded-Proto` is not already `https`.
3. Confirm the App Store and Play links, and that https://techlara.se/stt-privacypolicy still matches the store listings.
4. Decide how https://techlara.se/apps/speech-to-text should relate to this domain (redirect or leave as a company page) so the two landings do not compete in search.

Clean URLs are just folders with `index.html` (`/guides/speech-to-text-iphone/`). `.htaccess` adds a trailing slash when that file exists, and serves `/404.html` for missing paths.

Fonts: Geist (SIL Open Font License) in `fonts/`, licence in `fonts/OFL.txt`. Store badges are official Apple and Google assets; do not restyle them. The app icon is the official App Store artwork.
