# Avatar strategy v2 — PROPOSED (awaiting owner approval)

Written 2026-12-01 after the owner rejected tests 01 and 02. Sources studied in full: *Day 13 Model
Fusion* (AIKAMI), *Hyper-realism with no stills* (sizarev / Arcads), *3 Mistakes in AI Video* (Arcads),
*Tokyo Night Travel Vlog* prompt guide. Every Higgsfield and Gemini capability below was checked against
Higgsfield's live catalog `[API]` or Google's Omni documentation `[GOOGLE]` (see
`gemini-omni-flash-1-2.md`). Anything not verifiable is marked **TEST**.

## 1. Why three generations failed (root causes, not adjectives)

| # | Root cause | Evidence in our tests | Principle from the documents |
|---|---|---|---|
| 1 | **The source images already look synthetic.** Smooth, evenly lit, "averaged" renders | All 3 tests inherited the look. The owner confirms the references carry AI texture artifacts | Day 13: video models inherit everything from the start frame; "feed a lifeless frame and no motion prompt will rescue it" |
| 2 | **The identity source is too weak.** T01/T02 rebuilt the face from a small face in a 16:9 set photo plus a 3-cell sheet with different lighting. T03's crop gave the face only ~250 px, so the model invented detail and drifted to its own "average man" within 1.5 s | Face changed between clips (T01) and within the clip (T03) | Arcads: tiny, mixed-light cells make the model average the face. Use one high-res neutral face close-up; when the face drifts, simplify the reference first |
| 3 | **Host and set are entangled.** The only location reference contains the host | T01 rebuilt the set; logo and jersey garbled | Arcads: an empty location reference with no people, or the model blends them |
| 4 | **No capture signature.** We wrote "soft, even studio light", "natural, realistic appearance" and never named a camera, lens, shutter, noise or motivated light sources | Clean, flat, sterile renders | Arcads mistake #3: no lens, light or film = the "AI look". Tokyo OPTICS / LIGHTING / COLOR GRADE blocks |
| 5 | **The performance was directed by adjectives.** T01 scripted expressions (spokesperson); T03 said "nothing choreographed", so the model fell back on its default talking-head behavior | Presenter mannerisms in all tests | Tokyo: believable behavior comes from a **motivated situation plus physics**, with timed beats (the "too-hot" reaction is caused by the food, not requested as an expression) |
| 6 | **Spokesperson composition.** A centered, locked-off, eye-level talking head is the archetypal AI-presenter frame | All tests | Arcads shot formula: "talks to someone off-screen". Podcast multicam grammar |
| 7 | **The voice has no anchor.** Omni accepts no audio reference `[API][GOOGLE]`, so a text-only voice description drifts | T01 pitch differed between clips | — (a model limitation, see §4) |

## 2. Techniques and how they adapt to Gemini Omni Flash 1.2 on Higgsfield

