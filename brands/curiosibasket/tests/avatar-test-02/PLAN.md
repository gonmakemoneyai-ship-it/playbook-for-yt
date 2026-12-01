# Avatar test 02 — one 5 s image-to-video clip at 360p

Status: **awaiting owner approval. Nothing has been generated.** Exact request body: `request.json`.
Follows the corrected rules in `knowledge/gemini-omni-flash-1-2.md` §4 (after the test 01 rejection).

| Setting | Value |
|---|---|
| Model | `gemini_omni_flash_1_2` |
| Method | **`image-to-video`**: the original studio photo is the literal first frame (Google: "Use this image as the starting frame.") |
| Start frame | `assets/derived/host-studio-9x16.png`, a plain 522×928 crop of `originals/host-studio.png` (x=640, y=5), pixel-identical, not regenerated. Higgsfield `media_id` `d2679781-89a6-4a73-b57d-80ecd5725ed0`, role `start_image` |
| Contact sheet | Not attached. Image-to-video takes only start/end frames, and mixing frame and reference slots isn't documented on Higgsfield. Identity comes from the real photo itself |
| Duration / resolution / aspect | 5 s · 360p · 9:16 |
| Dialogue (owner) | "Pero mira, ese muchacho tiene talento. Lo que necesita es más minutos." (11 words) |
| Voice | host-voice.md v2: the same timbre and accent text as test 01, delivery changed to relaxed |
| Cost (quoted live) | **3.75 credits** · `quote:_MIQeUOIyTCShohqjXmTIQ` |

What changed vs. test 01: the real photo is the start frame instead of a reconstruction; no scripted
smiles, blinks, brows or gestures; an ordinary conversation with an off-camera co-host instead of
addressing the lens; commentary instead of a promo greeting; no skin or texture language; relaxed voice delivery.
