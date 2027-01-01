# Changelog

## v1.7.8 — PS Buddy adapts to you and owns the job
**Learns by itself**
- PS Buddy learns from what you **do**, not only what you say: when you undo, rename, restyle or move what it made, the AI is told next time and does it your way.
- Notes are **saved by themselves**: one line under the reply, *Learned … Undo*. No more *Remember? Yes / No*, no hourly reminder.
- **Thumbs** under every reply. Thumbs down asks *What was wrong?* with one tap.
- A tool that failed on your PC is remembered, so the AI takes another way first.
- What you pick most comes first: the tool you open most, your usual Upscale size, your usual camera angle.
- Everything is in **Settings › What PS Buddy learned**, on your PC only. Remove one thing or everything.

**Ownership**
- In Do mode the AI **owns the job**: it finishes the whole request, checks its own result, fixes its mistakes and ends with a short honest report.
- **One bar above the chat box** shows what PS Buddy can take over (spelling, untidy layers). One tap does one; **Do it all** does everything.
- Say yes three times and PS Buddy **does it by itself** (renaming only - it never deletes by itself). Close a suggestion three times and it stops offering.
- A request you type three times is offered as a **button** in the + menu.
- Never without your yes: saving over your file, deleting / merging / flattening layers, changing layers you did not ask about.

- **Before an export** PS Buddy looks at the document (nothing changes) and lists what is worth fixing first: spelling, layers outside the canvas, empty text layers, smart objects enlarged until they blur, names like "Layer 12". **Fix first** hands it to the AI; you can also export as it is.
- Before a change that cannot be taken apart again (flatten, merge, resize the document) the AI saves a **safety copy** of the PSD on disk first.

**Task queue**
- **Keep typing while PS Buddy works.** The next tasks wait in a queue above the chat box and run one after another, each as a normal reply with its own *Undo these changes*.
- Move a task up or down, take it back to edit it, remove it, or **Clear** the queue. Up to 20 tasks.
- The queue **stops by itself** when a task does not finish, when PS Buddy asks you something, and when you press Stop. The waiting tasks are kept; **Continue** goes on.
- A task **belongs to the document it was written for**. On another document it does not run; go back and the queue goes on by itself (or choose *Run here instead*).
- The queue survives closing the panel and a restart, where it waits for your **Continue**.

**Clearer when the AI cannot go on**
- "You've hit your weekly limit" and an overdue payment on the AI account now show a clear card with **Use the other AI instead**, not the raw error.

**Knows your PSD**
- PS Buddy reads the fonts, text sizes and text colours your PSD already uses and tells the AI, so new text matches from the first message.
- Very large documents (up to 24,000 layers) are read in parts instead of being skipped.
- Only what you **type** counts as "a request you keep typing": a click on an answer button or *Try again* does not.
- A request you type with a different number each time ("export at 512 px", "export at 1024 px") becomes a button **with a blank**: tap it, type the number, send.

**Language**
- PS Buddy answers in **the language you write**: English at first, Roman Urdu when you write Roman Urdu, any other language the same way. Voice follows the chat.
- PS Buddy's own screen (buttons, hints) is always **English**: writing another language changes the replies, never the buttons.

**Simpler Settings**
- 13 switches are gone; what they did is built in. Four are left: *Ask before big changes*, *Install updates without asking*, *Allow scripts & files*, *Use my other MCP servers*.
- **Before / After picture is removed** (Do replies are faster: Photoshop no longer saves two copies per reply). *Undo these changes* is still there.

**Updates that cannot get stuck**
- Fixed: PCs on 1.7.6 did not update by themselves. The update package marked its files read-only; the 1.7.6 updater copied that mark onto the PC and then could not replace its own files. The package no longer carries the mark.
- PS Buddy clears a left-over read-only mark by itself when it looks for updates, and Setup clears it before it copies.
- Old downloads are removed after an update.
- **Still on 1.7.6?** Run `Photoshop-MCP-Setup.exe` once (Photoshop closed). After that updates arrive by themselves again.
- **Step by step:** from the next version on, a new release reaches every PC two days after it is out; **Check for updates** gets it today.
- **If an update cannot be installed** a window says so, with **Download Setup**, **Try again** and **Send report**; PS Buddy tries once more by itself the next day.
- **Send report** (Settings › Updates): one zip with the logs on your Desktop - no chats, no pictures, no keys.

## v1.7.7 — Voice, drag chats into projects, 3D depth, AI noise clean
**Voice** (new)
- A **mic in the chat box**: click it (or hold **Ctrl+Space**), speak, and your words appear in the box - fix them, then send. **Esc** throws a recording away.
- English, Urdu and **Roman Urdu** (Settings › Voice › Language).
- **Send by itself after speaking** (Settings › Voice, off at first): hands-free - what you said is sent after a moment and the AI starts. Esc or typing stops it; big changes still wait for your Approve when *Ask before big changes* is on.
- Free and on your own PC (faster-whisper small, MIT): **the sound never leaves your computer**. A one-time download of about 0.75 GB the first time you press the mic.

**Tidy up the layers**
- After a Do reply, when layers are called "Layer 12" or are empty, PS Buddy **suggests Clean up**: clear names (a text layer gets its words), empty layers and groups removed, one Undo step. Nothing changes until you press it; *Don't suggest* or Settings › Do mode turns it off.

**Projects**
- **Drag a chat onto a project** with the mouse to move it there; drag it onto *take it out of the project* to move it back out. The ••• menu still works too.
- Tools is simpler: **Art direction** and **Save as component** are no longer tiles there. Art direction stays in each project (••• › Instructions, files & memory › Art direction) and works by itself; saved components are still in **Images › Components**.

**Models**
- Claude's newest models are in the AI menu (**Opus 5.6, Fable 5.2, Sonnet 5.6**), plus **Newest Opus / Sonnet / Haiku (auto)**, which always follow the latest one.
- The Claude list now **syncs by itself** about once a day, so a new model shows up without a new PS Buddy version. (Codex, Cursor and Antigravity already list their own models live.)

**Change camera with depth**
- With AI Cutout installed, PS Buddy reads the layer's **3D shape (depth, Depth Anything V2 Small - free for commercial use)**.
- The small preview now turns in **2.5D**: near parts move more than far ones.
- **Quick turn (no AI)**: up to 25° turn and 20° height in seconds; the character never changes.
- **3D guide**: the depth is sent to the AI with your layer, so volumes stay right in big turns.

**Upscale**
- **Clean noise now uses AI** (SCUNet, free for commercial use). It downloads once (72 MB) the first time you use it; the old filter stays as a fallback.
- **1× Clean**: clean noise and sharpen at the same size, no upscaling.

**Updates are sturdier**
- Read-only files no longer stop an update, the panel build or a restore (this stopped the 1.7.6 update on some PCs).
- A saved GitHub token that GitHub refuses no longer blocks checking: PS Buddy checks the public page without it.
- No "What's new" when going back to an older version. The update log keeps every error line.

## v1.7.6 — First Use and a clearer update window
- **New First Use**: 5 short steps when PS Buddy opens for the first time: pick your AI, what is sent and to whom, a check of your PC with fixes, the optional AI tools, and a safe practice document. Settings › How PS Buddy works opens it again.
- **Ask before big changes** (Settings › Do mode): deleting layers, resizing the document and other big changes wait for your **Approve**; the AI also shows its plan first. Small changes go ahead.
- **Repair a half-installed Codex**: when a Codex update stopped half-way, Check your PC and Settings › Accounts show **Repair**.
- First Use shows the download progress of the AI tools, checks your PC again by itself, and closes the practice document for you.
- **Press Esc twice** to stop everything that is running.
- **Fixed**: cmd windows flashing on every click when Codex's own launcher was missing after an interrupted update.
- **The update window shows both versions**: *Current version* and *Latest version*, the new one in green.
- **Do not show again**: no more update pop-ups. You can still update any time from **Settings › Updates**, where a switch turns the pop-up back on.

## v1.7.5 — Protected code
- **The installed code is now packed**: it works exactly as before, but can no longer be read, copied or changed easily. Nothing changes in how you use PS Buddy.
- The files of how releases are built are no longer installed.
- **Upscale: Place in Photoshop** now offers **New tab** or **This document**. In the same document the result is a new Smart Object layer over the original, with every upscaled pixel kept inside - scale it up and it stays sharp.

## v1.7.4 — Stays in its tab, better Upscale
- **Work stays in its own document.** Switch to another Photoshop tab and PS Buddy pauses, then continues when you come back. **Keep working** lets it work behind your tab.
- **Upscale: no more black pictures** on GTX 16-series cards. Every graphics card is now checked.
- **Upscale: Big view opens inside Photoshop.**
- **Upscale is simpler**: 3 picture sources, and *What is it?* as a list or a grid.
- The **Adaptive icon** tile is hidden for now.
- **New license**: free to use, not to copy, change or resell (© Hamza Shafiq). The source code is now private; this page keeps the installer, the documentation and the releases. Versions up to 1.7.3 stay MIT.

## v1.7.3 — Upscale: make pictures bigger with free AI on your own PC
**Upscale** (new, optional - **Tools › Upscale**)
- **Pictures 2×, 4× or 8× bigger** - or an exact width / height - with sharp edges and real detail, not a blurry resize. Sprites keep clean see-through edges. Your original is never changed.
- **4 built-in models, all free for commercial use**: *Game art, UI, 2D* (Real-ESRGAN x4plus), *Photo, hair, fur* (4xHFA2k), *Anime, line art* (Real-ESRGAN anime) and *Fast* (Real-ESRGAN general v3). These are the same models as Upscayl's Standard, High Fidelity, Digital Art and Lite (checked pixel by pixel) - without Upscayl's code.
- **Auto** looks at the picture and picks the model (game art / UI / sprites or photo / fur) and says why.
- **Keep original colours** (on by default): the AI's detail with the picture's own colours - no colour shift. Measured on a test photo: closer to the real full-size picture with every model.
- **Fine-tune** (optional): Sharper, Clean noise, AI strength, Keep transparency.
- **Before / after**: a slider, side by side or the result alone, on a checkerboard, black or white. Nothing goes into Photoshop until **Place in Photoshop** (a new document or a layer); **Save file**, **Try other** (the other model), **Ask AI** (Claude / Codex / Cursor look closely with `view_details` and suggest settings - they change nothing).
- **Files / Folder**: many pictures in one go, a thumbnail per result.
- **My own model**: add Upscayl's `models` folder (or any `.pth`, `.safetensors`, NCNN `.param + .bin`). Models whose makers do not allow commercial use (Remacri, UltraSharp, UltraMix…) are marked **Non-commercial**; they are copied into the pack and never shipped with PS Buddy.
- **Model Library** inside *My own model*: one-click Download for extra tested models - HAT-L Photo, DAT Photo, UniDAT Real, Web Photo fix, Game Textures 2x (all CC-BY-4.0) - and, in a separate *Non-commercial* part, Remacri, UltraSharp and UltraMix Balanced (shows a personal-use-only warning and needs **I understand** first). Files come from the makers' official places, are sha256-checked and tested on the PC before they are listed; the library updates with the daily model list. AI tool: `upscale_models(action="library" | "download")`.
- **Upscale, polished**: model cards with icons and a tick; the Upscale button says why it is off; a new result slides in on the before / after slider and the narrow panel scrolls to it; **Close-up** follows the pointer; double-click the slider = middle; result shown as small chips (model, size, time); your settings are remembered; the list no longer jumps to the top after every click; a size with both width and height keeps the picture's proportions (never stretched); a result over 120 megapixels is said up front; clear messages for files that are not pictures. Spacing fixed for Photoshop 2019-2021 panels.
- **Less clutter, plainer words**: the Model Library has a filter (All / Photo / Game art) and a **Commercial use only** switch (on at first, so non-commercial models only show when you ask for them); the Upscale model cards show one short line (the full text on hover); Change camera says **Turn / Height / Zoom**, **Copies**, **Background**, **Same character** instead of Azimuth / Elevation / x1 / BG / ∞.
- **Change camera, more accurate**: new **Accuracy check** switch (on at first). Before generating, the AI notes the layer's one-sided features (a sword in one hand, a patch on one shoulder) and puts them in the brief, so left / right stay right. After each picture a **second AI** compares it with your layer - right side? not a mirror? the same character? - and when it is wrong the picture is made again **once**, with the reason; the card then says what the check found. Under a finished picture: **Not right?** with **Wrong side / Mirrored / Character changed** - one tap makes that picture again with that reason. Costs about 30 s and a little AI usage per picture; switch it off and everything works as before. One sheet (turnaround) is not checked.
- **Change camera, improved**: finished pictures show right in the progress card (tap = open in Images); in the big PS Buddy window it uses the whole window in two columns (picture + globe left, controls + prompt right) instead of one stretched column - the Photoshop panel stays as it was; smoother buttons.
- **Models update themselves**: about once a day PS Buddy looks for a newer tested model list on the update site; a new model is downloaded, its checksum checked and tested first - until then the current one keeps working.
- **Careful with Photoshop**, like AI Cutout: it looks how much of the graphics card is free, works in tiles that fit, never takes the whole card, gives it back right away, and finishes on the processor when the card is full.
- **Small**: it shares the AI with AI Cutout - with AI Cutout installed it adds only about 0.25 GB.
- **Big view**: from the Photoshop panel, open Upscale in the PS Buddy window - steps on the left, a big picture on the right.
- New for Claude / Codex / Cursor: `upscale`, `upscale_models`, `upscale_status`, `upscale_setup`.