| Technique (source) | Adopt? | Verified adaptation |
|---|---|---|
| **Model Fusion**: artistic model for the look, refinement model for consistency (Day 13) | ✅ Core | `soul_2` (Soul 2.0) **does** carry identity on Higgsfield via a trained **Soul ID** (5–20 photos of one person, ~10 min; Soul ID works only with `soul_2`/`soul_cinematic`) `[API]`. Day 13's "Soul can't take references" doesn't hold here. Refinement: `seedream_5_5` is Higgsfield's designated model for character sheets and "edits that keep everything untargeted unchanged" `[API]` |
| **Still frame first**, approve face and light, then animate (Arcads 3-mistakes p.10–11) | ✅ Core | Images cost ~0.1–2 credits vs. 3.75+ per video test. The video stays `image-to-video` with `start_image` `[API]` |
| **3-panel character sheet**: face close-up + full body front + back, grey background, white key (Arcads) | ✅ | Generated from the approved hero frame with `seedream_5_5`. **Limit:** Higgsfield's image-to-video accepts only start/end frames, not `image_references` `[API]`. The sheet therefore serves the image stage (new angles, compositions, Soul ID set) and any future reference-to-video work, not the image-to-video call itself |
| **Empty location sheet**: wide, reverse, details, no people, same light (Arcads) | ✅ | Empty studio plate = `seedream_5_5` edit of `originals/host-studio.png` ("remove the man, keep everything else"); extra angles with `nano_banana_2_shots` (single source → multiple shots) `[API]` |
| **Structured prompt sections** (Tokyo; Arcads STYLE/REFERENCES/AUDIO/SHOT blocks) | ✅ Adapted | Sections in §5. Timecoded beats (`[0–2s]`) are documented for Omni `[GOOGLE]`. **Not copied:** `@Image1` (deprecated in Omni 1.2 `[GOOGLE]`), `{dialogue}` braces, `<sfx>` brackets and 20–30 s multi-shot lengths (Wan/Seedance/VOSU conventions, not documented for Omni; Higgsfield Omni allows 3–15 s) |
| **Positive locks** (Tokyo) | ✅ | Fits Omni, which has no negative-prompt field `[GOOGLE]`. Watch on the LEFT wrist as a flip detector (Tokyo's wrist-item trick) |
| **Optics / light / film stock layers** (Arcads p.9) | ✅ Adapted | A digital cinema camera signature fits a podcast studio better than film stocks |
| **"Realistic skin texture, pores"** (Arcads, Tokyo) | ❌ | Owner rule: no skin language. Texture comes from the Soul-rendered start frame instead |
| **Real performance footage as a behavior reference** | ⚠️ TEST only | Google 1.2 documents reference videos (~3 s ideal, up to 3, new generations only) including transfer of "movement and camera framing" `[GOOGLE]`. **But** on Higgsfield `video_references` exists only in `reference-to-video` mode (no literal start frame) `[API]`; Higgsfield's changelog says references are "used for appearance only" (search-only, unverified); Google says reference videos "work best with likenesses", so the performer's **face may leak** into our host. Only with footage the brand owns, ideally performed by the host's real model; never broadcast clips |
| **Model comparison scorecard** (Tokyo) | ✅ | §6 |

## 3. Proposed workflow

**Phase 0: one owner decision.** Where does the host's identity come from? (a) 10–20 real photos of
the person the host is based on, with consent, which is best; or (b) only the current two images:
build a 5–20 image training set from them with `seedream_5_5`, accepting that it inherits their
artifacts; or (c) cast a new, more photographic host face with Soul 2.0, which changes the brand host.

**Phase 1: assets (image models, owner gate on each).** The originals stay as read-only backups.
1. **Soul ID** of the host (training set per Phase 0).
2. **Hero frames** with `soul_2` + Soul ID, native **9:16 at 2k**, podcast "B-cam" composition: 3/4
   angle, eyeline to an off-camera co-host, desk microphone in the foreground, motivated studio
   practicals. Iterate stills until the owner approves the face, light and look.
3. **Branding fix only if needed:** `seedream_5_5` "repair the polo logo to match the logo image,
   change nothing else" (Day 13 text/signage fix). This needs the clean logo master.
4. **Character reference sheet** (face CU / full body front / back, grey, white key) from the approved
   hero, with `seedream_5_5`.
5. **Empty studio plate + location sheet** (wide, reverse, 2–3 details, no people, same light).

**Phase 2: one Omni test.** `gemini_omni_flash_1_2`, `image-to-video`, `start_image` = the approved
hero frame (not a crop), 360p, 6–8 s with a listening beat before and after the line, structured
prompt (§5). The owner reviews it against the scorecard (§6).

**Phase 3 (optional, experimental):** a behavior-reference test in `reference-to-video` mode with a 3 s
owner-recorded performance clip, only if Phase 2 still fails on mannerisms.

**Voice (decide before production).** Omni can't lock a voice. Options:
- (i) The same voice block in every clip. It drifts.
- (ii) Higgsfield `voice_change` re-voices a clip to one fixed voice while keeping timing and lip sync
  `[API]`. It locks timbre; the accent still comes mostly from the generated speech. **TEST**.
- (iii) A real Dominican voice recording plus a lip-sync model. This is the most authentic, but it
  uses a non-Gemini model for the lips, so it needs the owner's approval.

**Rough cost to reach the Phase 2 verdict:** Soul 2.0 stills ~0.12 credits each (quoted) · Seedream 5.5
2k 1.5 each · Nano Banana Pro 2k 2 each · Omni 8 s 360p 6 credits, so about **25–35 credits** plus the
Soul ID training cost (not quotable via the API; shown in the training widget).

## 4. Omni constraints that shape the plan

- `image-to-video`: `start_image` (+ optional `end_image`), 3–15 s (3–10 with an end frame). No `image_references`/`video_references` `[API]`.
- `reference-to-video`: ≤ 7 images in the catalog (6 per Google), ≤ 3 videos, 3–10 s, no literal first frame `[API][GOOGLE]`.
- References are bound by natural-language order; no `@` tags `[GOOGLE]`. No negative-prompt field, no audio input, no seed control `[API][GOOGLE]`.

## 5. Prompt skeleton for Omni image-to-video (sections, in this order)

```
REFERENCES — Use this image as the starting frame. [One line: who and where, as in the image.]
SCENE CONTEXT — What this footage is: a candid B-camera angle from a Dominican basketball podcast,
  recorded mid-conversation; no one is presenting to the camera.
OPTICS — Camera body, focal length, aperture, 1/48 shutter with natural motion blur, 24 fps,
  light sensor noise in the shadows, gently lifted blacks.
CAMERA — Locked-off tripod, no movement.
LIGHTING — Only the named sources, with colour temperature (e.g. warm 2700K desk lamp, red LED
  strip rim, soft key from camera-left). Nothing unmotivated.
ACTION (timecoded situational beats; never facial choreography) — [0–1.5s] listening to the
  co-host off-camera left · [1.5–4.5s] he answers: "<line>" · [4.5–6s] back to listening.
PERFORMANCE — The qualities of an unguarded conversation; his mouth moves only during the line.
PHYSICS — Polo fabric creases with his shoulders; the chair gives slightly; mic and stand stay
  planted; desk reflections follow his arms; two stable five-fingered hands.
AUDIO — Language, the locked voice block (host-voice.md), close dynamic-mic sound in a small
  treated room, no music.
POSITIVE LOCKS — One person only; the same face as the first frame in every frame; watch on the
  LEFT wrist; logo on the left chest; microphone position unchanged; no on-screen text; one
  continuous shot.
```

## 6. Owner scorecard (one point each)

Face matches the hero frame throughout · no presenter energy · believable eyeline and listening ·
natural body and hand physics · watch stays on the left wrist · lip sync only during the line ·
Dominican accent authentic and not exaggerated · same voice as the previous approved clip ·
reads as captured footage, not a render.
