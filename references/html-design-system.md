# HTML Design System

## Visual Direction

- Style：Dark mode SaaS dashboard + Glassmorphism。
- Gradient：`#6C5CE7 -> #00D2FF -> #FF4ECD`。
- Background：`#0B0F1A` / `#0E1117`。
- Card：`rgba(255,255,255,0.06)`。
- Border：`rgba(255,255,255,0.08)`。
- Radius：16-24px。
- Effects：soft glow shadow, hover lift animation, blurred glass cards。

## Layout

Use exactly:

```text
Hero -> Metrics -> Features -> Workflow -> Output Preview -> CTA
```

## Responsive Rules

- Use `width: min(1180px, calc(100% - 36px))` or equivalent.
- Cards must collapse to one column on mobile.
- Workflow may wrap or become one-column on small screens.
- Avoid fixed text widths that overflow.
- No external CDN, images, fonts, or JS libraries.

## Content Density

The dashboard should feel like a working SaaS strategy console, not a landing page. Use concise but substantial copy inside cards: objective, mechanism, metric, and action.
