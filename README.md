# Portfolio Demo 03 — Deep Sea (Living Aquarium)

Serial **03** of the portfolio demo series. **This redesign completely replaces the iOS Phone Home Screen version** — new world, new layout, new signature interactions.

## Concept
- **Concept name:** Deep Sea — Living Aquarium
- **Platform / vibe:** A personal portfolio as a dive from the bright surface to -300m. The whole page is water: gradient deepens as you scroll, light rays fade, and three glowing jellyfish live behind the content everywhere.
- **Demo person:** Tanvir Hasan, product designer, Dhaka — **fictional, clearly labelled DEMO**.
- **One-of-one wow:** the jellyfish *follow your finger/cursor* like pets, every tap bursts bubbles with a ripple ring, the hero name waves letter-by-letter like water, and the treasure CTA explodes in gold sparkles. A living aquarium, not a template.

## 3D / living scene (custom canvas, no external assets/CDN)
- **3 jellyfish** (pink / violet / cyan): pulsing gradient bells with gloss highlight + inner glow, 7 flowing sine tentacles each, radial glow halo, depth offsets. Each follows pointer/touch with its own lag, so they trail like a family.
- Rising bubbles with highlight dots (80 desktop / 34 mobile), plankton sparkles, CSS light rays that fade with depth.
- **Tap/click anywhere:** 26-bubble burst + expanding ripple ring.
- **Scroll = dive:** depth meter 0m → -300m (desktop side rail, hidden on phone), page brightness + rays decrease as you descend.
- **DPR capped at 2** (`Math.min(devicePixelRatio||1,2)`) for crisp high-resolution rendering; smaller jellyfish + fewer bubbles on phones; pause on hidden tab; `prefers-reduced-motion` = one static frame, no wave/ripple/sparkle.

## Modules
- Hero: availability pill, waving-letter name, gradient role, interaction hint, WhatsApp + dive CTAs, 3 stats
- Selected work: 4 treasure cards (fintech / e-commerce / health / travel demo case studies) with gold glow
- Journey timeline by depth (0m surface → -300m deep) + swaying coral skills strip
- FAQ accordion, treasure CTA with sparkle burst, sticky mobile WhatsApp/View Work bar

## Phone rules
Viewport meta with `viewport-fit=cover`; no horizontal overflow/clipping at 360–390px (`overflow-x:hidden`, fluid grids, stats 2-col, full-width buttons); 16px+ body; 52px+ tap targets (buttons 54px, sticky bar 54px, header CTA 52px); depth meter hidden on phone; reduced-motion support; no external assets/fonts/images — CSS/canvas only.

## Replace-demo checklist
- [ ] Real name, photo/avatar, bio, city, availability
- [ ] Real projects, screenshots, links, verified results (remove demo stats)
- [ ] Real WhatsApp `wa.me` link (replace `#contact` placeholders)
- [ ] SEO title/description, OG image, domain, analytics
- [ ] QA at 360/390px + desktop, slow 4G, share preview, tap-burst + jellyfish follow on real phone
