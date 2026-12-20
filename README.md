# CAD STUDIO

A responsive architectural studio website built with Astro, TypeScript and Tailwind CSS. It presents six service areas and three illustrative concept collections across 17 static pages. The concepts are unbuilt studies, not completed client commissions.

This repository is a public portfolio showcase for recruiters and potential clients.

## Screenshots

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

## Features and technology

- Responsive layouts, portfolio filtering, modal galleries and interactive service selection.
- Day-to-dusk comparison, image sequence controls and local enquiry validation.
- Keyboard and focus handling, reduced-motion support and essential content available without JavaScript.
- Astro 7, TypeScript, Tailwind CSS 4 and native browser JavaScript; no client UI framework.
- Responsive AVIF/WebP imagery and self-hosted WOFF2 fonts.

## Recorded engineering results

Existing local verification recorded on 19 December 2026:

| Check | Result |
| --- | --- |
| Astro/TypeScript | 57 files; zero errors, warnings or hints |
| Unit tests | 8 passed |
| Build and internal references | 17 HTML pages, 2 static endpoints; 1,263 references verified |
| Chromium layout | 85 route/viewport cases; zero failures |
| Chromium interactions | 26 checks; zero runtime errors |
| Automated accessibility | 34 cases; zero detected WCAG-tagged axe violations |

Historical homepage Lighthouse results from 18 December 2026: performance **98 mobile / 100 desktop**; largest contentful paint **1.1 s / 0.3 s**. These local lab measurements predate later refinements and are not current field measurements. Automated accessibility results are not certification; manual assistive-technology and additional-browser review remain outstanding. No new tests were run for this showcase publication.

## Status and source availability

Review edition, version 0.0.1. Enquiry validation sends and stores nothing. Enquiry delivery, booking, final business/legal content and public launch remain pending; the application has not been deployed.

The application source code is proprietary and is not publicly available. This repository contains presentation material only and grants no license to the application source code.
