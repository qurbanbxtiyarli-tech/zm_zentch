# zm_zentch

zentch platform

## Zentch PWA

Zentch is a mobile-first, installable web app that can be hosted as a static
site on GitHub Pages. The existing interface is kept; posts and profile data
are saved in the browser on the current device.

## GitHub Pages

In **Settings → Pages**, select **Deploy from a branch**, then choose `main`
and `/(root)`. GitHub Pages publishes the site automatically when `main` is
updated.

## Local preview

Serve this directory over HTTP (for example, `python3 -m http.server 8000`)
and open `http://localhost:8000`. Service workers and PWA installation require
HTTPS or localhost.

## Data and cloud features

Posts, profile settings, and comments are stored locally in IndexedDB and are
not synchronized between devices. A Supabase project and its public client
configuration are required before enabling shared accounts, cloud media, or
messaging. Never put a Supabase service-role key in this static app.
