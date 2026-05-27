---
name: Luminous Enterprise
colors:
  surface: '#f9f9ff'
  surface-dim: '#cadaff'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f3ff'
  surface-container: '#e8edff'
  surface-container-high: '#e0e8ff'
  surface-container-highest: '#d7e2ff'
  on-surface: '#041b3c'
  on-surface-variant: '#434654'
  inverse-surface: '#1d3052'
  inverse-on-surface: '#edf0ff'
  outline: '#737685'
  outline-variant: '#c3c6d6'
  surface-tint: '#0c56d0'
  primary: '#003d9b'
  on-primary: '#ffffff'
  primary-container: '#0052cc'
  on-primary-container: '#c4d2ff'
  inverse-primary: '#b2c5ff'
  secondary: '#636037'
  on-secondary: '#ffffff'
  secondary-container: '#e7e1ae'
  on-secondary-container: '#67643b'
  tertiary: '#444535'
  on-tertiary: '#ffffff'
  tertiary-container: '#5c5c4b'
  on-tertiary-container: '#d6d4bf'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2ff'
  primary-fixed-dim: '#b2c5ff'
  on-primary-fixed: '#001848'
  on-primary-fixed-variant: '#0040a2'
  secondary-fixed: '#eae4b1'
  secondary-fixed-dim: '#cdc897'
  on-secondary-fixed: '#1e1c00'
  on-secondary-fixed-variant: '#4b4822'
  tertiary-fixed: '#e5e3ce'
  tertiary-fixed-dim: '#c9c7b3'
  on-tertiary-fixed: '#1c1c0f'
  on-tertiary-fixed-variant: '#474838'
  background: '#f9f9ff'
  on-background: '#041b3c'
  surface-variant: '#d7e2ff'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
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
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Hanken Grotesk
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
  unit: 8px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  container-max: 1280px
---

## Brand & Style
The design system is built for a premium IT and BPO consulting environment, blending the authority of traditional enterprise solutions with the airy, forward-thinking aesthetic of modern SaaS. The brand evokes transparency, precision, and high-tier service.

The design style is **Modern Corporate with Glassmorphism**. It utilizes a sophisticated layering technique where information is housed in semi-transparent "glass" vessels that float over a soft, warm background. This approach moves away from the cold, sterile blues of legacy IT, opting instead for a welcoming "lemon-silk" atmosphere that signifies optimism and clarity in complex business processes.

## Colors
The palette is anchored by a **Soft Lemon Gradient** background, transitioning from `#FFF9C4` to `#FFFDE7`. This creates a warm, premium canvas that distinguishes the product from competitors using standard white or grey backgrounds.

- **Primary (Corporate Blue):** Used exclusively for high-priority actions, critical wayfinding, and active states. It provides the necessary professional "weight" to the light interface.
- **Secondary/Tertiary (Lemon Tones):** Primarily used for background gradients and subtle decorative elements to maintain the brand’s unique glow.
- **Surface (Glass):** White with 70-85% opacity and a 20px backdrop blur.
- **Neutral:** A deep navy-charcoal (`#172B4D`) is used for primary text to ensure high legibility against the warm background.

## Typography
This design system utilizes **Hanken Grotesk** for all roles. It offers a contemporary, geometric structure that feels engineered yet accessible—perfect for an IT consulting firm.

- **Headlines:** Use tight letter-spacing and bold weights to command attention on landing pages and dashboard headers.
- **Body:** Standard weight with generous line-height to ensure readability during long-form BPO reporting and technical documentation.
- **Labels:** Medium to Semibold weights, often used in all-caps for "Trust Badges" or status indicators to provide a distinct visual hierarchy.

## Layout & Spacing
The layout follows a **12-column fluid grid** for desktop, transitioning to a **4-column grid** for mobile. 

A "Generous Whitespace" philosophy is applied; section vertical padding should rarely be less than 80px on desktop to allow the glassmorphism elements to "breathe" over the background gradient. Elements should be grouped using an 8px base unit, with 24px gutters providing clear separation between dashboard cards and content modules.

## Elevation & Depth
Depth is the cornerstone of this design system. We utilize three layers of elevation:

1.  **The Canvas:** The soft lemon gradient background (Level 0).
2.  **Glass Floating Layer:** Semi-transparent white containers with a 1px solid white border at 20% opacity. These utilize a `backdrop-filter: blur(20px)` and a very soft, diffused shadow (`0 12px 40px rgba(0,0,0,0.04)`).
3.  **Active/Interaction Layer:** High-contrast elements like CTA buttons or active tooltips that sit atop the glass with sharper, slightly darker shadows to indicate clickability.

Avoid harsh black shadows; instead, use deep blue tints in shadows to maintain the premium corporate feel.

## Shapes
The shape language is **Rounded**, using a 0.5rem (8px) base radius. This strikes a balance between the friendliness of modern SaaS and the structural integrity of enterprise consulting.

- **Cards & Sections:** Use `rounded-xl` (24px) to create the signature "floating glass" look.
- **Buttons:** Use `rounded-lg` (16px) or full pill-shapes for CTAs to make them feel tactile and approachable.
- **Inputs:** Maintain the base 8px radius for a structured, professional appearance.

## Components
- **CTA Buttons:** High-contrast Primary Blue backgrounds with white text. Apply a subtle inner-glow (top white border 10% opacity) to give them a premium, tactile quality.
- **Floating UI Cards:** Must use the glassmorphism specification. Headers within cards should have a subtle bottom border (`1px solid rgba(0,0,0,0.05)`).
- **Trust Badges:** Small, pill-shaped components with a light blue tint (`rgba(0, 82, 204, 0.08)`) and bold `label-sm` text.
- **Input Fields:** White backgrounds (opaque) with a 1px grey-blue border. On focus, the border transitions to Primary Blue with a soft blue outer glow.
- **Dashboard Elements:** Utilize "Sparklines" and simplified data visualizations using the Primary Blue and a contrasting Teal for positive metrics.
- **Lists:** Clean rows with 16px vertical padding, separated by high-transparency dividers.