# ARDOR — Spanish Restaurant Showcase
**Date:** 2026-05-11  
**Status:** Approved

---

## Overview

A single-page restaurant showcase website for **ARDOR**, a modern luxury Spanish fine-dining restaurant. The site is a cinematic, scroll-driven experience designed to take visitors' breath away with animated dishes, splashing drinks, and editorial typography.

**Tagline:** *"Where Passion Meets the Plate"*

---

## Tech Stack

- **HTML:** Single `index.html` file
- **CSS:** Tailwind CSS via CDN + custom `<style>` block for keyframe animations
- **JS:** Vanilla JS (no frameworks) — `IntersectionObserver` for scroll reveals, DOM manipulation for tabs and navbar
- **Fonts:** Google Fonts — `Cormorant` (headings) + `Montserrat` (body)
- **Icons:** Inline SVG only (no emoji icons)

---

## Design System

### Colors
| Role | Value |
|------|-------|
| Background dark | `#0F0F0F` |
| Background light | `#FFFFFF` |
| Background mid | `#111111` |
| Accent red | `#E63946` |
| Accent gold | `#D4AF37` |
| Text light | `#F5F5F5` |
| Text muted | `#9CA3AF` |
| Text dark | `#0F0F0F` |

### Typography
| Role | Font | Weight |
|------|------|--------|
| Display / Hero | Cormorant | 700 italic |
| Section headings | Cormorant | 600 |
| Body | Montserrat | 300–400 |
| Labels / Caps | Montserrat | 500, letter-spacing |

---

## Sections

### 1. Navbar
- Fixed, transparent on load → `backdrop-blur-md bg-black/60` on scroll (JS scroll listener)
- Logo: `ARDOR` in Cormorant bold, red dot after the R as brand mark
- Links: About · Dishes · Drinks · Menu · Reserve
- "Reserve" styled as a red outlined pill button
- Mobile: hamburger menu with slide-down drawer

### 2. Hero
- Full-screen (`100vh`), dark background `#0F0F0F`
- Large editorial heading: `ARDOR` in Cormorant Display, ~10rem, white
- Tagline below in Montserrat light, muted color
- **Centrepiece:** A 3D CSS-animated paella dish (SVG illustration or emoji-free dish representation) with continuous slow `rotateY` spin (8s linear infinite)
- **Ember particles:** 12 `<span>` elements absolutely positioned, animated upward with random delays — CSS `@keyframes float-up` with opacity fade
- CTA button: `Reserve a Table` in red with gold hover, smooth scroll to #reservations
- Scroll indicator arrow bouncing at bottom

### 3. About
- White background section
- Two-column layout: left = large italic Cormorant quote (`"Fire. Flavor. Feeling."`), right = atmospheric placeholder image (unsplash URL of Spanish kitchen/chef)
- Red vertical rule on the left of the quote
- Paragraph body text in Montserrat about the restaurant's Spanish heritage

### 4. Signature Dishes
- Dark background `#111111`
- Section heading: `"Platos Estrella"` in Cormorant
- 3-column responsive card grid
- Each card: dish image via Unsplash CDN URL (circular), dish name, description, price in gold
- **Hover effect:** plate rotates 360° on hover (`transform: rotate(360deg)`, `transition: 0.8s ease`)
- Cards slide up on scroll reveal via `IntersectionObserver`

### 5. Drinks & Bar
- Deep dark background `#0A0A0A`
- Section heading: `"La Barra"` in Cormorant, white
- 3 cocktail cards (horizontal on desktop, vertical stack on mobile)
- Each card has a cocktail image at top
- **Liquid splash animation:** CSS `@keyframes` ripple effect — concentric circles expanding from card center on hover, using `::after` pseudo-element with `border-radius: 50%` and `scale` + `opacity` animation
- Drink name + ingredient list in Montserrat light

### 6. Menu Preview
- White background
- Section heading: `"Nuestra Carta"` in Cormorant dark
- Tab bar: `Tapas | Mains | Postres | Bebidas` — active tab underlined in red
- Each tab reveals a list of items: name left, price right, red dotted line between
- JS tab switching with smooth fade transition

### 7. Reservations
- Dark background `#0F0F0F`
- Centered, max-width 560px
- Heading: `"Haz Tu Reserva"` in Cormorant white
- Form fields: Name, Email, Date, Time, Guests — minimal underline-only input style, white text on dark
- Submit button: gold background, black text, hover → red
- All inputs have `<label>` for accessibility

### 8. Footer
- `#111111` background
- Three columns: Brand (ARDOR + tagline), Navigation links, Contact (address + hours)
- Red horizontal rule at top
- Bottom bar: copyright + social icons (SVG: Instagram, Facebook, TripAdvisor)

---

## Animations Summary

| Animation | Trigger | Duration | CSS Technique |
|-----------|---------|----------|---------------|
| Hero dish spin | Continuous | 8s loop | `@keyframes rotateY` |
| Ember particles | Continuous | 3–6s staggered | `@keyframes float-up` |
| Dish card plate spin | Hover | 0.8s | `transform: rotate(360deg)` |
| Drink ripple splash | Hover | 0.6s | `@keyframes ripple` on `::after` |
| Scroll reveals | IntersectionObserver | 0.6s | `opacity + translateY` |
| Navbar blur | Scroll > 50px | 0.3s | JS classList toggle |
| Tab content switch | Click | 0.3s | `opacity` fade |

All animations wrapped in `@media (prefers-reduced-motion: reduce)` override.

---

## Accessibility

- All images have `alt` text
- Form inputs have `<label for>` associations
- Color contrast: min 4.5:1 for body text
- Keyboard navigable (tab order matches visual order)
- Focus states visible on all interactive elements
- `cursor-pointer` on all clickable elements

---

## File Structure

```
restaurant/
├── index.html          ← entire site
└── docs/
    └── superpowers/
        └── specs/
            └── 2026-05-11-ardor-restaurant-design.md
```
