---
name: "arch-maps"
description: "Draw a system's architecture maps from a script (LLD, one map per flow, HLD, README banner), render them to PNG and check every image. Use to diagram an architecture, a flow, a system or a repo banner."
---

<!-- Adapted from ganeko-skills by Yudi Ganeko (https://github.com/YudiG12/ganeko-skills), MIT License, Copyright (c) 2026 Yudi Ganeko. LLD.md and README-IMAGES.md inlined below. -->

Arguments: `[lld | flows | hld | banner]`

**Templates.** The Python templates live in the original repo. Before step 2, if `~/.cache/ganeko-skills` is missing, run `git clone --depth 1 https://github.com/YudiG12/ganeko-skills ~/.cache/ganeko-skills` (else `git -C ~/.cache/ganeko-skills pull`). `templates/` below means `~/.cache/ganeko-skills/skills/beta/arch-maps/templates/`. Rendering needs Python 3 and Chrome/Chromium: set `CHROME` to its binary when it is not at the macOS default path.

Every **architecture map** comes from a **script → render → look** loop: Python writes SVG/HTML, headless Chrome renders PNG at 2x, and you open each PNG before anyone sees it. The script is the source of truth; the PNG is what gets shown everywhere.

| Map | For | Script | Output |
|---|---|---|---|
| **LLD** | everything that exists and who talks to whom | `docs/architecture/draw.py` | `v1.svg` + `v1.png` |
| **Flow map** | one flow per image, arrows numbered in order | `docs/architecture/draw_flows.py` | `flows/N-name.png` |
| **HLD** | the first look for someone new (top of the README) | `docs/assets/build.py` | `hld-light.png` |
| **Banner** | the top of the README | `docs/assets/build.py` | `banner.png` |

## Steps

1. **Inventory.** Read the code and docs and list the system's pieces: who is outside (people, clients), what you deploy and its parts, the managed services, the outside APIs you only call, and the **flows** (each one a sequence of calls). Done when every piece and flow traces to a file or config you read.

2. **Copy the templates** the first time: `templates/architecture/*` → `docs/architecture/`, `templates/assets/build.py` → `docs/assets/`. Done when the files are in place and the example still renders.

3. **Write the maps.** LLD and flow maps: replace the example block in `draw.py` and the flows in `draw_flows.py`, by the rules in **LLD and flow maps** below. HLD and banner: edit the CONFIG block in `build.py`, by **HLD and banner** below. Reuse `box()`, `arrow()`, `legend()`, `devices()`, `glyph()`. Done when every piece and flow from step 1 is on a map.

4. **Render** with `docs/architecture/render.sh`. Done when it exits 0.

5. **Look.** Open every PNG. Each label and arrow needs clear space: a pill only on its own arrow, an arrow touching only its two ends, each arrowhead visible. Something crosses? Move the grid and go back to step 4. Done when every PNG is clean.

6. **Place** the PNGs:
   - **README**: banner → badges → one sentence → `hld-light.png` at 720 px.
   - **ARCHITECTURE.md**: `v1.png` at the top, then `## Flows` with each `flows/*.png` at 760 px.
   - **Artifact, slide, doc**: the same PNG files as images.

   Done when every place shows the current PNG. When the system changes (a new service, a new flow), change the script, run steps 4–6, and update every place in the same change.

---

## LLD and flow maps

Rules for step 3 when writing `draw.py` (the LLD) or `draw_flows.py` (one map per flow). Exact colors, sizes and the grid live in `draw.py`; these are the rules and their reasons.

### Layout

- **Read left to right, in rows**, in the order things happen. One row per flow keeps each flow's arrows short and parallel.
- **A fixed grid**: column `A` = outside, `X1`/`X2` = your deployable's parts, `X3` = managed services; rows ~160 px apart; every box 220×64. A grid makes boxes line up, so arrows run straight.
- Outside pieces sit in **sand dashed groups** named by who they are (USERS, TEAM, CLIENTS). Your deployable is a **tinted dashed area** named by its kind (API SERVICE, WORKER, APP). The platform, if one, is an outer dashed frame with its logo.
- Title (22 px, 800) and **one sentence** of subtitle, top-left. Write the map in the repo's language.

### Boxes: three kinds

- `service`: a managed resource you own (database, queue, bucket). Solid color, white text.
- `part`: a piece inside your deployable (a route group, a consumer, a cron handler). The role color at 20%, inside the deployable's area.
- `api`: an outside API you only call, with no resource of yours. Dashed border, placed **outside** the deployable's area.

**One color per role**, so a color means the same thing on every map: slate = outside · indigo = your deployable · green = files and source of truth · red = database · orange = queue and async · teal = AI and search · purple = scheduled job.

Icons: real logos from Simple Icons (`brands.json`; add one by copying its `path d` from simpleicons.org), the rest Lucide (`LUCIDE` in `draw.py`).

### Arrows

- Dashed and orthogonal. **One color per flow** (`FLOW` in `draw.py`), the same color in its pill label and in the **legend** under the map, outside every group.
- One pill per arrow, on its longest segment; `at=` slides it along, `dy=` lifts it off a short arrow.
- Clear space is the rule: a pill sits only on its own arrow, an arrow enters a box at its edge and never through its text, and each arrowhead stays visible. When two things cross, move the grid.

### Flow maps

- Only the boxes the flow touches.
- Arrows **numbered** in order (`1. …`, `2. …`); two steps on one arrow share its pill (`2. draft · 6. saved`).
- Title `Flow N · Name` and one sentence saying why the flow is shaped this way.
- Files `flows/N-name.svg`, one per flow, built in `draw_flows.py` from the same `box()`/`arrow()`.

## HLD and banner

Rules for step 3 when writing the README images in `docs/assets/build.py`. Change the CONFIG block at the top; the layout code below it rarely needs touching. Both pages also render dark with `?theme=dark`.

### HLD (1200×500)

The first look for someone who has never seen the project: what it is made of, nothing more.

- White background. Illustrated devices on the left (laptop, phone) labelled by who uses them (`LEFT`).
- A dashed platform frame with its logo or icon (`PLATFORM`).
- **4–6 tiles** (`TILES`), each 104 px, the role color at 12% with a 50 px colored icon, the same role colors as the LLD.
- Solid gray orthogonal arrows, no labels. Moving a tile means redrawing its arrow paths (marked in the HTML).

### Banner (1280×300, or 364 with a footer)

- A huge title (`NAME`), a two-line subtitle (`TAGLINE`), stack chips (`STACK`, optional logo `STACK_LOGO`).
- On the right, the inputs (`INPUTS`) joined by curves to a sand block (`CORE`), and optionally the client that uses it (`CLIENT`).
- Optional footer (`FOOTER`): avatar, "A project by …", a one-line bio and a stat. Leave it `None` for no footer.