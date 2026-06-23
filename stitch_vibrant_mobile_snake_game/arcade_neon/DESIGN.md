---
name: Arcade Neon
colors:
  surface: '#1c0d24'
  surface-dim: '#1c0d24'
  surface-bright: '#43334c'
  surface-container-lowest: '#16081f'
  surface-container-low: '#24162d'
  surface-container: '#291a31'
  surface-container-high: '#33243c'
  surface-container-highest: '#3f2f48'
  on-surface: '#f3dafb'
  on-surface-variant: '#baccb0'
  inverse-surface: '#f3dafb'
  inverse-on-surface: '#3a2a43'
  outline: '#85967c'
  outline-variant: '#3c4b35'
  surface-tint: '#2ae500'
  primary: '#efffe3'
  on-primary: '#053900'
  primary-container: '#39ff14'
  on-primary-container: '#107100'
  inverse-primary: '#106e00'
  secondary: '#d6baff'
  on-secondary: '#3d1f6a'
  secondary-container: '#593c87'
  on-secondary-container: '#cdadff'
  tertiary: '#f0ffdf'
  on-tertiary: '#163800'
  tertiary-container: '#79fa00'
  on-tertiary-container: '#326f00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#79ff5b'
  primary-fixed-dim: '#2ae500'
  on-primary-fixed: '#022100'
  on-primary-fixed-variant: '#095300'
  secondary-fixed: '#ecdcff'
  secondary-fixed-dim: '#d6baff'
  on-secondary-fixed: '#270254'
  on-secondary-fixed-variant: '#543782'
  tertiary-fixed: '#81ff1e'
  tertiary-fixed-dim: '#6ce000'
  on-tertiary-fixed: '#0a2100'
  on-tertiary-fixed-variant: '#235100'
  background: '#1c0d24'
  on-background: '#f3dafb'
  surface-variant: '#3f2f48'
typography:
  display-lg:
    fontFamily: Anybody
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-mobile:
    fontFamily: Anybody
    fontSize: 36px
    fontWeight: '800'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Anybody
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: 0.05em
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
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
  score-display:
    fontFamily: Anybody
    fontSize: 32px
    fontWeight: '900'
    lineHeight: 32px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  container-padding: 20px
  grid-gutter: 8px
  element-gap: 12px
---

## Brand & Style
This design system captures the high-energy, immersive atmosphere of a modern digital arcade. The brand personality is electric, competitive, and focused, utilizing a **Retro-Futuristic / Vaporwave** aesthetic filtered through a contemporary lens. 

The target audience consists of mobile gamers seeking an adrenaline-pumping experience that feels premium yet nostalgic. To maintain gameplay focus, the UI employs dark, deep-void surfaces contrasted against hyper-vibrant, "glowing" interactive elements. The emotional response should be one of excitement and "flow state" immersion, achieved through high-contrast visuals and light-emissive accents.

## Colors
The palette is built on a "Void and Voltage" philosophy. The background architecture uses **#0D0216** (Neutral) to ensure maximum depth, while **#2D0B5A** (Secondary) provides tonal variance for containers and headers. 

Interactive triggers and primary actions utilize **#39FF14** (Primary Neon Green) to simulate a light-emissive effect. **#7CFF00** (Tertiary) is reserved for success states, secondary highlights, and progress indicators. All neon colors should be treated as "light sources," meaning they should occasionally cast subtle outer glows onto the dark surfaces beneath them.

## Typography
The typographic hierarchy prioritizes impact and technical precision. **Anybody** is used for headlines and scores; its variable-width nature allows for an aggressive, geometric presence that feels custom-built for high-speed gaming. 

For functional UI and long-form text, **Hanken Grotesk** provides a sharp, contemporary sans-serif balance that remains legible against dark backgrounds. **JetBrains Mono** is utilized for technical data, such as "XP" counters, version numbers, or system stats, reinforcing the "arcade machine" aesthetic. Headline styles should favor uppercase for maximum authority.

## Layout & Spacing
The system utilizes a **Fixed Grid** model optimized for mobile portrait orientation, centered on a 4px base unit. 

1.  **Gameplay Grid:** Centered vertically, utilizing a square-modular approach with 8px gutters to separate game tiles.
2.  **Safe Zones:** A 20px horizontal margin is maintained to prevent UI elements from hitting the screen edge.
3.  **Heads-Up Display (HUD):** Fixed to the top 15% of the screen, housing scores and energy bars.
4.  **Navigation:** Anchored to the bottom 10% using a floating island dock style.

Spacing is tight and compact to maximize the "active" screen area, ensuring the player's focus remains on the central interactive zone.

## Elevation & Depth
Depth is not communicated through traditional drop shadows, but through **Tonal Layering** and **Luminescence**.

-   **Base:** Neutral Black (#0D0216).
-   **Level 1 (Containers/Cards):** Deep Purple (#2D0B5A) with a 1px inner stroke of 10% white to define edges.
-   **Level 2 (Interactive):** Neon Green surfaces that emit a "Bloom" effect (an outer glow with 15px blur, 0.4 opacity of the primary color).
-   **Glassmorphism:** Overlays (modals/pauses) use a 20px backdrop blur with a 40% opacity fill of the secondary color, creating a "frosted arcade cabinet" feel.

## Shapes
The shape language uses **Rounded** (0.5rem) corners to balance the aggressive typography with a modern, "liquid" mobile feel. 

-   **Buttons:** Use the standard 0.5rem radius, but primary "Play" buttons should use the **Pill-shaped** (1rem+) style to distinguish them as the core action.
-   **Game Grid Tiles:** Use a slightly tighter radius (4px) to maintain the structural integrity of the grid while avoiding a "sharp" or "dated" feel.
-   **Progress Bars:** Always fully rounded (capsule) to imply fluid movement and energy.

## Components
-   **Primary Action Button:** Background is Primary Green, text is Neutral Black (Heavy weight). It features a 10px outer glow of Primary Green.
-   **HUD Score Display:** Uses the "Score-Display" type style. The numbers should have a subtle horizontal "scan-line" texture overlay to mimic CRT monitors.
-   **Progress/Energy Bars:** A secondary purple track with a primary green fill. The leading edge of the fill should have a "spark" (white-to-green gradient) to indicate active charging.
-   **Minimalist Game Grid:** Borderless tiles that use color saturation to indicate state (e.g., dimmed for inactive, glowing for matched/active).
-   **Chips/Badges:** Small, pill-shaped elements with a secondary purple background and 1px primary green border.
-   **Cards:** Solid #2D0B5A backgrounds with no shadow, relying on 1px borders (#4B0082) for separation.