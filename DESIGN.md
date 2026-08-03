---
name: Cinematic Excellence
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
  on-surface-variant: '#c4c7c8'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c6c6c7'
  primary: '#ffffff'
  on-primary: '#2f3131'
  primary-container: '#e2e2e2'
  on-primary-container: '#636565'
  inverse-primary: '#5d5f5f'
  secondary: '#a8caeb'
  on-secondary: '#0b334d'
  secondary-container: '#2a4c68'
  on-secondary-container: '#9abcdc'
  tertiary: '#ffffff'
  on-tertiary: '#2f3131'
  tertiary-container: '#e2e2e2'
  on-tertiary-container: '#636565'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c7'
  on-primary-fixed: '#1a1c1c'
  on-primary-fixed-variant: '#454747'
  secondary-fixed: '#cce5ff'
  secondary-fixed-dim: '#a8caeb'
  on-secondary-fixed: '#001d31'
  on-secondary-fixed-variant: '#274a65'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  display-lg:
    fontFamily: Instrument Serif
    fontSize: 72px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Instrument Serif
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Instrument Serif
    fontSize: 36px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Instrument Serif
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.02em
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
  margin-mobile: 16px
  margin-desktop: 64px
  section-gap: 120px
---

## Brand & Style

The design system adopts a **Dark Cinematic Minimalism** aesthetic tailored for the next generation of professionals. It prioritizes clarity and high-end production value, evoking the feeling of a premium streaming platform or a high-tech command center.

The personality is authoritative yet aspirational—balancing the seriousness of skill development with the energy of youth-focused innovation. The UI utilizes "Liquid Glass" surfaces, which provide depth without visual clutter, maintaining a focused environment that treats educational content as a cinematic experience. No decorative blobs or heavy overlays are permitted; every element must serve a functional purpose within a clean, structured grid.

## Colors

The palette is strictly curated to maintain a deep, immersive atmosphere. 

- **Primary & Foreground:** Pure White (#FFFFFF) is used for all primary actions and text to ensure maximum contrast against the deep blue background.
- **Background:** A deep, nocturnal Blue (HSL 201 100% 13%) serves as the canvas, providing more depth and "vibe" than a standard black or gray.
- **Borders & Inputs:** A subtle dark gray (HSL 0 0% 18%) defines boundaries without creating harsh visual breaks.
- **Glass Effects:** Surfaces use a ultra-low opacity white tint with a high backdrop-blur (20px+) to create the "Liquid Glass" effect, ensuring the background color bleeds through subtly.

## Typography

This design system leverages the contrast between a sophisticated serif and a utilitarian sans-serif.

- **Instrument Serif:** Used for large display titles and headlines. It brings a "literary" and "editorial" feel to the interface, elevating the skill-building journey to a premium status.
- **Inter:** Used for all functional text, body copy, and UI labels. Its neutral, systematic nature ensures high legibility and a modern, technical feel.
- **Scaling:** Headlines should use tighter tracking at larger sizes. Body text should maintain a generous line height (1.5–1.6) to ensure comfort during long reading sessions.

## Layout & Spacing

The layout philosophy is based on a **fixed-center grid** for desktop and a **fluid-margin grid** for mobile.

- **Grid:** A 12-column system is used for desktop (1280px max-width) with 24px gutters.
- **Rhythm:** An 8px linear scale governs all padding and margins. 
- **White Space:** Use generous vertical spacing (Section Gaps) to separate distinct content modules. This reinforces the cinematic feel by allowing elements "room to breathe."
- **Alignment:** Headlines should often be center-aligned in hero sections but left-aligned for content-heavy dashboards to maintain a professional, systematic structure.

## Elevation & Depth

In this design system, depth is achieved through **translucency** rather than shadows.

- **Liquid Glass:** Surfaces are defined by a `backdrop-filter: blur(24px)` and a thin `1px` border with `rgba(255, 255, 255, 0.12)`.
- **Tonal Layering:** 
  1. Base Layer: Deep Blue background.
  2. Content Layer: Semi-transparent glass containers.
  3. Interaction Layer: Pure white solid elements (buttons/active states).
- **Shadows:** Avoid traditional drop shadows. If necessary for separation, use a very large, soft-glow shadow that matches the background hue (e.g., `rgba(0, 0, 0, 0.5)` with a 40px blur).

## Shapes

The shape language is **refined and structural**. 

- **Corner Radius:** A "Soft" radius (0.25rem - 0.75rem) is used across most UI components. This prevents the interface from feeling too sharp/aggressive while avoiding the overly "bubbly" look of high-roundedness systems.
- **Form Factors:** Buttons and Input fields should use `rounded-md` (0.5rem), while large card containers should use `rounded-xl` (0.75rem).

## Components

- **Buttons:** 
  - **Primary:** Solid White with Black text. No borders.
  - **Secondary:** Transparent with White border (1px). High-contrast hover effect (White fill).
- **Input Fields:** 
  - Background: HSL 0 0% 18% (at 40% opacity).
  - Border: 1px solid HSL 0 0% 18%.
  - Focus state: Border turns White.
- **Cards (Liquid Glass):** 
  - Background: `rgba(255, 255, 255, 0.03)`.
  - Backdrop Blur: `20px`.
  - Border: `1px solid rgba(255, 255, 255, 0.1)`.
- **Chips:** Small, caps-lock text using `label-sm`. Rounded-full shape (pill) with a subtle gray stroke.
- **Lists:** Clean dividers using the Border color at 50% opacity. Interactive list items should have a subtle background highlight on hover.
- **Additional Elements:** Progress bars should be slim (4px) and pure white to contrast against the dark background.