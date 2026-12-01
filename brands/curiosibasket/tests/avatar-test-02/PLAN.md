# Avatar test 02 — one 5 s image-to-video clip at 360p

Status: **❌ REJECTED by the owner on 2026-12-01. Not approved for production.** (generated with owner approval; 3.75 credits spent)

## Owner verdict

> Test 02 is rejected. The facial identity, expressions, mannerisms, movements and overall appearance
> still look excessively AI-generated.

Root-cause analysis and the proposed new strategy: `knowledge/avatar-strategy-v2.md`.
Exact request body: `request.json`.
Follows the corrected rules in `knowledge/gemini-omni-flash-1-2.md` §4 (after the test 01 rejection).

| Setting | Value |
|---|---|
| Model | `gemini_omni_flash_1_2` |
| Method | **`image-to-video`**: the original studio photo is the literal first frame (Google: "Use this image as the starting frame.") |
| Start frame | `assets/derived/host-studio-9x16.png`, a plain 522×928 crop of `originals/host-studio.png` (x=640, y=5), pixel-identical, not regenerated. Higgsfield `media_id` `d2679781-89a6-4a73-b57d-80ecd5725ed0`, role `start_image` |
| Contact sheet | Not attached. Image-to-video takes only start/end frames, and mixing frame and reference slots isn't documented on Higgsfield. Identity comes from the real photo itself |
| Duration / resolution / aspect | 5 s · 360p · 9:16 |
| Dialogue (owner, final) | "Pero mira, ese muchacho tiene talento. Dale más minutos." (9 words) |
| Voice | host-voice.md **v3**: relaxed delivery, sing-song melody removed, "authentic, moderate urban Dominican accent" |
| Cost (quoted live) | **3.75 credits** · `quote:TZZKtEs3OsTtonbnIk5m1Q` (final, owner-approved) |

What changed vs. test 01: the real photo is the start frame instead of a reconstruction; no scripted
smiles, blinks, brows or gestures; an ordinary conversation with an off-camera co-host instead of
addressing the lens; commentary instead of a promo greeting; no skin or texture language; relaxed voice delivery.

Owner's final adjustments before generation: the new dialogue; the sing-song instruction removed; no
choreographed gaze or movement ("nothing is choreographed"); an ordinary conversation captured on
camera, not a performance; "Preserve his exact facial identity from the starting frame"; no skin
texture language.

## Results

| | |
|---|---|
| Job ID | `64154de7-53d6-4555-8995-69f6fafd64a0` |
| File | `test02-i2v-commentary.mp4`: H.264 360×640, 24 fps, 5.03 s, AAC stereo |
| Speech timing | 0.36 → 3.49 s (pauses at 0.81 s and 2.22 s), then 1.5 s of silence with a held small smile |

**Claude's frame observations** (support only; the owner judges realism and identity):
- ✅ The first frame is the real photo. Studio, microphone, lamp and brick wall are preserved, and the
  polo logo is now correct ("CURIOSIBASKET", cut at the frame edge as in the photo).
- ✅ The behavior reads as conversational rather than presenter-like: his eyes close mid-thought
  (~1.0 s), he turns toward the off-camera co-host for most of the line (1.3–3.3 s), and only then glances
  back to the camera with a small smile.
- ⚠️ **Identity drift within the clip:** comparing frame 0 with 1.7 s and 5.0 s, the face becomes
  slimmer and more angular, the curls tighter and more sculpted, the fade sharper and the beard more
  defined. Despite "preserve his exact facial identity", the model drifts away from the start frame
  in about 1.5 s.
- ⚠️ Small blemish-like spots appear on the cheeks in some mid-clip frames.
- ℹ️ The last 1.5 s are silent. It reads as listening, and it can be trimmed.

Documented options if the owner rejects this for drift (not executed):
- Set `end_image` = the same start frame. Image-to-video supports first+last frames (3–10 s), which
  forces the model back to the original face.
- Shorter clips (3–4 s) leave less time to drift.
