# Catalog changelog

The catalog versions independently from the manager. Its canonical live copy
is `cto_legends/catalog.json` on the router repo main branch; users adopt it
with `cto-legends sync`. The `schema` field gates manager compatibility: a
manager refuses a catalog with a newer schema and asks for a manager update.

## 1.0.95 - 2026-12-26

- Update `legends-stable-audio-3` to 0.2.1 (`ec3dbc6acd34`, release-tgz bundle SHA-256 `074266d6bc25326f2db61786a87f86c18c3967792016477b191a40f77874f6c7`) with unified router skill pin and verified release checksums.

## 1.0.94 - 2026-12-26

- Update `legends-stripe` to 0.2.1 (`a9e91a8b60cf`, release-tgz bundle SHA-256 `77d28827d03b360ab604deb2d8eb7c4ae89314a2e63db0cb6ecab8cb34903492`) with unified router skill pin and verified release checksums.

## 1.0.93 - 2026-12-26

- Update `legends-a2ui` to 0.2.0 (`9655c1abf7dc`, release-tgz bundle SHA-256 `7952e868a63f44f202a37fe0bb419a20f49255b514d7ff1ee76569f9eb2b8854`) with unified router skill pin and verified release checksums.
- Update `legends-astro` to 0.4.2 (`7ac1afe37a1f`, release-tgz bundle SHA-256 `99db0f66ec7b5b950841d3fe0cbb9e156c133c86cdc9221a7f8f6acf9181112b`) with unified router skill pin and verified release checksums.
- Update `legends-buzz` to 0.3.0 (`d9b991f09c95`, release-tgz bundle SHA-256 `7015e1c8741747e3f0a6085052b71f2a104edfa0b5d185e829637c334986def1`) with unified router skill pin and verified release checksums.
- Update `legends-captions` to 0.2.1 (`94656da1fad7`, release-tgz bundle SHA-256 `9079160ab04d9c5c237d21167a998953f80e0f1f4f44e2efa7b8148aa906bff3`) with unified router skill pin and verified release checksums.
- Update `legends-dataforseo` to 0.2.1 (`7137603e6a60`, release-tgz bundle SHA-256 `37aeb9ff5fc56f7e3e5f2da9e370e03995f182fa9a8d02dee8d84b07f78ff2c5`) with unified router skill pin and verified release checksums.
- Update `legends-firecrawl` to 0.4.2 (`e70669b128c6`, release-tgz bundle SHA-256 `b97fbc0a6311ee0627eab3e1ae8b1512a81f22199230b458cd14d63e23dd8063`) with unified router skill pin and verified release checksums.
- Update `legends-geogrid` to 0.3.5 (`4842048f016b`, release-tgz bundle SHA-256 `c35936900f895e992baaa715483e94a26ffbc3d2b5ad7fa809f61acfa339c5a7`) with unified router skill pin and verified release checksums.
- Update `legends-github` to 0.3.1 (`f564825328d9`, release-tgz bundle SHA-256 `4c9933976afdd048424db3281ac3572b6bff2280301f059dccff730301ab3d82`) with unified router skill pin and verified release checksums.
- Update `legends-grant` to 0.4.1 (`d95e243cdddd`, release-tgz bundle SHA-256 `2ba5ecdd61dd152f4bca4d61252b417466ddb0fab7090bcf6af45f724efe04ac`) with unified router skill pin and verified release checksums.
- Update `legends-hyperyap` to 0.2.1 (`9d9826ba28b8`, guided codeload-zip SHA-256 `8252a4399594fa59877ed3b1e09e20848b918020da2011978c40d08099865d72`) with unified router skill pin and verified release checksums.
- Update `legends-obs` to 0.1.8 (`ddfcc473c051`, release-tgz bundle SHA-256 `6a59992b45841d4d3678b331a897b23d80c7028411a917a2d2ad565e32abb53b`) with unified router skill pin and verified release checksums.
- Update `legends-temporal` to 0.2.1 (`641fd3150876`, release-tgz bundle SHA-256 `028d9fed08a8088e10b0194d867593891172e2c4968b874062f24559fc8139d0`) with unified router skill pin and verified release checksums.
- Update `legends-youtube` to 0.3.1 (`6a6e971c19b5`, release-tgz bundle SHA-256 `136819d3c8bfbe8f2fea36c8dfb5220911da9669185a096d9c30c4c39f31157c`) with unified router skill pin and verified release checksums.

## 1.0.92 - 2026-12-09

- Update `legends-capcut` to 0.1.2 (`92c982ad3ae1`, release-tgz bundle SHA-256 `7570c9d6e479e8f4f6d37faf868749935839189bc0c0c0c9dfd0a90becd27d34`) with unified router skill pin and verified release checksums.
- Update `legends-seedance` to 0.1.1 (`7968d647f7f5`, release-tgz bundle SHA-256 `2e0ee0758bdec35cf35888ea64562249f7654d31fd10288b5797445b897c1c64`) with unified router skill pin and verified release checksums.

## 1.0.91 - 2026-12-09

- Update `legends-astro` to 0.4.1 (`255136e81270`, release-tgz bundle SHA-256 `841deffb423e60375ef057eac9f1eb29a634f5b7cad9f9429c976778fad8521a`): WordPress import data-loss fixes: WXR 1.1 drafts stay drafts, Plain-permalink sites no longer collapse onto `/` with deterministic route-collision resolution, Yoast / Rank Math / AIOSEO title templates expanded offline, HTML entities decoded in meta and titles, ISO `pubDate` kept by `ingest` and the editorial scaffold, no slash-only `_redirects` self-loops, and hardened slugs and IDs.

## 1.0.90 - 2026-12-09

- Update `legends-firecrawl` to 0.4.1 (`2e15d5e93b63`, release-tgz bundle SHA-256 `24ff7e166c95b9240b1b4e95de21ffbcc5a864afa051749af8c101233148dfcc`): `/v2/search` include/exclude domain, `tbs` recency, category and highlights filters (retired `github` category rewritten to `developer`), Ultra Search answer surcharges in the usage ledger, loopback-only `--local-engine` for Firecrawl Local that never forwards the cloud key, and the `firecrawl-mcp 3.43.0` tool snapshot.

## 1.0.89 - 2026-12-07

- Update `legends-geogrid` to 0.3.4 (`f0a90c0a661a`, release-tgz bundle SHA-256 `89550e66f4f91b08c46444886873b982661f879c4486dd79df5cc2aec0437e91`): Firecrawl `/v2/scrape` migration with dict guards and post-redirect URL validation ahead of the 2026-12-10 Firecrawl v1 sunset, antimeridian longitude wrapping across all five grid generators, `1..30` rank bounds, OWASP CSV formula neutralization, `allow_nan=False` and clean exit-2 CLI errors, dense 30-step vs sparse strategy report legends, launch film poster link, and `$8` Gambit starter pack copy.

## 1.0.88 - 2026-12-04

- Update `legends-ambient-intelligence` to 0.2.0 (`6dd040ddacdc`, release-tgz bundle SHA-256 `33717fcd363294de19e9cac2d66b3ee91ea2c8fe6d29a582698cb570b47a2235`) with unified router skill pin and verified release checksums.
- Update `legends-captions` to 0.2.0 (`e09ce4260833`, release-tgz bundle SHA-256 `4fa13535fce4c92057fb2f991d463f8d82b5ad607ef44a02150f264ca6dce780`) with unified router skill pin and verified release checksums.
- Update `legends-dataforseo` to 0.2.0 (`05ae07590b40`, release-tgz bundle SHA-256 `d6dd826ed2d9d702d06d6e6421443c2ae88f23d97371ae910fec34e11fe41dea`) with unified router skill pin and verified release checksums.
- Update `legends-github` to 0.3.0 (`aca46aaf2dad`, release-tgz bundle SHA-256 `0dc49b270c7960f92c70a67cb48243595d8f1961b474f96ffc4cfa84fbba2ab3`) with unified router skill pin and verified release checksums.
- Update `legends-hetzner` to 0.2.0 (`8f5f1b037680`, release-tgz bundle SHA-256 `620853bba6a840454e248b8038bb9cfa4adf7bdf1762de8e328546451c898ba1`) with unified router skill pin and verified release checksums.
- Update `legends-jev` to 0.3.0 (`5a0689a2fd05`, release-tgz bundle SHA-256 `6b3b8416a70585e4f41a1651559603b016d6e060efff5707e52bc91a87f6821c`) with unified router skill pin and verified release checksums.
- Update `legends-stable-audio-3` to 0.2.0 (`8a2141123620`, release-tgz bundle SHA-256 `5354eb4fc701ed17f48373c9d08ec6969dd333bc1f6716f031e5f0d4cfbb31ad`) with unified router skill pin and verified release checksums.