**Codex repairs itself (no more "Not signed in" that is not true)**
- **Fixed: Codex looked signed out and "Sign in with browser" only flashed a window.** The real cause: a Codex update that ran while Codex was in use left Codex without its program file (codex.exe) - "Missing optional dependency ... Reinstall Codex". Codex then could not start at all.
- **Repairs by itself**: when Codex (or Claude Code installed with npm) cannot start, PS Buddy installs it again by itself (1-2 minutes) and checks the sign-in. Your sign-in stays. Sign in repairs first instead of flashing a window; a reply that failed this way starts the repair too. A **Repair Codex** button is there if it ever needs you.
- **Never shown as signed out** when Codex only could not start.
- **Safe updates**: the weekly AI tools update never replaces Codex / Claude Code while one of them runs (it waits a few hours), checks they still start afterwards, and repairs them at once if not. PS Buddy itself starts no Codex while it is updated.

**Claude sign-in: paste the code in PS Buddy**
- When the browser shows **Authentication code - Paste this into Claude Code**, paste it into the new box on PS Buddy's sign-in card (or press Enter) - no terminal needed. A wrong or expired code is reported.

**Codex models, like the Codex app**
- The AI button now lists **Codex's own models** (for example GPT-6.2 Sol, GPT-6.2 Astra, GPT-5.6 Sol) - read from Codex itself, so new models show up without a PS Buddy update.
- **Effort slider**: each model's own efforts (e.g. Light ... Ultra) on a slider, with the model's default marked and a reset arrow. A model that does not offer the picked effort uses its own default.
- The AI button shows the model and the effort, e.g. "GPT-6.2 Sol  Ultra".

**AI Cutout on 4 GB graphics cards and on the processor**
- **Fixed: AI Cutout would not install on some PCs** ("The models did not download or start" at 86%). On cards with 4 GB (like a GTX 1050 Ti) Photoshop keeps 2 GB, and the AI ran out of graphics memory during its test. The GPU version is now picked only for cards with 6 GB or more; smaller cards get the CPU version.
- **CPU version means the processor**: when the CPU version is chosen, AI Cutout and Upscale never use the graphics card, even if a GPU build of PyTorch is already on the PC.
- **No more out-of-memory errors**: if the graphics card fills up during a cut-out (Photoshop or another app took it), that cut-out is finished on the processor - the same quality, slower - and PS Buddy says so. The next cut-out tries the card again.
- **Photoshop closing by itself during a cut-out**: when the PC is short of memory, the AI now lets its models go before Photoshop places the layers (the next cut-out loads them again, a few seconds slower), and many or big cut-outs are placed in a few smaller steps instead of all at once.
- **A fairer install test**: it now cuts two known shapes by their boxes. Before, it had to find them by itself, and on the processor it sometimes found only one - that stopped the whole install although the AI worked.

**Updates from GitHub and GitLab**
- PS Buddy now looks for updates on **both**: GitHub first, then GitLab. It installs the newest version it finds; if one site is down or a download is damaged, the other one is used.
- **PUSH-TO-BOTH.cmd** (Mac: `Push-To-Both.command`): one double-click sends a new version to GitHub, then to GitLab, and shows both results at the end.

## v1.7.2 — AI Cutout: no crash, no slow-downs, a preview first - and a livelier PS Buddy
**AI Cutout**
- **Fixed: Photoshop could crash right after a cut-out.** The AI kept about 4 GB of the graphics card after it was done, so Photoshop had almost none left while placing the layers. Now it hands the card back before the layers are placed (measured: 0.05 GB left) and never takes more than the card minus 2 GB.
- **Fixed: a cut-out sometimes took minutes.** Photoshop often holds 3 GB or more of a 6 GB card; when the AI asked for more than was free, Windows moved the work to slow shared memory (a 15-second cut-out took 3 - 5 minutes). Now the AI looks first: enough room - the card; a bit less - the card at a smaller size; not enough - the **processor: the same quality, slower, and it tells you why**. If the card fills up half-way it finishes on the processor instead of crawling.
- **Show me first** - the cut-outs appear as a preview; nothing touches your document until you press **Place in Photoshop** (or *Try other settings*). *Place directly* is still there.
- **Split all** (was *Everything*) - things that touch come apart (a jelly cat and its mould: 2 layers), and each keeps the best edge: BiRefNet's reading of the whole picture is shared out between the things SAM found.
- **Busy pictures** - a shelf row with its toys is no longer cut out as one thing: on the 12-toy shelf all 12 toys now come out on their own (before: 7 cut-outs, two of them whole rows).
- **The Fast mode is gone from PS Buddy** - every cut-out gets the best edges. (Fast left a patch of a gradient background around some things. `ai_cutout(refine='off')` still exists for scripts.)
- **The steps and a bar that moves** - Read, Find, Edges, Place light up one by one; the bar never looks stuck.
- **Analyze** - bigger previews and a clear tick on what is selected.
- **One failure no longer switches the best edges off** for the rest of the session, and the cut-out that missed them tells you why.
- **Photoshop stays smooth during a cut-out** - the AI normally uses at most half of the processor.
- **The detector (RF-DETR) is used only when you name a kind of thing** ("cut out the cat", or *Find: People, animals…*). On game art it found nothing SAM had not found - the same cut-outs, 4 - 6 s faster without it, and it no longer calls a sheep a "teddy bear".
- **A thin strip along the picture's edge** (a frame, a border) is no longer cut out as a layer.
- New for Claude / Codex / Cursor: `ai_cutout(place=False)` then `ai_cutout(from_dir=out_dir)` places the same cut-outs without running the AI again.

**Every AI looks closely - like Claude**
- **New tool `view_details`** - in one call it zooms into the parts that are easiest to get wrong (hair, fur, twigs, gaps, outlines) and returns an overview with numbered boxes plus one enlarged picture per box; cut-outs come on black and white side by side, so light halos and left-over background both show. `regions=[...]` re-checks exactly the spots that were fixed.
- **The same careful habits for Claude, Codex, Cursor and Antigravity** - after every cut-out, mask, trace or build: zoom in, compare with the original where unsure, fix the exact spots, check again (up to 4 rounds), and only then say it is done. Codex used to look once at the whole picture, fall back to Select Subject when the first cut missed a part, and call it final with background left in the gaps. Now every AI keeps `ai_cutout`, cuts a missed part (a bag, a pet) on its own and joins it, and never swaps to Select Subject / Color Range for the whole picture. The old "look only at key moments" rule that held the other AIs back is gone.
- **New skill `careful-photoshop-work`** - the way Claude works, written down for every AI: understand first, the right tool for each job (no rough shortcuts), keep the original safe, zoom in and check, fix it the right way (a missed part cut on its own and joined, hair brought back from the original), keep Photoshop responsive, report honestly. Claude Code and Codex get it as a skill; Cursor and Antigravity (which cannot load skills) read it with the new tool `photoshop_playbook()`, which also reads any other skill of this MCP. PS Buddy points all four AIs to it.
- **The pictures every AI looks at now show in the chat** - before, only Claude's zoomed views appeared.

**Projects - like in the Claude app**
- **History › Projects › +** - a project for each game or client: a name and its **memory**: *Default* (it also uses your general memory - how you work, art styles - and the other way round) or *Project-only* (it sees only its own notes, and what it learns stays inside).
- **Instructions and files per project** - "Roblox-like soft colours, 1080x1920 screens", reference images: every chat in the project gets them.
- **New chat in a project**, the project's name above the chat, chats folded under their project, *Show more* after 5 projects. Deleting a project keeps its chats and images.
- **Every chat has a ••• menu:** Pin, Rename, **Move to project** (or *New project…*), **Archive** (an *Archived* list at the bottom, Unarchive brings it back), Delete.

**Images - one library for every picture**
- Not only Codex's generated images: **cut-outs, pictures you attached in a chat and saved copies** too. Search, filters (All · Favorites · Generated · Cut-outs · References · Saved), grid or list, filter by project.
- **Every image has a ••• menu:** Chat about this, Place in Photoshop, Show in folder, Rename, Download, Add to Favorites, Move to project, Delete (into the Recycle Bin).
- **Select several** (the tick) - a bar with Start chat · Download · Move · Delete.
- **Storage** - how much space the images take, per kind; above **5 GB** (2 - 50 GB, your choice) it says *Your storage is almost full - Manage storage*, where Clear empties cut-outs, attached pictures or chat screenshots into the Recycle Bin.
- **Save folder** - Download copies go to *Pictures\PS Buddy*; **Change folder…** picks another one (Settings › Images & storage).

