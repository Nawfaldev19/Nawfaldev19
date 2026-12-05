# Nawfal Imran

**Senior Full Stack Developer · 4+ years · Available for remote work**

Full-stack developer who takes products from idea to production: design, build and ship. React, TypeScript, Ruby on Rails and GraphQL, on healthcare, clinic and ticketing platforms.

<a href="https://nawfaldev19.github.io"><img src="https://img.shields.io/badge/Visit_my_portfolio-nawfaldev19.github.io_%E2%86%92-FF6A2B?style=for-the-badge&labelColor=0F131C" alt="Visit my portfolio: nawfaldev19.github.io" height="36"></a>

## Selected work

- **A finance report about 11× faster** on a field-sales and installation platform: 12,000+ database queries down to about 9, with a before/after comparison that caught 2 regressions before commit.
- **A production diagram editor** on a multi-tenant healthcare data platform (1M+ patient lives, 30–45 physician organisations): planned and shipped the React Flow 11→12 upgrade across three codebases in one same-day release, built and extended 10+ custom React Flow node types, and took large diagrams from under 10 to 40–56 frames per second (measured with React Scan): I memoised nodes, narrowed selectors and isolated the alignment guides, and worked on the editor's per-node state, debounced drag and lazy loading. I also extended the editor's Zustand state and split components, and worked deep in Apollo Client's cache: cache policies and direct cache reads and writes. 500+ merged PRs I contributed to, 350+ of them my own.
- **Tixters** ([tixters.com](https://tixters.com)), a live event-ticketing platform built as a side project with a small team: lead frontend and product engineer; I shaped the product with the owner as their direct contact. I built the canvas seat-map engine that became the shared package (three generations, stress-tested with a 5,760-seat venue) and about 86% of the organiser app.
- **Digital consent, end to end** on a production practice-management platform for clinics: I built the consent-form builder and per-patient consent scheduling (each form repeats on its own cadence: every visit, once, every 6 or 12 months, or lifetime, worked out at runtime per patient), with signing without a login and signed PDFs that can't change. I also moved a clinic's records off a system with no export, from extraction tools to production backfill scripts.
- **An AI delivery workflow** I designed and run: Claude Code agents in six roles per ticket, with human approval gates at scope, go and ready. 50+ tickets so far.

## Open-source demos

Small public projects with tests, so you can read real code:

| Project | What it shows |
|---|---|
| [realtime-reactflow-canvas](https://github.com/Nawfaldev19/realtime-reactflow-canvas) | Several people editing one diagram at once. React Flow, TypeScript, Rails, Action Cable. **[Live demo](https://live-canvas-web.onrender.com)** |
| [rails-booking-kiosk](https://github.com/Nawfaldev19/rails-booking-kiosk) | Double booking refused by the database itself, plus a front-desk kiosk. Rails 8, GraphQL, PostgreSQL, React |
| [multitenant-graphql-bookings](https://github.com/Nawfaldev19/multitenant-graphql-bookings) | Several organisations on one system that can never see each other's data. Rails 8, GraphQL, React, TypeScript |
| [svg-floorplan-studio](https://github.com/Nawfaldev19/svg-floorplan-studio) | A floor-plan editor with an embeddable viewer; every editing rule is a pure, unit-tested reducer. React 19, TypeScript, SVG |
| [autosave-submission-wizard](https://github.com/Nawfaldev19/autosave-submission-wizard) | A multi-step form that saves as you go; a stale tab can't overwrite a newer save |
| [react-inclusive-ui](https://github.com/Nawfaldev19/react-inclusive-ui) | Accessible components that work by keyboard and screen reader |

Also: [rails-graphql-room-booking](https://github.com/Nawfaldev19/rails-graphql-room-booking) · [graphql-sse-live-feed](https://github.com/Nawfaldev19/graphql-sse-live-feed) · [hashchain-esign](https://github.com/Nawfaldev19/hashchain-esign) · [safe-record-merge](https://github.com/Nawfaldev19/safe-record-merge)

## How I work with AI

- **AI drafts, I decide.** I plan the work; agents implement it; I review changes against a spec and tests before they merge.
- **Humans at the gates.** My workflow stops for my approval at three gates: scope, go and ready. On the clinic platform, colleagues merge my PRs after review.
- **Rules the agents follow.** I write the agent guidelines (CLAUDE.md) for the codebases I work in: conventions, architecture, tests, and what never to touch.
- **Measured, not claimed.** I quote speed-ups only with a before and after.

## Stack

- **Frontend:** React, TypeScript, React Flow, Konva, Apollo Client, Zustand, Next.js, MUI
- **Backend:** Ruby on Rails, GraphQL, PostgreSQL, Action Cable, background jobs
- **Testing:** RSpec, Minitest, React Testing Library, Vitest, Playwright

## Get in touch

[Portfolio](https://nawfaldev19.github.io) · [LinkedIn](https://www.linkedin.com/in/nawfal-imran-886b13218)
