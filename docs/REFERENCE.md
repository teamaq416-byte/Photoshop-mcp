# Photoshop MCP — full reference

Detailed notes for every part of the project. The short overview is in the main [README](../README.md).
Version labels such as "(v5.6)" are the earlier private versions in which a feature arrived; all of it is part of
1.0.0 (see [HISTORY](HISTORY.md)).

## PS Buddy — the panel inside Photoshop

PS Buddy puts a chat panel **inside Photoshop**. The header shows the open document, its size and what PS Buddy is doing;
the icons open **History**, **Generated assets**, **New chat** and **Settings**. The chat box is **blue in Ask** (only
looks) and **amber in Do** (makes changes; risky steps ask "Allow / Deny" first, and every Do reply has **Revert**).
The **+** button holds: attach image or file, look at the canvas first, **Analyze this screen**, **Export layers**,
check layers, save a checkpoint, undo the last AI change. The AI picker shows which AI is **Main** (works in Photoshop)
and which is **Secondary** (makes approved images); a bar at the top appears only when one of them needs setup.

**Analyze (v5.6):** the AI looks at the canvas and gives 3-6 suggestion cards, judged against current mobile game UI /
playable-ad trends (web search, cached for a week) and your saved style. **Fix it** on a card makes that change in Do mode.

**Memory (v5.6):** notes about how you work, each project and its art style, as Markdown in `~/.psbuddy/memory/`, sent
to the AI with your messages. After a task a **PS Buddy learned** card asks Keep / Forget; "remember …" / "yaad rakho …"
saves directly. Settings › Memory shows, edits and deletes them. It is not model training: Claude / Codex are not
changed, PS Buddy reminds them.

**Export layers (v5.6):** each layer and/or group as PNG (folders like your groups) + JSON with positions, order,
opacity, blend mode, clipped layers; @1x/@2x/@3x, trim, padding, Unity / playable presets. Works on a temporary copy,
so the PSD is not changed. Also an MCP tool (`export_layers_png_json`) and a standalone script
(`jsx/export_layers_png_json.jsx`, File › Scripts › Browse). Artboard backgrounds are made transparent in the copy (if
your Photoshop refuses, the result says so). The export uses copy merged + paste in place, so it replaces your clipboard.

**Skills & tools (v5.6):** the skills you install for Claude Code (`~/.claude/skills`) and Codex (`~/.codex/skills`)
work in PS Buddy too (same programs); Settings › Skills lists them. **Allow scripts & files** lets skills run commands /
write files (Claude asks on the panel each time, Do mode only; Codex uses its own sandbox inside the project folder).
**Use my other MCP servers** gives Claude your Claude Code MCP servers, each call approved on the panel. Skills added
only in the Claude Desktop app are not visible to Claude Code.

**History**, **Assets** (AI-generated images per project: Place, Use as reference, Folder, Path, preview) and
**reference images** (paperclip, Ctrl+V or drag) work as before.

| Photoshop | Panel type | Where |
| --- | --- | --- |
| 2019 and newer | CEP extension | Window > Extensions (legacy) > PS Buddy (2019-2021: Window > Extensions) |

One panel for every version: CEP renders it in Chromium, so Photoshop 2025 looks exactly like 2019. The installer
removes an older UXP install of PS Buddy so each Photoshop shows exactly one. A UXP build still exists
(psbuddy/dist/PS-Buddy.ccx, installed only with `PSBUDDY_UXP=1`), but UXP draws rougher edges and drops CSS.

How it works:

```
PS Buddy panel (in Photoshop) <-> ws://127.0.0.1:47821 <-> panel_helper.py <-> Claude Code CLI / Codex CLI
                                                                              <-> photoshop MCP (server.py) <-> Photoshop
```

- **panel_helper.py** is a small local helper (standard library only). Photoshop panels can't reliably start programs,
  so the helper runs Claude / Codex for the panel. It starts automatically when you sign in (installer), or run
  `Start-PS-Buddy.bat` / `Start-PS-Buddy.command`. On Photoshop 2019–2021 the panel can also start it itself.
