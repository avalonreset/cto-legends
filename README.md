<p align="center"><img src="assets/banner.webp" width="100%" alt="cto-legends: sovereign business infrastructure & operational ontology"></p>

# cto-legends: agent skills that let you speak in plain english across a curated stack

sovereign business infrastructure & operational ontology

[![PyPI](https://img.shields.io/pypi/v/cto-legends?style=flat-square&label=pypi&labelColor=000000&color=ff0000)](https://pypi.org/project/cto-legends/)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-ff0000?style=flat-square&labelColor=000000)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/license-MIT-ff0000?style=flat-square&labelColor=000000)](LICENSE)
[![1 router skill](https://img.shields.io/badge/setup-1_router_skill-ff0000?style=flat-square&labelColor=000000)](#why-a-curated-stack-beats-a-pile-of-claude-skills-and-codex-skills)
[![CTO Legends MCP connector](https://glama.ai/mcp/connectors/com.cto-legends/cto-legends/badges/score.svg)](https://glama.ai/mcp/connectors/com.cto-legends/cto-legends)

[![CTO Legends Router](https://img.shields.io/badge/cto--legends-module%20spec%20%26%20handoff-ff0000?style=flat-square&labelColor=000000)](https://cto-legends.com/modules/cto-legends) **Live router spec:** [cto-legends.com/modules/cto-legends](https://cto-legends.com/modules/cto-legends) | **Free AI grader:** [cto-legends.com/grade](https://cto-legends.com/grade) | **Free tools:** [cto-legends.com/tools](https://cto-legends.com/tools)

`cto-legends` is one small skill for your coding agent, with a local CLI behind it. You say the job in plain english. Your agent finds the right module in a curated stack of open-source tools, reads that one module's playbook, and shows you the plan before anything changes.

**The human is the controller. The agents do the operating.**

For decades, computers made people think like machines. You hunted for packages, memorized flags, and typed system commands into a terminal. Coding agents were supposed to end that, yet most agent skills setups put you right back on those chores. Here your agent registers one skill, once, and you brief it the way you would brief a sharp colleague across the desk.

<p align="center"><img src="assets/cards/r4/slot-1-agent-handoff.svg" width="100%" alt="Agent handoff: paste this into Claude Code, Codex, or any coding agent and it does the setup"></p>

```text
Install cto-legends (python -m pip install cto-legends) and wire the router skill
into your host with cto-legends agent-setup. From then on, whenever I describe a
job in plain english, find the right module and show me the plan before making changes.
```

<p align="center"><img src="assets/cards/r4/slot-2-three-pillars.svg" width="100%" alt="Three pillars of cto-legends agent skills: 01 Talk like a human in plain english, 02 Curated stack, and 03 Look, then do across 9 host presets"></p>

[Plain english](#agent-skills-in-plain-english) · [Curated stack](#why-a-curated-stack-beats-a-pile-of-claude-skills-and-codex-skills) · [Plan first](#why-your-agent-shows-the-plan-before-anything-changes) · [Host setup](#host-setup-claude-skills-codex-skills-and-7-more-presets) · [The modules](#the-curated-modules) · [Reference](#reference)

---

## Agent skills in plain english

Underneath, this is a router and a CLI manager. You never have to treat it like one. You tell your coding agent what you want in normal words, and it already knows which tools to combine to get the job done.

Months of building with coding agents every day taught this project one plain lesson: momentum dies the minute you stop thinking about your business or your build to hunt for a CLI flag, an environment variable, or a package name. The best sessions feel like a conversation across a desk. You state the outcome, and the stack assembles itself behind the scenes.

<p align="center"><img src="assets/cards/r4/slot-3-plain-english-chains.svg" width="100%" alt="Say the job in plain words: four spoken sentences routing directly into curated cto-legends module chains"></p>

Start where a human actually starts, with a sentence. Here are four the stack was built to answer.

**"Study my business on Google Maps."**

Your agent asks the router and gets back ranked candidates with clear reasons, not a blind guess. [`legends-geogrid`](https://github.com/avalonreset/legends-geogrid) leads the plan and pairs with [`legends-dataforseo`](https://github.com/avalonreset/legends-dataforseo) alongside it, combining city-wide Maps ranking grids with live Search demand, Business Profile audits, and visibility checks across Google AI Mode and LLM Mentions. Add [`legends-jev`](https://github.com/avalonreset/legends-jev) and your agent can verify whether the keywords stuffed into a competitor's Maps title actually appear on the physical sign above their storefront door.

**"Convert my WordPress site to Astro v7."**

Migrations land on [`legends-astro`](https://github.com/avalonreset/legends-astro), and it never works alone. [`legends-firecrawl`](https://github.com/avalonreset/legends-firecrawl) scrapes the legacy pages, runs interactive browser sessions when a site hides behind dynamic scripts, parses local PDFs, Word documents, and spreadsheets into clean Markdown, and queries structured data through Alexandria. Astro's source audit turns that harvest into a strict migration contract covering every URL, title, canonical tag, and structured data block.

Once the pages build cleanly, the rest of the web infrastructure lines up in order. [`legends-stripe`](https://github.com/avalonreset/legends-stripe) audits price IDs and verifies payment webhooks, [`legends-hetzner`](https://github.com/avalonreset/legends-hetzner) sizes the cloud server, [`legends-coolify`](https://github.com/avalonreset/legends-coolify) inspects the deployment pipeline, and [`legends-cloudflare`](https://github.com/avalonreset/legends-cloudflare) cuts the DNS over with a reviewed change plan.

**"Save this research in my vault."**

[`legends-empire`](https://github.com/avalonreset/legends-empire) is the long-term memory that the rest of the stack writes into. Search and scraping tools export portable evidence packages bound to a SHA-256 manifest, and Empire verifies every file before planning it into your Markdown vault. With ontology queries, vault stewardship, and instant vault search built in, research you paid for on Tuesday is ready to query on Friday instead of bought twice.

**"Record and caption a YouTube tutorial."**

[`legends-obs`](https://github.com/avalonreset/legends-obs) configures and verifies your recording scenes first. Once the take wraps, [`legends-captions`](https://github.com/avalonreset/legends-captions) renders active-word subtitles with alignment timing, [`legends-stable-audio-3`](https://github.com/avalonreset/legends-stable-audio-3) scores background music or sound effects after checking your local GPU and model access, and [`legends-youtube`](https://github.com/avalonreset/legends-youtube) validates the chapters and thumbnail before freezing a private draft upload.

Four everyday sentences, zero module names typed, and zero CLI flags memorized. Your agent connects the tools because the tools were designed as one family from day one, so you never have to play switchboard operator.

## Why a curated stack beats a pile of Claude skills and Codex skills

In a sea of infinite options, a directory of five hundred unvetted plugins is not help. It is more homework.

Nobody wants a bookmark list of every package on GitHub. You want the internet boiled down to the one stack where every piece is vetted, maintained, and built to pass data cleanly to the next across local search, web hosting, site migration, payments, CRM, studio production, voice dictation, and vault memory.

Compare that with how most people manage Claude skills and Codex skills today. You find a repo, drop a folder into `~/.claude/skills`, copy it into `~/.codex/skills`, and repeat that over and over until your agent has two diverging shelves of stale instructions. Worse, if you wire up a dozen separate `claude code mcp` servers, every single session pays a permanent context-window tax before you even say hello.

<p align="center"><img src="assets/cards/r4/slot-4-shelf-vs-router.svg" width="100%" alt="A shelf of individual Claude skills and Codex skills compared against one cto-legends router skill loaded on demand"></p>

`cto-legends` asks your agent to register one lightweight router skill in total. Every module stays off the shelf until a sentence you speak calls for one. When it does, your agent runs `cto-legends handoff` and reads that single module's playbook on demand. Because the router is a plain Markdown skill backed by a local CLI, no background daemon or resident `claude code mcp` server ever sits in memory eating tokens between turns.

## Why your agent shows the plan before anything changes

When you speak in plain english and let your coding agent drive, you only need one guarantee: the agent proposes, and you approve.

Traditional quick starts were written for an era when a human read the command before pressing Enter. Now your coding agent is the one typing. Left unchecked, an agent acts at machine speed without pausing to wonder what a random install script is about to do to your global Python environment or your live accounts.

`cto-legends` builds that pause into the tool. Every command that installs, updates, or rewrites your agent setup prints its plan and changes nothing until it is run again with `--apply`. When you say go, the download is checked against the SHA-256 digest pinned in the catalog and unpacked into its own isolated environment, so dependencies never collide with your project. On an update, the previous working version stays on disk, and one rollback command switches back to it.

Routing a question never installs anything, and installing a module never spends a paid API credit.

You can check both halves yourself. Routing returns candidates and the signal each one matched on:

```sh
cto-legends route "where does my pizza shop rank on google maps across the city"
```

```json
{
  "matches": [
    { "id": "legends-geogrid", "score": 10, "matched_signals": ["google maps"], "handoff": "cto-legends handoff legends-geogrid" },
    { "id": "legends-dataforseo", "score": 1, "matched_signals": [], "handoff": "cto-legends handoff legends-dataforseo" }
  ],
  "total_matches": 2,
  "decision": "candidate"
}
```

Installing without `--apply` names the pinned release it would fetch and writes nothing to disk:

```sh
cto-legends install legends-geogrid
```

```json
{
  "preview": true,
  "changes": [
    { "id": "legends-geogrid", "version": "0.3.4", "action": "install", "commit": "f0a90c0a661ab6b88649b78a082a465a58e11198", "dependencies": { "legends-dataforseo": "0.1.11" } }
  ]
}
```

Both outputs come from router 0.2.32 on a fresh home folder, with the long `purpose`, `scope` and `hint` text trimmed. Versions and commits move as the catalog updates.

---

## Host setup: Claude skills, Codex skills and 7 more presets

Every preset wires the single router skill into that host's standard directory and never overwrites a file you have customized by hand. Whether you rely on Claude skills, Codex skills, or switch between nine different coding agents, every host reads the same router contract.

<p align="center">
  <a href="#all-9-presets"><img src="assets/cards/r4/slot-5-claude.svg" width="33.33%" align="top" alt="Claude preset: writes the router skill to ~/.claude/skills/cto-legends" /></a><!--
  --><a href="#all-9-presets"><img src="assets/cards/r4/slot-5-codex.svg" width="33.33%" align="top" alt="Codex preset: writes the router skill to ~/.codex/skills and ~/.agents/skills" /></a><!--
  --><a href="#all-9-presets"><img src="assets/cards/r4/slot-5-every-preset.svg" width="33.33%" align="top" alt="Every preset: skill paths for all nine supported coding agent hosts" /></a>
</p>

<a id="all-9-presets"></a>

| Preset | Skill folders `agent-setup` writes | Optional `startup-setup` file |
| --- | --- | --- |
| `claude` | `~/.claude/skills` | `~/.claude/CLAUDE.md` |
| `codex` | `~/.codex/skills`, `~/.agents/skills` | `~/.codex/AGENTS.md` |
| `gemini` | `~/.gemini/skills`, `~/.gemini/config/skills` | `~/.gemini/GEMINI.md` |
| `grok` | `~/.grok/skills` | `~/.grok/AGENTS.md` |
| `muse` | `~/.agents/skills` | pass `--instruction-file <path>` |
| `deepseek` | `~/.deepseek/skills`, `~/.config/opencode/skills`, `~/.agents/skills` | pass `--instruction-file <path>` |
| `qwen` | `~/.qwen/skills`, `~/.agents/skills` | `~/.qwen/QWEN.md` |
| `glm` | `~/.zcode/skills`, `~/.config/opencode/skills`, `~/.agents/skills` | pass `--instruction-file <path>` |
| `opencode` | `~/.config/opencode/skills`, `~/.agents/skills` | `~/.config/opencode/AGENTS.md` |

Any coding agent without native skill loading can read [cto_legends/SKILL.md](cto_legends/SKILL.md) directly, and you can register your own internal Markdown playbooks alongside the public catalog with `cto-legends register-guide`.

## Optional MCP Plug-In: Legends Gambit (Open Beta)

[![Legends Gambit MCP connector](https://glama.ai/mcp/connectors/com.cto-legends/gambit/badges/score.svg)](https://glama.ai/mcp/connectors/com.cto-legends/gambit)

Want verified search, keyword demand, competitor teardowns, and local rank grids without setting up vendor accounts?

CTO Legends stays 100% local, free, and MIT open source. That does not change.

If you want pay-per-run audits without vendor accounts or subscriptions, [Legends Gambit](https://cto-legends.com/gambit) (**Legends Gambit: SEO MCP Server & Market Intelligence (by CTO Legends)**, open beta) is one optional MCP intelligence plug-in beside it:

- One Streamable HTTP endpoint (`https://gambit.cto-legends.com/mcp`) and one Bearer API key. Works in Claude Code, Cursor, Antigravity, Claude Desktop, and OpenCode (open read-only `initialize` and `tools/list` discovery)
- Non-expiring prepaid wallet ($8 starter pack), zero vendor accounts, zero subscriptions
- From $0.05/run: verified SERP ($0.05), keyword demand ($0.05 for up to 25 keywords), competitor teardown ($0.15), market dossier ($0.50), and circular hexagonal Google Maps rank grids ($0.04/hex point: $0.76 for 19 pts, $1.48 for 37 pts, up to $6.76 for 169 pts across 0.5-50 km radius, with a 19-page vector hex PDF)
- Anything above your per-call limit (default $0.25) is quoted first. Failed runs and 24-hour same-wallet repeats cost $0.00, and verified cache hits are at least 60% off

```bash
claude mcp add --transport http legends-gambit https://gambit.cto-legends.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

Create an API key at [gambit.cto-legends.com/wallet](https://gambit.cto-legends.com/wallet) or read the docs at [cto-legends.com/gambit](https://cto-legends.com/gambit). Prefer to run 100% locally? Keep reading. Everything below needs nothing from us.

## The curated modules

Every module is an independent open-source repository with its own test suite and release pins, and you never need to memorize their names. They are listed below so you can see how far a single plain-english request reaches, and you can also browse the interactive engineering specs at [cto-legends.com/modules](https://cto-legends.com/modules).

<p align="center"><a href="https://github.com/stars/avalonreset/lists/cto-legends"><img src="assets/cards/r4/slot-collection-star-shrine.svg" width="100%" alt="GitHub Star List: The complete cto-legends collection on one page. Bookmark or star the router and every module from a single GitHub list."></a></p>

Every CLI module installs inside its own isolated release folder (dedicated Python virtual environments plus the prebuilt `legends-obs` Node CLI). The native desktop application, `legends-hyperyap`, routes through `cto-legends guide legends-hyperyap` so the router never triggers an operating system installer behind your back.

<a id="local-search-and-research"></a>

<p align="center"><a href="#local-search-and-research"><img src="assets/cards/r4/slot-6-local-search-and-research.svg" width="100%" alt="Local search and research: geogrid, dataforseo, jev, firecrawl, github, grant"></a></p>

See where a business or product actually stands across Google, Maps, and AI answer engines, and keep the evidence so you never pay for the same lookup twice.

| Module | Say something like | What it does |
| --- | --- | --- |
| [`legends-geogrid`](https://github.com/avalonreset/legends-geogrid) | "Where does my pizza shop rank on Google Maps across the city?" | Circular radial-hex Google Maps rank grids (30 ranks deep), 30-layer topography, storefront signage audits, interactive studio and vector-hex PDF/HTML strategy reports |
| [`legends-dataforseo`](https://github.com/avalonreset/legends-dataforseo) | "Check our Google AI Mode visibility and keyword demand" | Google AI Mode, LLM Mentions, Search, Maps, Business Profile and keyword research, with saved offline evidence |
| [`legends-jev`](https://github.com/avalonreset/legends-jev) | "Read the text on this storefront photo and verify the sign" | Optical recognition, storefront signage verification and advice on the next computer-use action |
| [`legends-firecrawl`](https://github.com/avalonreset/legends-firecrawl) | "Turn this website and its PDF brochures into clean Markdown" | Web scraping, local PDF and document-to-Markdown parsing, interactive browser sessions, paper search and Alexandria data queries |
| [`legends-github`](https://github.com/avalonreset/legends-github) | "Improve how developers discover my GitHub repository" | Researches search demand, then improves repository copy, metadata, presentation and releases |
| [`legends-grant`](https://github.com/avalonreset/legends-grant) | "Find US grants for a small business or nonprofit" | Discovers US grants, reviews eligibility and drafts evidence-linked proposals |

<a id="web-stack"></a>

<p align="center"><a href="#web-stack"><img src="assets/cards/r4/slot-6-web-stack.svg" width="100%" alt="Web stack: hetzner, coolify, cloudflare, astro, stripe, gohighlevel, buzz, temporal"></a></p>

Move from a scraped legacy site to a live production server taking payments, running durable background schedules, and syncing CRM pipelines, one reviewed plan at a time.

| Module | Say something like | What it does |
| --- | --- | --- |
| [`legends-hetzner`](https://github.com/avalonreset/legends-hetzner) | "Check my Hetzner project and plan a new server" | Inspects Hetzner Cloud projects, scans Cost-Optimized stock and prepares reviewed server plans |
| [`legends-coolify`](https://github.com/avalonreset/legends-coolify) | "Inspect my Coolify applications and deployment logs" | Read-only Coolify operations and source-cited runbooks |
| [`legends-cloudflare`](https://github.com/avalonreset/legends-cloudflare) | "Preview a DNS cutover before applying it" | Cloudflare DNS automation with reviewed change plans and readback checks |
| [`legends-astro`](https://github.com/avalonreset/legends-astro) | "Convert my WordPress export to an Astro v7 site and verify parity" | Astro v7 migrations, source contract extraction and build parity checks |
| [`legends-a2ui`](https://github.com/avalonreset/legends-a2ui) | "Validate this A2UI v1.0 payload or project CLI JSON into an interactive card" | Offline A2UI v1.0 validation, legacy v0.8/v0.9 upgrade, JSON-to-A2UI projection, static HTML preview, and Precision Noir React/Lit scaffolding |
| [`legends-stripe`](https://github.com/avalonreset/legends-stripe) | "Audit my .env file against Stripe and check for mismatched price IDs" | Stripe governance: price-ID audits, catalog lint, hosted invoicing, fee telemetry and webhook verification |
| [`legends-gohighlevel`](https://github.com/avalonreset/legends-gohighlevel) | "Audit my GoHighLevel sub-account health, pipelines and workflows" | GoHighLevel CRM, workflows and agency governance, with preview-first changes and API readback |
| [`legends-buzz`](https://github.com/avalonreset/legends-buzz) | "Check why my Buzz agent gets HTTP 403 when the relay is healthy" | Self-hosted Buzz relay operations, membership diagnostics and agent routing |
| [`legends-temporal`](https://github.com/avalonreset/legends-temporal) | "Schedule a nightly 2:30am job and diagnose any failed workflows" | Temporal durable cron schedules, one-shot timers, zero-rewrite ScriptJob workers and failure history verdicts |

<a id="recording-audio-and-video"></a>

<p align="center"><a href="#recording-audio-and-video"><img src="assets/cards/r4/slot-6-recording-audio-and-video.svg" width="100%" alt="Recording, audio and video: obs, captions, youtube, stable-audio-3, hyperyap, ambient-intelligence"></a></p>

Record your screen, score it with local AI audio, render active-word captions, pull verified yt-dlp video archives, and ship a verified private YouTube draft, with your own voice as the keyboard.

| Module | Say something like | What it does |
| --- | --- | --- |
| [`legends-obs`](https://github.com/avalonreset/legends-obs) | "Prepare OBS scenes for a 4K tutorial recording" | Inspects, configures and verifies OBS Studio recording workflows (live OBS control targets Windows) |
| [`legends-seedance`](https://github.com/avalonreset/legends-seedance) | "Lint my Seedance prompt, mask this shot and retime the result to exact frames" | Local prep, prompt linting, inpaint masks, plate compositing and exact frame finishing for ByteDance Seedance 2.0 and 2.5 |
| [`legends-captions`](https://github.com/avalonreset/legends-captions) | "Caption this video with active-word timing" | Caption QA and rendering with contextual correction, alignment timing and proof evidence |
| [`legends-capcut`](https://github.com/avalonreset/legends-capcut) | "Compile this timeline into a CapCut project and patch scene S03" | Agent-native CapCut Desktop draft compiler, reader, surgical scene patcher, storyboards, readability critic, beat sync and MCP server |
| [`legends-youtube`](https://github.com/avalonreset/legends-youtube) | "Pull this video batch, cut word-timed clips, and freeze a private draft" | YouTube channel operations, lossless metadata updates, quota planning, private-draft uploads and verified yt-dlp archiving (`legends-yt-dlp`) |
| [`legends-stable-audio-3`](https://github.com/avalonreset/legends-stable-audio-3) | "Can we generate some AI music?" | Instrumental music, sound effects and continuous mixes |
| [`legends-hyperyap`](https://github.com/avalonreset/legends-hyperyap) | "Let me type with my voice in any app" | Local voice typing, dictation and app-focused paste |
| [`legends-ambient-intelligence`](https://github.com/avalonreset/legends-ambient-intelligence) | "Transcribe my voice memos offline and distill key notes" | Ambient audio capture, deduplicated archiving, offline transcription and vault distillation |

<a id="memory"></a>

<p align="center"><a href="#memory"><img src="assets/cards/r4/slot-6-memory.svg" width="100%" alt="Memory: legends-empire"></a></p>

Memory is the vault that every other module writes into, so tomorrow's session begins with everything today's session proved.

| Module | Say something like | What it does |
| --- | --- | --- |
| [`legends-empire`](https://github.com/avalonreset/legends-empire) | "Save this research in my vault and index it" | Markdown vault memory, instant vault search, hash-verified research intake and ontology stewardship |

## Message Benjamin from your terminal

`cto-legends dm` is the 2-way direct line to Benjamin from a coding session. It sends immediately, saves your guest thread locally at `~/.cto-legends/dm-thread.json`, and polls politely when you ask it to watch for a reply. Replies are printed as plain text and are never executed.

```sh
cto-legends dm login
cto-legends dm send "Hi Benjamin, I have a question about my stack." --name Jane --email jane@example.com
cto-legends dm send "Following up on the above" --watch --timeout 1800
cto-legends dm read
cto-legends dm watch --timeout 1800
cto-legends dm link
cto-legends dm logout
```

`dm login` signs you in with Google or GitHub in 1 click. It prints a pairing link, tries to open it in your browser (add `--no-browser` to skip that), and polls until you approve. Any guest thread you already sent merges into your account on approval. After that, `dm send`, `dm read` and `dm watch` use your saved sign-in automatically, and `dm link` shows the account you are signed in as. `dm logout` revokes the saved sign-in and clears it from this machine. Opening the `dm link` claim URL in your browser and signing in there also works, so Benjamin's reply can reach you by email and stay synced across devices. Set `CTO_LEGENDS_MCP_TOKEN` to override the saved sign-in with an explicit member Bearer token. `dm watch` polls at 10s, then 20s, then 30s intervals, defaults to a 30 minute timeout, and never watches longer than 60 minutes.

## Reference

Everything you need to use `cto-legends` with your coding agent is in the essay above. Open these two drawers whenever you want the full command table or filesystem layout.

<details>
<summary><strong>The full CLI: all commands</strong></summary>

<br>

Every command returns structured JSON. A "yes" in the final column means the command prints its preview plan and changes nothing on disk until you add `--apply`.

| Group | Command | What it does | Look, then do |
| --- | --- | --- | --- |
| Discovery | `route "<goal>"` | Finds modules for a plain-english goal and returns ranked candidates with reasons | |
| Discovery | `capabilities [--markdown]` | Reads the outcome-based capability index offline | |
| Discovery | `handoff <module>` | Resolves one module's instructions without registering another skill | |
| Discovery | `guide <module>` | Shows pinned setup instructions, platform requirements and release downloads | |
| Discovery | `catalog` | Lists the bundled, verified module set | |
| Lifecycle | `status` | Shows managed paths and installed versions | |
| Lifecycle | `install <module ...>` | Installs modules from pinned, verified releases | yes |
| Lifecycle | `update [module ...]` | Updates the named modules, or every installed module when none are named | yes |
| Lifecycle | `rollback <module>` | Switches a module back to its retained previous environment | yes |
| Lifecycle | `run <module> -- <args>` | Runs an installed module; everything after `--` goes straight to it | |
| Lifecycle | `check-updates` | Compares installed, catalog and upstream versions without installing | |
| Lifecycle | `sync [--rollback]` | Refreshes the catalog; `--rollback` reverts to the previous one | yes |
| Readiness | `doctor` | Checks installed environments without provider API calls | |
| Readiness | `task-readiness [task]` | Offline checks for task prerequisites: `all`, `reports`, `research`, `evidence` or `github` | |
| Readiness | `report-readiness` | Checks GeoGrid reports, map browser and transport without paid calls | |
| Host and shelf | `agent-setup <host>` | Registers the router skill for an agent host | yes |
| Host and shelf | `install-skill --directory <folder>` | Registers the router in an explicit skills folder | yes |
| Host and shelf | `agent-audit <host>` | Lists retired standalone skills still in a host's folders | |
| Host and shelf | `isolate-skills <host>` | Moves those skills into a manifest-tracked backup | yes |
| Host and shelf | `restore-skills <manifest>` | Puts isolated skills back from their manifest | yes |
| Host and shelf | `startup-setup <host>` | Writes the capability index into the host's startup instruction file, with a backup | yes |
| Host and shelf | `startup-status <host>` | Inspects the startup contract for a host | |
| Host and shelf | `startup-restore <manifest>` | Restores a startup change from its checked backup | yes |
| Host and shelf | `register-guide <name> <path>` | Registers one of your own local Markdown guides so `handoff` can resolve it | yes |
| Direct message | `dm login` | Signs in with Google or GitHub in 1 click and pairs this CLI | |
| Direct message | `dm send "<message>" [--watch]` | Sends a message to Benjamin and saves the guest thread locally | |
| Direct message | `dm read` | Reads the DM thread and shows Benjamin's replies as plain text | |
| Direct message | `dm watch [--timeout 1800]` | Polls politely for Benjamin's reply; exits 0 on reply or timeout | |
| Direct message | `dm link` | Prints the saved claim URL and signed-in status for this thread | |
| Direct message | `dm logout` | Revokes the saved sign-in and clears it from this machine | |

Staying current follows the exact same look-then-do rhythm:

```sh
cto-legends check-updates                     # compare installed, catalog and upstream; installs nothing
cto-legends sync                              # look: preview a catalog refresh
cto-legends sync --apply                      # do: adopt the refreshed catalog
cto-legends update                            # look: see which installed modules would move
cto-legends update --apply                    # do: upgrade them in isolated environments
cto-legends rollback legends-geogrid          # look: preview the kept release it would switch to
cto-legends rollback legends-geogrid --apply  # do: switch back to the retained working environment
```

Global options: `--home <path>` moves the managed home folder, and `--version` prints the installed version. The CLI answers to `cto-legends`, `ctolegends`, `python -m cto_legends` and `python -m ctolegends`.

</details>

<details>
<summary><strong>Disk, verification and license notes</strong></summary>

<br>

- **Where it lives.** Everything the hub manages sits under `~/.cto-legends` (override it with `--home` or the `CTO_LEGENDS_HOME` environment variable). Managed modules unpack under `~/.cto-legends/releases/` into isolated per-release folders (dedicated virtual environments for Python modules and a self-contained prebuilt package for `legends-obs`), so modules never share dependencies with each other or pollute your project packages.
- **What gets verified.** Every release in the bundled catalog is pinned by version, commit hash and SHA-256 digest. Running `--apply` verifies the downloaded archive against that cryptographic pin before building the virtual environment. Run `cto-legends catalog` at any time to inspect every pin.
- **How you go back.** When a module updates, the previous environment stays on disk so `cto-legends rollback <module> --apply` restores your prior working version in one step without a new download. The catalog keeps a rollback copy too, and any interrupted install writes full diagnostics to `install.log`.
- **Refused paths.** Managed paths reject symlinks, Windows junctions and reparse points.
- **Requirements.** Python 3.11 or newer. Running `cto-legends doctor` also checks whether optional host binaries (`node`, `pnpm` and `gh`) are available on your `PATH`.
- **More hosts.** Beyond the nine main presets, `agent-setup` also accepts `antigravity` (alias `agy`), `cursor`, `windsurf` and `aider`, plus the aliases `metamuse`, `qwen-code`, `zai` and `zcode`.
- **Old names still work.** Earlier module names, such as `legends-yt-dlp` and the older `-kit` names, resolve automatically as aliases in the router catalog.
- **Licenses.** `cto-legends` is [MIT](LICENSE). Every module is MIT except `legends-stable-audio-3` (Apache-2.0) and `legends-hyperyap` (AGPL-3.0), and the optional OBS cursor overlay extra is GPL-2.0-or-later, all documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) beside [NOTICE](NOTICE).
- **Deeper docs.** [Architecture](docs/ARCHITECTURE.md), [capability discovery](docs/CAPABILITY-DISCOVERY.md), [agent hosts](docs/AGENT-HOSTS.md), [startup](docs/STARTUP.md), [research workflow](docs/RESEARCH-WORKFLOW.md), [Home adapter](docs/HOME-ADAPTER.md), [contributing](CONTRIBUTING.md) and [security](SECURITY.md).

Contributors can run the release verification suite locally:

```sh
python -m unittest discover -s tests -v
python -m pip install build twine
python -m build
python -m twine check dist/*
```

</details>

## Start here

Paste the [agent handoff block](#cto-legends-agent-skills-that-let-you-speak-in-plain-english-across-a-curated-stack) at the top of this page into your coding agent, let it wire the router skill, and speak your first sentence. One install opens the door to every module in the stack, and agent skills never have to pile up in your folders again. If it earns a place in your setup, star this repo or [the whole collection](https://github.com/stars/avalonreset/lists/cto-legends).

Running a business and not a terminal? Message Benjamin at [cto-legends.com/dm](https://cto-legends.com/dm) by text or voice note. It is free, and it goes straight to his desk. If you already know you want your own stack looked at, the $1,024 business intelligence plan is a written diagnosis with the evidence behind every call, plus a 10-15 minute recorded walkthrough of what to cut, fix and automate first, within 48 hours of getting your details. It is on [cto-legends.com/#home-offer](https://cto-legends.com/#home-offer).

<p align="center"><a href="https://cto-legends.com/dm"><img src="assets/cards/r4/slot-7-message-avalon-reset.svg" width="100%" alt="Want this way of working applied to your own stack? Message Avalon Reset at cto-legends.com/dm"></a></p>

Built in public by one maker, Avalon Reset. Explore the ecosystem hub at [cto-legends.com](https://cto-legends.com/), inspect module specs at [cto-legends.com/modules](https://cto-legends.com/modules), check your site's free Agent-Ready Grade at [cto-legends.com/grade](https://cto-legends.com/grade), or browse the hosted MCP plug-in at [cto-legends.com/gambit](https://cto-legends.com/gambit).
