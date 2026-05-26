---
name: Vinum & Parchment
colors:
  surface: '#fef9f0'
  surface-dim: '#ded9d1'
  surface-bright: '#fef9f0'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f8f3ea'
  surface-container: '#f2ede4'
  surface-container-high: '#ece8df'
  surface-container-highest: '#e7e2d9'
  on-surface: '#1d1c16'
  on-surface-variant: '#544341'
  inverse-surface: '#32302a'
  inverse-on-surface: '#f5f0e7'
  outline: '#877271'
  outline-variant: '#dac1bf'
  surface-tint: '#954644'
  primary: '#410609'
  on-primary: '#ffffff'
  primary-container: '#5e1c1c'
  on-primary-container: '#df817d'
  inverse-primary: '#ffb3af'
  secondary: '#7c5730'
  on-secondary: '#ffffff'
  secondary-container: '#fdcb9b'
  on-secondary-container: '#79542d'
  tertiary: '#735c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#cba72f'
  on-tertiary-container: '#4e3d00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad7'
  primary-fixed-dim: '#ffb3af'
  on-primary-fixed: '#3e0407'
  on-primary-fixed-variant: '#782f2e'
  secondary-fixed: '#ffdcbd'
  secondary-fixed-dim: '#eebd8e'
  on-secondary-fixed: '#2c1600'
  on-secondary-fixed-variant: '#61401b'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#fef9f0'
  on-background: '#1d1c16'
  surface-variant: '#e7e2d9'
typography:
  display-lg:
    fontFamily: EB Garamond
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: EB Garamond
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: EB Garamond
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
  headline-sm:
    fontFamily: EB Garamond
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  caption:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style
The brand personality is rooted in the intersection of rural craftsmanship and medieval scholarly tradition. It evokes the atmosphere of an ancient cellar or a dimly lit scriptorium—intellectual yet grounded, sophisticated yet rustic. The target audience values heritage, artisanal quality, and the slow passage of time.

The design style is **Tactile Minimalism**. It utilizes heavy whitespace and high-quality typography while incorporating organic textures and physical metaphors. The UI should feel like handled vellum; it is not "dirty," but "weathered." Surfaces should appear as layered materials rather than digital pixels, fostering an emotional response of quiet authority and tactile comfort.

## Colors
The palette is dominated by the "Vinum" red, used sparingly for primary actions and critical emphasis to maintain its potency. The background strategy avoids pure white, opting instead for a hierarchy of "Parchment" and "Bone" to define different functional areas.

- **Primary (Wine Red):** Reserved for core branding, primary buttons, and active states.
- **Secondary (Burnt Sienna):** Used for supporting decorative elements and warm accents.
- **Tertiary (Muted Gold):** Reserved for high-value highlights, icons, or "premium" indicators.
- **Neutrals:** A range of warm, desaturated earthy tones used for borders, subtle backgrounds, and secondary text to ensure the interface feels organic rather than clinical.

## Typography
This design system employs a dual-font strategy to balance heritage with modern legibility. 

**EB Garamond** is the voice of the brand. It is used for all display and headline roles. Its classical proportions and elegant serifs provide the "Parchment" character. Use optical sizing where available to maintain stroke integrity at large scales.

**Manrope** serves as the functional workhorse. It is used for all body text, UI labels, and data entry. Its geometric clarity contrasts with the serif headers, ensuring the interface remains highly readable and feels efficient. 

Text color for body content should never be pure black; use a deep charcoal-brown to maintain the organic warmth of the palette.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop to mimic the structured margins of a manuscript. On mobile, it transitions to a fluid model with generous safe areas.

- **Desktop:** 12-column grid, 1280px max width, centered.
- **Spacing Rhythm:** Based on an 8px base unit. Use larger "breathable" gaps (48px+) between major sections to emphasize the minimalist, premium feel.
- **Margins:** Intentional asymmetry can be used in editorial layouts to reflect the hand-bound nature of old books, but functional UI components must remain strictly aligned to the 8px grid.

## Elevation & Depth
Depth is achieved through **Tonal Layering** and **Ambient Shadows** rather than traditional drop shadows. 

1.  **Base Layer:** `surface_parchment` (#F9F5EF).
2.  **Raised Layer (Cards/Modals):** `surface_bone` (#E8E0D1) with a very soft, multi-layered shadow tinted with primary wine red at 5% opacity. This creates a "weighted" feel as if the element is thick vellum resting on a table.
3.  **InsetLayouts:** Use subtle 1px internal borders in `border_weathered` (#D1C7B7) to define input fields or recessed areas, avoiding heavy inner shadows.

Shadows should be "heavy" but "faint"—large blur radii with very low alpha to simulate natural, diffused room light.

## Shapes
The shape language is **Soft (Level 1)**. Elements feature a 0.25rem (4px) base radius. This mimics the slightly softened corners of aged paper and hand-carved wood. 

Avoid perfectly circular "pill" shapes for buttons unless they are icon-only; instead, use the soft-square approach to maintain a sense of architectural stability. Large containers like cards may use `rounded-lg` (8px) to emphasize their physical presence.

## Components

- **Buttons:** Primary buttons use the Wine Red (#5E1C1C) background with Parchment text. Secondary buttons use a `border_weathered` outline with Sienna text. Use a slight "pressed" state that shifts the background color to a deeper, more saturated wine.
- **Cards:** Cards should have a `surface_bone` background and a 1px border that is one shade darker than the background. No sharp shadows; use a subtle bottom-heavy ambient glow.
- **Input Fields:** Use a slightly recessed look with a `surface_parchment` fill and a `border_weathered` bottom-only or full stroke. Focus states should switch the border to Muted Gold.
- **Chips & Tags:** Small, rectangular shapes with `rounded-sm` corners. Use Sienna for "active" tags and Bone for "inactive" tags.
- **Lists:** Separate list items with a fine 1px horizontal rule in `border_weathered`. Increase vertical padding to ensure a scholarly, unhurried reading experience.
- **Specialty Component - "The Seal":** A circular floating action button or decorative element that uses the Muted Gold or Wine Red color with a subtle letterpress effect, mimicking a wax seal.