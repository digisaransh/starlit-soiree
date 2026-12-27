The Starlit Soiree — Private Invitation Remarketing Page (v17 — Overlap & Badge Fix)
========================================================================================

Fixes from screenshot inspection:
1. Moon overlap fixed:
   - Added generous top padding (.header{padding-top:56px}) and shifted the moon
     slightly smaller/higher (top:16px, right:18px, 36px) so it never touches
     "A PERSONAL INVITATION FROM TWIN STRINGS & TAJ EXOTICA".
2. Netlify "Powered by Netlify" badge handling (free tier):
   - Netlify's free tier injects the badge inside a shadow-DOM / iframe/div
     outside your HTML, and there is no official free-tier dashboard toggle to
     disable it.
   - Because cross-origin / shadow-DOM badges cannot be reliably erased from
     inside page JS, we moved the centered floating pill button UP into a
     safe bottom clearance zone (bottom:66px on mobile) with higher z-index
     so it sits cleanly ABOVE the badge instead of getting covered by it.
   - Also added a note in README/response about deploying on GitHub Pages or
     Vercel free tier if you want zero platform badge.
3. All v16 speed optimizations, pricing, copy, UTM forwarding, and Meta Pixel
   1177073685175793 tracking preserved.
