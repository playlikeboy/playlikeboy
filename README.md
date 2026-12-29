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
      <h2>153</h2>
      <strong>upstream PRs merged</strong><br />
      <sub>Across other people's projects · last 12 months</sub>
    </td>
    <td align="center" width="33%">
      <h2>67</h2>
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
      <br /><sub>Deep dive: <a href="https://playlikeboy.github.io/blog/service-days-and-daylight-saving">The bus day that starts at 11 pm</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/oras-project/oras-go/pull/1861">ORAS · oras-go #1861</a></strong> <sub>Merged</sub><br />
      Applied <code>registries.conf</code> mirror locations to the prefix that matched, so mirrored pulls stop hitting 404s and falling back.
      <br /><sub>Deep dive: <a href="https://playlikeboy.github.io/blog/registry-mirrors-asked-for-the-wrong-path">Registry mirrors asked for the wrong path</a></sub>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/kmesh-net/kmesh/pull/1987">Kmesh #1987</a> · <a href="https://github.com/kmesh-net/kmesh/pull/1989">#1989</a></strong> <sub>In review</sub><br />
      Deduplicated DNS refresh work by domain and fixed a nil-pointer panic in kmesh-cni.
      <br /><sub>Deep dive: <a href="https://playlikeboy.github.io/blog/deduplicating-dns-workqueues-in-kmesh">DNS workqueue deduplication</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/codex-team/editor.js/pull/3049">Editor.js #3049</a></strong> <sub>Merged</sub><br />
      Kept bold, italics and links when a block is converted to another type; the new block's field rules had been read as a list of allowed tags.
      <br /><sub>Deep dive: <a href="https://playlikeboy.github.io/blog/converting-a-block-lost-its-bold">Converting a block lost its bold</a></sub>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/sveltejs/svelte/pull/19558">Svelte #19558</a></strong> <sub>In review</sub><br />
      Fixed outro transitions reading parameters from state before removal, preventing a TypeError.
    </td>
  </tr>
</table>

<details>
  <summary><strong>OneBusAway: all 67 merged PRs across six repositories</strong></summary>

  - **go-gtfs (26):** <a href="https://github.com/OneBusAway/go-gtfs/pull/464">#464</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/462">#462</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/163">#163</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/141">#141</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/132">#132</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/120">#120</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/116">#116</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/107">#107</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/106">#106</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/105">#105</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/103">#103</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/102">#102</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/100">#100</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/99">#99</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/98">#98</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/96">#96</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/95">#95</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/94">#94</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/92">#92</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/87">#87</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/85">#85</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/80">#80</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/79">#79</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/76">#76</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/75">#75</a> · <a href="https://github.com/OneBusAway/go-gtfs/pull/74">#74</a>
  - **sidecar (12):** <a href="https://github.com/OneBusAway/sidecar/pull/477">#477</a> · <a href="https://github.com/OneBusAway/sidecar/pull/246">#246</a> · <a href="https://github.com/OneBusAway/sidecar/pull/222">#222</a> · <a href="https://github.com/OneBusAway/sidecar/pull/221">#221</a> · <a href="https://github.com/OneBusAway/sidecar/pull/219">#219</a> · <a href="https://github.com/OneBusAway/sidecar/pull/168">#168</a> · <a href="https://github.com/OneBusAway/sidecar/pull/161">#161</a> · <a href="https://github.com/OneBusAway/sidecar/pull/160">#160</a> · <a href="https://github.com/OneBusAway/sidecar/pull/115">#115</a> · <a href="https://github.com/OneBusAway/sidecar/pull/93">#93</a> · <a href="https://github.com/OneBusAway/sidecar/pull/92">#92</a> · <a href="https://github.com/OneBusAway/sidecar/pull/87">#87</a>
  - **vehicle-positions (11):** <a href="https://github.com/OneBusAway/vehicle-positions/pull/1578">#1578</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/1459">#1459</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/1324">#1324</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/1311">#1311</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/1278">#1278</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/1135">#1135</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/1130">#1130</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/928">#928</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/884">#884</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/839">#839</a> · <a href="https://github.com/OneBusAway/vehicle-positions/pull/837">#837</a>
  - **wayfinder (10):** <a href="https://github.com/OneBusAway/wayfinder/pull/755">#755</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/754">#754</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/749">#749</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/753">#753</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/751">#751</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/750">#750</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/747">#747</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/746">#746</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/730">#730</a> · <a href="https://github.com/OneBusAway/wayfinder/pull/728">#728</a>
  - **watchdog (7):** <a href="https://github.com/OneBusAway/watchdog/pull/676">#676</a> · <a href="https://github.com/OneBusAway/watchdog/pull/548">#548</a> · <a href="https://github.com/OneBusAway/watchdog/pull/530">#530</a> · <a href="https://github.com/OneBusAway/watchdog/pull/503">#503</a> · <a href="https://github.com/OneBusAway/watchdog/pull/502">#502</a> · <a href="https://github.com/OneBusAway/watchdog/pull/478">#478</a> · <a href="https://github.com/OneBusAway/watchdog/pull/423">#423</a>
  - **maglev (1):** <a href="https://github.com/OneBusAway/maglev/pull/2237">#2237</a>

