# Design cleanup

Status: approved
Branch: feature/design-cleanup

## Problem
The portfolio works, but it reads like a generic template. Most sections have a subtitle that repeats the heading, the same facts ("Cape Town", "looking for my first junior role") appear four times, and the styling uses common template tells: an orange glow behind the hero, a blurred see-through header, large soft shadows and a fade-up entrance animation. All photos are stock images, so nothing on the page is visibly mine. The hidden scrollbar also hurts usability.

## Who it's for
Hiring managers and recruiters who spend a minute or two on the site. They should come away with a clear sense of who I am and what I've built, not "another AI-made portfolio".

## Success criteria
- [ ] No section subtitle restates its heading; each fact about me appears at most twice (hero and contact).
- [ ] Hero glow, header blur and entrance animation are removed; shadows are reduced or gone.
- [ ] The browser scrollbar is visible, and there is no horizontal scroll at 320px, 800px or 1280px widths.
- [ ] Headings, nav links and buttons use sentence case.
- [ ] Lint and build pass; keyboard navigation and skip link still work; Lighthouse accessibility score is no lower than before.

## Scope
**In:**
- Copy edits in the hero, work, about, off-the-clock and contact sections.
- CSS changes for the hero, header, cards and global scrollbar.
- Sentence case for headings, nav links and buttons.

**Out (non-goals):**
- Live demo links for projects (separate intent, needs work in each project repo).
- CV download, CI workflow, new sections or a full rebrand.
- Replacing the stock photos (decided to keep them for now).
- Changing the font (decided to keep Inter).

## Risks
- Accessibility: removing visual weight must not drop contrast or focus styles.
- Showing the scrollbar may bring back the horizontal scroll flash; the overflowing element needs to be found and fixed rather than hidden.

## Open questions
- Resolved: keep the stock photos for now; switch to sentence case; keep Inter.
- Are the reviews in the Deep South Pizzeria carousel real customer reviews? (Affects that repo, not this change.)

## Design
- Files to change: `src/index.css`, `src/App.css`, `HomePage.jsx`, `WorkPage.jsx`, `AboutPage.jsx`, `OffTheClock.jsx`, `ContactPage.jsx`, `Footer.jsx`, `src/data/navLinks.js`.
- Data / API changes: none.
- UI:
  - **Copy.** Remove the subtitles under work, about and off the clock. Trim the contact subtitle to "Email is the quickest way to reach me." Cut the generic opening paragraph of About and start at "I learn best by building real things." Drop the final "looking for my first role" paragraph from About (it stays in the hero and contact). Remove the "Latest project" and "Real business" labels and the "More" heading.
  - **Section headings.** Without subtitles, headings move from small, centred and orange to larger and left-aligned, so they hold the section on their own.
  - **Template tells.** Remove the hero glow (`.hero::before`), the header blur (solid background instead), the box shadows on the hero photo and screenshots, the hero entrance animation and the button lift on hover.
  - **Scrollbar.** Remove the rules that hide it. Add `scrollbar-color` with a muted thumb on `--bg`; `color-scheme: dark` already makes it dark.
  - **Sentence case.** "Contact me", "View work", "View on GitHub", section titles "Work", "About", "Off the clock", "Contact", and nav links to match. The "tm" logo stays.
- Error and edge cases: find the element that caused the horizontal scroll flash (likely the nav at 320px) and fix its width instead of hiding the scrollbar. Keep `prefers-reduced-motion` handling for the smooth scroll. Keep the focus outline and skip link unchanged.
- Tests: no test runner in this project, and adding one is out of scope. Verify with `npm run lint`, `npm run build`, a manual check in the dev server at 320px, 800px and 1280px (no horizontal scroll, scrollbar visible and dark), a keyboard-only tab-through, and a Lighthouse accessibility run before and after.

## Outcome
_Filled in after shipping: what shipped, what we learned, follow-ups._
