---
name: Cyber-Circuit Professional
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
  on-surface-variant: '#dcbed4'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#a4899d'
  outline-variant: '#564052'
  surface-tint: '#ffabf3'
  primary: '#ffabf3'
  on-primary: '#5b005b'
  primary-container: '#ff00ff'
  on-primary-container: '#510051'
  inverse-primary: '#a900a9'
  secondary: '#ffffff'
  on-secondary: '#003737'
  secondary-container: '#00fbfb'
  on-secondary-container: '#007070'
  tertiary: '#d1bcff'
  on-tertiary: '#3c0090'
  tertiary-container: '#a179ff'
  on-tertiary-container: '#350081'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffd7f5'
  primary-fixed-dim: '#ffabf3'
  on-primary-fixed: '#380038'
  on-primary-fixed-variant: '#810081'
  secondary-fixed: '#00fbfb'
  secondary-fixed-dim: '#00dddd'
  on-secondary-fixed: '#002020'
  on-secondary-fixed-variant: '#004f4f'
  tertiary-fixed: '#e9ddff'
  tertiary-fixed-dim: '#d1bcff'
  on-tertiary-fixed: '#23005b'
  on-tertiary-fixed-variant: '#5700c9'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: 0em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0em
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.08em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style
This design system establishes a "Neon Dark Professional" aesthetic, merging the high-energy pulse of cyberpunk visuals with the disciplined structure of enterprise software. It is designed for high-performance contexts where data density and visual impact coexist.

The style is a hybrid of **Minimalism** and **Glassmorphism**, set against a void-like backdrop. The emotional response is one of precision, technical mastery, and forward-thinking innovation. Key brand attributes include:
- **Luminous Hierarchy:** Using light as a functional tool rather than just decoration.
- **Deep Contrast:** Leveraging absolute blacks to make vibrant accents appear self-illuminated.
- **Atmospheric Depth:** Utilizing frosted glass layers to maintain a sense of space in a dark environment.

## Colors
The palette is built on a "Void and Voltage" philosophy. The foundation is a deep charcoal-black that provides the necessary contrast for neon luminosity.

- **Primary (Neon Pink):** Used for primary actions, critical alerts, and branding accents.
- **Secondary (Electric Cyan):** Used for secondary interactions, data visualizations, and success states.
- **Tertiary (Cyber Purple):** Used for auxiliary accents and complex gradients.
- **Neutral (Deep Charcoal):** The canvas for all elements, utilized in varying opacities to create glassmorphism effects.
- **Surface:** Surfaces are never solid gray; they are semi-transparent #0d0d0d with a 1px border colored by the primary or secondary accents.

## Typography
Typography uses a dual-font approach. **Montserrat** provides a bold, geometric presence for headlines, while **Inter** ensures maximum legibility for body text and data. **JetBrains Mono** is introduced for labels and technical metadata to reinforce the professional/technical narrative.

**Neon-Glow Effect:** Headlines should utilize a `text-shadow` property. Use a subtle 0 0 8px glow using the Primary or Secondary color at 40% opacity. This effect should be reserved for `display` and `headline` levels only to maintain readability.

## Layout & Spacing
The system uses an **8px grid** for strict vertical and horizontal alignment. 

- **Desktop (1440px+):** 12-column fluid grid with 64px side margins. Gutters are fixed at 24px.
- **Tablet (768px - 1439px):** 8-column fluid grid with 32px side margins. 
- **Mobile (Up to 767px):** 4-column fluid grid with 16px side margins.

Content is structured in "Modules" that span defined column counts. Use generous white space (the "Void") to prevent the neon accents from becoming visually overwhelming.

## Elevation & Depth
Depth is created through **Glassmorphism** and **Tonal Layers** rather than traditional shadows.

- **Base Layer:** #0d0d0d (Solid).
- **Surface Layer:** Background #0d0d0d at 60% opacity with a `backdrop-filter: blur(12px)`.
- **Borders:** All elevated surfaces must have a 1px solid border. Use #ffffff at 10% opacity for neutral states, and Primary/Secondary colors at 50% opacity for active or highlighted states.
- **Glows:** Higher elevation is indicated by an increased outer glow (`box-shadow`) using the accent colors with a high blur radius (20px+) and low opacity (20-30%).

## Shapes
The shape language is consistently rounded to contrast the sharp, technical nature of the colors. 

- **Containers:** Use `rounded-lg` (1rem) for most cards and modal windows.
- **Interactive Elements:** Buttons and inputs use `rounded` (0.5rem).
- **Profile Elements:** Always use a perfect circle. Profile placeholders must feature a 2px neon stroke (Cyan or Pink) with a matching soft outer glow.

## Components
- **Buttons:** Primary buttons are filled with a gradient (Pink to Purple) with white text. Secondary buttons are "Ghost" style with a Cyan border and Cyan text-shadow.
- **Inputs:** Dark transparent backgrounds with a bottom-only 2px border that glows Cyan when focused.
- **Skill Bars:** Background track is a dark neutral (#1a1a1a). The progress fill is a vibrant gradient (Cyan to Pink) with a "lead edge" glow that creates a laser-like effect.
- **Chips/Labels:** Use JetBrains Mono text. Backgrounds are high-opacity versions of accents (e.g., Pink at 15%) with solid 1px borders.
- **Cards:** Glassmorphic panels with a 1px border. Hovering on a card should intensify the border opacity and increase the backdrop blur.
- **Profile Placeholders:** Circular avatars. If no image is present, use a stylized monogram in JetBrains Mono, framed by a neon-pulsing stroke.