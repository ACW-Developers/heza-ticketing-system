# Project architecture

- Keep the imported static landing bundle in `public/heza` and display it at `/` in a full-viewport iframe, so its original scripts/styles remain isolated from ticketing pages without duplicating its markup.
- Landing page links to application pages use same-origin paths with `target="_top"`; section anchors stay inside the landing document so navigation leaves the iframe only for actual pages.
- Preserve the existing React Router routes and providers when changing the landing page, so ticketing and admin flows retain their current behavior.