- **Ask** = the AI only gets the 54 read-only Photoshop tools (it can look, inspect, compare — not change).
  **Do** = all tools, but risky ones (`run_jsx`, actions, close / save_as, rollback, folder batches, OS mouse/keyboard
  tools, installs) wait for **Allow / Always in this chat / Deny** on the panel. This is enforced inside `server.py`
  (`psbuddy_gate.py`), so it holds for Claude and Codex alike. Your Claude Desktop / Codex / Claude Code registrations
  are not affected.
- Needs **Claude Code CLI** and/or **Codex CLI** signed in (the installer offers both). Claude Desktop alone can't be
  driven from a panel.
- Conversation, sessions and settings: `~/.psbuddy` (log: `~/.psbuddy/helper.log`). Chats resume across Photoshop restarts.
- Security: the helper listens on 127.0.0.1 only and refuses web pages (Origin check). A panel must also present the
  panel key the installer writes into the installed panels (`~/.psbuddy/panel_key`), so other local pages or files
  can't drive it. The approval endpoint needs a per-launch token that only the helper's own MCP servers receive. With
  "Allow scripts & files" on, Claude runs with `--permission-mode default` and "ask" rules, so your own Claude Code
  allow-rules can't skip the panel's Allow; commands and file writes have no "Always".
- Photoshop 2019–2021 loads the unsigned in-house CEP panel because the installer sets `PlayerDebugMode=1` (CSXS 9–12).
  The UXP plugin is installed through Creative Cloud's plugin installer; if that is missing, double-click `PS-Buddy.ccx`
  or load `psbuddy/dist/uxp/com.bolt.psbuddy/manifest.json` in Adobe's UXP Developer Tool.
- Remove: `Uninstall-Windows.bat` / `Uninstall-Mac.command` (`python uninstall.py --help` lists the options). Rebuild only: `python psbuddy_install.py --build-only`.
- Tests (no Photoshop needed): `tests_psbuddy/test_helper.py`, `test_gate.py`, `test_panel_ui.py`, `test_cep_host.py`, `test_uxp_host.py`, `test_panel_attach.py`, `test_team_assets.py`, `test_panel_v15.py`, `test_panel_v16.py`, `test_v16_backend.py`, `test_updater.py`, and `node tests_psbuddy/test_export_jsx.js`.


**v5.0 merges v4.5 (Phases 1–8) with the v1.2.x Collaboration bridge, rebuilt and fixed as Phase 9.** See `CHANGELOG.md`.


Phase 8 — Full Photoshop Agent sits on top of Phases 1–7, native digital painting, reusable Smart Objects, cross-version compatibility and the optional live meter. Phase 8 is an orchestration layer for Claude/Codex: the host model remains the reasoning agent and coordinates the existing Photoshop tools through persistent tasks, inspection, safe batch execution, visual quality gates and production finalization. The server start call remains at the end of `server.py` so all tools are registered before the MCP starts.

## Installation

Extract to a permanent location. On Windows run `Install-Windows.bat`; on macOS run `Install-Mac.command`. Python packages listed in `requirements.txt` install into a private `venv`. The installer backs up relevant configs (timestamped) and replaces existing Photoshop MCP registration aliases (`photoshop`, `photoshop-mouse`, `photoshop-control`, `layerpilot`) for detected Codex, Claude Code, and Claude Desktop. On Windows it registers in every Claude Desktop found: the claude.ai Windows app (`%APPDATA%\Claude`) and/or the Microsoft Store app (`%LOCALAPPDATA%\Packages\Claude_*\LocalCache\Roaming\Claude`), even if it was never opened. Other MCP server registrations remain untouched. It installs every bundled skill folder (with references/assets) for detected Codex / Claude Code clients; replaced skills are backed up to `skill-backups/` outside the skills folder. Codex gets `tool_timeout_sec = 300`. The installer updates MCP *registrations* and installed skills, but does not delete old folders on disk. Restart clients afterward.

The server registration is **`photoshop`**. Photoshop must be open for operations requiring an active application. Start with `photoshop_compatibility_report` and `photoshop_compatibility_selftest(include_shared_objects=false)` on each connected Photoshop version. See `PHOTOSHOP-COMPATIBILITY-TEST.md`.

## Installed workflows

