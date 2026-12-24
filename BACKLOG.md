# warrimoo.net backlog

Working list for the website. Items move to "Done" with the commit that shipped them.
(Note: this repo is served verbatim, so this file is public. Keep it to product work.)

## Launch follow-ups

- [ ] Confirm the Google Play links resolve once the TreatMyPet2 and Treat the Babs listings are approved (the site has said "On Google Play" since 24 Dec 2026, ahead of the listings going live).
- [ ] Refresh the screenshots from the release builds.
- [ ] iOS builds ship: update the "iPhone version to follow" wording and light up the App Store badges.
- [ ] African Wildlife Survey reaches Google Play: swap "on its way to Google Play" for a store link on its card.
- [ ] Warrimoo Wildlife reaches Google Play or the App Store: add the store links to its card.

## App library

- [ ] Detail pages still owed for four apps.
  - Zebra Labels: a desktop app whose label preview is drawn by its Rust core, so it needs captures from the running app.
  - Stuvac: needs its backend running and a sign-in before there is anything to capture, and sample notes rather than real ones.
  - Sotto: a native Android and Wear OS app, so screenshots have to come from a phone and watch or an emulator. The images in its repo belong to the upstream Recly project.
  - Safari Sightings: the repo needs to be on the laptop first. Most of its photos are licensed for non-commercial use, so use screens without photo content or cleared images.
- [ ] Voice keyboard and any other new builds: decide whether they join the library.
- [ ] The app count appears in three places and has to change together: the lead under "The apps", the About section, and the About page on the blog.
- [ ] New generated app pages: add the app to `PAGES` in the page generator, link its homepage card and add it to `sitemap.xml`.

## Content and polish

- [ ] Social share images: no og:image anywhere yet. A card with the eagle mark would improve how shared links look.
- [ ] Consider self-hosting the two Google Fonts: it removes the last third-party request, simplifies the CSP, and drops the fonts section from the privacy policy.
- [ ] The hero beach artwork still has paw prints in the sand. A candidate for a refresh now the studio is not pets-only.
- [ ] Privacy policy and terms were reworded on 24 Dec 2026 to describe what the apps do. Worth one read-through by the owner, since they are legal pages.

## Performance and platform

- [ ] Confirm the mobile scroll-shudder fix on a real device (commit a8bdb4c). If any remains, the next lever is to gate the hero parallax under 900px.
- [ ] Confirm on a real phone that the menu button now sits inside the screen on every page (fixed 24 Dec 2026, checked in phone emulation only).
- [ ] If the securityheaders.com letter grade ever matters commercially: front the site with Cloudflare (free) to send real headers. The meta CSP already covers the substance.
- [ ] Light accessibility pass: keyboard focus audit and a prefers-contrast spot-check. (The fish, whale and gull interactions are decorative and pointer-only by design.)

## Done

- [x] Detail pages for Warrimoo Wildlife and African Wildlife Survey, using screens without non-commercial photos (24 Dec 2026).
- [x] Repositioned from pet-care studio to app studio (24 Dec 2026).
- [x] Eagle icon replacing the paw, with PNG and apple-touch-icon fallbacks, across site and blog (24 Dec 2026).
- [x] App library added: four wildlife and travel apps, five tools for our own use (24 Dec 2026).
- [x] Privacy policy moved to present tense for sharing, safety alerts and the newsletter, matching each app's bundled policy (24 Dec 2026).
- [x] Logo is the eagle alone, without the wave, and is licensed CC BY-NC-ND 4.0 (24 Dec 2026).
- [x] Copy rewritten in plain full sentences. Eyebrow labels, the hero pill, the marquee, the why cards and the stat row removed. Why and Story merged into About (24 Dec 2026).
- [x] Privacy call-outs removed from the marketing pages (24 Dec 2026).
- [x] Detail pages with screenshots for Lorrikeet, Doc Scanner and Travel Router (24 Dec 2026).
- [x] Phones no longer widen the page to fit the decorative blobs, which had pushed the menu button off-screen (24 Dec 2026).

## Decided, for the record

- Doc Scanner appears in the app library (reverses the July 2026 decision to keep it off the site).
- Personal apps are shown without family names, download links or private URLs, and their screenshots use demo, sample or simulated data.
- Animal Doctors and The Vets Project stay off this site. African Wildlife Survey appears as an app we built, linking to its own page.
- The illustrated beach stays as the hero art. Only the About section uses a photo.
- securityheaders F grade accepted on GitHub Pages (headers are impossible there, and meta tags carry the policy).
- Copy rules from 24 Dec 2026: no eyebrow labels, no privacy call-outs or promises, no "built with care" language, plain label headings, full sentences, no em dashes.
- Only the eagle artwork carries the Creative Commons licence. The name, app icons, screenshots, text and code stay all rights reserved.
