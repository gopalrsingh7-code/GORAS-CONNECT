# GORAS CONNECT — Premium Liquid Glass Design Foundation

**Version:** 1.0  
**Branch:** `design/premium-liquid-glass-foundation`  
**Status:** Added as an isolated foundation; existing pages are not yet modified to import it.

## Design direction

- Visual language: premium liquid glass, calm cosmic atmosphere, subtle glow, restrained gradients.
- Homepage direction: Universe Gateway rather than a feed-first landing page.
- Responsive target: Android-first mobile, tablet and desktop.
- Accessibility: visible keyboard focus, readable muted text, reduced-motion support, semantic link/button patterns.
- Dependency policy: no external CSS framework, icon package, font CDN or paid API required.

## Theme names

The six design-system theme hooks are:

1. Sunrise
2. Daylight
3. Sunset
4. Twilight
5. Moonlight
6. Deep Dark

The existing site's current theme labels and behavior will be reconciled during the homepage integration step. No existing theme has been removed.

## CSS file

`assets/css/goras-design-system.css`

The stylesheet uses a `gc-` namespace to avoid unintentionally overriding legacy styles. Main building blocks include:

- `gc-shell`, `gc-section`, `gc-topbar`
- `gc-glass`, `gc-card`, `gc-universe-grid`
- `gc-button`, `gc-pill`, `gc-quick-grid`
- `gc-mobile-nav`

## Integration example

Add this to a page only when that page is intentionally migrated:

```html
<link rel="stylesheet" href="assets/css/goras-design-system.css">
<body class="gc-universe" data-gc-theme="deep-dark">
```

For a page inside a nested folder, adjust the relative stylesheet path accordingly.

## Safety and scope

- This commit adds a new stylesheet and does not replace `index.html` or any existing page.
- Existing main branch remains untouched.
- Work is isolated on `design/premium-liquid-glass-foundation`.
- No authentication, database, cloud storage, real messaging or AI backend is implied by this visual foundation.
- Theme persistence and functional theme switching will be implemented and tested during integration, not assumed from CSS alone.

## Next step

Integrate this foundation into the Universe Gateway homepage on the same design branch, while preserving existing routes and demo behavior.
