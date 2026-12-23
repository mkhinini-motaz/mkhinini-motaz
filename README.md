I'm a full-stack engineer in M'saken, Tunisia. I build web and mobile products with React, Next.js, TypeScript, Laravel and React Native, and I like owning the whole product, from the API to the phone app. [A restaurant I co-founded](https://www.facebook.com/ghostchef.tn) ran on the platform I wrote by hand, at 200+ orders a day at peak.

Now I'm a software engineer at Decade, on high-traffic French e-commerce sites, in a project team of about 40. Before that I led on the technical side at Think-it, on the [Mobility Data Space connector UI](https://github.com/Mobility-Data-Space/mds-edc-ui), and on client projects at Anypli. That makes about 8 years, counting the years I ran GhostChef.

## How I get good work out of AI

![I write the spec, Claude Code builds in small slices with tests, bots and tools attack the result, I review it against the spec, then I measure and improve the rules](ai-workflow.svg)

- **Checked, not trusted.** GhostChef's rebuild has 11,069 automated tests, and bots play a whole evening in a [simulated town](https://github.com/mkhinini-motaz/ghostchef#simulation-testing).
- **I overrule the agent** when it is wrong: [four examples](https://github.com/mkhinini-motaz/ghostchef#how-i-work-with-a-coding-agent).
- **I measure my setup.** One change cut cost by 13% at the same graded quality, in a [blind test of 16 runs](#claude-code).

## Projects

- **[GhostChef](https://github.com/mkhinini-motaz/ghostchef)**: a food-ordering platform, written by hand from 2019 in Laravel, React, React Native and MySQL ([code](https://github.com/stars/mkhinini-motaz/lists/ghostchef)). The restaurant ran on it from 2021 to 2023.
- **GhostChef delivery platform**: the rebuild I started in 2026 with Claude Code, in development and private. [Case study](https://github.com/mkhinini-motaz/ghostchef).
  - A Laravel API; Next.js and MUI web apps for admins, shops and customers; four React Native apps for customers, merchants, riders and admins; a Socket.IO realtime server.
  - 11,069 automated tests: 5,544 in the API, 5,211 across the phone apps, and the rest for the realtime server, the simulator and the web apps.
- **[Car Rental](https://github.com/mkhinini-motaz/car-rental)**: software to run a small car rental agency in Tunisia (fleet, bookings, contracts, cash book). Built with Claude Code.
  - Laravel API, React Native staff app and Next.js web app; 241 tests (99 API, 135 web, 7 phone app) run by CI.
  - Five UI languages, among them Arabic and two forms of Tunisian Arabic. Car handover works offline on the phone, and money is stored in integer millimes, never floats.
- **[Life dashboard](https://github.com/mkhinini-motaz/life-dashboard)**: an iPhone app that keeps money, loans, promises and belongings in one place, with no server. Built with Claude Code.
  - One typed or spoken sentence becomes a record: rules read it first, and a small language model on the phone can help. Nothing is sent to a cloud AI.
  - React Native, Expo, SQLite and Swift modules; backups encrypted on the phone; 426 tests.
- **First Car Rental** ([app](https://github.com/mkhinini-motaz/car), [API](https://github.com/mkhinini-motaz/carapi)): the same idea, written by hand from 2024 to 2025.
- **[msk-log](https://www.npmjs.com/package/msk-log)** ([code](https://github.com/mkhinini-motaz/logger)): a small npm logger from 2018 that colours console output and can write it to a file.
- **[dev-notes](https://github.com/mkhinini-motaz/dev-notes)**: short notes on build problems I hit with Expo and React Native, one per file.

## Claude Code skills and plugins

Each repository installs as a Claude Code plugin. The skills are `SKILL.md` folders in the [Agent Skills](https://agentskills.io) format.

| Repository | What you get | Install |
|---|---|---|
| [simulate](https://github.com/mkhinini-motaz/simulate) | The [`simulate`](https://github.com/mkhinini-motaz/simulate/tree/main/skills/simulate) skill, built from GhostChef's town simulator. Bots play an app's users against an isolated copy, and a finding counts only when a failing test proves it. A demo app with six planted bugs shows it working. | `/plugin install simulate --marketplace mkhinini-motaz/simulate` |
| [founder-advisors](https://github.com/mkhinini-motaz/founder-advisors) | Ten advisor subagents (CEO, CFO, accountant, legal and six more) that read a company brief first; the [`board`](https://github.com/mkhinini-motaz/founder-advisors/tree/main/plugin/board) skill, 52 persona seats for decisions that are hard to undo; the [`hire`](https://github.com/mkhinini-motaz/founder-advisors/tree/main/plugin/skills/hire) skill to build your own advisors; an eval runner against plain Claude. | `/plugin marketplace add mkhinini-motaz/founder-advisors` |
| [claude-code-session-toolkit](https://github.com/mkhinini-motaz/claude-code-session-toolkit) | Four skills: [`code-audit`](https://github.com/mkhinini-motaz/claude-code-session-toolkit/tree/main/skills/code-audit), [`harness-audit`](https://github.com/mkhinini-motaz/claude-code-session-toolkit/tree/main/skills/harness-audit), [`plain-prose`](https://github.com/mkhinini-motaz/claude-code-session-toolkit/tree/main/skills/plain-prose) and [`notion-task-pages`](https://github.com/mkhinini-motaz/claude-code-session-toolkit/tree/main/skills/notion-task-pages); a [`worker`](https://github.com/mkhinini-motaz/claude-code-session-toolkit/tree/main/worker-agent) subagent; and 16 more tools, among them [`token-report`](https://github.com/mkhinini-motaz/claude-code-session-toolkit/tree/main/token-report), a [status line](https://github.com/mkhinini-motaz/claude-code-session-toolkit/tree/main/status-line) with plan limits, and hooks that catch [stuck subagents](https://github.com/mkhinini-motaz/claude-code-session-toolkit/tree/main/agent-watch) and [restore context](https://github.com/mkhinini-motaz/claude-code-session-toolkit/tree/main/compact-restore) after compaction. | `/plugin install session-toolkit --marketplace mkhinini-motaz/claude-code-session-toolkit` |

## Code written by hand

These repositories hold the code I wrote before coding agents. Their code history is mine, apart from a few early commits by two other people in `food-client`. Claude Code wrote their READMEs.

| Repository | What it is | Years | Stack |
|---|---|---|---|
| [Food](https://github.com/mkhinini-motaz/Food) | GhostChef API. A restaurant ran on it from 2021 to 2023. | 2019 to 2023 | Laravel, MySQL |
| [food-client](https://github.com/mkhinini-motaz/food-client) | GhostChef customer web app | 2019 to 2023 | React, Redux, Material UI |
| [food-shop](https://github.com/mkhinini-motaz/food-shop) | GhostChef shop back office | 2021 to 2023 | React, Redux, Material UI |
| [food-ws](https://github.com/mkhinini-motaz/food-ws) | GhostChef realtime server | 2021 to 2022 | Node.js, Socket.IO |
| [deliveryapp](https://github.com/mkhinini-motaz/deliveryapp) | GhostChef delivery app: order list, map and status updates | 2021 | React Native, Redux |
| [ghostclient](https://github.com/mkhinini-motaz/ghostclient) | GhostChef customer phone app | 2023 | React Native, TypeScript |
| [carapi](https://github.com/mkhinini-motaz/carapi) | First Car Rental API | 2024 to 2025 | Laravel |
| [car](https://github.com/mkhinini-motaz/car) | First Car Rental phone app | 2024 to 2025 | React Native, TypeScript |
| [logger](https://github.com/mkhinini-motaz/logger) | msk-log, an npm package | 2018 | Node.js |

## Work

- **Decade**, since 2025: software engineer on e-commerce sites for major French retailers, with React, Next.js and TypeScript. Product, search and listing pages, and the shared components behind them, in a team of about 40. I work on the performance, SEO and accessibility of purchase journeys, with code reviews and pair programming.
- **Think-it**, 2024 to 2025: the MDS connector UI, a Gaia-X project funded by the German Federal Ministry of Transport ([45 merged pull requests](https://github.com/Mobility-Data-Space/mds-edc-ui/pulls?q=is%3Apr+author%3Amkhinini-motaz+is%3Amerged)). Server-side rendering, SEO, Playwright end-to-end tests and code reviews, in distributed international Scrum teams of 8. I led on the technical side: library and tooling choices, standards and mentoring.
- **GhostChef restaurant**, 2021 to 2023: co-founder. I was the sole technical lead and also ran operations: clients, suppliers, marketing and finances.
- **Anypli**, 2018 to 2022: full-stack work with Laravel, MySQL, React, Next.js, Vue.js and Nuxt. Anypli placed me with client teams of up to 10, such as Webdentiste and Rise Up. I led the technical side of client projects: architecture choices, standards, code review and intern supervision.
- **Subvitamine**, near Montpellier, France, 2018: my final-year engineering internship.

Across Anypli and Think-it I mentored 3 to 5 junior developers and interviewed developer candidates.

**Education:** software engineering degree (Diplôme d'Ingénieur en Génie Logiciel), 2015 to 2018.

## How I build

- **Test before users do.** GhostChef has a simulated town where bots place orders.
- **Small UI details count,** in Arabic as well as in French and English.
- **Lean infrastructure.** My first GhostChef server was one DigitalOcean droplet at 5 USD a month that I configured myself.
- **Code that holds up:** SOLID, the framework's best practices, no wasted queries. I think about attackers before launch.
- **Look around first.** I study competitors at home and abroad before I build, and I look for the opposite view before I decide.

## Claude Code

For my own projects I tune Claude Code and measure each change on my session transcripts. I decide what to measure and change; Claude Code writes the scripts, which are public in [claude-code-session-toolkit](https://github.com/mkhinini-motaz/claude-code-session-toolkit).

- Up to 32% fewer main-thread tokens by compacting at 300k tokens instead of 400k, and up to 30% fewer subagent tokens at 200k (a replay of my transcripts, so upper bounds).
- 13% lower cost from two plugins for terse answers and minimal code, in a blind A/B test of 16 runs with the same graded quality.
- 44% smaller rules files across 10 repositories: I moved narrative into notes that load on demand, and a hook blocks any file over 40,000 bytes.
- About 9% less starting context: skills unused for 30 days show by name only, which saves about 6k tokens a session.
- A token report from my transcripts showed that subagents used 65% of input tokens. In one session, 221 agent wake-ups made up 70% of the main thread, so I now limit large fan-outs.
- I re-measure each change about two weeks after it ships. On 1 December:
  - a Notion CLI served 98% of page reads;
  - scripted browser checks cut browser-tool calls from 1,792 to 49 per 14 days;
  - a command-line Apify client replaced its connector entirely.
- The same re-measure found two misses, now fixed:
  - A hook that warns before large fan-outs fired on only 28 of 44, because agent wake-ups reset its count. On the same five fan-outs its estimate went from 1.7–6.2 times too low to 0.6–2.2 times.
  - Worker agents polled running jobs with `sleep`, which the harness blocked 50 times in 11 days. A `bg wait` command replaces it.
- An eval suite scores my advisor agents' answers ([founder-advisors](https://github.com/mkhinini-motaz/founder-advisors)) against a checklist, next to a baseline without the advisor.
- Two popular tools didn't fit my setup. That says nothing against them, and many people use both:
  - [rtk](https://github.com/rtk-ai/rtk) compresses command output. On 250 of my real commands it saved 0.1% of input tokens.
  - [OmniRoute](https://github.com/cheaper-inference/OmniRoute) runs Claude Code on free models. Their rate limits stopped my full sessions, and some free tiers train on prompts, which rules them out for my private code.

## Stack

TypeScript, JavaScript, PHP; React, Next.js, React Native, React Query, Redux, Vue.js, Nuxt, MUI, Tailwind; Laravel, MySQL, Redis, Socket.IO; Docker, Git; Playwright, Jest, React Testing Library, Cypress, Storybook.

Arabic (native), French (C1), English (professional working), German (elementary).

Outside work: video games, food and restaurants (enough to co-found one), and reading about startups and their founders. [LinkedIn](https://www.linkedin.com/in/moatez-mkhinini)
