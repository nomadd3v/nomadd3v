# Hi, I'm Aaron Neece

Full-stack developer in Myrtle Beach, SC. I run [BuildBridge](https://buildbridge.agency), a one-person software agency, and take remote contract work.

I build web apps, integrations and AI-agent automations in TypeScript, React, Next.js, Node, Python and C#, with Postgres/Supabase underneath and real test suites on top. I direct AI coding agents under strict test and review gates, so I ship in whatever stack a client uses.

## In development: Pulpit OS

One platform for a church's whole week: sermons and content, giving, groups, volunteer scheduling, kids check-in, a member app, and a bilingual (EN/ES) worship-practice app with a tuner, lessons and coaching. Next.js, React, TypeScript, Supabase. The source is private while I finish it; the staff screens below show a simulated church with fictional data.

**Staff side**

| Dashboard | Volunteer schedule | Kids check-in |
|---|---|---|
| ![Admin dashboard](assets/pulpit-os/admin-dashboard.webp) | ![Volunteer schedule](assets/pulpit-os/volunteer-schedule.webp) | ![Kids check-in](assets/pulpit-os/kids-checkin.webp) |

**Phone side: volunteer app and worship practice**

| Serve requests | Chord diagrams | Key finder | Song chart, capo and shapes |
|---|---|---|---|
| <img src="assets/pulpit-os/volunteer-app.webp" width="200" alt="Serve requests"> | <img src="assets/pulpit-os/practice-chord-diagram.webp" width="200" alt="Chord diagrams"> | <img src="assets/pulpit-os/practice-key-finder.webp" width="200" alt="Key finder"> | <img src="assets/pulpit-os/practice-song-chart.webp" width="200" alt="Song chart, capo and shapes"> |

| Chords in every key | Strum trainer | Tuner | Practice for the set |
|---|---|---|---|
| <img src="assets/pulpit-os/practice-chords-by-key.webp" width="200" alt="Chords in every key"> | <img src="assets/pulpit-os/practice-strum.webp" width="200" alt="Strum trainer"> | <img src="assets/pulpit-os/practice-tuner.webp" width="200" alt="Tuner"> | <img src="assets/pulpit-os/practice-set.webp" width="200" alt="Practice for the set"> |

## Code you can read

If you read only two: [lineboard](https://github.com/nomadd3v/lineboard) (a kitchen display that ships as a Windows kiosk app, an Android / Fire TV app and a browser board; 769 xUnit tests, CI on every push) and [menu-extract](https://github.com/nomadd3v/menu-extract) (strict TypeScript, a swappable LLM interface, 104 offline tests, and a small live accuracy eval with its caveats stated in the README).

| Repo | What it is | Stack |
|---|---|---|
| [lineboard](https://github.com/nomadd3v/lineboard) | Kitchen display system that runs on any screen: Windows, Android, Fire TV and the browser. 769 tests | C#/.NET 8, Avalonia |
| [rezd-oss](https://github.com/nomadd3v/rezd-oss) | Port, device and identity lease daemon for fleets of AI coding agents | Python, FastAPI |
| [pixelboard-signage](https://github.com/nomadd3v/pixelboard-signage) | Canva-style editor for digital signage: staff edit only designer-unlocked slots, every edit passes a validator, published snapshots roll back. Hardened against SSRF, SVG upload and injection; 111 tests, CI | Node, Express, Fabric.js |
| [menu-extract](https://github.com/nomadd3v/menu-extract) | Turns restaurant menus (PDF, image, HTML, DOCX) into a validated JSON menu model | TypeScript |
| [anthropic-batch-governor](https://github.com/nomadd3v/anthropic-batch-governor) | Spend gate, audit ledger and cost calculator in front of Anthropic batch calls | Python, FastAPI |
| [safe-area](https://github.com/nomadd3v/safe-area) | Notch and status-bar inset detection for PWAs and Capacitor shells | TypeScript |
| [ocr-kit](https://github.com/nomadd3v/ocr-kit) | Turns an old Android phone into a free on-device OCR server for AI agents; key-gated, unit-tested auth and request parsing, CI | Kotlin |
| [lectern](https://github.com/nomadd3v/lectern) | Multi-tenant LMS for seminaries and church training programs: courses, grading, admissions, tuition billing, Postgres row-level security | Next.js 16, Supabase |
| [prospect-tracker-oss](https://github.com/nomadd3v/prospect-tracker-oss) | Offline-first field CRM for canvassing: routes, voice memos turned into notes, lead pipeline, read-only LLM Q&A. Synthetic sample data | React, Supabase, Vercel |
| [prospectsignals-oss](https://github.com/nomadd3v/prospectsignals-oss) | Restaurant prospect enrichment pipeline (review velocity, license tenure, civic signals, web-presence crawl) with a scoring console | TypeScript, Supabase |
| [aggregator-order-bridge](https://github.com/nomadd3v/aggregator-order-bridge) | Webhook bridge that turns third-party delivery orders into POS orders through a pluggable adapter; zero dependencies | TypeScript |
| [pos-menu-deploy-showcase](https://github.com/nomadd3v/pos-menu-deploy-showcase) | How a restaurant POS menu deploy pipeline works: design, generate, gate, back up, deploy, verify, roll back. Code-free write-up; the source is private | docs |

## Live work

- [Ignite Seminary LMS](https://seminary.ignitemb.com): custom learning platform with courses, grading, certificates, applications and recurring tuition billing (Next.js 16, React 19, Supabase).
- [HapsLocal](https://hapslocal.com): a live-music calendar for the Grand Strand that I built and run.
- Restaurant tech: online ordering with card checkout, multi-location reporting and menu-to-deploy tooling (private client work).

## Contact

- Site: [buildbridge.agency](https://buildbridge.agency)
- Email: hello@buildbridge.agency
- LinkedIn: [aaron-neece](https://www.linkedin.com/in/aaron-neece-5661453b8)
