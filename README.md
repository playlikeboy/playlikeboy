<div align="center">

<a href="https://playlikeboy.github.io"><img src="assets/readme/road.png" width="100%" alt="Shaswat Raj, in lit yellow letters beside a wet road at night, with a rider on a red motorcycle. I build and run my own products, and fix bugs in software I don't maintain." /></a>

<p>
  <a href="https://playlikeboy.github.io"><strong>Portfolio</strong></a> ·
  <a href="https://playlikeboy.github.io/resume.pdf"><strong>Résumé</strong></a> ·
  <a href="https://playlikeboy.github.io/proof"><strong>Check my claims</strong></a> ·
  <a href="https://www.linkedin.com/in/sh20raj/"><strong>LinkedIn</strong></a> ·
  <a href="mailto:sh20raj@gmail.com"><strong>Email</strong></a>
</p>

<p>B.Tech CSE at BIT Mesra, graduating in 2028. Open to internships and new-grad roles.</p>

</div>

<table>
  <tr>
    <td align="center" width="33%">
      <h2>153</h2>
      <strong>pull requests merged</strong><br />
      <sub>in other people's projects, last 12 months</sub>
    </td>
    <td align="center" width="33%">
      <h2>67</h2>
      <strong>of them in OneBusAway</strong><br />
      <sub>public transit software, six repositories</sub>
    </td>
    <td align="center" width="33%">
      <h2>8</h2>
      <strong>products I founded and run</strong><br />
      <sub>as the only engineer on each</sub>
    </td>
  </tr>
</table>

## Open-source work

Six bugs, in plain words:

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/OneBusAway/maglev/pull/2237">OneBusAway · Maglev #2237</a></strong><br />
      One arrivals request ran <strong>426</strong> SQL queries because it looked up the same schedules again for every related trip. Now it remembers them, and runs <strong>176</strong>.
      <br /><sub>The story: <a href="https://playlikeboy.github.io/blog/block-lookup-memoization-in-maglev">Block lookup memoization</a></sub>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/OneBusAway/watchdog/pull/423">OneBusAway · Watchdog #423</a></strong><br />
      On nights when the clocks change, trips were matched to the wrong day.
      <br /><sub>The story: <a href="https://playlikeboy.github.io/blog/service-days-and-daylight-saving">The bus day that starts at 11 pm</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/oras-project/oras-go/pull/1861">ORAS · oras-go #1861</a></strong> <sub>Merged</sub><br />
      Registry mirrors were asked for the wrong path, so every pull got a 404 and fell back to the primary.
      <br /><sub>The story: <a href="https://playlikeboy.github.io/blog/registry-mirrors-asked-for-the-wrong-path">Registry mirrors asked for the wrong path</a></sub>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/kmesh-net/kmesh/pull/1987">Kmesh #1987</a> · <a href="https://github.com/kmesh-net/kmesh/pull/1989">#1989</a></strong> <sub>In review</sub><br />
      DNS refreshes piled up for the same domain, and a config it couldn't read crashed the network plugin.
      <br /><sub>The story: <a href="https://playlikeboy.github.io/blog/deduplicating-dns-workqueues-in-kmesh">DNS workqueue deduplication</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/codex-team/editor.js/pull/3049">Editor.js #3049</a></strong> <sub>Merged</sub><br />
      Converting a block to another type removed its bold, italics and links.
      <br /><sub>The story: <a href="https://playlikeboy.github.io/blog/converting-a-block-lost-its-bold">Converting a block lost its bold</a></sub>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/sveltejs/svelte/pull/19558">Svelte #19558</a></strong> <sub>In review</sub><br />
      A closing animation could read state that was already gone, and throw an error.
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

## Products

