# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Confirmed audiences, with no confirmed priority among them:

- People Andreas has just met, who scan or look him up afterwards to place him and connect.
- Potential hires in product, technology and data, deciding whether they want to work with him.
- Peers and partners in banking and technology, checking who he is before a conversation.

## Product Purpose

The personal site of Andreas Unterhauser. Success means being remembered: visitors leave knowing who he is and how he works. LinkedIn and email are ways to follow up, not the measure of success.

## Positioning

The site demonstrates its claim as well as stating it: a product executive's page, built as one hand-inspectable file, with a source comment and console message addressed to people who look under the hood. (Inferred from the code; not confirmed by Andreas.)

## Capabilities and Constraints

Confirmed, must be kept on the homepage:

- One HTML file: no framework, no build step.
- No tracking and no cookies.
- The cube shows the LinkedIn QR code by default, with the portrait framed on the side. Clicking or tapping it opens LinkedIn. No separate buttons.
- The original, restrained look: small type, much empty space, one object. A larger, louder version was tried and rejected.
- A strict, hash-based Content-Security-Policy. Any change to the inline script or style needs its hash updated.

Observed in the code:

- `index.html` is the homepage, in English, with light and dark schemes. It shows an interactive cube with a LinkedIn QR code, a portrait and an AU monogram, plus Bolzano local time and LinkedIn and email links.
- `40.html` is a separate page, outside the homepage's scope. The filename is intentional; it is not an error page.
- `CNAME` sets the domain to andreasunterhauser.com.

Open decisions (offered as must-keeps, not selected, so not commitments):

- Whether the homepage stays in English only.
- Whether the current wording and figures stay.

## Evidence on Hand

Stated on the current homepage; check with Andreas before reusing or extending:

- Role: Chief Product Officer, Raiffeisen Information Service, Bolzano.
- Claim: "I build product and project teams that digitize banking, from data to applications."
- Scale: 50+ technologists, 40+ financial institutions.

Assets: portrait embedded in `index.html`, `og.jpg`, `apple-touch-icon.png`.

Not available, and not to be invented: case studies, testimonials, press, project outcomes, talks.

## Product Principles

- Being remembered outranks clicks and conversions.
- One page has to work for every audience without separate paths for each.
- Keep it self-contained and private: nothing that adds a dependency, tracker or cookie.
- Claim only what Andreas has confirmed.

## Accessibility & Inclusion

No standard has been set. The current homepage respects reduced-motion settings and supports keyboard control of the cube; preserve that support wherever motion or interaction remains.
