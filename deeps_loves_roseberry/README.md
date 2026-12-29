# Roseberry Designer

https://memory-reboot.github.io/automations/deeps_loves_roseberry/roseberry%20designer.html
A single-file, 100% client-side studio web app for creating **silent Instagram dialogue videos** (`4:5` portrait `1080×1350` or `1:1` square `1080×1080`) and full-resolution PNG frame packs from a two-character scene photo.

No backend, no build step, and zero audio/music—just open `roseberry designer.html` in your browser and start editing.

---

## Features

- **Minimalist Dark-Mode Studio**: Top bar controls, Default Photo & Global Focus Presets panel, interactive HTML5 Canvas preview, per-frame inspector, and drag-to-reorder horizontal timeline.
- **Global Focus Presets**: Define reusable camera coordinates once for `wide` (both characters), `char1` (left character close-up), `char2` (right character close-up), plus any custom presets you add. Use **Pick on Canvas** to drag-to-pan and scroll-zoom directly on the preview.
- **Per-Frame Custom Photo Override**: Replace any individual frame's image for cutaways or reaction inserts, or click **Reset to Default Photo** to revert.
- **Ken Burns Motion & Adjustments**: Per-frame `zoom_in`, `zoom_out`, or `static` motion with intensity (`0%–15%`), plus brightness, contrast, and vignette sliders.
- **Dual Dialogue Text Overlays**: Up to two draggable text blocks (`text_1`, `text_2`) per frame with presets (`top_left`, `top_center`, `top_right`, `center`, `bottom_center`, `custom`), size, max width, color swatches, alignment, drop shadow, optional outline, and `0.35s` fade-in.
- **RoseScript AI Import Engine**: Paste plain-text scripts (or copy the built-in **AI Generator Prompt**) to automatically generate timeline frames, focus cuts, motion, dialogue, and amber `Upload Custom Photo` placeholders.
- **Silent Video Export**: Renders via `canvas.captureStream(30)` + `MediaRecorder` at crisp `1080×1350` / `1080×1080` (`30 fps`, zero audio tracks, MP4 if supported or WebM).
- **PNG Frame Pack Export (`.zip`)**: Exports every frame at full resolution inside a single folder named after your base filename (`name_1.png`, `name_2.png`, `name_3.png`, …) using JSZip.
- **Project Save / Load (`.json`)**: Export and restore your entire timeline, presets, settings, and embedded photos.

---

## Quick Start

1. Download or open **`roseberry designer.html`** in Chrome, Edge, or any modern browser.
2. Upload your two-character scene image under **Default Photo** (or test immediately with the built-in sample guide).
3. Calibrate your global **`wide`**, **`char1`**, and **`char2`** presets using **Pick on Canvas** or the Zoom / Pan sliders.
4. Click **Load .json** and select **`sample_project.json`** to load the 32-frame *"What Are You Mostly Made Of?"* dialogue sequence—or click **Import RoseScript** to paste your own script.
5. Preview with **Play** (`Space`), then click **Export Video** or **Download Frames (.zip)**.

> **Offline note:** Everything runs 100% offline except JSZip, which loads from a lightweight CDN for `.zip` frame pack exports.

---

## RoseScript Format

```plaintext
@RATIO: 4:5
@BASE_NAME: made_of_stars

[FRAME 1]
focus: wide
photo: default
duration: 3.0s
motion: zoom_in (intensity: 4%)
text_1: "What are you mostly made of?" (pos: top_left)
text_2: "Water." (pos: top_right)
effect: vignette: 14%

[FRAME 25]
focus: wide
photo: custom
duration: 3.0s
motion: zoom_in (intensity: 10%)
effect: fade_in, vignette: 24%
```

| Field | Accepted Values |
| --- | --- |
| `@RATIO` | `4:5` (1080×1350) \| `1:1` (1080×1080) |
| `@BASE_NAME` | Folder and PNG prefix (e.g. `made_of_stars` → `made_of_stars_1.png`) |
| `focus` | `wide` \| `char1` \| `char2` \| custom preset name |
| `photo` | `default` \| `custom` (flags an amber upload placeholder) |
| `duration` | `1.0s` – `10.0s` |
| `motion` | `zoom_in` \| `zoom_out` \| `static` `(intensity: 0%–15%)` |
| `text_1` / `text_2` | `"dialogue"` `(pos: top_left \| top_center \| top_right \| center \| bottom_center)` |
| `effect` | `fade_in`, `vignette: 0%–85%`, `brightness: 40%–160%`, `contrast: 40%–160%` |

---

## Included Sample Project (`sample_project.json`)

The included `sample_project.json` reproduces the full **26-frame** reference dialogue (*"What are you mostly made of?"*), mapped to its timestamps and camera focus:

| Frame | Timestamp | Focus | Character 1 (Left) | Character 2 (Right) |
| :---: | :---: | :---: | --- | --- |
| 1 | `00:00` | Wide | "What are you mostly made of?" | "Water." |
| 2 | `00:03` | Wide | "And what's water made of?" | "Hydrogen and oxygen." |
| 3 | `00:06` | Wide | "Where did the hydrogen come from?" | "The Big Bang." |
| 4 | `00:10` | Wide | "How long ago?" | "Almost 14 billion years ago." |
| 5 | `00:13` | Char 2 (Close-up) | — | *(silent pause)* |
| 6 | `00:16` | Wide | "And the rest of you?" | "Carbon. Calcium. Iron." |
| 7 | `00:20` | Char 1 (Close-up) | "Did the Big Bang make those too?" | — |
| 8 | `00:23` | Char 1 (Close-up) | "Then what did?" | — |
| 9 | `00:26` | Wide | "How?" | "They crush light elements into heavier ones." |
| 10 | `00:30` | Wide | "What happens when a star runs out of fuel?" | "It dies." |
| 11 | `00:33` | Wide | "Do the biggest ones explode?" | "Violently." |
| 12 | `00:36` | Wide | "Where does it all go?" | "Out into the dark." |
| 13 | `00:40` | Wide | "And then?" | "It drifts. It cools." |
| 14 | `00:43` | Wide | "Into what?" | "New stars. New worlds." |
| 15 | `00:46` | Char 1 (Close-up) | "Like Earth?" | — |
| 16 | `00:50` | Wide | "Did Earth make its own iron?" | "No. It inherited it." |
| 17 | `00:53` | Wide | "From whom?" | "Stars that died before our sun was born." |
| 18 | `00:56` | Wide | "What carries oxygen through your blood?" | "Iron." |
| 19 | `01:00` | Char 1 (Close-up) | "So what's flowing through you right now?" | — |
| 20 | `01:03` | Char 2 (Close-up) | — | "Something a star made." |
| 21 | `01:06` | Char 1 (Close-up) | "How old is it?" | — |
| 22 | `01:10` | Char 2 (Close-up) | — | "Billions of years." |
| 23 | `01:13` | Char 1 (Close-up) | "Where was it before you?" | — |
| 24 | `01:16`–`01:20` | Char 1 (Close-up) | "What are you doing when you look up at night?" | — |
| 25 | `01:23` | Custom (Cutaway) | *(Galaxy / space visual, no text)* | — |
| 26 | `01:26` | Wide | "Why does it feel like home?" | "Because it's where I came from." |

---

## Keyboard Shortcuts

- **`Space`** — Play / Pause timeline preview
- **`←` / `→`** — Step to previous / next frame

---

## Repository Contents

```text
deeps_loves_roseberry/
├── roseberry designer.html   # Complete single-file studio application
├── sample_project.json       # 26-frame starter project (load via "Load .json")
└── README.md                 # Documentation & RoseScript guide
```
