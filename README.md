# FreshFold – Laundry Service Hero Page

A responsive Hero section for a laundry service web app, built with plain HTML and CSS (no frameworks).

## Files

| File | Purpose |
|------|---------|
| `index.html` | Page structure (Navbar + Hero section) |
| `style.css` | All styles and animations |

## How to Run

1. Download both files into the **same folder**
2. Open `index.html` in any browser

No build step, no dependencies, no internet needed (except for the Google Fonts link).

## CSS Concepts Used

| Concept | Where used |
|---------|-----------|
| `display: inline` | Navbar logo, links, user name |
| `display: inline-block` | Hero left/right divs, stats, button |
| `vertical-align: middle` | Centering hero divs vertically |
| `float: right` | User name pushed to right in navbar |
| `100vh / calc(100vh - 64px)` | Full-screen hero without scroll |
| `vw` units | Responsive padding and font size |
| `clamp()` | Fluid heading font size |
| CSS Variables (`--navy`, etc.) | Consistent color theming |
| `@keyframes` | slideUp, fadeIn, float animations |
| `::before` / `::after` | Decorative bubbles + vertical centering trick |

## Key Notes for Learning

- **No flexbox used in the navbar** — layout is achieved with `display: inline` and `float: right` as required
- **No flexbox used in the hero** — the two-column layout uses `display: inline-block` + `vertical-align: middle`
- **Viewport units** (`100vh`) make the hero exactly fill the screen height, preventing scroll
- The `font-size: 0` on `.hero-inner` removes the whitespace gap that appears between `inline-block` elements