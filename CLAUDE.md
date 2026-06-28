# CLAUDE.md

Project memory for Claude Code. Read this before editing the project.

## Project context

- This is a small HTML/CSS test assignment for an internet-shop block.
- The selected block is a product catalog section for a fictional premium tea store: **Quiet Rituals**.
- The goal is to demonstrate taste, clean layout, typography, spacing rhythm, hover states and responsive design.
- The project must remain static: no build step, no JavaScript, no UI kits.
- See `README.md` for project overview and workflow notes.

## Tech constraints

- Use only plain HTML and CSS.
- Do not add Bootstrap, Tailwind, component libraries, icon libraries or external UI kits.
- Do not add JavaScript unless the user explicitly asks for it.
- Do not add external images; product visuals should stay decorative and CSS-based.
- Keep the project runnable by opening `index.html` directly in a browser.

## File structure

- `index.html` — semantic page structure and catalog content.
- `styles.css` — all visual styles, responsive rules and hover/focus states.
- `README.md` — human-readable project description and workflow.
- `CLAUDE.md` — instructions for Claude Code and future editing sessions.

## HTML guidelines

- Keep semantic structure: `main`, `section`, `article`, headings and buttons.
- Preserve accessible labels where they are already present.
- Do not replace real buttons with `div` elements.
- Product cards should remain consistent: media area, category, title, description, price and CTA.
- Keep Russian copy in the interface unless asked otherwise.

## CSS guidelines

- Use existing CSS custom properties for colors, shadows, radii and transitions.
- Keep the class naming close to the current BEM-like style.
- Prefer small, targeted changes over full rewrites.
- Preserve the calm premium visual direction: warm light background, soft shadows, rounded cards and restrained motion.
- Keep hover states noticeable but subtle.
- Keep `:focus-visible` states for keyboard accessibility.
- Do not hard-code repeated values if a suitable CSS variable already exists.

## Responsive behavior

- Desktop: spacious layout with a multi-column product grid.
- Tablet: reduce column count and keep comfortable gaps.
- Mobile: one-column cards, readable text sizes, compact but not cramped spacing.
- Before finalizing changes, check approximate widths: 1440px, 1024px, 768px and 375px.

## Review checklist before final answer

- The page opens without build tools.
- No horizontal scroll on mobile.
- Product cards have hover states.
- Buttons and chips have hover and focus-visible states.
- Typography hierarchy is clear.
- Spacing feels consistent across the header, filters and grid.
- CSS remains readable and not overcomplicated.

## Preferred Claude Code workflow

When making changes:

1. Inspect the existing files before editing.
2. Explain the intended change briefly.
3. Edit only the necessary parts.
4. After editing, summarize what changed and what should be checked visually.

Avoid large unrelated rewrites unless the user directly requests a redesign.
