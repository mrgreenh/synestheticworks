---
name: add-loop-to-website
description: >-
  Add an Original VJ Loop (or its composing layers) to the website: encode the
  web-optimised video assets with ffmpeg, place them in the conventional folder
  structure, and wire them into the centralized config. Use when the user wants
  to publish a new loop, or add the layer breakdown or the Vizloom Templates
  section to an existing loop page.
---

# Adding a Loop to the Website

Every loop on the site is driven by a single config entry in
`src/data/vjLoops.js`. The pages (`/art/[slug]`), the gallery (`/vj-loops`) and
the home-page mosaic all read from it. Adding a loop therefore means two things:

1. **Encode the assets** with the pinned ffmpeg settings → `encode-loop.sh`.
2. **Write the config entry** (curation: order, layer names, description) → by hand.

## What you need from the user

Ask for any of these that are missing before starting:

- **Name** of the loop, e.g. `Portal Peaks`. Derive a `slug` (lowercase, no
  spaces): `portalpeaks`.
- **Date made** — usually **month + year** (e.g. `June 2023`), not a full date.
- **Top video** — the single full-resolution file shown at the top of the page.
  (Skip if the loop already has one.) Pass it as `--top` to re-encode to the
  house style, or `--top-copy` when the file is already web-ready and you only
  want to strip its audio without a (potentially bloating) re-encode.
- **Layer folders / files** — one or more paths. Each folder holds the
  individual layer videos that compose the loop. Example for Portal Peaks:
  - `/Users/perfs/Movies/Vizloom Loops/Portal Peaks` (Floor, Shimmer)
  - `/Users/perfs/Movies/Vizloom Loops/Portal Peaks Glares` (the glare passes)
- **Vizloom Templates** (optional) — the ready-made Vizloom scenes built from
  this loop. Ask for a **name** and a **preview video** for each; they live
  under `~/Library/CloudStorage/Dropbox/Documents/Vizloom_Creatives/Vizloom Templates/<Series>/<Piece>/`
  as `<Piece>_ <Genre> - Preview.mp4` (the Dropbox piece name can differ from
  the loop's title — e.g. The Ancestors lives in `Aliens Corridor`; the
  vizloom-website repo's `.claude/skills/vizloom-template/reels.json` maps
  folder → slug). A `_faded` variant only fades the *audio*, and every encode
  strips audio, so either file gives the same result. Pass them as
  `--templates` (see Step 1); they produce the "Vizloom Templates" section that
  renders above the layers. A template being released on vizloom.com/templates
  is the usual cue to add it here.
- **Thumbnail** (optional) — a specific image for the gallery tile. If not
  given, the first frame of the top video is used.
- **Gumroad link** (optional) — the loop's purchase URL, e.g.
  `https://synwrks.gumroad.com/l/portalpeaks`. When provided it becomes a "Get"
  button on both the gallery card and the loop page, and the template tiles link
  to it. Without one, a loop that has `templates` still gets the Get button,
  pointing at its card on `https://vizloom.com/templates#<slug>` (templates offered there as free
  downloads have no Gumroad product); a loop with neither shows no button.
  It isn't an asset to encode — it's just a config value (see Step 2). You can
  pass it to the script as `--gumroad <url>` to have it included in the printed
  snippet, or simply add the `gumroad:` line by hand.

## Step 1 — Encode with `encode-loop.sh`

The script lives next to this file and writes into the repo's `public/`. It
pins the ffmpeg settings so every loop is encoded identically — **always use it
rather than calling ffmpeg by hand.**

```bash
.claude/skills/add-loop-to-website/encode-loop.sh --slug <slug> [options] [LAYER_SPEC ...]
```

A `LAYER_SPEC` is a folder (every `*.mp4/*.mov/*.webm` inside becomes a layer,
names humanised from filenames) or a single file. Append `::Display Name` to set
the label explicitly — useful when source filenames are ugly
(`floor_glare_render_loop.mp4::Floor Glare`). Append `@<seconds>` to take the
still thumbnail from that point in the clip instead of frame one — needed for
sources that fade in from black (`Breaks.mp4::Breaks@30`).

`--layers` and `--templates` each swallow every following argument up to the
next `--option`, so one invocation can carry both lists.

**Layers only** (top video & thumbnail already exist — e.g. Portal Peaks):

```bash
.claude/skills/add-loop-to-website/encode-loop.sh --slug portalpeaks \
  "/Users/perfs/Movies/Vizloom Loops/Portal Peaks/Floor.mp4::Floor" \
  "/Users/perfs/Movies/Vizloom Loops/Portal Peaks/Shimmer.mp4::Shimmer" \
  "/Users/perfs/Movies/Vizloom Loops/Portal Peaks Glares/floor_glare_render_loop.mp4::Floor Glare" \
  "/Users/perfs/Movies/Vizloom Loops/Portal Peaks Glares/shimmer_glare_render_loop.mp4::Shimmer Glare"
```

**A brand-new loop** (top video + whole folders of layers):

