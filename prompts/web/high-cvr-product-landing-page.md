# High-CVR product landing page

Date: 2026-11-13

## Original

make me a website with spinning animations, warm common colors and a high cvr product landing page

## Improved

```
Build a single-page product landing page optimised for conversion (visitor → purchase click).

Product: [assumed: one physical product sold online; replace with name, one-line description, price, and 3 key benefits]
Audience: [assumed: mobile shoppers arriving from paid social ads]

Stack: [assumed: one self-contained index.html with inline CSS/JS, no frameworks or build step]

Page sections, in order:
1. Hero: benefit-led headline, one-line subhead, product image, primary CTA button, visible without scrolling on mobile
2. Trust strip: star rating, review count, shipping/returns guarantee
3. 3 benefits with icons (outcomes, not features)
4. How it works or before/after
5. 3 customer reviews with names
6. Offer block: price, any discount, CTA repeated
7. FAQ: 4–5 questions that handle objections (shipping, returns, sizing/fit, guarantee)
8. Final CTA + minimal footer

Design:
- Warm palette: cream/off-white background, terracotta or burnt-orange accent, deep brown text. Use the accent colour only on CTAs so they stand out.
- Spinning animations: slow-rotating product image or badge in the hero, a rotating circular "free shipping"-style text seal, and spin-in icons on scroll. Keep them subtle, never on body text or on the CTA itself.
- Respect prefers-reduced-motion (disable spins).
- Mobile-first, sticky CTA bar on mobile, body text ≥16px, tap targets ≥44px.

Constraints:
- One CTA action throughout (same label, same link). No nav menu or outbound links that pull visitors away.
- Use placeholder images and clearly marked placeholder copy where product details are missing; don't invent reviews or stats presented as real.
- CSS animations only (transform/opacity), no animation libraries.

Done when: the page opens directly in a browser, has no horizontal scroll at 375px width, the CTA is visible in the first screen on mobile, and all animations run smoothly and stop under reduced-motion.
```

## What changed

- Turned "high CVR" into concrete conversion elements: a single CTA, trust signals, objection-handling FAQ, a sticky mobile button and no exit links.
- Defined "warm common colors" as a specific palette and "spinning animations" as three named effects with limits, so they don't hurt readability.
- Added a stack, section order and a testable "done when" so the AI builds it in one pass.
