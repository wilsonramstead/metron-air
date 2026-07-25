# Metron Air — Demo Site

Single-page marketing demo for Metron Air, a real HVAC company serving Palm Harbor & North Pinellas, FL.
Built demo-first (`noindex`) for the Wilson's Websites outreach pipeline.

## Business facts (as built)
- **Name:** Metron Air
- **Address:** 35246 US Hwy 19 N #334, Palm Harbor, FL 34683
- **Service area:** Palm Harbor & North Pinellas County, FL
- **Phone:** (727) 422-2494 — links: `tel:+17274222494`, `sms:+17274222494`
- **Google:** 4.9★, 77 reviews (headline stat)
- **Named in reviews (testimonial quotes only, no shrine):** Alex and Joe
- **Positioning:** precision / measured HVAC · customers *switching from* other providers and being thrilled · punctuality (crews show up early) · faster-than-estimated completion · spotless cleanup
- **Services (review-backed + safe generics):** AC repair · heating · HVAC installation & replacement · maintenance & tune-ups · professional early-arriving crews

### Reviews used (5★, lightly trimmed)
1. **Diana W.** — "We recently switched our HVAC provider to Metron and we couldn't be happier!"
2. **Michael W.** — "Alex and Joe were top-notch professionals — showed up early and completed the job sooner than estimated. Cleaned up too."
3. **Bryan D.** — "Exceptional service from start to finish."

### Deliberately NOT claimed (per project rules — invent nothing)
- **No business hours** invented — no hours section anywhere (hours unknown).
- No 24/7 claim, no founding year, no "licensed & insured," no emails, no certifications, no invented staff bios or owner-personality section.
- No contact form (phone/text is the CTA). No fixed bottom call bar.

## Domain
- **metronair.com** — **AVAILABLE (~$11/yr)**, exact-match. Register and point at the live site after sale.

## Design (unique per AUTOMATION.md DESIGN RULES)
- **Concept:** "Metron" reads technical/metric, so the whole site is styled as a precision instrument — mono spec labels, measured numerals, a gauge/temperature motif, thin hairlines, generous whitespace.
- **Palette:** instrument-white base (`#f6f7fb` / `#fff`) + cool graphite ink (`#14161d`) + **electric periwinkle-indigo primary `#4B57F0`** with a cyan cooling accent (`#22c1e0`) used only in gradients/gauge; near-black "night" band (`#12141d`). Amber (`#f5a524`) reserved for review stars.
- **Fonts:** **Funnel Display** (headings) + **Geist** (body) + **Geist Mono** (spec labels & numerals) — a trio used by no other site in the set.
- **Distinct from all three existing HVAC demos:** custom-air-works (ice-blue/heat-orange + Space Grotesk/Outfit), father-and-sons-ac (burgundy/cream/gold + Newsreader/Plus Jakarta Sans), skamper-heating (spruce/oat + Domine/Figtree). Shares no palette, font, or photo with any of them or any other site.

## Photos (Unsplash — verified HTTP 200 + viewed for fit, globally unique across all ~53 demos)
- Hero + og/twitter image: `photo-1651474738521-efacfb201039` — residential AC condenser beside green Florida trees
- "Why Metron" band: `photo-1619140099965-06d74aaf51fa` — wall thermostat showing a precise set temperature
- Gallery — clean condenser on white wall: `photo-1566917064245-1c6bff30dbf1`
- Gallery — yellow Florida bungalow under a mossy oak: `photo-1626222628055-fb92dd194160`
- Gallery — technician with tool belt by a service van: `photo-1625148230889-8195e85aae6b`
- Gallery — modern waterfront Florida home (aerial): `photo-1623701675981-1b64ba3ecca2`
- Gallery — row of wall-mounted condenser units: `photo-1601993198415-19d86ae28424`
- Gallery — Mediterranean Florida home with palms: `photo-1580494767366-82f4e74f5655`

"Our Work" gallery is explicitly labeled as placeholder imagery — swap for Metron Air's own job photos after sale.

## Build notes
- Single self-contained `index.html`, inline CSS + minimal JS. Works from `file://` and with JS disabled (reveal animations degrade to visible; IntersectionObserver respects `prefers-reduced-motion`).
- Semantic HTML, alt text, AA contrast, visible focus states, lazy-loaded below-fold images.
- `HVACBusiness` LocalBusiness JSON-LD with address, areaServed (Palm Harbor + North Pinellas), aggregateRating (4.9/77). No openingHours / foundingDate (unknown).
- Mobile: brand name wraps under the sticky-header call button at ≤560px; `overflow-x:clip` + min-width/overflow-wrap guardrails; hamburger menu; call button fully visible at 390px.
- `og:url` = https://wilsonramstead.github.io/metron-air/
- `<meta name="robots" content="noindex">` present — **remove when the site goes live.**

## Pitch angles (for outreach text)
- 4.9★ from **77** reviews is a strong headline — lead with it.
- **metronair.com is available** and an exact match — easy, credible domain win.
- Reviews emphasize *switching to* Metron, early arrival, and clean work — the site leans into that "measured / precise" story.

## Go-live checklist
1. Remove `noindex` meta + DEMO comment.
2. Register **metronair.com** and point it at the site.
3. Swap placeholder Unsplash photos for Metron Air's real job photos.
4. Confirm phone/text still route to (727) 422-2494.

Website by Wilson Innovations — https://wilsoninnovations.net