```bash
.claude/skills/add-loop-to-website/encode-loop.sh --slug watery \
  --top "/exports/water_top.mp4" \
  --thumb "/exports/water_cover.png" \
  --layers "/exports/Water Planet" "/exports/Water Planet Glares"
```

**Vizloom Templates only** (adding the templates section to an existing loop):

```bash
V="/Users/carloandreaconte/Library/CloudStorage/Dropbox/Documents/Vizloom_Creatives/Vizloom Templates/Portal Peaks"
.claude/skills/add-loop-to-website/encode-loop.sh --slug portalpeaks \
  --templates \
  "$V/Portal Peaks House - Preview_faded.mp4::House" \
  "$V/Portal Peaks Psytrance - Preview_faded.mp4::Psytrance" \
  "$V/Portal Peaks Breaks - Preview_faded.mp4::Breaks@30"
```

**Top already web-ready** — keep the file as-is, just drop its audio (no
re-encode), still build the preview & thumbnail from it:

```bash
.claude/skills/add-loop-to-website/encode-loop.sh --slug portalpeaks \
  --top-copy "/exports/portal_peaks_baq.mp4"
```

The script prints a config snippet to paste in Step 2.

### Audio is always stripped

Every video the script outputs is audio-free. All re-encodes pass `-an`, and
`--top-copy` stream-copies the video while dropping the audio
(`-map 0:v -c:v copy -an`). After each encode the output is verified with
`ffprobe` and re-stripped if a track somehow remains, so "no audio on the site"
holds no matter how a file was produced.

### The pinned ffmpeg settings (for reference / consistency)

All re-encodes are H.264, `yuv420p`, faststart, **audio stripped** (`-an`). The
numbers below are the house style; change them in `encode-loop.sh` only, so all
future loops follow.

| Asset                   | Size        | ffmpeg video args                                                                                                                        | Output                                    |
| ----------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| Top (full, `--top`)     | source res  | `-crf 20 -preset slow -profile:v high`                                                                                                   | `public/nfts/<slug>.mp4`                  |
| Top (`--top-copy`)      | source res  | `-map 0:v -c:v copy -an` (no re-encode)                                                                                                  | `public/nfts/<slug>.mp4`                  |
| Hover preview (gallery) | width 640   | `-vf scale=640:-2:flags=lanczos -crf 30 -preset veryslow`                                                                                | `public/nfts/previews/<slug>.mp4`         |
| Layer                   | **320×180** | `-vf "scale=320:180:force_original_aspect_ratio=decrease,pad=320:180:(ow-iw)/2:(oh-ih)/2:color=black,setsar=1" -crf 30 -preset veryslow` | `public/nfts/layers/<slug>/NN_<name>.mp4` |
| Layer thumb             | ≤320×180    | first frame: `-frames:v 1 -vf "scale=320:180:force_original_aspect_ratio=decrease" -q:v 3`                                               | `public/nfts/layers/<slug>/NN_<name>.jpg` |
| Template (+ thumb)      | **320×180** | identical to a layer and its thumb                                                                                                       | `public/nfts/templates/<slug>/NN_<name>.mp4` (+ `.jpg`) |
| Gallery thumb           | width ≤640  | first frame (or `--thumb`): `-frames:v 1 -vf scale=640:-2 -q:v 3`                                                                        | `public/images/nft_thumbs/<slug>.jpg`     |

### Folder structure produced

```
public/
  nfts/
    <slug>.mp4                     # top loop (if --top)
    previews/<slug>.mp4            # gallery hover preview (if --top)
    layers/<slug>/                 # layers grouped under their loop
      01_floor.mp4   01_floor.jpg
      02_shimmer.mp4 02_shimmer.jpg
      ...
    templates/<slug>/              # Vizloom Templates, same shape as layers
      01_house.mp4   01_house.jpg
      02_psytrance.mp4 02_psytrance.jpg
      ...
  images/nft_thumbs/<slug>.jpg     # gallery thumbnail
  images/vizloom_logo.png          # badge drawn over template thumbnails
```

The Vizloom badge is a one-off asset, already committed — it doesn't need
re-making per loop. It was exported from
`~/Library/CloudStorage/Dropbox/Documents/Vizloom_Creatives/graphics/VizLoom_logo2_splash.png`
with `magick <src> -resize 256x256 -strip -colors 200 PNG8:public/images/vizloom_logo.png`
(256px covers the 56px tile badge at 3× DPR; the alpha channel must survive, as
the logo sits over the thumbnail).

## Step 2 — Wire up `src/data/vjLoops.js`

Add or update the loop's entry. A full entry looks like:

```js
{
  slug: "portalpeaks",
  title: "Portal Peaks",
  thumb: "/images/nft_thumbs/portalpeaks.jpg",   // or the existing thumb
  video: "/nfts/portalpeaks.mp4",                // top loop
  preview: "/nfts/previews/portalpeaks.mp4",     // gallery hover preview
  ogimage: "/nfts/portalpeaks.jpg",
  light: true,                                   // light label on the mosaic tile
  gumroad: "https://synwrks.gumroad.com/l/portalpeaks", // optional → Get button
  // published: false,                           // optional → hide the loop everywhere
  // forSale: false,                             // optional → drop the Gumroad link
  date: "June 2023",                             // month + year
  year: "2023",
  making: ( <><p>How / why it was made…</p></> ), // the default description (JSX node)
  // story: [ "Italic narrative…" ],             // ONLY if the user gives a story / lore
  templates: [ // optional → adds the "Vizloom Templates" section above Layers
    { name: "House",     video: "/nfts/templates/portalpeaks/01_house.mp4",     thumb: "/nfts/templates/portalpeaks/01_house.jpg" },
    { name: "Psytrance", video: "/nfts/templates/portalpeaks/02_psytrance.mp4", thumb: "/nfts/templates/portalpeaks/02_psytrance.jpg" },
  ],
  layers: [   // paste the snippet printed by encode-loop.sh
    { name: "Floor",        video: "/nfts/layers/portalpeaks/01_floor.mp4",        thumb: "/nfts/layers/portalpeaks/01_floor.jpg" },
    { name: "Shimmer",      video: "/nfts/layers/portalpeaks/02_shimmer.mp4",      thumb: "/nfts/layers/portalpeaks/02_shimmer.jpg" },
    // …
  ],
}
```

Notes:

- `layers` is an **array**; the displayed layer count is derived from its
  length via `layerCount(loop)` — no separate number to keep in sync. Loops that
  haven't had their layers collected yet may still use a plain number for
  `layers` (a placeholder count); `layerCount` handles both.
- `gumroad` is optional. Where the loop's **Get** links point is decided in one
  place, `getLink(loop)`:
  1. the `gumroad` url, when set and `forSale` isn't false (page button reads
     "Get on Gumroad");
  2. otherwise the loop's card in the Vizloom templates gallery,
     `https://vizloom.com/templates#<slug>` (`vizloomTemplateUrl(loop)` — the
     cards there are anchored by the same slugs this site uses), when
     the loop has `templates` ("Get on Vizloom");
  3. otherwise nothing — no button is rendered.

  The link shows as a "Get" button on the gallery card (solid accent CTA) and
  on the loop page, and makes every Vizloom Template tile clickable; all open
  in a new tab. So a loop whose templates are free downloads on vizloom.com
  needs no extra config: adding `templates` is enough.
- Two optional visibility flags, both default ON (omit them to show everything):
  - `published: false` hides the loop everywhere — gallery, home mosaic, "see
    also" rows, and its own generated page (`isPublished`/`publishedLoops`).
  - `forSale: false` keeps the loop listed but drops its Gumroad link — for when
    the product is temporarily unlisted — without deleting the url
    (`isForSale`). A loop with templates then falls back to the Vizloom link;
    one without shows no Get button.
- **Description — `making` vs `story`.** A description the user gives you is the
  **`making`** by default (rendered under "How it was made"; a JSX node, so it
  takes rich formatting). Only add a **`story`** (the italic narrative at the top)
  if the user explicitly says they're giving you a "story" or "lore". **Never
  invent either** — if no text was provided, leave both off. Both are optional and
  a loop can have one, the other, or neither.
- `templates` is optional and has the same shape as `layers`. When present the
  loop page grows a **Vizloom Templates** section *above* the Layers section,
  rendered by the same `LayerGrid` component — hover (or tap, on touch) plays
  each preview. Its tiles differ in two ways: they carry the Vizloom logo over
  the still thumbnail (it fades out once the video runs) and their captions have
  no `01`/`02` index, since templates aren't a stack. The preview itself is a
  link to the loop's `getLink` target (on touch the first tap plays the preview,
  a second tap follows the link; the play button only toggles playback).
  `hasTemplates(loop)` gates
  the section; templates do **not** count toward the page's Layers stat.
- The dynamic route, gallery card and layers grid pick the new entry up
  automatically — no per-page code to add. Every `/art/<slug>` page also shares
  the gallery's "nft" side flow animation automatically (handled generically in
  `FlowReadingTracker.js`) — there's nothing to register per loop.
- Every loop page shows the layers grid (when `layers` is an array).

## Step 3 — Verify

```bash
npm run dev   # then open /art/<slug> and /vj-loops
```

Check: top loop plays, the stats bar shows the right layer count and date, the
layers grid renders and each tile animates on hover, and — if a `gumroad` link
was set or `templates` were added — the Get button shows on both the card and
the page and opens the right URL (Gumroad, else vizloom.com/templates#<slug>).
If `templates` were added, confirm the Vizloom Templates section sits above the
Layers section, each tile shows the Vizloom logo at rest, the logo fades out
when the preview starts playing, and clicking a tile opens the Get link.
Use the `test-with-agent-browser` skill to confirm visually. For a production check,
`npm run build` (static export) should list `/art/<slug>` under the generated
routes.