**Art direction - per game, by genre**
- **Art direction per project: Auto / Always / Off** (chosen when you make the project, changeable in its settings). **Auto** (default): art direction only when you build UI - screens, popups, buttons, HUD, shop; icons, screenshots and photo edits stay normal. No kit yet? For the first UI job the AI picks the closest genre style itself, builds in it and saves it as the project's kit (it tells you in one line, no question). **Off**: a normal project. A new project no longer opens its settings by itself (••• next to it).
- **Game Style Kit** for every project: colours (named swatches), title and body fonts, button style (corners, gradient, outline, 3D bottom lip, gloss, shadow), panel / popup style and title text (outline, shadow) - with a live preview in the project. Every chat in the project builds in it.
- **Three ways to make it:** *Start from the genre*, *Read the open PSD* (its main colours, fonts and text outlines), or **✨ Make art direction**: the AI writes the brief (3 style pillars, 2 things to avoid), fills the kit, checks your fonts (free Google Fonts links for missing ones) and builds a sample button + popup for you to approve.
- **11 genre playbooks** (hyper-casual, puzzle / match-3, idle, party / runner, makeover / ASMR, home design, board / Ludo, RPG / mid-core, kids, satisfying / antistress, casino): palette, free fonts, buttons, panels, shapes, icons, kind of UI, screen workflow, what to avoid - in the skill, and as `genre_playbook` for every AI.
- **Apply to the selected layer:** Button, Panel, Title text, Body text - editable layer styles in one click.
- Tools: **Art direction** opens the kit of the chat's project. New MCP tools: `genre_playbook`, `style_kit_get`, `style_kit_save`, `style_kit_from_document`, `style_kit_fonts`, `style_kit_apply`.

**Component library**
- **Tools › Save as component** - the selected layer or group (a button, a popup frame, an icon, a bar) is saved as a small PSD with a preview, with its kind and project; every layer stays editable.
- **Images › Components** - Insert as a Smart Object (copies stay the same) or **as editable layers**; the AI can also change its texts while inserting (`component_insert(text={"BUY": "PLAY"})`). New MCP tools: `component_save`, `component_list`, `component_insert`.
- Skills learned from game-art guides: UI kinds / principles / design process, game asset optimization (2D, playables, Spine, 3D), and AI in game art production.

**Settings**
- **Time** on messages: *Auto* (like this computer), *12-hour* or *24-hour*.
- **Reset PS Buddy** (Advanced) - back to a fresh install: chats, projects, memory, the extra accounts added in PS Buddy, settings and attached pictures go; your images and the AI Cutout pack stay. Optionally signs Claude, Codex and Cursor out of this PC too. It asks first.

**Final polish**
- **Easier to read:** a project's settings fold into sections (Art direction, Instructions, Files, Memory, Delete) with a one-line summary each; the Images buttons have names (**List / Grid**, **Select**); the selection bar fits on one line; **Tools** is a two-column grid; a short hint explains Projects and Images the first time (close it once, it stays away).
- **Livelier:** menus pop in, a project's chats and folded sections slide open, a picked image and a new favourite pop, the storage bar fills.
- **Faster zoom check:** `view_details` lets Photoshop shrink big documents to 4096 px before saving - measured on a 6000 x 8000 document: 19.7 s -> 2.2 s per look.
- **Tidy:** old temporary files are cleared at start (what the AI looked at, zoom previews, exported sources, Analyze-only folders after 7 days, PS Buddy's own trash after 30 days). Cut-outs, images, chats and components are never touched.

**PS Buddy, everywhere**
- **Fixed: a bracket at the start of the message box while typing** - it was the new focus outline; the message box has none again.
- **Setup shows no web link** - the GitLab link is gone from the last Setup page and from Windows' *Installed apps*. Automatic updates are not affected.
- Buttons, menus, tabs and tool cards answer when you touch them (a soft lift on hover, a press on click); windows, menus and messages slide in instead of blinking; the send button and the main buttons have a little depth. Quick (0.1 - 0.2 s), and switched off when Windows is set to reduce motion.

## v1.7.1 — Cut out objects: a tool of its own, a progress bar, and two real fixes
- **Fixed: the Cut out button did nothing.** On a real install PS Buddy was not allowed to call the AI Cutout tool (it was missing from the helper's list of Photoshop tools), so **Cut out** never started. It works now - and a new test goes through the real path so this cannot slip through again.
- **Fixed: asking in the chat hung.** `ai_cutout_status` could wait for minutes and then fail (it handed the connection to a child process on Windows). It answers at once now.
- **Fixed: old code after an automatic update.** Installs made with Setup.exe 1.6.8 - 1.7.0 could keep running old compiled files after an update. PS Buddy and the MCP now clear them once when the version changes, and new installers compile the app so Python checks every file.
- **Best quality for a character on a plain background** (most game art): BiRefNet reads the **whole picture** - SAM is not asked, so flying hair, fur and feathers are no longer clipped or left with grey smudges - and then reads the soft band again from enlarged tiles, so single strands come out sharp. The character is **one layer** (a chicken used to come apart into head, wing, body). About 15 - 20 s on a GTX 1660, about 3 GB of graphics memory. Things that do not touch are still separate layers (a sheet of bears); two things that touch come out as one - pick **Find: Everything** to split them.
- **Best quality is always the default** - *Fast (rough)* is a choice for one sitting and is never remembered.
- **Better edges: BiRefNet.** Things on a background (a photo, an AI picture, a scene) now get their real edge from **BiRefNet-matting** - no blurry halo around ears and horns, clean hard rims on objects. Art that is already transparent keeps its own exact edge. If BiRefNet and SAM disagree about an object, or the graphics card has too little memory, the old edge is used. **Edges by: Best quality / Fast** switches it per cut-out.
- **Much faster.** Finding the objects was the slow part (20 - 50 s on a picture with a background); it now takes 1 - 3 s. On a GTX 1660: a character on a plain background about 2 - 3 s, a big 2160 x 2708 picture about 7 - 10 s (it was about 50 s). Big pictures are searched on a smaller copy; only the edges are made at full size.
- **No more junk layers from a transparent sprite** - patches SAM left out of a sprite go back into it (a character used to come with 3 extra layers of skin patches).
- **No more hair-thin cracks** inside an object that was put together from parts (the toaster's shell and body), also with Fast edges.
- **Analyze the picture first** - the AI shows what it found (a small preview of each thing), suggests the main ones, and you tick what you want - or type it ("the cat"). Something it does not know by name goes to the AI in the chat. New tool for Claude / Codex / Cursor: `ai_cutout_analyze`, then `ai_cutout(analysis, pick)`.
- **AI models update by themselves.** The list of models (`ai_models.json`) comes with every Photoshop MCP update; when it names a newer model the pack downloads it quietly in the background (cut-outs keep working meanwhile). Only versions tested with that release are used - the exact files are pinned.
- **Tools › Cut out objects** - the AI cut-out is now a tool of its own in the **Tools** tab (it left the **+** menu).
- **Progress bar with the time** - while it works you see the step (reading the picture, loading the AI, looking, cutting the shapes, cleaning the edges, placing the layers), the percentage and the seconds. Afterwards the window shows how long the last cut-out took.
- **Optional, and you are asked** - after the first-run steps PS Buddy asks once whether you want the AI pack (with its size and your free disk space). **Not now** installs nothing. **Remove the AI pack** is right in the tool's window (and still in Settings).

## v1.7.0 — AI Cutout: free, local object cut-outs
**Cut objects out of any picture into clean layers - with free AI that runs on your own PC** (no cloud, no account, no key).
- **Cut out objects** in PS Buddy (1.7.1: **Tools › Cut out objects**) - from the whole picture, the active layer or a **Selection** (draw a rough marquee / lasso around one thing: only that is cut). The button works **offline**; or just ask in the chat: "cut the characters out of this picture", "cut out only the cat".
- Every object becomes **its own layer with a layer mask**, exactly where it was, in an *AI Cutouts* group. Paint on the mask to fix an edge; one Ctrl+Z takes it all back. The transparent PNGs are kept too.
- **SAM 2.1** for pixel-exact masks, **RF-DETR** to find and name everyday things, **ViTMatte** for **fur and hair** (the strands stay, no white halo). Characters on a plain background, sprite sheets, photos and busy scenes all work; touching objects come apart.
- The layers always go back into the document the picture came from, even if you switch documents while it works.
- Runs on the **NVIDIA GPU** when there is one (about 5-25 s a picture), otherwise on the processor (slower).
- **Optional pack** - nothing is added unless you install it: **Settings › AI Cutout › Install**. It checks the disk space first (GPU ~5.5 GB, CPU-only ~2.3 GB), shows the progress, continues where a stopped install left off, and **Remove** frees the space again. Nothing runs in the background; the AI quits after 2 idle minutes.
- For Claude / Codex / Cursor: new tools `ai_cutout`, `ai_cutout_status`, `ai_cutout_setup` (installing asks Allow first).
- Updates keep the pack and no longer copy it into the backup.

## v1.6.10 — A small clean-up
- **Dock left / Dock right** is gone from **Settings › Window** in the PS Buddy app: PS Buddy no longer moves or resizes the Photoshop window. **Always on top** stays.

## v1.6.9 — Sign in with your browser, a friendlier PS Buddy
**Sign in with browser** - no terminal window, no commands, like signing in to Claude Desktop.
- If Claude, Codex or Cursor is not signed in, PS Buddy says so under the chat box and shows **Sign in with browser**. One click opens the sign-in page in your browser; PS Buddy notices by itself when you are done and shows **Signed in as you@…**.
- Typed a message while signed out? It waits, and is sent by itself right after the sign-in.
- If the browser did not open, the card has the sign-in link to open it yourself. Old Claude Code versions still use the terminal way.
- **Settings › Accounts** shows who is signed in, with **Sign out** and **Sign in with browser** for every account.

**First start: 3 easy steps** - 1) pick your AI (with whether it is installed and signed in), 2) sign in with the browser right there, 3) try a first message on your open PSD.

**Fixes itself when Photoshop stops answering** - a "Photoshop did not answer / is busy / a dialog is open" error now has a **Fix it** button (reconnects to Photoshop). In Ask mode PS Buddy reconnects and tries the message once more by itself.

**Friendly errors** - plain words and one clear button (Sign in with browser, Fix it, Try again); the technical text is folded under **Details**.

**Undo these changes** - a clear button on every Do reply that changed your PSD (it was "Revert").

**Stop** - right on the working card while a reply runs. What is already done stays, and Undo takes it back.

**Fixed:** the "A new version is ready" window from 1.6.8 could open without its layout (plain text in a corner).

**Before / After** - after a Do reply PS Buddy shows your document before and after, with a slider to drag and compare. Small pictures, the last 80 are kept; turn it off in **Settings › Do mode**.

## v1.6.8 — A real installer, PS Buddy in its own window, updates like a normal app
**Windows: `Photoshop-MCP-Setup.exe`** - a normal installer (about 55 MB) instead of a script window.
- Everything is inside: Python 3.13 (the official build, signed by the Python Software Foundation) and all libraries, so nothing is downloaded with pip and the install takes well under a minute.
- No admin rights. Choose what to install: Git, Node.js, Claude Desktop, Claude Code, Codex CLI and the Cursor CLI are checkboxes, and each is only installed if it is missing.
- Start menu: **PS Buddy**, **PS Buddy - Check everything** (Doctor), **Check for updates**, **Repair**, **What's new**, **Logs folder**, **Uninstall**.
- Listed in **Settings › Apps** with its version and icon. Uninstall removes the Photoshop tools from Claude, Codex, Cursor and Antigravity and asks whether to keep your chats.
- Installs over an existing copy (from Setup.cmd too): your settings, chats and accounts stay. Smaller and faster: no test folders, no OpenCV video DLL, precompiled files.
- Setup.cmd and the Mac setup still work as before.

