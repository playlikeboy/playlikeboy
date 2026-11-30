<a href="https://playlikeboy.github.io"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/playlikeboy/playlikeboy/main/assets/readme/hero-dark.svg"><img src="https://raw.githubusercontent.com/playlikeboy/playlikeboy/main/assets/readme/hero.svg" alt="From Shaswat Raj to you, hiring for SDE, AI, Full-Stack, Founding, Forward-Deployed and DevOps roles. Fixes merged in OneBusAway, Stratus, Openverse, Preact, Editor.js and T3 Code; active reviews across OneBusAway, Better Auth, Kmesh and Jaeger." width="100%"></picture></a>

# Shaswat Raj

Software engineer and founder. B.Tech CSE at BIT Mesra (graduating May 2028), Tech Lead for Bitotsav '26, and Joint Secretary of [ACM BIT Mesra](https://acm.bitmesra.ac.in/) for 2026–27. I build and run my own products alone, from schema to support inbox, and I fix bugs in open-source projects I don't maintain.

**Looking for:** internships and new-grad roles, in India or remote, at startups or large tech companies. Evidence by role, each with a tailored résumé: [SDE](https://playlikeboy.github.io/roles/sde) · [AI Engineer](https://playlikeboy.github.io/roles/ai) · [Full-Stack / Product](https://playlikeboy.github.io/roles/fullstack) · [Founding Engineer](https://playlikeboy.github.io/roles/founding) · [Forward Deployed](https://playlikeboy.github.io/roles/fde) · [DevOps / Platform](https://playlikeboy.github.io/roles/devops)
**Portfolio:** [playlikeboy.github.io](https://playlikeboy.github.io) · **Resume:** [PDF](https://playlikeboy.github.io/resume.pdf) · [my story](https://playlikeboy.github.io/story) · **Email:** [sh20raj@gmail.com](mailto:sh20raj@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sh20raj/) · [Peerlist](https://peerlist.io/sh20raj)

## Products I founded and systems I led

| Project | What I did | Evidence |
|---|---|---|
| **[Bitotsav '26](https://playlikeboy.github.io/projects/bitotsav-2026)** | Tech lead for BIT Mesra's festival, ~5,000 participants. Built registration, team and points workflows, the admin panel, and signed-QR entry that keeps working in no-network zones (Redis in front of PostgreSQL). Ran it live. | [Write-up](https://www.linkedin.com/posts/sh20raj_bitotsav-2026-what-a-journey-what-a-responsibility-activity-7442608760193216512-Y_nn) |
| **[SopKit](https://sopkit.github.io)** | 605+ browser tools that process files client-side, with no uploads and no server compute. Built and run solo. 4.3M+ requests and 213K+ visits in 30 days. | [Analytics post](https://www.linkedin.com/posts/sh20raj_indiedev-seo-growthhacking-activity-7392263918737498112-Adp_) · [repo](https://github.com/SopKit/sopkit.github.io) |
| **[CampusLoop](https://campusloop.space)** | Founder. Student-only network gated by college email (accepts the domains of 1,350+ Indian colleges): feeds, marketplace, polls, time capsules. Next.js, PostgreSQL, Cloudflare Workers, WebSockets. | [repo](https://github.com/playlikeboy/campusloop) |
| **[IndexFast](https://indexfast.co)** | Founder, sole engineer. Agent-native search indexing: an MCP server, REST API and npm CLI over one core; a Workers cron submits URLs to IndexNow, Bing and Search Console. | [case study](https://playlikeboy.github.io/projects/indexfast) · [repo](https://github.com/playlikeboy/indexfast) |
| **[RUXs](https://ruxs.in)** | Founder, sole engineer. Daily tiffin and water-can subscriptions that replace a vendor's WhatsApp chats and paper ledger: household app, merchant panel, admin console. | [case study](https://playlikeboy.github.io/projects/ruxs) · [repo](https://github.com/playlikeboy/ruxs) |
| **[ScriptlyStore](https://scriptly.store)** | Founder, sole engineer. Code marketplace: Razorpay checkout priced on the server, downloads only after a verified purchase, AES-256-GCM payment links. | [case study](https://playlikeboy.github.io/projects/scriptly) · [repo](https://github.com/playlikeboy/scriptly.store) |
| **[Daksha (formerly Debo)](https://debo.life)** | Founder, sole engineer. Personal AI memory: ingests notes, links and audio and answers from them in chat. | [case study](https://playlikeboy.github.io/projects/debo) · [repo](https://github.com/playlikeboy/debo.life) |

## Open-source contributions

I contribute production fixes, performance improvements, API correctness work, and regression tests to projects I do not maintain.

| Measure | Public GitHub snapshot · 30 Nov 2026 |
|---|---:|
| Merged PRs across all public repositories (`author:playlikeboy is:pr is:merged`) | **97** |
| Merged PRs in the upstream contribution tracker | **52** |

The overall total includes PRs in my own and affiliated project repositories. The upstream tracker is a narrower measure of work accepted by other projects. These activity counts are **not a claim of Claude for OSS eligibility**; Anthropic applies its own 12-month, repository-ownership, and contribution-quality criteria. See the [Claude for OSS terms](https://www.anthropic.com/claude-for-oss-terms).

### Selected merged contributions

| Project | Selected pull requests |
|---|---|
| **[OneBusAway](https://github.com/OneBusAway)** | [maglev #2237](https://github.com/OneBusAway/maglev/pull/2237) — memoized GTFS block/trip lookups, reducing the tested arrivals query count from 426 to 176; [watchdog #423](https://github.com/OneBusAway/watchdog/pull/423) — fixed DST edge cases in trip classification and clarified trip lookup states; [wayfinder #746](https://github.com/OneBusAway/wayfinder/pull/746) — displayed intermediate transit stops from OTP 2.x; [wayfinder #730](https://github.com/OneBusAway/wayfinder/pull/730) — added visible search-failure feedback and retry handling; [sidecar #87](https://github.com/OneBusAway/sidecar/pull/87) — fixed deployment configuration and Android push setup; [go-gtfs #74](https://github.com/OneBusAway/go-gtfs/pull/74), [#75](https://github.com/OneBusAway/go-gtfs/pull/75), [#76](https://github.com/OneBusAway/go-gtfs/pull/76) — linked descriptor-less vehicle positions to trips, defaulted empty route colors, interpolated between equal-time timepoints; [sidecar #92](https://github.com/OneBusAway/sidecar/pull/92), [#93](https://github.com/OneBusAway/sidecar/pull/93), [#115](https://github.com/OneBusAway/sidecar/pull/115) — Tampa Bay region 0 export, alert translation validation, headsign fallback; [watchdog #478](https://github.com/OneBusAway/watchdog/pull/478) — retired renamed metric series; [wayfinder #728](https://github.com/OneBusAway/wayfinder/pull/728) — subway and cable-car leg icons. |
| **[Stratus](https://github.com/stratus-emulator/stratus)** | [#32](https://github.com/stratus-emulator/stratus/pull/32) — implemented DynamoDB `ConsumedCapacity` reporting across reads, writes, batches and transactions; [#34](https://github.com/stratus-emulator/stratus/pull/34) — implemented S3 bucket tagging with AWS SDK end-to-end tests; [#23](https://github.com/stratus-emulator/stratus/pull/23) — rejected DynamoDB reserved words in expressions. |
| **[Preact](https://github.com/preactjs/preact)** | [#5387](https://github.com/preactjs/preact/pull/5387) — added missing typed capture variants for toggle, dialog and command events. |
| **[Editor.js](https://github.com/codex-team/editor.js)** | [#3049](https://github.com/codex-team/editor.js/pull/3049) — kept inline formatting when converting to a Tool with per-field sanitize rules; [#3048](https://github.com/codex-team/editor.js/pull/3048) — made inline-toolbar shortcuts independent across multiple editor instances; [#3040](https://github.com/codex-team/editor.js/pull/3040) — hid the empty “Convert to” action when no conversion target exists. |
| **[T3 Code](https://github.com/pingdotgg/t3code)** | [#23775](https://github.com/pingdotgg/t3code/pull/23775) — stopped redundant keybinding notifications when revalidation found no content change, including a Windows file-watcher regression test. |
| **[WordPress Openverse](https://github.com/WordPress/openverse)** | [#5862](https://github.com/WordPress/openverse/pull/5862) — served Redoc and Swagger UI assets locally instead of relying on a moving CDN `@latest` bundle. |

### Current review work

Open contributions span OneBusAway, Stratus, Better Auth, Lexical, Kmesh, Jaeger, Radix UI, AsyncAPI, and other projects. [Browse open pull requests](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Aplaylikeboy) · [Browse merged pull requests](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aplaylikeboy) · [Bug journal](https://playlikeboy.github.io/bugs)

## Writing

- [Ctrl+C in gemini-cli didn't cancel chat compression](https://playlikeboy.github.io/blog/cancelling-a-turn-in-gemini-cli)
- [A nil pointer in Kmesh's CNI plugin, and the fallback that never ran](https://playlikeboy.github.io/blog/kmesh-cni-nil-crash)
- [Designing IndexFast's MCP server for agents, not people](https://playlikeboy.github.io/blog/an-mcp-server-agents-can-use)

## Stack

**Languages:** TypeScript, JavaScript, Go, Rust (contributions), Python, C++, SQL, Bash
**Frontend:** React, Next.js, Tailwind CSS, WebAssembly
**Backend & data:** Node.js, Hono, Express, FastAPI, PostgreSQL, Redis, Drizzle, WebSockets
**Infra:** Docker, GitHub Actions, GitLab CI, Cloudflare Workers, Linux
**AI:** OpenAI / Claude / Gemini APIs, RAG, vector search, Model Context Protocol

Elsewhere: [Dev.to](https://dev.to/sh20raj) (45k+ Followers) · [YouTube (StackShade)](https://www.youtube.com/@StackShade) · [Codolio](https://codolio.com/profile/sh20raj)
