# Photoshop MCP — development history (before 1.0)

The project was developed privately as versions 4.x – 5.6.1. Version **1.0.0** is the first public release and
contains everything below. Kept for reference.


## v5.6.1 — PS Buddy: simpler interface
- Header has just two icons: **Chats** (clock) and **Settings**. Generated images moved into the Chats page as an
  **Images** tab, next to **+ New chat**. A dot on the clock icon shows new images.
- The **+** menu has 4 items: Add an image, Analyze my design, Export layers, Undo the last AI change.
- Settings' first page: AI (Claude / Codex), theme and Memory on/off. Everything else (memory notes, skills, scripts,
  other MCP servers, AI team, models, updates, helper) is under **Advanced**.
- Main / Secondary is only explained under Settings › Advanced › AI team; the chat just says Claude or Codex.
- "PS Buddy learned" is now one short line per note: "Remember? … Yes / No".
- **GitHub:** updates come from `teamaq416-byte/Photoshop-mcp` by default (a release zip, Settings or
  `PSBUDDY_UPDATE_REPO` can point elsewhere). New README with features and descriptions; full details moved to
  `docs/REFERENCE.md`. `tools/Publish-To-GitHub.bat` / `.command` upload the folder and push a release tag.
  `.gitattributes` keeps Windows launchers CRLF and macOS scripts LF.

## v5.6.0 — PS Buddy 1.6: simpler design, Analyze, Memory, Export, Skills
- **New, simpler design:** one header (document name, size, status) with icons for History, Generated assets, New chat
  and Settings; the chat box turns **blue in Ask** and **amber in Do**; a **+** menu holds Attach, Look at the canvas
  first, Analyze, Export, Check layers, Checkpoint and Undo. The Main / Secondary line moved into the AI picker; a bar at
  the top only appears when an AI really needs setup. Approval cards ask in plain words ("Run a custom script?") with
  Allow / Deny / Always. Settings has a short main page and an **Advanced** section.
- **Analyze this screen:** the AI looks at the open document and gives 3-6 suggestion cards (most impactful first), judged
  against current mobile game UI / playable-ad trends and your own saved style. Trends come from a web search (Claude)
  and are cached for a week (`~/.psbuddy/memory/trends.md`). Every card has **Fix it**, which makes that change in Do mode
  (with a snapshot first, so Revert works). Runs only when you press it.
- **Memory:** PS Buddy keeps short notes about how you work, each project (PSD/PSB) and its art style, as plain Markdown in
  `~/.psbuddy/memory/`, and gives them to Claude / Codex with your messages. After a task the AI can suggest notes:
  a **PS Buddy learned** card with Keep / Forget. "remember …" / "yaad rakho …" saves without asking. Settings › Memory
  shows, edits, adds and deletes notes, can forget everything, or switch memory off. This is not model training: the AI
  model is not changed, PS Buddy reminds it.
- **Export layers (PNG + JSON):** new MCP tool `export_layers_png_json` and an Export form in the panel (no AI usage), built
  from your `Export_Groups_PNG_JSON.jsx` and fixed: works on one temporary copy (your PSD's visibility and history are not
  touched), same-named layers no longer overwrite each other, clipped layers are baked into their base layer, adjustment /
  empty / background / hidden layers are skipped and listed, much faster (one copy-merged per item instead of one document
  duplicate per layer), always closes the copy and restores your ruler units. Modes: each layer, each group, or both;
  @1x/@2x/@3x, trim or full canvas, padding, and JSON presets for any engine, Unity (centre-origin, sorting order) or
  playable / web. `jsx/export_layers_png_json.jsx` also runs by itself from File › Scripts › Browse.
- **Skills & tools:** Settings › Skills lists the skills Claude Code (`~/.claude/skills`) and Codex (`~/.codex/skills`)
  load by themselves, with a hint for the ones that need scripts. New options: **Allow scripts & files** (Claude asks you
  on the panel before every command and file write, Do mode only; Codex uses its `workspace-write` sandbox inside the
  project folder) and **Use my other MCP servers** (your Claude Code MCP servers, each call approved on the panel).
- The Export button and AI runs never use Photoshop at the same time; updates wait for a running export.
- **Security:** a panel must now present the panel key the installer writes into the installed panels
  (`~/.psbuddy/panel_key`); other local pages / files that open a WebSocket are refused before anything else is read.
  With "Allow scripts & files", Claude runs with `--permission-mode default` and "ask" rules so your own Claude Code
  allow-rules or bypass mode can't skip the panel; commands, file writes and other MCP tools have no "Always"; empty or
  oversized approval requests are denied. Learned notes are only saved automatically for a clear "remember / yaad rakho"
  request (max 2, never after a web search or file read); web trends are only kept from Analyze, shown in Settings ›
  Memory and passed to the AI as reference data only. Fix it shows the exact change it will make.