## 1.0.87 - 2026-12-02

- Update `legends-a2ui` to 0.1.1 (`ea29ab9fdfaf`, release-tgz bundle SHA-256 `52454d806f8e63dc31c2ac4403905730fc79080c8ee416c26736d798d98ef4e3`) with unified router skill pin and verified release checksums.
- Update `legends-ambient-intelligence` to 0.1.7 (`00f68951fefd`, release-tgz bundle SHA-256 `2a9375ccf8e201a78ef9bce98777af66c6a7e2057eb3dc5bebb69a66a42e1e08`) with unified router skill pin and verified release checksums.
- Update `legends-capcut` to 0.1.1 (`29c8a28b99a8`, release-tgz bundle SHA-256 `0a9b248aeb1211d9645f14172c11f91adfa3c440e999b9ce07f11e9ff5779b6a`) with unified router skill pin and verified release checksums.
- Update `legends-captions` to 0.1.7 (`a014aa459912`, release-tgz bundle SHA-256 `70bce6d6061844e9b0ac2fa9f9d8fb57584f216c1f79a34b907e66645f48a936`) with unified router skill pin and verified release checksums.
- Update `legends-cloudflare` to 0.1.6 (`55f314a436fb`, release-tgz bundle SHA-256 `fbc675bf1c3cc44399b83f913e9d9271733f83efe75415814445dc8fbb4c4cb3`) with unified router skill pin and verified release checksums.
- Update `legends-dataforseo` to 0.1.15 (`fc29923c2707`, release-tgz bundle SHA-256 `f715d1670e003bf0ca2dcbd90365ad854cec7efcb479a28af3b7796f463e7930`) with unified router skill pin and verified release checksums.
- Update `legends-empire` to 0.4.4 (`f7c0d762f90f`, release-tgz bundle SHA-256 `eff69daee0755376f4deaa13256322e8c1b07e708f8befe51468fa9e743caed3`) with unified router skill pin and verified release checksums.
- Update `legends-hetzner` to 0.1.8 (`a7f841ccd01b`, release-tgz bundle SHA-256 `a9d52867375a3b2654d5d05dccf9ac4c3764223ebce7245f1930973d38e11acf`) with unified router skill pin and verified release checksums.
- Update `legends-jev` to 0.2.7 (`6fcaa254db9a`, release-tgz bundle SHA-256 `e0aea39a0c6ea3f85a0828c8a684257364b61c3ba2ff242712a014bd41ca6427`) with unified router skill pin and verified release checksums.
- Update `legends-stable-audio-3` to 0.1.8 (`c13c18771c7b`, release-tgz bundle SHA-256 `8468c6554b81aaa56584bacbd145f6fb1eaaa14de22812c037addf20dd6ff520`) with unified router skill pin and verified release checksums.

## 1.0.86 - 2026-12-02

- Update `legends-buzz` to 0.2.0 (`5b04d21cae98`, release-tgz bundle SHA-256 `91a92cf190001046bcf1d2feec7e5e3732f0ec18a45df7492f3589b0c2196219`) with unified router skill pin and verified release checksums.
- Update `legends-coolify` to 0.3.0 (`8be59f42139c`, release-tgz bundle SHA-256 `b505f0baf492749436886a03e85e0176354285bc33832806e0cae16b94800bd3`) with unified router skill pin and verified release checksums.
- Update `legends-firecrawl` to 0.4.0 (`691b3b483a6c`, release-tgz bundle SHA-256 `6123d08239b07d52032d9a204c69a164620f093eacde057e0394bce004a9ba35`) with unified router skill pin and verified release checksums.
- Update `legends-grant` to 0.4.0 (`ede5d8ec0659`, release-tgz bundle SHA-256 `a4ec1954694b11a3561b92b1ca8b3c2584f41d923b80de05eab7ed2a09f70484`) with unified router skill pin and verified release checksums.
- Update `legends-hyperyap` to 0.2.0 (`94b20f65f355`, guided codeload-zip SHA-256 `9d0259702b6b02ecd5110042d436a49fc8665fec4ebab075463ee9e38954f31f`) with unified router skill pin and verified release checksums.
- Update `legends-stripe` to 0.2.0 (`cab80e61c117`, release-tgz bundle SHA-256 `8e9eac434d22840c070b5dc062d93a0da3893a3c0196c9845340f8a084521823`) with unified router skill pin and verified release checksums.
- Update `legends-temporal` to 0.2.0 (`7f04f3fb7974`, release-tgz bundle SHA-256 `1c2fe0666dbe43fddd1dc1fb2bcbc13a1ab50dd6f398c04eb02d5533602065d9`) with unified router skill pin and verified release checksums.
- Update `legends-youtube` to 0.3.0 (`86c824e83523`, release-tgz bundle SHA-256 `23cac76b183cea7422908b0375b6fe0f1936c9f324362ed5e24e759f490ded57`) with unified router skill pin and verified release checksums.

## 1.0.85 - 2026-11-29

- Update `legends-gohighlevel` to 0.4.0 (`c03af4c5aac6`, release-tgz bundle SHA-256 `76da2ed0ef6e4eb961d7c378f961f4e5c7eedb40b2fc21e5fb2e77a7806a7c0d`) with unified router skill pin and verified release checksums.

## 1.0.84 - 2026-11-28

- Update `legends-geogrid` to 0.3.3 (`888deef813c5`, release-tgz bundle SHA-256 `5a52895ad01e0afed20d701257fad453fca701f844ff17c585ad91d932b9e7e1`) with unified router skill pin and verified release checksums.
- Update `legends-gohighlevel` to 0.3.8 (`0bea059905f3`, release-tgz bundle SHA-256 `2bfc34f4c87b69d124d4150a7416af8bb6bf5a18c6f6d08922700101d8e80c70`) with unified router skill pin and verified release checksums.

## 1.0.83 - 2026-11-27

- Update `legends-geogrid` to 0.3.2 (`0c4dfc88dbf0`, release-tgz bundle SHA-256 `57ccd587c8e5e29b9f130035c3b4ad918f5e88d8c22810dbc642bda6451c18d3`) with static Companion basemap hotfix: real OpenFreeMap Dark street map from `file://` with zero keys and no server (bundled MapLibre classic Blob worker), no `tile.openstreetmap.org` requests from disk, OpenFreeMap Dark default over HTTP, visibility-aware map load deadlines, and hardened basemap switching; router `router_version` bumped to `0.2.26`.

## 1.0.82 - 2026-11-27

- Update `legends-geogrid` to 0.3.1 (`272b294c5a10`, release-tgz bundle SHA-256 `afa100c1bdc4676fef20a4893a5de993905134e7a6bbe934599a5d5b1ed7d6b5`) with cartographic hotfix: inward-only shapeburst engine with zero exterior bleed, 200 ms cubic-bezier hover with exact interpolated rank and Fortress Core dominance tooltips guarded by clip, land and study-circle boundaries, tau-coupled relief and focus drape, and all 7 showcase and Companion Studio screenshots refreshed from the v0.3.1 runtime.

## 1.0.81 - 2026-11-27

