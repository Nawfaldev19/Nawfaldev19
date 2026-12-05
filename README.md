# Nawfal Imran

**Senior Full Stack Developer · 4+ years · Available for remote work**

Full-stack developer who takes products from idea to production: design, build and ship. React, TypeScript, Ruby on Rails and GraphQL, on healthcare, clinic and ticketing platforms.

**11×** faster finance report · **under 10 → 40–56 fps** editing large diagrams · **500+** merged PRs on a healthcare platform

<a href="https://nawfaldev19.github.io"><img src="https://img.shields.io/badge/Visit_my_portfolio-nawfaldev19.github.io_%E2%86%92-FF6A2B?style=for-the-badge&labelColor=0F131C" alt="Visit my portfolio: nawfaldev19.github.io" height="36"></a>

## Selected work

- **A production diagram editor** on a multi-tenant healthcare data platform (the platform serves 1M+ patient lives across 30–45 physician organisations). I took large-diagram editing from under 10 to 40–56 frames per second, measured with React Scan: I memoised nodes, narrowed selectors and isolated the alignment guides, and worked on the editor's per-node state, debounced drag and lazy loading. I planned and shipped the React Flow 11→12 upgrade across three codebases in one same-day release, built and extended 10+ custom React Flow node types, extended the editor's Zustand state and split components, and worked deep in Apollo Client's cache: cache policies and direct cache reads and writes. 500+ merged PRs I contributed to, 350+ of them my own.
- **Tixters** ([tixters.com](https://tixters.com)), a live event-ticketing platform built as a side project with a small team. As Lead Frontend & Product Engineer I shaped the product with the owner as their direct contact and specified the June 2026 rebuild. I built the canvas seat-map engine that became the platform's shared seat-map package (three generations, stress-tested with a 5,760-seat venue), about 86% of the organiser app and 98% of the door check-in app.
- **A finance report about 11× faster** on a field-sales and installation platform: 12,000+ database queries down to about 9, with a before/after data comparison that caught 2 regressions before commit.
- **Digital consent, end to end** on a production practice-management platform for clinics: the consent-form builder and per-patient consent scheduling (each form repeats on its own cadence: every visit, once, every 6 or 12 months, or lifetime, worked out at runtime per patient), signing without a login, and signed PDFs that can't change. I also moved a clinic's records off a system with no export, from extraction tools to production backfill scripts.
- **An AI delivery workflow** I designed and run: Claude Code agents in six roles per ticket, with human approval gates at scope, go and ready. 50+ tickets so far.

## What people I've worked with say

> "Nawfal shaped Tixters with us as our direct contact. He listened to what organisers needed, wrote it up so we could sign it off, and then built most of the screens our organisers and door staff use."
>
> — Owner, Tixters

> "Nawfal owned the front-end direction and the cross-repo plans on Tixters, and he's who you want on a hard bug. On our timezone issue he traced it through the real code, showed it was a display bug rather than a risky data migration, and kept the API backward-compatible so the front ends and backend could ship on their own schedules."
>
> — Developer, Tixters

## Open-source demos

Public projects with tests and CI, so you can read real code and try it.

| Project | What it shows | Try it |
|---|---|---|
| [realtime-reactflow-canvas](https://github.com/Nawfaldev19/realtime-reactflow-canvas) | Several people editing one diagram at once, without losing work. React Flow, TypeScript, Rails, GraphQL, Action Cable | **[Live demo](https://live-canvas-web.onrender.com)** (first load can take about a minute) |
| [svg-floorplan-studio](https://github.com/Nawfaldev19/svg-floorplan-studio) | A floor-plan editor with an embeddable viewer; every editing rule is a pure, unit-tested reducer. React 19, TypeScript, SVG | **[Live demo](https://nawfaldev19.github.io/svg-floorplan-studio/)** |
| [react-inclusive-ui](https://github.com/Nawfaldev19/react-inclusive-ui) | Accessible components that work by keyboard and screen reader | **[Live demo](https://nawfaldev19.github.io/react-inclusive-ui/)** |
| [rails-booking-kiosk](https://github.com/Nawfaldev19/rails-booking-kiosk) | Double booking refused by the database itself, plus a front-desk kiosk. Rails 8, GraphQL, PostgreSQL, React | Run locally |
| [multitenant-graphql-bookings](https://github.com/Nawfaldev19/multitenant-graphql-bookings) | Several organisations on one system that can never see each other's data. Rails 8, GraphQL, React, TypeScript | Run locally |
| [autosave-submission-wizard](https://github.com/Nawfaldev19/autosave-submission-wizard) | A multi-step form that saves as you go; a stale tab can't overwrite a newer save | Run locally |

**Measured in realtime-reactflow-canvas** (the open-source demo's numbers; median of 3 runs, one laptop, headless Chromium):

- Opening a 2,000-node diagram: **2,195.6 ms → 160.6 ms**, by rendering only the nodes in view
- Drag handling, median: **92.4 ms → 6.5 ms**
- **One operation per drag instead of 89**, by batching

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

Open to remote roles · comfortable working US hours · can start now

[Portfolio](https://nawfaldev19.github.io) · [Email](mailto:nawfal.imran.dev0@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nawfal-imran-886b13218)