**PS Buddy in its own window** - the same chat outside Photoshop, next to the panel or instead of it.
- A **PS Buddy** icon in the Start menu and on the Desktop (or **Settings › Open PS Buddy in its own window** from the panel; `Open-PS-Buddy.bat` / `.command`). It opens as an app window (Microsoft Edge or Chrome in app mode, with its own small profile) - nothing extra is installed.
- Same helper, so chats, settings, accounts and updates are shared, and both can be open at once.
- Works while Photoshop is closed (chat, history, skills, Settings); it says "Photoshop is not open" and never starts Photoshop by itself.
- **Settings › Window** (Windows): **Always on top**. The window remembers its size and place.
- Smooth in its own window: sheets and menus ease in, a wide window keeps the chat a readable column.
- The installer lets you choose: **PS Buddy panel inside Photoshop** and / or **PS Buddy app**.

**Updates like a normal app:**
- When a new version is ready, PS Buddy shows **"A new version of PS Buddy is ready"** with **What's new**, then **Update now**, **Remind me in 1 hour / tomorrow / next week** or **Skip this version**. Never on top of a running reply.
- After the update, **"Updated to …"** shows once what changed since your old version.
- **Settings › Updates** is no longer hidden under Advanced: Check for updates, Update to …, What's new, **Download updates automatically** and **Install updates without asking** (off by default: PS Buddy asks first).
- The release page and the update window show this version's part of CHANGELOG.md.

**Also:** OpenCV stays on 4.x (the 5.x build is twice the size and untested here).

## v1.6.7 — Spine moves out, a lighter panel, cleaner Codex runs
**Spine is no longer built into Photoshop MCP** - it has its own Spine MCP now.
- The built-in copy (`spine-mcp/`, 103 presets) is gone, and so are PS Buddy's **Tools › Spine presets** and the
  *Spine MCP in chats* switch. PS Buddy chats no longer load any Spine server.
- On install / update the old built-in copy is unregistered from Claude Desktop, Claude Code, Codex, Cursor and
  Antigravity and its folder is deleted. Only entries that point **into this install's `spine-mcp` folder** are
  removed - never by name: the separate Spine MCP also registers as `spine-mcp`, and it, its skills and the rigs in
  `spine-data/` are left alone. (Until 1.6.6 every reinstall or update could re-point a `spine-mcp` entry to the
  built-in copy.) The uninstaller follows the same rule.
- `spine_parts_from_layers` (Photoshop layers → Spine parts + layout) stays, but **never runs without your yes**:
  called without `approved=true` it only reports what it would cut and asks a Yes / No question - in every chat,
  also a Spine chat that suggests cutting the art in Photoshop. Nothing is written before the yes. In PS Buddy it
  shows an Allow / Deny card.
- Setup's computer check no longer lists Spine.

**Photoshop stays smoother with PS Buddy open:**
- The panel's document check uses ActionManager instead of the DOM (`layers`, active layer, selection): about
  **150 ms → 4 ms** per check on a 500-layer PSB, and it runs at most every 10 s while you use the panel
  (was 2.5 s), every 30 s otherwise, every 2 min when idle - still at once when you switch or save a document.
- The weekly AI-tools update (winget / npm downloads) waits until Photoshop is closed.

**Codex runs in PS Buddy switch off the user's Buddy, CodeAgentSwarm and Spine servers** for that run only
(`-c mcp_servers.<name>.enabled=false`; your Codex config is not changed) - as Claude runs already did. Their hooks
and tools broke PS Buddy chats.

**Clearer error cards:** "model is not supported when using Codex with a ChatGPT account" → pick another model
(button opens the AI menu); a broken hook another app left behind ("cannot find the path") → what it is and how to
remove it.

## v1.6.6 — one-click setup that checks the computer, weekly AI-tool updates, Mac one-click
**The setup looks at the computer first and installs only what is missing** (new `prereqs.py`):
Photoshop, Python, Git (+ Git Bash on Windows), Node.js, Claude Desktop, Claude Code CLI, Codex CLI, Cursor (app + CLI),
Antigravity and Spine are checked and shown as a table.
- Missing Git, Node.js and Claude Desktop are installed with winget (Windows) or Homebrew (Mac; Homebrew itself is
  installed first when missing). Claude Code and Codex follow, each with its sign-in window. The Cursor CLI is
  installed only when the Cursor app is on the computer. Photoshop, Antigravity and Spine are only reported.
- `Photoshop-MCP-Setup` installs without asking; `Install-Windows.bat` / `Install-Mac.command` ask one question;
  an automatic update installs nothing new. A summary closes the setup; details go to `~/.psbuddy/setup-log.txt`.
- Windows: when Git is there, `CLAUDE_CODE_GIT_BASH_PATH` is saved for the user, and PS Buddy passes Git Bash to
  every Claude run, so "Git Bash wasn't found" no longer blocks Claude's tools. If Git is missing, the error card
  says how to fix it.
- **Mac one-click setup:** `Photoshop-MCP-Setup-Mac.zip` (a zip keeps the `.command` runnable after download).
  It installs into `~/Applications/Photoshop-MCP`; `Install-Mac.command` now installs Python itself (Homebrew)
  instead of only opening python.org. Both GitHub and GitLab releases attach it.

**Ready for a public repo:** no personal folder paths in the docs (placeholders instead), Spine's settings file (it
can hold a Gemini key), its workspace and PS Buddy's token files are never committed, uploaded or put in a release,
and third-party tutorial images were removed from the painting skill. A new check (`test_public_clean.py`, in both
GitHub and GitLab pipelines) stops a release if a user folder, key, token or private email ever gets in.
The README shows the same on GitHub and GitLab: its pictures are in the repo and release links are full addresses
(the check also stops a release if a README picture or link is missing).

**Home is GitLab:** downloads (README links, release badge) and automatic updates now come from
https://gitlab.com/teamaq416/photoshop-mcp. GitLab's pipeline runs only for a release tag (or *Run pipeline*), each
test gets up to 3 tries on GitLab's shared machines, and the release step uses GitLab's current `glab` image.

**AI tools update themselves once a week** (new `cli_updater.py`): Claude Code, Codex and the Cursor CLI are updated
the way they were installed (winget, Homebrew, npm, or their own `update`), only while PS Buddy is idle.
Settings › Advanced › Updates: **Update AI tools every week** (on by default) and **Update AI tools now**.

## v1.6.5 — Cursor in PS Buddy, several accounts, Cursor setup, newer Spine MCP
**Cursor is the fourth AI in PS Buddy** (next to Claude, Codex and Antigravity; listed when the Cursor CLI
`cursor-agent` is installed).
- Runs the Cursor CLI in print mode (stream-json, live text). Its own models come from `cursor-agent models`; Cursor
  has no Effort setting, so the picker hides it. Chats continue with `--resume`.
- Safe by default: each run gets its own `.cursor/mcp.json` with the Photoshop servers (and Spine, if on) carrying PS
  Buddy's gate, so **Ask** stays read-only and **Allow / Deny** cards work as with Claude; `.cursor/cli.json` allows only
  those tools and denies every shell command, file write and web fetch. Never `--force`. The file with the run's token
  is removed after the run. Runs happen in PS Buddy's own folder, never in your PSD folder.
- Windows: started through its bundled `node.exe` + `index.js`, because Cursor's `agent.cmd` launcher drops quotes from
  arguments. **Sign in to Cursor** opens `cursor-agent login`. Usage left says Cursor does not share its limits.