- Admit `legends-seedance` `0.1.0` (`3ec89d633da1`, release-tgz bundle SHA-256 `988370df0ed0fdf19f0f0087e26031521f5d90c34a8713591748420704edd244`) with unified router skill pin, offline ByteDance Seedance 2.0 and 2.5 readiness doctor, clip probe with model bounds and credit estimate, prompt linter and verb-first compiler, inpaint mask builder (box, ellipse, color and SAM 2.1 tracking), feathered ROI plate compositor, deterministic reference cards, and RIFE exact-frame finisher with WAV restore and QC sheet. Placed in the video production chapter after `legends-obs`; router `router_version` bumped to `0.2.24`.

## 1.0.80 - 2026-11-27

- Add top-level `router_version` (`0.2.23`) so `cto-legends check-updates` and `update --sync` detect router drift from the single CDN-cached catalog with zero GitHub REST API calls.
- Migrate all 22 managed modules (`legends-empire`, `legends-hetzner`, `legends-coolify`, `legends-cloudflare`, `legends-astro`, `legends-gohighlevel`, `legends-stripe`, `legends-dataforseo`, `legends-geogrid`, `legends-firecrawl`, `legends-grant`, `legends-youtube`, `legends-obs`, `legends-capcut`, `legends-captions`, `legends-stable-audio-3`, `legends-ambient-intelligence`, `legends-temporal`, `legends-jev`, `legends-buzz`, `legends-a2ui`, `legends-github`) to immutable GitHub Release Asset source bundles (`source="release-tgz"`, `<module>-<version>-bundle.tar.gz`) built deterministically from each module's pinned release tag commit and verified by SHA-256. `legends-hyperyap` remains `guided`.

## 1.0.79 - 2026-11-27

- Reorder all 23 catalog modules into the canonical business-owner storyline sequence (`legends-empire -> legends-hetzner -> legends-coolify -> legends-cloudflare -> legends-astro -> legends-gohighlevel -> legends-stripe -> legends-dataforseo -> legends-geogrid -> legends-firecrawl -> legends-grant -> legends-youtube -> legends-obs -> legends-capcut -> legends-captions -> legends-stable-audio-3 -> legends-hyperyap -> legends-ambient-intelligence -> legends-temporal -> legends-jev -> legends-buzz -> legends-a2ui -> legends-github`) as the single source of truth synchronized across the GitHub profile, `cto-legends.com`, the GitHub Star List, and telemetry trackers.

## 1.0.78 - 2026-11-26

- Admit `legends-capcut` `0.1.0` (`8c0f50e99bd1d8d88eeb8a8486b8d9daf6f413d1`, codeload-zip SHA-256 `f4192a751db7e2ec16313278c7da64f92e23d4f4e3acb5ffcbe281d06fd121f5`) with unified router skill pin, bidirectional CapCut Desktop draft compiler/reader, surgical single-scene patcher, six-frame storyboards, reveal-aware readability critic, beat sync, and matching CLI + stdio MCP server.

## 1.0.77 - 2026-11-26

- Update `legends-geogrid` to `0.3.0` (`115666bc3428ea5676365f2d17ba925b1e20aea7`, codeload-zip SHA-256 `943c6cb0259ba335dee6da2e06b6256aa63cf1f8745ac6cf31ee70481e0d1bc5`) with circular honeycomb cartography, 30-layer marching-squares topography and Winnability relief, coastline/river clipping, Local Leaders with search and map-to-rail auto-scroll, Campaigns planner, 3-pane storefront signage studio, Strategy Room, 7-stage deterministic planner, and South Philadelphia starter pack.

## 1.0.76 - 2026-11-26

- Admit `legends-a2ui` `0.1.0` (`e42eecf0d7f5`, codeload-zip SHA-256 `437d62dafd2012cea8f525c96f315ec282710246873d09ce7e05ac798d987004`) with unified router skill pin, offline A2UI v1.0 validation/normalization/projection/preview/scaffolding, and attachable Empire knowledge pack.

## 1.0.75 - 2026-11-25

- Update `legends-astro` to 0.4.0 (`89d6ab54ea37`, codeload-zip SHA-256 `b2915776ff370a105d37f0cd792209893ad8d112ee5106cb5102a5855a9f61be`) with unified router skill pin and verified release checksums.

## 1.0.74 - 2026-11-24

- Update `legends-astro` to 0.3.0 (`e4a2d414fcd8`, codeload-zip SHA-256 `52a1ca69ce47e7ab15556a4b577308a50f42053b9571aef0768d919e9e2f9092`) with unified router skill pin and verified release checksums.

## 1.0.73 - 2026-11-22

- Update `legends-hyperyap` to 0.1.7 (`26889fa11ea4`, codeload-zip SHA-256 `e19af573f3825d6154bc2aea8096f8fa9ddeb34c59c930342baa3c553e6a466c`) with unified router skill pin and verified release checksums.

## 1.0.72 - 2026-11-22

- Update `legends-ambient-intelligence` to 0.1.6 (`8281058c134d`, codeload-zip SHA-256 `aa7527563414f1f5bd2259318daf3ff19cc1200412109a2c27ba02fafde4c091`) with unified router skill pin and verified release checksums.
- Update `legends-astro` to 0.2.6 (`9fbdc40cf323`, codeload-zip SHA-256 `f5586a343e0cfd8c85f8dc9130cdc0459a2f24e28ce51019b1aa86db1a26a8fb`) with unified router skill pin and verified release checksums.
- Update `legends-buzz` to 0.1.3 (`0d2083101c3f`, codeload-zip SHA-256 `28a5cd44e5166fa17050f09311043a5c89d2b5390886ac355d8b40810319f3de`) with unified router skill pin and verified release checksums.
- Update `legends-captions` to 0.1.6 (`2d08345b61c1`, codeload-zip SHA-256 `7dc30df7c63df18b3bc77f7eda6a6c9d319306549b73a5ae1700274e99207204`) with unified router skill pin and verified release checksums.
- Update `legends-cloudflare` to 0.1.5 (`9884a00ce5d2`, codeload-zip SHA-256 `2ea46ed29f7e70c0d0218e010ffa319d9843ce0b46b9003fe56d6903a7bceb7c`) with unified router skill pin and verified release checksums.
- Update `legends-coolify` to 0.2.5 (`cc646c6de14d`, codeload-zip SHA-256 `fbb115d2a9283bbe723220aa83a98a8c55480afed1247b7b734d563e243d3ba9`) with unified router skill pin and verified release checksums.
- Update `legends-dataforseo` to 0.1.14 (`bffbd0e5e422`, codeload-zip SHA-256 `556ed4e411e9596eb24e22cd8e0bc53dd708ed4eca2236e625c1f4e324773e39`) with unified router skill pin and verified release checksums.
- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
- Update `legends-firecrawl` to 0.3.9 (`2631d6c6a60f`, codeload-zip SHA-256 `062ce6660e5edf1f4a8a8acfb5f17df0aaa2d628acdde74237728b09382b5a3c`) with unified router skill pin and verified release checksums.
- Update `legends-geogrid` to 0.2.11 (`d6f3bee10401`, codeload-zip SHA-256 `552a7a9526185090a779839d315dab9c85a1354db220e4a37c209dfe21c0e020`) with unified router skill pin and verified release checksums.
- Update `legends-github` to 0.2.6 (`d300e505e80a`, codeload-zip SHA-256 `649c01a11e6bdfc765bbf828b729f1320308991cb80eeb11bd5b969dc32883f6`) with unified router skill pin and verified release checksums.
- Update `legends-gohighlevel` to 0.3.7 (`2506933c2b85`, codeload-zip SHA-256 `fe355ee355d419f41c0ab99fc128401b7c82262cfcdeb6c254a42236c02949c9`) with unified router skill pin and verified release checksums.
- Update `legends-grant` to 0.3.5 (`8a5f4bd14433`, codeload-zip SHA-256 `b9ef5f778b9ec592914f83d100af01cf9504df9ab1016facd88ca7d1eb051e84`) with unified router skill pin and verified release checksums.
- Update `legends-hetzner` to 0.1.7 (`0cdcd3b24f40`, codeload-zip SHA-256 `4040985825b4fd465a63f45839820b73408b293565814935fae415e013c8f6d0`) with unified router skill pin and verified release checksums.
- Update `legends-hyperyap` to 0.1.6 (`ed80d0b38fa8`, codeload-zip SHA-256 `57e7a4c0f98b764439518ee9a4f82ad35ac1781f70236d375c0456b8f77bfbed`) with unified router skill pin and verified release checksums.
- Update `legends-jev` to 0.2.6 (`34a978fa169b`, codeload-zip SHA-256 `d307bc6990adf35808d8b3e42ac47612e42bbba01dcbb454b51cf80619ed7463`) with unified router skill pin and verified release checksums.
- Update `legends-obs` to 0.1.7 (`2b2f318309cd`, codeload-zip SHA-256 `5969bece999c72a46ded35673128485718be9a56ddee4fac5fdb268b8160388f`) with unified router skill pin and verified release checksums.
- Update `legends-stable-audio-3` to 0.1.7 (`31253e9c14b4`, codeload-zip SHA-256 `a533fe3d6c18da79d36cf80a88a7146811b335d0c52c1d6b5dd55929ab4fd87d`) with unified router skill pin and verified release checksums.
- Update `legends-stripe` to 0.1.5 (`133feb34ae9f`, codeload-zip SHA-256 `6c525da2d68e20c671ce2759feb94ca6d8ad35cb39b3d6659f0ba2f3c1713d7d`) with unified router skill pin and verified release checksums.
- Update `legends-temporal` to 0.1.2 (`a6fcc58f451c`, codeload-zip SHA-256 `ef74b0f483d78255c6ed087b2d474008d0a57e89f3b52a54354d6cf9f0ae0dfe`) with unified router skill pin and verified release checksums.
- Update `legends-youtube` to 0.2.1 (`cb7aa7a20491`, codeload-zip SHA-256 `47ca56bbc8995a888b5c7be375bdfe1494aa5f1de6bfba8dd49be1a5d33ca78b`) with unified router skill pin and verified release checksums.