- Tests: `test_export_jsx.js` (fake Photoshop DOM), `test_v16_backend.py`, `test_panel_v16.py`; UI tests updated.

## v5.5.0 — PS Buddy 1.5: chat history, automatic updates, easier and faster
- **Chat history:** every conversation is kept (`~/.psbuddy/chats/`). New **History** tab: chats grouped by the open
  document, search (titles and message text), open, rename, pin, delete. Each chat resumes its own Claude / Codex
  session. The old single history is moved in automatically.
- **Automatic updates from GitHub Releases** (`ps_updater.py`): checks a minute after start and every 6 hours, downloads,
  verifies the sha256, installs when PS Buddy is idle (backup first, keeps venv and settings, pip-installs new
  requirements, re-runs the installer, restarts the helper), restores the backup on any error, and can roll back to the
  previous version. Private repos work with a GitHub token saved in Settings.
  Safety: one download at a time, safe unzip (no paths outside the folder, launchers stay executable), a version that
  fails to install (or that you rolled back from) is skipped until you press Check now (no retry loop), Python packages
  are restored from `pip freeze` if an update has to be undone, the new helper must really start or the update is undone,
  and the helper shuts down cleanly even with panels connected.
- **Releasing:** `.github/workflows/release.yml` runs every test and publishes `Photoshop-MCP.zip` + `update.json` when you
  push a tag (`git tag v5.5.1 && git push origin v5.5.1`). `tools/make_release.py` builds the same files locally.
- **Settings page:** Main AI, Claude model (Opus / Sonnet / Haiku), Codex model, start in Ask or Do, theme, automatic
  updates (check now / install now / previous version / repo / private-repo token), helper info and log folder.
- **Welcome** (3 short slides on first start, **?** shows them again), plain-language tooltips and labels.
- **Revert** on every Do reply (a History snapshot is taken before the AI starts), **Try again** on every failed or stopped
  reply, and fix buttons for common errors (sign in, set up AIs, switch AI on usage limits, check the Photoshop connection).
- Markdown **tables**, **light theme** that follows Photoshop (or chosen in Settings), mascot that talks and dozes off.
- **Faster:** streaming text only redraws the reply body (~8 times a second), long chats show the last 60 messages first,
  Photoshop is not polled while the panel is hidden, settings / session saves are batched.
- `photoshop_doctor` now reports the PS Buddy helper, panels and update repo.

## v5.4.2 — PS Buddy 1.2: Team (Main / Secondary) and the Assets tab
- **Team bar** under the PS Buddy header: `Main: Claude ✓ · Secondary: Codex ✓ · linked`. Click it for details: which AI
  works in Photoshop (Main) and which helps (Secondary), installed / signed in (Codex via `codex login status`, Claude
  after its first reply), who makes images, queue counts, Sign in buttons, **Swap**, and "Make … the default everywhere".
- **Fix:** the AI picked in the panel is now really the Main for that run (`PS_COLLAB_MAIN`, read by
  `collaboration_bridge.resolve_roles`), so image generation routes to the right agent even when the saved Collaboration
  setting says otherwise. Claude Desktop / Codex / Claude Code keep their saved setting; the panel never changes it
  unless you press "Make … the default everywhere".
- **Assets tab:** every AI-generated asset from the Collaboration queue, grouped by project (PSD/PSB), the open document's
  project first. Thumbnails, status (making / needs your OK / ready / placed / failed), size, revision, who made it.
  **Place** (into the open document as a named Smart Object: ExtendScript on 2019-2021, batchPlay on 2022+, AI fallback),
  **Use** (attach as reference), **Folder** (show in Explorer / Finder to drag into Photoshop), **Path**, big preview.
  Updates live when new assets arrive. Photoshop panels can't drag files onto the canvas, so Place / Folder do that job.

