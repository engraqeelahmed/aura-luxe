---
name: Midnight Gilded Narrative
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#d0c5af'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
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
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#cecece'
  on-tertiary: '#2f3131'
  tertiary-container: '#b2b3b3'
  on-tertiary-container: '#434546'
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
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Sora
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Sora
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Sora
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 80px
---

## Brand & Style

This design system is engineered for ultra-luxury e-commerce, blending high-tech precision with timeless elegance. The aesthetic is a fusion of **Glassmorphism** and **Minimalism**, set against a void-black canvas to allow product imagery and gold accents to command absolute attention.

The target audience is high-net-worth individuals seeking an exclusive, frictionless, and futuristic shopping experience. Every interaction should feel intentional, quiet, and premium. The UI utilizes deep background blurs and micro-thin strokes to create a sense of physical layering, mimicking high-end retail displays and watchmaking craftsmanship.

## Colors

The palette is strictly controlled to maintain an atmosphere of prestige:
- **Base:** Absolute Black (`#000000`) is used for all primary backgrounds to ensure infinite depth and maximum contrast for gold elements.
- **Primary (Gold):** `#D4AF37` is reserved for high-priority calls to action, brand markers, and active states. It should be used sparingly to maintain its impact.
- **Glass Surfaces:** Semi-transparent variants of `#1A1A1A` (at 60-80% opacity) with backdrop blurs form the functional "glass" layers.
- **Typography:** Soft White (`#F5F5F5`) prevents the harshness of pure white while maintaining high legibility against the dark backdrop.

## Typography

The typography strategy pairs the classical authority of **Playfair Display** with the futuristic, geometric clarity of **Sora**. 

- **Serif (Playfair Display):** Used for headlines and product titles. It evokes a "Vogue" or editorial feel.
- **Sans-Serif (Sora):** Used for body copy, pricing, and technical specs. Its wide stance and modern apertures provide the "high-tech" counter-balance to the serif headlines.
- **RTL Support:** For Arabic layouts, ensure the Serif fallback maintains a high-contrast stroke weight to match the visual gravity of Playfair Display.
- **Styling:** Use all-caps with generous letter spacing for `label-sm` to denote category tags or breadcrumbs.

## Layout & Spacing

This design system employs a **Fluid Grid** with wide margins to create a sense of "gallery" space. 

- **Grid:** A 12-column layout on desktop, transitioning to 4 columns on mobile. 
- **Rhythm:** Spacing follows an 8px incremental scale. 
- **Luxury Margins:** On desktop, use expansive horizontal margins (`80px+`) to center-align premium collections, ensuring the eye is never overwhelmed. 
- **RTL Adaptation:** All horizontal spacing, padding, and column orders must mirror precisely. Iconography that denotes direction (like arrows) must be flipped, while brand marks remain fixed.

## Elevation & Depth

Depth is not communicated through traditional shadows, but through **Backdrop Blurs** and **Luminous Borders**:

1.  **Glass Layers:** Use `backdrop-filter: blur(20px)` on surfaces with a subtle `1px` border. 
2.  **Border Gradient:** Glass surfaces should feature a subtle top-to-bottom linear gradient border: `rgba(255,255,255, 0.1)` to `rgba(255,255,255, 0.05)`.
3.  **Floating Elements:** Only the most critical modal elements receive a very soft, large-radius black shadow (`box-shadow: 0 20px 50px rgba(0,0,0,0.5)`) to lift them from the frosted layers.

## Shapes

The shape language is **Soft (0.25rem / 4px)**. 

While the system is futuristic, it avoids hyper-rounded "bubbly" shapes to maintain a serious and sophisticated architectural tone. Sharp corners are softened just enough to feel engineered rather than raw. 
- **Buttons & Inputs:** Use the standard `rounded` (4px).
- **Product Cards:** Use `rounded-lg` (8px) to frame photography.
- **Contextual Elements:** Interactive chips may use `rounded-xl` for a distinct "pill" contrast against rectangular grid blocks.

## Components

### Buttons
- **Primary:** Solid Gold (`#D4AF37`) with Black text. No shadow, flat and confident.
- **Secondary:** Transparent with a 1px Gold border. Text is Gold.
- **Ghost:** Soft white text with no background; transitions to a subtle white under-line on hover.

### Cards (The "Glass" Card)
The signature component. Features a deep blur, a thin 1px semi-transparent border, and no fill color (purely background-filter based). Content inside should have ample padding (32px+) to feel high-end.

### Input Fields
Minimalist bottom-border only or a very dark `#1A1A1A` fill. Labels should use the `label-sm` style (uppercase, spaced). Focus state shifts the border color to Gold.

### Navigation
A fixed header with a glassmorphic background. Navigation links use `Sora` in `label-sm` sizing. In RTL mode, the logo shifts to the right and the utility icons (Cart, Profile) shift to the left.

### Product Grid
Images should have a consistent aspect ratio (typically 4:5 for fashion or 1:1 for jewelry). Use "Quick Buy" overlays that appear as frosted glass bars at the bottom of the image on hover.