## 1.0.71 - 2026-11-21

- Sync `legends-ambient-intelligence` (0.1.5) catalog pin to `fb0370a329ae` (SHA-256 `61befd7f314ffc427368b9ae78c96dd99ef4823e09498a66a5aa3a1bd50dfc88`) following Markdown Empire vault documentation updates.
- Sync `legends-astro` (0.2.5) catalog pin to `250c460f7056` (SHA-256 `f28e2a3e9fed61b9f893942216f4e0565c1a5cdc85061fe8140c7260f106d73e`) following Markdown Empire vault documentation updates.
- Sync `legends-buzz` (0.1.2) catalog pin to `9c60d399a2c4` (SHA-256 `6cecad5c0bd4d59e4f493b9b3ab24c55929043c775425a301fb7291f9dcd54a2`) following Markdown Empire vault documentation updates.
- Sync `legends-cloudflare` (0.1.4) catalog pin to `37d0eec1f7d9` (SHA-256 `844e1768ad7cff1b7e8b1745caf25f483d4911f416926a3c54b44077d14453f8`) following Markdown Empire vault documentation updates.
- Sync `legends-coolify` (0.2.4) catalog pin to `648e67bbd468` (SHA-256 `af0c00a1efeab500adfef3c591e070ed238cb19662988a2d883ed749e3aeb9d0`) following Markdown Empire vault documentation updates.
- Sync `legends-dataforseo` (0.1.13) catalog pin to `d589719dc1fd` (SHA-256 `dd0f09ba4882488277eef0edcd69c97d194eec265a9b70f55b093b3f8b684fc0`) following Markdown Empire vault documentation updates.
- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
- Sync `legends-firecrawl` (0.3.8) catalog pin to `aac28c88bd62` (SHA-256 `341a2d142969a87325f13d8128f330c9fae7ab1d2125180b8ffa6cde233c6165`) following Markdown Empire vault documentation updates.
- Sync `legends-geogrid` (0.2.10) catalog pin to `f377cac68f19` (SHA-256 `f3ec38f6069edbcc96e4f46610a47dec2cb6f806711c6c15c82f564560635681`) following Markdown Empire vault documentation updates.
- Sync `legends-gohighlevel` (0.3.6) catalog pin to `2a83d536420d` (SHA-256 `61e7a188bb8359d5a27d9ff3952ff2151d1ed2486146da05d5d87c39e7f8df06`) following Markdown Empire vault documentation updates.
- Sync `legends-grant` (0.3.4) catalog pin to `fbfe58b51eaf` (SHA-256 `6f36309bf0ea04d1f08daf16265e83e60aa6ce63cdabab0253eee7a24c2e898b`) following Markdown Empire vault documentation updates.
- Sync `legends-youtube` (0.2.0) catalog pin to `738d26972a8c` (SHA-256 `d4848d8c03a4da55670033aee5a08b74aa5beb7d71fcc32b301f4b41f885665a`) following Markdown Empire vault documentation updates.

## 1.0.70 - 2026-11-21

- Update `legends-temporal` to 0.1.1 (`70ca82677a84ed11c77dbfa1cc8b09d6d5d617f8`, SHA-256 `09d53488b3f18ea6eeb1b7f005ee71b8c525ed204aaddf4927ec1f0bbb1ba7d5`) adding first-class `cto-legends` ecosystem module scheduling (`--module <legends-module>`), `legends-temporal audit` (offline cron/timezone/secret/overlap scanner plus live task-queue poller cross-check and 3-way declarative inventory drift radar), `legends-temporal bootstrap local|compose|systemd` (SQLite-persisted local dev server launcher, hardened `127.0.0.1`/Tailscale Docker Compose stack generator, and `systemd` worker/backup units), 10 stdio MCP tools (`temporal_schedule_audit`, `temporal_bootstrap_plan`), and Note 07 in the attachable Empire knowledge pack (`07-why-not-cron-or-built-in-agent-schedulers.md`).

## 1.0.69 - 2026-11-21

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
- Update `legends-youtube` to 0.2.0 (`0bda1d306c525e49a8f499591f960348196f8431`, SHA-256 `c607c58cae8f716f1b4d7b3a5ae69ed78aec032f2372c7e2d9e4eff084629899`) unifying `legends-youtube` (YouTube Data API v3, Analytics API v2, 0-quota public readback and outlier radar, Perfect Video Score idea scoring, ETag-guarded lossless snippet merges, Studio chapter/quiz linters, and SHA-256 private-draft uploads) and `legends-yt-dlp` (preview-first `items.jsonl` probing, SHA-256 `yt-dlp.conf` anonymous option allowlist, `ffprobe` stream verification, and local GPU CrispASR Parakeet word ledgers and FFmpeg clip plans) into a single package, with `legends-yt-dlp` and `legends-yt-dlp-kit` retained as catalog aliases resolving to `legends-youtube`.

## 1.0.68 - 2026-11-21

