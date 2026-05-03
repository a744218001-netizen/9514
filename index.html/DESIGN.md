---
name: Artisanal Heritage
colors:
  surface: '#fcf9f4'
  surface-dim: '#dcdad5'
  surface-bright: '#fcf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3ee'
  surface-container: '#f0ede9'
  surface-container-high: '#ebe8e3'
  surface-container-highest: '#e5e2dd'
  on-surface: '#1c1c19'
  on-surface-variant: '#4f453f'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f3f0eb'
  outline: '#81756e'
  outline-variant: '#d2c4bc'
  surface-tint: '#715a4a'
  primary: '#27170b'
  on-primary: '#ffffff'
  primary-container: '#3e2b1e'
  on-primary-container: '#ad9180'
  inverse-primary: '#dfc0ae'
  secondary: '#556343'
  on-secondary: '#ffffff'
  secondary-container: '#d2e3ba'
  on-secondary-container: '#576645'
  tertiary: '#001d28'
  on-tertiary: '#ffffff'
  tertiary-container: '#0b3341'
  on-tertiary-container: '#799cac'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#fddcc9'
  primary-fixed-dim: '#dfc0ae'
  on-primary-fixed: '#28180c'
  on-primary-fixed-variant: '#584234'
  secondary-fixed: '#d8e8bf'
  secondary-fixed-dim: '#bccca4'
  on-secondary-fixed: '#131f06'
  on-secondary-fixed-variant: '#3e4b2d'
  tertiary-fixed: '#c4e8fa'
  tertiary-fixed-dim: '#a8ccdd'
  on-tertiary-fixed: '#001f29'
  on-tertiary-fixed-variant: '#284b5a'
  background: '#fcf9f4'
  on-background: '#1c1c19'
  surface-variant: '#e5e2dd'
typography:
  headline-xl:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.7'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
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
  container-max: 1280px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  section-gap: 120px
---

## Brand & Style

The design system for Xindiao Ju is built upon the philosophy of "Heart Carving"—a commitment to meticulous craftsmanship and the slow-living essence of the coast. It balances the raw, rugged beauty of the land with a sophisticated, high-end culinary sensibility. The target audience is the discerning epicurean who values provenance, tranquility, and the intersection of art and dining.

This design system utilizes a **Tactile Minimalism** style. It rejects the sterility of digital-first layouts in favor of organic textures, heavy whitespace, and physical metaphors. The UI should evoke the feeling of a hand-pressed paper menu or a curated art gallery catalog. Every element is intentional, designed to lower the heart rate of the user and invite them into a serene, sensory-driven experience.

## Colors

The palette is derived directly from the natural landscape surrounding the restaurant. 

- **Primary (Walnut):** A deep, rich brown used for primary typography and structural elements, representing the wood-carving heritage of the brand.
- **Secondary (Moss):** An earthy, muted green used for accents and success states, grounding the digital experience in the forest and land.
- **Tertiary (Slate Ocean):** A soft, desaturated blue-grey used for secondary actions and decorative backgrounds, reflecting the proximity to the sea.
- **Background (Bone Sand):** A warm, off-white neutral that serves as the canvas, providing a softer, more organic feel than pure white.

Color application should follow a 60-30-10 distribution to ensure the warmth of the sand and wood tones dominates the visual field.

## Typography

Typography in this design system is an exercise in editorial elegance. **Noto Serif** is reserved for headlines to convey tradition, authority, and the "carved" aesthetic of the restaurant’s identity. It should be used with generous leading to let the characters breathe.

**Be Vietnam Pro** is used for all body copy and functional labels. Its contemporary, warm letterforms provide a necessary bridge between tradition and modern service. For longer descriptions of dishes or art pieces, the `body-lg` size is preferred to encourage a slower reading pace. All labels and metadata should use increased letter spacing to maintain clarity against textured backgrounds.

## Layout & Spacing

This design system employs a **Fixed Grid** model for desktop to maintain the feel of a curated book, transitioning to a fluid layout for mobile devices. The layout is defined by "asymmetrical balance," where large content blocks are offset by significant negative space.

A 12-column grid is used with wide margins (`64px`) to create a frame-like effect around the content. Spacing between major sections is intentionally large (`120px`) to prevent visual clutter and enforce the "slow-living" vibe. Elements should not be crowded; if a layout feels dense, increase the padding to allow the organic textures and typography to stand out.

## Elevation & Depth

To maintain the rustic and minimalist aesthetic, this design system avoids heavy drop shadows and standard material elevation. Depth is instead communicated through **Tonal Layers** and **Organic Overlays**.

- **Surface Tiers:** Different shades of Sand and Slate are used to stack elements. For example, a card may be a slightly lighter shade of the background color rather than having a shadow.
- **Low-Contrast Outlines:** Use subtle, 1px borders in a slightly darker walnut tone (10-15% opacity) to define boundaries without breaking the minimalist flow.
- **Micro-Textures:** A subtle grain or paper-texture overlay is applied to the base background layer to give the digital surface a physical, tactile quality.
- **Depth through Imagery:** Large, high-resolution photography of ingredients or carvings provides the primary "window" of depth in the UI.

## Shapes

The shape language is **Soft (Level 1)**. While the restaurant values tradition, the shapes should not be sharp or aggressive. A subtle `0.25rem` radius on buttons and `0.5rem` on cards mimics the softened edges of hand-carved wood or weathered sea glass. 

Avoid perfect circles for decorative elements; instead, use slightly irregular, organic paths for image masks or background blobs to reinforce the connection to nature and the "imperfect" beauty of artisanal craft.

## Components

Components in this design system should feel like physical artifacts.

- **Buttons:** Primary buttons are solid Walnut with Bone Sand text. They should have a subtle "pressed" state that feels tactile. Secondary buttons use the low-contrast outline style.
- **Cards:** Used for menu items and art gallery features. They feature no shadows; instead, they use a subtle change in background tone and high-quality imagery that breaks the container's top edge slightly.
- **Chips:** Small, pill-like tags in Moss or Slate for ingredient categories (e.g., "Sea-to-Table," "Organic").
- **Inputs:** Simple, single-line fields with Noto Serif placeholders. The focus state is a gentle transition to a Moss green underline.
- **Navigation:** A minimalist top bar that fades into the background, using `label-sm` typography for a clean, non-intrusive utility.
- **Artisan Dividers:** Instead of standard horizontal rules, use thin, elegant lines with a small "carved" icon or organic break in the center to separate sections.