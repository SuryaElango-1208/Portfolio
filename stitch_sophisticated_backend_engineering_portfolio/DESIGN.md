---
name: Obsidian Engineering
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c4c7c8'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c6c6c7'
  primary: '#ffffff'
  on-primary: '#2f3131'
  primary-container: '#e2e2e2'
  on-primary-container: '#636565'
  inverse-primary: '#5d5f5f'
  secondary: '#d0bcff'
  on-secondary: '#3c0091'
  secondary-container: '#571bc1'
  on-secondary-container: '#c4abff'
  tertiary: '#ffffff'
  on-tertiary: '#313030'
  tertiary-container: '#e5e2e1'
  on-tertiary-container: '#656464'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c7'
  on-primary-fixed: '#1a1c1c'
  on-primary-fixed-variant: '#454747'
  secondary-fixed: '#e9ddff'
  secondary-fixed-dim: '#d0bcff'
  on-secondary-fixed: '#23005c'
  on-secondary-fixed-variant: '#5516be'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display:
    fontFamily: Geist
    fontSize: 72px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  code:
    fontFamily: Space Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-caps:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1200px
  gutter: 24px
  margin-mobile: 20px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-gap: 120px
---

## Brand & Style

This design system is engineered for a high-end software developer portfolio, prioritizing technical precision, editorial clarity, and a "developer-premium" aesthetic. It draws inspiration from industry leaders like Vercel and Linear, focusing on the beauty of code and the structure of information.

The style is **Minimalist-Glassmorphic**. It utilizes a "dark-mode first" philosophy where depth is not created by heavy shadows, but through layered luminescence, subtle borders, and varying levels of background transparency. The emotional response should be one of quiet confidence, extreme technical competence, and meticulous attention to detail.

- **Minimalism:** Aggressive use of whitespace to let technical content breathe.
- **Glassmorphism:** Used sparingly for navigational elements and overlays to maintain context.
- **Precision:** Sharp, 1px borders and high-contrast typography evoke the feel of a premium IDE.

## Colors

The palette is rooted in a deep obsidian monochromatic scale to ensure the developer's work remains the focal point. 

- **Background (#0a0a0a):** A true deep black to provide infinite depth and high contrast for text.
- **Surface (#161616):** Used for cards and secondary containers to create subtle elevation.
- **Primary (#ffffff):** White is used as the functional primary color for maximum legibility and impact.
- **Accent (#8b5cf6):** A refined violet used exclusively for interactive highlights, code syntax, and success states.
- **Borders (#262626):** A consistent slate-grey for defining structure without visual noise.

## Typography

This design system utilizes **Geist** for its systematic, Swiss-inspired precision. The type hierarchy relies on significant scale contrasts and tight tracking for headlines to create an editorial feel.

- **Headlines:** Feature negative letter-spacing and heavy weights to appear "locked" and intentional.
- **Body:** Optimized for long-form reading with generous line-height (1.6).
- **Technical Accents:** **Space Mono** is introduced for labels, snippets, and data points to reinforce the developer narrative.
- **Responsive Scaling:** Large display type should scale down by roughly 40% on mobile devices to maintain readability while preserving the "bold" impact.

## Layout & Spacing

The layout philosophy follows a **Fixed-Fluid Hybrid**. On desktop, content is centered within a 1200px container to ensure optimal line lengths. On smaller screens, the layout becomes fluid with a 20px safety margin.

- **The 8px Grid:** All spacing (padding, margins, gaps) must be a multiple of 8px to maintain mathematical harmony.
- **Section Gaps:** Large vertical gaps (120px+) are encouraged between major sections to define a clear narrative flow.
- **Grid System:** Use a 12-column grid for desktop. Project cards should typically span 6 columns (2-up) or 4 columns (3-up) to maintain structural integrity.

## Elevation & Depth

In this dark-themed design system, elevation is achieved through **Luminance and Translucency** rather than traditional drop shadows.

- **Level 0 (Background):** #0a0a0a. The foundation.
- **Level 1 (Surface):** #161616 with a 1px solid border (#262626). Used for primary cards.
- **Level 2 (Overlay/Nav):** Background blur (20px) with 70% opacity #161616. Used for sticky headers and modals.
- **Micro-Glows:** For high-priority cards, apply a 1px "inner-glow" border (white at 10% opacity) on the top and left edges to simulate a physical light source.
- **Mesh Gradients:** Use extremely subtle, large-scale radial gradients (e.g., #8b5cf6 at 5% opacity) deep in the background to prevent the UI from feeling "flat" or "dead."

## Shapes

The shape language is "Soft-Technical." Corners are kept tight to maintain a professional, architectural feel.

- **Standard Elements:** 4px (0.25rem) radius for buttons and small inputs.
- **Containers:** 8px (0.5rem) radius for cards and larger modules.
- **Interaction:** State changes should be handled via smooth CSS transitions (200ms ease-out). On hover, cards may scale slightly (1.02x) to indicate interactivity.

## Components

### Buttons
- **Primary:** Solid white background, black text. No border. Sharp 4px corners.
- **Secondary:** Ghost style. Transparent background, 1px border (#262626). Text is white.
- **Hover State:** Primary buttons should shift to 90% opacity. Secondary buttons should fill with #161616.

### Cards
- **Construction:** Surface background (#161616), 1px border (#262626).
- **Header:** Use `label-caps` for metadata or categories within the card.
- **Feature:** For highlighted projects, add a subtle violet (#8b5cf6) top-border (2px).

### Input Fields
- **Style:** Background #0a0a0a, 1px border #262626. 
- **Focus State:** Border color changes to #ffffff. Transition the border color over 150ms.

### Chips & Tags
- **Style:** Small, using `code` typography. Background #161616 with a 1px border. 
- **Icons:** Use thin-stroke (1.5px) icons to match the Geist font weight.

### Navigation
- **Header:** Sticky position, backdrop-filter: blur(12px). Bottom border 1px #262626.
- **Links:** Muted text color (#a1a1aa), transitioning to white on hover.