I founded each of these and I'm the only engineer on it, so the billing, the outages and the support inbox are mine too.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://campusloop.space"><img src="https://playlikeboy.github.io/shots/campusloop-720.webp" alt="CampusLoop's home screen" /></a>
      <h3><a href="https://campusloop.space">CampusLoop</a></h3>
      The social app for college students, with a tick for the real ones. Its directory lists <strong>35,352 colleges in 199 countries</strong>.
      <br /><sub><a href="https://playlikeboy.github.io/projects/campusloop">Case study</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://ruxs.in"><img src="https://playlikeboy.github.io/shots/ruxs-720.webp" alt="RUXs's home screen" /></a>
      <h3><a href="https://ruxs.in">RUXs</a></h3>
      One app for your neighbourhood: kids' classes, a store, and daily tiffin, water and milk on one monthly bill.
      <br /><sub><a href="https://playlikeboy.github.io/projects/ruxs">Case study</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://sopkit.space"><img src="https://playlikeboy.github.io/shots/sopkit-720.webp" alt="SopKit's home screen" /></a>
      <h3><a href="https://sopkit.space">SopKit</a></h3>
      1,014 free tools for PDFs, images, text and code. It answered <strong>4.3 million requests</strong> in one 30-day window.
      <br /><sub><a href="https://playlikeboy.github.io/projects/sopkit">Case study</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://raj.campusloop.space"><img src="https://playlikeboy.github.io/shots/raj-960.webp" alt="RAJ: Calcutta 1940's home screen" /></a>
      <h3><a href="https://raj.campusloop.space">RAJ: Calcutta 1940</a></h3>
      An open-world crime story that runs in a browser tab, written from scratch in Three.js.
      <br /><sub><a href="https://playlikeboy.github.io/projects/raj">Case study</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://indexfast.co"><img src="https://playlikeboy.github.io/shots/indexfast-720.webp" alt="IndexFast's home screen" /></a>
      <h3><a href="https://indexfast.co">IndexFast</a></h3>
      You ship pages. It gets them found.
      <br /><sub><a href="https://playlikeboy.github.io/projects/indexfast">Case study</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://daksha.life"><img src="https://playlikeboy.github.io/shots/daksha-720.webp" alt="Daksha's home screen" /></a>
      <h3><a href="https://daksha.life">Daksha</a></h3>
      An assistant that remembers your life, and shows which entry each answer came from.
      <br /><sub><a href="https://playlikeboy.github.io/projects/daksha">Case study</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://sketchflow.space"><img src="https://playlikeboy.github.io/shots/sketchflow-720.webp" alt="SketchFlow's home screen" /></a>
      <h3><a href="https://sketchflow.space">SketchFlow</a></h3>
      Diagrams and notes saved to your own GitHub repo, one commit per save.
      <br /><sub><a href="https://playlikeboy.github.io/projects/sketchflow">Case study</a></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://scriptly.store"><img src="https://playlikeboy.github.io/shots/scriptly-720.webp" alt="ScriptlyStore's home screen" /></a>
      <h3><a href="https://scriptly.store">ScriptlyStore</a></h3>
      A marketplace for code. A file opens only for the person who paid.
      <br /><sub><a href="https://playlikeboy.github.io/projects/scriptly">Case study</a></sub>
    </td>
  </tr>
</table>

Also open source: [Tomato Player](https://playlikeboy.github.io/tomato-player/), a video player in 25 npm packages. [All projects](https://playlikeboy.github.io/projects)

## Writing

Bugs I fixed, and what I learned running my own products:

- [The bus day that starts at 11 pm](https://playlikeboy.github.io/blog/service-days-and-daylight-saving)
- [Zero is a time: bus stops that arrived at midnight](https://playlikeboy.github.io/blog/zero-is-a-time)
- [The mirror was fine. We asked it for the wrong path.](https://playlikeboy.github.io/blog/registry-mirrors-asked-for-the-wrong-path)
- [Convert to: and your bold text is gone](https://playlikeboy.github.io/blog/converting-a-block-lost-its-bold)
- [a-w: the three letters missing from a charset pattern](https://playlikeboy.github.io/blog/one-letter-range-in-a-charset-regex)
- [My road looked like 3D until I drew a person on it](https://playlikeboy.github.io/blog/a-road-in-svg)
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

- **Tech Lead, Bitotsav '26:** led and built the platform for a festival of about 5,000 participants, and ran it live. Passes could be checked at the gate without a network.
- **Joint Secretary, ACM BIT Mesra (2026–27):** built the student chapter's developer platform.
- **Focus for 2027:** OneBusAway / Open Transit Software Foundation, Kiwix / openZIM, and CNCF projects including Kmesh and ORAS.

## Exploring

New technology I'm learning right now: **[Blood](https://github.com/anomalyco/blood)**, a language published in December 2026, and **[Rust](https://github.com/rust-lang/rust)**. Both refuse to compile a bug I fixed in a Go library. [See what they say](https://playlikeboy.github.io/exploring).

Next on the list: [Sculta](https://github.com/wrong-nebula/sculta) (3D models), [Kiri](https://github.com/libracoder/kiri) (containers), [NoModem](https://github.com/jonathanmuller/NoModem) (4G without a modem), [llmfit](https://github.com/AlexsJones/llmfit) (local AI), [OpenAI Math](https://github.com/openai/math), [PhotoCraft](https://github.com/storytold/photocraft) (photo editing), [agent-browser](https://github.com/vercel-labs/agent-browser) and [LearnHarness](https://github.com/amosblomqvist/learnharness).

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

## Write to me

Open to software, full-stack, AI, forward-deployed and platform engineering internships and new-grad roles.

<p>
  <a href="https://playlikeboy.github.io">Portfolio</a> ·
  <a href="https://playlikeboy.github.io/resume.pdf">Résumé</a> ·
  <a href="https://www.linkedin.com/in/sh20raj/">LinkedIn</a> ·
  <a href="mailto:sh20raj@gmail.com">Email</a> ·
  <a href="https://gitlab.com/SH20RAJ">GitLab</a>
</p>

Support my open-source and indie work: <a href="https://razorpay.me/@iamsh">Razorpay</a> · <a href="https://paypal.me/sh20raj">PayPal</a>

<sub>Contribution counts based on GitHub search, 29 December 2026. Own and affiliated organisations excluded.</sub>
