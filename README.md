<div align="center">
  <h1>Shaswat Raj</h1>
  <p><strong>Software Engineer · Open-source Contributor · Indie Builder</strong></p>
  <p>I turn production bugs into fixes, and ideas into software people can use.</p>
  <p>B.Tech CSE @ Birla Institute of Technology, Mesra · Class of 2028</p>

<p>
  <a href="https://playlikeboy.github.io"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://playlikeboy.github.io/resume.pdf"><img src="https://img.shields.io/badge/Resume-374151?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume" /></a>
  <a href="https://www.linkedin.com/in/sh20raj/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:sh20raj@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

</div>

---

## At a glance

<table>
  <tr>
    <td align="center" width="33%">
      <h2>73</h2>
      <strong>upstream PRs merged</strong><br />
      <sub>Across other people's projects · last 12 months</sub>
    </td>
    <td align="center" width="33%">
      <h2>30</h2>
      <strong>OneBusAway PRs merged</strong><br />
      <sub>Across six repositories</sub>
    </td>
    <td align="center" width="33%">
      <h2>2027</h2>
      <strong>Open-source focus</strong><br />
      <sub>Transit · Kiwix · CNCF</sub>
    </td>
  </tr>
</table>

I enjoy the engineering work that happens after the happy path: reproducing hard bugs, writing regression tests, understanding systems I didn't build, and shipping fixes that hold up in production. I also build edge-first products from idea to deployment.

## Open-source work

A few contributions that show the kind of problems I like solving:

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/OneBusAway/maglev/pull/2237">OneBusAway · Maglev #2237</a></strong><br />
      Memoized block lookups and shared service-ID slice keys across sibling trips. The tested arrivals query count fell from <strong>426 to 176</strong>.
      <br /><sub>Deep dive: <a href="https://playlikeboy.github.io/blog/block-lookup-memoization-in-maglev">Block lookup memoization</a></sub>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/OneBusAway/watchdog/pull/423">OneBusAway · Watchdog #423</a></strong><br />
      Fixed daylight-saving-time gaps in trip classification.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/jaegertracing/jaeger/pull/10024">Jaeger #10024</a></strong> <sub>Approved</sub><br />
      Reject out-of-range sampling parameters and null entries at startup and hot reload, instead of passing invalid configuration to SDKs.
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/kmesh-net/kmesh/pull/1987">Kmesh #1987</a> · <a href="https://github.com/kmesh-net/kmesh/pull/1989">#1989</a></strong> <sub>In review</sub><br />
      Deduplicated DNS refresh work by domain and fixed a nil-pointer panic in kmesh-cni.
      <br /><sub>Deep dive: <a href="https://playlikeboy.github.io/blog/deduplicating-dns-workqueues-in-kmesh">DNS workqueue deduplication</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/oras-project/oras/pull/2484">ORAS #2484</a></strong> <sub>In review</sub><br />
      Isolated per-repository OCI referrers during multi-repository backup and restore.
      <br /><sub>Deep dive: <a href="https://playlikeboy.github.io/blog/isolating-oci-referrers-in-oras-backup">OCI referrer isolation</a></sub>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/sveltejs/svelte/pull/19558">Svelte #19558</a></strong> <sub>In review</sub><br />
      Fixed outro transitions reading parameters from state before removal, preventing a TypeError.
    </td>
  </tr>
</table>

<details>
  <summary><strong>OneBusAway: all 30 merged PRs across six repositories</strong></summary>

  - **go-gtfs (8):** <a href="https://github.com/OneBusAway/go-gtfs/pull/74">#74</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/76">#76</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/75">#75</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/79">#79</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/80">#80</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/85">#85</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/87">#87</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/92">#92</a>
  - **sidecar (7):** <a href="https://github.com/OneBusAway/sidecar/pull/115">#115</a> · <a href="https://github.com/OneBusAway/sidecar/pull/93">#93</a> · <a href="https://github.com/OneBusAway/sidecar/pull/161">#161</a> · <a href="https://github.com/OneBusAway/sidecar/pull/168">#168</a> · <a href="https://github.com/OneBusAway/sidecar/pull/160">#160</a> · <a href="https://github.com/OneBusAway/sidecar/pull/92">#92</a> · <a href="https://github.com/OneBusAway/sidecar/pull/87">#87</a>
  - **watchdog (6):** <a href="https://github.com/OneBusAway/watchdog/pull/423">#423</a> · <a href="https://github.com/OneBusAway/watchdog/pull/530">#530</a> · <a href="https://github.com/OneBusAway/watchdog/pull/548">#548</a> · <a href="https://github.com/OneBusAway/watchdog/pull/478">#478</a> · <a href="https://github.com/OneBusAway/watchdog/pull/503">#503</a> · <a href="https://github.com/OneBusAway/watchdog/pull/502">#502</a>
  - **wayfinder (4):** <a href="https://github.com/OneBusAway/wayfinder/pull/746">#746</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/730">#730</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/747">#747</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/728">#728</a>
  - **vehicle-positions (4):** <a href="https://github.com/OneBusAway/vehicle-positions/pull/837">#837</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/839">#839</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/884">#884</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/928">#928</a>
  - **maglev (1):** <a href="https://github.com/OneBusAway/maglev/pull/2237">#2237</a>