</details>

<details>
  <summary><strong>More merged work and current reviews</strong></summary>

  **Also merged:** <a href="https://github.com/oras-project/oras-go/pull/1988">oras-go #1988</a> · <a href="https://github.com/oras-project/oras-go/pull/1987">#1987</a> · <a href="https://github.com/oras-project/oras-go/pull/1985">#1985</a> · <a href="https://github.com/oras-project/oras-go/pull/1978">#1978</a> · <a href="https://github.com/oras-project/oras-go/pull/1955">#1955</a> · <a href="https://github.com/oras-project/oras-go/pull/1939">#1939</a> · <a href="https://github.com/oras-project/oras-go/pull/1938">#1938</a> · <a href="https://github.com/oras-project/oras-go/pull/1871">#1871</a> · <a href="https://github.com/oras-project/oras-go/pull/1861">#1861</a> · <a href="https://github.com/codex-team/editor.js/pull/3072">editor.js #3072</a> · <a href="https://github.com/codex-team/editor.js/pull/3041">#3041</a> · <a href="https://github.com/codex-team/editor.js/pull/3049">#3049</a> · <a href="https://github.com/codex-team/editor.js/pull/3048">#3048</a> · <a href="https://github.com/codex-team/editor.js/pull/3040">#3040</a> · <a href="https://github.com/mofa-org/mofa/pull/1594">mofa #1594</a> · <a href="https://github.com/mofa-org/mofa/pull/1587">#1587</a> · <a href="https://github.com/mofa-org/mofa/pull/1577">#1577</a> · <a href="https://github.com/openzim/warc2zim/pull/527">warc2zim #527</a> · <a href="https://github.com/openzim/warc2zim/pull/520">#520</a> · <a href="https://github.com/WordPress/openverse/pull/5862">openverse #5862</a> · <a href="https://github.com/WordPress/openverse/pull/5850">#5850</a> · <a href="https://github.com/preactjs/preact/pull/5387">preact #5387</a> · <a href="https://github.com/preactjs/preact/pull/5331">#5331</a> · <a href="https://github.com/oras-project/oras/pull/2715">oras #2715</a> · <a href="https://github.com/radix-ui/primitives/pull/4252">primitives #4252</a> · <a href="https://github.com/openzim/ifixit/pull/171">ifixit #171</a> · <a href="https://github.com/openzim/youtube/pull/493">youtube #493</a> · <a href="https://github.com/pingdotgg/t3code/pull/23775">t3code #23775</a> · <a href="https://github.com/google-gemini/gemini-cli/commit/f11bd3d0797f1626929b9d095efcb5816c18900c">gemini-cli #20778</a>. The rest are on the <a href="https://playlikeboy.github.io/open-source">open-source page</a>.

  **In review:**
  - **OneBusAway:** <a href="https://github.com/OneBusAway/sdk-config/pull/44">sdk-config #44</a> · <a href="https://github.com/OneBusAway/sdk-config/pull/43">#43</a> · <a href="https://github.com/OneBusAway/sdk-config/pull/36">#36</a> · <a href="https://github.com/OneBusAway/sdk-config/pull/35">#35</a> · <a href="https://github.com/OneBusAway/python-sdk/pull/361">python-sdk #361</a> · <a href="https://github.com/OneBusAway/waystation/pull/122">waystation #122</a>
  - **Kiwix / openZIM:** <a href="https://github.com/openzim/sotoki/pull/460">sotoki #460</a> · <a href="https://github.com/openzim/mindtouch/pull/152">mindtouch #152</a> · <a href="https://github.com/openzim/zimit-frontend/pull/235">zimit-frontend #235</a> · <a href="https://github.com/openzim/youtube/pull/498">youtube #498</a> · <a href="https://github.com/openzim/ifixit/pull/190">ifixit #190</a> · <a href="https://github.com/openzim/zimit/pull/652">zimit #652</a> · <a href="https://github.com/openzim/warc2zim/pull/528">warc2zim #528</a> · <a href="https://github.com/openzim/python-scraperlib/pull/425">python-scraperlib #425</a> · <a href="https://github.com/openzim/mwoffliner/pull/3015">mwoffliner #3015</a>
  - **CNCF:** <a href="https://github.com/kmesh-net/kmesh/pull/1989">kmesh #1989</a> · <a href="https://github.com/kmesh-net/kmesh/pull/1987">#1987</a> · <a href="https://github.com/kmesh-net/kmesh/pull/1983">#1983</a> · <a href="https://github.com/kmesh-net/kmesh/pull/1977">#1977</a> · <a href="https://github.com/oras-project/oras/pull/2819">oras #2819</a> · <a href="https://github.com/oras-project/oras-go/pull/2023">oras-go #2023</a> · <a href="https://github.com/prometheus/alertmanager/pull/5823">alertmanager #5823</a> · <a href="https://github.com/prometheus/client_golang/pull/2266">client_golang #2266</a>
  - **Frontend / AI:** <a href="https://github.com/meta/lexical/pull/9705">lexical #9705</a> · <a href="https://github.com/meta/lexical/pull/9458">#9458</a> · <a href="https://github.com/meta/lexical/pull/9447">#9447</a> · <a href="https://github.com/codex-team/editor.js/pull/3108">editor.js #3108</a> · <a href="https://github.com/sveltejs/svelte/pull/19558">svelte #19558</a> · <a href="https://github.com/traceroot-ai/traceroot/pull/3013">traceroot #3013</a> · <a href="https://github.com/micromark/micromark/pull/255">micromark #255</a>

