# FINNO Brand Guide

> Medical insurance agency, Malaysia. Representing Allianz Malaysia exclusively.
> Tagline: *"Simple, sustainable, and stress-free."*

---

## Colors

| Role | Token | Hex |
|------|-------|-----|
| Primary (Navy) | `--finno-500` | `#1A4E94` |
| Primary Dark | `--finno-800` | `#0B1F3A` |
| Accent (Teal) | `--teal-500` | `#00A88F` |
| Surface | `--surface-base` | `#FFFFFF` |
| Surface Subtle | `--surface-subtle` | `#F8FAFC` |
| Body Text | `--text-primary` | `#071527` |
| Secondary Text | `--text-secondary` | `#4B5B6E` |

---

## Typography

- **Font**: Plus Jakarta Sans (Google Fonts)
- **Mono**: JetBrains Mono (code/data only)
- Single-family system — no secondary display face

| Role | Size | Weight |
|------|------|--------|
| Display / Hero | 48–72px | 800 |
| H1 | 40px | 700 |
| H2 | 32px | 700 |
| H3 | 28px | 600 |
| Body | 16px | 400 |
| Label | 14px | 500 |
| Overline | 12px | 600, UPPERCASE, wide tracking |

---

## Spacing & Shape

- **Border radius**: Cards `16px` · Buttons/Inputs `8px` · Pills `9999px` · Modals `24px`
- **Card padding**: 24–32px
- **Section padding**: 64–96px vertical
- **Max content width**: ~1200px centred

---

## Components

**Buttons**
- Primary: solid navy (`#1A4E94`), white text, 8px radius
- CTA / Accent: solid teal (`#00A88F`), white text
- Outline: navy border, navy text, transparent fill
- Hover: one step darker, soft brand-coloured shadow lift

**Cards**
- White bg, 16px radius, soft multi-layer shadow
- Hover: shadow lifts + `translateY(-2px)` · `0.2s ease`
- No coloured borders or left-border accents

**Inputs**
- 1px `#DDE2EA` border, 8px radius
- Focus: border → `#2E67B8` + 3px offset focus ring

---

## Motion

- Minimal — short fade + slide-up on scroll (`opacity` + `translateY(4px)`, ~0.3s)
- Hover transitions: `0.2s ease`
- No bounces, springs, or decorative loops
- Always respect `prefers-reduced-motion`

---

## Voice & Copy

- **Tone**: Warm, direct, reassuring — experienced advisor + trusted friend
- **Casing**: Headlines Title Case · Body sentence case · CTAs Title Case
- **Brand name**: Always **FINNO.** (all caps, period included)
- **Currency**: `RM 150/month`, `RM 2 million` — always prefix RM, add space
- **Emoji**: Never in body or headlines. Sparingly in forms only (♀ ♂ for gender, ✅ for success)
- **Language**: English primary, Mandarin secondary (Chinese-Malaysian audience)
- No vague claims — use real numbers upfront

---

## Iconography

- **Library**: Lucide Icons (2px stroke, 24px grid)
- CDN: `https://unpkg.com/lucide@latest/dist/umd/lucide.min.js`
- Key icons: `shield`, `heart-handshake`, `file-text`, `phone`, `mail`, `chevron-down`, `arrow-right`, `check`
- Never hand-roll SVG icons; never use emoji as icons in UI

---

## Logo

- Text wordmark only: **FINNO.** — set in Plus Jakarta Sans (800), the period is part of the mark. No SVG/image asset needed.
- Navy on light bg · White on dark bg