## v5.4.1 — PS Buddy 1.1: reference images and polish
- **Reference images work reliably:** Claude now gets `--add-dir` for every attached file's folder, so a reference in
  Downloads (or anywhere else than the PSD's folder) can really be opened, and the prompt tells the AI to look at
  every attached image first.
- **Paste a screenshot (Ctrl+V) and drag-and-drop files** onto the panel (Photoshop 2019-2021 / CEP; Photoshop 2022+
  keeps the paperclip because UXP has no image clipboard or OS drag-drop). Pasted / dropped images are saved in
  `~/.psbuddy/attachments`.
- **Thumbnails** of attachments in the composer and in the chat; click any thumbnail (also "what the AI saw") for a big
  preview. Thumbnails survive restarts.
- **Reference actions** appear when an image is attached: Match this style, Recreate as layers, Place as Smart Object,
  Compare with my PSD. Text typed in the box is added to the action.
- **Steps in plain words** ("Reading layers", "Adding text" ...) and folded into "12 steps · 18s" when a reply is done.
- **Copy** buttons for replies and code blocks, **Up / Down** to recall earlier messages, **Esc** stops a run.

## v5.4.0 — PS Buddy: a Buddy-style panel inside Photoshop
- **New panel inside Photoshop** with Buddy's look: mascot, chat bubbles, Claude / Codex picker, Ask / Do switch, live
  tool steps, thumbnails of what the AI looked at, Allow / Always / Deny cards, current document bar, attach files,
  "look at the canvas" toggle, quick actions (Look & review, Audit, Checkpoint, Export PNG, Undo AI change), Stop,
  New chat, history that survives restarts.
- **Automatic per Photoshop version:** CEP extension for Photoshop 2019–2022 (20.0–23.2), UXP plugin for 23.3+. One UI
  codebase (`psbuddy/ui`) written for both engines (Chromium 61 and UXP).
- **`panel_helper.py`** (stdlib only): local WebSocket helper that runs Claude Code / Codex headless with this MCP,
  resumes sessions, streams text + steps, handles approvals. Autostarts at sign-in; `Start-PS-Buddy` to start by hand.
- **`psbuddy_gate.py`** (used by `server.py` only when PS Buddy starts it): Ask mode registers only the 54 read-only
  tools; Do mode asks the panel before `run_jsx`, actions, close / save_as, rollback, folder batches, mouse / keyboard
  tools and installs. Normal Claude Desktop / Codex / Claude Code registrations are unchanged.
- **Installer:** finds Photoshop versions (exe / Info.plist version), installs the CEP panel (+ `PlayerDebugMode`) and/or
  the UXP plugin (Creative Cloud installer, `.ccx` fallback), helper autostart, `Uninstall-PS-Buddy`.
- Tests: `tests_psbuddy/` (helper with fake CLIs, real `server.py` gate, panel UI in Chromium, mocked CEP runtime).

## v5.3.0 — Stronger connection, vision and power tools (Phase 10)
**A. Connection that doesn't freeze**
- Windows: every Photoshop call runs on one dedicated COM worker thread with a hard timeout (`PHOTOSHOP_JSX_TIMEOUT`, default 180 s, same as macOS). A dialog in Photoshop can no longer freeze the whole MCP; you get a clear "close the dialog" message instead.
- "Photoshop is busy" (call rejected, retry later, modal state) is retried automatically with backoff (`PHOTOSHOP_BUSY_RETRY_SEC`, default 20 s). Real script errors are never retried.
- Photoshop restarted or crashed: the stale connection is dropped and re-attached automatically.
- Clearer errors on both platforms (not running, busy, lost connection, timed out).

**B. The agent can see the PSD**
- `view_document`: returns an image of the document, one layer/group, or a region. Rendered inside Photoshop from a temporary copy, so it works with Photoshop minimised and without screen calibration. Transparency shown as a checkerboard.
- `view_comparison`: REFERENCE | CURRENT PSD | DIFFERENCE side by side plus pixel/edge similarity, colour shift and worst regions.

**C. New tools**
- `history_list`, `history_go`: step back safely through the History panel.
- `actions_list`: exact names of every Action Set / Action.
- `batch_process_folder`, `batch_status`, `batch_cancel`: open every file in a folder, run steps (resize, canvas, trim, flatten, rgb, action, jsx), save as png/jpg/tif/psd. Runs in the background; sources are never modified; files open in Photoshop are skipped, never closed.
- `text_find_replace` (dry run first, regex, whole word, scope group), `export_text_layers` (JSON/CSV), `import_text_layers` (localisation round-trip).
- `sample_colors`: exact colours from the PSD (or one layer) with optional averaging.
- `layer_comps`: list / create / apply / update / delete / export every comp.
- `content_aware_fill`: non-destructive by default (masked patch layer).

**D. Diagnostics and tool profiles**
- `photoshop_doctor`: one call checks Photoshop connection and speed, packages, registrations in Claude Desktop (Windows + Store app), Claude Code and Codex, tool profile and Collaboration Mode, with a fix for each problem.
- Tool profiles (Full / Game UI / Painting / Animation): chosen in the installer or with `set_toolset_profile`. Default stays Full.
- `phase10_selftest`: safe end-to-end test of the new tools in a temporary document.


## v5.2.1 — Claude Desktop auto-detect (Store + Windows app) and optional Claude Code CLI
- **Fixed: "Claude Desktop: not found (skipped)" on the Microsoft Store build.** The Store/MSIX app keeps its config in `%LOCALAPPDATA%\Packages\Claude_<id>\LocalCache\Roaming\Claude`, not `%APPDATA%\Claude`. The installer now finds and registers the MCP in **every** Claude Desktop on the PC: the claude.ai Windows app, the Microsoft Store app, or both. Nothing to edit by hand.
- Also works when Claude Desktop is installed but was **never opened** (Windows app: `%LOCALAPPDATA%\AnthropicClaude`; Store app: found via `Get-AppxPackage`). Folders are created only for an app that is really installed.
- One broken config no longer stops the others: each app reports its own result. Invalid JSON is left untouched (with a clear message) instead of being overwritten. Configs saved by Notepad with a BOM now load.
- Collaboration Mode uses the same finder, so a Store-installed Claude Desktop now counts for `claude_main_available` (Claude Main mode works).
- **New optional installer step: Claude Code CLI** (asked `[y/N]`, like Codex). Official methods only: WinGet `Anthropic.ClaudeCode` on Windows, Homebrew cask on macOS, else `npm install -g @anthropic-ai/claude-code`. Optionally opens a window for sign-in. Not needed for Claude Desktop; it adds Claude Code (terminal / VS Code) with the MCP + skills and lets Claude be the Secondary agent in Codex Main mode.
- Fixed: Claude Code registration called bare `claude`, which can't start an npm `claude.cmd` shim on Windows. It now uses the full path, and also finds native (`%USERPROFILE%\.local\bin`) and WinGet installs.

## v5.2.0 — Image-generation fallbacks (ElevenLabs, ChatGPT manual)
- When Codex is blocked (usage limit, logged out, no image tool), `collab_wait_for_results` now returns `fallback_options`: **ElevenLabs**, **ChatGPT manual**, or **wait**. The agent must ask the user which one (ElevenLabs costs credits).
- **ElevenLabs route** via the ElevenLabs connector: `collab_claim_external` → `collab_get_prompts` → `creative_generate_image` (cost estimate first, 1 generation per job) → `collab_submit_url`. Missing transparency → ElevenLabs `birefnet-v2-bg-removal`, then submit the cut-out.
- New tools: `collab_get_prompts`, `collab_claim_external`, `collab_submit_url` (https-only, images-only, 40 MB cap, same validation/fit as every route).
- A failed generation no longer revokes the user's approval: an approved job that failed validation (or whose route died) can be retried on any route. Unapproved/rejected jobs are still blocked everywhere.
- Manifest records the route/model per asset (e.g. `elevenlabs:gpt-image-2`).

## v5.1.0 — Codex CLI auto-setup
- **New tools:** `codex_cli_setup_status`, `codex_cli_install(user_confirmed)`, `codex_cli_login`.
  - Install runs in the background: Windows installs Node.js LTS via winget only if npm is missing, then `npm install -g @openai/codex`; macOS uses npm, or `brew install codex` if npm is missing.
  - Requires the user's explicit yes (`user_confirmed=true`) — the agent must ask first. Installs nothing else.
  - After install it registers the Photoshop MCP + skills for Codex too (so Codex can also be Main).
  - Login opens ChatGPT sign-in in the browser; the user signs in, the MCP never sees credentials.
- **Installer** (`Install-Windows.bat` / `Install-Mac.command`) now offers to install and log in the Codex CLI when it's missing, BEFORE registering clients, so a fresh Codex gets the MCP and skills in the same run.
- Codex is found even when the MCP started before it was installed: PATH is re-read (Windows registry), plus the saved install path and npm's global bin.
- `collaboration_status` shows `codex_setup` when Codex is missing.

## v5.0.1 — Collab hotfix
- **Fixed: text delegation always failed on Codex 0.160+.** The bridge sent `--ignore-user-config` together with `-c mcp_servers.photoshop.enabled=false`. With the user config ignored that server doesn't exist, so Codex aborts with `Error loading config.toml: invalid transport in mcp_servers.photoshop` (same bug was in v1.2.5).
- Child Codex now disables **every** MCP server defined in your config.toml (only names that really exist), not just `photoshop`. Image jobs no longer wait on unrelated or broken MCPs (e.g. an expired-token Magnific server).
- **Clear failure reasons:** `usage_limit`, `not_logged_in`, `invalid_config`, `untrusted_dir`, `timeout`, with the exact Codex line. Shown in `collab_task_status`, `collab_wait_for_results` (`blocked` list) and `Test-Collaboration`.
- Usage-limit / login / config failures **don't auto-retry** (no burned usage). Jobs stay approved; call `collab_generate` again once fixed.
- Fixed false "image generation unavailable": the fallback log check matched the marker inside the echoed prompt. Now only the final-message file or an exact marker line counts.
- Fixed `Test-Collaboration` false PASS: it could match the marker in the echoed prompt. Now judged by the agent's final answer only.

## v5.0.0 — Collab Edition
Merges **v4.5** (Phases 1–8, all skills) with the **v1.2.5** Collaboration bridge, rebuilt as **Phase 9**.
(Numbered 5.0 instead of 1.2.6 because it supersedes both lines.)

### Phase 9 — Collaboration Mode (fixes vs v1.2.5)
- **No more timeout kills.** Codex/Claude runs in the background; every tool returns in < ~50 s with a job/task id. v1.2.5 blocked one tool call for up to 210 s.
- **Server stays responsive** while Codex generates — build native UI in parallel. Up to 2 image jobs at once, the rest auto-start while polling.
- **Gate 2 enforced in code.** `collab_plan_batch` → `collab_approve_batch(user's verbatim reply)` → only then can a job be generated, submitted or placed. v1.2.5 only had a docstring.
- **PNG validation.** Rejects no real alpha / fake checkerboard / opaque corners / empty images; trims and contain-fits to the planned size. v1.2.5 only checked the file existed.
- **Placement fixed.** Contain-fit to bbox (never stretched), lands in the planned group path (created if missing), named `<Asset> [ILLUSTRATION / PNG]`, refuses if the planned PSD isn't open.
- **One honest timeout** (default 600 s, configurable). No silent 210 s cap.
- **Reference crops attached as real images** (`codex exec --image`) when the CLI supports it.
- **Prompts via stdin.** Windows `codex.cmd`/`claude.cmd` shims mangled multi-line argv prompts.
- **Codex judged by its final message** (`--output-last-message`). v1.2.5 scanned the whole log, which echoes the prompt containing the "unavailable" marker.
- **Retry cap:** transient Codex failures retry once, then fail with the reason (no endless usage burn).
- Revisions with feedback (`collab_request_revision`), cancel, manifest (`GENERATED-ASSETS.md`), offline `phase9_selftest`.
- Codex Main path: generate with Codex's own image tool → `collab_submit_result`. Manual path: user PNG → same validation.
- `delegate_image_generation_to_codex` kept as a stub pointing to the new flow; `place_asset_as_smart_object` kept as a no-stretch alias of `place_asset`.

### Server
- **Toolsets:** 208 tools tagged into 11 groups; hide unused groups via `toolsets.json` / `PS_MCP_DISABLE_TOOLSETS`.
- **ES3 `JSON.stringify` fallback** injected into every JSX call (Photoshop builds without a global JSON, e.g. 2019, broke every tool that returns JSON).

### Installer
- **Skills actually install now.** v4.5 looked in `skills/<name>` but shipped them in `skills/codex_skills_pkg/skills/` → every skill was skipped.
- MCP prompts that read bundled skills (e.g. `ui_recreation_modes` for Claude Desktop) now find them — same wrong path made them fall back to a short summary.
- Whole skill folders copied (v4.5 dropped `assets/`, e.g. the UI reference images).
- Replaced skills backed up to `skill-backups/` (outside the skills folder, so they don't load as duplicates); configs get timestamped backups.
- Codex registration gets `tool_timeout_sec = 300`, `startup_timeout_sec = 30`.

### Skills
- New: `photoshop-collaboration`, `photoshop-collab-imagegen`. Added: `game-ui-to-editable-psd` (v4).
- `game-ui-editable-psd`, `game-ui-to-editable-psd`, `full-photoshop-agent`: v5 collab section.
- Docs: removed duplicate export row, updated START-HERE.