| Skill | Purpose |
| --- | --- |
| `game-ui-editable-psd` | Analyze a reference and ask **Native Editable / Generated Assets / Hybrid** before work. Any AI image generation needs a **second, separate user approval**. Native UI uses Photoshop shapes/text/FX when practical. |
| `native-digital-painting` | Native Photoshop path/brush workflow: sketch, base colors, material-aware shadows, highlights, details on separate layers. Bundled coin/bottle tutorials are learning references, not fixed styles. No external image generation in this mode. |
| `reusable-smart-objects` | Detect repeated elements, register one editable shared source and duplicate linked instances when the component genuinely shares content. Keep per-instance text outside the shared Smart Object. |
| `component-asset-workflow` | Phase 3 workflow for nested groups, component variants, layer search/state, external asset placement, fit/cover/crop, and integration with reusable Smart Objects. |
| `layout-artboard-workflow` | Phase 4 workflow for exact/percentage guides, margins, columns, safe areas, grid systems, artboards and multi-screen PSD organization. |
| `visual-reference-matching` | Phase 5 workflow for reference-vs-PSD preview comparison, difference overlays, component geometry checks and iterative correction passes. |
| `export-production-workflow` | Phase 6 workflow for non-destructive production exports, versioned PSD copies, checkpoints and rollback. |
| `timeline-animation-workflow` | Phase 7 workflow for Frame Animation, timeline navigation, animated GIF/PNG sequence output and safe advanced-action fallback. |
| `full-photoshop-agent` | Phase 8 end-to-end orchestration: task state, inspection, deterministic batch execution, reference matching, quality gate and production finalization. |
| `photoshop-collaboration` | Phase 9 Main-agent workflow: roles, background delegation, approval-gated Codex image queue, placement, revisions. |
| `photoshop-collab-imagegen` | Phase 9 Codex-as-generator workflow (Codex Main or standalone worker via `tools/collab_cli.py`). |
| `game-ui-to-editable-psd` | Game UI → Editable PSD v4 construction standard (screen flow, component anatomy, fx stacks, naming, verify loop). Companion to `game-ui-editable-psd`; both now include the v5 collab section. |

Flat/solid icon sources preferred by the UI skill: `https://www.flaticon.com/` and `https://allsvgicons.com/`. Check the **specific icon's license**, attribution, and access before using; the MCP installer does not connect these websites or grant paid downloads. For complex illustrations in Generated/Hybrid modes, Claude/Codex must have an authorized image tool, or ask for an approved image generated separately and supplied by the user. The MCP itself never calls an image API; in Collaboration Mode (Phase 9) approved assets are generated by Codex through the collab queue.

Native UI components that need direct Photoshop Properties-panel edits stay as native layers rather than SVG Smart Objects. Shared Smart Objects are useful for repeated source content, but editing the inner shape requires **Edit Contents**. Painting remains separate editable raster layers, not editable 3D geometry.

## Phase 3 — Components & Asset Management

New tools include recursive layer search and component-tree inspection, nested group paths, named-layer organization, visibility/lock controls, complete component duplication, component-tree renaming, Smart Object asset placement, contain/cover/stretch fitting and optional non-destructive crop masks. Existing Smart Object replace/relink and reusable-source tools remain the preferred path for updating or sharing placed artwork.

Run `phase3_status()` for the feature list and `phase3_selftest()` in Photoshop before first production use on a Photoshop version.

## Phase 4 — Layout, Guides & Artboards

Phase 4 adds exact and percentage guides, margin/safe-area guides, equal column grids, row/column layout grids, guide listing/cleanup, Photoshop artboard listing/creation, artboard duplication, artboard resize (without scaling contents), grid arrangement, and generic size presets. Photoshop ExtendScript has no native Artboard class, so artboard operations use Action Manager and must be validated with `phase4_selftest()` on each Photoshop version.

Use `layout_artboard_workflow` for multi-screen PSDs. Prefer exact user dimensions over generic presets. Phase 3 reusable components and Smart Objects remain editable inside artboards.

## Phase 5 — Visual Reference Matching

Phase 5 adds a non-destructive reference matching loop. `render_active_document_preview()` duplicates and flattens a temporary copy to PNG without changing the source PSD. `compare_active_document_to_reference()` measures coarse pixel/color/edge differences, dominant palette shifts, mismatch hotspots and a rough global alignment estimate, and can create a difference-overlay PNG.

