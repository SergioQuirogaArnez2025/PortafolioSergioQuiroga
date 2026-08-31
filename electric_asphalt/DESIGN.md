---
name: Electric Asphalt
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
  on-surface-variant: '#c4c9ac'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8e9379'
  outline-variant: '#444933'
  surface-tint: '#abd600'
  primary: '#ffffff'
  on-primary: '#283500'
  primary-container: '#c3f400'
  on-primary-container: '#556d00'
  inverse-primary: '#506600'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#ffffff'
  on-tertiary: '#2f3131'
  tertiary-container: '#e2e2e2'
  on-tertiary-container: '#636565'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#c3f400'
  primary-fixed-dim: '#abd600'
  on-primary-fixed: '#161e00'
  on-primary-fixed-variant: '#3c4d00'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Anton
    fontSize: 80px
    fontWeight: '400'
    lineHeight: 80px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Anton
    fontSize: 48px
    fontWeight: '400'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Anton
    fontSize: 40px
    fontWeight: '400'
    lineHeight: 44px
  headline-md:
    fontFamily: Archivo Narrow
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 28px
  body-lg:
    fontFamily: Archivo Narrow
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 26px
  body-md:
    fontFamily: Archivo Narrow
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
spacing:
  unit: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  stack-sm: 8px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

This design system is built for an urban, high-energy audience influenced by streetwear culture, music, and underground fashion. The brand personality is unapologetic, raw, and kinetic. It avoids corporate softness in favor of high-contrast tension and rhythmic layout.

The visual style is a fusion of **High-Contrast Bold** and **Brutalism**, refined for modern digital interfaces. It utilizes heavy strokes, massive display typography, and a deliberate "ink-trapped" aesthetic. To add depth to the digital canvas, subtle film grain and concrete textures are applied to background layers, preventing the deep blacks from feeling flat and sterile.

## Colors

The palette is strictly high-contrast to ensure maximum impact and legibility in "street" environments.

- **Primary (Electric Volt):** A vibrating yellow-green (#CCFF00) used exclusively for calls to action, active states, and critical highlights.
- **Neutral (Deep Carbon):** The foundation of the UI is #0A0A0A (Near Black), providing a void-like backdrop that makes the accent color pop.
- **Secondary (Concrete):** Dark grays (#1A1A1A) used for surface containers to create subtle separation.
- **White (Pure):** Reserved for primary body text and high-level headings to maintain a crisp, clean edge against the dark background.

## Typography

The typography strategy relies on the tension between the massive, condensed weight of **Anton** and the utilitarian, efficient structure of **Archivo Narrow**.

- **Display & Headlines:** Use Anton in all-caps. Tight leading (1:1 ratio) is required for large display text to create a "block" effect.
- **Body Text:** Archivo Narrow provides a contemporary, slightly technical feel that echoes urban signage and wayfinding.
- **Metadata/Labels:** JetBrains Mono is used for technical details, timestamps, and secondary labels to reinforce the "industrial/street" aesthetic.

## Layout & Spacing

The layout follows a **Fluid Grid** with aggressive outer margins to create a focused vertical strip of content, reminiscent of a printed lookbook.

- **Desktop:** 12-column grid with wide 64px margins. Content should feel "airy" despite the heavy typography.
- **Mobile:** 4-column grid with 16px margins. 
- **Rhythm:** Use a 4px baseline grid. Spacing between sections should be exaggerated (stack-lg) to allow the bold elements room to breathe.
- **Asymmetry:** Occasionally break the grid with "overlapping" elements (e.g., a display heading bleeding into the margin) to enhance the dynamic, streetwear feel.

## Elevation & Depth

This design system avoids traditional soft shadows and skeuomorphism. Depth is achieved through:

- **Flat Layering:** Surfaces are distinguished by color shifts (e.g., #0A0A0A to #1A1A1A).
- **Hard Shadows:** If a shadow is required for depth, use a 100% opacity "drop" shadow with 0 blur, offset by 4px or 8px, using the primary color or pure white.
- **Film Grain Overlay:** A global, low-opacity (2-3%) grain texture is applied to the entire viewport to give the UI a tactile, physical "print" quality.
- **High-Contrast Borders:** Use 1px or 2px solid borders in White or the Primary color to define interactive zones instead of using elevation.

## Shapes

The shape language is strictly **Sharp**. 

Rounded corners are avoided to maintain an aggressive, industrial tone. All buttons, input fields, cards, and containers must use 90-degree angles. This consistency reinforces the architectural and "street" nature of the design system.

## Components

- **Buttons:** Rectangular with no radius. Primary buttons use the Electric Volt background with black text. Secondary buttons use a white 2px border with transparent background and white text. 
- **Inputs:** Bottom-border only or full 1px white border. Placeholder text should be in JetBrains Mono at 50% opacity.
- **Chips/Tags:** Small, sharp rectangles. Use JetBrains Mono for the label. Active tags should invert (Primary color background).
- **Cards:** No shadows. Use a 1px border (#1A1A1A) and a subtle increase in background brightness. Headers within cards should be all-caps Archivo Narrow Bold.
- **Lists:** Separated by 1px solid lines. Hover states should trigger a full-row background fill of the Primary color with text inverting to black.
- **Navigation:** Use heavy display type for top-level links. Active states are indicated by a 4px underline in Electric Volt.