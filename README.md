# Portfolio Demo 03 — iOS Phone Home Screen

Serial **03** of the portfolio demo series. **This redesign completely replaces the previous same-template (Glass Bento) version** — new concept, new layout, new interaction model. Local only; not published by this task.

## Concept
- **NEW concept name:** iOS Phone Home Screen
- **Platform / vibe:** Light iOS home screen — pastel wallpaper gradient, frosted-glass widgets, SF-like system font, rounded squircle app icons, fixed dock. Feels like unlocking the designer's own phone.
- **Demo person:** Tanvir Hasan, product designer, Dhaka — **fictional, clearly labelled DEMO**.

## 3D scene
- Custom canvas 3D projection (no external assets/CDN, works offline): rotating **glass phone slab** (lit faces, mini app grid on screen, gloss reflection sweep, soft floor shadow) with **floating app tiles orbiting in depth** (back tiles render behind the slab, front tiles in front).
- Pointer/touch tilt. **DPR capped at 2** for crisp high-resolution rendering without draining mobile GPUs; fewer orbiting tiles on small screens (8 vs 14).
- `prefers-reduced-motion`: single static frame, no animation loop.
- Hero canvas fills its card on desktop and phone (`clamp(320px,58vw,460px)` height, 100% width) — no clipping, tiny visual, or empty gap.

## Modules
- CSS status bar (live JS clock, 5G, signal bars, battery) — sticky
- Greeting widget + calendar widget (live date) + weather-style widget + demo-stats widget
- App-icon grid: 12 gradient apps (projects/services); tap scrolls to its section + toast
- Wallpaper switcher (3 gradient wallpapers)
- Notification banners as testimonials (dismissible)
- Featured apps (4 demo case studies), Services, About + Skills chips, Pricing, Contact
- Fixed bottom dock with 4 apps (Home / Work / WhatsApp / Contact)

## Interaction
Live clock/date, wallpaper switching, notification dismiss, app-tap toast + smooth scroll, 3D tilt. WhatsApp CTA is a placeholder: `href="#contact"` labelled "add real number".

## Phone rules
Viewport meta with `viewport-fit=cover`; no horizontal overflow/clipping at 360–390px (`overflow-x:hidden/clip`, fluid grids, 4-col app grid); 16px+ body; 48px+ tap targets (apps 92px, dock 64px, buttons 52px+, wallpaper dots 48px); sticky status bar + fixed dock CTA; `prefers-reduced-motion` support; no external assets/fonts/images — CSS/SVG/canvas only.

## Replace-demo checklist
- [ ] Real name, photo/avatar, bio, city, availability
- [ ] Real projects, screenshots, links, verified results (remove demo stats)
- [ ] Real testimonials with permission
- [ ] Real pricing, services, skills
- [ ] Real WhatsApp `wa.me` link + email (replace `#contact` placeholders)
- [ ] SEO title/description, OG image, domain, analytics
- [ ] QA at 360/390px + desktop, slow 4G, share preview
