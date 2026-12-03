# Shaswat Raj

B.Tech CSE student at BIT Mesra (graduating 2028). I find bugs in open-source projects I don't maintain, write the failing test, and fix them.

**68 pull requests merged in other people's projects in the last 12 months, 26 of them across six [OneBusAway](https://github.com/OneBusAway) repos.**
Focus for 2027: **OneBusAway / Open Transit Software Foundation**, **Kiwix / openZIM**, and **CNCF** (Jaeger, Kmesh, ORAS).

- **OneBusAway maglev** [#2237](https://github.com/OneBusAway/maglev/pull/2237): memoized GTFS block and trip lookups; the tested arrivals query count dropped from 426 to 176.
- **OneBusAway watchdog** [#423](https://github.com/OneBusAway/watchdog/pull/423): fixed daylight-saving gaps in trip classification.
- **Jaeger** [#10024](https://github.com/jaegertracing/jaeger/pull/10024) *(approved)*: reject out-of-range sampling parameters in file strategies instead of serving them to SDKs.
- **Svelte** [#19558](https://github.com/sveltejs/svelte/pull/19558) *(in review)*: outro transitions read their parameters from the state before removal, fixing a `TypeError` ([#16713](https://github.com/sveltejs/svelte/issues/16713)).
- **Editor.js** [#3049](https://github.com/codex-team/editor.js/pull/3049): kept inline formatting when converting between Tools (3 merged).

[Portfolio](https://playlikeboy.github.io) · [Resume](https://playlikeboy.github.io/resume.pdf) · [Bug journal](https://playlikeboy.github.io/bugs) · [sh20raj@gmail.com](mailto:sh20raj@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sh20raj/)

---

## OneBusAway (26 merged)

- **go-gtfs (7):** [#74](https://github.com/OneBusAway/go-gtfs/pull/74) link vehicle positions without a descriptor to their trip · [#76](https://github.com/OneBusAway/go-gtfs/pull/76) interpolate timepoints that share a time · [#75](https://github.com/OneBusAway/go-gtfs/pull/75) default empty route colors · [#79](https://github.com/OneBusAway/go-gtfs/pull/79), [#80](https://github.com/OneBusAway/go-gtfs/pull/80), [#85](https://github.com/OneBusAway/go-gtfs/pull/85) trim spaces in GTFS cells · [#87](https://github.com/OneBusAway/go-gtfs/pull/87) deterministic vehicle order
- **sidecar (6):** [#115](https://github.com/OneBusAway/sidecar/pull/115) headsign fallback · [#93](https://github.com/OneBusAway/sidecar/pull/93) alert translation validation · [#161](https://github.com/OneBusAway/sidecar/pull/161) reject survey IDs float64 can't represent · [#160](https://github.com/OneBusAway/sidecar/pull/160), [#92](https://github.com/OneBusAway/sidecar/pull/92), [#87](https://github.com/OneBusAway/sidecar/pull/87)
- **watchdog (5):** [#423](https://github.com/OneBusAway/watchdog/pull/423) DST edge cases · [#530](https://github.com/OneBusAway/watchdog/pull/530) accept `H:MM:SS` stop times · [#478](https://github.com/OneBusAway/watchdog/pull/478), [#503](https://github.com/OneBusAway/watchdog/pull/503) retire renamed metric series · [#502](https://github.com/OneBusAway/watchdog/pull/502) URL-escape the API key
- **wayfinder (4):** [#746](https://github.com/OneBusAway/wayfinder/pull/746) intermediate stops for transit legs · [#730](https://github.com/OneBusAway/wayfinder/pull/730) search-failure feedback · [#747](https://github.com/OneBusAway/wayfinder/pull/747) sanitize alert links · [#728](https://github.com/OneBusAway/wayfinder/pull/728) subway and cable-car icons
- **vehicle-positions (3):** [#837](https://github.com/OneBusAway/vehicle-positions/pull/837) keep the newer report on out-of-order writes · [#839](https://github.com/OneBusAway/vehicle-positions/pull/839) bearing where a shape repeats an end point · [#884](https://github.com/OneBusAway/vehicle-positions/pull/884) hide Go struct names in JSON errors
- **maglev (1):** [#2237](https://github.com/OneBusAway/maglev/pull/2237) memoized block lookups (426 → 176 queries)

## In review

- **Kiwix / openZIM:** [mwoffliner #3015](https://github.com/openzim/mwoffliner/pull/3015) Kartographer map links on wikis with a localized `Special:` namespace · issue [python-scraperlib #422](https://github.com/openzim/python-scraperlib/issues/422)
- **CNCF:** [Jaeger #10024](https://github.com/jaegertracing/jaeger/pull/10024) (approved) · [Kmesh #1977](https://github.com/kmesh-net/kmesh/pull/1977), [#1983](https://github.com/kmesh-net/kmesh/pull/1983), [#1987](https://github.com/kmesh-net/kmesh/pull/1987), [#1989](https://github.com/kmesh-net/kmesh/pull/1989) · issue [ORAS #2478](https://github.com/oras-project/oras/issues/2478)
- **Frontend:** [Svelte #19558](https://github.com/sveltejs/svelte/pull/19558) · [Editor.js #3041](https://github.com/codex-team/editor.js/pull/3041) · [Lexical #9705](https://github.com/meta/lexical/pull/9705)

## Also merged

[Preact #5387](https://github.com/preactjs/preact/pull/5387) typed capture variants for toggle, dialog and command events · [Openverse #5862](https://github.com/WordPress/openverse/pull/5862) self-hosted Redoc and Swagger UI assets · [T3 Code #23775](https://github.com/pingdotgg/t3code/pull/23775) no redundant keybinding notifications · [Editor.js #3048](https://github.com/codex-team/editor.js/pull/3048), [#3040](https://github.com/codex-team/editor.js/pull/3040) · [Stratus #32](https://github.com/stratus-emulator/stratus/pull/32), [#34](https://github.com/stratus-emulator/stratus/pull/34) DynamoDB capacity reporting and S3 bucket tagging

[All merged PRs](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aplaylikeboy) · [All open PRs](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Aplaylikeboy)

## Outside open source

- **Tech Lead, Bitotsav '26:** registration, points and signed-QR entry that works offline, for ~5,000 participants; ran it live. Joint Secretary, [ACM BIT Mesra](https://acm.bitmesra.ac.in/) 2026–27.
- **[SopKit](https://sopkit.github.io):** 605+ browser tools that process files client-side; built and run solo.
- Founded [CampusLoop](https://campusloop.space), [IndexFast](https://indexfast.co), [RUXs](https://ruxs.in) and [ScriptlyStore](https://scriptly.store): [case studies](https://playlikeboy.github.io).

## Writing

- [A nil pointer in Kmesh's CNI plugin, and the fallback that never ran](https://playlikeboy.github.io/blog/kmesh-cni-nil-crash)
- [Ctrl+C in gemini-cli didn't cancel chat compression](https://playlikeboy.github.io/blog/cancelling-a-turn-in-gemini-cli)

Go · TypeScript · Svelte / React · Python · PostgreSQL · Linux · Open to internships and new-grad roles: [roles](https://playlikeboy.github.io/roles/sde)

<sub>Counts from GitHub search, 4 Dec 2026; own and affiliated orgs excluded.</sub>
