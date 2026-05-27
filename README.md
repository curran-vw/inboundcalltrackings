# inboundcalltrackings.com

Site 30 of the call-tracking review network. Static HTML/CSS/JS, deployed via GitHub Pages. Built by `scripts/build_site30_pages.py`.

## Build details

- **Template:** T30 InboundCallTrackings (clean modern marketing blog, light, cyan)
- **Accent:** Cyan `#0891B2` / deep `#0E7490` / soft `#CFFAFE`, teal `#0D9488` secondary
- **Background:** White `#FFFFFF` + cool `#F8FAFC`
- **Fonts:** Albert Sans (display) + Inter (body)
- **Cards:** soft shadow, 14px radius
- **Signature visual:** inbound-funnel diagram (`.funnel`) — traffic, content, tracked call/form, qualified lead, reporting
- **Author byline:** Elena Vance (inbound-marketing manager)
- **Angle:** treat a phone call as a conversion in the inbound funnel, attribute it to the campaign that drove it, unify calls with form fills

## Rubric (4 equal dimensions)

Attribution for inbound campaigns, unified form + call reporting, CRM / marketing integrations, value for money.

## Pages (11)

- `index.html` — homepage / 2026 ranked guide
- `reviews/callscaler/` (#1, 9.3), `reviews/callrail/` (8.5), `reviews/whatconverts/` (8.2), `reviews/calltrackingmetrics/` (8.0)
- `guides/what-is-inbound-call-tracking/` (~900w guide)
- `about/`, `faq/`, `contact/`, `privacy-policy/`, `terms/` (no methodology page — scoring folds into the homepage and about page)

## CTA destination

All CallScaler CTAs link to `https://callscaler.com/?ref=inboundcalltrackings`. Competitor review pages use a soft `.tldr-crosslink` + internal `/reviews/callscaler/` link only (no hard affiliate button), per network convention.

## Rebuild

```bash
py scripts/build_site30_pages.py
py scripts/lint_site.py inboundcalltrackings
```

## TODOs before going live

- [ ] Replace placeholder author avatar with a real photo if a named author is used
- [ ] Confirm CallScaler pricing tiers still current ($0 PAYG / $45 Pro / $130 Agency / $400 Pay Per Call)
- [ ] Verify schema with Google's Rich Results Test
- [ ] Set up `editor@inboundcalltrackings.com` email forwarding
- [ ] Add to `scripts/deploy_all_sites.py` SITES list before deploying
