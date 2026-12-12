# Veyraq Web Redesign — Design System (Apple-Inspired Minimal Aesthetic)

## Color Tokens
- `--bg-base`: `#000000`
- `--bg-elevated`: `#0d0d0d`
- `--bg-card`: `#141416`
- `--bg-light`: `#f5f5f7`
- `--text-primary`: `#f5f5f7`
- `--text-muted`: `#86868b`
- `--text-dark`: `#1d1d1f`
- `--accent`: `#2997ff`
- `--border-dark`: `rgba(255, 255, 255, 0.10)`
- `--border-light`: `rgba(0, 0, 0, 0.08)`

## Typography & Layout
- Font stack: `-apple-system, BlinkMacSystemFont, "Inter", system-ui, sans-serif`
- Max container width: `1200px`
- Card corner radius: `18px` to `28px`
- Buttons: Pill (`999px`), `44px+` minimum mobile tap targets
- Frosted glass (`backdrop-filter: blur(20px)`) reserved strictly for navigation and overlays

## Motion
- Easing: `cubic-bezier(0.28, 0.11, 0.32, 1)`
- Micro-interactions: `200ms` | Reveals: `600ms–800ms`
- Animate only `transform` and `opacity`; full `prefers-reduced-motion` support