</details>

<details>
  <summary><strong>More merged work and current reviews</strong></summary>

  **Also merged:** <a href="https://github.com/preactjs/preact/pull/5387">Preact #5387</a> · <a href="https://github.com/preactjs/preact/pull/5331">#5331</a> · <a href="https://github.com/WordPress/openverse/pull/5862">Openverse #5862</a> · <a href="https://github.com/WordPress/openverse/pull/5850">#5850</a> · <a href="https://github.com/pingdotgg/t3code/pull/23775">T3 Code #23775</a> · <a href="https://github.com/codex-team/editor.js/pull/3048">Editor.js #3048</a> · <a href="https://github.com/codex-team/editor.js/pull/3040">#3040</a> · <a href="https://github.com/stratus-emulator/stratus/pull/32">Stratus #32</a> · <a href="https://github.com/stratus-emulator/stratus/pull/34">#34</a> · <a href="https://github.com/pacocartones/free-llm-api-hub/pull/1095">free-llm-api-hub #1095</a> · plus contributions to shoka-jp/obd2-mcp and codepacct/codepact-core.

  **In review:**
  - **OneBusAway:** <a href="https://github.com/OneBusAway/go-gtfs/pull/94">go-gtfs #94</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/748">wayfinder #748</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/749">#749</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/751">#751</a>
  - **Kiwix / openZIM:** <a href="https://github.com/openzim/mwoffliner/pull/3015">mwoffliner #3015</a> · <a href="https://github.com/openzim/python-scraperlib/pull/425">python-scraperlib #425</a> · <a href="https://github.com/openzim/warc2zim/pull/520">warc2zim #520</a> · <a href="https://github.com/openzim/ifixit/pull/171">ifixit #171</a> · <a href="https://github.com/openzim/youtube/pull/493">youtube #493</a>
  - **CNCF:** <a href="https://github.com/jaegertracing/jaeger/pull/10024">Jaeger #10024</a> · <a href="https://github.com/oras-project/oras/pull/2484">ORAS #2484</a> · <a href="https://github.com/oras-project/oras-go/pull/1861">oras-go #1861</a> · <a href="https://github.com/kmesh-net/kmesh/pull/1977">Kmesh #1977</a> · <a href="https://github.com/kmesh-net/kmesh/pull/1983">#1983</a> · <a href="https://github.com/kmesh-net/kmesh/pull/1987">#1987</a> · <a href="https://github.com/kmesh-net/kmesh/pull/1989">#1989</a>
  - **Frontend / AI:** <a href="https://github.com/sveltejs/svelte/pull/19558">Svelte #19558</a> · <a href="https://github.com/codex-team/editor.js/pull/3041">Editor.js #3041</a> · <a href="https://github.com/codex-team/editor.js/pull/3072">#3072</a> · <a href="https://github.com/facebook/lexical/pull/9447">Lexical #9447</a> · <a href="https://github.com/facebook/lexical/pull/9458">#9458</a> · <a href="https://github.com/facebook/lexical/pull/9705">#9705</a> · <a href="https://github.com/better-auth/better-auth/pull/12992">Better Auth #12992</a> · <a href="https://github.com/better-auth/better-auth/pull/12993">#12993</a> · <a href="https://github.com/traceroot-ai/traceroot/pull/3013">TraceRoot #3013</a>

</details>

[All merged PRs](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aplaylikeboy) · [All open PRs](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Aplaylikeboy)

