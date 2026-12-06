# Shaswat Raj

B.Tech CSE student at BIT Mesra (graduating 2028). I find bugs in open-source projects I don't maintain, write the failing test, and fix them — and build edge-first products solo end to end.

**73 pull requests merged in other people's projects in the last 12 months, 30 of them across six [OneBusAway](https://github.com/OneBusAway) repos.**
Focus for 2027: **OneBusAway / Open Transit Software Foundation**, **Kiwix / openZIM**, and **CNCF** (Jaeger, Kmesh, ORAS).

- **OneBusAway maglev** [#2237](https://github.com/OneBusAway/maglev/pull/2237): canonicalized service-ID slice keys and shared block shift lookups across sibling trips; tested arrivals query count dropped from 426 to 176 ([deep dive](https://playlikeboy.github.io/blog/block-lookup-memoization-in-maglev)).
- **OneBusAway watchdog** [#423](https://github.com/OneBusAway/watchdog/pull/423): fixed daylight-saving gaps in trip classification.
- **Jaeger** [#10024](https://github.com/jaegertracing/jaeger/pull/10024) *(approved)*: reject out-of-range sampling parameters and null entries at startup and hot reload instead of serving them to SDKs.
- **Kmesh** [#1987](https://github.com/kmesh-net/kmesh/pull/1987) & [#1989](https://github.com/kmesh-net/kmesh/pull/1989) *(in review)*: key delaying DNS refresh workqueues by domain with min-rate resolution, plus fix a `kmesh-cni` nil-pointer panic ([write-up](https://playlikeboy.github.io/blog/deduplicating-dns-workqueues-in-kmesh)).
- **ORAS** [#2484](https://github.com/oras-project/oras/pull/2484) *(in review)*: isolate per-repository OCI referrers during multi-repo backup and restore ([write-up](https://playlikeboy.github.io/blog/isolating-oci-referrers-in-oras-backup)).
- **Svelte** [#19558](https://github.com/sveltejs/svelte/pull/19558) *(in review)*: outro transitions read their parameters from state before removal, fixing a `TypeError` ([#16713](https://github.com/sveltejs/svelte/issues/16713)).
- **Editor.js** [#3049](https://github.com/codex-team/editor.js/pull/3049): kept inline formatting when converting between Tools (3 merged).

[Portfolio](https://playlikeboy.github.io) · [Resume](https://playlikeboy.github.io/resume.pdf) · [Bug journal](https://playlikeboy.github.io/bugs) · [sh20raj@gmail.com](mailto:sh20raj@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sh20raj/) · Support: [Razorpay (INR)](https://razorpay.me/@iamsh) · [PayPal](https://paypal.me/sh20raj)

---

## OneBusAway (30 merged)

- **go-gtfs (8):** [#74](https://github.com/OneBusAway/go-gtfs/pull/74) link vehicle positions without a descriptor to their trip · [#76](https://github.com/OneBusAway/go-gtfs/pull/76) interpolate timepoints that share a time · [#75](https://github.com/OneBusAway/go-gtfs/pull/75) default empty route colors · [#79](https://github.com/OneBusAway/go-gtfs/pull/79), [#80](https://github.com/OneBusAway/go-gtfs/pull/80), [#85](https://github.com/OneBusAway/go-gtfs/pull/85) trim spaces in GTFS cells · [#87](https://github.com/OneBusAway/go-gtfs/pull/87) deterministic vehicle order · [#92](https://github.com/OneBusAway/go-gtfs/pull/92) treat digit-free time cells as missing
- **sidecar (7):** [#115](https://github.com/OneBusAway/sidecar/pull/115) headsign fallback · [#93](https://github.com/OneBusAway/sidecar/pull/93) alert translation validation · [#161](https://github.com/OneBusAway/sidecar/pull/161) reject survey IDs float64 can't represent · [#168](https://github.com/OneBusAway/sidecar/pull/168) trim/validate region OBA API keys · [#160](https://github.com/OneBusAway/sidecar/pull/160), [#92](https://github.com/OneBusAway/sidecar/pull/92), [#87](https://github.com/OneBusAway/sidecar/pull/87)
- **watchdog (6):** [#423](https://github.com/OneBusAway/watchdog/pull/423) DST edge cases · [#530](https://github.com/OneBusAway/watchdog/pull/530) accept `H:MM:SS` stop times · [#548](https://github.com/OneBusAway/watchdog/pull/548) trim server URLs and validate `oba_base_url` · [#478](https://github.com/OneBusAway/watchdog/pull/478), [#503](https://github.com/OneBusAway/watchdog/pull/503) retire renamed metric series · [#502](https://github.com/OneBusAway/watchdog/pull/502) URL-escape the API key
- **wayfinder (4):** [#746](https://github.com/OneBusAway/wayfinder/pull/746) intermediate stops for transit legs · [#730](https://github.com/OneBusAway/wayfinder/pull/730) search-failure feedback · [#747](https://github.com/OneBusAway/wayfinder/pull/747) sanitize alert links · [#728](https://github.com/OneBusAway/wayfinder/pull/728) subway and cable-car icons
- **vehicle-positions (4):** [#837](https://github.com/OneBusAway/vehicle-positions/pull/837) keep the newer report on out-of-order writes · [#839](https://github.com/OneBusAway/vehicle-positions/pull/839) bearing where a shape repeats an end point · [#884](https://github.com/OneBusAway/vehicle-positions/pull/884) hide Go struct names in JSON errors · [#928](https://github.com/OneBusAway/vehicle-positions/pull/928) date trip status by active run in progress
- **maglev (1):** [#2237](https://github.com/OneBusAway/maglev/pull/2237) memoized block lookups (426 → 176 queries)

## In review

- **OneBusAway:** [go-gtfs #94](https://github.com/OneBusAway/go-gtfs/pull/94) treat whitespace-only flex window and time cells as empty · [wayfinder #748](https://github.com/OneBusAway/wayfinder/pull/748), [#749](https://github.com/OneBusAway/wayfinder/pull/749), [#751](https://github.com/OneBusAway/wayfinder/pull/751)
- **Kiwix / openZIM:** [mwoffliner #3015](https://github.com/openzim/mwoffliner/pull/3015) Kartographer map links on wikis with a localized `Special:` namespace · [python-scraperlib #425](https://github.com/openzim/python-scraperlib/pull/425) reject empty stream values in binary Metadata · [warc2zim #520](https://github.com/openzim/warc2zim/pull/520) accept lowercase `x`/`y`/`z` in charset detection · [ifixit #171](https://github.com/openzim/ifixit/pull/171) normalize `userid` string keys · [youtube #493](https://github.com/openzim/youtube/pull/493) filter date ranges on `videoPublishedAt`
- **CNCF:** [Jaeger #10024](https://github.com/jaegertracing/jaeger/pull/10024) *(approved)* · [ORAS #2484](https://github.com/oras-project/oras/pull/2484) per-repo OCI referrers backup/restore · [oras-go #1861](https://github.com/oras-project/oras-go/pull/1861) apply mirror `location` to matched prefix · [Kmesh #1977](https://github.com/kmesh-net/kmesh/pull/1977), [#1983](https://github.com/kmesh-net/kmesh/pull/1983), [#1987](https://github.com/kmesh-net/kmesh/pull/1987), [#1989](https://github.com/kmesh-net/kmesh/pull/1989)
- **Frontend & AI:** [Svelte #19558](https://github.com/sveltejs/svelte/pull/19558) · [Editor.js #3041](https://github.com/codex-team/editor.js/pull/3041), [#3072](https://github.com/codex-team/editor.js/pull/3072) · [Lexical #9447](https://github.com/meta/lexical/pull/9447), [#9458](https://github.com/meta/lexical/pull/9458), [#9705](https://github.com/meta/lexical/pull/9705) · [Better Auth #12992](https://github.com/better-auth/better-auth/pull/12992), [#12993](https://github.com/better-auth/better-auth/pull/12993) · [TraceRoot #3013](https://github.com/traceroot-ai/traceroot/pull/3013)

## Also merged

[Preact #5387](https://github.com/preactjs/preact/pull/5387), [#5331](https://github.com/preactjs/preact/pull/5331) typed events and input attributes · [Openverse #5862](https://github.com/WordPress/openverse/pull/5862), [#5850](https://github.com/WordPress/openverse/pull/5850) self-hosted Redoc and Swagger UI assets · [T3 Code #23775](https://github.com/pingdotgg/t3code/pull/23775) no redundant keybinding notifications · [Editor.js #3048](https://github.com/codex-team/editor.js/pull/3048), [#3040](https://github.com/codex-team/editor.js/pull/3040) · [Stratus #32](https://github.com/stratus-emulator/stratus/pull/32), [#34](https://github.com/stratus-emulator/stratus/pull/34) (6 total) · [free-llm-api-hub #1095](https://github.com/pacocartones/free-llm-api-hub/pull/1095) Markdown heading anchor validator · `shoka-jp/obd2-mcp` (6) · `codepacct/codepact-core` (5)

[All merged PRs](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aplaylikeboy) · [All open PRs](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Aplaylikeboy)

## Current ventures

- **[CampusLoop](https://campusloop.space/) (`github.com/playlikeboy/campusloop`):** Verified student social app across **1,442 Indian colleges** gated by institutional email (`Hexclave` + Google + OAuth/OIDC). Five core surfaces — ranked campus feed/confessions/polls, events, free courses & branch PYQs, batch chat, and streaks/Loop Points — running on Next.js 16, Neon Postgres, Drizzle, Upstash Redis, Cloudflare Workers (`OpenNext`, R2/D1 caches, 5-min edge cron) and three Android beta channels (`Expo`, `Capacitor`, `TWA`).
- **[RUXs](https://ruxs.in/) (`github.com/playlikeboy/ruxs`):** Operating layer for recurring neighbourhood household services (daily tiffins, 20L returnable water cans, milk, local services). Four surfaces (`/` static marketing, `/app` household + passwordless `/c/[token]`, `/merchant-panel` morning run sheets & billing, `/admin`) + Capacitor Android wrapper — built with integer-paise append-only ledgers (`ledger_entries` with idempotency keys), IST daily cutoffs, Postgres vendor-type triggers, and Hyperdrive pooling on Cloudflare Workers.

## Side projects & systems

- **[SketchFlow](https://sketchflow.space/) (`github.com/playlikeboy/sketchflow`):** Excalidraw canvas + BlockNote Markdown editor side-by-side. Saves commit atomically via GitHub's Git Data Trees API to a repository you own, backed by 0ms user-partitioned IndexedDB drafts, live dark/light stroke contrast normalization, Neon Postgres pointers, and Next.js 16 on Cloudflare Workers.
- **[Daksha — formerly Debo](https://daksha.life/) (`github.com/playlikeboy/daksha`):** A friendly assistant that remembers your life: journal by text, voice, or video and ask questions grounded in your entries with explicit sources. LiveKit voice calls, connected apps with approval, Hono API, Expo/React Native Android build, Playwright browser worker, and Neon Postgres.
- **[RAJ — Calcutta 1940](https://raj.campusloop.space/) (`github.com/playlikeboy/RAJ`):** Third-person open-world 3D crime story across 15 historical 1940 Calcutta districts, 36 missions in 7 chapters, period vehicles, drivable trams, monsoon weather, and ambient occlusion (`n8ao`) built from scratch in JavaScript and Three.js r187 on Cloudflare Workers.
- **Leadership & earlier builds:** Tech Lead, Bitotsav '26 (~5,000 participants, offline-capable signed-QR gate entry); Joint Secretary, [ACM BIT Mesra](https://acm.bitmesra.ac.in/) 2026–27; [SopKit](https://sopkit.github.io) (605+ client-side tools); [IndexFast](https://indexfast.co); [ScriptlyStore](https://scriptly.store) · [all case studies](https://playlikeboy.github.io/projects).

## Writing (Technical deep dives)

- [Cutting 426 database round-trips per transit stop down to 176 in OneBusAway Maglev](https://playlikeboy.github.io/blog/block-lookup-memoization-in-maglev)
- [Stopping unbounded DNS refresh amplification in Kmesh with client-go workqueues](https://playlikeboy.github.io/blog/deduplicating-dns-workqueues-in-kmesh)
- [Isolating OCI referrers across repositories sharing identical digests in ORAS](https://playlikeboy.github.io/blog/isolating-oci-referrers-in-oras-backup)
- [Building SketchFlow: local-first canvas state, runtime stroke contrast, and atomic Git Tree commits](https://playlikeboy.github.io/blog/local-first-excalidraw-git-tree-sync)
- [Append-only integer ledgers, IST cutoffs, and Hyperdrive Postgres in RUXs](https://playlikeboy.github.io/blog/append-only-paise-ledgers-in-ruxs)
- [A nil pointer in Kmesh's CNI plugin, and the fallback that never ran](https://playlikeboy.github.io/blog/kmesh-cni-nil-crash)
- [Ctrl+C in gemini-cli didn't cancel chat compression](https://playlikeboy.github.io/blog/cancelling-a-turn-in-gemini-cli)
- [Designing IndexFast's MCP server for agents, not people](https://playlikeboy.github.io/blog/an-mcp-server-agents-can-use)

## Support my open-source & indie work

- [Razorpay (INR)](https://razorpay.me/@iamsh) · [PayPal (International)](https://paypal.me/sh20raj)

---

Go · TypeScript · Svelte / React · Python · PostgreSQL · Three.js · Linux · Open to internships and new-grad roles: [roles](https://playlikeboy.github.io/roles/sde)

<sub>Counts from GitHub search, 7 Dec 2026; own and affiliated orgs excluded.</sub>