</details>

[Full list on my site](https://playlikeboy.github.io/open-source) · [All merged PRs](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Aplaylikeboy) · [All open PRs](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Aplaylikeboy)

## Things I'm building

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://campusloop.space/">CampusLoop</a></h3>
      A social app for college students, with campus feeds, events, courses and PYQs, batch chat, and streaks. Anyone can join; a college email or GitHub Student Pack earns a verified tick. The directory lists <strong>35,352 colleges in 199 countries</strong>.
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
      <a href="https://sopkit.github.io">SopKit</a> · <a href="https://indexfast.co">IndexFast</a> · <a href="https://scriptly.store">ScriptlyStore</a> · <a href="https://playlikeboy.github.io/tomato-player/">Tomato Player</a> · <a href="https://playlikeboy.github.io/projects">More projects & case studies</a>
    </td>
  </tr>
</table>

## Writing

Technical notes from debugging and building real systems:

- [The bus day that starts at 11 pm](https://playlikeboy.github.io/blog/service-days-and-daylight-saving)
- [Zero is a time: bus stops that arrived at midnight](https://playlikeboy.github.io/blog/zero-is-a-time)
- [The mirror was fine. We asked it for the wrong path.](https://playlikeboy.github.io/blog/registry-mirrors-asked-for-the-wrong-path)
- [Convert to: and your bold text is gone](https://playlikeboy.github.io/blog/converting-a-block-lost-its-bold)
- [a-w: the three letters missing from a charset pattern](https://playlikeboy.github.io/blog/one-letter-range-in-a-charset-regex)
- [The road on this site is one division and some SVG](https://playlikeboy.github.io/blog/a-road-in-svg)
- [Cutting 426 database round-trips per transit stop down to 176 in OneBusAway Maglev](https://playlikeboy.github.io/blog/block-lookup-memoization-in-maglev)
- [Stopping unbounded DNS refresh amplification in Kmesh with client-go workqueues](https://playlikeboy.github.io/blog/deduplicating-dns-workqueues-in-kmesh)
- [Isolating OCI referrers across repositories sharing identical digests in ORAS](https://playlikeboy.github.io/blog/isolating-oci-referrers-in-oras-backup)
- [Building SketchFlow: local-first canvas state, runtime stroke contrast, and atomic Git Tree commits](https://playlikeboy.github.io/blog/local-first-excalidraw-git-tree-sync)
- [Append-only integer ledgers, IST cutoffs, and Hyperdrive Postgres in RUXs](https://playlikeboy.github.io/blog/append-only-paise-ledgers-in-ruxs)
- [A nil pointer in Kmesh's CNI plugin, and the fallback that never ran](https://playlikeboy.github.io/blog/kmesh-cni-nil-crash)
- [Ctrl+C in gemini-cli didn't cancel chat compression](https://playlikeboy.github.io/blog/cancelling-a-turn-in-gemini-cli)
- [Designing IndexFast's MCP server for agents, not people](https://playlikeboy.github.io/blog/an-mcp-server-agents-can-use)

[All posts](https://playlikeboy.github.io/blog) · [Timeline of merges, posts and launches](https://playlikeboy.github.io/timeline)

## Beyond the code

- **Tech Lead, Bitotsav '26:** helped build the tech platform for a festival with around 5,000 participants.
- **Joint Secretary, ACM BIT Mesra (2026–27).**
- **Focus for 2027:** OneBusAway / Open Transit Software Foundation, Kiwix / openZIM, and CNCF projects including Kmesh and ORAS.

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

<sub>Contribution counts based on GitHub search, 29 December 2026. Own and affiliated organisations excluded.</sub>
