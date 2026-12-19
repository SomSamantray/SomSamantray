# Hey, I'm Som Samantray

[![LinkedIn](https://img.shields.io/badge/LinkedIn-som--samantray-blue?style=flat&logo=linkedin)](https://linkedin.com/in/som-samantray)

Opensource Contributor tinkering with ai...

## Building:

- [mac-storage-doctor](https://github.com/SomSamantray/mac-storage-doctor) ![stars](https://badgen.net/github/stars/SomSamantray/mac-storage-doctor?color=yellow&label=stars) - A Claude skill that audits a Mac's disk usage — orphaned app data, dev-tool caches, git repo bloat, rarely-used apps — and reports exactly what's safe to delete, with nothing ever removed without explicit per-item confirmation
- [dwnld-any](https://github.com/SomSamantray/dwnld-any) ![stars](https://badgen.net/github/stars/SomSamantray/dwnld-any?color=yellow&label=stars) - Agent skill + local CLI for downloading videos from 8 platforms (YouTube, Instagram, X, Reddit, and more) via yt-dlp, no cloud deploy.
- [tidbits](https://github.com/SomSamantray/tidbits) ![stars](https://badgen.net/github/stars/SomSamantray/tidbits?color=yellow&label=stars) - Bite-sized trivia website built with Next.js 16 and Turso/libSQL.
- [airesearch](https://github.com/SomSamantray/airesearch) ![stars](https://badgen.net/github/stars/SomSamantray/airesearch?color=yellow&label=stars) - Claude Code/Codex research skill that runs a deterministic engine (not the LLM) to pull evidence-led findings across X, Reddit, arXiv, GitHub, HN, and YouTube.
- [Claude-Dashboard](https://github.com/SomSamantray/Claude-Dashboard) ![stars](https://badgen.net/github/stars/SomSamantray/Claude-Dashboard?color=yellow&label=stars) - Local analytics dashboard for Claude Code usage — tokens, costs, sessions, heatmaps.
- [Claude-Code-Token-Limit](https://github.com/SomSamantray/Claude-Code-Token-Limit) ![stars](https://badgen.net/github/stars/SomSamantray/Claude-Code-Token-Limit?color=yellow&label=stars) - Claude Code plugin that shows context window %, turns remaining, and daily/weekly token budgets after every response.


## Opensource Contributions:

### [rea](https://github.com/morluto/rea) ![stars](https://badgen.net/github/stars/morluto/rea?color=yellow&label=stars)
- [#15102](https://github.com/morluto/rea/pull/15102): `rea doctor` and `rea uninstall --project` now respect the Amp workspace MCP settings file.
- [#15247](https://github.com/morluto/rea/pull/15247): Added `npm run build:direct` for FreeBSD and other hosts without a `turbo` binary.
- [#15278](https://github.com/morluto/rea/pull/15278): Added Mistral Vibe CLI (`vibe`) as a supported client in `rea setup`, `doctor` and `uninstall`.

### [hermes-agent](https://github.com/NousResearch/hermes-agent) ![stars](https://badgen.net/github/stars/NousResearch/hermes-agent?color=yellow&label=stars)
- [#92242](https://github.com/NousResearch/hermes-agent/pull/92242): Fixed large streamed tool calls getting quadratically slower to assemble; credited in merged salvage [#101906](https://github.com/NousResearch/hermes-agent/pull/101906).

### [gstack](https://github.com/garrytan/gstack) ![stars](https://badgen.net/github/stars/garrytan/gstack?color=yellow&label=stars)
- [#2966](https://github.com/garrytan/gstack/pull/2966): Codex templates now fail clearly on `mktemp` errors instead of using empty temp paths; shipped in [#3057](https://github.com/garrytan/gstack/pull/3057).
- [#2961](https://github.com/garrytan/gstack/pull/2961): Ubuntu 26.04 setup now picks the Playwright browser build for the host architecture; shipped in [#2959](https://github.com/garrytan/gstack/pull/2959).
- [#2409](https://github.com/garrytan/gstack/pull/2409): Corrected setup docs to run the memory-sync scripts with `bun run` instead of as bare commands that fail.
- [#2615](https://github.com/garrytan/gstack/pull/2615): Stopped a missing-gbrain test from leaking the real `PATH`, which let it pass even with the bug present.
- [#2976](https://github.com/garrytan/gstack/pull/2976): design-detect now finds Impeccable installed as a Claude Code plugin, not just the legacy path; merged via [#2978](https://github.com/garrytan/gstack/pull/2978).
- [#2965](https://github.com/garrytan/gstack/pull/2965): Aside readiness probe now finds the CLI in `~/.local/bin` even when it's off `PATH`; shipped in [#3025](https://github.com/garrytan/gstack/pull/3025).

### [caveman](https://github.com/JuliusBrussee/caveman) ![stars](https://badgen.net/github/stars/JuliusBrussee/caveman?color=yellow&label=stars)
- [#900](https://github.com/JuliusBrussee/caveman/pull/900): `/caveman-stats` and the statusline now show cost savings for Claude 5 sessions, not just Claude 3/4.
- [#1084](https://github.com/JuliusBrussee/caveman/pull/1084): Added native Grok Build support to the unified installer, with skills under `GROK_HOME/skills` and `--list` discovery.

### [impeccable](https://github.com/pbakaus/impeccable) ![stars](https://badgen.net/github/stars/pbakaus/impeccable?color=yellow&label=stars)
- [#551](https://github.com/pbakaus/impeccable/pull/551): Diagnosed `hooks reset` silently re-arming disabled hooks; fix credited in merged [#668](https://github.com/pbakaus/impeccable/pull/668).

### [Node.js](https://github.com/nodejs/node) ![stars](https://badgen.net/github/stars/nodejs/node?color=yellow&label=stars)
- [#65243](https://github.com/nodejs/node/pull/65243): Documented that `SIGTERM`/`SIGINT` listeners run asynchronously, so an idle process can exit before they run.

### [VoiceStudio](https://github.com/debpalash/VoiceStudio) ![stars](https://badgen.net/github/stars/debpalash/VoiceStudio?color=yellow&label=stars)
- [Setup wizard](https://github.com/debpalash/VoiceStudio/pull/1930): Stopped consent and dictation steps repeating the same title, with real subtitles in all 21 locales.

### [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) ![stars](https://badgen.net/github/stars/Stirling-Tools/Stirling-PDF?color=yellow&label=stars)
- [#7649](https://github.com/Stirling-Tools/Stirling-PDF/pull/7649): Fixed Odd-Even Merge in Reorganize Pages crashing because the backend lacked that mode.
- [#7420](https://github.com/Stirling-Tools/Stirling-PDF/pull/7420): The installed PWA now uses the configured app name.

### [OpenCV](https://github.com/opencv/opencv) ![stars](https://badgen.net/github/stars/opencv/opencv?color=yellow&label=stars)
- [#31292](https://github.com/opencv/opencv/pull/31292): Fixed a null-pointer crash in `cv::parallel_for_` on new threads in `ENABLE_INSTRUMENTATION` builds.
- [#31293](https://github.com/opencv/opencv/pull/31293): Parallel `connectedComponents` no longer crashes on images over `INT_MAX` pixels; label math is now 64-bit.

### [rtk](https://github.com/rtk-ai/rtk) ![stars](https://badgen.net/github/stars/rtk-ai/rtk?color=yellow&label=stars)
- [#3560](https://github.com/rtk-ai/rtk/pull/3560): Narrowed over-broad spring-boot, liquibase and ssh filter regexes that mangled unrelated commands.
- [#3344](https://github.com/rtk-ai/rtk/pull/3344): `rtk gain` no longer counts parse failures as savings, and `playwright`/`vitest` keep stderr-only output.

### [Unsloth](https://github.com/unslothai/unsloth) ![stars](https://badgen.net/github/stars/unslothai/unsloth?color=yellow&label=stars)
- [#20433](https://github.com/unslothai/unsloth/pull/20433): Studio's composer preview now renders LaTeX math like assistant replies.
- Fixed [#20434](https://github.com/unslothai/unsloth/pull/20434): pressing the amber `Update` tag on an outdated GGUF quant in the Studio model picker's Discover tab loaded the old model instead of updating it, because `updateFor` required `row.gguf`, which Discover rows do not have; Discover GGUF quants now open the "Update cached model?" confirm and get an Update menu.

### [Last30Days Skill](https://github.com/mvanhorn/last30days-skill) ![stars](https://badgen.net/github/stars/mvanhorn/last30days-skill?color=yellow&label=stars)
- [#1009](https://github.com/mvanhorn/last30days-skill/pull/1009): YouTube search falls back to ScrapeCreators when results are thin and marks degraded lanes partial; shipped in [#1248](https://github.com/mvanhorn/last30days-skill/pull/1248).
- [#911](https://github.com/mvanhorn/last30days-skill/pull/911): Fixed Windows setup silently failing to auto-install `npx`.
- [#912](https://github.com/mvanhorn/last30days-skill/pull/912): Fixed four bugs: rejected `--web-backend=keyless`, empty arXiv results, unclickable source links and blocked Truth Social requests.
- [#955](https://github.com/mvanhorn/last30days-skill/pull/955): GitHub topic searches no longer return zero results when the date filter clashes with query filters.
- [#1083](https://github.com/mvanhorn/last30days-skill/pull/1083): Reddit enrichment no longer skips high-comment threads.
- [#1072](https://github.com/mvanhorn/last30days-skill/pull/1072): The X-search subprocess now gets an env-var allowlist instead of every secret on the machine.
- [#1098](https://github.com/mvanhorn/last30days-skill/pull/1098): Added a live CI status badge to the README in all seven translations.
- [#970](https://github.com/mvanhorn/last30days-skill/pull/970): Strips GitHub qualifiers wrapped in parentheses, quotes or brackets so they stop zeroing out results.
- [#1027](https://github.com/mvanhorn/last30days-skill/pull/1027): X search now reads xurl's current credential layout instead of reporting "not authenticated".
- [#1126](https://github.com/mvanhorn/last30days-skill/pull/1126): Blank Claude Desktop API-key placeholders are no longer treated as valid credentials.
- [#1253](https://github.com/mvanhorn/last30days-skill/pull/1253): Instagram keyword search recovers Google-indexed reels when the primary endpoint returns nothing or 404.

### [CPython](https://github.com/python/cpython) ![stars](https://badgen.net/github/stars/python/cpython?color=yellow&label=stars)
- [#155862](https://github.com/python/cpython/pull/155862): `Flag` subclasses with a mixin now keep the mixin's own `|`/`&`/`^` operator overrides.

### [tesseract-ocr](https://github.com/tesseract-ocr/tesseract) ![stars](https://badgen.net/github/stars/tesseract-ocr/tesseract?color=yellow&label=stars)
- [#4609](https://github.com/tesseract-ocr/tesseract/pull/4609): Fixed an out-of-bounds read in `UNICHAR::UTF8ToUTF32` on strings ending in a truncated UTF-8 sequence.

### [voicebox](https://github.com/jamiepine/voicebox) ![stars](https://badgen.net/github/stars/jamiepine/voicebox?color=yellow&label=stars)
- [#1417](https://github.com/jamiepine/voicebox/pull/1417): Restored OmniVoice's RoPE settings on transformers 4.57.x, fixing long-audio voice cloning; landed as [4610bf4](https://github.com/jamiepine/voicebox/commit/4610bf4d36e5cfdc655358b238fc4bb51dfe549e).

### [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) ![stars](https://badgen.net/github/stars/ChromeDevTools/chrome-devtools-mcp?color=yellow&label=stars)
- [#3085](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3085): Slim-mode `evaluate` failures now return as errors (`isError: true`) instead of looking successful.

### [MemPalace](https://github.com/MemPalace/mempalace) ![stars](https://badgen.net/github/stars/MemPalace/mempalace?color=yellow&label=stars)
- [#2342](https://github.com/MemPalace/mempalace/pull/2342): Aligned the pre-commit Ruff version with `pyproject.toml` and CI so local and CI checks agree.

### [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) ![stars](https://badgen.net/github/stars/router-for-me/CLIProxyAPI?color=yellow&label=stars)
- [#6315](https://github.com/router-for-me/CLIProxyAPI/pull/6315): Antigravity OAuth now requests the `aicode` scope, so Gemini 3.5 transcription is authorized.

### [multica](https://github.com/multica-ai/multica) ![stars](https://badgen.net/github/stars/multica-ai/multica?color=yellow&label=stars)
- [#12131](https://github.com/multica-ai/multica/pull/12131): Worktree tasks queued behind an `in_place` run no longer time out after 5 minutes.

### [3x-ui](https://github.com/MHSanaei/3x-ui) ![stars](https://badgen.net/github/stars/MHSanaei/3x-ui?color=yellow&label=stars)
- [#7414](https://github.com/MHSanaei/3x-ui/pull/7414): Depleting a client on a node now restarts Xray once instead of twice; shipped in [#7428](https://github.com/MHSanaei/3x-ui/pull/7428).

### [LocalAI](https://github.com/mudler/LocalAI) ![stars](https://badgen.net/github/stars/mudler/LocalAI?color=yellow&label=stars)
- [#11652](https://github.com/mudler/LocalAI/pull/11652): The whisper backend now binds to the port LocalAI assigns instead of a hardcoded default.

### [Slidev](https://github.com/slidevjs/slidev) ![stars](https://badgen.net/github/stars/slidevjs/slidev?color=yellow&label=stars)
- [#2714](https://github.com/slidevjs/slidev/pull/2714): Custom directives in `setup/main.ts` now resolve on a cold dev-server start with Vite 8.

### [OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) ![stars](https://badgen.net/github/stars/THU-MAIC/OpenMAIC?color=yellow&label=stars)
- [#1144](https://github.com/THU-MAIC/OpenMAIC/pull/1144): Added "Download Script" to export classroom narration as Markdown or `.docx`, in all 12 languages.
- [#1621](https://github.com/THU-MAIC/OpenMAIC/pull/1621): Shared one narration walk between script and speaker-notes exports for consistent speech text.

### [open-notebook](https://github.com/lfnovo/open-notebook) ![stars](https://badgen.net/github/stars/lfnovo/open-notebook?color=yellow&label=stars)
- [#1360](https://github.com/lfnovo/open-notebook/pull/1360): Stored provider API keys now use versioned PBKDF2-HMAC-SHA256, with legacy values still readable and migratable.

### [github-chinese](https://github.com/maboloshi/github-chinese) ![stars](https://badgen.net/github/stars/maboloshi/github-chinese?color=yellow&label=stars)
- [#806](https://github.com/maboloshi/github-chinese/pull/806): Added Simplified and Traditional Chinese feature-request templates.
- [#805](https://github.com/maboloshi/github-chinese/pull/805): Removed a leftover "on" after translating time elements.

### [Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) ![stars](https://badgen.net/github/stars/Anil-matcha/Open-Generative-AI?color=yellow&label=stars)
- [#338](https://github.com/Anil-matcha/Open-Generative-AI/pull/338): The Video Studio model picker now shows provider logos instead of initials.

### [Recordly](https://github.com/webadderallorg/Recordly) ![stars](https://badgen.net/github/stars/webadderallorg/Recordly?color=yellow&label=stars)
- [#1127](https://github.com/webadderallorg/Recordly/pull/1127): Mic and system-audio companion files now route to their own tracks instead of the mixed track.
- [#1003](https://github.com/webadderallorg/Recordly/pull/1003): Cancelling a recording now releases the mic, fixing silent audio on the next recording.

### [Buzz](https://github.com/block/buzz) ![stars](https://badgen.net/github/stars/block/buzz?color=yellow&label=stars)
- [#4500](https://github.com/block/buzz/pull/4500): Updated agent-pack import docs to match the real flow instead of a removed button.

### [laya](https://github.com/NandhaKishorM/laya) ![stars](https://badgen.net/github/stars/NandhaKishorM/laya?color=yellow&label=stars)
- [#656](https://github.com/NandhaKishorM/laya/pull/656): Added `LAYA_ROOT_PATH` so the FastAPI server works behind a reverse proxy URL prefix.

### [gbrain](https://github.com/garrytan/gbrain) ![stars](https://badgen.net/github/stars/garrytan/gbrain?color=yellow&label=stars)
- [#11126](https://github.com/garrytan/gbrain/pull/11126): `gbrain doctor` now warns once model-picker spend hits the daily cap; shipped in [#11130](https://github.com/garrytan/gbrain/pull/11130).

### [floci](https://github.com/floci-io/floci) ![stars](https://badgen.net/github/stars/floci-io/floci?color=yellow&label=stars)
- [#5448](https://github.com/floci-io/floci/pull/5448): Cognito user-pool responses now include configured prefix and custom domain names.
- [#5450](https://github.com/floci-io/floci/pull/5450): Imported API Gateway methods with API-key security now require `x-api-key`.

### [DeepAgents](https://github.com/langchain-ai/deepagents) ![stars](https://badgen.net/github/stars/langchain-ai/deepagents?color=yellow&label=stars)
- [#5747](https://github.com/langchain-ai/deepagents/pull/5747): `edit_file` with an empty search string now errors instead of corrupting the file.

### [OpenMausBot](https://github.com/milind-soni/OpenMausBot) ![stars](https://badgen.net/github/stars/milind-soni/OpenMausBot?color=yellow&label=stars)
- [#2633](https://github.com/milind-soni/OpenMausBot/pull/2633): Reduced glass pop-up flicker on Windows.
- [#230](https://github.com/milind-soni/OpenMausBot/pull/230): Permission requests with a duplicate ID are now rejected instead of overwriting the first.
- [#234](https://github.com/milind-soni/OpenMausBot/pull/234): Fixed Windows test failures caused by tests sharing a truncated pipe identifier.

### [AgentMemory](https://github.com/rohitg00/agentmemory) ![stars](https://badgen.net/github/stars/rohitg00/agentmemory?color=yellow&label=stars)
- [#1132](https://github.com/rohitg00/agentmemory/pull/1132): Memory deletes no longer falsely report success, and saved lessons can now be deleted.
- [#1522](https://github.com/rohitg00/agentmemory/pull/1522): Routine logs go to stderr during MCP stdio sessions to keep JSON-RPC output clean.
- [#1523](https://github.com/rohitg00/agentmemory/pull/1523): Reflection results now report whether graph or Jaccard clustering was used.
- [#1524](https://github.com/rohitg00/agentmemory/pull/1524): The Actions viewer loads every page, and deep links fetch actions by ID.

### [Actual Budget](https://github.com/actualbudget/actual) ![stars](https://badgen.net/github/stars/actualbudget/actual?color=yellow&label=stars)
- [#8719](https://github.com/actualbudget/actual/pull/8719): Merging payees no longer duplicates them in "one of" rule conditions, which could drop the payee from the rule.
- [#9173](https://github.com/actualbudget/actual/pull/9173): Unrelated edits to a recurring schedule no longer bring back a skipped next date.

### [opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf) ![stars](https://badgen.net/github/stars/opendataloader-project/opendataloader-pdf?color=yellow&label=stars)
- [#710](https://github.com/opendataloader-project/opendataloader-pdf/pull/710): Made the hybrid backend's page batch size configurable via `--hybrid-chunk-size`.
- [#771](https://github.com/opendataloader-project/opendataloader-pdf/pull/771): JSON output no longer keeps NUL characters from unmapped `<0000>` ToUnicode entries.
- [#683](https://github.com/opendataloader-project/opendataloader-pdf/pull/683): Fixed the hybrid backend crashing on Korean-locale Windows by running it in Python UTF-8 mode.

### [mastra-ai/mastra](https://github.com/mastra-ai/mastra) ![stars](https://badgen.net/github/stars/mastra-ai/mastra?color=yellow&label=stars)
- [#24239](https://github.com/mastra-ai/mastra/pull/24239): Fixed `Turn already ended` crashes in multi-step loops with Observational Memory.

### [planning-with-files](https://github.com/OthmanAdi/planning-with-files) ![stars](https://badgen.net/github/stars/OthmanAdi/planning-with-files?color=yellow&label=stars)
- [#216](https://github.com/OthmanAdi/planning-with-files/pull/216): Audited and found five duplicate language skills that had drifted out of sync.
- [#291](https://github.com/OthmanAdi/planning-with-files/pull/291): Updated Cursor hooks to the current event schema so plan context reaches Cursor again.

### [Compound Engineering Plugin](https://github.com/EveryInc/compound-engineering-plugin) ![stars](https://badgen.net/github/stars/EveryInc/compound-engineering-plugin?color=yellow&label=stars)
- [#1848](https://github.com/EveryInc/compound-engineering-plugin/pull/1848): Clarified which project assets code review Stage 4 should read.
- [#1849](https://github.com/EveryInc/compound-engineering-plugin/pull/1849): The commit workflow now follows the project's own commit conventions.
- [#1292](https://github.com/EveryInc/compound-engineering-plugin/pull/1292): Background workers on Windows now use Git Bash instead of silently launching WSL bash.
- [#1291](https://github.com/EveryInc/compound-engineering-plugin/pull/1291): Renamed `mode:headless` to `mode:non-interactive`, keeping the old name working for now.
- [#1733](https://github.com/EveryInc/compound-engineering-plugin/pull/1733): Completed reviews no longer report adversarial coverage with the same phrase as skipped ones.
- [#2111](https://github.com/EveryInc/compound-engineering-plugin/pull/2111): The docs site "Read more" list now links the maintained guides instead of an outdated one.

### [pascalorg/editor](https://github.com/pascalorg/editor) ![stars](https://badgen.net/github/stars/pascalorg/editor?color=yellow&label=stars)
- [#636](https://github.com/pascalorg/editor/pull/636): Exported `exportFloorplanPdf` so host apps can build their own floorplan export UI.

### [CodexBar](https://github.com/steipete/CodexBar) ![stars](https://badgen.net/github/stars/steipete/CodexBar?color=yellow&label=stars)
- [#3438](https://github.com/steipete/CodexBar/pull/3438): China-region Moonshot balances now show in CNY instead of USD.

### [apify-mcp-server](https://github.com/apify/apify-mcp-server) ![stars](https://badgen.net/github/stars/apify/apify-mcp-server?color=yellow&label=stars)
- [#1315](https://github.com/apify/apify-mcp-server/pull/1315): Local conformance tests no longer print `APIFY_TOKEN` in plain text.

### [opencodex](https://github.com/lidge-jun/opencodex) ![stars](https://badgen.net/github/stars/lidge-jun/opencodex?color=yellow&label=stars)
- [#9376](https://github.com/lidge-jun/opencodex/pull/9376): Fixed `ocx resolve` failing Windows cold starts with `liveness_unknown`; shipped in [#9400](https://github.com/lidge-jun/opencodex/pull/9400).

### [qm](https://github.com/yc-software/qm) ![stars](https://badgen.net/github/stars/yc-software/qm?color=yellow&label=stars)
- [#149](https://github.com/yc-software/qm/pull/149): A brief database hiccup while waiting on a job now times out safely instead of crashing.

### [semantica](https://github.com/semantica-agi/semantica) ![stars](https://badgen.net/github/stars/semantica-agi/semantica?color=yellow&label=stars)
- [#1595](https://github.com/semantica-agi/semantica/pull/1595): Added an optional Looker connector with SSRF hardening on the SDK session.

### [kiss-translator](https://github.com/fishjar/kiss-translator) ![stars](https://badgen.net/github/stars/fishjar/kiss-translator?color=yellow&label=stars)
- [#1167](https://github.com/fishjar/kiss-translator/pull/1167): Translating nearby text no longer zeroes out unloaded inline images.

### [ebiten](https://github.com/hajimehoshi/ebiten) ![stars](https://badgen.net/github/stars/hajimehoshi/ebiten?color=yellow&label=stars)
- [#3921](https://github.com/hajimehoshi/ebiten/pull/3921): Fixed `RestoreWindow` when the window has finite size limits.

### [trino](https://github.com/trinodb/trino) ![stars](https://badgen.net/github/stars/trinodb/trino?color=yellow&label=stars)
- [#31540](https://github.com/trinodb/trino/pull/31540): Iceberg ORC metrics now honor the output schema and sort order, and required columns keep null counts.

### [Unciv](https://github.com/yairm210/Unciv) ![stars](https://badgen.net/github/stars/yairm210/Unciv?color=yellow&label=stars)
- [#15756](https://github.com/yairm210/Unciv/pull/15756): Promotion battle modifiers now appear in ruleset order in the battle preview.

### [pypdf](https://github.com/py-pdf/pypdf) ![stars](https://badgen.net/github/stars/py-pdf/pypdf?color=yellow&label=stars)
- [#3998](https://github.com/py-pdf/pypdf/pull/3998): Outline items created with `is_open=False` now actually show collapsed.

### [Doctrine ORM](https://github.com/doctrine/orm) ![stars](https://badgen.net/github/stars/doctrine/orm?color=yellow&label=stars)
- [#12677](https://github.com/doctrine/orm/pull/12677): Result aliases now follow each DBAL platform's unquoted identifier folding.

### [filebrowser](https://github.com/gtsteffaniak/filebrowser) ![stars](https://badgen.net/github/stars/gtsteffaniak/filebrowser?color=yellow&label=stars)
- [#3125](https://github.com/gtsteffaniak/filebrowser/pull/3125): New admins keep the source root under `createUserDir` instead of a personal folder.

### [teslamate](https://github.com/teslamate-org/teslamate) ![stars](https://badgen.net/github/stars/teslamate-org/teslamate?color=yellow&label=stars)
- [#5866](https://github.com/teslamate-org/teslamate/pull/5866): Grafana dashboards now hide meaningless charger voltage and current during DC fast charging.

### [plano](https://github.com/katanemo/plano) ![stars](https://badgen.net/github/stars/katanemo/plano?color=yellow&label=stars)
- [#1018](https://github.com/katanemo/plano/pull/1018): Fixed a divide-by-zero crash in the LLM gateway on fast, short streaming responses.

### [loopx](https://github.com/loopx-project/loopx) ![stars](https://badgen.net/github/stars/loopx-project/loopx?color=yellow&label=stars)
- [#2801](https://github.com/huangruiteng/loopx/pull/2801): Repeated `/loopx` calls now keep the conversation's agent instead of picking a random one.

### [FluxDown](https://github.com/zerx-lab/FluxDown) ![stars](https://badgen.net/github/stars/zerx-lab/FluxDown?color=yellow&label=stars)
- [#849](https://github.com/zerx-lab/FluxDown/pull/849): Pointed feedback docs and templates to the website instead of a nonexistent in-app button.

### [chat-on-steroids](https://github.com/totec448-spec/chat-on-steroids) ![stars](https://badgen.net/github/stars/totec448-spec/chat-on-steroids?color=yellow&label=stars)
- [#1555](https://github.com/totec448-spec/chat-on-steroids/pull/1555): Added inline `/` Skill and `@` file pickers to the composer.

### [Cloudflare Docs](https://github.com/cloudflare/cloudflare-docs) ![stars](https://badgen.net/github/stars/cloudflare/cloudflare-docs?color=yellow&label=stars)
- [#33406](https://github.com/cloudflare/cloudflare-docs/pull/33406): Removed three models wrongly listed as supporting Workers AI JSON Mode.
- [#33408](https://github.com/cloudflare/cloudflare-docs/pull/33408): Fixed broken syntax highlighting in R2 Sippy command examples.

### [CLI Printing Press](https://github.com/mvanhorn/cli-printing-press) ![stars](https://badgen.net/github/stars/mvanhorn/cli-printing-press?color=yellow&label=stars)
- [#4990](https://github.com/mvanhorn/cli-printing-press/pull/4990): Failed dogfood runs now record a hold and archive manuscripts instead of rejecting the handoff.
- [#4049](https://github.com/mvanhorn/cli-printing-press/pull/4049): Added a check that catches unrewritten module paths in packaged CLIs.
- [#3855](https://github.com/mvanhorn/cli-printing-press/pull/3855): Fixed Windows credential tests by locking sandbox folders to owner-only.
- [#3856](https://github.com/mvanhorn/cli-printing-press/pull/3856): Windows test failures now show the correct folder path.
- [#3857](https://github.com/mvanhorn/cli-printing-press/pull/3857): Generated export/sync tools no longer report success when saving fails.
- [#1890](https://github.com/mvanhorn/printing-press-library/pull/1890): Google Search Console sitemap commands now work with absolute-URL feedpaths.
- [#1893](https://github.com/mvanhorn/printing-press-library/pull/1893): Movie Goat offline search now returns results and handles FTS5-syntax queries.
- [#4829](https://github.com/mvanhorn/cli-printing-press/pull/4829): Dogfood no longer warns about sync for CLIs that have no sync command.

### [cherry-markdown](https://github.com/Tencent/cherry-markdown) ![stars](https://badgen.net/github/stars/Tencent/cherry-markdown?color=yellow&label=stars)
- [#1901](https://github.com/Tencent/cherry-markdown/pull/1901): Heading levels now apply consistently to every line of a multiline selection.

### [cliamp](https://github.com/bjarneo/cliamp) ![stars](https://badgen.net/github/stars/bjarneo/cliamp?color=yellow&label=stars)
- [#621](https://github.com/bjarneo/cliamp/pull/621): `Alt+E` now cycles EQ presets backward.
- [#620](https://github.com/bjarneo/cliamp/pull/620): Windows build docs now state that CGO and MSYS2 MinGW64 are always required.

### [quickjs-ng](https://github.com/quickjs-ng/quickjs) ![stars](https://badgen.net/github/stars/quickjs-ng/quickjs?color=yellow&label=stars)
- [#1657](https://github.com/quickjs-ng/quickjs/pull/1657): Fixed `quickjs.c` failing to compile on GCC 14+ for ESP32 targets.

### [shelfmark](https://github.com/calibrain/shelfmark) ![stars](https://badgen.net/github/stars/calibrain/shelfmark?color=yellow&label=stars)
- [#1454](https://github.com/calibrain/shelfmark/pull/1454): Z-Library-only setups now get a clear message that Anna's Archive is required for search.

### [wanderer](https://github.com/open-wanderer/wanderer) ![stars](https://badgen.net/github/stars/open-wanderer/wanderer?color=yellow&label=stars)
- [#1384](https://github.com/open-wanderer/wanderer/pull/1384): Notifications no longer disappear from October through February.

### [WordPress-iOS](https://github.com/wordpress-mobile/WordPress-iOS) ![stars](https://badgen.net/github/stars/wordpress-mobile/WordPress-iOS?color=yellow&label=stars)
- [#26137](https://github.com/wordpress-mobile/WordPress-iOS/pull/26137): Clearing the Store Sandbox secret now clears the WebKit cookie, so checkout hits the right store.

### [tuicr](https://github.com/agavra/tuicr) ![stars](https://badgen.net/github/stars/agavra/tuicr?color=yellow&label=stars)
- [#768](https://github.com/agavra/tuicr/pull/768): Symlinked local themes now find their `.tmTheme`, with a fallback to bundled highlighting.

### [unitycatalog](https://github.com/unitycatalog/unitycatalog) ![stars](https://badgen.net/github/stars/unitycatalog/unitycatalog?color=yellow&label=stars)
- [#1996](https://github.com/unitycatalog/unitycatalog/pull/1996): Builds no longer resolve from `~/.m2` by default; Maven local is opt-in via `USE_MAVEN_LOCAL=true`.

### [tslearn](https://github.com/tslearn-team/tslearn) ![stars](https://badgen.net/github/stars/tslearn-team/tslearn?color=yellow&label=stars)
- [#703](https://github.com/tslearn-team/tslearn/pull/703): Added `silhouette_samples()` for per-series silhouette scores with DTW and soft-DTW.

### [spliit](https://github.com/spliit-app/spliit) ![stars](https://badgen.net/github/stars/spliit-app/spliit?color=yellow&label=stars)
- [#635](https://github.com/spliit-app/spliit/pull/635): Expenses dated the 1st no longer group under "Last month" for users west of UTC.

### [rueidis](https://github.com/redis/rueidis) ![stars](https://badgen.net/github/stars/redis/rueidis?color=yellow&label=stars) 
- [#1023](https://github.com/redis/rueidis/pull/1023): `rueidiscompatmock` now supports mocking `Cache(ttl)` calls instead of panicking.

### [maps](https://github.com/rnmapbox/maps) ![stars](https://badgen.net/github/stars/rnmapbox/maps?color=yellow&label=stars)
- [#4366](https://github.com/rnmapbox/maps/pull/4366): Long-pressing a marker on iOS no longer also fires the map's `onLongPress`.

### [openstreetmap-website](https://github.com/openstreetmap/openstreetmap-website) ![stars](https://badgen.net/github/stars/openstreetmap/openstreetmap-website?color=yellow&label=stars)
- [#7297](https://github.com/openstreetmap/openstreetmap-website/pull/7297): Future-tense block-expiry text now uses the app's translations.

### [trzsz-ssh](https://github.com/trzsz/trzsz-ssh) ![stars](https://badgen.net/github/stars/trzsz/trzsz-ssh?color=yellow&label=stars)
- [#288](https://github.com/trzsz/trzsz-ssh/pull/288): Added support for `@` in SSH usernames.

### [Xed-Editor](https://github.com/Xed-Editor/Xed-Editor) ![stars](https://badgen.net/github/stars/Xed-Editor/Xed-Editor?color=yellow&label=stars)
- [#1708](https://github.com/Xed-Editor/Xed-Editor/pull/1708): The universal runner now handles script paths that contain spaces.

### [Universal-G-Code-Sender](https://github.com/winder/Universal-G-Code-Sender) ![stars](https://badgen.net/github/stars/winder/Universal-G-Code-Sender?color=yellow&label=stars)
- [#3219](https://github.com/winder/Universal-G-Code-Sender/pull/3219): The calibration wizard now converts inch-reported GRBL positions to millimeters.

### [TorrentSearch](https://github.com/prajwalch/TorrentSearch) ![stars](https://badgen.net/github/stars/prajwalch/TorrentSearch?color=yellow&label=stars)
- [#119](https://github.com/prajwalch/TorrentSearch/pull/119): Removed the shut-down Mullvad DoH provider, falling back to the OS default for existing users.

### [termusic](https://github.com/tramhao/termusic) ![stars](https://badgen.net/github/stars/tramhao/termusic?color=yellow&label=stars)
- [#795](https://github.com/tramhao/termusic/pull/795): Long artist and track names no longer overrun the Lyrics panel title.

### [Printing Press Library](https://github.com/mvanhorn/printing-press-library) ![stars](https://badgen.net/github/stars/mvanhorn/printing-press-library?color=yellow&label=stars)
- [Screener](https://github.com/mvanhorn/printing-press-library/pull/1715): Indian stock screening, fundamentals and market pulse, with company compare and insider-flow tracking.
- [Pinecone](https://github.com/mvanhorn/printing-press-library/pull/1710): Full Pinecone API, plus local sync, snapshot history and text-first search.
- [Browserbase](https://github.com/mvanhorn/printing-press-library/pull/1711): Full Browserbase API, plus session lifecycle control, local history and usage analytics.
- [Algolia](https://github.com/mvanhorn/printing-press-library/pull/1712): Indices, records, rules, synonyms and keys from the terminal, with a local mirror and relevance regression checks.
- [Sarvam](https://github.com/mvanhorn/printing-press-library/pull/1718): Chat, speech, translation and document intelligence across 22+ Indian languages, with offline search.
- [Exa](https://github.com/mvanhorn/printing-press-library/pull/1682): Exa search, contents and cited answers across 58 endpoints, with spend tracking and monitor diffing.
- [Weaviate](https://github.com/mvanhorn/printing-press-library/tree/main/cli-skills): Vector database CLI for get, store, shard and search operations.
- [Parallel](https://github.com/mvanhorn/printing-press-library/tree/main/cli-skills): Web research with a local SQLite memory.
- [v0](https://github.com/mvanhorn/printing-press-library/pull/1657): Generate and stream app builds, sync history offline and track AI credit spend.
- [NotebookLM](https://github.com/mvanhorn/printing-press-library/pull/1562): Manage notebooks, chat with sources, generate Studio artifacts and search offline.
- [iHatePDF](https://github.com/mvanhorn/printing-press-library/pull/1785): Local-first PDF tools (merge, split, encrypt, extract, privacy scan) with an offline catalog, no uploads.
- [is-agentic](https://github.com/mvanhorn/printing-press-library/pull/1810): Turns Is Agentic readiness reports into scriptable evidence, with audit history, diffing and CI gates.
- [QuickCommerce](https://github.com/mvanhorn/printing-press-library/pull/1835): Compares Indian quick-commerce prices, stock and delivery ETAs, with local price history.
- [Keenable](https://github.com/mvanhorn/printing-press-library/pull/1832): Reproducible cited web research with immutable snapshots, run replay and offline search.
- [AgentMail](https://github.com/mvanhorn/printing-press-library/pull/1834): AgentMail with local memory, pre-send risk checks and cross-inbox triage.
- [Flighty](https://github.com/mvanhorn/printing-press-library/pull/1847): Live airport data from Flighty's public map, with rankings, route comparisons and change diffs.
- [RapidAPI](https://github.com/mvanhorn/printing-press-library/pull/1850): Full CLI for the RapidAPI Hub: search, collections, subscriptions and offline export.
- [mcpmarket](https://github.com/mvanhorn/printing-press-library/pull/1843): CLI for the MCP Market catalog, with trending deltas, snapshot diffs and historical leaderboards.
- [Groq](https://github.com/mvanhorn/printing-press-library/pull/1854): Groq Cloud inference CLI with a cost and rate-limit ledger and multi-model comparison.
- [MyAnimeList](https://github.com/mvanhorn/printing-press-library/pull/1976): Every public MyAnimeList surface in one binary, plus offline score, drift and franchise analytics.
- [Swiggy](https://github.com/mvanhorn/printing-press-library/pull/1994): CLI for Swiggy's Food, Instamart and Dineout MCP API, with spend history and safe order retries.
- [Philonet](https://github.com/mvanhorn/printing-press-library/pull/2112): Unofficial Philonet CLI for reading streaks, friends' thoughts and a local read-later queue.
- [InvestorPaisa](https://github.com/mvanhorn/printing-press-library/pull/2333): Nifty 200 CLI for screening stocks, tracking movers and breadth, and local price history.
- [Delhivery Maps](https://github.com/mvanhorn/printing-press-library/pull/2402): India geocoding, address validation, routing and tolls, plus bulk address cleaning and trip quotes.

### [sleek](https://github.com/ransome1/sleek) ![stars](https://badgen.net/github/stars/ransome1/sleek?color=yellow&label=stars)
- [#924](https://github.com/ransome1/sleek/pull/924): Markdown-linked projects and contexts now show their label instead of raw `[label](url)` text.

### [PriceBuddy](https://github.com/jez500/pricebuddy) ![stars](https://badgen.net/github/stars/jez500/pricebuddy?color=yellow&label=stars)
- [#215](https://github.com/jez500/pricebuddy/pull/215): The dashboard's Potential savings stat now uses the configured currency and locale.

### [backpass](https://github.com/kunchenguid/backpass) ![stars](https://badgen.net/github/stars/kunchenguid/backpass?color=yellow&label=stars)
- [#216](https://github.com/kunchenguid/backpass/pull/216): Quick Start now documents the review UI's `lavish-axi` requirement and the `--no-ui` option.
- [#217](https://github.com/kunchenguid/backpass/pull/217): A `CLAUDE.md` symlink to `AGENTS.md` no longer triggers a false separate-memory warning.

### [Nessie](https://github.com/projectnessie/nessie) ![stars](https://badgen.net/github/stars/projectnessie/nessie?color=yellow&label=stars)
- [#13129](https://github.com/projectnessie/nessie/pull/13129): Merge and transplant requests now use the documented flag names, keeping old `is`-prefixed aliases.

### [grpc](https://github.com/elixir-grpc/grpc) ![stars](https://badgen.net/github/stars/elixir-grpc/grpc?color=yellow&label=stars)
- [#601](https://github.com/elixir-grpc/grpc/pull/601): Graceful Mint shutdown now starts one reconnect retry chain instead of two.

### [split-pro](https://github.com/oss-apps/split-pro) ![stars](https://badgen.net/github/stars/oss-apps/split-pro?color=yellow&label=stars)
- [#752](https://github.com/oss-apps/split-pro/pull/752): Invite-email failures now show a clear error instead of looking successful.

### [maki](https://github.com/tontinton/maki) ![stars](https://badgen.net/github/stars/tontinton/maki?color=yellow&label=stars)
- [#1265](https://github.com/tontinton/maki/pull/1265): `maki auth login` now opens Mistral's current Vibe Code page instead of the outdated Codestral one.

### [reticle](https://github.com/reticlehq/reticle) ![stars](https://badgen.net/github/stars/reticlehq/reticle?color=yellow&label=stars)
- [#1330](https://github.com/reticlehq/reticle/pull/1330): Corrected `reticle_lease` docs to use valid `seedStorage` keys.
- [#1332](https://github.com/reticlehq/reticle/pull/1332): Added `reticle_lease` guidance to the browser-launch failure message.
- [#746](https://github.com/reticlehq/reticle/pull/746): Missing OS libraries (e.g. `libnspr4.so`) are no longer misreported as "Chromium is not installed".
- [#743](https://github.com/reticlehq/reticle/pull/743): `reticle init` no longer reports a failed install on re-runs and gives the right pnpm hint.
- [#744](https://github.com/reticlehq/reticle/pull/744): Flow files now error on unknown `expect` keys instead of silently passing.

### [sdns](https://github.com/semihalev/sdns) ![stars](https://badgen.net/github/stars/semihalev/sdns?color=yellow&label=stars)
- [#711](https://github.com/semihalev/sdns/pull/711): sdns now warns when cache settings could exceed the memory budget.

### [Container-Compose](https://github.com/Mcrich23/Container-Compose) ![stars](https://badgen.net/github/stars/Mcrich23/Container-Compose?color=yellow&label=stars)
- [#164](https://github.com/Mcrich23/Container-Compose/pull/164): Relative bind-mount paths now resolve from the Compose file, not the working directory.

### [cve-lite-cli](https://github.com/OWASP/cve-lite-cli) ![stars](https://badgen.net/github/stars/OWASP/cve-lite-cli?color=yellow&label=stars)
- [#1084](https://github.com/OWASP/cve-lite-cli/pull/1084): Pre-releases now rank below their stable release, so vulnerable pre-release installs are flagged.

### [sympozium](https://github.com/sympozium-ai/sympozium) ![stars](https://badgen.net/github/stars/sympozium-ai/sympozium?color=yellow&label=stars)
- [#670](https://github.com/sympozium-ai/sympozium/pull/670): Added a guide for running the AWS MCP server with IAM Roles Anywhere.

### [Nextcloud Documentation](https://github.com/nextcloud/documentation) ![stars](https://badgen.net/github/stars/nextcloud/documentation?color=yellow&label=stars)
- [#15422](https://github.com/nextcloud/documentation/pull/15422): Corrected the WebDAV auto-create-folders header name to `X-NC-WebDAV-Auto-Mkcol`.

### [xdsl](https://github.com/xdslproject/xdsl) ![stars](https://badgen.net/github/stars/xdslproject/xdsl?color=yellow&label=stars)
- [#6560](https://github.com/xdslproject/xdsl/pull/6560): IRDL verification now rejects invalid variadic segment sizes with clear diagnostics.

### [fud-ai](https://github.com/apoorvdarshan/fud-ai) ![stars](https://badgen.net/github/stars/apoorvdarshan/fud-ai?color=yellow&label=stars)
- [#531](https://github.com/apoorvdarshan/fud-ai/pull/531): Progressive-meal thumbnails now show and open the final capture.

### [phonopy](https://github.com/phonopy/phonopy) ![stars](https://badgen.net/github/stars/phonopy/phonopy?color=yellow&label=stars)
- [#1055](https://github.com/phonopy/phonopy/pull/1055): Documented the irreducible-representation limitation for magnetic space groups.

### [mcpproxy-go](https://github.com/smart-mcp-proxy/mcpproxy-go) ![stars](https://badgen.net/github/stars/smart-mcp-proxy/mcpproxy-go?color=yellow&label=stars)
- [#1627](https://github.com/smart-mcp-proxy/mcpproxy-go/pull/1627): Removing a server with over 1,000 tools now deletes all of its indexed tools.

### [filament](https://github.com/galaxy-io/filament) ![stars](https://badgen.net/github/stars/galaxy-io/filament?color=yellow&label=stars)
- [#595](https://github.com/galaxy-io/filament/pull/595): Failed facts are no longer dropped on retry, because they're marked seen only after apply.
- Fixed [#837](https://github.com/galaxy-io/filament/pull/837): a run paused, resumed or canceled through `SignalRun` could be silently reverted to its old status after the call reported success, because the direct status write raced with the tracker saving a run it had loaded earlier; the signals are now published as command facts that the tracker folds in stream order with every other fact.

### [vutuv](https://github.com/wintermeyer/vutuv) ![stars](https://badgen.net/github/stars/wintermeyer/vutuv?color=yellow&label=stars)
- [#2366](https://github.com/wintermeyer/vutuv/pull/2366): Posts referencing the same photo twice now publish instead of erroring.
- [#2367](https://github.com/wintermeyer/vutuv/pull/2367): Media kit pages only offer a PNG download when the PNG actually exists.

### [pychess-variants](https://github.com/pychess/pychess-variants) ![stars](https://badgen.net/github/stars/pychess/pychess-variants?color=yellow&label=stars)
- [#2434](https://github.com/pychess/pychess-variants/pull/2434): "Scroll to your player" now shows only for players who have a standings row.

### [quarkus-tutorial](https://github.com/redhat-developer-demos/quarkus-tutorial) ![stars](https://badgen.net/github/stars/redhat-developer-demos/quarkus-tutorial?color=yellow&label=stars)
- [#184](https://github.com/redhat-developer-demos/quarkus-tutorial/pull/184): Added PowerShell examples to the JWT security tutorial alongside Bash.

### [qatrackplus](https://github.com/qatrackplus/qatrackplus) ![stars](https://badgen.net/github/stars/qatrackplus/qatrackplus?color=yellow&label=stars)
- [#909](https://github.com/qatrackplus/qatrackplus/pull/909): `UTILS.set_comment` now coerces values to strings, fixing JSON serialization errors.

### [Needle](https://github.com/cactus-compute/needle) ![stars](https://badgen.net/github/stars/cactus-compute/needle?color=yellow&label=stars)
- [#98](https://github.com/cactus-compute/needle/pull/98): Setup now prefers `uv` when available, falling back to pip.
- [#123](https://github.com/cactus-compute/needle/pull/123): Numbers with thousands separators (e.g. `$1,200.00`) are no longer rejected as fabricated.
- [#124](https://github.com/cactus-compute/needle/pull/124): Added regression tests and docs for the acceptance suites' pass/fail scoring rule.

### [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) ![stars](https://badgen.net/github/stars/maplibre/maplibre-gl-js?color=yellow&label=stars)
- Fixed [#8422](https://github.com/maplibre/maplibre-gl-js/pull/8422): a zoom-driven `line-pattern` drew as a thin unpatterned line at fractional zooms just above a stop (e.g. `13.1`), because `drawLine` bound sprites only when both crossfade names were in the tile atlas built at its integer zoom; it now reuses `updatePatternPositionsInProgram` as `drawFill` does, with unit and render regression tests.

### [sshuttle](https://github.com/sshuttle/sshuttle) ![stars](https://badgen.net/github/stars/sshuttle/sshuttle?color=yellow&label=stars)
- Fixed [#1366](https://github.com/sshuttle/sshuttle/pull/1366): a short hostname seeded via `--seed-hosts` or `/etc/hosts` could end up pointing at the wrong IP, or flip between IPs across poll cycles, because `hostwatch.found_host()` let every derived FQDN short-name alias overwrite it; it now tracks the source of each entry so exact hostnames and the first FQDN to claim an alias keep it, with regression tests.

### [Camelot](https://github.com/camelot-dev/camelot) ![stars](https://badgen.net/github/stars/camelot-dev/camelot?color=yellow&label=stars)
- Fixed [#919](https://github.com/camelot-dev/camelot/pull/919): `Table.accuracy` could go negative even though it is documented as `[0, 100]`, because a textline matching no column passed `c_idx = -1` into `calculate_assignment_error()`, which indexed the rightmost column and returned errors far above `1.0`; unmatched text now counts as an error of `1.0`, errors and `compute_accuracy()` are clamped, with regression tests.

### [Sockethub](https://github.com/sockethub/sockethub) ![stars](https://badgen.net/github/stars/sockethub/sockethub?color=yellow&label=stars)
- Fixed [#1457](https://github.com/sockethub/sockethub/pull/1457): the service descriptor validation used when code generation is unavailable accepted malformed `webpush` members and arrays where objects are required, because `isServiceDescriptorShape` never checked them; it now requires a plain-object `webpush` with a non-empty `publicKey` and boolean `scheduling`, with a parity test against the Ajv schema.

### [job-ops](https://github.com/DaKheera47/job-ops) ![stars](https://badgen.net/github/stars/DaKheera47/job-ops?color=yellow&label=stars)
- Fixed [#833](https://github.com/DaKheera47/job-ops/pull/833): clicking a Hiring Cafe job or Apply link in JobOps went to `/applyclick/...` on the JobOps host, because relative `apply_url` paths were stored verbatim; they are now resolved against `https://hiringcafe.com/` (non-HTTP(S) schemes rejected, deduplication uses the resolved URL), with regression tests.

