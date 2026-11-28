---
name: minimalist-ui
description: Enforce strict monochrome grey minimalist UI rules, hand-crafted Iconoir bare grey unique icons, zero AI-drawn SVGs, zero emojis, maroon-red delete buttons, colorless standard buttons, and responsive alignment across mobile and mobile desktop-mode viewports. Use whenever creating, editing, or styling any Razor view, partial, layout, button, card, or form.
---

# Minimalist Monochrome Grey UI

## 1. Color & Visual Discipline
- **Grey Monochrome Only:** Keep the entire interface strictly grey and neutral monochrome (white, black, and neutral grey shades) until the user explicitly specifies a color or custom design.
- **No Unsolicited Styling:** Do not add random designs, decorative gradients, background tints, or colorful accents on your own.

## 2. Icons & Zero Emojis
- **Locked Hand-Crafted Library (Iconoir):** Use **Iconoir** (`iconoir` CSS icon font via `iconoir.css` / local `wwwroot/lib/iconoir` or official Iconoir SVG assets) exclusively for all icons so every icon looks human-crafted, architectural, and distinct from generic AI templates.
- **No AI-Drawn SVGs or Generic Defaults:** Never write raw inline `<svg>` icon paths from scratch, and never use overused default libraries such as `bootstrap-icons`, `lucide`, `heroicons`, or `font-awesome`.
- **Unique Bare Grey Icons:** Assign a distinct, semantically accurate icon to every action, menu item, or section - never recycle the same icon for different functions. Render all icons in plain neutral grey only (`#737373`) with uniform stroke weight (`1.75`) and size (`18px`-`20px`), with zero background color, circle, or box fill behind them.
- **Strict Zero-Emoji Rule:** Never use emojis anywhere in the UI, headings, labels, buttons, placeholders, or messages.

## 3. Cards & Badges
- **No Unrequested Badges:** Do not add badges, pills, or status tags unless explicitly requested by the user.
- **No Card Background Colors:** Do not apply background fill colors to cards unless explicitly instructed. Keep cards flat and clean using minimal borders or spacing only.

## 4. Button Rules
- **Delete Buttons:** Style delete or destructive action buttons in **maroon red** (`#800000` / deep maroon) paired with an Iconoir trash/delete icon.
- **All Other Buttons:** Keep every other button completely colorless (neutral grey/black/white text and subtle neutral border only). Never use blue, green, or bright accent colors on standard buttons unless instructed.

## 5. Responsive & Alignment Guardrails
- **Mobile & Mobile Desktop-Mode Fit:** Every Razor page must fit cleanly on any phone screen width, inside mobile browsers, and remain properly aligned without horizontal overflow even when the phone browser is switched to **Desktop Mode**.
- **Re-Align on Every Addition:** Whenever adding new elements, buttons, inputs, or sections, check and adjust the surrounding layout immediately so alignment stays clean across mobile and desktop viewports.
