# curiosibasket — Permanent Brand Assets

These are the **canonical, unmodified originals** supplied by the brand owner on 2026-12-01.
They are stored read-only and must never be regenerated, enhanced, upscaled, recolored, cropped
or re-encoded. Any derived version (crop, cutout, vertical reframe, clean logo) goes in
`assets/derived/` with a note saying what it was derived from and how.

## Files

| Canonical file | Role | Format (verified) | Size | SHA-256 |
|---|---|---|---|---|
| `originals/host-studio.png` | Host in the curiosibasket studio — primary identity + set reference | PNG, 1676×939, RGB | 1.9 MB | `7bcf8943f2deff875035293d972ed3d1d376ac180d524b8c2ef445013748fe95` |
| `originals/host-contact-sheet.png` | Host three-angle character sheet (front / left profile / right profile) — identity-lock reference | PNG, 1672×941, RGB | 2.4 MB | `d2a7947bffc2e048fe44356ff5433a9ce373aa3e4c7133930065d8f1926cc938` |
| `originals/curiosibasket-logo.jpg` | Brand logo (brain + basketball) | JPEG, 1004×1020, RGB | 170 KB | `02698b17f567534dd2f2442b1ef37f2dda7a95675d155d35a76fa34d05197d05` |

Verify integrity at any time:

```bash
cd brands/curiosibasket/assets/originals && sha256sum -c ../originals.sha256
```

### Why the extensions differ from the requested names

The brief asked for `host-studio.jpg`, `host-contact-sheet.jpg` and `curiosibasket-logo.png`.
The supplied bytes are actually **PNG, PNG and JPEG** respectively. Renaming a PNG to `.jpg`
(or vice-versa) would mislabel the file and can break uploads (wrong MIME type), and converting
would modify the originals. The originals were therefore kept **byte-identical** with extensions
that match their real format. Base names are exactly as requested.

## Higgsfield media IDs (uploaded 2026-12-01, original bytes)

| Asset | Higgsfield `media_id` | Use as |
|---|---|---|
| host-studio.png | `8448f631-6826-4f8a-b633-c2cd1ae59134` | `image_references` (reference-to-video) or `start_image` (image-to-video) |
| host-contact-sheet.png | `f5b7ddb6-b60c-4eac-922c-9c01d141b3e9` | `image_references` (identity lock) |
| curiosibasket-logo.jpg | *not uploaded yet* | Local motion graphics only; never needed in avatar generations |

Reuse these IDs instead of re-uploading. If an ID ever stops resolving, re-upload the
original file and update this table.

## Visual identity notes (observed from the originals)

**Host (identity lock — must match in every generation):**
- Man, early 30s, medium-brown skin, broad shoulders and solid build.
- Short dark **tight curly hair on top with a tapered fade on the sides**; natural hairline.
- Full, neatly trimmed short beard connected to a mustache; dark brown eyes; strong jaw.
- Wardrobe: **royal-blue short-sleeve polo**, curiosibasket logo embroidered on the left chest
  with white "CURIOSIBASKET" lettering below it.
- Accessories (studio image): black smartwatch on the left wrist, beaded bracelet on the right wrist.

**Studio set (host-studio.png):**
- Dark broadcast studio, red LED accent lighting on the edges, warm practical lamp.
- Textured dark brick wall with wooden shelves; framed black/red #24 jersey; basketballs on shelves.
- Glossy black desk; black broadcast dynamic microphone on a desk stand; tablet on a stand at left;
  orange/brown leather basketball on a display stand at right.
- Native framing is 16:9 medium shot, eye-level.

**Logo (curiosibasket-logo.jpg):**
- Left half: stylised red brain with white outline; right half: red basketball with black seams.
  Thick white outer stroke, black outer border.
- ⚠️ The supplied file is a **screenshot crop** — YouTube UI fragments (subscriber count, buttons,
  thumbnail edges) are visible in the corners. It is fine as an identity reference, but motion
  graphics need a clean master (transparent PNG or SVG). Request the original logo file from the
  brand owner; if unavailable, a clean cutout can be made into `assets/derived/` (never overwrite the original).

## Brand palette (sampled from the logo original)

| Token | Hex | Use |
|---|---|---|
| Curiosi Red | `#E3342A` | Primary accent, key words in captions, logo-led graphics |
| Deep Red | `#C8281A` | Shadows/gradients on red elements |
| Ink Black | `#0B0B0B` | Backgrounds, strokes, lower-thirds |
| Pure White | `#FFFFFF` | Text, outlines |
| Host Blue (wardrobe only) | royal blue polo | Not a brand colour — never use it as a graphic colour; never recolour the polo |

Use the palette for graphics, captions and transitions. Do **not** force it onto real footage,
real team uniforms or archival imagery.

## Reference library

See `../reference-library/README.md`. The basketball reference video mentioned in the
2026-12-01 brief was **not attached** to that session and still needs to be supplied.
