# Gemini Omni Flash 1.2 on Higgsfield — verified knowledge & prompting rules

Researched 2026-12-01. Every avatar generation for curiosibasket follows the **Rules** in §4.

**Source tags**
- **[API]**: Higgsfield's live model catalog (`models_explore get gemini_omni_flash_1_2`) or a live
  `estimate_video_cost` quote. This is ground truth for what we can send.
- **[GOOGLE]**: Google's official Omni material, read from Google's `google-gemini/gemini-skills` Omni
  skill (updated for 1.2 in PR #97, merged 2026-11-05) and Google's `Get_started_Omni` cookbook, or
  from verbatim archived captures of ai.google.dev / DeepMind pages (1.1 era).
- **[HIGGSFIELD]**: Higgsfield's GitHub skills/CLI, or its changelog seen through search results.
- **[COMMUNITY]**: third-party guides. Not authoritative.
- **[TRANSFER]**: guidance written for another model (Veo). Untested on Omni.

ai.google.dev, blog.google and higgsfield.ai could not be fetched directly from this environment, so
items from them came through search summaries and are marked as such.

---

## 1. What the model is

- A Google DeepMind video model family announced at I/O on 2026-05-19. It is **not a Veo version**:
  Google describes it as "like Nano Banana, but for video" and treats Omni and Veo as separate
  families. It replaced the Veo 3.1 preview IDs on the Gemini API. [GOOGLE]
- Timeline: preview 2026-06-30 → 1.1 GA 2026-08-27 → **1.2 GA 2026-11-05**. [GOOGLE]
- Native audio (dialogue, sound effects, ambience) is generated with the video by default. [GOOGLE]
- Every output carries a SynthID watermark. [GOOGLE]

## 2. Higgsfield API surface [API]

| Item | Value |
|---|---|
| Model ID | `gemini_omni_flash_1_2` |
| `mode` (required) | `text-to-video`, `image-to-video`, `reference-to-video`, `edit`, `extend` |
| `duration` | 3–15 s for text or a single first frame. **3–10 s with references** or first+last frames. Extend adds 3–10 s |
| `resolution` | `360p`, `720p` (default), `1080p`, `4k` |
| `aspect_ratio` | `16:9`, `9:16` |
| `medias[].role` | `start_image`, `end_image` (image-to-video) · `image_references` (≤ 7 in the catalog) · `video_references` (≤ 3 for reference-to-video; exactly 1 source for edit/extend) |
| Not exposed | seed, negative prompt, audio on/off, `thinking_level`, audio references |

**Credits** (quoted live 2026-12-01; the price is per second and the same for every mode):
360p **0.75/s** · 720p **2.25/s** · 1080p **3.25/s** · 4K **6.75/s**.
Examples: 5 s @ 360p = 3.75 · 8 s @ 720p = 18 · 8 s @ 1080p = 26 · 8 s @ 4K = 54.
Always re-quote with `estimate_video_cost` before generating; quoting is free.

**Where the catalog and Google differ:**
- Google's 1.2 docs and Higgsfield's 1.2 changelog say **6** reference images; the catalog says 7.
  Stay at **≤ 6**.
- Google allows references on clips up to 15 s; Higgsfield's catalog caps reference-to-video at 10 s.
  Follow the catalog.

## 3. How references are bound to the prompt (the @reference question)

**Google, 1.2 [GOOGLE, read in full]:**
> "Gemini Omni 1.2 Flash binds uploaded images and videos to their roles using **natural language**
> based on their order in `input` — do **not** use deprecated `<FIRST_FRAME>`, `<LAST_FRAME>`,
> `<IMAGE_REF_N>`, `<VIDEO_REF_N>`, or `[# Sources ...]` prompt tags."

Google's own examples:
- "the woman from the first image holds the leather bag from the second image while walking across
  the set shown in the third image. Use the given images as character, prop, and environment
  references rather than literal starting frames."
- "…Do not use the reference images as literal starting frames."
- General rule: "refer to them clearly by order or visual content."

**`@Image1` / `@Image2`:** this was the **1.1-era** syntax (`[# Sources <FIRST_FRAME>@Image1] …`), and it
is **deprecated in 1.2**. [GOOGLE]

**Higgsfield:**
- No @mention syntax is documented for `gemini_omni_flash_1_2`. Higgsfield's "Elements" @-names
  are not listed for Omni.
- Through the MCP/API, references are attached as an **ordered `medias[]` array** with role
  `image_references`. [API] [HIGGSFIELD]
- Higgsfield's general advice is to "attach them in the exact order you'll name them in the prompt"
  and to label each reference by its role. [HIGGSFIELD]

**→ Our documented equivalent:** attach the real files in `medias[]` (role `image_references`), in a
fixed order. In the prompt, name each one **by order AND by visual content**, e.g. "the man from the
first reference image (a photo of him at his studio desk)". **Never** write `@Image1`,
`<IMAGE_REF_0>` or filenames.

## 4. Rules for every curiosibasket avatar prompt

> **CORRECTION 2026-12-01:** test 01 (reference-to-video with scripted expressions) was **rejected by the
> owner** for identity drift and an artificial "AI spokesperson" performance. The rules below replace
> the earlier version.

**Generation method**

1. **Use image-to-video for the host.** `mode: "image-to-video"`, with the real studio photo as the literal
   first frame: `medias: [{value: <host-studio-9x16 media_id>, role: "start_image"}]`. This keeps
   the original face and set instead of rebuilding them.
   - Vertical start frame = **plain crop** of the original, `assets/derived/host-studio-9x16.png`. Never regenerate it.
   - Do not mix `start_image` with `image_references` (not documented by Higgsfield; their CLI docs say
     not to mix frame and reference slots).
   - Duration with a single first frame: 3–15 s. [API]
2. **Open with Google's documented binding sentence:** "Use this image as the starting frame." [GOOGLE]
   Then: continue it as one unbroken shot of the same man in the same studio, with the same framing
   and lighting. Keep his face and everything in the frame exactly as in the image.

**Prompt rules**

3. **One continuous shot, static locked-off camera, no cuts.** [GOOGLE]
4. **Direct the situation, not the face.** Never prescribe individual smiles, blinks, eyebrow lifts or
   hand gestures. Describe an ordinary moment (mid-conversation with a co-host just off camera) and the
   behavior qualities: unscripted, understated, relaxed posture, gaze drifting between the co-host
   and the camera, small spontaneous movement. Say what he is **not**: no presenter enthusiasm, no
   staring into the lens, no exaggerated reactions. [OWNER FEEDBACK]
5. **Use ordinary commentary, not promotional greetings**, e.g. opinion lines about a player. [OWNER FEEDBACK]
6. **Dialogue:** quote only the spoken words, in standard Spanish spelling, introduced with
   `He says in Dominican Spanish, casually:`. Keep the rest of the prompt in English. [GOOGLE] [COMMUNITY]
7. **Word budget:** about 2.8 words/s, so about 11 words in 5 s. He is already talking in the start
   frame: write "he keeps talking from the very first moment" to avoid a silent, frozen opening. [COMMUNITY] [TEST 01]
8. **Voice:** paste the locked voice description from `host-voice.md` verbatim in every clip. [COMMUNITY]
9. **Never mention skin, pores or facial texture.** The source photo already carries AI texture
   artifacts, and naming texture reinforces them. [OWNER FEEDBACK]
10. **Exclusions inside the prompt** (no negative-prompt field): "No music, no sound effects, no captions,
    no on-screen text, no scene cuts. Nothing else is spoken after the last word." [GOOGLE] [COMMUNITY]
11. **Keep prompts short.** Omni needs less instruction than Veo. [GOOGLE]
12. **Judging realism:** frame and audio metrics are support only. Human realism and identity are
    judged by the owner watching and listening.

## 5. Limitations & safety

- **Real people:** "Uploading and editing images containing certain recognizable people is not
  supported." Developers report `content_blocked` ("we can't create videos with real people's names or
  likenesses"), sometimes even with their own authorized face. There is no override. [GOOGLE]
  Never put real players' names or likenesses into a generation.
- Audio references are not supported (none in the catalog); voice editing is not supported. [GOOGLE] [API]
- You cannot extend an uploaded clip where someone is speaking to add new dialogue. [GOOGLE]
- Complex motion, perfect text rendering and full consistency are still weak spots, so expect a garbled
  logo or text on the polo. [GOOGLE]
- Voice continuity across separate clips is not guaranteed. A revoice pass may be needed later. [COMMUNITY]
- Non-English dialogue has an error rate: one community test found at least one wrong word in 12 %
  of Spanish clips. Check transcripts word for word. [COMMUNITY]

## 6. Verified by our own tests

From avatar test 01, 2026-12-01: two 5 s, 360p, 9:16 reference-to-video clips, **REJECTED by the owner**
(identity changed between clips; mannerisms read as a programmed AI spokesperson). See
`tests/avatar-test-01/PLAN.md`. The technical facts below still hold.

- **Reference order is kept.** Higgsfield sends `image_references` to the model in `medias[]` order, so
  "the first reference image" = `medias[0]`.
- **The host references passed the likeness filter** (2 of 2 jobs).
- **Quoted Spanish dialogue was spoken, not drawn on screen.** No burned-in captions.
- **Lip sync aligned** (0 ms offset by mouth-motion/voice-energy correlation) in both clips.
- **A 9:16 recomposition of the 16:9 studio works.** Identity, microphone and set were kept and the
  camera stayed locked off.
- **The output is 360×640 at 24 fps**, AAC 48 kHz stereo, about −18 LUFS. A seed is returned but cannot be set.
- **Always include "starts speaking within the first half second."** The one clip without it opened
  with 1.3 s of silence and a still face.
- **"His right hand" was rendered as the screen-right hand** (his anatomical left). If it matters, write
  "the hand on the right side of the frame".
- **Embroidered logo and lettering come out garbled** (expected limitation).
- **Voice pitch came out higher than "medium-low baritone"** (median F0 ~167 and ~193 Hz). Possible
  drift between clips. Pending the owner's listening review.
- **Results download from `d8j0ntlcm91z4.cloudfront.net`.** Inputs are on `d2ol7oe51mr4n9.cloudfront.net`;
  uploads go to `upload.higgsfield.ai` (PUT with `If-None-Match: *`). All three hosts must be allowed
  in the environment's network settings.

From avatar test 02 (image-to-video, 5 s, 360p, 9:16), awaiting the owner's verdict:
- **The start frame is honored exactly.** Set, microphone and the **correct polo logo** are preserved,
  which is better than reference-to-video.
- **Unchoreographed, conversation-framed prompting produced off-camera gaze, eye closures and a late
  glance back.** This is far less presenter-like than test 01.
- **The face still drifts within ~1.5 s** (slimmer, more sculpted hair and beard) despite "preserve his
  exact facial identity".

## 7. Still open

1. Owner verdict on test 02's realism and identity. If drift is the blocker, the next documented lever is
   `end_image` = the same start frame (first+last-frame mode, 3–10 s).
2. The Dominican accent level, word accuracy and voice consistency across clips.
3. Logo and face fidelity at 720p/1080p.

## 8. Sources

- Google Omni skill (1.2): https://github.com/google-gemini/gemini-skills/blob/main/skills/gemini-omni-flash-api/SKILL.md · update PR https://github.com/google-gemini/gemini-skills/pull/97
- Google cookbook: https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_started_Omni.ipynb
- Archived official pages (ai.google.dev/gemini-api/docs/omni, DeepMind model card & product page,
  changelog, Cloud 1.1 page): https://github.com/wsxiaoys/omsi
- Higgsfield: https://github.com/higgsfield-ai/skills · https://github.com/higgsfield-ai/cli/blob/main/MODELS.md · https://github.com/higgsfield-ai/cli/issues/15 · https://higgsfield.ai/creator-hub/changelog (search summary)
- Google pages seen through search summaries only:
  - https://ai.google.dev/gemini-api/docs/omni
  - https://blog.google/innovation-and-ai/technology/developers-tools/introducing-gemini-omni-1-2-flash/
  - https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/omni-1-2-flash
- Community: https://github.com/novoads/agent-skills/blob/main/shared/skills/gemini-omni-flash/prompting/guide.md
  · https://www.atlascloud.ai/blog/tips/gemini-omni-1.2-flash-multi-speaker-dialogue
- Likeness-block reports: https://discuss.ai.google.dev/t/real-peoples-names-or-likenesses-block-on-own-footage-gemini-omni-flash-preview-skyhill-hq/179433
- Voice-continuity reports: https://discuss.ai.google.dev/t/critical-regression-gemini-omni-1-1-flash-update-destroyed-conversational-voice-continuity-for-ugc-creators/182433
