---
name: Aura Luxury Design System
colors:
  surface: '#16130b'
  surface-dim: '#16130b'
  surface-bright: '#3d392f'
  surface-container-lowest: '#110e07'
  surface-container-low: '#1f1b13'
  surface-container: '#231f17'
  surface-container-high: '#2d2a21'
  surface-container-highest: '#38342b'
  on-surface: '#eae1d4'
  on-surface-variant: '#d0c5af'
  inverse-surface: '#eae1d4'
  inverse-on-surface: '#343027'
  outline: '#99907c'
  outline-variant: '#4d4635'
  surface-tint: '#e9c349'
  primary: '#f2ca50'
  on-primary: '#3c2f00'
  primary-container: '#d4af37'
  on-primary-container: '#554300'
  inverse-primary: '#735c00'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#4a4949'
  on-secondary-container: '#bab8b7'
  tertiary: '#d1ceca'
  on-tertiary: '#31302d'
  tertiary-container: '#b5b3af'
  on-tertiary-container: '#464542'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe088'
  primary-fixed-dim: '#e9c349'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#574500'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474646'
  tertiary-fixed: '#e5e2dd'
  tertiary-fixed-dim: '#c8c6c2'
  on-tertiary-fixed: '#1c1c19'
  on-tertiary-fixed-variant: '#474743'
  background: '#16130b'
  on-background: '#eae1d4'
  surface-variant: '#38342b'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-desktop: 80px
  margin-mobile: 20px
---

## Brand & Style

This design system is engineered to evoke an atmosphere of exclusive serenity and world-class hospitality. The aesthetic balances the heritage of traditional luxury with the precision of modern high-tech interfaces. 

The primary design movement is **Cinematic Glassmorphism**. It utilizes high-contrast visuals, expansive whitespace, and sophisticated translucent layers to create a sense of depth and immersion. Elements should feel like they are floating over high-resolution, evocative imagery of travel destinations. The interface is not just a utility but a digital concierge—refined, intuitive, and unobtrusive.

## Colors

The palette is anchored by **Deep Charcoal** (#121212) to provide a premium, cinematic foundation. **Rich Gold** (#D4AF37) is used sparingly as a "jewelry" accent for primary calls to action, high-status indicators, and brand flourishes. 

**Soft Ivory** (#F8F5F0) serves as the primary text color on dark backgrounds, offering a warmer, more sophisticated contrast than pure white. Translucent surfaces use varying degrees of opacity to allow background imagery to bleed through, maintaining a connected, atmospheric feel throughout the journey.

## Typography

The typography strategy employs a high-contrast pairing: **Playfair Display** for editorial storytelling and **Inter** for functional clarity. 

- **Display & Headlines:** Use Playfair Display to convey heritage and elegance. For large display sizes, use tighter letter spacing to create a modern, high-fashion look.
- **Body & Interface:** Use Inter for all functional UI elements, property descriptions, and data entry. Its neutral character ensures legibility against complex glass backgrounds.
- **Metadata & Labels:** Use Montserrat in all-caps for labels, price tags, and category markers. The increased tracking (letter spacing) adds a technical, precise feel to the luxury aesthetic.

## Layout & Spacing

This design system follows a **Fluid Grid** model with generous safe areas to maintain a "premium" sense of space. 

- **Desktop:** 12-column grid with 80px side margins. Large sections of the site (hero areas) should break the grid to go full-width, enhancing the cinematic experience.
- **Rhythm:** Use an 8px base unit. Vertical spacing between sections should be aggressive (120px+) to allow the design to "breathe."
- **Mobile:** Transition to a 4-column grid with 20px margins. Elements like hotel cards should utilize horizontal scrolling (carousels) to maximize the impact of high-quality imagery without cluttering the vertical viewport.

## Elevation & Depth

Depth is achieved through **optical layering** rather than traditional heavy shadows.

- **The Backdrop:** The lowest layer is always a high-resolution image or a deep charcoal gradient.
- **Glass Layers:** Components float on "Glass" surfaces. Use a background blur (Backdrop Filter) of 20px to 40px with a low-opacity ivory tint (5-10%).
- **Stroke/Outline:** Every glass container must have a 1px "inner glow" border. Use a top-down linear gradient border (from `rgba(255,255,255,0.2)` to `rgba(255,255,255,0.05)`) to simulate light catching the edge of a pane of glass.
- **Shadows:** Use very soft, large-radius ambient shadows (e.g., `0 20px 50px rgba(0,0,0,0.3)`) to separate active modals from the main glass surface.

## Shapes

The shape language is defined by **smooth, modern roundedness**. 

Avoid sharp 0px corners which feel too aggressive, or pill-shapes which feel too casual. The standard `rounded-md` (0.5rem) is used for inputs and small components. Use `rounded-xl` (1.5rem) for main content cards and imagery containers. This softening of the grid makes the high-contrast environment feel more inviting and sophisticated.

## Components

- **Primary Buttons:** Solid Gold (#D4AF37) with dark charcoal text. No border. On hover, apply a slight brightness increase and a subtle glow shadow.
- **Secondary Buttons:** Ghost style with a 1px ivory border and glass background.
- **Input Fields:** Semi-transparent glass backgrounds with ivory bottom-borders only for a sleek, "architectural" look. Labels stay in Montserrat caps above the field.
- **Property Cards:** Feature edge-to-edge imagery with a glass-morphic overlay at the bottom containing the price and title. Images should have a subtle zoom effect on hover.
- **Chips/Badges:** Use small, Montserrat-caps text inside a highly-blurred glass container with a subtle gold border for "Featured" or "Luxury" statuses.
- **Navigation:** A fixed top bar that transitions from transparent to a heavy glass blur upon scroll. Use thin, elegant icons with 1.5pt stroke weight.