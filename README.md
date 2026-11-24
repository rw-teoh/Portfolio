# Rei Wen Portfolio

A multilingual personal portfolio for presenting software engineering education, skills, interests, projects, certificates, and learning history. The site uses a warm-neutral visual system with light and dark themes.

**Live site:** https://rw-portfolio-psi.vercel.app

## Status

_Last updated: 2026-11-24_

### Built

- Responsive single-page portfolio, deployed on Vercel
- Saved light/dark theme preference
- English, Simplified Chinese, and German language dictionaries
- Hero section with avatar poses and interest controls
- About, Skills, Projects, and Education sections
- 3D Projects ring
- Education player-style timeline with looping controls
- Measured navigation fan menu
- Fixed contact strip
- Contact section and footer
- Certificates page at `#/certificates` with a certificate viewer pop-up
- Keyboard focus and reduced-motion behavior

### In progress

- Replacing all `[[PLACEHOLDERS]]` and `PREVIEW ONLY` content with real details
- Locking the Projects and Certificates boxes until real content is approved (see [Content lock](#content-lock))
- Hand-testing the Contact section, footer, and certificates page

### Planned

- Real GitHub repository data
- Image conversion to optimised formats
- Mini avatars
- SEO metadata and Open Graph image
- Lighthouse, accessibility, and cross-browser audits
- 3D avatar support
- Decorative animations

## Features

- **Themes:** Light first, with dark as an alternative. The choice is saved in `localStorage` and applied before first paint.
- **Languages:** English, Simplified Chinese, and German, managed by typed dictionaries without an i18n dependency.
- **Hero:** Localized introduction, typing phrases, avatar poses, interest buttons, certificates link, and fixed contact links.
- **About:** University, programme, academic year, interests, career direction, and learning focus.
- **Skills:** Six localized skill categories.
- **Projects:** Permanent 3D ring when at least four entries exist, with a simple layout below four entries and a reduced-motion static list.
- **Education:** Compact player cards with expandable outlined detail clouds, period bars, and rewind/forward controls.
- **Certificates:** A hash-routed page (`#/certificates`) listing certificates, with a viewer pop-up for each one. Reloading on the hash route works without extra hosting setup.
- **Contact and footer:** A dedicated Contact section, a fixed contact strip, and a site footer.
- **Navigation fan:** Measured active-section pill that expands into a fan, with Escape, outside-click, heading-focus, and scroll-hysteresis behavior.
- **Accessibility:** Native controls, live announcements, visible focus styles, keyboard project ring navigation, and reduced-motion fallbacks.
- **Motion:** Custom cubic-bezier easing is used for intentional transitions; no linear or default `ease-in-out` curves are used for portfolio interactions.

## Tech stack

Exact versions from `package.json`:

| Package                | Version |
| ---------------------- | ------- |
| React                  | 19.3.1  |
| React DOM              | 19.3.1  |
| Vite                   | 8.3.8   |
| Tailwind CSS           | 4.3.5   |
| `@tailwindcss/vite`    | 4.3.5   |
| `@vitejs/plugin-react` | 6.3.0   |
| TypeScript             | 7.0.2   |
| Oxlint                 | 1.90.0  |
| Lucide React           | 1.77.0  |
| `@types/react`         | 19.3.0  |
| `@types/react-dom`     | 19.3.0  |
| `@types/node`          | 24.19.2 |

No i18n library, additional icon library, or browser-testing package is added.

## Getting started

The pinned Vite 8.3.8 package requires Node.js `^20.19.0` or `>=22.12.0`.

### Windows PowerShell

Use npm commands normally. If PowerShell script execution blocks `npm.ps1`, use `npm.cmd`:

```
npm.cmd install
npm.cmd run dev
npm.cmd run build
npm.cmd run preview
npm.cmd run lint
```

### Commands

| Purpose                          | npm command       |
| -------------------------------- | ----------------- |
| Install from `package-lock.json` | `npm install`     |
| Start development server         | `npm run dev`     |
| Production build                 | `npm run build`   |
| Preview production build         | `npm run preview` |
| Lint source                      | `npm run lint`    |

## Project structure

```
.
├── public/
│   └── avatar/             # Theme default images, expressions, and interest poses
├── src/
│   ├── components/         # Layout, navigation, cards, icons, certificate viewer, contact strip, footer
│   ├── data/               # Personal, avatar, certificates, education, skills, projects, and GitHub data
│   ├── hooks/              # Theme and reveal behavior
│   ├── i18n/               # Typed dictionaries and language context
│   ├── lib/                # Navigation fan geometry and shared config
│   ├── pages/              # Certificates page
│   └── sections/           # Hero, About, Skills, Projects, Education, and Contact
├── index.html              # HTML metadata, theme bootstrap, and application entry
├── package.json            # Scripts and exact dependency versions
└── package-lock.json       # npm dependency lockfile
```

## Editing content

### Personal information

Edit `src/data/personalInfo.ts`:

- English and base personal fields live in `personalInfo`.
- English, Simplified Chinese, and German hero/About data live in `personalInfoByLanguage`.
- Replace `[[UPPER_SNAKE_CASE]]` values only when real approved data is available.

Also update the title, description, and Open Graph tags in `index.html`.

### Skills

Edit `src/data/skills.ts`. Each category contains a stable `id` and skill objects:

```
{ id: 'skill-placeholder-1', name: '[[SKILL_NAME_1]]' }
```

- Add a skill: insert an object in the appropriate category.
- Edit a skill: replace its `name`.
- Remove a skill: delete its object.

### Projects

Edit `src/data/projects.ts`. A project uses this shape:

```
{
  id: 'stable-project-id',
  title: { en: 'Title', 'zh-Hans': '标题', de: 'Titel' },
  description: { en: 'Description', 'zh-Hans': '说明', de: 'Beschreibung' },
  technologies: ['Technology'],
  image: {
    src: '/project-thumbnail.webp',
    width: 320,
    height: 180,
    alt: { en: 'Alt text', 'zh-Hans': '替代文本', de: 'Alt-Text' }
  },
  repositoryUrl: 'https://example.invalid/repository',
  demoUrl: 'https://example.invalid/demo'
}
```

Five entries beginning with `PREVIEW ONLY` are temporary fixtures. Delete or replace them with real projects. Delete an entry to remove it from the section. Keep intrinsic image dimensions and localized alt text.

### Education

Edit `src/data/education.ts`. Replace `[[EDU_*]]` values for the three entries. `startYear`, `endYear`, institution, period, programme, and achievements accept localized text. Set an optional `logo` path for an institution logo; a text placeholder is shown when no logo is supplied.

### Certificates

Edit `src/data/certificates.ts`. Certificate links across the site point to `#/certificates`, and each certificate opens in the viewer pop-up.

### Interests and avatars

Edit the interest IDs and pose mappings in `src/data/avatar.ts`. Avatar files live under `public/avatar/` (`big/`, `expressions/`, `poses/`). Keep matching light-theme and dark-theme default images. Pose names are matched to `reading`, `drums`, `computer`, `gym`, and `photography`; `rabbits` is the unavailable-pose state.

Expression assets are stored and declared, but expression switching is not implemented in the active Hero.

### GitHub integration

`src/data/github.ts` contains the GitHub username and a list of hidden repositories. GitHub fetching is not built yet.

## Content lock

While real content is being prepared, the Projects and Certificates boxes can be shown as grey "Locked" placeholders. The switches live in `src/lib/config.ts`:

```
export const LOCK_PROJECTS = true
export const LOCK_CERTIFICATES = true
```

Set a value to `false` to show the real content for that section. When locked, the data files export placeholder entries only, so real titles and links are not included in the built site. Files in `public/` are always downloadable by URL, so keep private files out of the repository.

## Design system

### Light theme

| Token                      | Hex       | Purpose                   |
| -------------------------- | --------- | ------------------------- |
| `--color-background`       | `#EDE8E0` | Page canvas               |
| `--color-surface`          | `#F5F1EA` | Cards and controls        |
| `--color-surface-raised`   | `#FBF8F3` | Raised surfaces           |
| `--color-text`             | `#1F1A17` | Primary text              |
| `--color-muted`            | `#5E554C` | Secondary text            |
| `--color-accent`           | `#00716C` | Primary accent            |
| `--color-accent-fill`      | `#FF6A2B` | Accent fills              |
| `--color-accent-secondary` | `#00A19B` | Secondary accent          |
| `--color-accent-highlight` | `#FFC72C` | Highlight accent          |
| `--color-border`           | `#D4CABC` | Borders and lines         |
| `--color-button-text`      | `#1F1A17` | Accent-filled button text |
| `--color-link-primary`     | `#00716C` | Primary links             |
| `--color-link-secondary`   | `#C21860` | Secondary links           |

### Dark theme

| Token                      | Hex       | Purpose                   |
| -------------------------- | --------- | ------------------------- |
| `--color-background`       | `#1B1815` | Page canvas               |
| `--color-surface`          | `#27231F` | Cards and controls        |
| `--color-surface-raised`   | `#332D27` | Raised surfaces           |
| `--color-text`             | `#EDE8E0` | Primary text              |
| `--color-muted`            | `#B8AEA1` | Secondary text            |
| `--color-accent`           | `#FF6A2B` | Primary accent            |
| `--color-accent-fill`      | `#FF6A2B` | Accent fills              |
| `--color-accent-secondary` | `#00A19B` | Secondary accent          |
| `--color-accent-highlight` | `#FFC72C` | Highlight accent          |
| `--color-border`           | `#4A4138` | Borders and lines         |
| `--color-button-text`      | `#1F1A17` | Accent-filled button text |
| `--color-link-primary`     | `#FF6A2B` | Primary links             |
| `--color-link-secondary`   | `#4CC3FF` | Secondary links           |

The project uses a warm-neutral type, card, and background palette rather than the Tailwind default palette.

### Typography

The body stack begins with `Inter` and then uses local system sans-serif fallbacks. No external font loader or font package is configured.

### Motion and banned visual treatments

- Use custom cubic-bezier curves; do not use linear or default `ease-in-out`.
- Reduced motion uses static or near-static behavior.
- Do not use purple or indigo.
- Do not use the Tailwind default palette.
- Do not use emoji as icons.
- Do not use ghosting or partial-opacity cards that can show through one another.
- Do not use blur or filter effects.

## Languages

Supported locale IDs are `en`, `zh-Hans`, and `de`. Edit visible text in:

- `src/i18n/en.ts`
- `src/i18n/zh.ts`
- `src/i18n/de.ts`
- `src/i18n/types.ts`

German and Simplified Chinese dictionaries are draft translations that need native-speaker review. To add a language:

1. Add a locale ID to `Language` in `src/i18n/types.ts`.
2. Add its typed dictionary.
3. Register it in `src/i18n/index.ts`.
4. Update the pre-paint locale bootstrap in `index.html`.
5. Update localized data records and avatar alt text.

## Accessibility and performance

- Keyboard-accessible navigation and project ring controls
- Visible focus rings
- Live announcements for Education and Projects
- Reduced-motion behavior
- Coarse-pointer targets use at least 44px where defined
- Images include intrinsic dimensions where known
- The target Lighthouse score is 90+; production-build measurements are not yet recorded

## Testing

No browser-testing dependency is configured. Automated checks available today:

```
npm.cmd run build
npm.cmd run lint
npm.cmd run preview
```

`npm.cmd run build` passed on 2026-11-24.

### Manual checklist

Test at 320, 360, 768, 1024, 1286, and 1440px:

- Light and dark themes
- English, Simplified Chinese, and German
- Header and navigation fan
- Fixed contact strip, Contact section, and footer
- Hero and interest controls
- About and Skills layouts
- Projects ring and simple/static layouts
- Certificates page: reload on `#/certificates`, Back button, and opening a certificate pop-up
- Education timeline and focus after rewind/forward
- Horizontal overflow
- Keyboard navigation and Escape behavior
- Reduced-motion setting
- Firefox and Safari

## Known limitations

- Many personal and education values are still `[[PLACEHOLDER]]` data.
- The five Projects entries are marked `PREVIEW ONLY`.
- The GitHub username and repository hide list are placeholders, and GitHub fetching is not implemented.
- 3D avatar support requires an approved GLB asset.
- The rabbits pose image is missing.
- Expression PNG switching is not implemented.
- Lighthouse, Safari, Firefox, and viewport measurements are pending.

## Deployment

The site is deployed on Vercel at https://rw-portfolio-psi.vercel.app.

- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`
- Pushing to `main` triggers a new deployment.

Before each release:

1. Run `npm.cmd run build` and `npm.cmd run lint`.
2. Preview with `npm.cmd run preview`.
3. Check that no `.env` files, keys, or private documents are committed.
4. Push to `main` and test the live site.

## Licence

Copyright © 2026 Rei Wen. All rights reserved.

## Credits

- Project and design: Rei Wen
- Icons: Lucide React for interface icons where used
- Avatar illustrations: `[[AVATAR_CREDIT]]`
- Other assets: `[[ASSET_CREDIT]]`