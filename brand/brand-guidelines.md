# Softdrive Brand Guidelines

**Version:** 1.0
**Last Updated:** 2026-04-12
**Source of Truth:** softdrive.co production CSS (`softdrive-2-0---2024.webflow.shared.ce1b0f76e.min.css`)

---

## Table of Contents

1. [Brand Overview](#brand-overview)
2. [Logo](#logo)
3. [Typography](#typography)
4. [Color System](#color-system)
5. [Gradients](#gradients)
6. [Buttons](#buttons)
7. [Cards](#cards)
8. [Navigation](#navigation)
9. [Layout and Spacing](#layout-and-spacing)
10. [Landing Page Variants](#landing-page-variants)
11. [Platform and Technical Notes](#platform-and-technical-notes)

---

## Brand Overview

Softdrive is a B2B SaaS platform. The visual identity follows a **light theme** with a clean, professional aesthetic built on white and light gray backgrounds, blue-dominant accent colors, and modern sans-serif typography. The overall feel is trustworthy, technical, and enterprise-ready without being cold or sterile.

**Core principles:**
- Clean whitespace and structured layouts
- Blue tonal palette conveying trust and technology
- Readable, well-spaced typography
- Subtle shadows and borders rather than heavy visual treatments

---

## Logo

- **Format:** "softdrive" text mark (lowercase)
- **Primary color:** `#124E66` (Ink Blue) on light backgrounds
- **Reverse color:** `#FFFFFF` on dark backgrounds
- **Clear space:** Maintain adequate whitespace around the logo at all times
- **Usage:** The logo appears in the sticky navigation header and footer

---

## Typography

### Font Families

| Role | Font Family | Source |
|------|------------|--------|
| **Primary / Body** | Open Sans | Google Fonts API |
| **Secondary / Headings** | DM Sans | Google Fonts API |

### Available Weights

**Open Sans** (body text, UI elements, paragraphs):

| Weight | CSS Value | Usage |
|--------|-----------|-------|
| Light | 300 | Large body text, subtle labels |
| Regular | 400 | Default body copy |
| Semi-Bold | 600 | Emphasized body text, subheadings |
| Bold | 700 | Strong emphasis, button labels |
| Extra-Bold | 800 | Display elements, hero stats |

**DM Sans** (headings, display text):

| Weight | CSS Value | Usage |
|--------|-----------|-------|
| Light | 300 | Large display headings |
| Regular | 400 | General headings |
| Medium | 500 | Section headings |
| Semi-Bold | 600 | Feature titles |
| Bold | 700 | Primary headings, H1/H2 |

### CSS Implementation

```css
/* Body text */
font-family: 'Open Sans', sans-serif;
font-weight: 400;

/* Headings */
font-family: 'DM Sans', sans-serif;
font-weight: 700;
```

### Google Fonts Import

```html
<link href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@300;400;600;700;800&family=DM+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

---

## Color System

All colors are defined as CSS custom properties on `:root`. Use the variable names in all custom CSS to ensure consistency.

### Primary Brand Colors

| Token | Variable | Hex | Usage |
|-------|----------|-----|-------|
| Ink Blue | `--ink-blue` | `#124E66` | Primary brand color -- headings, logo, dark accents |
| Ink Blue Light | `--ink-blue-light` | `#176382` | Hover states on ink-blue elements |
| Primary Blue | `--primary-blue` | `#2563EB` | CTAs, links, interactive elements |
| Primary Blue Hover | `--primary-blue-hover` / `--systemflow-lite--primary--70` | `#1D39C4` | CTA hover state |

### Text Colors

| Token | Variable | Hex | Usage |
|-------|----------|-----|-------|
| Pageant Blue | `--pageant-blue` | `#1E2D43` | Body text, dark backgrounds |
| Winter Blue Dark | `--winter-blue-dark` | `#6F919F` | Tertiary text |
| Winter Blue | `--winter-blue` | `#8FA9B4` | Secondary text, accents |
| Neutral 80 | `--neutral-80` / `--systemflow-lite--neutral--80` | `#636B75` | Muted text |
| Neutral 70 | `--neutral-70` / `--systemflow-lite--neutral--70` | `#838D95` | Placeholder text, disabled states |

### Background and Surface Colors

| Token | Variable | Hex | Usage |
|-------|----------|-----|-------|
| White | `--white` | `#FFFFFF` | Primary background, card fills |
| Background | `--background` | `#F1F1F1` | Page background |
| Neutral 20 | `--neutral-20` / `--systemflow-lite--neutral--20` | `#F3F8FA` | Card and surface backgrounds |
| Neutral 10 | `--neutral-10` / `--systemflow-lite--neutral--10` | `#FFFFFF` | Lightest surface |
| Alpha Blue | `--alpha-blue` | `#EBEEF5` | Light card backgrounds, tinted surfaces |
| Primary 20 | `--primary-20` / `--systemflow-lite--primary--20` | `#E5EEFF` | Light blue tint, selected states |
| Primary 10 | `--primary-10` / `--systemflow-lite--primary--10` | `transparent` | Transparent primary layer |

### Border and Divider Colors

| Token | Variable | Hex | Usage |
|-------|----------|-----|-------|
| Bit of Blue | `--bit-of-blue` | `#E9ECED` | Light borders, dividers |
| Neutral 40 | `--neutral-40` / `--systemflow-lite--neutral--40` | `#DDE1E6` | Standard borders |
| Winter Blue Light | `--winter-blue-light` / `--winter-blue-lighter` | `#CBD7DC` | Subtle accents, secondary borders |

### Blacks and Darks

| Token | Variable | Hex | Usage |
|-------|----------|-----|-------|
| Black | `--black` | `#0E0F11` | True dark, high-contrast text |
| Neutral 100 | `--neutral-100` / `--systemflow-lite--neutral--100` | `#0E0F11` | Equivalent to black |
| Neutral 90 | `--neutral-90` / `--systemflow-lite--neutral--90` | `#1E2024` | Near-black, dark headers |

### CSS Custom Properties Block

```css
:root {
  /* Primary Brand */
  --ink-blue: #124E66;
  --ink-blue-light: #176382;
  --primary-blue: #2563EB;
  --primary-blue-hover: #1D39C4;

  /* Text */
  --pageant-blue: #1E2D43;
  --winter-blue: #8FA9B4;
  --winter-blue-light: #CBD7DC;
  --winter-blue-lighter: #CBD7DC;
  --winter-blue-dark: #6F919F;

  /* Backgrounds & Surfaces */
  --white: #FFFFFF;
  --black: #0E0F11;
  --background: #F1F1F1;
  --alpha-blue: #EBEEF5;
  --bit-of-blue: #E9ECED;

  /* Neutral Scale (Systemflow Lite) */
  --neutral-10: #FFFFFF;
  --neutral-20: #F3F8FA;
  --neutral-40: #DDE1E6;
  --neutral-70: #838D95;
  --neutral-80: #636B75;
  --neutral-90: #1E2024;
  --neutral-100: #0E0F11;

  /* Primary Scale (Systemflow Lite) */
  --primary-10: transparent;
  --primary-20: #E5EEFF;
  --primary-70: #1D39C4;

  /* Aliases */
  --systemflow-lite--neutral--10: var(--neutral-10);
  --systemflow-lite--neutral--20: var(--neutral-20);
  --systemflow-lite--neutral--40: var(--neutral-40);
  --systemflow-lite--neutral--70: var(--neutral-70);
  --systemflow-lite--neutral--80: var(--neutral-80);
  --systemflow-lite--neutral--90: var(--neutral-90);
  --systemflow-lite--neutral--100: var(--neutral-100);
  --systemflow-lite--primary--10: var(--primary-10);
  --systemflow-lite--primary--20: var(--primary-20);
  --systemflow-lite--primary--70: var(--primary-70);
}
```

---

## Gradients

### Subtle Blue Fade

```css
background: linear-gradient(#fff0, #2d40ea1a);
```
Used for section backgrounds to add a subtle tinted depth. Transitions from fully transparent to a very faint blue.

### Warm to Transparent

```css
background: linear-gradient(90deg, #f7f4ef, #0e0c1500);
```
Horizontal gradient from a warm off-white to transparent. Used for decorative overlays.

### White Fade

```css
background: linear-gradient(to bottom, var(--white), ...);
```
Top-to-bottom white fade used for content section transitions.

---

## Buttons

### Primary CTA Button

The main call-to-action button used across the site (e.g., "Book Demo", "Start Free Trial").

```css
.btn-primary {
  background-color: var(--primary-blue);    /* #2563EB */
  color: #FFFFFF;
  border: none;
  border-radius: 8px;                       /* 8-10px on the main site */
  font-family: 'Open Sans', sans-serif;
  font-weight: 700;
  padding: 12px 24px;
  cursor: pointer;
  transition: background-color 0.2s ease, box-shadow 0.2s ease;
  box-shadow: 0 4px 16px rgba(37, 99, 235, 0.25);
}

.btn-primary:hover {
  background-color: var(--primary-blue-hover); /* #1D39C4 */
}
```

### Button Sizing Reference

| Context | Padding | Border-Radius | Font Size |
|---------|---------|---------------|-----------|
| Main site CTA | `12px 24px` | `8-10px` | Inherited |
| Landing page CTA | `14px 32px` (desktop), `10px 20px` (mobile) | `32px` (pill shape) | Inherited |
| Header CTA | `10px 20px` (desktop), `8px 16px` (mobile) | `8px` (site) / `32px` (landing) | Inherited |

---

## Cards

### Standard Card

```css
.card {
  background: var(--white);
  border: 1px solid var(--neutral-40);       /* #DDE1E6 */
  border-radius: 12px;                       /* 12-16px range */
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
  transition: box-shadow 0.2s ease;
}

.card:hover {
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
}
```

### Featured / Highlighted Card

```css
.card-featured {
  background: linear-gradient(to bottom, #EFF6FF, #FFFFFF);
  border: 2px solid var(--primary-blue);     /* #2563EB */
  border-radius: 12px;
}
```

### Card Content Guidelines

- Use adequate internal padding (16-24px)
- Headings inside cards use DM Sans semi-bold or bold
- Body text inside cards uses Open Sans regular at neutral-80 or pageant-blue
- Icons or illustrations should be sized consistently across card groups

---

## Navigation

### Sticky Header

The site uses a sticky header that remains fixed at the top of the viewport with a blurred backdrop.

```css
.header {
  position: sticky;
  top: 0;
  z-index: 9999;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}
```

### Navigation Structure

| Element | Content |
|---------|---------|
| Logo | "softdrive" text mark in ink-blue |
| Menu Items | Platform, Solutions, Resources, Support, Company |
| CTA | "Book Demo" button in primary-blue |

### Menu Styling

- Font: Open Sans, weight 600
- Color: `--pageant-blue` (`#1E2D43`)
- Hover: `--primary-blue` (`#2563EB`) or `--ink-blue-light` (`#176382`)

---

## Layout and Spacing

### General Principles

- Maximum content width: constrained to a centered container (typically 1200-1440px)
- Section padding: generous vertical padding between page sections (80-120px desktop, 48-64px mobile)
- Content uses a responsive grid that collapses to single-column on mobile
- Whitespace is a core design element -- do not crowd sections

### Responsive Breakpoints

| Breakpoint | Target |
|------------|--------|
| `>1440px` | Large desktop |
| `1024-1440px` | Desktop |
| `768-1023px` | Tablet |
| `480-767px` | Mobile |
| `<480px` | Small phone |

### Mobile Responsive Rules

- Multi-column layouts collapse to single column below 768px
- CTA button groups stack vertically with `flex-direction: column`
- Images scale with `max-width: 100%; height: auto;`
- Font sizes reduce proportionally
- `body { overflow-x: hidden; }` to prevent horizontal scroll
- Tables use `min-width` with `overflow-x: auto` on their container for horizontal scroll

### Image Optimization

- Format: `.webp` for all raster images
- CDN: `cdn.prod.website-files.com`
- Always include `width` and `height` attributes for layout stability
- Use responsive `srcset` where possible

---

## Landing Page Variants

Landing pages (e.g., HubSpot-hosted pages, campaign-specific pages) may use a slightly different design language from the main site. These variations are intentional and should be treated as a distinct "campaign" sub-brand.

### Landing Page Color Overrides

| Token | Value | Usage |
|-------|-------|-------|
| Primary Gradient | `linear-gradient(90.37deg, #3963E7 8.45%, #543CE8 98.1%)` | Hero backgrounds, primary CTAs |
| Accent Coral/Red | `#F05C61` | Secondary CTAs ("Book a Call"), attention-drawing elements |

### Landing Page Button Style

```css
/* Primary CTA (landing page) */
.lp-btn-primary {
  background: linear-gradient(90.37deg, #3963E7 8.45%, #543CE8 98.1%);
  color: #FFFFFF;
  border: none;
  border-radius: 32px;          /* Pill shape */
  font-weight: 700;
  padding: 14px 32px;           /* Desktop */
}

/* Secondary CTA (landing page) */
.lp-btn-secondary {
  background: transparent;
  color: #F05C61;
  border: 2px solid #F05C61;
  border-radius: 32px;          /* Pill shape */
  font-weight: 700;
  padding: 14px 32px;           /* Desktop */
}

/* Mobile sizing */
@media (max-width: 768px) {
  .lp-btn-primary,
  .lp-btn-secondary {
    padding: 10px 20px;
  }
}

@media (max-width: 480px) {
  .lp-btn-primary,
  .lp-btn-secondary {
    padding: 8px 16px;
  }
}
```

### Landing Page Header

- Custom sticky header with `position: fixed; top: 0; z-index: 99999;`
- White background with shadow: `0 2px 16px rgba(0, 0, 0, 0.08)`
- Logo height: 38px desktop, 32px fallback
- Body padding-top must match header height (80px desktop, 60px mobile) to prevent content overlap
- At 768px and below, hide the secondary "Book a Call" outline button; keep only "Start Free Trial"

---

## Platform and Technical Notes

### Build Platform

- **CMS/Builder:** Webflow
- **CSS file:** `softdrive-2-0---2024.webflow.shared.ce1b0f76e.min.css`
- **CDN:** `cdn.prod.website-files.com`
- **Image format:** `.webp` optimized

### Theme

- **Light theme only** -- white and light gray backgrounds throughout
- No dark mode variant currently defined
- The color system supports a dark theme if needed via the neutral scale, but it is not active

### Design System Reference

The CSS includes a `systemflow-lite` token namespace (e.g., `--systemflow-lite--neutral--80`), which maps to the main neutral and primary scales. These are aliases and resolve to the same values listed in this document.

### Specificity Notes for Custom Injections

When injecting custom CSS into Webflow or HubSpot-hosted pages:
- Use `!important` liberally as template styles often have high specificity
- Prefer CSS custom properties where available for maintainability
- Test across desktop (1440px+), tablet (768px), and mobile (480px) breakpoints
- HubSpot editor mobile preview renders at 477px width

---

## Quick Reference: Most-Used Tokens

For rapid development, these are the tokens you will reach for most often:

```css
/* Text */
color: var(--pageant-blue);        /* #1E2D43 - primary body text */
color: var(--neutral-80);          /* #636B75 - muted/secondary text */
color: var(--ink-blue);            /* #124E66 - headings, emphasis */

/* Backgrounds */
background: var(--white);          /* #FFFFFF - cards, sections */
background: var(--background);     /* #F1F1F1 - page background */
background: var(--neutral-20);     /* #F3F8FA - subtle surface tint */

/* Interactive */
background: var(--primary-blue);   /* #2563EB - buttons, links */
background: var(--primary-blue-hover); /* #1D39C4 - hover state */

/* Borders */
border-color: var(--neutral-40);   /* #DDE1E6 - standard borders */
border-color: var(--bit-of-blue);  /* #E9ECED - light dividers */

/* Fonts */
font-family: 'DM Sans', sans-serif;    /* Headings */
font-family: 'Open Sans', sans-serif;  /* Body */
```
