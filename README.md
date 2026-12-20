# CAD STUDIO

CAD STUDIO is an architectural studio website designed to showcase architectural work, present design services and connect prospective clients with the studio.

The website combines architectural imagery, interactive project galleries and a carefully designed browsing experience that reflects the studio's creative identity. The showcased architectural concepts are illustrative, unbuilt studies, not completed client commissions.

## Website Preview

18 existing captures from local project reviews, including earlier review iterations. Expand each section for desktop and mobile views; click any image to view it at full size.

| Desktop homepage | Mobile homepage |
| --- | --- |
| ![CAD STUDIO desktop homepage](screenshots/home-desktop.webp) | ![CAD STUDIO mobile homepage](screenshots/home-mobile.webp) |

### Homepage overview

![Homepage composition overview: opening, studio introduction, services, selected work and contact](screenshots/home-overview.webp)

<details open>
<summary>Portfolio and project pages</summary>

| Desktop | Mobile |
| --- | --- |
| ![Portfolio index on desktop](screenshots/portfolio-desktop.png) | ![Portfolio index on mobile](screenshots/portfolio-mobile.png) |
| ![Form and proportion concept project on desktop](screenshots/project-desktop.png) | ![Form and proportion concept project on mobile](screenshots/project-mobile.png) |

</details>

<details>
<summary>Services and architectural rendering</summary>

| Desktop | Mobile |
| --- | --- |
| ![Services overview on desktop](screenshots/services-desktop.png) | ![Services overview on mobile](screenshots/services-mobile.png) |
| ![Architectural rendering service on desktop](screenshots/rendering-desktop.png) | ![Architectural rendering service on mobile](screenshots/rendering-mobile.png) |

</details>

<details>
<summary>Studio and contact pages</summary>

| Desktop | Mobile |
| --- | --- |
| ![Studio page on desktop](screenshots/studio-desktop.png) | ![Studio page on mobile](screenshots/studio-mobile.png) |
| ![Contact page on desktop](screenshots/contact-desktop.png) | ![Contact page at a small mobile width](screenshots/contact-small-mobile.webp) |

</details>

<details>
<summary>Mobile navigation and service selection</summary>

| Mobile navigation | Mobile service selection |
| --- | --- |
| ![Expanded mobile navigation](screenshots/mobile-menu.webp) | ![Interior design service selected on mobile](screenshots/mobile-services.webp) |

</details>

<details>
<summary>Interactive lighting study</summary>

![Desktop day-to-dusk comparison with keyboard-accessible slider](screenshots/lighting-study.webp)

</details>

## Features

- 17 static pages covering the studio, portfolio, services and supporting information.
- Interactive project galleries with category filtering.
- Dedicated presentations for six architectural services.
- Project enquiry preview and consultation booking entry points; delivery and booking integrations are pending.
- Scroll-driven animations and interactive image transitions.
- Responsive layouts across desktop, tablet and mobile viewport sizes.

## Development

Built using Astro, TypeScript and Tailwind CSS, the website uses static site generation to serve prebuilt pages with minimal server requirements.

Reusable components and centralized, typed content modules allow architectural projects, services and business information to be updated independently of the website's presentation.

Animations are implemented using native browser APIs, reducing reliance on external animation libraries while supporting reduced-motion preferences.

## Engineering and Quality Assurance

Existing verification records from December 2026:

| Verification | Result |
| --- | --- |
| Responsive layout checks | 85 passed |
| Browser interaction checks | 26 passed |
| Automated accessibility checks | 34 cases; zero detected WCAG-tagged axe violations |
| Link and asset checks | 1,263 references verified |
| Unit tests | 8 passed |
| Lighthouse desktop performance | 100/100 |
| Lighthouse mobile performance | 98/100 |
| Private development GitHub CI | Passed |

Local checks were recorded on 19 December 2026. Lighthouse results are historical local lab measurements from 18 December 2026, before later refinements; they are not current field measurements. The existing private development CI run was confirmed successful. Automated accessibility checks are not certification; manual assistive-technology, additional-browser and physical-device review remain outstanding. No verification suites were rerun for this README update.

## Technologies

Astro · TypeScript · Tailwind CSS · Web Animations API · GitHub Actions

## Repository

This repository serves as a professional showcase of CAD STUDIO. The application source code is proprietary, maintained privately and not publicly available.

The project is a local review edition, version 0.0.1, and has not been deployed. Enquiry validation sends and stores nothing; delivery, booking, final business/legal content and public launch remain pending.
