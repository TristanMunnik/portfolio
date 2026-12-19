# Portfolio

Single-page React + Vite portfolio, deployed to Netlify from `main` (`npm run build`, publishes `dist/`).

## Commands
- `npm run dev`: local dev server
- `npm run lint`: ESLint, must pass before commit
- `npm run build`: production build, must pass before commit

## Structure
- One component per section in `src/components/`; shared nav links in `src/data/navLinks.js`.
- Colour tokens and global styles in `src/index.css`; section styles in `src/App.css`.
- Feature intents live in `docs/intent/` (template: `_template.md`).

## UI copy and style
- Sentence case for headings, nav links and buttons ("View work", not "view work"). The "tm" logo is the exception.
- Section headings are large and left-aligned and stand alone: no subtitle that restates the heading.
- Contact is the one centred section, as the end-of-page call to action.
- Say each fact about me once or twice at most (hero and contact), not in every section.
- No decorative glows, blurred glass, large drop shadows, entrance animations or hover lifts.
- Keep the browser scrollbar visible (dark via `color-scheme` and `scrollbar-color`). Fix overflowing elements instead of hiding scrollbars.
- No invented testimonials, logos, user counts or stats.

## Accessibility
- Keep the skip link, `aria-current` on the active nav link, visible focus outlines and real alt text.
- External links go through `ExternalLink.jsx` (new tab plus screen-reader hint).
- Check at 320px, 800px and 1280px for sideways scroll after layout changes.
