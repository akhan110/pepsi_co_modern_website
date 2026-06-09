---
name: Pulse Energy
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#37393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c2c6d2'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#8c919c'
  outline-variant: '#424751'
  surface-tint: '#a8c8ff'
  primary: '#a8c8ff'
  on-primary: '#003062'
  primary-container: '#004b93'
  on-primary-container: '#96bdff'
  inverse-primary: '#255ea7'
  secondary: '#ffb4aa'
  on-secondary: '#690004'
  secondary-container: '#c90211'
  on-secondary-container: '#ffd7d2'
  tertiary: '#c6c6c6'
  on-tertiary: '#303030'
  tertiary-container: '#4c4c4c'
  on-tertiary-container: '#bdbdbd'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#a8c8ff'
  on-primary-fixed: '#001b3c'
  on-primary-fixed-variant: '#00468a'
  secondary-fixed: '#ffdad5'
  secondary-fixed-dim: '#ffb4aa'
  on-secondary-fixed: '#410001'
  on-secondary-fixed-variant: '#930008'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  display-xl:
    fontFamily: Montserrat
    fontSize: 96px
    fontWeight: '900'
    lineHeight: 100px
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 36px
    fontWeight: '800'
    lineHeight: 40px
  title-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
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
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

This design system is engineered to capture the iconic energy and refreshment of a global beverage leader. The personality is **bold, unapologetic, and electric**, targeting a youthful, movement-oriented audience. 

The visual style is **High-Contrast / Modern** with a infusion of **Tactile Gloss**. It leverages high-octane color pairings and dynamic composition to evoke the "thirst-quenching" sensation seen in the reference image. Key stylistic markers include:
- **Kinetic Energy:** Use of diagonal "slash" containers and skewed backgrounds (typically 6-8 degrees) to suggest motion.
- **Refreshment Textures:** Implementation of subtle condensation overlays, radial "glow" highlights, and high-gloss specular reflections on primary action elements.
- **Visual Impact:** Massive typography that breaks traditional grid boundaries to create an editorial, lifestyle-first feel.

## Colors

The palette is built on high-contrast foundations to ensure maximum "pop."
- **Electric Foundation:** We utilize a "Dark Mode" default to emulate the deep tones of the product and the atmospheric backlighting of the reference imagery. 
- **The Core Trio:** Pepsi Blue serves as the structural anchor, Vibrant Red as the high-alert accent for calls to action, and Clean White for crisp legibility and "ice-cold" highlights.
- **Gradients:** Use linear gradients for backgrounds, transitioning from `#004B93` to `#000000` to create depth. Use a "Pulse Glow" (a bright cyan-blue) for inner shadows on buttons to simulate liquid refraction.

## Typography

Typography is used as a graphic element rather than just information. 
- **Headlines:** Montserrat is set in Ultra-Bold/Black weights with tight tracking to mimic the power of the logo's wordmark. 
- **Body:** Hanken Grotesk provides a sharp, tech-forward feel that remains highly readable against dark, high-contrast backgrounds.
- **Technical Accents:** JetBrains Mono is used for micro-copy and labels to provide a "precision engineering" aesthetic, balancing the organic nature of the product splashes.
- **Styling:** Headlines should frequently use `uppercase` transformations and occasionally a `-2deg` rotation to enhance the sense of dynamism.

## Layout & Spacing

The layout philosophy follows a **Dynamic Fluid Grid**.
- **The Power Diagonal:** Use an 8-degree slant for section dividers. Content within these sections should use "counter-rotation" to remain level, creating a sense of layered depth.
- **Rhythm:** An 8px base unit drives all spacing. For high-energy marketing sections, use generous vertical padding (96px+) to let hero imagery breathe.
- **Responsive Behavior:** 
  - **Desktop:** 12-column grid, 64px margins. Content often breaks the grid for "editorial splash" effects.
  - **Mobile:** 4-column grid. Margins compress to 16px. Typography scales aggressively to maintain the "big" brand feel on small screens.

## Elevation & Depth

Hierarchy is established through **Radiance and Refraction** rather than traditional drop shadows.
- **Surface-Container:** Surfaces are predominantly dark blue or black. Elevation is indicated by a 1px "Ice Border" (low-opacity white) on the top and left edges of cards.
- **Liquid Depth:** Primary cards should use a subtle backdrop blur (20px) and a semi-transparent dark fill to allow background gradients or "splash" assets to peek through.
- **Glow-shadows:** Interactive elements use an outer glow (0px 4px 24px) using the `accent_glow_hex` color instead of black shadows, creating a "self-illuminated" effect similar to the backlighting in the reference image.

## Shapes

The shape language is a mix of **Precision Geometrics and Liquid Flow**.
- **Containers:** Use a standard 0.5rem (8px) radius for most UI containers to maintain a modern, clean look. 
- **Action Elements:** Buttons use full-pill (rounded-full) shapes to contrast against the sharp, angular background slashes.
- **Masks:** Image masks should utilize organic "splash" shapes or sharp 45-degree corner clips to maintain consistency with the brand's energetic visual assets.

## Components

### Buttons
- **Primary:** Vibrant Red background, white uppercase text, pill-shaped. Feature a subtle "gloss" gradient top-to-bottom and a 2px inner-shadow on the bottom edge for a tactile feel.
- **Secondary:** Transparent with a 2px White border. White text. On hover, fills with Blue.

### Cards
- **Product Cards:** Dark blue translucent background with a high-contrast white "Ice Border" on the top edge. Product imagery should "overflow" the card boundaries (Z-index elevation) to create a 3D effect.

### Input Fields
- Underlined style with a 2px Blue base. On focus, the underline glows and the label floats upward using the JetBrains Mono font.

### Progress Bars
- Thick (12px) bars with a "Carbonated" texture (subtle white dot pattern) and a red-to-blue gradient fill.

### Chips
- Small, uppercase Montserrat labels with high-contrast background fills (Primary Blue or Red), used for categories like "Limited Edition" or "Zero Sugar."