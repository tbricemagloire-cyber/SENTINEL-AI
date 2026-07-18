---
name: SENTINEL AI
colors:
  surface: '#131315'
  surface-dim: '#131315'
  surface-bright: '#39393b'
  surface-container-lowest: '#0e0e10'
  surface-container-low: '#1b1b1d'
  surface-container: '#1f1f21'
  surface-container-high: '#2a2a2c'
  surface-container-highest: '#353437'
  on-surface: '#e4e2e4'
  on-surface-variant: '#c1c6d7'
  inverse-surface: '#e4e2e4'
  inverse-on-surface: '#303032'
  outline: '#8b90a0'
  outline-variant: '#414755'
  surface-tint: '#adc6ff'
  primary: '#adc6ff'
  on-primary: '#002e69'
  primary-container: '#4b8eff'
  on-primary-container: '#00285c'
  inverse-primary: '#005bc1'
  secondary: '#ffbc7c'
  on-secondary: '#4b2800'
  secondary-container: '#fe9400'
  on-secondary-container: '#633700'
  tertiary: '#aac7ff'
  on-tertiary: '#003064'
  tertiary-container: '#3e90ff'
  on-tertiary-container: '#002957'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#004493'
  secondary-fixed: '#ffdcbf'
  secondary-fixed-dim: '#ffb874'
  on-secondary-fixed: '#2d1600'
  on-secondary-fixed-variant: '#6a3b00'
  tertiary-fixed: '#d6e3ff'
  tertiary-fixed-dim: '#aac7ff'
  on-tertiary-fixed: '#001b3e'
  on-tertiary-fixed-variant: '#00468d'
  background: '#131315'
  on-background: '#e4e2e4'
  surface-variant: '#353437'
typography:
  display-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Geist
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
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 10px
    fontWeight: '500'
    lineHeight: 14px
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 34px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 12px
  edge_margin: 16px
---

## Brand & Style
The design system is engineered for high-stakes security environments, prioritizing clarity, authority, and technological sophistication. It targets security professionals and facility managers who require instantaneous data processing and unwavering reliability.

The aesthetic follows a **Modern Corporate** direction with **Glassmorphism** accents. The UI evokes a "Command Center" feel—highly structured but with depth and translucency that suggests a sophisticated, multi-layered AI processing engine behind the glass. Every element is designed to feel precise, low-latency, and robust.

## Colors
The palette is rooted in a "Deep Space" dark mode to reduce eye strain during long surveillance shifts and to make video feeds pop. 

- **Primary (Electric Blue):** Used for active states, recognition highlights, and "Safe" status indicators.
- **Secondary (Caution Orange):** Reserved strictly for alerts, motion detection warnings, and high-priority system notifications.
- **Neutral (Slate Grays):** A scale of cool-toned grays used for structural elements, keeping the interface receding so content remains the focus.
- **Glass Surfaces:** Semi-transparent layers used for overlays and floating controls to maintain situational awareness of the background video feed.

## Typography
The typography system balances technical precision with high readability. 

- **Geist** is used for headlines to provide a sharp, geometric, and developer-centric feel.
- **Inter** handles all body copy and descriptions, ensuring maximum legibility across different screen densities.
- **JetBrains Mono** is utilized for metadata, timestamps, and camera coordinates. The monospaced nature of the font ensures that numerical data (like timestamps) remains stable and aligned during real-time updates.

## Layout & Spacing
This design system utilizes a **Fixed Grid** on mobile and a **Fluid 12-column Grid** on tablet/desktop. 

The vertical rhythm is based on a 4px baseline grid to accommodate dense data displays. In camera-view modes, the layout maximizes the viewport with "Edge-to-Edge" video containers, while controls are floating glass modules. On dashboards, use a 16px internal gutter to separate data cards. Information density should be high but organized, favoring a "Bento Box" arrangement for camera previews.

## Elevation & Depth
Depth is communicated through **Backdrop Blurs** and **Tonal Stacking**. 

- **Level 0 (Base):** Pure Black (#000000). The foundation for all video feeds.
- **Level 1 (Surface):** Deep Slate (#1C1C1E). Used for sidebars and persistent navigation.
- **Level 2 (Float):** Semi-transparent Glass (Background Blur: 20px, Opacity: 70%). Used for contextual menus and over-video controls.
- **Outlines:** Instead of heavy shadows, use 1px inner borders with low-opacity white (12%) to define edges. This mimics the look of high-end optical equipment.

## Shapes
The design system uses a **Soft (0.25rem)** roundedness approach. This provides a balance between the clinical sharpness of industrial software and the modern approachability of a consumer-grade application. 

- **Containers/Cards:** 4px radius.
- **Action Buttons:** 8px (rounded-lg) for better tap targets and visual distinction.
- **Recognition Frames:** Use "Corner Brackets" rather than full boxes to highlight faces without obscuring the video feed.

## Components
- **Buttons:** Primary buttons use a solid Electric Blue fill. Secondary buttons use a glass background with a subtle 1px border. Critical "Stop" or "Alert" actions use the Caution Orange.
- **Status Chips:** Small, high-contrast pills. "Live" chips feature a pulsing 4px dot indicator.
- **Camera Cards:** Feature a header with JetBrains Mono metadata (FPS, Bitrate, Resolution) and a 4px corner radius.
- **Input Fields:** Dark background with a focus ring in Primary Blue. Labels are always positioned above the field in uppercase JetBrains Mono.
- **Recognition Markers:** Faces are framed with 2px thick corner brackets in Primary Blue (Recognized) or Neutral Gray (Unknown). Metadata tags appear immediately below the bracket.
- **Scanning Line:** A horizontal gradient bar with a subtle glow that moves vertically across face recognition active zones to provide visual feedback of processing.