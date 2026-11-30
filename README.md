# apps.ashwintanjore.com

Support and privacy pages for Ashwin Tanjore Shyamsundar's iPhone apps, served by GitHub Pages.

| Path | Page |
|---|---|
| `/` | App list |
| `/loupique/` | Loupique showcase page |
| `/loupique/support/`, `/loupique/privacy/` | Loupique support and privacy policy |
| `/chlorofill/`, `/chlorofill/privacy/` | Chlorofill support and privacy policy |

These addresses are used in App Store Connect. Never rename or delete a page; if one has to move, leave a redirect behind.

Loupique's support page moved from `/loupique/` to `/loupique/support/` (Nov 2026) when `/loupique/` became the showcase page, which links to support from the top bar, the closing section and the footer. Update the Support URL in App Store Connect and Google Play to the new address.

The film looks in `loupique/looks/` are rendered with the app's own colour tables (`luts.bin`), default settings, from photos bundled in the app.

The launch film (`loupique/media/film-1080.mp4`) is a 1080p web encode of *Loupique launch film - 4K (music).mp4* from the showreel kit. App screens in `loupique/media/` are the kit's exact screenshots, resized to 900 px wide.

Shared styles for all three Loupique pages (tokens, top bar, footer) live in `loupique/site.css`. Support and privacy keep their addresses and use the same top bar and footer as the showcase.