- Test: `tests_psbuddy/test_cursor_provider.py` (fake CLI in Cursor's documented event format).

**Accounts: keep working when an AI hits its limit.**
- Settings › **Accounts**: add more Claude and Codex sign-ins with a name (e.g. *Office*, *Personal*). Each account is
  its own Claude Code / Codex folder (`CLAUDE_CONFIG_DIR` / `CODEX_HOME`) inside PS Buddy's data folder; your normal
  sign-in stays *Default*, so nothing changes until you add one. Adding opens the sign-in for that account only.
- When a reply fails on a usage limit it offers **Continue with <account>**: one click switches and sends the same
  message again there. The chat's conversation file is copied to the new account so the AI resumes where it stopped;
  if it can't be found, the next message carries a short recap of the chat instead.
- The AI button lists the accounts too; usage left, sign-in checks and Collaboration image jobs follow the picked
  account. Your settings and skills (never sign-ins, chats or history) are copied to every account and kept in sync.
- Test: `tests_psbuddy/test_accounts.py`; panel: `tests_psbuddy/test_panel_cursor_accounts.py`.

**The installer sets up Cursor** on Windows and macOS whenever Cursor is on the computer (nothing to choose; computers
without Cursor are skipped and no Cursor folder is created). Cursor gets the same 3 servers as Antigravity -
`photoshop`, `photoshop-design`, `photoshop-motion` (all tools, one Photoshop) - plus `spine-mcp` when the Spine
editor is installed, in its global `~/.cursor/mcp.json`, shown under Cursor › Settings › MCPs as "User". Your other
Cursor servers are kept, an older Photoshop entry is replaced and the file is backed up first; a broken `mcp.json` is
never overwritten. **Uninstall** removes these Cursor entries too, only the ones that point to this folder.

**Updates from GitHub, GitLab or both.** The updater is no longer GitHub-only: `update_repo.txt` (and Settings ›
Advanced › Updates › *Update from*) takes GitHub (`owner/name` or a link), GitLab.com and self-hosted GitLab links,
one per line or comma-separated. All sources are checked and the newest version wins; a site that is down, or a
download whose sha256 does not match, falls back to the next source with that version. Private repos: a GitHub token
and/or a GitLab token (`read_api`), each sent only to its own site. Releases list every source: the building site first,
then `update_sources.txt`; GitLab releases link their files through the API so private projects work with a token.
`PUSH-TO-GITLAB` adds your GitLab link to `update_sources.txt` by itself. Test: `tests_psbuddy/test_update_sources.py`.

**Newer bundled Spine MCP**: registers itself in Claude Desktop, Claude Code, Codex, Cursor and Antigravity, new
skills (`spine-2d-master`, `spine-2d-game-vfx`, `spine-workflow`), `INTEGRATIONS.md`, `verify_clients.py`.

README: Cursor and Accounts in the feature list, what to check after installing, and a copy-paste `mcp.json` for
adding Cursor by hand.

## v1.6.4 — Tokens per chat, faster and lighter
- Every AI reply in PS Buddy shows the tokens it used; the tooltip splits input, cached input, output (and thinking),
  model and, for Claude, the cost at API prices.
- The AI picker has a **This chat** block above *Usage left*: total tokens of the conversation and per AI (Claude,
  Codex, Antigravity); replies from an AI that reports no count are listed as "not counted".
- History shows each chat's total. New MCP tool `psbuddy_token_usage` (chat id or title, limit) returns the same numbers.
- Read from Claude Code's `result.usage`, Codex `turn.completed` usage and app-server `thread/tokenUsage/updated`,
  and Antigravity's result when it includes a count. Test: `tests_psbuddy/test_panel_tokens.py`.
- While the AI menu is open, the chat behind it goes out of focus (soft blur + dim) so the menu stands out; it
  sharpens again as soon as the menu closes. (UXP panels without CSS blur just dim.)

- **Clearer in plain words** (same look): under the chat box one line always says what the selected mode does
  ("Ask only looks and answers. Your PSD stays as it is." / "Do edits your PSD. Revert undoes it."); the start cards
  say *Looks only*, *Edits PSD* or *Saves files* instead of Ideas / Ask / Do / Export, with a tooltip each; the
  template item in `+` reads "Save as template (type something first)".

**Photoshop no longer freezes for minutes on big PSBs.** Cause: the AI looped over every layer with the DOM
(`doc.layers` / LayerSets) inside one `run_jsx`; on a 910-layer UI PSB that took 36 s, 111 s and 184 s, and Photoshop
cannot respond while a script runs.
- New read-only tool **`scan_layers`**: every layer (id, path, kind, visibility, bounds, lock) in **0.56 s on that same
  910-layer file**; `under=` / `query=` / `layer_type=` narrow it, `shared_smart_objects=true` groups Smart Object
  instances that share contents. On all three Antigravity servers.
- `list_layers` and `find_layers` use the same fast scan (same result shape). Inside `run_jsx`, `fs_scan({...})` gives
  the fast list too.
- `run_jsx` does not run a DOM walk over the whole tree on a document with more than 300 layers; it answers with the
  fast way instead (`allow_slow=true` still runs it). PS Buddy and the reusable-smart-objects skill tell the AI the same.
- When one Photoshop step runs longer than 30 s, PS Buddy shows **"Photoshop is busy (1m 10s)"**: it will answer when
  the step ends, don't close it, the file is safe. Test: `tests_psbuddy/test_freeze_guard.py`.
- **A step could hang forever on Windows** (seen: `place_reference_cutout` stuck 10+ min while Photoshop sat idle):
  the first `import numpy` inside a tool call deadlocked on Python 3.14. numpy / cv2 now load once when the server
  starts.
- **Allow on the panel failed with Claude Code 2.1.29x** ("Permission prompt tool returned an invalid result"): the
  approval answer went back with an extra structured copy that newer Claude Code reads instead of the text. It now
  goes back as one plain text block, so Allow works again for Spine tools, commands and file edits.
  Test: `tests_psbuddy/test_perm_prompt.py`.
- **Antigravity**: it cancels any tool call after 3 minutes with a bare "deadline exceeded" while Photoshop keeps
  working. Its servers now answer at 150 s with what is going on (Photoshop still busy: don't repeat, don't press keys,
  wait and check), and the AI is told to keep each script on a big PSB small. `hotkey` also takes `key='Escape'` or
  `keys='ctrl+z'` (Antigravity sent that shape and got a validation error).

**Faster and lighter on every PC.** Measured on a real Windows PC with Photoshop 26.9 and a 635-layer PSB, and on 9 MB of real chats.
- **Every AI request starts ~0.3 s faster** (1.65 s -> 1.34 s per MCP server start, x3 for Antigravity): pyautogui and
  everything it pulls in (tkinter, mouseinfo, OpenCV) now load only when an old mouse tool is used.
- **Chats are ~11x smaller on disk** (two real chats: 9.2 MB -> 0.8 MB): the screenshots the AI looked at are saved
  once as image files in `chats/img` instead of base64 inside the chat, which was rewritten on every save. Older chats
  are converted once in the background; deleting a chat deletes its screenshots.
- **History search no longer stalls the panel**: it used to parse every chat file (tens of MB) on each key press; the
  text is now cached until a chat changes (first search ~10 ms, then <1 ms).
- **Long chats say so**: when the AI rereads more than ~60% of its context window every reply, the reply offers
  *+ New chat* (memory and files stay). Uses the real per-call context size from Claude / Codex.
- Fix: the 2.5 s theme check wiped the blur behind the open AI menu (it replaced all body classes).
- Checked and left as is: the panel's document poll costs ~40 ms (the ActionManager variant tried was 520 ms).
- Test: `tests_psbuddy/test_perf.py`.

## v1.6.3 — Public on GitHub under the MIT license
- New README with a banner, the Ask / Do diagram, "Try saying" cards and real panel screenshots.
- `MAKE-PUBLIC-REPO.cmd` makes this repo public once: optional author-email cleanup of the history (backup first),
  description, website and topics. `PUSH-TO-GITHUB.cmd` publishes new versions as before. Both push scripts always commit with the GitHub noreply address.
- Updates need no GitHub token any more (the installer only asks for one with `PSBUDDY_ASK_TOKEN=1`, for private forks).
- Screenshots of other games were removed from `game-ui-editable-psd`; put your own in `assets/ui-reference/`.

## v1.6.2 — Spine presets as a card grid, lighter install, GitHub CI fix
- **Tools › Spine presets** is now a card grid: a big animated preview on every preset (new outlined mascot, blob
  and coin art, framed tighter), the name and a Loop / 1× tag; the description and the exact prompt it writes are on
  hover.
- **Local AI (Ollama) removed** to keep the MCP light: no offline setup step, no extra shortcuts. A saved "Local"
  AI choice falls back to Claude.
- **GitHub CI fixed**: files pushed from Windows lost their "run me" mark, so the Antigravity tests got
  "Permission denied". The workflow now restores it and `PUSH-TO-GITHUB.cmd` records it on every push.
- Flat hover states for the main buttons (no 3D); PS Buddy panel and helper versions now match the release.

## v1.6.1 — Spine MCP inside, Google Antigravity, everything in one folder
- **Tools › Spine presets**: a new tile lists every ready Spine preset from the bundled Spine MCP - 103 in 6 groups
  (character animations, one-bone motions, UI & object motions, game effects, ready scenes, particles), each marked
  Loop or One shot with what it does and a small animated preview rendered from the real Spine result (mascot rig
  for character / bone motions, a coin for UI motions, the effect's own rig for FX - `tools/make_spine_previews.py`).
  Tap one and the request goes into the chat in Do mode (hover shows the exact prompt) for the AI to build in your
  Spine rig. The VFX list is only Photoshop Timeline effects; its character group is now just "Character".
- **20 new ready VFX (29 in all), grouped in the Custom list**: Hits & actions (+ explosion, lightning strike, shield
  bubble, heal aura), Fire, water & smoke (fire / flame loop, water splash, rain, rising smoke), Particles (+ fireworks,
  bubbles, snow), Rewards & UI (+ 3-star rating, button glow, heart pop), Loading (loading bar, spinner, loading dots),
  Magic (+ portal) and Character (cartoon idle and jump with squash and stretch). All native shape layers in the
  Photoshop Timeline, seamless loops, nothing exported before you approve.
- **More Spine presets**: character actions for `spine_animation_preset` - walk, run, attack, celebrate, dizzy, fly,
  sleep, charge (loops) and die, land (one-shots); UI / loading object motions - spin_loop (spinner), loading_bounce,
  glow_pulse, wobble, swing; and looping game effects - fire, smoke_column, bubbles.
- **New look for PS Buddy**: a calmer, more modern panel. Softer backgrounds, an indigo user bubble without tails,
  AI replies on a bordered card, a composer that glows indigo in Ask mode and amber in Do mode, bordered idea rows,
  settings rows and tool tiles, and rounded floating menus with a shadow. The light theme gets the same polish.
- **Cleanup**: 18 unused style rules and two unused icon files removed; the panel's near-identical greys are merged
  into one 19-step scale (286 colours down to 163), so the panel stylesheet is smaller and consistent.
- **PS Buddy works with Google Antigravity**: Antigravity is now a third AI in the picker next to Claude and Codex,
  with its own model list read live from `agy models` (Gemini 3.8 Flash, Claude Sonnet/Opus 4.6, GPT-OSS ...). It
  runs the Antigravity CLI headless (stream-json in/out, conversations resume), uses the Photoshop servers the
  installer registered in Antigravity, and those servers inherit PS Buddy's gate - so Ask mode stays read-only and
  risky steps still wait for Allow on the panel. Each run allows only the Photoshop (and Spine) tools; shell commands
  and file edits are refused with a clear message. Effort maps to low/medium/high; Gemini slugs that carry their own
  effort keep it.
- **CodeAgentSwarm stays out of PS Buddy**: CodeAgentSwarm writes a 'call check_active first' rule into the global
  CLAUDE.md and registers its task server for Claude Code. PS Buddy runs now skip that section, do not get the
  codeagentswarm-tasks server (and cannot call it), so chats start on the request without that extra step or an
  Allow card for it.
- **Fix: broken MCP servers in PS Buddy's Claude runs** ("Spine MCP disconnected", stray Windows popups): PS Buddy
  now passes only Claude Code's own MCP servers (no Claude Desktop-only ones), skips registrations whose program or
  script was deleted, always uses the bundled Spine MCP (old Spine copies in other configs are ignored; attached only
  when Setup found Spine), and moves Photoshop's own folder to the end of PATH so `node` is the real Node.js, not
  Photoshop's.
- **Usage left in the AI picker**: the bottom of the AI menu shows how much of each AI's plan limits is left -
  5-hour and weekly bars with the reset time - for Claude (the same numbers as Claude Code's /usage, read with its
  own sign-in), Codex (its app-server rate limits, what /status shows) and Antigravity (`agy /usage`, per model
  group). Models with their own limit group get a '% left' tag in the list (e.g. Antigravity's Claude/GPT models at
  0% while Gemini has 99%), red when nearly used up. Refreshes when the menu opens, after every run, or with the
  refresh button.
- **Antigravity is optional and automatic**: Setup registers the Photoshop/Spine MCP in Antigravity only when
  Antigravity (the app or its `agy` CLI) is on the PC, and says if the CLI is missing for PS Buddy. PS Buddy lists
  Antigravity in the AI picker only when `agy` is installed - otherwise the picker stays Claude / Codex.
- **Google Antigravity**: the installer registers the MCP in Antigravity too (`~/.gemini/config/mcp_config.json`,
  or `~/.gemini/antigravity/` on 1.x). Antigravity loads at most 100 tools per server, so Photoshop is added as
  three servers - `photoshop` (core editing, 93), `photoshop-design` (layout/components/export/collab, 93) and
  `photoshop-motion` (animation/VFX/painting/agent/diagnostics, 74) - all 252 tools reachable, all driving the same
  Photoshop (env `PS_MCP_PART`). The bundled Spine MCP (86 tools) is added as-is. Uninstall removes only these.
- **Everything in one folder**: the Spine MCP's settings, workspace and projects now live in `spine-data/` inside
  this install (no more `Documents\Spine-MCP`). An existing Documents folder is moved in automatically on install,
  with every saved path inside projects/checkpoints rewritten so undo and previews keep working.
- Spine in PS Buddy: after every animation build/change the AI shows the rendered frames and offers one-tap
  follow-ups - Live preview (self-refreshing browser player), GIF, or open in Spine. The editor stays closed while
  building (it only opens on request).
- **spine-rigging skill bundled**: the full Spine 3.8 rigging/animation guide (official-example recipes, 3.8 JSON
  format, PSD->Spine rules, Spine.com commands) ships in `skills/`, installs for Claude Code / Codex with the rest,
  and PS Buddy's knowledge answers Spine questions from it.
- Spine bundle: the playable-ad pieces (tutorial_hand / tap_here / end_card scenes and the playable HTML exports)
  are parked for now - nothing is deleted; `SPINE_MCP_PLAYABLE=1` switches them back on. 31 game scenes stay.
- **One package with the Spine MCP inside**: the kit now ships the Spine MCP (86 tools - rigs, 34 game FX scenes,
  character/object/particle presets, physics, playable HTML export) in `spine-mcp/`. The installer looks for the Spine
  editor on the PC: found -> the Spine MCP installs and registers itself (no questions); not found -> it is skipped with
  a note (install Spine, run the installer again, or run spine-mcp\INSTALL.bat later). Uninstall unregisters it too.
- **Two preset families, and a recommendation**: PS Buddy now keeps Photoshop Timeline presets (VFX sprite sheets / GIFs)
  and Spine presets (skeletal, runtime-played, reskinnable) apart, and when an animation request does not say where,
  it recommends the right home in one line and asks before building.
- **Photoshop -> Spine 2D bridge**: new tool `spine_parts_from_layers` exports the open document as Spine-ready
  parts for the Spine MCP - one trimmed PNG per layer, a flattened reference and a layout JSON with the EXACT
  placement from the PSD (no AI guessing), straight into `spine_build_rig`. And when the Spine MCP is installed
  (Claude Desktop), PS Buddy attaches it to Do-mode chats by itself: rig the open character, apply ready Spine
  animations and game FX presets (idle / walk / coin collect / level complete / rain...), open the result in Spine -
  all from the panel, every Spine tool behind the Allow card. Settings switch: "Spine MCP in chats".

## v1.6.0 — Tools: VFX and Adaptive icon, exact references for Codex
- **Smarter answers + follow-up chips**: PS Buddy now puts the direct answer in the first line (details after),
  and when a natural next step exists the reply ends with 2-3 tappable follow-up chips ("Build it in the document",
  "Show it at 48 px") - tap one and it is sent as your next message. Chips appear only under the latest reply and
  never together with question buttons or an approval card.
- **Faster panel, steadier connection**: panel buttons (Export, Adaptive icon, VFX, camera) now go through ONE
  resident Photoshop worker instead of starting a new Python + importing the whole MCP + reattaching to Photoshop
  for every click — repeat clicks skip seconds of startup. When Photoshop is blocked (an open dialog, text in edit
  mode), the next call checks in 4 seconds and says exactly what to do, instead of hanging for minutes again. The
  panel sends a heartbeat, so after sleep or a half-dead connection it reconnects by itself within seconds; and one
  failing action can no longer drop the whole panel connection (it shows a notice instead).
- **Tools icons**: redrawn even simpler — one grey outline + one blue accent each (camera with an orbit arrow,
  squircle with a dot, a single spark).
- **UI clarity**: in the VFX box the amber "Do" chip is now a quiet "Do mode" tag (it looked like a second send
  button); the Adaptive icon sheet says "3 · Export options" so it reads as settings for the one Export button below;
  "start a new 1024 icon · its bottom layer becomes the Background" says what actually happens.
- **Fixes from the release review**: `vfx_export` from the AI now always shows the Allow card (approved=true alone is
  not the user's approval); short colours like `#fff` no longer break the VFX build in Photoshop; a Timeline step that
  fails is reported instead of "play it", and the frame copying can never hang Photoshop; the Adaptive icon sheet shows
  the real problem (not "Ready" / "Done") when the check or export fails; VFX export folder names are made safe
  (`Orb: blue` failed on Windows) and a missing frame PNG gives a clear error; Ask mode can't make `adaptive_icon_check`
  write to another folder; custom VFX canvases are kept to 32-4096 px; `collab_plan_batch` checks every asset before
  saving any (no half-planned batch), clips `ref_bbox` to the reference and refuses a box outside it; Change-camera jobs
  on the API route keep their own brief. Second pass: a missing or unreadable `reference_image` is refused up front
  (no silent text-only brief), reference crops are made before any job is saved (a crop failure leaves no orphan jobs),
  custom `vfx_build` per-frame timing survives into the exported TexturePacker JSON, and a Codex launcher whose
  package was uninstalled is ignored instead of failing with "cannot find module".
- Collaboration Mode: a reference element now reaches Codex as a real image. `collab_plan_batch` takes `ref_bbox` (reference px) and crops it itself; without a crop the whole reference is sent (no more `images_attached: 0`). With a reference the default is `match="exact"`: Codex is told to recreate THAT element (same shape, proportions, colours, details, no redesign) and self-checks against it; `match="style"` keeps the old "new asset in this style". The reference element's proportions are kept.
- VFX: Custom no longer freezes when the ready effects have not loaded (older helper still running); the sheet says to reopen Photoshop. Every new VFX request from the VFX box starts its own chat.

- **Tools › VFX** (third tool): 9 ready 2D game effects — Hit flash, Glow burst, Slash, Smoke puff, Confetti, Sparkle,
  Coin shine, Level-up rays, Magic circle — built the house way (skill `animation-vfx-workflow`): native editable shape
  layers only, one `Frame NN` group per frame, shared `(all frames)` parts, `BG Dark`, Outer Glow (Screen 60%), a full
  white flash frame on impacts, break-up dissolve, staggered particles, seamless loops, 0.04 s frames (25 fps) and a
  0.3 s empty hold at the end of one-shots. It goes straight into the Photoshop Timeline (frame 1 duplicated, only group
  visibility per frame, loops forever) and exports nothing: play it (Window › Timeline, Space), then **Approve /
  Faster / Slower / Smoother**. Only after Approve: transparent PNG sequence + sprite sheet + TexturePacker JSON
  (Unity / Phaser / playables) and / or a GIF on the dark background, checked for frames, delays and loop forever.
  Presets are listed by name; a small live preview shows the effect with your size, frames, speed and colours.
- VFX settings as dropdowns: **Aspect Ratio** (Auto, Square, Landscape 4:3 / 16:9 / 19:9, Portrait 3:4 / 9:16 / 9:19),
  **Max Frames** (Auto, 4, 9, 16, 25, 36, 49, 64 - the sprite sheet grid is always full), **Sprite Size** (64-1024, long
  side), **Speed** (12 / 15 / 25 / 30 fps) and a **Loop Animation** switch (off = plays once).
- **Describe your own effect**: type it ("blue electric orb with crackling bolts...") and *Build with AI* - the AI plans
  the frames by the skill and builds them with the new `vfx_build` tool (every frame as native shapes: circle, ellipse,
  ring, rect, star, sparkle, ray, crescent, poly, smooth, holes, glow, shared parts), in the Timeline, no export.
- MCP tools `vfx_presets`, `vfx_create`, `vfx_build`, `vfx_retime`, `vfx_export(approved=true)` do the same from Claude / Codex.
- The `animation-vfx-workflow` skill ships with the kit and PS Buddy uses it: animation / VFX questions get its hard
  rules (Timeline first, no export before approval) plus the matching timing, phase, motion and recipe notes.
- **Codex found even when its launcher is gone.** An interrupted `npm i -g @openai/codex` update (Codex was running)
  leaves `codex.cmd` renamed to `.codex.cmd-XXXX`, so PS Buddy said *Codex not installed*. Now it finds the installed
  package and runs it with the real Node.js through its own launcher in `.psbuddy\bin` (not Photoshop's node.exe).
- **Tools tab** (was Edit) with a second tool, **Adaptive icon** (Android): every rule on your 1024 × 1024 design
  (683 px visible, 626 px safe circle, 171 px bleed). Set up adds guides + a locked overlay (or makes a new 1024 icon),
  Check shows the icon in every launcher shape (circle, squircle, rounded, teardrop, square) big and at 48 px and
  says what would be cut, Export writes all Android sizes (adaptive layers + XML, legacy + round, monochrome, Play
  Store 512, 1024 masters). Same as MCP tools: adaptive_icon_setup / adaptive_icon_check / adaptive_icon_export.
- **Art direction: mobile game icons** - a new guide (one subject, 1–2 colours, iconic + dynamic, value contrast,
  readable at 48 px, iOS / Google Play / Android adaptive specs, review checklist, building it in Photoshop). PS Buddy
  uses it automatically for icon questions and reviews; new MCP tool **art_direction_guide** gives the same notes to
  Claude Desktop, Claude Code and Codex.
- **Angle type dropdown** (like Photoshop's pickers): the presets sit in one dropdown with a ✓ on the chosen one; in Batch
  mode tick several. New angle types: Back-Right 3/4, Back-Left 3/4, Hero Low 3/4, High Angle, Isometric 3/4.
- **Prompt in short**: the prompt shows as highlights (view, orbit, height, framing, background, same subject);
  **Show more** opens the full text.
- **Live angle preview**: the globe's top-left corner shows your layer as the camera sees it, changing as you move.
- **Progress bar with time** above Generate: elapsed time and about how long is left (learned from your last images);
  in Batch mode one row per angle. Ends with Done + Open Images, or the reason it failed.
- **Batch output: Separate images or One sheet** - One sheet makes a single turnaround image with every ticked view.

## v1.5.0 — Change camera: more accurate, more professional

- **"Photoshop is not running … Operation unavailable" fixed while Photoshop IS open**: with two Photoshop versions
  installed (e.g. 2019 + 2025), the plain `Photoshop.Application` name points to only one of them, so PS Buddy and the
  MCP could not find the other one (error -2147221021). Now every installed Photoshop is tried, the one that is
  actually running first (also found through the Windows Running Object Table, e.g. PS 2019 when every name points
  to PS 2025), and with both open the one the PS Buddy panel is in wins - without ever starting a second Photoshop. If Windows
  blocks it because only one side runs as administrator, the message now says exactly that.
- **New View Angle controls** (like pro multi-angle tools): presets **Front, Front-Right 3/4, Right Side, Back, Left Side,
  Front-Left 3/4, Low Angle, Top-Down** (+ Custom), and three bars with labels under them: **Azimuth** (Front / Right /
  Back / Left), **Elevation** (Low / Eye / Elevated / High / Top, now up to 90° straight top-down) and **Distance** 0-10
  (Wide / Medium / Close, 5 = as the layer is). Click a value to type it; drag, scroll and arrow keys work.
- **Globe preview**: a wireframe sphere with your layer on a card in the middle and the camera on it; drag it to orbit.
- **Batch mode**: tick several views and press *Generate N angles* - one image per view, each with its own prompt.
- **No more left / right mix-ups**: the prompt used to say "right side view" and "turned toward the left" at the same
  time, so Codex sometimes drew the wrong side or the front again. Now one rule everywhere (panel, prompt, angle
  detection): Right Side = the camera moved to the image's right; the prompt says which edge of the original faces the
  camera and where the front points, plus "true 3D, never a mirror of the original". Top-Down is described as a top
  view (which way the front points in the picture), not as a side view seen from above.
- **Codex checks its own picture** once before saving (right side visible? same subject? framing?) and redoes it if not.
- **"BG clear" no longer fails the image**: when Codex returns a white / grey checkerboard / soft gradient backdrop
  instead of real transparency, the backdrop is removed automatically (glass and soft edges are kept) instead of the
  job failing - also for wide shots with a small subject.
- **Distance / zoom survive**: results were cropped to the subject and squeezed into the old layer's shape, so Wide and
  Close looked the same. Camera results now keep their own framing and canvas shape (Images shows the real size), and
  the brief no longer adds "centred with a small margin" rules that fought the chosen distance.
- **Close-ups keep a plain backdrop**: a close-up fills the frame, so a transparent background cannot work there; the
  BG pill says so and the job asks for a plain opaque backdrop. Opaque results are validated too (a tiny result fails
  instead of being blown up).
- **Ref stays the single source of truth**: moving the camera by hand (or Reset) after a reference was detected turns
  Ref off with a note; a detection that finishes after you changed the angle is shown but not applied; only the latest
  reference's answer counts; Batch mode (several angles) leaves the one-angle reference out.
- **Fixes**: a detected distance of 0 (very wide) was read as 5; after a helper restart / update, Generate and Detect
  said "Pick the layer again" - layer exports and references already made are accepted now, and a running Detect no
  longer stays stuck on "…"; a queued job whose layer image was deleted now fails with a clear message instead of
  redrawing the angle reference's character; the globe follows a theme switch.
- **Push to GitHub fixed (Windows)**: `PUSH-TO-GITHUB.cmd` only re-uploaded the last commit of the zip's own Git
  history, so new changes never reached GitHub, it never made the new `v<version>` tag (so no release / no auto-update)
  and it force-pushed over whatever was on GitHub. It now works like the macOS script: its own Git folder
  (`%USERPROFILE%\Photoshop-MCP-github`) that starts from GitHub, copies this folder in (no venv / caches / logs /
  personal settings), saves a commit, pushes `main` normally and tags `v<VERSION.txt>`. Both scripts keep the
  "executable" marks of the scripts when the zip was extracted on Windows (otherwise the release tests fail) and refuse
  to upload a folder older than the newest release. The release also runs the Change camera tests now.
- New developer test: `tests_psbuddy/test_camera_backend.py`.
## v1.4.0 — smooth PS Buddy in every Photoshop, cleaner pen-tool scenes, Codex approvals

- **Codex never works "without Photoshop" silently**: when the Photoshop MCP server did not start for Codex (slow cold
  start after a reboot, broken install), Codex answered "the Photoshop tools aren't connected". Now the server gets
  180 s to start and is *required*: if it still fails, PS Buddy shows the reason and says to run Setup again.
- **Painting works without calibrate_canvas**: `paint_strokes`, `paint_stroke` and `draw_shape` failed with "Canvas not
  calibrated" unless the mouse had been calibrated; now they paint the same strokes with scripted brush strokes (no
  mouse, foreground colour, current brush size, new layer). PS Buddy is told to use native_paint_strokes / shapes.
- **Codex no longer stops at "Reconnecting... 2/5"**: that notice means Codex is retrying a dropped connection by itself
  (up to 5 times); PS Buddy ended the run on it. And a dropped AI connection is no longer blamed on Photoshop ("COM"
  matched "completion"): the hint now says the AI's server / internet dropped and offers the other AI.
- **Cartoon scene rebuilds come out cleaner**: scenes up to 1500 px are traced at 3x; small parts survive (pupils,
  tongues, crumbs - round dots become clean 4-anchor ellipses instead of spikes); no paper shows between shapes (gaps
  between close lines go to the nearest fill) and no colour halos outside the outline (fills stop at the outline's
  outer edge); a small dark fill no longer grows over the teeth / tongue next to it.
- **Pen-tool shapes work in Photoshop 2025 again**: Photoshop 2025 made EMPTY shape layers (invisible) for every traced
  shape, so cartoon / reference rebuilds came out blank there. Shapes are now made the way each Photoshop version wants
  (2023+ first without the old target-path flag, 2019-2022 with it), with the other way as a fallback.
- **Codex asks on the panel too**: with *Allow scripts & files* on, PS Buddy now talks to Codex through
  `codex app-server`, so every command and file change Codex wants shows the same Allow / Deny card as Claude (Codex stays
  sandboxed to the project folder). Older Codex without app-server falls back to the previous one-shot mode.
- **Codex can use Photoshop again in PS Buddy**: newer Codex refused every Photoshop tool ("requires approval, but
  approval policy is never"). PS Buddy now pre-approves the Photoshop tools for Codex; risky steps still ask you in the
  panel (Do mode) and Ask mode stays read-only. Older Codex versions without this setting keep working.
- **Cartoon scene paper grid is found again**: its line finder needed scipy, which the kit does not install, so the grid
  was silently skipped (and the release check failed). It now uses numpy only. The release workflow is pinned to
  Ubuntu 24.04.
- **No developer tests in your install**: the installed kit (Setup.cmd / updates) no longer carries `tests_psbuddy`
  (only the Collaboration check that Test-Collaboration runs), and the installer removes the ones an older version left.
  The tests stay in the GitHub repo, where they run before every release.
- **PS Buddy polishes shapes like a careful artist**: for pen / shape rebuilds it now checks its work against the
  reference (preview + compare + zoomed views of each element), re-traces wobbly edges smoother, swaps parts that are
  really circles / rectangles for exact native shapes and replaces broken outlines with a native Stroke - up to 3 rounds.
- **Red line under spelling mistakes while you type** in the chat box, like every other app: right-click the word for
  suggestions (most likely first), **Add to dictionary** or **Ignore**. Local word list, no AI; common Roman Urdu words,
  links, file paths, sizes like 1080px and BrandNames are left alone. Settings > Advanced > *Underline spelling mistakes
  while typing* turns it off. Suggestions use a word-frequency list from wordfreq (CC BY-SA 4.0).
- **Photoshop no longer freezes when a big PSB opens**: PS Buddy's automatic spelling check read every layer through the
  DOM (font, size, colour, bounds) on each new document, which locked Photoshop for seconds on large files, and its
  result never reached the check anyway. It now reads only the words with Action Manager
  (`export_text_layers(light=True)`), so the check is fast and actually works.
- **Photoshop 2025 gets the same smooth PS Buddy as 2019**: the CEP panel now loads in every Photoshop from 2019 up
  (Window > Extensions (legacy) > PS Buddy). It renders in Chromium, so the rounded edges, inputs and icons look exactly
  like 2019; UXP's renderer could not. The installer removes an older UXP install of PS Buddy so you see one panel.
  The UXP build is still made (psbuddy/dist/PS-Buddy.ccx) and installed only with `PSBUDDY_UXP=1`.
- **PS Buddy on Photoshop 2022+ (UXP) shows up styled again** (checked in Photoshop 26.9): a dangling `body.light`
  selector at the end of panel.css made UXP's CSS parser drop the whole stylesheet (Chromium ignored it), and UXP did
  not load the `<link>` stylesheet. The stray selectors are gone (one was also turning off the right-alignment of
  your own message buttons), and the UXP build inlines only complete rules UXP understands. The header icons were
  invisible too: UXP's SVG renderer does not inherit `stroke` from `<svg>`, so the UXP build copies it onto each shape.
  The message box no longer shows as a black rectangle: Photoshop 2022+ draws a transparent text field black, so the
  fields now use the composer's own (opaque) colour.
## v1.3.0 — Edit tab: Change camera

- **Less lag in Photoshop while PS Buddy is open**: the panel asks Photoshop for the document info every 3 s only
  while your mouse is in the panel (20 s otherwise, 60 s when idle, right away on document switch / save), and the
  automatic spelling check reads the text layers once per document instead of every time a layer is added or
  deleted (that full read was slow on big PSBs).
- **rebuild_cartoon_scene** (new tool, 242 tools): a cartoon / game-level screenshot (characters with black line
  art, props, buttons, paper grid) becomes editable Pen-tool shapes in one call - grouped per character, one layer
  per colour (Skin, Hair, Shirt...), dark fills as shapes, the line art as an Outline layer on top, panel dividers,
  the paper + grid, live texts, saved as PSB. PS Buddy names the characters and reads the texts itself.
- **analyze_reference_layout / build_reference_layout** (2 new tools; a whole popup in ~3 s of analysis): PS Buddy finds every part of
  a UI reference by itself - shapes with seed points and names, repeated rows / cards, illustrations, text lines -
  shows a numbered overlay, and builds the whole thing in one call (repeated shapes once as a Smart Object + copies).
- **Exact reference rebuild** (3 new tools): `trace_reference_element` traces one element of a UI
  reference (point inside its fill) into ONE shape layer at the exact spot and size - a panel / card / button / close button that is
  really a rounded rectangle, rectangle or circle becomes that exact native shape (parts hidden behind a ribbon
  etc. are completed), only free-form shapes are traced - the outline is the shape's native Stroke (Align
  Center, round caps / corners, measured width), clean smooth edges, gradient fill when the reference has one - plus
  its depth as sharp Layer Styles: a 3D lip / rim = Inner Shadow from below, gloss = light Inner Shadow from the top
  (Fill-0% layers inside the stroke), a shadow under it = crisp Drop Shadow;
  `place_reference_cutout` puts illustrations / mascots in place as Smart Objects with the background removed;
  `fit_text_to_reference` makes live text with the same size, width, position and colour, plus a Stroke for
  outlined letters and a Gradient Overlay for gradient letters (too-wide fonts are shrunk, never squashed). PS Buddy uses them by
  itself when asked to rebuild a popup / screen exactly, and reuses repeated elements as Smart Objects.
- **smart_vectorize / analyze_vectorize** (new tools, 236 tools): measure an image or the selected layer FIRST and
  pick the right route by themselves — a clean rectangle / rounded rectangle / ellipse / polygon becomes a native
  shape with a native stroke, one flat colour becomes one Auto Pen shape, flat colours + line-art become colour
  layers + Outline, and gradients / shading / 3D renders / photos are left as Smart Objects (with the reason).
  On a layer the result lands exactly over it and the original is hidden. PS Buddy uses it by itself when you ask to make something editable.
- **auto_vectorize_image** (new tool): a flat-colour drawing becomes a group with one editable Shape
  Layer per colour + the black line-art on top — colours in one click, Pen-tool editable, scales losslessly.
  Edge blends are ignored, fills bleed under the outline (no white seams), small sources are traced at 2–3x.
- **Auto Pen Tool is accurate now:** real Bezier curve fitting (round shapes come out round with few anchors),
  true corners detected and put back exactly where the two sides meet, and a fix for a long-standing bug in
  `create_native_vector_shape`: curve handles were applied the wrong way round (Photoshop's leftDirection is the
  outgoing handle), so every curved path looked like straight lines with spikes.
- **PS Buddy chat:** hover a message for **Edit** (change it and resend from there) and **Delete** (removes the
  message and its reply, after a confirm). Esc cancels an edit.
- **Spelling is checked automatically** — no button: when a PSD opens and after the AI edits text, a local word
  list (no AI usage) flags suspect words in the text layers and a small bar shows them with **Fix** (the AI
  confirms and fixes the real mistakes in Do mode, with Revert) and **Ignore** (names / on-purpose words are
  never flagged again). Off switch in Settings › Advanced.
- **Change camera:** the button says **Generate image**; the layer thumbnail always shows (a Photoshop-made
  thumbnail when Pillow can't read the PNG); the preview no longer stretches the image; sliders are relative and
  smooth (pointer capture, Shift = fine), the value can be typed, arrow keys and the mouse wheel work.
- `view_document` works on Photoshop 2019 when Duplicate is refused (saves a flattened copy instead).
- Requirements: numpy (needed), opencv-python-headless (recommended, faster tracing).
- **Auto Pen Tool** (new MCP tool `auto_pen_tool_from_image`, 233 tools): traces a PNG / JPG silhouette into an
  editable native Shape Layer — Bezier anchors with smooth handles on curves, sharp corners kept, holes subtracted.
  Modes alpha / dark / light / background, invert, simplify, offset + scale into document px, anchor limit.
  Works without extra installs (built-in tracer); uses OpenCV automatically when it is installed. Guide:
  `docs/AUTO-PEN-TOOL.md`. The editable-PSD skill now knows when to use it.
- New **Edit** tab in PS Buddy (Chat / History / Images / **Edit**). First tool: **Change camera**, shown as its own
  illustrated tile (orbit ring + camera); keep the mouse on it for 2 s to see what it does.
- **Change camera:** loads the selected layer, shows it on a card in a small 3D preview (ring = Rotate, arc =
  Vertical). Drag the preview or the **Rotate / Vertical / Zoom** bars; a small *camera view* shows the new angle.
- The **prompt for this angle** is rewritten live as you move the camera (no AI usage), with **Copy**.
- **Change camera** button: Codex re-renders the same subject from that angle — the layer PNG is attached as the
  subject, with consistency rules (same identity, outfit, colours, art style). Options: x1–x4 versions,
  transparent or kept background, consistency on / off, Reset. Results appear in **Images** to place.
- **Angle reference:** add (pick, drop or paste) a photo / render; Claude (or Codex) reads its camera angle and
  sets Rotate / Vertical / Zoom. With **Ref ON** Codex also gets it as a second image to match the angle exactly
  (only the angle — never its character, colours or style). **Detect** reads it again, ✕ removes it.
- Prompts now say which way the subject turns (toward the left / right of the image) for clearer angles.
- Polish & fixes: sheets keep their scroll position when you click a toggle (Settings, Memory, Skills, Export,
  Change camera); after an export the result card scrolls into view; Change camera never gets stuck on
  "Starting Codex…" (helper restart / no answer), x3–x4 versions and a second Generate while Codex is busy are
  queued and started automatically (also after a helper restart or update), loading a layer blocks other
  Photoshop work until it is done, smoother dragging, and a stricter 2-at-a-time Codex limit.
- The Collaboration queue supports a "subject" reference (re-render this exact thing) next to style references.

## v1.2.0

- Export keeps the Photoshop *Export As* layout (document card, Scale All, File Settings, Options, Save to,
  Cancel / Export All… bar).
- Version bump; small scroll fix for tall sheets.

## v1.1.1 — game design & Photoshop expert, setup shows where everything is

- **PS Buddy is now a game UI/UX, art direction, Photoshop and photo-editing expert.** New guides (store / IAP,
  popups & rewards, HUD, FTUE, typography, colour & value, safe areas and touch targets, playable-ad end cards, style
  pillars, shape language, materials, art brief template, Photoshop shortcuts / masks / Smart Objects / layer styles /
  blend modes / export / performance, photo workflow, colour grading, retouching, frequency separation, compositing).
  For every question the matching sections are added to the AI's prompt, so answers come with concrete values.
- New skills for Claude Code / Codex: `game-art-direction-ux`, `photoshop-photo-expert`.
- New start cards: **Game UI / UX + art review**, **Art direction brief**, **Improve this photo**.
- **Export** has its own button in the panel header (and a start card), and the form now looks like Photoshop's
  *Export As*: document card, **Scale All** list (0.5x–4x with suffixes, + Add size), File Settings, Options,
  Save to, and a fixed **Cancel / Export All…** bar.
- Scrollbars match Photoshop (thin, dark; light in the light theme) instead of the white system bar.
- **Photoshop-MCP-Setup.cmd** now adds **Start menu › Photoshop MCP** and a **Photoshop MCP** shortcut on the desktop:
  Collaboration Mode (pick Main AI), Start PS Buddy helper, Test Collaboration, Live usage, Repair or reinstall,
  Uninstall, Read me first and the install folder. The last screen says where it is installed and opens the folder.
- The uninstaller removes those shortcuts too.
- **PS Buddy memory fix:** the panel's AI no longer tries the Buddy desktop app's tools (buddy_remember / buddy_status
  from a global CLAUDE.md) — those failed with permission errors and it then said memory could not be saved. In PS
  Buddy, "remember / yaad rakho" always goes through PS Buddy memory (Remember? Yes / No card).
- First install with both Claude and Codex **asks once which AI leads** (1 Claude Main + Codex Secondary — Enter,
  2 Codex Main, 3 Auto). A saved choice is kept on updates; change it any time from the Collaboration Mode shortcut,
  which now shows the current choice (Enter = keep it).

## v1.1.0 — one-file setup, smoother PS Buddy

### Install
- **Photoshop-MCP-Setup.cmd** (Windows): one file installs everything into `%LOCALAPPDATA%\Photoshop-MCP` — Python, the
  MCP for Claude Desktop / Claude Code / Codex, the skills, the PS Buddy panel, Codex CLI + sign-in, Claude Code CLI +
  sign-in and Collaboration Mode (Claude Main + Codex Secondary when both are installed). Attached to every Release.
- **PUSH-TO-GITHUB.cmd**: one double-click uploads `main` + the version tag (installs Git if needed).
- Release workflow on Node 24 GitHub Actions.

### PS Buddy panel
- **Chat · History · Images** bar with **+ New** always on top.
- **Workflow line** like the Claude app (replaces the mission map): a tiny working Buddy, what it is doing now
  ("Using Photoshop: Running a script"), plan progress and a live timer; click for every step and what the AI said
  in between; folds into "Used Photoshop, ran a command … 4m 31s" when done. Understands Claude Code's
  TaskCreate / TaskUpdate plans.
- **Model & effort picker** on the AI button: Claude models (More models: Fable, Sonnet, Haiku, older Opus) and Effort
  Low / Medium / High / Extra / Max (passed to Claude Code and Codex).
- **Buttons for questions** and an **Approve images card** (untick images, Approve / Change… / No) before generation.
- **Check spelling** of every text layer, then **Fix all spelling** (Do, with Revert).
- **My templates** in the + menu, **done chime + system notification** for jobs over 20 s.
- **Hourly memory check**: after a stretch of work PS Buddy offers *Review & save* what it learned (30 min / 1 h /
  2 h / off).
- **Images** gallery shows only images the AI really generated, per project.

### Faster, Photoshop stays responsive
- `run_jsx` runs as **one History step** (suspendHistory): much faster for many edits, one Ctrl+Z undoes it.
- `view_document` renders from a merged copy instead of duplicating every layer and Smart Object.
- The panel never asks Photoshop for document info while the AI works, slows down when idle, and stops all
  animation when hidden.
- The AI is told to keep each call short, batch small edits and look at the canvas only at key moments.

## v1.0.0 — first public release

Photoshop MCP (232 tools) + the PS Buddy panel inside Photoshop. Earlier private versions (4.x – 5.6.1) are described
in [docs/HISTORY.md](docs/HISTORY.md). Upgrading from a 5.x copy: install this release once by hand (download the zip,
run the installer); after that, updates are automatic again.

### PS Buddy panel
- **Chat bubbles** like WhatsApp: your messages on the right (blue), the AI on the left, time and ✓✓ inside the
  bubble, "Today / Yesterday" separators, grouped runs.
- **Live mission map in Do mode:** the AI first writes a short plan; the panel shows it as a node map — done (green),
  now (glowing amber, with the live Photoshop step), next (dashed). When the reply ends it folds into a small node
  chain; click it to open the map again.
- **Simple interface:** two header icons (Chats, Settings), a 4-item **+** menu (Add an image, Analyze my design,
  Export layers, Undo), a short Settings page with everything else under Advanced.
- **Analyze my design** (suggestion cards with **Fix it**), **Export layers** (PNG + JSON), **Memory** (Remember? Yes /
  No — notes, not model training), **Skills & tools**, chat history, generated images, Revert, automatic updates.
- **Images in Collaboration Mode now finish after the reply ends:** generation runs in its own process (started by
  the PS Buddy helper), the result is validated and saved, and the panel says **"Image ready — tap to Place"**. When
  Codex is the Main in Do mode it may save only inside the PhotoshopCollab folder. In Ask mode the AI tells you that
  images need Do mode. Timeouts, Cancel (also while a job is still starting), a restarted computer and recycled
  process numbers are all handled; a result that arrives after you rejected or revised the job is ignored.

### Photoshop MCP fixes
- Folder batches (`batch_process_folder`) run in their own process with progress saved on disk, so they also finish
  after a PS Buddy reply ends; `batch_status` / `batch_cancel` work from any later reply. The file list is written
  once and progress goes to a small separate file (large folders no longer rewrite megabytes per image).
- `export_animated_gif` and `export_animation_png_sequence` work again; PNG frames keep their transparency.
- PNG / JPG exports and previews convert a temporary copy to 8-bit RGB first, so CMYK, Lab and 16/32-bit documents
  export instead of failing.
- Vector shapes, lines, polygons and native paint strokes land in the right place on documents that are not 72 ppi.
- `undo` steps back in History (it used Ctrl+Alt+Z, which only toggles the last state in Photoshop 2019+) and never
  jumps into a snapshot / checkpoint.
- Photoshop errors are recognised everywhere (`ERROR: [Photoshop …]`), so agent batches stop on errors, the quality
  gate no longer passes with no document open, and frame tools never act on the wrong frame.
- Selecting a hidden layer no longer makes it visible (select_layer, group paths, duplicate_component, placement).
- `save_as`: .psd/.psb really become the document's file; .png/.jpg/.tif are exported copies; full paths required.
- `save_versioned_psd` never overwrites an existing version (names with `[ ]`); artboards with the same name export
  to separate files; Windows reserved names (CON, NUL …) are avoided.
- `rollback_to_checkpoint(discard_current_changes)` opens the checkpoint first and only then closes the old document.
- `resize_document` with only width or height keeps the proportions; `edit_layer` accepts all blend modes (COLOR
  works, also "Linear Dodge (Add)"); `select_area` / `create_adjustment_layer` validate their input; `set_color`
  validates hex and uses the mouse only when Photoshop can't be scripted at all, never into another window; `fit_text_to_box` uses a few History states instead of hundreds.
- Transparent reference images are compared correctly (transparency = white, like the Photoshop preview).
- `collab_submit_url` refuses redirects to http:// and cleans the worker name used in file names.
- Mouse / keyboard tools are in the `mouse` toolset (can be switched off); `focus_photoshop` finds the real Photoshop
  window; `phase8_selftest` no longer replaces your active agent task.
- PS Buddy approvals show all arguments (also positional) and full script code; a tool called by an approved tool
  does not ask again; in Ask mode preview / diff images are written only to temporary files.

### Install, updates, GitHub
- Private repo: the installer asks once for a read-only GitHub token so updates keep working (also in PS Buddy
  Settings › Advanced › Updates). Development-only files are no longer shipped (no CEP `.debug` remote-debugging
  port on users' computers).
- **Uninstall:** `Uninstall-Windows.bat` / `Uninstall-Mac.command` remove the panel, helper, app registrations (only this copy's, with backups) and skills, then ask about PlayerDebugMode, your data and the program folder (Enter = the safe answer). Python and the AI apps are never touched.
- Installers: refuse to run from inside the ZIP, need Python 3.10 – 3.14 (never the Microsoft Store shortcut or Apple's
  Python 3.9), keep a working environment when run again (stop the helper first), clearer messages, macOS warns about
  Downloads / Desktop / Documents.
- Codex `config.toml` is only written when the result is valid TOML; your `env` settings for the photoshop server in
  Claude Desktop and Codex are kept; Claude Code registration calls time out instead of hanging.
- Updates: require the checksum file, wait until background images / batches have finished, undo the update only
  when the panel could not be installed (a slow or missing app registration is a warning, not a failure), clearer GitHub error messages,
  UTF-8 everywhere, and a Git working copy never installs updates over itself.
- Default update repo: `teamaq416-byte/Photoshop-mcp`. `Push-To-GitHub.bat` / `.command`: one double-click uploads the
  version from `VERSION.txt` and starts its release, working in its own Git folder so your install keeps updating. Releases convert .bat
  files to Windows line endings.
- Tests: new `test_collab_runner.py` (jobs and batches survive the end of a reply); panel tests cover bubbles and the
  mission map. CI runs every test on each release tag.
