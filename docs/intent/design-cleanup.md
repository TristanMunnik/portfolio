# Design cleanup

Status: shipped
Branch: feature/design-cleanup

## Problem
The portfolio works, but it reads like a generic template. Most sections have a subtitle that repeats the heading, the same facts ("Cape Town", "looking for my first junior role") appear four times, and the styling uses common template tells: an orange glow behind the hero, a blurred see-through header, large soft shadows and a fade-up entrance animation. All photos are stock images, so nothing on the page is visibly mine. The hidden scrollbar also hurts usability.

## Who it's for
Hiring managers and recruiters who spend a minute or two on the site. They should come away with a clear sense of who I am and what I've built, not "another AI-made portfolio".

## Success criteria
- [x] No section subtitle restates its heading; each fact about me appears at most twice (hero and contact).
- [x] Hero glow, header blur and entrance animation are removed; shadows are reduced or gone.
- [x] The browser scrollbar is visible, and there is no horizontal scroll at 320px, 800px or 1280px widths.
- [x] Headings, nav links and buttons use sentence case.
- [x] Lint and build pass; keyboard navigation and skip link still work; Lighthouse accessibility score is no lower than before.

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
Shipped in PR #1, merged 2026-12-19.

**What shipped**
- Removed subtitles that restated their heading, the "Latest project" / "Real business" / "More" labels, and About's generic opening and repeated job-hunting line.
- Removed the hero glow, header blur, drop shadows, hero entrance animation and button hover lift. Section headings are larger and left-aligned; About skill labels are no longer spaced capitals.
- Sentence case for headings, nav links and buttons.
- Scrollbar visible again, styled dark with `scrollbar-color` (`color-scheme: dark` already set).
- Added a project `CLAUDE.md` recording the UI copy and style conventions.

**Verification**
- Lint and build pass. Automated headless Edge check: no horizontal scroll at 280, 300, 320, 375, 800 and 1280px. Visual check of every section at 1280px and 375px.
- After merge, on the live site: keyboard tab-through reaches the skip link first, then every link in page order, each with a visible 2px focus outline. Lighthouse (desktop Edge, 2026-12-19): accessibility 100, best practices 100, SEO 92, performance 76.

**What we learned**
- The hidden scrollbar was masking a real bug: `body { min-width: 320px }` overflowed once a classic scrollbar took ~15px. Removing the min-width fixed the cause; hiding the scrollbar only hid it.
- The re-check after code review found a second pre-existing overflow: the large email button was wider than the screen below ~300px. Checking narrower widths than the success criteria named was worth it.
- Headless Edge on Windows can't make a window narrower than ~500px and doesn't paint scrolls inside an iframe; measuring in a sized iframe and offsetting it worked for screenshots.
- Kept Contact centred on purpose as the end-of-page call to action.

**Follow-ups**
- Live demo links for projects (start with Deep South on Netlify). Next intent.
- GitHub Actions workflow running lint and build on every PR.
- Confirm whether the Deep South reviews carousel uses real customer reviews (that repo).
- Replace stock photos with my own when I have them; then drop the footer credits.
- CV download link.
- Add `public/robots.txt`: the SPA redirect currently returns `index.html` for `/robots.txt`, which costs SEO points.
- Logo link's accessible name ("Tristan Munnik, back to the top") doesn't include its visible text "tm" (label-in-name).
- Performance: hero photo is the LCP element and Google Fonts are render-blocking; consider preloading the hero image and self-hosting Inter.
- GitHub Pages also publishes this repo from `main` as raw source (blank page at tristanmunnik.github.io/portfolio); disable it or point it at a build.
