# warrimoo.net — backlog

Working list for the website. Items move to "Done" with the commit that shipped them.
(Note: this repo is served verbatim, so this file is public — keep it to product work.)

## Launch follow-ups

- [ ] Confirm the Google Play links resolve once the TreatMyPet2 and Treat the Babs listings are approved (the site went "Now on Google Play" on 24 Dec 2026, ahead of the listings going live).
- [ ] Refresh the screenshots from the release builds.
- [ ] iOS builds ship: update "iPhone to follow" wording and light up the App Store badges.
- [ ] African Wildlife Survey reaches Google Play: swap "heading to Google Play" for a store link on its card.

## App library

- [ ] Per-app pages for the nine library apps (currently cards on the homepage only). Start with whichever gets asked about most.
- [ ] Real screenshots for the library cards. Wildlife apps need care: their photos are non-commercial licensed, so use screens without photo content or get cleared images.
- [ ] Voice keyboard and any other new builds: decide whether they join the library.
- [ ] Keep the "Eleven apps" heading and the story stats in step whenever the count changes.

## Content and polish

- [ ] Social share images: no og:image anywhere yet. A branded card with the new eagle mark would make shared links look proper.
- [ ] Consider self-hosting the two Google Fonts: removes the last third-party request, simplifies the CSP, and drops the fonts disclosure from the privacy policy.
- [ ] The hero beach artwork still has paw prints in the sand. Harmless, but a candidate for a refresh now the studio isn't pets-only.

## Performance and platform

- [ ] Confirm the mobile scroll-shudder fix on a real device (commit a8bdb4c). If any remains, next lever: gate the hero parallax under 900px.
- [ ] If the securityheaders.com letter grade ever matters commercially: front the site with Cloudflare (free) to send real headers. Meta-CSP already covers the substance.
- [ ] Light accessibility pass: keyboard focus audit, prefers-contrast spot-check. (Decorative fish, whale and gull interactions are pointer-only Easter eggs by design.)

## Done

- [x] Repositioned from pet-care studio to app studio: new hero, copy, marquee, story and stats (24 Dec 2026).
- [x] New eagle icon replacing the paw, with PNG and apple-touch-icon fallbacks, across site and blog (24 Dec 2026).
- [x] App library added: four wildlife and travel apps, five workshop tools (24 Dec 2026).
- [x] Privacy policy moved to present tense for sharing, safety alerts and the newsletter, matching each app's bundled policy (24 Dec 2026).

## Decided, for the record

- Doc Scanner now appears in the app library (reverses the July 2026 decision to keep it off the site).
- Personal apps are shown without family names, download links or private URLs.
- Animal Doctors and The Vets Project stay off this site. African Wildlife Survey appears as an app we built, linking to its own page.
- The illustrated beach stays as the hero art; only the story tile uses a photo.
- securityheaders F grade accepted on GitHub Pages (headers impossible; meta tags carry the policy).
