# Auto Pen Tool

**`smart_vectorize`** looks at the image / selected layer first and picks the right route by itself
(`analyze_vectorize` = the same check without changing anything):

| What it finds | What it builds |
|---|---|
| one flat colour, a clean rectangle / rounded rectangle / ellipse / polygon | a native shape (+ native stroke for an outline) |
| one flat colour, free-form shape | one Auto Pen Shape Layer (holes cut) |
| several flat colours, cartoon line-art | one Shape Layer per colour + Outline (auto_vectorize_image) |
| gradients, soft light, textures, 3D renders, photos | nothing — keep it as a Smart Object (vectors would flatten it) |

Two MCP tools do the tracing:

- **`auto_vectorize_image`** — a whole flat-colour drawing: a group with one Shape Layer per colour and the black
  line-art ("Outline") on top. Ask PS Buddy: *"Vectorize this cartoon into editable colour layers"*. Then rename
  the colour layers (Shirt, Skin...) — PS Buddy can do that too.
- **`auto_pen_tool_from_image`** — one silhouette (icon, badge, cut-out) as one Shape Layer.

Both fit real Bezier curves: round shapes come out round with few anchors and sharp corners stay sharp.
Needs numpy; OpenCV (`opencv-python-headless`) is optional but makes big images much faster.


MCP tool **`auto_pen_tool_from_image`** turns an image silhouette into an editable native Photoshop **Shape Layer**,
as if it was drawn with the Pen Tool: Bezier anchors, smooth handles on curves, sharp corners kept, holes cut out.

No extra install is needed — a built-in tracer is used. If `opencv-python-headless` and `numpy` are installed in the
MCP's Python, OpenCV is used instead (faster and fewer anchors on very large images).

## Ask PS Buddy / Claude / Codex
- "Turn this badge PNG into a vector shape layer with the Auto Pen Tool."
- "Cut out the ribbon layer, trace it with auto_pen_tool_from_image and put it where the ribbon is."

## Arguments
| Argument | Meaning |
|---|---|
| `image_path` | PNG / JPG (up to 25 megapixels) |
| `mode` | `alpha` = opaque part of a transparent PNG (best) · `dark` / `light` = grayscale threshold · `background` = differs from the top-left colour |
| `threshold` | 0–255 cut-off for the mode (default 128) |
| `invert` | trace the other part |
| `simplify_px` | higher = fewer anchors (1–3 typical) |
| `smooth_strength` | 0 = only corners, 0.7 = smooth curves |
| `offset_x`, `offset_y`, `scale` | where the image's top-left goes in the document (px) and its scale |
| `min_area` | ignore specks smaller than this (px²) |
| `max_points` | refuse very heavy paths (default 700) |
| `fill_hex`, `stroke_hex`, `stroke_width` | shape colour / stroke |

## Tips
- Busy screenshots: cut the object out first (export the layer, or select subject on a copy) — the tool traces
  everything in the mask.
- Photos and shaded art are not silhouettes: keep them as Smart Objects.
- Always look at the result (`view_document`) and refine anchors when needed.

## Rebuilding a reference exactly
| Tool | What it does |
|---|---|
| `analyze_reference_layout(image_path)` | read-only plan: shapes (seed, name, duplicates), illustrations, text boxes + a numbered overlay PNG |
| `build_reference_layout(image_path, plan_json, texts)` | builds the whole plan in one call: shapes, repeated ones as one Smart Object + duplicates, cut-outs, fitted texts |
| `trace_reference_element(image_path, x, y, name)` | point inside an element's fill (reference px) → ONE shape layer traced from the reference, outline = its native Stroke (center, round caps / corners), gradient fill when needed; depth = sharp Layer Styles on Fill-0% layers: Inner Shadow from below (3D lip), light Inner Shadow from the top (gloss), crisp Drop Shadow; `depth=false` to skip |
| `place_reference_cutout(image_path, box, name)` | an illustration / mascot / shaded icon cut out of the reference (background removed) → Smart Object in place |
| `fit_text_to_reference(image_path, text, box)` | live text with the same height, width, position and colour as the text in the box; a dark outline becomes a Stroke, a top-to-bottom colour change a Gradient Overlay |

All three map the reference onto the active document the same way: `fit` = `width` (default, centred vertically),
`height` or `contain`, or an explicit `scale` + `offset_x` / `offset_y`.

## Cartoon / game-level scenes
`rebuild_cartoon_scene(image_path, groups, texts, doc_width, doc_height, name, save_path)` rebuilds a whole flat
cartoon scene as Pen-tool shapes: per character (groups = named boxes, back to front, "Panel/Boy" nests) one layer
per colour, dark fills, an Outline layer on top; free lines in "Lines"; the paper colour and its grid; live text.
No groups = automatic elements.
