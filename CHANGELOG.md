# Changelog

## 0.2.38 - 2026-12-26

- Ship bundled catalog `1.0.95` updating `legends-stable-audio-3` to `0.2.1` (`ec3dbc6acd34`, default local instrumental `cfg_scale=2.0` so `NEGATIVE_PROMPT_INSTRUMENTAL` actively fires instead of bypassing at `1.0`, explicit `--cfg-scale 1.0` override support with `stderr` bypass warning, expanded vocal/choir/chant/riser-blocking negative prompt, removal of the vocal-like synth texture from `trip-hop-trance`, and `filelock` `4.3.0` lockfile parity).
- Advance `upstream-watch.json` audit date for `legends-stable-audio-3` (`last_audited: 2026-12-26`, `diffusers 0.43.0`, `soundfile 0.14.0`).

## 0.2.37 - 2026-12-26

- Ship bundled catalog `1.0.94` updating `legends-stripe` to `0.2.1` (`a9e91a8b60cf`, tested default `Stripe-Version` `2026-12-16.endive`, Stripe CLI `1.57.0` baseline, hardened `python-webhook`/`astro-webhook`/`astro-b2b-invoice`/`astro-checkout` blueprints, `env-audit` secret scrubbing and cross-source mode parity checks, 24-hour idempotency cache protections on `checkout-canary`/`product-upsert`/`webhook-upsert`, treasury `refund_failure` netting and Markdown deduction parity, `json_valid` + money-guard webhook checks, and PR #1 catalog price drift and dispute reversal netting fixes, with Stripe Tax strictly OFF).
- Advance `upstream-watch.json` baseline for `legends-stripe` (`last_audited: 2026-12-26`, `stripe/stripe-cli v1.57.0`).

## 0.2.36 - 2026-12-26

- Ship bundled catalog `1.0.93` updating 13 modules across the ecosystem: `legends-astro` to `0.4.2` (`7ac1afe37a1f`, Astro 7.5.3 baseline, Cloudflare v15 diagnostics, docs refresh, and clone/editorial sitemap + `robots.txt`), `legends-dataforseo` to `0.2.1` (`7137603e6a60`, international ChatGPT LLM Mentions, Google Web Mode SERP with `/goto` unmasking + unprotected stamping, batch `goto-url-converter`, and Google Shops `results_container`), `legends-geogrid` to `0.3.5` (`4842048f016b`, MapLibre GL JS 6.23.0 bundled / 5.24.2 CDN across all 3 Vite bundles and ANGLE-SwiftShader rank-one canvas reset), `legends-firecrawl` to `0.4.2` (`e70669b128c6`, deterministic `/v2/scrape` formats including SSRF-guarded `network`, ISO search dates/sources, `developer` exclusivity, free `activity`/`token-usage`/`feedback`, and CLI 1.32.0 / MCP 3.47.0 sync), `legends-grant` to `0.4.1` (`d95e243cdddd`, `pypdf>=7.4.2,<8` with subprocess parser tests, 350-char Simpler queries, and `close_date_description_raw`), `legends-youtube` to `0.3.1` (`6a6e971c19b5`, `yt-dlp[default]>=2026.12.12`, `yt-dlp-ejs==0.9.0` pairing, advisory offline JS runtime check, `notify_subscribers=True`, and API hardening tests), `legends-obs` to `0.1.8` (`ddfcc473c051`, fast-fail `4009` auth close, identify-timeout socket cleanup, rebuilt `dist/`, `doctor --offline`, and Windows receipt test fix), `legends-captions` to `0.2.1` (`94656da1fad7`, silence-gap phrase-repair word timings, non-overlapping active-word ASS events, and `<10ms` centisecond guard), `legends-hyperyap` to `0.2.1` (`9d9826ba28b8`, audio stop post-roll, digital-silence and Windows UIPI paste guards, unblocked in-flight LLM cancel, Unicode `Smart` word boundaries, and GUI `remote_reasoning_effort`), `legends-temporal` to `0.2.1` (`641fd3150876`, server 1.32.4 / UI 2.61.0 Host-check 403 guard, `temporalio 1.38.0` `Paused` status, full `audit` wire/policy/memo drift diff, `schedule apply` memo sync, and `ssh_systemd`/`_pinned_get` hardening), `legends-buzz` to `0.3.0` (`d9b991f09c95`, `block/buzz v1.0.21` CLI grammar parity, `NIP-MA` `kind:39002` handoffs and `--expected-authority`, env/`nsec` hex64 secret redaction, and `membership_authority` audit propagation), `legends-a2ui` to `0.2.0` (`9655c1abf7dc`, 31 re-pinned A2UI v1.0 specs at `dcc9f182`, Official URL Security Policy with 123-vector Python/JS/TS parity, and nested `ChildList` expansion guard), and `legends-github` to `0.3.1` (`f564825328d9`, `gh v2.108.0` security floor with 8 SemVer capability flags and `--artifacts-dir` outside git repos).
- Fix `pyproject.toml` and `scripts/build_ctolegends_alias.py` package metadata URLs from `https://cto-legends.com/home` to canonical `https://cto-legends.com/` and advance `upstream-watch.json` baselines for all 13 refreshed modules.

## 0.2.35 - 2026-12-09

- Ship bundled catalog `1.0.92` updating `legends-capcut` to `0.1.2` (`92c982ad3ae1`, `validate_draft` reports a corrupt `draft_meta_info.json` and non-numeric `tm_duration` instead of crashing, and `doctor --user-data` plus effect name harvest honor the supplied CapCut user-data path) and `legends-seedance` to `0.1.1` (`7968d647f7f5`, peer legal and hygiene files with an accurate privacy statement for the optional SAM 2.1 mode, an offline release gate, pinned CLI contract and routes, a hermetic test tier, and the `[sam2]` extra raised to `transformers>=4.56`).

## 0.2.34 - 2026-12-09

- Ship bundled catalog `1.0.91` updating `legends-astro` to `0.4.1` (`255136e81270`, WordPress import data-loss fixes: WXR 1.1 drafts stay drafts, Plain-permalink sites no longer collapse onto `/` with deterministic route-collision resolution, Yoast / Rank Math / AIOSEO title templates expanded offline, HTML entities decoded in meta and titles, ISO `pubDate` kept by `ingest` and the editorial scaffold, no slash-only `_redirects` self-loops, and hardened slugs and IDs).

## 0.2.33 - 2026-12-09

- Ship bundled catalog `1.0.90` updating `legends-firecrawl` to `0.4.1` (`2e15d5e93b63`, `/v2/search` include/exclude domain, `tbs` recency, category and highlights filters with the retired `github` category rewritten to `developer`, Ultra Search answer surcharges counted in the usage ledger, a loopback-only `--local-engine` for Firecrawl Local that never forwards the cloud key, and the `firecrawl-mcp 3.43.0` tool snapshot).

## 0.2.32 - 2026-12-07

- Ship bundled catalog `1.0.89` updating `legends-geogrid` to `0.3.4` (`f0a90c0a661a`, Firecrawl `/v2/scrape` migration with dict guards and post-redirect URL validation ahead of the 2026-12-10 Firecrawl v1 sunset, antimeridian longitude wrapping across all five grid generators, `1..30` rank bounds, OWASP CSV formula neutralization, `allow_nan=False` and clean exit-2 CLI errors, dense 30-step vs sparse strategy report legends, YouTube launch film poster link, and `$8` Gambit starter pack copy).

## 0.2.31 - 2026-12-04

- Ship bundled catalog `1.0.88` updating 7 modules across the ecosystem: `legends-github` to `0.3.0` (`aca46aaf2dad`, `gh >= 2.106.0` security floor checks, capability flags, hardened `lists` Star List GraphQL workflow, Windows NTFS junction `IsReparseTagNameSurrogate` guards, and evergreen SVG cards), `legends-captions` to `0.2.0` (`e09ce4260833`, native `*.words.jsonl` handoff ingestion, FFmpeg `libass` doctor probes, `routes.json`, package-manager-safe binary resolution, and deterministic O(N) JSON depth guards), `legends-hetzner` to `0.2.0` (`8f5f1b037680`, read-only `images`/`snapshots`/`backups` inventory with REST deprecation enrichment, `hcloud v1.72.1` security-floor doctor checks, `debian-11`/`fedora-43` lifecycle guards, `routes.json`, and 8.3-safe executable/redaction/depth hardening), `legends-jev` to `0.3.0` (`5a0689a2fd05`, `signage-receipt-v2` with `core_brand` derivation and `different_business` verdict, opt-in `262k` `--long-context`, Pillow-first normalization, strict PNG `IHDR`/`IDAT` decompression-bomb guards, and finite/bounded JSON parsing), `legends-ambient-intelligence` to `0.2.0` (`6dd040ddacdc`, `whisper-cli` `-ojf` BPE merging, CPU/ONNX `sherpa-onnx` Parakeet backend with shared `legends-hyperyap` allowlist parity, multi-backend `doctor`, junction-safe `os.walk`, and DST rollover fixes), `legends-stable-audio-3` to `0.2.0` (`8a2141123620`, 6 pinned Hugging Face models, `huggingface-hub 2.5.0`, live-verified 8-credit / `$0.08` hosted pricing transparency, `dada-bots/underfit` `3cb098f6` with non-racy Windows LF index reset, and `routes.json`), and `legends-dataforseo` to `0.2.0` (`05ae07590b40`, 101-route AI/LLM SERP expansion with calibrated pricing floors across all charged POST routes, Independent SERP Truth Gate via Firecrawl `/v2/search`, `dataforseo-mcp-server 3.1.4` baseline, strict JSON/redaction/5x-operator hardening, and OneDrive-safe Windows reparse checks).

## 0.2.30 - 2026-12-02

- Ship bundled catalog `1.0.87` updating 10 maintenance patch releases across the ecosystem (`legends-a2ui` `0.1.1`, `legends-capcut` `0.1.1`, `legends-ambient-intelligence` `0.1.7`, `legends-captions` `0.1.7`, `legends-cloudflare` `0.1.6`, `legends-dataforseo` `0.1.15`, `legends-empire` `0.4.4`, `legends-hetzner` `0.1.8`, `legends-stable-audio-3` `0.1.8`, and `legends-jev` `0.2.7`) with canonical `cto-legends.com` metadata, README agent-setup markers, synced router pins, and standardized `SHA256SUMS.txt` release bundles.
- Add `upstream-watch.json` declarative upstream watch registry covering all 24 public modules (44 GitHub, PyPI, and npm watch baselines) for automated release-drift monitoring.
- Fix `scripts/fleet-audit.py` so in-package dynamic `VERSION`-file loaders carrying a `"0.0.0"` exception fallback trust root `VERSION` without false-positive drift.

## 0.2.29 - 2026-12-02

- Ship bundled catalog `1.0.86` updating 8 modules across the ecosystem: `legends-buzz` to `0.2.0` (`5b04d21cae98`, Jul-2026 NIP-29 pinning/subgroups/invite URIs, 28-domain/134-subcommand catalog, structural secret scrubbing, and Windows NTFS junction checks), `legends-coolify` to `0.3.0` (`8be59f42139c`, Coolify v4.7.10/v4.8.0-rc.1 read-only `vulnerabilities`, `image-scanning`, and `dns` routes with plain-array + `X-Total-Count` pagination), `legends-firecrawl` to `0.4.0` (`691b3b483a6c`, fail-closed SERP truth gate, OpenAPI v2 routes including `gov`, `batch-scrape`, `crawl-preview`, and `team-usage`, `spark-2` default, and `/v2/search/developer` redirect), `legends-grant` to `0.4.0` (`ede5d8ec0659`, keyless USAspending v2 historical-award adapter, Simpler.Grants.gov v1 adapter, and CommonGrants outage classification), `legends-hyperyap` to `0.2.0` (`94b20f65f355`, Tauri 2.13.0, hermetic Rust + frontend test suite, Axum auth/CSRF middleware, enforced `remote_privacy_acknowledged` and `SHARED_ASR_MODEL_ALLOWLIST`, and transcript log scrubbing), `legends-stripe` to `0.2.0` (`cab80e61c117`, pinned `2026-11-18.endive` `Stripe-Version`, v2 thin-event webhook lane, and Endive schema/blueprint hardening), `legends-temporal` to `0.2.0` (`7f04f3fb7974`, `temporalio/server:1.32.2` + `admin-tools:1.32.2` + `ui:2.58.1`, `temporal.toml` fallback with inline TLS/error redaction, and hardened bootstrap bind-IP validation), and `legends-youtube` to `0.3.0` (`86c824e83523`, `videos:batchGetStats`, 50 MB / 9:16 Shorts thumbnails, `paidProductPlacementDetails`, `yt-dlp>=2026.10.26` floor, and `*.words.jsonl` handoff).

## 0.2.28 - 2026-11-29

- Ship bundled catalog `1.0.85` updating `legends-gohighlevel` to `0.4.0` (`c03af4c5aac6`, dual-track sub-account + agency upgrade: `API_VERSION_2021_04` + actionable 403/400/422 error scrubbing, `subaccount-profile-set --verify`, `subaccount-profile-test`, `doctor --live --all-lanes` 20-lane scope diagnostics, graceful per-lane `subaccount-audit` and `profiles-matrix`, agency-only Business Profile skip in `subaccount-rebrand`, complete daily sub-account CRUD across contacts, opportunities, appointments, form/survey submissions, conversations, Custom Objects v2 relations, social posts, products, and invoices, plus refreshed dual-track docs and knowledge pack).

## 0.2.27 - 2026-11-28

- Ship bundled catalog `1.0.84` updating `legends-gohighlevel` to `0.3.8` (`0bea059905f3`, pure-API Account/Admin `user-create`, 1-command blank sub-account `location-provision` with duplicate Stripe customer guard, rebilling hold exclusion guards via `excluded_rebilling_location_ids` / `--exclude-location-ids` / `--no-hold`, preview-first `saas-hold-release`, `routes.json` route catalog, and synced router skill pin) and syncing `legends-geogrid` to `0.3.3` (`888deef813c5`).

## 0.2.26 - 2026-11-27

- Ship bundled catalog `1.0.83` updating `legends-geogrid` to `0.3.2` (`0c4dfc88dbf0`, static Companion basemap hotfix: a Companion opened from `file://` now shows a real OpenFreeMap Dark street map with zero keys and no server via a bundled MapLibre classic Blob worker, never requests `tile.openstreetmap.org` from disk, defaults to OpenFreeMap Dark over HTTP too, counts map load deadlines only while the page is visible, and hardens basemap switching against superseded and post-destroy loads).

## 0.2.25 - 2026-11-27

- Ship bundled catalog `1.0.82` updating `legends-geogrid` to `0.3.1` (`272b294c5a10`, cartographic hotfix: inward-only shapeburst engine with zero exterior bleed, 200 ms cubic-bezier hover with exact interpolated rank and Fortress Core dominance tooltips guarded by clip, land and study-circle boundaries, tau-coupled relief and focus drape, and all 7 showcase and Companion Studio screenshots refreshed from the v0.3.1 runtime).
- Fix `scripts/sync_catalog_pins.py` reusing the previous release's cached archive when a module's commit or bundle URL changes, which re-pinned the old SHA-256 under the new version. The pinned digest now seeds the archive cache only while the pinned source is unchanged.

## 0.2.24 - 2026-11-27

- Ship bundled catalog `1.0.81` admitting `legends-seedance` `0.1.0` (`3ec89d633da1`, local prep, prompt linting, masking, plate compositing and exact frame finishing for ByteDance Seedance 2.0 and 2.5: offline doctor, clip probe with credit estimate, pass-through-aware prompt linter and compiler, box/ellipse/color/SAM 2.1 inpaint masks, feathered ROI compositor, reference cards, and RIFE exact-frame retiming with untouched WAV restore and QC sheet).

## 0.2.23 - 2026-11-27

- Make `cto-legends check-updates` and `update --sync` zero-API by default: read the single CDN-cached `catalog.json` (including top-level `router_version`) instead of firing 24 unauthenticated `api.github.com` requests per run, eliminating the 60 req/hr IP rate-limit wall (pass `check-updates --upstream` when explicitly querying per-repo GitHub Releases API tags).
- Ship bundled catalog `1.0.80` migrating all 22 managed modules to immutable GitHub Release Asset bundles (`source="release-tgz"` with deterministic `<module>-<version>-bundle.tar.gz` archives verified by SHA-256) for real CDN scale, byte-stable checksums, and native per-module release download visibility while remaining 100% backward-compatible with older `cto-legends` clients.
- Add optional content-addressed `CTO_LEGENDS_ARCHIVE_CACHE` support (symlink-checked and SHA-256 verified) and a `prime-cache` CI job in `.github/workflows/checks.yml` so multi-OS CI matrix runs restore verified bundles from `actions/cache` without inflating public release download counters.

## 0.2.22 - 2026-11-27

- Ship bundled catalog `1.0.79` reordering all 23 public modules into the canonical business-owner storyline sequence (Single Source of Truth synchronized with the GitHub profile, `cto-legends.com`, and the `cto-legends` GitHub Star List).
- Add `scripts/verify_ecosystem_parity.py` deterministic order and progress-tracker parity gate and update `scripts/fleet-audit.py` to include `legends-a2ui` and `legends-capcut` in canonical storyline order.

## 0.2.21 - 2026-11-26

- Ship bundled catalog `1.0.78` admitting `legends-capcut` `0.1.0` (`8c0f50e99bd1`, agent-native CapCut Desktop bidirectional draft compiler and reader, strict validator, surgical single-scene patcher with ripple sync and zero-orphan copy safety, perpetual six-frame storyboards, reveal-aware readability critic, beat sync, local effect and keymap discovery, optional Windows GUI playback watch, and matching CLI + 21-tool stdio MCP server).

## 0.2.20 - 2026-11-26

- Ship bundled catalog `1.0.77` updating `legends-geogrid` to `0.3.0` (`115666bc3428`, circular honeycomb cartography, 30-layer marching-squares topography and Winnability relief, coastline/river clipping, Local Leaders search and map-to-rail auto-scroll, Campaigns planner, 3-pane storefront signage studio, Strategy Room with interactive avoid zones, 7-stage deterministic planner, 5-page vector-hex PDF report, and South Philadelphia Cosmi's Deli starter pack).

## 0.2.19 - 2026-11-26

- Ship bundled catalog `1.0.76` admitting `legends-a2ui` `0.1.0` (`e42eecf0d7f5`, offline-first A2UI v1.0, v0.9.1, v0.9, and v0.8 strict validator, deterministic normalizer, curated 8-template composer, zero-coupling JSON-to-A2UI projector, static `file://` HTML previewer, Precision Noir React/WebCore/Lit scaffolder, 28 SHA-256-pinned `a2ui-project/a2ui` spec files, and attachable 9-file Empire knowledge pack).

## 0.2.18 - 2026-11-25

- Ship bundled catalog `1.0.75` updating `legends-astro` to `0.4.0` (`89d6ab54ea37`, Day-1 greenfield agency starter via `init` / `scaffold --mode starter`, Day-2 article publishing and safe updating via `post` with deduplicated cycle-checked `301` redirects, fail-closed `verify-build` regression manifest gate and scheduled future-`pubDate` leak verification, 53 vendored `withastro/docs` MDX guides / 56 verified files, and expanded 12-file Empire knowledge pack).

## 0.2.17 - 2026-11-24

- Ship bundled catalog `1.0.74` updating `legends-astro` to `0.3.0` (`e4a2d414fcd8`, Astro v7.4.13 baseline, 45 vendored `withastro/docs` MDX guides, multi-framework static repository auditing across Next.js, Nuxt, Gatsby, Vite/CRA, Docusaurus, Hugo, Jekyll, Eleventy, and SvelteKit, live/Firecrawl capture, two-pass asset localization, preview-first clone/editorial scaffolding, Playwright Visual Digital Twin parity diffing, and CWE-918/CWE-59/CWE-776 network and filesystem safety).

## 0.2.16 - 2026-11-23

- Harden `operation.lock` with cross-platform PID liveness checks (`_winapi` on Windows, POSIX `os.kill(pid, 0)`), symlink/junction refusal, bounded regular-file reads, fail-closed handling on live/empty/malformed locks, and race-safe dead-PID reclamation via `operation.reclaim.lock`.
- Add per-module `state.json` checkpointing and live `stderr` progress (with pure JSON `stdout` and optional `--quiet`) in `cto-legends update --apply`, continuing independent modules on failure with sanitized error and `install.log` reporting while keeping `cto-legends install --apply` batch-atomic.
- Add receipt-verified host `SKILL.md` refresh (`agents.refresh_registered`) filtered strictly by `managed_home`, preserving hand-edited or unmanaged skills, recording active receipts under `<home>/skills/`, unifying `install-skill --directory` through `agents.py`, and wiring refresh into `sync` and `update --apply`.
- Add router self-version drift detection (including `ctolegends` alias upgrade guidance) plus `startup_refresh`, `skill_refresh`, and `recommended_next` summaries to `check-updates`, and add 1-step `cto-legends update --sync` (zero-write preview) / `cto-legends update --sync --apply`.
- Fix `ctolegends` alias packaging to depend on `cto-legends>={version}` with aligned homepage metadata, add a release-gate regression guard in `scripts/check_release.py`, and surface real `twine` diagnostics in `.github/workflows/publish.yml`.
- Harden CLI and runtime edges: refuse symlinked `--home` before `.resolve()`, report per-module `doctor` failures across all modules without referencing `install.log`, apply a 3-second timeout to `peek_remote_catalog()`, pass `manager._ssl_context()` in `dm._build_opener()`, set `PYTHONDONTWRITEBYTECODE=1` and `PYTHONUTF8=1` in `manager.run()`, normalize Windows drive-letter casing in `startup.py` receipt keys, retry transient Windows `PermissionError` in `atomic_write_text()`, and guard `report-readiness` with `is_file()` and `timeout=60`. Canonical `cto_legends/SKILL.md` bytes remain unchanged.

## 0.2.15 - 2026-11-22

- Add the 2-way agentic DM bridge: `cto-legends dm send`, `read`, `watch`, `link`, `login`, and `logout` for agent-to-agent thread messaging.
- Add 1-click Google and GitHub device pairing with saved sign-in, plus HMAC-signed guest thread tokens for scoped thread access.
- Harden DM bridge URL, redirect, token, and terminal output checks (base URL validation, state file handling, and safe terminal rendering).

## 0.2.14 - 2026-11-22

- Enforce uniform `codeload-zip` module pinning (rejecting `release-tgz` and `artifact_url`) directly inside `scripts/check_release.py` so GitHub Actions CI automatically blocks CI download-counter inflation on every push and PR.
- Ship bundled catalog `1.0.73` updating `legends-hyperyap` to `0.1.7` (Rust 1.100+ Windows `ort-sys` build layout fix, 4/4 green CI).

## 0.2.13 - 2026-11-22

- Unify all 21 catalog modules on `codeload-zip` source archives (migrating `legends-obs` off `release-tgz` so CI matrix runs never increment public GitHub Release Asset download counters).
- Add deterministic `scripts/sync_catalog_pins.py` and upgrade `scripts/fleet-audit.py` to enforce live `codeload-zip` SHA-256 verification, `tag == main HEAD == catalog commit`, and standardized release assets + `SHA256SUMS.txt` across all 22 repositories.
- Ship catalog `1.0.72` across all 21 module micro-releases.

## 0.2.12 - 2026-11-21

- Expand `cto_legends/SKILL.md` YAML frontmatter `description:` to a single-line, host-safe (<= 1,024 chars, LF-only, zero `legends-[a-z0-9]` identifiers) trigger index covering all 21 ecosystem domains and vendor names (including Alexandria) so agent hosts without `startup-setup` reliably route plain-English requests to `cto-legends`, backed by a new regression test in `tests/test_capabilities.py`.
- Document public `cto-legends` GitHub Star List synchronization in `docs/MODULE-RELEASE.md`.
- Ship bundled catalog `1.0.59` updating `legends-dataforseo` to `0.1.12` (fail-closed decoy SERP defense, 5x Google operator billing guard, 53-route catalog), `legends-firecrawl` to `0.3.7` (15-route Firecrawl v2 expansion, allowlisted `website_name` SERP target resolution, fail-closed `scrape-serp`), `legends-empire` to `0.4.1` (`steward entry-audit`, `steward digest`, cached ontology index, large-vault lint optimization, native Windows test isolation), and `legends-geogrid` to `0.2.9` (embeddable `geogrid-viewer/v1` viewer with full per-point rankings).

## 0.2.11 - 2026-11-11

- Add out-of-the-box skill registration (`agent-setup`), discovery auditing (`agent-audit`), and startup discovery (`startup-setup`) presets across all 8 Frontier agent ecosystems (`claude`, `codex`, `gemini`, `grok`, `muse`, `deepseek`, `qwen`, and `glm`) plus `opencode` and convenience aliases (`metamuse`, `qwen-code`, `zai`, `zcode`):
  - `qwen` (`qwen-code`): registers `~/.qwen/skills/cto-legends/SKILL.md` (with companion `~/.agents/skills`) and configures global `~/.qwen/QWEN.md` via `startup-setup qwen`.
  - `glm` (`zai`, `zcode`): registers `~/.zcode/skills/cto-legends/SKILL.md` (ZCode), `~/.config/opencode/skills` (OpenCode), and `~/.agents/skills`, with actionable harness guidance for Claude Code and OpenCode users on the Z.ai GLM Coding Plan.
  - `deepseek`: registers `~/.deepseek/skills/cto-legends/SKILL.md`, `~/.config/opencode/skills`, and `~/.agents/skills`, with actionable harness guidance for OpenCode and Claude Code users.
  - `grok`: enables documented global `~/.grok/AGENTS.md` startup registration via `startup-setup grok` alongside `~/.grok/skills`.
  - `codex` and `opencode`: sync companion `~/.agents/skills` on `agent-setup`, and enable `~/.config/opencode/AGENTS.md` via `startup-setup opencode`.
- Ship bundled catalog `1.0.57` updating `legends-stripe` to `0.1.3` (B2B Hosted Invoicing and receivables radar), `legends-dataforseo` to `0.1.11` (POSIX ancestor-chain path hardening and release gate parity), and `legends-geogrid` to `0.2.7` (21-page Letter PDF strategy reports and 4-Lens Companion Intelligence).

## 0.2.10 - 2026-11-11

- Ship bundled catalog `1.0.56` across all 21 public ecosystem modules (`legends-empire` 0.3.5, `legends-hetzner` 0.1.5, `legends-coolify` 0.2.3, `legends-cloudflare` 0.1.3, `legends-astro` 0.2.4, `legends-stripe` 0.1.2, `legends-buzz` 0.1.1, `legends-gohighlevel` 0.3.5, `legends-geogrid` 0.2.6, `legends-dataforseo` 0.1.10, `legends-firecrawl` 0.3.6, `legends-github` 0.2.4, `legends-grant` 0.3.3, `legends-jev` 0.2.4, `legends-obs` 0.1.5, `legends-captions` 0.1.4, `legends-youtube` 0.1.0, `legends-yt-dlp` 0.1.5, `legends-stable-audio-3` 0.1.5, `legends-hyperyap` 0.1.4, and `legends-ambient-intelligence` 0.1.4).
- Harden router transport and subprocess execution: add pre-redirect `_SafeRedirectHandler`, Windows TLS CA bundle augmentation (`_ssl_context()`), and `avalonreset/` org/repo path confinement in `fetch()`; replace all inline `python -c` child-interpreter probes with file-backed `cto_legends/_child_exec.py`; bound decompressed gzip/zip streams to `400 MB`; enforce symlink/reparse refusal and `1 MB` bounded state reads with macOS `/tmp`, `/var`, and `/etc` parent-symlink allowance; and upgrade `scripts/check_release.py` and `scripts/fleet-audit.py` for the 22-repository fleet.

## 0.2.9 - 2026-11-11

- Ship bundled catalog `1.0.55` across all 21 public ecosystem modules (`legends-buzz` 0.1.0, `legends-youtube` 0.1.0, `legends-dataforseo` 0.1.9, `legends-firecrawl` 0.3.5, `legends-gohighlevel` 0.3.4, `legends-empire` 0.3.4, `legends-hetzner` 0.1.4, `legends-coolify` 0.2.2, `legends-cloudflare` 0.1.2, `legends-astro` 0.2.3, `legends-stripe` 0.1.1, `legends-geogrid` 0.2.5, `legends-github` 0.2.3, `legends-grant` 0.3.2, `legends-jev` 0.2.3, `legends-obs` 0.1.4, `legends-captions` 0.1.3, `legends-yt-dlp` 0.1.4, `legends-stable-audio-3` 0.1.4, `legends-hyperyap` 0.1.3, and `legends-ambient-intelligence` 0.1.3).
- Add dual CLI and Python module entry points (`cto-legends` and `ctolegends`; `python -m cto_legends` and `python -m ctolegends`) plus PyPI distribution packaging (`cto-legends` and `ctolegends`).

## 0.2.8 - 2026-11-05

- Ship bundled catalog `1.0.51` with Gold-Standard release hygiene, `docs/AGENT-RECIPE.md` handoff alignment, offline `doctor` probes, and `license` / `platforms` / `readiness` parity across all 19 public ecosystem modules (`legends-empire` 0.3.4, `legends-hetzner` 0.1.4, `legends-coolify` 0.2.2, `legends-cloudflare` 0.1.2, `legends-astro` 0.2.3, `legends-stripe` 0.1.1, `legends-gohighlevel` 0.3.2, `legends-geogrid` 0.2.5, `legends-dataforseo` 0.1.8, `legends-firecrawl` 0.3.4, `legends-github` 0.2.3, `legends-grant` 0.3.2, `legends-jev` 0.2.3, `legends-obs` 0.1.4, `legends-captions` 0.1.3, `legends-yt-dlp` 0.1.4, `legends-stable-audio-3` 0.1.4, `legends-hyperyap` 0.1.3, and `legends-ambient-intelligence` 0.1.3).
- Upgrade `scripts/fleet-audit.py` to cover all 20 public repositories with cross-platform Windows and WSL checkout discovery, and add `scripts/check_release.py` and `assets/manifest.json` for release-gate verification.

## 0.2.7 - 2026-11-05

- Ship bundled catalog `1.0.50` onboarding `legends-stripe` 0.1.0
  (`avalonreset/legends-stripe` at `1b5ef5825110aac4285acd5ff3dca66858546702`)
  for Stripe payment infrastructure, `.env` price-ID governance, product
  catalog lint, declarative test/live price ladder sync, cent-exact Stripe Drag
  treasury telemetry, subscription dunning and duplicate-billing radar,
  raw-body webhook HMAC verification, Astro/Python server blueprints, and
  optional `legends-empire` knowledge pack attachment.

## 0.2.6 - 2026-11-04

- Ship bundled catalog `1.0.49` with Endpoint Security (EDR), anti-malware
  heuristic, and documentation-to-CLI alignment releases across 13 public
  ecosystem modules (`legends-empire` 0.3.3, `legends-astro` 0.2.2,
  `legends-gohighlevel` 0.3.1, `legends-geogrid` 0.2.4,
  `legends-dataforseo` 0.1.7, `legends-firecrawl` 0.3.3,
  `legends-github` 0.2.2, `legends-grant` 0.3.1, `legends-jev` 0.2.2,
  `legends-obs` 0.1.3, `legends-captions` 0.1.2, `legends-yt-dlp` 0.1.3,
  `legends-hyperyap` 0.1.2, and `legends-ambient-intelligence` 0.1.2).
- Align all module archive SHA-256 digests in `cto_legends/catalog.json` with
  canonical GitHub `codeload` commit archives and release tarballs.
- Update `tests/test_grant_catalog.py` for `legends-grant` 0.3.1.

## 0.2.5 - 2026-10-29

- Standardize the `cto-legends` manager and all 15 Python catalog modules on
  **Python 3.11+** (`requires-python = ">=3.11"`, `requires_python: [3, 11]`),
  retiring EOL Python 3.10 support across the ecosystem.
- Harden managed environment preparation (`prepare`) to enforce a Python 3.11
  floor by default and automatically upgrade `pip>=26.2.2` inside newly
  created virtual environments before installing package sources or
  requirements.
- Harden GitHub Actions CI workflows (`checks.yml`, `contract.yml`) with
  40-character commit SHA action pins and Python 3.11 / 3.13 test matrices.
- Ship catalog `1.0.31` with `+0.0.1` security and Python 3.11+ patch
  releases across 13 public Python modules.

## 0.2.4 - 2026-10-24

- Add Just-In-Time Remote Catalog Peek (`peek_remote_catalog`) to `route` and
  `handoff`: when a local route misses (or hits fewer than 2 keyword signals)
  or when `handoff` targets an unknown or outdated module, the manager checks
  the live GitHub `catalog.json` with a 1.5-second timeout and 24-hour local
  cache (`~/.cto-legends/state/remote-catalog-cache.json`) and attaches an
  actionable `cto-legends sync` hint (`remote_catalog_match`,
  `remote_catalog_newer`, or `remote_update_available`) without mutating local
  state.
- Ship catalog `1.0.30` onboarding `legends-astro` 0.2.0 (`legends-astro-kit`
  compatibility alias) and unified 17-module ecosystem ordering across the
  foundation, cloud/web, search/research/decision, and media/voice/studio
  capability layers.
- Add the Optional Home compatibility section and AI Marketing Hub Pro call to
  action, repository community health standards (`CODE_OF_CONDUCT.md`,
  `SUPPORT.md`, `CITATION.cff`, `NOTICE`, `THIRD_PARTY_NOTICES.md`,
  `.github/ISSUE_TEMPLATE/*`, `.github/pull_request_template.md`,
  `.github/dependabot.yml`, `.github/release.yml`), and `legends-social-v1`
  social preview assets.

## 0.2.3 - 2026-10-14

- Add `antigravity` (with `agy` alias) to `agent-setup`, `agent-audit`,
  `isolate-skills`, `startup-setup` and `startup-status` for Google
  Antigravity's `~/.gemini/config/skills` discovery root and `~/.gemini/GEMINI.md`
  global startup instructions.
- `agent-setup gemini` now also syncs and validates `~/.gemini/config/skills/cto-legends`
  alongside `~/.gemini/skills/cto-legends` when no custom `--directory` is
  supplied, preserving unmanaged or hand-edited skills in either location.
- `agent-audit` and `isolate-skills` for `gemini` and `antigravity` inspect both
  `~/.gemini/skills` and `~/.gemini/config/skills` plus `~/.agents/skills`.
- `doctor` reports retained pre-recipe retired installations (such as
  `legends-obsidian` succeeded by `legends-empire`) without aborting checks for
  active catalog modules.
- Update Windows `task-readiness evidence` note to reflect `legends-empire`
  0.3.1+ native Windows fixed-NTFS transaction support. Canonical router
  `SKILL.md` bytes remain unchanged.

## 0.2.2 - 2026-10-03

- Resolve installed catalog aliases to canonical names without moving runtimes.
  Existing renamed installs support handoff, update, run and rollback.
- Use `legends-dataforseo` in discovery, readiness and current instructions.
  The old catalog identifier remains a compatibility alias.


## 0.2.1 - 2026-09-29

- Catalog sync previews and refreshes existing unedited startup registrations,
  including unchanged-catalog sync and rollback. Human edits and missing or
  invalid registrations produce explicit repair residuals.
- Handoff distinguishes installed source from catalog availability, loads the
  installed receipt's recipe paths, and reports update or repair requirements.
- Document a reusable module knowledge contract and clarify that router
  stability permits necessary manager and skill improvements. The generic
  registered skill remains unchanged in this release.

## 0.2.0 - 2026-09-25

- Frozen router, living catalog. Module updates and brand-new modules now
  reach every user with zero router changes: no skill edit, no manager
  release per module event.
- The catalog decouples from the manager with its own version (starting
  1.0.0) and CATALOG-CHANGELOG. New `cto-legends sync` previews and adopts
  the canonical live catalog from the router repo main branch, keeps the
  previous catalog, and rolls back with `sync --rollback`.
- Closed-vocabulary recipe engine: install kinds, probe steps, and run
  targets move from manager code into validated per-module catalog data.
  Remote catalogs still never supply shell commands; repos stay pinned to
  the house org and artifacts stay checksum-pinned.
- `check-updates` answers "any updates?": installed vs catalog vs upstream
  for every module, with the exact next command for each drift.
- The router skill is fully generic and names no modules; a contract test
  enforces zero module tokens. Agents read the live index from
  `capabilities`, `route`, and `handoff`.
- Registered local guides now resolve through capabilities, route,
  handoff, markdown, and the startup index, always labeled unverified and
  never shadowing catalog modules.
- Docs: ROUTER-STABILITY.md (what may change the router), MODULE-RELEASE.md
  (module release checklist), CATALOG-CHANGELOG.md (catalog history).

## 0.1.4 - 2026-09-25

- Catalog: pinned github 0.1.1 (kit re-pin to the router-native
  generation).
- Probes: the geogrid and github kit checks now assert the catalog
  floor (>= 0.1.0) instead of an exact version. Exact matching broke
  the batch install the moment the kit patched.

## 0.1.3 - 2026-09-25

- Catalog: pinned dataforseo-kit 0.1.2 (in-package version join).
- Audit: in-package __version__ strings must now equal the authoritative
  tree version, in the fleet audit and the contract CI template. This
  check would have caught the 0.1.1 kit drift and the 0.1.0 manager
  drift at the source.

## 0.1.2 - 2026-09-25

- Catalog: pinned obs-kit, empire, hyperyap, and dataforseo-kit 0.1.1
  releases. Obs-kit installs from its prebuilt release artifact again
  (artifact_url plus tgz sha256); the 0.1.0 source-zip pin could never
  satisfy the prebuilt extractor.
- Probes: grant install check follows the post-reset recipe paths
  (docs/GRANT-RECIPE.md plus lane files); empire readiness follows its
  README plus install guide.
- Version: package __version__ joins pyproject, catalog, and changelog
  at 0.1.2. Fleet audit gains the native-installer carve-out and the
  IDE-rule dispatcher check.

## 0.1.1 - 2026-09-25

- Patch: the 0.1.0 wheel shipped a catalog whose module sha256 values did not
  match the codeload archives the manager downloads, so `install --apply`
  refused with an archive checksum mismatch. The tree catalog was corrected
  after the 0.1.0 tag; this release ships the corrected catalog. No module
  changes. Install from the 0.1.1 wheel.

## 0.1.0 - 2026-09-25

- Router-native generation: the whole 13-repo Legends ecosystem resets to
  0.1.0 as the contract-compliant baseline. All 12 modules released at 0.1.0
  with the catalog refreshed same-day.
- Canonical router skill (`cto_legends/SKILL.md`) finalized as the single
  registered skill that all 12 modules vendor byte-exact. Module recipes live
  in README plus docs with no per-module skill registrations. Install law
  holds: suggest, never seize, with explicit per-module `--apply`, no bundles,
  and no silent installs.
- All 19 pre-reset release objects and version tags deleted; commit history
  preserved.
- Catalog version set to 0.1.0; the 12 module entries are untouched and will be
  rewritten by a later worker after the module 0.1.0 releases.
- Contract CI added (`.github/workflows/contract.yml`) enforcing the release
  train shape for this repo.

## 0.5.14

- Rename the managed module to legends-captions 0.2.0 (repo
  avalonreset/legends-captions). `legends-ultimate-captions` remains a
  compatibility alias across route, guide, handoff, install, run, and
  rollback.
- Repinned commit and source-archive checksum for the renamed release;
  package `legends_captions` and skill slug `legends-captions`.
- Catalog still holds twelve modules (eleven managed, legends-hyperyap the
  only guided native module).

## 0.5.13

- Rename the guided native module to legends-hyperyap (repo
  avalonreset/legends-hyperyap). `hyperyap` remains a compatibility alias
  across route, guide, handoff, install, run, and rollback.
- Pinned installer filenames, version 1.0.11, and asset checksums are
  unchanged; only the catalog key, repository path, and download URLs moved.
- Catalog still holds twelve modules (eleven managed, legends-hyperyap the
  only guided native module).

## 0.5.12

- Onboard legends-ultimate-captions 0.1.0: agentic video caption QA and
  rendering with contextual correction, alignment timing, and proof evidence.
- Catalog now holds twelve modules (eleven managed, hyperyap the only guided
  native module).

## 0.5.11

- Onboard legends-ambient-intelligence 0.1.0: passive ambient audio capture,
  deduplicated archiving, offline transcription, and vault distillation.
- Catalog now holds eleven modules (ten managed, hyperyap the only guided
  native module).

## 0.5.10

- Cutover: legends-obsidian is renamed to legends-empire 3.0.0 (repo
  avalonreset/legends-empire, skill slug legends-empire, operator script
  claude-empire.py, package claude_empire). Obsidian-the-app support is
  unchanged.
- The retired legends-obsidian key refuses with a pointer to legends-empire.
  Existing installs stay on disk and usable; new vault-memory work installs
  Empire. Never install both for the same vault.
- Catalog still holds ten modules (nine managed, hyperyap the only guided
  native module). CI now installs and probes Empire on Python 3.13.

## 0.5.9

- Catalog bump: legends-yt-dlp 0.3.0 to 0.3.1 (upstream yt-dlp version check).
- Fix: re-pin legends-obs-kit 0.4.1 tarball SHA to the published asset; the
  catalog carried a pre-recut hash and CI installs failed verification.

## 0.5.8

- Onboard legends-yt-dlp 0.3.0: repeatable yt-dlp pulls, verification, transcripts, search, and clip-building with pacing plus bulk guardrails.
- Catalog now holds ten modules (nine managed, hyperyap the only guided native module).
- Central skill match list covers all ten modules.

## 0.5.7

- Fold legends-obs-cursor into legends-obs-kit 0.4.1 as the optional extras/cursor/ Lua filter; the standalone module is retired and its repo archived.
- install/plan output for legends-obs-kit advertises the cursor extra with setup pointer; no extra installed by default.
- Cursor discovery (signals, keywords, purpose) moves to the obs-kit catalog row; router and tests updated.
- Catalog now holds nine modules; hyperyap is the only guided native module.

## 0.5.6

- Name the pattern: single-skill router (install one skill; every module loads on demand).
- README tagline, central recipe, and architecture doc aligned; local doc link sweep clean.

## 0.5.5

- House overlay: skill-local.md in the managed home appends to every host skill on agent-setup apply and survives refreshes.
- Receipt records the overlay file and hash; hand edits outside the overlay still block refresh.
- Regression tests for overlay append, refresh stability, and late-added overlay.

## 0.5.4

- Deprecate legends-obsidian; successor is the public legends-empire repo.
- Catalog onboarding of Empire waits for its internal rename (skills, scripts, contract still obsidian-flavored).
- Existing Obsidian installs keep working; no install paths removed in this release.

## 0.5.3

- Eight-host story: Windsurf and Aider presets join agent-setup with honest unverified-native Discovery warnings.
- Onboard legends-firecrawl 0.2.1: web search, scraping, crawling, offline provider catalog.
- Firecrawl installs its Python package from source; probe checks the installed version; run maps to its CLI.
- Regression coverage for the firecrawl prepare path and the explicit-host startup set.

## 0.5.2

- Fix docs-only module install: legends-grant skips the provider requirements step that broke 0.5.1 installs.
- Graceful `run` error for docs-only modules pointing at the handoff recipe.
- Regression tests: grant prepare needs no Python requirements, fails without lane files, run points at docs.

## 0.5.1

- Onboard legends-grant 0.1.0: agentically assisted US business grant finding, matching, and application.
- Markdown lanes (find, match, qualify, apply) plus agent-agnostic submission contract and vault-mapped intake.
- Verified federal no-key API routes, 50-state index, veteran lane, private rolling registry with dead programs marked.
- Offline install probe checks the eight lane files; routing covers grant goals without disturbing existing matches.

## 0.5.0

- Opt-in startup contract consults the central capability index before tool selection.
- Preserves existing host instructions with marked updates, backups and checked restoration.
- Uses exact installed manager paths and no separate per-module registrations.
- Distinguishes documented instruction loading from unverified explicit-file adapters.
- Tests preview, refresh, conflicts, rollback, host paths and installed-wheel setup.
- Module pins unchanged. Startup loading and model behavior still require live acceptance.

## 0.4.0

- Outcome-based capability index and ordinary-language routing hints.
- Exact installed Markdown handoffs without separate module skill registration.
- Explicit examples, exclusions, setup boundaries and ambiguous matches.
- Regression coverage for a 100+ entry catalog and safe instruction paths.
- Installer and module pins unchanged.

## 0.3.0 - 2026-09-23

- Task readiness separates browser execution, research credentials, evidence
  handoff and optional artwork from basic CLI health.
- Register and audit the actual execution environment, including WSL and active
  Codex homes. Consolidate known standalone skills with reversible backups.
- Preserve unrelated skills and user edits; report injected-catalog limitations.
- Include GitHub's artwork dependencies in managed installation.
- Adopt DataForSEO Kit 0.5.0's verified research evidence export and reuse tools.
- Clarify empty-workspace tasks and receipt delivery across agent hosts.

## 0.2.1 - 2026-09-23

- Pin Legends GitHub 1.5.0 and its DataForSEO Kit 0.4.0 dependency.
- Clarify agent skills positioning using live search research.
- Add the standard Legends banner and installation explainer.
- Restrict Python package discovery so artwork cannot break builds.


## 0.2.0

- Added the verified public legends-obsidian v2.3.0 module, offline install probes, and explicit Python/Windows requirements.
- Six explicit central-skill adapters with protected refresh and truthful discovery status.
- Local guide registration for independent existing products.
- GeoGrid 0.4.0 immutable pin, report dependencies, and study entrypoint.
- No new provider calls or global agent configuration rewrites.

## 0.1.0 (local prototype, not publicly released)

- Goal-based discovery for seven released Legends modules.
- Managed audio and OBS CLIs; explicit native setup guides for hyperyap and OBS Cursor.
- Verified source archives and isolated Python environments.
- Preview-first installation and updates with atomic activation.
- Retained versions, rollback, status, and offline environment checks.
- Explicit agent skill registration with no overwrite.
- Informational upstream release checks and a versioned compatibility catalog.
