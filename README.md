# MOSH Planetarium — Static Site Rebuild

A plain static rebuild of the MOSH Planetarium website (moshplanetarium.org),
for deployment to Cloudflare Pages from the GitHub repo.

## Stack

- Plain static HTML + one shared CSS file (`styles.css`).
- No build step, no JavaScript framework. A tiny bit of inline vanilla JS
  powers the mobile menu toggle and the contact form's placeholder behavior.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home — hero, featured daily show, explore cards, dome teaser, space news |
| `shows.html` | Shows & Times — the recurring show lineup with times |
| `about.html` | About the Planetarium — the 60-foot dome and projection system |
| `visit.html` | Plan a Visit — exhibits, parking, membership |
| `education.html` | Education — field trips, school programs, booking |
| `rentals.html` | Rentals — events and private parties under the dome |
| `contact.html` | Contact Us — simple form, no backend yet |

## Sources

Site facts (show lineup, dome specifications, exhibits, programs) came from
archived snapshots of the original site on the Wayback Machine. All copy on
this site was written fresh for the rebuild; nothing was copied verbatim from
the old site. No past exhibit dates are shown — only the recurring show
schedule.

## Contact details

Contact details were intentionally left out. The old site's address, phone
number, and email address were not reused, and no new ones were invented.
The Contact page has a simple form (name, email, message) that will be
connected to a backend later.
