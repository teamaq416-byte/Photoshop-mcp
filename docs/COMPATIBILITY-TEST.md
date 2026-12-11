# Photoshop MCP — Runtime checks

Offline syntax/regression tests cannot establish compatibility on your specific
Photoshop installation. Save open documents first. Close unrelated Photoshop
dialogs, then ask Codex or Claude Code:

```
Use only the photoshop MCP. Run photoshop_compatibility_report. Show the
connected Photoshop version, then run
photoshop_compatibility_selftest(include_shared_objects=false). Show EVERY
PASS, FAIL and UNVERIFIED result. Do not modify, save over or close my PSD.
Do not substitute raster or SVG objects for unsupported native features.
```

These tests attempt temporary/disposable documents and restore focus, but a
script bug or app crash can still affect the session; have backups.

If a category fails, run its **targeted self-test** before production:

- Mask / clipping: `run_mask_clipping_selftest`, then `diagnose_masks` on a
  disposable PSD. Correct clipping requires the clipped layer directly above
  its intended base in the same group; check Photoshop's clipping indicator.
- Native digital painting: select an installed standard Round Brush in
  Photoshop, then `native_paint_capabilities` and `native_paint_selftest`.
  Brush strokes, simulated pressure, and soft shading have separate outcomes.
  If pressure fails, disable its simulation even if ordinary strokes pass.
- Reusable Smart Objects: only if needed, separately run
  `shared_object_propagation_selftest`. The result must demonstrate an edit in
  the original shared content reaching the linked duplicate. Keep independent
  layer text outside a shared button-shell Smart Object.

Windows version selection: the server normally attaches to an already running
Photoshop COM instance. If you need a different installed build, supply the
VERIFIED `PHOTOSHOP_COM_PROGID`. `PHOTOSHOP_ALLOW_DISPATCH=1` explicitly allows
falling back to Dispatch, which may launch Photoshop. On macOS you may set
`PHOTOSHOP_APP_NAME` to the exact app name for the selected installation.

If FAIL/UNVERIFIED occurs, send the full test output, Photoshop version/build,
OS, and relevant layer type. Do not assume compatibility because another
Photoshop release passed. Do not run destructive mask/Smart Object operations
on your original document while diagnosing failures.

## Phase 9 — Collaboration Mode

- `phase9_selftest` — offline (no Photoshop, no agent call): Gate 2 lock, PNG validation, fit, manifest.
- `collaboration_status` — roles, CLIs found, image route.
- `Test-Collaboration` — the same offline checks plus an optional real secondary ping.
- First real run: plan ONE small asset, approve it, `collab_generate`, poll, `collab_place_ready` on a scratch PSD.