## Things I'm building

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://campusloop.space/">CampusLoop</a></h3>
      A verified student network across <strong>1,442 Indian colleges</strong>, with campus feeds, events, courses and PYQs, batch chat, and student streaks.
      <br /><sub>Next.js 16 · Neon · Drizzle · Upstash · Cloudflare Workers · Expo</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://ruxs.in/">RUXs</a></h3>
      An operating layer for neighbourhood services: tiffins, returnable water cans, milk, and local providers. Includes household, merchant, and admin workflows.
      <br /><sub>Postgres · Cloudflare Workers · Hyperdrive · Capacitor</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://sketchflow.space/">SketchFlow</a></h3>
      A local-first Excalidraw canvas and BlockNote editor that saves atomically to a Git repository you own.
      <br /><sub>Next.js 16 · IndexedDB · Neon · Git Data Trees API</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://daksha.life/">Daksha</a></h3>
      A personal assistant for journaling by text, voice, or video, then asking questions grounded in your entries with explicit sources.
      <br /><sub>React Native · LiveKit · Hono · Playwright · Neon</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://raj.campusloop.space/">RAJ — Calcutta 1940</a></h3>
      A third-person open-world story set across 15 historical Calcutta districts, with 36 missions in seven chapters.
      <br /><sub>JavaScript · Three.js r187 · Cloudflare Workers</sub>
    </td>
    <td width="50%" valign="top">
      <h3>Earlier builds</h3>
      <a href="https://sopkit.github.io">SopKit</a> · <a href="https://indexfast.co">IndexFast</a> · <a href="https://scriptly.store">ScriptlyStore</a> · <a href="https://playlikeboy.github.io/projects">More projects & case studies</a>
    </td>
  </tr>
</table>

## Writing

Technical notes from debugging and building real systems:

- [Cutting 426 database round-trips per transit stop down to 176 in OneBusAway Maglev](https://playlikeboy.github.io/blog/block-lookup-memoization-in-maglev)
- [Stopping unbounded DNS refresh amplification in Kmesh with client-go workqueues](https://playlikeboy.github.io/blog/deduplicating-dns-workqueues-in-kmesh)
- [Isolating OCI referrers across repositories sharing identical digests in ORAS](https://playlikeboy.github.io/blog/isolating-oci-referrers-in-oras-backup)
- [Building SketchFlow: local-first canvas state, runtime stroke contrast, and atomic Git Tree commits](https://playlikeboy.github.io/blog/local-first-excalidraw-git-tree-sync)
- [Append-only integer ledgers, IST cutoffs, and Hyperdrive Postgres in RUXs](https://playlikeboy.github.io/blog/append-only-paise-ledgers-in-ruxs)
- [A nil pointer in Kmesh's CNI plugin, and the fallback that never ran](https://playlikeboy.github.io/blog/kmesh-cni-nil-crash)
- [Ctrl+C in gemini-cli didn't cancel chat compression](https://playlikeboy.github.io/blog/cancelling-a-turn-in-gemini-cli)
- [Designing IndexFast's MCP server for agents, not people](https://playlikeboy.github.io/blog/an-mcp-server-agents-can-use)

## Beyond the code

- **Tech Lead, Bitotsav '26:** helped build the tech platform for a festival with around 5,000 participants.
- **Joint Secretary, ACM BIT Mesra (2026–27).**
- **Focus for 2027:** OneBusAway / Open Transit Software Foundation, Kiwix / openZIM, and CNCF projects including Jaeger, Kmesh, and ORAS.

## Stack

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
</p>

## Let's connect

Interested in open-source engineering, product infrastructure, and building useful software. Open to software engineering internships and new-grad roles.

<p>
  <a href="https://playlikeboy.github.io">Portfolio</a> ·
  <a href="https://playlikeboy.github.io/resume.pdf">Résumé</a> ·
  <a href="https://www.linkedin.com/in/sh20raj/">LinkedIn</a> ·
  <a href="mailto:sh20raj@gmail.com">Email</a> ·
  <a href="https://gitlab.com/SH20RAJ">GitLab</a>
</p>

Support my open-source and indie work: <a href="https://razorpay.me/@iamsh">Razorpay</a> · <a href="https://paypal.me/sh20raj">PayPal</a>

<sub>Contribution counts based on GitHub search, 7 December 2026. Own and affiliated organisations excluded.</sub>
