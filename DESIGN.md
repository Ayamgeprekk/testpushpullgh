---
name: Sacred Journey Design System
colors:
  surface: '#fbf8fc'
  surface-dim: '#dbd9dd'
  surface-bright: '#fbf8fc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f6'
  surface-container: '#efedf0'
  surface-container-high: '#e9e7eb'
  surface-container-highest: '#e4e2e5'
  on-surface: '#1b1b1e'
  on-surface-variant: '#44474e'
  inverse-surface: '#303033'
  inverse-on-surface: '#f2f0f3'
  outline: '#75777f'
  outline-variant: '#c5c6cf'
  surface-tint: '#4e5e82'
  primary: '#031636'
  on-primary: '#ffffff'
  primary-container: '#1a2b4c'
  on-primary-container: '#8293ba'
  inverse-primary: '#b6c6f0'
  secondary: '#775a19'
  on-secondary: '#ffffff'
  secondary-container: '#fed488'
  on-secondary-container: '#785a1a'
  tertiary: '#241300'
  on-tertiary: '#ffffff'
  tertiary-container: '#3f2600'
  on-tertiary-container: '#b28c5b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#b6c6f0'
  on-primary-fixed: '#071b3b'
  on-primary-fixed-variant: '#364669'
  secondary-fixed: '#ffdea5'
  secondary-fixed-dim: '#e9c176'
  on-secondary-fixed: '#261900'
  on-secondary-fixed-variant: '#5d4201'
  tertiary-fixed: '#ffddb5'
  tertiary-fixed-dim: '#eabf8a'
  on-tertiary-fixed: '#2a1800'
  on-tertiary-fixed-variant: '#5e4117'
  background: '#fbf8fc'
  on-background: '#1b1b1e'
  surface-variant: '#e4e2e5'
typography:
  display-lg:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  display-md:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Public Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Public Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-bold:
    fontFamily: Public Sans
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.02em
  caption:
    fontFamily: Public Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  container-margin: 20px
  gutter: 16px
---

## Brand & Style
The brand personality is rooted in serenity, reliability, and spiritual dignity. As a platform for Umrah travel, the design system must bridge the gap between a high-end travel agency and a spiritual companion. The UI evokes an emotional response of peace and assurance, ensuring users feel guided rather than overwhelmed.

The chosen style is **Corporate / Modern** with a focus on high-clarity minimalism. It prioritizes legibility for a multi-generational demographic, particularly older users who require high-contrast interfaces and intuitive navigation. Visual complexity is reduced in favor of structured information architecture, clean lines, and a mobile-first orientation that mimics the ease of a physical concierge service.

## Colors
The palette is designed to instill confidence and reverence.
- **Deep Navy Blue (Primary):** Used for headers, primary actions, and brand elements to signify authority and trust.
- **Gold (Accent):** Reserved for highlighting premium features, active states, and call-to-action buttons, symbolizing the sacred nature of the journey.
- **Beige/Light Cream (Background):** A warm neutral used for the canvas to reduce eye strain compared to pure white, creating a more welcoming atmosphere.
- **High Contrast:** All text elements adhere to WCAG 2.1 AA standards. Primary text is near-black against the cream background to ensure maximum readability for senior pilgrims.

## Typography
This design system utilizes **Manrope** for headlines to provide a modern, structural feel, and **Public Sans** for body copy due to its exceptional legibility and institutional clarity. 

The type scale is intentionally generous. The base body size starts at 16px to accommodate users with varying visual acuity. Paragraphs use a relaxed line height (1.6) to prevent text crowding, making long itineraries or instructional guides easier to consume on mobile devices.

## Layout & Spacing
The layout follows a **Fluid Grid** model optimized for mobile-first consumption. On mobile devices, the system utilizes a 4-column grid with 20px outer margins. On desktop, this expands to a 12-column centered container.

Spacing follows an 8px rhythmic scale. Generous vertical breathing room (padding) is applied between sections to separate travel packages and booking steps, reducing cognitive load. "Tap targets" for all interactive elements are a minimum of 48x48px to ensure ease of use for older pilgrims or those on the move.

## Elevation & Depth
Depth is communicated through **Tonal Layers** and **Ambient Shadows**. 

- **Level 0 (Base):** Light Cream background.
- **Level 1 (Cards/Surface):** Pure White surfaces with a very soft, diffused shadow (0px 4px 12px, 5% opacity Navy).
- **Level 2 (Active/Floating):** Used for navigation bars and sticky "Book Now" footers, utilizing a slightly more pronounced shadow (0px 8px 24px, 10% opacity Navy).

Avoid heavy blurs or complex gradients. The goal is to make the interactive layers feel physically distinct and "lifted" from the background without creating visual noise.

## Shapes
The design system employs **Rounded (Level 2)** geometry. Standard components like input fields and small buttons use a 0.5rem (8px) corner radius. Larger containers, such as travel package cards and modal sheets, use a 1rem (16px) radius. This balance maintains a professional appearance while feeling approachable and modern, avoiding the clinical feel of sharp corners.

## Components
- **Buttons:** Primary buttons are Solid Navy with White text. Secondary buttons use a Gold border with Gold text. All buttons feature a subtle height increase for touch accessibility.
- **Cards:** Travel package cards use a White surface, 1px light beige border, and soft elevation. High-contrast labels (Gold) are used for pricing.
- **Inputs:** Form fields for pilgrim details utilize a White background with a 1px Navy border (focused) or Grey border (inactive). Labels are always visible above the field (no floating labels) to aid users with memory/cognitive load.
- **Chips:** Used for filtering "Package Type" (Economy, Premium) or "Proximity to Haram." They feature a simple background fill change when selected.
- **Progress Steppers:** A clean, horizontal or vertical line with numbered circles, used for the multi-step booking and visa application process.
- **Iconography:** Use thick-stroke (2px) linear icons. Avoid filled icons unless indicating an active state. Icons must always be accompanied by text labels for clarity.