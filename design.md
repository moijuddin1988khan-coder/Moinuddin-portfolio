---
name: Dark Navy Portfolio
colors:
  surface: '#101415'
  surface-dim: '#101415'
  surface-bright: '#363a3b'
  surface-container-lowest: '#0b0f10'
  surface-container-low: '#191c1e'
  surface-container: '#1d2022'
  surface-container-high: '#272a2c'
  surface-container-highest: '#323537'
  on-surface: '#e0e3e5'
  on-surface-variant: '#c6c6ce'
  inverse-surface: '#e0e3e5'
  inverse-on-surface: '#2d3133'
  outline: '#909098'
  outline-variant: '#45464d'
  surface-tint: '#bcc6e8'
  primary: '#bcc6e8'
  on-primary: '#25304b'
  primary-container: '#0b1630'
  on-primary-container: '#76809f'
  inverse-primary: '#545e7b'
  secondary: '#adc6ff'
  on-secondary: '#002e6a'
  secondary-container: '#0566d9'
  on-secondary-container: '#e6ecff'
  tertiary: '#b4c5ff'
  on-tertiary: '#002a78'
  tertiary-container: '#001341'
  on-tertiary-container: '#4178ff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dae2ff'
  primary-fixed-dim: '#bcc6e8'
  on-primary-fixed: '#101b35'
  on-primary-fixed-variant: '#3c4662'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a42'
  on-secondary-fixed-variant: '#004395'
  tertiary-fixed: '#dbe1ff'
  tertiary-fixed-dim: '#b4c5ff'
  on-tertiary-fixed: '#00174b'
  on-tertiary-fixed-variant: '#003ea8'
  background: '#101415'
  on-background: '#e0e3e5'
  surface-variant: '#323537'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 56px
    fontWeight: '700'
    lineHeight: 64px
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.015em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  margin: 2rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 3rem
---

## Brand & Style

This design system establishes a premium, modern portfolio theme tailored for high-end professional presence. The brand personality is trustworthy, authoritative, and sophisticated, engineered to evoke confidence and technical mastery. 

The chosen design style blends **Minimalism** with subtle **Glassmorphism** and ambient glow effects. It relies on heavy contrast against a deep canvas, razor-sharp typography, and restrained, intentional accents that guide the user's eye without causing visual fatigue.

## Colors

The palette is anchored by a deep dark navy blue primary background (`#0B1630`), creating an immersive and sophisticated canvas. Crisp off-white (`#F8FAFC`) is utilized for high-legibility body and headline text. 

Electric and cobalt blue accents (`#3B82F6` and `#2563EB`) provide striking contrast for interactive elements, focal points, and glowing gradient effects. Surface layers utilize semi-transparent navy steps with soft borders to establish clear visual hierarchy.

## Typography

The typography system relies on **Inter** to project a neutral, systematic, and highly legible aesthetic. Letter spacing is tightly tracked on larger headlines to enhance the modern, architectural quality of the layout. 

For viewports under 768px, scale down `headline-xl` to 36px and `headline-lg` to 28px to ensure uncompromised readability across mobile devices. Maintain strict adherence to line-height tokens to preserve vertical rhythm.

## Layout & Spacing

This design system utilizes a **Fixed grid** layout capped at a maximum width of 1280px, centered within the viewport. It operates on a 12-column structure with 24px gutters and generous outer margins that scale fluidly from mobile to desktop.

The spacing rhythm is anchored on a foundational 4px/8px scale. Component internal padding and section gaps must strictly utilize the defined `space-*` tokens to maintain structural consistency and breathing room.

## Elevation & Depth

Depth is communicated through a hybrid approach combining **Glassmorphism** and **Ambient shadows**. 

Surfaces float above the deep navy background using semi-transparent dark fills (e.g., 5% to 10% white or blue tint over `#0B1630`) paired with 1px low-contrast outlines (`rgba(255, 255, 255, 0.08)`). Interactive elements and prominent containers emit an ultra-diffused, low-opacity electric blue ambient glow (`#3B82F6` at 15% to 25% opacity) to create a sense of luminescence without heavy drop shadows.

## Shapes

A **Rounded** shape language (`roundedness`: 2) is applied across all UI elements, establishing a modern, approachable, yet engineered aesthetic. 

Standard containers and input fields use a base 0.5rem border radius, while prominent cards and major layout wrappers scale up to `rounded-lg` (1rem) and `rounded-xl` (1.5rem). Pill shapes are reserved exclusively for inline badges, status indicators, and primary action buttons.

## Components

### Buttons
Primary buttons feature a vibrant electric blue (`#3B82F6`) solid fill with crisp white text, pill-shaped or rounded-md geometry, and a subtle glowing hover state. Secondary buttons adopt a ghost style with a translucent surface and a low-contrast white border, transitioning to a filled glass state on hover.

### Chips & Badges
Utilize small, pill-shaped containers with low-opacity blue backgrounds and `label-sm` typography to highlight tech stacks, categories, or status indicators.

### Input Fields
Inputs are styled with deep semi-transparent navy backgrounds, 1px subtle borders, and `body-md` text. Focus states must trigger an electric blue ring with an ambient glow to signal interactivity clearly.

### Cards
Portfolio project cards use frosted glass surfaces with ultra-thin borders. On hover, elevate the card slightly and intensify the underlying ambient blue glow to create a responsive, tactile feedback loop.

### Lists & Navigation
Navigation bars should be sticky, utilizing heavy backdrop blur (Glassmorphism) over the primary navy background. Lists require generous vertical padding and clean typographic hierarchy separating primary labels from secondary metadata.