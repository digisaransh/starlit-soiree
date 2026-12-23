The Starlit Soirée — Netlify Edge Deployment Package (v10 — Pre-Qualified Conversion Edition)
================================================================================================

Changes in v10:
- Added explicit starting price ("Passes from ₹15,000") in the Sticky Bottom Bar to pre-qualify clicks before AddToCart fires
- Added concise venue/date/price pill in the Hero section ("31 Dec 2026 • Taj Exotica, Udaipur • From ₹15,000")
- Added per-CTA debounce guard (dataset.atcFired) on Meta Pixel AddToCart to prevent duplicate events on double-taps
- Preserved existing UTM/fbclid forwarding to thumpN links and all v9 styling, animations, and optimizations

Files Included:
1. index.html    — Updated landing page
2. netlify.toml  — Netlify edge cache-control & security headers configuration
3. _headers      — Fallback Netlify edge header rules