Use `compare_reference_regions()` for corresponding components/repeated objects and `compare_layout_geometry()` for exact position, size, scale and spacing deltas. The agent then applies corrections with the existing editable Phase 1–4 tools and compares again. The analyzer **does not blindly auto-transform the whole PSD**, because image-level heuristics cannot reliably identify semantic components.

Run `phase5_status()` for the feature list and `phase5_selftest()` for a safe offline analyzer test. Use the `visual-reference-matching` skill for the normal 2–4 pass correction workflow.

## Phase 6 — Export & Production Pipeline

Phase 6 adds safe production delivery without flattening or resizing the editable source PSD. `production_preflight()` checks document/save/output state. `export_active_document()` exports full-canvas PNG/JPG/TIFF from temporary duplicates at one or more scales. `export_selected_layer_or_group()` exports the current component with transparency, trim and optional padding. `export_artboards()` batch-exports Phase 4 artboards.

`save_versioned_psd()` creates sequential layered copies (`v001`, `v002`, ...), while `create_checkpoint()`, `list_checkpoints()` and `rollback_to_checkpoint()` provide a safety workflow. Rollback opens a checkpoint alongside the current document by default; discarding current changes requires an explicit flag. WebP is intentionally not assumed because this MCP continues to target Photoshop 2019 and newer.

Run `phase6_status()` for the feature list and `phase6_selftest()` on each Photoshop version before production use. Use the `export-production-workflow` skill for final delivery.

## Live token/credit meter

Run `Start-Live-Usage.bat` on Windows or `Start-Live-Usage.command` on macOS. Or call `live_token_credit_snapshot()` from Photoshop MCP. The meter uses locally available Claude **Code** / Codex session logs, updates as those programs write to disk, and does not give exact per-Photoshop-task billing. Subscription credits, Claude Desktop sessions, and values absent from logs display **Unavailable**. It does not invent usage, retrieve account billing, or require an API key.

## File overview

- `server.py`: Photoshop MCP and all registered Photoshop tools.
- `compatibility.py`: version/probe interpretation and self-test helpers.
- `reusable_assets.py`: reference detection/registry utilities.
- `visual_match.py`: Phase 5 read-only image comparison, geometry and difference-overlay utilities.
- `live_usage.py`: optional local live meter.
- `panel_helper.py`, `psbuddy_gate.py`, `psbuddy_install.py`, `psbuddy/`: PS Buddy panel, helper, Ask/Do gate and installer.
- `install.py`, `Install-*.{bat,command}`, `requirements.txt`: installers and dependencies.
- `skills/`: all bundled Codex/Claude skill instructions, including Phase 8 Full Photoshop Agent and two painting reference images.
- `docs/COMPATIBILITY-TEST.md`: optional on-machine compatibility checks.

## Limitations

Windows Photoshop is reached through legacy ExtendScript + COM; macOS through AppleScript + ExtendScript. Photoshop 2019 and newer desktop versions are targets, **not guaranteed** without the on-device tests. Native brush behavior depends on the selected Photoshop brush and supported scripting APIs; no real pen pressure or tilt. Existing mouse-based tools remain available. Always save important PSDs before automation and work on a copy for the first run.


## Phase 7 — Photoshop Timeline Animation (v4.4)

Adds Frame Animation creation/conversion, frames-from-layers, frame select/duplicate/delete, delay and loop controls, per-frame top-level layer visibility, timeline inspection/navigation, animated GIF export and PNG-sequence export. Advanced Video Timeline keyframes and Render Video descriptors are version-specific; use a tested recorded Photoshop Action or ScriptingListener-derived `run_jsx` rather than pretending universal support.

Run `phase7_status` and `phase7_selftest` after updating, then test timeline commands on a scratch PSD before production use.


## Phase 8 — Full Photoshop Agent (v4.5)

Phase 8 combines the existing specialist tools into a persistent, high-level workflow. `agent_start_task()` creates a task/session and optional safety checkpoint. `agent_inspect_document()` aggregates document/layer/editability/preflight/preview information. `agent_execute_batch()` can run a conservative allowlist of deterministic Photoshop operations in one call while explicitly excluding raw JSX and mouse/keyboard actions.

