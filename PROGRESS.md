# Portfolio Build Progress

_Last updated: 2026-11-24_

## Current stage

P4 + P5 (Contact, Footer and Certificates) are built; hand-testing is pending. The site is deployed on Vercel at https://rw-portfolio-psi.vercel.app (GitHub: rw-teoh/Portfolio). Next: replace placeholders with real content, then P6 (GitHub), P7 (image conversion), P8 (mini avatars), cleanup, SEO, audits and final docs.

An external review scored the site 53%. Its main advice was to replace every `[[PLACEHOLDER]]` value with real content.

## Completed

- P4: added the Contact section (`src/sections/Contact.tsx`), the footer (`src/components/Footer.tsx`) and the fixed contact strip (`src/components/ContactStrip.tsx`).
- P5: added the Certificates hash page at `#/certificates` (`src/pages/`), the certificate viewer pop-up (`src/components/CertificateViewer.tsx`) and `src/data/certificates.ts`.
- `npm.cmd run build` passed on 2026-11-24 (Vite 8.3.8, 2161 modules, about 288 kB JS / 88 kB gzipped); the earlier `TS6133` error for the unused `AreaInterests` declaration no longer appears.
- Deployed the site to Vercel (https://rw-portfolio-psi.vercel.app). Redeploy by pushing to `main`.
- Updated `README.md` and `PROGRESS.md` to match the current state.
- P3b: added the shared inline-SVG `SectionDecorations` component and data-driven Hero, About, Skills, and Projects placements; Education's existing three timeline dots now blink. Contact decoration remains for the separately staged Contact section; no Footer exists. (Footer has since been added in P4.)
- P3b: decorative animation is paused when its section is outside the viewport or the document is hidden; reduced motion leaves stars/dots static and hides planes.
- Build fix: restored the About interests chips by rendering the existing filtered localized values as a list; no content or style values were changed.
- Added accurate project documentation in `README.md`: feature status, exact dependency versions, Node requirements, setup commands, real project structure, content editing instructions, design tokens, localization, accessibility/testing guidance, limitations, planned deployment, and placeholder licence/credit sections.
- P2 README validation: read `package.json`, `package-lock.json`, `src` structure, localization files, data files, theme CSS, public avatar folders, and `PROGRESS.md`; no browser or terminal validation was run.
- Completed and approved the v10.1 design plan.
- Recorded approval to move the Hero from `src/components/Hero.tsx` to `src/sections/Hero.tsx` during the Hero part, not Part A.
- Read-only approved inspection measured supplied avatar PNGs at 3,691,018 bytes total.
- Read-only approved contrast calculations completed for the proposed warm-neutral theme and accents.
- Approved avatar conversion conditions: user obtains `cwebp`; verify only after user confirms it is present; dry-run file/width listing before conversion; conversion output is separate; source images remain untouched.
- Read-only Stage 1 inspection and plan approved.
- The temporary scaffold command initially used an unsafe Windows path and created `CUsersuserAppDataLocalTempportfolio-scaffold` inside the repository.
- The accidental folder was deleted manually in VS Code.
- Verified the folder was gone and protected root files remained present.
- Created a temporary scaffold outside the repository at `C:\Users\user\AppData\Local\Temp\portfolio-scaffold`.
- Copied only the approved scaffold files.
- Did not copy the template README or `.gitignore`.
- Confirmed existing `.gitignore` already ignores `node_modules/` and `dist`.
- Pinned and installed the approved Stage 2 dependencies.
- Package name changed to `solar-portfolio`.
- Added the Solar Amber design tokens and no-flash theme script.
- Added reusable button, container, heading and reveal/theme hooks.
- Added placeholder personal, skills, projects and GitHub data files.
- Implemented the localized manual Projects section and reusable project card; no GitHub fetching was added.
- Previous Projects horizontal scroll-snap carousel implementation is superseded.
- Reworked Projects as a permanent localized 3D ring for four or more projects, with simple layouts below four and a reduced-motion static list.
- Added five temporary PREVIEW ONLY ring fixtures with localized copy and alt text, two technology placeholders each, inline SVG thumbnails, and `#` links; remove them only in a separate step when requested.
- Resized the permanent 3D ring with fluid CSS custom properties and aria-hidden zero-layout measurement elements.
- Reserved a 72px right gutter for the fixed contact strip; heading is above the ring at every width.
- Ring revision 3 uses 200px cards, 115px radius and 70px lift at 320px, reaching 380px cards, 330px radius and 150px lift from 1280px upward.
- Ring revision 3 build passed; lint passed with no findings.
- Cascade fix: removed project-ring custom-property fallback declarations from the base theme block and covered widths below 320px with the `max-width: 359px` rule.
- Cascade fix validation: `npm.cmd run build` passed; `npm.cmd run lint` passed with no findings.
- Added an opaque ring-card surface with a pointer-transparent depth tint overlay; front cards have no tint and opacity remains 1.
- Solid-card tint overlay validation: `npm.cmd run build` passed; `npm.cmd run lint` passed with no findings.
- E1 fix pass: replaced cloud pseudo-elements with a measured scalloped SVG, fixed 72px player cards, and preserved/repaired rewind/forward focus.
- E1 fix-pass validation: `npm.cmd run build` passed; `npm.cmd run lint` passed with no findings.
- E1 cloud fix 2: ported the puffed irregular SVG outline generator, applied 36px safe padding, and made player/bar content shrink inside narrow clouds.
- Repaired the cloud size effect placement and reran final build/lint validation.
- E1 cloud fix 2 final validation: `npm.cmd run build` passed; `npm.cmd run lint` passed with no findings. (The earlier "validation pending" note is superseded by this line.)
- E1-b: under-player cloud expansion and fluid desktop/mobile cloud sizing implemented.
- E1-b final validation: `npm.cmd run build` passed; `npm.cmd run lint` passed with no findings.
- E1-b feedback: 72px gutter retained, minimum cloud width lowered to 200px, and available-width clouds now wrap player controls below 200px of timeline width.
- E1-b minimum cloud width reduced to 200px with the 200px anchor; narrower columns use their actual available width and 240px-anchor metrics.
- E2 corner menu: desktop half-fan/active-pill, hysteresis, mobile hamburger fan, heading focus and 400ms leave delay implemented.
- E2 final validation: `npm.cmd run build` passed; `npm.cmd run lint` passed with no findings.
- E2-b: removed the hamburger and obsolete mobile list; the active-section pill now opens a measured half-circle fan on desktop/tablet and quarter-circle fan on phones.
- E2-b: pill dimensions are remeasured by `ResizeObserver`, `document.fonts.ready`, `loadingdone`, language changes and viewport resizing.
- E2-b: retained 120px/40px scroll hysteresis, 400ms pointer-leave delay, Escape/outside-click closing, destination-heading focus, DOM order, and Contact's existing link behavior.
- E2-b: replaced the old +120px Home reserve with 60px desktop, 64px tablet and 72px phone reserves; the sticky header's 72px is already in document flow.
- E2-b: checked the header and its ancestors for clipping rules; none clip the fan. The Hero's `overflow: hidden` is on a following sibling.
- E1 Education redesign: converted entries to compact player cards with accessible detail clouds, start/end periods, looping rewind/forward controls and reduced-motion period dots.
- Fixed the Education outside-click/Escape effect dependency before final lint validation.
- E1 final validation: `npm.cmd run build` passed; `npm.cmd run lint` passed with no findings.
- Added the localized Education timeline section with UTAR Year 1 real values and placeholder-only remaining entries.
- Made existing skill cards float with subtle irregular motion and pause/hover lift, preserving non-interactive behavior and all skill content.
- Part G final validation: `npm.cmd run build` passed; `npm.cmd run lint` passed with no findings.

## In progress

- Content lock: Projects and Certificates boxes shown as grey "Locked" cards, controlled by `LOCK_PROJECTS` and `LOCK_CERTIFICATES` in `src/lib/config.ts`. Use a Lucide `Lock` icon (no emoji) and no `filter` effects, to match the design rules.
- Hand-testing P4 and P5: Contact section, footer, Certificates links, Back button, reload on `#/certificates`, and opening a certificate pop-up.
- Replacing `[[PLACEHOLDER]]` values and `PREVIEW ONLY` content with real details.
- The optional third social link is Personal website and remains unconfigured.

## Validation

- Latest: `npm.cmd run build` passed on 2026-11-24 after P4 + P5.
- `npm.cmd run lint`: not yet re-run after P4 + P5.
- 320px overflow check: pending. An earlier run used a 230px viewport, which made the result unusable. Re-run with the viewport set to exactly 320px and confirm `innerWidth` prints 320.
- E2-b (earlier): lint passed with the `AreaInterests` warning in `src/sections/About.tsx`, and the build was blocked by the matching `TS6133` error. Resolved: the build now passes.
- P3b targeted lint: `npm.cmd run lint -- src/components/SectionDecorations.tsx src/sections/Hero.tsx src/sections/About.tsx src/sections/Skills.tsx src/sections/Projects.tsx src/sections/Education.tsx` exited 0 with the `AreaInterests` warning in `src/sections/About.tsx` (since resolved).
- P3b source size: 5,488 UTF-8 bytes of TSX (shared component plus new section imports, placement arrays and render lines) and 1,667 UTF-8 bytes of decoration CSS; bundle/gzip size was not measured.
- P3b browser verification remains manual: theme, reduced-motion and overlap checks at 360, 768, 1024, 1286 and 1440px were not run.
- About interests build fix: `npm.cmd run build` passed (Vite production build completed); `npm.cmd run lint` passed with no findings.
- Navigation validation: `npm.cmd run build` and `npm.cmd run lint` passed.
- Part B, C, D and E final validation: `npm.cmd run build` and `npm.cmd run lint` passed with no findings.
- Revised Part F 3D ring build passed; lint passed with no findings.
- Ring size revision: build passed; lint passed with no findings.
- Ring size revision 2: cards enlarged with piecewise continuous CSS ranges; heading remains at the smaller h2 size and the side-by-side breakpoint is 1235px.
- Ring size revision 2 build passed; lint passed with no findings.
- Revised Part F validation: `npm.cmd run build` passed; `npm.cmd run lint` passed with no findings.

### Design change request v10.1 — Part A validation

- `npm.cmd run build` passed after fixing an initial JSX-in-`.ts` error.
- `npm.cmd run lint` passed with no findings after separating the language context hook.

## Pending

- Remove the five temporary PREVIEW ONLY entries from `src/data/projects.ts` after a separate request.
- Finish and hand-test P4 and P5.
- P6: GitHub integration.
- P7: image conversion (see Deferred items).
- P8: mini avatars.
- Cleanup, SEO, audits, final docs.
- Testing and deployment preparation (initial deployment done; redeploy after the next push).

## Decisions

- Theme: light first visit using `#EDE8E0`; saved choice in `localStorage`, applied before first paint.
- Palette: warm-neutral light/dark tokens and approved accent set from v10.1.
- Navigation: hash anchors.
- Tailwind: v4 with the Vite plugin.
- Languages: English default, Simplified Chinese and German; typed dictionaries, no i18n package.
- React Icons deferred/not planned for the redesign; custom SVGs for contact marks.
- Playwright deferred to Stage 5.
- Avatar originals stay unchanged; any WebP conversion requires a dry run and separate approval.
- Deploy to Vercel before finishing the remaining phases. Placeholder content stays public until it is replaced.

## Stage 3: Navigation

- Added a sticky, responsive single-page navigation bar.
- Added active-section tracking, hash links, navigation Escape handling and focus management.
- Moved the theme toggle into the navigation bar.
- Added the approved Solar Amber SVG favicon placeholder.
- The original navigation and first Hero version are superseded by design change request v10.1.

## Design change request v10.1

- Part A completed: added the approved warm-neutral tokens, subtle CSS-only background, light-first theme persistence, and typed English/Simplified Chinese/German dictionary foundation.
- Theme and language choices are applied before first paint when saved values exist; light and English are the defaults.
- Personal Hero text now has language-specific placeholders in `src/data/personalInfo.ts`.
- Part C moved the old Hero to `src/sections/Hero.tsx`, added avatar data, interest controls, the fixed contact strip, and Scroll down/Certificates links.
- Original PNG avatars remain in use. No conversion or `index.html` preload was added.

## Deferred items

- Before replacing the placeholders, review feedback (53%) says the highest priority is real content: replace or remove the five PREVIEW ONLY entries in src/data/projects.ts (real projects need real links, thumbnails with width, height and alt text, and at least four projects for the ring). Search the whole project for 'PREVIEW ONLY' and '[[' and confirm both return nothing unexpected.
- Add this portfolio itself as one of the real projects.
- Replace all [[PLACEHOLDERS]] with my real details (`index.html`, `personalInfo.ts`, `education.ts`, `skills.ts`, `github.ts`, README credits), then run the leftover "[[" check.
- 3D avatar (Part K): do not start until I say a GLB file is ready. I need to get or commission a model first.
- P7: convert avatar PNGs to optimized WebP copies (cwebp setup and dry run), then switch src/data/avatar.ts.
- P8: mini avatars.
- Rabbits pose image is missing.
- Decide whether the navbar initials logo stays visible at 801-1100px.
- Native-speaker check of the Chinese and German interface text.
- Configure the GitHub username and hide list (P6).
- Add real certificates and projects, then unlock the Projects and Certificates boxes.
- Add a README screenshot and a licence/credits decision.
- Run Lighthouse on the production build and test Firefox, Safari and Edge manually.
- Open Graph image URL and SEO metadata; redeploy to Vercel after the next push.