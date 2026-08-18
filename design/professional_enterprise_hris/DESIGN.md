---
name: Professional Enterprise HRIS
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#444653'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#757684'
  outline-variant: '#c4c5d5'
  surface-tint: '#3755c3'
  primary: '#00288e'
  on-primary: '#ffffff'
  primary-container: '#1e40af'
  on-primary-container: '#a8b8ff'
  inverse-primary: '#b8c4ff'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#4c2e00'
  on-tertiary: '#ffffff'
  tertiary-container: '#6b4200'
  on-tertiary-container: '#ffa929'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dde1ff'
  primary-fixed-dim: '#b8c4ff'
  on-primary-fixed: '#001453'
  on-primary-fixed-variant: '#173bab'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#ffb95f'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 32px
  max-width: 1440px
---

## Brand & Style
The design system is engineered for high-density information management within an enterprise context. The brand personality is **Reliable, Systematic, and Precise**. It balances the authoritative nature of human resources with a modern, user-centric approachability.

The aesthetic follows a **Corporate Modern** style, characterized by a structured layout, purposeful whitespace, and a refined color palette. The goal is to reduce cognitive load for HR administrators while providing employees with a sense of stability and transparency. Visual clarity takes precedence over decorative flair, ensuring that data-heavy interfaces remain legible and actionable.

## Colors
The palette is anchored by **Deep Corporate Blue**, used for primary actions, navigation, and brand reinforcement to evoke trust. 

*   **Primary (#1E40AF):** Used for key CTAs, active navigation states, and primary headers.
*   **Success/Approved (#10B981):** Utilized for positive status indicators, completion states, and "Save" actions.
*   **Warning/Pending (#F59E0B):** Reserved for attention-required states, pending approvals, and cautionary alerts.
*   **Neutral (#64748B):** Applied to secondary text, icons, and borders to maintain a calm visual hierarchy.
*   **Background (#F8FAFC):** A cool-toned off-white that provides enough contrast for white cards to pop.

## Typography
This design system utilizes **Inter** for its exceptional legibility and systematic weight distribution. 

The type hierarchy is designed for scanning. Headers use semi-bold and bold weights with slight negative letter spacing to feel tight and authoritative. Body text defaults to `body-md` (14px) for data density in tables and forms, while `body-lg` is reserved for prose and dashboard summaries. Labels use a slightly heavier weight and uppercase transform to distinguish metadata from content.

## Layout & Spacing
The layout follows a **Fixed-Fluid Hybrid** model. Navigation and sidebar components are fixed, while the content area utilizes a fluid grid with a maximum container width of 1440px to prevent excessive line lengths on ultra-wide monitors.

A strict **4px baseline grid** governs all spacing.
*   **Tables:** Use a condensed vertical rhythm (8px padding) to maximize data visibility.
*   **Forms:** Use a 24px vertical gap between form groups to ensure clear separation.
*   **Margins:** 32px on desktop provides "breathability" around card containers, emphasizing a clean, modern feel.

## Elevation & Depth
This design system uses **Tonal Layering** combined with **Ambient Shadows** to create a structured hierarchy.

1.  **Level 0 (Background):** #F8FAFC - The base canvas.
2.  **Level 1 (Cards/Surface):** White surface with a 1px border (#E2E8F0) and a very soft, diffused shadow (0 1px 3px rgba(0,0,0,0.05)).
3.  **Level 2 (Dropdowns/Modals):** White surface with a more pronounced shadow (0 10px 15px -3px rgba(0,0,0,0.1)) to indicate temporary interaction layers.

Avoid heavy shadows or dark outlines. Depth should be subtle, relying more on background/surface color contrast than dramatic lighting effects.

## Shapes
The shape language is **Soft** and professional. A standard radius of 4px (0.25rem) is applied to buttons, input fields, and checkboxes to maintain a disciplined, "engineered" look. Larger containers like cards use 8px (0.5rem) to soften the overall appearance of the dashboard. Complete circles are reserved exclusively for avatars and status pips.

## Components
### Buttons
*   **Primary:** Solid #1E40AF with white text. 4px border radius.
*   **Secondary:** White background, 1px border (#CBD5E1), text #1E40AF.
*   **Ghost:** Transparent background, text #64748B, used for less frequent actions.

### Status Badges
Badges use a "Tinted" style: a 10% opacity background of the status color with a 100% opacity text color (e.g., Success: Background #D1FAE5, Text #10B981). Badges are pill-shaped.

### Data Tables
Tables are the heart of the system. Rows have a 1px bottom border (#F1F5F9). Header cells use `label-md` typography with a subtle background tint (#F8FAFC). Row hover states use #F1F5F9 to assist in horizontal eye-tracking.

### Input Fields
Inputs use a white background, 1px #CBD5E1 border, and a 4px radius. On focus, the border transitions to #1E40AF with a 2px soft outer glow.

### Cards
Cards are the primary container for all content. They must have a 1px #E2E8F0 border and the Level 1 shadow. Headers within cards should be separated by a subtle divider line.