- Update `legends-stable-audio-3` to 0.1.6 (`e883eb018f03ba95ee54c37b0feec743ebaeb9cb`, SHA-256 `2fd70cc930c7cfea4d751e8ebda86bb1b22f20938f24a45e4f191eb1d2c1cc48`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-ambient-intelligence` to 0.1.5 (`1d9f35dd932a1ecb75989e726733e28b5a48bab6`, SHA-256 `0ca78da60f8f37eee59beac4cf4cb2f7b1fdca8e941b21355efbbaf67060ac5f`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-hyperyap` to 0.1.5 (`7234028241fafcf7e6384c5d5f99a1612c5f1f71`, SHA-256 `ffacd917c98e3ec25e9baf9cc46ea39b9a363fdb73bb5b7d3f11de5eeee3bd51`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-buzz` to 0.1.2 (`ac5885667ecfe269480d2dd6afb1039839a1d66a`, SHA-256 `0246dc602f4e511ff97a1506af3b332e1dd205db91580cec68b33fdf090003f2`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.

## 1.0.67 - 2026-11-21

- Update `legends-youtube` to 0.1.1 (`5d18395ffcaadc5c5bc4250be1d3df6719940bb1`, SHA-256 `b284088ad5fb46d6aafe797e2278cc0d8b56fc4041aa6cc01c631ac3b6efceb2`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-yt-dlp` to 0.1.6 (`6ce8c11c96bd0bf8360b87c9d092ac01fe098d0d`, SHA-256 `45bf27125fff32d30d043675511be40dc39e113eabe4eeb6ca15d3f57a70001e`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-captions` to 0.1.5 (`e4932aedc2c208037c99217f70aae6870ad36aec`, SHA-256 `5f5716df870898337af840597a11e6c17684b4542c1c8a7dbbfba7c570e7bc52`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-obs` to 0.1.6 (`e94c7ec34817ae1f0d2b6beac63be3115691d415`, SHA-256 `9f5e225d1c7e4826e8385dc0909d7190b3be68d75bd2453f4c91d7170ff52572`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.

## 1.0.66 - 2026-11-21

- Update `legends-stripe` to 0.1.4 (`3688410e42ff6d7b3d4264f5201869ffc20f1d70`, SHA-256 `3717091f3c8329d4d5eb1c05931bcf715ba073ca19723fe104a150d8b34f63f7`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-gohighlevel` to 0.3.6 (`b9048a3d5364309c7e9a461c78625f669b71f38d`, SHA-256 `1db348bf902d8308e84a50fb60721320bb078b6a690f2177ca937fd7bb3fbfbc`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-grant` to 0.3.4 (`3ce4ec0d5409ee5c8185e7a2ee69598ba5888baf`, SHA-256 `6100e32aa38ee672462f09607a17b07c7daad8c01d380d2bba8f21b7b406f9c4`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-jev` to 0.2.5 (`05d37ab0b63fd1a76a64d99badeddc63226858fc`, SHA-256 `c9d0eb338a58ddfd24e364c80c256ee332559dc9398146dbd176e3e817663126`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.

## 1.0.65 - 2026-11-21

- Update `legends-hetzner` to 0.1.6 (`9e5eb43c7748c9c1a65a674f5b51f2c9db77b010`, SHA-256 `50d87ff3e9cfec3e1436e0e8ee06c92143fea99fe11a3ad9d838fb82045efaeb`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-coolify` to 0.2.4 (`f79d1de452a4021ea240328ce7e947eef7cf28d0`, SHA-256 `afecbc7c1716fb7977b88f20a6f272a75c65d2fc8c7bf69200f098eb860dbe61`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-cloudflare` to 0.1.4 (`54bb35869f588429e90f8616c2bf2d67aee7a7a9`, SHA-256 `a93be08fe9be6fbd1eb1c584768c022b0ac45e877f9e42835756585a88c838b2`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.
- Update `legends-astro` to 0.2.5 (`f5a79528834db5a7c5b44998bd161ece8c64da9b`, SHA-256 `7f70f557b6dd4a93564a0539d86731074ac530be7ad360e210e7a1508f4bf2d5`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` setup and CLI reference drawers.

## 1.0.64 - 2026-11-21

- Update `legends-github` to 0.2.5 (`16affcb9104d1ad3d13496f1f5f417ce5565f16a`, SHA-256 `11a868fb7354de31b85d10d6ea2c870e470109b1d546e89df8f0cfdaf779e9fc`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), expanded evergreen documentation for the 13 repository workflows, four-state clean-tree external evidence audits, DataForSEO `0.1.13` 20-topic commercial intent synthesis, non-destructive README preservation mode, and 1280x640 Open Graph GraphQL pixel-parity verification.

## 1.0.63 - 2026-11-21

- Update `legends-firecrawl` to 0.3.8 (`b2ad712d934e2f8bc83877d3c450a2b4e536244d`, SHA-256 `4f803f667a24cd7c570ceb0842effef281d6a20b27b975a652741535a3eaae95`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), expanded documentation for the 15-route Firecrawl v2 CLI (`lfc`) and 114-provider Alexandria catalog (`lax`), fail-closed SERP handoff (`lfc scrape-serp --resolve-goto`), and collapsible `cto-legends` setup and evidence reference drawers.

## 1.0.62 - 2026-11-21

- Update `legends-dataforseo` to 0.1.13 (`8c1b7fd7637e834e70bea71c57b6d4581cbc1816`, SHA-256 `f0dea3a6dfb54d4b3d4bb9d7b810339811a8c88bfbc66c5556bbd7351f21ef3f`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), the 40-keyword Decoy SERP defense benchmark documentation, and collapsible `cto-legends` setup and CLI/Python reference drawers.

## 1.0.61 - 2026-11-21

- Update `legends-geogrid` to 0.2.10 (`42ab7bdc936506ae5837802d35e695e061e8237c`, SHA-256 `77ed8b6cc8d3ec8e9243014b55438d2fe49fd3b736bd526477ff52cdec8b71be`) shipping the `r1` outlined Legends Font SVG design card suite (`assets/cards/r1/*.svg`), evergreen README documentation, and collapsible `cto-legends` agent setup and CLI reference drawers.

## 1.0.60 - 2026-11-21

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.

## 1.0.59 - 2026-11-21

- Update `legends-dataforseo` to 0.1.12 (`869896216ae2c1a283f40671b0cc21dbdea0ef92`, SHA-256 `9ba476b9a9552d20d6c4c66a88830cb38d8bb8080053b9b17e9aec9a8ae7cc55`) adding fail-closed decoy SERP defense (`resolve_poisoned_results: true`, `serp_integrity.verified` stamping, `suspect_decoy` detector, `UnverifiedSerpError`), Google 5x search-operator billing preflight guard, depth-aware `resolve_goto_urls` and closed `WEBSITE_NAME_PLATFORMS` allowlist, certifi-backed `docs` discovery, and expansion from 30 to 53 DataForSEO v3 routes.
- Update `legends-firecrawl` to 0.3.7 (`47f00a0afab538a2d039c0a8db7ea9ea8a6b12d8`, SHA-256 `e215a4c9c788329a6f8209215db12c4c0c7d419aba0f32f42b599423f26c6758`) adding 15-route Firecrawl v2 / `firecrawl-cli@1.23.3` catalog coverage (`developer`, `research`, `parse`, `agent`, `interact`, `monitor`, `search-feedback`), allowlisted `website_name` SERP target resolution (`require_candidate=True`), and fail-closed `lfc scrape-serp` requiring `legends-dataforseo >= 0.1.12` `serp_integrity.verified: true`.
- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
- Update `legends-geogrid` to 0.2.9 (`e47028aca64a01846cf0fd5bf9bae9a5dcf70eb6`, SHA-256 `a89f7b8fb2c3a4ddb839a1c737c6f2a3fafaba557dee5f73754abc9d54e17666`) adding the embeddable `geogrid-viewer/v1` report viewer with full per-point Location and Competitors rankings.

## 1.0.58 - 2026-11-15

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.

## 1.0.57 - 2026-11-11

- Update `legends-stripe` to 0.1.3 (`380937681d9e7a67ffbc8ee585cb5fa3aa04a7a2`, SHA-256 `727f195c976a3e5dcec0b203cff484de4b69193a61198eb84e252cde71ed4cc5`) adding orphan-free B2B Hosted Invoicing (`send_invoice`) and overdue receivables aging radar.
- Update `legends-dataforseo` to 0.1.11 (`434bd0f62d141d226226407a86e258a6ee4ba2df`, SHA-256 `a08a2baa7f043f0cec079a64ae3fefdc44ecf0f27274b51b788dab03395df57c`) adding POSIX ancestor-chain path hardening and release gate parity.
- Update `legends-geogrid` to 0.2.7 (`2732e0a6bf1f66f9030732ffbeab4d4ee0ebd0ce`, SHA-256 `efa0f2edb5dc4e94775ea4d6c9a3e0977ea45688a699db13be1acc1215847998`) adding web-parity 21-page Letter PDF and HTML strategy reports, 4-Lens Companion Intelligence, and updated `legends-dataforseo` `0.1.11` dependency floor.

## 1.0.56 - 2026-11-11

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
- Update `legends-geogrid` and `legends-github` dependency floor on `legends-dataforseo` from `0.1.8` to `0.1.10` to match the pinned catalog version.
- Update `legends-stable-audio-3` `discovery.instructions` from `["README.md", "docs/first-run.md"]` to `["README.md", "docs/AGENT-RECIPE.md"]` for uniform agent recipe discovery across all 21 ecosystem modules.

## 1.0.55 - 2026-11-11

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.

## 1.0.54 - 2026-11-10

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.

## 1.0.53 - 2026-11-07

- Update `legends-dataforseo` to 0.1.9 (`d15e151520ea23d5fe6cc127133053d147d181ea`, SHA-256 `d6340dd8c7161614d4ce20e1924d069cb630002d8734ebc7834cbad40bf577b7`) adding automatic Google `/goto` organic SERP redirect unmasking via `breadcrumb` and `website_name`, `serp_integrity` SearchGuard degradation diagnostics and coordinate retry fallback, first-class DataForSEO Labs helpers (`competitors`, `ranked-keywords`, `relevant-pages`), and Windows UTF-8 console stream protection.
- Update `legends-firecrawl` to 0.3.5 (`d2762260ab9819eea201492603d2599bd4bfe222`, SHA-256 `fd23ca7ed6dede1c7cdc82626b6eb97b2bfb23c60b133ca63c1b9dea718370aa`) adding `lfc resolve` (`FirecrawlClient.resolve_url`) to resolve truncated SERP breadcrumbs or path hints into full inner URLs via `/v2/map` and `/v2/search` with optional `--scrape`, plus opaque Google redirect wrapper validation (`google.com/goto`, `google.com/url`) in `validate_public_url()`.

## 1.0.52 - 2026-11-06

- Update `legends-gohighlevel` to 0.3.4 (`d6cbe391148e782cbe147cad5027d36f36c605ee`, SHA-256 `8463135cb832ebbca2bd1f06f56e60c0ca543db8e426c39acd4ea0af6ef067c8`) adding Snapshots V2 batch cloning, headless Private Integration Token minting, workflow step X-ray, and atomic rebranding.

## 1.0.51 - 2026-11-05

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.

## 1.0.50 - 2026-11-05

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.

## 1.0.49 - 2026-11-04

- Update `legends-astro` to 0.2.2 (`89cb9e0f25cadbfff44c8c0b20ef14717112ae7f`) adding explicit agent guardrails in `AGENTS.md`, `docs/AGENT-RECIPE.md`, `wiki/inspect-setup.md`, and `knowledge/astro/pack.json` forbidding detached background `astro dev` / `astro preview` daemons and `--open` browser launches during automated agent runs.
- Align archive SHA-256 digests in `cto_legends/catalog.json` with canonical GitHub `codeload` commit archives across all updated 2026-11-04 module releases.

## 1.0.48 - 2026-11-04

- Update `legends-dataforseo` to 0.1.7 (`40ee24d22095942bfbb018031f722dc15f27a119`) aligning `business()` in `src/legends_dataforseo/client.py` and `docs/API.md` so callers can pass either `keyword` or `target` along with optional `location_code`, `location_name`, `location_coordinate`, and `tag`.

## 1.0.47 - 2026-11-04

- Update `legends-grant` to 0.3.1 (`661614e692c958ec8aa7673b71bc36809fa94f1a`) replacing inline `python -c` and hidden-window / `stderr=DEVNULL` subprocess flags in `grant_engine/documents.py` PDF extraction with `python -m grant_engine.documents` and `stderr=PIPE`.

## 1.0.46 - 2026-11-04

- Update `legends-captions` to 0.1.2 (`d5a703d36d57fa6df2b6edb1c8fa180a27436e9d`) adding the native `legends-captions render-ass` CLI subcommand in `src/legends_captions/cli.py`, removing `scripts/run-tests.ps1`, and standardizing operator and agent guides on direct cross-platform Python CLI invocations.

## 1.0.45 - 2026-11-04

- Update `legends-github` to 0.2.2 (`fd2365bdb24005394935b92fde0f68044d05b0ea`) aligning `<GITHUB_HOME>` runner paths in `docs/GITHUB-RECIPE.md` and `github/references/portable-workflows.md` to `<GITHUB_HOME>/github/scripts/run_headless.py`, adding compatibility wrappers at `scripts/run_headless.py` and `scripts/render_banner.py`, and updating `legends-dataforseo` dependency metadata to `0.1.7`.

## 1.0.44 - 2026-11-04

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.

## 1.0.43 - 2026-11-04

- Update `legends-firecrawl` to 0.3.3 (`35c6963457005100f788522ecf46099facb32e0f`) adding Python `[project.scripts]` entrypoints (`lfc`, `lax`, `legends-firecrawl`), native `lfc alexandria` routing in `python/legends_firecrawl/cli.py`, direct Python invocation in `bin/lfc.cmd` without PowerShell execution-policy override flags, Python `getpass` in `bin/setup-auth.ps1` without `SecureStringToBSTR`, and removal of third-party `%APPDATA%\firecrawl-cli\credentials.json` reading in `alexandria-src/router.js`.

## 1.0.42 - 2026-11-04

- Update `legends-hyperyap` to 0.1.2 (`df48cb7fdef5d58eed5b9f771aee521069552e0c`) removing AutoHotkey (`presets/scripts/hyperyap-hotkeys.ahk`, `presets/scripts/clipboard-image-paste.ps1`, and `ahk-v2.exe` installer logic), replacing hidden PowerShell clipboard fallback calls in `hotkeys/src/main.rs` with native Win32 `CF_DIB` retry loops, and setting `"persist_history": false` in `presets/settings.json`.

## 1.0.41 - 2026-11-04

- Update `legends-obs` to 0.1.3 (`c08de7dfe50a8234b8fca6cedb6e6e2f2fd960be`) tracking prebuilt `dist/` artifacts in the repository, removing the `corepack pnpm dev` fallback in `bin/doctor.ps1`, removing PowerShell execution-policy override flags from `runPowerShellJson()`, and gating Win32 key-state mouse-button polling in `legends_cursor_filter.lua`.

## 1.0.40 - 2026-11-04

- Update `legends-yt-dlp` to 0.1.3 (`9ec53586ebfaf26911b2e7e0b22f5969de264f46`) adding `yt-dlp>=2026.10.01` as a standard package dependency, preferring the active Python environment / PATH `yt-dlp` executable in `find_ytdlp()`, enforcing fail-closed SHA-256 verification in `install_ytdlp()`, and replacing PowerShell execution-policy override wrappers across onboarding prompts and operator documentation with `legends-yt-dlp`.

## 1.0.39 - 2026-11-04

- Update `legends-ambient-intelligence` to 0.1.2 (`785b7551a4d601b2121edeb64aaef3f94f3715f8`) replacing Windows PowerShell and WMI `Win32_Volume` subprocess calls with direct Win32 `kernel32` APIs (`GetLogicalDrives`, `GetVolumeInformationW`, and `DeviceIoControl`) via `ctypes`.

## 1.0.38 - 2026-11-04

- Update `legends-jev` to 0.2.2 (`a49f4fea54fca0ba18150f21aa385a4a03e68bdc`) with native `Pillow` image normalization, removal of the Windows PowerShell `System.Drawing` subprocess fallback, and direct `credential_present` reporting in `doctor` and `readiness`.

## 1.0.37 - 2026-11-04

- Update `legends-gohighlevel` to 0.3.1 (`9ca21f178288b62787ae078efac2438e1749f216`) removing local desktop browser storage directory scraping and adding explicit Endpoint Security (EDR) agent guardrails against reading local browser profile folders.

## 1.0.36 - 2026-11-04

- Update `legends-geogrid` to 0.2.4 (`4f7c418b65cecc072d8c7ef1b176b40b075cd33d`) with multi-schema zero-daemon static Companion support (`geogrid-companion/v1`, `geogrid-battlefield/v1`, and `parsed-grid.json`), `file://` basemap selector guardrails, and zero-daemon documentation alignment across all agent handoff guides.

## 1.0.35 - 2026-11-03

- Update `legends-geogrid` 0.2.3 archive SHA-256 digest in `cto_legends/catalog.json` to match the canonical GitHub `codeload` zip archive.

## 1.0.34 - 2026-11-03

- Update `legends-geogrid` to 0.2.3 with a zero-daemon static Companion launcher (`python tools/study.py --open` / `python tools/study.py open`), explicit Endpoint Security (EDR) agent guardrails against hidden PowerShell background server wrappers, multi-resolution lattice partitioning (`partitionUniformLattices`) and extended distance rings, and `vite` 8.3.5 security hardening.

## 1.0.33 - 2026-10-31

- Add `legends-gohighlevel` 0.3.0 for GoHighLevel API v2 and Workflows v3
  sub-account inspection, preview-first CRM mutations with API readback,
  Voice/Conversation AI and Custom Objects inspection, live internal backend
  5-layer agency governance (`location-unnerf`, `user-unnerf`,
  `unlock-dashboards`, `smtp-unlock`, `rebilling-sync`), and an optional
- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
- Add `legends-gohighlevel-kit` as a catalog and CLI compatibility alias.

## 1.0.32 - 2026-10-31

- Update `legends-hetzner` to 0.1.3 with live Cost-Optimized CX/CAX stock
  radar (`fsn1`, `nbg1`, `hel1`), Fractional CTO sizing priority (`CX43` ->
  `CX33` -> `CX23` -> `CX53` -> `CAX31` -> `CAX21` -> `CAX11` -> `CAX41`),
  direct API placement verification (`--allow-unavailable`), rate-limit-safe
  guarded server sniping (`server snipe`), and REST `server_types` enrichment
  for `hcloud` 1.61.0+.

## 1.0.31 - 2026-10-29

- Standardize all 15 Python catalog modules on **Python 3.11+**
  (`requires_python: [3, 11]`).
- Update 13 Python catalog modules with `+0.0.1` Python 3.11+ and CI
  supply-chain hardening releases: `legends-dataforseo` 0.1.6,
  `legends-hetzner` 0.1.2, `legends-coolify` 0.2.1,
  `legends-cloudflare` 0.1.1, `legends-astro` 0.2.1,
  `legends-geogrid` 0.2.2, `legends-firecrawl` 0.3.2,
  `legends-github` 0.2.1, `legends-jev` 0.2.1,
  `legends-captions` 0.1.1, `legends-yt-dlp` 0.1.2,
  `legends-stable-audio-3` 0.1.3, and
  `legends-ambient-intelligence` 0.1.1.

## 1.0.30 - 2026-10-24

- Add `legends-astro` 0.2.0 for Astro v7 site migrations, HTML/WordPress/Firecrawl
  source contract extraction, Content Layer scaffolding, post-build `dist/`
  parity verification, pinned `withastro/docs` lookup, and an optional
- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
- Add `legends-astro-kit` as a catalog and CLI compatibility alias.
- Pin `legends-github` 0.2.0 and unify the 17-module catalog sequence across
- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
  search/research/decision stack, and media/voice/studio production stack).

## 1.0.26 - 2026-10-22

- Update `legends-jev` to 0.2.0 with general-purpose optical recognition (`ocr`),
  storefront signage and logo verification (`signage`), multimodal `decide`,
  automatic `280..1568` px image normalization, `0..1000` + `pixel_box`
  bounding coordinates across `1..6` images, and pure-Python Windows DPAPI
  credential resolution.
- Update `legends-dataforseo` to 0.1.5 with the `business()` helper,
  `legends-dataforseo business` CLI subcommand, and `business-task-post` /
  `business-task-get` Google Business Profile queue routes.
- Update `legends-geogrid` to 0.2.1 with the full-bleed competitive map
  companion, bundled 10-mile Austin starter study (`1,249` origins x `4`
  queries), multi-vantage Street View Search Quest (`v0`, `v1`, `v2`),
  `business_name_review.py photos --jev` optical signage verification, in-app
  photo Lightbox modal, and `legends-dataforseo` 0.1.5 dependency pin.
- No manager engine or registered router-skill change.

## 1.0.25 - 2026-10-19

- Rename `legends-obs-kit` to `legends-obs` and update to 0.1.2 with OBS Studio
  32.1+ profile inspection (`Streaming` `RecEncoder` fallback and
  `HybridMP4`), expanded NVENC/QSV/AMF/Apple VT AV1/HEVC/H.264 encoder tables,
  and DataForSEO-backed repository packaging.
- Preserve `legends-obs-kit` as a catalog and CLI compatibility alias so
  existing installations and commands resolve without interruption.
- No manager engine or registered router-skill change.

## 1.0.24 - 2026-10-16

- Add `legends-cloudflare` 0.1.0 for Cloudflare zone and DNS record
  inventory, assigned nameserver inspection, preview-first single-record
  changes, exact-ID deletion, and API readback.
- Include a source-cited operations vault (`wiki/`) and an optional
  versioned Empire knowledge pack (`knowledge/cloudflare/pack.json`).
  Installation makes no provider or vault changes.
- Add `legends-cloudflare-kit` as a command alias.
- No manager engine or registered router-skill change.

## 1.0.23 - 2026-10-10

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
  transaction history from another OS permits unrelated new native writes.
  History and backups remain unchanged; incomplete foreign recovery and
  same-operation retries still require the original backend.
- This supports knowledge attachment in existing cross-platform vaults,
  including the `legends-coolify` 0.2.0 library introduced in catalog 1.0.22.
- No manager engine, registered router-skill or other module change.

## 1.0.22 - 2026-10-10

- Update `legends-coolify` to 0.2.0 with read-only deployment history,
  stricter collection checks, portable packaged resources and generic setup.
- Discover its source-cited operations library and optional versioned Empire
  shelf. Installation does not write to a vault; attachment uses the reviewed
- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
- Add the historical `legends-coolify-kit` name as an alias. Extend readiness
  probes to verify the installed recipe and knowledge pack.
- Expand the shared module release contract and receipt template to require
  platform, artifact, live behavior, knowledge, GitHub presentation, social
  preview, router upgrade and profile-directory evidence.
- No manager engine or registered router-skill change.

## 1.0.21 - 2026-10-10

- Update `legends-github` to 0.1.2 with portable social-preview preparation
  and served-image verification, including exact repository and image receipts.
- Route GitHub social-preview goals to the upload procedure and document
  recovery from visible-label mismatches using supported file-input controls.
- Upload uses the agent host's browser capabilities; legends-chrome-kit and
  legends-shell-kit are not required dependencies. The Python helper prepares
  and verifies the operation but does not upload itself.
- No manager engine, registered router-skill or other module change.

## 1.0.20 - 2026-10-09

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
  transactions and knowledge attachment on local fixed NTFS. Unsupported
  reparse paths, network shares, non-NTFS volumes and security conditions
  fail closed. macOS/Linux/POSIX support remains; Bash utilities stay POSIX-only.
- Windows process-crash recovery is supported without claiming POSIX
  directory-fsync or equivalent power-loss durability.
- Update `legends-hetzner` to 0.1.1 with bounded live-canary evidence:
  Windows-client creation/readback, SSH, cloud-init and cleanup of an
  Ubuntu 24.04 server. This does not establish every client/image/location
  combination, application health or restore readiness.
- Connect the optional Hetzner knowledge pack to Empire 0.3.1+ on native
  Windows with Python 3.11+, alongside macOS and Linux.
- No manager engine, registered router-skill or global dependency change.

## 1.0.19 - 2026-10-09

- Add `legends-hetzner` 0.1.0 for portable Hetzner Cloud inspection,
  reviewed server plans and read-only preflight through the official CLI.
- Include a source-cited operations library and optional versioned Empire
  knowledge attachment. Installation makes no cloud or vault changes.
- Keep `legends-hetzner-kit` as a command alias. Private local guides and
  predecessor installations are not moved or replaced.
- Live creation remains experimental without a paid disposable-server
  canary. Native Windows knowledge preview is supported; attachment apply
  uses the existing Empire POSIX transaction engine.
- No manager or registered router-skill change.

## 1.0.18 - 2026-10-04

- Pin `legends-stable-audio-3` 0.1.2. Hosted full songs default to 380 seconds,
  with full-length calibration and approximate set durations.
- Add production planning and per-transition arrangement rendering that
  preserves complete songs, records trim reasons and retains overlap headroom.
- No manager or registered router-skill change.

## 1.0.17 - 2026-10-04

- Pin `legends-stable-audio-3` 0.1.1. Hosted Large result downloads use the
  service-required `Accept: audio/*` header instead of format-specific values
  that returned HTTP 400 after a successful generation.
- Existing pending jobs can be recovered without another paid submission.
  The release also refreshes the urllib3 development lock after dependency
  audit findings. No manager, router skill, or recipe changes.

## 1.0.16 - 2026-10-03

- Rename the DataForSEO module and repository to `legends-dataforseo` and pin
  release 0.1.4, including the renamed Python distribution.
- Keep `legends-dataforseo-kit` as a command alias. Manager 0.2.2 also recognizes
  existing installations under that name without moving their environments.
- Older managers can install the canonical name after sync; upgrade the manager
  for automatic recognition of retained installs during update and rollback.

## 1.0.15 - 2026-10-03

- Pin `legends-grant` 0.3.0 with proposal scaffolding, mechanical checks,
  private draft rendering and an evidence-linked writing/review workflow.
- Add proposal-writing discovery signals and the writing recipe to handoff.
- Narrative and factual support remain agent or human work; mechanical
  success does not establish submission readiness. No manager code changes.

## 1.0.14 - 2026-10-02

- Pin `legends-grant` 0.2.1 with prominent upstream credits in the README and
  package metadata, plus repository, documentation, issues and release links.
- Documentation and packaging patch; no runtime, recipe or manager changes.

## 1.0.13 - 2026-10-02

- Pin `legends-grant` 0.2.0 as an isolated Python runtime with offline doctor,
  nationwide source planning, bounded federal and state-feed retrieval, local
  search, evidence changes, document collection and integrity verification.
- Discover US funding research across businesses, nonprofits, tribes,
  governments, researchers and individuals. Source directories remain research
  routes; they do not imply completed searches or exhaustive grant coverage.
- Qualification requires manually reviewed evidence and rules plus separate
  private facts. No automatic eligibility extraction, submissions or paid calls.
- Core dependencies remain empty; PDF extraction is an optional extra. No
  manager engine or canonical skill change.

## 1.0.12 - 2026-10-01

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
  original standalone records and independently authorized Home capability layers.
- Expose reviewed prepare/install/compose/bind readiness and native validation
  through the existing router; Home is never a global Empire dependency.
- Public distribution contains no private Home pack or user records. The optional
  headless integration does not install desktop plugins or migrate old records.
- No manager engine or canonical skill change.

## 1.0.11 - 2026-10-01

- Pin `legends-dataforseo-kit` 0.1.3, `legends-firecrawl` 0.3.1 and
- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
- Expose offline inventory, integrity verification, selected/full inspection and
  explicit reuse checks in discovery. Add Empire's evidence verification and
  intake-planning recipe to the installed handoff.
- Document shared client-workspace ownership and tested source-to-knowledge
  boundaries. No provider bypass, savings percentage or automatic conclusions.
- No manager engine or canonical skill change.

## 1.0.10 - 2026-10-01

- Pin `legends-firecrawl` 0.2.1 with corrected single-argument Alexandria
  forwarding, compact catalog output and JSON capture listings.
- Preserve official-only execution and confirmation semantics; include core
  response archives with provenance and opt-out controls.
- No manager engine or canonical skill change.

## 1.0.9 - 2026-10-01

- Pin `legends-firecrawl` 0.2.0 to its released immutable source archive.
- Describe official Firecrawl-only execution, offline catalog browsing and
  response provenance. Retire native bypass and credit-efficiency positioning.
- Name the Node.js Alexandria launcher and explicit paid-query confirmation.
- No manager engine or canonical skill change.

## 1.0.8 - 2026-09-30

- Add `legends-jev` 0.1.0 with verified public source pins and the existing
  isolated Python install/probe/run contract.
- Discover typed decision advice for computer use, application control and
  browser action selection from supplied text evidence and candidates.
- Operators validate suggestions; existing shell/browser tools retain actuation.
  No native vision, desktop control or universal speedup is claimed.
- No manager engine or canonical skill change.

## 1.0.7 - 2026-09-29

- Scope Empire readiness to the selected workflow. Local vault inspection uses
  the installed stewardship doctor; it does not require the DataForSEO research
  exporter. Remove the module-wide research-evidence gate and name the local
  check in setup guidance. Source pins and module versions are unchanged.

## 1.0.6 - 2026-09-29

- Expose vault stewardship by name in Empire's startup discovery and ordinary
  cleanup examples. `legends-vault-stewardship` is an invocation alias for the
  same Empire installation, not an additional module or skill.
- Pin Empire 0.2.3 with the installed Markdown invocation recipe. Agents name
  the selected workflow, check readiness and distinguish selection from results.
- No manager engine or canonical skill change is needed.

## 1.0.5 - 2026-09-29

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
  transaction notes or journals are written. Clarify the WSL DrvFS metadata
  requirement in capability discovery and setup.
- No manager or router skill change. Stewardship knowledge pack remains 0.2.0.

## 1.0.4 - 2026-09-29

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
  so existing vaults can attach the stewardship knowledge shelf.
- Knowledge pack content remains 0.2.0. No manager or router skill change.

## 1.0.3 - 2026-09-29

- Update `legends-empire` to 0.4.3 (`9cede43a1155`, codeload-zip SHA-256 `620ad46d8f8a9dad0d8f369f85d0913073647c7673d7319a5b8cbc622ef636d3`) with unified router skill pin and verified release checksums.
  Markdown knowledge pack. No additional module or registered skill.
- Discover vault cleanup, neglected-project review and session continuity from
  ordinary outcome phrases. Handoff loads stewardship and attachment recipes.
- Correct the Empire guide path and verify its stewardship doctor at install.
- Manager 0.2.1 refreshes existing startup indexes during sync and reports stale
  installations truthfully. Earlier managers can adopt this catalog, but their
  startup registrations need explicit refresh or direct capability queries.

## 1.0.2 - 2026-09-28

- Pin legends-yt-dlp 0.1.1: ordinary doctor, preflight, and downloads no longer require Mullvad or its account file.
- Conversational intent drives the workflow. Agents handle flags and may offer optional VPN assistance for large batches; VPN remains optional at every batch size.
- No manager engine or router skill change.

## 1.0.1 - 2026-09-26

- Admit legends-coolify 0.1.0: a source-cited Coolify vault and portable read-only CLI.
- Pin its released commit and source archive checksum. Installation verifies the offline CLI and knowledge entrypoints.
- Discovery and installation use existing Python recipe primitives. No manager release or router skill change.
- Thirteen public modules: twelve managed CLIs and one native setup guide.

## 1.0.0 - 2026-09-25

- Catalog decouples from the manager (previously version-locked to it).
- Every module gains a closed-vocabulary install/probe/run recipe;
  compatibility aliases move into `aliases`; the retired
  `legends-obsidian` key moves into `retired`.
- Readiness hints: Geogrid names `report-readiness`; DataForSEO Kit, GitHub,
  and Empire name their `task-readiness` task.
- Pins carried over unchanged: dataforseo-kit 0.1.2, geogrid 0.1.0,
  github 0.1.1, stable-audio-3 0.1.0, obs-kit 0.1.1, hyperyap 0.1.1,
  empire 0.1.1, grant 0.1.0, firecrawl 0.1.0, yt-dlp 0.1.0,
  ambient-intelligence 0.1.0, captions 0.1.0.