For reference work, `match_reference()` wraps the Phase 5 compare loop. `agent_quality_gate()` combines editability audit, production preflight and optional reference comparison without inventing an artistic pass/fail threshold. `prepare_for_export()` and `agent_finalize_task()` use Phase 6 checkpoints, versioned layered PSD copies and non-destructive exports. `recreate_reference_ui()` is a high-level entry/scaffold for the UI workflow; it does not replace Claude/Codex visual reasoning or the UI mode/generated-asset approval rules.

Run `phase8_status()` and the Photoshop-free `phase8_selftest()` after installation. For substantial tasks, use the `full-photoshop-agent` skill/prompt.

## Phase 9 — Collaboration Mode (Claude ↔ Codex)

One MCP (`photoshop`), two agents. The **Main** agent owns Photoshop; the **Secondary** gets bounded tasks and never loads this MCP (the bridge disables it in the child process).

- Pick the Main once: `Set-Collaboration-Mode` (or `set_collaboration_main_agent`). Auto picks whichever is installed.
- Text subtasks: `delegate_to_secondary` → `collab_task_status`.
- Images (UI Generated/Hybrid modes only): `collab_plan_batch` → user's explicit yes → `collab_approve_batch(verbatim reply)` → `collab_generate` (Claude Main → Codex in background) **or** own image tool + `collab_submit_result` (Codex Main) **or** user PNG + `collab_submit_result` → `collab_wait_for_results` → `collab_place_ready` → `collab_write_manifest`.
- Gate 2 is enforced in code. Results are validated (real alpha, opaque corners, empty) then trimmed and contain-fitted before placement into the right group.
- Everything long runs in the background; every tool returns in under ~50s, so client tool timeouts can't kill a generation.
- Queue folder: `~/PhotoshopCollab` (override with `PS_COLLAB_DIR`). Logs per job in `logs/`.
- Checks: `phase9_status`, `phase9_selftest` (offline), `Test-Collaboration` (offline + optional real ping).

**Codex limit hit?** Blocked jobs come back with fallback options: ElevenLabs (through the ElevenLabs connector, uses ElevenLabs credits — the agent asks you first and shows the cost) or ChatGPT chat by hand (`collab_get_prompts` → you generate → `collab_submit_result`). Same validation, placement and manifest on every route.

**No Claude Code CLI?** Optional. Claude Desktop works without it. The installer offers it (`[y/N]`) via WinGet `Anthropic.ClaudeCode` / Homebrew cask / npm `@anthropic-ai/claude-code`; it adds Claude Code with the MCP + skills and lets Claude be Secondary in Codex Main mode.

**No Codex CLI?** The installer offers to install it, or just tell Claude "install Codex CLI" — it asks for your OK, runs `codex_cli_install` (Node.js LTS via winget if npm is missing, then `npm install -g @openai/codex`) and `codex_cli_login` (ChatGPT sign-in in your browser).

Codex image generation works only if the installed Codex has an image-generation capability; otherwise the job fails with that exact reason and nothing fake is created.

## Phase 10 — Power tools (v5.3)
- **Reliability:** Windows Photoshop calls run on a dedicated COM worker with a timeout (`PHOTOSHOP_JSX_TIMEOUT`, default 180 s), automatic retry while Photoshop is busy (`PHOTOSHOP_BUSY_RETRY_SEC`, default 20 s) and automatic reconnect after a Photoshop restart.
- **Vision:** `view_document` (document / layer / region as an image, works with Photoshop minimised), `view_comparison` (reference vs current vs difference).
- **Editing:** `history_list` / `history_go`, `actions_list`, `sample_colors`, `content_aware_fill`, `layer_comps`, `text_find_replace`, `export_text_layers` / `import_text_layers`.
- **Batch:** `batch_process_folder` + `batch_status` / `batch_cancel` (background, sources never modified, output folder must differ from input).
- **Diagnostics:** `photoshop_doctor`; `phase10_selftest`; `set_toolset_profile` (full | ui | painting | animation), also offered by the installer.

## Toolsets (fewer tools = better tool choice)

251 tools in 11 groups: core, mouse, painting, reuse, components, layout, visual, export, animation, agent, collab. All on by default. Hide groups you don't use with `toolsets.json` next to `server.py`:

```json
{"disabled": ["mouse", "animation"]}
```

or env `PS_MCP_DISABLE_TOOLSETS=mouse,animation`. `core` can't be disabled. Restart the client after changing. `toolsets_status` shows the current state.
