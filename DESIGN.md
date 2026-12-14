# Design

Two pages with one visual system:

| Page | For | Hero background |
|------|-----|-----------------|
| `index.html` | Job applications (CV-style portfolio) | Moving grid (CSS) |
| `client.html` | Clients who want a website built | Dot network (canvas) |

Shared files: `style.css` (base theme, from the original androjovi.github.io), `script.js` (typing effect, nav scrollspy, reveal on scroll, year). Each page adds its own styles in an inline `<style>` block in `<head>`.

## Colors

Dark theme only. Defined as CSS variables in `style.css` `:root`.

| Token | Value | Use |
|-------|-------|-----|
| `--bg` | `#090D16` | Page background |
| `--bg-alt` | `#0B111C` | Alternating sections |
| `--panel` / `--panel-2` | `#121A2A` / `#0F1726` | Cards, panels |
| `--border` / `--border-soft` | `#1F2A3D` / `#182233` | Card borders, dividers |
| `--text` | `#E7ECF4` | Main text |
| `--text-dim` | `#93A0B4` | Body copy, descriptions |
| `--text-faint` | `#5B6779` | Labels, captions |
| `--accent` | `#E8A33D` (gold) | Primary buttons, eyebrows, icons, highlights |
| `--online` | `#45C9B0` (teal) | Status, "available", collaboration button, links in dot network |

Rule of thumb: gold = main action and brand, teal = live/available/secondary action.

## Typography

Google Fonts, loaded in `<head>`.

- **Space Grotesk** (`--font-display`): names, section titles, card titles, stats.
- **Inter** (`--font-body`): paragraphs.
- **JetBrains Mono** (`--font-mono`): eyebrows, nav links, tags, buttons, labels.

Section titles use `clamp()` so they scale with the screen.

## Layout

- Container max width 1180px, side padding 32px (20px on phones).
- Every section: `padding: 64px 0` (overridden inline so gaps are equal everywhere).
- Section header: eyebrow (`01 / Career`) → title → optional subtitle, 32px below.
- Sections alternate `--bg` and `--bg-alt`; some use `.section-glow` (faint gold top-left, teal bottom-right gradient) to break the pattern.
- Breakpoints: 960px (3 → 2 columns), 820px, 720px (navbar simplified), 640px (1 column, compact nav).

## Components

| Component | Class | Notes |
|-----------|-------|-------|
| Navbar | `.navbar` | Fixed, blurred background on desktop, solid on phones (blur is slow on cheap phones). Phones: smaller links, scroll sideways if needed. `client.html` hides the logo on phones and shows it above the headline (`.hero-logo`). |
| Buttons | `.btn-primary` (gold), `.btn-ghost` (outline), `.btn-hire` (teal with pulse dot) | `.btn-hire` is only for links to `client.html`. |
| Tech stack panel | `.stack-panel` | Two columns, names only, no percentages. Edit under `<!-- EDIT: skills -->`. |
| Stats row | `.stats` | `index.html` hero. Numbers count up from 0 (`data-count`, `data-suffix`). Update "14 projects" by hand. |
| Timeline (career) | `.timeline` | `index.html`. Vertical line, gold square markers. |
| Timeline (process) | `.steps` | `client.html`. Horizontal with numbered circles, vertical on phones. |
| Project card | `.project-card` | Screenshot (`img/…`, lazy loaded) or `.thumb-dummy` code icon when there is no image. |
| Service card | `.svc` | Icon box + title + text. Lifts on hover, icon turns teal. Cards fade in one by one. |
| Testimonial | `.testi` | Stars → quote → username at the bottom. No dates. Quotes kept in original Indonesian. |
| Contact list | `.contact-row` | Label + value rows with pulse dots. |

## Motion

- Hero `index.html`: grid moves down 48px every 6s, moved with `transform` (GPU), faded at edges with a mask.
- Hero `client.html`: up to 90 gold dots linked by teal lines within 130px, on `<canvas>`. Only rebuilt when the width changes (so the phone address bar does not restart it).
- Reveal on scroll: `.reveal` fades and slides in; staggered with inline `transition-delay`.
- Hover: cards lift a few pixels; no glows.
- `prefers-reduced-motion`: all animations stop (from `style.css`); dots and stats stay still.

## Images

- Screenshots live in `img/`, taken from the PDF portfolio.
- Projects without a picture use the `.thumb-dummy` icon. To add a picture, replace that `<div>` with `<img loading="lazy" decoding="async" src="img/name.png" alt="...">`.
- Check screenshots for internal data (server IPs, customer data) before publishing.

## Content rules

- English UI copy; testimonials stay in their original language.
- No partner logos or "integrated with" lists (no permission). Partner names appear only inside project descriptions.
- `client.html` uses the short name "Jovianro"; `index.html` uses the full name.
- Favicon: gold `J_` on dark rounded square, inline SVG data URI in both pages.
